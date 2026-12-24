# Real-Time Chat Application 💬

A full-stack real-time chat application built using the **MERN Stack** and **Socket.IO**. The application allows users to communicate instantly through private messages, group chats, and channels, with support for file sharing and real-time activity indicators.

## 🚀 Project Overview

The Real-Time Chat Application is designed to provide a seamless communication experience with instant messaging and collaborative features.

Users can register, log in, manage their profiles, create group conversations, join channels, and exchange messages in real time.

This project demonstrates practical knowledge of full-stack development, WebSocket communication, authentication, database management, and asynchronous event handling.

## ✨ Features

### 1. User Authentication
- User registration and login.
- JWT-based authentication.
- Secure password hashing.
- Protected routes.
- User profile management.

### 2. Real-Time Messaging
- Instant one-to-one messaging.
- Real-time message delivery using Socket.IO.
- Message history.
- Message timestamps.
- Real-time conversation updates.

### 3. Group Chats
- Create group conversations.
- Add and remove group members.
- Group messaging.
- Group information management.

### 4. Channel Management
- Create public or private channels.
- Join and leave channels.
- Channel-based communication.
- Share messages with channel members.

### 5. File Sharing
- Upload and share files.
- Support for images and documents.
- Display shared files in conversations.
- File type and size validation.

### 6. Real-Time Activity Indicators
- Online and offline user status.
- Typing indicators.
- Real-time user presence.
- Last-seen information.

### 7. User Interface
- Responsive design.
- User-friendly chat interface.
- Conversation list.
- Private and group chat views.
- Message notifications.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| MongoDB | Database |
| Express.js | Backend framework |
| React.js | Frontend development |
| Node.js | Server-side runtime |
| Socket.IO | Real-time communication |
| JWT | Authentication |
| bcrypt | Password hashing |
| Multer | File upload handling |
| CSS / Tailwind CSS | UI styling |

## 🏗️ Project Architecture

```text
Real-Time-Chat-App/
│
├── client/
│   ├── public/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── context/
│       ├── hooks/
│       ├── services/
│       ├── utils/
│       └── App.jsx
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── sockets/
│   ├── uploads/
│   └── server.js
│
├── .gitignore
├── README.md
└── package.json
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB or MongoDB Atlas account
- Git
- Visual Studio Code

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

```bash
cd Real-Time-Chat-App
```

### Step 2: Install Backend Dependencies

```bash
cd server
npm install
```

### Step 3: Install Frontend Dependencies

```bash
cd ../client
npm install
```

### Step 4: Configure Environment Variables

Create a `.env` file inside the server directory.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_secret_key
CLIENT_URL=http://localhost:5173
```

Never upload your actual `.env` file or secret keys to GitHub.

### Step 5: Run the Backend

```bash
cd server
npm run dev
```

### Step 6: Run the Frontend

Open another terminal:

```bash
cd client
npm run dev
```

Open the local frontend URL displayed in your terminal.

## 🔄 How It Works

1. Users register and log in using their credentials.
2. The backend verifies authentication using JWT.
3. React connects to the backend through Socket.IO.
4. Users can start private conversations or create groups.
5. Socket.IO handles real-time messaging events
