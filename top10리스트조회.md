## top10 리스트 조회

| 메소드 | 경로      | 짧은 설명         |
| ------ | --------- | ----------------- |
| GET    | /pl/top10 | top10 리스트 조회 |

### 요청 헤더

```json
Content-Type: application/json
Authorization: Json Web Token (선택)
```

### 응답 바디

#### 검색 성공

```json
{
    "status": 200,
    "success": true,
    "data": [
        [
            {
                "_id": "5d2623a43529312714c5aa34",
                "top10Category": "장르",
                "top10Name": "Ballad",
                "checkTime": "2019-07-10T17:42:56.000Z",
                "playlistIdx": "5d2623a43529312714c5aa33",
                "top10Thumbnail": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562761436466.jpg"
            },
            {
                ..배열..
            }
            {
                "_id": "5d2623a63529312714c5aa52",
                "top10Category": "분위기",
                "top10Name": "Dreamy",
                "checkTime": "2019-07-10T17:42:56.000Z",
                "playlistIdx": "5d2623a63529312714c5aa51",
                "top10Thumbnail": "https://simjus3.s3.ap-northeast-2.amazonaws.com/1562761966719.jpg"
            }
        ]
    ]
}
```
#### INTERNAL SERVER ERROR

```json
{
    "status": 500,
    "success": false,
    "message": "INTERNAL SERVER ERROR",
}
```
------