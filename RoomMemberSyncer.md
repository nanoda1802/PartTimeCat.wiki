## 1. 요약

> [!NOTE] 
> - 대기실에서의 참여자 현황을 관리하고 동기화하는 클래스입니다. 
> 	- 멤버 아바타를 스폰, 멤버 간 위치 변경, … 
> - Netcode for GameObjects의 `NetworkBehaviour`를 상속받아 구현했습니다.

## 2. 구현 사항

### 멤버 아바타 프리펩 관리

- 아바타 프리펩 생성과 파괴 시 작동할 `RoomMemberPrefabHandler` 객체 생성
- RoomMemberSyncer의 생명주기에 맞춰 NetworkManager에 핸들러 등록 및 해제
	- OnNetworkSpawn에서 등록, OnNetworkDespawn에서 등록 해제

> **`RoomMemberPrefabHandler` 용도**
> - NetworkObject의 스폰과 디스폰에는 기본적으로 Object의 `Instantiate`와 `Destroy` 메서드가 사용되도록 설정돼있습니다.
> - Netcode에선 오브젝트 생성 및 파괴에 대한 커스텀이 필요한 경우, 자체 `PrefabHandler` 클래스를 제작해 등록하도록 제안하고 있습니다.
> - 제 프로젝트에선 생성될 멤버 오브젝트가 **RoomScope의 의존성을 주입**받는 과정이 필요했기 때문에 적용했습니다.

### 신규 멤버 등록 Host Only

- NetworkManager의 OnConnectionEvent 에서 이벤트 타입이 `ClientConnected`인 경우 작동
- 참가 예정 인덱스 계산 (현재 Members 배열에서 비어있는 인덱스 중 최솟값)
- 인덱스 기준으로 스폰 좌표와 회전값 산출
- 신규 멤버의 아바타 스폰 + MemberPoint에 해당 아바타 오브젝트 캐싱
- RoomStatus 객체의 Members 배열에 ClientId 기록 (세션 상태 갱신)

### 연결 해제 멤버 관리 Host Only

- NetworkManager의 OnConnectionEvent 에서 이벤트 타입이 `ClientDisconnected`인 경우 작동
- RoomStatus 객체의 Members 배열에서 대상 멤버의 정보 제거 (세션 상태 갱신)
	- 아바타 디스폰은 자동 (스폰할 때, Disconnect 되면 파괴되도록 설정)

### 모든 멤버의 준비 상태 초기화

- 현재 참여자의 RoomMember 인스턴스 순회하며 준비 상태를 false로 초기화
	- 스테이지 모드가 변경되거나, 멤버 간 위치 변동이 있을 때 호출