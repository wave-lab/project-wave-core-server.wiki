## history 플레이리스트 생성

| 메소드 | 경로                  | 짧은 설명      |
| ------ | --------------------- | -------------- |
| POST   | /default/history | history플레이리스트에 곡 추가     |

### 요청 헤더

```json
Content-Type: application/json
Authorization: Jwt Token Value
```

### 요청 바디

| 이름     | 자료형           | 설명        |
| :---------: | :--------------: | :---------: |
| songIdx | String | song의 _id값 |

```json
{
    "songIdx" : "5d1ce6ca8189b5312878a1d2"
}
```

### 응답 바디

#### SUCCESS : history플레이리스트에 곡 추가 성공

```json
{
    "status": 200,
    "success": true,
    "message": "히스토리 추가 성공",
    "data" :
}
```
#### FAIL : 파라미터 값 오류

```json
{
    "status": 400,
    "success": false,
    "message": "유효하지 않은 곡 입니다."
}
```
#### FAIL : 서버 오류
```json
{
	"status" : 400,
	"success" : false,
	"message" : "히스토리 추가 실패"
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