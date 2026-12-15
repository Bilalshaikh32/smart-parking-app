# Smart Parking System — Flutter Android App

An Android prototype designed to talk directly to an Arduino Uno over
**Bluetooth Classic SPP (HC-05/HC-06)** — no internet, no cloud, no BLE,
no Firebase. The Arduino is the single source of truth for every parking
slot; the app only ever displays what the Arduino tells it.

---

## 1. Requirements

- Flutter **3.44.9** stable (Dart 3.12.2) is the reproducible toolchain for the app checks. Verify with `flutter --version`. The checked-in dependency lockfile requires Dart 3.10 or newer.
- Android Studio or VS Code with the Flutter/Dart plugins
- For APK builds: Android SDK, Java 17 or compatible JDK, and the SDK/NDK requested by Flutter and Gradle. Check with `flutter doctor -v` and accept Android licenses.
- A Bluetooth Classic-capable physical Android phone and a paired HC-05 for hardware integration testing. An emulator may display the UI but is not evidence of working HC-05 connectivity.
- Run the Flutter commands below from `smart_parking_app/`.

## 2. Install dependencies

```bash
flutter pub get
```

## 3. Pair the HC-05 (before opening the app)

1. Power the Arduino + HC-05 on.
2. On the phone: **Settings → Bluetooth → Pair new device**.
3. Select `HC-05` (or your module's name).
4. Enter PIN **`1234`** (some modules use `0000`).
5. Once "Paired" appears in Android Bluetooth settings, open the app.

The app only lists **already-paired** devices — it does not do a BLE-style
discovery scan, because HC-05 is Bluetooth Classic.

## 4. Grant permissions

On first "CONNECT HC-05" tap, Android will ask for **Nearby Devices**
permission (Android 12+) or Location (older Android, required by the
Bluetooth Classic plugin for device discovery). Allow it. If you
accidentally deny it permanently, the app shows an **Open Settings**
button to fix it manually.

## 5. Run the app

```bash
flutter run
```

## 6. Build a release APK

```bash
flutter clean
flutter pub get
flutter analyze
flutter test
flutter build apk --release
```

Output: `build/app/outputs/flutter-apk/app-release.apk`

> The current release configuration uses a debug signing key. This output, when produced, is for evaluation, not distribution. See [verification results](BUILD_REPORT.md) before treating the APK as built or tested.

---

## 7. Hardware wiring

| Component            | Arduino Pin |
|-----------------------|------------|
| Entry IR sensor OUT    | D2 |
| Exit IR sensor OUT     | D3 |
| Servo signal           | D9 |
| LCD SDA                | A4 |
| LCD SCL                | A5 |
| LCD I2C address         | 0x27 |
| Red traffic light       | D4 |
| Yellow traffic light    | D5 |
| Green traffic light     | D6 |
| Slot 1 IR OUT           | D7 |
| Slot 2 IR OUT           | D8 |
| Slot 3 IR OUT           | D12 |
| Slot 4 IR OUT           | D13 |
| HC-05 TX → Arduino RX   | D10 |
| HC-05 RX ← Arduino TX   | D11 (via voltage divider) |

Gate: 0° = closed, 90° = open, stays open ~3 seconds.
Slot confirmation: occupied after 1s continuous detection; available only
after 5s continuous clear (prevents flicker when a car briefly blocks a
sensor while parking).

The canonical firmware is [`arduino/smart_parking_arduino.ino`](arduino/smart_parking_arduino.ino).
For Arduino IDE, place a copy at
`smart_parking_arduino/smart_parking_arduino.ino` so the folder and sketch
names match. Install the Arduino AVR Boards core and the `Servo` and
`LiquidCrystal_I2C` libraries (use a variant with `init()` and
`backlight()`). Select **Arduino Uno** and the board's USB port, then
**Verify** before **Upload**. The USB Serial Monitor uses 9600 baud.

Use a common ground, a voltage divider from Uno D11 to HC-05 RX, and a
suitable separate servo supply if the bench setup needs it. Start with a
model gate or unloaded servo. The firmware reports the commanded gate
position; it does not measure the physical position or detect obstructions.

---

## 8. Bluetooth wire protocol

All messages are newline-terminated ASCII. The app buffers partial chunks
(a Bluetooth read event is NOT guaranteed to contain a whole line) and
only processes complete lines — see `lib/services/parking_protocol_parser.dart`.

### Arduino → App

| Message | Meaning |
|---|---|
| `S1:0,S2:1,S3:0,S4:1` | Slot status. `0`=available, `1`=occupied. Any order, any subset. |
| `G:1` / `G:0` | Gate opening-or-open / closing-or-closed |
| `GATE:OPEN` / `GATE:CLOSED` | Alternate gate-state message |
| `AVAILABLE:<n>` / `OCCUPIED:<n>` | Reported counts |
| `LIGHT:<GREEN\|YELLOW\|RED>` | Reported traffic-light state |
| `L1:<text>` / `L2:<text>` | Normal status lines; not a live copy of temporary LCD messages |
| `E:ENTRY_DENIED` | Car tried to enter, parking full |
| `E:MANUAL_OPEN` / `E:MANUAL_CLOSE` | Gate moved via app command |
| `E:SLOTn_OCCUPIED` / `E:SLOTn_AVAILABLE` | Slot n confirmed |
| `E:SLOTn_CHECKING` | Slot n momentarily lost detection; still counts as occupied for up to 5s while Arduino confirms |
| `PONG` | Reply to `PING` |

### App → Arduino

| Command | Effect |
|---|---|
| `STATUS\n` | Ask for a full status re-broadcast (sent automatically right after connecting) |
| `PING\n` | Connectivity test, expects `PONG` back |
| `OPEN\n` | Open gate (confirmation dialog shown before sending) |
| `CLOSE\n` | Request closure; this is not an emergency stop and cannot interrupt the sketch's blocking gate delay |

The gate UI never flips to "Open"/"Closed" just because a button was
tapped — it shows **"Command sent..."** and waits for a real `G:` line or
`E:MANUAL_*` event from the Arduino.

---

## 9. Architecture

```
lib/
  main.dart                    — entry point
  app.dart                     — Provider wiring (the ONE place Bluetooth
                                  and parking state are connected)
  models/
    parking_slot.dart          — SlotState enum (available/occupied/checking/unknown)
    parking_event.dart         — E: event parsing → typed ParkingEvent
    bluetooth_device_model.dart
    parking_state.dart         — shared enums/constants
  services/
    bluetooth_service.dart     — raw Bluetooth Classic I/O only, no app state
    parking_protocol_parser.dart — LineBuffer + pure parseLine() — unit tested
    permission_service.dart    — Android runtime permission requests
    local_storage_service.dart — remembers last device (SharedPreferences)
  controllers/
    bluetooth_controller.dart  — connection lifecycle, diagnostics log
    parking_controller.dart    — slot/gate/LCD/event domain state
  screens/
    splash_screen.dart
    dashboard_screen.dart
    device_picker_screen.dart
    diagnostics_screen.dart
  widgets/
    parking_slot_card.dart, connection_card.dart, parking_summary_card.dart,
    gate_control_card.dart, lcd_display_card.dart, status_indicator.dart
```

State management: **Provider** (`ChangeNotifier` + `ChangeNotifierProxyProvider`),
used consistently everywhere — no mixed state solutions.

Bluetooth I/O, protocol parsing, and UI are in three separate layers on
purpose: `BluetoothIoService` never touches app state, `ParkingProtocolParser`
is a pure function with no I/O (fully unit-testable), and `ParkingController`
never talks to the Bluetooth plugin directly.

## 10. Packages used

| Package | Why |
|---|---|
| `flutter_bluetooth_serial_plus` | Bluetooth **Classic SPP** support (required — BLE-only packages can't talk to HC-05). A maintained fork of `flutter_bluetooth_serial`; the original's last published version is capped at Dart `<3.0.0` and its Android module has no `namespace`, so it fails `pub get`/build on any current Flutter install. |
| `provider` | State management |
| `permission_handler` | Android 12+ runtime Bluetooth permissions |
| `shared_preferences` | Remembers last-connected device address only |
| `flutter_animate` | Lightweight fade/scale transitions |
| `cupertino_icons` | Icon set |

## 11. QA checklist

| Layer | Check | Expected result |
| --- | --- | --- |
| Automated app logic | `flutter test` | Serial chunks reconstruct into lines; malformed packets are handled; slot and gate state update from parsed messages. No physical Bluetooth is used. |
| Android app build | `flutter build apk --debug`, then install on a test phone | Build and install succeed before hardware tests begin. |
| Firmware and simulated inputs | Verify the sketch for Uno, then exercise four slot inputs | A stable detection marks the slot occupied after about 1 second; a stable clear frees it after about 5 seconds. No simulator result is claimed here. |
| Physical integration | Pair HC-05, grant permission, connect, and issue `PING` and `STATUS` | Diagnostics receives `PONG` and a snapshot; compare the app's counts with all four sensor inputs. |
| Physical integration | Test entry with free and full lots, exit, `OPEN` and disconnect | Entry is denied when full; exit opens the model gate; command status comes from firmware; disconnection resets app state. |

Capture serial logs, device/Android versions, and pass/fail outcomes when
running the manual checks. Emulated packets and a successful build do not
verify wiring, motion, or Bluetooth range.
