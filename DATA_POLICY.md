# Data Policy

**Last updated:** December 30, 2026

This summarizes how LexaVox handles data in the current prelaunch Android
release candidate. The Privacy Policy (PRIVACY.md) controls if this
summary and that policy differ.

## Data types
- **User Content:** Images, audio, and text you scan, import, or generate.
  Processed and stored on your device in the current build.
- **No account data:** Core reading requires no account; no credentials,
  age range, or birthdate are collected in this build.
- **No referral data:** There is no referral program.
- **Network metadata:** Only for activity you initiate — Google ML Kit
  translation-model downloads, and GitHub-hosted public-domain library
  requests (GitHub may receive your IP address and the edition path).

## Storage
- **On-device:** History, scanned pages, recognized text, translations,
  and settings are stored in app-private storage; platform backup is
  disabled in the app manifest. Staging copies used for OCR/interrupted-
  scan recovery are deleted after verified durable save.
- **Cloud:** No document upload, cloud OCR/translation/TTS/STT, or
  generative-AI processing is active in this build. Optional future cloud
  features would require explicit choice and an updated policy first.

## Embedded SDKs currently disabled
Google Mobile Ads/UMP (live ads disabled), RevenueCat/Google Play Billing
(purchases gated off; no subscription offered), and Firebase modules
(analytics deactivated and default collection disabled in the manifest;
runtime network verification pending — see PRIVACY.md). This policy will
be updated before advertising, purchases, analytics, or cloud features are
enabled.

## Retention and deletion
User Content remains on your device until you delete it or uninstall the
app, which removes local documents, scans, history, models, and settings.
There is no LexaVox account to delete for core use. For records you sent
us directly (e.g., tester signup email), request deletion at
[jason@lexavox.com](mailto:jason@lexavox.com).

## Training and sharing
- **No training:** We do not use your User Content to train AI models.
- **No sale:** We do not sell your data, and document content is not used
  for ad targeting.
- **Sharing:** Only the user-initiated network activity above, plus any
  future feature you explicitly enable after an updated policy.
