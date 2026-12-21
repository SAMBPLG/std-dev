---
description: Implementasi satu fitur dari docs/task.md (backend → frontend → QA dengan docs/scenario-test.md). Jalankan setelah /pilot
argument-hint: <ID fitur, misal F-01>
---

Fitur: $ARGUMENTS

## 0. Sumber dokumen: gateway
- Dokumen fitur dibaca lewat `mcp__gateway-dev__read_work`, bukan dari `docs/*.md` lokal. `id` = baris `Gateway: F-xxxx` di section fitur `docs/brd.md`. Argumen boleh ID lokal (`F-<nn>`) atau ID gateway; kalau ID gateway tidak ketemu, cari dengan `list_work` lalu tanya user.
- Panggil `read_work` tanpa `doc` untuk kartu fitur (status, dokumen yang ada), lalu per dokumen: `brd`, `user-story`, `task`, `scenario-test`, `mockup.html`.
- Kalau MCP gagal, pakai file lokal sebagai cadangan dan beri tahu user.
- Sebut `id` gateway ke tiap agent yang dipanggil supaya mereka membaca dari sumber yang sama.

## 1. Cek syarat
- ID kosong: tampilkan tabel "Daftar fitur" dari `docs/brd.md` dan tanya fitur mana.
- Dokumen `task` (dari gateway) wajib ada dengan `Status: DISETUJUI`. Kalau tidak ada atau masih DRAFT, berhenti dan sarankan `/pilot`.
- Dokumen `scenario-test` (dari gateway) wajib ada. Kalau tidak ada, tanya user: "Buat scenario test sekarang?" Ya: ikuti skill `scenario-test`, tampilkan ringkasannya, lalu lanjut ke langkah 2. Tidak: berhenti.
- Cek kolom "Bergantung" di task fitur ini. Kalau bergantung pada task fitur lain yang belum selesai, beri tahu user dan tanya apakah tetap lanjut.

## 2. Implementasi
- Panggil `backend-engineer` untuk task BE fitur ini, beri ID fitur dan ID task.
- Lalu panggil `frontend-engineer` untuk task FE, beri ID fitur, ID task, dan kontrak API final dari backend.
- Task yang tidak saling bergantung boleh paralel, kecuali keduanya mengubah section modul yang sama di `docs/technical.md`.
- Kalau engineer melaporkan rencana harus berubah signifikan, berhenti dan tanya user.

## 3. QA & review
- Panggil `qa-reviewer` dengan ID fitur. Dia menjalankan skenario fitur ini di `docs/scenario-test.md`, termasuk regresi fitur lain.
- Skenario gagal atau temuan [PENTING]: kirim ke engineer terkait untuk diperbaiki, lalu panggil `qa-reviewer` lagi. Maksimal 3 putaran; setelah itu berhenti dan laporkan ke user. Temuan [SARAN] boleh dilewati.

## 4. Ringkas
- Task selesai (ID) dan yang belum, kalau ada.
- Skenario: lulus / gagal / dilewati, termasuk regresi.
- Temuan review yang tidak diperbaiki, beserta alasannya.
- Section `docs/technical.md` yang diupdate.
- Skenario yang perlu direvisi (dari laporan QA), kalau ada.
- Langkah berikut: `/commit` atau `/pr`.
