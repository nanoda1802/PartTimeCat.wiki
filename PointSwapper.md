## 1. 요약

<img width="525" height="238" alt="Image" src="https://github.com/user-attachments/assets/6c97d401-2855-4ae3-a8a3-5891be1b486c" />

> [!NOTE] 
> - MemberSwap 기능에 관한 입력 시스템 및 로직을 관리하는 클래스입니다.
> 	- `MemberSwap` : 멤버 아바타를 클릭/터치 후 포인터를 이동시켜 멤버 오브젝트의 위치를 변경하는 기능
> - 순수 C# 클래스의 형태로 구현했습니다.

## 2. 구현 사항

### 입력 시스템 관리

- Host 유저인 경우에만 동작
- PointSwapper의 `Initialize` → InputActionAsset 객체 활성화 + InputAction의 이벤트 구독
- PointSwapper의 `Dispose` → InputActionAsset 객체 비활성화 + InputAction의 이벤트 구독 해제

### 오브젝트 감지

- 플레이어의 포인터 위치 (Screen 좌표) 전달
	- UI 오브젝트에 가로막힌 경우 무효
- 포인터 위치 기반으로 SpawnPoint 오브젝트 감지 
	- `Physics.Raycast()` + `Camera.ScreenPointToRay()` 
- 성공 시 out 매개변수로 반환

### 입력 이벤트 기능
#### Press Started

- 포인터 입력이 시작된 경우에 발동
- `Hold Interaction`인 경우에만 동작 (입력이 일정 시간 유지돼야)
- 이미 동작 중이면 취소 (이중 포인터 입력 방지)
- SpawnPoint 감지 → 해당 포인트에 할당된 멤버 오브젝트가 없는 경우 취소
- 감지된 멤버 오브젝트의 위치와 포인터 위치 동기화 시작

#### Press Canceled

- 포인터 입력이 취소된 경우에 발동
- 입력이 취소된 시점의 포인터 위치에서 SpawnPoint 감지
- 감지된 포인트가 있다면, 현재 선택된 멤버 오브젝트를 해당 포인트에 배치
- 감지된 포인트가 없다면, 기존 포인트로 복귀
- 포인트 배치 시, `NetworkTransform.Teleport()` 활용해 부자연스러운 보간 방지

#### Position Performed

- 포인터 입력이 유지되는 동안 발동
- 현재 포인터 위치를 World 좌표로 변환 `Camera.ScreenToWorldPoint()`
- 선택된 멤버 오브젝트의 위치를 변환 좌표와 지속적으로 동기화