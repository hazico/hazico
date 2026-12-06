# ReefOS

**Safety-critical embedded control for a live reef aquarium: ESP32 firmware, a wireless module protocol, and the field-diagnostics tooling needed to debug it remotely.**

> Animals in a live tank depend on this code around the clock. Every design decision below starts from one question: *when this part fails, does the tank stay safe?*

<p align="center">
  <img src="../assets/reefos/controller.jpg" alt="ReefOS controller on the tank" width="480" />
  <br />
  <em>ReefOS controller on the tank</em>
</p>

| | |
|---|---|
| **What** | Auto-top-off (ATO) and monitoring controller for a 70 L saltwater reef aquarium, growing into a platform of one core controller plus wireless modules |
| **Hardware** | ESP32 core controller, ESP32-C3 wireless modules, off-the-shelf sensors, stepper-driven peristaltic pumps, Shelly smart mains sockets |
| **Software** | C++17 firmware (Arduino-ESP32 on ESP-IDF, FreeRTOS), two shared protocol libraries, a Firebase-hosted web dashboard |
| **Scale** | ~230 commits since May 2026 · ~24k lines across two firmwares, two libraries and the dashboard · 258 host-side unit tests, all passing |
| **Status** | The core controller and its wireless pump module are in continuous service on a live tank. The chiller and dosing modules are built and waiting on hardware fixes or parts. |

---

## The problem

A reef aquarium loses several hundred millilitres of water a day to evaporation. Salt does not evaporate, so salinity rises unless fresh water is added back. An auto-top-off does that job. The idea is simple, but the ways it can fail are not:

- **Too little water.** A level sensor gets stuck "wet" from salt creep, the reservoir runs empty, or a pump runs without moving any water. Salinity drifts up slowly and nobody notices.
- **Too much water.** A sensor gets stuck "dry", a pump is left running, or a siphon forms. The result is a salinity crash that can kill livestock within hours. This is the more dangerous direction.
- **Water where it shouldn't be.** A hose ends up on the floor.
- **The controller itself fails.** Crashes, freezes, Wi-Fi drops, router outages and power cuts all happen while nobody is watching, often overnight.

Many simple ATOs amount to a float switch and a pump. ReefOS treats top-off as a safety system instead:

- several independent limits bound every fill;
- every known failure class has a detector;
- the controller reports *why* something happened, not just *that* it happened.

One practical constraint shaped the design: the controller is sealed in its enclosure and reaching USB means taking it apart. All updates therefore go over the air, and all diagnosis is done remotely.

---

## Key features (implemented)

### Top-off control

- **Pulse-fill state machine.** A fill waits out a debounce, then runs a pump pulse and a settle pause, then checks the sensor again. It repeats until the low sensor reads wet. Wet at any moment stops the pump immediately, and a 3 s wet confirmation rejects waves. The settle pause only affects the decision to *continue*, so a cautious setting can delay a fill but never overfill the tank.
- **Independent high-level safeguard.** A second sensor backs up the first. Sensor combinations that cannot happen physically are reported as a sensor fault.
- **Adaptive fill timeout.** The timeout is learned from recent fills and measured in accumulated pump-on time, never wall-clock time, so settle pauses do not distort it.
- **Reservoir tracking.** The controller tracks reservoir volume, sends low and empty alerts, and locks out the pump when the reservoir is empty. Alerts estimate how much water the tank is still owed (e.g. *"~450 ml still missing"*), based on the learned evaporation rate.

### Layered safety

| Layer | Guards against |
|---|---|
| Sensor-terminated fills + high-sensor safeguard | Normal overshoot; a failed low sensor |
| Per-fill volume cap and adaptive timeout | A stuck-dry sensor; a disconnected hose |
| Rolling 24 h volume budget, persisted and anchored to a battery-backed RTC; needs manual acknowledgment | Repeated fills draining the reservoir into the tank, including across brownout and reboot loops |
| Fill-rate limiter | A sensor oscillating at its threshold |
| No-fill alert that tells *"sensor stuck wet"* apart from *"pumping, but the level isn't rising"* | The tank silently going without top-off |
| Manual-pump time cap; manual runs count against the reservoir and the daily budget | An operator who starts the pump and walks away |
| Leak detection: debounced, overrides every state, manual recovery | Water on the floor |
| Emergency stop from a button chord on the device, the local UI or the cloud; the latch survives reboots | "Stop, something is broken", even during a network outage |
| Supervision of the wireless pump link: commands expire, missed acknowledgments abort the fill | Losing the pump module mid-fill |
| Task watchdog on the supervising loop, with all network I/O moved off that loop | A firmware hang while the pump is on |
| Graduated Wi-Fi self-heal | A dead radio on a controller that is otherwise healthy |

### Monitoring and environment

- **Sensors.** Water temperature (asynchronous DS18B20), room temperature and humidity (SHT40, CRC-validated), leak detection, and protein-skimmer cup-full detection.
- **Fan control.** The fan switches with hysteresis. A "force off" override saves evaporation but reverts by itself after 12 h, or immediately if the tank overheats, so it can't be forgotten.
- **Drip-acclimation mode for new livestock.** The top-off pump drips tank water into the animal's bag on species-specific profiles.
  - It ends in maintenance mode and never resumes auto-fill, because the hose is physically somewhere else.
  - Its volume is kept out of all top-off accounting.

### Interfaces

- **On the device.** A 128×64 OLED with three buttons shows status and menus. Maintenance mode shows a band with elapsed time. A manual-pump screen shows a live millilitre counter. The e-stop is a button gesture.
- **Local web dashboard.** It runs on the device and is backed by a token-authenticated REST API.
- **Remote dashboard** (Firebase Hosting and Realtime Database, Google sign-in):
  - live status and temperature/humidity history charts;
  - fill and boot logs, with CSV export;
  - remote commands and settings, acknowledged by the device;
  - module cards drawn from each module's self-description.
- **Push alerts via Telegram.**
  - A camera snapshot is attached where a picture helps (leak, skimmer full, sensor fault, limit reached), and snapshots can be requested on demand.
  - One event produces one message. Only persistent conditions repeat, and temperature thresholds use hysteresis so they don't flap.
- **One settings validator** shared by the local and remote paths. Only changed, in-range fields are written; out-of-range values are rejected (not clamped) and reported back.
- **External uptime monitoring** through a periodic heartbeat.

### Field diagnostics

- **Panic capture.** The panic handler is intercepted at link time to record the exception type, faulting address and caller. The next boot reports them in a push message.
- **Loop breadcrumbs.** These record which section of the main loop was running when the device died.
- **Remote core dumps.** The ELF core dump in flash can be retrieved over the network and is matched to the exact firmware image by hash.
- **Health telemetry.** This covers reset reasons, stack and heap watermarks, Wi-Fi drop history, flash-write counters and network-job statistics.
- **OTA updates for the core and every module.** A new module image must prove itself with a heartbeat round-trip after a stretch of healthy uptime, or it rolls back to the previous image.

---

## Technical architecture

### System overview

```
                     ┌───────────────────────────────┐
                     │ Cloud: Firebase Realtime DB   │◄─── Web dashboard (browser)
                     │        + Hosting              │◄─── Mobile app (separate repo)
                     └──────────────▲────────────────┘
                                    │ TLS: status, history, command mailbox
      Push alerts ◄─────────────────┤
                                    │
┌───────────────────────────────────┴──────────────────────────────┐
│ CORE CONTROLLER (ESP32, dual-core)                               │
│                                                                  │
│  Core 1 — main loop: never blocks, 30 s task watchdog            │
│    sensors → ATO state machine → pump commands                   │
│    OLED + buttons · local web server · module / socket routing   │
│                                                                  │
│  Core 0 — network worker: FIFO job queue                         │
│    all blocking network I/O (cloud, alerts, socket RPC)          │
│    results come back through a mailbox; the state machine is     │
│    only ever touched from the main loop                          │
│                                                                  │
│  Level and leak sensors are wired to the core, permanently       │
└────────┬─────────────────────────────────────────┬───────────────┘
         │ ReefLink                                │ JSON-RPC over HTTP
         │  HTTP: config, policy, OTA, heartbeats  │ with digest auth
         │  ESP-NOW: dose commands                 │
         ▼                                         ▼
┌──────────────────────────┐            ┌──────────────────────────┐
│ ESP32-C3 modules         │            │ Shelly Gen2+ mains       │
│ one firmware, configured │            │ sockets: on/off and      │
│ at runtime:              │            │ power telemetry          │
│  · ATO pump (stepper)    │            └──────────────────────────┘
│  · chiller               │
│  · 4-head doser          │
└──────────────────────────┘
```

### Core design decisions

1. **The supervising loop never blocks.** A 750 ms temperature-conversion stall once caused dropped button presses. Since then every sensor read is asynchronous and every network call runs on the other CPU core.
2. **Safety decisions stay on the core.** The level and leak sensors, the state machine and all of its limits never depend on a radio. When the pump itself moved to a wireless module, the command path was designed so that losing the link *stops* water instead of starting it:
   - each dose command authorizes about 1.5 s of pumping, expires after 3 s, and is re-issued every second;
   - silence is the stop signal: there is no "off" message that can get lost;
   - the module enforces its own dead-man timeout;
   - five unacknowledged commands in a row abort the fill into an error state that needs a person to clear it.
3. **Volume is counted in pump-on time, never wall-clock time.** Pauses, retries and settle time never pollute the learned values.
4. **When unsure, fail in the safe direction.** If delivered volume is uncertain, the controller over-counts it, which tightens the daily budget, rather than under-counting it, which would keep the pump running.
5. **Additive-first rollout.** A new architecture is proven on a new capability, or in shadow mode, before it replaces anything that already works. The wireless pump ran in parallel with the onboard pump, receiving every command while the old pump still moved the water, before the cutover.

### ReefLink: the core-to-module protocol

- **Open-closed design.** Modules describe themselves with a capability descriptor that uses namespaced channel types (`sensor.*`, `actuator.*`). The core and the dashboard route and display unknown types generically. The 4-head dosing module needed **zero core changes** to be commanded.
- **Compact JSON envelope.** It doesn't depend on the transport, and its critical subset fits in a 250-byte ESP-NOW frame.
- **Two carriers.**
  - HTTP carries configuration, policy, OTA and heartbeats.
  - ESP-NOW carries dose commands. It works at the link layer with no router and no DHCP, so a router reboot doesn't stall a fill.
  - Both carriers feed one validation path with message-ID de-duplication, so a command that arrives on both runs exactly once.
- **Discovery without a discovery protocol.** Module IDs come from the hardware address, so the pairing roster is also the ESP-NOW peer table. The core announces its own address over ESP-NOW periodically, so a DHCP reshuffle can't orphan a module. Modules accept these announcements only from the core they are paired with.
- **Smart modules.** Each module runs its own control loop and local fail-safe. Every actuator command carries a time-to-live, so modules keep working, or fail safe, if the core or the Wi-Fi goes down.
- **One firmware for all module types.** The pin map, channels and policies are set at runtime and stored in non-volatile memory. Pairing works through a captive portal or the HTTP API.
- **Outage forensics in every heartbeat.** Each heartbeat carries uptime, boot count, disconnect count and the last disconnect reason. After an outage that is enough to tell *"rebooted"* from *"re-associated"* from *"was fine; the fault was elsewhere"*.

### Testability by construction

- **Pure logic, separated from hardware.** Policy code lives in Arduino-free units, with time passed in as a parameter: the Wi-Fi heal ladder, fan policy, the alert gate, the chiller and doser control cores, and both protocol libraries.
- **Real code under test.** The host test suites compile the actual production classes against mock Arduino and non-volatile-storage headers, with a simulated millisecond clock and reboot simulation.
- **Chiller control in four layers.** The layers are *control → protect → safety → actuator*. The core never drives a pin itself, so flow failure, probe death and controller crashes can be tested on a PC against a simulated plant.
- **Livestock limits fixed at compile time.** No remote policy push can widen them. A separate bench build relaxes them for testing, and it identifies itself in every heartbeat, so it can't end up on the tank unnoticed.

### Repository layout

```
include/, src/     Core controller firmware (ESP32)
module/            Wireless module firmware (ESP32-C3) and its host tests
lib/ReefLink/      Core↔module protocol (Arduino-free, shared by both firmwares)
lib/ReefSockets/   Smart-socket protocol logic (Arduino-free)
test/              Core host-side test suites and Arduino/storage mocks
bench/             Standalone reproductions of hardware races, never linked into tank firmware
web/               Firebase-hosted remote dashboard
scripts/           Crash decoding, flash-usage analysis, hardware probes
docs/              Module specifications and design reviews
ARCHITECTURE.md    The design reference and source of truth (~1,450 lines)
```

---

## Technology stack

| Area | Technologies |
|---|---|
| Firmware | C++17, Arduino-ESP32 2.0.17 on ESP-IDF 4.4, FreeRTOS (core-pinned tasks, queues, spinlocks), PlatformIO with a pinned platform version |
| Microcontrollers | ESP32 (core), ESP32-C3 (modules) |
| Sensors and actuators | DS18B20, SHT40, DS3231 RTC, level switches, FC-28 leak sensor, SH1106 OLED, A4988 stepper drivers with peristaltic pump heads, relays, Shelly Gen2+ smart sockets |
| Networking | Wi-Fi AP+STA, HTTP/REST, ESP-NOW, JSON-RPC with RFC 7616 digest authentication, TLS |
| Persistence | ESP32 NVS with write-rate discipline, RTC memory, flash core-dump partition |
| Cloud and UI | Firebase Hosting and Realtime Database, Google sign-in, Chart.js, vanilla JavaScript |
| Messaging | Telegram Bot API, external uptime monitor |
| Libraries | ArduinoJson 7, U8g2, OneWire/DallasTemperature, RTClib |
| Testing | Unity test framework on the host, custom mocks with a simulated clock and storage |
| Tooling | Python and shell: panic-address decoding against preserved firmware images, per-library flash-usage reports, smart-socket auth probe, shadow-run telemetry watcher |
| Hardware design | KiCad (custom core PCB, revision C under review) |

---

## Interesting engineering challenges

### 1. A crash every few days, traced to a few-instruction race in the network stack

**Symptom.** The core panicked at random intervals, from hours to days apart. Heap and stack were always healthy, nothing reproduced it, and no serial port was attached.

**Approach.** Each theory was treated as falsifiable, and the instrument that could confirm it was built:

- stack watermarks;
- heap-integrity checks;
- fragmentation metrics;
- a runtime knob on the cloud request rate, to test a TLS-churn theory;
- turning mDNS off.

Every one of those theories was ruled out. The panic handler was then wrapped at link time to capture the exception, faulting address and caller register, and the next boot pushed them as a phone notification. A fault address nobody reads before the next power cycle might as well not exist.

**Root cause.** The caller register pointed into lwIP's DNS send path:

- The Arduino resolver calls lwIP's DNS code directly from whichever task asks. Here that was the network worker, about 11,000 times per boot.
- At the same time, lwIP's once-per-second DNS timer walks the same tables on the TCP/IP thread.
- This build has no core locking, so nothing keeps the two apart.
- When they overlap, a stale but non-null pointer reaches the UDP send function and faults.

**Fix.** A link-time wrap sends resolver calls from other tasks through an API that hands the work to the TCP/IP thread. Calls that are already on that thread pass straight through, because handing them over there would deadlock. No cache was added and TLS behavior is unchanged.

**Confirmation.** The framework turned out to have been writing ELF core dumps to flash all along. Once that dump was exposed over the network, it showed exactly the predicted stack.

### 2. An I2C race between two CPU cores, reproduced without hardware

**Symptom.** Two panics, about 35 h apart, inside the display and sensor code.

**Cause.** The trace led to the I2C driver's locking. A repeated-start read holds the bus lock across two calls and leaves "non-stop" flags that nothing protects. A task on the other core reads those flags *before* taking the lock, so it can release a mutex the first core still holds.

**Reproduction.** A standalone bench sketch reproduces the race with no peripherals attached. It has a same-core control case and a witness counter that proves mutual exclusion failed without waiting for a crash.

**Fix.** The core-0 task no longer touches the bus; it reads a cached clock value that the main loop publishes. The bench project lives in a separate build, so firmware written to crash can never reach the tank.

### 3. Wi-Fi self-healing that can never put the tank at risk

**Symptom.** The radio died outright, taking down both the station link and the rescue access point, while the control loop kept running. The firmware had no way back.

**Fix.** A graduated recovery ladder:

| Time without Wi-Fi | Action | Runs while pumping? |
|---|---|---|
| 2 min | Reconnect | Yes |
| 5 min | Full radio restart | No: only with the pump off and the ATO at rest |
| 10 min | Controlled reboot | No: only with the pump off and the ATO at rest |
| After that | Retry forever on a steady cadence | Yes |

- The ladder is frozen while someone is connected to the rescue access point.
- A reboot that didn't restore Wi-Fi disarms further reboots until the link has been stable for 30 min. An unattended tank must never end up in a reboot loop.
- The policy is a pure function, and a unit test covers every condition that can block the reboot step.

### 4. ESP-NOW losing 73% of its frames, then none

**Symptom.** The first real fill over the new carrier delivered 42 of 157 frames. Acknowledgment accounting showed the loss happened on the air, not in software.

**Cause.** The receiver's default modem power-save setting parks the radio between beacons. TCP never notices, because the access point buffers frames for it. ESP-NOW has no buffering, so the frames are simply lost.

**Fix and measurement.** With power-save off on the mains-powered modules, 197 of 197 frames arrived. An on-demand burst test now re-measures link quality without blocking the control loop.

### 5. Post-mortem: 40 hours without a top-off

**What happened.** After the cutover to the wireless pump, the module's HTTP heartbeat died while its ESP-NOW command path kept working. The core's "online" flag tracked the heartbeat path, not the path that carries commands, so the core stopped addressing the pump. Fills "ran" and counted about 1.9 L of water that never moved, until a plausibility guard on water demand tripped.

**Fixes:**

- The core addresses the pump whenever it is paired, and link-layer acknowledgments decide whether it is alive.
- If no pump is addressable while a fill is running, the fill aborts with an explicit error instead of continuing silently.
- The pump-offline alert repeats until the problem is resolved.
- The module restarts itself on a heartbeat stall, but only when the core is clearly alive, never in the middle of a command, and never soon after boot.

**Lesson.** Liveness has to be measured on the path that does the work.

### 6. Flash wear as a suspect, and making that theory testable

**Finding.** The hard-freeze investigation turned up periodic non-volatile writes that forced a flash commit every few minutes, because one field changed on every call.

**Reasoning.** "Died shortly after the last write" is true of *any* failure, so the timing was consistent with the theory but not proof of it.

**Fix.** Steady-state flash writes were removed entirely, and a counter of the writes that actually reach flash was added, so data can confirm or retire the theory. Post-mortem data moved to RTC memory and the cloud heartbeat instead.

### 7. Smart-socket integration without guessing at authentication

**Problem.** Shelly Gen2+ devices use digest authentication on their RPC interface. The HTTP client library has no digest support, and the documentation and community reports disagreed on the hash inputs.

**Approach.** A probe script tried each candidate scheme against real hardware first. Only then was the challenge-response implemented in firmware, with nonce caching so steady-state polling takes one round-trip.

**Invariants:**

- Always send an explicit on/off, never a toggle, so a retried command can't invert a live socket.
- Never trust an IP address: device identity is re-checked every time an address is resolved.
- A socket counts as paired only after its credential has been proven against the real device.

The pure logic (digest pre-images, challenge parsing, ID handling, command expiry) is unit-tested on the host.

---

## Engineering practices

- **Written safety rules.** The safety layers are never weakened, the supervising loop never blocks, and volume is always counted in pump-on time. Every change to fill logic is held to these rules.
- **Shadow runs before cutovers.** New actuators prove themselves in parallel with the system they replace.
- **Falsifiable debugging.** Every theory gets an instrument that could prove it wrong. Incidents are written up in the architecture reference, together with what changed as a result.
- **Reproducible crash forensics.** The toolchain was pinned in the middle of a crash investigation so crash data was always compared on the same framework. A major framework upgrade was deferred on purpose. Every flashed image's ELF is kept for decoding, and core dumps are matched to images by hash.
- **Documentation as the source of truth.** The architecture reference is updated in the same change as the behavior it describes.

---

## Current implementation status

*As of December 2026.*

| Component | Status |
|---|---|
| Core controller: ATO state machine, every safety layer above, sensors, OLED UI, local dashboard and API, cloud sync, alerts, diagnostics | **In service** on a live tank since mid-2026 |
| Wireless ATO pump module (ESP32-C3 + stepper-driven peristaltic head) | **In service**; replaced the onboard pump in September 2026 after a parallel shadow run |
| ReefLink protocol library, core-side module management, generic dashboard module cards | **Implemented** |
| ESP-NOW command carrier with acknowledgment tracking | **Implemented**, in use for pump commands |
| Module OTA with verified rollback | **Implemented**, proven on the pump module |
| Remote dashboard: history, logs, CSV export, remote commands and settings | **Implemented**, deployed |
| Chiller module (compressor control with protect and safety layers, 40 host tests) | **Built and paired**. Not yet controlling the tank: blocked on a power-supply fault under compressor load |
| 4-head dosing module (scheduling, sequencing, per-head caps, dashboard schedule editor) | **Firmware and dashboard complete**, waiting for hardware |
| Smart mains sockets v1: claim and verify, on/off, power telemetry, offline alerts | **Implemented**, local network only |
| Custom core PCB (KiCad) | **In design review** (revision C) |
| Companion mobile app (Flutter) | Exists in a **separate repository**, not covered here |

### Planned (not built)

- Count delivered volume from the pump module's own report instead of pump-on time (closed-loop accounting, with explicit rules for missing reports).
- Smart sockets v2: schedules, more alert types, automatic recovery, remote control.
- Move the fan to a module; add a pH/ORP module.
- Keep the pump binding across a core reboot during a router outage, so the radio backup path stays usable.
- A hardware maximum-runtime cutoff for the pump, independent of the firmware.
- A read-only debug module that watches the core from outside (specification written).
- Migrate to Arduino-ESP32 3.x / ESP-IDF 5, deferred until the open fault investigations are settled.

### Known open issues

- A rarer class of hard freezes on the core is still under investigation. The leading hypothesis is wear on the non-volatile storage flash from an earlier write storm, which has since been fixed.
- The chiller module's supply rail collapses under compressor load. This is a hardware fix needed before it controls the tank.
- The pump module once got stuck in a Wi-Fi association loop that a software restart didn't clear but a power cycle did. It is being watched.

---

## Verification snapshot

- **Firmware builds.** The core image uses 67% of its 1.9 MB application partition; the module image uses 56%.
- **Host tests.** 258 in total, all passing: 145 for the core across 7 suites and 113 for the module across 4 suites.

*Credentials, network topology, device identifiers and API details are left out of this document on purpose.*
