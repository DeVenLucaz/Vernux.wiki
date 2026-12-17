# Device Compatibility

VERNUX is designed **mobile-first for Android Termux**, and adapts cleanly to **Linux, `proot-distro`, WSL, and macOS**.

---

## Android Termux Requirements

- **Install Termux from [F-Droid](https://f-droid.org/en/packages/com.termux/)** — the Google Play Store build is outdated and breaks package updates and permissions.
- For hardware shortcuts (`battery`, `termux toast`, `turn on flashlight`, `copy to clipboard`, `vibrate phone`), install the **Termux:API** companion app from F-Droid along with `pkg install termux-api`.

---

## Android OEM Quirks & Fixes

| Brand / Skin | Common Issue | Fix |
|---|---|---|
| **Xiaomi / Redmi / POCO (MIUI / HyperOS)** | Kills background installs; `/sdcard/` permission fails | Battery saver → Termux → **No restrictions**; disable MIUI optimization if storage fails, reboot, run `termux-setup-storage` |
| **OPPO / Realme (ColorOS / RealmeUI)** | Denies shared storage by default; kills background tasks | App Info → Termux → Permissions → **Files and Media → Allow all**; Battery Optimization → **Don't optimize** |
| **Vivo / iQOO (FuntouchOS / OriginOS)** | Kills background sessions | i Manager → Battery → **High background power consumption** → allow Termux |
| **Samsung (OneUI)** | Adaptive battery throttles idle sessions | Apps → Termux → Battery → **Unrestricted** |
| **OnePlus (OxygenOS)** | Rare background throttling | Disable battery optimization for Termux for long builds |

Inside VERNUX, you can also run `termux-wake-lock` (`keep awake`) before long tasks and `release wake lock` when done.

---

## Cross-Device & Cross-Platform Adaptation

| Feature | Android (Termux) | Linux / WSL / `proot-distro` | macOS |
|---|---|---|---|
| **Package manager** | `pkg` | Auto-adapts to `apt-get`, `dnf`, `pacman`, `apk` | Auto-adapts to `brew` |
| **Package aliases** | `python`→`python3`, `gcc`→`clang`, `7z`→`p7zip`, `youtube-dl`→`yt-dlp` | `python`→`python3`, `youtube-dl`→`yt-dlp` (keeps native `gcc`) | Same cross-platform aliases |
| **Downloads path** | `/sdcard/Download` or `~/storage/downloads` | `~/Downloads` | `~/Downloads` |
| **Network IP lookup** | `ifconfig` (works unrooted) with `ip addr show` fallback | `ifconfig` or `ip addr show` | `ifconfig` |
| **RAM lookup** | `free -h` | `free -h` | `free -h` with `vm_stat` / `sysctl` fallback |
| **Launcher install path** | `$PREFIX/bin/vernux` | `~/.local/bin/vernux` | `~/.local/bin/vernux` |
| **`vernux doctor`** | All 20 checks active | Skips Android-only false warnings cleanly | Adapts hardware & storage checks |

See [docs/DEVICES.md](https://github.com/DeVenLucaz/Vernux/blob/main/docs/DEVICES.md) to submit notes for your specific device.
