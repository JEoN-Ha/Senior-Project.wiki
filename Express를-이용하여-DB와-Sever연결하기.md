# About Express

_(Express에 대한 내용은 12월 28일 월요일에 업데이트하겠음...!)_
Express를 사용해서 DB랑 Server를 연동 시켜볼 예정!

***

<br>

# Before Start

1. [mysql시작하기](https://github.com/JEoN-Ha/Senior-Project/wiki/MySQL-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)
2. [MySQL Workbench설치하기(중간쯤에 있음)](https://github.com/JEoN-Ha/Senior-Project/wiki/Azure%EB%A1%9C-DB-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0)
3. React작업공간 만들기 (있다면 pass)

```
C:\Users\기지연>npx create-react-app testforwiki
```

# Start

Express를 설치한다.
```
C:\Users\기지연>npm install express --save
```

여기서 뒤의 `--save`는 해도 되고 안해도 됨!
<why?>

<br>

## Database 생성

Express를 설치 했으면 연동할 때 쓸 Database를 만들어야함!!

[참고](https://github.com/JEoN-Ha/Senior-Project/wiki/MySQL-Syntax)에서 만든 것과 똑같은 방식으로 DB, 그리고 Table을 생성하기
```
C:\Users\기지연>cd C:\Bitnami\wampstack-8.0.0-0\mysql\bin

C:\Bitnami\wampstack-8.0.0-0\mysql\bin>mysql -uroot -p
Enter password:******
```

```
mysql> CREATE DATABASE testforwiki;

mysql> CREATE TABLE `testforwiki`.`test`(
    -> `test_key` INT NOT NULL AUTO_INCREMENT,
    -> `test_body` VARCHAR(45) NULL,
    -> PRIMARY KEY(`test_key`));


mysql> exit
```
<br>

## Server와 DB연동하기

Database를 만들었으면 이제 `명령프롬프트 창`을 열어서 다음과 같이 입력한다.
<cors, body-parse>

```

C:\Users\기지연>cd testforwiki

C:\Users\기지연\testforwiki\server>npm install mysql

C:\Users\기지연\testforwiki\server>npm install cors --save

C:\Users\기지연\testforwiki\server>npm install body-parser --save
```

이것들이 설치 되는동안에 앞에서 만든 React 작업공간을 열어서 

루트폴더에 `server`폴더를 생성 후에, 그 안에 `server.js`파일을 생성한다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FblqfOx%2FbtqRGpgdqq7%2F4bLrUdxNXjxDOdfdTr5re1%2Fimg.png" width ="40%">

다음과 같이 작성해준다!

_(예제코드를 복붙한건데, 실행해보는게 목표 였어서 아직 코드이해는 하지 못했음)_

### server.js
> 여기서 `host`,`user`,`password`,`database`의 값이 자신의 것과 같은지 잘 체크해야함

```
const express = require("express"); 
const app = express();
const port = 3001; // react의 기본값은 3000이니까 3000이 아닌 아무 수
const cors = require("cors");
const bodyParser = require("body-parser");
const mysql = require("mysql"); // mysql 모듈 사용

var connection = mysql.createConnection({
    host : "localhost",
    user : "root", //mysql의 id
    password : "111111", //mysql의 password
    database : "testforwiki", //사용할 데이터베이스
});

connection.connect();

app.use(bodyParser.urlencoded({ extended: false }));
app.use(bodyParser.json());
app.use(cors());

app.get('/', (req, res) =>{
    res.send('Test for Wiki')
})

app.post("/idplz", (req,res)=>{
    const test = req.body.test;
    // console.log(req.body);
    connection.query("INSERT INTO test (test_body) values (?)",[test],
    function(err,rows,fields){
        if(err){
            console.log("실패");
            // console.log(err);
        }else{
            console.log("성공");
            // console.log(rows);
        };
    });
});

app.post("/callbody", (req,res)=>{
    connection.query("SELECT * FROM test",
    function(err,rows,fields){
        if(err){
            console.log("불러오기 실패");
        }else{
            console.log("불러오기 성공");
            res.send(rows[0]);
        }
    })
})

app.listen(port, ()=>{
    console.log(`Connect at http://localhost:${port}`);
})
```

### App.js
```
import React, { Component } from 'react'
import './App.css';
export default class App extends Component {
  state = {
    testbody : "",
    data : "",
  }

  handleChange =(e)=>{
    this.setState({
      [e.target.name] : e.target.value,
    });
  }

  submitId = ()=>{
    const post ={
      test : this.state.testbody,
    };
   
    fetch("http://localhost:3001/idplz", {
      method : "post", // 통신방법
      headers : {
        "content-type" : "application/json",
      },
      body : JSON.stringify(post),
    })
    .then((res)=>res.json())
    .then((json)=>{
      this.setState({
        testbody : json.text,
      });
    });
  };
  onCall =()=>{
    fetch("http://localhost:3001/callbody",{
      method:"post",
      headers : {
        "content-type" : "application/json",
      },
      body : JSON.stringify(),
    })
    .then((res)=>res.json())
    .then((json)=>{
      this.setState({
        data : json.test_body,
      });
    });
  };
  render() {
    return (
      <div>
        <input onChange={this.handleChange} name ="testbody"/>
        <button onClick = {this.submitId}>Submit</button>
        <h1>{this.state.testbody}</h1>
        <br/><br/><br/><br/><br/>
        <h2>데이터가져오기</h2>
        <h3>{this.state.data}</h3>
        <button onClick={this.onCall}>가져오기</button>
      </div>
    )
  }
}
```
<br>

## 실행하기

저장 후, `명령프롬프트 창`에 다음과 같이 입력하고, 

```
C:\Users\기지연\testforwiki\server>node server.js

```
`Visual Studio Code`의 `Terminal`을 열어 `npm start`를 입력한다.

그러면 다음과 같이 화면이 뜬다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FpbUbh%2FbtqRI7sPduz%2FWkRaqRb1rsDSZOQImk2Ek1%2Fimg.png" width ="70%">

<br>

이제 `MySQL Workbench`를 실행하여 어떻게 되나 보자(?)

> MySQL Workbench를 실행시켜 상단 메뉴바의 `database` - `connect to database` - `ok` 클릭
> 아래 화면의 빨간색 박스의 `test`토글에 마우스를 갖다대면 나타나는 `표에 번개치는 아이콘` 클릭

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FpvXWK%2FbtqRAkT3DYy%2FU69LSBdIHbvGMlStZNFGw1%2Fimg.png" width ="40%">

<br>

화면 상단의 textbox에 텍스트를 submit하고 위 사진 중간에 있는 번개모양 클릭하면 입력한 데이터들이보임!

그리고 명령 프롬프트 창에서는 아래와 같이 `성공`이라는 문구 출력

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FbF6mC6%2FbtqRrPnd11z%2FwRtmlokKm8Kz8hccWXhTI0%2Fimg.png" width ="50%">


그리고 가져오기 버튼을 클릭하면 명령프롬프트창에는 `불러오기 성공`이라는 문구가 출력된다.
<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FwJIcS%2FbtqRI7fh6uQ%2FbtMMpxRFXgkYoLrBy1qyWk%2Fimg.png" width ="50%">


<br>

## Azure를 이용하여 배포하기

위에서 `node server.js`로 실행한 페이지의 주소가 localhost:3000인데..!


여기서부터는 [참고](https://github.com/JEoN-Ha/Senior-Project/wiki/Azure-Web-App-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)를 따라하면 아래와 같은 웹 페이지가 생성된다!

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fwg1Zv%2FbtqRrQGsOYL%2FWyjkO4TTDusiyhauNmu0Ak%2Fimg.png" width ="70%">



## Reference
- [Azure로 DB 구축하기](https://github.com/JEoN-Ha/Senior-Project/wiki/Azure%EB%A1%9C-DB-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0)
- [Azure Web App 시작하기](https://github.com/JEoN-Ha/Senior-Project/wiki/Azure-Web-App-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)
- [MySQL시작하기](https://github.com/JEoN-Ha/Senior-Project/wiki/MySQL-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)
- [MySQL Syntax](https://github.com/JEoN-Ha/Senior-Project/wiki/MySQL-Syntax)
- [티스토리 블로그 - 혁이는 코딩중](https://coding-hyeok.tistory.com/category/React)