# TaskPrism

A fast, native system monitor for **macOS, Windows, and Linux** — built for developers, sysadmins, and anyone who wants real hardware telemetry without Electron bloat.

TaskPrism started out of frustration with jumping between Activity Monitor or Task Manager for processes, terminal tools like `htop`/`btop` for remote Linux boxes, `lsof` to find what grabbed port `3000`, and separate utilities just to read CPU/GPU clocks, fan speeds, or VRAM. It puts all of that into a single desktop app that typically stays around `~1–3% CPU`.

**[Website](https://taskprism.dirtysoft.pl)** · **[Download Latest Release](https://github.com/kamilmiszczak/taskprism/releases/latest)** · **[SHA-256 Checksums](https://taskprism.dirtysoft.pl/downloads/SHA256SUMS.txt)**

![TaskPrism Overview on macOS](https://taskprism.dirtysoft.pl/assets/screenshots/overview.webp)

---

## Download

Grab the installer for your OS from the **[Latest Release](https://github.com/kamilmiszczak/taskprism/releases/latest)** page or from **[taskprism.dirtysoft.pl/#download](https://taskprism.dirtysoft.pl/#download)**:

- **macOS 26+ (Apple Silicon):** `.dmg`, `.pkg` wizard, or 1-line Terminal installer (verifies SHA-256 and `codesign` before copying to `/Applications`):
  ```bash
  curl -fsSL https://taskprism.dirtysoft.pl/install.sh | bash
  ```
- **Windows 10 / 11 (x64 & ARM64):** self-contained `.exe` installer (`.NET 10` bundled, no extra runtime needed).
- **Linux (x64 & ARM64):** `.deb` packages (compact `-net10.deb` and self-contained `.deb`) plus `.tar.gz` archives.

All builds include SHA-256 checksums in `SHA256SUMS.txt`.

---

## What it does

- **CPU, GPU, RAM & Storage telemetry:** per-core load (including Apple Silicon Super/Performance/Efficiency tiers), live & peak CPU/GPU clocks, temperatures, GPU VRAM & estimated FP32 TFLOPS, RAM type/bandwidth, SSD bus speeds, and Fans & Cooling sensors.
- **Process tree & smart grouping:** inspect parent/child hierarchies, bundled app helpers, environment variables (with automatic secret masking), and CLI arguments.
- **Ports & Containers:** see which process owns a listening TCP/UDP port and monitor local Docker / OrbStack containers in place.
- **App Tamer & Floating HUD:** freeze/resume or reprioritize noisy background apps (with protection against touching critical OS processes), and keep an always-on-top compact HUD with click-through support.
- **24-hour local Flight Recorder:** scrub backwards through local SQLite telemetry snapshots to catch short CPU, memory, or disk spikes you missed.
- **Agentless Remote SSH Monitoring:** monitor Ubuntu/Debian/Linux servers over SSH without installing any daemon on the server — quick-switch via bottom host tabs, with AES-GCM encrypted local credential storage.

![TaskPrism Remote SSH Monitoring](https://taskprism.dirtysoft.pl/assets/screenshots/remote-ssh.webp)

---

## Platforms & Licensing

- **Native per-OS stack:** built in SwiftUI (`macOS 26+`) and `.NET 10` / Avalonia Fluent UI (`Windows` & `Linux`). Runs 100% locally with no telemetry sent anywhere.
- **Core is free forever:** full local CPU, memory, GPU, disk, network, and process monitoring has no time limit and requires no account.
- **14-day Pro trial included:** every download starts with a 14-day full Pro trial (no card or sign-up). Afterward, optional **Pro** and **Team** upgrades are one-time perpetual licenses — no subscriptions.

---

## About this repository

This public repository hosts official TaskPrism binary releases, installers, and SHA-256 checksums for [taskprism.dirtysoft.pl](https://taskprism.dirtysoft.pl).  
Found a bug, hardware sensor quirk, or platform request? Feel free to open an Issue here.
