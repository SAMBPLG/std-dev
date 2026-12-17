---
name: perencanaan-produk
description: Cara memecah BRD dan user story jadi task.md berisi task BE/FE berurutan, file yang disentuh, dependensi, dan estimasi hari kerja. Pakai saat merencanakan fitur sebelum implementasi.
---

# Perencanaan produk

Output: `docs/features/<slug>/task.md`.

## Langkah
1. Baca `brd.md`, `user-story.md`, dan `mockup.html` (kalau ada) di `docs/features/<slug>/`, lalu `CLAUDE.md` dan section modul terkait di `docs/technical.md`.
2. Lihat kode yang akan tersentuh supaya task menyebut file nyata, bukan tebakan.
3. Scope mengikuti BRD. Jangan menambah fitur yang tidak ada di BRD; usulan tambahan masuk "Catatan".
4. Pecah jadi task kecil yang masing-masing bisa direview sendiri (idealnya ≤ 2 hari):
   - `[BE]` API, service, query, migrasi.
   - `[FE]` halaman, komponen, form, integrasi API (mengacu ke `mockup.html`).
   - Urutan: migrasi → BE → FE. Tulis dependensi antar task.
5. Estimasi tiap task dalam hari kerja (0.25, 0.5, 1, 1.5, 2, ...). Termasuk menulis test unit/integrasi untuk task itu.
6. Tulis `task.md` dengan format di bawah. Kalau sudah ada (revisi), ubah bagian yang perlu saja.

## Format `task.md`

```markdown
# Task — <Nama fitur>

Status: DRAFT | DISETUJUI

| ID | Tipe | Task | File utama | Bergantung | US/AC | Estimasi (hari) |
|---|---|---|---|---|---|---|
| T-1 | BE | <task> | `<path>` | - | US-1 (AC-1.1, AC-1.2) | 1 |
| T-2 | FE | <task> | `<path>` | T-1 | US-1 | 1.5 |

## Total estimasi
- BE: <n> hari
- FE: <n> hari
- Total: <n> hari

## Kontrak API (rencana)
- `<METHOD /path>` — request — response — kode error

## Risiko
- <dampak lintas modul, migrasi data, kontrak API yang dipakai client lain, atau "-">

## Catatan
- <asumsi estimasi, usulan di luar scope, atau "-">
```

## Aturan
- Tiap AC di `user-story.md` harus tercakup minimal satu task.
- Tiap aturan BR di `brd.md` harus jelas diterapkan di task mana (biasanya `[BE]`).
- Estimasi jujur. Kalau ada ketidakpastian besar (integrasi baru, skema belum jelas), tulis asumsinya di "Catatan".

## Risiko yang wajib dicek
- Field/tabel/fungsi yang dipakai modul lain (cari pemakainya dengan Grep).
- Migrasi yang mengubah atau menghapus data yang sudah ada.
- Perubahan kontrak API yang dipakai client lain.
