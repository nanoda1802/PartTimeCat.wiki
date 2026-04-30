## 1. 요약

> [!NOTE]
> - Widget은 스테이지 씬에서 사용되는 **소형 UI 요소**들의 총칭입니다.
> - 월드 공간 오브젝트의 위치를 추종하며, 해당 오브젝트의 상태를 화면에 시각적으로 피드백합니다.
> - 모든 위젯은 `WidgetBase`를 상속받으며, `WidgetProvider<T>`를 통해 오브젝트 풀 기반으로 관리됩니다.
> - 현재 4종의 위젯이 존재합니다.
> 	- `PlatingIconWidget` / `ProgressBarWidget` / `TableAlertWidget` / `ToastWidget`

## 2. WidgetBase

> [!NOTE]
> - 모든 위젯 클래스가 상속받는 부모 클래스입니다.
> - 월드 좌표를 Canvas의 로컬 좌표로 변환해 위젯 위치를 갱신하는 핵심 기능을 담당합니다.

### 2-1. 위치 변환 (UpdatePosition)

```cs
public virtual void UpdatePosition(Vector3 worldPos)
{
    var screenPoint = _mainCam.WorldToScreenPoint(worldPos);

    RectTransformUtility.ScreenPointToLocalPointInRectangle(
        _canvasRectTr,
        screenPoint,
        null,
        out Vector2 localPoint
    );

    WidgetRectTr.anchoredPosition = localPoint;
}
```

1. `Camera.WorldToScreenPoint()`으로 월드 좌표를 스크린 좌표로 변환합니다.
2. `RectTransformUtility.ScreenPointToLocalPointInRectangle()`으로 스크린 좌표를 Canvas 기준 로컬 좌표로 변환합니다.
3. `anchoredPosition`에 적용해 위젯을 정확한 화면 위치에 배치합니다.
- 각 위젯은 `UpdatePosition(worldPos + offset)`으로 오버라이드해, `WidgetData`에 설정된 오프셋을 더해 위치를 보정합니다.

### 2-2. Show / Hide

- **Show :** GameObject를 활성화합니다. 서브클래스에서 등장 Tween을 추가할 수 있습니다.
- **Hide :** GameObject를 비활성화합니다. 서브클래스에서 퇴장 Tween을 추가할 수 있습니다.
- `WidgetProvider`가 풀에서 위젯을 꺼낼 때 `Show()`, 반환할 때 `Hide()`를 호출합니다.

## 3. `WidgetProvider<T>`

> [!NOTE]
> - 위젯 4종 각각의 **오브젝트 풀**을 담당하는 제너릭 베이스 클래스입니다.
> - 제너릭 제약으로 `where T : WidgetBase` 설정이 돼있습니다.
> - `IProvider`를 구현해 `StageHub`에 등록됩니다.

### 풀 구성

- `ObjectPool<T>`를 사용해 위젯 인스턴스를 관리합니다.
- `ProviderData`에서 위젯별 `ProviderInfo`(프리팹, 초기 수량, 최대 수량)를 조회해 풀을 초기화합니다.
- 초기화 시 `DefaultCount`만큼 위젯을 미리 생성한 뒤 풀에 반환합니다.
- 위젯 생성 시 `IObjectResolver.Instantiate()`를 사용해 VContainer DI 주입이 포함된 상태로 인스턴스를 만들어 Canvas 하위에 배치합니다.

### GetWidget / ReleaseWidget

- **GetWidget :** 풀에서 위젯을 꺼내 `UpdatePosition()`으로 초기 위치를 설정한 뒤 반환합니다.
- **ReleaseWidget :** 위젯을 풀에 반환합니다. 내부적으로 `Hide()`가 호출됩니다.

### HubCallMessage 구독

- `StageHub`가 재구성될 때 `HubCallMessage`를 발행합니다.
- Provider는 이를 구독해, 요청 시 자신을 `IPublisher<IProvider>`로 재발행합니다.
- 이를 통해 StageHub가 언제나 최신 Provider 목록을 유지할 수 있습니다.

## 4. 위젯 종류

### 4-1. PlatingIconWidget

> 접시에 플레이팅된 재료의 아이콘을 표시하는 위젯

- `AssignTo(Transform plateTr)` : 추종할 접시의 Transform을 등록합니다.
- `LateUpdate()`에서 매 프레임 접시의 월드 위치를 기반으로 `UpdatePosition()`을 호출합니다.
- `AddIcon(int idx, IngredientType type)` : 지정 슬롯의 아이콘 Image를 활성화하고 `WidgetData`에서 해당 타입의 스프라이트를 조회해 적용합니다.
- `Hide()` 시 추종 Transform을 해제(`Unassign`)하고 모든 아이콘 Image를 비활성화합니다.

### 4-2. ProgressBarWidget

> 아이템 가공 진행률을 표시하는 위젯

- `UpdateProgress(float prevValue, float curValue)` : 진행률을 갱신합니다.
	- `prevValue >= curValue`인 경우 갱신을 건너뜁니다. (진행률 역행 방지)
	- `fillBarImg.fillAmount`에 `Mathf.Lerp(0, 1, curValue)`를 적용합니다.
- `Hide()` 시 `fillAmount`를 0으로 초기화합니다.

### 4-3. TableAlertWidget

> 테이블 상태에 대한 경고를 표시하는 위젯

- `Show()` 시 PrimeTween의 `LoopPunchScale()`로 반복 펀치 스케일 애니메이션을 시작합니다.
- `Hide()` 시 진행 중인 Tween을 `Complete()`로 즉시 종료한 뒤 비활성화합니다.
- Tween이 완료될 때마다 `OnTweenCompleted()`에서 `localScale`을 `Vector3.one`으로 원복합니다.
- 애니메이션 설정은 `WidgetData.AlertTweenSettings`에서 관리합니다.

### 4-4. ToastWidget

> 상호작용 결과 메시지를 화면에 띄우는 위젯

- `SetText(string text, bool isPositive)` : 텍스트와 색상을 설정하고 애니메이션 시퀀스를 시작합니다.
	- `isPositive` 여부에 따라 `WidgetData`에 설정된 긍정/부정 색상을 적용합니다.
	- PrimeTween `AnchorPosY` 시퀀스로 위로 이동하며 페이드아웃합니다.
- 애니메이션이 완료되면 `ReleaseThis()`가 콜백으로 호출됩니다.
	- `StageHub`를 통해 `ToastProvider`를 조회한 뒤, 스스로 풀에 반환합니다.
- `Hide()` 시 진행 중인 시퀀스를 `Complete()`로 즉시 종료합니다.
