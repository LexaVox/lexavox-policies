# Security Policy

**Last updated:** December 30, 2026

## Data security
- **On-device by default:** In the current prelaunch build, user content
  is processed and stored locally in app-private, OS-sandboxed storage;
  platform backup is disabled in the app manifest. We do not host user
  documents on public servers, and no cloud document processing is active.
- **Encryption in transit:** User-initiated network requests (translation-
  model downloads, public-domain library requests) use HTTPS/TLS.
- **Staging cleanup:** Temporary source photographs are deleted following
  successful OCR persistence (after recognized text and necessary metadata
  are durably saved), with cleanup retried on failure and staging retained
  only for interrupted-scan recovery.
- **Embedded SDKs:** Advertising (Google Mobile Ads/UMP), purchases
  (RevenueCat/Google Play Billing), and Firebase modules are embedded but
  disabled or gated off as disclosed in PRIVACY.md; security and privacy
  disclosures will be updated before any of them is enabled.

## User responsibility
- **Device security:** Secure your device with a passcode, biometrics, or
  other measures to prevent unauthorized access to stored history.
- **Backups:** You are responsible for backing up data you wish to keep;
  uninstalling the app removes its local data.

## Vulnerability reporting
If you discover a security vulnerability in LexaVox, please report it to
[jason@lexavox.com](mailto:jason@lexavox.com) with enough detail to
reproduce it. Please do not access other users' data or disrupt the
service while testing. We appreciate responsible disclosure.

## Privacy by design
- **Minimal data:** No account for core reading; no document upload in the
  current build; no sale of data; document content is not used for ad
  targeting or model training.
- **No unauthorized access:** We do not access your User Content; it stays
  on your device unless a future feature you explicitly enable says
  otherwise in an updated policy.
