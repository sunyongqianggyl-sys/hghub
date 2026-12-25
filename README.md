# HGhub Android ARM64 APK

This repository fetches the latest stable **officially signed** Android ARM64 APK from the upstream project [Minireel/HGhub](https://github.com/Minireel/HGhub).

## Build / download

1. Open **Actions**.
2. Select **Get HGhub Android ARM64 APK**.
3. Click **Run workflow**. Updating this workflow on the `main` branch also triggers it automatically.
4. Open the completed run and download the artifact named `HGhub-<version>-Android-ARM64`.

The workflow:
- Detects the latest stable upstream GitHub Release automatically.
- Downloads the upstream `_arm64.apk` asset without modifying it.
- Verifies the SHA-256 digest published by GitHub Releases and checks APK archive integrity.
- Uploads the verified APK as a 30-day workflow artifact.

## Important

This workflow **retrieves the upstream release APK; it does not rebuild or modify HGhub source code**. Using the official APK preserves the upstream signing identity and avoids generating a different random signing key on every run.

Your vivo X200 Pro uses ARM64, so choose the `_arm64.apk` artifact.

Upstream project and release notes: https://github.com/Minireel/HGhub/releases
