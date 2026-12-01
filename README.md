# Silent Studio

Android APK builder — build Android apps from your phone.

- **Play listing:** Silent Studio APK Builder
- **App label:** Silent Studio
- **Package:** `com.silentstudio.org`

## Current state

`v1.0.0` is the closed-test dummy build: a minimal app with a welcome
screen ("Silent Studio — APK Builder coming soon") so closed testers have
something real to open while the real builder is being developed.

## Build

Every push to `main` builds a signed release APK + AAB via GitHub Actions
(`.github/workflows/android-build.yml`) and publishes them on the GitHub
release `v<versionName>`.

## Signing

The release is signed with the shared production upload keystore
(`silent_production.keystore` — the same one SilentGram and Pak Sim Data
use). The keystore itself is **not** in this repo — it is stored as the
`SIGNING_KEYSTORE_BASE64` repo secret (along with
`SIGNING_STORE_PASSWORD`, `SIGNING_KEY_PASSWORD`, `SIGNING_KEY_ALIAS`).
The workflow builds unsigned, then signs APK + AAB in the
"Sign APK + AAB" step (SilentGram pattern: zipalign + apksigner for the
APK, jarsigner for the AAB).
