# CodeSync

**A live coding classroom.** A teacher starts a session and shares a code (like `ABC-123`). Students join, and everyone codes in a browser IDE together. The teacher watches every student's editor at once, sees who has errors, pushes files out to the class, and can talk to students over a built-in video call.

## Features

**For teachers**
- Create sessions with a shareable join code
- Master dashboard with a live grid of every student's editor
- Error alerts when a student's code breaks
- Broadcast the teacher's file tree to all students
- Remote cursors you can switch on or off

**For students**
- Join with a session code and get a VS Code-style workspace
- Monaco editor with JSX highlighting, file explorer and live preview
- Real terminal in the browser (xterm.js and node-pty)
- Workspace snapshots so progress survives a refresh

**Shared**
- Real-time code, cursor and typing sync over Socket.IO
- Session chat, saved to the database
- WebRTC voice/video calls with screen sharing
- Email/password or GitHub sign-in, with JWT sessions
- Light and dark themes

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 19, Vite 7, Tailwind CSS 4, React Router 7, Monaco Editor, xterm.js, Lucide icons |
| Realtime | Socket.IO, WebRTC |
| Backend | Node.js, Express, node-pty, JWT, bcryptjs |
| Database | PostgreSQL with Prisma 7 |

## Getting started

### 1. Backend

```bash
cd server
npm install
cp .env.example .env      # set DATABASE_URL, JWT_SECRET and the GitHub OAuth keys
npx prisma migrate deploy
npm run dev               # http://localhost:3001
```

### 2. Frontend

From the project root:

```bash
npm install
cp .env.example .env      # VITE_API_URL=http://localhost:3001
npm run dev               # http://localhost:5173
```

## How it works

1. A teacher signs in, picks the **teacher** role and creates a session.
2. Students sign in, enter the session code and land in their own workspace.
3. Every edit, cursor move and terminal command streams through Socket.IO to the server, which relays it to the teacher's dashboard.
4. Workspaces and chat history are saved to PostgreSQL, so a session can be resumed later.

## Project structure

```
├── src/
│   ├── pages/        # Login, SessionHub, MasterDashboard, MasterEditor, StudentClassroom
│   ├── components/   # Editor, Terminal, Sidebar, StudentViewGrid, ...
│   ├── context/      # Auth, Collaboration, Call, FileSystem, Theme
│   └── services/     # REST and socket clients
└── server/
    ├── server.js                # Express REST API and Socket.IO events
    ├── services/terminalService.js
    └── prisma/                  # schema and migrations
```

## Data model

`User` (teacher/student) · `Session` · `SessionParticipant` · `SessionWorkspace` (files stored as JSON) · `ChatMessage`
