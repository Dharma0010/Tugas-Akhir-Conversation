# Instruksi Proyek Tugas Akhir

1. **Konteks Awal Wajib**: Setiap memulai sesi chat baru di workspace ini, SELALU baca `PROGRESS.md`, `konteks/PLAN_BAB3.md`, dan `konteks/REVIEW_BAB1_2.md` sebelum menjawab atau membuat file baru.
2. **Dokumen Utama**: Naskah laporan aktif berada di Google Docs (lihat tautannya di `PROGRESS.md`). File `.docx` di `referensi/` hanya arsip lama, bukan naskah yang diedit.
3. **Update Progres**: Saat pengguna menyatakan akan selesai sesi atau bergantian device/partner, perbarui `PROGRESS.md` dengan ringkasan keputusan terbaru, file yang ditambah/diubah, dan Next Steps.
4. **Aset Diagram**: Semua sumber diagram ada di `diagram/` (`.drawio`, `.svg`, dan `.png`). Simpan file hasil generate baru di subfolder yang sesuai dan catat di `PROGRESS.md`.

---

## 1. Identitas Proyek
- **Judul:** Lengan Robot Pengendali Jarak Jauh untuk Keamanan Pengguna (*Remote-Controlled Robotic Arm for User Safety*)
- **Kelompok:** RNH4 — Agung Setia Dharma (`101022300325`) & Monica Rizkia Nanda (`101022330033`)
- **Program Studi:** S1 Teknik Elektro, Fakultas Teknik Elektro, Universitas Telkom (2026)
- **Format Laporan:** Laporan Formal IEEE (Bahasa Indonesia baku, objektif, pasif, gaya mahasiswa S1 Teknik Elektro tingkat akhir — lugas, langsung ke inti teknis, tanpa *over-engineering* dan tanpa *meta-writing*)

---

## 2. Struktur Folder Proyek
```
tugas-akhir/
├── AGENTS.md           # Instruksi wajib, parameter terkunci, & aturan konsistensi
├── PROGRESS.md         # Pelacakan progres, keputusan terbaru, & link Google Docs/Sheets aktif
├── .gitignore          # Pengecualian file sementara/backup OS, Word, & Draw.io
├── konteks/            # Dokumen kerja (blueprint BAB III & hasil audit BAB I–II)
│   ├── PLAN_BAB3.md
│   └── REVIEW_BAB1_2.md
├── diagram/            # Seluruh aset gambar (.png, .svg) & sumber diagram (.drawio)
│   ├── Diagram_BAB3/
│   └── (*.png & *.svg)
└── referensi/          # Pedoman kuliah, hasil wawancara, estimasi RAB, & arsip .docx (READ-ONLY)
```

---

## 3. Parameter & Spesifikasi Terkunci (Single Source of Truth)
Seluruh angka di bawah ini telah diselaraskan dari BAB I–II dan **wajib konsisten** di seluruh naskah, diagram, tabel, dan perhitungan:

| Kode | Parameter | Target Terkunci |
| :---: | :--- | :--- |
| **S1** | Objek & Pencengkeraman | Gelas kimia 250 mL: diameter `≤ 80 ± 2 mm`, tinggi `≤ 100 ± 2 mm`, beban total `≤ 500 ± 25 g`, selip `Δz ≤ 1,0 mm` |
| **S2** | Ruang Kerja Lengan 6-DOF | Radius `400 ± 10 mm`, tinggi angkat `0–300 mm`, putar dasar `≥ 250°`, sudut tuang `≥ 120°`, *repeatability* `≤ ±2,0 mm` |
| **S3** | Deteksi Visual Objek | Akurasi deteksi `≥ 90%`, waktu deteksi `≤ 3,0 s`, galat lokalisasi `≤ ±5,0 mm` |
| **S4** | Kehalusan Penuangan | Waktu siklus tuang `≤ 60 ± 5 s`, tumpahan `≤ 5,0 mL` (`≤ 2,0%`) |
| **S5** | Pengukuran Massa Cairan | Rentang `0–250 g`, galat `≤ ±5,0 g` (*load cell* di antara *wrist* dan *gripper*; tetap abstrak di BAB II) |
| **S6** | Komunikasi & Video | Koneksi **kabel serial RS-485 + video** jarak `15 ± 1 m`, latensi `≤ 300 ms`, *data loss* `0%` |
| **S7** | Keselamatan (*Fail-Safe*) | Henti darurat / putus kabel + penguncian penjepit (*fail-safe hold*) `≤ 0,5 s` |
| **S8** | Antarmuka Operator | Maksimal `≤ 4` langkah perintah utama (`≤ 30 s`) |
| **S9** | Anggaran / BOM | Pagu biaya prototipe `≤ Rp8.500.000` (BOM Prototipe aktual `Rp7.799.016`) |

---

## 4. Aturan Konsistensi, Tipografi, & Teknis Wajib
1. **Diagram Fungsi & Blok (Acuan `M11` Slide 21–29):**
   - **3 Input** (kiri) dan **3 Output** (kanan) pada **Level 0**, **Function Tree**, dan **Level 1** wajib **100% identik** (kata benda, urutan atas→bawah):
     - *Input:* `Masukan Perintah Operator`, `Gelas Kimia Berisi Cairan`, `Sumber Daya Listrik`
     - *Output:* `Cairan Kimia Terpindah dan Tertuang`, `Informasi Massa Cairan Tertuang`, `Tampilan Video Pemantauan dan Posisi Objek`
   - Seluruh diagram blok searah kiri→kanan (`0` panah dua arah), gaya warna blok seragam (`#F8FAFC` / tepi `#64748B`), panah hitam solid, tanpa judul teks di atas gambar diagram.
   - Input & Output **Level 2** menyesuaikan persis dengan keluaran blok sebelumnya / masukan blok berikutnya; kontroler Level 2 berupa **Flowchart ISO 5807** (`Start` → `End`).
2. **Matriks Keputusan Pemilihan Komponen (`3.3`, Acuan `M11` Slide 28–35):**
   - Format tabel `12×5`, minimal **3 kandidat**, total bobot tepat **`100%`**, skor hanya **`1` / `0` / `-1`**, kolom terpilih arsir `#D9D9D9`.
   - Setiap kandidat pembanding wajib memiliki keunggulan teknis/ekonomis nyata (bukan sekadar pelengkap).
3. **Anti-Fabrikasi Data & Proteksi Arsip:**
   - Dilarang mengarang spesifikasi datasheet maupun harga pasar komponen.
   - Jangan pernah memodifikasi file `.docx` arsip di `referensi/`.
4. **Gaya Bahasa & Format Google Docs:**
   - Bahasa Indonesia formal IEEE, hindari *meta-writing* (jangan menuliskan aturan rubrik/slide di badan laporan), sitasi standar *engineering* (SNI/ISO/IEC) secukupnya saja.
   - Times New Roman `12 pt` (isi, `1,5` spasi, indentasi baris pertama `28 pt`), `10 pt` (tabel & *caption*), pemisah desimal **koma (`,`)**, spasi antara angka dan satuan SI (kecuali `%` dan `°`).
   - *Caption* gambar/tabel hanya **bold pada label & nomor** (mis. **`Gambar 3.1`**, **`Tabel 3.20`**), keterangannya reguler.
   - Gunakan `pageBreakBefore: true` pada pergantian BAB dan persamaan display *borderless* `1×2` dengan *subscript* native (`0` garis bawah mentah `_`).
5. **Workflow CLI Google Docs (`gdocs`):**
   - Panggil `gdocs` langsung di PowerShell (bukan lewat Python `subprocess` agar kredensial OAuth aktif), dan gunakan `--comments=false` pada pembacaan bila `drive.googleapis.com` terkena *rate limit*.
