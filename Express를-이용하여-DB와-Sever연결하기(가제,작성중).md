# About Express

_(Express에 대한 내용은 12월 28일 월요일에 업데이트하겠음...!)_

***


일단 실습 해보기 전에 React 작업 공간을 만들어야함!!

```
C:\Users\기지연>npx create-react-app testforwiki
```

Express를 사용해서 DB랑 Server를 연동 시켜볼 예정!
 

```
C:\Users\기지연>npm install express --save
```

여기서 뒤의 `--save`는 해도 되고 안해도 됨!
그 이유는~~~~


Express를 설치 했으면 연동할 때 쓸 Database를 만들어야함!!

[참고]()에서 만든 것과 똑같은 방식으로 DB, 그리고 Table을 생성하기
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

Database를 만들었으면 이제 `명령프롬프트 창`을 열어서 다음과 같이 입력한다.

아래의 cors , body-parser는 ~~~~~~~~

```

C:\Users\기지연>cd testforwiki

C:\Users\기지연\testforwiki\server>npm install mysql

C:\Users\기지연\testforwiki\server>npm install cors --save

C:\Users\기지연\testforwiki\server>npm install body-parser --save
```

이것들이 설치 되는동안에 앞에서 만든 React 작업공간을 열어서 



루트폴더에 `server`폴더를 생성 후에, 그 안에 server.js파일을 생성한다.

다음과 같이 작성해준다!

server.js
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

App.js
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
저장 후, `명령프롬프트 창`에 다음과 같이 입력하고, 

```
C:\Users\기지연\testforwiki\server>node server.js

```
Visual Studio Code의 Terminal을 열어 npm start!!

그러면 다음과 같이 화면이 뜬다.

<img src="https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FpbUbh%2FbtqRI7sPduz%2FWkRaqRb1rsDSZOQImk2Ek1%2Fimg.png" width ="70%">

<img src="" width ="70%">
<img src="" width ="70%">
<img src="" width ="70%">
<img src="" width ="70%">
<img src="" width ="70%">
그런데 주소가 localhost:3000인데..!

여기서부터는 [참고]()를 따라하면 아래와 같은 웹 페이지가 생성된다!