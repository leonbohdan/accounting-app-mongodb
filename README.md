# Accounting App / Real-Time Messaging Server

A modern Node.js and Express backend application providing real-time communication capabilities using Server-Sent Events (SSE) and WebSockets (`ws`), built with ES Modules.

---

## 🚀 Features

- **Express 5 API**: Lightweight REST API setup with built-in JSON parsing and CORS middleware.
- **Server-Sent Events (SSE)**: Real-time unidirectional streaming of messages to connected clients via `GET /messages`.
- **WebSockets (`ws`)**: Bi-directional real-time communication on top of the HTTP server.
- **Event-Driven Architecture**: Uses Node.js `EventEmitter` to broadcast incoming messages across both SSE and WebSocket clients seamlessly.
- **Development Tooling**: Hot-reloading with `nodemon`, code formatting with `Prettier`, and linting with `ESLint`.

---

## 📋 Prerequisites

- [Node.js](https://nodejs.org/) (version 18.x or later recommended)
- [npm](https://www.npmjs.com/) (Node Package Manager)

---

## ⚙️ Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd accounting-app-mongodb
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Copy the example environment file:
   ```bash
   cp .env.example .env
   ```
   Configure `.env` as needed:
   ```env
   PORT=3001
   ```

---

## 🛠️ Available Scripts

- **Start Development Server (with hot reload):**
  ```bash
  npm run dev
  ```
- **Run Tests:**
  ```bash
  npm test
  ```

---

## 📡 API & Real-Time Endpoints

### 1. HTTP Endpoints

#### Send a Message
- **URL**: `/messages`
- **Method**: `POST`
- **Headers**: `Content-Type: application/json`
- **Body**:
  ```json
  {
    "text": "Hello, world!"
  }
  ```
- **Response**: `201 Created`
  ```json
  [
    {
      "text": "Hello, world!",
      "createdAt": "2026-08-25T15:40:00.000Z"
    }
  ]
  ```

#### Listen to Real-Time Updates (SSE)
- **URL**: `/messages`
- **Method**: `GET`
- **Headers**:
  - `Accept: text/event-stream`
- **Response stream**:
  ```text
  data: {"text":"Hello, world!","createdAt":"2026-08-25T15:40:00.000Z"}
  ```

---

### 2. WebSocket Protocol

Connect via WebSocket to the server:
- **URL**: `ws://localhost:3001` (or your configured `PORT`)
- **Message format**: Plain text or stringified JSON.
- When a client sends a message over WebSocket, it is saved and broadcasted to all connected WebSocket clients and SSE listeners.

---

## 📂 Project Structure

```text
├── src/
│   └── server.js        # Express application setup, routes, SSE & WebSocket server
├── .env                 # Environment variables (local)
├── .env.example         # Example environment template
├── .eslintrc.js         # ESLint configuration
├── .gitignore           # Git ignore rules
├── .prettierrc          # Prettier code formatting rules
├── index.js             # Application entry point
├── package.json         # Project metadata and dependencies
└── README.md            # Project documentation
```

---

## 👤 Author

- **Bohdan Leonets**

## 📄 License

This project is licensed under the **ISC License**.
