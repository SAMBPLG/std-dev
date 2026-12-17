---
name: analisis-bisnis
description: Cara menganalisis permintaan fitur jadi BRD (brd.md, aturan BR-...) dan user story (user-story.md) di docs/features/<slug>/. Pakai saat menerjemahkan permintaan bisnis ke kebutuhan sistem.
---

# Analisis bisnis

Output: dua file di `docs/features/<slug>/`, yaitu `brd.md` dan `user-story.md`. Folder dan slug diberikan oleh pemanggil.

## Langkah
1. Baca `CLAUDE.md` dan section modul terkait di `docs/technical.md`. Jangan baca seluruh file kalau tidak perlu.
2. Cek fitur lain di `docs/features/*/brd.md` yang menyentuh modul sama, supaya aturan tidak bertabrakan.
3. Cari aturan yang sudah tertanam di kode: validasi, constraint database, transisi status, perhitungan, hak akses. Kode adalah sumber kebenaran kalau dokumen berbeda; catat perbedaannya di BRD.
4. Uraikan permintaan:
   - Aktor: siapa yang melakukan, siapa yang terdampak.
   - Pemicu dan hasil akhir yang diharapkan.
   - Data yang dibaca/ditulis dan modul yang tersentuh.
   - Kasus batas: nilai kosong, nol, negatif, duplikat, tanggal batas, status tidak valid, akses tanpa hak.
5. Tulis `brd.md` dan `user-story.md` dengan format di bawah. Kalau file sudah ada (revisi), ubah bagian yang perlu saja.

## Format `brd.md`

```markdown
# BRD — <Nama fitur>

Status: DRAFT | DISETUJUI

## Latar belakang
<masalah yang diselesaikan, 2-4 kalimat>

## Tujuan
- <hasil bisnis yang terukur>

## Scope
- Masuk: <...>
- Tidak masuk: <...>

## Aktor & hak akses
| Aktor/role | Boleh |
|---|---|

## Aturan bisnis
### BR-<MODUL>-<NN> — <judul singkat>
- **Aturan:** <1-2 kalimat, tegas, bisa diuji>
- **Pengecualian:** <atau "-">
- **Kalau dilanggar:** <ditolak dengan pesan apa / dicatat>

## Data
| Field | Tipe | Wajib | Constraint |
|---|---|---|---|

## Modul terdampak
- <modul> — <dampak>

## Catatan & pertanyaan terbuka
- <atau "-">
```

## Format `user-story.md`

```markdown
# User Story — <Nama fitur>

## US-<n>: <judul>
Sebagai <role>, saya ingin <aksi>, supaya <manfaat>.

Aturan terkait: BR-..., BR-...

Acceptance criteria:
- AC-<n>.<m>: Given <kondisi>, when <aksi>, then <hasil>
```

## Aturan ID
- Aturan bisnis: `BR-<MODUL>-<NN>`, unik di seluruh project. Nomor lanjut dari yang terbesar untuk modul itu di `docs/features/*/brd.md` (cari dengan Grep).
- ID tidak dipakai ulang. Aturan yang dibuang ditandai `[DIHAPUS]`, bukan dihapus.
- User story `US-<n>` dan AC `AC-<n>.<m>` berlaku per fitur.

## Aturan yang baik
- Satu aturan = satu hal yang bisa diuji benar/salah.
- Pakai angka dan kondisi konkret ("maksimal 3 kali per hari"), bukan kata kabur ("sewajarnya").
- Tiap aturan BR minimal muncul di satu user story.
- Tiap user story punya AC jalur sukses dan minimal satu AC jalur gagal (input salah, tanpa hak akses, data tidak ditemukan).
- Status BRD tetap `DRAFT`. Pemanggil yang mengubahnya jadi `DISETUJUI` setelah user setuju.
