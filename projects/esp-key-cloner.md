# C3 Key Copier

**A handheld optical key decoder on ESP32-C3.**

> A pocket device that turns a 1.3" OLED into a calibrated measuring gauge. You lay a key on the screen, line up a drawn outline with its edge, and get the key's bitting code. The device can also export the key as structured data and as a parametric CAD model.

*Photos of the device have not been added yet.*

| | |
|---|---|
| **Type** | Embedded handheld tool: firmware plus a CAD export pipeline |
| **Hardware** | ESP32-C3 (RISC-V, 160 MHz), 1.3" 128×64 SH1106 OLED, EC11 rotary encoder, 2 buttons |
| **Languages** | C++ (Arduino-ESP32 on PlatformIO), OpenSCAD |
| **Size** | About 1,450 lines of firmware and about 100 lines of OpenSCAD |
| **Footprint** | About 18 KB static RAM (5.5%) and about 319 KB flash (24.3% of the app partition) |
| **Status** | Working prototype. Builds cleanly; the primary key formats have been tested on hardware |

---

## Overview

C3 Key Copier reads the **bitting** of a pin-tumbler key, meaning the depth of each cut along the blade. It uses no camera, no sensor and no external measuring tool.

The display pixels are about 0.23 mm square, so the firmware can draw a key's outline at **true physical size**. You place the real key on the glass and turn a knob until each drawn cut just disappears under the key's edge. The firmware then:

1. Turns those matches into a manufacturer bitting code.
2. Checks the code against the manufacturer's cut-to-cut rules to catch misreads.
3. Stores the code in flash.
4. Exports it over USB as human-readable text, JSON and a parametric OpenSCAD model. The model can be rendered as a 3D-printable outline copy or as a 1:1 paper template.

For keys with no published specification, a **parametric outline editor** lets you build a profile from geometric parts (cuts, edge levels, tip and cutter shape) and align each part with the physical key.

## The problem

Reading a key's cut depths usually needs one of these:

- A **manufacturer-specific key gauge** or decoder card for each lock brand.
- **Calipers plus spec sheets**, followed by manual arithmetic to convert measurements into depth codes.
- Commercial decoding equipment.

Keys outside the standard catalogs have no decoder at all. Even when a key can be measured, the result usually ends up on paper, and turning it into something reusable — a code, a data record or a CAD model — is manual work.

**This project's approach:** the display itself is the gauge. A spec table covers 17 standard formats, and a general geometric model covers any other single-sided key. A serial export closes the loop to CAD.

## Key features (implemented)

### Decoding standard keys

- **17 key formats from 12 manufacturers** (Kwikset, Schlage, Yale, Master Lock, Sargent, National, Corbin, Lockwood, Russwin, Weiser, Arrow, American), in 5-cut and 6-cut variants.
- **1:1 outline rendering** built from each format's spec: shoulder stop, straight back edge, tip bevel, and a bitting contour computed from cut spacing, cut angle, root width and depth increment.
- **Per-cut depth entry** with the encoder. A cursor and a depth label sit above each cut, and a hint overlay briefly shows the controls each time decoding starts.
- **Result screen** with the bitting code. Systems with two-digit depths are dash-separated. A **MACS check** (Maximum Adjacent Cut Specification) points to the first pair of neighbouring cuts that breaks the rule, which usually means a misread.
- An unfinished decode is kept when you leave and pick the same key type again.

### Custom key profiles (any single-sided key)

- **Parametric outline editor.** Each profile has:
  - Up to **10 cuts**, each with a position and a bottom height.
  - Up to **3 edge levels**, joined by square or sloped steps.
  - A **tip**: tip point, start of the back bevel, and the cut-side bevel angle.
  - A shared **cutter shape**: V angle, rounded-bottom radius and flat-bottom width. This one model covers V cuts, flat-bottom cuts and round cuts.
- **Pixel-snapped editing.** One encoder detent moves the selected line exactly one display pixel (about 0.23 mm). The header shows the live value in millimetres, and indicator dots show which parameter of the selected part is active.
- In-editor menu: save, send to PC, add or delete a cut, add or delete an edge step, reset to the template, delete the profile, exit without saving.
- 4 profile slots. A preloaded example profile, measured from photographs, works out of the box.

### Measurement and calibration

- **Ruler mode:** a crosshair with a live millimetre readout from the shoulder and the back edge. Marked points are drawn on screen (up to 16) and printed over USB.
- **Calibration:** separate X and Y scale factors, adjustable in 0.001 mm/px steps against on-screen 25 mm and 12 mm reference lines. Cancelling restores the previous values.
- **Settings:**
  - Cuts-up or cuts-down orientation. The key drawing is mirrored but text stays upright.
  - Shoulder offset.
  - Display brightness.
  - Erase all saved keys.

### Storage and export

- **Persistent storage** in on-chip flash (NVS): settings, **20 saved keys** and **4 custom profiles**. All survive power cycles.
- Saved-key actions:
  - **Open/Verify** redraws a stored key so a physical key can be compared against it, edited and re-saved in the same slot.
  - **Send to PC.**
  - **Delete**, with a two-step confirmation.
- **USB serial export** for each key:
  - A human-readable summary line.
  - A JSON record (`slot`, `format`, `depths[]`).
  - A ready-to-run command line for the open-source [keygen](https://github.com/GarthSnyder/keygen) project, for KW1, SC1 and SC4.
  - An OpenSCAD parameter block.
- **Parametric OpenSCAD model** (`scad/key_profile.scad`) with two modes:
  - **3D mode:** an extruded blade and bow with a key-ring hole and the engraved profile name, exportable as STL.
  - **2D mode:** a 1:1 outline with a **20 mm scale bar**, so a paper print's scale can be checked.

### Interface

- 14 screens driven by **one encoder and two buttons**. Each input supports both a click and a long press, which doubles the number of available actions.
- Animated list selection, toast notifications, a two-page on-device help screen and brief control hints when the decoder or editor opens.

## Technical architecture

```
  Encoder (A/B + push) and CON / BAK buttons
          │  GPIO interrupts (encoder) · debounced polling (buttons)
          ▼
  ┌─────────────────┐     ┌──────────────────────┐     ┌──────────────────────┐
  │  Input layer    │────►│ Scene state machine  │────►│ Renderer (U8g2)      │──► SH1106 OLED
  │  ISR quadrature │     │ 14 screens; update + │     │ 1 KB frame buffer,   │    128×64 px, 0.23 mm
  │  click / hold   │     │ draw once per frame  │     │ I²C @ 400 kHz        │    key drawn 1:1
  └─────────────────┘     └──────────┬───────────┘     └──────────────────────┘
                                     │
           ┌─────────────────────────┼────────────────────────────┐
           ▼                         ▼                            ▼
  ┌─────────────────┐     ┌──────────────────────┐     ┌──────────────────────┐
  │ Geometry engine │     │ Persistence (NVS)    │     │ Export (USB serial)  │
  │ spec → mm → px  │     │ versioned blobs with │     │ text · JSON · keygen │
  │ cutter envelope │     │ in-place migration   │     │ cmd · OpenSCAD block │
  └─────────────────┘     └──────────────────────┘     └──────────┬───────────┘
                                                                  ▼
                                                       key_profile.scad (OpenSCAD)
                                                       → STL (3D print) · SVG (1:1 paper)
```

**Main loop.** Each frame runs the same sequence:

1. Sample the input state.
2. Clear the frame buffer.
3. Run the active screen's combined update-and-draw function.
4. Draw any toast overlay.
5. Push the whole buffer to the display.

The frame time `dt` is capped at 50 ms so animations and timers stay stable after a slow frame.

**Geometry engine.** All geometry is computed in **millimetres in a key-relative frame**: *x* is measured from the shoulder stop, and *h* is the height above the straight back edge. Standard formats (spec values in inches) and custom profiles both reduce to a height function `h(x)`. That function is sampled once per pixel column and converted to screen coordinates with the calibrated mm-per-pixel factors.

**Unified representation.** Standard-format keys can be converted into the custom-profile structure. As a result, a single exporter and a single OpenSCAD model serve both kinds of key.

**Repository layout**

```
platformio.ini          build configuration (ESP32-C3, Arduino, U8g2)
src/main.cpp            firmware: input, UI scenes, geometry, persistence, export
src/formats.h           key specification table (17 formats)
scad/key_profile.scad   parametric CAD model fed by the device's export
README.md               end-user guide
```

## Technology stack

| Layer | Technology |
|---|---|
| MCU | Espressif **ESP32-C3** (single-core 32-bit RISC-V, 160 MHz, 320 KB RAM, 4 MB flash) on a SuperMini module |
| Display | 1.3" **SH1106** 128×64 monochrome OLED, I²C at 400 kHz |
| Input | **EC11** quadrature rotary encoder with push switch, plus two tactile buttons |
| Carrier | C3-OLED-E adapter board that combines the MCU module, display and encoder |
| Firmware | **C++** on the Arduino-ESP32 core (2.0.17), built with **PlatformIO** (espressif32 7.0.0) |
| Libraries | **U8g2** (graphics and fonts), **Preferences** (NVS key-value storage), **Wire** (I²C) |
| Host link | Native USB CDC serial (the C3's built-in USB, no bridge chip), 115200 baud |
| CAD | **OpenSCAD** parametric model with STL and SVG export |
| Interop | JSON records; command-line output for the external keygen project |

## Engineering challenges

### Turning a display into a measuring instrument

The device only works if a millimetre on screen is really a millimetre.

- **Scale.** The SH1106 panel's nominal pixel pitch (about 0.23 mm) is the default scale. Calibration stores separate X and Y factors in flash. Values loaded from flash are range-checked (0.21 to 0.26 mm/px) so corrupt data cannot produce a nonsense scale.
- **Resolution near the pixel limit.** Depth increments across the supported formats range from **0.30 mm to 0.71 mm**, which is only **1.3 to 3.1 pixels** per depth step. This is why the MACS plausibility check and per-axis calibration matter.
- **Fitting the blade.** At 1:1 scale the active area is only about **29.4 × 14.7 mm**. Every cut position of all 17 formats fits on screen. On longer keys the tip bevel runs past the right edge and is clipped.
- **Parallax.** The cover glass is about 1.5 mm thick, so viewing at an angle shifts the line. The user guidance says to look straight down with one eye closed.

### One geometric model for any key shape

The cut edge is modelled as the **lower envelope** of all the shapes that remove material: each cut's cutter profile, the edge levels and the tip bevel. For each *x*, the edge height is the minimum of all of them:

- **Cutter shape.** Each cut is a V of included angle θ with an optional flat bottom (width *f*) and a rounded tip (radius *r*). The flanks rise at `cot(θ/2)` per unit of run. The round bottom meets the flank tangentially at `x = r·cos(θ/2)` and `h = r·(1 − sin(θ/2))`. That keeps the profile continuous, so the drawn line has no jumps.
- **Edge levels.** These are piecewise: flat runs joined by steps at any angle from 15° to 90°.
- **Tip.** A straight bevel at a set angle descends from the edge level to the tip point.

This one formulation covers Kwikset-style 90° V cuts, Schlage's 100° cuts, flat-bottom cuts and round-bottom cuts with no special cases.

### Keeping the firmware and the CAD model in agreement

A printed copy is only useful if it matches what was aligned on screen. The OpenSCAD model reimplements the same envelope math in OpenSCAD's functional language. It samples the edge every 0.05 mm and builds a polygon from the samples. Standard formats are converted to the custom representation before export, so one OpenSCAD exporter serves both kinds of key. The two implementations are currently kept in sync by hand.

### Editing that always moves the line

If a knob detent changed a value by less than one pixel, nothing visible would happen and the user could not tell whether the click registered. The editor therefore snaps every length or height value to the pixel grid first and then moves it by whole pixels. **Every click is guaranteed to move the drawn line by exactly one pixel.** Angles and cutter dimensions, which do not map directly to pixels, use fixed steps instead: 5°, 1°, 0.1 mm or 0.05 mm, depending on the parameter. Every adjustable value is clamped to a physically sensible range.

### Reliable input from a cheap mechanical encoder

EC11 encoders bounce, and they can stop between detents.

- **Encoder decoding.** An interrupt routine reads both encoder phases in **a single GPIO register read**, so the two phases are always sampled together. It updates a 16-entry Gray-code transition table that accumulates direction. A step is committed only when the encoder returns to its **resting detent** with at least two consistent transitions. Bounce and partial turns are rejected without any timing delay. The routine runs from IRAM and its lookup table lives in DRAM.
- **Buttons.** Each button is debounced (12 ms) and tells a **click** (on release) from a **long press** (650 ms) apart. The three push inputs (encoder switch, CON and BAK) therefore provide six distinct actions, in addition to rotation.

### Forward-compatible persistence on flash

Saved data is stored as fixed-layout binary blobs in NVS, with a schema version key. When the custom-profile structure gained new fields (step slopes and tip bevel angle), the change was handled as follows:

- The new fields were appended, so the old record layout is a **prefix** of the new one. The old layout is kept as a separate struct for reading legacy data.
- On boot, records in the old version are read, widened with sensible defaults and re-saved in the new format.
- The migration also swaps one superseded preloaded template for its corrected measurements, while keeping the user's name for it.

As a result, firmware updates do not wipe users' profiles.

### A rich interface on 128×64 pixels with three inputs

- **Scenes.** An immediate-mode, scene-based design keeps each of the 14 screens self-contained. Screen-entry hooks reset list positions and confirmation state.
- **Orientation flip.** The cuts-down setting mirrors the whole key drawing through a small set of "key-space" drawing helpers. Text placement is corrected so labels stay readable rather than mirrored.
- **Destructive actions** (delete, reset, erase) need a second press to confirm. Turning the knob cancels the confirmation.

## Implementation status

### Completed

| Area | Status |
|---|---|
| 17 standard formats, 1:1 outline rendering, per-cut decoder | Done |
| Bitting code output with MACS validation | Done |
| Parametric custom-profile editor (cuts, edge levels, tip, cutter) | Done |
| Ruler and per-axis calibration | Done |
| Flash persistence with schema versioning and migration | Done |
| USB export (text, JSON, keygen command, OpenSCAD block) | Done |
| OpenSCAD model (3D STL and 1:1 2D SVG with scale bar) | Done |
| On-device help, hints, settings | Done |

### Verification to date

- **Build:** compiles cleanly with no warnings from project code on PlatformIO espressif32 7.0.0 and the Arduino-ESP32 core 2.0.17 (rebuilt and checked December 2026).
- **Hardware testing:** **KW1, SC1 and SC4** (Kwikset and Schlage) are the most thoroughly tested formats. The other 14 formats use community-sourced spec data and have not each been checked against physical keys.
- **Custom-profile accuracy:** the preloaded example profile was measured from close-up photographs, to about ±0.2 mm.
- **Automated tests:** there is no automated test suite or CI yet. Testing so far is manual, on hardware.

### Planned (noted in source as deferred)

- **Double-sided (automotive) keys** and **tip-stopped keys**. Both were deliberately left out of the format table for now.

### Not implemented / current limitations

- **The 3D model is flat.** It has no keyway grooves. It is meant for comparing outlines, not for making a working key.
- **Export is one-way.** The device sends data to a PC; profiles cannot yet be imported from a PC.
- **Profile names are generated automatically** ("KEY 1", "KEY 2", …). They cannot be renamed on the device.
- **The tip bevel is clipped** on longer keys, as described above. All cut positions stay visible.
- **Accuracy is bounded by the pixel pitch** (about 0.23 mm) and by parallax through the cover glass.

## What this project demonstrates

- **Full product ownership** across hardware integration, firmware, user interface, applied geometry and a CAD pipeline, ending in a usable physical tool.
- **Precision under tight constraints:** millimetre-accurate rendering at about 18 KB of RAM, on a 1-bit 128×64 display, driven by three physical inputs.
- **Applied math in production code:** a closed-form cutter-envelope model, implemented consistently in two languages.
- **Robustness:** interrupt-safe input decoding, range-checked persisted data, versioned storage with migration, and confirmation guards on every destructive action.
- **Interoperability:** a structured JSON export and generated CAD and command-line output, so the device's results flow straight into existing tools.

## Credits and responsible use

- **Concept and key-spec data:** the "Key Copier" app for Flipper Zero by zinongli ([github.com/zinongli/KeyCopier](https://github.com/zinongli/KeyCopier), MIT License). The format table is derived from that app's data, with documented changes:
  - Added the 5-pin SC1 and 6-pin KW10 variants.
  - Changed the Schlage cut angle to its actual 100°.
  - Left out double-sided and tip-stopped keys.
- **Graphics:** [U8g2](https://github.com/olikraus/u8g2) by olikraus.
- **Key generation:** [keygen](https://github.com/GarthSnyder/keygen) by Garth Snyder is an external, separately maintained project. This device only prints compatible command lines for it.

This tool is intended for decoding keys you own or are authorized to work with, for example for locksmithing, lock-sport education, or recording your own keys.
