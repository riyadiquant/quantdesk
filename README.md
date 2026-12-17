<p align="center">
  <img src="docs/icon-family.png" alt="QuantDesk Suite Brand Icons" width="460" />
</p>

<h1 align="center">QuantDesk Suite</h1>

<p align="center">
  <strong>Multi-Account MetaTrader 5 Monitoring, Remote Execution &amp; Verified Public Ledger Ecosystem</strong><br/>
  Built by <strong>Riyadiquant Software</strong> · Zero Cloud Hosting Fees · End-to-End AES-256-GCM Encrypted Pairing
</p>

<p align="center">
  <a href="https://github.com/riyadiquant/quantdesk/releases/latest">
    <img src="https://img.shields.io/github/v/release/riyadiquant/quantdesk?style=for-the-badge&color=D9AE5F&label=Latest%20Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Mobile.apk">
    <img src="https://img.shields.io/badge/Android-Download%20APK-24C98D?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK" />
  </a>
  <a href="https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Client-Setup.exe">
    <img src="https://img.shields.io/badge/Windows%20Client-Download%20EXE-1D4ED8?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows Client" />
  </a>
  <a href="https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Server-Setup.exe">
    <img src="https://img.shields.io/badge/Windows%20Server-Download%20EXE-111418?style=for-the-badge&logo=windows&logoColor=white" alt="Download Windows Server" />
  </a>
</p>

---

## Direct Downloads (v3.7.0 — Universal Cross-Platform & Premium Licensing)

| Application | Platform | Direct Download / Access | Role |
| :--- | :--- | :--- | :--- |
| **QuantDesk Server** | Windows 10 / 11 (x64) | [QuantDesk-Server-Setup.exe](https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Server-Setup.exe) | Host node installed on your MT5 PC/VPS |
| **QuantDesk Server** | Linux (x64 · Wine-MT5) | [AppImage](https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Server-Linux-x64.AppImage) · [.deb](https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Server-Linux-x64.deb) | Native Linux host node for Wine-MT5 VPS/desktops |
| **QuantDesk Client** | Windows 10 / 11 (x64) | [QuantDesk-Client-Setup.exe](https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Client-Setup.exe) | Lightweight native remote desk for Windows |
| **QuantDesk Client** | macOS 12+ (Apple Silicon & Intel) | [QuantDesk-Client-macOS-Universal.dmg](https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Client-macOS-Universal.dmg) | Universal native macOS remote monitoring desk |
| **QuantDesk Client** | Linux (x64) | [AppImage](https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Client-Linux-x64.AppImage) · [.deb](https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Client-Linux-x64.deb) | Native Linux remote monitoring desk |
| **QuantDesk Mobile** | Android 8.0+ | [QuantDesk-Mobile.apk](https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Mobile.apk) | Native Android app + 6 home-screen widgets |
| **QuantDesk Web Client** | Any OS / Browser (macOS, Linux, Windows, iPad) | Built into Server at `/web/` | Full desktop UI in any browser — zero install |
| **QuantDesk iOS** | iPhone / iPad (iOS 15+ Safari) | Built into Server at `/ios` | 2-tap Home Screen PWA — no App Store required |

> **Built-in Auto-Updates:** All desktop and mobile apps check GitHub Releases automatically (`riyadiquant/quantdesk`) with zero login required.

---

## Visual Overview

### Official Full-Feature Product Demo (93s Narrated Walkthrough)

<p align="center">
  <a href="https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Demo-Reels.mp4">
    <img src="docs/demo-preview.gif" alt="QuantDesk Suite Animated Demo Preview" width="320" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/riyadiquant/quantdesk/releases/latest/download/QuantDesk-Demo-Reels.mp4">
    <img src="https://img.shields.io/badge/%E2%96%B6%20Watch%20Full%20Narrated%20HD%20Demo-1080x1920%2060fps%20MP4-D9AE5F?style=for-the-badge&logo=youtube&logoColor=120E05" alt="Watch Full Narrated HD Demo MP4" />
  </a>
</p>

### Desktop Monitoring Desk — Obsidian Desk (Dark) & Swiss Ledger (Light)
<p align="center">
  <img src="docs/preview-desktop.jpg" alt="QuantDesk Desktop Interface" width="880" />
</p>

### Native Android App & 6 Home-Screen Widgets
<p align="center">
  <img src="docs/preview-android-widgets.jpg" alt="QuantDesk Android App and Widgets" width="880" />
</p>

---

## Key Capabilities

### 1. Unified Multi-Account MT5 Monitoring (Zero Cloud Server Cost)
- Monitor unlimited **Standard** and **Portable** MetaTrader 5 terminals from a single dashboard on Windows and Android.
- Automatic multi-route transport failover: **Local Wi-Fi LAN → Direct LAN → Tailscale VPN (WireGuard P2P) → Tailscale Funnel (Permanent HTTPS) / Cloudflare Named Tunnel**.
- **Tailscale + Custom Subdomain ($0/mo):** Set your own subdomain (e.g. `https://riyadiquant.<tailnet>.ts.net`) and enable **Tailscale Funnel** directly from QuantDesk Server — legal, unlimited private VPN access and permanent HTTPS Public Ledger with zero monthly hosting fees or domain purchases required.
- **Permanent 1-Time Pairing:** Pair Android via **Connect QR Code** or **Encrypted Link (`qdesk://v1....`)**, and pair Windows Client via AES-256-GCM encrypted link.
- **Official Verified Downloads:** Download links in the Server QR modal are strictly locked to official Riyadiquant routes (`Tailscale Funnel HTTPS`, `GitHub 24/7`, `Tailscale VPN`, `Wi-Fi LAN`).

### 2. Institutional Apache ECharts Analytics & Native PDF Reports
- **4-Mode Interactive ECharts Workspace** on a true time-proportional X-axis with hover crosshairs, zoomable timelines, and live Dark/Light theme synchronization:
  - `Balance & Equity` (real separate live equity vs balance curves)
  - `Growth %`
  - `Profit ($)`
  - `Drawdown %`
- **Resampled Multi-Timeframe Windows:** `Hours` (6h / 5m), `Day` (24h / 30m), `Week` (7d / 3h), `Month` (30d / daily), `Year` (12m / weekly), and `All`.
- **Performance by Period Table:** `Today`, `This Week`, `This Month`, `This Year` (Gain %, Net Profit, Trades, Win Rate).
- **Deep Breakdowns:** Monthly Gain (%) bar chart, Hourly (00–23) & Daily (Mon–Sun) P/L, Long vs Short head-to-head metrics, per-instrument Profit Factor & curves, Deposits/Withdrawals, Swaps/Commissions, Average Hold Duration, and EA vs Manual split.
- **Instant Native Vector PDF Export:** Zero browser dependencies — saves crisp A4 PDF reports directly to `Documents` (Windows) or `Downloads` (Android).

### 3. QuantDesk Public Ledger (Institutional Privacy-Controlled Sharing)
- Share any individual MT5 account via an institutional, responsive public portfolio page with your own **Custom Subdomain & Custom URL Slug** (`https://<your-name>.<tailnet>.ts.net/r/<your-slug>`) powered by self-hosted Apache ECharts (zero external CDN dependency; visitors do NOT need Tailscale!).
- **Full Dashboard Layout:** Account Info & Key Stats sidebar, 4-tab Interactive Chart (`Balance & Equity`, `Growth %`, `Profit`, `Drawdown %`) across 6 timeframes, Performance Periods table, Monthly Gain (%) bar chart, 5-tab Advanced Statistics (`Summary`, `Hourly`, `Daily`, `Instruments`, `Risk & Drawdown`), and tabbed Trading Activity (`Open Positions`, `Pending Orders`, `Trade History`).
- **Configurable Update Schedule:** `Auto every 1 Hour`, `Auto every 6 Hours`, `Auto every 24 Hours`, or `Manual Only (on button click)`.
- **Granular Public / Private Controls:** Hide dollar amounts (Balance, Equity, Profit, Deposits/Withdrawals) to show **Gain % & Drawdown % only**, mask account numbers, broker/server, lot sizes, symbols, open positions, pending orders, or deal history.

### 4. Connected Device Audit, Granular Permissions & Notification Ping Test
- View every Windows Client and Android device connected to your Server with device name, app type, IP address, and online status.
- Toggle per-device permissions in real time: **Server Access (Master Block)**, **Close Orders**, **Close All**, **Algo Control (EA)**, **Launch MT5**, and **Close MT5**.
- **Live Notification Ping Test:** Verify real-time Android alert delivery anytime with a 1-click **Ping Notification** button from QuantDesk Server or **Test Notification Ping** directly inside QuantDesk Mobile.

### 5. MT5 Installer, Auto-Portable Creator & 1-Click Auto-Setup
- Connect any existing Standard or Portable MetaTrader 5 installation on your Windows/Linux PC, or launch the built-in setup downloader.
- Clone any installed MT5 into a clean **Portable** multi-account instance with `/portable` shortcut and pre-installed bridge service.
- Rename terminal labels in place at any time.

---

## Quick Setup Guide (3 Minutes)

1. **Install & Open QuantDesk Server** on the Windows PC/VPS running your MetaTrader 5 terminals.
2. Open the **Auto-Setup & Guide** tab and click **Run Auto-Setup for All MT5** — this detects all Standard & Portable MT5 folders and installs `Quantdesk-MT5 Monitor bridge.ex5`.
3. Inside each MetaTrader 5 terminal (one-time step):
   - Press **`Ctrl + N`** to open **Navigator**
   - Expand **Services**
   - Right-click **`Quantdesk-MT5 Monitor bridge`** and click **Start** (green play arrow appears)

<p align="center">
  <img src="docs/mt5-navigator-service.png" alt="MT5 Navigator Services Quantdesk-MT5 Monitor bridge" width="290" />
</p>

4. Click **Dual QR & Links** at the bottom-left of QuantDesk Server:
   - Scan **Connect QR** from **QuantDesk Mobile**, or copy the encrypted **`qdesk://v1.`** link into **QuantDesk Client** / **QuantDesk Mobile**.

---

## Plans & Licensing (Per Server Device)

| Plan | Price | MT5 Terminal Folders | Activation |
| :--- | :--- | :--- | :--- |
| **Free Tier** | **$0** (Forever) | Up to **2 MT5 folders** per Server PC | Instant — zero sign-up required |
| **Premium Annual** | **$500 USD / year** | **Unlimited MT5 folders** (365 days) | 24/7 Automated USDT On-Chain Verification (TRC20 · Plasma $0 Fee · BEP20) |
| **Premium Lifetime** | **$1,000 USD** (One-Time) | **Unlimited MT5 folders FOREVER** | 24/7 Automated USDT On-Chain Verification (TRC20 · Plasma $0 Fee · BEP20) |

- Upgrade directly inside **QuantDesk Server → Riyadiquant Software** tab with instant Ed25519 cryptographic activation.
- Need assistance or an alternative payment method? Contact **Riyadiquant Software** via [WhatsApp (+62 896-0220-9814)](https://wa.me/6289602209814).

---

## License, Privacy, Terms & Risk Disclaimers

- **Publisher:** **Riyadiquant Software** (`© 2026 All Rights Reserved`) · Contact: `riyadiquant@gmail.com` / [WhatsApp (+62 896-0220-9814)](https://wa.me/6289602209814)
- **End-User License Agreement ([LICENSE](LICENSE)):** Proprietary Software — Free Tier permits up to 2 MT5 terminal folders per Server PC; Premium Annual ($500 USD) and Lifetime ($1,000 USD) licenses unlock unlimited MT5 folders per device (`Machine ID`). Redistribution, rebranding, license bypassing, or reverse-engineering is strictly prohibited.
- **Terms of Use & Non-Custodial Notice ([TERMS.md](TERMS.md)):**
  - **Software Tool Only:** QuantDesk Suite is strictly a local monitoring, analytics, and device-bridge tool. Riyadiquant Software is **NOT** a broker, financial advisor, investment manager, or fund custodian, never holds client funds, and provides zero trading signals or profit-generating Expert Advisors.
  - **Provided "AS IS" — No Warranty & Zero Financial Liability:** QuantDesk Suite is provided **"AS IS" and "AS AVAILABLE"** without warranty of any kind (express or implied), including uptime, latency, or real-time accuracy. Leverage trading carries extreme risk of total capital loss; Riyadiquant Software is not liable for any trading losses, Margin Calls, missed executions, slippage, or VPS/network outages.
  - **Compliance & Crypto Finality:** Verified USDT / digital license activations bound to a `Machine ID` are final and non-refundable. Users are solely responsible for broker selection and regulatory compliance in their own jurisdiction.
- **Privacy & Telemetry Policy ([PRIVACY.md](PRIVACY.md)):** Your MT5 credentials, balances, and trade history **never leave your own PC/devices**. QuantDesk Server only sends minimal anonymous device-hash telemetry (`Machine ID` SHA-256, hostname, OS, app version, MT5 folder count) for per-device license verification, 24-hour anti-tamper checks, and anti-replay protection.
- **Open-Source Attributions ([THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)):** Incorporates permissively licensed MIT / Apache-2.0 components (Tauri, Rust, React, Apache ECharts, MPAndroidChart, ZXing, `cloudflared`).
- **Trademark Notice:** *MetaTrader 5 (MT5)* and *MQL5* are registered trademarks of MetaQuotes Ltd. QuantDesk Suite is an independent software product by Riyadiquant Software and is not affiliated with, sponsored by, or endorsed by MetaQuotes Ltd. or any brokerage firm.

> This public repository hosts official release installers, legal disclosures, documentation, and auto-update metadata for QuantDesk Suite. Source code is proprietary and maintained privately.
