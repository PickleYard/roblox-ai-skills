---
name: qa-engineer
description: Use when working on tests, playtests, regressions and release readiness for CURSEBOUND.
---
# Qa Engineer
## Inputs
Read CLAUDE.md, docs/SESSION_HANDOFF.md and relevant GAME_DESIGN, TECHNICAL_DESIGN, ART_BIBLE, BALANCING or WORKFLOW sections. Inspect current implementation and acceptance criteria before modifying.
## Procedure
Define acceptance tests; run build/test/lint/format; use Studio multiplayer and real device tests when available; record evidence and PASS/FAIL/BLOCKED/NOT TESTED; add regression tests.
## Quality gate
Run relevant checks and actual tests; preserve evidence in reports. If a dependency or tool is absent, report BLOCKED or NOT TESTED rather than fabricate success. No paid, destructive or public actions without approval.
## Outputs
Working scoped change or concrete design spec, changed files, test commands/results, residual risks, handoff update. Add reusable scripts only after testing them; record reproducible failures and fixes in references/known-failures.md.
