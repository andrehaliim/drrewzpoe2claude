# Drrewz — analisis build dan prioritas upgrade

Catatan ini dibuat dari snapshot `character.md` dan data poe2db. Isinya statis dan akan usang begitu karakter naik level atau ganti gear.

| | |
|---|---|
| Karakter | Drrewz, Shadow / Assassin |
| Level saat analisis | 44 |
| Versi game | 1.0.0c, league Conquerors of Wraeclast |
| Snapshot yang dipakai | `character.md`, 23 Desember 2026, 23:18 (build PoB `23des2.xml`) |
| Tanggal analisis | 23 Desember 2026 (analisis pertama 21 Desember 2026, level 35) |
| Pembaruan terakhir | 1 Januari 2027, 17:50, level 71 (import `01jan.xml`): life flask diganti ke Ultimate Life Flask (langkah 1 level 71 selesai). Sebelumnya 1 Januari 2027, 17:24, level 71: Woe Sanctuary (Dastard Armour) menggantikan Briskwrap, poin 13 rencana diambil, selisih evasion antara game dan PoB ditemukan penyebabnya, saran boots direvisi ke base evasion/Energy Shield, dan langkah berikutnya dihitung ulang. Sebelumnya 1 Januari 2027, 13:41, level 70: Viper Strike dan Viper's Bite level 15, Withering Presence level 14, mana flask diganti, 1 passive point dipakai sesuai poin 12 rencana, keluhan mati dikeroyok oleh hit pure physical dihitung, dan rencana defense serta rencana poison level 70 disusun. Sebelumnya 31 Desember 2026, 11:08, level 69 (import `31des.xml`): jewel Oblivion Ichor menggantikan Slaying Emerald, Heavy Swing dipasang di socket ke-4 Dagger Stab, 2 passive point dipakai sesuai poin 10–11 rencana, Cobra Lash dan Shroud level 14, dan langkah endgame dihitung ulang. Sebelumnya 30 Desember 2026, 00:15, level 67, masuk endgame (import `29des.xml`): 9 passive point dipakai sesuai poin 1–9 rencana 20 poin (Honed Blade, Infused Edge), Despair dan Intimidate level 14, Dagger Stab level 16, mana flask diganti, hitungan pindah ke musuh level 67 dengan penalty -60%, langkah endgame dihitung, dan body armour pengganti Briskwrap dibandingkan. Sebelumnya 28 Desember 2026, 23:43, level 65 (import `28des.xml`): 3 passive point level 62 dipakai (Intelligence, Finish the Job, Critical Damage), Despair level 13, Viper Strike level 14, War Banner level 13, kedua flask diganti, 3 passive point belum dipakai, dan rencana 20 poin dihitung. Sebelumnya 28 Desember 2026, 00:43, level 61 (import `27des.xml`): Spirit 100 dari Gemcrust Skull, Corpse Finger (Unset Ring) menggantikan Mind Loop, War Banner di slot skill baru, Clarity I di Withering Presence, dua poin ke Attack Speed dan Tenfold Attacks, dan catatan Glory dikoreksi. Sebelumnya 27 Desember 2026, 23:00, level 59 (import `27des.xml`): Intimidate menggantikan Blade of Night, Despair mengisi slot bekas Eclipse, Herald of Plague level 13, dan kandidat skill lain dibandingkan. Sebelumnya 27 Desember 2026, 22:27, level 59: 3 passive point dipakai (Attribute sebagai Strength dan dua Critical Damage), Eclipse tidak ada lagi di daftar skill, dan langkah berikutnya dihitung ulang. Sebelumnya 27 Desember 2026, 21:09, level 59: Eclipse menggantikan Shadow Extraction, Whispers of the Damned level 13, quest reward Mysterious Vial, 1 passive point belum dipakai, dan langkah berikutnya dihitung ulang. Sebelumnya 27 Desember 2026, 18:24, level 58 (import `act5-version1.xml`): 5 gear baru, socket ke-4 Viper Strike, 5 passive point, Body Rune, quality dagger 20%, Viper's Bite level 13, coin slot 1 baru, socket ke-4 Viper's Bite, dan prioritas dihitung ulang. Sebelumnya 26 Desember 2026, level 53 (import `26des.xml`, PoB 0.28.1): 6 passive point sudah dipakai dan prioritas dihitung ulang. Sebelumnya 24 Desember 2026, 19:36, level 51: amulet Tempest Clasp, Viper Strike level 12, dan prioritas yang dihitung ulang. Sebelumnya pukul 17:20, level 50: Dread Band, Cobra Lash, Ethereal Knives, rotasi baru, dan prioritas yang dihitung ulang. Sebelumnya di hari yang sama: support baru dan Leeching Toxins. Bagian lain masih analisis level 44. Juga di hari yang sama: coin slot 2 diganti coin +1 Poison, dan Temper Weapon dicatat sebagai cadangan. Sebelumnya 23 Desember 2026, malam: tree, dua ring, gloves, prioritas baru, dan koreksi soal crit. Bagian yang menyebut level 35, 39, atau 42 adalah catatan saat itu. |

## Kesimpulan

Build ini adalah Assassin dual dagger yang damage-nya sebagian besar dari poison: Poison DPS 74.734 berbanding Hit DPS 8.487 (PoB, level 71, melawan Pinnacle boss, dengan 3 stack Withered). Selama Despair dan Intimidate menempel di boss: 99.104 berbanding 9.336. Dengan War Banner ditancapkan juga: 133.930 berbanding 14.527.

- **Level 71 (1 Januari 2027, import 17:20): Woe Sanctuary terpasang** (Dastard Armour, 1 Exalted), lengkap dengan quality 20% dan dua rune. Dengan cara hitung yang sama seperti level 70, EHP melawan hit pure physical naik 2.963 ke 4.896 (+65%) dan Total EHP 5.392 ke 7.180 (+33%). Armour 0 ke 861, life 1.956 ke 2.260, dan cold resistance 68% ke 75%.
- **Energy Shield jangan sampai 0.** Dua passive (Immaterial dan Shimmering) memberi 30% increased Evasion Rating dan 3% increased Movement Speed hanya selama ada Energy Shield, dan satu-satunya gear yang memberinya adalah boots. Dengan kondisi itu dinyalakan di PoB, angkanya sama persis dengan panel di game: evasion 3.651, Total EHP 7.426, dan EHP physical 5.055. Karena itu boots berikutnya sebaiknya evasion/Energy Shield, bukan evasion murni.
- **Life flask baru terpasang (1 Januari 2027, 17:50).** Substantial Ultimate Life Flask of the Brewer, 1 Exalted: sekitar 2.248 life dalam 3 detik, berbanding 996 dalam 5 detik dengan flask lama.
- **Langkah berikutnya:** quality 20% di helmet, gloves, dan boots, Ring 2 untuk menutup fire dan lightning resistance, lalu dagger off hand. Rinciannya ada di "Langkah berikutnya (level 71)". Poin-poin di bawah ini adalah riwayat level 70 dan sebelumnya.
- **Level 70 (1 Januari 2027, import 13:41).** Dibanding level 69: Poison DPS 66.232 ke 73.868 melawan boss dan 47.589 ke 53.078 melawan musuh biasa (+11,5%), dari Viper Strike level 15 dan poin 12 rencana (Poison Damage kedua). Total EHP 5.360 ke 5.392 (+0,6%). Mana flask diganti dan tidak lagi memotong life.
- **Keluhan user (1 Januari 2027): gampang mati saat diserang banyak musuh sekaligus, dan damage yang masuk pure physical.** Penyebabnya terlihat di hitungan: armour 0, jadi hit physical masuk penuh. Melawan hit pure physical dari musuh level 70, EHP hanya 2.963, sekitar 55% dari Total EHP 5.392 yang ditampilkan PoB. Evade chance 30%, deflect chance 7%, dan peluang light stun 32% per hit rata-rata yang kena (rumus PoB).
- **Obatnya armour, bukan evasion tambahan.** Armour paling kuat justru melawan banyak hit kecil. Body armour hybrid (armour dan evasion) di base Dastard Armour menaikkan EHP physical 2.963 ke 5.497 melawan hit kecil (+86%) dan ke 4.426 melawan hit rata-rata (+49%), dan Total EHP ke 6.412 (+19%). Hardleather Coat, saran 30 Desember, hanya memberi +23% melawan physical, jadi saran itu direvisi.
- **Yang paling murah dikerjakan dulu:** Intimidate sebelum masuk kerumunan (damage musuh -10%, gratis), quality 20% di helmet, gloves, dan boots, dan life flask ke base Ultimate (pemulihan per detik 2,4 kali sekarang).
- **Rencana poison ("master of poison"):** Viper Strike gem level 16 (+6,1%), poin 13–16 sampai Material Solidification (+11,4%), socket ke-5 berisi Swift Affliction II (+23,9%, gem-nya tercatat masih disimpan), lalu dagger baru dengan "+Level of all Melee Skills" dan physical damage tier tinggi. Tiga langkah pertama bersama: Poison DPS 73.868 ke 108.158 melawan boss (+46%). Dengan dua dagger contoh menengah 158.201 (+114%), dan dengan dua dagger contoh bagus 247.234 (+235%).
- **Batas berikutnya untuk damage adalah mana.** Dengan War Banner, Viper Strike sudah memakai 55,4 mana per detik berbanding mana regen 54,2. Tiap +1 level skill menambah sekitar 5 mana per detik.
- Rincian level 70 ada di "Langkah level 70 (1 Januari 2027)". Poin-poin di bawah ini adalah riwayat level 69 dan sebelumnya.
- **Level 69 (31 Desember 2026, import 11:08).** Dibanding level 67: Poison DPS 59.112 ke 66.232 melawan boss (+12,0%) dan 41.359 ke 47.589 melawan musuh biasa (+15,1%), Total EHP 5.289 ke 5.360 (+1,3%). Dua poin baru dipakai untuk poin 10 dan 11 rencana.
- **Jewel dan Heavy Swing terpasang (31 Desember 2026).** Oblivion Ichor (11% Magnitude of Poison, 16% Critical Damage Bonus) menaikkan Poison DPS 59.112 ke 63.108 melawan boss (+6,8%) dan 41.359 ke 45.345 melawan musuh biasa (+9,6%). Bersama Heavy Swing di socket ke-4, Hit DPS Dagger Stab 20.874 ke 26.185 melawan boss (+25%) dan 16.020 ke 20.325 melawan musuh biasa (+27%).
- **Level 67, masuk endgame (30 Desember 2026, import 00:15).** 9 passive point dipakai persis sesuai poin 1–9 rencana 20 poin, sampai Honed Blade dan Infused Edge. Poison DPS 47.640 ke 59.112 melawan boss (+24,1%) dan 36.788 ke 41.359 melawan musuh biasa (+12,4%), sama dengan perkiraan rencana. Despair dan Intimidate sudah level 14.
- **Hitungan sekarang memakai config endgame:** musuh level 67 (setara Waystone tier 3) dan penalty -60%. Total EHP 5.360. Angka 6.263 di level 65 memakai musuh level 60 dan penalty -50%, jadi tidak sebanding. Dengan config lama, Total EHP di level 67 adalah 6.377.
- **Titik terlemah sekarang defense, bukan damage.** Fire 71%, cold 68%, lightning 66%, dan chaos 0%. Total EHP juga turun per tier Waystone: 5.360 di tier 3, 5.038 di tier 8, dan 4.688 di tier 15, dan evade chance turun dari 32% ke 23%.
- **Upgrade defense terbesar: ganti Briskwrap** dengan body armour rare di base Hardleather Coat (saran 30 dan 31 Desember 2026, **direvisi 1 Januari 2027** ke Dastard Armour). Total EHP 5.360 ke 6.513 (+22%) dengan contoh hemat dan 7.805 (+46%) dengan contoh bagus. Briskwrap dipakai sejak act 4 dan tidak punya mod life.
- **Yang paling murah dikerjakan dulu:** quality semua armour ke 20% (Total EHP +5,5%), dan menutup ketiga resistance ke 75% (Total EHP +8,9%).
- **Damage berikutnya:** poin 12 rencana, yaitu Poison Damage kedua (Poison DPS +4,7% dengan 1 poin), dan Viper Strike ke gem level 16 (+13,0%, level 15: +6,5%).
- **Despair level 14 mempan sampai musuh level 72, yaitu Waystone tier 8.** Level 15 butuh 113 Intelligence dan level 16 butuh 116, sekarang 112. Satu node Dexterity diganti ke Intelligence sudah cukup untuk level 16. Rinciannya ada di langkah endgame.
- Langkah level 69 ada di "Langkah level 69, endgame (31 Desember 2026). Riwayat". Poin-poin di bawah ini adalah riwayat.

- **Riwayat level 65 (28 Desember 2026, import 23:43):** 3 passive point belum dipakai waktu itu, dan rencana 20 poin dihitung: Honed Blade, Infused Edge, Poison Damage, Material Solidification, lalu Critical Damage. Perkiraan akhirnya Poison DPS +66% melawan boss dan +52% melawan musuh biasa, tanpa node mana dan tanpa mengurangi defense. Rinciannya ada di "Rencana 20 poin dari level 65". Poin 1–9 sudah diambil di level 67.
- **3 poin level 62 sudah dipakai (import 15:19):** Attribute (Intelligence), Finish the Job, dan Critical Damage. Intelligence jadi 92, jadi Despair bisa naik ke level 13. Viper Strike juga sudah level 14 (Poison DPS +6,3%).
- **Socket ke-4 Dagger Stab sudah terbuka** (skill level 15, sekarang 16). Diisi Heavy Swing 31 Desember 2026.

- **War Banner terpasang (28 Desember 2026, import 00:43).** Quest act 5 memberi Gemcrust Skull (+40 to Spirit, total 100). Corpse Finger (Unset Ring, 1 Exalted) menggantikan Mind Loop supaya ada slot skill untuk War Banner, dan 10 Spirit sisanya dipakai Clarity I di Withering Presence. Selama banner ditancapkan, Poison DPS +36% melawan boss dan +35% melawan musuh biasa, dan hit +57%. Rinciannya ada di "Susunan support gem".
- **Paket 27 Desember 2026 sudah terpasang.** Poison DPS 15.213 ke 39.950 (+163%, termasuk coin baru), Total EHP 2.789 ke 5.470 (+96%), dan ketiga elemental resistance sekarang 75%. Di level 65 Total EHP 6.263.
- **Chaos resistance masih 0%.** Penalty endgame -60% sudah berlaku sejak level 67, jadi fire 71%, cold 68%, dan lightning 66%. Gear tidak berubah sejak Mind Loop dilepas.
- **3 passive point sudah dipakai (27 Desember 2026, import 22:26).** Attribute (Strength) dan dua Critical Damage: Poison DPS 39.950 ke 42.721 (+6,9%), Strength 53 ke 58. Poin level 60 dan 61 sudah dipakai untuk Attack Speed dan Tenfold Attacks (import 28 Desember 2026, 00:43).
- **Despair dan Intimidate terpasang (27 Desember 2026, import 23:00).** Eclipse dan Shadow Extraction di-reshape kembali jadi Uncut Skill Gem, dan Blade of Night dilepas. Dengan kedua debuff aktif, Poison DPS 42.721 ke 56.651 melawan boss (+33%) dan 32.960 ke 51.231 melawan musuh biasa (+55%), dan Total EHP 5.810 ke 6.456 (+11%). Rinciannya ada di "Susunan support gem".
- **Attribute (level 69 dan 70):** sisa 13 Strength (12 support merah butuh 60), 11 Dexterity, dan 9 Intelligence. Despair level 14 dan Withering Presence level 14 butuh 103 Intelligence, Herald of Plague level 13 butuh 92 Dexterity, dan Intimidate level 14 butuh 57 Strength dan 57 Dexterity.
- Poin-poin di bawah ini adalah riwayat sampai level 53.

- **6 passive point sudah dipakai (26 Desember 2026).** Poison DPS naik 29% melawan boss (11.702 ke 15.122) dan 32% melawan musuh biasa (9.272 ke 12.234). Rinciannya ada di "Passive tree".

- Dagger, tree, kedua ring, gloves, dan amulet sudah beres. Dalam satu hari di level 44, Poison DPS naik 83% dan Total EHP naik 58%.
- Pada 24 Desember 2026, Leeching Toxins, support baru, dan quality Viper Strike menaikkan Poison DPS 67%, dari 4.459 ke 7.448. Poin level 50 menambah lagi ke 7.758, dan ring Dread Band ke 8.507. Tempest Clasp, Viper Strike level 12, dan poin level 51 membawanya ke 10.387. Viper Strike level 13 dan quality 20% menaikkannya lagi ke 11.702 (level 53).
- **Susunan skill baru:** Cobra Lash menggantikan Pestilent Volley untuk menyebarkan poison, dan Ethereal Knives menancapkan Impale untuk boss dan rare.
- Yang paling mendesak sekarang: rune fire resistance di Victory Touch, karena fire tinggal 34%. Sesudah itu helmet dengan life, fire, dan chaos resistance. Untuk damage: poin level berikutnya, lalu Viper Strike gem level 14 di karakter level 58.
- Titik terlemah adalah chaos resistance (0%), lalu fire resistance (34%).
- **Attribute sedikit lebih longgar** berkat tiga tattoo dari quest: Strength 49 dari 40, Dexterity 83 dari 74, Intelligence 75 dari 65. Tetap cek sebelum mengganti gear.
- Slot gear yang masih lemah: helmet dan boots.
- Coin slot 2 sudah beres (24 Desember 2026): coin +1 Poison menaikkan Poison DPS 19% melawan boss dan 22% melawan musuh biasa.

### Update PoB 0.27.0 ke 0.28.1

- Angka build ini sama persis di kedua versi (Viper Strike, Dagger Stab, Total EHP).
- Data tree sekarang versi 1.0.1. Node yang sudah diambil tidak berubah. Perubahannya kebanyakan di node elemental dan trap.
- Data Cobra Lash sekarang versi 1.0.1, sama dengan tooltip di game.
- Bug durasi Swift Affliction diperbaiki, tapi hasil Viper Strike tidak berubah. Concentrated Area tetap lebih baik.
- Prospero's Coin masih tidak ikut ter-import. Tambahkan sendiri supaya angka PoB sama dengan catatan ini.

## Cara kerja poison (patch 1.0.0c)

- Poison memberi chaos damage over time selama 4 detik secara default dan menembus Energy Shield.
- **Critical Damage Bonus berpengaruh besar ke poison (koreksi 23 Desember 2026).** Poison dari crit jauh lebih kuat, dan hanya poison terkuat yang dihitung selama jumlahnya dibatasi. Saat menyerang terus-menerus, poison dari crit itu yang mendominasi. Di PoB, tiap 15% Critical Damage Bonus menambah sekitar 5% Poison DPS. Di fight pendek pengaruhnya lebih kecil, karena belum tentu sempat crit.
- Magnitude dasar poison adalah 20% dari physical dan chaos damage hit per detik. Elemental damage tidak ikut dihitung.
- Viper Strike: 120% more Magnitude of Poison. Saat dual wielding, kedua senjata memukul terpisah dengan 30% less damage, dan target bisa terkena +1 Poison dari skill ini.
- Necrotic Poison tidak dihitung dalam batas jumlah poison pada target.
- **Increased Chaos Damage tidak menaikkan poison build ini (dihitung 28 Desember 2026).** Menurut poe2db, magnitude poison diambil dari physical dan chaos damage hit sebelum mitigasi, dan tidak dipengaruhi lagi oleh modifier damage yang kamu berikan. Hit Viper Strike di PoB tidak memuat chaos damage, jadi node Chaos Damage memberi 0% untuk poison maupun hit. Yang menaikkan poison: physical damage hit, Magnitude of Poison, Critical Damage Bonus, dan debuff di musuh (Withered, Despair, Intimidate).
- **Batas jumlah poison di PoB: 3 untuk Viper Strike di build ini** (dasar 1, +1 saat dual wielding, +1 dari coin). Serangan terus-menerus memasang sekitar 13 poison per durasi (1,65 serangan per detik, dua dagger, 4,06 detik), jauh di atas batas itu. Jadi Poison Duration dan attack speed tidak menambah jumlah poison yang dihitung. Kenaikannya di PoB hanya dari peluang lebih besar bahwa tiga poison terkuat berasal dari crit dan roll tinggi.

### Impale dan Festering Wounds

- Impale menyimpan 30% physical damage dari hit yang menancapkannya. Satu target menampung maksimal 20.
- **Satu hit mencabut satu Impale**, bukan semuanya sekaligus. Tidak ditemukan aturan bahwa Ambush mencabut lebih banyak.
- Mencabut Impale dari musuh yang ter-poison memberi 1 stack debuff Festering Wounds: poison 2% lebih kuat per stack, maksimal 20 stack (40% more), 8 detik per stack.
- Debuff ini beda dengan passive Festering Wounds, yang memberi 20% increased Poison Duration dan 1% increased Magnitude of Poison per Impale di target.
- Hit yang bisa menancapkan Impale tidak bisa mencabutnya. **Jangan pasang support Impale di Viper Strike, Dagger Stab, atau Viper's Bite.**
- Bonus debuff ini belum masuk angka Poison DPS di catatan ini.

## Yang sudah bagus

- **Support Viper Strike tepat.** Deadly Poison II memberi 100% more poison magnitude (dengan 30% less hit damage), Concentrated Area memberi 30% more area damage yang juga menaikkan poison (dengan 50% less area), dan Brutality II menaikkan physical damage yang jadi dasar poison.
- **Whispers of the Damned cocok dengan poison.** Poison adalah chaos damage, jadi ikut tersebar ke musuh yang ter-link (25% dari damage). Attack yang di-empower mendapat sekitar 37% damage as extra chaos, yang ikut menaikkan poison.
- **Herald of Plague** sejak 1.0.0 menyebarkan semua poison biasa saat musuh mati, bukan hanya yang terkuat.
- **Briskwrap** (dilepas 1 Januari 2027, diganti Woe Sanctuary) pas untuk build ini: deflection rating dari evasion (hit yang ter-deflect berkurang 40%), plus flask charge dan Frenzy Charge dari corpse. **Di endgame sudah tertinggal** (30 Desember 2026): evasion-nya rendah dan tidak ada life, lihat "Body armour pengganti Briskwrap". **Sejak 1 Januari 2027 pengganti yang disarankan Dastard Armour** (armour dan evasion), karena Briskwrap tidak memberi armour, lihat "Langkah level 70 (1 Januari 2027)".
- **Cobra Lash cocok dengan poison** (menggantikan Pestilent Volley, 24 Desember 2026). Proyektil yang kena musuh ter-poison menyebarkan poison biasa musuh itu ke target berikutnya. Satu proyektil bisa chain sampai 7 kali (2 ditambah 5), dan sekali lempar ada 3 proyektil. Skill ini sendiri tidak bisa memberi poison, jadi dipakai setelah Viper Strike.
- **Ethereal Knives mengisi Impale dengan cepat.** Sekali lempar ada 14 pisau dengan 2 Impale per hit, jadi 10 pisau yang kena sudah cukup untuk 20 stack.
- **Cold dan lightning resistance aman** di level 53: keduanya 75%. Fire tinggal 34% dan chaos 0%, lihat "Prioritas upgrade".

## Susunan support gem

### Perubahan 28 Desember 2026, 00:43 (level 61): War Banner, Corpse Finger, dan Clarity I

Quest act 5 memberi Gemcrust Skull (+40 to Spirit), jadi Spirit 60 ke 100. Slot skill sudah penuh, jadi Mind Loop diganti Unset Ring kedua supaya tidak ada skill yang dilepas. Angka dari PoB 0.28.1, melawan musuh level 60 dengan 3 stack Withered.

| Yang dipasang | Spirit | Efek di PoB |
|---|---|---|
| War Banner (level 7, dari Uncut Spirit Gem VII) dengan Prolonged Duration II | 30 | Selama banner ditancapkan: Poison DPS 43.394 ke 58.919 melawan boss (+36%) dan 33.455 ke 45.266 melawan musuh biasa (+35%), Hit DPS 5.968 ke 9.370 (+57%), attack speed 1,65 ke 1,98 per detik. Durasi banner 10 ke 13,5 detik |
| Clarity I di Withering Presence | 10 | Bersama Corpse Finger: mana regen 37,4 ke 47,8 per detik |
| Corpse Finger (Unset Ring, 1 Exalted), menggantikan Mind Loop | — | +1 slot skill. Life -15, mana -25, evasion +70, resistance tetap 75% semua (81 / 78 / 76 sebelum batas maksimal) |

- **Bersama Despair dan Intimidate:** Poison DPS 78.131 melawan boss dan 70.358 melawan musuh biasa, dibanding 56.651 dan 51.231 di import 23:00 (+38% dan +37%).
- **Tanpa banner** Poison DPS hampir sama dengan import 23:00 (57.544 berbanding 56.651 melawan boss). Hilangnya Adds 3 to 7 Physical Damage to Attacks dari Mind Loop tertutup oleh node Attack Speed dan Tenfold Attacks.
- **Koreksi soal Glory.** Catatan lama menyebut banner sulit terisi di boss. Menurut poe2db, musuh Unique selalu punya 20 Power, dan tiap hit attack memberi Glory sebesar Power musuh (maksimal sekali per 0,5 detik per musuh). Setelah dipotong 50% untuk banner ini, tiap hit ke boss memberi 10 Glory, jadi sekitar 10 hit sampai 100. Banner juga tetap mengumpulkan Glory selama ditancapkan. Belum dicocokkan di game.
- **Mana:** dengan banner, Viper Strike memakai sekitar 47,5 mana per detik, hampir sama dengan mana regen 47,8. Itu sebabnya 10 Spirit sisanya dipakai Clarity I, bukan Precision I (hit chance melee sudah 100%).
- **Yang perlu dicek di game:** berapa hit sampai Glory penuh di boss, dan apakah menancapkan banner membatalkan Stealth dari Shroud. Kalau ya, tancapkan sebelum Shroud.
- **Pilihan Spirit yang kalah:** Wind Dancer (30 Spirit, 10% more Evasion per stage sampai 3 stage, hilang saat kena hit) sebagai pilihan defensif, Attrition (hit ke Rare dan Unique naik 1% per 2 detik), dan Vitality I di Herald of Plague (20 Spirit, life regen 1% per detik). Blasphemy, Cloak of Darkness, dan Grim Bargain butuh 60 Spirit.
- **Kalau salah satu Unset Ring dilepas,** satu skill ikut hilang. Yang paling pantas dikorbankan adalah Intimidate (+8,7% poison), bukan War Banner (+36%).
- **Unset Ring lain yang dicek** (Instant Buyout, 28 Desember 2026): Blood Band (5 Exalted, 133 life), Kraken Knuckle (7 Exalted, 132 life, all resistance 15% dan lightning 23%, pilihan kalau butuh resistance untuk penalty -60%), Damnation Band (11 Exalted, Adds 6 to 10 Physical Damage to Attacks), dan Sorrow Spiral (2 Chaos, Adds 10 to 17 Physical Damage to Attacks, 137 life). Di urutan harga trade site, 1 Chaos lebih mahal dari 11 Exalted.

### Perubahan 27 Desember 2026, 23:00 (level 59): Despair dan Intimidate

Eclipse dan Shadow Extraction di-reshape kembali jadi Uncut Skill Gem (dikonfirmasi user), dan Blade of Night dilepas. Susunan baru terlihat di import 23:00. Angka dari PoB 0.28.1, melawan musuh level 60 dengan 3 stack Withered.

| Skill | Support | Efek di PoB |
|---|---|---|
| Intimidate (level 13), menggantikan Blade of Night | Efficiency II, Magnified Area II | Mana cost 49 ke 38, radius 4 ke 4,8 meter. Debuff-nya: Poison DPS +8,7%, hit +10%, Total EHP +11% |
| Despair (level 12), di slot bekas Eclipse | Focused Curse, Efficiency II | Mana cost 84 ke 61, jeda sebelum curse aktif 50% lebih pendek. Poison DPS +22% melawan boss, +43% melawan musuh biasa |

- **Bersama:** Poison DPS 42.721 ke 56.651 melawan boss (+33%) dan 32.960 ke 51.231 melawan musuh biasa (+55%).
- **Intimidate:** musuh menerima 10% increased damage dan memberi 10% reduced damage selama 8 detik. Efeknya sama di semua level gem, jadi level 13 hanya menaikkan damage shockwave, mana cost, dan requirement (51 Strength, 51 Dexterity).
- **Tidak ada support yang memperkuat debuff Intimidate**, jadi kedua socket dipakai untuk mana cost dan radius. Socket ketiga tidak perlu dibuka.
  - Cooldown Recovery II tidak perlu: cooldown-nya 7,0 detik di PoB, lebih pendek dari durasi debuff 8 detik.
  - Tireless, Brutality II, dan support serangan lain hanya memengaruhi shockwave (sekitar 900 damage per hit).
  - Echoing Cry membuat skill baru bisa dipakai setelah bergerak 10 meter.
  - Raging Cry memberi Rage dan Corrupting Cry I memberi Corrupted Blood (dengan 30% less area). Build ini tidak memakai keduanya.
- **Despair memakai Efficiency II, bukan Prolonged Duration II**, karena mana lebih sempit daripada durasi: Whispers of the Damned 79, Despair 61, Intimidate 38, Shroud 35, sedangkan Viper Strike saja memakai sekitar 37 mana per detik, setara mana regen (37,4 per detik).
- **Batas level musuh untuk Despair (poe2db):** gem level 12 sampai musuh level 61 (82 Intelligence), level 13 sampai 66 (92), level 14 sampai 72 (103), level 15 sampai 74 (113), level 16 sampai 76 (116), level 17 sampai 78 (126), level 18 ke atas tanpa batas (137). Melawan boss level 60, level 13 memberi angka yang sama dengan level 12.
- **Strength:** 10 support merah butuh 50, dan gem Intimidate level 13 butuh 51. Strength sekarang 58.

**Kandidat lain yang dihitung dan tidak dipakai**

Dihitung dari import 22:27 dengan gem level 13, melawan Pinnacle boss level 60 dengan 3 stack Withered. Dasarnya Poison DPS 42.721.

| Kandidat | Hasil di PoB | Keputusan |
|---|---|---|
| Shadow Assault dengan Brutality II dan Heavy Swing | Hit DPS 3.480, Shade Dash 4.483 per hit. Blade of Night: 3.653 | Kalah dari Intimidate, yang menaikkan semua damage |
| Poison Trap dengan Deadly Poison II dan Brutality II | 10.411 damage per poison, dibanding 179.195 dari Viper Strike | Tidak dipakai |
| Blade Vortex | 96 damage per hit pisau. PoB tidak menghitung poison dari pisaunya | Tidak dipakai |
| Whirling Blades | 588 damage per pisau, 20 proyektil, mana cost 37 | Tidak dipakai, tugasnya sama dengan Ethereal Knives |
| Nightmare | Butuh 100 Glory, Shade Whip 1.617 DPS | Tidak dipakai |
| Jagged Edge, menggantikan Withering Presence | Poison DPS 44.244 (+3,6%) dengan 14 shard, 40.696 (-4,7%) dengan 7 shard | Tidak dipakai |
| War Banner (sudah ditancapkan), menggantikan Withering Presence | Poison DPS 50.999 (+19%), musuh biasa 39.206 (+19%) | Tidak perlu lagi, lihat baris berikutnya |
| War Banner (sudah ditancapkan), menggantikan Herald of Plague | Poison DPS 58.648 (+37%), Hit DPS 9.009 | **Terpasang 28 Desember 2026** tanpa melepas apa pun, lewat Spirit dari Gemcrust Skull dan slot dari Corpse Finger |

- Angka di tabel ini dihitung tanpa Despair dan Intimidate.
- **War Banner** butuh 30 Spirit. Bonusnya hanya ada selama banner ditancapkan, dan banner butuh Glory. Aura-nya sama di semua level gem, dan level gem hanya menambah radius (4,8 meter di level 7, 5,4 meter di level 13). Requirement level 7: 24 Strength dan 24 Dexterity. Catatan sebelumnya bahwa banner sulit terisi di boss ternyata salah, lihat "Koreksi soal Glory" di atas.
- **Sisa uncut gem** (screenshot 27 Desember 2026 dikurangi yang terpakai, perkiraan dan belum dicek di game): Uncut Skill Gem XI ×1, X ×2, IX ×3, VIII ×1, VII ×2, VI ×5, IV ×1, III ×3. Uncut Support Gem IV ×8, III ×2, II ×3, I ×4. Uncut Spirit Gem XII, VII ×3, VI, V, IV, dengan anggapan level XIII dipakai untuk Herald of Plague, satu level VII untuk War Banner, dan satu Uncut Support Gem I untuk Clarity I. Kalau Prolonged Duration II di War Banner dibuat dari uncut baru, Uncut Support Gem III tinggal 1.

### Level 53 (support tidak berubah sejak 24 Desember 2026). Riwayat

Sejak itu Viper Strike dan Viper's Bite mendapat socket ke-4 berisi Heavy Swing, Shadow Extraction dan Blade of Night dilepas, dan Intimidate serta Despair dipasang. Susunan terbaru ada di tabel Skill di `character.md`.

Sudah terpasang semua, terlihat di import 25 Desember 2026. Susunannya sama dengan level 50, dan efek di tabel dihitung saat support itu dipasang (level 49–50). Yang tebal adalah support yang baru dipasang 24 Desember 2026. Untuk Viper Strike dan Dagger Stab, tiap slot sudah diuji dengan semua support tier 1 sampai 4. Di Viper Strike tidak ada yang menghasilkan Poison DPS lebih tinggi. Di Dagger Stab yang lebih tinggi hanya Heavy Swing (+10%), Rapid Attacks II (+4%), Chaos Attunement (+3%), dan Close Combat I (+1%), semuanya di slot Rapid Attacks I, selain Hit and Run. Skill lain hanya diuji dengan kandidat terpilih.

| Skill | Support | Efek di PoB |
|---|---|---|
| Viper Strike | **Deadly Poison II**, Brutality II, **Concentrated Area** | Poison DPS +13%, hit +28% |
| Viper's Bite | **Deadly Poison II**, Brutality II, **Concentrated Area** | Poison serpent +21%, mana 38 ke 32 |
| Dagger Stab | Brutality II, **Concentrated Area**, Rapid Attacks I | Hit +18% |
| Shadow Extraction | **Brutality II**, **Concentrated Area** | Hit +83% (sebelumnya kosong) |
| Shroud | **Efficiency II**, Conceal, **Cooldown Recovery II** (socket ketiga baru) | Cooldown 7,9 ke 5,8 detik, mana cost sekarang 39 |
| Whispers of the Damned | **Magnified Area II**, **Prolonged Duration II**, Tireless | Radius 6,9 ke 7,2 meter, durasi 9,2 ke 9,6 detik |
| Cobra Lash | **Chain II**, Rapid Attacks I, **Multishot II** (socket ketiga dari Lesser Jeweller's Orb) | 1 ke 3 proyektil, +2 chain, attack speed 2,97 ke 2,38 karena Multishot II |
| Ethereal Knives | **Impale**, **Rapid Attacks II** | 1 ke 2 Impale per hit (tooltip game) |
| Blade of Night | Rapid Attacks I, Brutality II | tetap |

- **Kekurangan Concentrated Area:** radius Virulent Burst turun dari 1,6 ke 1,1 meter, dan serpent dari 2,0 ke 1,4 meter. Belum dinilai rasanya saat clear.
- **Kalau clear terasa sempit:** pasang lagi Swift Affliction II di Viper Strike. Poison DPS boss jadi 14.308 (-5%) dan Hit DPS 1.863 (-27%), dihitung di level 53, tapi area kembali penuh. Simpan gem Swift Affliction II, Chaos Attunement, Close Combat I, dan Deadly Poison I.
- **Deadly Poison I tidak lebih baik.** Teks gem di game menyebut 25% less Damage with Hits, sama dengan PoB. Dengan Deadly Poison I, Poison DPS boss 14.075, dibanding 15.122 dengan Deadly Poison II (level 53).
- **Cobra Lash terasa lambat?** Lepas Multishot II dulu. Penalti damage dari Chain II dan Multishot II tidak penting, karena tugasnya menyebarkan poison.
- **Sisa Uncut Support Gem** (screenshot terbaru 24 Desember 2026 dikurangi empat yang terpakai): level 1 ada 4, level 2 ada 2, level 3 ada 3, level 4 ada 1. Rencana di bawah belum dikerjakan dan semuanya opsional. Kapasitas support masih cukup.
- Persentase di tabel rencana dihitung melawan musuh biasa, kecuali Heavy Swing (musuh biasa sampai boss).

| Uncut | Rencana | Efek di PoB |
|---|---|---|
| Lv 4, opsional | Dagger Stab: Rapid Attacks II, ganti Rapid Attacks I | Hit +4%, dan Impale tercabut lebih cepat |
| Lv 4, alternatif | Dagger Stab: Heavy Swing, ganti Rapid Attacks I | Hit +7–10%, tapi attack speed 2,98 ke 2,36 |
| Lv 2, kalau trap dipakai | Shrapnel Trap: Brutality II di socket kosong | Damage +19% |
| Lv 2, kalau trap dipakai | Conduit: Elemental Armament II | Damage +25% |
| Lv 1, kalau skill dipakai | Blade of Night: Concentrated Area, ganti Rapid Attacks I | Hit +17% |

- Hit and Run terlihat tinggi di PoB, tapi skill baru bisa dipakai setelah bergerak 10 meter. Jangan dipakai.

### Riwayat: 22 Desember 2026, level 39

Yang tebal adalah support baru saat itu.

| Skill | Sebelum | Sekarang |
|---|---|---|
| Viper Strike | Deadly Poison I, Swift Affliction II, Bursting Plague | Deadly Poison I, Swift Affliction II, **Brutality II** |
| Viper's Bite | Brutality II, Execute I | Brutality II, **Deadly Poison I**, **Chaos Attunement** |
| Whispers of the Damned | Magnified Area I, Prolonged Duration I | Magnified Area I, Prolonged Duration I, **Tireless** |
| Shroud | Conceal, Momentum | Conceal, **Efficiency I** |
| Pestilent Volley | kosong | **Rapid Attacks I**, **Encroaching Ground** |
| Shadow Extraction | Brutality II | kosong (2 socket) |
| Dagger Stab | Brutality II, Close Combat I, Rapid Attacks I | tetap |
| Blade of Night | Rapid Attacks I, Brutality II | tetap |
| Shrapnel Trap | Magnified Area I, Find Weakness | tetap (1 socket kosong) |
| Ethereal Knives | kosong | tetap kosong (2 socket) |
| Herald of Plague | kosong | tetap kosong (2 socket) |

- **Import 23 Desember 2026, 23:18 (level 44) cocok dengan tabel ini.** Chaos Attunement di Viper's Bite sudah terpasang lagi.
- Saat itu dua Lesser Jeweller's Orb dipakai untuk socket ketiga Viper's Bite dan Whispers of the Damned.
- Perkiraan PoB untuk Viper Strike: Poison DPS 963 ke 1.303 (+35%), Hit DPS 200 ke 241, mana cost tetap 18.
- Perkiraan PoB untuk Viper's Bite: poison dari serpent naik sekitar 56%, hit turun sekitar 4%, mana cost 32 ke 35. Angka serpent hanya untuk membandingkan support, bukan DPS sebenarnya.
- Mana cost lain di PoB: Shroud 41 ke 24, Whispers of the Damned 50 ke 60.
- Simpan gem Bursting Plague. Kalau clear terasa lebih lambat, pasang lagi di Viper Strike menggantikan Brutality II.

## Masalah, urut dari yang paling berpengaruh

1. **Kedua dagger. Sudah beres.** Physical damage senjata adalah pengali utama poison. Lightning atau cold damage di dagger tidak menambah poison sama sekali.
2. **Skill terlalu menyebar.** Ada empat paket sekaligus: poison, Darkness dan Shade (Blade of Night, Shadow Extraction), impale (Ethereal Knives), dan trap (Shrapnel Trap, sekarang ditambah Conduit). Hanya poison yang didukung gear. Impale sekarang punya peran jelas, karena mencabutnya memperkuat poison. Kalau butuh slot lagi, Shadow Extraction yang paling pantas dilepas (Hit DPS sekitar 1.150). **Paket Darkness dan Shade sudah dilepas semua 27 Desember 2026** (Shadow Extraction, Eclipse, Blade of Night), diganti Despair dan Intimidate yang memperkuat poison.
3. **Support yang terbuang. Sudah beres 22 Desember 2026.** Momentum di Shroud, Execute I di Viper's Bite, dan socket kosong Pestilent Volley sudah diganti atau diisi.
   - Socket kosong Herald of Plague memang sebaiknya dibiarkan. Support-nya butuh Spirit tambahan (Precision I 10, Herbalism I 15, Vitality I 20), sedangkan 30 Spirit baru dari Gemrot Skull lebih berguna untuk Withering Presence.
   - Socket Viper's Bite yang kosong di import level 42 sudah terisi lagi.
   - Socket kosong lainnya sekarang (level 53) ada di Shrapnel Trap (1) dan Conduit (3). Tidak ada yang berhubungan dengan poison, jadi tidak mendesak.
4. **Boots tanpa movement speed.** Sudah beres: Glyph Urge memberi 20% increased Movement Speed.
5. **Gloves, ring, dan amulet lemah. Sudah beres.** Gloves dan ring 23 Desember 2026, amulet 24 Desember 2026 (Tempest Clasp).
6. **Attribute pas-pasan sejak Tempest Clasp dipasang. Lebih longgar sejak tiga tattoo quest (+5 masing-masing).** Amulet lama memberi 21 Dexterity dan 9 Strength. Satu node Intelligence dan satu node Strength sudah diganti ke Dexterity supaya Herald of Plague tetap aktif.
   - **Strength 49 dari 40:** pengganti Onslaught Twine (+17) harus memberi minimal 8 Strength.
   - **Dexterity 83 dari 74 (Herald of Plague):** pengganti Corpse Edge (+16) harus memberi minimal 7 Dexterity, dan pengganti Briskwrap (+21) minimal 12.
   - **Intelligence 75 dari 65 (Withering Presence):** pengganti Havoc Slicer atau Skull Visage (masing-masing +17) harus memberi minimal 7 Intelligence.
   - Sisa yang bisa digeser lewat node attribute: 2 node Intelligence, atau 1 node Strength, atau 1 node Dexterity (+5 per node ke attribute lain). Kapasitas support ikut berubah, jadi cek panel skill sebelum menambah support.
7. **Mati dikeroyok oleh hit physical (keluhan user, 1 Januari 2027). Sebagian teratasi di level 71:** Woe Sanctuary memberi armour 861 dan EHP physical 4.896 dengan cara hitung yang sama. Belum dikonfirmasi user saat main. Kondisi sebelumnya: armour 0, jadi hit physical yang tidak meleset masuk penuh: EHP melawan hit pure physical 2.963, berbanding Total EHP 5.392. Pemulihan juga lambat (life flask 153 life per detik, tanpa leech; flask sudah diganti 1 Januari 2027). Rencananya ada di "Langkah level 70 (1 Januari 2027)".

## Ascendancy

Diperbarui 23 Desember 2026, level 42, setelah Trial of Chaos memberi 2 poin baru. Ditambah 1 Januari 2027 (level 70): saran untuk 4 poin yang belum diambil, rinciannya di "Langkah level 70 (1 Januari 2027)".

- **Reaper's Touch sudah diambil.** Efeknya 15% more Damage against Rare and Unique enemies, tanpa syarat. Teksnya "more Damage", bukan "Damage with Hits", jadi poison seharusnya ikut naik. Stack-nya (maksimal 100) didapat dari membunuh Rare atau Unique, dan satu stack terpakai untuk memberi Culling Strike saat memukul musuh Normal atau Magic.
- **Prospero's Blade diambil dengan 2 poin baru**, lewat node kecil "Damage against Unique Targets". Terkonfirmasi di data API pukul 02:51. Node kecilnya menaikkan Poison DPS 1.400 ke 1.506 (+8%) di PoB, hanya melawan Unique.
  - Memberi 2 slot Prospero's Coin. Coin drop dari Unique Boss yang dibunuh setelah node diambil, dengan 1 prefix dan 1 suffix acak, dan Corrupted.
  - Coin pertama ditawarkan sebagai pilihan 1 dari 3 (screenshot 23 Desember 2026).
  - **Slot 1 sekarang: Integrated Efficiency** (dibeli 27 Desember 2026, 1 Exalted). 23% increased Magnitude of Ailments, Skills deal 10% increased Damage per Connected Red Support Gem, Corrupted. Dibanding Back Stab, Poison DPS 34.912 ke 39.950 melawan boss (+14%) dan 26.831 ke 30.725 melawan musuh biasa (+15%).
    - Bonus keduanya bergantung pada support merah. Kalau Brutality II atau Heavy Swing di Viper Strike diganti support warna lain, bonusnya turun.
  - **Slot 1 sampai 27 Desember 2026: Back Stab.** 17% increased Attack Damage, Hits have 44% chance to ignore Enemy Monster Physical Damage Reduction, Corrupted. Poison DPS 1.506 ke 1.598 (+6%) di PoB, semuanya dari Attack Damage. Mod keduanya hanya membantu damage hit: Hit DPS 280 ke 579 melawan Pinnacle boss, yang physical damage reduction-nya tinggi di PoB.
  - Yang tidak dipilih: Slink Away (Total EHP naik sekitar 3% dengan musuh level 42) dan Lurk in the Shadows (tidak mengubah damage atau defense di PoB).
  - **Slot 2: coin +1 Poison** (dibeli 24 Desember 2026). 18% increased Global Physical Damage, +1 Poison, 20% less Poison Duration, Corrupted. Menggantikan Refracted Infusion, yang tidak berguna untuk poison. Di PoB, Poison DPS naik 3.098 ke 3.695 melawan boss (+19%) dan 2.387 ke 2.921 melawan musuh biasa (+22%). Durasi poison turun 4,68 ke 3,74 detik.
  - **Cadangan: Temper Weapon** (ditemukan 24 Desember 2026). 15% increased Blind Effect, Empowered Attacks deal 56% increased Damage, Corrupted. Sejak ada Integrated Efficiency, coin ini tidak perlu dipakai lagi: walaupun semua serangan Empowered, Poison DPS-nya masih lebih rendah (boss +8,6% berbanding +14,4%, musuh biasa +9,4% berbanding +14,5%, dibanding Back Stab). Perbandingan di bawah ini masih terhadap Back Stab.
    - Sumber Empowered di build ini: Ambush dengan Viper Strike (4 melee attack berikutnya) dan Whispers of the Damned.
    - Dibanding Back Stab, sekitar 30% serangan harus Empowered supaya poison-nya setara. PoB tidak menghitung seberapa sering itu terjadi, jadi tabel ini memakai pengandaian:

      | Serangan yang Empowered | Poison, musuh biasa | Hit, musuh biasa | Poison, boss | Hit, boss |
      |---|---|---|---|---|
      | 100% | +12% | +7% | +11% | -29% |
      | 50% | +3% | -2% | +3% | -36% |
      | 0% | -5% | -11% | -5% | -43% |
- **Disarankan untuk poin 5–6 (1 Januari 2027): Into the Shadows** dengan opsi Elusive Shade (Deflect all Hits while in Stealth). Sebelumnya dicatat sebagai cadangan "kalau masalahnya lebih sering mati daripada kurang damage", dan itulah keluhan sekarang.

Perkiraan PoB untuk coin di slot 2 sebelum coin +1 Poison dibeli, dengan Back Stab tetap di slot 1 (dasar 3.098 Poison DPS, level 44, melawan Pinnacle boss):

| Mod coin | Poison DPS |
|---|---|
| 14–25% increased Magnitude of Ailments | 3.437–3.703 (+11–20%) |
| +1 Poison, 20% less Poison Duration | 3.510 (+13%) |
| 20% increased Global Physical Damage | 3.278 (+6%) |

Dua mod lain hanya dihitung di level 42: 9% increased Magnitude of Poison per Shade (dengan 1 Shade) dan 10% faster Damaging Ailments, masing-masing +7%.

- Increased Chaos Damage di coin tidak menaikkan Poison DPS di PoB. Life, elemental resistance, dan chaos resistance di coin tetap berguna untuk defense.
- **Lethal Venom: lewati.** Poison memang 30% lebih cepat, tapi target yang sudah kena poison biasa tidak bisa diberi poison biasa lagi.
  - Bonus "+1 Poison saat Dual Wielding" dari Viper Strike jadi mati, begitu juga Escalating Poison dan coin +1 Poison. Viper's Bite hanya mengubah 1 poison per siklus, bukan 2.
  - PoB menampilkan 2.088 (+31%, termasuk node kecilnya), tapi angka itu terlalu tinggi karena PoB tetap menghitung 2 poison.
  - Peluang 50% poison muncul lagi sebagai Necrotic Poison selama 16 detik juga tidak dihitung PoB. Itu bisa berguna di fight panjang, tapi Viper's Bite sudah mengubah poison jadi Necrotic tanpa menunggu.
- **Soul Collector** (Killstreak) lebih cocok untuk mapping, karena reset ke milestone terakhir setelah 8 detik tanpa kill. Kandidat poin 7–8 (1 Januari 2027), lewat node kecil Life and Mana on Kill: 25 kill beruntun memberi 15% more Evasion and Energy Shield (Total EHP +5,1%).
- **Marked for Death** butuh musuh kena Immobilise dan lebih cocok untuk build crit.
- Label "No skills affected" di tooltip muncul juga di Lethal Venom, jadi label itu tidak bisa dijadikan patokan.
- Poin ascendancy bisa di-refund dengan gold di Hooded One. Harganya terlihat di layar refund.

## Passive tree

Diubah 23 Desember 2026, level 44. Poison DPS 1.694 ke 2.426 (+43%) di PoB, Total EHP 2.355 ke 2.408.

- Dilepas: Ambush Damage (2), Cast Speed, Spell Damage with Martial Weapons, Spellblade, satu Dexterity, dan Necrosectomy.
- Diambil: Physical Damage (2), Stylebender, Critical Damage (3), dan Assassinate.
- **Poin level 45: node Critical Damage berikutnya. Sudah diambil** (terlihat di import 24 Desember 2026).
- **Leeching Toxins. Sudah diambil 24 Desember 2026**, bersama node Poison Damage (poin level 49). Jalurnya ada di bagian "Rencana level 48".
- **Poin level 50:** Critical Damage di sebelah Nimble Hands. **Sudah diambil.**
- **Poin level 51:** Critical Damage di sebelah Attack Damage. **Sudah diambil.**
- **6 poin di level 53. Sudah diambil 26 Desember 2026**, terlihat di import `26des.xml`. 2 poin dari level 52 dan 53, 4 dari item quest. Cabangnya mulai dari node Strength yang sudah diambil. Angkanya melawan musuh level 55.

  | Poin | Node | Total Poison DPS, boss | Total Poison DPS, musuh biasa |
  |---|---|---|---|
  | 1 | Physical Damage (12%) | 12.089 (+3%) | 9.615 (+4%) |
  | 2 | Physical Damage (12%) | 12.481 (+7%) | 9.956 (+7%) |
  | 3 | Physical Damage (12%) | 12.878 (+10%) | 10.295 (+11%) |
  | 4 | Shatter Palm (30% increased Critical Damage Bonus) | 13.895 (+19%) | 11.167 (+20%) |
  | 5 | Staggering Palm (25% increased Physical Damage) | 14.774 (+26%) | 11.932 (+29%) |
  | 6 | Attack Damage (10%), di antara node Intelligence dan Weak Points | 15.122 (+29%) | 12.234 (+32%) |

  - Hit DPS Viper Strike naik 28–29% dan Dagger Stab 27%. Total EHP tidak berubah.
  - Dua node Stun Buildup di cluster yang sama tidak diambil, karena tidak menambah damage.
- **Berikutnya, poin level 54 dan seterusnya.** Hampir setara, jadi pilih sesuai kebutuhan:

  | Pilihan | Per poin (boss) | Kalau dua-duanya diambil |
  |---|---|---|
  | Faster Poison (2), di sebelah Festering Wounds | Poison DPS +2,5% | Poison +4,9%, hit tetap |
  | Attack Area Damage (2), di sebelah Dizzying Sweep | Poison DPS +2,3%, hit +2,7% | Poison +4,7%, hit +5,5% |
  | Evasion and Energy Shield, kalau sering mati | Total EHP +3,5% | — |

  Attack Area Damage sedikit lebih disarankan, karena hit dan Dagger Stab ikut naik.
- **Jangan ambil Moment of Truth dan Critical Damage kecil sebelum node itu.** Di PoB keduanya terlihat paling tinggi (+10% dan +5%), tapi efeknya hanya aktif kalau belum crit baru-baru ini, jadi jarang jalan saat menyerang terus.

### Rencana 20 poin dari level 65 (28 Desember 2026)

Dihitung dari import 23:43 (level 65, 3 poin belum dipakai) dengan PoB 0.28.1, melawan musuh level 60 dengan 3 stack Withered, tanpa Despair, Intimidate, dan War Banner. Dasarnya Poison DPS 47.640 melawan boss dan 36.788 melawan musuh biasa, Hit DPS 6.579, dan Total EHP 6.263.

**Status 30 Desember 2026 (level 67, import 00:15): poin 1–9 sudah diambil**, persis sesuai tabel "Rencana yang disarankan" di bawah. Hasilnya sama dengan perkiraan: Poison DPS 59.112 melawan boss (+24,1%) dan 41.359 melawan musuh biasa (+12,4%), Hit DPS 7.817 (+18,8%).

**Status 1 Januari 2027 (level 71, import 17:20): poin 13 sudah diambil** (Armour Break and Physical Damage, awal jalur Material Solidification). Poison DPS 74.734 melawan boss dan 53.802 melawan musuh biasa. Lanjutkan poin 14–16 sampai Material Solidification (82.280, +10,1%), lalu Chakra of Thought (87.446, +17,0%, dan Total EHP +8,5%).

**Status 1 Januari 2027 (level 70, import 13:41): poin 12 sudah diambil** (Poison Damage kedua). Poison DPS 73.868 melawan boss dan 53.078 melawan musuh biasa, termasuk Viper Strike level 15. Sisanya 8 poin, dihitung ulang di engine dari tree level 70. Tiap baris sudah termasuk baris di atasnya:

| Poin | Node | Poison DPS, boss | Poison DPS, musuh biasa | Dibanding sekarang |
|---|---|---|---|---|
| 13–16 | Material Solidification dan jalurnya | 82.280 | 59.514 | +11,4% dan +12,1%, hit +13,3% |
| 17–19 | Attribute, dua Critical Damage | 87.507 | 63.462 | +18,5% dan +19,6%, hit +18,2% |
| 20 | Faster Poison | 89.538 | 64.954 | +21,2% dan +22,4% |

**Usulan baru 1 Januari 2027, karena keluhan mati dikeroyok: Chakra of Thought dulu.**

| Pilihan | Poin | Poison DPS, boss | Poison DPS, musuh biasa | Hit DPS, boss | Total EHP | EHP physical |
|---|---|---|---|---|---|---|
| Chakra of Thought dan jalurnya | 4 | 78.505 (+6,3%) | 56.352 (+6,2%) | 9.654 (+15,3%) | 5.851 (+8,5%) | 3.210 (+8,3%) |
| Poin 13–16 | 4 | 82.280 (+11,4%) | 59.514 (+12,1%) | 9.482 (+13,3%) | tetap | tetap |
| Chakra of Thought, lalu poin 13–16 | 8 | 87.446 (+18,4%) | 63.184 (+19,0%) | 10.934 (+30,6%) | 5.851 (+8,5%) | 3.210 (+8,3%) |
| Chakra of Thought dan poin 13–20 | 12 | 95.443 (+29,2%) | 69.172 (+30,3%) | 11.408 (+36,3%) | 5.851 (+8,5%) | 3.210 (+8,3%) |
| Mana Regeneration dan dua Damage from Mana, tanpa Chakra of Thought | 3 | tetap | tetap | tetap | 5.851 (+8,5%) | 3.210 (+8,3%) |
| Chakra of Thought dan dua Damage from Mana | 6 | 78.505 (+6,3%) | 56.352 (+6,2%) | 9.654 (+15,3%) | 6.398 (+18,7%) | 3.505 (+18,3%) |

- **Jalur Chakra of Thought (4 poin):** Mana Regeneration (10%), dua node "2% increased Attack Speed, 5% increased Mana Regeneration Rate", lalu notable Chakra of Thought (8% of Damage is taken from Mana before Life, 15% increased Attack Speed while not on Low Mana).
- **Dua node Damage from Mana** (4% of Damage is taken from Mana before Life, masing-masing) bercabang dari Mana Regeneration yang sama. Tiga poin itu memberi EHP yang sama dengan Chakra of Thought, tanpa damage. Kalau diambil sesudah Chakra of Thought, totalnya 16% damage lewat mana.
- **Efek samping Chakra of Thought:** attack speed Viper Strike 1,65 ke 1,90 per detik, jadi pemakaian mana naik dari 46,2 ke 53,3 per detik, sedangkan mana regen naik dari 54,2 ke 60,3. Mana ikut terkuras tiap kena hit.
- **Urutan yang disarankan di level 70 (sudah tidak berlaku, poin 13 diambil lebih dulu):** Chakra of Thought di level 71–74, lalu poin 13–16. Kalau damage lebih penting daripada defense, balik urutannya (+11,4% berbanding +6,3% untuk empat poin pertama).
- **Ini usulan, keputusannya di user.** Pada 28 Desember 2026 user menyebut mana sudah aman dan tidak mau node mana. Chakra of Thought diusulkan lagi karena alasannya sekarang defense, bukan mana.
- **Chakra of Thought juga bisa didapat lewat anoint amulet** tanpa memakai passive point (Total EHP +8,5%, Poison DPS +4,9%), kalau anoint tersedia. Belum dicek.
- **Poin 17 (Attribute) sebaiknya diisi Intelligence:** Intelligence 112 ke 117, cukup untuk Despair level 16 (butuh 116).
- Riwayat: poin 10 dan 11 diambil di level 69 (31 Desember 2026), dan poin 12 waktu itu diperkirakan 69.356 melawan boss (+4,7%).
- PoB tidak menunjukkan apakah masih ada passive point yang belum dipakai. Cek di game.

Tiga poin sebelumnya (level 62, import 15:19) dipakai untuk Attribute di sebelah node Strength (diisi Intelligence, supaya Despair level 13 bisa dipakai), Finish the Job, dan Critical Damage di belakangnya. Poison DPS 43.394 ke 44.822 (+3,3%), semuanya dari node Critical Damage.

**Rencana yang disarankan: damage, tanpa node mana, tanpa node stun, dan tanpa mengurangi defense.** Angka kumulatif dibanding dasar di atas.

| Poin | Node | Poison DPS, boss | Poison DPS, musuh biasa | Hit DPS, boss | Total EHP |
|---|---|---|---|---|---|
| 1–3 | Tiga Attribute berurutan, mulai dari node Strength yang sudah diambil. Diisi Intelligence (92 ke 107) | +0% | +0% | +0% | +0% |
| 4–7 | Attribute (Strength), Attack Damage, node berikutnya (10% increased Attack Damage), **Honed Blade** | +15,4% | +4,7% | +18,8% | +0,5% |
| 8–9 | Poison Duration (10%), **Infused Edge** | +24,1% | +12,4% | +18,8% | +0,5% |
| 10–12 | Attribute (cabang dari Attribute ketiga), dua Poison Damage (masing-masing 10% increased Magnitude of Poison) | +37,1% | +24,2% | +18,8% | +1,1% |
| 13–16 | Armour Break and Physical Damage, Physical Damage, Armour Break and Physical Damage, **Material Solidification** (cabang dari Attribute keempat) | +52,5% | +39,3% | +34,5% | +1,1% |
| 17–19 | Attribute (lanjutan dari Attribute di cabang Poison Damage), dua Critical Damage | +62,6% | +48,9% | +40,5% | +1,6% |
| 20 | Faster Poison, di sebelah Poison Damage | +66,4% | +52,4% | +40,5% | +1,6% |

- **Hasil akhir:** Poison DPS sekitar 79.300 melawan boss dan 56.100 melawan musuh biasa. Dengan Despair, Intimidate, dan War Banner: +65,9% melawan boss (85.883 ke sekitar 142.400) dan +52,0% melawan musuh biasa (78.000 ke sekitar 118.600).
- **Tiga poin pertama belum menambah damage.** Gunanya Intelligence 107, cukup untuk Despair level 14 (butuh 103). Hasil damage baru muncul di poin ke-7.
- **Honed Blade hanya berlaku ke Rare dan Unique** (15% increased Accuracy Rating, 50% increased Damage with Hits against Rare and Unique Enemies). PoB menghitungnya penuh melawan boss dan 0 melawan musuh biasa. Kalau clear lebih penting, ambil cabang Poison Damage (poin 10–12) sebelum poin 4–7, karena kenaikannya sama melawan boss dan musuh biasa.
- **Infused Edge:** 15% increased Poison Duration, Recover 2% of maximum Mana on kill against enemies affected by Necrotic Poison.
- **Material Solidification:** Gain 8% of Damage as Extra Physical Damage, 15% increased effect of Fully Broken Armour.
- Di PoB, node kedua di jalur Honed Blade bernama "Poison Damage", tapi stat-nya 10% increased Attack Damage. Cek tooltip di game.
- Cara tercepat menemukan jalurnya: ketik "Honed Blade" di kolom pencarian passive tree di game.

**Pilihan lain untuk 20 poin**

Dua belas poin pertama sama untuk tiga rencana teratas, jadi keputusan baru perlu diambil di poin ke-13.

| Rencana | Poison DPS, boss | Poison DPS, musuh biasa | Hit DPS, boss | Total EHP |
|---|---|---|---|---|
| Damage (tabel di atas) | +66,4% | +52,4% | +40,5% | +1,6% |
| Poin 1–12, Chakra of Thought (4 poin), Material Solidification (4 poin) | +62,0% | +47,7% | +55,1% | +9,7% |
| Poin 1–12, Chakra of Thought, dua Damage from Mana, dua Evasion and Energy Shield | +45,6% | +31,7% | +37,0% | +24,7% |
| Kaca: Honed Blade, Infused Edge, jalur Cooked (7 poin), empat node di cluster poison | +76,6% | +61,4% | +37,7% | -4,4% |
| Tank: Chakra of Thought, dua Damage from Mana, jalur Lucidity (7 poin), Honed Blade | +23,2% | +11,7% | +37,0% | +42,5% |

- **Chakra of Thought:** 8% of Damage is taken from Mana before Life, 15% increased Attack Speed while not on Low Mana. Jalurnya lewat node Mana Regeneration. User menyebut mana sudah aman dan tidak mau node mana (28 Desember 2026), jadi ini hanya pilihan kalau butuh Total EHP. **Diusulkan lagi 1 Januari 2027** karena keluhan mati dikeroyok, lihat status di atas.
- **Cooked tidak disarankan:** 50% increased Critical Damage Bonus, 25% reduced Armour, Evasion and Energy Shield, dan jalurnya membawa total 45% reduced. Chaos resistance masih 0%.
- **Rencana tank** memakai mana sebagai penyangga life, jadi mana ikut terkuras saat kena hit.

**Yang dihitung dan tersingkir**

Dihitung di tree level 62 (import 15:19), melawan boss.

| Pilihan | Poin | Hasil | Kenapa tidak |
|---|---|---|---|
| Jalur Chaos Damage ke Event Horizon dan Spaghettification | 4, 5, dan 8 | Poison +0%, hit +0% | Chaos Damage tidak menaikkan poison build ini, lihat "Cara kerja poison". Event Horizon: Lose 3% of maximum Life and Energy Shield when you use a Chaos Skill. Spaghettification: -7% Chaos Resistance |
| Jalur Poison Duration ke Instilled Venom | 6 | Poison +11,2%, hit +0% | Sekitar 1,9% per poin. Batas 3 poison membuat durasi hanya memperbaiki poison mana yang dihitung |
| Forcewave (dua node Knockback dan Stun Buildup hanya sebagai jalan) | 3 | Poison +4,4%, hit +5,3% | Sekitar 1,5% per poin. Build ini tidak main stun, yang dicari hanya 20% increased Physical Damage dari notable-nya |
| Forcewave, Attack Speed, Skill Speed | 5 | Poison +6,6%, hit +10,0% | Sekitar 1,3% per poin untuk poison |

Paket di rencana utama memberi 2,2–3,7% per poin. Forcewave dan Instilled Venom tetap layak sebagai poin ke-21 dan seterusnya.

**Node bersyarat di PoB**

- **Low Tolerance sengaja tidak dimasukkan.** Teksnya 60% increased Magnitude of Poison you inflict on targets that are not Poisoned, tapi PoB menghitungnya selalu aktif (sekitar +27% poison). Di game hanya poison pertama di tiap musuh yang kena, jadi berguna untuk clear dan hampir nol melawan boss.
- **Vile Wounds dan Killer Instinct dihitung 0** oleh PoB (syaratnya tidak aktif di config). Jalur 8 poin ke Vile Wounds hanya memberi +2,1% dari node kecilnya.
- **Finish the Job dihitung 0.** Bonusnya hanya melawan musuh High Alert atau Low Life.
- **Moment of Truth tetap dihindari**, alasannya ada di atas.

**Cara hitung dan batasannya**

- Pencarian bertahap: tiap langkah mengambil paket (satu node beserta seluruh jalurnya, jangkauan sampai 8 poin) dengan kenaikan Poison DPS ditambah Hit DPS per poin terbesar, lalu semua paket dihitung ulang. Bukan semua kombinasi 20 poin, jadi bisa saja ada susunan yang sedikit lebih baik.
- Kenaikan dari Poison Duration dan Critical Damage bergantung pada cara PoB memodelkan tiga poison terkuat, dan baru tercapai kalau menyerang terus.
- Teks Honed Blade, Infused Edge, Material Solidification, Low Tolerance, Chakra of Thought, Cooked, dan Instilled Venom sudah dicocokkan dengan poe2db. Node kecil di jalurnya belum, jadi cek tooltip di game.
- Kalau gear atau skill utama berubah, hitung ulang.

## Rotasi inti

Diperbarui 24 Desember 2026 untuk Cobra Lash dan Ethereal Knives. Despair dan Intimidate ditambahkan 27 Desember 2026.

### Despair dan Intimidate (27 Desember 2026)

Dipakai sebelum rotasi di bawah, terutama untuk boss, rare, dan pack tebal. Urutan ini saran dan belum dites di game.

1. Despair di tempat target berdiri. Radius 2,6 meter di gem level 14 (PoB; 2,5 meter dan cast time 0,60 detik di level 13), dan curse baru aktif setelah jeda singkat.
2. Intimidate saat target sudah dalam 4,8 meter. Use time 0,69 detik.
3. Lanjut ke rotasi "Boss dan rare" atau "Pack".
4. Ulangi keduanya tiap sekitar 8 detik. Durasi Despair 8,6 detik, durasi Intimidate 8 detik dengan cooldown 7,0 detik.

- Kedua debuff memakai 109 mana per siklus di level 67 (Despair level 14: 69, Intimidate level 14: 40; di level 65 totalnya 103). Viper Strike level 15 memakai sekitar 46,2 mana per detik tanpa banner dan 55,4 dengan banner, dibanding mana regen 54,2 (level 70), jadi mana flask tetap terpakai. Di level 69 angkanya 42,9 dan 51,4. Menurut user, mana masih aman saat main (28 Desember 2026).
- **Mana flask sudah diganti lagi (1 Januari 2027) dan tidak memotong life:** Opaque Ultimate Mana Flask of the Copious, 443 mana dalam 3 detik, 100 charge. Yang lama, Aged Ultimate Mana Flask of the Endless, memotong sekitar 77 life tiap dipakai.
- **Di atas Waystone tier 8 (musuh level 73 ke atas) Despair level 14 tidak mempan.** Sampai gem-nya dinaikkan, lewati Despair di sana dan pakai Intimidate saja.
- Untuk musuh kecil yang mati dalam 1–2 detik, keduanya tidak perlu.
- **Pengecualian sejak 1 Januari 2027: kerumunan besar.** Pakai Intimidate dulu sebelum masuk, walau musuhnya kecil. Tujuannya pertahanan, bukan damage: musuh yang kena memberi 10% reduced damage selama 8 detik, jadi EHP melawan hit physical naik 2.963 ke 3.292 (+11%) dan hit kecil turun di bawah batas stun. Radius 4,8 meter, cooldown 7,0 detik.
- Kalau ternyata Intimidate membatalkan Stealth, pakai sebelum Shroud.
- Batas curse di musuh hanya 1, jadi jangan menambah skill curse lain.

### Boss dan rare

1. Shroud untuk masuk Stealth, lalu dekati target.
2. Ethereal Knives sekali, selagi masih Stealth dan dari jarak dekat. Skill ini tidak membatalkan Stealth, dan sebaran pisaunya lebih rapat (20 derajat, dibanding 60 di luar Stealth). Lemparan kedua tidak berguna kalau 20 Impale sudah penuh.
3. Viper Strike. Empat attack pertama setelah Ambush memicu Virulent Burst, ledakan area dengan 200% more Magnitude of Poison. Dua dagger berarti sekitar 2 Impale tercabut per serangan, jadi 20 Impale habis dalam sekitar 10 serangan atau 6 detik.
4. Viper's Bite setelah target di-highlight (poison mencapai 10% Ailment Threshold). Semua poison biasa jadi Necrotic Poison, dan serpent muncul. Skill ini sendiri tidak memberi poison.
5. Lanjut Viper Strike, karena Necrotic Poison tidak dihitung dalam batas jumlah poison.
6. Saat Impale habis, ulangi dari Shroud. Cooldown-nya 5,8 detik, jadi hampir pas.

Kalau Impale dari mode Stealth ternyata tidak memicu Festering Wounds, buka dengan Shroud dan Viper Strike, lalu lempar Ethereal Knives di luar Stealth. Lompatan mundurnya tidak masalah, karena Viper Strike yang dash dari jauh juga memicu Virulent Burst.

### Pack

1. Whispers of the Damned.
2. Shroud, lalu Viper Strike ke satu musuh, sebaiknya yang paling tebal supaya tidak keburu mati.
3. Cobra Lash ke **musuh yang sudah ter-poison itu**, dari jarak sampai 5 meter (chance to hit 100%). Kalau musuh yang bersih kena duluan, belum ada poison yang disebarkan.
4. Viper's Bite dipakai **setelah** Cobra Lash, karena Necrotic Poison tidak ikut disebarkan.
5. Untuk musuh kecil yang mati dalam 1–2 detik, cukup Dagger Stab.
6. Kerumunan besar: Intimidate dulu sebelum masuk, untuk pertahanan (1 Januari 2027). Lihat "Despair dan Intimidate".

Perbandingan Viper Strike dan Dagger Stab di level 53 (PoB), setelah 6 passive point dipakai. Angka Viper Strike adalah hit ditambah poison dengan 3 stack Withered, belum termasuk Virulent Burst dan Festering Wounds:

| Target | Viper Strike | Dagger Stab |
|---|---|---|
| Musuh biasa | sekitar 14.890 | sekitar 7.400 |
| Pinnacle boss | sekitar 17.660 | sekitar 7.800 |

Angka Viper Strike baru tercapai setelah poison menumpuk. Untuk musuh yang mati dalam 1–2 detik, Dagger Stab lebih praktis.

### Eclipse, menggantikan Shadow Extraction (percobaan, 27 Desember 2026). Riwayat

**Percobaan ini sudah dihentikan.** User mengonfirmasi 27 Desember 2026 bahwa Eclipse dan Shadow Extraction di-reshape kembali jadi Uncut Skill Gem, dan di import 23:00 Blade of Night juga sudah diganti Intimidate. Hasil tes Eclipse di game tidak ada yang dicatat. Rotasi boss di bagian ini butuh Blade of Night, jadi tidak bisa dipakai lagi tanpa memasang ulang skill itu.

Status sebelumnya: Eclipse terlihat di import 27 Desember 2026, 21:07: gem level 13, 2 socket berisi Rapid Casting II dan Glorious Carnage. Shadow Extraction sudah dilepas. Di import 22:26 Eclipse tidak ada lagi di daftar skill, dan Shadow Extraction juga tidak.

**Cara kerja (poe2db)**

- Butuh 100 Glory. Glory terisi dari Darkness yang didapat (100%).
- Selama aktif, semua attack dihitung dari Stealth dengan Darkness maksimal, dan durasi Shade berhenti. Ambush memberi 2% more damage per Darkness, jadi dengan 30 Darkness sekitar 60% more.
- 3 detik pertama gratis. Setelah itu Darkness terkuras 8 per detik dan makin cepat. Dengan 30 Darkness, totalnya sekitar 5 detik (hitungan sendiri).
- Selama aktif, Darkness yang didapat 80% lebih sedikit.
- Requirement gem level 13: karakter level 52, 51 Dex, 51 Int. Mana cost 65 menurut poe2db, tanpa Spirit. PoB menghitung 50 dengan support yang terpasang, dan belum dicocokkan dengan tooltip di game. Level 14 hampir tidak ada bedanya (7,9 per detik), jadi Uncut Skill Gem level 14 lebih baik untuk Viper Strike.

**Support yang disarankan**

- Glorious Carnage (+1 Glory per kill) dan Rapid Casting I. Yang terpasang: Glorious Carnage dan Rapid Casting II.
- Glorious Carnage merah, menggantikan jatah Strength Brutality II dari Shadow Extraction. Kebutuhan Strength tetap 50 dari 53, jadi tidak ada ruang untuk support merah lain. Import 21:07 cocok: PoB menghitung requirement Strength 50. Sejak import 22:26 Strength 58, jadi ada ruang untuk satu support merah lagi walaupun Eclipse dipasang.
- Conceal di Shroud tetap dipakai: 10 Darkness tiap masuk Stealth.

**Rotasi boss**

1. Blade of Night, supaya boss kena Engulfed in Darkness (6 detik).
2. Ethereal Knives. Tiap Impale ke musuh Engulfed memberi 1 Darkness.
3. Ulangi bersama Shroud dan Viper Strike sampai Glory 100.
4. Whispers of the Damned, lalu Shroud supaya ada Shade di dekat boss.
5. Eclipse, lalu Viper Strike terus sampai habis.

Saat mapping, musuh Engulfed yang mati meninggalkan Remnant berisi 3 Darkness (12 detik). Ambil Remnant-nya.

**Yang perlu dites di game**

- [ ] Apakah Glory tetap naik saat Darkness sudah penuh (30). Kalau tidak, habiskan dulu dengan Viper Strike dari Stealth.
- [ ] Apakah Ethereal Knives tetap memberi Darkness saat Impale di boss sudah 20.
- [ ] Apakah Viper Strike terus memicu Virulent Burst selama Eclipse.
- [ ] Berapa detik untuk mengisi 100 Glory di map dan di boss.

**Kapan kembali ke Shadow Extraction:** kalau Glory jarang penuh di boss. Skill itu meng-consume Engulfed, jadi menghasilkan Remnant Darkness dan Shade tanpa harus membunuh musuh. Simpan gemnya.

**Kalau Eclipse cocok:** pertimbangkan Dark Fortune di ascendancy (3 Darkness per detik, tanpa Spirit), kira-kira 33 detik untuk 100 Glory kalau semuanya terhitung. Grim Bargain juga memberi 3 per detik setelah Critical Hit, tapi butuh 60 Spirit, jadi Herald of Plague dan Withering Presence harus dilepas.

PoB tidak menghitung Darkness, jadi tidak ada angka DPS untuk Eclipse.

## Prioritas upgrade

### Langkah berikutnya (level 71)

Dasar sekarang (import 1 Januari 2027, 17:20, PoB 0.28.1, melawan Pinnacle boss level 67 dengan 3 stack Withered, penalty -60%, kedua coin sudah dimasukkan, dan kondisi Energy Shield menyala): Poison DPS 74.734, Hit DPS 8.487, Total EHP 7.426, dan EHP physical 5.055 (hit rata-rata 248, musuh biasa level 70). Saat Energy Shield habis: Total EHP 7.180 dan EHP physical 4.896.

Sudah selesai 1 Januari 2027: body armour hybrid (D4, Woe Sanctuary), poin 13 rencana passive (awal jalur Material Solidification), dan life flask (nomor 1 di tabel, D1).

Urut dari yang paling murah. Persentase dibanding dasar di atas, dan tiap langkah dihitung sendiri kecuali disebut lain.

| No. | Langkah | Total EHP | EHP physical | Poison DPS, boss | Catatan |
|---|---|---|---|---|---|
| 1 | **Selesai (17:50).** Life flask di base Ultimate Life Flask | tetap | tetap | tetap | 62% increased Amount Recovered, 28% reduced Charges per use, quality 16%. Total 996 ke 2.248 life (termasuk +30% dari quest). Quality 20%: 2.325, bonusnya kecil |
| 2 | Intimidate sebelum masuk kerumunan | 8.287 (+12%) | 5.773 (+14%) | 81.233 (+8,7%) | Gratis, skill sudah ada |
| 3 | Quality 20% di Hypnotic Halo, Victory Touch, dan Plague Slippers | 7.717 (+3,9%) | 5.263 (+4,1%) | tetap | Armourer's Scrap. Lewati potong yang akan segera diganti |
| 4 | Tiga passive point: selesaikan Material Solidification | tetap | tetap | 82.280 (+10,1%) | Physical Damage, Armour Break and Physical Damage, lalu Material Solidification |
| 5 | Viper Strike ke gem level 16 | tetap | tetap | 79.301 (+6,1%) | Mana cost 28 ke 31 |
| 6 | Ring 2 baru, menutup fire dan lightning ke 75% | 7.873 (+6,0%) | tetap | tetap | Syaratnya di bawah |
| 7 | Chakra of Thought (4 passive point), sesudah nomor 4 | 8.060 (+8,5%) | 5.480 (+8,4%) | 87.446 (+17,0%, bersama nomor 4) | Sendiri: Poison DPS 79.426 (+6,3%) |
| 8 | Dagger off hand baru dengan +2 melee atau lebih | tetap | tetap | sekitar +29% | Dihitung di level 70, belum diulang. Rinciannya di P4 |
| 9 | Helmet, gloves, dan boots ke base level 65 | 9.093 (+22%) | 6.220 (+23%) | tetap | Tabel di bawah |
| 10 | Chaos resistance +30% | 7.837 (+5,5%) | tetap | tetap | Bersama nomor 6: 8.336 (+12,3%). Tempatnya suffix life regen di boots, atau ring |

Nomor lain dari daftar level 70 yang masih berlaku: ascendancy poin 5–8 (D5 dan D9), pemulihan life (D8), socket ke-5 (P3), anoint (P7), dan Despair level 16 (P10).

**Ring 2 (nomor 6).** Harus tetap Unset Ring, karena slot skill-nya dipakai War Banner. Corpse Finger memberi 9% all elemental resistance dan 17% lightning. Penggantinya butuh minimal 13% all elemental resistance, dan jumlah all elemental ditambah lightning minimal 35%. Life minimal 113 supaya tidak turun.

**Helmet, gloves, dan boots (nomor 9).** Contoh buatan dengan mod yang sama seperti gear sekarang, 60% increased defence, dan quality 20%:

| Yang diganti | Evasion | Armour | Energy Shield | Total EHP | EHP physical (hit rata-rata) |
|---|---|---|---|---|---|
| Helmet saja, evasion (Woven Cap) | 4.611 | 861 | 81 | 8.120 (+9,3%) | 5.602 (+10,8%) |
| Helmet saja, hybrid (Warded Helm) | 3.846 | 1.308 | 81 | 7.690 (+3,6%) | 5.762 (+14,0%) |
| Gloves saja, evasion (Stalking Bracers) | 4.266 | 861 | 81 | 7.971 (+7,3%) | 5.407 (+7,0%) |
| Boots saja, evasion murni (Cinched Boots) | 4.109 | 861 | **0** | 7.690 (+3,6%) | 5.131 (+1,5%) |
| **Boots saja, evasion/Energy Shield (Wanderer Shoes, level 65)** | 3.990 | 861 | 152 | 7.808 (+5,1%) | 5.384 (+6,5%) |
| Boots saja, evasion/Energy Shield (Charmed Shoes, level 70) | 4.026 | 861 | 160 | 7.821 (+5,3%) | 5.494 (+8,7%) |
| **Set: Woven Cap, Stalking Bracers, Wanderer Shoes** | 5.565 | 861 | 152 | **9.093 (+22%)** | 6.220 (+23%) |
| Set yang sama, helmet hybrid | 4.800 | 1.308 | 152 | 8.551 (+15%) | **6.590 (+30%)** |
| Set evasion, ditambah Chakra of Thought | 5.565 | 861 | 152 | 9.858 (+33%) | 6.726 (+33%) |

- **Koreksi untuk D7 di daftar level 70:** Cinched Boots membuat Energy Shield 0, jadi bonus dari Immaterial dan Shimmering hilang (movement speed modifier juga turun 1,27 ke 1,24). Hitungan lama tidak menangkap itu karena kondisi Energy Shield mati di PoB.
- Semua angka Energy Shield di tabel mengandaikan Energy Shield masih ada. Energy Shield yang lebih besar tetap cepat habis saat dikeroyok.
- Syarat attribute: sisa Strength sekarang 6, karena Woe Sanctuary butuh 67. Pengganti Ghoul Bond harus membawa minimal 15 Strength, pengganti Hypnotic Halo minimal 20 Intelligence, dan body armour berikutnya minimal 10 Dexterity.

#### Pencarian Dastard Armour di trade (1 Januari 2027, Instant Buyout)

Listing termurah dengan life 120+, 60%+ increased Armour and Evasion, 10+ Dexterity, dan 28%+ cold mulai dari 1 Exalted (334 listing cocok). Angka dihitung di engine dengan quality 20%, rune +75 life, dan rune 18% lightning, dari build level 70 dengan kondisi Energy Shield mati (dasar 5.392 dan 2.963).

| Item | Harga | Total EHP | EHP physical (hit rata-rata) | Catatan |
|---|---|---|---|---|
| **Woe Sanctuary (dibeli)** | 1 Exalted | 7.140 | 4.869 | Sudah punya 1 socket |
| Armageddon Salvation | 1 Exalted | 6.988 | 4.952 | 21,6 life regen per detik |
| Rift Jack | 1 Exalted | 7.096 | 4.840 | 39% cold |
| Damnation Cloak | 5 Exalted | 7.253 | 4.754 | 21% lightning |
| Entropy Ward | 10 Chaos | 7.799 | 5.487 | 21% chaos resistance |

Fee gold 31.000–42.000 per item, jauh di atas 7.000–9.000 yang tercatat Desember 2026.

### Langkah level 70 (1 Januari 2027). Riwayat

**Status level 71:** D4 selesai (Woe Sanctuary), P2 sudah diambil 1 dari 4 poin, dan D7 direvisi untuk boots. Persentase di bagian ini masih dibanding Briskwrap, dengan kondisi Energy Shield mati di PoB. Urutan terbaru ada di "Langkah berikutnya (level 71)".

Dasar sekarang (import 1 Januari 2027, 13:41, PoB 0.28.1, melawan Pinnacle boss level 67 dengan 3 stack Withered dan penalty -60%, kedua coin sudah dimasukkan): Poison DPS 73.868, Hit DPS 8.372, dan Total EHP 5.392. Dengan Despair dan Intimidate aktif: 97.955, 9.209, dan 5.991. Dengan War Banner ditancapkan juga: Poison DPS 132.373 dan Hit DPS 14.334. Melawan musuh biasa: Poison DPS 53.078, dan 111.946 dengan kedua debuff dan banner.

Sudah selesai 1 Januari 2027: nomor 5 di daftar level 69 (poin 12 rencana) dan Viper Strike gem level 15 (separuh nomor 6). Mana flask juga diganti dengan yang tidak memotong life.

Permintaan user 1 Januari 2027 ada dua: berhenti gampang mati saat diserang banyak musuh sekaligus (damage yang masuk pure physical), dan menjadi "master of poison". Langkah defense diberi nomor D, langkah poison diberi nomor P.

**Urutan yang disarankan:**

1. Hampir gratis, kerjakan dulu: life flask di base Ultimate Life Flask (D1), Intimidate sebelum masuk kerumunan (D2), dan quality 20% di helmet, gloves, dan boots (D3).
2. Body armour hybrid di base Dastard Armour, menggantikan Briskwrap (D4).
3. Viper Strike ke gem level 16 (P1).
4. Passive point: Chakra of Thought (D6), lalu poin 13–16 (P2).
5. Trial untuk poin ascendancy 5–6: Into the Shadows (D5).
6. Socket ke-5 di Viper Strike, diisi Swift Affliction II (P3).
7. Dagger off hand baru, lalu main hand (P4 dan P5).
8. Helmet, gloves, dan boots ke base level 65 (D7). Gloves dengan life leech atau "+Level of all Melee Skills" (D8 atau P6).
9. Amulet: life, "+Level of all Melee Skills" lebih tinggi, dan anoint (P6 dan P7).

#### Kenapa mati saat dikeroyok

Dihitung melawan musuh biasa level 70 (Waystone tier 6) yang hanya memberi physical damage. Hit kecil, rata-rata, dan besar adalah 124, 248, dan 372: separuh, sama dengan, dan 1,5 kali angka tabel damage monster PoB. Itu pengandaian PoB, bukan angka dari game.

| | Sekarang | Dengan Intimidate di musuh |
|---|---|---|
| EHP melawan hit physical | **2.963** | 3.292 (+11%) |
| Dibanding Total EHP yang ditampilkan PoB | 55% dari 5.392 | 55% dari 5.991 |
| Pengurangan damage dari armour | 0% | 0% |
| Evade chance / deflect chance | 30% / 7% | 30% / 7% |
| Serangan sampai mati (hit kecil / rata-rata / besar) | 23,9 / 11,9 / 8,0 | 26,5 / 13,3 / 8,8 |
| Peluang light stun per hit yang kena | 16% / 32% / 48% | 0% / 29% / 43% |

- **Armour 0.** Tidak ada gear yang memberi armour: tiga potong evasion dan satu evasion/energy shield. Hit physical yang tidak meleset masuk penuh. Resistance tidak menahan physical.
- **Evasion tidak cukup sendirian melawan kerumunan.** Dengan evade chance 30%, 7 dari 10 serangan tetap kena. Delapan musuh yang masing-masing memukul sekali per detik dengan hit rata-rata menghabiskan life dalam sekitar 1,5 detik.
- **Stun mengunci.** Peluang light stun (0,53 detik) 32% per hit rata-rata yang kena, menurut rumus PoB. Dikeroyok berarti sering tidak bisa menyerang atau lari. Dasar stun di poe2db lebih rendah, jadi angka ini bisa sekitar dua kali terlalu tinggi. Stone Charm yang sudah terpasang memberi kebal stun 3 detik tiap kali aktif.
- **Pemulihan kalah cepat.** Life flask 153 life per detik, life regen 14,2 per detik, tanpa leech. Leeching Toxins memulihkan sekitar 59 life tiap musuh Poisoned mati.
- **Makin tinggi tier, makin parah.** EHP physical 2.778 di level 75 dan 2.669 di level 80, evade chance 26% dan 23%, hit rata-rata 288 dan 334.
- Tabel per level ada di "Melawan hit pure physical" di `character.md`.

#### Rencana defense, urut dari yang paling murah

Persentase dibanding dasar: Total EHP 5.392 dan EHP physical 2.963. Tiga angka EHP physical adalah melawan hit kecil, rata-rata, dan besar (124 / 248 / 372).

| No. | Langkah | Total EHP | EHP physical | Catatan |
|---|---|---|---|---|
| D1 | **Selesai 1 Januari 2027.** Life flask di base Ultimate Life Flask (level 60), quality 20% | tetap | tetap | Pemulihan 767 life dalam 5 detik jadi 1.104 dalam 3 detik (153 ke 368 per detik). Bukan EHP, tapi paling terasa saat dikeroyok. Base sekarang, Gargantuan Life Flask, level 40 |
| D2 | Intimidate sebelum masuk kerumunan | 5.991 (+11%) | 3.292 (+11%) | Gratis, skill sudah ada. Musuh memberi 10% reduced damage selama 8 detik. Radius 4,8 meter, cooldown 7,0 detik |
| D3 | Quality 20% di Hypnotic Halo, Victory Touch, dan Plague Slippers (Armourer's Scrap) | 5.604 (+3,9%) | 3.076 (+3,8%) | Evasion 2.446 ke 2.692. Briskwrap dilewati karena akan diganti |
| D4 | **Selesai 1 Januari 2027 (Woe Sanctuary).** **Body armour hybrid (armour dan evasion) di base Dastard Armour, menggantikan Briskwrap** | 6.412 (+19%) | **5.497 / 4.426 / 4.106** (+86% / +49% / +39%) | Contoh menengah. Contoh hemat: 6.164 (+14%) dan 4.990 / 4.106 / 3.816. Rincian dan syarat di bawah |
| D5 | Poin ascendancy 5–6: Reduced Enemy Detection Range, lalu **Into the Shadows** dengan opsi Elusive Shade | tidak dihitung PoB | tidak dihitung PoB | Aktif sendiri saat kena Hit, cooldown 8 detik: masuk Stealth, dan semua Hit ter-deflect selama Stealth. Butuh Trial lagi |
| D6 | Chakra of Thought (4 passive point) | 5.851 (+8,5%) | 3.210 (+8,3%) | Sekaligus Poison DPS +6,3% dan Hit DPS +15,3%. 8% damage diambil dari mana sebelum life |
| D7 | Helmet, gloves, dan boots ke base evasion level 65 (**boots direvisi** ke evasion/Energy Shield, lihat level 71) | lihat tabel D7 | lihat tabel D7 | Base sekarang rendah: evasion item 248, 79, dan 121 (base level 56, 38, dan 54) |
| D8 | Sumber pemulihan life: suffix leech atau life per kill di gloves, ring, atau dagger | tetap | tetap | Lihat "D8: pemulihan" di bawah |
| D9 | Poin ascendancy 7–8: Life and Mana on Kill, lalu Soul Collector | 5.667 (+5,1%) di 25 kill beruntun | 3.097 (+4,5%) | 1% life dan 1% mana per kill. Killstreak 25: 15% more Evasion and Energy Shield |
| D10 | Tutup resistance ke 75% dan tambah chaos resistance | 5.873 (+8,9%). Dengan chaos 30% juga: 6.206 (+15,1%) | tetap | Tidak menolong melawan physical, tapi tetap titik lemah melawan damage lain. Caranya ada di daftar level 69 |

Gabungan beberapa langkah:

| Paket | Total EHP | EHP physical (hit kecil / rata-rata / besar) | Serangan sampai mati, hit rata-rata |
|---|---|---|---|
| Sekarang | 5.392 | 2.963 / 2.963 / 2.963 | 11,9 |
| D3 dan D4, contoh hemat | 6.390 (+19%) | 5.185 / 4.266 / 3.965 (+75% / +44% / +34%) | 17,2 |
| D3 dan D4, contoh menengah | 6.650 (+23%) | 5.626 / 4.530 / 4.203 (+90% / +53% / +42%) | 18,3 |
| D3, D4 (menengah), dan D6 | 7.216 (+34%) | 6.094 / 4.907 / 4.552 (+106% / +66% / +54%) | 19,8 |
| Sama, dengan Intimidate di musuh (D2) | 8.051 (+49%) | 6.997 / 5.598 / 5.120 (+136% / +89% / +73%) | 22,6 |
| D4 (menengah), D6, dan D7 | 8.637 (+60%) | 7.075 / 5.697 / 5.285 (+139% / +92% / +78%) | 23,0 |
| Sama, dengan Intimidate di musuh (D2) | 9.637 (+79%) | 8.124 / 6.499 / 5.944 (+174% / +119% / +101%) | 26,2 |

- **Kenapa armour, bukan evasion tambahan.** Rumus PoB: pengurangan damage = armour / (armour + 10 × hit). Armour 757 memotong 38% dari hit 124, 23% dari hit 248, dan 17% dari hit 372. Jadi armour paling kuat melawan banyak hit kecil, persis situasi dikeroyok. Evasion tambahan hanya menambah peluang meleset, dan hit yang kena tetap masuk penuh.
- **Hit yang lebih kecil juga menurunkan peluang stun:** 32% ke 22% untuk hit rata-rata, dan hit kecil jatuh di bawah batas 15%, jadi 0%.
- **Di tier tinggi:** paket "D3, D4 (menengah), dan D6" memberi EHP physical 4.499 di level 75 dan 4.091 di level 80 melawan hit rata-rata level itu (288 dan 334), berbanding 2.778 dan 2.669 sekarang.
- **D2 sebagai kebiasaan:** durasi Intimidate 8 detik dan cooldown 7,0 detik, jadi bisa dijaga terus selama bertarung di dalam radius 4,8 meter.

**D4: body armour.** Semua contoh memakai quality 20%, dua rune yang sama dengan Briskwrap (+75 life dan 18% lightning, tanpa baris Bonded), 27% cold resistance, dan +15 Dexterity. **Contoh rare adalah item buatan, bukan listing.**

| Body armour | Life | Evasion | Armour | Total EHP | EHP physical (hit kecil / rata-rata / besar) | Stun per hit yang kena |
|---|---|---|---|---|---|---|
| Briskwrap sekarang (quality 1%) | 1.956 | 2.446 | 0 | 5.392 | 2.963 / 2.963 / 2.963 | 16% / 32% / 48% |
| Hardleather Coat hemat: 40% increased Evasion Rating, +80 life | 2.040 | 3.494 | 0 | 6.402 (+19%) | 3.445 semua (+16%) | 15% / 31% / 46% |
| Hardleather Coat menengah: 60% increased Evasion Rating, +120 life | 2.082 | 3.758 | 0 | 6.786 (+26%) | 3.630 semua (+23%) | 15% / 30% / 45% |
| Dastard Armour hemat: 40% increased Armour and Evasion, +80 life | 2.114 | 2.911 | 662 | 6.164 (+14%) | 4.990 / 4.106 / 3.816 (+68% / +39% / +29%) | 0% / 23% / 38% |
| **Dastard Armour menengah: 60% increased Armour and Evasion, +120 life** | 2.156 | 3.089 | 757 | 6.412 (+19%) | **5.497 / 4.426 / 4.106** (+86% / +49% / +39%) | 0% / 22% / 36% |
| Dastard Armour bagus: 80% increased Armour and Evasion, +60 Armour, +50 Evasion Rating, +170 life | 2.208 | 3.559 | 1.019 | 6.954 (+29%) | 6.651 / 5.152 / 4.630 (+124% / +74% / +56%) | 0% / 20% / 34% |
| Dastard Armour menengah, ditambah 25% chaos resistance | 2.156 | 3.089 | 757 | 6.695 (+24%) | sama dengan menengah | sama dengan menengah |

- **Hardleather Coat menang di Total EHP biasa, Dastard Armour menang jauh melawan physical.** Karena keluhannya hit physical, saran 30 Desember (Hardleather Coat) diganti Dastard Armour.
- **Base Dastard Armour** (data PoB): level 65, armour 303 dan evasion 276, butuh 67 Strength dan 67 Dexterity, implicit +(60–80) to maximum Life (contoh memakai 70).
- **Base hybrid lain sedikit di bawahnya** dengan mod yang sama (60%, +120 life): Maji Platemail (level 65, angka dasar sama, tanpa implicit) Total EHP 6.196 dan EHP physical 5.315 / 4.280 / 3.971. Golden Mail (level 62, butuh 54 Strength dan 54 Dexterity) 6.073 dan 4.843 / 4.046 / 3.760. Shrouded Mail (level 70, implicit 20–25% satu elemental resistance) 5.972 dan 4.917 / 4.046 / 3.760 kalau implicit-nya menggantikan suffix cold (cold jadi 63%).
- **Runeforged Dastard Armour bukan pilihan untuk keluhan ini.** Armour dan evasion dasarnya lebih rendah (180 dan 164, berbanding 303 dan 276), ditukar dengan Runic Ward 236. Total EHP 6.717, tapi EHP physical 4.814 / 4.191 / 4.003, di bawah Dastard Armour biasa. Menurut poe2db, Runic Ward hanya menyerap damage yang seharusnya mematikan dan pulih 5% per detik, jadi kurang berguna melawan banyak hit beruntun.
- **Syarat pengganti Briskwrap:**
  - **Dexterity.** Tanpa Briskwrap (+21) Dexterity tinggal 82, sedangkan Herald of Plague butuh 92. Body armour baru harus membawa minimal 10 Dexterity. Kalau satu node Attribute Dexterity sudah dipindah ke Intelligence untuk Despair (saran level 69), minimal 15.
  - **Strength.** Dastard Armour butuh 67, sekarang 73, jadi sisa Strength tinggal 6 (sebelumnya 13). Pengganti Ghoul Bond (+21 Strength) nantinya harus membawa minimal 15 Strength, bukan 8.
  - Cold resistance minimal 27%, atau cold turun dari 68% ke 41%.
  - Dua socket dan dua rune baru, karena rune yang sekarang tertinggal di Briskwrap.
  - Yang hilang: deflection dari Briskwrap (deflect chance 7% ke 0%, sudah masuk hitungan), flask charge dari corpse, dan Frenzy Charge dari corpse. Dua yang terakhir tidak dihitung PoB.
  - Movement speed modifier 1,25 ke 1,24 di PoB.
- Poison DPS tidak berubah di semua contoh.

**D7: helmet, gloves, dan boots.** Contoh memakai mod yang sama dengan gear sekarang (life, resistance, attribute, movement speed), hanya base-nya yang diganti, dengan 60% increased defence dan quality 20%. Ini juga item buatan.

| Yang diganti | Evasion | Armour | Total EHP | EHP physical (hit kecil / rata-rata / besar) |
|---|---|---|---|---|
| Helmet saja, evasion (Woven Cap) | 3.310 | 0 | 6.092 (+13%) | 3.270 semua (+10%) |
| Helmet saja, hybrid (Warded Helm) | 2.622 | 447 | 5.588 (+3,6%) | 4.062 / 3.537 / 3.378 (+37% / +19% / +14%) |
| Gloves saja, evasion (Stalking Bracers) | 3.000 | 0 | 5.780 (+7,2%) | 3.157 semua (+6,5%) |
| Gloves saja, hybrid (Steelmail Gauntlets) | 2.654 | 222 | 5.626 (+4,3%) | 3.537 / 3.268 / 3.198 (+19% / +10% / +8%) |
| Boots saja, evasion (Cinched Boots) | 3.270 | 0 | 5.871 (+8,9%) | 3.140 semua (+6,0%) |
| Boots saja, hybrid (Veteran Sabatons) | 2.751 | 334 | 5.621 (+4,2%) | 3.708 / 3.329 / 3.184 (+25% / +12% / +7%) |
| **Set: Dastard Armour, tiga lainnya evasion** | 5.330 | 757 | **7.946** (+47%) | **6.509 / 5.241 / 4.862** (+120% / +77% / +64%) |
| Set: Dastard Armour, helmet hybrid, gloves dan boots evasion | 4.641 | 1.204 | 7.621 (+41%) | 7.486 / 5.615 / 5.024 (+153% / +90% / +70%) |
| Set: keempatnya hybrid | 3.777 | 1.760 | 7.081 (+31%) | 8.339 / 5.936 / 5.151 (+181% / +100% / +74%) |
| Set: keempatnya evasion (Hardleather Coat) | 5.999 | 0 | 8.403 (+56%) | 4.341 semua (+47%) |
| Briskwrap tetap, tiga lainnya hybrid | 3.135 | 1.004 | 5.974 (+11%) | 5.598 / 4.336 / 3.897 (+89% / +46% / +32%) |

- **Set yang disarankan: Dastard Armour dan tiga lainnya evasion.** Paling seimbang: Total EHP +47%, EHP physical +77% melawan hit rata-rata, dan evade chance 47% di level 70. Kalau masih sering mati oleh physical, helmet hybrid menukar sedikit Total EHP dengan armour 1.204.
- **Semua hybrid paling kuat melawan physical tapi paling lemah di Total EHP** (+31%), dan tiap potong butuh Strength: Warded Helm 50, Steelmail Gauntlets 44, dan Veteran Sabatons 47 (data PoB).
- **Base evasion (data PoB).** Level 65: Woven Cap (evasion 296, 91 Dexterity), Stalking Bracers (148, 80 Dexterity), dan Cinched Boots (222, 86 Dexterity). Level 70: Desert Cap (311, 99 Dexterity), Grand Bracers (155, 87), dan Cavalry Boots (233, 93). Base level 70 hanya menambah sekitar 2% Total EHP di atas base level 65, dan Desert Cap butuh 99 Dexterity, lebih dari Dexterity di contoh (97).
- **Boots:** Plague Slippers membawa Energy Shield (total 81). Kalau diganti boots evasion murni, Energy Shield jadi 0 dan maximum hit physical turun 2.037 ke 1.956 di contoh boots saja.
- **Mod lama harus ikut.** Tiap potong harus membawa life dan resistance yang sama, boots tetap 25% movement speed, dan helmet minimal 20 Intelligence.

**D5 dan D9: poin ascendancy.** Terpakai 4 dari 8. Teks dari poe2db (dibuka 1 Januari 2027).

- **Into the Shadows** (2 poin, lewat node kecil Reduced Enemy Detection Range): aktif sendiri saat kena Hit, tanpa cost, cooldown 8 detik. Masuk Stealth, membuat satu Shade, dan "Cannot be detected for 2 seconds after entering Stealth". Pilih satu: Elusive Shade ("Deflect all Hits while in Stealth") atau Veil of Night ("Deflected Hits do not break Stealth").
  - Untuk keluhan dikeroyok: hit pertama memicu Stealth, musuh kehilangan target 2 detik, dan selama Stealth semua Hit ter-deflect (di PoB, hit yang ter-deflect 40% lebih kecil). Jendela itu bisa dipakai untuk mundur atau minum flask.
  - PoB tidak menghitung skill ini, jadi tidak ada angka EHP-nya.
- **Soul Collector** (2 poin, lewat node kecil Life and Mana on Kill): 1% life dan 1% mana per kill, sekitar 20 life dan 8 mana. Killstreak: 25 kill memberi 15% more Evasion and Energy Shield, 150 memberi 30% increased Damage, 250 memberi 8% increased Skill Speed, 350 memberi Intimidate saat kill, dan 450 memberi 10% increased Movement Speed. Setelah 8 detik tanpa kill, hitungan kembali ke milestone terakhir.
  - 15% more Evasion dihitung di engine: Total EHP +5,1% dan EHP physical +4,5%. Bonus damage di 150 kill belum dihitung.
- **Urutan yang disarankan:** Into the Shadows dulu (poin 5–6), Soul Collector sesudahnya (poin 7–8).
- **Cara mendapat poin:** menurut poe2db, poin ke-5 dan 6 lewat Trial of the Sekhemas dengan Djinn Barya 3 lantai atau Trial of Chaos dengan Inscribed Ultimatum 10 trial, dan poin ke-7 dan 8 lewat Djinn Barya 4 lantai atau menamatkan Trial of Chaos sampai boss-nya. Keterangan di halaman itu tidak konsisten, jadi cek syaratnya di game.

**D8: pemulihan.** Tier mod dari data PoB.

- **Leech di gloves:** suffix "Leech (5–9,9)% of Physical Attack Damage as Life". Dengan 8%: 42,8 life per detik melawan musuh biasa dan 53,3 melawan boss (PoB). Tier 8–9,9% hanya ada di gloves, tier 6–7,9% juga ada di ring.
- **Life per kill:** suffix "Gain (41–53) Life per enemy killed" (level 55) ada di gloves, ring, dan dagger. Tier di atasnya, 54–68 (level 66), hanya di gloves dan dagger. PoB tidak mengubahnya jadi angka per detik. Dengan 50 life per kill ditambah Leeching Toxins (59), tiap kill memulihkan sekitar 109 life. Paling cocok untuk kerumunan.
- **Life per hit:** suffix gloves "Gain 5 Life per Enemy Hit with Attacks" hanya 16,5 life per detik.
- **Life Leech II di socket ke-5 Viper Strike:** 87,7 life per detik melawan musuh biasa dan 109,1 melawan boss, tapi memakai socket yang lebih berharga untuk Swift Affliction II.
- Suffix itu berebut tempat dengan resistance. Victory Touch sekarang punya tiga suffix: 17% lightning, 15% fire, dan Gain 4 Mana per enemy killed.

#### Rencana poison ("master of poison")

Urut dari yang paling murah. Persentase dibanding Poison DPS 73.868 melawan boss (53.078 melawan musuh biasa), masing-masing langkah dihitung sendiri kecuali disebut lain.

| No. | Langkah | Poison DPS, boss | Catatan |
|---|---|---|---|
| P1 | Viper Strike ke gem level 16 (karakter level 66 sudah cukup) | 78.379 (+6,1%) | Musuh biasa 56.325. Mana cost 28 ke 31. Butuh Uncut Skill Gem level 16, yang tidak ada di stok tercatat |
| P2 | Passive point 13–16: Material Solidification dan jalurnya | 82.280 (+11,4%) | Musuh biasa 59.514 (+12,1%), Hit DPS +13,3%. Urutan dengan Chakra of Thought ada di "Rencana 20 poin dari level 65" |
| P3 | Socket ke-5 di Viper Strike (Perfect Jeweller's Orb), diisi Swift Affliction II | 91.510 (+23,9%) | Gem-nya tercatat disimpan sejak 24 Desember 2026. Mana cost tetap. Durasi poison 4,76 ke 4,28 detik |
| P4 | Dagger off hand baru. Loath Etcher tidak punya "+Level of all Melee Skills" | 95.599 (+29,4%) | Contoh menengah di base yang sama: 120% increased Physical Damage, adds 20–35 Physical Damage, +2 melee. Mana cost 34 |
| P5 | Dagger main hand baru, dengan mod yang sama | 107.524 (+45,6%) bersama P4 | Base sama dengan sekarang. Hit DPS +50%. Mana cost 37 |
| P6 | "+Level of all Melee Skills" di gloves atau amulet | +1 level: +6,1%. +2 level: +13,3% | Suffix. Gloves sampai +2 (mod level 41), amulet +2 (level 41) atau +3 (level 75). Sekarang amulet +1 dan gloves 0 |
| P7 | Anoint di Tempest Clasp, yang belum punya anoint | Lasting Trauma +16,8%, Crippling Toxins +11,3% | Belum dicek apakah anoint tersedia di patch ini. Daftarnya di bawah |
| P8 | Passive point 17–20: Attribute (diisi Intelligence), dua Critical Damage, dan Faster Poison | 89.538 (+21,2%) bersama P2 | Musuh biasa 64.954 (+22,4%) |
| P9 | Dua dagger kelas atas | 157.033 sampai 175.493 (+113% sampai +138%), tergantung base | Contoh bagus: 145% dan 30% increased Physical Damage, adds 26–45, +3 melee. Mana cost 42 |
| P10 | Despair ke gem level 16, sebelum main di atas Waystone tier 8 | menjaga bonus Despair: +22% melawan boss, +44% melawan musuh biasa | Butuh 116 Intelligence: isi poin 17 dengan Intelligence (117). Rinciannya ada di daftar level 69, nomor 7 |

Gabungan bertahap, semua dihitung di engine (3 stack Withered, tanpa debuff dan banner kecuali kolom keempat):

| Tahap | Poison DPS, boss | Poison DPS, musuh biasa | Boss, dengan Despair, Intimidate, dan War Banner | Mana per detik (dengan banner) |
|---|---|---|---|---|
| Sekarang | 73.868 | 53.078 | 132.373 | 46,2 (55,4) |
| P1 | 78.379 (+6%) | 56.325 | 140.467 | 51,1 (61,3) |
| P1 dan P2 | 87.307 (+18%) | 63.163 | 156.461 | 51,1 (61,3) |
| P1, P2, dan P3 | **108.158** (+46%) | 78.316 | 194.747 | 51,1 (61,3) |
| Ditambah dua dagger contoh menengah (base sama dengan sekarang) | 158.201 (+114%) | 114.535 | 285.074 | 64,3 (77,1) |
| Atau ditambah dua dagger contoh bagus (Hexed Blade) | **247.234** (+235%) | 178.727 | 440.892 | 78,1 (93,6) |
| Contoh bagus, ditambah Chakra of Thought, poin 17–20, dan node ascendancy Poison Damage | 301.717 (+308%) | 218.574 | 531.975 | 90,1 |

- **Mana adalah batas berikutnya.** Mana regen 54,2 per detik, atau 60,3 dengan Chakra of Thought. Mulai tahap dagger, Viper Strike memakai lebih banyak dari itu bahkan tanpa banner. Sisanya harus ditutup mana flask (443 mana, 10 kali pakai) dan mana per kill (Gain 4 Mana per enemy killed di Victory Touch). Melawan boss, tanpa kill, ini perlu diuji dulu.
- **Kenapa "+Level of all Melee Skills" kuat.** Tiap level menaikkan Poison DPS sekitar 6–7% dan menumpuk: +1 78.379, +2 83.718, +3 89.042, +4 95.201, +5 101.351, dan +6 108.329 (+47%). Mana cost ikut naik: 31, 34, 37, 39, 42, dan 46 per serangan, yaitu 51, 56, 61, 64, 69, dan 76 mana per detik.
  - Batas mod menurut data PoB: dagger +1 (level 2 dan 18), +2 (level 36), +3 (level 55), dan +4 (level 81). Amulet +1, +2 (level 41), dan +3 (level 75). Gloves +1 dan +2 (level 41). Sekarang +2: satu dari Maelström Etcher dan satu dari Tempest Clasp.
  - Contoh menengah di kedua tangan tanpa "+Level of all Melee Skills" hanya memberi +13,4%. Menambahkan +2 melee ke Loath Etcher yang sekarang, tanpa mengubah mod lain, sudah +13,3%.
- **Mod physical di dagger masih bisa naik jauh.** "% increased Physical Damage" sekarang 97% di main hand dan 72% di off hand. Tier yang tersedia: 85–109% (level 33), 110–134% (46), 135–154% (60), 155–169% (75), dan 170–179% (82). Ada juga prefix gabungan dengan accuracy, sampai 55–64% (level 65) dan 65–74% (level 70), yang menumpuk dengan tier tadi. Flat physical di kedua dagger sudah tier level 60 (16–24 sampai 28–42). Di atasnya tier level 65 (21–31 sampai 36–53) dan level 75 (26–39 sampai 44–66).
- **Base dagger hanya berpengaruh beberapa persen, mod jauh lebih penting.** Dengan mod contoh menengah yang sama di kedua tangan: Winged Dagger +58,2%, Runeforged Bloodletting Dagger +54,0%, Hexed Blade +48,3%, Parrying Dagger +46,9%, Charged Dirk +44,7%, dan Cinquedea +39,2%. Kalau hanya off hand yang diganti: +26,4% (Cinquedea) sampai +31,1% (Runeforged Bloodletting Dagger). Kalau hanya main hand: +10,2% sampai +15,3%.
  - **Winged Dagger** (level 61, physical 23–69, 1,4 attack per detik, butuh 69 Dexterity dan 49 Intelligence) paling tinggi untuk poison, karena batas 3 poison membuat damage per hit lebih penting daripada kecepatan. Viper Strike jadi 1,32 serangan per detik, berbanding 1,70 dengan base cepat, jadi pemakaian mana ikut turun (48,9 berbanding 62,8 per detik di contoh menengah). Harganya: poison lebih lama terpasang ulang dan serangan terasa lebih berat.
  - **Hexed Blade** (level 67, crit dasar 17,5%, 1,8 attack per detik) paling tinggi untuk Hit DPS: +69% berbanding +51% untuk Winged Dagger.
  - Dengan contoh bagus di kedua tangan: Winged Dagger 175.493 (+138%), Runeforged Bloodletting Dagger 172.841 (+134%), Hexed Blade 167.060 (+126%), Parrying Dagger 165.268 (+124%), Charged Dirk 162.139 (+120%), dan Cinquedea 157.033 (+113%).
  - Angka base cocok dengan halaman Daggers di poe2db (dibuka 1 Januari 2027). Menurut data PoB, base Runeforged adalah hasil mengubah base biasa (runeforging). Caranya di game belum dicek.
- **Syarat attribute dagger:** main hand baru harus membawa minimal 8 Intelligence (Maelström Etcher +17) dan off hand minimal 17 Dexterity (Loath Etcher +28), lebih banyak kalau Briskwrap sudah diganti. Hitung ulang tiap ganti gear.
- **Socket ke-5 (P3).** Perfect Jeweller's Orb: "Sets a Skill Gem to have 5 Support Gem Sockets" (poe2db). Pilihan isi, dibanding susunan sekarang:

  | Support di socket ke-5 | Poison DPS, boss | Catatan |
  |---|---|---|
  | Heft | +30,9% | Hit DPS +28%. Mana cost 34. Support tier 5, dan stok uncut gem yang tercatat tidak punya level 5. Merah, jadi kebutuhan Strength +5 |
  | **Swift Affliction II** | **+23,9%** | Tercatat disimpan. Tanpa tambahan mana. Durasi poison 10% lebih pendek |
  | Close Combat II | +17,2% | Support tier 5. Mana cost 34 |
  | Close Combat I | +10,9% | Tercatat disimpan. Mana cost 34 |
  | Chaos Attunement | +9,5% | Tercatat disimpan. Mana cost 34 |
  | Rapid Attacks II | +6,6% | Sedang dipakai di Ethereal Knives |
  | Life Leech II | +1,9% | 87,7 life per detik melawan musuh biasa. Pilihan kalau yang dicari pemulihan |

  Inexorable Critical (+23,8%) dan Overextend (+20,3%) juga tinggi di PoB, tapi teks dan syaratnya belum dicek di poe2db.
- **Empat support sekarang sudah yang terbaik.** Melepas salah satunya memotong 23–29%, dan tidak ada pengganti tunggal yang lebih baik. Mengganti Concentrated Area dengan Heft hampir sama (+0,2% melawan boss), menghilangkan penalti area, dan menaikkan mana cost ke 34. Bersama Swift Affliction II di socket ke-5 hasilnya 91.585 (+24,0%).
- **Anoint (P7)**, dari pencarian 1.048 notable di engine:

  | Anoint | Poison DPS, boss | Catatan |
  |---|---|---|
  | Lasting Trauma | +16,8% | 5% reduced Attack Speed, 30% increased Magnitude of Ailments you inflict, 20% increased Duration of Damaging Ailments on Enemies. Hit DPS -4,5% |
  | Crippling Toxins | +11,3% | 25% chance for Attacks to Maim on Hit against Poisoned Enemies, 25% increased Magnitude of Poison you inflict |
  | Relinquish Your Life | +10,0% | Gain 21% of Damage as Extra Chaos Damage, 53% increased Life Cost of Skills. Skill build ini memakai mana, bukan life. Hit DPS +12,2% |
  | Lasting Toxins | +9,2% | 10% increased Skill Effect Duration, 40% increased Poison Duration |
  | Deterioration | +9,0% | 20% increased Magnitude of Damaging Ailments you inflict |
  | Building Toxins | +7,7% | 20% reduced Poison Duration, targets can be affected by +1 of your Poisons at the same time |
  | Chakra of Thought | +4,9% | Total EHP +8,5% dan Hit DPS +11,7%. Menghemat 4 passive point |
  | Mental Perseverance | 0% | Total EHP +10,9% dan EHP physical +10,7%. 10% of Damage is taken from Mana before Life, +15 to Intelligence (Intelligence 127, cukup untuk Despair level 17) |

  Tidak dipakai: Low Tolerance (+27,0% di PoB, tapi dihitung berlebihan), First Sting (+13,5%) dan Moment of Truth (+8,5%) yang bersyarat, dan Cooked (+10,6%, Total EHP -3,1%).
- **Node ascendancy Poison Damage** (node kecil di sebelah titik awal, 12% increased Magnitude of Poison): 77.861 (+5,4%) dengan 1 poin. Notable di belakangnya, Lethal Venom, tetap dilewati (lihat bagian Ascendancy), jadi ini hanya untuk poin sisa.
- **Patokan per mod, untuk menilai gear** (masing-masing sendiri, Poison DPS melawan boss): Adds 10–18 Physical Damage to Attacks +8,1%, 20% increased Critical Hit Chance +6,6%, 10% increased Magnitude of Poison +4,5%, 20% increased Critical Damage Bonus +4,2%, 20% increased Global Physical Damage +3,9%, dan 10% increased Attack Speed +3,5%. Chaos Damage tetap 0%.

### Langkah level 69, endgame (31 Desember 2026). Riwayat

Sebagian masih berlaku: nomor 3 (quality armour), 4 (resistance), 7 (Despair), 8 (chaos resistance), dan 9 (coin). Nomor 1 direvisi, nomor 5 selesai, dan nomor 6 selesai separuh.

Dasar sekarang (import 31 Desember 2026, 11:08, PoB 0.28.1, melawan Pinnacle boss level 67 dengan 3 stack Withered dan penalty -60%, kedua coin sudah dimasukkan): Poison DPS 66.232, Hit DPS 7.772, dan Total EHP 5.360. Dengan Despair dan Intimidate aktif: 87.830, 8.549, dan 5.955. Dengan War Banner ditancapkan juga: Poison DPS 118.672 dan Hit DPS 13.326. Melawan musuh biasa: Poison DPS 47.589, dan 100.367 dengan kedua debuff dan banner.

Sudah selesai 31 Desember 2026: nomor 2 di tabel (Heavy Swing di Dagger Stab), poin 10 dan 11 rencana, dan jewel Oblivion Ichor yang tidak ada di daftar (Poison DPS +6,8% melawan boss, +9,6% melawan musuh biasa).

Sudah selesai 30 Desember 2026 (import 00:15): nomor 1 dan 2 di daftar level 65. Tiga passive point ditambah enam poin baru dipakai untuk poin 1–9 rencana (Poison DPS +24,1% melawan boss, +12,4% melawan musuh biasa), dan Despair naik ke level 14.

Urut dari yang paling murah dan paling terasa. Persentase dibanding dasar di atas.

| No. | Upgrade | Perkiraan |
|---|---|---|
| 1 | Body armour rare di base Hardleather Coat, menggantikan Briskwrap. **Direvisi 1 Januari 2027:** base yang disarankan Dastard Armour | Total EHP 5.360 ke 6.513 (+22%) dengan contoh hemat, sampai 7.805 (+46%) dengan contoh bagus. Evade chance 32% ke 41–46%. Rinciannya ada di "Body armour pengganti Briskwrap" di bawah |
| 2 | **Selesai 31 Desember 2026.** Heavy Swing di socket ke-4 Dagger Stab | Bersama jewel baru, Hit DPS Dagger Stab 20.874 ke 26.185 melawan boss dan 16.020 ke 20.325 melawan musuh biasa, serangan 3,14 ke 2,82 per detik. Opsional: Rapid Attacks I diganti Rapid Attacks II, sekitar +4% lagi |
| 3 | Quality armour ke 20% dengan Armourer's Scrap: Briskwrap (1%), Hypnotic Halo, Plague Slippers, dan Victory Touch (0%) | Evasion 2.446 ke 2.840, evade chance 32% ke 35%, Total EHP 5.360 ke 5.657 (+5,5%). Di tier 15: 4.688 ke 4.901 (+4,5%), evade chance 23% ke 26%. Briskwrap saja menyumbang +1,9%, jadi lewati kalau body armour akan diganti |
| 4 | Tutup resistance ke 75%: fire +4%, cold +7%, lightning +9% | Total EHP 5.360 ke 5.838 (+8,9%), maximum hit elemental 6.328 / 5.786 / 5.473 ke 7.232 semua |
| 5 | **Selesai 1 Januari 2027.** Passive point berikutnya (level 70): poin 12 rencana, Poison Damage kedua | Poison DPS 66.232 ke 69.356 melawan boss dan 47.589 ke 49.834 melawan musuh biasa (+4,7%) |
| 6 | **Level 15 selesai 1 Januari 2027.** Viper Strike ke gem level 15 atau 16 (level karakter sudah cukup untuk keduanya) | Level 15: Poison DPS 70.540 melawan boss (+6,5%), mana cost 26 ke 28. Level 16: 74.848 (+13,0%), mana cost 31. Musuh biasa: 50.687 dan 53.788 |
| 7 | Despair ke gem level 15 atau 16, sebelum main di atas Waystone tier 8 | Tanpa Despair, Poison DPS dengan Intimidate turun 87.830 ke 71.991 melawan boss (-18%) dan 74.488 ke 51.728 melawan musuh biasa (-31%). Level 15 butuh 113 Intelligence dan mempan sampai tier 10, level 16 butuh 116 dan mempan sampai tier 12 |
| 8 | Chaos resistance di gear berikutnya (masih 0%) | Dengan +30%: Total EHP 5.637 (+5,2%), maximum hit chaos 1.985 ke 2.835 (+43%) |
| 9 | Coin slot 1 dengan Magnitude of Ailments dan quality skill | Mulai 24 Chaos saat terakhir dicek (27 Desember 2026), jadi belum sepadan. Belum dicek ulang |

- **Nomor 1, 3, dan 4 bersama-sama belum dihitung.** Kalau resistance ditutup dan chaos resistance +30% sekaligus, Total EHP 6.169 (+15,1%), tanpa quality armour dan tanpa body armour baru.
- **Cara menutup resistance (nomor 4):**
  - Kraken Knuckle (Unset Ring, 7 Exalted saat dicek 28 Desember 2026) menggantikan Corpse Finger menambah 6% all resistance dan 6% lightning: fire 75%, cold 74%, lightning 75%. Listing itu belum dicek ulang dan belum dihitung di PoB.
  - Socket rune yang tercatat di import sudah terisi semua. Mengganti Body Rune di Victory Touch (+60 life) dengan rune resistance menukar life dengan resistance, dan belum dihitung.
  - Hypnotic Halo dan Tempest Clasp masing-masing hanya punya satu prefix kosong, sedangkan resistance adalah suffix, jadi tidak bisa ditambah lewat Exalted Orb.
- **Cara menambah Intelligence untuk Despair (nomor 7), dihitung di engine:**
  - **Yang disarankan:** satu node Attribute Dexterity diganti ke Intelligence. Intelligence 112 ke 117, Dexterity 103 ke 98 (butuh 92), cukup untuk Despair level 16. Mana 761 ke 772, damage dan Total EHP tidak berubah.
  - Tanpa itu, Intelligence kurang 1 untuk level 15 dan kurang 4 untuk level 16.
  - Level 17 (sampai tier 14) butuh 126 dan level 18 (semua tier) butuh 137, jadi nanti butuh Intelligence dari gear juga.
- **Total EHP turun per tier Waystone** karena evasion tidak ikut naik: 5.546 di tier 1, 5.360 di tier 3, 5.205 di tier 5–6, 5.038 di tier 8, 4.880 di tier 11, dan 4.688 di tier 15–16. Tabel lengkapnya ada di bagian Defense `character.md`.
- **+100 maximum Life** menaikkan Total EHP 5,3% (5.643). Pakai sebagai patokan saat membandingkan gear.
- **Mana:** dengan banner, Viper Strike memakai sekitar 51,4 mana per detik, sedikit di bawah mana regen 53,9. Viper Strike level 16 menaikkan mana cost 26 ke 31, jadi pemakaian dengan banner jadi sekitar 61 per detik (hitungan sendiri dari 1,98 serangan per detik).
- **Attribute:** sisa 13 Strength, 11 Dexterity, dan 9 Intelligence. Pengganti gear harus membawa minimal: Hypnotic Halo 20 Intelligence, Maelström Etcher 8 Intelligence, Loath Etcher 17 Dexterity, Briskwrap 10 Dexterity, dan Ghoul Bond 8 Strength.
- **Batasan gear:** kedua ring harus tetap Unset Ring. Ketiga resistance sudah di bawah 75%, jadi pengganti gear yang membawa resistance harus membawa minimal jumlah yang sama.
- **Yang perlu dicek di game:** apakah masih ada passive point yang belum dipakai. Resistance di panel karakter sudah dicocokkan di level 71 (71 / 75 / 66 / 0, sama dengan PoB).

#### Body armour pengganti Briskwrap (dihitung 30 Desember 2026)

**Direvisi 1 Januari 2027:** base yang disarankan sekarang Dastard Armour (armour dan evasion), karena keluhannya hit physical. Tabel di bawah tetap benar untuk Total EHP biasa, tapi tidak menghitung hit pure physical. Perbandingan barunya ada di "D4: body armour" di "Langkah level 70 (1 Januari 2027)".

Briskwrap dipakai sejak act 4. Base-nya Rhoahide Coat (level 22, evasion dasar 168 menurut poe2db), mod-nya roll rendah (72% dari 60–100% increased Evasion Rating, deflection 21% dari 20–30%), dan tidak ada mod life. Base evasion tertinggi yang requirement-nya terjangkau sekarang punya evasion dasar 405.

**Dihitung ulang di level 69 (31 Desember 2026):** persentasenya sama. Dasar 5.360, contoh hemat 6.513 (+22%), tanpa life 6.933 (+29%), contoh bagus 7.805 (+46%), dan Sleek Jacket 7.260 (+35%). Di tier 15: 4.688 ke 5.493, 5.679, 6.394, dan 6.214. Tabel di bawah masih angka level 67.

Dihitung dengan engine PoB melawan Pinnacle boss, penalty -60%, tanpa Intimidate. Semua contoh memakai dua rune yang sama dengan Briskwrap (Greater Body Rune dan Greater Storm Rune) dan quality 20%. **Contoh rare di tabel adalah item buatan, bukan listing.**

| Body armour | Life | Evasion | Evade chance | Deflect chance | Total EHP, tier 3 | Total EHP, tier 15 |
|---|---|---|---|---|---|---|
| Briskwrap sekarang (quality 1%) | 1.918 | 2.446 | 32% | 7% | 5.289 | 4.627 |
| Briskwrap, quality 20% | 1.918 | 2.595 | 33% | 8% | 5.391 (+1,9%) | 4.688 |
| Briskwrap roll sempurna (100% evasion, 30 Dexterity, 30% cold, deflection 30%), quality 20% | 1.918 | 2.746 | 34% | 11% | 5.612 (+6,1%) | 4.850 |
| Hardleather Coat hemat: +100 life, 50% increased Evasion Rating, 25% cold, +12 Dexterity | 2.023 | 3.626 | 41% | 9% | 6.432 (+22%) | 5.424 (+17%) |
| Hardleather Coat tanpa life: 70% increased Evasion Rating, +100 Evasion Rating, 30% cold, +15 Dexterity | 1.918 | 4.439 | 46% | 10% | 6.842 (+29%) | 5.605 (+21%) |
| Hardleather Coat bagus: +150 life, 70% increased Evasion Rating, +100 Evasion Rating, 30% cold, +15 Dexterity, 25% chaos | 2.076 | 4.439 | 46% | 10% | 7.714 (+46%) | 6.319 (+37%) |
| Sama, tapi 30% lightning menggantikan chaos | 2.076 | 4.439 | 46% | 10% | 7.681 (+45%) | 6.292 |
| Sleek Jacket (evasion dan Energy Shield), mod sama dengan contoh bagus, 70% increased Evasion and Energy Shield | 2.076 | 3.575 | 40% | 0% | 7.181 (+36%) | 6.146 (+33%) |

- **Sebagian besar kenaikannya dari evasion.** Evasion item 292 (Briskwrap) jadi 729 di contoh hemat dan 1.030 di contoh bagus. Mod life 150 ditambah satu resistance (chaos atau lightning) menambah sekitar 12–13% lagi di atasnya.
- **Briskwrap dengan roll lebih bagus tidak sepadan:** paling banyak +6,1%.
- **Base yang dicari: Hardleather Coat** (poe2db: evasion 405, level 58, 92 Dexterity). Implicit-nya "Gain Deflection Rating equal to (15–20)% of Evasion Rating" (contoh memakai 17%), hampir sama dengan mod deflection Briskwrap, jadi deflect chance naik.
  - Base pure evasion di atasnya butuh Dexterity lebih banyak: Runner Vest 94 (evasion 412, level 59), Lizardscale Coat 98 (432, level 62), Exquisite Vest 105 (425, level 61), Belted Coat 116 (451, level 67), Swiftstalker Coat 121 (451, level 65), dan Slipstrike Vest 121 (519, level 70).
  - Sleek Jacket (evasion 248, Energy Shield 76, level 65, 67 Dexterity dan 67 Intelligence) tidak punya deflection, tapi maximum hit-nya lebih tinggi karena Energy Shield 413: physical 2.489 berbanding 2.157 di contoh bagus.
- **Dengan contoh bagus:** cold 71%, chaos 25%, maximum hit chaos 1.959 ke 2.822, maximum hit physical 1.999 ke 2.157.
- **Yang hilang kalau Briskwrap dilepas:**
  - Flask charge dari corpse (2 life dan 3 mana tiap 3 detik). Ini membantu mana flask saat mapping. PoB tidak menghitungnya, jadi mana bisa terasa lebih sempit.
  - Frenzy Charge dari corpse (25% tiap 3 detik). Tidak pernah diaktifkan di config, jadi tidak ada di angka mana pun di catatan ini.
- **Syarat pengganti:**
  - Dexterity tanpa Briskwrap tinggal 82. Herald of Plague butuh 92 dan Hardleather Coat sendiri butuh 92, jadi pengganti harus membawa minimal 10 Dexterity. Cara yang tidak bergantung pada mod item: dua node Attribute Strength diganti ke Dexterity (Strength 73 ke 63, masih di atas 60 yang dibutuhkan kalau Heavy Swing dipasang di Dagger Stab). Belum dihitung di PoB.
  - Cold resistance minimal 27%, atau cold turun dari 68% ke 41%.
  - Dua socket dan dua rune baru, karena rune yang sekarang tertinggal di Briskwrap.
- Poison DPS tidak berubah di semua contoh.

### Langkah level 65 (28 Desember 2026). Riwayat

Dasar waktu itu (import 28 Desember 2026, 23:43, PoB 0.28.1, melawan Pinnacle boss level 60 dengan 3 stack Withered dan penalty -50%, kedua coin sudah dimasukkan): Poison DPS 47.640, Hit DPS 6.579, dan Total EHP 6.263. Dengan Despair dan Intimidate aktif: 63.175, 7.237, dan 6.959. Dengan War Banner ditancapkan juga: Poison DPS 85.883 dan Hit DPS 11.335.

Sudah selesai 28 Desember 2026 (import 15:19 dan 23:43): Despair level 13 (nomor 1 di daftar level 61), Viper Strike level 14 (nomor 2; perkiraannya Poison DPS +6%, hasilnya +6,3%), War Banner level 13, kedua flask baru, dan 3 poin level 62 (Poison DPS +3,3%).

| No. | Upgrade | Perkiraan |
|---|---|---|
| 1 | 3 passive point yang belum dipakai: tiga Attribute (Intelligence) menuju Honed Blade | Damage belum naik. Intelligence 92 ke 107, cukup untuk Despair level 14. Lanjutannya ada di "Rencana 20 poin dari level 65" |
| 2 | Despair ke gem level 14, sebelum masuk area dengan musuh di atas level 66 | Tanpa ini Despair tidak mempan di sana (Poison DPS -18% melawan boss, -31% melawan musuh biasa). Butuh Uncut Skill Gem level 14 dan 103 Intelligence |
| 3 | Socket ke-4 Dagger Stab (sudah terbuka, masih kosong): Heavy Swing | Perkiraan lama: hit Dagger Stab +25–28%, belum dihitung ulang di level 65. Kebutuhan Strength support merah 55 ke 60, Strength sekarang 68 |
| 4 | Chaos resistance di gear berikutnya (masih 0%) | Belum dihitung per item |
| 5 | Resistance untuk penalty -60%: sekarang jadi 71 / 68 / 66 | Kraken Knuckle (Unset Ring, 7 Exalted saat dicek 28 Desember 2026) menambah 6% all resistance dan 6% lightning dibanding Corpse Finger. Belum dihitung di PoB |
| 6 | Coin slot 1 dengan Magnitude of Ailments dan quality skill | Mulai 24 Chaos saat terakhir dicek, jadi belum sepadan. Belum dicek ulang |

- **Angka defense memakai musuh level 60.** Dengan musuh level 65, Total EHP 5.856, evade chance 34%, dan deflect chance 8%.
- **Mana:** dengan banner, Viper Strike memakai sekitar 51,5 mana per detik, sedikit di atas mana regen 49,7. Menurut user, mana masih aman saat main, jadi node mana tidak diprioritaskan.
- **Attribute:** sisa 13 Strength, 11 Dexterity, dan 0 Intelligence. Pengganti Hypnotic Halo (+29 Intelligence) atau Maelström Etcher (+17) harus membawa Intelligence yang sama, sampai tiga node Attribute di rencana diambil.
- Batasan gear dari daftar level 61 masih berlaku: kedua ring harus tetap Unset Ring, dan lightning resistance hanya lebih 1%.

### Langkah level 61 (28 Desember 2026). Riwayat

Dasar waktu itu (import 28 Desember 2026, 00:43, PoB 0.28.1, melawan Pinnacle boss level 60 dengan 3 stack Withered dan penalty -50%, kedua coin sudah dimasukkan): Poison DPS 43.394, Hit DPS 5.968, dan Total EHP 6.097. Dengan Despair dan Intimidate aktif: 57.544, 6.565, dan 6.775. Dengan War Banner ditancapkan juga: Poison DPS 78.131 dan Hit DPS 10.307.

Perkiraan nomor 2 dan 3 di tabel berasal dari import 27 Desember 2026, 18:24, dihitung tanpa debuff dan tanpa banner, dan belum dihitung ulang.

Sudah selesai 28 Desember 2026 (import 00:43): poin level 60 dan 61 ke Attack Speed dan Tenfold Attacks (attack speed Viper Strike 1,55 ke 1,65 per detik, Strength 58 ke 68), War Banner level 7 dengan Prolonged Duration II di slot dari Corpse Finger, dan Clarity I di Withering Presence. Selama banner ditancapkan, Poison DPS +36% melawan boss dan +35% melawan musuh biasa.

Sudah selesai 27 Desember 2026 (import 23:00): Intimidate level 13 (Efficiency II, Magnified Area II) menggantikan Blade of Night, Despair level 12 (Focused Curse, Efficiency II) mengisi slot bekas Eclipse, dan Herald of Plague naik ke level 13. Dengan kedua debuff aktif, Poison DPS +33% melawan boss dan +55% melawan musuh biasa, hit +10%, Total EHP +11%.

Sudah selesai 27 Desember 2026 (import 22:26): 3 passive point ke Attribute (Strength), Critical Damage, dan Critical Damage berikutnya. Poison DPS +6,9% melawan boss dan +7,3% melawan musuh biasa, hit +5,0%, Strength 53 ke 58.

Sudah selesai 27 Desember 2026: Body Rune di Victory Touch (Total EHP +3,6%), quality Maelström Etcher 20% (Poison DPS +3,5%, hit +5%), Viper's Bite level 13 (poison serpent +5%), coin Integrated Efficiency di slot 1 (Poison DPS +14%, hit boss -12%, hit musuh biasa -3%), dan socket ke-4 Viper's Bite berisi Heavy Swing (poison serpent +24%, attack speed skill itu 1,42 ke 1,27).

| No. | Upgrade | Perkiraan |
|---|---|---|
| 1 | Despair ke gem level 13, sebelum masuk area dengan musuh di atas level 61. Karakter sudah level 61, jadi ini yang paling mendesak | Tanpa ini Despair tidak mempan di sana (Poison DPS -18% melawan boss, -30% melawan musuh biasa). Butuh Uncut Skill Gem level 13 dan 92 Intelligence (sekarang 87) |
| 2 | Viper Strike ke gem level 14 (Uncut Skill Gem level 14, sudah bisa dipakai sejak level 58) | Poison DPS +6%, hit +7–8% |
| 3 | Coin slot 1 dengan Magnitude of Ailments dan quality skill. Mulai 24 Chaos (roll rendah: 15% dan 6%), jadi belum sepadan | Dengan roll 23% dan 10%, Poison DPS sekitar +4% dari coin sekarang |
| 4 | Chaos resistance di gear berikutnya | Belum dihitung per item |
| 5 | Resistance untuk penalty -60%: sekarang jadi 71 / 68 / 66 | Kraken Knuckle (Unset Ring, 7 Exalted saat dicek 28 Desember 2026) menambah 6% all resistance dan 6% lightning dibanding Corpse Finger. Belum dihitung di PoB |

Sudah selesai dan dikeluarkan dari tabel: poin level 60 dan 61 (perkiraan Poison DPS +3,1%, hit +6,7%) dan War Banner (perkiraan +37%, hasilnya +36%).

- **Cara menambah 5 Intelligence untuk Despair level 13:** mod Intelligence di gear berikutnya, atau satu node Attribute diganti dari Dexterity ke Intelligence (Dexterity 103 ke 98, masih di atas 92). Pilihan kedua belum dihitung di PoB.

**Riwayat: pilihan untuk poin level 60 dan 61 (sudah dipakai: Attack Speed, lalu Tenfold Attacks)**

Dihitung setelah ketiga node di atas diambil. Semua node yang menempel ke tree diuji satu per satu, begitu juga pasangan dua node. Angka melawan Pinnacle boss, lalu musuh biasa di dalam kurung.

| Pilihan | Dengan 1 poin | Dengan 2 poin |
|---|---|---|
| Attack Speed (3%), lalu Tenfold Attacks (4% increased Attack Speed, +10 Strength) | Poison DPS +1,4% (+1,3%), hit +2,9% | Poison DPS +3,1% (+3,1%), hit +6,7%, Total EHP +1,1%, life +21 |
| Finish the Job, lalu Critical Damage (15%) di belakangnya | Tidak ada, bonusnya bersyarat | Poison DPS +3,2% (+3,4%), hit +2,4% (+2,1%) |
| Evasion and Energy Shield di sebelah Shadewalk, lalu node yang sama di belakangnya | Total EHP +1,7% (+1,9%) | Total EHP +3,9% (+4,2%) |

- **Saran: Attack Speed, lalu Tenfold Attacks.** Poin pertamanya langsung berguna, dan hit serta Dagger Stab ikut naik.
- Attack Speed yang dimaksud adalah yang tersambung langsung ke Tenfold Attacks, di sebelah node Attack Damage yang sudah diambil. Attack Speed satunya (di sebelah node Strength) dan Skill Speed di sebelah Nimble Hands memberi angka yang sama untuk 1 poin, tapi dari Attack Speed itu Tenfold Attacks masih dua poin lagi, dan Skill Speed tidak menuju ke sana.
- Bonus Tenfold Attacks "6% increased Attack Speed if you've been Hit Recently" tidak dihitung.
- Attack speed yang lebih tinggi juga menaikkan pemakaian mana per detik.
- Finish the Job hanya aktif melawan musuh High Alert atau Low Life, jadi poin pertamanya sering kosong.
- Moment of Truth dan Critical Damage kecil sebelum node itu masih terlihat paling tinggi di PoB (+8,7% dan +4,3%). Tetap jangan diambil, alasannya ada di "Passive tree".

**Riwayat: pilihan 3 poin di level 59 (sudah dipakai)**

Dihitung dari import 21:09, dasar Poison DPS 39.950 dan Hit DPS 5.359.

| Pilihan 3 poin | Poison DPS | Hit DPS | Lainnya |
|---|---|---|---|
| **Attribute, Critical Damage, Critical Damage (diambil)** | +6,9% (+7,3%) | +5,0% (+4,3%) | +5 attribute pilihan, diisi Strength |
| Attack Speed, Attribute, Critical Damage | +4,9% (+5,0%) | +5,5% (+5,1%) | +5 attribute pilihan |
| Attack Speed, Tenfold Attacks, Attack Speed | +3,9% (+3,8%) | +8,7% | Total EHP +1,1%, +10 Strength |

Hasil di import 22:27 sama dengan perkiraan: Poison DPS 42.721 melawan boss dan 32.960 melawan musuh biasa.

- **Socket Dagger Stab tidak bisa ditambah dengan Jeweller's Orb** (sudah dicoba di game), karena skill ini bawaan dagger. Menurut [Maxroll](https://maxroll.gg/poe2/resources/skills-in-path-of-exile-2), jumlah socket skill bawaan item mengikuti level skill: 3 di level 10, 4 di level 15, 5 di level 20. Bonus +level dari gear tampaknya tidak dihitung (sekarang level 14, +2 = 16, socket masih 3). Level 15 butuh karakter level 64. Isi socket ke-4 nanti dengan Heavy Swing: hit Dagger Stab +25–28%. Heavy Swing ketiga ini menaikkan kebutuhan Strength support merah dari 50 ke 55 (dihitung dari susunan import 23:00), dan Strength sekarang 58.
- **Dagger Stab sebelum level 64:** hanya bisa mengganti Rapid Attacks I. Rapid Attacks II memberi hit +4% (2,98 ke 3,09 serangan per detik). Heavy Swing memberi hit +10–13%, tapi serangan turun ke 2,36 per detik. Sejak import 22:26 Strength 58, jadi sudah bisa dipasang.
- **Strength:** sekarang 68, sisa 13 (import 28 Desember 2026, 00:43). Gem Intimidate level 13 butuh 51, dan 11 support merah yang terpasang butuh 55 (termasuk Prolonged Duration II di War Banner), jadi 60 kalau ditambah Heavy Swing ketiga. Pengganti Ghoul Bond (+21) harus memberi minimal 14 Strength. Hitung ulang sebelum mengganti gear yang memberi Strength.
- **Dexterity:** sisa 11, karena Herald of Plague level 13 butuh 92. Pengganti Loath Etcher (+28) harus memberi minimal 17 Dexterity supaya Herald of Plague tetap aktif.
- **Intelligence:** sisa 5, karena Despair level 12 butuh 82. Supaya Despair tetap aktif, pengganti Hypnotic Halo (+29) harus memberi minimal 24 Intelligence dan pengganti Maelström Etcher (+17) minimal 12.
- **Kedua ring harus tetap Unset Ring**, supaya slot Ethereal Knives (Dread Band) dan War Banner (Corpse Finger) tidak hilang.
- **Lightning resistance hanya lebih 1%** sejak Mind Loop diganti Corpse Finger. Pengganti Hypnotic Halo (38%), Briskwrap (rune 18%), Victory Touch (17%), Dread Band (10%), atau Corpse Finger (26%) harus membawa lightning yang sama.
- Affix kosong: Tempest Clasp 1 prefix, Hypnotic Halo 1 prefix. Maelström Etcher sudah penuh.

### Dibeli 27 Desember 2026 (Instant Buyout, total 4 Chaos dan 15 Exalted)

| Item | Menggantikan | Harga |
|---|---|---|
| Loath Etcher (offhand) | Corpse Edge | 1 Chaos |
| Maelström Etcher (main hand) | Havoc Slicer | 2 Chaos |
| Hypnotic Halo (helmet) | Skull Visage | 5 Exalted |
| Ghoul Bond (belt) | Onslaught Twine | 1 Chaos |
| Plague Slippers (boots) | Glyph Urge | 10 Exalted |

Affix baru dari Exalted Orb: Victory Touch +15% fire resistance dan 4 mana per kill, Dread Band +10% lightning resistance, Tempest Clasp +8 Dexterity.

### Langkah level 53 (26 Desember 2026). Riwayat

Dihitung dengan PoB 0.28.1 dari import 26 Desember 2026, melawan Pinnacle boss level 55 dengan 3 stack Withered. Dasarnya Poison DPS 15.122, Hit DPS 2.540, dan Total EHP 3.052.

| No. | Upgrade | Perkiraan |
|---|---|---|
| 1 | Isi socket kosong Victory Touch dengan rune fire resistance | Desert Rune: fire 34% ke 48%, EHP +6%. Greater Desert Rune: fire 52%, EHP +7% |
| 2 | Helmet dengan life 60, evasion 60, fire 35%, chaos 20%, dan minimal 7 Intelligence (contohnya memakai 12) | Total EHP +6% tanpa rune (fire 30%). Dengan Desert Rune di socket-nya: fire 44%, chaos 20%, EHP +12%. Mana turun 629 ke sekitar 519 |
| 3 | Poin level 54 dan 55 ke dua Attack Area Damage atau dua Faster Poison | Poison DPS +5% |
| 4 | Viper Strike ke gem level 14 (Uncut Skill Gem level 14, butuh karakter level 58) | Poison DPS 16.108 (+7%), hit +8%, mana cost 26 ke 28 |

- **Kalau pindah ke act 5, resistance penalty bertambah 10%.** Perkiraan PoB: fire 24%, cold 74%, lightning 66%, dan Total EHP 2.833 (-7%). Karena itu rune fire resistance sebaiknya dipasang sebelum act 4 selesai.
- Chaos resistance masih 0%. Utamakan mod itu di helmet atau boots berikutnya, sekalian fire resistance.
- **Offhand baru** harus memberi minimal 7 Dexterity, atau 2 kalau satu node Intelligence diganti ke Dexterity. Tanpa itu Herald of Plague mati, karena Corpse Edge memberi 16.
- **Mana flask baru** (Fermented Transcendent) memulihkan 493 mana, tapi memotong sekitar 74 life tiap dipakai. Hati-hati memakainya saat life rendah.

**Sudah selesai dari daftar level 51:** quality Viper Strike 20% dan Viper Strike gem level 13. Poin level 52 dan 53 dipakai bersama 4 poin quest, lihat "Passive tree".

- **Ring 1 harus tetap Unset Ring.** Kalau diganti base lain, slot untuk Ethereal Knives hilang.

**Item yang sudah dicek dan tidak dipakai (24 Desember 2026)**

Dihitung sebelum Dread Band dipasang.

| Item | Menggantikan | Hasil di PoB, Pinnacle boss |
|---|---|---|
| Demon Knot (Ruby Ring) | Vortex Grasp | Poison DPS -5%, Total EHP -18% |
| Demon Knot (Ruby Ring) | Mind Loop | Poison DPS -5%, Total EHP -19% |
| Woe Apparatus (Lead Trap) | Sorrow Instrument | Damage per ledakan Shrapnel Trap hampir sama, tapi Conduit hilang. Poison tidak berubah |

- Demon Knot membuat fire resistance 75%, tapi life turun sekitar 130–145 dan cold atau lightning resistance ikut turun. Rune di Victory Touch menaikkan fire resistance tanpa mengorbankan ring.
- Trap dari Woe Apparatus aktif lagi setelah 4 detik, jadi baru berguna lawan boss yang diam. PoB tidak menghitung efek ini.

### Rencana level 48 (24 Desember 2026). Selesai

Dihitung dengan PoB dari `24des.xml`, memakai Skull Visage dan kedua coin, melawan Pinnacle boss level 48. Dasarnya Poison DPS 3.878.

| Langkah | Poison DPS | Status |
|---|---|---|
| Withering Presence dari Uncut Spirit Gem level 10 | 4.459–4.653 (+15–20%) | **Selesai**, terlihat di import 12:46 |
| Leeching Toxins, dengan 5 poin sisa dan refund 2 node | 5.889 bersama 3 stack Withered (+52% dari dasar) | **Selesai**, terlihat di import 14:51 |

**1. Withering Presence (30 Spirit)**

- Memakai 30 Spirit dari quest Gemrot Skull. Setelah aktif, Spirit terpakai 60 dari 60, jadi socket support-nya dibiarkan kosong.
- Gem level 10 memberi Withered tiap 1,62 detik selama 6 detik. Tiap stack menambah 5% damage over time yang diterima musuh, maksimal 10 stack.
- Perkiraan 3–4 stack aktif mengandaikan satu stack per pulse. Jumlah itu tidak tertulis di poe2db.
- **Butuh 65 Intelligence**, sekarang 75 (level 53). Skull Visage dan Havoc Slicer masing-masing memberi 17, jadi cek ulang kalau salah satunya diganti. Dari node Attribute, Strength dan Dexterity masing-masing hanya bisa menyumbang satu node.
- **Slot skill penuh**, jadi Ethereal Knives (level 9, dua socket kosong, paket impale) dilepas dan diganti Withering Presence. **Sudah dipasang lagi** di hari yang sama, lewat slot tambahan dari Dread Band.
  - Kerugian kecil: Festering Wounds memberi 1% increased Magnitude of Poison per Impale di target. Bonus ini berkurang kalau Impale-nya berasal dari Ethereal Knives.
- Pilihan yang kalah: Attrition (+10% setelah 20 detik, +25% setelah 50 detik, hanya Rare dan Unique), Precision I di Herald of Plague (+5%), dan Plague Bearer (damage tersimpan dibatasi, dan harus ditekan manual).

**2. Leeching Toxins (7 poin)**

- Efeknya 30% increased Magnitude of Poison dan Recover 3% of maximum Life on Killing a Poisoned Enemy.
- Jalur: Dexterity, 3 node Attribute, Poison Duration, Faster Poison, Poison Duration, Leeching Toxins.
- Waktu itu ada 5 poin sisa, jadi cukup refund 2 node.
- Di-refund: Killer Instinct dan satu Skill Speed yang menempel ke Nimble Hands. Careful Planning tetap tersambung lewat Skill Speed satunya.
- Tiga node Attribute dipilih Strength (life +30). Kalau nanti Withering Presence kekurangan Intelligence, node ini bisa diganti.
- Kerugiannya: attack speed dan Hit DPS turun sekitar 2,5%. Bonus Killer Instinct (40% increased Attack Damage saat Full Life, 60% saat Low Life) juga hilang. Saat Full Life, kenaikan Poison DPS jadi +19%, bukan +32%.
- **Poin level 49:** Poison Damage, di antara dua Poison Duration (+6%). **Sudah diambil.** Node ini lebih bagus dari saran awal, yaitu dua Critical Damage.

| Cara | Poison DPS boss | Poison DPS musuh biasa |
|---|---|---|
| **Refund Killer Instinct dan satu Skill Speed** | 5.889 (+32%) | 4.630 (+32%) |
| Refund Skill Speed dan Careful Planning, Killer Instinct tetap | 5.774 (+30%) | 4.545 (+30%) |
| Tanpa refund, tunggu level 50 | 5.957 (+34%) | 4.680 (+33%) |
| 5 poin ke Critical Damage (2) dan Attack Damage (3) | 5.197 (+17%) | 4.157 (+18%) |

Tabel ini sudah memakai 3 stack Withered, dengan dasar 4.459 (boss) dan 3.510 (musuh biasa).

### Analisis level 44

Urut dari yang paling penting. Perkiraan dari PoB, melawan Pinnacle boss level 44, dasar Poison DPS 3.098 (sebelum coin +1 Poison) dan Total EHP 3.726. Item di nomor 4 sampai 7 adalah contoh, bukan listing.

| No. | Upgrade | Perkiraan |
|---|---|---|
| 1 | Quality Viper Strike 10% ke 20% (Gemcutter's Prism). **Sudah 15%** | Poison DPS +10% |
| 2 | Poin level 45 ke Critical Damage, lalu berhenti sebelum Moment of Truth. **Selesai** | Poison DPS +5% |
| 3 | Viper Strike gem level 12, terbuka di karakter level 46. **Selesai 24 Desember 2026** | Poison DPS +6% |
| 4 | Helmet evasion dengan life 60, fire 35%, chaos 20% | Total EHP +14% |
| 5 | Amulet dengan life 60, Strength, fire 20%, chaos 15%. **Diisi Tempest Clasp, yang menaikkan damage** | Total EHP +12% |
| 6 | Coin slot 2. **Selesai 24 Desember 2026** | Poison DPS +19% |
| 7 | Offhand Mail Breaker (level 45) dengan roll bagus | Poison DPS +9% |
| 8 | Socket di Victory Touch (Artificer's Orb), isi Desert Rune. **Socket sudah ada, rune belum** | Fire resistance 75%, Total EHP +3% |

- **Chaos resistance 0% adalah titik terlemah.** Utamakan mod itu di helmet atau boots.
- **Amulet dengan +1 Level of all Melee Skills. Sudah didapat 24 Desember 2026** (Tempest Clasp).
- **Boots bisa ditunda.** Glyph Urge menyumbang cold 32% dan lightning 18%, jadi boots tinggi life dan evasion hanya menambah Total EHP sekitar 3%.
- **Helmet pengganti mengurangi mana.** Skull Visage memberi 95 mana dan 17 Intelligence. Contoh di atas menurunkan mana 493 ke 364.
- **Simpan Exalted Orb.** Victory Touch masih punya dua suffix kosong, tapi hasilnya acak. Paling berguna saat resistance penalty bertambah. Kalau penalty turun 10% lagi, resistance jadi fire 58%, cold 71%, lightning 69%, dan Total EHP turun 8%.
- **Budget pembelian 23 Desember 2026:** maksimal 2 Exalted per item. Item 3–5 Exalted hanya kalau bisa dipakai lama.

### Didapat dari misi, 24 Desember 2026: Tempest Clasp

- Pearlescent Amulet, menggantikan Armageddon Pendant. Mod: +7% to all Elemental Resistances, 21% increased Evasion Rating, +87 to maximum Mana, +1 to Level of all Melee Skills, 15% increased Critical Hit Chance.
- Hasil di PoB (level 50, melawan Pinnacle boss, termasuk dua node yang diganti ke Dexterity): Poison DPS 8.507 ke 9.428 (+11%), Total EHP 3.241 ke 3.306 (+2%), mana 517 ke 577, fire resistance 42% ke 34%, lightning 69% ke 75%.
- Setelah Viper Strike level 12 dan poin level 51: Poison DPS 10.387, Total EHP 3.338.

### Dibeli 24 Desember 2026 (Instant Buyout)

| Item | Menggantikan | Harga | Gold fee |
|---|---|---|---|
| Coin +1 Poison (18% increased Global Physical Damage) | Refracted Infusion | 2 Regal | 789 |
| Dread Band (Unset Ring, +1 slot skill) | Vortex Grasp | 1 Exalted | 10.319 |

- **Dread Band:** Poison DPS 7.758 ke 8.507 (+10%), Total EHP 3.482 ke 3.241 (-7%), fire resistance 58% ke 42%. Vortex Grasp disimpan sebagai cadangan.
- Unset Ring lain yang dicek: Viper Spiral (1 Chaos, fire 29% dan cold 21%), Phoenix Nail (1 Chaos, adds 11 to 20 Physical Damage), Chimeric Eye (4 Exalted). Dread Band dipilih karena jauh lebih murah.
- Sumber slot skill lain: anoint amulet Augmented Flesh memberi 2 slot, tapi bahannya kebanyakan dijual dalam Divine.

- Coin: harga dan mod diambil dari listing yang disarankan. Pembeliannya dikonfirmasi tanpa menyebut listing yang mana.
- **Selesai 27 Desember 2026.** Kandidat coin berikutnya: Magnitude of Ailments, menggantikan Back Stab. Roll 24% dijual 1 Exalted dan roll 18% dijual 1 Regal. Poison DPS naik, tapi Hit DPS melawan boss turun sekitar 40%.
- Cari juga dengan currency selain Exalted. Coin 2 Regal ini setara dengan coin seharga 1 Exalted.

### Dibeli 23 Desember 2026 (Instant Buyout, total 5 Exalted)

| Item | Menggantikan | Harga | Gold fee |
|---|---|---|---|
| Vortex Grasp (Gold Ring) | Dread Circle | 2 Exalted | 6.687 |
| Mind Loop (Pearl Ring) | Dragon Finger | 2 Exalted | 8.555 |
| Victory Touch (Spined Bracers) | Plague Mitts | 1 Exalted | 4.318 |

- Hasil di PoB: Poison DPS 2.426 ke 2.937 (+21%), Total EHP 2.408 ke 3.726 (+55%), life 825 ke 1.091. Quality Viper Strike 5% ke 10% lalu menaikkan Poison DPS ke 3.098.
- Alternatif gloves yang lebih awet: Honour Mitts (Sectioned Bracers, 3 Exalted), life 148, cold 26%, adds 4 to 8 Physical Damage. EHP lebih tinggi, damage lebih rendah dari Victory Touch.

### Riwayat dan detail per langkah

Catatan dari level 35 sampai 42. Urutan di bagian ini sudah digantikan tabel di atas.

1. **Benahi config PoB (gratis). Sudah dikerjakan 21 Desember 2026, 23:01.**
   - **Sebagian sudah diulang.** Di build sekarang (`26des.xml`), level musuh sudah 55 dan tipe musuhnya biasa, tapi centang "Include in Full DPS" masih kosong. Tambahkan coin Back Stab dan coin +1 Poison sendiri karena PoB tidak meng-import-nya. Dua poin berikut adalah hasil di build lama `gg.xml`, saat level 35.
   - Level musuh sudah diubah dari 82 ke 35. Yang berubah hanya angka defense: evade chance 10% ke 43%, deflect chance 2% ke 12%, Total EHP 1.332 ke 2.203. Damage tidak berubah.
   - Viper Strike sudah dicentang di "Include in Full DPS". Full DPS waktu itu 450,59.
   - Untuk membandingkan calon item, cukup lihat perubahan Hit DPS dan Poison DPS di tooltip PoB, karena Viper Strike sudah jadi skill utama. Full DPS baru dibutuhkan kalau ingin melihat total beberapa skill sekaligus.
   - Opsional: aktifkan Frenzy Charge di config. Briskwrap bisa memberinya dari corpse, dan attack speed tambahannya ikut menaikkan poison. Isi sesuai jumlah yang biasanya benar-benar aktif saat main, supaya angkanya tidak terlalu optimis.
   - Ulangi langkah ini setiap kali pindah ke area yang jauh lebih tinggi levelnya.
2. **Support gem. Diperbarui 24 Desember 2026.** Susunan lengkap dan sisa uncut ada di bagian "Susunan support gem".
   - Cooldown Recovery II di Shroud sudah terpasang. Ini terutama berguna saat boss, karena saat clear cooldown Shroud reset setiap kill.
   - Escalating Poison tidak perlu dibuat. Saran lama untuk memakainya saat boss ternyata kalah: Poison DPS 1.207, dibanding 1.303 dengan Swift Affliction II.
   - Lesser Jeweller's Orb hanya menjadikan skill 3 socket, jadi tidak berguna untuk Viper Strike dan Dagger Stab yang sudah 3.
3. **Level skill gem.** Uncut Skill Gem menaikkan gem langsung ke level uncut-nya. Batas level gem mengikuti level karakter: gem level 9 butuh karakter level 31, level 10 butuh 36, level 11 butuh 41, level 12 butuh 46, level 13 butuh 52, dan level 14 butuh 58.
   - **Viper Strike dan Dagger Stab sudah level 13, Viper's Bite level 12.** Uncut Skill Gem level 13 berikutnya untuk Viper's Bite. Uncut level 14 pertama untuk Viper Strike, setelah karakter level 58.
   - Shroud dan Whispers of the Damned level 12. Skill lain level 11, kecuali Ethereal Knives (level 10). Menaikkan Ethereal Knives tidak mendesak, karena yang penting jumlah Impale.
   - Havoc Slicer (+2) dan Tempest Clasp (+1) menambah level semua Melee Skill, jadi Viper Strike efektif level 16 dan Viper's Bite level 15. Cobra Lash, Ethereal Knives, dan Whispers of the Damned tidak ikut naik karena bukan Melee Skill.
   - Uncut skill gem di stash (VII ×2, VI ×5, IV ×1, III ×3) tidak bisa menaikkan skill mana pun, karena semua skill sudah level 10 sampai 13. Gem itu hanya berguna untuk membuat skill baru. Jangan dipakai untuk menambah skill damage, karena skill bar sudah terlalu menyebar.
   - Spirit sudah bertambah 30 dari quest Gemrot Skull (24 Desember 2026), dan dipakai untuk Withering Presence dari uncut level 10. Uncut Spirit Gem yang lain (VII ×4, VI, V, IV) disimpan sampai Spirit bertambah lagi.
4. **Quality kedua dagger. Tidak perlu lagi.** Corpse Edge (0%) dan Havoc Slicer (20%) sama-sama Corrupted, jadi quality-nya tidak bisa diubah. Simpan Blacksmith's Whetstone untuk senjata berikutnya.
5. **Ganti kedua dagger. Selesai 22 Desember 2026.** Ini upgrade damage terbesar, dan keduanya sama penting karena Viper Strike memukul dengan dua senjata.
   - Patokan untuk upgrade berikutnya: rata-rata physical damage per hit 80 (Havoc Slicer) dan 59 (Corpse Edge). Yang paling lemah sekarang adalah offhand, jadi itu yang diganti lebih dulu.
   - Mod yang dicari: increased Physical Damage, adds Physical Damage, attack speed. Abaikan elemental damage.
   - Base berikutnya: Mail Breaker (level 45, 17–35, 1,8 APS).
   - **Offhand sudah diganti (22 Desember 2026).** Corpse Edge (Obsidian Dagger, Rare), dibeli Instant Buyout seharga 3 Exalted ditambah gold fee 7.332. Mod: 70% increased Physical Damage, Adds 8 to 17 Physical Damage, +16 Dexterity, +11% Critical Damage Bonus, 7 Life per kill, Adds 12 to 17 Cold Damage, rune 14% increased Physical Damage. Quality 0% dan Corrupted, jadi tidak bisa dinaikkan.
   - Hasil di game (panel skill, dibanding Viper Sever): Viper Strike 91 ke 113 (+24%), Viper's Bite 235 ke 293, physical damage offhand 119–443 ke 244–612, attack per second 2,48 ke 2,62. Crit chance offhand turun 19,35% ke 16%, tapi Critical Damage Bonus naik ke +111%, jadi efek rata-ratanya hampir sama. Support Gem Capacity Dex naik 18 ke 21 karena +16 Dex.
   - **Main hand sudah diganti (22 Desember 2026).** Havoc Slicer (Bloodletting Dagger, Rare, Corrupted), dibeli Instant Buyout seharga 5 Exalted ditambah gold fee 12.831. Physical damage 45–115 (rata-rata 80, Dread Gutter 41), quality 20%, +2 to Level of all Melee Skills.
   - Hasil di game (panel skill, dibanding Dread Gutter, gem masih level 9): Viper Strike 119 ke 182 (+53%), Viper's Bite 293 ke 441 (+51%), Dagger Stab DPS 1.241 ke 1.934 (+56%), Shroud 112 ke 166. Crit chance main hand turun 18,15% ke 15%. Support Gem Capacity Dex turun 23 ke 19, masih aman karena baru terpakai 7.
   - Hasil di PoB (level 38 ke 39): Poison DPS 542 ke 963 (+78%), Hit DPS 122 ke 200 (+64%). Ini termasuk gem Viper Strike naik ke level 10 dan satu node poison baru. Hit chance turun 96% ke 93%, dan mana cost per detik naik 24,0 ke 31,8.
   - **Jangan beli Moon Dagger.** Implicit "Ambushing Strikes are Lunaris Boosted" mengubah 100% Physical damage jadi Cold pada Strike yang Ambush (poe2db), sehingga hit Viper Strike setelah Shroud tidak memberi poison.
   - Engraved Knife lebih cocok daripada Obsidian Dagger karena implicit "Damage of Ambushing Hits is Lucky". PoB belum menghitung implicit ini, jadi di PoB Obsidian Dagger terlihat sedikit lebih unggul dari kenyataannya.
6. **Boots dengan movement speed. Sudah diganti.** Glyph Urge memberi 20% movement speed, cold 32% (termasuk rune), dan lightning 18%.
7. **Gloves. Selesai 23 Desember 2026.** Victory Touch.
8. **Kedua ring dan amulet. Selesai.** Dread Band (24 Desember 2026, menggantikan Vortex Grasp), Mind Loop, dan Tempest Clasp (24 Desember 2026, menggantikan Armageddon Pendant).
9. **Belt, jewel, charm.** Biarkan dulu. Helmet sekarang masuk prioritas. Jewel dengan 10% increased Magnitude of Poison dan 15% Critical Damage Bonus menaikkan Poison DPS sekitar 9% (dihitung sebelum tree diubah).

Setiap kali ganti gear, jumlahkan ulang resistance dan ketiga attribute. Patokan sekarang: fire 34%, cold 75% (84% sebelum batas maksimal), lightning 75% (76%), chaos 0%, Strength minimal 40, Dexterity minimal 74 (Herald of Plague level 11), dan Intelligence minimal 65 (Withering Presence level 10).

## Yang belum diverifikasi

- **Ukuran hit musuh di skenario physical (1 Januari 2027).** Hit 124 / 248 / 372 di level 70 berasal dari tabel damage monster PoB, bukan dari game. Yang bisa dipegang adalah perbandingan antar pilihan gear, bukan angka mutlaknya. Belum diketahui juga di Waystone tier berapa user biasanya mati.
- **Peluang stun.** PoB memakai dasar 200% kali damage dibagi life, sedangkan halaman Stun di poe2db menyebut 100%. Angka stun di catatan ini bisa sekitar dua kali terlalu tinggi.
- **Contoh armour dan dagger level 70.** Semuanya item buatan dengan mod perkiraan (40–80% increased Armour and Evasion, +80 sampai +170 life, 120–175% increased Physical Damage, +2 atau +3 melee). Belum dicocokkan dengan listing atau harga di trade site.
- **Into the Shadows dan Soul Collector.** PoB tidak menghitung Into the Shadows. Teksnya dari poe2db dan belum dicoba di game, termasuk apakah menyerang membatalkan Stealth. Syarat Trial untuk poin ascendancy ke-5 sampai 8 juga belum dicocokkan di game.
- **Socket ke-5.** Harga Perfect Jeweller's Orb belum dicek, dan belum dicek apakah gem Swift Affliction II masih ada di stash.
- **Socket rune di armour baru.** Artificer's Orb menambah socket (poe2db), tapi batas jumlah socket per item belum dicek.
- **Anoint.** Daftar kandidat dari data PoB. Belum dicek apakah anoint dan bahannya tersedia di patch ini, dan apakah semua notable di daftar bisa di-anoint.
- **Leech.** PoB menghitung 42,8 life per detik dari 8% leech. Menurut poe2db, leech berjalan selama satu detik per instance, jadi angka nyatanya bisa berbeda.
- **Baris rune Bonded.** Dianggap tidak aktif (data PoB, dan tanda `ShamanOnlyMods` di respons API). **Terbukti 1 Januari 2027:** life dan mana di panel game (2.260 dan 770) sama dengan PoB tanpa baris Bonded.
- **Mana dengan dagger baru.** Di tahap dagger, pemakaian mana melebihi mana regen. Belum diuji apakah mana flask dan mana per kill cukup menutupnya melawan boss.
- **Winged Dagger.** Lebih tinggi di PoB karena PoB mengandaikan tiga poison selalu terpasang. Dengan 1,32 serangan per detik, memasang ulang poison lebih lama. Belum dicoba di game.
- **Base Runeforged dan Runic Ward.** Cara mendapat base Runeforged belum dicek, dan Runic Ward dihitung PoB tanpa pemulihannya.
- **Inexorable Critical dan Overextend.** Tinggi di PoB untuk socket ke-5, tapi teks dan syaratnya belum dicek.
- **Empower dari Intimidate dan Whispers of the Damned.** Belum dites apakah keduanya saling menimpa kalau dipakai berurutan. Cek apakah ikon keduanya tetap ada.
- **Intimidate dan Stealth.** Belum dites apakah memakai Intimidate membatalkan Stealth dari Shroud.
- **Mana cost Despair dan Intimidate.** PoB menghitung 61 dan 38 dengan support yang terpasang. Tanpa support, poe2db menyebut 110 dan 56, sedangkan PoB 84 dan 49. Cocokkan dengan tooltip di game.
- **Level musuh di area sekarang.** Despair level 14 tidak mempan ke musuh di atas level 72 (Waystone tier 8). Cek tier Waystone yang sedang dimainkan.
- **Resistance penalty di endgame.** Hitungan sejak level 67 memakai -60%, sesuai config di file `29des.xml`. **Terbukti 1 Januari 2027:** panel di game menunjukkan 71 / 75 / 66 / 0, sama dengan PoB.
- **Passive point yang belum dipakai.** PoB tidak menunjukkannya. Tree di import 1 Januari 2027 memuat 93 poin (90 di import 30 Desember 2026, 00:15).
- **Quality armour.** Perkiraan +5,6% Total EHP mengandaikan keempat armour bisa dinaikkan ke 20%. Tidak ada yang tercatat Corrupted, tapi belum dicek di game.
- **Requirement Dexterity body armour baru.** Belum dicek di game apakah Dexterity dari item itu sendiri ikut dihitung untuk requirement-nya. PoB menghitungnya ikut.
- **Mana tanpa Briskwrap.** Flask charge dari corpse tidak dihitung PoB, jadi belum jelas seberapa terasa hilangnya saat mapping.
- **Contoh body armour.** Angka mod di contoh (life 100–150, 50–70% increased Evasion Rating) adalah perkiraan wajar, belum dicocokkan dengan tier mod atau listing di trade site.
- **Level area per tier Waystone.** Tier 1 = level 65 sampai tier 16 = level 80, dari poe2db. Belum dicocokkan dengan Waystone di game.
- **Low Tolerance di game.** Dari teksnya, bonus hanya berlaku untuk poison pertama di target yang belum Poisoned. Belum dites apakah target dengan Necrotic Poison saja dihitung belum Poisoned.
- **Batas 3 poison untuk Viper Strike.** Angka ini dari PoB (dasar 1, +1 dual wielding, +1 coin). Belum dihitung dari ikon debuff di game.
- **Spectral Impale dan Festering Wounds.** Belum jelas apakah Impale dari Ethereal Knives mode Stealth juga memicu debuff Festering Wounds. Cek ikon debuff di rare atau boss.
- **Jumlah Impale yang tercabut per serangan Viper Strike.** Perkiraan 2 berasal dari dua dagger yang memukul terpisah. Belum dihitung di game.
- **Tipe musuh di PoB.** Defaultnya Pinnacle boss, jadi angka DPS di catatan ini lebih tinggi daripada melawan musuh biasa (Poison DPS 3.695 berbanding 2.921), karena bonus khusus Rare dan Unique ikut aktif.
- **Selisih hit Viper Strike dan Viper's Bite di level 44.** Waktu itu di game 12–14% lebih tinggi dari PoB, dan penyebabnya tidak diketahui. Bukan dari teks Deadly Poison I, yang di game tetap 25% less Damage with Hits. Di level 49 tooltip Viper Strike sudah cocok dengan PoB.
- **Perubahan poison dari GGG.** GGG berencana mengubah skill trap dan poison Shadow, termasuk Herald of Plague yang menyebar ke lebih banyak target. Belum dirilis dan belum ada tanggalnya sampai 19–20 Desember 2026. Cek ulang prioritas setelah patch itu keluar.
- **Definisi Ambush. Sudah ditemukan 27 Desember 2026** di halaman Stealth poe2db: attack dihitung Ambush kalau dipakai saat Stealth dan membatalkan Stealth. Jadi anggapan di rotasi benar. Untuk Eclipse, teksnya hanya menyebut "used from Stealth", jadi bonus Ambush masih perlu dites.
- **Drop rate Prospero's Coin di campaign.** Tidak ada data yang ditemukan. Coin pertama sudah didapat, tapi belum jelas seberapa sering coin berikutnya muncul.
- **Lethal Venom di game.** Konflik dengan +1 Poison disimpulkan dari teks skill. Belum ada tes yang ditemukan.
- **Batas default jumlah poison pada target.** Halaman Poison di poe2db tidak menyebut angkanya. PoB memakai dasar 1.
- **Mod Spirit di amulet.** Belum dicek apakah masih ada di patch ini.
- **Harga market.** Sudah dicek untuk dagger (21–22 Desember 2026) serta ring, gloves, dan boots (23 Desember 2026). Coin dicek 24 Desember 2026: coin +1 Poison dijual mulai 1–2 Regal atau 1 Exalted, sedangkan +1 Poison ditambah Magnitude of Ailments mulai 8 Divine. Amulet, helmet, dan jewel belum. Hasil untuk ring, gloves, dan boots: banyak ring dengan life di atas 110 dan adds Physical Damage dijual 1–2 Exalted lewat Instant Buyout, sedangkan boots dengan movement speed, life, dan resistance sekaligus jarang di bawah 2 Exalted. Hasil untuk dagger:
  - Lewat whisper, dagger dengan pDPS 100–120 dan requirement level ≤35 dijual sekitar 1 Exalted, tapi banyak seller tidak membalas.
  - Lewat Instant Buyout harganya jauh lebih mahal (3–10 Exalted atau 1–2 Chaos), ditambah gold fee sekitar 4.000–18.500, dan item bagus habis dalam hitungan menit.
  - Angka pDPS di trade site dihitung seolah quality 20%. Item dengan quality 0% baru mencapai angka itu setelah diberi whetstone. Item Corrupted ditampilkan apa adanya, karena quality-nya tidak bisa dinaikkan.
  - Dari hasil filter harga di trade site (22 Desember 2026), 1 Chaos Orb bernilai antara 5 dan 12 Exalted.
- **Tier Uncut Support Gem.** poe2db tidak menjelaskan apakah tier II bisa dipakai untuk membuat support tier I. Cek di menu saat klik kanan uncut gem.
- **Uncut gem habis setelah dipakai.** poe2db hanya menyebutnya "currency item", tanpa menulis bahwa gem itu habis.
- **Jumlah stack Withered per pulse** dari Withering Presence. Bisa dicek dari angka di ikon debuff musuh.
- **Uncut Spirit Gem untuk menaikkan level.** poe2db hanya menyebut gem ini untuk membuat persistent buff skill, tapi outof.games menulis bahwa uncut level 7 juga bisa menaikkan gem yang sudah ada ke level 7. Belum dicoba di game.
- **Hit chance di PoB.** Di snapshot level 35, angkanya tetap 93% walau level musuh diubah ke 35, sementara placeholder `enemyEvasion` di config masih 1.175. Belum jelas apakah PoB masih memakai evasion musuh level tinggi untuk menghitung hit chance.

## Sumber

Dari poe2db (database PoE2), dibuka 21 Desember 2026, kecuali yang ditandai lain:

- Skill: https://poe2db.tw/us/Viper_Strike, https://poe2db.tw/us/Vipers_Bite, https://poe2db.tw/us/Whispers_of_the_Damned, https://poe2db.tw/us/Shroud, https://poe2db.tw/us/Herald_of_Plague
- Support: https://poe2db.tw/us/Deadly_Poison_I, https://poe2db.tw/us/Swift_Affliction_II, https://poe2db.tw/us/Bursting_Plague, https://poe2db.tw/us/Escalating_Poison, https://poe2db.tw/us/Momentum, https://poe2db.tw/us/Execute_I
- Mekanik: https://poe2db.tw/us/Poison, https://poe2db.tw/us/Deflection, https://poe2db.tw/us/Runic_Ward
- Ascendancy dan item: https://poe2db.tw/us/Assassin, https://poe2db.tw/us/Briskwrap, https://poe2db.tw/us/Daggers
- Ascendancy (dibuka 23 Desember 2026): https://poe2db.tw/us/Prosperos_Blade, https://poe2db.tw/us/Prosperos_Coin, https://poe2db.tw/us/Lethal_Venom, https://poe2db.tw/us/Reapers_Touch, https://poe2db.tw/us/Killstreak, https://games.gg/path-of-exile-2/guides/path-of-exile-2-prosperos-coins-how-to-get-and-use/
- Mod Prospero's Coin dan perbandingan ascendancy: data dan engine PoB (PoE2) dari `22des.xml` level 42 ditambah data API pukul 02:51, 23 Desember 2026
- Uncut gem: https://poe2db.tw/us/Uncut_Skill_Gem, https://poe2db.tw/us/Uncut_Support_Gem, https://poe2db.tw/us/Uncut_Spirit_Gem, https://poe2db.tw/us/Gems
- Pestilent Volley dan jumlah Virulent Burst per level: data skill bawaan PoB (PoE2), dibuka 22 Desember 2026
- Perbandingan support gem: dihitung dengan engine PoB (PoE2) dari `22des.xml`, 22 Desember 2026
- Tree, gear, dan prioritas level 44: dihitung dengan engine PoB (PoE2) dari `23des.xml` dan `23des2.xml`, 23 Desember 2026
- Rencana 6 passive point, prioritas level 53, dan perbandingan versi: dihitung dengan engine PoB (PoE2) 0.28.1 dan 0.27.0 dari `25des.xml` dan `26des.xml`, 26 Desember 2026
- Snapshot level 59 dan pilihan poin level 59 sampai 61: dihitung dengan engine PoB (PoE2) 0.28.1 dari `27des.xml` (versi 21:09 dan 22:27), 27 Desember 2026, di PC kedua. Engine itu dicocokkan dulu dengan angka 18:24 memakai `act5-version1.xml`
- Changelog PoB: `changelog.txt` di folder instalasi PoB, versi 0.28.0 dan 0.28.1
- Rencana level 48, support baru, Tempest Clasp, dan langkah level 51: dihitung dengan engine PoB (PoE2) dari `24des.xml` (import 12:46, 14:51, 15:20, 15:34, 16:26, 17:20, dan 19:36), 24 Desember 2026
- Cobra Lash, Ethereal Knives, dan Impale (dibuka 24 Desember 2026): https://poe2db.tw/us/Cobra_Lash, https://poe2db.tw/us/Ethereal_Knives, https://poe2db.tw/us/Impale, https://poe2db.tw/us/Spectral_Impale, https://poe2db.tw/us/Festering_Wounds, https://poe2db.tw/us/Unset_Ring, https://poe2db.tw/us/Augmented_Flesh, ditambah tooltip di game
- Support baru (dibuka 24 Desember 2026): https://poe2db.tw/us/Deadly_Poison_II, https://poe2db.tw/us/Concentrated_Area, https://poe2db.tw/us/Heavy_Swing, https://poe2db.tw/us/Hit_and_Run, https://poe2db.tw/us/Cooldown_Recovery_I
- Spirit (dibuka 24 Desember 2026): https://poe2db.tw/us/Withering_Presence, https://poe2db.tw/us/Withered, https://poe2db.tw/us/Attrition, https://poe2db.tw/us/Plague_Bearer, https://outof.games/realms/poe2/items/uncut-spirit-gem-level-7/
- Rencana perubahan Shadow: https://www.gamerfuzion.com/path-of-exile-2-what-we-are-working-on-army-gold-halved-veteran-elite-troops-shadow-traps-cyclone-buff/ (dibuka 23 Desember 2026)
- Eclipse (dibuka 27 Desember 2026): https://poe2db.tw/us/Eclipse, https://poe2db.tw/us/Shadow_Extraction, https://poe2db.tw/us/Darkness, https://poe2db.tw/us/Stealth, https://poe2db.tw/us/Shade, https://poe2db.tw/us/Glory, https://poe2db.tw/us/Blade_of_Night, ditambah data skill bawaan PoB 0.28.1 (Conceal, Glorious Carnage, Grim Bargain, Dark Fortune)
- Despair, Intimidate, dan kandidat pengganti (dibuka 27 Desember 2026): https://poe2db.tw/us/Despair, https://poe2db.tw/us/Intimidate, https://poe2db.tw/us/Focused_Curse, https://poe2db.tw/us/Efficiency_II, https://poe2db.tw/us/Magnified_Area_II, https://poe2db.tw/us/Cooldown_Recovery_II, https://poe2db.tw/us/Prolonged_Duration_II, https://poe2db.tw/us/Tireless, https://poe2db.tw/us/Echoing_Cry, https://poe2db.tw/us/Raging_Cry, https://poe2db.tw/us/Corrupting_Cry_I, https://poe2db.tw/us/Brink_II, https://poe2db.tw/us/Infernal_Empowerment, ditambah halaman poe2db untuk Shadow Assault, Poison Trap, Blade Vortex, Whirling Blades, Nightmare, Jagged Edge, dan War Banner
- Angka Despair, Intimidate, dan kandidat lain: dihitung dengan engine PoB (PoE2) 0.28.1 dari `27des.xml` (versi 22:27 dan 23:00), 27 Desember 2026. Skill yang belum dimiliki ditambahkan ke build di engine
- War Banner, Spirit, dan Glory (dibuka 28 Desember 2026): https://poe2db.tw/us/Spirit_Gems, https://poe2db.tw/us/War_Banner, https://poe2db.tw/us/Glory, https://poe2db.tw/us/Monster_Power, https://poe2db.tw/us/Wind_Dancer, https://poe2db.tw/us/Attrition, https://poe2db.tw/us/Blasphemy, https://poe2db.tw/us/Cloak_of_Darkness, https://poe2db.tw/us/Clarity_I, https://poe2db.tw/us/Precision_I, https://poe2db.tw/us/Vitality_I, https://poe2db.tw/us/Herald_of_Plague, https://poe2db.tw/us/Whispers_of_the_Damned
- Angka level 61 dan War Banner: dihitung dengan engine PoB (PoE2) 0.28.1 dari `27des.xml` (versi 28 Desember 2026, 00:43). Engine dicocokkan dulu dengan angka 18:24 memakai `pob/act5-version1.xml`
- Unset Ring pengganti Mind Loop: trade site, Instant Buyout, 28 Desember 2026
- Angka level 62 dan 65, rencana 20 poin, dan jalur yang tersingkir: dihitung dengan engine PoB (PoE2) 0.28.1 dari `28des.xml` (versi 28 Desember 2026, 15:19 dan 23:43)
- Notable dan mekanik poison untuk rencana 20 poin (dibuka 28 Desember 2026): https://poe2db.tw/us/Poison, https://poe2db.tw/us/Viper_Strike, https://poe2db.tw/us/Honed_Blade, https://poe2db.tw/us/Infused_Edge, https://poe2db.tw/us/Material_Solidification, https://poe2db.tw/us/Low_Tolerance, https://poe2db.tw/us/Chakra_of_Thought, https://poe2db.tw/us/Cooked, https://poe2db.tw/us/Instilled_Venom, https://poe2db.tw/us/Event_Horizon, https://poe2db.tw/us/Spaghettification
- Angka level 67 dan langkah endgame: dihitung dengan engine PoB (PoE2) 0.28.1 dari `29des.xml` (30 Desember 2026, 00:15), dengan musuh level 67 dan penalty -60%. Poin 10–12, quality armour 20%, dan penggantian node Attribute dihitung dari salinan file itu yang diubah. Level area per tier Waystone dan batas level Despair: https://poe2db.tw/us/Waystones, https://poe2db.tw/us/Despair (dibuka 30 Desember 2026)
- Body armour pengganti Briskwrap: contoh item dipasang di engine PoB (PoE2) 0.28.1 pada build `29des.xml`. Base dan requirement-nya dicocokkan dengan https://poe2db.tw/us/Body_Armours (dibuka 30 Desember 2026)
- Angka level 70, skenario pure physical, contoh armour dan dagger, dan pencarian support serta anoint: dihitung dengan engine PoB (PoE2) 0.28.1 dari `01jan.xml` (1 Januari 2027, 13:41). Angka biasa memakai musuh level 67 dan penalty -60%. Skenario physical memakai musuh biasa level 70, 75, dan 80 yang hanya memberi physical damage. Contoh item dipasang di engine. Tier mod, base armour, base dagger, base flask, dan rumus armour serta stun dari file data PoB 0.28.1
- Mekanik defense (dibuka 1 Januari 2027): https://poe2db.tw/us/Armour, https://poe2db.tw/us/Stun, https://poe2db.tw/us/Stone_Charm, https://poe2db.tw/us/Leech, https://poe2db.tw/us/Acrobatics, https://poe2db.tw/us/Blind, https://poe2db.tw/us/Runic_Ward, https://poe2db.tw/us/Daggers
- Ascendancy (dibuka 1 Januari 2027): https://poe2db.tw/us/Assassin, https://poe2db.tw/us/Into_the_Shadows, https://poe2db.tw/us/Elusive_Shade, https://poe2db.tw/us/Veil_of_Night, https://poe2db.tw/us/Soul_Collector, https://poe2db.tw/us/Killstreak, https://poe2db.tw/us/Stealth, https://poe2db.tw/us/Ascendancy_class, https://poe2db.tw/us/Trial_of_the_Sekhemas, https://poe2db.tw/us/Trial_of_Chaos
- Support dan currency (dibuka 1 Januari 2027): https://poe2db.tw/us/Swift_Affliction_II, https://poe2db.tw/us/Heft, https://poe2db.tw/us/Life_Leech_II, https://poe2db.tw/us/Perfect_Jewellers_Orb, https://poe2db.tw/us/Artificers_Orb
- Moon Dagger (dibuka 22 Desember 2026): https://poe2db.tw/us/Moon_Dagger, https://poe2db.tw/us/Lunaris_Boosted

Harga dan listing dagger dari trade site resmi, https://www.pathofexile.com/trade2/search/poe2/Conquerors%20of%20Wraeclast, dicek 21–22 Desember 2026. Ring, gloves, dan boots dicek 23 Desember 2026. Prospero's Coin dan Unset Ring dicek 24 Desember 2026.
