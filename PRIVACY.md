# Privacy Policy

**Last updated:** December 30, 2026
**Controller:** LexaVox
**Status:** LexaVox is in prelaunch testing (Android release candidate 1.0.7,
internal testing, United States). This policy describes that release
candidate. It will be updated, with a new date, before public release and
before any feature described as inactive below is enabled.

## Core principle
Free by default, private by design, offline whenever possible. Core
scanning, OCR, reading, narration, search, and translation (after a
language model is downloaded) run on your device. No account is required
for core reading. We do not sell user data and do not use document content
for ad targeting or model training.

## Your documents stay on your device
- Camera capture and photo import: images you select are processed locally
  with bundled Google ML Kit text recognition. App-owned staging copies are
  retained only for OCR and interrupted-scan recovery, then deleted after
  verified durable save (cleanup is retried on failure). Gallery originals
  remain owned by their provider.
- Recognized text, geometry, compressed per-page OCR, translations, and
  reader preferences are stored in app-private storage. Platform backup is
  disabled in the app manifest.
- No document upload is part of the active OCR, reading, narration,
  search, or translation flow in this release candidate. There is no cloud
  OCR, cloud translation, cloud text-to-speech, cloud speech recognition,
  or generative-AI processing of your documents in this build.

## Speech
- Narration uses a locally installed Android text-to-speech voice.
- Dictation uses Android on-device speech recognition (English, US) with
  microphone permission; no recording persistence is requested in the
  active reader. Provisioning an OS language pack is handled by your
  device vendor, separate from LexaVox.

## Network activity you initiate
- Translation models: selecting an additional language may download Google
  ML Kit model files. Translation itself then runs locally.
- Public-domain library: catalog/edition requests go to GitHub-hosted
  content. GitHub may receive request metadata such as your IP address and
  the edition path requested. Downloaded editions stay on your device.

## Embedded SDKs currently disabled
The release candidate contains code/libraries that are not active for live
use, disclosed here for transparency:
- **Advertising:** Google Mobile Ads and UMP consent code are embedded;
  live ad requests and app-open ads are disabled in the active reader. No
  ads interrupt reading, narration, scanning, or translation. Before
  advertising is enabled, this policy will be updated and consent flows
  provided where required; the ad provider may then collect device and
  usage data under its own policy.
- **Purchases:** RevenueCat and Google Play Billing code is present;
  purchases and restores are gated off in the current build. No
  subscription is offered. A planned one-time purchase to remove ads is
  not active; this policy will be updated before any purchase is enabled,
  and payment would be processed by Google Play, not by LexaVox directly.
- **Firebase:** Firebase modules (App/Core, Analytics, Crashlytics, Auth,
  Remote Config) are linked, with manifest flags deactivating analytics
  and disabling default Crashlytics/Firebase collection. There is no
  Firebase account, anonymous or otherwise, for core use, and no referral
  program. Runtime network verification is still pending, so we do not yet
  claim Firebase makes no requests; this section will be corrected to
  match verified behavior before release.

## What we do not collect in this build
No account credentials, no age-range or birthdate collection, no referral
codes or claims, no document content, and no sale of personal data.

## Permissions
Internet (model/library downloads), camera (capture), microphone
(dictation), media images/audio (import), notifications, vibration, audio
settings, and legacy storage on Android 12 and below. Some permissions
(e.g., advertising ID, billing, biometric, exact alarm) arrive transitively
from embedded SDKs listed above; each will be justified or removed before
release.

## Retention and deletion
On-device documents and settings remain until you delete them or uninstall
the app, which removes locally stored documents, scans, history, language
models, and settings. There is no LexaVox account to delete for core use in
this release candidate. For tester signup emails or other records you sent
us directly, request deletion at the contact below; we will confirm within
30 days.

## Children
LexaVox is intended for users 13 and older. We do not knowingly collect
personal data from children under 13; if we discover such data, we will
delete it promptly.

## Your rights
You may request access to, correction of, or deletion of personal data we
hold about you, and opt out of any sale of data (we do not sell data), by
contacting us below. We honor applicable privacy rights, including GDPR
and CCPA rights in their regions. Verification may be required.

## Security
Network requests use HTTPS/TLS. On-device storage uses OS sandboxing; you
are responsible for your device's security.

## Changes and contact
Material changes will be posted here with a new date before they take
effect. Privacy questions: [jason@lexavox.com](mailto:jason@lexavox.com)
