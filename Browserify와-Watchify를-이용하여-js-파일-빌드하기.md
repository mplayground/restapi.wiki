### Browserify와 Watchify를 이용하여 js 파일 빌드하기

react 파일을 빌드하면 html파일에서 사용할 js파일을 생성하게 된다. 수정일 일어날때마다 매번 빌드하면 귀찮다. 그래서 수정하는 대표 파일을 모니터링하고, 변경이 일어나면 자동으로 빌드가 되도록 설정을 한다.

browserify와 watchify을 global로 설치한다.
```
$ npm install -g browserify watchify
```