# 1. OAuth 2.0이란?

OAuth 2.0(Open Authorization 2.0, OAuth2)이란 표준 인증 프로토콜이다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FsM4Ot%2FbtrGtMmWevw%2FFm3F5UXAKJsGOzBXbK100k%2Fimg.png" width="300">

<예시>

Oauth는 인증(authentication)에 대한 프로토콜이다.

Oauth는 사용자의 ID와 비밀번호 없이도 접근 권한을 위임 받을 수 있는 표준 인증 프로토콜이다.

Oauth는 다른 웹사이트(구글, 네이버, 카카오 등)에서 제공하는 API를 이용하여 웹사이트나 애플리케이션의 접근 권한을 부여할 수 있는 공통적인 수단으로써 사용된다.

# 2. OAuth 2.0의 주요 용어

| 용어 | 설명 |
| -- | -- |
| Authentication | 인증, 접근 자격이 있는지 검증하는 단계를 말한다. |
| Authorization | 인가, 자원에 접근할 권한을 부여하는 이며, 인가가 완료되면 리소스 접근 권한이 담긴 Access Token이 클라이언트에게 부여된다. |
| Access Token | 리소스 서버에게서 리소스 소유자의 보호된 자원을 획득할 때 사용되는 만료 기간이 있는 Token이다. |
| Refresh Token | Access Token 만료시 이를 갱신하기 위한 용도로 사용하는 Token이며, 일반적으로 Access Token보다 만료 기간이 길다. |

# 3. OAuth 2.0의 4가지 역할

| 역할 | 설명 |
| -- | -- |
| Resource Owner | 리소스 소유자 또는 사용자. 보호된 자원에 접근할 수 있는 자격을 부여해 주는 주체. OAuth2 프로토콜 흐름에서 클라이언트를 인증(Authorize)하는 역할을 수행하고, 인증이 완료되면 권한 획득 자격(Authorization Grant)을 클라이언트에게 부여한다. 개념적으로는 리소스 소유자가 자격을 부여하는 것이지만 일반적으로 권한 서버가 리소스 소유자와 클라이언트 사이에서 중개 역할을 수행하게 된다. |
| Client | 보호된 자원을 사용하려고 접근 요청을 하는 애플리케이션이다. |
| Resource Server | 사용자의 보호된 자원을 호스팅하는 서버이다. |
| Authorization Server | 권한 서버. 인증/인가를 수행하는 서버로 클라이언트의 접근 자격을 확인하고 Access Token을 발급하여 권한을 부여하는 역할을 수행한다. |

# 4. OAuth 2.0의 4가지 종류

## 1. Authorization Code Grant │ 권한 부여 승인 코드 방식

권한 부여 승인을 위해 자체 생성한 Authorization Code를 전달하는 방식으로 많이 쓰이고 기본이 되는 방식이다. 

간편 로그인 기능에서 사용되는 방식으로 클라이언트가 사용자를 대신하여 특정 자원에 접근을 요청할 때 사용되는 방식이다. 

보통 타사의 클라이언트에게 보호된 자원을 제공하기 위한 인증에 사용되며, Refresh Token의 사용이 가능한 방식이다.

<img src="https://postfiles.pstatic.net/MjAyMzAyMDNfMTA5/MDAxNjc1Mzg2ODIyMTk2.p2TqHr3sSdI5wcVsE01Hn95R-LpblY6qk1-TJ8dmz2cg.opYLjtRDwQu1F4-9SwreEr_df0fc-b1bgCZo2iyZRTIg.JPEG.mds_datasecurity/000.jpg?type=w966" width="500">

권한 부여 승인 요청 시 response_type을 code로 지정하여 요청한다. 

이후 클라이언트는 권한 서버에서 제공하는 로그인 페이지를 브라우저를 띄워 출력한다. 

이 페이지를 통해 사용자가 로그인을 하면 권한 서버는 권한 부여 승인 코드 요청 시 전달받은 redirect_url로 Authorization Code를 전달한다. 

Authorization Code는 권한 서버에서 제공하는 API를 통해 Access Token으로 교환된다.

## 2. Implicit Grant │ 암묵적 승인 방식

자격증명을 안전하게 저장하기 힘든 클라이언트(ex: JavaScript등의 스크립트 언어를 사용한 브라우저)에게 최적화된 방식이다.

암시적 승인 방식에서는 권한 부여 승인 코드 없이 바로 Access Token이 발급된다. 

Access Token이 바로 전달되므로 만료기간을 짧게 설정하여 누출의 위험을 줄일 필요가 있다. 

Refresh Token 사용이 불가능한 방식이며, 이 방식에서 권한 서버는 client_secret를 사용해 클라이언트를 인증하지 않는다. 

Access Token을 획득하기 위한 절차가 간소화되기에 응답성과 효율성은 높아지지만 Access Token이 URL로 전달된다는 단점이 있다.

<img src="https://postfiles.pstatic.net/MjAyMDEyMjNfMjMz/MDAxNjA4NzAyMjQxOTg2.GTTG4UxxFQrWdRcrJHeQqoZODvOsdLwH70iTaJKsGJUg.wRwxtAmdLuOzscjqOjrm5MOaSF3gVJ-Q1wysvprXMTkg.PNG.mds_datasecurity/image.png?type=w966" width="500">

권한 부여 승인 요청 시 response_type을 token으로 설정하여 요청한다. 

이후 클라이언트는 권한 서버에서 제공하는 로그인 페이지를 브라우저를 띄워 출력하게 되며, 

로그인이 완료되면 권한 서버는 Authorization Code가 아닌 Access Token를 redirect_url로 바로 전달한다. 

## 3. Resource Owner Password Credentials Grant │ 자원 소유자 자격증명 승인 방식

간단하게 username, password로 Access Token을 받는 방식이다.

클라이언트가 타사의 외부 프로그램일 경우에는 이 방식을 적용하면 안된다. 

자신의 서비스에서 제공하는 어플리케이션일 경우에만 사용되는 인증 방식이며, Refresh Token의 사용도 가능하다.

<img src="https://postfiles.pstatic.net/MjAyMDEyMjNfMTQ4/MDAxNjA4NzAyMjYwNjY0.9NccTFwC2vvPezXtsufXP5jaltyM4f3T0Szk7Ykqe50g.4XIlCvZQnGvXWvEdHNImR53EvUs72joB3dqsambiwX4g.PNG.mds_datasecurity/image.png?type=w966" width="500">

위와 같이 흐름은 간단하다. 제공하는 API를 통해 username, password을 전달하여 Access Token을 받는 것이다. 

중요한 점은 이 방식은 권한 서버, 리소스 서버, 클라이언트가 모두 같은 시스템에 속해 있을 때 사용되어야 하는 방식이라는 점이다.

## 4. Client Credentials Grant │ 클라이언트 자격증명 승인 방식

OAuth2의 권한 부여 방식 중 가장 간단한 방식으로 클라이언트 자신이 관리하는 

리소스 혹은 권한 서버에 해당 클라이언트를 위한 제한된 리소스 접근 권한이 설정되어 있는 경우 사용된다.

이 방식은 자격증명을 안전하게 보관할 수 있는 클라이언트에서만 사용되어야 하며, Refresh Token은 사용할 수 없다.

<img src="https://postfiles.pstatic.net/MjAyMDEyMjNfMjIx/MDAxNjA4NzAyNDQwMzQ5.86I4OrUs0bHxoJQKBbFcPkLuXxfEf1slgI_fnF40ja8g.9a4JaG7DQf8pGcyuRmEkpSbGdbff6hETz01uGPwiwRog.PNG.mds_datasecurity/image.png?type=w966" width="500">

# 5. OAuth 2.0의 사용 방법

API 요청에 포함되는 Authorization Basic 헤더는 Client 자격증명 관련 데이터로 

client_id와 client_secret값을 아래와 같이 Base64 인코딩하여 생성한다.

```Swift
base64(client_id:client_secret)
```

## Authorization Code Grant │ 권한 부여 승인 코드 방식

<img src="https://ifh.cc/g/j4kXBp.jpg" width="800">

## Implicit Grant │ 암묵적 승인 방식

<img src="https://ifh.cc/g/coG7Zr.png" width="800">

## Resource Owner Password Credentials Grant │ 자원 소유자 자격증명 승인 방식

<img src="https://ifh.cc/g/DmvdVZ.jpg" width="800">

## Client Credentials Grant │ 클라이언트  자격증명 승인 방식

<img src="https://ifh.cc/g/TLMOK4.png" width="800">

# 6. 정리

OAuth 2.0을 사용하면 어떠한 이점이 있을까?

다른 웹사이트로 부터 접근 권한을 부여받기 위해 인증 프로토콜을 이용하지 않고 비밀번호를 이용하는 경우

아래와 같은 문제들을 생각해 볼 수 있다.

- 신뢰할 수 없음 - 사용자가 애플리케이션에 ID와 비밀번호를 제공하기 꺼려함.
- 넓은 접근 범위 - 애플리케이션에 필요한 데이터 뿐만 아니라 사용자 계정의 모든 데이터에 접근할 수 있음.
- 보안 - 개인정보가 유출될 위험이 큼. (피싱에 둔감)
- 사용성 - 사용자가 비밀번호를 바꾸면, 애플리케이션은 사용자의 데이터에 접근하지 못함.

즉, 비밀번호에 대한 의존성이 생기는데, OAuth 2.0을 이용하면 위와 같은 문제들을 해결할 수 있다.

------

### 참고자료

https://blog.naver.com/mds_datasecurity/222182943542