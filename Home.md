🐤 Welcome to the EasyTweet wiki!

## 🌈 목표
+ Typescript 정복!
+ SCSS 정복!
+ Recoil 정복!
+ 프론트엔드를 경험해보지 못한 사람도 이해할 수 있도록 쓰자!

## 🌈 설치
+ react
```shell
$ npm create vite@latest easytweet -- --template react-ts # vite로 시작하기
$ npm install
```
+ react-router-dom
```shell
$ npm install react-router-dom
```
+ eslint
```shell
$ npx eslint --init # eslint 설치
✔ Ok to proceed? (y)
✔ How would you like to use ESLint? · style
✔ What type of modules does your project use? · esm
✔ Which framework does your project use? · react
✔ Does your project use TypeScript? · Yes
✔ Where does your code run? · browser
✔ How would you like to define a style for your project? · guide
✔ Which style guide do you want to follow? · airbnb
✔ What format do you want your config file to be in? · JSON
✔ Would you like to install them now with npm? · Yes
✔ Which package manager do you want to use? · npm

$ npm i -D eslint-config-airbnb-base
$ npm i -D eslint-plugin-react eslint-plugin-react-hooks
$ npm i -D eslint-plugin-jsx-a11y eslint-plugin-import eslint-plugin-prettier eslint-config-prettier
$ npm i -D prettier
```
+ SCSS
```shell
$ npm i -g node-sass
$ npm i sass --save-dev
```
+ typescript
```shell
$ npm i -g typescript
```
+ axis
```shell
$ npm i axios
```
+ json-server
```shell
$ npm i json-server
```
## 🌈 시작하기
```shell
$ npm run dev # react 시작하기
$ npx json-server db.json -p 4000 # db는 4000포트로 연결
```