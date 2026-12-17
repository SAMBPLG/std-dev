---
description: Commit perubahan saat ini dengan pesan conventional commit
argument-hint: [catatan opsional untuk pesan commit]
allowed-tools: Bash(git status:*), Bash(git diff:*), Bash(git add:*), Bash(git commit:*), Bash(git log:*), Bash(git branch:*)
---

## Konteks

- Branch: !`git branch --show-current`
- Status: !`git status --short`
- Diff: !`git diff HEAD --stat`
- 5 commit terakhir: !`git log --oneline -5`

## Tugas

Commit perubahan yang ada. Jangan push.

1. Baca diff lengkap (`git diff HEAD`) supaya paham isinya.
2. Jangan ikut commit file rahasia (`.env`, kredensial, key). Kalau ada, berhenti dan beri tahu user.
3. Kalau perubahannya berisi beberapa hal yang tidak berhubungan, usulkan untuk dipecah jadi beberapa commit dan tunggu jawaban user.
4. Tulis pesan commit format conventional commit dalam Bahasa Indonesia:
   - `<type>: <ringkasan singkat, maks 72 karakter>`
   - type: `feat`, `fix`, `hotfix`, `docs`, `chore`, `refactor`, `test`
   - Body opsional (1–3 baris), hanya kalau "kenapa"-nya tidak jelas dari ringkasan.
   - Sebut ID aturan bisnis kalau ada, misalnya `(BR-<MODUL>-01)`.
   - Tanpa baris `Co-Authored-By` dan tanpa atribusi Claude.
5. Catatan dari user (kalau ada): $ARGUMENTS
6. `git add` file yang relevan, lalu commit. Tampilkan hasil `git log --oneline -1`.
