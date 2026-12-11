# Worked example: one incident end to end

A branch office has internet that keeps dropping and coming back. The cause is the router's cache and session tables filling up after months of uptime, and the fix is to power the router off for a few minutes and bring it back. This page follows that one report through every FlowOps component, showing the data each one receives and passes on, until the incident is closed. All names, IDs and readings are sample data; the device-config API calls are placeholders until we see the real API spec.

## 0. Data that exists before the incident

We write all of this seed data ourselves for the hackathon.

**Device inventory (one record)**

```json
{
  "device_id": "BR12-RTR01",
  "customer": "Acme Retail",
  "site_id": "S-012",
  "site_name": "Branch 12, Pune",
  "role": "edge",
  "model": "test router (model TBD)",
  "wan_interface": "WAN0",
  "wan_gateway": "203.0.113.1",
  "users_served": 40,
  "power_control": "supported by device-config API (to confirm)"
}
```

**Troubleshooting guide KB-0057, "Intermittent internet: router cache full" (excerpt)**

> Symptoms: internet works, then drops for seconds or minutes, then works again; slow page loads; video calls freeze. Usually seen on routers with long uptime. Check memory use and cache or session table (NAT, ARP) usage. If memory is above 85% or the session table is near its limit, and the WAN link itself shows no errors, the cache is clogged. Fix: power the router off, keep it off for 3 minutes so all state clears, then power it on. Expect 5 to 8 minutes of downtime. If it recurs within 30 days, escalate as a possible memory leak or firmware bug.

**Past ticket INC-1902 (resolved)**

> "Branch 4 internet on and off since yesterday." Router uptime 112 days, memory 93%, NAT table full. Fix: power cycle with 3 minutes off. Resolved; no recurrence in 30 days.

**Approved playbook PB-RTR-CACHE-001, version 2**

| Step | Action (from the action catalogue) | Risk tier | Expected result |
| --- | --- | --- | --- |
| 1 | get\_device\_health (memory, CPU, uptime, cache and session table use) | 0, read-only | Readings returned |
| 2 | get\_interface\_counters(WAN0) | 0, read-only | Errors and drops returned |
| 3 | backup\_running\_config | 0, read-only | Backup ID returned |
| 4 | compare\_running\_vs\_saved\_config | 0, read-only | No unsaved changes (else stop and ask) |
| 5 | notify\_customer(planned downtime 5 to 8 min) | 0, no device change | Message sent |
| 6 | power\_cycle(off\_seconds = 180) | 2, service-affecting | Device powers off, then on |
| 7 | wait\_until\_reachable(timeout = 15 min) | 0, read-only | Device back online |
| 8 | verify: health normal, packet loss 0%, 30-minute soak | 0, read-only | All checks pass |

A restart cannot be undone, so there is no rollback step. The safety net is steps 3 and 4 (nothing in config is lost) and escalation to on-site support if step 7 times out. Success rate so far: 9 of 10 runs.

**Policy rule that applies**

> Tier 0 actions auto-run. Tier 1 actions on a production device need one NOC approver. Tier 2 actions need one NOC approver and must either be inside a change window or be marked as "service already degraded". Anything outside the catalogue is blocked.

## 1. Customer report arrives (Intake adapter)

At 09:12 the store manager writes in the support chat. The adapter stores the text exactly as received and puts an event on the bus.

```json
{
  "report_id": "RR-5501",
  "channel": "chat",
  "received_at": "2026-12-11T09:12:04+05:30",
  "sender": "priya.store12@acmeretail.example",
  "raw_text": "internet in pune branch keep going on and off from 2 days, video calls dropping, billing sometimes slow then ok again. pls fix"
}
```

## 2. Understanding the report (Normalizer, LLM)

The normalizer sends the raw text to the LLM with a fixed output schema, then resolves "Pune branch" for this sender's company against the inventory. Acme Retail has one site in Pune, so no clarifying question is needed.

```json
{
  "incident_id": "FO-2026-0317",
  "report_ids": ["RR-5501"],
  "customer": "Acme Retail",
  "site_id": "S-012",
  "device_id": "BR12-RTR01",
  "symptom": "Intermittent internet loss; video calls drop; billing slow at times",
  "pattern": "intermittent",
  "scope": "whole site",
  "started": "about 2 days ago",
  "urgency": "medium-high (payments slowed, not down)",
  "device_match_confidence": 0.97,
  "status": "new"
}
```

The word "intermittent" matters: it tells later steps to look at resource and stability data, not just "is the link up".

## 3. Gathering evidence (Enrichment, read-only API calls)

Enrichment runs read-only calls through the executor, which tier 0 allows automatically.

```json
{
  "device_reachable": true,
  "uptime_days": 96,
  "cpu_pct": 22,
  "memory_pct": 91,
  "memory_pct_30_day_baseline": 45,
  "session_table": {"used": 15900, "limit": 16000},
  "wan_interface": {"name": "WAN0", "state": "up", "flaps_48h": 0, "input_errors": 0, "crc_errors": 0},
  "packet_loss_to_8.8.8.8_last_15_min": "18% in bursts",
  "config_changes_last_7d": [],
  "syslog_recent": ["session table full, new sessions dropped (x214 in 24h)", "low memory warning (x37 in 24h)"]
}
```

## 4. Deciding what is wrong (Classifier)

Rules and the LLM look at the same evidence. They mostly agree, so confidence is good but not perfect.

- **Rule match:** memory above 85% plus "session table full" in syslog plus a clean WAN interface matches the signature "Software / resource exhaustion: router cache clogged".
- **LLM classification:** given the incident, evidence and similar past incidents, the LLM gives the same label in 4 of 5 samples. The fifth suggests an upstream ISP problem.

```json
{
  "category": "Software / resource exhaustion",
  "subcategory": "Router cache and session table clogged",
  "confidence": 0.86,
  "method": "rules + llm",
  "evidence": ["memory 91% vs 45% baseline", "session table 15,900 of 16,000", "214 session-drop logs in 24h", "uptime 96 days"],
  "ruled_out": [
    "Link fault: WAN0 has 0 errors and 0 flaps",
    "Configuration: no changes in 7 days",
    "Hardware: no hardware alarms",
    "Upstream ISP: possible but less likely, because loss lines up with session-drop logs"
  ]
}
```

Confidence 0.86 is above the 0.7 threshold, so no human triage is needed. The ISP alternative is kept in the record and shown to the approver.

## 5. Finding knowledge and a playbook (Retrieval)

The retriever searches with the symptom, the category and the evidence keywords.

| Rank | Item | Why it matched | Score |
| --- | --- | --- | --- |
| 1 | Playbook PB-RTR-CACHE-001 v2 | Same category; 9 of 10 successes | 0.90 |
| 2 | Guide KB-0057 | Same symptoms and thresholds | 0.87 |
| 3 | Ticket INC-1902 | Same pattern: long uptime, memory high, table full | 0.84 |

## 6. Building the plan (Playbook planner)

The planner fills the playbook's parameters and attaches citations. It does not invent steps. It also lists a lighter alternative from the guide, so the approver has a real choice.

```json
{
  "run_id": "RUN-0921",
  "playbook": "PB-RTR-CACHE-001", "version": 2,
  "params": {"device_id": "BR12-RTR01", "off_seconds": 180, "reachable_timeout_min": 15, "soak_min": 30},
  "expected_downtime_min": "5 to 8",
  "users_affected": 40,
  "alternative": "clear session table without restart (tier 1, no downtime, often only a short fix)",
  "citations": ["KB-0057", "INC-1902"],
  "summary_for_humans": "Router cache is clogged after 96 days of uptime (memory 91%, session table full). Plan: back up config, warn the branch, power off for 3 minutes, power on, then watch for 30 minutes."
}
```

## 7. Checking each step against policy (Policy engine)

The policy engine is plain rules, not the LLM. It decides each step separately.

| Step | Action | Tier | Decision | Rule that fired |
| --- | --- | --- | --- | --- |
| 1 to 4 | health, counters, backup, config compare | 0 | Auto-run | Tier 0 always allowed |
| 5 | notify customer | 0 | Auto-run after approval | Only sent once the restart is approved |
| 6 | power\_cycle, 180 s off | 2 | Needs approval | Tier 2 needs NOC approver and "service degraded" flag or window |
| 7 and 8 | wait and verify | 0 | Auto-run | Tier 0 always allowed |

Steps 1 to 4 run at once: backup BK-BR12-0921 is taken and running config matches saved config. The run then pauses and the incident status becomes awaiting\_approval.

## 8. Asking a human (Approval)

The on-call NOC engineer gets this request in the console (and Slack if built):

```json
{
  "approval_id": "AP-0410",
  "incident": "FO-2026-0317",
  "device": "BR12-RTR01 (edge, 40 users)",
  "diagnosis": "Router cache clogged (confidence 0.86); alternative: upstream ISP issue",
  "proposed_action": "power_cycle(off_seconds=180)",
  "impact": "Branch fully offline 5 to 8 minutes",
  "safety": "Config backed up as BK-BR12-0921; no unsaved changes",
  "if_device_does_not_return": "Escalate to on-site support after 15 minutes",
  "options": ["Approve restart now (service already degraded)", "Approve for tonight's window", "Try clearing session table first", "Reject and escalate"],
  "sources": ["KB-0057", "INC-1902"],
  "expires_in": "30 minutes, then escalate"
}
```

At 09:19 Ravi (NOC) chooses "Approve restart now", because the branch is already degraded. His choice, identity and the time are stored. FlowOps then sends step 5 to the branch: "We will restart your router at 09:20. Internet will be down for about 5 to 8 minutes."

## 9. Making the change (Executor and device-config API)

The executor, not the LLM, calls the API with its own short-lived credential, then polls until the router answers again.

```json
{
  "request": {"method": "POST", "path": "/devices/BR12-RTR01/power-cycle", "body": {"off_seconds": 180}},
  "response": {"status": 202, "accepted_at": "09:20:03"},
  "polling": [
    {"time": "09:20:10", "reachable": false},
    {"time": "09:23:03", "event": "power on"},
    {"time": "09:26:40", "reachable": true, "uptime_s": 210}
  ]
}
```

The router is back after about 6.5 minutes, inside the 15-minute limit. Uptime confirms it really restarted.

## 10. Proving it worked (Verifier)

An intermittent fault can look fixed for a few minutes, so the soak is 30 minutes, not 10.

| Check | Expected | Before | At 09:27 | At 09:57 | Result |
| --- | --- | --- | --- | --- | --- |
| Memory use | under 70% | 91% | 34% | 37% | Pass |
| Session table use | under 50% | 99% | 3% | 11% | Pass |
| Packet loss to 8.8.8.8 | 0% | 18% | 0% | 0% | Pass |
| Session-drop log lines | 0 | 214 per day | 0 | 0 | Pass |
| Config matches backup | identical | not applicable | identical | identical | Pass |

All checks pass. If the router had not come back in 15 minutes, FlowOps would escalate to on-site support with this record. If checks had failed after restart, the ISP alternative would go to an engineer.

## 11. Closing the incident

FlowOps tells the customer and asks for confirmation:

> "Your Branch 12 router was restarted at 09:20 to clear a full memory cache, which was causing the drops. Internet has been stable for 30 minutes. Please reply if the problem comes back."

Priya replies "ok now video call is fine" at 10:02. Because the fault was intermittent, the incident goes to resolved-monitoring for 24 hours instead of closing at once. With no new drops by 10:02 the next day, it closes:

```json
{
  "incident_id": "FO-2026-0317",
  "status": "closed",
  "root_cause": "Router cache and session table exhausted after 96 days uptime",
  "resolution": "Power cycle (180 s off) via PB-RTR-CACHE-001 v2 after approval AP-0410",
  "downtime_caused_min": 6.5,
  "time_to_resolve_min": 45,
  "customer_confirmed": true,
  "monitoring_window": "24 h, no recurrence"
}
```

## 12. The audit record

Every hop above wrote one entry, each holding the hash of the previous one.

| Time | Actor | Event |
| --- | --- | --- |
| 09:12:04 | system | RR-5501 received via chat |
| 09:12:09 | agent | Incident FO-2026-0317 created, device BR12-RTR01 (0.97) |
| 09:12:15 | executor | Read-only health, counters and log calls |
| 09:12:21 | agent | Classified cache clogged (0.86), ISP kept as alternative; model and prompt version logged |
| 09:12:24 | agent | Retrieved PB-RTR-CACHE-001 v2, KB-0057, INC-1902 |
| 09:12:25 | policy | Steps 1 to 4 auto; step 6 is tier 2 and needs approval |
| 09:12:31 | executor | Backup BK-BR12-0921 taken; config saved check passed |
| 09:12:32 | system | Approval AP-0410 sent to NOC on-call |
| 09:19:38 | Ravi (human) | AP-0410: approve restart now (service degraded) |
| 09:19:40 | system | Downtime notice sent to branch |
| 09:20:03 | executor | Power cycle accepted, API 202 |
| 09:26:40 | executor | Device reachable, uptime 210 s |
| 09:57:10 | verifier | 5 of 5 checks passed after 30-minute soak |
| 10:02:15 | customer | Confirmed working |
| next day 10:02 | system | 24-hour monitoring clean; incident closed |

## 13. Learning from it (Feedback)

- The resolved incident becomes a new knowledge entry and is indexed, so the next "on and off" report finds two matching tickets instead of one.
- PB-RTR-CACHE-001's success count goes to 10 of 11.
- FlowOps records the restart date. If BR12-RTR01 clogs again within 30 days, the next incident is flagged as a likely memory leak or firmware bug and goes to an engineer instead of another restart.
- The weekly report can suggest a preventive alert when memory passes 80%, so the restart happens before customers notice.

## Questions this example raises

- [ ] Can the device-config API power the router off and on with an off-time, or only do a soft reboot? Keeping it off for 3 minutes needs real power control.
- [ ] What does "cache" mean on your router: memory, NAT/session table, ARP table, DNS cache? Can the API read how full it is?
- [ ] Should a restart always need a NOC approver, or can it auto-run at night when the branch is closed?
