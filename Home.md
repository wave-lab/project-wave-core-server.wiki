Welcome to the WAVE api wiki!

API 명세서

BASE URL : wave-studio.ml:8080/

* [`API` - API](API)
* [`/routes` - API Gateway 라우팅 정보](라우팅정보)
* [`장르, 분위기 정보` - 장르, 분위기 정보](장르분위기정보)

Core-Server
Prefix : /core

* [`/search` - 검색](검색)
* [`/songs/{songIdx}` - 노래 조회](노래조회)
* [`/users` - 사용자 조회](사용자조회)
* [`/users/{userIdx}` - 사용자(아티스트) 조회](아티스트조회)
* [`/users/{userIdx}/pl/upload` - 사용자(아티스트) 곡 조회](아티스트곡조회)
* [`/users/{userIdx}/pl/likes` - 사용자(아티스트) 좋아요 곡 조회](아티스트좋아요곡조회)
* [`/users/{userIdx}/pl/custom` - 사용자(아티스트) 플레이리스트 조회](아티스트플레이리스트조회)
* [`/users/emailCheck` - 이메일 인증](이메일인증)
* [`/users/nicknameCheck?nickname={nickname}` - 닉네임 중복 검사](닉네임중복검사)
* [`/userInfo` - 홈 화면 정보 조회](홈화면정보조회)
* [`/originArtist` - 원곡 가수 조회](원곡가수조회)
* [`/signup` - 회원 가입](회원가입)
* [`/signin` - 로그인](로그인)
* [`/songs` - 노래 업로드](노래업로드)

Playlist-Server
Prefix : /pl

* [`/top10` - top10 리스트 조회](top10리스트조회)
* [`/recommend` - 추천곡 리스트 조회](추천곡리스트조회)
* [`/hits?status={status}` - 적중곡 리스트 조회](적중곡리스트조회)
* [`/rateReady` - 평가 대기곡 리스트 조회](평가대기곡리스트조회)
* [`/upload?status={status}` - 업로드곡 리스트 조회](업로드곡리스트조회)
* [`/custom` - 나만의 플레이리스트 조회](나만의플레이리스트조회)
* [`/playlists/{playlistIdx}` - 플레이리스트 곡 조회](플레이리스트곡조회)
* [`/likes` - 좋아요 곡 조회](좋아요곡조회)
* [`/rated?status={status}` - 평가완료 곡 조회](평가완료곡조회)
* [`/manage` - 플레이리스트 추가](https://github.com/wave-lab/project-wave-core-server/wiki/%EC%BB%A4%EC%8A%A4%ED%85%80-%ED%94%8C%EB%A0%88%EC%9D%B4%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%B6%94%EA%B0%80)
* [`/manage/:playlistIdx` - 플레이리스트 삭제](https://github.com/wave-lab/project-wave-core-server/wiki/%EC%BB%A4%EC%8A%A4%ED%85%80-%ED%94%8C%EB%A0%88%EC%9D%B4%EB%A6%AC%EC%8A%A4%ED%8A%B8-%EC%82%AD%EC%A0%9C)
* [`/songs/{songIdx}/rate` - 곡 평가](곡평가)
* [`/songs/{songIdx/streaming` - 곡 스트리밍 카운트](https://github.com/wave-lab/project-wave-core-server/wiki/%EA%B3%A1-%EC%8A%A4%ED%8A%B8%EB%A6%AC%EB%B0%8D-%EC%B9%B4%EC%9A%B4%ED%8A%B8)
* [`/songs/{songIdx}/like` - 좋아요](좋아요)
* [`/songs/{songIdx}/like` - 좋아요 취소](좋아요취소)
* [`/history' - history 플레이 리스트 조회](history플레이리스트조회)