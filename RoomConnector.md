## 1. 요약
> [!NOTE] 
> - 플레이어의 네트워크 세션 참가 로직을 담당하는 클래스입니다. (Host 또는 Client)
> - Unity Relay 서비스를 통해 P2P 연결을 지원합니다.
> - Netcode for GameObjects의 `NetworkBehaviour`를 상속받아 구현했습니다.

## 2. 구현 사항

### 방 생성
- `CreateRoomRequest` 메시지를 수신했을 때 동작
- Relay 서버를 할당 받고, JoinCode 수령
- Host로서 세션에 진입 `NetworkManager.StartHost()`

### 방 참가
- `JoinRoomRequest` 메시지를 수신했을 때 동작
- 메세지의 Code로 Relay 서버에 참여 시도
- Relay 서버에서 응답한 연결 데이터 바탕으로 설정 갱신 `UnityTransport.SetRelayServerData()`
- Client로서 세션에 진입 `NetworkManager.StartClient()`

### Host의 세션 초기화
- **기준 씬 변경 :** 네트워크 SceneManagement 통해 Room 씬 로드 → Client 유저는 세션 진입 시 씬 자동으로 Room 로드
- **세션 상태 갱신 :** RoomStatus의 Code 필드에 Relay 서비스에서 발급받은 룸 코드 기록

### 세션 참가실패 케이스 관리
- Relay 서비스 연동 로직은 `try-catch`로 감싸 예외 핸들링
- 실패 이벤트 발생 시, DialogMessage 발송 → DialogPop 에서 메세지 기반으로 사유 피드백 
- `NetworkManager.OnConnectionEvent`와 `NetworkManager.DisconnectReason` 활용

> **`AuthManager`**
> - Unity Services를 활성화하고, 연동 로직을 처리하는 클래스입니다.
>    - `AuthenticationService`, `RelayService`
> - 이 클래스가 초기화될 때, 유저는 서비스에 익명 로그인합니다. `AuthenticationService.Instance.SignInAnonymouslyAsync()`
> - Host 유저는 Relay 서버의 할당을 받고 `RelayService.Instance.CreateAllocationAsync()`, 세션 코드를 수령합니다. `RelayService.Instance.GetJoinCodeAsync(serverAlloc.AllocationId)`
> - Client 유저는 코드를 입력해 세션 접속을 시도합니다. `RelayService.Instance.JoinAllocationAsync(joinCode)` 

> **`ApprovalManager`**
> - 세션 상황에 따라 Client의 접속 허가를 점검하는 클래스입니다.
> 	- 참가자 수 제한, 중복 ClientId 검증 등등
> 	- NetworkManager의 ConnectionApprovalCallback 활용
> - Host 인스턴스에서만 작동합니다.
> - 만약 참가가 거부되는 경우 DisconnectReason에 사유 텍스트를 할당합니다.