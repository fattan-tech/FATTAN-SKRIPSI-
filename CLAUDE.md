# Catatan untuk Claude: Skripsi M. Fattan

Repo ini menyimpan berkas skripsi M. Fattan dengan dosen pembimbing Pak Hafidh.
Topiknya penempatan optimal PMU (Phasor Measurement Unit) menggunakan algoritma
metaheuristik, terutama Binary Grey Wolf Optimization (BGWO) dan Binary PSO.

## Cara kerja yang diminta pengguna

- Pengguna ingin Claude **mengerjakan semuanya sampai beres** dan cukup
  melaporkan hasilnya ("saya pokoknya terima beres").
- Gunakan bahasa Indonesia yang santai tapi jelas.
- Setiap file baru langsung di-commit dan di-push ke `main` (pengguna sudah mengizinkan).
- Nama file jurnal (PDF) = **judul artikelnya**. Tanda `:` diganti ` - `
  supaya bisa dibuka di Windows.
- Draf, proposal, dan contoh memakai nama file aslinya.

## Struktur folder

```
SKRIPSI PAK HAFIDH/
├── (5 draf BAB 1 hasil revisi bersama Pak Hafidh)
├── CONTOH/          contoh BAB 2 Tinjauan Pustaka
├── JURNAL/          23 jurnal referensi (PDF), dinamai sesuai judul
├── METOPEN/         Proposal Metopen BAB 1-3 (.docx dan .pdf, versi biasa dan format template)
└── SKRIPSI KUMPUL/  draf yang dikumpulkan: Draft_BAB_1_M._Fattan_REVISI.docx,
                     Draft_BAB_1-2_M._Fattan.docx
```

## SKRIPSI KUMPUL: status pekerjaan Draft BAB 1-2

Dipindahkan dari sesi Claude lain yang mengerjakan file ini langsung di laptop
Windows pengguna, dengan Mendeley Cite. Versi hasil perbaikan itu **ada di
laptop dan belum diunggah ke repo ini**. File di repo masih versi sebelumnya.

Yang sudah selesai di sesi itu:
- Draft BAB 1-2 berisi 194 sitasi Mendeley dan 23 entri Daftar Pustaka.
  Teks Bab 1 identik dengan `Draft_BAB_1_M._Fattan_REVISI.docx`.
- Entri [1]-[15] dibuat oleh Mendeley. Entri [16]-[23] ditambahkan manual.
- Indentasi gantung ke-23 entri sudah diseragamkan. Penanda format HTML
  tersembunyi dari Mendeley di entri [1]-[15] dan paragraf kosong di antara
  [15] dan [16] sudah dibuang.
- Cadangan sebelum perbaikan ada di laptop: `backup_bab12_before_bibfix.docx`.
- Catatan: kalau Refresh di Mendeley Cite diklik, Mendeley menulis ulang
  seluruh Daftar Pustaka dengan formatnya sendiri.

Yang masih harus dikerjakan:
1. Perbaiki metadata lima entri di library Mendeley yang salah sehingga format
   Daftar Pustaka-nya janggal: [4] Azzougui, [6] Johnson, [7] Rahman,
   [13] Priyadarshini, [14] Tureta. Cocokkan dengan PDF di `JURNAL/`.
   - Data yang benar per kolom sudah ditulis di
     `SKRIPSI PAK HAFIDH/SKRIPSI KUMPUL/KOREKSI_METADATA_MENDELEY.md`.
   - Pengeditan library Mendeley harus dilakukan di laptop pengguna
     (laptop belum bisa disambungkan ke sesi cloud).
2. Sinkronkan ulang sitasi di file setelah metadata diperbaiki.
3. Unggah versi terbaru Draft BAB 1-2 ke `SKRIPSI PAK HAFIDH/SKRIPSI KUMPUL/`.
