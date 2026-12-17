# VERNUX

> **Use your phone or desktop terminal in plain everyday English — zero AI bloat, 100% offline, and safe by default.**

VERNUX is a free, open-source command assistant for **Android (Termux)**, **Linux**, **WSL**, and **macOS**. Normally, terminals force you to memorize exact syntax like `ifconfig | grep 'inet '`, `tar czf backup.tar.gz folder/`, or `du -sh * | sort -rh | head -10` — where a single typo on a phone keypad breaks everything.

With VERNUX, you simply type what you want in normal words (`what is my ip`, `space`, `make folder myapp`, `compress and share folder`), and VERNUX matches the right safe command, runs or walks you through it, checks safety before making changes, and explains results in clear language. When you want to learn, you can inspect any command with `explain last` or switch into `Learner` mode anytime.

**VERNUX is GPL v3 licensed. It is free forever — no subscriptions, no API keys, no 2 GB AI downloads.**

---

## Everyday Terminal vs VERNUX

| What you want to do | Normal terminal command | What you type in VERNUX |
|---|---|---|
| Open your `llamdrop` folder | `cd ~/llamdrop` | `open llamdrop` |
| Go back to previous folder | `cd -` | `go back` |
| See files inside this folder | `ls -la` | `files` |
| Check free storage space | `df -h ~` | `space` |
| Check free RAM memory | `free -h` | `ram` |
| Find your local IP address | `ifconfig \| grep 'inet '` | `what is my ip` |
| Copy a folder to Downloads | `cp -r myapp /sdcard/Download/` | `save myapp folder to phone` |
| Check Android phone model | `getprop ro.product.model` | `phone model` |
| Set up Python / GitHub / Web server | Multi-command setup | `push project to github` |

---

## Quick Links

| Page | What's inside |
|---|---|
| 📦 [[Installation]] | One-line installer, `git clone`, permanent shell mode, and uninstall |
| 🚀 [[Getting Started]] | First-run setup, 3 skill modes (`Noob` / `Learner` / `Pro`), and learning commands |
| 📚 [[Patterns and Library]] | `2,499` built-in tasks, `747+` offline command explanations, and Android Reality Bridge |
| 🛠️ [[Guided Recipes]] | All `10` multi-step setups + how to build your own recipe |
| 🔧 [[How It Works]] | Plain-English overview + technical architecture, matcher indexing, and safety shield |
| 📱 [[Device Compatibility]] | Android OEM fixes (Xiaomi, OPPO, Vivo, Samsung) + Linux/macOS support |
| ❓ [[FAQ and Troubleshooting]] | Quick answers for beginners and developers |
| 🗺️ [[Roadmap]] | Version history through `v0.9.2` and `v1.0.0` plans |
| 🤝 [[Contributing]] | How to add phrases, recipes, device notes, or code |

---

## Who VERNUX Is Built For

- **Beginners & non-developers** who want to use Termux or Linux without memorizing cryptic flags
- **Phone-first users** typing on small Android keyboards where long commands and dashes are painful
- **Students & learners** who want to understand what commands actually do (`explain last` / `Learner` mode)
- **Developers** who want normal shell commands (`git diff`, `ls -la`, `nano`, pipes) and fast plain-English shortcuts side by side

---

## Current Release: `v0.9.2`

**`v0.9.2`** expands VERNUX from `175` to **`2,499` Termux-safe built-in tasks**, optimizes matching latency to ~`17ms`/query on mobile, hardens all `10` multi-step recipes, and adds safeguards so updates never overwrite or downgrade local data. See [[Roadmap]] and [CHANGELOG.md](https://github.com/DeVenLucaz/Vernux/blob/main/CHANGELOG.md) (or plain-English [Changelog_plain.md](https://github.com/DeVenLucaz/Vernux/blob/main/Changelog_plain.md)) for full details.
