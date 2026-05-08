### <a href="https://docs.unity3d.com/Packages/com.unity.netcode.gameobjects@2.11/manual/index.html" target="_blank">Netcode for GameObjects</a>

- 멀티플레이 구현 코어 패키지
- `Relay`, `Authentication` 등 유니티 UGS(Unity Gaming Services) 부가 기능과의 호환성을 고려하여 채택
- - -
### <a href="https://docs.unity.com/ko-kr/relay" target="_blank">Relay</a>

- 프로젝트 자체 서버 없이도, JoinCode 방식으로 간편하게, 공통 세션 진입점을 제공해주는 서비스
- Host 유저의 Ipv4 주소 직접 연결 방식의 제약 극복하기 위해 도입 (동일 네트워크 환경 제약)
- - -
### <a href="https://docs.unity.com/en-us/authentication" target="_blank">Authentication</a>

- 유저를 식별하고, 개별 프로필이나 게임 진행 정보 등을 관리할 수 있는 서비스
- Relay 서비스에서 플레이어 간 구분하기 위한 필수 조건 + 추후 외부 계정 연동으로 확장 가능한 점 고려해 채택
- - -
### <a href="https://github.com/Unity-Technologies/com.unity.multiplayer.samples.coop/tree/main/Packages/com.unity.multiplayer.samples.coop" target="_blank">Multiplayer Samples Utilities</a>

- 클라이언트 주도(Client-Authoritative) 동기화에 필요한 커스텀 컴포넌트 제공 패키지 (NetCode 연계) 
    - `ClientNetworkTransform`, `ClientNetworkAnimator` 
- 네트워크 지연에 의한 플레이어의 조작 불편을 최소화하기 위해 채택 
- 단, `물리` 및 `점수 산정` 등 서버의 검증이 중요한 로직에선 사용하지 않음
- - -
### <a href="https://docs.unity3d.com/Packages/com.unity.multiplayer.playmode@2.0/manual/index.html" target="_blank">Multiplayer Play Mode</a>

- 에디터 환경에서의 네트워크 기능 테스트를 지원하는 패키지 (NetCode 연계)
- 기존의 프로젝트 클론(PararellSync 등) 방식에 비해 클론 파일의 크기가 작음 → 개발 환경 최적화
- 단일 에디터 내에서 가상 플레이어별 Hierarchy, Inspector, Console 창을 독립적으로 확인 가능 → 디버깅 효율 향상