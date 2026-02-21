---
description: Create a new note in your vault following your conventions — meet, person, article, company, or general note
---

# Create Note

Create a new note that follows the vault's type system, frontmatter conventions, and
relationship structure. Works for any note type: meetings, people, articles, companies, or
general notes.

## Examples

- "Create a note for my meeting with João today"
- "Add a person note for Maria Silva"
- "Create an article draft about X"
- "Start a note for a new company I'm tracking"
- "Create a note about Y"

---

## Step 1: Load vault memory via skill

Invoke the `eis-obsidian-ai-companion` memory skill with `operation: LOAD`.

The skill locates the vault, checks if `claude-companion/` exists, and returns the memory
files. If memory doesn't exist, the skill runs CREATE automatically before returning.

Use the loaded memory for:
- `note-patterns.md` — type values, required fields, frontmatter structure
- `vault-structure.md` — folder layout, where each type lives
- `people.md` — to resolve person names to exact filenames

## Step 2: Determine the note type

If not specified, ask the user which type they need:

| Type | Use for |
|------|---------|
| `meet` | Meetings, 1-on-1s, syncs, calls |
| `person` | People — contacts, colleagues, mentees |
| `article` | Articles, posts, essays being written |
| `company` | Organizations, clients, employers |
| `note` | Everything else — studies, reflections, ideas |

## Step 3: Gather required information

Collect the minimum needed before creating. For each type:

### `type: meet`
Required:
- Date (YYYY-MM-DD)
- Who was present? → resolve to `[[Person Name]]` links
- Company context? → resolve to `[[Company]]` link
- Title / what was discussed?

### `type: person`
Required:
- Full name (this becomes the filename)
- Company where they work?
- Role / responsibility?
- Email or contact info?
- Is this a mentee? If yes: price, frequency, start_date

### `type: article`
Required:
- Title
- Topic / what is it about?
- Status: `idea`, `draft`, `done`, `published`
- One-sentence excerpt

### `type: company`
Required:
- Company name (this becomes the filename)
- Main contact person?
- Website?

### `type: note`
- Title
- Topic or category

## Step 4: Build the frontmatter

Construct correct YAML frontmatter based on the type.

### Meet frontmatter template
```yaml
---
type: meet
database: "[[meets.base]]"
created: YYYY-MM-DD
company: "[[Company Name]]"
related_people:
  - "[[Person Name 1]]"
  - "[[Person Name 2]]"
tags:
  - work
  - meet
  - [company-tag]
---
```

### Person frontmatter template
```yaml
---
type: person
database: "[[person.base]]"
created: YYYY-MM-DD
name: Full Name
company: "[[Company Name]]"
responsability: Role Title
email: email@example.com
tags:
  - person
  - work
---
```

### Person (mentee) additional fields
```yaml
mentee: true
price: 390
frequency: 1
start_date: YYYY-MM-DD
```

### Article frontmatter template
```yaml
---
type: article
database: "[[writings.base]]"
created: YYYY-MM-DD
status: draft
published: false
excerpt: >-
  One-sentence description of the article.
tags:
  - writing
  - [topic-tag]
---
```

### Company frontmatter template
```yaml
---
type: company
database: "[[companies.base]]"
created: YYYY-MM-DD
company: Company Name
contact: "[[Contact Person]]"
site: https://www.company.com
tags:
  - company
  - work
---
```

## Step 5: Determine the filename

Follow vault naming conventions:

| Type | Convention | Example |
|------|------------|---------|
| `meet` (1-on-1) | `1-0-1 - Name - Diego - YYYY-MM-DD` | `1-0-1 - João - Diego - 2026-02-21` |
| `meet` (recurring) | `1-0-1 - Name` | `1-0-1 - Brenda` |
| `meet` (team sync) | `[PM Sync] Topic` | `[PM Sync] Produto Veículos` |
| `meet` (other) | Descriptive title | `Alinhamento das responsabilidades` |
| `person` | `Full Name` | `João Silva` |
| `company` | `Company Name` | `Frota 162` |
| `article` | Descriptive title | `Como equilibrar estratégia e tática` |
| `note` | Descriptive title | `Notas sobre estoicismo` |

Check if the person/company note already exists before creating:
```bash
obsidian search query="[name:Full Name]" format=paths
# or bash fallback:
VAULT=$(find ~ -name "claude-companion" -type d 2>/dev/null | head -1 | xargs dirname)
find "$VAULT" -name "Full Name.md" 2>/dev/null | grep -v .obsidian
```

## Step 6: Create the note

With Obsidian CLI (preferred):
```bash
obsidian create name="Note Title"
```

Then set each property:
```bash
obsidian property:set file="Note Title" key=type value=meet
obsidian property:set file="Note Title" key=database value="[[meets.base]]"
```

Or write the file directly using the Write tool with full content including frontmatter.

## Step 7: Add body content

After the frontmatter, add appropriate body structure:

### For `type: meet`
```markdown
## Summary

[Main topics discussed]

## Decisions

-

## Action items

- [ ]

## Notes

```

### For `type: person`
```markdown
## Context

[How you know them, relationship context]

## Notes

```

### For `type: company`
```markdown
## Context

[What this company does, your relationship with them]

## Meetings & Interactions

```dataview
TABLE type as "Tipo", file.mday as "Modificado"
WHERE company = [[Company Name]]
SORT file.mday DESC
```
```

### For `type: article`
```markdown
## Outline

## Draft

```

## Step 8: Connect relationships

After creating, establish links:

**For meetings**: Verify all people in `related_people` have existing notes. If not, offer to create them.

**For people**: If `company` is set, that company note should ideally list this person. Check if the company note exists.

**For articles**: If there are related notes in the vault, add them to a `related:` property.

Confirm to user:
```
Created [[Note Title]] with type: [type].

[Any relationships established or that need attention]

Want me to add anything else to it?
```

## Step 9: Notify memory skill of changes

After creating the note, send the appropriate update signal to the skill:

**If type is `person`:**
```
UPDATE_SIGNAL to eis-obsidian-ai-companion skill:
  operation: UPDATE
  change_type: person_added
  details: "Created [[Full Name]] at {path}, role: {role}, company: [[Company]]"
```

**If type is `company`:**
```
UPDATE_SIGNAL to eis-obsidian-ai-companion skill:
  operation: UPDATE
  change_type: pattern_changed
  details: "New company note created: [[Company Name]]"
```

**If type is `meet`, `article`, or `note`:**
```
UPDATE_SIGNAL to eis-obsidian-ai-companion skill:
  operation: UPDATE
  change_type: pattern_changed
  details: "New {type} note created: [[Note Title]]"
```

The skill will update only what is relevant — adding the person to `people.md`,
or noting new patterns in `note-patterns.md`.
