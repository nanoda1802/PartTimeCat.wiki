## 1. 요약

<img width="498" height="253" alt="Image" src="https://github.com/user-attachments/assets/094cbd70-6993-4f22-94dc-5c0c9b637f73" />

> [!NOTE]
> - 스테이지를 구성하는 세 개의 **씬들을 순차적으로 로드**하는 클래스입니다.
> - 대기실에서 설정한 모드와 스테이지 데이터를 바탕으로, 적절한 `UI` 씬과 `Level` 씬을 선별해 로드합니다.

## 2. 구현 의도

- Netcode 환경의 SceneManagement는 **Server/Host 에서 주관**합니다.
- SceneManagement의 주요 이벤트는 `Load`, `LoadComplete`, `LoadEventCompleted` 세 단계가 존재합니다.
- NetworkManager의 SceneManager를 통해, 각 이벤트의 핸들러를 등록할 수 있습니다.

> [!TIP]
> - **`SceneEventType.Load` :** 각 참여자의 로컬 환경에서 씬 로드 시작
> - **`SceneEventType.LoadCompleted` :** 각 참여자의 로컬 환경에서 씬 로드 완료
> - **`SceneEventType.LoadEventCompleted` :** 모든 참여자의 씬 로드 완료

- 따라서, 스테이지의 세 가지 씬은 **순차적으로 로드**돼야 합니다.
- 이미 하나의 씬이 로드 중이라면, **동시에 다른 씬을 로드할 수 없기 때문**입니다.
	- `SceneEventProgressStatus.SceneEventInProgress` 사유로 거부
- OnLoadEventCompleted 이벤트를 활용해, 모든 세션 참여자의 로드 완료를 확인한 후에 다음 씬을 로드했습니다.

## 3. 씬 로드 순서

- **`Stage → StageUi → Level`** 의 순서로 로드 시퀀스가 진행됩니다.
- 씬 배치 오브젝트들의 초기화 순서 및 관계성을 고려해 순서를 배치했습니다.
	- Stage는 스테이지 전역 로직 및 관리자 오브젝트로 구성
	- StageUi는  UI 요소 및 UI 관련 로직 오브젝트로 구성
	- Level는 단순 지형지물 및 런타임 스폰 오브젝트로 구성 (스폰 시 다른 두 씬의 정보를 요구)

## 4. 씬 선별

### StageUi

- StageUi 씬에는 경쟁모드의 `StageUi_Comp`와 협동모드의 `StageUi_Coop` 두 종류가 존재합니다.
- StageInitiator가 주입받은 **RoomStatus에서 현재 모드를 확인**해, 적절한 씬을 선별합니다.

### Level

- Level 씬들은 `“Level_모드_아이디”`의 네이밍 패턴을 갖고 있습니다.
- **RoomStatus의 SelectedStage 속성을 참고**해, 적절한 씬을 선별합니다.
	- 경쟁 모드의 2번째 스테이지 → “Level_Comp_2” 씬 로드

> **`RoomStatus`**
> - 세션의 상태 데이터를 기록하는 객체
> - Host 플레이어가 보관
