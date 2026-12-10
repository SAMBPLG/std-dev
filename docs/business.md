# Aturan Bisnis

Satu section per modul. Tiap aturan punya ID tetap `BR-<MODUL>-<NN>`. ID tidak dipakai ulang walaupun aturannya dihapus (tandai `[DIHAPUS]`).

Dipakai oleh: `/fitur`, `/pr`, `/commit`, agent `code-reviewer`, agent `tester`.

## Format aturan

```
### BR-<MODUL>-<NN> — <judul singkat>
- **Aturan:** <1–2 kalimat, tegas, bisa diuji>
- **Pengecualian:** <kalau ada, kalau tidak "-">
- **Kode terkait:** <path file/fungsi utama>
```

## Modul: <Nama Modul>

### BR-<MODUL>-01 — <contoh: Tanggal tidak boleh lebih awal dari dokumen asal>
- **Aturan:** <contoh: tanggal retur tidak boleh sebelum tanggal faktur asal.>
- **Pengecualian:** -
- **Kode terkait:** `<path/ke/file>`
