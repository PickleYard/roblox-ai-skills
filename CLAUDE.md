# CURSEBOUND — project memory
Original anime dark-fantasy Roblox action RPG. Read `docs/GAME_DESIGN.md`, `docs/ROADMAP.md`, `docs/SESSION_HANDOFF.md` and relevant skill before work. Treat all design names and balance values as provisional until approved. Core pillars: Mastery, Creation, Adversity, Discovery.
- Start with infrastructure, then one playable combat arena. Never build the full world at once.
- Local Rojo source is authoritative for code; document ownership of Studio-authored assets separately. Never silently overwrite existing work.
- Server owns damage, rewards, items, currency, quest progress and cooldowns. Validate requests and rate-limit. Keep secrets outside source and chat.
- Centralize config and network contracts; isolate pure rules for tests. Require build, tests, lint, format checks and relevant Studio playtests.
- Use the [CurseBound skill index](CURSEBOUND.md#skills-by-discipline) to find related skills under `skills/<discipline>/<skill>/`. Read the CurseBound design skill and relevant project docs before applying the paired reusable Roblox skill. Load references as needed. Record reproducible fixes and regression tests, not guesses.
- For visual design, start with the [visual reference guide](assets/references/REFERENCE_BRIEFS.md). Open the relevant board when image inputs are available and use its written notes in text-only sessions. Name the board and design cues in the handoff.
- Ask approval for paid services, uploads, public publishing, destructive operations and system-wide installs. Never fabricate tests or integrations.
- Update session handoff, decisions, issues and asset register after milestones. Use original/licensed assets only.
