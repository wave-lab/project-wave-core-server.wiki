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
                    "Ballad",
                    "POP",
                    "Acoustic",
                    "Dance",
                    "Hiphop",
                    "R&B/Soul",
                    "Rock",
                    "etc"
                ],
                "mood": [
                    "Exciting",
                    "Mournful",
                    "Romantic",
                    "Sad",
                    "Hip",
                    "Calm",
                    "Groovy",
                    "Dreamy"
                ],
                "_id": "5d25dea265d75d1598e5c440",
                "originTitle": "업로드1",
                "userIdx": 105,
                "coverArtistName": "하리보냠냠",
                "streamCount": 0,
                "likeCount": 1,
                "artwork": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562762905402.jpg",
                "originArtistIdx": 1,
                "originArtistName": "청하",
                "enrollTime": null,
                "songUrl": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562762905454.mp3",
                "songComment": "업업로로드드1",
                "reportCount": 0,
                "rateScore": 0,
                "highlightTime": "0:34",
                "songStatus": 0,
                "uploadDate": "2019-07-10T12:48:34.077Z",
                "deleteTime": "2019-07-17T12:48:34.077Z",
                "rateUserCount": 0
            },
            {
                "genre": [
                    "Ballad",
                    "POP",
                    "Acoustic",
                    "Dance",
                    "Hiphop",
                    "R&B/Soul",
                    "Rock",
                    "etc"
                ],
                "mood": [
                    "Exciting",
                    "Mournful",
                    "Romantic",
                    "Sad",
                    "Hip",
                    "Calm",
                    "Groovy",
                    "Dreamy"
                ],
                "_id": "5d25dea265d75d1598e5c43f",
                "originTitle": "업로드1",
                "userIdx": 105,
                "coverArtistName": "하리보냠냠",
                "streamCount": 0,
                "likeCount": 1,
                "artwork": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562762905402.jpg",
                "originArtistIdx": 1,
                "originArtistName": "청하",
                "enrollTime": null,
                "songUrl": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562762905454.mp3",
                "songComment": "업업로로드드1",
                "reportCount": 0,
                "rateScore": 0,
                "highlightTime": "0:34",
                "songStatus": 0,
                "uploadDate": "2019-07-10T12:48:34.077Z",
                "deleteTime": "2019-07-17T12:48:34.077Z",
                "rateUserCount": 0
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