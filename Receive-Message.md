# 📥 **Receive Messages from Clients**  

## 🧠 **How WebSockets Receive Messages**  
A WebSocket **client** (like a web browser or a mobile app) can send messages to the **server**. The server then listens for these messages and responds accordingly.  

Common use cases for receiving messages:  
✅ **Chat applications** – Clients send messages to each other 💬  
✅ **Real-time updates** – Clients send data updates to the server 📊  
✅ **Game applications** – Players send moves in multiplayer games 🎮  

---

## 🏗️ **Step-by-Step Guide: Receiving Messages from Clients**  

### **1️⃣ Setup a WebSocket Server to Listen for Messages** 🖥️  
Let’s start by setting up a WebSocket server that listens for messages from clients.  

📌 **Create a file `server.js` and add the following code:**  

```javascript
const WebSocket = require('ws');

// Create WebSocket server on port 8080
const wss = new WebSocket.Server({ port: 8080 });

console.log("✅ WebSocket Server is running on ws://localhost:8080");

// Listen for client connections
wss.on('connection', (ws) => {
    console.log("🔗 New client connected!");

    // Send a welcome message when a client connects
    ws.send("🎉 Welcome to the WebSocket Server!");

    // Listen for messages from the client
    ws.on('message', (message) => {
        console.log(`📩 Received message from client: ${message}`);

        // Echo the message back to the sender
        ws.send(`🔄 Server Echo: ${message}`);

        // Broadcast the message to all connected clients
        wss.clients.forEach(client => {
            if (client !== ws && client.readyState === WebSocket.OPEN) {
                client.send(`📢 Broadcast from another client: ${message}`);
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

### **2️⃣ Create a WebSocket Client to Send Messages** 💻  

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
                ws.send(input.value); // Send message to WebSocket server
                input.value = ""; // Clear input field
            }
        }
    </script>
</body>
</html>
```

---

## 🏃‍♂️ **Run and Test Receiving Messages from Clients**  

### **1️⃣ Start the WebSocket Server**  
Run the server using:  
```sh
node server.js
```
You should see:  
```
✅ WebSocket Server is running on ws://localhost:8080
```

### **2️⃣ Open the WebSocket Client**  
1️⃣ Open `client.html` in your browser  
2️⃣ Type a message and press **Send**  
3️⃣ The message should appear on the **server console** and be **broadcast to other clients**!  

🔁 **Open multiple browser tabs** and send messages—they will be **broadcast to all clients!**  

---

## 🎯 **Bonus: Receiving JSON Messages**  
Instead of sending plain text, we can send and receive **JSON data** for structured communication.  

📌 **Modify the server’s `onmessage` function to handle JSON data:**  
```javascript
ws.on('message', (message) => {
    console.log(`📩 Received: ${message}`);

    const data = JSON.parse(message);
    console.log(`👤 From ${data.user}: ${data.text}`);

    // Send back an acknowledgment
    ws.send(`✅ Server received: "${data.text}" from ${data.user}`);
});
```

📌 **Modify the client’s `sendMessage` function to send JSON:**  
```javascript
function sendMessage() {
    const input = document.getElementById("messageInput");
    if (input.value.trim()) {
        const messageData = {
            user: "Client1",
            text: input.value
        };
        ws.send(JSON.stringify(messageData));
        input.value = "";
    }
}
```

📌 **Modify the client’s `onmessage` function to parse JSON responses:**  
```javascript
ws.onmessage = (event) => {
    const msgList = document.getElementById("messages");
    const data = JSON.parse(event.data);
    const li = document.createElement("li");
    li.textContent = `📩 ${data}`;
    msgList.appendChild(li);
};
```