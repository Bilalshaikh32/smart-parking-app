# Smart Parking System

An Arduino Uno parking-lot prototype with a Flutter dashboard for Android.
The sketch reads four bay sensors and controls a model gate, LCD, and
traffic lights. The app receives updates over Bluetooth Classic SPP
(HC-05) and can request status or send gate commands. No cloud service is
required. This is not a production parking controller or a safety-rated gate.

| Start here | What you'll find |
| --- | --- |
| [Flutter app and wiring](smart_parking_app/README.md) | Setup, hardware pinout, serial protocol, and manual QA |
| [Arduino sketch](smart_parking_app/arduino/smart_parking_arduino.ino) | Slot debounce, vehicle sensors, model gate logic, and protocol |
| [Verification report](smart_parking_app/BUILD_REPORT.md) | What was tested and what still requires Android tooling or physical hardware |
| [GitHub Actions](https://github.com/Bilalshaikh32/smart-parking-app/actions) | Latest CI status and any artifacts from successful builds |

## Run the app checks

From a clone:

```sh
cd smart_parking_app
flutter --version
flutter pub get
flutter analyze
flutter test
```

See the [setup guide](smart_parking_app/README.md#1-requirements) for the Flutter
version, Android SDK, and hardware requirements. The tracked source is under
`smart_parking_app/`; the root ZIP is not used by these commands.
