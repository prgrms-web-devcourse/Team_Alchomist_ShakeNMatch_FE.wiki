useClickAway 훅을 작성하며, 이벤트와 이벤트 리스너와 관련된 타입들을 제대로 정의하지 못해 오류가 발생했다.  

문제가 됐던 상황을 자바스크립트로 작성하면 다음과 같다.
```javascript
const handleEvent = (e) => {
  if (!el.contains(e.target)) {
    saveHandler.current(e);
  }
};

document.addEventListener('mousedown', handleEvent);
```
자바스크립트였다면 문제가 되지 않았을 것이지만,  
이 코드를 타입스크립트로는 어떻게 바꿔줘야 했을까.  

먼저 이벤트 객체의 타입을 정의했다.
```typescript
const handleEvent = (e: MouseEvent) => {
  if (!el.contains(e.target)) {
    saveHandler.current(e);
  }
};

document.addEventListener('mousedown', handleEvent);
```
그러자 **e.target**에 오류가 발생한다.
```
Argument of type 'EventTarget | null' is not assignable to parameter of type 'Node | null'.
  Type 'EventTarget' is missing the following properties from type 'Node': baseURI, childNodes, firstChild, isConnected, and 43 more.
```
에러 로그를 살펴보면  
EventTarget 또는 null 타입인 인자 e의 e.target이 Node 또는 null을 받는 contains 메서드의 인자가 될 수 없기 때문인 듯하다.  

코드를 작성한 상황에서 클릭 이벤트는 HTMLElement를 대상으로 하기 때문에 e.target은 HTMLElement이다. 즉 Node 타입이라는 뜻이다.  
그러나 타입스크립트는 e.target이 Node 타입이라는 것을 확신할 수 없기 때문에 오류를 발생시킨다.  
따라서 타입 가드 또는 타입 단언을 통해 e.target이 Node 타입임을 보장시켜서 오류를 해결할 수 있었다.
  
  
\+
이런 저런 시도를 해보다가, 인수인 e를 이벤트 타입으로 정의해주는 방법 말고도 이벤트 리스너 함수 자체에 타입을 정의해줄 수도 있다는 것을 알게 되었다.
```typescript
const handleEvent: EventListener = (e) => {
  if (!el.contains(e.target as HTMLElement)) {
    saveHandler.current(e);
  }
};

document.addEventListener('mousedown', handleEvent);
```
이렇게 handleEvent 함수 자체를 ```EventListener``` 타입으로 정의하면 인자에 이벤트 타입을 지정해줄 필요도 없다.  
EventListener 함수의 인자는 무조건 이벤트이기 때문이다. 물론 이 경우에도 e.target이 Node 타입이라는 것은 보장해줘야 한다.