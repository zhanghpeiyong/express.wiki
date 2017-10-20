我开发了一个nodeJs项目。因为nodeJs是单进程的，所以只能支持单核cpu。我如果想充分利用多核cpu，可以使用PM2这个模块吗？
答：对PM2模块，就是起这个作用的，pm2 是一个带有负载均衡功能的Node应用的进程管理器，热重载，后台运行，有非常直观的控制台监测

建议在Linux或者Mac下进行，windows下出现无限弹CMD的问题

安装PM2
```shell
$ npm install -g pm2
$ pm2 start app.js -i 4 //后台运行pm2，启动4个app.js 
```