# Redux란?
- React만 존재할 때는 React 컴포넌트 자신이 개별적으로 상태관리를 한다.
- React + Redux는 **상태관리를 하는 전용 장소(Store)에서 상태를 관리**하고, React 컴포넌트는 그걸 보여주기만 하는 용도로 쓰인다.  
- 따라서, **개발의 복잡성을 낮춰줌**

# React-Redux와 React의 비교
![캡처](https://user-images.githubusercontent.com/52308823/103090995-1a65f580-4636-11eb-9acf-7b4e73d22764.JPG)
- React는 소문, Redux는 미디어와 같다.
- React : 필요한 정보를 얻기 위해 그 정보를 알고 싶어하는 컴포넌트만 알면 되지만 모든 컴포넌트가 필요 없는 소문을 듣게 된다. 또한 소문을 듣기 위해 집집마다(컴포넌트마다) 연결이 되어 있어야한다. (React가 Event와 Props로 컴포넌트들을 연결하는 것처럼) 작은 동네에서는 이 소문만으로 전달하는 것이 괜찮을 수 있지만 아주 큰 국가(큰 프로젝트)에서는 엄청나게 불편할 것이다.
- React-Redux : **방송국과 같이 그 정보가 필요한 컴포넌트에게만 전달을 해주고 컴포넌트도 하고 싶은 말이 있을 때 Redux를 통해서 제보를 한다.**
- 결론 : React는 모든 컴포넌트들끼리 서로서로 연결이 되어야함, React-Redux는 Redux가 정보를 필요로 하는 컴포넌트에게만 전달하여 컴포넌트끼리 연결될 필요가 없음

# React-Redux 설치
- cmd창에 `npm install react-redux` 입력
- 설치 후 해당 프로젝트 폴더로 이동
- `yarn add redux react-redux` 입력

# redux devtools 설치
- [크롬 웹 스토어](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd/related)에서 다운받기
- 프로젝트에 redux-devtools-extension 설치 (cmd에 `yarn add redux-devtools-extension` 입력)
![검사](https://user-images.githubusercontent.com/52308823/103093455-b9422000-463d-11eb-9bcf-457a196f9e14.JPG)
- 검사 창에서 실행된 action.type을 알 수 있고 State의 변화를 볼 수 있다.
# Provider
Provider는 어렵게 생각할거 없이 단순한 하나의 컴포넌트이다. 
react로 작성된 컴포넌트들을 Provider안에 넣으면 하위 컴포넌트들이 Provider를 통해 redux store에 접근이 가능해진다.
```javascript
// redux를 적용한 index.js
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';
import reportWebVitals from './reportWebVitals';
import store from './store';
import {Provider} from 'react-redux';

ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider>,
  document.getElementById('root')
);
```

# Store.js 추가
- State와 action을 담을 Store.js가 필요하다.
- State : 상태들 / action : state가 행하는 여러가지 행동들
``` javascript
// Store.js 기본 형식
import {createStore} from 'redux';

createStore(function(state, action)){
    
}, window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__())
```
# Dispatch를 통해서 State 값 전달
``` javascript
export default class AddNumber extends Component {
    state = {size:1}
    render() {
        return (
            <div>
                <h1>Add Number</h1>
                <input type="button" value="+" onClick={function(){
                    // this.props.onClick(this.state.size); 로 했던 props 전달을 store를 통해서 함
                    store.dispatch({type:'INCREMENT', size:this.state.size});
                }.bind(this)}></input>
            </div>
        )
    }
}
```
- dispatch({type:~~ , store에서 가져올 state})
- type : action의 이름이라고 보면 됨
- 위 예시의 size처럼 가져올 state의 이름을 적음

# React-Redux 연동 후 App.js의 변화
``` javascript
// AddNumberRoot와 DisplayNumberRoot 부분을 집중해서 봐주세요!
// React : Props로 전달
class App extends Component {
  state = {number:0}
  render(){
    return (
      <div className="App">
        <h1>Root</h1>
        <AddNumberRoot onClick={function(size){
          this.setState({number:this.state.number + size});
        }.bind(this)}></AddNumberRoot>
        <DisplayNumberRoot number={this.state.number}></DisplayNumberRoot>
      </div>
    );
  }
}

export default App;

// React-Redux : Props가 필요 없어짐!
class App extends Component {
  state = {number:0}
  render(){
    return (
      <div className="App">
        <h1>Root</h1>
        <AddNumberRoot></AddNumberRoot>
        <DisplayNumberRoot></DisplayNumberRoot>
      </div>
    );
  }
}

export default App;
```
내용 추가중

# 참고자료
[참고1](https://medium.com/@ca3rot/%EC%95%84%EB%A7%88-%EC%9D%B4%EA%B2%8C-%EC%A0%9C%EC%9D%BC-%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0-%EC%89%AC%EC%9A%B8%EA%B1%B8%EC%9A%94-react-redux-%ED%94%8C%EB%A1%9C%EC%9A%B0%EC%9D%98-%EC%9D%B4%ED%95%B4-1585e911a0a6)
[참고2 - 생활코딩](https://www.youtube.com/watch?v=fkNdsUVBksw&list=PLuHgQVnccGMDuVdsGtH1_452MtRxALb_7&index=1)
### 대원 추가
- [[React.JS] 강좌 10-2편 Redux: 예제를 통해 사용해보기](https://velopert.com/1266)
- [Redux 예제](https://github.com/velopert/react-tutorials/tree/master/10-redux/src)