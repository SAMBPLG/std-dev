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

- `docs/technical.md` — struktur modul, tabel, endpoint, integrasi, setup MCP (`.mcp.json`). Diupdate oleh `backend-engineer` dan `frontend-engineer`.
- `docs/features/<slug>/` — satu folder per fitur, dibuat oleh `/pilot` dan `/create-scenario-test`:
  - `brd.md` — BRD dan aturan bisnis dengan ID `BR-<MODUL>-<NN>` (unik di seluruh project).
  - `user-story.md` — user story `US-<n>` dan acceptance criteria.
  - `mockup.html` — mockup UI (hanya fitur ber-UI).
  - `task.md` — task BE/FE dan estimasi hari.
  - `scenario-test.md` — skenario test `TS-<nn>` yang dijalankan `qa-reviewer`.

Selain itu jangan buat file `.md` baru di `docs/`. Topik teknis baru (release, MCP, dll.) masuk sebagai section di `technical.md`.

Baca section modul yang relevan sebelum mengubah kode. Jangan baca seluruh file kalau tidak perlu. Aturan bisnis modul: cari `BR-<MODUL>-` di `docs/features/*/brd.md`.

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
| Fitur atau perubahan besar | `/pilot <deskripsi>` → `/create-scenario-test <slug>` → `/pilot-dev <slug>` → `/pr` |
| Perubahan biasa | `/pr <deskripsi>` |
| Hanya commit lokal | `/commit` |
| Perubahan kecil, langsung ke main | `/push-main` |

## Jebakan

Hal yang pernah disalahpahami Claude atau anggota tim soal project ini. Satu baris per item, tambahkan saat menemukannya.

- <contoh: field `status` di tabel X bernilai teks, bukan angka>
