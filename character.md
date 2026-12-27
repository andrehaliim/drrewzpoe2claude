# Drrewz — snapshot karakter

Snapshot sementara dari Path of Building (PoE2). Angka di sini statis dan akan usang begitu karakter naik level atau ganti gear.

## Profil

| | |
|---|---|
| Nama | Drrewz |
| Class | Shadow |
| Ascendancy | Assassin (API: `Shadow1`) |
| Level | 61 |
| League | Conquerors of Wraeclast |
| Experience | 161.348.480 (import 00:43) |
| Versi game (API) | 1.0.1 |
| Waktu snapshot | 28 Desember 2026, 00:43 (level 61: Corpse Finger menggantikan Mind Loop, War Banner di slot skill baru, Clarity I di Withering Presence, Spirit 100, dua node attack speed). Snapshot sebelumnya: 27 Desember 2026, 23:00, 22:27, dan 21:09 (level 59), 18:24 (level 58) |

## Offense

Dihitung dengan **Viper Strike** (gem level 13, quality 20%) sebagai skill utama + Deadly Poison II + Brutality II + Concentrated Area + Heavy Swing, dengan dua coin terpasang: Integrated Efficiency dan Overwhelming Toxicity. Level musuh 60, tanpa Withered, tanpa Despair, tanpa Intimidate, dan War Banner belum ditancapkan. Efek banner ada di "Dengan War Banner", efek kedua debuff di "Dengan Despair dan Intimidate".

| Stat | Pinnacle boss | Musuh biasa |
|---|---|---|
| Hit DPS (TotalDPS) | 5.968,48 | 5.780,25 |
| Poison DPS | 37.733,50 | 29.091,67 |
| Poison damage per poison | 158.295,16 | 121.996,75 |
| Average damage per hit | 1.808,87 | 1.751,83 |
| Crit chance | 19,41% | 19,41% |
| Crit multiplier | 3,90x | 3,70x |
| Hit chance | 100% | 100% |

| Stat | Nilai |
|---|---|
| Attack speed | 1,65 /detik (naik dari 1,55 karena node Attack Speed dan Tenfold Attacks). 1,98 /detik selama War Banner ditancapkan |
| Durasi poison | 4,06 detik (turun karena dua node Faster Poison) |
| Accuracy main hand / off hand | 1.499 / 1.447 (2.248 / 2.170 selama War Banner ditancapkan) |
| Mana cost | 24 per serangan |

### Dengan Withering Presence

Tabel di atas belum menghitung Withered. Withering Presence sudah aktif, dan tiap stack Withered menambah 5% damage over time yang diterima musuh. Hit DPS tidak berubah. Jumlah 3–4 stack adalah perkiraan, dengan pengandaian satu stack per pulse.

| Stack Withered | Poison DPS, Pinnacle boss | Poison DPS, musuh biasa |
|---|---|---|
| 0 | 37.734 | 29.092 |
| 3 | **43.394** (+15%) | **33.455** (+15%) |
| 4 | 45.280 (+20%) | 34.910 (+20%) |

### Dengan War Banner (import 28 Desember 2026, 00:43)

Dengan 3 stack Withered, level musuh 60, penalty -50%, tanpa Despair dan Intimidate. Di PoB, banner dihitung kalau opsi "Is Banner Planted?" dicentang.

| Stat | Pinnacle boss, tanpa banner | Pinnacle boss, banner ditancapkan | Musuh biasa, tanpa banner | Musuh biasa, banner ditancapkan |
|---|---|---|---|---|
| Poison DPS | 43.394 | **58.919** (+36%) | 33.455 | **45.266** (+35%) |
| Hit DPS (TotalDPS) | 5.968 | 9.370 (+57%) | 5.780 | 8.775 (+52%) |
| Average damage per hit | 1.809 | 2.370 | 1.752 | 2.220 |
| Attack speed | 1,65 /detik | 1,98 /detik | 1,65 /detik | 1,98 /detik |

- **War Banner** (level 7, Prolonged Duration II): aura memberi 25% more Attack damage, 25% increased Attack Speed, dan 50% increased Accuracy Rating. Durasi banner 13,5 detik (10 detik tanpa Prolonged Duration II), radius aura 4,8 meter. Aura-nya sama di semua level gem.
- Bonus hanya ada selama banner ditancapkan dan kamu berdiri di dalam aura. Banner butuh 100 Glory.
- **Glory (poe2db, belum dicocokkan di game):** tiap hit attack memberi Glory sebesar Power musuh, maksimal sekali per 0,5 detik per musuh. Power: Normal 1, Magic 2, Rare 5, Unique selalu 20. Glory dari musuh Unique 50% lebih sedikit untuk banner ini, jadi 10 per hit, atau sekitar 10 hit sampai penuh. Banner tetap mengumpulkan Glory selama ditancapkan.
- **Mana:** dengan banner, Viper Strike memakai sekitar 47,5 mana per detik (1,98 serangan kali 24), hampir sama dengan mana regen 47,8 per detik. Tanpa banner sekitar 39,6 per detik.

### Dengan Despair dan Intimidate (import 28 Desember 2026, 00:43)

Dengan 3 stack Withered, level musuh 60, penalty -50%. Persentase dibanding baris pertama.

| Debuff di musuh | Poison DPS, Pinnacle boss | Poison DPS, musuh biasa |
|---|---|---|
| Tidak ada | 43.394 | 33.455 |
| Intimidate | 47.167 (+8,7%) | 36.365 (+8,7%) |
| Despair | 52.940 (+22%) | 47.841 (+43%) |
| Despair dan Intimidate | 57.544 (+33%) | 52.001 (+55%) |
| **Despair, Intimidate, dan War Banner** | **78.131** (+80%) | **70.358** (+110%) |

Dengan kedua debuff aktif:

| Stat | Pinnacle boss, tanpa banner | Pinnacle boss, banner ditancapkan | Musuh biasa, tanpa banner | Musuh biasa, banner ditancapkan |
|---|---|---|---|---|
| Hit DPS (TotalDPS) | 6.565 | 10.307 | 6.358 | 9.653 |
| Poison damage per poison | 241.400 | 327.549 | 218.069 | 294.855 |
| Average damage per hit | 1.990 | 2.607 | 1.927 | 2.442 |
| Poison DPS tanpa Withered | 50.638 | 68.755 | 45.761 | 61.915 |
| Total EHP | 6.775 (+11%) | 6.775 | 7.123 (+11%) | 7.123 |

- Angka ini hanya berlaku selama kedua debuff menempel di musuh. Tanpa keduanya, angkanya sama dengan tabel Withering Presence dan War Banner di atas.
- **Karakter sekarang level 61.** Despair level 12 tidak mempan ke musuh di atas level 61, jadi sebentar lagi curse ini berhenti bekerja kalau gemnya tidak dinaikkan.
- **Despair level 12 tidak mempan ke musuh di atas level 61** (poe2db). Level 13 mempan sampai level 66, tapi butuh 92 Intelligence.
- PoB memotong efek curse separuh melawan boss. Itu sebabnya Despair memberi +22% melawan boss dan +43% melawan musuh biasa.
- Intimidate: musuh menerima 10% increased damage dan memberi 10% reduced damage selama 8 detik. Efeknya sama di semua level gem. Total EHP naik karena damage musuh berkurang.
- Hit DPS hanya naik dari Intimidate. Dengan Despair saja, Hit DPS tetap 5.630 dan hanya poison yang naik.

### Hasil paket 27 Desember 2026

Dengan 3 stack Withered, level musuh 60, resistance penalty -50%. "Sebelum" adalah import 27 Desember 2026, 17:18 (level 58, gear lama).

| Stat | Boss, sebelum | Boss, sesudah | Musuh biasa, sebelum | Musuh biasa, sesudah |
|---|---|---|---|---|
| Poison DPS | 15.213 | 39.950 (+163%) | 12.234 | 30.725 (+151%) |
| Hit DPS Viper Strike | 2.557 | 5.359 (+110%) | 2.602 | 5.184 (+99%) |
| Hit DPS Dagger Stab | 8.252 | 14.261 (+73%) | 7.689 | 12.436 (+62%) |
| Total EHP | 2.789 | 5.470 (+96%) | 3.486 | 5.748 (+65%) |

### Skill lain

Angka dari PoB (import 28 Desember 2026, 00:43), dengan 3 stack Withered. Poison dari Virulent Burst dan serpent adalah total damage satu poison, bukan DPS. Kolom "kedua debuff" dihitung dengan Despair dan Intimidate aktif, dan kolom "banner" dengan War Banner ditancapkan juga.

| Bagian | Pinnacle boss | Musuh biasa | Boss, kedua debuff | Musuh biasa, kedua debuff | Boss, kedua debuff dan banner | Musuh biasa, kedua debuff dan banner |
|---|---|---|---|---|---|---|
| Dagger Stab, Hit DPS | 15.627 | 13.724 | 17.190 | 15.096 | 26.031 | 22.432 |
| Virulent Burst, damage satu poison | 44.716 | 34.459 | 59.298 | 53.561 | 80.772 | 72.681 |
| Viper's Bite, Hit DPS | 7.440 | 6.870 | 8.183 | 7.557 | 12.721 | 11.440 |
| Serpent Viper's Bite, damage satu poison | 157.406 | 123.773 | 208.733 | 192.386 | 313.220 | 288.135 |

- **War Banner** (level 7, Prolonged Duration II): 30 Spirit, durasi banner 13,5 detik, radius aura 4,8 meter. Rinciannya ada di "Dengan War Banner".
- **Intimidate** (level 13, Efficiency II dan Magnified Area II): radius 4,8 meter, cooldown 7,0 detik, use time 0,69 detik, mana cost 38. Tanpa support: radius 4 meter, mana cost 49. Shockwave dari attack yang di-empower: 923 damage per hit melawan boss, radius 1,8 meter.
- **Despair** (level 12, Focused Curse dan Efficiency II): radius 2,4 meter, durasi 8,6 detik, cast time 0,57 detik, mana cost 61. Tanpa support: mana cost 84. Focused Curse memotong jeda sebelum curse aktif sebesar 50%.
- Mana cost kedua skill ini belum dicocokkan dengan tooltip di game. poe2db menyebut 56 untuk Intimidate level 13 dan 110 untuk Despair level 12 tanpa support, lebih tinggi dari PoB (49 dan 84).
- Blade of Night sudah dilepas. Hit DPS terakhirnya 3.653 melawan boss dan 3.583 melawan musuh biasa (import 22:27).
- Radius Virulent Burst 1,1 meter dan serpent 1,4 meter. Tanpa Concentrated Area 1,6 dan 2,0 meter.
- Shroud (level 13 sejak import 00:43): cooldown 5,8 detik, mana cost 39. Di level 12 mana cost-nya 35.
- Whispers of the Damned (level 13): radius 7,2 meter, durasi 9,9 detik, mana cost 79.
- Cobra Lash (level 13 sejak import 00:43) dengan Multishot II: 3 proyektil, mana cost 18, 2,52 attack per detik. Di level 11: mana cost 15 dan 2,38 attack per detik (tanpa Multishot II: 1 proyektil, 2,97 attack per detik). Ethereal Knives: mana cost 16, 1,88 attack per detik (sebelumnya 1,78).
- Eclipse tidak ada di import 22:26. Di import 21:07 (level 13, Rapid Casting II dan Glorious Carnage) mana cost-nya 50 di PoB, sedangkan poe2db menyebut 65 untuk gem level 13. PoB tidak menghitung Darkness, jadi tidak ada angka DPS.
- Tugas Cobra Lash dan Ethereal Knives menyebarkan poison dan menancapkan Impale, jadi DPS-nya bukan patokan. Angka dari game ada di "Tooltip Cobra Lash dan Ethereal Knives", dan batasan PoB ada di bagian Catatan.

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

Dihitung dengan musuh level 60, Pinnacle boss, dan resistance penalty -50%. Dengan penalty endgame -60%, Total EHP 5.598 (musuh biasa: 5.858). Tabel di bawah dihitung tanpa Intimidate. Selama musuh kena Intimidate, Total EHP 6.775 (musuh biasa: 7.123) dan maximum hit melawan boss jadi 2.126 (physical), 7.591 (fire, cold, lightning), dan 2.081 (chaos). War Banner tidak mengubah angka defense.

| Stat | Nilai |
|---|---|
| Life | 1.832 |
| Life regen | 14,2 /detik |
| Mana | 675 |
| Mana regen | 47,8 /detik (naik dari 37,4 karena Clarity I dan Corpse Finger) |
| Spirit | 100 (terpakai semua: Herald of Plague 30, Withering Presence 30, Clarity I 10, War Banner 30) |
| Evasion | 2.446 |
| Evade chance | 38% |
| Deflection rating | 514 |
| Deflect chance | 9% |
| Armour | 0 |
| Runic Ward | 0 |
| Energy Shield | 81 |
| Total EHP | 6.097 (musuh biasa: 6.402) |
| Movement speed modifier | 1,25 |

### Resistance

| Elemen | Sekarang (penalty -50%) | Endgame (penalty -60%) |
|---|---|---|
| Fire | 75% (81% sebelum batas maksimal) | 71% |
| Cold | 75% (78%) | 68% |
| Lightning | 75% (76%) | 66% |
| Chaos | 0% | 0% |

Penalty -50% disimpulkan dari panel karakter di game, 27 Desember 2026 (28/64/56/0 sebelum gear diganti). Di PoB penalty ini diberi label "Act 6". Sejak Mind Loop diganti Corpse Finger, lightning resistance hanya lebih 1%, jadi sumber lightning lain tidak boleh dilepas tanpa pengganti.

### Maximum hit taken

Melawan Pinnacle boss. Melawan musuh biasa, batas fire, cold, dan lightning 7.652.

| Tipe | Nilai |
|---|---|
| Physical | 1.913 |
| Fire | 6.832 |
| Cold | 6.832 |
| Lightning | 6.832 |
| Chaos | 1.873 |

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
| Strength | 68 | 51 (gem Intimidate level 13). 11 support merah yang terpasang butuh 55 |
| Dexterity | 103 | 92 (Herald of Plague level 13; di level 12 butuh 82) |
| Intelligence | 87 | 82 (Despair level 12). Withering Presence butuh 65 |

Sisanya 13 Strength, 11 Dexterity, dan 5 Intelligence (import 28 Desember 2026, 00:43). Strength naik 10 dari notable Tenfold Attacks. Hitung ulang sebelum mengganti gear yang memberi attribute (Loath Etcher, Briskwrap, Maelström Etcher, Hypnotic Halo, Ghoul Bond, Tempest Clasp) atau menaikkan level Herald of Plague, Withering Presence, Despair, dan Intimidate.

- Tiap support merah menambah 5 ke kebutuhan Strength. Yang terpasang: Brutality II (3), Heavy Swing (2), Efficiency II (3), Prolonged Duration II (2, satu di War Banner), dan Tireless.
- Clarity I di Withering Presence menambah 5 ke kebutuhan Intelligence untuk support. Belum dicek di game apakah kapasitas support Intelligence masih cukup.
- Despair level 13 butuh 92 Intelligence, jadi kurang 5.
- Kalau Intelligence turun di bawah 82, Despair mati. Kalau Dexterity turun di bawah 92, Herald of Plague mati.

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
- Implicit: Grants 1 additional Skill Slot (dipakai untuk Ethereal Knives, jadi slot itu hilang kalau ring dilepas). Ring 2 sekarang juga Unset Ring
- Adds 7 to 19 Physical Damage to Attacks
- +89 to Evasion Rating
- +114 to maximum Life
- +30% to Cold Resistance
- Gain 4 Mana per enemy killed
- +10% to Lightning Resistance (baru, 27 Desember 2026)

### Ring 2 — Corpse Finger (Unset Ring, Rare, ilvl 47)

- Dibeli 28 Desember 2026 seharga 1 Exalted (Instant Buyout), menggantikan Mind Loop
- Requirement: level 44
- Implicit: Grants 1 additional Skill Slot (dipakai untuk War Banner, jadi slot itu hilang kalau ring dilepas)
- +113 to maximum Life
- Adds 9 to 15 Fire damage to Attacks
- +70 to Evasion Rating
- +9% to all Elemental Resistances
- +17% to Lightning Resistance
- 12% increased Mana Regeneration Rate
- 5% increased Light Radius

### Tidak dipakai — Mind Loop (Pearl Ring, Rare, ilvl 68)

- Dilepas 28 Desember 2026, diganti Corpse Finger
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
| 1 | Integrated Efficiency (Corrupted, ilvl 83), dibeli 27 Desember 2026 seharga 1 Exalted | 23% increased Magnitude of Ailments you inflict; Skills deal 10% increased Damage per Connected Red Support Gem |
| Cadangan | Back Stab (Magic, ilvl 22, Corrupted), dipakai sampai 27 Desember 2026 | 17% increased Attack Damage; Hits have 44% chance to ignore Enemy Monster Physical Damage Reduction |
| 2 | Overwhelming Toxicity (Corrupted, ilvl 73), dibeli 24 Desember 2026 | 18% increased Global Physical Damage; Targets can be affected by +1 of your Poisons at the same time; 20% less Poison Duration |
| Cadangan | Temper Weapon (Corrupted), ditemukan 24 Desember 2026 | 15% increased Blind Effect; Empowered Attacks deal 56% increased Damage |
| Cadangan | Refracted Infusion (ilvl 41, Corrupted) | 46% chance when collecting an Elemental Infusion to gain another different Elemental Infusion; Remnants can be collected from 21% further away |

Isi kedua coin cocok dengan respons API 27 Desember 2026, 22:26. Di catatan ini Overwhelming Toxicity juga disebut "coin +1 Poison".

### Flask

| Flask | Efek | Mod |
|---|---|---|
| Simmering Gargantuan Life Flask (Magic, ilvl 41, quality +16%) | Recover 824 Life dalam 5 detik, 10 dari 75 charge per pakai | 22% of Recovery applied Instantly |
| Fermented Transcendent Mana Flask (Magic, ilvl 49) | Recover 493 Mana dalam 3,5 detik, 10 dari 75 charge per pakai | 73% increased Mana Recovered; Removes 15% of Mana Recovered from Life when used (sekitar 74 life per pakai) |

### Charm

| Charm | Pemicu | Mod |
|---|---|---|
| Tidebound Stone Charm of the Mixologist (ilvl 37), slot 1 | Saat terkena Stun, durasi 3 detik | Recover 80 Mana when Used; 22% reduced Charges per use |
| Dawnlit Thawing Charm (ilvl 47), slot 2 | Saat terkena Freeze, durasi 3 detik | Also grants 107 Guard |

Import 23:00 mencatat 2 charm, cocok dengan 2 slot (1 dari Ghoul Bond, 1 dari quest). Sunny Grounding Charm of the Medic (ilvl 38, saat terkena Shock: 57 Guard, 22% chance to gain a charge when you kill an enemy) tidak ada lagi di import. Import sampai 22:26 masih mencatat 3 charm.

Mana flask diganti sejak snapshot 24 Desember 2026. Yang lama: Simmering Gargantuan Mana Flask of the Endless (185 Mana dalam 2 detik, 23% of Recovery applied Instantly, 45% increased Charges gained).

### Jewel

- Slaying Emerald (Magic): 13% increased Damage with Hits against Rare and Unique Enemies

## Skill

Level di tabel adalah level gem, belum termasuk +2 to Level of all Melee Skills (+1 dari Maelström Etcher, +1 dari Tempest Clasp). Jumlah socket diambil dari respons API.

| Skill | Level | Quality | Support | Socket kosong |
|---|---|---|---|---|
| Viper Strike (skill utama) | 13 (+2 = 15) | +20% | Deadly Poison II, Brutality II, Concentrated Area, Heavy Swing | 0 |
| Dagger Stab | 14 (+2 = 16) | 0% | Brutality II, Concentrated Area, Rapid Attacks I | 0 |
| Intimidate (baru, menggantikan Blade of Night) | 13 | 0% | Efficiency II, Magnified Area II | 0 (2 socket) |
| Despair (baru, di slot bekas Eclipse) | 12 | 0% | Focused Curse, Efficiency II | 0 (2 socket) |
| Viper's Bite | 13 (+2 = 15) | 0% | Deadly Poison II, Brutality II, Concentrated Area, Heavy Swing | 0 |
| Shroud | 13 (+2 = 15) | 0% | Efficiency II, Conceal, Cooldown Recovery II | 0 |
| Whispers of the Damned | 13 | 0% | Magnified Area II, Prolonged Duration II, Tireless | 0 |
| Withering Presence | 10 | 0% | Clarity I (baru, 10 Spirit) | 1 (sengaja kosong, Spirit habis) |
| War Banner (baru, di slot dari Corpse Finger) | 7 | 0% | Prolonged Duration II | 1 |
| Cobra Lash | 13 | 0% | Chain II, Rapid Attacks I, Multishot II | 0 |
| Ethereal Knives | 12 | 0% | Impale, Rapid Attacks II | 0 |
| Herald of Plague | 13 | 0% | — | 2 (sengaja kosong, Spirit habis) |
| Shrapnel Trap (dari weapon swap) | 14 | 0% | Magnified Area I, Find Weakness | 1 |

Total socket support kosong: 5. Satu support boleh dipakai di lebih dari satu skill: Brutality II terpasang di tiga skill (Viper Strike, Dagger Stab, Viper's Bite), Efficiency II juga di tiga skill (Shroud, Intimidate, Despair), dan Prolonged Duration II di dua skill (Whispers of the Damned, War Banner).

Perubahan sejak snapshot level 44: Dagger Stab dan Shrapnel Trap naik ke level 12, Viper's Bite, Shroud, dan Whispers of the Damned ke level 11, dan Shadow Extraction ke level 10. Ethereal Knives sempat dilepas dan diganti Withering Presence.

Perubahan 24 Desember 2026, dari import 16:26 ke 17:20: Pestilent Volley diganti Cobra Lash, dan Ethereal Knives dipasang lagi di slot tambahan dari Dread Band. Blade of Night dan Shadow Extraction naik ke level 11. Setelah import itu, socket ketiga Cobra Lash dibuka dengan Lesser Jeweller's Orb dan diisi Multishot II. Respons API 19:35 sudah mencatat 3 socket.

Perubahan 24 Desember 2026, dari import 17:20 ke 19:36: Viper Strike dan Viper's Bite naik ke level 12, dan semua Melee Skill mendapat +1 level dari Tempest Clasp.

Perubahan dari import 24 Desember 2026, 19:36 ke 25 Desember 2026, 23:54: Viper Strike level 12 ke 13 dan quality 15% ke 20%. Dagger Stab dan Shrapnel Trap naik ke level 13, Shroud dan Whispers of the Damned ke level 12. Support tidak berubah. Import 26 Desember 2026 sama: gear, gem, dan support tidak berubah.

Perubahan 27 Desember 2026: Viper Strike mendapat socket ke-4 (Greater Jeweller's Orb) berisi Heavy Swing. Dagger Stab dan Shrapnel Trap naik ke level 14, Ethereal Knives dan Herald of Plague ke level 12. Conduit hilang karena Sorrow Instrument diganti Havoc Material. Setelah import 18:24, Viper's Bite juga mendapat socket ke-4 berisi Heavy Swing (belum terlihat di import): poison serpent +24%, attack per detik 1,42 ke 1,27.

Perubahan 27 Desember 2026, dari import 18:24 ke 21:07: Shadow Extraction (dengan Concentrated Area dan Brutality II) dilepas dan diganti Eclipse level 13 dengan Rapid Casting II dan Glorious Carnage. Whispers of the Damned naik ke level 13. Heavy Swing di socket ke-4 Viper's Bite sekarang terlihat di import. Gear dan rune tidak berubah.

Perubahan 27 Desember 2026, dari import 21:07 ke 22:26: Eclipse (dengan Rapid Casting II dan Glorious Carnage) tidak ada lagi di daftar skill, dan Shadow Extraction tidak dipasang lagi, jadi import ini memuat 12 skill. Belum dikonfirmasi user apakah Eclipse sengaja dilepas. Gem, support, dan gear lain tidak berubah.

Perubahan 27 Desember 2026, dari import 22:26 ke 23:00:

- User mengonfirmasi bahwa Eclipse dan Shadow Extraction sengaja di-reshape kembali jadi Uncut Skill Gem.
- Blade of Night (level 11, Rapid Attacks I dan Brutality II) dilepas dan diganti **Intimidate** level 13 dengan Efficiency II dan Magnified Area II.
- Slot bekas Eclipse diisi **Despair** level 12 dengan Focused Curse dan Efficiency II.
- Herald of Plague naik dari level 12 ke 13. Kebutuhan Dexterity naik dari 82 ke 92.
- Import ini memuat 13 skill, termasuk Parry. Skill utama di file tetap Viper Strike.
- Tree (97 node) dan gear tidak berubah. Satu charm tidak ada lagi di import, lihat bagian Charm.
- Paket Darkness sudah tidak ada: Blade of Night, Shadow Extraction, dan Eclipse semuanya dilepas. Conceal di Shroud masih terpasang.

Perubahan dari import 27 Desember 2026, 23:00 ke 28 Desember 2026, 00:43 (level 59 ke 61):

- Quest act 5 memberi **Gemcrust Skull** (+40 to Spirit), jadi Spirit 60 ke 100.
- **Corpse Finger** (Unset Ring) menggantikan Mind Loop dan memberi slot skill tambahan kedua.
- **War Banner** level 7 (dari Uncut Spirit Gem VII) dipasang di slot baru itu, dengan Prolonged Duration II. 30 Spirit.
- **Clarity I** dipasang di Withering Presence. 10 Spirit.
- Cobra Lash naik dari level 11 ke 13, Shroud dari level 12 ke 13.
- Dua passive point baru: Attack Speed (3% increased Attack Speed) dan notable Tenfold Attacks.
- Import ini memuat 14 skill, termasuk Parry. Skill utama di file tetap Viper Strike.
- Gear lain, rune, coin, flask, dan charm tidak berubah.

## Passive

- Poin passive biasa yang terpakai: 78. Tidak ada poin sisa di level 61.
- Tree diubah 28 Desember 2026 (import 00:43), 2 poin dari level 60 dan 61: Attack Speed (3% increased Attack Speed) dan notable Tenfold Attacks (4% increased Attack Speed, 6% increased Attack Speed if you've been Hit Recently, +10 to Strength). Attack speed Viper Strike 1,55 ke 1,65 per detik.
- Quest reward baru di import 00:43: Gemcrust Skull (+40 to Spirit).
- Tree diubah 27 Desember 2026 (import 22:26), 3 poin (1 dari level 59, 2 dari buku quest): Attribute di sebelah node Dexterity (diisi Strength), Critical Damage, dan Critical Damage berikutnya. Poison DPS 39.950 ke 42.721 (+6,9%).
- Quest reward baru di import 21:07: Mysterious Vial (5% increased maximum Life).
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
- 10 node attribute: 3 Intelligence, 4 Dexterity, 3 Strength (+5 masing-masing).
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
- Quest stat: 53 Broken Boss Faces (47 di import 23:00).

## Catatan

- **War Banner di PoB.** Bonus aura baru dihitung kalau opsi "Is Banner Planted?" dicentang di tab Config (`bannerPlanted`). Di file `27des.xml` yang disimpan 00:43 opsi itu belum dicentang, jadi angka yang tampil di PoB adalah angka tanpa banner.
- Dari snapshot 23:00 ke 28 Desember 2026, 00:43 (3 stack Withered, kedua debuff aktif, melawan boss):

  | Stat | 23:00 (level 59) | 00:43, tanpa banner | 00:43, banner ditancapkan |
  |---|---|---|---|
  | Poison DPS, Pinnacle boss | 56.651 | 57.544 (+1,6%) | 78.131 (+38%) |
  | Poison DPS, musuh biasa | 51.231 | 52.001 (+1,5%) | 70.358 (+37%) |
  | Hit DPS, Pinnacle boss | 6.193 | 6.565 (+6%) | 10.307 (+66%) |
  | Total EHP, Pinnacle boss | 6.456 | 6.775 (+5%) | 6.775 (+5%) |

  Tanpa banner, poison tetap naik sedikit walaupun Mind Loop (Adds 3 to 7 Physical Damage to Attacks) dilepas, karena dua node attack speed menutupnya. Life 1.802 ke 1.832, mana 693 ke 675, mana regen 37,4 ke 47,8 per detik, evasion 2.257 ke 2.446, Strength 58 ke 68.
- **Despair dan Intimidate di PoB.** Despair ikut dihitung otomatis selama gemnya terpasang dan aktif, dan efeknya dipotong separuh melawan boss. Intimidate baru dihitung kalau opsi musuh Intimidated dicentang di tab Config (`conditionEnemyIntimidated`), dan di file `27des.xml` opsi itu belum dicentang. Angka "tanpa Despair" di catatan ini dihitung dengan mematikan grup skill Despair di engine.
- Dari snapshot 22:27 ke 23:00 (3 stack Withered, kedua debuff aktif): Poison DPS 42.721 ke 56.651 melawan boss (+33%) dan 32.960 ke 51.231 melawan musuh biasa (+55%), Hit DPS 5.630 ke 6.193 (+10%), dan Total EHP 5.810 ke 6.456 (+11%). Life, mana, mana regen, evasion, dan resistance tidak berubah. Tanpa kedua debuff, semua angka Viper Strike sama persis dengan 22:27.
- Resistance penalty di file PoB `27des.xml` sudah -50%, sama seperti di game, juga di file yang disimpan 23:00 dan 28 Desember 2026, 00:43. Di setiap import (21:07, 22:24, 22:26) PoB menebak -40%, lalu user memperbaikinya dan menyimpan ulang. Tipe dan level musuh belum diisi, jadi PoB memakai default (Pinnacle boss level 82). Angka di catatan ini dihitung dengan penalty -50% dan level musuh 60, kecuali yang disebut lain.
- Dari snapshot 18:24 (level 58) ke 21:09 (level 59): life 1.694 ke 1.791 dan Total EHP 5.470 ke 5.776 (+6%), dari level dan Mysterious Vial. Poison DPS dan Hit DPS Viper Strike tidak berubah.
- Dari snapshot 21:09 ke 22:27 (3 passive point), dengan 3 stack Withered: Poison DPS 39.950 ke 42.721 melawan boss (+6,9%) dan 30.725 ke 32.960 melawan musuh biasa (+7,3%), Hit DPS 5.359 ke 5.630 (+5,0%), Strength 53 ke 58, life 1.791 ke 1.802, dan Total EHP 5.776 ke 5.810.
- Import 22:24 masih memuat tree lama walaupun experience-nya sudah naik. Import 22:26 baru memuat ketiga node. Kalau node baru belum muncul setelah import, import ulang.
- Evasion di game lebih tinggi dari PoB: 1.708 berbanding 1.525 sebelum gear diganti (27 Desember 2026). Penyebabnya belum diketahui.
- Catatan perubahan di bawah ini, yang menyebut level 44 sampai 53, adalah riwayat.
- PoB tidak meng-import Prospero's Coin (masih begitu di 0.28.1, kedua slot coin kosong), walaupun respons API memuat keduanya. Kedua coin yang terpasang ditambahkan sendiri saat menghitung, jadi angka yang tampil di PoB lebih rendah dari catatan ini.
- Skill utama yang terpilih di file `27des.xml` sudah Viper Strike. Di file `act5-version1.xml` masih Dagger Stab.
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
- API mencatat Shrapnel Trap dua kali: level 14 dengan 3 socket, dan level 1 tanpa socket. PoB hanya memakai yang level 14.
- Charge dan buff kondisional (Frenzy Charge dari Briskwrap, dll.) tidak diaktifkan di config.

## Sumber data

- Build PoB: `C:\Users\andre\Documents\Path of Building (PoE2)\Builds\27des.xml` (disimpan 28 Des 2026, 00:43:48; versi 27 Des 2026 23:00, 22:27, dan 21:09 sudah tertimpa). Snapshot sebelumnya: `act5-version1.xml` (27 Des 2026, 18:24:17, salinannya ada di `pob/act5-version1.xml`), `26des.xml` (26 Des 2026, 00:10:23), `25des.xml` (25 Des 2026, 23:54:28) dan `24des.xml` (24 Des 2026, 19:36:06)
- Respons API: `C:\Users\Andre\AppData\Roaming\Path of Building Community (PoE2)\poe_api_response.json` (file bertanggal 28 Des 2026, 00:43:43)
- Angka Offense dan Defense dihitung dengan engine PoB 0.28.1 dari build di atas, setelah kedua coin ditambahkan, level musuh diisi 60, dan penalty diisi -50%. Untuk file 00:43, engine dicocokkan dulu dengan catatan 18:24 memakai `pob/act5-version1.xml` (Poison DPS 34.739,14, Hit DPS 5.359,22, Total EHP 5.470, dan 39.950 dengan 3 stack Withered, sama persis), karena file 23:00 sudah tertimpa. Angka dengan banner dihitung dengan `bannerPlanted` dicentang di engine. Di PC ini engine dijalankan lewat PowerShell yang memuat `lua51.dll`, karena Python tidak terpasang. Untuk file 23:00, hasil tanpa Despair dan Intimidate dicocokkan dulu dengan catatan 22:27: Poison DPS 42.720,78, Hit DPS 5.629,72, dan Total EHP 5.810, sama persis. Engine di PC kedua sudah dicocokkan dengan catatan 18:24 memakai `act5-version1.xml`: Poison DPS 34.739,14, Hit DPS 5.359,22, dan Total EHP 5.470, sama persis. Untuk angka The Vile Knight, helmet diganti di engine dan "Enemy in Your Presence Duration" diisi sesuai tabel.
- Angka "Di game" berasal dari screenshot panel Skills, 23 Des 2026 (level 44) dan 24 Des 2026 (level 49, lalu level 50 untuk Cobra Lash dan Ethereal Knives).
