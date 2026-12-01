# Prompt 1 — Commit coverage (what changed, and what each commit must be tested for)

Paste everything inside the fenced block into Claude Code, with the `{{…}}` fields filled in.
Output: `COMMIT-COVERAGE.md`. Prompt 2 picks this file up.

````markdown
# Task: commit coverage for a service promotion

## Inputs  (leave blank if unknown; derive it, and ask only if derivation fails)
- Service / app name in deployment-configurations (DC): {{e.g. fingerprint-service}}
- Source repo: {{e.g. Infoblox-CTO/atlas.fingerprint.service}}
- Prod target cluster (what we are promoting TO): {{e.g. us-com-1}}
- Stage cluster used for validation: {{e.g. us-stg-1}}
- DC PR(s) for this promotion, if already raised: {{e.g. #163302}}
- Target version, if known: {{e.g. v1.1.0-15-g91cabcb}}
- Reference package from an earlier run (optional): {{e.g. ../fingerprint-service/}}
- Output folder: {{default: current directory}}

## Goal
Produce a complete, verifiable inventory of every commit between the version **currently on the prod
target** and the **target version**, classify each commit by runtime risk, and state precisely what
must be tested to prove each one. **100% of commits must be accounted for** — tested, proven
unreachable, or explicitly excluded as noise with a reason.

## Steps

1. **Resolve the two versions from the DC repo, not from memory.**
   - `git fetch` the DC repo first; read from `origin/master`.
   - Current prod: `git show origin/master:envs/<tier>/<cluster>/<app>-version.txt`. Check whether
     the file is a **symlink** (e.g. us-com-1 → `prod/prd-1`); if so, name the real file and every
     cluster that moves with it.
   - Target: from the DC PR diff (`gh pr diff <n> --repo Infoblox-CTO/deployment-configurations`)
     or the input above. Also record what stage and gov clusters run (precedent).
   - If the PR changes values/config as well as the version, list those diffs too — a version that
     needs a config change is part of the same change.

2. **Decode the tags.** `vX.Y.Z-N-g<sha>-jNN` = git-describe (base tag, N commits past it, short SHA)
   + Jenkins build `jNN`. The SHA is what you compare. `#NN` in commit subjects is a **PR number**,
   not the build number — label it as such everywhere.

3. **Fetch the range.** `gh api repos/<repo>/compare/<oldsha>...<newsha>`. Read `status`,
   `ahead_by`, `behind_by`, `merge_base_commit`.
   - `identical` or `behind` with 0 ahead → **stop and report**; an empty diff is not "safe".
   - `diverged` → the **ahead** commits are what's new (this is the number to quote). Each **behind
     (lost)** commit must be checked: is its effect re-applied, overridden by DC values, or truly
     lost? Lost hotfixes are a real risk.
   - Over 250 commits / 300 files → verify with local `git log <old>..<new>`.

4. **Classify every commit** (read the subject *and* the files; open small high-risk diffs —
   don't infer from file names). Buckets and risk (release risk = the **max**, never the average or
   file count):

   | Bucket | Risk | Paths / signals |
   |---|---|---|
   | ignore | 0 | `*.md`, `docs/`, `.claude/`, `.github/agents|skills/` — never shipped |
   | build / test | 1 | Makefile, Jenkinsfile, workflows, `*_test.go` — **escalate to image** if the Go toolchain/builder image or the publish registry changes |
   | image | 3 | Dockerfile / base image (distro, FIPS, distroless → CA certs/shell, UID, registry path) |
   | deps | 3 | `go.mod`, `go.sum`, `vendor/` — **collapse vendored trees to one row per library with old→new version** |
   | deploy | 4 | `helm/`, `charts/`, values, manifests, chart metadata (`requires`, timeouts) |
   | contract | 4 | `.proto`, swagger/openapi, `*.pb.go` — incl. basePath/host/scheme/auth/visibility changes |
   | code | 4 | `cmd/`, `pkg/`, `internal/` app logic |
   | data | 5 | `migrations/`, `*.sql`, DB setup — **always MANUAL with a written rollback** |

   Also flag cross-cutting pairs (image+data, deps+contract) and anything DC values override
   ("reachable on the target cluster?" yes/no, with the override shown).

5. **Answer the standing questions explicitly** (yes/no + evidence):
   - API/gRPC contract changed? (is any `.proto`/swagger file in the diff?)
   - DB schema / migration change? (migration files, dbclaim, DB driver bumps)
   - Config/values change required on the target cluster?
   - Base image change?

6. **For each commit, write the test intent(s)** — what must be observed to prove it is safe
   (e.g. "gRPC listener serves after grpc 1.82→1.83", "CRDs declared in `requires` exist on target").
   Give each intent a provisional test ID `T01…` in risk order. Prompt 2 turns these into executable
   tests; here you only define *what* proves each commit.

## Output — `COMMIT-COVERAGE.md` (concise, CMR-pasteable)

1. Header: service, repo, `old → new`, prod target (+ symlinked clusters), stage, DC PR, date.
2. **One-line summary:** N commits (ahead/behind), runtime-affecting count, excluded count, max risk.
3. Commit table: `# | SHA | PR# | What it does | Bucket | Risk | Reachable on target | Test intents`.
4. Lost/behind commits table (if diverged): commit, what it did, why it's neutralised or not, proving test.
5. Dependency delta table (if deps): `module | old | new | commit`.
6. Standing questions (contract / DB / config / image) with evidence.
7. Excluded files: count + reason ("41 files docs/CI, excluded").
8. **Commit × test matrix** — every commit has ≥1 test intent or a stated reason it needs none.

## Rules
- Do not mutate anything; this step is GitHub + DC-repo reads only.
- Every claim cites a SHA, file path, or command output. No guessing; say "unknown" if unknown.
- Never treat "small diff" as "safe" — `values.yaml` +2/−2 is often the whole release.
- Keep it short: tables over prose; no section that has nothing to say.
````
