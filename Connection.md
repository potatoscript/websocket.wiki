# 🌐 **Basic Connection**  

## **What is a WebSocket Connection?** 🤔  
A **WebSocket connection** is like a **magic telephone** ☎️ that lets the client (browser) and server **talk to each other instantly**! Unlike normal web pages that keep **asking** for new messages, WebSockets allow us to **send and receive messages instantly** in **real time**.  

---

## ⚙️ **Step 1: Create a WebSocket Server**  
💡 **Why do we need a server?**  
The server is like a **radio station 📡**—it sends and receives messages from clients (browsers).  

### **📌 Create a New JavaScript File**  
1️⃣ Open your project folder **websocket-demo**.  
2️⃣ Create a new file called **server.js**.  
3️⃣ Open the file in **VS Code** or any code editor.  

---

### **📌 Write the WebSocket Server Code**  
Inside **server.js**, add the following code:  

```js
// 🛠️ Import the WebSocket library
const WebSocket = require("ws");

// 📡 Create a WebSocket server on port 8080
const wss = new WebSocket.Server({ port: 8080 });

console.log("✅ WebSocket server is running on ws://localhost:8080");

// 📞 Listen for client connections
wss.on("connection", (ws) => {
    console.log("🔗 A client has connected!");

    // 📩 Listen for messages from the client
    ws.on("message", (message) => {
        console.log("📨 Received:", message.toString());
        
        // 🔄 Send a reply back to the client
        ws.send("🔔 Server says: Message received!");
    });

    // ❌ Handle client disconnections
    ws.on("close", () => {
        console.log("🚪 A client has disconnected.");
    });
});
```

### **📝 Explanation of the Code**  
✅ **Import the WebSocket library** to use WebSockets.  
📡 **Create a WebSocket server** that listens on port `8080`.  
📞 **Detect when a client connects** and send/receive messages.  
📨 **Print received messages** and send a response.  
🚪 **Handle disconnections** when a client leaves.  

---

## 🚀 **Step 2: Run the WebSocket Server**  
💡 **Now, let’s start our server!**  

1️⃣ Open your terminal or command prompt.  
2️⃣ Make sure you're inside the **websocket-demo** folder.  
3️⃣ Run this command:  
   ```sh
   node server.js
   ```
4️⃣ You should see:  
   ```
   ✅ WebSocket server is running on ws://localhost:8080
   ```

🎉 **Congratulations! Your WebSocket server is now running!** 🎉  

---

## 🖥️ **Step 3: Create a WebSocket Client (HTML + JavaScript)**  
💡 **Now we need a "listener" (client) to connect to our server!**  

### **📌 Create a New HTML File**  
1️⃣ Create a new file called **client.html** inside your **websocket-demo** folder.  
2️⃣ Open the file in **VS Code** or any text editor.  

---

### **📌 Write the WebSocket Client Code**  
Inside **client.html**, add this code:  

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebSocket Client 🌐</title>
</head>
<body>
    <h2>📡 WebSocket Client</h2>
    <button onclick="sendMessage()">📩 Send Message</button>
    <p id="status">🔴 Disconnected</p>
    <p id="messages"></p>

    <script>
        // 🔌 Create a WebSocket connection to the server
        const socket = new WebSocket("ws://localhost:8080");

        // 🔄 Connection opened
        socket.onopen = function () {
            document.getElementById("status").textContent = "🟢 Connected to Server!";
            console.log("✅ Connected to WebSocket server");
        };

        // 📩 Handle incoming messages
        socket.onmessage = function (event) {
            console.log("📨 Server:", event.data);
            document.getElementById("messages").innerHTML += "<p>📨 " + event.data + "</p>";
        };

        // 🚪 Handle connection close
        socket.onclose = function () {
            document.getElementById("status").textContent = "🔴 Disconnected";
            console.log("❌ Disconnected from WebSocket server");
        };

        // 📤 Send a message to the server
        function sendMessage() {
            socket.send("Hello Server! 🌍");
            console.log("📩 Sent: Hello Server! 🌍");
        }
    </script>
</body>
</html>
```

---

## 📝 **Explanation of the Code**  
🟢 **Creates a WebSocket connection** to the server.  
📩 **Sends a message** when the button is clicked.  
📨 **Receives messages** from the server and displays them.  
🔴 **Handles disconnections** when the server stops.  

---

## 🚀 **Step 4: Test the WebSocket Connection**  

1️⃣ **Start the WebSocket server**:  
   ```sh
   node server.js
   ```
   ✅ You should see:  
   ```
   ✅ WebSocket server is running on ws://localhost:8080
   ```

2️⃣ **Open the client (HTML page)**:  
   - Open **client.html** in a web browser (Chrome, Edge, Firefox).  
   - You should see **"WebSocket Client"** and a **📩 Send Message** button.  

3️⃣ **Click the "📩 Send Message" button**:  
   - The server will print:  
     ```
     📨 Received: Hello Server! 🌍
     ```
   - The client will display:  
     ```
     🔔 Server says: Message received!
     ```


---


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