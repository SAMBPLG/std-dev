---
description: Jalankan test (unit test dan skenario) lalu tulis laporan tes ke file .md
argument-hint: <fitur atau task yang diuji, boleh sertakan ID Redmine #123>
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git log:*), Bash(git branch:*), Bash(date:*), Bash(npm test:*), Bash(npm run test:*), Bash(npm run lint:*), Read, Grep, Glob, Write
---

## Konteks

- Branch: !`git branch --show-current`
- Status: !`git status --short`
- Diff: !`git diff HEAD --stat`
- Tanggal: !`date +%F`

## Tugas

Uji: $ARGUMENTS

Kalau argumen kosong, simpulkan fitur yang diuji dari diff dan nama branch, lalu sebut kesimpulanmu di awal.

### 1. Siapkan
1. Baca `CLAUDE.md` (perintah test, lingkungan), section fitur terkait di `docs/brd.md` (aturan `BR-...`), dan section modul di `docs/technical.md`. Kalau fitur sudah punya skenario di `docs/scenario-test.md`, pakai itu sebagai dasar (`TS-<nn>`) dan tambahkan skenario yang kurang.
2. Baca diff (`git diff HEAD`) untuk tahu apa yang berubah.
3. Susun daftar skenario dan beri kode huruf (A, B, C, ...): jalur normal, tiap aturan `BR-...`, dan edge case penting (kosong, nol, negatif, duplikat, batas nilai). Tampilkan daftar ini ke user sebelum menjalankan, tapi tidak perlu menunggu persetujuan kecuali ada skenario yang menulis data ke DB atau lingkungan selain dev.

### 2. Jalankan
- Unit test: jalankan perintah test dari `CLAUDE.md` untuk modul yang berubah (bukan seluruh suite, kecuali perubahannya lintas modul). Catat jumlah lulus dan package yang dijalankan.
- Skenario: jalankan lewat cara yang ada (UI, API/Postman, atau query DB), lalu baca **hasil sebenarnya dari data nyata** (halaman, response, atau tabel DB), bukan dari asumsi kode.
- Boleh membuat file test baru atau data uji, tapi **jangan mengubah kode aplikasi**, walaupun penyebab gagalnya jelas. Itu masuk Temuan.
- Hanya lingkungan **dev** atau **uat**. Jangan pernah menyentuh produksi (`prd`, `prod`).
- Jangan menghapus data uji sendiri tanpa izin user. Catat di bagian "Data uji yang tertinggal".
- Kalau suatu skenario tidak bisa dijalankan (akses, data, layanan mati), tandai **Diblokir** dan jelaskan, jangan ditulis Lulus.

### 3. Tulis laporan
Simpan ke `test-report-<nama-fitur>.md` di root project (`<nama-fitur>` kebab-case). Kalau file sudah ada, tanya user: timpa atau pakai nama lain.

Aturan isi:
- Hanya tulis hasil yang benar-benar dijalankan. Yang tidak dijalankan masuk "Tidak diuji".
- Ikuti template di bawah, **urutan bagian tidak boleh diubah**. Ganti semua `<...>`, hapus komentar HTML dan baris contoh. Bagian yang tidak relevan boleh dihapus, **kecuali** "Data uji yang tertinggal", yang wajib ada.
- Redmine: ambil dari argumen. Kalau tidak ada, tulis `-`. Jangan mengarang ID.
- Jangan tulis password, token, atau isi `.env`.
- Kolom "Hasil sebenarnya": nilai penting ditebalkan. Status hanya `Lulus`, `Gagal`, atau `Diblokir`.
- Bagian Ringkasan harus cocok dengan tabel Hasil (jumlah dihitung dari tabel).
- Temuan diurutkan dari yang terpenting, dengan label di judul: `(sudah diperbaiki)`, `(perlu keputusan)`, atau `(di luar cakupan)`.
- Tanggal pakai tanggal dari Konteks. Penguji: `Claude` beserta cara tes yang dipakai.

Template:

````markdown
# Laporan Tes: <Judul fitur / task>

Redmine: #<id story> (subtask Backend #<id>, QC #<id>)
Tanggal tes: <YYYY-MM-DD>
Penguji: <nama atau tool> (<cara tes, misalnya lewat UI `localhost:5173`, Postman, atau unit test>)

## Ringkasan

| | |
|---|---|
| Skenario diuji | <jumlah> (<kode awal> sampai <kode akhir>) |
| Lulus | <jumlah> |
| Gagal | <jumlah> |
| Unit test | <jumlah lulus> (<package yang dijalankan>) |
| Temuan | <jumlah bug, jumlah hal yang perlu keputusan> |

<Satu kalimat cara hasil diverifikasi, misalnya: dicek di halaman show dan langsung di tabel DB.>

## Lingkungan

- Frontend: `<url>`, proxy `<url>`, service `<nama>` di port `<port>`.
- DB: <dev / uat>. <Sebutkan bila tidak ada tes ke lingkungan lain.>
- Company `<kode>`, Sales Org `<kode>`, user `<akun>`.
- Branch: `<nama-branch>` (<sudah / belum> di-commit).

## Data uji

| Data | Nilai |
|---|---|
| <Customer / entitas> | `<id>`, <atribut penting> |
| <Data master terkait> | `<kode>`, <atribut penting> (data yang sudah ada) |
| <Data dibuat untuk tes> | `<kode>`, <atribut penting> (**dibuat untuk tes ini lewat <cara>**) |

## Hasil

| # | Skenario | Yang dikirim | Hasil yang diharapkan | Hasil sebenarnya | Status |
|---|---|---|---|---|---|
| A | <Nama skenario> | <Dokumen/ID>, <input utama>, <aksi> | <Nilai yang diharapkan> | <Nilai yang didapat> | Lulus |

<Bukti tambahan yang menunjukkan tes memakai kode yang benar, misalnya nilai sebelum dan sesudah aksi.>

## Temuan

1. **<Judul temuan> (<label>).**
   <Apa yang terjadi dan kenapa.>
   <Perbaikan atau tindak lanjut.>

## Tidak diuji

- <Kasus>: <hanya unit test / belum diuji>.
- <Kasus>: <alasan>.

## Data uji yang tertinggal di <dev / uat>

| Data | Keterangan |
|---|---|
| <jumlah> <jenis data> | <ID atau kode>, <status> |
| <Data yang berdampak ke data asli> | `<kode>`, <berlaku sampai kapan>. <Dampaknya>. **<Rekomendasi: nonaktifkan atau hapus.>** |
| <jumlah> file | <nama file> di <lokasi> |

<Belum ada yang saya hapus. / Sudah dibersihkan: <daftar>.>
````

Penjelasan tiap bagian:
- **Data uji**: semua data yang dipakai, termasuk yang kamu buat sendiri. Tandai data buatan sendiri.
- **Lingkungan**: cukup yang dibutuhkan untuk mengulang tes.
- **Hasil**: satu baris per skenario. Tambahkan bukti bahwa tes memakai kode yang benar (misalnya nilai sebelum dan sesudah).
- **Tidak diuji**: kasus yang sengaja tidak dijalankan, beserta cara tercakupnya (unit test, atau tidak sama sekali).
- **Data uji yang tertinggal**: sebutkan dampaknya ke data asli, rekomendasi pembersihan, dan apa yang sudah/belum dihapus.

### 4. Lapor ke user
Tampilkan: path file laporan, tabel Ringkasan, dan temuan yang butuh keputusan. Jangan tempel seluruh laporan. Kalau ada bug, sarankan perbaikan lalu `/test` ulang; kalau semua lulus, sarankan `/commit` atau `/pr`.
