---
name: pob-headless-calc
description: "PoB (PoE2) can be run headless to compare supports/gear for this build with exact numbers"
metadata:
  type: reference
---

PoB PoE2 can be run without its UI to compare support or gear combinations; on 2026-12-22 it reproduced the 22des.xml snapshot exactly (Poison DPS 962.93).

- Copy the install (`%APPDATA%\Path of Building Community (PoE2)`: Classes, Data, Modules, lua, Launch.lua, DLLs, manifest.xml, TreeData *.lua/*.json) to the scratchpad WITHOUT `installed.cfg`; never run it in the real install folder.
- Load the copied `lua51.dll` with Python ctypes, stub the SimpleGraphic functions (like PoB's HeadlessWrapper.lua), stub `CheckForUpdate`, then `main:SetMode("BUILD", false, name, xml)` and read `build.calcsTab.mainOutput`.
- Change supports through `build.skillsTab.socketGroupList[i].gemList` + `ProcessSocketGroup`, set `build.mainSocketGroup`, `buildFlag = true`, then run `OnFrame`.
- Support tiers and required skill types: `Data/Gems.lua` and `Data/Skills/sup_*.lua`. Each support needs +5 of its attribute, so Str is the tight one for this build.

Related: [[dagger-upgrade-search]]

**Checked against in-game tooltips 2026-12-23 (level 44):** Dagger Stab matches within 1% per hit. Viper Strike and Viper's Bite hits are 14% / 12% higher in game than in PoB, while poison per second as a share of the hit (1.426) and poison duration (4.68s) match exactly. Cause unproven (see the 2026-12-24 check below).

**Checked again 2026-12-24 (level 49, Deadly Poison II):** Viper Strike physical ranges, poison duration and average hit now match PoB within about 0.5%; Viper's Bite within about 1%. The user read the in-game Deadly Poison I text the same day: 25% less Damage with Hits, same as PoB, so the 15% theory is refuted and Deadly Poison II stays the better one. The cause of the old 12–14% gap is unknown; it is gone with the current setup, so do not add 14% to PoB figures any more.

**2026-12-26, PoB 0.28.1:** old (0.27.0) and new engines give identical Viper Strike, Dagger Stab and EHP numbers for this build. Coins are still not imported (slots empty), so add both by hand. Tree data is now 1.0.1 and Cobra Lash has the 1.0.1 text. When searching for the best nodes, use the real node graph (`n.linked`): `n.path` gives only one shortest path and missed a better 5-point route. Exclude `isFreeAllocate` / quest reward nodes.

**Pitfall (2026-12-27):** do not name a Lua global `cfg` in the headless scripts; it breaks CalcOffence and the output silently stays stale. Prefix helper globals with Z and check `mainObject.promptMsg`.
