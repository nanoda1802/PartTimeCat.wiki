## 1. 요약

> [!NOTE]
> - Ingredient는 스테이지의 **식재료**를 담당하는 객체입니다.
> - `Carriable`을 상속해 운반 기능을, `IPrepable`을 구현해 가공 기능을 제공합니다.
> - Item 3종 중 유일하게 던지기 기능이 존재합니다.
> - Network Object Pool 구조 기반으로 효율적으로 관리됩니다. `IngredientProvider`
> 	- 풀에서 꺼낼 때, `IngredientType`을 기준으로 외형을 갱신합니다.

## 2. 식재료 가공

### 2-1. 가공 상태

```cs
public enum PrepState  
{  
    Raw, WellDone, OverDone  
}
```

- Ingredient의 가공 상태에는 세 단계가 존재합니다.
	1. **Raw** → 미가공 상태, 풀에서 꺼낸 시점의 최초 상태
	2. **WellDone** → 적정 가공 상태, 재료 조합의 필수 조건
	3. **OverDone** → 과가공 상태, 더이상 상태가 변할 수 없음
- 가공 상태가 변하면, 이전 단계로 돌아갈 수 없습니다. 따라서, OverDone이 돼버린 재료는 폐기해야 합니다.
- 스테이지 테마별로, `필수 재료(RequiredType)`가 존재합니다. 해당 유형의 재료는 초기 상태가 WellDone으로, 별도의 가공이 필요하지 않습니다. (햄버거 테마 → Bun)
- `_data.MaxPrepState`를 통해 재료별 최대 가공 단계를 제한할 수 있습니다.
- 현재 가공 상태에 따라 재료 오브젝트의 외형이 갱신됩니다.

### 2-2. 가공 방법

- `IPrepable`의 `Prepare()`, `OnPrepCompleted()`를 구현하고, Ingredient 전용 `OnOverCooked()`를 추가로 제공합니다.
- 각 아이템에는 가공에 적합한 테이블이 존재합니다. 예를 들어 Tomato라면 ChoppingTable에서 칼질 상호작용이 필요하고, Patty라면 StoveTable에서 가열이 가능합니다.
- 가공이 시작되면 매 프레임 `Prepare()`가 호출되고, `_curProgress`가 가산됩니다.
- `_data.MaxProgress`에 도달하면 가공이 완료되고, 다음 상태로 전환됩니다.
	- Raw → WellDone : `OnPrepCompleted()` 호출
	- WellDone → OverDone : `OnOverCooked()` 호출

## 3. 던지기

- UniTask 기반 비동기 메서드를 통해, 복수 프레임 간 투척 상태를 유지합니다.
- `Throw()`가 호출되면, 지정된 시작점(`originPoint`)으로 텔레포트한 후 Throwing 상태가 됩니다.
- **Throwing** 동안은 `_data.ThrowForce`를 기반으로 전방으로 초기 속도를 부여합니다.
	- `ShouldApplyDamping()` 조건 충족 또는 유효 속도(`ValidVelocityCutOff`) 미달 시 Falling으로 전환합니다.
- **Falling** 동안은 매 5프레임마다 `linearVelocity`에 `_data.DampingRatio`를 곱해 감속합니다.
	- 속도의 sqrMagnitude가 0.5f 이하가 되면 투척 상태를 종료합니다.
- 투척 중 `Attach()`가 호출되면, `CancelThrowing()`으로 CancellationToken을 취소하고 상태를 즉시 정리합니다.

## 4. 동기화

- 위치와 물리 동기화는 부모인 `Carriable`의 방식을 그대로 따릅니다.
- 재료의 가공 상태가 변할 때마다, HasAuthority 측에서 `UpdateModelRpc`를 통해 모든 클라이언트의 외형을 갱신합니다.
	- SO인 `IngredientData`에 상태별 외형 정보인 `ModelInfo`가 보관됩니다.

```cs
[Serializable]  
public struct ModelInfo  
{  
    [SF] private Mesh renderMesh;  
    [SF] private Mesh colliderMesh;  
    [SF] private Vector3 scale;

    public bool IsValid => renderMesh != null && colliderMesh != null && scale != default;
    public Mesh RenderMesh => renderMesh;  
    public Mesh ColliderMesh => colliderMesh;  
    public Vector3 Scale => scale;  
}
```

## 5. IngredientProvider

> [!NOTE]
> - `ItemProvider<Ingredient>`를 상속받아 Ingredient 전용 오브젝트 풀을 관리합니다.
> - 스테이지 데이터를 기반으로 `IngredientType`별 `IngredientData`를 딕셔너리로 보관합니다.

- **RequiredType :** 현재 스테이지의 필수 재료 타입. `StageData`에서 주입받습니다.
- **BakeMeshes :** 스폰 전 모든 재료의 콜라이더 메시를 미리 베이킹합니다.
	- `MeshColliderCookingOptions`를 통해 충돌 정밀도와 성능 간 균형을 설정합니다.
- **GetIngredient :** 풀에서 재료를 꺼내 초기화합니다.
	- 요청한 `IngredientType`에 해당하는 `IngredientData`를 할당합니다.
	- 해당 타입이 `RequiredType`인 경우, 초기 상태를 WellDone으로 설정합니다.
- `IngredientPrefabHandler`를 통해 NetworkObject의 스폰/디스폰을 풀 기반으로 커스텀합니다.
	- `NetworkPrefabInstanceHandlerWithData<IngredientTypePacket>`를 상속해, 스폰 시점에 `IngredientType` 정보를 함께 전달받습니다.
