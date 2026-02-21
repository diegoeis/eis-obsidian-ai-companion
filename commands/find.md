---
description: Find notes in your vault by person, topic, date range, or note type
---

# Find Notes

Use when you want to locate notes — by person, topic, date range, note type,
or a combination of these.

## Examples

- "Show me my last meetings with João"
- "Find notes about product strategy from last quarter"
- "What have I written about pricing?"
- "List all my drafts"
- "Notes related to the Frota project"

---

## Step 1: Load vault memory via skill

Invoke the `eis-obsidian-ai-companion` memory skill with `operation: LOAD`.

The skill will:
- Locate the vault root
- Check if `claude-companion/` exists
- If it exists: load and return the 5 memory files
- If it does NOT exist: run CREATE automatically, then return memory

Once memory is loaded, use it for all steps below:
- `vault-structure.md` — which folders to include or skip
- `note-patterns.md` — type values and YAML structure
- `people.md` — resolve person names to their exact note filenames

## Step 2: Parse the request

Identify what the user is looking for:
- **Who** — a person name (resolve to exact note name via `people.md`)
- **What** — a topic, keyword, or concept
- **When** — date range (today, last week, last month, a specific period)
- **Type** — meeting, article, person, note, etc.

## Step 3: Choose the right search strategy

Prefer Obsidian CLI when Obsidian is running. Fall back to bash if not.

### By person — CLI (preferred)
```bash
obsidian search query="[[Person Name]]" format=paths
obsidian backlinks file="Person Name"
```

### By person — bash fallback
```bash
grep -rl "\[\[Person Name\]\]" {VAULT_ROOT} --include="*.md" ! -path '*/.obsidian*'
grep -rl "related_people:" {VAULT_ROOT} --include="*.md" | xargs grep -l "Person Name"
```

### By topic/keyword — CLI
```bash
obsidian search query="keyword" format=paths
```

### By topic/keyword — bash fallback
```bash
find {VAULT_ROOT} -name "*keyword*" ! -path '*/.obsidian*'
grep -rl "keyword" {VAULT_ROOT} --include="*.md" ! -path '*/.obsidian*' \
  ! -path '*/meets-transcripts/*'
```

### By note type — CLI
```bash
obsidian search query="[type:meet]" format=paths
obsidian search query="[type:person]" format=paths
```

### By note type — bash fallback
```bash
grep -rl "^type: meet" {VAULT_ROOT} --include="*.md" ! -path '*/.obsidian*'
```

### By date range — bash
```bash
find {VAULT_ROOT} -name "*.md" -newer {reference_date} ! -path '*/.obsidian*'
find {VAULT_ROOT} -name "2025-11-*.md"
```

### Combined — CLI
```bash
obsidian search query="[type:meet] [company:Frota 162]" format=paths
obsidian search query="[type:person] [mentee:true]" format=json
```

## Step 4: Read results efficiently

For each matching note, read only the frontmatter (first 20–30 lines):

```bash
head -30 {note_path}
# or:
obsidian properties file="Note Name"
```

Extract: title, date, related people, tags, status.
Read the full body only for the 2–3 most relevant results, or when the user asks for details.

## Step 5: Present results

Show a clean, scannable list:

```
Found 7 meetings with João Silva:

1. **1-0-1 - João - Diego (2026-01-15)** — Discussed Q1 priorities and team structure
2. **Alinhamento Produto (2025-12-08)** — João, Rapha. Strategy review.
3. **PM Sync (2025-11-22)** — Roadmap for next semester
...

Want me to open any of these or give you a summary of a specific one?
```

Order by relevance (for topic searches) or by date descending (for person/meeting searches).

## Step 6: Offer next actions

- "Want a summary across all these notes?"
- "Should I look for related topics too?"
- "Want me to find notes that *should* be connected to these?"
