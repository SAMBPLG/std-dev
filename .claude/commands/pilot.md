---
description: Pilot tim agent (BA, PM, UI/UX, BE, FE, QA) untuk fitur/perubahan besar — analisis, rencana, implementasi, QA
argument-hint: <deskripsi fitur atau perubahan>
---

Kerjakan: $ARGUMENTS

1. **Analisis.** Panggil subagent `business-analyst`. Selama dia mengembalikan "Pertanyaan berikutnya", tanyakan pertanyaan itu ke saya apa adanya, lalu kirim jawaban saya ke agent yang sama dengan SendMessage. Ulangi sampai tidak ada cabang terbuka dan dia menulis aturan `BR-...`.
2. **Rencana.** Panggil subagent `product-manager` dengan hasil langkah 1. Kalau ada task `[UI]`, panggil subagent `ui-ux-designer`. Tampilkan rencana singkat: task, file yang diubah, acceptance criteria, aturan `BR-...` yang tersentuh, risiko. Lalu **TUNGGU persetujuan saya**.
3. **Implementasi.** Panggil `backend-engineer` untuk task `[BE]`, lalu `frontend-engineer` untuk task `[FE]` dengan kontrak API dari backend dan spesifikasi UI/UX. Task yang tidak saling bergantung boleh paralel. Kalau rencana harus berubah signifikan, berhenti dan tanya dulu.
4. **QA & review.** Panggil subagent `qa-reviewer` dengan acceptance criteria. Test gagal atau temuan [PENTING]: kirim ke engineer terkait untuk diperbaiki, lalu panggil `qa-reviewer` lagi. Maksimal 3 putaran; setelah itu berhenti dan laporkan ke saya. Temuan [SARAN] boleh dilewati.
5. **Ringkas:**
   - Apa yang berubah (maks 5 poin)
   - Hasil test dan acceptance criteria
   - Temuan review yang tidak diperbaiki, beserta alasannya
   - Dokumen yang perlu di-update (`business.md` / `technical.md` / `CLAUDE.md`), kalau ada
   - Saran langkah berikutnya: `/commit` atau `/pr`
