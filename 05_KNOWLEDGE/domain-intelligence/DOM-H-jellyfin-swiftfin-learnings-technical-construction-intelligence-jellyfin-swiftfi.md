# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: jellyfin-swiftfin-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "jellyfin-swiftfin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T20:17:45.925Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-jellyfin-swiftfin-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jellyfin-swiftfin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T20:17:45.925Z`  
> **Learning ID**: `LEARN-EVO-jellyfin-swiftfin-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from jellyfin-swiftfin-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/jellyfin-swiftfin-learnings.md`  
> **Source**: github ([https://github.com/jellyfin/Swiftfin](https://github.com/jellyfin/Swiftfin))  
> **Source Version**: `282be8aa`  
> **License**: MPL-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T20:17:30.368Z  
> **Learning ID**: `learn-github-jellyfin-swiftfin`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): jellyfin/Swiftfin

> **Canonical Artifact**: `07_PROJECT_LEARNING/jellyfin-swiftfin-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/jellyfin/Swiftfin](https://github.com/jellyfin/Swiftfin))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-21T20:17:30.183Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `jellyfin/Swiftfin`
- **Description**: Native Jellyfin Client for iOS and tvOS 
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 4351 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Shared/Components/EPG/Views/Components/EPGScrollState.swift`
```
//
// Swiftfin is subject to the terms of the Mozilla Public
// License, v2.0. If a copy of the MPL was not distributed with this
// file, you can obtain one at https://mozilla.org/MPL/2.0/.
//
// Copyright (c) 2026 Jellyfin & Jellyfin Contributors
//

import Combine
import UIKit

final class EPGScrollState {

    private let visibleLeadingOffsetSubject = CurrentValueSubject<CGFloat, Never>(0)

    var visibleLeadingOffset: CGFloat {
        visibleLeadingOffsetSubject.value
    }

    var visibleLeadingOffsetPublisher: AnyPublisher<CGFloat, Never> {
        visibleLeadingOffsetSubject.eraseToAnyPublisher()
    }

    func update(visibleLeadingOffset: CGFloat) {
        guard abs(self.visibleLeadingOffset - visibleLeadingOffset) > 0.5 else { return }

        visibleLeadingOffsetSubject.send(visibleLeadingOffset)
    }
}

```

### Core Architecture Module: `Shared/Errors/NetworkError.swift`
```
//
// Swiftfin is subject to the terms of the Mozilla Public
// License, v2.0. If a copy of the MPL was not distributed with this
// file, you can obtain one at https://mozilla.org/MPL/2.0/.
//
// Copyright (c) 2026 Jellyfin & Jellyfin Contributors
//

import JellyfinAPI

// This is only kept as reference until more strongly-typed errors are implemented.

// enum NetworkError: Error {
//
//    /// For the case that the ErrorResponse object has a code of -1
//    case URLError(response: ErrorResponse, displayMessage: String?)
//
//    /// For the case that the ErrorRespones object has a code of -2
//    case HTTPURLError(response: ErrorResponse, displayMessage: String?)
//
//    /// For the case that the ErrorResponse object has a positive code
//    case JellyfinError(response: ErrorResponse, displayMessage: String?)
//
//    var errorMessage: ErrorMessage {
//        switch self {
//        case let .URLError(response, displayMessage):
//            return NetworkError.parseURLError(from: response, displayMessage: displayMessage)
//        case let .HTTPURLError(response, displayMessage):
//            return NetworkError.parseHTTPURLError(from: response, displayMessage: displayMessage)
//        case let .JellyfinError(response, displayMessage):
//            return NetworkError.parseJellyfinError(from: response, displayMessage: displayMessage)
//        }
//    }
//
//    private static func parseURLError(from response: ErrorResponse, displayMessage: String?) -> ErrorMessage {
//        let errorMessage: ErrorMessage
//
//        switch response {
//        case let .error(_, _, _, err):
//
//            // Code references:
//            // https://developer.apple.com/documentation/foundation/1508628-url_loading_system_error_codes
//            switch err._code {
//            case -1001:
//                errorMessage = ErrorMessage(
//                    code: err._code,
//                    title: L10n.error,
//                    message: L10n.networkTimedOut
//                )
//            case -1003:
//                errorMessage = ErrorMessage(
//                    code: err._code,
//                    title: L10n.error,
//                    message: L10n.unableToFindHost
//                )
//            case -1004:
//                errorMessage = ErrorMessage(
//                    code: err._code,
//                    title: L10n.error,
//                    message: L10n.cannotConnectToHost
//                )
//            default:
//                errorMessage = ErrorMessage(
//                    code: err._code,
//                    title: L10n.error,
//                    message: L10n.unknownError
//                )
//            }
//        }
//
//        return errorMessage
//    }
//
//    private static func parseHTTPURLError(from response: ErrorResponse, displayMessage: String?) -> ErrorMessage {
//        let errorMessage: ErrorMessage
//
//        // Not implemented as has not run into one of these errors as time of writing
//        switch response {
//        case .error:
//            errorMessage = ErrorMessage(
//                code: 0,
//                title: L10n.error,
//                message: "An HTTP URL error has occurred"
//            )
//        }
//
//        return errorMessage
//    }
//
//    private static func parseJellyfinError(from response: ErrorResponse, displayMessage: String?) -> ErrorMessage {
//        let errorMessage: ErrorMessage
//
//        switch response {
//        case let .error(code, _, _, _):
//
//            // Generic HTTP status codes
//            switch code {
//            case 401:
//                errorMessage = ErrorMessage(
//                    code: code,
//                    title: L10n.unauthorized,
//                    message: L10n.unauthorizedUser
//                )
//            default:
//                errorMessage = ErrorMessage(
//                    code: code,
//                    title: L10n.error,
//                    message: displayMessage ?? L10n.unknownError
//                )
//            }
//        }
//
//        return errorMessage
//    }
// }

```

### Core Architecture Module: `Shared/Extensions/JellyfinAPI/PlayerStateInfo.swift`
```
//
// Swiftfin is subject to the terms of the Mozilla Public
// License, v2.0. If a copy of the MPL was not distributed with this
// file, you can obtain one at https://mozilla.org/MPL/2.0/.
//
// Copyright (c) 2026 Jellyfin & Jellyfin Contributors
//

import JellyfinAPI

extension PlayerStateInfo {

    var position: Duration? {
        guard let positionTicks else { return nil }

        return Duration.microseconds(positionTicks / 10)
    }

    @available(*, deprecated, message: "Use `position` instead")
    var positionSeconds: Int? {
        guard let positionTicks else { return nil }

        return positionTicks / 10_000_000
    }
}

```

### Core Architecture Module: `Shared/Extensions/JellyfinAPI/PlaystateCommand.swift`
```
//
// Swiftfin is subject to the terms of the Mozilla Public
// License, v2.0. If a copy of the MPL was not distributed with this
// file, you can obtain one at https://mozilla.org/MPL/2.0/.
//
// Copyright (c) 2026 Jellyfin & Jellyfin Contributors
//

import JellyfinAPI
import SwiftUI

extension PlaystateCommand: Displayable, SystemImageable {

    var displayText: Text {
        switch self {
        case .stop:
            L10n.stop
        case .pause:
            L10n.pause
        case .unpause:
            L10n.play
        case .nextTrack:
            L10n.next
        case .previousTrack:
            L10n.previous
        case .seek:
            L10n.seek
        case .rewind:
            L10n.rewind
        case .fastForward:
            L10n.fastForward
        case .playPause:
            L10n.playAndPause
        }
    }

    var systemImage: String {
        switch self {
        case .stop:
            "stop.fill"
        case .pause:
            "pause.fill"
        case .unpause:
            "play.fill"
        case .nextTrack:
            "forward.end.fill"
        case .previousTrack:
            "backward.end.fill"
        case .seek:
            "timeline.selection"
        case .rewind:
            "backward.fill"
        case .fastForward:
            "forward.fill"
        case .playPause:
            "playpause.fill"
        }
    }
}

```

### Core Architecture Module: `Shared/Extensions/JellyfinAPI/TaskState.swift`
```
//
// Swiftfin is subject to the terms of the Mozilla Public
// License, v2.0. If a copy of the MPL was not distributed with this
// file, you can obtain one at https://mozilla.org/MPL/2.0/.
//
// Copyright (c) 2026 Jellyfin & Jellyfin Contributors
//

import JellyfinAPI
import SwiftUI

extension TaskState: Displayable {

    var displayText: Text {
        switch self {
        case .cancelling:
            L10n.cancelling
        case .idle:
            L10n.idle
        case .running:
            L10n.running
        }
    }
}

```

### Core Architecture Module: `Shared/Logging/SwiftfinCorestoreLogger.swift`
```
//
// Swiftfin is subject to the terms of the Mozilla Public
// License, v2.0. If a copy of the MPL was not distributed with this
// file, you can obtain one at https://mozilla.org/MPL/2.0/.
//
// Copyright (c) 2026 Jellyfin & Jellyfin Contributors
//

import CoreStore
import Logging

struct SwiftfinCorestoreLogger: CoreStoreLogger {

    private let logger = Logger.swiftfin()

    func log(
        error: CoreStoreError,
        message: String,
        fileName: StaticString,
        lineNumber: Int,
        functionName: StaticString
    ) {
        logger.error(
            "\(message)",
            metadata: nil,
            source: "Corestore",
            file: fileName.description,
            function: functionName.description,
            line: UInt(lineNumber)
        )
    }

    func log(
        level: LogLevel,
        message: String,
        fileName: StaticString,
        lineNumber: Int,
        functionName: StaticString
    ) {
        logger.log(
            level: level.asSwiftLog,
            "\(message)",
            metadata: nil,
            source: "Corestore",
            file: fileName.description,
            function: functionName.description,
            line: UInt(lineNumber)
        )
    }

    func assert(
        _ condition: @autoclosure () -> Bool,
        message: @autoclosure () -> String,
        fileName: StaticString,
        lineNumber: Int,
        functionName: StaticString
    ) {
        guard !condition() else { return }

        logger.critical(
            "\(message())",
            metadata: nil,
            source: "Corestore",
            file: fileName.description,
            function: functionName.description,
            line: UInt(lineNumber)
        )
    }
}

extension CoreStore.LogLevel {

    var asSwiftLog: Logger.Level {
        switch self {
        case .trace:
            .trace
        case .notice:
            .debug
        case .warning:
            .warning
        case .fatal:
            .critical
        }
    }
}

```

### Core Architecture Module: `Shared/Objects/LazyState.swift`
```
//
// Swiftfin is subject to the terms of the Mozilla Public
// License, v2.0. If a copy of the MPL was not distributed with this
// file, you can obtain one at https://mozilla.org/MPL/2.0/.
//
// Copyright (c) 2026 Jellyfin & Jellyfin Contributors
//

import SwiftUI

@MainActor
@propertyWrapper
struct LazyState<Value>: @preconcurrency DynamicProperty {

    final class Box {

        private var value: Value!
        private let thunk: () -> Value
        var didThunk = false

        var wrappedValue: Value {
            value
        }

        func setup() {
            value = thunk()
            didThunk = true
        }

        init(wrappedValue thunk: @autoclosure @escaping () -> Value) {
            self.thunk = thunk
        }
    }

    @State
    private var holder: Box

    var wrappedValue: Value {
        holder.wrappedValue
    }

    var projectedValue: Binding<Value> {
        Binding(get: { wrappedValue }, set: { _ in })
    }

    func update() {
        guard !holder.didThunk else { return }

        holder.setup()
    }

    init(wrappedValue thunk: @autoclosure @escaping () -> Value) {
        _holder = State(wrappedValue: Box(wrappedValue: thunk()))
    }
}

```

### Core Architecture Module: `Shared/Objects/MediaPlayerManager/PlaybackState.swift`
```
//
// Swiftfin is subject to the terms of the Mozilla Public
// License, v2.0. If a copy of the MPL was not distributed with this
// file, you can obtain one at https://mozilla.org/MPL/2.0/.
//
// Copyright (c) 2026 Jellyfin & Jellyfin Contributors
//

import Foundation

/// Observations from an engine, independent of what the user has requested.
struct PlaybackState: Equatable {

    var isReady = false
    var isPlaying = false
    var isSeekable = false
    var isSeeking = false
    var isWaitingForDisplay = false
    var duration: Duration?
    var isBuffering = false
}

/// Only one seek is dispatched at a time. Requests made while it runs replace
/// the queued target, but update the displayed position immediately.
struct PlaybackTimeline {

    struct Seek: Equatable {

        let id = UUID()
        let target: Duration
    }

    private(set) var observed: Duration = .zero
    private(set) var pending: Seek?
    private(set) var inFlight: Seek?

    var displayed: Duration {
        pending?.target ?? observed
    }

    mutating func observe(_ position: Duration) {
        observed = max(.zero, position)
    }

    mutating func requestSeek(to position: Duration, duration: Duration?) {
        let target = max(.zero, duration.map { min(position, $0) } ?? position)
        guard target != displayed else { return }

        pending = Seek(target: target)
    }

    mutating func beginSeek() -> Seek? {
        guard inFlight == nil, let pending else { return nil }

        inFlight = pending

        return pending
    }

    /// A completion for a previous load or request cannot clear a newer intent.
    @discardableResult
    mutating func completeSeek(_ id: UUID, position: Duration?) -> Bool {
        guard inFlight?.id == id else { return false }

        if let position {
            observe(position)
        }

        if pending?.id == id {
            pending = nil
        }

        inFlight = nil

        return true
    }

    mutating func reset(position: Duration = .zero) {
        self = PlaybackTimeline()
        observe(position)
    }
}

```

### Core Architecture Module: `Shared/Objects/MediaPlayerManager/Players/VideoPlaybackState.swift`
```
//
// Swiftfin is subject to the terms of the Mozilla Public
// License, v2.0. If a copy of the MPL was not distributed with this
// file, you can obtain one at https://mozilla.org/MPL/2.0/.
//
// Copyright (c) 2026 Jellyfin & Jellyfin Contributors
//

import Foundation

struct VideoPlaybackState: Equatable, Sendable {

    var videoSize: CGSize = .zero
}

```

### Core Architecture Module: `Shared/Objects/MediaPlayerManager/Supplements/Components/MediaPlayerQueue.swift`
```
//
// Swiftfin is subject to the terms of the Mozilla Public
// License, v2.0. If a copy of the MPL was not distributed with this
// file, you can obtain one at https://mozilla.org/MPL/2.0/.
//
// Copyright (c) 2026 Jellyfin & Jellyfin Contributors
//

enum MediaPlayerQueueState {

    case initial
    case loading
    case content
    case error
}

@MainActor
protocol MediaPlayerQueue: AnyObject, Observable, MediaSessionObserver {

    var state: MediaPlayerQueueState { get }
    var items: [ItemEntry] { get }
    var currentEntryID: ItemEntry.ID? { get }

    var hasNextItem: Bool { get }
    var hasPreviousItem: Bool { get }

    var nextItem: PlaybackIntent? { get }
    var previousItem: PlaybackIntent? { get }

    func resolve(_ intent: PlaybackIntent, userSession: UserSession) async throws -> PlaybackIntent
    func next() async throws -> PlaybackIntent?
    func refresh()
    func select(_ entry: ItemEntry)
}

extension MediaPlayerQueue {

    func resolve(_ intent: PlaybackIntent, userSession: UserSession) async throws -> PlaybackIntent {
        intent
    }

    func next() async throws -> PlaybackIntent? {
        nextItem
    }

    var hasNextItem: Bool {
        nextItem != nil
    }

    var hasPreviousItem: Bool {
        previousItem != nil
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2534** (2026-12-18): **External text subtitles (SRT/VTT) not displayed with AVPlayer engine (work with MPV)**
  *Symptoms*: ### This issue respects the following points:  - [x] This is a **bug**, not a question or a configuration issue; Please visit our [forum or chat rooms](https://jellyfin.org/contact/) first to troubleshoot with volunteers, before creating a report. - [x] This issue is **not** already reported on [GitHub](https://github.com/jellyfin/Swiftfin/issues?q=is%3Aopen+is%3Aissue). - [x] I have read the [Common Issues](https://github.com/jellyfin/Swiftfin/blob/main/Documentation/common_issues.md) documentation and this issue was not mentioned there. - [x] I'm using an up to date version of Swiftfin; We generally do not support previous older versions. If possible, please update to the latest version before opening an issue. - [x] I agree to follow Jellyfin's [Code of Conduct](https://jellyfin.org/docs/general/community-standards.html#code-of-conduct).  ### Description of the bug  External text subtitles (.srt and .vtt) are listed and selectable in Swiftfin, but are never rendered when the AVPlayer engine is used. With the MPV engine, and/or in the Jellyfin web client, the same subtitles display correctly.  ### Additional testing - Same files, same server, same account:   - MPV engine (iPhone and Apple TV): SRT and WebVTT subtitles are displayed.   - AVPlayer engine (iPhone and Apple TV): neither SRT nor WebVTT is displayed.   - Jellyfin web client: displayed. - Hand-written 2-cue test file (cues at 0:05 and 0:10, UTF-8) behaves the same, so file content/encoding is not the cause. - Trie

- **Issue #2530** (2026-12-17): **Icon stutter on focus changes in detail view**
  *Symptoms*: ### This issue respects the following points:  - [x] This is a **bug**, not a question or a configuration issue; Please visit our [forum or chat rooms](https://jellyfin.org/contact/) first to troubleshoot with volunteers, before creating a report. - [x] This issue is **not** already reported on [GitHub](https://github.com/jellyfin/Swiftfin/issues?q=is%3Aopen+is%3Aissue). - [x] I have read the [Common Issues](https://github.com/jellyfin/Swiftfin/blob/main/Documentation/common_issues.md) documentation and this issue was not mentioned there. - [x] I'm using an up to date version of Swiftfin; We generally do not support previous older versions. If possible, please update to the latest version before opening an issue. - [x] I agree to follow Jellyfin's [Code of Conduct](https://jellyfin.org/docs/general/community-standards.html#code-of-conduct).  ### Description of the bug  I was noticing stuttering when changing focus to or from the favorite or completed buttons on my 2nd Gen Apple TV. The buttons change state multiple times during the focus change.  This was not noticeable in the Apple TV emulator on my M3 Pro Mac, but is very noticeable on my 2nd Generation Apple TV 4K.  ## Root Cause  ItemView held its FocusCoordinator as a @StateObject, so every focus change in the action bar (Play, watched, favorite, ...) invalidated the whole page. ContentGroupScrollView and every content row below it, including all cast and season posters is affected by this excessive invalidation. Content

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

### Incident Patch 1: `282be8aa` (2026-12-21)
**Commit Message**: Translated using Weblate (Lithuanian)

Currently translated at 69.2% (726 of 1048 strings)

Translation: Swiftfin/Swiftfin
Translate-URL: https://translate.jellyfin.org/projects/swiftfin/swiftfin/lt/



---

### Incident Patch 2: `bd402e37` (2026-12-21)
**Commit Message**: Translated using Weblate (Catalan)

Currently translated at 100.0% (1048 of 1048 strings)

Translation: Swiftfin/Swiftfin
Translate-URL: https://translate.jellyfin.org/projects/swiftfin/swiftfin/ca/



#### Recent Merged Pull Requests:
- **PR #2541** (2026-12-21): Toolbar Profile Image Content Margins (@LePips)
- **PR #2538** (2026-12-20): Accessible Format Styles (@LePips)
- **PR #2536** (2026-12-20): Player button sizing, animations, autoplay adjustments (@LePips)
- **PR #2535** (2026-12-21): Adds an opt-in "Start in Landscape" toggle under Settings (@lzgh0102)
- **PR #2531** (2026-12-17): Fix item view stutter on focus changes (@AndrewReaganM)
- **PR #2528** (closed): Add custom CA and client certificate (mTLS) support (@tosiek)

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
