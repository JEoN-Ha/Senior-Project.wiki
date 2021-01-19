# 시작하기 전에...

이 Wiki는 벡엔드 서버를 구축하는 과정을 기록하고 정보를 공유하는 용도로 만든 자료이다. 본 Wiki에서 다루는 내용은 다음과 같다.

    1. 서버 구축하기
        - Web Server 구축하고 배포하기
        - DB Server 구축하고 배포하기
    2. Rest API를 이용하여 http 요청 & 응답 받기
    3. Swagger를 이용하여 API 문서화 하기
    
<br>

# Azure에서 Web App 및 Azure Database for MySQL Server 구축하기

## Azure Web App 구축하기

우선, Web App을 시작하는 방법에는 여러가지가 있다.

   1.[Azure에서 Node.js 웹앱 만들기](https://docs.microsoft.com/ko-kr/azure/app-service/quickstart-nodejs?pivots=platform-windows)

   2.[Azure Web App 시작하기](https://github.com/JEoN-Ha/Senior-Project/wiki/Azure-Web-App-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0) 

이 두가지 방법중, 첫 번째 방법을 추천한다. [Jeonha/Senior-Project Wiki- Azure Web App Server와 MySQL 서버 연결하기](https://github.com/JEoN-Ha/Senior-Project/wiki/Azure-Web-App-Server%EC%99%80-MySQL-%EC%84%9C%EB%B2%84-%EC%97%B0%EA%B2%B0%ED%95%98%EA%B8%B0)에 자세한 방법이 있으니 참고하길 바란다!

<br>

## Azure Database for MySQL Server 구축하기

### DB 서버 구축하기& MySQL Workbench 설치하기
[Azure로 DB 구축하기](https://github.com/JEoN-Ha/Senior-Project/wiki/Azure%EB%A1%9C-DB-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0)에 자세한 방법이 적혀있다.

<br>

### MySQL Workbench를 이용하여 쿼리 작성하기
[MySQL Syntax](https://github.com/JEoN-Ha/Senior-Project/wiki/MySQL-Syntax)이 글을 참고해서 쿼리문을 작성한다!

# 관계형 데이터베이스 설계하기
<br>

## 관계형 데이터베이스(SQL)은

- 테이블 간에 관계를 주어 사용함으로써, 한 테이블을 다양한 용도로 사용가능하고, 일반적으로 높은 성능을 보여준다.
- 데이터의 일관성을 보증한다.
- 정규화에 따른 갱신 비용이 최소화된다.
- 데이터간의 연결은 키의 중복으로 생성된다

<br>

<img src = "https://user-images.githubusercontent.com/48875566/103608242-3cc51080-4f5e-11eb-9dff-7299aec85a64.png" width = 70%>

위는 프로젝트에 사용될 테이블간의 관계도이다.
관계도에서 `열쇠모양`의 아이콘이있는 `column`은 테이블의 `primary key(PK)`이며, `foreign key(FK)`를 이용하여 테이블간의 관계를 맺어주었다. 

### Primary key 와 Foreign key
 
> **Primary Key**
>  - PK는 각 행을 고유하게 식별하는 역할
>  - 테이블당 하나만 정의 가능
>  - 지정된 Column에는 중복된 값이나 Null이 입력될 수 없음

> **Foreign Key**
>  - FK가 정의된 테이블이 자식 테이블, 참조되는 테이블을 부모 테이블
>  - 부모 테이블은 미리 생성되어 있어야 함
>  - 부모 테이블의 참조되는 컬럼에 존재하는 값만을 입력할 수 있음
>  - 부모 테이블은 FK로 인해 삭제가 불가능
>  - 참조되는 컬럼은 PK이거나 UK(Unique key)만 가능


### Example
```
CREATE TABLE usertable ( 
 UserWebId VARCHAR(100), 
 UserName VARCHAR(100), 
 PW varchar(100), 
 PhoneNum varchar(100), 
  
 PRIMARY KEY(UserWebId) 
 )Default charset = UTF8; 
  
CREATE TABLE car( 
 CarWebId VARCHAR(100), 
 CarId VARCHAR(100), 
  
 foreign key(CarWebId) references usertable(UserWebId) 
 )Default charset = UTF8; 
  
```



user한 명이 여러대의 차를 가지고 있을 수 있기 때문에, `car`테이블과 `usertable`테이블에 관계를 맺어주었다.

이로써, `usertable`의 PK인 UserWebId가 중복되지 않으면서 여러대의 차량 정보를 저장할 수 있게 되었다. 단 여기서 

**usertable**
|UserWebId|UserName|PW|PhoneNum|
|-------|------|------|------|
|rlwldus305|여니여니|kiji1234|01098462514|
|areumi123|르미르미|arm3456|01023456788|
|Paeng234|워니워니|paeng5678|01098765432|

일 때, `car`테이블에서 

`insert into car values("hihi654","12가3456")`
을 입력하면 에러가 난다!! 
이유는 부모테이블인 `usertable`에는 "hihi654"라는 UserWebId가 없기 때문이다. 
부모키(`usertable`의 PK)에 존재하는 값만을 자식키(`car`의 FK)에서 사용할 수 있다.

이렇게 데이터베이스의 관계를 정의하는 법을 알아보았는데, 우리프로젝트에서 사용된 관계형 데이터베이스 쿼리문은 [여기](https://github.com/JEoN-Ha/Senior-Project/blob/7eccff4db11f10510d8368b9dad007ecb1fd0ab9/fora22/DB/initDB.sql#L1-L74)서 볼 수 있다.

<br>

<br>

## Reference
### Azure
- [Azure Web App Server와 MySQL 서버 연결하기](https://github.com/JEoN-Ha/Senior-Project/wiki/Azure-Web-App-Server%EC%99%80-MySQL-%EC%84%9C%EB%B2%84-%EC%97%B0%EA%B2%B0%ED%95%98%EA%B8%B0)
- [Azure로 DB구축하기](https://github.com/JEoN-Ha/Senior-Project/wiki/Azure%EB%A1%9C-DB-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0)
- [MySQL Syntax](https://github.com/JEoN-Ha/Senior-Project/wiki/MySQL-Syntax)
[[DBMS]데이터 베이스(Database)종류와 장/단점](https://ourcstory.tistory.com/30)