
Classic Font for YouTube

Reverts YouTube's newer font back to Roboto in Microsoft Edge, Chrome, and Safari (macOS).

Install (Edge & Chrome)

1. Download classic-font-for-youtube-1.0.zip from Releases.
2. Extract the .zip into a normal folder (not OneDrive).
3. Open edge://extensions (or chrome://extensions).
4. Turn on Developer mode.
5. Click Load unpacked and select the extracted folder.

Install (Safari on macOS)

Signing the extension with a free Apple ID keeps it permanently enabled in Safari without needing to re-enable Allow Unsigned Extensions every time Safari quits.
1. Install Xcode from the Mac App Store.
2. Open Xcode > Settings > Accounts and sign in with your Apple ID (free Personal Team works).
3. Download and extract classic-font-for-youtube-1.0.zip into a normal folder (like ~/Extensions/classic-font-for-youtube).
4. Open Terminal and run:bash
xcrun safari-web-extension-converter ~/Extensions/classic-font-for-youtube --macos-only
Use code with caution.
5. Follow the Terminal prompts to set a unique bundle identifier (e.g., com.yourname.classicfontyoutube), and wait for Xcode to open the generated project.
6. In Xcode's left sidebar, click the top-level Classic Font for YouTube project icon, then configure signing for both targets under TARGETS:
	• Select Classic Font for YouTube > Signing & Capabilities, check Automatically manage signing, and select your Personal Team from the Team dropdown.
	• Select Classic Font for YouTube Extension > Signing & Capabilities, check Automatically manage signing, and select the same Personal Team.
	• (If Xcode warns that the embedded binary certificate doesn't match the parent app, open the extension target's Build Settings tab, filter for Code Signing Identity, and set both Debug and Release to Apple Development.)
7. In the top menu bar, click Product > Archive.
8. When the Archives window opens, click Distribute App > Custom > Copy App, save Classic Font for YouTube.app to your Applications folder, and open it once to register the extension.
9. In Safari > Settings > Extensions, enable Classic Font for YouTube and allow it on youtube.com.
Note: macOS does not include Roboto by default, so install Roboto in Font Book or it will fall back to Arial.

Files

• manifest.json — extension setup
• styles.css — font override rules
• icon128.png — extension icon
