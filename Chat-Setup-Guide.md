# Chat Feature — Developer Setup Guide

> How to get the chatbot (virtual assistant) working on your local machine.

---

## What You Need to Know

The chat feature is a **hybrid AI + rule-based chatbot** with persistent session history across web and mobile. It uses plain HTTP request/response — no WebSockets or SSE. The "typing" effect is a client-side animation.

The backend first tries to call a local **Ollama** instance. If Ollama is not running, it gracefully falls back to a built-in keyword-based rule engine.

---

## Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| Node.js | 18+ | Backend + frontend |
| PostgreSQL | 14+ | Running locally or via Docker |
| Ollama | latest | **Optional** — for AI responses (see below) |
| Android Studio | Koala+ | Only if testing mobile |
| JDK | 17 | Only if testing mobile |

---

## 1. Backend Setup

### 1.1 Start PostgreSQL

Make sure your `backend/.env` has a valid `DATABASE_URL`:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/bof_db
JWT_SECRET=dev-secret-change-in-prod
PORT=3002
NODE_ENV=development
```

> The chat tables (`chat_sessions`, `chat_messages`) are **auto-created** by Sequelize on server boot. No migrations needed.

### 1.2 Install & Run Ollama (Optional but Recommended)

Ollama gives you AI-powered responses. Without it, the chatbot still works using rule-based fallback answers.

**macOS:**
```bash
brew install ollama
ollama serve
```

**Linux:**
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama serve
```

**Pull the model we use:**
```bash
ollama pull llama3.2:1b
```

Verify it's running:
```bash
curl http://localhost:11434/api/tags
```

You should see `llama3.2:1b` in the list.

### 1.3 Configure Ollama (Optional)

If Ollama runs on a different host/port, add to `backend/.env`:

```env
OLLAMA_URL=http://localhost:11434/api/chat
OLLAMA_MODEL=llama3.2:1b
```

If these are omitted, the backend uses the defaults above.

### 1.4 Start the Backend Server

```bash
cd backend
npm install
npm run dev
```

You should see:
```
Server running on port 3002
Database connected.
```

---

## 2. Frontend (Web) Setup

### 2.1 Environment

Make sure `frontend/.env.local` points to your backend:

```env
VITE_API_URL=http://localhost:3002/api
```

### 2.2 Start the Dev Server

```bash
cd frontend
npm install
npm run dev
```

### 2.3 How to Access the Chat

The chat appears as a **floating widget** on the bottom-right of every page (except login/register). Look for the speech bubble icon.

There is also a dedicated full-page chat at `frontend/src/pages/ChatPage.tsx`, but it is **not currently routed** in `App.tsx`. Only the widget is active out of the box.

---

## 3. Mobile (Android) Setup

### 3.1 Environment

In `mobile/local.properties`, make sure the base URL points to your machine:

```properties
# For Android Emulator (maps to host localhost)
api.base.url=http://10.0.2.2:3002/api/

# For physical device, use your LAN IP instead:
# api.base.url=http://192.168.1.x:3002/api/
```

### 3.2 Build & Run

Open the `mobile/` folder in Android Studio and run on an emulator or device.

### 3.3 How to Access the Chat

On the **Dashboard screen**, tap the floating chat bubble (FAB) in the bottom-right corner. This opens the chat overlay.

---

## 4. Quick Verification Checklist

Use this to confirm everything is wired up correctly.

### Backend

```bash
# 1. Health check
curl http://localhost:3002/api/health

# 2. Register a test user
curl -X POST http://localhost:3002/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"full_name":"Test User","email":"test@bof.com","password":"password123","phone":"1234567890"}'

# 3. Login to get a cookie
curl -X POST http://localhost:3002/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@bof.com","password":"password123"}' \
  -c cookies.txt

# 4. Start a chat session
curl -X POST http://localhost:3002/api/chat/start \
  -b cookies.txt

# 5. Send a message
curl -X POST http://localhost:3002/api/chat/message \
  -b cookies.txt \
  -H "Content-Type: application/json" \
  -d '{"sessionId":"<session-id-from-step-4>","message":"What are the fees?"}'

# 6. List sessions
curl http://localhost:3002/api/chat/sessions \
  -b cookies.txt
```

### Expected Response (Step 5)

```json
{
  "success": true,
  "data": {
    "userMessage": { "sender": "user", "message": "What are the fees?" },
    "botReply": { "sender": "bot", "message": "..." },
    "resolved": true
  },
  "message": "Message processed"
}
```

### Frontend

1. Log in via the web UI.
2. You should see a chat bubble on the bottom-right.
3. Click it → "Start Chat" → type "What are the fees?"
4. You should see a typing animation, then a bot reply.
5. Click the ⭐ icon to rate, then "End Chat".
6. Start a new chat, click "History" — your past session should appear with a title.

### Mobile

1. Log in on the Android app.
2. On the Dashboard, tap the chat FAB.
3. Type a message and confirm the bot replies.
4. Test the history panel by starting multiple sessions.

---

## 5. Architecture at a Glance

### Database Tables

| Table | Purpose |
|-------|---------|
| `chat_sessions` | One row per chat session. Tracks status (`open`/`closed`), title, satisfaction rating. |
| `chat_messages` | One row per message (user or bot). Linked to a session. |

### API Endpoints

All under `/api/chat`, all require authentication.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/chat/start` | Creates a new session + welcome message |
| `POST` | `/chat/message` | Sends a message, returns bot reply |
| `POST` | `/chat/close` | Closes session, optional satisfaction rating |
| `GET` | `/chat/sessions` | Lists all sessions for the logged-in user |
| `GET` | `/chat/sessions/:id/messages` | Gets message history for a session |

### Bot Logic Flow

```
User sends message
    │
    ▼
Backend receives POST /chat/message
    │
    ▼
Try Ollama (local LLM)
    │
    ├─ Success → AI-generated reply
    │
    └─ Fail / Timeout → Rule-based fallback
              │
              ▼
        Keyword matching engine
        (fees, transfer, balance, etc.)
    │
    ▼
Store bot reply in DB
    │
    ▼
Return full response to client
    │
    ▼
Client animates text character-by-character
```

### Key Files

| Layer | File | Purpose |
|-------|------|---------|
| Backend Model | `backend/src/models/ChatSession.ts` | Session schema |
| Backend Model | `backend/src/models/ChatMessage.ts` | Message schema |
| Backend Service | `backend/src/services/ChatService.ts` | Core chat logic, rule engine |
| Backend Service | `backend/src/services/OllamaService.ts` | Ollama LLM integration |
| Backend Controller | `backend/src/controllers/ChatController.ts` | HTTP handlers |
| Frontend API | `frontend/src/services/api.ts` | `chatService` object |
| Frontend Widget | `frontend/src/components/ChatWidget.tsx` | Floating chat UI |
| Frontend Page | `frontend/src/pages/ChatPage.tsx` | Full-page chat UI (orphaned) |
| Mobile Overlay | `mobile/.../ui/chat/ChatOverlay.kt` | Overlay container |
| Mobile Content | `mobile/.../ui/chat/ChatPanelContent.kt` | Message list, input, history |
| Mobile ViewModel | `mobile/.../ui/chat/ChatViewModel.kt` | State + API logic |

---

## 6. Troubleshooting

### "Bot replies feel generic" or "I get fallback answers every time"

**Cause:** Ollama is not running or the model is not pulled.

**Fix:**
```bash
ollama serve
ollama pull llama3.2:1b
```

Check the backend console — you should see either an Ollama response or a fallback message logged.

### "Chat widget doesn't appear"

**Cause:** You are on `/login` or `/register`. The widget is intentionally hidden there.

**Fix:** Navigate to `/dashboard` or any other page after logging in.

### "Sessions don't show titles" (Frontend only)

**Cause:** The `ChatSession` TypeScript interface was missing the `title` field.

**Fix:** This was fixed in `frontend/src/services/api.ts`. If you still see it, ensure your branch has:
- `title: string | null;` in the `ChatSession` interface
- `s.title?.trim() ? s.title : ...` in the session history render

### "Mobile chat FAB doesn't show"

**Cause:** The FAB only appears when the chat overlay is fully closed (`ChatOverlayState.CLOSED`).

**Fix:** Dismiss any open chat overlay, then check the Dashboard.

### "CORS errors when calling Ollama"

**Cause:** The backend calls Ollama server-to-server, so CORS is not an issue. If you see CORS errors, they are likely from the frontend calling Ollama directly (which it should not do).

**Fix:** Ensure the frontend only calls `VITE_API_URL` (your Express backend), never Ollama directly.

### "Database error: relation 'chat_sessions' does not exist"

**Cause:** Sequelize hasn't synced the tables yet.

**Fix:** Restart the backend server. `sequelize.sync({ alter: true })` runs on boot.

---

## 7. Customising the Bot

### Change the AI Model

Edit `backend/.env`:
```env
OLLAMA_MODEL=mistral:latest
```

Make sure you have pulled it:
```bash
ollama pull mistral:latest
```

### Tweak the System Prompt

Edit `backend/src/services/OllamaService.ts` — look for the `systemPrompt` constant. Change the personality, allowed topics, or escalation phrase.

### Add New Rule-Based Responses

Edit `backend/src/services/ChatService.ts` — find the `generateBotResponse()` method. Add new keyword checks and responses. These are used when Ollama is unavailable.

---

*Last updated: April 2026 | CS415 Group 3*
