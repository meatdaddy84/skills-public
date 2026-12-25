---
name: json-canvas
description: Create, edit, and validate Obsidian JSON Canvas (.canvas) files with nodes, edges, groups, and layout coordinates.
---

## Workflow
1. Confirm the target .canvas file path and the nodes/connections to add or modify.
2. For simple text/file nodes and basic edges, write valid JSON Canvas directly.
3. Read eferences/json-canvas-reference.md ONLY when you need exact schema details for:
   - Group nodes, background images, or custom color codes
   - Edge anchor sides (romSide/	oSide), arrow ends, or labels
   - Validation rules or complex multi-node layout calculations

## Core Rules
- Always output valid JSON conforming to the JSON Canvas 1.0 spec.
- Use unique 16-character hex IDs for every node and edge.
- Preserve existing node coordinates unless asked to rearrange the layout.
