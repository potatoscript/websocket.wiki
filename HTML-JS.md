# 🎯 **WebSocket with HTML & JavaScript**

## 🔍 **1. What is WebSocket?**
**WebSocket** is a protocol that allows for two-way communication between a client (usually a web browser) and a server. Unlike HTTP, where the client sends a request and waits for a response, WebSocket provides full-duplex communication, meaning the client and server can send messages to each other independently once the connection is established.

- **Use Case**: Ideal for real-time applications like chat apps, live updates, online games, and more.

## 🏗️ **2. Setting up a Simple WebSocket Client in HTML/JavaScript**

To get started, let's build a **basic WebSocket connection** from a simple HTML page using **JavaScript**. We will create a WebSocket client that can connect to a WebSocket server, send messages, and receive responses.

### HTML Setup
Create a simple HTML page with a button to connect to the WebSocket server, a text input field to send messages, and a display area to show received messages.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebSocket with HTML & JavaScript</title>
</head>
<body>
    <h2>WebSocket Chat</h2>

    <!-- Message display area -->
    <div id="messages" style="height: 200px; width: 300px; overflow-y: scroll; border: 1px solid black; margin-bottom: 10px;">
    </div>

    <!-- Input for sending messages -->
    <input type="text" id="messageInput" placeholder="Enter your message" />
    <button onclick="sendMessage()">Send Message</button>

    <script src="script.js"></script>
</body>
</html>
```

#### Explanation:
- The `#messages` div is where the chat messages will be displayed.
- The `#messageInput` input field is for the user to type messages.
- The `Send Message` button calls the `sendMessage()` function to send the typed message via WebSocket.

---

### JavaScript Setup: Connecting to WebSocket Server
Create a `script.js` file to handle WebSocket communication from the client side. This file will connect to the WebSocket server, handle messages, and send messages.

#### **Connecting to the WebSocket Server**

```javascript
// Create a new WebSocket connection
const socket = new WebSocket('wss://example.com/socket');

// This function runs when the WebSocket connection is successfully opened
socket.onopen = () => {
    console.log('WebSocket connection established');
};

// This function runs when a message is received from the server
socket.onmessage = (event) => {
    const message = event.data; // The received message data
    displayMessage(message); // Call the function to display the received message
};

// This function runs when the WebSocket connection is closed
socket.onclose = () => {
    console.log('WebSocket connection closed');
};

// This function runs if there's an error in the WebSocket connection
socket.onerror = (error) => {
    console.error('WebSocket error:', error);
};
```

#### Explanation:
- `new WebSocket('wss://example.com/socket')` creates a new WebSocket connection.
- `socket.onopen` is triggered when the connection is established successfully.
- `socket.onmessage` handles incoming messages from the server and passes the received data to the `displayMessage()` function.
- `socket.onclose` and `socket.onerror` handle connection close and error events, respectively.

---

### **Sending Messages via WebSocket**

Now, let’s implement the `sendMessage()` function that will send messages to the WebSocket server.

#### **Sending Messages**

```javascript
// Function to send a message to the WebSocket server
function sendMessage() {
    const message = document.getElementById('messageInput').value; // Get the message input
    if (message) {
        socket.send(message); // Send the message via WebSocket
        console.log('Message sent:', message);
        document.getElementById('messageInput').value = ''; // Clear the input field
    }
}
```

#### Explanation:
- `document.getElementById('messageInput').value` gets the message typed by the user.
- `socket.send(message)` sends the message through the WebSocket connection to the server.
- After sending the message, the input field is cleared for the next message.

---

### **Displaying Messages**

We need a function to display the messages received from the WebSocket server. Here’s the `displayMessage()` function.

#### **Displaying Received Messages**

```javascript
// Function to display messages in the #messages div
function displayMessage(message) {
    const messagesDiv = document.getElementById('messages');
    const newMessage = document.createElement('div');
    newMessage.textContent = message;
    messagesDiv.appendChild(newMessage); // Append the new message to the display area

    // Scroll to the bottom of the message container
    messagesDiv.scrollTop = messagesDiv.scrollHeight;
}
```

#### Explanation:
- The function creates a new `div` element for each incoming message and adds it to the `#messages` div.
- After a new message is added, the scroll is adjusted so that the latest message is always visible.

---

## 🏗️ **3. WebSocket Server Example (Node.js)**

Now, let's create a simple WebSocket server using **Node.js** and **ws** library to handle connections from the WebSocket client.

### **Setting up the WebSocket Server**

First, install the `ws` library for WebSocket functionality:

```bash
npm install ws
```

#### **Server Code**

```javascript
const WebSocket = require('ws');

// Create a WebSocket server
const wss = new WebSocket.Server({ port: 8080 });

// When a client connects to the WebSocket server
wss.on('connection', (ws) => {
    console.log('Client connected');

    // When the server receives a message from a client
    ws.on('message', (message) => {
        console.log('Received message:', message);

        // Send the message back to the client
        ws.send(`Server: ${message}`);
    });

    // Send a welcome message to the client when it connects
    ws.send('Welcome to the WebSocket server!');
});
```

#### Explanation:
- The server listens on port `8080` and handles incoming connections.
- When a message is received from the client, the server sends it back (this can be replaced with logic for handling specific messages).
- The server sends a welcome message to the client when the connection is first established.

---

## 🏗️ **4. Testing WebSocket Communication**

1. **Start the WebSocket Server**: Run your WebSocket server with Node.js.

```bash
node server.js
```

2. **Open Your HTML Page**: Open the `index.html` file in a web browser.

3. **Test Communication**: 
    - Type a message in the input box and click "Send Message."
    - You will see the message appear in the message display area, and the server will send a response back, which will be displayed as well.

---

## 🔒 **5. Handling Errors & Reconnecting WebSocket**

WebSocket connections can sometimes be interrupted due to network issues or server problems. It’s important to handle these cases gracefully by reconnecting automatically.

### **Handling WebSocket Errors**

```javascript
socket.onerror = (error) => {
    console.error('WebSocket error:', error);
};

// Reconnect logic
socket.onclose = (event) => {
    console.log('WebSocket connection closed', event.code);
    if (event.code !== 1000) { // Check if connection closed unexpectedly
        setTimeout(() => {
            console.log('Reconnecting...');
            connectWebSocket(); // Try to reconnect
        }, 5000); // Wait for 5 seconds before reconnecting
    }
};
```

### Explanation:
- `socket.onerror` catches any errors that occur in the WebSocket connection.
- `socket.onclose` checks if the connection is closed unexpectedly (e.g., network issues) and attempts to reconnect after a 5-second delay.

---

## 🔐 **6. Conclusion**

Using **WebSocket** with **HTML** and **JavaScript** allows for real-time, two-way communication between the browser and the server. This can be used for chat applications, live updates, multiplayer games, and more. We covered how to:

- Establish a WebSocket connection in a web page.
- Send and receive messages using WebSocket.
- Create a simple WebSocket server with Node.js.
- Handle errors and automatic reconnection.

