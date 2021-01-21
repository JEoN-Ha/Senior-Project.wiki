
# What is " Swagger " ?
[Swagger로-Express-시작하기](https://metleeha.tistory.com/entry/Swagger%EB%A1%9C-Express-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)
Swagger는 **Open API Specification** (OAS)를 위한 프레임워크이다. 여러API를 한번에 관리할 수 있는 프로젝트로, 주로 REST WEB서비스 설계, 빌드, 문서화할 때 사용한다!

> 우리는 API를 문서화하기 위해 사용하였다!

# API 문서화 하기

## local에서 swagger 시작하기

`명령프롬프트`에서 
```
npm install -g swagger
```
를 입력하여 Swagger모듈을 설치한다.

[swagger-ui 다운로드 받기](https://github.com/swagger-api/swagger-ui)에서 zip파일을 다운받고, 압축해제한다!

이 안에 우리는 `dist`폴더만 필요하기 때문에, `dist`폴더만 복사해서 `root폴더\public`에 붙여넣는다. 그리고 폴더이름을 `docs`라고 바꾼다.


이제 `React 프로젝트폴더`의 `public`폴더에 `swagger.yaml`파일을 생성한다.



## Swagger Hub 이용하여  Swagger 시작하기

[Swagger 홈페이지](https://swagger.io/)에 접속하여 계정을 생성한다.

로그인을 하면, 다음과 같이 `MY hub`에서 새 api문서를 만들 수 있다.

`Create New API`를 선택하고, 오른쪽과 같이 작성하고 `CREATE API` 클릭!

<img src = "https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcDcBii%2FbtqUfZHgyu2%2FOCy8mMlbRt5GkhIgtQUvEk%2Fimg.png" width = 45%>



<img src = "https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Felvgam%2FbtqUeVZpvOc%2Fr0jUTLDsPNOzRHLxjPhJ30%2Fimg.png" width = 45%>

<br>

API문서를 생성하면 기본적으로, api문서를 생성할 때 기재한 정보들이 들어있는 문서가 만들어진다.

<img src = "https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbcU9gu%2FbtqUejlT08k%2Fk9ktDl76pKc0ADuyIV6GUK%2Fimg.png" width = 75%>

<br>
<br>

여기에 위키하단에 있는 예제 코드를 복사해 붙여넣기해보면,

<img src = "https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdzHv8y%2FbtqUnLnuMLy%2F4nwgHwOMSHyKy2udux1QQK%2Fimg.png" width = 75%> 


빨간 박스친 부분이 생성되는데, 이걸 이용해서 api미리보기를 할 수 있다. 즉, **코드를 작성하면서 어떻게 동작하는지 테스트 할 수 있어서** 정말 편하다!

<br>

예를들어 `/getMenuData`를 get해올 때엔 다음과 같은 형식으로 api를 가져온다는 것을 보여준다.

<img src = "https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FdJI1qP%2FbtqUf0lUidP%2FyEAWvNRXDP33mnvzylm55k%2Fimg.png" width = 45%>



## 코드 작성하기

다음은 본 프로젝트에 사용할 `swagger.yaml` 파일의 일부이다.

먼저 이 부분은 우리가 작성한 **api문서를 설명**하는 파트이다. 
```
openapi: 3.0.0
info:
  version: 1.0.0
  title: Jeonha-redux
  description: Untact DriveThru를 위한 API 명세서
servers:
  # Added by API Auto Mocking Plugin
  - description: SwaggerHub API Auto Mocking
    url: https://virtserver.swaggerhub.com/kiJiyeon/Jeonha-redux/1.0.0
  - description: JeonHa Untact DriveThru API
    url: https://localhost:4000
```

`open api 버전이 3.0.0` 버전이고, `info`의 version은 임의로 사용자가 정하는 것으로, 작성자 본인은 api문서를 새로 만들었기 때문에 version은 1.0.0으로 설정했다.

`servers` 항목은 api를 동작시킬 서버의 주소를 지정해주는 파트이다.
상단의 `https://virtserver.swaggerhub.com/kiJiyeon/Jeonha-redux/1.0.0`는 Swagger Hub에서 API 문서를 생성하면 자동으로 생성되는 주소이다.

 우리는 `http://localhost:4000`에서 fetch를 통해 api를 가져올 것이기 때문에 하단에 기재해 주었다. 

그리고 아래는, 특정 path에서 `어떤 동작을 할 것`인지, `어떤 변수들이 필요`한지, `어떤 응답을 줄 것`인지 정의하는 부분이다. 

어떤 동작을 하는지는 Method가 결정한다.  REST API에서와 같이 `Get`,`Post`,`Put`,`Delete`가 있지만 대부분의 경우 `Post`와 `Get`만을 사용한다. 

### POST
post는 서버에 데이터를 넘겨줄 때 쓰는 Method로, 예제에서는 로그인 하는 경우를 소개한다. 
```
paths:
  /signIn:
    post:
      summary: post ID & Password from DB to compare DB's and Web's
      parameters:
        - in: query
          name: UserWebId
          description: user's id that inputed when sign up
          required: true
          schema:
            type: string
        - in: query
          name: PW
          description: user's password that inputed when sign up
          required: true
          schema:
            type: string
      responses: 
        '200':
          description: successfully posted ID & Password !
          content: 
            application/json:
              schema: 
                type: object
                properties:
                  LoginSuccess:
                    type: boolean
        '400':
          description: failed to post Member's Data ! it must be Id Error or PW Error
          content: 
            application/json:
              schema: 
                type: object
                properties:
                  IdError:
                    type: boolean
                  PwError:
                    type: boolean
```
우선, 로그인할 때 Web에서 받은 UserWebId와 PW를 DB로 넘겨서 비교하는 방식으로 구현했기 때문에, `Post` Method를 사용하였다.

Post를 할 때에는 어떤 변수를 넘겨줄 것인지를 정의해 주어야한다.
따라서 `Parameters`안에 필요한 변수를 정의해준다. 양식은 아래와 같다. 정해져있는 것이 아니고, 필요하다면 다른 속성들을 정의할 수 있다. ([Swagger- Describing Parameters](https://swagger.io/docs/specification/describing-parameters/)를 참고바람!)

```
  - in: query  #어느 위치에 있는 변수를 사용할 것인지 (예제에서는 DB에서 가져오기 때문에 query로 설정)
    name: UserWebId  #변수명
    description: user's id that inputed when sign up #기능을 설명(구체적으로)
    required: true #내용이 비어서 전달되면 안된다는 뜻이다.
    schema:     #변수의 속성을 정의하는 부분
        type: string  
```

`responses`는 서버에 api 요청을 했을 때, 어떤 응답을 줄 것인지를 정의하는 부분이다. `responses`는 한 `path`에서 Post또는 Get을 사용할 때마다 정의해 주어야한다! 예제에서는 성공했을 때, 실패했을 때를 나타내기 위해 HTTP상태 코드를 사용하였다.


자주 사용되는 HTTP 상태 코드는 다음과 같다. 

- `200`: 성공
- `400`: 서버가 요청의 구문을 인식하지 못했다.
- `401`: 이 요청은 인증이 필요하다. 권한없음
- `404`: 서버가 요청한 페이지(Resource)를 찾을 수 없다.

또한 `responses` 부분에는 응답으로 어떤 내용을 가져올 것인지도 정의해 주어야 한다. 예제에서는 성공했을때(`200`) `loginSuccess`를 True로, 실패했을 때(`400`) 아이디가 틀렸는지, 비밀번호가 틀렸는지를 알려주는 응답을 주도록 작성했다.

### GET
get은 별도로 parameter를 정의해줄 필요 없이, `responses`에 어떤 변수들을 가져올 것인지를 정의해주면 된다. 
```
  /getMenuData:
    get: 
      summary: Get Menu API
      responses: 
        '200':
          description: successfully got Menu Data !
          content: 
            application/json:
              schema: 
                type: object
                properties:
                  MenuNo:
                    type: integer
                  FoodNameKor:
                    type: string
                  FoodNameEng:
                    type: string
                  Price:
                    type: integer 
```
### 예제 코드 풀버전
```
openapi: 3.0.0
info:
  version: 1.0.0
  title: Jeonha-redux
  description: Untact DriveThru를 위한 API 명세서
servers:
  # Added by API Auto Mocking Plugin
  - description: SwaggerHub API Auto Mocking
    url: https://virtserver.swaggerhub.com/kiJiyeon/Jeonha-redux/1.0.0
  - description: JeonHa Untact DriveThru API
    url: https://localhost:4000
paths:
  /signIn:
    post:
      summary: post ID & Password from DB to compare DB's and Web's
      parameters:
        - in: query
          name: UserWebId
          description: user's id that inputed when sign up
          required: true
          schema:
            type: string
        - in: query
          name: PW
          description: user's password that inputed when sign up
          required: true
          schema:
            type: string
      responses: 
        '200':
          description: successfully posted ID & Password !
          content: 
            application/json:
              schema: 
                type: object
                properties:
                  LoginSuccess:
                    type: boolean
        '400':
          description: failed to post Member's Data ! it must be Id Error or PW Error
          content: 
            application/json:
              schema: 
                type: object
                properties:
                  IdError:
                    type: boolean
                  PwError:
                    type: boolean
  /getMenuData:
    get: 
      summary: Get Menu API
      responses: 
        '200':
          description: successfully got Menu Data !
          content: 
            application/json:
              schema: 
                type: object
                properties:
                  MenuNo:
                    type: integer
                  FoodNameKor:
                    type: string
                  FoodNameEng:
                    type: string
                  Price:
                    type: integer    
```
## Reference
### Swagger 
- [[TIL] - Express 에 Swagger 사용하기](https://velog.io/@hyeong412/TIL-Express-%EC%97%90-Swagger-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0-xkk43n5icz)
- [Swagger로-Express-시작하기](https://metleeha.tistory.com/entry/Swagger%EB%A1%9C-Express-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)
- [[안경잡이 개발자] Swagger를 활용한 API 명세와 개발 협업](https://www.youtube.com/playlist?list=PLRx0vPvlEmdAezo0wkmUdT6WBCch0_1ie)