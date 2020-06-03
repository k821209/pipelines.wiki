starting react.js 
```sh
# node.js 가 설치되어야함 
> node -v 
# npm 이 설치되어있을것 
# npx 를 설치해야함 
> npm install npx -g # global install로 npx를 설치함 
# 원하는 디렉토리를 만들고
> npx create-react-app {appName} 
# VSC로 열기
> code {appName}
# 기본 파일 관리 
# package.json 
## scripts 의 test, eject는 삭제 
# 테스트 실행 
> npm start 
# git 붙이기
> git init
> 등등
```
```javascript
# index.js
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';


ReactDOM.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
  document.getElementById('root')
);
```
```javascript
# app.js
import React from 'react';

function App() {
  return (
    <div className="App">
    </div>
  );
}

export default App;
```


```sh
# ngrok 설치. 저렇게 안하면 에러남. 
$ npm install -g ngrok --unsafe-perm=true --allow-root
$ ngrok http 3000 # port 3000인 경우 
```

```sh
$ npx create-react-app weather
```