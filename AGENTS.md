# Codex instructions

## Project and architecture

Prompt Overlay is an Android teleprompter and local video editor prototype. The Android app uses Java and Gradle. Media, captions, and edit projects are handled on-device; imported videos come from the user's preferred camera. Read README.md, docs/APPROVED_SCOPE.md, and docs/VALIDATION.md before changing product behavior.

## Development setup

- Use JDK 17, Android SDK platform 36, and build-tools 36.0.0 with the checked-in Gradle wrapper.
- Set ANDROID_HOME or a local, untracked local.properties with sdk.dir.
- The README lists build, unit-test, lint, and emulator commands. Check current CI and device evidence before claiming any gate passed.
- Runtime dependencies include AndroidX Media3, Vosk, JNA, and Google ML Kit; retain their license notices and source restrictions.
- Never commit upload-signing key material, passwords, local.properties, private media, user documents, OCR output, or production app data.

## Current development state and release constraints

The current default-branch app configuration is Pro alpha 4, version code 40. The production package remains the Basic app; the debug build uses the separate Pro test package. The repository does not provide a production Pro checkout. Purchase, restore, entitlement handling, public privacy-policy updates, and Play disclosures are required before a Pro sales release.

Read docs/VALIDATION.md for known device and emulator gaps. It records that emulator export did not complete and that several editor behaviors still need real-device validation. Treat those notes as dated evidence and check current CI, GitHub branches, and device reports before relying on them.

Do not submit a debug APK to Google Play. Use the repository's configured release-signing environment variables and preserve the existing signing identity. Do not merge development branches or change release gates as part of routine documentation or synchronization.
