# forge

Reusable AI tooling for engineering work: prompts, Claude Code skills and agents for coding,
development, testing and operations. Everything here came out of real use. Each piece is written
so you can drop it in without knowing where it came from.

## Contents

| Path | What | Status |
|---|---|---|
| [`prompts/release-validation/`](prompts/release-validation/) | Three prompts that check a service promotion (stage → prod) and produce evidence for a CMR: **commit coverage**, a **commit-based test plan** run on stage, and **impact analysis** (blast radius, consumers, who to notify). | ready |
| [`skills/`](skills/) | Claude Code skills (`<name>/SKILL.md`) | empty so far |

## Layout

```
prompts/<topic>/      copy-paste prompts, with a README per topic
skills/<name>/        Claude Code skills: SKILL.md plus references/ and scripts/
agents/<name>.md      sub-agent definitions (when there are some)
```

## Using a skill from here
```sh
git clone git@github.com:tshah-infoblox/forge.git
ln -s "$PWD/forge/skills/<name>" ~/.claude/skills/<name>   # user-level install
```

## Adding something
- One folder per prompt topic or skill, with a short README or a `SKILL.md` description that says
  **when to use it** and **what it produces**.
- Keep secrets, tokens and customer data out. Internal hostnames are acceptable only while the repo
  stays private.
