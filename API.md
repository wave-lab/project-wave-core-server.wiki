# user
| 메소드 | 현재 경로                             | 설명                     |
| ------ | ------------------------------------- | ------------------------ |
| POST   | /user/signup                          | 회원 가입                |
| GET    | /user/emailCheck?email={메일주소}     | 이메일 중복, 유효성 검사 |
| GET    | /user/nicknameCheck?nickname={닉네임} | 닉네임 중복 확인         |
| GET    | /user/signup/originArtist             | 선호 아티스트 전체 조회  |
| POST   | /user/signin                          | 로그인                   |
| POST   | /user/kakaoSignin                     | 카카오로그인             |
# mypage

| 메소드 | 현재 경로            | 설명                             |
| ------ | -------------------- | -------------------------------- |
| GET    | /myPage              | 마이 페이지 조회                 |
| PUT    | /myPage              | 마이 페이지 수정                 |
| GET    | /myPage/artistPage   | 일반 유저가 아티스트 페이지 조회 |
| GET    | /myPage/pointHistory | 포인트 적립 내역 조회            |

# home

| 메소드 | 현재 경로          | 설명                   |
| ------ | ------------------ | ---------------------- |
| GET    | /pl/home/userInfo | 홈의 유저 정보 조회    |
| GET    | /pl/home/playlist | 홈의 플레이리스트 조회 |
| GET    | /pl/top10        | Top10 차트 조회        |

# defaultPlaylists
| 메소드 | 현재 경로          | 설명                          |
| ------ | ------------------ | ----------------------------- |
| POST   | /default/history   | history 플레이리스트 생성     |
| GET    | /default/history   | history 플레이리스트 조회     |
| GET    | /default/rated     | 평가한 곡 플레이리스트 조회   |
| GET    | /default/rateReady | 평가 대기곡 플레이리스트 조회 |
| GET    | /default/like      | 좋아요한 곡 플레이리스트 조회 |
| GET    | /pl/recommend | 추천곡 플레이리스트 조회      |
| GET    | /pl/hits | 적중곡 플레이리스트 조회      |
# customPlaylists
| 메소드 | 현재 경로                   | 설명                        |
| ------ | --------------------------- | --------------------------- |
| GET    | /custom/songs/:playlistIdx  | 플레이리스트 곡 리스트 조회 |
| POST   | /custom/songs               | 플레이리스트에 곡 추가      |
| DELETE | /custom/songs               | 플레이리스트에서 곡 삭제    |
| POST   | /custom/manage              | 플레이리스트 생성           |
| DELETE | /custom/manage/:playlistIdx | 플레이리스트 삭제           |
| GET    | /custom/myPlaylist          | 보관함 플레이리스트 조회    |
# songs
| 메소드 | 현재 경로             | 설명           |
| ------ | --------------------- | -------------- |
| POST   | /songs/upload         | 곡 업로드      |
| POST   | /songs/like           | 곡 좋아요      |
| DELETE | /songs/{songIdx}/like | 곡 좋아요 취소 |
| POST   | /songs/{songIdx}/rate | 곡 평가        |
# search
| 메소드 | 경로                                                         | 설명 |
| ------ | ------------------------------------------------------------ | ---- |
| GET    | /core/search?originArtistName=이름&artistName=이름&originTitle=제목 | 검색 |


# scheduler
| 이름                | 설명        | 작동 시간 |
| ------------------- | ----------- | --------- |
| top10scheduler      | top10 선정  | 매 시간   |
| hitsScheduler       | 적중곡 판단 | 밤 12     |
| rateReadyscheduler  | 평가 대기곡 | 낮 12시   |
| rateStatusScheduler | 평가 적중곡 | 낮 12시   |




