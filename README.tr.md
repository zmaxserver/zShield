# zShield

[![Release](https://img.shields.io/badge/release-v1.0.01-2563eb?style=flat-square)](https://github.com/zmaxserver/zShield/releases)
[![Downloads](https://img.shields.io/github/downloads/zmaxserver/zShield/total?style=flat-square&color=16a34a)](https://github.com/zmaxserver/zShield/releases)
![Rust Sunucu Güvenliği](https://img.shields.io/badge/Rust-Sunucu%20G%C3%BCvenli%C4%9Fi-7c7eb2?style=flat-square&logo=rust&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux%20x86__64%20%26%20Windows%20x86__64-0284c7?style=flat-square&logo=linux&logoColor=white)
[![Stars](https://img.shields.io/github/stars/zmaxserver/zShield?style=flat-square&color=f59e0b)](https://github.com/zmaxserver/zShield/stargazers)
[![Lisans: MIT](https://img.shields.io/badge/Lisans-MIT-ca8a04?style=flat-square)](LICENSE)

[English](README.md) | **Türkçe**

Linux web ve e-posta sunucuları için düşük RAM/CPU tüketimli, statik Rust çekirdekli sunucu güvenlik ve zararlı tarama paketi (**derlenmiş ikililer ve çalışma şemaları**).

> Bu depo yalnızca **derlenmiş dağıtım paketlerini** ve mimari şemaları içerir. Kaynak kodu ve imza veritabanı (`.zdb`) bu depoda yer almaz.

## Paket İçeriği

| Platform | Dizin | İçerik | Not |
|---|---|---|---|
| **Linux (Statik musl)** | `linux-x86_64-musl/` | `zshield`, `zshield-ctl`, `zshield-priv`, `zdb-compiler`, `packaging/` | **Tam sunucu paketi:** `fanotify`, `nftables`, Postfix `milter`, Exim `av_scanner`/`spamd`, Unix soket (`SO_PEERCRED`/`SCM_RIGHTS`), `systemd` birimleri |
| **Windows (x86_64)** | `windows-x86_64/` | `zshield.exe`, `zshield-ctl.exe`, `zshield-priv.exe`, `zdb-compiler.exe` | **Yerel tarama / CLI / derleyici:** `.zdb` derleme/imzalama, dosya/arşiv/PHP tarama, karantina, temizleme ve denetim |

## Desteklenen Linux Dağıtımları

- **Ubuntu 22.04+** (`.deb` / statik musl)
- **Debian 11+** (`.deb` / statik musl)
- **AlmaLinux 9+** (ve uyumlu RHEL 9+ türevleri, `.rpm` / statik musl)
- Sıfır `glibc` bağımlılıklı tek statik `x86_64-unknown-linux-musl` ikilisi (Linux 5.10+ çekirdek, tam `fanotify`, `openat2` ve `nftables` desteği).

## İmza Veritabanı Güncellemeleri

İmzalı `.zdb` veritabanı güncellemeleri **lisans kapılı HTTPS ucu** üzerinden Ed25519 imza doğrulamasıyla alınır:

- Güncelleme adresi ve lisans bilgileri yalnızca sunucu içindeki `/etc/zshield/zshield.toml` dosyasında yapılandırılır.
- Güncelleme sunucusuna geçici ulaşılamasa bile yerel koruma mevcut veritabanıyla kesintisiz çalışır.

## Çalışma Mantığı Şemaları

Etkileşimli şema sayfaları: [Türkçe](schema/index.html) | [English](schema/en/index.html)

### Modüller Birlikte
![Modüller birlikte](schema/akis-genel.svg)

### Dosya Yüklenince
![Dosya akışı](schema/akis-dosya.svg)

### E-posta Akışı
![E-posta akışı](schema/akis-eposta.svg)

## Bütünlük Doğrulama

```bash
sha256sum -c SHA256SUMS.txt
```

## Lisans

MIT Lisansı — Telif Hakkı (c) 2026 [BetaSoft](https://betasoft.com.tr). Ayrıntılar için [LICENSE](LICENSE).
