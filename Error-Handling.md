# 🚀 **Error Handling in WebSockets (C# .NET)**
WebSockets are great for real-time communication, but errors **can and will** happen. Proper **error handling** ensures your WebSocket server and clients remain **stable and resilient**.

---

## 🎯 **1. Common WebSocket Errors**
Before diving into solutions, let's understand common WebSocket errors:

| ⚠️ Error | 🔍 Description | 🔧 Solution |
|----------|--------------|------------|
| `ConnectionRefused` | Server is down or not accepting connections | Ensure server is running & listening |
| `Invalid HTTP Response` | WebSocket handshake failed | Verify WebSocket URL & headers |
| `ConnectionClosedPrematurely` | Unexpected disconnect | Implement reconnect logic |
| `MessageTooLarge` | Exceeding buffer limit | Adjust buffer size & validate messages |
| `InvalidOperationException` | Invalid WebSocket state | Ensure WebSocket is open before sending data |

---

## 🔧 **2. Handling WebSocket Errors in C#**
### 📌 **Modify the WebSocket Server to Handle Errors**
Update the `HandleWebSocketConnection` method in `Program.cs` to include **error handling**.

```csharp
using System.Net.WebSockets;
using System.Text;

async Task HandleWebSocketConnection(WebSocket webSocket)
{
    var buffer = new byte[1024 * 4];

    try
    {
        while (webSocket.State == WebSocketState.Open)
        {
            var result = await webSocket.ReceiveAsync(new ArraySegment<byte>(buffer), CancellationToken.None);

            if (result.MessageType == WebSocketMessageType.Close)
            {
                Console.WriteLine("Client disconnected.");
                await webSocket.CloseAsync(WebSocketCloseStatus.NormalClosure, "Closed by client", CancellationToken.None);
                break;
            }

            string message = Encoding.UTF8.GetString(buffer, 0, result.Count);
            Console.WriteLine($"Received: {message}");

            // Respond to client
            string response = $"Server: {message.ToUpper()}";
            byte[] responseBytes = Encoding.UTF8.GetBytes(response);
            await webSocket.SendAsync(new ArraySegment<byte>(responseBytes), WebSocketMessageType.Text, true, CancellationToken.None);
        }
    }
    catch (WebSocketException ex)
    {
        Console.WriteLine($"WebSocket error: {ex.Message}");
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Unexpected error: {ex.Message}");
    }
    finally
    {
        if (webSocket.State != WebSocketState.Closed)
        {
            await webSocket.CloseAsync(WebSocketCloseStatus.InternalServerError, "Error occurred", CancellationToken.None);
        }
    }
}
```

### **🔍 What's New?**
✅ **`try-catch` block** to catch WebSocket & general exceptions  
✅ **Logs errors** for debugging  
✅ **Closes WebSocket** gracefully if an error occurs  

---

## 💻 **3. Handling Errors in C# WebSocket Client**
Modify your **C# WebSocket client** to handle errors properly.

```csharp
using System;
using System.Net.WebSockets;
using System.Text;
using System.Threading;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        using var client = new ClientWebSocket();
        
        try
        {
            await client.ConnectAsync(new Uri("ws://localhost:5000/ws"), CancellationToken.None);
            Console.WriteLine("Connected to WebSocket Server");

            _ = Task.Run(async () =>
            {
                var buffer = new byte[1024];
                while (client.State == WebSocketState.Open)
                {
                    try
                    {
                        var result = await client.ReceiveAsync(new ArraySegment<byte>(buffer), CancellationToken.None);
                        string message = Encoding.UTF8.GetString(buffer, 0, result.Count);
                        Console.WriteLine($"Received: {message}");
                    }
                    catch (WebSocketException ex)
                    {
                        Console.WriteLine($"WebSocket Receive Error: {ex.Message}");
                        break;
                    }
                }
            });

            while (true)
            {
                string message = Console.ReadLine();
                if (message.ToLower() == "exit") break;

                byte[] bytes = Encoding.UTF8.GetBytes(message);
                await client.SendAsync(new ArraySegment<byte>(bytes), WebSocketMessageType.Text, true, CancellationToken.None);
            }
        }
        catch (WebSocketException ex)
        {
            Console.WriteLine($"WebSocket Connection Error: {ex.Message}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Unexpected Error: {ex.Message}");
        }
        finally
        {
            if (client.State != WebSocketState.Closed)
            {
                await client.CloseAsync(WebSocketCloseStatus.NormalClosure, "Closing", CancellationToken.None);
            }
            Console.WriteLine("WebSocket closed");
        }
    }
}
```

### **🔍 What's New?**
✅ **Handles connection errors** (server unavailable, incorrect URL)  
✅ **Handles receive errors** (server disconnects)  
✅ **Closes WebSocket gracefully** when exiting  

---

## 🌐 **4. Handling WebSocket Errors in JavaScript**
If you’re using a **JavaScript WebSocket client**, add error handling like this:

```html
<script>
    const socket = new WebSocket("ws://localhost:5000/ws");

    socket.onopen = () => console.log("Connected to WebSocket server");

    socket.onmessage = (event) => {
        console.log("Received:", event.data);
    };

    socket.onerror = (error) => {
        console.error("WebSocket Error:", error);
    };

    socket.onclose = (event) => {
        console.warn(`WebSocket Closed: Code ${event.code}, Reason: ${event.reason}`);
    };

    function sendMessage() {
        let msg = document.getElementById("msg").value;
        if (socket.readyState === WebSocket.OPEN) {
            socket.send(msg);
        } else {
            console.warn("Cannot send message. WebSocket is closed.");
        }
    }
</script>
```

### **🔍 What's New?**
✅ **Handles connection errors** (`onerror`)  
✅ **Detects disconnections** (`onclose`)  
✅ **Prevents sending messages when the socket is closed**  

---

## 🔄 **5. Reconnecting WebSockets**
Sometimes, WebSocket connections drop unexpectedly. To **auto-reconnect**, modify your JavaScript WebSocket client:

```html
<script>
    let socket;

    function connectWebSocket() {
        socket = new WebSocket("ws://localhost:5000/ws");

        socket.onopen = () => console.log("Connected to server");

        socket.onmessage = (event) => console.log("Received:", event.data);

        socket.onerror = (error) => console.error("WebSocket Error:", error);

        socket.onclose = (event) => {
            console.warn(`WebSocket Closed: Code ${event.code}, Reason: ${event.reason}`);
            setTimeout(connectWebSocket, 3000); // Try to reconnect after 3 seconds
        };
    }

    connectWebSocket(); // Start WebSocket connection
</script>
```

### **🔍 What's New?**
✅ **Automatically reconnects** every 3 seconds if the connection drops  

---

## 🔥 **6. Best Practices for WebSocket Error Handling**
✅ **Wrap WebSocket logic in `try-catch` blocks**  
✅ **Check `webSocket.State` before sending messages**  
✅ **Implement reconnect logic for dropped connections**  
✅ **Use logging (`Console.WriteLine`) to track errors**  
✅ **Close connections properly to free resources**  

---

## 🎉 **7. Conclusion**
🔹 Implemented **error handling** for WebSockets in **C# and JavaScript**  
🔹 Learned **how to handle disconnections**  
🔹 Added **automatic reconnect logic**  
