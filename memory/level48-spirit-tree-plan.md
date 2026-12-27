---
name: level48-spirit-tree-plan
description: "2026-12-24, level 48: chose Withering Presence level 10 for 30 Spirit; Leeching Toxins and level-49 supports done; The Vile Knight is ignored"
metadata:
  type: project
---

Decided 2026-12-24 at level 48; full plan is in `upgrade.md`, section "Rencana level 48".

- DONE: Withering Presence level 10 (needs 65 Int, has 75) replaced Ethereal Knives; confirmed in the 12:46 import (`24des.xml`).
- DONE: Leeching Toxins, confirmed in the 14:51 import (refunded Killer Instinct + one Skill Speed; 59 points used, 0 spare). PoB with 3 Withered: 5,889 boss / 4,630 normal.
- DONE (15:34 import, level 49): Poison Damage node, Viper Strike quality 15%, supports Deadly Poison II + Brutality II + Concentrated Area on Viper Strike and Viper's Bite, Cooldown Recovery I on Shroud, empty socket on Victory Touch. PoB with 3 Withered: 7,448 boss / 5,837 normal. Recorded in both files.
- DONE (16:26 import, level 50): Shroud Cooldown Recovery II + Efficiency II, Whispers Magnified Area II + Prolonged Duration II, Critical Damage node 44223. PoB with 3 Withered: 7,758 boss / 6,094 normal. Recorded in both files.
- DONE (19:36 import, level 51): amulet Tempest Clasp (quest reward, +1 Melee) replaced Armageddon Pendant, one Int and one Str attribute node switched to Dex, Viper Strike and Viper's Bite level 12, Critical Damage 20024. PoB with 3 Withered: 10,387 boss / 8,303 normal, EHP 3,338. Recorded in both files.
- Attribute margins are thin: Str 44/40, Dex 78/74 (Herald of Plague), Int 70/65 (Withering Presence).
- Only one more Int node can still be moved; a new offhand needs 12+ Dex, a new helmet 12+ Int. Viper Strike gem level 13 needs character level 52.
- Next: Viper Strike quality 20%, fire resistance rune in Victory Touch (still empty, fire 34%), levels 52-53 = Physical Damage 31286 then 1599 (+7% total). Fallback if clear feels narrow: Swift Affliction II instead of Concentrated Area (-5%).
- Checked and rejected: Demon Knot (Ruby Ring), Woe Apparatus (Lead Trap).
- User said to ignore The Vile Knight ("iseng aja, gratis" from Imprisoned Seer). Calculate with Skull Visage only and do not suggest it as a boss swap.

**How to apply:** any helmet or main-hand swap must keep Int at 65 or more. In headless PoB scripts, set `enemyIsBoss="Pinnacle"` explicitly (nil drops the vs-Unique bonuses), run boss and normal in separate processes, and never define globals named `cfg` or `run` (they break PoB silently). Related: [[pob-headless-calc]], [[armour-ring-search]]
