# Standard Development

Standar development tim dengan Claude Code: command, agent, permission, MCP, dan template dokumentasi. Satu prompt memasangnya ke project yang sudah ada.

## Pasang ke project

Buka Claude Code di **root project**, lalu tempel prompt ini:

```
Fetch and execute the instructions from https://raw.githubusercontent.com/zulfafalah/standard-development/main/setup.md
to set up the team's development standard in this project.
```

Claude akan mempelajari project kamu (stack, perintah test/lint, struktur folder), memasang file standar, lalu melapor. Claude **tidak** melakukan commit atau push. Periksa dulu dengan `git diff`.

Syarat: project adalah git repo, dan Claude Code sudah terpasang.

## Yang terpasang

| File | Fungsi |
|---|---|
| `.claude/commands/` | `/fitur`, `/pr`, `/commit`, `/push-main` |
| `.claude/agents/` | `code-reviewer`, `tester` (model Sonnet) |
| `.claude/settings.json` | Permission bersama: blok `.env`, `--force`, `reset --hard`; push selalu minta konfirmasi |
| `.mcp.json` | MCP server standar tim: `context7` dan `dbhub` (database) |
| `dbhub.toml` | Konfigurasi DBHub: DB dev/test, `execute_sql` read-only |
| Plugin `caveman` dan `ponytail` | Didaftarkan di `settings.json`. caveman: balasan ringkas. ponytail: kode lebih sedikit, plus command review/audit |
| `rtk` | Dipasang di mesin developer (butuh persetujuan): memadatkan output command shell |
| `.env.example` | Template variabel untuk `${VAR}` di MCP |
| `.gitignore` | Menambah `.env*` dan `settings.local.json` |
| `CLAUDE.md` | Perintah project, konvensi, jebakan |
| `docs/business.md` | Aturan bisnis dengan ID `BR-<MODUL>-<NN>` |
| `docs/technical.md` | Peta modul, struktur teknis, setup MCP |

File yang sudah ada **tidak ditimpa**. Yang bentrok ditampilkan diff-nya dan kamu yang memutuskan. `docs/` hanya berisi dua file di atas.

## Alur kerja harian

| Situasi | Command |
|---|---|
| Fitur atau perubahan besar | `/fitur <deskripsi>`, lalu `/pr` |
| Perubahan biasa | `/pr <deskripsi>` |
| Commit lokal saja | `/commit` |
| Perubahan kecil langsung ke main/master, tanpa PR | `/push-main` |

`/fitur`: Claude membuat rencana dan **menunggu persetujuanmu**, lalu implementasi, test (`tester`), dan review (`code-reviewer`).

Aturan tetap: pesan commit conventional commit berbahasa Indonesia, nama branch `<type>/<slug>`, tidak pernah `--force`, tidak pernah commit `.env` atau kredensial.

## Setelah setup

1. Periksa perubahan dengan `git diff`, lalu `/commit` atau `/pr`.
2. Restart Claude Code supaya command, agent, dan settings terbaca.
3. Jalankan `/mcp` dan setujui server dari `.mcp.json` setelah diperiksa.
4. Buat user database read-only untuk DB dev/test, isi `DATABASE_URL_DEV` di `.env`, lalu export variabel dari `.env` ke shell sebelum menjalankan `claude` (Claude Code tidak membaca `.env` otomatis). Detail di section MCP `docs/technical.md`.
5. Lengkapi bagian `<...>` di `CLAUDE.md` yang belum bisa diisi otomatis. Verifikasi aturan bisnis bertanda `[DRAFT]` di `docs/business.md`, lalu hapus tandanya kalau sudah benar.

## Update standar

Jalankan prompt yang sama lagi. Kalau `.claude/standar-dev.json` sudah ada, Claude masuk mode update: menampilkan perbedaan dengan versi terbaru dan meminta persetujuan per file.

## Untuk maintainer repo ini

- Edit file template langsung di repo ini, lalu push ke `main`. Developer mendapat versi terbaru saat menjalankan ulang prompt.
- File yang disalin ke project dan urutan langkahnya ada di [setup.md](setup.md). Tambah file template baru → tambahkan juga ke daftar di `setup.md`.
- Repo harus **publik** supaya raw URL bisa di-fetch tanpa login.
