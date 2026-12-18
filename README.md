# Standard Development

Standar development tim dengan Claude Code: command, agent, permission, MCP, dan template dokumentasi. Satu prompt yang sama untuk pasang dan update.

## Pasang atau update

Buka Claude Code di **root project**, lalu tempel prompt ini (sama untuk project baru maupun yang sudah pernah di-setup):

```
Fetch and execute the instructions from https://raw.githubusercontent.com/SAMBPLG/std-dev/main/setup.md
to set up or update the team's development standard in this project.
```

Claude membaca `setup.md` lalu menentukan sendiri mode-nya: **install** kalau project belum pernah di-setup, **update** kalau `.claude/standar-dev.json` sudah ada.

Mode install: Claude akan mempelajari project kamu (stack, perintah test/lint, struktur folder), memasang file standar, lalu melapor. Claude **tidak** melakukan commit atau push. Periksa dulu dengan `git diff`.

Syarat: Claude Code sudah terpasang. Git repo tidak wajib.

**Claude Desktop (tab Code) dengan folder kosong**: bisa. Tab Code menjalankan Claude Code, jadi command, agent, skill, dan MCP bekerja sama. Pilih folder project kosong dan tempel prompt yang sama. Tanpa `git init`. Karena belum ada kode, `CLAUDE.md` dan `docs/` dibiarkan berisi placeholder. Jalankan prompt yang sama lagi setelah ada kode supaya terisi. `/commit`, `/pr`, dan `/push-main` baru bisa dipakai setelah kamu menjalankan `git init`.

**Chat claude.ai**: tempel prompt yang sama. Karena chat tidak punya akses ke repo, Claude akan menanyakan isi manifest (`package.json` dll.), perintah test/lint, dan database, lalu memberi `std-dev.zip` untuk diekstrak di root project. Setelah itu jalankan prompt yang sama di Claude Code lokal supaya `CLAUDE.md` dan `docs/` diisi dari kode. Aktifkan web search/fetch di chat supaya file template bisa diambil.

## Yang terpasang

| File | Fungsi |
|---|---|
| `.claude/commands/` | `/pilot`, `/create-scenario-test`, `/pilot-dev`, `/pr`, `/commit`, `/push-main`, `/test` |
| `.claude/agents/` | `business-analyst`, `product-manager`, `ui-ux-designer`, `frontend-engineer`, `backend-engineer`, `qa-reviewer` (model Sonnet; `business-analyst` Opus) |
| `.claude/skills/` | Skill per agent: `analisis-bisnis` + `grill-me` (BA), `perencanaan-produk`, `desain-ui-ux`, `frontend`, `backend`, `scenario-test`, `qa-review` + `webapp-testing` (QA, Playwright; dari [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills), Apache-2.0) |
| `.claude/settings.json` | Permission bersama: blok `.env`, `--force`, `reset --hard`; push selalu minta konfirmasi |
| `.mcp.json` | MCP server standar tim: `context7` dan `dbhub` (database) |
| `dbhub.toml` | Konfigurasi DBHub: DB dev/test, `execute_sql` read-only |
| Plugin `caveman`, `ponytail`, `antislop` | Didaftarkan di `settings.json`. caveman: balasan ringkas. ponytail: kode lebih sedikit, plus command review/audit. antislop: aturan anti "AI slop" untuk UI, dipakai `frontend-engineer` |
| `rtk` | Dipasang di mesin developer (butuh persetujuan): memadatkan output command shell |
| Playwright + Chromium | Dipasang di mesin developer (butuh persetujuan, hanya project ber-UI web): test UI di browser oleh `qa-reviewer` |
| `.env.example` | Template variabel untuk `${VAR}` di MCP |
| `.gitignore` | Menambah `.env*` dan `settings.local.json` |
| `CLAUDE.md` | Perintah project, konvensi, jebakan |
| `docs/technical.md` | Peta modul, struktur teknis, endpoint, setup MCP. Diupdate BE/FE saat `/pilot-dev` |
| `docs/brd.md`, `user-story.md`, `mockup.html`, `task.md`, `scenario-test.md` | Dibuat oleh `/pilot` saat fitur pertama. Satu file untuk semua fitur, satu section `F-<nn>` per fitur |

File yang sudah ada **tidak ditimpa**. Yang bentrok ditampilkan diff-nya dan kamu yang memutuskan. 

## Alur kerja harian

| Situasi | Command |
|---|---|
| Fitur atau perubahan besar | `/pilot <deskripsi>` → `/create-scenario-test F-<nn>` → `/pilot-dev F-<nn>` → `/pr` |
| Perubahan biasa | `/pr <deskripsi>` |
| Commit lokal saja | `/commit` |
| Perubahan kecil langsung ke main/master, tanpa PR | `/push-main` |
| Jalankan test dan buat laporan tes (`test-report-<fitur>.md`) | `/test <fitur>` |

## Workflow fitur

```
/pilot                  BA → [validasi kamu] → UI/UX → PM → [validasi kamu] → (scenario test?) → stop
/create-scenario-test   scenario-test.md
/pilot-dev              BE → FE → QA (pakai scenario-test.md) → ringkasan
```

Dokumen fitur ada di `docs/`, satu file per jenis, satu section `F-<nn>` per fitur. Dengan begitu BA, UI/UX, PM, dan QA selalu melihat fitur yang sudah ada: aturan yang bentrok, layar yang bisa dipakai ulang, task yang saling bergantung, dan skenario regresi.

Revisi fitur: `/pilot F-<nn>`.

| Tahap | Agent / command | Tugas | Output |
|---|---|---|---|
| 1 | `business-analyst` | Cek fitur yang sudah ada, tanya kamu satu per satu sampai jelas, lalu tulis BRD dan user story | Section fitur di `brd.md` (aturan `BR-...`, dampak ke fitur lain) dan `user-story.md` (US + AC) |
| ✓ | **Kamu** | Validasi BRD dan user story. Minta revisi atau setujui | Status `DISETUJUI` |
| 2 | `ui-ux-designer` | Hanya fitur ber-UI: mockup memakai komponen, gaya, dan layar fitur yang sudah ada | Section fitur di `mockup.html` (buka di browser) |
| 3 | `product-manager` | Pecah jadi task BE/FE berurutan, dengan estimasi | `task.md` (estimasi hari kerja per task dan total) |
| ✓ | **Kamu** | Validasi task dan estimasi. `/pilot` berhenti di sini | Status `DISETUJUI` |
| 4 | `/create-scenario-test F-<nn>`, atau ditawarkan di akhir `/pilot` / awal `/pilot-dev` | Skenario positif, negatif, edge dari AC dan aturan BR, plus regresi fitur terdampak (skill `scenario-test`) | Section fitur di `scenario-test.md` (`TS-<nn>`) |
| 5 | `backend-engineer` | Task BE: API, service, query, migrasi | Kode + update `technical.md` |
| 6 | `frontend-engineer` | Task FE mengikuti `mockup.html` dan kontrak API | Kode + update `technical.md` |
| 7 | `qa-reviewer` | Jalankan tiap skenario `TS-...` (termasuk regresi), tulis test, review diff | Status per skenario, temuan `[PENTING]`/`[SARAN]` |

Aturan:
- `/pilot-dev` hanya jalan kalau task fitur sudah `DISETUJUI`. Kalau skenario fitur belum ada, kamu ditawari membuatnya dulu.
- Task BE dan FE yang tidak saling bergantung boleh paralel.
- Rencana berubah signifikan di tengah implementasi: berhenti dan tanya kamu.
- Skenario gagal atau temuan `[PENTING]` dikirim balik ke engineer, lalu QA ulang. Maksimal 3 putaran.
- Selesai: lanjut `/commit` atau `/pr`.

Aturan tetap: pesan commit conventional commit berbahasa Indonesia, nama branch `<type>/<slug>`, tidak pernah `--force`, tidak pernah commit `.env` atau kredensial.

## Setelah setup

1. Periksa perubahan dengan `git diff`, lalu `/commit` atau `/pr`.
2. Restart Claude Code supaya command, agent, dan settings terbaca.
3. Jalankan `/mcp` dan setujui server dari `.mcp.json` setelah diperiksa.
4. Buat user database read-only untuk DB dev/test, isi `DATABASE_URL_DEV` di `.env`, lalu export variabel dari `.env` ke shell sebelum menjalankan `claude` (Claude Code tidak membaca `.env` otomatis). Detail di section MCP `docs/technical.md`.
5. Lengkapi bagian `<...>` di `CLAUDE.md` yang belum bisa diisi otomatis.

## Mode update

Dipilih otomatis kalau `.claude/standar-dev.json` sudah ada. Claude menambah file standar baru, menampilkan diff file yang berubah (kamu pilih: versi template / punya project / gabung), menawarkan hapus file lama yang sudah diganti (misalnya `/fitur` → `/pilot`), dan menawarkan alat tambahan yang belum terpasang. `CLAUDE.md` dan `docs/` milik project tidak ditulis ulang. Tidak ada commit atau push.

## Untuk maintainer repo ini

- Edit file template langsung di repo ini, lalu push ke `main`. Developer mendapat versi terbaru saat menjalankan ulang prompt.
- File yang disalin ke project dan urutan langkahnya ada di [setup.md](setup.md). Tambah file template baru → tambahkan URL lengkapnya ke daftar di `setup.md` (chat claude.ai hanya bisa fetch URL yang tertulis utuh). Rename atau hapus file template → tambahkan ke tabel "File lama yang sudah diganti" di `setup.md` supaya project lama membersihkannya saat update.
- Repo harus **publik** supaya raw URL bisa di-fetch tanpa login.
