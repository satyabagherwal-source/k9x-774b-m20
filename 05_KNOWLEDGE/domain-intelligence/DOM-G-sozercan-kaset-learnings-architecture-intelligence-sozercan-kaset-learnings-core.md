# Domain G — Architecture Intelligence: Architecture Intelligence: sozercan-kaset-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sozercan-kaset-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T19:55:44.163Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sozercan-kaset-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sozercan-kaset-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T19:55:44.163Z`  
> **Learning ID**: `LEARN-EVO-sozercan-kaset-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sozercan-kaset-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sozercan-kaset-learnings.md`  
> **Source**: github ([https://github.com/sozercan/kaset](https://github.com/sozercan/kaset))  
> **Source Version**: `23ed2dbf`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T19:54:54.828Z  
> **Learning ID**: `learn-github-sozercan-kaset`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): sozercan/kaset

> **Canonical Artifact**: `07_PROJECT_LEARNING/sozercan-kaset-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/sozercan/kaset](https://github.com/sozercan/kaset))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T19:54:54.823Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sozercan/kaset`
- **Description**: 📼 The missing YouTube and YouTube Music macOS app
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2744 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Sources/APIExplorer/Queue.swift`
```
import Foundation

enum Queue {
    private static let diagnosticKeys: Set = [
        "autoplay", "browseId", "compactVideoRenderer", "content", "contents", "continuation", "continuations", "item",
        "longBylineText", "musicQueueRenderer", "nextRadioContinuationData", "playerOverlayAutoplayRenderer", "playerOverlayRenderer",
        "playerOverlays", "playlistId", "playlistPanelRenderer", "playlistPanelVideoRenderer", "playlistPanelVideoWrapperRenderer",
        "primaryRenderer", "responseContext", "runs", "simpleText", "singleColumnMusicWatchNextResultsRenderer", "tabRenderer",
        "tabbedRenderer", "tabs", "text", "title", "videoId", "watchNextTabbedResultsRenderer",
    ]

    static func probe(videoID: String, playlistID: String?, settings: Settings) async {
        let body: [String: JSON] = [
            "videoId": .string(videoID), "playlistId": .string(playlistID ?? "RDAMVM" + videoID), "enablePersistentPlaylistPanel": true,
            "isAudioOnly": true, "tunerSettingValue": "AUTOMIX_SETTING_NORMAL",
        ]
        let credentials = settings.credentials
        print("🎧 Probing queue (identifiers and text stay hidden)\n   playlist: \(playlistID == nil ? "derived from seed" : "supplied")")
        print("   endpoint: next\n   auth: \(credentials == nil ? "guest/no cookies" : "cookies available")\n")
        do {
            let api = try await InnerTube.connect(settings, cookies: credentials?.cookies ?? [])
            let (json, status) = try await api.json("next", body, auth: credentials)
            print("✅ HTTP \(status)")
            guard ![401, 403].contains(status) else { return print("❌ Authentication required") }
            print(Self.summary(json, seed: videoID))
            guard settings.verbose || settings.output != nil else { return }
            let sanitized = try Self.sanitized(json).data(pretty: true)
            if settings.verbose {
                print("\n📄 Sanitized response (scalar values and unknown keys redacted):\n" + String(decoding: sanitized, as: UTF8.self))
            }
            if let output = settings.output {
                try PrivateFile.write(sanitized, to: output)
                print("\n💾 Saved sanitized response to: \(output)")
            }
        } catch {
            print("❌ Queue probe failed (error code: \((error as NSError).code))")
        }
    }

    static func summary(_ json: JSON, seed: String) -> String {
        let panel = json["contents", "singleColumnMusicWatchNextResultsRenderer", "tabbedRenderer", "watchNextTabbedResultsRenderer", "tabs"][0][
            "tabRenderer", "content", "musicQueueRenderer", "content", "playlistPanelRenderer"
        ]
        let ids = panel["contents"].array.compactMap { item in
            (item["playlistPanelVideoRenderer"].exists ? item["playlistPanelVideoRenderer"] : item["playlistPanelVideoWrapperRenderer", "primaryRenderer", "playlistPanelVideoRenderer"])["videoId"].string
        }
        let seeds = ids.indices.filter { ids[$0] == seed }.map(String.init)
        let autoplay = json["playerOverlays", "playerOverlayRenderer", "autoplay", "playerOverlayAutoplayRenderer", "item", "compactVideoRenderer", "videoId"]
        let flag = { (present: Bool) in present ? "yes" : "no" }
        return """
        Queue summary:
          • Parsed songs: \(ids.count)
          • Seed positions: \(seeds.isEmpty ? "none" : seeds.joined(separator: ", "))
          • Has first parsed song: \(flag(!ids.isEmpty))
          • Has second parsed song: \(flag(ids.count > 1))
          • Has autoplay overlay: \(flag(autoplay.string != nil))
          • Has continuation: \(flag(panel["continuations"][0]["nextRadioContinuationData", "continuation"].string != nil))
        """
    }

    static func sanitized(_ value: JSON) -> JSON {
        switch value {
        case let .object(object):
            .object(Dictionary(uniqueKeysWithValues: object.keys.sorted().enumerated().map { index, key in
                (Self.diagnosticKeys.contains(key) ? key : "[REDACTED_KEY_\(index)]", Self.sanitized(object[key] ?? .null))
            }))
        case let .array(array): .array(array.map(Self.sanitized))
        case .null: .null
        default: "[REDACTED]"
        }
    }

    static func ratingAudit(_ data: Data) -> String {
        guard let json = try? JSON(data: data) else { return "\n👍 Queue rating audit (redacted): unavailable (non-JSON response)" }
        let rows = json.values("playlistPanelVideoRenderer").filter { $0.kind == "object" }
        let direct = rows.count { $0["menu", "menuRenderer", "topLevelButtons"].array.contains { $0["likeButtonRenderer"].exists } }
        let shapes = rows.flatMap { row in
            row["menu", "menuRenderer", "items"].array.compactMap { Self.toggleShape($0["toggleMenuServiceItemRenderer"], videoID: row["videoId"].string) }
        }
        let lines = ["Queue rows: \(rows.count)", "Rows with direct like status: \(direct)", "Rating toggles: \(shapes.count)"]
            + Section.tally(shapes).sorted { $0.key < $1.key }.map { "\($0.value)× \($0.key)" }
        return "\n👍 Queue rating audit (redacted):\n" + lines.map { "  • \($0)\n" }.joined()
    }

    private static func toggleShape(_ toggle: JSON, videoID: String?) -> String? {
        guard case .object = toggle else { return nil }
        let endpoints = ["defaultServiceEndpoint", "toggledServiceEndpoint"].map { Self.endpoint(toggle[$0], videoID: videoID) }
        guard endpoints.contains(where: { $0 != nil }) else { return nil }
        let state = switch toggle["isToggled"] {
        case let .bool(value): String(value)
        case .null: "absent"
        default: "invalid"
        }
        let targets = endpoints.compactMap { $0?.target }
        let target = targets.isEmpty ? "missing" : (targets.allSatisfy { $0 == "match" } ? "match" : (targets.contains("mismatch") ? "mismatch" : "invalid"))
        return "isToggled=\(state) default=\(endpoints[0]?.status ?? "none") toggled=\(endpoints[1]?.status ?? "none") targets=\(target)"
    }

    private static func endpoint(_ endpoint: JSON, videoID: String?) -> (status: String, target: String)? {
        let like = endpoint["likeEndpoint"]
        guard like.exists else { return nil }
        guard case .object = like else { return ("malformed", "invalid") }
        let status = like["status"].string.map { ["LIKE", "DISLIKE", "INDIFFERENT"].contains($0) ? $0 : "other" } ?? "missing"
        guard let videoID, let target = like["target", "videoId"].string else { return (status, "missing") }
        return (status, videoID == target ? "match" : "mismatch")
    }
}

```

### Core Architecture Module: `Sources/Kaset/Models/AI/QueueAnalysisSummary.swift`
```
import Foundation
import FoundationModels

@available(macOS 26.0, *)
@Generable
struct QueueAnalysisSummary: Equatable {
    @Guide(description: "A short opening sentence that starts from the current song or current queue position.")
    let opening: String

    @Guide(description: "A short phrase describing the queue's vibe, arc, or energy.")
    let vibe: String

    @Guide(description: "Two to four concrete highlight callouts from the queue, using song titles or artist names from the provided list.")
    let highlights: [String]

    @Guide(description: "A concise 3-5 sentence analysis of the queue's flow, taste, and momentum. Natural prose only.")
    let summary: String
}

@available(macOS 26.0, *)
extension QueueAnalysisSummary.PartiallyGenerated {
    var displayText: String? {
        let trimmed = { (text: String?) in text?.trimmingCharacters(in: .whitespacesAndNewlines) ?? "" }
        if !trimmed(self.summary).isEmpty {
            return trimmed(self.summary)
        }
        let parts = [
            trimmed(self.opening),
            trimmed(self.vibe).isEmpty ? "" : "Vibe: \(trimmed(self.vibe)).",
            self.highlights?.joined(separator: ", ") ?? "",
        ].filter { !$0.isEmpty }
        return parts.isEmpty ? nil : parts.joined(separator: " ")
    }
}

```

### Core Architecture Module: `Sources/Kaset/Models/LoadingState.swift`
```
import Foundation

enum LoadingState {
    case idle
    case loading
    case loaded
    case loadingMore
    case error(LoadingError)
}

struct LoadingError {
    let title: String
    let message: String
    let isRetryable: Bool
    let underlyingError: (any Error)?

    init(from error: any Error) {
        if let ytError = error as? YTMusicError {
            self.title = ytError.userFriendlyTitle
            self.message = ytError.userFriendlyMessage
            self.isRetryable = ytError.isRetryable
            self.underlyingError = ytError
        } else if (error as NSError).domain == NSURLErrorDomain {
            self.title = "Connection Error"
            self.message = "Unable to connect. Please check your internet connection."
            self.isRetryable = true
            self.underlyingError = error
        } else {
            self.title = "Error"
            self.message = error.localizedDescription
            self.isRetryable = true
            self.underlyingError = error
        }
    }

    init(message: String, isRetryable: Bool = true) {
        self.title = "Error"
        self.message = message
        self.isRetryable = isRetryable
        self.underlyingError = nil
    }

    init(title: String, message: String, isRetryable: Bool = true) {
        self.title = title
        self.message = message
        self.isRetryable = isRetryable
        self.underlyingError = nil
    }
}

extension LoadingState: Equatable {
    static func == (lhs: LoadingState, rhs: LoadingState) -> Bool {
        switch (lhs, rhs) {
        case (.idle, .idle), (.loading, .loading), (.loaded, .loaded), (.loadingMore, .loadingMore):
            true
        case let (.error(lhsError), .error(rhsError)):
            lhsError.message == rhsError.message
        default:
            false
        }
    }
}

```

### Core Architecture Module: `Sources/Kaset/Models/QueueDisplayMode.swift`
```
enum QueueDisplayMode: String {
    case popup
    case sidepanel
}

```

### Core Architecture Module: `Sources/Kaset/Models/RadioQueueResult.swift`
```
import Foundation

struct RadioQueueResult {
    let songs: [Song]
    let continuationToken: String?
}

```

### Core Architecture Module: `Sources/Kaset/Services/Audio/EqualizerAudioEngine.swift`
```
import AudioToolbox
import CoreAudio
import Foundation
import os
import Synchronization

final class EqualizerAudioEngine: EqualizerAudioOutput {
    enum StartFailure: Error, Equatable {
        case noAudioSource
        case permissionDenied
        case tapCreation(OSStatus)
        case aggregateDeviceCreation
        case invalidTapFormat
        case ioProcInstall(OSStatus)
        case engineStart(OSStatus)

        var userFacingMessage: String {
            switch self {
            case .noAudioSource, .permissionDenied, .tapCreation:
                String(localized: "Open System Settings → Privacy & Security → Screen & System Audio Recording and enable Kaset, then toggle the equalizer on again.")
            case .aggregateDeviceCreation:
                String(localized: "Couldn't create the equalizer audio device. Restarting Kaset usually fixes this.")
            case .invalidTapFormat:
                String(localized: "The system didn't report a valid audio format for Kaset's output. Try disabling the equalizer, starting playback, then enabling it again.")
            case let .ioProcInstall(status):
                String(localized: "Couldn't install the audio I/O proc (\(status)).")
            case let .engineStart(status):
                String(localized: "Audio engine failed to start: \("AudioDeviceStart: \(status)")")
            }
        }
    }

    struct RenderParameters: Equatable {
        var preampLinear: Float = 1
        var wetMixTarget: Float = 1
    }

    private struct Running {
        let tap: ProcessTap
        let procID: AudioDeviceIOProcID
        let sampleRate: Float64
    }

    private struct Limiter {
        var envelope: Float = 0
        var gain: Float = 1

        mutating func step(level: Float) -> Float {
            let coefficient: Float = level > self.envelope ? 0.959 : 0.9999
            self.envelope = coefficient * self.envelope + (1 - coefficient) * level
            self.gain += ((self.envelope > 0.99 ? 0.99 / self.envelope : 1) - self.gain) * 0.04
            return self.gain
        }
    }

    let parameters = OSAllocatedUnfairLock(initialState: RenderParameters())
    private let observedAudio = Atomic<Bool>(false)
    private let filters = EQBand.defaultBands.map(BiquadFilter.init(band:))
    private var running: Running?
    private var latest = RenderParameters()
    private var wetMix: Float = 1
    private var limiter = Limiter()

    var isRunning: Bool {
        self.running != nil
    }

    var hasObservedAudio: Bool {
        self.observedAudio.load(ordering: .acquiring)
    }

    deinit {
        self.stop()
    }

    func start() throws(StartFailure) {
        guard self.running == nil else { return }
        self.observedAudio.store(false, ordering: .releasing)
        self.limiter = Limiter()
        let tap = try ProcessTap.create()
        do {
            self.running = try self.startIOProc(tap)
        } catch {
            DiagnosticsLogger.equalizer.error("Equalizer I/O start failed: \(String(describing: error))")
            tap.destroy()
            throw error
        }
    }

    func stop() {
        guard let running else { return }
        self.running = nil
        AudioDeviceStop(running.tap.aggregateID, running.procID)
        AudioDeviceDestroyIOProcID(running.tap.aggregateID, running.procID)
        running.tap.destroy()
        self.observedAudio.store(false, ordering: .releasing)
    }

    func apply(settings: EQSettings) {
        let sampleRate = Float(self.running?.sampleRate ?? 48000)
        self.parameters.withLock {
            $0 = RenderParameters(preampLinear: powf(10, (settings.preampDB + settings.autoTrimDB) / 20), wetMixTarget: settings.isEnabled ? 1 : 0)
        }
        for (filter, gainDB) in zip(self.filters, settings.bandGainsDB) {
            filter.configure(gainDB: gainDB, sampleRate: sampleRate)
        }
    }

    func performRender(input: UnsafePointer<AudioBufferList>, output: UnsafeMutablePointer<AudioBufferList>, frameCount: Int) {
        let inputs = UnsafeMutableAudioBufferListPointer(UnsafeMutablePointer(mutating: input))
        let outputs = UnsafeMutableAudioBufferListPointer(output)
        let count = min(inputs.count, outputs.count)
        for index in 0 ..< count {
            guard let dry = Self.samples(inputs[index], frameCount), let wet = Self.samples(outputs[index], frameCount) else { continue }
            wet.update(from: dry, count: frameCount)
            if !self.observedAudio.load(ordering: .relaxed), UnsafeBufferPointer(start: dry, count: frameCount).contains(where: { $0 != 0 }) {
                self.observedAudio.store(true, ordering: .releasing)
            }
        }
        guard count > 0, let left = Self.samples(outputs[0], frameCount), let leftDry = Self.samples(inputs[0], frameCount) else { return }
        let right = count > 1 ? Self.samples(outputs[1], frameCount) : nil
        let rightDry = count > 1 ? Self.samples(inputs[1], frameCount) : nil
        guard count == 1 || (right != nil && rightDry != nil) else { return }
        for filter in self.filters {
            filter.process(left, right, frameCount: frameCount)
        }
        self.latest = self.parameters.withLockIfAvailable { $0 } ?? self.latest
        let params = self.latest
        var mix = self.wetMix
        for index in 0 ..< frameCount {
            mix += (params.wetMixTarget - mix) * 0.002
            let wetLeft = left[index] * params.preampLinear
            let wetRight = (right?[index] ?? 0) * params.preampLinear
            let gain = self.limiter.step(level: max(abs(wetLeft), abs(wetRight))) * mix
            left[index] = leftDry[index] * (1 - mix) + wetLeft * gain
            right?[index] = (rightDry?[index] ?? 0) * (1 - mix) + wetRight * gain
        }
        self.wetMix = mix
    }

    private static func samples(_ buffer: AudioBuffer, _ frames: Int) -> UnsafeMutablePointer<Float>? {
        buffer.mData?.bindMemory(to: Float.self, capacity: frames)
    }

    private func startIOProc(_ tap: ProcessTap) throws(StartFailure) -> Running {
        guard let rate = ProcessTap.read(tap.aggregateID, kAudioDevicePropertyNominalSampleRate, Float64(0)), rate > 0 else {
            throw .invalidTapFormat
        }
        var procID: AudioDeviceIOProcID?
        let status = AudioDeviceCreateIOProcIDWithBlock(&procID, tap.aggregateID, nil) { [unowned self] _, input, _, output, _ in
            let bytes = UnsafeMutableAudioBufferListPointer(output).first?.mDataByteSize ?? 0
            self.performRender(input: input, output: output, frameCount: Int(bytes) / MemoryLayout<Float>.size)
        }
        guard status == noErr, let procID else { throw .ioProcInstall(status) }
        let startStatus = AudioDeviceStart(tap.aggregateID, procID)
        guard startStatus == noErr else {
            AudioDeviceDestroyIOProcID(tap.aggregateID, procID)
            throw .engineStart(startStatus)
        }
        return Running(tap: tap, procID: procID, sampleRate: rate)
    }
}

```

### Core Architecture Module: `Sources/Kaset/Services/Auth/AuthState.swift`
```
import Foundation

enum AuthState: Equatable {
    case initializing
    case loggedOut
    case loggingIn
    case loggedIn(sapisid: String)

    var isLoggedIn: Bool {
        if case .loggedIn = self {
            true
        } else {
            false
        }
    }

    var isInitializing: Bool {
        self == .initializing
    }

    var sapisid: String? {
        if case let .loggedIn(sapisid) = self {
            sapisid
        } else {
            nil
        }
    }
}

```

### Core Architecture Module: `Sources/Kaset/Services/Player/MusicPlaybackState.swift`
```
import Foundation

enum MusicPlaybackState: Equatable {
    case idle
    case loading
    case playing
    case paused
    case buffering
    case ended
    case error(String)

    var isPlaying: Bool {
        self == .playing
    }
}

enum MusicRepeatMode: String {
    case off
    case all
    case one

    var next: MusicRepeatMode {
        switch self {
        case .off: .all
        case .all: .one
        case .one: .off
        }
    }
}

enum MusicShuffleMode: String, CaseIterable, Codable {
    case off
    case on
    case smart
}

```

### Core Architecture Module: `Sources/Kaset/Services/Player/MusicQueueEditor.swift`
```
import Foundation
import Observation

@MainActor
@Observable
final class MusicQueueEditor {
    struct OwnedItem {
        let item: MusicTransport.Item
        let progress: TimeInterval
        let duration: TimeInterval
    }

    struct Snapshot {
        enum Owner {
            case none
            case entry(UUID, progress: TimeInterval, duration: TimeInterval)
            case detached(Song, episode: ArtistEpisode?, progress: TimeInterval, duration: TimeInterval)
        }

        let queue: PlaybackQueue
        let shuffleMode: MusicShuffleMode
        let mix: MusicQueueLoader.Mix?
        let owner: Owner
        let resumes: Bool
        let ended: Bool
    }

    static let maxHistory = 10

    @ObservationIgnored private unowned let player: PlayerService
    private var undoStack: [Snapshot] = []
    private var redoStack: [Snapshot] = []

    init(player: PlayerService) {
        self.player = player
    }

    var canUndo: Bool {
        !self.undoStack.isEmpty
    }

    var canRedo: Bool {
        !self.redoStack.isEmpty
    }

    func appendToQueue(_ songs: [Song]) {
        guard !songs.isEmpty else { return }
        self.commit { $0.append(songs.map { QueueEntry(song: $0) }) }
    }

    func insertNextInQueue(_ songs: [Song]) {
        guard !songs.isEmpty else { return }
        self.commit { $0.insertNext(songs.map { QueueEntry(song: $0) }) }
    }

    func removeFromQueue(entryIDs: Set<UUID>) {
        guard self.player.queueEntries.contains(where: { entryIDs.contains($0.id) }) else { return }
        self.commit { $0.remove { entryIDs.contains($0.id) } }
    }

    func reorderQueue(entryID: UUID, before targetID: UUID?) {
        guard entryID != self.player.queueEntryIDOwningCurrentPlayback,
              targetID.map({ self.player.playbackQueue.entry(id: $0) != nil }) ?? true
        else { return }
        var queue = self.player.playbackQueue
        guard queue.move(entryID, before: targetID) else { return }
        self.commit { $0 = queue }
    }

    func removeDuplicateQueueEntries() {
        guard self.player.queueHasDuplicateEntries else { return }
        let owner = self.player.queueEntryIDOwningCurrentPlayback
        self.commit { $0.removeDuplicates(preferring: owner) }
    }

    func shuffleQueue() {
        self.player.beginMusicPlaybackIntent()
        guard self.player.queueEntries.count > 1 else { return }
        self.commit { $0.shuffle(rememberingOrder: false) }
    }

    func clearQueue() {
        let player = self.player
        player.beginMusicPlaybackIntent()
        self.recordUndo()
        player.transport.clearBackStack()
        player.queueLoader.cancelPendingWork()
        player.renewQueueContext()
        let kept = player.currentTrack.map { QueueEntry(id: player.queueEntryIDOwningCurrentPlayback ?? UUID(), song: $0) }
        self.commit(recordingUndo: false) { $0 = PlaybackQueue(entries: kept.map { [$0] } ?? []) }
    }

    func stopAndClearQueue(intent: MusicPlaybackIntent) async {
        let player = self.player
        guard player.acceptsMusicPlaybackIntent(intent) else { return }
        let snapshot = self.snapshot()
        player.transport.stop()
        player.queueLoader.cancelPendingWork()
        player.renewQueueContext()
        self.push(snapshot)
        player.transport.clearBackStack()
        player.playbackQueue = PlaybackQueue()
        player.session.clearSaved()
    }

    func toggleShuffle() {
        self.player.beginMusicPlaybackIntent()
        self.setShuffleMode(self.player.shuffleEnabled ? .off : .on)
    }

    func cycleShuffleMode() {
        self.player.beginMusicPlaybackIntent()
        switch self.player.shuffleMode {
        case .off: self.setShuffleMode(.on)
        case .on: self.setShuffleMode(self.player.smartShuffleConfig().isEnabled ? .smart : .off)
        case .smart: self.setShuffleMode(.off)
        }
    }

    func cycleRepeatMode() {
        self.player.repeatMode = self.player.repeatMode.next
        self.player.session.savePreferences()
        self.player.webSync.syncInjection()
    }

    func setShuffleMode(_ mode: MusicShuffleMode) {
        let player = self.player
        let previous = player.shuffleMode
        guard mode != previous else { return }
        let owner = player.queueEntryIDOwningCurrentPlayback
        self.commit { queue in
            player.shuffleMode = mode
            if previous == .smart {
                player.queueLoader.resetSmartShuffle()
                queue = queue.strippingSuggestions(keeping: owner)
            }
            if mode == .off {
                queue.unshuffle()
            } else {
                queue.shuffle(rememberingOrder: previous == .off)
            }
        }
        player.session.savePreferences()
        if mode == .smart {
            player.queueLoader.scheduleSmartFill()
        }
    }

    func undoQueue(intent: MusicPlaybackIntent) async {
        guard self.player.acceptsMusicPlaybackIntent(intent), let snapshot = self.undoStack.popLast() else { return }
        self.redoStack.append(self.snapshot())
        self.restore(snapshot)
    }

    func redoQueue(intent: MusicPlaybackIntent) async {
        guard self.player.acceptsMusicPlaybackIntent(intent), let snapshot = self.redoStack.popLast() else { return }
        self.undoStack.append(self.snapshot())
        self.restore(snapshot)
    }

    func clearHistory() {
        self.undoStack.removeAll()
        self.redoStack.removeAll()
    }

    func recordUndo() {
        self.push(self.snapshot())
    }

    func commit(recordingUndo: Bool = true, _ change: (inout PlaybackQueue) -> Void) {
        if recordingUndo {
            self.recordUndo()
            self.player.transport.clearBackStack()
        }
        change(&self.player.playbackQueue)
        self.didMutate()
    }

    func didMutate() {
        self.player.webSync.syncInjection()
        self.player.enricher.queueDidChange()
        self.player.session.save()
    }

    private func push(_ snapshot: Snapshot) {
        self.undoStack.append(snapshot)
        if self.undoStack.count > Self.maxHistory {
            self.undoStack.removeFirst()
        }
        self.redoStack.removeAll()
    }

    private func snapshot() -> Snapshot {
        let player = self.player
        var queue = player.playbackQueue
        queue.mapSongs(QueueSongMetadata.strippingAccountMetadata)
        let owner: Snapshot.Owner = if let id = player.queueEntryIDOwningCurrentPlayback {
            .entry(id, progress: player.progress, duration: player.duration)
        } else if let track = player.currentTrack {
            .detached(
                QueueSongMetadata.strippingAccountMetadata(track), episode: player.currentEpisode,
                progress: player.progress, duration: player.duration
            )
        } else {
            .none
        }
        return Snapshot(
            queue: queue, shuffleMode: player.shuffleMode, mix: player.queueLoader.mix, owner: owner,
            resumes: player.binding.wantsPlayback, ended: player.state == .ended
        )
    }

    private func restore(_ snapshot: Snapshot) {
        let player = self.player
        player.queueLoader.cancelPendingWork()
        player.renewQueueContext()
        player.transport.clearBackStack()
        let downgrades = snapshot.shuffleMode == .smart && !player.smartShuffleConfig().isEnabled
        let owned = self.ownedItem(for: snapshot.owner, in: snapshot.queue)
        player.playbackQueue = downgrades ? snapshot.queue.strippingSuggestions(keeping: owned?.item.entryID) : snapshot.queue
        player.shuffleMode = downgrades ? .on : snapshot.shuffleMode
        player.queueLoader.mix = snapshot.mix
        player.session.savePreferences()
        if let owned {
            if snapshot.ended {
                player.transport.present(owned.item, progress: owned.progress, duration: owned.duration, ended: true)
            } else {
                let startAt = owned.item.episode?.isLive == true ? nil : owned.progress
                player.transport.start(owned.item, at: startAt, playing: snapshot.resumes)
            }
        } else {
            player.transport.stop()
        }
        self.didMutate()
        if player.shuffleMode == .smart {
            player.queueLoader.scheduleSmartFill()
        }
    }

    private func ownedItem(for owner: Snapshot.Owner, in queue: PlaybackQueue) -> OwnedItem? {
        switch owner {
        case .none:
            return nil
        case let .entry(id, progress, duration):
            guard let entry = queue.entry(id: id) else { return nil }
            return OwnedItem(item: MusicTransport.Item(song: entry.song, entryID: id, episode: nil), progress: progress, duration: duration)
        case let .detached(song, episode, progress, duration):
            return OwnedItem(item: MusicTransport.Item(song: song, entryID: nil, episode: episode), progress: progress, duration: duration)
        }
    }
}

```

### Core Architecture Module: `Sources/Kaset/Services/Player/MusicQueueLoader.swift`
```
import Foundation
import Observation

@MainActor
@Observable
final class MusicQueueLoader {
    struct Mix: Equatable {
        let token: String
        let requiresAuth: Bool
    }

    struct InstalledQueue {
        let intent: MusicPlaybackIntent
        let context: UUID
        let isDeferred: Bool
    }

    private(set) var isApplyingSmartShuffle = false
    @ObservationIgnored var mix: Mix?
    @ObservationIgnored private(set) var isQueueLoading = false
    @ObservationIgnored private unowned let player: PlayerService
    @ObservationIgnored private var mixTask: Task<Bool, Never>?
    @ObservationIgnored private var smartTask: Task<Void, Never>?
    @ObservationIgnored private var seenSuggestions: Set<String> = []
    @ObservationIgnored private var exhaustedSeeds: Set<String> = []

    init(player: PlayerService) {
        self.player = player
    }

    func cancelPendingWork() {
        self.mixTask?.cancel()
        self.mixTask = nil
        self.mix = nil
        self.isQueueLoading = false
        self.resetSmartShuffle()
    }

    func resetSmartShuffle() {
        self.smartTask?.cancel()
        self.smartTask = nil
        self.isApplyingSmartShuffle = false
        self.seenSuggestions = []
        self.exhaustedSeeds = []
    }

    func playQueue(_ songs: [Song], startingAt index: Int, deferringSmartShuffleFill: Bool, intent: MusicPlaybackIntent) async -> UUID? {
        guard let installed = self.installQueue(songs, startingAt: index, deferringSmartShuffleFill: deferringSmartShuffleFill, intent: intent)
        else { return nil }
        return await self.startInstalledQueue(installed)
    }

    func installQueue(_ songs: [Song], startingAt index: Int, deferringSmartShuffleFill: Bool, intent: MusicPlaybackIntent) -> InstalledQueue? {
        guard self.player.acceptsMusicPlaybackIntent(intent), !songs.isEmpty else { return nil }
        var queue = PlaybackQueue(songs: songs, currentIndex: index)
        if self.player.shuffleEnabled {
            queue.shuffle(rememberingOrder: true)
        }
        self.beginContext(queue)
        self.isQueueLoading = deferringSmartShuffleFill
        return InstalledQueue(intent: intent, context: self.player.queueContext, isDeferred: deferringSmartShuffleFill)
    }

    @discardableResult
    func startInstalledQueue(_ installed: InstalledQueue) async -> UUID? {
        let token = installed.isDeferred ? installed.context : nil
        guard self.player.acceptsMusicPlaybackIntent(installed.intent) else { return token }
        self.startCurrentEntry()
        if self.player.shuffleMode == .smart, !installed.isDeferred {
            await self.fillSmartWindow()
        }
        return token
    }

    func isCurrentQueueLoad(_ token: UUID) -> Bool {
        token == self.player.queueContext
    }

    func appendOriginalTracks(_ songs: [Song]) {
        guard !songs.isEmpty else { return }
        let entries = songs.map { QueueEntry(song: $0) }
        self.player.playbackQueue.append(entries)
        if case let .shuffled(original) = self.player.playbackQueue.order {
            self.player.playbackQueue.order = .shuffled(original: original + entries)
        }
        if !self.isQueueLoading {
            self.player.session.save()
        }
    }

    func endQueueLoading(_ token: UUID) async {
        guard self.isCurrentQueueLoad(token), self.isQueueLoading else { return }
        self.isQueueLoading = false
        self.resetSmartShuffle()
        let owner = self.player.queueEntryIDOwningCurrentPlayback
        self.player.queueEditor.commit(recordingUndo: false) { queue in
            queue = queue.strippingSuggestions(keeping: owner)
            if self.player.shuffleEnabled {
                queue.shuffle(rememberingOrder: false)
            }
        }
        await self.fillSmartWindow()
    }

    func playWithRadio(song: Song, intent: MusicPlaybackIntent) async {
        guard self.player.acceptsMusicPlaybackIntent(intent) else { return }
        let seed = QueueEntry(song: song)
        self.beginContext(PlaybackQueue(entries: [seed]))
        self.startCurrentEntry()
        let context = self.player.queueContext
        let related = await self.fetchRadio(song.videoId, excluding: [])
        guard !related.isEmpty, context == self.player.queueContext,
              self.player.queueEntryIDOwningCurrentPlayback == seed.id
        else { return }
        self.player.queueEditor.commit(recordingUndo: false) { queue in
            queue.append(related)
            if self.player.shuffleEnabled {
                queue.shuffle(rememberingOrder: true)
            }
        }
    }

    func loadRadio(seed: Song, intent: MusicPlaybackIntent) async -> Bool {
        let context = self.player.queueContext
        let related = await self.fetchRadio(seed.videoId, excluding: [])
        guard !related.isEmpty, context == self.player.queueContext,
              self.player.acceptsMusicPlaybackIntent(intent), self.player.currentTrack?.videoId == seed.videoId,
              self.player.playbackQueue.isEmpty
        else { return false }
        let seedEntry = QueueEntry(song: seed)
        self.player.queueEditor.commit { queue in
            queue = PlaybackQueue(entries: [seedEntry] + related)
            if self.player.shuffleEnabled {
                queue.shuffle(rememberingOrder: true)
            }
        }
        self.player.playingEntryID = seedEntry.id
        return true
    }

    func startRadio(song: Song, queueEntryID: UUID?, intent: MusicPlaybackIntent) async {
        let player = self.player
        guard let owner = player.queueEntryIDOwningCurrentPlayback, player.currentTrack?.videoId == song.videoId,
              queueEntryID == nil || queueEntryID == owner
        else {
            await self.playWithRadio(song: song, intent: intent)
            return
        }
        guard player.acceptsMusicPlaybackIntent(intent) else { return }
        let wasEnded = player.state == .ended
        if player.state == .paused {
            player.transport.resume()
        }
        let context = player.queueContext
        let upToOwner = player.queueEntries.prefix { $0.id != owner }.map(\.song.videoId)
        let related = await self.fetchRadio(song.videoId, excluding: Set(upToOwner))
        guard !related.isEmpty, context == player.queueContext, player.queueEntryIDOwningCurrentPlayback == owner,
              let ownerIndex = player.playbackQueue.index(of: owner)
        else { return }
        let keptEntries = Array(player.queueEntries[...ownerIndex])
        let natural = PlaybackQueue(entries: keptEntries, order: player.playbackQueue.order).naturalOrder
        let queue = player.shuffleEnabled
            ? PlaybackQueue(entries: keptEntries + related.shuffled(), currentIndex: ownerIndex, order: .shuffled(original: natural + related))
            : PlaybackQueue(entries: keptEntries + related, currentIndex: ownerIndex)
        self.beginContext(queue)
        player.queueEditor.didMutate()
        if wasEnded, let next = queue.entries[safe: ownerIndex + 1] {
            await player.transport.playEntry(next.id, intent: intent)
        } else {
            await self.fillSmartWindow()
        }
    }

    func playWithMix(playlistId: String, startVideoId: String?, intent: MusicPlaybackIntent) async {
        guard self.player.acceptsMusicPlaybackIntent(intent), let client = self.player.ytMusicClient,
              let result = try? await client.getMixQueue(playlistId: playlistId, startVideoId: startVideoId),
              !result.songs.isEmpty, self.player.acceptsMusicPlaybackIntent(intent)
        else { return }
        self.beginContext(PlaybackQueue(songs: result.songs.shuffled()))
        let requiresAuth = self.player.authService?.hasPersonalAccount == true
        self.mix = result.continuationToken.map { Mix(token: $0, requiresAuth: requiresAuth) }
        self.startCurrentEntry()
    }

    func queueDidAdvance(intent: MusicPlaybackIntent) async {
        if self.mix != nil, self.player.playbackQueue.upcomingCount <= 10 {
            _ = await self.fetchMixContinuation(intent: intent)
        }
        guard self.player.acceptsMusicPlaybackIntent(intent) else { return }
        await self.fillSmartWindow()
    }

    func fetchMixContinuation(intent _: MusicPlaybackIntent) async -> Bool {
        if let mixTask {
            return await mixTask.value
        }
        guard let mix, !mix.requiresAuth || self.player.authService?.hasPersonalAccount == true,
              let client = self.player.ytMusicClient
        else { return false }
        let context = self.player.queueContext
        let task = Task { [player = self.player] () -> Bool in
            let result = try? await client.getMixQueueContinuation(continuationToken: mix.token)
            guard let result, context == player.queueContext, self.mix == mix else { return false }
            return self.applyMixContinuation(result, from: mix)
        }
        self.mixTask = task
        let appended = await task.value
        if self.mixTask == task {
            self.mixTask = nil
        }
        return appended
    }

    func scheduleSmartFill() {
        Task { [player = self.player] in await player.queueLoader.fillSmartWindow() }
    }

    func fillSmartWindow() async {
        let player = self.player
        guard player.shuffleMode == .smart, player.ytMusicClient != nil, !self.isQueueLoading,
              player.smartShuffleConfig().isEnabled
        else { return }
        if let smartTask {
            await smartTask.value
            return
        }
        let task = Task { [player = self.player] in await player.queueLoader.performSmartFill() }
        self.smartTask = task
        self.isApplyingSmartShuffle = true
        await task.value
        if self.smartTask == task {
            self.smartTask = nil
            self.isApplyingSmartShuffle = false
        }
    }
}

private extension MusicQueueLoader {
    func beginContex
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #579** (2026-11-11): **[Wrong repo] please ignore**
  *Symptoms*: ### Is there an existing issue for this?  - [x] I have searched the existing issues  ### Bug Description  Every track fails with "Time out, check internet connection (ERROR_UNKNOWN)". It is not a timeout: all three extractor tiers are rejected by YouTube's bot check.  My IP (a VPN exit) is challenged for anonymous requests. Official clients and other clients that send the login cookie play fine on it. SimpMusic is signed in, but per mitmproxy analysis, the stream request does not  ### Expected Behavior  When signed in, the stream request carries the login cookie.  ### Steps to Reproduce  1. Use an IP where YouTube challenges anonymous playback (e.g. a VPN exit). 2. Sign in on SimpMusic Desktop 2.5.0 (use official extension, paste cookies) and play any song.   ### macOS Version  Other  ### Kaset Version  2.5.0  ### Affected Area  Playback / Audio  ### Screenshots or Logs  _No response_  ### Additional Context  I have premium membership

- **Issue #574** (2026-11-09): **[Bug]: Google is blocking the sign in function**
  *Symptoms*: ### Is there an existing issue for this?  - [x] I have searched the existing issues  ### Bug Description  So it happens that Google is now blocking the in-app login window...  <img width="1181" height="943" alt="Image" src="https://github.com/user-attachments/assets/0d24bb67-21b2-4af8-a865-a558b7f54db6" />  Not sure that the recommended flow is now.  ### Expected Behavior  Google login is fixed (in a Google recommended way?)  ### Steps to Reproduce  1. Login  ### macOS Version  macOS 26 (Tahoe)  ### Kaset Version  0.14.2  ### Affected Area  Authentication / Login  ### Screenshots or Logs  _No response_  ### Additional Context  _No response_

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

### Incident Patch 1: `bafde99a` (2026-12-12)
**Commit Message**: fix(youtube): stop stale Home cards overlapping rails on launch (#689)

Signed-off-by: Sertac Ozercan <[REDACTED_EMAIL]>

**File**: `Sources/Kaset/Views/YouTube/YouTubeHomeView.swift` (modified, +0/-3)
```diff
@@ -50,7 +50,6 @@ struct YouTubeHomeView: View {
             LazyVStack(alignment: .leading, spacing: 32) {
                 ForEach(self.viewModel.sections) { section in
                     self.sectionRail(section)
-                        .transition(.opacity)
                 }
 
                 if self.viewModel.hasMoreTopicRails || self.viewModel.isLoadingTopicRails {
@@ -63,15 +62,13 @@ struct YouTubeHomeView: View {
                     ) {
                         await self.viewModel.loadMoreTopicRails()
                     }
-                    .transition(.opacity)
                 }
 
                 if !self.viewModel.videos.isEmpty || self.viewModel.hasMoreVideos {
                     self.forYouGrid
                 }
             }
             .padding(.vertical, 20)
-            .animation(AppAnimation.smooth, value: self.viewModel.sections.map(\.id))
         }
         .pullToRefresh {
             await self.viewModel.refresh()
```

---

### Incident Patch 2: `d5e6a414` (2026-12-12)
**Commit Message**: fix(player): start the next track while the window is hidden (#654)

Signed-off-by: Sertac Ozercan <[REDACTED_EMAIL]>
Co-authored-by: Sertac Ozercan <[REDACTED_EMAIL]>

**File**: `Sources/Kaset/AppDelegate.swift` (modified, +1/-0)
```diff
@@ -62,6 +62,7 @@ final class AppDelegate: NSObject, NSApplicationDelegate, NSWindowDelegate {
 
     func applicationDidBecomeActive(_: Notification) {
         SingletonPlayerWebView.shared.reassertMediaControlOverride()
+        self.playerService?.webSync.startRecovery.resumeIfStalled()
         let application = NSApplication.shared
         guard !self.revealMiniPlayer(),
               ![application.keyWindow, application.mainWindow].contains(where: { $0.map(Self.isAuxiliary) == true })
```

**File**: `Sources/Kaset/Services/Player/MusicStartRecovery.swift` (added, +103/-0)
```diff
@@ -0,0 +1,103 @@
+import Foundation
+
+@MainActor
+final class MusicStartRecovery {
+    private struct Attempt: Equatable {
+        let token: String
+        let videoId: String
+
+        init(_ load: MusicWebLoad) {
+            self.token = load.token
+            self.videoId = load.videoId
+        }
+    }
+
+    static let startWindow: TimeInterval = 3
+
+    var delays: [Duration] = [.milliseconds(1500), .seconds(3), .seconds(6), .seconds(12)]
+
+    private unowned let player: PlayerService
+    private var observed: MusicWebState?
+    private var current: Attempt?
+    private var retries = 0
+    private var settled: Attempt?
+    private var task: Task<Void, Never>?
+
+    init(player: PlayerService) {
+        self.player = player
+    }
+
+    var isRetryScheduled: Bool {
+        self.task != nil
+    }
+
+    var isStalled: Bool {
+        guard case let .loaded(load) = self.player.binding, load.wantsPlayback,
+              !self.player.isShowingAd, self.player.state != .ended, self.settled != Attempt(load),
+              let state = self.observed, state.token == load.token, state.videoId == load.videoId,
+              !state.isPlaying, state.progress < load.startAt + Self.startWindow
+        else { return false }
+        return true
+    }
+
+    func observe(_ state: MusicWebState) {
+        self.observed = state
+        guard let load = self.player.binding.load, state.token == load.token, state.videoId == load.videoId else { return }
+        let attempt = Attempt(load)
+        if self.current != attempt {
+            self.cancel()
+            self.current = attempt
+            self.retries = 0
+        }
+        if state.isPlaying, state.progress >= load.startAt + Self.startWindow {
+            self.settled = attempt
+        }
+        guard self.isStalled, self.task == nil, self.retries < self.delays.count else { return }
+        self.scheduleRetries(for: attempt)
+    }
+
+    func resumeIfStalled() {
+        guard self.isStalled else { return }
+        DiagnosticsLogger.player.info("Resuming a track that did not start while the app was inactive")
+        self.player.webPlayer.play()
+    }
+
+    func retire() {
+        guard let load = self.player.binding.load else { return }
+        self.settled = Attempt(load)
+        self.cancel()
+    }
+
+    func reset() {
+        self.cancel()
+        self.current = nil
+        self.retries = 0
+        self.settled = nil
+        self.observed = nil
+    }
+
+    private func cancel() {
+        self.task?.cancel()
+        self.task = nil
+    }
+
+    private func scheduleRetries(for attempt: Attempt) {
+        self.task = Task { [weak self] in
+            while let delay = self?.nextDelay(for: attempt) {
+                try? await Task.sleep(for: delay)
+                guard !Task.isCancelled, let self else { return }
+                guard self.current == attempt, self.isStalled else { break }
+                self.retries += 1
+                DiagnosticsLogger.player.info("Track did not start after loading; requesting native playback")
+                self.player.webPlayer.play()
+            }
+            guard !Task.isCancelled else { return }
+            self?.task = nil
+        }
+    }
+
+    private func nextDelay(for attempt: Attempt) -> Duration? {
+        guard self.current == attempt, self.retries < self.delays.count else { return nil }
+        return self.delays[self.retries]
+    }
+}
```

**File**: `Sources/Kaset/Services/Player/MusicTransport.swift` (modified, +1/-0)
```diff
@@ -164,6 +164,7 @@ final class MusicTransport {
             load.startAt = time
             player.binding = .loading(load)
         case .loaded:
+            player.webSync.startRecovery.retire()
             self.seekLoaded(to: time)
             return
         }
```

**File**: `Sources/Kaset/Services/Player/MusicWebSync.swift` (modified, +4/-0)
```diff
@@ -22,6 +22,7 @@ final class MusicWebSync {
     var adStallGrace: Duration = .seconds(15)
     var injectionRetryDelay: Duration = .seconds(2)
 
+    let startRecovery: MusicStartRecovery
     private unowned let player: PlayerService
     private(set) var injection: Injection = .none
     private var retryTask: Task<Void, Never>?
@@ -31,6 +32,7 @@ final class MusicWebSync {
 
     init(player: PlayerService) {
         self.player = player
+        self.startRecovery = MusicStartRecovery(player: player)
     }
 
     var isHandingOff: Bool {
@@ -49,6 +51,7 @@ final class MusicWebSync {
         self.endingToken = nil
         self.injection = .none
         self.lastAdProgress = nil
+        self.startRecovery.reset()
     }
 
     func handle(_ event: MusicBridgeEvent) {
@@ -113,6 +116,7 @@ final class MusicWebSync {
         default:
             return
         }
+        self.startRecovery.observe(state)
     }
 
     private func confirm(_ load: MusicWebLoad, state: MusicWebState) {
```

**File**: `Tests/KasetTests/MusicStartRecoveryTests.swift` (added, +153/-0)
```diff
@@ -0,0 +1,153 @@
+import Foundation
+import Testing
+@testable import Kaset
+
+@Suite("Music start recovery", .serialized, .tags(.service))
+@MainActor
+struct MusicStartRecoveryTests {
+    private let harness = PlayerHarness()
+
+    private var player: PlayerService {
+        self.harness.player
+    }
+
+    private func startConfirmed(_ ids: String...) async {
+        await self.player.playQueue(ids.map { TestFixtures.makeSong(id: $0, duration: 200) }, startingAt: 0)
+        self.harness.confirm()
+    }
+
+    private var playCalls: Int {
+        self.harness.web.calls.count(where: { $0 == .play })
+    }
+
+    private func startStalled(retries: Int) async {
+        self.player.webSync.startRecovery.delays = Array(repeating: .milliseconds(10), count: retries)
+        await self.player.playQueue(PlayerHarness.songs("a", "b"), startingAt: 0)
+        self.harness.web.reset()
+        self.harness.confirm(playing: false)
+    }
+
+    @Test("A track that loads but does not start gets bounded native play retries until it plays")
+    func stalledStartRetriesNativePlay() async {
+        defer { self.harness.tearDown() }
+        await self.startStalled(retries: 3)
+        #expect(self.playCalls == 1)
+        #expect(await eventually { self.playCalls == 4 && !self.player.webSync.startRecovery.isRetryScheduled })
+        #expect(self.playCalls == 4)
+    }
+
+    @Test("Start recovery stops once the track plays")
+    func stalledStartStopsWhenPlaying() async {
+        defer { self.harness.tearDown() }
+        await self.startStalled(retries: 3)
+        self.harness.confirm(playing: true, progress: 0.2)
+
+        #expect(await eventually { !self.player.webSync.startRecovery.isRetryScheduled })
+        #expect(self.playCalls == 1)
+        #expect(self.player.state == .playing)
+    }
+
+    @Test("A track that starts and then stalls within its first seconds keeps its full retry budget")
+    func startRecoveryKeepsBudgetAfterBriefPlayback() async {
+        defer { self.harness.tearDown() }
+        await self.startStalled(retries: 2)
+        self.harness.confirm(playing: true, progress: 0.1)
+        #expect(await eventually { !self.player.webSync.startRecovery.isRetryScheduled })
+        #expect(self.playCalls == 1)
+
+        self.harness.confirm(playing: false, progress: 0.3)
+        #expect(self.player.webSync.startRecovery.isRetryScheduled)
+        #expect(await eventually { self.playCalls == 3 && !self.player.webSync.startRecovery.isRetryScheduled })
+        #expect(self.playCalls == 3)
+    }
+
+    @Test("Seeking back into the first seconds after the track has played does not reopen start recovery")
+    func startRecoveryRetiresAfterStartWindow() async {
+        defer { self.harness.tearDown() }
+        self.player.webSync.startRecovery.delays = [.milliseconds(10)]
+        await self.startConfirmed("a", "b")
+        self.harness.confirm(progress: 4)
+        self.harness.web.reset()
+
+        self.harness.confirm(playing: false, progress: 1)
+        try? await Task.sleep(for: .milliseconds(30))
+        #expect(!self.player.webSync.startRecovery.isStalled)
+        self.player.webSync.startRecovery.resumeIfStalled()
+        #expect(self.playCalls == 0)
+    }
+
+    @Test("A stalled restore recovers relative to its start position, including after a pending seek")
+    func restoredStartRecoversAtPosition() async {
+        defer { self.harness.tearDown() }
+        self.player.webSync.startRecovery.delays = [.milliseconds(10)]
+        await self.startConfirmed("a")
+        self.player.transport.reload(at: 120, playing: true)
+        await self.player.seek(to: 150)
+        self.harness.web.reset()
+
+        self.harness.confirm(playing: false, progress: 150.5)
+        #expect(self.playCalls == 1)
+        #expect(self.player.webSync.startRecovery.isRetryScheduled)
+        #expect(await eventually { self.playCalls == 2 })
+    }
+
+    @Test("A user seek after a restored start retires start recovery")
+    func userSeekRetiresStartRecovery() async {
+        defer { self.harness.tearDown() }
+        self.player.webSync.startRecovery.delays = [.milliseconds(10)]
+        await self.startConfirmed("a", "b")
+        self.player.transport.reload(at: 120, playing: true)
+        self.harness.confirm(progress: 120.5)
+        await self.player.seek(to: 30)
+        self.harness.confirm(progress: 60)
+        self.harness.web.reset()
+
+        self.harness.confirm(playing: false, progress: 60)
+        try? await Task.sleep(for: .milliseconds(30))
+        self.player.webSync.startRecovery.resumeIfStalled()
+        #expect(self.playCalls == 0)
+    }
+
+    @Test("A pause right after the start is recovered, but a mid-track pause and a user pause are not")
+    func startRecoveryRespectsPauses() async {
+        defer { self.harness.tearDown() }
+        self.player.webSync.startRecovery.delays = [.milliseconds(10), .milliseconds(10)]
+        await self.startConfirmed
```

---

### Incident Patch 3: `6b4f1df1` (2026-12-11)
**Commit Message**: fix(player): play song video counterparts (#687)

Signed-off-by: Sertac Ozercan <[REDACTED_EMAIL]>

**File**: `Sources/Kaset/Models/MusicVideoType.swift` (modified, +1/-1)
```diff
@@ -8,6 +8,6 @@ enum MusicVideoType: String, Codable {
     case podcastEpisode = "MUSIC_VIDEO_TYPE_PODCAST_EPISODE"
 
     var hasVideoContent: Bool {
-        self == .omv
+        [.omv, .ugc, .officialSourceMusic].contains(self)
     }
 }
```

**File**: `Sources/Kaset/Models/Song.swift` (modified, +6/-1)
```diff
@@ -18,6 +18,7 @@ struct Song: Identifiable, Codable, Hashable {
     var isExplicit: Bool?
     var playlistSetVideoId: String?
     var audioTrackVideoId: String?
+    var videoCounterpartId: String?
 
     static func == (lhs: Song, rhs: Song) -> Bool {
         lhs.videoId == rhs.videoId
@@ -36,7 +37,7 @@ struct Song: Identifiable, Codable, Hashable {
     }
 
     var hasVideoContent: Bool {
-        self.musicVideoType?.hasVideoContent ?? self.hasVideo ?? false
+        (self.musicVideoType?.hasVideoContent ?? self.hasVideo ?? false) || self.videoCounterpartId != nil
     }
 
     func replacingDisplayMetadata(title: String, artists: [Artist], thumbnailURL: URL?) -> Song {
@@ -84,6 +85,10 @@ extension Song {
         self.isExplicit = try container.decodeIfPresent(Bool.self, forKey: .isExplicit)
         self.playlistSetVideoId = try container.decodeIfPresent(String.self, forKey: .playlistSetVideoId)
         self.audioTrackVideoId = try container.decodeIfPresent(String.self, forKey: .audioTrackVideoId)
+        self.videoCounterpartId = try container.decodeIfPresent(String.self, forKey: .videoCounterpartId)
+        if self.musicVideoType == .atv, self.videoCounterpartId == nil, self.hasVideo == false {
+            self.hasVideo = nil
+        }
     }
 }
 
```

**File**: `Sources/Kaset/Services/API/Parsers/MusicItemParser.swift` (modified, +1/-1)
```diff
@@ -207,7 +207,7 @@ enum MusicItemParser {
             thumbnailURL: song.thumbnailURL, videoId: song.videoId, isPlayable: song.isPlayable, hasVideo: song.hasVideo,
             musicVideoType: song.musicVideoType, likeStatus: song.likeStatus, isInLibrary: song.isInLibrary,
             feedbackTokens: song.feedbackTokens, isExplicit: song.isExplicit, playlistSetVideoId: song.playlistSetVideoId,
-            audioTrackVideoId: song.audioTrackVideoId
+            audioTrackVideoId: song.audioTrackVideoId, videoCounterpartId: song.videoCounterpartId
         )
     }
 }
```

**File**: `Sources/Kaset/Services/API/Parsers/SearchResponseParser.swift` (modified, +2/-2)
```diff
@@ -126,7 +126,7 @@ enum SearchResponseParser {
             return .podcastEpisode(Self.episode(renderer, title: title, videoId: playable.videoId))
         }
         let song = Self.song(renderer, title: title, videoId: playable.videoId, type: playable.type)
-        return kind == .video || [.omv, .ugc, .officialSourceMusic].contains(playable.type) ? .video(song) : .song(song)
+        return kind == .video || playable.type?.hasVideoContent == true ? .video(song) : .song(song)
     }
 
     private static func playable(_ renderer: JSON, endpoints: [JSON]) -> (videoId: String, type: MusicVideoType?)? {
@@ -205,7 +205,7 @@ enum SearchResponseParser {
             thumbnailURL: renderer.thumbnailURL,
             videoId: videoId,
             isPlayable: renderer.isPlayable,
-            hasVideo: type?.hasVideoContent,
+            hasVideo: type?.hasVideoContent == true ? true : nil,
             musicVideoType: type,
             isExplicit: renderer.isExplicit
         )
```

**File**: `Sources/Kaset/Services/API/Parsers/SongMetadataParser.swift` (modified, +14/-1)
```diff
@@ -5,11 +5,16 @@ enum SongMetadataParser {
     private static let removeIcons: Set = ["LIBRARY_REMOVE", "BOOKMARK"]
 
     static func parse(_ json: JSON, videoId: String) throws -> Song {
-        let panel = MusicItemParser.panelRenderer(json.queuePanel["contents"][0])
+        let item = json.queuePanel["contents"][0]
+        let panel = MusicItemParser.panelRenderer(item)
         guard var song = MusicItemParser.panelSong(panel, videoId: videoId) else {
             throw YTMusicError.parseError(message: "Failed to parse song metadata for \(videoId)")
         }
         song.musicVideoType = panel["navigationEndpoint", "watchEndpoint"].watchMusicVideoType
+        if let type = song.musicVideoType {
+            song.videoCounterpartId = type == .atv ? Self.videoCounterpartId(item) : nil
+            song.hasVideo = type.hasVideoContent || song.videoCounterpartId != nil
+        }
         song.isInLibrary = false
         for item in panel["menu", "menuRenderer", "items"].array {
             Self.applyServiceItem(item["menuServiceItemRenderer"], to: &song)
@@ -18,6 +23,14 @@ enum SongMetadataParser {
         return song
     }
 
+    private static func videoCounterpartId(_ item: JSON) -> String? {
+        item["playlistPanelVideoWrapperRenderer", "counterpart"].array.lazy.compactMap { counterpart -> String? in
+            let renderer = counterpart["counterpartRenderer", "playlistPanelVideoRenderer"]
+            guard renderer["navigationEndpoint", "watchEndpoint"].watchMusicVideoType?.hasVideoContent == true else { return nil }
+            return renderer["videoId"].string
+        }.first
+    }
+
     static func queue(_ json: JSON) -> RadioQueueResult {
         let panel = json.queuePanel
         let source = panel.exists ? panel : json["continuationContents", "playlistPanelContinuation"]
```

**File**: `Sources/Kaset/Services/Player/CurrentTrackLibrary.swift` (modified, +4/-4)
```diff
@@ -28,7 +28,7 @@ final class CurrentTrackLibrary {
     }
 
     func needsPlaybackMetadata(_ track: Song) -> Bool {
-        track.feedbackTokens == nil || self.manager.status(for: track) == nil || (track.musicVideoType == nil && track.hasVideo == nil)
+        track.feedbackTokens == nil || self.manager.status(for: track) == nil || (track.hasVideo == nil && track.musicVideoType?.hasVideoContent != true)
     }
 
     var canPerformAccountMutation: Bool {
@@ -189,9 +189,7 @@ final class CurrentTrackLibrary {
         if libraryIsCurrent {
             self.applyLibraryState(videoId: videoId, inLibrary: fetched.isInLibrary ?? false, tokens: fetched.feedbackTokens)
         }
-        if let type = fetched.musicVideoType {
-            player.updateVideoAvailability(hasVideo: type.hasVideoContent)
-        }
+        player.updateVideoAvailability(hasVideo: track.hasVideoContent)
         self.applyVideoMetadata(from: fetched, videoId: videoId)
         if let owner = player.queueEntryIDOwningCurrentPlayback {
             player.playbackQueue.updateSong(id: owner) { song in
@@ -207,6 +205,7 @@ final class CurrentTrackLibrary {
                 return merged
             }
         }
+        player.transport.syncVideoRecording()
         player.session.save()
         return fetched
     }
@@ -302,6 +301,7 @@ private extension CurrentTrackLibrary {
             var updated = song
             updated.musicVideoType = fetched.musicVideoType ?? song.musicVideoType
             updated.hasVideo = fetched.hasVideo ?? song.hasVideo
+            updated.videoCounterpartId = fetched.videoCounterpartId ?? song.videoCounterpartId
             return updated
         }
     }
```

**File**: `Sources/Kaset/Services/Player/MusicTransport.swift` (modified, +22/-3)
```diff
@@ -49,7 +49,7 @@ final class MusicTransport {
 
     func start(_ item: Item, at startAt: TimeInterval? = nil, playing: Bool = true) {
         let player = self.player
-        if case let .loaded(load) = player.binding, load.videoId == item.song.videoId,
+        if case .loaded = player.binding, player.currentTrack?.videoId == item.song.videoId,
            player.playingEntryID == item.entryID, player.currentEpisode == item.episode
         {
             if let startAt {
@@ -93,6 +93,18 @@ final class MusicTransport {
         self.issueLoad(at: position, playing: playing)
     }
 
+    func syncVideoRecording() {
+        let player = self.player
+        guard let track = player.currentTrack, let load = player.binding.load, load.videoId != self.webVideoId(for: track),
+              load.videoId == track.videoId || load.videoId == track.videoCounterpartId
+        else { return }
+        guard player.state != .ended else {
+            player.binding = .deferred(resumeAt: 0)
+            return
+        }
+        self.issueLoad(at: player.progress, playing: load.wantsPlayback)
+    }
+
     func clearBackStack() {
         self.backStack.removeAll()
     }
@@ -145,6 +157,9 @@ final class MusicTransport {
             return
         case .deferred:
             player.binding = .deferred(resumeAt: time)
+            if player.state == .ended {
+                player.state = .paused
+            }
         case var .loading(load):
             load.startAt = time
             player.binding = .loading(load)
@@ -325,8 +340,8 @@ private extension MusicTransport {
 
     func issueLoad(at startAt: TimeInterval, playing: Bool) {
         let player = self.player
-        guard let videoId = player.currentTrack?.videoId else { return }
-        let load = MusicWebLoad(videoId: videoId, startAt: startAt, wantsPlayback: playing)
+        guard let track = player.currentTrack else { return }
+        let load = MusicWebLoad(videoId: self.webVideoId(for: track), startAt: startAt, wantsPlayback: playing)
         player.binding = .loading(load)
         player.progress = startAt
         player.state = playing ? .loading : .paused
@@ -335,6 +350,10 @@ private extension MusicTransport {
         self.afterTrackChange()
     }
 
+    func webVideoId(for song: Song) -> String {
+        self.player.showVideo ? song.videoCounterpartId ?? song.videoId : song.videoId
+    }
+
     func afterTrackChange() {
         let player = self.player
         self.metadataTask?.cancel()
```

**File**: `Sources/Kaset/Services/Player/MusicWebSync.swift` (modified, +4/-2)
```diff
@@ -133,20 +133,21 @@ final class MusicWebSync {
     private func applyClock(_ state: MusicWebState, progress: TimeInterval? = nil) {
         let player = self.player
         let wantsPlayback = player.binding.wantsPlayback
+        let videoId = player.currentTrack.flatMap { $0.videoCounterpartId == state.videoId ? $0.videoId : nil } ?? state.videoId
         if state.isPlaying, !wantsPlayback {
             player.webPlayer.pause()
         }
         player.updatePlaybackState(
             isPlaying: state.isPlaying && wantsPlayback,
             progress: progress ?? state.progress,
             duration: state.duration,
-            observedVideoId: state.videoId
+            observedVideoId: videoId
         )
         player.lyricsTimeline.observePlayback(
             progress: progress ?? state.progress,
             isPlaying: state.isPlaying && wantsPlayback,
             rate: state.playbackRate,
-            videoId: state.videoId,
+            videoId: videoId,
             at: .now
         )
         player.library.applyWebMetadata(state)
@@ -161,6 +162,7 @@ final class MusicWebSync {
             player.transport.adopt(next, token: load.token)
             self.applyClock(state)
             self.syncInjection()
+            player.transport.syncVideoRecording()
             return
         }
         guard !self.isHandingOff else { return }
```

#### Recent Merged Pull Requests:
- **PR #692** (closed): feat: add artwork to track change notifications (@Arinjay-Tayde)
- **PR #689** (2026-12-12): fix(youtube): stop stale Home cards overlapping rails on launch (@sozercan)
- **PR #688** (2026-12-12): chore(lint): remove baseline and expand auth coverage (@sozercan)
- **PR #687** (2026-12-11): fix(player): play song video counterparts (@sozercan)
- **PR #684** (2026-12-12): chore(autoreview): use the installed sozercan/skills autoreview instead of a vendored copy (@sozercan)
- **PR #683** (2026-12-10): refactor: simplify architecture with typed JSON, state enums and a strict lint ratchet (@sozercan)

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
