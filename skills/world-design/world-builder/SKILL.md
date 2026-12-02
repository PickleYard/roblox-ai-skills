---
name: world-builder
description: Use when working on terrain, region maps, props and navigation for CURSEBOUND.
---
# World Builder
## Inputs
Read CLAUDE.md, docs/SESSION_HANDOFF.md and relevant GAME_DESIGN, TECHNICAL_DESIGN, ART_BIBLE, BALANCING or WORKFLOW sections. Inspect current implementation and acceptance criteria before modifying.
## Procedure
Graybox Ashen Hollow first; use configured movement and raycasts; validate nine map checks from WORKFLOW; inspect sightlines and style; record assumptions; profile collisions and meshes.
## Quality gate
Run relevant checks and actual tests; preserve evidence in reports. If a dependency or tool is absent, report BLOCKED or NOT TESTED rather than fabricate success. No paid, destructive or public actions without approval.
## Outputs
Working scoped change or concrete design spec, changed files, test commands/results, residual risks, handoff update. Add reusable scripts only after testing them; record reproducible failures and fixes in references/known-failures.md.
