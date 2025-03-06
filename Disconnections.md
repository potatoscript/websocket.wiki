# 🎯 **Handling WebSocket Disconnections**  

## 🔍 **1. Why Handling Disconnections Is Important**  

Disconnections can happen for various reasons: network issues, server restarts, or the user closing the browser tab. Handling these disconnections gracefully ensures that your WebSocket-based application can recover and provide a better user experience.

When handling disconnections, you'll want to:
- Clean up resources when a client disconnects.
- Attempt to reconnect if necessary.
- Notify other users about the disconnection if needed.
- Handle unexpected disconnections properly.

### Key Events Related to Disconnections:
- **`close` Event**: Triggered when the WebSocket connection is closed (either by the client or server).
- **`error` Event**: Triggered if there is an issue with the connection (e.g., network problems).
- **Client Disconnects**: Detecting when a client disconnects and cleaning up.
- **Server Disconnects**: Handling disconnections on the server side, such as when the server restarts or closes.

---

## 🏗️ **2. Handling Client Disconnection**  

When the client disconnects, you need to:
1. **Detect the disconnection**.
2. **Clean up resources** (like removing the client from a list of connected users).
3. Optionally, **attempt to reconnect**.

### **Example - Client Side:**

```javascript
const ws = new WebSocket("ws://localhost:3000");

// When the connection opens
ws.onopen = function() {
    console.log("✅ Connection Opened!");
};

// When a message is received
ws.onmessage = function(event) {
    console.log(`📩 Message from Server: ${event.data}`);
};

// When an error occurs
ws.onerror = function(error) {
    console.log(`⚠️ WebSocket Error: ${error}`);
};

// When the connection closes (client disconnects or server disconnects)
ws.onclose = function(event) {
    console.log("❌ Connection Closed");

    // Check if it was an intentional closure or an error
    if (event.code === 1000) {
        console.log("🔄 Connection closed successfully.");
    } else {
        console.log("🔄 Attempting to reconnect...");
        setTimeout(() => {
            reconnect();
        }, 2000);
    }
};

// Attempt to reconnect after disconnection
function reconnect() {
    console.log("🔄 Reconnecting...");
    ws = new WebSocket("ws://localhost:3000");
}
```

#### Explanation:
- **`onclose`** is triggered when the WebSocket connection is closed.
- The **`event.code`** helps determine if the closure was intentional (code `1000` is a normal closure).
- If the disconnection was not intentional, we attempt to **reconnect** by creating a new WebSocket connection.

---

## 🏗️ **3. Handling Server-Side Disconnection**  

On the server side, you may need to:
1. **Detect when a client disconnects**.
2. **Remove the client from the connected list**.
3. Optionally, **send notifications** to other clients about the disconnection.

### **Example - Server Side (Node.js with `ws`):**

```javascript
const WebSocket = require('ws');
const wss = new WebSocket.Server({ port: 3000 });

// When a client connects
wss.on('connection', (ws) => {
    console.log("🔗 New client connected!");

    // Listen for messages from the client
    ws.on('message', (message) => {
        console.log(`📩 Received: ${message}`);
    });

    // Handle client disconnection
    ws.on('close', () => {
        console.log("❌ A client disconnected.");
        
        // Clean up resources (e.g., removing from a list of connected clients)
        // You can broadcast a disconnection message to other clients if necessary
        wss.clients.forEach((client) => {
            if (client !== ws && client.readyState === WebSocket.OPEN) {
                client.send("🚪 A user has disconnected.");
            }
        });
    });

    // Handle error (e.g., if the connection is interrupted)
    ws.on('error', (error) => {
        console.log(`⚠️ Error occurred: ${error}`);
    });
});
```

#### Explanation:
- **`ws.on('close')`** is triggered when a client disconnects.
- You can **broadcast a message** to other clients about the disconnection (e.g., "A user has left the chat").
- **Clean-up resources** such as removing the disconnected client from any active lists or databases.

---

## 🔄 **4. Handling Unexpected Disconnections**  

Sometimes a WebSocket connection might unexpectedly disconnect due to network issues or server failures. In these cases, it's important to handle the disconnection without affecting the user experience.

### **Example - Automatic Reconnection Logic:**

To handle unexpected disconnections, you can set up **automatic reconnection** logic on both the client and server.

#### Client-Side Reconnection Logic:

```javascript
let ws;
let reconnectAttempts = 0;

function connect() {
    ws = new WebSocket("ws://localhost:3000");

    // When the connection opens
    ws.onopen = function() {
        console.log("✅ Connection Opened!");
        reconnectAttempts = 0; // Reset reconnect attempts
    };

    // When a message is received
    ws.onmessage = function(event) {
        console.log(`📩 Message from Server: ${event.data}`);
    };

    // When an error occurs
    ws.onerror = function(error) {
        console.log(`⚠️ WebSocket Error: ${error}`);
    };

    // When the connection closes
    ws.onclose = function(event) {
        console.log("❌ Connection Closed");

        // Reconnect if the connection was unexpectedly closed
        if (event.code !== 1000) {
            reconnectAttempts++;
            if (reconnectAttempts <= 5) {
                console.log(`🔄 Reconnecting... Attempt #${reconnectAttempts}`);
                setTimeout(connect, 2000); // Attempt to reconnect after 2 seconds
            } else {
                console.log("⚠️ Max reconnect attempts reached.");
            }
        }
    };
}

// Initial connection attempt
connect();
```

#### Explanation:
- **Automatic reconnection** is set up by calling the `connect` function whenever the connection is closed unexpectedly.
- We keep track of **reconnect attempts** and limit it to 5 attempts in this example to avoid infinite loops.
- After each disconnection, we **wait for 2 seconds** before trying to reconnect (`setTimeout`).

---

## 🧑‍💻 **5. Best Practices for Handling Disconnections**  

Here are some best practices to keep in mind when dealing with WebSocket disconnections:

### **a. Graceful Reconnection**  
- **Limit reconnect attempts** to avoid overloading the server with reconnect requests.
- Use **exponential backoff** (increasing time between retries) for better server stability.

### **b. Clean Up Resources**  
- Remove disconnected clients from any lists, databases, or in-memory collections.
- Broadcast messages to other connected clients when someone disconnects.

### **c. Inform the User**  
- Display a friendly **message** to users when a disconnection occurs (e.g., "You have been disconnected. Reconnecting...").
- Optionally, show an **error message** when the connection cannot be reestablished after several attempts.

---

## 🔐 **6. Conclusion**  

Handling disconnections effectively ensures a better user experience in real-time applications using WebSockets. Whether a disconnection happens due to a network issue, server shutdown, or intentional user action, proper handling allows you to manage these events and recover from errors seamlessly.

