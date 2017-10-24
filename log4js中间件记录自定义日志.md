```json
{
  "appenders": {
    "everything": {
      "type": "dateFile",//输出到文件内
      "filename": "./log/",//写入日志文件的路径
      "pattern": "yyyy-MM-dd.log",//日志文件的命名格式
      "alwaysIncludePattern": true,//（默认为false） - 将模式包含在当前日志文件的名称以及备份中
      "compress": true //（默认为false） - 在滚动期间压缩备份文件（备份文件将具有.gz扩展名）
    }
  },
  "categories": {
    "default": {
      "appenders": [ "everything" ],
      "level": "debug" //配置日志的输出级别,共ALL<TRACE<DEBUG<INFO<WARN<ERROR<FATAL<MARK<OFF八个级别
    }
  }
}
```