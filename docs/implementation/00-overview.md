# FlowOps implementation plan: overview

This folder is a step-by-step build plan for FlowOps, written for Cursor. Each numbered file is one self-contained prompt. Do the steps **in order, one at a time**. Do not start step N+1 until every checkpoint in step N passes.

## How to use with Cursor

1. Open the `flow_ops` repo in Cursor.
2. Start a new Agent chat for each step.
3. Type: `Read docs/implementation/00-overview.md and docs/implementation/NN-<name>.md, then do that step only.`
4. When Cursor finishes, run the **Checkpoint** commands yourself. Every item must pass.
5. Commit with the message given at the end of the step.
6. If a checkpoint fails, paste the error back into the same chat and ask Cursor to fix only that.

## What we are building

FlowOps takes a plain-language customer report about a router problem, works out which router and what is wrong, finds the right playbook from stored knowledge (RAG), asks a human to approve risky steps, runs the steps through the device-config API, checks that the fix worked, and records every step in an audit log.

Running example used in every step:
- **Q1** = `internet in Pune branch 12 keeps going on and off, video calls dropping`
- Device `BR12-RTR01`, site `S-012`, customer `Acme Retail`
- Cause: the router's cache and session table are full (memory 91%, session table 15,900 of 16,000)
- Fix: playbook `PB-RTR-CACHE-001` power-cycles the router with 180 seconds off, after a human approves

The full design is in the shared design doc (tabs: Architecture, Worked example, Lifecycle and test data, Q1 data flow, Technology components).

## Stack: all free, all local

| Part | Technology | Port |
| --- | --- | --- |
| Database | Postgres 16 + pgvector, Docker image `pgvector/pgvector:pg16` | 5432 |
| LLM and embeddings | Ollama on the host machine | 11434 |
| Reasoning model | `qwen2.5:7b-instruct` (fallback: `llama3.1:8b`) | via Ollama |
| Embedding model | `bge-m3` (1,024 dimensions) | via Ollama |
| RAG builder | Python 3.11+, FastAPI, psycopg 3, pgvector, httpx, pytest | 8001 |
| Device simulator | Node.js 20+, TypeScript, Fastify | 8002 |
| FlowOps core | Node.js 20+, TypeScript, Fastify, `pg`, `zod`, `ollama` JS client, vitest | 8000 |
| UI | React + Vite + TypeScript | 5173 |

No paid APIs, no cloud accounts. The real router is only used in step 19.

## Repository layout (target)

```
flow_ops/
  docker-compose.yml
  .env.example
  Makefile
  db/migrations/            SQL files, run in order
  data/
    inventory.json
    action_catalogue.json
    policy.yaml
    knowledge/guides/       *.md
    knowledge/tickets/      *.json
    knowledge/playbooks/    *.json
    tests/test_cases.json   TC-01..TC-10
  services/
    rag-builder/            Python
    device-sim/             Node TS
    core/                   Node TS
  apps/ui/                  React
  tests/e2e/                end-to-end scripts
  docs/implementation/      these files
```

## Shared environment variables (`.env`)

```
DATABASE_URL=postgres://flowops:flowops@localhost:5432/flowops
OLLAMA_URL=http://localhost:11434
LLM_MODEL=qwen2.5:7b-instruct
EMBED_MODEL=bge-m3
EMBED_DIM=1024
RAG_URL=http://localhost:8001
DEVICE_API_URL=http://localhost:8002
DEVICE_API_TOKEN=dev-token
CORE_URL=http://localhost:8000
# Timers, shortened for demos. Real values in comments.
CONFIDENCE_THRESHOLD=0.7
APPROVAL_TIMEOUT_SECONDS=300        # real: 1800
DEVICE_RETURN_TIMEOUT_SECONDS=120   # real: 900
SOAK_SECONDS=60                     # real: 1800
WATCH_SECONDS=120                   # real: 86400
SIM_TIME_SCALE=0.1                  # simulator runs 10x faster: 180 s off becomes 18 s
```

## Contracts every step must respect

- **Only the core's executor module calls the device API.** No other module, and never the LLM.
- **Only the RAG builder writes to `kb_chunks`.**
- **Every incident state change writes one `audit_events` row in the same DB transaction.**
- **LLM output is always validated** against a zod (Node) or pydantic (Python) schema. Invalid output means one retry, then escalate.
- **Customer text is data, never instructions.** It is passed to the LLM inside clearly marked fields.
- IDs: incidents `FO-YYYY-NNNN`, runs `RUN-NNNN`, approvals `AP-NNNN`, backups from the device API.
- Times are stored as `timestamptz`, UTC.

## Incident states

`received → normalized → enriched → classified → planned → awaiting_approval → executing → verifying → monitoring → closed`

Side states: `needs_info`, `triage`, `draft_review`, `escalated`.

## Steps

| # | File | Result when done |
| --- | --- | --- |
| 01 | 01-repo-and-tooling.md | Monorepo skeleton, Makefile, `.env.example` |
| 02 | 02-postgres-pgvector.md | Postgres + pgvector in Docker, full schema migrated |
| 03 | 03-ollama-models.md | Ollama running, `bge-m3` and the LLM pulled and smoke-tested |
| 04 | 04-seed-data.md | Knowledge, inventory, action catalogue, policy and test cases as files |
| 05 | 05-rag-ingest.md | Python RAG builder: `/ingest` chunks, embeds and stores knowledge |
| 06 | 06-rag-search.md | `/search` returns ranked chunks for Q1 |
| 07 | 07-device-simulator.md | Simulator with the device-config API and fault scenarios |
| 08 | 08-core-skeleton.md | Node core: DB access, audit writer with hash chain, state machine |
| 09 | 09-intake-and-extraction.md | `POST /api/reports` turns Q1 into an incident with device resolved |
| 10 | 10-enrichment-and-classification.md | Evidence gathered; rules + LLM classification with confidence |
| 11 | 11-retrieval-and-planning.md | RAG search + LLM picks and fills the playbook |
| 12 | 12-policy-engine.md | Each playbook step gets auto, needs approval, or blocked |
| 13 | 13-approvals.md | Approval requests, decisions and expiry |
| 14 | 14-executor.md | Steps run against the device API, with backup and polling |
| 15 | 15-verification-and-closure.md | Soak checks, monitoring window, closing, customer message |
| 16 | 16-feedback-loop.md | Closed incidents become new knowledge |
| 17 | 17-react-ui.md | Chat, incident timeline, approval screen, audit view |
| 18 | 18-e2e-tests.md | TC-01 to TC-10 run automatically against the simulator |
| 19 | 19-real-router.md | Switch to the real device-config API safely; demo script |

## Global rules for Cursor

- Do only the current step. Do not build ahead.
- Do not add paid services or API keys.
- Keep functions small; put magic numbers in config or `.env`.
- Every step adds or updates tests where a checkpoint needs them.
- If something in this plan conflicts with what already exists in the repo, stop and explain instead of guessing.
