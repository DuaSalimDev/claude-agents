# Claude Code agents + ship-feature

16 specialist agents and one skill that sizes the work to the change, so a small fix does not cost a full pipeline.

## What you get

`ship-feature` picks a size before any code change:

| Size | When | Who runs |
|---|---|---|
| **S** | 2 files or fewer, clear fix | Main chat only, no agents |
| **M** | A few files in one area | Short spec, coder, reviewer |
| **L** | Several areas, or anything touching auth, payments, personal data or migrations | planner, coder, qa, reviewer, verifier |

| Model | Agents |
|---|---|
| opus | planner, debugger, security |
| sonnet | backend, frontend, database, devops, docs, performance, product, qa, reviewer, ux, verifier |
| haiku | explorer, git |

## Install

Plain text files only: no scripts, hooks or background services. Read them before you copy them.

macOS / Linux:

```bash
git clone https://github.com/DuaSalimDev/claude-agents.git
cd claude-agents
mkdir -p ~/.claude/agents ~/.claude/skills
cp -n agents/*.md ~/.claude/agents/
cp -Rn skills/ship-feature ~/.claude/skills/
```

Windows (PowerShell). This overwrites files with the same name, so check `~\.claude\agents` first:

```powershell
git clone https://github.com/DuaSalimDev/claude-agents.git
cd claude-agents
New-Item -ItemType Directory -Force ~\.claude\agents, ~\.claude\skills
Copy-Item agents\*.md ~\.claude\agents\
Copy-Item skills\ship-feature ~\.claude\skills\ -Recurse
```

Start a new session and type `/agents` to check.

## Use it in every session

Add this to `~/.claude/CLAUDE.md`:

```markdown
- Every code change in a git project starts with `ship-feature`: say the size (S / M / L) in
  one line, then follow it. Money, auth, personal data and migrations are always L.
- Save tokens, never at the cost of a security check: read `path:line` ranges, not whole
  files; small tasks stay in the main chat; several tasks in one request = one run.
```

Say "no pipeline" (S), "light" (M) or "full pipeline" (L) to choose the size yourself.

## Pick what you need

Skip an agent if you already have a stronger one for the same job: two agents with similar descriptions compete, and Claude may pick the weaker one. Change the `model:` line in an agent to make it cheaper or stronger.

## Safety rules built in

- Auth, payments, personal data, secrets, CI and migrations always get the full review (size L), however small the change.
- The plan approval step is never skipped for those areas.
- Agents never query live databases or deployed services unless you ask for that check.
- Nothing is committed, pushed or merged unless you ask.

More on setting up Claude: [claude-guide](https://github.com/DuaSalimDev/claude-guide)
