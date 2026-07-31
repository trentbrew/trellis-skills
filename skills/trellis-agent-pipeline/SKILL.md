---
name: trellis-agent-pipeline
description: >-
  Single-tab Trellis pipeline mode. Auto-advances strategist → designer (if
  needed) → architect → executor → reviewer via stop hook. Bind with
  /trellis-role pipeline. Use when running the full wedge without multi-tab
  baton-passing. Shorthand: /tr-pipeline, /tp on|off.
---

# Trellis pipeline (single tab)

**Pipeline mode** runs the full Trellis wedge in one Agent tab. A `stop` hook
reads your turn banner + YAML footer, rebinds the next role, and auto-submits
the handoff — no human copy-paste between passes.

## Bind

Any of these on message 1 (alone — no `@files`):

```
/tr-pipeline
/tr-pipeline on
/tp on
/trellis-role pipeline
/trellis-role pipeline on
/trellis-agent-pipeline
/trellis-pipeline on
```

Then start work, e.g. `Start TRL-34 — configure views tab`.

Toggle without rebinding:

```
/tr-pipeline on
/tr-pipeline off
/tp on
/tp off
/trellis-pipeline on
/trellis-pipeline off
```

## Flow

```
strategist → designer? → design-critic? → architect → executor ⇄ reviewer → strategist (route) → human
```

`design-critic` macro hop only when proposal has `needs-design-deep` (Designer
hands off to critic, not Architect).

| Pause (human acts)                | Auto-continue                            |
| --------------------------------- | ---------------------------------------- |
| Ambiguous route `DECISION`        | `HANDOFF` / `REJECT` between macro roles |
| `CLARIFY` / `BLOCKED`             | Clear route **Recommend:**               |
| Rework limit exceeded (default 3) | Standing `last_decision`                 |

On any pause, the stop hook **hard-stops** (no auto agent turn). Read the
agent's `## Pipeline summary` in-thread; pause recap is also stored on the
session binding. **Every pass that pauses for human must include
`## Pipeline summary`** per `trellis-handoffs` — 3–5 bullets: landed, issue,
needs you, recommend.

**Momentum-first:** route stage still emits `to: human` · `DECISION`, but the
stop hook auto-applies a clear **Recommend:**. It pauses only for a real
alignment question, `CLARIFY`, `BLOCKED`, or rework limit.

**Epic continuity:** after you pick pathway **B**, say `continue` or `pathway B`
on subsequent slices in the same tab — or open a **new tab** for a fresh UI
wedge to avoid context bloat.

## Your obligations (every pass)

1. Load the **current role skill** named in the handoff prompt
   (`trellis-agent-strategist`, etc.)
2. Follow `trellis-handoffs` — end every pass with turn banner + YAML footer
3. Write on the **current role's lane** only
4. **Session isolation:** each tab has its own VCS lane (`TRELLIS_LANE_ID` from
   hooks). Never share profile-static lanes across tabs. Edit under
   `TRELLIS_EDIT_ROOT` when worktree bind is on.
5. Do not ask the human to switch tabs — the hook handles transport

## Compact baton

Every handoff should carry only what the next role needs:

| Field    | Keep it compact                                                                  |
| -------- | -------------------------------------------------------------------------------- |
| Delta    | What changed since the prior pass                                                |
| IDs      | `re`, parent spec/review IDs, AC refs                                            |
| Evidence | Command names + exit codes; cite stored issue/checkpoint instead of pasting logs |
| Blocker  | One concrete blocker, if any                                                     |
| Next     | The role and exact first action                                                  |

Do not reprint full graph triage, terminal output, or prior summaries once they
are in Trellis issues/checkpoints. Prefer file/issue refs over pasted blobs.

## Usage discipline (pipeline mode)

**Allowed Task subagents in pipeline mode:**

| Role       | Subagent                           | When                                            |
| ---------- | ---------------------------------- | ----------------------------------------------- |
| Strategist | `explore` (readonly)               | Post-review PASS triage — large graph           |
| Any        | `trellis-investigate` (readonly)   | Op-log / lane / process ambiguity before writes |
| Designer   | `design-research`, `design-critic` | Studio sub-pipeline (required)                  |
| Reviewer   | `qa` (readonly)                    | UI wedges before PASS                           |

**OpenCode Task tool:** `description` is required. Use `/tr-investigate`
(subtask) or pass a short `description` plus full `prompt`. Do not `resume`
empty subtasks.

Do **not** spawn subagents for impl, spec, or review transport — those are macro
roles. Shell + trellis CLI remain the default for simple checks.

Verification gates (executor/reviewer/designer) stay strict — momentum-first
only changes **route-stage** DECISION auto-apply, not evidence requirements.

## Model policy (balanced spend)

- Default parent pipeline turns: Cursor Auto / Composer; Max Mode off unless the
  task needs the full model window.
- Cheap pinned subagents: `qa` and `design-research` use `composer-2.5-fast`
  because they mostly run commands or gather references.
- Keep `reviewer`, `design-critic`, and `spec-critic` on inherited/stronger
  models; these are quality gates, not token-saving targets.
- Avoid parallel subagents unless they search independent areas or shorten a
  critical path enough to justify separate billing.

```bash
trellis issue list
trellis issue show TRL-N
trellis issue describe TRL-N "…"
trellis milestone create -m "Cycle: …"
```

## Strategist in pipeline mode

On REVIEW PASS route stage: still run mandatory post-review protocol (ack →
triage → recommend → pathways → **progress strip** → cycle checkpoint). End with
`to: human` · `DECISION`.

**Momentum-first (default):** a clear `## Pipeline summary` **Recommend:** is
auto-applied by the stop hook. Do **not** bait a pause with
`Needs you: Pick pathway A/B/C`. Use
`Needs you: Nothing — proceeding with A (say pathway B to override)`.

Hard-pause only when priorities are genuinely unclear (real alignment `?`
without a default) or on `BLOCKED` / `CLARIFY`.

Typical default chain after a clean pass: **A → C** (ship, then queue cleanup /
harden as the next cycle). Prefer that over re-asking every time.

### Epic standing decision

When session binding has `last_decision` (human pick **or** auto-applied
Recommend):

- **Clear Recommend / standing B:** hook auto-continues — strategist executes.
- **After human picks B:** `last_decision.continues` carries across sibling
  slices until contradicted.
- **Ambiguous DECISION:** hard pause until human replies.

Clear standing decision when the human picks a different pathway in prose or the
epic closes.

### Cycle checkpoint

Each full wedge loop is a graph **checkpoint**:

```bash
trellis milestone create -m "Cycle: <title> — pathway <A|B|C> — <one-liner>"
```

Product milestones stay coarser (demo / release). Cycle checkpoints are the
breadcrumbs.

Route progress should stay short:

```markdown
## Progress

|             |                                      |
| ----------- | ------------------------------------ |
| **Cycle**   | <title> · checkpoint created         |
| **Context** | <ok / high / reset after this cycle> |
| **Here**    | <verified slice>                     |
| **Next**    | **A** ship → then **C** cleanup      |
| **Horizon** | <later wedge IDs>                    |
```

### Human decision pickup

When `## Trellis pipeline — human decision (structured)` **or**
`## Trellis pipeline — auto decision (structured)` appears in context, execute
immediately — do not re-menu.

### Route stage rule

Emit `## Progress` + `## Pipeline summary` before the turn banner. Clear
Recommend → auto-continue. Ambiguous → pause.

## Review integrity

Reviewer runs in the same thread as executor. Stay in **reviewer** obligations:
read-only for source edits, enumerate failures with `re` paths on REJECT. Lane
guard enforces reviewer write restrictions when rebound.

**Automated gate:** Reviewer must run `pnpm check` + `pnpm test:e2e` (or invoke
`/qa`) before PASS on UI wedges. Manual "looks fine" is not sufficient.

**Pipeline mode:** `## Verification` block required before HANDOFF to strategist
— stop hook blocks without `REVIEW: PASS`, `pnpm check: exit 0`, and green e2e
line (or tooling waiver for non-UI wedges).

## Kernel touch-surface (ship pathway only)

Do **not** load release runbooks on every wedge. When the human picks **pathway
A — Ship** and the wedge touched kernel surface (CLI, skills, init defaults,
hooks, coordination), the **strategist** must pause with `DECISION` and point
at:

1. `docs/release-checklist.md` (in `trellis-node`)
2. `just ship-check` then `just sync-downstream`
3. Manifest: `docs/kernel-touch-manifest.json`

Manager owns manifest updates when consumers change. Pipeline only **signals**
the gate — it does not run cross-repo sync itself.

Optional label `needs-ship-deep` on kernel release issues → Manager macro pass
before npm publish.

## Debugging

- Hooks output channel: look for `trellis-pipeline-stop.mjs` (stderr shows pause
  / bad-status noops)
- **Benchmark:** `node ~/.cursor/scripts/pipeline-benchmark.mjs report` — hops,
  gate-block %, noop reasons, assistant chars (token proxy). Log:
  `~/.trellis/pipeline-benchmark/events.jsonl`. Docs:
  [`~/.cursor/docs/pipeline-benchmark.md`](file:///Users/trentbrew/.cursor/docs/pipeline-benchmark.md)
- Stop hook accepts `status: completed` **or** `success` (Cursor 2026+ sends
  `success`)
- Session binding: `~/.cursor/trellis-profiles/sessions/<conversation>.json` —
  should show `pipeline_auto: true`, `last_decision` after human pathway pick
- Human decision hook: `trellis-pipeline-decision.mjs` (parses pathway A/B/C →
  structured strategist HANDOFF)
- Close policy (manual AC / batch ship): `.cursor/docs/pipeline-close-policy.md`
  in the Studio repo
- `loop_limit` on the stop hook defaults to 20 pipeline hops per conversation
  slice
