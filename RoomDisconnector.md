## 1. 요약

> [!NOTE] 
> - 대기실에서 Home 화면으로의 복귀를 지원하는 클래스입니다.
> - Netcode for GameObjects의 `NetworkBehaviour`를 상속받아 구현했습니다.

## 2. 구현 사항

### Host 유저의 Home 복귀

- LeaveRoomMessage 메세지 수신 시 작동
- RoomStatus 객체의 Members 배열을 순회
	- 현재 참여자들의 연결을 명시적으로 해제 + DisconnectReason 갱신
	- Client 들의 안전한 접속 해제 + 명확한 사유 전달 위함
- 이후 본인의 네트워크 연결 해제 `NetworkManager.ShutDown()`
- 연결이 안전하게 정리될 때까지 기다린 후, Home 씬 로드
	- `async/await` + `UniTask.WaitUntil()` 활용

### Client 유저의 Home 복귀

- LeaveRoomMessage 메세지 수신 시 작동
- 서버에 본인 ClientId를 포함한 Rpc 발송해 연결 해제 요청
- 이후 본인의 네트워크 연결 해제 `NetworkManager.ShutDown()`
- 연결이 안전하게 정리될 때까지 기다린 후, Home 씬 로드
	- `async/await` + `UniTask.WaitUntil()` 활용