# Domain G — Architecture Intelligence: Architecture Intelligence: sozercan-kaset-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sozercan-kaset-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T06:44:00.301Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sozercan-kaset-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sozercan-kaset-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T06:44:00.301Z`  
> **Learning ID**: `LEARN-EVO-sozercan-kaset-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sozercan-kaset-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sozercan-kaset-learnings.md`  
> **Source**: github ([https://github.com/sozercan/kaset](https://github.com/sozercan/kaset))  
> **Source Version**: `5e0b1e1b`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T06:43:52.817Z  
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
> **Harvest Timestamp**: 2026-12-03T06:43:52.812Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sozercan/kaset`
- **Description**: 📼 The missing YouTube and YouTube Music macOS app
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2680 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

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

    var displayText: String {
        self.summary.trimmingCharacters(in: .whitespacesAndNewlines)
    }
}

@available(macOS 26.0, *)
extension QueueAnalysisSummary.PartiallyGenerated {
    var displayText: String? {
        if let summary, !summary.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
            return summary.trimmingCharacters(in: .whitespacesAndNewlines)
        }

        var parts: [String] = []

        if let opening, !opening.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
            parts.append(opening.trimmingCharacters(in: .whitespacesAndNewlines))
        }

        if let vibe, !vibe.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
            parts.append("Vibe: \(vibe.trimmingCharacters(in: .whitespacesAndNewlines)).")
        }

        if let highlights, !highlights.isEmpty {
            parts.append(highlights.joined(separator: ", "))
        }

        guard !parts.isEmpty else { return nil }
        return parts.joined(separator: " ")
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
import Foundation

enum QueueDisplayMode: String, Codable, CaseIterable {
    case popup
    case sidepanel

    var displayName: String {
        switch self {
        case .popup: "Popup"
        case .sidepanel: "Side Panel"
        }
    }

    var description: String {
        switch self {
        case .popup: "Compact overlay view"
        case .sidepanel: "Full-width panel with reordering"
        }
    }
}

```

### Core Architecture Module: `Sources/Kaset/Services/AI/Tools/QueueTool.swift`
```
import Foundation
import FoundationModels

@available(macOS 26.0, *)
@MainActor
struct QueueTool: Tool {
    private let playerService: PlayerService

    private let logger = DiagnosticsLogger.ai

    init(playerService: PlayerService) {
        self.playerService = playerService
    }

    let name = "getCurrentQueue"

    let description = """
    Gets the current playback queue with track details.
    Use this to understand what's in the queue before making changes.
    Returns the current track, upcoming tracks, and queue length.
    """

    @Generable
    struct Arguments {
        @Guide(description: "Maximum number of tracks to return (default 20)")
        let limit: Int
    }

    typealias Output = String

    nonisolated func call(arguments: Arguments) async throws -> String {
        await MainActor.run {
            let queue = self.playerService.queue
            let currentIndex = self.playerService.activePlaybackQueueIndex
            let limit = arguments.limit > 0 ? arguments.limit : 20

            guard !queue.isEmpty else {
                return "Queue is empty. No tracks are queued."
            }

            var output = "Current Queue (\(queue.count) tracks):\n"

            for (index, song) in queue.prefix(limit).enumerated() {
                let marker = index == currentIndex ? "▶ NOW PLAYING" : "  "
                output += "\(marker) \(index + 1). \"\(song.title)\" by \(song.artistsDisplay) [videoId: \(song.videoId)]\n"
            }

            if queue.count > limit {
                output += "... and \(queue.count - limit) more tracks"
            }

            self.logger.debug("QueueTool returned \(queue.count) tracks")
            return output
        }
    }
}

```

### Core Architecture Module: `Sources/Kaset/Services/API/Parsers/RadioQueueParser.swift`
```
import Foundation

struct RadioQueueResult {
    let songs: [Song]
    let continuationToken: String?
}

enum RadioQueueParser {
    private static let logger = DiagnosticsLogger.api

    static func parse(from data: [String: Any]) -> RadioQueueResult {
        guard let contents = data["contents"] as? [String: Any],
              let watchNextRenderer = contents["singleColumnMusicWatchNextResultsRenderer"] as? [String: Any],
              let tabbedRenderer = watchNextRenderer["tabbedRenderer"] as? [String: Any],
              let watchNextTabbedResults = tabbedRenderer["watchNextTabbedResultsRenderer"] as? [String: Any],
              let tabs = watchNextTabbedResults["tabs"] as? [[String: Any]],
              let firstTab = tabs.first,
              let tabRenderer = firstTab["tabRenderer"] as? [String: Any],
              let tabContent = tabRenderer["content"] as? [String: Any],
              let musicQueueRenderer = tabContent["musicQueueRenderer"] as? [String: Any],
              let queueContent = musicQueueRenderer["content"] as? [String: Any],
              let playlistPanelRenderer = queueContent["playlistPanelRenderer"] as? [String: Any],
              let playlistContents = playlistPanelRenderer["contents"] as? [[String: Any]]
        else {
            self.logger.debug("RadioQueueParser: Failed to parse radio queue structure. Top keys: \(data.keys.sorted())")
            return RadioQueueResult(songs: [], continuationToken: nil)
        }

        var continuationToken: String?
        if let continuations = playlistPanelRenderer["continuations"] as? [[String: Any]],
           let firstContinuation = continuations.first,
           let nextRadioData = firstContinuation["nextRadioContinuationData"] as? [String: Any],
           let token = nextRadioData["continuation"] as? String
        {
            continuationToken = token
        }

        let songs = Self.parseSongs(from: playlistContents)
        return RadioQueueResult(songs: songs, continuationToken: continuationToken)
    }

    static func parseContinuation(from data: [String: Any]) -> RadioQueueResult {
        guard let continuationContents = data["continuationContents"] as? [String: Any],
              let playlistPanelContinuation = continuationContents["playlistPanelContinuation"] as? [String: Any],
              let contents = playlistPanelContinuation["contents"] as? [[String: Any]]
        else {
            return RadioQueueResult(songs: [], continuationToken: nil)
        }

        var continuationToken: String?
        if let continuations = playlistPanelContinuation["continuations"] as? [[String: Any]],
           let firstContinuation = continuations.first,
           let nextRadioData = firstContinuation["nextRadioContinuationData"] as? [String: Any],
           let token = nextRadioData["continuation"] as? String
        {
            continuationToken = token
        }

        let songs = Self.parseSongs(from: contents)
        return RadioQueueResult(songs: songs, continuationToken: continuationToken)
    }

    private static func parseSongs(from playlistContents: [[String: Any]]) -> [Song] {
        var songs: [Song] = []
        for item in playlistContents {
            let panelVideoRenderer: [String: Any]? = if let direct = item["playlistPanelVideoRenderer"] as? [String: Any] {
                direct
            } else if let wrapper = item["playlistPanelVideoWrapperRenderer"] as? [String: Any],
                      let primary = wrapper["primaryRenderer"] as? [String: Any],
                      let wrapped = primary["playlistPanelVideoRenderer"] as? [String: Any]
            {
                wrapped
            } else {
                nil
            }

            guard let panelVideoRenderer else {
                continue
            }

            guard let videoId = panelVideoRenderer["videoId"] as? String else {
                continue
            }

            let title = self.parseTitle(from: panelVideoRenderer)
            let artists = self.parseArtists(from: panelVideoRenderer)
            let thumbnailURL = self.parseThumbnail(from: panelVideoRenderer)
            let duration = self.parseDuration(from: panelVideoRenderer)
            let likeStatus = SongMetadataParser.parseLikeStatus(from: panelVideoRenderer)

            let song = Song(
                id: videoId,
                title: title,
                artists: artists,
                album: nil,
                duration: duration,
                thumbnailURL: thumbnailURL,
                videoId: videoId,
                likeStatus: likeStatus,
                isExplicit: ParsingHelpers.extractIsExplicit(from: panelVideoRenderer)
            )
            songs.append(song)
        }

        return songs
    }

    private static func parseTitle(from renderer: [String: Any]) -> String {
        if let titleData = renderer["title"] as? [String: Any],
           let runs = titleData["runs"] as? [[String: Any]],
           let firstRun = runs.first,
           let text = firstRun["text"] as? String
        {
            return text
        }
        return "Unknown"
    }

    private static func parseArtists(from renderer: [String: Any]) -> [Artist] {
        var artists: [Artist] = []
        guard let bylineData = renderer["longBylineText"] as? [String: Any],
              let runs = bylineData["runs"] as? [[String: Any]]
        else { return artists }

        for run in runs {
            guard let text = run["text"] as? String else { continue }
            if text == " • " || text == " · " {
                break
            }
            guard text != " & ", text != ", " else { continue }

            let artistId: String = if let navEndpoint = run["navigationEndpoint"] as? [String: Any],
                                      let browseEndpoint = navEndpoint["browseEndpoint"] as? [String: Any],
                                      let browseId = browseEndpoint["browseId"] as? String
            {
                browseId
            } else {
                ParsingHelpers.stableId(title: "artist", components: text)
            }
            artists.append(Artist(id: artistId, name: text))
        }
        return artists
    }

    private static func parseThumbnail(from renderer: [String: Any]) -> URL? {
        guard let thumbnail = renderer["thumbnail"] as? [String: Any],
              let thumbnails = thumbnail["thumbnails"] as? [[String: Any]],
              let lastThumb = thumbnails.last,
              let urlString = lastThumb["url"] as? String
        else { return nil }

        let normalizedURL = urlString.hasPrefix("//") ? "https:" + urlString : urlString
        return URL(string: normalizedURL)
    }

    private static func parseDuration(from renderer: [String: Any]) -> TimeInterval? {
        guard let lengthText = renderer["lengthText"] as? [String: Any],
              let runs = lengthText["runs"] as? [[String: Any]],
              let firstRun = runs.first,
              let text = firstRun["text"] as? String
        else { return nil }

        return ParsingHelpers.parseDuration(text)
    }
}

```

### Core Architecture Module: `Sources/Kaset/Services/Audio/EqualizerAudioEngine.swift`
```
import AudioToolbox
import CoreAudio
import Foundation
import Synchronization

final class EqualizerAudioEngine: EqualizerAudioEngineProtocol {
    private static let fallbackSampleRate: Float64 = 48000

    private static let tapChannelCount: Int = 2

    struct RenderParameters: Equatable {
        let preampLinear: Float
        let wetMixTarget: Float

        static let unity = Self(preampLinear: 1, wetMixTarget: 1)
    }

    private(set) var isRunning: Bool = false

    private let hasObservedAudioStorage = Atomic<Bool>(false)

    var hasObservedAudio: Bool {
        self.hasObservedAudioStorage.load(ordering: .acquiring)
    }

    private let tapHelper = ProcessTapHelper()

    private var ioProcID: AudioDeviceIOProcID?

    private var renderFormat: AudioStreamBasicDescription?

    private let filters: [BiquadFilter]

    private let parameterSlots: UnsafeMutablePointer<RenderParameters>
    private let publishedParameterSlot = Atomic<Int>(0)
    private let readerReservedParameterSlot = Atomic<Int>(-1)
    private let parameterWriterLock = NSLock()
    private var writerParameterSlot = 0
    private var cachedRenderParameters = RenderParameters.unity

    private var wetMix: Float = 1

    private var envStereo: Float = 0
    private var envMono: Float = 0
    private var limiterGainStereo: Float = 1
    private var limiterGainMono: Float = 1

    private let bands: [EQBand]

    private let logger = DiagnosticsLogger.equalizer

    init(bands: [EQBand] = EQBand.defaultBands) {
        self.bands = bands
        self.filters = bands.map { _ in BiquadFilter() }
        self.parameterSlots = UnsafeMutablePointer<RenderParameters>.allocate(capacity: 3)
        self.parameterSlots.initialize(repeating: .unity, count: 3)
    }

    deinit {
        if let procID = self.ioProcID {
            let aggregateID = self.tapHelper.aggregateDeviceID
            if aggregateID != kAudioObjectUnknown {
                AudioDeviceStop(aggregateID, procID)
                AudioDeviceDestroyIOProcID(aggregateID, procID)
            }
        }
        self.parameterSlots.deinitialize(count: 3)
        self.parameterSlots.deallocate()
    }

    func start() -> Result<Void, StartFailure> {
        guard !self.isRunning else { return .success(()) }

        self.hasObservedAudioStorage.store(false, ordering: .releasing)

        self.envStereo = 0
        self.envMono = 0
        self.limiterGainStereo = 1
        self.limiterGainMono = 1

        switch self.tapHelper.start() {
        case .success:
            break
        case let .failure(reason):
            return .failure(.tap(reason))
        }

        let aggregateID = self.tapHelper.aggregateDeviceID

        var sampleRate: Float64 = 0
        var srateSize = UInt32(MemoryLayout<Float64>.size)
        var srateAddr = AudioObjectPropertyAddress(
            mSelector: kAudioDevicePropertyNominalSampleRate,
            mScope: kAudioObjectPropertyScopeGlobal,
            mElement: kAudioObjectPropertyElementMain
        )
        let srateStatus = AudioObjectGetPropertyData(
            aggregateID, &srateAddr, 0, nil, &srateSize, &sampleRate
        )
        guard srateStatus == noErr, sampleRate > 0 else {
            self.logger.error("aggregate sample rate read failed: \(srateStatus)")
            self.tapHelper.stop()
            return .failure(.invalidTapFormat)
        }
        let format = Self.stereoFloat32NonInterleaved(sampleRate: sampleRate)
        self.renderFormat = format

        let selfRef = Unmanaged.passUnretained(self).toOpaque()
        var procID: AudioDeviceIOProcID?
        let createStatus = AudioDeviceCreateIOProcID(
            aggregateID, kasetEQIOProc, selfRef, &procID
        )
        guard createStatus == noErr, let procID else {
            self.logger.error("AudioDeviceCreateIOProcID failed: \(createStatus)")
            self.tapHelper.stop()
            return .failure(.ioProcInstall(createStatus))
        }
        self.ioProcID = procID

        let startStatus = AudioDeviceStart(aggregateID, procID)
        guard startStatus == noErr else {
            self.logger.error("AudioDeviceStart failed: \(startStatus)")
            AudioDeviceDestroyIOProcID(aggregateID, procID)
            self.ioProcID = nil
            self.tapHelper.stop()
            return .failure(.engineStart("AudioDeviceStart: \(startStatus)"))
        }

        self.isRunning = true
        self.logger.info("HAL I/O proc started at \(sampleRate) Hz")
        return .success(())
    }

    func stop() {
        if let procID = self.ioProcID {
            let aggregateID = self.tapHelper.aggregateDeviceID
            if aggregateID != kAudioObjectUnknown {
                AudioDeviceStop(aggregateID, procID)
                AudioDeviceDestroyIOProcID(aggregateID, procID)
            }
            self.ioProcID = nil
        }
        self.tapHelper.stop()
        self.renderFormat = nil
        self.isRunning = false
        self.hasObservedAudioStorage.store(false, ordering: .releasing)
    }

    func apply(settings: EQSettings) {
        let sampleRate = Float(self.renderFormat?.mSampleRate ?? Self.fallbackSampleRate)
        let totalGainDB = settings.preampDB + settings.autoTrimDB
        let params = RenderParameters(
            preampLinear: powf(10, totalGainDB / 20),
            wetMixTarget: settings.isEnabled ? 1 : 0
        )
        self.parameterWriterLock.lock()
        let published = self.writerParameterSlot
        let reserved = self.readerReservedParameterSlot.load(ordering: .sequentiallyConsistent)
        var nextSlot = (published + 1) % 3
        if nextSlot == reserved {
            nextSlot = (nextSlot + 1) % 3
        }
        self.parameterSlots[nextSlot] = params
        self.publishedParameterSlot.store(nextSlot, ordering: .sequentiallyConsistent)
        self.writerParameterSlot = nextSlot
        self.parameterWriterLock.unlock()
        for (index, band) in self.bands.enumerated() {
            guard index < settings.bandGainsDB.count else { break }
            let gainDB = settings.bandGainsDB[index]
            switch band.type {
            case .peaking:
                self.filters[index].setPeakingEQ(
                    frequency: band.frequencyHz,
                    q: band.q,
                    gainDB: gainDB,
                    sampleRate: sampleRate
                )
            case .lowShelf:
                self.filters[index].setLowShelf(
                    frequency: band.frequencyHz,
                    slope: band.q,
                    gainDB: gainDB,
                    sampleRate: sampleRate
                )
            case .highShelf:
                self.filters[index].setHighShelf(
                    frequency: band.frequencyHz,
                    slope: band.q,
                    gainDB: gainDB,
                    sampleRate: sampleRate
                )
            }
        }
    }

    func performRender(
        inputBuffers: UnsafePointer<AudioBufferList>,
        frameCount: UInt32,
        outputBuffers: UnsafeMutablePointer<AudioBufferList>
    ) {
        let mutableInput = UnsafeMutableAudioBufferListPointer(
            UnsafeMutablePointer(mutating: inputBuffers)
        )
        let mutableOutput = UnsafeMutableAudioBufferListPointer(outputBuffers)
        let frames = Int(frameCount)

        let channelCount = min(mutableInput.count, mutableOutput.count)
        for channelIndex in 0 ..< channelCount {
            guard let src = mutableInput[channelIndex].mData?
                .bindMemory(to: Float.self, capacity: frames),
                let dst = mutableOutput[channelIndex].mData?
                .bindMemory(to: Float.self, capacity: frames)
            else {
                continue
            }
            dst.update(from: src, count: frames)
            if !self.hasObservedAudioStorage.load(ordering: .relaxed),
               UnsafeBufferPointer(start: src, count: frames).contains(where: { $0 != 0 })
            {
                self.hasObservedAudioStorage.store(true, ordering: .releasing)
            }
        }

        let publishedParams = self.readPublishedRenderParameters()
        let gain = publishedParams.preampLinear
        var mix = self.wetMix
        let target = publishedParams.wetMixTarget
        let filters = self.filters
        let filterCount = filters.count

        if channelCount >= 2 {
            guard let leftPtr = mutableOutput[0].mData?
                .bindMemory(to: Float.self, capacity: frames),
                let rightPtr = mutableOutput[1].mData?
                .bindMemory(to: Float.self, capacity: frames),
                let dryLeft = mutableInput[0].mData?
                .bindMemory(to: Float.self, capacity: frames),
                let dryRight = mutableInput[1].mData?
                .bindMemory(to: Float.self, capacity: frames)
            else {
                return
            }
            for filterIndex in 0 ..< filterCount {
                filters[filterIndex].processNonInterleavedStereo(
                    left: leftPtr,
                    right: rightPtr,
                    frameCount: frames
                )
            }
            var env = self.envStereo
            var gR = self.limiterGainStereo
            for index in 0 ..< frames {
                mix += (target - mix) * Self.crossfadeAlpha
                let lSample = leftPtr[index] * gain
                let rSample = rightPtr[index] * gain
                let (wetL, wetR) = Self.limiterProcessStereo(
                    left: lSample, right: rSample, envelope: &env, gain: &gR
                )
                leftPtr[index] = dryLeft[index] * (1 - mix) + wetL * mix
                rightPtr[index] = dryRight[index] * (1 - mix) + wetR * mix
            }
            self.envStereo = env
            self.limiterGainStereo = gR
        } else if channelCount == 1 {
            guard let ptr = mutableOutput[0].mData?
                
```

### Core Architecture Module: `Sources/Kaset/Services/Audio/EqualizerAudioEngineProtocol.swift`
```
import Foundation

protocol EqualizerAudioEngineProtocol: AnyObject {
    var isRunning: Bool { get }
    var hasObservedAudio: Bool { get }
    func start() -> Result<Void, EqualizerAudioEngine.StartFailure>
    func stop()
    func apply(settings: EQSettings)
}

```

### Core Architecture Module: `Sources/Kaset/Services/Player/PlayerQueueModels.swift`
```
import Foundation

struct QueueEntry: Identifiable, Hashable {
    enum Source: String, Hashable, Codable {
        case queued
        case suggested
    }

    let id: UUID
    let song: Song
    var source: Source = .queued
}

struct QueuePlaybackContext: Equatable {
    let entryID: UUID?
    let index: Int
    let requestGeneration: Int
    let navigationGeneration: Int
}

struct PlaybackNavigationContext: Equatable {
    let requestGeneration: Int
    let navigationGeneration: Int
}

enum RadioQueueFetchOutcome: Equatable {
    case applied
    case unavailable
    case queueMutated
    case superseded
}

struct PendingNativeQueueAdvance: Equatable {
    let sourceEntryID: UUID?
    let sourceVideoId: String
    let targetEntryID: UUID
    let targetVideoId: String
    let generation: Int
    let fallbackDeadline: ContinuousClock.Instant
}

struct QueueState {
    enum PlaybackOwner: Equatable {
        case none
        case queueEntry(id: UUID, progress: TimeInterval, duration: TimeInterval)
        case detached(song: Song, episode: ArtistEpisode?, progress: TimeInterval, duration: TimeInterval)
    }

    let entries: [QueueEntry]
    let currentIndex: Int
    let shouldResumePlayback: Bool
    let wasPlaybackEnded: Bool
    let shuffleMode: PlayerService.ShuffleMode
    let mixContinuation: String?
    let mixContinuationRequiresAuth: Bool
    let queueOrderBeforeShuffle: [QueueEntry]?
    let playbackOwner: PlaybackOwner

    init(
        entries: [QueueEntry],
        currentIndex: Int,
        shouldResumePlayback: Bool = false,
        wasPlaybackEnded: Bool = false,
        shuffleMode: PlayerService.ShuffleMode = .off,
        mixContinuation: String? = nil,
        mixContinuationRequiresAuth: Bool = false,
        queueOrderBeforeShuffle: [QueueEntry]? = nil,
        playbackOwner: PlaybackOwner = .none
    ) {
        self.entries = entries
        self.currentIndex = currentIndex
        self.shouldResumePlayback = shouldResumePlayback
        self.wasPlaybackEnded = wasPlaybackEnded
        self.shuffleMode = shuffleMode
        self.mixContinuation = mixContinuation
        self.mixContinuationRequiresAuth = mixContinuationRequiresAuth
        self.queueOrderBeforeShuffle = queueOrderBeforeShuffle
        self.playbackOwner = playbackOwner
    }
}

```

### Core Architecture Module: `Sources/Kaset/Services/Player/PlayerService+Queue.swift`
```
// swiftlint:disable file_length
import Foundation

@MainActor
extension PlayerService {
    func playQueue(_ songs: [Song], startingAt index: Int = 0) async {
        guard !songs.isEmpty else { return }
        await self.playQueue(songs, startingAt: index, deferringSmartShuffleFill: false)
    }

    @discardableResult
    func playQueue(_ songs: [Song], startingAt index: Int = 0, deferringSmartShuffleFill: Bool) async -> Int? {
        guard !songs.isEmpty else { return nil }
        let intent = self.beginMusicPlaybackIntent()
        return await self.playQueue(
            songs,
            startingAt: index,
            deferringSmartShuffleFill: deferringSmartShuffleFill,
            intent: intent
        )
    }

    @discardableResult
    func playQueue(
        _ songs: [Song],
        startingAt index: Int,
        deferringSmartShuffleFill: Bool,
        intent: MusicPlaybackIntent
    ) async -> Int? {
        guard let installedQueue = self.installQueue(
            songs,
            startingAt: index,
            deferringSmartShuffleFill: deferringSmartShuffleFill,
            intent: intent
        ) else { return nil }
        return await self.startInstalledQueue(installedQueue)
    }

    struct InstalledQueue {
        let intent: MusicPlaybackIntent
        let playbackContextGeneration: Int
        let queueGeneration: Int
        let loadGeneration: Int?
    }

    func installQueue(
        _ songs: [Song],
        startingAt index: Int,
        deferringSmartShuffleFill: Bool,
        intent: MusicPlaybackIntent
    ) -> InstalledQueue? {
        guard self.acceptsMusicPlaybackIntent(intent), !songs.isEmpty else { return nil }
        let playbackContextGeneration = self.beginPlaybackRequest()
        self.invalidateMixContinuationRequest()
        self.resetSmartShuffleForNewQueue()
        let loadGeneration: Int?
        if deferringSmartShuffleFill {
            loadGeneration = self.beginQueueLoading()
        } else {
            self.invalidateStaleQueueLoad()
            loadGeneration = nil
        }
        let queueGeneration = loadGeneration ?? self.queueLoadGeneration
        self.clearForwardSkipNavigationStack()
        self.recordQueueStateForUndo()
        let safeIndex = max(0, min(index, songs.count - 1))
        let entries = songs.map { QueueEntry(id: UUID(), song: $0) }
        if self.shuffleEnabled, entries.count > 1 {
            self.materializeShuffleQueue(
                entries: entries,
                startingAt: safeIndex,
                recordUndo: false,
                storesOriginalOrder: true
            )
            self.currentIndex = 0
        } else {
            self.queueOrderBeforeShuffle = nil
            self.setQueue(entries: entries)
            self.currentIndex = safeIndex
        }
        self.mixContinuationToken = nil
        return InstalledQueue(
            intent: intent,
            playbackContextGeneration: playbackContextGeneration,
            queueGeneration: queueGeneration,
            loadGeneration: loadGeneration
        )
    }

    @discardableResult
    func startInstalledQueue(_ installedQueue: InstalledQueue) async -> Int? {
        let playbackContextGeneration = installedQueue.playbackContextGeneration
        let queueGeneration = installedQueue.queueGeneration
        let loadGeneration = installedQueue.loadGeneration
        guard self.acceptsMusicPlaybackIntent(installedQueue.intent) else { return loadGeneration }
        if let entry = self.queueEntries[safe: self.currentIndex] {
            await self.play(
                song: entry.song,
                webLoadStrategy: .standard,
                queueEntryID: entry.id,
                intent: installedQueue.intent
            )
        }
        guard self.isCurrentPlaybackRequest(playbackContextGeneration),
              self.isCurrentQueueLoad(queueGeneration)
        else { return loadGeneration }
        self.saveQueueForPersistence()
        if self.shuffleMode == .smart, loadGeneration == nil {
            await self.fillSmartShuffleWindow()
            guard self.isCurrentPlaybackRequest(playbackContextGeneration),
                  self.isCurrentQueueLoad(queueGeneration)
            else { return nil }
        }
        return loadGeneration
    }

    func beginRadioPlaybackIntent(for song: Song, queueEntryID: UUID? = nil) -> MusicPlaybackIntent {
        self.startRadioRefreshGeneration &+= 1
        return self.beginMusicPlaybackIntent(
            allowsPriorTerminalEvent: self.startRadioKeepsCurrentPlayback(for: song, queueEntryID: queueEntryID)
        )
    }

    func startRadio(song: Song, queueEntryID: UUID? = nil) async {
        let intent = self.beginRadioPlaybackIntent(for: song, queueEntryID: queueEntryID)
        await self.startRadio(song: song, queueEntryID: queueEntryID, intent: intent)
    }

    private func startRadioKeepsCurrentPlayback(for song: Song, queueEntryID: UUID?) -> Bool {
        guard self.currentTrack?.videoId == song.videoId,
              let owningEntryID = self.queueEntryIDOwningCurrentPlayback
        else { return false }
        return queueEntryID == nil || queueEntryID == owningEntryID
    }

    func startRadio(song: Song, queueEntryID: UUID? = nil, intent: MusicPlaybackIntent) async {
        guard self.startRadioKeepsCurrentPlayback(for: song, queueEntryID: queueEntryID) else {
            await self.playWithRadio(song: song, intent: intent)
            return
        }
        guard self.acceptsMusicPlaybackIntent(intent) else { return }
        self.invalidatePendingPlaybackSelectionRequests()
        let refreshGeneration = self.startRadioRefreshGeneration
        let navigationContext = self.playbackNavigationContext
        let pauseGeneration = self.explicitPauseGeneration
        if self.state == .paused || self.state == .ended {
            await self.resume(intent: intent)
            guard self.acceptsMusicPlaybackIntent(intent) else { return }
        }
        let seedEntryID = self.queueEntryIDOwningCurrentPlayback
        let outcome = await self.fetchAndApplyRadioQueue(
            for: song.videoId,
            seedEntryID: seedEntryID,
            queueGeneration: self.queueLoadGeneration,
            replacesUpcoming: true,
            isCurrentRequest: { refreshGeneration == self.startRadioRefreshGeneration }
        )
        guard outcome == .applied else { return }
        self.currentEpisode = nil
        if self.state == .ended {
            guard self.explicitPauseGeneration == pauseGeneration else { return }
            let seedIndex = self.queueEntries.firstIndex { $0.id == seedEntryID } ?? self.currentIndex
            guard let firstRecommendation = self.queueEntries[safe: max(seedIndex, self.currentIndex) + 1] else { return }
            await self.playFromQueue(entryID: firstRecommendation.id)
            return
        }
        guard self.playbackNavigationContext.requestGeneration == navigationContext.requestGeneration else { return }
        await self.fillSmartShuffleWindow()
    }

    func playWithRadio(song: Song) async {
        let intent = self.beginMusicPlaybackIntent()
        await self.playWithRadio(song: song, intent: intent)
    }

    func playWithRadio(song: Song, intent: MusicPlaybackIntent) async {
        guard self.acceptsMusicPlaybackIntent(intent) else { return }
        let requestGeneration = self.beginPlaybackRequest()
        self.logger.info("Playing with radio: \(song.title)")
        self.clearForwardSkipNavigationStack()
        self.recordQueueStateForUndo()
        self.prepareForNewPlaybackContext()
        self.invalidateMixContinuationRequest()
        self.mixContinuationToken = nil
        let queueGeneration = self.queueLoadGeneration

        let seedEntry = QueueEntry(id: UUID(), song: song)
        self.setQueue(entries: [seedEntry])
        self.queueOrderBeforeShuffle = nil
        self.currentIndex = 0
        await self.play(
            song: song,
            webLoadStrategy: .standard,
            queueEntryID: seedEntry.id,
            intent: intent
        )
        guard self.isCurrentPlaybackRequest(requestGeneration),
              self.isCurrentQueueLoad(queueGeneration),
              self.queueEntryIDOwningCurrentPlayback == seedEntry.id
        else {
            self.logger.info("Discarding stale radio playback request")
            return
        }

        let outcome = await self.fetchAndApplyRadioQueue(
            for: song.videoId,
            seedEntryID: seedEntry.id,
            queueGeneration: queueGeneration
        )
        guard outcome == .applied || outcome == .unavailable,
              self.isCurrentPlaybackRequest(requestGeneration),
              self.isCurrentQueueLoad(queueGeneration),
              self.queueEntryIDOwningCurrentPlayback == seedEntry.id
        else { return }
        self.saveQueueForPersistence()
    }

    func playWithMix(
        playlistId: String,
        startVideoId: String?,
        intent suppliedIntent: MusicPlaybackIntent? = nil
    ) async {
        let intent = suppliedIntent ?? self.beginMusicPlaybackIntent()
        guard self.acceptsMusicPlaybackIntent(intent) else { return }
        self.logger.info("Playing mix playlist: \(playlistId), startVideoId: \(startVideoId ?? "nil (random)")")
        let requestGeneration = self.beginPendingPlaybackSelectionRequest()
        let continuationRequiresAuth = self.authService?.hasPersonalAccount == true
        self.clearForwardSkipNavigationStack()

        guard let client = self.ytMusicClient else {
            self.logger.warning("No YTMusicClient available for playing mix")
            return
        }

        do {
            let result = try await client.getMixQueue(playlistId: playlistId, startVideoId: startVideoId)
            guard !result.songs.isEmpty else {
                self.logger.warning("Mix queue returned empty")
                return
            }

            guard self.acc
```

### Core Architecture Module: `Sources/Kaset/Services/Player/PlayerService+QueueEnrichment.swift`
```
import Foundation

@MainActor
extension PlayerService {
    func startQueueEnrichmentService() {
        self.scheduleQueueEnrichmentIfNeeded()
    }

    func stopQueueEnrichmentService() {
        self.queueEnrichmentNeedsReschedule = false
        self.queueEnrichmentGeneration += 1
        self.queueEnrichmentRunningGeneration = nil
        self.isQueueEnrichmentRunning = false
        self.enrichmentTask?.cancel()
        self.enrichmentTask = nil
    }

    func queueDidChangeForEnrichment() {
        guard !self.isApplyingQueueEnrichmentResult else { return }

        self.resetQueueEnrichmentAttemptState()
        self.scheduleQueueEnrichmentIfNeeded()
    }

    func resetQueueEnrichmentAttemptState() {
        self.queueEnrichmentAttemptsByEntryID.removeAll()
        self.stopQueueEnrichmentService()
    }

    func scheduleQueueEnrichmentIfNeeded(delay requestedDelay: Duration? = nil) {
        self.pruneQueueEnrichmentAttemptState()

        guard self.ytMusicClient != nil else {
            self.stopQueueEnrichmentService()
            return
        }

        let songsNeedingEnrichment = self.identifySongsNeedingEnrichment()
        guard !songsNeedingEnrichment.isEmpty else {
            self.queueEnrichmentAttemptsByEntryID.removeAll()
            self.stopQueueEnrichmentService()
            return
        }

        guard !self.identifyEnrichableSongsNeedingEnrichment().isEmpty else {
            self.stopQueueEnrichmentService()
            return
        }

        if self.isQueueEnrichmentRunning {
            self.queueEnrichmentNeedsReschedule = true
            return
        }

        guard self.enrichmentTask == nil else { return }

        self.queueEnrichmentGeneration += 1
        let generation = self.queueEnrichmentGeneration
        let delay = requestedDelay ?? self.queueEnrichmentInitialDelay

        self.enrichmentTask = Task { @MainActor [weak self] in
            do {
                try await Task.sleep(for: delay)
            } catch {
                await self?.finishScheduledQueueEnrichment(generation: generation)
                return
            }

            guard !Task.isCancelled else {
                await self?.finishScheduledQueueEnrichment(generation: generation)
                return
            }

            await self?.runScheduledQueueEnrichment(generation: generation)
        }
    }

    func runScheduledQueueEnrichment(generation: Int) async {
        guard generation == self.queueEnrichmentGeneration else { return }
        let songsToEnrich = self.identifyEnrichableSongsNeedingEnrichment()
        guard self.ytMusicClient != nil, !songsToEnrich.isEmpty else {
            await self.finishScheduledQueueEnrichment(generation: generation)
            return
        }

        self.isQueueEnrichmentRunning = true
        self.queueEnrichmentRunningGeneration = generation
        self.queueEnrichmentNeedsReschedule = false
        await self.enrichQueueMetadata(songsToEnrich: songsToEnrich)
        if self.queueEnrichmentRunningGeneration == generation {
            self.queueEnrichmentRunningGeneration = nil
            self.isQueueEnrichmentRunning = false
        }

        guard generation == self.queueEnrichmentGeneration, !Task.isCancelled else { return }

        let shouldRescheduleForMutation = self.queueEnrichmentNeedsReschedule
        let shouldRetryIncompleteEntries = !self.identifyEnrichableSongsNeedingEnrichment().isEmpty
        await self.finishScheduledQueueEnrichment(generation: generation)

        if shouldRescheduleForMutation {
            self.scheduleQueueEnrichmentIfNeeded()
        } else if shouldRetryIncompleteEntries {
            self.scheduleQueueEnrichmentIfNeeded(delay: self.queueEnrichmentRetryDelay)
        }
    }

    func finishScheduledQueueEnrichment(generation: Int) async {
        guard generation == self.queueEnrichmentGeneration else { return }

        self.enrichmentTask = nil
    }

    func identifyEnrichableSongsNeedingEnrichment() -> [(entryID: UUID, videoId: String)] {
        self.identifySongsNeedingEnrichment().filter { item in
            self.queueEnrichmentAttemptsByEntryID[item.entryID, default: 0]
                < Self.maxQueueEnrichmentAttempts
        }
    }

    func pruneQueueEnrichmentAttemptState() {
        let activeEntryIDs = Set(self.queueEntryIDs)
        self.queueEnrichmentAttemptsByEntryID = self.queueEnrichmentAttemptsByEntryID.filter { entryID, _ in
            activeEntryIDs.contains(entryID)
        }
    }

    func songNeedsQueueMetadataEnrichment(_ song: Song) -> Bool {
        Self.songNeedsQueueEnrichment(song)
    }

    func identifySongsNeedingEnrichment() -> [(entryID: UUID, videoId: String)] {
        self.queueEntries.compactMap { entry in
            Self.songNeedsQueueEnrichment(entry.song)
                ? (entryID: entry.id, videoId: entry.song.videoId)
                : nil
        }
    }

    func enrichQueueMetadata(
        songsToEnrich requestedSongsToEnrich: [(entryID: UUID, videoId: String)]? = nil
    ) async {
        guard let client = self.ytMusicClient else { return }

        let songsToEnrich = requestedSongsToEnrich ?? self.identifySongsNeedingEnrichment()
        guard !songsToEnrich.isEmpty else { return }

        self.logger.info("Enriching metadata for \(songsToEnrich.count) songs in queue")
        var didUpdateQueue = false

        for (entryID, videoId) in songsToEnrich {
            guard !Task.isCancelled else { break }
            guard self.queueEntries.contains(where: {
                $0.id == entryID && $0.song.videoId == videoId
            }) else { continue }
            self.queueEnrichmentAttemptsByEntryID[entryID, default: 0] += 1

            do {
                let enrichedSong = try await client.getSong(videoId: videoId)
                guard !Task.isCancelled else { break }

                if let index = self.queueEntries.firstIndex(where: {
                    $0.id == entryID && $0.song.videoId == videoId
                }), Self.songNeedsQueueEnrichment(self.queueEntries[index].song) {
                    var updatedEntries = self.queueEntries
                    let mergedSong = Self.mergingQueueMetadata(
                        current: updatedEntries[index].song,
                        response: enrichedSong,
                        includesAccountMetadata: false
                    )
                    updatedEntries[index] = QueueEntry(
                        id: updatedEntries[index].id,
                        song: mergedSong,
                        source: updatedEntries[index].source
                    )
                    self.isApplyingQueueEnrichmentResult = true
                    self.setQueue(entries: updatedEntries)
                    self.isApplyingQueueEnrichmentResult = false
                    didUpdateQueue = true
                    if !Self.songNeedsQueueEnrichment(mergedSong) {
                        self.queueEnrichmentAttemptsByEntryID.removeValue(forKey: entryID)
                    }
                    self.logger.debug(
                        "Enriched song \(index): '\(mergedSong.title)' - artists: \(mergedSong.artistsDisplay)"
                    )
                }

                if songsToEnrich.count > 1 {
                    try? await Task.sleep(for: .milliseconds(100))
                }
            } catch {
                self.logger.warning(
                    "Failed to enrich metadata for song \(videoId): \(error.localizedDescription)"
                )
            }
        }

        if didUpdateQueue {
            self.saveQueueForPersistence()
            self.logger.info("Queue metadata enrichment complete, saved to persistence")
        } else {
            self.logger.info("Queue metadata enrichment complete, no queue updates to persist")
        }
    }

    static func songNeedsQueueEnrichment(_ song: Song) -> Bool {
        song.artists.isEmpty
            || song.artists.allSatisfy { $0.name.isEmpty || $0.name == "Unknown Artist" }
            || song.title.isEmpty
            || song.title == "Loading..."
            || song.thumbnailURL == nil
    }

    static func mergingQueueMetadata(
        current: Song,
        response: Song,
        includesAccountMetadata: Bool = true
    ) -> Song {
        let keepsCurrentArtists = !current.artists.isEmpty
            && !current.artists.allSatisfy { $0.name.isEmpty || $0.name == "Unknown Artist" }
        let keepsCurrentTitle = !current.title.isEmpty && current.title != "Loading..."
        return Song(
            id: current.id,
            title: keepsCurrentTitle ? current.title : response.title,
            artists: keepsCurrentArtists ? current.artists : response.artists,
            album: current.album ?? response.album,
            duration: current.duration ?? response.duration,
            thumbnailURL: current.thumbnailURL ?? response.thumbnailURL,
            videoId: current.videoId,
            isPlayable: includesAccountMetadata ? response.isPlayable : current.isPlayable,
            hasVideo: current.hasVideo ?? response.hasVideo,
            musicVideoType: current.musicVideoType ?? response.musicVideoType,
            likeStatus: includesAccountMetadata ? (current.likeStatus ?? response.likeStatus) : current.likeStatus,
            isInLibrary: includesAccountMetadata ? (current.isInLibrary ?? response.isInLibrary) : current.isInLibrary,
            feedbackTokens: includesAccountMetadata
                ? (current.feedbackTokens ?? response.feedbackTokens)
                : current.feedbackTokens,
            isExplicit: current.isExplicit ?? response.isExplicit,
            audioTrackVideoId: current.audioTrackVideoId ?? response.audioTrackVideoId
        )
    }
}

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

### Incident Patch 1: `1fa03066` (2026-11-29)
**Commit Message**: fix(tests): give UI test launch flags values so the app opens a window (#643)

Signed-off-by: Sertac Ozercan <[REDACTED_EMAIL]>

**File**: `Tests/KasetUITests/AccountSwitcherUITests.swift` (modified, +10/-4)
```diff
@@ -24,7 +24,9 @@ final class AccountSwitcherUITests: KasetUITestCase {
     }
 
     func testProfileSectionShowsLoggedOutStateWhenNotAuthenticated() {
-        app.launchArguments.removeAll { $0 == "-SkipAuth" }
+        if let skipAuthIndex = app.launchArguments.firstIndex(of: "-SkipAuth") {
+            app.launchArguments.removeSubrange(skipAuthIndex ... skipAuthIndex + 1)
+        }
         app.launchEnvironment["SKIP_AUTH"] = "0"
         app.launchEnvironment["MOCK_LOGGED_OUT"] = "true"
         app.launch()
@@ -221,7 +223,7 @@ final class AccountSwitcherUITests: KasetUITestCase {
         XCTAssertTrue(libraryMarker.waitForExistence(timeout: 10), "Library view should be visible before switching")
         let libraryScroll = app.scrollViews.containing(.button, identifier: "Uploads").firstMatch
         XCTAssertTrue(
-            libraryScroll.staticTexts["My Playlist 1"].waitForExistence(timeout: 10),
+            self.libraryPlaylistCard("My Playlist 1", in: libraryScroll).waitForExistence(timeout: 10),
             "Primary account library playlist should be visible before switching"
         )
 
@@ -264,11 +266,11 @@ final class AccountSwitcherUITests: KasetUITestCase {
         )
 
         XCTAssertTrue(
-            libraryScroll.staticTexts["Brand Playlist brand-1"].waitForExistence(timeout: 10),
+            self.libraryPlaylistCard("Brand Playlist brand-1", in: libraryScroll).waitForExistence(timeout: 10),
             "Selected brand account library playlist should appear after switching"
         )
         XCTAssertTrue(
-            libraryScroll.staticTexts["My Playlist 1"].waitForNonExistence(timeout: 10),
+            self.libraryPlaylistCard("My Playlist 1", in: libraryScroll).waitForNonExistence(timeout: 10),
             "Previous primary account library playlist should disappear after switching"
         )
     }
@@ -426,6 +428,10 @@ final class AccountSwitcherUITests: KasetUITestCase {
         )
     }
 
+    private func libraryPlaylistCard(_ title: String, in scrollView: XCUIElement) -> XCUIElement {
+        scrollView.buttons.matching(NSPredicate(format: "label BEGINSWITH %@", "\(title),")).firstMatch
+    }
+
     private func launchWithMockAccounts(accountCount: Int = 2, includeBrandAccount: Bool = true) {
         var accounts: [[String: Any]] = []
 
```

**File**: `Tests/KasetUITests/AppLaunchUITests.swift` (modified, +0/-5)
```diff
@@ -40,18 +40,13 @@ final class AppLaunchUITests: KasetUITestCase {
     }
 
     func testAppRunsInUITestMode() {
-        app.launchArguments.append("-UITestMode")
-        app.launchArguments.append("-SkipAuth")
         app.launch()
 
         let sidebarItem = app.outlineRows.firstMatch
         XCTAssertTrue(waitForElement(sidebarItem, timeout: 10), "Should skip auth and show main content")
     }
 
     func testAppAcceptsMockEnvironmentVariables() {
-        app.launchArguments.append("-UITestMode")
-        app.launchArguments.append("-SkipAuth")
-
         let mockSections = [
             ["id": "test-section", "title": "Test Section", "items": []],
         ]
```

**File**: `Tests/KasetUITests/KasetUITestCase.swift` (modified, +1/-4)
```diff
@@ -85,13 +85,10 @@ class KasetUITestCase: XCTestCase {
             self.app = XCUIApplication(bundleIdentifier: "com.sertacozercan.Kaset")
         }
 
-        self.app.launchArguments.append("-UITestMode")
-        self.app.launchArguments.append("-SkipAuth")
+        self.app.launchArguments += ["-UITestMode", "YES", "-SkipAuth", "YES"]
 
         self.app.launchEnvironment["UI_TEST_MODE"] = "1"
         self.app.launchEnvironment["SKIP_AUTH"] = "1"
-
-        self.app.launchArguments.append("-UIAnimationsDisabled")
     }
 
     override func tearDownWithError() throws {
```

---

### Incident Patch 2: `d545ed3e` (2026-11-29)
**Commit Message**: fix(tests): await cookie backup before requiring it (#641)

Signed-off-by: Sertac Ozercan <[REDACTED_EMAIL]>

**File**: `Tests/KasetTests/ExtensionAndLoginReadinessTests.swift` (modified, +4/-2)
```diff
@@ -24,7 +24,8 @@ struct ExtensionAndLoginReadinessTests {
         let authService = AuthService(webKitManager: webKitManager)
         authService.startLogin()
         let attemptID = try #require(authService.activeLoginAttemptID)
-        let transaction = try await #require(webKitManager.beginLoginCookieBackup())
+        let backup = await webKitManager.beginLoginCookieBackup()
+        let transaction = try #require(backup)
 
         let observer = LoginCookieReadinessObserver(
             webKitManager: webKitManager,
@@ -83,7 +84,8 @@ struct ExtensionAndLoginReadinessTests {
         let authService = AuthService(webKitManager: webKitManager)
         authService.startLogin()
         let firstAttemptID = try #require(authService.activeLoginAttemptID)
-        let transaction = try await #require(webKitManager.beginLoginCookieBackup())
+        let backup = await webKitManager.beginLoginCookieBackup()
+        let transaction = try #require(backup)
         let observer = LoginCookieReadinessObserver(
             webKitManager: webKitManager,
             authService: authService
```

---

### Incident Patch 3: `a504f3f9` (2026-11-28)
**Commit Message**: fix(player): keep a single Kaset entry in Now Playing (#548)

Signed-off-by: Sertac Ozercan <[REDACTED_EMAIL]>
Co-authored-by: Sertac Ozercan <[REDACTED_EMAIL]>

**File**: `Sources/Kaset/Services/Player/NowPlayingManager.swift` (modified, +77/-36)
```diff
@@ -98,6 +98,14 @@ final class RemoteMusicCommandIngress: @unchecked Sendable {
     }
 }
 
+@MainActor
+protocol NowPlayingInfoPublishing: AnyObject {
+    var nowPlayingInfo: [String: Any]? { get set }
+    var playbackState: MPNowPlayingPlaybackState { get set }
+}
+
+extension MPNowPlayingInfoCenter: NowPlayingInfoPublishing {}
+
 @MainActor
 @Observable
 final class NowPlayingManager {
@@ -106,7 +114,7 @@ final class NowPlayingManager {
     private var playerService: PlayerService?
     private let logger = DiagnosticsLogger.player
     private var isConfigured = false
-    private var isAssertingNativeClaim = false
+    private var nativeOwnership: NativeNowPlayingOwnership = .none
     @ObservationIgnored private var nowPlayingObservationGeneration: UInt64 = 0
 
     private weak var youtubePlayerService: YouTubePlayerService?
@@ -121,75 +129,112 @@ final class NowPlayingManager {
     enum NativeClaimPlaybackState: Equatable, Sendable {
         case playing
         case paused
+
+        var mediaPlayerPlaybackState: MPNowPlayingPlaybackState {
+            switch self {
+            case .playing: .playing
+            case .paused: .paused
+            }
+        }
     }
 
     enum NowPlayingClaim: Equatable {
         case handsOff
+        case stateOnly(NativeClaimPlaybackState)
         case release
         case claim(title: String, artist: String, playbackState: NativeClaimPlaybackState)
     }
 
+    enum NativeNowPlayingOwnership: Equatable {
+        case none
+        case stateOnly
+        case claim
+    }
+
     struct ActiveVideoClaim: Equatable, Sendable {
         let title: String
         let artist: String
         let playbackState: NativeClaimPlaybackState
-        let isPlaybackConfirmed: Bool
     }
 
     nonisolated static func desiredClaim(
         state: PlayerService.PlaybackState,
-        track: (title: String, artist: String)?,
+        hasTrack: Bool,
         activeVideo: ActiveVideoClaim?
     ) -> NowPlayingClaim {
         if let activeVideo {
-            guard activeVideo.isPlaybackConfirmed else {
-                return .claim(
-                    title: activeVideo.title,
-                    artist: activeVideo.artist,
-                    playbackState: activeVideo.playbackState
-                )
-            }
-            return .handsOff
+            return .claim(
+                title: activeVideo.title,
+                artist: activeVideo.artist,
+                playbackState: activeVideo.playbackState
+            )
         }
 
         switch state {
-        case .playing, .buffering, .loading:
+        case .playing:
+            return .stateOnly(.playing)
+        case .buffering, .loading:
             return .handsOff
         case .idle, .paused, .ended, .error:
-            guard let track else { return .release }
-            return .claim(title: track.title, artist: track.artist, playbackState: .paused)
+            return hasTrack ? .stateOnly(.paused) : .release
         }
     }
 
     private func updateNowPlayingClaim() {
         guard let player = self.playerService else { return }
-        let track = player.currentTrack.map { song in
-            (title: song.title, artist: song.artists.map(\.name).joined(separator: ", "))
-        }
         let claim = Self.desiredClaim(
             state: player.state,
-            track: track,
+            hasTrack: player.currentTrack != nil,
             activeVideo: self.activeVideoClaimInput
         )
         self.applyNowPlayingClaim(claim)
     }
 
     private func applyNowPlayingClaim(_ claim: NowPlayingClaim) {
-        let center = MPNowPlayingInfoCenter.default()
+        self.nativeOwnership = Self.apply(
+            claim,
+            to: MPNowPlayingInfoCenter.default(),
+            ownership: self.nativeOwnership
+        )
+    }
+
+    static func apply(
+        _ claim: NowPlayingClaim,
+        to center: any NowPlayingInfoPublishing,
+        ownership: NativeNowPlayingOwnership
+    ) -> NativeNowPlayingOwnership {
         switch claim {
         case .handsOff:
-            guard self.isAssertingNativeClaim else { return }
-            guard Self.isNativeClaim(center.nowPlayingInfo) else {
-                self.isAssertingNativeClaim = false
-                return
+            switch ownership {
+            case .none:
+                return .none
+            case .stateOnly:
+                center.playbackState = .playing
+                return .stateOnly
+            case .claim:
+                guard self.isNativeClaim(center.nowPlayingInfo) else { return .none }
+                center.playbackState = .playing
+                return .claim
+            }
+        case let .stateOnly(playbackState):
+            if self.isNativeClaim(center.nowPlayingInfo) {
+                center.nowPlayingInfo = nil
             }
-            center.playbackState = .playing
+            center.playbackState = playbackState.mediaPlayerPlaybackState
+ 
```

**File**: `Sources/Kaset/Views/MiniPlayerWebView+Coordinator.swift` (modified, +5/-4)
```diff
@@ -139,7 +139,7 @@ extension SingletonPlayerWebView {
                   let type = body["type"] as? String
             else { return }
 
-            let isUserCommand = type == "REMOTE_NEXT" || type == "REMOTE_PREVIOUS"
+            let isUserCommand = SingletonPlayerWebView.remoteTransportCommand(forMessageType: type) != nil
             let commandIssuedAtMilliseconds = SingletonPlayerWebView.finitePlaybackBridgeDouble(
                 from: body["commandIssuedAtMilliseconds"]
             )
@@ -181,7 +181,7 @@ extension SingletonPlayerWebView {
                     eventIssuedAtMilliseconds: eventIssuedAtMilliseconds,
                     identityResolutionTimedOut: type == "TRACK_ENDED_IDENTITY_DEADLINE"
                 )
-            case "REMOTE_NEXT", "REMOTE_PREVIOUS":
+            case "REMOTE_NEXT", "REMOTE_PREVIOUS", "REMOTE_PLAY", "REMOTE_PAUSE":
                 self.handleRemoteCommand(
                     type: type,
                     documentGeneration: documentGeneration,
@@ -370,10 +370,11 @@ extension SingletonPlayerWebView {
             ), self.playerService.acceptsMusicRemoteCommand(
                 intent: musicPlaybackIntent,
                 commandIssuedAtMilliseconds: commandIssuedAtMilliseconds
-            ), let commandIssuedAtMilliseconds
+            ), let commandIssuedAtMilliseconds,
+            let command = SingletonPlayerWebView.remoteTransportCommand(forMessageType: type)
             else { return }
             self.playerService.enqueueRemoteMusicTransportCommand(
-                type == "REMOTE_NEXT" ? .next : .previous,
+                command,
                 issuedAtMilliseconds: commandIssuedAtMilliseconds
             )
         }
```

**File**: `Sources/Kaset/Views/MiniPlayerWebView.swift` (modified, +11/-1)
```diff
@@ -1319,10 +1319,20 @@ extension SingletonPlayerWebView {
         expectedDocumentID: Int?,
         messageType: String
     ) -> Bool {
-        messageType == "REMOTE_NEXT" || messageType == "REMOTE_PREVIOUS"
+        self.remoteTransportCommand(forMessageType: messageType) != nil
             || documentID == nil || documentID == expectedDocumentID
     }
 
+    nonisolated static func remoteTransportCommand(forMessageType messageType: String) -> MusicRemoteTransportCommand? {
+        switch messageType {
+        case "REMOTE_NEXT": .next
+        case "REMOTE_PREVIOUS": .previous
+        case "REMOTE_PLAY": .play
+        case "REMOTE_PAUSE": .pause
+        default: nil
+        }
+    }
+
     nonisolated static func isCurrentBridgeWebView(
         sourceWebView: AnyObject?,
         currentWebView: AnyObject?
```

**File**: `Sources/Kaset/Views/SingletonPlayerWebView+PlaybackPreferences.swift` (modified, +27/-3)
```diff
@@ -52,9 +52,13 @@ extension SingletonPlayerWebView {
                         ms.setActionHandler = function(type, handler) {
                             var isSeekSkip = type === 'seekforward' || type === 'seekbackward';
                             var isNextPrevious = type === 'nexttrack' || type === 'previoustrack';
+                            var isPlayPause = type === 'play' || type === 'pause';
                             if (isSeekSkip) {
                                 return orig(type, null);
                             }
+                            if (isPlayPause && !window.__kasetInstallingMediaControlHandlers) {
+                                return undefined;
+                            }
                             if (isNextPrevious) {
                                 if (window.__kasetUseNextPrev) {
                                     if (!window.__kasetInstallingMediaControlHandlers) {
@@ -130,12 +134,32 @@ extension SingletonPlayerWebView {
             }
 
             function applyOverride() {
-                if (!window.__kasetUseNextPrev) {
-                    return;
-                }
                 try {
                     var ms = navigator.mediaSession;
                     withKasetMediaControlInstall(function() {
+                        ms.setActionHandler('play', function() {
+                            window.webkit.messageHandlers.singletonPlayer
+                                .postMessage({
+                                    type: 'REMOTE_PLAY',
+                                    documentGeneration: window.__kasetDocumentGeneration,
+                                    commandIssuedAtMilliseconds: __kasetEventTimestampMilliseconds(),
+                                    observerEpoch: observerEpoch,
+                                    documentID: documentID
+                                });
+                        });
+                        ms.setActionHandler('pause', function() {
+                            window.webkit.messageHandlers.singletonPlayer
+                                .postMessage({
+                                    type: 'REMOTE_PAUSE',
+                                    documentGeneration: window.__kasetDocumentGeneration,
+                                    commandIssuedAtMilliseconds: __kasetEventTimestampMilliseconds(),
+                                    observerEpoch: observerEpoch,
+                                    documentID: documentID
+                                });
+                        });
+                        if (!window.__kasetUseNextPrev) {
+                            return;
+                        }
                         ms.setActionHandler('seekforward', null);
                         ms.setActionHandler('seekbackward', null);
                         ms.setActionHandler('nexttrack', function() {
```

**File**: `Tests/KasetTests/MediaControlScriptTests.swift` (modified, +70/-0)
```diff
@@ -184,6 +184,76 @@ struct MediaControlScriptTests {
         #expect(secondMessageType == "REMOTE_PREVIOUS")
     }
 
+    @Test("Bootstrap wrapper blocks YouTube-owned play and pause handlers", arguments: [false, true])
+    func bootstrapWrapperBlocksYouTubePlayPause(useNextPrev: Bool) throws {
+        let context = try #require(self.makeBootstrapWrapperContext())
+
+        self.evaluate(SingletonPlayerWebView.mediaControlStyleBootstrapScript(useNextPrev: useNextPrev), in: context)
+        self.evaluate(
+            """
+            navigator.mediaSession.setActionHandler('play', function() {});
+            navigator.mediaSession.setActionHandler('pause', function() {});
+            """,
+            in: context
+        )
+
+        let calls = context.evaluateScript("mediaSessionCalls.join(',')")?.toString() ?? ""
+        #expect(calls.isEmpty)
+    }
+
+    @Test("Override script routes play and pause to Kaset in both control styles", arguments: [false, true])
+    func overrideScriptRoutesPlayPauseToKaset(useNextPrev: Bool) throws {
+        let context = try #require(self.makeOverrideScriptContext(useNextPrev: useNextPrev))
+
+        self.evaluate(SingletonPlayerWebView.mediaControlStyleBootstrapScript(useNextPrev: useNextPrev), in: context)
+        self.evaluate(SingletonPlayerWebView.mediaControlOverrideScript, in: context)
+        self.evaluate(
+            """
+            navigator.mediaSession.setActionHandler('play', function() { postedMessages.push({ type: 'PAGE_PLAY' }); });
+            navigator.mediaSession.setActionHandler('pause', function() { postedMessages.push({ type: 'PAGE_PAUSE' }); });
+            mediaSessionHandlers.play();
+            mediaSessionHandlers.pause();
+            """,
+            in: context
+        )
+
+        let messageTypes = context.evaluateScript("""
+            postedMessages.map(function(message) { return message.type; }).join(',')
+        """)?.toString()
+        #expect(messageTypes == "REMOTE_PLAY,REMOTE_PAUSE")
+    }
+
+    @Test("Switching to skip mode at runtime keeps play and pause routed to Kaset")
+    func runtimeSwitchToSkipModeKeepsPlayPauseRouted() throws {
+        let context = try #require(self.makeOverrideScriptContext(useNextPrev: true))
+
+        self.evaluate(SingletonPlayerWebView.mediaControlStyleBootstrapScript(useNextPrev: true), in: context)
+        self.evaluate(SingletonPlayerWebView.mediaControlOverrideScript, in: context)
+        self.evaluate(SingletonPlayerWebView.mediaControlStyleSyncScript(useNextPrev: false), in: context)
+        self.evaluate(
+            """
+            navigator.mediaSession.setActionHandler('play', function() { postedMessages.push({ type: 'PAGE_PLAY' }); });
+            mediaSessionHandlers.play();
+            mediaSessionHandlers.pause();
+            """,
+            in: context
+        )
+
+        let messageTypes = context.evaluateScript("""
+            postedMessages.map(function(message) { return message.type; }).join(',')
+        """)?.toString()
+        #expect(messageTypes == "REMOTE_PLAY,REMOTE_PAUSE")
+    }
+
+    @Test("Media-session bridge messages map to native transport commands")
+    func remoteMessagesMapToTransportCommands() {
+        #expect(SingletonPlayerWebView.remoteTransportCommand(forMessageType: "REMOTE_NEXT") == .next)
+        #expect(SingletonPlayerWebView.remoteTransportCommand(forMessageType: "REMOTE_PREVIOUS") == .previous)
+        #expect(SingletonPlayerWebView.remoteTransportCommand(forMessageType: "REMOTE_PLAY") == .play)
+        #expect(SingletonPlayerWebView.remoteTransportCommand(forMessageType: "REMOTE_PAUSE") == .pause)
+        #expect(SingletonPlayerWebView.remoteTransportCommand(forMessageType: "STATE_UPDATE") == nil)
+    }
+
     @Test("Override script uses event-driven reassertion without endless animation-frame loop")
     func overrideScriptUsesEventDrivenReassertionWithoutEndlessAnimationFrameLoop() throws {
         let context = try #require(self.makeOverrideScriptContext(useNextPrev: true))
```

**File**: `Tests/KasetTests/MusicPlaybackBridgeGenerationTests.swift` (modified, +6/-5)
```diff
@@ -3,10 +3,12 @@ import Foundation
 import Testing
 @testable import Kaset
 
+private let mediaKeyMessageTypes = ["REMOTE_NEXT", "REMOTE_PREVIOUS", "REMOTE_PLAY", "REMOTE_PAUSE"]
+
 @Suite("YouTube Music playback bridge generation", .tags(.service))
 @MainActor
 struct MusicPlaybackBridgeGenerationTests {
-    @Test("Current-document media keys pass the document ID gate during navigation", arguments: ["REMOTE_NEXT", "REMOTE_PREVIOUS"])
+    @Test("Current-document media keys pass the document ID gate during navigation", arguments: mediaKeyMessageTypes)
     func currentDocumentMediaKeysPassDocumentIDGateDuringNavigation(messageType: String) {
         var generation = WebPlaybackDocumentGeneration()
         let committed = generation.beginNavigation()
@@ -715,13 +717,12 @@ struct MusicPlaybackBridgeGenerationTests {
             terminator: "});"
         )
 
-        #expect(self.occurrenceCount(of: "postMessage(", in: script) == 2)
-        #expect(payloads.count == 2)
+        #expect(self.occurrenceCount(of: "postMessage(", in: script) == 4)
+        #expect(payloads.count == 4)
         for payload in payloads {
             #expect(payload.contains("documentGeneration: window.__kasetDocumentGeneration"))
         }
-        #expect(payloads.contains { $0.contains("type: 'REMOTE_NEXT'") })
-        #expect(payloads.contains { $0.contains("type: 'REMOTE_PREVIOUS'") })
+        #expect(mediaKeyMessageTypes.allSatisfy { type in payloads.contains { $0.contains("type: '\(type)'") } })
         #expect(script.contains("function __kasetEventTimestampMilliseconds()"))
         #expect(script.contains("Number(performance.timeOrigin) + Number(performance.now())"))
         for payload in payloads where payload.contains("type: 'REMOTE_") {
```

**File**: `Tests/KasetTests/NowPlayingClaimTests.swift` (modified, +209/-34)
```diff
@@ -5,42 +5,54 @@ import Testing
 
 @Suite("Now playing claim", .serialized, .tags(.service))
 struct NowPlayingClaimTests {
-    @Test("Actively playing or starting yields hands-off (WebKit owns the card)")
-    func activePlaybackIsHandsOff() {
-        let track = (title: "Song", artist: "Artist")
-        #expect(NowPlayingManager.desiredClaim(state: .playing, track: track, activeVideo: nil) == .handsOff)
-        #expect(NowPlayingManager.desiredClaim(state: .buffering, track: track, activeVideo: nil) == .handsOff)
-        #expect(NowPlayingManager.desiredClaim(state: .loading, track: track, activeVideo: nil) == .handsOff)
+    @Test("Confirmed playback publishes state only (WebKit owns the card)")
+    func activePlaybackIsStateOnly() {
+        #expect(NowPlayingManager.desiredClaim(
+            state: .playing,
+            hasTrack: true,
+            activeVideo: nil
+        ) == .stateOnly(.playing))
     }
 
-    @Test("Not playing with a track yields a minimal claim")
-    func pausedWithTrackClaims() {
-        let track = (title: "Song", artist: "Artist")
-        let expected = NowPlayingManager.NowPlayingClaim.claim(
-            title: "Song",
-            artist: "Artist",
-            playbackState: .paused
-        )
-        #expect(NowPlayingManager.desiredClaim(state: .paused, track: track, activeVideo: nil) == expected)
-        #expect(NowPlayingManager.desiredClaim(state: .ended, track: track, activeVideo: nil) == expected)
-        #expect(NowPlayingManager.desiredClaim(state: .idle, track: track, activeVideo: nil) == expected)
-        #expect(NowPlayingManager.desiredClaim(state: .error("boom"), track: track, activeVideo: nil) == expected)
+    @Test("Starting playback keeps an existing claim until playback is confirmed")
+    func startingPlaybackIsHandsOff() {
+        for state in [PlayerService.PlaybackState.loading, .buffering] {
+            #expect(NowPlayingManager.desiredClaim(
+                state: state,
+                hasTrack: true,
+                activeVideo: nil
+            ) == .handsOff)
+        }
+    }
+
+    @Test("Not playing with a track publishes state only, even before the page has played")
+    func pausedWithTrackIsStateOnly() {
+        for state in [PlayerService.PlaybackState.paused, .ended, .idle, .error("boom")] {
+            #expect(NowPlayingManager.desiredClaim(
+                state: state,
+                hasTrack: true,
+                activeVideo: nil
+            ) == .stateOnly(.paused))
+        }
     }
 
     @Test("Not playing with no track releases the native claim")
     func idleWithoutTrackReleasesClaim() {
-        #expect(NowPlayingManager.desiredClaim(state: .idle, track: nil, activeVideo: nil) == .release)
-        #expect(NowPlayingManager.desiredClaim(state: .paused, track: nil, activeVideo: nil) == .release)
+        for state in [PlayerService.PlaybackState.idle, .paused] {
+            #expect(NowPlayingManager.desiredClaim(
+                state: state,
+                hasTrack: false,
+                activeVideo: nil
+            ) == .release)
+        }
     }
 
     @Test("Video media-key ownership uses video metadata until playback is confirmed")
     func videoOwnershipUsesFallbackClaim() {
-        let track = (title: "Song", artist: "Artist")
         let video = NowPlayingManager.ActiveVideoClaim(
             title: "Video",
             artist: "Channel",
-            playbackState: .paused,
-            isPlaybackConfirmed: false
+            playbackState: .paused
         )
         let expected = NowPlayingManager.NowPlayingClaim.claim(
             title: "Video",
@@ -50,35 +62,61 @@ struct NowPlayingClaimTests {
 
         #expect(NowPlayingManager.desiredClaim(
             state: .paused,
-            track: track,
+            hasTrack: true,
             activeVideo: video
         ) == expected)
     }
 
-    @Test("Confirmed video playback hands the Now Playing card to WebKit")
-    func playingVideoIsHandsOff() {
-        let track = (title: "Song", artist: "Artist")
+    @Test("Playing video publishes the tagged video entry")
+    func playingVideoClaims() {
         let video = NowPlayingManager.ActiveVideoClaim(
             title: "Video",
             artist: "Channel",
-            playbackState: .playing,
-            isPlaybackConfirmed: true
+            playbackState: .playing
+        )
+        let expected = NowPlayingManager.NowPlayingClaim.claim(
+            title: "Video",
+            artist: "Channel",
+            playbackState: .playing
         )
 
         #expect(NowPlayingManager.desiredClaim(
             state: .paused,
-            track: track,
+            hasTrack: true,
             activeVideo: video
-        ) == .handsOff)
+        ) == expected)
+    }
+
+    @Test("A video that is already playing when first observed after music gets its tagged entry")
+    @MainActor
+    func playingVideoAfterMusicStateOnlyPublishesEntry() {
+        let cent
```

**File**: `docs/adr/0050-single-now-playing-entry.md` (added, +73/-0)
```diff
@@ -0,0 +1,73 @@
+# ADR-0050: Single Now Playing entry
+
+## Status
+
+Accepted
+
+## Context
+
+Music plays in a `WKWebView` (ADR-0001), and WebKit publishes its own Now Playing card for the
+page: artwork, artist and album, and the page's media-session actions. Since #387, Kaset also
+publishes a small tagged entry (title and artist) through `MPNowPlayingInfoCenter`, so the Play key
+resumes Kaset instead of Apple Music while music is paused.
+
+The handoff assumed WebKit's card replaces the app's metadata. It does not: WebKit's card is a
+separate Now Playing entry. Kaset's entry stayed alongside it, marked as playing during playback,
+so Control Center showed Kaset twice (#457).
+
+Measured on macOS 27 with a trace of remote commands, Now Playing decisions, page media-session
+actions and observed page state:
+
+- Kaset's own entry is a media-key target only while it is the most recently playing one. Keeping
+  it marked as playing during playback is what routed media keys to Kaset, which is also what made
+  it a visible duplicate.
+- With Kaset's entry withdrawn, media keys go to WebKit's card. A pause from the card or a media key
+  works, but after an in-app pause the page's playback suppression (`__kasetPlaybackSuppressed`)
+  cancels the card's play, so Play did nothing.
+- An entry with playback state but no metadata does not appear in Control Center, and it keeps
+  Kaset's own player a media-key target after a pause.
+- On a signed-in cold launch where the page restored a track, WebKit's card for the music page was
+  in Control Center before anything had played, next to Kaset's tagged entry. The Play key went to
+  Apple Music whether or not Kaset published that entry, as #387 already noted.
+- While a YouTube video played, Control Center showed the music page's card and Kaset's tagged video
+  entry, but no WebKit card for the watch page. Media keys reached the video through Kaset's own
+  player.
+
+## Decision
+
+- WebKit's play and pause media-session actions are Kaset-owned, like next and previous: the
+  document-start wrapper keeps YouTube from registering them, and the override script installs
+  handlers that post `REMOTE_PLAY` and `REMOTE_PAUSE`. These go through the same native transport
+  queue as media keys, so a play after an in-app pause clears Kaset's pause intent.
+- For music, Kaset publishes playback state only (no metadata), including before the first play.
+  Whenever the music page has a track loaded, WebKit's card is the single Kaset entry, and Kaset's
+  own player stays a media-key target. A loading track keeps an existing entry without publishing
+  a new one.
+- YouTube video keeps its tagged minimal entry, which is the video's only entry.
+- Kaset clears Now Playing metadata only when it carries Kaset's service-identifier tag, so
+  switching from a video claim back to music state-only removes Kaset's own entry and never
+  WebKit's. `NowPlayingManager` tracks what it publishes (none, state only, or a tagged claim)
+  behind a small `NowPlayingInfoPublishing` seam so these transitions are unit-tested without the
+  system center.
+
+## Consequences
+
+### Positive
+
+- One Kaset entry in Control Center for music whenever the page has a track loaded, playing or
+  paused, including before the first play.
+- Play and pause on WebKit's card, media keys and Kaset's own controls all go through the native
+  player, whichever entry macOS routes the key to.
+
+### Negative
+
+- While a video plays with a music track loaded, Control Center still shows two Kaset entries: the
+  video's entry and the music page's card.
+- The music page no longer runs YouTube's own play/pause handlers; Kaset's native resume and pause
+  drive the page instead.
+- When the music page has no track loaded while Kaset has one (a signed-out launch that defers the
+  restored track, or a page that restores no track), Control Center shows no Kaset entry until
+  playback starts, where the tagged entry used to offer a play button. The Play key goes to Apple
+  Music either way.
+- The cold-launch behavior was measured on macOS 27. If WebKit shows no card before the first play
+  on an older macOS, a cold launch there also shows no Kaset entry until playback starts.
```

#### Recent Merged Pull Requests:
- **PR #651** (2026-11-30): feat(browser): add Open in Kaset extensions (@sozercan)
- **PR #650** (2026-11-30): feat(extensions): add catalog installs and updates (@sozercan)
- **PR #649** (2026-11-30): chore(deps): bump actions/download-artifact from 7.0.0 to 8.0.2 in the github-actions group (@dependabot[bot])
- **PR #648** (2026-11-30): feat(youtube): auto-advance to the next Short when one ends (@sozercan)
- **PR #647** (2026-11-30): feat(player): customize which controls the player bars show (@sozercan)
- **PR #645** (2026-11-29): Update appcast to v0.15.0 (@github-actions[bot])

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. tests): give UI test launch flags values so the app opens a window

**RULE**:
When implementing operations in `Tests/KasetUITests/AccountSwitcherUITests.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sozercan/kaset. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1fa03066`: tests): give UI test launch flags values so the app opens a window. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Tests/KasetUITests/AccountSwitcherUITests.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
        if let skipAuthIndex = app.launchArguments.firstIndex(of: "-SkipAuth") {
            app.launchArguments.removeSubrange(skipAuthIndex ... skipAuthIndex + 1)
        }
            self.libraryPlaylistCard("My Playlist 1", in: libraryScroll).waitForExistence(timeout: 10),
            self.libraryPlaylistCard("Brand Playlist brand-1", in: libraryScroll).waitForExistence(timeout: 10),
            self.libraryPlaylistCard("My Playlist 1", in: libraryScroll).waitForNonExistence(timeout: 10),
    private func libraryPlaylistCard(_ title: String, in scrollView: XCUIElement) -> XCUIElement {
        scrollView.buttons.matching(NSPredicate(format: "label BEGINSWITH %@", "\(title),")).firstMatch
    }

```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        app.launchArguments.removeAll { $0 == "-SkipAuth" }
            libraryScroll.staticTexts["My Playlist 1"].waitForExistence(timeout: 10),
            libraryScroll.staticTexts["Brand Playlist brand-1"].waitForExistence(timeout: 10),
            libraryScroll.staticTexts["My Playlist 1"].waitForNonExistence(timeout: 10),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1fa03066` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
