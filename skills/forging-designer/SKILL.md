---
name: forging-designer
description: Use when working on materials, recipes, quality and enchantments for CURSEBOUND.
---
# Forging Designer
## Inputs
Read CLAUDE.md, docs/SESSION_HANDOFF.md and relevant GAME_DESIGN, TECHNICAL_DESIGN, ART_BIBLE, BALANCING or WORKFLOW sections. Inspect current implementation and acceptance criteria before modifying.
## Procedure
Define recipe and material registry; server-owned crafting session and bounded outcomes; validate ownership and proximity; atomic consume/grant; test retries, invalid materials, stacking and conservation.
## Quality gate
Run relevant checks and actual tests; preserve evidence in reports. If a dependency or tool is absent, report BLOCKED or NOT TESTED rather than fabricate success. No paid, destructive or public actions without approval.
## Outputs
Working scoped change or concrete design spec, changed files, test commands/results, residual risks, handoff update. Add reusable scripts only after testing them; record reproducible failures and fixes in references/known-failures.md.
