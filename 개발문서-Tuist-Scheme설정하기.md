## Tuist Scheme 설정하기

githubClone앱의 개발 환경을 분리하여 설정 과정 설명

먼저 기본적으로 tuist 프로젝트는 DEBUG와 RELEASE의 build configuration을 가지고 있다.

<img src= "./image/buildConfigure.png">

스킴을 나누는 기준은 많이 있는것 같다 QA용, 내부 배포용, 실제 배포등 많은 기준들이 있지만 이번 프로젝트에서는 기본인 release와 debug으로만 나눠서 설정을 했다.

### Project 파일

먼저 Debug Release 공통으로 사용하는 dependencies와 appInfoPlist를 설정해줬다 여기서 InfoPlist의 타입을 잘 지정해줘야 한다.

<img src= "./image/스크린샷 2025-01-05 17.01.45.png">


### Package 파일

그 후 프로젝트의 target들을 설정해주면 된다. debug, release의 타겟마다 configurations를 설정해 주었다.

<img src= "./image/스크린샷 2025-01-05 17.02.01.png">

그 후 Package파일에서 수정을 해줘야한다.
PackageSetting에서 baseSetting을 넣어줬더니 실행이 잘되었다.

<img src= "./image/스크린샷 2025-01-05 17.08.47.png">

