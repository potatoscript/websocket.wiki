# 🎮 **Building a Real-time Multiplayer Game with WebSockets**  

In this tutorial, we’ll create a **real-time multiplayer game** using **WebSockets, Node.js, Express, and HTML/JavaScript.** Players will control their characters, and movements will be updated live for all connected players.  

---

## 🎯 **What You’ll Learn**  
✅ How to set up a WebSocket server for real-time gaming  
✅ Handling multiple players in a WebSocket game  
✅ Broadcasting game state updates  
✅ Creating a simple game using HTML & JavaScript  

---

## 🚀 **1. Setting Up the Project**  

First, create a new project folder and initialize it:  
```bash
mkdir websocket-game
cd websocket-game
npm init -y
```
Then, install the required dependencies:  
```bash
npm install express ws
```

---

## 🖥 **2. Creating the WebSocket Server**  

Create a new file called **`server.js`** and add the following code:  

```javascript
const express = require("express");
const WebSocket = require("ws");
const http = require("http");

const app = express();
const server = http.createServer(app);
const wss = new WebSocket.Server({ server });

app.use(express.static("public")); // Serve frontend files

let players = {}; // Store player positions

wss.on("connection", (ws) => {
    console.log("🔗 A player connected");

    // Assign a unique player ID
    const playerId = Math.random().toString(36).substr(2, 9);
    players[playerId] = { x: 50, y: 50 };

    // Send initial game state
    ws.send(JSON.stringify({ type: "init", id: playerId, players }));

    // Handle incoming messages
    ws.on("message", (message) => {
        const data = JSON.parse(message);
        if (data.type === "move") {
            players[data.id] = data.position;

            // Broadcast updated player positions
            wss.clients.forEach((client) => {
                if (client.readyState === WebSocket.OPEN) {
                    client.send(JSON.stringify({ type: "update", players }));
                }
            });
        }
    });

    // Handle disconnection
    ws.on("close", () => {
        console.log("🔴 A player disconnected");
        delete players[playerId];

        // Broadcast updated game state
        wss.clients.forEach((client) => {
            if (client.readyState === WebSocket.OPEN) {
                client.send(JSON.stringify({ type: "update", players }));
            }
        });
    });
});

server.listen(3000, () => console.log("🚀 Game server running on http://localhost:3000"));
```

---

## 🎮 **3. Creating the Game UI (Frontend)**  

Create a folder **`public`** and inside it, create a file called **`index.html`**:  

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>WebSocket Multiplayer Game</title>
    <style>
        body { text-align: center; font-family: Arial, sans-serif; }
        canvas { border: 1px solid black; }
    </style>
</head>
<body>
    <h2>🎮 WebSocket Multiplayer Game</h2>
    <canvas id="gameCanvas" width="500" height="500"></canvas>

    <script>
        const ws = new WebSocket("ws://localhost:3000");
        const canvas = document.getElementById("gameCanvas");
        const ctx = canvas.getContext("2d");

        let playerId = null;
        let players = {};

        ws.onmessage = (event) => {
            const data = JSON.parse(event.data);

            if (data.type === "init") {
                playerId = data.id;
                players = data.players;
            } else if (data.type === "update") {
                players = data.players;
            }
            drawGame();
        };

        function drawGame() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            for (const id in players) {
                ctx.fillStyle = id === playerId ? "blue" : "red";
                ctx.fillRect(players[id].x, players[id].y, 20, 20);
            }
        }

        document.addEventListener("keydown", (event) => {
            if (!playerId) return;

            const speed = 5;
            if (event.key === "ArrowUp") players[playerId].y -= speed;
            if (event.key === "ArrowDown") players[playerId].y += speed;
            if (event.key === "ArrowLeft") players[playerId].x -= speed;
            if (event.key === "ArrowRight") players[playerId].x += speed;

            ws.send(JSON.stringify({ type: "move", id: playerId, position: players[playerId] }));
        });
    </script>
</body>
</html>
```

---

## 🔥 **4. Running and Testing the Multiplayer Game**  

1️⃣ Start the server:  
```bash
node server.js
```
2️⃣ Open **`http://localhost:3000`** in multiple browser tabs  
3️⃣ Move your character using the arrow keys!  
4️⃣ See player positions update in real-time!  

---

## 🌍 **5. Deploying the Game**  

Follow these steps to deploy your multiplayer game:  

1️⃣ Use **Railway.app** or **Heroku** for easy deployment  
2️⃣ Use **AWS EC2 + Nginx** for advanced deployment  
3️⃣ Secure with **SSL (HTTPS & WSS)** using **Certbot**  

---

## 🎯 **6. Summary**  
✅ **WebSockets enable real-time multiplayer interactions**  
✅ **Built a simple multiplayer game with WebSockets**  
✅ **Handled multiple players and movements**  
✅ **Created a frontend using HTML & JavaScript**  
✅ **Deployed the game for real-world use**  

