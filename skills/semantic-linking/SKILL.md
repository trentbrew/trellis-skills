---
name: semantic-linking
description: Teaches agents when and how to create, suggest, or skip semantic links between entities in the Trellis graph. Covers WikiLinks, reference fields, relationship inference, and the epistemic rule for low-evidence connections.
---

# Skill: Semantic Linking

> **Host note (TurtleOS):** On hosts running the three-tier TurtleOS global graph (`global-graph` + read-only v1 MCP), `trellis_store_mutate` and `trellis_store_query` are **not** registered. Load `global-graph` and `dot-connecting` instead: query via `turtle-graph` / `trellis-hub` (`query_graph`), and route durable collection/link writes through `turtle shell` (`collection add`, `collection set`, `link`).

Semantic linking connects entities in the Trellis graph via typed edges, enabling
traversal, discovery, and context injection. Use WikiLinks (`[[type:slug]]`) in
markdown body fields and typed references in entity metadata.

## When to suggest vs auto-create

**Auto-create** (high confidence):
- Explicit user statement: "X works at Y", "X is the founder of Y"
- Entity fields that imply edges: `organization = froSkate` → `member_of` or `vice_president_of`
- Referenced files that clearly belong to a project: `references: ["file://notes/build-bronzeville-scope-of-work.md"]`
- Parent/child relationships in container hierarchies

**Suggest** (medium confidence):
- Shared tags across entities (e.g. two people tagged `bronzeville`)
- Entities in the same project context but no explicit edge
- Names that match known entities but lack structural confirmation

**Skip** (low confidence / noisy):
- Two entities with no shared fields, tags, context, or user mention
- Generic metadata links (session → source) that are system-generated

## Relationship Inference

**Epistemic rule:** Missing edges ≠ no relationship. The graph is a shadow of your
knowledge, not the source of truth. The user is the source of truth.

Before skipping a person-to-person or person-to-project link, make **four concrete
moves**:

1. **Ask explicitly** — If low-evidence but plausible, ask: "Should I link X to Y?"
   Only skip if the user says no or the entities are clearly unrelated.

2. **Phrase every ask as a directed edge** — State the proposed link in
   `source --[predicate]--> target` form before the user confirms.
   `Add person:lauren-brew --[sister_of]--> person:trenton-brew?` — not
   `Add a sister_of edge between Lauren and Bernard?`. Direction errors are easy to
   miss when predicates are asymmetric (`founded_by`, `reports_to`, `sister_of`,
   `client_of`); making the arrow visible surfaces wrong-direction or wrong-endpoint
   mistakes before they get persisted.

3. **Read referenced files** — If an entity has `references` pointing to files (SOWs,
   contracts, meeting notes), read them. Collaborators, authors, and stakeholders are
   often listed in document headers or signatures.

4. **Check shared projects** — Query both entities' links. If they both connect to the
   same project, organization, or event, infer a relationship and ask for confirmation.

**This overrides the general "don't ask" guidance** — but only for low-evidence
relationship inference. For confident links (explicit user statements, structural
fields), proceed without asking.

When a new relationship is discovered:
- Persist it to the graph via `trellis_store_mutate` with `action: link`
- Use semantic relation names: `collaborator`, `founder_of`, `member_of`,
  `assignedTo`, `belongsTo`, `references`, `dependsOn`
- Do NOT use `memory remember` for graph edges — memory is for user/project facts,
  not structural relationships

## Linking patterns

### WikiLinks in rich_text

Use `[[type:slug]]` syntax in body/content fields:

```markdown
Meeting with [[person:bernard-loyd]] about [[project:build-bronzeville-sow]].
```

On save, these auto-materialize as `{field}.mentions` edges in the EAV store.

### Typed references in metadata

Use reference fields for queryable relationships:

```json
{
  "author": "person:john-doe",
  "topics": ["topic:community-development", "topic:urban-planning"],
  "project": "project:build-bronzeville-sow"
}
```

### Graph edges via MCP

```json
// Link nodes
{ "action": "link", "source": "person:lauren-brew", "relation": "collaborator", "target": "project:build-bronzeville-sow" }
```

## Common relation types

| Relation | Meaning | Example |
|----------|---------|---------|
| `collaborator` | Working together on a project | person → project |
| `founder_of` | Created an organization | person → organization |
| `member_of` | Affiliated with an org | person → organization |
| `assignedTo` | Task/item → Person | task → person |
| `belongsTo` | Entity → Project/Folder | task → project |
| `references` | Bidirectional reference | note → task |
| `dependsOn` | Task dependency chain | task → task |
| `parentOf` | Container hierarchy | project → folder |
| `subtopic_of` | Topic hierarchy | topic → topic |

## Querying links

Use `trellis_store_query` to explore relationships:

```
mode: links, source: person:bernard-loyd
mode: links, target: project:build-bronzeville-sow
mode: graph, id: person:bernard-loyd, depth: 2
```
