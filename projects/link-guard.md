# LinkGuard

**An Android app that checks every link before your browser opens it, deciding most links on the device in milliseconds.**

`Kotlin` · `Jetpack Compose` · `Coroutines` · `Retrofit / OkHttp` · `Ed25519` · `Python tooling` · `139 JVM unit tests`

> **Status:** pre-release, version 1.1.1. The on-device engine, the network second opinions and the warning UI are implemented and tested. Items still to do are listed under [Implementation status](#implementation-status).

*App screenshots have not been added yet.*

---

## Overview

LinkGuard registers itself as an Android browser. A user sets it as the default once. From then on, every link tapped in SMS, messaging apps, email or anywhere else goes through LinkGuard first:

1. An on-device engine looks at the link in a few milliseconds, with no network access.
2. Links the engine can clear open at once in the user's real browser, which they pick during setup.
3. Links it can't clear are checked in parallel by up to three outside services, within a few seconds at most.
4. If any check flags the link, the user sees a warning that explains why in plain language.

## The problem

Phishing on mobile mostly arrives as a link in a text message or chat: fake delivery fees, traffic fines, bank alerts. Phones make these links hard to judge:

- **The address is mostly hidden.** Small screens, link previews and tracking wrappers hide where a link really goes.
- **Addresses are easy to disguise.** Look-alike characters, misplaced `@` signs and other encoding tricks make one site look like another.
- **Existing protection checks too late or too little.** Browser-level protection runs after the page starts loading. Server-only checkers send every link a user taps to a third party.

LinkGuard checks the link at the moment it's tapped, before any browser loads it. It does as much of the work as possible on the phone, so ordinary browsing stays fast and private.

## Key features (implemented)

### Intercepting links

- **Registered as an Android browser** for `http`/`https` links, with a setup flow that asks the user to accept a privacy notice, pick their real browser, and set LinkGuard as the default.
- **Browser discovery** finds every browser installed on the device, without relying on a hardcoded list. LinkGuard leaves itself out of that list, and verified links always open in the browser the user chose.

### On-device verification engine

A synchronous engine that never throws and opens no network connections. It checks a link in stages:

- **Dangerous-scheme gate.** `javascript:`, `data:`, `intent://` and similar schemes are blocked outright and can't be overridden.
- **URL canonicalization** that produces exactly the same output as Google's reference Safe Browsing implementation, so hash lookups against Google's threat lists can match.
- **Registrable-domain extraction** using the Public Suffix List.
- **Structural checks** ("traps"): embedded redirect URLs, `@` tricks, raw or disguised IP addresses, punycode, mixed alphabets, look-alike brand names (homographs), executable downloads, non-standard ports, multiply-encoded addresses, URL shorteners, and more.
- **Allowlist** of known-good sites, hashed. Any structural red flag cancels an allowlist match, and hosts where anyone can publish content (e.g. Google Sites, Google Drive) are never treated as safe.
- **Local blocklist** matched by SHA-256 hash prefixes, using the same scheme as Google's Web Risk.
- **Explainable risk scoring.** The engine extracts features from the address (brand names in the wrong place, typosquatting distance, how risky the TLD is, phishing keywords in English and Hebrew, random-looking subdomains, and so on). A rule-based scorer turns them into a risk tier, and every point of the score can be explained to the user.
- **Verdict cache** keyed by hashes, so a repeat tap is instant and no addresses are stored on the device.

### Understanding real-world links

- **Link-wrapper unwrapping.** Gmail and Google Search (`google.com/url`), the Facebook, Messenger and Instagram link shims, YouTube's redirect and Outlook Safe Links wrap the real destination inside their own link. LinkGuard extracts the destination and checks it as if it had been tapped directly. The unwrapping only applies when the link matches a known wrapper exactly; anything ambiguous is treated as a possible open redirect.
- **"Sign in with…" (OAuth) links** from Google, Microsoft, Apple, Facebook and GitHub are recognised. The site the user returns to after signing in is checked too.
- **Disguised-host detection.** Some addresses are written so that a URL parser and a real browser disagree on which site they point to. LinkGuard also reads the host the way a browser does. If the two disagree, it warns the user and names the site the browser would actually open. *(Newest feature; implemented and tested.)*

### Second opinions, run in parallel

For links the engine can't clear, three independent checks run at the same time within a fixed time budget:

- **LinkGuard's verification backend.** A separate service that isn't part of this repository.
- **A threat-filtering DNS resolver** (Cloudflare 1.1.1.2), queried over DNS-over-HTTPS. Only the hostname leaves the device.
- **Google Safe Browsing** (v4 Lookup API), including Google's required attribution and hedged wording, and expiry of cached matches on schedule.

A failed or slow check counts as "no answer", never as "safe".

### Warning experience

- Clear warning screens that show the host the link *really* opens, which matters for wrapped and disguised links, plus a plain-language list of reasons.
- "Proceed anyway" is available, so a false positive never leaves the user stuck. It is the one exception for dangerous schemes, which can't be overridden.

### Privacy and observability

- Aggregate, hourly usage counts with **no URLs, hostnames, hashes or device identifiers**, uploaded only for completed hours.
- Crash reporting (Firebase Crashlytics) and session recording (Microsoft Clarity). Every screen that shows a link is fully masked in recordings, and session recording starts only after the user accepts the privacy notice.
- No link addresses in logs. The verdict cache and telemetry files are excluded from device backups and transfers.

## Architecture

```mermaid
flowchart TD
    T[Link tapped in any app] --> L[LinkGuard<br/>registered as default browser]
    L --> E{On-device engine<br/>milliseconds, no network}
    E -->|Dangerous scheme| B[Blocked, no override]
    E -->|Allowlisted, no red flags| O[Open in the user's chosen browser]
    E -->|Local blocklist match| W[Warning with reasons]
    E -->|Undecided| P[Parallel second opinions<br/>backend · DNS threat filter · Safe Browsing]
    P -->|Any check flags it| W
    P -->|Nothing flagged, local risk low or medium| O
    P -->|Nothing flagged, local risk high| W
```

### The engine pipeline

```
raw link
  → scheme gate
  → canonicalization (byte-compatible with Google's Safe Browsing reference)
  → disguised-host check → link-wrapper unwrapping (the destination re-enters the pipeline)
  → Public Suffix List lookup (registrable domain)
  → structural traps
  → verdict cache
  → allowlist (cancelled by any red flag)
  → local blocklist (SHA-256 hash prefixes)
  → feature extraction → rule scorer → minimum-risk overrides → verdict
```

| Verdict | Meaning |
|---|---|
| `SAFE_LOCAL` | Cleared on the device. Opens at once with no network call. |
| `BLOCK_SCHEME` | Dangerous scheme. Never opened. |
| `BLOCK_LOCAL` | Matched the on-device blocklist. |
| `UNKNOWN_LOW` / `MEDIUM` | Not cleared locally. Opens unless a second opinion flags it. |
| `UNKNOWN_HIGH` | Structural risk. Warns even when every reputation check comes back clean. |

### Design principles

- **Fail closed.** A damaged data file, an engine that hasn't loaded yet, a parse error or a blown time budget raises the risk tier. None of them can ever lower it.
- **Structure over reputation.** Red flags in the address's structure are facts about the link. A clean reputation result doesn't cancel them.
- **Pure-JVM core.** The engine package has no Android imports. Android-specific asset loading and storage sit behind interfaces, so the whole engine runs in plain JVM unit tests against the real, signed data files.
- **Data is signed.** Every data file the engine reads is packed into a custom binary container and signed with Ed25519. The signature covers the header too, so a valid file can't be relabelled or have its version rolled forward. A build tool packs and signs the human-editable sources. The private key never enters the repository.
- **Tunable without code changes.** Scoring weights, thresholds, time budgets and cache lifetimes live in a signed configuration file, not in code.

## Technology stack

| Area | Technology |
|---|---|
| Language and UI | Kotlin 2.0, Jetpack Compose, Material 3 |
| Platform | Android, min SDK 24, target SDK 36 |
| Concurrency | Kotlin coroutines (structured concurrency, timeouts, parallel fan-out) |
| Networking | Retrofit, OkHttp, Gson; DNS-over-HTTPS (JSON) |
| Cryptography | Ed25519 (the platform's on Android 13+, otherwise a pure-Kotlin RFC 8032 implementation), SHA-256 |
| Threat data | Google Safe Browsing v4 Lookup, Cloudflare 1.1.1.2, Public Suffix List, Unicode UTS-39 confusables |
| Observability | Firebase Crashlytics, Microsoft Clarity, custom aggregate telemetry |
| Tooling | Python asset packer and signer, Gradle (Kotlin DSL) |
| Testing | JUnit 4, kotlinx-coroutines-test |

## Interesting engineering challenges

**1. Canonicalization that has to match Google exactly.**
Hash-prefix lookups only work if this app hashes a URL exactly the way Google does. Any difference fails silently: the blocklist just never matches, with no error anywhere. The canonicalizer is a port of Google's reference implementation and works on raw bytes, not characters. Google's own published test vectors are a test suite here that must pass before any release. The work surfaced places where Google's documentation and its reference code disagree. For example, the reference code builds 7 host-name variants where the docs describe 5. In each case the reference code was followed, because matching Google's hashes is the whole point.

**2. Two parsers, two answers.**
That Google-compatible form exists for hashing, not for predicting where a browser will go, and some addresses are deliberately written so the two disagree. LinkGuard now reads each address both ways. Any disagreement is treated as a red flag in its own right, and the warning names the site the browser would really open.

**3. Open redirects vs. legitimate link wrappers.**
"A full web address hidden inside a link" is a classic redirect trick, and also exactly what Gmail, Facebook and Outlook do to every outbound link. Flagging them all buried users in false alarms, while the reputation checks only ever saw the wrapper. The fix lets known wrappers through only when they match exactly: a known host and path, exactly one destination parameter, nothing URL-like anywhere else, and a raw query that matches the parsed one. The destination then gets the full check as if tapped directly. Anything ambiguous keeps the original warning.

**4. A latency budget on every tap.**
LinkGuard sits between every tap and the browser, so it can never feel slow:

- **Instant loading.** Data files are stored uncompressed in the APK and mapped straight into memory. The engine loads when the app starts and after a reboot.
- **Enforced limits.** The test suite fails if verification exceeds 3 ms at the median, 8 ms at the 95th percentile or 25 ms at the 99th, or if loading takes more than 500 ms. These limits are checked on a desktop JVM, not measured on a phone.
- **Bounded waits.** Network checks run in parallel under a single deadline, so one slow service can't hold the screen.

**5. Fooling the eye: homographs and look-alikes.**
The confusables matcher maps Cyrillic, Greek, Armenian and full-width letters to the Latin letters they imitate. It deliberately does *not* treat digits as letters, because that would flag legitimate numeric domains as fake brands. A false positive there puts a warning in front of a real bank. Brand tokens cover both Latin and Hebrew spellings.

**6. Privacy by construction, not by policy.**

- **Hostname only to DNS.** The DNS check sends only the hostname, never the full address.
- **No browsing history on the phone.** The verdict cache stores truncated hashes, and is left out of backups because a list of hashes is still a browsing history.
- **Nothing identifying in telemetry.** Usage counts are bucketed by the hour and carry no identifiers.
- **Masked recordings.** Screens that show links are masked as a whole, not field by field, so a text label added later can't leak an address by accident.

## Testing

- **139 unit tests in 16 test classes, all passing**, running on the plain JVM against the real signed data files. A wrongly signed data file fails the build.
- **Coverage:**
  - Google's canonicalization test vectors and end-to-end verdict cases
  - link wrappers and OAuth links, including the open-redirect variants around them
  - disguised hosts, plus a list of ordinary addresses that must *not* be flagged
  - verdict-cache behaviour and the performance limits
  - telemetry
  - parsing of Safe Browsing and DNS-over-HTTPS responses
  - Ed25519, the Public Suffix List and confusables
- Recent security fixes ship with regression tests that reproduce the exact bypass they close.

## Implementation status

### Completed

- Default-browser interception, onboarding, browser discovery and hand-off
- On-device engine: all the stages above, with explainable scoring and the verdict cache
- Signed data files and the Python packing and signing tool
- Link-wrapper unwrapping, OAuth sign-in handling and disguised-host detection
- Parallel second opinions (backend, DNS threat filter, Safe Browsing) under a time budget
- Warning UI showing the real host and the reasons; screens that stay usable with very long addresses
- Aggregate telemetry, crash reporting and masked session recording behind a privacy notice

### Planned / not yet built

- **A real on-device threat feed.** The local blocklist currently holds only reserved self-test entries, which exercise the matching path end to end. It still needs to be filled from a real threat feed.
- **Over-the-air data updates.** Signed data files currently ship inside the APK. The container format already carries versions and signatures for remote delivery, but nothing downloads updates yet.
- **"Open now, warn later" for low-risk links.** Today every link the engine can't clear waits for the second opinions, bounded by the time budget. The plan is to open lower-risk links at once and warn afterwards if a check flags them.
- **Privacy-preserving backend lookups.** The backend currently receives the tapped address. The engine already keeps the full hashes needed to switch to hash-based confirmation.
- **A learned model.** The rule scorer is version 1. The feature set was designed so that a future on-device model can use the same inputs, and the two can be compared directly.
- **Commercial-ready Safe Browsing.** The Safe Browsing Lookup API is licensed for non-commercial use only, and its v4 is deprecated in favour of v5. It needs to be replaced by Web Risk, or by Safe Browsing v5 if that's allowed for the use case, before any commercial launch.
- **A "report a false positive" flow.** The verdict model expects one, but there's no screen for it yet.

### Known limitations

- The scoring thresholds were tuned by hand. They are designed to be retuned from aggregate telemetry.
- The DNS filter judges whole hostnames, so a phishing page hosted on an otherwise clean site gets past that one check.
- The list of known link wrappers is built into the code.

## Development history

| Milestone | Scope |
|---|---|
| 1 | On-device verification engine, signed data pipeline, warning UI |
| 2 | Aggregate telemetry; removed addresses from logs and backups |
| 3 | Crash reporting and masked session recording |
| 4 | Cloudflare DNS threat filter and Google Safe Browsing as parallel second opinions |
| 5 | OAuth sign-in handling; warning screens that cope with very long addresses |
| 6 | Link-wrapper unwrapping; closed a verdict-cache bypass |
| 7 | Disguised-host detection; warning shows the host the link really opens |

## Building and testing

```sh
./gradlew :app:testDebugUnitTest    # runs the full JVM test suite
./gradlew :app:assembleDebug        # builds a debug APK
```

Requires JDK 17 or 21. The Safe Browsing key, the Firebase configuration and the release signing credentials are all optional and supplied outside the repository. Without them the app still builds; it just skips the matching feature.
