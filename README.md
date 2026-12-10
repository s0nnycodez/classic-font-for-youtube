# Classic Font for YouTube

Reverts YouTube's newer font back to Roboto in Microsoft Edge, Chrome, and Safari (macOS).

## Install (Edge & Chrome)
1. Download `classic-font-for-youtube-1.0.zip` from **Releases**.
2. Extract the `.zip` into a normal folder (not OneDrive).
3. Open `edge://extensions` (or `chrome://extensions`).
4. Turn on **Developer mode**.
5. Click **Load unpacked** and select the extracted folder.

## Install (Safari on macOS)
1. Install **Xcode** from the Mac App Store.
2. Download and extract `classic-font-for-youtube-1.0.zip` into a normal folder (like `~/Extensions/classic-font-for-youtube`).
3. Open **Terminal** and run:
   ```bash
   xcrun safari-web-extension-converter ~/Extensions/classic-font-for-youtube --macos-only --no-open
   ```
4. Open the generated `.xcodeproj` in **Xcode** and click **Run** (if asked, choose **Sign to Run Locally**).
5. In **Safari** > **Settings** > **Advanced**, turn on **Show features for web developers**.
6. Click **Develop** > **Allow Unsigned Extensions**.
7. In **Safari** > **Settings** > **Extensions**, enable **Classic Font for YouTube** and allow it on `youtube.com`.

> Notes: Safari resets **Allow Unsigned Extensions** when you quit it. macOS does not include Roboto by default, so install Roboto in **Font Book** or it will fall back to Arial.

## Files
- `manifest.json` — extension setup
- `styles.css` — font override rules
- `icon128.png` — extension icon
