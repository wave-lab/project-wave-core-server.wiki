## top10

| 메소드 | 경로        | 설명       |
| ------ | ----------- | ---------- |
| GET    | /pl/home/top10 | top10 조회 |

### 요청 헤더

```json
Content-Type: application/json
```

### 응답 성공

#### top10 조회 성공

```json
{
    "status": 200,
    "success": true,
    "message": "TOP 10 조회",
    "data": [
        [
            {
                "_id": "5d2594753020fb225867a334",
                "top10Category": "장르",
                "top10Name": "힙합",
                "playlistIdx": "5d24c10882b7b11618136b4a",
                "top10Thumbnail": "https://project-wave-1.s3.ap-northeast-2.amazonaws.com/10268465_500.jpg"
            },
            {
                "_id": "5d2595ee3020fb225867a338",
                "top10Category": "장르",
                "top10Name": "발라드",
                "playlistIdx": "5d24c10882b7b11618136b4a",
                "top10Thumbnail": "https://project-wave-1.s3.ap-northeast-2.amazonaws.com/10268465_500.jpg"
            }
        ],
        [
            {
                "_id": "5d2595f63020fb225867a339",
                "top10Category": "분위기",
                "top10Name": "신나는",
                "playlistIdx": "5d24c10882b7b11618136b4a",
                "top10Thumbnail": "https://project-wave-1.s3.ap-northeast-2.amazonaws.com/10268465_500.jpg"
            },
            {
                "_id": "5d2595fd3020fb225867a33a",
                "top10Category": "분위기",
                "top10Name": "우울한",
                "playlistIdx": "5d24c10882b7b11618136b4a",
                "top10Thumbnail": "https://project-wave-1.s3.ap-northeast-2.amazonaws.com/10268465_500.jpg"
            }
        ]
    ]
}
```