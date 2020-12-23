Azure은 Microsoft 사에서 제공하는 클라우드 컴퓨텅 서비스를 말한다. 이번에는 Azure를 통해 Mysql DB를 구축해보도록 하겠다.

# Azure for Students
학생들을 대상으로 마이크로소프트 제품중 일부에 대한 액세스 권한을 무상으로 제공함으로써 기술 교육을 지원하는 프로그램이다.

- 이중에는 Windows 10도 있다.
- [공식 홈페이지](https://azure.microsoft.com/ko-kr/free/students/)
## Azure for Students
홈페이지로 들어가 `지금 구독하기`를 눌러서 진행한다.
- 가입했다면 Microsoft Azure DashBoard가 뜬다.
- 가입하지 않았다면 Microsoft에 가입하도록 하자.
  - 교육용 계정(.ac.kr)으로 가입하면 100 크레딧을 무료로 준다.

## Microsoft Azure
Microsoft Azure의 홈으로 가서 `리소스 만들기`를 누른 다음 `Azure Database for MySQL`을 검색한 후 만들기를 누른다.

![image](https://user-images.githubusercontent.com/48875566/102986277-e87c6280-4553-11eb-8609-f575da77bf5b.png)

2가지가 있지만 지금은 만들어 보는 것이 목적이므로 `단일 서버`로 만들기를 누른다.

![image](https://user-images.githubusercontent.com/48875566/102986417-211c3c00-4554-11eb-8d74-f4cbe20c1edd.png)

`*`이 붙은 것은 필수 입력 내용이다. 여기서 리소스 그룹을 설정해줘야되는데 간단히 말해 리소스를 분류해주는 그룹 이름을 말한다(폴더 같은 느낌). 그러므로 처음 만든다면 `새로 만들기`를 통해 하나 만들어 주자.

`서버 이름`, `위치`(위치는 한국 중부로 하자), `버전`, `관리자 사용 이름`, `암호` 등을 설정하고 하단의 `검토 + 만들기`를 누르고 검토 + 만들기 탭으로 이동해 확인 후 만들기를 누르면 DB용 서버가 만들어진다.

![image](https://user-images.githubusercontent.com/48875566/102986683-8d973b00-4554-11eb-8991-0a417d7e132e.png)

- 이때 `연결 보안`으로 가서 현재 클라이언트 IP 주소 추가를 누른 다음 저장을 눌러 주자(기본 IP 하나가 필요함).
- 위 화면에서 오른쪽 중간쯤에 `서버 이름`과 `서버 관리자 로그인 이름`은 필요하니 복사해두자

# MySQL workbench
## MySQL workbench 설치
[MySQL 웹 사이트](https://dev.mysql.com/downloads/workbench/)에서 컴퓨터에 MySQL Workbench를 다운로드하여 설치한다(로그인 필요).

## MySQL Workbench를 사용하여 서버에 연결
![image](https://user-images.githubusercontent.com/48875566/102987350-845a9e00-4555-11eb-82ca-7840e6b27276.png)

Database에 Connect to Database를 눌러서 Azure에 있는 DB와 연결해보자

![image](https://user-images.githubusercontent.com/48875566/102987572-e3b8ae00-4555-11eb-8502-673ee20d0e82.png)

창이 뜨면은 `Hostname`에 `서버 이름`을 `User name`에 `서버 관리자 로그인 이름`을 넣고 Ok를 누르면 서버가 연결된다.

![image](https://user-images.githubusercontent.com/48875566/102987738-25e1ef80-4556-11eb-8f5c-14a7a9a543af.png)

연결되면 화면 상단에 서버 탭이 생기고 sql파일을 만들어 예제 코드를 넣어보자

```sql
-- Create a database
-- DROP DATABASE IF EXISTS quickstartdb;
CREATE DATABASE quickstartdb;
USE quickstartdb;

-- Create a table and insert rows
DROP TABLE IF EXISTS inventory;
CREATE TABLE inventory (id serial PRIMARY KEY, name VARCHAR(50), quantity INTEGER);
INSERT INTO inventory (name, quantity) VALUES ('banana', 150);
INSERT INTO inventory (name, quantity) VALUES ('orange', 154);
INSERT INTO inventory (name, quantity) VALUES ('apple', 100);

-- Read
SELECT * FROM inventory;

-- Update
UPDATE inventory SET quantity = 200 WHERE id = 1;
SELECT * FROM inventory;

-- Delete
DELETE FROM inventory WHERE id = 2;
SELECT * FROM inventory;
```
- 문법은 [위키](https://github.com/JEoN-Ha/Senior-Project/wiki/MySQL-Syntax) 참고 바람
- 작성 후 번갯불 모양을 눌러 실행해보면 밑의 Table이 보인다.

![image](https://user-images.githubusercontent.com/48875566/102988159-da7c1100-4556-11eb-9ba6-5443a051de73.png)

# 주의사항
현재 DB는 만들어지고 연결까지 가능한 것 같으나 제대로 맞게 Azure 서버를 건드리고 있는지 확인이 되지 않음. 그러니 웹서버와 통신(데이터 교환)을 통해 제대로 DB 서버가 구축되었고 데이터도 들어있는지 확인이 필요함(지연이와 협업 필요).

# Reference
- [Microsoft Azure 통해서 대학생 윈도우10 EDU 무료 다운 방법](https://zapblog.tistory.com/entry/Microsoft-Azure-%ED%86%B5%ED%95%B4%EC%84%9C-%EB%8C%80%ED%95%99%EC%83%9D-%EC%9C%88%EB%8F%84%EC%9A%B010-EDU-%EB%AC%B4%EB%A3%8C-%EB%8B%A4%EC%9A%B4-%EB%B0%A9%EB%B2%95)
- [빠른 시작: MySQL Workbench를 사용하여 Azure Database for MySQL에서 데이터 연결 및 쿼리](https://docs.microsoft.com/ko-kr/azure/mysql/connect-workbench)
- [MySQL Syntax](https://github.com/JEoN-Ha/Senior-Project/wiki/MySQL-Syntax)