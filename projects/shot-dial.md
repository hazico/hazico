# Shot Dial

**An espresso scale that learns when to tell you to stop.**

Shot Dial is a self-built espresso scale and its companion phone app. An ESP32-C3 microcontroller reads a load cell, runs the whole shot on the device and streams it over Bluetooth LE. A Flutter app in English and Hebrew shows the shot live, tells the barista when to stop the machine and keeps a history to help dial in the grinder.

The project covers embedded firmware, signal processing, a custom wireless protocol, a cross-platform mobile app and the hardware that connects them.

<p align="center">
  <img src="../assets/shot-dial/demo.gif" alt="Shot Dial demo: a live espresso shot with the app showing the weight curve" width="240" />
</p>

<p align="center">
  <img src="../assets/shot-dial/armed.jpg" alt="Shot Dial armed at 0.0 g, empty cup on the scale" width="200" />
  &nbsp;
  <img src="../assets/shot-dial/pouring.jpg" alt="Mid-shot: 16.4 g in the cup, live curve on the phone" width="200" />
  <br />
  <img src="../assets/shot-dial/get-ready.jpg" alt="Get-ready cue at 31.5 g, approaching the 36 g target" width="200" />
  &nbsp;
  <img src="../assets/shot-dial/result.jpg" alt="Finished shot result: 34.0 g in 24.9 s" width="200" />
</p>

---

## The problem

Espresso is made by weight and time. A common starting recipe is 18 g of coffee in and 36 g out in roughly 25–30 seconds. Hitting the yield is harder than it sounds:

- **The weight on the scale lags reality.** By the time it reads 36 g and the barista reacts, more coffee is already on its way. Every machine also drips for a while after the pump stops.
- **The right moment to stop is personal.** It depends on the barista's reaction time, the scale's smoothing and the machine's drip, and none of these is known in advance.
- **Real kitchens are noisy.** A hand straightens the cup mid-shot, the pump vibrates, and the cup is lifted early. A naive scale reads all of these as the shot ending or jumping.
- **Grinder adjustment is trial and error.** Without a record of time and yield per shot, it is hard to tell which way to move the grind, or by how much.

Shot Dial predicts when to stop for this person on this machine, learns from every shot, tolerates the messy parts, and turns each shot's timing into a concrete grind suggestion.

---

## Key features (implemented)

### On the scale (firmware)

- **Hands-free shot flow.** Placing an empty cup tares and arms the shot. The clock starts at the first confirmed gram, and the result appears once the drips settle. A normal shot needs no button presses.
- **A STOP cue that leads the target.** STOP shows early by the barista's reaction time and the filter delay, multiplied by the current flow, plus the expected drip. A *Get ready* countdown starts about two seconds before it.
- **It learns when to stop.** After each shot the scale compares what arrived after STOP with what it predicted, and adjusts two parameters: reaction time and drip. Shots at different flow rates tell the two apart. Outliers move the estimate only a little; repeated misses in one direction adapt it faster. Cues that were ignored, and shots disturbed around STOP, teach nothing.
- **Tolerates touches.** A hand on the cup mid-shot does not end or corrupt the shot. Readings the pour cannot explain are set aside, the weight holds, and the shot resumes once the readings fit the pour again. Lifting the cup after STOP ends the shot with the right yield, correcting for the filter's lag.
- **Calibration that measures noise.** A guided calibration with an empty platform and a known mass records noise, then picks the shortest trimmed moving-average filter that meets a 0.7 g peak-to-peak noise limit. It finishes with a verification step.
- **Grind advice and favorites.** Each shot is rated against a time band: on pace, finer, coarser or short. A saved favorite per basket shows its weight curve during later shots and sets a personal time band.
- **Two hardware variants from one codebase.** One has an OLED screen and a rotary encoder; the other is a screenless board driven entirely from the phone.
- **Wireless firmware updates.** The scale takes updates over Wi-Fi in two ways: a browser upload page or PlatformIO OTA. Both are password-protected and run on a dual-slot partition layout. The Wi-Fi window is coordinated with Bluetooth (see challenges).

### On the phone (Flutter app)

- **Live dashboard.** The app shows live weight, elapsed time, the weight-over-time curve and an animated cup and spouts. Weight shows 0.0 until 0.2 g arrives, so sensor noise does not flicker.
- **Alerts.** *Get ready* gives one haptic buzz and an optional tick. STOP gives three long vibrations, a sound and a calm banner over any screen. The screen stays on while connected.
- **Full remote control of the screenless scale.** From the phone you can edit the recipe, run calibration and verification, tare the cup, cancel the shot, recover from faults and save favorites. Every command is acknowledged by the scale.
- **Shot history.** The app stores the latest 500 shots on the phone. Each record holds the dose, yield, time to target, grind advice, the full weight curve, and where STOP showed and how much came after it. Shots can be deleted with undo.
- **Notes and grind suggestions.** Each shot can carry the coffee, grind setting, taste rating and a note. The app turns the scale's "finer / coarser" advice into a grinder setting to try next, based on earlier shots of the same coffee.
- **Shot comparison.** Two shots can be shown on one chart, with their numbers side by side.
- **STOP-timing visibility.** Settings shows what the scale has learned and can reset it, for example for a new machine or a different barista.
- **Demo mode.** The app can play a complete simulated shot without any hardware.
- **English and Hebrew, including right-to-left layout.** The language follows the phone's language, with a manual override in Settings.
- **Resilient connection handling.** The app rejoins the remembered scale directly, without a scan. Retries back off exponentially. The app releases the scale in the background between shots but keeps it during a shot. It reacts to Bluetooth being turned on or off.

---

## Technical architecture

```
┌──────────────────────── ESP32-C3 scale ────────────────────────┐
│                                                                 │
│  HX711 load cell ──► sampler ──► trimmed-mean filter ──┐        │
│                                                        ▼        │
│      calibration & noise profile ──►  shot state machine        │
│                                       (tare · armed · pouring · │
│                                        stop · result · fault)   │
│                                              │                  │
│              STOP-timing learner ◄───────────┤                  │
│              (reaction + drip, persisted)    │                  │
│                                              ▼                  │
│   OLED UI / encoder (optional)     snapshot publisher ──► BLE   │
│                                                     GATT server │
│   Wi-Fi upload window (time-gated, shares the radio with BLE)   │
└─────────────────────────────────────────────────────────────────┘
                              │  Bluetooth LE: little-endian frames
                              │  at ~8 Hz, plus control + ack
                              ▼
┌──────────────────────── Flutter app ────────────────────────────┐
│  ScaleRadio interface ◄── flutter_blue_plus (real) / fake (tests)│
│         │                                                        │
│  ScaleLink: connection state machine, reconnect/backoff,         │
│             watchdog, command/ack, demo                          │
│         │                                                        │
│  Telemetry / control / STOP-timing decoders                      │
│         │                                                        │
│  UI (dashboard, recipe editor, calibration, history, compare)    │
│  History store: shots, notes, grind suggestions (local only)     │
└──────────────────────────────────────────────────────────────────┘
```

**Design principles**

- **The scale is the source of truth.** Taring, filtering, timing, STOP and learning all run on the device. The phone only displays and commands, so a dropped Bluetooth link never changes the shot.
- **A versioned, pinned wire protocol.** Fixed-size, little-endian frames carry a version byte; a newer layout is a separate optional characteristic. A shared vectors file holds byte layouts, codes and limits, and both the C++ and Dart test suites check against it, so neither side can drift alone. Newer firmware works with older apps, and the reverse.
- **Safe commands.** Every control write carries a session ID, the expected screen or phase and a token. The scale rejects stale or out-of-context commands and reports the outcome back.
- **Hardware behind interfaces.** The app talks to Bluetooth through a small `ScaleRadio` interface, so the connection logic is tested against a fake scale with simulated time. The firmware's shot, learning, cup-detection and noise logic are header-only C++ that compiles and is tested on a desktop.
- **Careful flash writes.** Calibration, recipes, favorites and learned timing use versioned keys, and saves happen only at the end of a shot, never during one.

---

## Technology stack

| Layer | Technology |
| --- | --- |
| Microcontroller | ESP32-C3 (RISC-V, single 2.4 GHz radio shared by Wi-Fi and BLE) |
| Sensor | Bar load cell + HX711 24-bit ADC |
| Firmware | C++ on Arduino-ESP32 (core 3.x), PlatformIO, FreeRTOS tasks/queues, Bluedroid BLE GATT server |
| Display (optional variant) | 128×64 OLED (U8g2), rotary encoder and buttons |
| Updates | ArduinoOTA + a built-in browser upload page, dual OTA partitions |
| Persistence | ESP32 NVS (Preferences) on the scale; local file storage in the app |
| Mobile | Flutter / Dart 3, Material 3, flutter_blue_plus, ARB-based localization (en, he) |
| Native glue | Kotlin (Android) and Swift (iOS) for screen-awake, alerts and storage |
| Testing | Desktop C++ tests compiled with the system compiler; `flutter test` with `fake_async`, widget tests and fake BLE devices |

**Size.** About 1,700 lines of firmware C++ and 8,000 lines of app Dart, plus about 540 lines of C++ tests and 3,800 lines of Dart tests.

---

## Interesting engineering challenges

### 1. Predicting STOP when there are three unknowns

The coffee that arrives after STOP is roughly `flow × (reaction + filter delay) + drip`. Reaction and drip are unknown per person and per machine. The filter delay is known from the calibrated filter width, so it is kept separate; recalibrating to a different filter does not move STOP. The learner updates reaction and drip from each shot's actual overshoot. Shots at different flow rates separate the time term from the constant, much like a small online regression. Robust update rules keep one distracted shot from undoing many good ones. In a simulation of realistic shots with randomized reactions and drips, the learner settles at an average STOP error of about half a gram.

### 2. Telling a hand on the cup from coffee

A filtered weight trace mixes coffee flow, pump vibration and, sometimes, a hand. Each new reading must fit the pour: a per-sample band, plus a rate check against the oldest of the last eight trusted readings, both scaled to the current flow and the measured noise. Readings that do not fit freeze the displayed weight, and the shot resumes only after three steady, fitting readings in a row. Without that condition, a transient passing through the band caused false resumes and corrupted the flow estimate. The rules separate four cases:

- a false start, which goes back to waiting;
- the cup removed;
- a hand held too long;
- the cup lifted after STOP. Here the yield is corrected for the filter's lag, capped at 2 g.

A probe built on the real filter code replayed 300 randomized touch scenarios. None failed, and the worst error was 0.3 g.

### 3. One radio, two protocols

The ESP32-C3 has one radio shared by Wi-Fi and Bluetooth. The OTA access point opened for three minutes at every power-on, and connections then became unreliable: sometimes instant, sometimes needing an app restart. Logging BLE connects and disconnects with their reason codes showed that the phone never reached the scale during those failures. The cause was radio time-sharing, not a protocol bug. The fix gives Bluetooth the first minute alone. The Wi-Fi window opens only if no phone connects, and it closes when a phone joins, unless a computer is already connected and may be mid-upload.

### 4. Fast, predictable reconnects on Android and iOS

The connection work included:

- rejoining the remembered scale directly, without a scan;
- exponential backoff that resets on success and on app resume;
- a short BLE supervision timeout, so a killed app frees the scale quickly;
- the scale advertising while connected, so a reopened app can join at once;
- status notifications on change, plus a burst after each connect, so a new client syncs immediately;
- releasing the scale in the background between shots, but never mid-shot.

All of this is covered by tests that use simulated time.

### 5. Choosing a filter from measured noise

Calibration records two 64-sample captures and evaluates trimmed moving averages from 3 to 24 samples. It picks the shortest window that meets the noise limit, which keeps lag to a minimum. The chosen width then feeds the STOP model as a known delay.

---

## Testing and quality

- **Firmware:** five desktop C++ test suites cover the protocol, shot state machine, STOP-timing learner, cup detection and noise profile. They include touch scenarios, false starts, early lifts, intentional long pours and never-ending drips. All pass.
- **App:** 176 Flutter tests cover the protocol decoders, the connection state machine (reconnects, backoff, background behavior, Bluetooth on/off), controls and acknowledgements, history, grind suggestions, settings, localization parity and widgets. All pass, and static analysis is clean.
- **Cross-checked protocol:** the C++ and Dart test suites both verify against one shared vectors file.
- **On hardware:** the screenless scale runs on real hardware with an Android phone. Field reports led to the touch-tolerance, reconnect and radio-sharing work above.

---

## Current status

| Area | Status |
| --- | --- |
| Screenless scale firmware (`c3_headless`) | Implemented and running on real hardware |
| OLED scale firmware (`c3_supermini`) | Implemented; builds and shares the tested core logic |
| STOP prediction and learning | Implemented; verified by unit tests and a learning simulation |
| Touch tolerance and early-lift handling | Implemented and tested |
| Wireless updates (browser and OTA) | Implemented |
| Android app | Implemented; installed and used on a physical phone |
| iOS app | Builds and runs (verified in the iOS Simulator) |
| English / Hebrew localization | Implemented |
| Shot history, notes, grind suggestions, compare | Implemented (stored locally on the phone) |
| App store distribution | Not started: installed from local builds only |

**Known limitations**

- Very slow drips or long pauses can look like a finished pour.
- The noise profile is measured at rest and may differ while the pump runs.
- Grind advice relies on time bands from common espresso guidance and is meant as a starting point, with taste the final judge.
- History lives only on the phone. There is no cloud sync or export.

**Possible next steps (not implemented)**

- Publishing to the app stores.
- Exporting or syncing shot history.
- Checking the noise filter while the pump runs, not only at rest.
- Opening the update window from the app on demand, instead of after a phone-free first minute.

---

*All data stays local: on the scale's flash and in the app's storage on the phone. The project has no servers, accounts or cloud services.*
