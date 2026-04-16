## 1. 요약

> [!NOTE]
> - Table은 Item, Player와 함께 스테이지의 핵심 상호작용 객체 중 하나입니다.
> - 테이블의 상호작용은 크게 `배치 Place/Displace`, `접촉 Contact`, `교류 Interact` 3종으로 분류됩니다.
> 	- 각각 IPlacable, IContactable, IInteractable 인터페이스로 구현합니다.
> - 개별 스크립트의 가벼운 책임을 위해, 상호작용을 중개하는 역할인 Broker류 클래스들이 존재합니다.

## 2. Place / Displace

<img width="454" height="262" alt="Image" src="https://github.com/user-attachments/assets/2cbb4bc6-8c12-4a3f-aad3-adb455f3a8c5" />

> [!NOTE]
> - 아이템을 **올려놓거나 Place**, 올려진 아이템을 **가져가는 Displace** 상호작용입니다.
> - IPlacable 인터페이스를 기반으로, 필요한 Table 클래스에 구현합니다.
> - 아이템을 부착/탈착하는 동작은 `AttachableSlot`과 연계해 구현합니다.

> **`AttachableSlot`**
> - Netcode의 AttachableNode 컴포넌트에 대한 Wrapper 클래스
> - 특정 이벤트 메서드들의 **접근제한자 `protected` 제약을 극복하기 위해 구현**했습니다.
> 	- `AttachableNode.OnAttached()`와 `AttachableNode.OnDetached()`
> 	- `public event Action<Carriable>` 필드인 OnAttach와 OnDetach를 준비하고, 각 이벤트 시점에 Invoke 합니다.

### 2-1. IPlacable

```cs
public interface IPlacable  
{  
    public Carriable PlacedItem { get; }   
    public bool CanPlace(Carriable item, out string rejectMessage);  
    public bool CanDisPlace(out string rejectMessage); 
    public void Place(Carriable item);  
}
```

- **PlacedItem :** 현재 테이블에 올려진 아이템에 접근하는 프로퍼티
- **CanPlace :** 현재 Place가 가능한지 판단하는 메서드, 실패 시 거절 사유 내보내기
	- 대개 `테이블의 상태`나 `대상 아이템의 유형` 등을 점검
- **CanDisPlace :** 현재 Displace가 가능한지 판단하는 메서드, 실패 시 거절 사유 내보내기
- **Place :** 실제 “올려놓기” 로직을 구현
	- 대개 `아이템 캐싱`, `테이블 상태 초기화`, `이벤트 구독`, `시각 효과 활성화` 등을 포함
- Displace는 테이블 입장에선 별도의 조치가 필요하지 않은 관계로 구현하지 않습니다. (플레이어 쪽에서 `Pick()` 해가는 것으로 처리 완료)

### 2-2. PlacementBroker

<img width="200" height="300" alt="Image" src="https://github.com/user-attachments/assets/b9c60fa2-7a3b-46a2-9e55-88a6a0851293" align=’left’/>

> 플레이어와 Placable 테이블 간의 상호작용 중개자

1. **플레이어와 테이블의 상황을 중개자에게 전달합니다.**
	- `CarrierBehaviour carrier` & `IPlacable table`
2. **플레이어가 운반 중인 아이템과 테이블에 올려진 아이템을 기준으로 case를 식별합니다.**
	-  `carrier.CarriedItem` & `table.PlacedItem`
3. **경우에 맞게 적절한 HandleCase 메서드를 호출합니다.**
	- Displace → 테이블에서 플레이어로 아이템을 옮기는 경우
	- Place → 플레이어에서 테이블로 아이템을 옮기는 경우
	- Hold → 식재료 아이템을 Holder 아이템에 보관하는 경우
	- HolderToHolder → Holder 아이템에 보관 중인 식재료를 다른 Holder 아이템으로 옮기는 경우
4. **HandleCase에서 상황 판단과 각종 검증을 진행합니다. 상호작용에 성공한다면 동작을 지시합니다.**
    - 판단과 검증엔 IPlacable의 `CanPlace()` 또는 `CanDisplace()`를 적극 활용합니다.
5. **중개 결과는 BrokerResult 구조체로 반환합니다.**
	- 결과를 판정할 bool 필드와 실패 사유를 할당할 string 필드로 구성

## 3. Contact

<img width="454" height="262" alt="Image" src="https://github.com/user-attachments/assets/e83bdf5c-e066-434c-8bdd-fed601cb93d0" />

> [!NOTE]
> - 유저의 `Press Input`에 트리거되는 **단발성 상호작용**입니다.
> - IContactable 인터페이스를 기반으로, 필요한 Table 클래스에 구현합니다.

### 3-1. IContactable

```cs
public interface IContactable  
{  
    public bool TryContact(Carriable item, out string failMessage);    
    public void RespondTo(CarrierBehaviour carrier) { }  
    public void RespondTo(Ingredient ingredient) { }  
    public void RespondTo(Plate plate, ulong carrierId) { }  
    public void RespondTo(Cookware cookware) { }  
}
```

- **TryContact :** 현재 Contact가 가능한지 판단하는 메서드, 실패 시 사유 내보내기
	- 대개 `테이블의 상태`나 `대상 아이템의 상태` 등을 점검
- **RespondTo :** 실제 상호작용의 로직 구현

> [!CAUTION]
> - 현재 IContactable의 구성은 부족한 점이 많습니다.
> 	1. RespondTo의 무분별한 오버로딩
> 	2. 구현체에서의 제약을 회피하기 위한 빈 구현부 삽입
> - 추후 RespondTo를 단일 메서드로 통합할 예정입니다.

### 3-2. ContactBroker

> 플레이어와 Contactable 테이블 간의 상호작용 중개자

1. **플레이어와 테이블의 상황을 중개자에게 전달합니다.**
	- `CarrierBehaviour carrier` & `IContactable table`
2. **테이블의 접촉 가능 여부를 판단합니다.** `IContactable.TryContact`
	- 실패할 경우 사유가 기록된 BrokerResult 구조체를 반환합니다.
3. **플레이어가 운반 중인 아이템을 기준으로 case를 식별합니다.**
	-  `carrier.CarriedItem`
4. **경우에 맞게 적절한 상호작용을 지시합니다.** `IContactable.RespondTo`
	- 빈손 null / 식재료 Ingredient / 접시 Plate / 조리도구 Cookware
5. **중개 결과는 BrokerResult 구조체로 반환합니다.**
	- 결과를 판정할 bool 필드와 실패 사유를 할당할 string 필드로 구성

## 4. Interact

<img width="454" height="262" alt="Image" src="https://github.com/user-attachments/assets/31d51a4c-d386-4254-9def-5af19e854dc2" />

> [!NOTE]
> - 유저의 `Hold Input`에 트리거되는 **연속성 상호작용**입니다.
> - IInteractable 인터페이스를 기반으로, 필요한 Table 클래스에 구현합니다.
> - 상호작용의 진행도는 `ProgressBar Widget` UI와 연계해 피드백합니다.

### 4-1. IInteractable

```cs
public interface IInteractable  
{  
    public bool IsInteracting { get; }  
    public bool TryInteraction(InteractionBehaviour interactor, out int animParamHash);  
    public void CancelInteraction(InteractionBehaviour interactor);  
    public void FinishInteraction();  
}
```

- **IsInteracting :** 현재 Interact 작동 여부를 판단하는 플래그
	- 주로 테이블의 `_interactorList.Count > 0` 조건을 활용합니다.
- **TryInteraction :** 현재 테이블과의 교류를 시도하고, 가능하다면 상호작용 시작
- **CancelInteraction :** 방해 요인으로 상호작용이 취소된 경우 호출
	- 주로 `Hold Input`의 canceled 이벤트에서 연계됩니다.
- **FinishInteraction :** 상호작용이 안전하게 종료된 경우 호출