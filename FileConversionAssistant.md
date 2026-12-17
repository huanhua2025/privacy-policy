# Privacy Policy — File Conversion Assistant (Mac App Store Edition)

**Version:** 1.0
**Effective date:** December 17, 2026
**Applies to:** *File Conversion Assistant* distributed through the Mac App Store
**Publisher:** Jiang Xiao Qiang
**Contact:** ss0593@qq.com

---

## Summary

This app does not collect, upload, or sell any personal data. Your files are processed entirely on your own Mac, and the results stay wherever you choose to save them.

---

## 1. What We Do Not Do

- We do not require registration, sign-in, or any account.
- There is no analytics, no automatic crash reporting, no advertising, and no third-party tracking SDK.
- The app makes no network requests to our own or third-party servers and never uploads the contents of your files.
- It does not register a login item, inject Finder plugins or extensions, or read files unrelated to a conversion.

---

## 2. System Permissions and File Access (Mac App Store Sandboxed Build)

This app runs inside the macOS App Sandbox and can only access files and folders you explicitly give it.

- **File access:** Files and folders you drag into the app window, select in a file picker, or hand to the app through a Finder service are the only content the app can read. An output folder is written to only after you choose or authorize it. The app does not scan your disk or read unselected files.
- **No global input monitoring:** The Mac App Store build does not request Accessibility permission and does not monitor global keyboard or mouse events. It does not read keystrokes, record text you type in other apps, read window titles, or capture the screen.
- **Keyboard shortcuts:** If you use a shortcut registered with the system, the event is delivered by macOS solely to open the app's conversion panel; it is not logged or transmitted.

> Note: The non-sandboxed version downloaded directly from our website has different system permissions and features (for example, hold-a-modifier-plus-drag gestures). It has a separate privacy notice. This policy applies only to the Mac App Store build.

---

## 3. Data Stored on Your Mac

All of the following is kept in the app's local data folder on this Mac (the exact path is shown on the app's Settings page; in the Mac App Store build it lives inside the system-assigned sandbox container). It can be read only by you and by programs that already have permission to access that folder:

- `settings.json` — preferences: language, theme, trigger keys, default save location, free-conversion counter, and similar settings.
- `presets.json`, `profiles.json` — presets and toolbar profiles you created or changed.
- `history.json` — recent conversion records, including input and output file paths, timestamps, and results.
- `logs` — runtime logs: app behavior and failure reasons, which may include file names and paths.
- **Conversion results** — written to the output location you choose.
- **Temporary files** — intermediate files created during a conversion; deleted when the job finishes.

You can delete this data at any time: clear or disable conversion history in Settings, or delete the data folder above (uninstalling the app also removes everything in its sandbox container).

---

## 4. Bundled Third-Party Conversion Engines

To convert audio/video, office documents, e-books, archives, and other formats, the app bundles the following open-source programs with the app: **FFmpeg**, **7-Zip**, **rhwp**, **LibreOffice**, and **Eclipse Temurin JRE**.

- They run as separate local processes and receive only file paths and conversion arguments from the app. The app does not use them to transmit your files or any personal data over the network.
- These programs are part of the app bundle; the app does not download or install any executable content at runtime.
- The Mac App Store build does not include Pandoc, calibre, H2Orestart, or other GPL components, and does not call or distribute Ghostscript.
- Licenses and attributions for open-source components are available in the app under **About → Third-Party Components** and in the license files bundled with the app.

---

## 5. Purchases and Licensing

- The Pro unlock is sold as an in-app purchase through the Apple App Store (StoreKit). Prices, orders, payment methods, and account information such as your Apple ID are handled entirely by Apple and are not accessible to this app.
- Through the system StoreKit interface, the app reads only two things: whether the current account owns the in-app purchase, and the localized price text returned by the store, so it can show the purchase button and unlock features.
- **Redeem Code** opens the App Store redemption sheet provided by the system. Redemption is handled by Apple; the app does not read your account or payment information.
- **Restore Purchases** uses StoreKit's sync capability (`AppStore.sync`), and Apple returns the purchase status for that account.
- The app does not store purchase receipts, payment information, or account identifiers on your device.
- When the store returns no result (for example, while offline), the app does not assume ownership and does not attempt to bypass purchase verification.

---

## 6. Data Sharing and Disclosure

- This app collects no personal data, so there is nothing to sell, rent, or share.
- Apart from App Store purchases/redemptions that you initiate (handled by Apple), the app does not transmit data to any third party.

---

## 7. Children's Privacy

This app collects no user data and has no accounts, social features, or user-generated content. It is suitable for users of all ages. We do not knowingly collect personal information from children.

---

## 8. Your Choices and Data Deletion

- You can clear conversion history in Settings or turn off "keep conversion history".
- Deleting the app's data folder or uninstalling the app removes all data the app left on this Mac.
- Because the app collects no data, there is no cloud data for which you need to request an export or deletion from the developer.

---

## 9. Changes to This Policy

If this policy changes, we will update this document and publish it with the new app version under **Settings → About**. Material changes to how data is handled will be explained in the app before they take effect.

---

## 10. Contact

For any privacy-related questions, please contact: **ss0593@qq.com**

---

*This app is a derivative work of the open-source project Filee (MIT License). Licenses and attributions for third-party components are available in the app under **Settings → About → Third-Party Components**.*
