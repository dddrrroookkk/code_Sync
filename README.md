# ⚡ CodeSync Pro — Real-Time Collaborative Development Environment 🧑‍💻📝

**CodeSync Pro** is an advanced, real-time collaborative code editor and execution environment. Built on the **MERN Stack** (MongoDB, Express, React, Node.js) and powered by **Socket.IO**, it allows multiple developers to write, sync, and execute code simultaneously in isolated rooms.

Designed with a sleek UI using **Tailwind CSS**, it serves as the perfect platform for pair programming, remote technical interviews, and testing complex Data Structures and Algorithms (DSA) logic live.

---

## 🚀 Key Features

- **⚡ Real-Time Collaboration:** Millisecond-latency code syncing across multiple clients using WebSockets.
- **🏃‍♂️ Live Code Execution:** Integrated with Judge0 API to compile and run code (Java, C++, Python) directly within the browser.
- **🎨 Modern UI/UX:** Fully responsive and customizable interface built from scratch with React and Tailwind CSS.
- **🔐 Secure Rooms:** Unique, shareable Room IDs for private collaboration sessions.
- **💾 Session Persistence (WIP):** MongoDB integration to save code snippets and chat history across sessions.
- **🔔 Smart Notifications:** Live join/leave and execution status alerts using `react-hot-toast`.
- **🌈 Syntax Highlighting:** Rich-text code editing powered by **CodeMirror**.

---

## 🛠️ Tech Architecture & Stack

| Layer           | Technologies Used                                                                 |
|-----------------|-----------------------------------------------------------------------------------|
| **Frontend**    | React.js, Tailwind CSS, CodeMirror, React Router                                  |
| **Backend**     | Node.js, Express.js                                                               |
| **Database**    | MongoDB, Mongoose (for user sessions & saved snippets)                            |
| **WebSockets**  | Socket.IO (Event-driven bidirectional communication)                              |
| **Compilation** | Judge0 API (Remote Code Execution Engine)                                         |

---

## 🧠 System Design & Learning Highlights

This project was built to solve the challenges of real-time state synchronization and remote code execution:
- **Event-Driven Architecture:** Handled edge cases like network latency, cursor desync, and concurrent edits using precise Socket.IO event emissions.
- **Scalable Backend:** Structured the Express server to cleanly separate REST APIs from WebSocket connections.
- **Algorithmic Testing:** Optimized the editor specifically to handle heavy Java/C++ DSA logic testing without browser freezing.

---

## 📷 Previews

*(Replace these links with your own screenshots after you redesign the UI with Tailwind)*

| Room Creation / Join | Live Collaboration & Execution |
|----------------------|--------------------------------|
| <img src="[Link_to_your_new_Tailwind_Join_Page]" width="400" alt="Join Page" /> | <img src="[Link_to_your_new_Tailwind_Editor_Page]" width="400" alt="Editor Page" /> |

---

## 📦 Local Installation & Setup

Follow these steps to run the project locally.

### Prerequisites
- Node.js installed on your machine.
- MongoDB instance (local or Atlas) running.
- Judge0 API Key (from RapidAPI).

### 1️⃣ Backend Setup
```bash
# Navigate to backend folder (if separated) or root
npm install

# Create a .env file and add your secrets
# PORT=5000
# MONGO_URI=your_mongodb_connection_string
# JUDGE0_API_KEY=your_api_key

# Start the server
npm run dev
```

### 2️⃣ Frontend Setup
```bash
# Navigate to the client directory
cd client

# Install dependencies
npm install

# Start the React development server
npm start
```

---

## 👨‍💻 Author

**Yousuf khan** | *Roll Number:* 23CS8099 | *Section:* X  
*B.Tech, Computer Science & Engineering, NIT Durgapur*  
*Focus:* Open Source, Full-Stack Development (MERN) and scalable backend architectures.





