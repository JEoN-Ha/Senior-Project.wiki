기본적으로 Web환경을 작업한 후 서버에 적용시킬려면 직접 서버에 command를 치거나 Push 해서 변경 작업을 반영시켜줘야 한다. 하지만 Github에서 서버와 연결하여 git push 명령어로도 자동 반영시켜줄 수 있는 기능을 서비스 중이다. 바로 *Github Action*이다.

# Gtihub Action
> Github Action은 Github 저장소를 기반으로 소프트웨어 개발 Workflow를 자동화 할 수 있는 도구이다. 간단하게 말하자면 Github에서 직접 제공하는 CI/CD 도구라고 할 수 있다.

> Workflow는 Github 저장소에서 발생하는 build, test, package, release, deploy 등 다양한 이벤트를 기반으로 직접 원하는 Workflow를 만들 수 있다.

> Workflow는 Runners라고 불리는 Github에서 호스팅 하는 머신의 Linux, macOS, Windows 환경 그리고 컨테이너에서 실행할 수 있다. 물론 Runners를 사용자 호스팅 환경에서 직접 구동시킬 수도 있다.

> Github 마켓 플레이스에는 공유된 Workflow는 찾을 수 있으며, 자신이 직접 만든 Workflow를 공유할 수 있는 커뮤니티가 존재한다.

여기서 말하는 Workflow는 명령(혹은 작업)들의 흐름을 말하는데 간단히 말해 서버에서 작업해야할 command 명령어를 일일히 적어주는 것으로 이해하면 편하다.

Github 레포지토리의 Action 탭을 클릭하면 활용할 수 있는데 Gtihub 마켓 플레이스에 여러가지 템플릿이 있지만 아직 서비스가 시작된지 얼마 안되서 완벽하지는 않다.

본인은 직접 작성하였다.

# Github Action 튜토리얼

1. 레포지토리의 Github Action에 접속한다.
![image](https://user-images.githubusercontent.com/48875566/103398106-8d172980-4b7e-11eb-82b2-2f402bcad7ea.png)
2. `set up a workflow yourself`를 클릭하여 `.yml`파일을 직접 작성한다.
   1. `.githb`폴더와 그 밑에 `workflows`폴더가 생성된다. 
   2. 
3. `.yml` 파일을 작성한다.
    ```yml
    name: react build

    # Controls when the action will run. 
    on:
    # Triggers the workflow on push or pull request events but only for the main branch
    push:
        branches: [ main ]
    
    env:
    AZURE_WEBAPP_NAME: webAppMainPage-fora22   # set this to your application's name
    AZURE_WEBAPP_PACKAGE_PATH: './build/'      # set this to the path to your web app project, defaults to the repository root
    NODE_VERSION: '14.0'                # set this to the node version to use

    jobs:
    build-and-deploy:
        name: Build and Deploy
        runs-on: ubuntu-18.04
        steps:
        - uses: actions/checkout@main
        - name: Use Node.js ${{ env.NODE_VERSION }}
        uses: actions/setup-node@v1
        with:
            node-version: ${{ env.NODE_VERSION }}
        - name: npm install, build, and test
        run: |
            # Build and test the project, then
            # deploy to Azure Web App.
            
            npm install
            yarn install
            npm run build --if-present

        working-directory: './build/'
        - name: 'Deploy to Azure WebApp'
        uses: azure/webapps-deploy@v2
        with: 
            app-name: ${{ env.AZURE_WEBAPP_NAME }}
            publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
            package: ${{ env.AZURE_WEBAPP_PACKAGE_PATH }}
    ```
- `name` 은 workflow를 구분 짓는 이름이다.
- `on`은 workflow가 언제 실행될지 구분짓는 분기점(트리거)이다.
  - `push`를 쓰면 github로 push할 때 workflow가 다시 실행한다는 의미이다.
  - branches: [{branch}]를 통해 하고 싶은 branch로 지정할 수 도 있다.
  - `pull request`로 하면 PR시에 적용되기도 한다.

- `env`는 환경을 결정짓는 걸 말하는데 다른 이름이어도 상관없다.
  - `AZURE_WEBAPP_NAME`는 Azure의 웹서버 이름을 말한다.
  - `AZURE_WEBAPP_PACKAGE_PATH`는 Web 파일들이 존재하는 폴더읙 경로를 말한다.
    - 현재 build 폴더라고 예상하고 저렇게 적었으나 **작동하지 않았다.**
  - `NODE_VERSION`은 Node.js 버전을 말한다.

- `jobs`는 workflow가 하나하나 실행하는 작업 목록을 말한다.
  - `Build and Deploy`가 제일 큰 루트 `jobs`이다.
    - `runs-on`은 작업 환경-OS을 말한다(windows, ubuntu).
  - `steps`에 있는 것들이 차례대로 실행된다.
  - `actions/checkout@main`은 main branch로 이동하라는 말이다. 따라서 작업 환경이 main branch가 아니라면 해당하는 branch로 이동하면 된다.
  - `actions/setup-node@v1`은 node 버전에 맞게 set-up 하라고 하는 것이다(예제에 나와있어서 그렇게 함).
  - `npm install, build, and test`를 통해 필요한 것을 install 한다.
    - `npm install`, `yarn install`을 통해 npm, yarn을 install 한다.
    - `npm run build`를 통해 프로젝트를 build한다.
    - `working directory`는 web 파일이 있는 곳을 지정해준다.
  - `Deploy to Azure WebApp`을 통해 azure 에 배포한다.
    - 이때 `secrets.AZURE_WEBAPP_PUBLISH_PROFILE`은 따로 설정해줄 것이 있다.

## secrets.AZURE_WEBAPP_PUBLISH_PROFILE
![image](https://user-images.githubusercontent.com/48875566/103398711-3c550000-4b81-11eb-997a-9e3152444e19.png)
`secrets.AZURE_WEBAPP_PUBLISH_PROFILE`은 비밀번호 같은 것이라 외부 공유가 되면 안된다. 하지만 github의 레포지토리가 Public이라면 비밀번호가 전부 보여질 수도 있다. 그래서 레포지토리에 `settings` -> `secrets`에서 비밀 내용을 변수같이 등록해두면 비밀번호를 보이지 않고 사용할 수 있다.
![image](https://user-images.githubusercontent.com/48875566/103398910-fea4a700-4b81-11eb-84e5-247e625fb63d.png)

Azure의 배포센터로 가면 `배포자격증명` 칸이 있다. 거기서 `게시 프로필 가져오기`를 누르면 txt파일을 다운 받을 수 있다. 이 내용을 github secrets에 넣는 것이다.

# Azure에 연결
1. Azure의 Web sever -> 배포센터에 가보면 github 탭이 있다.
2. 탭을 누른후 Github Action이 있다.
3. Github Action을 누르면 자신의 github와 연결할 수 있다.
4. 자신의 레포지토리와 branch를 설정하고 나면 설정을 새로 만들어 덮어쓸지 기존 것을 사용할지 물어본다.
   1. 이때 기존 것은 위에서 작성한 `.yml`파일을 말한다.
   2. 기존것을 사용한다고 하고 연결을 하면 된다.
5. 연결이 완료된 후  Github repository에 Push 하면 배포가 시작된다.

# 결론
- **하지만 중요한 것은 위에 적은 `.yml`코드는 제대로 배포되지 않는다. 그러므로 참고만 하도록 하자.**
- 만약 해결이 되면 다시 수정하도록 하겠음.

# Reference 
- [Github Action 빠르게 시작하기](https://jonnung.dev/devops/2020/01/31/github_action_getting_started/)
- [GitHub Actions를 사용하여 App Service에 배포](https://docs.microsoft.com/ko-kr/azure/app-service/deploy-github-actions?tabs=applevel)