_Saga type: infrastructure migration. Repo: hall-of-automata-cli. Status: draft. Filed: 2026-07-20._

> **Draft notice:** This saga is a starting point, not a specification. Scope, verification criteria, and the plan table are provisional — all subject to revision as the feasibility scoping issue concludes. Do not dispatch KR items until the feasibility gate clears.

---

## Design Doc

### Problem Statement

Hall of Automata CLI is a Claude Code plugin. The invoker opens a session, Hall mounts via @-import chains, and every skill invocation runs inside the Claude Code runtime. This architecture has two hard constraints.

First, model lock-in. Claude Code is Anthropic-only. An invoker who prefers GPT-4o, Gemini, or a locally-hosted model cannot use it — the harness decides the model, not the invoker or the dispatch system. As A2T and other Hall users grow, this becomes a sourcing and cost constraint with no workaround inside the current architecture.

Second, a closed extension surface. Hall's entire plugin capability — hooks, session stack, tool access, skill loading — is bounded by what Anthropic exposes through the Claude Code plugin API. When Hall needs a primitive that isn't there, the only option is to wait. There is no fork path.

Pi (pi.dev) is an open-source, MIT-licensed agent harness that addresses both. It supports 15+ providers with mid-session model switching. Its extension API is TypeScript-native, richer than Claude Code's hook system, and the harness itself is forkable. The skill format (`SKILL.md` + YAML frontmatter with `name`, `description`, `compatibility`) is close enough to Hall's current format that migration at the skill layer is a frontmatter audit, not a rewrite. Invocation syntax (`/skill:name`) is identical.

### Scope

**In scope**
- Session extension: replace the Claude Code plugin entry point with a Pi session extension; `before_agent_start` injects Old Major persona without manual `/hall:open`
- Session stack migration: `CLAUDE.md` → `AGENTS.md`; @-import chain → `before_agent_start` returning modified `systemPrompt`
- Skills migration: SKILL.md frontmatter audit and port to Pi's `name`/`description`/`compatibility` schema; invocation syntax unchanged
- Progressive skill loading: only skill name + description at session start; full SKILL.md loaded on demand — native to Pi, net token efficiency gain over current @-import chain
- Sub-agent invocation: consultation flows (`hall:consult`) rewritten using Pi SDK `createAgentSession`
- Board context injection: `format-board-context.py` output fed into `before_agent_start` rather than @-imported
- Backward compatibility plan for existing Hall invokers during transition period

**Out of scope**
- GitHub MCP → Pi TypeScript extension (hall-infra Saga 1 — The Planar Shift)
- Changes to hall-of-automata dispatch CI (GitHub Actions layer stays)
- Multi-model specialist dispatch (hall-infra Saga 1)

### System Design

_(Provisional — subject to feasibility scoping)_

**Migration layers, ordered by cost:**

```mermaid
flowchart TD
    L1["Layer 1 — Skills (low cost)\nSKILL.md frontmatter audit\nInvocation syntax unchanged\nOwner: Snowball"]
    L2["Layer 2 — Session stack (medium cost)\nCLAUDE.md → AGENTS.md\n@-imports → before_agent_start\nProgressive skill loading\nOwner: Snowball"]
    L3["Layer 3 — Consultation sub-agents (medium cost)\nhall:consult → createAgentSession\nOwner: Snowball + Tomashco"]
    L1 --> L2 --> L3
```

**Token efficiency note:** Pi's progressive skill disclosure loads only name + description at session start; full SKILL.md is fetched on demand. This is a net reduction versus the current @-import chain, which loads all methodology files unconditionally. The gain is architectural, not automatic — it depends on not replicating the full @-import stack into `before_agent_start`.

### Verification Criteria

_(Provisional)_

| # | Criterion |
|---|---|
| VC1 | Old Major CLI persona active on first turn of a fresh Pi session without manual `/hall:open` |
| VC2 | All existing Hall skills invoke correctly under Pi; acceptance criteria unchanged |
| VC3 | Baseline session context ≤ current Claude Code baseline at session open |
| VC4 | `hall:consult` produces a consultation artifact via Pi `createAgentSession` |
| VC5 | Existing Hall invokers can migrate without losing plan state or board integration |

### Open Points

- **Feasibility gate (blocking):** GitHub extension build must be scoped and costed in hall-infra Saga 1 before any KR filing here. The CLI layer cannot be migrated until the GitHub tooling layer is ready.
- **Pi maturity:** Extension API stability and breaking-change policy need assessment.
- **Background bash replacement:** Session setup scripts (`setup.py`, `format-board-context.py`) run as shell subprocesses. Pi has no native background bash — extension-based subprocess execution needs a proof-of-concept.
- **Dual-harness period:** Hall invokers cannot take a hard cutover. A phased migration must be designed before any dispatch.

### Plan

_(Not yet populated — awaiting hall-infra Saga 1 feasibility gate)_

---

## Bug Fixes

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
