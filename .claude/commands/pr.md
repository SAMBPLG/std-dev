---
description: Buat branch feat/fix/hotfix/docs/chore, commit, push, lalu buka PR dengan deskripsi singkat
argument-hint: [deskripsi singkat tugas, misal "validasi tanggal jatuh tempo"]
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git add:*), Bash(git commit:*), Bash(git log:*), Bash(git branch:*), Bash(git switch:*), Bash(git checkout:*), Bash(git push:*), Bash(git fetch:*), Bash(git symbolic-ref:*), Bash(echo:*), Bash(gh pr create:*), Bash(gh pr view:*), Read, Edit
---

## Konteks

- Branch saat ini: !`git branch --show-current`
- Status: !`git status --short`
- Diff: !`git diff HEAD --stat`
- Default branch: !`git symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || echo "origin/main"`

## Tugas

Deskripsi dari user: $ARGUMENTS

### 1. Tentukan branch
- Kalau branch saat ini sudah berprefix `feat/`, `fix/`, `hotfix/`, `docs/`, atau `chore/`, pakai branch itu.
- Kalau masih di `main`/`master`, buat branch baru: `<type>/<slug>`.
  - type dipilih dari isi perubahan:
    - `feat` → fitur baru
    - `fix` → perbaikan bug biasa
    - `hotfix` → perbaikan mendesak untuk production
    - `docs` → hanya dokumentasi
    - `chore` → config, dependency, tooling
  - slug: kebab-case, huruf kecil, maks 5 kata, misal `feat/validasi-tanggal-jatuh-tempo`.

### 2. Cek dokumentasi
- Perubahan aturan bisnis fitur → cek `docs/features/<slug>/brd.md`, update aturan terkait (pakai ID `BR-...`).
- Perubahan struktur/teknis (tabel, service, endpoint, integrasi) → cek `docs/technical.md`.
- Tidak perlu update kalau tidak ada yang berubah. Jangan menambah teks yang tidak perlu.

### 3. Commit & push
- Jangan commit file rahasia (`.env`, kredensial).
- Pesan commit conventional commit dalam Bahasa Indonesia, sama dengan type branch.
- Tanpa baris `Co-Authored-By` dan tanpa atribusi Claude, baik di commit maupun deskripsi PR.
- `git push -u origin <branch>`. Jangan pernah `--force`.

### 4. Buat PR
Pakai `gh pr create` ke default branch. Judul = ringkasan commit utama.
Deskripsi harus singkat, formatnya persis:

```
## Ringkasan
<1–3 kalimat: PR ini mengubah apa dan kenapa>

## Perubahan
- <maks 5 poin>

**Aturan bisnis terkait:** <BR-... atau "-">
**Cara test:** <1 baris>
```

Tampilkan link PR di akhir.
