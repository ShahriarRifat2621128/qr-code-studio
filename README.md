# QR Code Studio — Generate, Style & Scan QR Codes Offline

Create QR codes for links, WiFi, contacts, email, phone and SMS **100% locally** — nothing leaves your device, no sign-up, works offline.

**Live:** https://shahriarrifat2621128.github.io/qr-code-studio/

## Features
- 6 content types: Link/Text, WiFi (WPA/WEP/open, hidden network), Contact (vCard 3.0), Email (subject + body), Phone, SMS
- Pure-JavaScript QR encoder written for this app: byte mode (UTF-8, Bangla/emoji safe), versions 1–40, error correction L/M/Q/H, Reed–Solomon, automatic mask selection
- Live preview as you type, version/module/byte readout, capacity meter
- 8 matte color presets + custom foreground/background pickers, low-contrast warning
- Module shapes: square, rounded, dots; quiet-zone margin control
- Optional center logo (auto-raises error correction to H)
- Download PNG (256–2048 px) and SVG (print-ready), copy image or content to clipboard
- Scan a QR code from an image (BarcodeDetector where the browser supports it, with a clear fallback message)
- History saved in localStorage on your device only — restore or delete entries
- English UI, single offline HTML file, CSP `connect-src 'none'`, animated background capped at ~30 fps for phone battery

## Download
Browser live link above, or Android APK / Windows / Mac / Linux / ZIP from Releases — no login needed.

## Privacy
No tracking, no network calls. WiFi passwords and contacts you encode never leave your device; history is stored only in your browser.

MIT License · Built by Sm Munem Shahriar Rifat
