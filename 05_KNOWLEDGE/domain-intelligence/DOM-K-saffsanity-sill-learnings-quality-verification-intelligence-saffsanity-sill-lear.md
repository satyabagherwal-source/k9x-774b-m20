# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: saffsanity-sill-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "saffsanity-sill-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T03:46:18.991Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-saffsanity-sill-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [saffsanity-sill-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T03:46:18.991Z`  
> **Learning ID**: `LEARN-EVO-saffsanity-sill-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), E (Creative Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from saffsanity-sill-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/saffsanity-sill-learnings.md`  
> **Source**: github ([https://github.com/Saffsanity/sill](https://github.com/Saffsanity/sill))  
> **Source Version**: `1d4cbe30`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T03:46:07.922Z  
> **Learning ID**: `learn-github-saffsanity-sill`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Saffsanity/sill

> **Canonical Artifact**: `07_PROJECT_LEARNING/saffsanity-sill-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Saffsanity/sill](https://github.com/Saffsanity/sill))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-09T03:46:07.912Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Saffsanity/sill`
- **Description**: Any window from your Mac, live on your iPhone or iPad. Touch, Apple Pencil, trackpad and keys. Free, open source, no servers.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 5370 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Sources/SillHost/DesktopDisplaysHook.swift`
```
import CoreGraphics
import Foundation
import StreamProtocol

/// TEST ONLY: `SILL_TEST_DISPLAYS='Built-in Retina Display:1512x982@2:120:0,0;DELL U2723QE:2560x1440@1:60:1512,0'`
/// on a --synthetic host (docs/virtual-desktop-plan.md, "The CLI and the test hooks"): the stops it lists in
/// place of this Mac's displays (DesktopDisplays), the first of them its main display, each a name, its size
/// in points at a scale (1 or 2), its refresh rate in Hz (0: none reported) and its origin in global points.
/// The test pattern then shows the stop the Desktop is on, at its size and scale, with its number and name
/// drawn on it, its rate held to the stop's; kind 47 steps through them; input lands in each one's own
/// space (the dry run's log under SILL_TEST_INPUT_LOG); the window list's fields and the lines are as on a
/// real Mac. Nothing of this Mac's displays is read for it, and nothing is posted or warped. Honoured only by
/// a test host (`--synthetic`, and never Sill.app's own executable: DoorPolicy.isTestHost): anywhere else one
/// line says it is ignored.
enum DesktopDisplaysHook {
    static let variable = "SILL_TEST_DISPLAYS"

    /// A test stop: the display DesktopDisplays judges, and its pixel scale (the test pattern's size).
    struct Stop: Equatable {
        var display: DesktopDisplays.Display
        var scale: CGFloat
    }

    /// The stops a test host takes, and the one line it prints at start (nil when the variable is not set).
    static func read(testHost: Bool, environment: [String: String]) -> (stops: [Stop]?, line: String?) {
        guard let raw = environment[variable], !raw.isEmpty else { return (nil, nil) }
        guard testHost else { return (nil, "\(variable) ignored: only a --synthetic test host takes it, never Sill.app.") }
        guard let stops = parse(raw) else {
            return (nil, "\(variable) ignored: it takes NAME:WxH@SCALE:HZ:X,Y entries separated by ';', the first the main display.")
        }
        let words = stops.enumerated().map { i, s -> String in
            let d = s.display
            return "\(i + 1) \(d.name ?? "unnamed") \(Int(d.frame.width))×\(Int(d.frame.height)) pt @\(Int(s.scale))x, "
                + (d.refreshHz.map { "\(Int($0.rounded())) Hz" } ?? "no rate") + " at \(Int(d.frame.minX)),\(Int(d.frame.minY))"
        }
        return (stops, "Test displays: \(stops.count) in place of this Mac's (\(variable)): " + words.joined(separator: "; ") + ".")
    }

    /// Entries separated by ';', each NAME:WxH@SCALE:HZ:X,Y; IDs 101, 102… and UUIDs TEST-1, TEST-2… in the
    /// order given. Nil when any entry does not parse, a size is under 64 or over 8192 points, a scale is
    /// not 1 or 2, a rate is not 0 to 500, or there are none or more than 16.
    static func parse(_ raw: String) -> [Stop]? {
        var stops: [Stop] = []
        for (i, entry) in raw.split(separator: ";", omittingEmptySubsequences: true).enumerated() {
            let parts = entry.split(separator: ":", omittingEmptySubsequences: false)
            guard parts.count == 4 else { return nil }
            let name = parts[0].trimmingCharacters(in: .whitespaces)
            let sizeScale = parts[1].split(separator: "@")
            guard sizeScale.count == 2, let scale = Double(sizeScale[1]), scale == 1 || scale == 2 else { return nil }
            let wh = sizeScale[0].split(separator: "x")
            guard wh.count == 2, let w = Double(wh[0]), let h = Double(wh[1]), (64...8192).contains(w), (64...8192).contains(h) else { return nil }
            guard let hz = Double(parts[2]), (0...500).contains(hz) else { return nil }
            let xy = parts[3].split(separator: ",")
            guard xy.count == 2, let x = Double(xy[0]), let y = Double(xy[1]), abs(x) <= 65_536, abs(y) <= 65_536 else { return nil }
            let display = DesktopDisplays.Display(id: UInt32(101 + i), uuid: "TEST-\(i + 1)", frame: CGRect(x: x, y: y, width: w, height: h),
                                                  refreshHz: hz > 0 ? hz : nil, name: name.isEmpty ? nil : name)
            stops.append(Stop(display: display, scale: CGFloat(scale)))
        }
        guard !stops.isEmpty, stops.count <= 16 else { return nil }
        return stops
    }
}

```

### Core Architecture Module: `Sources/SillHost/EncoderSlowState.swift`
```
import Foundation

/// Whether a hardware stream's session has settled in the encoder engine's slow state, and whether
/// the new session HEVCEncoder then gives the stream runs any faster. Pure (Foundation only):
/// HEVCEncoder keeps it under its lock and tells it about every frame the capture delivers, every
/// frame that comes back encoded (with its turnaround: hand-over to output) and when a new session
/// took over; it is checked on its own with swiftc against scripted streams in virtual time
/// (`Tests/checks/encoder-slowstate`, which CI runs).
///
/// The slow state (CLAUDE.md, "The 33 fps plateau"), measured alone on the engine at 3024×1964:
/// every fresh session started fast (9 ms a frame, then ~16 ms paced to 57 fps); about a second
/// into a quiet spell an isolated frame took 29 ms, and once motion resumed every frame did for as
/// long as it lasted (90 s of 90): 34 fps out of 57 captured, one frame inside at a time.
///
/// The rule: a session that has run fast (a frame back in under `slowTurnaround`) and now, over the
/// last `window` seconds, gets at least `minInputFPS` frames a second from the capture in each half
/// of the window while the median turnaround of what came back is at least `slowTurnaround` and at
/// least `slowFactor` times the fastest frame the session has returned, is replaced
/// (`Event.replace`), at most once per `minSpacing`. The factor keeps a session that is merely at
/// the engine's capacity near `slowTurnaround` (6880×2880 at 60 fps: 25.5 ms at the median, 24.65
/// at best) from being replaced for nothing, while the slow state is 1.8 times the paced fast
/// state (29 ms against 16) and 3.2 times a fresh session's 9. A session that never ran fast (a
/// frame size the engine is simply slow at) is never replaced.
///
/// The new session is timed on its frames after its first (a keyframe) while the motion that set
/// off the swap lasts (`inMotion`): the first frame handed over without it ends the timing, since
/// sparse frames make a session slow within about a second (seen in new sessions too: 29 ms a
/// frame 0.55 s after the picture stopped, and 15 ms once motion came back), so they say nothing
/// of how it keeps up with a stream. The verdict (`Event.judged`) comes at `judgeFrames` timed
/// frames, when the timing ends, or at the first frame back `judgeWithin` after the swap: the
/// median of those frames if there are at least `minJudged`, else none (the picture went still).
/// One no faster (its median at least `noFasterFraction` of the replaced session's: then the
/// engine is slow, as beside another app, not the session) ends the replacing for this stream
/// (`gaveUp`).
struct EncoderSlowState {
    static let window: CFTimeInterval = 2
    /// Frames a second from the capture: in each half of `window` for a replace, and in the second
    /// before a new session's frame went in for that frame to be timed.
    static let minInputFPS = 45
    static let slowTurnaround: CFTimeInterval = 0.025
    /// A median this many times the session's fastest frame or more is slow (and `slowTurnaround`).
    static let slowFactor = 1.5
    /// A new session whose median is at least this fraction of the replaced session's is no faster.
    static let noFasterFraction = 0.8
    /// A frame is timed only if the capture before its hand-over came within this of the one
    /// before it (and `minInputFPS` came in the second before).
    static let motionGap: CFTimeInterval = 0.1
    /// The fewest frames back in the window for its median to count.
    static let minReturns = 10
    /// At most one new session in this long (one that could not be made counts too).
    static let minSpacing: CFTimeInterval = 10
    /// A new session is judged on this many frames after its first, or on those back within
    /// `judgeWithin` of the swap (or before the motion ended) if there are at least `minJudged`.
    static let judgeFrames = 30
    static let judgeWithin: CFTimeInterval = 2
    static let minJudged = 5

    /// The session replaced, over the window that condemned it.
    struct Slow: Equatable {
        /// The median turnaround, in seconds.
        let turnaround: CFTimeInterval
        /// Frames captured, and frames back, a second.
        let inputFPS: Double
        let outputFPS: Double
    }

    /// How a new session's first frames went.
    struct Report: Equatable {
        let slow: Slow
        /// The median turnaround of the new session's frames timed in motion after its first; nil
        /// when fewer than `minJudged` were (the picture went still).
        let turnaround: CFTimeInterval?
        /// How many frames that median is of.
        let judged: Int
        /// The new session's first frame (a keyframe): its bytes, its own turnaround, and the time
        /// from the old session's last frame back to it (the stream's wait for a frame across the
        /// swap).
        let keyframeBytes: Int
        let firstTurnaround: CFTimeInterval
        let gap: CFTimeInterval
        /// No faster: the stream keeps this session and gets no other.
        var noFaster: Bool { turnaround.map { $0 >= EncoderSlowState.noFasterFraction * slow.turnaround } ?? false }
    }

    enum Event: Equatable {
        /// Make a new session: the next frame handed over goes into it (`swapped`).
        case replace(Slow)
        /// The new session's verdict, once.
        case judged(Report)
    }

    private struct Judging {
        let slow: Slow
        let swapAt: CFTimeInterval
        /// When the old session's last frame came back.
        let lastOldReturn: CFTimeInterval
        var first: (bytes: Int, turnaround: CFTimeInterval, at: CFTimeInterval)?
        /// The frames after the first timed while the motion lasted.
        var turnarounds: [CFTimeInterval] = []
        /// A frame after the first went in without motion: no later frame is timed.
        var motionEnded = false
    }

    private enum Phase {
        case watching
        /// A new session was asked for and has not taken over yet.
        case making(Slow)
        case judging(Judging)
    }

    private var phase = Phase.watching
    /// When the evidence about the current session began: the stream's start, or the verdict on
    /// the session that replaced its predecessor.
    private var watchingSince: CFTimeInterval
    /// When a new session last took over, or could not be made; -infinity for never.
    private var lastAttempt = -CFTimeInterval.infinity
    /// The fastest frame the current session has returned; +infinity before its first. It has run
    /// fast once this is under `slowTurnaround`.
    private var fastest = CFTimeInterval.infinity
    /// A new session was no faster: the stream keeps the one it has.
    private(set) var gaveUp = false
    /// Capture times, and the frames back (when, and their turnaround), within the last `window`.
    private var captures: [CFTimeInterval] = []
    private var returns: [(at: CFTimeInterval, turnaround: CFTimeInterval)] = []
    private var lastReturnAt = -CFTimeInterval.infinity

    init(now: CFTimeInterval) { watchingSince = now }

    /// The capture delivered a frame (a re-encode of the last frame is not one).
    mutating func captured(at now: CFTimeInterval) {
        captures.append(now)
        dropOld(now)
    }

    /// A frame came back encoded, `bytes` long, `turnaround` seconds after it was handed over.
    mutating func returned(turnaround: CFTimeInterval, bytes: Int, at now: CFTimeInterval) -> Event? {
        lastReturnAt = now
        returns.append((now, turnaround))
        dropOld(now)
        fastest = min(fastest, turnaround)
        switch phase {
        case .making:
            return nil
        case .judging(var j):
            guard let first = j.first else {
                j.first = (bytes, turnaround, now)
                phase = .judging(j)
                return nil
            }
            if !j.motionEnded {
                if inMotion(handedOverAt: now - turnaround) { j.turnarounds.append(turnaround) } else { j.motionEnded = true }
            }
            guard j.turnarounds.count >= Self.judgeFrames || j.motionEnded || now - j.swapAt >= Self.judgeWithin else {
                phase = .judging(j)
                return nil
            }
            let report = Report(slow: j.slow,
                                turnaround: j.turnarounds.count >= Self.minJudged ? Self.median(j.turnarounds) : nil,
                                judged: j.turnarounds.count, keyframeBytes: first.bytes,
                                firstTurnaround: first.turnaround, gap: first.at - j.lastOldReturn)
            if report.noFaster { gaveUp = true }
            phase = .watching
            watchingSince = now
            return .judged(report)
        case .watching:
            guard !gaveUp, fastest < Self.slowTurnaround, turnaround >= Self.slowTurnaround,
                  now - watchingSince >= Self.window, now - lastAttempt >= Self.minSpacing else { return nil }
            let half = Self.window / 2, need = Double(Self.minInputFPS) * half
            guard Double(inputs(after: now - half, through: now)) >= need,
                  Double(inputs(after: now - Self.window, through: now - half)) >= need,
                  returns.count >= Self.minReturns else { return nil }
            let median = Self.median(returns.map(\.turnaround))
            guard median >= max(Self.slowTurnaround, Self.slowFactor * fastest) else { return nil }
            let slow = Slow(turnaround: median, inputFPS: Double(captures.count) / Self.window,
                            outputFPS: Double(returns.count) / Self.window)
            phase = .making(slow)
            return .replace(slow)
        }
    }

    /// The next frame went into the new session.
    mutating func swapped(at now: CFTimeInterval) {
        guard case .making(let slow) = phase else { return }
        phase = .judging(Judging(slow: slow, swapAt: now, 
```

### Core Architecture Module: `Sources/SillMenuBar/DebugHooks.swift`
```
import AppKit
import SwiftUI
import SillHostCore
import StreamProtocol

/// Test hooks, read from the launch arguments like the iOS app's -SillLayout harness. Each does
/// nothing unless it is passed, so they stay in release builds, where the tests run.
///
///     --synthetic                              the Desktop is a test pattern and nothing is
///                                              advertised, as with the CLI (test clients connect
///                                              to the port in the "Status: Test Pattern Mode" line)
///     -SillLogFile <path>                      log file instead of ~/Library/Logs/Sill/Sill.log
///     -SillSetAfter '<s> key=value[,key=value][; <s> …]'
///                                              change settings s seconds after launch, exactly as
///                                              a control would (maxFPS, captureScale, bitrate,
///                                              awayBitrate, awayCaptureScale,
///                                              prioritizeSpeed, virtualDisplay, directWireless,
///                                              sendAudio, remoteAccess, remotePort, internetAccess,
///                                              shareClipboard, shareClipboardImages, offConsoleView, lockAfterSession,
///                                              lockSleepsDisplay, lockOnlyAfterAway, lockWait=5|30,
///                                              darkenScreen=off|away|any, darkenKeysLock,
///                                              darkenHidesPointer, darkenWait=5|30,
///                                              darkenCoversDrops, darkenVoiceOverLocks,
///                                              lockNotAfterUnlockHere, darkenSilencesSpeakers (the bare
///                                              binary only ever says what it would darken),
///                                              headlessDisplay, virtualDesktop,
///                                              virtualDesktopSize=device|main|WxH@S, virtualDesktopHz=0|30|60|120,
///                                              virtualDesktopApps, virtualDesktopWait=5|30,
///                                              remoteAddressName=host[:port],
///                                              updateCheck, showPairingWindowToScreenSharing=0|1,
///                                              requirePairing=0|1). Saved like any change
///                                              (requirePairing in the identity store: memory, or
///                                              SILL_TEST_REMOTE_DIR)
///     -requirePairing YES|NO                   Require pairing at launch, saved in the identity
///                                              store as the Devices pane saves it
///     -SillPairAfter <s>                       open a pairing window (Pair iPhone or iPad…) s
///                                              seconds after launch. With --synthetic and
///                                              SILL_TEST_REMOTE_DIR the link and the code are
///                                              also left there as pairing.url and pairing.code
///                                              (0600), never printed (the log copies stdout)
///     -SillCancelPairingAfter '<s>[; <s> …]'   close the pairing window as its Cancel does (a
///                                              window a device opened quiets its asker), s
///                                              seconds after launch
///     -SillUnpairAfter <s>                     remove every paired device s seconds after launch
///     -SillCableNoticeAfter <s>                show the notice for a device paired over the USB
///                                              cable (a sample one) s seconds after launch
///     -SillMenuAfter '<s>[; <s> …]'            print the status menu as menu.txt shows it, one
///                                              "SillMenuAfter <s> s: " line per line, s seconds
///                                              after launch (the "‹device› Wants to Pair",
///                                              older-device and "Devices Can’t Connect" items);
///                                              the macOS firewall is asked again first, as the
///                                              menu does when it opens, its answer shown by the
///                                              next print
///     -SillQuitAfter <s>                       Quit (NSApp.terminate) s seconds after launch
///     -SillUpdateFeed <url>                    the update check asks this feed instead of GitHub:
///                                              a feed on this Mac only (http or https to
///                                              127.0.0.1, ::1 or localhost; anything else is
///                                              ignored with one line). With it any http or https
///                                              release page counts, and test pattern mode checks
///     -SillUpdateNow 1                         one check right after the host starts, as Check Now
///     -SillUpdateVersion <v>                   the version the check compares (the bare binary has
///                                              none, so it never checks without this)
///     -SillUpdateInterval <s>                  the check's 24 hours become s seconds (the hour's
///                                              retry s/24, at least 1 s; the launch delay at most
///                                              s; no jitter)
///     -SillPrintMenuAfter <s>                  print the status menu as it would open (as menu.txt
///                                              draws it, "menu: " before each line) and Settings ›
///                                              General's update and firewall lines, s seconds after
///                                              launch
///     -SillSettingsAfter '<s> <tab>[; <s> <tab> …]'
///                                              open Settings on that tab s seconds after launch,
///                                              as the menu does, and 0.6 s later print the window's
///                                              frame, its pane's whole height and how much shows,
///                                              the visible frame it fits and the cap (issue #59).
///                                              A tab by its name or the start of one (remote,
///                                              general, virtual); close closes the window; report
///                                              prints it as it stands; end scrolls the pane to its
///                                              last row; height=<points> sets
///                                              -SillTestScreenHeight (0: the screen's own) and
///                                              posts the screens' change, as the Dock or a
///                                              display would
///     -SillTestScreenHeight <points>           the Settings window fits the top <points> of its
///                                              screen's visible frame, as if the screen were that
///                                              short with the Dock at its bottom
///     -SillSettingsShot <dir>                  each -SillSettingsAfter step also writes the window
///                                              (title bar, toolbar, pane) to <dir>/settings-<s>s-<tab>.png
///     -SillRenderPreviews <dir>                write the Settings panes (the Devices and Remote
///                                              Access panes in each of their states, General's
///                                              update section in each of its, General with the
///                                              macOS firewall's line and that line alone in each
///                                              of its verdicts), the pairing
///                                              window's states and the cable notice,
///                                              status cards, glyphs and menu.txt to <dir>, then
///                                              exit (no Screen Recording needed: views render
///                                              offscreen; no identity is loaded, no listener)
///
/// These are the bare SillMenuBar binary's (defaults domain "SillMenuBar"; delete it after). Sill.app
/// itself (`AppModel.bundled`: Sill's own code wherever it runs from, AppIdentity) ignores every
/// `-Sill…After` hook and `-requirePairing`, each with one line (docs/home-pairing-plan.md §6.6):
/// they open, answer or remove pairings, or change what the doors admit, and any process of this
/// user can start Sill.app, or a copy of it, with arguments, which then runs with Sill's Screen
/// Recording and Accessibility grants. `-SillTestScreenHeight` and
/// `-SillSettingsShot` go with `-SillSettingsAfter` and are ignored the same way: Sill.app has no
/// use for them. `--synthetic`, `-SillLogFile`,
/// `-SillRenderPreviews` and the update check's `-SillUpdateFeed`, `-SillUpdateNow`,
/// `-SillUpdateVersion` and `-SillUpdateInterval` stay: they bear on no door and no pairing (a feed
/// on this Mac only).
///
/// The bare binary (and any --synthetic run) never touches the login keychain: its identity lives
/// in SILL_TEST_REMOTE_DIR or in memory (AppModel.makeRemoteAccess).
///
/// The timers are run-loop Timers, never Tasks: NSApp.terminate may run a modal loop, which from
/// a Task would stall the main queue (see AppDelegate).
@MainActor
enum DebugHooks {
    /// Where the log file goes. Read before the app starts (main.swift).
    nonisolated static var logFileURL: URL {
        if let path = UserDefaults.standard.string(forKey: "SillLogFile"), !path.isEmpty {
            return URL(fileURLWithPath: (path as NSString).expandingTildeInPath)
        }
        let library = FileManager.def
```

### Core Architecture Module: `iOSClient/MacMenuState.swift`
```
import Foundation
import StreamProtocol

/// One connection's view of the Mac's menus (kinds 24, 25 and 27; docs/menu-bar-plan.md §7.2): the
/// top level the Mac last sent, the menus this device asked for and waits on, the choices it sent,
/// and when a wait has lasted too long. Pure logic (Foundation and StreamProtocol, no UIKit), so it
/// is checked on its own (Tests/checks/menu-state, with mutants). StreamClient owns one on the main
/// thread and runs the completions it hands back; MacMenuElements turns what it holds into menus.
///
/// Each open menu is one completion, known here by a key (a UIKit provider's), settled exactly once:
/// by the answer to its fetch, at once when nothing may be asked, by the timeout, or by the end of
/// the connection. A key leaves the state when it is settled.
///
/// The rules:
/// 1. Nothing before the first top level: until one has arrived, for all this device knows, the
///    Mac is an older one. A menu opened then (only ever after a tear-down) is "Not connected.".
/// 2. A top level replaces the one before. A new version settles every waiting fetch of another
///    version with "The menus changed. Open the menu again.".
/// 3. One fetch per menu: opening a menu whose fetch is waiting joins it (UIKit may ask a provider
///    more than once), and one kind 27 goes out. It carries the title the menu was shown under: the
///    Mac reads the menu only while the item at its id still has that title.
/// 4. An answer settles only the fetch with its token. An unknown token is dropped: a late answer
///    after its timeout.
/// 5. An answer whose version is not the fetch's settles it with "The menus changed…". A menu
///    whose row came from another version than the current one is settled so at once, unasked:
///    its id is a place in an older tree.
/// 6. Timeout: `expire` settles a fetch that has waited the caller's timeout (max(4 s, 4 × the
///    worst recent round trip)) with "‹Mac› didn’t answer. Open the menu again.".
/// 7. Stale (the Mac reports the app not answering): no menu is fetched, each settles with the
///    note alone; an answer that is stale shows its rows, every one disabled, under the note.
/// 8. Presses: never for a disabled row, never before a top level; while stale, refused here with
///    the note, unsent. A `pressed: false` answer is a refusal to tell the user; `pressed: true`
///    is nothing: the Mac shows the result.
/// 9. `reset` (every tear-down) settles every waiting completion with "Not connected." and
///    empties everything; `connectionReplaced` (a move's hand-over) settles the waiting fetches,
///    whose answers come on the connection the session left, and keeps the top level.
/// 10. `sections`: separators split the items into sections, leading, trailing and doubled ones
///    dropped; an item without a title is dropped; a mark "-" or "–" is mixed, any other mark on;
///    `more > 0` adds a last disabled row "‹n› more on the Mac"; no rows at all, no note and
///    nothing more gives one disabled row, "No items". A stale answer or a refusal carries its
///    note and no items, and shows the note alone.
/// 11. A menu of the top level asks by what it showed: UIKit rebuilds the iPad's bar lazily (at
///    the next key event or focus change, measured), so a bar menu can have been built from an
///    older top level than the current one, even another session's: versions start again at each
///    launch of the Mac's host, so a reconnect, or another Mac, can reach the version it was built
///    in with other menus. So its own id only while the current top level's menu there has its
///    title; else the id of the current top level's first menu with the same title (the old app's
///    File finds the new app's File); with no such menu, none (`barMenuID`).
///
/// What the Mac sends is cleaned here as any text from the Mac is (SafeText): titles to 100
/// characters, shortcuts to 16, notes to 300. The top level keeps at most 32 menus, each with an id
/// of one part (1–4 digits, no leading zero) that no earlier menu has: the iPad's bar gives each an
/// identifier made from its id, and two equal identifiers in one build throw.
struct MacMenuState: Equatable {
    /// One row of a menu as the device draws it.
    struct Row: Equatable {
        enum Kind: Equatable { case item, submenu, note }
        enum Mark: Equatable { case off, on, mixed }
        var kind: Kind
        /// The Mac's id ("2.9"); nil for a note.
        var id: String?
        var title: String
        /// The Mac's shortcut as text ("⇧⌘S"), shown as the row's subtitle, never a key command.
        var key: String?
        var enabled: Bool
        var mark: Mark
        /// The tree version the row was sent in: its fetch or its choice carries it, so the Mac
        /// refuses one from an older tree instead of acting on whatever sits at that place now.
        var version: Int?

        init(kind: Kind, id: String? = nil, title: String, key: String? = nil, enabled: Bool = true,
             mark: Mark = .off, version: Int? = nil) {
            self.kind = kind; self.id = id; self.title = title; self.key = key
            self.enabled = enabled; self.mark = mark; self.version = version
        }

        /// A disabled row of words: a note, "No items", "‹n› more on the Mac".
        static func note(_ text: String) -> Row { Row(kind: .note, title: text, enabled: false) }
    }

    typealias Section = [Row]

    /// What an opened menu gets: its sections (`more`: how many items the Mac left out), or words
    /// of the device's own (a timeout, the menus changed, not connected).
    enum Content: Equatable {
        case sections([Section], more: Int)
        case message(String)
    }

    /// A completion's key, and what it gets.
    struct Done: Equatable {
        let key: Int
        let content: Content
    }

    /// A choice that was not made: the warning, the announcement and the console line.
    struct Refusal: Equatable {
        let title: String
        let id: String
        let note: String
        /// The Mac refused it (a `pressed: false` answer); false: never sent (stale here).
        let byMac: Bool
        var announcement: String { "Couldn’t choose \(title). \(note)" }
    }

    /// What `fetch` makes of an opened menu.
    enum Fetch: Equatable {
        /// A kind 27 to send; the completion waits for its answer.
        case send(FetchMenu)
        /// A fetch of the same menu waits already; the completion waits with it.
        case joined
        /// Settled at once, nothing sent.
        case settled(Content)
    }

    /// What `press` makes of a chosen row.
    enum Press: Equatable {
        case send(PressMenuItem)
        case refused(Refusal)
    }

    /// The top level as the bar and the Menus button draw it: a change here rebuilds the bar and
    /// replaces the button's menu.
    struct Top: Equatable {
        var version: Int?
        var app: String?
        var menus: [Row]
        var stale: Bool
        var note: String?
    }

    static let changedNote = "The menus changed. Open the menu again."
    static let notConnected = "Not connected."
    static let noItems = "No items"
    static func noAnswer(mac: String) -> String { "\(mac.isEmpty ? "The Mac" : mac) didn’t answer. Open the menu again." }
    static func moreOnTheMac(_ count: Int) -> String { "\(count) more on the Mac" }
    static let maxMenus = 32
    static let titleLimit = 100, keyLimit = 16, noteLimit = 300
    /// Choices waiting for their answer, at most (each is answered, or the connection ends).
    static let maxChoices = 16

    private(set) var version: Int?
    private(set) var app: String?
    /// The top level, each a `.submenu` row, in the Mac's order.
    private(set) var menus: [Row] = []
    private(set) var stale = false
    private(set) var note: String?

    /// Whether the Menus button shows: menus, or a note to show (no Accessibility on the Mac).
    var hasMenus: Bool { !menus.isEmpty || note != nil }
    var top: Top { Top(version: version, app: app, menus: menus, stale: stale, note: note) }

    private struct Waiting: Equatable {
        let id: String
        let title: String
        let version: Int
        let token: Int
        var keys: [Int]
        let sentAt: Double
    }
    /// The fetches sent and not answered yet, oldest first.
    private var waiting: [Waiting] = []

    private struct Choice: Equatable {
        let token: Int
        let id: String
        let title: String
    }
    /// The choices sent and not answered yet, oldest first.
    private var choices: [Choice] = []

    /// When the oldest waiting fetch was sent: the timeout's next look.
    var oldestWait: Double? { waiting.map(\.sentAt).min() }
    /// The completions waiting, joined ones included.
    var waitingKeys: [Int] { waiting.flatMap(\.keys) }

    // MARK: From the Mac

    /// A kind 24: a top level (it has `menus`), or the answer to one of this device's fetches or
    /// choices (by `answering`). Returns the completions it settles, whether the top level changed,
    /// and a refused choice.
    mutating func receive(_ m: MacMenu, now: Double) -> (done: [Done], topChanged: Bool, refusal: Refusal?) {
        if let items = m.menus {
            // Every kind 24 has its version; a top level without one says nothing this device can use.
            guard let v = m.version else { return ([], false, nil) }
            let before = top
            version = v
            app = Self.clean(m.app, limit: SafeText.labelLimit)
            stale = m.stale == true
            note = Self.clean(m.note, limit: Self.noteLimit)
            if stale, note == nil { note = "\(app ?? "The app") isn’t responding." }
            menus = Self.topRows(items, version: v)
            // Rule 2: what was asked of another tree is answered here.
            var done: [Done] = []
            waiting.removeAll { w in
                guard w.version != vers
```

### Core Architecture Module: `Package.swift`
```
// swift-tools-version:5.9
import PackageDescription

let package = Package(
    name: "Sill",
    platforms: [.macOS(.v14), .iOS(.v17)],
    products: [
        .library(name: "StreamProtocol", targets: ["StreamProtocol"]),
        // The sound's code both apps share: AAC-ELD's encoder and decoder, the packetizer and the
        // playout. The iOS project links it beside StreamProtocol; SillHostCore depends on it.
        .library(name: "SillAudio", targets: ["SillAudio"]),
        // The CLI keeps the product name SillHost, so `swift run -c release SillHost …` and
        // .build/release/SillHost are what they always were.
        .executable(name: "SillHost", targets: ["SillHostCLI"]),
        // Sill.app's executable. Scripts/make-app.sh wraps it into the bundle and signs it.
        .executable(name: "SillMenuBar", targets: ["SillMenuBar"]),
        // No product for SillHostCore: the iOS project links this package and must never see it.
    ],
    targets: [
        .target(name: "StreamProtocol"),
        // AudioToolbox and Foundation only, and nothing of the wire, so the checks and the sound's
        // harness compile its files as they are (Tests/checks/audio-*, Scripts/audio).
        .target(name: "SillAudio"),
        // The Mac host itself (capture, encode, network, input, virtual display), shared by the CLI
        // and the menu bar app; they reach it through `package` access. The folder keeps its old
        // name (Sources/SillHost) so the paths in the docs and the VirtualDisplayProbe symlink to
        // ../SillHost/VirtualDisplay.swift stay valid.
        .target(name: "SillHostCore", dependencies: ["StreamProtocol", "SillAudio"], path: "Sources/SillHost"),
        // The command-line host: flags, the run loop, the Terminal permission hint.
        .executableTarget(name: "SillHostCLI", dependencies: ["SillHostCore", "StreamProtocol"]),
        // The menu bar app: status item, Settings and Log windows (AppKit lifecycle, SwiftUI panes).
        .executableTarget(name: "SillMenuBar", dependencies: ["SillHostCore", "StreamProtocol"]),
        // Milestone 3 spike: virtual display + window move + capture. Its VirtualDisplay.swift
        // is a symlink to the host's copy. Not shipped.
        .executableTarget(name: "CaptureProbe"),
        .executableTarget(name: "VirtualDisplayProbe"),
        // Step 0 of docs/pencil-pressure-plan.md: posts test strokes of synthesized tablet events
        // (PenEvents), to see whether drawing apps take their pressure and tilt. Posts to the Mac
        // only with --post-to-this-mac. Not shipped.
        .executableTarget(name: "PenProbe", dependencies: ["SillHostCore"]),
    ]
)

```

### Core Architecture Module: `Scripts/asc.swift`
```
// App Store Connect's API for TestFlight builds, as the nightly workflow (.github/workflows/nightly.yml)
// and `Scripts/release-ios.sh --whats-new` use it (docs/release-checklist.md, "Nightlies"): wait for an
// uploaded build to be processed, give it What to Test, add it to TestFlight's groups, and submit it
// for Beta App Review when it goes to the public beta group. Foundation and CryptoKit only.
//
//   swiftc -O -o .build/asc/asc Scripts/asc.swift     (or run it as a script: swift Scripts/asc.swift …)
//   asc groups      --key-file F --key-id ID --issuer ID
//       lists the app's TestFlight groups: internal or external, automatic distribution, public link.
//       Reads only.
//   asc build-state --key-file F --key-id ID --issuer ID --version 0.6.0 --build 983
//       prints one word on stdout: missing (App Store Connect lists no such build yet), PROCESSING,
//       VALID, FAILED or INVALID. Reads only.
//   asc whats-new   --key-file F --key-id ID --issuer ID --version 0.6.0 --build 983 --whats-new FILE
//       waits for the build to be processed, then gives it FILE as What to Test (English, U.S.),
//       replacing what it had.
//   asc distribute  --key-file F --key-id ID --issuer ID --version 0.6.0 --build 983 --whats-new FILE
//                   [--replace-whats-new] [--public-beta [--public-beta-group NAME]]
//       the same, but FILE only for a build with no What to Test yet (below), then the build goes to
//       every internal group, and with --public-beta to the public beta group too, and to Beta App
//       Review when TestFlight asks for that.
//
// Options for all four:
//   --bundle-id ID        the app, by default me.saffer.sill
//   --wait-minutes N      how long to wait for processing (default 90; App Store Connect usually takes
//                         5 to 40 minutes)
//   --poll-seconds N      how often to look meanwhile (default 60)
//   --retry-seconds N     the first wait before trying a request again after a 429, a 5xx or no answer
//                         (default 5; then 3 and 6 times that; tests give 0)
//   --api-base URL        https://api.appstoreconnect.apple.com, the default, or a stand-in on this Mac
//                         for tests (http or https on 127.0.0.1, localhost or [::1]): the token goes to
//                         no other host, and a next-page link to another host is not followed.
//
// The groups, in `distribute`:
// - Every internal group (App Store Connect users only, no review) gets the build. One with automatic
//   distribution ("access to all builds") gets every processed build by itself and is left alone.
// - The public beta group is the external group with the public link on (or the one named with
//   --public-beta-group). It gets the build only with --public-beta, which is refused unless the
//   environment also says SILL_NIGHTLY_PUBLIC_BETA=true: the nightly workflow passes both only while
//   the repository variable of that name is true (Noah, 2026-10-29: "hold off on giving the testflight
//   build to public beta until I try it out in Insiders first tomorrow"). Without both, no external
//   group is ever touched and nothing goes to Beta App Review.
// - Beta App Review: only right after the build went to that external group, and only when TestFlight
//   says it waits for a submission (externalBuildState READY_FOR_BETA_SUBMISSION). The first build of a
//   version is reviewed in full; a later build of the same version is submitted the same way and
//   usually approved within minutes. A build already in review or approved is left as it is.
//
// What to Test, in `distribute`: a build that has some already, in any language, keeps it, and FILE
// is sent only to a build with none (no localization, or only empty ones), unless --replace-whats-new
// asks for FILE whatever the build has. The nightly asks for that only for a build its own run
// uploaded; one it finds in App Store Connect already (uploaded by hand with its own text, or by an
// earlier run of the same night) keeps what it has (2026-11-09: build 1304, uploaded by hand with its
// What to Test, had it replaced by that night's notes). `whats-new` always replaces: it is how a
// build's text is set or put back by hand.
//
// The token: an ES256 JWT (header alg ES256, kid the Key ID, typ JWT; claims iss the Issuer ID, iat,
// exp 15 minutes later, aud appstoreconnect-v1; App Store Connect refuses more than 20 minutes) signed
// with the .p8 key, made again every 10 minutes during a long wait. It goes only into the
// Authorization header of requests to the API base above; it is never printed, logged or written to a
// file, and neither is the key. Redirects are not followed.
//
// Exit status: 0 done; 1 App Store Connect refused a request, the build failed processing, or the wait
// ran out; 2 a usage error (a missing or malformed option, a key file that isn't a key, --public-beta
// without SILL_NIGHTLY_PUBLIC_BETA=true).
import CryptoKit
import Foundation

setvbuf(stdout, nil, _IOLBF, 0)   // progress lines during a long wait show as they happen in a pipe

let environment = ProcessInfo.processInfo.environment
let inActions = environment["GITHUB_ACTIONS"] == "true"
let usageText = """
    usage: asc groups      --key-file F --key-id ID --issuer ID [--bundle-id ID]
           asc build-state --key-file F --key-id ID --issuer ID --version V --build N
           asc whats-new   --key-file F --key-id ID --issuer ID --version V --build N --whats-new FILE
           asc distribute  --key-file F --key-id ID --issuer ID --version V --build N --whats-new FILE
                           [--replace-whats-new] [--public-beta [--public-beta-group NAME]]
           [--wait-minutes 90] [--poll-seconds 60] [--retry-seconds 5] [--api-base URL]
    Scripts/asc.swift's header says what each does; docs/release-checklist.md, "Nightlies".
    """

// MARK: - Output

/// A GitHub Actions annotation's message: a %, a carriage return or a newline would otherwise end it
/// or start a command of its own.
func annotation(_ text: String) -> String {
    text.replacingOccurrences(of: "%", with: "%25").replacingOccurrences(of: "\r", with: "%0D")
        .replacingOccurrences(of: "\n", with: "%0A")
}

func say(_ text: String) { print(text) }

func warn(_ text: String) {
    let line = inActions ? "::warning::\(annotation(text))" : "warning: \(text)"
    FileHandle.standardError.write(Data((line + "\n").utf8))
}

func fail(_ text: String, status: Int32 = 1) -> Never {
    let line = inActions ? "::error::\(annotation(text))" : "error: \(text)"
    FileHandle.standardError.write(Data((line + "\n").utf8))
    exit(status)
}

/// Text from App Store Connect, made safe to print on one line: control characters (newlines among
/// them, which in a GitHub log could start a workflow command) become spaces, and it is cut at 300.
func clean(_ text: String) -> String {
    let scalars = text.unicodeScalars.map { CharacterSet.controlCharacters.contains($0) ? " " : Character($0) }
    let joined = String(scalars).split(separator: " ", omittingEmptySubsequences: true).joined(separator: " ")
    return joined.count > 300 ? String(joined.prefix(300)) + "…" : joined
}

// MARK: - Options

struct Options {
    var command = ""
    var keyFile = ""
    var keyID = ""
    var issuer = ""
    var bundleID = "me.saffer.sill"
    var version = ""
    var build = ""
    var whatsNewFile = ""
    var replaceWhatsNew = false
    var publicBeta = false
    var publicBetaGroup: String?
    var waitMinutes = 90.0
    var pollSeconds = 60.0
    var retrySeconds = 5.0
    var apiBase = "https://api.appstoreconnect.apple.com"
}

func usageError(_ text: String) -> Never {
    FileHandle.standardError.write(Data("error: \(text)\n\(usageText)\n".utf8))
    exit(2)
}

func parseOptions(_ arguments: [String]) -> Options {
    var options = Options()
    var rest = arguments[...]
    guard let command = rest.popFirst() else { usageError("no command") }
    if command == "-h" || command == "--help" { print(usageText); exit(0) }
    guard ["groups", "build-state", "whats-new", "distribute"].contains(command) else {
        usageError("unknown command '\(clean(command))'")
    }
    options.command = command
    func number(_ name: String, _ text: String) -> Double {
        guard let value = Double(text), value.isFinite, value >= 0 else { usageError("\(name) takes a number, not '\(clean(text))'") }
        return value
    }
    while let argument = rest.popFirst() {
        var name = argument
        var value: String?
        if argument.hasPrefix("--"), let equals = argument.firstIndex(of: "=") {
            name = String(argument[..<equals])
            value = String(argument[argument.index(after: equals)...])
        }
        if name == "--public-beta" {
            if value != nil { usageError("--public-beta takes no value") }
            options.publicBeta = true
            continue
        }
        if name == "--replace-whats-new" {
            if value != nil { usageError("--replace-whats-new takes no value") }
            options.replaceWhatsNew = true
            continue
        }
        if name == "-h" || name == "--help" { print(usageText); exit(0) }
        let flags = ["--key-file", "--key-id", "--issuer", "--bundle-id", "--version", "--build", "--whats-new",
                     "--public-beta-group", "--wait-minutes", "--poll-seconds", "--retry-seconds", "--api-base"]
        guard flags.contains(name) else { usageError("unknown option '\(clean(argument))'") }
        if value == nil {
            guard let next = rest.popFirst() else { usageError("\(name) needs a value") }
            value = next
        }
        let text = value ?? ""
        switch name {
        case "--key-file": options.keyFile = text
        case "--key-id": options.keyID = text
        case "--issuer": options.issuer = text
        case "--bundle-id": options.bundleID = text
        case "--version": options.version = text
       
```

### Core Architecture Module: `Scripts/audio/main.swift`
```
import Foundation
import Network
import StreamProtocol

// The encoder-free sound harness's host (docs/audio-plan.md §11, H5–H8, H12; Scripts/audio/run.sh says
// how the harness runs): the real StreamServer.swift and the sound's host files (AudioPipeline,
// AudioSourceRule, SyntheticAudio, TestTone, with SillAudio's), built by build.sh from the working tree,
// fed FAKE frames of chosen sizes by a timer, and the real test tone through the real pipeline and send
// path. Nothing here touches VideoToolbox, ScreenCaptureKit, CoreMedia or AVFoundation, and build.sh
// refuses a binary that links any of them: no picture is encoded, no sound captured, nothing played.
//
// What it stands in for, from StreamCoordinator: the catalog on connect (a window list, the settings,
// icons, the app list, the cursor) and a keyframe request; the encoder (one frame per 1/fps, a keyframe
// when asked and every gop seconds, parameter sets before each keyframe), as Scripts/pacing/main.swift
// does; and the sound's rule: while Send Audio is on (--audio) and a device plays it, the test tone
// (AudioKey.test), else none, with the coordinator's reasons.
//
// Two doors, on 127.0.0.1 alone: the home door (plain TCP, each connection served as a home client
// from this Mac, as the home door registers one) and the remote door (RemoteTLS's TLS 1.3, any client
// key, served as a remote session; --plain-remote: the same without TLS). StreamServer's own
// listener, which takes connections on every interface, is never started.
//
// usage: Harness [--seconds S] [--fps N] [--kf BYTES] [--delta BYTES] [--gop S] [--audio]
//                [--switch-at T] [--audio-at T:on|off,…] [--plain-remote] [--log PATH]
// --switch-at: at T seconds the sound's source changes to a second tone (660 Hz; AudioKey.app, pid 1,
//   "Second Tone"): a new epoch, as another app's window would be.
// --audio-at: Send Audio turned on or off at T seconds (a device's or the Mac's change).
// SILL_TEST_AUDIO_CHUNK and SILL_TEST_AUDIO_PAUSE reach the tone as they do on a synthetic host.

setvbuf(stdout, nil, _IOLBF, 0)

var args = CommandLine.arguments.dropFirst()
func value(_ name: String, _ fallback: String) -> String {
    if let i = args.firstIndex(of: name), args.index(after: i) < args.endIndex { return args[args.index(after: i)] }
    return fallback
}
let seconds = Double(value("--seconds", "60"))!
let fps = Int(value("--fps", "60"))!
let keyBytes = Int(value("--kf", "300000"))!
let deltaBytes = Int(value("--delta", "30000"))!
let gop = Double(value("--gop", "4"))!
let switchAt = Double(value("--switch-at", "-1"))!
let plainRemote = args.contains("--plain-remote")
let logPath = value("--log", "")
var sendAudio = args.contains("--audio")
let audioAt: [(t: Double, on: Bool)] = value("--audio-at", "").split(separator: ",").compactMap {
    let p = $0.split(separator: ":"); guard p.count == 2, let t = Double(p[0]) else { return nil }
    return (t, p[1] == "on")
}
if !logPath.isEmpty { HostLog.shared.configure(keepLines: 0, fileURL: URL(fileURLWithPath: logPath)) }

// MARK: - The fake encoder (Scripts/pacing/main.swift's, cut to what the sound's gates need)

final class FakeEncoder {
    private let lock = NSLock()
    private var forced = true
    private var sinceKey = 0
    func requestKeyframe() { lock.lock(); forced = true; lock.unlock() }
    func next() -> (key: Bool, size: Int) {
        lock.lock(); defer { lock.unlock() }
        let key = forced || sinceKey >= Int(Double(fps) * gop)
        if key { forced = false; sinceKey = 0 } else { sinceKey += 1 }
        return (key, key ? keyBytes : deltaBytes)
    }
}
let encoder = FakeEncoder()
let server = try StreamServer(advertise: false)
let psPayload = ParameterSets(nalUnitHeaderLength: 4, sets: [Data(count: 24), Data(count: 40), Data(count: 8)]).encoded()

// MARK: - The sound, as the coordinator runs it

let audio = AudioPipeline()
audio.onFormat = { data, epoch in server.broadcastAudio(format: data, epoch: epoch) }
audio.onPackets = { data, epoch in server.broadcastAudio(packets: data, epoch: epoch) }
var listeners = 0
var second = false   // the source switched to the second tone
@MainActor func follow() {
    let (key, reason): (AudioKey, String)
    if !sendAudio { (key, reason) = (.none, "Send Audio is off") }
    else if listeners == 0 { (key, reason) = (.none, "no connected device plays sound") }
    else { (key, reason) = (second ? .app(pid: 1, name: "Second Tone") : .test, "") }
    audio.follow(key, reason: reason) { key in
        switch key {
        case .test:
            return .source(SyntheticAudio(queue: audio.queue), line: "Audio: a test tone (440 Hz at -30 dBFS, a click at each second).")
        case .app:
            return .source(SyntheticAudio(queue: audio.queue, pitch: 660), line: "Audio: a second test tone (660 Hz, a click at each second).")
        default:
            return .failed("no source")
        }
    }
}
server.onAudioListenersChanged = { n in Task { @MainActor in listeners = n; follow() } }
// A tone that failed or ended by itself (SILL_TEST_AUDIO_END) is asked for again, as the coordinator does.
audio.onRetry = { follow() }

server.onKeyframeNeeded = { encoder.requestKeyframe() }
server.onClientCountChanged = { n in Stats.shared.activeClients = n }
server.onClientConnected = { connection, _, _ in
    DispatchQueue.main.async {
        let now = Date().timeIntervalSince1970
        print("Catalog → \(connection.endpoint): 11 windows, 20 icons, 119 apps")
        server.send(StreamMessage(kind: .windowList, timestamp: now, isKeyframe: false, payload: Data(count: 3000)), to: connection)
        server.send(StreamMessage(kind: .hostSettings, timestamp: now, isKeyframe: false, payload: Data(count: 400)), to: connection)
        for _ in 0..<20 {
            server.send(StreamMessage(kind: .appIcon, timestamp: now, isKeyframe: false, payload: Data(count: 6000)), to: connection)
        }
        server.send(StreamMessage(kind: .appList, timestamp: now, isKeyframe: false, payload: Data(count: 20000)), to: connection)
        server.send(StreamMessage(kind: .cursorShape, timestamp: now, isKeyframe: false, payload: Data(count: 2000)), to: connection)
        encoder.requestKeyframe()
    }
}

// MARK: - The doors, on loopback only

func door(_ name: String, _ params: NWParameters, route: ClientRoute) throws -> NWListener {
    params.requiredLocalEndpoint = .hostPort(host: "127.0.0.1", port: .any)
    let l = try NWListener(using: params)
    l.stateUpdateHandler = { state in
        if case .ready = state { print("\(name) door listening on port \(l.port!.rawValue)") }
        if case .failed(let e) = state { print("\(name) door failed: \(e)"); exit(1) }
    }
    l.newConnectionHandler = { c in
        c.stateUpdateHandler = { state in
            switch state {
            case .ready:
                server.serve(c, route: route, hello: nil)   // the device's hello reaches `took` in the receive loop
                print("\(name) client connected: \(c.endpoint)")
            case .failed:
                c.cancel()
            default: break
            }
        }
        c.start(queue: server.queue)
    }
    l.start(queue: server.queue)
    return l
}
let homeParams = NWParameters(tls: nil, tcp: RemoteTLS.tcpOptions(dialing: false))
homeParams.serviceClass = .interactiveVideo
let home = try door("Home", homeParams, route: .home(.loopback, peer: nil))
let remoteParams: NWParameters
if plainRemote {
    remoteParams = NWParameters(tls: nil, tcp: RemoteTLS.tcpOptions(dialing: false))
    remoteParams.serviceClass = .interactiveVideo
} else {
    guard let key = RemoteKey.generate(), let identity = RemoteIdentity(privateKey: key) else { fatalError("no identity") }
    let tls = RemoteTLS.options(identity: identity.tls, role: .server, queue: server.queue) { _, _ in true }
    remoteParams = RemoteTLS.parameters(tls: tls, dialing: false)
}
let remote = try door("Remote", remoteParams, route: .remote(origin: .vpn, label: "through Tailscale", fingerprint: Data([1, 2, 3]), name: "harness"))
server.setStreaming(true)

// MARK: - Frames, the schedule, the end

let captureQueue = DispatchQueue(label: "harness.capture", qos: .userInteractive)
let started = Date()
let frameTimer = DispatchSource.makeTimerSource(queue: captureQueue)
frameTimer.schedule(deadline: .now() + 0.5, repeating: 1.0 / Double(fps), leeway: .milliseconds(1))
frameTimer.setEventHandler {
    let (key, size) = encoder.next()
    Stats.shared.bump("cap.complete")
    Stats.shared.bump("enc.out")
    let now = Date().timeIntervalSince1970
    if key { server.broadcast(StreamMessage(kind: .parameterSets, timestamp: now, isKeyframe: true, payload: psPayload)) }
    server.broadcast(StreamMessage(kind: .frame, timestamp: now, isKeyframe: key, payload: Data(count: size)))
}
frameTimer.resume()

if switchAt >= 0 {
    DispatchQueue.main.asyncAfter(deadline: .now() + switchAt) {
        Task { @MainActor in
            print("Switch: the sound's source is now the second tone")
            second = true
            follow()
        }
    }
}
for (t, on) in audioAt {
    DispatchQueue.main.asyncAfter(deadline: .now() + t) {
        Task { @MainActor in
            print("Settings: send audio \(sendAudio ? "on" : "off") → \(on ? "on" : "off")")
            sendAudio = on
            follow()
        }
    }
}

DispatchQueue.main.async { Stats.shared.startPrinting() }
DispatchQueue.main.asyncAfter(deadline: .now() + seconds) {
    print("Harness done after \(Int(seconds)) s.")
    exit(0)
}
print("Harness: keyframe \(keyBytes) B, delta \(deltaBytes) B, \(fps) fps, gop \(gop) s, Send Audio \(sendAudio ? "on" : "off")")
_ = (home, remote)
dispatchMain()

```

### Core Architecture Module: `Scripts/audio/run.py`
```
#!/usr/bin/env python3
"""One run of the encoder-free sound harness: its host (build.sh's) → a relay or none → audiocheck, all
on 127.0.0.1, for SECONDS. run.sh runs the gates; this is one of them.
usage: run.py NAME SECONDS [host args...] -- [relay args...] -- [device args...]
Env: DOOR=Home (default) or Remote, the host's door audiocheck dials (Remote adds --tls unless the host
was given --plain-remote); RELAY=none (default), bottleneck (Scripts/pacing/bottleneck.py) or sillrelay
(Scripts/sillrelay.py) on the path; HOSTENV="K=V;K=V" for the host's environment (SILL_TEST_AUDIO_*);
AUDIO_RUNS, where NAME.host.txt, NAME.relay.txt and NAME.device.txt go (default .build/audio/runs).
Every process is started in its own session and killed by PID at the end: none is left running. The
host's CPU (ps, once a second) goes to NAME.cpu.txt."""
import os, queue, re, signal, subprocess, sys, threading, time

HERE = os.path.dirname(os.path.abspath(__file__))
ROOT = os.path.abspath(os.path.join(HERE, "..", ".."))
OUT = os.path.join(ROOT, ".build", "audio")
RUNS = os.environ.get("AUDIO_RUNS") or os.path.join(OUT, "runs")
os.makedirs(RUNS, exist_ok=True)
name, seconds = sys.argv[1], float(sys.argv[2])
parts = [[]]
for a in sys.argv[3:]:
    if a == "--": parts.append([])
    else: parts[-1].append(a)
while len(parts) < 3: parts.append([])
host_args, relay_args, dev_args = parts
binary = os.path.join(OUT, "host", ".build", "release", "Harness")
checker = os.path.join(OUT, "audiocheck")
for b in (binary, checker):
    if not os.path.exists(b): sys.exit(f"run.py: no {b}: run Scripts/audio/build.sh first")
env = dict(os.environ)
for kv in os.environ.get("HOSTENV", "").split(";"):
    if "=" in kv:
        k, v = kv.split("=", 1); env[k] = v
path = lambda suffix: os.path.join(RUNS, f"{name}.{suffix}")
procs = []

def start(cmd, **kw):
    p = subprocess.Popen(cmd, start_new_session=True, **kw)
    procs.append(p)
    return p

def stop_all():
    for p in reversed(procs):
        if p.poll() is None:
            p.terminate()
            try: p.wait(timeout=3)
            except subprocess.TimeoutExpired:
                p.kill(); p.wait()

def follow(p, sink):
    lines = queue.Queue()
    def drain():
        for line in p.stdout:
            sink.write(line); sink.flush(); lines.put(line)
    threading.Thread(target=drain, daemon=True).start()
    return lines

def wait_for(lines, pattern, what, limit=20):
    deadline = time.time() + limit
    while time.time() < deadline:
        try: line = lines.get(timeout=max(0.01, deadline - time.time()))
        except queue.Empty: break
        m = re.search(pattern, line)
        if m: return int(m.group(1))
    stop_all()
    sys.exit(f"run.py {name}: no {what}")

signal.signal(signal.SIGTERM, lambda *_: sys.exit(143))
try:
    host_out = open(path("host.txt"), "w")
    host = start([binary, "--seconds", str(seconds + 6)] + host_args, stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True, env=env)
    door = os.environ.get("DOOR", "Home")
    lines = follow(host, host_out)
    port = wait_for(lines, door + r" door listening on port (\d+)", f"{door.lower()} door")
    relay = os.environ.get("RELAY", "none")
    if relay != "none":
        relay_py = {"bottleneck": os.path.join(ROOT, "Scripts", "pacing", "bottleneck.py"),
                    "sillrelay": os.path.join(ROOT, "Scripts", "sillrelay.py")}[relay]
        relay_out = open(path("relay.txt"), "w")
        r = start([sys.executable, relay_py, "--listen", "0", "--to", f"127.0.0.1:{port}"] + relay_args,
                  stdout=subprocess.PIPE, stderr=subprocess.STDOUT, text=True)
        port = wait_for(follow(r, relay_out), r"listening on 127\.0\.0\.1:(\d+)", "relay")
    tls = ["--tls"] if door == "Remote" and "--plain-remote" not in host_args else []
    cpu = open(path("cpu.txt"), "w")
    # DEVICES=N: N audiochecks at once (the second and later a second apart), NAME.device.txt, NAME.device2.txt…
    devices = []
    for i in range(int(os.environ.get("DEVICES", "1"))):
        if i: time.sleep(1)
        dev_out = open(path("device.txt" if i == 0 else f"device{i + 1}.txt"), "w")
        devices.append(start([checker, "127.0.0.1", str(port), str(seconds - i)] + tls + dev_args + ["--label", f"audiocheck{'' if i == 0 else i + 1}"],
                             stdout=dev_out, stderr=subprocess.STDOUT))
    end = time.time() + seconds + 10
    while any(d.poll() is None for d in devices) and time.time() < end:
        r = subprocess.run(["/bin/ps", "-o", "%cpu=", "-p", str(host.pid)], capture_output=True, text=True)
        cpu.write(f"{time.time():.1f} {r.stdout.strip()}\n"); cpu.flush()
        time.sleep(1)
finally:
    stop_all()
# A device that never reached the host (audiocheck exits 3) means the run could not run.
codes = [d.returncode for d in devices]
if any(c == 3 for c in codes):
    sys.exit(f"run.py {name}: a device never reached the host (exit {codes})")

```

### Core Architecture Module: `Scripts/audio/summarize.py`
```
#!/usr/bin/env python3
"""The sound harness's table and gates (docs/audio-plan.md §11): each run's numbers, from the host's
lines (its [1s] stats: net.sent, net.dropped, net.waitKey and the aud.* keys), the devices' AUDIOCHECK
lines and per-second lines, and the host's CPU; then each gate run.sh names for it.
usage: summarize.py RUNSDIR CASE:GATE [CASE:GATE ...]
Exit status: the number of gates that failed."""
import os, re, statistics, sys

runs = sys.argv[1]

def read(name, suffix):
    p = os.path.join(runs, f"{name}.{suffix}")
    return open(p).read() if os.path.exists(p) else ""

def host(name):
    text = read(name, "host.txt")
    seconds = []
    for line in text.splitlines():
        if not line.startswith("[1s]"): continue
        body = line[5:].split(" · ")[0]
        seconds.append({k: int(v) for k, v in re.findall(r"([a-zA-Z.]+) (\d+)", body)})
    total = lambda k: sum(s.get(k, 0) for s in seconds)
    return {"seconds": seconds, "total": total, "text": text,
            "evicted": bool(re.search(r"silent for|not draining", text))}

def device(name, suffix="device.txt"):
    text = read(name, suffix)
    m = re.search(r"AUDIOCHECK .*", text)
    d = {"text": text, "line": m.group(0) if m else ""}
    line = d["line"]
    def num(pattern, cast=float, default=None):
        mm = re.search(pattern, line)
        return cast(mm.group(1)) if mm and mm.group(1) != "–" else default
    d["frames"] = num(r"frames=(\d+)", int, 0)
    d["packets"] = num(r"packets=(\d+)", int, 0)
    d["rate"] = num(r"\(([\d.]+)/s\)", float, 0.0)
    d["formats"] = num(r"formats=(\d+)", int, 0)
    d["epochs"] = re.search(r"epochs=\[([^\]]*)\]", line).group(1) if "epochs=" in line else ""
    d["starts"] = num(r"segmentStarts=(\d+)", int, 0)
    d["gaps"] = num(r"seqGaps=(\d+)", int, 0)
    d["orphans"] = num(r"orphans=(\d+)", int, 0)
    d["failures"] = num(r"decodeFailures=(\d+)", int, 0)
    d["clicks"] = num(r"clicks=(\d+)", int, 0)
    d["within"] = num(r"within1ms=(\d+)", int, 0)
    d["fage"] = [num(r"frameAge p50 ([\d.–]+)"), num(r"frameAge p50 [\d.–]+ p95 ([\d.–]+)"), num(r"frameAge p50 [\d.–]+ p95 [\d.–]+ max ([\d.–]+)")]
    d["aage"] = [num(r"packetAge p50 ([\d.–]+)"), num(r"packetAge p50 [\d.–]+ p95 ([\d.–]+)"), num(r"packetAge p50 [\d.–]+ p95 [\d.–]+ max ([\d.–]+)")]
    d["closed"] = "closed the connection" in text
    # The playout model on these arrivals (Sources/SillAudio/AudioPlayout.swift, with an ideal output).
    for key in ("placed", "late", "lateAfter2", "jumps", "jumpsAfter3", "joins", "dups"):
        d["m_" + key] = num(r"model: .*?\b" + key + r"=(\d+)", int, None)
    for key in ("coverMax", "coverMaxAfter3", "needMax"):
        d["m_" + key] = num(r"model: .*?\b" + key + r"=([\d.–]+)", float, None)
    # Per second: (t, frames, frame age median, frame age max, packets, packet age median, packet age max)
    per = []
    for m in re.finditer(r"^t=(\d+) frames=(\d+) fage=([\d.–]+)/([\d.–]+) aud=(\d+) aage=([\d.–]+)/([\d.–]+)", text, re.M):
        f = lambda x: None if x == "–" else float(x)
        per.append((int(m.group(1)), int(m.group(2)), f(m.group(3)), f(m.group(4)), int(m.group(5)), f(m.group(6)), f(m.group(7))))
    d["per"] = per
    return d

def cpu(name):
    vals = []
    for line in read(name, "cpu.txt").splitlines()[3:]:   # past the connect
        parts = line.split()
        if len(parts) == 2:
            try: vals.append(float(parts[1]))
            except ValueError: pass
    return statistics.mean(vals) if vals else float("nan")

failed = 0
def gate(ok, what):
    global failed
    print(f"    {'PASS' if ok else 'FAIL'} {what}")
    if not ok: failed += 1

def row(name):
    h, d = host(name), device(name)
    secs = max(1, len(h["seconds"]))
    print(f"  {name:12} net.sent {h['total']('net.sent'):6} net.dropped {h['total']('net.dropped'):5} net.waitKey {h['total']('net.waitKey'):5} "
          f"aud.out {h['total']('aud.out'):6} aud.sent {h['total']('aud.sent'):6} aud.drop {h['total']('aud.drop'):4} aud.gap {h['total']('aud.gap'):3} "
          f"cpu {cpu(name):5.1f}%")
    print(f"               device: frames {d['frames']} fage {d['fage']} ms; packets {d['packets']} ({d['rate']}/s) aage {d['aage']} ms; "
          f"formats {d['formats']} epochs [{d['epochs']}] starts {d['starts']} gaps {d['gaps']} orphans {d['orphans']} clicks {d['within']}/{d['clicks']}")
    if d.get("m_placed") is not None:
        print(f"               model: placed {d['m_placed']} late {d['m_late']} (after 2 s {d['m_lateAfter2']}) jumps {d['m_jumps']} "
              f"(after 3 s {d['m_jumpsAfter3']}) joins {d['m_joins']} dups {d['m_dups']} cover max {d['m_coverMax']} ms "
              f"(after 3 s {d['m_coverMaxAfter3']}) need max {d['m_needMax']} ms")
    return h, d

def model_gate(name, d, cover=False):
    """The device's playout model on the run's real arrivals: nothing too late to play after its first
    2 s and no jump after 3 s; with `cover`, its jitter cover after 3 s no more than the link showed (the
    packets' largest age less their median, + 5 ms) or home's 40 ms start: pauses and a new epoch are
    segments placed by their stamps, never jitter (H8)."""
    if d.get("m_placed") is None:
        gate(False, f"{name}: no playout model numbers in the AUDIOCHECK line"); return
    gate(d["m_lateAfter2"] == 0 and d["m_jumpsAfter3"] == 0,
         f"{name}: the playout model: late after 2 s {d['m_lateAfter2']}, jumps after 3 s {d['m_jumpsAfter3']}, {d['m_placed']} placed")
    if cover:
        spread = (d["aage"][2] or 0) - (d["aage"][0] or 0)
        allowed = max(40.0, spread + 5)
        gate(d["m_coverMaxAfter3"] is not None and d["m_coverMaxAfter3"] <= allowed,
             f"{name}: the model's jitter cover after 3 s at most {d['m_coverMaxAfter3']} ms (the link's spread {spread:.1f} ms; ≤ {allowed:.1f})")

print(f"Runs in {runs}")
for spec in sys.argv[2:]:
    name, _, kind = spec.partition(":")
    if not read(name, "host.txt"):
        print(f"  {name}: no run"); failed += 1; continue
    h, d = row(name)
    if kind == "home":            # H5: 100 ± 1 a second, no gap, every click at its second ±1 ms
        gate(99 <= d["rate"] <= 101, f"{name}: {d['rate']} packets a second (100 ± 1)")
        gate(d["gaps"] == 0 and d["orphans"] == 0 and d["failures"] == 0, f"{name}: no seq gap, no packet before its format, nothing undecodable")
        gate(d["clicks"] >= 0.9 * len(d["per"]) and d["within"] == d["clicks"], f"{name}: {d['within']} of {d['clicks']} clicks within 1 ms of their second")
        model_gate(name, d)
    elif kind == "home1024":      # H5 with 1024-frame chunks: 93.75 a second
        gate(92.75 <= d["rate"] <= 94.75, f"{name}: {d['rate']} packets a second (93.75 ± 1)")
        gate(d["gaps"] == 0 and d["within"] == d["clicks"] and d["clicks"] > 0, f"{name}: no gap; {d['within']} of {d['clicks']} clicks within 1 ms")
        model_gate(name, d)
    elif kind.startswith("same-as="):   # H5: the picture the same with and without sound
        other = kind.split("=", 1)[1]
        ho, do = host(other), device(other)
        gate(d["packets"] == 0 and h["total"]("aud.out") == 0 and not re.search(r"^Audio", h["text"], re.M),
             f"{name}: no sound made or sent, and no Audio line (Send Audio off)")
        gate(h["total"]("net.dropped") == ho["total"]("net.dropped"), f"{name} and {other}: net.dropped {h['total']('net.dropped')} and {ho['total']('net.dropped')}")
        ns, no = h["total"]("net.sent") / max(1, len(h["seconds"])), ho["total"]("net.sent") / max(1, len(ho["seconds"]))
        gate(abs(ns - no) <= 2, f"{name} and {other}: net.sent {ns:.1f} and {no:.1f} a second")
        gate(d["fage"][0] is not None and do["fage"][0] is not None and abs(d["fage"][0] - do["fage"][0]) <= 1.0
             and abs((d["fage"][1] or 0) - (do["fage"][1] or 0)) <= 2.0,
             f"{name} and {other}: frame age p50/p95 {d['fage'][:2]} and {do['fage'][:2]} ms")
        c1, c2 = cpu(other), cpu(name)
        gate(c1 - c2 <= 1.5, f"H12: the host's CPU {c1:.1f}% with sound, {c2:.1f}% without (at most 1.5 points more)")
    elif kind == "segments":      # H8: pauses and a source change, on two devices
        for suffix in ("device.txt", "device2.txt"):
            dd = device(name, suffix)
            if not dd["line"]: gate(False, f"{name} {suffix}: no AUDIOCHECK line"); continue
            late = [p for p in dd["per"] if p[0] > 1 and p[6] is not None and p[6] > 40]
            gate(dd["epochs"] == "1, 2" and dd["formats"] == 2 and dd["orphans"] == 0,
                 f"{name} {suffix}: epochs [{dd['epochs']}], {dd['formats']} formats, each before its first packet ({dd['orphans']} orphans)")
            # Each tone pauses at 3 s and 6 s after it starts (SILL_TEST_AUDIO_PAUSE reaches both), so from the
            # first: its start, two pauses, the second tone's start and its two pauses. The second device
            # connects a second late and misses the first start.
            gate(dd["starts"] >= 5 and dd["gaps"] == 0, f"{name} {suffix}: {dd['starts']} segment starts, {dd['gaps']} seq gaps")
            gate(dd["within"] == dd["clicks"] and dd["clicks"] > 0, f"{name} {suffix}: {dd['within']} of {dd['clicks']} clicks within 1 ms, the segments placed by their stamps")
            gate(not late, f"{name} {suffix}: no packet more than 40 ms after its stamp after the first second ({[p[0] for p in late]})")
            # H8: the pauses and the source change are segments placed by their stamps, not jitter: the
            # model's cover stays where the steady link puts it.
            model_gate(f"{name} {suffix}", dd, cover=True)
        gate(h["total"]("aud.gap") == 4, f"{name}: the host began 4 segments after gaps, two in each tone (aud.gap {h['total']('aud.gap')})")
    elif kind.startswith("away"):   # H6: the sound never dropped while frames are, packets no later than frames + 20 ms
        want_drops = kind == "away-drops"
        gate(h["total"]("aud.drop") ==
```

### Core Architecture Module: `Scripts/audiocheck.swift`
```
import Foundation
import Network

// The encoder-free sound harness's device (docs/audio-plan.md §11, H5–H8; Scripts/audio/build.sh
// compiles it with Sources/StreamProtocol, SillAudio's AudioDecoder.swift and AudioPlayout.swift, and
// Sources/SillHost/TestTone.swift as one module, so nothing here imports StreamProtocol or SillAudio). What the device's StreamClient does with the
// Mac's sound, minus a speaker: a hello that lists "aac-eld" first, pings every 0.25 s and stats every
// second (so a remote door never takes it for gone), every message read, every kind 43 parsed, each
// epoch's decoder made from its format, every packet decoded, and each decoded sample placed by its
// packet's stamp, where the test tone's click must sit at each whole second of the wall clock. The host
// runs on this Mac, so its stamps and this clock are one clock: a packet's age (arrival minus stamp) is
// a true age, as a frame's is.
//
// It plays nothing: no audio device is opened. The device's playout model (AudioPlayout) runs on these
// arrivals as the device runs it, with an ideal output in place of a player (its timeline from the first
// packet, a stand-in IO buffer of 5 ms and output latency of 10 ms): its floor, cover, need, late packets
// and jumps are in each second's line and the summary.
//
// usage: audiocheck HOST PORT SECONDS [--tls] [--no-audio] [--label NAME]
//   --tls       the remote door (TLS 1.3, ALPN sill/1, a throwaway key; the harness admits any)
//   --no-audio  a hello without the codec: the host must send no kind 43
// One line a second ("t=3 frames=60 fage=1.2/3.4 aud=100 aage=15.2/17.0 clicks=1 model late=0 …"), then
// one summary line, "AUDIOCHECK …", with every number the gates read.

setvbuf(stdout, nil, _IOLBF, 0)
let args = CommandLine.arguments
guard args.count >= 4, let port = UInt16(args[2]), let seconds = Double(args[3]) else {
    print("usage: audiocheck HOST PORT SECONDS [--tls] [--no-audio] [--label NAME]"); exit(2)
}
let host = args[1]
let useTLS = args.contains("--tls")
let playsAudio = !args.contains("--no-audio")
let label = args.firstIndex(of: "--label").flatMap { $0 + 1 < args.count ? args[$0 + 1] : nil } ?? "audiocheck"
let queue = DispatchQueue(label: "audiocheck")
let rate = 48_000.0
let click = TestTone.click(sampleRate: rate)
let started = Date().timeIntervalSince1970

func message(_ kind: StreamMessageKind, _ payload: Data = Data()) -> Data {
    StreamMessage(kind: kind, timestamp: Date().timeIntervalSince1970, isKeyframe: false, payload: payload).serialized()
}
@Sendable func pct(_ v: [Double], _ q: Double) -> Double {
    guard !v.isEmpty else { return .nan }
    let s = v.sorted()
    return s[min(s.count - 1, Int((q * Double(s.count - 1)).rounded()))]
}
@Sendable func f1(_ x: Double) -> String { x.isNaN ? "–" : String(format: "%.1f", x) }

// MARK: - What arrived (on `queue`)

final class Tally {
    var frames = 0, framesSecond = 0, keyframes = 0
    var frameAges: [Double] = [], frameAgesSecond: [Double] = []
    var formats = 0, epochs: [Int] = [], packets = 0, packetsSecond = 0, seqGaps = 0, orphans = 0, starts = 0
    var packetAges: [Double] = [], packetAgesSecond: [Double] = []
    var firstPacketAt: Double?, lastPacketAt: Double?
    var nextSeq: [Int: UInt32] = [:]
    /// Each segment's first packet: its age (how long after its stamp it arrived).
    var segmentStartAges: [Double] = []
    var decodeFailures = 0
    /// Each whole second's click: its offset from the second, ms.
    var clickOffsets: [Int: Double] = [:], clicksSecond = 0
    var notAudioBytes = 0
}
let t = Tally()

// MARK: - The playout model (on `queue`), on these arrivals, with an ideal output

var model = AudioPlayout()
/// The output's clock: the sample `s` of its timeline goes out at `modelT0 + s ÷ rate`; a render reaches
/// `modelIO` ahead of now. Set at the first packet.
var modelT0: Double?
let modelIO = 0.005, modelOL = 0.010
var modelTimer: DispatchSourceTimer?
final class ModelTally {
    var placed = 0, late = 0, lateAfter2 = 0, jumps = 0, jumpsAfter3 = 0, joins = 0, dups = 0
    var coverMax = 0.0, needMax = 0.0, coverMaxAfter3 = 0.0, seconds = 0
    var behind: [Int] = []
}
let mt = ModelTally()
/// The device's monotonic clock, which the model counts arrivals on.
func monotonic() -> Double { ProcessInfo.processInfo.systemUptime }
func modelRead(_ now: Double) {
    guard let t0 = modelT0 else { return }
    let s = ((now + modelIO - t0) * rate).rounded(.down)
    _ = model.played(sample: s, at: t0 + s / rate, now: now)
}
func modelArm() {
    modelTimer?.cancel()
    modelTimer = nil
    guard let d = model.deadline else { return }
    let timer = DispatchSource.makeTimerSource(queue: queue)
    timer.schedule(deadline: .now() + max(0, d - monotonic()), leeway: .nanoseconds(0))
    timer.setEventHandler {
        let now = monotonic()
        modelRead(now)
        _ = model.tick(now: max(now, model.deadline ?? now))
        modelArm()
    }
    timer.resume()
    modelTimer = timer
}

// The sound's timeline: the current run of decoded samples (left channel) placed by their stamps, from
// `runWall` on; a new segment, a seq gap or a new epoch starts a new run.
var decoder: AudioDecoder?
var format: (epoch: Int, frames: Int, priming: Int)?
var run: [Float] = []
var runWall = 0.0
var runPrimed = false        // the run's decoder started clean (a segment's first packet) or has passed its first packet
var searched = Set<Int>()

func place(_ samples: ArraySlice<Float>, at wall: Double) {
    let at = run.isEmpty ? 0 : Int(((wall - runWall) * rate).rounded())
    if run.isEmpty { runWall = wall }
    // A run is contiguous within a segment; a stamp more than 2 frames off where the run ends starts it anew.
    if !run.isEmpty, abs(at - run.count) > 2 { run = []; runWall = wall }
    run.append(contentsOf: samples)
    // Each whole second the run now covers with a margin: the click's best match, ±600 frames.
    let last = runWall + Double(run.count) / rate
    var second = Int((runWall + 600 / rate).rounded(.up))
    while Double(second) + Double(600 + click.count) / rate <= last {
        if !searched.contains(second) {
            searched.insert(second)
            let want = Int(((Double(second) - runWall) * rate).rounded())
            var best = -Double.infinity, lag = 0
            for l in -600...600 {
                var acc = 0.0
                let s = want + l
                for j in 0..<click.count { acc += Double(click[j]) * Double(run[s + j]) }
                if acc > best { best = acc; lag = l }
            }
            t.clickOffsets[second] = Double(lag) / rate * 1000
            t.clicksSecond += 1
        }
        second += 1
    }
    // Keep a second and a half.
    if run.count > Int(1.5 * rate) {
        let drop = run.count - Int(rate)
        run.removeFirst(drop)
        runWall += Double(drop) / rate
    }
}

func took(_ header: StreamHeader, _ payload: Data) {
    let now = Date().timeIntervalSince1970
    switch header.kind {
    case .frame:
        model.frame(stamp: header.timestamp, arrival: monotonic())
        t.frames += 1; t.framesSecond += 1
        if header.isKeyframe { t.keyframes += 1 }
        let age = (now - header.timestamp) * 1000
        t.frameAges.append(age); t.frameAgesSecond.append(age)
    case .audio:
        guard let m = AudioMessage.parse(payload) else { t.decodeFailures += 1; return }
        switch m {
        case .format(let f):
            t.formats += 1
            guard let epoch = f.epoch, let frames = f.framesPerPacket, f.codec == "aac-eld" else { return }
            t.epochs.append(epoch)
            if model.format(epoch: epoch, framesPerPacket: frames, primingFrames: f.primingFrames ?? 0, cookie: f.cookie ?? Data()) {
                model.latency(output: modelOL, io: modelIO, refresh: 1.0 / 60, streamFPS: 60)
            }
            if format?.epoch == epoch { return }   // the epoch already playing (a move's new connection)
            decoder = try? AudioDecoder(framesPerPacket: frames, cookie: f.cookie ?? Data())
            format = (epoch, frames, f.primingFrames ?? 0)
            run = []
            runPrimed = false
            print("\(label): format epoch \(epoch) \(f.codec ?? "?") \(f.sampleRate ?? 0) Hz \(f.channels ?? 0) ch, \(frames) frames (priming \(f.primingFrames ?? 0)), \(f.source ?? "?")\(f.app.map { " " + $0 } ?? "")")
        case .packets(let p):
            t.packets += p.packets.count; t.packetsSecond += p.packets.count
            if t.firstPacketAt == nil { t.firstPacketAt = now - started }
            t.lastPacketAt = now - started
            let age = (now - header.timestamp) * 1000
            t.packetAges.append(age); t.packetAgesSecond.append(age)
            guard let fmt = format, fmt.epoch == p.epoch, let dec = decoder else { t.orphans += 1; return }
            var gap = false
            if let next = t.nextSeq[p.epoch], next != p.seq { t.seqGaps += 1; gap = true }
            t.nextSeq[p.epoch] = p.seq &+ UInt32(p.packets.count)
            if p.segmentStart {
                t.starts += 1
                t.segmentStartAges.append(age)
                dec.reset()
                run = []
                runPrimed = true
            } else if gap {
                dec.reset()
                run = []
                runPrimed = false
            }
            for i in 0..<p.packets.count {
                let now = monotonic()
                if modelT0 == nil { modelT0 = now + modelIO }
                modelRead(now)
                _ = model.packet(epoch: p.epoch, seq: p.seq &+ UInt32(i), stamp: header.timestamp + Double(i * fmt.frames) / rate,
                                 segmentStart: p.segmentStart && i == 0, now: now)
            }
            modelArm()
            for (i, packet) in p.packets.enumerated() {
                let stamp = header.timestamp + Double(i * fmt.frames) / rate
                guard let (left, _) = dec.decode(packet) else { t.
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #379** (2026-11-24): **Locking the iPhone or iPad during Picture in Picture leaves the stream running for about 40 seconds, far behind**
  *Symptoms*: ### What happened  I left Sill on my iPhone with my Mac's picture in Picture in Picture, then locked the iPhone. The session didn't end with the lock. For its last 38 seconds the iPhone took the stream at a trickle: Sill's log on the Mac shows about one frame a second arriving up to 35 seconds late, every sound packet dropped, and a warning that blames the connection:  ``` Link to iPhone (iPhone16,1): cannot carry Extreme (withheld 35 of 55 frames in the last second; the link carried about 3.4 Mbps); suggesting Low · Standard. client iPhone (iPhone16,1): 1 fps, frame age 18138/18138 ms, rtt – client iPhone (iPhone16,1): 1 fps, frame age 34906/34906 ms, rtt – ```  Then the iPhone left by itself and the Mac stopped capturing. The connection was fine: seconds before, the same iPhone showed 60 frames a second, 7 to 10 ms old, and it did again a minute later.  Nothing of this shows on the locked iPhone. What it costs is on the Mac: it keeps capturing and encoding its whole desktop for a device nobody is looking at, and its log says the connection can't keep up when the connection is fine.  ### What I think is going on  When the device locks, Sill ends Picture in Picture, but nothing ends or pauses the session. Sill is then in the background with a live connection and no picture to show, and it reads the stream slowly until iOS suspends it.  This looks new with Picture in Picture: in the 125 sessions before it in my Mac's log, no device ever fell 10 seconds behind. I haven't confir

- **Issue #370** (2026-11-24): **Apps list doesn't show apps installed on an external drive (e.g. /Volumes/Drive/Applications), even via aliases**
  *Symptoms*: ### What happened  Apps installed on an external drive (e.g. `/Volumes/Drive/Applications`) don't appear in Sill's Apps list. Adding aliases to them in `/Applications` doesn't help either.  The Mac App Store has a setting to download and install large apps to a separate disk, and apps installed that way never show up in the Apps list. I expected Sill to list them alongside apps in `/Applications`.  ### How to make it happen again  1. In the App Store's settings, turn on downloading and installing large apps to a separate disk (or put an app in `/Volumes/<Drive>/Applications`). 2. Optionally, add an alias to that app in `/Applications`. 3. Open the Apps list in Sill on the iPhone or iPad: the app isn't listed.  ### Your Mac and its macOS  MacBook Pro (M4 Pro), macOS 27.2.1  ### Sill for Mac's version  0.6.0  ### Your iPhone or iPad and its iOS or iPadOS  iPad 11" M4 Pro  ### The Sill app's version  0.6.0  ### How the device reached the Mac  Remote (Remote Access)  ### Sill's log on your Mac  ```text  ```
  **Post-Mortem & Fix Analysis**:
  > Will look into this thanks for reporting!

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

### Incident Patch 1: `508a2bda` (2026-12-08)
**Commit Message**: Merge main (70896467: set B, the tour pass) into privacy-darken-fixes

Every conflict was "both sides added"; both kept in each:
- Sources/SillHost/HostConfig.swift (4 hunks): set B's shareFiles, filesFolder (and the LockWait
  enum beside them), the init's shareFiles/filesFolder before this branch's darkenCoversDrops,
  darkenVoiceOverLocks, lockNotAfterUnlockHere, darkenSilencesSpeakers, lockWait; `standard` with
  both; the changes comment with clipboard images and the lock's wait.
- Sources/SillHost/StreamServer.swift: set B's inputAt, clipboard-image payload cap, lastFrameAt and
  image/file pumps (`[weak self]`) with this branch's Departure, endedByMac = .cutOff,
  lastProgressAt and sendFailed (the completions keep `error`).
- Sources/SillMenuBar/DebugHooks.swift: the -SillSetAfter list with shareClipboardImages and
  lockWait, darkenCoversDrops, darkenVoiceOverLocks, lockNotAfterUnlockHere, darkenSilencesSpeakers.
- Sources/SillMenuBar/HostSettings.swift: both sides' keys, loads and saves.
- Tests/checks/away-quality/main.swift: both sides' HostConfig arguments; also (not flagged by git)
  set B's Include images `made` takes the three run-9 switches, and the lock wait's `wi

**File**: `.github/workflows/ci.yml` (modified, +3/-1)
```diff
@@ -55,7 +55,9 @@ jobs:
     # with: macOS 27 with Xcode 27.0, Xcode_27.1_beta.app and a 27.2 beta, a public preview, in
     # October 2026. macos-latest (macOS 26) has Xcode 26.6 at most. See docs/release-checklist.md.
     runs-on: xcode-27
-    timeout-minutes: 30
+    # 60 since set B (2026-12-08): the pure checks alone took 21 minutes on main and over 26 with set B's,
+    # so the 30 this had cancelled the job before the iOS build.
+    timeout-minutes: 60
     steps:
       - name: Check out
         uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

**File**: `CLAUDE.md` (modified, +1/-0)
```diff
@@ -45,6 +45,7 @@ Rules found in the steps that hold for all work (each where it is written):
 
 Every file and folder, what it holds and what checks it: docs/LAYOUT.md (this section until
 2026-11-18). The code: `Sources/StreamProtocol/` (the wire, shared by both sides),
+`Sources/SillAudio/` (the sound's encoder, decoder, packetizer and playout, linked by both sides),
 `Sources/SillHost/` (the host, `SillHostCore`), `Sources/SillMenuBar/` (Sill.app),
 `Sources/SillHostCLI/` (the CLI, `SillHost`) and `iOSClient/` (Sill for iPhone and iPad; a new file
 needs its four pbxproj entries by hand). Where the rest is written:
```

**File**: `Package.swift` (modified, +11/-1)
```diff
@@ -6,6 +6,9 @@ let package = Package(
     platforms: [.macOS(.v14), .iOS(.v17)],
     products: [
         .library(name: "StreamProtocol", targets: ["StreamProtocol"]),
+        // The sound's code both apps share: AAC-ELD's encoder and decoder, the packetizer and the
+        // playout. The iOS project links it beside StreamProtocol; SillHostCore depends on it.
+        .library(name: "SillAudio", targets: ["SillAudio"]),
         // The CLI keeps the product name SillHost, so `swift run -c release SillHost …` and
         // .build/release/SillHost are what they always were.
         .executable(name: "SillHost", targets: ["SillHostCLI"]),
@@ -15,11 +18,14 @@ let package = Package(
     ],
     targets: [
         .target(name: "StreamProtocol"),
+        // AudioToolbox and Foundation only, and nothing of the wire, so the checks and the sound's
+        // harness compile its files as they are (Tests/checks/audio-*, Scripts/audio).
+        .target(name: "SillAudio"),
         // The Mac host itself (capture, encode, network, input, virtual display), shared by the CLI
         // and the menu bar app; they reach it through `package` access. The folder keeps its old
         // name (Sources/SillHost) so the paths in the docs and the VirtualDisplayProbe symlink to
         // ../SillHost/VirtualDisplay.swift stay valid.
-        .target(name: "SillHostCore", dependencies: ["StreamProtocol"], path: "Sources/SillHost"),
+        .target(name: "SillHostCore", dependencies: ["StreamProtocol", "SillAudio"], path: "Sources/SillHost"),
         // The command-line host: flags, the run loop, the Terminal permission hint.
         .executableTarget(name: "SillHostCLI", dependencies: ["SillHostCore", "StreamProtocol"]),
         // The menu bar app: status item, Settings and Log windows (AppKit lifecycle, SwiftUI panes).
@@ -28,5 +34,9 @@ let package = Package(
         // is a symlink to the host's copy. Not shipped.
         .executableTarget(name: "CaptureProbe"),
         .executableTarget(name: "VirtualDisplayProbe"),
+        // Step 0 of docs/pencil-pressure-plan.md: posts test strokes of synthesized tablet events
+        // (PenEvents), to see whether drawing apps take their pressure and tilt. Posts to the Mac
+        // only with --post-to-this-mac. Not shipped.
+        .executableTarget(name: "PenProbe", dependencies: ["SillHostCore"]),
     ]
 )
```

**File**: `README.md` (modified, +6/-3)
```diff
@@ -110,7 +110,9 @@ Sill has layouts of its own.
   text you copy on your Mac is ready to paste on your device, and Paste in
   Sill pastes what you copied on your device where your Mac's cursor is (with
   Paste on … Right Away off, it only goes to your Mac's clipboard, where you
-  press ⌘V). Sill never reads your device's clipboard by itself.
+  press ⌘V). Images go too once you turn on Include Images under it on your
+  device (Include images in Sill for Mac is on unless you turn it off). Sill
+  never reads your device's clipboard by itself.
 - **Sound from your Mac** is a beta, on by default; Send Audio (Beta) in the
   Sill menu or Sill's Settings on your Mac, or in the settings panel of Sill on
   your iPhone or iPad, turns it off and on. Sill for Mac captures the sound of
@@ -186,8 +188,9 @@ Sill has layouts of its own.
 Good to know: Sill shows one window, or the whole desktop, at a time, and it
 plays your Mac's sound on your device as a beta, on by default. While the
 virtual display is on, the window your device shows isn't on your Mac's screen
-until you stop. The clipboard carries text only, up to 256 KB at a time, and
-only between apps that both have it. Your Mac needs to be awake, with Sill
+until you stop. The clipboard carries text up to 256 KB and, with Include Images on, images up to
+8 MB, 2 MB away from home (a bigger one is made smaller to fit), and only between apps that both
+have it. Your Mac needs to be awake, with Sill
 open. Sill may not be able to wake it. After a restart Sill opens only once
 someone logs in, with Launch at Login on.
 Only the iPhones and iPads you paired can connect, unless you turn off Require
```

**File**: `Scripts/audio/build.sh` (modified, +13/-11)
```diff
@@ -1,12 +1,13 @@
 #!/bin/bash
 # Builds the encoder-free sound harness (docs/audio-plan.md §11; run.sh's first step):
 #   - the host: the working tree's Sources/SillHost/StreamServer.swift with the neighbours it compiles
-#     with (Scripts/pacing/build.sh's list) and the sound's host files (AudioPipeline, AudioPacketizer,
-#     AudioEncoder, SyntheticAudio, TestTone), its Sources/StreamProtocol and Scripts/audio/main.swift,
-#     as a throwaway SwiftPM package under .build/audio/host (git-ignored); named "sill" like the real
+#     with (Scripts/pacing/build.sh's list) and the sound's host files (AudioPipeline, AudioSourceRule,
+#     SyntheticAudio, TestTone), its Sources/StreamProtocol, Sources/SillAudio (the encoder and the
+#     packetizer among it, a target of its own as in the real package) and Scripts/audio/main.swift, as
+#     a throwaway SwiftPM package under .build/audio/host (git-ignored); named "sill" like the real
 #     package, so the host files' `package` access compiles unchanged;
-#   - the device: Scripts/audiocheck.swift with Sources/StreamProtocol, iOSClient/AudioDecoder.swift,
-#     iOSClient/AudioPlayout.swift and Sources/SillHost/TestTone.swift as one module (swiftc),
+#   - the device: Scripts/audiocheck.swift with Sources/StreamProtocol, Sources/SillAudio/AudioDecoder.swift,
+#     Sources/SillAudio/AudioPlayout.swift and Sources/SillHost/TestTone.swift as one module (swiftc),
 #     .build/audio/audiocheck.
 # Nothing is copied into the repository, and a file is rewritten only when it changed, so a second build
 # is quick. Refuses a binary that links VideoToolbox, ScreenCaptureKit, CoreMedia or AVFoundation: the
@@ -19,7 +20,7 @@ out="$root/.build/audio"
 cd "$root"
 host_files=(StreamServer Backlog CableLink ClientLink DeviceGate Door DoorPolicy HomePacing HostIdentity HostLog InterfaceSnapshot KeyStrokes
             LinkJudge LockPolicy OriginPolicy PairingWindow PointerControl PointerWatch RefusalSummary Stats
-            AudioPipeline AudioPacketizer AudioEncoder SyntheticAudio TestTone)
+            AudioPipeline AudioSourceRule SyntheticAudio TestTone)
 
 put() {   # put DEST: stdin to DEST, only if it differs
     local dest="$1" tmp
@@ -37,7 +38,7 @@ refuse_media() {
 
 mkdir -p "$out"
 pkg="$out/host" keep=()
-mkdir -p "$pkg/Sources/StreamProtocol" "$pkg/Sources/Harness"
+mkdir -p "$pkg/Sources/StreamProtocol" "$pkg/Sources/SillAudio" "$pkg/Sources/Harness"
 put "$pkg/Package.swift" <<'SWIFT'
 // swift-tools-version:5.9
 // Generated by Scripts/audio/build.sh: the sound harness's host.
@@ -47,11 +48,12 @@ let package = Package(
     platforms: [.macOS(.v14)],
     targets: [
         .target(name: "StreamProtocol"),
-        .executableTarget(name: "Harness", dependencies: ["StreamProtocol"]),
+        .target(name: "SillAudio"),
+        .executableTarget(name: "Harness", dependencies: ["StreamProtocol", "SillAudio"]),
     ]
 )
 SWIFT
-for f in Sources/StreamProtocol/*.swift; do put "$pkg/$f" < "$f"; keep+=("$pkg/$f"); done
+for f in Sources/StreamProtocol/*.swift Sources/SillAudio/*.swift; do put "$pkg/$f" < "$f"; keep+=("$pkg/$f"); done
 for f in "${host_files[@]}"; do put "$pkg/Sources/Harness/$f.swift" < "Sources/SillHost/$f.swift"; keep+=("$pkg/Sources/Harness/$f.swift"); done
 put "$pkg/Sources/Harness/main.swift" < "$here/main.swift"
 keep+=("$pkg/Sources/Harness/main.swift")
@@ -71,8 +73,8 @@ echo "    $pkg/.build/release/Harness"
 dev="$out/device"
 mkdir -p "$dev"
 for f in Sources/StreamProtocol/*.swift; do put "$dev/$(basename "$f")" < "$f"; done
-put "$dev/AudioDecoder.swift" < iOSClient/AudioDecoder.swift
-put "$dev/AudioPlayout.swift" < iOSClient/AudioPlayout.swift
+put "$dev/AudioDecoder.swift" < Sources/SillAudio/AudioDecoder.swift
+put "$dev/AudioPlayout.swift" < Sources/SillAudio/AudioPlayout.swift
 put "$dev/TestTone.swift" < Sources/SillHost/TestTone.swift
 put "$dev/main.swift" < Scripts/audiocheck.swift
 if ! swiftc -O "$dev"/*.swift -o "$out/audiocheck" > "$out/audiocheck-build.log" 2>&1; then
```

**File**: `Scripts/audio/main.swift` (modified, +1/-1)
```diff
@@ -4,7 +4,7 @@ import StreamProtocol
 
 // The encoder-free sound harness's host (docs/audio-plan.md §11, H5–H8, H12; Scripts/audio/run.sh says
 // how the harness runs): the real StreamServer.swift and the sound's host files (AudioPipeline,
-// AudioPacketizer, AudioEncoder, SyntheticAudio, TestTone), built by build.sh from the working tree,
+// AudioSourceRule, SyntheticAudio, TestTone, with SillAudio's), built by build.sh from the working tree,
 // fed FAKE frames of chosen sizes by a timer, and the real test tone through the real pipeline and send
 // path. Nothing here touches VideoToolbox, ScreenCaptureKit, CoreMedia or AVFoundation, and build.sh
 // refuses a binary that links any of them: no picture is encoded, no sound captured, nothing played.
```

**File**: `Scripts/audio/summarize.py` (modified, +1/-1)
```diff
@@ -45,7 +45,7 @@ def num(pattern, cast=float, default=None):
     d["fage"] = [num(r"frameAge p50 ([\d.–]+)"), num(r"frameAge p50 [\d.–]+ p95 ([\d.–]+)"), num(r"frameAge p50 [\d.–]+ p95 [\d.–]+ max ([\d.–]+)")]
     d["aage"] = [num(r"packetAge p50 ([\d.–]+)"), num(r"packetAge p50 [\d.–]+ p95 ([\d.–]+)"), num(r"packetAge p50 [\d.–]+ p95 [\d.–]+ max ([\d.–]+)")]
     d["closed"] = "closed the connection" in text
-    # The playout model on these arrivals (iOSClient/AudioPlayout.swift, with an ideal output).
+    # The playout model on these arrivals (Sources/SillAudio/AudioPlayout.swift, with an ideal output).
     for key in ("placed", "late", "lateAfter2", "jumps", "jumpsAfter3", "joins", "dups"):
         d["m_" + key] = num(r"model: .*?\b" + key + r"=(\d+)", int, None)
     for key in ("coverMax", "coverMaxAfter3", "needMax"):
```

**File**: `Scripts/audiocheck.swift` (modified, +2/-2)
```diff
@@ -2,8 +2,8 @@ import Foundation
 import Network
 
 // The encoder-free sound harness's device (docs/audio-plan.md §11, H5–H8; Scripts/audio/build.sh
-// compiles it with Sources/StreamProtocol, iOSClient/AudioDecoder.swift, iOSClient/AudioPlayout.swift and
-// Sources/SillHost/TestTone.swift as one module, so nothing here imports StreamProtocol). What the device's StreamClient does with the
+// compiles it with Sources/StreamProtocol, SillAudio's AudioDecoder.swift and AudioPlayout.swift, and
+// Sources/SillHost/TestTone.swift as one module, so nothing here imports StreamProtocol or SillAudio). What the device's StreamClient does with the
 // Mac's sound, minus a speaker: a hello that lists "aac-eld" first, pings every 0.25 s and stats every
 // second (so a remote door never takes it for gone), every message read, every kind 43 parsed, each
 // epoch's decoder made from its format, every packet decoded, and each decoded sample placed by its
```

---

### Incident Patch 2: `5255123d` (2026-12-08)
**Commit Message**: Merge pull request #459 from Saffsanity/privacy-darken-fixes

Privacy: the darkening's known defects, fixed or explained (on #400)

**File**: `Packaging/Info.plist` (modified, +2/-0)
```diff
@@ -42,6 +42,8 @@
 	<string>NSApplication</string>
 	<key>NSRemovableVolumesUsageDescription</key>
 	<string>Sill lists the apps on your external drives in the Apps list on your iPhone and iPad.</string>
+	<key>NSAudioCaptureUsageDescription</key>
+	<string>Sill silences this Mac’s speakers while its screen is dark, when Silence this Mac’s speakers too is on. Nothing is recorded or saved.</string>
 	<key>NSSupportsAutomaticTermination</key>
 	<false/>
 	<key>NSSupportsSuddenTermination</key>
```

**File**: `Scripts/privacy-check/darken.py` (modified, +249/-11)
```diff
@@ -38,12 +38,32 @@
             hide made again after each, whatever the dry run reads, each cause's line once per read; with `pointer
             showing` the look hides it again twice and then says once that it still shows; nothing with the pointer
             shown (--darken-pointer=show), and nothing after the black comes down
+  drop      run 9 (PR #400's known defect 1), no SILL_TEST_PRIVACY_GRACE: a device silent for 4 s before its connection
+            ends (it stopped pinging and reading, then closed: an end after silence) is a drop, and the black stays the
+            drop's 30 s, said so; with --darken-drops=wait it waits 5 s, said as a leave. (The Mac's own drops, silent
+            away or not draining at home, are DarkenPolicy's check's: on loopback the kernel's buffers take a stopped
+            reader's frames for minutes, so a test host never finds it not draining.)
+  rawunlock run 9 (defect 7): unlocked at the Mac (the lock file): lit at the raw unlock, before the gate's settled
+            "Unlocked" line; locked again before it settled (written as soon as the lift is seen): dark again, said so
+  unlockhere run 9 (defect 3), with --lock-after-session: a visit unlocked at the Mac is not locked when the last device
+            leaves (its line, no "would lock"); with --lock-after-session=afterunlock it is, as main's
+  unlockcarry (Noah's test of 2026-12-08), with --lock-after-session: locked and unlocked at the Mac in the wait after
+            the last device left: lit, said with no device kept, and the next device to connect darkens the screen again
+  clicks    run 9 (defect 6): the black would take the Mac's own clicks once no device is connected (the wait), would let
+            them through again when one comes back, and a click in the wait lights the screen
+  voiceover run 9 (defect 12): VoiceOver turning on while dark (the input file's `voiceover on`) locks (dry), not when a
+            device's input came just before (a test client's key), not with --darken-voiceover=pass
+  hiddenkey run 9 (defect 5): with secure input on (`secure on`), a rise of the key count no observer saw (`hidden key`)
+            locks (dry), with its line; Sill's own (`hidden key tagged`) and one with secure input off do nothing
+  speakers  run 9 (defect 2): with --darken-speakers=silence, the speakers would be silenced at the raise and play again at
+            the lift, each said once (dry: no tap is ever made); without it, never a word of them
 
 Every time is counted from the host's first line on its stdout (run 7): the bare SillMenuBar binary's -SillSetAfter and
 -SillQuitAfter count from its launch, which can come 1.6 s after the spawn while other work runs on this Mac (2026-11-25:
 three verdicts of `switch` failed for that alone), and a test's own writes and clients wait on the same clock.
 
-    Scripts/privacy-check/darken.py OUT [order|home|away|wait|keys|pass|takeback|hold|quit|watchdog|switch|pointer|waits|keyleft|renew|all]
+    Scripts/privacy-check/darken.py OUT [order|home|away|wait|keys|pass|takeback|hold|quit|watchdog|switch|pointer|waits|keyleft|renew|
+                                         drop|rawunlock|unlockhere|unlockcarry|clicks|voiceover|hiddenkey|speakers|vddrop|all]
 
 Needs .build/release/SillHost (and .build/release/SillMenuBar for switch). Exits 1 when a verdict fails."""
 import os, re, signal, subprocess, sys, threading, time
@@ -71,6 +91,12 @@
 DISPLAYS_SETTLE = 0.25   # DarkenPolicy.displaysSettle
 POINTER_SHOW = "Privacy (dry run): would show this Mac’s pointer again; it was never hidden."
 LIT_KEY = "Privacy: someone pressed a key or clicked on this Mac after the last device left; its screen is lit again, and nothing locks."
+UNLOCKED = "Unlocked: this Mac's screen is unlocked; devices see its windows again."
+TAKEN_BACK = "Privacy: unlocked on this Mac itself; its screen stays lit until every device has left."
+TAKEN_BACK_NONE = "Privacy: unlocked on this Mac itself with no device connected; its screen is lit again."
+CLICKS_TAKEN = "Privacy (dry run): would take this Mac’s own clicks on the black, so none reaches an app; nothing is drawn."
+CLICKS_LET = "Privacy (dry run): would let clicks through the black again; nothing is drawn."
+DROPPED = "Privacy: the last device’s connection dropped; this Mac’s screen stays dark for 30 s in case it comes back, or until a key or click on it."
 WATCHDOG_DRY = ("Privacy (dry run): Sill’s main thread hasn’t answered for 10 s while this Mac’s screen was dark; would quit Sill and open "
                 "it again; nothing quits.")
 
@@ -173,8 +199,8 @@ def case_home(out):
     h = Host(out, "home", {}, ["--darken=away"])
     c = client(h, "home", 3, 1.0)
     c.join(); h.at(5); h.stop()
-    start = h.find("Privacy: Darken this Mac’s screen is on: while a device away from home is connected and for 5 s after the last one leaves; "
-                   "a key or click on this Mac locks it; the pointer is hidden o
```

**File**: `Scripts/privacy-check/live.py` (modified, +80/-2)
```diff
@@ -8,7 +8,13 @@
 SILL_TEST_LOCK_IGNORE_MAC), and test clients (Scripts/sillclient.py) come and go. Nothing here locks this Mac, switches
 its user, sleeps its display, posts input or a notification another app hears. Each host lives under 60 s.
 
-    Scripts/privacy-check/live.py OUT [off|wait|back|move|locked|offconsole|nodisplay|nosymbol|quit|crash|pairing|gate|nosleep|away|all]
+    Scripts/privacy-check/live.py OUT [off|wait|back|move|locked|offconsole|nodisplay|nosymbol|quit|crash|pairing|gate|nosleep|away|
+                                       choice|choicedrop|choicedefault|all]
+
+The three choice cases (2026-12-08, Wait before locking: Noah, "Make it a choice of 5 or 30 like darkening has") run
+without SILL_TEST_PRIVACY_GRACE, with --lock-wait=5: a device that leaves locks 5 s later; one whose connection drops (a
+client silent 4 s before its end, as darken.py's drop) waits 30 s, said so, and one back within it is never locked; the
+default and a value it does not take say 30 s.
 
 Prints one verdict per rule and exits 1 when one fails. Needs .build/release/SillHost."""
 import os, re, signal, subprocess, sys, tempfile, threading, time
@@ -383,9 +389,81 @@ def run_away(out):
     verdict(len(h.all(WOULD_LOCK)) == 1 and len(h.all(NOT_AWAY)) == 1, "one lock, and one visit at home said")
 
 
+# MARK: Wait before locking (2026-12-08)
+
+LEFT5 = r"^Privacy: the last device left; this Mac locks in 5 s unless one connects again\.$"
+LOCKING5 = r"^Privacy: locking this Mac: the last device left 5 s ago\.$"
+DROPPED30 = r"^Privacy: the last device’s connection dropped; this Mac locks in 30 s unless one connects again\.$"
+BACK30 = r"^Privacy: a device connected again within 30 s; this Mac won’t be locked\.$"
+
+
+def choice_env(out, label):
+    lock = os.path.join(out, label + ".lock"); write(lock, "0")
+    return {"SILL_TEST_LOCKED_FILE": lock}, lock
+
+
+def run_choice(out):
+    """--lock-wait=5, no hook: a device that leaves on purpose; the lock 5 s after, said in 5 s."""
+    print("== choice: Wait before locking 5 s, a device leaves; the lock 5 s later", flush=True)
+    e, lock = choice_env(out, "choice")
+    h = Host(out, "choice", e, args=("--lock-after-session", "--lock-wait=5"))
+    start = h.first(r"^Privacy: Lock this Mac when the last device leaves is on: 5 s after the last device leaves \(30 s after a dropped connection\), Sill locks this Mac and puts its display to sleep\.")
+    verdict(start is not None, f"the start line says 5 s, and 30 s after a dropped connection ({start} s)")
+    verdict(h.first(r"SILL_TEST_PRIVACY_GRACE") is None, "no wait hook: the choice's own seconds")
+    c = client(h, out, "choice-c", 1.0, 3); c.join()
+    L = h.wait_for(LEFT5, timeout=5)
+    verdict(L is not None and 3.5 <= L <= 6.0, f"the departure, a leave: locks in 5 s ({L} s)")
+    K = h.wait_for(LOCKING5, timeout=8)
+    W = h.wait_for(WOULD_LOCK, timeout=2)
+    if W is not None: write(lock, "1")
+    verdict(L is not None and K is not None and 4.95 <= K - L <= 5.8, f"the lock {((K or 0) - (L or 0)):.2f} s after it (5 s and a tick)")
+    C = h.wait_for(LOCKED, after=W or 0, timeout=4)
+    verdict(C is not None, f"confirmed by the reading ({C} s)")
+    h.at(h.now() + 1); h.stop()
+    verdict(len(h.all(WOULD_LOCK)) == 1 and not h.all(DROPPED30), "one lock, no drop said")
+
+
+def run_choicedrop(out):
+    """--lock-wait=5, no hook: a connection that drops waits 30 s, said so; a device back 10 s later is never locked;
+    its own leave then locks 5 s after."""
+    print("== choicedrop: Wait before locking 5 s, a connection drops; 30 s, and back within it: no lock", flush=True)
+    e, lock = choice_env(out, "choicedrop")
+    h = Host(out, "choicedrop", e, args=("--lock-after-session", "--lock-wait=5"))
+    a = client(h, out, "choicedrop-a", 1.0, 6, args=("none", "--stop-ping@2", "--stop-read@2")); a.join()
+    D = h.wait_for(DROPPED30, timeout=6)
+    verdict(D is not None and not h.all(LEFT5), f"its end after 4 s of silence: a drop, locks in 30 s ({D} s)")
+    b = client(h, out, "choicedrop-b", (D or 8) + 10.0, 3)
+    B = h.wait_for(BACK30, after=D or 0, timeout=14)
+    verdict(B is not None and D is not None and 9.5 <= B - D <= 12, f"a device back {((B or 0) - (D or 0)):.2f} s after the drop: within 30 s, said so")
+    verdict(not h.all(ANY_LOCK, before=B or 1e9), "no lock at 5 s after the drop, nor before the device came back")
+    b.join()
+    L = h.wait_for(LEFT5, after=B or 0, timeout=6)
+    K = h.wait_for(LOCKING5, after=L or 0, timeout=8)
+    W = h.wait_for(WOULD_LOCK, after=L or 0, timeout=2)
+    if W is not None: write(lock, "1")
+    verdict(L is not None and K is not None and 4.95 <= K - L <= 5.8, f"its own leave then: the lock {((K or 0) - (L or 0)):.2f} s after it")
+    h.at(h.now() + 1.5); h.stop()
+    verdict(len(h.all(WOULD_LOCK)) == 1, "one lock in all")
+
+
+def run_choicedefault(out):
+    """No --lock-wait: 30 s as ever, no drop's clause; --lock-wait=7 is
```

**File**: `Scripts/privacy-probe/run9.sh` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+#!/bin/zsh
+# TEST ONLY. Run 9's probe (PR #459, the darkening's known defects 4 and 5): two answers only a real Mac gives, for Noah
+# to run himself in Terminal.app, about 3 minutes. Never run by an agent (no agent posts input or darkens a screen here).
+#   1. keys (about a minute; nothing goes dark): a window with a field and a password field. You type five letters in
+#      each; the probe reads the window server's count of key downs and says whether it rose while the password field
+#      had the keyboard (secure input on). Then it types five letters into its own first field, as Sill posts a device's
+#      keys, and says whether those were counted too. Sill's run 9 notices a key at the dark Mac under secure input from
+#      that count (DarkenPolicy.hiddenKey); it never prints which key.
+#   2. plug (about a minute; every screen black for at most 40 s, under a hard 42 s kill from this shell): plug a monitor
+#      in (or connect Sidecar) while black, and say how long its picture showed before it turned black; the probe says
+#      how long after macOS's reconfiguration callback its black window was made and listed on screen.
+# usage: Scripts/privacy-probe/run9.sh [REPORT]      (default .build/privacy-probe/run9-report.txt; appended to)
+#        Scripts/privacy-probe/run9.sh --build-only  (compiles, runs nothing; what an agent may run)
+# Refused without a terminal and while Sill, the bare SillMenuBar or a SillHost runs. Needs Accessibility for Terminal
+# (step 1's own five key presses), as G0 did. Ctrl-C ends it at any time, the screens back at once.
+set -u
+ROOT=${0:A:h:h:h}
+HERE=${0:A:h}
+OUT=$ROOT/.build/privacy-probe
+mkdir -p $OUT
+swiftc -O $HERE/run9.swift -o $OUT/run9 || exit 1
+if otool -L $OUT/run9 | grep -q VideoToolbox; then print -r -- "REFUSED: run9 links VideoToolbox"; exit 1; fi
+if [[ ${1:-} == --build-only ]]; then print -r -- "Built $OUT/run9; nothing run."; exit 0; fi
+if [[ ! -t 0 || ! -t 1 ]]; then
+  print -r -- "REFUSED: no terminal. This probe posts five key presses into its own window and darkens the screens: only Noah runs it, from Terminal.app."
+  exit 2
+fi
+for p in Sill SillMenuBar SillHost; do
+  if pgrep -x $p >/dev/null; then print -r -- "REFUSED: $p is running. Quit it first: the probe runs on a Mac at rest."; exit 2; fi
+done
+REPORT=${1:-$OUT/run9-report.txt}
+mkdir -p ${REPORT:h}
+exec > >(tee -a $REPORT) 2>&1
+print -r -- "=== Sill run 9 probe, $(date), $(sw_vers -productVersion), $(sysctl -n hw.model)"
+ask() { print -r -- "$1"; local a; read -r a; print -r -- "ANSWER: $a" }
+print -r -- "--- 1. keys: nothing goes dark. A window opens; follow its three lines (about 40 s)."
+$OUT/run9 keys 40
+ask "Did the window take your letters in both fields? (yes / no)"
+print -r -- "--- 2. plug: every screen goes black for at most 40 s. Have a monitor's cable (or Sidecar) ready; press Return to start."
+read -r _
+( sleep 42; pkill -9 -x run9 ) &
+GUARD=$!
+$OUT/run9 plug 40
+kill $GUARD 2>/dev/null
+ask "Did the new screen show its picture before it turned black? If so, about how long (a flash, half a second, a second or more)?"
+print -r -- "=== done. The report: $REPORT"
```

**File**: `Scripts/privacy-probe/run9.swift` (added, +185/-0)
```diff
@@ -0,0 +1,185 @@
+import AppKit
+import Carbon.HIToolbox
+import CoreGraphics
+import Darwin
+
+// TEST ONLY. Run 9's probe (PR #459, the darkening's known defects 4 and 5), for Noah to run himself in Terminal.app
+// (Scripts/privacy-probe/run9.sh): two answers only a real Mac gives. Never run by an agent.
+//   run9 keys SECONDS   nothing goes dark: a window with a field and a password field. Every tenth of a second it reads
+//                       the window server's count of key downs (CGEventSourceCounterForEventType, the HID system's state,
+//                       as Sill's DarkenPolicy.hiddenKey does) and whether secure input is on (IsSecureEventInputEnabled),
+//                       and says how far the count rose while each field had the keyboard; at its end it posts five key
+//                       presses of its own into its first field (a source of the HID system's state carrying Sill's tag,
+//                       as Sill's InputInjector posts) and says whether the count counted them too.
+//   run9 plug SECONDS   the black windows (Sill's recipe: opaque, borderless, at level 1501, ignoring the mouse) on every
+//                       screen for SECONDS (40 at most); a screen plugged in meanwhile gets its own at the reconfiguration
+//                       callback, and the probe says how long after the callback it was made and listed on screen.
+// It prints no key or character, only counts and times; the black windows go with the process whatever happens.
+
+setvbuf(stdout, nil, _IOLBF, 0)
+let tag: Int64 = 0x5349_4C4C_5052_5631          // DarkenPolicy.eventTag
+let argv = Array(CommandLine.arguments.dropFirst())
+let command = argv.first ?? ""
+let seconds = min(40, max(5, Double(argv.dropFirst().first ?? "30") ?? 30))
+let start = Date()
+func now() -> Double { Date().timeIntervalSince(start) }
+func say(_ s: String) { print(String(format: "%6.2f s  ", now()) + s) }
+
+// The deadline: the process ends itself whatever the main thread does, and its windows with it.
+let deadline = DispatchSource.makeTimerSource(queue: DispatchQueue(label: "run9.deadline"))
+deadline.schedule(deadline: .now() + seconds + 0.5)
+deadline.setEventHandler { print("deadline: the probe ends itself"); fflush(stdout); _exit(3) }
+deadline.resume()
+
+let app = NSApplication.shared
+app.setActivationPolicy(command == "keys" ? .regular : .accessory)
+
+func keyCount() -> UInt32 { CGEventSource.counterForEventType(.hidSystemState, eventType: .keyDown) }
+
+// MARK: keys
+
+final class KeysProbe: NSObject, NSWindowDelegate {
+    let window = NSWindow(contentRect: NSRect(x: 0, y: 0, width: 520, height: 230), styleMask: [.titled], backing: .buffered, defer: false)
+    let plain = NSTextField(frame: NSRect(x: 20, y: 120, width: 480, height: 24))
+    let secret = NSSecureTextField(frame: NSRect(x: 20, y: 80, width: 480, height: 24))
+    var last = keyCount()
+    var rosePlain: UInt32 = 0, roseSecret: UInt32 = 0, roseOther: UInt32 = 0, secureSeen = false
+
+    func run() {
+        window.title = "Sill run 9 probe: keys"
+        let label = NSTextField(wrappingLabelWithString: "1. Click the first field and type five letters.\n2. Click the password field and type five letters.\n3. Then wait: the probe types five letters into the first field itself.")
+        label.frame = NSRect(x: 20, y: 150, width: 480, height: 70)
+        for v in [label, plain, secret] { window.contentView?.addSubview(v) }
+        plain.placeholderString = "Five letters here"
+        secret.placeholderString = "Five letters here (a password field)"
+        window.center()
+        window.makeKeyAndOrderFront(nil)
+        app.activate(ignoringOtherApps: true)
+        Timer.scheduledTimer(withTimeInterval: 0.1, repeats: true) { _ in self.look() }
+        DispatchQueue.main.asyncAfter(deadline: .now() + seconds - 6) { self.post() }
+        DispatchQueue.main.asyncAfter(deadline: .now() + seconds - 1) { self.report(); exit(0) }
+        say("keys: the window is up; follow its three lines")
+    }
+
+    func look() {
+        let c = keyCount(), rose = c &- last
+        last = c
+        let secure = IsSecureEventInputEnabled()
+        if secure && !secureSeen { secureSeen = true; say("secure input is on (the password field has the keyboard)") }
+        guard rose > 0 else { return }
+        let editing = window.firstResponder as? NSView
+        if secure || editing.map({ $0 === secret || $0.isDescendant(of: secret) }) == true {
+            roseSecret &+= rose; say("the count rose \(rose) (the password field; secure input \(secure ? "on" : "off"))")
+        } else if editing.map({ $0 === plain || $0.isDescendant(of: plain) }) == true {
+            rosePlain &+= rose; say("the count rose \(rose) (the first field)")
+        } else {
+            roseOther &+= rose; say("the count rose \(rose) (no field of the probe had the keyboard)")
+        }
+    }
+
+    var posted: UInt32 = 0
+    func post() {
+        app.activate(i
```

**File**: `Scripts/privacy-probe/speakers.sh` (added, +27/-0)
```diff
@@ -0,0 +1,27 @@
+#!/bin/zsh
+# TEST ONLY, NOAH ONLY. Run 9's speakers probe (PR #459, known defect 2 of PR #400): about 15 s, in Terminal.app, with
+# Screen Recording for Terminal. A system sound plays in a loop; 4 s as it is, 4 s under a muted tap of every app's sound
+# (macOS asks for System Audio Recording the first time), 4 s as it is again. It prints how loud ScreenCaptureKit heard
+# it in each spell (whether a device would still get the sound while the speakers are silent) and you say whether the
+# speakers went quiet in the middle spell. Never run by an agent: no agent makes an audio tap on this Mac.
+# usage: Scripts/privacy-probe/speakers.sh [REPORT]   (default .build/privacy-probe/speakers-report.txt; appended to)
+#        Scripts/privacy-probe/speakers.sh --build-only  (compiles, runs nothing; what an agent may run)
+set -u
+ROOT=${0:A:h:h:h}
+HERE=${0:A:h}
+OUT=$ROOT/.build/privacy-probe
+mkdir -p $OUT
+swiftc -O -o $OUT/speakers $HERE/speakers.swift || exit 1
+if otool -L $OUT/speakers | grep -q VideoToolbox; then print -r -- "REFUSED: speakers links VideoToolbox"; exit 1; fi
+if [[ ${1:-} == --build-only ]]; then print -r -- "Built $OUT/speakers; nothing run."; exit 0; fi
+if [[ ! -t 0 || ! -t 1 ]]; then
+  print -r -- "REFUSED: no terminal. This probe makes an audio tap and plays a sound: only Noah runs it, from Terminal.app."
+  exit 2
+fi
+for p in Sill SillMenuBar SillHost; do
+  if pgrep -x $p >/dev/null; then print -r -- "REFUSED: $p is running. Quit it first."; exit 2; fi
+done
+REPORT=${1:-$OUT/speakers-report.txt}
+{ print -r -- "== speakers probe $(date '+%Y-%m-%d %H:%M:%S'), macOS $(sw_vers -productVersion)"; $OUT/speakers; } 2>&1 | tee -a $REPORT
+print -n "Did the speakers go quiet in spell 2 only (y/n)? "; read answer; print -r -- "Noah: quiet in spell 2 only: $answer" >> $REPORT
+print -r -- "Written to $REPORT"
```

**File**: `Scripts/privacy-probe/speakers.swift` (added, +88/-0)
```diff
@@ -0,0 +1,88 @@
+// TEST ONLY, NOAH ONLY (Scripts/privacy-probe/speakers.sh runs it): run 9's question about Silence this Mac's speakers
+// too (PR #459, known defect 2 of PR #400). A sound plays (afplay, a system sound, in a loop) while ScreenCaptureKit
+// captures this Mac's sound as Send Audio does, 4 s without a tap, then 4 s with a muted tap of every app's sound made as
+// Sill's SpeakerTap makes it, then 4 s without. It prints the capture's loudness in each spell and System Audio
+// Recording as TCC says it; the person says whether the speakers went quiet in the middle spell.
+import AVFoundation
+import CoreAudio
+import Foundation
+import ScreenCaptureKit
+
+final class Loudness: NSObject, SCStreamOutput, @unchecked Sendable {
+    private let lock = NSLock()
+    private var sum = 0.0, count = 0
+    func stream(_ stream: SCStream, didOutputSampleBuffer buffer: CMSampleBuffer, of type: SCStreamOutputType) {
+        guard type == .audio, let block = CMSampleBufferGetDataBuffer(buffer) else { return }
+        var length = 0
+        var pointer: UnsafeMutablePointer<Int8>?
+        guard CMBlockBufferGetDataPointer(block, atOffset: 0, lengthAtOffsetOut: nil, totalLengthOut: &length, dataPointerOut: &pointer) == noErr,
+              let pointer else { return }
+        let floats = UnsafeBufferPointer(start: UnsafeRawPointer(pointer).assumingMemoryBound(to: Float.self), count: length / 4)
+        var s = 0.0
+        for f in floats { s += Double(f * f) }
+        lock.lock(); sum += s; count += floats.count; lock.unlock()
+    }
+    func take() -> Double {
+        lock.lock(); defer { sum = 0; count = 0; lock.unlock() }
+        return count == 0 ? -1 : (sum / Double(count)).squareRoot()
+    }
+}
+
+func tcc() -> String {
+    guard let h = dlopen("/System/Library/PrivateFrameworks/TCC.framework/Versions/A/TCC", RTLD_NOW),
+          let p = dlsym(h, "TCCAccessPreflight") else { return "not readable (TCCAccessPreflight not found)" }
+    typealias Preflight = @convention(c) (CFString, CFDictionary?) -> Int
+    return "TCCAccessPreflight says \(unsafeBitCast(p, to: Preflight.self)("kTCCServiceAudioCapture" as CFString, nil)) (0 allowed, 1 denied, else not asked)"
+}
+
+@available(macOS 14.2, *)
+func makeTap() -> (AudioObjectID, AudioObjectID, AudioDeviceIOProcID?)? {
+    let d = CATapDescription(stereoGlobalTapButExcludeProcesses: [])
+    d.name = "Sill probe"; d.isPrivate = true; d.muteBehavior = .mutedWhenTapped
+    var tap = AudioObjectID(kAudioObjectUnknown), dev = AudioObjectID(kAudioObjectUnknown)
+    var st = AudioHardwareCreateProcessTap(d, &tap)
+    guard st == noErr else { print("tap: error \(st)"); return nil }
+    let agg: [String: Any] = [kAudioAggregateDeviceNameKey: "Sill probe", kAudioAggregateDeviceUIDKey: "me.saffer.sill.probe.\(UUID().uuidString)",
+                              kAudioAggregateDeviceIsPrivateKey: true, kAudioAggregateDeviceIsStackedKey: false,
+                              kAudioAggregateDeviceTapAutoStartKey: true,
+                              kAudioAggregateDeviceTapListKey: [[kAudioSubTapUIDKey: d.uuid.uuidString, kAudioSubTapDriftCompensationKey: true]]]
+    st = AudioHardwareCreateAggregateDevice(agg as CFDictionary, &dev)
+    guard st == noErr else { print("aggregate: error \(st)"); AudioHardwareDestroyProcessTap(tap); return nil }
+    var proc: AudioDeviceIOProcID?
+    st = AudioDeviceCreateIOProcIDWithBlock(&proc, dev, DispatchQueue(label: "probe")) { _, _, _, _, _ in }
+    if st == noErr, let proc { st = AudioDeviceStart(dev, proc) }
+    print("tap made, its reader started: \(st == noErr ? "yes" : "error \(st)")")
+    return (tap, dev, proc)
+}
+
+guard #available(macOS 14.2, *) else { print("macOS 14.2 or later is needed (no process taps before it)."); exit(0) }
+print("System Audio Recording for this Terminal: \(tcc())")
+let player = Process()
+player.executableURL = URL(fileURLWithPath: "/bin/zsh")
+player.arguments = ["-c", "while true; do afplay /System/Library/Sounds/Submarine.aiff; done"]
+try player.run()
+let loud = Loudness()
+let content = try await SCShareableContent.excludingDesktopWindows(false, onScreenWindowsOnly: true)
+guard let display = content.displays.first else { print("no display"); player.terminate(); exit(1) }
+let config = SCStreamConfiguration()
+config.capturesAudio = true; config.excludesCurrentProcessAudio = true; config.width = 64; config.height = 64
+let stream = SCStream(filter: SCContentFilter(display: display, excludingWindows: []), configuration: config, delegate: nil)
+try stream.addStreamOutput(loud, type: .audio, sampleHandlerQueue: DispatchQueue(label: "audio"))
+try await stream.startCapture()
+func spell(_ name: String) async {
+    _ = loud.take()
+    try? await Task.sleep(for: .seconds(4))
+    print(String(format: "%@: the capture's loudness (RMS) %.4f", name, loud.take()))
+}
+await spell("1. no tap (the sound should play)")
+let made = makeTap()
+await spell("2. the muted tap (t
```

**File**: `Sources/SillHost/DarkenPolicy.swift` (modified, +355/-41)
```diff
@@ -27,19 +27,27 @@ import StreamProtocol
 ///   lift, unless a session that counts comes back meanwhile (one line each). If that departure also started the lock's
 ///   wait (no session at all left, Lock this Mac when the last device leaves on: `lockFollows`), the dark holds at its
 ///   end while the lock is under way (`lockHolds`: PrivacyPolicy's wait or confirmation pending), so the room never sees
-///   the desktop between the dark and the lock screen; never longer than `lockGrace` (the lock's 30 s) + `lockConfirm` +
-///   `holdSlack` after the departure (R0: the screen never stays dark). With no lock to follow (`lightsAtKey`), the
+///   the desktop between the dark and the lock screen; never longer than `lockGrace` (the lock's longest wait, 30 s:
+///   Wait before locking is 5 or 30 s, a drop's 30 whatever it says) + `lockConfirm` + `holdSlack` after the departure
+///   (R0: the screen never stays dark). A lock after 5 s that comes before the dark's own 30 s leaves the black under
+///   the lock screen until that wait ends. With no lock to follow (`lightsAtKey`), the
 ///   wait's hint says when the screen comes back, and a key or click on this Mac lights it at once and locks nothing:
 ///   the lock at a key is for while a device is connected. With a lock to follow, a key or click locks, as before.
-///   Whether a device left on purpose cannot be told without a change to the wire (a device's own Disconnect and its
-///   liveness check both close the connection cleanly, and the second reconnects), so every departure waits the same.
 ///   **The Virtual Desktop first** (2026-11-29; Noah: its wait "a choice in Settings of 5 or 30 seconds, with 5 as the
 ///   default", HostConfig.virtualDesktopWait): its grace and this wait start at the same departure, and macOS dims the
 ///   screens as it removes a display. So when the wait ends with no lock to hold for while Sill's own display goes
 ///   (`sillDisplayGoes`: its removal due within `displaysHold`, under way, or done less than `displaysReport` ago; the
 ///   coordinator's, VirtualDesktopLife's rule), the dark holds (`displaysHoldSince`, one line) until it has gone and the
 ///   displays have been still `displaysSettle` (`displaysSettling`: Sill.app's DisplayChanges), never longer than
 ///   `displaysHold` past the wait (R0). A key or click lights it at once then too. A display change alone never holds it.
+/// - **A dropped connection** (rule 6, run 9; PR #400's known defect 1: with the 5 s wait, a connection that dropped
+///   showed the desktop to the room until it came back): a departure is a leave only when the device ended its session
+///   itself while the Mac still heard it and its link drained (`dropped`: StreamServer's `Departure`); then the wait is
+///   Settings' choice. Any other (the Mac's own drop for silence or a stalled link, a timeout, an end after silence) is a
+///   drop, and with Stay dark 30 seconds if a connection drops on (`coversDrops`) the black stays `dropWait`, the old
+///   cover. How a connection ends on the wire tells nothing (a close with frames unread is a reset on macOS, as a crash
+///   is); a device that ends its own session does it while it still pings four times a second. Either wait ends into the
+///   Virtual Desktop first's hold, and an unlock here ends that hold as it ends the waits (rule 8, raw or settled).
 /// - **Someone at the Mac** (rule 7, `local`): while the windows are up and the Mac reads unlocked, a key or a click Sill
 ///   did not post (`ownEvent`: it carries neither `eventTag` nor Sill's own process as its source) asks `lock` with the
 ///   switch "A key or click on this Mac locks it" on (at most once per `lockConfirm`), and shows the hint; with it off,
@@ -51,7 +59,26 @@ import StreamProtocol
 ///   Mac's own unless a paired device's input was posted at the locked screen within `remoteUnlockWindow` before it
 ///   (LockPolicy lets only a paired session type there); off console nothing is posted, so a return to the console is
 ///   always the Mac's own. The Mac's own: the windows lift and stay down until no session at all is connected, or a
-///   switch of darkening changes. The device's: the screen stays dark.
+///   switch of darkening changes; with no session connected at that unlock (in the wait or the hold after the last
+///   device left) the waits end and nothing is kept, so the next device to connect darkens as usual (Noah's test,
+///   2026-12-08). The device's: the screen stays dark. Decided at the raw unlock (run 9, known defect
+///   7: `raw`, SessionLock's every witness saying unlocked, the session dictionary included), not 2 s later at the
+///   gate's settled one, which keeps the devices' view from flapping when macOS locks itself again just after a return
+///   to the console; the person at the Mac has just unlocked. Witnesses that say locked again before the settle ends
+///   take a takeback made then back (the black up again, under the lock screen).
```

---

### Incident Patch 3: `68859e39` (2026-12-08)
**Commit Message**: CI: the build job's limit 60 minutes, not 30: set B's pure checks run past 26

The pure checks step took 21 minutes on main (run of 1f1aaa3d) and was cancelled at
26 minutes twice on this branch (runs 48012677182, 48011000558), before the iOS build.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `.github/workflows/ci.yml` (modified, +3/-1)
```diff
@@ -55,7 +55,9 @@ jobs:
     # with: macOS 27 with Xcode 27.0, Xcode_27.1_beta.app and a 27.2 beta, a public preview, in
     # October 2026. macos-latest (macOS 26) has Xcode 26.6 at most. See docs/release-checklist.md.
     runs-on: xcode-27
-    timeout-minutes: 30
+    # 60 since set B (2026-12-08): the pure checks alone took 21 minutes on main and over 26 with set B's,
+    # so the 30 this had cancelled the job before the iOS build.
+    timeout-minutes: 60
     steps:
       - name: Check out
         uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

#### Recent Merged Pull Requests:
- **PR #491** (2026-12-09): Settings › Permissions: Removable Volumes' row; iOS Info.plists name each key once (@Saffsanity)
- **PR #490** (2026-12-09): Version 0.7.0 for both apps, the 0.7 release (@Saffsanity)
- **PR #488** (2026-12-08): Tour: What's New covers 0.7's switches, and Trackpad mode's own card (on #487) (@Saffsanity)
- **PR #487** (2026-12-08): 0.7, set B: recording to Files, files and photos both ways, Pencil pressure and tilt, pinch choices, clipboard images (@Saffsanity)
- **PR #460** (2026-12-08): Virtual Desktop: its wait a choice in Settings, 5 or 30 seconds (5 by default) (@Saffsanity)
- **PR #459** (2026-12-08): Privacy: the darkening's known defects, fixed or explained (on #400) (@Saffsanity)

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

## X. Merge main (70896467: set B, the tour pass) into privacy-darken-fixes

**RULE**:
When implementing operations in `.github/workflows/ci.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Saffsanity/sill. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `508a2bda`: Merge main (70896467: set B, the tour pass) into privacy-darken-fixes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    # 60 since set B (2026-12-08): the pure checks alone took 21 minutes on main and over 26 with set B's,
    # so the 30 this had cancelled the job before the iOS build.
    timeout-minutes: 60
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    timeout-minutes: 30
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `508a2bda` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
