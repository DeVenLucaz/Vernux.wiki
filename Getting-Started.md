# Getting Started

This guide walks through your first launch, choosing your skill level, learning terminal commands naturally, and using native shell shortcuts alongside plain English.

---

## 1. First-Run Setup

The first time you run `vernux`, a short wizard asks which mode fits you best:

| Mode | Badge | Best for | What VERNUX shows |
|---|---|---|---|
| **Noob** | 🟢 | Never used a terminal before | Plain-English descriptions and summarized results; hides raw commands; confirms changes |
| **Learner** | 🟡 | Want to learn Linux while getting work done | Shows the real command and explains every token/flag before running |
| **Pro** | 🔴 | Already comfortable with CLI commands | Runs fast with minimal prompts; warns only on `red` / `skull` danger commands |

Your choice and device profile are saved in `~/.vernux/config.json` and `~/.vernux/device.json`.

### Switching Modes Anytime
- **Inside VERNUX:** type `teach me` / `learn mode` (switches to Learner), `pro mode`, or `simple mode` / `noob mode` (switches back to Noob).
- **From CLI:** `vernux config mode learner` (or `noob` / `pro`).

---

## 2. Everyday Phone-Friendly Commands

In **Noob** mode, harmless read-only checks execute immediately without nagging you for `[y/N]`:

```text
VERNUX 🟢 ~ ❯ files
  📄 4 file(s), 📁 3 folder(s)

VERNUX 🟢 ~ ❯ space
  Storage: 64% used. About 24.5GB free.

VERNUX 🟢 ~ ❯ ram
  RAM: 3.9GB used out of 7.4GB total.

VERNUX 🟢 ~ ❯ what is my ip
  🌐 Your IP address(es): 192.168.0.103
```

### Handy Mobile Features
- **Missing-word prompts:** Type `make folder` without a name and VERNUX asks `Folder name:` instead of failing.
- **`Did you mean?` quick-pick:** When VERNUX isn't sure, it lists numbered matches — just tap `1`, `2`, or `3`.
- **Smart `open`:** `open myfolder` changes into that folder (`cd`); `open notes.txt` opens it in `nano`/`$EDITOR`; `open antigravity` launches `agy` directly.
- **Folder shortcuts:** `go back` (`cd -`), `home` (`cd ~`), `open downloads`, `open camera`, `open phone storage`.

---

## 3. Learning Right Inside Noob Mode

You never stay locked out of learning what happens under the hood:
- **`explain last`** (or `what command ran`): Shows what you typed, the exact shell command VERNUX ran, its exit status, and a piece-by-piece breakdown of every token.
- **`explain <command or phrase>`**: Explains `grep`, `rg`, `tar`, or even plain-English tasks like `explain check open ports`.
- **`what is <tool>` / `how to use <tool>`**: Looks up offline cards instead of accidentally running commands.
- **`teach me`**: Switches immediately to `Learner` mode whenever you want to see every command before it executes.

---

## 4. Native Commands, Themes & Escape Prefixes

VERNUX supports real terminal commands side by side with plain English:
- Run native tools directly (`ls -la`, `git status`, `git diff`, `nano file.txt`, `cd ~/projects`, `export KEY=val`, `unset KEY`).
- Prefix **`!`** (`!ls`) to force raw shell execution, or **`?`** (`?space`) to force VERNUX plain-English matching.
- Switch prompt themes anytime with `theme vernux`, `theme robby`, `theme power`, or `theme minimal` (`theme list` previews all four).
- Type `stats` to see session stats, `recipes` for guided workflows, `doctor` for a 20-point health check, or `exit` to quit (or drop back to Zsh/Bash when permanent shell mode is active).
