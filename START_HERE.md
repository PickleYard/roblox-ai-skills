# Start CurseBound in Claude Code

Open Claude Code in the local checkout of the `CurseBound-Project` branch and send:

> Read START_HERE.md and follow it for Milestone 0. Begin with the read-only readiness check and report what you can verify on this machine.

## Project context

Act as lead game director and technical architect for **CurseBound: The Forsaken Heir**, an original stylized dark-fantasy Roblox action RPG. Start with [project instructions](CLAUDE.md), the [session handoff](docs/SESSION_HANDOFF.md), [roadmap](docs/ROADMAP.md), [technical design](docs/TECHNICAL_DESIGN.md), and [decisions](docs/DECISIONS.md). Read [game design](docs/GAME_DESIGN.md) for the planned loop and [workflow](docs/WORKFLOW.md) for the approach adapted from the tutorial.

Use the [skill index](CURSEBOUND.md#skills-by-discipline) to find the relevant CurseBound design skill and reusable Roblox skill. For Milestone 0, read [game director](skills/game-design/game-director/SKILL.md), [Roblox engineer](skills/engineering/roblox-engineer/SKILL.md), [security engineer](skills/engineering/security-engineer/SKILL.md), and [QA engineer](skills/engineering/qa-engineer/SKILL.md) directly from the checkout. This works during preflight before any optional Claude Code skill installation. Look at supporting references as needed.

## Milestone 0 only

1. **Inspect the starting point.** Verify Git branch, working-tree status, existing files, operating system, and available tool versions. Check Roblox Studio, its official MCP connection, Rojo, a compatible Luau test runner, Selene, and StyLua. Record Blender and Python availability for later asset work. Check whether Claude can see the intended Studio session. Report missing tools, compatibility issues, and any setup that requires user action.
2. **Establish a minimal local baseline.** Use the technical design to propose a small Rojo source tree and test setup. With permission for any required installs, scaffold it without overwriting existing project files. Use a dedicated local test place and let versioned source own synced scripts. Keep configuration and pure game rules testable outside Studio. Use only local placeholders at this milestone.
3. **Verify before gameplay.** Run the four gates from the tutorial workflow: Rojo build, automated tests, lint, and format check. With the test place open, verify the expected hierarchy appears through Rojo sync and confirm MCP can inspect the intended place. Record the exact commands, results, and what you observed. If Studio or its connection is unavailable, continue independent local checks and mark sync or MCP verification as blocked.
4. **Record and stop.** Update the [session handoff](docs/SESSION_HANDOFF.md) with changed files, commands, and results using PASS, FAIL, BLOCKED, or NOT TESTED. Record new decisions or reproducible issues in the matching logs. Summarize remaining blockers and propose the smallest Milestone 1 combat-arena task. Keep this session within Milestone 0.

Ask before installing system-wide tools, spending money, uploading assets, publishing a place, or pushing Git changes. Keep credentials outside the vault. Verify current tools and licensing before relying on a provider mentioned in the tutorial.

## When design and asset work begins

Read the [art bible](docs/ART_BIBLE.md) and the relevant board in the [visual reference guide](assets/references/REFERENCE_BRIEFS.md). Open the PNG if image input is available and use the written notes for text-only work. Record the board and design cues used. Treat illustrated tiers, measurements, names, and combat values as concept annotations. Resolve scope and gameplay values against the written project docs and decisions.

Use the workflow suited to each discipline. Check map routes in graybox against movement rules, derive UI previews and implementation from one specification, review Blender models and animation contact sheets before Studio verification, and check VFX at multiple points in playback. Use licensed assets and document reproducible fixes in the relevant skill references.

For the opening experience, read [story and first quests](docs/STORY.md) and [lore](docs/LORE.md). The story outline awaits creator direction. Keep NPC names, dialogue, and final quest order open until those decisions are recorded.
