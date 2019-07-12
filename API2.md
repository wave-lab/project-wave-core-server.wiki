# 완료된 API
| 메소드 | 경로                                                         | 설명                              |
| ------ | ------------------------------------------------------------ | --------------------------------- |
| GET    | /pl/top10                                                    | top10 리스트 조회                 |
| GET    | /pl/recommend                                                | 추천곡 리스트 조회                |
| GET    | /pl/hits?status={status}                                     | 적중곡 리스트 조회                |
| GET    | /pl/rateReady                                                | 평가 대기곡 리스트 조회           |
| GET    | /pl/upload?status={status}                                   | 업로드곡 리스트 조회              |
| GET    | /pl/likes                                                    | 좋아요곡 리스트 조회              |
| GET    | /core/users                                                  | 사용자 조회                       |
| GET    | /core/users/{userIdx}                                        | 사용자 조회(아티스트 페이지 조회) |
| GET    | /core/songs/{songIdx}                                        | 곡 조회                           |
| GET    | /pl/home/userInfo                                            | 홈 화면 정보 조회                 |
| GET    | /pl/custom                                                   | 나만의 플레이리스트 조회          |
| GET    | /core/search?originArtistName={?}&artistName={?}&originTitle={?} | 검색                              |
| GET    | /pl/rated?status={status}                                    | 평가 완료곡 리스트 조회           |
| GET    | /pl/{playlistIdx}                                            | 플레이 리스트 곡 조회             |
| GET    | /core/users/{userIdx}/pl/upload                              | 사용자 곡 조회                    |
| GET    | /core/users/{userIdx}/pl/likes                               | 사용자 좋아요 곡 조회             |
| GET    | /core/users/{userIdx}/pl/custom                              | 사용자 플레이리스트 조회          |
| POST   | /core/users/emailCheck                                       | 이메일 인증                       |
| GET    | /core/users/nicknameCheck?nickname={nickname}                | 닉네임 중복 검사                  |
| GET    | /core/originArtist                                           | 원곡 가수 조회                    |
| POST   | /core/signup                                                 | 회원 가입                         |
| POST   | /core/songs                                                  | 노래 업로드                       |
| POST   | /core/signin                                                 | 로그인                            |
|        |                                                              |                                   |
|        |                                                              |                                   |
|        |                                                              |                                   |
|        |                                                              |                                   |
|        |                                                              |                                   |
|        |                                                              |                                   |

# scheduler
| 이름                | 설명        | 작동 시간 |
| ------------------- | ----------- | --------- |
| top10scheduler      | top10 선정  | 매 시간   |
| hitsScheduler       | 적중곡 판단 | 밤 12     |
| rateReadyscheduler  | 평가 대기곡 | 낮 12시   |
| rateStatusScheduler | 평가 적중곡 | 낮 12시   |