# Ad Inspiration Pro

**Local-first YouTube in-stream ad capture and 4K MP4 muxing utility for Windows and Chromium browsers.**

**Homepage & Pricing:** [adinspirationpro.vercel.app](https://adinspirationpro.vercel.app) &middot; **Guides:** [/blog](https://adinspirationpro.vercel.app/blog) &middot; **Latest Download:** [v2.5.0 Release](https://github.com/Dhruvraj01/ad_inspiration_pro/releases/tag/v2.5.0)

---

## Overview

**Ad Inspiration Pro** isolates commercial in-stream ads as they play on YouTube—separating sponsored ad assets from the underlying creator video—and muxes adaptive video and AAC audio streams locally on your Windows workstation using pre-bundled `FFmpeg`.

Because downloaded assets live strictly inside your local filesystem and companion communication is pinned to loopback `127.0.0.1`, creative swipe files remain under your direct control with zero cloud storage lock-in.

## Architecture & Security Model

- **Chrome MV3 Extension (`2_Chrome_Extension`):** Observes active YouTube player ad state, injects a non-intrusive *Obsidian Desk* capture HUD during ad playback, maintains a local **Session Ad Vault** for skipped/played ads, and binds strictly to the loopback companion with custom origin/header checks (`X-AdInspire-Client`).
- **Windows Companion Engine (`1_START_APP.exe`):** Threaded local Python service bound exclusively to `127.0.0.1:49152` with pre-bundled `bin/ffmpeg.exe` (`FFmpeg` 4K/1440p/1080p MP4 muxing), atomic trial accounting, monotonic clock protection, and path-traversal guards.
- **Offline RSA-2048 Hardware Licensing:** Every license purchase issues a hardware-bound RSA-2048 (`ADINSP1`) token tied to your local workstation fingerprint (`HWID-XXXXXXXX`), verified remotely once via Razorpay payment capture and validated locally offline thereafter.

## Installation (Windows 10 / Windows 11)

1. Download [**`YT_Ad_Inspiration_Pro.zip`** (`v2.5.0`)](https://github.com/Dhruvraj01/ad_inspiration_pro/releases/download/v2.5.0/YT_Ad_Inspiration_Pro.zip) directly from the [**Releases Page**](https://github.com/Dhruvraj01/ad_inspiration_pro/releases/tag/v2.5.0).
2. Extract the archive to a permanent folder (for example `C:\Tools\YT_Ad_Inspiration_Pro`). Keep `bin\ffmpeg.exe` alongside `1_START_APP.exe`.
3. Double-click **`1_START_APP.exe`** to start the silent background companion engine.
   > **Note on Windows SmartScreen:** Unsigned standalone executables trigger a standard SmartScreen prompt on first launch. Select **More info &rarr; Run anyway**.
4. Open `chrome://extensions` (or `edge://extensions`), enable **Developer mode**, click **Load unpacked**, and select **`2_Chrome_Extension`**.
5. Refresh any open YouTube tab and click **Save 4K MP4** when an ad plays.

### Upgrading an Existing Installation

1. Close the running background engine using **`STOP_APP.bat`**.
2. Replace `1_START_APP.exe`, `bin/`, and `2_Chrome_Extension/` with files from the new archive.
3. Click the **Reload** icon on `2_Chrome_Extension` in `chrome://extensions` and start `1_START_APP.exe`.
   - Your local configuration, download folder, remaining trials, and sealed license state are preserved automatically.

## Licensing Tiers (3 Free Trials Included)

Every new workstation includes **3 full-resolution 1080p/4K trial captures** before payment is required.

| Tier | Workstations | Daily (24h) | Monthly (30d) | Yearly (365d) |
| :--- | :--- | :--- | :--- | :--- |
| **Single Device** | 1 Windows PC | ₹29 | ₹199 | ₹1,499 |
| **Agency Pro** | 5 Windows PCs (1 shared ID) | ₹79 | ₹499 | ₹3,999 |

Pay via Razorpay directly inside the extension **License** tab (auto-unlocks on completion) or on [adinspirationpro.vercel.app](https://adinspirationpro.vercel.app) and paste your Razorpay Payment ID (`pay_...`) to bind your workstation.

## Package Integrity (`v2.5.0`)

Verify the archive checksum after download:

```powershell
Get-FileHash .\YT_Ad_Inspiration_Pro.zip -Algorithm SHA256
```

- **Asset:** `YT_Ad_Inspiration_Pro.zip` (`68,641,000` bytes)
- **SHA-256:** `244da3184e11436286311efaff0a363358e772d5eeac3412cc3bc73d2fa64765`

---

Maintained by **Dhruvraj Singh Tech** &middot; Strictly for internal creative research, editorial reference libraries, and fair-dealing inspiration workflows.
