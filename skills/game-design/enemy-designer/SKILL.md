---
name: enemy-designer
description: Use when working on enemy AI, bosses and encounters for CURSEBOUND.
---
# Enemy Designer
## Inputs
Read CLAUDE.md, docs/SESSION_HANDOFF.md and relevant GAME_DESIGN, TECHNICAL_DESIGN, ART_BIBLE, BALANCING or WORKFLOW sections. Inspect current implementation and acceptance criteria before modifying.
## Procedure
Build reusable state machines and telegraphs; configure aggro/range/recovery; test pathfinding, stuck states, multiplayer contribution, death and respawn; tune first boss phases.
## Quality gate
Run relevant checks and actual tests; preserve evidence in reports. If a dependency or tool is absent, report BLOCKED or NOT TESTED rather than fabricate success. No paid, destructive or public actions without approval.
## Outputs
Working scoped change or concrete design spec, changed files, test commands/results, residual risks, handoff update. Add reusable scripts only after testing them; record reproducible failures and fixes in references/known-failures.md.
