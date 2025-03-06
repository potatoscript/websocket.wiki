# 🎯 **WebSocket with Python**

## 🔍 **1. Introduction to Python WebSockets**
WebSockets provide full-duplex communication channels over a single TCP connection, making them ideal for real-time applications such as chat apps, stock price updates, multiplayer games, and more.

In this section, we will:
- Set up a WebSocket server in Python using the **websockets** library.
- Create a WebSocket client in Python.
- Build a WebSocket client in HTML & JavaScript to communicate with our Python server.

---

## 🛠️ **2. Installing the Required Library**
To use WebSockets in Python, we need the **websockets** library. Install it using pip:

```bash
pip install websockets
```

---

## 🏗️ **3. Creating a WebSocket Server in Python**
We will create a WebSocket server that listens for client connections and echoes messages back.

### **Step 1: Create `server.py`**
Create a new file named `server.py` and add the following code:

```python
import asyncio
import websockets

# WebSocket server handler
async def handle_client(websocket, path):
    print("A client connected!")
    try:
        async for message in websocket:
            print(f"Received: {message}")
            await websocket.send(f"Server says: {message}")  # Echo the message back
    except websockets.exceptions.ConnectionClosed:
        print("A client disconnected")

# Start the WebSocket server
async def start_server():
    server = await websockets.serve(handle_client, "localhost", 8080)
    print("WebSocket server started on ws://localhost:8080")
    await server.wait_closed()

# Run the server
asyncio.run(start_server())
```

### **Explanation**
1. **`handle_client(websocket, path)`** – Handles messages from connected clients.
2. **`async for message in websocket`** – Listens for messages and echoes them back.
3. **`websockets.serve(handle_client, "localhost", 8080)`** – Starts the WebSocket server on port **8080**.

---

## 🚀 **4. Running the WebSocket Server**
Open a terminal and run:

```bash
python server.py
```

You should see:

```
WebSocket server started on ws://localhost:8080
```

---

## 🖥️ **5. Creating a WebSocket Client in Python**
Now, let’s create a Python WebSocket client that connects to our server.

### **Step 1: Create `client.py`**
Create a new file named `client.py` and add the following code:

```python
import asyncio
import websockets

async def connect():
    uri = "ws://localhost:8080"
    async with websockets.connect(uri) as websocket:
        while True:
            message = input("Enter message: ")
            await websocket.send(message)
            response = await websocket.recv()
            print(f"Server response: {response}")

# Run the client
asyncio.run(connect())
```

### **Explanation**
1. **`websockets.connect(uri)`** – Connects to the WebSocket server.
2. **`await websocket.send(message)`** – Sends a message.
3. **`await websocket.recv()`** – Receives and prints the server’s response.

---

## 🎯 **6. Running the WebSocket Client**
1. Open **two** terminals:
   - In the **first terminal**, start the server:
     ```bash
     python server.py
     ```
   - In the **second terminal**, run the client:
     ```bash
     python client.py
     ```
2. Type a message in the client and press **Enter**.
3. The server will respond with `Server says: <your message>`.

---

## 🌐 **7. Creating a WebSocket Client in HTML & JavaScript**
To connect a **web browser** to the Python WebSocket server, we need an **HTML and JavaScript** client.

### **Step 1: Create `index.html`**
Create a file named `index.html` and add:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebSocket Client</title>
</head>
<body>
    <h2>WebSocket Client</h2>

    <!-- Message display area -->
    <div id="messages" style="height: 200px; width: 300px; overflow-y: scroll; border: 1px solid black; margin-bottom: 10px;"></div>

    <!-- Input for sending messages -->
    <input type="text" id="messageInput" placeholder="Type a message">
    <button onclick="sendMessage()">Send</button>

    <script>
        const socket = new WebSocket('ws://localhost:8080');

        socket.onopen = () => console.log('Connected to WebSocket server');

        socket.onmessage = (event) => {
            const messagesDiv = document.getElementById('messages');
            const newMessage = document.createElement('div');
            newMessage.textContent = event.data;
            messagesDiv.appendChild(newMessage);
        };

        function sendMessage() {
            const message = document.getElementById('messageInput').value;
            if (message) {
                socket.send(message);
                document.getElementById('messageInput').value = '';
            }
        }
    </script>
</body>
</html>
```

---

## 🏃‍♂️ **8. Running the WebSocket Client in the Browser**
1. Start the **Python WebSocket Server**:
   ```bash
   python server.py
   ```
2. Open `index.html` in a browser.
3. Type a message and click **Send**.
4. The server responds, and the message appears on the screen.

---

## 🔄 **9. Broadcasting Messages to All Clients**
To broadcast messages **to all connected clients**, modify the server:

### **Update `server.py`**
```python
import asyncio
import websockets

clients = set()  # Store connected clients

async def handle_client(websocket, path):
    clients.add(websocket)
    print("A client connected!")
    try:
        async for message in websocket:
            print(f"Received: {message}")
            for client in clients:
                if client != websocket:
                    await client.send(f"Broadcast: {message}")
    except websockets.exceptions.ConnectionClosed:
        clients.remove(websocket)
        print("A client disconnected")

async def start_server():
    server = await websockets.serve(handle_client, "localhost", 8080)
    print("WebSocket server started on ws://localhost:8080")
    await server.wait_closed()

asyncio.run(start_server())
```

### **Now all clients receive messages broadcasted from others!**

---

## 🔒 **10. WebSocket Security Best Practices**
To enhance security:
- Use **`wss://`** (WebSockets over TLS) instead of **`ws://`** for encryption.
- Implement **authentication** (e.g., tokens).
- Validate incoming messages to prevent **injection attacks**.
- Set up **CORS (Cross-Origin Resource Sharing)** rules properly.

---

## 🎉 **11. Conclusion**
We have:
✅ Built a WebSocket **server** in Python.  
✅ Created **Python & JavaScript** clients.  
✅ Implemented **message broadcasting**.  
✅ Explored **security** tips.  

