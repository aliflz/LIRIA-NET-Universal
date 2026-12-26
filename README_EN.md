<p align="center">
  <img src="assets/banners/hero-banner.png" alt="LIRIA NET Universal — Champagne Signature Community Edition" width="100%" />
</p>

<p align="center">
  <img src="assets/branding/liria-logo.png" alt="LIRIA NET Official Logo" width="76" />
</p>

<h1 align="center">LIRIA NET Universal</h1>
<h3 align="center">Intelligent Connectivity · Champagne Signature Edition</h3>

<p align="center">
  <strong>Simplicity outside. Engineering inside.</strong><br/>
  <code>v1.0.0-beta.2.1</code> · Community Beta (Pre-release) · Windows 10 / 11 (x64) · Freeware · Zero Telemetry
</p>

<p align="center">
  <a href="https://github.com/aliflz/LIRIA-NET-Universal/releases/download/v1.0.0-beta.2.1/LIRIA_NET_UNIVERSAL_V1_0_BETA_2_1_Setup_x64.exe"><strong>⬇ Download Windows Installer (.exe)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/aliflz/LIRIA-NET-Universal/releases/download/v1.0.0-beta.2.1/LIRIA_NET_UNIVERSAL_V1_0_BETA_2_1_Portable_x64.zip"><strong>⬇ Download Windows Portable (.zip)</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/aliflz/LIRIA-NET-Universal/releases/tag/v1.0.0-beta.2.1">Release Notes</a>
  &nbsp;·&nbsp;
  <a href="README.md">Versión en Español</a>
</p>

---

## Overview

**LIRIA NET Universal** is a free Windows x64 desktop application built for clear, evidence-based network diagnostics, performance measurement, and safe connectivity administration.

It works across routers and ISPs using native Windows networking APIs, standard discovery protocols, and capability-driven adapters—**with no Python runtime, no mandatory account, and zero telemetry**.

## Key Features
- **Champagne Signature UI + 6 Visual Themes:** *Champagne*, *Obsidian*, *Porcelain*, *Midnight*, *Amethyst*, and *Jade*, powered by GPU-accelerated **Ambient Motion V2.0** (`Cinematic`, `Balanced`, `Performance`, `Reduced Motion`) and bundled **Manrope** typography.
- **Native Windows x64 Network Engine (Zero Router Login Required):** interfaces, routing tables, ARP/NDP neighbors, native Wi-Fi diagnostics (band, channel, DFS, RSSI), multi-layer latency (local/external ICMP, jitter, packet loss, TCP, UDP/53 DNS benchmark, TLS, HTTP), Path MTU Discovery, and Bufferbloat assessment.
- **Intelligent SpeedTest & Gaming Intelligence:** real multi-server discovery, manual/auto server picker, favorites, A/B history comparator, dynamic `100–10000 Mbps` gauge, and 16-title gaming stability insights.
- **4-Layer Protected & Administrator Architecture:** always starts in **Protected Mode**; separates LIRIA Admin Mode, on-demand Windows UAC elevation, router authentication, and single-use write authorizations.
- **LIRIA Recovery Center:** transactional backups (SQLite WAL + atomic JSON mirror) with external-conflict detection and offline restoration.

👉 View all **10 real sanitized screenshots & 6 animated GIF demos** in [**`GALLERY.md`**](GALLERY.md).

## Download & Installation
No Python or developer tools are needed:
- **Windows Installer:** [`LIRIA_NET_UNIVERSAL_V1_0_BETA_2_1_Setup_x64.exe`](https://github.com/aliflz/LIRIA-NET-Universal/releases/download/v1.0.0-beta.2.1/LIRIA_NET_UNIVERSAL_V1_0_BETA_2_1_Setup_x64.exe)
- **Windows Portable:** [`LIRIA_NET_UNIVERSAL_V1_0_BETA_2_1_Portable_x64.zip`](https://github.com/aliflz/LIRIA-NET-Universal/releases/download/v1.0.0-beta.2.1/LIRIA_NET_UNIVERSAL_V1_0_BETA_2_1_Portable_x64.zip)

### Digital Signature & SmartScreen Notice
This first **Community Beta** is distributed **without a commercial Authenticode certificate**, so Windows SmartScreen may display an *"Unknown Publisher"* prompt. We never recommend disabling Windows Defender or SmartScreen. Always verify download integrity against [`SHA256SUMS.txt`](https://github.com/aliflz/LIRIA-NET-Universal/releases/download/v1.0.0-beta.2.1/SHA256SUMS.txt):
```powershell
Get-FileHash .\LIRIA_NET_UNIVERSAL_V1_0_BETA_2_1_Setup_x64.exe -Algorithm SHA256
```

## Privacy, Compatibility & Community Feedback
- **Privacy:** Local-first (`%LOCALAPPDATA%\LiriaNetUniversal`), zero telemetry, no ads. See [`PRIVACY.md`](PRIVACY.md) and [`SECURITY.md`](SECURITY.md).
- **Compatibility:** Honest separation of physically tested hardware, community reports, and lab-tested protocols in [`COMPATIBILITY.md`](COMPATIBILITY.md) and [`KNOWN_LIMITATIONS.md`](KNOWN_LIMITATIONS.md).
- **Report Issues:** Use [GitHub Issues](https://github.com/aliflz/LIRIA-NET-Universal/issues/new/choose). **Never share passwords, cookies, private IPs, MAC addresses, or full router backups.**
- **License:** Closed-source freeware ([`LICENSE.md`](LICENSE.md)) with full third-party open-source attributions in [`THIRD_PARTY_NOTICES.txt`](THIRD_PARTY_NOTICES.txt).
