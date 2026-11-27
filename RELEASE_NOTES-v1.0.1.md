# Quantra POS Android v1.0.1 — Public Preview

**Version:** 1.0.1 (versionCode 2)
**Package:** com.aistudio.sales_inventory.qwrptz
**APK:** QuantraPOS-v1.0.1-release.apk
**Minimum Android:** 7.0 (API 24)

## What's new
- Configures the app's scheduled update checker to query the Cloudflare update manifest by default.
- Adds a stable Cloudflare download endpoint that handles Google Drive's executable-file confirmation and streams the APK to update clients.
- Preserves any saved update-manifest URL override.

## Download and updates
- Google Drive file: https://drive.google.com/file/d/1_FwbajnicHrPZzLtK7oV4XMNq5VdlXmP/view (Anyone with the link — Viewer).
- Update manifest: https://quantrapos-updates.kaelbuilds-apps.workers.dev/latest-release.
- APK stream: https://quantrapos-updates.kaelbuilds-apps.workers.dev/download.
- Worker health: https://quantrapos-updates.kaelbuilds-apps.workers.dev/health.

## Verification
- Release unit tests: passed.
- Gradle release build: successful.
- APK signature: APK Signature Scheme v2 verified.
- Cloudflare Worker tests: 8 passed, 0 failed.
- Live /health: HTTP 200.
- Live /latest-release: HTTP 200; versionCode 2, versionName 1.0.1, minSupportedVersionCode 1.
- Anonymous /download: HTTP 200; APK size and SHA-256 verified.
- Range download: HTTP 206; 64-byte range successfully returned.
- SHA-256: 026A62E7E9C52EC0C9BCC608F92D2B8E127887BD821763D331854D8A734524D1.

## Preview limitations
This build uses Firebase staging project quantra-pos-staging-20261102. Google Sign-In is confirmed working by the project owner. Firestore deployed security rules and App Check enforcement have not been independently audited. Gemini-powered requests remain unavailable until a secure server-side API key is configured. The launcher label remains “Sales & Inventory Tracker”.

Do not enter real customer, payment, or other sensitive business data. This is an evaluation preview, not a production-audited deployment.

The Android source repository remains private. This public repository distributes release artifacts only.
