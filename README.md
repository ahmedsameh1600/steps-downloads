# خطواتي / Steps — downloads

Steps is a walk tracker for Android: the day's steps and distance, the route on a map, and background tracking that keeps counting with the screen off. This repository carries the published APKs and nothing else; the source lives in a private repository.

## Downloads

Every build is on the [Releases](../../releases) page. The current one is the newest release at the top.

| Release | File | Notes |
| --- | --- | --- |
| 1.0 | `Steps-1.0.apk` | first build |

## Installing

1. Download the APK on the phone.
2. Android will ask to allow installing from this source the first time; allow it for the browser or file manager you downloaded with.
3. Open the file and install.

## What the build is

- Package: `com.goldenfalcon.steps`
- Version 1.0 (versionCode 1)
- minSdk 24, targetSdk 34
- SHA-256 of the 1.0 APK: `811ecc277f06c5ca73767bb1953738cdaf30c30d69c13d16309d6cc4f2e6bca7` (767,589 bytes)
- Signed with the app's own key: certificate SHA-256 `8dacbbee572411dd9486e75c5ee70f2726efcec11ade0c22d5c19101a4d6ae3c`

Steps asks for location and physical-activity permission, because that is what the step counter and the route need. It does not send anything off the phone.
