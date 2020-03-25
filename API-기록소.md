###### [편집기록]
|날짜|내용|버전|작성자(닉네임)|
|---|---|---|---|
|2020-03-23|기본 포맷 정리|1.0|won|
|2020-03-25|중복 검사|1.1|dingo|

### Server Spec

| method | 주소 | body/query | code | 응답 | 설명 |
|:----------:|:-----:|:-------:|:------:|:------:|:-------:|
| get |/api/users/signup-check   | type&value | 200 | - | accountId,email,phoneNumber 중복 존재한다. |
| get |/api/users/signup-check   | type&value | 204 | - | accountId, email, phoneNumber 중복 존재하지 않는다. |
| post |/api/users   | - |  201  | - | 회원 가입을 한다.|
| post |/api/users   | - |  500  | - | 회원 가입이 실패했다.|
| post |/api/auth/signin   | - |  202  | cookie  | 로그인에 성공했다.|
| post |/api/auth/signin      | - |  401  | - | 비밀번호가 일치하지 않음.|
| post |/api/auth/signin      | - |  404  | - | 회원이 존재하지 않음.|
| ~get~ |~/api/users/{id}~   | - |  ~200~  | ~{ password를 제외한 user entity }~  | ~해당 id의 개인 정보를 제공한다.~|