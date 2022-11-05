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
    ```js
    wss.on('connecion', function(){
        
    })
    ```







