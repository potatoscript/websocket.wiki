# 🚀 **Testing WebSockets: A Complete Guide**  

Testing WebSockets is crucial to ensure real-time communication works **correctly, efficiently, and securely**. In this guide, we'll cover:  

✅ **Manual testing using WebSocket clients**  
✅ **Automated testing using Jest (JavaScript) & NUnit (C#)**  
✅ **Load testing with WebSockets**  

---

## 🔍 **1. Manual Testing Using WebSocket Clients**  

### ✅ **1.1. Using a Browser Console (Quick Test)**  
Most modern browsers support WebSockets. You can manually test a WebSocket server using the **developer console**.  

### **🛠 Steps to Test WebSockets in a Browser**
1️⃣ **Open Developer Tools** (Press `F12` or `Ctrl + Shift + I`)  
2️⃣ **Go to the Console Tab**  
3️⃣ **Run the following JavaScript code:**  

```javascript
const socket = new WebSocket("ws://localhost:5000/ws");

socket.onopen = () => console.log("✅ Connected to WebSocket Server");

socket.onmessage = (event) => console.log("📩 Received:", event.data);

socket.onerror = (error) => console.error("❌ WebSocket Error:", error);

socket.onclose = () => console.log("🔴 WebSocket Closed");

// Send a message
socket.send("Hello WebSocket!");
```

🎯 **Expected Output in Console:**  
✅ Connection success message  
📩 Received message from server  
❌ If there's an error, it's logged  

---

### ✅ **1.2. Using Postman for WebSockets**  
Postman now supports WebSocket testing.  

**Steps to test WebSockets in Postman:**  
1️⃣ Open **Postman**  
2️⃣ Click on **New Request** → Choose **WebSocket Request**  
3️⃣ Enter your WebSocket server URL (e.g., `ws://localhost:5000/ws`)  
4️⃣ Click **Connect**  
5️⃣ Type a message and send it  
6️⃣ Observe the response from the server  

🛠 **Postman WebSocket Features:**  
- Supports JSON messages  
- Allows testing custom headers  
- Displays real-time logs  

---

## 🤖 **2. Automated Testing WebSockets (JavaScript + Jest)**  

To automate WebSocket testing, we use **Jest** with `ws` (a WebSocket library).  

### ✅ **2.1. Install Dependencies**
Run the following command:  
```sh
npm install ws jest --save-dev
```

### ✅ **2.2. Create a Test File (`websocket.test.js`)**  
```javascript
const WebSocket = require("ws");

describe("WebSocket Server Tests", () => {
    let server, client;

    beforeAll((done) => {
        server = new WebSocket.Server({ port: 8080 });
        server.on("connection", (socket) => {
            socket.on("message", (message) => {
                socket.send(`Echo: ${message}`);
            });
        });
        done();
    });

    beforeEach((done) => {
        client = new WebSocket("ws://localhost:8080");
        client.on("open", done);
    });

    test("WebSocket should connect successfully", (done) => {
        expect(client.readyState).toBe(WebSocket.OPEN);
        done();
    });

    test("WebSocket should send and receive messages", (done) => {
        client.on("message", (message) => {
            expect(message).toBe("Echo: Hello");
            done();
        });

        client.send("Hello");
    });

    afterAll(() => {
        server.close();
        client.close();
    });
});
```

### ✅ **2.3. Run the Tests**
Run:
```sh
npx jest websocket.test.js
```

🎯 **Expected Output:**  
✅ Tests should pass for connection and message exchange  

---

## 🛠 **3. Testing WebSockets in C# (NUnit)**  

### ✅ **3.1. Install Required Packages**  
Run:
```sh
dotnet add package NUnit
dotnet add package WebSocketSharp
```

### ✅ **3.2. WebSocket Test File (`WebSocketTests.cs`)**
```csharp
using NUnit.Framework;
using System;
using System.Net.WebSockets;
using System.Text;
using System.Threading;
using System.Threading.Tasks;

[TestFixture]
public class WebSocketTests
{
    private ClientWebSocket client;
    private Uri serverUri = new Uri("ws://localhost:5000/ws");

    [SetUp]
    public async Task Setup()
    {
        client = new ClientWebSocket();
        await client.ConnectAsync(serverUri, CancellationToken.None);
    }

    [Test]
    public async Task Test_WebSocket_Connection()
    {
        Assert.AreEqual(WebSocketState.Open, client.State);
    }

    [Test]
    public async Task Test_WebSocket_SendAndReceive()
    {
        string message = "Hello, WebSocket!";
        byte[] buffer = Encoding.UTF8.GetBytes(message);

        await client.SendAsync(new ArraySegment<byte>(buffer), WebSocketMessageType.Text, true, CancellationToken.None);

        var receiveBuffer = new byte[1024];
        var result = await client.ReceiveAsync(new ArraySegment<byte>(receiveBuffer), CancellationToken.None);

        string receivedMessage = Encoding.UTF8.GetString(receiveBuffer, 0, result.Count);
        Assert.AreEqual("Echo: Hello, WebSocket!", receivedMessage);
    }

    [TearDown]
    public async Task Cleanup()
    {
        await client.CloseAsync(WebSocketCloseStatus.NormalClosure, "Test complete", CancellationToken.None);
    }
}
```

### ✅ **3.3. Run the C# Tests**
Run:
```sh
dotnet test
```

🎯 **Expected Output:**  
✅ Connection test passes  
✅ Message exchange test passes  

---

## 🚀 **4. Load Testing WebSockets**  

To **test scalability**, we can simulate multiple clients.  

### ✅ **4.1. Using Artillery (JavaScript)**
Install Artillery:
```sh
npm install -g artillery
```

Create a test file (`load-test.yml`):
```yaml
config:
  target: "ws://localhost:5000/ws"
  phases:
    - duration: 60
      arrivalRate: 10
scenarios:
  - engine: ws
    flow:
      - send: "Hello WebSocket Server"
      - think: 2
      - send: "How are you?"
      - think: 2
      - send: "Goodbye!"
```

Run:
```sh
artillery run load-test.yml
```

🎯 **Expected Output:**  
- Server handles multiple connections without crashing  
- Average response time recorded  

---

## 🎯 **5. Best Practices for WebSocket Testing**  
✅ **Use automated tests** for continuous integration  
✅ **Perform load testing** to check scalability  
✅ **Test disconnections and reconnections**  
✅ **Use real-time monitoring tools** to detect issues  

---

## 🎉 **6. Summary**  
✅ **Manual Testing** → Browser Console & Postman  
✅ **Automated Testing** → Jest (JavaScript) & NUnit (C#)  
✅ **Load Testing** → Artillery for performance evaluation  