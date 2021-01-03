
## 시작하기 전에, 

# Azure에서 Node.js 웹앱 만들기(배포하기)
로컬에 있는 React 프로젝트를 배포하기 위해서 필요한 Tool을 설치해야함!

 `Visual Studio Code`의 `Extension`에서 `Azure Tools`를 설치 

<img src = "https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FZRrNi%2FbtqSATAwA4S%2FHA1BZ0SaTtWKPsdkJ2rbHk%2Fimg.png" width="90%">

설치가 완료되면  Azure 아이콘이 생성 되는데, 이걸 클릭하면, 아래와 같은 화면이 나온다. 빨간 박스쳐진 `Deploy to Web app`을 클릭하면 Web App을 생성할 수 있다.
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcawkX4%2FbtqSa9FBce6%2FzL02HV9fIc0P3htZ8gsRDk%2Fimg.png" width = "30%">


이 부분에서는 배포하고자 하는 프로젝트 폴더를 선택한다. `Browse`를 눌러 다른 폴더를 선택 할 수도 있고, 현재 `Visual Studio Code`에 열려있는 폴더를 선택할 수 있다.(예시에서는 `main_page`폴더가 열려있는 상태여서 목록에 뜬것!) 

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FOYTzW%2FbtqR9lzvoiQ%2Fngc02ydDgxsRHkMkXHkud0%2Fimg.png" width = "50%">

이제부터는 계속 따라하면 된다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FxKUvq%2FbtqSxCeKnkq%2Fjr0ZG72X0EmYODIeJhi0fk%2Fimg.png" width = "50%">

여기서는 Web App의 이름을 정하는데, 이세상에 단 하나뿐인 이름을 써야하는것 주의!

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcdzDet%2FbtqSgLRKqo2%2FNnRfXklSW4TTzc2Q8H6Cz0%2Fimg.png" width = "50%">


여기서는 리소스 그룹을 생성하는 부분인데, 같이 관리해야하는 프로젝트는 같은 그룹에 넣는것이 좋다. 처음 만드는 것이라면 `Create new resource group`을 선택하여 새로운 리소스그룹을 만들어 진행한다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbpLBzW%2FbtqSbaEyini%2FFfHpwkKeBEynVIKTRiHDaK%2Fimg.png" width = "50%">

 Node.js를 사용하여 프로젝트를 진행하기 때문에, `Node 14 LTS`를 선택하면된다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcGIdap%2FbtqSmBugFiO%2FLA3ywBPBMmwwfYIQms7Mo1%2Fimg.png" width = "50%">

`Linux`를 선택해야 하는데, Azure 홈페이지에서도 `Windows`를 선택해서 Web App을 생성하면 아래에서 나올 서비스플랜이 없다는 메시지가 뜨면서 에러가 난다.  

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FAWclj%2FbtqSpGotRId%2FwwcekK2KSrn6pEWcGqBio0%2Fimg.png" width = "50%">

쭉 따라하면

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FN2aAn%2FbtqSa9FBcw9%2FYHkg7bPKAvldagfpNnuOK1%2Fimg.png" width = "50%">


<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fc6kREO%2FbtqSASuQ9Zw%2FT6KBzKLr9oKiMr6JG8lqp0%2Fimg.png" width = "50%">

`Yes`를 클릭하면 배포가 시작된다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F7iwml%2FbtqSxB1dOsz%2FNiNXcMcNABGBPUmVydd9P0%2Fimg.png" width = "50%">

배포가 완료되면, `APP SERVICE`항목에 배포한 Web App이 보여지고, `마우스 우클릭`-`Browse Website`를 클릭하면 배포한 웹페이지를 확인할 수 있다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FqmDMq%2FbtqSxClwuU6%2FNoripVTukEgur7CdcNcAC0%2Fimg.png" width = "30%">





## DB Server연결하기



<img src="" width = "70%">
<img src="" width = "70%">
<img src="" width = "70%">
<img src="" width = "70%">
<img src="" width = "70%">
<img src="" width = "70%">
<img src="" width = "70%">
<img src="" width = "70%">