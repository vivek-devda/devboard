# 🗂️ DevBoard — Kanban for Developers

🔧 My Contribution

I contributed a fix for a task-order persistence issue that caused Kanban cards to appear in incorrect positions after page refreshes.

What I changed
Investigated ordering inconsistencies between drag-and-drop interactions and MongoDB-backed task storage
Implemented column-wide task reindexing to maintain consistent task order
Ensured task positions persisted correctly across page reloads

✅ Contribution merged into the main branch via PR #32.

> Fork with merged contribution fixing task-order persistence in a MERN-based Kanban application.

[![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg)](./LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)
[![Made with MERN](https://img.shields.io/badge/Stack-MERN-blue.svg)](#tech-stack)

## ✨ Features

- 📋 **Drag & Drop Kanban** — Backlog → In Progress → Review → Done
- 💻 **Code Snippets in Tasks** — Save code directly inside a task with syntax highlighting
- 🔗 **GitHub Issue Sync** — Import GitHub issues as tasks automatically
- 🍅 **Pomodoro Timer** — Built-in 25/5 min work-break timer per task
- 🔐 **Auth** — Register/login with JWT
- 🌙 **Dark Mode UI** — Easy on the eyes

## 🛠️ Tech Stack

| Layer     | Tech                        |
|-----------|-----------------------------|
| Frontend  | React 18 + Vite + Tailwind  |
| Backend   | Node.js + Express           |
| Database  | MongoDB + Mongoose          |
| Auth      | JWT + bcryptjs              |
| Drag/Drop | @hello-pangea/dnd           |

## ⚡ Quick Start

### Prerequisites
- Node.js v18+
- MongoDB Atlas (free) or local MongoDB

### 1. Clone
```bash
git clone https://github.com/YOUR_USERNAME/devboard.git
cd devboard
```

### 2. Install all dependencies
```bash
npm run install:all
```

### 3. Set up environment
```bash
cp .env.example server/.env
# Edit server/.env with your MongoDB URI and JWT secret
```

### 4. Run both frontend and backend
```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend API: http://localhost:5000

## 🤝 Contributing

We love contributions! This project is beginner-friendly.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the full guide.

Look for issues labelled `good first issue` to get started!

## 📄 License
