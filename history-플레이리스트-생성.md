Welcome to the WAVE api Server wiki!
## 곡 좋아요

| 메소드 | 경로                  | 짧은 설명      |
| ------ | --------------------- | -------------- |
| DELETE   | /songs/{songIdx}/like | 곡 좋아요 취소     |

### 요청 헤더

```json
Content-Type: application/json
Authorization: Jwt Token Value
```

### 요청 바디

```json
{}
```

### 응답 바디

#### SUCCESS : 좋아요 취소 성공

```json
{
    "status": 200,
    "success": true,
    "message": "좋아요 취소",
}
```
#### SUCCESS : 이미 좋아요 취소 상태

```json
{
    "status": 204,
    "success": true,
    "message": "이미 좋아요 취소 상태입니다."
}
```
#### FAIL :  파라미터 값 오류
```json
{
	"status" : 400,
	"success" : false,
	"message" : "유효하지 않은 곡입니다."
}
```
#### FAIL : 서버 오류
```json
{
	"status" : 400,
	"success" : false,
	"message" : "좋아요 취소 실패"
}
```
#### 비회원일 경우

```json
{
    "status": 403,
    "success": true,
    "message": "로그인을 해 주세요"
}
```
#### 토큰 검증 실패

```json
{
    "status": 403,
    "success": true,
    "message": "access denied"
}
```
------
API 명세서

BASE URL : wave-studio.ml:3000/api/

* [`URI` - URI](URI)

* [`/user/*` - 회원 관리](https://github.com/wave-lab/project-wave-server/wiki/회원-관리)
* [`/home/*` - 홈 화면](https://github.com/wave-lab/project-wave-core-server/wiki/홈-화면)
* [`/mypage/*` - 사용자 페이지 조회](https://github.com/wave-lab/project-wave-core-server/wiki/사용자-페이지-조회)
* [`/search` - 검색](검색)
* [`/songs/*`- 곡 관리](https://github.com/wave-lab/project-wave-core-server/wiki/%EA%B3%A1-%EA%B4%80%EB%A6%AC)
* [`/playlists/*` - 플레이리스트 관리](https://github.com/wave-lab/project-wave-core-server/wiki/%ED%94%8C%EB%A0%88%EC%9D%B4%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EA%B4%80%EB%A6%AC)
* [`/default/*` - 기본플레이리스트 관리](기본플레이리스트관리)