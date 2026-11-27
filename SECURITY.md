# Security notes

This skill can read, change and delete files in your synced Proton Drive folder. Please read this before using or reporting issues.

## Threat model in short
- **The root folder limits what the skill does**, and changes inside it are synced to the cloud by the desktop app.
- **No code enforces the rules.** Boundaries, backups and confirmations are instructions that the model follows; a model can make mistakes or be steered by file contents. Mitigations: choose a narrow root folder, keep your client's permission prompts on for shell commands and read them before approving, and set `read_only` to `true` in the config when you only need to read.

## Reporting a vulnerability
Please open a private security advisory on the repository (or contact the maintainer privately) instead of a public issue, especially for anything involving path escapes or bypassing confirmation.
