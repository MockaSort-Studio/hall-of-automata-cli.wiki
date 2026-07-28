_Saga type: infrastructure migration. Repo: hall-of-automata-cli. Status: draft. Filed: 2026-07-20._

> **Draft notice:** This saga is a starting point, not a specification. Scope, verification criteria, and the plan table are provisional — all subject to revision as the feasibility scoping issue concludes. Do not dispatch KR items until the feasibility gate clears.

> **Renumbered:** filed as Saga 1; renumbered to Saga 2 on 2026-07-22 to make room for Saga 1 — The Mended Seams, a bugfix cycle addressing issues found in Hall's own operation. Content and scope unchanged by the renumbering. Its Bug Fixes chapter (Mermaid/tag-semantics/Plan-verbosity/Appendices-template TODOs) moved to the new Saga 1 alongside the fresh findings.

> **Retitled:** "The Wandering Codex" renamed to "The Loosed Harness" on 2026-07-28 — this saga now represents hall-of-automata-cli v2.0.0. Content and scope unchanged by the retitling.

> **Redefined:** on 2026-07-28 the planning approach shifted from harness-layer-first ("what does Pi need") to product-first ("what does Hall CLI actually do, then how does each piece port"). Product Definition and Feature Mapping below are the current state of that work. Scope, System Design, and Verification Criteria are pre-redefinition content — kept for reference, superseded pending the feature-first rebuild.

---

## Design Doc

### Problem Statement

Hall of Automata CLI is a Claude Code plugin. The invoker opens a session, Hall mounts via @-import chains, and every skill invocation runs inside the Claude Code runtime. This architecture has three hard constraints.

First, model lock-in. Claude Code is Anthropic-only. An invoker who prefers GPT-4o, Gemini, or a locally-hosted model cannot use it — the harness decides the model, not the invoker or the dispatch system. As A2T and other Hall users grow, this becomes a sourcing and cost constraint with no workaround inside the current architecture.

Second, a closed extension surface. Hall's entire plugin capability — hooks, session stack, tool access, skill loading — is bounded by what Anthropic exposes through the Claude Code plugin API. When Hall needs a primitive that isn't there, the only option is to wait. There is no fork path.

Third, conversation dilution — a known Hall limitation, not specific to this repo. As a session runs longer, `old-major-cli.md`'s instructions compete with an ever-growing pile of conversation and tool output for salience; behavior that holds at turn 5 can drift by turn 50. The current @-import chain loads the full persona and all methodology unconditionally at mount, then never reinforces it — everything after that is dilution, not addition. Any redesign of the session stack needs to treat this as a design constraint, not an incidental side effect of the harness swap.

Pi (pi.dev) is an open-source, MIT-licensed agent harness that addresses both. It supports 15+ providers with mid-session model switching. Its extension API is TypeScript-native, richer than Claude Code's hook system, and the harness itself is forkable. The skill format (`SKILL.md` + YAML frontmatter with `name`, `description`, `compatibility`) is close enough to Hall's current format that migration at the skill layer is a frontmatter audit, not a rewrite. Invocation syntax (`/skill:name`) is identical.

_Note: the Pi-specific claims above (`before_agent_start`, `createAgentSession`, SKILL.md compatibility) are asserted from initial research, not yet verified against Pi's actual docs. Flagged, not yet resolved._

### Product Definition

Hall of Automata CLI is a local orchestrator that lets one invoker run a fleet of specialist coding agents without personally relaying instructions, tracking status, or reviewing every diff by hand. Old Major is the single conversational interface to that fleet — he talks, plans, and delegates; he never touches code himself.

What Old Major does for the invoker, as capabilities rather than mechanisms:

1. **Conversational intake** — invoker describes work in plain language; Old Major decides how much process it needs instead of making the invoker pick a ticket type.
2. **Design-first planning for big work** — initiative-sized work gets a living design document (problem, scope, system design, verification criteria) before any code is touched.
3. **Goal decomposition with an enforced hierarchy** — fuzzy asks become Objectives → Key Results → dispatchable Items, with a gate that prevents skipping straight to "just file a ticket."
4. **Specialist matching** — a named roster of domain-scoped agents; the invoker never has to know who's good at what.
5. **Unattended execution** — a dispatched task actually gets done — a specialist opens a PR — without the invoker relaying anything mid-flight.
6. **Closed-loop review** — PRs get judged and either accepted or kicked back with a concrete change request; nothing rots in limbo silently.
7. **Ground-truth status** — the invoker always sees real state, not a cache that's drifted from what's actually on GitHub.
8. **Scope guardianship** — Old Major pushes back on vague or creeping asks instead of just filing what he's told.
9. **Continuity across sessions** — decisions, rationale, and context persist so the invoker doesn't re-litigate settled questions.
10. **A dial on autonomy** — invoker chooses how much Old Major does unsupervised, from "propose and wait" to "merge what passes."
11. **Multi-invoker safety** — more than one human can run work through the same Hall without colliding.

### Feature Mapping

Each product capability mapped to what implements it today (Old Major's methodology prose, and/or a skill file). Status marks how far the v2.0.0 rethink has gotten on that row — `Refined` rows reflect actual discussion; `Unrefined` rows are still the original as-is mapping and should not be treated as settled.

| # | Feature | Old Major (methodology) | Skill(s) / mechanic | Status |
|---|---------|--------------------------|----------------------|--------|
| 1 | Conversational intake | The persona itself (`old-major-cli.md`), active from turn one | *none* — mechanic: `session_start` workflow (absorbs former `hall-open`: persona injection, agent index build, invoker verification, cron resume, live board/issue/wiki state) | Refined |
| 2 | Design-first planning | "Skill trigger map" → hall-saga trigger | `hall-saga` | Unrefined |
| 3 | Goal decomposition (OKR→KR→Item) | "Hierarchy is inviolable" | `hall-okr`, `hall-decompose` | Unrefined |
| 4 | Specialist matching | "Specialist routing" section | `hall-route` (+ `agent-index.json`, built by `session_start`) | Unrefined |
| 5 | Unattended execution | "Dispatch discipline" | `hall-dispatch` | Unrefined |
| 6 | Closed-loop review | — | `hall-review`, `hall-reply` | Unrefined |
| 7 | Ground-truth status | "Source of truth = GitHub issue/PR state" | Shared primitive — live board/issue query, consumed by `session_start` (Old Major's own context), invoker-facing render (`hall-status`), and sub-agent context seeding (consultations, dispatch) | Refined |
| 8 | Scope guardianship | "Arguing-back discipline," "Mid-cycle scope discipline" | *none* — pure prose behavior | Unrefined |
| 9 | Continuity across sessions | "Consultation routing," "Artifact saving" | `hall-consultations` (+ Claude memory, no skill file) | Unrefined |
| 10 | Autonomy dial | "Autonomous execution" section | *none* — `automation_level` read/written inline, no dedicated skill | Unrefined |
| 11 | Multi-invoker safety | "Cross-board" dispatch rule | *none directly* — Phase 3 of `hall-decompose` checks it | Unrefined |

**Session lifecycle mechanic (not a feature):** `hall-open`/`hall-close` collapse into `session_start`/`session_end` extension hooks. Everything `hall-open` does today — persona injection, agent index build, invoker verification gate, cron resume for in-flight work, live board/issue/wiki peek — is context the conversation needs anyway; a Pi extension assembles it in parallel instead of the current sequential bash/python/MCP chain stitched together by prose instructions.

**Orphan skills** — exist today, don't map to any feature row, not yet resolved:
- `hall-repair` — failure remediation. Missing feature ("resilience"), or sub-behavior of #5/#6?
- `hall-init-board` — board provisioning. Infra prerequisite for #7, not a feature itself.
- `hall-prune` — local state cleanup. Hygiene, not product-facing.

### Open Threads

Pinned mid-brainstorm, not yet resolved:

- **Shared-primitive pattern.** Row #7 established that "live board/issue query" is one primitive with three consumers (session_start, invoker render, sub-agent seeding) rather than three separate implementations. Does the same pattern apply to row #4's `agent-index.json`? `session_start` builds it, `hall-route` consumes it for matching — one primitive with two consumers, or does routing need something session_start doesn't (fresher SHA check, catalog diffing)?
- **Prose-only behaviors.** Rows #8, #10, #11 have no skill file — they're behavior baked directly into `old-major-cli.md` prose, expected to just happen mid-conversation rather than being invoked. A skill is a discrete, loadable unit; a prose-only behavior depends on the full persona doc being in context when it matters. Decide whether v2.0.0 keeps that split or promotes these into explicit, triggered behaviors.
- **Sub-agent context injection.** If dispatched specialists and consultation sub-agents get seeded with live ground truth (per row #7) instead of a paraphrased summary in the issue body, that's a behavior change beyond a straight port — worth scoping as its own decision, not an incidental side effect of the Pi move.

### Scope

_(Pre-redefinition — see Redefined notice above. Kept for reference, not settled.)_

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

_(Pre-redefinition — see Redefined notice above. This layer-first framing is superseded by the feature-first approach; rebuild from Feature Mapping once rows are refined.)_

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

_(Pre-redefinition — see Redefined notice above. Provisional.)_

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

_Moved to [Saga 1 — The Mended Seams](<Saga-1-The-Mended-Seams-%5Bdraft%5D>) on 2026-07-22._
