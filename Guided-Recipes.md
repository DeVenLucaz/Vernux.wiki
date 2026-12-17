# Guided Recipes

A **recipe** is a stateful, multi-step workflow built into `data/recipes.json` and executed by `modules/recipes.py`. Instead of running one command at a time, you describe an entire goal and VERNUX walks you through each step safely.

---

## All 10 Built-In Recipes

| Trigger phrase | What VERNUX walks you through | Approx. time |
|---|---|---|
| `push project to github` | Git config check, `ssh-keygen` setup (`~/.ssh`), remote linking, commit & push | ~5 min |
| `setup python dev environment` | Python, pip, virtual environment (`--without-pip` Termux Python 3.14 fallback), starter project | ~3 min |
| `download youtube video` | Checks/installs `yt-dlp` + `ffmpeg`, downloads safely to Downloads (`~/Downloads` fallback) | ~5 min |
| `make termux look good` | Installs Zsh, Oh My Zsh, clean theme edits, and aliases | ~5 min |
| `set up local web server` | Detects LAN IP (`ifconfig` / `ip` fallback) and serves current folder interactively (`Ctrl+C` safe) | ~2 min |
| `backup termux to sdcard` | Archives Termux `$PREFIX` + home cleanly to `/sdcard/Download` (or `~/Downloads`) | ~3 min |
| `setup nodejs project` | Creates folder, isolates `npm init -y` & Express install cleanly inside `(cd ...)` | ~4 min |
| `compress and share folder` | Zips selected folder and invokes Android share sheet (`termux-share`) | ~2 min |
| `fix termux storage access` | Diagnoses and repairs Android storage permissions (`termux-setup-storage`) | ~2 min |
| `update everything` | Updates system packages, `pip`, `npm`, and cleans cache safely | ~5 min |

Type `recipes` inside VERNUX (or `vernux recipes` in your terminal) to list all workflows anytime.

---

## How Recipes Behave Safely

1. **Full Plan Preview:** Before running anything, VERNUX displays every step in plain English and lists what inputs it will need.
2. **Pre-Checks & Cross-Device Adaptation:** Missing packages are checked and offered for install automatically, adapting `pkg` to `apt-get`, `dnf`, `pacman`, `apk`, or `brew` outside Termux.
3. **Conditional Branching:** Steps with `conditional: true` inspect outputs (e.g., checking if git user/SSH key already exists) and skip unnecessary setup automatically.
4. **Interactive Foreground Steps:** Steps marked `"interactive": true` (such as `python3 -m http.server`) run via `run_interactive()` with clean `Ctrl+C` (`exit 130`) handling.
5. **Checkpoints on Errors:** If a step fails, VERNUX tells you which steps succeeded, which failed, and lets Learner/Pro users retry or skip cleanly.

---

## Creating Your Own Recipe

Recipes live in `data/recipes.json` under `"recipes"`. See [docs/RECIPES.md](https://github.com/DeVenLucaz/Vernux/blob/main/docs/RECIPES.md) for the complete JSON schema and submission checklist.
