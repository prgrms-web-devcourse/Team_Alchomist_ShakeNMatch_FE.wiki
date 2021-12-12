config 파일에 다음과 같은 presets을 적용시켜준다 ( 우리 프로젝트같은경우는 craco.config.js )
```javascript
  babel: {
    presets: [
       ...
      ['@babel/preset-react', { runtime: 'automatic' }]
    ]
  }
```


참고: https://reactjs.org/blog/2020/09/22/introducing-the-new-jsx-transform.html
