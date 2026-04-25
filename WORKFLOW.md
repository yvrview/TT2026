# TT2026 — Edit / Deploy Workflow

## The setup (already done)
- SSH key authorized in cPanel (`tt2026_cowork`)
- Server directory: `/home/sprysite7484/public_html/TT2026/` (already a git clone of the repo)
- GitHub repo: https://github.com/yvrview/TT2026
- Local folder: `C:\Users\frenc\Dropbox\_sites\MortgageStream\TT2026`
- SSH credentials saved at: `C:\Users\frenc\AppData\Roaming\Claude\local-agent-mode-sessions\...\outputs\tt2026-keys\`

## SSH connection
```
ssh -i $HOME\.ssh\tt2026_id_ed25519 sprysite7484@s2921.can1.stableserver.net
```
Or, if the optional `~/.ssh/config` entry is in place, just: `ssh tt2026`

## Daily edit cycle

1. **Cowork edits files** in this folder. (Just prose: "Laurie, change the headline to X.")
2. **Laurie commits & pushes:**
   ```powershell
   cd C:\Users\frenc\Dropbox\_sites\MortgageStream\TT2026
   git add -A
   git commit -m "describe the change"
   git push
   ```
3. **Deploy to server** — either Cowork does this (over the cPanel terminal) or Laurie runs:
   ```bash
   ssh tt2026 'cd ~/public_html/TT2026 && git pull'
   ```
   Live in seconds.

## Rollback
On the server: `ssh tt2026 'cd ~/public_html/TT2026 && git log --oneline -5'` to see recent commits, then `git reset --hard <sha>` to roll back. Push the same SHA back to GitHub afterwards to keep them in sync.

## Why `.git` is marked Dropbox-ignored
Dropbox sync conflicts with git's atomic file operations. With `.git` ignored, the working tree still syncs (for backup / multi-machine access), but git's internals stay local to this machine.

## Important — preserve existing site
There is an existing WordPress install at `~/public_html/`. **TT2026 lives in a subfolder** and does not touch it.
Live URL pattern: `https://<your-domain>/TT2026/` (or whatever you map to that folder).
