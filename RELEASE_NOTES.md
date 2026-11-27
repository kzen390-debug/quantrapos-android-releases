# Quantra POS Android v1.0.0 — Public Preview

This is a signed APK preview release built from the private Android source repository.

## Preview scope and cautions

- Uses the Firebase staging project quantra-pos-staging-20261102.
- Google Sign-In is working (confirmed by the project owner).
- Firestore deployed security rules and App Check enforcement were not independently audited for this publication.
- Do not enter real customer, payment, or sensitive business data.
- Gemini-powered requests are not available until a secure server-side API key is configured.
- The Android launcher label is currently Sales & Inventory Tracker.

This release is for evaluation only, not a production rollout.

## Build verification

- Package: com.aistudio.sales_inventory.qwrptz
- Version name/code: 1.0 / 1
- Min SDK: 24
- Target SDK: 36
- Unit tests: 6 passed, 0 failures
- Gradle release build: successful
- APK Signature Scheme v2: verified
- Release signing certificate fingerprints match the local signing checkpoint.
- APK SHA-256: 67755DD809D83635C80BD0BE74251840D51E802C30FDC6DF19933B4380FED337
- APK size: 43401784 bytes

The APK is attached to this GitHub Release. Verify it with SHA256SUMS.txt.
