# Drrewz: roadmap menuju build Shadowonehit

**Tujuan (diputuskan user 1 Januari 2027): di akhir game, build Drrewz sama seperti Shadowonehit.** Semua data dan analisis build target ada di `shadowonehit.md`. Kondisi Drrewz sekarang ada di `character.md`.

| | |
|---|---|
| Posisi sekarang | Level 72, 94 passive point terpakai dan 1 belum, 4 dari 8 poin ascendancy (`02jan.xml`, 2 Januari 2027, 10:43). **Tahap 1 sebagian besar selesai** |
| Versi | PoE2 1.0.0c, league Conquerors of Wraeclast, PoB 0.28.1 |
| Disusun ulang | 1 Januari 2027. Rencana lama dan riwayat level 35–71 dihapus dari file ini, tapi masih ada di git commit 5e210b7 |

Semua angka, kecuali disebut lain: Pinnacle boss level 67, penalty -60%, 3 stack Withered, tanpa Despair, Intimidate, dan War Banner. Dasar persentasenya kondisi 17:50: **Poison DPS 74.734, Hit DPS 8.487, Total EHP 7.426, EHP physical 5.055** (hit rata-rata 248, musuh biasa level 70). Kondisi terbaru (2 Januari 2027, 10:43): **Poison DPS 137.028, Hit DPS 8.660, Total EHP 7.393, EHP physical 5.314**. Dengan Despair, Intimidate, dan War Banner: 262.438.

## Aturan supaya arah build tidak berubah

1. Sebelum membeli item, mengambil node, atau mengganti skill, cek apakah itu ada di `shadowonehit.md`. Kalau tidak ada, anggap sementara dan jangan keluar biaya besar.
2. Urutan tahap di bawah lebih penting daripada meniru persis. Beberapa bagian build target malah menurunkan kekuatan kalau dipasang sebelum gear pendukungnya ada. Lihat "Jangan ditiru dulu".
3. Sasaran realistis pertama adalah versi tanpa Voices, Mageblood, Pale Sovereign's Demand, dan Atziri's Communion. Versi itu masih punya sekitar 48% Poison DPS build target dan menghemat sekitar 1.750 Divine.

## Ringkasan tahap

| Tahap | Level | Isi utama | Poison DPS, boss | Total EHP | EHP physical |
|---|---|---|---|---|---|
| Dasar (17:50) | 71 | — | 74.734 | 7.426 | 5.055 |
| **Sekarang (2 Jan, 10:43)** | 72 | Socket ke-5, Demon Nails, rune gloves, Crippling Toxins, Chimeric Loop, support level V | **137.028 (+83%)** | 7.393 (-0,4%) | 5.314 |
| 1, rencana awal | 71–72 | Socket ke-5, rune gloves, gem 16, quality, Crippling Toxins | 121.981 (+63%) | 7.470 | 5.098 |
| 2a | 72–80 | Lasting dan Stacking Toxins, gem 18, gear masih sama | 181.566 (+143%) | 7.884 | 5.375 |
| 2b | 72–80 | Dua dagger, gloves, dan Morior Invictus | 367.220 (+391%) | 12.248 (+65%) | 10.106 |
| 3 | 80–90 | Amulet Eternal Rage dengan 30 Rage, Time-Lost Emerald | 566.977 (+659%) | 11.142 (+50%) | 9.921 |
| 4 | 90–99 | Tree target, helmet Energy Shield, chaos resistance, gem 20 | belum dihitung | | |
| 5 | 99 | Item mewah | 9.031.597 | 15.846 | 13.401 |

- **Angka tahap 2b dan 3 memakai gear contoh buatan,** bukan item dari trade site, dengan satu Soul Core of Tacati per dagger. Kalau dagger-nya punya 2 socket, tahap 2b jadi 420.133. Modnya ditulis di tahap masing-masing. Pakai sebagai perkiraan arah.
- Baris tahap 2a dan 2b dihitung sebelum Demon Nails dibeli, jadi belum memuat gloves itu. Hitung ulang sebelum membeli gear tahap 2.
- Dengan 10 stack Withered (sekarang 3), Poison DPS tahap 3 naik sekitar 30% lagi.
- Baris tahap 5 adalah Shadowonehit dengan kondisi hitungan yang sama (3 Withered, tanpa Rage dan charge).

## Tahap 1: sekarang (level 71–72)

### Sisa langkah (diperbarui 2 Januari 2027, 10:43)

Persentase dihitung sendiri-sendiri dari kondisi 2 Januari 2027, 10:43. Selain itu, pakai 1 poin passive yang tersisa untuk Attribute 60505 (Intelligence), langkah pertama ke Lasting Toxins. Urutan node sampai level 78 ada di tahap 2.

| No. | Langkah | Efek | Catatan |
|---|---|---|---|
| 1 | Viper Strike ke gem level 17 (bisa sejak level 72) | Poison +13,3% (level 16: +6,1%) | Uncut Skill Gem XVII. Mana per detik 41,6 ke 50,5 (regen 51,7) |
| 2 | Quality 20% di helmet, gloves, dan boots | Total EHP +4,2%, EHP physical +4,8% | Armourer's Scrap. Gloves sudah 3% |
| 3 | Despair ke gem level 16 | Mempan sampai musuh level 76 (tier 12) | Intelligence 117, butuh 116. Kerjakan sebelum masuk tier 9 |
| 4 | Dagger baru pengganti Loath Etcher, lalu Maelström Etcher (tahap 2) | +3 Melee saja sekitar Poison +20% | Loath Etcher dulu, karena tidak punya +Level of all Melee Skills |
| 5 | Menabung untuk Morior Invictus (tahap 2) | Lihat tahap 2 | Sekitar 6 Divine. Setelah kedua dagger, karena user sudah tidak gampang mati dikeroyok (2 Januari 2027) |

Sudah selesai: nomor 1, 2, dan 3 di tabel rencana awal. Gloves diganti **Demon Nails** (12 Exalted), yang tidak ada di build target dan nanti diganti gloves +2 Melee di tahap 2. Akibatnya fire turun ke 56% dan lightning ke 49%, lalu **Chimeric Loop** (15 Exalted, menggantikan Corpse Finger) menaikkannya ke 60% dan 71%. Ring ini juga sementara.

**Jangan ganti Greater Body Rune dengan rune resistance:** Total EHP naik 3,9%, tapi EHP physical turun 3%.

### Rencana awal

Urut dari yang paling menguntungkan. Persentase dihitung sendiri-sendiri dari dasar (17:50).

| No. | Langkah | Efek | Biaya dan catatan |
|---|---|---|---|
| 1 (selesai) | Socket ke-5 Viper Strike, isi **Swift Affliction II** | Poison +23,9% | Perfect Jeweller's Orb sekitar 5,4 Chaos. Gem-nya tercatat masih disimpan |
| 2 (selesai) | Refund 8 node lemah, ambil **Crippling Toxins** | Poison +15,9%, hit -11,1%, Total EHP -0,9% | Gold. Rinciannya di bawah |
| 3 (selesai) | Rune gloves: **Courtesan Mannan's Rune of Cruelty** | Poison +9,0%, Total EHP -2,7% | Sekitar 0,5 Chaos. Menggantikan Body Rune (60 life) |
| 4 | Viper Strike ke **gem level 16** | Poison +6,1% | Uncut Skill Gem XVI. Mana cost 28 ke 31 |
| 5 | Quality 20% di helmet, gloves, dan boots | Total EHP +3,9% | Armourer's Scrap |
| 6 | Intimidate sebelum masuk kerumunan | Total EHP +12%, EHP physical +14% | Gratis, skill sudah ada |

**Nomor 1–5 bersama:** Poison DPS 121.981 (+63%) dengan mana per detik tetap sekitar 46. Dengan Despair, Intimidate, dan War Banner: 222.790, sekarang 133.930 (+66%).

**Tambahan pilihan:** Soul Core of Tacati di kedua dagger (sekitar 5,7 Chaos per buah) memberi Poison +13,3% dan hit -8,6%. Rune tidak bisa dipindah ke dagger baru, jadi lebih hemat menunggu dagger tahap 2.

### Refund pertama (selesai 1 Januari 2027, 22:26)

- **Lepas (8 poin):** Intelligence 42379, Attack Area 55829 dan 21142, From the Shadows 63064, node 7294 (awal Material Solidification), Tenfold Attacks 25971, Attack Speed 50635, Careful Planning 34233.
- **Ambil (8 poin), sesuai urutan jalur:** Attribute 26598 (Intelligence), 32701 (Dexterity), 29517 (Intelligence), 65009 (Strength), Poison Damage 35644, Faster Poison 45193, Poison Damage 4083, **Crippling Toxins 43677**.
- Attribute sesudahnya cukup, tapi Strength tinggal sisa 1 (68 dari 67).
- From the Shadows memberi 30% increased damage untuk skill Ambush dan evasion setelah Stealth. PoB tidak menghitungnya, jadi kerugian nyatanya sedikit lebih besar.
- Kalau tidak mau refund, ambil jalur yang sama dengan poin level 72–79. Hasilnya Poison +23,1%, tapi selesai 8 level lebih lambat.

**Material Solidification dan Chakra of Thought tidak dilanjutkan.** Keduanya tidak ada di tree target, dan poinnya nanti harus di-refund. Ini menggantikan saran sebelumnya.

## Tahap 2: level 72–80

### Passive

| Level | Poin | Node | Poison DPS sesudahnya (gear dan gem level 71) |
|---|---|---|---|
| 72–78 | 7 | Attribute 60505, 28050, 63888, 35901; Poison Damage 6951, 23608; **Lasting Toxins 61741** | 102.444 |
| 79–80 | 2 | Poison Damage 24401; **Stacking Toxins 63759** | 113.935 |

Kolom terakhir dihitung setelah refund tahap 1 (86.619), tanpa langkah tahap 1 yang lain.

**Pilihan di node Attribute (diputuskan 2 Januari 2027):**

| Level | Node | Pilih |
|---|---|---|
| 72 | Attribute 60505 | Intelligence |
| 73 | Attribute 28050 | Dexterity |
| 74 | Attribute 63888 | Dexterity |
| 75 | Attribute 35901 | Dexterity |
| 76–77 | Poison Damage 6951, 23608 | — |
| 78 | **Lasting Toxins 61741** | — |

- **Alasannya:** Loath Etcher memberi +28 Dexterity dan Maelström Etcher +17 Intelligence. Tanpa keduanya, Dexterity tinggal 80 (butuh 92) dan Intelligence 100 (butuh 103). Dengan 1 Intelligence dan 3 Dexterity jadi 95 dan 105, jadi kedua dagger bisa diganti dagger tanpa attribute.
- Kalau dagger barunya sudah punya minimal 12 Dexterity, node Dexterity yang belum diambil boleh diganti ke Intelligence.
- Kalau Loath Etcher diganti sebelum ketiga node Dexterity diambil, dagger barunya harus punya minimal 12 Dexterity, berkurang 5 per node yang sudah diambil.
- **Gem yang terbatas attribute:** Herald of Plague tetap di level 13 (level 14 butuh 103 Dexterity). Despair level 16 butuh 116 Intelligence, jadi setelah Maelström Etcher dilepas kurang 11.
- Build target memilih Strength, Intelligence, Dexterity, dan Intelligence di keempat node ini. Sesuaikan lagi setelah gear target terpasang.

### Gem

Viper Strike level 17 di karakter level 72, dan level 18 di level 78. Naikkan Despair, Withering Presence, dan Herald of Plague bersamaan kalau attribute cukup.

### Gear, urut prioritas

1. **Dua dagger baru.** Ini kenaikan terbesar di seluruh roadmap.
   - Wajib: **+3 to Level of all Melee Skills** (+4 kalau terjangkau), 120% atau lebih increased Physical Damage, Adds Physical Damage, dan **life leech**.
   - Base-nya tidak terlalu penting. Hexed Blade dan Ornate Knife yang dipakai target.
   - Pasang Soul Core of Tacati di kedua dagger.
   - Contoh di hitungan: Hexed Blade, 120% increased, Adds 20 to 35, +3 melee, leech 7%, satu Soul Core of Tacati di tiap dagger.
2. **Morior Invictus (sekitar 6 Divine).** Pertahanan terbaik untuk harganya.
   - Syaratnya ringan: level 65 dan 41 di ketiga attribute, jadi sudah bisa dipakai sekarang.
   - Cari tiga mod yang sama dengan target: all Attributes, global defence, dan all Elemental Resistances per socket terisi. Mod socket-nya acak, jadi cek sebelum membeli.
   - Isi 4 socket dengan Greater Body Rune (+75 life per buah). Di Drrewz sekarang: Total EHP +46% dan EHP physical 5.055 ke 9.298 (+84%), dan ketiga elemental resistance jadi 75%.
   - Urutannya setelah kedua dagger, karena user sudah tidak gampang mati dikeroyok (2 Januari 2027). Dahulukan lagi kalau mulai sering mati di Waystone yang lebih tinggi.
3. **Gloves dengan +2 to Level of all Melee Skills,** life 120 atau lebih, Magnitude of Ailments, dan chaos resistance. Pasang Rune of Cruelty lagi.
4. **Ring dengan mana leech** (Unset Ring, karena slot skill-nya dipakai). Dengan dagger dan gem baru, pemakaian mana naik ke sekitar 92 per detik, sedangkan mana regen hanya 54. Beli bersama dagger, bukan sesudahnya. Mod pendamping: Adds Physical Damage, life, chaos resistance.

**Yang harus dicek di contoh tahap ini:** Dexterity kurang 4 (88 dari 92) karena Woe Sanctuary dan dagger lama dilepas, dan lightning resistance 67%. Cari Dexterity di dagger, ring, atau ubah satu node Attribute.

### Ascendancy, poin 5–6

**Into the Shadows / Elusive Shade,** lewat Reduced Enemy Detection Range: saat kena hit otomatis masuk Stealth, dan semua hit ter-deflect selama Stealth. Sumber poinnya Djinn Barya 3 lantai atau Ultimatum 10 trial (cek di game).

## Tahap 3: level 80–90

### Engine Rage dan Despair otomatis

1. **Amulet Absent Amulet dengan Eternal Rage,** +3 to Level of all Melee Skills, Spirit 40 atau lebih, dan Critical Damage Bonus. Amulet ini hanya bisa punya 4 mod. Dengan 30 Rage, Poison DPS naik 387.630 ke 566.977 (+46%). Resistance dari Tempest Clasp hilang, jadi siapkan gantinya (di contoh: cold 70%, lightning 60%).
2. **Berserk** menggantikan War Banner.
3. **Blasphemy dengan Despair** menggantikan Despair biasa, jadi tidak perlu cast curse lagi.
4. **Tacati's Ire** menggantikan Concentrated Area di Viper Strike, **paling akhir**. Saat dihitung dengan 30 Rage, pergantian ini masih -7,4% Poison DPS. Keuntungannya area kembali penuh. Tanpa Rage, support ini tidak berguna sama sekali.

**Jangan lepas War Banner sebelum amulet dan Berserk siap.** Banner memberi sekitar +36% Poison DPS.

| Skill | Spirit |
|---|---|
| Herald of Plague | 30 |
| Withering Presence | 30 |
| Berserk (tanpa Cannibalism II) | 30 |
| Blasphemy | sekitar 60 |
| **Total** | **sekitar 150** |

Spirit yang tersedia: 100 sekarang, ditambah sekitar 46 dari amulet, ditambah 10 dari node Uhtred's Boon 7753 = 156. Clarity I harus dilepas.

### Perubahan slot skill

| Sekarang | Nanti | Kapan |
|---|---|---|
| War Banner | Berserk | Setelah amulet Eternal Rage |
| Despair | Blasphemy berisi Despair | Setelah Spirit cukup |
| Cobra Lash | Dilepas bersama Unset Ring kedua | Setelah Herald of Plague cukup untuk clear |
| Intimidate | Charge Regulation | Tahap 5, karena butuh Atziri's Communion (258 Divine). Sampai saat itu Intimidate tetap dipakai |

### Passive

| Poin | Node | Efek |
|---|---|---|
| 12 | Ailment Chance 11882, 42460; **Intense Dose 46182**; Ailment Chance and Duration 33838, 64747; **Wasting 51213**; 1773, 40918, 36298, 8510, 13030; **Fast Acting Toxins 55** | Poison sekitar +27% |
| 1 | Jewel Socket 60735, di sebelah node 33838 | Emerald dengan Magnitude of Ailments, faster ailment, dan Attack Damage: sekitar +5% |
| 8 | Attribute 14262, 15671, 14267; Poison Damage 28976; Faster Poison 23374, 2500, 6030; **Building Toxins 15986** | Poison sekitar +15% |
| 1 | Jewel Socket 33989 | Sama seperti di atas |

Ganti Oblivion Ichor di socket 32671 dengan **Time-Lost Emerald** (notable di radius memberi Magnitude of Poison dan Magnitude of Ailments). Jewel milik Shadowonehit di socket itu memberi +13% sampai +17% di Drrewz.

### Ascendancy, poin 7–8

**Soul Collector,** lewat Life and Mana on Kill. Sumber poinnya Djinn Barya 4 lantai atau boss Trial of Chaos (cek di game).

### Gem

Level 19 di karakter level 84, level 20 di level 90.

## Tahap 4: level 90–99

Pindah ke tree dan pertahanan target. Lakukan bersama, karena saling membutuhkan.

1. **Helmet Energy Shield** (Ancestral Tiara, butuh level 80 dan 115 Intelligence), lalu **Subterfuge Mask** (10944, 33366, 55193) dan **The Soul Meridian** (23046, 36290, 21227, 52971).
2. **Baru setelah itu lepas node evasion** (Immaterial, Shimmering, Mindful Awareness, Shadewalk, dan jalurnya). Kalau dilepas duluan, Total EHP turun sekitar 30%.
3. **Boots armour/Energy Shield** dengan 35% Movement Speed, life, dan resistance, diisi 2x Soul Core of Tacati (26% chaos resistance) dan Bat Idol.
4. **Ring kedua** (Ruby Ring) dengan Adds Physical Damage, life, elemental resistance, dan chaos resistance. Target chaos resistance total 69%.
5. **Cluster dagger dan chaos:** Chakra of Impact (4 poin), Perandus Heirloom dan Blighted Blade (11 poin), Pure Chaos (8 poin), Wither Away (3 poin), Vile Wounds (2 poin).
6. **Jewel Socket** 53779, 47055, 22613, dan 42747, masing-masing diisi begitu dibuka. Yang murah dulu: Prism of Belief +3 Viper Strike, Megalomaniac, Heart of the Well.
7. **Coin Advanced Thaumaturgy** di kedua slot, setelah quality skill lain sudah tinggi. Di Drrewz sekarang coin ini masih lebih lemah.

### Urutan refund node lama

Dihitung dengan gear contoh tahap 2. Lepas dari atas, karena yang atas paling sedikit ruginya per poin:

| Node | Poin | Poison DPS | Total EHP |
|---|---|---|---|
| Strength 24958, Dexterity 41877 | 2 | 0% | -0,4% |
| Skill Speed 32545 | 1 | -1,4% | tetap |
| Critical Damage 38541, 34621, 44420, Strength 16705, Finish the Job | 5 | -9,4% | -0,4% |
| Attack Damage 42750, 37691 | 2 | -3,8% | tetap |
| Cluster Festering Wounds | 7 | -14,9% | tetap |
| Faster Poison 6078 | 1 | -2,2% | tetap |
| Cluster Stylebender | 3 | -8,6% | -0,7% |
| Infused Edge, Poison Duration 17589 | 2 | -6,0% | tetap |
| Critical Damage 20024, 44223, 630, 13419 | 4 | sekitar -12,5% | tetap |
| Cluster Staggering Palm dan Shatter Palm | 5 | -17,3% | tetap |
| Assassinate, Critical Damage 4157, 55088 | 3 | -10,5% | tetap |
| Dua cluster evasion | 10 | 0% | sekitar -30%, lepas setelah nomor 1 |

**Jangan refund semuanya sekaligus.** Dengan gear tahap 2, seluruh node baru memberi +108,5% Poison DPS, tapi melepas semua node lama menghabiskan seluruh kenaikan itu (akhirnya -10,4%, Total EHP -21,6%). Tree target baru menang setelah jewel, helmet, dan dagger-nya mendekati milik Shadowonehit. Hitung ulang di PoB tiap sebelum refund besar.

### Poin weapon set

Build target memakai 23 poin weapon set: cluster toxin aktif di set 1, dan 23 node lain di set 2 (Sanguine Rite, Vampiric Embrace, Vivisection, life, dan Intelligence). Drrewz belum memakainya sama sekali. Cek di layar passive apakah poin weapon set tersedia. Ini belum mendesak, karena node set 2 hanya aktif saat memakai set 2.

## Tahap 5: item mewah

Urut dari yang paling berguna untuk harganya:

| Item | Harga, 1 Januari 2027 | Kontribusi di build target |
|---|---|---|
| Jiquani's Soul Core of Severing | 18 Divine | +1 Strike |
| Uhtred's Omen, Uhtred's Augury | 12 dan 26 Divine | Level Withering Presence dan Berserk |
| Pale Sovereign's Demand | 45 Divine | 13,7% Poison DPS |
| Mageblood | 620 Divine | 31,1% Poison DPS |
| Raven-Touched Shard | 215 Divine | +50 all Attributes. Baru perlu kalau syarat gem 20 dan support tidak bisa dipenuhi dari tempat lain |
| Voices | 823 Divine | 12,3% Poison DPS |
| Atziri's Communion | 258 Divine | 4,4% Poison DPS dan 7,4% Total EHP |

## Jangan ditiru dulu

| Bagian build target | Kenapa menunggu |
|---|---|
| Tacati's Ire, Berserk | 0% tanpa Rage |
| Arakaali's Lust, Rageforged II | 0% dan +1,9% di Drrewz sekarang |
| Advanced Thaumaturgy | -1,9% di slot 1, -4,9% di slot 2 |
| Prism of Belief di bawah +3 | +1: -2,6%, +2: +4,1%, +3: +10,7% |
| Melepas Concentrated Area sekarang | -5,2% kalau diganti Swift Affliction II. Lebih baik pakai keduanya lewat socket ke-5 |
| Tree target lengkap | Dengan gear sekarang: hit -31%, Total EHP -17,4% |
| Low Tolerance | +27% di PoB, tapi angkanya palsu. Hanya berlaku untuk target yang belum Poisoned |
| Lethal Venom | Tidak dipakai build target, dan mematikan semua bonus +1 Poison |

## Cara kerja poison

- Magnitude dasar poison 20% dari physical dan chaos damage hit per detik. Elemental damage tidak dihitung. Poison menembus Energy Shield.
- **Yang menaikkan poison:** physical damage dagger, level skill, Magnitude of Poison dan Ailments, faster ailment, Critical Damage Bonus, dan debuff musuh (Withered, Despair, Intimidate).
- **Increased Chaos Damage tidak menaikkan poison.** Extra Chaos Damage menaikkannya, karena menambah hit.
- **Jumlah poison dibatasi 3** (dasar 1, +1 dual wielding, +1 coin). Stacking Toxins dan Building Toxins masing-masing menambah 1. Necrotic Poison tidak dihitung dalam batas ini.
- Poison dari crit jauh lebih kuat, dan hanya poison terkuat yang dihitung.
- **Jangan pasang support Impale di Viper Strike, Dagger Stab, atau Viper's Bite,** karena hit yang menancapkan Impale tidak bisa mencabutnya. Mencabut Impale dari musuh Poisoned memberi debuff Festering Wounds (poison 2% lebih kuat per stack, maksimal 20).

## Rotasi sekarang

Berlaku sampai tahap 3. Setelah Blasphemy terpasang, langkah Despair hilang.

**Boss dan rare**

1. Despair, lalu Intimidate. Ulangi tiap sekitar 8 detik.
2. War Banner kalau Glory penuh.
3. Shroud untuk masuk Stealth.
4. Ethereal Knives sekali dari dekat, selagi Stealth.
5. Viper Strike. Empat attack pertama setelah Ambush memicu Virulent Burst.
6. Viper's Bite setelah target di-highlight, lalu lanjut Viper Strike.
7. Ulangi dari Shroud saat Impale habis.

**Pack**

1. Intimidate dulu kalau kerumunannya besar (pertahanan).
2. Whispers of the Damned, Shroud, lalu Viper Strike ke musuh paling tebal.
3. Cobra Lash ke musuh yang sudah Poisoned. Viper's Bite dipakai sesudahnya, karena Necrotic Poison tidak disebarkan.
4. Musuh kecil cukup dengan Dagger Stab.

## Patokan dan batas

**Level gem dan Despair**

| Gem level | Level karakter | Despair mempan sampai musuh level | Intelligence untuk Despair |
|---|---|---|---|
| 14 (sekarang) | 58 | 72 (Waystone tier 8) | 103 (dimiliki: 117) |
| 15 | 64 | 74 | 113 |
| 16 | 66 | 76 | 116 |
| 17 | 72 | 78 | 126 |
| 18 | 78 | tanpa batas | 137 |

**Item level minimal untuk mod**

| Mod | Item level |
|---|---|
| Dagger: +2 / +3 / +4 Melee | 36 / 55 / 81 |
| Amulet: +2 / +3 Melee | 41 / 75 |
| Gloves: +2 Melee | 41 |
| Dagger: 110–134% / 135–154% / 155–169% increased Physical | 46 / 60 / 75 |

**Nilai tiap mod di Drrewz sekarang (Poison DPS)**

| Mod | Efek |
|---|---|
| +1 / +3 / +5 / +10 level melee | +6,1% / +20,5% / +37,2% / +89,4% |
| 25% / 50% Magnitude of Poison | +11,3% / +22,5% |
| 20% Magnitude of Damaging Ailments | +9,0% |
| Ailment 8% / 20% faster | +3,7% / +9,0% |
| 13% extra Chaos Damage | +6,1% |
| +20% quality semua skill | +18,5% |

**Batas lain**

- **Attribute** yang dibutuhkan sekarang: 67 Strength, 92 Dexterity, 103 Intelligence. Yang dimiliki: 92 / 108 / 117. Dari Strength itu, 24 berasal dari Chimeric Loop. Build target butuh 157 di ketiganya.
- **Mana:** tiap +1 level skill menambah sekitar 5 mana per detik. Pada +10 level pemakaiannya 99 per detik, hampir dua kali mana regen sekarang.
- **Energy Shield jangan sampai 0** selama Immaterial dan Shimmering masih dipakai. Keduanya butuh Energy Shield, dan sekarang sumbernya boots dan gloves (total 216).
- **Resistance:** fire 60%, cold 75%, lightning 71%, chaos 0% (22:39). Jumlahkan ulang tiap ganti gear.
- **Trade:** cari lewat Instant Buyout saja.

## Yang belum diverifikasi

- [x] **Keluhan mati dikeroyok hit physical.** Teratasi, dikonfirmasi user 2 Januari 2027.
- [x] **Gold untuk refund 8 node.** Selesai 1 Januari 2027. Jumlah gold-nya tidak dicatat.
- [ ] **Poin weapon set.** Belum dicek di game berapa yang tersedia dan bagaimana build target memakai set 2.
- [ ] **Jumlah socket dagger.** Kedua dagger target punya 2 socket dan Corrupted, sedangkan dagger Drrewz 1. Cari tahu apakah socket kedua hanya bisa didapat dari Corrupted.
- [ ] **Mana leech dan life leech.** Angkanya per detik tidak terbaca dari PoB. Uji di game apakah mana cukup melawan boss.
- [ ] **Eternal Rage dari amulet.** Kemungkinan tidak memakai Spirit. poe2db menulis level 12, sedangkan punya target level 20.
- [ ] **Spirit Blasphemy.** Angka 60 dari catatan lama (poe2db), di build target 45 setelah bonus.
- [ ] **Harga dagger, gloves, amulet, dan ring** di tahap 2–3 belum dicek di trade site. Harga Tacati's Ire juga belum ditemukan.
- [ ] **Syarat Trial** untuk poin ascendancy 5–8.
- [ ] **Into the Shadows** tidak dihitung PoB dan belum dicoba.
- [ ] **Ukuran hit musuh** di skenario physical berasal dari tabel PoB. Yang bisa dipegang perbandingannya, bukan angka mutlaknya.

## Sumber

- Build target: `shadowonehit.md`
- Semua angka: engine PoB (PoE2) 0.28.1 dari `01jan.xml` dan `Shadowonehit - poe2ninja.xml`, 1 Januari 2027. Kedua coin Drrewz ditambahkan, dan kondisi Energy Shield dinyalakan
- Harga: https://poe.ninja/poe2/economy/conquerorsofwraeclast, 1 Januari 2027
- Mekanik: https://poe2db.tw/us/Poison, https://poe2db.tw/us/Viper_Strike, https://poe2db.tw/us/Impale, https://poe2db.tw/us/Festering_Wounds, https://poe2db.tw/us/Despair, https://poe2db.tw/us/Blasphemy, https://poe2db.tw/us/Eternal_Rage, https://poe2db.tw/us/Absent_Amulet
- Item dan ascendancy: https://poe2db.tw/us/Morior_Invictus, https://poe2db.tw/us/Assassin, https://poe2db.tw/us/Into_the_Shadows, https://poe2db.tw/us/Soul_Collector, https://poe2db.tw/us/Perfect_Jewellers_Orb
- Riwayat dan sumber lama: `git show 5e210b7:upgrade.md`
