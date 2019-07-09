# API

### users

| 메소드 | 현재 경로                        | 경로                                                         | 설명                            |
| ------ | -------------------------------- | ------------------------------------------------------------ | ------------------------------- |
| POST   | /user/signup                     | /singup                                                      | 회원 가입                       |
| GET    | /user/signup/originArtist        | /search?originArtistName=이름                                | 회원가입중 선호 아티스트 검색   |
| POST   | /user/signin                     | /signin                                                      | 로그인                          |
| POST   | /user/kakao-login                | /kakao-login                                                 | 카카오로그인                    |
| POST   | /user/email-check                | /email-check                                                 | 이메일 중복 확인                |
| POST   | /user/email-check/authentication | 이메일 중복 확인시 인증코드 클라이언트 전송, 클라이언트에서 인증번호 확인 | 인증번호 확인                   |
| GET    | /user/nickname-check             | /users?nikcname={닉네임}                                     | 닉네임 중복 확인                |
| POST   | /user/add-originArtist           | /originArtist                                                | originArtist 추가               |
| GET    | /user/mypage                     | /users/{userIdx}                                             | 마이페이지 조회                 |
| GET    | /user/mypage/artist              | /users/{userIdx}                                             | 일반유저가 아티스트 프로필 조회 |
| PUT    | /user/mypage                     | /users/{userIdx}                                             | 마이페이지 수정                 |
| GET    | /rate-count                      | /rate-count                                                  | 사용자가 평가한 곡 개수 조회    |
| GET    | /point-histroy                   | /point-history                                               | 내 포인트 내역 조회             |

### playlists

| 메소드 | 현재 경로                                   | 경로                                        | 설명                    |
| ------ | ------------------------------------------- | ------------------------------------------- | ----------------------- |
| POST   | /playlists/manage                           | /playlists                                  | 플레이리스트 추가       |
| DELETE | /playlists/manage                           | /playlists/{playlistIdx}                    | 플레이리스트 삭제       |
| GET    | /playlists/top10?genre={장르}&mood={분위기} | /playlists/top10?genre={장르}&mood={분위기} | top10 목록 조회         |
| GET    | /playlists/myPlaylist                       | /my-playlist                                | 내 플레이리스트 조회    |
| GET    | /playlists/songs?playlistIdx={playlistIdx}  | /playlists/{playlistIdx}                    | 플레이리스트 조회       |
| POST   | /playlists/songs                            | /playlists/{playlistIdx}                    | 플레이리스트 노래 추가  |
| DELETE | /playlists/songs                            | /plsylists/{playlistIdx}                    | 플레이리스트 노래 삭제  |
| GET    | /playlists/default/rated                    | /playlists/default/rated                    | 평가한 곡 리스트 조회   |
| GET    | /playlists/default/rate-ready               | /playlists/default/rate-ready               | 평가 대기곡 리스트 조회 |

### songs

| 메소드 | 현재 경로                  | 경로                         | 설명           |
| ------ | -------------------------- | ---------------------------- | -------------- |
| POST   | /songs/{songIdx}/like      | /songs/{songIdx}/like        | 곡 좋아요      |
| DELETE | /songs/{songIdx}/like      | /songs/{songIdx}/like        | 곡 좋아요 취소 |
| POST   | /songs/upload              | /songs                       | 곡 업로드      |
| GET    | /songs/recommend/{userIdx} | /playlists/default/recommend | 추천곡 조회    |
| POST   | /songs/{songIdx/}rate      | /songs/{songIdx}/rate        | 곡 평가        |

### search

| 메소드 | 경로                                                         | 설명 |
| ------ | ------------------------------------------------------------ | ---- |
| GET    | /search?originArtistName=이름&artistName=이름&originTitle=제목 | 검색 |

### scheduler

| 이름                | 설명        | 작동 시간 |
| ------------------- | ----------- | --------- |
| top10scheduler      | top10 선정  | 매 시간   |
| hitsScheduler       | 적중곡 판단 | 밤 12     |
| rateReadyscheduler  | 평가 대기곡 | 낮 12시   |
| rateStatusScheduler | 평가 적중곡 | 낮 12시   |