---
type: companion-memory
topic: note-patterns
last_updated: YYYY-MM-DD
---

# Note Patterns

> Describes the note types, YAML frontmatter conventions, naming rules, and tag system
> used in this vault. Claude reads this before creating or modifying any note.
>
> **Linking rule**: `database` values, template references, and example notes are linked
> using `[Display Name](path/to/Note Name.md)`. Properties that store `[[wikilinks]]`
> are shown as they actually appear in the vault frontmatter.

## Note Types

<!-- For each type: what it's for, required fields, optional fields, example filename -->
<!-- Link to base file and template using Markdown links -->

### `type: {TYPE_1}`

**Purpose**: {WHAT_THIS_NOTE_TYPE_IS_FOR}
**Typical location**: `{FOLDER}/`
**Template**: [{TEMPLATE_FILENAME}]({TEMPLATES_FOLDER}/{TEMPLATE_FILENAME}.md)
**Database**: [{BASE_FILE}]({BASE_FILE}.md)

Required frontmatter:
```yaml
type: {TYPE_1}
database: "[[{BASE_FILE}]]"
created: YYYY-MM-DD
tags:
  - {PRIMARY_TAG}
```

Optional but common:
```yaml
{OPTIONAL_FIELD_1}: ...
{OPTIONAL_FIELD_2}: ...
```

Naming convention: `{NAMING_PATTERN}`
Example: `{EXAMPLE_FILENAME}`

---

<!-- Repeat block above for each note type found in the vault -->

## All YAML Properties Reference

<!-- Comprehensive list of every property used in this vault -->
<!-- "Values" column shows examples using the actual format used in the vault -->
<!-- database values use "[[wikilink]]" because that's how Obsidian Dataview reads them -->

| Property | Used in | Meaning | Values |
|----------|---------|---------|--------|
| `type` | all | Note category | meet, person, article, note, company, ... |
| `database` | typed notes | Dataview hub this note belongs to | `"[[{BASE_FILE}]]"` |
| `created` | all | Creation date | `YYYY-MM-DD` |
| `updated` | all | Last modified | `YYYY-MM-DD` |
| `tags` | all | Categories | array of strings |
| `related` | any | Links to related notes | array of `[[Note Name]]` |
| `related_people` | meet | Participants | array of `[[Person Name]]` |
| `company` | meet, person | Associated company | `[[Company Name]]` |
| `status` | article, project | Current state | idea, draft, done, published |
| `published` | article | Was it published? | true / false |
| `name` | person | Full name | string |
| `email` | person | Contact email | string |
| `responsability` | person | Role or title | string |
| `mentee` | person | Is a mentee? | true / false |
| `transcript` | meet | Link to transcript note | `[[path/to/transcript]]` |
| `{CUSTOM_PROPERTY}` | {TYPE} | {MEANING} | {VALUES} |

## Tag System

### Tag taxonomy for this vault

| Tag | Meaning | Used with |
|-----|---------|-----------|
| `work` | Professional context | meets, articles, notes |
| `life` | Personal context | journals, reflections |
| `{TYPE_TAG}` | Mirrors the note type | all typed notes |
| `{COMPANY_TAG}` | Company shortname | notes related to that company |
| `{TOPIC_TAG}` | Topical area | {DESCRIPTION} |

### Tag conventions

- Primary context tag always comes first: `work` or `life`
- Type tag always included (mirrors `type:` field)
- Company tag when the note is company-specific (lowercase, no spaces)
- Topic tags for area: `product-management`, `mentoring`, `learning`, etc.

## Naming Conventions

| Note type | Pattern | Example |
|-----------|---------|---------|
| Daily note | `YYYY-MM-DD.md` | `2026-01-20.md` |
| Person | `Full Name.md` | `João Silva.md` |
| Meeting | `{PATTERN}` | [{EXAMPLE}]({PATH}/{EXAMPLE}.md) |
| Article | `{PATTERN}` | [{EXAMPLE}]({PATH}/{EXAMPLE}.md) |
| Company | `Company Name.md` | [{EXAMPLE}]({PATH}/{EXAMPLE}.md) |

## Auto-generated Notes (do not manually edit)

<!-- Some notes are created automatically by plugins -->
<!-- Link to the folder or example notes if helpful -->

| Source | Pattern | Location | Notes |
|--------|---------|----------|-------|
| Granola | Meeting transcripts | `{TRANSCRIPTS_FOLDER}/` | Don't edit metadata |
| Periodic Notes | Daily notes | `{DAILY_FOLDER}/` or root | Safe to edit content |
