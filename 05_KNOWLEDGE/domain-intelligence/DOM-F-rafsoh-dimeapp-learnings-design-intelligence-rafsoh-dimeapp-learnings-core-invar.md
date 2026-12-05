# Domain F — Design Intelligence: Design Intelligence: rafsoh-dimeapp-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rafsoh-dimeapp-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T23:27:56.131Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rafsoh-dimeapp-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rafsoh-dimeapp-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T23:27:56.131Z`  
> **Learning ID**: `LEARN-EVO-rafsoh-dimeapp-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), H (Technical Construction Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rafsoh-dimeapp-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rafsoh-dimeapp-learnings.md`  
> **Source**: github ([https://github.com/rafsoh/dimeApp](https://github.com/rafsoh/dimeApp))  
> **Source Version**: `060d532a`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T23:27:49.838Z  
> **Learning ID**: `learn-github-rafsoh-dimeapp`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): rafsoh/dimeApp

> **Canonical Artifact**: `07_PROJECT_LEARNING/rafsoh-dimeapp-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/rafsoh/dimeApp](https://github.com/rafsoh/dimeApp))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-05T23:27:49.833Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `rafsoh/dimeApp`
- **Description**: Dime is a beautiful expense tracker built with iOS design guidelines in mind.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1941 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `android/app/src/main/java/com/rafaelsoh/dime/ui/components/EmptyStateView.kt`
```
package com.rafaelsoh.dime.ui.components

import androidx.annotation.DrawableRes
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.widthIn
import androidx.compose.material3.Icon
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextAlign
import androidx.compose.ui.unit.dp
import com.rafaelsoh.dime.ui.theme.Dime
import com.rafaelsoh.dime.ui.theme.appFont

/** iOS `EmptyStateView`: a large symbol over a short message, centred in the space it's given. */
@Composable
fun EmptyStateView(@DrawableRes icon: Int, title: String, modifier: Modifier = Modifier) {
    Box(contentAlignment = Alignment.Center, modifier = modifier.fillMaxSize()) {
        Column(
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.spacedBy(12.dp),
            // As iOS: the text is up to 280 wide, inside the padding.
            modifier = Modifier
                .padding(horizontal = 20.dp, vertical = 24.dp)
                .widthIn(max = 280.dp),
        ) {
            // A 40-point symbol.
            Icon(painterResource(icon), contentDescription = null, tint = Dime.colors.subtitleText, modifier = Modifier.size(46.dp))
            Text(title, style = appFont(20, FontWeight.Medium), color = Dime.colors.subtitleText, textAlign = TextAlign.Center)
        }
    }
}

```

### Core Architecture Module: `app/dime/Data/AutoCategoryQueue.swift`
```
//
//  AutoCategoryQueue.swift
//  dime
//
//  Auto-Categorise, as far as everything that saves transactions needs it: the app, its
//  widgets and Shortcuts. Apple Intelligence itself only runs in the app (see AutoCategorizer).
//

import CoreData
import Foundation

/// Transactions waiting for Apple Intelligence to pick their category, and the ones the user wants left
/// without one. Kept in the app group, so a transaction logged from a widget is categorised the next time
/// Dime opens.
struct AutoCategoryQueue {
    /// The shared Auto-Categorise setting.
    static let enabledKey = "autoCategorise"

    /// Posted when transactions are queued, so the app can start on them straight away.
    static let didQueueNotification = Notification.Name("DimeAutoCategoryDidQueue")

    private static let queueKey = "autoCategoriseQueue"
    private static let keptKey = "autoCategoriseKeptUncategorised"

    /// How many transactions the user left without a category are remembered.
    static let keptLimit = 2000

    /// A queued transaction that doesn't turn up for this long, deleted or never synced, is forgotten.
    static let lifetime: TimeInterval = 7 * 24 * 60 * 60

    /// Tries before a transaction the model keeps failing on is left as it is.
    static let maximumAttempts = 3

    struct Entry: Codable, Equatable {
        var queuedAt: Date
        var attempts: Int
    }

    let defaults: UserDefaults?

    init(defaults: UserDefaults? = UserDefaults(suiteName: "group.com.rafaelsoh.dime")) {
        self.defaults = defaults
    }

    var isEnabled: Bool {
        defaults?.bool(forKey: Self.enabledKey) == true
    }

    // MARK: Which transactions

    /// Whether the transaction is one to categorise: it has no category, isn't a transfer, has a note with
    /// words or emoji in it, and isn't one the user chose to leave without a category.
    func wantsCategory(_ transaction: Transaction) -> Bool {
        guard !transaction.isGone, transaction.category == nil, !transaction.isTransfer,
              Self.hasMeaningfulText(transaction.wrappedNote)
        else {
            return false
        }

        return !isKeptUncategorised(transaction)
    }

    /// A note of only numbers and punctuation can't say what something was, so it isn't worth asking about.
    static func hasMeaningfulText(_ note: String) -> Bool {
        note.unicodeScalars.contains { CharacterSet.letters.contains($0) || $0.properties.isEmojiPresentation }
    }

    // MARK: Left without a category

    /// Remembers that the user took the transaction's category away, so it's never given one again.
    func keepUncategorised(_ transaction: Transaction) {
        guard let id = transaction.id?.uuidString else {
            return
        }

        var kept = defaults?.stringArray(forKey: Self.keptKey) ?? []
        kept.removeAll { $0 == id }
        kept.append(id)
        defaults?.set(Array(kept.suffix(Self.keptLimit)), forKey: Self.keptKey)

        remove([transaction])
    }

    func isKeptUncategorised(_ transaction: Transaction) -> Bool {
        guard let id = transaction.id?.uuidString else {
            return false
        }

        return defaults?.stringArray(forKey: Self.keptKey)?.contains(id) == true
    }

    // MARK: Queue

    var entries: [UUID: Entry] {
        guard let data = defaults?.data(forKey: Self.queueKey),
              let stored = try? JSONDecoder().decode([String: Entry].self, from: data)
        else {
            return [:]
        }

        var entries: [UUID: Entry] = [:]

        for (key, entry) in stored {
            if let id = UUID(uuidString: key) {
                entries[id] = entry
            }
        }

        return entries
    }

    private func store(_ entries: [UUID: Entry]) {
        guard !entries.isEmpty else {
            defaults?.removeObject(forKey: Self.queueKey)
            return
        }

        var stored: [String: Entry] = [:]

        for (id, entry) in entries {
            stored[id.uuidString] = entry
        }

        if let data = try? JSONEncoder().encode(stored) {
            defaults?.set(data, forKey: Self.queueKey)
        }
    }

    /// Queues the transactions that want a category, when the Feature Lab switch is on. Call it once
    /// they're saved.
    ///
    /// - Parameter announce: Whether to post `didQueueNotification`, so the app starts on them.
    /// - Returns: Whether any were queued.
    @discardableResult
    func add(_ transactions: [Transaction], announce: Bool = true) -> Bool {
        guard isEnabled else {
            return false
        }

        let ids = transactions.filter { wantsCategory($0) }.compactMap(\.id)

        guard !ids.isEmpty else {
            return false
        }

        var current = entries

        for id in ids where current[id] == nil {
            current[id] = Entry(queuedAt: .now, attempts: 0)
        }

        store(current)

        if announce {
            NotificationCenter.default.post(name: Self.didQueueNotification, object: nil)
        }

        return true
    }

    /// Queues a new occurrence of a recurring transaction, unless the user left the recurring transaction
    /// without a category: then the occurrence is left without one too.
    func addOccurrence(_ occurrence: Transaction, of recurring: Transaction) {
        if isKeptUncategorised(recurring) {
            keepUncategorised(occurrence)
        } else {
            add([occurrence])
        }
    }

    func remove(_ transactions: [Transaction]) {
        remove(ids: transactions.compactMap(\.id))
    }

    func remove(ids: [UUID]) {
        var current = entries

        guard ids.contains(where: { current[$0] != nil }) else {
            return
        }

        for id in ids {
            current[id] = nil
        }

        store(current)
    }

    /// Counts a try that failed, say because the model was busy. After `maximumAttempts` the transaction is
    /// forgotten and stays as the user logged it.
    func recordFailedAttempt(ids: [UUID]) {
        var current = entries

        for id in ids {
            guard var entry = current[id] else {
                continue
            }

            entry.attempts += 1
            current[id] = entry.attempts >= Self.maximumAttempts ? nil : entry
        }

        store(current)
    }

    /// Forgets transactions queued so long ago that they're never going to turn up.
    func removeExpired(now: Date = .now) {
        let current = entries
        let kept = current.filter { now.timeIntervalSince($0.value.queuedAt) < Self.lifetime }

        if kept.count != current.count {
            store(kept)
        }
    }

    func clear() {
        defaults?.removeObject(forKey: Self.queueKey)
    }
}

```

### Core Architecture Module: `app/dime/StartupIntroQueue.swift`
```
//
//  StartupIntroQueue.swift
//  dime
//

import Foundation

enum StartupIntro: Identifiable {
    case accounts
    case autoCategorise
    case whatsNew([WhatsNewRelease])

    var id: String {
        switch self {
        case .accounts: return "accounts"
        case .autoCategorise: return "autoCategorise"
        case .whatsNew: return "whatsNew"
        }
    }

    private static let autoCategoriseSeenKey = "autoCategoriseIntroSeen"
    private static var defaults: UserDefaults {
        UserDefaults(suiteName: "group.com.rafaelsoh.dime") ?? .standard
    }

    static var hasSeenAutoCategorise: Bool {
        defaults.bool(forKey: autoCategoriseSeenKey)
    }

    func markSeen() {
        switch self {
        case .accounts:
            AccountsIntro.markSeen()
        case .autoCategorise:
            Self.defaults.set(true, forKey: Self.autoCategoriseSeenKey)
        case .whatsNew:
            WhatsNew.markSeen()
        }
    }
}

/// A single presentation slot for the app process. An interrupted or blocked launch can try again
/// once the home screen is ready. Dismissal, view recreation and foregrounding never refill the slot.
@MainActor
final class StartupIntroQueue {
    static let shared = StartupIntroQueue()

    private(set) var usedSlot = false

    func skipForOnboarding() {
        usedSlot = true
    }

    func takeNext(
        appVersion: String,
        accountsSeen: Bool,
        autoCategoriseSeen: Bool,
        supportsAutoCategorise: @autoclosure () -> Bool,
        unseenReleases: @autoclosure () -> [WhatsNewRelease],
        forcedIntro: StartupIntro? = nil
    ) -> StartupIntro? {
        guard !usedSlot else { return nil }

        let intro: StartupIntro
        if let forcedIntro {
            intro = forcedIntro
        } else if !accountsSeen, appVersion.compare("3.1", options: .numeric) != .orderedAscending {
            intro = .accounts
        } else if !autoCategoriseSeen, appVersion == "3.1.1", supportsAutoCategorise() {
            intro = .autoCategorise
        } else {
            let releases = unseenReleases()
            guard !releases.isEmpty else { return nil }
            intro = .whatsNew(releases)
        }

        usedSlot = true
        return intro
    }
}

```

### Core Architecture Module: `app/dime/Utilities/AppVersion.swift`
```
//
//  AppVersion.swift
//  dime
//
//  Created by Rafael Soh on 25/8/22.
//

import Foundation
import UIKit

extension UIApplication {
    static var appVersion: String? {
        return Bundle.main.object(forInfoDictionaryKey: "CFBundleShortVersionString") as? String
    }

    static var buildNumber: String? {
        return Bundle.main.object(forInfoDictionaryKey: "CFBundleVersion") as? String
    }
}

```

### Core Architecture Module: `app/dime/Utilities/Authentication.swift`
```
//
//  Authentication.swift
//  Bonsai
//
//  Created by Rafael Soh on 7/7/22.
//

import Darwin
import Foundation
import LocalAuthentication
import SwiftUI

enum AppLockGracePeriod: Int, CaseIterable {
    case immediately = 0
    case oneMinute = 60
    case fiveMinutes = 300
    case fifteenMinutes = 900

    var title: String {
        switch self {
        case .immediately: return String(localized: "Immediately")
        case .oneMinute: return String(localized: "1 minute")
        case .fiveMinutes: return String(localized: "5 minutes")
        case .fifteenMinutes: return String(localized: "15 minutes")
        }
    }
}

@MainActor
final class AppLockViewModel: ObservableObject {
    static let shared = AppLockViewModel()

    private static let enabledKey = "appLockEnabled"
    private static let gracePeriodKey = "appLockGracePeriod"

    private let defaults: UserDefaults
    private let now: () -> TimeInterval
    private var authenticatedAt: TimeInterval?
    private var authenticationContext: LAContext?
    // The Face ID sheet makes the scene inactive. That isn't leaving the app.
    private var resignedForAuthentication = false

    @Published private(set) var isAppLockEnabled: Bool
    @Published private(set) var isAppUnLocked = false
    @Published private(set) var enrollmentError = false

    @Published var gracePeriod: AppLockGracePeriod {
        didSet { defaults.set(gracePeriod.rawValue, forKey: Self.gracePeriodKey) }
    }

    init(
        defaults: UserDefaults = .standard,
        now: @escaping () -> TimeInterval = {
            // This clock includes time spent asleep and is unaffected by changes to the system date.
            TimeInterval(clock_gettime_nsec_np(CLOCK_MONOTONIC_RAW)) / 1_000_000_000
        }
    ) {
        self.defaults = defaults
        self.now = now
        isAppLockEnabled = defaults.bool(forKey: Self.enabledKey)
        gracePeriod = AppLockGracePeriod(rawValue: defaults.integer(forKey: Self.gracePeriodKey)) ?? .immediately

        #if DEBUG
        // Screenshots: `-appLockEnabled YES -appLockUnlocked` starts with App Lock on and already unlocked,
        // since the simulator has no Face ID to unlock with.
        if ProcessInfo.processInfo.arguments.contains("-appLockUnlocked") {
            unlockAfterAuthentication()
        }
        #endif
    }

    func sceneWillResignActive() {
        if authenticationContext != nil {
            resignedForAuthentication = true
            return
        }
        lockIfGracePeriodExpired()
    }

    func sceneDidEnterBackground() {
        resignedForAuthentication = false
        let context = authenticationContext
        authenticationContext = nil
        context?.invalidate()
        lockIfGracePeriodExpired()
    }

    func sceneWillEnterForeground() {
        // Before the scene's links are delivered, so one opened after the period ends waits for unlocking.
        lockIfGracePeriodExpired()
    }

    func sceneDidBecomeActive() {
        if resignedForAuthentication {
            resignedForAuthentication = false
            return
        }
        // Immediate locking happened when leaving.
        if gracePeriod != .immediately {
            lockIfGracePeriodExpired()
        }
    }

    func unlockAfterAuthentication() {
        authenticatedAt = now()
        isAppUnLocked = true
    }

    private func lockIfGracePeriodExpired() {
        guard isAppLockEnabled, let authenticatedAt,
              now() - authenticatedAt >= TimeInterval(gracePeriod.rawValue) else { return }
        self.authenticatedAt = nil
        isAppUnLocked = false
    }

    func appLockStateChange(appLockState: Bool) {
        let reason = appLockState
            ? String(localized: "Provide Touch ID/Face ID to enable App Lock")
            : String(localized: "Provide Touch ID/Face ID to disable App Lock")
        authenticate(reason: reason) { [weak self] in
            guard let self else { return }
            self.defaults.set(appLockState, forKey: Self.enabledKey)
            if appLockState {
                self.unlockAfterAuthentication()
                self.isAppLockEnabled = true
            } else {
                self.isAppLockEnabled = false
                self.authenticatedAt = nil
                self.isAppUnLocked = false
            }
        }
    }

    func appLockValidation() {
        guard isAppLockEnabled, !isAppUnLocked else { return }
        authenticate(reason: String(localized: "Unlock App")) { [weak self] in
            self?.unlockAfterAuthentication()
        }
    }

    private func authenticate(reason: String, onSuccess: @escaping () -> Void) {
        guard authenticationContext == nil else { return }

        let context = LAContext()
        var error: NSError?
        let biometricsAvailable = context.canEvaluatePolicy(.deviceOwnerAuthenticationWithBiometrics, error: &error)
        enrollmentError = !biometricsAvailable
        guard biometricsAvailable else {
            if let error {
                print(error.localizedDescription)
            }
            if let settingsURL = URL(string: UIApplication.openSettingsURLString) {
                UIApplication.shared.open(settingsURL)
            }
            return
        }

        authenticationContext = context
        context.evaluatePolicy(.deviceOwnerAuthentication, localizedReason: reason) { [weak self] success, error in
            DispatchQueue.main.async {
                guard let self, self.authenticationContext === context else { return }
                self.authenticationContext = nil
                if success {
                    onSuccess()
                } else if let error {
                    print(error.localizedDescription)
                }
            }
        }
    }
}

```

### Core Architecture Module: `app/dime/Utilities/BottomSheet.swift`
```
//
//  BottomSheet.swift
//  dime
//
//  Created by Rafael Soh on 1/7/23.
//

import SwiftUI
import UIKit

// 1 - Create a UISheetPresentationController that can be used in a SwiftUI interface
struct SheetPresentationForSwiftUI<Content>: UIViewRepresentable where Content: View {
    @Binding var isPresented: Bool
    let onDismiss: (() -> Void)?
    let detents: [UISheetPresentationController.Detent]
    let content: Content

    init(
        _ isPresented: Binding<Bool>,
        onDismiss: (() -> Void)? = nil,
        detents: [UISheetPresentationController.Detent] = [.medium()],
        @ViewBuilder content: () -> Content
    ) {
        _isPresented = isPresented
        self.onDismiss = onDismiss
        self.detents = detents
        self.content = content()
    }

    func makeUIView(context _: Context) -> UIView {
        let view = UIView()
        return view
    }

    func updateUIView(_ uiView: UIView, context: Context) {
        // Create the UIViewController that will be presented by the UIButton
        let viewController = UIViewController()

        // Create the UIHostingController that will embed the SwiftUI View
        let hostingController = UIHostingController(rootView: content)

        // Add the UIHostingController to the UIViewController
        viewController.addChild(hostingController)
        viewController.view.addSubview(hostingController.view)

        // Set constraints
        hostingController.view.translatesAutoresizingMaskIntoConstraints = false
        hostingController.view.leftAnchor.constraint(equalTo: viewController.view.leftAnchor).isActive = true
        hostingController.view.topAnchor.constraint(equalTo: viewController.view.topAnchor).isActive = true
        hostingController.view.rightAnchor.constraint(equalTo: viewController.view.rightAnchor).isActive = true
        hostingController.view.bottomAnchor.constraint(equalTo: viewController.view.bottomAnchor).isActive = true
        hostingController.didMove(toParent: viewController)

        // Set the presentationController as a UISheetPresentationController
        if let sheetController = viewController.presentationController as? UISheetPresentationController {
            sheetController.detents = detents
            sheetController.prefersGrabberVisible = true
            sheetController.prefersScrollingExpandsWhenScrolledToEdge = false
            sheetController.largestUndimmedDetentIdentifier = .medium
        }

        // Set the coordinator (delegate)
        // We need the delegate to use the presentationControllerDidDismiss function
        viewController.presentationController?.delegate = context.coordinator

        if isPresented {
            // Present the viewController
            uiView.window?.rootViewController?.present(viewController, animated: true)
        } else {
            // Dismiss the viewController
            uiView.window?.rootViewController?.dismiss(animated: true)
        }
    }

    /* Creates the custom instance that you use to communicate changes
     from your view controller to other parts of your SwiftUI interface.
      */
    func makeCoordinator() -> Coordinator {
        Coordinator(isPresented: $isPresented, onDismiss: onDismiss)
    }

    class Coordinator: NSObject, UISheetPresentationControllerDelegate {
        @Binding var isPresented: Bool
        let onDismiss: (() -> Void)?

        init(isPresented: Binding<Bool>, onDismiss: (() -> Void)? = nil) {
            _isPresented = isPresented
            self.onDismiss = onDismiss
        }

        func presentationControllerDidDismiss(_: UIPresentationController) {
            isPresented = false
            if let onDismiss = onDismiss {
                onDismiss()
            }
        }
    }
}

// 2 - Create the SwiftUI modifier conforming to the ViewModifier protocol
struct SheetWithDetentsViewModifier<SwiftUIContent>: ViewModifier where SwiftUIContent: View {
    @Binding var isPresented: Bool
    let onDismiss: (() -> Void)?
    let detents: [UISheetPresentationController.Detent]
    let swiftUIContent: SwiftUIContent

    init(isPresented: Binding<Bool>, detents: [UISheetPresentationController.Detent] = [.medium()], onDismiss: (() -> Void)? = nil, content: () -> SwiftUIContent) {
        _isPresented = isPresented
        self.onDismiss = onDismiss
        swiftUIContent = content()
        self.detents = detents
    }

    func body(content: Content) -> some View {
        ZStack {
            SheetPresentationForSwiftUI($isPresented, onDismiss: onDismiss, detents: detents) {
                swiftUIContent
            }.fixedSize()
            content
        }
    }
}

// 3 - Create extension on View that makes it easier to use the custom modifier
extension View {
    func sheetWithDetents<Content>(
        isPresented: Binding<Bool>,
        detents: [UISheetPresentationController.Detent],
        onDismiss: (() -> Void)?,
        content: @escaping () -> Content
    ) -> some View where Content: View {
        modifier(
            SheetWithDetentsViewModifier(
                isPresented: isPresented,
                detents: detents,
                onDismiss: onDismiss,
                content: content
            )
        )
    }
}

```

### Core Architecture Module: `app/dime/Utilities/CSVImport.swift`
```
//
//  CSVImport.swift
//  dime
//

import Foundation

enum CSVExport {
    // Columns added later go last, so the earlier ones stay where older exports had them.
    static let header = "Date,Note,Amount,Category,Type,Currency,Account\n"

    /// A transfer's legs have their own types, so importing an export recreates the transfer rather than
    /// counting it as an expense and an income.
    static let transferOutType = "Transfer Out"
    static let transferInType = "Transfer In"

    /// Two decimals as before, or three for currencies like KWD so no digit is lost.
    static func amount(_ amount: Double, currencyCode: String) -> String {
        String(format: "%.\(max(2, CurrencyDigits.fractionDigits(for: currencyCode)))f", amount)
    }
}

struct CSVTable {
    let headers: [String]
    let hasHeaderRow: Bool
    /// Every row is padded to `headers.count`.
    let rows: [[String]]

    var columnCount: Int { headers.count }

    func column(_ index: Int) -> [String] {
        rows.map { $0[index] }
    }

    /// Reads comma, semicolon or tab separated text, with quoted fields that may hold separators, quotes and line breaks.
    static func parse(_ text: String) -> CSVTable? {
        var text = text
        if text.hasPrefix("\u{FEFF}") {
            text.removeFirst()
        }

        let delimiter = detectDelimiter(text)
        var records = parseRecords(text, delimiter: delimiter)
            .map { $0.map { $0.trimmingCharacters(in: .whitespaces) } }
            .filter { record in record.contains { !$0.isEmpty } }

        guard let first = records.first else { return nil }

        let width = records.map(\.count).max() ?? 0
        guard width >= 2 else { return nil }

        // A header row names its columns; data rows hold at least one amount or date.
        let hasHeaderRow = records.count > 1 && !first.contains { ImportParsing.amount($0) != nil || ImportParsing.looksLikeDate($0) }

        var headers: [String] = []
        if hasHeaderRow {
            headers = records.removeFirst()
        }

        guard !records.isEmpty else { return nil }

        headers = (0 ..< width).map { index in
            let name = index < headers.count ? headers[index] : ""
            return name.isEmpty ? String(format: NSLocalizedString("Column %lld", comment: "an unnamed column in an imported file"), index + 1) : name
        }

        let rows = records.map { record in
            record.count < width ? record + Array(repeating: "", count: width - record.count) : record
        }

        return CSVTable(headers: headers, hasHeaderRow: hasHeaderRow, rows: rows)
    }

    private static func detectDelimiter(_ text: String) -> Character {
        let firstLine = text.prefix { $0 != "\n" && $0 != "\r\n" && $0 != "\r" }
        var counts: [Character: Int] = [",": 0, ";": 0, "\t": 0]
        var inQuotes = false

        for character in firstLine {
            if character == "\"" {
                inQuotes.toggle()
            } else if !inQuotes, counts[character] != nil {
                counts[character, default: 0] += 1
            }
        }

        let best = counts.max { $0.value < $1.value || ($0.value == $1.value && $0.key != ",") }
        return (best?.value ?? 0) > 0 ? best!.key : ","
    }

    private static func parseRecords(_ text: String, delimiter: Character) -> [[String]] {
        var records: [[String]] = []
        var record: [String] = []
        var field = ""
        var inQuotes = false
        var characters = text.makeIterator()
        var pending: Character? = characters.next()

        while let character = pending {
            pending = characters.next()

            if inQuotes {
                if character == "\"" {
                    if pending == "\"" {
                        field.append("\"")
                        pending = characters.next()
                    } else {
                        inQuotes = false
                    }
                } else {
                    field.append(character)
                }
                continue
            }

            switch character {
            case "\"" where field.trimmingCharacters(in: .whitespaces).isEmpty:
                field = ""
                inQuotes = true
            case delimiter:
                record.append(field)
                field = ""
            // "\r\n" is a single Character in Swift.
            case "\n", "\r\n", "\r":
                record.append(field)
                records.append(record)
                record = []
                field = ""
            default:
                field.append(character)
            }
        }

        if !field.isEmpty || !record.isEmpty {
            record.append(field)
            records.append(record)
        }

        return records
    }
}

enum ImportField: CaseIterable, Hashable {
    case date, amount, category, note, type, currency, account

    var title: String {
        switch self {
        case .date: return "Date"
        case .amount: return "Amount"
        case .category: return "Category"
        case .note: return "Note"
        case .type: return "Type"
        case .currency: return "Currency"
        case .account: return "Account"
        }
    }

    var systemImage: String {
        switch self {
        case .date: return "calendar"
        case .amount: return "dollarsign.circle.fill"
        case .category: return "square.grid.2x2.fill"
        case .note: return "doc.plaintext.fill"
        case .type: return "plusminus"
        case .currency: return "coloncurrencysign.circle.fill"
        case .account: return AccountSymbol.filled
        }
    }

    var isRequired: Bool {
        switch self {
        case .date, .amount: return true
        case .category, .note, .type, .currency, .account: return false
        }
    }

    var headerKeywords: [String] {
        switch self {
        case .date: return ["date", "time", "day", "when", "posted"]
        case .amount: return ["amount", "value", "price", "cost", "sum", "total", "spent"]
        case .category: return ["category", "categories", "tag", "group"]
        case .note: return ["note", "description", "memo", "title", "name", "payee", "merchant", "details", "subtitle"]
        case .type: return ["type", "kind", "direction", "income/expense", "flow"]
        case .currency: return ["currency", "ccy", "currency code", "iso currency"]
        case .account: return ["account", "wallet", "account name"]
        }
    }
}

enum ImportParsing {
    private static let posix = Locale(identifier: "en_US_POSIX")

    static let dateFormats = [
        "yyyy-MM-dd HH:mm:ss Z", "yyyy-MM-dd'T'HH:mm:ss.SSSZ", "yyyy-MM-dd'T'HH:mm:ssZ", "yyyy-MM-dd'T'HH:mm:ss",
        "yyyy-MM-dd HH:mm:ss", "yyyy-MM-dd HH:mm", "yyyy-MM-dd", "yyyy/MM/dd HH:mm", "yyyy/MM/dd", "yyyy.MM.dd", "yyyyMMdd",
        "dd/MM/yyyy HH:mm:ss", "dd/MM/yyyy HH:mm", "dd/MM/yyyy", "dd/MM/yy", "dd-MM-yyyy", "dd.MM.yyyy",
        "MM/dd/yyyy HH:mm:ss", "MM/dd/yyyy h:mm a", "MM/dd/yyyy HH:mm", "MM/dd/yyyy", "MM/dd/yy", "MM-dd-yyyy",
        "d MMM yyyy", "dd MMM yyyy", "d MMMM yyyy", "MMM d, yyyy", "MMMM d, yyyy", "dd-MMM-yyyy", "d-MMM-yy"
    ]

    private static var formatters: [String: DateFormatter] = [:]

    static func formatter(for format: String) -> DateFormatter {
        // The built-in patterns are English, so they stay on a POSIX calendar.
        // A format typed by hand that names a month or weekday follows the device locale.
        let named = !dateFormats.contains(format) && (format.contains("MMM") || format.contains("E"))
        let key = (named ? "local:" : "posix:") + format
        if let formatter = formatters[key] {
            return formatter
        }
        let formatter = DateFormatter()
        if named {
            formatter.locale = .current
        } else {
            formatter.locale = posix
            formatter.calendar = Calendar(identifier: .gregorian)
            formatter.isLenient = false
        }
        formatter.dateFormat = format
        formatters[key] = formatter
        return formatter
    }

    static func date(_ raw: String, format: String) -> Date? {
        let value = raw.trimmingCharacters(in: .whitespaces)
        guard !value.isEmpty, separatorsMatch(value, format: format) else { return nil }
        return formatter(for: format).date(from: value)
    }

    /// DateFormatter accepts any separator in place of the format's, so "03.01.2024" would read as "dd/MM/yyyy".
    private static func separatorsMatch(_ value: String, format: String) -> Bool {
        let isSeparator: (Character) -> Bool = { !$0.isLetter && !$0.isNumber && !$0.isWhitespace && $0 != "'" }
        var valueSeparators = value.filter(isSeparator)
        let formatSeparators = format.filter(isSeparator)

        // The time zone's sign and colon, as in "+0000" or "-05:00", aren't separators in the format.
        if format.hasSuffix("Z"), let sign = valueSeparators.lastIndex(where: { $0 == "+" || $0 == "-" }), valueSeparators.count > formatSeparators.count {
            valueSeparators = String(valueSeparators[..<sign])
        }
        return valueSeparators == formatSeparators
    }

    static func looksLikeDate(_ raw: String) -> Bool {
        dateFormats.contains { date(raw, format: $0) != nil }
    }

    /// The formats that read at least `threshold` of the non-empty samples, those reading the most first. Day-first and
    /// month-first formats that read as many are ordered by the device's region.
    static func dateFormats(fitting samples: [String], threshold: Double = 0.8) -> [String] {
        let values = samples.filter { !$0.isEmpty }
        guard !values.isEmpty else { return [] }

        let localTemplate = DateFormatter.dateFormat(fromTemplate: "ddMMyyyy", options: 0, locale: .current) ?? ""
        let regionIsDayFirst = (localTemplate.firstIndex(of: "d") ?? localTemplate.endIndex) < (localTemplate.firstIndex(of: "M") ?? localTemplate.
```

### Core Architecture Module: `app/dime/Utilities/Color.swift`
```
//
//  Color.swift
//  xpenz
//
//  Created by Rafael Soh on 10/5/22.
//

import Combine
import Foundation
import SwiftUI

extension Color {
    static let colourMigrationDictionary: [String: String] = [
        "1": "#279AF4",
        "2": "#EC7A58",
        "3": "#A6678A",
        "4": "#C56AF7",
        "5": "#6E7BF1",
        "6": "#F3BF56",
        "7": "#ED80A2",
        "8": "#F6D24A",
        "9": "#E34D63",
        "10": "#61C7FA",
        "11": "#7014F5",
        "12": "#EB7068",
        "13": "#84B4EB",
        "14": "#4088AD",
        "15": "#B8D6FA",
        "16": "#C38D5D",
        "17": "#A0ACF9",
        "18": "#7CB0AA",
        "19": "#F6D489",
        "20": "#88997A",
        "21": "#F1AF8A",
        "22": "#2D4B7B",
        "23": "#5FAF9F",
        "24": "#D46D7F"
    ]

    /// The next palette colour that is not already used. Once every colour is
    /// in use, colours repeat from the start of the palette.
    static func nextExpenseColour(used: [String]) -> String {
        guard !colorArray.isEmpty else { return "#FFFFFF" }
        if let unused = colorArray.first(where: { !used.contains($0) }) {
            return unused
        }
        return colorArray[used.count % colorArray.count]
    }

    static let colorArray: [String] = [
        "#279AF4",
        "#EC7A58",
        "#A6678A",
        "#C56AF7",
        "#6E7BF1",
        "#F3BF56",
        "#ED80A2",
        "#F6D24A",
        "#E34D63",
        "#61C7FA",
        "#7014F5",
        "#EB7068",
        "#84B4EB",
        "#4088AD",
        "#B8D6FA",
        "#C38D5D",
        "#A0ACF9",
        "#7CB0AA",
        "#F6D489",
        "#88997A",
        "#F1AF8A",
        "#2D4B7B",
        "#5FAF9F",
        "#D46D7F"
    ]

    static let neuBackground = Color(hex: "f0f0f3")
    static let dropShadow = Color(hex: "aeaec0").opacity(0.4)
    static let dropLight = Color(hex: "ffffff")

    init(hex: String) {
        let hex = hex.trimmingCharacters(in: CharacterSet.alphanumerics.inverted)
        var int = UInt64()
        Scanner(string: hex).scanHexInt64(&int)
        let r, g, b: UInt64
        switch hex.count {
        case 6: // RGB (12-bit)
            (r, g, b) = (int >> 16, int >> 8 & 0xFF, int & 0xFF)
        case 8: // ARGB (16-bit)
            (_, r, g, b) = (int >> 24, int >> 16 & 0xFF, int >> 8 & 0xFF, int & 0xFF)
        default:
            (r, g, b) = (0, 0, 0)
        }
        self.init(.sRGB, red: Double(r) / 255, green: Double(g) / 255, blue: Double(b) / 255)
    }

    func toHex() -> String? {
        let uic = UIColor(self)
        guard let components = uic.cgColor.components, components.count >= 3 else {
            return nil
        }
        let r = Float(components[0])
        let g = Float(components[1])
        let b = Float(components[2])
        var a = Float(1.0)

        if components.count >= 4 {
            a = Float(components[3])
        }

        if a != Float(1.0) {
            return String(format: "#%02lX%02lX%02lX%02lX", lroundf(r * 255), lroundf(g * 255), lroundf(b * 255), lroundf(a * 255))
        } else {
            return String(format: "#%02lX%02lX%02lX", lroundf(r * 255), lroundf(g * 255), lroundf(b * 255))
        }
    }

    func luminance() -> Double {
        let components = UIColor(self).cgColor.components
        let r = components?[0] ?? 0
        let g = components?[1] ?? 0
        let b = components?[2] ?? 0
        return 0.299 * Double(r) + 0.587 * Double(g) + 0.114 * Double(b)
    }

    static var PrimaryBackground: Color {
        return Color("PrimaryBackground")
    }

    static var SecondaryBackground: Color {
        return Color("SecondaryBackground")
    }

    static var DarkBackground: Color {
        return Color("DarkBackground")
    }

    static var PrimaryText: Color {
        return Color("PrimaryText")
    }

    static var AlertRed: Color {
        return Color("AlertRed")
    }

    static var IncomeGreen: Color {
        return Color("IncomeGreen")
    }

    static var BudgetBackground: Color {
        return Color("BudgetBackground")
    }

    static var SubtitleText: Color {
        return Color("SubtitleText")
    }

    static var Outline: Color {
        return Color("Outline")
    }

    static var LightIcon: Color {
        return Color("LightIcon")
    }

    static var DarkIcon: Color {
        return Color("DarkIcon")
    }

    static var GreyIcon: Color {
        return Color("GreyIcon")
    }

    static var BudgetRed: Color {
        return Color("BudgetRed")
    }

    static var Alert: Color {
        return Color("Alert")
    }

    static var TertiaryBackground: Color {
        return Color("TertiaryBackground")
    }

    static var SettingsBackground: Color {
        return Color("Settings")
    }

    static var EvenLighterText: Color {
        return Color("EvenLighterText")
    }
}

public extension View {
    @available(iOS 14.0, *)
    func colorPickerSheet(isPresented: Binding<Bool>, selection: Binding<Color>, supportsAlpha: Bool = true, title: String? = nil) -> some View {
        background(ColorPickerSheet(isPresented: isPresented, selection: selection, supportsAlpha: supportsAlpha, title: title))
    }
}

func blend(over color: Color, withAlpha alpha: CGFloat) -> Color {
    let uiColor = UIColor(color)
    let alphaClamped = min(max(alpha, 0), 1)

    guard let inputRGBComponents = uiColor.cgColor.components else {
        return color
    }

    let inputRed = inputRGBComponents[0]
    let inputGreen = inputRGBComponents[1]
    let inputBlue = inputRGBComponents[2]

    let whiteComponents: [CGFloat] = [1, 1, 1]
    let whiteRed = whiteComponents[0]
    let whiteGreen = whiteComponents[1]
    let whiteBlue = whiteComponents[2]

    // alpha blending
    let red = inputRed * alphaClamped + whiteRed * (1 - alphaClamped)
    let green = inputGreen * alphaClamped + whiteGreen * (1 - alphaClamped)
    let blue = inputBlue * alphaClamped + whiteBlue * (1 - alphaClamped)

    return Color(UIColor(red: red, green: green, blue: blue, alpha: 1))
}

@available(iOS 14.0, *)
private struct ColorPickerSheet: UIViewRepresentable {
    @Binding var isPresented: Bool
    @Binding var selection: Color
    var supportsAlpha: Bool
    var title: String?

    func makeCoordinator() -> Coordinator {
        Coordinator(selection: $selection, isPresented: $isPresented)
    }

    class Coordinator: NSObject, UIColorPickerViewControllerDelegate, UIAdaptivePresentationControllerDelegate {
        @Binding var selection: Color
        @Binding var isPresented: Bool
        var didPresent = false

        init(selection: Binding<Color>, isPresented: Binding<Bool>) {
            _selection = selection
            _isPresented = isPresented
        }

        func colorPickerViewControllerDidSelectColor(_ viewController: UIColorPickerViewController) {
            selection = Color(viewController.selectedColor)
        }

        func colorPickerViewControllerDidFinish(_: UIColorPickerViewController) {
            isPresented = false
            didPresent = false
        }

        func presentationControllerDidDismiss(_: UIPresentationController) {
            isPresented = false
            didPresent = false
            print("change3")
        }
    }

    func getTopViewController(from view: UIView) -> UIViewController? {
        guard var top = view.window?.rootViewController else {
            return nil
        }
        while let next = top.presentedViewController {
            top = next
        }
        return top
    }

    func makeUIView(context _: Context) -> UIView {
        let view = UIView()
        view.isHidden = true
        return view
    }

    func updateUIView(_ uiView: UIView, context: Context) {
        if isPresented && !context.coordinator.didPresent {
            let modal = UIColorPickerViewController()
            modal.selectedColor = UIColor(selection)
            modal.supportsAlpha = supportsAlpha
            modal.title = title
            modal.delegate = context.coordinator
            modal.presentationController?.delegate = context.coordinator

            let top = getTopViewController(from: uiView)
            top?.present(modal, animated: true)
            context.coordinator.didPresent = true
        }
    }
}

```

### Core Architecture Module: `app/dime/Utilities/DynamicType.swift`
```
//
//  DynamicType.swift
//  dime
//
//  Created by Rafael Soh on 24/10/23.
//

import SwiftUI

extension EnvironmentValues {
    var dynamicTypeMultiplier: CGFloat {
        switch self.dynamicTypeSize {
        case .xSmall:
            0.9
        case .small:
            0.93
        case .medium:
            0.96
        case .large:
            1.0
        case .xLarge:
            1.05
        case .xxLarge:
            1.1
        case .xxxLarge:
            1.15
        default:
            1.0
        }
    }
}

```

### Core Architecture Module: `app/dime/Utilities/EmailExtensions.swift`
```
//
//  EmailExtensions.swift
//  Bonsai
//
//  Created by Rafael Soh on 8/7/22.
//

import Foundation
import UIKit

extension UIDevice {
    struct DeviceModel: Decodable {
        let identifier: String
        let model: String
        static var all: [DeviceModel] {
            Bundle.main.decode([DeviceModel].self, from: "DeviceModels.json")
        }
    }

    var modelName: String {
        #if targetEnvironment(simulator)
            let identifier = ProcessInfo().environment["SIMULATOR_MODEL_IDENTIFIER"]!
        #else
            var systemInfo = utsname()
            uname(&systemInfo)
            let machineMirror = Mirror(reflecting: systemInfo.machine)
            let identifier = machineMirror.children.reduce("") { identifier, element in
                guard let value = element.value as? Int8, value != 0 else { return identifier }
                return identifier + String(UnicodeScalar(UInt8(value)))
            }
        #endif
        return DeviceModel.all.first { $0.identifier == identifier }?.model ?? identifier
    }
}

extension Bundle {
    var displayName: String {
        object(forInfoDictionaryKey: "CFBundleName") as? String ?? "Could not determine the application name"
    }

    var appBuild: String {
        object(forInfoDictionaryKey: "CFBundleVersion") as? String ?? "Could not determine the application build number"
    }

    var appVersion: String {
        object(forInfoDictionaryKey: "CFBundleShortVersionString") as? String ?? "Could not determine the application version"
    }

    func decode<T: Decodable>(_: T.Type,
                              from file: String,
                              dateDecodingStategy: JSONDecoder.DateDecodingStrategy = .deferredToDate,
                              keyDecodingStrategy: JSONDecoder.KeyDecodingStrategy = .useDefaultKeys) -> T {
        guard let url = url(forResource: file, withExtension: nil) else {
            fatalError("Error: Failed to locate \(file) in bundle.")
        }
        guard let data = try? Data(contentsOf: url) else {
            fatalError("Error: Failed to load \(file) from bundle.")
        }
        let decoder = JSONDecoder()
        decoder.dateDecodingStrategy = dateDecodingStategy
        decoder.keyDecodingStrategy = keyDecodingStrategy
        guard let loaded = try? decoder.decode(T.self, from: data) else {
            fatalError("Error: Failed to decode \(file) from bundle.")
        }
        return loaded
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #72** (2025-03-29): **bug: Cannot delete 0 or decimal at last digit**
  *Symptoms*: ### Prerequisites  - [x] I have searched for [existing issues](https://github.com/rarfell/dimeApp/issues) that already report this problem, without success.  ### Dime Version  https://github.com/user-attachments/assets/86f1d199-2437-4dca-b156-5ed33febca0c  ### Current Behavior  Unable to delete 0 or decimal if it's the last digit  ### Expected Behavior  Should be able to be deleted if I want to change it to something else  ### Steps to Reproduce  1. Create new expense 2. Add decimal or 0 3. Try to delete  ### Additional Information  _No response_
  **Post-Mortem & Fix Analysis**:
  > Hi @jeffrey-zang resolved this issue and added a PR.  Thanks
  > Very cool, thanks!

- **Issue #63** (2025-03-16): **Fix build and update introspect**
  *Symptoms*: Updated introspect and removed TimmysApp's dead libraries. Should allow the app to build for the time being, do note that I haven't been able to test this on my iPhone as I lack a developer account with the required entitlements, it works perfectly on the simulator however.  If there's interest perhaps the entitlement features (iCloud sync and notifications) could be gated to allow for free dev and  and CI builds, with a scheduled job to have a better view on the current build status in regards to dependencies over time. 
  **Post-Mortem & Fix Analysis**:
  > Is this PR still open for some reason ? The build issue still exist without Stools 
  > @shasvat23 It doesn't build for you with this PR? I made a currency conversion PoC a few months back using this PR as a base but I haven't tried building dime since.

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

### Incident Patch 1: `da7d8b8e` (2026-12-04)
**Commit Message**: Fix the list range crash, two main-thread hangs and CloudKit event noise (#285)

- Log, budget, insights and account lists: group days from a plain fetch
  instead of SectionedFetchRequest. Its sections fell out of step with its
  objects during CloudKit merges and threw NSRangeException from
  subarrayWithRange (DIME-IOS-2B). This removes the last SectionedFetchResults
  read in a lazy stack off the main actor (DIME-IOS-8).
- Account picker: work out balances on a background context instead of
  fetching and grouping every transaction on each redraw (DIME-IOS-3A,
  13 s hang).
- Apple Intelligence availability: check off the main thread at launch and
  on each return to the app, and cache the answer; Settings, Feature Lab and
  the intro sheet asked on the main thread (DIME-IOS-36, DIME-IOS-3G).
- CloudKit: a failure made only of a full iCloud (CKError 25) or a busy or
  rate-limited server stays a breadcrumb rather than a "CloudKit sync failed"
  event (DIME-IOS-2Z, -15, -3K, -3P). A full iCloud is still reported as
  "iCloud uploads stalled".


Claude-Session: https://claude.ai/code/session_01LmsC7Q9fRT3nfjM6UcBMBw

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `SENTRY.md` (modified, +1/-1)
```diff
@@ -47,7 +47,7 @@ These are the captured messages, in addition to ordinary crashes:
 | After iCloud is current, the store plus what the person deleted since the newest backup is under half that backup (and at least 10 were in the backup) | Transaction count is far below the newest backup |
 | A CloudKit import or setup ends with that same kind of drop, and it was not a bulk delete in the same moment. The event names the two history authors that deleted the most transactions since the event began, as `deleter1`/`deleter2` with `deleter1Count`/`deleter2Count`. (Until 3.1.3 these were `author1` and `author1Deletes`, which Sentry's scrubber replaced with `[Filtered]` because the key contains "auth".) | CloudKit sync reduced the transaction count |
 | CloudKit setup fails and leaves the store out of the coordinator; the app opens it again without iCloud for the rest of the launch | Store reopened without iCloud after CloudKit setup removed it |
-| Store load, the pre-migration snapshot, a context save, a backup, a restore, or a CloudKit event fails, other than for the network or with 134400 or 134419 | The caught error, domain and code only. Partial CloudKit failures add their per-record codes as `partialCodes`. |
+| Store load, the pre-migration snapshot, a context save, a backup, a restore, or a CloudKit event fails, other than for the network, with 134400 or 134419, or only because iCloud is full or busy (CKError 25, 6, 7 or 23, alone or inside a partial failure; a full iCloud is reported as "iCloud uploads stalled") | The caught error, domain and code only. Partial CloudKit failures add their per-record codes as `partialCodes`. |
 | The store failed to open, then opened on the second attempt a second later | Persistent store loaded on the second attempt |
 | A fetch, count, or history read fails, and the screen or widget would have shown nothing | Reading data failed in `<Type.function>` (see below) |
 | Changes made on this device haven't reached iCloud: iCloud is full, exports have failed for a day for a reason other than the network, or nothing has been exported for three days | iCloud uploads stalled (`reason` is `quota`, `failing` or `silent`; see "Uploads that don't reach iCloud") |
```

**File**: `app/dime/Data/AutoCategorizer.swift` (modified, +63/-0)
```diff
@@ -79,7 +79,70 @@ final class AutoCategorizer: ObservableObject {
 
     // MARK: Availability
 
+    /// Posted on the main thread when a background check finds `availability` has changed.
+    static let availabilityDidChange = Notification.Name("AutoCategorizer.availabilityDidChange")
+
+    private static let availabilityLock = NSLock()
+    private static var cachedAvailability: AutoCategoryAvailability?
+    private static var availabilityObserver: NSObjectProtocol?
+
+    /// The last known availability. Asking the model can block for seconds while the system answers, and the
+    /// Settings, Feature Lab and intro screens asked it on the main thread as they were built (DIME-IOS-36,
+    /// DIME-IOS-3G). Only the first read in a launch, before `startCheckingAvailability()` has answered, asks
+    /// directly; later reads use the cached answer, which is checked again in the background on every return
+    /// to the app.
     static var availability: AutoCategoryAvailability {
+        availabilityLock.lock()
+        let cached = cachedAvailability
+        availabilityLock.unlock()
+
+        if let cached {
+            return cached
+        }
+
+        let checked = checkAvailability()
+        storeAvailability(checked)
+        return checked
+    }
+
+    /// Checks availability off the main thread now and whenever the app becomes active. Call once at launch.
+    static func startCheckingAvailability() {
+        refreshAvailabilityInBackground()
+
+        guard availabilityObserver == nil else { return }
+        availabilityObserver = NotificationCenter.default.addObserver(
+            forName: UIApplication.didBecomeActiveNotification,
+            object: nil,
+            queue: .main
+        ) { _ in
+            refreshAvailabilityInBackground()
+        }
+    }
+
+    private static func refreshAvailabilityInBackground() {
+        DispatchQueue.global(qos: .utility).async {
+            let checked = checkAvailability()
+
+            if storeAvailability(checked) {
+                DispatchQueue.main.async {
+                    NotificationCenter.default.post(name: availabilityDidChange, object: nil)
+                }
+            }
+        }
+    }
+
+    /// Returns whether the value changed.
+    @discardableResult
+    private static func storeAvailability(_ value: AutoCategoryAvailability) -> Bool {
+        availabilityLock.lock()
+        defer { availabilityLock.unlock() }
+
+        let changed = cachedAvailability != nil && cachedAvailability != value
+        cachedAvailability = value
+        return changed
+    }
+
+    private static func checkAvailability() -> AutoCategoryAvailability {
 
         #if canImport(FoundationModels)
         if #available(iOS 26.0, *) {
```

**File**: `app/dime/Data/DataController.swift` (modified, +38/-1)
```diff
@@ -488,6 +488,19 @@ final class CloudSyncStatus: ObservableObject {
         cloudKitErrorCodes(in: error).contains { $0 == .networkUnavailable || $0 == .networkFailure }
     }
 
+    /// CloudKit codes that are not Dime's to fix: a full iCloud, which "iCloud uploads stalled" already reports
+    /// with `reason` quota, and a busy or rate-limited server, which CloudKit retries by itself.
+    private static let waitingCloudKitErrorCodes: Set<CKError.Code> = [
+        .quotaExceeded, .serviceUnavailable, .requestRateLimited, .zoneBusy, .networkUnavailable, .networkFailure
+    ]
+
+    /// Every CloudKit code in the error, partial failures included, is one of `waitingCloudKitErrorCodes`.
+    /// A partial failure (CKError 2) with no per-record codes says nothing, so it doesn't count.
+    static func isWaitingOnICloud(_ error: Error) -> Bool {
+        let codes = cloudKitErrorCodes(in: error).filter { $0 != .partialFailure }
+        return !codes.isEmpty && codes.allSatisfy(waitingCloudKitErrorCodes.contains)
+    }
+
     // NSPersistentCloudKitContainer wraps CloudKit errors in its own errors and in per-record partial failures.
     private static func cloudKitErrorCodes(in error: Error) -> [CKError.Code] {
         var codes: [CKError.Code] = []
@@ -1501,6 +1514,10 @@ class DataController: ObservableObject {
             let nsError = error as NSError
             let networkError = CloudSyncStatus.isNetworkError(error)
             let expected = nsError.domain == NSCocoaErrorDomain && Self.expectedCloudKitErrorCodes.contains(nsError.code)
+            // A full iCloud (CKError 25 in a partial failure) and a busy server (CKError 6) made up most
+            // "CloudKit sync failed" events (DIME-IOS-2Z, DIME-IOS-15, DIME-IOS-3K, DIME-IOS-3P). They stay
+            // breadcrumbs; a full iCloud is still reported by the upload backlog.
+            let waitingOnICloud = CloudSyncStatus.isWaitingOnICloud(error)
             logger.error("CloudKit event failed: \(nsError.domain, privacy: .public) \(nsError.code, privacy: .public)")
             numbers["code"] = nsError.code
 
@@ -1511,11 +1528,14 @@ class DataController: ObservableObject {
                 tokens["partialCodes"] = partialCodes
             }
 
-            let flags = ["network": networkError, "succeeded": false, "expected": expected, "storeLoaded": isStoreLoaded]
+            let flags = ["network": networkError, "succeeded": false, "expected": expected, "waiting": waitingOnICloud, "storeLoaded": isStoreLoaded]
             DataIntegrityLog.breadcrumb("CloudKit event failed", numbers: numbers, flags: flags, tokens: tokens)
 
             if !networkError, !expected {
                 lastSyncFailure = Date()
+            }
+
+            if !networkError, !expected, !waitingOnICloud {
                 DataIntegrityLog.captureOnce(
                     key: "ck.sync-failed",
                     message: "CloudKit sync failed",
@@ -3299,6 +3319,23 @@ class DataController: ObservableObject {
         return summary
     }
 
+    /// Every account's balance up to now, keyed like `AccountBalancesSummary.balances`, worked out on a
+    /// background context. The account picker shows these beside each account.
+    func loadAccountBalances() async -> [String: MoneyTotal] {
+        await withCheckedContinuation { continuation in
+            container.performBackgroundTask { context in
+                let converter = self.currencyConverter
+                let everything: NSFetchRequest<Transaction> = Transaction.fetchRequest()
+                everything.predicate = NSPredicate(format: "%K <= %@", #keyPath(Transaction.date), Date.now as NSDate)
+                everything.relationshipKeyPathsForPrefetching = ["account"]
+                let transactions = self.results(for: everything, in: context)
+
+                let byAccount = Dictionary(grouping: transactions) { AccountBalancesSummary.key(for: $0) }
+                continuation.resume(returning: byAccount.mapValues { $0.total(using: converter, signed: true) })
+            }
+        }
+    }
+
     /// `accountBalancesSummary` worked out on a background context, like `loadLogInsightsSummary`.
     func loadAccountBalancesSummary(type: Int) async -> AccountBalancesSummary {
         await withCheckedContinuation { continuation in
```

**File**: `app/dime/Views/AccountsView.swift` (modified, +16/-12)
```diff
@@ -1171,7 +1171,8 @@ struct AccountPickerSheet: View {
 
     /// Every account that hasn't been put away: everyday ones, then goals and debts under their own headings.
     @FetchRequest(sortDescriptors: [SortDescriptor(\.order), SortDescriptor(\.dateCreated)], predicate: Account.openPredicate) private var accounts: FetchedResults<Account>
-    @FetchRequest private var balanceTransactions: FetchedResults<Transaction>
+    /// Each account's balance, worked out off the main thread. Nil until the first load.
+    @State private var loadedBalances: [String: MoneyTotal]?
     @AppStorage(MainAccount.nameKey, store: UserDefaults(suiteName: "group.com.rafaelsoh.dime")) private var mainName = ""
     @AppStorage(MainAccount.symbolKey, store: UserDefaults(suiteName: "group.com.rafaelsoh.dime")) private var mainSymbol = ""
     @AppStorage("showCents", store: CurrencyConverter.appGroupDefaults) private var showCents = true
@@ -1184,12 +1185,6 @@ struct AccountPickerSheet: View {
         _selection = selection
         self.allowsAll = allowsAll
         self.showsBalances = showsBalances
-        _balanceTransactions = FetchRequest(
-            sortDescriptors: [SortDescriptor(\.date)],
-            predicate: showsBalances
-                ? NSPredicate(format: "%K <= %@", #keyPath(Transaction.date), Date.now as NSDate)
-                : NSPredicate(value: false)
-        )
     }
 
     var choices: [AccountChoice] {
@@ -1211,14 +1206,22 @@ struct AccountPickerSheet: View {
 
     var body: some View {
         if #available(iOS 16.0, *) {
-            content
+            loadingContent
                 .presentationDetents(detents)
                 .presentationDragIndicator(.hidden)
         } else {
-            content
+            loadingContent
         }
     }
 
+    private var loadingContent: some View {
+        content
+            .task {
+                guard showsBalances else { return }
+                loadedBalances = await dataController.loadAccountBalances()
+            }
+    }
+
     @available(iOS 16.0, *)
     private var detents: Set<PresentationDetent> {
         // Header, rows and margins.
@@ -1320,13 +1323,14 @@ struct AccountPickerSheet: View {
             .accessibilityAddTraits(.isHeader)
     }
 
+    /// Fetching and grouping every transaction here, on each redraw of the sheet, held the main thread for over
+    /// 13 seconds with a large book (DIME-IOS-3A). The totals now come from a background context.
     private var balancesByAccount: [AccountChoice: String] {
-        guard showsBalances else { return [:] }
+        guard showsBalances, let loadedBalances else { return [:] }
 
         let converter = dataController.currencyConverter
-        let transactionsByAccount = Dictionary(grouping: balanceTransactions) { AccountChoice($0.account) }
         return Dictionary(uniqueKeysWithValues: choices.map { choice in
-            let total = (transactionsByAccount[choice] ?? []).total(using: converter, signed: true)
+            let total = loadedBalances[choice.key] ?? MoneyTotal()
             let amount = MoneyFormatter.string(total.value, currencyCode: converter.mainCurrency, showCents: showCents)
             return (choice, total.report.marking(amount))
         })
```

**File**: `app/dime/Views/AutoCategoriseIntroSheet.swift` (modified, +1/-1)
```diff
@@ -92,7 +92,7 @@ struct AutoCategoriseIntroSheet: View {
         .sideBarSheet {
             SideBarCloseItem { dismiss() }
         }
-        .onReceive(NotificationCenter.default.publisher(for: UIApplication.didBecomeActiveNotification)) { _ in
+        .onReceive(NotificationCenter.default.publisher(for: AutoCategorizer.availabilityDidChange)) { _ in
             availability = AutoCategorizer.availability
         }
     }
```

**File**: `app/dime/Views/BudgetView.swift` (modified, +2/-2)
```diff
@@ -702,7 +702,7 @@ struct BudgetDetailContent: View {
 
     @FetchRequest private var periodTransactions: FetchedResults<Transaction>
     @FetchRequest private var rolloverTransactions: FetchedResults<Transaction>
-    @SectionedFetchRequest<Date?, Transaction> private var list: SectionedFetchResults<Date?, Transaction>
+    @FetchRequest<Transaction> private var list: FetchedResults<Transaction>
 
     let rollover: BudgetRollover?
 
@@ -713,7 +713,7 @@ struct BudgetDetailContent: View {
         let accounts = route.accountPredicate
         _rolloverTransactions = FetchRequest(sortDescriptors: [], predicate: BudgetRollover.spendingPredicate(rollover, before: period.start, category: route.category, accounts: accounts))
         _periodTransactions = FetchRequest(sortDescriptors: [SortDescriptor(\.date)], predicate: budgetPredicate(from: period.start, to: period.end, category: route.category, accounts: accounts))
-        _list = SectionedFetchRequest(sectionIdentifier: \.day, sortDescriptors: [
+        _list = FetchRequest(sortDescriptors: [
             SortDescriptor(\.day, order: .reverse),
             SortDescriptor(\.date, order: .reverse)
         ], predicate: budgetPredicate(from: period.start, to: period.end, category: route.category, accounts: accounts))
```

**File**: `app/dime/Views/InsightsView.swift` (modified, +2/-2)
```diff
@@ -2719,7 +2719,7 @@ struct InsightsCashFlowDetail: View {
 // MARK: - Shared
 
 struct FilteredInsightsView: View {
-    @SectionedFetchRequest<Date?, Transaction> private var transactions: SectionedFetchResults<Date?, Transaction>
+    @FetchRequest<Transaction> private var transactions: FetchedResults<Transaction>
     let type: Int
 
     var body: some View {
@@ -2778,7 +2778,7 @@ struct FilteredInsightsView: View {
             andPredicate = NSCompoundPredicate(type: .and, subpredicates: [startPredicate, endPredicate])
         }
 
-        _transactions = SectionedFetchRequest<Date?, Transaction>(sectionIdentifier: \.day, sortDescriptors: [
+        _transactions = FetchRequest<Transaction>(sortDescriptors: [
             SortDescriptor(\.day, order: .reverse),
             SortDescriptor(\.date, order: .reverse)
         ], predicate: andPredicate)
```

**File**: `app/dime/Views/LogView.swift` (modified, +46/-16)
```diff
@@ -931,7 +931,7 @@ struct FilteredSearchView: View {
         }
     }
 
-    @SectionedFetchRequest<Date?, Transaction> private var transactions: SectionedFetchResults<Date?, Transaction>
+    @FetchRequest<Transaction> private var transactions: FetchedResults<Transaction>
 
     var searchQuery: String
 
@@ -945,7 +945,7 @@ struct FilteredSearchView: View {
     }
 
     init(query: Query) {
-        _transactions = SectionedFetchRequest<Date?, Transaction>(sectionIdentifier: \.day, sortDescriptors: [
+        _transactions = FetchRequest<Transaction>(sortDescriptors: [
             SortDescriptor(\.day, order: .reverse),
             SortDescriptor(\.date, order: .reverse)
         ], predicate: query.predicate)
@@ -1118,11 +1118,11 @@ struct TransactionsList: View {
 
     @ObservedObject var dataController = DataController.shared
 
-    @SectionedFetchRequest<Date?, Transaction>(sectionIdentifier: \.day, sortDescriptors: [
+    @FetchRequest<Transaction>(sortDescriptors: [
         SortDescriptor(\.day, order: .reverse),
         SortDescriptor(\.date, order: .reverse),
         SortDescriptor(\.note)
-    ], predicate: NSPredicate(format: "%K <= %@", #keyPath(Transaction.date), Date.now as CVarArg)) private var transactions: SectionedFetchResults<Date?, Transaction>
+    ], predicate: NSPredicate(format: "%K <= %@", #keyPath(Transaction.date), Date.now as CVarArg)) private var transactions: FetchedResults<Transaction>
 
     var body: some View {
         VStack {
@@ -1156,7 +1156,7 @@ struct TransactionsList: View {
 }
 
 struct ListView: View {
-    @SectionedFetchRequest<Date?, Transaction> var transactions: SectionedFetchResults<Date?, Transaction>
+    @FetchRequest<Transaction> var transactions: FetchedResults<Transaction>
     /// An account's own list counts its transfers in each day's total: money did leave or reach it.
     /// Everywhere else a transfer is neither spending nor income.
     var countsTransfers = false
@@ -1176,16 +1176,46 @@ struct ListView: View {
 
 
     /// One day of the list as a plain value. SwiftUI's display-link thread lays out lazy stacks, and reading
-    /// SectionedFetchResults there trips its main-actor check (DIME-IOS-7/8/D), so the ForEach is given an
+    /// fetch results there trips their main-actor check (DIME-IOS-7/8/D), so the ForEach is given an
     /// array built here on the main thread instead.
     private struct DaySection: Identifiable {
         let id: Date?
         let transactions: [Transaction]
     }
 
+    /// The transactions split into days. Every list sorts by `day` first, so a day's transactions are next to
+    /// each other.
+    ///
+    /// This used to be a SectionedFetchRequest. Its sections could fall out of step with its objects while
+    /// CloudKit merged changes, and reading them then threw an NSRangeException from
+    /// `-[NSArray subarrayWithRange:]` (DIME-IOS-2B). Grouping here can't run past the end of the array.
+    private static func days(of transactions: FetchedResults<Transaction>) -> [DaySection] {
+        var days: [DaySection] = []
+        var current: [Transaction] = []
+        var currentDay: Date?
+
+        for transaction in transactions {
+            let day = transaction.day
+
+            if !current.isEmpty, day != currentDay {
+                days.append(DaySection(id: currentDay, transactions: current))
+                current = []
+            }
+
+            currentDay = day
+            current.append(transaction)
+        }
+
+        if !current.isEmpty {
+            days.append(DaySection(id: currentDay, transactions: current))
+        }
+
+        return days
+    }
+
     var body: some View {
         // Collects object references only; the dedupe and totals stay per visible day.
-        let days = transactions.map { DaySection(id: $0.id, transactions: Array($0)) }
+        let days = Self.days(of: transactions)
         let scans = showsReceiptScans ? receiptScanner.jobs : []
         let todayID = days.first.flatMap { day in day.id.flatMap { Calendar.current.isDateInToday($0) ? day.id : nil } }
 
@@ -1945,7 +1975,7 @@ struct BackgroundBlurView: UIViewRepresentable {
 }
 
 struct FilteredRecurringView: View {
-    @SectionedFetchRequest<Date?, Transaction> private var transactions: SectionedFetchResults<Date?, Transaction>
+    @FetchRequest<Transaction> private var transactions: FetchedResults<Transaction>
 
     var body: some View {
         if transactions.isEmpty {
@@ -1963,7 +1993,7 @@ struct FilteredRecurringView: View {
         // Recurring transfers too; the list shows each once.
         let andPredicate = NSCompoundPredicate(type: .and, subpredicates: [recurringPredicate, datePredicate])
 
-        _transactions = SectionedFetchRequest<Date?, Transaction>(sectionIdentifier: \.day, sortDescriptors: [
+        _transactions = FetchRequest<Transaction>(sortDescriptors: [
             SortDescriptor(\.day, order: .reverse),
             SortDescriptor(\.date, orde
```

---

### Incident Patch 2: `481ec22c` (2026-12-05)
**Commit Message**: Fix the unresponsive search button, unscrollable long menus and failing pre-migration copy reads (#305)

- Log: the magnifying glass is now the search button itself, rather than a
  clear button laid over the glass capsule. A person on iOS 26.3 found
  tapping it did nothing, leaving pull-down as the only way into search.
- Popover menus (Insights accounts, Log filters and others): past half the
  screen's height the rows scroll. With 29 accounts the Insights menu ran off
  the screen and its lower rows couldn't be reached.
- Pre-migration copies (DIME-IOS-2J, ~1,900 events on 3.1.3): read the
  copy's model from the scratch copy instead of the kept file, and let the
  real read error through instead of reporting every failure as an unknown
  model. A copy that keeps failing is tried at most three times per build,
  not at every launch; nothing is read while the iPhone is locked; reports
  carry the copy's size and whether it has a write-ahead log.


Claude-Session: https://claude.ai/code/session_01LmsC7PemrNze2LRD7TQirY

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `app/dime/Data/Backups.swift` (modified, +66/-8)
```diff
@@ -517,13 +517,9 @@ extension BackupStore {
     /// Settings › Backups can bring back what it holds. People updating from 2.1.3 have no other copy: Dime only
     /// started writing backups in 3.0. Returns nil when the copy has no transactions. Not on the main thread.
     func writeBackup(fromSnapshotAt snapshotURL: URL, createdAt date: Date, mainCurrency: String?) throws -> BackupSummary? {
-        let models = StoreSnapshot.modelVersions()
-        guard let model = StoreSnapshot.sourceModel(forStoreAt: snapshotURL, among: models) else {
-            throw StoreSnapshot.SnapshotError.unknownSourceModel
-        }
-
         // Read from a scratch copy, so the kept copy is never opened for writing, and a write-ahead-log file
-        // doesn't need its shared-memory file to be opened.
+        // doesn't need its shared-memory file to be opened. That includes reading its model: the metadata used
+        // to be read from the kept copy itself, which failed with no error to show for it (DIME-IOS-2J).
         let fileManager = FileManager.default
         let scratch = fileManager.temporaryDirectory.appendingPathComponent("snapshot-\(UUID().uuidString).sqlite")
         let suffixes = ["", "-wal", "-shm"]
@@ -533,13 +529,23 @@ extension BackupStore {
             }
         }
 
+        guard fileManager.fileExists(atPath: snapshotURL.path) else {
+            throw StoreSnapshot.SnapshotError.missingFile
+        }
+
         for suffix in suffixes {
             let source = URL(fileURLWithPath: snapshotURL.path + suffix)
             if fileManager.fileExists(atPath: source.path) {
                 try fileManager.copyItem(at: source, to: URL(fileURLWithPath: scratch.path + suffix))
             }
         }
 
+        // Thrown as is, so a report says why the copy can't be read rather than only that no model matched.
+        let metadata = try NSPersistentStoreCoordinator.metadataForPersistentStore(ofType: NSSQLiteStoreType, at: scratch)
+        guard let model = StoreSnapshot.modelVersions().first(where: { $0.isConfiguration(withName: nil, compatibleWithStoreMetadata: metadata) }) else {
+            throw StoreSnapshot.SnapshotError.unknownSourceModel
+        }
+
         let coordinator = NSPersistentStoreCoordinator(managedObjectModel: model)
         let store = try coordinator.addPersistentStore(
             ofType: NSSQLiteStoreType,
@@ -683,6 +689,10 @@ final class BackupManager: ObservableObject {
     private static let importedSnapshotsKey = "backups.importedSnapshots"
     /// File names of the backups written from those copies.
     private static let copyBackupsKey = "backups.fromPreMigrationCopies"
+    /// Failed reads of a copy, by file name, as "<build>:<count>". A copy that keeps failing is left alone for the
+    /// rest of that build rather than read again at every launch; the next build tries it afresh.
+    private static let snapshotFailuresKey = "backups.snapshotImportFailures"
+    private static let snapshotAttemptsPerBuild = 3
 
     private let dataController: DataController
     private let store: BackupStore
@@ -880,8 +890,21 @@ final class BackupManager: ObservableObject {
             return
         }
 
+        #if os(iOS)
+        // Launched in the background while the iPhone is locked (a sync push, say), the copies can't be read.
+        // That isn't a failure, so wait for a launch that can.
+        guard UIApplication.shared.isProtectedDataAvailable else {
+            return
+        }
+        #endif
+
         let imported = Set(defaults?.stringArray(forKey: Self.importedSnapshotsKey) ?? [])
-        let pending = StoreSnapshot.list(in: StoreSnapshot.directory(forStoreAt: storeURL)).filter { !imported.contains($0.lastPathComponent) }
+        let build = Self.currentBuild
+        let failures = defaults?.dictionary(forKey: Self.snapshotFailuresKey) as? [String: String] ?? [:]
+        let pending = StoreSnapshot.list(in: StoreSnapshot.directory(forStoreAt: storeURL)).filter {
+            !imported.contains($0.lastPathComponent)
+                && Self.failedAttempts(failures[$0.lastPathComponent], build: build) < Self.snapshotAttemptsPerBuild
+        }
 
         guard !pending.isEmpty else {
             return
@@ -891,6 +914,7 @@ final class BackupManager: ObservableObject {
 
         DispatchQueue.global(qos: .utility).async { [store] in
             var done: [String] = []
+            var failed: [String] = []
             var written: [BackupSummary] = []
 
             for snapshot in pending {
@@ -901,17 +925,33 @@ final class BackupManager: ObservableObject {
                         }
                         done.append(snapshot.lastPathComponent)
                     } catch {
-                        // Tried again at the next launch; reported once per version.
+                        failed.append(snapshot.lastPathComponent)
+                        // Tried again at the next launch, a few times per build; reported once per ver
```

**File**: `app/dime/Data/StoreSnapshot.swift` (modified, +2/-0)
```diff
@@ -15,6 +15,8 @@ enum StoreSnapshot {
         /// Too little free space for a copy and the migration after it. Copying would only use up the
         /// space the migration needs, and a migration that runs out of space can't open the store at all.
         case notEnoughSpace
+        /// The copy's file is gone. Added last, so the codes reports already carry keep their meaning.
+        case missingFile
     }
 
     /// Room for a copy of the store and its write-ahead log, and as much again for the migration.
```

**File**: `app/dime/Utilities/ViewExtension.swift` (modified, +31/-2)
```diff
@@ -544,17 +544,46 @@ extension Popover.Attributes {
 struct GlassPopoverMenu<Content: View>: View {
     let content: Content
 
+    /// The rows' natural size, measured while they're laid out without a scroll view.
+    @State private var naturalSize: CGSize?
+
     init(@ViewBuilder content: () -> Content) {
         self.content = content()
     }
 
+    /// A long list (many accounts or categories) would run off the screen with no way to reach its lower rows,
+    /// so past this height the rows scroll. Half the screen leaves room wherever the menu is anchored.
+    static var maximumHeight: CGFloat {
+        UIScreen.main.bounds.height * 0.5
+    }
+
     var body: some View {
+        Group {
+            if let naturalSize, naturalSize.height > Self.maximumHeight {
+                ScrollView(.vertical, showsIndicators: true) {
+                    rows
+                }
+                .frame(width: naturalSize.width, height: Self.maximumHeight)
+            } else {
+                rows
+                    .background {
+                        GeometryReader { proxy in
+                            Color.clear
+                                .onAppear { naturalSize = proxy.size }
+                                .onChange(of: proxy.size) { naturalSize = $0 }
+                        }
+                    }
+            }
+        }
+        .glassPopoverBackground()
+    }
+
+    private var rows: some View {
         VStack(spacing: 0) {
             content
         }
         .padding(.vertical, 4)
-        .fixedSize(horizontal: true, vertical: false)
-        .glassPopoverBackground()
+        .fixedSize(horizontal: true, vertical: true)
     }
 }
 
```

**File**: `app/dime/Views/LogView.swift` (modified, +13/-15)
```diff
@@ -303,11 +303,18 @@ struct LogView: View {
 
     var searchCapsule: some View {
         HStack(spacing: 0) {
-            Image(systemName: "magnifyingglass")
-                .font(.app(.body, weight: .semibold))
-                .foregroundColor(Color.PrimaryText)
-                .frame(width: 44, height: 44)
-                .accessibilityHidden(true)
+            // The icon is the button itself. A clear button laid over the glass capsule went unanswered for
+            // at least one person on iOS 26.3, leaving pull-down as the only way into search.
+            Button(action: startSearch) {
+                Image(systemName: "magnifyingglass")
+                    .font(.app(.body, weight: .semibold))
+                    .foregroundColor(Color.PrimaryText)
+                    .frame(width: 44, height: 44)
+                    .contentShape(Rectangle())
+            }
+            .buttonStyle(.plain)
+            .accessibilityLabel("Search")
+            .accessibilityHidden(searchMode)
 
             ZStack(alignment: .leading) {
                 if searchQuery.isEmpty {
@@ -327,6 +334,7 @@ struct LogView: View {
                     .accessibilityLabel("Search")
             }
             .disabled(!searchMode)
+            .allowsHitTesting(searchMode)
             .opacity(searchFieldVisible ? 1 : 0)
 
             if searchMode && !searchQuery.isEmpty {
@@ -348,16 +356,6 @@ struct LogView: View {
         .frame(minWidth: 44, maxWidth: searchMode ? .infinity : 44, alignment: .leading)
         .clipShape(Capsule())
         .glassCapsule(interactive: false)
-        .overlay {
-            if !searchMode {
-                Button(action: startSearch) {
-                    Color.clear
-                        .contentShape(Capsule())
-                }
-                .buttonStyle(.plain)
-                .accessibilityLabel("Search")
-            }
-        }
         .pullToSearchScale(pullToSearch)
     }
 
```

**File**: `app/dimeTests/StoreMigrationTests.swift` (modified, +28/-0)
```diff
@@ -169,6 +169,34 @@ final class StoreMigrationTests: XCTestCase {
         XCTAssertTrue(backups.list().isEmpty)
     }
 
+    func testAMissingPreMigrationCopySaysSo() {
+        let backups = BackupStore(directory: directory.appendingPathComponent("MissingBackups", isDirectory: true))
+        let snapshot = directory.appendingPathComponent("Main-1700000000.sqlite")
+
+        XCTAssertThrowsError(try backups.writeBackup(fromSnapshotAt: snapshot, createdAt: .now, mainCurrency: nil)) { error in
+            guard case StoreSnapshot.SnapshotError.missingFile = error else {
+                return XCTFail("Expected missingFile, got \(error)")
+            }
+        }
+    }
+
+    func testAnUnreadablePreMigrationCopyReportsWhy() throws {
+        let backups = BackupStore(directory: directory.appendingPathComponent("UnreadableBackups", isDirectory: true))
+        let snapshot = directory.appendingPathComponent("Main-1700000001.sqlite")
+        try Data("not a database".utf8).write(to: snapshot)
+
+        XCTAssertThrowsError(try backups.writeBackup(fromSnapshotAt: snapshot, createdAt: .now, mainCurrency: nil)) { error in
+            XCTAssertFalse(error is StoreSnapshot.SnapshotError, "The read error should come through, not a model mismatch")
+        }
+    }
+
+    func testFailedCopyReadsCountOnlyForTheirBuild() {
+        XCTAssertEqual(BackupManager.failedAttempts(nil, build: "3.1.4+23"), 0)
+        XCTAssertEqual(BackupManager.failedAttempts("3.1.4+23:2", build: "3.1.4+23"), 2)
+        XCTAssertEqual(BackupManager.failedAttempts("3.1.3+32:3", build: "3.1.4+23"), 0)
+        XCTAssertEqual(BackupManager.failedAttempts("garbage", build: "3.1.4+23"), 0)
+    }
+
     // Models 2 onward have MainBudget; model 3 added a currency to transactions, model 4 one to templates,
     // and model 5 rollover to both budget entities.
     private var modelTwo: NSManagedObjectModel? {
```

---

### Incident Patch 3: `060d532a` (2026-12-05)
**Commit Message**: Bump 3.1.4 to build 25

**File**: `app/dime.xcodeproj/project.pbxproj` (modified, +8/-8)
```diff
@@ -2085,7 +2085,7 @@
 				ASSETCATALOG_COMPILER_APPICON_NAME = AppIcon;
 				CODE_SIGN_ENTITLEMENTS = BudgetIntent/BudgetIntent.entitlements;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 24;
+				CURRENT_PROJECT_VERSION = 25;
 				DEVELOPMENT_TEAM = 5UNNTHMF44;
 				GENERATE_INFOPLIST_FILE = YES;
 				INFOPLIST_FILE = BudgetIntent/Info.plist;
@@ -2118,7 +2118,7 @@
 				ASSETCATALOG_COMPILER_APPICON_NAME = AppIcon;
 				CODE_SIGN_ENTITLEMENTS = BudgetIntent/BudgetIntent.entitlements;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 24;
+				CURRENT_PROJECT_VERSION = 25;
 				DEBUG_INFORMATION_FORMAT = "dwarf-with-dsym";
 				DEVELOPMENT_TEAM = 5UNNTHMF44;
 				GENERATE_INFOPLIST_FILE = YES;
@@ -2151,7 +2151,7 @@
 			buildSettings = {
 				CODE_SIGN_ENTITLEMENTS = BudgetIntentUI/BudgetIntentUI.entitlements;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 24;
+				CURRENT_PROJECT_VERSION = 25;
 				DEVELOPMENT_TEAM = 5UNNTHMF44;
 				GENERATE_INFOPLIST_FILE = YES;
 				INFOPLIST_FILE = BudgetIntentUI/Info.plist;
@@ -2179,7 +2179,7 @@
 			buildSettings = {
 				CODE_SIGN_ENTITLEMENTS = BudgetIntentUI/BudgetIntentUI.entitlements;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 24;
+				CURRENT_PROJECT_VERSION = 25;
 				DEBUG_INFORMATION_FORMAT = "dwarf-with-dsym";
 				DEVELOPMENT_TEAM = 5UNNTHMF44;
 				GENERATE_INFOPLIST_FILE = YES;
@@ -2331,7 +2331,7 @@
 				ASSETCATALOG_COMPILER_INCLUDE_ALL_APPICON_ASSETS = YES;
 				CODE_SIGN_ENTITLEMENTS = dime/dime.entitlements;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 24;
+				CURRENT_PROJECT_VERSION = 25;
 				DEVELOPMENT_ASSET_PATHS = "\"dime/Preview Content\"";
 				DEVELOPMENT_TEAM = 5UNNTHMF44;
 				ENABLE_PREVIEWS = YES;
@@ -2379,7 +2379,7 @@
 				ASSETCATALOG_COMPILER_INCLUDE_ALL_APPICON_ASSETS = YES;
 				CODE_SIGN_ENTITLEMENTS = dime/dime.entitlements;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 24;
+				CURRENT_PROJECT_VERSION = 25;
 				DEBUG_INFORMATION_FORMAT = "dwarf-with-dsym";
 				DEVELOPMENT_ASSET_PATHS = "\"dime/Preview Content\"";
 				DEVELOPMENT_TEAM = 5UNNTHMF44;
@@ -2427,7 +2427,7 @@
 				CLANG_CXX_LANGUAGE_STANDARD = "gnu++20";
 				CODE_SIGN_ENTITLEMENTS = ExpenditureWidgetExtension.entitlements;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 24;
+				CURRENT_PROJECT_VERSION = 25;
 				DEVELOPMENT_TEAM = 5UNNTHMF44;
 				GENERATE_INFOPLIST_FILE = YES;
 				INFOPLIST_FILE = ExpenditureWidget/Info.plist;
@@ -2459,7 +2459,7 @@
 				CLANG_CXX_LANGUAGE_STANDARD = "gnu++20";
 				CODE_SIGN_ENTITLEMENTS = ExpenditureWidgetExtension.entitlements;
 				CODE_SIGN_STYLE = Automatic;
-				CURRENT_PROJECT_VERSION = 24;
+				CURRENT_PROJECT_VERSION = 25;
 				DEBUG_INFORMATION_FORMAT = "dwarf-with-dsym";
 				DEVELOPMENT_TEAM = 5UNNTHMF44;
 				GENERATE_INFOPLIST_FILE = YES;
```

#### Recent Merged Pull Requests:
- **PR #305** (2026-12-05): Fix the unresponsive search button, unscrollable long menus and failing pre-migration copy reads (@rafsoh)
- **PR #299** (2026-12-05): Show the unselected side of Insights' top card in grey (@rafsoh)
- **PR #298** (2026-12-05): Show the selected side of Insights' top card on a tile (@rafsoh)
- **PR #297** (2026-12-05): Move reached goals and paid-off debts under Done by themselves (@rafsoh)
- **PR #296** (2026-12-05): Swap Insights between spending and income (@rafsoh)
- **PR #295** (2026-12-05): Drop the Goals and Debts total cards and fold the tile words into their subtitles (@rafsoh)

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

## X. the list range crash, two main-thread hangs and CloudKit event noise

**RULE**:
When implementing operations in `SENTRY.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rafsoh/dimeApp. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `da7d8b8e`: the list range crash, two main-thread hangs and CloudKit event noise. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `SENTRY.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
| Store load, the pre-migration snapshot, a context save, a backup, a restore, or a CloudKit event fails, other than for the network, with 134400 or 134419, or only because iCloud is full or busy (CKError 25, 6, 7 or 23, alone or inside a partial failure; a full iCloud is reported as "iCloud uploads stalled") | The caught error, domain and code only. Partial CloudKit failures add their per-record codes as `partialCodes`. |
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
| Store load, the pre-migration snapshot, a context save, a backup, a restore, or a CloudKit event fails, other than for the network or with 134400 or 134419 | The caught error, domain and code only. Partial CloudKit failures add their per-record codes as `partialCodes`. |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `da7d8b8e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
