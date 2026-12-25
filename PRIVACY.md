# Kip Privacy Policy

**Last updated:** December 25, 2026  
**Applies to:** Kip for macOS, iPhone, and iPadOS (`ro.kip.app`)

Kip is engineered around a strict **100% On-Device · Zero Cloud** principle. We do not operate user accounts, cloud sync servers, analytics pipelines, advertising SDKs, or cross-app tracking.

## 1. Data Collected

**Data Not Collected.** Kip does not collect, transmit, sell, or share personal data, clipboard history, screenshots, voice notes, OCR text, or usage diagnostics with the developer or third parties.

## 2. On-Device Processing & Local Storage

- **Clipboard, Notes & Media:** Stored exclusively inside your device's local SwiftData SQLite database (and locally shared via Apple's App Group container `group.com.kip.app` between Kip, Kip Share Extension, Kip Keyboard, and Kip Widgets on iOS/iPadOS).
- **Vision OCR, Barcodes & Speech Recognition:** Text recognition (`VNRecognizeTextRequest`), barcode/QR detection (`VNDetectBarcodesRequest`), and offline voice dictation (`SFSpeechRecognizer`) run locally on your Apple device. No audio or images are uploaded to external AI services.
- **AES-256-GCM Private Vault:** Protected with hardware-backed keys via Apple Keychain and Touch ID / Face ID.
- **Optional Link Previews (Off by Default):** If you explicitly enable Link Previews in macOS Settings, Kip fetches page title metadata directly from the copied HTTPS URL without passing through any developer server.
- **Optional Local MCP Server (Off by Default):** Communicates strictly over a local POSIX `0600` Unix domain socket on the same Mac.

## 3. System Permissions

Screen Recording, Accessibility, Camera, Photo Library, Microphone, Speech Recognition, and Face ID / Touch ID permissions are requested only when you invoke the corresponding feature and can be revoked at any time in macOS System Settings or iOS Settings.

## 4. Purchases & Subscriptions

App Store payments, 3-day Free Trials, 3-day Billing Grace Periods, renewals, and refunds are processed exclusively by Apple via StoreKit 2. See the [Apple Privacy Policy](https://www.apple.com/legal/privacy/).

## 5. Managing & Deleting Your Data

You retain full control of your local archive at all times. You can delete individual clips, empty Trash, remove Private Vault entries, or uninstall Kip to remove all local data. For privacy questions, visit the [Kip Support Page](https://raresmihailcristea-cmyk.github.io/kip/support.html) or open a request on [GitHub Issues](https://github.com/raresmihailcristea-cmyk/kip/issues).
