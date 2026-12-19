# Panduan Lengkap Sistem Monitoring Kualitas Air dan Dosing Otomatis
## Arsitektur 2 ESP32 + Raspberry Pi 5 sebagai server lokal

> **Status dokumen:** rancangan kerja awal berdasarkan komponen dan foto yang sudah dibahas. Bagian yang belum bisa dipastikan dari foto diberi tanda **PERLU VERIFIKASI**. Jangan langsung menyalakan seluruh rangkaian sebelum verifikasi pin, tegangan, dan tipe modul.

---

# 1. Gambaran umum: alat ini dibuat untuk apa?

Alat ini adalah **sistem pemantauan kualitas air, pemantauan aliran, pemantauan konsumsi listrik, dan pemberian cairan dosis secara terkontrol**.

Sistem membaca kondisi air melalui sensor pH dan TDS. Sensor aliran mengukur apakah air benar-benar mengalir. PZEM mengukur parameter listrik pada peralatan AC yang dipantau. Jika kondisi tertentu membutuhkan koreksi, Raspberry Pi dapat mengirim perintah ke ESP32 untuk mengaktifkan pompa dosing peristaltik selama durasi tertentu.

Semua data dikirim ke **Raspberry Pi 5 yang menjadi server lokal**. Dashboard dibuka melalui jaringan lokal (Wi-Fi/LAN), sehingga sistem tidak membutuhkan cloud untuk fungsi utamanya.

Contoh penggunaan:
- Memantau pH dan TDS air pada wadah/tangki.
- Melihat apakah air sedang mengalir dan berapa debitnya.
- Melihat tegangan, arus, daya, energi, frekuensi, serta faktor daya dari jalur AC yang dipantau PZEM.
- Menjalankan pompa dosing untuk menambahkan cairan koreksi dalam jumlah kecil.
- Menyimpan riwayat pembacaan dan menampilkan grafik serta alarm pada dashboard.

**Penting:** pH dan TDS bukan parameter yang sama. pH menunjukkan tingkat asam/basa, sedangkan TDS memperkirakan jumlah zat terlarut. TDS tidak dapat mengidentifikasi jenis zat terlarut. Sistem ini juga bukan alat penentu keamanan air minum tanpa sensor dan pengujian tambahan.

# 2. Cara kerja sistem dengan bahasa sederhana

Bayangkan ada satu tangki air.

1. Probe pH dicelupkan ke air dan mengirim sinyal ke modul pengondisi pH.
2. Probe TDS dicelupkan ke sampel air dan modul TDS menghasilkan data konsentrasi zat terlarut.
3. ESP32 pertama membaca sensor kualitas air.
4. Air melewati flow sensor YF-S201. Sensor menghasilkan pulsa saat air mengalir.
5. ESP32 kedua menghitung pulsa flow sensor dan membaca data PZEM melalui UART.
6. Raspberry Pi 5 menerima data dari kedua ESP32 melalui MQTT.
7. Server menyimpan data dan menampilkan dashboard.
8. Jika mode otomatis diaktifkan dan aturan dosing terpenuhi, server mengirim perintah ke ESP32 kedua.
9. ESP32 kedua mengendalikan MOSFET/driver untuk menyalakan pompa peristaltik selama durasi yang telah ditentukan.
10. Setelah durasi selesai, pompa dimatikan. Data sebelum dan sesudah dosing tetap direkam.

Contoh simulasi:
- pH terbaca 5,8.
- Batas bawah target disetel 6,5.
- Dashboard memberi status **pH rendah**.
- Jika mode otomatis aktif, sistem mengirim perintah dosing sesuai aturan yang sudah dikonfigurasi.
- Pompa menyala, misalnya 3 detik, lalu mati.
- Sensor membaca ulang air setelah waktu pencampuran.
- Dashboard menampilkan nilai pH terbaru dan catatan aktivitas pompa.

Angka di atas hanya contoh simulasi, bukan rekomendasi dosis kimia. Jenis cairan koreksi, konsentrasi, volume tangki, dan hasil uji kalibrasi harus diketahui sebelum fitur dosing otomatis dipakai pada air sebenarnya.

# 3. Komponen dan fungsi

## 3.1 Komponen utama

| No. | Komponen | Fungsi | Catatan |
|---|---|---|---|
| 1 | ESP32 #1 | Akuisisi sensor kualitas air | Membaca pH dan TDS; dapat membaca sensor suhu jika modulnya tersedia |
| 2 | ESP32 #2 | Akuisisi aliran/listrik dan kendali pompa | Membaca flow sensor dan PZEM; mengendalikan pompa melalui driver |
| 3 | Raspberry Pi 5 | Server lokal | Menjalankan MQTT, database, backend, dan dashboard |
| 4 | AM2301 / DHT21 | Mengukur suhu dan kelembapan udara di sekitar tanaman | Sensor digital; hubungkan ke ESP32 #1. Tidak mengukur suhu air |
| 5 | Elektroda pH E201-C BNC | Mengukur pH air | Probe saja; wajib dipasangkan dengan modul pengondisi sinyal pH |
| 6 | Modul PH-Sensor | Mengolah sinyal elektroda pH | Foto menunjukkan 6 pin: TO, DO, PO, G, G, V+; pastikan urutan dari tulisan PCB |
| 7 | Modul TDS Meter V1.0 + probe | Mengukur TDS | Perlu verifikasi tipe antarmuka dan pin konektornya |
| 8 | PZEM-004T V4.0 + CT | Mengukur parameter listrik AC | Foto spesifikasi menyebut UART TTL 9600 bps, 80–260 VAC, hingga 100 A; pastikan varian dan wiring terminal |
| 9 | Flow sensor YF-S201 | Menghasilkan pulsa sesuai aliran air | Label menunjukkan 3,5–24 VDC dan rentang 1–30 L/menit |
| 10 | Pompa peristaltik dosing DC | Menambahkan cairan dosis | Listing menunjukkan 4–6 VDC, rekomendasi 6 V, sekitar 300 mA, 20–60 mL/menit |
| 11 | MOSFET logic-level / driver DC | Sakelar elektronik pompa | Pilih modul yang benar-benar cocok untuk logika 3,3 V dan arus motor |
| 12 | Catu daya DC pompa | Menyuplai pompa | Gunakan catu 6 V yang stabil sesuai spesifikasi pompa |
| 13 | Catu daya ESP32 dan sensor | Menyuplai rangkaian logika | 5 V/3,3 V sesuai modul; jangan mengambil arus pompa dari pin ESP32 |
| 14 | Selang, fitting, wadah/tangki | Jalur cairan dan tempat pengujian | Pastikan bahan selang kompatibel dengan cairan |
| 15 | Kabel, terminal, konektor, box | Perakitan | Pisahkan kabel AC dari rangkaian tegangan rendah |

## 3.2 Komponen yang terlihat pada foto

### A. Sensor AM2301 (DHT21)
AM2301 adalah sensor digital untuk mengukur **suhu udara (°C)** dan **kelembapan relatif udara (%RH)** di sekitar tanaman. Sensor ini menjadi pemantau lingkungan budidaya pakcoy, bukan pengukur suhu larutan nutrisi.

- Tempatkan sensor di area tajuk tanaman, terlindung dari hujan/percikan dan sinar matahari langsung.
- Beri ventilasi di sekitar sensor; jangan menutupnya rapat di dalam box kedap.
- Gunakan catu 3,3 V yang sesuai dengan modul/sensor dan hubungkan GND bersama ESP32.
- Jika berupa sensor telanjang tanpa modul, umumnya diperlukan resistor pull-up sekitar 4,7–10 kΩ antara DATA dan 3,3 V. Periksa breakout yang digunakan karena beberapa modul sudah memiliki resistor tersebut.
- AM2301/DHT21 memiliki laju pembacaan relatif lambat; beri jeda sesuai datasheet/library (umumnya sekitar 2 detik atau lebih) dan jangan membaca terus-menerus setiap beberapa milidetik.

**Catatan:** pembacaan AM2301 tidak boleh disebut suhu air. Jika suhu air tandon diperlukan, tambahkan sensor terpisah seperti DS18B20 waterproof.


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

**Jangan menebak pin konektor TDS.** Sebelum wiring final, perlu foto sisi depan dan belakang yang fokus pada tulisan pin/konektor, atau tautan/datasheet produk yang tepat. Jika keluarannya analog 0–2,3 V, keluaran itu dapat dibaca ADC ESP32 setelah GND disatukan. Jika antarmukanya digital, gunakan protokol sesuai modul.

### D. PZEM-004T V4.0
Dari spesifikasi listing yang ditunjukkan:
- Tegangan ukur: 80–260 VAC.
- Arus: hingga 100 A (melalui CT yang sesuai).
- Daya aktif: hingga 23 kW menurut listing.
- Frekuensi: 45–65 Hz.
- Faktor daya: 0,00–1,00.
- Komunikasi: UART TTL, 9600 bps, 8N1.
- Resolusi yang dicantumkan: tegangan 0,1 V; arus 0,001 A; daya 0,1 W; energi 1 Wh.

PZEM dipakai untuk memantau **jalur listrik AC/peralatan yang diukur**, bukan untuk mengukur tegangan DC pompa dosing. Pastikan tipe terminal PZEM dan CT sesuai unit yang dibeli.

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

# 4. Arsitektur sistem

## 4.1 Pembagian tugas dua ESP32

Pembagian kerja yang disarankan:

### ESP32 #1 — Water Quality Node
- Membaca modul pH.
- Membaca modul TDS.
- Membaca AM2301/DHT21 untuk suhu udara (°C) dan kelembapan relatif (%RH) di sekitar tanaman.
- Melakukan penyaringan sederhana (misalnya moving average) pada pembacaan yang sesuai.
- Mengirim nilai pH, TDS, suhu udara, kelembapan udara, status sensor, dan timestamp ke Raspberry Pi.
- Tidak mengendalikan pompa.

### ESP32 #2 — Utility & Dosing Node
- Menghitung pulsa flow sensor YF-S201.
- Membaca PZEM-004T melalui UART.
- Menerima perintah dosing dari Raspberry Pi.
- Mengendalikan pompa peristaltik melalui MOSFET/driver.
- Memiliki batas waktu maksimum pompa menyala dan kondisi fail-safe.

### Raspberry Pi 5 — Local Server
- Menjalankan broker MQTT (Mosquitto).
- Menjalankan backend/flow logic (misalnya Node-RED).
- Menyimpan data (misalnya SQLite untuk awal; InfluxDB jika ingin time-series lebih serius).
- Menyajikan dashboard melalui browser di jaringan lokal.
- Menjalankan aturan alarm dan dosing.
- Menyimpan log perintah pompa dan hasil sensor.

## 4.2 Diagram arsitektur

```text
      PROBE pH E201-C       PROBE TDS             AM2301 / DHT21
             |                  |                       |
      Modul PH-Sensor     Modul TDS V1.0          Suhu & Kelembapan
             |                  |                    Udara
             |                  |                       |
             v                  v                       v
       +----------------------------------------------------+
       |                    ESP32 #1                       |
       |                Water Quality Node                 |
       |       pH + TDS + Suhu Udara + Kelembapan Udara     |
       +----------------------------------------------------+
                              | Wi-Fi / MQTT
                              |
                              v
+----------------------------------------------------------+
|                     RASPBERRY PI 5                       |
|                                                          |
|  MQTT Broker (Mosquitto)                                 |
|  Backend / Flow (Node-RED)                               |
|  Database (SQLite / InfluxDB)                            |
|  Dashboard (Node-RED Dashboard)                          |
|  Alarm + aturan dosing                                   |
+----------------------------------------------------------+
                              ^                 |
                              | Wi-Fi / MQTT    | Perintah dosing
                              |                 v
                       +--------------------------+
                       |         ESP32 #2         |
                       |     Flow + PZEM + Pump   |
                       +--------------------------+
                          ^       ^         |
                          |       |         v
                       YF-S201  PZEM     MOSFET/Driver
                        Flow     AC           |
                       Sensor   Meter         v
                                          Pompa dosing
```

**Alur data ESP32 #1:** modul pH dan TDS mengirim data kualitas larutan, sedangkan AM2301 mengirim suhu serta kelembapan udara di sekitar tanaman. Ketiga data sensor tersebut diteruskan melalui Wi-Fi/MQTT ke Raspberry Pi 5. AM2301 tidak dicelupkan ke tandon dan tidak mengukur suhu air.

Koneksi ESP32 ke Raspberry Pi menggunakan Wi-Fi pada jaringan lokal. Raspberry Pi tidak harus terhubung ke internet agar dashboard lokal dan MQTT berjalan. Untuk akses dari luar jaringan rumah/lab, diperlukan pengaturan jaringan tambahan; itu bukan bagian dari rancangan dasar ini.

# 5. Rancangan wiring

## 5.1 Aturan umum sebelum wiring

1. Semua perangkat harus dalam kondisi mati saat memasang kabel.
2. Satukan GND antara ESP32 dan modul sensor DC yang memakai referensi sinyal yang sama.
3. Jangan mengalirkan arus motor pompa melalui pin 3V3/5V ESP32.
4. Gunakan catu daya pompa terpisah yang sesuai, lalu kendalikan pompa menggunakan MOSFET/driver.
5. Ukur semua tegangan keluaran modul dengan multimeter sebelum menghubungkannya ke GPIO.
6. Pisahkan jalur AC 220 V dari rangkaian ESP32, sensor, dan kabel sinyal.
7. PZEM terhubung ke sistem AC berbahaya. Pemasangan terminal AC/CT harus dilakukan oleh orang yang kompeten, dengan enclosure tertutup dan proteksi yang sesuai. Jangan merakit bagian AC di breadboard.

## 5.2 Wiring ESP32 #1 — pH, TDS, dan AM2301

Tambahan wiring AM2301 (contoh pin untuk ESP32 klasik; sesuaikan bila board yang dipakai ESP32-C3 atau varian lain):

| AM2301 | ESP32 #1 | Keterangan |
|---|---|---|
| VCC | 3V3 | Gunakan tegangan sesuai label/datasheet modul |
| GND | GND | Ground bersama |
| DATA | GPIO27 (contoh) | Pin digital; gunakan pull-up 4,7–10 kΩ ke 3,3 V jika belum tersedia pada modul |

Jangan menganggap GPIO27 wajib. Pastikan pin tersebut tersedia pada board dan tidak dipakai fungsi lain. Hindari memberi pull-up DATA ke 5 V karena GPIO ESP32 tidak toleran terhadap logika 5 V.


Rancangan pin sementara:

| Perangkat | Pin perangkat | ESP32 #1 | Keterangan |
|---|---|---|---|
| Modul pH | V+ | Catu sesuai modul | Verifikasi apakah 5 V atau tegangan lain |
| Modul pH | G | GND | Ground bersama |
| Modul pH | PO | GPIO34 / ADC | Hanya setelah dipastikan tegangan PO tidak melebihi 3,3 V |
| Modul pH | DO | Tidak disambungkan | Opsional untuk alarm ambang digital |
| Modul pH | TO | Tidak disambungkan | Fungsi dan level belum diverifikasi |
| TDS V1.0 | VCC | Sesuai spesifikasi modul | Listing menyebut 3,3–5,5 V |
| TDS V1.0 | GND | GND | Ground bersama |
| TDS V1.0 | OUT/analog (jika ada) | GPIO35 / ADC | Hanya jika versi modul benar-benar analog dan tegangan maksimum aman |

**Catatan penting TDS:** GPIO35 hanya contoh pin ADC untuk ESP32 klasik. Pada ESP32-C3, pemetaan pin ADC berbeda. Sesuaikan dengan tipe board yang benar-benar digunakan. Jangan gunakan tabel ini untuk menyambungkan konektor TDS yang belum diketahui labelnya.

### Pemeriksaan awal pH
- Sambungkan probe BNC ke konektor BNC modul pH.
- Beri catu sesuai spesifikasi modul.
- Ukur tegangan PO terhadap GND.
- Pastikan nilai tertinggi tetap dalam batas ADC ESP32.
- Lakukan kalibrasi memakai larutan buffer pH 4,00; 6,86/7,00; dan 9,18/10,00 sesuai standar buffer yang tersedia.
- Catat nilai ADC/tegangan untuk setiap buffer dan buat persamaan kalibrasi.

Jangan menganggap nilai ADC mentah sama dengan nilai pH. Diperlukan kalibrasi.

### Pemeriksaan awal TDS
- Pastikan probe terhubung ke port probe yang benar.
- Periksa label konektor output papan.
- Kalibrasi menggunakan larutan standar TDS/EC sesuai petunjuk modul.
- Hindari mengukur dalam wadah logam atau dekat sumber gangguan listrik.
- Jangan menaruh probe TDS dan probe pH saling bersentuhan.

## 5.3 Wiring ESP32 #2 — flow sensor

Rancangan untuk YF-S201:

| Kabel sensor (umum) | Sambungan |
|---|---|
| Merah | Catu DC sesuai sensor (misalnya 5 V jika sesuai unit) |
| Hitam | GND |
| Kuning | GPIO27 ESP32 #2 melalui pull-up 3,3 V bila diperlukan |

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

## 5.4 Wiring ESP32 #2 — PZEM-004T V4.0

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

## 5.5 Wiring pompa peristaltik 6 V

Pompa tidak boleh langsung dihubungkan ke GPIO.

Rangkaian low-side MOSFET yang disarankan:

```text
             +6 V DC
                |
                +-------------------- Pompa (+)
                                     Pompa (-)
                                        |
                                        +------ Drain MOSFET
                                               Source MOSFET
                                                   |
                                                  GND

ESP32 #2 GPIO26 ---- resistor gate 100-220 ohm ---- Gate MOSFET
                                                |
                                           pulldown 10k
                                                |
                                               GND

GND catu 6 V ------------------------------- GND ESP32 #2
```

Tambahkan diode flyback pada motor DC jika belum ada proteksi internal:
- Katoda (ujung bergaris) ke +6 V.
- Anoda ke sisi negatif pompa / drain MOSFET.

Gunakan MOSFET logic-level yang dapat aktif penuh dengan gate 3,3 V, atau modul driver yang spesifikasinya menyebut kompatibel dengan ESP32. Jangan memilih MOSFET hanya dari tulisan “logic level” tanpa melihat RDS(on) pada VGS 2,5–3,3 V.

Tambahkan sekering pada jalur suplai pompa sesuai arus aktual dan gunakan catu 6 V yang mampu memasok arus start motor. Listing 300 mA adalah angka nominal; ukur arus aktual ketika pompa berjalan dan saat mulai berputar.

## 5.6 Ringkasan pin sementara

| Board | GPIO | Fungsi |
|---|---:|---|
| ESP32 #1 | GPIO34 | Analog pH PO (ESP32 klasik; sesuaikan board) |
| ESP32 #1 | GPIO35 | Analog TDS (jika modul analog; sesuaikan board) |
| ESP32 #2 | GPIO27 | Pulsa flow sensor |
| ESP32 #2 | GPIO16 | RX UART dari TX PZEM (jika pin tersedia pada board) |
| ESP32 #2 | GPIO17 | TX UART ke RX PZEM (jika pin tersedia pada board) |
| ESP32 #2 | GPIO26 | Kendali gate MOSFET pompa |

Tabel pin ini adalah rancangan awal, bukan pinout final. Pastikan tipe board ESP32 yang digunakan. ESP32-C3 tidak memiliki pemetaan GPIO yang sama dengan ESP32 DevKit klasik.

# 6. Software yang digunakan

## 6.1 Pada ESP32
- Arduino IDE atau PlatformIO.
- Library MQTT: PubSubClient atau library MQTT sejenis.
- Library PZEM yang cocok dengan versi V4.0.
- Library sensor/ADC sesuai modul.
- NTP tidak wajib untuk operasi lokal; timestamp dapat diberikan server.

Tugas firmware:
- Membaca sensor secara berkala.
- Menyaring pembacaan yang berisik.
- Mengirim JSON melalui MQTT.
- Menerima perintah pompa.
- Memastikan pompa mati saat boot/reset.
- Menolak durasi pompa di atas batas maksimum.
- Mengirim status pompa: idle/running/done/error.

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
water/esp32_2/flow
water/esp32_2/pzem
water/esp32_2/pump/command
water/esp32_2/pump/status
water/system/alarm
```

Contoh payload kualitas air:
```json
{
  "ph": 6.8,
  "tds_ppm": 245,
  "air_temperature_c": 27.4,
  "air_humidity_rh": 72.5,
  "sensor_ok": true
}
```

Contoh payload flow:
```json
{
  "flow_l_min": 1.25,
  "volume_l": 8.4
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

Contoh perintah pompa:
```json
{
  "action": "dose",
  "duration_ms": 3000,
  "request_id": "dose-0001"
}
```

Contoh status pompa:
```json
{
  "state": "done",
  "duration_ms": 3000,
  "request_id": "dose-0001"
}
```

Angka payload hanya contoh format, bukan hasil pengukuran sebenarnya.

# 7. Dashboard: apa saja yang tampil?

Dashboard lokal dapat dibuka melalui browser HP/laptop yang terhubung ke jaringan yang sama dengan Raspberry Pi.

## 7.1 Halaman Overview
Kartu ringkasan:
- Suhu udara saat ini (°C).
- Kelembapan udara saat ini (%RH).
- pH saat ini.
- TDS saat ini (ppm).
- Debit air (L/menit).
- Volume air terakumulasi (L).
- Tegangan AC (V).
- Arus AC (A).
- Daya aktif (W).
- Energi (kWh).
- Status ESP32 #1 dan ESP32 #2.
- Status pompa dosing.

## 7.2 Halaman Water Quality
- Suhu udara (°C) dan kelembapan relatif (%RH) dari AM2301 pada kartu lingkungan atau panel terpisah.
- Grafik suhu dan kelembapan udara berdasarkan waktu.
- Status sensor AM2301: normal, data kedaluwarsa, atau sensor error.
- Gauge/angka pH.
- Gauge/angka TDS.
- Grafik pH berdasarkan waktu.
- Grafik TDS berdasarkan waktu.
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
- Tombol **Manual Dose**.
- Pilihan durasi terbatas.
- Tombol **Stop**.
- Status pompa: OFF / RUNNING / DONE / ERROR.
- Riwayat dosing: waktu, durasi, operator, alasan, hasil pembacaan setelah dosing.
- Sakelar mode manual/otomatis.
- Batas maksimum durasi dan jeda antar-dosing.

Untuk keselamatan, tombol manual tidak boleh mengaktifkan pompa tanpa batas waktu. ESP32 harus memiliki timeout lokal sehingga pompa tetap mati walaupun koneksi MQTT terputus.

## 7.6 Halaman Alarm dan Log
Contoh alarm:
- pH di bawah/di atas ambang.
- TDS di luar rentang konfigurasi.
- Tidak ada data dari ESP32.
- Sensor gagal dibaca.
- Flow tidak terdeteksi.
- PZEM terputus.
- Pompa berjalan terlalu lama.
- Perintah dosing gagal atau tidak mendapat konfirmasi.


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
| Target TDS minimum/maksimum | Diisi setelah kalibrasi | Bergantung pada fase, AB Mix, dan skala ppm alat |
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

Rancangan logika prototipe:

```text
BACA pH dan TDS
        |
Periksa validitas sensor
        |
Apakah mode otomatis aktif?
   | Tidak
   +----> hanya tampilkan data dan alarm
   |
  Ya
   |
Apakah pH di luar batas yang dikonfigurasi?
   | Tidak
   +----> tidak dosing
   |
  Ya
   |
Periksa interlock:
- data sensor masih baru?
- pompa tidak sedang berjalan?
- jeda dosing sudah lewat?
- batas harian belum terlampaui?
- flow/tangki dalam kondisi yang diizinkan?
   |
   v
Kirim perintah dosing dengan durasi terbatas
   |
ESP32 menjalankan pompa dan timeout lokal
   |
Pompa mati
   |
Tunggu pencampuran
   |
Baca ulang sensor
   |
Simpan hasil dan log
```

Ketentuan minimum:
- Mulai dari mode manual dan air uji, bukan cairan kimia berbahaya.
- Gunakan dosis kecil dan terukur.
- Jangan melakukan dosing berulang sebelum air tercampur dan sensor stabil.
- Batasi durasi tiap aktivasi dan jumlah aktivasi per jam/hari.
- Sediakan tombol stop fisik atau pemutus daya pompa.
- Jika sensor error atau data kedaluwarsa, dosing otomatis harus dinonaktifkan.
- Dosing otomatis baru boleh dipakai setelah kalibrasi dan uji hubungan dosis terhadap perubahan pH.

# 9. Tahapan pengerjaan dari nol sampai alat jadi

## Tahap 1 — Inventarisasi dan identifikasi
1. Catat tipe pasti kedua board ESP32: ESP32 DevKit, ESP32-C3, atau tipe lain.
2. Foto jelas kedua sisi modul pH.
3. Foto jelas konektor/pin TDS Meter V1.0.
4. Foto terminal PZEM dan label versinya.
5. Pastikan kabel YF-S201 dan pompa sesuai spesifikasi.
6. Tentukan catu daya yang akan digunakan.

**Output:** daftar komponen final dan pinout yang sudah terverifikasi.

## Tahap 2 — Uji setiap sensor secara terpisah
1. Uji AM2301 dan bandingkan suhu/kelembapannya dengan alat ukur referensi pada lokasi yang sama.
2. Uji modul pH tanpa menghubungkan ke sistem lain.
3. Ukur tegangan PO terhadap GND.
4. Uji TDS sesuai antarmuka modul.
5. Uji flow sensor dengan air mengalir dan hitung pulsa.
6. Uji PZEM pada instalasi AC yang aman oleh teknisi kompeten.
7. Catat hasil dan kondisi pengujian.

**Output:** setiap sensor dapat dibaca secara mandiri.

## Tahap 3 — Uji kendali pompa
1. Gunakan catu 6 V terpisah.
2. Hubungkan pompa melalui MOSFET/driver.
3. Uji ON/OFF dengan durasi singkat.
4. Ukur arus saat start dan saat berjalan.
5. Pastikan pompa mati saat ESP32 restart.
6. Uji timeout jika perintah STOP tidak datang.

**Output:** pompa dapat dikendalikan secara aman.

## Tahap 4 — Firmware ESP32
- ESP32 #1: baca pH, TDS, dan AM2301; kalibrasi pH/TDS, verifikasi suhu/kelembapan AM2301, filter pembacaan, lalu kirim MQTT.
- ESP32 #2: baca flow dan PZEM, kendalikan pompa, terima MQTT.
- Tambahkan status online/offline dan watchdog.
- Uji setiap node tanpa dashboard terlebih dahulu.

**Output:** dua ESP32 mengirim data ke broker dan menerima perintah.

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
- Uji data pH/TDS berubah ketika sampel diganti.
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
- Uji debit pompa peristaltik dengan menimbang/mengukur volume cairan yang keluar selama durasi tertentu.

**Output:** faktor kalibrasi terdokumentasi dan nilai dashboard dapat dipertanggungjawabkan.

# 10. Simulasi sebelum merakit

## 10.1 Wokwi
Gunakan Wokwi untuk menguji:
- Logika ESP32.
- Pembacaan ADC tiruan untuk pH/TDS.
- Perhitungan pulsa flow sensor menggunakan input digital/pulse generator yang disimulasikan.
- Logika timeout pompa menggunakan LED sebagai pengganti driver motor.
- Koneksi MQTT jika konfigurasi simulasi mendukung broker yang dapat dijangkau.

Tidak semua modul fisik (khususnya PZEM, papan pH tertentu, dan TDS Meter V1.0) tersedia sebagai komponen Wokwi yang identik. Karena itu, simulasi Wokwi hanya menguji **logika dan alur data**, bukan membuktikan akurasi sensor fisik.

## 10.2 Simulasi data dashboard
Sebelum sensor asli terpasang, Node-RED dapat menerima payload uji yang dikirim berkala. Contoh data:
- pH: 7,0 lalu 6,2.
- TDS: 180 lalu 260 ppm.
- Flow: 0 lalu 1,2 L/menit.
- PZEM: 220 V dan 80 W.
- Pompa: OFF lalu RUNNING selama 3 detik lalu DONE.

Data ini adalah **data dummy** untuk menguji tampilan. Dashboard harus menandainya sebagai SIMULASI agar tidak tertukar dengan data sensor asli.

## 10.3 Simulasi skenario lengkap
1. Jalankan broker MQTT di Raspberry Pi.
2. Jalankan Node-RED.
3. Kirim data dummy dari ESP32/simulator.
4. Pastikan kartu dashboard berubah.
5. Ubah nilai pH dummy melewati ambang.
6. Pastikan alarm muncul.
7. Aktifkan mode simulasi dosing.
8. Server mengirim perintah ke ESP32 #2.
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
| tds | 245 | ppm |
| flow | 1,25 | L/menit |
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

- [ ] Tipe board kedua ESP32 sudah diketahui.
- [ ] Tegangan catu modul pH sudah dipastikan.
- [ ] Tegangan output PO pH sudah diukur dan aman untuk ADC.
- [ ] Pin TDS sudah diverifikasi dari tulisan PCB/datasheet.
- [ ] Tipe antarmuka PZEM dan pin TTL sudah dipastikan.
- [ ] Instalasi AC PZEM aman, tertutup, dan diperiksa teknisi kompeten.
- [ ] Output flow sensor aman untuk GPIO 3,3 V.
- [ ] Pompa memakai catu 6 V terpisah.
- [ ] Pompa dikendalikan MOSFET/driver, bukan GPIO langsung.
- [ ] Diode flyback/proteksi motor tersedia.
- [ ] Pompa memiliki timeout lokal.
- [ ] Semua GND sinyal DC yang perlu sudah tersambung bersama.
- [ ] Kabel AC dipisahkan dari kabel sinyal.
- [ ] Mode dosing otomatis masih OFF saat commissioning.
- [ ] Dashboard membedakan data dummy dan data asli.

# 13. Hal yang masih harus dipastikan agar wiring final tidak salah

Berdasarkan foto dan keterangan yang ada, hal berikut belum dapat dipastikan dengan aman:

1. **Tipe ESP32 #1 dan ESP32 #2.** Apakah keduanya ESP32 DevKit klasik atau ESP32-C3? Ini menentukan GPIO dan ADC.
2. **Pin TDS Meter V1.0.** Foto belum memperlihatkan label pin secara cukup jelas. Perlu foto sisi konektor dan sisi komponen yang fokus.
3. **Tegangan dan susunan pin modul pH.** Enam pin disebut TO, DO, PO, G, G, V+, tetapi tegangan catu dan level PO perlu diukur.
4. **PZEM V4.0.** Perlu foto terminal sisi AC, CT, dan konektor TTL agar pemetaan kabel sesuai varian.
5. **Catu daya sistem.** Tegangan dan kapasitas adaptor untuk ESP32, Raspberry Pi 5, sensor, serta pompa perlu ditetapkan.
6. **Jenis cairan dosing dan volume tangki.** Ini wajib diketahui sebelum menentukan dosis, durasi pompa, dan aturan otomatis.

Jangan menganggap rancangan pin sementara pada dokumen ini sebagai instruksi final untuk menyambungkan semua kabel. Khusus TDS dan PZEM, verifikasi pinout dulu.

# 14. Rencana pengembangan bertahap

**Versi 1 — Monitoring**
- pH, TDS, flow, dan PZEM terbaca.
- Data tampil di dashboard lokal.
- Database menyimpan histori.
- Belum ada dosing otomatis.

**Versi 2 — Manual dosing**
- Tombol manual pada dashboard.
- Durasi pompa dibatasi.
- Status dan log dosing tercatat.
- Ada tombol stop dan timeout lokal.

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

Alat ini bekerja sebagai satu sistem terintegrasi: **ESP32 #1 membaca kualitas air, ESP32 #2 membaca aliran dan listrik sekaligus mengendalikan pompa dosing, sedangkan Raspberry Pi 5 menjadi server lokal yang menyimpan data, menjalankan logika, dan menampilkan dashboard.**

Alur sederhananya:

```text
SENSOR -> ESP32 -> MQTT -> RASPBERRY PI 5 -> DATABASE -> DASHBOARD
                                  |
                                  +---- perintah dosing ----> ESP32 #2 -> DRIVER -> POMPA
```

Mulai dari monitoring terlebih dahulu. Setelah pembacaan sensor stabil dan terkalibrasi, lanjutkan ke kendali pompa manual, kemudian semi-otomatis, dan terakhir otomatis. Ini membuat proses pengembangan lebih mudah diuji dan mengurangi risiko salah dosing atau kerusakan komponen.


# 15. Studi kasus pengujian pertama: budidaya pakcoy hidroponik

## 15.1 Tujuan studi kasus

Pengujian pertama menggunakan **pakcoy (Brassica rapa subsp. chinensis)** sebagai tanaman uji. Pakcoy dipilih karena mudah diperoleh, relatif cepat tumbuh, cocok untuk sistem hidroponik skala kecil, dan memungkinkan pengamatan perubahan kualitas larutan nutrisi selama satu siklus budidaya.

Studi kasus ini menguji kemampuan sistem untuk:
- membaca pH dan TDS secara berkala;
- memantau sirkulasi air melalui flow sensor;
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
| Sensor TDS | TDS Meter V1.0 + probe |
| Flow sensor | YF-S201 pada jalur yang sesuai |
| Pompa dosing | Peristaltik 6 V untuk cairan dosis yang kompatibel |
| Server | Raspberry Pi 5, berjalan lokal |
| Kontrol | Dua ESP32 sesuai pembagian tugas pada arsitektur |

Jaga tandon tetap tertutup tetapi mudah diakses untuk pengambilan sampel dan perawatan. Pasang sensor pada titik yang representatif, tidak tepat di keluaran pompa dosing. Pastikan larutan tercampur sebelum pembacaan digunakan untuk keputusan dosing.

## 15.3 Profil awal Pakcoy

Buat satu profil bernama `Pakcoy - Percobaan 01`.

| Parameter profil | Setelan awal |
|---|---|
| Tanaman | Pakcoy |
| Varietas | Catat varietas benih yang benar-benar digunakan |
| Metode | DFT/NFT (pilih salah satu dan jangan berubah selama percobaan) |
| pH target | 5,5–6,5 sebagai rentang awal |
| TDS | Tentukan berdasarkan AB Mix, fase tanaman, dan skala meter |
| Fase | Semai / adaptasi / vegetatif / pembesaran |
| Mode awal | Monitoring-only dan dosing manual |
| Zona | Tandon A |
| Status | Aktif |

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
5. Kalibrasi/periksa sensor TDS menggunakan larutan standar yang sesuai.
6. Pastikan flow sensor menunjukkan pulsa saat air mengalir dan nol/tidak ada aliran saat pompa berhenti.
7. Jalankan sistem tanpa dosing dan simpan data baseline.
8. Pastikan nilai di dashboard sesuai dengan pembacaan alat pembanding dalam toleransi yang ditetapkan.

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
5. Rekam pH, TDS, status aliran, dan data listrik pada interval tetap, misalnya setiap 1 menit untuk telemetri dan ringkasan per 15 menit.
6. Catat pengamatan tanaman setiap hari: jumlah daun, tinggi tanaman, warna daun, kondisi akar, dan gejala yang terlihat.
7. Catat setiap penambahan air/nutrisi, penggantian larutan, pembersihan, atau gangguan pompa.

### Tahap D — Uji dosing secara bertahap

1. Ukur debit aktual pompa peristaltik dengan menampung cairan selama durasi tertentu. Ulangi minimal tiga kali.
2. Hitung rata-rata mL/detik atau mL/menit dan variasinya.
3. Uji pompa dengan air bersih terlebih dahulu, bukan langsung dengan cairan koreksi.
4. Verifikasi bahwa perintah dosis memiliki batas durasi, batas volume per siklus, jeda pencampuran, dan tombol berhenti darurat.
5. Untuk percobaan awal, operator menyetujui setiap dosis (manual-confirmation).
6. Setelah hasil kalibrasi dan prosedur keselamatan tervalidasi, uji mode otomatis pada larutan uji terpisah terlebih dahulu.
7. Jangan menambahkan nutrisi AB Mix pekat langsung ke area probe. Pastikan cairan tercampur sebelum pembacaan ulang.
8. Simpan nilai sebelum dosing, jenis cairan, volume/durasi, operator, waktu, dan nilai sesudah pencampuran.

Pompa peristaltik pada foto memiliki spesifikasi listing 4–6 VDC, rekomendasi 6 V, sekitar 300 mA, dan 20–60 mL/menit. Angka debit listing hanya perkiraan. Debit nyata wajib diukur menggunakan selang, cairan, dan tegangan yang benar-benar dipakai.

### Tahap E — Evaluasi akhir

Pada akhir siklus, kumpulkan:
- persentase waktu pH berada dalam rentang target;
- tren TDS dan catatan penyesuaian nutrisi;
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
- TDS berada pada rentang hasil kalibrasi untuk fase saat ini.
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
| TDS_ppm | 900 |
| air_temperature_c | 27,5 (contoh) |
| air_humidity_rh | 70 (contoh) |
| TDS_scale | 500 atau 700 |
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
1. Semua sensor yang digunakan dapat dibaca dan diuji; sensor pH/TDS dikalibrasi sesuai prosedur, sedangkan AM2301 diverifikasi terhadap alat ukur referensi.
2. Data dari dua ESP32 masuk ke Raspberry Pi 5 melalui jaringan lokal.
3. Dashboard menampilkan data aktual dan timestamp.
4. Data historis tersimpan dan dapat ditampilkan sebagai grafik.
5. Plant Profile Management dapat membuat, mengedit, memilih, dan menyimpan profil Pakcoy.
6. Pergantian fase memperbarui target monitoring dan tercatat di log.
7. Dosing hanya berjalan saat diizinkan dan semua interlock terpenuhi.
8. Alarm aliran berhenti dan sensor offline dapat diuji.
9. Hasil pengukuran sensor dibandingkan dengan alat pembanding.
10. Catatan pertumbuhan pakcoy dapat diekspor untuk analisis.

