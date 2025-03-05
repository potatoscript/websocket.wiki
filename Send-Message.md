# 📤 **Send Message to Clients**  

Now that we have a WebSocket connection established, let’s learn how to **send messages** from the server to clients! 🎯  

---

## 🔥 **How WebSockets Send Messages**  
WebSockets allow **real-time** communication between the server and connected clients. We can send:  
✅ **Text messages** (like chat messages 💬)  
✅ **Binary data** (like images or files 📸📂)  
✅ **JSON data** (for structured data 📊)  

---

## 🏗️ **Step-by-Step Guide: Sending Messages to Clients**  

### **1️⃣ Setup a WebSocket Server** 🖥️  
First, create a WebSocket server using **Node.js and the `ws` library**.  

📌 **Install WebSocket Library**  
```sh
npm install ws
```

📌 **Create a file `server.js` and add the following code:**  

```javascript
const WebSocket = require('ws');

// Create WebSocket server on port 8080
const wss = new WebSocket.Server({ port: 8080 });

console.log("✅ WebSocket Server is running on ws://localhost:8080");

wss.on('connection', (ws) => {
    console.log("🔗 New client connected!");

    // Send a welcome message when a client connects
    ws.send("🎉 Welcome to the WebSocket Server!");

    // Listen for messages from the client
    ws.on('message', (message) => {
        console.log(`📩 Received: ${message}`);

        // Broadcast the message to all connected clients
        wss.clients.forEach(client => {
            if (client !== ws && client.readyState === WebSocket.OPEN) {
                client.send(`📢 Broadcast: ${message}`);
            }
        });
    });

    // Handle client disconnection
    ws.on('close', () => {
        console.log("❌ Client disconnected.");
    });
});
```

---

### **2️⃣ Connect a WebSocket Client** 💻  

We need a client to send and receive messages!  

📌 **Create a file `client.html` and add this:**  
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebSocket Chat</title>
</head>
<body>
    <h2>💬 WebSocket Chat</h2>
    <input id="messageInput" type="text" placeholder="Type a message...">
    <button onclick="sendMessage()">Send</button>
    <ul id="messages"></ul>

    <script>
        const ws = new WebSocket("ws://localhost:8080");

        ws.onopen = () => console.log("✅ Connected to WebSocket Server");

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

## 🏃‍♂️ **Run and Test the WebSocket Communication**  

### **1️⃣ Start the WebSocket Server**
Run the server using:  
```sh
node server.js
```
You should see:  
```
✅ WebSocket Server is running on ws://localhost:8080
```

### **2️⃣ Open the Client**
1️⃣ Open `client.html` in your browser  
2️⃣ Type a message and press **Send**  
3️⃣ The message should appear on the chat window!  

🔁 **Open multiple browser tabs** and send messages—they will be **broadcast** to all clients!  

---

## 🎯 **Bonus: Sending JSON Data**  
Instead of just sending text, we can send **structured data** using JSON:  

📌 **Modify the server’s `onmessage` function:**  
```javascript
ws.on('message', (message) => {
    console.log(`📩 Received: ${message}`);

    const data = JSON.stringify({ user: "Client", text: message });

    wss.clients.forEach(client => {
        if (client.readyState === WebSocket.OPEN) {
            client.send(data);
        }
    });
});
```

📌 **Modify the client’s `onmessage` function to parse JSON:**  
```javascript
ws.onmessage = (event) => {
    const msgList = document.getElementById("messages");
    const data = JSON.parse(event.data);
    const li = document.createElement("li");
    li.textContent = `${data.user}: ${data.text}`;
    msgList.appendChild(li);
};
```

Now messages will be sent and received as structured **JSON data**! 🚀  

---


- index.js
```javascript
import {WebSocketServer} from 'ws';
const wss = new WebSocketServer({port:8080});
wss.on('connection', client => {
   client.on('message', (message.isBinary) => {
      // send message to all the clients except the sender
      [...wss.clients].filter(c => c != client)
                      .forEach(c => c.send(isBinary ? message.toString() : message));
   });
})
```