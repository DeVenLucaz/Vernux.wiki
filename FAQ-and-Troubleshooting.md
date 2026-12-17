# FAQ and Troubleshooting

### Does VERNUX use AI or need internet?
**No.** Since `v0.9.0`, VERNUX runs on a **100% offline pure-data engine** — no LLM downloads, no API keys, and no cloud calls. Internet is only needed for initial installation, `vernux update`, or tasks that inherently use the internet (like installing packages or cloning GitHub repos).

---

### How do I learn Linux commands instead of just hiding them?
- In **Noob** mode, type `explain last` right after any task to see the exact command VERNUX ran and what each token means.
- Type `explain <command or phrase>` (e.g. `explain tar` or `explain check open ports`) anytime.
- Say `teach me` or `learn mode` to switch to **Learner** mode, which shows every command and its pieces before running. Say `simple mode` to go back.

---

### How do I run a regular shell command without VERNUX matching?
Common commands (`ls -la`, `cd`, `git status`, `git diff`, `nano file.txt`) automatically pass straight through to the native shell. To force raw shell execution for anything, prefix it with **`!`** (for example, `!ls`). To force plain-English VERNUX matching, prefix with **`?`** (for example, `?space`).

---

### Why did `open antigravity` or a command fail when another binary existed in `PATH`?
VERNUX's executable resolver (`modules/shell_router.py`) inspects ELF `PT_INTERP` headers and `#!` shebang lines and automatically skips broken/shadowed shims in `PATH` (such as glibc wrappers incompatible with Android Termux) to launch the working binary instead.

---

### Why does a task ask to install a package first?
Patterns in `data/patterns.json` carry a `requires` list (for example `p7zip` for `7z`, `ripgrep` for `rg`, `termux-api` for Android hardware commands). Before running, VERNUX checks if the binary or package is installed and offers to install it cleanly using your system's package manager.

---

### My phone stops VERNUX during long tasks — how do I prevent it?
- Disable Android battery optimization for Termux (see [[Device Compatibility]]).
- Type `keep awake` (`termux-wake-lock`) before long downloads/backups, and `release wake lock` (`termux-wake-unlock`) afterward.

---

### How do I check my setup health?
Run `vernux doctor` (full 20 checks) or `vernux quick-doctor` (fast summary) to inspect Python version, storage, RAM, datasets, shell hooks, and Termux permissions.
