---
name: desain-ui-ux
description: Cara membuat mockup UI/UX HTML statis (mockup.html) dari user story, dengan memakai ulang komponen dan gaya yang sudah ada di project. Pakai saat fitur menambah atau mengubah UI.
---

# Desain UI/UX

Output: `docs/features/<slug>/mockup.html`, satu file HTML statis yang bisa dibuka langsung di browser.

## Langkah
1. Baca `brd.md` dan `user-story.md` di `docs/features/<slug>/`.
2. Inventaris dulu yang sudah ada: komponen bersama (button, input, table, modal, form), layout, token warna/spacing/font, pola halaman serupa. Cari dengan Glob/Grep di folder komponen dan file style.
3. Rancang dari halaman serupa yang sudah ada. Konsistensi dengan aplikasi lebih penting dari ide baru.
4. Tulis `mockup.html`. Kalau sudah ada (revisi), ubah bagian yang perlu saja.

## Isi `mockup.html`
- Satu file, CSS inline di `<style>`. Tanpa JavaScript framework, tanpa CDN, tanpa request ke luar. JavaScript kecil boleh hanya untuk berpindah tab/state.
- Pakai warna, font, spacing, radius yang sama dengan project (salin nilai token dari kode). Kalau project belum punya UI, pakai gaya netral sederhana.
- Satu section per layar, dengan judul layar dan US yang dilayani (`US-1`).
- Tiap layar yang memuat data ditampilkan dalam 4 state: loading, kosong, error, sukses.
- Isi pakai data contoh yang realistis (nama, angka, tanggal format lokal), bukan "Lorem ipsum".
- Section "Catatan untuk FE" di akhir halaman:
  - Alur: langkah user dari awal sampai selesai.
  - Komponen: nama → pakai ulang `<path komponen>` / baru (alasan).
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
