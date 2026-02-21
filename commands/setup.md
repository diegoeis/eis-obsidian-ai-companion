---
description: Set up vault memory for the first time — triggers the memory skill to build claude-companion/
---

# Setup Vault Memory

Entry point for first-time vault memory setup. This command delegates all logic to the
`eis-obsidian-ai-companion` memory skill, which owns the `claude-companion/` folder.

## When to use

- First time using this plugin with a vault
- Memory was deleted and needs a full rebuild
- User asks to "reset" or "rebuild" vault memory

## What this command does

Invoke the vault memory skill with `operation: CREATE`.

Tell the skill:
- The user wants a full vault memory setup
- It should run all discovery phases automatically
- It should validate findings with the user before writing files
- It should confirm when done

The skill handles everything: vault discovery, people indexing, pattern detection,
file writing, and confirmation. Do not perform any vault analysis here — that is the
skill's job.

## After setup completes

Once the skill confirms memory is built, inform the user that all commands are now ready:

```
Vault memory is ready. You can now use:
- /find — search notes by person, topic, or date
- /analyze — synthesize what your vault says about a topic
- /connect — find relationships between notes
- /write — write articles in your voice
- /create-note — create notes following your vault conventions
- /update — refresh memory after vault changes
```
