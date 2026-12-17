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
- **Fitur terkait:** <`docs/features/<slug>/`, atau "-">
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

### DBHub (database)

- Konfigurasi di `dbhub.toml` (root repo): satu source `dev` dari `${DATABASE_URL_DEV}`, tool `execute_sql` dengan `readonly = true`, dan `search_objects`. Versi paket dikunci di `.mcp.json` (`@bytebase/dbhub@2.2.0`), naikkan versinya dengan sengaja.
- `readonly = true` hanya guardrail. Selalu pakai **user database read-only** ke **DB dev/test**, tidak pernah production.
- `DATABASE_URL_DEV` wajib ter-set di environment. Kalau belum, DBHub menolak start (terlihat di `/mcp`).
- Dialek lain (mysql, mariadb, sqlserver, sqlite) cukup ganti format DSN-nya.
- Project tanpa database: hapus `dbhub` dari `.mcp.json`, `enabledMcpjsonServers`, dan `permissions.allow`, serta hapus `dbhub.toml`.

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
