### 1. git clone

![image](https://user-images.githubusercontent.com/19660039/122726866-62966580-d2b1-11eb-8080-2f7f7d9c54dc.png)

https://github.com/doobee98/twitter-clone-frontend.git 으로부터 git clone을 수행한다. 수행결과로 'twitter-clone-frontend' 폴더가 생성될 것이다. 이후의 작업은 해당 폴더에서 진행하면 될 것이다.


### 2. install packages & libraries

``` yarn start ``` 를 통해서 본 프로젝트를 진행하며 필요한 패키지와 라이브러리를 설치한다. 이 때 tsconfig.json파일이 생성되는데 ```"baseURL": "./src",```` 코드를 추가해주면 ```./src```를 절대 경로로 가진다.


### 3. coding convention : eslint && prettier

본 프로젝트의 코딩 컨벤션, 스타일링은 eslint와 prettier에 기반한다.

## eslint
- ** eslint 익스텐션 설치 **
vscode의 ExTENSIONS에서 eslint를 설치, Enable한다.
![image](https://user-images.githubusercontent.com/19660039/122727865-79898780-d2b2-11eb-9836-97a4659bc792.png)

- ** 프로젝트에서 eslint 설치 *
```npm install -D eslint```

- ** eslint 적용 **
프로젝트의 루트폴더에서 ```npx eslint --init``` 커맨들를 실행한다.
이 때, 타입스크립트를 사용하냐는 Does your project use TypeScript? 질문에 y를 선택해야하고, 
여러 플러그인들을 설치하겠냐는 
The config that you've selected requires the following dependencies:
@typescript-eslint/eslint-plugin@latest @typescript-eslint/parser@latest
Would you like to install them now with npm? (Y/n)
질문에 y를 선택한다.

- ** 추가 플러그인 설치 **
```
npm i -D eslint-config-airbn
```

```
npm i -D eslint-plugin-react eslint-plugin-react-hooks
npm i -D eslint-plugin-jsx-a11y eslint-plugin-import eslint-plugin-prettier eslint-config-prettier
```

- ** eslintrc.json파일에 코드 넣기 **
![image](https://user-images.githubusercontent.com/19660039/122728321-fae11a00-d2b2-11eb-9cc7-38805b733700.png)
위와 같은 파일에 다음과 같은 코드를 삽입한다.

```
module.exports = {
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint', 'prettier'],
  extends: [
    'airbnb', // or airbnb-base
    'plugin:react/recommended',
    'plugin:jsx-a11y/recommended', // 설치 한경우
    'plugin:import/errors', // 설치한 경우
    'plugin:import/warnings', // 설치한 경우
    'plugin:@typescript-eslint/recommended',
    'plugin:prettier/recommended',
  ],
  rules: {
    'linebreak-style': 0,
    'import/prefer-default-export': 0,
    'prettier/prettier': 0,
    'import/extensions': 0,
    'no-use-before-define': 0,
    'import/no-unresolved': 0,
    'react/react-in-jsx-scope': 0,
    'import/no-extraneous-dependencies': 0, // 테스트 또는 개발환경을 구성하는 파일에서는 devDependency 사용을 허용
    'no-shadow': 0,
    'react/prop-types': 0,
    'react/jsx-filename-extension': [
      2,
      { extensions: ['.js', '.jsx', '.ts', '.tsx'] },
    ],
    'jsx-a11y/no-noninteractive-element-interactions': 0,
    '@typescript-eslint/explicit-module-boundary-types': 0,
  },
  settings: {
    'import/resolver': {
      node: {
        extensions: ['.js', '.jsx', '.ts', '.tsx'],
      },
    },
  },
};
```

## prettier

- ** prettier extension 설치 **
![image](https://user-images.githubusercontent.com/19660039/122728510-2cf27c00-d2b3-11eb-8e01-3437859daaaa.png)

- ** 프로젝트에서 prettier 설치 **
```npm install -D prettier```

- ** 포매팅 규칙 생성 **
![image](https://user-images.githubusercontent.com/19660039/122728660-51e6ef00-d2b3-11eb-9e66-952e82fec38d.png)
프로젝트 루트 폴더에 .prettierrc파일을 생성하고 다음과 같은 코드를 삽입한다.
```
{
  "singleQuote": true, 
  "semi": true,
  "useTabs": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 80,
  "arrowParens": "always",
  "orderedImports": true,
  "bracketSpacing": true,
  "jsxBracketSameLine": false
}
```

- ** 전역 설정 **
```setting.json```파일을 수정함으로써 prettier를 전역으로 설정한다.
```
{ 
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "window.zoomLevel": -1,
  "editor.formatOnSave": true,
  "[javascript]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[javascriptreact]":{ "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[typescript]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[typescriptreact]": { "editor.defaultFormatter": "esbenp.prettier-vscode" }
}
```


### 4. Reference
https://velog.io/@junghyeonsu/React-create-react-app-Typescript-%EC%B4%88%EA%B8%B0-%EC%84%B8%ED%8C%85-%EC%99%84%EB%B2%BD-%EC%A0%95%EB%A6%AC