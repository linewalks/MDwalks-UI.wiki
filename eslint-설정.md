***visual studio 의 extension 인 eslint 설치하면 열러있는 파일에 대해 eslint 가 적용된다***

**package.json 에 추가**
- ./src/는 폴더 구조에 맞게 수정
```
"scripts": {
  "lint": "eslint ./src/**/*.js",
  "lint:fix": "eslint ./src/**/*.js --fix"
},

"devDependencies": {
  ...
  "eslint": "^6.6.0",
  "eslint-config-airbnb": "^18.0.1",
  "eslint-plugin-import": "^2.18.2",
  "eslint-plugin-jsx-a11y": "^6.2.3",
  "eslint-plugin-react": "^7.16.0",
  "eslint-plugin-react-hooks": "^2.3.0"
}
```

**.eslintignore** 생성
```
/node_modules/**
```

**.eslintrc.js** 생성
```
module.exports = {
    "env": {
        "browser": true,
        "es6": true,
        "jest": true,
        "commonjs": true
    },
    "extends": ["eslint:recommended", "plugin:react/recommended", "airbnb", "airbnb/hooks"] ,
    "globals": {
        "Atomics": "readonly",
        "SharedArrayBuffer": "readonly"
    },
    "parserOptions": {
        "ecmaFeatures": {
            "jsx": true
        },
        "ecmaVersion": 2018,
        "sourceType": "module"
    },
    "plugins": [
        "react"
    ],
    "rules": {
        'react/jsx-filename-extension': [1, {
          "extensions": [".js", ".jsx"]
        }],
        // 더블도 지원해야 하는 경우가 있을까?
        'quotes': ['error', 'single', {
          'allowTemplateLiterals': true
        }],
        'semi': ['off', 'always'],
        // package.json 의 alias 를 가져 와야 하는가?
        "import/no-unresolved": "off",
        // children 를 선언할 필요는 없지 않을까?
        "react/prop-types": [2, { ignore: ['children', 'style'] }],
    }
};
```