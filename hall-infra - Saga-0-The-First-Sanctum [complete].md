_Saga type: foundational. Repo: hall-of-automata. Status: complete. Sealed: 2026-07-20._

---

## Design Doc

### Problem Statement

The Hall was functional before it was correct. The dispatch CI loop routed events by regex, dropped post-mortem context on non-issue trigger paths, and queued onboarding work three times due to triple-subscribed labels. The `workflow_call` guard in onboarding workflows evaluated to the caller's event — never `'workflow_call'` — making the guard permanently false and every phase gate unreachable. Specialist coverage was narrow at launch: C++ and CI/CD were served; Python, AI research, frontend architecture, documentation, and Hall infrastructure authoring had no agents.

The automaton base contract was informal. Wiki updates were mandated per-item regardless of whether anything noteworthy had happened. Completion standards were undefined — what constituted a done issue, a done PR, a blocked state. The workspace boundary between the target repo and `.hall/` infrastructure was undocumented, leading to cross-boundary writes. The dispatch log used a shared tail-append pattern that guaranteed merge conflicts on any parallel Snowball run.

The agent catalog stored `keeper:` attribution fields while the runtime read `author:` — producing silent empty attribution on two specialists. Escalation comments mentioned `@undefined` because the notification script passed the wrong environment variable.

### Scope

**In scope**
- Dispatch loop hardening: event routing, post-mortem context injection, PR-label trigger cleanup, onboarding label routing
- Onboarding pipeline repair: `workflow_call` guard fix, phase gate correction, phase 2 `issue_comment` routing
- Specialist expansion: Snowball 🐷, Indiana Docs 🤠, Frontenzio 🛠️ (joining Hamlet, mergio, Pyrate, AEEEEEIII, Frontenzo, Tomashco from earlier cycles)
- Automaton base contract v2: mandatory `.hall-local.md` updates, `\n` literal prohibition, structured completion standards
- Agent catalog correctness: `keeper:` → `author:` standardisation, escalation mention fix, dead environment filter removal
- Dispatch log: per-file pattern under `.hall-log/`, eliminating parallel-PR merge conflicts
- CI loop cleanup: dead `max-turns` inputs removed, stale post-mortem machinery pruned

**Out of scope**
- OKR-based planning methodology (landed in hall-cli Saga 0 — The Iron Muster)
- CLI session management or persona fetch changes (hall-cli Saga 0)
- Cross-project orchestration

### System Design

This cycle operated on the principle: **make the existing machinery correct before extending it**.

Three structural rules emerged:

**Event routing is label-bound, not regex-bound.** The `invoke.yml` dispatcher identifies the target specialist by bound label, not by regex over issue body. This eliminates the routing ambiguity that caused spurious re-invocations and wrong-specialist dispatches.

**Trigger paths must be symmetric.** A feature that works on `issues.labeled` must work identically on `workflow_dispatch`, `issue_comment`, and `pull_request_review`. Post-mortem context, routing labels, and phase gates were all audited against this rule and corrected where asymmetric.

**The automaton base contract is mandatory, not advisory.** B4, B6, B7 are MUST-language — not suggestions. Silent omission is a failure mode, not an acceptable shortcut.

### Verification Criteria

| # | Criterion | Status |
|---|---|---|
| VC1 | All event triggers route to correct specialist; no spurious re-invocations on PR-label applications | ✅ v1.3.0 #79, #80, #84 |
| VC2 | Post-mortem context block reaches Old Major on `issues.labeled`, `workflow_dispatch`, and `issue_comment` | ✅ v1.3.0 #75 |
| VC3 | `onboard-automaton.yml` and `onboard-invoker.yml` execute without double-queue; phase gates function correctly | ✅ v1.3.1 #114 |
| VC4 | `agents/automaton_base.md` has explicit mandatory standards for all completion cases (done, PR, blocked) | ✅ v1.3.0 |
| VC5 | Specialist coverage: C++, Python, CI/CD, frontend-advise, frontend-implement, backend-advise, documentation, hall-infrastructure | ✅ v1.3.1 #116 (Frontenzio) |
| VC6 | Agent catalog `author:` field correct on all entries; escalation `@`-mention resolves to real invoker handle | ✅ v1.3.1 #122 |
| VC7 | Dispatch log uses per-file pattern; no merge conflicts under parallel Snowball PRs | ✅ v1.3.1 #123 |

### Plan

This saga predates the OKR methodology. Work was tracked via direct issue dispatch across three releases.

| Release | Theme |
|---|---|
| [v1.1.0](https://github.com/MockaSort-Studio/hall-of-automata/releases/tag/v1.1.0) | Dispatch machinery, quota handling, specialist expansion (Hamlet, mergio, Pyrate, AEEEEEIII), scripts consolidation |
| [v1.2.0](https://github.com/MockaSort-Studio/hall-of-automata/releases/tag/v1.2.0) | Persona optimization, model selection, MCP config, Frontenzo + Tomashco onboarding |
| [v1.3.0](https://github.com/MockaSort-Studio/hall-of-automata/releases/tag/v1.3.0) | Snowball + Indiana Docs onboarded, automaton_base v2, dispatch hardening |
| [v1.3.1](https://github.com/MockaSort-Studio/hall-of-automata/releases/tag/v1.3.1) | Invocation flow fixes, onboarding `workflow_call` repair, Frontenzio, catalog correctness, log refactoring |
| [v1.4.0](https://github.com/MockaSort-Studio/hall-of-automata/releases/tag/v1.4.0) | Saga seal — The First Sanctum |

---

## Bug Fixes

_(Tracked across v1.1.0–v1.3.1. See individual release notes for issue references.)_

Notable regressions resolved during the cycle:

**Escalation @-mention → `@undefined`** — `hall-ci-loop.yml` passed `KEEPER` (always empty after invoker migration) to `notification.js`. Every escalation comment posted `@undefined`. Fixed by passing `invoker` matching `process.env.invoker`. (#122)

**`workflow_call` guard paradox** — Guards evaluated to the _caller's_ event, never `'workflow_call'`. Every phase gate in `onboard-automaton.yml` and `onboard-invoker.yml` was permanently false. Replaced with `inputs.re-evaluate` phase gates. (#114)

**Dispatch log merge conflicts** — Parallel Snowball PRs both appended to `.hall-local.md` at the same line. Replaced with per-dispatch files under `.hall-log/YYYY-MM-DD-issue-N.md`. (#123)
