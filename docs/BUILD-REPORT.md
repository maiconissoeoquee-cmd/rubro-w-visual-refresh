# Build report

- Input: ZIP of an existing compiled Android APK payload (not a Gradle source project).
- Package: `com.ryzeen2.antiban`.
- Resource-level visual refresh to RUBRO W crimson/burgundy/black.
- Custom visible avatar and launcher artwork replaced using requester-provided branding.
- Activity/window entry and exit transitions updated to slide + fade.
- `AndroidManifest.xml`: SHA-256 unchanged.
- `classes*.dex`: all 59 files SHA-256 compared and unchanged.
- ZIP structure/integrity and patched binary XML/ARSC chunks checked.
- JAR/v1 signature verified with `jarsigner`.
- Not verified: apksigner v2/v3, physical-device install, runtime behavior on device.
