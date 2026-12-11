# Technology components

FlowOps runs as four things you deploy: a React UI, one Node.js microservice that owns the incident flow, a Python RAG builder that owns knowledge, and Postgres with pgvector. It also depends on three outside services: Claude, an embedding model and the device-config API. The numbers on the arrows match the call table below, which uses Q1 as the example.

&#91;embedded content: technology components · 8 numbered calls\]

The Node service is the only component that talks to the router, and the Python service is the only one that writes vectors. That split keeps the risky part and the knowledge part apart.

## What each box is responsible for

| Box | Technology | Owns | Does not do |
| --- | --- | --- | --- |
| UI | React (Vite), served as a static site | Chat box for customer queries in the demo, incident list and timeline, approval screen with approve, edit or reject, audit view | No business rules; every action goes through the Node API |
| FlowOps core | Node.js with TypeScript (Express or Fastify) | Intake and dedup, incident state machine, calling Claude, calling RAG search, policy engine, executor, verifier, audit writer, timers (approval expiry, soak, 24 h watch) | No embeddings or chunking; never stores vectors |
| RAG builder | Python (FastAPI) | Ingest: read files, clean, chunk, call the embedding model, write kb\_chunks. Search: embed the query, filtered vector plus keyword search, rerank, return top chunks | No incident logic; never calls the router |
| Postgres + pgvector | Postgres 16 with the pgvector extension | kb\_chunks with vectors; incidents, playbook runs, steps, approvals, verification, jobs; append-only audit log | Nothing runs here except storage and search |
| Claude LLM | Claude via the Anthropic API | Entity extraction from Q1; diagnosis with confidence; choosing and filling a playbook; drafting a playbook when none fits; customer message wording | Never receives device credentials; never sends commands |
| Embedding model | Voyage AI API, or bge-m3 run locally by the Python service | Turning chunk text and query text into vectors | Nothing else |
| Device-config API | Provided API for the real router; our own simulator with the same endpoints | Reading health, counters and logs; power cycle; config backup | Decisions; it only does what the executor asks |
| Knowledge files | A folder of guides, tickets and playbooks in Markdown or JSON | The seed knowledge you give us | Nothing; it is input to /ingest |

## The 8 calls, with Q1 data

| # | From and to | When | What it carries for Q1 |
| --- | --- | --- | --- |
| 1 | UI and Node core | Customer sends a message; engineer approves; anyone views the timeline | Sends Q1 text in; returns incident FO-2026-0317 and its live state. Later: approval AP-0410 "approve now" from Ravi |
| 2 | Node core and Claude | Extraction, then diagnosis | Out: Q1 plus schema; back: site S-012, device BR12-RTR01. Out: Q1, evidence, 3 chunks, playbook list; back: "cache clogged", 0.86, PB-RTR-CACHE-001 v2, off\_seconds 180 |
| 3 | Node core and device API | Evidence, backup, power cycle, polling, verification | Reads: memory 91%, session table 15,900/16,000, WAN0 0 errors. Change: power-cycle off 180 s, only after approval. Reads after: memory 37%, loss 0% |
| 4 | Node core and RAG builder | Search during diagnosis; ingest when an incident closes | /search with search text and filters, returns KB-0057#2 0.89, INC-1902 0.86, KB-0057#3 0.84. /ingest with the closing resolution note |
| 5 | Node core to Postgres | Every state change | Incident row, playbook run RUN-0921, step results, approval AP-0410, verification rows, one audit event per change |
| 6 | RAG builder and Postgres | Ingest writes; search reads | Writes 3 kb\_chunks rows for KB-0057. Reads top 5 nearest rows by cosine distance, with keyword rank |
| 7 | RAG builder and embedding model | Each chunk at ingest; each query at search | Chunk KB-0057#2 text out, 1,024 numbers back. Q1 search text out, 1,024 numbers back |
| 8 | Knowledge files to RAG builder | When you add or change a file | Guide KB-0057, ticket INC-1902, playbook PB-RTR-CACHE-001 |

## Choices behind the split

- **Why Node for the core:** your team's choice; it handles many waiting calls (API polling, approvals, timers) well, and the Anthropic SDK is available for TypeScript.
- **Why Python for RAG:** the chunking, embedding and reranking libraries are strongest in Python, and a local embedding model such as bge-m3 runs there.
- **Why one Postgres:** vectors, incidents and audit in one database means one thing to run at the hackathon, and audit events can be written in the same transaction as the state change.
- **No message queue for the hackathon:** a jobs table in Postgres is enough; a queue such as Redis or RabbitMQ can come later.
