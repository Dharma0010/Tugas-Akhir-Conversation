# PROGRESS — Tugas Akhir Capstone Design (Kelompok RNH4)

## 1. Identitas Proyek & Tautan Aktif
- **Judul (ID):** Lengan Robot Pengendali Jarak Jauh untuk Keamanan Pengguna
- **Judul (EN):** *Remote-Controlled Robotic Arm for User Safety*
- **Kelompok:** RNH4 — Agung Setia Dharma (`101022300325`) & Monica Rizkia Nanda (`101022330033`)
- **Program Studi:** S1 Teknik Elektro, Fakultas Teknik Elektro, Universitas Telkom (2026)
- **Narasumber Wawancara (`referensi/CP 1-1.docx`, 25 September 2026, Bandung):** Ramdhan Nugraha, S.Pd., M.T., Ph.D. & Dr. Ig. Prasetya Dwi Wibawa, S.T., M.T.
- **Google Docs Laporan Utama (Aktif, Tab `t.0`, Editor: `agungsetiajr433@gmail.com`):**  
  https://docs.google.com/document/d/1MNcoxg_6d18E4izaUz3pKhejYUhC2WZiITygJAN_t9A/edit?tab=t.0
- **Google Sheets RAB & BOM Aktif (Tab: `MOVEO BCN3D`, `Parol6`, `BOM Prototype`, `BOM Produksi Massal`):**  
  https://docs.google.com/spreadsheets/d/1ofrkJgbaiaRvzTScUtwkD341mpkO34sCA4dksZIcmpI/edit?usp=sharing
- **Template Acuan Google Sheets BOM:**
  - Template 1 (BOM Prototype, 8 kolom): https://docs.google.com/spreadsheets/d/1KD0o-Xs3s7FjsaEA9bzIXitoh0pSCdd2Nt_xwK09nX8/edit?usp=sharing
  - Template 2 (BOM Produksi Massal, 10 kolom): https://docs.google.com/spreadsheets/d/1f-v9Gm_RS3um0pb-VQQtIifjNri2Y4ZxJDOTtM2ZGU8/edit?usp=sharing
- **Sumber Riwayat Diskusi:** [Audit Bab I dan Bab II TA-CD](conversation://724a9c61-ca10-4f36-a076-45a030b94f68) (10–15 Desember 2026)

---

## 2. Keputusan Teknis & Aturan Terkunci

### A. Spesifikasi Teknis Final (`S1`–`S9`, BAB II & Verifikasi `V-1`–`V-9`)
1. **Ukuran Gelas Kimia 250 mL (`S1`):** Diseragamkan menjadi **diameter `≤ 80 ± 2 mm`**, **tinggi `≤ 100 ± 2 mm`**, volume `≤ 250 mL`, beban total **`≤ 500 ± 25 g`**, selip vertikal `Δz ≤ 1,0 mm` *(mengoreksi kontradiksi geometri fatal lama `40 × 70 mm` yang hanya ~88 mL dan melonggarkan wawancara awal `70 × 95 mm`)*.
2. **Ruang Kerja Lengan 6-DOF (`S2`):** Radius `400 ± 10 mm`, **tinggi angkat `0–300 mm`** *(wajib `300 mm` karena tinggi gelas `100 mm` → $z_{\min} = 100 + 100 + 50 = 250\text{ mm}$ + cadangan manuver `50 mm`)*, putar dasar `≥ 250°`, sudut tuang `≥ 120°`, *repeatability* `≤ ±2,0 mm` (rumus ISO 9283 dari `[16]`).
3. **Tiga Pilar Fokus Penelitian (Jembatan Capstone Design → Skripsi/Jurnal):**
   - **Pilar 1 — Visi (`S3`):** Deteksi gelas kimia `≥ 90%`, waktu proses `≤ 3,0 s`, galat lokalisasi bidang `≤ ±5,0 mm`.
   - **Pilar 2 — Kehalusan Penuangan (`S4`):** Waktu siklus `≤ 60 ± 5 s`, tumpahan di luar wadah tujuan `≤ 5,0 mL` (`≤ 2,0%`). Verifikasi `V-4` menggunakan **perbandingan massa air sebelum dan sesudah penuangan** dengan timbangan digital `0,1 g` ($\rho_{\text{air}} \approx 1,0\text{ g/mL}$).
   - **Pilar 3 — Pengukuran Massa Cairan Tertuang (`S5`):** Rentang `0–250 g`, galat `≤ ±5,0 g` terhadap timbangan acuan. Di BAB II ditulis abstrak (tanpa menyebut kata `"load cell"`), lalu di BAB III diimplementasikan memakai ***load cell* yang dipasang di antara *wrist* dan *gripper***.
4. **Komunikasi Berkabel (`S6`):** Sesuai bimbingan ulang dengan *user*, tautan jarak jauh **`15 ± 1 m`** diubah total dari nirkabel/Wi-Fi menjadi **koneksi kabel (RS-485 serial + kabel video)** untuk mencegah latensi acak dan *data loss* (target latensi video `≤ 300 ms`, *data loss* `0%`).
5. **Keselamatan & Antarmuka (`S7`–`S8`):** Henti darurat atau kabel terputus menghentikan lengan dalam **`≤ 0,5 s`** sambil menjaga penjepit terkunci (*fail-safe hold*, `S7`); antarmuka operator maksimal **`≤ 4` langkah perintah utama** dengan waktu inisiasi `≤ 30 s` (`S8`).
6. **Constraint Ekonomi (`S9`):** Pagu biaya prototipe **`≤ Rp8.500.000,00`**, diverifikasi melalui metode Analisis penjumlahan tabel BOM (`V-9` merujuk `Tabel 3.20`).
7. **Pemangkasan Spesifikasi *Over-Engineered*:** Menghapus spesifikasi yang tidak disinggung di `CP 1-1` dan membebani pengujian CD-5 — yaitu spesifikasi daya AC 220 V / `≤ 150 W` (lama `S8`), uji tahan kimia 30 menit & `IP54` (lama `S9`), serta log aktivitas `100%` (lama `S11`) — beserta referensi yatim `[20]` (Shah dkk.) dan `[21]` (IEC 60529).

### B. Kunci Konsistensi Diagram BAB III (Mengacu `M11` Slide 21–29)
- **3 Input & 3 Output Baku (100% Identik & Urut Atas→Bawah pada Level 0, *Function Tree*, dan Level 1):**
  - **Input (Kiri):** (1) `Masukan Perintah Operator` *(mencakup perintah normal & henti darurat)*, (2) `Gelas Kimia Berisi Cairan`, (3) `Sumber Daya Listrik` *(masuk di kiri bawah tanpa blok catu daya terpisah di Function Tree & Level 1)*.
  - **Output (Kanan):** (1) `Cairan Kimia Terpindah dan Tertuang` *(menghapus output tak perlu "Gelas Kimia pada Posisi Akhir" & "Wadah Tujuan")*, (2) `Informasi Massa Cairan Tertuang` *(menghapus imbuhan `"dan Status Sistem"` agar 1 garis lurus bersih tanpa cabang rancu)*, (3) `Tampilan Video Pemantauan dan Posisi Objek` *(keluar langsung dari deteksi visual/kamera)*.
- ***Function Tree* (`Gambar 3.2`):** 4 sub-fungsi kalimat tegas (`Mendeteksi posisi gelas kimia (x, y)`, `Mengendalikan gerak lengan atau berhenti jika darurat / kabel putus`, `Menjepit, memindahkan, dan menuang cairan gelas kimia`, `Menghitung massa cairan tertuang dari selisih berat gelas`), 100% searah kiri→kanan, panah hitam solid tanpa label aliran/legenda warna.
- **Diagram Blok Level 1 (`Gambar 3.3` & `Tabel 3.1`):** 6 modul 100% searah kiri→kanan (`0` panah bolak-balik `<-->`): `Antarmuka Kendali dan Henti Darurat`, `Kamera Area Kerja`, `Unit Kontrol`, `Lengan Robot 6-DOF dan Penjepit`, `Sensor Massa (Load Cell)`, `Layar Pemantau Operator`.
- **Diagram Blok Level 2 (`Gambar 3.4`–`3.8`, `M11` Hal. 26):** 5 sub-diagram (`2a Catu Daya`, `2b Antarmuka Kendali dan Henti Darurat`, `2c Unit Kontrol`, `2d Lengan Robot 6-DOF`, `2e Sensor Berat`) dengan Input dari keluaran blok sebelumnya dan Output ke blok berikutnya/akhir. Input `2a` disamakan menjadi `Sumber Daya Listrik` (tanpa kata `AC`) dan tanpa garis batas putus-putus; seluruh judul atas di dalam gambar dihapus (cukup *caption* dokumen). `Kamera Area Kerja` & `Layar Pemantau Operator` unit tunggal sehingga tidak dipecah.
- **Gaya Visual Diagram Draw.io:** Warna seluruh blok diseragamkan (`#F8FAFC` / tepi `#64748B`) mengikuti kotak Input/Output dengan panah hitam solid, validasi `0 error, 0 warning, 0 crossing`.
- ***Flowchart* Level 2 (`Gambar 3.9`):** 1 *flowchart* vertikal terpadu (`Start` → `End`) berstandar ISO 5807 dengan cabang darurat *fail-safe* merah di kanan menuju `End` dan 1 jalur ulang siklus bersih di kiri luar.

### C. Aturan Gaya Bahasa, Tipografi, & Standar Penulisan
- **Persona Penulisan:** Mahasiswa S1 Teknik Elektro tingkat akhir — lugas, objektif, formal IEEE berbahasa Indonesia, tanpa *over-engineering*, dan **bebas *meta-writing*** (dilarang menuliskan aturan slide/rubrik seperti `"seratus persen identik"`, `"kata benda"`, `"PLAN_BAB3.md"`, atau penjelasan tanda `[LENGKAPI]` di badan laporan).
- **Sitasi Standar *Engineering*:** Proporsional dan wajar (dipangkas `18 → 3` penyebutan eksplisit: `SNI 8588:2018` & `IEC 60204-1` di `1.1.3.1.d`, serta `ISO 9283` di `S2` untuk rumus *repeatability* `[16]`); kota/negara pada Daftar Pustaka mengikuti kantor pusat lembaga penerbit (`Geneva, Switzerland` untuk ISO/IEC; `Jakarta, Indonesia` untuk SNI).
- **Tipografi Google Docs:** Times New Roman `12 pt` (isi) & `10 pt` (tabel/*caption*), spasi baris seragam **`1,5`**, spasi paragraf seragam (`H2 12/6`, `H3 10/4`, `H4 8/3`, isi `0/6`, poin `0/4`, bullet `0/3`), indentasi baris pertama `28 pt` (~1 cm) pada paragraf isi & `0 pt` pada poin/lanjutan persamaan, **`pageBreakBefore: true`** di setiap BAB (`BAB I`, `BAB II`, `BAB III`, `LAMPIRAN B`).
- **Persamaan & *Caption*:** Persamaan display menggunakan tabel `1×2` *borderless* `[418, 50]` pt dengan nomor rata kanan `(2.1)`–`(2.9)` dan `(3.1)`–`(3.4)`, `SUBSCRIPT` native (`0` garis bawah `_`), jarak atas-bawah seimbang (`3 pt`). *Caption* gambar/tabel hanya **bold pada label & nomor** (mis. **`Gambar 3.1`**, **`Tabel 3.20`**), keterangannya reguler.
- **Aturan Anti-Fabrikasi & Matriks Pemilihan (`3.3`):** Tidak mengarang datasheet/harga; 16 matriks memakai format `12×5` (bobot tepat `100%`, skor `1 / 0 / -1`, kolom terpilih diarsir `#D9D9D9`), dan seluruh 32 kandidat pembanding wajib punya keunggulan teknis/ekonomis nyata (bukan pelengkap).

---

## 3. Spesifikasi Hardware, Software, & Finansial Terpilih

### A. Hardware Terpilih — Basis Mekanik PAROL6 6-DOF (16 Matriks Sub-bab 3.3, `Tabel 3.2`–`3.18`)
| Tabel | Sub-modul | Komponen Terpilih (`Lanjutkan? = Ya`) | Harga Acuan | Skor |
| :-: | :--- | :--- | :---: | :-: |
| **3.2** | PSU Utama AC-DC | PSU Switching Jaring 24V 10A *(RAB)* | Rp195.000 | 0,60 |
| **3.3** | Step-Down DC-DC | Regulator Onboard BTT + Buck XL4015 | Rp25.000* | 0,55 |
| **3.4** | Sakelar & Pengaman | On/Off 12 mm + Sekring Onboard & GX16/XT30 *(RAB)* | Rp57.002 | 0,50 |
| **3.5** | Terminal Operator | Laptop / PC Operator *(Aset Tim/Lab)* | Rp0 | 0,80 |
| **3.6** | Emergency Stop | Tombol Jamur E-Stop NC LA38 + PG7 *(RAB)* | Rp25.700 | 0,55 |
| **3.7** | Komunikasi Kabel | Transceiver RS-485 (STP 15 m) + Kabel Video 15 m | Rp310.000* | 0,60 |
| **3.8** | Kamera Area Kerja | Webcam USB 1080p Logitech Brio 100 | Rp565.000* | 0,70 |
| **3.9** | Unit Komputasi Visi | Laptop / PC Operator — Host Visi *(Aset Tim/Lab)* | Rp0 | 0,80 |
| **3.10** | Mikrokontroler | **BTT Octopus Pro V1.1** *(RAB Alternatif)* | Rp1.120.000 | 0,60 |
| **3.11** | Aktuator 6 Sendi | **6× Motor Stepper NEMA 17** *(RAB)* | Rp777.200 | 0,85 |
| **3.12** | Driver Aktuator | **6× BTT TMC5160 Pro** *(RAB)* | Rp1.740.000 | 0,65 |
| **3.13** | Rangka Mekanik | **3D Print Filamen ABS/PETG 3 kg** *(RAB)* | Rp461.550 | 0,45 |
| **3.14** | Sensor Homing | **3× Limit Switch ZW12-3 + 3× Sensor Induktif** *(RAB)* | Rp392.200 | 0,65 |
| **3.15** | Penjepit (*Gripper*) | **Pneumatic Gripper MHZ2-16D + Katup 5/2 & Jari Ekstensi** *(RAB)* | Rp586.974 | 0,60 |
| **3.16** | Lapisan Kontak | Karet Silikon 2 mm | Rp45.000* | 0,60 |
| **3.17** | Sensor Massa & ADC | **Straight-Bar Load Cell 1 kg YZC-131 + HX711 (24-bit)** | Rp40.000* | 0,85 |

*\*Periferal tambahan di luar rincian mekanik/elektronika dasar PAROL6 pada tab `Parol6` lama — sudah digabungkan ke tab `BOM Prototype` & `BOM Produksi Massal`.*

### B. Arsitektur Software & Kendali
- **Host Visi & Antarmuka Operator (Laptop/PC):** Menangkap *stream* video dari `Logitech Brio 100`, menjalankan deteksi posisi gelas kimia `(x, y)` (`S3`), menampilkan *live video* (`≤ 300 ms`) + nilai massa cairan tertuang (gram), serta menyediakan 4 tombol kendali utama (`(12)` Deteksi/Pilih Titik Ambil, `(13)` Pilih Titik Tujuan, `(14)` Mulai Eksekusi Siklus, `(15)` Henti Darurat Jarak Jauh).
- **Firmware Pengendali Gerak (`BTT Octopus Pro V1.1`):** Komunikasi serial `RS-485` (`15 m`) dua arah, interpolasi lintasan 6 sendi halus (`6× TMC5160 Pro`), *homing* (3× `ZW12-3` + 3× induktif), kendali katup 5/2 *gripper* `MHZ2-16D`, akuisisi massa `YZC-131 + HX711` (selisih sebelum & sesudah penuangan), serta *watchdog* putus kabel + interupsi E-Stop (`≤ 0,5 s` *fail-safe hold*).

### C. Ringkasan Biaya, Finansial, & Bisnis (Sub-bab 3.5 — Acuan `PPT _ Bisnis dan Pasar.pdf`)
- **Koreksi Bug RAB Lama:** Rumus `T47` pada tab `Parol6` sebelumnya menghitung ganda `BTT Octopus Pro V1.1` (`Rp1.120.000`), sementara baut `M2 10 mm` (`Rp5.000`) dan `Joint 3 belt HTD3 342` (`Rp60.000`) belum terjumlah. Sudah dikoreksi pada 2 tab baru di Google Sheets RAB.
- **BOM Prototipe (`Tabel 3.20`, 41 item eceran 1 unit):** **`Rp7.799.016,00`** *(memenuhi `S9 ≤ Rp8.500.000,00`)*.
- **BOM Produksi Massal (`Tabel 3.21`, 41 item batch awal 10 unit, diskon grosir 12%–18%):** Biaya produksi per alat **`Rp6.571.500,00`** (total belanja MOQ `Rp65.755.000,00`).
- **Biaya Pengembangan per Unit (`3.5.1.2`, `Tabel 3.22`, Persamaan `(3.2)`):** `Rp6.571.500,00` + Variabel Manufaktur `Rp1.550.000,00` (SDM, 3D print & *finishing*, kalibrasi QC, *packaging*) = **`Rp8.121.500,00`**.
- **Harga Jual & Margin (`3.5.2.1`, Persamaan `(3.3)`):** Benchmark pasar (*myCobot 280 Pi* Rp26,5–35 jt, *Dobot Magician* Rp29–35 jt, *myCobot 320* Rp34–62 jt, *Niryo Ned2* >Rp50 jt) → Harga jual penetrasi kampus **`Rp15.000.000,00`** → Margin **`Rp6.878.500,00` (`45,9%`)**.
- **Investasi Awal & BEP (`3.5.2.2`, `Tabel 3.23`, Persamaan `(3.4)`):** Batch minimum `10 unit` → *Initial Cost of Investment* **`Rp81.215.000,00`** → **BEP = `6 unit` (`5,41 unit`)**.
- **Model Bisnis & Kelayakan (`3.5.3`–`3.5.4`, `Tabel 3.24`):** *Lean Canvas* 9 blok non-teknis sesuai Slide 14–31 (Problem 1 paragraf rumus Slide 29 + bukti `CP 1-1`, 4 poin Customer Utama & 3 poin Customer Sekunder, Key Metrics murni *Business KPIs*), serta 5 jawaban evaluasi kelayakan bisnis (Slide 26–27).

---

## 4. Daftar File & Aset yang Sudah Dibuat / Diperbarui

### A. File Lokal (Workspace `TA/tugas-akhir/`)
- `AGENTS.md`, `PROGRESS.md`, `.gitignore` — Instruksi wajib proyek, pelacakan progres, dan pengecualian file sementara (termasuk `*.bkp`, `*.dtmp`, `.$*`, `~$*`).
- `konteks/REVIEW_BAB1_2.md` — Hasil audit kritis BAB I–II lengkap dengan revisi ukuran gelas `≤ 80 × 100 mm`.
- `konteks/PLAN_BAB3.md` — Blueprint terstruktur BAB III (`3.1`–`3.5`).
- `referensi/Laporan TA-CD2-5_BS1_TE_Kelompok_RNH4_REVISI_BAB1_2.docx` — Arsip `.docx` lokal revisi awal dengan *native* Word Equation (`m:oMath`) sebelum migrasi penyuntingan penuh ke Google Docs *(arsip asli `Laporan TA-CD2-5_BS1_TE _Kelomopk RNH4.docx` dan `CP 1-1.docx` tetap utuh, read-only)*.
- `diagram/Diagram_BAB3/` — **9 file `.drawio` + 9 file `.png`** (semua tervalidasi `0 error, 0 warning, 0 crossing`):
  - `01_Diagram_Blok_Level_0` (`Gambar 3.1`)
  - `02_Diagram_Pohon_Fungsi` (`Gambar 3.2`)
  - `03_Diagram_Blok_Level_1` (`Gambar 3.3`)
  - `04_Flowchart_Level_2_Sistem` (`Gambar 3.9`)
  - `05a_Diagram_Blok_Level_2a_Catu_Daya` (`Gambar 3.4` — sudah terpasang di Google Docs)
  - `05b_Diagram_Blok_Level_2b_Antarmuka_Kendali` (`Gambar 3.5` — sudah terpasang di Google Docs)
  - `05c_Diagram_Blok_Level_2c_Unit_Kontrol` (`Gambar 3.6` — sudah terpasang di Google Docs)
  - `05d_Diagram_Blok_Level_2d_Lengan_Robot_6DOF` (`Gambar 3.7` — sudah terpasang di Google Docs)
  - `05e_Diagram_Blok_Level_2e_Sensor_Berat` (`Gambar 3.8` — sudah terpasang di Google Docs)

### B. Dokumen Daring (Google Workspace)
- **Google Docs Utama (`1MNcoxg_6d18E4izaUz3pKhejYUhC2WZiITygJAN_t9A`):** BAB I, BAB II, BAB III, Daftar Pustaka (`[1]`–`[19]`), dan Lampiran B telah direvisi dan diformat berstandar IEEE.
- **Google Sheets RAB (`1ofrkJgbaiaRvzTScUtwkD341mpkO34sCA4dksZIcmpI`):** Penambahan 2 tab aktif berformula (`BOM Prototype` & `BOM Produksi Massal`) sesuai kedua template dosen.

---

## 5. Ringkasan Revisi yang Sudah Selesai (BAB I – BAB III)

- [x] **Sampul, Pengesahan, Orisinalitas, & Timeline:** Judul Inggris ditambahkan, data dummy (`Axel/Chloe/Nathan`) diganti Agung & Monica, titik dua ganda (`: :`) dihapus, baris revisi `CD 2` diisi, *page break* antar BAB diaktifkan.
- [x] **BAB I:** Dimensi gelas diselaraskan ke `≤ 80 × 100 mm`, kalimat terpotong/konjungsi tak baku/*typo* diperbaiki, skor `Tabel 1.1` dikoreksi (`4,20` vs `4,60`), penomoran `Gambar 1.1`–`1.3` dirapikan, komunikasi diubah ke **kabel**, pengukuran massa & pagu BOM ditambahkan, sitasi standar disederhanakan.
- [x] **BAB II:** Dirampingkan ke **9 spesifikasi (`S1`–`S9`) & 9 verifikasi (`V-1`–`V-9`)** dengan *traceability* utuh `KF1`–`KF4`, `KNF1`–`KNF4`, `C1`–`C2` pada `Tabel 2.1` dan poin `B. Asal kebutuhan`; 9 persamaan display `(2.1)`–`(2.9)` + *subscript* native; sitasi `[14]` → `[16]` diperbaiki; rujukan `V-9` diselaraskan ke `Tabel 3.20`.
- [x] **BAB III:** Naskah penuh `3.1`–`3.5.4` (menggantikan template "Tanaman Tomat"), *meta-writing* & *bridging* berlebih dihapus, **24 tabel data (`Tabel 3.1`–`3.24`)**, 16 matriks keputusan `12×5` terisi penuh tanpa `[LENGKAPI]`, **4 persamaan `(3.1)`–`(3.4)`**, Sub-bab `3.5` & Lean Canvas selaras `PPT _ Bisnis dan Pasar.pdf`, serta **5 gambar Level 2 (`Gambar 3.4`–`3.8`) sudah terpasang** di Google Docs.
- [x] **Daftar Pustaka & Lampiran B:** `[17]` dipisah menjadi `[17]` & `[18]`, pustaka yatim `[20]`–`[21]` dibersihkan, dan Lampiran B diganti wawancara asli dari `CP 1-1.docx`.
- [x] **Audit Tipografi Menyeluruh BAB I–III:** `0` *hanging indent* (`128 → 0`), `330` paragraf seragam `1,5` spasi, `68` baris kosong ganda dihapus, `40` *caption* gambar/tabel seragam bold hanya pada label & nomor.

---

## 6. Langkah Selanjutnya (Next Steps)

### Prioritas 1 — Finalisasi Gambar & Administrasi Dokumen (Google Docs)
- [ ] Pastikan/sisipkan gambar PNG final di Google Docs untuk **`Gambar 3.1`** (`01_Diagram_Blok_Level_0.png`), **`Gambar 3.2`** (`02_Diagram_Pohon_Fungsi.png`), **`Gambar 3.3`** (`03_Diagram_Blok_Level_1.png`), dan **`Gambar 3.9`** (`04_Flowchart_Level_2_Sistem.png`) *(karena yang baru dipasang otomatis adalah `Gambar 3.4`–`3.8`)*.
- [ ] Buat & sisipkan gambar ilustrasi Sub-bab `3.4.1`: **`Gambar 3.10`** (Unit Manipulator Meja Laboratorium berlabel `(1)`–`(10)`) dan **`Gambar 3.11`** (Antarmuka Operator berlabel `(11)`–`(15)`), serta sketsa konsep dua ruangan di `3.1` bila diperlukan.
- [ ] Lengkapi placeholder administratif: tanggal pengesahan, jumlah halaman, nama Pembimbing 1 & 2, email `@student.telkomuniversity.ac.id` pada Lembar Pengesahan/Orisinalitas.
- [ ] Tulis **Kata Pengantar**, **Ucapan Terima Kasih**, serta **Abstrak (ID) & Abstract (EN)**.
- [ ] Lengkapi nama penulis pada **Daftar Pustaka `[19]`** (*"Usability in human-robot collaborative workspaces"*).
- [ ] Isi biodata asli Agung & Monica pada **Lampiran A (CV)**, serta lengkapi **Lampiran C** (produk eksisting) & **Lampiran D** (datasheet komponen terpilih BAB III).
- [ ] Perbarui otomatis **Daftar Isi, Daftar Gambar, dan Daftar Tabel** setelah seluruh gambar & halaman final.

### Prioritas 2 — Persiapan Implementasi (CD-4) & Pengujian / Skripsi (CD-5)
- [ ] Validasi kebutuhan suplai udara tekan / mini kompresor untuk *gripper* pneumatik **`MHZ2-16D` + katup 5/2** serta verifikasi mekanisme *fail-safe hold* (tetap mengunci gelas saat daya/kabel putus, `S7`).
- [ ] Rancang metode kalibrasi & pembacaan **`Load Cell YZC-131 + HX711`** di antara *wrist* dan *gripper* (`S5`) — kompensasi sudut kemiringan ($\cos\theta$) atau penimbangan diferensial pada posisi tegak sebelum & sesudah penuangan.
- [ ] *(Opsional)* Sinkronkan teks Level 2a–2e dan angka BOM final (`Rp7.799.016`) di `konteks/PLAN_BAB3.md` agar 100% menyamai versi Google Docs terkini.

### Catatan Teknis Workflow (Penting untuk Sesi Berikutnya)
- Jangan pernah mengubah file asli `referensi/Laporan TA-CD2-5_BS1_TE _Kelomopk RNH4.docx` maupun `referensi/CP 1-1.docx`.
- Saat memakai CLI `gdocs`, panggil langsung perintah `gdocs` di PowerShell (jangan lewat Python `subprocess` karena kredensial OAuth tidak terinjeksi), dan tambahkan `--comments=false` pada pembacaan jika `drive.googleapis.com` terkena *rate limit*.

---

## 7. Log Pembaruan
| Tanggal | Ringkasan Perubahan |
| :--- | :--- |
| 2026-12-10 s.d. 2026-12-15 | Audit BAB I–II, revisi menyeluruh BAB I–III di Google Docs (`S1`–`S9`, 24 tabel, 16 matriks `12×5`, Sub-bab 3.5 & Lean Canvas, audit tipografi IEEE), pembaruan Google Sheets RAB (`BOM Prototype` & `BOM Produksi Massal`), serta pembuatan 9 diagram Draw.io + PNG (`01`–`04`, `05a`–`05e`, pemasangan `Gambar 3.4`–`3.8` di Google Docs). |
| 2026-12-21 | Penataan ulang folder proyek ke `TA/tugas-akhir/` (`konteks/`, `diagram/`, `referensi/`), pembaruan `AGENTS.md` dengan 4 instruksi wajib proyek, serta konsolidasi penuh riwayat & progres ke `PROGRESS.md`. |
