# 🌿 Campus Environmental Impact Dashboard

A full-stack web application for tracking and managing campus resource consumption — Electricity, Water, and Waste — with separate Admin and User dashboards.

---

## 🗂️ Project Structure

```
campus-dashboard/
├── backend/          → Node.js + Express API
│   ├── server.js     → All API routes (auth, usage, feedback, etc.)
│   └── package.json
├── frontend/         → React application
│   └── src/
│       ├── context/  → AuthContext, ThemeContext
│       ├── components/ → Sidebar, Header, Layout, Toast, ProtectedRoute
│       ├── pages/    → Login, UserDashboard, AdminDataEntry, Feedback, etc.
│       └── App.js    → Routes
└── README.md
```

---

## 🚀 Setup & Run

### 1. Install Dependencies

Open **two terminals**:

**Terminal 1 — Backend:**
```bash
cd campus-dashboard/backend
npm install
node server.js
```
Backend runs on → http://localhost:5000

**Terminal 2 — Frontend:**
```bash
cd campus-dashboard/frontend
npm install
npm start
```
Frontend runs on → http://localhost:3000

---

## 🔐 Login Credentials

| Role  | Email                 | Password  |
|-------|-----------------------|-----------|
| Admin | admin@campus.edu      | admin123  |
| User  | john@campus.edu       | user123   |
| User  | sarah@campus.edu      | user123   |

---

## ✨ Features

### Admin Dashboard
- 📊 View all usage data (Electricity, Water, Waste) by Month & Year
- ✏️ **Data Entry** — Add/update monthly resource usage data
- ⚙️ Set usage **limits** for each resource
- 💬 View all user **feedback** and reply to them
- 🔔 View **notifications** and alerts
- 📋 **Activity Log** with timestamps
- 📈 **Reports** with charts

### User Dashboard
- 📊 View campus resource usage with status (Within Limit / Exceeded)
- 📈 Sparkline graphs per resource
- 🎯 **Goals** section with progress bars
- 💬 Submit **feedback** with star rating
- ⭐ **Ratings** view
- 🔔 **Notifications** history
- ⚙️ **Settings** with dark mode toggle

### Shared Features
- 🌙 **Dark Mode** toggle
- 🚨 **Smart Toast Alerts** (green/orange/red) for limit status
- 🔒 Password hidden by default with toggle eye icon
- 🔑 JWT-based auth with 24h expiry
- 📅 Month/Year selector limited to current date (April 2026)

---

## 🎨 Design System

| Element        | Value                          |
|----------------|-------------------------------|
| Sidebar bg     | #0F0F0F – #111115 (deep dark) |
| Header         | Gradient #1E3CFF → #5A5CFF    |
| Accent colors  | Blue #1E3CFF, Green #00C896   |
| Light bg       | #F5F7FA                       |
| Dark bg        | #121212 / cards #1E1E1E       |
| Font           | DM Sans (Google Fonts)        |
| Border radius  | 12px–20px (rounded)           |

---

## 📡 API Endpoints

| Method | Endpoint                     | Access  | Description              |
|--------|------------------------------|---------|--------------------------|
| POST   | /api/auth/login              | Public  | Login                    |
| POST   | /api/auth/logout             | Auth    | Logout                   |
| GET    | /api/usage                   | Auth    | Get usage data           |
| POST   | /api/usage                   | Admin   | Add/update usage data    |
| GET    | /api/limits                  | Auth    | Get current limits       |
| PUT    | /api/limits                  | Admin   | Update limits            |
| GET    | /api/notifications           | Auth    | Get notifications        |
| PUT    | /api/notifications/:id/read  | Auth    | Mark notification read   |
| GET    | /api/feedback                | Auth    | Get feedback             |
| POST   | /api/feedback                | Auth    | Submit feedback          |
| POST   | /api/feedback/:id/reply      | Admin   | Reply to feedback        |
| GET    | /api/goals                   | Auth    | Get sustainability goals |
| GET    | /api/activity                | Admin   | Activity log             |

---

## 🗄️ Data Storage

This version uses **in-memory storage** (no database required). Data resets when the server restarts. To persist data, you can replace the in-memory arrays with a database like SQLite, MongoDB, or PostgreSQL.

---

## 🌍 Environment

- Node.js v16+
- React 18
- Frontend: http://localhost:3000
- Backend: http://localhost:5000
"# MINI-PROJECT_2" 
