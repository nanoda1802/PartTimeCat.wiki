# 1. Home Scene 소개

<img src="https://private-user-images.githubusercontent.com/183837048/577817788-c93018ac-2c2e-4d09-a77d-5b6980dbf3e5.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzYxNTA0NzEsIm5iZiI6MTc3NjE1MDE3MSwicGF0aCI6Ii8xODM4MzcwNDgvNTc3ODE3Nzg4LWM5MzAxOGFjLTJjMmUtNGQwOS1hNzdkLTViNjk4MGRiZjNlNS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwNDE0JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDQxNFQwNzAyNTFaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mZjBmMjQ5Y2RiYTAzYTk4YjgzOTc3MTA3Y2ZjMjQyZThkNmEwMzVkMmFmOWJlZmE1YTU4YzZkMDFlZDRlMWIyJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.2erUQv2X5aAaQfQpLcwzeTtBw7S1bb-ywLhEp2uGLRY" width="640" height="360"/>

> [!NOTE] 
> - Home 씬은 사용자가 게임에 처음 접속했을 때 마주하는 초기 화면입니다.
> - CayAway 프로젝트의 **Entry Scene**이자, 네트워크 **세션 진입점** 역할을 담당합니다. 

## 1-1. 주요 기능

- 방 생성 및 참가를 통한 네트워크 세션 접속
- 플레이어 아바타 변경, 닉네임 설정

## 1-2. 구조 및 설계 (임시)
- View 담당 HomeView, DialogPop, QuickMenu
- Logic 담당 RoomConnector 
- 서로 의존 X 
- Message 기반 소통

# 2. 주요 스크립트
## 2-1. HomeScope
> [!NOTE] 
> - Home 씬 소속 스크립트들의 의존성을 등록하고 관리하는 클래스입니다.
> - VContainer의 `LifetimeScope`를 상속받아 구현했습니다.

### 주요 의존성
- `IButtonAction<T>` 구현체 :  Quick Menu 버튼 클릭 시 실행될 액션 목록
	- RenameAction, CustomizeAction, SettingsActions, …
- `MessageBroker<T>` : Home 씬 스크립트 간 주고 받을 메세지들의 중개자
	- 방 생성 및 참여 요청 : CreateRoomRequest, JoinRoomRequest
	- 팝업 UI 제어 : PopUpMessage, PopDownMessage, DialogMessage
	- 플레이어 설정 변경 : AvatarMessage, RenameMessage

## 2-2. RoomConnector
> [!NOTE] 
> - 플레이어의 네트워크 세션 참가 로직을 담당하는 클래스입니다. (Host 또는 Client)
> - Netcode for GameObjects의 `NetworkBehaviour`를 상속받아 구현했습니다.

### 구현 사항
- **방 생성**
    - `CreateRoomRequest` 메시지를 수신했을 때 동작
    - Host로서 세션에 진입 `NetworkManager.StartHost()`
    - 현재는 Relay 서비스와의 연동을 `UniTask.Delay`로 시뮬레이션 중
- **방 참가**
    - `JoinRoomRequest` 메시지를 수신했을 때 동작
    - 메세지의 정보 바탕으로 연결 설정 초기화 `UnityTransport.SetConnectionData()`
    - Client로서 세션에 진입 `NetworkManager.StartClient()`
    - 현재는 Relay 서비스와의 연동을 `UniTask.Delay`로 시뮬레이션 중
- **Host의 초기 세션 동기화**
    - 기준 씬 변경 : 네트워크 SceneManagement 통해 Room 씬 로드 → Client 유저는 세션 진입 시 씬 자동으로 Room 로드
    - 세션 상태 갱신 : RoomStatus의 Code 필드에 Relay 서비스에서 발급받은 룸 코드 기록
- **세션 참가실패 케이스 관리** 
    - 실패 이벤트 발생 시, DialogMessage 발송 → DialogPop 에서 메세지 기반으로 사유 피드백 
    - `NetworkManager.OnConnectionEvent`와 `NetworkManager.DisconnectReason` 활용

## 2-3. HomeView
> [!NOTE] 
> - 현재 씬의 핵심 UI 요소들을 관리하는 클래스입니다.
> - `MonoBehaviour`를 상속받았고, Canvas 오브젝트에 부착했습니다.

### 구현 사항
- Button 이벤트 핸들러 등록 관리 (Create 버튼, Join 버튼)
    - 선택된 버튼에 맞는 타입의 메세지 구조체 Publish
- 화면에 동적 요소 추가하기 위한 루프성 Tween

## 2-4. HomeAvatar
> [!NOTE] 
> - 아바타, 닉네임 등 플레이어 상태 갱신을 시각화하기 위한 클래스입니다.
> - `MonoBehaviour`를 상속받았고, HomeAvatar 오브젝트에 부착했습니다.

### 구현 사항
- **플레이어 상태 갱신**
    - `AvatarMessage` 메세지를 수신했을 때 동작
    - PlayerStatus의 AvatarIndex 필드에 메세지의 정보 기록
- **Home 아바타 외형 변경**
    - `AvatarMessage` 메세지를 수신했을 때 동작
    - 외형 변경용 Texture들이 매핑된 SO 객체에 접근
    - 메세지의 정보 바탕으로 요청받은 Texture 탐색
    - MaterialPropertyBlock 활용해 플레이어 아바타의 SkinnedMeshRenderer 갱신