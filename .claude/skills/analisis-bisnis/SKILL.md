---
name: analisis-bisnis
description: Cara menganalisis permintaan fitur jadi kebutuhan dan aturan bisnis ber-ID BR-<MODUL>-<NN> di docs/business.md. Pakai saat menerjemahkan permintaan bisnis ke kebutuhan sistem.
---

# Analisis bisnis

## Langkah
1. Baca `CLAUDE.md`, lalu section modul terkait di `docs/business.md` dan `docs/technical.md`. Jangan baca seluruh file kalau tidak perlu.
2. Cari aturan yang sudah tertanam di kode: validasi, constraint database, transisi status, perhitungan, hak akses. Kode adalah sumber kebenaran kalau dokumen berbeda; catat perbedaannya.
3. Uraikan permintaan:
   - Aktor: siapa yang melakukan, siapa yang terdampak.
   - Pemicu dan hasil akhir yang diharapkan.
   - Data yang dibaca/ditulis dan modul yang tersentuh.
   - Kasus batas: nilai kosong, nol, negatif, duplikat, tanggal batas, status tidak valid, akses tanpa hak.
4. Tulis aturan baru atau ubah aturan lama di `docs/business.md` dengan format yang ada di file itu.

## Aturan ID
- Format `BR-<MODUL>-<NN>`, nomor lanjut dari yang terbesar di modul itu.
- ID tidak dipakai ulang. Aturan yang dibuang ditandai `[DIHAPUS]`, bukan dihapus.
- Aturan yang belum dikonfirmasi user diberi tanda `[DRAFT]`.

## Aturan yang baik
- Satu aturan = satu hal yang bisa diuji benar/salah.
- Pakai angka dan kondisi konkret ("maksimal 3 kali per hari"), bukan kata kabur ("sewajarnya").
- Sebutkan perilaku saat aturan dilanggar (ditolak dengan pesan apa, atau dicatat).
