# realtime-chat — Live Chat

## Project Overview
Real-time chat application with rooms, online users, typing indicator, and read receipts using WebSockets.

## Tech Stack
Socket.io · Express · React

---

## Phases & Tasks

### 1️⃣ Setup
- [ ] Create repo named "realtime-chat"
- [ ] Create Express + Socket.io server
- [ ] Install socket.io, cors, dotenv
- [ ] Create React frontend in /client
- [ ] Install socket.io-client
- [ ] Connect client to server

### 2️⃣ Socket.io Backend
- [ ] Handle events: connection and disconnect
- [ ] Build room system: join-room, leave-room
- [ ] Handle send-message and broadcast to room
- [ ] Add typing indicator: typing-start, typing-stop
- [ ] Add read receipt
- [ ] Store last N messages in memory or Supabase
- [ ] Handle online users list per room

### 3️⃣ Frontend
- [ ] Login page: enter username
- [ ] Room selection or creation page
- [ ] Chat UI: display messages with timestamps
- [ ] Display typing indicator
- [ ] Display online users list
- [ ] Auto-scroll to latest message
- [ ] Show notification for new messages

### 4️⃣ Deployment
- [ ] Deploy on Render (requires WebSocket support)
- [ ] Test real-time with two different tabs
- [ ] Add live chat GIF to README