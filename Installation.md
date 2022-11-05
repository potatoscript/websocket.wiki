# home
[Websockets Reference Doc](https://github.com/websockets/ws#api-docs)
* Install node.js
* Install live server in the VS Code
* Create a project 
  - server folder
    - index.js
    - run `npm init -y` and `npm i ws --save` 
    - and it will create the following folder and files for you
      - node_modules
      - package.json
      - package-lock.json
  - client folder
    - index.html
    - script.js

- Connect to your webSocket
  - `const ws = new WebSocket('ws://127.0.0.1:9876')`
- Send message `ws.send("some message here")`

- Access connection from the front end to the back end
  - install nodemon `npm i -g nodemon`
  - next run `nodemon index.js`
  - after install the nodemon and run it you can receive the message with 
  ```javascript
   const WebSocket = require('ws')

   const wss = new WebSocket.Server({
      port: 9876
   })

   wss.on('connection', function(ws){
      ws.send("Hello from the server")
   })
  ```
- to get the message data of client from the server
```javascript
ws.on('message',function(data){
   console.log(data)
})
```
- to get the message data of server from the client
```javascript
ws.onmessage=function(data, isBinary){
    const message = isBinary ? data : data.toString();
    console.log(message)
}
```

- resend back the message of client from the server
```javascript
ws.on('message',function message(data, isBinary){
   const message = isBinary ? data : data.toString();
   ws.send(message)
})
```

- To make a connection from client side
```javascript
const url = 'ws://localhost:9876/websocket'
const server = new WebSocket(url)

server.onopen = function(){
    server.send("Hi")
    server.send("this is lim")
}
```

- add multiple client in the server
```javascript
wss.on('connection', function(ws){
    //ws.send("Hello from the server")
    ws.on('message',function message(data, isBinary){
       const message = isBinary ? data : data.toString();
       //ws.send(message)
       wss.clients.forEach(function each(client){
           if(client.readyState === WebSocket.OPEN){
                client.send(message)
           }
       })
    })
})
```
- webSocket readyState
  - ![image](https://user-images.githubusercontent.com/55839355/200106912-896e6aab-a9a7-4c52-a964-3b3d1668e071.png)




