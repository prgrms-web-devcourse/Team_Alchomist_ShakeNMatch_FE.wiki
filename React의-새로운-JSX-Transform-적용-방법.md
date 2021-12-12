config 파일에 다음과 같은 presets을 적용시켜준다
```javascript
  babel: {
    presets: [
       ...
      ['@babel/preset-react', { runtime: 'automatic' }]
    ]
  }
```


참고: https://reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html
