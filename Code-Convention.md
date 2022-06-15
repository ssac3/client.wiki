## eslint 설정
```javascript
//.eslintrc.js
 
module.exports = {
  env: {
    browser: true,
    es2021: true,
  },
  extends: [
    'plugin:react/recommended',
    'airbnb',
  ],
  parserOptions: {
    ecmaFeatures: {
      jsx: false,
    },
    ecmaVersion: 12,
    sourceType: 'module',
  },
  plugins: [
    'react',

  ],
  rules: {
    // 확장자 허용 (JSX not allowed in files with extension '.tsx')
    'react/jsx-filename-extension': [2, { extensions: ['.js', '.jsx'] }],
    'no-multiple-empty-lines': 0,
    'object-curly-spacing': 0,
    'object-curly-newline': 0,
    'react/self-closing-comp':0,
    'comma-dangle': ['error', 'never'],
    "arrow-parens": 0,
  },

  settings: {
    react: {
      // eslint-plugin-react에게 사용하고 있는 리액트의 버전을 알아서 탐지하도록 한다.
      version: 'detect',
    },
    // 해당 확장자 모듈 가져오도록 등록
    'import/resolver': {
      node: {
        extensions: ['.js', '.jsx', '.ts', '.tsx'],
        moduleDirectory: ['node_modules', 'src/'],
      },
    },
  },
};
```

## prettier 설정
```javascript
// .prettierrc.js
module.exports = {
  semi: true,
  trailingComma: "all",
  singleQuote: true,
  printWidth: 8 ,
  tabWidth: 2,
  bracketSameLine: false,
};
```

