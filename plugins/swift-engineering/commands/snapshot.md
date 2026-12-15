---
description: Asks Claude to generate a snapshot summary for a future session. Writes it to file. It can then be read by the `restore-snapshot` command.
disable-model-invocation: true
---

Generate a handoff summary and write it to `.claude/snapshot.md`.

## Include:

1. **Summary** - What was accomplished (2-4 bullets)
2. **State** - Branch, uncommitted changes, open beads/tasks with IDs, any claude-mem references (if known)
3. **Decisions** - Any choices made or pending
4. **Next** - Clear starting point.

Keep under 250 words. Use IDs and file paths for quick lookup.

**Never include secrets** — no tokens, passwords, API keys, private URLs with credentials, or personal data, even if they appeared in the conversation. Refer to them generically (e.g. "API key configured in Keychain").

If `.claude/snapshot.md` is not covered by `.gitignore`, tell the human and suggest adding it, so the snapshot is never committed.

## Output:

Write the summary to `.claude/snapshot.md`.
