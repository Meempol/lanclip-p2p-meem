# LanClip P2P — Zero-Install Chrome Extension (Phone ↔ Laptop)

Sync copied **text and images** between your phone and laptop directly over **WebRTC Peer-to-Peer** — with **nothing to install on your laptop** (no Node.js, no Python, no scripts, no firewall rules).

## How It Works
- The **Chrome extension** and the **single-file mobile web app** (hosted free on GitHub Pages) use a 1-second PeerJS signaling handshake to find each other.
- Once connected, **WebRTC DataChannels** transfer your text and images **directly over your local Wi-Fi** (end-to-end encrypted with DTLS).
- Because GitHub Pages serves over **HTTPS**, 1-tap text and image copying works natively on iPhone Safari and Android Chrome.

---

## 1. Host the Phone Page on GitHub Pages (Free, 2 Minutes, One-Time)

1. Create a new public GitHub repository (for example, `lanclip-p2p`).
2. Upload **`mobile-web/index.html`** to the root of that repository.
3. Go to **Settings → Pages → Source: Deploy from a branch (`main` / `/root`) → Save**.
4. Copy your live HTTPS URL (e.g. `https://<your-username>.github.io/lanclip-p2p/`).

> Tip for sharing with friends: Before zipping the `extension/` folder for friends, set `DEFAULT_MOBILE_URL` at the top of `extension/popup.js` to your GitHub Pages URL—then your friends don't even have to enter a URL!

---

## 2. Load the Chrome Extension (Zero Laptop Install!)

1. Open `chrome://extensions/` in Chrome.
2. Turn ON **Developer mode** (top right).
3. Click **Load unpacked** and select the **`extension/`** folder.
4. Pin **LanClip P2P** to your Chrome toolbar and click its icon.
5. Paste your GitHub Pages URL once and click **Save**—your scannable **QR code** appears immediately.

---

## 3. Connect Your Phone & Sync

1. Scan the **QR code** in the Chrome extension popup with your phone camera.
2. Within ~1 second, both devices show **Connected (P2P)**.
3. **Phone → Laptop:** Paste text or pick/paste an image and tap **Send to Laptop**. It automatically copies to your laptop clipboard if a Chrome tab is active, and also stays in your LanClip popup history for 1-click re-copy.
4. **Laptop → Phone:** Copy any text inside Chrome (or right-click any text/image → **Send to Phone**, or click **Push Current Clipboard** in the popup) and it pops up live on your phone with a 1-tap **Copy** button!
