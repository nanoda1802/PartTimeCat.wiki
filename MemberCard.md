## 1. 요약

> [!NOTE] 
> - RoomView에 속한 하위 UI 그룹들을 구현한 클래스입니다.
> - SectionBase란 부모 클래스를 상속받으며, 각 기능에 따라 파생됩니다.

## 2. 구현 사항

- RoomMemberCardProvider 객체가 생성될 때 풀링됩니다.  
	- `IObjectPool<RoomMemberCard>` 활용
	- 풀링되는 기본 개수, 풀 최대 크기 등의 데이터는 SO를 통해 관리합니다. `RoomViewData`
- 풀에서 Get될 때, 대상 멤버 오브젝트의 좌표를 받아 위치 정보를 초기화합니다.
	- `MemberCard.UpdatePosition()` : World 좌표를 Screen 좌표로 변환해 캔버스 내 위치를 조정합니다.
- **Icon 이미지**는 해당 참여자의 Host 여부 또는 Ready 상태를 표현합니다.
	- `RoomViewData`에 갱신할 스프라이트들이 매핑된 Dictionary가 존재합니다.
	- key 타입으론 enum인 MemberIconType을 활용합니다.
- **닉네임 갱신**에 유효하지 않은 값이 전달된 경우, `$“Player{ClientId}”` 로 대체하는 안전 장치가 존재합니다.