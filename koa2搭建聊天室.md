> curl --silent --location https://rpm.nodesource.com/setup_10.x | sudo bash -
> 安装nodejs10.0: yum -y install nodejs
> 修改成淘宝源： npm config set registry http://registry.npm.taobao.org/
> 安装koa2 npm install koa
> 安装koa2脚手架工具： npm install -g koa-generator
> 在项目目录下：koa2 wcschoolNode && cd wcschoolNode
> 安装依赖： npm install

> 安装pm2: npm install pm2 -g
> 启动koa2项目： pm2 start ./bin/www -i 0 --name 'wcschoolNode'
> 浏览器打开：http://localhost:3000/

> 安装koa-websocket: npm install koa-websocket 
> koa-websocketw文档见： https://www.npmjs.com/package/koa-websocket
> pm2 start ./bin/www -i 0 --name 'koaNode'

> 安装ejs引擎：
> npm install ejs --save

> const ejs = require('ejs');
