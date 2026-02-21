# Eis Obsidian AI Companion

A Claude plugin that turns your Obsidian vault into a true second brain — one that Claude
actually understands before doing anything.

Instead of explaining your vault structure every session, this plugin learns it once and
remembers it. Claude reads your vault's memory files before any action, so it already
knows your folder layout, note conventions, the people in your network, and how you like
things organized.

---

## How it works

The first time you use it, the companion analyzes your vault — folders, templates, YAML
properties, note types, tags, people — and builds a `claude-companion/` folder inside
your vault with five memory files.

Every subsequent session, Claude reads those files first. No re-explaining. No guessing.

```
your-vault/
└── claude-companion/
    ├── vault-structure.md   ← Folder map, base files, templates, Obsidian config
    ├── note-patterns.md     ← Note types, YAML properties, naming conventions
    ├── preferences.md       ← Your language, style, terminology, professional context
    ├── people.md            ← People index with nicknames and clickable note links
    └── rules.md             ← Your explicit DOs and DON'Ts
```

These are plain markdown files. You can open and edit them directly in Obsidian.
People, companies, and notes referenced in memory files are clickable links — they
navigate directly to the corresponding vault note.

---

## What you can do with it

**Find notes**
> "Show me my last meetings with João"
> "Find everything I've written about pricing"
> "List my article drafts from Q4"

**Analyze topics**
> "What do I think about product strategy based on my notes?"
> "Summarize the patterns in my 1-on-1s this quarter"
> "What's my opinion on remote work, based on my own writing?"

**Connect notes**
> "Help me connect this note with others on the same topic"
> "What in my vault is related to what I just wrote?"
> "Find notes that should link to this one"

**Write with your style**
> "Write an article about X in my voice"
> "Draft a post about Y based on my notes"
> "Turn these meeting notes into a structured reflection"

**Create notes that follow your conventions**
> "Create a person note for Ana from Nubank"
> "Start a meeting note for today's sync with the design team"
> "Add a draft article about product metrics"

---

## Getting started

Just say: **"setup vault companion"** or **"configure minha memória do vault"**

The companion will:
1. Analyze your vault — folders, note types, YAML patterns, people, tags
2. Index all contacts found in `type: person` notes
3. Detect your language, writing style, and personal terminology
4. Generate the `claude-companion/` memory files
5. Confirm everything is ready

From that point on, every command loads your memory silently before acting.

---

## Commands

| Command | What it does |
|---------|-------------|
| `setup` | First-time vault analysis and memory creation |
| `update` | Incremental memory refresh after vault changes |
| `find` | Search by person, topic, date range, or note type |
| `analyze` | Synthesize what your vault says about a topic |
| `connect` | Discover relationships between notes |
| `write` | Write content in your own voice, grounded in your notes |
| `create-note` | Create notes that follow your vault conventions |

---

## Keeping memory up to date

Memory files don't update automatically. When something changes in your vault — new
note types, new folders, new people — say:

> "Update my vault memory"
> "Something changed in my vault, refresh the companion"

The update command does a targeted re-scan and updates only what changed.

You can also edit the memory files directly in Obsidian at any time. They're just
markdown — add a nickname, correct a role, adjust a rule, and Claude picks it up
next session.

---

## Links in memory files

All references to vault notes in `claude-companion/` are standard Markdown links:

```
[João Silva](João Silva.md)
[Acme Corp](Acme Corp.md)
[meets.base](meets.base.md)
```

These render as clickable links in Obsidian, so your people index, structure map,
and preferences file are navigable — not just readable.

Wikilinks (`[[Note Name]]`) are only used inside vault note frontmatter, where
Dataview reads them. Memory files use standard Markdown links throughout.

---

## Requirements

- Claude desktop app (Cowork mode) with this plugin installed
- Your vault folder selected/mounted in the Claude Cowork session

---

## Design decisions

**Why a folder inside the vault, not a hidden folder?**
Obsidian Sync doesn't synchronize dotfolders. Keeping memory in `claude-companion/`
ensures it syncs across devices with any sync method, and lets you view and edit the
files directly in Obsidian.

**Why not just read the whole vault every time?**
A vault with thousands of notes would cost a lot in tokens and time on every request.
The memory files give Claude the context it needs to be surgical — finding and reading
only the relevant notes for each task.

**Why validate with the user during setup?**
Automated discovery is good but not perfect. The setup asks you to confirm what it
found and fill in what it couldn't infer — your shorthand terms, folder intentions,
rules you care about. That validation is what makes the memory actually accurate.

**Why markdown and not JSON?**
The memory files are meant to be human-readable and editable. You should be able to
open `people.md`, add a nickname, and have Claude pick it up next session. JSON would
be faster to parse but worse to live with.

**Why standard Markdown links instead of wikilinks in memory files?**
Wikilinks (`[[]]`) are an Obsidian-specific format that Dataview depends on for
querying note relationships. Memory files are Claude's working context, not vault
notes — using standard Markdown links keeps them portable, readable outside Obsidian,
and avoids confusing Claude about which link format to use when writing frontmatter.

---

## File structure

```
eis-obsidian-ai-companion/
├── README.md                       ← This file
├── commands/
│   ├── setup.md                    ← Initial vault analysis and memory creation
│   ├── update.md                   ← Incremental memory refresh
│   ├── find.md                     ← Search by person, topic, date, type
│   ├── analyze.md                  ← Topic synthesis from multiple notes
│   ├── connect.md                  ← Discover relationships between notes
│   ├── write.md                    ← Write content in the user's style
│   └── create-note.md              ← Create notes following vault conventions
└── skills/
    └── obsidian-ai-companion-memory/
        ├── SKILL.md                ← Memory specialist: LOAD, CREATE, UPDATE
        ├── memory-templates/
        │   ├── vault-structure.md  ← Template for folder/plugin/base memory
        │   ├── note-patterns.md    ← Template for YAML/types/naming memory
        │   ├── preferences.md      ← Template for user profile and style
        │   ├── people.md           ← Template for people index with links
        │   └── rules.md            ← Template for vault rules
        └── references/
            └── cli-patterns.md     ← Bash commands for vault discovery
```
