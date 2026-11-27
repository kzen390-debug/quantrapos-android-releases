# Quantra POS Android v1.0.1

## Release notes
- Adds the Cloudflare-backed update manifest endpoint to the Android update checker.
- The scheduled update checker now uses the build-configured Worker URL by default while preserving an existing saved preference override.
- Publishes Google Drive APK download metadata through Cloudflare Worker.

## Evaluation preview cautions
- Uses Firebase staging project quantra-pos-staging-20261102.
- Google Sign-In is owner-confirmed working; the release certificate fingerprints match the registered values in the signing checkpoint.
- Firestore deployed security rules and App Check enforcement have not been independently audited.
- Do not enter real customer, payment, or sensitive business data.
- Gemini-powered requests remain unavailable until a secure server-side API key is configured.
- Launcher label remains Sales & Inventory Tracker.

This is an evaluation update, not a production-audited rollout.

Google Drive download: https://drive.google.com/file/d/1_FwbajnicHrPZzLtK7oV4XMNq5VdlXmP/view
Update manifest: https://quantrapos-updates.kaelbuilds-apps.workers.dev/latest-release
