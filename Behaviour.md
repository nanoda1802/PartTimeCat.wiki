## 1. 요약

> [!NOTE] 
>- 플레이어 기능의 실제 동작들을 구현한 클래스입니다.
> - Netcode의 NetworkBehaviour를 상속받아 동기화를 수행합니다.

## 2. MovementBehaviour

> 플레이어의 움직임 전반을 작동시키고 동기화하는 역할

### 2-1. 동기화

- 위치나 애니메이션 동기화는 `ClientNetworkTransform`, `ClientNetworkAnimator` 컴포넌트에서 지원합니다.
- Dash VFX의 재생과 중지 신호 정도만 RPC로 제어합니다.

### 2-2. 이동과 회전

- Input 이벤트 2종에 맞춰 동작합니다. `입력 유지 performed`, `입력 취소 canceled`
	- 이동 방향 갱신, 이동 속도 가중치 조정
	- 이동 관련 애니메이션 제어
	- SFX, VFX 제어
- INetworkUpdateSystem 인터페이스를 구현해 매 프레임 입력값을 반영합니다.
	- RigidBody 기반 이동 방식을 활용 중인 관계로, FixedUpdate 단계에 메서드를 등록합니다. `NetworkUpdateStage.FixedUpdate`

### 2-3. Dash

- Input 이벤트 2종에 맞춰 동작합니다. `입력 감지 started`, `입력 취소 canceled`
	- 단발성 입력 → 전방 짧은 거리를 신속히 이동
	- 입력 감지 → 이동 속도 가중치 증가
	- 입력 취소 → 이동 속도 가중치 원복
- 재입력 대기 시간 동안은 동작하지 않습니다.
- Dash는 여러 프레임 동안 유지되는 동작이므로, UniTask를 활용한 비동기 메서드로 구현했습니다.
	- MoveStatus 생명주기에 의존하는 `CancellationToken` 통해 관리

## 3. CarrierBehaviour

> 플레이어의 운반 기능을 작동하고 동기화하는 역할

### 3-1. 동기화

- 모든 동작을 Server(Host)에서 주관합니다.
- 각 플레이어의 입력은 신호를 전달하는 `RPC to Server`를 호출할 뿐이고, Server에서 감지, 판정, 반영까지 모두 처리합니다.

### 3-2. 운반 Pick & Drop

- Input 이벤트에 맞춰 동작합니다. `입력 감지 started`
- 현재 운반 현황에 따라 두 종류의 RPC를 구분해 호출합니다.
	- 빈손 → `BehaveOnEmptyHandRpc`
	- 운반중 → `BehaveOnCarryingHandRpc`
- 전방 감지 결과를 기반으로 상황을 파악합니다. (아이템 & 테이블 감지)
- 감지된 물체와 플레이어의 상황을 `중개자 Broker`에 접수합니다.
	- 중개자는 상황을 분석해, `배치 Place, Displace` 또는 `접촉 Contact` 상호작용이 가능하다면 반영해줍니다.
	- `중개 결과 BrokerResult`를 받아 SFX를 통해 피드백합니다. (성공/실패)
- 재입력 대기 시간 동안은 동작하지 않습니다.

### 3-3. 던지기 Throw

- Press Input의 `입력 감지 started` 이벤트에서 동작합니다. 
	- `ThrowRpc`로 서버에 투척 신호를 전달합니다.
	- 운반 중인 아이템이 없거나, 식재료 유형이 아니라면 거부됩니다.
	- 대상 재료 아이템에 투척 명령을 호출하고, 플레이어에서 탈착합니다.
- 재입력 대기 시간 동안은 동작하지 않습니다.

> [!TIP]
> 아이템 3종 중 Throw가 가능한 건 Ingredient 유형 뿐입니다.

## 4. InteractionBehaviour

> Interact 상호작용을 단계별로 관리하고 동기화하는 역할

### 4-1. 동기화

- 상호작용 시작, 중지, 완료 동작을 모두 Server(Host)에서 주관합니다.
- 각 플레이어의 입력은 신호를 전달하는 `RPC to Server`를 호출할 뿐이고, Server에서 테이블 감지, 성공 판정까지 처리합니다.
- 이후 다시 `RPC to Client`를 호출해 신호를 보낸 플레이어에 결과를 반영합니다.

### 4-2. 상호작용 시작

- Hold Input의 `입력 감지 started` 이벤트에서 동작합니다.
	1. 서버에 판정을 부탁하고, 시작 가능할 경우 `StartInteractionRpc` 응답을 받습니다.
	2. 외부 요인에 방해받지 않도록 이동 및 물리 제약을 활성화합니다. `RigidbodyConstraints.FreezeAll`
	3. 테이블에서 전달받은 해시값을 반영해 애니메이션을 재생합니다.
- 재입력 대기 시간 동안은 동작하지 않습니다.

### 4-3. 상호작용 중지

- Hold Input의 `입력 취소 canceled` 이벤트에서 동작합니다.
	1. 서버에 신호를 보내 대상 테이블에 취소 상황을 전달하고, 테이블 캐싱을 해제합니다.
	2. `StopInteractionRpc` 응답을 받아 이동 및 물리 제약을 비활성화합니다.
	3. 캐싱해둔 해시값을 반영해 애니메이션을 중지합니다.

### 4-4. 상호작용 완료

- 대상 테이블의 `OnFinish` 이벤트에 등록해 동작합니다.
	1. 서버에 신호를 보내 테이블 캐싱을 해제합니다.
	2. `StopInteractionRpc` 응답을 받아 이동 및 물리 제약을 비활성화합니다.
	3. 캐싱해둔 해시값을 반영해 애니메이션을 중지합니다.

## 5. CollisionBehaviour

> 플레이어와 아이템의 충돌을 처리하고 동기화하는 역할

### 5-1. 동기화

- OnCollisionEnter 이벤트 메서드를 활용해 충돌을 감지합니다.
	- 이벤트 발생부터 검증, 판정까지 모든 과정은 Server에서만 동작합니다.
- 명시적인 동기화나 응답이 필요한 경우 `RPC`를 호출해 반영합니다.

> **OnTrigger를 사용하지 않은 이유**
> - 단순한 물리 동기화에는 NetworkRigidbody 컴포넌트를 활용하고 있습니다.
> 	- Client 환경에서 강체들을 Kinematic으로 자동 설정해주는 기능
> - 문제는 **OnTrigger는 Kinematic 상태인 강체에도 반응**한다는 것입니다.
> - 물론 `Collider 자체 비활성화`라든지, `detectCollision 해제`라든지, 아예 `충돌 Layer를 변경`한다든지의 안전 장치를 구현해놓긴 했지만, 혹시 모를 **불필요한 연산이나 의도치 않은 충돌 판정을 원천 방지**하고 싶었습니다.

### 5-2. KnockBack

- 플레이어가 **운반 중인 아이템이 있는데**, 날아온 아이템과 충돌했을 때 발동합니다.
	- 아이템이 투척 상태여야하고, 충분한 속력을 유지해야 합니다.
- 충돌한 플레이어에게 `KnockBackRpc`를 보내 넉백 효과를 반영합니다.
- KnockBack은 여러 프레임 동안 유지되는 동작이므로, UniTask를 활용한 비동기 메서드로 구현했습니다.
	- MoveStatus 생명주기에 의존하는 `CancellationToken` 통해 관리

### 5-3. Catch

- 플레이어가 **빈손인데**, 날아온 아이템과 충돌했을 때 발동합니다.
	- 아이템이 투척 상태여야하고, 충분한 속력을 유지해야 합니다.
- 해당 아이템을 플레이어의 운반 위치에 부착합니다.
	- Attach는 서버에서만 호출 가능한 명령으로, 결과는 자동 반영됩니다.
	- 만약 진행 중인 Interact 상호작용이 있었다면, 취소됩니다.