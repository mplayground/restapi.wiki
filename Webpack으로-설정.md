* 어떤 문제인지는 모르겠지만 Browserify을 상요하면 React가 두번 로딩되어 문제가 발생하여 Webpack 으로 변경함.

webpack, webpack-dev-server 설치

```
$ npm install webpack -g
$ npm install webpack --save-dev
```

webpack.config.js 설정

```
var path = require('path');
var webpack = require('webpack');

console.log(__dirname);

module.exports = {
  context: __dirname + '/client',
  entry: {
    test:'./src/main.js',
    student:'./src/student.js',
  },
  output: {
    path: path.resolve(__dirname,'./client/dist'), 
    publicPath: '/dist/',   
    filename: '[name].bundle.js'  
  },
  module: {
    loaders: [
      {
        test: /.jsx?$/,
        loader: 'babel-loader',
        exclude: /node_modules/,
        query: {
          presets: ['es2015', 'react']
        }
      }
    ]
  },
};

```

* entry : 번들 대상 목록을 나열한다.
* output.path : 번들 파일이 생성될 위치를 지정
* output.publicPath : 웹 배포위치  html에서 dist/[name].bundle.js로 지정해서 사용
* output.filename : 번들 파일 이름, 위 Entry에서 사용한 key값이 name을 대체한다.

위의 경우 client/dist/ 경로에 test.bundle.js와 student.bundle.js 파일이 생성된다.

### loader 설치하기
es2015와 jsx을 지원하는 babel loader을 설치한다.

```
$ npm install babel-loader --save-dev
```

### 편집파일 빌드하기, 자동
js파일을 편집하여 저장하면 자동으로 bundle 파일이 생성되도록 webpack을 실행한다.

```
$ webpack --watch
````

### webpack-dev-server
개발의 편의를 위해 webpack을 개발서버를 가지고 있으며, 파일을 편집할 때 마다 자동으로 화면을 갱신시켜주는 기능을 제공한다.

우선 webpack-dev-server을 설치한다.
```
$ npm install webpack-dev-server -g
$ npm install webpack-dev-server --save-dev
```

다음 명령어로 webpack-dev-server를 실행한다.
```
$ webpack-dev-server --progress --colors --port 8090
```

위 명령어는 8090으로 web server를 구동시킨다.

mPlayGround는 현재 client가 content-root이기 때문에 이를 지정해야 한다.

```
webpack-dev-server --content-base client/ --progress --colors --port 8090
```


