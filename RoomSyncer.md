## 1. 요약

> [!NOTE] 
> - 세션의 상태 데이터를 관리하고 동기화하는 클래스입니다.
> - 데이터의 쓰기 권한은 Host 플레이어에 부여됩니다.
> - Netcode for GameObjects의 `NetworkBehaviour`를 상속받아 구현했습니다.

## 2. 동기화 대상

### 방 코드
- Netcode의 `NetworkVariable` 활용
- NetworkVariable의 참조 타입 제약 → FixedString32Bytes 타입 활용

### 현재 모드
- Netcode의 `NetworkVariable` 활용
- 커스텀 구조체 SelectedStageInfo의 Mode 프로퍼티 기준

### 선택된 스테이지
- Netcode의 `NetworkVariable` 활용
- 커스텀 구조체 SelectedStageInfo의 StageIndex 프로퍼티 기준

> **`NetworkVariable<T>`**
> - 세션의 **모든 참여자 환경에서 같은 값**으로 동기화되는 변수
> - Netcode 라이브러리에서 지원하는 동기화 전략 중 하나
> - 제너릭 타입 제약이 존재

> **`SelectedStageInfo`**
> - **인터페이스**
> 	- `INetworkSerializable` : 커스텀 네트워크 데이터를 위한 직렬화 인터페이스
> 	- `IEquatable<T>` : 변수의 Dirty State 체크를 위한 Equals() 구현 인터페이스
>- **프로퍼티**
>	- `Mode` : StageMode 타입 (enum)
>	- `StageIndex` : int 타입

## 3. 구현 사항

### 세션 초기 동기화
- Host 유저인 경우 RoomStatus 객체 기반으로 방 코드와 모드, 스테이지 관련 `NetworkVariable`을 초기화
	- NetworkBehaviour의 OnNetworkSpawn 활용 
	- 네트워크 접속 및 상태 데이터 동기화가 완료된 안전한 시점
- 초기 데이터들이 할당된 `InitRoomMessage` 발송
- 메세지 수신한 RoomView의 UI 요소들이 각자 view value를 초기화

### 모드 전환 (Host Only)
- `SwitchModeRequest` 메세지 수신 시 작동
- **상태 갱신 :** `NetwokrVariable`의 현재 값 기준으로 새로운 값 할당 (Coop ↔ Comp)
- **상태 기록 :** RoomStatus의 SelectedStage 프로퍼티 역시 갱신

### 스테이지 선택 (Host Only)
- `SelectStageRequest` 메세지 수신 시 작동
- **상태 갱신 :** `NetwokrVariable`의 현재 값과, 메세지의 ToLeft 값 기준으로 판단
	- ToLeft가 true면, 기존 값에서 인덱스를 1 감소, false면 1 증가시킴
	- 만약 StageList의 범위를 벗어나는 경우 나머지 연산을 통해 인덱스 순환
- **상태 기록 :** RoomStatus의 SelectedStage 프로퍼티 역시 갱신

### 상태 동기화
- `NetworkVariable`들의 OnValueChanged 활용
	- Host 쪽에서 값이 수정되면, Client 쪽에서 해당 이벤트 작동
- 갱신된 프로퍼티에 따라 `SwitchModeRespond` 또는 `SelectStageRespond` 메세지 발송
- 메세지 수신한 RoomView의 UI 요소들이 각자 view value를 갱신

> [!CAUTION]
> - 모든 상태 갱신 로직은 기존 값과 같은 경우에 대한 방어 코드를 포함합니다. (불필요한 대역폭 소모 방지)
> - NetworkVariable은 매 Tick 마다 변화를 체크하고, 값이 변한 경우 동기화 패킷을 발송하기 때문입니다.