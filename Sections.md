## 1. 요약

> [!NOTE] 
> - RoomView에 속한 하위 UI 그룹을 구현한 클래스들입니다.
> - SectionBase란 부모 클래스를 상속받으며, 각 기능에 따라 파생됩니다.

## 2. SectionBase

> `Show / Hide` 연출을 중앙에서 관리하기 위한 부모 클래스입니다.

- RoomView에선 SectionBase 타입으로 각 Section 인스턴스를 캐싱합니다.
	- 만약 Section이 추가 또는 제거되더라도 **기존 RoomView 로직엔 영향을 주지 않기 위함**입니다.

## 3. SelectionSection
<img width="245" height="174" alt="Image" src="https://github.com/user-attachments/assets/1ed8bcb7-ea45-4dfe-89bc-12de78a7e302" />

> 모드 전환 버튼과 스테이지 선택 보드를 관리하는 Section입니다. 

- `InitRoomMessage` 메세지의 IsHostPlayer 값에 따라, Section의 조작 권한을 구분합니다.
	- Host 플레이어만 모드나 스테이지를 조정할 수 있습니다.
- 현재 모드에 따라 Section의 테마 색상을 전환합니다.
- `SwitchModeRequest` 메세지를 발송해 모드 전환 로직을 촉발합니다.
- `SwitchModeRespond` 메세지를 받아 시각 정보에 반영합니다.

### StageThumbnailBoard

- SelectionSection의 하위요소로, 선택된 스테이지의 섬네일을 표현합니다. 
- **스와이프 조작** 또는 **버튼 입력**을 통해 스테이지를 변경하는 기능을 제공합니다.
- `SelectStageRequest` 메세지를 발송해 스테이지 변경 로직을 촉발합니다.
- `SelectStageRespond` 메세지를 받아 시각 정보에 반영합니다.

## 4. ButtonSection
<img width="212" height="90" alt="Image" src="https://github.com/user-attachments/assets/276ece61-3a52-42c1-ba40-e99dbfce5853" />

> 준비 버튼 또는 시작 버튼을 관리하는 Section입니다.

- `InitRoomMessage` 메세지의 IsHostPlayer 값에 따라, 활성화할 버튼을 식별합니다.
	- Host 플레이어인 경우 시작 버튼을, Client 플레이어인 경우 준비 버튼을 활성화합니다.
- 현재 모드에 따라 Section의 테마 색상을 전환합니다.
- `SwitchReadyRequest` 메세지를 발송해 준비 상태 전환 로직을 발동합니다.
- `SwitchReadyRespond` 메세지를 받아 시각 정보에 반영합니다.
- `SwitchStartMessage` 메세지를 받아 시작 버튼의 interactable 값을 갱신합니다.
- 시작 버튼에 **Stage 씬을 로드**하는 이벤트 핸들러를 등록합니다.

## 5. CodeSection
<img width="474" height="69" alt="Image" src="https://github.com/user-attachments/assets/bb2c7227-31f1-4116-a535-93857ba0671f" />

> 참가자들에게 현재 세션의 코드를 공유하는 Section입니다.

- `InitRoomMessage` 메세지의 Code 값을 텍스트 정보에 반영합니다.
- 복사 버튼에 **코드 문자열을 클립보드에 복사**하는 이벤트 핸들러를 등록합니다.
	- `GUIUtility.systemCopyBuffer` 활용

## 6. ToastSection

> 세션의 안내 텍스트를 일시적으로 활성화하는 Section입니다.

- 다른 Section과 달리, Show되면 일정 시간 후 자체적으로 Hide됩니다.
	- `async/await`와 `UniTask.Delay()` 활용
- `RoomToastMessage` 메세지를 받으면, 전달받은 안내 텍스트를 반영해 활성화합니다.
	- `“코드가 클립보드에 복사됐습니다.”`, `“1번 멤버가 방을 떠났습니다.”` 같은 안내 메세지들을 표시합니다.