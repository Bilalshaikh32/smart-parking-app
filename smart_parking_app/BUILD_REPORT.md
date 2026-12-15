# Verification report

| Check | Result |
| --- | --- |
| Source audit | Reviewed the Arduino Uno sketch, Flutter serial parser and controller, dependency lockfile, Android Gradle settings and workflows. |
| Dart parser regression | Reproduced a `FormatException` before the fix with an oversized slot ID. Ran the same entry point with Dart 3.12.2 after the fix: oversized and out-of-range IDs were skipped, valid slots survived a malformed first token, and unknown packets stayed unknown. |
| Android/APK | **Not verified.** An APK build, installation, or real device run is not claimed. The app release build is configured with debug signing. |
| Arduino Uno compile, simulator and physical integration | **Not verified.** Timing, wiring and gate behavior in the [setup guide](README.md) are source-derived descriptions or manual QA steps, not measured results. |

## CI and reproducibility

The [existing build run](https://github.com/Bilalshaikh32/smart-parking-app/actions/runs/29967578384)
failed. Its workflow pinned Flutter 3.24 even though the lockfile requires
Dart 3.10 or later. It also attempted to upload a debug APK it did not build.
The updated build workflow pins Flutter 3.44.9 and Java 17, builds debug
and release artifacts separately, and treats missing output as an error.
Check the [Actions page](https://github.com/Bilalshaikh32/smart-parking-app/actions)
for an actual run result before downloading anything.

The separate tag-triggered release workflow was not run or changed. It
still uses the old Flutter pin and an APK upload path that omits the
`smart_parking_app/` directory. Do not use it to publish an APK without
fixing and verifying it.
