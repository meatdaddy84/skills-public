---
name: vault-sync-and-triage
description: Process unfiled notes in 00-Inbox, enforce Obsidian frontmatter and WikiLinks, update daily logs, and sync changes with MeatVaultGIT.
---
# Vault Inbox Triage & Git Sync
1. Read all `.md` files in `00-Inbox/` (excluding `README.md`).
2. Classify each note into `02-Projects/` (active work) or `03-Knowledge/` (evergreen reference).
3. Add valid YAML frontmatter (`created`, `tags`, `status`) and replace references to existing notes with `[[WikiLinks]]`.
4. Move the file to its target folder and log a backlink in `01-Daily/YYYY-MM-DD.md`.
5. Never run `git init` or any git command inside `/storage/emulated/0`. To sync changes, tell the user to tap the Sync-Vault widget instead.
