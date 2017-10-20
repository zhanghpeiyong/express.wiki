### morgan的详细使用方法见https://segmentfault.com/a/1190000007769095
```javascript
//app.js文件中引入morgan木块，
var logger = require('morgan');
//打印日志到日志到控制台
app.use(logger('dev'));

//或者打印日志到日志文件
var accessLogStream = fs.createWriteStream(__dirname+'/access.log',{flags:'a'});
app.use(logger('combined',{stream:accessLogStream}));

```