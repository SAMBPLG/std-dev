---
name: frontend
description: Konvensi implementasi frontend - komponen, form, state, integrasi API, dan styling mengikuti docs/mockup.html dan pola project, lalu dokumentasi di docs/technical.md. Pakai saat mengerjakan task [FE].
---

# Frontend

## Sebelum menulis kode
1. Baca task FE (`task`), AC terkait (`user-story`), mockup (`mockup.html`, termasuk "Catatan untuk FE"), dan kontrak API dari backend-engineer. Dokumen fitur dibaca lewat `mcp__gateway-dev__read_work` (`id` = baris `Gateway: F-xxxx` di `docs/brd.md`, `doc` = `brd`, `user-story`, `task`, `scenario-test`, atau `mockup.html`); file `docs/*.md` lokal hanya cadangan kalau MCP gagal. Fitur lain: `list_work` lalu `read_work`.
2. Baca `CLAUDE.md` (perintah lint/test, konvensi) dan section modul terkait di `docs/technical.md`.
3. Buka 1-2 halaman/komponen serupa dan ikuti polanya: struktur folder, penamaan, cara fetch data, state management, styling.

## Aturan
- Ikuti mockup fitur ini untuk layout, state, dan teks pesan. Kalau mockup bentrok dengan komponen yang ada, pakai komponen yang ada dan catat di laporan.
- Pakai komponen, hook, util, dan API client yang sudah ada. Jangan tambah dependency untuk hal yang bisa beberapa baris.
- Implementasikan keempat state: loading, kosong, error, sukses.
- Validasi di client hanya untuk pengalaman user; backend tetap sumber kebenaran. Tampilkan pesan error dari backend dengan rapi.
- Jaga aksesibilitas dari mockup: label, fokus, keyboard.
- Komentar hanya untuk "kenapa" yang tidak terlihat dari kode.

## Keamanan (wajib dicek tiap task)
- **XSS:** jangan render HTML mentah dari data user atau API (`innerHTML`, `dangerouslySetInnerHTML`, `v-html`, dll.). Kalau benar-benar perlu, sanitasi dengan library yang sudah dipakai project.
- **URL:** link dan redirect dari data user dicek skemanya (hanya `http`/`https`, tolak `javascript:`). Redirect setelah login hanya ke path internal.
- **Token & sesi:** ikuti pola auth yang ada. Jangan simpan token/kredensial di `localStorage` kalau project punya mekanisme lain (cookie httpOnly). Jangan taruh token di URL.
- **Hak akses:** menyembunyikan tombol/menu hanya untuk UX. Jangan anggap itu pengaman; backend tetap harus menolak.
- **Data sensitif:** jangan `console.log` token, password, atau data pribadi. Jangan simpan data sensitif di storage browser atau state yang dipersist.
- **Secret:** jangan taruh API key rahasia di kode frontend atau env yang ikut ter-bundle (`VITE_`, `NEXT_PUBLIC_`, dll. bisa dibaca siapa pun).
- **Form:** ikuti mekanisme CSRF project kalau ada. Input sensitif pakai tipe yang benar (`type="password"`, `autocomplete` sesuai).
- **Pesan error:** tampilkan pesan yang ramah ke user, jangan tampilkan stack trace atau detail error mentah dari server.
- **Dependency:** jangan tambah library baru tanpa alasan. Kalau perlu, pilih yang aktif dirawat dan sebutkan di laporan.

## Setelah menulis kode
- Jalankan lint sesuai `CLAUDE.md` dan perbaiki error yang kamu buat.
- Kalau ada test komponen yang sudah ada untuk file yang diubah, jalankan.
- Update `docs/technical.md`, hanya section modul yang kamu ubah (buat section baru kalau modulnya baru):
  - Halaman/route UI baru dan lokasinya.
  - Komponen bersama baru (path dan fungsinya).
  - Endpoint yang dipakai halaman ini.
  - "Fitur terkait": tambah `F-<nn>`.
  - Jangan catat detail yang sudah jelas dari kode.
