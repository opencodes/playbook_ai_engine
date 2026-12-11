# Step 10: Evidence gathering and classification

> Cursor: read `00-overview.md` first. Do only this step.

## Goal

For a `normalized` incident, read the router's state through the device API (read-only), then decide what is wrong using deterministic rules plus the local LLM, with a confidence score. Move to `classified`, or to `triage` when confidence is low or the same fix was used recently.

## Before you start

- Steps 07 to 09 done. Simulator running with BR12-RTR01 in scenario `cache_clogged`.

## Tasks

1. **Device client** in `modules/executor/deviceClient.ts` (the only file that calls the device API). In this step implement read-only calls only: `health, interface, logs, configChanges, ping`. Each call is logged as an audit event `device.read` with path and response summary. Timeout 10 s, 2 retries.
2. **Enrichment job** (`enrich` handler): call health, `interface(wan_interface)`, logs (last 24 h), configChanges (last 7 days), ping 8.8.8.8 count 20. Save as `evidence_snapshots` kind `before`. Build an evidence summary object:
   `{memory_pct, memory_baseline_pct (from inventory, default 45), session_table_pct, uptime_days, wan_errors, wan_flaps, loss_pct, session_drop_logs_24h, low_memory_logs_24h, config_changes_7d}`
   If the device is unreachable → `escalated` with reason `device_unreachable`. Else → `enriched` and schedule `classify`.
3. **Rules** (`modules/classification/rules.ts`), pure functions, each returns `{category, subcategory, strength 0..1, reason}` or null:
   - cache clogged: memory ≥ 85 and session_table_pct ≥ 90 and wan_errors = 0 and session_drop_logs_24h > 0 → strength 0.9
   - WAN admin down: interface admin down and a recent config change containing `shutdown` → 0.95
   - link fault: wan_flaps > 0 or crc_errors > 0 → 0.8
   - upstream suspected: loss_pct > 5 and memory < 70 and session_table_pct < 60 and no router-side signs → 0.6
4. **LLM classification** (`modules/classification/llm.ts`): prompt with categories list, Q1 text in `<customer_text>`, extracted fields, evidence summary, and (after step 11) similar past incidents. Output schema:
   `{category, subcategory, confidence: number, evidence: string[], ruled_out: string[]}`
   Run it `CLASSIFY_SAMPLES` times (default 3 for local speed; design says 5) with temperature 0.7.
5. **Confidence** (`modules/classification/confidence.ts`):
   `final = 0.4 * agreement_rate_of_samples + 0.3 * (rule matches majority label ? rule.strength : 0) + 0.2 * mean_llm_confidence + 0.1 * evidence_completeness`
   Keep the formula and weights in one place with a comment; they get tuned in step 18.
6. **Repeat check**: if a closed incident on the same device used the same playbook category in the last 30 days → force `triage` with reason `repeat_within_30_days` and suggested cause "possible memory leak or firmware bug".
7. Store a `classifications` row (method `rules+llm`, model name). If final ≥ `CONFIDENCE_THRESHOLD` and no repeat → `classified` and schedule `plan`. Else → `triage`.
8. Route `POST /api/incidents/:id/triage` body `{category, subcategory, engineer, comment}` stores a classification with method `human`, writes feedback, and moves `triage → classified`.
9. Tests (LLM mocked): cache_clogged evidence → rule fires and final ≥ 0.8; isp_issue evidence with mixed LLM samples → below 0.7 → triage; repeat within 30 days → triage even at high confidence; unreachable device → escalated.

## Checkpoint

- [ ] Post Q1 (step 09 curl). Within about a minute, the incident reaches `classified` with category `Software/resource exhaustion`, subcategory about cache or session table, confidence ≥ 0.75.
- [ ] `evidence_snapshots` has a `before` row with memory 91.
- [ ] Set the simulator to `isp_issue`, post a new report for BR12 (after closing or deleting the first incident in dev): it lands in `triage`.
- [ ] Audit timeline shows `device.read` events and the classification event; chain verifies.
- [ ] `npm test` passes.

## Commit

`feat(core): enrichment and rules+llm classification with confidence (step 10)`
