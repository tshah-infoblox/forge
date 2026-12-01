# Prompt 3 — Impact analysis and consumer impact

Paste everything inside the fenced block into Claude Code, with the `{{…}}` fields filled in.
Run it in the same folder as Prompts 1–2 so it can reuse their output and test IDs.
Outputs: `IMPACT-ANALYSIS.md`, `CONSUMER-IMPACT.md`, and a short CMR paste block.

````markdown
# Task: impact analysis for a service promotion

## Inputs
- Service / repo / namespace: {{e.g. fingerprint-service / Infoblox-CTO/atlas.fingerprint.service / fingerprint}}
- Change: {{old → new, or "read COMMIT-COVERAGE.md"}}
- Stage cluster (measure here, read-only): {{e.g. us-stg-1}}
- Prod target (no direct access): {{e.g. us-com-1}}
- Criticality / known dependents (optional): {{e.g. "critical, many teams depend on it"}}
- Reference package from an earlier run (optional): {{e.g. ../fingerprint-service/}}

## Goal
Answer, with measured evidence: **if this upgrade goes wrong, what breaks, for whom, how would we
know, and what do we do?** And: **which other services depend on this one, are they affected by
*this* change, and who must be notified?** Distinguish clearly between risk *introduced by this
change* and *pre-existing* structural risk.

Reuse `COMMIT-COVERAGE.md` / `TEST-PLAN.md` if present (what changed; test IDs for "Covered by").
If absent, derive the change yourself from the DC repo + compare first.

## Safety
Read-only on stage (same rules as always: `tsh logout` before switching, context guard on every
command, ask before anything that mutates or calls a business API). No com-prod access — prod facts
come from the DC repo (`origin/master`) and stated assumptions, labelled as such.

## Steps

1. **What the service is** (3–5 lines): role, interfaces (gRPC/REST ports, ingress or ClusterIP),
   backing stores (DB, cache, queues, cloud accounts), sidecars/init containers. Then one sentence:
   *why this matters for this specific upgrade* (what the change does and does not touch).

2. **Measure blast radius on stage** (actual numbers, with timestamp): replicas / HPA / PDB, pod
   readiness incl. sidecars, service type, routes/ingresses/hosts fronted, live traffic and error
   counts (from `/metrics` or logs), DB/cache health, resource use vs limits, declared prerequisites.
   Note region-specific runtime differences (sidecars, migration inits, cross-account IDs, memory limits).

3. **Find consumers — do not trust the catalog alone.**
   - Catalog / architecture-hub / HLD (Glean) → starting list.
   - **Org-wide code search** for the client package, proto import, service DNS name, and RPC names
     (`gh api search/code -f q='"<pkg/pb import path>" org:Infoblox-CTO'`, `"<svc>.<ns>"`, etc.).
   - Open each caller's client code: transport, timeout, enabled-by-default or flagged, fallback
     behaviour when this service is down.
   - **Verify each live on stage** (deployed? healthy? calling successfully — e.g. 0 connection
     errors in N hours, or a server-side per-RPC success metric). Note consumers not deployed on
     stage as a coverage gap.
   - For brokers/ingress: derive consumers/publishers from logs, topics, or ingress objects instead.

4. **Failure modes** — one row per credible failure introduced or exercised by *this* change, plus
   the important standing ones. For each: likelihood, does it cause an outage (and why / why not —
   e.g. surge-first rollout means a failed pod *stalls* rather than outages), how you'd detect it,
   and which test covers it.

5. **Noise list** — errors present on both old and new versions that look like failures but aren't,
   and the **new** signatures that would actually matter.

6. **Rollback impact** — does rolling back lose anything (config, cross-account flag, data)? Is a
   DB down-migration needed? ETA.

## Outputs

### `IMPACT-ANALYSIS.md`
1. What the service is + why it matters for this upgrade.
2. Blast radius table (measured on `<stage>`, dated).
3. Failure-mode table: `# | Failure | Likelihood | Outage? | Detect | Covered by (test ID)` — 🔴 mark the headline risk.
4. Region-specific notes (what differs from the other region's package, if one exists).
5. Noise that looks like a failure but isn't / signatures that matter.
6. Standing (pre-existing) exposures — explicitly "not introduced by this change".
7. **Verdict:** one paragraph — risk to availability (Low/Med/High), why, mitigations, precedent
   (already live on gov / other region), and any prod-only unknowns as pre-deploy checks.

### `CONSUMER-IMPACT.md`
- **TL;DR:** is any consumer functionally affected by *this* release? (Usually decided by: contract
  unchanged + behaviour unchanged + DB unchanged + verified serving.)
- Consumer table: `Consumer | Domain/team | Transport | <stage> state (dated) | Affected?`.
- Evidence table: consumer → file path(s) of the call site. Note where the catalog was incomplete.
- The only real impact (usually the rollout window): per-consumer behaviour during it.
- **Notification list:** `Team | Service | What to tell them` — say whether it's informational or an
  approval gate.
- Per-consumer verification table (`CI-1…`) with status and evidence.

### CMR paste block (≤ 25 lines, at the end of `IMPACT-ANALYSIS.md`)
`Scope · Customer impact · Blast radius · Key failure modes & detection · Validation (stage, N/N
tests) · Rollback (exact, ETA) · Pre-existing risks · DB/PVC: yes/NA · Already stable on: … · Verdict`.

## Rules
- Numbers are measured, dated, and cluster-labelled; anything assumed for prod is marked "assumed".
- No invented consumers, teams, or metrics — if not found, say "not found" and how you searched.
- Introduced vs pre-existing risk is always separated; don't inflate or downplay.
- Concise but accurate: tables over prose; the verdict must be readable on its own.
````
