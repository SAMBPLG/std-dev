---
description: Buat scenario-test.md untuk fitur dari BRD, user story, mockup, dan task. Dibaca agent qa-reviewer di /pilot-dev
argument-hint: <slug fitur di docs/features/>
---

Fitur: $ARGUMENTS

## 1. Cek syarat
- Slug kosong: tampilkan daftar folder di `docs/features/` dan tanya fitur mana.
- Wajib ada `docs/features/<slug>/brd.md`, `user-story.md`, dan `task.md`. Kalau tidak ada, berhenti dan sarankan `/pilot`.
- `task.md` masih `Status: DRAFT`: beri tahu user, tanya apakah tetap lanjut.
- `scenario-test.md` sudah ada: tanya apakah ditimpa atau direvisi.

## 2. Baca
`brd.md`, `user-story.md`, `mockup.html` (kalau ada), `task.md` (terutama kontrak API), `CLAUDE.md` (perintah test), dan section modul terkait di `docs/technical.md`. Lihat juga pola test yang sudah ada di project supaya level skenario realistis.

## 3. Tulis `docs/features/<slug>/scenario-test.md`

```markdown
# Scenario Test — <Nama fitur>

Sumber: brd.md, user-story.md, task.md

## Ringkasan
| ID | Skenario | US/AC | BR | Tipe | Level |
|---|---|---|---|---|---|
| TS-01 | <judul> | AC-1.1 | BR-... | positif | integrasi |

## TS-01 — <judul>
- **US/AC:** AC-1.1
- **Aturan:** BR-... (atau "-")
- **Tipe:** positif / negatif / edge
- **Level:** unit / integrasi / UI
- **Prasyarat:** <data, role login, kondisi awal>
- **Langkah:**
  1. <aksi>
- **Data uji:** <nilai konkret>
- **Hasil diharapkan:** <status code / pesan / perubahan data / tampilan, konkret>
```

## Aturan
- Tiap AC minimal satu skenario. Tiap aturan BR minimal satu skenario positif dan satu negatif.
- Wajib ada skenario edge: kosong, nol, negatif, duplikat, tanggal batas, tanpa hak akses, data tidak ditemukan (yang relevan saja).
- Level UI hanya untuk yang memang perlu dilihat di layar (state loading/kosong/error, pesan validasi, alur). Logika diuji di level unit/integrasi.
- Data uji dan hasil diharapkan harus konkret, bukan "data valid" atau "berhasil".
- Jangan mengarang perilaku yang tidak ada di BRD/user story. Yang tidak jelas, tulis di section "Pertanyaan" di akhir file.
- Hanya tulis `scenario-test.md`. Jangan ubah dokumen lain atau kode.

## 4. Lapor
```
File: docs/features/<slug>/scenario-test.md
Skenario: <n> (positif <n>, negatif <n>, edge <n>; UI <n>)
AC tanpa skenario: <daftar, atau "-">
Pertanyaan: <atau "-">
Langkah berikut: /pilot-dev <slug>
```
