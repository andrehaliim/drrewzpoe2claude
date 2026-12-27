---
name: level53-tree-plan
description: "2026-12-26, level 53 (26des.xml): DONE, 6 points taken (3 Physical Damage, Shatter Palm, Staggering Palm, Attack Damage); poison 15,122 boss / 12,234 normal; user is in act 4 (penalty -30, fire 34%); both notes updated"
metadata:
  type: project
---

DONE 2026-12-26: all 6 nodes confirmed in the 00:08 import (`26des.xml`); gear and gems unchanged from `25des.xml`.

- Order: 31286, 1599, 35173 (Physical Damage), 41811 Shatter Palm, 39881 Staggering Palm, 12925 Attack Damage. The branch starts at Strength node 33463. Go through 35173, not the two Stun Buildup nodes (16140, 16013).
- PoB, enemy level 55, 3 Withered, both coins: boss 11,702 -> 15,122, normal 9,272 -> 12,234. EHP unchanged (3,052 boss).
- Next points: Attack Area Damage 47009 / 37250, Faster Poison 58915 / 40462 (about +2.5% each).
- Viper Strike is gem 13, quality 20%. Gem 14 needs character level 58.
- Victory Touch socket is still empty; fire resistance still 34%.
- Attributes after three quest tattoos: Str 49/40, Dex 83/74, Int 75/65.
- Resistance penalty is -30 (act 4), confirmed by the user in game (fire 34%). PoB guesses the act from points spent and had set -40 on import; the user fixed and re-saved `26des.xml` (00:10:23).
- Act 5 (-40): fire 24, cold 74, lightning 66, EHP 2,833.
- character.md and upgrade.md updated 2026-12-26 from this save.

**How to apply:** after every import, check `resistancePenalty` before comparing EHP. Related: [[level48-spirit-tree-plan]], [[pob-headless-calc]]
