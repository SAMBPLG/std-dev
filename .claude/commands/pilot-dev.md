---
description: Implementasi fitur dari task.md (backend → frontend → QA dengan scenario-test.md). Jalankan setelah /pilot dan /create-scenario-test
argument-hint: <slug fitur di docs/features/>
---

Fitur: $ARGUMENTS

## 1. Cek syarat
- Slug kosong: tampilkan daftar folder di `docs/features/` dan tanya fitur mana.
- Wajib ada `docs/features/<slug>/task.md` dengan `Status: DISETUJUI`. Kalau tidak ada atau masih DRAFT, berhenti dan sarankan `/pilot`.
- Wajib ada `docs/features/<slug>/scenario-test.md`. Kalau tidak ada, berhenti dan sarankan `/create-scenario-test <slug>`.

## 2. Implementasi
- Panggil `backend-engineer` untuk task `[BE]` dari `task.md`, beri slug dan ID task.
- Lalu panggil `frontend-engineer` untuk task `[FE]`, beri slug, ID task, dan kontrak API final dari backend.
- Task yang tidak saling bergantung (lihat kolom "Bergantung") boleh paralel, kecuali keduanya mengubah section modul yang sama di `docs/technical.md`.
- Kalau engineer melaporkan rencana harus berubah signifikan, berhenti dan tanya user.

## 3. QA & review
- Panggil `qa-reviewer` dengan slug. Dia menjalankan skenario di `scenario-test.md`.
- Skenario gagal atau temuan [PENTING]: kirim ke engineer terkait untuk diperbaiki, lalu panggil `qa-reviewer` lagi. Maksimal 3 putaran; setelah itu berhenti dan laporkan ke user. Temuan [SARAN] boleh dilewati.

## 4. Ringkas
- Task selesai (ID) dan yang belum, kalau ada.
- Skenario: lulus / gagal / dilewati dari `scenario-test.md`.
- Temuan review yang tidak diperbaiki, beserta alasannya.
- Section `docs/technical.md` yang diupdate.
- Skenario yang perlu direvisi (dari laporan QA), kalau ada.
- Langkah berikut: `/commit` atau `/pr`.
