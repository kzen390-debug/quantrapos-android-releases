# Quantra POS — Android Public Preview

This repository distributes the signed Android APK only. The Android source repository remains private; no source code, signing keystore, passwords, Firebase service-account credentials, or private API keys are published here.

## Download

Open Releases and download QuantraPOS-v1.0-release.apk from the latest release. Verify the download against SHA256SUMS.txt.

## Important: staging preview

This is a public preview build connected to the Firebase staging project, not a production deployment. Do not use it for real customer records, payment information, or other sensitive business data.

- Google Sign-In: working, confirmed by the project owner.
- Firebase backend: staging project quantra-pos-staging-20261102.
- Firestore deployed rules and App Check enforcement: not independently audited as part of this release.
- Gemini-powered features: unavailable until a secure server-side API-key configuration is deployed.
- Android launcher label currently reads Sales & Inventory Tracker.

Use this build for evaluation and feedback only. A production release should follow a separate Firebase security review, data-isolation review, and end-to-end device test.

## Verification

- Package: com.aistudio.sales_inventory.qwrptz
- Version: 1.0 (version code 1)
- Minimum Android: API 24 (Android 7.0)
- Target Android: API 36
- APK signature: APK Signature Scheme v2 verified
- SHA-256: see SHA256SUMS.txt

No license for the application source is granted by this artifact-only repository.
