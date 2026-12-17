---
name: frontend
description: Konvensi implementasi frontend - komponen, form, state, integrasi API, dan styling mengikuti docs/mockup.html dan pola project, lalu dokumentasi di docs/technical.md. Pakai saat mengerjakan task [FE].
---

# Frontend

## Sebelum menulis kode
1. Baca task FE di section `F-<nn>` `docs/task.md`, AC terkait di `docs/user-story.md`, section `F-<nn>` di `docs/mockup.html` (termasuk "Catatan untuk FE"), dan kontrak API dari backend-engineer.
2. Baca `CLAUDE.md` (perintah lint/test, konvensi) dan section modul terkait di `docs/technical.md`.
3. Buka 1-2 halaman/komponen serupa dan ikuti polanya: struktur folder, penamaan, cara fetch data, state management, styling.

## Aturan
- Ikuti mockup fitur ini untuk layout, state, dan teks pesan. Kalau mockup bentrok dengan komponen yang ada, pakai komponen yang ada dan catat di laporan.
- Pakai komponen, hook, util, dan API client yang sudah ada. Jangan tambah dependency untuk hal yang bisa beberapa baris.
- Implementasikan keempat state: loading, kosong, error, sukses.
- Validasi di client hanya untuk pengalaman user; backend tetap sumber kebenaran. Tampilkan pesan error dari backend dengan rapi.
- Jangan simpan token/kredensial di `localStorage` kalau project punya mekanisme lain; ikuti pola auth yang ada.
- Jangan render HTML mentah dari input user.
- Jaga aksesibilitas dari mockup: label, fokus, keyboard.
- Komentar hanya untuk "kenapa" yang tidak terlihat dari kode.

## Setelah menulis kode
- Jalankan lint sesuai `CLAUDE.md` dan perbaiki error yang kamu buat.
- Kalau ada test komponen yang sudah ada untuk file yang diubah, jalankan.
- Update `docs/technical.md`, hanya section modul yang kamu ubah (buat section baru kalau modulnya baru):
  - Halaman/route UI baru dan lokasinya.
  - Komponen bersama baru (path dan fungsinya).
  - Endpoint yang dipakai halaman ini.
  - "Fitur terkait": tambah `F-<nn>`.
  - Jangan catat detail yang sudah jelas dari kode.
