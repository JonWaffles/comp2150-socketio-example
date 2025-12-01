# Socket.IO Network Admin Demo

This repository is a **minimal full-stack example** that shows how a modern web client
(React + Socket.IO) connects to a Node.js server over **TCP/IP**.

It's designed to support a **Network Administration / OSI–TCP/IP** term project:
you can use this code in slides or reports to illustrate how:

- A browser SPA (React) uses `socket.io-client` at the **Application layer**.
- Socket.IO runs over **WebSocket / HTTP**, which runs over **TCP** (usually port 443 in prod).
- A Node.js server listens on a TCP port and broadcasts real-time chat messages.
- Network administrators can reason about ports, connections, CORS, and deployment
  behind a reverse proxy (Apache/Nginx).

---

## Architecture overview

- **Client (React + Vite)**  
  - Lives in `client/`  
  - Uses `socket.io-client` to open a real-time connection to the server  
  - Sends and receives `"chat:message"` events

- **Server (Node.js + Express + Socket.IO)**  
  - Lives in `server/`  
  - Listens on `PORT` (default `3001`)  
  - Accepts Socket.IO connections and broadcasts chat messages to all clients  
  - Configured with permissive CORS for local development

**Network view (dev environment):**

```text
Browser (React app)
   |
   |  HTTP/WebSocket over TCP (port 3001)
   v
Node.js server (Express + Socket.IO)
