# Privacy Policy & Device Telemetry Notice — QuantDesk Suite

**Effective Date:** December 18, 2026  
**Publisher / Data Controller:** Riyadiquant Software (`riyadiquant@gmail.com`)  
**Applies To:** QuantDesk Server (`v3.7.0+`), QuantDesk Client, QuantDesk Web Client, QuantDesk iOS PWA, and QuantDesk Mobile.

QuantDesk Suite is engineered with a **local-first, zero-custody architecture**. Your MetaTrader 5 trading data stays on your own hardware and private Tailscale/LAN connections. Below is a transparent breakdown of what remains strictly local versus what minimal technical metadata is processed for per-device software licensing.

---

## 1. Data That NEVER Leaves Your Hardware / Private Network

Riyadiquant Software **never receives, collects, views, stores, or has access to**:
- Your MetaTrader 5 broker login credentials, investor passwords, or trading passwords.
- Your brokerage balance, equity, profit/loss, open positions, pending orders, or deal history.
- Your Expert Advisors (`.ex5`), indicators, presets (`.set`), or PDF exports.
- Your AES-256-GCM pairing tokens or execution security PINs.
- **QuantDesk Public Ledger (`/r/<slug>`):** Public portfolio snapshots are stored and served directly from your own Server PC (e.g., via your own Tailscale Funnel or Cloudflare Tunnel). Riyadiquant Software does not host a central database of user trading results.

---

## 2. Minimal Data Processed for Licensing & Anti-Piracy

To enforce the **Free Tier** (up to 2 MT5 terminal folders per Server device) and validate **Premium Annual / Lifetime** cryptographic licenses (Ed25519), **QuantDesk Server** transmits minimal device metadata to our serverless Cloudflare Worker licensing endpoint (`quantdesk-license.riyadiquant.workers.dev`) upon startup, on manual refresh, and once every **24 hours**:

| Data Element | Description & Purpose |
| :--- | :--- |
| **`machine_id`** | A one-way SHA-256 cryptographic identifier (`QD-XXXX-XXXX-XXXX`) derived locally from your OS machine ID. Your underlying OS serial/GUID is **never transmitted** and cannot be reconstructed from this hash. |
| **Device Metadata** | Hostname (`host_name`), operating system name (`windows`/`linux`), QuantDesk Server version (`app_version`), and count of configured MT5 terminal folders (`terminals_count`). |
| **License & Payment Proof** | When upgrading or verifying an active license: your signed license token (`QDPREM-...`), and any payment reference you explicitly submit (`TxID` blockchain transaction hash for USDT TRC20 / Plasma / BEP20, or Trakteer Order ID / email). |

### How This Data Is Used
1. **Per-Device License Binding:** Ensuring each license unlocks the specific Server PC (`Machine ID`) it was activated for.
2. **Anti-Replay & Fraud Prevention:** Binding each verified blockchain `TxID` or Trakteer `order_id` permanently in Cloudflare KV (`USED_TXS`) so one payment cannot be claimed by multiple devices.
3. **Critical License Notices & Revocation:** Delivering administrative license status alerts inside the **Riyadiquant Software** tab and enforcing remote revocation in cases of payment reversal, tampering, or abuse.

---

## 3. Third-Party Services Interacted With

- **Cloudflare Workers & KV (`quantdesk-license.riyadiquant.workers.dev`):** Processes license validation requests over HTTPS TLS 1.3.
- **Public Blockchain RPC / Explorers (USDT Verification Only):** When you click **Verify USDT**, the Worker queries public TronGrid (TRC20), Plasma RPC, or BNB Smart Chain RPC solely to verify the `TxID` you submitted.
- **GitHub Releases API (`api.github.com/repos/riyadiquant/quantdesk/releases/latest`):** Checked by QuantDesk apps to display optional software update notifications.
- **Tailscale / Cloudflare Tunnel (User-Operated):** Optional networking tools installed and controlled directly under your own accounts.

---

## 4. Data Retention, Security & Your Rights

- **Zero Sale / Zero Ads:** Riyadiquant Software does **not** sell, rent, or share device identifiers or payment references with advertisers, data brokers, or unrelated third parties.
- **Retention:** Active device license records and claimed transaction hashes are retained in Cloudflare KV as long as needed to honor Lifetime/Annual license validity and prevent duplicate transaction claims.
- **Data Access / Deletion Requests:** You may request removal of your device record (`dev:<Machine ID>`) from our licensing directory at any time by contacting **Riyadiquant Software** via email (`riyadiquant@gmail.com`) or WhatsApp (`+62 896-0220-9814`). *(Note: Deleting an active license record will require re-verification if re-activated later.)*
