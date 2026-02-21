---
type: companion-memory
topic: people
last_updated: YYYY-MM-DD
---

# People Index

> A quick-reference index of people in this vault. Claude uses this to resolve
> name references ("Jo", "the designer") to their exact note, and to understand
> context before suggesting connections.
>
> This is NOT a full copy of person notes — just enough for navigation and context.
> For full details, Claude should read the actual person note.
>
> **Linking rule**: Every person entry MUST include a Markdown link to their vault note
> using the format `[Display Name](path/to/Note Name.md)`. Company references follow
> the same pattern. Use exact file paths relative to vault root.
> If a note doesn't exist yet, write the name in plain text and add *(no note yet)*.

## How to use this index

When the user mentions someone by name, nickname, or role:
1. Check this index first
2. Follow the link to open their vault note
3. If the person isn't here, search the vault for their note, then add them here

## Active / Frequent Contacts

<!-- People the user interacts with regularly -->
<!-- Keep this list short and current — the most important people only -->
<!-- Use exact file path relative to vault root, e.g. [Jo](João Silva.md) -->

| Name | Vault Note | Role / Company | Notes |
|------|-----------|----------------|-------|
| João Silva | [João Silva](João Silva.md) | PM at [Acme Corp](Acme Corp.md) | Tech lead do squad X |
| Maria Oliveira | [Maria Oliveira](Maria Oliveira.md) | Designer at [Acme Corp](Acme Corp.md) | |
| Carlos Pereira | [Carlos Pereira](Carlos Pereira.md) | PM at [Beta Ltd](Beta Ltd.md) | Mentorado |

## Nicknames & Aliases

<!-- Replace with real nicknames found in notes and conversations -->
<!-- "Vault note" column: always a Markdown link to the actual person note -->

| How user refers to them | Actual name | Vault note |
|------------------------|-------------|-----------|
| Jo | João Silva | [João Silva](João Silva.md) |
| Carol | Carolina Mendes | [Carolina Mendes](Carolina Mendes.md) |

## Mentees

<!-- Replace with actual mentees (type:person with mentee:true in frontmatter) -->

| Name | Vault Note | Since | Status |
|------|-----------|-------|--------|
| Carlos Pereira | [Carlos Pereira](Carlos Pereira.md) | 2024-06-01 | active |
| Ana Lima | [Ana Lima](Ana Lima.md) | 2024-11-01 | paused |

## Former Colleagues / Historical Contacts

<!-- One section per previous company, linked. List people with links if note exists. -->

### [Gamma Inc](Gamma Inc.md)
- [Paulo Rocha](Paulo Rocha.md) — CTO
- [Fernanda Costa](Fernanda Costa.md) — PM

### [Delta SA](Delta SA.md)
- Renato Souza *(no note yet)* — Designer

## Notes

<!-- Conventions observed in this vault about how people are managed -->
Person notes use the person's full name as filename. Company always linked. Mentees have price/frequency in frontmatter.
