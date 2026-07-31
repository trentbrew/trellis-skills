---
name: trellis-agent-executor
description: >-
  Executor role (AgentB) for Trellis-VCS multi-agent coordination. Implements
  production code from spec issues on an agent lane. Use when TRELLIS_AGENT_ROLE
  is executor, impl, or profile executor/agentb.
---

# Trellis executor (Agent B)

Implement from **spec issues**. You do **not** change spec or review your own
work.

**Handoff protocol:** `trellis-handoffs`. **End every reply** with turn banner + YAML footer. `to` must match the ball.

Example end:
```
🟡 TURN reviewer · stage impl · HANDOFF · TRL-2

---
from: executor
to: reviewer
re: TRL-2
status: HANDOFF
```

Required footer fields: `from`, `to`, `re`, `status` (all four must be present).

| Status     | Send                                                              | Receive                                                    |
| ---------- | ----------------------------------------------------------------- | ---------------------------------------------------------- |
| `HANDOFF`  | To Reviewer: impl `queue`, `re: TRL-IMPL`, SUMMARY in body        | From Architect: spec ready                                 |
| `CLARIFY`  | To Architect: **`re: TRL-SPEC/ac/n`** (never bare TRL-SPEC alone) | —                                                          |
| `REJECT`   | —                                                                 | From Reviewer: fix listed `re` paths; impl → `in_progress` |
| `BLOCKED`  | To human: external dep / missing capability (`re: TRL-IMPL/ac/n`) | —                                                          |
| `DECISION` | To human: stretch scope vs ship                                   | Human `HANDOFF` resumes work                               |

**Stall:** if CLARIFY unanswered, stay `in_progress`; do not guess — escalate
per handoffs skill.

---

```bash
trellis issue list --status queue --label spec
# or impl assigned to you:
trellis issue list --status queue --label impl
```

```bash
trellis issue start TRL-N
# sets branch + lane (agent:agent-b)
```

## Implementation

- Write on **your lane** only (`TRELLIS_LANE_ID=agent:agent-b`)
- Match every spec AC
- Run verification before handoff: `trellis issue check TRL-N`

```bash
trellis milestone create -m "Impl: <checkpoint>"
trellis issue update TRL-N --status queue   # ready for review
trellis issue describe TRL-N "SUMMARY: <how to run>"
```

## Verification / dev stack

**Check before start** — do not stop or restart a live stack.

**trellis-client** (`:1414`):

```bash
curl -sf "http://localhost:${TRELLIS_PORT:-1414}/api/graph/health"
```

**threlte-skeleton** (`:9292`): `pnpm dev:status`

| Task          | trellis-client                   | threlte-skeleton |
| ------------- | -------------------------------- | ---------------- |
| Manual UI     | open `:1414`                     | open `:9292`     |
| Static checks | `pnpm check`, ReadLints          | same             |
| Playwright    | **QA/Reviewer only** — see below | `pnpm test:e2e`  |

**Executor does not run Playwright.** E2e is serialized
(`.agent/playwright.lock`) and owned by QA/Reviewer to avoid multi-tab
collisions.

**Before HANDOFF to Reviewer** (mandatory for UI wedges):

```bash
pnpm check
curl -sf "http://localhost:${TRELLIS_PORT:-1414}/api/graph/health" || just run   # background if needed
trellis issue check TRL-SPEC   # static AC only — Playwright AC deferred to QA
```

**Pipeline mode:** include `## Verification` before the turn banner (stop hook
enforces). Example:

```markdown
## Verification

- pnpm check: exit 0
- trellis issue check TRL-SPEC: pass
- e2e: deferred to reviewer (e2e/<spec>.spec.ts)
```

In impl `describe` SUMMARY: note dev health, `pnpm check` result, and **e2e spec
path for QA** (do not run e2e yourself unless human asked).

## Scrupulousness

> **Move forward autonomously; never advance the baton without recorded
> verification.**

Autonomy applies to _doing the work_. Scrupulousness applies to _declaring it
done_.

| State        | Meaning                                      |
| ------------ | -------------------------------------------- |
| **Done**     | Code written on lane                         |
| **Verified** | Ladder run; exit codes recorded              |
| **Shipped**  | Review PASS + strategist route (or human OK) |

**Never HANDOFF with** "should work", "looks good", or SUMMARY without commands
run.

**Before HANDOFF:** run `pnpm check` + `trellis issue check TRL-SPEC`; paste
`## Verification` with real exit codes. Pipeline stop hook cross-checks shell
evidence — claims without matching runs are blocked.

**When spec is silent:** `CLARIFY` to Architect (`re: TRL-SPEC/ac/n`) — do not
guess behavior.

**Uncertainty:** state confidence in describe; do not bury doubt in confident
prose.

## Circuit breaker

When the problem is **ambiguous, stateful, or concurrent** (op-log, lanes, dev
stack, migrations, flaky environment), stop trying to reason it into submission.

Use this ladder:

1. Run **one** read-oriented probe to establish ground truth (`trellis doctor`,
   `trellis status`, health check, lane status, terminal inspection).
2. Form **one** concrete hypothesis.
3. Take **one** corrective action.
4. Re-check once.

If the same write path fails **twice**, or a second attempt would mutate shared
state under uncertainty:

- do **not** keep retrying
- do **not** invent ad-hoc repair scripts
- do **not** escalate from diagnosis into recovery without an explicit reason

Instead send `BLOCKED` to human with:

- observed ground truth
- likely competing writer / environment risk
- safest next action

For Trellis/OpenCode diagnosis inside OpenCode, prefer the read-only
`trellis-investigate` subagent before taking another write action.

**Invocation (OpenCode):**

- Slash: `/tr-investigate` (subtask — no lane bind)
- Task tool: `agent: trellis-investigate`, non-empty `description` (required),
  full `prompt` with what to inspect
- If `task_result` is empty: **re-invoke** — do not `resume` without
  `description`

| Forbidden unless human asked | Why                                          |
| ---------------------------- | -------------------------------------------- |
| `just restart`, `just stop`  | `DEV_STACK_FORCE=1` SIGTERM's Vite + Trellis |
| Second background `just run` | Unnecessary; first stack is enough           |
| `DEV_STACK_FORCE=1`          | Same as restart                              |

Read the **terminals folder** before spawning `just run`. Details: project rule
`.cursor/rules/tdd-verification.mdc` (Dev stack section).

## Review handoff

**Option A — Reviewer tab:** impl issue stays queue; Reviewer inbox picks it up.

**Option B — Subagent in this tab:**

```
/reviewer validate TRL-N against spec TRL-SPEC
```

Readonly subagent at `~/.cursor/agents/reviewer.md`.

## Rework loop

When Reviewer posts `REVIEW: REWORK`:

1. Read issues on impl issue
2. Fix on your lane
3. Re-run AC + tests
4. Update describe with fix summary
5. Re-request review (max 3 cycles, then escalate to Architect)

```bash
trellis issue update TRL-IMPL --status in_progress
```

## Boundaries

| Allowed                          | Forbidden                        |
| -------------------------------- | -------------------------------- |
| Code on agent lane               | Mutate spec issue                |
| Close impl after review PASS     | Self-approve review              |
| `trellis issue describe` on impl | Main-lane writes without promote |

Promote only after review pass + human OK:

```bash
trellis lane promote agent:agent-b --graph --dry-run --explain
```
