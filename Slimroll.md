# Slimroll Privacy Policy

**Effective Date: December 25, 2026**

Slimroll (the "App") is a photo and file cleanup tool that runs entirely on your device. It helps you find duplicate, similar, and low-quality photos and videos, as well as duplicate documents and audio files. We understand how important your photos, videos, and files are to you, so the core design principle of the App is: **your photos, videos, and files always stay on your device and are never uploaded to our servers.**

This policy explains how we handle information when you use the App. Please read it carefully before use.

---

## 1. Information We Collect

### 1.1 Information We Do Not Collect

- The App **requires no account registration**. We do not collect personal identifiers such as your name, phone number, email address, mailing address, location, contacts, or device identifiers (e.g., IDFA).
- The App **contains no third-party SDKs for advertising, analytics, crash reporting, or behavioral tracking**, and does not track your activity in other apps or on websites.
- The App **never uploads your photos, videos, documents, or audio to any server**.

### 1.2 Information Processed and Stored Only on Your Device

To provide its core features, the App reads or stores the following information locally on your device. This information **never leaves your device**:

| Type of Information | Purpose | Storage Location & Retention |
| --- | --- | --- |
| Photos and videos in your photo library | Analyzed on-device for duplicates, similar, and low-quality items; moved to "Recently Deleted" via system photo library APIs only after you confirm | No copies retained; analysis results are cached in the app sandbox and can be cleared in the App or deleted upon uninstall |
| Folders you explicitly authorize | Used for duplicate detection of documents and audio in folders you select via the system file picker | Only a security-scoped access bookmark is stored; you can revoke access in the App at any time |
| Scan results and document scan results | Display the statistics and groups from the last scan in the App | App sandbox Documents directory; overwritten by a new scan and deleted upon uninstall |
| Cleanup receipts (cleanup history) | Record item counts, space freed, and time of each cleanup for review and export | App sandbox Documents directory; can be deleted individually in the App and are deleted upon uninstall |
| Ignore list | Remembers photos, videos, or documents you chose to ignore so they are skipped in future scans | Local app preferences; can be managed or cleared in the App |
| App preferences | Appearance, language, low-quality sensitivity, weekly reminder toggle, onboarding status, etc. | Local app preferences; deleted upon uninstall |
| Runtime log | Records key events such as launch, scan, cleanup, ignore, and purchase for troubleshooting | `slimroll.log` in the app sandbox Documents directory; automatically truncated beyond 512KB; deleted upon uninstall |
| Pro unlock status | Caches purchase status locally to avoid repeated verification | Local app preferences; can be re-verified at any time via "Restore Purchases" |

### 1.3 In-App Purchases and Payment Information

The App offers a one-time, non-consumable Pro unlock through Apple App Store StoreKit. **Payments and transaction receipts are processed by Apple**; we never obtain your payment method, card number, or billing address. We only receive the verification result of whether the purchase has been completed, and transaction data is handled in accordance with [Apple's Privacy Policy](https://www.apple.com/legal/privacy/).

---

## 2. System Permissions

The App requests the following permissions only to the extent necessary for the corresponding features, and you can turn them off at any time in system Settings:

1. **Photo Library Read Access**: Compares duplicate, similar, and low-quality photos and videos on-device. If you have enabled "Optimize iPhone Storage" for iCloud Photos, the system may first download selected photos from iCloud to your device for analysis. This is iOS system behavior; the App does not upload photos to any server.
2. **Photo Library Write Access**: Moves photos you confirm for cleanup to "Recently Deleted" in the system photo library. Items in "Recently Deleted" are kept by the system for 30 days and can be restored at any time.
3. **Notification Access (optional)**: Used to send a local weekly cleanup reminder. Reminders are delivered via local system notifications and involve no remote push or network upload.
4. **File and Folder Access (optional)**: Granted only when you use the "Documents & Audio Duplicates" feature and actively select a folder through the system file picker. The App does not scan directories you have not explicitly selected.

Disabling these permissions will not cause the App to crash, but the corresponding features will be unavailable.

---

## 3. How We Share, Transfer, and Disclose Information

- **We do not sell, rent, trade, or share your personal information with any third party.**
- Exceptions:
  1. **Apple Services**: System services provided by Apple, such as in-app purchases and iCloud Photos sync, are governed by Apple's own privacy policy.
  2. **Feedback Emails You Initiate**: When you use the "Feedback" feature, the email content and diagnostic attachment are transmitted by your email provider to our recipient mailbox (see Section 4). This is triggered solely by you, and you can review and edit all content in the mail client before sending.
- We do not use your information for any purpose unrelated to the above, and we do not perform automated decision-making or user profiling.

---

## 4. Feedback Feature

"Feedback" is located in the App's Settings and **only produces data transmission when you actively tap and confirm sending**:

- **Recipient**: `ss0593@qq.com`
- **Email Content**: The subject (including the app version) and body are pre-filled, containing your own description plus the app version, system version, and device model.
- **Diagnostic Attachment** (`slimroll-diagnostics.txt`): Includes app version, system version, device model, appearance and sensitivity settings, Pro status, photo library scan summary (statistics only, such as photo/video counts and group counts), number of cleanup receipts and cumulative space freed, number of ignored items, the name of the folder selected for document duplicate detection and group count, and the runtime log (records of launch, scan, cleanup, ignore, and purchase events).
- **Not Included**: The contents of photos, videos, documents, or audio, nor their file names.
- **Sending Method**: The App opens the system mail client with a draft (or falls back to a `mailto:` link), and whether to send is entirely up to you. Once sent, the email is transmitted and stored via your email provider and the recipient's email service, and is used solely to diagnose and resolve the issue you reported.

---

## 5. Storage and Retention

- All data of the App is stored locally on your device (app sandbox and local preferences); **there is no user database on our servers**.
- The runtime log is automatically truncated when it exceeds 512KB, keeping only the most recent portion.
- You can delete cleanup receipts, manage the ignore list, and remove authorized folders in the App, or clear the App's data in system Settings.
- **Uninstalling the App deletes all data in the app sandbox** (including scan results, cleanup receipts, ignore list, runtime log, and preferences).

---

## 6. Your Rights

Because the App has no account and does not collect personal identifiers, you can exercise your rights directly as follows:

1. **Access and Correction**: Settings, cleanup history, and the ignore list can all be viewed and modified directly in the App.
2. **Deletion**: You can delete cleanup receipts and the ignore list in the App; uninstalling the App deletes all local data.
3. **Withdrawing Consent**: You can change or disable photo library access in iOS "Settings > Privacy & Security > Photos", turn off notifications in "Settings > Notifications", or remove authorized folders in the App.
4. **Inquiries and Complaints**: If you have questions about how feedback emails are handled, contact us via the details below, and we will respond and assist within a reasonable period.

---

## 7. Children's Privacy

The App is not directed to children under 14 and does not knowingly collect any personal information from children. Because the App collects no identifying information and all processing occurs on-device, if a guardian discovers that a child has sent us a feedback email containing personal information without consent, they may contact us at the email below to have it deleted.

---

## 8. Cross-Border Transfers

The App does not transfer your photos, videos, files, or personal information to servers outside your country. If you voluntarily send a feedback email, the email is transmitted and stored according to the locations of the email providers used by you and the recipient.

---

## 9. Updates to This Policy

We may update this policy to reflect feature changes or legal requirements. Updated policies will be published in the App and on this page with an effective date; for material changes, we will provide a prominent notice in the App. If you continue to use the App after the policy is updated, you accept the updated policy.

---

## 10. Contact Us

If you have any questions, comments, or suggestions about this Privacy Policy or how the App handles information, please contact us:

- **Email**: ss0593@qq.com
- You can also reach us through the "Settings > Feedback" feature in the App.

We will verify and respond to your message as soon as possible after receiving it.
