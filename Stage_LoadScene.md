## 1. 요약

> [!NOTE] 
> - 스테이지의 **복합 씬들이 순차적으로 로드되는 과정**을 설명한 문서입니다.
> - **StageInitiator :** `Stage` 씬이 로드되면, RoomStatus를 바탕으로, 적절한 `StageUI_*` 씬과 `Level_*` 씬을 Additive로 로드합니다.
> - **LevelInitiator :** `Level` 씬이 로드되면, StageData와 RoomStatus를 바탕으로, 적절한 위치에 플레이어 오브젝트를 스폰합니다.

## 2. 스테이지의 장면 구성

### 2-1. `Stage` 씬

> 스테이지 전역에서 작동해야하는 컴포넌트로 구성

- `Cinemachine Brain` 담당의 Main Camera 오브젝트
- EventSystem 오브젝트
- StageScope 오브젝트 `LifetimeScope`
- StageDisconnector 오브젝트

### 2-2. `StageUi_*` 씬

>4종의 캔버스 + 프레젠터 그룹로 구성

- 각 캔버스는 Widget, Board, Pop, VirtualPad 용도로 구분
- 각 프레젠터는 Board나 Pop 요소와 관련된 로직 보유
- 프레젠터들은 모두 단일 NetworkObject의 자식 오브젝트로 배치
	- 멀티플레이 환경이기 때문에, View 요소들의 동기화를 위해 **통신 기준 필요**

> [!Tip]
>- **Widget :** 월드 좌표와 연동돼 사용자에게 피드백을 주기 위한 소형 UI
>- **Board :** 스크린의 고정 영역을 차지하고 스테이지 현황을 표시하는 UI
>- **Pop :** 평상시엔 비활성화 상태고, 특정 시점 동안만 활성화되는 UI
>- **Virtual Pad :** 모바일 조작용, `On-Screen`류 컴포넌트를 부착한 UI

### 2-3. `Level_*` 씬

> 각 스테이지의 레벨 디자인 요소로 구성

- **로직 관련**
	- LevelScope 오브젝트 `LifetimeScope`
	- 오브젝트 풀링 담당 오브젝트 `ItemProvider<T>`
	- 플레이어 스폰 포인트 오브젝트들 (단순 `Transform`)

- **지형지물**
	- 레벨 디자인에 맞게 조정된 `Cinemachine Camera` 오브젝트
	- 스테이지 테마에 맞게 조정된 `Directional Light`
		- Light Baking 위해 지형지물과 같은 씬에 배치 (추가 예정)
	- Env 오브젝트 (레벨의 배경 오브젝트) 
	- Grid 오브젝트 (자식으로 3종의 `Tilemap` 오브젝트 보유)
		- Tables : 테이블 오브젝트들 배치 (플레이어 상호작용 대상)
		- Props : 스테이지의 지형 오브젝트들 배치
		- Colliders : 단순화된 충돌 영역 오브젝트들 배치

## 3. StageInitiator

### 3-1. 배경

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

### 3-2. 씬 순서

- **Stage → StageUi → Level** 의 순서로 로드 시퀀스가 진행됩니다.
- 씬 배치 오브젝트들의 초기화 순서 및 관계성을 고려해 순서를 배치했습니다.
	- Stage는 스테이지 전역 로직 및 관리자 오브젝트로 구성
	- StageUi는  UI 요소 및 UI 관련 로직 오브젝트로 구성
	- Level는 단순 지형지물 및 런타임 스폰 오브젝트로 구성 (스폰 시 다른 두 씬의 정보를 요구)

### 3-3. 씬 선별

#### StageUi

- StageUi 씬에는 경쟁모드의 `StageUi_Comp`와 협동모드의 `StageUi_Coop` 두 종류가 존재합니다.
- StageInitiator가 주입받은 **RoomStatus에서 현재 모드를 확인**해, 적절한 씬을 선별합니다.

#### Level

- Level 씬들은 `“Level_모드_아이디”`의 네이밍 패턴을 갖고 있습니다.
- **RoomStatus의 SelectedStage 속성을 참고**해, 적절한 씬을 선별합니다.
	- 경쟁 모드의 2번째 스테이지 → “Level_Comp_2” 씬 로드

## 4. LevelInitiator