## 1. 요약

<img width="600" height="160" alt="Image" src="https://github.com/user-attachments/assets/5fc9fd3b-557d-4094-a354-fa0d65ca285b" />

> [!NOTE]
> - 스테이지의 **정보판** 역할을 하는 View 요소들입니다.
> - Board마다 갱신 주기가 다른 점을 고려해, 개별 `Nested Canvas`로 구현했습니다.
> - Board마다 데이터를 전달받는 짝꿍 Presenter가 존재합니다.

## 2. Board 갱신 전략

### 2-1. 동기화 시퀀스

1. 서버의 Presenter에서 스테이지 로직을 처리합니다.
2. 결과 데이터를 `메세지` 구조체 형태로 가공합니다.
3. 해당 구조체를 RPC의 매개변수로 전달합니다. `SendTo.Everyone`
4. 각 클라이언트의 Presenter는 전달받은 `메세지`를 발송합니다.
5. `메세지`를 수신한 Board는 첨부된 데이터를 바탕으로 시각 정보를 갱신합니다.

> [!TIP]
>  Board 갱신 시 활용하는 모든 `메세지` 구조체는 INetworkSerializable 구현체입니다. 해당 인터페이스는 패킷의 **커스텀 직렬화**를 지원합니다. 추후 대역폭 최적화가 필요한 경우, 구조체 멤버들의 경량화 작업을 진행할 예정입니다.

### 2-2. 반응형 업데이트

#### 동작 제어

- 스테이지와 시작과 종료 시 `StartStageMessage`와 `EndStageMessage`가 발송됩니다.
- Board와 Presenter들은 전달받은 타입에 따라 **작동하거나, 정지**합니다.

#### 정보 갱신

- 모든 Board는 IBoard의 구현체로, `Apply(T value)` 메서드를 가지고 있습니다.
- 구독한 `메세지`를 수신한 경우, 해당 메서드를 호출해 UI를 갱신합니다.
	- `T`는 반응할 `메세지` 타입입니다.
	- 예를 들어, OrderBoard의 `Apply(AddOrderMessage value)`는, 새로운 OrderCard를 활성화합니다.

> [!TIP]
>  CatAway엔 경쟁 모드가 존재하는 관계로, 일부 `메세지`들은 Team 기준으로 구분돼야 합니다. 해당 메세지들과 관련된 Board들은, **구독 시 `TeamMessageFilter<T>` 객체를 함께 등록**합니다. 수신한 구조체의 Team 속성을 기준으로 메세지를 필터링해주는 객체입니다. 

## 3. Timer 구성

### 3-1. TimerBoard

```cs
public struct TimerMessage // [예시]
{
	public float RemainingTime;
}
```

- `TimerMessage`에 반응해 동작합니다.
- 스테이지의 **남은 시간을 “MM:ss” 형식**으로 변환해 피드백합니다.
	- 새로운 second 값이 지난 second 값과 같으면 갱신하지 않습니다. (불필요한 Canvas Rebuild 방지)
- 스테이지의 **남은 시간 비율을 게이지 형태**로 피드백합니다.

### 3-2. TimerPresenter

- 스테이지 시작시간과 제한시간을 기준으로 타이머를 측정합니다.
	- 시작시간은 `StartStageMessage`를 수신한 시점의 ServerTime 입니다.
	- 제한시간은 SO 인스턴스인 `StageData`의 Duration 속성을 참고합니다.
- **Tick마다 남은 시간을 계산**합니다.
	- 만약 남은 시간이 0보다 작거나 같은 경우, 타이머를 종료하고 `EndStageMessage`를 발송합니다.
- 계산 결과를 `TimerMessage`로 변환해 발송합니다.

> [!TIP]
> - Timer 처럼 갱신 주기가 짧은 데이터는, 별도의 동기화 전략을 채택합니다.
> - Timer가 작동하면, 서버는 딱 **시작시간만 전파**합니다. `BeginTimerRpc(float startTime)`
> - 각 클라이언트는 NetworkManager의 **ServerTime을 활용**해 자체적으로 시간을 갱신합니다. (세션의 모든 환경에서 동일한 표준 시간)

## 4. Order 구성

### 4-1. OrderBoard

```cs
public struct AddOrderMessage : ITeamMessage, INetworkSerializable  
{  
	// ... 
	public Team Team => _team;  
	public int OrderId => _orderId;  
	public IngredientType Recipe => _recipe;  
	public float Duration => _duration;  
	public float OrderTime => _orderTime;
	// ...   
}

public struct RemoveOrderMessage : ITeamMessage, INetworkSerializable  
{  
	// ...
    public Team Team => _team;  
    public int TargetId => _targetId;  
    public bool IsTimeout => _isTimeout;
    // ...
}
```

#### 신규 주문 추가

- `AddOrderMessage`에 반응해 동작합니다.
- 풀링해둔 OrderCard 인스턴스 하나를 활성화하고, 구조체의 정보를 반영합니다.
	- 재료 아이콘 스프라이트, 주문 생성 시간과 만료 시간
- 신규 OrderCard의 목표 X좌표를 계산하고, 등장 연출을 실행합니다.
- 메세지의 OrderId를 key로, 해당 인스턴스를 Dictionary에 추가합니다.

> [!TIP]
>  `IngredientType`은 주문의 요구 재료 Recipe를 표현하는 타입으로, 비트 플래그 형태의 Enum입니다. 재료의 조합을 단순화해 식별하거나, 네트워크 패킷을 경량화하기 위한 목적으로 채택했습니다. 이번 기능에서도 Sprite 정보를 통채로 보내는 대신, `IngredientType` 형태로 전송했습니다. 전송된 Recipe 데이터는 LSB 연산을 거쳐 `List<Sprite>`로 변환됩니다.

#### 기존 주문 제거

- `RemoveOrderMessage`에 반응해 동작합니다.
- 메세지의 OrderId와 일치하는 OrderCard를 Dictionary에서 제거합니다.
- OrderCard를 비활성화한 후, 풀에 돌려보냅니다.
- 시간 만료로 인한 제거라면 실패 SFX를, 그렇지 않다면 성공 SFX를 재생합니다.

> **`OrderCard`**
> - 개별 주문의 **레시피 + 만료 시간을 피드백**하는 View 요소입니다. 
> 	- 필요한 재료들을 아이콘 형태로 표현
> 	- 만료까지 남은 시간 비율을 게이지 형태로 표현
> - 만약 남은 시간이 일정 비율 미만이라면, 자체적으로 경고성 Tween을 연출합니다.

### 4-2. OrderPresenter

#### 주문 관리

- 주기적으로 **신규 주문을 추가하고, 만료된 주문은 제거**합니다.
	- `AddRpc`, `RemoveRpc`
- 활성화들을 캐싱해두고, 리스트로 관리합니다.
	- 해당 리스트가 가득 찬 경우, 주문을 추가하지 않습니다.
- 주문이 만료된 경우 실패로 간주, ScorePresenter에게 감점 로직을 지시합니다.

#### 서빙 심사

- 플레이어의 **음식 제출 요청을 심사**합니다.
- 현재 주문 리스트를 순회합니다.
	- 만약 제출된 음식의 레시피와 일치하는 주문이 있다면, 그 중 가장 만료에 가까운 주문을 제거합니다. 
	- 일치하는 주문을 찾지 못했다면, 제출을 거부합니다. (VFX, SFX 등으로 피드백)
- 제거된 주문이 있을 시 성공으로 간주, ScorePresenter에게 득점 로직을 지시합니다.

#### 정보 기록

- StageStatus 객체에 이번 스테이지의 주문 정보를 기록합니다.
- 주문이 추가될 때마다, 총 주문수를 갱신합니다. `TotalOrders`
- 플레이어가 제출에 성공할 때마다, 주문 처리수를 갱신합니다. `DeliveredOrders`

## 5. Score 구성

### 5-1. ScoreBoard

```cs
public struct ScoreMessage : ITeamMessage, INetworkSerializable  
{  
	// ...
    public Team Team => _team;  
    public int ScoreValue => _scoreValue;  
    public int ComboValue => _comboValue;  
    public bool HasPoint => _hasPoint;
    // ...
}
```

- `ScoreMessage`에 반응해 동작합니다.
- 갱신된 **점수와 콤보수**를 각각의 Text 요소에 반영합니다.
	- 두 정보 모두 지난 값과 같으면 갱신하지 않습니다. (불필요한 Canvas Rebuild 방지)
- 구조체의 HasPoint 값을 기준으로, 득점 Tween 또는 감점 Tween을 연출합니다.

### 5-2. ScorePresenter

#### 점수 및 콤보 갱신

- 처리된 주문의 `기본 배점`과 `남은 시간 비율`을 전달받아 포인트를 계산합니다.
- 계산 결과를 현재 점수에 반영합니다.
	- 만약 포인트가 0보다 작다면, 콤보수를 0으로 초기화합니다.
	- 그렇지 않다면, 콤보수를 increment 합니다.
- 갱신 현황을 `ScoreMessage` 구조체로 가공한 후, 클라이언트에 전달합니다.

#### 정보 기록

- StageStatus 객체에 이번 스테이지의 점수 정보를 기록합니다.
	- 점수 변동을 CurScore와 CurCombo에 반영합니다.
	- CurCombo의 setter엔 최고 콤보 수를 기록하는 기능이 포함돼있습니다.
- 플레이어 별 획득 점수를 기록합니다. ClientId로 식별합니다.