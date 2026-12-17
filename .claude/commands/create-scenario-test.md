---
description: Buat skenario test satu fitur di docs/scenario-test.md dari BRD, user story, mockup, dan task. Dibaca agent qa-reviewer di /pilot-dev
argument-hint: <ID fitur, misal F-01>
---

Fitur: $ARGUMENTS

## 1. Cek syarat
- ID kosong: tampilkan tabel "Daftar fitur" dari `docs/brd.md` dan tanya fitur mana.
- Section fitur wajib ada di `docs/brd.md`, `docs/user-story.md`, dan `docs/task.md`. Kalau tidak ada, berhenti dan sarankan `/pilot`.
- Task fitur masih `Status: DRAFT`: beri tahu user, tanya apakah tetap lanjut.
- Section fitur sudah ada di `docs/scenario-test.md`: tanya apakah ditimpa atau direvisi.

## 2. Buat
Ikuti skill `scenario-test`: baca dokumen fitur, tulis section fitur di `docs/scenario-test.md`, lalu lapor dengan format laporan di skill itu.
