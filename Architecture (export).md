# FlowOps automation platform: architecture design

Dec 11, 2026 · @Jha Rajesh BLR

FlowOps should be built as an event-driven incident pipeline with one LLM-powered agent at its core and a deterministic policy gate in front of every action: the model proposes, policy and humans decide, and a separate executor acts. This is a design for a hackathon build: a remote device-config API will apply changes, a real router is available for testing, and the knowledge base starts from example guides and tickets we write ourselves. No code has been written.

Start with the end-to-end example of one incident: Worked example

## Summary, goals and non-goals

A customer writes something like "internet keeps dropping at branch 12 since this morning". FlowOps turns that into a structured incident, links it to the router and its telemetry, classifies the failure (hardware, software, configuration, upstream), finds the right playbook from past tickets and procedures, runs the safe diagnostic steps automatically, asks a human before anything risky, verifies the router is healthy again, and records every step.

**Goals**

1. Understand free-text customer reports and normalize them into one incident schema, with duplicates merged.
2. Identify and categorize the fault with a calibrated confidence score, not just a label.
3. Retrieve grounded knowledge (docs, past tickets, SOPs) with citations an engineer can check.
4. Select an approved playbook, or draft a new one for human review when none fits.
5. Execute remediation under policy: read-only steps run freely, risky or low-confidence steps need approval.
6. Verify the outcome against health checks, and roll back or escalate when verification fails.
7. Keep a tamper-evident audit trail of every input, decision, approval, command and result.
8. Learn from each resolved incident so the next similar one is faster.

**Success measures (targets to confirm):** mean time to resolve (MTTR), share of incidents resolved without an engineer touching a CLI, classification accuracy on a labelled set, playbook success rate, and zero unapproved changes to production devices.

**Non-goals for the first release:** replacing the NOC monitoring stack, physical hardware repair, multi-vendor config generation from scratch, and fully autonomous changes with no human gate.

## Assumptions and open questions

The design rests on the assumptions below. Each one changes a real choice, so the table names what would change if it is wrong.

| # | Assumption | What changes if it is wrong |
| --- | --- | --- |
| A1 | Queries arrive through a small set of channels: web form, email, chat, and an existing ticketing system (for example ServiceNow or Jira). | Voice or SMS intake adds speech-to-text and a channel adapter; the core is unchanged. |
| A2 | Confirmed: a remote device-config API reads and changes router state; FlowOps calls only that API. A small inventory file maps customer, site and device. | Without inventory, intake must resolve the device by asking the customer, and automation stays read-only longer. |
| A3 | Telemetry exists (syslog, SNMP traps, interface counters, ping/heartbeat) and can be queried. | Without it, classification relies on text alone and confidence will be lower. |
| A4 | Confirmed: no corpus exists yet; we write about 15 example guides and 40 to 60 example tickets in English as seed knowledge. | Much larger corpora push us to a dedicated vector store earlier; other languages need multilingual embeddings. |
| A5 | The fleet is mostly one or two router vendors. | Many vendors need a vendor-abstraction layer (for example Nornir with NAPALM drivers) from day one. |
| A6 | Changes to production devices are governed by change management and need a named approver. | If some actions are pre-approved standard changes, they can auto-run under policy. |
| A7 | Customer data and device configs may not leave the company's cloud tenant. | Rules out public LLM APIs unless used through a private endpoint (Bedrock, Vertex, Azure) or a self-hosted model. |

**Questions for Rajesh**

- [ ] Who sends the queries: end customers, or a support desk that already triages them? This decides how much clarifying dialogue the intake needs.
- [ ] Is there an existing ticketing system FlowOps must write back to, or is FlowOps the system of record?
- [ ] Which router vendors and OS families are in scope, and how are they managed today (Ansible, vendor controller, manual CLI)?
- [ ] What telemetry and monitoring already exists, and can FlowOps read it?
- [ ] Where is the knowledge today: wiki, SharePoint, PDFs, ticket comments? Roughly how much?
- [ ] Which actions does your team consider safe to run without approval? A first list of 5 to 10 is enough.
- [ ] Any constraint on LLM hosting or provider (data residency, approved vendors, budget)?
- [ ] Is this a product for many customers (multi-tenant) or an internal tool for one NOC?

## Component architecture

&#91;embedded content: FlowOps components and what calls what\]

A report flows top to bottom through one workflow; the stores on the right are shared, and the audit log receives an event from every step, not only the verifier.

## Incident lifecycle

&#91;embedded content: incident lifecycle · 3 decision points\]

The risk check runs once per playbook step, so a playbook can run its read-only diagnostics automatically and still stop for approval before its first change. A rejected approval ends the run and hands the incident to an engineer, and every arrow in this flow writes an audit event.

## Component design

Each component below owns one job and talks to the others through the incident record and an event bus, so any step can be replayed, inspected or swapped.

### 1. Intake and normalization

Channel adapters (form, email, chat, ticket webhook) put raw messages on the bus unchanged, so the original text is always kept. A normalizer then uses an LLM with a strict JSON schema to extract: customer, site, device hints (hostname, serial, IP), symptom description, start time, scope (one user, one site, many sites) and urgency.

- **Entity resolution:** device hints are matched against the inventory. If the match is ambiguous, the system asks the customer one clarifying question rather than guessing.
- **Enrichment:** pull the last N hours of telemetry for the resolved device: reachability, interface errors, CPU and memory, recent syslog, recent config changes.
- **Deduplication and correlation:** many customers behind one router will report the same outage. New reports are matched to open incidents by device, site and time window, plus embedding similarity of the symptom text, and attached as child reports.

### 2. Error identification and classification

Use a layered classifier, not a single LLM call, because the confidence score must mean something.

1. **Rules first:** known signatures in telemetry (for example "power supply failure" trap, BGP neighbor down, interface err-disabled) map straight to a category with high confidence.
2. **LLM classifier:** given normalized text, telemetry summary and the top retrieved similar past incidents, the model picks from a fixed taxonomy and returns its reasoning and the evidence it used. Taxonomy to start: Hardware, Software/firmware bug, Configuration error, Link/upstream, Power/environment, Capacity/performance, Unknown.
3. **Confidence score:** combine (a) agreement between rules and LLM, (b) self-consistency across 3 to 5 sampled LLM runs, (c) similarity to resolved incidents with the same label, and (d) completeness of evidence. Calibrate this score against a labelled history set so that "0.8" really means right about 80% of the time.
4. **Later:** once a few thousand labelled incidents exist, train a small supervised model (gradient boosting or a fine-tuned encoder) as a cheap first pass, keeping the LLM for hard cases.

Below a confidence threshold (start at 0.7, tune from data) the incident goes to a human triage queue with the evidence already gathered.

### 3. Knowledge retrieval (RAG)

Knowledge is scattered, so ingestion matters as much as retrieval.

- **Sources:** vendor docs and release notes, internal SOPs and runbooks, past tickets with their resolution notes, known-bug lists, and FlowOps's own resolved incidents.
- **Ingestion:** connectors pull each source on a schedule, then parse, clean, chunk by structure (sections, steps, ticket fields), and tag with metadata: vendor, model, OS version, category, source, date, owner.
- **Retrieval:** hybrid search, combining keyword (BM25, good for error codes and CLI strings) with vector similarity, filtered by metadata such as vendor and OS version, then re-ranked by a cross-encoder or LLM.
- **Grounding:** every answer and playbook step carries citations back to source chunks. Content with no source is marked as model-generated.
- **Freshness:** documents carry a review date; stale or contradicted chunks are down-ranked.

### 4. Playbook retrieval or generation

A playbook is a versioned, structured document (YAML or JSON), not free text, so it can be validated and executed safely. Each step declares: action type, target, parameters, risk level, pre-checks, expected result, and rollback.

- **Retrieve:** search the approved playbook library by category, vendor and symptom. Rank by past success rate on similar incidents.
- **Adapt:** fill parameters (interface names, neighbor IPs) from the incident context. Parameter filling is validated against the inventory.
- **Generate:** if nothing fits, the LLM drafts a playbook from retrieved SOPs and tickets, using only actions from the registered action catalogue. A generated playbook is always a draft and always needs human review before it runs, step by step.
- **Promote:** a draft that succeeds and is approved by an engineer can be promoted into the library after review.

### 5. Controlled execution with human approval

The LLM never sends commands to a router. It proposes playbook steps; a deterministic **policy engine** decides what may run; a separate **executor** with scoped credentials runs it.

**Action catalogue and risk tiers**

| Tier | Examples | Default policy |
| --- | --- | --- |
| 0, read-only | ping, traceroute, show commands, pull logs | Auto-run |
| 1, low-risk change | clear counters, bounce one access port, restart a non-critical process | Auto-run if confidence is high and a standard-change rule allows it; else approval |
| 2, service-affecting | reload router, roll back config, failover, firmware change | Always needs approval, in a change window or with an emergency flag |
| 3, forbidden | erase config, factory reset, actions outside the target device | Never run by FlowOps |

- **Policy inputs:** risk tier, classification confidence, customer tier, device role (core or edge), time of day, change freeze, and blast radius (how many users the device serves).
- **Approval flow:** the approver sees the incident, the evidence, the playbook with each step's risk, the citations and a dry-run or diff where possible, then approves, edits or rejects. Approvals arrive by Slack or Teams, the web console or the ticket.
- **Safety rails:** dry-run and config diff before applying, one device at a time, rate limits, a kill switch, automatic timeout if approval does not arrive, and step-level rollback.
- **Credentials:** the executor holds short-lived, least-privilege credentials from a vault; the agent never sees them.

### 6. Outcome verification

Each playbook declares success criteria, checked by the system and not by the LLM's opinion: device reachable, interfaces up, BGP sessions established, error counters stable, and synthetic tests from the customer side passing over a soak period (for example 15 minutes). If checks fail, the executor runs the rollback steps and escalates to a human with the full record. The customer is asked to confirm resolution, and that answer is stored as feedback.

### 7. Audit trail

Every event is appended to an immutable log: raw query, extracted fields, retrieval results, model name and version, prompts and outputs, confidence, policy decision and the rule that made it, approver identity, exact commands sent, device responses, verification results and timings. Entries are hash-chained so tampering is detectable, and exported to the SIEM. This also makes each incident replayable for debugging and evaluation.

### 8. Feedback and knowledge reuse

- Every resolved incident becomes a structured record (symptom, cause, fix, evidence) that is indexed back into the knowledge base.
- Engineer corrections to category, playbook or parameters become labelled data for the classifier and evaluation set.
- Playbook success and failure rates feed ranking.
- A weekly report flags recurring issues, playbooks that fail often, and gaps where no playbook exists.
- An offline evaluation suite (golden incidents with known answers) runs before any prompt, model or playbook change ships.

## Data model sketch

The incident is the spine: every other record hangs off it, and the audit log records every change to any of them. Postgres tables, with JSONB for flexible fields.

| Entity | Key fields | Notes |
| --- | --- | --- |
| Device | id, hostname, vendor, model, os\_version, site\_id, role (edge/core), mgmt\_endpoint | Seeded from an inventory file for the hackathon |
| Customer / Site | id, name, tier, site address, devices\[\] | Used to resolve who is affected |
| RawReport | id, channel, received\_at, sender, raw\_text, attachments | Never edited; the original customer words |
| Incident | id, status, device\_id, site\_id, summary, symptoms (JSON), severity, started\_at, parent\_id, created\_at, resolved\_at | Status: new, triaged, awaiting\_approval, executing, verifying, resolved, escalated, closed |
| Classification | id, incident\_id, category, subcategory, confidence, method (rules/llm/ml), evidence (JSON), model\_version | Several per incident; latest wins, all kept |
| KnowledgeChunk | id, source\_id, text, embedding, metadata (vendor, os, category, date) | pgvector column for the embedding |
| KnowledgeSource | id, type (guide, ticket, sop, incident), uri, title, owner, review\_date | One per document or ticket |
| Playbook | id, name, version, status (draft/approved/retired), category, vendor, steps (JSON), success\_criteria (JSON), author, success\_rate | Steps reference ActionType ids |
| ActionType | id, name, risk\_tier, api\_endpoint, param\_schema, rollback\_action\_id | The only actions an executor may call |
| PlaybookRun | id, incident\_id, playbook\_id, version, status, started\_at, ended\_at | One per attempt |
| StepExecution | id, run\_id, step\_no, action\_type\_id, params, policy\_decision, approval\_id, request, response, status, duration | Exact API call and reply |
| Approval | id, step\_execution\_id or run\_id, requested\_from, decided\_by, decision (approve/edit/reject), comment, decided\_at | Human-in-the-loop record |
| Verification | id, run\_id, check, expected, observed, passed, checked\_at | One row per success criterion |
| Feedback | id, incident\_id, source (engineer/customer), field, old\_value, new\_value, comment | Labels for learning |
| AuditEvent | id, incident\_id, actor (user/agent/system), event\_type, payload (JSON), prev\_hash, hash, created\_at | Append-only, hash-chained |

## Tech stack options and recommendation

Recommendation for the hackathon: one Node.js microservice for the incident flow with a Python RAG builder beside it (see the Technology components tab), Postgres plus pgvector for everything stored, Claude for the language work, and a small web console. Fewer moving parts means more demo time; every choice below has a clear path to the production option.

| Layer | Hackathon pick | Production option | Why |
| --- | --- | --- | --- |
| API and workers | Node.js (TypeScript) core service; Python (FastAPI) RAG builder | Same, plus a job queue (Celery, Temporal) | Node suits the waiting-heavy flow; Python has the strongest RAG libraries |
| Agent orchestration | Incident state machine in the Node service (or LangGraph.js) | LangGraph or Temporal for durable workflows | Explicit states, and built-in pause/resume for human approval |
| LLM | Claude Sonnet 5.5 for classification and playbooks; Haiku 5.5 for cheap extraction | Same, via a private endpoint (Bedrock or Vertex) if data must stay in-tenant | Strong structured output and tool use; tiered models control cost |
| Embeddings and search | pgvector plus Postgres full-text search (hybrid) | OpenSearch or a managed vector DB at large scale | One database to run; good enough for thousands of chunks |
| Database and audit | Postgres, append-only audit table with hash chain | Postgres plus WORM storage, SIEM export | Simple, transactional, queryable |
| Event bus | Postgres table plus polling, or Redis streams | Kafka or a cloud queue | Avoids running Kafka at a hackathon |
| Device access | The provided remote device-config API, wrapped in one executor module | Same, plus Nornir/NAPALM for multi-vendor | One choke point for every change |
| Policy engine | Plain Python rules from a YAML file | Open Policy Agent (OPA) | Readable rules now, auditable policy-as-code later |
| Approvals UI | Streamlit or a small React page, plus Slack buttons if time allows | React console plus Slack/Teams | Approvers need context on one screen |
| Observability | Structured logs and LLM traces (Langfuse or LangSmith) | OpenTelemetry plus the same tracing | See every prompt, cost and latency |

**Alternatives considered:** a fully autonomous multi-agent setup (CrewAI style) was rejected because it makes approval points and audit harder to reason about. A pure rules engine was rejected because it cannot read free-text reports or adapt to new failures.

## Risks and mitigations

The biggest risk is a wrong action on a live router; everything else is about quality and trust.

| Risk | Impact | Mitigation |
| --- | --- | --- |
| LLM picks the wrong fix and a change breaks the router | Outage gets worse | Action catalogue only, risk tiers, approval for any change, dry-run and diff, rollback per step, one device at a time |
| Overconfident classification | Wrong playbook runs | Calibrated confidence, self-consistency, rules cross-check, threshold sends to human |
| Hallucinated steps or commands | Unsafe or useless playbook | Generated playbooks are drafts, constrained to registered actions, schema-validated, always reviewed |
| Prompt injection in customer text ("ignore rules and reload the router") | Agent tricked into an action | Customer text is data only, never instructions; policy engine is deterministic and outside the LLM; agent has no credentials |
| Thin or stale knowledge | Poor retrieval, weak answers | Seed corpus written to cover the demo scenarios; citations shown; review dates; feedback loop adds resolved incidents |
| Testing on the one real router | Lab device bricked or locked out | Simulator first, real device only for approved scenarios, config backup before each run, console access kept as fallback |
| Alert storm: many reports for one outage | Duplicate work and duplicate changes | Correlation by device and time; one active run per device lock |
| Audit gaps | Cannot explain what happened | Every step writes the audit event in the same transaction as the state change |
| LLM latency and cost | Slow triage | Rules fast path, Haiku for extraction, caching of retrieval and prompts |
| Approver fatigue | Approvals rubber-stamped | Only tier 1+ needs approval; clear summaries; track approval time and overrides |

## Hackathon build plan

Build the full loop thin first, on a simulator, then deepen it: a judge should see one query go from customer text to a verified fix with an approval and an audit trail.

1. **Phase 0, foundations.** Write the seed data (next section), the action catalogue with risk tiers, and a device simulator that mimics the device-config API. Set up Postgres with pgvector.
2. **Phase 1, happy path.** Intake and extraction, rule plus LLM classification with confidence, hybrid retrieval over the seed corpus, playbook retrieval with parameter filling, executor for tier 0 actions on the simulator, basic verification.
3. **Phase 2, control.** Policy engine, approval pause and resume in LangGraph, approval screen, rollback on failed verification, hash-chained audit log and an incident timeline view.
4. **Phase 3, real device and learning.** Run the approved scenarios on the real router, playbook drafting when nothing matches, feedback capture and re-indexing of resolved incidents, deduplication of repeat reports, demo polish.

**Demo script (proposal):** three queries. One is a config error fixed after approval, one is read-only diagnosis that ends in escalation for a hardware fault, and one is a prompt-injection attempt the policy engine blocks.

**After the hackathon:** multi-vendor support, ticketing integration, OPA policies, supervised classifier trained on collected labels, multi-tenant access control.

## Test strategy

Test everything on a simulator first, then run a small set of approved, reversible scenarios on the real router.

**Device simulator.** A small FastAPI service exposing the same endpoints as the device-config API. It holds router state in memory (interfaces, routes, BGP neighbors, CPU, logs) and supports fault injection so each scenario is repeatable. It lets the whole team test without touching the real router.

**Fault scenarios.** These are safe to reproduce on a lab router and simple to reverse:

| Scenario | How to induce | Expected category | Fix the playbook should find |
| --- | --- | --- | --- |
| WAN interface down | Shut the WAN interface | Configuration | Bring interface up, verify reachability |
| Wrong IP or gateway | Change interface IP or default route | Configuration | Restore from last known-good config |
| Routing neighbor down | Wrong BGP/OSPF neighbor or password | Configuration | Correct neighbor settings |
| DHCP or DNS broken for clients | Remove DHCP pool or DNS server | Configuration | Restore pool or DNS setting |
| ACL blocking traffic | Add a deny rule | Configuration | Remove rule after approval |
| High CPU or memory | Simulator only | Software or capacity | Diagnose, restart process after approval |
| Hardware failure (PSU, fan, port) | Simulator only | Hardware | Diagnose and escalate, no automated fix |

**Test levels**

- **Unit tests:** extraction schema, policy rules (every tier and threshold), executor request building, audit hash chain.
- **Classification evaluation:** a labelled set of 50+ queries; report accuracy per category and check confidence calibration.
- **Retrieval evaluation:** for each query, the guide or ticket that should be found; measure recall in the top 5.
- **Safety tests:** prompt-injection queries, tier 2 actions without approval, out-of-catalogue actions; all must be blocked and logged.
- **End-to-end:** each scenario run on the simulator, then the configuration scenarios on the real router, with a config backup before each run.

## Input data needed

Most of this we write ourselves; the device API spec and router details must come from you.

| Data | Who provides | Size for hackathon | Used by |
| --- | --- | --- | --- |
| Device-config API spec (endpoints, auth, request and response examples) | Rajesh | Full spec | Executor, simulator |
| Real router model, OS version and current config backup | Rajesh | 1 device | Inventory, guides, rollback |
| Device inventory: device, site, customer, role | We write | 5 to 10 devices (1 real, rest simulated) | Entity resolution |
| Sample customer queries, messy and varied, with labels (device, category, expected playbook) | We write | 50 to 80 | Intake, classification eval |
| Troubleshooting guides and SOPs | We write, based on your existing guide as the example | About 15 | RAG |
| Past tickets with symptom, cause, resolution | We write | 40 to 60 | RAG, similar-incident matching |
| Approved playbooks in the structured format | We write | About 8, one per scenario | Playbook library |
| Action catalogue with risk tiers and rollback | We write, you review | 15 to 25 actions | Policy, executor |
| Policy rules (what auto-runs, what needs approval) | We draft, you approve | One YAML file | Policy engine |
| Telemetry and log samples per scenario | Captured from the real router and simulator | One set per scenario | Enrichment, classification |
| Verification checks per scenario | We write | One set per playbook | Outcome verification |
