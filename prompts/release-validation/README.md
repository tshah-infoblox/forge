# Release-validation prompts (commit coverage · test plan · impact analysis)

Three copy-paste prompts for Claude Code. Use them to prove that a service version promotion
(stage → prod, through a deployment-configurations PR) is safe, with evidence a CMR reviewer can check.

They come out of five real promotions in this folder:
- `ib-nginx-ingress`, `internal-ingress-nginx` (eu)
- `atlas-pubsub` (eu, us)
- `fingerprint-service` (eu, us)

They also take in every correction made along the way. Look at those folders to see what good output looks like.

| # | Prompt | Answers | Writes |
|---|---|---|---|
| 1 | [`01-commit-coverage.md`](01-commit-coverage.md) | *Exactly what changed between the prod version and the target, and what must be tested for each commit?* | `COMMIT-COVERAGE.md` |
| 2 | [`02-test-plan.md`](02-test-plan.md) | *Which tests prove it, what did they show on stage, and what does the prod deployer run?* | `TEST-PLAN.md`, `<STAGE>-RESULTS.md`, `CMR-VALIDATION.md` |
| 3 | [`03-impact-analysis.md`](03-impact-analysis.md) | *What breaks, and for whom, if it goes wrong? Who has to be told?* | `IMPACT-ANALYSIS.md`, `CONSUMER-IMPACT.md` |

## How to use

1. Open Claude Code in a working folder, for example `~/drift/<service>-<region>/`.
2. Paste a prompt and fill in the `{{…}}` block at the top. Leave a field blank if you don't know it. The prompt tells Claude to work it out and to ask only when it can't.
3. **Run them in order 1 → 2 → 3, in the same folder.** Each prompt reads what the earlier ones wrote. Each one also works alone: if an earlier output is missing, it does the minimum of that step itself.
4. For the second region (eu, then us), run the set again in a new folder. Tell it to use the first region's folder as a reference and to record **only what differs**. Regions really do differ, for example in symlinked version files, sidecars, migration init containers, cross-account settings and which consumers are deployed.

## Rules built into every prompt

These are the corrections from the real runs. Keep them if you edit the prompts.

- **Use real results, never made-up ones.** Every ✅ quotes a command output, log line or metric value. A skipped test is reported as skipped, never as passed.
- **Stage is read-only.** Get explicit approval before anything that changes the cluster or calls a live API. Nothing destructive goes on shared stage.
- **There is no direct com-prod access.** Prod state comes from the DC repo (`origin/master`) plus Grafana links that someone else runs.
- **Teleport:** run `tsh logout` before every cluster switch, and check `kubectl config current-context` before every query.
- **DC repo:** edit `envs/…`, never the generated `build/…`. PRs target `master`. Pull the latest before editing. A rollback must revert the version **and** any values or config change in the same PR.
- **A diverged compare has ahead and behind commits.** The "new" commits are the ones ahead. Each lost (behind) commit must be accounted for.
- **A version file can be a symlink.** For example, us-com-1 points at `prod/prd-1`. Bumping it moves two clusters together.
- **Service catalogs are incomplete.** Find consumers by searching the org's code, then check them live on stage.
- **Output must paste straight into a CMR.** Write in short tables, put the verdict first, and skip any soak phase.

## Requirements
- Shell tools: `gh` and `git`. If `gh` isn't logged in, run `export GH_TOKEN=$(printf 'protocol=https\nhost=github.com\n\n' | git credential fill | sed -n 's/^password=//p')`.
- A Teleport (`tsh`) entitlement for the stage cluster, plus `kubectl`.
- Optional: a Glean MCP for HLDs and docs. Grafana access for prod evidence.
- Related skills, if they're installed:
  - `release-validate`: per-diff risk buckets.
  - `cmr-generator` / `cmr-gatekeeper`: the CMR ticket.
  - `deployment-promoter`: the DC PR.
  - `qa-testplan-generator` / `qa-automation-coverage`: a whole-service test plan, as opposed to a plan for one diff.
