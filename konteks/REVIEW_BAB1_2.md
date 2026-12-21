# REVIEW KRITIS DOKUMEN TUGAS AKHIR CAPSTONE DESIGN (BAB I & BAB II)

**Judul Proyek:** Lengan Robot Pengendali Jarak Jauh untuk Keamanan Pengguna  
**Kelompok / Penyusun:** Kelompok RNH4 — Agung Setia Dharma (101022300325) & Monica Rizkia Nanda (101022330033)  
**Dokumen yang Diaudit:** `Laporan TA-CD2-5_BS1_TE _Kelomopk RNH4.docx` (BAB I & BAB II, beserta kelengkapan awal dan lampiran)  
**Referensi Acuan Audit:**
- Standar Laporan Formal IEEE / IEEE Std 1233-1998 (*Guide for Developing System Requirements Specifications*)
- Pedoman CD-1 (`M1_Project Proposal_WHM.pdf`) & Catatan Hasil Wawancara (`CP 1-1.docx`)
- Pedoman CD-2 (`Slide M3 CD-2 Spesifikasi dan Verifikasi MKH--.pdf`)

> **Ringkasan Eksekutif Reviewer:**  
> BAB I dan BAB II telah membangun alur masalah keselamatan operator laboratorium kimia hingga pemilihan konsep manipulator 6-DOF dengan cukup baik serta mulai mengintegrasikan standar relevan (ISO/TS 15066, ISO 3819, ISO 9283, SNI 8588:2018, IEC 60204-1). Namun, ditemukan **5 kontradiksi angka kritis** (terutama dimensi fisik gelas kimia 250 mL yang menyalahi hukum geometri), **putusnya *traceability*** pada seluruh *Constraints* (`1.1.3.1`) dan Kebutuhan Fungsional ke-4 (`1.1.4`), **kekosongan parameter krusial** untuk kriteria pemilihan komponen BAB III (batas biaya, batas daya listrik, *footprint*/massa robot, akurasi lokalisasi visual, dan ketahanan kimia), serta **sisa *placeholder* template** di halaman muka dan lampiran. Seluruh temuan berikut **wajib diselaraskan sebelum atau seiring penyusunan BAB III**.

---

## 1. Audit Benang Merah Masalah → Kebutuhan → Spesifikasi (*Traceability* BAB I ke BAB II)

### 1.1 Matriks Pemetaan *Traceability* Aktual (BAB I → BAB II)

| Sumber di BAB I | Butir Kebutuhan / Batasan di BAB I | Pemetaan di Tabel 2.1 | Spesifikasi Terukur di Sub-bab 2.1 | Status Benang Merah |
| :--- | :--- | :--- | :--- | :--- |
| **1.1.4 Kebutuhan Fungsional (1)** | Mengambil, memindahkan, serta menuang/mencampurkan isi gelas kimia (`≤ 40 mm`, `≤ 70 mm`, `±250 mL`) pada posisi bervariasi secara semi-otonom | `K1` | `Spesifikasi #1`, `#2`, `#3`, `#4` | **TERPETAKAN (Bermasalah pada angka dimensi & massa)** |
| **1.1.4 Kebutuhan Fungsional (2)** | Dikendalikan & dipantau jarak jauh hingga `±15 m` di dalam ruangan secara nirkabel | `K2` | `Spesifikasi #5` | **TERPETAKAN** |
| **1.1.4 Kebutuhan Fungsional (3)** | Mudah dioperasikan laboran dengan pengawasan manusia, henti darurat, dan perilaku aman saat koneksi terputus | `K3` | `Spesifikasi #6`, `#7` | **TERPETAKAN (Kontradiksi waktu henti `0,5 s` vs `1,0 s`)** |
| **1.1.4 Kebutuhan Fungsional (4)** | Material kontak tahan cairan kimia, efisiensi konsumsi daya, serta standar keselamatan mesin & kelistrikan | *(Tidak ada di Tabel 2.1)* | Hanya tersirat sebagian pada `S1` (karet pelapis) & `S6` (E-Stop IEC 60204-1) | **PUTUS (Belum ada spesifikasi daya, ketahanan kimia, & proteksi kelistrikan)** |
| **1.1.4 Kebutuhan Non-Fungsional (1–4)** | Menahan beban tanpa selip/tumpahan; akurasi & waktu siklus cepat; latensi tampilan & respons henti darurat minimal; antarmuka *user-friendly* | Terserap ke `K1`, `K2`, `K3` | `S1`, `S2`, `S4`, `S5`, `S6`, `S7` | **TERPETAKAN** |
| **1.1.3.1.a Ekonomi, Manufakturabilitas** | Hanya menyebut ukuran objek & posisi bervariasi; tidak ada batas biaya meskipun **1.2.1.4** menyebut sifat *low-cost* | *(Tidak ada kode `C1` di Tabel 2.1)* | *(Tidak ada spesifikasi biaya)* | **PUTUS TOTAL** |
| **1.1.3.1.b–e K3, Keberlanjutan, Legal/Standar, Etika** | Minimalkan tumpahan/ledakan, SNI 8588:2018, IEC 60204-1, SNI ISO 45001:2018, supervisi operator | *(Tidak ada kode `C2..Cn` di Tabel 2.1)* | Narasi `S6` menyebut `"C1"`, namun `C1` tidak pernah didefinisikan di Tabel 2.1 | **PUTUS (Rujukan menggantung / *dangling reference*)** |
| **1.2.1.2 Fungsi Dasar (6)** | Penyediaan dan pengaturan catu daya seluruh subsistem | *(Tidak ada)* | *(Tidak ada)* | **PUTUS TOTAL** |
| **1.2.1.3 Fungsi Tambahan (1–3)** | (1) Indikator status sistem, (2) Pengenalan objek gelas kimia, (3) Pencatatan log aktivitas | Hanya poin (2) masuk ke `K1` (`S3`) | Poin (1) dan (3) **tidak memiliki spesifikasi & rencana uji** | **TIDAK SINKRON** |

### 1.2 Temuan Putusnya Benang Merah (*Unmapped Needs & Constraints*)

1. **Absennya Kolom/Baris *Constraints* (`C1, C2, ...`) di Tabel 2.1:**  
   Sesuai pedoman `Slide M3 CD-2` (hlm. 26–27), seluruh kebutuhan (`1.1.4`) **dan** *constraints* (`1.1.3.1`) wajib masuk ke kolom kiri Tabel 2.1 dengan kode eksplisit (`K1..Kn`, `C1..Cn`). Saat ini Tabel 2.1 hanya memuat `K1, K2, K3`. Akibatnya, ketika narasi `Spesifikasi #6` merujuk `"batasan standar keselamatan mesin pada C1"`, pembaca/penguji tidak menemukan definisi `C1` di Tabel 2.1.
2. **Kebutuhan Fungsional ke-4 (`1.1.4`) & Fungsi Dasar ke-6 (`1.2.1.2`) Terlupakan di BAB II:**
   - **Daya & Catu Daya:** Tidak ada satu pun spesifikasi di BAB II yang mengatur batas tegangan masukan (mis. AC 220 V / DC 24 V), konsumsi daya maksimum sistem (Watt), atau kestabilan regulasi daya saat 6 sendi bergerak bersamaan. Padahal, di Daftar Pustaka tercantum referensi `[19]` tentang *Energy Consumption in Arm Robot* yang tidak pernah disitasi.
   - **Ketahanan Material Kontak terhadap Bahan Kimia:** Belum ada spesifikasi ketahanan kimia (mis. tahan paparan pelarut/asam encer standar tanpa degradasi mekanis) dan rencana verifikasinya.
3. **Sifat Solusi *Low-Cost* & *Constraint* Ekonomi Tidak Punya Target Angka:**  
   Sub-bab `1.1.3.1.a (Ekonomi, manufakturabilitas)` tidak menyebutkan batas biaya/anggaran sama sekali (malah mengulang dimensi gelas kimia). Akibatnya, BAB II tidak memiliki spesifikasi batas biaya produksi per unit (`Biaya produksi ≤ Rp ...`), sehingga di BAB III tidak ada angka pembanding resmi untuk kriteria **Harga** pada Matriks Keputusan (`3.3`) maupun validasi *Bill of Materials* (`3.5.1`).
4. **Ketidaksinkronan Fungsi Tambahan (`1.2.1.3`):**  
   *Pengenalan objek berupa gelas kimia* diklasifikasikan sebagai **Fungsi Tambahan** di BAB I (`1.2.1.3`), namun di BAB II dinaikkan menjadi spesifikasi inti pada `K1` (`Spesifikasi #3`). Sebaliknya, *Indikator status sistem* dan *Pencatatan log aktivitas* belum diturunkan menjadi spesifikasi maupun metode verifikasi (inspeksi/demonstrasi) di BAB II.

### 1.3 Temuan Kontradiksi Angka Fatal Antar-Bab dan Intra-Bab

| No | Parameter | Angka di Sumber A | Angka di Sumber B | Dampak & Analisis Teknis |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Dimensi Gelas Kimia 250 mL** | `CP 1-1.docx`, `1.1.1.b`, `1.1.3`, `1.1.3.1.a`, `1.2.1`: **Diameter maks `70 mm`, tinggi maks `95 mm`, volume `±250 mL`** | `1.1.4` (Kebutuhan Fungsional 1), `Tabel 2.1`, `S1`, `V-1`: **Diameter `≤ 40 ± 2 mm`, tinggi `≤ 70 ± 2 mm`, volume `≤ 250 mL`** | **KONTRADIKSI FISIKA FATAL.** Volume silinder luar berdiameter `40 mm` ($r = 2,0\text{ cm}$) dan tinggi `70 mm` ($h = 7,0\text{ cm}$) hanyalah $V = \pi r^2 h \approx \mathbf{87,96\text{ mL}}$ (mengabaikan ketebalan kaca). Pada standar **ISO 3819:2015** (`[13]`), ukuran ~`38 × 70 mm` adalah gelas kimia **50 mL**, bukan **250 mL**. **Keputusan Revisi Pengguna:** Tetapkan seragam menjadi **diameter maksimal `80 mm` dan tinggi maksimal `100 mm`** (volume `≤ 250 mL`), sehingga cukup longgar untuk menampung toleransi bibir/variasi gelas kimia 250 mL di laboratorium. |
| **2** | **Massa Beban Maksimum (`S1` & `V-1`)** | `Tabel 2.1`, judul `S1`, kriteria lulus `V-1`: **`450 ± 25 g`** | Perhitungan narasi `S1`: **`420 g`** → target **`500 g`** (marginal `475–525 g`); judul, kondisi uji, & prosedur `V-1`: **`500 ± 25 g` / `500 g`** | Inkonsisten di tiga tempat berbeda (`420 g` vs `450 ± 25 g` vs `500 ± 25 g`). Di `V-1`, kondisi uji memakai beban `500 g`, tetapi kriteria lulus tertulis `450 ± 25 g`. |
| **3** | **Ruang Kerja & Sudut Putar (`S2`)** | `Tabel 2.1`, judul `S2`, & `V-2`: Radius **`400 ± 10 mm`**, tinggi **`0–250 mm`**, putar dasar **`≤ 250°`** | Narasi perhitungan `S2`: Radius **`150–450 mm`** (diameter `900 mm`), tinggi **`0–300 mm`** ($z_{\min}=190\text{ mm}$ + cadangan $110\text{ mm}$), putar dasar **`0°–360°`** | Judul & tabel uji menyempitkan spesifikasi dari narasi perhitungannya sendiri. **Dampak Revisi Tinggi Gelas `100 mm`:** Tinggi minimum penuangan menjadi $z_{\min} = 100 + 100 + 50 = \mathbf{250\text{ mm}}$; oleh karena itu batas angkat vertikal di `S2` dan `V-2` **wajib mengacu ke `0–300 mm`** (bukan `0–250 mm`) agar tetap tersedia cadangan manuver vertikal `50 mm`. |
| **4** | **Waktu Henti Darurat (`S6` & `V-6`)** | `Tabel 2.1` & seluruh tabel `V-6` (judul, kriteria lulus): **`≤ 1,0 detik`** | Judul sub-bab `2.1.6 Spesifikasi #6` & rumus $d_{\text{henti}}$ (`0,5 × 100 mm/s × 0,5 s = 25,0 mm`): **`≤ 0,5 detik`** | Angka pada spesifikasi (`0,5 s`) dua kali lebih ketat daripada angka kriteria lulus verifikasi (`1,0 s`). |
| **5** | **Skor & Kesimpulan `Tabel 1.1` (`1.2.3`–`1.2.4`)** | `Tabel 1.1` baris Alternatif 1 (skor `4, 5, 5, 2, 5`, bobot `20%` rata): tertulis **`4.0`** | Hitungan matematis: $(4+5+5+2+5) \times 0,20 = \mathbf{4,20}$. Lalu narasi `1.2.4` menulis: *"Alternatif 2 ... memperoleh **4.60**, mengungguli **Alternatif 2** yang memperoleh **3.40**"* | Kesalahan penjumlahan di `Tabel 1.1` (`4.0` seharusnya `4.2`) serta salah ketik fatal nama alternatif dan angka pembanding di `1.2.4` (*Alternatif 2 mengungguli Alternatif 2 dengan 3.40*). |

---

## 2. Kesiapan Data BAB II untuk Dijadikan Kriteria Pemilihan Komponen di BAB III

### 2.1 Evaluasi Format Kartu Spesifikasi A–F & 5 Sifat Spesifikasi (IEEE Std 1233)

Pedoman CD-2 mewajibkan setiap sub-bab `2.1.x` berbentuk **Kartu Spesifikasi A–F** dan memenuhi **5 sifat** (*Abstrak, Traceable, Tidak Ambigu, Verifiable, Realistis*):
1. **Bagian E (Tabel Cek 5 Sifat) Hilang:** Seluruh sub-bab `2.1.1` hingga `2.1.7` belum menyertakan tabel cek 5 sifat (5 baris) sebagaimana diwajibkan pada *Checklist* CD-2. Penulisan paragraf narasi A–D dan F tanpa label bagian (`B. Asal Kebutuhan`, `C. Justifikasi Nilai`, dst.) juga menyulitkan audit cepat.
2. **Pelanggaran Sifat Abstrak (Kebocoran *Means* / Desain di BAB II):**
   - `2.1.1 (S1)` sudah menyebut *"lengan robot 6-DOF acuan"* dan *"lapisan bantalan elastomer/silikon"*. Seharusnya tetap abstrak (cukup nyatakan koefisien/performa anti-selip tanpa mengunci material silikon sebelum Matriks Keputusan di `3.3`).
   - `2.1.2 (S2)` menyebut *"manipulator 6-DOF"*.
   - `2.1.3 (S3)` menyebut *"kamera menangkap gambar"*. Seharusnya dinyatakan sebagai *"sensor/perangkat pengindera area kerja"* agar konsep tetap abstrak hingga diputuskan di BAB III.

### 2.2 Spesifikasi & Batasan yang Masih Kurang/Ambigu untuk Kriteria BAB III (`3.3`)

Untuk menyusun **Matriks Keputusan Komponen** (`3.3`) dan **Perkiraan Biaya / BOM** (`3.5.1`), data dari BAB II saat ini masih kekurangan 5 parameter teknis-ekonomis berikut:

1. **Batas Biaya Produksi / Target Anggaran Prototipe (`Rp`):**  
   Belum ada spesifikasi biaya maksimal pada BAB II. Kriteria *Harga* di Matriks Keputusan `3.3` memerlukan batas pagu yang jelas agar pemilihan prosesor AI, motor, *driver*, dan struktur rangka tetap konsisten dengan klaim *low-cost*.
2. **Batas Dimensi Alas (*Footprint*), Berat Total Robot (`kg`), & Kesesuaian Meja Lab/Lemari Asam:**  
   Narasi `S2` menyinggung kedalaman efektif *fume hood* `600–750 mm`, namun belum ada spesifikasi batas ukuran alas tumpuan (mis. `≤ 250 × 250 mm`) dan berat total manipulator agar stabil (tidak terguling saat lengan menjulur sejauh `400–450 mm` membawa beban `500 g`) serta mudah dipindahkan di laboratorium.
3. **Spesifikasi Catu Daya & Konsumsi Daya Maksimum (`V` / `W` / `A`):**  
   Belum ada spesifikasi tegangan masukan sumber (mis. AC `220 V ± 10%`, `50 Hz`) dan daya puncak/rata-rata maksimum. Tanpa angka ini, pemilihan *Power Supply*, *Buck Converter*, kabel, dan sekring proteksi di BAB III tidak memiliki kriteria lulus.
4. **Akurasi Lokalisasi Koordinat Visual (`mm`) & Rentang Sudut Pergelangan Penuangan (`°`):**  
   `Spesifikasi #3` baru membatasi persentase deteksi (`≥ 90%`) dan waktu (`≤ 3,0 s`), tetapi belum membatasi **galat estimasi posisi pusat gelas $(x, y)$ dalam mm** (yang secara langsung menentukan syarat lebar bukaan maksimum rahang *gripper* agar gelas tidak tertabrak saat didekati). Selain itu, `S2` hanya mengatur putar dasar (`250°` / `360°`), belum menetapkan rentang sudut kemiringan pergelangan untuk menuang (`≥ 120°–135°`).
5. **Ketahanan Lingkungan Kimia & Proteksi Selungkup (*IP Rating* / Material):**  
   Belum ada spesifikasi perlindungan terhadap cipratan/uap bahan kimia (mis. minimal setara `IP54` pada kotak elektronika/ujung lengan atau ketahanan material rahang penjepit terhadap pelarut/asam lemah) sebagaimana dituntut `1.1.4` poin 4.

### 2.3 Audit Rencana Verifikasi (Sub-bab 2.2: `V-1` s/d `V-7`)

1. **Baris `No = 1` (*Spesifikasi yang diuji*) Hilang di Semua Tabel:**  
   Seluruh tabel verifikasi (`V-1` s/d `V-7`) langsung dimulai dari nomor `2 (Metode)`. Padahal, pedoman `Slide M3 CD-2` (hlm. 35–36) mewajibkan baris `1` berisi kode dan kalimat lengkap spesifikasi di dalam tabel (atau tertulis konsisten sesuai format template).
2. **Ketidakpastian Alat Ukur Melanggar Rasio 4:1 & Resolusi Tidak Dicantumkan:**  
   - Kolom `Alat ukur` pada `V-1` s/d `V-7` hanya menulis nama alat (*Timbangan digital, jangka sorong, penggaris, meteran, stopwatch*) tanpa mencantumkan **kapasitas, resolusi, dan status kalibrasi**.
   - **Pelanggaran Kritis pada `V-2`:** Target *repeatability* adalah `≤ ±2,0 mm`. Aturan praktis alat ukur (`≤ 1/4` toleransi) menuntut resolusi alat ukur `≤ 0,5 mm`. Menggunakan *penggaris* dan *kertas milimeter blok* (resolusi `1 mm`) serta mengukur sumbu vertikal `z` secara manual di udara memiliki galat paralaks tinggi dan tidak memenuhi rasio `4:1`. Selain itu, rumus pada langkah 5 `V-2` terpotong kosong (`ΔL = .`) dan belum mengacu pada perhitungan statistik $RP_l = \bar{l} + 3S_l$ sesuai ISO 9283 yang diklaim di `2.1.2`.
   - **Pelanggaran Kritis pada `V-6`:** Mengukur waktu berhenti `≤ 0,5 s` (atau `≤ 1,0 s`) hanya dengan *stopwatch* manual sangat tidak akurat akibat waktu reaksi manusia (~`0,2–0,3 s`). Kamera video harus disertai spesifikasi *frame rate* minimum (mis. `≥ 60 fps`, resolusi `≤ 16,7 ms/frame`) serta indikator LED/tampilan waktu pada saat tombol ditekan atau koneksi diputus agar *frame* awal (`t0`) terdefinisi jelas.
   - **Ketidakpastian Pengukuran Latensi pada `V-5`:** Memotret dua layar (stopwatch asli dan layar pemantau operator) menuntut kamera berkecepatan rana cepat dan pencatatan *refresh rate* layar agar tidak bias oleh *rolling shutter* atau *frame lag* ponsel pemotret.

---

## 3. Audit Kualitas Penulisan, Konsistensi Istilah/Satuan, & Referensi IEEE

### 3.1 Kelengkapan Struktur Dokumen & Sisa Template

| Lokasi | Temuan Kesalahan / Sisa Template |
| :--- | :--- |
| **Sampul (Cover)** | `(TITLE IN ENGLISH)` masih berupa placeholder; jumlah penyusun tertulis 2 orang, sedangkan tabel pengesahan dan orisinalitas masih menyiapkan 3 kolom mahasiswa dummy (`Axel`, `Chloe`, `Nathan`, `11022xxx`). |
| **Lembar Pengesahan & Orisinalitas** | Masih berisi teks template (`dd/mm/yyyy`, `TULISKAN JUDUL CAPSTONE...`, `Nama Mahasiswa 1..3`, `112xxxxxx`). |
| **Daftar Gambar & Daftar Tabel** | Masih berisi `Gambar 1.1 Tukang sayur berjualan Error! Bookmark not defined.` dan `Tabel 1.1 Data mahasiswa contoh Error! Bookmark not defined.`. |
| **Abstrak & Abstract** | Masih kosong (`Tuliskan abstrak dalam Bahasa Indonesia/Inggris`). |
| **BAB III** | Masih seluruhnya berupa **teks contoh bawaan template** (*Sistem Pengairan Tanaman Tomat* dengan `Sonoff`, `DFRobot`, dst.). |
| **Lampiran A (CV) & Lampiran B (Wawancara)** | Lampiran A masih berisi template (`SMA Cendana Mandau`, `PT. PLN GIS Gedebage`). Lampiran B masih berisi contoh *Tomato Smart Irrigation*, padahal hasil wawancara asli kelompok sudah tersedia di file terpisah `CP 1-1.docx`. |

### 3.2 Kualitas Bahasa Formal IEEE (Objektif, Pasif, & Ejaan Baku)

- **Kalimat Tidak Lengkap / Terpotong:**
  - `1.1.1.b Real Condition` (paragraf 2): `"Posisi pengambilan maupun tujuan tidak."` (terpotong; seharusnya *"tidak selalu sama/tetap"*).
  - `1.2.2 Alternatif Solusi 1` (Keterbatasan poin 2): `"aKurang portabel..."` (typo huruf `a` di awal).
- **Kalimat Kurang Formal / Konjungsi Tidak Baku di Awal Kalimat:**
  - `1.1.3.1.c`: `"Dimana hal ini sejalan dengan SDG 8..."` (kata *di mana* bukan kata penghubung baku untuk menerangkan kalimat).
  - `1.2.2 Alternatif Solusi 2`: `"Dimana kamera menangkap kondisi area benda berada..."`, `"Dan operator memberikan perintah..."`, `"Namun..."` di `1.2.3` tertulis `"Namu didukung juga..."`.
- **Salah Ketik (*Typo*) & Kata Tidak Baku yang Terdeteksi:**
  - BAB I: `Desai` (`1.1.3.1.a`), `+250ml` (`1.1.3.1.a` — seharusnya `±250 mL`), `untama`, `resiko`, `cidera` (baku: *risiko*, *cedera*), `targe` (*target*), `United Nationt` (*United Nations*), `sehinggan`, `kativitas`, `membatu` (*membantu*), `meminimalisir` (baku: *meminimalkan*), `Sitem` (*Sistem*), `berputas` (*berputar*), `Gipper` (*Gripper*), `tepay` (*tepat*), `dkendalikan` (*dikendalikan*), `erdasarkan` (*berdasarkan*).
  - BAB II: `layer indicator` pada `V-3` (seharusnya *layar indikator* / *display* antarmuka), `busut derajat` pada `V-2` (*busur derajat*), tanda titik ganda `..` di `1.1.4`.
- **Duplikasi Nomor & Teks Caption Gambar:**
  - Pada `1.2.2` tertulis teks ganda tanpa spasi: `Gambar 1. 1 Sitem manipulator Gantry XYZGambar 1. 1 Sitem manipulator Gantry XYZ`.
  - Pada `1.2.2` (Alternatif 2) tertulis `Gambar 1.2 Sistem manipulator 6-DOF`, lalu pada `1.2.4` (Solusi Terpilih) tertulis kembali **`Gambar 1. 2 Diagram blok solusi terpilih`** (nomor gambar 1.2 dipakai dua kali).

### 3.3 Konsistensi Istilah, Simbol, dan Satuan SI

1. **Penulisan Angka & Satuan Tidak Seragam:** ditemukan penulisan rapat tanpa spasi (`70mm`, `95mm`, `250ml`, `60cm`, `250mL`) bercampur dengan penulisan berjarak standar SI (`70 mm`, `250 mL`, `400 ± 10 mm`). Standar IEEE & EYD mewajibkan spasi di antara angka dan satuan (kecuali simbol derajat `°` dan persen `%`).
2. **Pemisah Desimal Bercampur:** pada `Tabel 1.1` dan `1.2.4` digunakan titik (`4.0`, `4.6`, `4.60`, `3.40`), sedangkan pada BAB II digunakan koma (`2,0 mm`, `5,0 mL`). Dalam laporan berbahasa Indonesia wajib konsisten menggunakan **koma (`,`)**.
3. **Istilah Tidak Seragam:** `6-DOF` (`1.2.2`, `1.2.4`, `S1`, `S2`) vs `6-DoF` (`1.2.3`); `user` vs `pengguna` vs `operator` vs `laboran`; `penjepit` vs `gripper`.
4. **Klaim Teknis Tanpa Referensi:**
   - Pada `1.1.1.b` dan `1.1.3`, klaim *"jarak ideal minimal 60 cm dari objek"* tidak disertai sitasi sumber atau keterangan eksplisit bahwa angka tersebut berasal dari hasil wawancara pengguna (`Lampiran B / CP 1-1.docx`).

### 3.4 Audit Daftar Pustaka & Kesalahan Rujukan Sitasi

| Nomor Pustaka | Masalah yang Ditemukan |
| :--- | :--- |
| **`[14]` vs `[16]`** | **SALAH RUJUK NOMOR:** Di Sub-bab `2.1.2 (Spesifikasi #2)` tertulis *"dirumuskan berdasarkan standar internasional pengujian kinerja manipulator ISO 9283 yang diformulasikan oleh Pollák dan Goryl pada jurnal Machines (2023) [14]"*. Di Daftar Pustaka, `[14]` adalah **P. Crnjak** (Source Robotics), sedangkan Pollák & Goryl bernomor **`[16]`**. |
| **`[17]`** | Menggabungkan **dua buku berbeda** (Ford & Coulston 2008 *serta* Dym dkk. 2014) ke dalam satu nomor pustaka `[17]`. Menurut format IEEE, satu nomor hanya untuk satu sumber. |
| **`[18]`** | Tidak mencantumkan nama penulis (langsung judul `"Usability in human-robot collaborative workspaces"`). |
| **`[19]`** | **Referensi Yatim (*Uncited Reference*):** Shah dkk. (2019) tentang konsumsi energi lengan robot ada di Daftar Pustaka tetapi **tidak pernah disitasi** di BAB I maupun BAB II. |

---

## 4. Daftar Rekomendasi Revisi Konkret (Tanpa Mengubah File Asli)

| Lokasi Sub-bab / Elemen | Masalah Utama | Rekomendasi Perbaikan Konkret |
| :--- | :--- | :--- |
| **Sampul, Lembar Pengesahan, Orisinalitas, Daftar Gambar/Tabel** | Masih berisi nama/teks dummy template & *broken bookmark* | Lengkapi judul bahasa Inggris, sesuaikan seluruh tabel pengesahan/orisinalitas menjadi 2 mahasiswa (Agung & Monica), perbarui *field* Daftar Isi/Gambar/Tabel, dan hapus placeholder. |
| **1.1.1.b `Real Condition` & `1.1.3` / `1.1.3.1.a` / `1.2.1`** | Kalimat terpotong; klaim jarak `60 cm` tanpa rujukan; ukuran gelas `70 × 95 mm` perlu diselaraskan | Lengkapi kalimat *"Posisi pengambilan maupun tujuan tidak selalu tetap."*, tambahkan sitasi ke hasil wawancara (`Lampiran B`), dan selaraskan ukuran maksimal gelas kimia 250 mL menjadi **diameter `≤ 80 mm`, tinggi `≤ 100 mm`** agar konsisten di seluruh dokumen (serta tambahkan pagu biaya di `1.1.3.1.a`). |
| **1.1.3.1.a `Ekonomi, manufakturabilitas`** | Salah isi (hanya mengulang ukuran gelas) tanpa batas biaya | Tambahkan target pagu biaya pembuatan prototipe (selaras dengan sifat *low-cost*) serta batasan kemampuan manufaktur lokal (3D printing/komponen tersedia di pasaran). |
| **1.1.4 `Kebutuhan Fungsional` (poin 1)** | Menulis diameter `40 mm` & tinggi `70 mm` untuk `250 mL` | Ubah sesuai keputusan revisi menjadi **`diameter maksimal 80 mm, tinggi maksimal 100 mm, volume ±250 mL`**. |
| **1.2.2 & 1.2.4 (`Gambar 1.1` & `1.2`)** | Caption ganda & penomoran `Gambar 1.2` dipakai dua kali | Rapikan caption `Gambar 1.1`, jadikan diagram blok solusi terpilih sebagai **`Gambar 1.3`** (atau `Gambar 1.3` dst.), serta perbaiki typo (`aKurang`, `Gipper`, `berputas`, dll.). |
| **1.2.3 `Tabel 1.1` & `1.2.4 Solusi Terpilih`** | Total skor Alternatif 1 salah hitung (`4.0` vs `4.2`); narasi menyebut `Alternatif 2` mengungguli `Alternatif 2` (`3.40`) | Koreksi total skor Alternatif 1 menjadi **`4,20`**, perbaiki kalimat di `1.2.4` menjadi *"Alternatif 2 ... memperoleh 4,60, mengungguli Alternatif 1 yang memperoleh 4,20"*, dan seragamkan tanda desimal koma. |
| **2.1 `Tabel 2.1`** | Tidak memuat *Constraints* (`C1..Cn`), tidak ada spesifikasi daya, biaya, ketahanan kimia, *footprint*, dan fungsi tambahan | Tambahkan baris `C1..Cn` dan `K4` (atau perluas `K1–K3`) untuk **biaya produksi**, **daya listrik & catu daya**, **dimensi/massa sistem**, **ketahanan kimia & IP rating**, **akurasi deteksi koordinat (mm)**, serta **indikator & log aktivitas**. |
| **2.1.1 (`Spesifikasi #1`) & `V-1`** | Kontradiksi dimensi (`40×70 mm`), massa (`420 g` vs `450±25 g` vs `500 g`), dan melanggar sifat Abstrak | Samakan dimensi di `Tabel 2.1`, `S1`, dan `V-1` menjadi **diameter `≤ 80 mm`, tinggi `≤ 100 mm`** (volume `≤ 250 mL`), tetapkan satu angka beban final (mis. **`≤ 500 ± 25 g`** atau **`≤ 450 ± 25 g`** secara konsisten), hapus kata *"6-DOF"* dan *"elastomer/silikon"*, serta tambahkan **Tabel Cek 5 Sifat (Bagian E)**. |
| **2.1.2 (`Spesifikasi #2`) & `V-2`** | Inkonsistensi ruang kerja (`400 mm / 250 mm / 250°` vs `450 mm / 300 mm / 360°`) & salah rujuk `[14]` | Perbarui perhitungan tinggi angkat akibat tinggi gelas `100 mm` ($z_{\min} = 100 + 100 + 50 = 250\text{ mm}$ → pakai **`0–300 mm`**); putuskan satu set angka final untuk radius & sudut dasar yang identik di judul, narasi, dan `V-2`; tambahkan rentang sudut penuangan pergelangan (`°`); perbaiki sitasi `[14]` menjadi `[16]` (Pollák & Goryl); hapus kata *"6-DOF"*. |
| **2.1.3 (`Spesifikasi #3`)** | Kurang batas galat koordinat visual (`mm`) & menyebut komponen (*kamera*) | Tambahkan target galat lokalisasi koordinat (mis. `≤ ±5 mm`), ganti *"kamera"* dengan *"sensor pengindera visual"*, serta tambahkan Bagian E. |
| **2.1.6 (`Spesifikasi #6`) & `V-6`** | Judul & rumus menulis `≤ 0,5 detik`, sedangkan Tabel 2.1 & `V-6` menulis `≤ 1,0 detik` | Samakan seluruhnya menjadi **`≤ 0,5 detik`** (lebih ketat dan sesuai rumus jarak henti `25,0 mm`) atau sesuaikan ulang rumus jika memilih `≤ 1,0 detik`. |
| **2.2 (`V-1` s/d `V-7`)** | Baris `No = 1` hilang; resolusi alat ukur absen; `V-2` terpotong & melanggar rasio 4:1; `V-6` tidak sebut *fps* kamera | Tambahkan baris `No = 1` di setiap tabel; lengkapi resolusi & kalibrasi alat ukur (gunakan dial indicator / jangka sorong digital / grid terkalibrasi beresolusi `≤ 0,5 mm` untuk `V-2`, dan kamera `≥ 60 fps` + indikator LED trigger untuk `V-6`); lengkapi rumus ISO 9283 di `V-2`. |
| **Daftar Pustaka** | `[17]` gabungan 2 buku; `[18]` tanpa penulis; `[19]` yatim | Pisahkan `[17]` menjadi dua entri IEEE terpisah; lengkapi nama penulis `[18]`; sitasikan `[19]` pada spesifikasi daya baru di BAB II (atau hapus jika tidak dipakai). |
| **Lampiran A & B** | Masih berisi template *SMA Cendana Mandau* & *Tomato Smart Irrigation* | Isi Lampiran A dengan CV asli kedua anggota kelompok dan pindahkan seluruh tabel wawancara dari `CP 1-1.docx` ke Lampiran B. |
