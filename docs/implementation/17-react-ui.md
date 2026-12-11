# Step 17: React UI

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

A simple web console in `apps/ui/` so a person (and the hackathon judges) can send a customer message, watch the incident move through its states live, approve or reject, and inspect the audit trail. Clarity over polish.

## Before you start

- Steps 08 to 16 done. Core API running on 8000 (enable CORS for `http://localhost:5173` in the core).

## Tasks

1. Vite + React + TypeScript. Plain CSS or a light library (for example Pico.css). React Router with 4 pages. Poll the API every 2 seconds (no websockets needed).
2. **Customer chat** (`/chat`): sender email field (default `priya.store12@acmeretail.example`), message box prefilled with Q1, Send button, and the thread of messages FlowOps sent back (clarifying question, downtime notice, resolution message).
3. **Incidents** (`/incidents`): table with id, device, status (coloured badge), category, confidence, age. Click opens detail.
4. **Incident detail** (`/incidents/:id`):
   - state stepper showing the 10 main states, side state highlighted when used
   - extracted fields, evidence before and after (side by side), classification with confidence bar and ruled-out list
   - retrieved knowledge with scores and citations (expand to read chunk text)
   - playbook steps with policy decision, status, request and response
   - verification table
   - audit timeline (newest last) with actor, event, time; a "Verify chain" button calling `/api/audit/verify`
5. **Approvals** (`/approvals`): open requests as cards showing diagnosis, impact, safety, sources and evidence, with one button per offered option, an approver name field (remembered in localStorage) and a comment box. Show a countdown to expiry.
6. **Simulator panel** (dev only, `/sim`): choose scenario per device, reset, and view `/sim/calls`. This makes demos and test cases easy to drive by hand.
7. Add `make dev-ui`.

## Checkpoint

- [ ] `make dev-ui` serves on 5173.
- [ ] From `/chat`, sending Q1 creates an incident that appears in `/incidents` and moves through states without refreshing.
- [ ] The approval card appears in `/approvals`; clicking "Approve now" continues the run; the customer thread shows the downtime notice and later the resolution message.
- [ ] The detail page shows evidence before (memory 91%) and after (under 70%), and the audit timeline with a passing chain check.
- [ ] Rejecting from the UI ends the incident in `escalated`.

## Commit

`feat(ui): react console for chat, incidents, approvals, audit, simulator (step 17)`
