<p align="center">
  <img src="assets/banner.png" alt="LittleBy — A little better, every day." width="720"/>
</p>

<h3 align="center">A little better, every day.</h3>

<p align="center">
  LittleBy is a gentle habit and wellness tracker for Android and iOS.<br/>
  Log water, steps, workouts and your daily habits, keep a streak that forgives rest days,<br/>
  cheer on your friends, and chat with <b>Lily AI</b>, a friendly AI companion.
</p>

<p align="center">
  <img src="assets/home.png" width="160" alt="Home"/>
  <img src="assets/assistant.png" width="160" alt="Voice assistant"/>
  <img src="assets/progress.png" width="160" alt="Progress"/>
  <img src="assets/lily-ai.png" width="160" alt="Lily AI chat"/>
  <img src="assets/circle.png" width="160" alt="Your circle of friends"/>
</p>

---

### ✨ What you can do

- **🌱 Daily habits** — start with 8 ready-made habits or create your own, schedule them by weekday, and set a daily goal (80% by default).
- **💧 Water & steps** — one-tap logging with quick-add buttons and progress toward your target.
- **🏋️ Workouts** — a timer that keeps running even if the app is closed, plus manual entries.
- **🔥 Kind streaks** — Sundays and rest days never break your streak. Milestones at 3, 7, 14, 30 and 100 days.
- **📅 Calendar & progress** — a monthly calendar, weekly chart and heatmap to see how far you've come.
- **🌸 Period tracker** — private cycle logging with flow, symptoms and mood, and a gentle estimate of your next cycle. Never shared with anyone.
- **🤝 Friends** — add friends by profile link, send cheers and messages, and start streak challenges together.
- **💬 Lily AI** — an AI chat companion for encouragement and habit ideas.
- **🎙️ Voice assistant** — speak or type to tick off and edit habits; nothing changes until you tap Apply.
- **👀 Invite a viewer** — let a partner or family member follow your progress, read-only.
- **⏰ Reminders** — as a notification, a tone or a loud alarm.
- **📱 Home-screen widgets** — streak, daily progress, and steps & calories (Android).
- **🎨 Make it yours** — 30 avatars and five themes, each in light and dark.

### 🔒 Private by design

- Sign in with a one-time code or Google — no passwords to remember.
- Works offline: everything saves on your phone first and syncs when you're back online.
- Viewers can only look, never edit, and never see your period data. Friends see your streak and today's habits, nothing more.

### 🧩 How it's built

| Repository | Role | Stack |
|---|---|---|
| `littleby-app` | The mobile app (offline-first, with a local sync queue) | Expo · React Native · TypeScript · SQLite |
| [`littleby-service`](https://github.com/LittleByApp/littleby-service) | REST + sync API, OTP auth, owner/viewer access, friends | Go · Gin · MongoDB Atlas |
| `littleby-task-worker` | Background worker for Lily AI chat, the voice assistant and scheduled jobs | Go · MongoDB · GCP |

### 🏗️ Architecture

```mermaid
flowchart TB
  subgraph phone["📱 Your phone · littleby-app"]
    direction LR
    device["Steps · Reminders<br/>Alarms · Widgets"] --> ui["Expo screens"] <--> store[("SQLite cache<br/>+ sync queue")]
  end

  api["⚙️ littleby-service<br/>Go · Gin · Vercel"]
  db[("🍃 MongoDB Atlas")]
  worker["🤖 littleby-task-worker<br/>Go · GCP VM"]

  smtp{{"Email codes"}}
  google{{"Google Sign-In"}}
  groq{{"Groq AI model"}}

  phone -->|"HTTPS /v1 · sync, friends & Lily AI"| api
  api --> smtp
  api --> google
  api <--> db
  db <-->|"claim & settle chat turns and voice commands"| worker
  worker --> groq
  worker -.->|"daily account clean-up"| api
```

### 🔄 How data flows

**Offline-first sync.** Everything you log is saved to SQLite on your phone first and added to a sync queue. When you're online, the app *pushes* queued changes. Each change has its own id, so a retry never applies it twice. Then it *pulls* everything new since its last cursor. If the same record was changed in two places, a version check settles it the same way every time.

**Sign-in.** Enter your phone or email and you get a one-time code by email, or you can sign in with Google. The service returns a short-lived access token and a refresh session. There are no passwords anywhere.

**Lily AI chat.** The app never calls the AI model itself. The service queues the turn in MongoDB, and the worker picks it up:

```mermaid
sequenceDiagram
  autonumber
  participant A as 📱 App
  participant S as littleby-service
  participant M as MongoDB
  participant W as littleby-task-worker
  participant G as Groq

  A->>S: Send message
  S->>M: Save your message, queue a pending reply
  S-->>A: Accepted (reply pending)
  W->>M: Claim the pending reply
  W->>G: Ask the model
  G-->>W: Answer
  W->>M: Save the reply (or retry later / mark failed)
  loop until the reply is ready
    A->>S: Check the conversation
    S->>M: Read messages
    S-->>A: Lily's reply 🌸
  end
```

Each chat allows one reply in flight at a time. Every user has a daily message cap, and retries back off when the model is busy. Voice commands take the same queue-and-claim path.

### 🔐 Privacy built in

- **Period data stays with you.** The server filters it out for viewers, both in sync and in stats.
- **No health data goes to Lily AI.** The chat only sees what you type.
- **Chat and message text is never logged**, by the service or the worker.
- **No secrets on your phone.** Model and database keys live only on the servers.

---

<p align="center">
  <sub>LittleBy is a personal habit tracker, not medical advice. · Made with 💜 by <a href="https://github.com/amankumar-2001">Aman Kumar</a></sub>
</p>
