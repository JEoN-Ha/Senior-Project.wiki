# Azure를 시작하기 전에

## Azure 이용현황 

<img src = "https://www.ceart.kr/upload/news/201909/CLOUD-ISSUE_01_img_3_201909-10.png" width = "80%">

2018년 부터 2019년 까지 클라우드 서비스 제공자 별 기업들의 도입현황을 보면, Azure와 AWS의 도입 격차가 점점 줄어들고 있으며, 국내 대기업, 공공기관에서도 점점 많이 사용하는 추세이다. 

AWS와 Azure 둘 다 현존하는 클라우드 서비스들 중 가장 많이 사용되는 서비스 이므로 둘중에 어느 것을 사용하더라도 문제가 없을 것이라고 판단하였다.

<br>

##  비용적인 측면에서...

AWS나 Azure 모두 해외결제가 가능한 카드가 필요하나, AWS는 프리티어 무료 서비스를 초과해서 사용할 경우에 등록된 카드로 비용이 청구된다. 하지만 Azure는 무료 계정을 유료 계정으로 전환하지 않는 이상 무료 사용량을 모두 사용하더라도 비용이 청구되지 않는다.
따라서 과금을 걱정할 필요가 없다.


또한, [#40](https://github.com/JEoN-Ha/Senior-Project/issues/40) 에서 논의한 내용에 따르면, 2020년 7월까지는  Github Student Developer Pack(학생용 지원)에는 AWS Educate 가 있었지만, 2020년 12월에는 이 서비스를 찾을 수 없었다. 

이러한 점에서 학생인 우리는 Azure를 사용하는 것이 맞다고 판단하였다.

<br>
<br>


# Azure Web App 시작하기

## Azure 가입하기

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FqzVFa%2FbtqRoRxJJCS%2FpStBB27IPxz1xYeKgCsWSk%2Fimg.png" width="80%">

[Microsoft Azure](https://azure.microsoft.com/ko-kr/free/search/?&ef_id=Cj0KCQiAlZH_BRCgARIsAAZHSBkYYrH2IYYxe0bcr0GuPCNCy3Z7QdyZ27HjK_mQIW0k64Q98QErArAaAp3-EALw_wcB:G:s&OCID=AID2100068_SEM_Cj0KCQiAlZH_BRCgARIsAAZHSBkYYrH2IYYxe0bcr0GuPCNCy3Z7QdyZ27HjK_mQIW0k64Q98QErArAaAp3-EALw_wcB:G:s&gclid=Cj0KCQiAlZH_BRCgARIsAAZHSBkYYrH2IYYxe0bcr0GuPCNCy3Z7QdyZ27HjK_mQIW0k64Q98QErArAaAp3-EALw_wcB)에 접속하여 `체험계정 만들기`클릭하여 **학생용 계정**을 만든다.


<br>

로그인 후 상단의 `포털` 또는 `Microsoft Azure`를 누르면
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FU6J31%2FbtqRlJf4j08%2FeXUfxsv018OWY06D3GTKZK%2Fimg.png" width="80%">

이런 화면을 볼 수 있는데, 새로운 리소스를 만들고 싶으면 `리소스 만들기`, 전에 만들었던 리소스를 보고싶으면 `모든 리소스`를 클릭한다.

<br>

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F9jzkN%2FbtqRomklZOx%2FgfWTEnGm1KFcgYnRsn2qck%2Fimg.png" width="80%">

`리소스 만들기`를 클릭하면 다음과 같은 화면이 나오는데, 그대로 따라한다!

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fcbb8vD%2FbtqRomY2atr%2Fj3RYlLNG8omgGwK2Ffezn0%2Fimg.png" width="80%">

처음 만드는 것이라면, 
- `리소스 그룹`에 `새로 만들기`를 클릭하여  새로운 리소스그룹을 생성한다.

- 인스턴스 정보의 `이름`에는 전세계에 단 하나밖에 없는 `고유한 이름`을 정하여 입력한다.(예시에서는 Jeonhahihi)

- `런타임 스택` 부분에서는, `Node 14 LTS`를 선택한다.
(우리가 node.js를 사용하여 리액트 앱을 만들기 때문!)

아래 사진처럼 다 작성했으면 하단의 `검토 + 만들기` 클릭 하면 배포가 완료되었다는 메시지가 뜬다! 여기서 `리소스로 이동`을 클릭하면 아래와 같은 화면이 나온다.

<br>

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbpziyN%2FbtqRhfUkPKR%2FwThk02kbBpOsNMOjlkbxC1%2Fimg.png" width="80%">

위에 까지는 우리가 만들 웹페이지의 `URL`을 만든 것 이고, 이제 우리가 만든 React앱을 배포해 볼 예정!

<br>
<br>

위 사진에 표시된 `배포센터`를 클릭하면 아래와 같은 화면이 뜨는데 보면서 따라하면 된다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FrR4sK%2FbtqRoPNs83z%2FMu8rTiHox5z0wef3BYOdRK%2Fimg.png" width="80%">

<br>

내가 따라한 예제에서는 `로컬 깃허브`를 통해 배포를 해서 나도 이 방법을 소개해보는 것! 

_(3~4가지 방법을 시도해봤는데 내가 이상한건지 매번 오류가 떠서 겨우겨우 어렵게 성공했음 ㅜㅜ감격)_

아래 화면에서 표시된 `App Service 빌드 서비스`를 선택하고, 하단의 `계속`버튼 누르고 `만들기`클릭하면

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbvVyAe%2FbtqRjfl69Ok%2FCKL6RbpA45wEQsIcUBYPJK%2Fimg.png" width="80%">

<br>
<br>

아래의 화면이 나온다!!

(여기서  빨간색으로 표시한 `Git 복제 URL` 좀이따가 쓸 예정임)

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdTYY9q%2FbtqRptpPJMu%2F5YJ3sRUQB0XV5WW0Knlh7k%2Fimg.png" width="80%">


<br>
<br>

이제 `명령프롬프트 창`을 켜서 아래와 같이 입력한다.

<br>

**시작은 꼭 React 프로젝트 파일이 들어 있는 폴더에서 하는것 주의!!**

(예시에서는 `바탕화면`에 위치한 `hello_world` 폴더에서 시작했다.)

<br>

```
C:\Users\기지연>cd C:\Users\기지연\Desktop\hello_world

C:\Users\기지연\Desktop\hello_world>git init
Initialized empty Git repository in C:/Users/기지연/Desktop/hello_world/.git/
```

<br>

여기서 `git remote azure [Git 복제 URL]`을 입력 하는것 주의!!

```
C:\Users\기지연\Desktop\hello_world>git remote add azure https://jiyeonki@jeonhahihi.scm.azurewebsites.net/jeonhahihi.git

C:\Users\기지연\Desktop\hello_world>git add .

C:\Users\기지연\Desktop\hello_world>git commit -m "init"
[master (root-commit) 9ced950] init
 18 files changed, 11714 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 README.md
 create mode 100644 package.json
 create mode 100644 public/favicon.ico
 create mode 100644 public/index.html
 create mode 100644 public/logo192.png
 create mode 100644 public/logo512.png
 create mode 100644 public/manifest.json
 create mode 100644 public/robots.txt
 create mode 100644 src/App.css
 create mode 100644 src/App.js
 create mode 100644 src/App.test.js
 create mode 100644 src/index.css
 create mode 100644 src/index.js
 create mode 100644 src/logo.svg
 create mode 100644 src/reportWebVitals.js
 create mode 100644 src/setupTests.js
 create mode 100644 yarn.lock

```

<br>

여기서 
```
C:\Users\기지연\Desktop\hello_world>git push azure master
```
를 입력하고 push가 완료 되면

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F1Svgs%2FbtqRqbPXdJJ%2FZpsccXGPKMqm1CDErCkVeK%2Fimg.png" width="80%">

<br>
<br>

위 화면의 `URL`을 클릭한다. 배포된 웹 페이지를 볼 수 있다.
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcfAX6A%2FbtqRoQ6Ajq6%2FSXOKKWIN6xM33uc7psZ8Bk%2Fimg.png" width="80%">


https://jeonhahihi.azurewebsites.net/



## Reference

### Azure를 사용한 이유에 대해
- [AWS vs Microsoft Azure](https://m.blog.naver.com/debolm74/221797193689)
- [퍼블릭 클라우드 3대 업체 비교 'AWS·애저·구글의 장단점은?'](https://m.blog.naver.com/kitepc/221402011893)

### Azure Web App 올리는 방법에 대해
- [Azure 웹앱 시작하기](https://blog.totu.dev/2016/05/30/azurewebapp/)
- [Git Push 에러 해결하기 (error: failed to push some refs to...)](https://gamtoggi.tistory.com/83)
- [깃허브에 push하는 방법과 error: src refspec master does not match any 에러 해결 방법](https://junheejang.tistory.com/221)

