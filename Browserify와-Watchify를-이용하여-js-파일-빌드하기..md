
# @Deprecated( Webpack으로 전환, 다음 참조 [Webpack 설정](https://github.com/mplayground/restapi/wiki/Browserify%EC%97%90%EC%84%9C-Webpack%EC%9C%BC%EB%A1%9C-%EC%84%A4%EC%A0%95-%EB%B3%80%EA%B2%BD) )


react 파일을 빌드하면 html파일에서 사용할 js파일을 생성하게 된다. 수정할 때 마다 매번 빌드하면 귀찮다. 수정하는 대표 파일을 모니터링하고, 변경이 일어나면 자동으로 빌드가 되도록 설정을 한다.

browserify와 watchify을 global로 설치한다.
```
$ npm install -g browserify watchify
```

package.json에 다음 내용을 추가한다.
```
# package.json
{
  ...
  "scripts": {
    ...
    "build-js": "node build.js"
  },

```

Project root 디렉토리에 build.js 파일을 만들고 다음 내용을 추가한다.

```
#build.js

var fs = require("fs");
var browserify = require("browserify");
var watchify = require('watchify');

var b = browserify({
  entries:["./client/src/test-react-bootstrap.js"],
  cache: {},
  packageCache: {},
  plugin: [watchify]
}).transform("babelify", {presets: ["es2015", "react"]});

b.on("update",bundle);
bundle();

function bundle(){
  b.bundle().pipe(fs.createWriteStream("./client/dist/test-react-bootstrap.js"));
}

```

bundle()을 호출하여 최초 실행 시 ./client/src/test-react-bootstrop.js 파일을 빌드하여 ./client/dist/test-react-bootstrap.js 파일을 생성한다. 실제 html 파일에서는 ./client/src/dist/test-react-bootstrap.js 파일을 사용하게 된다.

```
#test-tab0.html

<script src="dist/test-react-bootstrap.js" text="text/babel"></script>

```

browserify에서 파일을 모니터링하고 있다가 "update" 이벤트가 발생하면 다시 bundle()을 호출하여 빌드 후 다시 파일을 갱신하게 된다.

다음과 같이 개발 중 실행을 해두면 된다.

```
$ npm run build-js
```

