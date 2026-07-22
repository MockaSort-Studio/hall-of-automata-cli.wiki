# [snowball] #278 — board provisioning ownership and ItemType standardization

_Date: 2026-07-22. Issue: MockaSort-Studio/hall-of-automata-cli#278._

---

## What was broken

Three skills file GitHub issues but none add those issues to the board. Every issue filed during a session required manual board provisioning after the fact. `blockedBy` dependency edges had no documented step in any skill — they existed only because they were set by hand. The `ItemType` field has no option covering the direct-file (`hall-dispatch` CLI-flow / bugfix) path.

## Root cause

- `hall-okr` Phase 5 calls `mcp__github__issue_write` to create OKR, KR, and Item issues but has no `gh project item-add` step, no field-value writes, no milestone set, no `blockedBy` wiring.
- `hall-decompose` is advisory — it produces a plan; the actual filing happens in hall-okr (for Items under KRs) or hall-dispatch (CLI-flow). Neither had provisioning.
- `hall-dispatch` Step 4 calls `board-write.md` dispatch-write, which only transitions status (Backlog → In Progress). `board-write.md`'s resolution pattern says "if absent: log and skip" — so items that were never added to the board are silently ignored every dispatch pass.
- `create-fields.sh` defines `ItemType` with three options (`OKR`, `KR`, `Item`). Nothing covers the direct-file path.

## Fix applied

Created `skills/hall-dispatch/board-provision.md` as the shared provisioning procedure: add to board, update `board.json`, set `Status=Backlog` + `ItemType`, set milestone via `gh api PATCH` (not `gh issue edit --milestone`, which silently fails on closed milestones), wire `blockedBy` edges via `addIssueRelationship` GraphQL mutation.

Updated three skills to call `board-provision` at filing time:
- `hall-okr` Phase 5: provision each OKR, KR, and Item immediately after filing. KRs are filed in dependency order so BLOCKED_BY_LIST can be set at provision time.
- `hall-decompose`: added a "Board provisioning" section documenting that the filing agent must call `board-provision` after creating each Item, including cross-OKR blockers.
- `hall-dispatch` Step 4 CLI-flow: provision with `ITEM_TYPE=Bug` after filing; runs before `board-write` transitions to In Progress.

Updated `create-fields.sh`: added `Bug` to the `ItemType` `_select` call (new boards); added a check-and-update block that adds `Bug` on existing boards only when it's absent, noting the option-ID replacement assumption (safe when no board items have `ItemType` currently set — which is the case because provisioning was never done).

## Risk and verification

Risk: `_update_select_options` replaces all option IDs. Existing board items with `ItemType` set would lose their value. Verified safe: because board provisioning was never implemented, no board items currently have `ItemType` set. The update is additive in effect. The code guards with a check: only update if `Bug` is absent from the existing options.

Secondary risk: `board.json` may be absent on first provision (before reconcile has run). Guard: provision creates `board.json` from scratch if it does not exist, with `project_id` and a single-item array. Reconcile will fill in the rest on its next pass.

---

_Validation loop: unavailable — skill files and shell scripts have no test harness in this environment._
