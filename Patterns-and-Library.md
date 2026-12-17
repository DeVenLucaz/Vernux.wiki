# Patterns and Offline Library

VERNUX pairs **two complementary pure-data engines** so everyday commands run fast while command documentation stays completely offline.

---

## 1. Runnable Patterns (`2,499` Built-In Tasks)

Stored in `data/patterns.json`, VERNUX includes:
- **`186` Core Hand-Crafted Patterns (`source_credit: "vernux"`):** Tuned specifically for phone keyboards and Termux workflows (files, navigation, Android/Termux:API hardware controls, Git, Python/Node, networking, archives). Core patterns always keep top priority in matching.
- **`2,313` Termux-Filtered `tldr-pages` Patterns (`source_credit: "tldr"`):** Clean, single-task patterns across `574` Termux-relevant CLI utilities (`tar`, `7z`, `rg`, `fd`, `bat`, `jq`, `rsync`, `curl`, `nmap`, `tmux`, `sqlite3`, `ffmpeg`, `openssl`, `git`, `gh`, `cargo`, `go`, `pip`, `npm`, and more).

Every single pattern in `data/patterns.json` has:
- Plain-English `description_noob`, educational `description_learner`, and concise `description_pro`
- Typed `{placeholder}` slots (`{filename}`, `{folder}`, `{source}`, `{destination}`, `{archive}`, `{query}`, `{url}`, `{host}`, `{port}`, `{branch}`, etc.)
- Accurate Termux `requires` package checks (offering to install missing tools cleanly before running)
- Context-aware `safety` classification (`green`, `yellow`, `red`, never `skull`)
- **Zero trigger collisions** across all `2,499` patterns

### Sample Everyday & Android Commands

| What you say | What VERNUX runs |
|---|---|
| `phone model` | `getprop ro.product.model` |
| `android version` | `getprop ro.build.version.release` |
| `battery` | `termux-battery-status` |
| `termux toast hello` | `termux-toast "hello"` |
| `turn on flashlight` / `turn off flashlight` | `termux-torch on` / `termux-torch off` |
| `wifi info` | `termux-wifi-connectioninfo` |
| `copy to clipboard` / `paste from clipboard` | `termux-clipboard-set` / `termux-clipboard-get` |
| `count files` | `ls -1 \| wc -l` |
| `format json` | `python3 -m json.tool {filename}` |
| `extract 7z archive backup.7z` | `7z x backup.7z` |
| `find files by extension` | `find {folder} -name '{ext}'` |
| `git log show overview which file changed` | `git log --stat` |

---

## 2. Offline Command Library (`747+` Commands)

Stored in `data/library.json` (built during install via `tools/build_library_tldr.py` from CC0 `tldr-pages` + curated `COMMAND_DICT` in `modules/explainer.py`), the offline library powers:

```bash
explain grep
explain rg
explain search archive
library
library categories
library category network
library search compress
library related tar
```

Because `library.json` is separate from `patterns.json`, searching `747+` commands adds **0 ms** overhead to normal pattern matching.

---

## 3. Reality Bridge (Android & Termux Gotchas)

VERNUX also checks `modules/reality_bridge.py` and `data/universal/reality_bridge/*.json` for common device and Git pitfalls. Asking plain questions like:
- `permission denied sdcard`
- `termux stops when screen turns off`
- `git push rejected`

immediately surfaces step-by-step device-specific guidance (including Xiaomi MIUI, OPPO ColorOS, Samsung OneUI, and Vivo battery/storage tips) before guessing a command.
