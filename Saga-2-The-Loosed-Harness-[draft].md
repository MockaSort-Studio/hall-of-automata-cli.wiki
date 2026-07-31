_Saga type: infrastructure migration. Repo: hall-of-automata-cli. Status: draft. Filed: 2026-07-20._

---

## Design Doc

### Background

Hall of Automata CLI is a Claude Code plugin. The invoker opens a session, Old Major persona mounts as a general methodology, and every skill invocation runs inside the Claude Code runtime. 

Pi (pi.dev) is an open-source harness, MIT-licensed, TypeScript-native extension API, forkable, with native support for 15+ model providers and mid-session switching.

### Problem Statement

The current Hall of automata cli has three hard limits, addressable by porting the plugin to Pi.

**Model lock-in.** Claude Code is Anthropic-only. An invoker who prefers GPT-4o, Gemini, or a locally-hosted model cannot use it — the harness decides the model, not the invoker or the dispatch system. As A2T and other Hall users grow, this becomes a sourcing and cost constraint with no workaround inside the current architecture.
- Pi is model-agnostic: 15+ providers
 
**Closed extension surface.** Hall's entire plugin capability — hooks, session stack, tool access, skill loading — is bounded by what Anthropic exposes through the Claude Code plugin API. 
- Pi has no built-in permission model
- Pi offers a wider span of hooks
- Pi's extensions areCustomisable tools registered at runtime

**Conversation dilution** — a known Hall limitation, not specific to this repo. As a session runs longer, `old-major-cli.md`'s instructions compete with an ever-growing pile of conversation and tool output for salience; behaviour that holds at turn 5 can drift by turn 50. Currently it loads the full persona carrying methodology, long running conversation dilute the methodology (already stacking on claude system prompts) and the LLM may end up `interpreting` it leading to dirty outputs.
- Pi features ~10–20× tokens reduction for system prompting
- Pi's extension code never enters the LLM's context
- Pi's extensions cost zero incremental context
- Pi Progressively loads skills — full instructions loaded only on invocation

### Product Definition

Hall of Automata CLI is a local orchestrator that lets one invoker run a fleet of specialist coding agents without personally relaying instructions, tracking status, or reviewing every diff by hand. Old Major is the single conversational interface to that fleet — he talks, plans, and delegates; he never touches code himself.

Old Major's feature is end-to-end product design-to-implementation, autonomy-tunable at every stage:

1. **Design** — a standard methodology applied implicitly through conversational flow; the invoker talks, Old Major judges how much process the ask needs, and produces a living design document for initiative-sized work.
2. **Goal Formalization** — the design is translated into goals: Objectives → Key Results, via a structural gate that blocks skipping straight to a ticket, not a style guideline.
3. **Plan** — goals are decomposed into dispatchable tasks (Items) and batched into execution waves.
4. **Execute & Track** — a closed execution loop: route tasks to specialists (Hall-native specialist matching, a named roster the invoker never has to know), dispatch waves, review PRs, merge or kick back, and update the plan against live GitHub state. Multi-invoker safety prevents collision across invokers sharing the loop.

Running through all four: **Continuity via GitHub state** — GitHub (issues, PRs, board, wiki) is the durable, developer-visible continuity layer across sessions; local agent memory is short-term bridging only, never the source of truth.

### Feature Mapping

Each pipeline feature mapped to the skill(s) that implement it today. Starting point for refinement.

| Feature | Skill(s) |
|---------|----------|
| Design | `hall-saga` |
| Goal Formalization | `hall-okr` |
| Plan | `hall-decompose` |
| Execute & Track | `hall-route`, `hall-dispatch`, `hall-review`, `hall-reply`, `hall-status` |

**Session/local-state lifecycle mechanic (not a feature):** `hall-open`/`hall-close` — persona injection, agent index build, invoker verification gate, cron resume for in-flight work, live board/issue/wiki peek. `hall-prune` bookends it — cleans the local state `hall-open` provisions. Wraps every session; not a pipeline stage.

### Verification and testing — moved

Split out 2026-08-01 into its own cycle: **[[Saga-3-The-Gauntlet-of-Wits-[open]]]**. That saga's scope (state-model checks, golden-task sandbox, Popotron judge, CI wiring) grew large enough on its own to warrant separate OKRs rather than riding under the Pi-migration objective.

---

## Bug Fixes

_No bug fixes logged yet._
