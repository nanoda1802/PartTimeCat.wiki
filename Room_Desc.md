# 1. Room Scene 소개

<img src="https://private-user-images.githubusercontent.com/183837048/577928976-ed5329d6-abcc-4126-b7ef-6148461c9be2.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NzYxNjM3MzksIm5iZiI6MTc3NjE2MzQzOSwicGF0aCI6Ii8xODM4MzcwNDgvNTc3OTI4OTc2LWVkNTMyOWQ2LWFiY2MtNDEyNi1iN2VmLTYxNDg0NjFjOWJlMi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYwNDE0JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MDQxNFQxMDQzNTlaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00NGVmZDU5NWEzOTYxMjU5ZDQxMDBhNzNkMGVjMzA5MDRmNjFiZDIyOWZiYWNiMzJmZjJmMzRmOWFlMDA5Zjc5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.Gvt-qUNinO7yE9qDjRRFTXaJcBVvkWKreLBOaGXcHLo" width="640" height="360"/>

> [!NOTE] 
> - Room 씬은 세션 참여자들이 스테이지를 준비하는 대기실 화면입니다.
> - Host의 주도로 **스테이지를 선택**, 멤버 **편성을 조정**하는 역할을 담당합니다.

## 1-1. 주요 기능

- 참여자들의 아바타 및 정보 표시 (Host 여부, Ready 여부, 닉네임 등)
- 모드 선택 (협동↔경쟁)
- 스테이지 선택
- 방 코드 표시 및 공유
- 플레이어 아바타 변경, 닉네임 설정

## 1-2. 구조 및 설계 (임시)

- 작성 예정

# 2. 주요 스크립트
## 2-1. RoomScope

> [!NOTE] 
> - Room 씬 소속 스크립트들의 의존성을 등록하고 관리하는 클래스입니다.
> - VContainer의 `LifetimeScope`를 상속받아 구현했습니다.

### 주요 의존성

- **로직용 Pure C# 객체**
	- 참여자 정보 UI 오브젝트 풀링 : RoomMemberCardProvider
	- 참여자 아바타 위치 조정 : PointSwapper
- **프리펩 및 SO 인스턴스**
- **`IButtonAction<T>` 구현체 :**  Quick Menu 버튼 클릭 시 실행될 액션 목록
	- RenameAction, CustomizeAction, LeaveAction, …
- **`MessageBroker<T>` :** 스크립트 간 주고 받을 메세지들의 중개자
	- 스테이지 모드 전환 : SwitchModeRequest, SwitchModeRespond
	- 스테이지 선택 : SelectStageRequest, SelectStageRespond
	- 참여자의 준비 상태 전환 : SwitchReadyRequest, SwitchReadyRespond
	- 참여자 정보 UI 제어 : ShowRoomMemberCardMessage, HideMemberCardMessage, MoveMemberCardMessage, UpdateMemberNameMessage

## 2-2. RoomSyncer

> [!NOTE] 
> - 세션의 상태 데이터를 관리하고 동기화하는 클래스입니다.
> - Netcode for GameObjects의 `NetworkBehaviour`를 상속받아 구현했습니다.

### 동기화 대상

- **방 코드**
	- Netcode의 `NetworkVariable` 활용 동기화
	- NetworkVariable의 참조 타입 제약 → FixedString32Bytes 타입 활용
- **현재 모드**
	- Netcode의 `NetworkVariable` 활용 동기화
	- 커스텀 구조체 SelectedStageInfo의 Mode 프로퍼티 기준
- **선택된 스테이지**
	- Netcode의 `NetworkVariable` 활용 동기화
	- 커스텀 구조체 SelectedStageInfo의 StageIndex 프로퍼티 기준

> **`NetworkVariable<T>`**
> - 동일 세션의 **모든 참여자 환경에서 같은 값**으로 동기화되는 변수 타입
> - Netcode 라이브러리에서 지원하는 동기화 전략 중 하나
> - 제너릭 타입 제약이 존재

> **SelectedStageInfo 구조체**
> - **인터페이스**
> 	- `INetworkSerializable` : 커스텀 네트워크 데이터를 위한 직렬화 인터페이스
> 	- `IEquatable<T>` : 변수의 Dirty State 체크를 위한 Equals() 구현 인터페이스
>- **프로퍼티**
>	- `Mode` : StageMode 타입 (enum)
>	- `StageIndex` : int 타입

> [!CAUTION]
> - 모든 NetworkVariable은 기존 값과 같은 경우 갱신하지 않는 방어 코드를 작성했습니다.
> - 불필요한 대역폭 소모를 방지하기 위함입니다.
> - NetworkVariable은 매 Tick 마다 변화를 체크하고, 값이 변한 경우 동기화 패킷을 발송하기 때문입니다.

### 구현 사항

- **세션 초기 동기화**
	- Host 유저인 경우 RoomStatus 객체 기반으로 방 코드와 모드, 스테이지 관련 `NetworkVariable`을 초기화
	- NetworkBehaviour의 OnNetworkSpawn 활용 
		- 네트워크 접속 및 상태 데이터 동기화가 완료된 안전한 시점
	- 초기 데이터들이 할당된 `InitRoomMessage` 발송
	- 메세지 수신한 RoomView의 UI 요소들이 각자 view value를 초기화

- **모드 전환** (Host Only)
	- `SwitchModeRequest` 메세지 수신 시 작동
	- 상태 갱신 : NetwokrVariable의 현재 값 기준으로 새로운 값 할당 (Coop ↔ Comp)
	- 상태 기록 : RoomStatus의 SelectedStage 프로퍼티 역시 갱신

- **스테이지 선택** (Host Only)
	- `SelectStageRequest` 메세지 수신 시 작동
	- 상태 갱신 : NetwokrVariable의 현재 값과, 메세지의 ToLeft 값 기준으로 판단
		- ToLeft가 true면, 기존 값에서 인덱스를 1 감소, false면 1 증가시킴
		- 만약 StageList의 범위를 벗어나는 경우 나머지 연산을 통해 인덱스 순환
	- 상태 기록 : RoomStatus의 SelectedStage 프로퍼티 역시 갱신

- **상태 동기화**
	- NetworkVariable들의 OnValueChanged 활용
		- Host 쪽에서 값이 수정되면, Client 쪽에서 해당 이벤트 작동
	- 갱신된 프로퍼티에 따라 SwitchModeRespond 또는 SelectStageRespond 메세지 발송
	- 메세지 수신한 RoomView의 UI 요소들이 각자 view value를 갱신


## 2-3. RoomMember


## 2-4. RoomMemberSyncer


## 2-5. RoomDisconnector


## 2-6. PointSwapper





















































# Room: 대기실 및 스테이지 설정

본 문서는 프로젝트의 `Room` 씬에서 발생하는 대기실 기능, 스테이지 설정, 멤버 관리 및 네트워크 동기화 로직에 대해 설명합니다.

## 1. Room 씬 개요
`Room` 씬은 플레이어들이 게임 시작 전에 모여 대기하고, 스테이지를 선택하며, 팀을 구성하는 공간입니다. 주로 다음과 같은 기능들을 제공합니다:
- 룸 코드 표시 및 공유
- 룸 멤버들의 아바타 및 정보 표시
- 스테이지 모드(협동/경쟁) 및 스테이지 선택
- 게임 시작 준비 및 시작
- 퀵 메뉴를 통한 설정 및 룸 나가기

## 2. RoomScope.cs
`Room` 씬의 VContainer Lifetime Scope로, 해당 씬에서 필요한 의존성을 주입하고 관리합니다.

### 주요 등록 요소:
- MemberCard UI 오브젝트의 풀링을 담당할 `RoomMemberCardProvider` 객체
- 멤버의 위치 및 팀 변경 로직을 담당할 `PointSwapper` 객체
- **프리펩 및 SO 인스턴스 :** `memberPrefab`, `roomMemberCardPrefab`, `viewData`
- **QuickMenu 액션:** `QuickMenu` 버튼 클릭 시 실행될 액션들을 `IButtonAction` 인터페이스 구현체로 등록 (`RenameAction`, `CustomizeAction`, `TutorialAction`, `SettingsAction`, `LeaveAction` 등)
- **메시지 브로커 (MessagePipe):**
    - `InitRoomMessage`, `LeaveRoomMessage`, `RoomToastMessage`: 룸 초기화, 나가기, 토스트 알림.
    - `SwitchStartMessage`: 게임 시작 가능 여부 알림.
    - `SwitchModeRequest`, `SwitchModeRespond`: 스테이지 모드 전환 요청/응답.
    - `SwitchReadyRequest`, `SwitchReadyRespond`: 준비 상태 전환 요청/응답.
    - `SelectStageRequest`, `SelectStageRespond`: 스테이지 선택 요청/응답.
    - `ShowRoomMemberCardMessage`, `HideMemberCardMessage`, `MoveMemberCardMessage`, `UpdateMemberNameMessage`: 룸 멤버 카드 UI 제어 메시지.

## 3. RoomSyncer.cs (룸 상태 동기화)
`RoomSyncer`는 `NetworkBehaviour`를 상속하여 룸의 전역 상태를 네트워크를 통해 동기화하고 관리합니다.

### 필요 의존성:
- 스테이지 선택에 활용될 SO 인스턴스 `StageListData`
- 세션 상태 동기화 위한 `RoomStatus` 객체
- View 와의 메세지 소통에 활용될 각종 IPublisher, ISubscriber

### 주요 기능:
- **네트워크 변수:** `_sharedCode` (룸 코드)와 `_sharedStageInfo` (선택된 스테이지 정보)를 `NetworkVariable`로 선언하여 모든 클라이언트 간에 자동으로 동기화됩니다.
- **스테이지 모드/선택 요청 처리:** `SwitchModeRequest`와 `SelectStageRequest` 메시지를 구독하여 서버에서 스테이지 모드 전환 및 스테이지 선택 로직을 수행합니다.
- **변경 이벤트 발행:** `_sharedStageInfo.OnValueChanged` 이벤트를 통해 스테이지 모드나 인덱스가 변경될 때 `SwitchModeRespond` 또는 `SelectStageRespond` 메시지를 발행하여 UI 업데이트 등을 트리거합니다.
- **룸 초기화:** `OnNetworkSpawn()` 시 호스트는 `_roomStatus`의 코드를 `_sharedCode`에 할당하고, 모든 클라이언트에게 `InitRoomMessage`를 발행하여 룸 정보를 초기화합니다.

## 4. RoomMemberSyncer.cs (룸 멤버 관리)
`RoomMemberSyncer`는 룸 멤버들의 스폰, 위치 관리, 네트워크 접속/해제 처리를 담당하는 핵심 컴포넌트입니다.

### 주요 기능:
- **멤버 스폰 및 위치 지정:** `MemberPoint` 배열을 사용하여 각 멤버의 스폰 위치와 회전을 관리합니다.
- **Prefab Handler:** `NetworkManager.PrefabHandler`를 통해 `RoomMember` 프리팹의 네트워크 스폰 및 관리를 최적화합니다.
- **연결 이벤트 처리:** `NetworkManager.OnConnectionEvent`를 구독하여 클라이언트가 연결되거나 해제될 때 `AddMember` 또는 `RemoveTargetMember`를 호출하여 룸 멤버를 추가/제거하고, `RoomStatus`에 반영합니다.
- **룸 로드 완료 처리:** 서버의 `OnRoomLoadComplete` 이벤트에서 활성 멤버들을 기반으로 `RoomMember` 오브젝트를 스폰합니다.
- **멤버 위치 교체:** `SwapMember` 기능을 통해 서버에서 룸 멤버들의 위치를 교체하고, 해당 멤버들의 준비 상태를 초기화하도록 RPC를 호출합니다.
- **준비 상태 초기화:** `SwitchModeRequest` 메시지를 구독하여 스테이지 모드 변경 시 호스트가 아닌 멤버들의 준비 상태를 초기화합니다.
- **게임 시작 가능 여부 (`CanStartStage`):** 모든 멤버가 준비되었는지, 그리고 경쟁 모드일 경우 각 팀에 최소 한 명의 멤버가 있는지 확인하여 게임 시작 가능 여부를 판단하고 `SwitchStartMessage`를 발행합니다.