# Panduan Membuat Sistem Monitoring Kualitas Air & Dosing Otomatis (Dari Nol Sampai Jadi)

**Arsitektur:** 2 × ESP32 + Raspberry Pi 5 (server lokal, tanpa cloud)

> **Cara membaca dokumen ini**
> - **Bagian A** – gambaran: alat ini apa, pembagian tugas, daftar komponen, peta jalan.
> - **Bagian B** – **tahapan kerja 0 → 15**. Ikuti berurutan. Tiap tahap punya tujuan, langkah, dan "lulus jika".
> - **Bagian C** – referensi (ringkasan pin, MQTT, database, alarm, troubleshooting).
>
> **Tanda PERLU VERIFIKASI** = hal yang belum bisa dipastikan dari foto/listing. Jangan menebak. Cek langsung di modul asli (Tahap 1).
>
> **Aturan emas:** jangan menyalakan seluruh rangkaian sekaligus. Bangun dan uji **satu bagian per satu waktu**.

---

# BAGIAN A — GAMBARAN SISTEM

## A1. Alat ini untuk apa?

Sistem untuk **memantau kualitas air, aliran air, dan konsumsi listrik**, serta **memberi cairan dosis secara terkontrol** (Nutrisi A, Nutrisi B, pH Down). Semua data masuk ke **Raspberry Pi 5** yang menjadi server lokal dan menampilkan dashboard lewat Wi-Fi/LAN. Fungsi utama tidak butuh internet.

Yang diukur:
- **pH** (1 sensor) dan **TDS** (2 sensor, masing-masing punya probe sendiri).
- **Suhu & kelembapan udara** (AM2301). Ini sensor udara, bukan suhu air.
- **Aliran air** (flow sensor YF-S201).
- **Listrik AC**: tegangan, arus, daya, energi, frekuensi, faktor daya (PZEM-004T).

Yang dikendalikan:
- **3 pompa peristaltik dosing** lewat **modul relay**: Nutrisi A, Nutrisi B, pH Down.

**Batasan yang harus diingat**
- pH ≠ TDS. pH = asam/basa, TDS = perkiraan zat terlarut (tidak tahu jenis zatnya).
- Alat ini **bukan** penentu keamanan air minum.
- **Belum ada pompa pH Up.** Kalau pH terlalu rendah, sistem hanya memberi **alarm** dan operator yang bertindak.
- PZEM mengukur listrik **AC**, bukan tegangan DC pompa dosing.

## A2. Pembagian tugas

| Perangkat | Peran | Tugas |
|---|---|---|
| **ESP32 #1** (DevKit V1 30-pin) | Water Quality, Flow & Dosing Controller | Baca pH, TDS 1, TDS 2, AM2301, flow YF-S201. Kendalikan 3 relay pompa. Terima perintah dosing. Punya timeout, interlock, dan fail-safe lokal. |
| **ESP32 #2** (tipe perlu dikonfirmasi) | Electrical Monitoring Node | **Hanya** baca PZEM-004T lewat UART dan kirim data listrik. Tidak mengendalikan pompa. |
| **Raspberry Pi 5** | Server lokal | Mosquitto (MQTT), Node-RED, database, dashboard, alarm, Plant Profile, log dosing. |

Kalau ESP32 #2 atau PZEM mati, monitoring air dan kontrol lokal ESP32 #1 tetap jalan.

## A3. Diagram arsitektur

```text
 PROBE pH     PROBE TDS 1    PROBE TDS 2     AM2301      YF-S201
    |             |              |             |            |
 Modul pH    Modul TDS #1   Modul TDS #2     Sensor     Flow sensor
    |             |              |             |            |
    +-------------+--------------+-------------+------------+
                               |
                               v
                  +--------------------------+
                  |         ESP32 #1         |
                  | pH, TDS1, TDS2, AM2301,  |
                  | Flow, 3 output relay     |
                  +--------------------------+
                        |  Wi-Fi / MQTT   ^
                        v                 | perintah dosing
   +--------------------------------------------------------+
   |                   RASPBERRY PI 5                       |
   | Mosquitto | Node-RED | Database | Dashboard | Alarm    |
   | Plant Profile | Log dosing                             |
   +--------------------------------------------------------+
                        ^  Wi-Fi / MQTT
                        |
                  +--------------------------+
                  |         ESP32 #2         |
                  |  PZEM-004T V4.0 saja     |
                  +--------------------------+

 Jalur pompa (di ESP32 #1):
 GPIO25 -> Relay CH1 -> Pompa Nutrisi A
 GPIO26 -> Relay CH2 -> Pompa Nutrisi B
 GPIO14 -> Relay CH3 -> Pompa pH Down
```

Alur data singkat:

```text
SENSOR -> ESP32 -> MQTT -> RASPBERRY PI 5 -> DATABASE -> DASHBOARD
                                |
                                +-- perintah dosing --> ESP32 #1 -> RELAY -> POMPA
```

## A4. Daftar komponen

| No. | Komponen | Fungsi | Catatan |
|---|---|---|---|
| 1 | ESP32 #1 (DevKit V1 30-pin) | Kontroler air, flow, dosing | Sudah dikonfirmasi |
| 2 | ESP32 #2 | Node PZEM | Tipe board perlu dikonfirmasi (pin UART) |
| 3 | Raspberry Pi 5 | Server lokal | + microSD/SSD, catu resmi, jaringan |
| 4 | Elektroda pH E201-C BNC | Sensor pH | Probe saja, wajib pakai modul pengondisi sinyal |
| 5 | Modul PH-Sensor (6 pin: TO, DO, PO, G, G, V+) | Olah sinyal pH | Cek tegangan catu dan level PO |
| 6 | 2 × TDS Meter V1.0 + 2 probe | TDS kanal 1 & 2 | Satu probe = satu modul. Antarmuka dan pin perlu diverifikasi |
| 7 | AM2301 / DHT21 | Suhu & kelembapan udara | Bukan suhu air (butuh DS18B20 kalau mau suhu air) |
| 8 | PZEM-004T V4.0 + CT | Ukur listrik AC | UART TTL 9600 bps, 80–260 VAC, hingga 100 A |
| 9 | Flow sensor YF-S201 | Pulsa aliran | 3,5–24 VDC, 1–30 L/menit |
| 10 | 3 × pompa peristaltik DC | Nutrisi A, Nutrisi B, pH Down | 4–6 VDC (rek. 6 V), ±300 mA, 20–60 mL/menit (nominal) |
| 11 | Modul relay 3 kanal (atau 3 modul 1-kanal / 1 modul 4-kanal) | Sakelar pompa | Optocoupler, bisa dipicu 3,3 V, kontak DC ≥ 6 V / 1 A, pakai kontak **NO** |
| 12 | Catu daya 6 V DC | Menyuplai pompa | Stabil, kuat untuk arus start 3 pompa |
| 13 | Catu 5 V / 3,3 V | ESP32, sensor, coil relay | Coil relay jangan dari pin ESP32 |
| 14 | 3 × dioda flyback (1N4007 / 1N5819) | Redam lonjakan balik motor | Paralel di tiap pompa |
| 15 | Selang, fitting, tandon/wadah | Jalur cairan | Bahan selang harus cocok dengan cairan |
| 16 | Kabel, terminal, konektor, box, sekering | Perakitan | Pisahkan kabel AC dari tegangan rendah |

## A5. Peta jalan tahapan

| Fase | Tahap | Nama tahap | Hasil akhir |
|---|---|---|---|
| **Persiapan** | 0 | Alat & keselamatan | Siap kerja dengan aman |
| | 1 | Verifikasi komponen | Pinout dan tegangan terdokumentasi |
| | 2 | Simulasi (opsional) | Logika dan alur data teruji |
| **Versi 1: Monitoring** | 3 | Server Raspberry Pi 5 | Broker MQTT + Node-RED jalan |
| | 4 | ESP32 #1: pH, TDS, AM2301 | Sensor air terbaca |
| | 5 | ESP32 #1: flow sensor | Debit dan volume terbaca |
| | 6 | ESP32 #2: PZEM | Data listrik terbaca |
| | 7 | Kirim data via MQTT | Data masuk ke Pi |
| | 8 | Dashboard + database + alarm | Monitoring lengkap (**Versi 1 selesai**) |
| **Versi 2: Dosing manual** | 9 | Rakit & uji relay + pompa | Pompa bisa ON/OFF aman |
| | 10 | Firmware dosing aman + tombol manual | **Versi 2 selesai** |
| **Validasi** | 11 | Kalibrasi lengkap | Faktor kalibrasi terdokumentasi |
| | 12 | Plant Profile Management | Profil Pakcoy tersimpan |
| | 13 | Uji integrasi end-to-end | Semua skenario lulus |
| | 14 | Uji pakcoy (studi kasus) | Data siklus tanam |
| **Versi 3–4** | 15 | Semi-otomatis → otomatis | Dosing otomatis tervalidasi |

---

# BAGIAN B — TAHAPAN PEMBUATAN

## TAHAP 0 — Siapkan alat dan pahami aturan keselamatan

**Tujuan:** punya perlengkapan yang benar dan tidak membahayakan diri/alat.

**Alat dan bahan bantu**
- Multimeter (wajib).
- Laptop dengan Arduino IDE atau PlatformIO.
- Breadboard dan kabel jumper (**hanya untuk rangkaian DC tegangan rendah**).
- Larutan buffer pH (4,00; 6,86/7,00; 9,18/10,00) dan larutan standar TDS.
- Gelas ukur atau timbangan digital (kalibrasi pompa dan flow).
- LED + resistor (uji logika relay/pompa tanpa beban).
- Obeng, solder (opsional), isolasi, heat shrink.

**Aturan keselamatan**
1. Matikan semua daya saat memasang atau mengubah kabel.
2. **PZEM terhubung ke listrik AC berbahaya.** Pemasangan sisi AC/CT oleh orang yang kompeten, dalam enclosure tertutup, pakai sekering. **Jangan pernah merakit bagian AC di breadboard.**
3. Pisahkan kabel AC dari kabel sinyal.
4. Ukur tegangan keluaran modul dengan multimeter **sebelum** disambung ke GPIO ESP32 (batas aman ±3,3 V).
5. Jangan hubungkan elektroda pH (BNC) langsung ke ESP32.
6. Mulai dengan **air biasa**, bukan cairan kimia. Dosing otomatis OFF sampai Tahap 15.
7. Sediakan sakelar/pemutus daya fisik untuk pompa.

**Lulus jika:** semua alat tersedia dan kamu paham aturan di atas.

---

## TAHAP 1 — Verifikasi komponen (jangan menebak pin!)

**Tujuan:** menutup semua item PERLU VERIFIKASI sebelum wiring.

| Komponen | Yang harus dicek | Cara | Catat hasilnya |
|---|---|---|---|
| ESP32 #2 | Tipe board, apakah GPIO16/17 tersedia untuk UART | Lihat tulisan/pinout board | Tipe + pin UART |
| Modul pH | Tegangan catu (V+) dan **tegangan PO maksimum** | Baca tulisan PCB, lalu ukur PO terhadap G | V catu, V PO max |
| 2 × Modul TDS V1.0 | Label pin (VCC/GND/OUT), analog atau digital, tegangan OUT | Foto sisi depan dan belakang, ukur OUT terhadap GND | Pinout tiap modul |
| PZEM-004T V4.0 | Varian, terminal AC/CT, pin TTL, kebutuhan VCC, level TTL | Foto terminal + label versi | Pemetaan kabel |
| Flow YF-S201 | Warna kabel (merah/hitam/kuning), jenis output | Cocokkan dengan label | Pemetaan kabel |
| Modul relay | Jumlah kanal, tegangan coil, **active-low/high**, ada/tidak optocoupler dan jumper JD-VCC, rating kontak DC | Baca tulisan modul, uji dengan LED/multimeter | Spesifikasi relay |
| Pompa dosing | Tegangan, arus nominal (ukur arus start nanti) | Listing + multimeter | Arus aktual |
| Catu daya | Kapasitas 5 V dan 6 V | Baca label adaptor | Rencana catu |
| Cairan dosing | Jenis cairan, konsentrasi, volume tandon | Tanya/cek label | Wajib diketahui sebelum Tahap 15 |

**Lulus jika:** tabel di atas terisi lengkap dan tidak ada pin yang masih "kira-kira".

---

## TAHAP 2 — (Opsional tapi disarankan) Simulasi dulu

**Tujuan:** menguji logika dan alur data sebelum menyentuh hardware.

**Wokwi** (hanya menguji logika, bukan akurasi sensor fisik):
- Logika ESP32 dan pembacaan ADC tiruan untuk pH/TDS.
- Hitung pulsa flow dengan input digital simulasi.
- Logika timeout 3 pompa pakai 3 LED: GPIO25 = Nutrisi A, GPIO26 = Nutrisi B, GPIO14 = pH Down. Samakan logika active-low/high dengan modul relay asli.

**Data dummy ke Node-RED** (nanti di Tahap 8): kirim nilai uji seperti pH 7,0 → 6,2; TDS 1 180 ppm; TDS 2 185 → 260 ppm; flow 0 → 1,2 L/menit; PZEM 220 V / 80 W. Dashboard harus menandai data ini sebagai **SIMULASI**.

**Lulus jika:** LED simulasi menyala sesuai durasi perintah lalu mati sendiri, dan kartu dashboard berubah saat data dummy dikirim.

---

## TAHAP 3 — Siapkan server Raspberry Pi 5

**Tujuan:** punya "otak" yang siap menerima data sebelum sensor dipasang.

**Langkah**
1. Pasang Raspberry Pi OS, hubungkan ke jaringan lokal (sebaiknya beri **IP tetap**/reservasi DHCP).
2. Update sistem.
3. Pasang **Mosquitto** (broker MQTT).
4. Pasang **Node-RED** dan **Node-RED Dashboard**.
5. Pilih penyimpanan: **SQLite** untuk awal (atau InfluxDB kalau mau time-series; Grafana opsional).
6. Atur Mosquitto dan Node-RED agar **jalan otomatis saat boot**.
7. Tes: publish pesan dummy ke `water/test` lewat laptop, pastikan Node-RED menerimanya.

Tidak perlu memasang semua layanan sekaligus. Mosquitto + Node-RED + SQLite sudah cukup untuk tahap awal.

**Lulus jika:** laptop di jaringan yang sama bisa membuka Node-RED, dan pesan MQTT dummy muncul di debug node. Setelah Pi di-restart, semua layanan hidup sendiri.

---

## TAHAP 4 — ESP32 #1: sensor air (pH, TDS 1, TDS 2, AM2301)

**Tujuan:** keempat sensor terbaca di Serial Monitor. Kerjakan **satu per satu**.

> ADC1 dipakai agar pembacaan analog tidak berbenturan dengan Wi-Fi. Pin ADC hanya boleh menerima ≤ ±3,3 V.

### 4.1 Sensor pH (GPIO34)

| Modul pH | Sambungan |
|---|---|
| V+ | Catu sesuai modul (verifikasi 5 V atau lainnya) |
| G (dua-duanya) | GND |
| PO | **GPIO34** (hanya jika PO ≤ 3,3 V) |
| DO | Tidak disambung (opsional alarm digital) |
| TO | Tidak disambung (fungsi/level belum diverifikasi) |

Langkah:
1. Sambungkan elektroda BNC ke modul pH.
2. Beri catu, ukur PO terhadap GND dengan multimeter.
3. Jika PO bisa melebihi 3,3 V, **turunkan dulu** dengan pembagi tegangan (misalnya 2 resistor) sebelum ke GPIO34.
4. Baca ADC di firmware sederhana. Nilai ADC mentah **bukan** nilai pH.
5. Kalibrasi 2–3 titik: celup di buffer pH 4,00, 6,86/7,00, 9,18/10,00. Catat tegangan/ADC tiap buffer, buat persamaan kalibrasi (nanti dimantapkan di Tahap 11).

### 4.2 Dua sensor TDS (GPIO35 dan GPIO32)

| Modul | VCC | GND | OUT (analog) |
|---|---|---|---|
| TDS 1 V1.0 | Sesuai spesifikasi (listing: 3,3–5,5 V) | GND | **GPIO35** |
| TDS 2 V1.0 | Sesuai spesifikasi | GND | **GPIO32** |

Aturan penting:
- Satu probe selalu dipasangkan dengan modulnya sendiri. Jangan ditukar.
- **Jangan menyatukan dua keluaran OUT pada satu GPIO.**
- Alokasi GPIO35/GPIO32 hanya berlaku jika output modul **analog** (listing: 0–2,3 V). Kalau ternyata digital/UART, ikuti protokol modul dan jangan pakai pin ADC.
- Uji satu modul dulu, lalu keduanya bersamaan (cek gangguan silang). Jangan biarkan kedua probe bersentuhan dan hindari wadah logam.
- Catat **skala meter (500 atau 700)** untuk tiap kanal. Ini wajib untuk interpretasi ppm.

### 4.3 AM2301 (GPIO27)

| AM2301 | Sambungan |
|---|---|
| VCC | Sesuai versi (umumnya 3,3–5 V) |
| GND | GND |
| DATA | **GPIO27** (pull-up data bila versi bare membutuhkannya) |

- Baca suhu (°C) dan kelembapan (%RH). Jangan polling terlalu cepat (ikuti interval protokol sensor).
- Bandingkan dengan termometer/higrometer pembanding bila ada.

**Lulus jika:** pH, TDS 1, TDS 2, suhu dan kelembapan terbaca stabil di Serial Monitor, tegangan semua output ADC aman, dan masuk akal saat sampel diganti.

---

## TAHAP 5 — ESP32 #1: flow sensor YF-S201 (GPIO33)

**Tujuan:** debit (L/menit) dan volume (L) terbaca.

| Kabel YF-S201 | Sambungan |
|---|---|
| Merah | Catu DC sesuai sensor (mis. 5 V) |
| Hitam | GND |
| Kuning (pulsa) | **GPIO33**, dengan pull-up **4,7–10 kΩ ke 3,3 V** bila output open-collector |

Langkah:
1. Pasang sensor pada **jalur sirkulasi utama** (1 unit).
2. **Jangan pull-up ke 5 V.** Pastikan output aman untuk GPIO 3,3 V.
3. Hitung pulsa dengan **interrupt**.
4. Kalibrasi faktor pulsa/liter dengan air yang diukur volumenya. Jangan hanya pakai angka generik internet.

```text
debit_L_per_menit = (jumlah_pulsa / faktor_pulsa_per_liter) / waktu_detik * 60
volume_L          = total_pulsa / faktor_pulsa_per_liter
```

> Flow sensor ini **bukan** pengukur volume dosis A/B/pH Down. Debit pompa dosing dikalibrasi terpisah (Tahap 11).

**Lulus jika:** pulsa muncul saat air mengalir, nol saat aliran berhenti, dan debit berubah ketika laju air diubah.

---

## TAHAP 6 — ESP32 #2: PZEM-004T V4.0 (khusus listrik)

**Tujuan:** data listrik AC terbaca lewat UART.

Wiring TTL sementara (**PERLU VERIFIKASI** sesuai varian dan board):

| PZEM TTL | ESP32 #2 |
|---|---|
| TX | GPIO16 (RX ESP32) |
| RX | GPIO17 (TX ESP32) |
| GND | GND |
| VCC | Sesuai tipe PZEM dan dokumentasinya (jangan ditebak) |

Langkah:
1. Pastikan level TTL kompatibel dengan ESP32 3,3 V (pakai level shifter bila perlu).
2. Uji komunikasi UART lebih dulu (9600 bps, 8N1) **tanpa** menyambungkan sisi AC.
3. Sisi AC: ikuti diagram resmi PZEM V4.0 varian kamu, CT dipasang pada konduktor sesuai manual. **Dikerjakan teknisi kompeten**, dengan sekering, enclosure, dan strain relief.
4. Baca: tegangan, arus, daya, energi, frekuensi, faktor daya. Bandingkan dengan alat ukur referensi.

**Lulus jika:** semua parameter listrik terbaca dan sesuai alat pembanding, dan instalasi AC tertutup dan aman.

---

## TAHAP 7 — Kirim data ke Raspberry Pi lewat MQTT

**Tujuan:** kedua ESP32 mengirim data ke broker di Pi.

**Langkah**
1. Di firmware ESP32 #1 dan #2: sambung Wi-Fi, sambung ke broker Pi, kirim JSON berkala (misal tiap 1 menit untuk telemetri; boleh lebih sering saat uji).
2. Tambahkan status online/offline (misal topik `status` + *last will*) dan watchdog.
3. Saring pembacaan yang berisik (rata-rata/median).
4. Sertakan flag validitas sensor (`*_sensor_ok`).
5. Uji tiap node **tanpa dashboard dulu**, cukup lihat pesan di Mosquitto/Node-RED debug.

Topik dan contoh payload ada di **Bagian C2**.

**Lulus jika:** pesan dari kedua ESP32 muncul rutin di Pi; matikan satu ESP32 dan statusnya terdeteksi offline; setelah Pi restart, ESP32 reconnect sendiri.

---

## TAHAP 8 — Dashboard, database, dan alarm (Versi 1: Monitoring)

**Tujuan:** semua data tampil, tersimpan, dan ada alarm dasar.

**Langkah**
1. Di Node-RED, buat flow penerima MQTT lalu simpan ke database (tabel terpisah: data sensor, log dosing, alarm, status perangkat, konfigurasi/kalibrasi).
2. Buat halaman dashboard:
   - **Overview:** pH, TDS 1, TDS 2, suhu/kelembapan udara, debit, volume, tegangan, arus, daya, energi, status ESP32 #1/#2, status pompa.
   - **Water Quality:** angka/gauge pH, TDS 1 dan TDS 2 terpisah, grafik, status sensor, catatan kalibrasi, rentang target (normal/rendah/tinggi/sensor error).
   - **Flow:** debit, volume total, grafik, indikator tidak ada aliran.
   - **Electrical:** tegangan, arus, daya, energi, frekuensi, faktor daya, status komunikasi PZEM.
   - **Alarm & Log.**
3. Buat alarm dasar (daftar lengkap di **Bagian C4**).
4. Tandai data dummy sebagai **SIMULASI**.
5. Pastikan dashboard bisa dibuka dari HP/laptop di jaringan yang sama.

**Lulus jika (Versi 1 selesai):** semua nilai tampil dengan satuan dan timestamp, grafik historis jalan, alarm "sensor offline" dan "tidak ada data ESP32" bisa dipicu, dan **seluruh pompa dosing masih OFF/belum terpasang**.

---

## TAHAP 9 — Rakit dan uji relay + pompa dosing

**Tujuan:** pompa bisa dihidupkan dan dimatikan secara aman lewat relay. **Gunakan air bersih, bukan cairan koreksi.**

### 9.1 Wiring (kontak NO memutus sisi positif pompa)

```text
 CATU 6 V DC
   (+) ---------------- COM relay
                        NO relay -------- Pompa (+)
                                          Pompa (-) ------ (-) Catu 6 V DC

 Dioda flyback paralel pada pompa:
   Katoda (ujung bergaris) -> Pompa (+)
   Anoda                   -> Pompa (-)

 Sisi sinyal/coil modul relay:
   VCC (atau JD-VCC)  <- 5 V (sesuai tegangan coil)
   GND                <- GND ESP32 (dan GND catu 5 V)
   IN1 <- GPIO25  (Nutrisi A)
   IN2 <- GPIO26  (Nutrisi B)
   IN3 <- GPIO14  (pH Down)
```

| Cairan | GPIO ESP32 #1 | Kanal relay | Pompa |
|---|---:|---|---|
| Nutrisi A | GPIO25 | CH1 | Peristaltik A |
| Nutrisi B | GPIO26 | CH2 | Peristaltik B |
| pH Down | GPIO14 | CH3 | Peristaltik pH Down |

**Aturan sambungan**
- **Gunakan NO, bukan NC**, supaya pompa mati bila relay tidak dapat daya atau ESP32 mati.
- Satu GPIO hanya mengendalikan satu input relay. **Jangan sambungkan motor langsung ke GPIO.**
- Dioda flyback di **setiap** pompa (katoda ke +, anoda ke −). Coil relay modul sudah punya dioda sendiri.
- Tambahkan **sekering** di jalur +6 V. Ukur arus aktual saat **mulai berputar** dan saat berjalan. Angka 300 mA bukan arus puncak.
- GND catu pompa 6 V **tidak wajib** disatukan dengan GND ESP32 (relay mengisolasi). Cukup GND sisi sinyal relay yang disatukan dengan GND ESP32.
- Coil relay 5 V menarik ±70–90 mA per kanal (3 kanal ≈ 0,3 A): ambil dari catu 5 V yang cukup, **bukan dari pin 3V3 ESP32**.
- Jika modul punya jumper **VCC–JD-VCC**: lepas jumper untuk isolasi optocoupler penuh, beri JD-VCC catu 5 V terpisah, lalu VCC sisi sinyal ke 3,3 V ESP32. Jika tidak ada, ikuti petunjuk modul.

### 9.2 Urutan pengujian (jangan loncat)

1. **Tanpa pompa dulu**: pakai LED/multimeter di kontak relay. Tentukan relay **active-low atau active-high**.
2. Pastikan modul benar-benar bisa dipicu level **3,3 V** dan relay benar-benar **OFF** saat pin HIGH (pada modul active-low yang ber-VCC 5 V, kadang 3,3 V tidak cukup untuk mematikan relay). Kalau bermasalah, gunakan skema JD-VCC di atas.
3. Sambungkan pompa lewat COM–NO dengan dioda, catu 6 V terpisah.
4. Uji ON/OFF durasi singkat.
5. Ukur arus start dan arus jalan. Pastikan di bawah rating kontak relay dan catu 6 V sanggup memasok ketiga pompa.
6. **Reset/restart ESP32 berulang-ulang**: pastikan relay tidak menyala dan pompa tidak berputar saat boot.
7. **Catatan GPIO14:** pada ESP32 klasik, GPIO14 mengeluarkan sinyal PWM singkat saat boot, sehingga relay CH3 bisa "klik" sesaat. Uji dengan pompa dilepas. Jika tidak dapat diterima, pindahkan pH Down ke **GPIO13** dan perbarui seluruh pemetaan.
8. Uji timeout: pompa harus berhenti sendiri walau tidak ada perintah STOP.

### 9.3 Batasan relay

- Relay hanya ON/OFF, **tidak untuk PWM**. Volume dosis diatur lewat **durasi**.
- Respons ±10–20 ms. Durasi < ±200–300 ms tidak akurat, jadi kalibrasi pakai durasi yang realistis.
- Umur kontak terbatas pada beban motor. Batasi aktivasi per jam/hari, jangan switching cepat berulang.
- Bunyi "klik" itu normal.

**Lulus jika:** tiap pompa ON/OFF benar sesuai kanalnya, relay OFF saat boot/reset, arus terukur di bawah rating, timeout berhasil.

---

## TAHAP 10 — Firmware dosing aman + dosing manual (Versi 2)

**Tujuan:** pompa dikendalikan dari dashboard dengan banyak lapis pengaman.

### 10.1 Aturan di firmware ESP32 #1

- Tulis level **OFF** ke pin **sebelum** mengatur pin sebagai output:

```cpp
const uint8_t PIN_RELAY[3] = {25, 26, 14};   // A, B, pH Down
const uint8_t RELAY_ON  = LOW;                // active-low (sesuaikan modul)
const uint8_t RELAY_OFF = HIGH;

void setup() {
  for (int i = 0; i < 3; i++) {
    digitalWrite(PIN_RELAY[i], RELAY_OFF);    // OFF dulu
    pinMode(PIN_RELAY[i], OUTPUT);
  }
}
```

- Timeout **lokal** (non-blocking, pakai `millis()`), jadi pompa tetap berhenti walau MQTT putus atau Pi restart:

```cpp
// saat perintah valid diterima
pumpStopAt[i] = millis() + duration_ms;
digitalWrite(PIN_RELAY[i], RELAY_ON);

// di loop()
if (pumpRunning[i] && (long)(millis() - pumpStopAt[i]) >= 0) {
  digitalWrite(PIN_RELAY[i], RELAY_OFF);
  pumpRunning[i] = false;      // kirim status "done"
}
```

- Terima hanya ID pompa terdaftar: `nutrient_a`, `nutrient_b`, `ph_down`.
- Validasi sebelum relay menyala: durasi minimum realistis dan maksimum, izin mode, sensor valid dan data segar, **flow memadai**, tidak ada pompa lain aktif, jeda dosing selesai, batas volume/durasi harian, **batas aktivasi relay per jam**.
- Kirim status tiap pompa: `idle / running / done / error`.
- Jika sensor error, data kedaluwarsa, atau flow tidak ada → **tolak dosing**.
- Ada perintah **Stop All**.

### 10.2 Dashboard: halaman Dosing Control

- 3 kartu terpisah: Nutrisi A, Nutrisi B, pH Down.
- Tombol **Manual Dose** per pompa (durasi/volume terkalibrasi) dan **Stop All**.
- Status: OFF / RUNNING / DONE / ERROR.
- Riwayat dosing: waktu, pompa/cairan, durasi, estimasi volume, operator, alasan, hasil pembacaan setelah pencampuran.
- Pilihan mode: monitoring-only / manual / semi-otomatis / otomatis (**default: monitoring-only/manual**).
- Batas: durasi maksimum per aktivasi, volume per siklus, batas harian, jeda antar-dosing, aktivasi relay per jam.

### 10.3 Aturan dosing yang harus dipegang

- Mulai dari manual dan air uji.
- Dosis kecil dan terukur. Jangan dosing berulang sebelum air tercampur dan sensor stabil.
- **Jangan pernah mencampur larutan pekat A dan B** dalam satu wadah atau selang. Beri jeda/pengadukan di antara dosing A dan B.
- Satu pompa, satu selang, satu botol per cairan.
- pH terlalu rendah → **jangan jalankan pH Down**; beri alarm (belum ada pH Up).
- Tombol manual tidak boleh menyalakan pompa tanpa batas waktu.

**Lulus jika (Versi 2 selesai):**
- Tombol manual menjalankan pompa yang benar sesuai durasi lalu status `done` terkirim.
- Putuskan Wi-Fi/MQTT saat pompa jalan: pompa tetap berhenti sendiri.
- Perintah ditolak saat flow tidak ada atau sensor error.
- Log dosing tersimpan.

---

## TAHAP 11 — Kalibrasi lengkap

**Tujuan:** angka di dashboard bisa dipertanggungjawabkan.

| Yang dikalibrasi | Cara | Simpan |
|---|---|---|
| **pH** | Buffer 4,00; 6,86/7,00; 9,18/10,00 | Persamaan kalibrasi + tanggal |
| **TDS 1 dan TDS 2** | Larutan standar, **masing-masing terpisah**. Lalu celup keduanya di sampel homogen yang sama dan catat selisih | Faktor/offset per kanal + skala (500/700) |
| **Flow** | Ukur volume air nyata vs jumlah pulsa | Pulsa per liter |
| **PZEM** | Bandingkan dengan meter referensi | Selisih/koreksi |
| **AM2301** | Bandingkan dengan alat pembanding | Offset (jika perlu) |
| **Pompa dosing (3 pompa)** | Tampung cairan (air dulu) pada durasi tertentu **lewat relay yang sama**, ulang minimal 3×, hitung rata-rata mL/detik dan variasinya | mL per detik per pompa |

Catatan: debit listing (20–60 mL/menit) hanya perkiraan. Debit nyata tergantung selang, cairan, dan tegangan yang kamu pakai.

**Lulus jika:** semua faktor kalibrasi tercatat di database/dokumen dan hasil dashboard cocok dengan alat pembanding dalam toleransi yang kamu tetapkan.

---

## TAHAP 12 — Plant Profile Management

**Tujuan:** target tanaman diatur dari dashboard, tanpa mengubah firmware.

**Data tiap profil**

| Field | Contoh | Keterangan |
|---|---|---|
| `profile_id` | `pakcoy_default` | ID unik |
| Nama tanaman / varietas | Pakcoy / Pakcoy hijau | Varietas opsional |
| Metode tanam | DFT / NFT | |
| Fase | Semai, adaptasi, vegetatif, pembesaran | |
| Target pH min–max | 5,5–6,5 | Titik awal umum, bukan jaminan optimum |
| Target TDS min–max | Diisi setelah kalibrasi | Catat skala 500/700 |
| Kalibrasi TDS 1 & 2 | Faktor/offset terpisah | |
| Lokasi TDS 1 & 2 | Titik pemasangan | Dokumentasikan posisi aktual |
| Waktu pencampuran | Hasil uji commissioning | |
| Status profil | Aktif/Nonaktif | |
| Mode dosing | Manual/Otomatis/Nonaktif | Otomatis hanya setelah validasi |
| Catatan | Sumber nutrisi, tanggal kalibrasi | |

**Fitur halaman:** daftar profil, tambah, edit, pilih profil aktif per tandon/zona, ganti fase, riwayat perubahan, validasi (tidak boleh kosong/rentang terbalik/di luar batas aman), izin dosing otomatis terpisah.

**Alur ganti/tambah tanaman**
1. Buka Plant Profile Management → tambah atau pilih profil.
2. Isi data dari referensi budidaya/label nutrisi dan hasil uji.
3. Server memvalidasi dan menyimpan.
4. Pilih profil untuk tandon yang benar.
5. Sistem masuk **monitoring-only/manual** dulu. Dosing otomatis **tidak** langsung aktif hanya karena profil diganti.
6. Jika tanaman diganti di tandon yang sama: bersihkan/ganti larutan, periksa tandon dan pipa, baca ulang dan kalibrasi sebelum profil baru dipakai.

**Satu tandon vs banyak zona**
- Satu tandon + satu jenis tanaman = paling sederhana (**dipakai untuk tahap awal**).
- Jangan aktifkan dua profil pada satu tandon.
- Banyak tanaman = banyak tandon/zona, tiap zona punya sensor, volume, dan kendali dosing sendiri (butuh perangkat tambahan).

**Lulus jika:** profil Pakcoy bisa dibuat, diedit, dipilih, diganti fasenya, dan perubahannya tercatat di riwayat.

---

## TAHAP 13 — Uji integrasi end-to-end

**Tujuan:** memastikan semua bagian bekerja bersama sebelum dipakai ke tanaman.

Ceklist uji:
- [ ] pH, TDS 1, TDS 2 berubah saat sampel diganti.
- [ ] AM2301 berubah saat kondisi udara berubah (atau cocok dengan pembanding).
- [ ] Flow berubah saat laju air diubah.
- [ ] Data PZEM cocok dengan alat referensi.
- [ ] Tombol manual dosing menjalankan pompa yang benar.
- [ ] Timeout lokal bekerja saat MQTT diputus.
- [ ] Alarm sensor tidak terhubung dan flow berhenti muncul.
- [ ] Server restart → ESP32 reconnect sendiri.
- [ ] ESP32 #2 mati → ESP32 #1 tetap monitor dan kontrol pompa.
- [ ] Relay tidak menyala saat ESP32 boot/reset.
- [ ] Dashboard membedakan data dummy dan data asli.

**Lulus jika:** semua kotak tercentang.

---

## TAHAP 14 — Uji pertama: budidaya pakcoy hidroponik

**Tujuan:** menguji sistem pada kondisi nyata selama satu siklus tanam.

### 14.1 Rancangan fisik awal

| Item | Rancangan |
|---|---|
| Tanaman | Pakcoy, satu varietas |
| Jumlah | 6–12 lubang tanam |
| Tandon | 10–20 liter, tertutup dari cahaya langsung, mudah diakses |
| Metode | DFT skala kecil atau NFT dengan aliran stabil (pilih satu, jangan ganti di tengah percobaan) |
| Sensor | pH, TDS 1, TDS 2, AM2301, flow |
| Pemasangan sensor | Titik representatif, **tidak** tepat di keluaran pompa dosing |
| Dosing | 3 pompa peristaltik via relay |

### 14.2 Profil awal

Buat profil `Pakcoy - Percobaan 01`: pH 5,5–6,5; TDS ditentukan dari label AB Mix, fase, skala meter, dan hasil kalibrasi; zona Tandon A; **mode awal monitoring-only + dosing manual**; status aktif.

Untuk dua sensor TDS: tempatkan di posisi representatif (atau dokumentasikan bila di dua titik berbeda). Kalibrasi masing-masing. **Jangan merata-ratakan** sebelum selisih antarsensor diketahui.

### 14.3 Prosedur

**A. Baseline**
1. Catat varietas, tanggal semai, jumlah benih, sumber AB Mix.
2. Bersihkan tandon, pipa, net pot.
3. Isi tandon dengan volume terukur (mis. 10 L), catat volume sebenarnya.
4. Kalibrasi pH, TDS 1, TDS 2, cek AM2301 dan flow.
5. Jalankan sistem **tanpa dosing**, simpan data baseline, bandingkan dengan alat pembanding.

**B. Menyiapkan larutan nutrisi**
1. Ikuti petunjuk produsen AB Mix untuk jenis tanaman dan fase bibit.
2. Tambahkan komponen sesuai urutan dan takaran label. **Jangan mencampur konsentrat A dan B langsung.**
3. Sirkulasikan hingga homogen, tunggu stabil, catat pH, TDS, suhu, volume, waktu.
4. Belum ada dosing otomatis. Penyesuaian dilakukan manual sesuai panduan.

**C. Penanaman dan pemantauan**
1. Semai benih, catat tanggal dan jumlah yang tumbuh.
2. Pindahkan bibit sehat saat siap.
3. Jalankan pompa sirkulasi.
4. Rekam pH, TDS 1, TDS 2, suhu/kelembapan, aliran, dan listrik pada interval tetap (mis. telemetri tiap 1 menit, ringkasan tiap 15 menit).
5. Catat pengamatan harian: jumlah daun, tinggi, warna daun, kondisi akar, gejala.
6. Catat setiap penambahan air/nutrisi, penggantian larutan, pembersihan, gangguan.

Pindah fase berdasarkan kondisi tanaman, bukan tanggal saja.

**D. Uji dosing bertahap**
1. Ukur debit nyata pompa (min. 3× ulang) lewat relay yang sama.
2. Uji dengan air bersih dulu, bukan cairan koreksi.
3. Pastikan batas durasi/volume/jeda/aktivasi relay dan tombol darurat aktif.
4. Awalnya **operator menyetujui setiap dosis**.
5. Jangan tambahkan AB Mix pekat langsung di area probe; pastikan tercampur sebelum baca ulang.
6. Simpan: nilai sebelum, jenis cairan, volume/durasi, operator, waktu, nilai sesudah pencampuran.

**E. Evaluasi akhir**
- Persentase waktu pH dalam target.
- Tren TDS 1, TDS 2, dan selisihnya.
- Jumlah kejadian aliran berhenti.
- Jumlah dan total volume dosing.
- Waktu sistem offline.
- Jumlah daun, tinggi, bobot segar panen, kondisi visual.
- Perbandingan dashboard vs alat pembanding.

Jangan menyimpulkan bahwa dosing meningkatkan hasil hanya dari satu tanaman/satu siklus. Untuk klaim penelitian, perlu ulangan dan kelompok pembanding.

### 14.4 Skenario yang harus bisa kamu lihat di dashboard

| Skenario | Yang terjadi |
|---|---|
| Normal | pH, TDS dalam rentang, flow ada → status normal, data tersimpan |
| pH di luar rentang | Alarm. Sistem tidak menyalakan pompa membabi buta. Operator cek kalibrasi/sampel, koreksi terukur, baca ulang setelah pencampuran |
| TDS rendah | Peringatan. Operator cek volume, skala TDS, kalibrasi, petunjuk AB Mix. Dosis dari prosedur teruji, bukan sekadar selisih angka |
| Aliran berhenti | Alarm "Tidak ada aliran", dosing dinonaktifkan, operator cek pompa/selang/filter/sensor |
| Ganti fase | Target baru dimuat, tercatat di riwayat, sistem tetap monitoring-only sampai operator konfirmasi |

**Lulus jika:** satu siklus tanam terekam lengkap, data bisa diekspor, dan semua skenario di atas teramati/teruji.

---

## TAHAP 15 — Semi-otomatis lalu otomatis (Versi 3 dan 4)

**Tujuan:** menaikkan otomasi secara bertahap dan aman.

**Versi 3 — Semi-otomatis**
- Sistem memberi **rekomendasi** dosing berdasarkan aturan teruji.
- Operator **menyetujui** perintah dari dashboard.
- Hasil setelah dosing direkam.

**Versi 4 — Otomatis tervalidasi** (hanya setelah kalibrasi dan uji dosis hubungan dosis–perubahan pH/TDS selesai)

Syarat sebelum mengaktifkan:
- Jenis cairan, konsentrasi, dan volume tandon diketahui (Tahap 1).
- Debit tiap pompa terkalibrasi (Tahap 11).
- Diuji dulu pada larutan uji terpisah.
- Izin "dosing otomatis" dinyalakan manual per profil.

Alur logika dosing otomatis:

```text
Pi menerima data -> periksa validitas sensor dan kesegaran data
        |
Mode dosing diizinkan? -- Tidak --> monitoring + alarm saja
        | Ya
Tentukan koreksi dari aturan tervalidasi (A / B / pH Down)
        |
Interlock: flow memadai, tidak ada pompa aktif, jeda dosing selesai,
batas volume/durasi harian aman, batas aktivasi relay/jam aman,
sensor valid
        |
Pi kirim permintaan -> ESP32 #1 validasi ULANG -> relay ON
        |
Relay OFF oleh timer lokal / STOP / fault
        |
Tunggu pencampuran -> baca ulang pH/TDS -> simpan log
```

Pengaman yang wajib tetap aktif: batas harian, jeda pencampuran, alarm, fail-safe, semua tindakan tercatat. Jika sensor error atau data kedaluwarsa, dosing otomatis mati.

**Lulus jika:** dosing otomatis hanya jalan saat diizinkan dan semua interlock terpenuhi, setiap aksi tercatat, dan skenario gagal (MQTT putus, sensor error, flow nol) berakhir dengan pompa OFF.

---

# BAGIAN C — REFERENSI

## C1. Ringkasan pin sementara

| Board | GPIO | Fungsi |
|---|---:|---|
| ESP32 #1 | GPIO34 | Analog pH (PO) |
| ESP32 #1 | GPIO35 | Analog TDS 1 (jika output analog) |
| ESP32 #1 | GPIO32 | Analog TDS 2 (jika output analog) |
| ESP32 #1 | GPIO27 | DATA AM2301 |
| ESP32 #1 | GPIO33 | Pulsa YF-S201 (pull-up 3,3 V bila perlu) |
| ESP32 #1 | GPIO25 | IN1 relay, pompa Nutrisi A |
| ESP32 #1 | GPIO26 | IN2 relay, pompa Nutrisi B |
| ESP32 #1 | GPIO14 | IN3 relay, pompa pH Down (perhatikan perilaku boot; alternatif GPIO13) |
| ESP32 #2 | GPIO16 | RX UART dari TX PZEM |
| ESP32 #2 | GPIO17 | TX UART ke RX PZEM |

GPIO16/17 di ESP32 #2 bersifat sementara dan harus dicocokkan dengan tipe board dan label TTL unit.

## C2. Topik dan payload MQTT

```text
water/esp32_1/quality
water/esp32_1/status
water/esp32_1/flow
water/esp32_1/dosing/command
water/esp32_1/dosing/status
water/esp32_2/pzem
water/system/alarm
```

Kualitas air:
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

Flow (ESP32 #1):
```json
{ "flow_l_min": 1.25, "volume_l": 8.4, "flow_sensor_ok": true }
```

PZEM (ESP32 #2):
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

Perintah dosing (diterima ESP32 #1):
```json
{ "pump_id": "nutrient_a", "action": "dose", "duration_ms": 1000, "request_id": "dose-0001" }
```

Status dosing (dikirim ESP32 #1):
```json
{ "pump_id": "nutrient_a", "state": "done", "duration_ms": 1000, "request_id": "dose-0001" }
```

ID pompa yang valid: `nutrient_a`, `nutrient_b`, `ph_down`. Angka di atas hanya contoh format, bukan hasil ukur.

## C3. Struktur data yang disimpan

Pisahkan tabel/collection: **data sensor berkala, log dosing, alarm, status perangkat, konfigurasi ambang dan kalibrasi.**

| Kolom | Contoh | Satuan |
|---|---:|---|
| timestamp | 2026-12-20 10:00:00 | waktu |
| zone_id | tank_A | |
| profile_id | pakcoy_default | |
| plant_stage | vegetative | |
| ph | 6,8 | pH |
| tds_1 / tds_2 | 245 / 251 | ppm |
| tds_1_scale / tds_2_scale | 500 atau 700 | skala |
| air_temp / air_humidity | 27,4 / 68,0 | °C / %RH |
| flow / flow_volume | 1,25 / 8,4 | L/menit / L |
| voltage / current / power | 220,4 / 0,42 / 82,1 | V / A / W |
| energy / frequency / power_factor | 0,14 / 50,0 / 0,89 | kWh / Hz / rasio |
| dosing_pump_id | nutrient_a / nutrient_b / ph_down | |
| dosing_duration / dosing_volume | 1,0 / hasil kalibrasi | detik / mL |
| dosing_state, pump_state | idle/manual/automatic, ON/OFF | |
| device_status | online/offline | |
| operator_note | catatan | teks |

## C4. Daftar alarm

- pH di bawah/di atas ambang.
- TDS 1 atau TDS 2 di luar rentang.
- Selisih TDS 1 vs TDS 2 melewati toleransi (ditetapkan saat kalibrasi).
- Tidak ada data dari ESP32 (#1 atau #2).
- Sensor gagal dibaca.
- Flow tidak terdeteksi saat seharusnya ada.
- PZEM terputus.
- Pompa berjalan terlalu lama.
- Perintah dosing gagal atau tidak dikonfirmasi.
- ESP32 #1 kehilangan sensor penting / flow tidak memenuhi interlock dosing.
- pH terlalu rendah (tanpa pH Up → operator yang bertindak).

## C5. Catatan penting TDS

Meter TDS bisa memakai skala 500 atau 700, jadi jangan menyalin angka target dari sumber lain sebelum tahu skala alatmu. Untuk penelitian yang konsisten, **EC (mS/cm)** lebih baik dijadikan parameter utama jika nanti ada sensor EC terkalibrasi. TDS tetap boleh dicatat asal skalanya didokumentasikan.

## C6. Troubleshooting cepat

| Gejala | Kemungkinan penyebab | Cek |
|---|---|---|
| Nilai ADC loncat-loncat | Noise, ground tidak menyatu, kabel panjang | Satukan GND sinyal, pakai rata-rata/median, kabel pendek |
| pH selalu mentok maksimum | PO melebihi 3,3 V, belum dikalibrasi | Ukur PO, pasang pembagi tegangan |
| Dua pembacaan TDS saling mengganggu | Probe bersentuhan / wadah logam | Jauhkan probe, uji satu per satu |
| Flow selalu 0 | Pull-up salah, kabel tertukar, sensor terbalik arah | Cek kabel kuning dan pull-up 3,3 V, arah panah sensor |
| Relay menyala saat boot | Logika active-low/high salah, GPIO14 PWM boot | Tulis OFF sebelum pinMode, pindah ke GPIO13 |
| Relay tidak mau OFF saat pin HIGH | Modul active-low ber-VCC 5 V, sinyal 3,3 V kurang | Pakai skema JD-VCC / modul lain |
| Pompa tidak berputar | Catu 6 V kurang, NO/NC tertukar, dioda terbalik | Cek COM–NO, ukur tegangan saat start |
| ESP32 sering reset saat pompa jalan | Lonjakan motor, dioda tidak ada, catu lemah | Pasang dioda, catu terpisah, sekering |
| PZEM tidak terbaca | TX/RX tertukar, level TTL, VCC salah | Tukar TX/RX, cek level shifter dan dokumentasi varian |
| Data tidak masuk Pi | Broker tidak jalan, IP berubah, jaringan beda | Cek Mosquitto, IP tetap, satu jaringan |

## C7. Checklist sebelum dinyalakan

- [ ] Tipe ESP32 #1 (DevKit V1 30-pin) dan ESP32 #2 sudah dicatat.
- [ ] Tegangan catu dan output PO modul pH sudah diukur dan aman untuk ADC.
- [ ] Pinout dan output TDS 1 dan TDS 2 sudah diverifikasi dan aman untuk ADC.
- [ ] AM2301 terbaca masuk akal.
- [ ] Antarmuka PZEM dan pin TTL pasti; instalasi AC tertutup dan diperiksa teknisi kompeten.
- [ ] Output flow sensor aman untuk GPIO 3,3 V.
- [ ] Pompa memakai catu 6 V terpisah, dikendalikan relay (COM–NO), bukan GPIO langsung.
- [ ] Logika trigger relay (active-low/high) sudah dipastikan dan diset di firmware.
- [ ] Relay bisa dipicu 3,3 V, rating kontak DC di atas arus pompa.
- [ ] Coil relay dapat catu 5 V yang cukup (bukan dari 3V3 ESP32).
- [ ] Relay tidak menyala dan pompa tidak berputar saat boot/reset (termasuk GPIO14).
- [ ] Dioda flyback terpasang paralel di tiap pompa; ada sekering.
- [ ] Setiap pompa punya kanal relay sendiri dan timeout lokal di ESP32 #1.
- [ ] Perintah dosing diuji saat MQTT terputus.
- [ ] ESP32 #2 hanya membaca PZEM, tanpa kendali pompa.
- [ ] GND sinyal yang perlu sudah tersambung bersama.
- [ ] Kabel AC dipisahkan dari kabel sinyal.
- [ ] Mode dosing otomatis masih **OFF** saat commissioning.
- [ ] Dashboard membedakan data dummy dan data asli.

## C8. Kriteria keberhasilan pengujian pertama

1. Semua sensor yang dipakai dapat dibaca dan dikalibrasi.
2. Data dari kedua ESP32 masuk ke Raspberry Pi 5 lewat jaringan lokal.
3. Dashboard menampilkan data aktual dan timestamp.
4. Data historis tersimpan dan tampil sebagai grafik.
5. Plant Profile Management bisa membuat, mengedit, memilih, dan menyimpan profil Pakcoy.
6. Pergantian fase memperbarui target dan tercatat di log.
7. Dosing hanya berjalan saat diizinkan dan semua interlock terpenuhi.
8. Alarm aliran berhenti dan sensor offline bisa diuji.
9. Hasil sensor dibandingkan dengan alat pembanding.
10. Catatan pertumbuhan pakcoy bisa diekspor untuk analisis.

---

## Kesimpulan

Bangun **bertahap**: server dulu (Tahap 3) → sensor satu per satu (4–6) → data ke dashboard (7–8, **Versi 1**) → baru pompa manual (9–10, **Versi 2**) → kalibrasi dan profil tanaman (11–12) → uji end-to-end dan pakcoy (13–14) → terakhir semi-otomatis/otomatis (15).

Jangan menganggap pin sementara di dokumen ini sebagai instruksi final. Khusus **TDS, PZEM, modul pH, dan modul relay**, verifikasi pinout dan spesifikasi dulu (Tahap 1) sebelum menyambungkan kabel.
