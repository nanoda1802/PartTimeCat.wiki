## 1. Stage Scene 요약

<img width="629" height="276" alt="Image" src="https://github.com/user-attachments/assets/81d61490-1aa3-4f43-bfb3-30f531425a58" />

> [!NOTE] 
> - Stage 씬은 사용자가 게임의 **핵심 콘텐츠**를 경험하는 화면입니다.
> - Active 씬인 `Stage`와, Additive 씬인 `StageUi_*`, `Level_*` 로 역할을 분담했습니다.
> 	- `Stage` : 스테이지의 핵심 로직
> 	- `StageUi_*` : 스테이지의 UI 요소 (모드에 따라 다른 씬 활용)
> 	- `Level_*` : 스테이지의 지형지물 (선택된 스테이지에 따라 다른 씬 활용)

## 2. 주요 기능

- 복합 씬 관리
- 스테이지 시스템 관리 `Order, Score, Timer`
- 오브젝트 간 상호작용 중개 `Table, Item, Player`
- Widget류 UI 활용한 사용자 피드백

## 3. 구조 및 설계 (임시)

- 작성 예정