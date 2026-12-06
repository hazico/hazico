# Hazi

Mobile engineering leader. I build Android, iOS and Flutter apps, and the ESP32 firmware and backends that sit behind them — usually to solve a problem I actually have.

This page is a portfolio of recent personal projects. Most of the source still lives in local repositories; each section links to a longer write-up.

### AI-assisted engineering

I actively use AI coding agents throughout my
development workflow, from architecture and
implementation to debugging, refactoring,
automated testing and documentation.

As a mobile engineering leader, I'm also exploring
how agentic development can improve engineering
productivity and software quality at team scale.

## Shot Dial

<p align="center">
  <img src="assets/shot-dial/demo.gif" alt="Shot Dial running a live espresso shot, with the Flutter app showing the weight curve next to the machine" width="240" />
</p>

An espresso scale that learns when to tell you to stop.

A self-built ESP32-C3 scale and companion Flutter app. The scale runs the whole shot on the device, predicts a STOP cue from the barista's reaction time and the machine's drip, and streams a live curve to the phone over Bluetooth LE.

**Tech:** ESP32-C3 · C++ / PlatformIO · HX711 load cell · Bluetooth LE · Flutter / Dart · English and Hebrew

**Highlights**
- Hands-free shot flow, with a STOP cue that leads the target
- Learns reaction time and drip from real shots
- Tolerates a hand on the cup mid-pour
- Android app used on a physical phone; iOS builds and runs in the simulator
- About 176 Flutter tests, plus desktop C++ suites for the firmware logic

[Full write-up](projects/shot-dial.md)

---

## Data Guard

<p align="center">
  <img src="assets/data-guard/feature.png" alt="Data Guard feature graphic: Secure, Distributed, Encrypted, by Thorium" width="640" />
</p>

<p align="center">
  <img src="assets/data-guard/screenshot-sign-in.png" alt="Data Guard sign-in screen" width="200" />
  &nbsp;
  <img src="assets/data-guard/screenshot-files.png" alt="Data Guard My Files screen with encrypted documents and photos" width="200" />
</p>

Private, resilient storage for your most important files, using the cloud accounts you already have.

Data Guard is an Android app that encrypts files on the phone before they leave it, then stores them in the Google Drive, OneDrive and Dropbox accounts you already use. If one cloud is breached, the provider cannot read the files. If one account is locked or goes down, the files still open.

**Tech:** Android · listed on Google Play as Data Guard by Thorium (`com.thorium.app`)

**Highlights**
- Encryption happens on the device, before upload
- Works with Google Drive, OneDrive and Dropbox — no new storage company
- Built so a single unavailable cloud does not put the files out of reach

[Get Data Guard on Google Play](https://play.google.com/store/apps/details?id=com.thorium.app) · [Full write-up](projects/data-guard.md)

---

## ReefOS

<p align="center">
  <img src="assets/reefos/controller.jpg" alt="ReefOS controller on the tank" width="480" />
</p>

Safety-critical control for a live reef aquarium.

ESP32 firmware, wireless modules and field-diagnostics tooling for a 70 L saltwater tank. Auto-top-off is treated as a safety system: independent limits bound every fill, every known failure class has a detector, and the controller reports *why* something happened, not only that it happened. The core controller and wireless pump module are in continuous service on a live tank.

**Tech:** ESP32 / ESP32-C3 · C++17 · FreeRTOS · ESP-NOW · Firebase · Telegram · KiCad

**Highlights**
- Layered fill limits, leak detection and an emergency stop that survives reboots
- ReefLink protocol: HTTP for config and OTA, ESP-NOW for dose commands
- Remote crash forensics when the box is sealed and USB is not an option
- ~24k lines across two firmwares, two libraries and a dashboard · 258 host-side unit tests, all passing

[Full write-up](projects/reefos.md)

---

## LinkGuard

An Android app that checks every link before the browser opens it, deciding most links on the device in milliseconds.

LinkGuard registers as a browser. Once it is the default, every `http`/`https` link tapped in SMS, chat or email is checked first: an on-device engine runs with no network access, and links it cannot clear get up to three second opinions in parallel. Dangerous schemes are blocked with no override.

**Tech:** Kotlin · Jetpack Compose · Coroutines · Retrofit / OkHttp · Ed25519 · 139 JVM unit tests

**Highlights**
- On-device engine: canonicalization compatible with Google's Safe Browsing reference, structural traps, hashed allow/block lists, explainable scoring
- Unwraps known Gmail, Google, Facebook, YouTube and Outlook link wrappers, then checks the real destination
- Fail-closed design: a parse error or blown time budget can only raise the risk tier, never lower it
- Pre-release (version 1.1.1); not on the Play Store yet

[Full write-up](projects/link-guard.md)

*App screenshots are still to come.*

---

## C3 Key Copier

A handheld optical key decoder on an ESP32-C3.

A pocket device that turns a 1.3" OLED into a calibrated measuring gauge. You lay a key on the screen, line up a drawn outline with its edge, and get the key's bitting code. The device can also export the key as text, JSON and a parametric OpenSCAD model. It is a working prototype; the primary formats have been tested on hardware.

**Tech:** ESP32-C3 · C++ / PlatformIO · SH1106 OLED · EC11 encoder · OpenSCAD

**Highlights**
- 17 key formats from 12 manufacturers, drawn at true physical size
- A parametric editor for single-sided keys that are not in the catalog
- USB export to JSON, OpenSCAD and a command line for the open-source keygen project
- Intended for keys you own or are authorized to work with

[Full write-up](projects/esp-key-cloner.md)

*Photos of the device are still to come.*

---

## API Mocking & Flow-Capture Workbench

A self-hosted API mocking, traffic recording, and scenario simulation tool for mobile applications.

A development and testing workbench that sits between a mobile application and its backend, captures API traffic, and transforms recorded responses into reusable mocks. It supports user-specific scenarios, configurable network failures, response sequences, and automated test execution — without requiring changes to the mobile application's source code.

**Tech:** Python · mitmproxy · WireMock · Node.js · JavaScript · Android, iOS, macOS, Windows

**Highlights**
- One-click mock creation from captured responses, and flow recording into reusable scenarios
- User-specific scenarios, including different devices running different scenarios at once
- Network delays, timeouts, connection failures, and custom HTTP status codes
- Strict mode can prevent unmatched requests from reaching configured backend services
- 11 automated test suites, with more than 200 checks in the last full run

[Full write-up](projects/api-mock-workbench.md)

*Screenshots are still to come.*

---

## Autonomous Mobile QA Agent

An experimental, self-hosted AI agent architecture for Android UI testing.

> **Status: Early implementation.** Two core modules have been implemented and tested. The device automation, planning, execution, and reporting pipeline remains under development.

The goal is to transform a plain-language instruction such as *"test the account settings screen"* into an exploratory defect report, a replayable regression test, and pass/fail verdicts against written acceptance criteria.

**Tech:** Python 3.11+ · ADB · accessibility-based automation · Android · planned self-hosted OpenAI-compatible inference

**Highlights**
- Perception module turns an accessibility hierarchy into a compact screen representation with stable selectors; implemented and unit-tested
- Deterministic log analysis for crashes, ANRs, unhandled exceptions, and layout-overflow diagnostics
- The language model is meant to author the test plan and judge subjective outcomes, not control every device action
- 34 automated tests, all passing, on 396 lines of implementation and no third-party dependencies in the implemented modules
- Device automation, planning, execution, and reporting are designed but not built; release-build accessibility is not yet verified on a device

[Full write-up](projects/mobile-qa-agent.md)

*Screenshots are still to come.*
