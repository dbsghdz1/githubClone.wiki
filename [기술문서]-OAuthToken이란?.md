## 문제 상황

Github API를 이용해서 repo에 접근하려고 Github OAuth Access Token이 필요했는데 이를 사용하기 위해 OAuth Access Token에 대한 지식이 필요해 정리했습니다.

## OAuthToken 2.0에 대해서

Open Authorization 2.0 **OAuth2**은 인증을 위한 개방형 표준 프로토콜입니다.
이 프로토콜에서는 Third-Party 프로그램에게 리소스 소유자를 대신하여 리소스 서버에서 제공하는 자원에 대한 접근 권한을 위임하는 방식을 제공합니다
OAuth 2.0 에서 가장 중요하게 관리되는 것이 바로 AccessToken입니다. 직접적인 사용자의 아이디와 비밀번호 같은 개인정보를 서드파티 앱에 저장 또는 제공하지않고 사용할 수 있도록 하는게 핵심이다.


## OAuthToken 사용 예시

- 서드파티앱(Client): 소셜로그인이 있는 앱(배민, 당근등)
- 사용자(Resource Owner): 서드파티앱을 사용하려고 하는 사용자(유저, 고객)
- 공급자(Resource Server): 소셜로그인을 제공하는 공급자(구글, 깃헙, 애플, 네이버등)

<img width="662" alt="스크린샷 2024-12-22 17 12 40" src="https://github.com/user-attachments/assets/549d339f-64f7-474e-83a9-99018c9a81f5" />

출처: [MDS인텔리전스 블로그](https://blog.naver.com/prologue/PrologueList.naver?blogId=mds_datasecurity)

공급자에 있는 유저들의 정보를 서드파티엡에서 사용하고 싶을때 OAtuhtoken을 사용하게 된다. 서드파티 앱에서 공급자에게 요청을 보내고 요청을 바탕으로 공급자는 서드파티앱에게 사용자들의 정보를 보내게 된다.

## 앱 등록하기

등록을 위해 다음과 같은 요구사항을 Resource Server에서 Client에게 요구합니다.
- Client ID
- Client Secret
- Authorized redirect URLs(인증후 돌아가고 싶은 URL)

요구를 바탕으로 response가 오게 되는데 깃허브같은 경우는 Authorization Code Grant 권한 부여 승인 코드 방식을 사용하고 있어 바로 AccessToken을 알 수 있는게 아니라
Authorization Code를 발행하여 임시 비밀번호를 가지게되며 해당 Code를 Resource Owner에게 전달하게된다.
그 후, Client가 Resource Server에게 Authorization Code의 정보를 전송해서 AccessToken을 발행해 AccessToken을 바탕으로 API의 데이터들을 이용할 수 있게된다.
