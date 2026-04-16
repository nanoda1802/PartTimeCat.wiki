## 1. 요약

> [!NOTE] 
> - 스테이지 내 다양한 **오브젝트 간 참조를 보조**하는 중앙 집중형 컨테이너 클래스입니다.
> - 각 오브젝트가 초기화될 때, 자신의 참조를 Hub에 등록합니다.
> - 오브젝트들은 각자 필요한 참조를, 원하는 시점에, `Fetch` 받습니다.
> - Hub가 폐기될 때 모든 등록 정보가 해제됩니다.

## 2. 도입 배경

- 스테이지는 **세 가지 씬**으로 구성된 복합 구조 (Stage + StageUi + Level)
- 각 씬은 각자의 의존성을 해결하기 위한 **자체 스코프를 보유**
	- 다만 StageUi와 Level의 스코프들은, Stage의 스코프를 부모 삼아 정보를 공유

## 3. 문제 상황

### 자식 스코프 간의 격리

- 다른 씬의 인스턴스 간 의존성이 발생했으나, 자식 스코프 간엔 **각자의 정보 공유 불가능** (LifetimeScope 설계 철학)
	- Level 씬의 `StoveTable`은 StageUi 씬의 `ProgressBarProvider`를 필요로 합니다. (요리 진행 상태의 UI 피드백)
	- 하지만 LevelScope 관할인 `StoveTable`은, WidgetUiScope 관할인 `ProgressBarProvider`를 주입받을 수 없습니다.

### 의존성 수요의 지엽성

- 스테이지 요소들은 **서로 다른 시점에, 서로 다른 요소를 요구**
	- A 테이블은 UI Presenter를 요구, B 테이블은 Item Provider를 요구
	- Blue 팀의 ScoreBoard는 Blue 팀의 ScorePresenter 요구
	- 등등
- Parent인 StageScope에 모든 의존성을 등록? → 단일 책임 위배 + 관리 복잡도 상승

### 초기화 시점 차이

- 각 인스턴스가 초기화될 때, 본인의 참조 정보를 담은 메세지 발송하도록 시도
- 시점 불균형 문제로 일부 의존성 해결 실패 → null 참조 예외 빈번
	- ScorePresenter의 메세지 발송 → 같은 씬 소속인 OrderPresenter는 참조 획득
	- 하지만 아직 로드되지 않은 Level 씬의 ServingTable은 메세지 수신 실패
- 게다가 참조 방식이 파편화되면서, 디버깅 난이도 상승

### 도입!

- 초기화 시점이나 순서에 구애받지 않아야 하고
- 스테이지가 시작된 실제 런타임에는 모든 참조 정보가 온전해야 하며
- 스테이지 요소라면 누구든 원할 때 필요한 정보만 획득할 수 있는
- 자체 의존성 컨테이너가 필요하다고 판단!

## 4. 운영 방식

### 초기화

- StageHub가 초기화되는 시점에, 스테이지 전역에 `HubCallMessage`를 발송합니다.
- 구독자의 타입이 메세지의 RequestTypes에 포함된다면, 자신의 참조 정보를 담아 답장합니다.
- StageHub는 각각의 참조 정보를 분류에 맞게 자신의 필드에 캐싱합니다.

> **안전 장치** 
> 만약 StageHub보다 늦게 생성되는 인스턴스라면, 스스로가 초기화될 때 명시적으로 자신의 참조 정보 메세지를 발송합니다. 

### 참조 요청

- 각 정보가 갱신되는 세부 타이밍은 다르지만, 실제 **스테이지 콘텐츠가 개시되기 전에는 모든 정보 수집이 완료**됩니다. (Construct든, Awake든, OnNetworkSpawn이든 무관)
- 제너릭, 또는 매개변수를 활용해 유연하게 요청을 받습니다.
	- `public T FetchProvider<T>() where T : MonoBehaviour, IProvider`
	- `public ScorePresenter FetchScorePresenter(Team team)`
- 요구받은 타입, 또는 팀 정보를 바탕으로 적절한 참조를 `Fetch`해줍니다.


