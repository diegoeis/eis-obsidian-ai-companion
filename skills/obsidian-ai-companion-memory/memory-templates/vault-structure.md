---
type: companion-memory
topic: vault-structure
last_updated: YYYY-MM-DD
---

# Vault Structure

> This file is part of the Eis Obsidian AI Companion memory.
> It describes how this vault is organized. Claude reads this before doing anything.
> You can edit it directly in Obsidian to correct or add information.
>
> **Linking rule**: Folder references use backtick style (`folder/`).
> Note references (bases, templates, hub notes) use Markdown links:
> `[Display Name](path/to/Note Name.md)` — exact path relative to vault root.

## Basic Info

- **Vault root**: {VAULT_ROOT}
- **Total notes**: ~{NOTE_COUNT}
- **Obsidian version**: {VERSION}

## Folder Map

<!-- Each folder with a short description of what it contains -->
<!-- Format: - `folder-name/` → what goes here -->
<!-- If a folder has a hub note, link to it: `folder/` → hub: [Hub Note](folder/Hub Note.md) -->

- `{FOLDER_1}/` → {DESCRIPTION}
- `{FOLDER_2}/` → {DESCRIPTION}
- `{FOLDER_3}/` → {DESCRIPTION}

### Special folders (Obsidian-configured)

- **Templates folder**: `{TEMPLATES_FOLDER}/`
- **Attachments folder**: `{ATTACHMENTS_FOLDER}/`
- **Daily notes folder**: `{DAILY_NOTES_FOLDER}/` — format: `YYYY-MM-DD.md`

### Off-limits folders (never create notes here)

- `.obsidian/` — Obsidian app config, do not touch
- `claude-companion/` — Companion memory, do not create notes here
- `{AUTO_GENERATED_FOLDER}/` — {REASON}

## Dataview Bases

<!-- Base files contain Dataview queries and are linked from notes via database: "[[X.base]]" -->
<!-- ALWAYS link these — they are real note files in the vault -->

| Base file | What it indexes |
|-----------|-----------------|
| [{BASE_1}]({PATH}/{BASE_1}.md) | {DESCRIPTION} |
| [{BASE_2}]({PATH}/{BASE_2}.md) | {DESCRIPTION} |
| [{BASE_3}]({PATH}/{BASE_3}.md) | {DESCRIPTION} |

## Key Plugins Installed

<!-- Only the ones that affect how notes are created or organized -->

| Plugin | Effect on workflow |
|--------|--------------------|
| Templater | Dynamic templates with date injection and prompts |
| Dataview | SQL-like queries across frontmatter |
| Granola Sync | Auto-creates meeting notes and transcripts in `{TRANSCRIPTS_FOLDER}/` |
| Periodic Notes | Daily notes automation |
| {OTHER} | {EFFECT} |

## Where New Notes Go by Default

- **Default location**: {DEFAULT_NEW_NOTE_LOCATION}
- **Recommended behavior**: {HOW_CLAUDE_SHOULD_DECIDE_WHERE_TO_PUT_NEW_NOTES}

## Key Notes to Know

<!-- Specific notes that serve as navigation hubs or entry points -->
<!-- Always linked with exact path relative to vault root -->

| Note | Purpose |
|------|---------|
| [{HUB_NOTE_1}]({PATH}/{HUB_NOTE_1}.md) | {WHAT_IT_IS_FOR} |
| [{HUB_NOTE_2}]({PATH}/{HUB_NOTE_2}.md) | {WHAT_IT_IS_FOR} |
