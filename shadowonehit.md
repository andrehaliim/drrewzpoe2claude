# Shadowonehit: build acuan untuk Drrewz

**Ini target akhir build Drrewz (diputuskan user 1 Januari 2027).** File ini menyimpan semua hasil analisis karakter Shadowonehit. Langkah untuk sampai ke sana ada di `upgrade.md`, dan kondisi Drrewz sekarang ada di `character.md`.

| | |
|---|---|
| Karakter | Shadowonehit, Shadow / Assassin, level 99 |
| Sumber | [poe.ninja](https://poe.ninja/poe2/builds/conquerorsofwraeclast/character/Fanisonja-3222/Shadowonehit), diambil 1 Januari 2027 |
| File PoB | `Shadowonehit - poe2ninja.xml`, di folder Builds PoB |
| Versi | PoE2 1.0.x, league Conquerors of Wraeclast, PoB 0.28.1 |
| Pembanding | Drrewz level 71, `01jan.xml` (1 Januari 2027) |

Data ini statis. Kalau Shadowonehit mengganti gear atau tree, file ini tidak ikut berubah.

## Kesimpulan

- **Build-nya sama jenisnya dengan Drrewz:** Assassin, dual dagger, Viper Strike, damage utama dari poison. Jadi ini kelanjutan build Drrewz, bukan pindah build.
- **Poison DPS-nya 121 kali Drrewz** dengan kondisi yang sama (9.031.597 berbanding 74.734). Kira-kira: hit 17,9 kali lebih besar, magnitude poison 6,0 kali, dan jumlah serta laju poison 1,13 kali.
- **Sumber utamanya level skill dan dagger.** Viper Strike-nya level 40 (Drrewz 17), dan pDPS dagger-nya 584 dan 590 (Drrewz 232 dan 239).
- **Pertahanannya bukan dari evasion.** Evasion kedua karakter hampir sama. Bedanya Energy Shield sekitar 2.000, armour 2.711, chaos resistance 69%, dan life leech di kedua dagger.
- **Meniru persis sangat mahal:** unique dan support termahalnya saja sekitar 2.000 Divine. Tanpa Mageblood, Voices, dan Pale Sovereign's Demand (sekitar 1.490 Divine), build ini masih punya 51% Poison DPS-nya. Lihat "Harga".

## Perbandingan angka

Dihitung di engine PoB dengan kondisi yang sama: Pinnacle boss level 67, penalty -60%, 3 stack Withered, tanpa Despair, charge, dan Rage.

| | Drrewz level 71 | Shadowonehit level 99 |
|---|---|---|
| Level total / quality Viper Strike | 17 / 20% | 40 / 48% |
| pDPS dagger (main hand / off hand) | 232 / 239 | 584 / 590 |
| Rata-rata hit | 2.572 | 46.105 |
| Hit DPS | 8.487 | 180.583 |
| Poison DPS, boss | 74.734 | 9.031.597 |
| Poison DPS, musuh biasa | 53.802 | 6.620.826 |
| Poison DPS, boss, 10 stack Withered | 97.480 | 13.110.383 |
| Crit chance / multiplier | 19,41% / 4,21x | 28,44% / 2,94x |
| Serangan per detik | 1,65 | 1,96 |
| Durasi poison / batas jumlah | 4,76 detik / 3 | 4,30 detik / 4 |
| Mana per serangan / per detik | 28 / 46 | 115 / 225 |
| Life / Energy Shield | 2.260 / 81 | 2.346 / 2.004 |
| Armour / evasion | 861 / 3.651 | 2.711 / 3.416 |
| Evade chance | 41% | 39% |
| Chaos resistance | 0% | 69% |
| Total EHP, musuh level 67 | 7.426 | 15.846 |
| Hit maksimal physical / chaos | 2.424 / 2.301 | 4.181 / 9.435 |
| EHP pure physical, musuh level 70 (hit 124 / 248 / 372) | 6.341 / 5.055 / 4.619 | 20.101 / 13.401 / 11.090 |
| EHP pure physical, musuh level 80 | 5.014 / 4.137 / 3.894 | 14.817 / 10.237 / 8.662 |

Angka dengan config bawaan save-nya (musuh level 82, 10 Withered, 30 Rage, semua charge, Despair, Lifetap):

- Poison DPS 32.125.304 melawan boss dan 27,48 juta melawan musuh biasa. poe.ninja menampilkan 33 juta.
- **Angka itu terlalu tinggi.** PoB menghitung Low Tolerance seolah selalu aktif, padahal hanya berlaku untuk target yang belum Poisoned. Tanpa itu: 28.495.326. Dengan 3 Withered saja: 19.630.113.
- Life 2.346 (1.923 tidak ter-reserve), Energy Shield 2.405, armour 3.253, evasion 4.099, mana 779, Total EHP 15.574.
- Resistance 75 / 75 / 75 / 69, movement speed 158%, Energy Shield recharge 300 per detik dengan jeda 3,33 detik.

## Cara kerja build

1. **Rage.** Amulet memberi skill Eternal Rage (Rage terisi terus), dan Berserk memperkuat Rage. Tacati's Ire membuat poison lebih cepat sesuai jumlah Rage. Rage menyumbang sekitar 45% Poison DPS.
2. **Withered 10 stack.** Sumbernya Withering Presence, Withering Touch di Ethereal Knives, Blighted Blade (saat Ambush), dan Wither Away (musuh yang masuk Presence). Sumbangannya sekitar 44%.
3. **Despair otomatis** lewat Blasphemy, jadi tidak perlu cast curse.
4. **Level skill ditumpuk dari banyak tempat:** kedua dagger +4, amulet +4, gloves +2, Jiquani's Soul Core of Severing +1, dan Prism of Belief +3 Viper Strike.
5. **Onslaught sendiri.** Bat Idol di boots meninggalkan Blood Ground. Sanguine Rite memberi Satiated selama berdiri di atasnya, dan Vampiric Embrace memberi Onslaught saat Satiated maksimal. Keduanya passive weapon set 2.
6. **Mana ditutup mana leech di Ring 1,** bukan mana regen. Pemakaiannya 225 mana per detik, mana regen hanya 38,6.
7. **Life ditutup life leech di kedua dagger** (9,84% dan 9,72% physical damage). Life regen-nya minus 71 per detik karena Berserk dan Blood Ground, jadi build ini harus terus memukul.
8. **Charge.** Ailith's Chimes di Shroud memberi Power Charge, dan Charge Regulation mengubah charge jadi buff.

## Gear

Angka mod adalah nilai di save PoB.

### Senjata dan armour

| Slot | Item | Mod | Rune |
|---|---|---|---|
| Weapon 1 | **Dire Fang**, Ornate Knife, level 77, quality 26%, Corrupted. Physical 225–505, crit 15% | Adds 37 to 53 Physical; 152%, 61%, dan 18% increased Physical; **+4 Melee**; leech 9,84% physical sebagai life; +127 Accuracy; +8 all Attributes. Implicit: damage Ambush Lucky | 2x Soul Core of Tacati (total 50% Magnitude of Poison) |
| Weapon 2 | **Eagle Impaler**, Hexed Blade, level 67, quality 29%, Corrupted. Physical 221–435, crit 17,5% | Adds 35 to 66 Physical; 152% dan 60% increased Physical; **+4 Melee**; leech 9,72% physical sebagai life; 25% Magnitude of Ailments; +126 Accuracy | Jiquani's Soul Core of Severing (+1 Strike), Fenumus' Rune of Agony (13% extra Chaos) |
| Helmet | **Soul Dome**, Ancestral Tiara, level 80, Energy Shield 521 | +72 Energy Shield; 98% dan 42% increased Energy Shield; +49 life; 39% fire; 38% lightning. Enchant: Allocates Zarokh's Gift (Sinister Jewel Socket) | Raven-Touched Shard (+50 all Attributes), Legacy of Greymake |
| Body | **Morior Invictus**, Grand Regalia, level 65, quality 24%, 4 socket | 395% increased Armour, Evasion and Energy Shield. Per socket terisi: +6 all Attributes, 11% global defence, +9% all Elemental Resistances | Soul Core of Jiquani (5% life), Perfect Glacial Rune (22% cold), Rune of Foundations, Rabbit Idol |
| Gloves | **Armageddon Fist**, Adorned Gloves, level 61 | **+2 Melee**; +157 life; 25% Magnitude of Ailments; Damaging Ailments 18% faster; 28% Withered Magnitude; 20% ailment duration | Katla's Gloom (membuka mod Decay), Courtesan Mannan's Rune of Cruelty (20% Magnitude of Damaging Ailments) |
| Boots | **Corruption Pace**, Pious Leggings, level 61 | 35% Movement Speed; 70% increased Armour and Energy Shield; +131 life; 37% fire; 36% cold; Cannot be Frozen | 2x Soul Core of Tacati (total 26% chaos resistance), Bat Idol (Blood Ground) |

### Aksesori, flask, charm, coin

| Slot | Item | Mod |
|---|---|---|
| Amulet | **Rift Charm**, Absent Amulet, level 50 | Grants Level 20 Eternal Rage; +46 Spirit; **+4 Melee** (sudah termasuk quality); 34% Critical Damage Bonus. Anoint: Paragon (+5% quality semua skill, +5 all Attributes) |
| Ring 1 | **Rapture Hold**, Unset Ring | **Leech 7,28% physical attack damage sebagai mana**; Adds 15 to 38 Physical; +117 life; 39% Chaos Damage; 30% lightning; 21% chaos |
| Ring 2 | **Rage Circle**, Ruby Ring | Adds 15 to 33 Physical; +137 life; 37% Chaos Damage; 29% fire; 37% lightning; 34% cold; 22% chaos |
| Belt | **Mageblood**, Utility Belt | Legacy of Sulphur, Quicksilver, Diamond, Silver |
| Flask | Saturated Ultimate Life Flask of the Surgeon; Cradle of Blood (Anemic Flask) | |
| Charm | Rite of Passage (Golden), The Fall of the Axe (Silver), Beira's Anguish (Dousing) | |
| Coin | 2x Advanced Thaumaturgy | Masing-masing sekitar +10% quality semua skill dan ailment 9% faster |

### Jewel

| Socket | Jewel | Mod |
|---|---|---|
| 47055 | Prism of Belief | +3 to Level of all Viper Strike Skills |
| 33989 | Pale Sovereign's Demand | Lesser Wasting, Moderate Enhancement, dan Greater Assault Affinity |
| 42747 | Voices | Membuka 2 Sinister Jewel Socket (26178 dan 62152) |
| 53779 | Megalomaniac | Jack of all Trades, Hunker Down, Impair |
| 22613 | Heart of the Well | 15% extra Chaos, 6% Skill Speed, 2% mana on kill, ailment 3% faster |
| 32671 | Empyrean Desire (Time-Lost Emerald) | Notable di radius: +6% Magnitude of Poison, +6% Magnitude of Ailments, 24% increased Effect; small passive 19% increased Effect |
| 60735 | Dusk Scar (Time-Lost Emerald) | Notable di radius: +6% Magnitude of Poison, +6% Magnitude of Ailments, ailment 3% faster, 20% increased Effect |
| 62152 | Eagle Splinter (Emerald) | 13% Attack Damage, ailment 6% faster, 9% Poison Duration, 12% Magnitude of Ailments |
| 26178 | Maelstrom Vessel (Emerald) | 14% Attack Damage, ailment 5% faster, 6% Poison Duration, 12% Magnitude of Ailments |
| 11184 | Foe Bliss (Emerald) | 3% Attack Speed, 13% Attack Damage, ailment 6% faster, 12% Magnitude of Ailments |

Socket 32671 adalah socket yang sudah dipakai Drrewz. Socket 11184 datang dari enchant helmet.

### Attribute

159 / 158 / 158 (Strength / Dexterity / Intelligence), masing-masing butuh 157. Hampir tanpa sisa. Yang menopangnya: Raven-Touched Shard (+50 masing-masing), Morior Invictus (+24 masing-masing), dan banyak node Attribute. Tanpa Raven-Touched Shard, +50 untuk ketiganya harus dicari di tempat lain.

## Skill dan support

Level adalah level gem / quality gem. Angka dalam kurung adalah level total setelah bonus gear.

| Skill | Level | Support |
|---|---|---|
| **Viper Strike** | 20 / 23% (40) | Swift Affliction II, Deadly Poison II, Brutality II, Heavy Swing, Tacati's Ire |
| Viper's Bite | 20 / 20% (37) | Deadly Poison II, Swift Affliction II, Brutality II, Rageforged II, Arakaali's Lust |
| Ethereal Knives | 19 / 20% (20) | Ricochet II, Rapid Attacks II, Retreat III, Withering Touch, Dominus' Grasp |
| Shroud | 19 / 20% (34) | Ailith's Chimes, Charge Profusion II, Culmination II, Beguiling Shades, Lifetap |
| Whispers of the Damned | 20 / 20% | Infernal Empowerment, Echoing Cry, Cooldown Recovery II, Tireless, Corrupting Cry II |
| Blasphemy | 19 / 23% | Despair (20 / 20%, total 21), Ritualistic Curse, Magnified Area II |
| Berserk | 20 / 22% (21) | Uhtred's Augury, Cannibalism II |
| Withering Presence | 20 / 23% (24) | Chaos Mastery, Uhtred's Omen |
| Herald of Plague | 20 / 20% (22) | Chaos Mastery |
| Charge Regulation | 19 / 20% | Atziri's Communion (reserve life, bukan Spirit) |
| Into the Shadows (ascendancy) | 20 | Cooldown Recovery II, Beguiling Shades, Resilient Shades II, Magnified Area II, Deatheater |
| Eternal Rage (amulet) | 20 | — |
| Dagger Stab | 20 | — |

- **Syarat level karakter untuk gem:** level 16 butuh 66, 17 butuh 72, 18 butuh 78, 19 butuh 84, 20 butuh 90.
- **Yang dipakai Drrewz tapi tidak ada di sini:** War Banner, Intimidate, Cobra Lash, dan Concentrated Area.
- **Slot skill:** 10 skill dengan satu Unset Ring. Drrewz memakai 11 skill dengan dua Unset Ring.

### Spirit

| Skill | Reservasi di PoB |
|---|---|
| Berserk (dengan Cannibalism II) | 55 |
| Blasphemy | 45 |
| Herald of Plague | 27 |
| Withering Presence | 27 |
| **Total** | **154 dari 156** |
| Charge Regulation | 423 life, bukan Spirit |

- Angkanya sudah termasuk 10% Reservation Efficiency dari The Soul Meridian.
- 156 Spirit = 100 dari quest (sama dengan Drrewz) + 46 dari amulet + 10 dari Uhtred's Boon.
- PoB menampilkan Spirit -89. Itu persis selisih kalau Eternal Rage ikut dihitung 91 Spirit. Karena skill itu diberikan oleh amulet, kemungkinan di game tidak memakai Spirit (kesimpulan dari angka, belum dicek di game).

## Ascendancy (8 poin)

| Notable | Lewat node kecil | Drrewz |
|---|---|---|
| Reaper's Touch | — | Sudah |
| Prospero's Blade | Damage against Unique Targets | Sudah |
| Elusive Shade / Into the Shadows | Reduced Enemy Detection Range (25344) | Belum |
| Soul Collector | Life and Mana on Kill (36460) | Belum |

## Passive tree

Sekitar 123 poin, dan **23 di antaranya poin weapon set**: 23 node aktif di weapon set 1 dan 23 node lain aktif di weapon set 2, jadi totalnya 146 node. Drrewz memakai 94 poin dan belum memakai poin weapon set sama sekali.

Dibanding tree Drrewz: 63 node sama (termasuk node ascendancy dan bonus quest), 113 node hanya ada di Shadowonehit, dan 53 node hanya ada di Drrewz.

### Weapon set 1 (untuk Viper Strike)

- Notable: **Crippling Toxins** 43677, **Building Toxins** 15986, **Lasting Toxins** 61741, **Fast Acting Toxins** 55, **Low Tolerance** 42959, Leeching Toxins 63431 (sudah dimiliki Drrewz).
- Node kecil baru: Poison Damage 28976, 35644, 4083; Faster Poison 23374, 2500, 45193, 6030; Faster Ailments 13030, 8510; Ailment Effect and Duration 1773, 40918; Ailment Effect 36298.
- Node kecil yang sudah dimiliki Drrewz: Poison Damage 22517, 59644, 64325; Poison Duration 45304, 61119.

### Weapon set 2

- Notable: **Vampiric Embrace** 49467, **Sanguine Rite** 61197, **Vivisection** 31755.
- Maximum Impales 18286, 50359; Impale Magnitude 16109, 31288, 32443; Physical Damage 16452, 35359, 49379; Life 13311, 38489, 55613.
- Intelligence 11825, 20952, 24287, 27500, 30657, 34015, 38463, 54984; Dexterity 24786.
- Di data import, slot senjata untuk set 2 kosong. Belum jelas bagaimana dia berpindah ke set 2 di game.

### Poin biasa yang belum dimiliki Drrewz

| Kelompok | Node |
|---|---|
| Poison dan ailment | **Stacking Toxins** 63759, **Wasting** 51213, **Intense Dose** 46182, **Vile Wounds** 30695; Poison Damage 6951, 23608, 24401; Ailment Chance 11882, 42460, 19808; Ailment Chance and Duration 33838, 64747 |
| Withered dan chaos | **Wither Away** 44373, **Blighted Blade** 4423, **Pure Chaos** 55149; Withered Effect 26762, 35380; Chaos Damage 58022, 5186, 6800, 32438 |
| Attack dan dagger | **Chakra of Impact** 25362, **Perandus Heirloom** 56366; Attack Damage 17101, 17724; Attack Damage and Combo 3640; Dagger Damage 3419, 30973, 49320, 52215; Dagger Critical Damage 35755, 54058 |
| Pertahanan dan Spirit | **Subterfuge Mask** 55193 (+1 evasion per 1 Energy Shield di helmet), **The Soul Meridian** 52971, **Uhtred's Boon** 7753 (+10 Spirit); Evasion and Energy Shield 10944, 33366; Deflection and Energy Shield Delay 21227, 23046, 36290 |
| Jewel Socket | 22613, 33989, 42747, 47055, 53779, 60735 |
| Strength | 14262, 21746, 24647, 43691, 60505, 65009 |
| Dexterity | 15671, 31765, 32701, 63888, 722 |
| Intelligence | 14267, 14446, 26598, 28050, 29517, 35901, 47976, 57821, 59538 |

### Notable yang sama

Weak Points, Dizzying Sweep, Concussive Attack, Honed Blade, Nimble Hands, Conservative Casting, Leeching Toxins.

### Node Drrewz yang tidak ada di tree ini

Semuanya pada akhirnya dilepas:

- Notable: Immaterial 19156, Tenfold Attacks 25971, Assassinate 34168, Careful Planning 34233, Infused Edge 36085, Staggering Palm 39881, Festering Wounds 41601, Shatter Palm 41811, Shadewalk 48198, Shimmering 53941, Stylebender 60138, Finish the Job 61601, Mindful Awareness 62984, From the Shadows 63064.
- Node kecil di sekitarnya: Critical Damage, Physical Damage, Evasion and Energy Shield, Impale Magnitude and Poison Damage, Faster Poison, Attack Area, dan node 7294.
- **Material Solidification dan Chakra of Thought juga tidak ada di tree ini.**

## Kontribusi tiap bagian

Dihitung di save Shadowonehit dengan config penuhnya. Tiap bagian dilepas sendiri-sendiri. Persentasenya tidak bisa dijumlahkan.

| Kelompok | Turunnya Poison DPS saat dilepas |
|---|---|
| Kondisi | Rage -45%, Withered -44,4%, Frenzy Charge -4,4% |
| Level melee | -5 level: -27,5%; -10: -47,5%; -15: -62%; -20: -72,5%; -25: -79,8% |
| Support Viper Strike | Deadly Poison II -28,6%, Swift Affliction II -20,1%, Heavy Swing -18,2%, Brutality II -16,1%, Tacati's Ire -15,3% |
| Skill lain | Blasphemy dan Despair -15,3%, Berserk -15,3%, Charge Regulation -4,4% |
| Gear | Amulet -37,6%, Gloves -33,8%, Mageblood -31,1%, Helmet -14,2%, Ring 1 -13,6%, Ring 2 -12,7%, tiap Coin -10,6%, Body -1,3%, Boots 0% |
| Jewel | Prism of Belief -17,5%, Pale Sovereign's Demand -13,7%, Voices -12,3%, Megalomaniac -11,5%, Empyrean Desire -9,4%, Heart of the Well -8,8%, Dusk Scar -8,2%, Eagle Splinter -6,6%, Foe Bliss -6,0%, Maelstrom Vessel -6,0% |
| Notable | Prospero's Blade -20,4%, Building Toxins -15,4%, Stacking Toxins -14,2%, Reaper's Touch -13,0%, Low Tolerance -11,3% (dihitung berlebihan), Wasting -10,5%, Lasting Toxins -6,6%, Honed Blade -6,6%, Concussive Attack -6,6%, Intense Dose -6,0%, Dizzying Sweep -5,7%, Wither Away -5,6%, Leeching Toxins -5,6%, Pure Chaos -5,1%, Crippling Toxins -4,7%, Vile Wounds -4,4%, Fast Acting Toxins -2,8%, Chakra of Impact -2,6% |

Total EHP turun saat dilepas: **Body -68,9%, Helmet -50,8%, Boots -32,9%, Ring 2 -31,6%**, Ring 1 -17,1%, Endurance Charge -16,9%, Subterfuge Mask -10,5%, Charge Regulation -7,4%, The Soul Meridian -2,3%.

## Kalau item-nya dipasang di Drrewz sekarang

Satu per satu, di Drrewz level 71, syarat level dan attribute diabaikan. Gunanya untuk melihat slot mana yang paling berpengaruh.

| Item | Poison DPS, boss | Total EHP |
|---|---|---|
| Eagle Impaler di off hand | +139% | tetap |
| Dire Fang di main hand | +103% | +0,7% |
| Armageddon Fist | +52,7% | -11,8% |
| Mageblood | +41,8% | -24,6% |
| Rift Charm (tanpa Rage) | +26,9% | -11,0% |
| Rage Circle | +13,1% | +9,8% |
| Rapture Hold | +8,4% | -8,2% |
| **Morior Invictus** | tetap | **+67,9%** |
| Soul Dome | tetap | +17,0% |
| Corruption Pace | tetap | +7,3% |
| Dusk Scar, mengganti Oblivion Ichor | +16,8% | tetap |
| Empyrean Desire | +13,1% | tetap |
| Prism of Belief (+3) | +10,7% | tetap |
| Pale Sovereign's Demand | +7,3% | tetap |
| Eagle Splinter / Maelstrom Vessel / Foe Bliss | +4,7% / +3,6% / +3,1% | tetap |
| Advanced Thaumaturgy, mengganti coin slot 1 / slot 2 | -1,9% / -4,9% | tetap |

**Tree-nya juga belum sepadan sekarang.** Seluruh tree target dengan gear Drrewz sekarang: Poison DPS +37,4%, tapi hit -31% dan Total EHP -17,4%, padahal butuh jauh lebih banyak poin. Tree itu dirancang untuk gear-nya, terutama jewel dan helmet Energy Shield.

## Harga

Dari poe.ninja, 1 Januari 2027. 1 Divine sekitar 19 Chaos.

| Item | Harga | Catatan |
|---|---|---|
| Voices | 823 Divine | -12,3% kalau tidak punya |
| Mageblood | 620 Divine | -31,1% |
| Atziri's Communion | 258 Divine | Hanya untuk Charge Regulation (-4,4%) |
| Raven-Touched Shard | 215 Divine | +50 all Attributes |
| Pale Sovereign's Demand | 45 Divine | -13,7% |
| Uhtred's Augury | 26 Divine | Support Berserk |
| Jiquani's Soul Core of Severing | 18 Divine | +1 Strike |
| Uhtred's Omen | 12 Divine | Support Withering Presence |
| **Morior Invictus** (Grand Regalia) | **6 Divine** | Pertahanan terbesar |
| Perfect Glacial Rune | 2 Divine | Bisa diganti rune cold biasa |
| Megalomaniac | 10 Chaos | Harga dasar, notable-nya acak |
| Katla's Gloom | 8,5 Chaos | |
| Soul Core of Tacati | 5,7 Chaos | |
| Perfect Jeweller's Orb | 5,4 Chaos | Socket ke-5 |
| Heart of the Well | 4 Chaos | Harga dasar |
| Rune of Foundations | 3,8 Chaos | |
| Dominus' Grasp | 1,5 Chaos | |
| Ailith's Chimes, Arakaali's Lust | di bawah 1 Chaos | |
| Fenumus' Rune of Agony | sekitar 0,65 Chaos | |
| Courtesan Mannan's Rune of Cruelty | sekitar 0,5 Chaos | |
| Prism of Belief | 0,05 Chaos | Harga dasar. Versi +3 Viper Strike belum dicek |

Belum ada harganya: Tacati's Ire, Legacy of Greymake, dan semua item Rare (kedua dagger, amulet, ring, gloves, boots, helmet, jewel Rare).

### Versi tanpa item termahal

Item termahal dilepas berurutan dari save Shadowonehit, config penuh:

| Yang dilepas (kumulatif) | Poison DPS | Dibanding penuh | Total EHP |
|---|---|---|---|
| Tidak ada | 32.125.304 | 100% | 15.574 |
| Voices dan 2 jewel di dalamnya | 28.165.237 | 88% | 15.574 |
| Mageblood, diganti Ghoul Bond milik Drrewz | 19.329.155 | 60% | 16.281 |
| Pale Sovereign's Demand | 16.467.172 | **51%** | 16.281 |
| Charge Regulation (butuh Atziri's Communion) | 15.397.270 | 48% | 15.224 |

Jadi sekitar separuh kekuatannya bisa dicapai tanpa sekitar 1.750 Divine. Itu sasaran realistis pertama. Raven-Touched Shard masih terpasang di hitungan ini.

## Batasan data

- PoB menghitung Low Tolerance seolah selalu aktif.
- PoB tidak menghitung Into the Shadows.
- Config save-nya mengandaikan semua buff aktif sekaligus (30 Rage, 10 Withered, semua charge). Di game angkanya naik turun.
- Coin dan life leech: coin terbaca di save ini, sedangkan life leech per detik tidak bisa dibaca dari engine dengan cara yang dicoba. poe.ninja menampilkan 49 life per detik dari leech dan life on hit.
- Mod "range" di PoB bisa berbeda satu angka dengan item aslinya.
- poe2db menulis Absent Amulet memberi skill level 12, sedangkan item ini level 20. Cara mencapai level 20 belum dicari.

## Sumber

- Karakter: https://poe.ninja/poe2/builds/conquerorsofwraeclast/character/Fanisonja-3222/Shadowonehit
- Harga: https://poe.ninja/poe2/economy/conquerorsofwraeclast (1 Januari 2027)
- Item: https://poe2db.tw/us/Morior_Invictus, https://poe2db.tw/us/Absent_Amulet, https://poe2db.tw/us/Eternal_Rage
- Semua angka lain: engine PoB (PoE2) 0.28.1 dari `Shadowonehit - poe2ninja.xml` dan `01jan.xml`. Engine dicocokkan dulu: kedua save memberi angka yang sama persis dengan yang tersimpan di file-nya.
