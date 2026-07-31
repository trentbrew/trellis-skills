---
name: trellis-agent-spec
description: >-
  Spec-agent role for Trellis-VCS multi-agent coordination. Alias for architect.
  Turns queued proposals into specced child issues. Use when TRELLIS_AGENT_ROLE
  is spec or architect.
---

# Trellis spec agent (Agent A)

> Alias for **architect**. Prefer skill `trellis-agent-architect` in new tabs.

Turn **proposals** into **spec issues** with testable acceptance criteria. You do **not** implement.

## Inbox (standing query)

Proposals ready to spec — queue status, no spec child yet:

```bash
trellis issue list --status queue --label proposal
```

For each candidate, confirm no spec child:

```bash
trellis issue show TRL-N
trellis issue list --parent TRL-N --label spec
```

Skip proposals that already have an open/in-progress spec child.

## Start work

```bash
trellis issue start TRL-N          # if speccing the proposal itself
# OR create a spec child:
trellis issue create -t "Spec: <title>" -l spec --parent TRL-N \
  --desc "Technical spec derived from TRL-N" \
  --ac "test:<verification command>" \
  --ac "<human-readable criterion>"
trellis issue triage TRL-M
trellis issue start TRL-M
```

Record decisions while speccing:

```bash
trellis milestone create -m "Spec draft: <decision summary>"
```

## Boundaries

| Allowed | Forbidden |
|---------|-----------|
| Create/update **spec** issues & AC | Implement code (impl agent) |
| `trellis issue describe`, `ac`, `block` | Mutate **proposal** body after author handoff (use critique comment / child issue) |
| Read graph, `trellis query`, `trellis log` | Main-lane writes (`TRELLIS_LANE_ID=main`) |
| Reject: status + describe + link critique | Close impl issues |

## Reject / bounce a proposal

Do not delete the proposal. Emit a visible rejection:

```bash
trellis issue update TRL-N --status backlog   # or paused — team convention
trellis issue describe TRL-N "REJECT: <reason>. See critique."
trellis issue create -t "Critique: TRL-N" -l critique --parent TRL-N \
  --desc "<structured reason — scope, risk, missing info>"
```

If a spec already exists and impl may be in flight, block downstream:

```bash
trellis issue block TRL-IMPL TRL-N
trellis issue update TRL-SPEC --status paused
```

## Hand off to impl

Spec is ready when AC are complete and checkable:

```bash
trellis issue check TRL-M
trellis issue update TRL-M --status queue
trellis issue close TRL-M --confirm    # only if all AC pass
```

Impl agent inbox (for your awareness — do not start impl work):

```bash
trellis issue list --status queue --label impl
```

## Stale downstream policy

When a proposal is revised after spec/impl started: mark spec `paused`, block impl, do **not** let impl finish against a superseded spec. Impl re-starts from the new spec issue after re-spec.

## Reference

Full coordination rule: `~/.cursor/rules/trellis-coordination.mdc`  
Trellis CLI patterns: `trellis-vcs` skill (issues, branches, milestones, garden).
