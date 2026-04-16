## 1. 요약

> [!NOTE] 
> - 스테이지 초기화의 마지막 단계로, 참여자들의 `PlayerObject`를 적정 위치에 생성해주는 클래스입니다.
> - Host 플레이어 환경에서만 동작합니다.

## 2. 구현 사항

### 플레이어 프리펩 관리

- 프리펩 생성과 파괴 시 작동할 `PlayerPrefabHandler` 객체 생성
- LevelInitiator의 생명주기에 맞춰 NetworkManager에 핸들러 등록 및 해제
	- Initialize에서 등록, Dispose에서 등록 해제

> **`PlayerPrefabHandler` 용도**
> - NetworkObject의 스폰과 디스폰에는 기본적으로 Object의 `Instantiate`와 `Destroy` 메서드가 사용되도록 설정돼있습니다.
> - Netcode에선 오브젝트 생성 및 파괴에 대한 커스텀이 필요한 경우, 자체 `PrefabHandler` 클래스를 제작해 등록하도록 제안하고 있습니다.
> - 생성될 플레이어 오브젝트가 **최초 스폰인지, 리스폰인지 구분하는** 과정이 필요했기 때문에 적용했습니다.

### 플레이어 오브젝트 배치 Host Only

- RoomStatus의 Members 배열을 순회하며 각 참여자의 플레이어 오브젝트를 스폰합니다.
- 생성될 위치는 현재 스테이지의 StageData에서 PlayerSpawnPoints 속성을 활용합니다.
    - 해당 참여자의 인덱스를 기준으로 스폰 포인트를 선별합니다.

> **`RoomStatus`**
> - 세션의 상태 데이터를 기록하는 객체
> - Host 플레이어가 보관


