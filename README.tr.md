# zShield

[![Release](https://img.shields.io/badge/release-v1.0.02-2563eb?style=flat-square)](https://github.com/zmaxserver/zShield/releases/tag/v1.0.02)
[![Downloads](https://img.shields.io/github/downloads/zmaxserver/zShield/total?style=flat-square&color=16a34a)](https://github.com/zmaxserver/zShield/releases)
[![Platform](https://img.shields.io/badge/Linux-Ubuntu%20%7C%20Debian%20%7C%20AlmaLinux%20(x86__64%20%26%20ARM64)-0284c7?style=flat-square&logo=linux&logoColor=white)](https://github.com/zmaxserver/zShield/releases/tag/v1.0.02)
[![Windows](https://img.shields.io/badge/Windows-Plesk%20Windows%20(x86__64)-0078d4?style=flat-square&logo=windows&logoColor=white)](https://github.com/zmaxserver/zShield/releases/tag/v1.0.02)
[![Built with Rust](https://img.shields.io/badge/Engine-Static%20Rust-f97316?style=flat-square&logo=rust&logoColor=white)](https://betasoft.com.tr)
[![License: MIT](https://img.shields.io/badge/License-MIT-ca8a04?style=flat-square)](LICENSE)

[English](README.md) | **Türkçe**

**zShield**, [BetaSoft](https://betasoft.com.tr) tarafından yoğun web ve e-posta hosting sunucuları için **Rust** ile sıfırdan geliştirilen; düşük RAM/CPU tüketimli, bağımlılıksız sunucu güvenlik paketidir.

Zararlı yazılım taraması, gerçek zamanlı dosya izleme, brute-force/nftables güvenlik duvarı, e-posta süzgeci, karantina kasası, WAF ve denetim modüllerini tek bir statik çekirdekte birleştirir.

---

## Hızlı Kurulum

### Linux — Otomatik İşletim Sistemi ve Mimari Kurulumu
**Ubuntu 22.04+**, **Debian 11+** veya **AlmaLinux 9+** dağıtımını ve işlemci mimarisini (**`x86_64`** veya **`ARM64` / `aarch64`**) otomatik algılar, SHA-256 doğrulaması yapar ve uygun paketi kurar:

```bash
curl -fsSL https://github.com/zmaxserver/zShield/releases/download/v1.0.02/install.sh | sudo bash
```

### İndirilebilir Paketler (`v1.0.02`)

| Platform / Dağıtım | Mimari | Paket | Kurulum Komutu |
|---|---|---|---|
| **Ubuntu 22.04+** / **Debian 11+** | `x86_64` (`amd64`) | [`zshield_1.0.02_amd64.deb`](https://github.com/zmaxserver/zShield/releases/download/v1.0.02/zshield_1.0.02_amd64.deb) | `sudo apt install ./zshield_1.0.02_amd64.deb` |
| **Ubuntu 22.04+** / **Debian 11+** | `ARM64` (`arm64`) | [`zshield_1.0.02_arm64.deb`](https://github.com/zmaxserver/zShield/releases/download/v1.0.02/zshield_1.0.02_arm64.deb) | `sudo apt install ./zshield_1.0.02_arm64.deb` |
| **AlmaLinux 9+** (RHEL 9+) | `x86_64` | [`zshield-1.0.02-1.x86_64.rpm`](https://github.com/zmaxserver/zShield/releases/download/v1.0.02/zshield-1.0.02-1.x86_64.rpm) | `sudo dnf install ./zshield-1.0.02-1.x86_64.rpm` |
| **AlmaLinux 9+** (RHEL 9+) | `ARM64` (`aarch64`) | [`zshield-1.0.02-1.aarch64.rpm`](https://github.com/zmaxserver/zShield/releases/download/v1.0.02/zshield-1.0.02-1.aarch64.rpm) | `sudo dnf install ./zshield-1.0.02-1.aarch64.rpm` |
| **Windows / Plesk Windows** | `x86_64` | [`zshield-1.0.02-windows-x86_64.zip`](https://github.com/zmaxserver/zShield/releases/download/v1.0.02/zshield-1.0.02-windows-x86_64.zip) | Aşağıya bakın |
| **Bütünlük Özetleri** | Tümü | [`SHA256SUMS.txt`](https://github.com/zmaxserver/zShield/releases/download/v1.0.02/SHA256SUMS.txt) | `sha256sum -c SHA256SUMS.txt --ignore-missing` |

### Windows / Plesk Windows Kurulumu
**Yönetici PowerShell** penceresinde çalıştırın:

```powershell
Expand-Archive .\zshield-1.0.02-windows-x86_64.zip -DestinationPath .\zshield-setup
cd .\zshield-setup
powershell -ExecutionPolicy Bypass -File .\install-windows.ps1
```

> Dosyaları `C:\Program Files\zShield` dizinine, verileri `C:\ProgramData\zShield` dizinine kurar; `SYSTEM` yetkili otomatik başlangıç görevleri (`zShield-API` → `127.0.0.1:8781`, `zShield-Scan` → `127.0.0.1:3310`) oluşturur. Çekirdek tabanlı özellikler (`fanotify`, `nftables`, Unix soketi) yalnız Linux ortamında bulunur.

---

## Güvenlik Modülleri

| Modül | Görev | Öne Çıkan Özellikler |
|---|---|---|
| **zScan** | Tek imza motoru | Çoklu iş parçacıklı dosya, arşiv ve PHP zararlı tarama (Unix/TCP protokol) |
| **zGuard** | Gerçek zamanlı koruma | Düşük ek yüklü `fanotify` dosya yükleme izleme (Linux 5.10+) |
| **zDefend** | Brute-force & güvenlik duvarı | Günlük izleme ve `nftables` IP engelleme (`libnftnl`/GPL bağımlılığı yok) |
| **zMail** | E-posta güvenliği | Postfix `milter` & Exim entegrasyonu, spam skorlama, DKIM desteği (varsayılan: `report`) |
| **zWAF** | Web Uygulama Güvenlik Duvarı | Web istek denetimi ve kural tabanlı koruma |
| **zQuarantine** | Karantina kasası | Üstveri takipli izolasyon, güvenli geri yükleme ve saklama süresi politikası |
| **zClean** | Zararlı temizleme | Karantina yedeğiyle bütünleşik güvenli temizleme akışı |
| **zAudit** | Güvenlik denetimi | `systemd` zamanlayıcısıyla düzenli durum ve yapılandırma denetimi |
| **zAlert** | Bildirim | Yapılandırılmış yerel JSON API, opsiyonel SMTP/Webhook gönderimi |

---

## Hosting Panel Uyumluluğu

En az yetki prensibiyle çalışan adaptörler aracılığıyla standart kontrol panellerine uyumludur:
- **Linux:** Plesk, cPanel/WHM, DirectAdmin, zPanel
- **Windows:** Plesk Windows (loopback TCP kipi)

---

## Neden zShield?

- **Tek Statik İkili:** Çoklu çağrı Rust çekirdeği (`zshield` → `zshieldd`, `zscand`, `zmaild`, `zguardd`, `zdefendd`, `zwafd`, `zshield-ctl`); Linux'ta `glibc` bağımlılığı yoktur.
- **ARM64 ve x86_64 Desteği:** Hem klasik Intel/AMD sunucularda hem modern ARM64 bulut sunucularda doğal destek.
- **İmzalı ve Kesintisiz Güncellemeler:** Ed25519 imzalı güncellemeler; uzak sunucuya erişilemese dahi yerel koruma mevcut veritabanıyla kesintisiz sürer.
- **Güvenli Varsayılanlar:** E-posta süzgeci `report` kipinde kurulur; kurulum sırasında mevcut tarayıcıları kapatmaz.
- **Temiz Lisans Yapısı:** GPL/AGPL çalışma zamanı kütüphanesi içermez.

---

## Mimari ve Akış Şemaları

Etkileşimli şema sayfaları: [English](schema/en/index.html) | [Türkçe](schema/index.html)

### Modüllerin Birlikte Çalışması
![zShield modülleri birlikte nasıl çalışır](schema/flow-overview.svg)

### Dosya Yükleme Akışı
![zShield içinde yüklenen dosya akışı](schema/flow-file.svg)

### E-posta Akışı
![zShield içinde e-posta akışı](schema/flow-email.svg)

---

## Kurulum Doğrulama

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
zshield --version
zshield-ctl --version
```

> Bu depo yalnız **resmi derlenmiş dağıtım paketlerini** ve mimari şemaları barındırır.

## Lisans

MIT Lisansı — Telif Hakkı (c) 2026 [BetaSoft](https://betasoft.com.tr). Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.
