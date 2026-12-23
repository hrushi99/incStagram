# Build from source

This guide explains how to build stillframe yourself. Building from source lets
you inspect the patches and avoid trusting a prebuilt APK.

## Requirements

- JDK 21 and the Android SDK (`ANDROID_HOME` set, build-tools installed)
- A GitHub token with the `read:packages` scope, used to fetch the patcher
  dependency. If the [GitHub CLI](https://cli.github.com/) is signed in,
  `build.sh` uses its token on its own. Otherwise export `GITHUB_TOKEN`, or add it
  to `~/.gradle/gradle.properties`:
  ```properties
  gpr.user=<your-github-username>
  gpr.key=<token-with-read:packages>
  ```
- A supported Instagram APK (arm64-v8a from a trusted source such as APKMirror)

## Steps

1. Clone the repository.
   ```sh
   git clone https://github.com/hrushi99/incStagram.git
   cd incStagram
   ```

2. Build and apply the patches to your Instagram APK.
   ```sh
   ./build.sh instagram.apk
   ```
   Add `--clone` to install alongside a stock Instagram, and `--install` to push
   to a connected device:
   ```sh
   ./build.sh instagram.apk --clone --install
   ```

3. Install the signed result (if you did not pass `--install`).
   ```sh
   adb install -r incstagram.apk
   ```

For GitHub releases, upload the side-by-side build as `incstagram.apk`. If you also publish the standard build, upload it as `incstagram-standard.apk` so the updater selects the matching package.

## Development on a phone

Build and install **stillframe Dev** with `--dev --install`.

```sh
./build.sh instagram.apk --dev --install
```

`--dev` produces `incstagram-dev.apk` with the package
`com.instagram.android.stillframe.dev` and its own app data and sign-in session.
Use a dedicated Instagram test account and keep the same signing key across
builds so `adb install -r` preserves the session. Add `--debug` for the optional
ADB debug bridge. Update the development app by rebuilding with `--dev`.

## Signing

The bundle is signed during the build. Set `STILLFRAME_KEYSTORE_PASS` (and
optionally `STILLFRAME_KEY_PASS`) to sign with `stillframe.keystore`;
otherwise a throwaway keystore is generated. Do not commit your keystore, and
keep the same one to reinstall without losing app data.

## Notes

- Only use APKs from trusted sources.
- Patches are fingerprint-based, so a new Instagram version usually only needs a
  rebuild.
- If the build fails, check open issues or create a bug report.
- [How it works](HOW_IT_WORKS.md) describes each patch and the project structure.
