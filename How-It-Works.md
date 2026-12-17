# How It Works

This page explains VERNUX in **two layers**: first in plain terms for anyone curious how it works without AI, then the exact module architecture for developers.

---

## Plain-English Overview (For Everyone)

Think of VERNUX like a **smart phrasebook + safety guard** sitting between you and your terminal:

1. **Smart Routing:** When you type something, VERNUX first checks if you typed a normal terminal command (like `ls -la`, `cd`, or `git status`), a question (`what is grep`), or a guided setup (`push project to github`).
2. **Instant Matching (No AI Needed):** Otherwise, it looks up your words in an offline index of **`2,499` verified tasks**. Synonyms (`folder` = `directory`, `space` = `storage`, `del` = `delete`) and minor typos (`instal python`) are understood automatically in ~`17ms` on a phone.
3. **Smart Device Fixes:** Before running the command, VERNUX swaps desktop mistakes for mobile-ready equivalents (`python` → `python3`, `gcc` → `clang` on Termux, `ifconfig` with `ip addr show` fallback, `/sdcard/Download` with `~/storage/downloads` or `~/Downloads` fallback).
4. **Safety Check:** Every command is scanned for risky operations or protected folders (`/sdcard/`, `~/.ssh/`, `/system/`). Harmless read-only checks run immediately; edits/deletes explain what will happen and confirm first; destructive commands like `rm -rf /` are hard-blocked.
5. **Friendly Results:** In `Noob` mode, dense Linux output (`df`, `free`, `ls`, `ifconfig`, `du`, `grep`, `find`, `ps`) is translated into clean summaries — and `explain last` lets you peek behind the curtain anytime.

---

## Technical Architecture (For Developers)

VERNUX is pure Python 3.8+ stdlib with zero third-party `pip` dependencies.

```text
vernux.py                 Thin CLI & REPL entry point, mode switching, candidate quick-pick
modules/
  commands.py             Offline help, explain / explain last, library browser, stats, theme, shell, update
  pattern_runner.py       Pattern preparation, package advice, requires pre-check, execution & post-run summary
  shell_router.py         Native passthrough classification, ELF PT_INTERP / shebang checks, cd/export/unset builtins
  matcher.py              O(1) exact trigger index + inverted token/vocab-bigram index + frozenset fuzzy scorer
  safety.py               Context-aware 4-tier classifier (green/yellow/red/skull) + unquoted-pipe read-only AST check
  mode.py                 Noob / Learner / Pro presentation filtering & KNOWN_TOKENS breakdown
  executor.py             Subprocess execution, live TTY run_interactive(), regex stderr translator
  explainer.py            Offline lookup (COMMAND_DICT + 747-command library.json)
  packages.py             Host pkg-manager detection (pkg/apt/dnf/pacman/apk/brew) + package alias resolver
  device.py               Platform detection (termux/linux/wsl/macos), RAM/CPU/brand profiling, storage path resolver
  recipes.py              Stateful multi-step workflow runner with conditional branching & interactive step support
  reality_bridge.py       Android/Termux gotcha matcher
  notify.py               Long-task warnings & OEM battery/storage notices
  theme.py                Oh-My-Zsh-style prompts, readline ANSI wrapping, ~/.zshrc / ~/.bashrc hooks
  doctor.py               20-point environment & data health diagnostics
  updater.py              Tag-aware GitHub update & non-downgrading atomic JSON refresh
  context.py              In-memory SessionContext (cwd history, created files, command log)
  config.py               ~/.vernux/config.json persistence (strips legacy AI keys)
  ui.py                   ANSI formatting, safety banners, confirmations, noob stdout translators
data/
  patterns.json           2,499 patterns (186 core vernux + 2,313 Termux-filtered tldr-pages tasks)
  pkg_cache.json          62 common packages with size & category metadata
  recipes.json            10 built-in stateful recipes
  universal/              Reality Bridge scenario JSONs
tools/
  build_db.py             Schema validation + idempotent seed merge (safe for install.sh)
  build_patterns_db.py    Termux-filtered tldr-pages & NL2Bash pattern generator
  review_patterns.py      Pattern coverage audit & noob description generator
  build_library_tldr.py   Offline library.json builder from tldr-pages
tests/
  test_vernux.py          36 offline unittest checks (no network required)
```

### Matching & Scaling Pipeline (`modules/matcher.py`)
1. `extract_keywords()` strips punctuation and stop words while preserving action verbs (`make`, `find`, `show`, `get`), hyphenated package names (`yt-dlp`), and dotted filenames (`notes.txt`).
2. `_EXACT_TRIGGERS` resolves exact zero-slot trigger matches in `O(1)` (`~0.05ms`).
3. Otherwise `_TOKEN_INDEX` + `_VOCAB_BIGRAMS` + `_matching_vocab_tokens()` narrow `2,499` patterns down to candidate indices, and `_score_compiled_trigger()` scores precomputed `frozenset` token sets with precomputed query-level fuzzy weights (`~17.5ms`/query average across 25 diverse queries on mobile).
4. Curated `vernux` patterns always precede generated `tldr` entries on score ties.

### Data & Verification Guarantees
- **CI (`.github/workflows/ci.yml`):** Runs `python3 -m py_compile` on all `.py` files and `python3 -m unittest discover -s tests -v` (`36` tests) on Python 3.11 (`ubuntu-latest`).
- **Invariants enforced by tests:** Zero AI module/config leftovers, zero trigger collisions across all `2,499` patterns, non-empty plain-English `description_noob` on every pattern, zero malformed `{...}` placeholders or keybinding artifacts, and strict read-only safety parity.
