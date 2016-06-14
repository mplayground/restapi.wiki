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