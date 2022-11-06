- install express.js `npm i express --save`
  - –save or -S: When the following command is used with npm install this will save all your installed core packages into the dependency section in the package. json file

- use `verifyClient` property function to check 
```javascript
const WebSocket = require('ws')
const express = require('express')
const app = express()
const path = require('path')

app.use('/', express.static(path.resolve(__dirname, '../client')))

const server = app.listen(9876)

// const server = require('http').createServer()

const wss = new WebSocket.Server({
    //port: 9876
    //server: server
    server,
    verifyClient: (info) => {
        //const user = getExpressSession(info)
        // return user.isAdmin // return false will give credential error
        console.log(info)
        return true
    }
})
```