# Quantra POS - Android Public Preview

This artifact-only repository distributes signed Android APK releases. The Android source repository remains private; no source code, signing keystore, passwords, Firebase service-account credentials, or private API keys are published here.

## Latest release: v1.0.1

- [Download APK from Google Drive](https://drive.google.com/file/d/1_FwbajnicHrPZzLtK7oV4XMNq5VdlXmP/view)
- [Download APK from GitHub Releases](https://github.com/kzen390-debug/quantrapos-android-releases/releases/tag/v1.0.1)
- [Check update manifest](https://quantrapos-updates.kaelbuilds-apps.workers.dev/latest-release)
- [Cloudflare health](https://quantrapos-updates.kaelbuilds-apps.workers.dev/health)

Version: 1.0.1 (version code 2)
Package: com.aistudio.sales_inventory.qwrptz
Minimum Android: API 24 (Android 7.0)
Target Android: API 36
APK size: 43,401,776 bytes
SHA-256: 026A62E7E9C52EC0C9BCC608F92D2B8E127887BD821763D331854D8A734524D1

## Important: staging preview

This build uses Firebase staging project quantra-pos-staging-20261102, not a production deployment. Google Sign-In is working, confirmed by the project owner. Firestore deployed rules and App Check enforcement have not been independently audited. Gemini-powered requests remain unavailable until a secure server-side API key is deployed. The launcher label currently reads Sales & Inventory Tracker.

Do not use real customer records, payment information, or other sensitive business data. This release is for evaluation and feedback only, not a production-audited rollout.

## Verification

- Gradle release build successful.
- Android unit tests passed.
- APK Signature Scheme v2 verified.
- Anonymous Google Drive download verified against the local SHA-256.
- Anonymous Cloudflare Worker download verified against the local SHA-256.
- See RELEASE-MANIFEST-v1.0.1.txt and PUBLIC-DOWNLOAD-VERIFICATION-v1.0.1.txt.

No license for the application source is granted by this artifact-only repository.
