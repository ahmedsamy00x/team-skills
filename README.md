# team-skills

Shared skills for coding agents. Each skill is a folder of plain Markdown, so it works with Claude Code, Codex and any agent that reads a `SKILL.md`.

| Skill | What it does |
| --- | --- |
| [ticket-writing](ticket-writing/SKILL.md) | Writes bugs, tasks and proposals a person reads in 5 seconds, and shortens existing tickets. |

## Install

Clone once, then link each skill into your agents:

```bash
git clone https://github.com/ahmedsamy00x/team-skills.git ~/Work/team-skills

mkdir -p ~/.claude/skills ~/.codex/skills
ln -s ~/Work/team-skills/ticket-writing ~/.claude/skills/ticket-writing   # Claude Code
ln -s ~/Work/team-skills/ticket-writing ~/.codex/skills/ticket-writing    # Codex
```

Any other agent: tell it to follow `~/Work/team-skills/ticket-writing/SKILL.md`.

## Update

```bash
git -C ~/Work/team-skills pull
```

The links point at the clone, so every agent picks up the change.

## Use

- "Write a bug ticket for this: …"
- "Shorten BUG-1234 for me."
- In Claude Code you can also type `/ticket-writing`.
