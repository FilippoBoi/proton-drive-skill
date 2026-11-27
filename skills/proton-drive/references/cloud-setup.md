# Cloud setup (rclone, e.g. from the Claude app on a phone)

## What you are agreeing to
Proton encrypts files end-to-end. For a cloud session to work on them, the session's container must hold your Proton login material (an rclone config with session tokens) and will see the files **decrypted**. This is a deliberate trade-off against Proton's zero-knowledge model. To keep the damage small:

1. **Use a dedicated secondary Proton account** and keep there only the files you want to work on from the phone. Never use the account that holds everything.
2. Store the login in a **personal** (not organization-shared) cloud environment: environment variables are stored in plain text and visible to anyone who can edit that environment.
3. Enable 2FA on that account (rclone supports it) and use a long unique password.
4. This skill contains no program that enforces limits: the safety rules are instructions that Claude follows. The `work:` alias limits which folder Claude uses, but the credentials reach the whole account. Treat them as full access to it.

The rclone `protondrive` backend is unofficial and marked beta, since it relies on reverse-engineered behaviour. Proton's own SDK is still a preview not meant for third-party use. Updates on Proton's side may break it.

## One-time setup on your PC
1. Install rclone 1.66 or newer by following [rclone's install instructions](https://rclone.org/install/).
2. Run `rclone config`, choose `n` (new remote), name it `proton`, storage type `protondrive`, then enter the secondary account's username and password (and the mailbox password if the account uses Proton's two-password mode) and the current 2FA code (it expires in seconds).
3. Check it: `rclone lsd proton:`
4. In that account create the folder to work in (for example `Work`) and a sibling folder for backups (for example `_backups`). They must not contain one another.
5. Decide how the login reaches rclone in the cloud environment. **This skill never reads or handles the login: rclone does.** Pick one:

   **A. Environment variables (recommended for phone sessions).** rclone can take a whole remote from variables named `RCLONE_CONFIG_<REMOTE>_<KEY>`. On your PC run `rclone config show proton`: every line `key = value` becomes a variable `RCLONE_CONFIG_PROTON_<KEY IN CAPITALS>`. Set these in the cloud environment (change the folder names to yours):

   | Variable | Value |
   |---|---|
   | `RCLONE_CONFIG_PROTON_TYPE` | `protondrive` |
   | `RCLONE_CONFIG_PROTON_USERNAME` | `username` from the config |
   | `RCLONE_CONFIG_PROTON_PASSWORD` | `password` from the config (rclone stores it obscured; copy that value as it is) |
   | `RCLONE_CONFIG_PROTON_CLIENT_UID` | `client_uid` from the config |
   | `RCLONE_CONFIG_PROTON_CLIENT_ACCESS_TOKEN` | `client_access_token` from the config |
   | `RCLONE_CONFIG_PROTON_CLIENT_REFRESH_TOKEN` | `client_refresh_token` from the config |
   | `RCLONE_CONFIG_PROTON_CLIENT_SALTED_KEY_PASS` | `client_salted_key_pass` from the config |
   | `RCLONE_CONFIG_PROTON_MAILBOX_PASSWORD` | only if the account uses two-password mode |
   | `RCLONE_CONFIG_WORK_TYPE` / `RCLONE_CONFIG_WORK_REMOTE` | `alias` / `proton:Work` |
   | `RCLONE_CONFIG_BACKUP_TYPE` / `RCLONE_CONFIG_BACKUP_REMOTE` | `alias` / `proton:_backups` |

   **B. Plugin option (Claude Code with the plugin installed, Linux or macOS).** Put the three remotes in one file and give Claude Code the file as one base64 string when it asks for the plugin's "rclone config (base64)" option, which is kept in secure storage. A start-of-session hook then writes it to `~/.config/rclone/rclone.conf` if no rclone config exists there. This path has not been tested in a real Claude Code session by the author.
   - Save the remote and append the aliases to it:
     ```ini
     [work]
     type = alias
     remote = proton:Work

     [backup]
     type = alias
     remote = proton:_backups
     ```
     macOS/Linux: `rclone config show proton > proton.conf`, then append the block above to `proton.conf`.
   - Encode the file: `base64 -w0 proton.conf` (on macOS: `base64 -i proton.conf`).
   - Delete `proton.conf` afterwards.

   Treat every value above like a password: do not paste them in a chat, a repository or an issue.

## Cloud environment (claude.ai/code → environment settings)
- **Environment variables** (personal environment): the variables of option A. Optional: `PROTON_DRIVE_EXCLUDE` (for example `Private/**,*.kdbx`), `PROTON_DRIVE_READ_ONLY=1` to forbid writes, `PROTON_DRIVE_LARGE_MB`.
- **Network access:** allow `mail.proton.me` (the API host that rclone's Proton backend uses by default, taken from its source code). File data goes to storage hosts that Proton's API returns at run time, and the names are not known in advance: start a session, run the health check in `cloud-mode.md`, and add each additional host that the proxy reports as blocked.
- **rclone in the container:** install it with the environment's setup script, following the install instructions linked above, so that `rclone version` works in a new session.

## Getting the skill into cloud sessions
Install it as a plugin (see the README) in the environment if your setup allows it, or copy this folder into `.claude/skills/proton-drive/` of a repository that you attach to the session (a private repository of your own is fine), or install the packaged skill from your account settings (Capabilities → Skills). If it does not show up in a new session, use the repository route.

## Using it from the phone
Open the Code tab in the Claude app, start a session in the environment above, and ask in plain language ("list the files in Work", "rename the invoices from March"). The skill starts with a health check.

## Known issues and what to try
- **Login fails after a while:** session tokens expire or rotate, and a container cannot keep refreshed tokens between sessions. Repeat steps 2 and 3 on your PC and update the variables (option A) or the plugin option (option B). If this happens often, the cloud mode is not reliable enough for you.
- **Upload says "already exists" after an interrupted transfer:** retry once; if it persists, remove the stale draft in the Proton web app.
- **Stale listings:** rclone caches metadata; list the parent folder again after a minute.
- **Slow or timed-out large transfers:** keep large files out of the working folder.
