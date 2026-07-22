# [snowball] #263 — CLAUDE_PLUGIN_ROOT fresh-install recovery

**Date:** 2026-07-22
**Issue:** MockaSort-Studio/hall-of-automata-cli#263
**Skill:** `skills/hall-open/SKILL.md`

---

## What was broken

On a fresh install — `CLAUDE_PLUGIN_ROOT` unset and `~/.hall/session/.plugin-root` absent — Step 1 of `hall-open/SKILL.md` had no recovery path. It printed a warning and continued with `CLAUDE_PLUGIN_ROOT` empty, causing all downstream path expansions (`$CLAUDE_PLUGIN_ROOT/scripts/session-detect-switch.sh`, Step 3's `session-setup.md` read, Step 6's `invoker-gate.md` read) to silently fail.

## Root cause

The `CLAUDE_PLUGIN_ROOT` derivation block checked exactly two sources — the environment variable and `~/.hall/session/.plugin-root`. It ignored a third source that is always present during a skill invocation: the "Base directory for this skill: `<path>`" line the Claude Code harness injects into the skill's context. Stripping `/skills/hall-open` from that path reliably yields the plugin root. Because this source was not checked, a fresh machine had no self-healing path.

## Fix applied

Added an instruction block between the bash derivation block and the existing warning. When `CLAUDE_PLUGIN_ROOT` is empty after the env-var and cache checks, Claude reads the harness-injected "Base directory for this skill:" line, strips the trailing `/skills/hall-open`, and caches the result to `~/.hall/session/.plugin-root` before exporting it. The existing warning is preserved as the terminal fallback for the rare case where the harness line is also absent. No other steps changed.

## Risk and verification

**Risk:** The harness might not inject the "Base directory" line in all execution contexts (e.g. direct invocation rather than skill invocation). Verified by design: `hall-open` is only ever invoked as a skill (`/hall:open`), so the harness line is guaranteed present in its context. The preserved warning ensures any future edge case degrades to a clear diagnostic rather than a silent failure.
