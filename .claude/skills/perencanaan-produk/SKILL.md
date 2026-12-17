---
name: perencanaan-produk
description: Cara memecah kebutuhan jadi scope, task BE/FE/UI berurutan, dan acceptance criteria Given/When/Then. Pakai saat merencanakan fitur sebelum implementasi.
---

# Perencanaan produk

## Langkah
1. Baca hasil business-analyst (kebutuhan + aturan `BR-...`), `CLAUDE.md`, dan section modul terkait di `docs/technical.md`.
2. Lihat kode yang akan tersentuh supaya task menyebut file nyata, bukan tebakan.
3. Tentukan scope minimum yang menyelesaikan kebutuhan. Fitur tambahan yang tidak diminta masuk "Di luar scope".
4. Pecah jadi task kecil yang masing-masing bisa direview sendiri:
   - `[BE]` API, service, query, migrasi.
   - `[UI]` hanya kalau ada layar/alur baru atau berubah signifikan.
   - `[FE]` halaman, komponen, form, integrasi API.
   - Urutan: migrasi → BE → UI → FE. Tulis dependensi antar task.
5. Tulis acceptance criteria.

## Acceptance criteria
- Format `AC-<n>: Given <kondisi>, when <aksi>, then <hasil>`.
- Tiap aturan `BR-...` yang tersentuh minimal punya satu AC.
- Wajib ada AC untuk jalur gagal (input salah, tanpa hak akses, data tidak ditemukan), bukan hanya jalur sukses.
- AC harus bisa dijadikan test otomatis oleh qa-reviewer.

## Risiko yang wajib dicek
- Field/tabel/fungsi yang dipakai modul lain (cari pemakainya dengan Grep).
- Migrasi yang mengubah atau menghapus data yang sudah ada.
- Perubahan kontrak API yang dipakai client lain.
