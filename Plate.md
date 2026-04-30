## 1. 요약

> [!NOTE]
> - Plate는 스테이지의 **식기(접시)**를 담당하는 객체입니다.
> - `Carriable`을 상속해 운반 기능을, `IPrepable`을 구현해 세척 기능을, `IIngredientHolder`를 구현해 플레이팅 기능을 제공합니다.
> - 세척이 완료된 접시(`WellDone`)에만 재료를 담을 수 있습니다.
> - Network Object Pool 구조 기반으로 효율적으로 관리됩니다. `PlateProvider`

## 2. 세척

### 2-1. 세척 상태

- Plate의 `PrepState`는 `WellDone`(깨끗한 상태)과 `Raw`(더러운 상태) 두 단계만 유효하게 사용합니다.
- 풀에서 꺼낸 직후는 `Raw(더러운)` 상태입니다.
- `IsWellPrepped` 프로퍼티가 `true`인 경우에만 재료를 담을 수 있습니다.
- `ClearHolder(beClean: false)` 호출 시 접시가 더럽혀지며, 재료 목록도 함께 초기화됩니다.

### 2-2. 세척 방법

- `IPrepable.Prepare()`를 매 프레임 호출해 `_curProgress`가 가산됩니다.
- `_data.MaxProgress`에 도달하면 `OnPrepCompleted()`가 호출되고, 상태가 `WellDone`으로 전환됩니다.
- 세척이 완료되면 `MakeCleanRpc`를 통해 모든 클라이언트에서 지저분한 외형 모델(`platingModel`)을 비활성화합니다.

## 3. 플레이팅

### 3-1. 재료 보관 조건 (CanHold)

- 아래 조건 중 하나라도 해당하면 보관을 거절합니다.
	1. Ingredient가 `null`이거나 스폰되지 않은 상태
	2. 접시가 더럽거나(`!IsWellPrepped`) 이미 꽉 찬 상태(`IsFull`)
	3. Ingredient가 WellDone 상태가 아닌 경우 (미조리 재료 거절)
	4. 이미 동일한 `IngredientType`이 플레이팅된 경우 (중복 방지)
	5. 마지막 슬롯에 플레이팅하려는데 필수 재료(`RequiredType`)가 아직 없고, 현재 재료도 필수 재료가 아닌 경우

### 3-2. 보관 로직 (Hold)

- Ingredient가 운반 중이라면 먼저 `Detach()`합니다.
- `IngredientProvider.Release()`로 풀에 반환 후 네트워크에서 디스폰합니다.
- `_platingMask`에 비트 플래그로 타입을 추가하고, `_platingList`에도 기록합니다.
- `UpdatePlatingRpc`로 모든 클라이언트에서 플레이팅 외형 메시를 갱신합니다.
- 첫 재료가 담기는 시점에 `ActivateIconRpc`로 플레이팅 아이콘 UI를 활성화합니다.

### 3-3. 초기화 (ClearHolder)

- `beClean` 매개변수로 초기화 후 접시의 상태를 결정합니다.
	- `true` → WellDone(세척 완료), `MakeCleanRpc` 호출
	- `false` → Raw(더러운 상태), `MakeDirtyRpc` 호출
- `_platingMask`와 `_platingList`를 초기화하고, 아이콘 UI를 비활성화합니다.

## 4. 동기화

- 위치와 물리 동기화는 부모인 `Carriable`의 방식을 그대로 따릅니다.
- 플레이팅 상태 변화는 모두 RPC를 통해 모든 클라이언트에 전파합니다.
	- **UpdatePlatingRpc** : `IngredientType` 비트 마스크를 기반으로 `PlateData`에서 메시를 조회해 외형 갱신
	- **MakeCleanRpc** : `platingModel` 오브젝트를 비활성화해 깨끗한 외형으로 전환
	- **MakeDirtyRpc** : 음식물 쓰레기 메시(`FoodWasteMesh`)로 외형을 설정

## 5. UI

- 첫 재료가 담기면 `PlatingIconWidget`을 풀(`PlatingIconProvider`)에서 꺼내 접시에 추종하도록 할당합니다.
- 재료가 추가될 때마다 `UpdateIconRpc`를 통해 해당 슬롯의 아이콘을 갱신합니다.
- `ClearHolder` 호출 시 `DeactivateIconRpc`로 위젯을 풀에 반환합니다.
- 모든 UI 처리는 RPC를 통해 모든 클라이언트에서 동일하게 실행됩니다.

## 6. PlateProvider

> [!NOTE]
> - `ItemProvider<Plate>`를 상속받아 Plate 전용 오브젝트 풀을 관리합니다.
> - `PlatePrefabHandler`를 통해 NetworkObject의 스폰/디스폰을 풀 기반으로 커스텀합니다.

- **HasInactivePlate :** 현재 풀에 대기 중인 Plate가 있는지 확인하는 프로퍼티
- **GetPlate :** 풀에서 접시를 꺼내 지정 위치로 이동시킵니다.
- Ingredient와 달리 별도의 타입 분류가 없어 초기화 과정이 단순합니다.
