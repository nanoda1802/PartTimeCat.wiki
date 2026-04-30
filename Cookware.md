## 1. 요약

> [!NOTE]
> - Cookware는 스테이지의 **조리도구**를 담당하는 객체입니다.
> - `Carriable`을 상속해 운반 기능을, `IIngredientHolder`를 구현해 재료 보관 기능을 제공합니다.
> - `AttachableSlot` 기반으로 재료를 부착해 보관하며, 내부 슬롯에 Ingredient 오브젝트가 실제로 부착됩니다.
> - Network Object Pool 구조 기반으로 효율적으로 관리됩니다. `CookwareProvider`

## 2. 재료 보관

### 2-1. AttachableSlot 연동

- Cookware는 `AttachableSlot` 컴포넌트를 내부에 포함합니다.
- `OnSlotAttached` / `OnSlotDetached` 이벤트를 통해 슬롯 부착/탈착 상태를 감지합니다.
	- **OnSlotAttached** : 부착된 아이템이 `Ingredient`인 경우, 로컬 위치를 초기화하고 `HeldIngredient`로 캐싱합니다.
	- **OnSlotDetached** : `HeldIngredient`를 null로 초기화합니다.
- `HasIngredient` 프로퍼티는 `_holderSlot.HasAttachments`와 `HeldIngredient`가 모두 유효할 때 `true`입니다.

### 2-2. 재료 보관 조건 (CanHold)

- 아래 조건 중 하나라도 해당하면 보관을 거절합니다.
	1. Ingredient가 `null`이거나 스폰되지 않은 상태
	2. 이미 보관 중인 재료가 있는 경우 (`HasIngredient`)
	3. `holdableIngredientType` 비트 마스크에 포함되지 않는 타입인 경우
	4. 이미 최대 가공 상태(`IsMaxPrepped`)인 재료는 투입 불가

### 2-3. 보관 및 해제

- **Hold :** Ingredient가 운반 중이라면 먼저 `Detach()`한 뒤, `_holderSlot`에 `Attach()`합니다.
- **ClearHolder :** 보관 중인 Ingredient를 `Detach()`하고, `IngredientProvider`를 통해 풀에 반환 후 디스폰합니다.
	- `beClean` 매개변수를 수신하지만, Cookware는 세척 개념이 없으므로 실질적으로 활용하지 않습니다.

## 3. holdableIngredientType

```cs
[SF] private IngredientType holdableIngredientType = IngredientType.Patty;
```

- SerializeField로 노출돼있어, Inspector에서 보관 가능한 재료 타입을 비트 플래그로 조합해 설정합니다.
- `IsAvailableType()`에서 `HasFlag()`로 보관 가능 여부를 판단합니다.
- 기본값은 `Patty`이며, 조리도구의 종류에 따라 허용 타입을 다르게 설정할 수 있습니다.

## 4. CookwareProvider

> [!NOTE]
> - `ItemProvider<Cookware>`를 상속받아 Cookware 전용 오브젝트 풀을 관리합니다.
> - `CookwarePrefabHandler`를 통해 NetworkObject의 스폰/디스폰을 풀 기반으로 커스텀합니다.

- **GetCookware :** 풀에서 조리도구를 꺼내 지정 위치로 이동시킵니다.
- Plate와 마찬가지로 별도의 타입 분류가 없어 초기화 과정이 단순합니다.
