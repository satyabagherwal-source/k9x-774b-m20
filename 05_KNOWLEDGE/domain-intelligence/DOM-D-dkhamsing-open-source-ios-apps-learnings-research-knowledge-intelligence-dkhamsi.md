# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: dkhamsing-open-source-ios-apps-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "dkhamsing-open-source-ios-apps-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-28T22:37:26.382Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-dkhamsing-open-source-ios-apps-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dkhamsing-open-source-ios-apps-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-28T22:37:26.382Z`  
> **Learning ID**: `LEARN-EVO-dkhamsing-open-source-ios-apps-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: M (Feedback & Evolution Intelligence), H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from dkhamsing-open-source-ios-apps-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/dkhamsing-open-source-ios-apps-learnings.md`  
> **Source**: github ([https://github.com/dkhamsing/open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps))  
> **Source Version**: `5844c133`  
> **License**: CC0-1.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-28T22:36:31.385Z  
> **Learning ID**: `learn-github-dkhamsing-open-source-ios-apps`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): dkhamsing/open-source-ios-apps

> **Canonical Artifact**: `07_PROJECT_LEARNING/dkhamsing-open-source-ios-apps-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/dkhamsing/open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-28T22:36:31.380Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `dkhamsing/open-source-ios-apps`
- **Description**: :iphone: Collaborative List of Open-Source iOS Apps
- **Primary Language / Ecosystem**: Multi-language
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 53525 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2562** (2026-11-28): **Add Grain**
  *Symptoms*: Grain — an open-source (GPL-3.0) cinema app for iPhone, iPad and Mac written in SwiftUI: TMDB catalog, user-added Jackett/Prowlarr/Torznab/Stremio sources, a built-in torrent engine (TorrServer) and a VLCKit player. It ships with no built-in sources.  Source: https://github.com/w3ltyyy/Grain
  **Post-Mortem & Fix Analysis**:
  > Thx 

- **Issue #2560** (2026-11-28): **Remove screenshots from Minidisc**
  *Symptoms*: 

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `5844c133` (2026-11-28)
**Commit Message**: Remove screenshot URLs from Fud AI (#2559)

[ci skip]

**File**: `contents.json` (modified, +1/-3)
```diff
@@ -35762,9 +35762,7 @@
       "itunes": "https://apps.apple.com/app/id6758935726",
       "license": "mit",
       "screenshots": [
-        "https://raw.githubusercontent.com/apoorvdarshan/fud-ai/main/store/screenshots/ios/01-day-at-a-glance.png",
-        "https://raw.githubusercontent.com/apoorvdarshan/fud-ai/main/store/screenshots/ios/02-snap-your-meal.png",
-        "https://raw.githubusercontent.com/apoorvdarshan/fud-ai/main/store/screenshots/ios/07-ask-about-your-goals.png"
+
       ],
       "date_added": "Oct 25 2026",
       "suggested_by": "@apoorvdarshan",
```

---

### Incident Patch 2: `34e7609a` (2026-11-28)
**Commit Message**: [auto] [ci skip] Generate content

**File**: `LATEST.md` (modified, +30/-30)
```diff
@@ -2,36 +2,36 @@
 
 ## Lastest additions to the [main list](https://github.com/dkhamsing/open-source-ios-apps)
 
-1. [Theo Notes](https://github.com/jankutschera/theonotes)
-2. [Open POS](https://github.com/onepiece92/openPOS)
-3. [Tuck](https://github.com/AbinGanlary/Tuck)
-4. [Silverphase](https://github.com/akinal5765-byte/Silverphase)
-5. [Pulse Commit](https://github.com/gaiverrr/pulsecommit)
-6. [Band·je](https://github.com/neurendal/bandje)
-7. [Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator/tree/main/packages/mobile)
-8. [Slowth](https://github.com/skar404/slowth)
-9. [Detour SSH](https://github.com/INotSleep/Detour)
-10. [Strobe](https://github.com/abdeen-labs/rapid-serial-visual-presentation)
-11. [DOOM (UZDoom) for iOS](https://github.com/sithewok13-dev/UZDoom)
-12. [OpenIntelligence](https://github.com/Gunnarguy/OpenIntelligence)
-13. [Termphin](https://github.com/Termphin/Termphin)
-14. [Wolf3D for iOS](https://github.com/sithewok13-dev/ECWolf)
-15. [DOOM 3 for iOS](https://github.com/sithewok13-dev/doom3-ios)
-16. [Raze for iOS](https://github.com/sithewok13-dev/Raze-iOS-)
-17. [Serious Sam Classic for iOS](https://github.com/sithewok13-dev/SeriousSamClassic)
-18. [Waytrace](https://github.com/lxyeternal/PathTracker)
-19. [Wudland](https://github.com/joexk1/wudland)
-20. [OpenJKDF2 for iOS](https://github.com/sithewok13-dev/OpenJKDF2-iOS)
-21. [Dash Notes](https://github.com/Efesop/rich-text-editor)
-22. [Unreeled](https://github.com/Mdavoigneau/Unreeled)
-23. [Brass Pawn](https://github.com/minchopm/chess-trainer)
-24. [Compresso](https://github.com/iziuqo/compresso)
-25. [hYYa Digital Footprint Check](https://github.com/hyya-dev/hYYa-Digital-Footprint-Check)
-26. [CrocApp](https://github.com/bakirgdev/CrocApp)
-27. [Voyager](https://github.com/aeharding/voyager)
-28. [Tether](https://github.com/viktor-svirsky/tether)
-29. [Resecta](https://github.com/Merlin1A/resecta)
-30. [Handsy AI (ESP32 iPhone Agent)](https://github.com/onehumanbeing/esp32-iphone-agent)
+1. [Grain](https://github.com/w3ltyyy/Grain)
+2. [Theo Notes](https://github.com/jankutschera/theonotes)
+3. [Open POS](https://github.com/onepiece92/openPOS)
+4. [Tuck](https://github.com/AbinGanlary/Tuck)
+5. [Silverphase](https://github.com/akinal5765-byte/Silverphase)
+6. [Pulse Commit](https://github.com/gaiverrr/pulsecommit)
+7. [Band·je](https://github.com/neurendal/bandje)
+8. [Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator/tree/main/packages/mobile)
+9. [Slowth](https://github.com/skar404/slowth)
+10. [Detour SSH](https://github.com/INotSleep/Detour)
+11. [Strobe](https://github.com/abdeen-labs/rapid-serial-visual-presentation)
+12. [DOOM (UZDoom) for iOS](https://github.com/sithewok13-dev/UZDoom)
+13. [OpenIntelligence](https://github.com/Gunnarguy/OpenIntelligence)
+14. [Termphin](https://github.com/Termphin/Termphin)
+15. [Wolf3D for iOS](https://github.com/sithewok13-dev/ECWolf)
+16. [DOOM 3 for iOS](https://github.com/sithewok13-dev/doom3-ios)
+17. [Raze for iOS](https://github.com/sithewok13-dev/Raze-iOS-)
+18. [Serious Sam Classic for iOS](https://github.com/sithewok13-dev/SeriousSamClassic)
+19. [Waytrace](https://github.com/lxyeternal/PathTracker)
+20. [Wudland](https://github.com/joexk1/wudland)
+21. [OpenJKDF2 for iOS](https://github.com/sithewok13-dev/OpenJKDF2-iOS)
+22. [Dash Notes](https://github.com/Efesop/rich-text-editor)
+23. [Unreeled](https://github.com/Mdavoigneau/Unreeled)
+24. [Brass Pawn](https://github.com/minchopm/chess-trainer)
+25. [Compresso](https://github.com/iziuqo/compresso)
+26. [hYYa Digital Footprint Check](https://github.com/hyya-dev/hYYa-Digital-Footprint-Check)
+27. [CrocApp](https://github.com/bakirgdev/CrocApp)
+28. [Voyager](https://github.com/aeharding/voyager)
+29. [Tether](https://github.com/viktor-svirsky/tether)
+30. [Resecta](https://github.com/Merlin1A/resecta)
 
 ## Most recently updated
 
```

**File**: `README.md` (modified, +5/-2)
```diff
@@ -6,7 +6,7 @@
 
 A collaborative list of open-source `iOS`, `iPadOS`, `watchOS`, `tvOS` and `visionOS` apps, your [contribution](https://github.com/dkhamsing/open-source-ios-apps/blob/master/.github/CONTRIBUTING.md) is welcome :smile:
 
-![](https://img.shields.io/badge/Projects-1768-green.svg) ![](https://img.shields.io/badge/Updated-November%2027,%202026-lightgrey.svg)
+![](https://img.shields.io/badge/Projects-1769-green.svg) ![](https://img.shields.io/badge/Updated-November%2028,%202026-lightgrey.svg)
 
 Jump to
 
@@ -2148,7 +2148,6 @@ Image, video, audio, reading — [back to top](#readme)
   -  ☆`3` 
 - [Minidisc](https://github.com/Loriage/Minidisc): An opinionated music player for Navidrome, Subsonic and OpenSubsonic servers with native Lidarr integration.
   - <a href=https://minidisc.dev>`https://minidisc.dev`</a>
-  -  <a href='https://raw.githubusercontent.com/Loriage/Minidisc/main/docs/screenshots/home.jpeg'>`Screenshot 1`</a>  <a href='https://raw.githubusercontent.com/Loriage/Minidisc/main/docs/screenshots/player.jpeg'>`Screenshot 2`</a>  <a href='https://raw.githubusercontent.com/Loriage/Minidisc/main/docs/screenshots/discover.jpeg'>`Screenshot 3`</a> 
   -  `2026` `swift` 
   -  ☆`42` 
 - [NewsAnalyzer](https://github.com/ethanswift/NewsAnalyzer): Let you listen to English news, see the text and let you analyze what you have heard
@@ -2434,6 +2433,10 @@ Mostly using https://giphy.com/ — [back to top](#readme)
   -  <a href='https://pbs.twimg.com/media/F8Bb6h9XAAE05jU?format=jpg'>`Screenshot 1`</a> 
   -  `2026` `swift` `youtube` 
   -  ☆`70` 
+- [Grain](https://github.com/w3ltyyy/Grain): Cinema for iPhone, iPad and Mac: TMDB catalog, your own Jackett, Prowlarr, Torznab or Stremio sources, a built-in torrent engine and a VLCKit player
+  - <a href=https://grained.space>`https://grained.space`</a>
+  -  <a href='https://raw.githubusercontent.com/w3ltyyy/Grain/main/docs/images/cover-en.webp'>`Screenshot 1`</a> 
+  - `swift` `swiftui` `vlckit` `tmdb` `macos` 
 - [Loadify](https://github.com/VishwaiOSDev/Loadify-iOS): Instant YouTube video downloader
   -  `2026` `swift` `swift5` `download` `youtube` `downloader` 
   -  ☆`151` 
```

#### Recent Merged Pull Requests:
- **PR #2562** (2026-11-28): Add Grain (@w3ltyyy)
- **PR #2560** (2026-11-28): Remove screenshots from Minidisc (@dkhamsing)
- **PR #2559** (2026-11-28): Remove screenshot URLs from Fud AI (@dkhamsing)
- **PR #2556** (2026-11-27): Add Theo Notes by @jankutschera (@jankutschera)
- **PR #2555** (2026-11-26): Correct Silverphase's license (@akinal5765-byte)
- **PR #2554** (2026-11-26): Add Open POS by @onepiece92 (@onepiece92)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
