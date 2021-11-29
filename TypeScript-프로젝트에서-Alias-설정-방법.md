## 추가적인 경로 설정
```json
// tsconfig.json
{
"extends": "./tsconfig.path.json",
...
}

// tsconfig.path.json
{ 
  "compilerOptions": { 
    "baseUrl": ".", 
    "paths": { // Alias 경로 별칭 및 실제 경로
      "@base/*": [
        "src/components/base/*" ]
    } 
  } 
}

```

## StoryBook Alias 설정 방법

```javascript
// main.js

export default {
  "webpackFinal": async (config) => {
    config.resolve.alias["@base"] = path.resolve(__dirname, "../src/components/base");
    config.resolve.alias["@components"] = path.resolve(__dirname, "../src/components");
    config.resolve.alias["@hooks"] = path.resolve(__dirname, "../src/hooks");
    config.resolve.alias["@utils"] = path.resolve(__dirname, "../src/utils");
    config.resolve.alias["@"] = path.resolve(__dirname, "../src");
    return config;
  },
  "typescript": {
    check: false,
    checkOptions: {},
    reactDocgen: 'react-docgen-typescript',
    reactDocgenTypescriptOptions: {
      shouldExtractLiteralValuesFromEnum: true,
      propFilter: (prop) => (prop.parent ? !/node_modules/.test(prop.parent.fileName) : true),
    },
  },
  ...
}
```