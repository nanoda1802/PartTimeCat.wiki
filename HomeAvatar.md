## 1. 요약
> [!NOTE] 
> - 아바타, 닉네임 등 플레이어 상태 갱신을 시각화하기 위한 클래스입니다.
> - `MonoBehaviour`를 상속받았고, HomeAvatar 오브젝트에 부착했습니다.

## 2. 구현 사항

### 플레이어 상태 갱신
- `AvatarMessage` 메세지를 수신했을 때 동작
- PlayerStatus의 AvatarIndex 필드에 메세지의 정보 기록

### Home 아바타 외형 변경
- `AvatarMessage` 메세지를 수신했을 때 동작
- 외형 변경용 Texture들이 매핑된 SO 객체에 접근
- 메세지의 정보 바탕으로 요청받은 Texture 탐색
- MaterialPropertyBlock 활용해 플레이어 아바타의 SkinnedMeshRenderer 갱신
