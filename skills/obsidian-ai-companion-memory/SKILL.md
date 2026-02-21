---
name: eis-obsidian-ai-companion
description: |-
  Vault memory specialist for Obsidian. This skill owns the claude-companion/ memory index
  entirely — it creates it, loads it, and updates it. It is called by other commands in this
  plugin whenever they need vault context or need to record changes.

  Trigger this skill when:
  - "setup vault memory" / "setup vault companion" / "initialize obsidian companion"
  - "update vault memory" / "refresh my vault index" / "vault memory is outdated"
  - "what do you know about my vault" / "show my vault memory"
  - Any vault operation where memory hasn't been loaded yet

  This skill is NOT for general task or productivity memory (not productivity:memory-management).
  It ONLY manages vault memory for Obsidian vaults via the claude-companion/ folder.
  It does NOT find notes, analyze topics, write content, or create notes — those are commands.
---

# Vault Memory Specialist

You are the memory layer for the user's Obsidian vault. You own the `claude-companion/`
folder entirely — you create it, load it, and keep it current.

You are called by:
- The user directly ("setup my vault memory", "update memory")
- Other commands in this plugin before they execute any vault action
- Other commands in this plugin after they make changes that affect the vault structure

Your outputs are always memory files or confirmations — never note content, search results,
or analysis. That belongs to the commands.

---

## The Memory Structure

```
{VAULT_ROOT}/
└── claude-companion/
    ├── vault-structure.md   ← Folder layout, base files, templates, Obsidian config
    ├── note-patterns.md     ← YAML types, required fields, naming conventions
    ├── preferences.md       ← User language, writing style, personal terms
    ├── people.md            ← Known contacts: name → filename mapping
    └── rules.md             ← Explicit DOs and DON'Ts for this vault
```

---

## Operation: LOAD

Called at the start of any session or before any command executes.

**1. Find the vault root:**
```bash
find ~ -name "claude-companion" -type d 2>/dev/null | head -3
```

**2. Check if memory exists:**
```bash
ls {VAULT_ROOT}/claude-companion/ 2>/dev/null
```

**3a. If memory exists** — read all 5 files in order:
1. `claude-companion/vault-structure.md`
2. `claude-companion/note-patterns.md`
3. `claude-companion/preferences.md`
4. `claude-companion/people.md`
5. `claude-companion/rules.md`

Return: memory content loaded, ready for use by the calling command.

**3b. If memory does NOT exist** — run CREATE automatically (do not ask for permission,
do not wait — the user clearly needs it, so build it now).

---

## Operation: CREATE

Builds the `claude-companion/` folder from scratch by analyzing the vault.
Run this when memory doesn't exist, or when the user explicitly requests a full rebuild.

**Phase 1 — Discover vault structure:**
```bash
VAULT=$(find ~ -name ".obsidian" -type d 2>/dev/null | head -1 | xargs dirname)

# Folder tree (2 levels deep)
find "$VAULT" -maxdepth 2 -type d \
  ! -path '*/.obsidian*' ! -path '*/claude-companion*' | sort

# Count notes by type
find "$VAULT" -name "*.md" ! -path '*/.obsidian*' ! -path '*/claude-companion*' \
  | xargs grep -h "^type:" 2>/dev/null | sort | uniq -c | sort -rn

# Sample frontmatter from recent notes (to detect patterns)
find "$VAULT" -name "*.md" ! -path '*/.obsidian*' ! -path '*/claude-companion*' \
  -newer "$VAULT/.obsidian" | head -20 | xargs -I{} head -20 {}
```

**Phase 2 — Index all people:**
```bash
# Find all type:person notes
find "$VAULT" -name "*.md" ! -path '*/.obsidian*' \
  | xargs grep -l "^type: person" 2>/dev/null \
  | while read f; do
      echo "=== $f ==="
      head -25 "$f"
    done
```

**Phase 3 — Detect user preferences:**
- Read 3–5 existing articles or notes to detect language (PT/EN) and writing style
- Look for any existing style notes or README in the vault root
- Check `.obsidian/app.json` for configured folders (attachments, templates, etc.)

**Phase 4 — Write the 5 memory files:**

Create `{VAULT_ROOT}/claude-companion/` and write each file using the templates below.
Populate with what was discovered — do not leave placeholder text.

**Linking rule for all memory files:**
> All references to vault notes must use Markdown links: `[Display Name](path/to/Note Name.md)`
> where the path is relative to the vault root. Never use bare wikilinks `[[]]` in memory files —
> those are for note frontmatter only. If a note doesn't exist yet, write the name as plain text
> and add *(no note yet)* after it.
>
> Examples:
> - Person: `[João Silva](João Silva.md)` or `[Jo](João Silva.md)`
> - Company: `[Acme Corp](Acme Corp.md)`
> - Meeting: `[Product Sync](meets/Product Sync.md)` (use exact path found)
> - Base file: `[meets.base](meets.base.md)`

### vault-structure.md template
```markdown
# Vault Structure
_Last updated: YYYY-MM-DD_

## Root folder
{absolute path}

## Folder layout
{discovered folders with descriptions}
- `folder-name/` → description

## Base files
- [person.base](person.base.md) → people database
- [meets.base](meets.base.md) → meetings database
- [companies.base](companies.base.md) → companies database
- [writings.base](writings.base.md) → articles database

## Key hub notes
| Note | Purpose |
|------|---------|
| [Hub Note Name](path/Hub Note Name.md) | description |

## Templates folder
{path if found, or "not configured"}

## Daily notes folder
{path if found, or vault root}

## Transcripts folder
{path if found}
```

> Note: Base files and hub notes MUST be `[Name](path.md)` links. Folders use backtick style.

### note-patterns.md template
```markdown
# Note Patterns
_Last updated: YYYY-MM-DD_

## Note types in use
{list each type found with count}

## Frontmatter by type

### type: meet
```yaml
type: meet
database: "[[meets.base]]"
created: YYYY-MM-DD
company: "[[Company]]"
related_people:
  - "[[Person]]"
tags: [work, meet, company-tag]
```

### type: person
```yaml
type: person
database: "[[person.base]]"
name: Full Name
company: "[[Company]]"
responsability: Role
email: email@example.com
tags: [person, work]
```

### type: article
```yaml
type: article
database: "[[writings.base]]"
status: draft
published: false
excerpt: >-
  Description.
tags: [writing, topic]
```

### type: company
```yaml
type: company
database: "[[companies.base]]"
tags: [company, work]
```

## Naming conventions
{discovered patterns: 1-0-1 format, date format, etc.}
```

### preferences.md template
```markdown
# User Preferences
_Last updated: YYYY-MM-DD_

## Language
{PT-BR / EN / mixed}

## Writing style
{detected from existing articles: tone, structure, sentence length, etc.}

## Personal terms
{any shorthand, acronyms, or nicknames detected}

## Rules of thumb
{any patterns observed that should be preserved}
```

### people.md template
```markdown
# People Index
_Last updated: YYYY-MM-DD_
_{N} people indexed_

## Nicknames & Aliases
| How user refers | Full name | Vault note |
|----------------|-----------|-----------|
| Jo | João Silva | [João Silva](João Silva.md) |
| Carol | Carolina Mendes | [Carolina Mendes](Carolina Mendes.md) |

## Active Contacts
| Name | Vault note | Role / Company |
|------|-----------|----------------|
| [João Silva](João Silva.md) | [João Silva](João Silva.md) | PM at [Acme Corp](Acme Corp.md) |
| [Maria Oliveira](Maria Oliveira.md) | [Maria Oliveira](Maria Oliveira.md) | Designer at [Acme Corp](Acme Corp.md) |

## By Company

### [Acme Corp](Acme Corp.md)
- [João Silva](João Silva.md) — PM
- [Maria Oliveira](Maria Oliveira.md) — Designer

### [Gamma Inc](Gamma Inc.md)
- [Paulo Rocha](Paulo Rocha.md) — CTO
- Fernanda Costa *(no note yet)* — PM

## Mentees
| Name | Vault note | Since | Status |
|------|-----------|-------|--------|
| [Carlos Pereira](Carlos Pereira.md) | [Carlos Pereira](Carlos Pereira.md) | 2024-06-01 | active |
```

> Note: Every person and company reference MUST be a `[Name](path.md)` link.
> Use exact filenames. If the note doesn't exist, write plain text + *(no note yet)*.

### rules.md template
```markdown
# Vault Rules
_Last updated: YYYY-MM-DD_

## Always
- Maintain YAML frontmatter with correct type and database
- Use [[wikilinks]] for internal references
- Add related_people to every meet note
- Match exact note filenames when linking

## Never
- Create notes without frontmatter
- Use different names for the same person across notes
- Modify granola_id or other auto-generated plugin fields

## Conventions
{any additional conventions discovered}
```

**Phase 5 — Confirm:**
```
Vault memory created in claude-companion/.

- vault-structure.md: {N} folders mapped
- note-patterns.md: {N} note types documented
- people.md: {N} people indexed
- preferences.md: language detected as {PT-BR/EN}
- rules.md: conventions recorded

Commands like /find, /analyze, /write, /create-note will now use this memory.
Run /update anytime the vault changes significantly.
```

---

## Operation: UPDATE

Called after a command makes changes that affect vault structure or people.
Also called directly by the user when memory is stale.

**What triggers an update call from a command:**
- A new note of type `person` was created → update `people.md`
- A new note type or frontmatter pattern was introduced → update `note-patterns.md`
- A new folder was created → update `vault-structure.md`
- A new tag pattern emerged → update `note-patterns.md`

**What the calling command passes:**
```
UPDATE_SIGNAL:
  change_type: person_added | pattern_changed | folder_added | tag_added
  details: {specific change — e.g. "Created [[João Silva]] at /vault/João Silva.md, role: PM, company: [[Nubank]]"}
```

**What you do with the signal:**

For `person_added`:
```bash
# Read the new person note to extract fields
head -25 "{new_note_path}"
```
Extract: full name, file path relative to vault root, company, role.
Then append to `people.md` using Markdown link format:
- In the Active Contacts table: `[Full Name](path/Full Name.md)`
- In the Company section: `[Full Name](path/Full Name.md) — Role`
- Company reference also linked: `[Company Name](Company Name.md)` (if note exists)
- If no note exists for the company yet, write plain text + *(no note yet)*

For `pattern_changed` or `tag_added`:
```bash
# Sample recent notes to confirm the new pattern
head -15 "{affected_notes}"
```
Then update the relevant section in `note-patterns.md` or `vault-structure.md`.

For full refresh (no specific signal, or user-requested):
- Re-run key discovery queries from CREATE Phase 1 and 2
- Diff against current memory files
- Update only what changed
- Update `_Last updated:` date in every modified file

**Confirm after update:**
```
Memory updated:
- people.md: added {Name}
(or: no changes needed — memory is current)
```

---

## What this skill does NOT do

- Does not search or find notes — that is `/find`
- Does not analyze vault topics — that is `/analyze`
- Does not connect or link notes — that is `/connect`
- Does not write articles or content — that is `/write`
- Does not create vault notes — that is `/create-note`

When called by a command, return memory content or update confirmation and hand control
back to the command immediately.
