1，nodejs中使用session需要先安装cookie-parser，按照之前章节中的步骤安装完express后，就已经自动给你安装了cookie-parser模块，并且引入了cookie-parser
```javascript
var cookieParser = require('cookie-parser');    #引入模块
app.use(cookieParser());        #挂载中间件，可以理解为实例化
```
然后再按装express-session模块，执行下面命令进行安装
```shell
$ npm install express-session --save
```
2，安装完express-session模块后，代码里引入并实例化，其中session选项设置参见 
https://github.com/expressjs/session#options
```javascript
var session = require('express-session');
app.use(session({
    secret: 'loovee2398511122',//session秘钥
    resave: false,
    saveUninitialized: true,
    cookie: { secure: true }
}))
```
3，引入并挂载好express-session模块后，即可在nodejs中使用session,例如我在index.js中
```javascript
router.get('/', function(req, res, next) {
    req.session.test1 = 'loovee'
    console.log(req.session.test1);
    res.render('index', { title: 'Express' });
});
```
4. 获取session
```javascript
var session = req.session      //获取session集合
var value = req.session.key    //获取名称为key的session的值
```
5. 销毁session
```javascript
req.session.destroy()        //清空所有session
req.session.key.destroy()    // 销毁名称为key的session的值
```