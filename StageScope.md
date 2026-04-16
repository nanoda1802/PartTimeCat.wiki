## 1. 요약

> [!NOTE] 
> - Stage 씬 소속 스크립트들의 의존성을 등록하고 관리하는 클래스입니다.
> - VContainer의 `LifetimeScope`를 상속받아 구현했습니다.

## 2. 주요 의존성

- **로직용 Pure C# 객체**
	- 스테이지 초기화 및 복합 씬 로드 : StageInitiator
	- 중앙 집중형 참조 관리 : StageHub
	- 스테이지 상태 데이터 : StageStatus
	- 오브젝트 간 상호작용 중개자 : PlacementBroker, ContactBroker

- **프리펩 및 SO 인스턴스**
	- 플레이어 아바타 프리펩
	- 풀링 객체용 SO 데이터 `ProviderData`
	- SFX 목록 SO 데이터 `StageSfxListData`

- **`IButtonAction<T>` 구현체 :**  Quick Menu 버튼 클릭 시 실행될 액션 목록
	- SettingsAction, LeaveAction

- **`MessageBroker<T>` :** 스크립트 간 주고 받을 메세지들의 중개자
	- **스테이지 제어 :** StartStageMessage, EndStageMessage
	- **스테이지 시스템 :** ScoreMessage, AddOrderMessage, RemoveOrderMessage, TimerMessage, PlayerDespawnMessage
	- **StageHub 관련 :** HubCallMessage, IPlacable, IProvider, OrderPresenter, ScorePresenter, CuePresenter 