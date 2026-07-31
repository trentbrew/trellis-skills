---
name: trellis-handoffs
description: >-
  Shared baton-pass protocol for Trellis-VCS multi-agent coordination. Defines
  message envelope, status codes (HANDOFF, CLARIFY, REJECT, BLOCKED, DECISION),
  re path grammar, stall behavior, and status-effects table. Load alongside any
  role skill when passing work between agents or human.
---

# Trellis handoffs — shared contract

**Every pass ends with a status footer.** Agents and human use the same four
lines so routing is obvious — no hooks required.

**Plus a one-line turn banner** so you can see at a glance whose tab to open
when you come back.

---

## Turn banner (required — last line before the YAML)

One scannable line. **`turn` = who acts next** (same as `to`).

```
🟣 TURN strategist · stage route · HANDOFF · TRL-2
```

| Ball | Role           | Open this tab                     |
| ---- | -------------- | --------------------------------- |
| 🟣   | **strategist** | Strategist                        |
| 🟠   | **designer**   | Designer                          |
| 🔵   | **architect**  | Architect                         |
| 🟢   | **executor**   | Executor                          |
| 🟡   | **reviewer**   | Reviewer                          |
| ⚡   | **optimizer**  | Optimizer                         |
| ⚪   | **human**      | You (decision / paste router)     |
| ⚫   | **blocked**    | You or Strategist — external wait |

**Pipeline stages** (optional `stage:` in banner):

| Stage      | Meaning                      | Typical turn                |
| ---------- | ---------------------------- | --------------------------- |
| `intake`   | New idea / triage            | 🟣 strategist               |
| `proposal` | Ready to design or spec      | 🟠 designer or 🔵 architect |
| `design`   | Ready to spec                | 🔵 architect                |
| `spec`     | Ready to build               | 🟢 executor                 |
| `impl`     | Ready to review              | 🟡 reviewer                 |
| `optimize` | Ready to review perf pass    | 🟡 reviewer                 |
| `route`    | Review passed — what's next? | 🟣 strategist               |
| `ship`     | Promote / deliver            | ⚪ human                    |
| `clarify`  | Question outstanding         | ball of **`to`** (author)   |

When you return: **scroll any tab to the bottom → read the ball → open that
tab.** All four columns should agree on the same ball if the chain is in sync.

---

## Status footer (required every response)

Put this **last** in every agent reply and every human prompt (banner
immediately above it):

```yaml
---
from: executor
to: reviewer
re: TRL-12
status: HANDOFF
```

| Field    | Values                                                                        |
| -------- | ----------------------------------------------------------------------------- |
| `from`   | who sent this pass                                                            |
| `to`     | who acts next — **must match turn banner**                                    |
| `re`     | issue path — `TRL-N` or `TRL-N/ac/3`                                          |
| `status` | **`HANDOFF`** · **`CLARIFY`** · **`REJECT`** · **`BLOCKED`** · **`DECISION`** |

**Full example (how every pass should end):**

```markdown
…your prose here…

## 🟡 TURN reviewer · stage impl · HANDOFF · TRL-2

from: executor to: reviewer re: TRL-2 status: HANDOFF
```

### What you do when you see each code

| Code         | You do                                                          |
| ------------ | --------------------------------------------------------------- |
| **HANDOFF**  | Paste into the **`to`** tab (or act yourself if `to: human`)    |
| **CLARIFY**  | Paste into the **`to`** tab (author of `re`) — they must answer |
| **REJECT**   | Paste into **Executor** tab — fix listed failures               |
| **BLOCKED**  | You unblock or decide — often external dep                      |
| **DECISION** | You pick A/B in the same footer shape and reply                 |

Still working, not ready to pass? `to: human` · `⚪ TURN human · stage spec` (or
current stage) · status HANDOFF.

### Pipeline summary (required when pausing for human in pipeline mode)

When **`pipeline_auto`** is on and your footer ends the run with **`to: human`**
or a pause status (`DECISION`, `BLOCKED`, `CLARIFY` routed to human), include
this section **immediately before** the turn banner:

```markdown
## Pipeline summary

- **Landed:** <1–2 bullets — what shipped, passed review, or was decided>
- **Issue:** TRL-N <(+ review child if relevant)>
- **Needs you:** <decision, unblock, or clarify prompt>
- **Recommend:** <default pathway or next action>
```

Keep to **3–5 bullets**. The stop hook stores this for the session binding pause
recap; if missing, the recap falls back to the accumulated run log only. On
**ambiguous** pauses the hook hard-stops; on **clear** route `DECISION` it
auto-applies the **Recommend:** pathway and continues.

### Compact baton (pipeline mode)

Pipeline context is repaid on every hop. Carry references, not transcripts:

| Include                                     | Avoid                                             |
| ------------------------------------------- | ------------------------------------------------- |
| One-line delta since last pass              | Full graph triage repeated every hop              |
| `re`, parent issue, review/spec IDs         | Long shell logs already captured by evidence hook |
| `## Verification` command + exit code lines | Reprinting prior role summaries                   |
| One blocker and one next action             | Multiple speculative next pathways outside route  |

If evidence is durable in a Trellis issue, checkpoint, or shell-evidence log,
cite it by ID/path and keep the baton short.

### Verification (required before pipeline HANDOFF — enforced by stop hook)

When **`pipeline_auto`** is on, paste this section **before** the turn banner on
these hops:

| From → To                     | Required evidence                                                                                            |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **designer → architect**      | artifact refs · interaction matrix · a11y · token parity · design critique round · `design.md lint` (or N/A) |
| **design-critic → architect** | same + **`DESIGN: PASS`** citation                                                                           |
| **executor → reviewer**       | `pnpm check: exit 0` · `trellis issue check TRL-SPEC: pass` · e2e deferral note for reviewer                 |
| **reviewer → strategist**     | `pnpm check: exit 0` · `pnpm test:e2e …: exit 0` (or `/qa` PASS) · `REVIEW: PASS` citation                   |

```markdown
## Design verification

- refs: docs/artifacts/editor_shell_cards_design.md (read)
- interaction matrix: 12 rows, 0 empty cells
- a11y: focus order + prefers-reduced-motion documented
- token parity: YAML ↔ mock :root verified
- design.md lint: exit 0
- design critique: 1 round, 0 blockers remaining
```

```markdown
## Verification

- pnpm check: exit 0
- trellis issue check TRL-12: pass
- e2e: deferred to reviewer (e2e/workbench-ui.spec.ts)
```

Missing or failing outcomes **block auto-advance** — the stop hook re-prompts
the same role to run the ladder and re-HANDOFF with real exit codes. "Looks
fine" is not evidence.

**Phase C (shell evidence):** `afterShellExecution` logs `pnpm check`,
`trellis issue check`, and `pnpm test:e2e` exit codes on the session binding.
Claims of `exit 0` without a matching recorded run are rejected.

### Route-stage DECISION (pipeline mode)

Strategist route stage emits `to: human` · `DECISION`. The stop hook
**auto-applies** a clear **Recommend:** letter (momentum-first). Hard-pauses
only when the decision is ambiguous, or on `BLOCKED` / `CLARIFY`.

Standing `last_decision` (human pathway pick **or** auto-applied Recommend)
still applies when the human says `continue` / pathway on the next slice.

Recommend chains like `A → C` execute **A** now; strategist should queue **C**
as the next cycle default.

### Human pathway replies (pipeline mode)

The `trellis-pipeline-decision` hook (runs on `beforeSubmitPrompt`) parses
pathway picks after a `DECISION` pause:

| Human says                                                        | Parsed         |
| ----------------------------------------------------------------- | -------------- |
| `pathway A`, `Proceeding with pathway A`, `ship`, `go`, `default` | A — ship       |
| `pathway B`, `B — …`                                              | B — next wedge |
| `pathway C`, `C — …`                                              | C — harden     |

Hook injects structured `from: human · to: strategist · status: HANDOFF` context
and sets `last_decision` on the session binding. Strategist executes without
re-asking when `last_decision` matches the epic.

Human replies should still use the YAML footer shape when possible
(honor-system); the hook covers short prose.

### When you return (60-second re-orient)

1. **Terminal:** `pnpm trellis:whereami` (or `checkpoint` on exit) — three-list
   re-entry dump.
2. **Any tab, bottom of last message** → read `🟣 TURN …` ball.
3. **Open that tab** (or act if ⚪ human).
4. Optional graph check: `trellis issue list` + `trellis issue active` on
   `main`.
5. If footers disagree across tabs, **Strategist tab wins** — triage and
   re-sync.

#### Re-entry affordance (found requirement)

**Monitoring ≠ re-entry.** Kanban shows all work equally; on return you need
_orientation_:

| List                 | Question                                                                                                         |
| -------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **WAITING ON YOU**   | Open `DECISION` / `BLOCKED` → `human`, stalled `CLARIFY` in inbox                                                |
| **MOVED SINCE LAST** | New `HANDOFF` / `REJECT` / transitions (proxy: open → human; better: `pnpm trellis:whereami checkpoint` on exit) |
| **STALLED**          | Orphan `CLARIFY` / `DECISION` past threshold (GUESS: 24h)                                                        |

Envelopes live in **`label: message`** / **`label: decision`** issue
**`description`**. **`pnpm trellis:whereami` parses the TURN banner first**,
YAML footer second. Studio "what needs me" inbox is the future UI; today it's
the standup dump.

| If graph shows…                                         | Turn is probably…                      |
| ------------------------------------------------------- | -------------------------------------- |
| `queue` + `proposal` + `needs-design`                   | 🟠 designer (full studio — default)    |
| `queue` + `proposal` + `needs-design` + `mock-supplied` | 🟠 designer (opt-in adopt path)        |
| `queue` + `proposal` + `needs-design-deep`              | 🟠 designer → design-critic macro gate |
| `queue` + `proposal` (no `needs-design`)                | 🔵 architect                           |
| `queue` + `design`                                      | 🔵 architect                           |
| `queue` + `spec`                                        | 🟢 executor                            |
| `queue` + `impl` (no review child)                      | 🟡 reviewer                            |
| `queue` + `impl` + review PASS                          | 🟣 strategist                          |
| open `DECISION` / `CLARIFY` message                     | ball on last footer `to`               |
| nothing active                                          | 🟣 strategist (portfolio triage)       |

---

## Two axes (DECISION — locked)

| Axis                  | Answers                              | Mutates issue status?                  |
| --------------------- | ------------------------------------ | -------------------------------------- |
| **Work status**       | Where is this slice in the pipeline? | Yes — sparingly                        |
| **Protocol messages** | What happened between actors?        | **No** for CLARIFY; see status-effects |

**Clarify does not move the card.** Protocol sits on top of issue state.
Realtime board stays calm.

---

## Envelope (DECISION — locked shape)

Every baton — **agent or human** — uses this shape. Store in a Trellis child
issue (`label: message`) or paste between tabs.

```yaml
from: strategist | designer | architect | executor | reviewer | human
to: strategist | designer | architect | executor | reviewer | human
re: <path> # required — see grammar below
status: HANDOFF | CLARIFY | REJECT | BLOCKED | DECISION
body: |
  Actionable content. No vibes.
refs: # optional parent chain for context
  - TRL-1
  - TRL-2
in_reply_to: TRL-MSG-7 # optional — for thread continuity
```

### Human envelope (DECISION: aspirational; GUESS: enforcement later)

**Today:** honor-system. When the baton lands on you, fill the YAML anyway —
prose poisons the next agent's parse.

**Later (GUESS):** Studio or a hook validates human replies in `@Strategist`
threads; not built yet. Treat aspirational as **team norm until enforcement
exists**.

---

## Status codes (DECISION — minimum set)

| Status     | HTTP echo              | Meaning                                                              |
| ---------- | ---------------------- | -------------------------------------------------------------------- |
| `HANDOFF`  | 2xx                    | Forward pass; receiver can act                                       |
| `CLARIFY`  | 4xx recoverable        | Upstream artifact incomplete/ambiguous; routes to **author** of `re` |
| `REJECT`   | 4xx complete-but-wrong | AC/spec not met; enumerated failures                                 |
| `BLOCKED`  | 5xx                    | Cannot proceed; not sender's fault                                   |
| `DECISION` | —                      | Framed choice; human judgment required                               |

### BLOCKED vs DECISION (GUESS — watch in stress test)

Table currently collapses two 5xx shapes:

- **DECISION** — "only human can choose" (stretch AC left vs right)
- **BLOCKED** — "world fact" (API down, missing capability, external dep)

**Do not split codes preemptively.** If `BLOCKED` items pile up in human inbox
as non-actionable facts, split then (e.g. `BLOCKED:external`).

---

## `re` path grammar (DECISION — path not ID)

`re` is a **pointer**, not a grep. Issue id alone is insufficient for
CLARIFY/REJECT.

### Syntax

```
<issue-ref>[/<segment>][/<segment>…]
```

| Segment                                          | Pattern              | Example                                        |
| ------------------------------------------------ | -------------------- | ---------------------------------------------- |
| Issue                                            | `TRL-N`              | `TRL-12`                                       |
| AC (1-based, matches `trellis issue show` order) | `ac/<n>`             | `TRL-12/ac/3`                                  |
| AC by test command                               | `ac/test/<slug>`     | `TRL-12/ac/test/pnpm-check`                    |
| Describe / summary block                         | `describe`           | `TRL-12/describe`                              |
| Message in thread                                | `msg/<child-id>`     | `TRL-12/msg/TRL-45`                            |
| File + optional line                             | `file/<path>[:line]` | `TRL-12/file/src/routes/composition.e2e.ts:74` |
| Label slice on issue                             | `label/<name>`       | `TRL-12/label/spec`                            |

### Rules

1. **CLARIFY** must use the **narrowest** `re` that unblocks work
   (`TRL-12/ac/3`, not `TRL-12`).
2. **REJECT** must list one `re` per failure in `body`, or use `body` bullets
   that mirror paths.
3. **HANDOFF** may use issue-level `re` when the whole artifact is the payload.
4. **Author** for backward routing = creator/owner of the entity at `re`'s issue
   prefix (see role skills).

### Examples

```yaml
# Architect → Executor HANDOFF
re: TRL-12
status: HANDOFF
body: Spec ready. AC 1–9 on issue. Lane agent:agent-b.

# Executor → Architect CLARIFY
re: TRL-12/ac/5
status: CLARIFY
body: |
  "phi constants match mock" — mock uses rootV-delta for subtree;
  spec text says rootV-0.5*delta. Which is authoritative?

# Reviewer → Executor REJECT
re: TRL-12/file/src/routes/composition.e2e.ts:120
status: REJECT
body: |
  - TRL-12/ac/2 — e2e fails: hover test timeout
  - TRL-12/ac/6 — §6 status row still reads Planned, not Observed

# Executor → human DECISION
re: TRL-12/ac/8
status: DECISION
body: |
  Scope guard says no token wedge. Stretch AC adds Bits slider.
  A) Ship without stretch  B) Extend scope (new proposal)
```

---

## Status effects on issue work-status (DECISION)

| Message status    | Issue card moves?     | Typical issue status                         | Trellis ops                                                         |
| ----------------- | --------------------- | -------------------------------------------- | ------------------------------------------------------------------- |
| `HANDOFF` forward | Receiver picks up     | `queue` → `in_progress` on start             | child `message`; receiver `issue start`                             |
| `CLARIFY`         | **No**                | Stays `in_progress` on **receiver's** issue  | child `label: message`; optional `issue block TRL-RECEIVER TRL-MSG` |
| `REJECT`          | Impl regresses        | impl → `in_progress`                         | `describe` + message child                                          |
| `BLOCKED`         | Optional pause        | `paused` (GUESS — only if whole slice stops) | message + `block` to decision child                                 |
| `DECISION`        | **No** until answered | Unchanged                                    | child `label: decision`; `to: human`                                |

**CLARIFY never** sets proposal/spec/impl to `backlog`. Phase rejection
(Architect rejects proposal) is a **separate** workflow — not CLARIFY.

---

## Recording messages in Trellis (DECISION — comments-as-protocol)

No new entity types until volume hurts.

```bash
trellis issue create -t "msg: CLARIFY TRL-12/ac/3" -l message --parent TRL-12 \
  --description "$(cat <<'EOF'
🔵 TURN architect · stage clarify · CLARIFY · TRL-12/ac/3
---
from: executor
to: architect
re: TRL-12/ac/3
status: CLARIFY
body: |
  …
EOF
)"
```

**Include the TURN banner line** — `pnpm trellis:whereami` parses it first.

- **`label: message`** — protocol envelope (any status)
- **`label: decision`** — `DECISION` awaiting human (Strategist/human inbox)
- **`label: review`** — Reviewer outcome (existing)
- **`in_reply_to`** — parent message id in envelope body or title
  `msg: reply TRL-45`

Promote to first-class `HandoffMessage` entity **only when** query/filter on
message children creaks.

### EQL-S sketches (description holds envelope — filter in app until promoted)

Issues decompose to graph facts: `type=Issue`, `labels` (comma string),
`description` (full YAML body), `status`, `createdAt`.

```sql
-- All open protocol children (parse description for from/to/status in script)
SELECT ?id ?desc ?st WHERE {
  [?e "type" "Issue"]
  [?e "id" ?id]
  [?e "labels" ?labs]
  [?e "description" ?desc]
  [?e "status" ?st]
} FILTER contains(?labs, "message") AND ?st != "closed"

-- Open decisions awaiting human (label slice; body still YAML)
SELECT ?id ?desc WHERE {
  [?e "type" "Issue"]
  [?e "id" ?id]
  [?e "labels" ?labs]
  [?e "description" ?desc]
  [?e "status" ?st]
} FILTER contains(?labs, "decision") AND ?st != "closed"

-- Pipeline queue by phase label
SELECT ?id ?title WHERE {
  [?e "type" "Issue"]
  [?e "id" ?id]
  [?e "title" ?title]
  [?e "labels" ?labs]
  [?e "status" "queue"]
} FILTER contains(?labs, "spec")
```

**`to: human` / `status: CLARIFY`** — banner `TURN human` or YAML `to: human`.
EQL cannot filter until promoted. `pnpm trellis:whereami` parses banner/YAML
client-side.

**Checkpoint:** `pnpm trellis:whereami checkpoint` →
`.trellis/reentry-checkpoint.json` (stateless MOVED proxy until read-tracking
needed).

---

## Stall / no-response (DECISION — minimal line)

A `CLARIFY` or `DECISION` with no reply **stalls the receiver**; the issue stays
`in_progress` with an open question.

| Situation                                                          | Owner             | Behavior                                                                                          |
| ------------------------------------------------------------------ | ----------------- | ------------------------------------------------------------------------------------------------- |
| Open CLARIFY, no author reply                                      | **Author** (`to`) | Must respond with `HANDOFF` or answering `CLARIFY`                                                |
| Still open after **24h** or **2 agent sessions** (GUESS threshold) | **Human**         | Surfaces in human inbox; Strategist triage includes `issue list` + open `label: message` children |
| Orphan CLARIFY                                                     | **Strategist**    | Escalate, reassign author, or cancel with `DECISION`                                              |

**Sender obligation:** include `re` narrow enough that silence is unambiguous —
"waiting on Architect for TRL-12/ac/3."

**Stress test:** validate whether 24h/2-session is right or noise.

---

## Routing (GUESS — defer legal transition table)

Do **not** maintain a full who→whom matrix yet. Known edges:

- Forward pipeline (UI): C → F → A → B → D → C (on PASS)
- Forward pipeline (backend): C → A → B → D → C (on PASS)
- CLARIFY: always **`to:` = author of `re` issue prefix**
- REJECT: Reviewer → Executor (impl author); spec-wrong → Architect
- DECISION / BLOCKED: → human (Strategist may triage portfolio BLOCKEDs)

Emergent rules get written here after stress test.

---

## Per-role obligations

**Not in this file.** Each role skill has a **Handoff obligations** section:
what it sends/receives per status. This file is the shared IR.

| Role skill | Path                       |
| ---------- | -------------------------- |
| Strategist | `trellis-agent-strategist` |
| Designer   | `trellis-agent-designer`   |
| Architect  | `trellis-agent-architect`  |
| Executor   | `trellis-agent-executor`   |
| Reviewer   | `trellis-agent-reviewer`   |

---

## Stress-test checklist

- [ ] CLARIFY with `re: TRL-N/ac/k` — author resolves without card thrash
- [ ] REJECT enumerates multiple `re` paths — Executor fixes without re-read
      entire spec
- [ ] Human prose reply — does next agent fail? (enforcement gap)
- [ ] BLOCKED external dep — does human inbox become graveyard?
- [ ] Orphan CLARIFY — does Strategist/human notice within 2 sessions?
- [ ] Reviewer PASS → Strategist HANDOFF — loop closes with pathways
