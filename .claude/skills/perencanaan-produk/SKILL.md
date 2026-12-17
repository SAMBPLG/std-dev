---
name: perencanaan-produk
description: Cara memecah BRD dan user story satu fitur jadi section di docs/task.md berisi task BE/FE berurutan, file yang disentuh, dependensi, dan estimasi hari kerja. Pakai saat merencanakan fitur sebelum implementasi.
---

# Perencanaan produk

Output: section `F-<nn>` di `docs/task.md`.

## Langkah
1. Baca section `F-<nn>` di `docs/brd.md`, `docs/user-story.md`, dan `docs/mockup.html` (kalau ada), lalu `CLAUDE.md` dan section modul terkait di `docs/technical.md`.
2. Cek task fitur lain di `docs/task.md` yang menyentuh file/modul sama, terutama yang belum selesai. Tulis dependensinya.
3. Lihat kode yang akan tersentuh supaya task menyebut file nyata, bukan tebakan.
4. Scope mengikuti BRD. Jangan menambah fitur yang tidak ada di BRD; usulan tambahan masuk "Catatan".
5. Pecah jadi task kecil yang masing-masing bisa direview sendiri (idealnya ≤ 2 hari):
   - `BE` API, service, query, migrasi.
   - `FE` halaman, komponen, form, integrasi API (mengacu ke mockup).
   - Urutan: migrasi → BE → FE. Tulis dependensi antar task.
6. Estimasi tiap task dalam hari kerja (0.25, 0.5, 1, 1.5, 2, ...). Termasuk menulis test unit/integrasi untuk task itu.
7. Tulis section dengan format di bawah, lalu isi kolom "Status task" fitur ini di tabel "Daftar fitur" `docs/brd.md` dengan `DRAFT`. File belum ada: buat dengan header. Revisi: ubah section fitur itu saja.

## Format `docs/task.md`

```markdown
# Task

## F-<nn> — <Nama fitur>

Status: DRAFT | DISETUJUI

| ID | Tipe | Task | File utama | Bergantung | US/AC | Estimasi (hari) |
|---|---|---|---|---|---|---|
| T-<n> | BE | <task> | `<path>` | - | US-1 (AC-1.1, AC-1.2) | 1 |
| T-<n> | FE | <task> | `<path>` | T-.. | US-1 | 1.5 |

### Total estimasi
- BE: <n> hari
- FE: <n> hari
- Total: <n> hari

### Kontrak API (rencana)
- `<METHOD /path>` — request — response — kode error

### Risiko
- <dampak ke fitur/modul lain, migrasi data, kontrak API yang dipakai client lain, atau "-">

### Catatan
- <asumsi estimasi, usulan di luar scope, atau "-">
```

## Aturan
- ID task `T-<n>` unik di seluruh file. Nomor baru = nomor terbesar + 1.
- Tiap AC fitur ini harus tercakup minimal satu task.
- Tiap aturan BR baru di fitur ini harus jelas diterapkan di task mana (biasanya BE).
- Estimasi jujur. Kalau ada ketidakpastian besar (integrasi baru, skema belum jelas), tulis asumsinya di "Catatan".

## Risiko yang wajib dicek
- Field/tabel/fungsi yang dipakai modul atau fitur lain (cari pemakainya dengan Grep).
- Migrasi yang mengubah atau menghapus data yang sudah ada.
- Perubahan kontrak API yang dipakai client lain.
