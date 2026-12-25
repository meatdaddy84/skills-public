---
name: obsidian-markdown
description: Format and edit Obsidian-flavored Markdown notes using wikilinks, embeds, callouts, properties, and tags.
---

## Workflow
1. Follow standard Obsidian Markdown ([[wikilinks]], ![[embeds]], YAML frontmatter, and #tags).
2. Read eferences/obsidian-markdown-reference.md ONLY when you need exact syntax for:
   - Custom callout types, foldable callouts, or nested callouts
   - Block references (^block-id), heading links, or image resize syntax
   - Footnotes, math/LaTeX blocks, Mermaid diagrams, or property type rules

## Core Rules
- Keep YAML frontmatter valid and at the very top of the note.
- Prefer vault-relative [[wikilinks]] over raw file paths unless requested otherwise.
- Keep edits minimal and preserve existing frontmatter properties.
