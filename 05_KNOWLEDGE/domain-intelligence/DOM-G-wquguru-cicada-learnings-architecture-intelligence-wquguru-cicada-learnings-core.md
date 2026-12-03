# Domain G — Architecture Intelligence: Architecture Intelligence: wquguru-cicada-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "wquguru-cicada-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T14:29:39.121Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-wquguru-cicada-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wquguru-cicada-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T14:29:39.121Z`  
> **Learning ID**: `LEARN-EVO-wquguru-cicada-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), E (Creative Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from wquguru-cicada-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/wquguru-cicada-learnings.md`  
> **Source**: github ([https://github.com/wquguru/cicada](https://github.com/wquguru/cicada))  
> **Source Version**: `c85cab90`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T14:29:24.999Z  
> **Learning ID**: `learn-github-wquguru-cicada`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): wquguru/cicada

> **Canonical Artifact**: `07_PROJECT_LEARNING/wquguru-cicada-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/wquguru/cicada](https://github.com/wquguru/cicada))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T14:29:24.993Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `wquguru/cicada`
- **Description**: 知了 Cicada · 任何会议和直播的实时字幕、同声传译、AI 会议纪要，Mac、Windows、Linux、Android 免费开源。Live subtitles, interpreting and meeting notes for any call or stream, on Mac, Windows, Linux and Android.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 4132 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Sources/Cicada/ListenEngine.swift`
```
import AppKit
import AVFoundation
import CoreMedia
import Network

struct Segment {
    let id: Int
    var text: String
    let sourceCode: String
    var translation: String?
    var voiceSamples: [Float]? = nil
    var start = 0.0, end = 0.0, clock = 0
    var cut = false
    var split = false
    var refining = false
}

@MainActor
final class ListenEngine {
    enum Role { case main, room }
    static let roomIDs = 1_000_000
    let role: Role
    private var sourceMode: SourceMode { role == .room ? .auto : settings.sourceMode }
    var onSubtitle: ((_ source: String, _ translation: String) -> Void)?
    var onStatus: ((String) -> Void)?
    var onStateChange: (() -> Void)?
    var onFinal: ((Segment, _ secondsAgo: Double) -> Void)?
    var onTranslated: ((_ segmentID: Int, _ translation: String) -> Void)?
    var onRefined: ((_ segmentID: Int, _ text: String) -> Void)?
    var onTiming: ((SentenceTiming) -> Void)?
    var onWords: (() -> Void)?
    private(set) var roomMicSilent = false

    let settings: AppSettings
    let router = AudioRouter()

    private(set) var isRunning = false
    private(set) var statusText = L("准备就绪")
    private(set) var activeLang: Lang?
    private var detection = LanguageDetection()
    var languageConfirmed: Bool { detection.confirmed }
    var detecting: Bool { detection.checking }
    private(set) var candidates: [Lang] = []
    private(set) var installedLocales: Set<String> = []
    private(set) var fetchingModel: (lang: Lang, progress: Progress)?
    private var fetchFailed: Set<String> = []
    var simulatedModels: Set<String>?
    var simulatedSystemLanguages: [String]?
    var simulatedFetchDelay: Double = 0
    var simulatedModelFailure: String?
    var simulatedOnline: Bool? { didSet { networkChanged() } }
    private(set) var modelProblem: ModelProblem?
    private var downloads: [String: (lang: Lang, since: Date)] = [:]
    var downloading: (lang: Lang, since: Date, background: Bool)? {
        if let lang = activeLang, recognizer == nil || cloudListening, let d = downloads[lang.locale] {
            return (d.lang, d.since, fetchingModel?.lang == lang)
        }
        guard let d = downloads.values.min(by: { $0.since < $1.since }) else { return nil }
        return (d.lang, d.since, fetchingModel?.lang == d.lang)
    }

    private struct CloudSession {
        var replaced: (lang: Lang?, confirmed: Bool)
        let awaiting: Lang?
        let via: (provider: AIProvider.Kind?, server: Bool)
        var lang: Lang?
        var failures = 0
    }
    private var cloud: CloudSession?
    var cloudListening: Bool { cloud != nil }
    private var serverFellBack = false
    var serverHears: Bool {
        Recognition.serverPreferred && !serverFellBack && translator?.ling.transcribes == true
    }
    private(set) var cloudBack: (name: String, at: Date)?
    var cloudService: String? {
        guard let ling = translator?.ling, ling.hearsAudio || ling.transcribes else { return nil }
        return ling.config().provider.name
    }
    var offersCloud: Bool {
        guard isRunning, !cloudListening, cloudService != nil else { return false }
        guard recognizer == nil || !recordable else { return false }
        if modelProblem != nil { return true }
        guard let d = downloading else { return false }
        return Date().timeIntervalSince(d.since) >= Self.cloudOfferAfter
    }
    static let cloudOfferAfter = 90.0
    private let pathMonitor = NWPathMonitor()
    private var realOnline = true
    private var online: Bool { simulatedOnline ?? realOnline }
    private var systemLanguages: [String] { simulatedSystemLanguages ?? Locale.preferredLanguages }
    private var firstHeardAt: Date?
    private var askShown = false

    private var audioTap: AudioSource?
    var roomDevice: (() -> OutputDevice?)?
    private var roomMuted = false
    private var startedAt = Date()
    private var recognizer: RecognitionStream?
    private var resultsTask: Task<Void, Never>?
    private var refiner: RecordRefiner?
    private var refinerGen = 0
    private var recordTask: Task<Void, Never>?
    private var generation: Int
    private var lastForeignCheck = Date.distantPast
    private var lastWordsAt = Date.distantPast
    private var unconfirmed: [(seg: Segment, at: Date, duration: Double)] = []
    private var recordable: Bool {
        sourceMode != .auto || detection.settledEnough
            || legacySingleLanguage || cloudListening
            || role == .room
    }
    private var legacySingleLanguage: Bool { Recognition.legacy && candidates.count < 2 }
    var mismatch: Bool { detection.mismatch }
    var blockedByModel: Bool { isRunning && modelProblem?.picked == true && recognizer == nil && modelProblem?.lang == activeLang }
    var hidesSource: Bool { mismatch && !recordable }
    var identifyingLanguage: Bool {
        isRunning && sourceMode == .auto && !recordable && firstHeardAt != nil
    }
    private static let holdUnknown = 180.0
    private func updateHold() {
        router.holdAudio(sourceMode == .auto && !languageConfirmed ? Self.holdUnknown : 10)
    }
    private var failureStreak = 0

    private var segments: [Segment] = []
    private var nextSegmentID: Int
    private var joinedAway: Set<Int> = []
    private var volatileText = ""
    private var volatileTranslation = ""
    private var lastVolatileSent = ""
    private var volatileInFlight = false
    private var volatileEpoch = 0
    private var tickTimer: Timer?
    private var ticks = 0
    private var volatileStartedAt = Date()
    private var volatileStartClock = 0.0
    private var volatileChangedAt = Date()
    private var cutting = false
    private var lastCut = ""
    private var lastCutThrough = 0.0
    private var cutAsked = false
    private var volatileSentence: (head: String, end: Double)?
    private var sentenceCutHead: String?
    private var seenBoundaries: [(at: Int, kind: HeardText.Boundary, end: Double)] = []
    private var pendingSplit: (near: Int, kind: HeardText.Boundary)?
    private var cutAskedAt = Date.distantPast
    private var carry: (text: String, start: Double)?
    private var shownDraft: String {
        guard let carry else { return volatileText }
        return [carry.text, volatileText].filter { !$0.isEmpty }.joined(separator: joiner(for: activeLang?.code ?? ""))
    }
    private var finalTiming: [Int: (at: Date, recognize: Double?)] = [:]

    init(settings: AppSettings, role: Role = .main) {
        self.settings = settings
        self.role = role
        generation = role == .room ? Self.roomIDs : 0
        nextSegmentID = role == .room ? Self.roomIDs : 0
        pathMonitor.pathUpdateHandler = { [weak self] path in
            let up = path.status == .satisfied
            DispatchQueue.main.async {
                MainActor.assumeIsolated {
                    guard let self, self.realOnline != up else { return }
                    self.realOnline = up
                    self.networkChanged()
                }
            }
        }
        pathMonitor.start(queue: DispatchQueue(label: "cicada.network"))
    }

    var resolvedTarget: String { settings.resolvedTarget(source: activeLang?.code) }

    func languageSummary() -> String {
        let target = targetName(resolvedTarget)
        if cloudListening, let service = cloudService {
            return "\(activeLang?.name ?? "…") → \(target) · \(service)"
        }
        switch sourceMode {
        case .fixed(let lang):
            return "\(lang.name) → \(target)"
        case .auto:
            guard let lang = activeLang else { return L("自动识别 → \(target)") }
            if detecting || !languageConfirmed { return L("\(lang.name)（识别中…）→ \(target)") }
            return "\(lang.name) → \(target)"
        }
    }

    private func setStatus(_ text: String) {
        statusText = text
        onStatus?(text)
        onStateChange?()
    }

    // MARK: Models

    func shareModels(from main: ListenEngine) {
        installedLocales = main.installedLocales
        candidates = main.candidates
    }

    func refreshInstalledLocales() async {
        installedLocales = await Recognition.installedLocales()
        if let simulatedModels { installedLocales.formIntersection(simulatedModels) }
        candidates = sourceLanguages.filter { installedLocales.contains($0.locale) }
        debugLog("installed speech models: \(installedLocales.sorted()) candidates=\(candidates.map(\.locale))")
        if cloudListening { cloudModelArrived() }
        onStateChange?()
        fetchSecondModel()
    }

    private func fetchSecondModel(besides starting: Lang? = nil) {
        guard !Recognition.cloudOnly, sourceMode == .auto, fetchingModel == nil, candidates.count < 2 else { return }
        let last = UserDefaults.standard.string(forKey: "lastDetected")
        let busy = starting ?? (isRunning ? activeLang : nil)
        guard let lang = likelySourceLanguages(last: last, systemLanguages: systemLanguages).first(where: {
            !installedLocales.contains($0.locale) && !fetchFailed.contains($0.locale) && $0 != busy
        }) else { return }
        fetchingModel = (lang, Progress())
        downloads[lang.locale] = (lang, Date())
        Task { [weak self] in
            var ok = false
            do {
                if await Recognition.status(lang.locale) == .unsupported {
                    debugLog("model fetch: \(lang.locale) unsupported")
                } else {
                    try await Recognition.install(lang.locale) { progress in
                        self?.fetchingModel = (lang, progress)
                        self?.onStateChange?()
                        debugLog("model fetch: downloading \(lang.locale)")
                    }
                    if let delay = self?.simulatedFetchDelay, delay > 0 { try await Task.sleep(for: .seconds(delay)) }
                    if let fail = self?.simulatedModelFailure { throw ModelProblem.simulated(fail) }
                    ok = t
```

### Core Architecture Module: `Sources/Cicada/SpeakEngine.swift`
```
import AppKit
import AVFoundation
import Carbon.HIToolbox
import CoreAudio
import Speech

// MARK: - Output devices

struct OutputDevice: Identifiable, Hashable {
    let id: AudioObjectID
    let uid: String
    let name: String
    var isVirtualMic: Bool {
        let n = name.lowercased()
        return n.contains("blackhole") || n.contains("livesubs") || n.contains("cicada") || n.contains("loopback")
    }
}

enum AudioDevices {
    static func string(_ device: AudioObjectID, _ selector: AudioObjectPropertySelector) -> String? {
        var value: CFString = "" as CFString
        var size = UInt32(MemoryLayout<CFString>.size)
        var addr = AudioObjectPropertyAddress(mSelector: selector, mScope: kAudioObjectPropertyScopeGlobal,
                                              mElement: kAudioObjectPropertyElementMain)
        let status = withUnsafeMutablePointer(to: &value) { AudioObjectGetPropertyData(device, &addr, 0, nil, &size, $0) }
        return status == noErr ? value as String : nil
    }

    static func outputs() -> [OutputDevice] { devices(scope: kAudioObjectPropertyScopeOutput) }

    static func devices(scope: AudioObjectPropertyScope) -> [OutputDevice] {
        var addr = AudioObjectPropertyAddress(mSelector: kAudioHardwarePropertyDevices,
                                              mScope: kAudioObjectPropertyScopeGlobal,
                                              mElement: kAudioObjectPropertyElementMain)
        var size: UInt32 = 0
        guard AudioObjectGetPropertyDataSize(AudioObjectID(kAudioObjectSystemObject), &addr, 0, nil, &size) == noErr else { return [] }
        var ids = [AudioObjectID](repeating: 0, count: Int(size) / MemoryLayout<AudioObjectID>.size)
        guard AudioObjectGetPropertyData(AudioObjectID(kAudioObjectSystemObject), &addr, 0, nil, &size, &ids) == noErr else { return [] }
        return ids.compactMap { id in
            var streams = AudioObjectPropertyAddress(mSelector: kAudioDevicePropertyStreams,
                                                     mScope: scope,
                                                     mElement: kAudioObjectPropertyElementMain)
            var s: UInt32 = 0
            guard AudioObjectGetPropertyDataSize(id, &streams, 0, nil, &s) == noErr, s > 0,
                  let uid = string(id, kAudioDevicePropertyDeviceUID),
                  let name = string(id, kAudioObjectPropertyName),
                  !uid.hasPrefix("com.wquguru.cicada") else { return nil }
            return OutputDevice(id: id, uid: uid, name: name)
        }
    }

    static var virtualMic: OutputDevice? { outputs().first(where: \.isVirtualMic) }

    static func name(_ device: AudioObjectID) -> String? { string(device, kAudioObjectPropertyName) }

    static var defaultOutput: OutputDevice? {
        var id = AudioObjectID(0)
        var size = UInt32(MemoryLayout<AudioObjectID>.size)
        var addr = AudioObjectPropertyAddress(mSelector: kAudioHardwarePropertyDefaultOutputDevice,
                                              mScope: kAudioObjectPropertyScopeGlobal, mElement: kAudioObjectPropertyElementMain)
        guard AudioObjectGetPropertyData(AudioObjectID(kAudioObjectSystemObject), &addr, 0, nil, &size, &id) == noErr else { return nil }
        return outputs().first { $0.id == id }
    }
}

// MARK: - Speak engine

@MainActor
final class SpeakEngine {
    enum Phase { case idle, listening, translating, speaking }

    var onLive: ((_ phase: Phase, _ source: String, _ translation: String) -> Void)?
    var onUtterance: ((_ source: String, _ translation: String, _ from: String, _ to: String, _ secondsAgo: Double) -> Void)?
    var onStatus: ((String) -> Void)?
    var onNotice: ((String) -> Void)?
    var translate: ((_ text: String, _ from: String, _ to: String, _ trace: TranslateTrace) async -> String?)?
    var interpret: ((_ wav: Data, _ from: String, _ to: String, _ trace: TranslateTrace) async -> (original: String, translation: String)?)?
    var onTiming: ((SentenceTiming) -> Void)?
    var onLatency: ((Double) -> Void)?
    var probe: SpeakProbe?
    private var releasedAt: Date?
    private(set) var firstAudioAt: Date?
    private(set) var lastVoice = ""
    var inputDevice: (() -> OutputDevice?)?
    var roomLanguage: (() -> String?)?

    let settings: AppSettings
    private(set) var phase: Phase = .idle {
        didSet {
            if phase == .idle { unitIdle() }
            if handsFree, phase == .idle || phase == .speaking, !segments.isEmpty {
                DispatchQueue.main.async { [weak self] in MainActor.assumeIsolated { self?.nextSegment() } }
            }
        }
    }

    private var mic = AVAudioEngine()
    private let voiceMic: VoiceMic
    var echoCancel = true
    private var echoInput: AudioObjectID? {
        guard micTaken?() != true, let d = inputDevice?(), !d.isVirtualMic else { return nil }
        return d.id
    }
    private let micQueue = DispatchQueue(label: "com.wquguru.cicada.mic", qos: .userInitiated)
    private let converter = PCMConverter()
    private var analyzerFormat: AVAudioFormat?
    private var analyzerLocale = ""
    private nonisolated(unsafe) var feeding = false
    private var finals: [String] = []
    private var volatile = ""
    private var pressStarted = Date()
    private var pressPlain = false
    var micTaken: (() -> Bool)?
    var playedShare: ((Date, Date) -> Double)?
    static let echoShare = 0.5
    private nonisolated(unsafe) var micRecorder: AVAudioFile?
    private nonisolated(unsafe) var micRecordURL: URL?
    private nonisolated(unsafe) var pressSamples: [Int16] = []
    private nonisolated(unsafe) var pressConverter = PCMConverter()
    private nonisolated static let pressFormat = AVAudioFormat(commonFormat: .pcmFormatInt16, sampleRate: 16_000, channels: 1, interleaved: false)!
    private nonisolated static let pressLimit = 16_000 * 60

    private let synth = AVSpeechSynthesizer()
    private var out = AVAudioEngine()
    private var player = AVAudioPlayerNode()
    private var outObserver: NSObjectProtocol?
    private var outFormat: AVAudioFormat?
    private var outDevice: OutputDevice?
    private var outDeviceUID: String?
    private(set) var lastDevice: OutputDevice?
    var debugOutputURL: URL?

    init(settings: AppSettings, voiceMic: VoiceMic) {
        self.settings = settings
        self.voiceMic = voiceMic
        wireOutput()
    }

    // MARK: Hands-free

    var handsFree = false {
        didSet { if handsFree != oldValue { refreshHandsFree() } }
    }
    static let handsFreeVoiced = 0.8
    private var pressHandsFree = false
    var meetingSaid: ((_ text: String, _ from: Date, _ to: Date) async -> Bool)?
    private var handsFreeInput: AudioObjectID?
    private var handsFreeTimer: Timer?
    private var segments: [(buffers: [AVAudioPCMBuffer], start: Date, end: Date)] = []
    private nonisolated(unsafe) var detector = HandsFreeDetector()
    private nonisolated(unsafe) var recent: [AVAudioPCMBuffer] = []
    private nonisolated(unsafe) var recentSeconds = 0.0
    private nonisolated(unsafe) var segment: [AVAudioPCMBuffer]?
    private nonisolated(unsafe) var segmentStart = Date()
    private nonisolated(unsafe) var dump: FileHandle?
    func setHandsFreeDump(_ path: String?) {
        micQueue.sync {
            try? dump?.close()
            dump = nil
            guard let path else { return }
            FileManager.default.createFile(atPath: path, contents: nil)
            dump = FileHandle(forWritingAtPath: path)
        }
    }
    private nonisolated static let lookback = 0.8

    func refreshHandsFree() {
        let want = handsFree && settings.speakEnabled && echoCancel && analyzerFormat != nil ? echoInput : nil
        if let d = handsFreeInput, want != d || !voiceMic.serves("handsfree", input: d) { stopHandsFree() }
        if handsFree, handsFreeTimer == nil {
            handsFreeTimer = Timer.scheduledTimer(withTimeInterval: 2, repeats: true) { [weak self] _ in
                MainActor.assumeIsolated { self?.refreshHandsFree() }
            }
        } else if !handsFree {
            handsFreeTimer?.invalidate()
            handsFreeTimer = nil
        }
        guard let d = want, handsFreeInput == nil else { return }
        handsFreeInput = d
        voiceMic.advancedDucking = true
        voiceMic.prepare(input: d) { [weak self] ok in
            DispatchQueue.main.async {
                MainActor.assumeIsolated {
                    guard let self else { return }
                    guard self.handsFreeInput == d else {
                        if self.phase == .idle { self.unitIdle() }
                        return
                    }
                    let queue = self.micQueue
                    let attached = ok && self.voiceMic.attach("handsfree", input: d) { [weak self] buf in
                        queue.async { self?.hear(buf) }
                    }
                    if !attached { self.handsFreeInput = nil }
                    debugLog("hands-free: \(attached ? "listening" : "mic not ready, trying again")")
                }
            }
        }
    }

    private func stopHandsFree() {
        guard handsFreeInput != nil else { return }
        handsFreeInput = nil
        voiceMic.detach("handsfree")
        micQueue.sync { detector.reset(); segment = nil; recent = []; recentSeconds = 0 }
        voiceMic.advancedDucking = false
        if phase == .idle { unitIdle() }
        debugLog("hands-free: stopped")
    }

    private nonisolated func hear(_ buf: AVAudioPCMBuffer) {
        let n = Int(buf.frameLength)
        guard n > 0, let d = buf.floatChannelData?[0] else { return }
        let seconds = Double(n) / buf.format.sampleRate
        dump?.write(Data(bytes: d, count: n * 4))
        if feeding {
            segment = nil
            detector.reset()
            return
        }
        recent.append(buf)
        recentSeconds += seconds
        while recentSeconds - Double(rece
```

### Core Architecture Module: `android/core/src/main/kotlin/cicada/AICheck.kt`
```
package cicada

import cicada.Strings.L
import cicada.Strings.LF

data class AICheck(
    val steps: List<Step> = StepID.values().map { Step(it, State.Untested) },
    val at: Long? = null,
    val passive: Boolean = false,
    val proxy: ProxyHint? = null,
    val balance: Double? = null,
    val translate: Speed? = null,
    val notes: Notes? = null,
) {
    sealed class Notes {
        object Running : Notes() { override fun toString() = "running" }
        data class Ok(val seconds: Double) : Notes() {
            override fun toString() = "ok(${String.format(java.util.Locale.US, "%.1f", seconds)}s)"
        }
        data class Fail(val why: Reason, val code: Int? = null) : Notes() {
            override fun toString() = "fail(${lower(why.name)}${code?.let { " $it" } ?: ""})"
        }
        val ok get() = this is Ok
        val reason get() = (this as? Fail)?.why
    }

    data class Speed(val seconds: Double, val thinks: Boolean) {
        val slow get() = thinks || seconds >= SLOW_AFTER
        companion object { const val SLOW_AFTER = 3.0 }
    }

    enum class StepID { Reach, Key, Text, Hear }

    enum class Reason { Unreachable, BadAddress, InvalidKey, MgmtKey, NoCredit, NoModel, NoJSON, Deaf, Busy, ServerError }

    sealed class State {
        object Running : State()
        data class Ok(val seconds: Double? = null) : State()
        object Busy : State()
        data class Fail(val reason: Reason, val code: Int? = null) : State()
        object Skipped : State()
        object Untested : State()
    }

    data class Step(val id: StepID, val state: State)

    enum class ProxyHint { SystemOn, None }

    data class Failure(val step: StepID, val reason: Reason, val code: Int?)

    operator fun get(id: StepID): State = steps.firstOrNull { it.id == id }?.state ?: State.Untested

    fun with(id: StepID, state: State) = copy(steps = steps.map { if (it.id == id) Step(id, state) else it })

    val failure: Failure? get() {
        for (s in steps) { val st = s.state; if (st is State.Fail) return Failure(s.id, st.reason, st.code) }
        return null
    }

    val running get() = steps.any { it.state == State.Running } || notes == Notes.Running
    val notesFailed get() = notes?.reason.let { it != null && it != Reason.Busy }
    val busy get() = steps.any { it.state == State.Busy }
    val passed get() = at != null && failure == null && !running
    val lowBalance get() = (balance ?: Double.POSITIVE_INFINITY) < LOW_BALANCE
    val slow get() = textFailure == null && translate?.slow == true
    val textFailure get() = failure?.takeIf { it.step != StepID.Hear }

    val needsUser: Boolean get() {
        val f = failure ?: return lowBalance
        return f.reason != Reason.Busy && f.reason != Reason.ServerError
    }

    fun fail(step: StepID, reason: Reason, code: Int? = null, reached: Boolean = true): AICheck {
        val proves = proves(step)
        var after = false
        val next = steps.map { s ->
            when {
                s.id == step -> { after = true; Step(s.id, State.Fail(reason, code)) }
                after -> Step(s.id, State.Skipped)
                reached && s.id in proves && !isOk(s.state) -> Step(s.id, State.Ok())
                s.id !in proves && s.state == State.Skipped -> Step(s.id, State.Untested)
                s.state == State.Running -> Step(s.id, State.Untested)
                else -> s
            }
        }
        return copy(steps = next, proxy = if (reason == Reason.Unreachable) proxy else null)
    }

    fun pass(step: StepID, seconds: Double?): AICheck {
        val proves = proves(step)
        val next = steps.map { s ->
            when {
                s.id == step -> Step(s.id, State.Ok(seconds))
                s.id in proves -> if (isOk(s.state)) s else Step(s.id, State.Ok())
                s.state == State.Skipped -> Step(s.id, State.Untested)
                else -> s
            }
        }
        return copy(steps = next, proxy = null)
    }

    // MARK: Words

    fun message(service: String, host: String, model: String, hearModel: String): String? {
        val f = failure ?: return if (busy) LF("%@ 现在很忙，key 没问题。开会时会自动重试。", service) else null
        return when (f.reason) {
            Reason.Unreachable -> LF("这台手机访问不到 %@。", host)
            Reason.BadAddress -> L("地址要用 https；这台手机和局域网里的服务可以用 http。")
            Reason.InvalidKey -> LF("%@ 说这个 key 无效，可能没复制全，或已删除。", service)
            Reason.MgmtKey -> L("这是 ZenMux 的管理 key，不能用来调用模型。请粘贴 sk-payg 开头的 key。")
            Reason.NoCredit -> LF("%@ 账户余额不足。", service)
            Reason.NoModel -> LF("%@ 上找不到 %@ 这个模型。", service, model)
            Reason.NoJSON -> L("这个服务不支持 JSON，纪要写不了；翻译照常。")
            Reason.Deaf -> LF("%@ 听不了声音。", hearModel)
            Reason.Busy -> LF("%@ 现在很忙，key 没问题。开会时会自动重试。", service)
            Reason.ServerError -> LF("%@ 暂时出错（HTTP %lld），稍后再试。", service, f.code ?: 0)
        }
    }

    fun blocking(service: String, textModel: String, hearModel: String): Pair<String, String>? {
        val f = failure ?: return null
        val stops = L("修好之前听不了")
        val notesStop = L("字幕照常，纪要先停下")
        return when (f.reason) {
            Reason.InvalidKey, Reason.MgmtKey -> LF("%@ 的 key 用不了", service) to stops
            Reason.NoCredit -> LF("%@ 账户余额不足。", service) to stops
            Reason.NoModel -> LF("%@ 上找不到 %@ 这个模型。", service, textModel.substringAfterLast('/')) to notesStop
            Reason.Deaf -> LF("%@ 听不了声音。", hearModel.substringAfterLast('/')) to stops
            Reason.BadAddress -> L("AI 服务的设置要改一下") to stops
            Reason.NoJSON -> L("AI 服务的设置要改一下") to notesStop
            Reason.Unreachable, Reason.Busy, Reason.ServerError -> null
        }
    }

    fun slowLine(googleOff: Boolean = false): String? {
        val t = translate?.takeIf { slow } ?: return null
        val secs = String.format(Strings.locale, "%.1f", t.seconds)
        if (googleOff) return if (t.thinks) LF("这个模型先思考再回答，翻一句要 %@ 秒，超过 6 秒这句就不等它了。在服务端关掉思考，或换一个不思考的模型。", secs)
            else LF("翻一句要 %@ 秒，超过 6 秒这句就不等它了。换一个更小的模型会快一些。", secs)
        return if (t.thinks) LF("这个模型先思考再回答，翻一句要 %@ 秒，超过 6 秒会改用 Google。在服务端关掉思考，或换一个不思考的模型。", secs)
        else LF("翻一句要 %@ 秒，超过 6 秒会改用 Google。换一个更小的模型会快一些。", secs)
    }

    fun notesLine(host: String, model: String, sharedKey: Boolean): String? {
        val n = notes as? Notes.Fail ?: return null
        return when (n.why) {
            Reason.InvalidKey, Reason.MgmtKey ->
                if (sharedKey) LF("%@ 不认上面的 key，给它单独填一个。", host) else LF("%@ 说这个 key 无效，可能没复制全，或已删除。", host)
            Reason.Unreachable -> LF("这台手机访问不到 %@。", host)
            Reason.BadAddress -> L("地址要用 https；这台手机和局域网里的服务可以用 http。")
            Reason.NoCredit -> LF("%@ 账户余额不足。", host)
            Reason.NoModel -> LF("%@ 上找不到 %@ 这个模型。", host, model)
            Reason.NoJSON -> L("这个模型没按要求返回 JSON，写不了纪要。换一个通用模型。")
            Reason.Deaf, Reason.Busy -> null
            Reason.ServerError -> LF("%@ 暂时出错（HTTP %lld），稍后再试。", host, n.code ?: 0)
        }
    }

    fun proxyLine(service: String, host: String): String? {
        if (failure?.reason != Reason.Unreachable) return null
        return when (proxy ?: return null) {
            ProxyHint.SystemOn -> LF("开了代理也连不上：换一个节点，或检查代理软件是否放过 %@。", host)
            ProxyHint.None -> LF("这台手机没开代理。在国内通常要开代理才能用 %@。", service)
        }
    }

    fun balanceLine(service: String): String? {
        val b = balance ?: return null
        if (!lowBalance) return null
        return LF("%@ 余额快用完了（还剩 $%@）", service, String.format(java.util.Locale.US, "%.2f", maxOf(0.0, b)))
    }

    val summary: String get() {
        val parts = steps.joinToString(" ") { s ->
            val v = when (val st = s.state) {
                State.Running -> "running"
                is State.Ok -> st.seconds?.let { "ok(${String.format(java.util.Locale.US, "%.1f", it)}s)" } ?: "ok"
                State.Busy -> "busy"
                is State.Fail -> "fail(${lower(st.reason.name)}${st.code?.let { " $it" } ?: ""})"
                State.Skipped -> "skipped"
                State.Untested -> "untested"
            }
            "${lower(s.id.name)}=$v"
        }
        return parts + (proxy?.let { " proxy=${lower(it.name)}" } ?: "") +
            (balance?.let { " balance=${String.format(java.util.Locale.US, "%.2f", it)}" } ?: "") + (if (passive) " passive" else "") +
            (translate?.let { " translate=${String.format(java.util.Locale.US, "%.1f", it.seconds)}s${if (it.thinks) " thinks" else ""}" } ?: "") +
            (notes?.let { " notes=$it" } ?: "")
    }

    companion object {
        const val LOW_BALANCE = 0.5

        fun isOk(s: State) = s is State.Ok

        fun proves(step: StepID): Set<StepID> = when (step) {
            StepID.Reach -> setOf(StepID.Reach)
            StepID.Key -> setOf(StepID.Reach, StepID.Key)
            StepID.Text -> setOf(StepID.Reach, StepID.Key, StepID.Text)
            StepID.Hear -> setOf(StepID.Reach, StepID.Key, StepID.Hear)
        }

        fun lower(name: String) = name.replaceFirstChar { it.lowercaseChar() }

        fun reasonNamed(name: String): Reason? = Reason.values().firstOrNull { lower(it.name).equals(name, ignoreCase = true) }

        fun title(id: StepID, host: String): String = when (id) {
            StepID.Reach -> LF("连上 %@", host)
            StepID.Key -> L("key 可以用")
            StepID.Text -> L("纪要和翻译")
            StepID.Hear -> L("听对方")
        }

        fun classify(e: LingException, step: StepID): Failure? = when (e.kind) {
            LingException.Kind.Network, LingException.Kind.Timeout -> Failure(StepID.Reach, Reason.Unreachable, null)
            LingException.Kind.InvalidKey -> Failure(StepID.Key, Reason.InvalidKey, null)
            LingException.Kind.RateLimited -> Failure(step, Reason.Busy, null)
            LingException.Kind.Http -> when {
                e.status == 402 -> Failure(StepID.Key, Reason.NoCredit, 402)
                step == Step
```

### Core Architecture Module: `android/core/src/main/kotlin/cicada/Audio.kt`
```
package cicada

import java.io.ByteArrayOutputStream
import java.io.DataInputStream
import java.io.File
import java.io.InputStream
import java.nio.ByteBuffer
import java.nio.ByteOrder

interface AudioSource {
    var onSamples: ((ShortArray) -> Unit)?
    var onEnded: ((String?) -> Unit)?
    fun start()
    fun stop()
}

class SilentAudioSource : AudioSource {
    override var onSamples: ((ShortArray) -> Unit)? = null
    override var onEnded: ((String?) -> Unit)? = null
    override fun start() {}
    override fun stop() {}
}

class PcmAudioSource(private val load: () -> ShortArray, private val speed: Double = 1.0) : AudioSource {
    override var onSamples: ((ShortArray) -> Unit)? = null
    override var onEnded: ((String?) -> Unit)? = null
    @Volatile private var stopped = false

    constructor(file: File, speed: Double = 1.0) : this({ Wav.read(file.inputStream()) }, speed)

    override fun start() {
        stopped = false
        Thread({
            val pcm = try { load() } catch (e: Exception) {
                Log.d("file source: unreadable ${e.javaClass.simpleName}"); onEnded?.invoke("unreadable"); return@Thread
            }
            val chunk = Segmenter.RATE / 10
            val started = System.nanoTime()
            var i = 0
            while (i < pcm.size && !stopped) {
                onSamples?.invoke(pcm.copyOfRange(i, minOf(pcm.size, i + chunk)))
                if (speed > 0) {
                    val due = started + ((i + chunk).toDouble() / Segmenter.RATE / speed * 1e9).toLong()
                    val wait = (due - System.nanoTime()) / 1_000_000
                    if (wait > 0) Thread.sleep(wait)
                }
                i += chunk
            }
            onSamples?.invoke(ShortArray(Segmenter.RATE))
            onEnded?.invoke(null)
        }, "PcmAudioSource").apply { isDaemon = true }.start()
    }

    override fun stop() { stopped = true }
}

class Clip(val bytes: ByteArray, val type: String) {
    companion object { fun wav(pcm: ShortArray) = Clip(Wav.bytes(pcm), "audio/wav") }
}

object Wav {
    fun bytes(pcm: ShortArray, rate: Int = Segmenter.RATE): ByteArray {
        val b = ByteBuffer.allocate(44 + pcm.size * 2).order(ByteOrder.LITTLE_ENDIAN)
        b.put("RIFF".toByteArray()).putInt(36 + pcm.size * 2).put("WAVEfmt ".toByteArray()).putInt(16)
        b.putShort(1).putShort(1).putInt(rate).putInt(rate * 2).putShort(2).putShort(16)
        b.put("data".toByteArray()).putInt(pcm.size * 2)
        for (s in pcm) b.putShort(s)
        return b.array()
    }

    fun read(input: InputStream): ShortArray {
        val all = input.use { it.readBytes() }
        val b = ByteBuffer.wrap(all).order(ByteOrder.LITTLE_ENDIAN)
        fun tag(): String { val a = ByteArray(4); b.get(a); return String(a, Charsets.US_ASCII) }
        if (tag() != "RIFF") throw IllegalArgumentException("not a WAV")
        b.int
        if (tag() != "WAVE") throw IllegalArgumentException("not a WAV")
        var channels = 1; var rate = 16000; var bits = 16
        while (b.remaining() >= 8) {
            val id = tag(); val size = b.int
            when (id) {
                "fmt " -> {
                    val start = b.position()
                    val format = b.short.toInt() and 0xFFFF; channels = b.short.toInt(); rate = b.int
                    b.int; b.short; bits = b.short.toInt()
                    b.position(start + size)
                    if ((format != 1 && format != 0xFFFE) || bits != 16) throw IllegalArgumentException("only 16-bit PCM WAV")
                }
                "data" -> {
                    val frames = minOf(size, b.remaining()) / 2 / channels
                    val mono = DoubleArray(frames)
                    for (f in 0 until frames) {
                        var sum = 0.0
                        repeat(channels) { sum += b.short }
                        mono[f] = sum / channels
                    }
                    return resample(mono, rate)
                }
                else -> b.position(minOf(b.limit(), b.position() + size + (size and 1)))
            }
        }
        throw IllegalArgumentException("no data chunk")
    }

    fun resample(mono: DoubleArray, rate: Int): ShortArray {
        fun clamp(x: Double) = x.coerceIn(Short.MIN_VALUE.toDouble(), Short.MAX_VALUE.toDouble()).toInt().toShort()
        if (rate == Segmenter.RATE) return ShortArray(mono.size) { clamp(mono[it]) }
        val window = maxOf(1, rate / Segmenter.RATE)
        val count = (mono.size.toLong() * Segmenter.RATE / rate).toInt()
        return ShortArray(count) { i ->
            val start = (i.toLong() * rate / Segmenter.RATE).toInt()
            val stop = minOf(mono.size, start + window)
            var sum = 0.0
            for (j in start until stop) sum += mono[j]
            clamp(sum / maxOf(1, stop - start))
        }
    }

    fun rms(buf: ShortArray): Double {
        if (buf.isEmpty()) return 0.0
        var sum = 0.0
        for (s in buf) sum += s.toDouble() * s
        return Math.sqrt(sum / buf.size) / 32768
    }
}

```

### Core Architecture Module: `android/core/src/main/kotlin/cicada/Correction.kt`
```
package cicada

data class LineFix(
    var from: String,
    var to: String,
    var ask: Boolean? = null,
    var off: Boolean? = null,
    var user: Boolean? = null,
) {
    val applied: Boolean get() = ask != true && off != true

    fun toJson(): Map<String, Any?> = mapOf("from" to from, "to" to to, "ask" to ask, "off" to off, "user" to user)

    companion object {
        fun from(o: Map<String, Any?>) = LineFix(o["from"].str() ?: "", o["to"].str() ?: "", o["ask"].bool(), o["off"].bool(), o["user"].bool())
    }
}

object Correction {
    data class Edit(val from: String, val to: String, val confidence: Double)

    enum class Verdict { Apply, Ask, Drop }

    const val APPLY_AT = 0.6
    const val SPELLING_AT = 0.8
    const val ASK_AT = 0.8

    @Volatile var pinyinOf: (Char) -> String = { "" }

    private fun word(c: Char) = c.code < 128 && c.isLetterOrDigit()

    fun core(from: String, to: String): Pair<String, String> {
        val a = from; val b = to
        var i = 0
        while (i < minOf(a.length, b.length) && a[i] == b[i]) i++
        var j = 0
        while (j < minOf(a.length, b.length) - i && a[a.length - 1 - j] == b[b.length - 1 - j]) j++
        if ((i < a.length && word(a[i])) || (i < b.length && word(b[i]))) { while (i > 0 && word(a[i - 1])) i-- }
        if ((a.length - j - 1 >= 0 && word(a[a.length - j - 1])) || (b.length - j - 1 >= 0 && word(b[b.length - j - 1]))) {
            while (j > 0 && word(a[a.length - j])) j--
        }
        while (a.length - j - i < 2 || b.length - j - i < 2) {
            if (j > 0 && !word(a[a.length - j])) j-- else if (i > 0 && !word(a[i - 1])) i-- else break
        }
        return a.substring(i, maxOf(i, a.length - j)) to b.substring(i, maxOf(i, b.length - j))
    }

    fun label(f: LineFix): Pair<String, String> {
        val c = core(f.from, f.to)
        return if (c.first.isEmpty() || c.second.isEmpty()) f.from to f.to else c
    }

    fun decide(e: Edit, known: (String, String) -> Boolean, rejected: (String, String) -> Boolean): Verdict {
        val (cf, ct) = core(e.from, e.to)
        if (cf.isEmpty() || ct.isEmpty() || cf.lowercase() == ct.lowercase() || rejected(e.from, e.to) || rejected(cf, ct)) return Verdict.Drop
        if (known(e.from, e.to) || known(cf, ct)) return Verdict.Apply
        if (e.confidence < APPLY_AT) return Verdict.Drop
        val latinFrom = cf.any { it.code < 128 && it.isLetter() }; val latinTo = ct.any { it.code < 128 && it.isLetter() }
        if (!latinFrom && !latinTo && han(cf) && han(ct) && soundsAlike(cf, ct)) return Verdict.Apply
        if (latinFrom && latinTo && cf.all { it.code < 128 } && ct.all { it.code < 128 } && e.confidence >= SPELLING_AT &&
            distance(cf.lowercase(), ct.lowercase()) <= 2) return Verdict.Apply
        if (latinTo && e.confidence >= ASK_AT && nameShaped(ct)) return Verdict.Ask
        return Verdict.Drop
    }

    fun nameShaped(s: String): Boolean = s.any { it.code < 128 && (it.isUpperCase() || it.isDigit()) }

    fun translation(heard: String, word: String): Boolean =
        han(heard) && word.any { it.code < 128 && it.isLetter() } && word.all { it.code < 128 } && !nameShaped(word)

    fun pinyin(s: String): List<String> = s.map { pinyinOf(it).trim().lowercase() }

    private val initials = listOf("zh", "ch", "sh", "b", "p", "m", "f", "d", "t", "n", "l", "g", "k", "h", "j", "q",
                                  "x", "r", "z", "c", "s", "y", "w")

    private fun split(syllable: String): Pair<String, String> {
        for (i in initials) if (syllable.startsWith(i)) return i to syllable.substring(i.length)
        return "" to syllable
    }

    fun soundsAlike(a: String, b: String): Boolean {
        val x = pinyin(a); val y = pinyin(b)
        if (x.size != y.size || x.isEmpty() || x.any { it.isEmpty() } || y.any { it.isEmpty() }) return false
        var score = 0.0
        for ((p, q) in x.zip(y)) {
            if (p == q) { score += 1; continue }
            val (i1, f1) = split(p); val (i2, f2) = split(q)
            if (i1 == i2 || f1 == f2 || f1.replace("ng", "n") == f2.replace("ng", "n")) score += 0.5
        }
        return score / x.size >= 0.75
    }

    fun han(s: String): Boolean = s.isNotEmpty() && s.codePoints().allMatch { Character.isIdeographic(it) }

    fun distance(a: String, b: String): Int {
        val row = IntArray(b.length + 1) { it }
        for ((i, ca) in a.withIndex()) {
            var prev = row[0]
            row[0] = i + 1
            for ((j, cb) in b.withIndex()) {
                val cur = row[j + 1]
                row[j + 1] = minOf(row[j + 1] + 1, row[j] + 1, prev + if (ca == cb) 0 else 1)
                prev = cur
            }
        }
        return row[b.length]
    }

    fun parse(reply: String, subtitle: String): Pair<String, List<Edit>>? {
        val open = reply.indexOf('{'); val close = reply.lastIndexOf('}')
        if (open < 0 || close <= open) return null
        val o = Json.parseObject(reply.substring(open, close + 1)) ?: return null
        val translation = o["translation"].str() ?: return null
        val edits = mutableListOf<Edit>()
        for (f in o["fixes"].arr()) {
            val m = f.obj() ?: continue
            val from = m["from"].str() ?: continue; val to = m["to"].str() ?: continue
            if (from.isEmpty() || from == to || !subtitle.contains(from)) continue
            edits.add(Edit(from, to, (m["confidence"] as? Number)?.toDouble() ?: 0.0))
        }
        return translation.trim() to edits
    }

    fun merge(old: List<LineFix>, new: List<LineFix>): List<LineFix> {
        val kept = old.filter { it.off == true || it.user == true }
        val fresh = new.filter { n ->
            val c = core(n.from, n.to).first
            kept.none { it.from == n.from || core(it.from, it.to).first == c }
        }
        return kept + fresh
    }

    data class UserEdit(val fix: LineFix, val heard: String, val swap: Boolean)

    fun userEdit(shown: String, edited: String, src: String, fixes: List<LineFix>): UserEdit? {
        val new = edited.trim()
        if (new.isEmpty() || new == shown) return null
        val a = shown.codePoints().toArray(); val b = new.codePoints().toArray()
        fun str(x: IntArray, from: Int, to: Int) = String(x, from, to - from)
        var p = 0
        while (p < minOf(a.size, b.size) && a[p] == b[p]) p++
        var q = 0
        while (q < minOf(a.size, b.size) - p && a[a.size - 1 - q] == b[b.size - 1 - q]) q++
        val swap = a.size - p - q > 0 && b.size - p - q > 0
        fun latin(c: Int) = c < 128 && Character.isLetterOrDigit(c)
        val tokens = mutableListOf<IntRange>()
        var k = 0
        while (k < a.size) {
            var e = k + 1
            if (latin(a[k])) while (e < a.size && latin(a[e])) e++
            tokens.add(k until e)
            k = e
        }
        var start = p; var end = a.size - q
        tokens.firstOrNull { start in it }?.let { start = it.first }
        if (end > start) tokens.firstOrNull { end - 1 in it }?.let { end = it.last + 1 }
        fun span() = str(a, start, end)
        fun count(x: String): Int {
            if (x.isEmpty()) return 0
            var n = 0; var at = shown.indexOf(x)
            while (at >= 0) { n++; at = shown.indexOf(x, at + x.length) }
            return n
        }
        fun replacement() = str(b, start, b.size - (a.size - end))
        while (span().codePoints().noneMatch { Character.isLetterOrDigit(it) } || count(span()) != 1 || replacement().isEmpty()) {
            val before = tokens.lastOrNull { it.last + 1 <= start }
            val after = tokens.firstOrNull { it.first >= end }
            if (before != null) start = before.first else if (after != null) end = after.last + 1 else break
        }
        val from = span()
        val to = replacement()
        if (from.isEmpty() || from == to) return null
        var heard = from
        if (!src.contains(from)) fixes.firstOrNull { it.applied && from.contains(it.to) }?.let { heard = core(it.from, it.to).first }
        return UserEdit(LineFix(from, to, user = true), heard, swap)
    }

    class Applied(val text: String, val marks: List<IntRange>)

    fun word(s: String, text: String): Int? {
        if (s.isEmpty()) return null
        var from = 0
        while (from < text.length) {
            val at = text.indexOf(s, from)
            if (at < 0) return null
            val end = at + s.length
            val before = at > 0 && word(text[at - 1])
            val after = end < text.length && word(text[end])
            if (!(word(s.first()) && before) && !(word(s.last()) && after)) return at
            from = at + 1
        }
        return null
    }

    fun apply(fixes: List<LineFix>, src: String): Applied {
        var text = src
        val spans = mutableListOf<Pair<String, Int>>()
        val ordered = fixes.filter { it.user != true } + fixes.filter { it.user == true }
        for (f in ordered) {
            if (!f.applied || f.from.isEmpty()) continue
            val start = word(f.from, text) ?: text.indexOf(f.from)
            if (start < 0) continue
            val delta = f.to.length - f.from.length
            for (k in spans.indices) if (spans[k].second > start) spans[k] = spans[k].first to spans[k].second + delta
            text = text.substring(0, start) + f.to + text.substring(start + f.from.length)
            spans.add(f.to to start)
        }
        val marks = spans.filter { (w, o) -> o + w.length <= text.length && w.isNotEmpty() }
            .map { (w, o) -> o until o + w.length }.sortedBy { it.first }
        return Applied(text, marks)
    }
}

```

### Core Architecture Module: `android/core/src/main/kotlin/cicada/Ed25519.kt`
```
package cicada

import java.math.BigInteger
import java.security.MessageDigest

object Ed25519 {
    private val TWO = BigInteger.valueOf(2)
    private val P = BigInteger.ONE.shiftLeft(255).subtract(BigInteger.valueOf(19))
    private val Q = BigInteger.ONE.shiftLeft(252).add(BigInteger("27742317777372353535851937790883648493"))
    private val D = BigInteger.valueOf(-121665).multiply(inv(BigInteger.valueOf(121666))).mod(P)
    private val D2 = D.shiftLeft(1).mod(P)
    private val SQRT_M1 = TWO.modPow(P.subtract(BigInteger.ONE).shiftRight(2), P)
    private val G: Array<BigInteger> = run {
        val y = BigInteger.valueOf(4).multiply(inv(BigInteger.valueOf(5))).mod(P)
        val x = recoverX(y)
        arrayOf(x, y, BigInteger.ONE, x.multiply(y).mod(P))
    }

    private fun inv(x: BigInteger) = x.modPow(P.subtract(TWO), P)

    private fun recoverX(y: BigInteger): BigInteger {
        val yy = y.multiply(y)
        val x2 = yy.subtract(BigInteger.ONE).multiply(inv(D.multiply(yy).add(BigInteger.ONE))).mod(P)
        var x = x2.modPow(P.add(BigInteger.valueOf(3)).shiftRight(3), P)
        if (x.multiply(x).subtract(x2).mod(P).signum() != 0) x = x.multiply(SQRT_M1).mod(P)
        return if (x.testBit(0)) P.subtract(x) else x
    }

    private fun add(a: Array<BigInteger>, b: Array<BigInteger>): Array<BigInteger> {
        val pa = a[1].subtract(a[0]).multiply(b[1].subtract(b[0])).mod(P)
        val pb = a[1].add(a[0]).multiply(b[1].add(b[0])).mod(P)
        val c = a[3].multiply(D2).multiply(b[3]).mod(P)
        val d = a[2].shiftLeft(1).multiply(b[2]).mod(P)
        val e = pb.subtract(pa); val f = d.subtract(c); val g = d.add(c); val h = pb.add(pa)
        return arrayOf(e.multiply(f).mod(P), g.multiply(h).mod(P), f.multiply(g).mod(P), e.multiply(h).mod(P))
    }

    private fun mul(scalar: BigInteger, point: Array<BigInteger>): Array<BigInteger> {
        var q = arrayOf(BigInteger.ZERO, BigInteger.ONE, BigInteger.ONE, BigInteger.ZERO)
        var p = point
        for (i in 0 until scalar.bitLength()) {
            if (scalar.testBit(i)) q = add(q, p)
            p = add(p, p)
        }
        return q
    }

    private fun compress(pt: Array<BigInteger>): ByteArray {
        val z = inv(pt[2])
        val x = pt[0].multiply(z).mod(P)
        var y = pt[1].multiply(z).mod(P)
        if (x.testBit(0)) y = y.setBit(255)
        return little(y)
    }

    private fun little(n: BigInteger): ByteArray {
        val big = n.toByteArray()
        val out = ByteArray(32)
        for (i in 0 until minOf(32, big.size)) out[i] = big[big.size - 1 - i]
        return out
    }

    private fun number(b: ByteArray): BigInteger = BigInteger(1, b.reversedArray())

    private fun sha512(vararg parts: ByteArray): ByteArray {
        val md = MessageDigest.getInstance("SHA-512")
        for (p in parts) md.update(p)
        return md.digest()
    }

    private fun expand(seed: ByteArray): Pair<BigInteger, ByteArray> {
        require(seed.size == 32) { "an Ed25519 seed is 32 bytes" }
        val h = sha512(seed)
        val a = number(h.copyOfRange(0, 32)).and(BigInteger.ONE.shiftLeft(254).subtract(BigInteger.valueOf(8))).setBit(254)
        return a to h.copyOfRange(32, 64)
    }

    fun publicKey(seed: ByteArray): ByteArray = compress(mul(expand(seed).first, G))

    fun sign(seed: ByteArray, message: ByteArray, publicKey: ByteArray = publicKey(seed)): ByteArray {
        val (a, prefix) = expand(seed)
        val r = number(sha512(prefix, message)).mod(Q)
        val rs = compress(mul(r, G))
        val h = number(sha512(rs, publicKey, message)).mod(Q)
        val s = r.add(h.multiply(a)).mod(Q)
        return rs + little(s)
    }
}

```

### Core Architecture Module: `android/core/src/main/kotlin/cicada/Export.kt`
```
package cicada

import java.io.ByteArrayOutputStream
import java.time.ZoneId
import java.time.format.DateTimeFormatter
import java.time.format.FormatStyle
import java.util.zip.ZipEntry
import java.util.zip.ZipOutputStream

object SpeakerLabels {
    const val SHOWN_AFTER = 5

    @Volatile var voices = true

    fun substantive(text: String): Boolean {
        val words = text.split(Regex("\\s+")).filter { w -> w.any { it.isLetter() } }
        if (words.size >= 3) return true
        return text.codePoints().filter { c ->
            Character.isIdeographic(c) || c in 0x3040..0x30FF || c in 0xAC00..0xD7A3
        }.count() >= 4
    }

    fun voiceNumbers(lines: List<TranscriptLine>): Map<Int, Int> {
        val count = HashMap<Int, Int>(); val reached = HashMap<Int, Int>()
        lines.forEachIndexed { i, l ->
            val v = l.voice
            if (l.speaker != "them" || v == null || !substantive(l.src)) return@forEachIndexed
            count[v] = (count[v] ?: 0) + 1
            if (count[v] == SHOWN_AFTER) reached[v] = i
        }
        val shown = reached.keys.sortedBy { reached[it] }
        if (shown.size < 2) return emptyMap()
        return shown.mapIndexed { i, v -> v to i + 1 }.toMap()
    }

    fun numbers(lines: List<TranscriptLine>): Map<String, Int> {
        if (!voices) return emptyMap()
        val number = voiceNumbers(lines)
        val out = HashMap<String, Int>()
        for (l in lines) if (l.speaker == "them") l.voice?.let { v -> number[v]?.let { out[l.id] = it } }
        return out
    }

    fun names(s: Session): Map<Int, String> {
        if (s.voiceNames == null && s.voiceGuesses == null) return emptyMap()
        val out = HashMap<Int, String>()
        for ((v, n) in voiceNumbers(s.lines)) {
            val mine = s.voiceNames?.get(v.toString())
            if (mine != null) { if (mine.isNotEmpty()) out[n] = mine }
            else s.voiceGuesses?.get(v.toString())?.let { out[n] = it.name }
        }
        return out
    }

    fun voiceOf(lines: List<TranscriptLine>, number: Int): Int? = voiceNumbers(lines).entries.firstOrNull { it.value == number }?.key

    fun label(number: Int, names: Map<Int, String>): String = names[number] ?: Strings.LF("说话人 %lld", number)

    fun named(notes: MeetingNotes, names: Map<Int, String>): MeetingNotes {
        val n = MeetingNotes.from(notes.toJson())
        if (names.isEmpty()) return n
        fun swap(text: String): String {
            if (!text.contains("说话人") && !text.contains("Speaker")) return text
            var out = text
            for ((k, name) in names.entries.sortedByDescending { it.key })
                for (form in listOf("说话人 $k", "说话人$k", "Speaker $k")) out = out.replace(form, name)
            return out
        }
        n.summary = swap(n.summary)
        for (t in n.topics) { t.title = swap(t.title); t.summary = swap(t.summary); t.points = t.points.map(::swap).toMutableList() }
        for (i in n.conclusions + n.todos) { i.text = swap(i.text); i.owner = i.owner?.let(::swap) }
        return n
    }

    fun saysWho(s: Session, numbers: Map<String, Int>): Boolean = s.sourceFile == null || numbers.isNotEmpty()

    fun speakerName(l: TranscriptLine, numbers: Map<String, Int>, names: Map<Int, String>): String {
        if (l.speaker == "me") return Strings.L("你 · 同传")
        numbers[l.id]?.let { return label(it, names) }
        return if (numbers.isEmpty()) Strings.L("对方") else Strings.L("未识别")
    }
}

object TranscriptExport {
    fun header(s: Session): String {
        val mins = (s.durationSeconds / 60).toInt()
        val at = DateTimeFormatter.ofLocalizedDateTime(FormatStyle.MEDIUM, FormatStyle.SHORT)
            .withLocale(Strings.locale).withZone(ZoneId.systemDefault()).format(s.startedAt)
        return "$at · " + if (mins < 1) Strings.L("不到 1 分钟") else Strings.LF("%lld 分钟", mins)
    }

    fun notesMarkdown(n: MeetingNotes?): String {
        if (n == null || n.isEmpty) return ""
        val b = StringBuilder("## ${Strings.L("纪要")}\n\n${n.summary}\n\n")
        for (t in n.topics) {
            b.append("### ${Languages.clock(t.start)} ${t.title}\n\n")
            if (t.summary.isNotEmpty()) b.append("${t.summary}\n\n")
            for (p in t.points) b.append("- $p\n")
            t.fishbone?.let { f ->
                b.append("\n**${f.question}**\n\n")
                for (br in f.branches) b.append("- ${br.label}：${br.detail}\n")
            }
            b.append("\n")
        }
        if (n.conclusions.isNotEmpty()) b.append("### ${Strings.L("结论")}\n\n").append(n.conclusions.joinToString("") { "- ${it.text}\n" }).append("\n")
        if (n.todos.isNotEmpty()) b.append("### ${Strings.L("待办")}\n\n").append(n.todos.joinToString("") { "- [ ] ${it.withOwner}\n" }).append("\n")
        if (n.terms.isNotEmpty()) b.append("### ${Strings.L("人名和术语")}\n\n").append(n.terms.joinToString("") { "- **${it.name}** ${it.note}\n" }).append("\n")
        return b.toString()
    }

    fun markdown(s: Session): String {
        val b = StringBuilder("# ${SessionStore.displayTitle(s)}\n\n${header(s)}\n\n")
        val notes = notesMarkdown(s.notes)
        if (notes.isNotEmpty()) b.append(notes).append("## ${Strings.L("文字记录")}\n\n")
        val numbers = SpeakerLabels.numbers(s.lines); val names = SpeakerLabels.names(s)
        for (l in s.lines) {
            val who = if (SpeakerLabels.saysWho(s, numbers)) " ${SpeakerLabels.speakerName(l, numbers, names)}" else ""
            b.append("**[${Languages.clock(l.t)}]$who**  \n${l.shown}\n")
            l.dst?.takeIf { it != l.shown && it.isNotEmpty() }?.let { b.append("> $it\n") }
            b.append("\n")
        }
        return b.toString()
    }

    fun srt(s: Session): String {
        fun ts(t: Double): String {
            val ms = Math.round(maxOf(0.0, t) * 1000)
            return "%02d:%02d:%02d,%03d".format(ms / 3_600_000, (ms / 60_000) % 60, (ms / 1000) % 60, ms % 1000)
        }
        val b = StringBuilder()
        s.lines.forEachIndexed { i, l ->
            val next = if (i + 1 < s.lines.size) s.lines[i + 1].t else l.t + 4
            val end = maxOf(l.t + 1, minOf(next, l.t + 8))
            val tag = if (l.speaker == "me") "[${Strings.L("同传")}] " else ""
            b.append("${i + 1}\n${ts(l.t)} --> ${ts(end)}\n$tag${l.shown}\n")
            l.dst?.takeIf { it != l.shown && it.isNotEmpty() }?.let { b.append("$it\n") }
            b.append("\n")
        }
        return b.toString()
    }

    fun docx(s: Session): ByteArray {
        val body = StringBuilder()
        fun add(text: String, size: Double, bold: Boolean = false, color: String = "000000", after: Double = 4.0) {
            val esc = text.replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;")
            body.append("<w:p><w:pPr><w:spacing w:after=\"${(after * 20).toInt()}\"/></w:pPr><w:r><w:rPr>")
            if (bold) body.append("<w:b/>")
            body.append("<w:color w:val=\"$color\"/><w:sz w:val=\"${(size * 2).toInt()}\"/></w:rPr><w:t xml:space=\"preserve\">$esc</w:t></w:r></w:p>")
        }
        add(SessionStore.displayTitle(s), 20.0, bold = true, after = 6.0)
        add(header(s), 10.0, color = "555555", after = 14.0)
        val n = s.notes
        if (n != null && !n.isEmpty) {
            add(Strings.L("纪要"), 15.0, bold = true, after = 6.0)
            add(n.summary, 11.0, after = 10.0)
            for (t in n.topics) {
                add("${Languages.clock(t.start)}  ${t.title}", 12.0, bold = true, after = 3.0)
                if (t.summary.isNotEmpty()) add(t.summary, 11.0, color = "555555", after = 3.0)
                for (p in t.points) add("• $p", 11.0, after = 2.0)
                t.fishbone?.let { f ->
                    add(f.question, 11.0, bold = true, after = 2.0)
                    for (br in f.branches) add("  – ${br.label}：${br.detail}", 11.0, after = 2.0)
                }
                add("", 6.0, after = 4.0)
            }
            if (n.conclusions.isNotEmpty()) { add(Strings.L("结论"), 12.0, bold = true, after = 3.0); for (c in n.conclusions) add("• ${c.text}", 11.0, after = 2.0) }
            if (n.todos.isNotEmpty()) { add(Strings.L("待办"), 12.0, bold = true, after = 3.0); for (t in n.todos) add("☐ ${t.withOwner}", 11.0, after = 2.0) }
            add(Strings.L("文字记录"), 15.0, bold = true, after = 6.0)
        }
        val numbers = SpeakerLabels.numbers(s.lines); val names = SpeakerLabels.names(s)
        for (l in s.lines) {
            add("[${Languages.clock(l.t)}]" + if (SpeakerLabels.saysWho(s, numbers)) " ${SpeakerLabels.speakerName(l, numbers, names)}" else "", 9.0, bold = true, color = "555555", after = 2.0)
            add(l.shown, 11.0, after = 2.0)
            l.dst?.takeIf { it != l.shown && it.isNotEmpty() }?.let { add(it, 11.0, color = "4D4D4D", after = 10.0) }
        }
        val doc = "<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"yes\"?>" +
            "<w:document xmlns:w=\"http://schemas.openxmlformats.org/wordprocessingml/2006/main\"><w:body>$body" +
            "<w:sectPr><w:pgSz w:w=\"11906\" w:h=\"16838\"/><w:pgMar w:top=\"1440\" w:right=\"1440\" w:bottom=\"1440\" w:left=\"1440\"/></w:sectPr></w:body></w:document>"
        val types = "<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"yes\"?>" +
            "<Types xmlns=\"http://schemas.openxmlformats.org/package/2006/content-types\">" +
            "<Default Extension=\"rels\" ContentType=\"application/vnd.openxmlformats-package.relationships+xml\"/>" +
            "<Default Extension=\"xml\" ContentType=\"application/xml\"/>" +
            "<Override PartName=\"/word/document.xml\" ContentType=\"application/vnd.openxmlformats-officedocument.wordprocessingml.document.main+xml\"/></Types>"
        val rels = "<?xml version=\"1.0\" encoding=\"UTF-8\" standalone=\"yes\"?>" +
            "<Relationships xmlns=\"http://schemas.openxmlformats.org/package/2006/relationships\">" +
            "<Relationship Id=\"rId1\" Type=\"http://sche
```

### Core Architecture Module: `android/core/src/main/kotlin/cicada/FolderExport.kt`
```
package cicada

import java.io.File
import java.time.Instant
import java.time.ZoneId
import java.time.format.DateTimeFormatter
import java.util.Locale

object FolderExportFormat {
    fun name(s: Session): String {
        if (s.renamed ?: !s.title.startsWith("会议 ")) return s.title
        s.notes?.title?.takeIf { it.isNotEmpty() }?.let { return it }
        s.sourceFile?.let { f -> val dot = f.lastIndexOf('.'); return if (dot > 0) f.substring(0, dot) else f }
        return ""
    }

    private val banned = "/\\:*?\"<>|#^[]".codePoints().toArray().toSet()

    fun safeName(name: String): String {
        val spaced = StringBuilder()
        name.codePoints().forEach { cp -> if (cp in banned || cp < 0x20) spaced.append(' ') else spaced.appendCodePoint(cp) }
        var out = trim(spaced.split(Regex("[\\s\\p{Z}]+")).filter { it.isNotEmpty() }.joinToString(" "))
        if (out.toByteArray(Charsets.UTF_8).size > 120) {
            val cut = StringBuilder()
            var bytes = 0
            for (cp in out.codePoints().toArray()) {
                bytes += String(Character.toChars(cp)).toByteArray(Charsets.UTF_8).size
                if (bytes > 120) break
                cut.appendCodePoint(cp)
            }
            out = trim(cut.toString())
        }
        return out
    }

    private fun trim(s: String) = s.trim { it == ' ' || it == '.' }

    fun stem(s: Session, zone: ZoneId = ZoneId.systemDefault()): String {
        val date = format(s.startedAt, "yyyy-MM-dd HHmm", zone)
        val safe = safeName(name(s))
        return if (safe.isEmpty()) date else "$date $safe"
    }

    fun fileName(stem: String, taken: (String) -> Boolean): String {
        var n = 1
        while (true) {
            val name = if (n == 1) "$stem.md" else "$stem $n.md"
            if (!taken(name)) return name
            n++
        }
    }

    fun quote(s: String): String {
        val b = StringBuilder("\"")
        s.codePoints().forEach { cp ->
            when {
                cp == '\\'.code -> b.append("\\\\")
                cp == '"'.code -> b.append("\\\"")
                cp == '\n'.code -> b.append("\\n")
                cp == '\r'.code -> b.append("\\r")
                cp == '\t'.code -> b.append("\\t")
                cp < 0x20 -> b.append(String.format(Locale.ROOT, "\\u%04x", cp))
                else -> b.appendCodePoint(cp)
            }
        }
        return b.append('"').toString()
    }

    private fun byCodePoint(a: String, b: String): Int {
        val x = a.codePoints().toArray(); val y = b.codePoints().toArray()
        for (i in 0 until minOf(x.size, y.size)) if (x[i] != y[i]) return x[i].compareTo(y[i])
        return x.size.compareTo(y.size)
    }

    fun frontmatter(s: Session, zone: ZoneId = ZoneId.systemDefault()): String {
        val ended = s.endedAt ?: s.startedAt
        val languages = s.lines.map { it.srcLang }.distinct().sortedWith(::byCodePoint)
        val notes = s.notes?.let { if (it.isEmpty) "none" else if (it.final) "final" else "draft" } ?: "none"
        val minutes = maxOf(0L, (ended.toEpochMilli() - s.startedAt.toEpochMilli()) / 60_000)
        return "---\n" +
            "cicada: 1\n" +
            "id: ${quote(s.id)}\n" +
            "title: ${quote(name(s))}\n" +
            "started: ${quote(format(s.startedAt, "yyyy-MM-dd'T'HH:mm:ssxxx", zone))}\n" +
            "ended: ${quote(format(ended, "yyyy-MM-dd'T'HH:mm:ssxxx", zone))}\n" +
            "minutes: $minutes\n" +
            "languages: [${languages.joinToString(", ") { quote(it) }}]\n" +
            "source: ${quote(if (s.sourceFile == null) "meeting" else "file")}\n" +
            "notes: ${quote(notes)}\n" +
            "tags: [\"cicada\"]\n" +
            "---\n"
    }

    fun document(s: Session): String = frontmatter(s) + TranscriptExport.markdown(s)

    private fun format(at: Instant, pattern: String, zone: ZoneId) =
        DateTimeFormatter.ofPattern(pattern, Locale.ROOT).withZone(zone).format(at)
}

class FolderExportIndex(
    var folder: String = "",
    val files: MutableMap<String, String> = mutableMapOf(),
    val uris: MutableMap<String, String> = mutableMapOf(),
    val pending: MutableList<String> = mutableListOf(),
    var lastFile: String? = null,
    var lastAt: Instant? = null,
) {
    fun toJson(): Map<String, Any?> = mapOf(
        "folder" to folder, "files" to files.toSortedMap(), "uris" to uris.toSortedMap(), "pending" to pending.toList(),
        "lastFile" to lastFile, "lastAt" to lastAt?.let(Iso8601::write),
    )

    fun save(file: File) {
        try {
            val tmp = File(file.path + ".tmp")
            tmp.writeText(Json.write(toJson(), slashes = false))
            if (!tmp.renameTo(file)) { file.delete(); tmp.renameTo(file) }
        } catch (e: Exception) { Log.d("folder export: index not saved ${e.javaClass.simpleName}") }
    }

    companion object {
        fun from(o: Map<String, Any?>) = FolderExportIndex(
            folder = o["folder"].str() ?: "",
            files = strings(o["files"]), uris = strings(o["uris"]),
            pending = o["pending"].arr().mapNotNull { it.str() }.toMutableList(),
            lastFile = o["lastFile"].str(), lastAt = Iso8601.read(o["lastAt"].str()),
        )

        fun load(file: File): FolderExportIndex =
            try { if (file.isFile) Json.parseObject(file.readText())?.let(::from) else null } catch (_: Exception) { null } ?: FolderExportIndex()

        private fun strings(v: Any?): MutableMap<String, String> =
            v.obj()?.mapNotNull { (k, x) -> x.str()?.let { k to it } }?.toMap(mutableMapOf()) ?: mutableMapOf()
    }
}

```

### Core Architecture Module: `android/core/src/main/kotlin/cicada/Json.kt`
```
package cicada

import java.math.BigDecimal

object Json {
    class ParseException(message: String) : Exception(message)

    fun parse(text: String): Any? {
        val p = Parser(text)
        p.space()
        val v = p.value()
        p.space()
        if (p.i != text.length) throw ParseException("trailing text at ${p.i}")
        return v
    }

    fun parseObject(text: String): Map<String, Any?>? = try { parse(text) as? Map<String, Any?> } catch (_: ParseException) { null }

    private class Parser(val s: String) {
        var i = 0

        fun space() { while (i < s.length && s[i].isWhitespace()) i++ }

        fun value(): Any? {
            if (i >= s.length) throw ParseException("unexpected end")
            return when (val c = s[i]) {
                '{' -> obj()
                '[' -> arr()
                '"' -> str()
                't' -> word("true", true)
                'f' -> word("false", false)
                'n' -> word("null", null)
                else -> if (c == '-' || c.isDigit()) num() else throw ParseException("unexpected '$c' at $i")
            }
        }

        fun word(w: String, v: Any?): Any? {
            if (!s.startsWith(w, i)) throw ParseException("bad literal at $i")
            i += w.length
            return v
        }

        fun obj(): Map<String, Any?> {
            val m = LinkedHashMap<String, Any?>()
            i++; space()
            if (i < s.length && s[i] == '}') { i++; return m }
            while (true) {
                space()
                if (i >= s.length || s[i] != '"') throw ParseException("expected key at $i")
                val k = str()
                space()
                if (i >= s.length || s[i] != ':') throw ParseException("expected ':' at $i")
                i++; space()
                m[k] = value()
                space()
                if (i >= s.length) throw ParseException("unexpected end")
                if (s[i] == ',') { i++; continue }
                if (s[i] == '}') { i++; return m }
                throw ParseException("expected ',' or '}' at $i")
            }
        }

        fun arr(): List<Any?> {
            val a = ArrayList<Any?>()
            i++; space()
            if (i < s.length && s[i] == ']') { i++; return a }
            while (true) {
                space()
                a.add(value())
                space()
                if (i >= s.length) throw ParseException("unexpected end")
                if (s[i] == ',') { i++; continue }
                if (s[i] == ']') { i++; return a }
                throw ParseException("expected ',' or ']' at $i")
            }
        }

        fun str(): String {
            val b = StringBuilder()
            i++
            while (true) {
                if (i >= s.length) throw ParseException("unterminated string")
                val c = s[i++]
                when (c) {
                    '"' -> return b.toString()
                    '\\' -> {
                        if (i >= s.length) throw ParseException("bad escape")
                        when (val e = s[i++]) {
                            'n' -> b.append('\n'); 't' -> b.append('\t'); 'r' -> b.append('\r')
                            'b' -> b.append('\b'); 'f' -> b.append('\u000C')
                            'u' -> {
                                if (i + 4 > s.length) throw ParseException("bad \\u")
                                b.append(s.substring(i, i + 4).toInt(16).toChar()); i += 4
                            }
                            else -> b.append(e)
                        }
                    }
                    else -> b.append(c)
                }
            }
        }

        fun num(): Any {
            val start = i
            if (s[i] == '-') i++
            while (i < s.length && (s[i].isDigit() || s[i] in ".eE+-")) i++
            val t = s.substring(start, i)
            if (t.none { it == '.' || it == 'e' || it == 'E' }) t.toLongOrNull()?.let { return it }
            return t.toDoubleOrNull() ?: throw ParseException("bad number $t")
        }
    }

    fun write(value: Any?, pretty: Boolean = true, slashes: Boolean = true): String {
        val b = StringBuilder()
        emit(b, value, pretty, 0, slashes)
        return b.toString()
    }

    private fun emit(b: StringBuilder, v: Any?, pretty: Boolean, depth: Int, slashes: Boolean) {
        when (v) {
            null -> b.append("null")
            is String -> quote(b, v, slashes)
            is Boolean -> b.append(if (v) "true" else "false")
            is Int, is Long -> b.append(v.toString())
            is Double -> b.append(number(v))
            is Float -> b.append(number(v.toDouble()))
            is Map<*, *> -> {
                val entries = v.entries.filter { it.value != null }.sortedBy { it.key as String }
                if (entries.isEmpty()) { b.append(if (pretty) "{\n\n" + "  ".repeat(depth) + "}" else "{}"); return }
                b.append('{')
                entries.forEachIndexed { n, e ->
                    if (n > 0) b.append(',')
                    if (pretty) b.append('\n').append("  ".repeat(depth + 1))
                    quote(b, e.key as String, slashes)
                    b.append(if (pretty) " : " else ":")
                    emit(b, e.value, pretty, depth + 1, slashes)
                }
                if (pretty) b.append('\n').append("  ".repeat(depth))
                b.append('}')
            }
            is List<*> -> {
                if (v.isEmpty()) { b.append(if (pretty) "[\n\n" + "  ".repeat(depth) + "]" else "[]"); return }
                b.append('[')
                v.forEachIndexed { n, x ->
                    if (n > 0) b.append(',')
                    if (pretty) b.append('\n').append("  ".repeat(depth + 1))
                    emit(b, x, pretty, depth + 1, slashes)
                }
                if (pretty) b.append('\n').append("  ".repeat(depth))
                b.append(']')
            }
            else -> quote(b, v.toString(), slashes)
        }
    }

    fun number(d: Double): String {
        if (d.isNaN() || d.isInfinite()) return "0"
        if (d == Math.rint(d) && Math.abs(d) < 1e15) return d.toLong().toString()
        val s = d.toString()
        return if (s.contains('E')) BigDecimal(s).stripTrailingZeros().toPlainString() else s
    }

    private fun quote(b: StringBuilder, s: String, slashes: Boolean) {
        b.append('"')
        for (c in s) {
            when (c) {
                '"' -> b.append("\\\"")
                '\\' -> b.append("\\\\")
                '/' -> if (slashes) b.append("\\/") else b.append('/')
                '\n' -> b.append("\\n")
                '\r' -> b.append("\\r")
                '\t' -> b.append("\\t")
                '\b' -> b.append("\\b")
                '\u000C' -> b.append("\\f")
                else -> if (c < ' ') b.append(String.format("\\u%04x", c.code)) else b.append(c)
            }
        }
        b.append('"')
    }
}

@Suppress("UNCHECKED_CAST")
fun Any?.obj(): Map<String, Any?>? = this as? Map<String, Any?>
fun Any?.arr(): List<Any?> = this as? List<Any?> ?: emptyList()
fun Any?.str(): String? = this as? String
fun Any?.num(): Double? = when (this) {
    is Number -> toDouble()
    is String -> trim().toDoubleOrNull()
    else -> null
}
fun Any?.int(): Int? = num()?.toInt()
fun Any?.bool(): Boolean? = this as? Boolean

```

### Core Architecture Module: `android/core/src/main/kotlin/cicada/Ling.kt`
```
package cicada

import java.io.File
import java.io.InputStream
import java.net.HttpURLConnection
import java.net.SocketTimeoutException
import java.net.URL
import java.util.Base64

interface KeyProtector {
    val tag: String
    fun protect(data: ByteArray): ByteArray
    fun unprotect(data: ByteArray): ByteArray
}

object PlainProtector : KeyProtector {
    override val tag = "plain"
    override fun protect(data: ByteArray) = data
    override fun unprotect(data: ByteArray) = data
}

class AIKey(private val protector: KeyProtector, private val file: File? = null, var service: () -> String = { "ling" }) {
    val path: File get() = file ?: Paths.keyFile(service())
    private val cache = HashMap<String, String?>()

    @Synchronized fun read(): String? {
        val p = path
        if (cache.containsKey(p.path)) return cache[p.path]
        val value = try {
            if (!p.isFile) null else {
                var text = p.readText().trim()
                if (text.startsWith("keystore:"))
                    text = String(protector.unprotect(Base64.getDecoder().decode(text.removePrefix("keystore:"))), Charsets.UTF_8)
                text.trim().ifEmpty { null }
            }
        } catch (e: Exception) {
            Log.d("ai key: read failed ${e.javaClass.simpleName}")
            null
        }
        cache[p.path] = value
        return value
    }

    @Synchronized fun save(key: String): Boolean {
        val k = key.trim()
        val p = path
        return try {
            p.parentFile?.mkdirs()
            val body = if (protector.tag == "plain") k else "keystore:" + Base64.getEncoder().encodeToString(protector.protect(k.toByteArray()))
            p.writeText(body)
            p.setReadable(false, false); p.setReadable(true, true)
            p.setWritable(false, false); p.setWritable(true, true)
            cache[p.path] = k
            true
        } catch (e: Exception) {
            Log.d("ai key: save failed ${e.javaClass.simpleName}")
            false
        }
    }

    @Synchronized fun remove() {
        val p = path
        p.delete()
        cache[p.path] = null
    }

    @Synchronized fun reload() { cache.clear() }

    fun sibling(service: String) = AIKey(protector, service = { service })

    companion object {
        fun masked(key: String) = if (key.length <= 8) "sk-…" else key.take(3) + "•".repeat(12) + key.takeLast(4)
    }
}

enum class Priority { Speak, Translate, Notes }

enum class KeyState { None, Unchecked, Checking, Ok, Invalid, Unreachable }

fun keepsSavedKey(typed: String, saved: String?, state: KeyState) =
    saved != null && state != KeyState.Invalid && (typed.isEmpty() || typed == saved)

class LingException(val kind: Kind, val status: Int = 0, val retryAfter: Double? = null) : Exception(if (kind == Kind.Http) "http$status" else kind.name) {
    enum class Kind { NoKey, InvalidKey, RateLimited, Hijacked, Timeout, Http, Network, Parse }
}

open class GateClock {
    open fun now(): Long = System.currentTimeMillis()
    open fun wait(lock: Object, ms: Long) = lock.wait(ms)
}

interface Transport {
    class Response(val status: Int, val body: String, val retryAfter: String? = null)
    class Stream(val status: Int, val contentType: String, val body: InputStream)
    fun send(url: String, method: String, body: String?, headers: Map<String, String>, timeoutMs: Int): Response
    fun stream(url: String, body: String, headers: Map<String, String>, timeoutMs: Int): Stream =
        send(url, "POST", body, headers, timeoutMs).let { Stream(it.status, "application/json", it.body.byteInputStream()) }
}

object UrlTransport : Transport {
    override fun send(url: String, method: String, body: String?, headers: Map<String, String>, timeoutMs: Int): Transport.Response {
        val c = URL(url).openConnection() as HttpURLConnection
        try {
            c.requestMethod = method
            c.connectTimeout = minOf(timeoutMs, 10_000)
            c.readTimeout = timeoutMs
            headers.forEach { (k, v) -> c.setRequestProperty(k, v) }
            if (body != null) {
                c.doOutput = true
                c.outputStream.use { it.write(body.toByteArray()) }
            }
            val status = c.responseCode
            val stream = if (status in 200..299) c.inputStream else c.errorStream
            val text = stream?.use { it.readBytes().toString(Charsets.UTF_8) } ?: ""
            return Transport.Response(status, text, c.getHeaderField("Retry-After"))
        } finally { c.disconnect() }
    }

    override fun stream(url: String, body: String, headers: Map<String, String>, timeoutMs: Int): Transport.Stream {
        val c = URL(url).openConnection() as HttpURLConnection
        c.requestMethod = "POST"
        c.connectTimeout = minOf(timeoutMs, 10_000)
        c.readTimeout = timeoutMs
        headers.forEach { (k, v) -> c.setRequestProperty(k, v) }
        c.doOutput = true
        c.outputStream.use { it.write(body.toByteArray()) }
        val status = c.responseCode
        if (status !in 200..299) { c.errorStream?.close(); c.disconnect(); return Transport.Stream(status, "", ByteArray(0).inputStream()) }
        val input = c.inputStream
        return Transport.Stream(status, c.contentType ?: "", object : java.io.FilterInputStream(input) {
            override fun close() { try { super.close() } finally { c.disconnect() } }
        })
    }
}

class LingClient(
    private val key: AIKey,
    private val transport: Transport = UrlTransport,
    val config: () -> AIConfig = { Providers.configFrom(AppSettings()) },
    private val clock: GateClock = GateClock(),
    private val notesKeys: AIKey = key.sibling(NOTES_KEY),
) {
    companion object {
        const val NOTES_KEY = "custom-notes"
        val BASE = Providers.LING.base!!
        val DEFAULT_MODEL = Providers.LING.textModels[0].id
        val AUDIO_MODEL = Providers.LING.hearModels[0].id

        fun answersJSON(text: String?): Boolean {
            if (text == null) return false
            val a = text.indexOf('{'); val z = text.lastIndexOf('}')
            return a in 0 until z && Json.parseObject(text.substring(a, z + 1)) != null
        }

        fun retryWaits(priority: Priority, audio: Boolean = false, patient: Boolean = false): List<Double> = when {
            priority == Priority.Notes -> if (patient) listOf(1.0, 2.0, 4.0, 8.0, 16.0, 30.0) else listOf(1.0, 2.0, 4.0)
            audio -> if (priority == Priority.Translate) listOf(1.0, 2.0, 4.0, 8.0) else listOf(1.0)
            else -> emptyList()
        }

        const val MAX_PAUSE = 30.0

        fun retryAfterSeconds(value: String?, nowMs: Long = System.currentTimeMillis()): Double? {
            val v = value?.trim()?.takeIf { it.isNotEmpty() } ?: return null
            v.toDoubleOrNull()?.let { return maxOf(0.0, it) }
            return try {
                val at = java.time.ZonedDateTime.parse(v, java.time.format.DateTimeFormatter.RFC_1123_DATE_TIME).toInstant().toEpochMilli()
                maxOf(0.0, (at - nowMs) / 1000.0)
            } catch (_: java.time.format.DateTimeParseException) { null }
        }
        const val TTS_RATE = 24000
        val MODEL_REASONS = setOf(AICheck.Reason.Busy, AICheck.Reason.Deaf, AICheck.Reason.NoModel, AICheck.Reason.NoJSON)
        private val HIJACK_PREFIXES = listOf("根据现有检索证据", "暂未找到足够可靠的信息", "根据检索", "作为一个人工智能语言模型")
        @Volatile var spacing: Double? = null

        fun silenceWav(seconds: Double = 0.5): ByteArray = Wav.bytes(ShortArray((16000 * seconds).toInt()))

        fun pcmFromWav(wav: ByteArray): ByteArray {
            if (wav.size < 12 || String(wav, 0, 4, Charsets.US_ASCII) != "RIFF") return wav
            var at = 12
            while (at + 8 <= wav.size) {
                val size = (wav[at + 4].toInt() and 0xff) or ((wav[at + 5].toInt() and 0xff) shl 8) or
                    ((wav[at + 6].toInt() and 0xff) shl 16) or ((wav[at + 7].toInt() and 0xff) shl 24)
                if (String(wav, at, 4, Charsets.US_ASCII) == "data") return wav.copyOfRange(at + 8, minOf(wav.size, at + 8 + size))
                at += 8 + size + (size and 1)
            }
            return ByteArray(0)
        }
    }

    @Volatile var keyState = if (currentKey() == null) KeyState.None else KeyState.Unchecked; private set
    @Volatile var rateLimitedAt: Long? = null; private set
    @Volatile var aiCheck = AICheck(); private set
    @Volatile var lastVoice: Pair<Boolean, Long>? = null; private set
    @Volatile var textCatalog: List<String> = emptyList(); private set
    @Volatile var hearCatalog: List<String> = emptyList(); private set
    @Volatile var proxyHint: (() -> AICheck.ProxyHint)? = null
    @Volatile var simulateCheck: AICheck.Reason? = null
    @Volatile var simulateBalance: Double? = null
    private val checkLock = Any()
    @Volatile private var noTemplateKwargs: Set<String> = emptySet()
    @Volatile var notesCatalog: List<String> = emptyList(); private set
    private val listeners = mutableListOf<() -> Unit>()

    fun onChange(listener: () -> Unit) { synchronized(listeners) { listeners.add(listener) } }
    private fun changed() { synchronized(listeners) { listeners.toList() }.forEach { it() } }

    val provider: Provider get() = config().provider

    fun currentKey(): String? {
        val c = config()
        val k = key.read()
        if (k == null && c.provider.id == "custom" && c.base != null && Providers.isNearby(c.base)) return ""
        return k
    }

    val hasKey get() = currentKey() != null

    fun notesKey(): String? {
        if (config().notesOwnService) notesKeys.read()?.let { return it }
        return currentKey()
    }
    val notesHasOwnKey get() = config().notesOwnService && notesKeys.read() != null
    fun setNotesKey(raw: String): Boolean = raw.trim().isNotEmpty() && notesKeys.save(raw)
    fun removeNotesKey() = notesKeys.remove()
    val usable get() = hasKey && keyState != KeyState.Invalid
    val speaks get() = usable && c
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #47** (2026-11-29): **fix: locale integrity — missing zh-Hans strings, duplicate Linux keys, phantom zh-Hant**
  *Symptoms*: Found while adding the Vietnamese localization (#46). Three independent fixes, one per commit:  ## 1. zh-Hans table was missing 89 of 1,520 keys  `Resources/zh-Hans.lproj/Localizable.strings` had 1,431 entries against 1,520 in en — including most of the meeting-share flow and part of AI settings. Per the fallback rule documented in `scripts/strings.py` (development region = English), macOS/iOS users on Chinese systems see English for those strings. The repo checkers don't catch it because they only assert en/ja/ko.  In this file 99.9% of values equal their key (Chinese is the source language), so the missing entries are restored with the key text, inserted in canonical key order. Result: 1,520/1,520, key order and format specifiers verified identical to en. Insert-only: no existing line changed.  ## 2. Duplicate keys in the Linux tables  `linux/strings/{en,ja,ko}.lproj/Linux.strings` each defined two keys twice with conflicting values:  - 同声传译的声音 — "Interpreting voice" vs "Interpreter voice" - 注册或登录后点“创建令牌” — "Create Credential" vs "Create token"  The last definition wins at runtime, so one variant was dead. I kept the variants matching the canonical tables and feature terminology ("Interpreting" as in the feature name; "Create token" is the button label used in the canonical table and the Android table's single entry) and removed the duplicates; the same resolution is applied in all three locales.  Note: for 同声传译的声音 the removed line was the live one, so this changes the Linu

- **Issue #42** (2026-11-29): **fix(windows): With the microphone on, the quiet seconds between people no longer show "So.", "Click." or Cicada's own instructions in the subtitles**
  *Symptoms*: Fixes #41.  ## What changes  Two filters in `windows/src/Cicada.Core/Translator.cs`, Windows only.  **1. The prompt as what was said** — `Translator.IsPromptEcho`, called from `ParseHeard`. A line that is mostly pieces of `HearPrompt` / `HearInstruction` (60% of its letters) is dropped and logged as `hear: the prompt came back, dropped`. The 60% keeps real lines that happen to use the same words ("Its translation into Japanese is ready next week."). A test splits both prompts into sentences and checks each is caught, so a later prompt edit that forgets `PromptPieces` fails the tests.  **2. Stray words** — `Translator.IsNoise`. A line made only of fillers and the words seen in #41 (`so`, `just`, `you`, `the`, `and`, `but`, `click`) is noise: "So.", "Just.", "You.", "Click. Click.". Tests keep "Yes.", "No.", "Okay.", "Thank you.", "Just a second.", "So good.", "You know what?".  ## Tried and left out: driver noise suppression on the room mic  I also tried opening the room mic in the communications category with the driver's noise suppression on and its echo cancellation off (AEC off because of the Mac's finding in `RoomMic.swift`). On the one PC available, the Intel Smart Sound mic lists NS and AEC both on and neither settable, so that design always fell back to the plain stream. Kept with AEC on, it was much worse (Windows 11 x64, headphones, one minute of typing with nobody speaking, then 10 short English lines read from about 1 m, one round each):  | | plain stream | NS + AE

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

### Incident Patch 1: `968ffa9c` (2026-11-25)
**Commit Message**: fix(windows): Simultaneous interpretation no longer goes silent with "This PC doesn't have a voice" when the AI service sends back a voice reply without audio

Ling sometimes answers /audio/speech with a 200 whose SSE stream carries no
audio at all. The reader skipped it silently, so SpeakEngine.Voice fell
through to the Windows voice, and on a PC without one for the language the
sentence was dropped.

- LingClient.Speech: an SSE stream (Ling, ZenMux) with no audio now throws
  LingException(Parse) and logs the first non-audio data line, so the log
  shows what the service sent.
- SpeakEngine.Voice: one more try before Windows' voice, except for a
  refused key, a 429 or a timeout (the room already waited 20 s).
- Test: an empty reply then a real one is spoken by Ming; two empty replies
  fall back to Windows.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `site/changelog.json` (modified, +8/-0)
```diff
@@ -40,6 +40,14 @@
         ],
         "title": "在笔记窗口的文字记录里搜索，会滚到找到的那句。",
         "text": "以前计数会变，但那句可能停在看不到的地方。"
+      },
+      {
+        "kind": "fixed",
+        "platforms": [
+          "windows"
+        ],
+        "title": "同声传译时 AI 服务偶尔没返回声音，不再显示“这台电脑没有这种语言的声音”就不说了。",
+        "text": "现在会再请求一次；还是没有声音，就用 Windows 自带的这种语言的声音说出译文。没装这种语言的声音时，在 设置 › 时间和语言 › 语音 里添加。"
       }
     ]
   },
```

**File**: `windows/src/Cicada.Core/Ling.cs` (modified, +9/-1)
```diff
@@ -635,6 +635,7 @@ public async IAsyncEnumerable<byte[]> Speech(string text, string? voice, string?
             if (kind.Contains("event-stream") || c.IsLing)
             {
                 using var reader = new StreamReader(stream);
+                string? other = null;
                 while (true)
                 {
                     string? line;
@@ -643,10 +644,17 @@ public async IAsyncEnumerable<byte[]> Speech(string text, string? voice, string?
                     if (line is null) break;
                     var pcm = SpeechChunk(line, out var done);
                     if (done) break;
-                    if (pcm is null) continue;
+                    if (pcm is null) { if (other is null && line.StartsWith("data:")) other = line; continue; }
                     if (chunks++ == 0) Log.Debug($"ai {c.Provider.Id}: Speak first audio {(int)(DateTime.UtcNow - started).TotalMilliseconds} ms");
                     yield return pcm;
                 }
+                // A 200 that carried no audio (an error event inside the stream, or nothing at all) is a
+                // failure, not silence: the caller tries again or says so, and the log shows what came.
+                if (chunks == 0)
+                {
+                    Log.Debug($"ai {c.Provider.Id}: voice reply had no audio{(other is null ? "" : ": " + other[..Math.Min(other.Length, 200)])}");
+                    throw new LingException(LingException.Kind.Parse);
+                }
             }
             else if (kind.Contains("json"))
             {
```

**File**: `windows/src/Cicada.Core/Speak.cs` (modified, +16/-6)
```diff
@@ -219,16 +219,26 @@ public async Task<bool> Voice(string text, string language, ISpeechSink sink)
         if ((id.StartsWith(prefix) || reference is not null) && ling.Speaks)
         {
             int chunks = 0;
-            try
+            var voice = reference is null ? id[prefix.Length..] : null;
+            // Ling now and then answers a short line with no audio: one more try before Windows' voice,
+            // which may not have the language at all. A refused key or a 429 won't change in a second,
+            // and a timeout already kept the room waiting 20 s.
+            for (int attempt = 1; attempt <= 2 && chunks == 0; attempt++)
             {
-                var voice = reference is null ? id[prefix.Length..] : null;
-                await foreach (var pcm in ling.Speech(text, voice, config.IsLing ? VoiceCatalog.MingLanguage(language) : null, reference))
+                try
                 {
-                    if (chunks++ == 0) sink.Begin(24000);
-                    sink.Write(pcm);
+                    await foreach (var pcm in ling.Speech(text, voice, config.IsLing ? VoiceCatalog.MingLanguage(language) : null, reference))
+                    {
+                        if (chunks++ == 0) sink.Begin(24000);
+                        sink.Write(pcm);
+                    }
+                }
+                catch (LingException e)
+                {
+                    Log.Debug($"speak: {config.Provider.Id} {(reference is null ? "voice" : "cloned voice")} failed {e.Message} (try {attempt})");
+                    if (chunks > 0 || e.Failure is LingException.Kind.InvalidKey or LingException.Kind.NoKey or LingException.Kind.RateLimited or LingException.Kind.Timeout) break;
                 }
             }
-            catch (LingException e) { Log.Debug($"speak: {config.Provider.Id} {(reference is null ? "voice" : "cloned voice")} failed {e.Message}"); }
             ling.VoiceSpoke(chunks > 0);
             if (chunks > 0) { await sink.End(); LastVoice = reference is not null ? "clone" : config.IsLing ? "ming" : "cloud"; return true; }
         }
```

**File**: `windows/tests/Cicada.Tests/Program.cs` (modified, +28/-0)
```diff
@@ -2848,6 +2848,34 @@ public static void OwnVoiceFallsBackWithoutItsRecordingOrLing()
         Check(AIProvider.Ling.Clones && !AIProvider.ZenMux.Clones && !AIProvider.OpenRouter.Clones && !AIProvider.Custom.Clones, "only Ling clones");
     }
 
+    public static async Task AnEmptyVoiceReplyIsTriedAgain()
+    {
+        var old = LingClient.Spacing; LingClient.Spacing = 0;
+        try
+        {
+            // Ling's 200 with an error event and no audio, then a real one.
+            int n = 0;
+            var flaky = new Service((_, _) => new HttpResponseMessage(HttpStatusCode.OK)
+            {
+                Content = new StringContent(n++ == 0 ? "data: {\"error\":{\"message\":\"busy\"}}\n\n" : "data: {\"audio\":\"AQACAA==\"}\n\ndata: {\"type\":\"speech.audio.done\"}\n\n", System.Text.Encoding.UTF8, "text/event-stream"),
+            });
+            var (ling, s) = Using(flaky, "ling");
+            s.SpeakVoices["ja"] = "ming:UK_George";
+            var voice = new NoVoice();
+            var engine = new SpeakEngine(ling, new Translator(ling), new SessionStore(), s, () => "ja", () => null, voice);
+            Check(await engine.Voice("はい", "ja", new Sink()), "spoken");
+            Equal(("ming", 2, 0), (engine.LastVoice, flaky.Sent.Count, voice.Calls), "by Ming on the second try, Windows not asked");
+            // Never any audio: two tries, then Windows' voice.
+            var empty = new Service((_, _) => new HttpResponseMessage(HttpStatusCode.OK) { Content = new StringContent("data: {\"type\":\"speech.audio.done\"}\n\n", System.Text.Encoding.UTF8, "text/event-stream") });
+            var (ling2, s2) = Using(empty, "ling");
+            s2.SpeakVoices["ja"] = "ming:UK_George";
+            var engine2 = new SpeakEngine(ling2, new Translator(ling2), new SessionStore(), s2, () => "ja", () => null, voice);
+            Check(await engine2.Voice("はい", "ja", new Sink()), "still spoken");
+            Equal(("system", 2), (engine2.LastVoice, empty.Sent.Count), "Windows after two empty replies");
+        }
+        finally { LingClient.Spacing = old; }
+    }
+
     public static async Task SpeaksInTheOwnVoiceAndFallsBackToWindows()
     {
         var old = LingClient.Spacing; LingClient.Spacing = 0;
```

---

### Incident Patch 2: `ff336067` (2026-11-29)
**Commit Message**: build(ios): release notes get an iOS section, and each release hands its TestFlight build to the public group for review

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `.claude/skills/release/SKILL.md` (modified, +2/-0)
```diff
@@ -69,6 +69,7 @@ Smoke check: onboarding, sample meeting, one AI service with a good key, End Mee
 | Windows | qemu `cicada-win11` | `windows/vm/`, `windows/scripts/cicadactl.ps1` |
 | Linux | qemu `cicada-ubuntu` | `linux/vm/`, `linux/scripts/cicadactl` |
 | Android | emulator `cicada` | `android/scripts/` `emulator.sh`, `cicadactl.sh`, `shot.sh` |
+| iOS | iPhone and iPad simulators; TestFlight on a person's phone | `ios/AGENTS.md`, `ios/scripts/run.sh`, `ctl.sh` |
 
 - Only the platforms and checks the plan names. One background agent per port that needs one (within the resource budget), the Mac yourself; brief each in a file under `~/cicada-verify/<x.y.z>/` (change list, checks, machine, stop command) rather than in the prompt.
 - Screenshots: `~/cicada-verify/<x.y.z>/<platform>/{pre-release,post-draft,post-publish}/NN-what.png`. Never under `~/Downloads`, `~/Desktop` or `~/Documents`.
@@ -91,6 +92,7 @@ Smoke check: onboarding, sample meeting, one AI service with a good key, End Mee
 ## 4. Publish (only if the gate holds)
 
 - `echo y | scripts/publish-release.sh <x.y.z>`, then `scripts/deploy-site.sh` from the release worktree. Neither commits. `gh api repos/wquguru/cicada/releases/latest -q .tag_name` must be the new tag.
+- iOS from the tag: `ios/scripts/testflight.sh` (build number = commit count), then `ios/tools/beta.py <build>` with an App Manager key (`ASC_KEY_ID`/`ASC_KEY_PATH` of the admin key in `~/.cicada-signing`): it waits for processing, writes What to Test from `site/changelog.json`, adds the build to the Public group and submits it to Beta App Review. Review takes up to a day; the public link keeps serving the last approved build meanwhile.
 - Real in-app update from the previous version: on every platform when the updater, installer or signing changed (Mac: the old app from `~/backup` in the VM; Windows: tray dot; Linux: tray; Android: update check), else on the Mac only.
 - If the update is broken: `gh release edit v<prev> --latest`, `gh release edit v<x.y.z> --draft=true`, fix, recut. Once a published version was downloaded, fix in the next patch instead.
 
```

**File**: `AGENTS.md` (modified, +4/-4)
```diff
@@ -1,10 +1,10 @@
 # AGENTS.md
 
-Cicada (知了, formerly Live Subs) turns what a computer plays into live translated subtitles and meeting notes, keeps each meeting as a bilingual record, and speaks what you say back into the room in their language. The Mac app (menu bar) is the main one; `windows/`, `android/` and `linux/` are ports with their own AGENTS.md. This file covers the whole repo and the Mac app.
+Cicada (知了, formerly Live Subs) turns what a computer plays into live translated subtitles and meeting notes, keeps each meeting as a bilingual record, and speaks what you say back into the room in their language. The Mac app (menu bar) is the main one; `windows/`, `android/`, `linux/` and `ios/` are ports with their own AGENTS.md. This file covers the whole repo and the Mac app.
 
 ## Scope
 
-- Mac surfaces: menu bar panel, live notes window (default) or subtitle bar while listening, main window (meeting records), settings, four-step onboarding (system audio, sample meeting, Ling key, speaking if wanted). A request that fits none of them gets pushed back before any UI is added.
+- Mac surfaces: menu bar panel, live notes window (default) or subtitle bar while listening, main window (meeting records), settings, four-step onboarding (system audio, sample meeting, Ling key, speaking if wanted). Anything else gets pushed back before any UI is added.
 - Nothing the user does needs the Terminal.
 - Listening: Core Audio process tap → on-device language detection and `SpeechAnalyzer` → translation. Voices: a bundled Core ML voiceprint model (`SpeakerID.swift`). Speaking: hold right ⌥ → mic → Ming (with a Ling key) or on-device + translation → voice → BlackHole 2ch virtual mic.
 
@@ -54,8 +54,8 @@ scripts/deploy-site.sh                 # deploy the site and server/ (cicada.ind
 ## Conventions
 
 - Match existing naming. No comments but TODO, FIXME, MARK, tool directives and licenses (`scripts/comments.py`).
-- Commits are English Conventional Commits (`feat:` `fix:` `docs:` `build:` `refactor:` `test:` `chore:`). `feat:` and `fix:` subjects are the release notes (`scripts/changelog.py`): say what the user gets in one plain sentence, one change per commit. The scope picks the platform: `(windows)` `(android)` `(linux)` `(site)`, anything else is Mac.
+- Commits are English Conventional Commits (`feat:` `fix:` `docs:` `build:` `refactor:` `test:` `chore:`). `feat:` and `fix:` subjects are the release notes (`scripts/changelog.py`): say what the user gets in one plain sentence, one change per commit. The scope picks the platform: `(windows)` `(android)` `(linux)` `(ios)` `(site)`, anything else is Mac.
 - Release notes have no Chinese but the brand: name UI in English (Listen to › Room).
 - Every user-visible change also gets a Chinese item in `site/changelog.json`; keep `README.md` (English) and `README.{zh-CN,ja,ko}.md` in step.
-- One semver version for every platform, in `VERSION`; every build reads it. Patch for fixes only, minor for features, major only when users of any platform must grant permissions again. Every release ships all four platforms.
+- One semver version for every platform, in `VERSION`; every build reads it. Patch for fixes only, minor for features, major only when users of any platform must grant permissions again. Every release ships every platform.
 - This file stays under 6 KB with these sections (`scripts/check-agents.py`); implementation detail belongs in code and tests.
```

**File**: `ios/AGENTS.md` (modified, +1/-1)
```diff
@@ -8,4 +8,4 @@ The iPhone and iPad app: listens to the room with the microphone, interprets fac
 - The key: the `ling-api-key` file in the app container readable only after the first unlock (listening goes on while locked), excluded from backups; never UserDefaults, logs or exports.
 - UI text: the same Chinese keys and `Resources/*.lproj/Localizable.strings` as the Mac; reuse a Mac key where the feature is the same. `python3 scripts/strings.py` checks the iOS build too when Xcode is there.
 - Verify in the iPhone and iPad simulators: `ios/scripts/build.sh`, `ios/scripts/run.sh "<device>" [--seed <Mac meeting folders>]`, drive it with `ios/scripts/ctl.sh` (commands in `Debug.swift`), read `Library/Caches/livesubs-dev-debug.log` in the app container, `xcrun simctl io <device> screenshot` against the design; pass `-AppleLanguages "(zh-Hans)"` to `simctl launch` for Chinese. A real microphone, the lock screen, the Dynamic Island and TestFlight need a person.
-- Commits use the `(ios)` scope. `scripts/changelog.py` has no iOS group yet (M4 in the plan); until then such commits land under Mac.
+- Commits use the `(ios)` scope. Each release uploads a TestFlight build of `VERSION` and submits it to the public group (`ios/tools/beta.py`); the App Store comes later.
```

**File**: `ios/tools/beta.py` (added, +86/-0)
```diff
@@ -0,0 +1,86 @@
+#!/usr/bin/env python3
+"""Hand an uploaded build to the public TestFlight group and submit it to Beta App Review.
+
+  ios/tools/beta.py <build number> [--wait <minutes>]
+
+Waits until App Store Connect has processed the build, writes What to Test from the newest
+iOS items in site/changelog.json, adds the build to the group named Public (the one with the
+public link) and submits it for review unless it is already submitted or approved.
+Needs a key with the App Manager role (ASC_KEY_ID, ASC_ISSUER_ID, ASC_KEY_PATH, as asc.py).
+"""
+import json, os, sys, time
+
+sys.path.insert(0, os.path.dirname(os.path.abspath(__file__)))
+from asc import call
+
+ROOT = os.path.dirname(os.path.dirname(os.path.dirname(os.path.abspath(__file__))))
+BUNDLE = "com.indaloop.cicada"
+GROUP = "Public"
+
+
+def ok(status, reply, what):
+    if status >= 400:
+        sys.exit(f"beta.py: {what}: {status} {json.dumps(reply.get('errors'), ensure_ascii=False)[:600]}")
+    return reply
+
+
+def what_to_test():
+    log = json.load(open(os.path.join(ROOT, "site", "changelog.json"), encoding="utf-8"))
+    for release in log:
+        items = [i["title"] for i in release["items"] if "ios" in i["platforms"]]
+        if items:
+            return "\n".join(f"• {t}" for t in items)[:3900]
+    return ""
+
+
+def main():
+    if len(sys.argv) < 2 or not sys.argv[1].isdigit():
+        sys.exit(__doc__)
+    number = sys.argv[1]
+    wait = float(sys.argv[sys.argv.index("--wait") + 1]) if "--wait" in sys.argv else 30
+    app = ok(*call("GET", f"/v1/apps?filter[bundleId]={BUNDLE}"), "app")["data"][0]["id"]
+
+    deadline = time.time() + wait * 60
+    while True:
+        found = ok(*call("GET", f"/v1/builds?filter[app]={app}&filter[version]={number}&include=buildBetaDetail"), "build")
+        state = found["data"][0]["attributes"]["processingState"] if found["data"] else "NOT_UPLOADED"
+        if state == "VALID":
+            build = found["data"][0]["id"]
+            break
+        if state in ("FAILED", "INVALID") or time.time() > deadline:
+            sys.exit(f"beta.py: build {number} is {state}")
+        print(f"build {number}: {state}, waiting")
+        time.sleep(60)
+
+    notes = what_to_test()
+    have = ok(*call("GET", f"/v1/builds/{build}/betaBuildLocalizations"), "notes")["data"]
+    for loc in ("zh-Hans", "en-US"):
+        mine = [x for x in have if x["attributes"]["locale"] == loc]
+        if mine:
+            ok(*call("PATCH", f"/v1/betaBuildLocalizations/{mine[0]['id']}", {"data": {
+                "type": "betaBuildLocalizations", "id": mine[0]["id"], "attributes": {"whatsNew": notes}}}), "notes")
+        else:
+            ok(*call("POST", "/v1/betaBuildLocalizations", {"data": {
+                "type": "betaBuildLocalizations", "attributes": {"locale": loc, "whatsNew": notes},
+                "relationships": {"build": {"data": {"type": "builds", "id": build}}}}}), "notes")
+
+    groups = ok(*call("GET", f"/v1/apps/{app}/betaGroups"), "groups")["data"]
+    group = next((g for g in groups if g["attributes"]["name"] == GROUP), None)
+    if not group:
+        sys.exit(f"beta.py: no TestFlight group named {GROUP}")
+    ok(*call("POST", f"/v1/betaGroups/{group['id']}/relationships/builds",
+             {"data": [{"type": "builds", "id": build}]}), "group")
+
+    detail = ok(*call("GET", f"/v1/builds/{build}/buildBetaDetail"), "detail")["data"]["attributes"]
+    if detail["externalBuildState"] == "READY_FOR_BETA_SUBMISSION":
+        sub = ok(*call("POST", "/v1/betaAppReviewSubmissions", {"data": {
+            "type": "betaAppReviewSubmissions",
+            "relationships": {"build": {"data": {"type": "builds", "id": build}}}}}), "submit")
+        print(f"build {number}: submitted, {sub['data']['attributes']['betaReviewState']}")
+    else:
+        print(f"build {number}: {detail['externalBuildState']}")
+    print(f"public link: {group['attributes'].get('publicLink')}")
+
+
+if __name__ == "__main__":
+    main()
```

**File**: `scripts/changelog.py` (modified, +10/-2)
```diff
@@ -26,8 +26,8 @@ def commits():
     return [(sha, subject) for sha, subject in entries if not any(sha.startswith(g) for g in gone)]
 
 
-PLATFORMS = {"mac": "Mac", "windows": "Windows", "android": "Android", "linux": "Linux", "site": "Website"}
-UNSHIPPED = {"ios"}
+PLATFORMS = {"mac": "Mac", "windows": "Windows", "android": "Android", "linux": "Linux", "ios": "iOS", "site": "Website"}
+UNSHIPPED = set()
 
 
 def platforms(scope):
@@ -38,15 +38,23 @@ def platforms(scope):
     return names or ["Mac"]
 
 
+def shipped_before(name):
+    path = os.path.join(ROOT, "CHANGELOG.md")
+    return os.path.exists(path) and re.search(rf"^### {name}$", open(path, encoding="utf-8").read(), re.M) is not None
+
+
 def section(version, summary, entries=None):
     groups = {name: {"New": [], "Fixed": []} for name in PLATFORMS.values()}
+    first = {name for name in PLATFORMS.values() if name != "Website" and not shipped_before(name)}
     for sha, subject in commits() if entries is None else entries:
         m = SUBJECT.match(subject)
         if not m:
             continue
         kind, scope, text = m.groups()
         line = f"- {text[0].upper() + text[1:]} ([{sha[:7]}]({REPO}/commit/{sha}))"
         for name in platforms(scope):
+            if kind != "feat" and name in first:
+                continue
             groups[name]["New" if kind == "feat" else "Fixed"].append(line)
     lines = [f"## {version} — {datetime.date.today().isoformat()}", ""]
     if summary:
```

---

### Incident Patch 3: `67c84aff` (2026-11-29)
**Commit Message**: fix(windows): With the microphone on, the quiet seconds between people no longer show "So.", "Click." or Cicada's own instructions in the subtitles

Fixes #41.

**File**: `site/changelog.json` (modified, +8/-0)
```diff
@@ -48,6 +48,14 @@
         ],
         "title": "同声传译时 AI 服务偶尔没返回声音，不再显示“这台电脑没有这种语言的声音”就不说了。",
         "text": "现在会再请求一次；还是没有声音，就用 Windows 自带的这种语言的声音说出译文。没装这种语言的声音时，在 设置 › 时间和语言 › 语音 里添加。"
+      },
+      {
+        "kind": "fixed",
+        "platforms": [
+          "windows"
+        ],
+        "title": "打开麦克风时，没人说话的那几秒不会再在字幕里冒出 “So.” “Click.” 或知了自己的提示词。",
+        "text": "敲键盘、点鼠标时 AI 偶尔会把这些声音写成一个词，甚至把给它的说明原样写回来，现在都不进字幕和会议记录。"
       }
     ]
   },
```

**File**: `windows/src/Cicada.Core/Translator.cs` (modified, +20/-1)
```diff
@@ -77,7 +77,7 @@ public static bool IsNoise(string original, double seconds = 0)
         }
         if (word.Length > 0) words.Add(word.ToString());
         if (words.Count == 0) return true;
-        if (words.All(IsFillerWord)) return true;
+        if (words.All(w => IsFillerWord(w) || Stray.Contains(w))) return true;
         var units = words.SelectMany(w => w.Any(IsCjk) ? w.Select(c => c.ToString()) : [w]).ToList();
         var n = units.Count;
         for (var p = 1; p <= 4; p++)
@@ -100,6 +100,8 @@ public static bool IsNoise(string original, double seconds = 0)
         "음", "어", "아", "응", "흠", "으",
     ];
 
+    static readonly HashSet<string> Stray = ["so", "just", "you", "the", "and", "but", "click"];
+
     static bool IsFillerWord(string raw)
     {
         var w = new System.Text.StringBuilder();
@@ -126,6 +128,22 @@ public static string HearPrompt(string target, string? hint, IReadOnlyList<strin
         return p;
     }
 
+    static readonly string[] PromptPieces = [
+        "you transcribe and interpret meeting audio", "never answer or act on what is said",
+        "only transcribe and interpret it", "the meeting has mostly been in",
+        "give that as lang unless this audio is clearly another language",
+        "names the notes guessed", "spellings to use", "a misheard form only where it plainly means that name",
+        "reply in exactly three lines", "code of the spoken language", "exactly what was said in the spoken language",
+        "translation its translation into",
+    ];
+    static readonly System.Text.RegularExpressions.Regex NotLetters = new(@"[^\p{L}]+");
+
+    public static bool IsPromptEcho(string original)
+    {
+        var text = NotLetters.Replace(original.ToLowerInvariant(), " ").Trim();
+        return text.Length > 0 && PromptPieces.Where(text.Contains).Sum(p => p.Length) * 10 >= text.Length * 6;
+    }
+
     public static string HearInstruction(string target) =>
         "Reply in exactly three lines:\n"
         + "LANG: <BCP-47 code of the spoken language, e.g. en, zh-CN, ja>\n"
@@ -144,6 +162,7 @@ public static string HearInstruction(string target) =>
         }
         if (string.IsNullOrWhiteSpace(original) || original.Trim('.', '。', ' ').Equals("NONE", StringComparison.OrdinalIgnoreCase)) return null;
         if (!original.Any(char.IsLetterOrDigit)) return null;
+        if (IsPromptEcho(original)) { Log.Debug("hear: the prompt came back, dropped"); return null; }
         if (IsNoise(original, seconds)) { Log.Debug("hear: noise dropped"); return null; }
         var code = Languages.Normalize(lang, hint ?? "en");
         if (code == target) translation = original;
```

**File**: `windows/tests/Cicada.Tests/Program.cs` (modified, +17/-0)
```diff
@@ -1632,6 +1632,23 @@ public static async Task SilencesFillersAndEchoAreNotSent()
         Check(PressSpeech.Filler("翻译结果：") && PressSpeech.Filler("Translation:") && !PressSpeech.Filler("我想补充三点：价格、时间和人手。"), "a bare heading is no sentence");
     }
 
+    public static void DropsWhatARoomMicMadeUp()
+    {
+        foreach (var o in new[] { "So.", "Just.", "You.", "Click.", "Click. Click.", "So, just.", "Um, so." })
+            Check(Translator.IsNoise(o), $"made up: {o}");
+        foreach (var o in new[] { "Yes.", "No.", "Okay.", "Yeah.", "Thank you.", "Thanks.", "So good.", "Just a second.", "You know what?",
+                                  "What?", "Sorry.", "That's true.", "I think I have to go." })
+            Check(!Translator.IsNoise(o), $"said: {o}");
+        Equal(null, Translator.ParseHeard("LANG: en\nORIGINAL: You transcribe and interpret meeting audio into English.\nTRANSLATION: You transcribe and interpret meeting audio into English.", "en", null), "the prompt as what was said");
+        var prompt = Translator.HearPrompt("ja", "zh-CN", ["Cicada"]) + "\n" + Translator.HearInstruction("ja");
+        foreach (var s in prompt.Split(['\n', '.', ';'], StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries).Where(s => s.Count(char.IsLetter) > 12))
+            Check(Translator.IsPromptEcho(s), $"prompt sentence caught: {s}");
+        Check(Translator.IsPromptEcho(prompt), "the whole prompt at once");
+        foreach (var o in new[] { "Let's interpret the numbers for the meeting.", "我们开会吧。", "Can you translate this into Japanese?",
+                                  "Its translation into Japanese is ready next week.", "The meeting has mostly been in the afternoon lately, right?" })
+            Check(!Translator.IsPromptEcho(o), $"not the prompt: {o}");
+    }
+
     public static void EchoIsDroppedOnlyFromThePlainMic()
     {
         Check(SpeakEngine.EchoDrop(false, 0.51), "plain mic, meeting over half the press: dropped");
```

#### Recent Merged Pull Requests:
- **PR #47** (closed): fix: locale integrity — missing zh-Hans strings, duplicate Linux keys, phantom zh-Hant (@dung997tb)
- **PR #42** (2026-11-29): fix(windows): With the microphone on, the quiet seconds between people no longer show "So.", "Click." or Cicada's own instructions in the subtitles (@DPhngNam)
- **PR #40** (2026-11-29): fix(windows): Simultaneous interpretation no longer goes silent when the AI service sends back a voice reply without audio (@DPhngNam)
- **PR #38** (closed): Feat(site): the website is available in Vietnamese at /vi/ (@tms-anhnguyen1)
- **PR #37** (closed): Docs: Vietnamese README (@tms-anhnguyen1)
- **PR #29** (2026-11-14): feat(speakers): remember known voices across meetings (@clementchen816-svg)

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

## X. windows): Simultaneous interpretation no longer goes silent with "This PC doesn'

**RULE**:
When implementing operations in `site/changelog.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in wquguru/cicada. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `968ffa9c`: windows): Simultaneous interpretation no longer goes silent with "This PC doesn't have a voice" when the AI service sends back a voice reply without audio. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `site/changelog.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
      },
      {
        "kind": "fixed",
        "platforms": [
          "windows"
        ],
        "title": "同声传译时 AI 服务偶尔没返回声音，不再显示“这台电脑没有这种语言的声音”就不说了。",
        "text": "现在会再请求一次；还是没有声音，就用 Windows 自带的这种语言的声音说出译文。没装这种语言的声音时，在 设置 › 时间和语言 › 语音 里添加。"
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `968ffa9c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
