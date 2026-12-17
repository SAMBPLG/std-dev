---
name: qa-review
description: Cara menguji dan mereview perubahan kode - jalankan test relevan, tulis test untuk logika baru dan aturan BR-..., lalu review diff untuk bug, edge case, keamanan, dan dampak lintas modul. Pakai setelah implementasi.
---

# QA & review

## 1. Pahami perubahan
1. `git diff HEAD` untuk melihat apa yang berubah dan di modul mana.
2. Baca `CLAUDE.md` (perintah test/lint, konvensi), section modul terkait di `docs/technical.md`, dan aturan `BR-...` di `docs/business.md`.
3. Kalau ada acceptance criteria dari product-manager, pakai sebagai daftar periksa.

## 2. Test
- Jalankan test yang relevan dengan perubahan, bukan seluruh suite, kecuali perubahan lintas modul.
- Logika baru tanpa test: tulis test minimal, satu kasus normal dan edge case penting (kosong, nol, negatif, duplikat, tanggal batas, tanpa hak akses).
- Tiap aturan `BR-...` dan AC yang tersentuh harus dibuktikan oleh test. Beri nama test yang menyebut ID-nya.
- Ikuti pola test yang sudah ada (lokasi file, helper, fixture).
- Test gagal: laporkan penyebab dan lokasinya. Jangan ubah kode aplikasi.

## 3. Review
Fokus:
- Bug logika bisnis dan pelanggaran aturan `BR-...`.
- Edge case yang tidak ditangani.
- Keamanan: validasi input, hak akses di server, injeksi query, XSS, kredensial/data sensitif ikut ter-commit atau ter-log.
- Dampak ke modul lain: fungsi, tabel, field, atau kontrak API yang diubah; cari pemakainya dengan Grep.
- Data: migrasi yang bisa menghilangkan data, operasi multi-tabel tanpa transaksi.
- Pelanggaran konvensi di `CLAUDE.md`.

Abaikan selera gaya yang sudah ditangani linter.

## Severity
- `[PENTING]`: bug, pelanggaran BR, celah keamanan, risiko kehilangan data, AC tidak terpenuhi. Wajib diperbaiki.
- `[SARAN]`: perbaikan yang bagus tapi tidak memblokir.
