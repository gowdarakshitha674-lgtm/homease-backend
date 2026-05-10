# 🏠 HomeEase – Full-Stack (React + Node.js + MongoDB)

A household-services marketplace — originally a localStorage demo, now wired to a
real MongoDB database via a REST API.

---

## 📁 Repository Structure

```
homease/          ← React frontend (unchanged UI)
  src/
    services/api.js      ← NEW: all API calls in one place
    context/AppContext.js ← UPDATED: replaced localStorage with API calls
    ...
  .env.example

homease-backend/  ← NEW: Node.js + Express + MongoDB API
  src/
    server.js            ← Entry point
    seed.js              ← Seeds DB with original mock data
    models/              ← Mongoose schemas (User, Booking, Message, Notification)
    routes/              ← auth, users, bookings, messages, notifications
    middleware/auth.js   ← JWT verification
  .env.example
```

---

## 🛠 Prerequisites

| Tool | Version |
|------|---------|
| Node.js | v18+ |
| npm | v9+ |
| MongoDB | v6+ (local) **or** MongoDB Atlas (free tier) |

---

## ⚡ Quick Start

### 1 – Start MongoDB

**Local:**
```bash
# macOS (Homebrew)
brew services start mongodb-community

# Ubuntu / Debian
sudo systemctl start mongod

# Windows (run as admin)
net start MongoDB
```

**Atlas:** create a free cluster at https://cloud.mongodb.com and copy the connection string.

---

### 2 – Set up the Backend

```bash
cd homease-backend

# Install dependencies
npm install

# Copy and edit environment file
cp .env.example .env
# Edit MONGO_URI if using Atlas, change JWT_SECRET to a long random string

# Seed the database with demo data (run once)
node src/seed.js

# Start the API server (runs on http://localhost:5000)
npm run dev        # with hot-reload (nodemon)
# or
npm start          # production
```

Expected output:
```
🍃 MongoDB connected
🚀 HomeEase API running on http://localhost:5000
```

---

### 3 – Set up the Frontend

```bash
cd homease

# Install dependencies
npm install

# (Optional) copy env file — the proxy in package.json handles dev automatically
cp .env.example .env

# Start React dev server (http://localhost:3000)
npm start
```

The React app proxies `/api/*` requests to `http://localhost:5000` automatically.

---

## 🔑 Demo Login Credentials

| Role | Email | Password |
|------|-------|----------|
| Customer | customer@homease.com | password |
| Provider | arjun@homease.com | password |
| Provider | kavitha@homease.com | password |
| Admin | admin@homease.com | admin123 |

---

## 🌐 API Reference

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | /api/auth/signup | ❌ | Register |
| POST | /api/auth/login  | ❌ | Login → JWT |
| GET  | /api/users/providers | ❌ | All providers |
| GET  | /api/users/customers | Admin | All customers |
| GET  | /api/users/:id   | ❌ | Single user |
| PATCH| /api/users/:id   | ✅ | Update profile |
| POST | /api/users/:id/reviews | ✅ | Add review |
| PATCH| /api/users/:id/verify  | Admin | Verify provider |
| POST | /api/bookings    | Customer | Create booking |
| GET  | /api/bookings    | ✅ | List own bookings |
| PATCH| /api/bookings/:id/status | Provider/Admin | Change status |
| GET  | /api/messages/:convId | ✅ | Get conversation |
| POST | /api/messages    | ✅ | Send message |
| GET  | /api/notifications | ✅ | Own notifications |
| PATCH| /api/notifications/read-all | ✅ | Mark all read |
| GET  | /api/health | ❌ | Server health check |

All protected routes require: `Authorization: Bearer <token>`

---

## 🗄 MongoDB Collections

| Collection | Description |
|------------|-------------|
| `users` | Customers, providers (single collection, `role` field) |
| `bookings` | Service bookings with status tracking |
| `messages` | Chat messages keyed by `conversationId` |
| `notifications` | Per-user notification feed |

---

## 🔒 Security Notes

- Passwords are hashed with **bcrypt** (12 rounds) – never stored in plaintext
- JWT tokens expire after 7 days (configurable via `JWT_EXPIRES_IN`)
- Change `JWT_SECRET` in `.env` to a long random string before deploying
- CORS is restricted to `CLIENT_ORIGIN` (default: `http://localhost:3000`)

---

## 🚀 Deploying to Production

**Backend (e.g. Railway / Render):**
1. Set environment variables: `MONGO_URI`, `JWT_SECRET`, `PORT`, `CLIENT_ORIGIN`
2. `npm start`

**Frontend (e.g. Vercel / Netlify):**
1. Set `REACT_APP_API_URL=https://your-api.railway.app/api`
2. `npm run build` → deploy the `build/` folder

---

*HomeEase v2.0 – Full-Stack Edition*
