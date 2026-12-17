---
name: analisis-bisnis
description: Cara menganalisis permintaan fitur jadi section BRD di docs/brd.md (aturan BR-...) dan user story di docs/user-story.md, dengan mempertimbangkan fitur yang sudah ada. Pakai saat menerjemahkan permintaan bisnis ke kebutuhan sistem.
---

# Analisis bisnis

Output: satu section fitur baru (atau revisi) di `docs/brd.md` dan `docs/user-story.md`. ID fitur `F-<nn>` diberikan oleh pemanggil.

## Langkah
1. Baca `CLAUDE.md` dan section modul terkait di `docs/technical.md`.
2. **Pelajari fitur yang sudah ada.** Baca tabel "Daftar fitur" di `docs/brd.md`, lalu section fitur dan aturan `BR-...` untuk modul yang akan tersentuh (cari dengan Grep). Tentukan:
   - Fitur yang terkait atau dipakai ulang (data, aturan, layar).
   - Aturan yang bentrok dengan permintaan baru.
   - Aturan lama yang harus berubah.
   Semua temuan ini wajib ditanyakan atau dikonfirmasi ke user, jangan diputuskan sendiri.
3. Cari aturan yang sudah tertanam di kode: validasi, constraint database, transisi status, perhitungan, hak akses. Kode adalah sumber kebenaran kalau dokumen berbeda; catat perbedaannya.
4. Uraikan permintaan:
   - Aktor: siapa yang melakukan, siapa yang terdampak.
   - Pemicu dan hasil akhir yang diharapkan.
   - Data yang dibaca/ditulis dan modul yang tersentuh.
   - Kasus batas: nilai kosong, nol, negatif, duplikat, tanggal batas, status tidak valid, akses tanpa hak.
5. Tulis section di kedua file dengan format di bawah, lalu tambah baris di tabel "Daftar fitur". File belum ada: buat dengan header dari format. Revisi: ubah section fitur itu saja.

## Format `docs/brd.md`

```markdown
# BRD

## Daftar fitur
| ID | Fitur | Modul | Status BRD | Status task |
|---|---|---|---|---|
| F-01 | <nama> | <modul> | DRAFT / DISETUJUI | - / DRAFT / DISETUJUI |

## F-<nn> — <Nama fitur>

Status: DRAFT | DISETUJUI
Fitur terkait: <F-.. — hubungannya, atau "-">

### Latar belakang
<masalah yang diselesaikan, 2-4 kalimat>

### Tujuan
- <hasil bisnis yang terukur>

### Scope
- Masuk: <...>
- Tidak masuk: <...>

### Aktor & hak akses
| Aktor/role | Boleh |
|---|---|

### Aturan bisnis
#### BR-<MODUL>-<NN> — <judul singkat>
- **Aturan:** <1-2 kalimat, tegas, bisa diuji>
- **Pengecualian:** <atau "-">
- **Kalau dilanggar:** <ditolak dengan pesan apa / dicatat>

### Data
| Field | Tipe | Wajib | Constraint |
|---|---|---|---|

### Dampak ke fitur lain
- <F-.. / BR-.. yang berubah atau terdampak, atau "-">

### Catatan & pertanyaan terbuka
- <atau "-">
```

## Format `docs/user-story.md`

```markdown
# User Story

## F-<nn> — <Nama fitur>

### US-<n>: <judul>
Sebagai <role>, saya ingin <aksi>, supaya <manfaat>.

Aturan terkait: BR-..., BR-...

Acceptance criteria:
- AC-<n>.<m>: Given <kondisi>, when <aksi>, then <hasil>
```

## Aturan ID
- Semua ID unik di seluruh project. Nomor baru = nomor terbesar yang sudah ada + 1 (cari dengan Grep).
  - Aturan bisnis: `BR-<MODUL>-<NN>`, per modul.
  - User story `US-<n>`, AC `AC-<n>.<m>` (n = nomor US).
- ID tidak dipakai ulang. Aturan yang dibuang ditandai `[DIHAPUS oleh F-<nn>]`, bukan dihapus.
- Aturan lama yang diubah fitur baru: ubah di tempatnya, tambah baris `- **Diubah oleh:** F-<nn>`, dan catat di "Dampak ke fitur lain" fitur baru.

## Aturan yang baik
- Satu aturan = satu hal yang bisa diuji benar/salah.
- Pakai angka dan kondisi konkret ("maksimal 3 kali per hari"), bukan kata kabur ("sewajarnya").
- Jangan menduplikasi aturan yang sudah ada di fitur lain; rujuk ID-nya.
- Tiap aturan BR baru minimal muncul di satu user story.
- Tiap user story punya AC jalur sukses dan minimal satu AC jalur gagal (input salah, tanpa hak akses, data tidak ditemukan).
- Status BRD tetap `DRAFT`. Pemanggil yang mengubahnya jadi `DISETUJUI` setelah user setuju.
