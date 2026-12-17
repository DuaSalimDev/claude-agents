---
name: ship-feature
description: "Workflow for code changes in a git project, sized to the change: small = direct edit, medium = coder + reviewer, large = planner, coder, tester, reviewer, verifier with .pipeline/ handoffs. Several tasks in one request go through ONE run. Pauses for the user's OK on the plan and before each fix round."
---

# Ship a change, sized to the change

Token cost is the constraint: every sub-agent re-reads its files and the expensive models cost several times more. Use the **smallest tier that is safe**, and never run one pipeline per task when the user hands over several.

## 0. Pick the tier (say it in one line, e.g. "Medium: coder + reviewer")
| Tier | When | Who runs |
|---|---|---|
| **S — direct** | ≤ 2 files, the fix is clear, no schema / auth / money / migration / deploy | Main session edits, runs the relevant tests. **No sub-agents.** |
| **M — light** | A few files in one area, behaviour change with an obvious design | Main session writes a 10-line spec → coder (`backend` or `frontend`, sonnet) implements + runs tests → `reviewer` (sonnet) |
| **L — full** | Several areas, a schema/auth/payment/migration change, unclear design, or the user says "full pipeline" | planner (opus) → coder (sonnet) → qa (sonnet) → reviewer (opus) → verifier (sonnet) |

- The user can force a tier: "no pipeline" = S, "light" = M, "full pipeline" = L.
- When unsure between two tiers, pick the lower one, **except** for schema, auth, permissions, personal data, payments, refunds, secrets, CI or deploy: those are always **L**, whatever the size, and "no pipeline" / "light" does not lower them without the user confirming that risk.

## Several tasks at once (e.g. T3, T4, T5…)
**One run for the whole batch**, not one per task: one spec with a section per task, one coder pass (or one per area), one test pass, **one review of the combined diff**, one verification. Tier = the highest tier any task needs. Group tasks by area so each agent reads each file once.

## Ground rules
- **The user decides.** Gate A (plan) and Gate B (fix round) below; skip them only when the user said "do it till the end" / "autopilot" — still post one line per stage. Never skip Gate A for auth, money, personal data or migrations.
- **Smallest change.** Only the files and lines the task needs; anything else goes under "Noticed, not touched".
- **Read narrowly.** The spec lists exact `path:line` ranges; every agent reads the spec plus those ranges, not whole files or the whole repo. Pass relevant `.pipeline/knowledge.md` lines in the brief instead of having each agent re-read it.
- **No live systems.** Agents never query real, staging or production databases, call deployed APIs, or run scripts against them unless the user asks for that check by name. Use the test suite, local/emulator data and type checks.
- **Budget.** Each sub-agent: aim for ≤ 15 tool calls; if it needs more, it stops and reports why.
- After the task is done, suggest `/clear` before the next unrelated task (one line).

The main session orchestrates (sub-agents can't spawn each other). Handoffs live in `.pipeline/<feature>/`.

## 1. Set up (M and L)
- Project = the one the user named or the working directory; it must be a git repo. `git status`: ask before continuing over uncommitted work the user hasn't mentioned.
- If `.pipeline/` is missing, create it and add `.pipeline/` to the file printed by `git rev-parse --git-path info/exclude` (works in worktrees too). Read `.pipeline/knowledge.md` once if it exists.
- `<feature>` = short kebab slug (for a batch: `batch-<date>`).

## 2. Spec → `spec.md`
- **M:** the main session writes it: goal, files with `path:line` ranges, edge cases, tests to run.
- **L:** agent `planner` (model `opus`). Blocking questions → ask the user, don't guess.

### Gate A — plan approval
In a few lines: the problem, the fix, the files that change (roughly how much), what is NOT touched, the tests. **Wait for OK.**

## 3. Coder → code + `changes.md`
Agent `backend` / `frontend` (by the spec's files), model `sonnet`: "Implement `spec.md` exactly and minimally; read only the listed ranges. Run the tests the spec names. Write `changes.md`: files changed (path:line), deviations and why." (M: the coder also runs the tests; there is no separate tester.)

## 4. Tester → `tests.md` (L only)
Agent `qa` (model `sonnet`): add tests for the spec's test plan in the existing framework, run the suite, write `tests.md`. Never weaken or delete tests.

## 5. Reviewer → verdict
Agent `reviewer`, read-only — model `sonnet` for M, `opus` for L: spec, changes, tests, `git diff`. Any change outside the spec is a required fix. Ends with **VERDICT: APPROVE** or **REQUEST_CHANGES** + numbered fixes → `review.md`.

## 6. Verifier (L only)
After APPROVE, agent `verifier` (model `sonnet`): run the suite and the spec's edge cases **locally**; append **VERIFIED** / **FAILED** + reasons to `review.md`. No live-database or deployed-service checks unless the user asked.

## 7. Problems found — Gate B
On REQUEST_CHANGES or FAILED: tell the user what's wrong (`path:line`) and the minimal fix, **wait for OK**, then coder fixes → reviewer re-checks **only the fix diff** (L: + verifier on the affected cases). Max 2 rounds, then stop and report what's blocking. Escalate the coder to `opus` only if a round failed for lack of capability.

## 8. Done
Report: what changed (files, lines), tests, rounds used, tier used, "Noticed, not touched", open questions. Append durable lessons to `.pipeline/knowledge.md`. **Never commit, push, merge or open a PR** unless the user asks (then `git` agent, no AI co-author).
