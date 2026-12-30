# zShield

[![Release](https://img.shields.io/badge/release-v1.0.02-2563eb?style=flat-square)](https://github.com/zmaxserver/zShield/releases)
[![Downloads](https://img.shields.io/github/downloads/zmaxserver/zShield/total?style=flat-square&color=16a34a)](https://github.com/zmaxserver/zShield/releases)
![Rust Server Security](https://img.shields.io/badge/Rust-Server%20Security-7c7eb2?style=flat-square&logo=rust&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux%20x86__64%20%26%20Windows%20x86__64-0284c7?style=flat-square&logo=linux&logoColor=white)
[![Stars](https://img.shields.io/github/stars/zmaxserver/zShield?style=flat-square&color=f59e0b)](https://github.com/zmaxserver/zShield/stargazers)
[![License: MIT](https://img.shields.io/badge/License-MIT-ca8a04?style=flat-square)](LICENSE)

**English** | [Türkçe](README.tr.md)

Low-RAM, low-CPU, statically linked Rust server security and malware scanning suite for Linux web and mail servers (**compiled binaries and architecture diagrams**).

> This repository hosts **compiled distribution packages** and architecture workflow diagrams only. Source code and signature databases (`.zdb`) are not stored here.

## Package Contents

| Platform | Directory | Contents | Notes |
|---|---|---|---|
| **Linux (Static musl)** | `linux-x86_64-musl/` | `zshield`, `zshield-ctl`, `zshield-priv`, `zdb-compiler`, `packaging/` | **Full server suite:** `fanotify`, `nftables`, Postfix `milter`, Exim `av_scanner`/`spamd`, Unix sockets (`SO_PEERCRED`/`SCM_RIGHTS`), `systemd` units |
| **Windows (x86_64)** | `windows-x86_64/` | `zshield.exe`, `zshield-ctl.exe`, `zshield-priv.exe`, `zdb-compiler.exe` | **Local scanner / CLI / compiler:** `.zdb` build & signing, file/archive/PHP scanning, quarantine, clean, and audit |

## Supported Linux Distributions

- **Ubuntu 22.04+** (`.deb` / static musl)
- **Debian 11+** (`.deb` / static musl)
- **AlmaLinux 9+** (and compatible RHEL 9+ derivatives, `.rpm` / static musl)
- Single static `x86_64-unknown-linux-musl` binary with zero `glibc` dependency (Linux 5.10+ kernel with full `fanotify`, `openat2`, and `nftables` support).

## Signature Database Updates

Signed `.zdb` signature updates are delivered through the **license-gated HTTPS endpoint** and verified locally with Ed25519:

- Update URL and license credentials are configured privately in `/etc/zshield/zshield.toml`.
- Local file, mail, WAF, and firewall protection keeps running uninterrupted with the existing database if the update endpoint is temporarily unreachable.

## Architecture & Workflow Diagrams

Interactive schema pages: [English](schema/en/index.html) | [Türkçe](schema/index.html)

### Modules Together
![How zShield modules work together](schema/en/flow-overview.svg)

### File Upload Flow
![Uploaded file flow inside zShield](schema/en/flow-file.svg)

### Email Flow
![Email flow inside zShield](schema/en/flow-email.svg)

## Integrity Verification

```bash
sha256sum -c SHA256SUMS.txt
```

## License

MIT License — Copyright (c) 2026 [BetaSoft](https://betasoft.com.tr). See [LICENSE](LICENSE).
