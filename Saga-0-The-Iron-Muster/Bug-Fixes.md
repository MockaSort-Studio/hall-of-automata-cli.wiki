# Bug Fixes — The Iron Muster

_Bug fixes filed against Saga 0. One section per fix._

---

## Bug: hall-dispatch duplicates pre-filed issues (#250)

`skills/hall-dispatch` Step 5 unconditionally created a new GitHub issue for every ready task. When a task's issue was already filed by the `hall-okr` flow and `github_issue` written to `plan.json`, dispatch created a duplicate instead of applying the `hall:` routing label to the existing issue. Root cause: two missing pieces — dispatch had no `github_issue` pre-check, and hall-okr did not write the field back to `plan.json` after filing. Both gaps had to close together: the check is useless without the write.

**Fix:** PR [#260](https://github.com/MockaSort-Studio/hall-of-automata-cli/pull/260) — dispatch pre-checks `github_issue` and applies `hall:` label to the existing issue via `gh issue edit`; hall-okr Phase 5 writes `github_issue: <N>` to `plan.json` immediately after filing each Item.

Issue: [#250](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/250) · PR [#255](https://github.com/MockaSort-Studio/hall-of-automata-cli/pull/255) closed without merge (superseded by #260)
