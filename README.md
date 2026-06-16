# Quackjudge
🦆 Competitive programming platform with online judge and live contests — Senai Cimatec
<div align="center">
  <h1>🦆 QuackJudge</h1>
  <p><strong>Competitive programming platform with online judge, contests and rankings — built for Senai Cimatec</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Go-1.22+-00ADD8?style=flat&logo=go&logoColor=white" />
    <img src="https://img.shields.io/badge/status-in%20development-yellow?style=flat" />
    <img src="https://img.shields.io/badge/license-MIT-green?style=flat" />
  </p>

  <p><em>Submit. Judge. Rank.</em></p>
</div>

---

## About

**QuackJudge** is a competitive programming platform built for the Senai Cimatec University community. Students submit code in multiple languages and receive real-time verdicts — Accepted, Wrong Answer, Time Limit Exceeded. The platform brings together a curated problem set, live contests with dynamic scoreboards, and a public profile that tracks every competitor's progress.

Built by students, for students. But serious enough for any judge to respect.

---

## Features

- **Online Judge** — sandboxed code execution with real-time verdicts
- **Problem Set** — curated problems with difficulty ratings and tags
- **Live Contests** — timed competitions with dynamic leaderboards
- **Multiple Languages** — C, C++, Python, Java, Go and more
- **User Profiles** — submission history, rating graph, solved problems
- **Admin Panel** — create and manage problems, contests and users

---

## Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Backend | Go (Golang) | Performance, concurrency, great for systems work |
| Frontend | Next.js + TypeScript | Full-stack React, great DX, easy deploy |
| Database | PostgreSQL | Relational, reliable, excellent Go support |
| Cache / Queues | Redis | Job queues for judge, real-time leaderboards |
| Judge Sandbox | Docker | Safe, isolated code execution |
| Real-time | WebSockets | Live contest scoreboard updates |
| Auth | JWT + refresh tokens | Stateless, works well with Go |
| Deploy | Docker Compose | Simple self-hosted setup for the university |

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                     Client (Next.js)                │
└────────────────────────┬────────────────────────────┘
                         │ REST + WebSocket
┌────────────────────────▼────────────────────────────┐
│                  API Server (Go)                    │
│   Auth · Problems · Contests · Submissions · Users  │
└──────┬─────────────────┬───────────────────┬────────┘
       │                 │                   │
┌──────▼──────┐  ┌───────▼──────┐  ┌────────▼───────┐
│ PostgreSQL  │  │    Redis     │  │  Judge Worker  │
│  (main db)  │  │ (cache/queue)│  │   (Docker)     │
└─────────────┘  └──────────────┘  └────────────────┘
```

---

## Roadmap

The project is split into 5 phases. Each phase delivers something working and usable before moving to the next.

---

### Phase 1 — Foundation & Auth
> Goal: project structure, database, and working authentication.

- [ ] Set up Go project with module structure (`cmd/`, `internal/`, `pkg/`)
- [ ] Set up PostgreSQL with initial schema (users, problems, submissions, contests)
- [ ] Database migrations with `golang-migrate`
- [ ] User registration and login endpoints
- [ ] Password hashing with `bcrypt`
- [ ] JWT authentication with refresh tokens
- [ ] Middleware for protected routes
- [ ] Basic error handling and logging
- [ ] Docker Compose with Go + PostgreSQL + Redis
- [ ] Set up Next.js frontend with TypeScript and Tailwind
- [ ] Login and register pages connected to the API
- [ ] Protected routes on the frontend

**Milestone:** users can register, log in, and access authenticated routes.

---

### Phase 2 — Problems & Submissions
> Goal: users can read problems and submit code.

- [ ] Problem model: title, statement, input/output format, constraints, difficulty, tags
- [ ] CRUD endpoints for problems (admin only)
- [ ] Problem list page with filters (difficulty, tags, solved status)
- [ ] Problem detail page with statement and submission form
- [ ] Submission model: user, problem, language, code, status, time, memory
- [ ] Submission endpoint that queues the job in Redis
- [ ] Code storage (database or object storage)
- [ ] Submission history page per user
- [ ] Admin panel — create and edit problems
- [ ] Add test cases to problems (input/output pairs)

**Milestone:** admins can create problems with test cases; users can view and submit solutions.

---

### Phase 3 — The Judge
> Goal: code is actually executed and evaluated.

- [ ] Judge worker service in Go that reads from the Redis queue
- [ ] Docker sandbox: run submitted code in an isolated container
- [ ] Language support: C, C++, Python, Java (one Dockerfile per language)
- [ ] Time limit enforcement (kill container after N seconds)
- [ ] Memory limit enforcement
- [ ] Compare output against expected (exact match)
- [ ] Verdict logic: `Accepted`, `Wrong Answer`, `Time Limit Exceeded`, `Runtime Error`, `Compilation Error`
- [ ] Update submission status in the database after judging
- [ ] WebSocket connection so the frontend updates verdict in real time
- [ ] Display verdict, time, and memory used on the submission page

**Milestone:** submitted code is executed, judged, and the user sees the verdict live.

---

### Phase 4 — Contests
> Goal: live competitive contests with real-time scoreboards.

- [ ] Contest model: title, start time, end time, problems, participants
- [ ] Contest registration endpoint
- [ ] Contest-scoped submissions (only count during contest window)
- [ ] Scoreboard logic: sort by problems solved, then by penalty time
- [ ] Real-time scoreboard via WebSockets (push updates on new accepted submission)
- [ ] Contest countdown timer on the frontend
- [ ] Freeze scoreboard in the last hour (classic competitive programming rule)
- [ ] Post-contest: unfreeze and show final results
- [ ] Contest list and detail pages
- [ ] Admin panel — create and manage contests, add problems

**Milestone:** a full live contest can be run end-to-end with a real-time scoreboard.

---

### Phase 5 — Profiles, Rating & Polish
> Goal: public profiles, rating system, and a platform worth showing off.

- [ ] User rating system (Elo-inspired, calculated after each contest)
- [ ] Public profile page: rating graph, solved problems, recent submissions, contest history
- [ ] Global ranking page
- [ ] Problem tags and difficulty calibration based on solve rate
- [ ] Editorial / solution discussion per problem (after contest ends)
- [ ] Email notifications (contest starting soon, submission judged)
- [ ] Dark mode
- [ ] Mobile-responsive design
- [ ] Rate limiting and basic security hardening
- [ ] CI/CD pipeline with GitHub Actions
- [ ] Production deploy documentation

**Milestone:** the platform is polished, public, and ready for real users at Senai Cimatec.

---

## Project Structure

```
quackjudge/
├── cmd/
│   ├── api/          # API server entrypoint
│   └── worker/       # Judge worker entrypoint
├── internal/
│   ├── auth/         # JWT, middleware
│   ├── contest/      # Contest logic
│   ├── judge/        # Sandbox, verdict logic
│   ├── problem/      # Problem CRUD
│   ├── submission/   # Submission handling
│   └── user/         # User management
├── pkg/
│   ├── database/     # DB connection, migrations
│   ├── redis/        # Redis client
│   └── websocket/    # WebSocket hub
├── migrations/       # SQL migration files
├── docker/           # Dockerfiles per language
├── frontend/         # Next.js app
├── docker-compose.yml
└── README.md
```

---

## Getting Started

### Prerequisites

- [Go 1.22+](https://golang.org/dl/)
- [Docker & Docker Compose](https://docs.docker.com/get-docker/)
- [Node.js 20+](https://nodejs.org/)

### Running locally

```bash
# Clone the repository
git clone https://github.com/your-org/quackjudge.git
cd quackjudge

# Start infrastructure (PostgreSQL + Redis)
docker compose up -d postgres redis

# Run the API
go run ./cmd/api

# Run the judge worker (separate terminal)
go run ./cmd/worker

# Run the frontend (separate terminal)
cd frontend
npm install
npm run dev
```

---

## Contributing

This project is developed by students at Senai Cimatec. If you want to contribute, open an issue or a pull request. All skill levels are welcome — that's the point.

---

## License

MIT — do whatever you want, just don't remove the duck.

---

<div align="center">
  <p>Made with 🦆 at Senai Cimatec</p>
</div>
