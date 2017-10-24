#### 1，安装log4js
```bash
$ npm install log4js --save
```
#### 2，放到项目根目录下的config里，新建配置文件log4js.json
<p>dateFile 输出到文件内</p>
<p>filename 写入日志文件的路径</p>
<p>pattern  日志文件的命名格式</p>
<p>alwaysIncludePattern 默认为false 将模式包含在当前日志文件的名称以及备份中</p>
<p>compress 默认为false 在滚动期间压缩备份文件（备份文件将具有.gz扩展名）</p>
<p>level    配置日志的输出级别,ALL->TRACE->DEBUG->INFO->WARN->ERROR->FATAL->MARK->OFF八个级别</p>

```json
{
  "appenders": {
    "everything": {
      "type": "dateFile",
      "filename": "./log/",
      "pattern": "yyyy-MM-dd.log",
      "alwaysIncludePattern": true,
      "compress": true
    }
  },
  "categories": {
    "default": {
      "appenders": [ "everything" ],
      "level": "debug" 
    }
  }
}
```

#### 3，在bin/www启动文件里，初始化log4js配置
```javascript
//初始化配置log4js
var log4js = require('log4js');
log4js.configure('./config/log4js.json');
```

#### 4，修改app.js文件
```javascript
//注释掉之前使用morgan代码，用log4js替代

//var logger  = require('morgan');
var log4js = require('log4js');

//var logger = require('morgan');
var log = log4js.getLogger("app");

//http 请求日志使用log4js替代
//var accessLogStream = FileStreamRotator.getStream({
//    date_format: 'YYYYMMDD',
//    filename: path.join(logDirectory, 'access-%DATE%.log'),
//    frequency: 'daily',
//    verbose: false
//})
//app.use(logger('combined',{stream:accessLogStream}));
app.use(log4js.connectLogger(log4js.getLogger("http"), { level: 'auto' }));
```

#### 5，重启应用后,访问 <a>http://localhost:3000/users</a>，将会在log目录下看到日志文件,打开文件，可以看到下面内容：
```log
[2017-10-23 17:35:28.079] [DEBUG] users - debugdebugdebug
[2017-10-23 17:35:28.082] [INFO] users - infoinfoinfoinfo
[2017-10-23 17:35:28.083] [WARN] users - warnwarnwarnwarn
[2017-10-23 17:35:28.083] [ERROR] users - errorerrorerrorerror
[2017-10-23 17:35:28.083] [FATAL] users - fatalfatalfatalfatalfatal
```
