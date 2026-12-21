# team-skills

Shared skills for coding agents. Each skill is a folder of plain Markdown, so it works with Claude Code, Codex and any agent that reads a `SKILL.md`.

| Skill | What it does |
| --- | --- |
| [ticket-writing](ticket-writing/SKILL.md) | Writes bugs, tasks and proposals a person reads in 5 seconds, and shortens existing tickets. |

## Install

```bash
npx skills add ahmedsamy00x/team-skills
```

It asks which agents to install into (Claude Code, Codex, Cursor and others) and sets each one up.

## Update

```bash
npx skills update
```

## Use

- "Write a bug ticket for this: …"
- "Shorten BUG-1234 for me."
- In Claude Code you can also type `/ticket-writing`.
