---
name: scenario-test
description: Cara membuat section skenario test satu fitur (TS-nn positif, negatif, edge) di docs/scenario-test.md dari BRD, user story, mockup, dan task, termasuk regresi fitur lama yang terdampak. Dipakai /create-scenario-test, /pilot, dan /pilot-dev; dibaca qa-reviewer.
---

# Scenario test

Output: section `F-<nn>` di `docs/scenario-test.md`. Syarat: section `F-<nn>` sudah ada di `docs/brd.md`, `docs/user-story.md`, dan `docs/task.md`.

## Baca
Section `F-<nn>` di `docs/brd.md`, `docs/user-story.md`, `docs/mockup.html` (kalau ada), dan `docs/task.md` (terutama kontrak API). Lalu `CLAUDE.md` (perintah test), section modul terkait di `docs/technical.md`, dan pola test yang sudah ada di project supaya level skenario realistis.

Cek "Dampak ke fitur lain" di BRD fitur ini. Untuk tiap fitur lama yang terdampak, ambil skenario yang relevan dari section fitur itu di `docs/scenario-test.md` sebagai regresi.

## Format `docs/scenario-test.md`

File belum ada: buat dengan header. Revisi: ubah section fitur itu saja.

```markdown
# Scenario Test

## F-<nn> — <Nama fitur>

| ID | Skenario | US/AC | BR | Tipe | Level |
|---|---|---|---|---|---|
| TS-<nn> | <judul> | AC-1.1 | BR-... | positif | integrasi |

Regresi fitur lain: <TS-.. dari F-.. yang wajib dijalankan ulang, atau "-">

### TS-<nn> — <judul>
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
- ID `TS-<nn>` unik di seluruh file. Nomor baru = nomor terbesar + 1.
- Tiap AC minimal satu skenario. Tiap aturan BR baru atau yang diubah minimal satu skenario positif dan satu negatif.
- Wajib ada skenario edge: kosong, nol, negatif, duplikat, tanggal batas, tanpa hak akses, data tidak ditemukan (yang relevan saja).
- Level UI hanya untuk yang memang perlu dilihat di layar (state loading/kosong/error, pesan validasi, alur). Logika diuji di level unit/integrasi.
- Data uji dan hasil diharapkan harus konkret, bukan "data valid" atau "berhasil".
- Jangan mengarang perilaku yang tidak ada di BRD/user story. Yang tidak jelas, tulis di sub-bagian "Pertanyaan" di akhir section.
- Hanya tulis section fitur ini di `docs/scenario-test.md`. Jangan ubah dokumen lain atau kode.

## Simpan ke gateway
Setelah section ditulis atau direvisi, panggil `mcp__gateway-dev__save_work` dengan `id` dari baris `Gateway: F-xxxx` di section fitur `docs/brd.md`, `docs.scenario-test` berisi section F-<nn> saja, dan `event`. Kalau ID tidak ada atau panggilan gagal, tulis "Gateway: gagal — <alasan>" di laporan.

## Laporan
```
File: docs/scenario-test.md (section F-<nn>)
Skenario: <n> (positif <n>, negatif <n>, edge <n>; UI <n>)
Regresi: <TS-.. dari F-.., atau "-">
AC tanpa skenario: <daftar, atau "-">
Pertanyaan: <atau "-">
Gateway: <tersimpan / gagal>
Langkah berikut: /pilot-dev F-<nn>
```
