---
name: prospero-coin-search
description: "Prospero's Coin trade search 2026-12-24 (level 44, max 1 ex): coin for slot 2 bought (user confirmed); Temper Weapon coin found as mapping alternative"
metadata:
  type: project
---

Searched 2026-12-24 for coin slot 2 (replacing Refracted Infusion), user budget max 1 ex, Instant Buyout.

- Recommended: 19% Critical Damage Bonus + "+1 of your Poisons", PoB Poison DPS +19% boss / +22% normal. Boss alternative: 22% Damage with Hits vs Rare and Unique + +1 Poison, +21% / +16%.
- Possible later replacement for Back Stab: 24% Magnitude of Ailments (also 1 ex). Both coins: about +34-37% poison, but boss hit DPS -42%.
- +1 Poison together with Magnitude of Ailments on one coin costs 8+ Divine, so do not search for it on a small budget.

- **Same day, searched per currency (better than the 1 ex picks):** 2 Regal buys 18% Global Physical Damage + "+1 of your Poisons", PoB +19% boss / +22% normal, same as the 1 ex coin. 1 Regal buys 18% Magnitude of Ailments, +14%.
- Stash read 2026-12-24 (icons matched to the trade site's currency list; Greater/Perfect tiers share the same icon, so tier unconfirmed): 7 Exalted, 6 Alchemy, 12 Regal, 1 Chaos, 2 Vaal, 30 Transmutation, 74 Augmentation, 7 Artificer's.
- The trade price filter takes one currency at a time (`price: {option: 'regal', max: 12}`), so loop over the currencies the user owns.

- **BOUGHT 2026-12-24** (user: "sudah kubeli", right after the 2 Regal pick was recommended; which listing not stated explicitly).
- User found Temper Weapon coin: 15% Blind Effect + Empowered Attacks deal 56% increased Damage, Corrupted. Versus Back Stab it needs about 30% empowered uptime to match on poison. PoB does not count this build's empower sources (Viper Strike ambush = next 4 melee attacks, Whispers of the Damned), so model it as Attack Damage x uptime. Keep Back Stab for bosses; Temper is for mapping. Similar coins sell for 1 Regal to 1 ex.

**How to apply:** both slots are done, do not search again unless asked. Trade API: type "Prospero's Coin" (accessory); mod hashes are in PoB `Data/ModAssassinCoin.lua`. Related: [[poe2-trade-site-access]], [[pob-headless-calc]]

**Round 2, 2026-12-27 (level 58), DONE, 1 ex pick bought and equipped (user confirmed):** keep slot 2 (+1 Poison); replace Back Stab in slot 1. None of the user's 8 stash coins is worth swapping in (best on poison: Motoric Implants +2%, hit -10%).
- Bought: 23% Magnitude of Ailments + 10% damage per connected Red Support, 1 Exalted: poison +14%, boss hit -12%.
- Defensive alternative: 24% Magnitude of Ailments + 15% Block, 1 Chaos: poison +10%, EHP +18% (block without a shield not verified in game).
- Mag of Ailments + skill quality/level costs 24+ Chaos. A 27% phys + +1 Poison coin (1 Chaos) adds only +2%.
- Temper Weapon is now obsolete: even at 100% empowered it gives less poison than the new coin.
