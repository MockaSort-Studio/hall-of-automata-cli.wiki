_Saga type: infrastructure migration. Repo: hall-of-automata + hall-of-automata-cli. Status: draft. Filed: 2026-07-20._

> **Draft notice:** This saga is a starting point, not a specification. Scope, verification criteria, and the plan table are provisional — all subject to revision as the feasibility scoping issue concludes. Do not dispatch KR items until the feasibility gate clears.

---

## Design Doc

### Problem Statement

The Hall runs exclusively on Claude models. A user with access to GPT-4o, Gemini, Mistral, or any other provider cannot route tasks to those models from within Hall — the harness is Claude Code, and Claude Code is Anthropic-only. This is not a policy constraint that could be relaxed; it is architectural. The execution substrate does not support other providers.

Beyond model diversity, Claude Code is a closed harness. Its plugin API is controlled by Anthropic. When the Hall needs a primitive the plugin system doesn't expose, there is no recourse except waiting for Anthropic to build it. The extension surface is what Anthropic decides it is.

Pi (pi.dev) is an open-source, MIT-licensed agent harness that addresses both constraints. It supports 15+ providers and hundreds of models with mid-session switching. Its extension API is TypeScript-native, richer than Claude Code's hook system, and the harness itself can be forked. The skill format is nearly identical to Hall's — the migration cost at the skill layer is low.

### Scope

**In scope**
- Feasibility assessment: GitHub extension build (TypeScript `pi.registerTool()`), hook migration, session stack translation
- Multi-model dispatch pool: specialists run on different models selected at dispatch time
- Persona injection: `before_agent_start` replaces CLAUDE.md session stack for Old Major CLI
- Skills layer migration: SKILL.md format audit and port
- GitHub integration as Pi extension: replacing the GitHub MCP with a TypeScript Pi extension
- Claude Code hooks → Pi lifecycle events (`session_start`, `tool_call`, `tool_result`, `before_agent_start`)
- Sub-agent invocation via Pi SDK (`createAgentSession`)
- Backward compatibility plan for existing Hall users during transition

**Out of scope**
- MCP vs CLI tooling question (resolved separately as an inner/outer loop routing heuristic)
- Non-GitHub version control or CI/CD provider changes
- Changes to hall-of-automata dispatch CI (the GitHub Actions layer stays; only the invoker-side harness migrates)

### Use Cases

**UC1 — Multi-model specialist dispatch**
Stakeholders: Invoker, specialists
What: Old Major dispatches an item; the target specialist runs on a non-Claude model (e.g., GPT-4o for a Python task)
Success: Dispatch includes `model:` field; Pi harness selects provider and routes correctly

**UC2 — Persona injection at session open**
Stakeholders: Invoker
What: Invoker opens a Pi session; Old Major CLI persona is injected via `before_agent_start`
Success: Old Major is active from the first turn; no manual `/hall:open` required beyond the initial session extension load

**UC3 — Skill invocation unchanged**
Stakeholders: Invoker
What: Invoker types `/hall:dispatch` or `/hall:status` — identical to Claude Code experience
Success: Pi skill discovery loads the skill; execution matches current behavior

**UC4 — GitHub operation from Pi extension**
Stakeholders: Specialist, Old Major
What: Old Major calls a GitHub tool (file read, issue search, PR create)
Success: Pi extension handles the call; output is structured and matches current MCP response shape

### System Design

_(Provisional — subject to feasibility scoping)_

**Three migration layers, ordered by cost:**

**Layer 1 — Skills (low cost).** Pi's skill format (`SKILL.md` + YAML frontmatter with `name`, `description`, `compatibility`) is close enough to Hall's current format that migration is a frontmatter audit and rename pass. Invocation syntax (`/skill:name`) is identical. Snowball owns this.

**Layer 2 — Session stack and persona (medium cost).** CLAUDE.md → AGENTS.md rename; session stack (`before_agent_start` replacing @-import chain); board context injection via `before_agent_start` returning modified `systemPrompt`. Progressive skill loading is native to Pi — only skill name+description loads at startup, full SKILL.md on demand. This is a net token efficiency gain vs the current @-import chain.

**Layer 3 — GitHub integration (high cost, one-time).** GitHub MCP → Pi TypeScript extension. Tools registered via `pi.registerTool()` with Typebox parameter schemas. Auth via `pi.registerProvider()` or environment token. This is the critical path item — it must be designed and implemented before any specialist can operate in Pi. Snowball + Tomashco own the design; Snowball owns implementation.

**Token efficiency note:** Pi's progressive skill disclosure and surgical `before_agent_start` injection are expected to reduce baseline session context vs the current approach. This is architectural, not automatic — depends on not replicating the full @-import stack into `before_agent_start`.

### Verification Criteria

_(Provisional)_

| # | Criterion |
|---|---|
| VC1 | Pi GitHub extension: all Hall-used tool calls (get_file_contents, search_issues, push_files, create_pull_request, get_issue, get_team_members) work and return equivalent output |
| VC2 | Old Major CLI persona active on first turn of a fresh Pi session without manual intervention |
| VC3 | All existing Hall skills invoke correctly under Pi; acceptance criteria unchanged |
| VC4 | Dispatch of a task specifying a non-Anthropic model succeeds end-to-end |
| VC5 | Baseline session context ≤ current Claude Code baseline (measured at session open) |
| VC6 | Existing Hall invokers can migrate without losing plan state or board integration |

### Open Points

- **Feasibility gate (blocking):** GitHub extension build must be scoped and costed before KR filing. Snowball + Tomashco to run scoping issue.
- **Pi maturity:** Extension API stability, npm package release cadence, and breaking-change policy need assessment before committing a saga-scale effort.
- **Backward compatibility:** Hall currently has active invokers. A hard cutover is not acceptable — phased migration or dual-harness period must be designed.
- **Sub-agent invocation pattern:** `createAgentSession` is confirmed in the Pi SDK but not documented as a first-class workflow primitive. The dispatch model needs a working proof-of-concept before VC4 is committal.
- **Background bash replacement:** Hall's session scripts (setup.py, format-board-context.py, etc.) run as shell subprocesses. Pi has no native background bash. Extension-based subprocess execution needs a proof-of-concept.

### Plan

_(Not yet populated — awaiting feasibility scoping gate)_

Prerequisite issues to file post-saga-0 ship:
- [ ] GitHub extension feasibility scoping (Snowball + Tomashco) — blocks all KR filing
- [ ] Pi API stability and maturity audit (Snowball) — informs commitment timeline

---

## Bug Fixes

_(None yet — saga is pre-dispatch)_
