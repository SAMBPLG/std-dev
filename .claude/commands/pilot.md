---
description: Analisis dan rencana fitur (BA → UI/UX → PM) dengan validasi user, mempertimbangkan fitur yang sudah ada. Hasil di docs/brd.md, user-story.md, mockup.html, task.md. Berhenti sebelum implementasi
argument-hint: <deskripsi fitur, atau ID F-<nn> untuk revisi>
---

Fitur: $ARGUMENTS

Kalau kosong, tanyakan fiturnya dulu.

## 0. Tentukan ID fitur
- Argumen berupa `F-<nn>` yang sudah ada di tabel "Daftar fitur" `docs/brd.md`: mode revisi fitur itu.
- Selain itu: fitur baru. ID = `F-<nn>` terbesar di `docs/brd.md` + 1 (mulai `F-01` kalau file belum ada).
- Sebelum lanjut, cek tabel "Daftar fitur". Kalau ada fitur yang mirip, tunjukkan ke user dan tanya: buat fitur baru, atau revisi fitur itu.
- Tampilkan ID dan nama fitur ke user.

## 1. Analisis (business-analyst)
- Panggil subagent `business-analyst` dengan deskripsi fitur dan ID.
- Selama dia mengembalikan "Pertanyaan berikutnya", tanyakan pertanyaan itu ke user apa adanya, lalu kirim jawaban user ke agent yang sama dengan SendMessage. Ulangi sampai dia menulis section fitur di `docs/brd.md` dan `docs/user-story.md`.

## 2. Validasi BRD dan user story (user)
- Tampilkan ringkasan: fitur terkait, aturan fitur lain yang berubah, aturan BR baru, daftar user story, pertanyaan terbuka.
- **TUNGGU persetujuan user.** Kalau user minta revisi, kirim ke `business-analyst` dengan SendMessage, lalu tampilkan ulang. Ulangi sampai disetujui.
- Setelah disetujui, ubah `Status: DRAFT` jadi `Status: DISETUJUI` di section fitur `docs/brd.md`, dan "Status BRD" di tabel "Daftar fitur".
- Sinkronkan ke gateway: `mcp__gateway-dev__save_work` dengan `id` dari baris `Gateway:` di section fitur, `status: "disetujui"`, `docs.brd` dan `docs.user-story` terbaru, `event: "BRD disetujui"`.

## 3. Mockup (ui-ux-designer)
- Hanya kalau fitur punya UI (lihat "Ada UI" di laporan BA). Kalau tidak, lewati.
- Panggil subagent `ui-ux-designer` dengan ID fitur. Beri tahu user untuk membuka `docs/mockup.html#F-<nn>` di browser.
- Kalau user minta revisi mockup, kirim ke `ui-ux-designer` dengan SendMessage.

## 4. Rencana (product-manager)
- Panggil subagent `product-manager` dengan ID fitur.

## 5. Validasi task (user)
- Tampilkan: daftar task, estimasi per BE/FE dan total (hari), risiko, AC tanpa task.
- **TUNGGU persetujuan user.** Kalau user minta revisi, kirim ke `product-manager` dengan SendMessage, lalu tampilkan ulang.
- Setelah disetujui, ubah `Status: DRAFT` jadi `Status: DISETUJUI` di section fitur `docs/task.md`, dan "Status task" di tabel "Daftar fitur" `docs/brd.md`.
- Sinkronkan ke gateway: `mcp__gateway-dev__save_work` dengan `id` yang sama, `docs.task` terbaru, `event: "Task disetujui"`.

## 6. Scenario test (opsional)
- Tanya user: "Buat scenario test untuk F-<nn> sekarang?"
- Ya: ikuti skill `scenario-test` untuk fitur ini (sama dengan `/create-scenario-test F-<nn>`).
- Tidak: lewati. User bisa menjalankan `/create-scenario-test F-<nn>` nanti.

## Aturan gateway
Setiap dokumen fitur yang berubah selama `/pilot` disimpan ke gateway lewat `mcp__gateway-dev__save_work`, satu kali oleh agent yang menulisnya (BA: brd + user-story, UI/UX: mockup, PM: task) dan oleh langkah persetujuan di atas. Hanya section F-<nn> yang dikirim, bukan seluruh file. Kalau gagal, lanjutkan `/pilot` dan tampilkan peringatan di ringkasan akhir.

## 7. Selesai — berhenti di sini
Jangan implementasi. Tampilkan:
```
Fitur: F-<nn> — <nama>
Dokumen: docs/brd.md, user-story.md, mockup.html (kalau ada), task.md, scenario-test.md (kalau dibuat)
Estimasi: <total> hari
Langkah berikut:
1. /create-scenario-test F-<nn>   (kalau belum dibuat di langkah 6)
2. /pilot-dev F-<nn>
```
