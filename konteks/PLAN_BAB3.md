# BLUEPRINT BAB III — DESAIN RANCANGAN SOLUSI

**Judul Proyek:** Lengan Robot Pengendali Jarak Jauh untuk Keamanan Pengguna  
**Kelompok:** RNH4 (Agung Setia Dharma & Monica Rizkia Nanda)  
**Pedoman Acuan:** `M11-Desain Rancangan Solusi - WAC-MKH (1).pdf`, Wawancara `CP 1-1.docx`, & Template Laporan Formal IEEE  

> **Catatan Acuan Sebelum Menulis Naskah Penuh BAB III:**  
> Dokumen ini merupakan kerangka rancangan BAB III yang disusun dengan gaya bahasa mahasiswa S1 Teknik Elektro tingkat akhir (jelas, teknis, langsung ke inti perancangan, dan tidak berlebihan). Seluruh angka acuan dari BAB I–II sudah dikunci sebagai berikut:
> - **Dimensi gelas kimia 250 mL:** diameter `≤ 80 ± 2 mm`, tinggi `≤ 100 ± 2 mm`, beban total `≤ 500 ± 25 g` (`S1`).
> - **Ruang kerja lengan 6-DOF:** radius `400 ± 10 mm`, tinggi angkat `0–300 mm`, putar dasar `≥ 250°`, sudut tuang `≥ 120°`, *repeatability* `≤ ±2,0 mm` (`S2`).
> - **Tiga pilar fokus penelitian (skripsi):** (1) deteksi visual gelas kimia `≥ 90%`, `≤ 3,0 s`, `≤ ±5,0 mm` (`S3`); (2) kehalusan gerak penuangan `≤ 60 ± 5 s` dengan tumpahan `≤ 5,0 mL` (`S4`); dan (3) pengukuran massa cairan yang dituangkan `0–250 g` dengan galat `≤ ±5,0 g` memakai *load cell* di antara *wrist* dan *gripper* (`S5`).
> - **Komunikasi & keselamatan:** koneksi **kabel serial + video** jarak `15 ± 1 m` (`≤ 300 ms`, *data loss* `0%`, `S6`), henti darurat + *fail-safe hold* `≤ 0,5 s` (`S7`), antarmuka `≤ 4` langkah (`≤ 30 s`, `S8`), dan pagu biaya BOM `≤ Rp8.500.000` dengan estimasi sekitar **Rp7.800.000** (`S9`).
>
> Untuk komponen riil yang spesifikasinya/harganya masih perlu diisi tim, ditandai `[BUTUH KONFIRMASI DATASHEET]` dan `[BUTUH KONFIRMASI HARGA RIIL]` agar tidak ada data karangan.

---

## Kunci Konsistensi Mutlak (Aturan Wajib `M11` Slide 21–27)

1. **Aturan Level 0, Function Tree, dan Level 1:** Daftar **Input** dan **Output** pada **Diagram Blok Level 0 (*Black Box*)**, **Diagram Pohon Fungsi (*Function Tree*)**, dan **Diagram Blok Level 1** WAJIB **100% IDENTIK** dan seluruhnya berbentuk **kata benda** (`M11` Slide 21, 23–25).
2. **Aturan Level 2, 3, dst.:** Input dan Output pada **Diagram Blok Level 2** **TIDAK sama dengan Level 0 keseluruhan**, melainkan **menyesuaikan persis dengan panah masuk dan panah keluar dari blok Level 1 yang sedang dipecah** (`M11` Slide 21 & 26). Output Level 2 baru identik dengan Output Level 0 apabila blok Level 1 tersebut berada di ujung akhir sistem. Untuk blok unit prosesor/kontroler, Level 2-nya disajikan dalam bentuk **Flowchart** (`M11` Slide 27).

### Daftar Input Baku Sistem (3 Kata Benda — 1 Material, 1 Energi, 1 Informasi)
1. `Masukan Perintah Operator` *(Aliran Informasi — mencakup perintah kendali proses dan henti darurat)*
2. `Gelas Kimia Berisi Cairan` *(Aliran Material)*
3. `Sumber Daya Listrik` *(Aliran Energi)*

### Daftar Output Baku Sistem (3 Kata Benda — 1 Material, 2 Informasi)
1. `Cairan Kimia Terpindah dan Tertuang` *(Aliran Material)*
2. `Informasi Massa Cairan Tertuang` *(Aliran Informasi)*
3. `Tampilan Video Pemantauan dan Posisi Objek` *(Aliran Informasi)*

---

## 3.1 Konsep Solusi

### A. Cara Kerja Sistem Secara Konseptual (*Input – Process – Output – Feedback*)
*(Catatan penulisan: Fokus menjelaskan cara kerja sistem secara fungsional dari sudut pandang konsep, bukan cara merakit alat dan belum menyebut merek komponen fisik.)*

1. **Input (Masukan):** Sistem menerima tiga masukan utama yang mewakili tiga aliran Pahl & Beitz, yaitu `Gelas Kimia Berisi Cairan` di atas meja kerja laboratorium (*Material*), `Sumber Daya Listrik` untuk menyuplai seluruh bagian sistem (*Energi*), serta `Masukan Perintah Operator` dari ruang aman berjarak `15 ± 1 m` melalui koneksi kabel yang mencakup perintah kendali operasi dan aktivasi henti darurat (*Informasi*).
2. **Process (Proses Kerja):**
   - Energi listrik diatur dan didistribusikan ke bagian pengindera visual, pengolah data, pengukur massa, komunikasi kabel, dan penggerak lengan.
   - Area meja kerja diamati secara visual untuk mendeteksi keberadaan dan koordinat posisi gelas kimia (`S3`).
   - Dari ruangan terpisah, operator memberikan perintah maksimal 4 langkah utama pada antarmuka (`S8`): memindai/memilih titik ambil, memilih titik tujuan, dan memulai eksekusi (serta tombol henti darurat bila diperlukan).
   - Pengendali menghitung lintasan gerak 6 sendi secara halus, mencengkeram gelas tanpa selip (`S1`), mencatat massa awal gelas, mengangkat serta memindahkannya ke lokasi tujuan (`S2`), lalu memiringkan pergelangan secara terkontrol untuk menuang cairan ke wadah penampung di area kerja dengan percikan minimal (`S4`). Setelah penuangan, sistem menghitung selisih massa untuk mengetahui massa cairan yang tertuang (`S5`), lalu mengembalikan gelas ke meja kerja sebagai tahap penutup siklus.
3. **Output (Keluaran):** Sistem menghasilkan tiga keluaran utama, yaitu `Cairan Kimia Terpindah dan Tertuang` (*Material*), `Tampilan Video Pemantauan dan Posisi Objek` pada layar operator (*Informasi*), serta `Informasi Massa Cairan Tertuang dan Status Sistem` (*Informasi*).
4. **Feedback (Umpan Balik Visual, Massa, & Keselamatan):**
   - **Umpan Balik Visual & Massa:** Tampilan video meja kerja dikirim melalui koneksi kabel secara stabil dengan tunda `≤ 300 ms` (`S6`) bersama pembacaan massa cairan tertuang (`S5`) sehingga operator dapat memantau proses secara langsung.
   - **Umpan Balik Keselamatan (*Fail-Safe*):** Kondisi tombol henti darurat dan status sambungan kabel dipantau terus-menerus. Apabila operator menekan henti darurat atau kabel komunikasi terputus, seluruh sendi lengan berhenti dalam `≤ 0,5 s` sementara penjepit tetap mengunci gelas agar cairan kimia tidak jatuh (`S7`).

### B. Pemetaan Fitur Sistem (dari Wawancara `CP 1-1`, BAB I, & BAB II)

| Kategori | Fitur Sistem (BAB I `1.2.1`) | Rujukan Spesifikasi BAB II |
| :--- | :--- | :--- |
| **Fitur Utama** | Mengambil, memindahkan, menuang, dan menakar isi gelas kimia secara semi-otonom dengan kendali jarak jauh lewat kabel | `S1`–`S9` |
| **Fitur Dasar 1** | Pencengkeraman gelas kimia hingga 250 mL secara aman tanpa selip | `S1` (`≤ 80 × 100 mm`, `500 ± 25 g`, `Δz ≤ 1,0 mm`) |
| **Fitur Dasar 2** | Pemosisian titik ambil–tujuan bervariasi dan penuangan halus minim percikan | `S2` (Ruang kerja & *repeatability*), `S4` (`≤ 60 ± 5 s`, tumpah `≤ 5,0 mL`) |
| **Fitur Dasar 3** | Penerimaan perintah operator jarak 15 m lewat kabel dan antarmuka `≤ 4` langkah | `S6` (`15 ± 1 m`, `data loss 0%`), `S8` (`≤ 4` tombol, `≤ 30 s`) |
| **Fitur Dasar 4** | Tampilan video area kerja secara langsung (*real-time*) | `S6` (`≤ 300 ms`) |
| **Fitur Dasar 5** | Penghentian gerak darurat / putus kabel sambil mengunci gelas | `S7` (`≤ 0,5 s`, *fail-safe hold*) |
| **Fitur Dasar 6** | Penyediaan dan pengaturan catu daya seluruh bagian sistem | Diturunkan ke `Modul Catu Daya` di Sub-bab 3.2 & 3.3 |
| **Fitur Tambahan** | Pengenalan objek gelas kimia, indikator status, dan pengukuran massa cairan tertuang | `S3` (`≥ 90%`, `≤ 3,0 s`), `S5` (`0–250 g`, `≤ ±5,0 g`), `S8` |

### C. Panduan Sketsa Konsep Solusi (Untuk Gambar di Naskah 3.1)
Siapkan 1 gambar ilustrasi dua ruangan yang dihubungkan kabel sepanjang `±15 m`:
- **Ruang Laboratorium Kimia (Area Berisiko):** Meja kerja dengan lengan robot 6-DOF, gelas kimia berisi cairan dan wadah penampung di meja kerja, kamera pemantau di atas meja, serta sensor massa di antara pergelangan (*wrist*) dan penjepit (*gripper*).
- **Ruang Operator Aman:** Laptop/konsol pemantau yang terhubung **via kabel komunikasi serial & video** menuju ruang lab, menampilkan video area kerja, nilai massa tertuang, 4 tombol kendali, dan tombol henti darurat.

---

### 3.1.1 Diagram Fungsi

#### 1. Diagram Blok Level 0 (*Black Box / Overall Function*)
- **File Draw.io & PNG:** `Diagram_BAB3/01_Diagram_Blok_Level_0.drawio` & `Diagram_BAB3/01_Diagram_Blok_Level_0.png`
- **3 Input (Kata Benda):** `Masukan Perintah Operator` (*Informasi*), `Gelas Kimia Berisi Cairan` (*Material*), `Sumber Daya Listrik` (*Energi*).
- **3 Output (Kata Benda):** `Cairan Kimia Terpindah dan Tertuang` (*Material*), `Informasi Massa Cairan Tertuang` (*Informasi*), `Tampilan Video Pemantauan dan Posisi Objek` (*Informasi*).

#### 2. Diagram Pohon Fungsi (*Function Tree*) — 4 Sub-fungsi Tegas (Sesuai `M11` Slide 24)
- **File Draw.io & PNG:** `Diagram_BAB3/02_Diagram_Pohon_Fungsi.drawio` & `Diagram_BAB3/02_Diagram_Pohon_Fungsi.png`
- Tanpa blok terpisah untuk catu daya (`Sumber Daya Listrik` masuk di kiri bawah batas sistem) dan 100% searah kiri → kanan tanpa panah balik.
- **4 Sub-fungsi Inti (Kata Kerja + Kata Benda):**
  1. `Mendeteksi posisi gelas kimia (x, y)` (`S3`) → langsung ke `Tampilan Video Pemantauan dan Posisi Objek`
  2. `Mengendalikan gerak lengan atau berhenti jika darurat / kabel putus` (`S6`, `S7`, `S8`)
  3. `Menjepit, memindahkan, dan menuang cairan gelas kimia` (`S1`, `S2`, `S4`) → langsung ke `Cairan Kimia Terpindah dan Tertuang`
  4. `Menghitung massa cairan tertuang dari selisih berat gelas` (`S5`) → langsung ke `Informasi Massa Cairan Tertuang`

---

## 3.2 Rencana Desain dari Konsep Solusi Sistem

### 3.2.1 Diagram Blok Level 1 (6 Modul Searah Kiri → Kanan — Sesuai `M11` Slide 29)
- **File Draw.io & PNG:** `Diagram_BAB3/03_Diagram_Blok_Level_1.drawio` & `Diagram_BAB3/03_Diagram_Blok_Level_1.png`
- **3 Input & 3 Output 100% identik** dengan Level 0 & *Function Tree*; 100% panah searah kiri → kanan (tanpa panah dua arah), `Sumber Daya Listrik` (`24 V / 5 V DC`) masuk dari kiri bawah batas sistem.

#### Draf Tabel 3.1 Rincian Modul Diagram Blok Level 1

| No | Modul Level 1 | Input | Output | Fungsi |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `Antarmuka Kendali dan Henti Darurat` | `Masukan Perintah Operator` | Perintah kerja dan sinyal henti darurat via kabel serial `15 m` ke `Unit Kontrol` | Menerima maksimal 4 langkah perintah operator (`S8`) serta penekanan tombol henti darurat fisik (`S7`). |
| 2 | `Kamera Area Kerja` | `Gelas Kimia Berisi Cairan` | Citra & posisi gelas ke `Unit Kontrol`; aliran video kabel `15 m` ke `Layar Pemantau Operator` | Menangkap tampilan meja kerja secara *real-time* (`≤ 300 ms`, `S6`) untuk deteksi posisi gelas (`S3`). |
| 3 | `Unit Kontrol` | Perintah & sinyal darurat via kabel serial, citra kamera, daya DC | Sinyal kendali 6 sendi & penjepit ke `Lengan Robot 6-DOF dan Penjepit` | Mendeteksi koordinat gelas (`S3`), menghitung lintasan gerak halus (`S2`, `S4`), serta memutus gerak `≤ 0,5 s` saat darurat/kabel putus (`S7`). |
| 4 | `Lengan Robot 6-DOF dan Penjepit` | Sinyal kendali 6 sendi & penjepit, daya DC | `Cairan Kimia Terpindah dan Tertuang`; beban mekanis gelas pada `Sensor Massa (Load Cell)` | Menjepit gelas tanpa selip (`S1`), memindahkan, menuang cairan minim percikan (`S4`), dan mengunci gelas saat darurat (`S7`). |
| 5 | `Sensor Massa (Load Cell)` | Beban gelas dari `Lengan Robot 6-DOF dan Penjepit`, daya DC | Data massa cairan tertuang ke `Layar Pemantau Operator` | Mengukur berat gelas sebelum dan sesudah penuangan di antara *wrist* dan *gripper* (`0–250 g`, `≤ ±5,0 g`, `S5`). |
| 6 | `Layar Pemantau Operator` | Aliran video kabel `15 m` dari `Kamera Area Kerja`, data massa dari `Sensor Massa (Load Cell)` | `Informasi Massa Cairan Tertuang`, `Tampilan Video Pemantauan dan Posisi Objek` | Menampilkan hasil takaran massa cairan tertuang serta pemantauan video dan posisi objek di ruang aman (`S5`, `S6`). |

---

### 3.2.2 Diagram Blok Level 2 (Perangkat Keras)
*Sesuai `M11` Slide 21 & 26, Input & Output setiap Diagram Blok Level 2 **menyesuaikan persis panah masuk & panah keluar dari modul induknya pada Level 1**.*

#### Level 2a: `Modul Catu Daya`
```mermaid
flowchart LR
    I_PWR["Sumber Daya Listrik"] --> PSU1["Catu Daya Utama AC-DC"]
    PSU1 --> PSU2["Pengaman Sekring dan Sakelar Utama"]
    PSU2 -->|"Tegangan Daya Motor"| OUT_ACT["Daya DC ke Modul Penggerak Lengan 6-DOF"]
    PSU2 --> PSU3["Penurun Tegangan DC-DC (Step-Down)"]
    PSU3 -->|"Tegangan Logika 5V"| OUT_LOG["Daya DC ke Pengendali, Kamera, dan Penjepit"]
```

#### Level 2b: `Modul Antarmuka dan Komunikasi Operator`
```mermaid
flowchart LR
    I_OP["Masukan Perintah Operator"] --> UI["Perangkat Antarmuka Operator"]
    I_OP --> ES["Sakelar Henti Darurat"]
    UI <-->|"Perintah, Video, Massa & Status"| COM["Transceiver dan Kabel Serial + Video (15 m)"]
    COM <-->|"Data Dua Arah"| OUT_CTRL["Ke / Dari Unit Pemroses dan Pengendali Gerak"]
    ES -->|"Interupsi Darurat"| COM
    ES -->|"Putus Daya Gerak (Hardware)"| OUT_DRV["Sinyal Henti Darurat ke Modul Penggerak Lengan 6-DOF"]
    UI --> O2["Tampilan Video Pemantauan dan Posisi Objek"]
    UI --> O3["Informasi Massa Cairan Tertuang dan Status Sistem"]
```

#### Level 2c: `Unit Pemroses dan Pengendali Gerak`
```mermaid
flowchart LR
    IN_CAM["Citra Digital dari Modul Pengindera Visual"] --> HOST["Unit Komputasi Visi"]
    IN_COM["Data Perintah & Darurat dari Modul Antarmuka & Komunikasi"] <--> HOST
    IN_MASS["Data Massa dari Modul Penjepit & Pengukur Massa"] --> MCU["Mikrokontroler Pengendali Gerak"]
    IN_HOME["Sinyal Homing dari Modul Penggerak Lengan 6-DOF"] --> MCU
    IN_PWR["Daya DC dari Modul Catu Daya"] --> HOST
    IN_PWR --> MCU
    HOST <-->|"Koordinat Target, Massa, & Status"| MCU
    MCU -->|"Sinyal Gerak 6 Sendi"| OUT_DRV["Ke Modul Penggerak Lengan 6-DOF"]
    MCU -->|"Sinyal Buka/Kunci Penjepit"| OUT_GRP["Ke Modul Penjepit Objek dan Pengukur Massa"]
```

#### Level 2d: `Modul Penggerak Lengan 6-DOF`
```mermaid
flowchart LR
    IN_SIG["Sinyal Gerak dari Unit Pemroses & Pengendali"] --> DRV["Driver Aktuator Sendi"]
    IN_PWR["Daya DC dari Modul Catu Daya"] --> DRV
    IN_EMG["Sinyal Henti Darurat dari Modul Antarmuka & Komunikasi"] --> DRV
    DRV --> ACT["Aktuator Sendi Lengan (6 Sumbu)"]
    ACT --> MEC["Rangka Mekanik Lengan 6-DOF dan Transmisi"]
    MEC -->|"Batas Referensi Nol"| LIM["Sensor Batas Sendi (Limit Switch)"]
    LIM -->|"Sinyal Homing"| OUT_MCU["Ke Unit Pemroses dan Pengendali Gerak"]
    MEC -->|"Ujung Pergelangan (Wrist)"| OUT_LC["Gerak Pergelangan ke Modul Penjepit & Pengukur Massa"]
```

#### Level 2e: `Modul Penjepit Objek dan Pengukur Massa`
*(Menunjukkan letak mekanis **Sensor Massa (Load Cell)** yang terpasang tepat di antara **pergelangan (wrist)** dan **mekanisme penjepit (gripper)**.)*
```mermaid
flowchart LR
    IN_WRIST["Gerak Pergelangan (Wrist) dari Modul Penggerak Lengan 6-DOF"] --> LC["Sensor Massa (Load Cell)"]
    LC -->|"Penyangga Mekanis Beban"| JAW["Mekanisme Rahang Penjepit"]
    LC -->|"Sinyal Tegangan mV"| AMP["Penguat Sinyal Sensor Massa (ADC)"]
    IN_PWR["Daya DC dari Modul Catu Daya"] --> AMP
    IN_PWR --> G_ACT["Aktuator Penjepit"]
    AMP -->|"Data Digital Massa"| OUT_MCU["Ke Unit Pemroses dan Pengendali Gerak"]

    IN_SIG["Sinyal Kendali dari Unit Pemroses & Pengendali"] --> G_ACT
    G_ACT --> JAW
    JAW --> PAD["Lapisan Permukaan Kontak Penjepit"]
    IN_OBJ["Gelas Kimia Berisi Cairan"] --> PAD
    PAD --> O1["Cairan Kimia Terpindah dan Tertuang"]
```

> **Catatan Modul Tunggal:** `Modul Pengindera Visual` hanya terdiri dari satu perangkat utama (*Kamera Digital Area Kerja*), sehingga tidak perlu dipecah ke Level 2 dan langsung dievaluasi pada Sub-bab `3.3` (sesuai contoh `M11` Slide 29).

---

### 3.2.3 Flowchart Level 2 Kontroler / Perangkat Lunak (`M11` Slide 27 & ISO 5807)
- **File Draw.io & PNG:** `Diagram_BAB3/04_Flowchart_Level_2_Sistem.drawio` & `Diagram_BAB3/04_Flowchart_Level_2_Sistem.png`
- Mematuhi simbol baku ISO 5807 (`Start`/`End` oval, `Inisialisasi` segienam, I/O jajar genjang, proses persegi panjang, keputusan belah ketupat `Ya`/`Tidak`), mengalir lurus dari atas ke bawah dengan cabang darurat *fail-safe* di sisi kanan menuju `End` dan satu jalur pengulangan siklus teratur di sisi kiri luar.

---

## 3.3 Pemilihan Komponen (Turunan 1-ke-1 dari Diagram Blok Level 1 & 2)

### A. Aturan Matriks Keputusan (`M11` Slide 28–35)
- Setiap komponen pada Diagram Blok Level 1 & Level 2 dinilai dengan **minimal 3 kandidat**.
- Total bobot per matriks **wajib tepat `100%`**.
- Skor hanya **`1` (unggul), `0` (cukup/setara), atau `-1` (kurang)**; $\text{Nilai} = \frac{\text{Bobot (\%)}}{100} \times \text{Skor}$.

### B. Peta 1-ke-1 Diagram Blok (6 Modul Level 1 & 5 Level 2) → Matriks Pemilihan (16 Matriks)

| No | Modul Level 1 | Komponen yang Dievaluasi (Level 1 & Level 2) | Kode Matriks |
| :-: | :--- | :--- | :---: |
| 1 | `Modul Catu Daya` | 1a. Catu Daya Utama AC-DC (PSU) | **M-1a** |
|   |   | 1b. Penurun Tegangan DC-DC (*Step-Down*) | **M-1b** |
|   |   | 1c. Pengaman Sekring dan Sakelar Utama | **M-1c** |
| 2 | `Modul Antarmuka dan Komunikasi Operator` | 2a. Perangkat Terminal Antarmuka Operator | **M-2a** |
|   |   | 2b. Sakelar Henti Darurat (*Emergency Stop*) | **M-2b** |
|   |   | 2c. Transceiver & Jalur Kabel Serial + Video (`15 ± 1 m`) | **M-2c** |
| 3 | `Modul Pengindera Visual` | 3. Kamera Digital Area Kerja | **M-3** |
| 4 | `Unit Pemroses dan Pengendali Gerak` | 4a. Unit Komputasi Visi | **M-4a** |
|   |   | 4b. Mikrokontroler Pengendali Gerak | **M-4b** |
| 5 | `Modul Penggerak Lengan 6-DOF` | 5a. Aktuator Sendi Lengan (6 Sumbu) | **M-5a** |
|   |   | 5b. Driver Aktuator Sendi | **M-5b** |
|   |   | 5c. Material Rangka Mekanik Lengan | **M-5c** |
|   |   | 5d. Sensor Batas Referensi Sendi (*Limit Switch*) | **M-5d** |
| 6 | `Modul Penjepit Objek dan Pengukur Massa` | 6a. Tipe & Aktuator Mekanisme Penjepit (*Gripper*) | **M-6a** |
|   |   | 6b. Material Lapisan Permukaan Kontak Penjepit | **M-6b** |
|   |   | 6c. Sensor Massa (*Load Cell*) & Penguat Sinyal (ADC) | **M-6c** |

---

### C. Kerangka Matriks Keputusan (16 Matriks — Total Bobot Masing-Masing 100%)

#### M-1a. Catu Daya Utama AC-DC (PSU)
| Kriteria | Bobot (%) | Alternatif 1: `[PSU Switching 24V A]` | Alternatif 2: `[Adaptor Laptop/Brick 24V B]` | Alternatif 3: `[PSU Din-Rail C]` |
| :--- | :---: | :--- | :--- | :--- |
| Kapasitas Arus untuk 6 Sendi Simultan | 40 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Proteksi Hubung Singkat & Kestabilan Tegangan | 35 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Harga (`S9`) | 25 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-1b. Penurun Tegangan DC-DC (*Step-Down*)
| Kriteria | Bobot (%) | Alternatif 1: `[Buck Converter XL4015/LM2596]` | Alternatif 2: `[Buck Converter Sinkron MP1584]` | Alternatif 3: `[Modul Power UBEC 5V/12V]` |
| :--- | :---: | :--- | :--- | :--- |
| Kapasitas Arus Keluaran Kontinu | 45 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Efisiensi & Pemanasan | 30 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Harga (`S9`) | 25 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-1c. Pengaman Sekring dan Sakelar Utama
| Kriteria | Bobot (%) | Alternatif 1: `[Fuse Holder + Sekring Kaca/Blade + Relay]` | Alternatif 2: `[MCB DC + Kontaktor]` | Alternatif 3: `[Polyfuse Resettable]` |
| :--- | :---: | :--- | :--- | :--- |
| Kecepatan Putus Arus Lebih | 45 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Kemudahan Pemasangan & Penggantian | 30 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Harga (`S9`) | 25 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-2a. Perangkat Terminal Antarmuka Operator
| Kriteria | Bobot (%) | Alternatif 1: `Laptop / PC Operator` | Alternatif 2: `Mini PC + Monitor Terpisah` | Alternatif 3: `Raspberry Pi + Layar Sentuh` |
| :--- | :---: | :--- | :--- | :--- |
| Kelancaran Tampilan Video `≤ 300 ms` & Kendali `≤ 4` Langkah (`S6`, `S8`) | 45 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Kemudahan Integrasi Port Serial / USB | 30 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Biaya Tambahan Sistem (`S9`) | 25 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-2b. Sakelar Henti Darurat (*Emergency Stop*)
| Kriteria | Bobot (%) | Alternatif 1: `Tombol Jamur Latching NC/NO 22 mm` | Alternatif 2: `Push-Button Momentary Biasa` | Alternatif 3: `Sakelar Toggle Pengaman` |
| :--- | :---: | :--- | :--- | :--- |
| Keandalan Mekanisme Mengunci (*Latching*) (`S7`) | 50 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Waktu Respons & Rating Arus Kontak (`≤ 0,5 s`) | 30 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Harga (`S9`) | 20 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-2c. Transceiver & Jalur Kabel Serial + Video (`15 ± 1 m`)
| Kriteria | Bobot (%) | Alternatif 1: `Kabel Serial RS-485 (MAX485/USB-RS485) + Kabel Video LAN/Coax` | Alternatif 2: `Kabel USB-TTL / UART + Active USB Repeater 15 m` | Alternatif 3: `Kabel LAN Ethernet (Serial over TCP + Video Stream)` |
| :--- | :---: | :--- | :--- | :--- |
| Kestabilan Sinyal & *Data Loss* `0%` pada Jarak `15 m` (`S6`) | 40 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Latensi Pengiriman Video `≤ 300 ms` (`S6`) | 30 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Kemudahan Implementasi pada Mikrokontroler & Harga (`S9`) | 30 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-3. Kamera Digital Area Kerja
| Kriteria | Bobot (%) | Alternatif 1: `[Kamera USB Webcam 1080p]` | Alternatif 2: `[Kamera CSI / Modul Kamera SBC]` | Alternatif 3: `[Kamera Industri / Depth Camera]` |
| :--- | :---: | :--- | :--- | :--- |
| Resolusi & *Frame Rate* untuk Deteksi `≤ 3,0 s` & Video `≤ 300 ms` (`S3`, `S6`) | 40 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Sudut Pandang (*FOV*) Mencakup Ruang Kerja `400 mm` (`S2`) | 35 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Harga (`S9`) | 25 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-4a. Unit Komputasi Visi
| Kriteria | Bobot (%) | Alternatif 1: `[Laptop Operator sebagai Host Visi]` | Alternatif 2: `[Raspberry Pi 4 / 5]` | Alternatif 3: `[NVIDIA Jetson Nano]` |
| :--- | :---: | :--- | :--- | :--- |
| Kecepatan Deteksi Gelas `≤ 3,0 s` (`S3`) | 40 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Kemudahan Antarmuka ke Kabel Serial & Kamera | 30 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Harga (`S9`) | 30 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-4b. Mikrokontroler Pengendali Gerak
| Kriteria | Bobot (%) | Alternatif 1: `[STM32 / Teensy]` | Alternatif 2: `[ESP32]` | Alternatif 3: `[Arduino Mega 2560]` |
| :--- | :---: | :--- | :--- | :--- |
| Kecepatan Timer Pulsa 6 Sendi Halus (`S2`, `S4`) | 35 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Kecukupan Pin I/O (6 Motor, 6 Limit Switch, HX711, Serial, E-Stop) | 40 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Harga (`S9`) | 25 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-5a. Aktuator Sendi Lengan (6 Sumbu)
| Kriteria | Bobot (%) | Alternatif 1: `Motor Stepper (+ Gearbox/Belt)` | Alternatif 2: `Motor Servo Digital Torsi Tinggi` | Alternatif 3: `Motor DC + Encoder` |
| :--- | :---: | :--- | :--- | :--- |
| Torsi Angkat `500 g` pada Radius `400 mm` (`S1`, `S2`) | 40 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Ketelitian & Kehalusan Gerak Anti-Percikan (`S2`, `S4`) | 35 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Harga Total 6 Sendi (`S9`) | 25 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-5b. Driver Aktuator Sendi
| Kriteria | Bobot (%) | Alternatif 1: `[TMC2209 / DM542]` | Alternatif 2: `[A4988 / TB6600]` | Alternatif 3: `[Driver Servo / PWM Board]` |
| :--- | :---: | :--- | :--- | :--- |
| Kapasitas Arus & Kehalusan *Microstepping* (`S4`) | 45 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Pin Enable untuk Henti Darurat (`S7`) | 30 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Harga (`S9`) | 25 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-5c. Material Rangka Mekanik Lengan
| Kriteria | Bobot (%) | Alternatif 1: `3D Print PETG / ABS + Penguat Logam` | Alternatif 2: `Pelat Aluminium CNC` | Alternatif 3: `Akrilik Potong Laser` |
| :--- | :---: | :--- | :--- | :--- |
| Kekakuan Mekanik untuk *Repeatability* `≤ ±2,0 mm` (`S2`) | 40 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Kemudahan Pembuatan Bentuk 6-DOF & Bobot Ringan | 35 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Biaya Fabrikasi (`S9`) | 25 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-5d. Sensor Batas Referensi Sendi (*Limit Switch*)
| Kriteria | Bobot (%) | Alternatif 1: `Microswitch Mekanik` | Alternatif 2: `Sensor Optik / Induktif` | Alternatif 3: `Sensorless StallGuard` |
| :--- | :---: | :--- | :--- | :--- |
| Konsistensi Titik Nol (*Homing*) (`S2`) | 45 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Kemudahan Pemasangan pada Sendi | 30 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Harga (`S9`) | 25 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-6a. Tipe & Aktuator Mekanisme Penjepit (*Gripper*)
| Kriteria | Bobot (%) | Alternatif 1: `Parallel Gripper Lead-Screw / Rack (Mengunci Mekanis)` | Alternatif 2: `Parallel Gripper Servo Langsung` | Alternatif 3: `Gripper Vakum / Pneumatik` |
| :--- | :---: | :--- | :--- | :--- |
| Kemampuan Mengunci Gelas saat Darurat / Kabel Putus (`S7`) | 40 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Bukaan Rahang untuk Gelas Diameter `≤ 80 mm`, Tinggi `≤ 100 mm` (disarankan bukaan `≥ 85–90 mm`) (`S1`) | 40 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Bobot Ringan & Harga (`S9`) | 20 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-6b. Material Lapisan Permukaan Kontak Penjepit
| Kriteria | Bobot (%) | Alternatif 1: `Karet Silikon` | Alternatif 2: `Karet Viton / Fluoropolimer` | Alternatif 3: `Spons EVA / Karet Biasa` |
| :--- | :---: | :--- | :--- | :--- |
| Daya Gesek Anti-Selip pada Gelas Kaca (`Δz ≤ 1,0 mm`, `S1`) | 50 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Ketahanan Lap & Ketersediaan Pasar | 25 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Harga (`S9`) | 25 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

#### M-6c. Sensor Massa (*Load Cell*) & Penguat Sinyal (Dipasang antara *Wrist* & *Gripper*)
| Kriteria | Bobot (%) | Alternatif 1: `Straight-Bar Load Cell 1 kg + HX711 (24-bit)` | Alternatif 2: `S-Type / Button Load Cell + ADS1232` | Alternatif 3: `Sensor Tekanan FSR + Pembagi Tegangan` |
| :--- | :---: | :--- | :--- | :--- |
| Akurasi Pengukuran Massa Tuang `0–250 g` (`Δm ≤ ±5,0 g`, `S5`) | 45 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Kemudahan Pemasangan Mekanis antara *Wrist* dan *Gripper* (`S1`) | 35 | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` | `[BUTUH KONFIRMASI DATASHEET]` |
| Harga (`S9`) | 20 | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` | `[BUTUH KONFIRMASI HARGA RIIL]` |
| **Total** | **100** | **?** | **?** | **?** |

---

### D. Kerangka Tabel 3.2 Rangkuman Hasil Pemilihan Komponen
*(Menyajikan rekap 16 komponen terpilih dari `M-1a` s.d. `M-6c` beserta harga satuannya, lalu dijumlahkan.)*

---

## 3.4 Desain Sistem Terpilih dan Cara Penggunaannya

### 3.4.1 Desain Sistem
Sertakan 2 gambar ilustrasi rancangan: **(a) Unit Manipulator Meja Laboratorium** (`(1)`–`(10)`) dan **(b) Unit Antarmuka Operator** (`(11)`–`(15)`):

| Nomor | Nama Bagian Sistem | Fungsi Singkat |
| :---: | :--- | :--- |
| **`(1)`** | Alas Tumpuan & Sendi Putar Dasar | Menopang lengan robot di atas meja lab dan memutar sumbu dasar (`≥ 250°`). |
| **`(2)`** | Lengan Bahu & Siku | Mengatur jangkauan radial (`400 mm`) dan ketinggian angkat (`0–300 mm`). |
| **`(3)`** | Pergelangan 3-Sumbu (*Wrist*) | Menjaga orientasi gelas dan memiringkan gelas secara halus saat menuang (`≥ 120°`). |
| **`(4)`** | **Sensor Massa (*Load Cell*)** | **Terpasang di antara ujung pergelangan `(3)` dan penjepit `(5)`** untuk membaca massa gelas dan cairan tertuang (`0–250 g`). |
| **`(5)`** | Rahang Penjepit (*Gripper*) Berlapis Karet Anti-Selip | Mencengkeram gelas kimia (`≤ 80 × 100 mm`) dan mengunci beban saat darurat. |
| **`(6)`** | Kamera Area Kerja | Menangkap gambar meja kerja untuk deteksi objek dan video pemantauan. |
| **`(7)`** | Sensor Batas Sendi (*Limit Switch*) | Menentukan titik awal nol (*homing*) setiap sendi. |
| **`(8)`** | Kotak Elektronika & Catu Daya | Memuat mikrokontroler, driver motor, penguat sinyal *load cell*, dan catu daya. |
| **`(9)`** | **Kabel Komunikasi Serial & Video (15 m)** | Menghubungkan kotak elektronika `(8)` dan kamera `(6)` ke unit operator secara stabil tanpa *data loss*. |
| **`(10)`** | Tombol Henti Darurat Lokal | Memutus gerak lengan secara langsung dari dekat meja lab. |
| **`(11)`** | Layar Video, Kotak Deteksi, & Nilai Massa Tertuang | Menampilkan video `≤ 300 ms`, hasil deteksi gelas, status koneksi, serta massa cairan yang dituang (gram). |
| **`(12)`** | Tombol 1: Deteksi / Pilih Titik Ambil | Memicu deteksi gelas kimia dan menetapkan posisi ambil. |
| **`(13)`** | Tombol 2: Pilih Titik Tujuan | Menetapkan lokasi tujuan penuangan di layar. |
| **`(14)`** | Tombol 3: Mulai Eksekusi Siklus | Menjalankan siklus semi-otonom ambil–pindah–tuang–ukur massa–letakkan kembali. |
| **`(15)`** | Tombol 4: Henti Darurat Jarak Jauh | Menghentikan gerakan lengan dalam `≤ 0,5 s` dari ruang operator sambil mengunci `(5)`. |

### 3.4.2 Cara Penggunaan Sistem
1. **Persiapan di Meja Lab:** Pastikan alas `(1)` terpasang stabil di meja lab, kotak elektronika `(8)` terhubung listrik, tombol darurat `(10)` dalam keadaan lepas, kabel serial & video `(9)` tersambung menuju ruang operator (`±15 m`), dan gelas kimia berisi cairan berada dalam bidang pandang kamera `(6)`.
2. **Aktivasi & Kalibrasi Awal:** Operator masuk ke ruang aman, menyalakan sistem sehingga sendi `(1)–(3)` melakukan *homing* memakai sensor `(7)`, lalu membuka antarmuka hingga video dan status *Siap* muncul di layar `(11)`.
3. **Langkah 1 & 2 (Pilih Ambil & Tujuan):** Operator menekan **`(12)`** untuk mendeteksi gelas pada kamera `(6)` dan mengonfirmasi titik ambil, lalu menekan **`(13)`** untuk memilih posisi tujuan penuangan di layar `(11)`.
4. **Langkah 3 (Eksekusi & Pantau Massa Tertuang):** Operator menekan **`(14)`** (`≤ 30 s`, `S8`). Lengan `(2)–(3)` bergerak menjepit gelas dengan rahang `(5)`, sensor massa `(4)` mencatat massa awal, lalu robot memindahkan dan memiringkan gelas secara halus untuk menuang cairan (`S4`). Setelah selesai, `(4)` menghitung selisih massa cairan yang tertuang dan menampilkannya pada layar `(11)` (`S5`), sebelum meletakkan gelas kembali ke meja kerja.
5. **Langkah 4 (Henti Darurat):** Jika ada bahaya, tekan **`(15)`** (atau `(10)` di lokasi). Gerak sendi `(1)–(3)` berhenti dalam `≤ 0,5 s` dan rahang `(5)` tetap mengunci gelas (`S7`). Hal yang sama terjadi otomatis bila kabel `(9)` terputus.

---

## 3.5 Perencanaan Pasar

### 3.5.1 Perkiraan Biaya (*Bill of Materials* — BOM)
Kerangka **Tabel 3.3 Rekapitulasi BOM** (mengacu estimasi awal tim sekitar **Rp7.800.000**, batas atas `≤ Rp8.500.000` pada `S9`):
- **A. Elektronika, Komputasi, & Sensor:** Mikrokontroler, unit visi/kamera, konverter & kabel serial + video 15 m, *load cell* + amplifier, *limit switch*, tombol darurat.
- **B. Catu Daya:** PSU AC-DC, *step-down* DC-DC, sekring & sakelar.
- **C. Aktuator & Mekanik Gerak:** 6 motor sendi, driver motor, aktuator *gripper*, bearing, *timing belt/pulley*, baut/mur.
- **D. Struktur, 3D Print, & Perakitan:** Filamen 3D print/pelat rangka, lapisan karet penjepit, PCB, kabel & konektor, biaya perakitan.
- **Total HPP 1 Unit:** `[Diisi angka riil tim, sekitar Rp7.800.000]` → Cek `≤ Rp8.500.000`.

### 3.5.2 Analisa Finansial
- **Biaya Variabel ($VC$):** HPP per unit (~Rp7.800.000) + pengemasan & kalibrasi.
- **Biaya Tetap Awal ($FC$):** Desain CAD/PCB, alat kerja perakitan, biaya uji coba & pemasaran awal (`[BUTUH KONFIRMASI TIM]`).
- **Harga Jual ($P$):** Ditetapkan di kisaran margin wajar (mis. `25%–35%` di atas HPP, jauh lebih murah daripada robot laboratorium impor ratusan juta).
- **Rumus Evaluasi:**
  $$\text{BEP}_{\text{unit}} = \frac{FC}{P - VC}, \qquad \text{BEP}_{\text{Rp}} = \text{BEP}_{\text{unit}} \times P, \qquad \text{ROI} = \frac{\text{Laba Bersih} - \text{Modal Awal}}{\text{Modal Awal}} \times 100\%$$

### 3.5.3 Model Bisnis (TAM – SAM – SOM)
- **TAM:** Seluruh laboratorium kimia universitas, lembaga riset, dan laboratorium pengujian industri di Indonesia.
- **SAM:** Laboratorium kimia kampus (Kimia, Teknik Kimia, Farmasi) yang memerlukan alat bantu penanganan cairan kimia terjangkau.
- **SOM:** Target awal pada laboratorium kimia perguruan tinggi di wilayah Bandung dan Jawa Barat (`[BUTUH KONFIRMASI TARGET UNIT/TAHUN]`).
- **Aliran Pendapatan:** Penjualan langsung unit perangkat keras (B2B/pengadaan kampus), penjualan paket penggantian rahang penjepit, dan layanan kalibrasi berkala.

### 3.5.4 Analisa Kelayakan Bisnis dan Inovasi Produk
- **Keunggulan Inovasi Produk:** Menggabungkan tiga fungsi penting dalam satu sistem berbiaya sekitar Rp7,8 juta: deteksi posisi gelas otomatis, penuangan halus minim percikan, dan pembacaan massa cairan tertuang langsung dari ujung lengan (*load cell* antara *wrist*–*gripper*), serta kendali berkabel jarak 15 m yang bebas *data loss*.
- **Kerangka Lean Canvas (9 Blok):** Ringkasan *Problem* (paparan bahan kimia & mahalnya robot industri), *Solution*, *UVP*, *Customer Segments*, *Channels*, *Revenue Streams*, *Cost Structure*, *Key Metrics*, dan *Unfair Advantage*.
- **Kelayakan ABET / IABEE:** Menunjukkan rancangan teknik elektro yang memenuhi kebutuhan keselamatan kerja (K3 laboratorium) sekaligus realistis secara ekonomi (`~Rp7,8 juta` vs robot industri komersial).
