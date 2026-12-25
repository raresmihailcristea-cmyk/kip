# Kip Accessibility & Regulatory Compliance

## Accessibility Statement (EAA / EN 301 549 Chapter 11 / WCAG 2.1 AA)

Kip is built natively with SwiftUI and AppKit on macOS, iPhone, and iPadOS, supporting:

- **VoiceOver** semantic labels, hints, and grouped interactive cards across Archive, Inspector, Capture, and Paywall views.
- **Dynamic Type / Larger Text** scalable typography (`KipType`) and adaptive layouts.
- **Dark Interface & Sufficient Contrast** (WCAG 2.1 AA verified across both Swiss Archival Editorial and Precision Obsidian visual registers).
- **Differentiate Without Color Alone** using monospaced catalog stamps (`TXT`, `COD`, `URL`, `IMG`, `CLR`), SF Symbols, and explicit checkmarks.
- **Reduced Motion** compliance (`@Environment(\.accessibilityReduceMotion)`).
- **Full Keyboard Navigation** on macOS and iPadOS (`⌘⇧V`, `⌘1…⌘9`, `⌘,`, `⌘N`, `⌘⇧R`, `⌘⌥⇧4`, `⌘⌥⇧O`, `Esc`).

## AI Transparency (EU AI Act Article 50)

Kip uses deterministic, on-device Apple system frameworks (Apple Vision for OCR/barcodes and Apple Speech for offline dictation). Kip does not integrate external generative LLM APIs or generate synthetic media, and users review all extracted text and screenshots directly before saving or exporting.

## EU GPSR & Digital Services Act (DSA)

For product safety, accessibility, or regulatory inquiries under Regulation (EU) 2023/988 (GPSR) and Regulation (EU) 2022/2065 (DSA), please contact the developer via the [Kip Support Page](https://raresmihailcristea-cmyk.github.io/kip/support.html).
