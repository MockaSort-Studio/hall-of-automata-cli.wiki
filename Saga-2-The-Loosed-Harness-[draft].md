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

**Test cadence:** full suite runs at release time only — 3 runs per task, median + spread. Normal/routine testing is static + a single Harbor-driven pass (state-model check + metrics + assessment, no repeats).

**Open — to refine as work proceeds:** sandbox and golden task suite design — deferred, defined separately. See Appendix for Harbor/Pi/CI research.

### Appendix — Test Facility Research (Harbor)

**Tooling:** Harbor Framework (`harbor-framework/harbor`) — preserves each harness's native behavior (Claude Code, OpenHands, Codex CLI pre-integrated) under a shared task/verifier protocol. Not Terminus-2 — it neutralizes harness differences, wrong tool for a harness comparison.

**Architecture:** Tasks (instructions + environment + verifier) · Agents (`BaseAgent`: `name()`, `version()`, `setup()`, `run()`) · Environments (Docker/Daytona/Modal — likely covers the sandbox topic) · Verifiers (deterministic, or `grader_type: llm-judge`).

**Assessment agent:** `grader_type: llm-judge` scores criteria independently, preserved separately in `reward.json` (not blended). Rationale field is not a default output — add it ourselves in a per-task grader schema (Pydantic-model-defined). Confirmed via Reward Kit (the actual verifier package behind the grader): supports weighted multi-*criteria* aggregation (`weighted_mean` / `all_pass` / `any_pass` / `threshold`) — no redundant-judge majority voting. Judge reliability via repetition, if wanted, is on us — folds into the repeat-run design (3 runs/task at release, median + spread).

**Full-leverage audit — capabilities confirmed beyond what we'd already designed for:**
- **Native comparison matrix + results viewer.** Select multiple jobs for a side-by-side view across agent/model combinations; filter by agent/model/dataset/date; inspect rewards/durations/errors per task. This is the Claude-Code-vs-Pi release comparison — no custom dashboard needed.
- AI-powered failure summarization exists for job/verifier-level failures — distinct from and doesn't replace the assessment agent's deliverable-quality judgment.
- **Explicitly out of scope:** Hub / Sharing (public benchmark/leaderboard submission — ≥5 trials/task required to submit; we're not publishing) and Training Workflows (SFT export, RL rollout generation — a large part of what Harbor is built for). We're an evaluation-only consumer of Harbor; noted so the unused surface isn't mistaken for an oversight.

**Metrics:** ATIF's default schema lacks cache-tier split, timing, tool-error rate, thinking tokens — the raw data exists elsewhere, not missing:
- `TrajectoryConfig(raw_content=True)` preserves exact LLM responses (Claude Code, Terminus-2).
- Claude Code's own JSONL transcripts (`~/.claude/projects/`) carry full `input_tokens`/`output_tokens`/`cache_creation_input_tokens`/`cache_read_input_tokens` plus per-message timestamps.
- Pi RPC's `get_session_stats` returns input/output/cache-read/cache-write/total tokens natively.
- `result.json` per trial has phase timestamps (`environment_setup`/`agent_setup`/`agent_execution`/`verifier`) — total wall-clock duration for free.
- Pi's RPC event stream: message-boundary objects (`AssistantMessage`, `ToolResultMessage`) carry timestamps; the streaming execution events (`tool_execution_start`/`tool_execution_end`) do not. The adapter stamps its own wall-clock time on arrival of those events — client-side, not a Pi gap.

**Pi integration:** `BaseAgent` is the interface (not the `adapters/` directory, which is for benchmark/dataset porting). RPC (`--rpc`, headless JSON stdin/stdout) or SDK mode fits `setup()`/`run()`. Adapter must explicitly call `get_session_stats`, capture Pi's event stream into `AgentContext`, and stamp arrival time on `tool_execution_start`/`tool_execution_end` for the inference-vs-tool-exec split — Claude Code gets all of this for free via its own logs, Pi won't unless wired in.

**CI:** no template in Harbor's own repo — its CI is self-maintenance (lint, PyPI nightly, adapter-parity checks). `harbor run` is a plain CLI command; wiring it in is mechanical once everything above exists.

| Item | Status | Effort |
|---|---|---|
| Pi `BaseAgent` adapter | RPC/SDK mode confirmed viable | Medium |
| Custom metrics instrumentation | Mostly access, not capture — raw_content / JSONL / get_session_stats / result.json cover it | Small |
| Assessment/judge criteria authoring | Native `grader_type: llm-judge` scores per-criterion; add rationale field ourselves | Small–Medium |
| Hall-specific Harbor dataset (Tasks) | Deferred (golden task suite) | Large |
| Verifier scripts (state-model checklist) | Spec exists above | Medium |
| CI wiring | No template to copy; last in sequence | Small |

---

## Bug Fixes

_No bug fixes logged yet._
