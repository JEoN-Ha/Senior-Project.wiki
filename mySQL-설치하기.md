# MySQL 설치하기

 -Window에서 MySQL 설치 과정이  복잡하기 때문에 MySQL을 쉽게 설치해 주는 프로그램인 **WAMP**를 이용하여 MySQL을 설치할 예정!

1. 검색엔진에서 ```bitnami wamp```검색

2. 아래 화면 중앙의 ```Download for Winows-64 bit```클릭
![wamp](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile6.uf.tistory.com%2Fimage%2F99E01C455BEE0E7C02EE10)

3. 다운로드가 되면 실행

>  ```Next``` 계속 클릭하다가, 아래 이미지에서 **WAMP가 설치된 위치를 잘 기억해두기**

![installation folder](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile27.uf.tistory.com%2Fimage%2F99C63D475BEE0F1C3B6CC5)

> 아래 화면에서는 비밀번호 설정! 
> MySQL은 다중 사용자 시스템이기 때문에, 이 시스템의 첫 번째 사용자인 ```root 사용자의``` 비밀번호를 설정하는 과정
> 다른 사용자들도 ```root 사용자의 비밀 번호를 입력하여야만 사용 가능!```

![password](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile29.uf.tistory.com%2Fimage%2F9947D3475BEE0F1D047426)

> 이후 계속 ```Next```버튼을 누르고 설치를 기다리기

4. 설치가 완료 되면, 아래 두개의 창이뜨고, MySQL이 실행됨

![installed](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile10.uf.tistory.com%2Fimage%2F99D108405BEE14FB0197B9)

### 만약 MySQL이 실행되지 않는다면 & MySQL을 새로 실행 시켜야한다면
> ```C 드라이브``` - ```Bitnami``` 폴더 - ```wampstack-8.0.0-0``` 폴더 - ```manager-windows.exe``` 실행

![mysql](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fc6mcUf%2FbtqQwoxMHMR%2Fmg4K8XRxPBFG68PrwtRUn0%2Fimg.png)


# MySQL실행하기

1. ```win + R```  --> ```cmd 실행```

2. ``` cd C:\Bitnami\wampstack-8.0.0-0\mysql\bin``` 으로 이동
> 'C:\Bitnami\wampstack-8.0.0-0\mysql\bin' 위치에 있는 ```mysql.exe```를 실행 시키기 위해서! _(직접 실행하면 안돼요)_

3. ```mysql -uroot -p``` 입력하면 비밀번호를 입력하라는 문장이 나옴 여기서 비밀번호를 입력하고 Welcome이라는 말이 나오면 성공!

![login](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fu0jSR%2FbtqQJDzF5bV%2FuFoSG6q3BwpiakOxRzQzI0%2Fimg.png)


## Reference
[생활코딩 - MySQL설치](https://opentutorials.org/course/3161/19532)