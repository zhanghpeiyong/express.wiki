### 1，安装log4js
```bash
$ npm install log4js
```
<p>dateFile 输出到文件内</p>
<p>filename 写入日志文件的路径</p>
<p>pattern  日志文件的命名格式</p>
<p>alwaysIncludePattern （默认为false） - 将模式包含在当前日志文件的名称以及备份中</p>
<p>compress （默认为false） - 在滚动期间压缩备份文件（备份文件将具有.gz扩展名）</p>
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