_Saga type: revision. Status: open. Filed: 2026-07-20._

---

## Problem Statement

The hall-of-automata-cli plugin launched with a functional but brittle foundation. Skills accumulated without documented triggers — invisible to invokers unless they typed the slash command from memory. Session management failed silently: slug derivation errors produced empty stacks, project switches left prior context contaminating the new session. The persona fetch hit N upstream API calls per session open when a single file would suffice. And there was no mechanism for invokers to state a development vision that OKRs could be derived from — each cycle started from raw issue filing, disconnected from any design document.

The result: automata work is well-executed but underdocumented; the skill surface is cluttered with dead and redundant files; the session stack carries more weight than it needs to; and there is no living thread connecting completed items back to the intent that motivated them.

---

## Scope

**In scope**
- Skill surface pruning — dead methodology files removed, redundant skills merged (hall-plan → hall-status), every kept skill has an explicit trigger in old-major-cli.md
- Session management — idempotency, project switch isolation, preload token budget, slug derivation reliability
- Persona fetch consolidation — bulk roster fetch replaced with agents.yml parse (≤ 2 API calls per session open)
- Saga-first development methodology — hall-saga skill, hall-okr full-chain extension, old-major-cli.md saga gate and scope discipline
- automaton_base documentation discipline — per-item wiki bloat replaced with saga-linked update criterion

**Out of scope**
- New automata domains or specialist capabilities beyond routing improvements
- Cross-project orchestration (multiple repos in one session)
- Marketplace or public API features

---

## Use Cases

**UC1 — Invoker starts a new dev cycle**
Stakeholders: Invoker
What: Describes a revision, new feature, or new product to Old Major
Success: Old Major runs hall-saga → design document posted to wiki → hall-okr derives OKRs and KRs from verification criteria → Items filed and wired → work on the board before any dispatch

**UC2 — Session opens fast and clean**
Stakeholders: Old Major, Invoker
What: hall-open runs on a project
Success: Session stack ≤ 4,000 tokens; persona fetch uses agents.yml (2 API calls max, 1 if SHA unchanged); .repo-slug derived without silent failure

**UC3 — Invoker switches projects**
Stakeholders: Invoker
What: hall-open called with a different project slug than the one currently loaded
Success: Prior project session layer fully cleared before new layer loads; no cross-project context; switch logged

**UC4 — Automaton completes an item**
Stakeholders: Specialist automaton
What: Opens a PR for a dispatched item; saga wiki link present in dispatch context
Success: If the item involved a non-obvious decision or notable finding, automaton appends a brief note to the saga wiki page. Spec-follow items with no surprises: no update needed

---

## System Design

The CLI operates on two structural principles established in this cycle:

**Lazy skill loading** — skills are read on demand when Old Major reaches that step in the persona's trigger map. Nothing is eagerly loaded except the session invariant stack.

**Two-phase stack** — Phase 1 (invariant: persona + methodology, SHA-gated, unchanged unless upstream changes) / Phase 2 (project: context + board, always rebuilt on open).

This cycle adds a third:

**Saga as source** — development cycles begin with a design document (the saga), not with raw OKRs. OKRs are consequences of the saga's verification criteria. Automata update the saga as work progresses — not at milestones, but when something worth recording happens. The saga wiki page is the living chronicle of the cycle.

The dispatch context is the connective thread: each specialist dispatch includes a `saga:` field (wiki URL + one-line scope summary) so automata know which cycle they are contributing to and where to direct saga updates.

---

## Verification Criteria

| # | Criterion | How verified |
|---|---|---|
| VC1 | All CLI skills ≤ 200 lines; no dead files in `methodology/`; CI orphan guard enforces it | `tests/validate-plugin.sh` passes; CI green |
| VC2 | Session preload ≤ 4,000 tokens on a real hall-open run | Token count logged during hall-open; assertion ≤ 4,000 |
| VC3 | hall-open with a new slug clears prior project session layer; cross-project bleed = 0 | Test case in test-session-start.sh or equivalent |
| VC4 | `scripts/hall-open-setup.py` uses agents.yml (≤ 2 API calls) and writes roster-index.json | Session open produces valid roster-index.json; no individual persona .md files fetched |
| VC5 | hall-open slug derivation handles git remote, config fallback, standalone mode — no silent empty slug | Four test scenarios pass (PR #213 acceptance criteria) |
| VC6 | `skills/hall-saga/SKILL.md` exists; guided run produces wiki page with all required sections | Wiki page exists after run; all sections present |
| VC7 | `skills/hall-okr/SKILL.md` derives full OKR → KR → Item chain from a saga wiki link in one session | One session produces filed OKR + KRs + Items, wired as sub-issues |
| VC8 | `methodology/old-major-cli.md` has saga-first gate, scope discipline, dispatch saga reference | All three present and testable in the file |
| VC9 | `agents/automaton_base.md` (infra) has saga update criterion; per-item wiki bloat removed | automaton_base no longer requires design-doc or diagnostic wiki pages per dispatch |

---

## Open Points

None. All scope is confirmed and assigned.

---

## Plan

| OKR | KRs | Active item | Verification criteria |
|---|---|---|---|
| [OKR 1 — End-to-end execution](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/175) | [KR 1.3](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/182) | [#238](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/238) | VC5 — slug derivation |
| [OKR 2 — CLI-authored stack](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/176) | [KR 2.6](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/188) | [#239](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/239) | VC4 — agents.yml fetch · VC2 — token budget |
| [OKR 4 — Idempotent hall-open](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/178) | [KR 4.3](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/194) | [#240](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/240) | VC3 — project switch isolation |
| [OKR 6 — Lean skill surface](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/214) | [KR 6.1–6.5](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/214) ✓ · [KR 6.6](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/243) · [KR 6.7](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/244) · [KR 6.8](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/245) | [#246](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/246) · [#247](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/247) · [#248](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/248) | VC1 — skill surface · VC6 — hall-saga · VC7 — hall-okr · VC8 — old-major-cli.md |
| [infra — automaton_base](https://github.com/MockaSort-Studio/hall-of-automata/issues/234) | — | [#234](https://github.com/MockaSort-Studio/hall-of-automata/issues/234) | VC9 — automaton_base |

---

_Filed 2026-07-20. Source issue: MockaSort-Studio/hall-of-automata-cli#249. Will be maintained here as work progresses._
