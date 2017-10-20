```javascript
//app.js文件中引入morgan木块
var logger = require('morgan');
//打印日志到日志到控制台
app.use(logger('dev'));

//打印日志到日志文件
//var accessLogStream = fs.createWriteStream(__dirname+'/access.log',{flags:'a'});//创建一个写入流
//app.use(logger('combined',{stream:accessLogStream}));
```