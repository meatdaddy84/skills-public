# Public Skills Mirror

A point-in-time public mirror of agent skills, published so they can be used with
n8n Skill Sync (which requires a public GitHub source).

## Contents

- `skills/` — 55 skill folders. Each folder contains `SKILL.md` and any Markdown
  reference files it uses.
- `MANIFEST.txt` — skill name and number of Markdown files included.

## Sources

Mirrored from these private source repositories:

- `meatserver-hub-backup` — `agents-skills/` and `hermes/skills/`
- `MeatVaultGIT` — `.agents/skills/`

## Excluded

- `desktop-ai-stack-manager` and `pi-worker` — these contain internal hostnames,
  IP addresses, and local file paths, so they were not published.
- Nine skills contain scripts and/or binary assets:
  `aws-observability`, `aws-well-architected-review`, `aws-ai-ml`,
  `launch-with-aws`, `aws-app-monetization`, `amazon-bedrock`,
  `aws-serverless`, `diagnosing-bugs`, and `ocr-document-processing-skill`.
  Only their `SKILL.md` and Markdown reference files are included here, because
  n8n skills accept `SKILL.md` plus Markdown references and refuse scripts and
  non-Markdown files. Those skills may be incomplete without their scripts/assets.
- `hermes-memory/Skills` was not included because its files are not n8n-style
  skill folders (no `SKILL.md`).

## Secret scan

Every published Markdown file was scanned for private keys, GitHub/AWS/Google/
Slack/Stripe/NPM/PyPI/HuggingFace/OpenAI tokens, JWTs, webhooks, connection
strings, URL credentials, and internal hostnames/paths. No live credentials or
private keys were found. The scanner did flag placeholder values, example URLs,
and code variable names; those were reviewed and are not secrets.

This is a pattern-based scan, not a guarantee. If you add new skills, re-run a
secret scan before publishing.

## n8n

With Skill Sync enabled on the n8n instance, import this public repository (or
its `skills` folder) and select the skills you want. The repository contains no
scripts or non-Markdown files at the skill level.

This mirror is static. If the source skills change, update the mirror and let
n8n sync the new revision.