# ♟️ Real-Time Multiplayer Chess

A real-time multiplayer chess game built with **Node.js, Express, Socket.io and Chess.js**. Two players join as White and Black, make moves with drag-and-drop, and see the board update live — everyone else who joins can watch as a spectator.

## ✨ Features

- ♟️ **Real-time gameplay** — moves sync instantly between players with Socket.io
- ⚪⚫ **Automatic player roles** — first two visitors play White and Black; the rest spectate
- 👀 **Spectator mode** — watch the live board state as the game unfolds
- ✅ **Legal moves only** — Chess.js validates every move and enforces turn order
- 🖱️ **Drag-and-drop pieces** with a simple, clean interface
- 🔄 **Live board sync** — new joiners instantly receive the current position (FEN)

## 🛠️ Tech Stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js |
| Server | Express |
| Real-time | Socket.io |
| Game logic | Chess.js |
| Views | EJS |

## 🚀 Getting Started

```bash
# Clone the repository
git clone https://github.com/shreekantrauniyar/chess_clone.git
cd chess_clone

# Install dependencies
npm install

# Start the server
node app.js
```

Then open **http://localhost:3000** in two browser windows (or share it with a friend) — the first window plays White, the second plays Black, and any extra windows become spectators.

## 🧠 How It Works

- The Express server renders the board page with EJS and serves static assets.
- Socket.io assigns each connection a role (`white`, `black`, or `spectator`) and broadcasts the board position after every valid move.
- Chess.js on the server is the single source of truth: it checks whose turn it is, validates the move, and only then updates the game for everyone.

## 🔮 Future Improvements

- Game rooms so multiple matches can run at once
- Move history, captured pieces and timers
- Rematch / reset button and player names
- Deployment so friends can play from anywhere

---

Built by [Alok](https://github.com/shreekantrauniyar) · ⭐ Star the repo if you enjoyed a game!
