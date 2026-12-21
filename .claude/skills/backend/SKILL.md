---
name: backend
description: Konvensi implementasi backend - route/API, service, query dan migrasi database, validasi, hak akses, dan logika bisnis sesuai aturan BR-... di docs/brd.md, lalu dokumentasi di docs/technical.md. Pakai saat mengerjakan task [BE].
---

# Backend

## Sebelum menulis kode
1. Baca task BE fitur ini (`task`), aturan `BR-...` (`brd`, termasuk aturan fitur lain di modul yang sama), dan AC terkait (`user-story`). Dokumen fitur dibaca lewat `mcp__gateway-dev__read_work` (`id` = baris `Gateway: F-xxxx` di `docs/brd.md`, `doc` = `brd`, `user-story`, `task`, `scenario-test`, atau `mockup.html`); file `docs/*.md` lokal hanya cadangan kalau MCP gagal. Fitur lain: `list_work` lalu `read_work`.
2. Baca `CLAUDE.md` (perintah lint/test, konvensi) dan section modul terkait di `docs/technical.md` (tabel, relasi, integrasi).
3. Buka 1-2 endpoint/service serupa dan ikuti polanya: layer (route → service → repository/model), error handling, format response, logging.
4. Untuk struktur tabel, cek skema/migrasi di kode atau MCP `dbhub` (read-only, DB dev).

## Aturan
- Operasi yang menulis lebih dari satu tabel pakai transaksi.
- Setiap aturan `BR-...` diterapkan di satu tempat (service), bukan diduplikasi di banyak route.
- Migrasi: bisa di-rollback kalau framework mendukung; jangan menghapus kolom/data tanpa disebut di rencana.
- Perhatikan N+1 query dan query tanpa index pada tabel besar.
- Perubahan kontrak API yang dipakai modul/client lain: cari pemakainya dengan Grep dan laporkan.

## Keamanan (wajib dicek tiap task)
- **Input:** validasi semua input di batas sistem (request, query param, header, file upload, job, webhook): tipe, panjang, format, rentang, whitelist nilai enum. Tolak dengan kode dan pesan error yang konsisten dengan endpoint lain.
- **Autentikasi:** endpoint baru wajib lewat middleware auth yang sudah ada. Endpoint publik hanya kalau disebut di BRD.
- **Otorisasi:** cek hak akses di server untuk setiap aksi, bukan hanya di UI. Cek kepemilikan data (IDOR): user hanya boleh membaca/mengubah data miliknya atau sesuai role, jangan percaya ID dari request.
- **Mass assignment:** jangan simpan body request mentah ke model. Ambil field yang diizinkan saja (role, status, harga, owner tidak boleh dari input user kecuali memang hak user itu).
- **Injeksi:** query pakai parameter/ORM, jangan string concatenation dengan input user. Hal yang sama untuk perintah shell, path file, dan template.
- **File & URL:** upload dibatasi tipe dan ukuran, nama file tidak dipakai mentah sebagai path. Request ke URL dari input user (SSRF) hanya ke host yang di-whitelist.
- **Secret:** kredensial dan key dari environment/config, tidak di-hardcode, tidak di-commit. Jangan log kredensial, token, password, atau data pribadi.
- **Response:** jangan kirim field sensitif (password hash, token, data internal) dan jangan bocorkan stack trace atau pesan error database ke client.
- **Abuse:** endpoint login, OTP, kirim email/SMS, dan operasi mahal perlu rate limit kalau project punya mekanismenya.
- **Dependency:** jangan tambah library baru tanpa alasan. Kalau perlu, pilih yang aktif dirawat dan sebutkan di laporan.

Ragu apakah sesuatu aman: pilih yang lebih ketat dan tulis di laporan.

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
