# RUBRO W — visual refresh for Android

Resource-only reskin of the Android APK supplied by the project owner. The requested RUBRO W identity uses blood red, burgundy and black, with a custom crown avatar, supplied RUBRO CHEATS artwork, and slide/fade activity transitions.

## What changed

- Visible app title/identity changed to **RUBRO W**.
- Replaced the old custom avatar artwork with a RUBRO W crown/monogram and replaced the launcher icon with the supplied RUBRO CHEATS artwork.
- Recolored custom interface accents, status/active states and theme colors to crimson, burgundy and black.
- Added vertical slide + fade transitions for opening and closing activities/popups.

## What did not change

The uploaded ZIP was an already-compiled APK payload, not an Android Studio/Gradle source project. It contains `AndroidManifest.xml`, `resources.arsc`, binary XML resources, 59 `classes*.dex` files and native libraries. No Java/Kotlin source project was present.

This refresh edits compiled resources only. All 59 DEX files were verified byte-for-byte unchanged. The manifest and native libraries were also left unchanged, so the existing program logic and package identity were not rewritten.

Third-party AndroidX, Material Components, Shizuku and related library resources/notices were retained. Their licenses and attribution requirements continue to apply; this project does not claim ownership of them.

## Reproduce the resource patch

`patch_apk.py.gz` is the Python resource patcher. Decompress it first:

```bash
gzip -d patch_apk.py.gz
python -m pip install -r requirements.txt
python patch_apk.py --input ORIGINAL.zip --logo rubro-cheats-logo.png --work build/unpacked --output build/RUBRO-W-UNSIGNED.apk
```

Supply the original APK payload ZIP and the RUBRO artwork file yourself. The resulting APK is unsigned.

For a modern Android release, sign and verify with Android SDK Build Tools:

```bash
apksigner sign --ks rubro-w-release.jks --out build/RUBRO-W.apk build/RUBRO-W-UNSIGNED.apk
apksigner verify --verbose --print-certs build/RUBRO-W.apk
```

## Build verification and caveats

The candidate APK distributed separately in this chat passed ZIP integrity checks, binary-resource chunk checks and JAR/v1 signature verification. A manifest/Dex comparison confirmed the manifest plus all 59 DEX files are unchanged. It was not install-tested on a physical device, and modern v2/v3 APK signing verification was not available in the build environment. Treat it as a candidate build until installed and tested on the target Android version.

The candidate has a new signing identity. Android cannot update an existing installation signed with a different key. Back up app data before uninstalling an older build to install this one.

## Files

- `patch_apk.py.gz` — compressed patcher source.
- `requirements.txt` — Python dependencies.
- `NOTICE.md` — third-party license/attribution note.
- `docs/BUILD-REPORT.md` — specific validation scope.

The ready-to-install candidate APK and private signing keystore are distributed separately from this public source repository. Never commit a `.jks`, `.keystore`, password or private key.
