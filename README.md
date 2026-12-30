# zShield

[![Release](https://img.shields.io/badge/release-v1.0.02-2563eb?style=flat-square)](https://github.com/zmaxserver/zShield/releases/tag/v1.0.02)
[![Downloads](https://img.shields.io/github/downloads/zmaxserver/zShield/total?style=flat-square&color=16a34a)](https://github.com/zmaxserver/zShield/releases)
[![Platform](https://img.shields.io/badge/Linux-Ubuntu%20%7C%20Debian%20%7C%20AlmaLinux%20(x86__64%20%26%20ARM64)-0284c7?style=flat-square&logo=linux&logoColor=white)](https://github.com/zmaxserver/zShield/releases/tag/v1.0.02)
[![Windows](https://img.shields.io/badge/Windows-Plesk%20Windows%20(x86__64)-0078d4?style=flat-square&logo=windows&logoColor=white)](https://github.com/zmaxserver/zShield/releases/tag/v1.0.02)
[![Built with Rust](https://img.shields.io/badge/Engine-Static%20Rust-f97316?style=flat-square&logo=rust&logoColor=white)](https://betasoft.com.tr)
[![License: MIT](https://img.shields.io/badge/License-MIT-ca8a04?style=flat-square)](LICENSE)

**English** | [Türkçe](README.tr.md)

**zShield** is a low-RAM, low-CPU, zero-dependency server security suite engineered in **Rust** by [BetaSoft](https://betasoft.com.tr) for high-density web and mail hosting servers.

It unifies malware scanning, real-time filesystem protection, brute-force firewalling, email filtering, quarantine management, WAF, and server auditing into a single statically linked core—without relying on heavy legacy daemons.

---

## Quick Install

### Linux — Automatic OS & Architecture Installer
Automatically detects **Ubuntu 22.04+**, **Debian 11+**, or **AlmaLinux 9+** and CPU architecture (**`x86_64`** or **`ARM64` / `aarch64`**), verifies SHA-256 checksums, and installs the matching package:

```bash
curl -fsSL https://github.com/zmaxserver/zShield/releases/download/v1.0.02/install.sh | sudo bash
```

### Download Packages (`v1.0.02`)

| Platform / Distribution | Architecture | Package | Install Command |
|---|---|---|---|
| **Ubuntu 22.04+** / **Debian 11+** | `x86_64` (`amd64`) | [`zshield_1.0.02_amd64.deb`](https://github.com/zmaxserver/zShield/releases/download/v1.0.02/zshield_1.0.02_amd64.deb) | `sudo apt install ./zshield_1.0.02_amd64.deb` |
| **Ubuntu 22.04+** / **Debian 11+** | `ARM64` (`arm64`) | [`zshield_1.0.02_arm64.deb`](https://github.com/zmaxserver/zShield/releases/download/v1.0.02/zshield_1.0.02_arm64.deb) | `sudo apt install ./zshield_1.0.02_arm64.deb` |
| **AlmaLinux 9+** (RHEL 9+) | `x86_64` | [`zshield-1.0.02-1.x86_64.rpm`](https://github.com/zmaxserver/zShield/releases/download/v1.0.02/zshield-1.0.02-1.x86_64.rpm) | `sudo dnf install ./zshield-1.0.02-1.x86_64.rpm` |
| **AlmaLinux 9+** (RHEL 9+) | `ARM64` (`aarch64`) | [`zshield-1.0.02-1.aarch64.rpm`](https://github.com/zmaxserver/zShield/releases/download/v1.0.02/zshield-1.0.02-1.aarch64.rpm) | `sudo dnf install ./zshield-1.0.02-1.aarch64.rpm` |
| **Windows / Plesk Windows** | `x86_64` | [`zshield-1.0.02-windows-x86_64.zip`](https://github.com/zmaxserver/zShield/releases/download/v1.0.02/zshield-1.0.02-windows-x86_64.zip) | See below |
| **Integrity Checksums** | All | [`SHA256SUMS.txt`](https://github.com/zmaxserver/zShield/releases/download/v1.0.02/SHA256SUMS.txt) | `sha256sum -c SHA256SUMS.txt --ignore-missing` |

### Windows / Plesk Windows Setup
Run in an **Administrator PowerShell** window:

```powershell
Expand-Archive .\zshield-1.0.02-windows-x86_64.zip -DestinationPath .\zshield-setup
cd .\zshield-setup
powershell -ExecutionPolicy Bypass -File .\install-windows.ps1
```

> Installs binaries to `C:\Program Files\zShield`, data to `C:\ProgramData\zShield`, and registers auto-start SYSTEM Scheduled Tasks (`zShield-API` on `127.0.0.1:8781`, `zShield-Scan` on `127.0.0.1:3310`). Kernel-level features (`fanotify`, `nftables`, Unix sockets) are Linux-only.

---

## Security Modules

| Module | Role | Key Capabilities |
|---|---|---|
| **zScan** | Core signature engine | Multi-threaded file, archive, and PHP malware scanning over Unix/TCP protocol |
| **zGuard** | Real-time file guard | Low-overhead `fanotify` monitoring for newly uploaded web files (Linux 5.10+) |
| **zDefend** | Brute-force & firewall | Log monitoring with native `nftables` IP bans (zero GPL/`libnftnl` dependency) |
| **zMail** | Email security | Postfix `milter` & Exim scanning, spam scoring, DKIM support (`report` default) |
| **zWAF** | Web Application Firewall | Request inspection and rule-based mitigation for hosted web applications |
| **zQuarantine** | Isolated vault | Encrypted/metadata-tracked quarantine with safe restore and retention policies |
| **zClean** | Malware remediation | Safe removal/sanitization workflow integrated with quarantine backups |
| **zAudit** | Security auditing | Periodic baseline & configuration drift checks via `systemd` timer |
| **zAlert** | Alerting | Structured local JSON API with optional SMTP/Webhook dispatch |

---

## Hosting Panel Compatibility

Designed to integrate cleanly inside standard hosting control panel workflows with least-privilege adapters:
- **Linux:** Plesk, cPanel/WHM, DirectAdmin, zPanel
- **Windows:** Plesk Windows (loopback TCP mode)

---

## Why zShield?

- **Single Static Binary:** Multi-call Rust core (`zshield`, symlinked as `zshieldd`, `zscand`, `zmaild`, `zguardd`, `zdefendd`, `zwafd`, `zshield-ctl`) with zero `glibc` runtime dependency on Linux.
- **ARM64 & x86_64 First-Class Support:** Built natively for both traditional Intel/AMD servers and modern ARM64 cloud nodes.
- **Signed Offline-Resilient Updates:** Cryptographically verified Ed25519 signature updates keep local protection running uninterrupted even if the remote endpoint is unreachable.
- **Safe Defaults:** Ships in `report` mode for mail filtering and never disables existing scanners during installation.
- **Strict Licensing Hygiene:** Zero GPL/AGPL runtime libraries (`nft` CLI instead of `libnftnl`).

---

## Architecture & Workflow Diagrams

Interactive schema pages: [English](schema/en/index.html) | [Türkçe](schema/index.html)

### Modules Together
![How zShield modules work together](schema/en/flow-overview.svg)

### File Upload Flow
![Uploaded file flow inside zShield](schema/en/flow-file.svg)

### Email Flow
![Email flow inside zShield](schema/en/flow-email.svg)

---

## Verify Installation

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
zshield --version
zshield-ctl --version
```

> This repository hosts **official compiled distribution packages** and architecture documentation only.

## License

MIT License — Copyright (c) 2026 [BetaSoft](https://betasoft.com.tr). See [LICENSE](LICENSE).
