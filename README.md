# Multi-Client Online Quiz System

A lightweight real-time quiz app built for local demos. Players join from the user page, the admin controls the quiz from a separate dashboard, questions are pushed live over Socket.IO, and the leaderboard updates instantly with score and client latency.

## What It Does

- Real-time client join with Socket.IO
- Admin login and quiz controls
- Create quiz questions from the admin panel
- Push questions live to connected users
- Submit answers and update scores immediately
- Show per-user latency on the leaderboard

## App Views

### User Page
`/`

- Enter a name and join the quiz
- View the active question and timer
- Submit an answer

### Admin Page
`/admin`

- Log in with the admin password
- Create new questions
- Start, stop, and move to the next question
- View connected clients and the live leaderboard
- Monitor client latency

## Tech Stack

- Frontend: React + Vite
- Backend: Node.js + Express
- Real-time: Socket.IO
- Persistence: SQLite

## How It Works

1. A client joins through the user page.
2. The browser opens a Socket.IO connection to the server.
3. The admin starts the quiz or creates new questions.
4. The server broadcasts the current question to all connected users.
5. Users submit answers through the same socket connection.
6. The server checks answers, updates scores, and rebroadcasts the leaderboard.
7. Clients periodically ping the server, and the measured round-trip time is shown as latency in the leaderboard.

## Project Structure

```text
.
|-- README.md
|-- package.json
|-- client/
|   |-- package.json
|   |-- vite.config.js
|   `-- src/
|       |-- App.jsx
|       |-- main.jsx
|       |-- styles.css
|       |-- components/
|       |   |-- Admin.jsx
|       |   |-- Leaderboard.jsx
|       |   |-- NetInspector.jsx
|       |   `-- Quiz.jsx
|       `-- pages/
|           |-- AdminPage.jsx
|           |-- NotFound.jsx
|           `-- UserPage.jsx
|-- server/
|   |-- package.json
|   |-- index.js
|   |-- socket.js
|   |-- routes.js
|   `-- db.js
`-- loadtest/
    |-- package.json
    |-- loadtest.js
    `-- sim_clients.js
```

## Run Locally

From the repo root:

```bash
npm install
npm run dev
```

App URLs:

- User: http://localhost:5173/
- Admin: http://localhost:5173/admin
- Server health: http://localhost:4000/health

You can also run the apps separately:

```bash
cd server
npm install
npm run dev
```

```bash
cd client
npm install
npm run dev
```

## Environment Variables

Create `server/.env` if you want to override the defaults:

```env
PORT=4000
CLIENT_ORIGIN=http://localhost:5173
JWT_SECRET=quiz-demo-secret
ADMIN_PASSWORD=admin123
```

## Load Test

```bash
cd loadtest
npm install
npm start -- --clients 100 --duration 15000
```

## Demo Notes

- Default admin password: `admin123`
- Latency colors on the leaderboard help visualize slower clients at a glance
- SQLite is used for question and submission storage during local demos
