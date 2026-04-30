## 1. 요약

> [!NOTE]
> - Ingredient는 스테이지의 **식재료**를 담당하는 객체입니다.
> - `Carriable`을 상속해 운반 기능을, `IPreparable`을 구현해 가공 기능을 제공합니다.
> - Item 3종 중 유일하게 던지기 기능이 존재합니다.
> - Network Object Pool 구조 기반으로 효율적으로 관리됩니다. `ItemProvider<T>`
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
	1. Raw → 미가공 상태, 풀에서 꺼낸 시점의 최초 상태
	2. WellDone → 적정 가공 상태, 재료 조합의 필수 조건
	3. OverDone → 과가공 상태, 더이상 상태가 변할 수 없음
- 가공 상태가 변하면, 이전 단계로 돌아갈 수 없습니다. 따라서, OverDone이 돼버린 재료는 폐기해야합니다.
- 스테이지 테마별로, `필수 재료`가 존재합니다. 해당 유형의 재료는 초기 상태가 WellDone으로, 별도의 가공이 필요하지 않습니다. (햄버거 테마 → Bun)
- 현재 가공 상태에 따라 재료 오브젝트의 외형이 갱신됩니다.

### 2-2. 가공 방법

- IPreparable 인터페이스의 `Prepare()`, `OnPrepCompleted()`, `OnOverCooked()` 를 구현합니다.
- 각 아이템에는 가공에 적합한 테이블이 존재합니다. 예를 들어 Tomato라면, ChoppingTable에서 칼질 상호작용이 필요하고, Patty라면, StoveTable에서 가열이 가능합니다.
- 가공이 시작되면 매 프레임 Prepare가 호출되고, _curProgress 가 가산됩니다.
- 아이템별 MaxProgress에 도달하면 가공이 완료되고, 다음 상태로 전환됩니다. (Raw였다면 WellDone으로, WellDone이었다면 OverDone)

## 3. 던지기

- UniTask 기반 비동기 메서드를 통해, 복수 프레임 간 투척 상태를 유지합니다.
- `Throw()` 가 호출되면, 적정 시작점으로 이동 후 Throwing 상태가 됩니다.
- Throwing 동안 전방으로 일정 힘을 지속적으로 받습니다.
- Throwing 상태가 일정 거리 동안 유지됐거나, 외부 영향으로 감속된 경우, Falling 상태가 됩니다.
- Falling 동안은 linearVelocity에 일정 값을 나눕니다.
- Falling 상태에서 외부 요인에 충돌하거나, 현재 속력이 정지 임계점 이하인 경우, 모든 던지기 상태를 종료합니다.

## 4. 동기화

- 위치와 물리 동기화는 부모인 Carriable의 방식을 그대로 따릅니다.
- 재료의 가공 상태가 변할 때마다, 서버에서 RPC를 통해 외형을 갱신합니다.
	- SO인 IngredientData에 외형 정보인 ModelInfo가 보관됩니다.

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

