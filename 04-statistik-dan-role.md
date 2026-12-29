# Statistik dan role

Kekuatan setiap karakter ditentukan oleh sembilan statistik dan satu role. Role menentukan siapa yang Strong melawan siapa, dan statistik mana yang naik paling cepat.

![Layar statistik di menu Unit, dengan rincian HP terbuka](gambar/04-statistik-dan-role/layar-statistik-di-menu-unit-dengan-rincian-hp-terbuka.webp)

Angka di menu Unit adalah totalnya. Angka hijau dalam kurung adalah tambahan dari Base, dan rinciannya muncul saat statistik itu diketuk.

| Bagian | Isinya |
| --- | --- |
| Base | Angka di level 1, sebelum evolusi dan tanpa item. |
| Level Up | HP dan DMG +2% tiap naik level. |
| Skill Tree | Kenaikan otomatis menurut role, HP atau DMG +12% di level 5, 15, dan seterusnya sampai 95, ditambah penguat skill yang dipilih. |
| Evolusi | HP dan DMG +30%, DEF +5% di tiap evolusi. |
| Item | Item yang sedang dipakai. |

## Arti tiap statistik

| Istilah | Arti |
| --- | --- |
| **Hit Point (HP)** | Nyawa hero, unit, atau bangunan. Kalau habis, hero atau unit gugur, sedangkan bangunan hancur. |
| **Damage (DMG)** | Besar damage dasar dari satu serangan. Skill dihitung dari angka ini, misalnya 150% DMG. |
| **Defense (DEF)** | Persentase damage yang diredam. Dengan DEF 25%, serangan 100 damage menjadi 75. DEF dari level, item, dan pilihan digabung bertahap, jadi tidak pernah mencapai 100%. |
| **Attack Speed (ATK SPD)** | Jumlah serangan per second. ATK SPD 0,5 berarti satu serangan tiap 2 sec. |
| **Speed (SPD)** | Kecepatan berjalan di medan perang. Jarak bentengmu ke sarang musuh 1.960, jadi SPD 56 butuh sekitar 35 sec. |
| **Range (RNG)** | Jarak terjauh yang bisa diserang. Jarak dekat sekitar 20 sampai 45, jarak jauh 160 ke atas. |
| **Critical Rate (CRIT RATE)** | Peluang sebuah serangan menjadi critical. Semua mulai dari 5%. |
| **Critical Damage (CRIT DMG)** | Besar damage saat critical. 200% berarti dua kali damage biasa. |
| **Damage per Second (DPS)** | Rata-rata damage per second ke satu target, sudah termasuk ATK SPD dan CRIT. Skill belum dihitung. |
| **Max Unit** | Jumlah terbanyak unit itu di medan pada saat yang sama. Yang gugur diganti prajurit baru dari benteng. |
| **Effective HP** | Total damage yang bisa diterima setelah DEF ikut dihitung. |

### Rumus DPS

DMG × ATK SPD × (1 + CRIT RATE × (CRIT DMG − 100%))

Contoh Pemanah level 1: 17 × 0,77 × (1 + 5% × 100%) = **13,7**.

### Batas statistik

| Statistik | Batas |
| --- | --- |
| CRIT RATE | 60% dari level dan skill, 75% kalau ditambah item |
| CRIT DMG | 450% |
| DEF | 60% |
| Damage Reduction | 70% |

## Role

Role adalah tugas utama hero atau unit di medan perang.

- Fighter Strong vs Ranged.
- Ranged Strong vs Tank.
- Tank Strong vs Fighter.
- Support netral terhadap semua role.

Strong berarti damage-nya 25% lebih besar. Weak berarti damage-nya 20% lebih kecil.

| Role | Effective HP | DPS | Ke sarang |
| --- | --- | --- | --- |
| Fighter | 525 | 61 | 100% |
| Ranged | 218 | 46 | 80% |
| Tank | 2.326 | 33 | 150% |
| Support | 356 | 29 | 70% |

Angka di atas rata-rata satu unit di level 20.

| Istilah | Arti |
| --- | --- |
| **Fighter** | Penyerang jarak dekat dengan critical besar. Kuat melawan Ranged. Cepat gugur kalau dihadang Tank. |
| **Ranged** | Menyerang dari barisan belakang. DPS-nya tinggi, HP-nya kecil. Kuat melawan Tank. Jangan sampai didekati Fighter. |
| **Tank** | Berdiri paling depan dan menahan serangan. Kuat melawan Fighter. Juga paling cepat menghancurkan sarang musuh. |
| **Support** | Menyembuhkan atau menguatkan kawan. Netral terhadap semua role. DPS-nya kecil, jadi butuh pasukan lain di depannya. |

Susunan yang aman: minimal satu Tank di depan, Ranged di belakang, lalu Fighter atau Support sesuai musuhnya. Role tiap musuh bisa dilihat sebelum berangkat dan di Indeks.

| Faksi | Fighter | Ranged | Tank | Support |
| --- | --- | --- | --- | --- |
| Laskar Kerajaan | Arya Wiraguna, Prajurit Pedang, Prajurit Tombak | Pemanah, Penombak Berkuda | Pengawal Tameng, Gajah Perang | Belum ada |
| Padepokan Rimba | Murid Silat, Babi Hutan, Harimau Jadian | Penyumpit | Beringin Berjalan | Nyai Sekar Arum, Resi |
| Bengkel Empu | Tukang Palu, Pembawa Lodong | Empu Lodra, Pelontar Bom, Penembak Sumpit Api, Meriam Lela | Kereta Baja | Belum ada |
| Perguruan Keris | Ken Sasmita, Murid Keris, Pendekar Bayangan, Guru Besar | Pelempar Pisau, Penjinak Keris Terbang | Pendekar Toya | Belum ada |
| Kahyangan | Bidadari Tombak, Kuda Sembrani | Ratu Laras Ayu, Pemanah Awan, Pemanggil Petir | Penjaga Gerbang Awan | Bidadari |
| Bangsa Buto | Buto Kecil, Buto Ijo | Pelempar Batu | Prabu Jayamurka, Kerbau Sakti, Arca Dwarapala | Dukun Buto |

## Cara damage dihitung

Damage adalah pengurangan HP akibat serangan atau efek. Setiap serangan melewati urutan ini:

1. DMG penyerang, ditambah Buff sesaat, misalnya dari Dukun Buto atau Amarah Perang.
2. Dikali persen skill, kalau serangannya dari skill.
3. Dikali 125% kalau Strong, atau 80% kalau Weak.
4. Dikali CRIT DMG kalau critical.
5. Diacak sedikit, dari 90% sampai 110%.
6. Dikurangi DEF, lalu dikurangi Damage Reduction, misalnya dari Pengawal Tameng atau Perisai Gaib.

Contoh: Prajurit Pedang dengan DMG 14 menyerang Kuntilanak. Fighter Strong melawan Ranged, jadi damage-nya 14 × 125% = **17,5**.

## Level dan EXP

- Hero dan unit yang baru dibeli selalu mulai dari level 1.
- Hero, unit, dan mantra yang **dibawa** mendapat EXP setelah perang. Yang tidak dibawa tidak dapat.
- Menang memberi EXP penuh. Kalah tetap memberi 10%, ditambah sampai 45% sesuai damage ke sarang musuh.
- Mode Sulit memberi EXP 1,5 kali. Padepokan di menu Upgrade menambah 15% tiap tingkat.
- Tiap naik level, HP dan DMG naik 2%. Tambahan menurut role datang di level tertentu, dan rinciannya ada di halaman [Skill Tree](13-skill-tree.md).
- Batas levelnya 20 di wujud awal, lalu 40, 60, 80, dan 95 setelah Evolusi 1 sampai Evolusi 4. Mantra naik sampai level 20.
- Kalau sudah di batas level tetapi belum evolusi, EXP hanya ditabung sampai cukup untuk satu level.
- Kebutuhan EXP 1,8 kali lebih besar mulai level 20, 4 kali mulai level 30, 6 kali mulai level 40, 14 kali mulai level 50, 22 kali mulai level 60, 34 kali mulai level 70, 110 kali mulai level 80, dan 135 kali mulai level 90.

### EXP untuk naik satu level

| Siapa | Lv 1 | Lv 10 | Lv 19 | Lv 25 | Lv 35 | Lv 45 |
| --- | --- | --- | --- | --- | --- | --- |
| Bintang 1 | 62 | 260 | 458 | 1.062 | 3.240 | 6.180 |
| Bintang 2 | 87 | 364 | 641 | 1.487 | 4.536 | 8.652 |
| Bintang 3 | 118 | 494 | 870 | 2.018 | 6.156 | 11.742 |
| Bintang 4 | 155 | 650 | 1.145 | 2.655 | 8.100 | 15.450 |
| Hero | 99 | 416 | 733 | 1.699 | 5.184 | 9.888 |
| Mantra | 74 | 312 | 550 | – | – | – |

| Siapa | Lv 55 | Lv 65 | Lv 75 | Lv 85 |
| --- | --- | --- | --- | --- |
| Bintang 1 | 17.500 | 32.340 | 57.460 | 210.100 |
| Bintang 2 | 24.500 | 45.276 | 80.444 | 294.140 |
| Bintang 3 | 33.250 | 61.446 | 109.174 | 399.190 |
| Bintang 4 | 43.750 | 80.850 | 143.650 | 525.250 |
| Hero | 28.000 | 51.744 | 91.936 | 336.160 |

EXP dari Babak 2 naik di tiap stage, jadi pasukan yang ikut perang naik level kira-kira seiring dengan stage-nya. Dengan 1,3 kali menang per stage, hero sampai level 80 di sekitar stage 67 Normal dan level 95 di sekitar stage 67 Sulit.

### EXP mantra

Mantra naik lebih cepat kalau sering dipakai dalam perang: hanya dibawa 25%, sekali 50%, tiga kali 100%, lima kali atau lebih 150%.

## Evolusi

Hero dan unit bisa berevolusi empat kali, di level 20, 40, 60, dan 80. Evolusi 2 terbuka setelah ke-30 stage tamat di mode Normal dan Sulit, bersamaan dengan Boss Challenge. Evolusi 3 terbuka setelah stage 30 Mode Gerhana, bersamaan dengan Babak 2. Evolusi 4 terbuka setelah 45 stage Babak 2 tamat di mode Normal. Tombolnya ada di menu Unit, tab Skill Tree. Biayanya gold, dibayar sekali untuk tiap evolusi.

Sebelum syaratnya terpenuhi, kotak evolusi di Skill Tree tampil kelabu dan terkunci. Harga, wujud, statistik, dan skill evolusinya bisa dilihat di Indeks dengan memilih Evolusi 1 sampai Evolusi 4.

Yang sudah berevolusi mendapat lambang I sampai IV di Unit, Formasi, dan medan perang. Angkanya mengikuti tingkat evolusinya.

![Lambang Evolusi 1 sampai Evolusi 4](gambar/04-statistik-dan-role/lambang-evolusi-1-sampai-evolusi-4.webp)

| Siapa | Evolusi 1 | Evolusi 2 | Evolusi 3 | Evolusi 4 |
| --- | --- | --- | --- | --- |
| Bintang 1 | 4.000 | 20.000 | 80.000 | 240.000 |
| Bintang 2 | 6.000 | 30.000 | 120.000 | 360.000 |
| Bintang 3 | 9.000 | 45.000 | 180.000 | 540.000 |
| Bintang 4 | 13.000 | 65.000 | 260.000 | 780.000 |
| Hero | 16.000 | 80.000 | 320.000 | 900.000 |

### Yang didapat

- Rupa baru, dengan lambang I, II, III, atau IV di gambarnya.
- HP dan DMG +30%, DEF +5%.
- Satu skill baru di tiap evolusi, berbeda untuk tiap karakter.
- Batas level naik: 40, 60, 80, lalu 95.
- Pilihan penguat untuk skill yang baru didapat, di level 30, 50, 70, dan 90.

Mantra tidak berevolusi.

Rencana Evolusi 5 ada di halaman [Rencana](28-rencana.md).

---

[Daftar isi](README.md) · [Sebelumnya: Cara main](03-cara-main.md) · [Berikutnya: Hero](05-hero.md)
