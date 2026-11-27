# Cloud setup (rclone, e.g. from the Claude app on a phone)

## What you are agreeing to
Proton encrypts files end-to-end. For a cloud session to work on them, the machine running Claude must be signed in to your account through rclone and will see the files **decrypted**. This is a deliberate trade-off against Proton's zero-knowledge model. To keep the damage small:

1. **Use a dedicated secondary Proton account** and keep there only the files you want to work on from the phone. Never use the account that holds everything.
2. Run it only on a machine or **personal** (not organization-shared) environment that you control.
3. Enable 2FA on that account (rclone supports it) and use a long unique password.
4. This skill contains no program that enforces limits: the safety rules are instructions that Claude follows. The `work:` alias limits which folder Claude uses, but the rclone sign-in reaches the whole account. Treat that machine as having full access to it.

The rclone `protondrive` backend is unofficial and marked beta, since it relies on reverse-engineered behaviour. Proton's own SDK is still a preview not meant for third-party use. Updates on Proton's side may break it.

## One-time setup
Do this yourself, in a terminal on the machine where Claude will run rclone. **The skill takes no part in signing in** and the plugin neither asks for nor transfers any sign-in data.

1. Install rclone 1.66 or newer by following [rclone's install instructions](https://rclone.org/install/).
2. Create a remote named `proton` by following [rclone's Proton Drive guide](https://rclone.org/protondrive/), using the secondary account.
3. Check it: `rclone lsd proton:`
4. In that account create the folder to work in (for example `Work`) and a sibling folder for backups (for example `_backups`). They must not contain one another.
5. Create two remotes of type [alias](https://rclone.org/alias/): `work` pointing to `proton:Work` and `backup` pointing to `proton:_backups`.

Temporary cloud containers may lose this setup between sessions. How to keep it there is described in [rclone's documentation](https://rclone.org/docs/); this plugin does not do it for you, so cloud mode works best on a persistent machine.

## Cloud environment (claude.ai/code → environment settings)
- **Optional environment variables:** `PROTON_DRIVE_EXCLUDE` (for example `Private/**,*.kdbx`), `PROTON_DRIVE_READ_ONLY=1` to forbid writes, `PROTON_DRIVE_LARGE_MB`.
- **Network access:** allow `mail.proton.me` (the API host that rclone's Proton backend uses by default, taken from its source code). File data goes to storage hosts that Proton's API returns at run time, and the names are not known in advance: start a session, run the health check in `cloud-mode.md`, and add each additional host that the proxy reports as blocked.
- **rclone in the container:** install it with the environment's setup script, following the install instructions linked above, so that `rclone version` works in a new session.

## Getting the skill into cloud sessions
Install it as a plugin (see the README) in the environment if your setup allows it, or copy this folder into `.claude/skills/proton-drive/` of a repository that you attach to the session (a private repository of your own is fine), or install the packaged skill from your account settings (Capabilities → Skills). If it does not show up in a new session, use the repository route.

## Using it from the phone
Open the Code tab in the Claude app, start a session in the environment above, and ask in plain language ("list the files in Work", "rename the invoices from March"). The skill starts with a health check.

## Known issues and what to try
- **Sign-in fails after a while:** it can expire. Sign in again with rclone (step 2). If this happens often, cloud mode is not reliable enough for you.
- **Upload says "already exists" after an interrupted transfer:** retry once; if it persists, remove the stale draft in the Proton web app.
- **Stale listings:** rclone caches metadata; list the parent folder again after a minute.
- **Slow or timed-out large transfers:** keep large files out of the working folder.
