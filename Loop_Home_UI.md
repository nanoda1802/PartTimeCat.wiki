# Room: 대기실 및 스테이지 설정

본 문서는 프로젝트의 `Room` 씬에서 발생하는 대기실 기능, 스테이지 설정, 멤버 관리 등의 UI 작동에 대해 설명합니다.

## 1. Room 씬 개요
`Room` 씬은 플레이어들이 게임 시작 전에 모여 대기하고, 스테이지를 선택하며, 팀을 구성하는 공간입니다. 주로 다음과 같은 기능들을 제공합니다:
- 룸 코드 표시 및 공유
- 룸 멤버들의 아바타 및 정보 표시
- 스테이지 모드(협동/경쟁) 및 스테이지 선택
- 게임 시작 준비 및 시작
- 퀵 메뉴를 통한 설정 및 룸 나가기

## 2. Room UI 요소

`Room` 씬은 여러 UI 섹션으로 구성되어 있으며, 각 섹션은 `SectionBase.cs`를 상속하여 Show/Hide 애니메이션을 공통으로 관리합니다.

### RoomView.cs
- **역할:** `Room` 씬의 모든 UI 섹션을 총괄하고, 룸 멤버 카드 UI의 생명주기와 업데이트를 관리합니다.
- **주요 기능:**
    - `SectionBase` 배열을 통해 `CodeSection`, `ButtonSection`, `SelectionSection`, `ToastSection` 등을 관리합니다.
    - `InitRoomMessage`를 수신하여 각 섹션을 초기화합니다.
    - `RoomMemberCardProvider`를 통해 `RoomMemberCard`를 얻고 해제하며, `ShowRoomMemberCardMessage`, `HideMemberCardMessage`, `MoveMemberCardMessage`, `UpdateMemberNameMessage`를 구독하여 룸 멤버 카드 UI를 동적으로 업데이트합니다.
    - `UniTask`를 이용한 비동기 섹션 Show/Hide 애니메이션을 제공합니다.

### CodeSection.cs
- **역할:** 현재 룸의 입장 코드를 표시하고, 사용자가 클립보드에 코드를 복사할 수 있도록 합니다.
- **주요 기능:** 룸 코드 표시, 클립보드 복사 버튼, 복사 완료 시 `RoomToastMessage` 발행.

### ButtonSection.cs
- **역할:** 룸 내에서 `준비` 및 `시작` 관련 상호작용 버튼을 관리합니다.
- **주요 기능:**
    - `준비` 버튼: 클라이언트가 자신의 준비 상태를 전환할 수 있도록 `SwitchReadyRequest` 메시지를 발행합니다.
    - `시작` 버튼: 호스트만 활성화되며, 모든 클라이언트가 준비되고 팀 구성이 완료되었을 때 `Stage` 씬으로 전환하는 `LoadSceneMessage`를 발행합니다.
    - 스테이지 모드에 따른 버튼 테마 변경 및 `Start` 버튼의 활성화/비활성화 상태를 관리합니다.

### SelectionSection.cs
- **역할:** 스테이지 모드(협동/경쟁) 전환 및 스테이지 선택 UI를 제공합니다.
- **주요 기능:**
    - **모드 전환:** 호스트만 `modeBtn`을 통해 스테이지 모드를 전환할 수 있으며, `SwitchModeRequest` 메시지를 발행합니다.
    - **스테이지 선택:** `prevBtn`, `nextBtn`을 통해 `StageThumbnailBoard`의 스테이지 선택 기능을 호출합니다.
    - 호스트에게만 모드 전환 및 스테이지 선택 버튼이 활성화됩니다.

### StageThumbnailBoard.cs
- **역할:** 선택 가능한 스테이지의 썸네일을 시각적으로 표시하고, 사용자 스와이프 입력을 통해 스테이지를 선택할 수 있도록 합니다.
- **주요 기능:**
    - `IDragHandler` 인터페이스를 구현하여 마우스/터치 드래그를 감지하고 스테이지 스와이프를 처리합니다.
    - `StageListData`로부터 스테이지 썸네일 이미지를 로드하여 표시합니다.
    - 좌우 스와이프 또는 버튼 클릭 시 `SelectStageRequest` 메시지를 발행하여 스테이지 선택을 요청합니다.

### RoomMemberCard.cs
- **역할:** 룸에 참여한 각 멤버의 정보를 UI 카드 형태로 표시합니다.
- **주요 기능:**
    - 멤버의 월드 좌표를 UI 캔버스 좌표로 변환하여 아바타 위에 오버레이합니다.
    - 호스트 아이콘, 준비 상태 아이콘(`체크`/`X`), 멤버 닉네임 등을 표시하고 업데이트합니다.

### ToastSection.cs
- **역할:** 룸 내에서 발생하는 간단한 알림 메시지(토스트)를 화면에 표시합니다.
- **주요 기능:** `RoomToastMessage`를 구독하여 메시지를 표시하고, 일정 시간 후 자동으로 사라지게 합니다.