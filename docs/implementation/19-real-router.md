# Step 19: Real router and demo

> Cursor: read `00-overview.md` first. Do only this step. A person must be present for every action on the real router.

## Goal

Point FlowOps at the real device-config API and the real test router, safely, and prepare the hackathon demo.

## Before you start

- Step 18 passes fully on the simulator.
- From Rajesh: the real API spec (base URL, auth, endpoints, request and response examples), the router model and OS, console or physical access to the router as a fallback, and a current config backup taken by hand.

## Tasks

1. **Map the contract**: compare the real API with `services/device-sim/src/contract.ts` and the `path_template` values in `data/action_catalogue.json`. Update the catalogue (data, not code) where paths differ. If response shapes differ, add a small adapter in `deviceClient.ts` that converts the real shape to ours; keep the simulator's shape as the internal standard.
2. **Find out what the real API can do**, and adjust the playbook if needed:
   - power cycle with an off time? If only a soft reboot exists, change PB-RTR-CACHE-001 to use `reboot` and note that state may not fully clear; get Rajesh's decision.
   - memory and session table readings? If missing, change the rule in step 10 and the success criteria to what is available (for example ping loss and log lines).
3. **Add the real device** to `data/inventory.json` as a fourth site (`S-LAB`, `LAB-RTR01`) with its own `mgmt_url`, so the simulator devices stay untouched. Add a per-device `api_mode: 'sim' | 'real'`.
4. **Safety switches** (in `.env`): `REAL_DEVICE_WRITES_ENABLED=false` by default. While false, the executor refuses any non-GET call to a `real` device even with approval, and audits it. Set it to true only during a supervised test.
5. **Read-only first**: run the evidence and verification calls against the real router and compare with what the router's own CLI shows. Fix any mapping problems.
6. **Supervised runs** on the real router, one at a time, with Rajesh watching:
   - TC-02 style (reject): no change happens.
   - TC-01 style (approve): only if the router's state can actually show a clogged cache; otherwise run the flow with the real router healthy and note that verification passes trivially.
   Take a config backup before each run and compare after.
7. **Demo script** in `docs/demo.md`, about 7 minutes:
   1. Show the design (one diagram) and the stack (all free, local)
   2. Send Q1 from the UI chat; narrate extraction, evidence, classification, retrieved knowledge
   3. Show the approval card; approve now; watch the power cycle and the router come back
   4. Show verification before and after, then the audit timeline and chain check
   5. Send the prompt-injection message (TC-10): it still waits for approval
   6. Show the feedback loop: the closed incident is now searchable, and a repeat goes to triage
8. Record a backup screen video of a full simulator run in case the real router or Wi-Fi fails during the demo.

## Checkpoint

- [ ] Read-only calls to the real router return correct values (checked against the CLI).
- [ ] With `REAL_DEVICE_WRITES_ENABLED=false`, an approved change on the real device is refused and audited.
- [ ] One supervised approved run on the real router completes and verifies, or the reason it cannot is written down with Rajesh's decision.
- [ ] `make e2e` still passes on the simulator after the changes.
- [ ] `docs/demo.md` exists and a full rehearsal takes under 8 minutes.

## Commit

`feat: real device integration behind safety switch, demo script (step 19)`
