---
description: Write content in your own voice — articles, posts, reflections — grounded in your vault notes
---

# Write With Style

Write content that sounds like the user — not generic AI output. Articles, posts, reflections,
newsletters. Grounded in their actual thinking from their vault.

## Examples

- "Write an article about X with my style"
- "Help me write a post about Y based on my notes"
- "Draft something about Z in my voice"
- "Turn these notes into an article"
- "Write a reflection on X like I would"

---

## Step 1: Load vault memory via skill

Invoke the `eis-obsidian-ai-companion` memory skill with `operation: LOAD`.

The skill locates the vault, checks if `claude-companion/` exists, and returns the memory
files. If memory doesn't exist, the skill runs CREATE automatically before returning.

Use the loaded memory for:
- `vault-structure.md` — folder layout, where articles live
- `preferences.md` — writing preferences, tone, style notes
- `note-patterns.md` — frontmatter conventions for article type

## Step 2: Clarify the request

Understand before writing:
- **Topic**: What is this about?
- **Format**: Article, short post, reflection, newsletter, thread?
- **Destination**: Blog, LinkedIn, newsletter, personal vault only?
- **Length**: Approximate word count or reading time?
- **Source material**: Are there specific notes to draw from?

If the user has given enough context, proceed without asking.

## Step 3: Calibrate the voice

Read 2–4 existing pieces of the same format from the vault.

```bash
# Find published articles or drafts (bash fallback)
VAULT=$(find ~ -name "claude-companion" -type d 2>/dev/null | head -1 | xargs dirname)
grep -rl "^type: article" "$VAULT" --include="*.md" 2>/dev/null | grep -v '.obsidian' | head -8
```

Or with Obsidian CLI (if running):
```bash
obsidian search query="[type:article]" format=paths
```

Read 2–4 of the most relevant ones. Extract:

- **Sentence rhythm** — Long or short? Mix of both? Abrupt endings?
- **Opening style** — Question? Observation? Direct statement? Story?
- **Structure** — Does the user use headers, or continuous prose?
- **Vocabulary** — Technical terms used naturally? Colloquial? Formal?
- **Personal references** — Does the user cite their own experiences? How often?
- **Stance** — Strong opinions, or open-ended exploration?
- **Endings** — Action-oriented? Reflective? Open question?

**Do NOT skip this step.** The calibration is the entire point.

## Step 4: Find relevant source notes

Pull from the vault to ground the writing in the user's actual thinking.

```bash
# Find notes on the topic (bash fallback)
VAULT=$(find ~ -name "claude-companion" -type d 2>/dev/null | head -1 | xargs dirname)
grep -rl "KEYWORD" "$VAULT" --include="*.md" 2>/dev/null | grep -v '.obsidian' | head -10
```

Or with Obsidian CLI:
```bash
obsidian search query="keyword_from_topic" format=paths
```

Read the most relevant ones. Extract:
- Ideas worth including
- Lines or phrases the user wrote that could be used verbatim
- Connections the user has already made
- Opinions or conclusions the user has reached

**Prefer the user's own words wherever possible.**

## Step 5: Write

Write the piece. Keep the calibrated voice active throughout.

**Anti-patterns to avoid:**
- Don't start with "In today's world..."
- Don't use "it's important to note that..."
- Don't end with "In conclusion..."
- Don't pad with filler paragraphs
- Don't use excessive bullet lists if the user writes in prose
- Don't be sycophantic or over-qualifying
- Don't use generic examples when specific ones from the vault exist

**Mirror the user's patterns:**
- Their characteristic openers
- Their paragraph length preferences
- Their use (or non-use) of subheadings
- Their tendency to ask rhetorical questions
- Their way of handling transitions
- Their relationship to uncertainty (do they hedge, or take strong positions?)

## Step 6: Present and invite feedback

After writing, show the piece and explain the style choices:

```
Here's a draft in your voice. I based the style on [Article Name] and [Other Article Name].

A few things I tried to capture:
- [specific observation 1 about their voice]
- [specific observation 2]
- [specific observation 3]

Let me know what feels off — in the ideas or the tone.
```

Then offer:
- "Want me to make it shorter / longer?"
- "Should I add a section about X?"
- "Want me to save this as a draft note in your vault?"

## Step 7: Save to vault (if requested)

If saving, create a note with this frontmatter:

```yaml
---
type: article
database: "[[writings.base]]"
created: YYYY-MM-DD
status: draft
published: false
excerpt: >-
  [One-sentence summary of the piece]
tags:
  - writing
  - [topic tag]
---
```

Save location: wherever articles live according to `claude-companion/vault-structure.md`.
If unknown, save to vault root.

To create with Obsidian CLI:
```bash
obsidian create name="Article Title"
```

Then set properties:
```bash
obsidian property:set file="Article Title" key=type value=article
obsidian property:set file="Article Title" key=status value=draft
obsidian property:set file="Article Title" key=published value=false
```

After saving, notify the memory skill:

```
UPDATE_SIGNAL to eis-obsidian-ai-companion skill:
  operation: UPDATE
  change_type: pattern_changed
  details: "New article note created: [[Article Title]], type: article, status: draft"
```

The skill will update `note-patterns.md` if this introduces a new pattern,
or simply acknowledge if it's consistent with existing patterns.
