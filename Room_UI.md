## 1. 요약

<img src="https://github.com/user-attachments/assets/35f21fc9-bb0d-496b-90e7-4b462e7b8717" width="640" height="360"/>

> [!NOTE] 
> - Room 씬의 핵심 UI 요소들을 설명하는 문서입니다.
> - 통합 관리 객체인 **RoomView**, 정적 UI 요소인 **Section** 들과, 동적 UI 요소인 **MemberCard**로 구성돼있습니다.

## 2. RoomView 소개

> [!NOTE] 
> - Room 씬의 UI 요소들을 **중앙 관리**하기 위한 클래스입니다.
> - 각 Section 들의 활성화, 비활성화 및 초기화를 담당합니다.
> - MemberCard 객체들을 매핑하고, 추가, 제거, 갱신 명령을 전달합니다.

### Sections 관리

- RoomView가 활성화될 때 Section도 함께 활성화되고, 비활성화도 마찬가지입니다. `ShowSections()` / `HideSections()`
- `InitRoomMessage` 메세지를 수신한 경우, Section들을 순회하며 시각 정보를 갱신합니다.
	- 예를 들어, CodeSection은 방 코드 텍스트를 갱신하고, ButtonSection은 호스트 여부에 따라 활성화할 버튼을 선별합니다.
- `ShowSections()`과 `HideSections()`은 Tween 연출을 상정하고, async 메서드로 구성했습니다.
	- 현재는 `UniTask.Yield()`로 시뮬레이션 중
	- RoomView의 생명주기에 의존하는 `CancellationToken`을 활용해 비동기 메서드를 제어합니다.

### MemberCard 관리

- 모든 MemberCard는 `RoomMemberCardProvider` 객체를 통해 풀링됩니다.
	- 활성화 시 풀에서 Get해오고, 비활성화 시 풀에 Release 합니다.
- 현재 활성화된 MemberCard 들은 캐싱해두고, 비활성화 시 캐싱 해제합니다.
	- 멤버의 **ClientId를 key**로, **MemberCard 인스턴스들을 value**로 하는 Dictionary 필드
- 모든 갱신 로직은 RoomView가 수신한 **메세지에 반응**하는 방식으로 구현했습니다. 
	- 예를 들어, `MoveMemberCardMessage`를 받으면 메세지의 MemberId와 NewPos 프로퍼티를 참고해 MemberCard의 위치를 조정합니다.
- 만약 RoomView가 비활성화되는 경우, 현재 활성화된 모든 MemberCard를 비활성화합니다.