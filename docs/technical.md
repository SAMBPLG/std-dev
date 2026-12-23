# Dokumentasi Teknis

Satu section per modul. Update kalau struktur, tabel, endpoint, halaman, service, atau integrasi berubah. Jangan catat detail yang sudah jelas dari kode.

Ditulis oleh: `backend-engineer` dan `frontend-engineer` (di `/pilot-dev`), masing-masing hanya section modul yang diubahnya. Dibaca oleh: semua agent di `.claude/agents/`, `/pr`.

## Peta modul

Relasi antar modul. Reviewer memakai bagian ini untuk menilai dampak lintas modul.

| Modul | Bergantung pada | Dipakai oleh |
|---|---|---|
| <modul-a> | <modul-b> | <modul-c> |

## Modul: <Nama Modul>

- **Lokasi kode:** `<path/>`
- **Tabel/model utama:** <nama tabel dan kolom penting>
- **Service/fungsi utama:** <nama dan tanggung jawab 1 baris>
- **Endpoint:** <`METHOD /path` — fungsi — aturan BR-... yang diterapkan>
- **Halaman/komponen UI:** <route/path — fungsi>
- **Integrasi eksternal:** <API/queue/layanan lain, atau "-">
- **Cara test:** <perintah atau path test khusus modul>
- **Fitur terkait:** <`F-..` di `docs/brd.md`, atau "-">
- **Catatan:** <hal teknis yang tidak jelas dari kode>

## MCP

MCP server project didefinisikan di `.mcp.json` (root repo) dan ikut di-commit, jadi seluruh tim memakai konfigurasi yang sama.

### Aturan

- **Jangan tulis secret di `.mcp.json`.** Pakai `${NAMA_VARIABEL}`. Claude Code **tidak membaca file `.env`**, ia hanya mengisi `${VAR}` dari environment shell. Export dulu sebelum menjalankan `claude`, misalnya `set -a; source .env; set +a` atau pakai `direnv`. Template variabel ada di `.env.example`.
- Rule `deny` di `.claude/settings.json` (blok `Read(./.env)` dll.) hanya berlaku untuk tool bawaan Claude. MCP server yang bisa membaca file (misalnya filesystem) tidak ikut terblok. Jangan tambah server seperti itu tanpa membatasi path-nya.
- Koneksi database hanya ke **DB dev/test**, tidak pernah production.
- Hanya tambah server dari sumber terpercaya. Server MCP bisa menjalankan kode di mesin kamu dan membaca data project.
- Jangan pakai `enableAllProjectMcpServers`. Daftarkan server satu per satu di `enabledMcpjsonServers` (`.claude/settings.json`).
- Server pribadi (bukan standar tim) jangan masuk `.mcp.json`. Pakai `claude mcp add --scope user ...` atau `--scope local`.

### Server aktif

| Server | Fungsi | Variabel env |
|---|---|---|
| `context7` | Dokumentasi library terbaru | - |
| `dbhub` | Query dan lihat skema database dev/test | `DATABASE_URL_DEV` |
| `samb-mcp` | Pengetahuan service SAMB (env dev) dan penyimpanan dokumen fitur `/pilot` | - |

### DBHub (database)

- Konfigurasi di `dbhub.toml` (root repo): satu source `dev` dari `${DATABASE_URL_DEV}`, tool `execute_sql` dengan `readonly = true`, dan `search_objects`. Versi paket dikunci di `.mcp.json` (`@bytebase/dbhub@2.2.0`), naikkan versinya dengan sengaja.
- `readonly = true` hanya guardrail. Selalu pakai **user database read-only** ke **DB dev/test**, tidak pernah production.
- `DATABASE_URL_DEV` wajib ter-set di environment. Kalau belum, DBHub menolak start (terlihat di `/mcp`).
- Dialek lain (mysql, mariadb, sqlserver, sqlite) cukup ganti format DSN-nya.
- Project tanpa database: hapus `dbhub` dari `.mcp.json`, `enabledMcpjsonServers`, dan `permissions.allow`, serta hapus `dbhub.toml`.

### Gateway (dokumen fitur)

- Server HTTP `samb-mcp` (`https://gateway-dev.samb.co.id/mcp`), API key lewat header `x-api-key` dari env `SAMB_MCP_API_KEY`, bukan ditulis di `.mcp.json`. Saat setup, Claude menanyakan key di chat lalu menyimpannya di `env.SAMB_MCP_API_KEY` pada `.claude/settings.local.json` (di `.gitignore`, tidak di-commit). Alternatif manual: `export SAMB_MCP_API_KEY=...` di shell.
- `/pilot` dan `/create-scenario-test` menyimpan dokumen fitur (hanya section F-<nn>) lewat `save_work`: `business-analyst` (brd, user-story), `ui-ux-designer` (mockup), `product-manager` (task), skill `scenario-test` (scenario-test). Persetujuan user mengubah status item jadi `disetujui`.
- `/pilot-dev` membaca dokumen itu lewat `read_work`; `backend-engineer`, `frontend-engineer`, dan `qa-reviewer` ikut membaca. File `docs/*.md` lokal tetap ditulis dan jadi cadangan kalau MCP gagal.
- ID gateway (`F-xxxx`) berbeda dari ID lokal (`F-<nn>`). Pemetaannya ada di baris `Gateway: F-xxxx` di section fitur `docs/brd.md`.
- Tool diizinkan di `permissions.allow`: `save_work`, `read_work`, `list_work`. Agent yang memakainya mencantumkan tool itu di `tools:`.

### Menambah server

Stdio (jalan lokal):
```json
"nama-server": {
  "type": "stdio",
  "command": "npx",
  "args": ["-y", "<paket-mcp>"],
  "env": { "API_KEY": "${API_KEY}" }
}
```

HTTP (remote):
```json
"nama-server": {
  "type": "http",
  "url": "https://<host>/mcp",
  "headers": { "Authorization": "Bearer ${API_TOKEN}" }
}
```

Lalu:
1. Tambah variabel baru ke `.env.example` (tanpa nilai asli).
2. Tambah nama server ke `enabledMcpjsonServers` di `.claude/settings.json`.
3. Tambah izin tool di `permissions.allow` bila perlu, formatnya `mcp__<server>` atau `mcp__<server>__<tool>`.
4. Update tabel "Server aktif" di atas.

Alternatif lewat CLI: `claude mcp add --scope project <nama> -- <perintah>`.

### Cek

- `/mcp` di Claude Code untuk melihat status dan login server.
- Saat pertama membuka project, Claude Code meminta persetujuan memakai server dari `.mcp.json`. Setujui hanya kalau sudah diperiksa.

## Alat tambahan

| Alat | Cakupan | Keterangan |
|---|---|---|
| caveman (`JuliusBrussee/caveman`) | Plugin, project | Balasan Claude diringkas. Berlaku untuk semua balasan di project ini |
| ponytail (`DietrichGebert/ponytail`) | Plugin, project | Claude menulis kode lebih sedikit. Menambah `/ponytail-review`, `/ponytail-audit` |
| rtk (`rtk-ai/rtk`) | Mesin developer | Binary + hook global (`rtk init -g`). Cek dengan `rtk gain` |

- Plugin didaftarkan di `.claude/settings.json` (`extraKnownMarketplaces` dan `enabledPlugins`). Developer yang tidak mau memakainya cukup menonaktifkannya di `settings.local.json`.
- rtk menulis ulang command shell (misalnya `git status` jadi `rtk git status`). Kalau aturan permission di `settings.json` tidak cocok dengan command hasil tulis ulang, Claude Code bisa meminta konfirmasi lagi. Kalau ini terjadi, sesuaikan aturannya.
- Nama paket `rtk` ada dua di dunia open source. Pastikan `rtk gain` menampilkan dashboard penghematan, bukan error.
