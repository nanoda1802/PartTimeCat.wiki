## 1. 요약

> [!NOTE] 
> - Room 씬 소속 스크립트들의 의존성을 등록하고 관리하는 클래스입니다.
> - VContainer의 `LifetimeScope`를 상속받아 구현했습니다.

## 2. 주요 의존성

- **로직용 Pure C# 객체**
	- 참여자 정보 UI 오브젝트 풀링 : RoomMemberCardProvider
	- 참여자 아바타 위치 조정 : PointSwapper

- **프리펩 및 SO 인스턴스**

- **`IButtonAction<T>` 구현체 :**  Quick Menu 버튼 클릭 시 실행될 액션 목록
	- RenameAction, CustomizeAction, LeaveAction, …

- **`MessageBroker<T>` :** 스크립트 간 주고 받을 메세지들의 중개자
	- **스테이지 모드 전환 :** SwitchModeRequest, SwitchModeRespond
	- **스테이지 선택 :** SelectStageRequest, SelectStageRespond
	- **참여자의 준비 상태 전환 :** SwitchReadyRequest, SwitchReadyRespond
	- **참여자 정보 UI 제어 :** ShowMemberCardMessage, HideMemberCardMessage, MoveMemberCardMessage, UpdateMemberNameMessage