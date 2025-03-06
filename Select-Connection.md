# 🎯 **Select Connection with Express.js in WebSockets**  

## 🔍 **1. What is Express.js?**  

**Express.js** is a fast and simple web framework for **Node.js**. It helps us create **web servers** and **APIs** easily.  

💡 **Why use Express.js with WebSockets?**  
- WebSockets alone can handle **real-time** connections, but adding **Express.js** allows us to:  
  - Serve **HTML pages** 📄  
  - Create **REST APIs** 🌐  
  - Handle **WebSocket connections better** 🔗  

---

## 🏗️ **2. Setting Up Express.js with WebSockets**  

📌 First, create a new project folder:  

```sh
mkdir websocket-express
cd websocket-express
```

📌 Initialize the project with:  

```sh
npm init -y
```

📌 Install required packages:  

```sh
npm install express ws
```

✅ `express` → Handles web requests  
✅ `ws` → WebSocket library  

---

## 📌 **3. Creating the Express WebSocket Server**  

📂 **Create a new file**: `server.js`  

```javascript
const express = require('express');
const WebSocket = require('ws');

const app = express();
const PORT = 3000;

// Serve static files (like HTML, CSS, JS)
app.use(express.static('public'));

// Create an HTTP server using Express
const server = app.listen(PORT, () => {
    console.log(`✅ Server running on http://localhost:${PORT}`);
});

// Create a WebSocket server
const wss = new WebSocket.Server({ server });

console.log("✅ WebSocket Server is ready!");

// Store all connected clients
const clients = new Map();

// Handle WebSocket connections
wss.on('connection', (ws) => {
    const clientId = `User-${Math.floor(Math.random() * 1000)}`;
    clients.set(clientId, ws);
    console.log(`🔗 ${clientId} connected`);
    ws.send(`🆔 Your ID: ${clientId}`);

    // Handle messages
    ws.on('message', (message) => {
        console.log(`📩 ${clientId} says: ${message}`);
        
        if (message.startsWith("@")) {
            // Private message
            const [targetId, ...msgParts] = message.split(" ");
            const targetClient = clients.get(targetId.slice(1));
            if (targetClient) {
                targetClient.send(`🔒 Private from ${clientId}: ${msgParts.join(" ")}`);
            } else {
                ws.send(`⚠️ User ${targetId} not found.`);
            }
        } else {
            // Broadcast to all
            clients.forEach((client) => {
                if (client !== ws && client.readyState === WebSocket.OPEN) {
                    client.send(`📢 ${clientId}: ${message}`);
                }
            });
        }
    });

    ws.on('close', () => {
        console.log(`❌ ${clientId} disconnected`);
        clients.delete(clientId);
    });
});
```

---

## 📌 **4. Creating the WebSocket Client**  

📂 **Create a new folder** called `public` inside the project.  

📂 **Inside `public/`, create a new file**: `index.html`  

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebSocket with Express</title>
    <style>
        body { font-family: Arial, sans-serif; text-align: center; }
        input, button { padding: 10px; margin: 10px; }
        ul { list-style: none; padding: 0; }
        li { background: #f1f1f1; padding: 10px; margin: 5px; border-radius: 5px; }
    </style>
</head>
<body>
    <h2>💬 WebSocket Chat</h2>
    <input id="messageInput" type="text" placeholder="Type your message...">
    <button onclick="sendMessage()">Send</button>
    <ul id="messages"></ul>

    <script>
        const ws = new WebSocket("ws://localhost:3000");

        ws.onopen = () => {
            console.log("✅ Connected to WebSocket Server");
        };

        ws.onmessage = (event) => {
            const msgList = document.getElementById("messages");
            const li = document.createElement("li");
            li.textContent = event.data;
            msgList.appendChild(li);
        };

        function sendMessage() {
            const input = document.getElementById("messageInput");
            if (input.value.trim()) {
                ws.send(input.value);
                input.value = "";
            }
        }
    </script>
</body>
</html>
```

---

## 📌 **5. Running and Testing the WebSocket Express Server**  

### **1️⃣ Start the server**  
Run the following command:  

```sh
node server.js
```

✅ You should see:  

```
✅ Server running on http://localhost:3000
✅ WebSocket Server is ready!
```

### **2️⃣ Open multiple clients**  
- Open **http://localhost:3000** in **multiple browser tabs**.  
- When one client sends a message, **all connected clients** will receive it! 🎉  

---

## 📌 **6. Sending Private Messages** 🎯  

To send a **private message**, type:  

```
@User-123 Hello!
```

This sends **"Hello!"** to **User-123** only. 🎯  

---

## 📌 **7. Handling Disconnections & Errors**  

Modify `server.js` to handle **errors** properly:  

```javascript
ws.on('error', (error) => {
    console.error(`⚠️ Error: ${error}`);
});

ws.on('close', () => {
    console.log(`❌ ${clientId} disconnected`);
    clients.delete(clientId);
});
```

---

## 🎯 **8. Summary of What We Have Learned**  

✅ **Used Express.js to serve a WebSocket-powered website**  
✅ **Handled multiple WebSocket connections**  
✅ **Sent and received messages in real-time**  
✅ **Implemented private messaging**  
✅ **Handled client disconnections & errors**  

🚀 **Next Steps:**  
👉 Learn how to **deploy WebSockets with Express.js** in **production**!  

---

### 📌 **9. Full Project Structure**  

```
websocket-express/
│── public/
│   └── index.html   # WebSocket client
│── server.js        # WebSocket + Express server
│── package.json     # Node.js dependencies
```

---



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