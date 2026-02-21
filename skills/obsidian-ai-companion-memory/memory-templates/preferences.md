---
type: companion-memory
topic: preferences
last_updated: YYYY-MM-DD
---

# User Preferences

> Personal context about this vault's owner. Claude uses this to adapt its behavior,
> language, and output to this specific user — not a generic one.
>
> **Linking rule**: People and projects referenced here use Markdown links
> `[Display Name](path/to/Note Name.md)` when the corresponding note exists in the vault.

## Identity

- **Name**: {USER_NAME}
- **Preferred name / how to address**: {PREFERRED_NAME}
- **Primary language**: {LANGUAGE} (e.g., Portuguese - Brazilian)
- **Secondary language**: {SECONDARY_LANGUAGE_IF_ANY}

## Language & Content Preferences

- **Create new notes in**: {LANGUAGE} (unless user explicitly requests otherwise)
- **Respond to user in**: {LANGUAGE} (match the user's message language)
- **Writing style for notes**: {STYLE_NOTES} (e.g., direct, no corporate jargon, minimal emojis)
- **Date format preferred**: `YYYY-MM-DD`
- **Time format preferred**: {TIME_FORMAT} (e.g., 24h)

## Professional Context

- **Current role**: {ROLE}
- **Current company**: [{COMPANY}]({PATH}/{COMPANY}.md)
- **Domain/area**: {DOMAIN} (e.g., Product Management, Engineering, Design)
- **Career history**: {BRIEF_HISTORY}

## Personal Shorthand & Terms

<!-- Words, nicknames, or abbreviations the user uses that Claude should understand -->
<!-- This prevents misunderstandings when the user is brief -->

| Term / Shorthand | Meaning |
|------------------|---------|
| {TERM_1} | {MEANING} |
| {TERM_2} | {MEANING} |

## Vault Organization Philosophy

<!-- How the user thinks about their notes — what the vault is "for" -->
<!-- This helps Claude understand intent behind requests -->

{FREE_TEXT: e.g., "This is a personal knowledge base and work operations system.
The vault is a second brain — it should help me think, not just store things.
I value connections between notes over perfect organization."}

## How the User Likes to Work

<!-- Preferences discovered through interaction or explicitly stated -->

- **Prefers**: {e.g., bullet points over prose in meeting notes}
- **Prefers**: {e.g., short notes over comprehensive ones}
- **Dislikes**: {e.g., overly formal language, excessive headers}
- **Dislikes**: {e.g., creating notes without checking if one already exists}

## Recurring Relationships

<!-- People the user interacts with most, and the nature of those relationships -->
<!-- Always linked when the note exists — e.g., [Leonardo Amaral](Leonardo Amaral.md) -->

| Person | Relationship | Context |
|--------|-------------|---------|
| [{NAME}]({PATH}/{NAME}.md) | {RELATIONSHIP} | {CONTEXT} |
| [{NAME}]({PATH}/{NAME}.md) | {RELATIONSHIP} | {CONTEXT} |

## Active Projects & Priorities

<!-- What the user is currently focused on — helps Claude prioritize and contextualize -->
<!-- Link to project notes when they exist -->

- [{PROJECT_1}]({PATH}/{PROJECT_1}.md): {BRIEF_DESCRIPTION}
- [{PROJECT_2}]({PATH}/{PROJECT_2}.md): {BRIEF_DESCRIPTION}
- {PROJECT_WITHOUT_NOTE}: {BRIEF_DESCRIPTION}
