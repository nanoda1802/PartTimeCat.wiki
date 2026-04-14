## 1. 요약

> [!NOTE] 
> - 각 참여자의 상태 데이터를 관리하고 동기화하는 클래스입니다.
> - 데이터의 쓰기 권한은 주로 Owner 플레이어에 부여됩니다. (각 참여자)
> - Netcode for GameObjects의 `NetworkBehaviour`를 상속받아 구현했습니다.

## 2. 동기화 대상

### 참여자 정보 (MemberCard UI)
- Netcode의 `Rpc`와 `NetworkVariable` 병행해 활용
- 세션의 Late-Joiner를 고려해야하는 상황이라면 `NetworkVariable` 활용 (플레이어 아바타, 준비 상태, 닉네임)
- 그렇지 않다면 `Rpc` 활용 (정보 UI의 위치 변동 또는 비활성화)

### 참여자 위치
- Netcode의 `NetworkTransform` 활용
- Host 플레이어의 멤버 스왑 시 자연스러운 연출 적용

> **`Rpc`**
> - 특정 참여자 환경에 원격으로 메서드를 호출하는 기능
> - `SendTo` 열거형 기반으로, 대상이 될 참여자를 조정 가능 
> 	- Everyone, Server, Owner, NotMe, …
> - Netcode 라이브러리에서 지원하는 동기화 전략 중 하나
> - 매개변수 타입 제약이 존재

> **`NetworkVariable<T>`**
> - 동일 세션의 **모든 참여자 환경에서 같은 값**으로 동기화되는 변수
> - Netcode 라이브러리에서 지원하는 동기화 전략 중 하나
> - 제너릭 타입 제약이 존재

## 3. 구현 사항

### 세션 초기 동기화
- Owner 유저인 경우, 자신의 PlayerStatus 객체 기반으로 닉네임과 아바타 관련 `NetworkVariable`을 초기화
	- NetworkBehaviour의 OnNetworkSpawn 활용 
	- 네트워크 접속 및 상태 데이터 동기화가 완료된 안전한 시점
- 이후, 데이터 반영 → 플레이어 아바타 갱신 + 참여자 정보 UI 활성화
	- NetworkBehaviour의 OnNetworkPostSpawn 활용 
	- 씬의 모든 NetworkBehaviour의 Spawn이 확실히 완료된 시점

### 닉네임, 아바타 갱신 (Owner Only)
- 각각 `RenameMessage`, `AvatarMessage` 메세지 수신 시 작동
- 상태 갱신 : 메세지의 정보 기준으로 NetwokrVariable에 새로운 값 할당
- 상태 기록 : PlayerStatus의 Nickname, AvatarIndex 프로퍼티 역시 갱신

### 준비 상태 갱신 (Owner Only)
- `SwitchReadyRequest` 메세지 수신 시 작동
- 상태 갱신 : NetwokrVariable의 현재 값 기준으로 새로운 값 할당 (true ↔ false)
	- 만약 메세지 구조체의 CancelReady 프로퍼티가 true라면 강제로 false 할당

### 참여자 정보 UI 갱신
- `NetworkVariable`들의 OnValueChanged 활용
	- Owner 쪽에서 값이 수정되면, 모든 참여자 쪽에서 해당 이벤트 작동
- 갱신된 프로퍼티에 따라 `SwitchReadyRespond` 또는 `UpdateMemberNameMessage` 메세지 발송
- 메세지 수신한 RoomView에서 ClientId 기반으로 해당 참여자의 MemberCard 오브젝트를 찾아 갱신

### 참여자 정보 UI 비활성화
- 특정 참여자의 연결이 해제되면, Host 유저가 남은 참여자들에게 `Rpc` 호출
	- NetworkBehaviour의 OnNetworkDespawn 활용
	- 네트워크 기반 데이터들이 유지되는 마지막 시점
- 해당 Rpc에서 `HideMemberCardMessage` 메세지 발송
- 메세지 수신한 각 참여자의 RoomView에서, ClientId 기반으로 해당 참여자의 MemberCard 오브젝트를 찾아 비활성화

### 멤버 아바타 동기화
- `NetworkVariable`들의 OnValueChanged 활용
	- Owner 쪽에서 값이 수정되면, 모든 참여자 쪽에서 해당 이벤트 작동
- 외형 변경용 Texture들이 매핑된 SO 객체에 접근
- 동기화된 데이터 바탕으로 요청받은 Texture 탐색
- MaterialPropertyBlock 활용해 멤버 아바타의 SkinnedMeshRenderer 갱신