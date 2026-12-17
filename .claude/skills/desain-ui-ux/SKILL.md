---
name: desain-ui-ux
description: Cara merancang alur layar, state, validasi, dan aksesibilitas dengan memakai ulang komponen yang sudah ada di project. Pakai saat fitur menambah atau mengubah UI.
---

# Desain UI/UX

## Langkah
1. Baca task `[UI]`/`[FE]` dan acceptance criteria dari product-manager.
2. Inventaris dulu yang sudah ada: komponen bersama (button, input, table, modal, form), layout, token warna/spacing, pola halaman serupa. Cari dengan Glob/Grep di folder komponen.
3. Rancang dari halaman serupa yang sudah ada. Konsistensi dengan aplikasi lebih penting dari ide baru.
4. Tulis spesifikasi sesuai format laporan agent.

## Prinsip
- Pakai ulang komponen. Komponen baru hanya kalau benar-benar tidak ada padanannya; sebutkan alasannya.
- Setiap layar yang memuat data punya 4 state: loading, kosong, error, sukses.
- Aksi berbahaya (hapus, batalkan, kirim final) perlu konfirmasi dan jelas tidak bisa dibatalkan.
- Validasi tampil di dekat field, dengan teks yang memberi tahu cara memperbaiki ("Tanggal harus setelah hari ini"), bukan sekadar "Input tidak valid".
- Pesan error dari aturan `BR-...` memakai bahasa user, bukan istilah teknis.
- Jangan kehilangan input user saat error.

## Aksesibilitas minimum
- Semua input punya label; ikon-only button punya label teks/aria.
- Bisa dipakai penuh dengan keyboard, urutan fokus logis, fokus terlihat.
- Kontras teks cukup; status tidak hanya dibedakan dengan warna.
- Tampilan tetap bisa dipakai di layar sempit kalau aplikasi mendukung mobile.
