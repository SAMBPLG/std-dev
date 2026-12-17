---
description: Update dokumentasi, commit, lalu push langsung ke main/master (hanya untuk perubahan kecil)
argument-hint: [catatan opsional untuk pesan commit]
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git add:*), Bash(git commit:*), Bash(git log:*), Bash(git branch:*), Bash(git pull:*), Bash(git push:*), Bash(git fetch:*), Read, Edit
---

## Konteks

- Branch saat ini: !`git branch --show-current`
- Status: !`git status --short`
- Diff: !`git diff HEAD --stat`

## Tugas

Catatan dari user: $ARGUMENTS

### 1. Cek syarat (berhenti kalau ada yang gagal)
- Branch saat ini harus `main` atau `master`. Kalau bukan, berhenti dan sarankan `/pr`.
- Kalau perubahannya besar (fitur baru, migrasi DB, ubah aturan bisnis penting), berhenti dan sarankan `/pr`.

### 2. Update dokumentasi
- Perubahan aturan bisnis fitur → update `docs/features/<slug>/brd.md` (pakai ID `BR-...`).
- Perubahan struktur/teknis → update `docs/technical.md`.
- Kalau selama task ini ada hal yang Claude salah paham soal project, tambahkan 1 baris di bagian jebakan di `CLAUDE.md`.
- Tidak ada yang berubah → jangan sentuh dokumen.

### 3. Commit
- Jangan commit file rahasia (`.env`, kredensial).
- Pesan conventional commit dalam Bahasa Indonesia: `<type>: <ringkasan>`.
- Tanpa baris `Co-Authored-By` dan tanpa atribusi Claude.

### 4. Sinkronkan dan verifikasi (setelah commit, working tree sudah bersih)
- Jalankan `git pull --rebase`. Kalau ada konflik, berhenti dan beri tahu user.
- Jalankan test dan lint sesuai perintah di `CLAUDE.md`, setelah rebase supaya hasilnya valid terhadap kode terbaru. Kalau gagal, berhenti. Commit lokal tetap ada, belum di-push.

### 5. Push
- Jangan minta konfirmasi ulang: memanggil `/push-main` sudah dianggap persetujuan untuk push.
- Push langsung, lalu tampilkan ringkasan: file yang berubah, dokumen yang di-update, pesan commit.
- `git push origin <main|master>`. Jangan pernah `--force`.
