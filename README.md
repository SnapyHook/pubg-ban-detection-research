# PUBG Mobile Regional Ban Detection System — Research Analysis

A technical, defensive security research write-up of PUBG Mobile's regional restriction and anti-bypass architecture — covering 5 security layers, 15 detection methods, client-to-server reporting, and why client-side spoofing fails server-side validation.

![Type](https://img.shields.io/badge/Type-Security%20Research-blue)
![Domain](https://img.shields.io/badge/Domain-Anti--Cheat%20%26%20Lua%20Analysis-red)
![Methods](https://img.shields.io/badge/Documented%20Methods-15%20%2F%205%20Layers-orange)
![Language](https://img.shields.io/badge/Reference%20Excerpts-Lua%20%2F%20Python%20Pseudocode-2C2D72?logo=lua)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Research%20Status-Complete-brightgreen)

> **Disclaimer:** This repository is published for **educational and security research purposes only**. It documents existing regional restriction and anti-bypass controls as observed during static and behavioral analysis. It **does not** provide a working bypass, exploit, or account-compromise method. Do not use this material to violate software terms of service, circumvent regional restrictions, or harm other users.

---

## Table of Contents

- [Security-Research Scope](#security-research-scope)
- [Overview](#overview)
- [Research Summary](#research-summary)
- [Key Findings](#key-findings)
- [Complete Detection Methods Table](#complete-detection-methods-table)
- [Detection Mechanisms](#detection-mechanisms)
- [Architecture and Detection Flow](#architecture-and-detection-flow)
- [Research Methodology](#research-methodology)
- [Repository Structure](#repository-structure)
- [Documentation and Reference Index](#documentation-and-reference-index)
- [Ethical Considerations and Disclosure](#ethical-considerations-and-disclosure)
- [Contributing](#contributing)
- [Related Resources and Repositories](#related-resources-and-repositories)
- [License and Attribution](#license-and-attribution)

---

## Security-Research Scope

This work analyzes a defensive control system — regional restriction and anti-spoofing enforcement — and explains why its server-side design defeats client-side tampering.

- **In scope:** Static analysis of decompiled client Lua logic, documented client API calls (`Client.*`, `logic_cloud_game:*`, `HDmpveRemote`), telemetry payloads, remote configuration flags, and server-side validation concepts.
- **Out of scope / not included:** Working bypass implementations, anti-cheat evasion, vulnerability exploits, game binaries, decompiled proprietary script archives, or real user/account data.
- **Artifact nature:**
  - `examples/*.lua` are reconstructed/excerpted **reference Lua snippets** for reading — they are not standalone scripts (they depend on the game's internal `Client`, `logic_cloud_game`, `HDmpveRemote`, and UI globals).
  - `examples/server-validation.md` contains **Python-like pseudocode** explicitly marked as a conceptual representation of server logic; it is not production server source code.
  - All findings, tables, and server-side rules reflect the state documented at the time of research; live game configurations controlled by remote config can change at any time.

---

## Overview

This repository contains a technical analysis of PUBG Mobile's regional restriction and ban detection system. The research documents the multi-layered security architecture used to enforce geographical restrictions and prevent circumvention attempts.

### What This Research Covers

- **Client-side detection mechanisms** — VPN state, timezone names/offsets, mobile carrier MCC, device platform, CPU architecture, iOS audit flags, and language headers
- **Server-side validation systems** — IP geolocation, IP-to-carrier matching, independent VPN databases, device fingerprinting, and historical account signals
- **Ban enforcement logic** — trigger conditions, `GEMReportSubEvent` telemetry, and escalation to long-term (documented as 10-year) account suspensions
- **Multi-layer security architecture** — 5 distinct security layers and 15 documented detection methods
- **Why bypass attempts fail** — technical analysis of the client-override vs. server-truth mismatch problem

### What This Research Does NOT Cover

- Working bypass methods (none were found that persist without server-side mismatch)
- Unpatched exploits or vulnerabilities (none were found)
- Account compromise techniques
- Instructions for evading Terms of Service enforcement

---

## Research Summary

### Current Status: All Known Bypasses Documented Are Patched

The analysis concludes that PUBG Mobile implements a **5-layer security architecture** that makes persistent regional-restriction bypass attempts functionally self-defeating:

1. **Layer 1 — Client-side detection:** Local checks (can be tampered with, but tampering is observable).
2. **Layer 2 — Server-side validation:** Independent server checks (cannot be bypassed by editing client return values).
3. **Layer 3 — Hardware fingerprinting:** Persistent device-level identification.
4. **Layer 4 — Account tracking:** Historical account, device-association, and behavioral records.
5. **Layer 5 — Real-time monitoring:** Continuous network and behavioral analysis.

### Why Bypasses Fail

```text
Client Override → Server Independently Validates → Reported vs. Actual Mismatch → Telemetry Flagged → Enforcement
```

The server cross-checks client-reported values against:

- IP geolocation data
- Network carrier / ASN information
- Device hardware fingerprints
- Account history and device-association history
- Real-time traffic and behavioral patterns

**Documented result:** mismatches between reported and independently observed signals contribute to automatic flagging and account suspension rather than silently allowing the session.

---

## Key Findings

### 1. Server-Side Authority Over Client Claims

Client checks alone are not trusted. Even when client-side Lua checks pass, the server evaluates IP geolocation, carrier mappings, and device/account history. A spoofed timezone (e.g. `America/New_York`) combined with an observed IP in a restricted geography (`Asia/Shanghai`) produces a **mismatch signal**.

### 2. Detection Methods Overview

The headline detection methods and their properties:

| Method | Type | Bypassable (per findings) | Notes |
|--------|------|---------------------------|-------|
| VPN Detection | Client + Server | No | Dual-layer verification (`Client.IsSystemVPNOpened()` + IP/VPN intelligence) |
| Timezone Check | Client + Server | No | Validated against IP geolocation and forbidden timezone lists |
| Carrier Detection (MCC) | Client + Server | No | MCC values cross-referenced with IP/network provider |
| Device Platform | Client + Server | No | Verified via platform identifiers and app environment |
| Hardware Fingerprint | Server | No | Persistent composite device identifier |
| IP Geolocation | Server | No | Independent server-side lookup |
| Account History | Server | No | Historical login and device-association analysis |
| Network Analysis | Server | No | Real-time traffic and connection analysis |

See [Complete Detection Methods Table](#complete-detection-methods-table) below and [`assets/detection-table.md`](assets/detection-table.md) for all 15 methods.

### 3. Ban Trigger Conditions

According to the analysis in [`docs/CODE_FLOW_ANALYSIS.md`](docs/CODE_FLOW_ANALYSIS.md) and [`docs/BAN_BYPASS_ANALYSIS.md`](docs/BAN_BYPASS_ANALYSIS.md), enforcement (documented as a **10-year ban**) is associated with combinations of:

1. Client-side check outcomes indicating restricted-region signals
2. Multiple mismatches between client-reported values and server-observed values (interpreted as spoofing)
3. Hardware fingerprints matching previously flagged/banned devices
4. Suspicious or repeated behavioral patterns and repeated bypass attempts

### 4. Remote-Configurable Enforcement Gate

The ban check is gated by remote configuration rather than being purely hardcoded:

- `logic_tt_ban:GetTTBlockType()` reads `HDmpveRemote.HDmpveRemoteConfigGetInt("SkipNewPlayerEventCheck", defaultValue)`.
- Default `BlockType` depends on `Client.GetPublishRegion()` — `GLOBAL` and `FIT` publish regions default to `CheckAndBlock`, others default to `Disable`.
- `CheckIfCanCreateRole()` branches to `WebClientCheckFlow` (`logic_cloud_game:IsCloudGameWeb()`) or native flow (function spelled `NatvieClientCheckFlow` in the original Lua).

### 5. Evolution Over Time

The system evolved from early client-only checks (2020: basic timezone + simple VPN check) through carrier checks and encoded configuration lists (2021), to server-side validation and hardware fingerprinting (2022 onward). See [`research/timeline.md`](research/timeline.md) for the full timeline.

---

## Complete Detection Methods Table

Mirrored from [`assets/detection-table.md`](assets/detection-table.md):

| # | Method | Client Function | Server Validation | Type | Bypassable | Effectiveness |
|---|--------|----------------|-------------------|------|-----------|---------------|
| 1 | VPN Detection | `IsSystemVPNOpened()` | IP range check | Hybrid | No | ⭐⭐⭐⭐⭐ |
| 2 | Timezone Check | `GetTimezoneName()` | IP geolocation | Hybrid | No | ⭐⭐⭐⭐⭐ |
| 3 | Carrier Detection | `GetCarrierInfo()` | IP carrier match | Hybrid | No | ⭐⭐⭐⭐⭐ |
| 4 | Platform Detection | `GetDevicePlatformName()` | App signature | Hybrid | No | ⭐⭐⭐⭐ |
| 5 | Architecture | `GetAndroidSOVersion()` | APK validation | Client | No | ⭐⭐⭐ |
| 6 | iOS Audit | `IsIOSCheck()` | Receipt validation | Client | No | ⭐⭐⭐ |
| 7 | Language | `GetSystemLanguage()` | HTTP headers | Hybrid | No | ⭐⭐⭐⭐ |
| 8 | IP Geolocation | N/A | MaxMind/IP2Location | Server | No | ⭐⭐⭐⭐⭐ |
| 9 | Hardware Fingerprint | Multiple | SHA256 hashing | Server | No | ⭐⭐⭐⭐⭐ |
| 10 | Account History | N/A | Database query | Server | No | ⭐⭐⭐⭐⭐ |
| 11 | Network Analysis | N/A | Traffic patterns | Server | No | ⭐⭐⭐⭐ |
| 12 | Behavioral Analysis | N/A | ML models | Server | No | ⭐⭐⭐⭐ |
| 13 | Browser Detection | `GetBrowserBrand()` | User-Agent | Hybrid | No | ⭐⭐⭐ |
| 14 | Time Offset | `GetTimeOffset()` | Calculation | Hybrid | No | ⭐⭐⭐⭐ |
| 15 | Remote Config | N/A | Server-side | Server | No | ⭐⭐⭐⭐⭐ |

> Category counts differ slightly across notes (`docs/DETECTION_MECHANISMS.md` groups methods as 7 client / 5 server / 3 hybrid, while the table above classifies by per-method execution surface); all sources agree on the **15 methods** and **5 layers**.

---

## Detection Mechanisms

### 1. VPN Detection System

**Client-side:**

```lua
Client.IsSystemVPNOpened()
logic_cloud_game:IsClientVPNConnected()
```

**Remote config gate:** `HDmpveRemote.HDmpveRemoteConfigGetInt("NewPlayerVPNCheck", 1)`

**Server-side (documented):**

- IP address analysis against VPN/datacenter intelligence
- Traffic pattern and connection stability analysis

**Effectiveness (as documented):** High — server independently evaluates network origin even if client VPN flags are altered.

### 2. Timezone Detection System

**Client-side:**

```lua
Client.GetTimezoneName()
logic_cloud_game:GetClientTimeZone()
```

**Forbidden timezone examples documented in the research** (lowercased comparison; Android list vs. iOS `_cn` suffix check):

- `asia/shanghai`
- `asia/chongqing`
- `asia/chunkking` (present in the reconstructed list in `examples/client-side-detection.lua`)
- `asia/harbin`
- `asia/urumqi`
- `prc`

**Remote config gate:** `NewPlayerTZCheck` (default `1`). On Android the client decodes and compares `logic_tt_ban.InvalidConfig.InvalidTimezone`; on iOS it checks `StringUtil.Ends(tzName, "_cn")`.

**Server-side:** IP-based timezone derivation and UTC offset cross-checking (`Client.GetTimeOffset()` / `time_offset` telemetry).

**Effectiveness (as documented):** High — server derives expected timezone from IP geolocation independently of system settings.

### 3. Mobile Carrier Detection (MCC)

**Client-side:**

```lua
Client.GetCarrierInfo()  -- Android (returns JSON array with mcc fields)
Client.GetOperator()     -- iOS
```

**Detection logic documented:**

- Android parses `carrierInfoStrs = json.decode(...)` and checks `string.lower(s.mcc) == "cn"`, comparing `foundForbidenOperatorCount` against `#carrierInfos`.
- iOS inspects `Client.GetOperator()` region/country signals.
- Remote config gate: `NewPlayerMCCCheck` (default `1`).

**Server-side:** IP-to-carrier mapping and network provider verification.

### 4. Hardware Fingerprinting

**Inputs referenced in client code:**

- Device model (`Client.GetPhoneType()` / `Client.GetDeviceType()`)
- OS version and build properties (`DeviceOSInfo.InfoList`, `Client.GetOSVersion()`)
- CPU architecture (`Client.GetAndroidSOVersion()`)
- Memory and device class signals

**Server-side processing (documented):**

- Computes a composite fingerprint (documented as hashed, e.g. SHA-256 over canonical attributes)
- Associates accounts with device fingerprints over time
- Flags repeat offenses originating from a previously flagged device

### 5. Server-Side Telemetry and Validation

**Reporting call documented in client Lua:**

```lua
Client.GEMReportSubEvent(GameFrontendHUD, "GRomeLinkEvent", "NewPlayerEvent", {
    entry,          -- Detection step (1-5)
    openid,         -- Account identifier
    vpn_status,     -- VPN detection result
    timezone,       -- Detected timezone
    carrier_info,   -- Mobile carrier data
    client_type,    -- Native vs. cloud gaming
    time_offset,    -- UTC offset
    language        -- HTTP Accept-Language / locale
})
```

See [`examples/reporting-mechanism.lua`](examples/reporting-mechanism.lua) for the event reporter wrapper (`EventTypes`: `LOGIN = "LoginEvent"`, `DETECTION = "NewPlayerEvent"`, `BAN = "BanEvent"`, `APPEAL = "AppealEvent"`), and [`examples/server-validation.md`](examples/server-validation.md) for pseudocode of the mismatch rules.

---

## Architecture and Detection Flow

### Five-Layer Security Model

```mermaid
flowchart TD
    L1["Layer 1: Client-Side Detection<br/>(VPN, timezone, carrier, platform, arch, iOS audit, language)"]
    L2["Layer 2: Server-Side Validation<br/>(IP geolocation, carrier mapping, VPN intelligence, cross-checks)"]
    L3["Layer 3: Hardware Fingerprinting<br/>(Model, OS, architecture, build properties → device ID)"]
    L4["Layer 4: Account Tracking<br/>(Login history, device associations, behavioral history)"]
    L5["Layer 5: Real-Time Monitoring<br/>(Traffic analysis, anomaly signals, risk scoring)"]
    L1 -->|"Reports via GEMReportSubEvent"| L2
    L2 --> L3
    L3 --> L4
    L4 --> L5
    L5 --> D{"Server risk / mismatch decision"}
    D -->|"Consistent signals"| OK["Allow login / role creation"]
    D -->|"Spoofing or banned fingerprint signals"| BN["Enforcement<br/>(up to documented 10-year ban)"]
```

### Login-to-Decision Flow (`logic_tt_ban`)

This diagram follows `logic_tt_ban:CheckIfCanCreateRole()` and `GetTTBlockType()` as traced in [`docs/CODE_FLOW_ANALYSIS.md`](docs/CODE_FLOW_ANALYSIS.md):

```mermaid
flowchart TD
    A["Login request / role creation<br/>(login_module:reqLoginLobby)"] --> B["logic_tt_ban:CheckIfCanCreateRole()"]
    B --> C["GetTTBlockType() reads remote config<br/>SkipNewPlayerEventCheck"]
    C --> D{"BlockType mode"}
    D -->|"Disable"| Z["Return true (allow)"]
    D -->|"CheckAndBlock / CheckAndUnblock"| E{"logic_cloud_game:IsCloudGameWeb()?"}
    E -->|"Yes"| F["WebClientCheckFlow(mode)"]
    E -->|"No"| G["NatvieClientCheckFlow(mode)<br/>(identifier spelling as in client Lua)"]
    G --> H["Step 1: VPN check (NewPlayerVPNCheck)<br/>Step 2: Timezone check (NewPlayerTZCheck)<br/>Step 3: Carrier MCC check (NewPlayerMCCCheck)"]
    H --> I["Report telemetry via GEMReportSubEvent<br/>(GRomeLinkEvent / NewPlayerEvent)"]
    F --> I
    I --> J["Server cross-validates IP, timezone, carrier,<br/>device fingerprint, account history"]
    J --> K{"Mismatch or forbidden policy match?"}
    K -->|"No"| Z
    K -->|"Yes"| M["Block / ban enforcement"]
```

---

## Research Methodology

The methodology is documented in full in [`research/methodology.md`](research/methodology.md). Summary of approaches:

1. **Static analysis** — Decompiling and reading client Lua scripts (`logic_tt_ban.lua`, `bp_global.lua`, `login_module.lua`, `device_module.lua`, `HDmpveRemote.lua`), tracing function calls and remote config keys, and diffing versions.
2. **Dynamic analysis** — Observing runtime login behavior and outcomes of test scenarios in controlled test environments.
3. **Network / behavioral observation** — Monitoring login-time client-server communication patterns and server responses to inconsistent signals.
4. **Comparative analysis** — Comparing system behavior across client versions/patches (see [`research/timeline.md`](research/timeline.md)).

### Key Client Source Paths Analyzed

These are paths **inside the analyzed client script tree** (referenced in the docs, not files shipped in this repo):

```text
/client/logic/login/logic_tt_ban.lua          # Main regional ban / detection logic
/client/umg/bp_global.lua                     # GlobalData, publish region & iOS checks
/client/logic/login/login_module.lua          # Login flow (reqLoginLobby)
/client/logic/login/LoginHandler.lua          # Login packet send / response handling
/client/logic/login/device_module.lua         # Device information collection
/client/logic/HDmpveRemote/HDmpveRemote.lua   # Remote configuration values
```

### Summary of Key Client Globals

See [`assets/function-reference.md`](assets/function-reference.md) for the full reference table of functions such as:

- `Client.IsSystemVPNOpened()`, `logic_cloud_game:IsClientVPNConnected()`
- `Client.GetTimezoneName()`, `logic_cloud_game:GetClientTimeZone()`
- `Client.GetCarrierInfo()`, `Client.GetOperator()`, `Client.GetDevicePlatformName()`
- `Client.GetAndroidSOVersion()`, `Client.GetPhoneType()`, `Client.GetPublishRegion()`
- `HDmpveRemote.HDmpveRemoteConfigGetInt(key, default)`
- `Client.GEMReportSubEvent(...)`

---

## Repository Structure

All files below are committed in this repository and linked with verified relative paths:

| Path | Description |
|---|---|
| [`README.md`](README.md) | Research overview, findings, architecture, and index (this file) |
| [`LICENSE`](LICENSE) | MIT License |
| [`docs/SUMMARY.md`](docs/SUMMARY.md) | Concise reference summary of the entire research |
| [`docs/DETECTION_MECHANISMS.md`](docs/DETECTION_MECHANISMS.md) | Detailed analysis of the 15 detection methods, config flags, and checks |
| [`docs/CODE_FLOW_ANALYSIS.md`](docs/CODE_FLOW_ANALYSIS.md) | Step-by-step execution trace from login to ban enforcement |
| [`docs/BAN_BYPASS_ANALYSIS.md`](docs/BAN_BYPASS_ANALYSIS.md) | Historical bypass mechanism, why it worked initially, and why it now fails |
| [`docs/TECHNICAL_DEEP_DIVE.md`](docs/TECHNICAL_DEEP_DIVE.md) | Advanced notes: remote config, forbidden lists, fingerprinting, traffic analysis |
| [`research/findings.md`](research/findings.md) | Executive findings and evidence summary per finding |
| [`research/methodology.md`](research/methodology.md) | Research methodology, tools, and validation approach |
| [`research/timeline.md`](research/timeline.md) | Research project phases and historical evolution of the defense |
| [`examples/client-side-detection.lua`](examples/client-side-detection.lua) | Reference Lua excerpts for VPN, timezone, and carrier checks |
| [`examples/reporting-mechanism.lua`](examples/reporting-mechanism.lua) | Reference Lua telemetry reporting structure (`EventReporter`) |
| [`examples/server-validation.md`](examples/server-validation.md) | Python-style pseudocode of server-side cross-validation logic |
| [`assets/detection-table.md`](assets/detection-table.md) | Complete 15-method comparison table |
| [`assets/function-reference.md`](assets/function-reference.md) | Client function reference (`Client.*` / `logic_cloud_game` APIs) |

---

## Documentation and Reference Index

- **Start here for a quick read:** [`docs/SUMMARY.md`](docs/SUMMARY.md) → [`research/findings.md`](research/findings.md)
- **Deep technical read:** [`docs/DETECTION_MECHANISMS.md`](docs/DETECTION_MECHANISMS.md) → [`docs/CODE_FLOW_ANALYSIS.md`](docs/CODE_FLOW_ANALYSIS.md) → [`docs/TECHNICAL_DEEP_DIVE.md`](docs/TECHNICAL_DEEP_DIVE.md)
- **Why bypasses fail:** [`docs/BAN_BYPASS_ANALYSIS.md`](docs/BAN_BYPASS_ANALYSIS.md) and [`examples/server-validation.md`](examples/server-validation.md)

---

## Ethical Considerations and Disclosure

### Research Ethics

This research was conducted to:

- Understand defensive regional enforcement and anti-spoofing design
- Document how client-server trust boundaries and telemetry mismatches work
- Share defensive and reverse-engineering methodology with the security community

This repository intentionally does **not** ship working bypasses, exploits, or instructions aimed at cheating or unauthorized access.

### Legal & Compliance Notice

Interact with online games only in accordance with their publisher's Terms of Service and applicable law. Attempting to circumvent regional restrictions or anti-cheat systems can violate contractual terms, trigger automated enforcement (such as long-term account suspension or device-level blocks), and in certain jurisdictions or circumstances raise additional legal exposure. The authors do not encourage or condone such activity.

### Responsible Disclosure

No vulnerabilities were found during this research; the documented security mechanisms are **working as designed** from an anti-bypass standpoint. If future analysis uncovers a genuine security vulnerability affecting users or the platform, it should be reported privately to the vendor rather than published as an exploit.

---

## Contributing

Contributions that improve accuracy and documentation quality are welcome.

### What We Accept

- Documentation improvements and formatting fixes
- Technical corrections backed by evidence (file/function references or version context)
- Additional defensive analysis of client/server trust boundaries
- Translations that preserve the non-bypass scope

### What We Do Not Accept

- Pull requests adding working regional-ban or anti-cheat bypasses
- Exploit code, leaked proprietary binaries/decompiled script dumps, or captured account credentials/HARs
- Content promoting Terms of Service abuse

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b docs/improvement`)
3. Commit your changes (`git commit -am "docs: describe your change"`)
4. Push to your fork and open a Pull Request

---

## Related Resources and Repositories

### External References

- [PUBG Mobile Official](https://www.pubgmobile.com/)
- [Tencent Anti-Cheat Expert (ACE)](https://intl.cloud.tencent.com/product/ace)
- [GitHub Topic: mobile-security](https://github.com/topics/mobile-security)

### Other Public Repositories by SnapyHook

- [`ida-re-utils`](https://github.com/SnapyHook/ida-re-utils) — Minimal IDA Pro Python utilities for byte-pattern scanning and function byte dumping.
- [`UE4-LuaScripting-Pipeline`](https://github.com/SnapyHook/UE4-LuaScripting-Pipeline) — Documentation and reference snippets for Lua VM discovery and script execution pipelines in UE4.
- [`Aob_Scanner-Dll_Injector`](https://github.com/SnapyHook/Aob_Scanner-Dll_Injector) — Public memory signature scanning and DLL injection utility repository.

---

## License and Attribution

This research is released under the **MIT License** — see [`LICENSE`](LICENSE) for details.

If you reference this research in your work, please cite:

```text
PUBG Mobile Regional Ban Detection System - Research Analysis
https://github.com/SnapyHook/pubg-ban-detection-research
```

### Contact & Feedback

- **Issues:** [github.com/SnapyHook/pubg-ban-detection-research/issues](https://github.com/SnapyHook/pubg-ban-detection-research/issues)
- **Discussions:** [github.com/SnapyHook/pubg-ban-detection-research/discussions](https://github.com/SnapyHook/pubg-ban-detection-research/discussions)
- **Discord / Telegram:** `@SnapyHook`

---

**Research Status:** Complete (documented findings as of December 2025). Live remote configuration values and server rules may evolve independently of this document.
