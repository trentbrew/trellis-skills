# trellis-skills

Agent skills for [Trellis](https://github.com/trentbrew/trellis) — the graph-native version control system.

## Install

```bash
npx skills add trentbrew/trellis-skills --agent opencode
```

Or install specific skills:

```bash
npx skills add trentbrew/trellis-skills --skill trellis-agent-pipeline --agent opencode
npx skills add trentbrew/trellis-skills --skill trellis-vcs --agent opencode
```

## Skills

### Agent Pipeline

The core multi-agent coordination roles. These skills define how agents collaborate through the Trellis pipeline:

| Skill | Role | Description |
|-------|------|-------------|
| `trellis-agent-pipeline` | Pipeline | Single-tab mode — auto-advances strategist → designer → architect → executor → reviewer |
| `trellis-agent-strategist` | AgentC | Thought partner, pipeline owner, proposal author |
| `trellis-agent-designer` | AgentF | Turns UI-heavy proposals into design artifacts |
| `trellis-agent-architect` | AgentA | Turns proposals into spec issues with acceptance criteria |
| `trellis-agent-executor` | AgentB | Implements production code from spec issues |
| `trellis-agent-reviewer` | AgentD | Validates implementation against spec |
| `trellis-agent-qa` | AgentQ | Automated verification via Playwright e2e |
| `trellis-agent-optimizer` | AgentG | Performance and efficiency specialist |
| `trellis-agent-synthesist` | AgentH | Cross-cutting pattern coherence (UX-DX) |
| `trellis-agent-writer` | AgentI | Essay register, Brew voice, drafting |
| `trellis-agent-manager` | AgentE | Maintains agent infrastructure (hooks, skills, profiles) |

### Sub-pipeline Critics

Adversarial review roles that operate as macro hops within the pipeline:

| Skill | Description |
|-------|-------------|
| `trellis-agent-design-critic` | Read-only review of design artifacts before Architect spec |
| `trellis-agent-spec-critic` | Read-only review of spec issues before Executor impl |
| `trellis-agent-spec` | Legacy alias for Architect |

### Protocol

| Skill | Description |
|-------|-------------|
| `trellis-handoffs` | Shared baton-pass protocol — message envelope, status codes, routing rules |

### VCS

| Skill | Description |
|-------|-------------|
| `trellis-vcs` | Branches, milestones, issues, Idea Garden, semantic diffs, decision traces |

### Graph

| Skill | Description |
|-------|-------------|
| `trellis-graph` | Graph CRUD, MCP tools, entity architecture, EQL-S querying |
| `semantic-linking` | When and how to create semantic links between entities in the Trellis graph |

### UI

| Skill | Description |
|-------|-------------|
| `uithing` | UI component system — shadcn-style primitives for Trellis Studio |

## Usage

Once installed, the skills are loaded automatically by OpenCode. Bind a role with:

```
/trellis-role pipeline
/trellis-role strategist
/trellis-role architect
/tr-pipeline on
```

## License

MIT
