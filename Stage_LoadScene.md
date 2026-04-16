## 1. 요약

<img width="498" height="253" alt="Image" src="https://github.com/user-attachments/assets/094cbd70-6993-4f22-94dc-5c0c9b637f73" />

> [!NOTE] 
> - 스테이지의 **복합 씬들이 순차적으로 로드되는 과정**을 설명한 문서입니다.
> - **StageInitiator :** `Stage` 씬이 로드되면, RoomStatus를 바탕으로, 적절한 `StageUI_*` 씬과 `Level_*` 씬을 Additive로 로드합니다.
> - **LevelInitiator :** `Level` 씬이 로드되면, StageData와 RoomStatus를 바탕으로, 적절한 위치에 플레이어 오브젝트를 스폰합니다.

## 2. 스테이지의 장면 구성

- **Stage 씬 :** 기본 Active 장면, 전역 로직이나 관리자 오브젝트 등으로 구성
- **StageUi 씬 :** 스테이지의 View 요소들이 동작하는 장면, `StageUi_Comp`와 `StageUi_Coop` 두 종류
- **Level 씬 :** 스테이지의 레벨 디자인 요소들이 배치된 장면, `Level_{Mode}_{Id}` 형태로 작명

## 3. Stage 씬

> 스테이지 전역에서 작동해야하는 컴포넌트

- `Cinemachine Brain` 담당의 Main Camera 오브젝트
- EventSystem 오브젝트
- StageScope 오브젝트 `LifetimeScope`
- StageDisconnector 오브젝트

## 4. StageUi 씬

> 4종의 캔버스 + 프레젠터 그룹

- 각 캔버스는 Widget, Board, Pop, VirtualPad 용도로 구분
- 각 프레젠터는 Board나 Pop 요소와 관련된 로직 보유
- 프레젠터들은 모두 단일 NetworkObject의 자식 오브젝트로 배치
	- 멀티플레이 환경이기 때문에, View 요소들의 동기화를 위해 **통신 기준 필요**

> [!Tip]
>- **Widget :** 월드 좌표와 연동돼 사용자에게 피드백을 주기 위한 소형 UI
>- **Board :** 스크린의 고정 영역을 차지하고 스테이지 현황을 표시하는 UI
>- **Pop :** 평상시엔 비활성화 상태고, 특정 시점 동안만 활성화되는 UI
>- **Virtual Pad :** 모바일 조작용, `On-Screen`류 컴포넌트를 부착한 UI

## 5. Level 씬

> 각 스테이지의 레벨 디자인 요소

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