# InsightStream — AI Analytics Assistant

InsightStream is a chat-based analytics assistant for a marketing team. Users ask
questions in natural language about products, audiences, campaigns, and performance
metrics, and get answers grounded in real data from a SQLite database — via
dynamically generated SQL (no hardcoded query templates) with safety guardrails.

## Architecture

```
┌─────────────┐        ┌──────────────────┐        ┌────────────────────┐
│  frontend    │  HTTP  │  backend          │  HTTP  │  ai                 │
│  Next.js     │ ─────▶ │  Express + TS     │ ─────▶ │  FastAPI + Groq     │
│  (port 3000) │        │  Clean Arch + DI  │        │  (port 8000)        │
│              │ ◀───── │  (port 4000)      │ ◀───── │  gpt-oss (prompting)│
└─────────────┘        └─────────┬─────────┘        └────────────────────┘
                                  │
                                  ▼
                          SQLite (read/write +
                          read-only connection)
```

- **frontend** — Next.js (App Router, TypeScript, Tailwind) chat UI, ported from the
  provided "InsightStream - Asisten Analitik" mockup.
- **backend** — Express + TypeScript, Clean Architecture with manual Dependency
  Injection (composition root, no DI framework). Owns the SQLite database, the
  conversation session store, and **all SQL safety guardrails**. The AI service is
  stateless and never touches the database directly.
- **ai** — Python FastAPI service. Pure prompt engineering + context management
  (no RAG, no fine-tuning) using models served by Groq (`openai/gpt-oss-120b` / `openai/gpt-oss-20b`) for:
  1. Intent classification (`data_query` / `general` / `clarification`)
  2. Natural-language → SQL generation
  3. Turning raw query results into a friendly Indonesian answer

## Repositories

Each service lives in its own repo; this repo (`insightream-infra`) holds the
Docker Compose setup and docs. Clone the services **inside** this repo's folder
(they are git-ignored here) so `docker-compose.yml` finds them:

```bash
git clone git@github.com:ryanprtma/insightream-infra.git insightstream
cd insightstream
git clone git@github.com:ryanprtma/insightstream-ai.git ai
git clone git@github.com:ryanprtma/insightstream-be.git backend
git clone git@github.com:ryanprtma/insightsream-fe.git  frontend
```

| Folder      | Repo                                                                 |
|-------------|----------------------------------------------------------------------|
| `ai/`       | [ryanprtma/insightstream-ai](https://github.com/ryanprtma/insightstream-ai) |
| `backend/`  | [ryanprtma/insightstream-be](https://github.com/ryanprtma/insightstream-be) |
| `frontend/` | [ryanprtma/insightsream-fe](https://github.com/ryanprtma/insightsream-fe)   |

Each service repo has its own CI (GitHub Actions) and deploys to a PaaS host — see
[DEPLOY.md](DEPLOY.md).

## Request flow

```
POST /api/chat { sessionId, message }
  -> ai:/classify-intent
  -> if data_query:
       ai:/generate-sql (with schema + history)
       backend validates SQL via SqlGuardrailValidator (whitelist tables/columns,
         block writes, enforce LIMIT, single-statement only)
       backend executes on a read-only SQLite connection
       ai:/format-answer (with results)
  -> else:
       ai:/format-answer (no results)
  -> conversation history is appended (compact summaries for data results)
  -> { intent, answer, data?, sql? }
```

## Quick start (local, no Docker)

Requires Node.js 20+, Python 3.12+, and a free [Groq API key](https://console.groq.com).

```bash
# 1. AI service
cd ai
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # set GROQ_API_KEY
uvicorn app.main:app --reload --port 8000

# 2. Backend
cd backend
npm install
cp .env.example .env
npm run db:migrate && npm run db:seed
npm run dev   # http://localhost:4000

# 3. Frontend
cd frontend
npm install
cp .env.example .env
npm run dev   # http://localhost:3000
```

## Quick start (Docker Compose)

```bash
GROQ_API_KEY=your_groq_api_key_here docker compose up --build
```

This builds and runs all three services on one network. The backend container runs
DB migration + seed automatically on startup, and persists the SQLite file in a
named volume (`backend-data`).

| Service  | URL                     |
|----------|-------------------------|
| Frontend | http://localhost:3000   |
| Backend  | http://localhost:4000   |
| AI       | http://localhost:8000   |

## Environment variables

| Service  | Variable               | Description                                  |
|----------|------------------------|-----------------------------------------------|
| ai       | `GROQ_API_KEY`         | Groq API key                                 |
| ai       | `GROQ_MODEL`           | Model for SQL generation & answer formatting |
| ai       | `GROQ_FAST_MODEL`      | Model for intent classification              |
| ai       | `PORT`                 | FastAPI port (default 8000)                  |
| backend  | `PORT`                 | Express port (default 4000)                  |
| backend  | `DATABASE_URL`         | Path to the SQLite file                      |
| backend  | `AI_SERVICE_URL`       | Base URL of the AI service                   |
| frontend | `NEXT_PUBLIC_BACKEND_URL` | Base URL of the backend API                |

## Testing

```bash
cd backend && npm test    # SQL guardrail + use case tests (Vitest)
cd ai && pytest           # intent service tests (mocked Groq client)
```

## What was implemented / simplified

- **Implemented**: chat API, dynamic NL→SQL with a strict, unit-tested guardrail
  (table/column whitelisting, write-statement blocking, single-statement enforcement,
  automatic `LIMIT` capping, read-only DB connection as defense-in-depth), intent
  classification, Indonesian answer formatting, conversation context management with
  compact history summaries, deterministic seed data, summary stats endpoint,
  streaming answers via SSE (`POST /api/chat/stream` — metadata first, then answer
  chunks flow Groq → AI service → backend → browser; non-streaming `POST /api/chat`
  remains available).
- **Simplified / not in scope** (reasonable for a take-home exercise):
  - Sessions are stored **in-memory** (per backend process, not persisted/shared
    across instances).
  - No authentication/authorization.
  - Schema/business-glossary context given to the LLM is static text, not retrieved
    dynamically (explicitly avoiding RAG per the requirements).
