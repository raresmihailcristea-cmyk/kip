# Kip Privacy Policy

**Last updated:** December 26, 2026  
**Applies to:** Kip for macOS, iPhone, iPadOS, Windows 10/11, and Android 10+ (`ro.kip.app` / `RaresCristea.KipClipboardCapture`)

Kip is engineered around a strict **100% On-Device · Zero Cloud** principle. We do not operate user accounts, cloud sync servers, analytics pipelines, advertising SDKs, or cross-app tracking.

## 1. Data Collected

**Data Not Collected.** Kip does not collect, transmit, sell, or share personal data, clipboard history, screenshots, voice notes, OCR text, or usage diagnostics with the developer or third parties.

## 2. On-Device Processing & Local Storage

- **Clipboard, Notes & Media:** Stored exclusively in local storage on your device (SwiftData SQLite & local App Group `group.com.kip.app` on Apple platforms; local SQLite FTS5 on Windows; local SQLite FTS4 on Android).
- **On-Device OCR, Barcodes & Speech Recognition:** Text recognition, barcode/QR scanning, and offline voice dictation execute strictly locally via Apple Vision & Speech (macOS/iOS/iPadOS), `Windows.Media.Ocr` & Windows Speech (Windows), and bundled on-device ML Kit & offline SpeechRecognizer (Android). No audio or images are uploaded to external AI services.
- **AES-256-GCM Private Vault:** Protected with hardware-backed keys via Apple Keychain + Touch ID / Face ID, Windows DPAPI + Windows Hello, or Android Keystore + BiometricPrompt.
- **Optional Link Previews (Off by Default):** If explicitly enabled in desktop Settings, Kip fetches page title metadata directly from the copied HTTPS URL without passing through any developer server.
- **Optional Local MCP Server (Off by Default on macOS & Windows):** Communicates strictly locally, read-only by default, with Private Vault entries excluded.

## 3. System Permissions

Screen Recording, Accessibility, Camera, Photo Library, Microphone, Speech Recognition, and Biometric permissions are requested only when you invoke the corresponding feature and can be revoked at any time in OS Settings.

## 4. Purchases & Subscriptions

Payments, 3-day Free Trials, 3-day Billing Grace Periods, renewals, and refunds are processed exclusively by [Apple](https://www.apple.com/legal/privacy/) (StoreKit 2), [Microsoft](https://privacy.microsoft.com/) (Microsoft Store), or [Google](https://policies.google.com/privacy) (Google Play Billing).

## 5. Managing & Deleting Your Data

You retain full control of your local archive at all times. Delete individual clips, empty Trash, remove Private Vault entries, or uninstall Kip to remove all local data. For privacy questions, visit the [Kip Support Page](https://raresmihailcristea-cmyk.github.io/kip/support.html) or open a request on [GitHub Issues](https://github.com/raresmihailcristea-cmyk/kip/issues).
