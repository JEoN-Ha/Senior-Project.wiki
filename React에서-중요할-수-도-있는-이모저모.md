- React에서 중요할 수도 있는 이모저모를 기록하는 문서
- 지속적으로 Update할 예정
- '추가하면 괜찮겠다' 싶은 것도 추가해주면 압도적 감사!!

# 이벤트 bind 함수에 관하여
```JavaScript
let obj = {name : 'egoing'};

function bindTest() {
  console.log(this.name);
}

bindTest();
```
위 코드를 실행하면 `undefined`를 실행한다. `bindTest()` 함수에는 this가 없기 때문이다(우리는 `egoing'이 나오길 원하고 있다.).

그렇다면 어떻게 해야 될까?

```JavaScript
let bindTest2 = bindTest.bind(obj);

bindTest2();
```
실행하면 제대로 `egoing`이 나온다.

즉, `bind()` 함수에 들어간 `obj` 객체가 `bindTest2`의 `this` 객체가 되는 것이다. 

이때 `bindTest2`는 `bindTest` 함수와 내용은 같다.ㅁ