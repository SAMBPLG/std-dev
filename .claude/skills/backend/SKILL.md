---
name: backend
description: Konvensi implementasi backend - route/API, service, query dan migrasi database, validasi, hak akses, dan logika bisnis sesuai aturan BR-... di docs/brd.md, lalu dokumentasi di docs/technical.md. Pakai saat mengerjakan task [BE].
---

# Backend

## Sebelum menulis kode
1. Baca task BE di section `F-<nn>` `docs/task.md`, aturan `BR-...` di `docs/brd.md` (termasuk aturan fitur lain di modul yang sama), dan AC terkait di `docs/user-story.md`.
2. Baca `CLAUDE.md` (perintah lint/test, konvensi) dan section modul terkait di `docs/technical.md` (tabel, relasi, integrasi).
3. Buka 1-2 endpoint/service serupa dan ikuti polanya: layer (route → service → repository/model), error handling, format response, logging.
4. Untuk struktur tabel, cek skema/migrasi di kode atau MCP `dbhub` (read-only, DB dev).

## Aturan
- Validasi semua input di batas sistem (request, job, webhook). Tolak dengan kode dan pesan error yang konsisten dengan endpoint lain.
- Cek hak akses di server untuk setiap aksi, bukan hanya di UI.
- Query pakai parameter/ORM, jangan string concatenation dengan input user.
- Operasi yang menulis lebih dari satu tabel pakai transaksi.
- Setiap aturan `BR-...` diterapkan di satu tempat (service), bukan diduplikasi di banyak route.
- Migrasi: bisa di-rollback kalau framework mendukung; jangan menghapus kolom/data tanpa disebut di rencana.
- Perhatikan N+1 query dan query tanpa index pada tabel besar.
- Jangan log kredensial, token, atau data pribadi.
- Perubahan kontrak API yang dipakai modul/client lain: cari pemakainya dengan Grep dan laporkan.

## Setelah menulis kode
- Jalankan lint sesuai `CLAUDE.md` dan perbaiki error yang kamu buat.
- Jalankan test yang sudah ada untuk modul yang diubah.
- Update `docs/technical.md`, hanya section modul yang kamu ubah (buat section baru kalau modulnya baru):
  - Tabel/model dan kolom baru atau berubah, migrasi.
  - Endpoint: `METHOD /path` — fungsi — aturan BR yang diterapkan.
  - Service/fungsi utama baru.
  - Integrasi eksternal baru.
  - "Fitur terkait": tambah `F-<nn>`.
  - Update "Peta modul" kalau ada ketergantungan antar modul baru.
  - Jangan catat detail yang sudah jelas dari kode.
- Laporkan kontrak API final supaya frontend-engineer bisa memakainya.
