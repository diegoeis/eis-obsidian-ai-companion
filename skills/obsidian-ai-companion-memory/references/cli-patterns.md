# Obsidian CLI & Filesystem Patterns

Reference for how to efficiently interact with an Obsidian vault.
The goal is always: find the right information with minimum tokens.

## Priority order for vault access

1. **Memory files first** — `claude-companion/` almost always has the answer
2. **Obsidian CLI** — primary tool for all searches and queries (uses Obsidian's in-memory index — no disk scanning, fastest option)
3. **Bash/grep fallback** — only when Obsidian is not running (e.g., during automated setup)
4. **Read specific files** — only after narrowing down which files matter
5. **Never** — read the entire vault or iterate all files without a filter

The CLI is faster and cheaper in tokens than grep because Obsidian's index is already
in memory. For a vault with thousands of notes, this difference is significant.

---

## Obsidian CLI (official, v1.12+)

Requires Obsidian to be running. Supports single-command and interactive TUI mode.

### Search — the most important commands

```bash
# Full-text search
obsidian search query="keyword"

# Search by frontmatter property (exact match)
obsidian search query="[property:value]"

# Examples
obsidian search query="[type:person]"
obsidian search query="[name:Diego]"
obsidian search query="[status:active]"
obsidian search query="[tags:product-management]"
obsidian search query="[company:Frota 162]"

# Combine conditions
obsidian search query="[type:meet] [company:Frota 162]"

# Numeric comparisons
obsidian search query="[price:>300]"

# Quoted values for phrases
obsidian search query="[name:\"João Silva\"]"

# Search with format output (json is best for parsing)
obsidian search query="[type:person]" format=json
obsidian search query="[type:person]" format=paths
```

### File operations

```bash

# File info
obsidian file file="Note Name.md"
obsidian file path="folder/Note Name.md"

# Read a note
obsidian read file="Note Name"
obsidian read path="folder/note.md"

# Read only properties (frontmatter)
obsidian properties file="Note Name"

# Create a note (optionally from a template)
obsidian create name="New Note" template="template-name"

# Overwrite a File
obsidian create overwrite name="New Note" template="template-name"

# Append content to a note
obsidian append file="Daily Note" content="- New item"

# Set a property on a note
obsidian property:set file="Note Name" key=status value=active

# Move a note
obsidian move file="Note Name" to="Archive/"

# List files in a folder
obsidian files folder="meets"
obsidian files folder="meets" format=paths
```

### Link and graph analysis

```bash
# Find all backlinks to a note
obsidian backlinks file="João Silva"

# Find all links from a note
obsidian links file="Note Name"

# Find orphan notes (no links at all)
obsidian orphans

# Find broken links
obsidian unresolved
```

### Daily notes

```bash
obsidian daily                             # Open today's daily note
obsidian daily:append content="- item"     # Add to today's note
obsidian daily:path                        # Get daily note path. Returns the expected path even if the file hasn't been created yet.
obsidian daily:read                        # Read daily note contents.
```

### Vault info

```bash
obsidian vaults                            # List all vaults
obsidian plugins                           # List installed plugins
obsidian plugins:enable                    # List installed plugins enabled
obsidian folders                           # List all folders
obsidian templates                         # List all templates
obsidian aliases                           # List all aliases
obsidian bases                             # List all base files in vault
obsidian base:views                        # List views in the current base file
obsidian files                             # List files in the vault
obsidian files format=total                # Count all files
obsidian themes            # List installed themes
obsidian bookmarks         # List bookmarks
obsidian deadends          # List files with no outgoing links
obsidian properties        # List properties in the vault
```

### List things
```shell
obsidian aliases           # List aliases in the vault
obsidian backlinks         # List backlinks to a file
obsidian commands          # List available command IDs
obsidian diff              # List or diff local/sync versions
obsidian history           # List file history versions
obsidian history:list      # List files with history
obsidian hotkeys           # List hotkeys
obsidian links             # List outgoing links from a file
obsidian orphans           # List files with no incoming links
obsidian recents           # List recently opened files
obsidian snippets          # List installed CSS snippets
obsidian snippets:enabled  # List enabled CSS snippets
obsidian sync:deleted      # List deleted files in sync
obsidian sync:history      # List sync version history for a file
obsidian tabs              # List open tabs
obsidian tags              # List tags in the vault
obsidian tasks             # List tasks in the vault
obsidian unresolved        # List unresolved links in vault
```

### Output formats

All commands support `format=` parameter:
- `format=json` — structured data, best for parsing
- `format=paths` — file paths only, lightweight
- `format=md` — markdown list
- `format=csv` — spreadsheet
- `format=yaml` — YAML output

---

## Bash fallback (when Obsidian is not running)

Use these only during the initial setup phase or when the CLI is unavailable.

### Find notes by frontmatter property
```bash
find {VAULT_ROOT} -name "*.md" ! -path '*/.obsidian*' \
  | xargs grep -l "^type: person" 2>/dev/null
```

### Find notes mentioning a person
```bash
grep -rl "\[\[João Silva\]\]" {VAULT_ROOT} --include="*.md" \
  ! -path '*/.obsidian*'
```

### Read only frontmatter (avoids loading full note body)
```bash
awk '/^---/{c++; if(c==2) exit} {print}' note.md
# or simply:
head -30 note.md
```

### Sample properties across the vault (for discovery during setup)
```bash
find {VAULT_ROOT} -name "*.md" ! -path '*/.obsidian*' | head -100 \
  | xargs grep -h "^[a-z_]*:" 2>/dev/null \
  | sort | uniq -c | sort -rn | head -30
```

### Count notes by type
```bash
find {VAULT_ROOT} -name "*.md" ! -path '*/.obsidian*' \
  | xargs grep -h "^type:" 2>/dev/null \
  | sort | uniq -c | sort -rn
```

### Read Obsidian config files (always use bash, these are JSON)
```bash
cat {VAULT_ROOT}/.obsidian/app.json
cat {VAULT_ROOT}/.obsidian/community-plugins.json
cat {VAULT_ROOT}/.obsidian/plugins/periodic-notes/data.json
```

---

## Obsidian config files reference

| File | What it contains |
|------|-----------------|
| `.obsidian/app.json` | Template folder, attachment folder, new file location |
| `.obsidian/core-plugins.json` | Which core plugins are enabled |
| `.obsidian/community-plugins.json` | List of installed community plugins |
| `.obsidian/plugins/periodic-notes/data.json` | Daily notes folder and format |
| `.obsidian/plugins/templater-obsidian/data.json` | Templater settings and template folder |
| `.obsidian/plugins/dataview/data.json` | Dataview settings |
| `.obsidian/bookmarks.json` | User's bookmarked notes and folders |

Note: config files are always read via bash — the CLI doesn't expose them directly.
