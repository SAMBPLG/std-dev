# <Nama Project>

<1–2 kalimat: project ini apa dan untuk siapa.>

## Perintah

Command di `.claude/commands/` dan agent di `.claude/agents/` membaca bagian ini. Isi dengan perintah yang benar.

| Keperluan | Perintah |
|---|---|
| Install | `npm install` |
| Jalankan dev | `npm run dev` |
| Test (semua) | `npm test` |
| Test (satu file) | `npm test -- <path>` |
| Lint | `npm run lint` |

Kalau perintah di atas berbeda dari `npm test` / `npm run lint`, sesuaikan juga `permissions.allow` di `.claude/settings.json`.

## Dokumentasi

- `docs/business.md` — aturan bisnis, tiap aturan punya ID `BR-<MODUL>-<NN>`.
- `docs/technical.md` — struktur modul, tabel, integrasi, setup MCP (`.mcp.json`).

Hanya dua file ini di `docs/`. Topik baru (release, MCP, dll.) masuk sebagai section di salah satunya, jangan buat file `.md` baru. Teknis → `technical.md`, aturan bisnis → `business.md`.

Baca section modul yang relevan sebelum mengubah kode. Jangan baca seluruh file kalau tidak perlu.

## Struktur kode

<Daftar folder utama dan fungsinya, 5–10 baris.>

## Konvensi

- Bahasa pesan commit dan PR: Indonesia, format conventional commit (`feat`, `fix`, `hotfix`, `docs`, `chore`, `refactor`, `test`).
- Commit dan PR tanpa `Co-Authored-By` atau atribusi Claude.
- Nama branch: `<type>/<slug-kebab-case>`.
- Jangan pernah commit `.env`, kredensial, atau key.
- Jangan `git push --force`.
- <Konvensi kode lain yang tidak ditangani linter.>

## Alur kerja

| Situasi | Command |
|---|---|
| Fitur atau perubahan besar | `/pilot <deskripsi>` lalu `/pr` |
| Perubahan biasa | `/pr <deskripsi>` |
| Hanya commit lokal | `/commit` |
| Perubahan kecil, langsung ke main | `/push-main` |

## Jebakan

Hal yang pernah disalahpahami Claude atau anggota tim soal project ini. Satu baris per item, tambahkan saat menemukannya.

- <contoh: field `status` di tabel X bernilai teks, bukan angka>
