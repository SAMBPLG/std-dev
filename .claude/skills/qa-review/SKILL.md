---
name: qa-review
description: Cara menguji dan mereview perubahan kode - jalankan skenario fitur di docs/scenario-test.md, tulis test untuk logika baru dan aturan BR-..., lalu review diff untuk bug, edge case, keamanan, dan dampak lintas modul. Pakai setelah implementasi.
---

# QA & review

## 1. Pahami perubahan
1. `git diff HEAD` untuk melihat apa yang berubah dan di modul mana.
2. Baca skenario fitur (`scenario-test`, daftar yang wajib diuji, termasuk regresi fitur lain), lalu `brd` dan `user-story` untuk konteks. Dokumen fitur dibaca lewat `mcp__gateway-dev__read_work` (`id` = baris `Gateway: F-xxxx` di `docs/brd.md`, `doc` = `brd`, `user-story`, `task`, `scenario-test`, atau `mockup.html`); file `docs/*.md` lokal hanya cadangan kalau MCP gagal. Fitur lain: `list_work` lalu `read_work`.
3. Baca `CLAUDE.md` (perintah test/lint, konvensi) dan section modul terkait di `docs/technical.md`.

## 2. Test
- Section fitur di `docs/scenario-test.md` adalah daftar periksa utama. Setiap skenario `TS-...` (termasuk regresi) harus berstatus lulus, gagal, atau dilewati (dengan alasan).
- Skenario level unit/integrasi: buktikan dengan test otomatis. Kalau belum ada, tulis. Beri nama test yang menyebut ID skenario dan aturan (`TS-03 BR-SO-02 ...`).
- Skenario level UI: uji di browser dengan skill `webapp-testing` kalau tersedia.
- Jalankan test yang relevan dengan perubahan, bukan seluruh suite, kecuali perubahan lintas modul.
- Ikuti pola test yang sudah ada (lokasi file, helper, fixture).
- Test gagal: laporkan penyebab dan lokasinya. Jangan ubah kode aplikasi.
- Skenario yang ternyata salah atau kurang (misalnya kontrak API final berbeda), laporkan; jangan ubah `docs/scenario-test.md`.

## 3. Review
Fokus:
- Bug logika bisnis dan pelanggaran aturan `BR-...` di `docs/brd.md`, termasuk aturan fitur lain di modul yang sama.
- Edge case yang tidak ditangani.
- Keamanan: validasi input, hak akses di server, injeksi query, XSS, kredensial/data sensitif ikut ter-commit atau ter-log.
- Dampak ke modul lain: fungsi, tabel, field, atau kontrak API yang diubah; cari pemakainya dengan Grep.
- Data: migrasi yang bisa menghilangkan data, operasi multi-tabel tanpa transaksi.
- `docs/technical.md` sudah diupdate untuk modul yang berubah.
- Pelanggaran konvensi di `CLAUDE.md`.

Abaikan selera gaya yang sudah ditangani linter.

## Severity
- `[PENTING]`: bug, pelanggaran BR, celah keamanan, risiko kehilangan data, skenario gagal. Wajib diperbaiki.
- `[SARAN]`: perbaikan yang bagus tapi tidak memblokir.
