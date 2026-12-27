# Drrewz — snapshot karakter

Snapshot sementara dari Path of Building (PoE2). Angka di sini statis dan akan usang begitu karakter naik level atau ganti gear.

## Profil

| | |
|---|---|
| Nama | Drrewz |
| Class | Shadow |
| Ascendancy | Assassin (API: `Shadow1`) |
| Level | 58 |
| League | Conquerors of Wraeclast |
| Experience | 126.475.161 (import 17:17) |
| Versi game (API) | 1.0.1 |
| Waktu snapshot | 27 Desember 2026, 18:24 (setelah 5 gear baru, socket ke-4 Viper Strike, 5 passive point, Body Rune di gloves, quality Maelström Etcher 20%, dan Viper's Bite level 13). Coin Integrated Efficiency dan socket ke-4 Viper's Bite (Heavy Swing) dipasang setelah import ini, dari keterangan user |

## Offense

Dihitung dengan **Viper Strike** (gem level 13, quality 20%) sebagai skill utama + Deadly Poison II + Brutality II + Concentrated Area + Heavy Swing, dengan dua coin terpasang: Integrated Efficiency dan Overwhelming Toxicity. Level musuh 60, tanpa Withered. Snapshot sebelumnya memakai level musuh 55.

| Stat | Pinnacle boss | Musuh biasa |
|---|---|---|
| Hit DPS (TotalDPS) | 5.359,22 | 5.184,28 |
| Poison DPS | 34.739,14 | 26.717,71 |
| Poison damage per poison | 145.617,53 | 111.933,92 |
| Average damage per hit | 1.733,55 | 1.676,96 |
| Crit chance | 19,41% | 19,41% |
| Crit multiplier | 3,60x | 3,40x |
| Hit chance | 100% | 100% |

| Stat | Nilai |
|---|---|
| Attack speed | 1,55 /detik (turun dari 1,72 karena Heavy Swing) |
| Durasi poison | 4,06 detik (turun karena dua node Faster Poison) |
| Accuracy main hand / off hand | 1.481 / 1.429 |
| Mana cost | 24 per serangan |

### Dengan Withering Presence

Tabel di atas belum menghitung Withered. Withering Presence sudah aktif, dan tiap stack Withered menambah 5% damage over time yang diterima musuh. Hit DPS tidak berubah. Jumlah 3–4 stack adalah perkiraan, dengan pengandaian satu stack per pulse.

| Stack Withered | Poison DPS, Pinnacle boss | Poison DPS, musuh biasa |
|---|---|---|
| 0 | 34.739 | 26.718 |
| 3 | **39.950** (+15%) | **30.725** (+15%) |
| 4 | 41.687 (+20%) | 32.061 (+20%) |

### Hasil paket 27 Desember 2026

Dengan 3 stack Withered, level musuh 60, resistance penalty -50%. "Sebelum" adalah import 27 Desember 2026, 17:18 (level 58, gear lama).

| Stat | Boss, sebelum | Boss, sesudah | Musuh biasa, sebelum | Musuh biasa, sesudah |
|---|---|---|---|---|
| Poison DPS | 15.213 | 39.950 (+163%) | 12.234 | 30.725 (+151%) |
| Hit DPS Viper Strike | 2.557 | 5.359 (+110%) | 2.602 | 5.184 (+99%) |
| Hit DPS Dagger Stab | 8.252 | 14.261 (+73%) | 7.689 | 12.436 (+62%) |
| Total EHP | 2.789 | 5.470 (+96%) | 3.486 | 5.748 (+65%) |

### Skill lain

Angka dari PoB, dengan 3 stack Withered. Poison dari Virulent Burst dan serpent adalah total damage satu poison, bukan DPS.

| Bagian | Pinnacle boss | Musuh biasa |
|---|---|---|
| Dagger Stab, Hit DPS | 14.261 | 12.436 |
| Blade of Night, Hit DPS | 3.472 | 3.434 |
| Shadow Extraction, Hit DPS | 2.495 | 2.339 |
| Virulent Burst, damage satu poison | 41.243 | 31.712 |
| Viper's Bite, Hit DPS | 6.700 | 6.171 |
| Serpent Viper's Bite, damage satu poison | 143.992 | 113.097 |

- Radius Virulent Burst 1,1 meter dan serpent 1,4 meter. Tanpa Concentrated Area 1,6 dan 2,0 meter.
- Cooldown Shroud 5,8 detik, mana cost 39.
- Whispers of the Damned: radius 7,2 meter, durasi 9,7 detik, mana cost 74.
- Cobra Lash dengan Multishot II: 3 proyektil, mana cost 15, 2,38 attack per detik (tanpa Multishot II: 1 proyektil, 2,97 attack per detik). Ethereal Knives: mana cost 14, 1,78 attack per detik.
- Tugas kedua skill ini menyebarkan poison dan menancapkan Impale, jadi DPS-nya bukan patokan. Angka dari game ada di "Tooltip Cobra Lash dan Ethereal Knives", dan batasan PoB ada di bagian Catatan.

### Dengan The Vile Knight (tidak dipakai, hanya perbandingan)

Dihitung dari import level 48 (12:46), sebelum tree dan support diubah. Melawan Pinnacle boss level 48. Bonus damage-nya naik 4% per detik selama boss ada di dalam Presence, maksimal 200% (50 detik). Dasar pembandingnya Skull Visage.

| Lama boss di dalam Presence | Hit DPS | Poison DPS | Dibanding Skull Visage |
|---|---|---|---|
| 0 detik | 1.089 | 3.926 | +1% |
| 10 detik | 1.233 | 4.360 | +12% |
| 20 detik | 1.382 | 4.797 | +24% |
| 30 detik | 1.531 | 5.232 | +35% |
| 50 detik | 1.836 | 6.102 | +57% |

### Dicocokkan dengan tooltip di game (24 Desember 2026, level 49)

Diambil sebelum Dread Band, Tempest Clasp, Viper Strike level 12 dan 13, quality 20%, dan 6 passive point terakhir, jadi angka tooltip sekarang lebih tinggi. Susunan support sama dengan sekarang: Deadly Poison II, Brutality II, Concentrated Area. Quality waktu itu 15%.

| Viper Strike | Di game | PoB |
|---|---|---|
| Average damage per hit | 476,57 | — |
| Physical main hand | 224–540 | 223–538 |
| Physical off hand | 188–431 | 187–429 |
| Poison per detik main hand | 406–980 | — |
| Poison per detik off hand | 341–782 | — |
| Durasi poison | 4,44 detik | 4,45 detik |
| Attack time | 0,58 detik | 0,58 detik |

- **Tooltip cocok dengan PoB, selisihnya sekitar 0,5%.** Angka Poison DPS dari PoB bisa dipakai langsung, tanpa ditambah 14% seperti dulu.
- Kapasitas support di game waktu itu: Str 8/14, Dex 7/14, Int 8/11. Ketiga attribute sudah berubah sejak itu dan kapasitasnya belum dicek lagi.

### Tooltip Cobra Lash dan Ethereal Knives (24 Desember 2026, level 50)

Diambil setelah Multishot II dipasang di Cobra Lash, sebelum Tempest Clasp dipasang.

| Stat | Cobra Lash | Ethereal Knives (Standard) |
|---|---|---|
| Damage per second | 974,99 | 408,21 |
| Average damage per hit | 409,66 | 229,33 |
| Physical main hand | 182–448 | 102–251 |
| Physical off hand | 147–359 | 82–201 |
| Attack time | 0,42 detik | 0,56 detik |
| Attacks per second | 2,38 | 1,78 |
| Proyektil | 3 | 14 |
| Chain | 2, ditambah 5 setelah kena musuh yang ter-poison | — |
| Impale per hit | — | 2 (main hand dan off hand) |

- Critical Hit chance 15% dan 16%, Critical Damage Bonus +215% dan +216% (main hand dan off hand) di kedua skill.
- Chance to hit 100% di 2 dan 5 meter, 93% (main hand) dan 92% (off hand) di 9 meter.
- **Teks Cobra Lash di game sudah versi 1.0.1:** poison non-Necrotic dari target yang ter-poison disebarkan ke tiap target berikutnya yang kena.
- **Ethereal Knives mode Stealth:** juga 14 proyektil dan 2 Impale per hit (terbaca di main hand), projectile speed +35%. Pisaunya tidak memberi hit atau damage, hanya Spectral Impale.
- Attack speed kedua skill cocok dengan PoB.

### Tooltip lama (23 Desember 2026, level 44, Deadly Poison I)

Diambil sebelum coin +1 Poison dipasang.

| Stat | Di game | PoB |
|---|---|---|
| Dagger Stab, DPS | 3.655,81 | 3.542 (musuh biasa) |
| Dagger Stab, attacks per second | 3,04 | 3,05 |
| Viper Strike, average damage per hit | 401,29 | — |
| Viper Strike, physical main hand | 196–471 | 172–413 |
| Viper Strike, physical off hand | 164–376 | 144–330 |
| Viper Strike, poison per detik main hand | 279–672 | 245–589 |
| Viper Strike, poison per detik off hand | 234–536 | 205–471 |
| Viper Strike, durasi poison | 4,68 detik | 4,68 detik |
| Viper's Bite, average damage per hit | 636,23 | — |
| Viper's Bite, physical main hand | 272–655 | 242–583 |

- Dagger Stab cocok. Hit Viper Strike di game 14% lebih tinggi dari PoB, dan hit Viper's Bite sekitar 12% lebih tinggi.
- Poison per detik dibanding damage hit sama persis (1,426×), jadi waktu itu Poison DPS Viper Strike yang sebenarnya diperkirakan 14% di atas PoB: 4.210 melawan boss dan 3.330 melawan musuh biasa (level 44 dengan coin +1 Poison).
- Selisih 14% ini sudah tidak ada di tooltip level 49. Penyebabnya tidak diketahui. Dugaan bahwa Deadly Poison I hanya memberi 15% less Damage with Hits ternyata salah: teks gem di game menyebut 25%, sama dengan PoB (dicek 24 Desember 2026).

## Defense

Dihitung dengan musuh level 60, Pinnacle boss, dan resistance penalty -50%. Dengan penalty endgame -60%, Total EHP 5.170 (musuh biasa: 5.420).

| Stat | Nilai |
|---|---|
| Life | 1.694 |
| Life regen | 14,2 /detik |
| Mana | 689 |
| Mana regen | 37,2 /detik |
| Spirit | 60 (terpakai semua: Herald of Plague 30, Withering Presence 30) |
| Evasion | 2.257 |
| Evade chance | 36% |
| Deflection rating | 474 |
| Deflect chance | 9% |
| Armour | 0 |
| Runic Ward | 0 |
| Energy Shield | 81 |
| Total EHP | 5.470 (musuh biasa: 5.748) |
| Movement speed modifier | 1,25 |

### Resistance

| Elemen | Sekarang (penalty -50%) | Endgame (penalty -60%) |
|---|---|---|
| Fire | 75% (80% sebelum batas maksimal) | 70% |
| Cold | 75% (77%) | 67% |
| Lightning | 75% (86%) | 75% (76%) |
| Chaos | 0% | 0% |

Penalty -50% disimpulkan dari panel karakter di game, 27 Desember 2026 (28/64/56/0 sebelum gear diganti). Di PoB penalty ini diberi label "Act 6".

### Maximum hit taken

| Tipe | Nilai |
|---|---|
| Physical | 1.775 |
| Fire | 6.339 |
| Cold | 6.339 |
| Lightning | 6.339 |
| Chaos | 1.735 |

### Dengan The Vile Knight (tidak dipakai, hanya perbandingan)

Dihitung dari import level 48 (12:46).

| Stat | Skull Visage | The Vile Knight |
|---|---|---|
| Total EHP | 3.334 | 2.821 (-15%) |
| Fire resistance | 58% | 19% |
| Maximum fire hit | 2.782 | 1.442 |
| Mana | 509 | 380 |
| Mana regen | 27,5 /detik | 20,5 /detik |
| Life regen | 0 | 12,2 /detik |
| Runic Ward | 41 | 0 |
| Intelligence | 75 | 58 (Withering Presence butuh 65, jadi mati) |

## Attribute

| Attribute | Nilai | Requirement |
|---|---|---|
| Strength | 53 | 50 (support Heavy Swing di Viper Strike dan Viper's Bite) |
| Dexterity | 103 | 82 (Herald of Plague) |
| Intelligence | 87 | 65 (Withering Presence) |

Sisanya 3 Strength, 21 Dexterity, dan 22 Intelligence. Hitung ulang sebelum mengganti gear yang memberi attribute (Loath Etcher, Briskwrap, Maelström Etcher, Hypnotic Halo, Ghoul Bond, Tempest Clasp) atau menaikkan level Herald of Plague dan Withering Presence.

## Equipment

### Weapon — Maelström Etcher (Charged Dirk, Rare, ilvl 65)

- Dibeli 27 Desember 2026 seharga 2 Chaos
- Dagger, quality +20% (dari 7%, 27 Desember 2026)
- Physical damage 67–206, lightning damage 3–21, crit 18,75%, 1,70 APS
- Requirement: level 58, Dex 66, Int 47
- Implicit: Impales inflicted with this Weapon are Electrified
- 97% increased Physical Damage
- Adds 17 to 31 Physical Damage
- +52 to Accuracy Rating
- +1 to Level of all Melee Skills
- +17 to Intelligence
- 25% increased Critical Hit Chance
- Rune: 18% increased Physical Damage
- Rune (Bonded): 20% increased effect of Fully Broken Armour

### Offhand — Loath Etcher (Parrying Dagger, Rare, ilvl 67)

- Dibeli 27 Desember 2026 seharga 1 Chaos
- Dagger, quality +20%
- Physical damage 84–182, lightning damage 1–13, crit 15,00%, 1,80 APS
- Requirement: level 54, Dex 49, Int 35
- 72% increased Physical Damage
- Adds 23 to 31 Physical Damage
- Adds 1 to 13 Lightning Damage
- +28 to Dexterity
- 20% reduced Attribute Requirements
- Causes 36% increased Stun Buildup
- Rune: 18% increased Physical Damage
- Rune (Bonded): 20% increased effect of Fully Broken Armour

### Weapon swap — Havoc Material (Snare Trap, Rare, ilvl 53)

- Trap, memberi skill Shrapnel Trap
- Physical damage 50–84, lightning damage 2–37, crit 10,00%, 1,70 APS
- Implicit: Snares targets Hit
- 78% increased Physical Damage
- Adds 2 to 37 Lightning Damage
- +22 to Accuracy Rating
- 20% reduced Attribute Requirements

### Helmet — Hypnotic Halo (Velvet Cap, Rare, ilvl 71)

- Dibeli 27 Desember 2026 seharga 5 Exalted
- Evasion 248, quality 0%
- Requirement: level 56, Dex 77
- +234 to Accuracy Rating
- +164 to maximum Life
- +29 to Intelligence
- +26% to Fire Resistance
- +38% to Lightning Resistance
- Satu prefix masih kosong
- Rune (Glacial Rune): +14% to Cold Resistance
- Rune (Bonded): +20 to maximum Life
- Rune (Bonded): +20 to maximum Mana

### Boots — Plague Slippers (Velour Shoes, Rare, ilvl 54)

- Dibeli 27 Desember 2026 seharga 10 Exalted
- Evasion 121, Energy Shield 38, quality 0%
- Requirement: level 54, Dex 40, Int 40
- 25% increased Movement Speed
- 19% increased Evasion and Energy Shield
- +88 to maximum Life
- 14.2 Life Regeneration per second
- +21% to Fire Resistance
- +14% to Cold Resistance
- Rune (Desert Rune): +14% to Fire Resistance
- Rune (Bonded): +20 to maximum Life
- Rune (Bonded): +20 to maximum Mana

### Belt — Ghoul Bond (Utility Belt, Rare, ilvl 82)

- Dibeli 27 Desember 2026 seharga 1 Chaos
- Requirement: level 55
- Implicit: Has 1 Charm Slot
- Implicit: 20% of Flask Recovery applied Instantly
- +164 to maximum Life
- +108 to maximum Mana
- 17% increased Flask Mana Recovery rate
- +29% to Fire Resistance
- +17% to Cold Resistance
- +21 to Strength

### Tidak dipakai — Havoc Slicer (Bloodletting Dagger, Rare, ilvl 44, Corrupted)

- Diganti Maelström Etcher, terlihat di import 27 Desember 2026
- Dagger, quality +20%
- Physical damage 45–115, lightning damage 1–10, crit 15,00%, 1,70 APS
- Requirement: level 39, Dex 46, Int 33
- Implicit: Ambushing Hits with this Weapon inflict Corrupted Blood on Hit equal to 26% of Damage dealt
- 99% increased Physical Damage
- Adds 6 to 14 Physical Damage
- +17 to Accuracy Rating
- +10% to Critical Damage Bonus
- +2 to Level of all Melee Skills
- +17 to Intelligence
- Rune: Adds 1 to 10 Lightning Damage
- Rune (Bonded): 30% increased Magnitude of Shock you inflict

### Tidak dipakai — Corpse Edge (Obsidian Dagger, Rare, ilvl 34, Corrupted)

- Diganti Loath Etcher, terlihat di import 27 Desember 2026
- Dagger, quality 0%
- Physical damage 33–85, cold damage 12–17, crit 16,00%, 1,80 APS
- Requirement: level 33, Dex 39, Int 29
- Implicit: Ambushing Hits with this weapon inflict Bleeding
- 70% increased Physical Damage
- Adds 8 to 17 Physical Damage
- Adds 12 to 17 Cold Damage
- +11% to Critical Damage Bonus
- +16 to Dexterity
- Gain 7 Life per enemy killed
- Rune (Lesser Iron Rune): 14% increased Physical Damage
- Rune (Bonded): 20% increased effect of Fully Broken Armour

### Tidak dipakai — Skull Visage (Runeforged Cowled Helm, Rare, ilvl 39)

- Diganti Hypnotic Halo, terlihat di import 27 Desember 2026
- Armour 164, Evasion 143, Runic Ward 41
- Requirement: level 30, Str 22, Dex 22
- +63 to Armour
- +54 to Evasion Rating
- 15% increased Armour and Evasion
- +95 to maximum Mana
- 11% increased Rarity of Items found
- +17 to Intelligence
- +25% to Fire Resistance
- Rune (Desert Rune): +14% to Fire Resistance
- Rune (Bonded): +20 to maximum Life
- Rune (Bonded): +20 to maximum Mana

### Tidak dipakai — Glyph Urge (Pelt Leggings, Rare, ilvl 34)

- Diganti Plague Slippers, terlihat di import 27 Desember 2026
- Armour 111, Energy Shield 39
- Requirement: level 33, Str 26, Int 26
- 20% increased Movement Speed
- +10 to Armour
- +7 to maximum Energy Shield
- 34% increased Armour and Energy Shield
- +18% to Cold Resistance
- +18% to Lightning Resistance
- +91 to Stun Threshold
- Rune (Glacial Rune): +14% to Cold Resistance
- Rune (Bonded): +20 to maximum Life
- Rune (Bonded): +20 to maximum Mana

### Tidak dipakai — Onslaught Twine (Plate Belt, Rare, ilvl 38)

- Diganti Ghoul Bond, terlihat di import 27 Desember 2026
- Requirement: level 26
- Implicit: +177 to Armour
- Implicit: Has 2 Charm Slots
- +122 to Armour
- +31 to maximum Life
- +17 to Strength
- +56 to Stun Threshold
- 20% increased Charm Charges gained
- Flasks gain 0.32 charges per Second

### Tidak dipakai — Sorrow Instrument (Conduit Trap, Rare, ilvl 38)

- Diganti Havoc Material, terlihat di import 27 Desember 2026
- Trap, memberi skill Shrapnel Trap dan Conduit
- Physical damage 22–66, cold damage 18–23, lightning damage 5–14, crit 10,00%, 1,75 APS
- Requirement: level 38, Dex 31, Int 31
- 49% increased Physical Damage
- Adds 18 to 23 Cold Damage
- +58 to Accuracy Rating
- Leeches 5,55% of Physical Damage as Mana
- 20% reduced Attribute Requirements
- 15% increased Light Radius

### Tidak dipakai — The Vile Knight (Shielded Helm, Unique)

- Hadiah gratis dari Imprisoned Seer, diambil 24 Desember 2026. Mod dicatat dari screenshot sebelum diambil.
- Diambil karena gratis dan tidak dipakai (keputusan 24 Desember 2026). Helmet yang dipakai tetap Skull Visage.
- Armour 193, Evasion 173, tidak ada socket yang terlihat di screenshot
- Requirement: level 33, Str 27, Dex 27
- 99% increased Armour and Evasion
- +85 to Accuracy Rating
- 12.2 Life Regeneration per second
- Deal 4% increased Damage with Hits to Rare or Unique Enemies for each second they've ever been in your Presence, up to a maximum of 200%

### Tidak dipakai — Demon Knot (Ruby Ring, Rare)

- Ditemukan 24 Desember 2026. Quality (Fire Modifiers) +10%, requirement level 19
- Implicit: +31% to Fire Resistance
- Adds 2 to 3 Fire Damage to Attacks
- 16% increased Fire Damage
- +17% to Fire Resistance
- 3.9 Life Regeneration per second

### Tidak dipakai — Woe Apparatus (Lead Trap, Rare)

- Ditemukan 24 Desember 2026
- Physical damage 50–80, crit 10,00%, 1,50 APS
- Requirement: level 48, Dex 40, Int 40
- Memberi skill Shrapnel Trap, tanpa Conduit
- Implicit: Trap Rearm time is 4 seconds
- Implicit: Traps have 100% Surpassing Chance to Rearm
- Adds 10 to 19 Physical Damage
- 15% reduced Attribute Requirements
- +5 to Intelligence
- Leeches 6.47% of Physical Damage as Mana

### Tidak dipakai — Vortex Grasp (Gold Ring, Rare, ilvl 58)

- Dilepas 24 Desember 2026, diganti Dread Band
- Requirement: level 40
- Implicit: 11% increased Rarity of Items found
- Adds 4 to 7 Physical Damage to Attacks
- +70 to Evasion Rating
- +118 to maximum Life
- +13 to Strength
- +16% to Fire Resistance
- +24% to Cold Resistance

### Body Armour — Briskwrap (Rhoahide Coat, Unique, ilvl 81)

- Evasion 292, quality 1%
- Requirement: level 30, Dex 37
- 72% increased Evasion Rating
- +21 to Dexterity
- +27% to Cold Resistance
- Gain Deflection Rating equal to 21% of Evasion Rating
- Consume a Corpse in your Presence every 3 seconds
- 25% chance to gain a Frenzy Charge when you Consume a Corpse
- Gain 2 Life Flask Charges when you Consume a Corpse
- Gain 3 Mana Flask Charges when you Consume a Corpse
- Rune (Greater Body Rune): +75 to maximum Life
- Rune (Greater Storm Rune): +18% to Lightning Resistance
- Rune (Bonded): +40 to maximum Life
- Rune (Bonded): +40 to maximum Mana

### Gloves — Victory Touch (Spined Bracers, Rare, ilvl 58)

- Evasion 79, quality 0%
- Requirement: level 38, Dex 42
- Adds 6 to 9 Physical Damage to Attacks
- +235 to Accuracy Rating
- +63 to maximum Life
- +17% to Lightning Resistance
- +15% to Fire Resistance (baru, 27 Desember 2026)
- Gain 4 Mana per enemy killed (baru, 27 Desember 2026)
- Rune (Body Rune): +60 to maximum Life (menggantikan Desert Rune, 27 Desember 2026)
- Rune (Bonded): +20 to maximum Life
- Rune (Bonded): +20 to maximum Mana

### Amulet — Tempest Clasp (Pearlescent Amulet, Rare, ilvl 46)

- Hadiah misi, dipasang 24 Desember 2026, menggantikan Armageddon Pendant
- Requirement: level 36
- Implicit: +7% to all Elemental Resistances
- 21% increased Evasion Rating
- +87 to maximum Mana
- +1 to Level of all Melee Skills
- 15% increased Critical Hit Chance
- +8 to Dexterity (baru, 27 Desember 2026)
- Satu prefix masih kosong

### Tidak dipakai — Armageddon Pendant (Jade Amulet, Rare, ilvl 24)

- Dilepas 24 Desember 2026, diganti Tempest Clasp
- Requirement: level 9
- Implicit: +11 to Dexterity
- 12% increased Spell Damage
- +17 to maximum Mana
- +9 to Strength
- +10 to Dexterity
- +15% to Fire Resistance

### Ring 1 — Dread Band (Unset Ring, Rare, ilvl 77)

- Dibeli 24 Desember 2026 seharga 1 Exalted, menggantikan Vortex Grasp
- Requirement: level 48
- Implicit: Grants 1 additional Skill Slot (dipakai untuk Ethereal Knives, jadi slot itu hilang kalau ring dilepas)
- Adds 7 to 19 Physical Damage to Attacks
- +89 to Evasion Rating
- +114 to maximum Life
- +30% to Cold Resistance
- Gain 4 Mana per enemy killed
- +10% to Lightning Resistance (baru, 27 Desember 2026)

### Ring 2 — Mind Loop (Pearl Ring, Rare, ilvl 68)

- Requirement: level 43
- Implicit: 7% increased Cast Speed
- Adds 3 to 7 Physical Damage to Attacks
- +128 to maximum Life
- +25 to maximum Mana
- 8% increased Rarity of Items found
- +8% to all Elemental Resistances
- +28% to Lightning Resistance

### Prospero's Coin

| Slot | Coin | Mod |
|---|---|---|
| 1 | Integrated Efficiency (Corrupted), dibeli 27 Desember 2026 seharga 1 Exalted | 23% increased Magnitude of Ailments you inflict; Skills deal 10% increased Damage per Connected Red Support Gem |
| Cadangan | Back Stab (Magic, ilvl 22, Corrupted), dipakai sampai 27 Desember 2026 | 17% increased Attack Damage; Hits have 44% chance to ignore Enemy Monster Physical Damage Reduction |
| 2 | Overwhelming Toxicity (Corrupted, ilvl 73), dibeli 24 Desember 2026 | 18% increased Global Physical Damage; Targets can be affected by +1 of your Poisons at the same time; 20% less Poison Duration |
| Cadangan | Temper Weapon (Corrupted), ditemukan 24 Desember 2026 | 15% increased Blind Effect; Empowered Attacks deal 56% increased Damage |
| Cadangan | Refracted Infusion (ilvl 41, Corrupted) | 46% chance when collecting an Elemental Infusion to gain another different Elemental Infusion; Remnants can be collected from 21% further away |

Isi Overwhelming Toxicity cocok dengan respons API 27 Desember 2026, 18:23. Isi coin slot 1 diambil dari listing trade site, karena belum ada import setelah coin itu dipasang. Di catatan ini Overwhelming Toxicity juga disebut "coin +1 Poison".

### Flask

| Flask | Efek | Mod |
|---|---|---|
| Simmering Gargantuan Life Flask (Magic, ilvl 41, quality +16%) | Recover 824 Life dalam 5 detik, 10 dari 75 charge per pakai | 22% of Recovery applied Instantly |
| Fermented Transcendent Mana Flask (Magic, ilvl 49) | Recover 493 Mana dalam 3,5 detik, 10 dari 75 charge per pakai | 73% increased Mana Recovered; Removes 15% of Mana Recovered from Life when used (sekitar 74 life per pakai) |

### Charm

| Charm | Pemicu | Mod |
|---|---|---|
| Sunny Grounding Charm of the Medic (ilvl 38) | Saat terkena Shock, durasi 3 detik | Also grants 57 Guard; 22% chance to gain a charge when you kill an enemy |
| Dawnlit Thawing Charm (ilvl 47) | Saat terkena Freeze, durasi 3 detik | Also grants 107 Guard |
| Tidebound Stone Charm of the Mixologist (ilvl 37) | Saat terkena Stun, durasi 3 detik | Recover 80 Mana when Used; 22% reduced Charges per use |

Ghoul Bond hanya punya 1 charm slot. Dengan 1 slot dari quest, seharusnya hanya 2 charm yang aktif, padahal import masih mencatat 3. Belum dicek di game.

Mana flask diganti sejak snapshot 24 Desember 2026. Yang lama: Simmering Gargantuan Mana Flask of the Endless (185 Mana dalam 2 detik, 23% of Recovery applied Instantly, 45% increased Charges gained).

### Jewel

- Slaying Emerald (Magic): 13% increased Damage with Hits against Rare and Unique Enemies

## Skill

Level di tabel adalah level gem, belum termasuk +2 to Level of all Melee Skills (+1 dari Maelström Etcher, +1 dari Tempest Clasp). Jumlah socket diambil dari respons API.

| Skill | Level | Quality | Support | Socket kosong |
|---|---|---|---|---|
| Viper Strike (skill utama) | 13 (+2 = 15) | +20% | Deadly Poison II, Brutality II, Concentrated Area, Heavy Swing | 0 |
| Dagger Stab | 14 (+2 = 16) | 0% | Brutality II, Concentrated Area, Rapid Attacks I | 0 |
| Blade of Night | 11 (+2 = 13) | 0% | Rapid Attacks I, Brutality II | 0 |
| Viper's Bite | 13 (+2 = 15) | 0% | Deadly Poison II, Brutality II, Concentrated Area, Heavy Swing | 0 |
| Shadow Extraction | 11 (+2 = 13) | 0% | Concentrated Area, Brutality II | 0 |
| Shroud | 12 (+2 = 14) | 0% | Efficiency II, Conceal, Cooldown Recovery II | 0 |
| Whispers of the Damned | 12 | 0% | Magnified Area II, Prolonged Duration II, Tireless | 0 |
| Withering Presence | 10 | 0% | — | 2 (sengaja kosong, Spirit habis) |
| Cobra Lash | 11 | 0% | Chain II, Rapid Attacks I, Multishot II | 0 |
| Ethereal Knives | 12 | 0% | Impale, Rapid Attacks II | 0 |
| Herald of Plague | 12 | 0% | — | 2 |
| Shrapnel Trap (dari weapon swap) | 14 | 0% | Magnified Area I, Find Weakness | 1 |

Total socket support kosong: 5. Brutality II terpasang di lima skill sekaligus, jadi satu support boleh dipakai di lebih dari satu skill.

Perubahan sejak snapshot level 44: Dagger Stab dan Shrapnel Trap naik ke level 12, Viper's Bite, Shroud, dan Whispers of the Damned ke level 11, dan Shadow Extraction ke level 10. Ethereal Knives sempat dilepas dan diganti Withering Presence.

Perubahan 24 Desember 2026, dari import 16:26 ke 17:20: Pestilent Volley diganti Cobra Lash, dan Ethereal Knives dipasang lagi di slot tambahan dari Dread Band. Blade of Night dan Shadow Extraction naik ke level 11. Setelah import itu, socket ketiga Cobra Lash dibuka dengan Lesser Jeweller's Orb dan diisi Multishot II. Respons API 19:35 sudah mencatat 3 socket.

Perubahan 24 Desember 2026, dari import 17:20 ke 19:36: Viper Strike dan Viper's Bite naik ke level 12, dan semua Melee Skill mendapat +1 level dari Tempest Clasp.

Perubahan dari import 24 Desember 2026, 19:36 ke 25 Desember 2026, 23:54: Viper Strike level 12 ke 13 dan quality 15% ke 20%. Dagger Stab dan Shrapnel Trap naik ke level 13, Shroud dan Whispers of the Damned ke level 12. Support tidak berubah. Import 26 Desember 2026 sama: gear, gem, dan support tidak berubah.

Perubahan 27 Desember 2026: Viper Strike mendapat socket ke-4 (Greater Jeweller's Orb) berisi Heavy Swing. Dagger Stab dan Shrapnel Trap naik ke level 14, Ethereal Knives dan Herald of Plague ke level 12. Conduit hilang karena Sorrow Instrument diganti Havoc Material. Setelah import 18:24, Viper's Bite juga mendapat socket ke-4 berisi Heavy Swing (belum terlihat di import): poison serpent +24%, attack per detik 1,42 ke 1,27.

## Passive

- Poin passive biasa yang terpakai: 73. Tidak ada poin sisa di level 58.
- Tree diubah 27 Desember 2026, 5 poin: Faster Poison (2), Attack Area Damage (2), dan Shimmering.
- Quest reward baru: Kaom's Lesson (30% increased Armour, Evasion and Energy Shield) dan Goddess of Justice (30% increased Life Recovery from Flasks).
- Tree diubah 26 Desember 2026 (level 53), 6 poin: Physical Damage (3), Shatter Palm, Staggering Palm, dan Attack Damage di antara node Intelligence dan Weak Points. Tidak ada yang dilepas.
- Sejak import 24 Desember 2026 ada juga empat hadiah quest gratis, lihat di bawah.
- Node baru sejak level 44: Critical Damage (15% increased Critical Damage Bonus).
- Tree diubah 24 Desember 2026 (level 48–51):
  - Dilepas: Killer Instinct dan satu Skill Speed di sebelah Nimble Hands.
  - Diambil: 3 node Attribute (Strength), Poison Duration (2), Faster Poison, Leeching Toxins, Poison Damage (poin level 49), Critical Damage di sebelah Nimble Hands (poin level 50), dan Critical Damage di sebelah Attack Damage (poin level 51).
  - Diganti attribute-nya: satu node Intelligence dan satu node Strength menjadi Dexterity, supaya Herald of Plague (butuh 74 Dexterity) tetap aktif setelah Armageddon Pendant dilepas.
- 1 jewel socket terisi (Slaying Emerald).
- 9 node attribute: 3 Intelligence, 4 Dexterity, 2 Strength (+5 masing-masing).
- Tree diubah 23 Desember 2026, 7 poin dipindah:
  - Dilepas: Ambush Damage (2), Cast Speed, Spell Damage with Martial Weapons, Spellblade, satu Dexterity, dan Necrosectomy.
  - Diambil: Physical Damage (2), Stylebender, Critical Damage (3), dan Assassinate.
- Festering Wounds (20% increased Poison Duration) tetap terpasang.
- Ascendancy (4 poin): Critical Hits against Unique Targets (20% increased Critical Damage Bonus against Unique Enemies), Reaper's Touch, Damage against Unique Targets (20% increased damage with Hits against Unique enemies), dan Prospero's Blade.
- Quest reward "Sun Clan Relic": 30% increased Charm Effect Duration, +1 Charm Slot.
- Quest reward "Venom Draught of the Veil": 30% increased Elemental Ailment Threshold.
- Quest reward "The Flame Core": +10% to Fire Resistance.
- Quest reward "Gemrot Skull": +30 to Spirit (baru sejak level 44).
- Quest reward baru sejak level 51: Strength Tattoo of Ngamahu (+5 Strength), Dexterity Tattoo of Tawhoa (+5 Dexterity), Intelligence Tattoo of Tasalio (+5 Intelligence), dan Eye of Hinekora (5% increased maximum Mana).
- Quest stat: 47 Broken Boss Faces.

## Catatan

- Resistance penalty di file PoB `act5-version1.xml` sudah -50%, sama seperti di game. Tipe dan level musuh belum diisi, jadi PoB memakai default (Pinnacle boss level 82). Angka di catatan ini dihitung dengan penalty -50% dan level musuh 60, kecuali yang disebut lain.
- Evasion di game lebih tinggi dari PoB: 1.708 berbanding 1.525 sebelum gear diganti (27 Desember 2026). Penyebabnya belum diketahui.
- Catatan perubahan di bawah ini, yang menyebut level 44 sampai 53, adalah riwayat.
- PoB tidak meng-import Prospero's Coin (masih begitu di 0.28.1, kedua slot coin kosong). Kedua coin yang terpasang ditambahkan sendiri saat menghitung, jadi angka yang tampil di PoB lebih rendah dari catatan ini.
- Skill utama yang terpilih di file PoB adalah Dagger Stab, jadi DPS yang tampil saat file dibuka berbeda. Angka Offense di sini dihitung setelah skill utama diganti ke Viper Strike.
- **Cobra Lash dan Impale tidak terhitung penuh di PoB:**
  - Sejak 1.0.1 Cobra Lash menyebarkan poison biasa dari target yang ter-poison ke target berikutnya (poe2db, cocok dengan tooltip di game). Data skill di PoB 0.28.1 juga sudah versi 1.0.1. Bonus dari penyebaran poison tetap tidak masuk angka DPS di catatan ini.
  - Mencabut Impale dari musuh yang ter-poison memberi debuff Festering Wounds: poison 2% lebih kuat per stack, maksimal 20 stack, 8 detik. Debuff ini beda dengan passive Festering Wounds. Bonusnya belum masuk angka Poison DPS di atas.
  - Belum dicek di game: apakah Spectral Impale (Ethereal Knives dari Stealth) juga memicu debuff itu.
- Perubahan dari level 51 ke 53, dengan level musuh 48 dan 3 stack Withered supaya sebanding:

  | Stat | 24 Desember, 19:36 (level 51) | 25 Desember, 23:54 (level 53) | 26 Desember, 00:10 (6 poin dipakai) |
  |---|---|---|---|
  | Poison DPS, Pinnacle boss | 10.387 | 11.702 (+13%) | 15.122 (+46%) |
  | Poison DPS, musuh biasa | 8.303 | 9.272 (+12%) | 12.234 (+47%) |
  | Hit DPS, Pinnacle boss | 1.807 | 1.967 (+9%) | 2.540 (+41%) |
  | Total EHP, Pinnacle boss | 3.338 | 3.431 (+3%) | 3.431 (+3%) |

  Persentase dibanding level 51. Kenaikan pertama terutama dari Viper Strike level 13 dan quality 20%, kenaikan kedua dari 6 passive point.

- **PoB 0.28.1 dibanding 0.27.0:** build ini dihitung di kedua versi (Viper Strike, Dagger Stab, Total EHP), dan hasilnya sama persis. Data tree sekarang versi 1.0.1. Node yang sudah diambil tidak berubah.
- Perubahan pada 24 Desember 2026 dari import 12:46 ke 19:36, dengan level musuh 48 dan 3 stack Withered. Persentase dibanding 12:46:

  | Stat | 12:46 (level 48) | 14:51, setelah Leeching Toxins | 15:34 (level 49) | 16:26 (level 50) | 17:20, setelah Dread Band | 19:36, setelah Tempest Clasp (level 51) |
  |---|---|---|---|---|---|---|
  | Poison DPS, Pinnacle boss | 4.459 | 5.889 | 7.448 | 7.758 (+74%) | 8.507 (+91%) | 10.387 (+133%) |
  | Poison DPS, musuh biasa | 3.510 | 4.630 | 5.837 | 6.094 (+74%) | 6.684 (+90%) | 8.303 (+137%) |
  | Hit DPS, Pinnacle boss | 1.066 | 1.039 | 1.328 | 1.361 (+28%) | 1.492 (+40%) | 1.807 (+70%) |
  | Total EHP, Pinnacle boss | 3.334 | 3.416 | 3.449 | 3.482 (+4%) | 3.241 (-3%) | 3.338 (0%) |

  Dibanding import 16:26, Dread Band menaikkan Poison DPS dan Hit DPS sekitar 10%, tapi menurunkan Total EHP 7%.

  Dibanding import 17:20, melawan Pinnacle boss: Poison DPS +22%, Hit DPS +21%, dan Total EHP +3%. Tempest Clasp dengan dua node Dexterity saja menaikkan Poison DPS sekitar 11% (dihitung di level 50). Sisanya dari Viper Strike level 12 dan node Critical Damage. Mana cost Viper Strike naik dari 20 ke 24.

- Perubahan dari level 44 ke 48, dengan gear dan coin yang sama. Level musuh ikut naik dari 44 ke 48, dan resistance penalty dari -20% ke -30%:

  | Stat | Level 44 | Level 48 |
  |---|---|---|
  | Poison DPS, Pinnacle boss | 3.695 | 3.878 (+5%) |
  | Poison DPS, musuh biasa | 2.921 | 3.052 (+4%) |
  | Total EHP | 3.726 | 3.334 (-11%) |
  | Life | 1.091 | 1.139 |

- Perubahan dalam sehari di level 44 (tree, dua ring, gloves, quality Viper Strike 5% ke 10%), melawan Pinnacle boss level 44:

  | Stat | Sebelum | Sesudah |
  |---|---|---|
  | Poison DPS | 1.694 | 3.098 (+83%) |
  | Poison DPS, musuh biasa | 1.244 | 2.387 (+92%) |
  | Total EHP | 2.355 | 3.726 (+58%) |
  | Life | 805 | 1.091 |

- Dibanding snapshot level 42: Poison DPS 1.598 ke 3.098 (+94%). Total EHP snapshot itu (1.721) memakai level musuh 82, jadi bandingkan dengan 2.582, bukan 3.726.
- Chaos resistance turun dari 12% ke 0% karena gloves dan ring lama diganti. Maximum hit chaos tetap naik (981 ke 1.168) karena life bertambah.
- Coin +1 Poison (24 Desember 2026) menaikkan Poison DPS 3.098 ke 3.695 melawan boss (+19%) dan 2.387 ke 2.921 melawan musuh biasa (+22%). Tabel perubahan di atas belum termasuk coin ini.
- Refracted Infusion tidak berguna untuk build poison.
- Riwayat resistance penalty: -30% di act 4 (26 Desember 2026), -50% per 27 Desember 2026.
- **Cek resistance penalty setiap kali import.** PoB menebak act dari jumlah passive point yang terpakai. Saat import 26 Desember 2026, tebakannya jadi act 5 (-40%), padahal karakter masih di act 4. User sudah memperbaikinya di tab Config dan menyimpan ulang.
- API mencatat versi game 1.0.1. Patch notes 1.0.1 tidak ditemukan saat dicari 24 Desember 2026. PoB yang dipakai sekarang 0.28.1 (24 Desember 2026), yang changelog-nya menyebut tree 1.0.1. Perubahan 1.0.1 lain mungkin belum semuanya masuk hitungan.
- API mencatat Shrapnel Trap dua kali: level 13 dengan 3 socket, dan level 1 tanpa socket. PoB hanya memakai yang level 13.
- Charge dan buff kondisional (Frenzy Charge dari Briskwrap, dll.) tidak diaktifkan di config.

## Sumber data

- Build PoB: `C:\Users\Andre\Documents\Path of Building (PoE2)\Builds\act5-version1.xml` (disimpan 27 Des 2026, 18:24:17; versi 17:18 dan 18:09 sudah tertimpa). Snapshot sebelumnya: `26des.xml` (26 Des 2026, 00:10:23), `25des.xml` (25 Des 2026, 23:54:28) dan `24des.xml` (24 Des 2026, 19:36:06)
- Respons API: `C:\Users\Andre\AppData\Roaming\Path of Building Community (PoE2)\poe_api_response.json` (file bertanggal 27 Des 2026, 18:23:46)
- Angka Offense dan Defense dihitung dengan engine PoB 0.28.1 dari build di atas, setelah kedua coin ditambahkan, level musuh diisi 60, dan penalty diisi -50%. Untuk angka The Vile Knight, helmet diganti di engine dan "Enemy in Your Presence Duration" diisi sesuai tabel.
- Angka "Di game" berasal dari screenshot panel Skills, 23 Des 2026 (level 44) dan 24 Des 2026 (level 49, lalu level 50 untuk Cobra Lash dan Ethereal Knives).
