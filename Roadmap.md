# Roadmap

VERNUX follows semantic-style phase milestones leading up to `v1.0.0`.

---

## Completed & Active Phases

| Phase | Versions | Name | Status | Highlights |
|---|---|---|---|---|
| **0** | `v0.1.x` | Foundation | ✅ Complete | Project skeleton, `patterns.json` schema, data validation pipeline |
| **1** | `v0.2.x` | Core Engine | ✅ Complete | Natural language matcher, 4-tier safety classifier, Noob/Learner/Pro modes |
| **2** | `v0.3.x` | Knowledge Base | ✅ Complete | Package intelligence (`pkg_cache.json`), Reality Bridge, offline explainer |
| **3** | `v0.4.x` | Recipes | ✅ Complete | Stateful 10-recipe engine with checkpoints and retries |
| **4** | `v0.5.x` | Local AI | ♻️ Retired (`v0.9.0`) | Legacy GGUF llama.cpp fallback (removed to keep VERNUX instant & zero-bloat) |
| **5** | `v0.6.x` | Polish & Release | ✅ Complete | Installer, health `doctor`, self-updater |
| **6** | `v0.7.x` | Library Enrichment | ✅ Complete | `747+` command library via `tldr-pages` & LinuxCommandLibrary |
| **7** | `v0.8.x` | Unified AI Backend | ♻️ Retired (`v0.9.0`) | Multi-provider API setup (removed in pure-data pivot) |
| **8** | `v0.9.0`–`v0.9.2` | **Pure Data Engine** | 🚧 **Current (`v0.9.2`)** | Zero AI, permanent Oh-My-Zsh-style shell, `explain last`, cross-device support, all 10 recipes hardened, **`2,499` Termux-safe patterns**, fast indexed matching, safe non-downgrading updates |
| **9** | `v1.0.0` | Community & Public Release | 🔄 Planned | Community pattern/recipe contributions, extra real-device verification, `v1.0.0` public launch |

---

## Recent Release: `v0.9.2` (17 December 2026)
- Expanded runnable patterns from `175` to **`2,499`** (`186` curated core + `2,313` Termux-filtered `tldr-pages` tasks) with `0` trigger collisions and full `description_noob` coverage.
- Hardened all `10` guided recipes (`setup_python_dev`, `setup_nodejs_project`, `download_youtube_video`, `setup_local_web_server`, `make_termux_look_good`, `backup_termux`, `fix_storage_access`, `update_everything`).
- Added `O(1)` exact trigger index & precomputed `frozenset` scoring (`~17.5ms`/query across `2,499` patterns) plus clean missing-slot prompting.
- Guarded `vernux update` and `tools/build_db.py` against downgrading `patterns.json` or dirtying tracked JSON files.

Full history: [CHANGELOG.md](https://github.com/DeVenLucaz/Vernux/blob/main/CHANGELOG.md) · Plain-English version: [Changelog_plain.md](https://github.com/DeVenLucaz/Vernux/blob/main/Changelog_plain.md).
