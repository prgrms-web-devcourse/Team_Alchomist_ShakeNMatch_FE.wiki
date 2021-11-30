기존의 interface 를 정의할때의 extends는 뒤의 타입을 상속하여 확장한다, 라는 의미를 가진다.
반면 제네릭 속의 extends는 뒤의 타입을 상속하는 타입만으로 제약한다.. 라는 뜻을 가진다!
```typescript

interface Type1 {
  a: string;
  b: string;
  c: string;
}

interface Type2 {
  d: string;
}

interface Type3 extends Type1 {
  d: number;
}

type Type4<T extends Type1> = T; // Type1 + 알파 인 타입 T만을 받게다는 뜻. Type1를 상속받아 T를 확장한다는 뜻이아니다!

const a: Type4<Type2> = {a:'1', b:'2', c:'3', d:'4'}; // Type2는 Type1로부터 상속받지 않은 인터페이스이므로 에러가 나타난다. (a, b, c 키값이 없기때문에 )

const b: Type4<Type3> = {a:'1', b:'2', c:'3', d:4}; // Type3는 Type1로부터 상속받은 인터페이스이므로 에러가 나타나지 않는다.
```

이와 같은 형태를 활용하여, 제네릭을 이용해 타입을 동적할당 할당 하되, 제약조건을 명시할수 있게끔 활용할수 있다.