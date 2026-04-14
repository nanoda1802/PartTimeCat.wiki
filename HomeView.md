## 1. 요약

> [!NOTE] 
> - 현재 씬의 핵심 UI 요소들을 관리하는 클래스입니다.
> - `MonoBehaviour`를 상속받았고, Canvas 오브젝트에 부착했습니다.

## 2.구현 사항

- Button 이벤트 핸들러 등록 관리 (Create 버튼, Join 버튼)
    - 선택된 버튼에 맞는 타입의 메세지 구조체 Publish
- 화면에 동적 요소 추가하기 위한 루프성 Tween