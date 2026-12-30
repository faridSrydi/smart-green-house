# Panduan Lengkap Wiring Smart Greenhouse (Final Aktif)

Dokumen ini berisi **skema pengkabelan (wiring) lengkap dan aktual** yang sinkron 100% dengan firmware terbaru pada proyek Smart Greenhouse (Studi Kasus Hidroponik Pakcoy — *Decision Support System Berbasis Life Cycle Assessment*).

- **Firmware ESP32 #1:** `v1.4.1` ([config.h](../firmware/arduino_ide/esp32_1_water_dosing/config.h)) — Water Quality, Flow, 3× Pompa Dosing (MOSFET D4184), 3× Pilot Lamp 12 V (IRLZ44N), LCD I2C 16×2, Buzzer Nokia.
- **Firmware ESP32 #2:** `v1.2.1` ([config.h](../firmware/arduino_ide/esp32_2_pzem_electric/config.h)) — Electrical Monitoring (PZEM-004T V4.0 + CT), LCD I2C 16×2, Buzzer Nokia.
- **Server Lokal:** Raspberry Pi 5 / Laptop Windows (koneksi **Kabel Data USB** dan/atau **Wi-Fi MQTT**).

---

## Arsitektur Singkat

```text
+-------------------------------------------------------------------+
|                     RASPBERRY PI 5 / SERVER LOKAL                 |
|        FastAPI + SQLite + Mosquitto MQTT + Dashboard PWA          |
+-----------------------+--------------------------+----------------+
                        | USB / Wi-Fi MQTT         | USB / Wi-Fi MQTT
                        v                          v
+---------------------------------------+  +------------------------+
|  ESP32 #1 (DevKit V1 30-pin)          |  |  ESP32 #2              |
|  - pH (PH-4502C)       -> GPIO34      |  |  - PZEM-004T V4.0      |
|  - TDS #1 (V1.0)       -> GPIO35      |  |    RX2/TX2 -> 16 / 17  |
|  - TDS #2 (V1.0)       -> GPIO32      |  |  - LCD I2C -> 21 / 22  |
|  - AM2301 / DHT21      -> GPIO27      |  |  - Buzzer  -> GPIO18   |
|  - Flow YF-S201        -> GPIO14      |  +------------------------+
|  - LCD I2C 16x2        -> GPIO21 / 22 |
|  - Buzzer Pasif (NPN)  -> GPIO18      |
|  - 3x MOSFET D4184     -> 25, 26, 33  |
|  - 3x Pilot Lamp 12V   -> 13, 19, 23  |
+---------------------------------------+
```

---

## 1. ESP32 #1 — Water Quality, Flow, Dosing & Pilot Lamp

**Board:** ESP32 DevKit V1 (30-pin).  
**Total GPIO terpakai:** 14 GPIO (seluruh pin bebas bentrok dan aman saat boot).

### 1.1 Tabel Ringkasan Pinout ESP32 #1

| GPIO ESP32 #1 | Komponen / Modul | Pin pada Modul | Tegangan Modul | Fungsi / Keterangan |
|---:|---|---|---|---|
| **GPIO34** | Modul pH (PH-4502C) | `PO` | `5 V` (`V+`) | ADC1 pembacaan pH (keluaran `PO` wajib ≤ `3,3 V`) |
| **GPIO35** | Modul TDS #1 (V1.0) | `A` / `OUT` | `3,3 V` (atau `5 V`) | ADC1 pembacaan TDS Kanal 1 (`0–2,3 V`) |
| **GPIO32** | Modul TDS #2 (V1.0) | `A` / `OUT` | `3,3 V` (atau `5 V`) | ADC1 pembacaan TDS Kanal 2 (`0–2,3 V`) |
| **GPIO27** | AM2301 / DHT21 | `DATA` (kuning) | `3,3 V` (atau `5 V`) | Suhu & kelembapan udara |
| **GPIO14** | Flow Sensor YF-S201 | `PULSE` (kuning) | `5 V` | Input interrupt pulsa aliran air (pull-up ke `3,3 V`) |
| **GPIO21** | Layar LCD I2C 16×2 | `SDA` | `5 V` | Hardware I2C (`0x27` / auto-detect `0x3F`) |
| **GPIO22** | Layar LCD I2C 16×2 | `SCL` | `5 V` | Hardware I2C |
| **GPIO18** | Buzzer Pasif (via NPN) | Base NPN (via `1 kΩ`) | `5 V` / `3,3 V` | Nada dering Nokia saat menyala & bunyi konfirmasi |
| **GPIO25** | Modul MOSFET D4184 #1 | `PWM` | Pompa `6 V DC` | Driver Pompa **Nutrisi A** (`Active-HIGH`: `HIGH = ON`) |
| **GPIO26** | Modul MOSFET D4184 #2 | `PWM` | Pompa `6 V DC` | Driver Pompa **Nutrisi B** (`Active-HIGH`: `HIGH = ON`) |
| **GPIO33** | Modul MOSFET D4184 #3 | `PWM` | Pompa `6 V DC` | Driver Pompa **pH Down** (`Active-HIGH`: `HIGH = ON`) |
| **GPIO13** | MOSFET IRLZ44N #1 | Gate (via `220 Ω`) | Lampu `12 V DC` | Pilot Lamp **Merah** — indikator Pompa **pH Down** |
| **GPIO19** | MOSFET IRLZ44N #2 | Gate (via `220 Ω`) | Lampu `12 V DC` | Pilot Lamp **Kuning** — indikator Pompa **Nutrisi A** |
| **GPIO23** | MOSFET IRLZ44N #3 | Gate (via `220 Ω`) | Lampu `12 V DC` | Pilot Lamp **Hijau** — indikator Pompa **Nutrisi B** |

---

### 1.2 Detail Wiring per Modul (ESP32 #1)

#### A. Sensor pH (Modul PH-4502C + Probe BNC E201-C)

| Pin Modul pH | Sambungkan Ke | Keterangan |
|---|---|---|
| Konektor BNC | Probe pH E201-C | Pasang lurus, dorong, lalu putar cincin pengunci searah jarum jam hingga terkunci |
| `V+` | `5 V` (`VIN` / Adaptor 5 V) | Catu daya modul pengondisi pH |
| `G` (GND) | `GND` ESP32 #1 | Ground bersama (kedua pin `G` terhubung internal; cukup sambungkan salah satu atau keduanya) |
| `PO` | **GPIO34** | Keluaran analog pH (pastikan diukur multimeter ≤ `3,3 V`) |
| `DO` | *Tidak disambungkan* | Output komparator digital (tidak dipakai) |
| `TO` | *Tidak disambungkan* | Output suhu internal modul (tidak dipakai) |

> **Catatan Kalibrasi:** Putar trimpot offset biru (dekat konektor BNC) saat probe dicelup ke larutan buffer netral (`pH 6,86` / `7,00` atau air mineral pembanding) untuk menyelaraskan pembacaan. Jangan biarkan ujung bola kaca probe kering.

---

#### B. 2× Sensor TDS (Modul TDS Meter V1.0 + 2 Probe Terpisah)

| Modul | Pin Modul | Sambungkan Ke | Keterangan |
|---|---|---|---|
| **TDS #1** | `VCC` / `+` | `3,3 V` ESP32 *(disarankan)* atau `5 V` | `3,3 V` membuat batas tegangan sinyal lebih aman |
| **TDS #1** | `GND` / `-` | `GND` ESP32 #1 | Ground bersama |
| **TDS #1** | `A` / `OUT` | **GPIO35** | Sinyal analog `0–2,3 V` |
| **TDS #1** | Konektor 2-pin Probe | Probe TDS #1 | Satu probe khusus untuk satu modul |
| **TDS #2** | `VCC` / `+` | `3,3 V` ESP32 *(disarankan)* atau `5 V` | Sama seperti TDS #1 |
| **TDS #2** | `GND` / `-` | `GND` ESP32 #1 | Ground bersama |
| **TDS #2** | `A` / `OUT` | **GPIO32** | Sinyal analog `0–2,3 V` |
| **TDS #2** | Konektor 2-pin Probe | Probe TDS #2 | Jangan menukar probe setelah dikalibrasi |

---

#### C. Sensor Suhu & Kelembapan Udara (AM2301 / DHT21)

| Kabel AM2301 | Sambungkan Ke | Keterangan |
|---|---|---|
| Merah (`VCC`) | `3,3 V` (atau `5 V` sesuai spesifikasi unit) | Disarankan `3,3 V` agar level `DATA` langsung aman untuk ESP32 |
| Hitam (`GND`) | `GND` ESP32 #1 | Ground bersama |
| Kuning (`DATA`) | **GPIO27** | Jika sensor kabel telanjang (tanpa PCB breakout), pasang resistor pull-up `4,7 kΩ–10 kΩ` antara `DATA` dan `3,3 V` |

> **Catatan:** AM2301 adalah sensor **udara**, bukan sensor celup air.

---

#### D. Flow Sensor (YF-S201)

| Kabel YF-S201 | Sambungkan Ke | Keterangan |
|---|---|---|
| Merah (`VCC`) | `5 V` | Tegangan kerja Hall-effect sensor (`3,5–24 V DC`) |
| Hitam (`GND`) | `GND` ESP32 #1 | Ground bersama |
| Kuning (`PULSE`) | **GPIO14** | Output open-collector → pasang resistor pull-up `4,7 kΩ–10 kΩ` ke **`3,3 V`** *(jangan pull-up ke 5 V)* |

---

#### E. Layar LCD I2C 16×2 (Backpack 4-Pin)

| Pin Backpack I2C | Sambungkan Ke | Keterangan |
|---|---|---|
| `VCC` | `5 V` (`VIN` / Adaptor 5 V) | Layar 16×2 butuh 5 V agar kontras karakter jelas |
| `GND` | `GND` ESP32 #1 | Ground bersama |
| `SDA` | **GPIO21** | Jalur data I2C |
| `SCL` | **GPIO22** | Jalur clock I2C |

> **Tips Layar Biru Puder / Kotak Penuh:** Putar trimpot biru kecil di belakang papan backpack I2C menggunakan obeng minus kecil sampai teks terlihat tajam. Firmware otomatis mendeteksi alamat `0x27` maupun `0x3F`.

---

#### F. Buzzer Pasif (Transistor NPN + Resistor 1 kΩ)

Dipakai untuk memainkan **nada dering Nokia** saat menyala serta bunyi konfirmasi dosing / `STOP ALL`.

```text
5 V (atau 3,3 V) ─────────── (+) Buzzer Pasif (-) ───► Collector (C) NPN
GPIO18 ─── [ 1 kΩ ] ─────────────────────────────────► Base (B)      NPN
GND ESP32 ───────────────────────────────────────────► Emitter (E)   NPN
```

- **Transistor NPN yang cocok:** `2N2222`, `BC547`, `S8050`, atau `2N3904` *(cek datasheet urutan kaki E-B-C sesuai seri yang dipakai)*.
- Jangan menyambungkan buzzer langsung ke GPIO tanpa transistor agar pin ESP32 tidak kelebihan arus.

---

#### G. 3× Pompa Dosing 6 V DC via 3× Modul MOSFET D4184

Logika firmware: **`RELAY_ACTIVE_LOW = false`** (`HIGH = ON`, `LOW = OFF`).  
Setiap modul MOSFET D4184 memiliki 6 terminal: sisi sinyal (`PWM`, `GND`) dan sisi beban (`VIN+`, `VIN-`, `OUT+`, `OUT-`).

| Kanal Pompa | `PWM` (ke ESP32 #1) | `GND` Sinyal | `VIN+` & `VIN-` | `OUT+` & `OUT-` |
|---|---|---|---|---|
| **Nutrisi A** | **GPIO25** | `GND` ESP32 | `+6 V` / `-6 V` Adaptor Pompa | Pompa A `(+)` / `(-)` |
| **Nutrisi B** | **GPIO26** | `GND` ESP32 | `+6 V` / `-6 V` Adaptor Pompa | Pompa B `(+)` / `(-)` |
| **pH Down** | **GPIO33** | `GND` ESP32 | `+6 V` / `-6 V` Adaptor Pompa | Pompa pH Down `(+)` / `(-)` |

**Skema per Kanal + Dioda Flyback (1N4007 / 1N5819):**

```text
                  +-----------------------+
GPIO (25/26/33) ->| PWM              OUT+ |---+---> (+) Pompa 6V
                  |                       |   |        |
GND ESP32 ------->| GND    MOSFET D4184   | [|<] Dioda Flyback (garis katoda ke OUT+)
                  |                       |   |        |
Adaptor +6 V ---->| VIN+             OUT- |---+---> (-) Pompa 6V
Adaptor -6 V ---->| VIN-                  |
                  +-----------------------+
```

- **Posisi Dioda Flyback (wajib untuk keamanan jangka panjang):** Pasang **paralel terbalik** langsung di terminal pompa / terminal `OUT+` & `OUT-`:
  - Ujung **bergaris (Katoda)** → ke **`OUT+` / Pompa `(+)`**
  - Ujung **polos (Anoda)** → ke **`OUT-` / Pompa `(-)`**
- Gunakan adaptor khusus pompa (`6 V DC`, disarankan minimal `2 A`) terpisah dari jalur 5 V ESP32.

---

#### H. 3× Pilot Lamp 12 V DC via 3× MOSFET IRLZ44N

Urutan kaki **IRLZ44N** dilihat dari depan (sisi tulisan menghadap kita, kiri ke kanan):  
`Pin 1 = Gate (G)` | `Pin 2 = Drain (D)` *(tengah & tab logam belakang)* | `Pin 3 = Source (S)`.

**Pemetaan Warna & Fungsi di Firmware:**

| Warna Lampu | GPIO ESP32 #1 | Fungsi saat Operasi | Fungsi saat Boot (Menyala) |
|---|---:|---|---|
| **Merah** | **GPIO13** | Menyala saat Pompa **pH Down** aktif | Menyala bergantian (Merah → Kuning → Hijau) mengikuti irama nada dering **Nokia**, lalu kedip bersama di nada akhir & padam |
| **Kuning** | **GPIO19** | Menyala saat Pompa **Nutrisi A** aktif | idem |
| **Hijau** | **GPIO23** | Menyala saat Pompa **Nutrisi B** aktif | idem |

**Skema Low-Side Switch per Lampu (buat 3 rangkaian identik):**

```text
Adaptor 12 V (+) ───────────────────────────► (+) Pilot Lamp 12 V
                                                  (-) Pilot Lamp 12 V ───► Drain (D, tengah) IRLZ44N

GPIO (13/19/23) ── [ 220 Ω ] ──┬────────────► Gate (G, kiri) IRLZ44N
                               │
                            [ 1 kΩ ]  (pull-down: pastikan lampu MATI saat boot)
                               │
GND Bersama ───────────────────┴────────────► Source (S, kanan) IRLZ44N
(GND ESP32 + Negatif Adaptor 12 V)
```

> **Peringatan Penting 12 V:**
> 1. Jalur **`+12 V`** hanya boleh masuk ke kaki `(+)` Pilot Lamp — **jangan pernah menyentuh pin ESP32**.
> 2. Jalur **`-12 V` (negatif adaptor 12 V)** **wajib disatukan** ke **GND ESP32 #1** (*Common GND*) agar sinyal Gate `3,3 V` memiliki referensi yang sama.
> 3. Resistor `1 kΩ` dipasang antara jalur Gate (atau sisi GPIO) ke GND agar MOSFET tidak mengambang saat ESP32 restart.

---

## 2. ESP32 #2 — Electrical Monitoring Node (PZEM-004T V4.0)

**Board:** ESP32 DevKit (khusus monitoring listrik AC; tidak mengendalikan pompa).  
**Total GPIO terpakai:** 5 GPIO.

### 2.1 Tabel Ringkasan Pinout ESP32 #2

| GPIO ESP32 #2 | Komponen / Modul | Pin pada Modul | Keterangan |
|---:|---|---|---|
| **GPIO16** (`RX2`) | PZEM-004T V4.0 | `TX` | **Disilang** (`RX2` ESP32 ← `TX` PZEM) |
| **GPIO17** (`TX2`) | PZEM-004T V4.0 | `RX` | **Disilang** (`TX2` ESP32 → `RX` PZEM) |
| **GPIO21** | Layar LCD I2C 16×2 | `SDA` | Hardware I2C (`0x27` / `0x3F`) |
| **GPIO22** | Layar LCD I2C 16×2 | `SCL` | Hardware I2C |
| **GPIO18** | Buzzer Pasif (via NPN) | Base NPN (via `1 kΩ`) | Nada dering Nokia saat menyala |

### 2.2 Detail Wiring PZEM-004T V4.0

#### Sisi TTL (Tegangan Rendah — ke ESP32 #2)

| Pin TTL PZEM | Sambungkan Ke | Catatan |
|---|---|---|
| `5V` | `3,3 V` ESP32 *(disarankan bila optocoupler PZEM merespons)* atau `5 V` | Jika diberi `5 V`, pastikan jalur `TX` PZEM → `GPIO16` memakai level shifter / pembagi tegangan agar aman `3,3 V` |
| `GND` | `GND` ESP32 #2 | Ground sisi TTL |
| `TX` | **GPIO16** (`RX2`) | Wajib silang |
| `RX` | **GPIO17** (`TX2`) | Wajib silang |

#### Sisi AC 220 V & CT (TEGANGAN TINGGI — BERBAHAYA!)

```text
Stop Kontak PLN 220V
  ├── Fasa (L) ──┬──► Terminal AC 1 (L) PZEM ──┐
  │              └──► [ Jepit CT di 1 kabel L ini saja ] ──► Beban AC (Pompa Sirkulasi / Panel)
  └── Netral (N) ────► Terminal AC 2 (N) PZEM ─────────────► Beban AC

Kabel CT (2 kabel) ──► Terminal 3 & 4 (CT) pada PZEM-004T
```

> **Aturan Keselamatan AC:**
> - **Jangan pernah** merakit jalur AC 220 V di breadboard. Gunakan terminal blok berisolasi dan enclosure tertutup.
> - **Jepit CT hanya pada 1 konduktor saja** (Fasa `L` saja). Jika kabel `L` dan `N` dijepit bersamaan, medan magnet saling meniadakan dan arus terbaca `0,00 A`.
> - LCD I2C 16×2 dan Buzzer Pasif pada ESP32 #2 memiliki wiring yang **sama persis** dengan bagian **1.2 E** dan **1.2 F** di ESP32 #1.

---

## 3. Distribusi Catu Daya & Skema Common GND

Agar pembacaan sensor pH/TDS tidak terganggu noise motor dan tidak terjadi kerusakan board, pisahkan sumber daya menjadi 4 rel berikut:

| Rel Daya | Sumber Disarankan | Perangkat yang Disuplai |
|---|---|---|
| **5 V DC (Logika)** | USB Raspberry Pi / Adaptor `5 V 2 A` | ESP32 #1, Modul pH (`V+`), Flow YF-S201, LCD I2C, Buzzer Pasif *(TDS & AM2301 mengambil `3,3 V` dari pin `3V3` ESP32)* |
| **6 V DC (Pompa)** | Adaptor terpisah `6 V ≥ 2 A` | `VIN+` / `VIN-` 3× Modul MOSFET D4184 → 3× Pompa Peristaltik Dosing |
| **12 V DC (Lampu)** | Adaptor terpisah `12 V ≥ 1 A` | Terminal `(+)` 3× Pilot Lamp 12 V (Merah, Kuning, Hijau) |
| **220 V AC (PLN)** | Jalur PLN bersekering / MCB | Hanya sisi AC PZEM-004T V4.0 di ESP32 #2 (terisolasi penuh) |

### Skema Common GND (Khusus Sisi DC ESP32 #1)

```text
GND ESP32 #1 ──┬── GND Modul pH, TDS #1, TDS #2, AM2301, YF-S201
               ├── GND LCD I2C & Emitter NPN Buzzer
               ├── GND Sinyal 3x Modul MOSFET D4184 & Negatif (-) Adaptor 6 V
               └── Source (S) 3x IRLZ44N, Resistor 1 kΩ, & Negatif (-) Adaptor 12 V
```

*(Semua jalur positif `+3,3 V`, `+5 V`, `+6 V`, dan `+12 V` **TIDAK BOLEH** saling disatukan.)*

---

## 4. Koneksi ke Server (Raspberry Pi 5 / Laptop)

- **Mode Kabel Data USB (Default):** Colokkan ESP32 #1 dan/atau ESP32 #2 ke port USB Raspberry Pi 5 / laptop, lalu sambungkan lewat halaman web **Perangkat → Koneksi Kabel USB & Wi-Fi**.
- **Mode Wi-Fi MQTT:** Dapat dikonfigurasi langsung dari halaman web **Perangkat** (tersimpan di memori NVS ESP32 tanpa perlu compile ulang). Khusus **ESP32 #2** yang dekat panel AC 220 V, mode **Wi-Fi** lebih disarankan untuk isolasi listrik tambahan (atau gunakan USB isolator jika memakai kabel).

---

## 5. Checklist Cepat Sebelum Menyalakan Daya

- [ ] Tidak ada kabel `+6 V` atau `+12 V` yang menyentuh pin ESP32 (`3V3`, `5V`, atau GPIO).
- [ ] `GND` ESP32 #1, sensor, adaptor `6 V (-)` dan adaptor `12 V (-)` sudah terhubung di titik **Common GND**.
- [ ] Dioda flyback pada ketiga pompa terpasang dengan ujung bergaris (katoda) ke sisi `OUT+` / `(+)` pompa.
- [ ] Resistor `220 Ω` (seri ke Gate) dan `1 kΩ` (pull-down ke GND) terpasang pada ketiga MOSFET IRLZ44N.
- [ ] Pin `TX` dan `RX` PZEM-004T sudah **disilang** ke `GPIO16` (`RX2`) dan `GPIO17` (`TX2`) ESP32 #2.
- [ ] CT PZEM hanya menjepit **1 kabel (Fasa L)** dan seluruh terminal AC tertutup rapat.
- [ ] Tegangan pin `PO` pH dan `OUT` TDS sudah dicek multimeter ≤ `3,3 V`.
- [ ] Saat pertama kali dinyalakan: buzzer memainkan **nada dering Nokia**, ketiga pilot lamp menyala bergantian (**Merah → Kuning → Hijau**), lalu **semua pompa dan lampu kembali MATI**.
