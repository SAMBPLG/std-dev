---
name: desain-ui-ux
description: Cara membuat mockup UI/UX HTML statis per fitur sebagai section di docs/mockup.html, memakai ulang komponen, gaya, dan layar fitur yang sudah ada. Pakai saat fitur menambah atau mengubah UI.
---

# Desain UI/UX

Output: section `F-<nn>` di `docs/mockup.html`, satu file HTML statis untuk semua fitur yang bisa dibuka langsung di browser.

## Langkah
1. Baca section `F-<nn>` di `docs/brd.md` dan `docs/user-story.md`.
2. Baca mockup fitur lain di `docs/mockup.html`, terutama yang terkait. Layar baru harus konsisten dengan yang sudah ada; layar yang sama dipakai ulang, bukan digambar ulang dengan beda.
3. Inventaris yang sudah ada di kode: komponen bersama (button, input, table, modal, form), layout, token warna/spacing/font, pola halaman serupa. Cari dengan Glob/Grep di folder komponen dan file style.
4. Tulis atau ubah section fitur ini. File belum ada: buat dengan struktur di bawah. Revisi: ubah section fitur itu saja.

## Struktur `docs/mockup.html`
- Satu file, CSS inline di satu `<style>` bersama. Tanpa JavaScript framework, tanpa CDN, tanpa request ke luar. JavaScript kecil boleh hanya untuk berpindah fitur/state.
- Navigasi di atas: daftar fitur (`F-01 — nama`) yang menuju `<section id="F-<nn>">`.
- Pakai warna, font, spacing, radius yang sama dengan project (salin nilai token dari kode). Kalau project belum punya UI, pakai gaya netral sederhana. Token disimpan sebagai CSS variable di `<style>` bersama dan dipakai semua fitur.

## Isi section fitur
- Satu sub-bagian per layar, dengan judul layar dan US yang dilayani (`US-1`).
- Tiap layar yang memuat data ditampilkan dalam 4 state: loading, kosong, error, sukses.
- Isi pakai data contoh yang realistis (nama, angka, tanggal format lokal), bukan "Lorem ipsum".
- "Catatan untuk FE" di akhir section:
  - Alur: langkah user dari awal sampai selesai.
  - Komponen: nama → pakai ulang `<path komponen>` / dari mockup `F-..` / baru (alasan).
  - Validasi & pesan: field — aturan (BR-...) — teks pesan.
  - Aksesibilitas yang perlu dijaga.

## Prinsip
- Pakai ulang komponen. Komponen baru hanya kalau benar-benar tidak ada padanannya; sebutkan alasannya.
- Aksi berbahaya (hapus, batalkan, kirim final) perlu konfirmasi dan jelas tidak bisa dibatalkan.
- Validasi tampil di dekat field, dengan teks yang memberi tahu cara memperbaiki ("Tanggal harus setelah hari ini"), bukan sekadar "Input tidak valid".
- Pesan error dari aturan `BR-...` memakai bahasa user, bukan istilah teknis.
- Jangan kehilangan input user saat error.

## Aksesibilitas minimum
- Semua input punya label; ikon-only button punya label teks/aria.
- Bisa dipakai penuh dengan keyboard, urutan fokus logis, fokus terlihat.
- Kontras teks cukup; status tidak hanya dibedakan dengan warna.
- Tampilan tetap bisa dipakai di layar sempit kalau aplikasi mendukung mobile.
