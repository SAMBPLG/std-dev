---
description: Alur kerja fitur/perubahan besar — rencana, implementasi, test, review
argument-hint: <deskripsi fitur atau perubahan>
---

Kerjakan: $ARGUMENTS

1. **Pahami & rencanakan.** Baca `CLAUDE.md`, section modul terkait di `docs/business.md` (termasuk aturan `BR-...`) dan `docs/technical.md`, lalu kode terkait. Jelaskan rencana singkat: file yang diubah, pendekatan, dan aturan bisnis yang tersentuh. Lalu **TUNGGU persetujuan saya**.
2. **Implementasi** sesuai rencana. Kalau di tengah jalan rencana harus berubah signifikan, berhenti dan tanya dulu.
3. **Test.** Panggil subagent `tester`. Kalau ada yang gagal, perbaiki lalu panggil lagi. Maksimal 3 putaran; setelah itu berhenti dan laporkan ke saya.
4. **Review.** Panggil subagent `code-reviewer`. Perbaiki semua temuan [PENTING]. Temuan [SARAN] boleh dilewati.
5. **Ringkas:**
   - Apa yang berubah (maks 5 poin)
   - Hasil test
   - Temuan reviewer yang tidak diperbaiki, beserta alasannya
   - Dokumen yang perlu di-update (`business.md` / `technical.md` / `CLAUDE.md`), kalau ada
   - Saran langkah berikutnya: `/commit` atau `/pr`
