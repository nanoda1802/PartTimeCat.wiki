## 1. 요약
> [!NOTE] 
> - 플레이어의 네트워크 세션 참가 로직을 담당하는 클래스입니다. (Host 또는 Client)
> - Netcode for GameObjects의 `NetworkBehaviour`를 상속받아 구현했습니다.

## 2. 구현 사항

### 방 생성
- `CreateRoomRequest` 메시지를 수신했을 때 동작
- Host로서 세션에 진입 `NetworkManager.StartHost()`
- 현재는 Relay 서비스와의 연동을 `UniTask.Delay`로 시뮬레이션 중

### 방 참가
- `JoinRoomRequest` 메시지를 수신했을 때 동작
- 메세지의 정보 바탕으로 연결 설정 초기화 `UnityTransport.SetConnectionData()`
- Client로서 세션에 진입 `NetworkManager.StartClient()`
- 현재는 Relay 서비스와의 연동을 `UniTask.Delay`로 시뮬레이션 중

### Host의 세션 초기화
- **기준 씬 변경 :** 네트워크 SceneManagement 통해 Room 씬 로드 → Client 유저는 세션 진입 시 씬 자동으로 Room 로드
- **세션 상태 갱신 :** RoomStatus의 Code 필드에 Relay 서비스에서 발급받은 룸 코드 기록

### 세션 참가실패 케이스 관리
- 실패 이벤트 발생 시, DialogMessage 발송 → DialogPop 에서 메세지 기반으로 사유 피드백 
- `NetworkManager.OnConnectionEvent`와 `NetworkManager.DisconnectReason` 활용

> **`ApprovalManager`**
> - 세션 상황에 따라 Client의 접속 허가를 점검하는 클래스입니다.
> 	- 참가자 수 제한, 중복 ClientId 검증 등등
> 	- NetworkManager의 ConnectionApprovalCallback 활용
> - Host 인스턴스에서만 작동합니다.
> - 만약 참가가 거부되는 경우 DisconnectReason에 사유 텍스트를 할당합니다.