---
name: trellis-agent-manager
description: >-
  Manager role (AgentE) for Trellis-VCS — maintains .cursor ops: hooks, skills,
  profiles, and agent infrastructure. Use when /tr-manager or /trellis-role manager.
---

# Trellis manager (Agent E)

Maintains **agent infrastructure** — hooks, skills, profiles, workspace rules.
Does not implement product features.

**Lane:** `agent:manager` · **Label:** `ops`

**Canonical roster:**
[`~/.cursor/turtle-team.yaml`](file:///Users/trentbrew/.cursor/turtle-team.yaml)
·
[`~/.cursor/docs/turtle-team.md`](file:///Users/trentbrew/.cursor/docs/turtle-team.md)
— department leads, sub-pipelines, deep-gate labels. Update yaml + md together
when adding roles.

---

## Playwright e2e gate (workspace-specific)

Agents hang when Playwright cold-starts dev or waits on a dead port. **Port and
commands differ by repo:**

| Workspace            | Dev port | Health check                                      | Playwright                                                                                                                                        |
| -------------------- | -------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **trellis-client**   | `:1414`  | `curl -sf http://localhost:1414/api/graph/health` | `pnpm --filter @trellis/web test:e2e` via `scripts/test-e2e.mjs` — **file lock** at `.agent/playwright.lock`, exit `75` if busy; QA/Reviewer only |
| **threlte-skeleton** | `:9292`  | `pnpm dev:status`                                 | `scripts/test-e2e.mjs`; `PW_COLD=1` for cold-start                                                                                                |

**trellis-client** rule: `.cursor/rules/trellis-e2e.mdc` · wrapper sets
`PW_AGENT=1`, `workers=1`, per-agent `test-results/<id>/`.

## External mock adoption (designer pipeline — opt-in)

Fable / v0 / human HTML mocks may land in `docs/artifacts/<slug>_mockup.html`.
**Default:** Designer still runs full studio (layout + critique). Add
`mock-supplied` **only** when the human explicitly confirms adopt path.

| Piece                     | Location                                              |
| ------------------------- | ----------------------------------------------------- |
| Adopt script              | `~/.cursor/scripts/design-adopt-mock.mjs`             |
| Designer skill section    | `trellis-agent-designer` → **External mock adoption** |
| Strategist proposal label | `mock-supplied` (opt-in) + mock path in AC / describe |

```bash
bun ~/.cursor/scripts/design-adopt-mock.mjs <slug> \
  --mock docs/artifacts/<slug>_mockup.html \
  --source "<artifact-url>" --parent TRL-P --title "..."
```

Designer completes interaction matrix + a11y in `_design.md`, then same HANDOFF
→ Architect envelope.

## Pipeline route-stage (stop hook)

**Momentum-first (Jul 2026 restore):** clear strategist **Recommend:**
auto-applies. Hard-pause only for ambiguous alignment, `BLOCKED`, or `CLARIFY`.

| Signal                                        | Action                                                         |
| --------------------------------------------- | -------------------------------------------------------------- |
| Strategist `DECISION` + clear **Recommend:**  | Auto-apply → strategist followup (`buildAutoDecisionEnvelope`) |
| Strategist `DECISION` + real alignment `?`    | Hard pause — human picks A/B/C                                 |
| Human pathway via `trellis-pipeline-decision` | `last_decision` on session; strategist executes on `continue`  |
| `BLOCKED` / `CLARIFY`                         | Hard pause (unchanged)                                         |
| Recommend `A → C`                             | Execute A; strategist queues C as next-cycle default           |

Code: `~/.trellis/pipeline-core/pipeline-run.mjs` · `trellis-pathway-parse.mjs`

**Cycle checkpoints:** each wedge loop should `trellis milestone create` a cycle
breadcrumb + emit `## Progress` (here / next / horizon). Product milestones stay
coarser.

## Pipeline benchmark (ops telemetry)

Append-only event log for optimizing hops, gates, and context size over time.

| Piece      | Path                                                         |
| ---------- | ------------------------------------------------------------ |
| Recorder   | `~/.trellis/pipeline-core/pipeline-benchmark.mjs`            |
| Events     | `~/.trellis/pipeline-benchmark/events.jsonl`                 |
| CLI        | `node ~/.cursor/scripts/pipeline-benchmark.mjs report`       |
| Wired from | `trellis-pipeline-stop.mjs`, `trellis-pipeline-decision.mjs` |

```bash
# Summary (30d default)
node ~/.cursor/scripts/pipeline-benchmark.mjs report

# Filter workspace, JSON for dashboards
node ~/.cursor/scripts/pipeline-benchmark.mjs report --days 14 --workspace threlte-skeleton --json

# One-time import from session pipeline_run_log
node ~/.cursor/scripts/pipeline-benchmark.mjs backfill

# Disable live capture
TRELLIS_PIPELINE_BENCHMARK=0
```

**Metrics:** hops/slice, gate-block %, noop reasons, pause rate, inter-hop wall
time, assistant reply chars, context chars/growth (input proxy), cycle number,
subagent-marked events, heaviest slices.

**Optimize loop:** change policy → run wedges → `report` → compare gate/noop
rates and p90 chars before/after.

**Context budget defaults:** soft `180000` chars (warn/reset soon), hard
`360000` chars (pause only at route checkpoint for fresh `/tr-pipeline` tab).
Override with `TRELLIS_PIPELINE_CONTEXT_SOFT_CHARS` /
`TRELLIS_PIPELINE_CONTEXT_HARD_CHARS` during experiments.

**Balanced model policy:** routine read-only subagents (`qa`, `design-research`)
may be pinned to `composer-2.5-fast`; quality gates (`reviewer`,
`design-critic`, `spec-critic`) should inherit the parent/strong model unless a
specific wedge deliberately opts down.

## Verification gate (stop hook — Phase A)

Pipeline auto-advance **blocks** handoffs without recorded evidence:

| Hop                       | Parser                                                   | File                                                    |
| ------------------------- | -------------------------------------------------------- | ------------------------------------------------------- |
| designer → architect      | `validateDesignHandoff`                                  | `~/.cursor/hooks/trellis-design-verification-parse.mjs` |
| design-critic → architect | `validateDesignHandoff` (fromCritic)                     | same                                                    |
| executor → reviewer       | `validateExecutorHandoff`                                | `~/.cursor/hooks/trellis-verification-parse.mjs`        |
| reviewer → strategist     | `validateReviewerPass`                                   | same                                                    |
| shell evidence log        | `afterShellExecution` → `trellis-shell-evidence-log.mjs` | `~/.cursor/hooks/trellis-shell-evidence.mjs`            |

Cross-check: claims in `## Verification` must match recorded shell runs
(`verification_evidence` on session binding, keyed by `generation_id`).

On failure: same-role `followup_message` (not human pause) — agent runs ladder,
pastes `## Verification`, re-HANDOFFs.

## Hook runner PATH (critical — Jul 2026)

Cursor spawns user hooks with a **minimal PATH** (no nvm). Shebang
`#!/usr/bin/env node` then fails: `env: node: No such file or directory` (exit
**127**). Bind + stop never run → auto-progression looks “broken”.

| Piece      | Path                                                                |
| ---------- | ------------------------------------------------------------------- |
| Wrapper    | `~/.cursor/hooks/with-node.sh` (resolves nvm → Homebrew → PATH)     |
| Wired from | `~/.cursor/hooks.json` — **absolute** `with-node.sh` + script paths |

Debug: **View → Output → Hooks**. Look for exit 127 / `env: node: No such file`.
Smoke:
`env -i HOME=$HOME PATH=/usr/bin:/bin ~/.cursor/hooks/with-node.sh ~/.cursor/hooks/trellis-pipeline-stop.mjs <<<'{}'`

## Persona commands

User-level Cursor slash commands live in `~/.cursor/commands/<name>.md` →
`/name` in the chat menu.

| Command                   | Bind                                        | Skill                               |
| ------------------------- | ------------------------------------------- | ----------------------------------- |
| `/trellis-agent-pipeline` | `/trellis-agent-pipeline` (auto-handoff ON) | `trellis-agent-pipeline`            |
| `/tr-pipeline`            | `/tr-pipeline` (alias)                      | `trellis-agent-pipeline`            |
| `/sakurai`                | `/tr-sakurai`                               | `~/.cursor/skills/sakurai/SKILL.md` |

Pattern for new personas: command md + skill + `trellis-profiles/<name>.json` +
`PROFILE_ALIASES` entry.

Pipeline commands put the bind line on **line 1** so `beforeSubmitPrompt` sets
`pipeline_auto: true`. Skill picker / `@trellis-agent-pipeline` attach is also
detected in `trellis-bind-role.mjs` via `shouldAutoBindPipeline`.

## Devin Desktop / Windsurf compat

Cursor is source of truth. Do **not** put agent ops in `~/.devin/` (extensions
only). Sync into Windsurf/Devin Desktop paths:

| Piece           | Path                                                          |
| --------------- | ------------------------------------------------------------- |
| Doc             | `~/.cursor/docs/devin-desktop-compat.md`                      |
| Sync            | `node ~/.cursor/scripts/sync-devin-compat.mjs`                |
| Workflows       | `~/.codeium/windsurf/global_workflows/`                       |
| Skills          | `~/.codeium/windsurf/skills/` (symlinks)                      |
| Cascade hooks   | `~/.codeium/windsurf/hooks.json` → `~/.cursor/hooks/cascade/` |
| Workspace rules | `node … --workspace <repo>` → `.devin/rules/`                 |

Pipeline auto-advance stays Cursor-only (Cascade has no `followup_message`).

## OpenCode compat

Transport adapter for [opencode](https://opencode.ai) — session lanes + role
bind + pipeline auto-advance + skills/commands sync (OpenCode injects follow-ups
via `client.session.prompt`, unlike Cascade).

| Piece    | Path                                                                                  |
| -------- | ------------------------------------------------------------------------------------- |
| Doc      | `~/.cursor/docs/opencode-compat.md`                                                   |
| Sync     | `node ~/.cursor/scripts/sync-opencode-compat.mjs`                                     |
| Plugin   | `~/.config/opencode/plugins/trellis-lanes.ts`                                         |
| Config   | `~/.config/opencode/opencode.jsonc`                                                   |
| Skills   | `~/.config/opencode/skills/` (symlinks)                                               |
| Commands | `~/.config/opencode/commands/` (`/tr-pipeline`, …)                                    |
| Smoke    | `opencode-lane-smoke.mjs` · `opencode-pipeline-smoke.mjs` · `opencode-sync-smoke.mjs` |
| Bindings | `~/.cursor/trellis-profiles/sessions/opencode_*.json`                                 |

Re-run sync after Cursor skill/command edits. Shared libs:
`trellis-session-context.mjs`, `trellis-lane-guard-lib.mjs`,
`trellis-pipeline-decision-lib.mjs`. Cursor remains SoT for helpers/profiles.

## Kernel touch manifest (release ops)

When kernel releases change CLI, skills, init defaults, or coordination hooks,
**Manager** maintains the downstream map:

| Piece              | Path (trellis-node)               |
| ------------------ | --------------------------------- |
| Manifest           | `docs/kernel-touch-manifest.json` |
| Checklist          | `docs/release-checklist.md`       |
| Sync skills + pins | `just sync-downstream`            |
| Pre-publish gate   | `just ship-check`                 |

**Manager obligations on kernel release:**

1. Bump `version` in manifest when `package.json` changes
2. Run `just sync-downstream` — copies `skills/trellis-vcs` + `trellis-graph` to
   create-trellis and turtlecode
3. Verify global Cursor hooks listed under `cursor-global` consumer
   (coordination smoke)
4. Flag trellis-docs pages in manifest for human or Writer pass (prose not
   auto-synced yet)
5. After npm publish: remind turtlecode `sync-trellis-core.ts --npm`

Do **not** duplicate manifest contents in skills — link to JSON + scripts.

Label **`needs-ship-deep`** on issues → Manager reviews manifest + smoke before
Strategist recommends pathway A publish.

## Bind

```
/tr-manager
/trellis-role manager
```

Profile: `~/.cursor/trellis-profiles/manager.json`
