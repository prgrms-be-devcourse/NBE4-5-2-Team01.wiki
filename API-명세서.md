<html>
<body>
<!--StartFragment--><h3 data-start="103" data-end="112">Users</h3>
<div class="overflow-x-auto contain-inline-size">
HTTP Method | URL | Summary | Description
-- | -- | -- | --
PUT | /user/userIntro | 자기소개 변경 api | 현재 로그인한 유저의 자기소개를 수정한다.
PUT | /user/profileName | 이름 변경 api | 현재 로그인한 유저의 이름을 수정한다.
POST | /user/refresh | jwt 재발급 api | 리프레시 토큰을 이용한 jwt를 재발급 한다.
POST | /user/image | 이미지 변경 api | 현재 로그인한 유저의 프로필 사진을 변경한다.
GET | /user/{user-id} | 유저 조회 api | 아이디가 user-id인 유저의 정보를 조회한다.
GET | /user/spotify-token | Spotify Token 반환 | 쿠키에 존재하는 Spotify Token 반환한다.
GET | /user/search | 유저 검색 api | 이름과 닉네임으로 유저를 검색한다.
GET | /user/getUsers | 유저 정보 api | 현재 로그인한 유저의 정보를 가져온다.
GET | /user/byToken | 유저 조회 api | 현재 로그인한 유저의 정보를 조회한다.
GET | /user/byCookie | 유저 조회 api | 현재 로그인한 유저의 정보를 조회한다.

</div>
<!--EndFragment-->
</body>
</html>