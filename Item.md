## 1. 요약

<img width="415" height="186" alt="Image" src="https://github.com/user-attachments/assets/36018e84-3277-48e2-b262-de294ecbd63e" />

> [!NOTE]
> - Item은 Table, Player와 함께 스테이지의 핵심 상호작용 객체 중 하나입니다.
> - 플레이어에 의해 **운반될 수 있는 물건**들을 의미합니다. `Carriable`
> - Ingredient, Plate, Cookware의 하위 분류가 존재합니다.
> 	- 개체 특성에 따라 `IPrepable`, `IIngredientHolder` 인터페이스를 추가로 구현합니다.
> - Network Object Pool 구조 기반으로 효율적으로 관리됩니다. `ItemProvider<T>`

## 2. Carriable

> [!NOTE]
> - **다른 오브젝트에 부착 또는 탈착**되는 기능을 담당합니다.
> - 모든 아이템 클래스가 상속받는 부모 클래스입니다.
> - Netcode for GameObjects의 AttachableBehaviour를 상속받아 구현했습니다.

### 2-1. 아이템 부착/탈착

- AttachableBehaviour의 메서드인 `Attach()`와 `Detach()`를 활용합니다.
	- 플레이어의 운반 시도 → `Carriable.Attach(Carrier)`
	- 플레이어의 운반 종료 → `Carriable.Detach()`
	- 테이블에 장착 시도 → `Carriable.Attach(Table)`

> **`AttachableBehaviour`**
> - 간편하고 안정적인 **Transform Parenting 동기화**를 지원하는 Netcode 전용 컴포넌트
> 	- 부모 설정을 부착에 비유해 Attach로, 부모 해제를 탈착에 비유해 Detach로 명명
> 	- 부모 역할 컴포넌트인 AttachableNode와 짝꿍
> - NetworkBehaviour를 상속받기 때문에 **기존 통신 기능 그대로 활용 가능**
> - 상태 확인용 필드인 `m_AttachState`, 상태 변동 이벤트 메서드인 `OnAttachStateChanged` 등을 지원

### 2-2. 아이템의 물리 제어

- 기본적으로 Rigidbody와 Collider를 상황에 맞게 제어합니다.
- 아이템이 초기화될 때, **HasAuthority 속성이 false면 물리 기능을 원천 비활성화**합니다.
- Attach 될 땐 아이템의 모든 물리 기능을 무효화합니다. (Host Only)
	- `잔여 속도 초기화`, `Kinematic 설정`, `Collider 비활성화`, `layer 변경`
- Detach 되면 물리 기능을 재개합니다. (Host Only)
	- `Kinematic 해제`, `Collider 활성화`, `layer 원복`

> **Auth 기반 물리 제어**
> - Server-Client 모델에서, 모든 NetworkObject의 권한은 기본적으로 `Server(Host)`에 종속됩니다.
> - 이를 활용해, 아이템에 대한 미권한 환경에서는 물리 효과를 봉쇄했습니다.
> - 클라이언트 환경에서의 **물리 작용으로 인한 역효과를 방지**하기 위한 조치입니다.
> 	- 불필요한 물리 연산 → 자원 낭비
> 	- 각 환경에서의 연산 결과 불일치 → 동기화 실패

## 3. IPrepable

> [!NOTE]
> - 아이템의 **가공 기능**을 추상화하기 위한 인터페이스입니다.
> 	- `Ingredient (조리)` 와 `Plate (세척)` 에 구현합니다.

### 멤버 구성

```cs
public interface IPrepable  
{  
    public bool IsWellPrepped { get; }  
    public float Prepare(int multiplier);  
    public void OnPrepCompleted();  
}
```

- **IsWellPrepped :** 가공 상태가 적절한 지 판단하는 플래그
	- 식재료 → WellDone 상태인지?
	- 접시 → Clean 상태인지?
- **Prepare :** 가공이 진행되는 프레임마다 호출하는 메서드
	- multiplier → 가공 속도를 조절하는 매개변수
	- 현재 프레임의 가공 진행률을 float 형태로 반환
- **OnPrepCompleted :** 가공이 완료되면 호출하는 이벤트 메서드

## 4. IIngredientHolder

> [!NOTE]
> - 아이템의 **재료 보관 기능**을 추상화하기 위한 인터페이스입니다.
> 	- `Plate (재료 조합)`과 `Cookware(재료 투입)` 에 구현합니다.

### 멤버 구성

```cs
public interface IIngredientHolder  
{  
    public bool HasIngredient { get; }  
    public bool CanHold(Ingredient ingredient, out string rejectMessage);  
    public void Hold(Ingredient ingredient);  
    public void ClearHolder(bool beClean);  
}
```

- **HasIngredient :** 현재 보관중인 재료 오브젝트 유무
- **CanHold :** Holder가 보관 가능한 상태인지 판단, 실패 시 사유 내보내기
	- 접시 → 중복 재료 여부, 플레이팅 개수 제한 등 점검
	- 조리도구 → 재료 타입 또는 상태 점검
- **Hold :** 실제 보관 로직 구현
- **ClearHolder :** 보관 중인 내용물 초기화
	- beClean → 내용물 초기화 후 Holder를 더럽힐지 결정하는 매개변수

## 5. `ItemProvider<T>`

> [!NOTE]
> - 아이템 3종의 **네트워크 환경 오브젝트 풀링**을 담당하는 IProvider 구현체입니다.
> - 제너릭 제약으로 `where T : Carriable` 설정이 돼있습니다.

### Network Object Pool

- 여타 IProvider 구현체들과 달리 NetworkBehaviour를 상속받습니다.
	- 다루는 NetworkObject들이 통신 기능을 필요로 하기 때문입니다.
	- NetworkObject의 생성과 파괴는 세션에 참여된 상태여야 유효하게 동작합니다.
- T의 실제 타입에 따라 별도의 `NetworkPrefabInstanceHandler` 객체를 관리합니다.
	- ItemProvider의 네트워크 연결이 시작될 때 PrefabHandler를 등록하고, 해제될 때 PrefabHandler를 해제합니다.

> **`NetworkPrefabInstanceHandler` 용도**
> - NetworkObject의 스폰과 디스폰에는 기본적으로 Object의 `Instantiate`와 `Destroy` 메서드가 사용되도록 설정돼있습니다.
> - Netcode에선 오브젝트 생성 및 파괴에 대한 커스텀이 필요한 경우, 자체 `PrefabHandler` 클래스를 제작해 등록하도록 제안하고 있습니다.
> - 아이템 오브젝트들이 매번 **생성/파괴 되는 것을 방지**하고, **Pool 기반으로 Get/Release 되도록** 커스텀했습니다.