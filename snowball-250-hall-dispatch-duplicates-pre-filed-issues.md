# [snowball] #250 — hall-dispatch duplicates pre-filed issues

**Date:** 2026-07-19
**Issue:** MockaSort-Studio/hall-of-automata-cli#250

---

## What was broken

`skills/hall-dispatch/SKILL.md` Step 5 unconditionally creates a new GitHub issue for every task in the ready set. When a task's issue was already filed by the `hall-okr` flow, dispatch creates a duplicate and fails to apply the specialist routing label to the existing issue.

## Root cause

Two missing pieces in the skill files:

1. **`hall-dispatch` Step 5** has no conditional on `github_issue` — the field in `plan.json` that would indicate an issue already exists for the task.

2. **`hall-okr` Phase 5** does not write `github_issue: <number>` back to `plan.json` when filing Items as GitHub issues. Without this write, the dispatch pre-check would never find the field even if it existed.

Both gaps must be closed together — the check is useless without the write, and the write has no consumer without the check.

## Fix applied

**`skills/hall-dispatch/SKILL.md` — Step 5, pre-check added:**

Before calling `mcp__github__issue_write`, read `github_issue` from `plan.json` for the current task. If the field is non-empty, apply the `hall:<specialist>` label to the existing issue via `gh issue edit`, update the task status to DISPATCHED, skip issue creation and board steps, and continue to the next task. If empty, proceed with creation as before.

**`skills/hall-okr/SKILL.md` — Phase 5, step 4 extended:**

After filing each Item as a GitHub issue during the decompose step, write `github_issue: <number>` to the corresponding task entry in `plan.json` immediately after the issue is created.

## Risk and verification

**Risk:** The pre-check inherits `${PLAN_DIR}` from Step 3. If Step 3 is skipped (e.g. `--single` path), `PLAN_DIR` may be unset and the python3 command falls back to empty string via `|| echo ""`, treating the task as pre-check-clear and proceeding to creation as normal. This is the safe fallback — no regression on the existing path.

**Verification:** The `|| echo ""` guard means a missing or malformed `plan.json` produces `GITHUB_ISSUE=""`, which falls through to the existing creation path unchanged. The fix has no effect on the `GITHUB_ISSUE` unset / empty case.
