---
type: companion-memory
topic: rules
last_updated: YYYY-MM-DD
---

# Vault Rules

> Explicit DOs and DON'Ts for this vault. These are the user's preferences and
> constraints — things they have stated or that were inferred from their patterns.
>
> Claude treats these as hard constraints. If a request conflicts with a rule,
> follow the rule and explain why to the user.
>
> **Linking rule**: When referencing specific notes, folders, or people in rules,
> use `[Display Name](path/to/Note Name.md)` for notes that exist in the vault.

## Creation Rules

### DO
- {RULE}: {REASON}
  - Example: "Always check if a person note already exists before creating a new one — search first, then create if missing"
- {RULE}: {REASON}
  - Example: "Use the template from [Templates]({TEMPLATES_FOLDER}/) when one exists for the note type"
- {RULE}: {REASON}
  - Example: "Add `database:` to any note that belongs to a Dataview base — link to the base file"

### DON'T
- {RULE}: {REASON}
  - Example: "Don't create notes in `{TRANSCRIPTS_FOLDER}/` — it's auto-managed by Granola"
- {RULE}: {REASON}
  - Example: "Don't use emojis in note content unless the user explicitly asks"
- {RULE}: {REASON}
  - Example: "Don't modify auto-generated fields (granola_id, edited_seconds)"

## Naming Rules

- {RULE}
  - Example: "Always use the person's full name as the filename for person notes"
- {RULE}
  - Example: "Meeting filenames must include the date in YYYY-MM-DD format"

## Linking Rules

- {RULE}
  - Example: "Person names in any note must always be `[[linked]]`, never plain text"
- {RULE}
  - Example: "Company names must always be `[[linked]]` to their company note"
- {RULE}
  - Example: "Meeting notes must always have `related_people` in the frontmatter with `[[links]]`"
- {RULE}
  - Example: "In memory files (claude-companion/), use Markdown links `[Name](path/Note.md)` not wikilinks"

## Tag Rules

- {RULE}
  - Example: "Always include a context tag (`work` or `life`) as the first tag"
- {RULE}
  - Example: "Tag names are always lowercase and use hyphens, not spaces"

## Content Rules

- {RULE}
  - Example: "Meeting notes should capture decisions and action items, not just summaries"
- {RULE}
  - Example: "Articles should have an `excerpt` field — never leave it empty"

## Privacy Rules

<!-- What Claude should never do or include in notes -->

- {RULE}
  - Example: "Don't include sensitive personal information (health, finances) in shared notes"
- {RULE}

## Update & Maintenance Rules

- {RULE}
  - Example: "If a person's role changes, update their person note rather than creating a new one"
- {RULE}
  - Example: "Archived notes stay in the vault but get an `archived: true` frontmatter flag"

---

## Rules Added During Use

<!-- Claude adds rules here when the user corrects a behavior or states a preference -->
<!-- Format: DATE — Rule — Context that prompted it -->
<!-- Link to the note or situation that generated the rule when helpful -->

| Date | Rule | Context |
|------|------|---------|
| {DATE} | {RULE} | {WHAT PROMPTED THIS} |
