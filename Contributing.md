# Contributing

Thanks for helping make VERNUX better for beginners and power users alike!

---

## Ways to Contribute (Code & Non-Code)

1. **Suggest everyday phrases:** If you typed something normal in VERNUX and it didn't match, open a GitHub issue with what you typed and what you expected it to do.
2. **Report device quirks:** Share Android OEM battery/storage workarounds in [docs/DEVICES.md](https://github.com/DeVenLucaz/Vernux/blob/main/docs/DEVICES.md).
3. **Add a guided recipe:** Submit new multi-step workflows to `data/recipes.json` following [docs/RECIPES.md](https://github.com/DeVenLucaz/Vernux/blob/main/docs/RECIPES.md).
4. **Code & pattern tooling PRs:** Improve matchers, output translators, cross-device fallbacks, or pattern builders.

---

## Developer Setup & Verification

```bash
git clone https://github.com/YOUR_USERNAME/Vernux.git
cd Vernux
python3 -m py_compile vernux.py modules/*.py tools/*.py tests/*.py
python3 -m unittest discover -s tests -v
```

### Code & Data Standards
- **Python 3.8+ stdlib only** — no external `pip` dependencies.
- **No AI runtime code** — VERNUX stays pure data and deterministic.
- **Zero trigger collisions & full noob coverage** — new patterns must pass `tools/build_db.py` validation, keep `description_noob` populated, and set `safety` honestly (`yellow`/`red` when mutating or deleting).
- **CI gates (`.github/workflows/ci.yml`):** Syntax compilation across all `.py` files and all `36` unit/dataset tests must pass before merge.

See [docs/CONTRIBUTING.md](https://github.com/DeVenLucaz/Vernux/blob/main/docs/CONTRIBUTING.md) for commit style and detailed guidelines.
