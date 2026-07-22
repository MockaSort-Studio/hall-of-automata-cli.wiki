_Saga type: bugfix. Repo: hall-of-automata-cli. Status: draft. Filed: 2026-07-22._

> **Draft notice:** This saga is a starting point, not a specification. The bug list below is provisional — subject to discussion and refinement before any KR filing or dispatch. Outcome is a patch version increment (v1.3.x), not a minor/major bump — no new capability, no scope beyond what's already broken.

> **Provenance:** occupies the Saga 1 slot vacated when the Pi-migration draft was renumbered to [Saga 2 — The Wandering Codex](<Saga-2-The-Wandering-Codex-%5Bdraft%5D>) on 2026-07-22. The four process/doc TODOs below were carried over from that page's Bug Fixes chapter; everything after them is new, found during a live debugging session the same day.

---

## Design Doc

### Problem Statement

Hall's own operation has accumulated defects across two categories: process/documentation conventions drifting out of sync (diagram format, saga tag semantics, plan verbosity), and — found during a live `/hall:open` debugging session on 2026-07-22 — real runtime gaps in the standalone-mode session bootstrap that silently degrade functionality (missing board integration, fragile environment recovery, an undeclared hard dependency) without ever surfacing an error to the invoker.

**Success horizon:** an invoker running `/hall:open` in standalone mode gets a fully-functional session on the first try — board integration included — without hand-workarounds, on a machine that has nothing pre-installed beyond `gh` and Claude Code itself.

### Scope

**In scope:** the eight bugs listed below — six confirmed by direct code inspection and/or live reproduction, two carried over as process/doc TODOs.
**Out of scope:** anything requiring new capability or architectural change (that's Saga 2 territory); Pi migration is explicitly not touched here.
**Dependencies:** none — these are independent, atomic fixes.
**Risks:** none identified yet — pending the invoker's review pass.

---

## Bug Fixes

### Carried over from Saga 2 (process/doc TODOs)

**[TODO] Replace ASCII relationship diagrams with Mermaid across all Saga pages**
Saga pages (hall-cli, hall-infra, a2t-mrv) use ASCII art for entity hierarchies and flow diagrams. Mermaid is the standard for all documentation diagrams. Existing ASCII diagrams must be converted; all new sagas must use Mermaid from the outset.

Assign: Indiana Docs. Scope: audit all wiki pages across hall-of-automata-cli, hall-of-automata, and a2t-mrv wikis; convert ASCII diagrams to Mermaid `erDiagram`, `flowchart`, or `sequenceDiagram` as appropriate.

**[TODO] Saga Plan verbosity — stop at KR level; item detail belongs on the board**
Several Saga Plan sections include item-level detail (issue lists, blocked/dependency state, PR references). This information belongs on the project board, not in the Saga. Saga Plans must stop at the KR level: OKR title + KR title + status. No items, no blockers, no PR links.

Assign: Indiana Docs. Scope: audit and trim Plan sections in all active and complete Saga pages.

**[TODO] Enforce canonical saga title tags with defined semantics**
Saga filenames and status fields use ad-hoc labels (`active`, `draft`, `complete`). The canonical tag set is:

| Tag | Meaning |
|---|---|
| `draft` | Saga is being defined — scope and plan not yet settled |
| `open` | Saga is being worked — items are dispatched and in progress |
| `complete` | Saga is done — all KRs met and corresponding version shipped |

All existing saga pages and their filenames must be audited and migrated to the canonical tag set. The frontmatter `Status:` field and the filename suffix must match.

Assign: Indiana Docs. Scope: all saga pages across hall-of-automata-cli, hall-of-automata, and a2t-mrv wikis.

**[TODO] `hall-saga` skill has no template for Appendices**
The Phase 5 saga template (`skills/hall-saga/SKILL.md`) defines Problem, Scope, Use cases, System design, Verification criteria, Open points, and Bug Fixes — but no Appendices section. When ad hoc infrastructure/housekeeping notes (e.g. a2t-mrv's dev-deployment appendix) need documenting inside a saga's Design Doc, there's no defined format to follow; first pass without one produced an unreadable prose block.

Assign: Snowball. Scope: add an `### Appendices` subsection spec to the Phase 5 template in `skills/hall-saga/SKILL.md` — bold sub-label per entry, followed by a bulleted field breakdown (mirroring the density of Scope/System design), not free prose. Backfill the a2t-mrv Saga 0 Appendices entry as the reference example once the template lands.

### Found 2026-07-22 — live standalone-mode debugging session

A user-reported dump of a `/hall:open` run on a separate machine (target repo: Air2Tree-Platform) surfaced three issues. Old Major verified each against the live source (`skills/hall-open/*.md`, `scripts/hall-open-setup.py`, `.mcp.json`, `.claude-plugin/plugin.json`) rather than taking the report at face value, and found a fourth, more consequential bug in the process — independently reproduced in the same session by switching between two Hall projects (a2t-mrv → hall-of-automata-cli).

**[BUG] `CLAUDE_PLUGIN_ROOT` has no recovery path on a fresh install**
`hall-open/SKILL.md` Step 1 falls back to `~/.hall/session/.plugin-root`; if that cache file doesn't exist yet either (true on any first run), the variable ends up empty and the step only prints a `WARN` — there is no further recovery. Reproduced independently this session: opened with `CLAUDE_PLUGIN_ROOT` unset and no cache file present.

Assign: Snowball. Scope: add a fallback that parses the "Base directory for this skill: `<path>`" line the harness always injects when `SKILL.md` loads (present on every skill invocation, since the file had to be loaded from that path to display the instructions at all) — strip the trailing `/skills/hall-open` to recover the plugin root before falling back to a bare warning.

**[BUG] Hard, undeclared `import yaml` dependency in the roster-index build**
`hall-open/SKILL.md` Step 2 (roster index build) runs an inline Python heredoc that does `import yaml`. PyYAML is not a stdlib module, `install.sh` never checks for or installs it, and there is no prerequisite listed anywhere. On a machine without it (confirmed as the reported failure mode; this machine happened to already have PyYAML installed globally, so the gap wasn't hit here), the step fails outright with no documented fallback — the reporting user hand-transcribed the parsed roster data as a workaround, which a real end user wouldn't think to do.

Assign: Snowball. Scope: either (a) declare PyYAML as a checked prerequisite in `install.sh` with an actionable error/auto-install, or (b) replace the `import yaml` parse with a dependency-free approach, since `agents.yml`'s structure is regular enough that this may not need a full YAML parser. Prefer (a) unless (b) turns out trivial — a silent behavioral difference between "declared roster" and "hand-reconstructed roster" is worse than an extra prerequisite line.

**[BUG] Standalone-mode repo picker never checks a persisted `target_repo`**
`hall-open/SKILL.md` Step 1 gates the standalone org/repo resolution flow on `STANDALONE=true OR SLUG_STATUS=empty` — an OR. Since `STANDALONE` is true for anyone running Hall from a plain working directory with no git origin (the documented, primary standalone use case), `standalone-flow.md` re-runs its full org/repo resolution on every single `/hall:open`, even when `SLUG_STATUS` already came back `ok` two lines earlier from a cached `~/.hall/.config.json` `target_repo`. `standalone-flow.md` Step D (repo picker) has no short-circuit of its own either — it unconditionally calls the GitHub API and, with multiple repos in the org, prompts interactively every time.

Reproduced independently this session: after resolving `target_repo` once for `a2t-mrv`, switching to `hall-of-automata-cli` required pre-seeding `~/.hall/.config.json` and then manually skipping the standalone-flow re-invocation — the documented flow, followed literally, would have re-run the interactive org/repo picker from scratch.

Assign: Snowball. Scope: change the Step 1 gate from `OR` to `STANDALONE=true AND SLUG_STATUS=empty` (a resolved `SLUG` from cache should never re-trigger the picker), and additionally have `standalone-flow.md` Step D check for a persisted `target_repo` before calling the repos API — verify reachability (`gh api repos/... --silent`) rather than re-prompting.

**[BUG] `hall-projects` MCP server (board integration) never gets registered in standalone mode — the actual cause of "board not provisioned," independent of the `uv` question below**
`scripts/hall-open-setup.py` wraps its entire tail — `.claude/settings.json` unattended-permissions write, the git pre-commit hook install, *and* the `hall-projects` MCP server registration into `.mcp.json` — in a single `if not standalone:` block. Standalone mode is the documented way to run Hall from a home directory with no local target-repo checkout (exactly how both sessions today were run). Result: **no standalone-mode invoker ever gets the board-integration MCP server configured**, regardless of whether the target repo actually has a board. Reproduced twice in the same session: `a2t-mrv` (board #6) and `hall-of-automata-cli` (board #8) both fell back to "Board context unavailable (board not provisioned)" even though `gh project view` confirms both boards are live and populated (54 items on #8). The fallback message is actively misleading — it reads as "no board exists," not "the tool to read it was never wired up."

Assign: Snowball. Scope: decouple `hall-projects` MCP registration from the `not standalone` gate — standalone mode has no local `.mcp.json` to write to (no repo checkout), so this needs a real design decision, not just moving a conditional: options include a global MCP registration (`~/.claude/settings.json` or equivalent), a session-scoped inline MCP declaration written per project, or documenting a one-time manual step. Whatever lands, the `board-context.md` fallback message should also stop implying "not provisioned" when the real cause is "server not configured" — those are different failure modes and the current text conflates them.

**[BUG] `plugin.json` permission allowlist references a stale tool prefix**
`.claude-plugin/plugin.json`'s `permissions.allow` list includes `mcp__plugin_hall-of-automata_github__*` — missing `-cli` — which does not match the actual github MCP tool prefix seen live this session, `mcp__plugin_hall-of-automata-cli_github__*`. Likely drift from a repo rename. Found while investigating the MCP registration bug above, same file family.

Assign: Snowball. Scope: fix the prefix string in `.claude-plugin/plugin.json`; while there, check whether an entry for the `hall-projects` MCP tools (`mcp__hall-projects__*` or equivalent) is missing from the allowlist too, given the registration-gap bug above — once that's fixed, its tools will need to be pre-authorized the same way.

**Bonus, not yet filed as a separate item — flagged for discussion:** `uv`/`uvx` are not bundled with Claude Code and are not checked for anywhere in this plugin's install path, yet *two* bundled MCP servers depend on them (`hall-projects` via `uv run`, and the stock `fetch` server via `uvx mcp-server-fetch`). Confirmed absent on this machine (`which uv`, `which uvx` both empty). Neither server's absence produces a visible error — the tools just don't show up. Worth deciding whether `install.sh` should check/install `uv`, or whether the README's prerequisites table should gain a fifth entry alongside Claude Code / `gh` / PAT / GitHub App.
