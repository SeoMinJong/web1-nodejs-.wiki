# Middleware 정의
req객체, res객체를 가지고 있고 어플리케이션의 요청과 응답 사이에서 중간에 목적에 따라 처리하는 함수이다.

# Middleware 쓰임새
여러 경로에서 사용되는 기능을 미리 정의하여 코드의 복잡성을 줄이며 순차적으로 실행됨에 따라 필요한 작업을 수행시킬 수 있다.

#Middleware 구조
<pre><code>
const logger = (req, res, next) => {
  console.log(`Request ${req.path}`);
  next();`
};
</pre></code>
 
<pre><code>
const auth = (req, res, next) => {
  if (!isAdmin(req)) {
    next(new Error("Not Authorized"));
    return;
  }
  next();
};
</pre></code>

미들웨어 함수의 구조로 req, res, next 인자를 구성하면 미들웨어가 작성된다.
req, res 객체를 통한 HTTP의 요청과 응답을 완료하게 되면 next를 통한 다음 미들웨어로 넘어가게 된다.

# Middleware 종류
Application-level middleware, Router-level middleware, Error-handling middleware, Built-in middleware, Third-party middleware가 있다.
## Application-level middleware
app.use(), app.METHOD() 함수를 이용해 app 오브젝트의 인스턴스를 작성하고 미들웨어를 어플레케이션 영역에서 지정한 경로대로 처리 가능하게 한다.

<pre><code>
app.use('/user/:id', function(req, res, next) {
  console.log('Request URL:', req.originalUrl);
  next();
}, function (req, res, next) {
  console.log('Request Type:', req.method);
  next();
});
</pre></code>

이와 같이 인수인 함수를 여러개를 넣어 순차적인 미들웨어 실행도 가능하다.

## Router-level middleware
express.Router() 인스턴스에 바인드 된다는 점을 제외하면 Application-level middleware와 동일한 기능을 수행한다.
특정 root url을 기점으로 기능이나 로직별로 라우팅을 나눠서 관리할 수 있다는 점으로 사용한다.
ex) /template -> /template /html, /template/list, /template/... 등 template로 사용되는 root url은 작성된 Router middleware에 대한 영향을 받을 수 있게 한다.
## Error-handling middleware
미들웨어 인자로 err가 추가된 function(err, req, res, next)로 구성되게 한다.
단순히 에러가 발생하였을 때 이를 핸들링 하기 위한 미들웨어다.
## Third-party middleware
외부에서 개발된 미들웨어를 사용하는 기능을 수행하고, npm install을 통해 미리 작성된 미들웨어를 설치하여 사용할 수 있다.

<pre><code>
$ npm install cookie-parser
var express = require('express');
var app = express();
var cookieParser = require('cookie-parser');

app.use(cookieParser());
</pre></code>


출처 : https://lakelouise.tistory.com/211