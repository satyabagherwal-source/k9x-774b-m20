# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: duongductrong-snapzy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "duongductrong-snapzy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T10:59:28.593Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-duongductrong-snapzy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duongductrong-snapzy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T10:59:28.593Z`  
> **Learning ID**: `LEARN-EVO-duongductrong-snapzy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from duongductrong-snapzy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/duongductrong-snapzy-learnings.md`  
> **Source**: github ([https://github.com/duongductrong/Snapzy](https://github.com/duongductrong/Snapzy))  
> **Source Version**: `d7d196aa`  
> **License**: BSD-3-Clause  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T10:59:19.216Z  
> **Learning ID**: `learn-github-duongductrong-snapzy`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): duongductrong/Snapzy

> **Canonical Artifact**: `07_PROJECT_LEARNING/duongductrong-snapzy-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/duongductrong/Snapzy](https://github.com/duongductrong/Snapzy))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T10:59:19.210Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `duongductrong/Snapzy`
- **Description**: An open-source native macOS screenshot and screen recording app. A CleanShot X alternative.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 3747 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Packages/SnapzyCLIKit/Sources/SnapzyCLICore/Commands/AutomationCommand.swift`
```
//
//  AutomationCommand.swift
//  SnapzyCLICore
//
//  `automation list|run`. Runs an automation exactly as its shortcut would
//  (capture, then its steps) and waits for the result, or runs its steps on
//  files passed with `--file`. Only automations with "Allow URL scheme, command
//  line and Shortcuts" turned on can be run.
//

import ArgumentParser
import Foundation
import SnapzyCLIClient
import SnapzyCLIProtocol

struct AutomationCommand: AsyncParsableCommand {
  static let configuration = CommandConfiguration(
    commandName: "automation",
    abstract: "List and run Snapzy automations.",
    subcommands: [List.self, Run.self]
  )

  /// An area selection waits for the user, so `run` waits longer than other requests.
  static let defaultRunTimeout: TimeInterval = 300

  struct List: AsyncParsableCommand {
    static let configuration = CommandConfiguration(
      commandName: "list",
      abstract: "List automations; the ones `automation run` can start come first."
    )

    @OptionGroup var global: GlobalOptions

    func run() async throws {
      try await CommandRunner.run(global) { client, renderer in
        let list = try AutomationCommand.call(
          client,
          .automationList,
          params: CLIEmpty(),
          as: CLIAutomationList.self,
          timeout: client.requestTimeout
        )
        try StandardStreams.write(renderer.render(list))
      }
    }
  }

  struct Run: AsyncParsableCommand {
    static let configuration = CommandConfiguration(
      commandName: "run",
      abstract: "Run an automation and wait for it to finish.",
      discussion: """
      Without --file the automation's capture starts (an area automation waits for \
      your selection) and its steps run on the result. With --file the capture is \
      skipped and the steps run on those files; the files are never modified.

      The automation must have "Allow URL scheme, command line and Shortcuts" turned \
      on in Settings → Automations. --timeout defaults to 300 seconds here.

      Exits 0 when the steps ran, 1 when a step failed (for example the upload), and \
      6 when the capture was cancelled.
      """
    )

    @OptionGroup var global: GlobalOptions

    @Argument(help: "Automation id, or its name (case-insensitive).")
    var automation: String

    @Option(name: .customLong("file"), help: "Run on this image or video instead of capturing. Repeatable.")
    var files: [String] = []

    mutating func validate() throws {
      guard !automation.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty else {
        throw ValidationError("Pass an automation id or name.")
      }
      if files.contains(where: { $0.isEmpty }) {
        throw ValidationError("--file needs a path.")
      }
    }

    var requestTimeout: TimeInterval {
      global.timeoutOverride ?? AutomationCommand.defaultRunTimeout
    }

    func run() async throws {
      let currentDirectory = URL(fileURLWithPath: FileManager.default.currentDirectoryPath, isDirectory: true)
      var paths: [String] = []
      // Before connecting, so a typo never launches Snapzy or shows the approval prompt.
      try await CommandRunner.reportingErrors(global.renderer) {
        paths = try AutomationCommand.resolveFiles(files, currentDirectory: currentDirectory)
      }
      let params = CLIAutomationRunParams(ref: automation, files: paths.isEmpty ? nil : paths)

      try await CommandRunner.run(global) { client, renderer in
        let result = try AutomationCommand.call(
          client,
          .automationRun,
          params: params,
          as: CLIAutomationRunResult.self,
          timeout: requestTimeout
        )
        try StandardStreams.write(renderer.render(result))
        let code = AutomationCommand.exitCode(for: result)
        if code != 0 {
          throw ExitCode(code)
        }
      }
    }
  }

  // MARK: - Helpers

  /// Calls an `automation.*` method, turning an older Snapzy's answer into an update hint.
  static func call<Result: Codable & Sendable>(
    _ client: CLIClient,
    _ method: CLIMethod,
    params: some Codable & Sendable,
    as resultType: Result.Type,
    timeout: TimeInterval
  ) throws -> Result {
    if client.hello.protocolVersion < .automations {
      throw updateRequired(appVersion: client.hello.appVersion)
    }
    do {
      return try client.call(method, params: params, as: resultType, timeout: timeout)
    } catch let error as CLIError {
      throw translate(error, appVersion: client.hello.appVersion)
    }
  }

  static func translate(_ error: CLIError, appVersion: String) -> CLIError {
    error.code == .unknownMethod ? updateRequired(appVersion: appVersion) : error
  }

  static func updateRequired(appVersion: String) -> CLIError {
    let running = appVersion.isEmpty ? "The running Snapzy" : "Snapzy \(appVersion)"
    return CLIError(
      .unknownMethod,
      "Update Snapzy to use automations",
      hint: "\(running) does not support `snapzy automation`; use Check for Updates in Snapzy"
    )
  }

  /// Absolute, standardized paths of existing regular files.
  static func resolveFiles(
    _ paths: [String],
    currentDirectory: URL,
    fileManager: FileManager = .default
  ) throws -> [String] {
    try paths.map { raw in
      let expanded = (raw as NSString).expandingTildeInPath
      let url = expanded.hasPrefix("/")
        ? URL(fileURLWithPath: expanded)
        : currentDirectory.appendingPathComponent(expanded)
      let path = url.standardizedFileURL.path

      var isDirectory: ObjCBool = false
      guard fileManager.fileExists(atPath: path, isDirectory: &isDirectory) else {
        throw CLIError(.targetNotFound, "No file at \(path)")
      }
      guard !isDirectory.boolValue else {
        throw CLIError(.invalidArguments, "\(path) is a directory", hint: "Pass image or video files to --file")
      }
      return path
    }
  }

  /// 0 when the steps ran, 1 when one failed, 6 when the capture was cancelled.
  static func exitCode(for result: CLIAutomationRunResult) -> Int32 {
    switch result.state {
    case .cancelled: cancelledExitCode
    case .finished: result.isError ? CLIErrorCode.internal.exitCode : 0
    }
  }

  /// Reserved in CLIError's table for "user cancelled an interactive flow".
  static let cancelledExitCode: Int32 = 6
}

```

### Core Architecture Module: `Packages/SnapzyCLIKit/Sources/SnapzyCLICore/Commands/Capture/AreaCommand.swift`
```
//
//  AreaCommand.swift
//  SnapzyCLICore
//

import ArgumentParser
import SnapzyCLIProtocol

struct AreaCommand: AsyncParsableCommand {
  static let configuration = CommandConfiguration(
    commandName: "area",
    abstract: "Capture a rectangle of the screen.",
    discussion: """
    Coordinates are global points with the origin at the top-left of the main \
    display, the same space as the frames printed by `snapzy list`.
    """
  )

  @OptionGroup var global: GlobalOptions
  @OptionGroup var output: CaptureOutputOptions
  @OptionGroup var selection: AreaSelectionOptions

  func run() async throws {
    try await CaptureCommand.run(
      .captureArea,
      params: CaptureAreaParams(rect: selection.rect, options: output.captureOptions()),
      output: output,
      global: global
    )
  }
}

```

### Core Architecture Module: `Packages/SnapzyCLIKit/Sources/SnapzyCLICore/Commands/Capture/CaptureCommand.swift`
```
//
//  CaptureCommand.swift
//  SnapzyCLICore
//
//  `capture screen|window|area`. Captures never open Quick Access, touch the
//  clipboard or history; the file path comes back in the result.
//

import ArgumentParser
import Foundation
import SnapzyCLIClient
import SnapzyCLIProtocol

struct CaptureCommand: AsyncParsableCommand {
  static let configuration = CommandConfiguration(
    commandName: "capture",
    abstract: "Capture a display, a window or an area without user interaction.",
    subcommands: [ScreenCommand.self, WindowCommand.self, AreaCommand.self]
  )

  static func run(
    _ method: CLIMethod,
    params: some Codable & Sendable,
    output: CaptureOutputOptions,
    global: GlobalOptions
  ) async throws {
    let destination = OutputDestination.resolve(
      output.output,
      currentDirectory: URL(fileURLWithPath: FileManager.default.currentDirectoryPath, isDirectory: true)
    )
    let writer = OutputWriter()
    try await CommandRunner.reportingErrors(global.renderer) {
      try writer.preflight(destination, force: output.force)
    }

    try await CommandRunner.run(global) { client, renderer in
      let result = try client.call(method, params: params, as: CLICaptureResult.self)
      let written = try writer.apply(result, to: destination, force: output.force) { data in
        do {
          try FileHandle.standardOutput.write(contentsOf: data)
        } catch {
          throw CLIError(.internal, "Could not write the image to stdout: \(error.localizedDescription)")
        }
      }

      if destination == .standardOutput {
        // stdout carries the image; metadata goes to stderr only when asked.
        if global.json {
          try StandardStreams.writeError(OutputRenderer(mode: .json(pretty: false)).render(written))
        }
      } else {
        try StandardStreams.write(renderer.render(written))
      }
    }
  }
}

struct CaptureOutputOptions: ParsableArguments {
  @Option(
    name: [.short, .long],
    help: ArgumentHelp(
      "Where to write the capture: a file, a directory (trailing /), or - for stdout.",
      discussion: "Without it the file stays in Snapzy's staging folder for 24 hours."
    )
  )
  var output: String?

  @Option(help: "Image format. Defaults to the --output extension, else png.")
  var format: CLIImageFormat?

  @Option(help: "JPEG, HEIC or AVIF quality, 0 to 1.")
  var quality: Double?

  @Option(name: .customLong("max-dimension"), help: "Downscale so the longest edge is at most this many pixels.")
  var maxDimension: Int?

  @Flag(help: "Include the mouse cursor.")
  var cursor = false

  @Flag(help: "Overwrite existing files at --output.")
  var force = false

  mutating func validate() throws {
    let format = try resolvedFormat()
    if let quality {
      guard (0 ... 1).contains(quality) else { throw ValidationError("--quality must be between 0 and 1.") }
      guard format.acceptsQuality else { throw ValidationError("--quality only applies to jpg, heic and avif output.") }
    }
    if let maxDimension, maxDimension <= 0 {
      throw ValidationError("--max-dimension must be greater than 0.")
    }
  }

  func resolvedFormat() throws -> CLIImageFormat {
    let outputExtension = output
      .flatMap { $0 == "-" || $0.hasSuffix("/") ? nil : URL(fileURLWithPath: $0).pathExtension }
      .flatMap(CLIImageFormat.init(fileExtension:))

    switch (format, outputExtension) {
    case let (format?, outputExtension?) where format != outputExtension:
      throw ValidationError(
        "--format \(format.fileExtension) does not match the --output extension .\(outputExtension.fileExtension)."
      )
    case let (format?, _):
      return format
    case let (nil, outputExtension?):
      return outputExtension
    case (nil, nil):
      return .png
    }
  }

  func captureOptions(windowShadow: Bool = true) throws -> CaptureOptions {
    try CaptureOptions(
      format: resolvedFormat(),
      quality: quality,
      maxDimension: maxDimension,
      showCursor: cursor,
      windowShadow: windowShadow
    )
  }
}

```

### Core Architecture Module: `Packages/SnapzyCLIKit/Sources/SnapzyCLICore/Commands/Capture/ScreenCommand.swift`
```
//
//  ScreenCommand.swift
//  SnapzyCLICore
//

import ArgumentParser
import SnapzyCLIProtocol

struct ScreenCommand: AsyncParsableCommand {
  static let configuration = CommandConfiguration(
    commandName: "screen",
    abstract: "Capture a whole display, or every display."
  )

  @OptionGroup var global: GlobalOptions
  @OptionGroup var output: CaptureOutputOptions
  @OptionGroup var selection: DisplaySelectionOptions

  func run() async throws {
    try await CaptureCommand.run(
      .captureScreen,
      params: CaptureScreenParams(display: selection.display, options: output.captureOptions()),
      output: output,
      global: global
    )
  }
}

```

### Core Architecture Module: `Packages/SnapzyCLIKit/Sources/SnapzyCLICore/Commands/Capture/WindowCommand.swift`
```
//
//  WindowCommand.swift
//  SnapzyCLICore
//

import ArgumentParser
import SnapzyCLIProtocol

struct WindowCommand: AsyncParsableCommand {
  static let configuration = CommandConfiguration(
    commandName: "window",
    abstract: "Capture one window, even when other windows cover it.",
    discussion: "Pick the window with exactly one of --id, --app or --active."
  )

  @OptionGroup var global: GlobalOptions
  @OptionGroup var output: CaptureOutputOptions
  @OptionGroup var selection: WindowSelectionOptions

  @Flag(name: .customLong("no-shadow"), help: "Capture without the window shadow.")
  var noShadow = false

  func run() async throws {
    try await CaptureCommand.run(
      .captureWindow,
      params: CaptureWindowParams(
        window: selection.selector(),
        options: output.captureOptions(windowShadow: !noShadow)
      ),
      output: output,
      global: global
    )
  }
}

```

### Core Architecture Module: `Packages/SnapzyCLIKit/Sources/SnapzyCLICore/Commands/DoctorCommand.swift`
```
//
//  DoctorCommand.swift
//  SnapzyCLICore
//
//  Explains why `snapzy` can or cannot capture: which app it talks to,
//  whether it is on PATH, whether Snapzy is reachable, and the app's status.
//  Never launches Snapzy — a stopped app is reported, not fixed.
//

import ArgumentParser
import Foundation
import SnapzyCLIClient
import SnapzyCLIProtocol

struct DoctorCheck: Codable, Equatable {
  let name: String
  let ok: Bool
  let detail: String
  let hint: String?
  /// Set when this failure should decide the exit code; advisory checks
  /// (like PATH) can fail without failing `doctor`.
  let failureCode: CLIErrorCode?

  static func pass(_ name: String, _ detail: String) -> DoctorCheck {
    DoctorCheck(name: name, ok: true, detail: detail, hint: nil, failureCode: nil)
  }

  static func fail(_ name: String, _ detail: String, hint: String?, code: CLIErrorCode?) -> DoctorCheck {
    DoctorCheck(name: name, ok: false, detail: detail, hint: hint, failureCode: code)
  }
}

struct DoctorReport: Codable, Equatable, HumanReadable {
  let checks: [DoctorCheck]

  /// The first failure that carries a code, or nil when everything required passed.
  var failureCode: CLIErrorCode? {
    checks.first { !$0.ok && $0.failureCode != nil }?.failureCode
  }

  var humanDescription: String {
    checks.map { check in
      var line = "\(check.ok ? "✓" : "✗") \(check.name): \(check.detail)"
      if let hint = check.hint {
        line += "\n    hint: \(hint)"
      }
      return line
    }.joined(separator: "\n")
  }
}

struct DoctorCommand: AsyncParsableCommand {
  static let configuration = CommandConfiguration(
    commandName: "doctor",
    abstract: "Check that snapzy can reach Snapzy and capture."
  )

  @OptionGroup var global: GlobalOptions

  func run() async throws {
    var checks: [DoctorCheck] = []
    let executable = Bundle.main.executableURL?.resolvingSymlinksInPath()
    checks.append(.pass("cli", "\(CLIVersion.current) at \(executable?.path ?? "unknown")"))
    checks.append(Doctor.pathCheck(
      path: ProcessInfo.processInfo.environment["PATH"] ?? "",
      executable: executable,
      commandName: Doctor.commandName(for: executable),
      caskInstalled: Doctor.isCaskInstall(executable: executable)
    ))

    let location: AppLocation
    do {
      location = try AppLocator.locate()
      checks.append(.pass("app", "\(location.appURL.path) (\(location.bundleID))"))
    } catch let error as CLIError {
      checks.append(.fail("app", error.message, hint: error.hint, code: error.code))
      return try finish(checks)
    }

    // Never launch from doctor; say what could not be checked instead of
    // reporting success for a server that may not accept requests.
    let socketPath = SocketLocation.path(forAppBundleID: location.bundleID)
    guard AppLauncher.Environment.live.isAppRunning(location.bundleID) else {
      checks.append(.fail(
        "connection",
        "Snapzy is not running, so command line access, onboarding and permissions were not checked "
          + "(socket: \(socketPath))",
        hint: "Open Snapzy, then run `snapzy doctor` again",
        code: nil
      ))
      return try finish(checks)
    }

    var options = global.sessionOptions
    options.allowsLaunch = false
    let client: CLIClient
    do {
      client = try await CLISession.open(options)
    } catch let error as CLIError {
      checks.append(.fail("connection", error.message, hint: error.hint, code: error.code))
      return try finish(checks)
    }
    defer { client.close() }
    checks.append(.pass(
      "connection",
      "Snapzy \(client.hello.appVersion) on \(socketPath)"
    ))

    do {
      checks += try Doctor.statusChecks(client.call(.systemStatus, as: CLIStatus.self))
    } catch let error as CLIError {
      checks.append(.fail("status", error.message, hint: error.hint, code: error.code))
    }
    try finish(checks)
  }

  private func finish(_ checks: [DoctorCheck]) throws {
    let report = DoctorReport(checks: checks)
    try StandardStreams.write(global.renderer.render(report))
    if let code = report.failureCode {
      throw ExitCode(code.exitCode)
    }
  }
}

/// Pure pieces of `doctor`, kept separate for tests.
enum Doctor {
  /// `snapzy-debug` for the helper inside a Debug build, else `snapzy`.
  static func commandName(for executable: URL?) -> String {
    let bundleID = executable
      .flatMap(AppLocator.enclosingAppBundle(forExecutableAt:))
      .flatMap(AppLocator.bundleIdentifier(ofAppAt:))
    return CommandName.forAppBundleID(bundleID)
  }

  /// Links this exact binary, so the hint is right for Debug builds and
  /// apps outside /Applications too.
  static func installHint(for executable: URL?, commandName: String = CommandName.release) -> String {
    let helper = executable?.path ?? "/Applications/Snapzy.app/Contents/Helpers/snapzy"
    let quoted = "'" + helper.replacingOccurrences(of: "'", with: "'\\''") + "'"
    return "sudo mkdir -p /usr/local/bin && sudo ln -sfn \(quoted) /usr/local/bin/\(commandName)"
  }

  static let homebrewHint = "Snapzy came from Homebrew, which links snapzy: run `brew reinstall --cask snapzy`"
  static let homebrewCaskroomPaths = ["/opt/homebrew/Caskroom/snapzy", "/usr/local/Caskroom/snapzy"]

  /// Whether this binary is inside the cask's `Snapzy.app` (not a Debug or
  /// renamed copy), so Homebrew should link it rather than `ln -s` by hand.
  static func isCaskInstall(
    executable: URL?,
    caskroomPaths: [String] = homebrewCaskroomPaths,
    fileManager: FileManager = .default
  ) -> Bool {
    guard let executable, executable.path.hasSuffix("/Snapzy.app/Contents/Helpers/snapzy") else { return false }
    return caskroomPaths.contains { fileManager.fileExists(atPath: $0) }
  }

  /// Whether `commandName` on PATH is this binary. Advisory: agents can always use the full path.
  static func pathCheck(
    path: String,
    executable: URL?,
    commandName: String = CommandName.release,
    caskInstalled: Bool = false,
    fileManager: FileManager = .default
  ) -> DoctorCheck {
    let found = path.split(separator: ":").lazy
      .map { URL(fileURLWithPath: String($0)).appendingPathComponent(commandName) }
      .first { candidate in
        var isDirectory: ObjCBool = false
        return fileManager.fileExists(atPath: candidate.path, isDirectory: &isDirectory)
          && !isDirectory.boolValue
          && fileManager.isExecutableFile(atPath: candidate.path)
      }

    guard let found else {
      let hint = caskInstalled ? homebrewHint : installHint(for: executable, commandName: commandName)
      return .fail("path", "\(commandName) is not on PATH", hint: hint, code: nil)
    }
    let resolved = found.resolvingSymlinksInPath()
    guard let executable, resolved.path != executable.path else {
      return .pass("path", "\(found.path) → \(resolved.path)")
    }
    return .fail(
      "path",
      "\(found.path) runs \(resolved.path), not this \(commandName)",
      hint: "Point the link at the Snapzy.app you use: \(installHint(for: executable, commandName: commandName))",
      code: nil
    )
  }

  static func statusChecks(_ status: CLIStatus) -> [DoctorCheck] {
    var checks: [DoctorCheck] = []

    checks.append(status.cliEnabled
      ? .pass("command line access", "enabled")
      : .fail(
        "command line access",
        "disabled",
        hint: "Enable Settings → Command Line → Command line access",
        code: .disabled
      ))

    checks.append(status.onboardingCompleted
      ? .pass("onboarding", "completed")
      : .fail("onboarding", "not completed", hint: "Open Snapzy and finish setup", code: .onboardingIncomplete))

    switch status.screenRecordingPermission {
    case .granted:
      checks.append(.pass("screen recording", "granted"))
    case .denied:
      checks.append(.fail(
        "screen recording",
        "not granted",
        hint: "System Settings → Privacy & Security → Screen & System Audio Recording → enable Snapzy",
        code: .permissionDenied
      ))
    case .unavailable:
      checks.append(.fail(
        "screen recording",
        "granted but not usable yet",
        hint: "Relaunch Snapzy. If that does not help, remove Snapzy from System Settings → Privacy & Security → "
          + "Screen & System Audio Recording and add it again",
        code: .permissionDenied
      ))
    }

    switch status.authorization {
    case .allowed:
      checks.append(.pass("authorization", "this app is allowed"))
    case .undetermined:
      checks.append(.pass("authorization", "not asked yet; Snapzy asks on the first capture"))
    case .denied:
      checks.append(.fail(
        "authorization",
        "this app was denied",
        hint: "Remove it from Settings → Command Line → Allowed apps, then retry",
        code: .notAuthorized
      ))
    }
    return checks
  }
}

```

### Core Architecture Module: `Packages/SnapzyCLIKit/Sources/SnapzyCLICore/Commands/ListCommand.swift`
```
//
//  ListCommand.swift
//  SnapzyCLICore
//
//  Discovery for agents: which displays, windows and apps can be captured.
//  Window IDs and frames feed straight into `capture window --id` and
//  `capture area --rect`.
//

import ArgumentParser
import SnapzyCLIProtocol

struct ListCommand: AsyncParsableCommand {
  static let configuration = CommandConfiguration(
    commandName: "list",
    abstract: "List displays, windows or apps.",
    subcommands: [Displays.self, Windows.self, Apps.self]
  )

  struct Displays: AsyncParsableCommand {
    static let configuration = CommandConfiguration(
      commandName: "displays",
      abstract: "List connected displays."
    )

    @OptionGroup var global: GlobalOptions

    func run() async throws {
      try await CommandRunner.run(global) { client, renderer in
        let list = try client.call(.listDisplays, as: CLIDisplayList.self)
        try StandardStreams.write(renderer.render(list))
      }
    }
  }

  struct Windows: AsyncParsableCommand {
    static let configuration = CommandConfiguration(
      commandName: "windows",
      abstract: "List windows, front to back."
    )

    @OptionGroup var global: GlobalOptions

    @Option(help: "Only windows of this app (name or bundle ID).")
    var app: String?

    @Flag(help: "Include windows that are not on screen.")
    var all = false

    func run() async throws {
      try await CommandRunner.run(global) { client, renderer in
        let list = try client.call(
          .listWindows,
          params: ListWindowsParams(app: app, includeOffscreen: all),
          as: CLIWindowList.self
        )
        try StandardStreams.write(renderer.render(list))
      }
    }
  }

  struct Apps: AsyncParsableCommand {
    static let configuration = CommandConfiguration(
      commandName: "apps",
      abstract: "List running apps that have windows."
    )

    @OptionGroup var global: GlobalOptions

    func run() async throws {
      try await CommandRunner.run(global) { client, renderer in
        let list = try client.call(.listApps, as: CLIAppList.self)
        try StandardStreams.write(renderer.render(list))
      }
    }
  }
}

```

### Core Architecture Module: `Packages/SnapzyCLIKit/Sources/SnapzyCLICore/Commands/MCPCommand.swift`
```
//
//  MCPCommand.swift
//  SnapzyCLICore
//
//  `snapzy mcp` — the stdio MCP server Snapzy hands to an agent CLI it spawns
//  for Annotate's AI prompt. Not meant to be configured by hand: the session
//  token exists only while that prompt runs.
//

import ArgumentParser
import Foundation
import SnapzyCLIClient
import SnapzyCLIProtocol

struct MCPCommand: AsyncParsableCommand {
  static let configuration = CommandConfiguration(
    commandName: "mcp",
    abstract: "Serve Annotate's AI tools over MCP (stdio) for an agent Snapzy started.",
    discussion: """
    Snapzy starts this itself when an Annotate AI prompt runs through Claude Code,
    Codex or OpenCode. The session token comes from \(AgentSessionEnvironment.tokenKey)
    (or --session) and stops working when that prompt finishes.
    """,
    shouldDisplay: false
  )

  @Option(help: "Session token; defaults to $\(AgentSessionEnvironment.tokenKey).")
  var session: String?

  @Option(help: "Seconds to wait for each tool call.")
  var timeout: Double = 90

  func validate() throws {
    guard timeout > 0 else { throw ValidationError("--timeout must be greater than 0.") }
  }

  func run() async throws {
    let token = session ?? ProcessInfo.processInfo.environment[AgentSessionEnvironment.tokenKey]
    guard let token, !token.isEmpty else {
      StandardStreams.writeError("snapzy mcp: no session token. Snapzy starts this command itself for Annotate's AI prompt.\n")
      throw ExitCode(CLIErrorCode.invalidArguments.exitCode)
    }

    let handler = MCPMessageHandler(
      backend: SocketToolBackend(
        session: token,
        // Never launch Snapzy: the agent was started by a running Snapzy.
        options: CLISession.Options(
          requestTimeout: timeout,
          launchTimeout: 1,
          allowsLaunch: false,
          cliVersion: CLIVersion.current
        )
      ),
      serverVersion: CLIVersion.current
    )

    // One message per line; stdout carries protocol messages only.
    while let line = readLine(strippingNewline: true) {
      let trimmed = line.trimmingCharacters(in: .whitespaces)
      guard !trimmed.isEmpty else { continue }
      guard let response = await handler.handle(Data(trimmed.utf8)) else { continue }
      StandardStreams.write(String(decoding: response, as: UTF8.self) + "\n")
    }
  }
}

```

### Core Architecture Module: `Packages/SnapzyCLIKit/Sources/SnapzyCLICore/Commands/Measure/MeasureCaptureCommands.swift`
```
//
//  MeasureCaptureCommands.swift
//  SnapzyCLICore
//
//  `measure screen|window|area`: the matching `capture.*` call with settings
//  fixed for measuring (PNG, native pixels, no cursor, no window shadow), then
//  a local measurement of the staged file. Coordinates are points from the
//  captured image's top-left corner.
//

import ArgumentParser
import Foundation
import SnapzyCLIProtocol

struct MeasureKeepOptions: ParsableArguments {
  @Option(
    help: ArgumentHelp(
      "Also keep the captured PNG: a file, or a directory (trailing /).",
      discussion: "Without it the capture is deleted after measuring."
    )
  )
  var keep: String?

  @Flag(help: "Overwrite an existing file at --keep.")
  var force = false

  mutating func validate() throws {
    if let keep, keep.isEmpty || keep == "-" {
      throw ValidationError("--keep needs a file or directory path.")
    }
    // The capture is always PNG; a file named otherwise would carry the wrong format.
    if let keep, !keep.hasSuffix("/") {
      let ext = (keep as NSString).pathExtension.lowercased()
      if !ext.isEmpty, ext != "png" {
        throw ValidationError("--keep saves a PNG; use a .png name or a directory (trailing /).")
      }
    }
  }

  func destination(currentDirectory: URL) -> OutputDestination? {
    keep.map { OutputDestination.resolve($0, currentDirectory: currentDirectory) }
  }
}

enum MeasureCapture {
  /// Fixed so the image is the exact pixels the coordinates refer to.
  static let captureOptions = CaptureOptions(format: .png, maxDimension: nil, showCursor: false, windowShadow: false)

  static func run(
    _ method: CLIMethod,
    kind: CLIMeasureSource.Kind,
    params: some Codable & Sendable,
    measure: MeasureOptions,
    keep: MeasureKeepOptions,
    global: GlobalOptions
  ) async throws {
    let destination = keep.destination(
      currentDirectory: URL(fileURLWithPath: FileManager.default.currentDirectoryPath, isDirectory: true)
    )
    let writer = OutputWriter()
    if let destination {
      try await CommandRunner.reportingErrors(global.renderer) {
        try writer.preflight(destination, force: keep.force)
      }
    }

    try await CommandRunner.run(global) { client, renderer in
      let result = try MeasureSession.measureCapture(
        kind: kind,
        request: measure.request,
        keep: destination,
        force: keep.force,
        writer: writer
      ) {
        try client.call(method, params: params, as: CLICaptureResult.self)
      }
      try StandardStreams.write(renderer.render(result))
    }
  }
}

struct MeasureScreenCommand: AsyncParsableCommand {
  static let configuration = CommandConfiguration(
    commandName: "screen",
    abstract: "Capture one display and measure it."
  )

  @OptionGroup var global: GlobalOptions
  @OptionGroup var selection: DisplaySelectionOptions
  @OptionGroup var measure: MeasureOptions
  @OptionGroup var keep: MeasureKeepOptions

  mutating func validate() throws {
    if selection.display == .all {
      throw ValidationError("--display all is not supported: measure one display at a time.")
    }
  }

  func run() async throws {
    try await MeasureCapture.run(
      .captureScreen,
      kind: .screen,
      params: CaptureScreenParams(display: selection.display, options: MeasureCapture.captureOptions),
      measure: measure,
      keep: keep,
      global: global
    )
  }
}

struct MeasureWindowCommand: AsyncParsableCommand {
  static let configuration = CommandConfiguration(
    commandName: "window",
    abstract: "Capture one window (without its shadow) and measure it.",
    discussion: "Pick the window with exactly one of --id, --app or --active."
  )

  @OptionGroup var global: GlobalOptions
  @OptionGroup var selection: WindowSelectionOptions
  @OptionGroup var measure: MeasureOptions
  @OptionGroup var keep: MeasureKeepOptions

  func run() async throws {
    try await MeasureCapture.run(
      .captureWindow,
      kind: .window,
      params: CaptureWindowParams(window: selection.selector(), options: MeasureCapture.captureOptions),
      measure: measure,
      keep: keep,
      global: global
    )
  }
}

struct MeasureAreaCommand: AsyncParsableCommand {
  static let configuration = CommandConfiguration(
    commandName: "area",
    abstract: "Capture a rectangle of the screen and measure it.",
    discussion: """
    --rect is in global points (as printed by `snapzy list`); --at and --box \
    are points from the rectangle's top-left corner.
    """
  )

  @OptionGroup var global: GlobalOptions
  @OptionGroup var selection: AreaSelectionOptions
  @OptionGroup var measure: MeasureOptions
  @OptionGroup var keep: MeasureKeepOptions

  func run() async throws {
    try await MeasureCapture.run(
      .captureArea,
      kind: .area,
      params: CaptureAreaParams(rect: selection.rect, options: MeasureCapture.captureOptions),
      measure: measure,
      keep: keep,
      global: global
    )
  }
}

```

### Core Architecture Module: `Packages/SnapzyCLIKit/Sources/SnapzyCLICore/Commands/Measure/MeasureCommand.swift`
```
//
//  MeasureCommand.swift
//  SnapzyCLICore
//
//  `measure image|screen|window|area`: the Screen Ruler edge measurements from
//  the command line. `image` runs locally without Snapzy; the others take a
//  capture through Snapzy and measure it here.
//

import ArgumentParser

struct MeasureCommand: AsyncParsableCommand {
  static let configuration = CommandConfiguration(
    commandName: "measure",
    abstract: "Measure UI elements in an image or a fresh capture.",
    discussion: """
    --at x,y measures the run of same-colored pixels around a point, like \
    hovering with Screen Ruler. --box x,y,w,h shrinks a rectangle to the edges \
    of the content inside it. Coordinates are points from the top-left corner \
    of the image (pixels with --pixels).
    """,
    subcommands: [
      MeasureImageCommand.self,
      MeasureScreenCommand.self,
      MeasureWindowCommand.self,
      MeasureAreaCommand.self,
    ]
  )
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #900** (2026-12-14): **[Bug]: All-in-One area drag stutters — HUD SwiftUI re-renders on every drag event (38% of main thread)**
  *Symptoms*: ### Description  Moving (dragging) the selection area in the new **All-in-One** capture mode (⌃⇧A / `snapzy://capture/all-in-one`) stutters badly: the region and the Liquid Glass HUD visibly trail the cursor and drop frames.  Profiling a real drag shows that the main thread is ~71% busy and that the biggest single cost is **SwiftUI re-rendering the whole All-in-One HUD on every drag event** (`NSHostingView.layout` → `ViewGraphRootValueUpdater.render` → `DynamicBody.updateValue`), **38.4% of all main-thread samples**. That happens even though nothing visible in the HUD changes during a pure move: the HUD shows scope, W × H and the window title, but not the origin.  Cause in code (tag `v2.4.0-beta.5`):  1. Each drag event goes through `RecordingRegionOverlayView.handleCrossDisplayDrag` → `AllInOneCaptureController.overlay(_:didMoveRegionTo:)` → `applyLiveRegionUpdate(_:)` → `state.updateTarget(.rect(rect))` (`AllInOneCaptureController.swift` ~L777). 2. `AllInOneSessionState.target` is `@Published`, so every move fires `objectWillChange`. 3. Six HUD views hold `@ObservedObject var state: AllInOneSessionState` on the **whole** state object: `AllInOneActionBarView`, `AllInOneScopeDropdownTile`, `AllInOneGeometryPodView`, `AllInOneRatioPopoverContent`, `AllInOneOverflowDropdownTile` and `AllInOneOverflowPopoverContent` (`AllInOneActionBarView.swift` L41, 201, 324, 632, 719, 788). Every one of them re-evaluates its `body` on each event, inside a `GlassEffectContainer`. 4. The "skip 

- **Issue #867** (2026-12-15): **[Bug]: The New update made everything slower. (intel Mac)**
  *Symptoms*: ### Description  After updating to version 2.3, everything I do in the editor has become much slower. Dragging things around is especially laggy.  ### Steps to Reproduce  Just using any tool In the editor.  ### Expected Behavior  It was much smoother in the previous versions.  ### Actual Behavior  It was much smoother in the previous versions.  ### Screenshots / Recordings  _No response_  ### Snapzy Version  2.3  ### macOS Version  macOS 15 (Sequoia)  ### Installation Method  None  ### Additional Context  _No response_
  **Post-Mortem & Fix Analysis**:
  > Thanks for reporting this! Right now the description is a bit too general to pinpoint what changed in v2.3 on Intel Macs, so could you share a few more details?  1. **What specifically feels slow?** (e.g. dragging/resizing annotations, drawing shapes/arrows/blur, zooming/panning, switching tools, opening the editor, or exporting?) 2. **Where / under what setup?**    - Screenshot editor or video editor?    - Approximate image/capture resolution and display setup (built-in Retina, external 4K/5K monitor, etc.)?    - Do you have backgrounds, padding, shadows, or mockups enabled on the canvas? 3. **When does it happen?** Immediately on a fresh capture with 1 annotation, only after adding several annotations, or only on large images? 4. **Previous version & Mac specs:** Which version were you on before 2.3, and what Intel Mac model / GPU do you have? 5. **Diagnostic logs (super helpful):**    - Go to **Settings → Advanced → Diagnostics** and enable **Diagnostic Logging**.    - Reproduce the
  > Hi @mawnir   Could you try disabling Settings → Annotate → Expand Canvas Automatically, then open a fresh screenshot and drag a rectangle around the center and past the image edges? Does disabling this option improve the responsiveness?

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

### Incident Patch 1: `93b9f02a` (2026-12-14)
**Commit Message**: fix: Stop the idle config.toml sync loop that slowed the whole app (#867) (#904)

Each background sync writes configuration.lastAppliedSignature, which posts
UserDefaults.didChangeNotification and schedules the next sync. Embedded
automation JSON was encoded without sorted keys, so every export differed
and the loop never settled: config.toml was rewritten every ~2s while idle,
each time with two main-thread exports and synchronous SMAppService queries.

- Skip a defaults-change sync before exporting when no stored default
  changed since the last sync (the sync's own bookkeeping key is ignored).
- Encode embedded automation JSON with sorted keys.

**File**: `Snapzy/Services/Configuration/SnapzyConfigurationAutomationStepCodec.swift` (modified, +2/-2)
```diff
@@ -94,7 +94,7 @@ enum SnapzyConfigurationAutomationStepCodec {
     guard let action = step.action else {
       if case .unsupported(let raw) = step.content {
         writer.value("kind", raw.kind ?? "unknown")
-        if let data = try? JSONEncoder().encode(raw), let json = String(data: data, encoding: .utf8) {
+        if let json = SnapzyConfigurationAutomationsCodec.encodeJSONString(raw) {
           writer.value("json", json)
         }
       }
@@ -209,7 +209,7 @@ enum SnapzyConfigurationAutomationStepCodec {
   private static func writePredicate(_ predicate: AutomationPredicate, to writer: inout SimpleTOMLWriter) {
     if case .unsupported(let raw) = predicate {
       writer.value("type", predicate.type)
-      if let data = try? JSONEncoder().encode(raw), let json = String(data: data, encoding: .utf8) {
+      if let json = SnapzyConfigurationAutomationsCodec.encodeJSONString(raw) {
         writer.value("json", json)
       }
       return
```

**File**: `Snapzy/Services/Configuration/SnapzyConfigurationAutomationsCodec.swift` (modified, +11/-1)
```diff
@@ -55,6 +55,16 @@ import Foundation
 enum SnapzyConfigurationAutomationsCodec {
   static let sectionName = "automations"
 
+  /// JSON for embedded `data` / `json` values. Keys are sorted so the same
+  /// automation always exports the same text: the config sync compares export
+  /// signatures, and unsorted key order can make unchanged settings look changed.
+  static func encodeJSONString<T: Encodable>(_ value: T) -> String? {
+    let encoder = JSONEncoder()
+    encoder.outputFormatting = [.sortedKeys]
+    guard let data = try? encoder.encode(value) else { return nil }
+    return String(data: data, encoding: .utf8)
+  }
+
   // MARK: - Export
 
   @MainActor
@@ -65,7 +75,7 @@ enum SnapzyConfigurationAutomationsCodec {
       writer.section("\(sectionName).\(automation.id.uuidString.lowercased())")
       writer.value("order", index)
       writer.value("name", automation.name)
-      if let data = try? JSONEncoder().encode(automation), let json = String(data: data, encoding: .utf8) {
+      if let json = encodeJSONString(automation) {
         writer.value("data", json)
       }
       let captureValue: String
```

**File**: `Snapzy/Services/Configuration/SnapzyConfigurationSyncCoordinator.swift` (modified, +50/-1)
```diff
@@ -40,12 +40,15 @@ final class SnapzyConfigurationSyncCoordinator: ObservableObject {
   private let syncManagedConfigIfSafeInBackground: @MainActor () async throws -> SnapzyConfigurationSyncResult
   private let syncCurrentSettings: @MainActor (URL?, String?) throws -> URL
   private let currentSettingsSignature: @MainActor () -> String
+  private let defaultsSnapshot: @MainActor () -> NSDictionary?
   private var defaultsObserver: NSObjectProtocol?
   private var debounceTask: Task<Void, Never>?
   private var isStarted = false
   private var activeSyncCount = 0
   private var needsFollowUpSync = false
   private var lastAttemptedSettingsSignature: String?
+  /// The app's stored defaults as the latest sync read them; see `defaultsUnchangedSinceLastSync`.
+  private var lastSyncedDefaultsSnapshot: NSDictionary?
   private var nextSyncSequence = 0
   private var latestStatusSequence = 0
 
@@ -71,6 +74,9 @@ final class SnapzyConfigurationSyncCoordinator: ObservableObject {
     self.currentSettingsSignature = {
       SnapzyConfigurationAutoImporter.contentSignature(for: service.exportTOML())
     }
+    self.defaultsSnapshot = {
+      Self.persistentDefaultsSnapshot()
+    }
   }
 
   convenience init(
@@ -90,7 +96,8 @@ final class SnapzyConfigurationSyncCoordinator: ObservableObject {
     syncManagedConfigIfSafe: @escaping @MainActor () throws -> SnapzyConfigurationSyncResult,
     syncManagedConfigIfSafeInBackground: (@MainActor () async throws -> SnapzyConfigurationSyncResult)? = nil,
     syncCurrentSettingsAfterConfirmation: @escaping @MainActor (URL?, String?) throws -> URL,
-    currentSettingsSignature: @escaping @MainActor () -> String = { "" }
+    currentSettingsSignature: @escaping @MainActor () -> String = { "" },
+    defaultsSnapshot: @escaping @MainActor () -> NSDictionary? = { nil }
   ) {
     self.notificationCenter = notificationCenter
     self.debounceInterval = debounceInterval
@@ -104,6 +111,28 @@ final class SnapzyConfigurationSyncCoordinator: ObservableObject {
     }
     self.syncCurrentSettings = syncCurrentSettingsAfterConfirmation
     self.currentSettingsSignature = currentSettingsSignature
+    self.defaultsSnapshot = defaultsSnapshot
+  }
+
+  /// Defaults the sync writes for its own bookkeeping. A change to these alone
+  /// never means the settings changed.
+  static let syncBookkeepingDefaultsKeys: Set<String> = [
+    PreferencesKeys.configurationLastAppliedSignature,
+  ]
+
+  /// The app's persistent defaults without the sync's own bookkeeping keys, or
+  /// `nil` when the domain can't be read.
+  static func persistentDefaultsSnapshot(
+    defaults: UserDefaults = .standard,
+    domainName: String? = Bundle.main.bundleIdentifier
+  ) -> NSDictionary? {
+    guard let domainName, var values = defaults.persistentDomain(forName: domainName) else {
+      return nil
+    }
+    for key in syncBookkeepingDefaultsKeys {
+      values.removeValue(forKey: key)
+    }
+    return values as NSDictionary
   }
 
   func start() {
@@ -128,6 +157,7 @@ final class SnapzyConfigurationSyncCoordinator: ObservableObject {
     }
     defaultsObserver = nil
     isStarted = false
+    lastSyncedDefaultsSnapshot = nil
     activeSyncCount = 0
     needsFollowUpSync = false
     nextSyncSequence += 1
@@ -160,6 +190,18 @@ final class SnapzyConfigurationSyncCoordinator: ObservableObject {
         self.scheduleSync(reason: reason)
         return
       }
+      // A sync writes its own bookkeeping default (the applied signature), and
+      // that write posts the same notification. Skip before exporting when no
+      // stored default changed since the last sync: otherwise an export that
+      // differs run to run re-triggers itself forever (issue #867: a write
+      // every ~2s while idle, each with two main-thread exports and a
+      // synchronous SMAppService query).
+      if reason == .defaultsChanged, self.defaultsUnchangedSinceLastSync() {
+        if self.status == .scheduled {
+          self.status = .idle
+        }
+        return
+      }
       // The unchanged-signature skip runs here — once after edits settle, never
       // per notification. The signature is a full TOML export + SHA256, so
       // computing it per UserDefaults change (e.g. every slider tick) stalls
@@ -284,7 +326,14 @@ final class SnapzyConfigurationSyncCoordinator: ObservableObject {
     return false
   }
 
+  private func defaultsUnchangedSinceLastSync() -> Bool {
+    guard let lastSyncedDefaultsSnapshot, let current = defaultsSnapshot() else { return false }
+    return current.isEqual(lastSyncedDefaultsSnapshot)
+  }
+
   private func beginSync() -> Int {
+    // Read before the export, so a change made while syncing still differs.
+    lastSyncedDefaultsSnapshot = defaultsSnapshot()
     activeSyncCount += 1
     nextSyncSequence += 1
     status = .syncing
```

**File**: `SnapzyTests/Services/Configuration/SnapzyConfigurationAutomationsTests.swift` (modified, +15/-0)
```diff
@@ -305,4 +305,19 @@ final class SnapzyConfigurationAutomationsTests: XCTestCase {
     XCTAssertEqual(result.warnings.count, 1)
     XCTAssertEqual(result.automations?.first?.activeActions, [.resize(AutomationResizeConfig(maxDimension: 900))])
   }
+
+  /// Issue #867: the config sync compares export signatures, so the embedded
+  /// JSON must not depend on key order.
+  func testExportedAutomationDataUsesSortedKeys() throws {
+    let automation = AutomationPreset.cloudShare.makeAutomation()
+    var writer = SimpleTOMLWriter()
+    SnapzyConfigurationAutomationsCodec.write([automation], to: &writer)
+    let document = try SimpleTOMLParser.parse(writer.output)
+
+    let data = document.value(at: "automations", automation.id.uuidString.lowercased(), "data")
+    let encoder = JSONEncoder()
+    encoder.outputFormatting = [.sortedKeys]
+    let expected = String(data: try encoder.encode(automation), encoding: .utf8)
+    XCTAssertEqual(data?.stringValue, expected)
+  }
 }
```

**File**: `SnapzyTests/Services/Configuration/SnapzyConfigurationSyncCoordinatorTests.swift` (modified, +151/-2)
```diff
@@ -373,6 +373,136 @@ final class SnapzyConfigurationSyncCoordinatorTests: XCTestCase {
     }
   }
 
+  /// Issue #867: each sync writes the applied signature to defaults, which posts
+  /// `didChangeNotification`. When the export differs run to run, that write
+  /// must not schedule another sync, or the app syncs every ~2s forever.
+  func testOwnBookkeepingWriteDoesNotRetriggerSyncWhenExportVaries() async throws {
+    let fileURL = temporaryConfigURL()
+    let notificationCenter = NotificationCenter()
+    var syncCount = 0
+    var exportRun = 0
+    var snapshotReads = 0
+    let coordinator = makeCoordinator(
+      notificationCenter: notificationCenter,
+      debounceInterval: 0.01,
+      sync: {
+        syncCount += 1
+        exportRun += 1
+        // What `markCurrentFileApplied` does after writing config.toml.
+        notificationCenter.post(name: UserDefaults.didChangeNotification, object: nil)
+        return SnapzyConfigurationSyncResult(
+          status: .synced,
+          fileURL: fileURL,
+          exportedSettingsSignature: "export-\(exportRun)"
+        )
+      },
+      currentSettingsSignature: {
+        exportRun += 1
+        return "export-\(exportRun)"
+      },
+      defaultsSnapshot: {
+        snapshotReads += 1
+        return ["capture.format": "png"] as NSDictionary
+      }
+    )
+    defer { coordinator.stop() }
+
+    coordinator.start()
+    coordinator.scheduleSync(reason: .defaultsChanged)
+    // One read in `beginSync`, one when the self-triggered debounce is skipped.
+    try await waitUntil { snapshotReads >= 2 && coordinator.status == .idle }
+    // Room for a loop to show itself: each turn takes one 10 ms debounce.
+    try await Task.sleep(nanoseconds: 150_000_000)
+
+    XCTAssertEqual(syncCount, 1, "The sync's own defaults write re-triggered it")
+    XCTAssertEqual(coordinator.status, .idle)
+  }
+
+  func testStoredDefaultsChangeAfterSyncStillSyncs() async throws {
+    let fileURL = temporaryConfigURL()
+    let notificationCenter = NotificationCenter()
+    var syncCount = 0
+    var storedDefaults: NSDictionary = ["capture.format": "png"]
+    let coordinator = makeCoordinator(
+      notificationCenter: notificationCenter,
+      debounceInterval: 0.01,
+      sync: {
+        syncCount += 1
+        return SnapzyConfigurationSyncResult(
+          status: .synced,
+          fileURL: fileURL,
+          exportedSettingsSignature: "sync-\(syncCount)"
+        )
+      },
+      currentSettingsSignature: { "changed" },
+      defaultsSnapshot: { storedDefaults }
+    )
+    defer { coordinator.stop() }
+
+    coordinator.start()
+    try coordinator.syncNow(reason: .manual)
+    storedDefaults = ["capture.format": "jpeg"]
+    notificationCenter.post(name: UserDefaults.didChangeNotification, object: nil)
+
+    try await waitUntil { syncCount == 2 }
+  }
+
+  /// A setting changed while a sync runs must not be skipped: the snapshot is
+  /// read before the export, so it still differs afterwards.
+  func testDefaultsChangedDuringBackgroundSyncStillSyncsAgain() async throws {
+    let fileURL = temporaryConfigURL()
+    let notificationCenter = NotificationCenter()
+    var syncCount = 0
+    var storedDefaults: NSDictionary = ["capture.format": "png"]
+    let coordinator = makeCoordinator(
+      notificationCenter: notificationCenter,
+      debounceInterval: 0.01,
+      backgroundSync: {
+        syncCount += 1
+        if syncCount == 1 {
+          storedDefaults = ["capture.format": "jpeg"]
+          notificationCenter.post(name: UserDefaults.didChangeNotification, object: nil)
+        }
+        return SnapzyConfigurationSyncResult(
+          status: .synced,
+          fileURL: fileURL,
+          exportedSettingsSignature: "sync-\(syncCount)"
+        )
+      },
+      currentSettingsSignature: { "changed" },
+      defaultsSnapshot: { storedDefaults }
+    )
+    defer { coordinator.stop() }
+
+    coordinator.start()
+    coordinator.scheduleSync(reason: .defaultsChanged)
+
+    try await waitUntil { syncCount == 2 }
+  }
+
+  func testPersistentDefaultsSnapshotIgnoresSyncBookkeepingKeys() throws {
+    let suiteName = "snapzy-config-sync-snapshot-\(UUID().uuidString)"
+    let defaults = try XCTUnwrap(UserDefaults(suiteName: suiteName))
+    defer { defaults.removePersistentDomain(forName: suiteName) }
+    defaults.set("png", forKey: "capture.format")
+    defaults.set("signature-a", forKey: PreferencesKeys.configurationLastAppliedSignature)
+
+    let before = try XCTUnwrap(
+      SnapzyConfigurationSyncCoordinator.persistentDefaultsSnapshot(defaults: defaults, domainName: suiteName)
+    )
+    defaults.set("signature-b", forKey: PreferencesKeys.configurationLastAppliedSignature)
+    let afterBookkeeping = try XCTUnwrap(
+      SnapzyConfigurationSyncCoordinator.persistentDefaultsSnapshot(defaults: defaults, domainName: suiteName)
+    )
+    defaults.set("jpeg", forKey: "capture.format")
+    let afterSetting = try
```

**File**: `docs/CONFIGURATION.md` (modified, +8/-0)
```diff
@@ -498,6 +498,14 @@ log section.
   instead of exporting, so the main-thread TOML export never lands mid-drag
   during rapid repeated captures; the postponed sync runs once the flow settles
   (and `flushPendingSync` still covers app termination).
+- Each sync records the app's persistent defaults (minus its own
+  `configuration.lastAppliedSignature` bookkeeping key). A debounced
+  defaults-change sync is skipped before exporting when no stored default
+  changed since then, so the signature write a sync makes can never re-trigger
+  it (issue #867: an export that differed run to run made it sync every ~2s
+  while idle).
+- The export must be deterministic: embedded automation JSON is written with
+  sorted keys, because unsorted `JSONEncoder` key order changes between runs.
 - Only the latest managed config operation may update Snapzy's
   `configuration.lastAppliedSignature`, which prevents an older background sync
   from marking stale contents after a newer Import/Restore/manual sync.
```

---

### Incident Patch 2: `df593905` (2026-12-14)
**Commit Message**: fix: Stop All-in-One drags from re-rendering the whole HUD (#901)

* chore: add All-in-One drag benchmark harness

DEBUG-only AllInOneDragPerfHarness (SNAPZY_ALLINONE_PERF=1) frames a 735x420 pt
area and drives scripted move/resize drags through the real overlay delegate
path at a fixed event rate, recording HUD body evaluations, state publishes,
process/main-thread CPU and display-link frame pacing.

scripts/run-all-in-one-drag-perf-probe.sh builds the Debug app, runs the
harness and adds top (Snapzy, WindowServer) and sample summaries. It unsticks
Xcode's build service when its clang toolchain probe wedges.

* fix: Stop All-in-One drags from re-rendering the whole HUD

Moving the All-in-One selection published AllInOneSessionState.target on every
drag event, so all six HUD views re-evaluated their bodies inside the Liquid
Glass container even though a pure move changes nothing they show (#900).

- target is no longer @Published: updateTarget publishes the whole HUD only
  when scope or window identity changes, and size through a new
  AllInOneLiveDimensions object observed only by the W x H readouts.
- The HUD window follows targetDidChange instead of $target.
- AllInOneLiveRegio

**File**: `Snapzy/App/AppCoordinator.swift` (modified, +1/-0)
```diff
@@ -44,6 +44,7 @@ final class AppCoordinator {
     AutomationEventMonitor.shared.start()
     #if DEBUG
       AutomationRunHUDController.shared.runDemoIfRequested()
+      AllInOneDragPerfHarness.startIfRequested()
     #endif
 
     let defaults = UserDefaults.standard
```

**File**: `Snapzy/Features/AllInOne/Models/AllInOnePerfProbe.swift` (added, +32/-0)
```diff
@@ -0,0 +1,32 @@
+//
+//  AllInOnePerfProbe.swift
+//  Snapzy
+//
+//  DEBUG-only counters for the All-in-One drag benchmark (`AllInOneDragPerfHarness`).
+//  Every call compiles to a no-op outside DEBUG, so the probes cost nothing in Release.
+//
+
+import Foundation
+
+@MainActor
+enum AllInOnePerfProbe {
+  #if DEBUG
+  /// Counts are collected only while the harness runs.
+  static var isEnabled = false
+  private(set) static var counts: [String: Int] = [:]
+
+  static func reset() {
+    counts.removeAll(keepingCapacity: true)
+  }
+  #endif
+
+  /// Records one event under `key` (a SwiftUI `body` evaluation, a live geometry apply, …).
+  /// Call from a view body as `let _ = AllInOnePerfProbe.record("hud.root")`.
+  @inline(__always)
+  static func record(_ key: String) {
+    #if DEBUG
+    guard isEnabled else { return }
+    counts[key, default: 0] += 1
+    #endif
+  }
+}
```

**File**: `Snapzy/Features/AllInOne/Models/AllInOneSessionState.swift` (modified, +45/-9)
```diff
@@ -20,19 +20,50 @@ enum AllInOneActivePopover: Equatable {
   case overflow
 }
 
+/// Live W × H of the framed target. Only the HUD's dimension readouts observe it, so a resize
+/// drag re-renders those leaf texts instead of every pod in the glass container (#900).
+@MainActor
+final class AllInOneLiveDimensions: ObservableObject {
+  /// Explicit nonisolated deinit avoids back-deployed main-actor executor abort on macOS 13–15 (#668).
+  nonisolated deinit {}
+
+  @Published fileprivate(set) var size: CGSize
+  @Published fileprivate(set) var displayScaleFactor: CGFloat = 2.0
+
+  init(size: CGSize) {
+    self.size = size
+  }
+
+  func displayDimensions(unit: AllInOneDimensionUnit) -> (width: Int, height: Int) {
+    let multiplier: CGFloat = unit == .pixels ? displayScaleFactor : 1.0
+    return (
+      width: max(1, Int((size.width * multiplier).rounded())),
+      height: max(1, Int((size.height * multiplier).rounded()))
+    )
+  }
+}
+
 @MainActor
 final class AllInOneSessionState: ObservableObject {
   /// Explicit nonisolated deinit avoids back-deployed main-actor executor abort on macOS 13–15 (#668).
   nonisolated deinit {}
 
-  @Published var target: AllInOneSelectionTarget
+  /// Live geometry. Not `@Published`: a drag updates it once per frame, and publishing would
+  /// re-render the whole Liquid Glass HUD each time (#900). `updateTarget(_:)` publishes only
+  /// what the HUD shows: scope and window identity here, size through `liveDimensions`.
+  private(set) var target: AllInOneSelectionTarget
+  /// Fires on every geometry change, origin-only moves included, for AppKit consumers.
+  let targetDidChange = PassthroughSubject<AllInOneSelectionTarget, Never>()
+  let liveDimensions: AllInOneLiveDimensions
+
   @Published var lockedAspectRatio: CGFloat? = nil
   @Published var editingDimensionField: AllInOneDimensionField? = nil
   @Published var activePopover: AllInOneActivePopover? = nil
   @Published var hasLastAreaToRecall: Bool = false
-  @Published var displayScaleFactor: CGFloat = 2.0
   @Published var spansMultipleDisplays: Bool = false
 
+  var displayScaleFactor: CGFloat { liveDimensions.displayScaleFactor }
+
   var isEditingDimensions: Bool {
     editingDimensionField != nil
   }
@@ -53,6 +84,7 @@ final class AllInOneSessionState: ObservableObject {
 
   init(target: AllInOneSelectionTarget) {
     self.target = target
+    self.liveDimensions = AllInOneLiveDimensions(size: target.rect.size)
     refreshDisplayMetrics()
   }
 
@@ -68,11 +100,7 @@ final class AllInOneSessionState: ObservableObject {
   }
 
   func displayDimensions(unit: AllInOneDimensionUnit) -> (width: Int, height: Int) {
-    let multiplier: CGFloat = unit == .pixels ? displayScaleFactor : 1.0
-    return (
-      width: max(1, Int((rect.width * multiplier).rounded())),
-      height: max(1, Int((rect.height * multiplier).rounded()))
-    )
+    liveDimensions.displayDimensions(unit: unit)
   }
 
   func formattedDimensions(unit: AllInOneDimensionUnit) -> String {
@@ -82,8 +110,16 @@ final class AllInOneSessionState: ObservableObject {
 
   func updateTarget(_ newTarget: AllInOneSelectionTarget) {
     guard target != newTarget else { return }
+    // Scope and window identity drive every pod (scope tile, action availability, title).
+    if newTarget.scope != target.scope || newTarget.windowTarget != target.windowTarget {
+      objectWillChange.send()
+    }
     target = newTarget
+    if liveDimensions.size != newTarget.rect.size {
+      liveDimensions.size = newTarget.rect.size
+    }
     refreshDisplayMetrics()
+    targetDidChange.send(newTarget)
   }
 
   func refreshDisplayMetrics() {
@@ -101,8 +137,8 @@ final class AllInOneSessionState: ObservableObject {
     } ?? NSScreen.main
 
     let nextScaleFactor = primaryScreen?.backingScaleFactor ?? 2.0
-    if displayScaleFactor != nextScaleFactor {
-      displayScaleFactor = nextScaleFactor
+    if liveDimensions.displayScaleFactor != nextScaleFactor {
+      liveDimensions.displayScaleFactor = nextScaleFactor
     }
   }
 }
```

**File**: `Snapzy/Features/AllInOne/Services/AllInOneCaptureController.swift` (modified, +36/-2)
```diff
@@ -47,6 +47,10 @@ final class AllInOneCaptureController: NSObject {
   private var onSessionCleanup: (@MainActor () -> Void)?
 
   private let configurationStore: AllInOneConfigurationStore
+  /// Caps live drag geometry at one apply per display frame (#900).
+  private lazy var liveUpdateCoalescer = AllInOneLiveRegionUpdateCoalescer { [weak self] rect in
+    self?.applyLiveRegionUpdate(rect)
+  }
 
   init(configurationStore: AllInOneConfigurationStore = .shared) {
     self.configurationStore = configurationStore
@@ -230,6 +234,8 @@ final class AllInOneCaptureController: NSObject {
   }
 
   private func closeRegionOverlays() {
+    // The display link belongs to an overlay view; drop it (and any pending rect) with them.
+    liveUpdateCoalescer.invalidate()
     for overlay in regionOverlayWindows {
       overlay.interactionDelegate = nil
       overlay.close()
@@ -331,6 +337,8 @@ final class AllInOneCaptureController: NSObject {
 
   private func updateFramedTarget(_ newTarget: AllInOneSelectionTarget, persistLastArea: Bool) {
     guard let state = sessionState else { return }
+    // A late display-link tick must not overwrite this direct change with a stale drag rect.
+    liveUpdateCoalescer.discardPending()
     state.updateTarget(newTarget)
     state.hasLastAreaToRecall = hasDistinctLastArea(comparingWith: newTarget)
 
@@ -743,22 +751,28 @@ extension AllInOneCaptureController: RecordingRegionOverlayDelegate {
   }
 
   func overlay(_ overlay: RecordingRegionOverlayWindow, didMoveRegionTo rect: CGRect) {
-    applyLiveRegionUpdate(rect)
+    liveUpdateCoalescer.submit(rect, from: overlay.contentView)
   }
 
   func overlayDidFinishMoving(_ overlay: RecordingRegionOverlayWindow) {
+    // Apply the last rect of the gesture before committing, or the commit sees a stale frame.
+    liveUpdateCoalescer.flush()
     commitLiveRegionUpdate()
   }
 
   func overlay(_ overlay: RecordingRegionOverlayWindow, didResizeRegionTo rect: CGRect) {
-    applyLiveRegionUpdate(rect)
+    liveUpdateCoalescer.submit(rect, from: overlay.contentView)
   }
 
   func overlayDidFinishResizing(_ overlay: RecordingRegionOverlayWindow) {
+    liveUpdateCoalescer.flush()
     commitLiveRegionUpdate()
   }
 
   func overlay(_ overlay: RecordingRegionOverlayWindow, didReselectWithRect rect: CGRect) {
+    // Reselect drags stream through `didResizeRegionTo`; land their last rect first so a
+    // too-small reselect keeps the same live result as before coalescing.
+    liveUpdateCoalescer.flush()
     guard rect.width >= AllInOneRectMath.defaultMinimumSize,
           rect.height >= AllInOneRectMath.defaultMinimumSize else {
       return
@@ -776,6 +790,7 @@ extension AllInOneCaptureController: RecordingRegionOverlayDelegate {
 
   private func applyLiveRegionUpdate(_ rect: CGRect) {
     guard let state = sessionState else { return }
+    AllInOnePerfProbe.record("live.apply")
     if state.isEditingDimensions || state.hasOpenPopover {
       state.dismissTransientUI()
     }
@@ -794,3 +809,22 @@ extension AllInOneCaptureController: RecordingRegionOverlayDelegate {
     }
   }
 }
+
+#if DEBUG
+// MARK: - Perf Harness Hooks (DEBUG only)
+
+extension AllInOneCaptureController {
+  /// Frames `rect` directly, skipping the crosshair, for `AllInOneDragPerfHarness`.
+  func perfHarnessEnterFraming(rect: CGRect) {
+    guard !isActive else { return }
+    enterFraming(target: .rect(rect))
+    // Real pointer input would mix into the scripted drags, so the overlays ignore the mouse.
+    for overlay in regionOverlayWindows {
+      overlay.setInteractionEnabled(false)
+    }
+  }
+
+  var perfHarnessSessionState: AllInOneSessionState? { sessionState }
+  var perfHarnessPrimaryOverlay: RecordingRegionOverlayWindow? { regionOverlayWindows.first }
+}
+#endif
```

**File**: `Snapzy/Features/AllInOne/Services/AllInOneDragPerfHarness.swift` (added, +274/-0)
```diff
@@ -0,0 +1,274 @@
+//
+//  AllInOneDragPerfHarness.swift
+//  Snapzy
+//
+//  DEBUG-only, opt-in autopilot that frames an All-in-One area and drives scripted move and
+//  resize drags through the real overlay delegate path at a fixed event rate, so before/after
+//  measurements of issue #900 are repeatable without touching the mouse.
+//
+//  Enable with `SNAPZY_ALLINONE_PERF=1`. Optional:
+//    SNAPZY_ALLINONE_PERF_OUT=/path/report.json   (also writes report.json.txt and report.json.phase)
+//    SNAPZY_ALLINONE_PERF_SECONDS=<n>              seconds per drag phase (default 8)
+//    SNAPZY_ALLINONE_PERF_EVENT_HZ=<n>             synthetic drag events per second (default 120)
+//  The app exits when the script completes. Driven by `scripts/run-all-in-one-drag-perf-probe.sh`.
+//
+
+#if DEBUG
+import AppKit
+import Combine
+import QuartzCore
+
+@MainActor
+final class AllInOneDragPerfHarness: NSObject {
+  static var isRequested: Bool {
+    ProcessInfo.processInfo.environment["SNAPZY_ALLINONE_PERF"] == "1"
+  }
+
+  private static var current: AllInOneDragPerfHarness?
+
+  static func startIfRequested() {
+    guard isRequested, current == nil else { return }
+    let harness = AllInOneDragPerfHarness()
+    current = harness
+    harness.run()
+  }
+
+  private struct Phase: Codable {
+    var name: String
+    var seconds: Double
+    var eventsSent: Int
+    var hudStatePublishes: Int
+    var counters: [String: Int]
+    var processCpuPercent: Double
+    var mainThreadBusyPercent: Double
+    var frames: Int
+    var expectedFrameMs: Double
+    var avgFps: Double
+    var p95FrameMs: Double
+    var hitches: Int
+  }
+
+  private enum Gesture {
+    case idle
+    case move
+    case resize
+  }
+
+  private let controller = AllInOneCaptureController.shared
+  private let env = ProcessInfo.processInfo.environment
+  private var phases: [Phase] = []
+  private var link: AnyObject?
+  private var lastTimestamp: CFTimeInterval?
+  private var intervals: [Double] = []
+  private var expectedIntervals: [Double] = []
+  private var publishCount = 0
+  private var publishObservation: AnyCancellable?
+  private var eventCount = 0
+  private var activeDrag: (Gesture, CGRect, RecordingRegionOverlayWindow, CFTimeInterval)?
+  private let mainThread = pthread_mach_thread_np(pthread_self())
+
+  private var outputPath: String? { env["SNAPZY_ALLINONE_PERF_OUT"] }
+  private var phaseSeconds: Double { Double(env["SNAPZY_ALLINONE_PERF_SECONDS"] ?? "") ?? 8 }
+  private var eventHz: Double { max(10, Double(env["SNAPZY_ALLINONE_PERF_EVENT_HZ"] ?? "") ?? 120) }
+
+  private func run() {
+    Task { @MainActor in
+      try? await Task.sleep(for: .seconds(3))
+      guard let screen = NSScreen.main else { return finish() }
+      // Matches the 735 × 420 pt selection from issue #900, centered on the main display.
+      let size = CGSize(width: 735, height: 420)
+      let start = CGRect(
+        x: (screen.frame.midX - size.width / 2).rounded(),
+        y: (screen.frame.midY - size.height / 2).rounded(),
+        width: size.width,
+        height: size.height
+      )
+      controller.perfHarnessEnterFraming(rect: start)
+      guard let state = controller.perfHarnessSessionState else { return finish() }
+      publishObservation = state.objectWillChange.sink { [weak self] _ in self?.publishCount += 1 }
+      startLink(screen: screen)
+      try? await Task.sleep(for: .seconds(1.5))
+
+      await measure("idle", gesture: .idle, start: start, seconds: 3)
+      await measure("move", gesture: .move, start: start, seconds: phaseSeconds)
+      try? await Task.sleep(for: .seconds(1))
+      await measure("resize", gesture: .resize, start: start, seconds: phaseSeconds)
+      finish()
+    }
+  }
+
+  private func measure(_ name: String, gesture: Gesture, start: CGRect, seconds: Double) async {
+    writePhaseMarker("\(name)-start")
+    AllInOnePerfProbe.reset()
+    AllInOnePerfProbe.isEnabled = true
+    intervals.removeAll(keepingCapacity: true)
+    expectedIntervals.removeAll(keepingCapacity: true)
+    lastTimestamp = nil
+    publishCount = 0
+    let cpuStart = Self.processCPUTime()
+    let mainStart = threadCPUTime(mainThread)
+    let wallStart = CACurrentMediaTime()
+
+    eventCount = 0
+    if gesture != .idle, let overlay = controller.perfHarnessPrimaryOverlay {
+      activeDrag = (gesture, start, overlay, wallStart)
+      let timer = Timer(
+        timeInterval: 1 / eventHz,
+        target: self,
+        selector: #selector(sendNextEvent),
+        userInfo: nil,
+        repeats: true
+      )
+      RunLoop.main.add(timer, forMode: .common)
+      try? await Task.sleep(for: .seconds(seconds))
+      timer.invalidate()
+      activeDrag = nil
+      if gesture == .move {
+        controller.overlayDidFinishMoving(overlay)
+      } else {
+        controller.overlayDidFinishResizing(overlay)
+      }
+    } else {
+      try? await Task.sleep(for: .seconds(seconds))
+    }
+
+    let wall = CACu
```

**File**: `Snapzy/Features/AllInOne/Services/AllInOneLiveRegionUpdateCoalescer.swift` (added, +134/-0)
```diff
@@ -0,0 +1,134 @@
+//
+//  AllInOneLiveRegionUpdateCoalescer.swift
+//  Snapzy
+//
+//  Caps live All-in-One drag geometry at one apply per display frame (#900). Each apply
+//  redraws the region overlay and moves the Liquid Glass dock, which WindowServer then has to
+//  re-sample, so applying faster than the display refreshes only burns CPU on both sides.
+//
+
+import AppKit
+import QuartzCore
+
+@MainActor
+final class AllInOneLiveRegionUpdateCoalescer: NSObject {
+  /// Explicit nonisolated deinit avoids back-deployed main-actor executor abort on macOS 13–15 (#668).
+  nonisolated deinit {}
+
+  /// Stop ticking after ~0.5 s at 60 Hz without updates; the next submit restarts the link.
+  private static let idleFramesBeforePause = 30
+  /// If no tick arrived for this long the link is not running (hidden window, display change):
+  /// apply directly rather than let a drag freeze until mouse-up.
+  private static let stalledLinkInterval: CFTimeInterval = 0.05
+  /// macOS 13 has no `NSView` display link: throttle to 60 Hz on a timer instead.
+  private static let fallbackInterval: CFTimeInterval = 1.0 / 60.0
+
+  private let apply: (CGRect) -> Void
+  private var pending: CGRect?
+  private var appliedThisFrame = false
+  private var lastApplyTime: CFTimeInterval = 0
+  private var idleFrames = 0
+  private var link: AnyObject?
+  private weak var linkView: NSView?
+  private var isFallbackFlushScheduled = false
+
+  init(apply: @escaping (CGRect) -> Void) {
+    self.apply = apply
+    super.init()
+  }
+
+  /// Applies `rect` now when this frame has not applied one yet, so the first update of a frame
+  /// adds no latency. Later updates in the same frame collapse into one apply on the next tick.
+  func submit(_ rect: CGRect, from view: NSView?) {
+    let now = CACurrentMediaTime()
+    if #available(macOS 14.0, *), let view {
+      startLinkIfNeeded(on: view)
+      idleFrames = 0
+      if appliedThisFrame, now - lastApplyTime < Self.stalledLinkInterval {
+        pending = rect
+        return
+      }
+      appliedThisFrame = true
+      applyNow(rect, at: now)
+      return
+    }
+    submitWithoutDisplayLink(rect, now: now)
+  }
+
+  /// Applies the pending rect now. Call when the gesture ends, before committing its result.
+  func flush() {
+    guard let rect = pending else { return }
+    applyNow(rect, at: CACurrentMediaTime())
+  }
+
+  /// Drops the pending rect. Call before a direct geometry change so a late tick can't undo it.
+  func discardPending() {
+    pending = nil
+  }
+
+  /// Stops the display link and breaks its retain on `self`. Call when the overlays close.
+  func invalidate() {
+    pending = nil
+    appliedThisFrame = false
+    idleFrames = 0
+    stopLink()
+  }
+
+  private func applyNow(_ rect: CGRect, at time: CFTimeInterval) {
+    pending = nil
+    lastApplyTime = time
+    apply(rect)
+  }
+
+  private func submitWithoutDisplayLink(_ rect: CGRect, now: CFTimeInterval) {
+    let wait = Self.fallbackInterval - (now - lastApplyTime)
+    guard wait > 0 else {
+      applyNow(rect, at: now)
+      return
+    }
+    pending = rect
+    guard !isFallbackFlushScheduled else { return }
+    isFallbackFlushScheduled = true
+    DispatchQueue.main.asyncAfter(deadline: .now() + wait) { [weak self] in
+      guard let self else { return }
+      self.isFallbackFlushScheduled = false
+      self.flush()
+    }
+  }
+
+  private func stopLink() {
+    if #available(macOS 14.0, *) {
+      (link as? CADisplayLink)?.invalidate()
+    }
+    link = nil
+    linkView = nil
+  }
+
+  @available(macOS 14.0, *)
+  private func startLinkIfNeeded(on view: NSView) {
+    // Pace to the display under the drag: rebind when the gesture moves to another overlay.
+    if let link = link as? CADisplayLink, linkView === view {
+      link.isPaused = false
+      return
+    }
+    stopLink()
+    let link = view.displayLink(target: self, selector: #selector(tick(_:)))
+    link.add(to: .main, forMode: .common)
+    self.link = link
+    linkView = view
+  }
+
+  @available(macOS 14.0, *)
+  @objc private func tick(_ link: CADisplayLink) {
+    if let rect = pending {
+      // Spend this frame's budget on the newest rect; `appliedThisFrame` stays true.
+      applyNow(rect, at: CACurrentMediaTime())
+      return
+    }
+    appliedThisFrame = false
+    idleFrames += 1
+    if idleFrames >= Self.idleFramesBeforePause {
+      link.isPaused = true
+    }
+  }
+}
```

**File**: `Snapzy/Features/AllInOne/Views/AllInOneActionBarView.swift` (modified, +29/-6)
```diff
@@ -77,6 +77,7 @@ struct AllInOneActionBarView: View {
   }
 
   var body: some View {
+    let _ = AllInOnePerfProbe.record("hud.root")
     dockPods
       .fixedSize()
       .modifier(AllInOnePodGlassGroupModifier(enabled: usesNativeGlass))
@@ -219,6 +220,7 @@ private struct AllInOneScopeDropdownTile: View {
   }
 
   var body: some View {
+    let _ = AllInOnePerfProbe.record("hud.scopeTile")
     Button {
       guard !isPreviewMode else { return }
       state.togglePopover(.scope)
@@ -295,6 +297,7 @@ private struct AllInOneActionTile: View {
   @State private var isHovered = false
 
   var body: some View {
+    let _ = AllInOnePerfProbe.record("hud.actionTile")
     Button(action: action) {
       AllInOneUnifiedTileContent(
         systemName: kind.systemImage,
@@ -318,6 +321,26 @@ private struct AllInOneActionTile: View {
   }
 }
 
+// MARK: - Live W × H Readout
+
+/// The only HUD view that observes live size, so a resize drag re-renders these leaf texts and
+/// nothing else in the glass container (#900). `field == nil` renders "W × H".
+private struct AllInOneLiveDimensionText: View {
+  @ObservedObject var dimensions: AllInOneLiveDimensions
+  let unit: AllInOneDimensionUnit
+  let field: AllInOneDimensionField?
+
+  var body: some View {
+    let _ = AllInOnePerfProbe.record("hud.dimensionText")
+    let dims = dimensions.displayDimensions(unit: unit)
+    switch field {
+    case .width: Text(verbatim: "\(dims.width)")
+    case .height: Text(verbatim: "\(dims.height)")
+    case nil: Text(verbatim: "\(dims.width) × \(dims.height)")
+    }
+  }
+}
+
 // MARK: - Pod 2: Inline Geometry, Aspect Ratio & Overflow Pod
 
 private struct AllInOneGeometryPodView: View {
@@ -356,7 +379,6 @@ private struct AllInOneGeometryPodView: View {
 
   private var unit: AllInOneDimensionUnit { store.configuration.dimensionUnit }
   private var isLocked: Bool { state.lockedAspectRatio != nil }
-  private var dims: (width: Int, height: Int) { state.displayDimensions(unit: unit) }
 
   /// Current ratio value ("Free", "16:9", …) — tells the user what is applied, not just what the button is.
   private var ratioValueTitle: String {
@@ -380,6 +402,7 @@ private struct AllInOneGeometryPodView: View {
   }
 
   var body: some View {
+    let _ = AllInOnePerfProbe.record("hud.geometryPod")
     HStack(spacing: 6) {
       dimensionSection
       AllInOneEtchedHairline(height: isTallPod ? 28 : 20, usesNativeGlass: usesNativeGlass)
@@ -428,7 +451,6 @@ private struct AllInOneGeometryPodView: View {
       if state.isEditableArea {
         dimensionWell(
           field: .width,
-          displayValue: "\(dims.width)",
           draft: $widthDraft,
           isHovered: $isWidthHovered
         )
@@ -437,7 +459,6 @@ private struct AllInOneGeometryPodView: View {
           .foregroundStyle(.tertiary)
         dimensionWell(
           field: .height,
-          displayValue: "\(dims.height)",
           draft: $heightDraft,
           isHovered: $isHeightHovered
         )
@@ -450,7 +471,7 @@ private struct AllInOneGeometryPodView: View {
               .lineLimit(1)
               .frame(maxWidth: 112, alignment: .leading)
           }
-          Text(verbatim: "\(dims.width) × \(dims.height)")
+          AllInOneLiveDimensionText(dimensions: state.liveDimensions, unit: unit, field: nil)
             .font(.system(size: 12, weight: .medium, design: .monospaced))
             .monospacedDigit()
             .foregroundStyle(.primary)
@@ -490,7 +511,6 @@ private struct AllInOneGeometryPodView: View {
   @ViewBuilder
   private func dimensionWell(
     field: AllInOneDimensionField,
-    displayValue: String,
     draft: Binding<String>,
     isHovered: Binding<Bool>
   ) -> some View {
@@ -526,7 +546,7 @@ private struct AllInOneGeometryPodView: View {
           syncDraftsFromState()
           state.editingDimensionField = field
         } label: {
-          Text(verbatim: displayValue)
+          AllInOneLiveDimensionText(dimensions: state.liveDimensions, unit: unit, field: field)
             .font(.system(size: 12, weight: .medium, design: .monospaced))
             .monospacedDigit()
             .foregroundStyle(.primary)
@@ -640,6 +660,7 @@ private struct AllInOneRatioPopoverContent: View {
   private var isLocked: Bool { state.lockedAspectRatio != nil }
 
   var body: some View {
+    let _ = AllInOnePerfProbe.record("hud.ratioPopover")
     VStack(alignment: .leading, spacing: 10) {
       // Aspect ratio preset chips
       VStack(alignment: .leading, spacing: 6) {
@@ -741,6 +762,7 @@ private struct AllInOneOverflowDropdownTile: View {
   }
 
   var body: some View {
+    let _ = AllInOnePerfProbe.record("hud.overflowTile")
     let isActive = state.activePopover == .overflow
     Button {
       guard !isPreviewMode else { return }
@@ -794,6 +816,7 @@ private struct AllInOneOverflowPopoverContent: View {
   let onOpenCustomize: () -> Void
 
   var body: some View {
+    let _ = AllInOnePerfProbe.record("hud.
```

**File**: `Snapzy/Features/AllInOne/Windows/AllInOneHUDWindows.swift` (modified, +2/-2)
```diff
@@ -117,8 +117,8 @@ final class AllInOneActionBarWindow: NSPanel {
 
     // Only relayout when geometry can actually change (scope change or read-only window/display
     // text change). In `.area` mode, W × H wells are fixed-width so live drags only reposition.
-    targetObservation = state.$target
-      .dropFirst()
+    // `targetDidChange` is a plain subject: unlike `$target` it never replays the current value.
+    targetObservation = state.targetDidChange
       .sink { [weak self] newTarget in
         guard let self, !self.isClosed else { return }
         let scopeChanged = newTarget.scope != self.lastLayoutScope
```

---

### Incident Patch 3: `2e0d1fb8` (2026-12-13)
**Commit Message**: fix: isolate passthrough pixel buffers in ZoomVideoCompositorClass

- Render passthrough frames into exclusively owned buffers from renderContext.newPixelBuffer() so downstream CoreMedia output conformance does not share/race on upstream VideoToolbox CVPixelBuffer color-space attachments (SIGSEGV in setCGColorSpaceID on macOS 15 CI VMs).
- Drain the serial compositor queue in cancelAllPendingVideoCompositionRequests() per AVVideoCompositing requirements.
- Tag synthetic H.264 fixtures in VideoEditorProNLEUpgradeTests with BT.709 AVVideoColorPropertiesKey and tear down AVPlayer instances between sequential exports.

**File**: `Snapzy/Features/VideoEditor/Services/VideoEditorZoomCompositor.swift` (modified, +24/-4)
```diff
@@ -413,7 +413,27 @@ nonisolated class ZoomVideoCompositorClass: NSObject, AVVideoCompositing {
   }
 
   func cancelAllPendingVideoCompositionRequests() {
-    // No pending requests to cancel
+    // Drain in-flight work on the serial queue so every queued request finishes
+    // before CoreMedia tears down the render context.
+    queue.sync {}
+  }
+
+  /// Renders a passthrough source frame into an exclusively owned output buffer from
+  /// `renderContext` so downstream CoreMedia/VideoToolbox output conformance never
+  /// shares or races on the upstream decoder's `CVPixelBuffer` attachments.
+  private func finishPassthrough(
+    _ sourceBuffer: CVPixelBuffer,
+    for request: AVAsynchronousVideoCompositionRequest
+  ) {
+    if let outputBuffer = renderContext?.newPixelBuffer(),
+       CVPixelBufferGetWidth(outputBuffer) == CVPixelBufferGetWidth(sourceBuffer),
+       CVPixelBufferGetHeight(outputBuffer) == CVPixelBufferGetHeight(sourceBuffer) {
+      let sourceImage = CIImage(cvPixelBuffer: sourceBuffer)
+      ciContext.render(sourceImage, to: outputBuffer)
+      request.finish(withComposedVideoFrame: outputBuffer)
+      return
+    }
+    request.finish(withComposedVideoFrame: sourceBuffer)
   }
 
   // MARK: - Frame Processing
@@ -465,7 +485,7 @@ nonisolated class ZoomVideoCompositorClass: NSObject, AVVideoCompositing {
       if let firstTrackID = availableTrackIDs.first(where: { !auxiliaryIDs.contains($0) }),
          let fallbackBuffer = request.sourceFrame(byTrackID: firstTrackID) {
         print("🔄 [Compositor] Frame \(frameCount): Using fallback trackID \(firstTrackID)")
-        request.finish(withComposedVideoFrame: fallbackBuffer)
+        finishPassthrough(fallbackBuffer, for: request)
         return
       }
 
@@ -547,7 +567,7 @@ nonisolated class ZoomVideoCompositorClass: NSObject, AVVideoCompositing {
        !instruction.hasStudioLayers,
        !hasActiveTextAtTime,
        activeTransition == nil {
-      request.finish(withComposedVideoFrame: sourceBuffer)
+      finishPassthrough(sourceBuffer, for: request)
       return
     }
 
@@ -572,7 +592,7 @@ nonisolated class ZoomVideoCompositorClass: NSObject, AVVideoCompositing {
           context: ["frame": "\(frameCount)"]
         )
       }
-      request.finish(withComposedVideoFrame: sourceBuffer)
+      finishPassthrough(sourceBuffer, for: request)
       return
     }
 
```

**File**: `SnapzyTests/Features/VideoEditor/VideoEditorProNLEUpgradeTests.swift` (modified, +23/-4)
```diff
@@ -475,6 +475,11 @@ final class VideoEditorProNLEUpgradeTests: XCTestCase {
         AVVideoCodecKey: AVVideoCodecType.h264,
         AVVideoWidthKey: width,
         AVVideoHeightKey: height,
+        AVVideoColorPropertiesKey: [
+          AVVideoColorPrimariesKey: AVVideoColorPrimaries_ITU_R_709_2,
+          AVVideoTransferFunctionKey: AVVideoTransferFunction_ITU_R_709_2,
+          AVVideoYCbCrMatrixKey: AVVideoYCbCrMatrix_ITU_R_709_2,
+        ],
       ]
     )
     videoInput.expectsMediaDataInRealTime = false
@@ -924,27 +929,41 @@ final class VideoEditorProNLEUpgradeTests: XCTestCase {
       "Handoff from inserted .file clip back to primary clip with independent audio lane must mute AVPlayer immediately"
     )
     state.pause()
+    state.player.replaceCurrentItem(with: nil)
+    state.cancelPendingPerformanceWork()
 
     // 3. Export with an inserted `.file` clip and non-default global `audioVolume` (`0.25`) applies the volume!
     let exportStateUnity = VideoEditorState(url: primaryURL)
     await exportStateUnity.loadMetadata()
-    defer { exportStateUnity.cancelPendingPerformanceWork() }
     _ = await exportStateUnity.insertClip(url: insertedURL, at: 1)
 
     let unityOutURL = tempDir.appendingPathComponent("export_inserted_unity.mp4")
-    try await VideoEditorExporter.exportTrimmed(state: exportStateUnity, to: unityOutURL) { _ in }
+    do {
+      defer {
+        exportStateUnity.pause()
+        exportStateUnity.player.replaceCurrentItem(with: nil)
+        exportStateUnity.cancelPendingPerformanceWork()
+      }
+      try await VideoEditorExporter.exportTrimmed(state: exportStateUnity, to: unityOutURL) { _ in }
+    }
 
     let exportStateAttenuated = VideoEditorState(url: primaryURL)
     await exportStateAttenuated.loadMetadata()
-    defer { exportStateAttenuated.cancelPendingPerformanceWork() }
     _ = await exportStateAttenuated.insertClip(url: insertedURL, at: 1)
     var quietSettings = exportStateAttenuated.exportSettings
     quietSettings.audioMode = .custom
     quietSettings.audioVolume = 0.25
     exportStateAttenuated.updateExportSettings(quietSettings)
 
     let quietOutURL = tempDir.appendingPathComponent("export_inserted_quiet.mp4")
-    try await VideoEditorExporter.exportTrimmed(state: exportStateAttenuated, to: quietOutURL) { _ in }
+    do {
+      defer {
+        exportStateAttenuated.pause()
+        exportStateAttenuated.player.replaceCurrentItem(with: nil)
+        exportStateAttenuated.cancelPendingPerformanceWork()
+      }
+      try await VideoEditorExporter.exportTrimmed(state: exportStateAttenuated, to: quietOutURL) { _ in }
+    }
 
     // Measure peak PCM amplitude inside the inserted `.file` clip span (`2.3s ... 3.7s`).
     let unityInsertedPeak = try await measureAudioPeak(in: unityOutURL, range: 2.3 ... 3.7)
```

#### Recent Merged Pull Requests:
- **PR #910** (2026-12-15): chore: release v2.4.0-beta.7 (@github-actions[bot])
- **PR #909** (2026-12-15): fix: Eliminate live area drag and resize hitches in All-in-One and Recording (@duongductrong)
- **PR #908** (2026-12-15): ci: Set GH_REPO so the stable release auto-dispatch can run (backport #907) (@github-actions[bot])
- **PR #907** (2026-12-15): ci: Set GH_REPO so the stable release auto-dispatch can run (@duongductrong)
- **PR #906** (2026-12-15): chore: release v2.3.3 (@github-actions[bot])
- **PR #905** (2026-12-15): fix: Stop the idle config.toml sync loop that slowed the whole app (#867) (backport #904) (@github-actions[bot])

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

## X. Stop the idle config.toml sync loop that slowed the whole app

**RULE**:
When implementing operations in `Snapzy/Services/Configuration/SnapzyConfigurationAutomationStepCodec.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in duongductrong/Snapzy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `93b9f02a`: Stop the idle config.toml sync loop that slowed the whole app. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Snapzy/Services/Configuration/SnapzyConfigurationAutomationStepCodec.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
        if let json = SnapzyConfigurationAutomationsCodec.encodeJSONString(raw) {
      if let json = SnapzyConfigurationAutomationsCodec.encodeJSONString(raw) {
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        if let data = try? JSONEncoder().encode(raw), let json = String(data: data, encoding: .utf8) {
      if let data = try? JSONEncoder().encode(raw), let json = String(data: data, encoding: .utf8) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `93b9f02a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
