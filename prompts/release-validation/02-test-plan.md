# Prompt 2 — Commit-based test plan, stage execution, prod validation runbook

Paste everything inside the fenced block into Claude Code, with the `{{…}}` fields filled in.
Run it in the same folder as Prompt 1 so it can read `COMMIT-COVERAGE.md`.
Outputs: `TEST-PLAN.md`, `<STAGE>-RESULTS.md`, `CMR-VALIDATION.md`, and optionally `FUNCTIONAL-TEST.md`.

````markdown
# Task: commit-based test plan, executed on stage, with a prod validation runbook

## Inputs
- Service / namespace (if known): {{e.g. fingerprint-service / ns fingerprint}}
- Stage cluster to execute on: {{e.g. us-stg-1}}
- Teleport proxy for stage: {{e.g. teleport.services.sdp.infoblox.com:443 | teleport.services.eu.sdp.infoblox.com}}
- Prod target (runbook audience — no direct access): {{e.g. us-com-1}}
- Is the target version already deployed on stage? {{yes / no / unknown}}
- Grafana host for stage / prod (if known): {{…}}
- Reference package from an earlier run (optional): {{e.g. ../fingerprint-service/}}

## Goal
Turn every commit's test intent into an **executable, evidence-backed test**, run the safe ones on
stage, and produce a short runbook the prod deployer can paste into the CMR. The bar: a reader who
never saw the diff can see *what was tested, how, what was expected, and what we actually got* —
and every commit maps to passing tests.

If `COMMIT-COVERAGE.md` is missing, first do its minimum yourself: resolve old→new from the DC repo,
fetch the compare, classify each commit, list the test intents.

## Safety (non-negotiable)
- **Read-only on stage by default** (`get`, `describe`, `logs`, `top`, port-forward + GET `/metrics`,
  `/healthz`). **Ask me before** anything that mutates the cluster, deploys, scales, restarts, or calls
  a business API (even a "read" POST) — show the exact command first.
- Never run destructive/negative suites (bad payloads, offset resets, load) on shared stage.
- `tsh logout` → `tsh login --proxy=…` → `tsh kube login <stage>`; then guard **every** command block:
  `case "$(kubectl config current-context)" in *<stage>) ;; *) echo WRONG CONTEXT; exit 1;; esac`
- Before trusting any result: count `ImagePullBackOff|CrashLoopBackOff` cluster-wide. If materially
  non-zero → verdict **🚫 BLOCKED** (environment unfit), not pass/fail.
- Confirm the running **image (and digest where available) equals the target build** before calling
  anything a pass. A rollout that kept the old ReplicaSet proves nothing.
- No com-prod access: prod steps go in the runbook only; never claim they were executed.

## Steps

1. **Design tests** from the test intents, highest risk first. Always include the baseline set
   (HelmRelease upgraded / not `Stalled`, pod Ready + 0 restarts, correct image, no **new** error
   class vs a pre-change baseline, resource headroom) plus targeted tests per bucket:
   - **deps** → exercise the surface the library sits on (grpc → RPC serves + error codes;
     x/net → HTTP/health/h2; DB driver → connected + pool); confirm module versions in `go.mod`.
   - **image** → clean startup log, probes, CA certs/shell present if distroless/distro swap, pull
     succeeded in the *target region's* registry.
   - **deploy/chart** → render or inspect the effective manifest; declared prerequisites (CRDs,
     secrets, config keys) exist on stage **and** are listed as a pre-deploy check for prod.
   - **contract** → old client → new server; served doc vs repo; auth *declared vs enforced*.
   - **data** → MANUAL only; migration init/job output (`no change` vs applied), forward-only?,
     rollback written down.
   - **functional** → one non-destructive, deterministic golden input (API call with a known
     answer) or a business metric that must move (e.g. `requests_total{OK}` rising, errors 0).
     A green health check alone is **not** functional evidence.
   - **rollback** → is the previous version proven (release history, earlier rollback PR)?

   Prefer AUTO (command-verified). Use MAN/UI only when automation truly can't see it, and justify
   it in one line — don't add manual tests that don't change the verdict.

2. **Baseline, then execute** on stage (read-only). Capture the actual output for every test.
   If the target is not yet on stage, deliver the plan + baseline and say execution is pending.

3. **Separate signal from noise.** Diff error signatures against the baseline / previous version;
   list pre-existing errors that look like failures but aren't (e.g. sidecar logs without `-c <app>`,
   `context canceled` from client disconnects, completed CronJob pods).

## Outputs

### `TEST-PLAN.md`
- Header: change, stage, status line (`✅ 14/14 pass` / `⚠️` / `❌` / `🚫`), evidence date.
- Legend: `AUTO` = command-verified · `MAN` = human action · `UI` = browser/Grafana. Bold = highest risk.
- Test table: `ID | Type | Covers (commit/PR#) | What we're testing | How (command) | Expected | Result on <stage> | Status`.
  Add one result column **per environment** if more than one was validated.
- **Commit × test execution matrix:** every commit → tests → all executed & passed? (target 100%).
- Rollback readiness: exact revert (DC file + values), DB down-migration needed?, recovery
  (`flux reconcile helmrelease <hr> -n <ns> --force`).
- Verdict: `✅ GO | ⚠️ GO WITH RISK (list gaps + who accepts) | ❌ NO-GO | 🚫 BLOCKED` + "carry into the CMR" bullets.

### `<STAGE>-RESULTS.md`
Raw evidence: each command and its quoted output, grouped by test ID, timestamped. Nothing paraphrased.

### `CMR-VALIDATION.md` (for the prod deployer — keep it ~100 lines, no soak phase)
- Context: current prod version, DC file to bump (note symlinks / clusters moved together), precedent.
- Access block (`tsh logout/login/kube login <prod>`, `NS=`).
- **A. Pre-change baseline** (≈5 min): save pods, HR revision, prerequisites, error-signature
  counts to files. "If X is missing, stop."
- **B. Post-change validation** table: `# | Check | Command | Expected | <stage> result`. 🔴 mark the gates.
- **C. Endpoint / functional checks.**
- **D. Rollback:** exact file + `new → old`, values to revert in the same PR, which B-checks to re-run, ETA.
- **E. Go/No-Go table:** observation → action (GO / diagnose / ❌ ROLLBACK).
- **F. Looks like a failure but isn't.**
- **G. Risk statement** (pre-existing vs introduced) — one paragraph.
- Provide **Grafana Explore deep-links** (Loki errors-only, all-logs; Prometheus restarts/replicas)
  pre-built for the prod cluster, since prod is often Grafana-only. Mark any datasource UID you
  inferred rather than verified.

### `FUNCTIONAL-TEST.md` (when there's a functional/API angle)
UI (Grafana) / metrics endpoint / golden-input API options — exact commands, baseline values, and
which are token-free. Tokens are read from the cluster secret at run time; never paste or reuse one.

## Rules
- Every ✅ has quoted evidence. Skipped = "SKIPPED — why", never a pass. "Looks fine" is not evidence.
- If something contradicts an earlier doc or my assumption, say so plainly and re-verify.
- Tables over prose; verdict first; nothing a CMR reviewer doesn't need.
````
