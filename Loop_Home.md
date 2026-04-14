# Home Scene 소개

> [!NOTE] 
> - Home 씬은 사용자가 게임에 처음 접속했을 때 마주하는 초기 화면입니다.
> - CayAway 프로젝트의 **Entry Scene**이자, 네트워크 **세션 진입점** 역할을 담당합니다. 

## 1. 주요 기능

- 방 생성 및 참가를 통한 네트워크 세션 접속
- 플레이어 아바타 변경, 닉네임 설정

## 2. 구조 및 설계 (임시)
View 담당 HomeView, DialogPop, QuickMenu
Logic 담당 RoomConnector 
서로 의존 X 
Message 기반 소통

HomeScope 기준 의존성 관리

## 3. 주요 스크립트
### HomeScope
- Home 씬 소속 스크립트들의 의존성 등록 및 관리
- LifetimeScope 상속 (VContainer 링크)
#### 주요 의존성
- `IButtonAction<T>` 구현체 :  `Quick Menu` 버튼 클릭 시 실행될 액션 목록
	- RenameAction, CustomizeAction, SettingsActions, …
- `MessageBroker<T>` : Home 씬 스크립트 간 주고 받을 메세지들의 중개자
	- 방 생성 및 참여 요청 : CreateRoomRequest, JoinRoomRequest
	- 팝업 UI 제어 : PopUpMessage, PopDownMessage, DialogMessage
	- 플레이어 설정 변경 : AvatarMessage, RenameMessage
- - -
## 1. Home 씬 개요
`Home` 씬은 사용자가 게임에 처음 접속했을 때 마주하는 초기 화면입니다. 이 씬에서는 주로 다음 기능들을 제공합니다:
- 방 생성 및 참여를 통한 네트워크 세션 접속
- 플레이어 아바타 및 닉네임 설정
- 퀵 메뉴를 통한 설정 및 게임 종료

## 2. HomeScope.cs
`Home` 씬의 VContainer LifetimeScope로, 해당 씬에서 필요한 의존성을 주입하고 관리합니다.

### 주요 등록 요소:
- **데이터:** 홈 씬의 UI 관련 데이터가 포함된 SO 인스턴스 (`HomeViewData`)
- **QuickMenu 액션:** `QuickMenu` 버튼 클릭 시 실행될 액션들을 `IButtonAction` 인터페이스 구현체로 등록 (`RenameAction`, `CustomizeAction`, `TutorialAction`, `SettingsAction`, `ExitAction`)
- **메시지 브로커 (MessagePipe):**
    - `CreateRoomRequest`, `JoinRoomRequest`: 방 생성 및 참여 요청 메시지.
    - `PopUpMessage`, `PopDownMessage`, `DialogMessage`: 공통 팝업 시스템 제어 메시지.
    - `AvatarMessage`: 아바타 변경 요청 메시지.

## 3. RoomConnector.cs
`Home` 씬의 핵심 네트워크 접속 관리 컴포넌트입니다. 플레이어의 방 생성 및 참여 요청을 처리하고, 네트워크 연결 상태를 관리합니다.

### 필요 의존성
- 네트워크 세션 연결에 필요한 `NetworkManager`, `UnityTransport` 컴포넌트 
- 세션의 상태 데이터를 관리할 `RoomStatus` 객체
- View에서 보내줄 메세지에 대한 ISubscriber (CreateRoomRequest, JoinRoomRequest, ...)

### 주요 기능:
- **방 생성 (`CreateRoom`):**
    - `CreateRoomRequest` 메시지를 수신했을 때 동작합니다.
    - 임시로 룸 코드를 생성하고 (`_roomStatus.Code`), `NetworkManager.StartHost()`를 호출하여 호스트로서 세션에 진입합니다.
    - (현재) 릴레이 서버와의 연동은 `UniTask.Delay`를 통해 시뮬레이션 중입니다.
- **방 참여 (`JoinRoom`):**
    - `JoinRoomRequest` 메시지를 수신했을 때 동작합니다.
    - 메세지에 포함된 정보를 바탕으로, `UnityTransport.SetConnectionData()`를 사용하여 연결 데이터를 설정합니다.
    - `NetworkManager.StartClient()`를 호출하여 클라이언트로 접속을 시도합니다.
    - (현재) 릴레이 서버와의 연동은 `UniTask.Delay`를 통해 시뮬레이션 중입니다.
- **연결 이벤트 처리 (`OnConnection`):**
    - `NetworkManager.OnConnectionEvent`를 구독하여 클라이언트 연결 및 연결 해제 이벤트를 처리합니다.
    - 접속 성공 시 호스트가 RoomStatus에 새로운 참여자 정보를 갱신합니다.
    - 접속 실패 시 `NetworkManager.DisconnectReason`을 포함한 `DialogPop` 메시지를 발행하여 사용자에게 피드백을 제공합니다.
- **씬 전환:** 호스트로 네트워크 접속 시, `OnNetworkSpawn()`에서 `LoadSceneMessage`를 발행하여 `Room` 씬으로 전환을 요청합니다.

## 4. HomeAvatar.cs
`Home` 씬에서 플레이어의 아바타를 표시하고 변경을 처리하는 컴포넌트입니다.

### 필요 의존성
- 외형 변경에 활용될 Material 들이 매핑된 SO 인스턴스 `AvatarData`
- 플레이어의 상태 데이터를 관리할 `PlayerStatus` 객체
- View에서 보내줄 메세지에 대한 ISubscriber (AvatarMessage, ...)

### 주요 기능:
- **아바타 변경:** `AvatarMessage` 메시지를 구독하여 아바타 변경 요청을 수신합니다.
- `AvatarData.ChangeAvatar()` 메서드를 호출하여 `SkinnedMeshRenderer`의 아바타 모델을 업데이트하고, `PlayerStatus`에 변경된 아바타 인덱스를 반영합니다.

## 5. Home UI 요소 (HomeView.cs)

`HomeView.cs`는 `Home` 씬의 메인 UI를 담당하며, 사용자 입력을 받아 네트워크 접속 로직을 트리거합니다.

### 주요 기능:
- **방 생성/참여 버튼:** `createRoomBtn`과 `joinRoomBtn`을 통해 사용자가 방을 생성하거나 기존 방에 참여할 수 있는 UI를 제공합니다.
- **버튼 애니메이션:** `TweenHandler`를 활용하여 버튼에 주기적인 흔들기 애니메이션을 적용하여 시각적 흥미를 유발합니다. (`ShakeButton` 트윈)
- **방 생성 요청:** `createRoomBtn` 클릭 시 `CreateRoomRequest` 메시지를 발행하고, `DialogPop`을 이용한 대기 다이얼로그를 표시합니다.
- **방 참여 요청:** `joinRoomBtn` 클릭 시 `DialogPop`을 통해 룸 코드 입력용 다이얼로그를 표시합니다.
- **팝업 연동:** `PopUpMessage`와 `DialogMessage`를 발행하여 `Shared`의 팝업 시스템(`DialogPop`)과 연동하여 사용자에게 정보 입력 및 피드백을 제공합니다.