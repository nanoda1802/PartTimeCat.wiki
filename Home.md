## 1. 소개

[![시연영상](http://img.youtube.com/vi/QJgOymDuUTg/0.jpg)](https://youtu.be/QJgOymDuUTg)
> 상단의 섬네일 클릭 시 시연 영상의 유튜브 링크로 이동합니다.

- CatAway는 고양이들이 협동/경쟁하며, 밀려오는 주문들을 해결하는 게임입니다.
- Unity 엔진으로 제작했으며, Netcode for GameObjects 라이브러리를 기반으로 멀티플레이를 제공합니다.
- [[네트워크 관련 라이브러리들|Packages_Network]]과, [[유니티 친화적인 오픈소스들|Packages_External]]을 실습하기 위한 개인 프로젝트입니다.
    - 주요 오픈소스로 VContainer, MessagePipe, UniTask, PrimeTween 등을 활용했습니다.
- PC와 Android 환경에서 플레이 가능합니다.

## 2. 플레이루프

> [!NOTE]
> - 씬은 **Home → Room → Stage → Result** 순서로 진행됩니다.

| 씬 | 역할 |
|---|---|
| **Home** | 게임 진입점. 방 생성 및 참가를 통해 세션에 접속합니다. |
| **Room** | 대기실. Host 주도로 모드와 스테이지를 선택하고 멤버 구성을 조정합니다. |
| **Stage** | 핵심 콘텐츠. 제한 시간 내 주문을 처리해 점수를 획득합니다. |
| **Result** | 결과 화면. (문서 작성 예정) |

---

## 3. Home Scene

<img src="https://github.com/user-attachments/assets/19e853b9-b8fe-43e3-960c-e84bb0ad654d" width="320" height="180"/>

> [!NOTE]
> - 프로젝트의 **Entry Scene**이자 네트워크 **세션 진입점**입니다.
> - 방 생성(Host) 또는 참가(Client)를 통해 Room 씬으로 이동합니다.
> - 아바타 외형과 닉네임을 설정할 수 있습니다.
>
> → [[장면 소개|Home_Intro]]

**주요 구성 요소**

- **[[HomeScope]]** : 씬 소속 스크립트들의 의존성 등록 및 관리
- **[[RoomConnector]]** : 방 생성 / 참가 요청 처리 및 세션 초기화
- **[[HomeAvatar]]** : 아바타 외형 갱신 및 플레이어 상태 기록
- **[[HomeView]]** : 버튼 이벤트 핸들러 등록 등 핵심 UI 관리

---

## 4. Room Scene

<img src="https://github.com/user-attachments/assets/35f21fc9-bb0d-496b-90e7-4b462e7b8717" width="320" height="180"/>

> [!NOTE]
> - 스테이지 진입 전 **대기실** 역할을 담당합니다.
> - Host가 모드(협동/경쟁)와 스테이지를 선택하고, 모든 멤버가 준비를 완료하면 게임이 시작됩니다.
> - 참여자의 아바타, 닉네임, 준비 상태 등이 NetworkVariable과 RPC를 통해 실시간으로 동기화됩니다.
>
> → [[장면 소개|Room_Intro]]

**주요 구성 요소**

- **[[RoomScope]]** : 씬 소속 스크립트들의 의존성 등록 및 관리
- **[[RoomSyncer]]** : 방 코드 / 모드 / 스테이지 등 세션 상태 동기화 (Host 권한)
- **[[RoomMemberSyncer]]** : 참여자 아바타 스폰 및 현황 동기화 관리
- **[[RoomMember]]** : 개별 참여자의 닉네임 / 아바타 / 준비 상태 동기화
- **[[RoomDisconnector]]** : Host 또는 Client의 세션 이탈 및 Home 씬 복귀 처리
- **[[PointSwapper]]** : Host가 멤버 아바타 위치를 드래그로 변경하는 기능
- **UI** : [[UI 구성|Room_UI]] (중앙 관리) / [[Sections]] (정적 UI 그룹) / [[MemberCard]] (참여자 정보 카드)

---

## 5. Stage Scene

<img width="310" height="125" alt="Image" src="https://github.com/user-attachments/assets/81d61490-1aa3-4f43-bfb3-30f531425a58" />

> [!NOTE]
> - 플레이어가 게임의 **핵심 콘텐츠**를 경험하는 씬입니다.
> - Active 씬인 `Stage`와 Additive 씬인 `StageUi_*`, `Level_*`이 복합 구성됩니다.
> - Player, Item, Table 세 객체가 서로 상호작용하며 게임플레이를 이룹니다.
>
> → [[장면 소개|Stage_Intro]]

**씬 구성**

| 씬 | 역할 |
|---|---|
| `Stage` | 전역 로직 및 관리자 오브젝트 |
| `StageUi_Coop` / `StageUi_Comp` | Board / Widget / Pop 등 UI 요소 |
| `Level_{Mode}_{Id}` | 레벨 디자인, 지형지물, 아이템/플레이어 배치 |

**시스템**

- **[[StageScope]]** : 씬 소속 스크립트들의 의존성 등록 및 관리 (LevelScope / BoardUiScope / WidgetUiScope 하위 스코프 포함)
- **[[StageHub]]** : 씬 간 참조 격리 문제를 해결하는 중앙 집중형 참조 컨테이너
- **[[씬 로드 시퀀스|Stage_LoadScene]]** : RoomStatus를 기반으로 복합 씬을 순차 로드 → **[[StageInitiator]]** / **[[LevelInitiator]]**

**상호작용 객체**

- **[[Player]]** : 이동/운반/상호작용/충돌을 담당하는 [[Status]] + [[Behaviour]] 구조. 조작 반응성은 Client-Driven, 판정 로직은 Server-Authoritative 전략으로 구분해 동기화
- **[[Item]]** : 플레이어가 운반할 수 있는 객체의 총칭 (`Carriable`). [[Ingredient]](식재료) / [[Plate]](접시) / [[Cookware]](조리도구) 3종으로 분류되며, 네트워크 Object Pool 기반으로 관리
- **[[Table]]** : 아이템 배치 (`Place/Displace`), 단발 접촉 (`Contact`), 연속 상호작용 (`Interact`) 3종의 상호작용을 인터페이스 기반으로 구현. PlacementBroker / ContactBroker가 플레이어와 테이블 간 중개 역할 수행

**UI**

- **[[Board]]** : 스테이지 현황을 표시하는 정보판 (OrderBoard / ScoreBoard / TimerBoard). 서버 Presenter → RPC → 클라이언트 Board 순서로 동기화
- **[[Widget]]** : 월드 오브젝트를 추종하는 소형 UI (PlatingIconWidget / ProgressBarWidget / TableAlertWidget / ToastWidget). WidgetProvider를 통해 Object Pool 기반으로 관리

- - -

## 6. Result Scene
(작성 중입니다...!)