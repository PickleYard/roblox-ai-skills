# Provisional balance configuration
All numbers illustrative; tune after playtesting, not contractual. Centralize in config, never hard-code across services.
- Hollow Crescent: 25 Malith, 8s cooldown, mastery requirement 5 (reconcile with first-clear usability).
- Example forge preview: Iron damage 10/affinity 0; Steel 16/2; Emberite 22/8; Shadowsteel 28/16; Astral Ore 38/25. Damage = round(base × family multiplier × (0.75 + quality/100)); katana .9, longsword 1.15, greatsword 1.6. Infusion adds 8 affinity per tier (0–3). Grade S≥95, A≥80, B≥60, else C. Prototype only; verify economy and damage curves.
- Example statbook: six attributes start at 5, 12 demo points; HP=100+15×Vitality; stamina=60+8×Endurance; Malith=40+10×Capacity; damage bonus=2%×Strength; cooldown reduction capped at 30% (demo uses Control directly). Production needs diminishing returns and consistent baseline definitions.
- Sample quest XP/gold: forge 150/100; wolves 250/180; mine 300/250; boss 750/500. Simulate reward/sink loops before release.
- Example enemy attack: wind-up 0–0.7s, parry window around 0.7s, attack/recovery through 1.6s. Exact active frames and latency handling TBD.
- Rarity probabilities, XP curve, material quantities, prices and drop rates TBD. No fabricated production odds.
