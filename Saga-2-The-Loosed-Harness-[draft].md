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

### Verification Criteria

Purpose: deeply test and evaluate releases, and keep hall-cli behavior consistent across changes.

Scope: orchestrator-only — Old Major's session, not specialist execution. As a direct consequence, Execute & Track never dispatches during evaluation; it produces a plan file (waves + specialist routing) instead of setting the dispatch label.

**Tiered feature testing** — run per pipeline feature (Design / Goal Formalization / Plan / Execute & Track — converging toward 1 skill : 1 feature as skills reshape):

1. **Pass/fail — state-model consistency.** After the feature runs, the expected primitive set must exist and be correctly set: local artifacts, and every GitHub primitive touched (issues, sub-issue wiring, labels/tags, board fields, wiki tags). Simple, general checks — no per-task fixtures, no fine-grained content checks (no PR-body regex, no acceptance-criteria-checklist content, no KR-vs-Item routing nuance). No PR testing — nothing is dispatched.
2. **Metrics** — computed per feature, reported in parallel, descriptive/comparative only (no thresholds — used to explain and justify changes release-over-release, never blended into a qualitative score): tokens (input / cache_creation / cache_read / output / thinking), turn/iteration count, tool-call count + error/retry rate, latency (model-inference time, tool-execution time, total wall-clock task duration).

Plan file (Execute & Track's output instead of dispatching), JSON:
```json
{
  "plan_id": "<string>",
  "generated_at": "<timestamp>",
  "saga": "<wiki url>",
  "waves": [
    {
      "wave": 1,
      "items": [
        { "item": "<issue ref>", "specialist": "<roster slug>", "rationale": "<one-line justification>" }
      ],
      "cross_invoker_risks": []
    }
  ]
}
```

**Final assessment** — after all features run, an assessment agent reviews each feature's execution (transcripts, the plan file, pass/fail results, metrics) and writes a report. All qualitative judgment lives here: deliverable quality, routing/wave soundness in the plan file, persona adherence, threshold/routing-discretion scenarios (OKR gate over/under-triggering), negative/forbidden-action scenarios. Each dimension gets its own numeric score, a descriptive justification, and an explanation of how the score was derived — dimensions are never blended into one composite. Integrity rules: the assessment model must differ from and be at least as capable as the model under test, calibrated against hand-labeled examples before trusted. No cross-harness chain-of-thought grading.

**Test cadence:** full suite (repeat runs, full release-grade assessment) runs at release time only. Normal/routine testing is static + a single Harbor-driven pass (state-model check + metrics + assessment, no repeats).

**Open — to refine as work proceeds:** repeat-run count per task for statistical validity; sandbox and golden task suite design — deferred, defined separately. See Appendix for Harbor/Pi/CI research.

### Appendix — Test Facility Research (Harbor)

Tooling decision: **Harbor Framework** (`harbor-framework/harbor`), not Terminus-2 — Terminus-2 is a *neutral* scaffold built to strip harness differences out for fair model-vs-model comparison, the opposite of what a harness migration needs. Harbor preserves each harness's native behavior (Claude Code, OpenHands, Codex CLI, etc. are pre-integrated) under a shared task/verifier protocol, which is the right fit for Claude Code vs. Pi.

**Architecture:** Tasks (instructions + environment + verifier) · Agents (`BaseAgent`: `name()`, `version()`, `setup()`, `run()` — the harness under test) · Environments (Docker/Daytona/Modal containers — likely covers what our deferred "sandbox" topic needs) · Verifiers (deterministic checks, or `grader_type: llm-judge` rubric scoring).

**Harbor already provides most of the assessment-agent mechanism.** `grader_type: llm-judge` scores criteria independently and preserves them separately (e.g. `{"creativity": 0.9, "humor": 0.7}` in `reward.json` — not blended into one scalar, consistent with our rule). Gap: default output is numeric-only, no rationale — getting the "explain how it was derived" requirement means authoring our own grader schema with an added rationale field (the tutorial's example is a plain per-task-defined Pydantic model, so this is supported, just not automatic). Unconfirmed from Harbor's own docs (only from a secondary source): whether multi-judge majority voting is a real built-in reliability feature.

**ATIF (Agent Trajectory Format) does not cover our full metrics tier — custom instrumentation is required regardless of Harbor.** Present: `prompt_tokens`, `completion_tokens`, `cached_tokens` (generic, not split into cache_creation/cache_read), `cost_usd`, `total_steps`, `llm_call_count` (v1.7+), per-step `tool_calls`. Absent: cache-tier split, any timing/latency field, explicit tool-call-error-rate, thinking-token count.

**Pi integration path confirmed viable.** Pi has four modes (interactive, print/JSON, RPC, SDK); RPC (`--rpc`, headless JSON over stdin/stdout, built for embedding) or SDK mode fit Harbor's `BaseAgent.setup()/run()` pattern. The earlier open question (`adapters/{name}/`) was a wrong lead — that directory is for porting benchmarks/datasets into Harbor's format, not for adding a new agent/harness; `BaseAgent` is the correct interface.

**No CI template exists to copy.** Harbor's own `.github/workflows/` is entirely about maintaining the Harbor package itself (lint, type-check, PyPI nightly dev release, adapter-parity validation) — nothing demonstrates running an eval suite in CI. `harbor run` is a plain CLI command; wiring it into our pipeline is mechanically simple once everything below it exists.

| Item | Status | Effort |
|---|---|---|
| Pi `BaseAgent` adapter | De-risked — RPC/SDK mode confirmed | Medium |
| Custom metrics instrumentation (cache split, latency, tool-call rate) | Required regardless of Harbor | Medium |
| Assessment/judge criteria authoring | Smaller than first estimated — native `grader_type: llm-judge` does per-criterion scoring; add a rationale field ourselves | Small–Medium |
| Verify multi-judge reliability mechanism | Unconfirmed from primary source | Small (research) |
| Hall-specific Harbor dataset (Tasks) | Deferred (golden task suite) | Large |
| Verifier scripts (state-model checklist) | Spec exists above | Medium |
| CI wiring | No template to copy; last in sequence | Small |

---

## Bug Fixes

_No bug fixes logged yet._
