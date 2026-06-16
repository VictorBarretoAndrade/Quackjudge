# QuackJudge — Project Conventions

This document defines how the three of us work together. Read it once, follow it always. When in doubt, ask before doing.

---

## Branches

We use a simple branching model based on `main` and feature branches.

```
main                  → production-ready code only. Never commit directly.
dev                   → integration branch. All features merge here first.
feature/short-name    → new feature (e.g. feature/auth-jwt)
fix/short-name        → bug fix (e.g. fix/login-redirect)
chore/short-name      → setup, config, dependencies (e.g. chore/docker-compose)
```

**Rules:**
- Never push directly to `main` or `dev`
- Branch off from `dev`, not from `main`
- Delete the branch after merging
- One feature per branch — keep them small and focused

---

## Commits

We follow [Conventional Commits](https://www.conventionalcommits.org/).

```
<type>(<scope>): <short description>
```

**Types:**

| Type | When to use |
|---|---|
| `feat` | New feature |
| `fix` | Bug fix |
| `chore` | Setup, dependencies, config |
| `docs` | Documentation only |
| `refactor` | Code change that isn't a fix or feature |
| `test` | Adding or fixing tests |
| `style` | Formatting, missing semicolons, no logic change |

**Scope** is the area of the project: `auth`, `judge`, `contest`, `problem`, `submission`, `frontend`, `db`, `ws`, `docker`

**Examples:**

```
feat(auth): add JWT refresh token endpoint
fix(judge): handle timeout when container hangs
chore(docker): add Dockerfile for Python sandbox
docs(api): document /submit endpoint
refactor(problem): extract validation into separate function
test(auth): add unit tests for bcrypt hashing
```

**Rules:**
- Use the imperative mood: "add feature" not "added feature"
- Keep the description under 72 characters
- No period at the end
- Write in English

---

## Pull Requests

Every change goes through a Pull Request. No exceptions, even for small fixes.

**PR title** follows the same format as commits:
```
feat(contest): add live scoreboard via WebSocket
```

**PR description template** — copy this when opening a PR:

```markdown
## What this does
<!-- One or two sentences describing the change -->

## How to test
<!-- Steps to test this locally -->

## Related issue
<!-- Link to the GitHub issue if there is one -->

## Checklist
- [ ] Code compiles without errors
- [ ] I tested this locally
- [ ] I didn't break anything that was working before
- [ ] I added/updated tests if needed
```

**Rules:**
- At least **1 approval** required before merging
- The author does not merge their own PR — someone else merges it
- Resolve all review comments before merging
- Keep PRs small. If it's getting large, split it into two.
- Merge into `dev`, not into `main`

---

## Code Review

Code review is how we learn from each other. Be direct, be kind.

**As a reviewer:**
- Review within 24 hours of the PR being opened
- Comment on the code, not the person ("this function could be simplified" not "you wrote this wrong")
- Use prefixes to signal intent:
  - `nit:` — minor style thing, take it or leave it
  - `question:` — I don't understand, explain this
  - `suggestion:` — consider doing it this way
  - `blocker:` — this must change before merging
- Approve only when you'd be comfortable shipping it

**As the author:**
- Respond to every comment, even if just "done" or "disagree, because..."
- Don't take it personally — we're all learning
- If you disagree, explain why. The reviewer might change their mind.

---

## Go Code Style

Follow the standard Go conventions. Run `gofmt` before every commit.

**Package naming:** short, lowercase, no underscores
```go
package auth     // good
package userAuth // bad
```

**Error handling:** always handle errors, never ignore them
```go
user, err := repo.FindByEmail(email)
if err != nil {
    return nil, fmt.Errorf("finding user: %w", err)
}
```

**Function naming:** clear and descriptive
```go
func CreateUser(...)      // good
func DoStuff(...)         // bad
```

**Structs:** group related fields, exported fields first
```go
type User struct {
    ID        uuid.UUID
    Email     string
    CreatedAt time.Time
    password  string // unexported
}
```

**No magic numbers:** use named constants
```go
const MaxSubmissionSize = 64 * 1024 // 64KB
```

**File structure per package:**
```
internal/auth/
├── handler.go     # HTTP handlers
├── service.go     # Business logic
├── repository.go  # Database queries
└── model.go       # Types and structs
```

---

## Project Structure

```
quackjudge/
├── cmd/
│   ├── api/            # go run ./cmd/api
│   └── worker/         # go run ./cmd/worker
├── internal/
│   ├── auth/
│   ├── contest/
│   ├── judge/
│   ├── problem/
│   ├── submission/
│   └── user/
├── pkg/
│   ├── database/
│   ├── redis/
│   └── websocket/
├── migrations/
├── docker/
│   ├── cpp/
│   ├── python/
│   └── java/
├── frontend/
├── docker-compose.yml
├── .env.example
├── CONTRIBUTING.md
└── README.md
```

---

## Environment Variables

Never commit `.env` files. Always update `.env.example` when adding a new variable.

```bash
# .env.example
DATABASE_URL=postgres://user:password@localhost:5432/quackjudge
REDIS_URL=redis://localhost:6379
JWT_SECRET=your-secret-here
JWT_EXPIRY=15m
JUDGE_TIMEOUT_SECONDS=5
JUDGE_MEMORY_LIMIT_MB=256
PORT=8080
```

---

## Database Migrations

We use `golang-migrate`. Never edit a migration file after it has been committed.

```bash
# Create a new migration
migrate create -ext sql -dir migrations -seq add_contests_table

# Run migrations
migrate -path migrations -database $DATABASE_URL up

# Rollback one step
migrate -path migrations -database $DATABASE_URL down 1
```

**Rules:**
- One migration per logical change
- Always write the `down` migration
- Migration filenames are sequential: `000001_create_users.up.sql`
- Test the down migration locally before opening a PR

---

## Running Locally

```bash
# Start infrastructure
docker compose up -d postgres redis

# Run API server
go run ./cmd/api

# Run judge worker (separate terminal)
go run ./cmd/worker

# Run frontend (separate terminal)
cd frontend && npm run dev

# Run all tests
go test ./...

# Format code
gofmt -w .
```

---

## Issues & Task Tracking

We use GitHub Issues to track work. Every branch should have a corresponding issue.

**Issue title format:**
```
[phase] Short description of the task
```

**Examples:**
```
[phase1] Implement JWT authentication middleware
[phase3] Create Docker sandbox for Python submissions
[phase4] Add real-time scoreboard via WebSocket
```

**Labels we use:**

| Label | Meaning |
|---|---|
| `backend` | Go API work |
| `frontend` | Next.js work |
| `judge` | Judge worker / Docker |
| `database` | Migrations, queries |
| `bug` | Something broken |
| `good first issue` | Easy entry point |

---

## Communication

- Daily async update in the group chat: what you did, what you'll do, any blockers
- If you're blocked for more than 2 hours, ask for help — don't suffer alone
- Pair programming is encouraged, especially in Phase 3
- Weekly sync call (even if short) to review PRs and plan the next week

---

## The Golden Rules

1. If it's not on `dev` or `main`, it doesn't exist — commit and push daily
2. Small PRs get reviewed fast. Large PRs sit forever.
3. If you broke something, say so immediately — we fix it together
4. Read the code of your teammates — that's how you learn the whole system
5. The duck judges your code. Make it proud. 🦆
