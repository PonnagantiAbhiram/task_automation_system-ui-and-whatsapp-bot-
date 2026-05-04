# Task Automation System

A task automation system with a WhatsApp bot (Node.js) and a React frontend (Vite).

---

## 📁 Project Structure

```
task-automation-system/
├── frontend/         → React + Vite app
├── bot/              → WhatsApp bot (Node.js)
├── package.json      → Root dependencies for bot
├── .env              → Environment variables
└── README.md
```

---

## 🚀 Setup & Running Locally

### Step 1 — Install root (bot) dependencies

```bash
npm install
```

### Step 2 — Install frontend dependencies

```bash
cd frontend
npm install
cd ..
```

### Step 3 — Create `.env` in project root

```env
ADMIN_NUMBER=919676460529
API_URL=YOUR_API_URL
```

> Copy `.env.example` to `.env` and fill in your values.

### Step 4 — Run the frontend

```bash
cd frontend
npm run dev
```

Frontend will be available at: **http://localhost:5173**

### Step 5 — Run the WhatsApp bot

Open a new terminal in the project root:

```bash
npm start
```

Scan the QR code displayed in the terminal with your WhatsApp to authenticate.

---

## 🤖 Bot Commands

| Command          | Description              |
|------------------|--------------------------|
| `done <taskId>`  | Mark a task as done      |
| `start <taskId>` | Mark a task as started   |

> Only the ADMIN_NUMBER configured in `.env` can send bot commands.

---

## ⚛️ Frontend Pages

| Route        | Description            |
|--------------|------------------------|
| `/`          | Landing page           |
| `/login`     | Login (Firebase placeholder) |
| `/dashboard` | Task dashboard         |

---

## 📝 Notes

- This setup is **local only** — no backend deployment needed.
- API calls use the `API_URL` placeholder from `.env`.
- Firebase auth is a placeholder stub — replace with real credentials when ready.
