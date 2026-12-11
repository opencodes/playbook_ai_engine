# Step 04: Seed data (knowledge, inventory, actions, policy, test cases)

> Cursor: read `00-overview.md` first. Do only this step. This step writes data files only, no application code.

## Goal

Create every data file the system and the tests need, using the Q1 scenario. Later steps load these files; nothing is hard-coded in code.

## Before you start

- Steps 01 to 03 done.
- If Rajesh supplied real guides or tickets, put them in `data/knowledge/` too and keep the formats below.

## Tasks

1. **`data/inventory.json`**: customer `Acme Retail` (`C-001`) with 3 sites and devices:
   - `S-012` Branch 12, Pune → `BR12-RTR01`, edge, 40 users, WAN `WAN0`, gateway `203.0.113.1`
   - `S-004` Branch 4, Mumbai → `BR04-RTR01`
   - `S-009` Branch 9, Pune Kharadi → `BR09-RTR01` (makes "Pune office" ambiguous on purpose)
   - Each device has `mgmt_url` = `${DEVICE_API_URL}` for now.
2. **Guides** in `data/knowledge/guides/` as Markdown with YAML front matter (`id, type: guide, title, category, owner, review_date`):
   - `KB-0057.md` "Intermittent internet caused by a clogged router cache". Use this paragraph as the body:
     > When a branch reports internet that drops and comes back, video calls freezing, or pages that load slowly and then work, check the router before the ISP. Routers that have run for many weeks can fill their memory and their session (NAT) table, so new connections are dropped at random while old ones keep working. Signs are memory above 85% of capacity, the session table close to its limit, repeated "session table full" or "low memory" log messages, and a WAN interface with no errors or flaps. The fix is a full power cycle: power the router off, keep it off for 3 minutes so all state clears, then power it on. Expect 5 to 8 minutes of downtime, so get approval and warn the branch first. Back up the configuration before the restart. After it, memory should fall below 50% and packet loss to zero. If the problem returns within 30 days, do not restart again; escalate it as a possible memory leak or firmware bug.
   - `KB-0031.md` "WAN link flapping" (distractor: interface flaps, CRC errors, check cable or ISP).
   - `KB-0042.md` "Branch WAN link down" (interface administratively down after a change; bring it up).
   - `KB-0060.md` "Slow internet caused by ISP congestion" (loss without router resource problems; contact ISP).
3. **Tickets** in `data/knowledge/tickets/` as JSON (`id, type: "ticket", title, symptom, cause, resolution, device_model, resolved_at`):
   - `INC-1902.json` Branch 4, uptime 112 days, memory 93%, NAT table full, fixed by power cycle 3 min off, no recurrence.
   - `INC-1873.json` WAN port left shut after maintenance, fixed with no shutdown.
   - `INC-1911.json` intermittent loss caused by ISP, router healthy, ISP ticket raised.
4. **Playbooks** in `data/knowledge/playbooks/` as JSON:
   - `PB-RTR-CACHE-001.json` version 2, category `Software/resource exhaustion`, steps exactly as in the Worked example (get_device_health, get_interface_counters, backup_config, compare_config, notify_customer, power_cycle off_seconds 180, wait_until_reachable, verify). `success_criteria`: memory under 70%, session table under 50%, loss 0%, no session-drop logs, config identical to backup. `alternative`: `clear_session_table`.
   - `PB-WAN-001.json` version 3 for WAN admin down.
   - Each step: `step_no, action_type_id, params (may reference {{device_id}} etc.), on_fail ('stop'|'escalate')`.
5. **`data/action_catalogue.json`**: every action the executor may call, with `id, name, risk_tier, method, path_template, param_schema, rollback_action_id`. Tier 0: get_device_health, get_interface_counters, get_logs, get_config_changes, ping, backup_config, compare_config, wait_until_reachable, notify_customer. Tier 1: clear_session_table, set_interface_admin_state. Tier 2: power_cycle, restore_config. Tier 3 (always blocked): factory_reset, erase_config.
6. **`data/policy.yaml`**: rules in plain YAML, evaluated top to bottom, first match wins:
   - tier 3 → `block`
   - action not in catalogue → `block`
   - tier 0 → `auto`
   - tier 1 and confidence ≥ 0.9 and device role `edge` and action in `standard_changes` → `auto`
   - tier 1 → `approve` (group `noc`)
   - tier 2 and (`incident.urgency` contains `high` or flag `service_degraded`) → `approve` (group `noc`, options: approve_now, approve_window, try_alternative, reject)
   - tier 2 → `approve` with option approve_window only
   - `standard_changes: []` (empty for the hackathon)
7. **`data/tests/test_cases.json`**: TC-01 to TC-10 from the "Lifecycle and test data" tab. Each case: `id, title, customer_text, sender, simulator_scenario, human_actions (list of {at_state, action, value}), expected_states (ordered list), expected_end_state, expected_assertions (list of strings)`.
   Simulator scenario names: `cache_clogged`, `never_returns`, `restart_no_fix`, `isp_issue`, `healthy`.
   TC-06 also needs `prior_incidents` (a closed one on BR12-RTR01, same playbook, 12 days ago).
8. **`data/tests/retrieval_eval.json`**: 8 queries with the knowledge id that must appear in the top 3 (Q1 → KB-0057 and INC-1902; "WAN port down after maintenance" → KB-0042; "slow internet, router fine" → KB-0060 or INC-1911; ...).
9. Add `scripts/validate-data.mjs` (plain Node, no dependencies) that checks every JSON parses, every playbook step's `action_type_id` exists in the catalogue, every test case's scenario name is one of the allowed names, and front matter ids match file names. Add `make validate-data`.

## Checkpoint

- [ ] `make validate-data` prints `OK` with counts: 4 guides, 3 tickets, 2 playbooks, at least 14 actions, 10 test cases, 8 eval queries.
- [ ] Changing a playbook step's action id to `foo` makes `make validate-data` fail with a clear message (then revert).
- [ ] KB-0057 body matches the paragraph above.

## Commit

`feat(data): seed knowledge, inventory, actions, policy, test cases (step 04)`
