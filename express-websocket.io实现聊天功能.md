# 服务器端发消息到客户端
```javascript
//回复当前请求客户端
socket.emit('message', "this is a test");

// 回复所有客户端，除了当前请求客户端
socket.broadcast.emit('message', "this is a test");

// 回复所有客在game房间里的所有客户端，除了当前请求客户端
socket.broadcast.to('game').emit('message', 'nice game');

//回复所有客户端，包括当前请求客户端
io.sockets.emit('message', "this is a test");

// 回复所有客在game房间里的所有客户端，包括当前请求客户端
io.sockets.in('game').emit('message', 'cool game');

//获取socketid和room
var io = require('socket.io')(server);
io.on('connection', function (socket) {
    var socketId = socket.id;
    socket.on('send', function (id, msg) {
        let rooms = Object.keys(socket.rooms);
            rooms = rooms[0]；
           console.log(rooms);
    });
});
// 发给指定的socketid客户端,socketId获取方法见下文
io.sockets.to(socketId).emit('news', '只有你看得见---socketId');
io.sockets.to(rooms).emit('news', '只有你看得见---rooms');


```