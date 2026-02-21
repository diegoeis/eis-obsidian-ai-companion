---
description: Synthesize what your vault says about a topic — patterns, opinions, evolution of thinking
---

# Analyze Topic

Use when you want to understand what your vault says about a subject — patterns,
opinions, evolution of thinking, recurring themes.

## Examples

- "What do I think about product strategy based on my notes?"
- "Analyze my notes on leadership"
- "What patterns do I see in my 1-on-1 meetings?"
- "Give me a synthesis of everything I've written about pricing"
- "What's my opinion on remote work based on my notes?"

---

## The key insight

This is not a search — it's a synthesis. You're not looking for a list of notes.
You want Claude to read across multiple notes and surface patterns, contradictions,
recurring ideas, and evolution of thought. The output should feel like a thoughtful
colleague who read everything and distilled it.

---

## Step 1: Load vault memory via skill

Invoke the `eis-obsidian-ai-companion` memory skill with `operation: LOAD`.

The skill locates the vault, checks if `claude-companion/` exists, and returns the memory
files. If memory doesn't exist, the skill runs CREATE automatically before returning.

Use the loaded memory to guide the analysis — `note-patterns.md` for type filters,
`vault-structure.md` for folders to include or exclude.


Read `{VAULT_ROOT}/claude-companion/`:
- `note-patterns.md` — to understand type values and read priority
- `preferences.md` — to know the user's language and style preferences

## Step 2: Find relevant notes

Cast a wide net — this is synthesis, not targeted lookup.

### CLI (preferred)
```bash
obsidian search query="topic_keyword" format=paths
obsidian search query="[tags:relevant-tag]" format=paths
```

### Bash fallback
```bash
grep -rl "topic_keyword" {VAULT_ROOT} --include="*.md" \
  ! -path '*/.obsidian*' ! -path '*/meets-transcripts/*'
```

Also find notes linked to the most relevant ones:
```bash
obsidian backlinks file="Most Relevant Note"
```

Aim for 5–20 notes for a good synthesis. More than 30 is too broad — narrow the scope
or split into sub-topics.

## Step 3: Read strategically

Read notes in this order:
1. Articles (`type: article`) — the user's most considered thoughts
2. Meeting notes (`type: meet`) — decisions and discussions in context
3. General notes (`type: note`) — raw thinking and ideas
4. Skip transcripts (`type: transcript`) — too verbose, use the meet note instead

For each note: read fully if under ~200 lines. For longer notes, read the first section
and scan section headers.

## Step 4: Synthesize

Look for:
- **Recurring themes** — What ideas appear again and again?
- **Evolution** — Has thinking changed over time? How?
- **Contradictions** — Conflicting views? Interesting, not a problem.
- **Gaps** — What's notably absent? What questions are never answered?
- **Strong opinions** — What does the user feel most strongly about?
- **Connections** — How does this topic relate to other themes in the vault?

## Step 5: Write the analysis

Structure as a narrative, not a bullet dump. The user has already seen the raw notes
— they want interpretation.

```
## What your notes say about [Topic]

[2–3 sentence overview of the main picture]

### Core ideas that appear consistently
[Narrative synthesis of recurring themes]

### How your thinking has evolved
[If there's temporal data — show progression]

### Interesting tensions
[Contradictions or open questions worth exploring]

### Connections to other topics in your vault
[Cross-topic links worth following]

### Notes that shaped this analysis
[[Note Name 1]], [[Note Name 2]], [[Note Name 3]]
```

## Step 6: Offer next actions

- "Want me to turn this into a draft article?"
- "Should I look for notes from other people in your vault on this topic?"
- "Want me to find what's *missing* from your notes on this?"
- "Should I create a summary note linking all these together?"
