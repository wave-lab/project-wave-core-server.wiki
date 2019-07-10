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
    "message": "좋아요 플레이리스트 조회 성공",
    "data": {
        "songList": [
            {
                "genre": [
                    "g6"
                ],
                "mood": [
                    "m6"
                ],
                "_id": "5d25baa414f0f71c24b85133",
                "originTitle": "롤러코스터",
                "userIdx": 103,
                "coverArtistName": "석영현",
                "streamCount": 0,
                "likeCount": 1,
                "artwork": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562721263387.jpg",
                "originArtistIdx": 8,
                "originArtistName": "알라딘",
                "enrollTime": "2019-07-10T02:39:03.054Z",
                "songUrl": "https://project-wave-1.s3.ap-northeast-2.amazonaws.com/Roller+Coaster_%EC%B2%AD%ED%95%98_320k.mp3",
                "songComment": "이것은코멘트이다코멘트는코멘트야",
                "reportCount": 0,
                "rateScore": 100,
                "highlightTime": "1:34",
                "songStatus": 1,
                "uploadDate": "2019-07-10T01:14:24.000Z",
                "deleteTime": "2019-07-17T01:14:24.000Z",
                "rateUserCount": 20
            }
        ],
        "_id": "5d253f23f061683d225ff869",
        "playlistName": "like",
        "playlistComment": "좋아요",
        "userIdx": 105
    }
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