# Spaces — Backend API

**REST + Socket.IO API behind [Spaces](https://github.com/prosper20/spaces-frontend), a collaboration hub for student project groups and their supervisors.**

🌐 **Frontend (live):** [spaces-frontend-omega.vercel.app](https://spaces-frontend-omega.vercel.app) · 🖥️ **Frontend repo:** [prosper20/spaces-frontend](https://github.com/prosper20/spaces-frontend) (screenshots are there)

---

## What it does

- **Auth:** sign up with **email OTP verification** (OTP held in Redis, delivered over SMTP). Login issues a short-lived **access JWT** plus a **refresh token** cookie, with persistent-login and logout endpoints.
- **Roles:** `STUDENT` and `SUPERVISOR`, plus per-group roles
- **Groups:** create, join, search, group detail and an aggregated **group dashboard** endpoint
- **Projects and tasks:** create projects, assign tasks, update status, and analytics endpoints (weekly contributions, today's agenda, status graph)
- **Conversations:** group conversations and message history over REST, plus a **Socket.IO** relay (`send-message` → `receive-message`, broadcast to the group room)
- **Users:** list by role, edit profile

## Tech stack

Node.js · TypeScript · Express · Prisma · PostgreSQL (Neon) · Redis · Socket.IO · JSON Web Tokens · Nodemailer · bcrypt

## Architecture

```mermaid
flowchart LR
  FE["spaces-frontend<br/>React + Vite"] -->|REST + JWT| API
  FE -.->|Socket.IO| WS
  subgraph Server["spaces-backend"]
    API["Express routers<br/>auth · groups · projects · tasks · conversations · users"]
    MW["verifyJWT · CORS allow-list · credentials"]
    WS["Socket.IO<br/>group rooms"]
    API --- MW
  end
  API --> PG[(PostgreSQL<br/>via Prisma)]
  API --> RD[(Redis<br/>OTP store)]
  API --> SMTP[SMTP<br/>OTP emails]
```

### Data model (simplified)

```mermaid
erDiagram
  User ||--o{ GroupMember : joins
  Group ||--o{ GroupMember : has
  User ||--o{ Group : supervises
  Group ||--o{ Project : has
  Group ||--o{ Task : has
  Project ||--o{ Task : contains
  User }o--o{ Task : "assigned to"
  Group ||--o{ Session : schedules
  Session ||--o{ Minute : records
  Group ||--o{ Note : has
  Group ||--o{ Invite : sends
  Group ||--o| Conversation : has
  Conversation ||--o{ Message : contains
  Message ||--o{ MessageFile : attaches
  User ||--o{ Message : writes
```

## API

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| POST | `/auth/signup` | – | Start registration and email an OTP |
| POST | `/auth/signup/verify` | – | Verify the OTP and create the user |
| POST | `/auth/login` | – | Issue access token + refresh cookie |
| GET | `/auth/refresh` | cookie | Rotate the access token |
| GET | `/auth/login/persist` | cookie | Restore the session |
| POST | `/auth/logout` | cookie | Clear the session |
| GET / POST | `/groups` | JWT | List my groups / create a group |
| POST | `/groups/join` | JWT | Join a group |
| GET | `/groups/search` | – | Search groups |
| GET | `/groups/:groupId` | – | Group detail |
| GET | `/groups/:groupId/dashboard` | – | Aggregated dashboard data |
| GET / POST | `/projects` | – / JWT | List / create projects |
| GET / POST | `/tasks` | JWT | My tasks / create a task |
| PATCH | `/tasks/:taskId` | JWT | Update task status |
| GET | `/tasks/contributions-week` | JWT | Weekly contribution stats |
| GET | `/tasks/agenda-today` | JWT | Today's agenda |
| GET | `/tasks/status-graph` | JWT | Task status breakdown |
| GET | `/conversations` | JWT | My conversations |
| GET | `/conversations/:id` | JWT | Conversation detail |
| GET / POST | `/conversations/:id/messages` | JWT | Message history / send a message |
| GET | `/users` | – | List users (filter by `?role=`) |
| PUT | `/users/:userId` | JWT | Edit a profile |

**Socket.IO events:** on connect, the socket joins a room for each of the user's groups and the server broadcasts `user-connected` / `user-disconnected`. The client emits `send-message`, and the server re-emits it as `receive-message` to that group's room.

## Run locally

Requires Node 18+, PostgreSQL and Redis.

```bash
git clone https://github.com/prosper20/spaces-backend.git
cd spaces-backend
npm install
```

Create `.env`:

```env
PORT=5000
DATABASE_URL=postgresql://user:pass@localhost:5432/spaces
REDIS_URL=redis://localhost:6379
ACCESS_TOKEN_SECRET=change-me
REFRESH_TOKEN_SECRET=change-me
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASSWORD=
```

```bash
npm run dev     # prisma db push, then start with nodemon
npm run build   # compile to dist/
npm start       # run the compiled server
```

## Project structure

```
src/
├── routes/        # Express routers per resource
├── controllers/   # request handlers
├── middleware/    # verifyJWT, credentials
├── config/        # CORS allow-list
├── lib/           # OTP (Redis + SMTP), Redis client, process helpers
├── socket.ts      # Socket.IO events
└── webServer.ts   # Express + HTTP server bootstrap
prisma/schema.prisma
```

## Author

Built by **[Bobson Prosper Paebi](https://github.com/prosper20)** (38 of 40 commits). The frontend was built with Jason Dagana.
