---
description: Analisis dan rencana fitur (BA → UI/UX → PM) dengan validasi user. Hasil di docs/features/<slug>/. Berhenti sebelum implementasi
argument-hint: <deskripsi fitur atau perubahan>
---

Fitur: $ARGUMENTS

Kalau deskripsi kosong, tanyakan fiturnya dulu.

## 0. Siapkan folder
- Buat slug kebab-case dari deskripsi (maks 5 kata), misalnya `filter-tanggal-laporan-collection`. Tampilkan slug ke user.
- Folder: `docs/features/<slug>/`. Kalau sudah ada, tanya: lanjutkan dokumen yang ada (revisi) atau pakai slug lain.

## 1. Analisis (business-analyst)
- Panggil subagent `business-analyst` dengan deskripsi fitur dan slug.
- Selama dia mengembalikan "Pertanyaan berikutnya", tanyakan pertanyaan itu ke user apa adanya, lalu kirim jawaban user ke agent yang sama dengan SendMessage. Ulangi sampai dia menulis `brd.md` dan `user-story.md`.

## 2. Validasi BRD dan user story (user)
- Tampilkan ringkasan: aturan BR, daftar user story, pertanyaan terbuka, dan path kedua file supaya user bisa membacanya.
- **TUNGGU persetujuan user.** Kalau user minta revisi, kirim ke `business-analyst` dengan SendMessage, lalu tampilkan ulang. Ulangi sampai disetujui.
- Setelah disetujui, ubah `Status: DRAFT` jadi `Status: DISETUJUI` di `brd.md`.

## 3. Mockup (ui-ux-designer)
- Hanya kalau fitur punya UI (lihat "Ada UI" di laporan BA). Kalau tidak, lewati.
- Panggil subagent `ui-ux-designer` dengan slug. Tampilkan path `mockup.html` supaya user bisa membukanya di browser.
- Kalau user minta revisi mockup, kirim ke `ui-ux-designer` dengan SendMessage.

## 4. Rencana (product-manager)
- Panggil subagent `product-manager` dengan slug.

## 5. Validasi task (user)
- Tampilkan: daftar task, estimasi per BE/FE dan total (hari), risiko, AC tanpa task, dan path `task.md`.
- **TUNGGU persetujuan user.** Kalau user minta revisi, kirim ke `product-manager` dengan SendMessage, lalu tampilkan ulang.
- Setelah disetujui, ubah `Status: DRAFT` jadi `Status: DISETUJUI` di `task.md`.

## 6. Selesai — berhenti di sini
Jangan implementasi. Tampilkan:
```
Fitur: docs/features/<slug>/
- brd.md, user-story.md, mockup.html (kalau ada), task.md
Estimasi: <total> hari
Langkah berikut:
1. /create-scenario-test <slug>
2. /pilot-dev <slug>
```
