---
name: frontend
description: Konvensi implementasi frontend - komponen, form, state, integrasi API, dan styling mengikuti pola project. Pakai saat mengerjakan task [FE].
---

# Frontend

## Sebelum menulis kode
1. Baca task `[FE]`, acceptance criteria, spesifikasi ui-ux-designer (kalau ada), dan kontrak API dari backend-engineer.
2. Baca `CLAUDE.md` (perintah lint/test, konvensi) dan section modul terkait di `docs/technical.md`.
3. Buka 1-2 halaman/komponen serupa dan ikuti polanya: struktur folder, penamaan, cara fetch data, state management, styling.

## Aturan
- Pakai komponen, hook, util, dan API client yang sudah ada. Jangan tambah dependency untuk hal yang bisa beberapa baris.
- Implementasikan keempat state: loading, kosong, error, sukses.
- Validasi di client hanya untuk pengalaman user; backend tetap sumber kebenaran. Tampilkan pesan error dari backend dengan rapi.
- Jangan simpan token/kredensial di `localStorage` kalau project punya mekanisme lain; ikuti pola auth yang ada.
- Jangan render HTML mentah dari input user.
- Jaga aksesibilitas dari spesifikasi UI/UX: label, fokus, keyboard.
- Komentar hanya untuk "kenapa" yang tidak terlihat dari kode.

## Setelah menulis kode
- Jalankan lint sesuai `CLAUDE.md` dan perbaiki error yang kamu buat.
- Kalau ada test komponen yang sudah ada untuk file yang diubah, jalankan.
