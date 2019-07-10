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
    "songIdx" : "5d253bf0fb548608a4bd66d9"
}
```

### 응답 바디

#### SUCCESS : history플레이리스트에 곡 추가 성공

```json
{
    "status": 201,
    "success": true,
    "message": "히스토리 추가 성공",
    "data": [
        {
            "songInfo": [
                {
                    "genre": [
                        "g6"
                    ],
                    "mood": [
                        "m6"
                    ],
                    "_id": "5d25a45c812cc6456c344aeb",
                    "originTitle": "이것은제목이다",
                    "userIdx": 103,
                    "coverArtistName": "석영현",
                    "streamCount": 0,
                    "likeCount": 0,
                    "artwork": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562721263387.jpg",
                    "originArtistIdx": 8,
                    "originArtistName": "알라딘",
                    "enrollTime": "2019-07-10T02:39:03.054Z",
                    "songUrl": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562721263403.mp3",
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
            "_id": "5d25bc16ad504a0928ce48f6",
            "userIdx": 74,
            "songIdx": "5d25a45c812cc6456c344aeb",
            "playCount": 1,
            "playTime": "2019-07-10T19:21:08.000Z"
        },
        {
            "songInfo": [
                {
                    "genre": [
                        "g6"
                    ],
                    "mood": [
                        "m6"
                    ],
                    "_id": "5d25a469812cc6456c344aec",
                    "originTitle": "이것은제목이다",
                    "userIdx": 103,
                    "coverArtistName": "석영현",
                    "streamCount": 0,
                    "likeCount": 0,
                    "artwork": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562721263387.jpg",
                    "originArtistIdx": 2,
                    "originArtistName": "알라딘",
                    "enrollTime": "2019-07-10T02:39:03.054Z",
                    "songUrl": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562721263403.mp3",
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
            "_id": "5d25bc31ad504a0928ce48f7",
            "userIdx": 74,
            "songIdx": "5d25a469812cc6456c344aec",
            "playCount": 1,
            "playTime": "2019-07-10T19:21:08.000Z"
        },
        {
            "songInfo": [
                {
                    "genre": [
                        "g6"
                    ],
                    "mood": [
                        "m6"
                    ],
                    "_id": "5d253bf0fb548608a4bd66d9",
                    "originTitle": "이것은제목이다",
                    "userIdx": 103,
                    "coverArtistName": "석영현",
                    "streamCount": 0,
                    "likeCount": 0,
                    "artwork": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562721263387.jpg",
                    "originArtistIdx": 8,
                    "originArtistName": "알라딘",
                    "enrollTime": "2019-07-10T02:39:03.054Z",
                    "songUrl": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562721263403.mp3",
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
            "_id": "5d25beaacb40ab0ac0349a79",
            "userIdx": 74,
            "songIdx": "5d253bf0fb548608a4bd66d9",
            "playCount": 2,
            "playTime": "2019-07-10T19:31:37.000Z"
        }
    ]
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