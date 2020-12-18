
# MySQL CRUD
1. 생성: `CREATE DATABASE <생성할 DB명>;`
2. 조회: `SHOW DATABASES;`
3. 사용: `USE <사용할 DB명>;`
4. 삭제: `DROP DATABASE <삭제할 DB명>;`

<br>
<br>

## 예제 1 ) CRUD 연습하기 


<br>

노란색으로 칠해진 코드 입력해보기

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcYgGor%2FbtqQH90vetd%2FsAfbs4QHm8F8QlPKDETKQ0%2Fimg.png" width="80%">

<br>
<br>


# Table 
<br>

##  Table 생성하기 

```
create table 테이블명(
    필드명 타입 조건,
    필드명 타입 조건,
PRIMARY KEY(필드명)
); 
```
<br>
<br>


### 타입
타입 을 지정할 때는 [SQL Data Types Explained and MySQL Syntax Examples](https://www.freecodecamp.org/news/sql-data-types-mysql/) 참고!

<br>

### `조건`에는

- `NOT NULL` : 데이터를 넣을 때 무조건 내용이 있어야 함
- `AUTO_INCREMENT` : 자동으로 1씩 증가 시켜줌
- `PRIMARY KEY` : 예시에서는 id를 넣었는데, 
“이 table에서 id는 고유 값이다.” 라는 것을 의미
- `UNIQUE` : `PRIMARY KEY`와 비슷하지만 **NULL을 허용**
- `FOREIGN KEY` : 하나의 테이블을 다른 테이블과 연결할 때 사용
- `DEFAULT` : 기본 값을 지정



<br><br>

## Table Syntax

### 수정
`ALTER TABLE`을 사용하면 테이플에 필드를 추가나 삭제 뿐만 아니라 필드의 타입을 변경할 수 있음

- **추가**
```
ALTER TABLE [테이블명] ADD [필드] [타입];
```
- **수정**

```
ALTER TABLE [테이블명] MODIFY COLUMN [필드] [타입];
```
- **삭제**
```
ALTER TABLE [테이블명] DROP [필드];
```

<br>
<br>
<br>

### 삭제
 **테이블 자체를 삭제** 
 *(테이블을 삭제하면 테이블의 모든 데이터도 삭제 된다는 점을 주의)*

```
DROP TABLE [테이블명];
```


<br>
<br>
<br>

### 생성

- 행 추가
 ```
INSERT INTO [테이블명] (field1, field2, …) VALUES (데이터1, 데이터2, …);
``` 
<br>
<br>
<br>


### 조회
- table의 모든 데이터를 화면에 출력
```
SELECT * FROM [테이블명];
``` 


- 특정 조건의 내용만 출력 

ex) name이 “Peter”인 행만 선택
```
SELECT * FROM [테이블명] WHERE [필드] = "내용";
```

- 정렬

ORDER BY는 기본 오름차순 이며, `ASC` 키워드를 사용하면 `오름차순`, `DESC` 키워드는 `내림차순`  
```
SELECT * FROM [테이블명] ORDER BY <기준>;
```


<br>
<br>
<br>

### 수정 & 삭제

- 수정

```
UPDATE [테이블명] SET field1=데이터1, … WHERE <조건>;
```



- 삭제 
*(생활코딩 선생님  : 삭제 잘못했다가는 인생이 달라질 수 있다고 하심)*
 
**WHERE을 쓰는것이 정말 중요!**
```
DELETE FROM [테이블명] WHERE <조건>; 
```


<br>
<br>
<br>

## 예제 2 )Table 연습하기
<br>

예제 시작하기 전, 
```
USE [데이터베이스 이름];
``` 
잊지말기

<br>

*(생활코딩 강의 들으면서 실습했던 것들 캡쳐하는걸 까먹어서  다른 블로그예제 따라해봤음)*


<br>


###  table 생성

<br>

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FzszjG%2FbtqQzRfJDX6%2FXtE4eicPRckkIaS4h3CU50%2Fimg.png" width="80%">

<br>

`DESC person;`입력하면, 아직 아무 값도 안넣은 table을 보여줌! 

*여기서 `SELECT *FROM person;`하면 아무것도 안나옴*

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbLjEB9%2FbtqQJEeBY4J%2F4XchWulrbfSVfrbrmnBnKk%2Fimg.png" width="40%">



<br>
<br>



### Table 의 Field 수정하기

<br>

- 바로 위에서 `DESC person` 했을때와의 차이는 `phone_number`라는 Field가 새로 생김

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FroUwk%2FbtqQKvaFL0H%2FW8YM107WK4LL5ZKF793RL0%2Fimg.png" width="40%">

- 위에서 생성한 `phone_number` Field의 Type를 VARCHAR(20)으로 변경

<br>

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FkCW0n%2FbtqQBGLPhy2%2FLTVQg9l8qv692IcckmxcOk%2Fimg.png" width="40%">

- `phone_number` Field를 삭제!

<br>


<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbUTZyd%2FbtqQBGE3jTv%2FvdOCRQPndw1ktAaKgO19y0%2Fimg.png" width="40%">

<br>


### Table에 rows 입력하기 & 출력하기

<br>

- rows입력하기

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F8GjLd%2FbtqQzQVt70L%2FIqByYvrF0EiGHHnlJ4BqfK%2Fimg.png" width="50%">

<br>

위에서 id 값을 직접 입력하지 않았어도, id가 생성이 되는 이유는, 표를 생성할 때, id field의 조건 중에 `AUTO_INCREMENT` 가 있기 때문!

 AUTO_INCREMENT가 있어서 특정 값을 주지 않아도 알아서 1씩 증가시켜 값을 대입해줌 

 물론 특정 값을 직접 줘도 상관은 없지만 여기서는 id가 `PRIMARY KEY` 라서 **중복 값은 불가**!

<br>
<br>

 - name이 `Peter`인 항목만 출력하기
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FXZr8x%2FbtqQBGyhC9C%2F9mIQQxqzV7XAKhyU8RTsOK%2Fimg.png" width="40%">

<br>

- id 내림차순으로 정렬하기
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fts4Lx%2FbtqQCzsb1AT%2FWzCiMHrak0geTKVKA5iug0%2Fimg.png" width="40%">


<br>

### Table 수정하기

<br>

- id가 3인 항목의 name을 "Logan"으로 변경하기

<br>

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FYbV2q%2FbtqQE9T06E5%2FdkjMeYP09kp8OZ57ApYk4K%2Fimg.png" width="40%">

<br>
<br>

- id가 4인 항목 삭제하기

<br>
<br>

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FcaLD0E%2FbtqQKt4ZVrS%2FsnXVd58ZKgz5UFFBaPqQGk%2Fimg.png" width="40%">


***


## Reference
- [김승엽- MySQL 에서의 CRUD](https://medium.com/wasd/mysql-%EC%97%90%EC%84%9C%EC%9D%98-crud-6139d435e60a)
- [SQL Data Types Explained and MySQL Syntax Examples](https://www.freecodecamp.org/news/sql-data-types-mysql/)