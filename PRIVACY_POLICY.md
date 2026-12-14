# Privacy Policy for My Diary - Journal with Lock (Journey)

**Effective Date: December 14, 2026**

My Diary - Journal with Lock ("Journey", "we", "us", or "our"), crafted by GDX AI Labs, is a private daily journal, notes, mood tracker, and planner application. We believe your personal reflections are sacred, and we are committed to protecting your privacy while keeping your personal data strictly under your control.

## 1. Local-First Data Storage
Journey operates on a **local-first** architecture:
* **On-Device Storage**: All journal entries, drafts, favorites, tags, mood records, notes, planner tasks, attached photos, custom wallpapers, cover images, voice note audio files, and PIN lock settings are stored directly in local storage on your device.
* **No Developer Servers**: We do not host central servers or external databases containing your private diary content. We cannot access, inspect, analyze, or share your memories under any circumstances.

## 2. Optional Google Drive Cloud Backup & Restore
To help protect your diary from device loss or upgrades, Journey offers optional Google Drive Cloud Backup & Restore:
* **Restricted AppData Scope (`drive.appdata`)**: When you explicitly connect your Google account, Journey requests only the restricted `drive.appdata` scope, which stores encrypted/compressed backup archives in a hidden, app-isolated folder inside your personal Google Drive.
* **Total Isolation**: Journey cannot read, view, modify, or access any of your other personal Google Drive files, documents, or photos.
* **User Control**: Cloud sync runs only when you sign in and enable a backup schedule (or trigger manual backup/restore). You can disconnect your account at any time from the Cloud Backup settings screen.

## 3. Permissions & Minimal Device Usage
Journey requests device permissions only when needed for features you choose to use:
* **Microphone & Audio Recordings (`RECORD_AUDIO`)**: Used solely when you dictate live speech-to-text or intentionally record an in-app voice note. Voice note audio clips stay strictly local on your device (and inside your optional user-initiated Google Drive AppData/ZIP backups); we never transmit or upload your voice recordings to developer servers.
* **Photos & Media**: Accessed only when you choose to attach photos to entries, crop a profile/cover picture, or select a custom gallery wallpaper. We never scan your photo library in the background.
* **Biometrics / Fingerprint**: Managed exclusively through Android Biometric hardware APIs (`BiometricPrompt`). Biometric credentials never leave your device's secure hardware module.
* **Notifications & Exact Alarms**: Used solely to deliver optional local reminders you configure (such as daily journaling prompts, streak protection, or planner tasks) without push server tracking.

## 4. Advertising (Google AdMob) & Privacy Consent (GDPR / UMP)
To offer Journey free to everyone without intrusive banner clutter:
* **AdMob Formats**: Free users may see occasional, cooldown-protected Interstitial ads, card-matched Native Advanced ads, and voluntary opt-in Rewarded Video ads (used to unlock temporary 7-day studio themes/wallpapers or custom gallery wallpapers).
* **Personalized & Non-Personalized Ads**: Google Mobile Ads (AdMob) and its advertising partners may collect device identifiers (such as Android Advertising ID / `AD_ID`), IP-based coarse location, and ad interaction diagnostics to serve **Personalized** or **Non-Personalized** ads, subject to your consent choices and regional laws. Learn more at [Google's Privacy & Terms](https://policies.google.com/technologies/partner-sites).
* **EEA / UK Consent Controls (Google UMP)**: Users in the EEA, UK, and Switzerland are presented with Google's User Messaging Platform (UMP) consent dialog on launch and can update or withdraw consent anytime via **Profile > Ad Privacy Settings**.
* **Ad-Free Subscription**: Users with an active Journey Ad-Free subscription experience zero advertisements across the entire app.

## 5. In-App Purchases & Subscriptions
Optional Ad-Free subscriptions are processed securely through **Google Play Billing**. Journey never receives, accesses, or stores your credit card, UPI, or banking details—only verifying your subscription entitlement locally with offline cache support.

## 6. Analytics, Crash Reporting & Fonts
* **Firebase Analytics & Crashlytics**: We use Firebase Crashlytics (anonymous stack traces, OS/device model diagnostics) and Firebase Analytics (non-personal feature health & funnel metrics) to improve stability across devices. No journal text, mood content, notes, tasks, audio transcripts, or personal photos are ever included in analytics or crash logs.
* **Fonts & Optional Cloud Wallpapers**: Optional fonts (e.g., PDF script fonts for Japanese/Korean/Arabic/Thai) and curated ambient wallpapers are downloaded only when selected/needed and cached locally on your device.

## 7. Data Portability & Deletion
* **Full Portability**: You can export your entries anytime as formatted PDF documents, Annual Diary books, or complete offline ZIP backup files (`entries`, `notes`, `tasks`, `images`, `audio`, and `appearance settings`).
* **Deletion**: Deleting items in the app, clearing app storage, or uninstalling permanently removes local data from your device.

## 8. Children's Privacy
Journey does not knowingly collect personal information from children under the age of 13. If you believe a child has provided personal data through a connected third-party service, please contact us so we can assist.

## 9. Contact Us
If you have any questions or concerns regarding this Privacy Policy, please contact us at:
* **Email**: supportgdxai@gmail.com

---
*Last Updated: December 14, 2026*
