###### [편집기록]
|날짜|내용|버전|작성자(닉네임)|
|---|---|---|---|
|2020-03-23|기본 포맷 정리|1.0|won|

### Server Spec

| method | 주소 | body/query | code | 응답 |  설명 |
|:----------:|:-----:|:-------:|:------:|:------:|:-------:|
| get |/api/users   | id="" |  200  | {exist: true}  | user를 가져온다.|
| get |/api/users   | id="" |  204 [x] | {exist: false}  | user를 가져온다.|
| post |/api/users   | - |  201  | -  | 회원 가입을 한다.|
| post |/api/users   | - |  500  | { errorMessage: }  | 회원 가입이 실패했다.|
| post |/api/auth   | - |  202  | cookie  | 로그인에 성공했다.|
| post |/api/auth   | - |  401  | { errorMessage: }  | 로그인에 실패했다.|
| get |/api/users/{id}   | - |  200  | { password를 제외한 user entity }  | 해당 id의 개인 정보를 제공한다.|