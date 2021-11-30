ReactElement와 JSX.Element는 ```React.createElement``나 ```JSX``를 통해 생성된 결과다.

ReactElement를 들여다보면 다음과 같다.
```react
interface ReactElement<P = any, T extends string | JSXElementConstructor<any> = string | JSXElementConstructor<any>> {
        type: T;
        props: P;
        key: Key | null;
    }
```
ReactElement는 type과 props, key를 가지는 객체다.
즉, 컴포넌트에 대해서 정의하고 있는 객체라고 생각하면 될듯.

JSX라는 네임스페이스의 element를 살펴보면 다음과 같다.
```react

interface Element extends React.ReactElement<any, any> { }
```
ReactElement에 <any, any> 제네릭을 준 것을 알 수 있다. 즉 JSX.Element는 type과 props가 any인 ReactElement이다.