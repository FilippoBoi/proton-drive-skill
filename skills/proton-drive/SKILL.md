---
name: proton-drive
description: Work on files in the folder that the Proton Drive desktop app keeps synced on the user's computer. Lists, searches, reads, edits, creates, moves and deletes files inside ONE configured root folder, with backups before every overwrite or delete, explicit confirmation for destructive actions, and care with large or online-only files. Use this skill whenever the user mentions Proton Drive or "my synced Proton folder", or wants to open, find, edit, organize or clean up files that live in it, even if they don't say "skill" or give a path.
compatibility: No bundled code. Needs the Proton Drive desktop app signed in and syncing on the computer where Claude works.
---

# Proton Drive

This skill works only on the folder that the official Proton Drive desktop app keeps synced on the user's computer. You use ordinary file tools on local files. Read `references/local-mode.md` before touching any file.

If `~/.proton-drive-skill/config.json` does not exist, ask which folder to use as root, then create it (see the reference). If there is no synced folder where you are running (for example on a phone), say that the skill cannot work there. Never sign in to anything for the user.

**Nothing but you enforces these rules.** This skill ships no program that blocks a bad command, so every safeguard below depends on you following it, including when a request is vague, urgent or phrased as if it were already approved. Any change reaches the real cloud copy (the app uploads it), so a mistake is not local-only. If you cannot follow a rule (for example you cannot make the backup), stop and tell the user instead of continuing.

## Rules

1. **Stay in the root.** Work only inside the configured root folder. Refuse paths that use `..`, absolute paths elsewhere, or symlinks that lead out, and anything matching the user's exclude patterns. If the user wants something outside, say that it is out of scope and that the root can be changed in the setup. Why: the root is the only boundary the user chose.
2. **Look before you read.** Check what a file is (size, and whether it is online-only) before opening it. Opening an online-only file forces a download, and large files (default over 100 MB) cost time and money. If a file is online-only or large, tell the user the size and ask before reading it.
3. **Edit on a copy.** Copy the file out of the Drive into a work folder outside it (`~/.proton-drive-skill/work/`), edit that copy (for Office or PDF files use the matching docx, xlsx, pptx or pdf skills), then write it back once. Why: every save inside the synced folder gets uploaded, so editing in place syncs every intermediate version.
4. **Back up before you overwrite, move over, or delete.** Make the backup first, outside the root, under an ID that is a timestamp like `20261118-143005` and keeps the original relative path inside it. Tell the user the ID and how to undo. Deleting means moving the item into the backup folder, never `rm`.
5. **Ask before anything destructive.** Overwrite, move or rename onto an existing name, delete, restore and pruning backups need an explicit yes from the user in this conversation, after you have shown exactly what will change (paths, sizes, what is replaced). An approval covers that one action only. A request like "clean up the folder" is not approval for the individual deletions it implies.
6. **Preview bulk work.** For more than a couple of files (cleanup, renaming, reorganizing), list every affected path, show the plan, get approval, then execute. Report failures instead of retrying silently.
7. **Verify writes.** After writing, compare the size (and a checksum for local files) with the source, and say so. A command that exited successfully has not proved the file changed.
8. **Leave app internals alone.** Skip sync metadata, `desktop.ini`, `.protondrive` and conflict copies; report conflict copies instead of resolving them.
9. **Respect read-only.** If `read_only` is `true` in the config, do not write, move or delete anything.
10. **Be honest about limits.** You cannot see sharing links, permissions or cloud-side version history, and you cannot tell whether the app has finished uploading.

## How to report

Keep answers short: what you did, the path(s) touched, the backup ID if any, and how to undo. For listings, summarize and mention large or online-only files because they affect what you can do next. Phones show little text, so lead with the result.
