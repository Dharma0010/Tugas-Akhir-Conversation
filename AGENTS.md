# AGENTS.md — Panduan Kerja Proyek Tugas Akhir (Capstone Design)

## 1. Identitas Proyek
- **Judul:** Lengan Robot Pengendali Jarak Jauh untuk Keamanan Pengguna
- **Kelompok:** RNH4 — Agung Setia Dharma (`101022300325`) & Monica Rizkia Nanda (`101022330033`)
- **Program Studi:** S1 Teknik Elektro
- **Format Laporan:** Laporan Formal IEEE (Bahasa Indonesia baku, objektif, pasif, langsung ke inti teknis)

---

## 2. Struktur Folder Proyek
```
tugas-akhir/
├── AGENTS.md           # Panduan kerja, parameter terkunci, dan aturan konsistensi
├── PROGRESS.md         # Pelacakan progres & link Google Docs aktif
├── .gitignore          # Pengecualian file sementara/backup OS, Word, dan Draw.io
├── konteks/            # Dokumen kerja utama (blueprint & hasil review)
│   ├── PLAN_BAB3.md
│   └── REVIEW_BAB1_2.md
├── diagram/            # Seluruh aset gambar (.png, .svg) & sumber diagram (.drawio)
│   ├── Diagram_BAB3/
│   └── (*.png & *.svg)
└── referensi/          # Pedoman kuliah, hasil wawancara, estimasi RAB, & arsip .docx
```

---

## 3. Parameter & Spesifikasi Terkunci (Single Source of Truth)
Seluruh angka di bawah ini telah diselaraskan dari BAB I–II dan **wajib konsisten** di seluruh naskah, diagram, tabel, dan perhitungan BAB III:

| Kode | Parameter | Target Terkunci |
| :---: | :--- | :--- |
| **S1** | Objek & Pencengkeraman | Gelas kimia 250 mL: diameter `≤ 80 ± 2 mm`, tinggi `≤ 100 ± 2 mm`, beban total `≤ 500 ± 25 g`, selip `Δz ≤ 1,0 mm` |
| **S2** | Ruang Kerja Lengan 6-DOF | Radius `400 ± 10 mm`, tinggi angkat `0–300 mm`, putar dasar `≥ 250°`, sudut tuang `≥ 120°`, *repeatability* `≤ ±2,0 mm` |
| **S3** | Deteksi Visual Objek | Akurasi deteksi `≥ 90%`, waktu deteksi `≤ 3,0 s`, galat lokalisasi `≤ ±5,0 mm` |
| **S4** | Kehalusan Penuangan | Waktu siklus tuang `≤ 60 ± 5 s`, tumpahan `≤ 5,0 mL` |
| **S5** | Pengukuran Massa Cairan | Rentang `0–250 g`, galat `≤ ±5,0 g` (*load cell* di antara *wrist* dan *gripper*) |
| **S6** | Komunikasi & Video | Koneksi **kabel serial + video** jarak `15 ± 1 m`, latensi `≤ 300 ms`, *data loss* `0%` |
| **S7** | Keselamatan (*Fail-Safe*) | Henti darurat + penguncian penjepit (*fail-safe hold*) `≤ 0,5 s` |
| **S8** | Antarmuka Operator | Maksimal `≤ 4` langkah pengoperasian (`≤ 30 s`) |
| **S9** | Anggaran / BOM | Pagu biaya `≤ Rp8.500.000` (estimasi awal ~`Rp7.800.000`) |

---

## 4. Aturan Konsistensi Wajib
1. **Diagram Fungsi & Blok (Acuan `M11` Slide 21–27):**
   - Daftar **3 Input** dan **3 Output** pada **Level 0**, **Function Tree**, dan **Level 1** wajib **100% identik** dan berbentuk **kata benda**:
     - *Input:* `Masukan Perintah Operator`, `Gelas Kimia Berisi Cairan`, `Sumber Daya Listrik`
     - *Output:* `Cairan Kimia Terpindah dan Tertuang`, `Informasi Massa Cairan Tertuang`, `Tampilan Video Pemantauan dan Posisi Objek`
   - Input & Output **Diagram Blok Level 2** menyesuaikan persis dengan panah masuk/keluar blok induknya pada Level 1.
   - Level 2 untuk unit kontroler/perangkat lunak disajikan sebagai **Flowchart ISO 5807**.
2. **Matriks Keputusan Pemilihan Komponen (Acuan `M11` Slide 28–35):**
   - Minimal **3 kandidat** per komponen.
   - Total bobot per matriks wajib tepat **`100%`**.
   - Skala skor hanya **`1`** (unggul), **`0`** (cukup/setara), atau **`-1`** (kurang).
3. **Anti-Fabrikasi Data:**
   - Dilarang mengarang spesifikasi datasheet maupun harga pasar komponen.
   - Gunakan penanda `[BUTUH KONFIRMASI DATASHEET]` atau `[BUTUH KONFIRMASI HARGA RIIL]` apabila data belum terverifikasi tim.
4. **Standar Penulisan Bahasa & Satuan SI:**
   - Gunakan Bahasa Indonesia formal (EYD), kalimat pasif/objektif, hindari kata penghubung tidak baku di awal kalimat (`Dimana`, `Dan`).
   - Konsisten gunakan **koma (`,`)** sebagai pemisah desimal (`2,0 mm`, `4,60`).
   - Selalu beri spasi antara angka dan satuan SI (`250 mL`, `80 mm`), kecuali simbol `%` dan `°`.

---

## 5. Alur Kerja Agen
- Selalu baca `PROGRESS.md` dan dokumen terkait di `konteks/` sebelum menyunting atau menyusun naskah.
- Rujuk file pedoman di `referensi/` untuk memastikan kesesuaian rubrik CD-1 / CD-2 / M11.
- Setelah menyelesaikan revisi, diagram, atau sub-bab baru, perbarui status dan catatan perubahan di `PROGRESS.md`.
