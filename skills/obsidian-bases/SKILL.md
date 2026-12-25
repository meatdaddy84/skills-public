---
name: obsidian-bases
description: Create, edit, and troubleshoot Obsidian Bases (.base) files, views, filters, formulas, and YAML properties.
---

## Workflow
1. Confirm the target .base file path or the vault folder/properties to query.
2. For simple table or card views with basic filters, write the .base YAML directly.
3. Read eferences/bases-reference.md ONLY when you need exact syntax for:
   - Complex filter expressions or nested boolean logic (nd / or / 
ot)
   - Custom formulas, date/string functions, or summary aggregations
   - Advanced view layouts, sorting, or property formatting

## Core Rules
- Always output valid YAML for .base files.
- Use existing vault frontmatter property names; do not invent undocumented fields.
- Keep edits minimal and preserve existing views unless asked to replace them.
