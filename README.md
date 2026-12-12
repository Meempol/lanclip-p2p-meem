# LanClip — Two-Way Wi-Fi Clipboard Sync (Phone ↔ Laptop)- By Meem

Sync copied **text and images** between your phone and laptop over your local Wi-Fi network — with zero cloud servers.

## Quickest Setup (Windows One-Click Installer)

1. Unzip `lanclip-sync.zip`.
2. Double-click **`install-lanclip.bat`**.
   - Automatically installs **Node.js LTS** (if missing), runs `npm install`, creates the silent background launcher, adds LanClip to **Windows Startup**, starts the bridge, copies the `extension/` folder path to your clipboard, and opens `chrome://extensions/`.
3. In Chrome, turn on **Developer mode** → click **Load unpacked** → press `Ctrl+V` and select the `extension` folder.
4. Click the **LanClip** icon in Chrome and scan the QR code with your phone on the same Wi-Fi!

---
## install LanClip-Sync-bymeem
Here's the full, simple guide to install and use **LanClip-Sync** on a Windows laptop and phone:

1. **Unzip the folder:**
Download `lanclip-sync.zip`, right-click it, and click **Extract All** on your Windows laptop.


2. **Add LanClip to Chrome:**
Open Chrome, go to `chrome://extensions/`, and turn ON **Developer mode** (top right). Click **Load unpacked**, select the **`extension`** folder inside `lanclip-sync`, and pin **LanClip** to your Chrome toolbar.


3. **Run the one-time setup:** Only needed once.
Click the **LanClip** icon in Chrome and click **Download & Install LanClip**. Click the downloaded **`LanClip-Setup.bat`** file once—it automatically installs everything your laptop needs. If Windows Firewall pops up, check **Private networks** and click **Allow**.


4. **Turn the server ON:**
Click the **LanClip** icon in Chrome, click **I ran it — Check Again** (if you still see the setup box), and click the green **Turn Server ON** button. Your QR code will appear.


5. **Scan the QR code on your phone:** Same Wi-Fi required.
Make sure your phone is on the same Wi-Fi as your laptop, open your phone's camera, and scan the QR code to open the LanClip page.


6. **Copy, paste, and turn OFF when done:**
Send text or images from your phone and press `Ctrl+V` on your laptop to paste them—or copy on your laptop to see them live on your phone. When you're finished, click the red **Turn Server OFF** button in Chrome to stop the server and clear all Recent Clips.


**Sharing with friends:** You only need to send them the **`extension`** folder—when they add it to Chrome, the popup will guide them through clicking **Download & Install LanClip** automatically.

## Project Structure

```text
lanclip-sync/
├── server/                 # Local Node.js bridge (HTTP + WebSocket + Windows OS clipboard watcher)
│   ├── server.js
│   ├── clipboard-watcher.js
│   ├── package.json
│   └── public/index.html   # Mobile Web UI (open via QR code on phone)
└── extension/              # Chrome Extension (Manifest V3)
    ├── manifest.json
    ├── background.js
    ├── offscreen.html
    ├── offscreen.js
    ├── content.js
    ├── popup.html
    ├── popup.css
    ├── popup.js
    └── icons/
```

---

## 1. Start the Local Node.js Bridge

Open a terminal in `lanclip-sync/server`:

```bash
npm install
npm start
```

On startup, the server prints:
- Your laptop's **Local Wi-Fi URL** (e.g., `http://192.168.1.42:3030`)
- A **6-digit Pairing PIN** (saved automatically to `.lanclip-token`, or set your own with `LANCLIP_TOKEN=123456 npm start`)

> **Windows Firewall (First Run Only):** If Windows Defender Firewall prompts you when starting Node.js, allow access on **Private networks** only (leave Public unchecked) so your phone can reach port `3030` over home Wi-Fi.

---

## 2. Load the Chrome Extension

1. Open `chrome://extensions/` in Chrome.
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked** and select the `lanclip-sync/extension` folder.
4. Pin **LanClip** to your Chrome toolbar and click its icon.
5. You'll see a live **Connected** badge, your **QR code**, and your clipboard history.

---

## 3. Connect Your Phone (2 Ways)

### Option A: Mobile Web UI (Works on iPhone & Android)
1. Click the **LanClip** icon in Chrome on your laptop.
2. Scan the **QR code** with your phone camera (on the same Wi-Fi).
3. Paste text or pick/paste an image and tap **Send to Laptop** — it lands straight in your laptop clipboard and Chrome extension history.
4. Any text or screenshot you copy on your laptop appears live in the phone feed.

### Option B: iPhone Back Tap Shortcuts (Fastest, Zero Browser Needed)

#### Shortcut 1 — **Send Clipboard to Laptop (Push)**
1. Open the **Shortcuts** app on iPhone → tap **+**.
2. Add action: **Get Clipboard**.
3. Add action: **Get Contents of URL**:
   - **URL**: `http://<YOUR-LAPTOP-IP>:3030/clip?token=<YOUR-PIN>`
   - **Method**: `POST`
   - **Request Body**: `File` → select `Clipboard`
4. Name it **Send to Laptop**.
5. Optional: Go to **Settings → Accessibility → Touch → Back Tap → Double Tap** and choose **Send to Laptop**.

#### Shortcut 2 — **Get Clipboard from Laptop (Pull)**
1. Open **Shortcuts** → tap **+**.
2. Add action: **Get Contents of URL**:
   - **URL**: `http://<YOUR-LAPTOP-IP>:3030/latest?token=<YOUR-PIN>`
   - **Method**: `GET`
3. Add action: **Copy to Clipboard** (input: `Contents of URL`).
4. Name it **Pull from Laptop** and bind it to **Triple Back Tap** or a Lock Screen widget.

---

## Useful Endpoints

| Endpoint | Method | Purpose |
| :--- | :--- | :--- |
| `/clip?token=<PIN>` | `POST` | Send text (`text/plain` or JSON) or image (`image/*` binary or JSON data URL) |
| `/latest?token=<PIN>` | `GET` | Returns the latest clip as raw `text/plain` or raw `image/png` (ideal for iOS Shortcuts) |
| `/history?token=<PIN>` | `GET` | Returns JSON array of the last 25 synced clips |
| `/info` | `GET` | Localhost-only metadata (LAN IP, QR code, pairing PIN) used by the Chrome extension |

## Troubleshooting

- **Phone can't connect to `http://192.168.x.x:3030`:** Verify both devices are on the same Wi-Fi (not a guest network with AP isolation) and allow TCP port `3030` in Windows Defender Firewall for Private networks.
- **OS clipboard sync on macOS/Linux:** The built-in `clipboard-watcher.js` supports Windows PowerShell natively (both text and images) and macOS (`pbpaste`/`pbcopy` for text). On Linux, Chrome-tab copying still works through the extension.
