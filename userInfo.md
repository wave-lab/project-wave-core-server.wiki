## 홈 화면 유저 정보

| 메소드 | 경로          | 설명              |
| ------ | ------------- | ----------------- |
| GET    | /home/userInfo | 홈 화면 유저 정보 |

### 요청 헤더

```json
Content-Type: application/json
Authorization: Jwt Token Value
```

### 응답 바디

#### 응답 성공

##### 홈 화면 상단 유저 정보 조회 성공
```json
{
    "status": 200,
    "success": true,
    "message": "성공",
    "data": [
        {
            "nickname": "waveYEJIN",
            "hitSongCount": 72,
            "rateSongCount": 5,
            "totalPoint": 8400
        }
    ]
}
```

#### 응답 실패

##### 토큰 검증 실패

```json
{
    "status": 403,
    "success": false,
    "message": "토큰값이 존재하지 않습니다."
}

```

##### 비회원일 경우
```json
{
    "status": 404,
    "success": false,
    "message": "토큰과 일치하는 유저가 없습니다."
}
```