<div align="center">
  <img src="docs/architecture.svg" width="100%" alt="AdShield Pro MV3 Architecture" />
  <h1>AdShield Pro — Chrome Manifest V3 Blocker</h1>
  <p><strong>Fast Chrome Manifest V3 ad &amp; tracker blocker combining <code>DeclarativeNetRequest</code> network rules with cosmetic DOM filtering.</strong></p>

  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License: MIT" /></a>
    <img src="https://img.shields.io/badge/Manifest-V3-10b981?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Manifest V3" />
    <img src="https://img.shields.io/badge/DNR_Rules-216_Verified-2563EB?style=for-the-badge" alt="216 DNR Rules" />
    <img src="https://img.shields.io/badge/Telemetry-Zero_Tracking-05070B?style=for-the-badge" alt="Zero Tracking" />
    <a href="https://github.com/mradityasonicse/adshield-chrome-extension/stargazers"><img src="https://img.shields.io/github/stars/mradityasonicse/adshield-chrome-extension?style=for-the-badge&color=2563eb" alt="GitHub Stars" /></a>
  </p>
</div>

---

## Live Preview

<div align="center">
  <img src="screenshot.png" width="100%" alt="AdShield Pro Live Preview" />
</div>

---

## Architecture

```mermaid
flowchart LR
    Req["Browser Network Request"] --> DNR["chrome.declarativeNetRequest (216 Rules)"]
    DNR -->|Match| Block["Blocked at Network Layer"]
    DNR -->|Allow| DOM["content/cosmetic.css + content/content.js (document_start)"]
    DOM --> UI["Popup Counter &amp; Options Whitelist (chrome.storage)"]
```

### Core Components

| Component | Path | Responsibility |
| :--- | :--- | :--- |
| **Manifest V3 Config** | `manifest.json` | Declares `declarativeNetRequest`, `storage`, `activeTab`, `tabs`, and `ruleset_1` |
| **Network Ruleset** | `rules/rules.json` | 216 validated `DeclarativeNetRequest` rules generated via `rules/generate_rules.py` |
| **Background Worker** | `background/background.js` | Service worker managing rule feedback counters and site toggle state |
| **Cosmetic Filter** | `content/cosmetic.css`, `content/content.js` | `document_start` element hiding, video ad auto-skip, and anti-adblock shield |
| **Popup & Options** | `popup/`, `options/` | Per-site protection toggle, blocked counters, and allowlist management |

---

## Installation (Load Unpacked in 30 Seconds)

1. Clone or download this repository:
   ```bash
   git clone https://github.com/mradityasonicse/adshield-chrome-extension.git
   ```
2. Open Chrome and navigate to `chrome://extensions`.
3. Toggle **Developer mode** on (top-right).
4. Click **Load unpacked** and select the `adshield-chrome-extension` folder.

---

## Verification & Privacy

Run the built-in Node verification suite (checks manifest icons, all 216 DNR rules, and JS syntax):

```bash
node test/verify_extension.js
```

Zero data leaves your browser. Read the full policy in [PRIVACY.md](PRIVACY.md).

---

## License

MIT © [Aditya Soni](https://github.com/mradityasonicse)
