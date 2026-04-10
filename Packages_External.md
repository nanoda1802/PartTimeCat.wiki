### <a href="https://vcontainer.hadashikick.jp/" target="_blank">VContainer</a>

- DI(Dependency Injection) 컨테이너 지원 라이브러리
- `GetComponent`, `Find` 등 MonoBehaviour 의존적인 참조 방식 개선
- LifetimeScope 기반으로 디버깅 경로를 일원화
	- 특정 영역에 속한 모든 오브젝트들의 의존성 일괄 관리
- - -
### <a href="https://github.com/Cysharp/MessagePipe" target="_blank">MessagePipe</a>

 - 인메모리 Pub/Sub 메시징 라이브러리
	 - Pub가 메세지를 발행하면, Sub들은 메세지에 반응해 각자의 로직 실행
 - 스크립트 간의 강한 결합도 감소 (특히 View와 Logic의 분리)
 - 이벤트 기반의 반응형 프로그래밍 구현하기 위함
    - C# 표준 event 보다 빠르고, 메모리 할당 문제도 개선
- - -
### <a href="https://github.com/cysharp/UniTask" target="_blank">UniTask</a>

- Coroutine 및 기본 C# Task 대체 라이브러리
	- 비동기 작업의 상태 관리를 자체 Struct 타입으로 해결 → Heap Allocation 및 Garbage Collection 문제 최소화
- 기존 문법과의 친화성
	- `async/await`나 `CancellationToken` 등 그대로 활용
	- `yield return null`에 대응하는 `UniTask.Yield()` 등의 대체 문법
- - -
### <a href="https://github.com/KyryloKuzyk/PrimeTween" target="_blank">Prime Tween</a>

- View 오브젝트의 애니메이션 연출용 라이브러리
- 구조체 기반 작동 방식 덕에, 다른 트윈 라이브러리 대비 성능적 우위