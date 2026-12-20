# Panduan Lengkap Sistem Monitoring Kualitas Air dan Dosing Otomatis
## Arsitektur 2 ESP32 + Raspberry Pi 5 sebagai server lokal

**Pembagian final:** ESP32 #1 menangani seluruh sistem kualitas air, flow, dan kendali pompa dosing (melalui modul relay); ESP32 #2 khusus membaca PZEM untuk monitoring listrik; Raspberry Pi 5 menjadi server lokal dan dashboard.

> **Status dokumen:** rancangan kerja awal berdasarkan komponen dan foto yang sudah dibahas. Bagian yang belum bisa dipastikan dari foto diberi tanda **PERLU VERIFIKASI**. Jangan langsung menyalakan seluruh rangkaian sebelum verifikasi pin, tegangan, dan tipe modul.
>
> **Revisi:** driver pompa dosing diganti dari MOSFET menjadi **modul relay** (3 kanal). Perubahan ada di bagian 3.1, 4.1, 4.2, 5.1, 5.5, 5.6, 6.1, 8, 9, 10, 12, 13, dan 14.

---

# 1. Gambaran umum: alat ini dibuat untuk apa?

Alat ini adalah **sistem pemantauan kualitas air, pemantauan aliran, pemantauan konsumsi listrik, dan pemberian cairan dosis secara terkontrol**.

Sistem membaca kondisi air melalui satu sensor pH dan **dua sensor TDS yang masing-masing memiliki probe sendiri**. AM2301 memantau suhu dan kelembapan udara. Flow sensor memantau aliran air. ESP32 #1 menangani sensor kualitas air, flow sensor, serta modul relay pompa-pompa dosing. ESP32 #2 hanya membaca PZEM-004T untuk monitoring listrik AC. Raspberry Pi 5 menerima data dari kedua ESP32, menyimpan histori, dan menyajikan dashboard. Perintah dosing dari dashboard diteruskan Raspberry Pi ke ESP32 #1; pompa tetap memiliki timeout dan pengaman lokal.

Semua data dikirim ke **Raspberry Pi 5 yang menjadi server lokal**. Dashboard dibuka melalui jaringan lokal (Wi-Fi/LAN), sehingga sistem tidak membutuhkan cloud untuk fungsi utamanya.

Contoh penggunaan:
- Memantau pH dan dua pembacaan TDS (TDS 1 dan TDS 2) pada wadah/titik sampel.
- Memantau suhu dan kelembapan udara menggunakan AM2301.
- Melihat apakah air sedang mengalir dan berapa debitnya.
- Melihat tegangan, arus, daya, energi, frekuensi, serta faktor daya dari jalur AC yang dipantau PZEM.
- Menjalankan pompa dosing untuk menambahkan cairan koreksi dalam jumlah kecil.
- Menyimpan riwayat pembacaan dan menampilkan grafik serta alarm pada dashboard.

**Penting:** pH dan TDS bukan parameter yang sama. pH menunjukkan tingkat asam/basa, sedangkan TDS memperkirakan jumlah zat terlarut. TDS tidak dapat mengidentifikasi jenis zat terlarut. Sistem ini juga bukan alat penentu keamanan air minum tanpa sensor dan pengujian tambahan.

# 2. Cara kerja sistem dengan bahasa sederhana

Bayangkan ada satu tangki air.

1. Probe pH dicelupkan ke air dan mengirim sinyal ke modul pengondisi pH.
2. Probe TDS 1 dan probe TDS 2 masing-masing terhubung ke modul TDS sendiri dan dibaca secara terpisah.
3. AM2301 mengukur suhu dan kelembapan udara di sekitar instalasi.
4. ESP32 pertama membaca pH, kedua kanal TDS, serta AM2301.
5. Flow sensor YF-S201 mengirim pulsa ke ESP32 #1 untuk memantau aliran air.
6. ESP32 #2 membaca PZEM-004T melalui UART dan mengirim data listrik.
7. ESP32 #1 membaca sensor kualitas air dan mengendalikan pompa dosing melalui modul relay.
8. Kedua ESP32 mengirim data melalui Wi-Fi/MQTT ke Raspberry Pi 5.
9. Raspberry Pi menyimpan data dan menampilkan dashboard.
10. Jika operator memberi perintah dosing dari dashboard, Raspberry Pi meneruskannya ke ESP32 #1. Pada mode otomatis, aturan yang sudah divalidasi juga dapat meminta ESP32 #1 melakukan dosing.
11. ESP32 #1 memeriksa interlock, menjalankan pompa sesuai durasi lokal yang dibatasi, mematikannya, menunggu pencampuran, lalu membaca ulang sensor.

Contoh simulasi:
- pH terbaca 5,8.
- Batas bawah target disetel 6,5.
- Dashboard memberi status **pH rendah**.
- Jika mode otomatis aktif, Raspberry Pi mengirim permintaan dosing ke ESP32 #1 setelah aturan profil terpenuhi; ESP32 #1 tetap memeriksa ulang sensor, flow, batas dosis, dan timeout lokal sebelum relay pompa menyala.
- Pompa menyala, misalnya 3 detik, lalu mati.
- Sensor membaca ulang air setelah waktu pencampuran.
- Dashboard menampilkan nilai pH terbaru dan catatan aktivitas pompa.

Angka di atas hanya contoh simulasi, bukan rekomendasi dosis kimia. Jenis cairan koreksi, konsentrasi, volume tangki, dan hasil uji kalibrasi harus diketahui sebelum fitur dosing otomatis dipakai pada air sebenarnya.

# 3. Komponen dan fungsi

## 3.1 Komponen utama

| No. | Komponen | Fungsi | Catatan |
|---|---|---|---|
| 1 | ESP32 #1 (ESP32 DevKit V1 30-pin) | Water Quality, Flow & Dosing Controller | Membaca pH, TDS 1, TDS 2, AM2301, YF-S201, dan mengendalikan modul relay pompa dosing |
| 2 | ESP32 #2 (tipe board perlu dikonfirmasi) | Electrical Monitoring Node | Khusus membaca PZEM-004T V4.0; tidak mengendalikan pompa dosing |
| 3 | Raspberry Pi 5 | Server lokal | Menjalankan MQTT, database, backend, dan dashboard |
| 4 | Elektroda pH E201-C BNC | Mengukur pH air | Probe saja; wajib dipasangkan dengan modul pengondisi sinyal pH |
| 5 | Modul PH-Sensor | Mengolah sinyal elektroda pH | Foto menunjukkan 6 pin: TO, DO, PO, G, G, V+; pastikan urutan dari tulisan PCB |
| 6 | 2 × Modul TDS Meter V1.0 + 2 probe terpisah | Mengukur TDS pada dua kanal/titik/sampel | Masing-masing modul memakai probe sendiri; antarmuka dan pin tetap perlu diverifikasi |
| 7 | AM2301 / DHT21 | Mengukur suhu dan kelembapan udara | Sensor udara, bukan sensor suhu air |
| 8 | PZEM-004T V4.0 + CT | Mengukur parameter listrik AC | Foto spesifikasi menyebut UART TTL 9600 bps, 80–260 VAC, hingga 100 A; pastikan varian dan wiring terminal |
| 9 | Flow sensor YF-S201 | Menghasilkan pulsa sesuai aliran air | Label menunjukkan 3,5–24 VDC dan rentang 1–30 L/menit |
| 10 | 3 × pompa peristaltik dosing DC | Menambahkan Nutrisi A, Nutrisi B, dan pH Down | Satu pompa khusus untuk setiap cairan; listing unit menunjukkan 4–6 VDC, rekomendasi 6 V, sekitar 300 mA, 20–60 mL/menit; verifikasi arus start/stall |
| 11 | 3 × kanal modul relay (3 modul 1-kanal atau 1 modul 4-kanal, 1 kanal cadangan) | Sakelar masing-masing pompa A, B, dan pH Down | Satu kanal independen per pompa; pilih modul dengan optocoupler yang bisa dipicu sinyal 3,3 V; rating kontak DC minimal 6 V / 1 A; pakai kontak **NO** (Normally Open) |
| 12 | Catu daya DC pompa | Menyuplai pompa | Gunakan catu 6 V yang stabil sesuai spesifikasi pompa |
| 13 | Catu daya ESP32, sensor, dan coil relay | Menyuplai rangkaian logika dan coil relay | 5 V/3,3 V sesuai modul; arus coil relay dan arus pompa jangan diambil dari pin ESP32 |
| 14 | Selang, fitting, wadah/tangki | Jalur cairan dan tempat pengujian | Pastikan bahan selang kompatibel dengan cairan |
| 15 | Kabel, terminal, konektor, box | Perakitan | Pisahkan kabel AC dari rangkaian tegangan rendah |
| 16 | 3 × dioda flyback (misalnya 1N4007 atau 1N5819) | Meredam lonjakan tegangan balik motor pompa | Dipasang paralel pada masing-masing pompa |

## 3.2 Komponen yang terlihat pada foto

### A. Elektroda pH E201-C BNC
Elektroda ini adalah bagian sensor yang bersentuhan dengan sampel air. Kabel BNC menghubungkannya ke modul PH-Sensor. **Jangan sambungkan elektroda BNC langsung ke GPIO ESP32.** Sinyalnya sangat kecil dan memerlukan rangkaian pengondisi sinyal.

### B. Modul PH-Sensor enam pin
Tulisan pin yang disebutkan adalah:

| Pin | Fungsi umum | Sambungan rancangan |
|---|---|---|
| TO | Keluaran suhu pada sebagian modul sejenis | Tidak dipakai sebelum fungsi/level diverifikasi |
| DO | Keluaran digital komparator | Opsional; tidak diperlukan untuk pembacaan pH analog |
| PO | Keluaran analog pH | Ke ADC ESP32 melalui pemeriksaan rentang tegangan |
| G | Ground | GND |
| G | Ground kedua | GND |
| V+ | Catu positif | Sesuai tegangan modul; verifikasi label/datasheet |

Nama TO/DO/PO umum ditemukan pada modul pH sejenis, tetapi **jangan menganggap semua clone memiliki susunan dan tegangan yang sama**. Periksa tulisan pada sisi komponen dan ukur keluaran PO sebelum menghubungkannya ke ESP32. ADC ESP32 tidak boleh menerima tegangan melebihi batas GPIO (umumnya 3,3 V).

### C. Modul TDS Meter V1.0
Foto menunjukkan papan bertuliskan **TDS Meter V1.0**, probe TDS, dan konektor. Listing yang ditunjukkan menyebut papan adaptor bekerja pada 3,3–5,5 V dan keluaran 0–2,3 V. Namun foto belum cukup untuk memastikan apakah versi yang dimiliki mengeluarkan sinyal analog, UART, atau susunan pin tertentu.

**Jangan menebak pin konektor TDS.** Sebelum wiring final, perlu foto sisi depan dan belakang yang fokus pada tulisan pin/konektor, atau tautan/datasheet produk yang tepat. Jika keluarannya analog 0–2,3 V, keluaran itu dapat dibaca ADC ESP32 setelah GND disatukan. Jika antarmukanya digital, gunakan protokol sesuai modul. Jika kedua modul yang dimiliki sama-sama TDS Meter V1.0, perlakukan keduanya sebagai dua kanal independen: satu probe selalu dipasangkan dengan modulnya sendiri. Jangan menyatukan dua keluaran OUT pada satu GPIO.

### D. PZEM-004T V4.0
Dari spesifikasi listing yang ditunjukkan:
- Tegangan ukur: 80–260 VAC.
- Arus: hingga 100 A (melalui CT yang sesuai).
- Daya aktif: hingga 23 kW menurut listing.
- Frekuensi: 45–65 Hz.
- Faktor daya: 0,00–1,00.
- Komunikasi: UART TTL, 9600 bps, 8N1.
- Resolusi yang dicantumkan: tegangan 0,1 V; arus 0,001 A; daya 0,1 W; energi 1 Wh.

PZEM pada ESP32 #2 dipakai untuk memantau **jalur listrik AC/peralatan yang diukur**, bukan untuk mengukur tegangan DC pompa dosing. Jika konsumsi pompa DC 6 V ingin diukur secara terpisah, diperlukan sensor arus/tegangan DC seperti INA219/INA226 dan integrasi tambahan; itu bukan fungsi PZEM. Pastikan tipe terminal PZEM dan CT sesuai unit yang dibeli.

### E. Flow sensor YF-S201
Label pada foto menyebut:
- Tegangan operasi: 3,5–24 VDC.
- Rentang aliran: 1–30 L/menit.
- Tiga kabel yang lazim: merah (VCC), hitam (GND), kuning (pulse signal).

Warna kabel lazim, tetapi tetap cocokkan dengan label/datasheet unit. Keluaran pulsa dapat berupa open-collector pada banyak sensor sejenis; gunakan pull-up ke **3,3 V**, bukan otomatis ke 5 V, ketika masuk ke GPIO ESP32.

### F. Pompa peristaltik dosing
Listing yang ditunjukkan menyebut:
- Tegangan DC: 4–6 V (rekomendasi 6 V).
- Arus: sekitar 300 mA.
- Debit: 20–60 mL/menit.
- Kecepatan: 0,1–60 RPM.
- Diameter dalam selang: 2 mm.
- Diameter luar selang: 4,5 mm.

Pompa ini adalah **pompa dosing**, bukan flow sensor. Pompa memindahkan cairan dari botol dosis ke tangki. Flow sensor YF-S201 adalah sensor yang mendeteksi aliran air pada jalur pipa. Keduanya berbeda fungsi.

### G. Modul relay
Modul relay bekerja sebagai sakelar mekanis: sinyal 3,3 V dari GPIO ESP32 mengaktifkan coil relay, lalu kontak relay menyambung/memutus jalur +6 V ke pompa. Hal yang perlu diperiksa pada modul yang dimiliki:
- **Tegangan coil:** umumnya 5 V (ada juga 3,3 V atau 12 V). Coil 5 V disuplai dari catu 5 V, bukan dari pin ESP32.
- **Logika trigger:** *active-low* (relay ON saat pin IN = LOW) atau *active-high* (relay ON saat IN = HIGH). Banyak modul murah bertipe active-low.
- **Optocoupler:** jika ada, ikuti jumper VCC/JD-VCC pada modul agar sisi sinyal dan sisi coil terpisah.
- **Rating kontak:** harus di atas arus pompa untuk beban DC (bukan hanya rating AC pada label relay).
- **Kompatibilitas 3,3 V:** pastikan modul benar-benar bisa dipicu level 3,3 V ESP32; ukur/uji sebelum dipasang pada pompa.

# 4. Arsitektur sistem

## 4.1 Pembagian tugas dua ESP32

Pembagian kerja final yang digunakan dalam dokumen ini:

### ESP32 #1 — Water Quality, Flow & Dosing Controller
- Membaca satu modul pH, dua modul TDS independen, dan AM2301.
- Menghitung pulsa flow sensor YF-S201.
- Mengendalikan setiap pompa dosing melalui kanal relay tersendiri (jumlah kanal mengikuti jumlah pompa yang benar-benar dipasang).
- Menerima perintah dosing dari Raspberry Pi melalui MQTT.
- Memiliki timeout lokal, interlock, watchdog, dan kondisi fail-safe; relay harus OFF (pompa mati) saat boot/reset atau sensor tidak valid.
- Mengirim pembacaan sensor, flow, status setiap pompa, dan status node ke Raspberry Pi.

### ESP32 #2 — Electrical Monitoring Node
- Khusus membaca PZEM-004T V4.0 melalui UART TTL.
- Mengirim tegangan, arus, daya aktif, energi, frekuensi, faktor daya, dan status komunikasi ke Raspberry Pi.
- Tidak mengendalikan pompa dosing dan tidak membaca sensor kualitas air.
- Jika ESP32 #2 atau PZEM offline, monitoring kualitas air dan kontrol lokal ESP32 #1 tetap dapat berjalan.

### Raspberry Pi 5 — Local Server
- Menjalankan broker MQTT (Mosquitto).
- Menjalankan backend/flow logic (misalnya Node-RED).
- Menyimpan data (misalnya SQLite untuk awal; InfluxDB jika ingin time-series lebih serius).
- Menyajikan dashboard melalui browser di jaringan lokal.
- Mengelola profil tanaman, target, alarm, dan aturan/rekomendasi dosing.
- Meneruskan permintaan dosing ke ESP32 #1; ESP32 #1 wajib memvalidasi ulang interlock dan menjalankan timeout secara lokal.
- Menyimpan log perintah pompa dan hasil sensor.

## 4.2 Diagram arsitektur

```text
 PROBE pH       PROBE TDS 1       PROBE TDS 2       AM2301       YF-S201
    |               |                 |               |             |
 Modul pH       Modul TDS #1      Modul TDS #2       Sensor      Flow sensor
    |               |                 |               |             |
    +---------------+-----------------+---------------+-------------+
                                    |
                                    v
                      +----------------------------+
                      |          ESP32 #1           |
                      | Water Quality + Flow +      |
                      | Dosing Controller           |
                      | pH, TDS1, TDS2, AM2301      |
                      | Flow + relay outputs        |
                      +----------------------------+
                              | Wi-Fi / MQTT
                              v
+----------------------------------------------------------------+
|                       RASPBERRY PI 5                            |
| MQTT (Mosquitto) | Node-RED | Database | Dashboard | Alarm       |
| Plant Profile Management | Dosing command & activity log        |
+----------------------------------------------------------------+
                              ^
                              | Wi-Fi / MQTT
                      +----------------------------+
                      |          ESP32 #2           |
                      | Electrical Monitoring      |
                      | PZEM-004T V4.0 only         |
                      +----------------------------+
                              ^
                              |
                         PZEM-004T
                       AC energy meter

GPIO25 -> Relay CH1 (IN1) -> Pompa Nutrisi A
GPIO26 -> Relay CH2 (IN2) -> Pompa Nutrisi B
GPIO14 -> Relay CH3 (IN3) -> Pompa pH Down
```

Koneksi ESP32 ke Raspberry Pi menggunakan Wi-Fi pada jaringan lokal. Raspberry Pi tidak harus terhubung ke internet agar dashboard lokal dan MQTT berjalan. Untuk akses dari luar jaringan rumah/lab, diperlukan pengaturan jaringan tambahan; itu bukan bagian dari rancangan dasar ini.

# 5. Rancangan wiring

## 5.1 Aturan umum sebelum wiring

1. Semua perangkat harus dalam kondisi mati saat memasang kabel.
2. Satukan GND antara ESP32 dan modul sensor DC yang memakai referensi sinyal yang sama.
3. Jangan mengalirkan arus pompa maupun arus coil relay melalui pin 3V3/5V ESP32 yang tidak sanggup menanggungnya; gunakan catu yang sesuai.
4. Gunakan catu daya pompa terpisah yang sesuai, lalu kendalikan pompa menggunakan modul relay (kontak relay sebagai sakelar jalur +6 V).
5. Ukur semua tegangan keluaran modul dengan multimeter sebelum menghubungkannya ke GPIO.
6. Pisahkan jalur AC 220 V dari rangkaian ESP32, sensor, dan kabel sinyal.
7. PZEM terhubung ke sistem AC berbahaya. Pemasangan terminal AC/CT harus dilakukan oleh orang yang kompeten, dengan enclosure tertutup dan proteksi yang sesuai. Jangan merakit bagian AC di breadboard.

## 5.2 Wiring ESP32 #1 — pH, dua TDS, dan AM2301

Board yang dikonfirmasi untuk ESP32 #1 adalah **ESP32 DevKit V1 30-pin (ESP32 klasik)**. Rancangan GPIO berikut menggunakan kanal ADC1 agar pembacaan analog tidak berbenturan dengan penggunaan Wi-Fi. Pin ADC tetap hanya menerima tegangan dalam rentang aman board (maksimum sekitar 3,3 V; jangan mengandalkan toleransi lebih).

Rancangan pin:

| Perangkat | Pin perangkat | ESP32 #1 | Keterangan |
|---|---|---|---|
| Modul pH | V+ | Catu sesuai modul | Verifikasi apakah 5 V atau tegangan lain |
| Modul pH | G | GND | Ground bersama |
| Modul pH | PO | GPIO34 / ADC | Hanya setelah dipastikan tegangan PO tidak melebihi 3,3 V |
| Modul pH | DO | Tidak disambungkan | Opsional untuk alarm ambang digital |
| Modul pH | TO | Tidak disambungkan | Fungsi dan level belum diverifikasi |
| TDS 1 V1.0 | VCC | Sesuai spesifikasi modul | Listing menyebut 3,3–5,5 V; cek unit aktual |
| TDS 1 V1.0 | GND | GND | Ground bersama |
| TDS 1 V1.0 | OUT/analog (jika ada) | GPIO35 / ADC1 | Hanya jika modul benar-benar mengeluarkan analog dan levelnya aman |
| TDS 2 V1.0 | VCC | Sesuai spesifikasi modul | Catu sesuai spesifikasi unit kedua |
| TDS 2 V1.0 | GND | GND | Ground bersama |
| TDS 2 V1.0 | OUT/analog (jika ada) | GPIO32 / ADC1 | Hanya jika modul benar-benar mengeluarkan analog dan levelnya aman |
| AM2301 | VCC | Sesuai spesifikasi sensor | Umumnya 3,3–5 V; periksa versi modul |
| AM2301 | GND | GND | Ground bersama |
| AM2301 | DATA | GPIO27 | Gunakan pull-up data jika versi sensor bare memerlukannya; modul breakout mungkin sudah memilikinya |

**Catatan penting TDS:** GPIO35 untuk TDS 1 dan GPIO32 untuk TDS 2 adalah alokasi ADC1 pada ESP32 DevKit V1 30-pin. Alokasi ini berlaku jika keluaran kedua modul berupa sinyal analog. Tetap identifikasi label VCC, GND, dan OUT pada masing-masing papan; jangan menebak urutan pin konektor. Jika keluaran salah satu modul digital/UART, jangan sambungkan ke pin ADC—ikuti antarmuka modul tersebut. Ukur OUT terhadap GND sebelum disambungkan dan pastikan tidak melebihi batas GPIO.

**Catatan AM2301:** AM2301 adalah sensor suhu dan kelembapan udara. Sensor ini tidak mengukur suhu larutan/tandon. Jika suhu air dibutuhkan, tambahkan sensor tahan air seperti DS18B20 sebagai kanal terpisah.

### Pemeriksaan awal pH
- Sambungkan probe BNC ke konektor BNC modul pH.
- Beri catu sesuai spesifikasi modul.
- Ukur tegangan PO terhadap GND.
- Pastikan nilai tertinggi tetap dalam batas ADC ESP32.
- Lakukan kalibrasi memakai larutan buffer pH 4,00; 6,86/7,00; dan 9,18/10,00 sesuai standar buffer yang tersedia.
- Catat nilai ADC/tegangan untuk setiap buffer dan buat persamaan kalibrasi.

Jangan menganggap nilai ADC mentah sama dengan nilai pH. Diperlukan kalibrasi.

### Pemeriksaan awal TDS 1 dan TDS 2
- Pastikan setiap probe terhubung ke modul pasangannya sendiri. Jangan menukar koneksi probe saat pengujian awal.
- Periksa label konektor output pada kedua papan secara terpisah.
- Uji satu modul pada satu waktu, lalu uji keduanya bersamaan untuk melihat kemungkinan gangguan silang.
- Kalibrasi TDS 1 dan TDS 2 secara independen menggunakan larutan standar yang sesuai. Simpan faktor/offset kalibrasi masing-masing.
- Untuk membandingkan dua probe, celupkan keduanya ke sampel homogen yang sama setelah kalibrasi; catat selisih pembacaan.
- Hindari wadah logam atau sumber gangguan listrik dan jangan biarkan probe saling bersentuhan.

### Pemeriksaan awal AM2301
- Pastikan VCC, GND, dan DATA sesuai label modul.
- Baca suhu (°C) dan kelembapan relatif (%RH) dengan interval yang sesuai protokol sensor; jangan polling terlalu cepat.
- Bandingkan hasil dengan alat ukur suhu/kelembapan pembanding jika tersedia.

## 5.3 Wiring ESP32 #1 — flow sensor YF-S201

Gunakan **1 unit YF-S201** pada jalur sirkulasi utama untuk memantau aliran air. Sensor ini bukan pengukur volume dosis Nutrisi A, Nutrisi B, atau pH Down; debit pompa peristaltik dosing dikalibrasi terpisah dengan metode pengukuran volume per durasi.

Rancangan untuk YF-S201:

| Kabel sensor (umum) | Sambungan |
|---|---|
| Merah | Catu DC sesuai sensor (misalnya 5 V jika sesuai unit) |
| Hitam | GND |
| Kuning | GPIO33 ESP32 #1 melalui pull-up 3,3 V bila diperlukan |

Catatan:
- Pastikan keluaran sensor aman untuk GPIO 3,3 V.
- Jika output open-collector, gunakan pull-up 4,7 kΩ–10 kΩ ke 3,3 V.
- Jangan pull-up ke 5 V.
- Gunakan interrupt untuk menghitung pulsa.
- Kalibrasikan faktor pulsa per liter menggunakan volume air terukur. Jangan hanya mengandalkan angka generik dari internet.

Rumus:
```text
frekuensi_pulsa = jumlah_pulsa / waktu_detik
debit_L_per_menit = (jumlah_pulsa / faktor_pulsa_per_liter) / waktu_detik * 60
volume_L = total_pulsa / faktor_pulsa_per_liter
```

## 5.4 Wiring ESP32 #2 — PZEM-004T V4.0 (khusus monitoring listrik)

Untuk sisi komunikasi TTL, rancangan UART sementara:

| PZEM TTL | ESP32 #2 |
|---|---|
| TX | GPIO16 (RX ESP32) |
| RX | GPIO17 (TX ESP32) |
| GND | GND |
| VCC | Sesuai tipe PZEM dan dokumentasinya |

**PERLU VERIFIKASI:** beberapa PZEM memiliki susunan pin/terminal dan kebutuhan catu yang berbeda. Pastikan tulisan pin pada modul yang dibeli. Jangan menyambungkan VCC berdasarkan tebakan. Pastikan level TTL kompatibel dengan ESP32 3,3 V; gunakan level shifter bila dibutuhkan.

Sisi pengukuran AC:
- Ikuti diagram resmi PZEM-004T V4.0 yang sesuai varian.
- CT dipasang pada konduktor yang ditentukan manual PZEM.
- Jangan memasukkan kabel AC ke breadboard.
- Jangan menyentuh terminal ketika bertegangan.
- Gunakan sekering/proteksi, enclosure, strain relief, dan isolasi yang benar.
- Jika belum berpengalaman dengan listrik PLN, minta teknisi kompeten memasang sisi AC.

## 5.5 Wiring pompa dosing 6 V pada ESP32 #1 (menggunakan modul relay)

Sistem ini menggunakan **3 pompa dosing terpisah**: Pompa Nutrisi A, Pompa Nutrisi B, dan Pompa pH Down. Ketiganya dikendalikan ESP32 #1 melalui **3 kanal modul relay independen**. Setiap cairan memiliki botol, selang, dan pompa sendiri. Pompa tidak boleh langsung dihubungkan ke GPIO. Konfigurasi ini belum menyediakan pH Up.

### Rangkaian relay (kontak NO, memutus sisi positif pompa)

Untuk setiap kanal, kontak relay dipasang pada jalur **positif** pompa:

```text
 CATU 6 V DC
   (+) ---------------- COM relay
                        NO  relay -------- Pompa (+)
                                           Pompa (-) ------- (-) Catu 6 V DC

 Dioda flyback paralel pada pompa:
   Katoda (ujung bergaris) -> Pompa (+)
   Anoda                   -> Pompa (-)

 Sisi sinyal/coil modul relay:
   VCC (atau JD-VCC)  <- 5 V (sesuai tegangan coil modul)
   GND                <- GND ESP32 (dan GND catu 5 V)
   IN1                <- GPIO25  (Nutrisi A)
   IN2                <- GPIO26  (Nutrisi B)
   IN3                <- GPIO14  (pH Down)
```

Aturan sambungan:
- **COM** relay ke +6 V; **NO** relay ke positif pompa; negatif pompa langsung ke negatif catu 6 V. Gunakan **NO, bukan NC**, supaya pompa mati jika relay tidak menerima daya atau ESP32 mati.
- Modul relay menyediakan isolasi antara sisi coil dan sisi kontak, sehingga GND catu pompa 6 V **tidak wajib** disatukan dengan GND ESP32 (berbeda dengan rangkaian MOSFET). Cukup GND sisi sinyal modul relay yang disatukan dengan GND ESP32. Jangan menyatukan GND catu pompa dengan GND ESP32 kecuali ada alasan yang jelas.
- Pasang **dioda flyback** paralel pada setiap pompa (katoda ke sisi +, anoda ke sisi −). Dioda tetap berguna pada motor DC yang dikontak relay karena meredam percikan pada kontak dan gangguan elektrik yang bisa mengganggu ESP32.
- Coil relay modul sudah memiliki dioda proteksi sendiri; tidak perlu menambah dioda di coil.
- Tambahkan sekering pada jalur +6 V sesuai arus aktual dan gunakan catu 6 V yang mampu memasok arus start motor. Listing 300 mA adalah angka nominal; ukur arus aktual ketika pompa berjalan dan saat mulai berputar.

### Catu dan arus coil relay
- Modul relay 5 V biasanya menarik sekitar 70–90 mA per kanal saat ON. Untuk 3 kanal, siapkan margin sekitar 0,3 A dari catu 5 V.
- Jangan mengambil arus coil dari pin 3V3 ESP32. Gunakan catu 5 V yang cukup (misalnya adaptor 5 V atau pin VIN/5V board jika catu USB/adaptor board memadai).
- Jika modul memiliki jumper **VCC–JD-VCC**, lepas jumper dan beri JD-VCC catu 5 V terpisah bila ingin isolasi optocoupler penuh; sambungkan VCC sisi sinyal ke 3,3 V ESP32. Jika tidak ada jumper, ikuti petunjuk modul.

### Logika trigger dan keamanan saat boot
- Tentukan apakah modul **active-low** atau **active-high**, lalu definisikan di firmware, misalnya:
  ```text
  RELAY_ON_LEVEL  = LOW  (active-low)  atau HIGH (active-high)
  RELAY_OFF_LEVEL = kebalikannya
  ```
- Di firmware, tulis level **OFF** ke pin **sebelum** mengatur pin sebagai output agar relay tidak sempat menyala saat setup.
- Pada modul active-low, pin yang mengambang atau HIGH = relay OFF. Pastikan modul tidak membuat relay ON saat ESP32 belum selesai boot.
- **Catatan GPIO14:** pada ESP32 klasik, GPIO14 mengeluarkan sinyal PWM singkat saat boot sehingga relay kanal 3 (pH Down) bisa berkedip/“klik” sesaat sewaktu reset. Jika ini terjadi dan tidak dapat diterima, pindahkan kanal pH Down ke GPIO yang tidak memiliki perilaku boot khusus (misalnya GPIO13) dan perbarui pemetaan pin. Uji dengan pompa dilepas atau diganti LED terlebih dahulu.
- Pull-up/pull-down gate 10 kΩ seperti pada rangkaian MOSFET **tidak diperlukan**; modul relay sudah memiliki rangkaian input sendiri.

### Batasan relay yang perlu diperhatikan
- Relay adalah sakelar mekanis: ON/OFF saja, **tidak untuk PWM** dan tidak mengatur kecepatan pompa. Volume dosis diatur melalui durasi aktivasi.
- Waktu respons relay sekitar 10–20 ms. Durasi dosis sangat pendek (kurang dari sekitar 200–300 ms) tidak akurat; kalibrasi volume per durasi harus memakai durasi yang realistis.
- Kontak relay memiliki umur terbatas, terutama pada beban motor DC. Batasi jumlah aktivasi per jam/hari di firmware dan jangan melakukan switching cepat berulang.
- Bunyi “klik” saat relay bekerja itu normal.

Untuk konfigurasi 3 pompa saat ini, gunakan GPIO25 untuk Nutrisi A, GPIO26 untuk Nutrisi B, dan GPIO14 untuk pH Down (dengan catatan GPIO14 di atas). Satu GPIO hanya mengendalikan satu input relay. Jangan menghubungkan motor langsung ke GPIO. GPIO13 tidak dipakai pada konfigurasi tiga pompa ini (kecuali dipakai sebagai pengganti GPIO14).

### Pemetaan tiga kanal pompa yang dipakai

| Cairan | GPIO ESP32 #1 | Kanal relay | Pompa |
|---|---:|---|---|
| Nutrisi A | GPIO25 | Relay CH1 | Pompa peristaltik A |
| Nutrisi B | GPIO26 | Relay CH2 | Pompa peristaltik B |
| pH Down | GPIO14 | Relay CH3 | Pompa peristaltik pH Down |

Untuk setiap kanal relay: +6 V menuju COM; NO menuju positif pompa; negatif pompa menuju negatif catu 6 V; IN menerima sinyal GPIO; VCC/GND modul relay mengikuti catu 5 V. Pasang dioda flyback pada setiap pompa. Gunakan supply 6 V terpisah dari jalur 3,3 V/5 V ESP32 dan pilih kapasitas berdasarkan arus start/stall ketiga pompa; jangan menganggap angka 300 mA sebagai arus puncak.

**Penting untuk nutrisi:** jangan pernah mencampur larutan pekat A dan B dalam satu wadah atau satu selang. Dosing A dan B dilakukan terpisah ke reservoir, disertai jeda/pengadukan yang memadai. Pompa pH Down juga diberikan bertahap, lalu tunggu pencampuran dan ukur ulang pH.

## 5.6 Ringkasan pin sementara

Alokasi output dosing yang dipakai pada rancangan ini adalah GPIO25 untuk Nutrisi A, GPIO26 untuk Nutrisi B, dan GPIO14 untuk pH Down. Semua output harus dipaksa ke level OFF relay saat boot dan reset. Pastikan modul relay tidak membuat pompa menyala ketika ESP32 belum selesai booting.

| Board | GPIO | Fungsi |
|---|---:|---|
| ESP32 #1 DevKit V1 30-pin | GPIO34 | Analog pH PO (ADC1) |
| ESP32 #1 DevKit V1 30-pin | GPIO35 | Analog TDS 1 (ADC1, jika output analog) |
| ESP32 #1 DevKit V1 30-pin | GPIO32 | Analog TDS 2 (ADC1, jika output analog) |
| ESP32 #1 DevKit V1 30-pin | GPIO27 | DATA AM2301 |
| ESP32 #1 DevKit V1 30-pin | GPIO33 | Pulsa YF-S201 (input digital; pull-up 3,3 V bila perlu) |
| ESP32 #1 DevKit V1 30-pin | GPIO25 | IN1 modul relay pompa Nutrisi A |
| ESP32 #1 DevKit V1 30-pin | GPIO26 | IN2 modul relay pompa Nutrisi B |
| ESP32 #1 DevKit V1 30-pin | GPIO14 | IN3 modul relay pompa pH Down (perhatikan perilaku boot GPIO14) |
| ESP32 #2 | GPIO16 | RX UART dari TX PZEM (jika tersedia pada board) |
| ESP32 #2 | GPIO17 | TX UART ke RX PZEM (jika tersedia pada board) |

Mapping ESP32 #1: GPIO34 untuk analog pH, GPIO35 untuk TDS 1, GPIO32 untuk TDS 2, GPIO27 untuk AM2301, GPIO33 untuk pulsa YF-S201, GPIO25 untuk Nutrisi A, GPIO26 untuk Nutrisi B, dan GPIO14 untuk pH Down. Tiga GPIO dosing mengendalikan tiga kanal relay yang terpisah. GPIO16/17 pada ESP32 #2 adalah rancangan UART PZEM sementara dan harus dicocokkan dengan tipe board serta label TTL unit.

# 6. Software yang digunakan

## 6.1 Pada ESP32
- Arduino IDE atau PlatformIO.
- Library MQTT: PubSubClient atau library MQTT sejenis.
- Library sensor/ADC sesuai modul pH, TDS, AM2301, dan flow sensor.
- Library PZEM V4.0 hanya digunakan pada firmware ESP32 #2.
- NTP tidak wajib untuk operasi lokal; timestamp dapat diberikan server.

Tugas firmware:
- Membaca sensor secara berkala.
- Menyaring pembacaan yang berisik.
- Mengirim JSON melalui MQTT.
- ESP32 #1 menerima perintah dosing, memeriksa interlock, memastikan seluruh relay pompa OFF saat boot/reset (dengan memperhitungkan logika active-low/active-high), membatasi durasi, membatasi frekuensi switching relay, dan mengirim status tiap kanal pompa (idle/running/done/error).
- ESP32 #2 hanya membaca PZEM dan mengirim telemetri listrik; tidak menerima perintah pompa.

## 6.2 Pada Raspberry Pi 5
Komponen software yang disarankan untuk prototipe:
1. **Mosquitto** — broker MQTT.
2. **Node-RED** — menghubungkan data sensor, aturan, alarm, dan dashboard.
3. **Node-RED Dashboard** — tampilan dashboard web.
4. **SQLite** — penyimpanan awal yang ringan; atau InfluxDB jika ingin penyimpanan time-series.
5. **Grafana (opsional)** — grafik historis lebih fleksibel.

Untuk tahap pertama, Mosquitto + Node-RED + SQLite/penyimpanan Node-RED sudah cukup. Tidak perlu memasang semua layanan sekaligus.

## 6.3 Contoh topik MQTT

```text
water/esp32_1/quality
water/esp32_1/status
water/esp32_1/flow
water/esp32_1/dosing/command
water/esp32_1/dosing/status
water/esp32_2/pzem
water/system/alarm
```

Contoh payload kualitas air:
```json
{
  "ph": 6.8,
  "tds_1_ppm": 245,
  "tds_2_ppm": 251,
  "air_temp_c": 27.4,
  "air_humidity_rh": 68.0,
  "ph_sensor_ok": true,
  "tds_1_sensor_ok": true,
  "tds_2_sensor_ok": true,
  "am2301_sensor_ok": true
}
```

Contoh payload flow dari ESP32 #1:
```json
{
  "flow_l_min": 1.25,
  "volume_l": 8.4,
  "flow_sensor_ok": true
}
```

Contoh payload PZEM:
```json
{
  "voltage_v": 220.4,
  "current_a": 0.42,
  "power_w": 82.1,
  "energy_kwh": 0.14,
  "frequency_hz": 50.0,
  "power_factor": 0.89
}
```

Contoh perintah dosing yang diterima ESP32 #1:
```json
{
  "pump_id": "nutrient_a",
  "action": "dose",
  "duration_ms": 1000,
  "request_id": "dose-0001"
}
```

Contoh status dosing yang dikirim ESP32 #1:
```json
{
  "pump_id": "nutrient_a",
  "state": "done",
  "duration_ms": 1000,
  "request_id": "dose-0001"
}
```

Gunakan ID pompa yang ditetapkan untuk tiga kanal ini: `nutrient_a`, `nutrient_b`, dan `ph_down`. Firmware hanya boleh menerima ID yang terdaftar, lalu memvalidasi durasi maksimum (dan durasi minimum yang realistis untuk relay), izin mode, status sensor, dan interlock sebelum mengaktifkan relay. Karena pompa pH Up tidak termasuk perangkat saat ini, sistem tidak dapat menaikkan pH secara otomatis ketika pH terlalu rendah; tampilkan alarm dan minta tindakan operator.

Angka payload hanya contoh format, bukan hasil pengukuran sebenarnya.

# 7. Dashboard: apa saja yang tampil?

Dashboard lokal dapat dibuka melalui browser HP/laptop yang terhubung ke jaringan yang sama dengan Raspberry Pi.

## 7.1 Halaman Overview
Kartu ringkasan:
- pH saat ini.
- TDS 1 saat ini (ppm).
- TDS 2 saat ini (ppm).
- Suhu udara (°C) dan kelembapan udara (%RH).
- Debit air (L/menit).
- Volume air terakumulasi (L).
- Tegangan AC (V).
- Arus AC (A).
- Daya aktif (W).
- Energi (kWh).
- Status ESP32 #1 dan ESP32 #2.
- Status masing-masing pompa dosing dan status keseluruhan sistem.

## 7.2 Halaman Water Quality
- Gauge/angka pH.
- Gauge/angka TDS 1 dan TDS 2 secara terpisah.
- Grafik pH, TDS 1, dan TDS 2 berdasarkan waktu.
- Kartu suhu udara dan kelembapan udara dari AM2301.
- Grafik suhu/kelembapan udara berdasarkan waktu (opsional).
- Status sensor dan catatan kalibrasi untuk masing-masing kanal TDS.
- Rentang target yang dapat diatur.
- Status: normal, rendah, tinggi, sensor error.
- Catatan kalibrasi dan tanggal kalibrasi.

## 7.3 Halaman Flow Monitoring
- Debit saat ini dalam L/menit.
- Volume total.
- Grafik debit.
- Indikator tidak ada aliran.
- Alarm bila pompa/katup aktif tetapi tidak ada aliran, jika kondisi instalasi memang mendukung aturan tersebut.

## 7.4 Halaman Electrical Monitoring
- Tegangan.
- Arus.
- Daya.
- Energi.
- Frekuensi.
- Faktor daya.
- Grafik daya dan energi.
- Status komunikasi PZEM.

## 7.5 Halaman Dosing Control
- Tiga kartu dan kontrol terpisah: Nutrisi A, Nutrisi B, dan pH Down.
- Tombol **Manual Dose** per pompa, pilihan durasi/volume yang sudah dikalibrasi, dan tombol **Stop All**.
- Status tiap pompa: OFF / RUNNING / DONE / ERROR.
- Riwayat dosing: waktu, ID pompa/cairan, durasi, estimasi volume, operator, alasan, dan hasil pembacaan setelah pencampuran.
- Sakelar mode monitoring-only/manual/semi-otomatis/otomatis.
- Batas maksimum durasi per aktivasi, volume per siklus, batas harian, jeda antar-dosing, dan batas jumlah aktivasi relay per jam.

Perintah dari dashboard diteruskan Raspberry Pi ke ESP32 #1. Untuk keselamatan, tombol manual tidak boleh mengaktifkan pompa tanpa batas waktu. ESP32 #1 harus memiliki timeout lokal sehingga relay pompa mati walaupun koneksi MQTT terputus atau Raspberry Pi restart.

## 7.6 Halaman Alarm dan Log
Contoh alarm:
- pH di bawah/di atas ambang.
- TDS 1 atau TDS 2 di luar rentang konfigurasi.
- Selisih TDS 1 dan TDS 2 melewati toleransi pembanding yang ditetapkan saat kalibrasi.
- Tidak ada data dari ESP32.
- Sensor gagal dibaca.
- Flow tidak terdeteksi.
- PZEM terputus.
- Salah satu pompa berjalan terlalu lama.
- Perintah dosing gagal atau tidak mendapat konfirmasi.
- ESP32 #1 kehilangan sensor penting atau flow tidak memenuhi interlock dosing.


## 7.7 Plant Profile Management (Manajemen Profil Tanaman)

Fitur ini menjadi pusat pengaturan kebutuhan tanaman. Nama fitur yang digunakan adalah **Plant Profile Management** (bukan pengaturan hardware). Tujuannya agar sistem dapat digunakan untuk tanaman lain di kemudian hari tanpa harus mengubah firmware ESP32 setiap kali jenis tanaman diganti.

### A. Data yang disimpan pada setiap profil

| Field | Contoh isi | Keterangan |
|---|---|---|
| `profile_id` | `pakcoy_default` | ID unik profil |
| Nama tanaman | Pakcoy | Nama yang terlihat di dashboard |
| Varietas | Pakcoy hijau | Opsional, karena varietas dapat berbeda |
| Metode tanam | DFT | NFT, DFT, atau metode lain |
| Fase pertumbuhan | Vegetatif | Semai, awal pindah tanam, vegetatif, pembesaran |
| Target pH minimum/maksimum | 5,5–6,5 | Batas kerja awal yang dapat diubah |
| Target TDS minimum/maksimum | Diisi setelah kalibrasi | Target operasional; catat skala meter dan gunakan rentang yang sama untuk evaluasi kedua kanal bila keduanya mengukur larutan yang sama |
| Kalibrasi TDS 1 | Faktor/offset TDS 1 | Disimpan terpisah per modul/probe |
| Kalibrasi TDS 2 | Faktor/offset TDS 2 | Disimpan terpisah per modul/probe |
| Lokasi TDS 1 dan TDS 2 | Titik pemasangan masing-masing | Misalnya sisi masuk/sisi kembali tandon; dokumentasikan posisi aktual |
| Waktu pencampuran | Diuji saat commissioning | Waktu tunggu sebelum pembacaan ulang |
| Status profil | Aktif/Nonaktif | Hanya profil aktif yang digunakan |
| Mode dosing | Manual/Otomatis/Nonaktif | Otomatis hanya setelah kalibrasi dan validasi |
| Catatan | Sumber nutrisi, tanggal kalibrasi | Jejak eksperimen |

**Penting mengenai TDS:** nilai ppm pada meter dapat memakai skala 500 atau 700. Karena itu, jangan menyalin angka TDS dari sumber lain sebelum mengetahui skala alat. Untuk penelitian yang lebih konsisten, EC (mS/cm) lebih baik dijadikan parameter utama jika nantinya tersedia sensor EC yang terkalibrasi. TDS yang sekarang dipakai tetap dapat dicatat, tetapi skala konversinya harus didokumentasikan.

### B. Tampilan halaman Plant Profile Management

Halaman ini sebaiknya mempunyai:

1. **Daftar profil tanaman** — nama, varietas, metode tanam, status aktif.
2. **Tambah profil** — membuat profil tanaman baru.
3. **Edit profil** — mengubah target pH/TDS dan parameter fase.
4. **Pilih profil aktif** — memilih profil yang dipakai untuk satu tandon/zona.
5. **Fase pertumbuhan** — mengganti fase tanpa membuat profil tanaman baru.
6. **Riwayat perubahan** — siapa/mekanisme yang mengubah target, kapan, dan nilai sebelum/sesudah.
7. **Validasi profil** — mencegah nilai kosong, rentang terbalik, atau setelan di luar batas aman sistem.
8. **Dosing permission** — tombol terpisah untuk mengizinkan dosing otomatis setelah pengujian.

Contoh layout:

```text
PLANT PROFILE MANAGEMENT

[ + Tambah Tanaman ]       Zona: [ Tandon A v ]

Profil aktif
+---------------------------------------------+
| Pakcoy - Pakcoy Hijau             [AKTIF]   |
| Metode: DFT                                |
| Fase: Vegetatif                            |
| Target pH: 5.5 - 6.5                       |
| Target TDS: sesuai hasil kalibrasi          |
| Mode dosing: MANUAL                        |
| [Detail] [Edit] [Ganti Fase]               |
+---------------------------------------------+

Profil lainnya
[Selada] [Bayam] [Tambah Profil]

Riwayat perubahan profil
- 20/12 09:00: target pH disimpan
- 20/12 09:15: fase diubah ke vegetatif
```

### C. Alur menambah atau mengganti tanaman

1. Pengguna membuka Plant Profile Management.
2. Pengguna memilih **Tambah Profil** atau memilih profil yang sudah tersedia.
3. Pengguna mengisi nama tanaman, varietas, metode tanam, fase, dan target yang bersumber dari referensi budidaya/label nutrisi serta hasil uji.
4. Server memvalidasi isian lalu menyimpan profil ke database.
5. Pengguna memilih profil tersebut untuk zona/tandon yang benar.
6. Sistem menampilkan target baru di dashboard.
7. Sistem masuk ke **monitoring-only/manual** terlebih dahulu. Dosing otomatis tidak langsung aktif hanya karena profil diganti.
8. Setelah larutan, volume tandon, pompa, dan dosis tervalidasi, operator dapat mengaktifkan dosing otomatis dengan batas dosis dan interlock yang telah diuji.

Jika tanaman diganti pada tandon yang sama, bersihkan atau ganti larutan sesuai prosedur budidaya, periksa kebersihan tandon dan pipa, lalu lakukan pembacaan awal dan kalibrasi sebelum mengaktifkan profil baru.

### D. Satu tandon dibanding beberapa zona

- **Satu tandon, satu jenis tanaman:** satu profil aktif untuk tandon tersebut. Ini konfigurasi paling sederhana untuk prototipe awal.
- **Satu tandon, beberapa jenis tanaman:** hanya layak jika kebutuhan larutan tanaman kompatibel. Profil tidak dapat membuat satu larutan memenuhi kebutuhan yang saling bertentangan.
- **Beberapa tandon/zona:** setiap zona mempunyai profil, sensor, volume, dan kendali dosing sendiri. Ini pilihan pengembangan multi-tanaman yang lebih tepat, tetapi membutuhkan perangkat tambahan.

Untuk tahap pertama penelitian, gunakan **satu tandon dan satu profil Pakcoy**. Jangan mengaktifkan dua profil tanaman pada satu tandon yang sama.


# 8. Logika dosing yang aman

Jangan langsung membuat aturan “pH rendah = pompa menyala terus”. Dosing harus berdasarkan jenis cairan, konsentrasi, volume tangki, dan hasil uji.

**Batas aktuator saat ini:** hanya tersedia Nutrisi A, Nutrisi B, dan pH Down. Jika pH terlalu rendah, jangan menjalankan pompa pH Down; sistem harus memberi alarm karena belum ada pompa pH Up.

Rancangan logika prototipe:

```text
ESP32 #1 membaca pH, TDS 1, TDS 2, AM2301, dan flow
        |
Periksa validitas sensor dan kesegaran data
        |
Apakah mode dosing diizinkan?
   | Tidak -> monitoring dan alarm saja
   | Ya
        |
Tentukan jenis koreksi dari aturan tervalidasi
(Nutrisi A, Nutrisi B, atau pH Down; jangan aktifkan pompa yang salah)
        |
Periksa interlock: flow memadai, tidak ada pompa aktif,
jeda dosing selesai, batas volume/durasi harian aman,
batas aktivasi relay per jam aman,
tangki dan sensor dalam kondisi valid
        |
Raspberry Pi mengirim permintaan ke ESP32 #1
        |
ESP32 #1 memvalidasi ulang dan mengaktifkan relay terkait
        |
Relay dilepas (pompa berhenti) oleh timer lokal / STOP / fault
        |
Tunggu pencampuran -> baca ulang pH/TDS -> simpan log
```

Ketentuan minimum:
- Mulai dari mode manual dan air uji, bukan cairan kimia berbahaya.
- Gunakan dosis kecil dan terukur.
- Jangan melakukan dosing berulang sebelum air tercampur dan sensor stabil.
- Batasi durasi tiap aktivasi dan jumlah aktivasi per jam/hari (juga untuk menjaga umur kontak relay).
- Sediakan tombol stop fisik atau pemutus daya pompa.
- Jika sensor error atau data kedaluwarsa, dosing otomatis harus dinonaktifkan.
- Jika flow tidak ada ketika sirkulasi diwajibkan, ESP32 #1 menolak dosing.
- Saat koneksi MQTT/server terputus, pompa yang sedang berjalan tetap berhenti sesuai timeout lokal; jangan menunggu perintah STOP dari server.
- Pompa cairan berbeda harus menggunakan selang dan kanal relay terpisah.
- Dosing otomatis baru boleh dipakai setelah kalibrasi dan uji hubungan dosis terhadap perubahan pH.

# 9. Tahapan pengerjaan dari nol sampai alat jadi

## Tahap 1 — Inventarisasi dan identifikasi
1. Catat tipe ESP32 #1 (sudah diketahui: DevKit V1 30-pin) dan pastikan tipe ESP32 #2 untuk UART PZEM.
2. Foto jelas kedua sisi modul pH.
3. Foto jelas konektor/pin TDS Meter V1.0.
4. Foto terminal PZEM dan label versinya.
5. Pastikan kabel YF-S201 dan pompa sesuai spesifikasi.
6. Foto modul relay dan catat tegangan coil, logika trigger (active-low/high), dan keberadaan jumper JD-VCC.
7. Tentukan catu daya yang akan digunakan.

**Output:** daftar komponen final dan pinout yang sudah terverifikasi.

## Tahap 2 — Uji setiap sensor secara terpisah
1. Uji modul pH tanpa menghubungkan ke sistem lain.
2. Ukur tegangan PO terhadap GND.
3. Uji TDS sesuai antarmuka modul.
4. Uji flow sensor dengan air mengalir dan hitung pulsa.
5. Uji PZEM pada instalasi AC yang aman oleh teknisi kompeten.
6. Catat hasil dan kondisi pengujian.

**Output:** setiap sensor dapat dibaca secara mandiri.

## Tahap 3 — Uji kendali pompa
1. Uji modul relay tanpa pompa terlebih dahulu (pakai LED/multimeter pada kontak) untuk memastikan logika active-low/high benar.
2. Gunakan catu 6 V terpisah.
3. Hubungkan pompa melalui kontak relay (COM–NO) dengan dioda flyback.
4. Uji ON/OFF dengan durasi singkat.
5. Ukur arus saat start dan saat berjalan; pastikan di bawah rating kontak relay.
6. Pastikan relay tidak menyala dan pompa mati saat ESP32 restart (termasuk GPIO14 saat boot).
7. Uji timeout jika perintah STOP tidak datang.

**Output:** pompa dapat dikendalikan secara aman.

## Tahap 4 — Firmware ESP32
- ESP32 #1: baca pH, TDS 1, TDS 2, AM2301, dan flow; kendalikan semua pompa dosing melalui modul relay; terima perintah dosing; kirim MQTT.
- ESP32 #2: baca PZEM saja dan kirim telemetri listrik melalui MQTT.
- Tambahkan status online/offline dan watchdog.
- Uji setiap node tanpa dashboard terlebih dahulu.

**Output:** kedua ESP32 mengirim telemetri ke broker; hanya ESP32 #1 menerima perintah dosing. ESP32 #2 hanya mengirim data PZEM dan status komunikasinya.

## Tahap 5 — Server Raspberry Pi 5
1. Instal Raspberry Pi OS.
2. Hubungkan Pi ke jaringan lokal.
3. Instal Mosquitto.
4. Instal Node-RED.
5. Buat flow penerima data MQTT.
6. Simpan data ke database.
7. Buat endpoint/dashboard.
8. Atur agar layanan berjalan otomatis saat boot.

**Output:** Raspberry Pi menerima dan menyimpan data tanpa cloud.

## Tahap 6 — Dashboard
Buat halaman Overview, Water Quality, Flow, Electrical, Dosing, dan Alarm/Log. Pastikan satuan dan status sensor jelas.

**Output:** dashboard dapat dibuka dari HP/laptop melalui jaringan lokal.

## Tahap 7 — Integrasi dan pengujian
- Uji pH, TDS 1, dan TDS 2 saat sampel diganti; uji AM2301 dengan perubahan kondisi udara atau alat pembanding.
- Uji flow berubah ketika laju air berubah.
- Uji data PZEM dibandingkan alat ukur referensi.
- Uji tombol manual dosing.
- Uji timeout dan koneksi terputus.
- Uji alarm sensor tidak terhubung.
- Uji server restart dan ESP32 reconnect.

**Output:** sistem end-to-end bekerja.

## Tahap 8 — Kalibrasi dan validasi
- Kalibrasi pH menggunakan buffer standar.
- Kalibrasi TDS menggunakan larutan standar.
- Kalibrasi flow menggunakan pengukuran volume dan waktu.
- Bandingkan PZEM dengan meter referensi.
- Uji debit pompa peristaltik dengan menimbang/mengukur volume cairan yang keluar selama durasi tertentu (sudah termasuk delay respons relay).

**Output:** faktor kalibrasi terdokumentasi dan nilai dashboard dapat dipertanggungjawabkan.

# 10. Simulasi sebelum merakit

## 10.1 Wokwi
Gunakan Wokwi untuk menguji:
- Logika ESP32.
- Pembacaan ADC tiruan untuk pH/TDS.
- Perhitungan pulsa flow sensor menggunakan input digital/pulse generator yang disimulasikan.
- Logika timeout tiga pompa menggunakan tiga LED (atau komponen relay Wokwi jika tersedia) sebagai pengganti relay: GPIO25 = Nutrisi A, GPIO26 = Nutrisi B, GPIO14 = pH Down. Pastikan logika active-low/high di simulasi sama dengan modul relay asli.
- Koneksi MQTT jika konfigurasi simulasi mendukung broker yang dapat dijangkau.

Tidak semua modul fisik (khususnya PZEM, papan pH tertentu, dan TDS Meter V1.0) tersedia sebagai komponen Wokwi yang identik. Karena itu, simulasi Wokwi hanya menguji **logika dan alur data**, bukan membuktikan akurasi sensor fisik.

## 10.2 Simulasi data dashboard
Sebelum sensor asli terpasang, Node-RED dapat menerima payload uji yang dikirim berkala. Contoh data:
- pH: 7,0 lalu 6,2.
- TDS 1: 180 ppm; TDS 2: 185 ppm lalu berubah menjadi 260 ppm pada simulasi kanal yang diuji.
- Flow: 0 lalu 1,2 L/menit.
- PZEM: 220 V dan 80 W.
- Tiga pompa dosing ESP32 #1 diuji terpisah: Nutrisi A (GPIO25), Nutrisi B (GPIO26), dan pH Down (GPIO14), masing-masing OFF lalu RUNNING sesuai durasi uji lalu DONE. ESP32 #2 tetap hanya mengirim data PZEM.

Data ini adalah **data dummy** untuk menguji tampilan. Dashboard harus menandainya sebagai SIMULASI agar tidak tertukar dengan data sensor asli.

## 10.3 Simulasi skenario lengkap
1. Jalankan broker MQTT di Raspberry Pi.
2. Jalankan Node-RED.
3. Kirim data dummy dari ESP32/simulator.
4. Pastikan kartu dashboard berubah.
5. Ubah nilai pH dummy melewati ambang.
6. Pastikan alarm muncul.
7. Aktifkan mode simulasi dosing.
8. Server mengirim perintah dosing ke ESP32 #1.
9. LED simulasi menyala selama durasi perintah.
10. ESP32 mengirim status DONE.
11. Dashboard menambahkan catatan ke riwayat.

Setelah alur dummy berhasil, ganti sumber data satu per satu dengan sensor fisik.

# 11. Format data dan penyimpanan

Contoh struktur data yang dapat disimpan:

| Kolom | Contoh | Satuan |
|---|---:|---|
| timestamp | 2026-12-20 10:00:00 | waktu |
| ph | 6,8 | pH |
| tds_1 | 245 | ppm |
| tds_2 | 251 | ppm |
| air_temp | 27,4 | °C |
| air_humidity | 68,0 | %RH |
| flow | 1,25 | L/menit |
| flow_volume | 8,4 | L |
| dosing_pump_id | nutrient_a / nutrient_b / ph_down | ID pompa |
| dosing_duration | 1,0 | detik |
| dosing_volume | hasil kalibrasi | mL |
| dosing_state | OFF | status |
| volume | 8,4 | L |
| voltage | 220,4 | V |
| current | 0,42 | A |
| power | 82,1 | W |
| energy | 0,14 | kWh |
| frequency | 50,0 | Hz |
| power_factor | 0,89 | rasio |
| pump_state | OFF | status |

Pisahkan tabel/collection untuk:
- data sensor berkala,
- log dosing,
- alarm,
- status perangkat,
- konfigurasi ambang dan kalibrasi.

# 12. Checklist sebelum dinyalakan

- [ ] Tipe board ESP32 #1 sudah dipastikan (DevKit V1 30-pin); tipe ESP32 #2 sudah dicatat untuk memastikan UART PZEM.
- [ ] Tegangan catu modul pH sudah dipastikan.
- [ ] Tegangan output PO pH sudah diukur dan aman untuk ADC.
- [ ] Pin konektor TDS 1 dan TDS 2 sudah diverifikasi dari tulisan PCB/datasheet masing-masing.
- [ ] Keluaran analog TDS 1 dan TDS 2 sudah diukur dan aman untuk ADC ESP32.
- [ ] AM2301 terdeteksi dan pembacaan suhu/kelembapannya masuk akal.
- [ ] Tipe antarmuka PZEM dan pin TTL sudah dipastikan.
- [ ] Instalasi AC PZEM aman, tertutup, dan diperiksa teknisi kompeten.
- [ ] Output flow sensor aman untuk GPIO 3,3 V.
- [ ] Pompa memakai catu 6 V terpisah.
- [ ] Pompa dikendalikan modul relay (kontak COM–NO), bukan GPIO langsung.
- [ ] Logika trigger relay (active-low/high) sudah dipastikan dan diset benar di firmware.
- [ ] Modul relay bisa dipicu level 3,3 V ESP32 dan rating kontak DC di atas arus pompa.
- [ ] Coil relay mendapat catu 5 V yang cukup (bukan dari pin 3V3 ESP32).
- [ ] Relay tidak menyala dan pompa tidak berputar saat ESP32 boot/reset (termasuk GPIO14).
- [ ] Diode flyback/proteksi motor terpasang paralel pada tiap pompa.
- [ ] Setiap pompa memiliki kanal relay tersendiri, catu sesuai, dan timeout lokal di ESP32 #1.
- [ ] Perintah dosing diarahkan ke ESP32 #1 dan diuji saat MQTT terputus.
- [ ] ESP32 #2 hanya membaca PZEM dan tidak memiliki kendali pompa.
- [ ] Semua GND sinyal DC yang perlu sudah tersambung bersama (GND sisi sinyal relay dengan ESP32).
- [ ] Kabel AC dipisahkan dari kabel sinyal.
- [ ] Mode dosing otomatis masih OFF saat commissioning.
- [ ] Dashboard membedakan data dummy dan data asli.

# 13. Hal yang masih harus dipastikan agar wiring final tidak salah

Berdasarkan foto dan keterangan yang ada, hal berikut belum dapat dipastikan dengan aman:

1. **ESP32 #1:** sudah dikonfirmasi ESP32 DevKit V1 30-pin. **Tipe ESP32 #2** masih perlu dikonfirmasi untuk memastikan pin UART PZEM. Flow dan pompa sudah dialokasikan pada ESP32 #1.
2. **Pin TDS 1 dan TDS 2:** kedua modul memiliki probe sendiri, tetapi label pin/jenis antarmuka masing-masing masih harus diverifikasi melalui foto sisi konektor dan sisi komponen.
3. **Tegangan dan susunan pin modul pH.** Enam pin disebut TO, DO, PO, G, G, V+, tetapi tegangan catu dan level PO perlu diukur.
4. **PZEM V4.0.** Perlu foto terminal sisi AC, CT, dan konektor TTL agar pemetaan kabel sesuai varian.
5. **Catu daya sistem.** Tegangan dan kapasitas adaptor untuk ESP32, Raspberry Pi 5, sensor, coil relay, serta pompa perlu ditetapkan.
6. **Jenis cairan dosing dan volume tangki.** Ini wajib diketahui sebelum menentukan dosis, durasi pompa, dan aturan otomatis.
7. **Modul relay.** Perlu dipastikan jumlah kanal, tegangan coil, logika trigger (active-low/high), keberadaan optocoupler/jumper JD-VCC, serta rating kontak DC. Foto modul (sisi komponen dan tulisan pin) akan membantu verifikasi.

Jangan menganggap rancangan pin sementara pada dokumen ini sebagai instruksi final untuk menyambungkan semua kabel. Khusus TDS, PZEM, dan modul relay, verifikasi pinout dan spesifikasi dulu.

# 14. Rencana pengembangan bertahap

**Versi 1 — Monitoring**
- ESP32 #1 membaca pH, TDS 1, TDS 2, AM2301, dan flow.
- ESP32 #2 membaca PZEM.
- Data tampil di dashboard lokal dan tersimpan di database.
- Seluruh pompa dosing masih OFF.

**Versi 2 — Manual dosing**
- ESP32 #1 mengendalikan pompa melalui kanal relay terpisah.
- Tombol manual per pompa pada dashboard.
- Durasi/volume dibatasi, ada Stop All, timeout lokal, dan log.

**Versi 3 — Semi-otomatis**
- Sistem memberi rekomendasi dosing berdasarkan aturan teruji.
- Operator menyetujui perintah dari dashboard.
- Hasil setelah dosing direkam.

**Versi 4 — Otomatis tervalidasi**
- Aturan otomatis hanya aktif setelah kalibrasi dan uji dosis.
- Ada interlock, batas harian, jeda pencampuran, alarm, dan fail-safe.
- Semua tindakan tercatat.

---

## Kesimpulan

Alat ini bekerja sebagai satu sistem terintegrasi: **ESP32 #1 menangani seluruh sensor kualitas air (pH, TDS 1, TDS 2, AM2301), flow sensor, dan kendali pompa dosing melalui modul relay; ESP32 #2 khusus monitoring listrik melalui PZEM; Raspberry Pi 5 menjadi server lokal, database, pusat dashboard, alarm, dan pengelolaan profil tanaman.**

Alur sederhananya:

```text
SENSOR -> ESP32 -> MQTT -> RASPBERRY PI 5 -> DATABASE -> DASHBOARD
                                  |
                                  +---- perintah dosing ----> ESP32 #1 -> MODUL RELAY -> POMPA
```

Mulai dari monitoring terlebih dahulu. Setelah pembacaan sensor stabil dan terkalibrasi, lanjutkan ke kendali pompa manual, kemudian semi-otomatis, dan terakhir otomatis. Ini membuat proses pengembangan lebih mudah diuji dan mengurangi risiko salah dosing atau kerusakan komponen.


# 15. Studi kasus pengujian pertama: budidaya pakcoy hidroponik

## 15.1 Tujuan studi kasus

Pengujian pertama menggunakan **pakcoy (Brassica rapa subsp. chinensis)** sebagai tanaman uji. Pakcoy dipilih karena mudah diperoleh, relatif cepat tumbuh, cocok untuk sistem hidroponik skala kecil, dan memungkinkan pengamatan perubahan kualitas larutan nutrisi selama satu siklus budidaya.

Studi kasus ini menguji kemampuan sistem untuk:
- membaca pH, TDS 1, dan TDS 2 secara berkala;
- merekam suhu dan kelembapan udara dari AM2301;
- memantau sirkulasi air melalui flow sensor yang terhubung ke ESP32 #1;
- mencatat pemakaian listrik pada perangkat AC yang memang dipasangkan ke PZEM;
- menampilkan data dan alarm di dashboard lokal Raspberry Pi 5;
- mencatat aktivitas dosing, mula-mula secara manual/terkontrol, kemudian otomatis setelah kalibrasi;
- menyimpan data untuk dibandingkan dengan pengamatan pertumbuhan tanaman.

**Batas klaim:** alat ini mengukur parameter yang memang didukung sensornya. TDS tidak mengidentifikasi komposisi unsur hara, dan PZEM tidak mengukur kualitas air. Jika suhu air, suhu udara, kelembapan, atau intensitas cahaya ingin dianalisis, tambahkan sensor yang sesuai.

## 15.2 Rancangan fisik percobaan

Mulai dengan satu tandon nutrisi dan satu zona tanaman.

| Item | Rancangan awal |
|---|---|
| Tanaman | Pakcoy, satu varietas untuk satu percobaan |
| Jumlah tanaman | 6–12 lubang tanam untuk prototipe kecil |
| Tandon | 10–20 liter, tertutup dari cahaya langsung |
| Metode | DFT skala kecil atau NFT dengan aliran stabil |
| Pompa sirkulasi | Pompa sesuai debit dan tinggi angkat instalasi |
| Sensor pH | Elektroda E201-C BNC + modul pengondisi sinyal |
| Sensor TDS | 2 × TDS Meter V1.0, masing-masing dengan probe sendiri |
| Sensor udara | AM2301 untuk suhu dan kelembapan udara |
| Flow sensor | YF-S201 pada jalur yang sesuai |
| Pompa dosing | Peristaltik 6 V untuk cairan dosis yang kompatibel, dikendalikan modul relay |
| Server | Raspberry Pi 5, berjalan lokal |
| Kontrol | ESP32 #1 untuk sensor air, flow, dan relay pompa dosing; ESP32 #2 khusus PZEM |

Jaga tandon tetap tertutup tetapi mudah diakses untuk pengambilan sampel dan perawatan. Pasang sensor pada titik yang representatif, tidak tepat di keluaran pompa dosing. Pastikan larutan tercampur sebelum pembacaan digunakan untuk keputusan dosing.

## 15.3 Profil awal Pakcoy

Buat satu profil bernama `Pakcoy - Percobaan 01`.

| Parameter profil | Setelan awal |
|---|---|
| Tanaman | Pakcoy |
| Varietas | Catat varietas benih yang benar-benar digunakan |
| Metode | DFT/NFT (pilih salah satu dan jangan berubah selama percobaan) |
| pH target | 5,5–6,5 sebagai rentang awal |
| TDS 1 dan TDS 2 | Tentukan berdasarkan AB Mix, fase tanaman, skala masing-masing meter, dan hasil kalibrasi |
| Fase | Semai / adaptasi / vegetatif / pembesaran |
| Mode awal | Monitoring-only dan dosing manual |
| Zona | Tandon A |
| Status | Aktif |

Untuk studi pakcoy, dua sensor TDS dipasang sebagai dua kanal pembanding. Jika keduanya berada dalam satu tandon, tempatkan pada posisi yang representatif dan tidak tepat di dekat titik masuk nutrisi; jika mengukur dua titik berbeda, dokumentasikan lokasi setiap probe. Dua pembacaan tidak otomatis berarti dua nilai target yang berbeda. Kalibrasikan masing-masing probe dan jangan merata-ratakan nilainya sebelum selisih antarsensor diketahui.

Rentang pH 5,5–6,5 adalah titik awal umum untuk banyak sayuran daun hidroponik, bukan jaminan optimum untuk semua varietas dan kondisi. Untuk TDS, jangan menetapkan satu angka mutlak sebelum mengonfirmasi apakah meter menggunakan skala 500 atau 700, membaca label AB Mix, dan melakukan pengukuran pembanding. Catat nilai aktual dan keputusan operator pada log.

Contoh tahapan pencatatan fase (sesuaikan dengan varietas dan kondisi aktual):

| Fase | Perkiraan waktu | Yang dilakukan |
|---|---|---|
| Semai | Hari 0–7/10 | Semai benih; catat tanggal dan jumlah benih tumbuh |
| Adaptasi/pindah tanam | Setelah bibit siap | Pindahkan bibit; pantau respons tanaman |
| Vegetatif | Setelah adaptasi | Pantau daun, akar, pH, TDS, dan aliran |
| Pembesaran/panen | Menjelang panen | Catat bobot segar, kondisi daun, dan tanggal panen |

Hari fase bukan aturan kaku. Pindah fase berdasarkan kondisi tanaman dan catatan budidaya, bukan tanggal semata.

## 15.4 Prosedur pengujian dari awal sampai akhir

### Tahap A — Persiapan dan baseline

1. Catat varietas benih, tanggal semai, jumlah benih, dan sumber AB Mix.
2. Cuci tandon, pipa, net pot, dan perlengkapan sesuai prosedur yang aman untuk budidaya.
3. Isi tandon dengan volume air terukur, misalnya 10 liter. Catat volume sebenarnya.
4. Kalibrasi sensor pH menggunakan larutan buffer yang sesuai (umumnya pH 4,00 dan 7,00; ikuti petunjuk modul).
5. Kalibrasi/periksa TDS 1 dan TDS 2 secara terpisah menggunakan larutan standar yang sesuai; simpan hasil kalibrasi masing-masing.
6. Periksa AM2301 dan bandingkan suhu/kelembapan dengan alat pembanding jika tersedia.
7. Pastikan flow sensor menunjukkan pulsa saat air mengalir dan nol/tidak ada aliran saat aliran berhenti.
8. Jalankan sistem tanpa dosing dan simpan data baseline.
9. Pastikan nilai di dashboard sesuai dengan pembacaan alat pembanding dalam toleransi yang ditetapkan.

### Tahap B — Menyiapkan larutan nutrisi

1. Ikuti petunjuk produsen AB Mix untuk jenis tanaman dan fase bibit yang digunakan.
2. Tambahkan komponen nutrisi sesuai urutan dan takaran label; jangan mencampur konsentrat A dan B secara langsung.
3. Aduk/sirkulasikan larutan hingga homogen.
4. Tunggu sampai pembacaan stabil, kemudian catat pH, TDS, suhu (jika ada), volume, dan waktu.
5. Jangan menjalankan dosing otomatis pada tahap ini. Gunakan pengukuran dan penyesuaian manual sesuai panduan nutrisi.

### Tahap C — Penanaman dan pemantauan

1. Semai benih pakcoy pada media semai yang sesuai.
2. Catat tanggal semai dan jumlah bibit yang tumbuh.
3. Pindahkan bibit yang sehat ketika sudah siap menurut panduan varietas/media.
4. Jalankan pompa sirkulasi sesuai rancangan instalasi.
5. Rekam pH, TDS 1, TDS 2, suhu/kelembapan udara, status aliran, dan data listrik PZEM pada interval tetap, misalnya setiap 1 menit untuk telemetri dan ringkasan per 15 menit.
6. Catat pengamatan tanaman setiap hari: jumlah daun, tinggi tanaman, warna daun, kondisi akar, dan gejala yang terlihat.
7. Catat setiap penambahan air/nutrisi, penggantian larutan, pembersihan, atau gangguan pompa.

### Tahap D — Uji dosing secara bertahap

1. Ukur debit aktual pompa peristaltik dengan menampung cairan selama durasi tertentu melalui relay yang sama dengan yang dipakai sistem. Ulangi minimal tiga kali.
2. Hitung rata-rata mL/detik atau mL/menit dan variasinya.
3. Uji pompa dengan air bersih terlebih dahulu, bukan langsung dengan cairan koreksi.
4. Verifikasi bahwa perintah dosis memiliki batas durasi, batas volume per siklus, jeda pencampuran, batas aktivasi relay per jam, dan tombol berhenti darurat.
5. Untuk percobaan awal, operator menyetujui setiap dosis (manual-confirmation).
6. Setelah hasil kalibrasi dan prosedur keselamatan tervalidasi, uji mode otomatis pada larutan uji terpisah terlebih dahulu.
7. Jangan menambahkan nutrisi AB Mix pekat langsung ke area probe. Pastikan cairan tercampur sebelum pembacaan ulang.
8. Simpan nilai sebelum dosing, jenis cairan, volume/durasi, operator, waktu, dan nilai sesudah pencampuran.

Pompa peristaltik yang tercantum pada inventaris memiliki spesifikasi listing 4–6 VDC, rekomendasi 6 V, sekitar 300 mA, dan 20–60 mL/menit. Pada konfigurasi sekarang ada tiga pompa: Nutrisi A, Nutrisi B, dan pH Down. Masing-masing memerlukan kanal relay dan jalur cairan tersendiri. Angka debit listing hanya perkiraan; debit nyata setiap pompa wajib diukur menggunakan selang, cairan, dan tegangan yang benar-benar dipakai.

### Tahap E — Evaluasi akhir

Pada akhir siklus, kumpulkan:
- persentase waktu pH berada dalam rentang target;
- tren TDS 1 dan TDS 2, selisih antarkanal, serta catatan penyesuaian nutrisi;
- jumlah kejadian aliran berhenti/di luar batas;
- jumlah aktivitas dosing dan total volume cairan yang diberikan;
- waktu sistem tidak aktif atau kehilangan koneksi;
- jumlah daun, tinggi tanaman, bobot segar saat panen, dan kondisi visual;
- perbandingan antara data dashboard dan alat ukur pembanding.

Jangan menyimpulkan bahwa dosing meningkatkan hasil tanaman hanya dari satu tanaman atau satu siklus. Untuk klaim penelitian, lakukan ulangan dan kelompok pembanding dengan prosedur yang konsisten.

## 15.5 Simulasi skenario yang akan muncul di dashboard

**Skenario 1 — Kondisi normal**
- Profil aktif: Pakcoy - Percobaan 01.
- pH terbaca di dalam rentang profil.
- TDS 1 dan TDS 2 berada pada rentang hasil kalibrasi untuk fase saat ini; selisih antarkanal masih dalam toleransi pembanding.
- Flow sensor mendeteksi aliran.
- Dashboard menampilkan status normal dan menyimpan data.

**Skenario 2 — pH di luar rentang**
- Sensor membaca pH di bawah batas profil.
- Dashboard membuat alarm “pH di bawah target”.
- Sistem tidak langsung menyalakan pompa secara membabi buta.
- Operator memeriksa kalibrasi, sampel, dan larutan; lalu melakukan koreksi terukur.
- Setelah pencampuran, sensor membaca ulang dan log menyimpan nilai sebelum/sesudah.

**Skenario 3 — TDS rendah**
- Dashboard memberi peringatan TDS di bawah target fase Pakcoy.
- Operator memeriksa volume tandon, skala TDS, kalibrasi, dan instruksi AB Mix.
- Dosis ditentukan dari prosedur yang telah diuji, bukan hanya dari selisih angka sensor.
- Setelah penambahan dan pencampuran, TDS diukur kembali.

**Skenario 4 — Aliran berhenti**
- Flow sensor tidak mengirim pulsa selama periode yang ditetapkan ketika pompa sirkulasi seharusnya aktif.
- Dashboard memberi alarm “Tidak ada aliran”.
- Sistem dapat menonaktifkan dosing untuk mencegah penambahan cairan ke sistem yang tidak bersirkulasi.
- Operator memeriksa pompa, selang, filter, dan sensor.

**Skenario 5 — Ganti fase tanaman**
- Operator mengubah fase Pakcoy dari adaptasi ke vegetatif.
- Server memuat target fase baru yang telah dikonfigurasi.
- Perubahan disimpan di riwayat profil.
- Sistem tetap monitoring-only sampai operator mengonfirmasi bahwa larutan dan setelan fase baru sudah benar.

## 15.6 Kolom data penelitian yang wajib disimpan

| Kolom | Contoh |
|---|---|
| timestamp | 2026-12-20 08:00:00 |
| zone_id | tank_A |
| profile_id | pakcoy_default |
| plant_stage | vegetative |
| pH | 6,1 |
| TDS_1_ppm | hasil sensor TDS 1 |
| TDS_2_ppm | hasil sensor TDS 2 |
| TDS_1_scale | 500 atau 700 |
| TDS_2_scale | 500 atau 700 |
| air_temp_c | hasil AM2301 |
| air_humidity_rh | hasil AM2301 |
| flow_l_min | hasil kalibrasi sensor |
| pump_status | ON/OFF |
| dosing_status | idle/manual/automatic |
| dosing_liquid | AB Mix A/B atau pH adjuster |
| dosing_duration_s | durasi aktual |
| dosing_volume_ml | hasil kalibrasi pompa |
| operator_note | catatan pengamatan |
| device_status | online/offline |

Data contoh pada tabel skenario hanya ilustrasi alur, bukan hasil pengukuran penelitian.

## 15.7 Kriteria keberhasilan pengujian pertama

Pengujian awal dinyatakan berhasil secara teknis jika:
1. Semua sensor yang digunakan dapat dibaca dan dikalibrasi.
2. Data dari dua ESP32 masuk ke Raspberry Pi 5 melalui jaringan lokal.
3. Dashboard menampilkan data aktual dan timestamp.
4. Data historis tersimpan dan dapat ditampilkan sebagai grafik.
5. Plant Profile Management dapat membuat, mengedit, memilih, dan menyimpan profil Pakcoy.
6. Pergantian fase memperbarui target monitoring dan tercatat di log.
7. Dosing hanya berjalan saat diizinkan dan semua interlock terpenuhi.
8. Alarm aliran berhenti dan sensor offline dapat diuji.
9. Hasil pengukuran sensor dibandingkan dengan alat pembanding.
10. Catatan pertumbuhan pakcoy dapat diekspor untuk analisis.
