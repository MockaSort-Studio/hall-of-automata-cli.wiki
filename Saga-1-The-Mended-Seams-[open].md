_Saga type: revision. Repo: hall-of-automata-cli. Status: draft. Filed: 2026-07-22._

---

## Design Doc

### Problem

GitHub is the authoritative source for everything formalized about a project — OKR state, design decisions, issue/PR state, history. Everything Hall currently persists locally that replicates any of that (`context.md`, `board-context.md`, `plan.json`, a copied `old-major-cli.md`, pre-rendered specialist overlays, session-switch detectors) exists only because nothing forced the question of whether it needed to. Local storage should hold exactly two kinds of thing: tiny operational config (which org, which repo, automation level), and knowledge that's genuinely incomplete — brainstorming, in-progress reasoning, temporary invoker–Old Major context that hasn't landed on GitHub yet. The second category is Claude's memory, atomic per project, never a Hall-native file.

Old Major never implements — it orchestrates via live GitHub reads. Methodology and registry data get read directly as part of `/hall:open`'s own instructions, same as every other skill fragment already gets read and applied in a session. Nothing needs to persist past the read, and no CLAUDE.md — not even a pointer — is worth maintaining for Old Major's own use.

### Use cases

| Actor | Action | Success criterion |
|---|---|---|
| Invoker | Cold `/hall:open`, first time ever | `<org>/<slug>/config.json` created; methodology and registry read directly, nothing written for them |
| Invoker | Switches project mid-conversation | Old Major asks one-shot vs. switch; one-shot writes to the target project's atomic memory and continues; switch writes the new `org/slug` to `~/.hall/.repo-slug`, re-reads `config.json` + that project's memory, and states an explicit re-anchor line — no manual invoker action, no `/clear` |
| Old Major | Needs plan/dispatch state | Reads GitHub board/issue/PR directly, always |
| Old Major | Consults a specialist persona inline | Renders that one specialist's overlay on demand; the other nine are never touched |

### System design

```mermaid
flowchart TD
    Plugin["Plugin (installed, on disk)\nold-major-cli.md — read directly, never copied"]
    Hall["~/.hall/\nplugin-root\nagent-index.json + .sha"]
    Org["~/.hall/&lt;org&gt;/\ninvoker.json"]
    Proj["~/.hall/&lt;org&gt;/&lt;slug&gt;/\nconfig.json only"]
    GH["GitHub — authoritative\nboard / issues / PRs / wiki"]
    Mem["Claude memory\none atomic file per project"]

    OldMajor -->|reads directly, each open| Plugin
    OldMajor -->|reads, SHA-gated refresh| Hall
    OldMajor -->|reads| Org
    OldMajor -->|reads| Proj
    OldMajor -->|live reads/writes, always authoritative| GH
    OldMajor -->|reads when relevant, writes as things happen| Mem
    Mem -.->|once formalized| GH
```

Registry refresh: fetch `agents.json` from `hall-of-automata`, compare against `agent-index.sha`, rebuild `agent-index.json` only on mismatch, discard the raw fetch.

Project switch: Old Major recognizes a cross-project request → asks one-shot vs. switch → one-shot appends to the target project's atomic memory, current conversation continues untouched → switch: Old Major writes the new `org/slug` to `~/.hall/.repo-slug`, re-reads `config.json` + that project's memory, and states an explicit re-anchor line (active project, board, last-verified state) so subsequent reasoning re-derives rather than recalls.

No `/clear` requirement — Claude Code exposes no tool to self-clear or self-compact context, so a hard isolation guarantee was never actually enforceable by Old Major itself; it only ever depended on the invoker remembering to type it. Mechanical state (GitHub reads, `config.json`, memory) is always fresh regardless of context, since nothing is cached across the switch. The re-anchor statement is a discipline device against conversational conflation, not a hard isolation guarantee — and since every write action gates on a live read, conflation risk is bounded to advisory mistakes, never wrong writes.

### Verification criteria

| # | Criterion | How to prove |
|---|-----------|---------------|
| 1 | A cold `/hall:open` in an environment with zero prior local state reaches a working session | Wipe `~/.hall/`, run it, confirm it resolves org/repo and proceeds normally |
| 2 | A full dispatch → review → merge cycle completes using only live GitHub reads | Run one; confirm no `plan.json`-shaped file is created or read anywhere during it |
| 3 | A project switch loads the new project's file/config state cleanly — no stale reads carried over | Open A, switch to B, confirm `config.json`, board state, and memory reads all reflect B; conversational context is not required to be cleared |

### Appendix

**Folder structure — before**
```
~/.hall/
├── .config.json
├── invoker.json
├── personas/               .agents-yml, .agents-yml-sha, .fetched_at,
│                            automaton_base.md, roster-index.json
├── methodology/             old-major-cli.md
├── context/                 target-claude.md
├── session/                 .repo-slug, .plugin-root, .current-sha,
│                            .open_mode, .old-slug, CLAUDE-stack*.md,
│                            roster-index.md, claude-agents/*.md
├── cron-log.md
└── projects/<slug>/
    ├── config.json
    ├── context.md, board-context.md
    ├── board.json, board-meta.json
    └── session/CLAUDE-stack-project.md
    └── plans/<id>/plan.json, consultations/*.md
```

**Folder structure — after**
```
~/.hall/
├── plugin-root
├── agent-index.json
├── agent-index.sha
├── .repo-slug                 single line "<org>/<slug>" — sole source of
│                               truth for the active project, read fresh by
│                               every skill; no git detection, no config cache
├── cron-log.md
└── <org>/
    ├── invoker.json
    └── <slug>/
        └── config.json

~/.claude/projects/.../memory/
└── project_<slug>....md      atomic memory, one per project — lives here,
                               not under ~/.hall/ at all
```

No `~/.hall/.config.json` anywhere — retired entirely (`#312`, `#323`, `#324`). No `session/` directory either — flattened along with the rest of the invariant/project layer. Every skill that resolves the active project reads `~/.hall/.repo-slug` directly; nothing derives it from `git remote`/`gh repo view` (that's local-checkout detection, the exact thing cache-or-picker replaced) or from a separate cached-org file.

**Configs**
- **`~/.hall/.repo-slug`** — plain text, `<org>/<slug>`. Written once by the picker (`standalone-flow.md`) on a cold start or by a project switch; read fresh on every skill invocation. The only place `$ORG`/`$SLUG`/`$REPO` get derived from.
- **`<org>/invoker.json`** — `mode` (`invoker`), `verified_at`, `checks` (`hall_repo`, `team_member`). No fallback mode: Local Mode was pruned entirely (#282, in review) — verification failure now halts `/hall:open` rather than degrading to inline implementation.
- **`<org>/<slug>/config.json`** — `automation_level` (0|1|2), `board_project_number`

**`agent-index.json` schema** (renamed from `roster-index.json`, matching the upstream `agents.json` source)
```json
{
  "<specialist-slug>": {
    "display_name": "string",
    "roles": ["string"],
    "domains": ["string"],
    "scope_summary": "string",
    "model": "string"
  }
}
```

**Skill revision**
- **`hall-open`** — prune: standalone-flow as a mode, all context/board synthesis, CLAUDE-stack assembly, session markers. change: cache-or-picker resolution, reads methodology + registry + config directly, checks memory.
- **`hall-close`** — prune: legacy-import stripping, stack-file cleanup — nothing left to clean.
- **`hall-dispatch`** — change: writes board fields + issue labels directly, no plan.json.
- **`hall-reconcile`** — prune: entirely. Nothing to reconcile once nothing is cached.
- **`hall-review`** — change: drop plan.json read/write, already mostly reads live.
- **`hall-status`** — change: renders from a live board/issue query + label/PR scan, not plan.json. Status mapping uses issue labels; 
- **`hall-decompose`** — change: writes decomposition straight to GitHub sub-issues, no local staging.
- **`hall-prune`** — change: repurposed as a full clean of `~/.hall/` and cleans claude memory for each project
- **`hall-consultations`** — change: artifacts move to Claude memory, not `plans/<id>/consultations/`.
- **`hall-route`** — change: specialist overlay rendering becomes on-demand, not pre-built.

---

## Bug Fixes

<!-- one line per entry: **Title** — brief. [#N](link). No headers, no prose. -->

- **`hall-saga` Phase 5 template doesn't encode diagram/plan/tag/appendix/bug-fixes discipline.** [#268](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/268)
- **`CLAUDE_PLUGIN_ROOT` has no recovery path on a fresh install.** [#263](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/263)
- **`hall-projects` MCP server never configures in standalone mode.** [#265](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/265)
- **`plugin.json` permission allowlist has a stale tool-name prefix.** [#266](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/266)
- **Standalone mode is unnecessary — collapse repo resolution to cache-or-picker, remove local-checkout writes.** [#267](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/267)
- **Board provisioning has no clear owner, no dependency-wiring discipline, and an incomplete ItemType field.** [#278](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/278)
- **`hall-prune` glob and `old-major-cli.md` paths don't match `<org>/<slug>` two-level layout from #307.** [#310](https://github.com/MockaSort-Studio/hall-of-automata-cli/issues/310)
