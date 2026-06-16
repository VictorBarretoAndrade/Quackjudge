# QuackJudge — Roadmap

Every task is ordered. Don't start a task if its dependencies aren't done. Each task should take 1–3 days max — if it feels bigger, break it down further.

**Status labels:** `[ ]` not started · `[~]` in progress · `[x]` done

---

## Week 0 — Setup (all 3 together)

> Do everything in this week together, in the same call. This is not optional.
> No one moves to Phase 1 until every task here is done.

- [ ] **W0-1** — Install Go 1.22+, Docker, Docker Compose, and Node.js 20+ on all 3 machines
- [X] @vitin **W0-2** — Create the GitHub repository and add all 3 as collaborators
- [ ] **W0-3** — Set up the folder structure (`cmd/`, `internal/`, `pkg/`, `migrations/`, `frontend/`, `docker/`)
- [ ] **W0-4** — Create `go.mod` and initialize the Go module (`github.com/your-org/quackjudge`)
- [ ] **W0-5** — Write the first `docker-compose.yml` with PostgreSQL and Redis services
- [ ] **W0-6** — Confirm `docker compose up` works on all 3 machines
- [ ] **W0-7** — Write `GET /ping` endpoint in Go — returns `{ "status": "ok" }` *(do this together)*
- [ ] **W0-8** — Define and document the initial database schema (users, problems, submissions, contests) in a `schema.md` file
- [ ] **W0-9** — Define and document the API contract (routes, request/response format) in `api.md`
- [ ] **W0-10** — Add `README.md`, `CONTRIBUTING.md`, and `ROADMAP.md` to the repo
- [ ] **W0-11** — Each person opens and merges one small PR (edit the README, add your name) — learn the git flow

**✓ Week 0 is done when:** `docker compose up` works on all machines, `/ping` responds, schema and API contract are written and committed.

---

## Phase 1 — Auth & Base

> Rotation A: Dev A → Backend, Dev B → Database, Dev C → Frontend
> Dependency: Week 0 fully complete.

### Dev A — Backend (Go API)

- [ ] **P1-A1** — Set up the HTTP router (use `chi` or `net/http`)
- [ ] **P1-A2** — Create the project config struct (reads from environment variables)
- [ ] **P1-A3** — Write `POST /api/register` handler (receives email + password, calls service)
- [ ] **P1-A4** — Write `POST /api/login` handler (returns JWT access token + refresh token)
- [ ] **P1-A5** — Write `GET /api/me` handler (returns logged-in user info)
- [ ] **P1-A6** — Write JWT middleware that validates the token on protected routes
- [ ] **P1-A7** — Add structured logging (use `log/slog` from Go standard library)
- [ ] **P1-A8** — Add global error handling middleware (consistent JSON error responses)

*Depends on: P1-B1, P1-B2 (needs the user repository to exist)*

### Dev B — Database (PostgreSQL + Go)

- [ ] **P1-B1** — Install and configure `golang-migrate`
- [ ] **P1-B2** — Write migration `000001_create_users.up.sql` (id, email, password_hash, role, created_at)
- [ ] **P1-B3** — Write the corresponding `000001_create_users.down.sql`
- [ ] **P1-B4** — Set up the database connection pool in `pkg/database/`
- [ ] **P1-B5** — Write `UserRepository` with `Create(user)` method
- [ ] **P1-B6** — Write `UserRepository` with `FindByEmail(email)` method
- [ ] **P1-B7** — Write `UserRepository` with `FindByID(id)` method
- [ ] **P1-B8** — Write unit tests for all repository methods (use a test database)

*No dependencies — start immediately after Week 0.*

### Dev C — Frontend (Next.js)

- [ ] **P1-C1** — Initialize Next.js project with TypeScript and Tailwind CSS inside `frontend/`
- [ ] **P1-C2** — Set up environment variables for the API URL (`NEXT_PUBLIC_API_URL`)
- [ ] **P1-C3** — Create a reusable `api.ts` fetch wrapper (handles auth headers and errors)
- [ ] **P1-C4** — Build the `/register` page (form with email + password)
- [ ] **P1-C5** — Build the `/login` page (form with email + password)
- [ ] **P1-C6** — Store JWT in an HTTP-only cookie after login
- [ ] **P1-C7** — Create `useAuth` hook (returns current user, login, logout functions)
- [ ] **P1-C8** — Create a protected route wrapper (redirects to `/login` if not authenticated)
- [ ] **P1-C9** — Build a minimal dashboard page at `/dashboard` (just shows the user's email)

*Depends on: P1-A3, P1-A4 (needs the auth endpoints to be working)*

### Phase 1 sync points

- **Day 3:** Dev B shows `UserRepository` working via a test — Dev A can now start writing handlers
- **Day 5:** Dev A shows `/register` and `/login` working via curl — Dev C can now connect the frontend
- **End of phase:** all 3 test the full flow together: register → login → see dashboard

---

## Phase 2 — Problems & Submissions

> Rotation B: Dev A → Frontend, Dev B → Backend, Dev C → Database + Redis
> Dependency: Phase 1 fully complete. User can log in.

### Dev A — Frontend (Problems + Submissions)

- [ ] **P2-A1** — Build the problem list page `/problems` (title, difficulty badge, solved indicator)
- [ ] **P2-A2** — Add filters to the problem list (by difficulty, by tag, by solved status)
- [ ] **P2-A3** — Build the problem detail page `/problems/[slug]` (statement, input/output, constraints)
- [ ] **P2-A4** — Integrate Monaco Editor as the code editor on the problem page
- [ ] **P2-A5** — Add language selector (C++, Python, Java, Go)
- [ ] **P2-A6** — Build the submit button — calls `POST /api/submissions` and shows loading state
- [ ] **P2-A7** — Build the submission result page `/submissions/[id]` (shows status, code, time, memory)
- [ ] **P2-A8** — Build the submission history page `/profile/submissions`
- [ ] **P2-A9** — Build the admin page `/admin/problems/new` (form to create a problem)

*Depends on: P2-B1, P2-B2 (needs the problem endpoints to exist)*

### Dev B — Backend (Problems + Submissions endpoints)

- [ ] **P2-B1** — Write `GET /api/problems` endpoint (list with pagination and filters)
- [ ] **P2-B2** — Write `GET /api/problems/:slug` endpoint (problem detail + test cases count)
- [ ] **P2-B3** — Write `POST /api/problems` endpoint (admin only — creates a problem)
- [ ] **P2-B4** — Write `PUT /api/problems/:slug` endpoint (admin only — edits a problem)
- [ ] **P2-B5** — Write `POST /api/problems/:slug/testcases` endpoint (admin adds test cases)
- [ ] **P2-B6** — Write `POST /api/submissions` endpoint (validates input, saves to DB, pushes job to Redis queue)
- [ ] **P2-B7** — Write `GET /api/submissions/:id` endpoint (returns submission status and details)
- [ ] **P2-B8** — Write `GET /api/submissions` endpoint (user's own submission history)
- [ ] **P2-B9** — Add role-based authorization middleware (`admin` vs `student`)

*Depends on: P2-C2, P2-C3 (needs the problem and submission tables to exist)*

### Dev C — Database + Redis (Problems + Queue)

- [ ] **P2-C1** — Write migration `000002_create_problems.up.sql` (id, slug, title, statement, difficulty, tags, created_by)
- [ ] **P2-C2** — Write migration `000003_create_test_cases.up.sql` (id, problem_id, input, expected_output, is_sample)
- [ ] **P2-C3** — Write migration `000004_create_submissions.up.sql` (id, user_id, problem_id, language, code, status, time_ms, memory_kb)
- [ ] **P2-C4** — Write `ProblemRepository` with `List(filters)`, `FindBySlug(slug)`, `Create(problem)` methods
- [ ] **P2-C5** — Write `TestCaseRepository` with `ListByProblem(problemID)` and `Create(testCase)` methods
- [ ] **P2-C6** — Write `SubmissionRepository` with `Create`, `FindByID`, `ListByUser` methods
- [ ] **P2-C7** — Set up Redis client in `pkg/redis/`
- [ ] **P2-C8** — Write `queue.Push(job)` function — serializes submission job to JSON and pushes to Redis list
- [ ] **P2-C9** — Write `queue.Pop()` function — blocking pop from Redis list (used by the judge worker)

*No dependencies — start immediately after Phase 1.*

### Phase 2 sync points

- **Day 2:** Dev C shows migrations running and repository methods working
- **Day 4:** Dev B shows `/problems` and `/submissions` endpoints working via Postman
- **Day 6:** Dev A connects the problem list and submission form to the real API
- **End of phase:** submit a solution → it appears as `Pending` in submission history

---

## Phase 3 — The Judge

> Rotation C: Dev A → Judge execution, Dev B → Sandbox + Dockerfiles, Dev C → WebSocket
> Dependency: Phase 2 fully complete. Submissions are being queued in Redis.
> ⚠ This is the hardest phase. Plan 3 weeks, not 2.

### Dev A — Judge Worker (Go execution logic)

- [ ] **P3-A1** — Create the judge worker entrypoint at `cmd/worker/main.go`
- [ ] **P3-A2** — Connect to Redis and run a blocking loop that calls `queue.Pop()`
- [ ] **P3-A3** — Parse the job JSON into a `JudgeJob` struct
- [ ] **P3-A4** — Write `RunContainer(job)` function — calls Docker to run the sandbox container
- [ ] **P3-A5** — Pass submission code and test case input via stdin to the container
- [ ] **P3-A6** — Capture stdout and stderr from the container
- [ ] **P3-A7** — Enforce time limit: kill the container if it exceeds N seconds
- [ ] **P3-A8** — Compare actual output with expected output (exact string match after trimming whitespace)
- [ ] **P3-A9** — Determine verdict: `Accepted`, `Wrong Answer`, `Time Limit Exceeded`, `Runtime Error`, `Compilation Error`
- [ ] **P3-A10** — Update submission status and verdict in the database after judging
- [ ] **P3-A11** — Handle all error cases gracefully (container crash, Docker daemon down, etc.)

*Depends on: P3-B1 (needs at least one sandbox Dockerfile to test with)*

### Dev B — Docker Sandbox (Dockerfiles + safety)

- [ ] **P3-B1** — Write `docker/cpp/Dockerfile` — compiles and runs C++ code from stdin
- [ ] **P3-B2** — Write `docker/python/Dockerfile` — runs Python 3 code from stdin
- [ ] **P3-B3** — Write `docker/java/Dockerfile` — compiles and runs Java code from stdin
- [ ] **P3-B4** — Write `docker/go/Dockerfile` — compiles and runs Go code from stdin
- [ ] **P3-B5** — Test each Dockerfile manually with a Hello World and a simple algorithm
- [ ] **P3-B6** — Set memory limits on containers (`--memory=256m`)
- [ ] **P3-B7** — Disable network access inside containers (`--network=none`)
- [ ] **P3-B8** — Run containers as a non-root user inside the Dockerfile
- [ ] **P3-B9** — Test edge cases: infinite loop (should hit TLE), segfault (should be Runtime Error), wrong output (should be WA)
- [ ] **P3-B10** — Document how to add a new language in `docker/README.md`

*No dependencies — start immediately after Phase 2.*

### Dev C — WebSocket (real-time verdict)

- [ ] **P3-C1** — Write a WebSocket hub in `pkg/websocket/` (manages all active connections)
- [ ] **P3-C2** — Write `hub.Register(conn)`, `hub.Unregister(conn)`, `hub.SendToUser(userID, message)` methods
- [ ] **P3-C3** — Add `GET /api/ws` endpoint that upgrades the HTTP connection to WebSocket
- [ ] **P3-C4** — Authenticate the WebSocket connection using the JWT token
- [ ] **P3-C5** — After the judge finishes (P3-A10), call `hub.SendToUser` with the verdict
- [ ] **P3-C6** — On the frontend, connect to the WebSocket after submitting
- [ ] **P3-C7** — Frontend listens for verdict message and updates the UI without reloading the page
- [ ] **P3-C8** — Show a spinner / "Judging..." state while waiting for the verdict
- [ ] **P3-C9** — Handle WebSocket disconnect gracefully (reconnect or fallback to polling)

*Depends on: P3-A10 (needs the judge to emit verdicts before the WebSocket can forward them)*

### Phase 3 sync points

- **Week 1, Day 3:** Dev B has at least one working Dockerfile — Dev A can start testing `RunContainer()`
- **Week 2:** Dev A and Dev B integrate: a real submission runs through the full judge pipeline
- **Week 2:** Dev C has the WebSocket hub working — can be tested with a dummy message
- **Week 3:** all 3 integrate end-to-end: submit code → judge runs → verdict appears live on screen
- **End of phase:** deliberately submit WA, TLE, CE, and AC — all verdicts must work correctly

---

## Phase 4 — Contests

> Rotation D: Dev A → Database + Scoreboard logic, Dev B → Frontend, Dev C → Backend
> Dependency: Phase 3 fully complete. Judge is working.

### Dev A — Database + Scoreboard logic

- [ ] **P4-A1** — Write migration `000005_create_contests.up.sql` (id, title, slug, start_time, end_time, is_frozen)
- [ ] **P4-A2** — Write migration `000006_create_contest_problems.up.sql` (contest_id, problem_id, label e.g. A/B/C)
- [ ] **P4-A3** — Write migration `000007_create_contest_registrations.up.sql` (contest_id, user_id)
- [ ] **P4-A4** — Write `ContestRepository` with `FindBySlug`, `Create`, `ListProblems`, `ListParticipants`
- [ ] **P4-A5** — Write scoreboard query: for each participant, count accepted problems and total penalty time
- [ ] **P4-A6** — Write penalty calculation logic (time of first AC + 20 min per wrong attempt before AC)
- [ ] **P4-A7** — Write tiebreaker logic (more problems solved wins; same problems → less penalty wins)
- [ ] **P4-A8** — Store scoreboard in Redis Sorted Set for fast retrieval during live contest
- [ ] **P4-A9** — Update the Redis scoreboard whenever a new AC submission comes in

*No dependencies — start immediately after Phase 3.*

### Dev B — Frontend (Contest pages)

- [ ] **P4-B1** — Build contest list page `/contests` (upcoming, ongoing, past)
- [ ] **P4-B2** — Build contest detail page `/contests/[slug]` (description, problem list, countdown timer)
- [ ] **P4-B3** — Add register button for the contest
- [ ] **P4-B4** — During contest: show problem list with solved/attempted status per user
- [ ] **P4-B5** — Build the live scoreboard page `/contests/[slug]/scoreboard`
- [ ] **P4-B6** — Connect scoreboard to WebSocket — rows update in real time when someone solves a problem
- [ ] **P4-B7** — Show "FROZEN" banner when scoreboard is frozen in the last hour
- [ ] **P4-B8** — Build post-contest results page (unfrozen final scoreboard)
- [ ] **P4-B9** — Show a visual diff on the scoreboard when positions change (e.g. row highlights briefly)

*Depends on: P4-C1, P4-C2 (needs contest endpoints)*

### Dev C — Backend (Contest endpoints + WebSocket scoreboard)

- [ ] **P4-C1** — Write `GET /api/contests` endpoint (list all contests with status)
- [ ] **P4-C2** — Write `GET /api/contests/:slug` endpoint (contest details + problem list)
- [ ] **P4-C3** — Write `POST /api/contests/:slug/register` endpoint
- [ ] **P4-C4** — Write `POST /api/contests` endpoint (admin only — create contest)
- [ ] **P4-C5** — Write `GET /api/contests/:slug/scoreboard` endpoint (reads from Redis)
- [ ] **P4-C6** — Scope submissions to contest: during contest window, link submission to contest_id
- [ ] **P4-C7** — Implement scoreboard freeze: after freeze time, scoreboard endpoint returns frozen state
- [ ] **P4-C8** — Broadcast scoreboard update via WebSocket when a new AC comes in during contest
- [ ] **P4-C9** — Write `POST /api/contests/:slug/unfreeze` endpoint (admin only — reveal final results)

*Depends on: P4-A5, P4-A8 (needs scoreboard logic and Redis sorted set)*

### Phase 4 sync points

- **Day 3:** Dev A has the scoreboard query working — Dev C can build the endpoint on top of it
- **Day 5:** Dev C has the contest endpoints — Dev B can start building the pages
- **End of phase:** run a real internal contest with the 3 of you as participants — full flow must work

---

## Phase 5 — Profiles, Rating & Deploy

> Rotation E: Dev A → Deploy + CI/CD, Dev B → Rating + Profiles, Dev C → Polish + Security
> Dependency: Phase 4 fully complete. Contests are working.

### Dev A — Deploy + CI/CD

- [ ] **P5-A1** — Write production `Dockerfile` for the Go API server
- [ ] **P5-A2** — Write production `Dockerfile` for the judge worker
- [ ] **P5-A3** — Update `docker-compose.yml` with a production profile
- [ ] **P5-A4** — Set up a VPS (Fly.io, DigitalOcean, or university server)
- [ ] **P5-A5** — Configure Nginx as reverse proxy with HTTPS (use Let's Encrypt)
- [ ] **P5-A6** — Set up GitHub Actions: run `go test ./...` on every PR
- [ ] **P5-A7** — Set up GitHub Actions: build and push Docker image on merge to `main`
- [ ] **P5-A8** — Set up GitHub Actions: auto-deploy to VPS on new image
- [ ] **P5-A9** — Write deployment documentation in `docs/deploy.md`

### Dev B — Rating + Profiles

- [ ] **P5-B1** — Write migration `000008_add_rating_to_users.up.sql` (rating int, default 1200)
- [ ] **P5-B2** — Write migration `000009_create_rating_history.up.sql` (user_id, rating_after, contest_id, changed_at)
- [ ] **P5-B3** — Implement Elo-inspired rating calculation after each contest ends
- [ ] **P5-B4** — Write `POST /api/contests/:slug/finalize` endpoint (admin — triggers rating recalculation)
- [ ] **P5-B5** — Write `GET /api/users/:username` endpoint (public profile data)
- [ ] **P5-B6** — Write `GET /api/leaderboard` endpoint (global ranking by rating)
- [ ] **P5-B7** — Build public profile page `/users/[username]` (rating, solved count, contest history, rating graph)
- [ ] **P5-B8** — Build global leaderboard page `/leaderboard`
- [ ] **P5-B9** — Add rating badge next to username throughout the UI (color-coded by rating range)

### Dev C — Polish + Security

- [ ] **P5-C1** — Add rate limiting to `POST /api/submissions` (max 10 per minute per user)
- [ ] **P5-C2** — Add rate limiting to `POST /api/login` (max 5 attempts per minute per IP)
- [ ] **P5-C3** — Sanitize all user inputs on the backend (no HTML injection in problem statements)
- [ ] **P5-C4** — Add dark mode to the frontend (Tailwind `dark:` classes + toggle button)
- [ ] **P5-C5** — Make all pages mobile-responsive
- [ ] **P5-C6** — Add proper loading skeletons to all data-fetching pages
- [ ] **P5-C7** — Write friendly error pages (404, 500, submission failed)
- [ ] **P5-C8** — Add `GET /api/health` endpoint (checks DB and Redis connectivity)
- [ ] **P5-C9** — Document all API endpoints with request/response examples in `docs/api.md`

### Phase 5 sync points

- **Week 1:** Dev A deploys a working (even if unpolished) version to the VPS
- **Week 1:** every subsequent PR auto-deploys via CI/CD
- **End of phase:** invite real students from Cimatec to use the platform and run the first official contest

---

## Dependencies at a glance

```
Week 0
  └── Phase 1
        └── Phase 2
              └── Phase 3
                    └── Phase 4
                          └── Phase 5
```

Within each phase, the three tracks (A, B, C) can run in parallel — but each track has internal dependencies listed above. When in doubt, check the "Depends on" note under each section.

---

## How to use this file

1. At the start of each phase, open this file and assign initials to each task: `[ ]` → `[~] @alice`
2. When done: `[~]` → `[x]`
3. Before picking a new task, check if its dependencies are marked `[x]`
4. If a task is blocked, say so in the group chat immediately — don't sit on it

The duck is watching. 🦆
