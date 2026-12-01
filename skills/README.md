# skills

Claude Code skills. Each skill is a folder `<name>/` holding a `SKILL.md`, whose frontmatter has a
`name` and a `description` saying when to trigger it. It can also hold `references/` and `scripts/`.

To install one for your user, link it into place:
`ln -s "$PWD/<name>" ~/.claude/skills/<name>`
