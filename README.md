# proton-drive: a Claude skill for your Proton Drive

Lets Claude list, search, read, edit, create, move and delete files in the folder synced by the Proton Drive desktop app, following safety rules: one root folder, a backup before every overwrite or delete, your explicit yes before anything destructive, care with large or online-only files.

> **Unofficial.** Not affiliated with or endorsed by Proton AG.

> **Instructions only.** The plugin contains no code. **The safety rules are followed by Claude, not enforced by a program.**

## Requirements
The official Proton Drive desktop app, signed in and syncing, on the computer where Claude works. The plugin does not connect to Proton itself and does not work on a phone.

## Install

As a Claude Code plugin, from this repository's own marketplace:
```bash
claude plugin marketplace add FilippoBoi/proton-drive-skill
claude plugin install proton-drive@proton-drive-marketplace
```
or copy `skills/proton-drive` to `~/.claude/skills/` (Windows: `%USERPROFILE%\.claude\skills\`). On first use Claude asks which folder to use as root.

## How it works
Claude works on ordinary local files in the synced folder; the desktop app does the syncing. The skill is a set of instructions in [`skills/proton-drive`](skills/proton-drive).

## Known limits
- Rules are followed, not enforced: review what Claude proposes before approving destructive actions, and keep your client's permission prompts on for shell commands.
- Sees only the synced folder; no sharing links, permissions or cloud-side version history.
- The Windows commands in `local-mode.md` are untested. Please report what you see.

## Security and privacy
See [SECURITY.md](SECURITY.md) and [PRIVACY.md](PRIVACY.md). License: [MIT](LICENSE).
