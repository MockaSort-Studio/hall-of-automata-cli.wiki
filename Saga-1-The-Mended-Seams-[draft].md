_Saga type: bugfix. Repo: hall-of-automata-cli. Status: draft. Filed: 2026-07-22._

> **Draft notice:** This saga is a starting point, not a specification. The bug list below is provisional — subject to discussion and refinement before any KR filing or dispatch. Outcome is a patch version increment (v1.3.x), not a minor/major bump — no new capability, no scope beyond what's already broken.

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

- **`CLAUDE_PLUGIN_ROOT` has no recovery path on a fresh install.** [#263](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/263)
- **Hard, undeclared PyYAML dependency in the roster-index build.** [#264](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/264)
- **`hall-projects` MCP server never configures in standalone mode.** [#265](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/265)
- **`plugin.json` permission allowlist has a stale tool-name prefix.** [#266](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/266)

**Pinned, not yet an issue:** standalone mode as a distinct code branch (vs. always resolving the target repo the same way, git-repo-ness only gating local file writes) — needs its own discussion before it's scoped.
