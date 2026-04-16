## 1. 요약
> [!NOTE] 
> - Home 씬 소속 스크립트들의 의존성을 등록하고 관리하는 클래스입니다.
> - VContainer의 `LifetimeScope`를 상속받아 구현했습니다.

## 2. 주요 의존성

- **`IButtonAction<T>` 구현체 :**  Quick Menu 버튼 클릭 시 실행될 액션 목록
	- RenameAction, CustomizeAction, SettingsActions, …
- **`MessageBroker<T>` :** 스크립트 간 주고 받을 메세지들의 중개자
	- **방 생성 및 참여 요청 :** CreateRoomRequest, JoinRoomRequest
	- **팝업 UI 제어 :** PopUpMessage, PopDownMessage, DialogMessage
	- **플레이어 설정 변경 :** AvatarMessage, RenameMessage