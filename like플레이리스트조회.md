## like 플레이리스트 조회

| 메소드 | 경로                  | 짧은 설명      |
| ------ | --------------------- | -------------- |
| GET   | /default/like | like플레이리스트에 곡 추가     |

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

#### SUCCESS : like 플레이리스트에 있는 곡 조회 성공

```json
{
    "status": 200,
    "success": true,
    "message": "like 플레이리스트 조회 성공",
    "data" :
}

```
#### FAIL : 서버 오류
```json
{
	"status" : 400,
	"success" : false,
	"message" : "like 플레이리스트 조회 실패"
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