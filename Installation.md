# Installation

VERNUX runs on **Android (Termux)** as well as **Linux (`apt`, `dnf`, `pacman`, `apk`)**, **`proot-distro`**, **WSL**, and **macOS (`brew`)**. It uses Python 3.8+ standard library only — **zero external `pip` packages**.

---

## Prerequisites

- **Android:** Install [Termux from F-Droid](https://f-droid.org/en/packages/com.termux/) (avoid the outdated Google Play Store build).
- **Python:** `3.8+` (`install.sh` installs `python3` and `git` automatically if missing).
- **Storage:** ~`10 MB` free for VERNUX and its offline command library (`~20–30 MB` headroom recommended).
- **Internet:** Required only during installation and `vernux update`. Everything works **100% offline** afterward.

---

## Option 1 — One-Line Installer (Recommended)

```bash
curl -fsSL https://raw.githubusercontent.com/DeVenLucaz/Vernux/main/install.sh | bash
```

What `install.sh` does automatically:
1. Detects Termux vs Linux/WSL/macOS and your host package manager (`pkg`, `apt-get`, `dnf`, `pacman`, `apk`, or `brew`).
2. Installs `python3` and `git` if not already installed.
3. Clones or updates VERNUX in `~/vernux/`.
4. Verifies `data/patterns.json` (`2,499` tasks) and `data/pkg_cache.json` cleanly via `tools/build_db.py`.
5. Builds the offline command library (`747+` commands from `tldr-pages`) in `data/library.json`.
6. Profiles your device (RAM, CPU, brand quirks, storage access).
7. Installs the `vernux` launcher into `$PREFIX/bin/vernux` (Termux) or `~/.local/bin/vernux` (Linux/macOS).
8. Optionally enables permanent shell launch (`vernux shell enable`).

---

## Option 2 — Direct `git clone`

```bash
git clone https://github.com/DeVenLucaz/Vernux.git ~/vernux && bash ~/vernux/install.sh
```

---

## Option 3 — Release Archive (`v0.9.2`)

Download from [GitHub Releases (`v0.9.2`)](https://github.com/DeVenLucaz/Vernux/releases/tag/v0.9.2), extract to `~/vernux`, and run:

```bash
bash ~/vernux/install.sh
```

---

## Launching & Permanent Shell Mode

Start VERNUX anytime from anywhere:

```bash
vernux
```

To make Termux or your Linux shell open straight into VERNUX automatically (type `exit` inside VERNUX to drop back to raw Zsh/Bash anytime):

```bash
vernux shell enable
# Turn off anytime:
vernux shell disable
```

---

## Updating & Uninstalling

### Update VERNUX
```bash
vernux update
```

### Uninstall Completely
Removes `~/.vernux`, `~/vernux`, the `vernux` launcher, and shell startup hooks:

```bash
python3 ~/vernux/vernux.py shell disable 2>/dev/null; rm -rf ~/.vernux ~/vernux "${PREFIX:-/usr}/bin/vernux" ~/.local/bin/vernux
```
