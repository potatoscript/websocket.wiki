# 🌐 **WebSocket with Java: A Complete Guide** 🚀

## 🔍 **Introduction**
WebSockets provide **real-time, bidirectional communication** between a client and a server. Java supports WebSockets through the **Java EE WebSocket API (JSR-356)**, which allows us to create WebSocket servers and clients easily.

### 🎯 **What You’ll Learn**
✅ How to create a WebSocket **server** in Java  
✅ How to create a **client** in Java  
✅ How to connect a **JavaScript client** to the Java WebSocket server  
✅ How to **broadcast messages** to multiple clients  
✅ How to handle **disconnections** and **security best practices**  

---

## 🏗️ **1. Setting Up the Project**
### 📌 **Step 1: Create a Java Maven Project**
1️⃣ Open your IDE (**IntelliJ IDEA, Eclipse, or VS Code**)  
2️⃣ Create a new **Maven** or **Gradle** project  
3️⃣ Add the required **dependencies** to `pom.xml`

### 🔗 **Maven Dependencies (pom.xml)**
Add these dependencies for WebSocket support:

```xml
<dependencies>
    <!-- Java WebSocket API -->
    <dependency>
        <groupId>javax.websocket</groupId>
        <artifactId>javax.websocket-api</artifactId>
        <version>1.1</version>
    </dependency>

    <!-- Server Implementation (for running WebSocket server) -->
    <dependency>
        <groupId>org.glassfish.tyrus</groupId>
        <artifactId>tyrus-server</artifactId>
        <version>1.17</version>
    </dependency>
</dependencies>
```

---

## 🖥️ **2. Creating a WebSocket Server in Java**
Now, let's create a **WebSocket server** that will accept client connections and handle messages.

### 📜 **Step 1: Create the WebSocket Endpoint**
Create a new **Java class** `WebSocketServer.java`:

```java
import javax.websocket.*;
import javax.websocket.server.ServerEndpoint;
import java.io.IOException;
import java.util.Set;
import java.util.concurrent.CopyOnWriteArraySet;

@ServerEndpoint("/ws")
public class WebSocketServer {

    private static final Set<Session> clients = new CopyOnWriteArraySet<>();

    @OnOpen
    public void onOpen(Session session) {
        clients.add(session);
        System.out.println("Client connected: " + session.getId());
    }

    @OnMessage
    public void onMessage(String message, Session session) throws IOException {
        System.out.println("Received: " + message);
        // Broadcast the message to all clients
        for (Session client : clients) {
            if (client.isOpen()) {
                client.getBasicRemote().sendText("Server: " + message);
            }
        }
    }

    @OnClose
    public void onClose(Session session) {
        clients.remove(session);
        System.out.println("Client disconnected: " + session.getId());
    }

    @OnError
    public void onError(Session session, Throwable throwable) {
        System.out.println("Error: " + throwable.getMessage());
    }
}
```

### **How It Works**
- **`@ServerEndpoint("/ws")`** – Defines the WebSocket server endpoint.
- **`onOpen(Session session)`** – Called when a client connects.
- **`onMessage(String message, Session session)`** – Handles received messages.
- **`onClose(Session session)`** – Called when a client disconnects.
- **`onError(Session, Throwable)`** – Handles WebSocket errors.

---

## 🏃 **3. Running the WebSocket Server**
We need an **embedded server** to deploy our WebSocket application.

### 📌 **Step 1: Create a Main Class (`WebSocketApp.java`)**
Create a new Java class `WebSocketApp.java`:

```java
import org.glassfish.tyrus.server.Server;

import java.util.Scanner;

public class WebSocketApp {
    public static void main(String[] args) {
        Server server = new Server("localhost", 8080, "/", null, WebSocketServer.class);
        try {
            server.start();
            System.out.println("WebSocket Server started on ws://localhost:8080/ws");
            new Scanner(System.in).nextLine(); // Keep server running
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            server.stop();
        }
    }
}
```

### **How It Works**
- The **Tyrus WebSocket server** starts at `ws://localhost:8080/ws`
- We use `new Scanner(System.in).nextLine();` to keep the server running

### 🏃 **Run the Server**
Run `WebSocketApp.java` in your IDE. You should see:

```
WebSocket Server started on ws://localhost:8080/ws
```

---

## 💻 **4. Creating a Java WebSocket Client**
Now, let's create a **Java client** that connects to the WebSocket server.

### 📜 **Step 1: Create `WebSocketClient.java`**
```java
import javax.websocket.*;
import java.net.URI;
import java.util.Scanner;

@ClientEndpoint
public class WebSocketClient {
    private static Session session;

    @OnOpen
    public void onOpen(Session session) {
        WebSocketClient.session = session;
        System.out.println("Connected to server");
    }

    @OnMessage
    public void onMessage(String message) {
        System.out.println("Received: " + message);
    }

    @OnClose
    public void onClose() {
        System.out.println("Disconnected from server");
    }

    public static void main(String[] args) throws Exception {
        WebSocketContainer container = ContainerProvider.getWebSocketContainer();
        container.connectToServer(WebSocketClient.class, new URI("ws://localhost:8080/ws"));

        Scanner scanner = new Scanner(System.in);
        while (true) {
            String msg = scanner.nextLine();
            if (msg.equalsIgnoreCase("exit")) break;
            session.getBasicRemote().sendText(msg);
        }
    }
}
```

### **How It Works**
- Connects to `ws://localhost:8080/ws`
- Sends messages typed by the user
- Prints responses from the server

### 🏃 **Run the Java WebSocket Client**
1. Start the **WebSocket Server** (`WebSocketApp.java`).
2. Run `WebSocketClient.java` in another terminal.
3. Type a message and press **Enter**.
4. The message should be **broadcasted to all clients**.

---

## 🌐 **5. Creating a JavaScript WebSocket Client**
Now, let's create an **HTML + JavaScript client** to connect to our Java WebSocket server.

### 📜 **Step 1: Create `index.html`**
```html
<!DOCTYPE html>
<html>
<head>
    <title>WebSocket Client</title>
</head>
<body>
    <h2>WebSocket Chat</h2>
    <div id="messages" style="border:1px solid black; padding:10px; height:200px; overflow:auto;"></div>
    <input type="text" id="msg" placeholder="Enter message">
    <button onclick="sendMessage()">Send</button>

    <script>
        const socket = new WebSocket("ws://localhost:8080/ws");

        socket.onopen = () => console.log("Connected to server");
        socket.onmessage = (event) => {
            let messages = document.getElementById("messages");
            messages.innerHTML += `<div>${event.data}</div>`;
        };

        function sendMessage() {
            let msg = document.getElementById("msg").value;
            socket.send(msg);
            document.getElementById("msg").value = "";
        }
    </script>
</body>
</html>
```

### **How It Works**
- Connects to **`ws://localhost:8080/ws`**.
- Displays received messages in a `div`.
- Sends messages via an **input box + button**.

### 🏃 **Run the HTML Client**
1. Start the **Java WebSocket Server**.
2. Open `index.html` in a browser.
3. Type a message and click **Send**.
4. The message will appear in the **chat window**.

---

## 🔒 **6. WebSocket Security Best Practices**
✅ Use `wss://` (WebSocket Secure) instead of `ws://`  
✅ Implement **authentication** (JWT tokens)  
✅ Validate incoming messages to prevent **injection attacks**  
✅ Restrict allowed **origins (CORS)**  

---

## 🎉 **7. Conclusion**
✅ Built a WebSocket **server** in Java  
✅ Created **Java & JavaScript clients**  
✅ Implemented **broadcast messaging**  
✅ Ensured **secure communication**  
