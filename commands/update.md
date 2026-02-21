---
description: Refresh vault memory — triggers the memory skill to update claude-companion/ after vault changes
---

# Update Vault Memory

Entry point for refreshing vault memory. This command delegates all update logic to the
`eis-obsidian-ai-companion` memory skill, which owns the `claude-companion/` folder.

## When to use

- After adding many new notes, people, or folders
- When Claude seems unaware of recent vault changes
- User asks to "refresh memory", "update vault index", "vault is outdated"
- Periodically as a maintenance step

## What this command does

Invoke the vault memory skill with `operation: UPDATE`.

Pass the context to the skill:
- Reason for update: user-requested full refresh (no specific change signal)
- The skill should diff current memory against the vault and update what changed

The skill handles everything: detecting changes, updating the relevant files, and
confirming what was updated. Do not perform any vault scanning here — that is the
skill's job.

## After update completes

The skill will confirm what changed. If the user triggered this manually, confirm:

```
Memory is current. All commands (/find, /analyze, /write, /create-note, /connect)
will now work with the updated vault context.
```
