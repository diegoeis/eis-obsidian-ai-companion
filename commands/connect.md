---
description: Find relationships between a note and others in your vault — surface connections worth linking
---

# Connect Notes

Use when you want to find relationships between a specific note and other notes
in the vault — or when creating a new note and wanting to surface existing connections.

## Examples

- "Help me connect this note with others on the same topic"
- "What other notes relate to what I just wrote?"
- "Find notes that should link to this one"
- "I wrote about X — what in my vault is related?"
- "This meeting was about Y — what notes are relevant context?"

---

## Why this matters

A knowledge graph is only as good as its links. Most notes are under-linked — written
in isolation and never connected. This command does that work automatically.

---

## Step 1: Load vault memory via skill

Invoke the `eis-obsidian-ai-companion` memory skill with `operation: LOAD`.

The skill locates the vault, checks if `claude-companion/` exists, and returns the memory
files. If memory doesn't exist, the skill runs CREATE automatically before returning.

Use the loaded memory for:
- `people.md` — to resolve person names to exact note filenames
- `note-patterns.md` — to understand type values and structure

## Step 2: Understand the source note

Read the target note fully. Extract:
- Main topic(s) and key concepts
- People mentioned
- Companies or projects mentioned
- Tags
- Existing links (don't suggest duplicates)

## Step 3: Multi-strategy discovery

### By shared people — CLI
```bash
obsidian backlinks file="Person Name"
obsidian search query="[[Person Name]]" format=paths
```

### By shared people — bash fallback
```bash
grep -rl "\[\[Person Name\]\]" {VAULT_ROOT} --include="*.md" ! -path '*/.obsidian*'
```

### By shared topic keywords — CLI
```bash
obsidian search query="key_term" format=paths
```

### By shared topic keywords — bash fallback
```bash
grep -rl "key_term" {VAULT_ROOT} --include="*.md" ! -path '*/.obsidian*'
```

### By shared tags — CLI
```bash
obsidian search query="[tags:tag_name]" format=paths
```

### By shared company or project — CLI
```bash
obsidian search query="[[Company Name]]" format=paths
```

### By date proximity — bash
```bash
find {VAULT_ROOT} -name "*.md" -newer {previous_week} ! -newer {next_week}
```

## Step 4: Score and filter candidates

For each candidate note found, assess relevance:
- **High**: Shares 2+ connection dimensions (topic + person, or topic + tag)
- **Medium**: Shares 1 dimension with strong overlap
- **Low**: Loose keyword match only

Skip: the source note itself, transcripts, and notes already linked.
Aim for 5–15 relevant connections. Quality over quantity.

## Step 5: Present connections

Group by relationship type:

```
Here are notes that should be connected to [[Note Name]]:

**Strong connections** (multiple shared dimensions)
- [[Meeting about Pricing Strategy (2025-10-12)]] — same topic + João mentioned
- [[Thoughts on Unit Economics]] — directly discusses the same concept

**Same topic, different angle**
- [[Why pricing is hard in B2B]] — older article, complementary perspective

**Same people/project**
- [[1-0-1 - João - Diego (2025-11-01)]] — João also discussed pricing here

**Worth exploring**
- [[Revenue strategy 2025]] — tangentially related context
```

## Step 6: Offer to create the links

Ask: "Should I add these as `related:` links in the frontmatter of the source note?
Or would you prefer to do it manually?"

If user confirms, update the frontmatter:

```bash
obsidian property:set file="Note Name" key=related value="[[Connected Note]]"
```

Or write the full updated frontmatter using the Write tool.
