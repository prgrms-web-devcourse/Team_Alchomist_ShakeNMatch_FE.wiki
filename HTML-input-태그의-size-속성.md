# 현상
```javascript
export interface InputProps extends HTMLAttributes<HTMLInputElement> {
  fontSize: SizeType;
  size: SizeType; //'xs'|'sm'|'md'|'lg'|'xl'
}

const StyledInput = styled.input<InputProps>`
  width: ${({ inputSize }): string => INPUT_SIZE[inputSize].width};
  height: ${({ inputSize }): string => INPUT_SIZE[inputSize].height};
  font-size: ${({ fontSize }): string => FONT_SIZE[fontSize]};
  border-radius: 1rem;
`;
```

그 결과, 'styled.input' 의 size 속성 never 형식에 string을 할당 할 수 없습니다' 의 에러가 발생함.

# 원인
input HTML 태그에는 여러 속성들이 있는데, 그 중 size 라는 속성이 기본으로 존재한다.이 size라는 속성은 얼마나 많은 글자가 인풋 태그 안에서 한 번에 보일지를 결정하는 속성이다. 숫자 텍스트를 값으로 받는다. 여기에 숫자 텍스트가 아닌 다른 string값을 넣으려고 했기 때문에 발생했던 에러였다. input 태그의 size 속성의 기본값은 20이며, 간단한 사용법은 다음과 같다.다만, 이 속성이 인풋 요소의 너비를 문자 수대로 제한하는 속성값은 아니고, 앞에 언급한 역할을 하는 속성은 maxlength임을 새로 알게 되었다.

```javascript
<input type="text" name="address" size="40">
```

# 해결
```javascript
export interface InputProps extends HTMLAttributes<HTMLInputElement> {
  fontSize: SizeType;
  inputSize: SizeType;
}
```
InputProps 인터페이스 객체의 size 키값을 inputSize로 바꿔줌으로써 해결했다.

참고자료: [링크](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/text )