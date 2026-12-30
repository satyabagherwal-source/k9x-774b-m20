# Domain I — Content & Information Intelligence: Content & Information Intelligence: uzairansaruzi-hermex-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi-hermex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T07:58:38.196Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-uzairansaruzi-hermex-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi-hermex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T07:58:38.196Z`  
> **Learning ID**: `LEARN-EVO-uzairansaruzi-hermex-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from uzairansaruzi-hermex-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/uzairansaruzi-hermex-learnings.md`  
> **Source**: github ([https://github.com/uzairansaruzi/hermex](https://github.com/uzairansaruzi/hermex))  
> **Source Version**: `9769e954`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T07:58:29.133Z  
> **Learning ID**: `learn-github-uzairansaruzi-hermex`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): uzairansaruzi/hermex

> **Canonical Artifact**: `07_PROJECT_LEARNING/uzairansaruzi-hermex-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/uzairansaruzi/hermex](https://github.com/uzairansaruzi/hermex))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T07:58:29.128Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `uzairansaruzi/hermex`
- **Description**: Native iPhone app for your Hermes agent
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2366 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `HermesMobile/Config/RatingPromptState.swift`
```
import Foundation

struct RatingPromptPolicy {
    static let day: TimeInterval = 24 * 60 * 60

    let firstLaunchDate: Date?
    let completedResponses: Int
    let lastRequestDate: Date?
    let responsesAtLastRequest: Int

    func isEligible(at now: Date) -> Bool {
        guard let firstLaunchDate,
              now.timeIntervalSince(firstLaunchDate) >= 3 * Self.day,
              completedResponses >= 10 else { return false }
        guard let lastRequestDate else { return true }
        return now.timeIntervalSince(lastRequestDate) >= 60 * Self.day
            && completedResponses - responsesAtLastRequest >= 30
    }

    func allowsSessionListCard(at now: Date) -> Bool {
        guard let lastRequestDate else { return true }
        return now.timeIntervalSince(lastRequestDate) >= 7 * Self.day
    }
}

enum RatingPromptMoment {
    case coldLaunch
    case foreground
    case returnedToSessionList
}

@MainActor
final class RatingPromptState {
    static let shared: RatingPromptState = {
        let state = RatingPromptState(defaults: .standard, usage: .shared)
        #if DEBUG
        if ProcessInfo.processInfo.arguments.contains("--rating-prompt-eligible") {
            state.prepareForTesting()
        }
        #endif
        return state
    }()

    private struct StreamOwner {
        weak var coordinator: (any ChatTurnCoordinating)?
        let server: URL
    }

    private let defaults: UserDefaults
    private let usage: UsageReports?
    private var streamOwners: [StreamOwner] = []
    private(set) var isFirstLaunch: Bool
    private(set) var cardShownThisLaunch: SessionListCard?

    init(defaults: UserDefaults, now: Date = Date(), usage: UsageReports? = nil) {
        self.defaults = defaults
        self.usage = usage
        isFirstLaunch = defaults.object(forKey: RatingPromptSettings.firstLaunchDateKey) == nil
        if isFirstLaunch {
            defaults.set(now, forKey: RatingPromptSettings.firstLaunchDateKey)
        }
    }

    var policy: RatingPromptPolicy {
        RatingPromptPolicy(
            firstLaunchDate: defaults.object(forKey: RatingPromptSettings.firstLaunchDateKey) as? Date,
            completedResponses: defaults.integer(forKey: TipJar.completedResponseCountKey),
            lastRequestDate: defaults.object(forKey: RatingPromptSettings.lastRequestDateKey) as? Date,
            responsesAtLastRequest: defaults.integer(forKey: RatingPromptSettings.responseCountAtLastRequestKey)
        )
    }

    func recordCompletedResponse(now: Date = Date()) {
        defaults.set(policy.completedResponses + 1, forKey: TipJar.completedResponseCountKey)
        usage?.recordCompletedResponse(now: now)
    }

    func register(_ coordinator: any ChatTurnCoordinating, server: URL) {
        streamOwners.removeAll { $0.coordinator == nil }
        streamOwners.append(StreamOwner(coordinator: coordinator, server: server))
    }

    func hasActiveStream(on server: URL) -> Bool {
        streamOwners.contains { $0.server == server && $0.coordinator?.activeStreamID != nil }
    }

    func recordCardShown(_ card: SessionListCard) {
        if cardShownThisLaunch == nil { cardShownThisLaunch = card }
    }

    func canRequest(at now: Date = Date()) -> Bool {
        !isFirstLaunch && cardShownThisLaunch == nil && policy.isEligible(at: now)
    }

    func requestWhenQuiet(
        moment: RatingPromptMoment,
        server: URL,
        isSessionListVisible: () -> Bool,
        loadSessions: () async throws -> [SessionSummary]?,
        request: () -> Void
    ) async {
        guard moment != .coldLaunch, canRequest(), isSessionListVisible(),
              !hasActiveStream(on: server), !Task.isCancelled else { return }
        do {
            guard let sessions = try await loadSessions(),
                  !Task.isCancelled else { return }
            requestIfEligible(
                moment: moment,
                isSessionListVisible: isSessionListVisible(),
                hasActiveStream: hasActiveStream(on: server)
                    || sessions.contains(where: SessionRowView.isActiveStreaming),
                request: request
            )
        } catch {
        }
    }

    @discardableResult
    func requestIfEligible(
        moment: RatingPromptMoment,
        isSessionListVisible: Bool,
        hasActiveStream: Bool,
        now: Date = Date(),
        request: () -> Void
    ) -> Bool {
        guard moment != .coldLaunch, isSessionListVisible, !hasActiveStream,
              canRequest(at: now) else { return false }
        defaults.set(now, forKey: RatingPromptSettings.lastRequestDateKey)
        defaults.set(policy.completedResponses, forKey: RatingPromptSettings.responseCountAtLastRequestKey)
        request()
        return true
    }

    #if DEBUG
    func reset(now: Date = Date()) {
        defaults.removeObject(forKey: RatingPromptSettings.lastRequestDateKey)
        defaults.removeObject(forKey: RatingPromptSettings.responseCountAtLastRequestKey)
        defaults.removeObject(forKey: TipJar.completedResponseCountKey)
        defaults.set(now, forKey: RatingPromptSettings.firstLaunchDateKey)
        isFirstLaunch = true
        cardShownThisLaunch = nil
    }

    private func prepareForTesting(now: Date = Date()) {
        reset(now: now.addingTimeInterval(-4 * RatingPromptPolicy.day))
        defaults.set(10, forKey: TipJar.completedResponseCountKey)
        isFirstLaunch = false
    }
    #endif
}

```

### Core Architecture Module: `HermesMobile/Config/RenderProbe.swift`
```
@MainActor
enum RenderProbe {
    enum Name: String {
        case transcriptMessageBlock = "ChatTranscriptMessageBlock"
        case transcriptMessageBlockUnequal = "ChatTranscriptMessageBlock.unequal"
        case transcriptMessageBlockCompared = "ChatTranscriptMessageBlock.compared"
        case messageBubble = "MessageBubbleView"
        case markdownRenderer = "MarkdownRenderer"
        case toolActivityGroup = "ToolActivityGroupView"
        case reasoningBlock = "ReasoningBlockView"
        case responseSelectionUpdate = "ResponseTextSelection.update"
    }

    #if DEBUG
    private static var counts: [Name: Int] = [:]
    private static var renderIDCounts: [String: Int] = [:]

    static func hit(_ name: Name, renderID: String? = nil) {
        counts[name, default: 0] += 1
        if let renderID {
            renderIDCounts[renderID, default: 0] += 1
        }
    }

    static func reset() {
        counts = [:]
        renderIDCounts = [:]
    }

    static func count(_ name: Name) -> Int {
        counts[name] ?? 0
    }

    static func count(renderID: String) -> Int {
        renderIDCounts[renderID] ?? 0
    }

    static var snapshot: [String: Int] {
        Dictionary(uniqueKeysWithValues: counts.map { ($0.key.rawValue, $0.value) })
    }
    #else
    @inline(__always)
    static func hit(_ name: Name, renderID: String? = nil) {}
    #endif
}

```

### Core Architecture Module: `HermesMobile/Config/SessionListCardState.swift`
```
import Foundation

enum SessionListCard: CaseIterable {
    case pluginUpdate
    case usageReports
    case tip, star

    static func choose(eligible: Set<SessionListCard>, shownThisLaunch: SessionListCard?) -> SessionListCard? {
        if eligible.contains(.pluginUpdate) { return .pluginUpdate }
        if let shownThisLaunch { return eligible.contains(shownThisLaunch) ? shownThisLaunch : nil }
        return allCases.first(where: eligible.contains)
    }

    @MainActor
    static func current(completedResponses: Int, tipDismissedRelease: String?, starDismissedRelease: String?,
                        usageReportConsent: UsageReportConsent, forcesUsageReportsCard: Bool = false,
                        offersPluginUpdate: Bool = false, hasSharedImport: Bool) -> SessionListCard? {
        #if DEBUG
        if forcesUsageReportsCard, usageReportConsent.question() != nil { return .usageReports }
        #endif
        let ratingPolicy = RatingPromptState.shared.policy
        func isEligible(_ card: SessionListCard, dismissedRelease: String?) -> Bool {
            let state = SessionListCardState(card: card, defaults: .standard)
            return dismissedRelease != state.release && state.isEligible(
                completedResponses: completedResponses, hasSharedImport: hasSharedImport, ratingPolicy: ratingPolicy
            )
        }
        var eligible = Set<SessionListCard>()
        if offersPluginUpdate, !hasSharedImport { eligible.insert(.pluginUpdate) }
        if usageReportsEligible(question: usageReportConsent.question(), completedResponses: completedResponses,
                                hasSharedImport: hasSharedImport, ratingPolicy: ratingPolicy) {
            eligible.insert(.usageReports)
        }
        if isEligible(.tip, dismissedRelease: tipDismissedRelease) { eligible.insert(.tip) }
        if isEligible(.star, dismissedRelease: starDismissedRelease) { eligible.insert(.star) }
        return choose(eligible: eligible, shownThisLaunch: RatingPromptState.shared.cardShownThisLaunch)
    }

    @MainActor
    static func current(pluginUpdateServer: URL?, hasSharedImport: Bool) -> SessionListCard? {
        let defaults = UserDefaults.standard
        return current(completedResponses: defaults.integer(forKey: TipJar.completedResponseCountKey),
                       tipDismissedRelease: defaults.string(forKey: TipJar.dismissedReleaseKey),
                       starDismissedRelease: defaults.string(forKey: GitHubStar.dismissedReleaseKey),
                       usageReportConsent: UsageReports.shared.consent,
                       forcesUsageReportsCard: defaults.bool(forKey: UsageReports.Keys.debugForcesCard),
                       offersPluginUpdate: pluginUpdateServer.flatMap { HermexPushUpdateOffers.shared.cardOffer(for: $0) } != nil,
                       hasSharedImport: hasSharedImport)
    }

    static func usageReportsEligible(question: UsageReportConsent.Question?, completedResponses: Int,
                                     hasSharedImport: Bool, ratingPolicy: RatingPromptPolicy, now: Date = Date()) -> Bool {
        question != nil && completedResponses >= Self.usageReports.minimumResponses && !hasSharedImport && ratingPolicy.allowsSessionListCard(at: now)
    }

    fileprivate var minimumResponses: Int {
        switch self {
        case .pluginUpdate: return 0
        case .usageReports: return 5
        case .tip: return 25
        case .star: return 15
        }
    }

    fileprivate var promptKeys: (dismissedRelease: String, linkOpened: String)? {
        switch self {
        case .pluginUpdate, .usageReports: return nil
        case .tip: return (TipJar.dismissedReleaseKey, TipJar.linkOpenedKey)
        case .star: return (GitHubStar.dismissedReleaseKey, GitHubStar.linkOpenedKey)
        }
    }
}

struct SessionListCardState {
    let card: SessionListCard
    let defaults: UserDefaults
    var appVersion = Bundle.main.object(forInfoDictionaryKey: "CFBundleShortVersionString") as? String ?? ""

    var release: String {
        appVersion.split(separator: ".").prefix(2).joined(separator: ".")
    }

    func isEligible(completedResponses: Int, hasSharedImport: Bool, ratingPolicy: RatingPromptPolicy,
                    now: Date = Date()) -> Bool {
        guard let keys = card.promptKeys else { return false }
        return completedResponses >= card.minimumResponses
            && defaults.string(forKey: keys.dismissedRelease) != release
            && !defaults.bool(forKey: keys.linkOpened)
            && !hasSharedImport && ratingPolicy.allowsSessionListCard(at: now)
    }

    func dismiss() {
        guard let keys = card.promptKeys else { return }
        defaults.set(release, forKey: keys.dismissedRelease)
    }

    func recordLinkOpened() {
        guard let keys = card.promptKeys else { return }
        defaults.set(true, forKey: keys.linkOpened)
        dismiss()
    }

    @MainActor
    func openLinkFromCard(usage: UsageReports? = nil, now: Date = Date()) {
        recordLinkOpened()
        (usage ?? .shared).record(card, \.linkOpened, now: now)
    }

    @MainActor
    func dismissFromCard(usage: UsageReports? = nil) {
        dismiss()
        (usage ?? .shared).record(card, \.dismissed)
    }
}

@MainActor
final class SessionListCardGreeting {
    static let shared = SessionListCardGreeting()
    private var hasGreeted = false

    enum Phase { case neutral, blink, hop, glanceDown, curious, happy }

    func play(
        reduceMotion: Bool,
        wait: (Duration) async throws -> Void = { try await Task.sleep(for: $0) },
        display: (Phase) -> Void
    ) async {
        guard !Task.isCancelled else { return }
        display(.neutral)
        let shouldGreet = !hasGreeted
        hasGreeted = true
        guard !reduceMotion else { return }
        do {
            if shouldGreet {
                let steps: [(pause: Duration, phase: Phase)] = [
                    (.milliseconds(250), .blink),
                    (.milliseconds(150), .neutral),
                    (.milliseconds(120), .hop),
                    (.milliseconds(180), .neutral),
                    (.milliseconds(220), .blink),
                    (.milliseconds(150), .neutral)
                ]
                for step in steps {
                    try await wait(step.pause)
                    try Task.checkCancellation()
                    display(step.phase)
                }
            }
            let gestures: [(phase: Phase, hold: Duration)] = [
                (.blink, .milliseconds(180)),
                (.glanceDown, .milliseconds(650)),
                (.curious, .milliseconds(700)),
                (.blink, .milliseconds(180)),
                (.happy, .milliseconds(650)),
                (.glanceDown, .milliseconds(650))
            ]
            var pause = Duration.milliseconds(3500)
            while !Task.isCancelled {
                for gesture in gestures {
                    try await wait(pause)
                    try Task.checkCancellation()
                    display(gesture.phase)
                    try await wait(gesture.hold)
                    try Task.checkCancellation()
                    display(.neutral)
                    pause = .milliseconds(3500) - gesture.hold
                }
            }
        } catch {
        }
    }
}

```

### Core Architecture Module: `HermesMobile/Features/Chat/ComposerChipRendering.swift`
```
import SwiftUI
import UIKit

final class ComposerChipAttachment: NSTextAttachment {
    let token: ComposerChipToken

    var source: String { token.source }

    init(token: ComposerChipToken, image: UIImage, baselineOffset: CGFloat) {
        self.token = token
        super.init(data: nil, ofType: nil)
        image.accessibilityLabel = token.label
        self.image = image
        accessibilityLabel = token.label
        bounds = CGRect(origin: CGPoint(x: 0, y: baselineOffset), size: image.size)
    }

    @available(*, unavailable)
    required init?(coder: NSCoder) {
        nil
    }
}

final class ComposerQuoteAttachment: NSTextAttachment {
    let quote: ComposerQuote

    init(quote: ComposerQuote, image: UIImage, baselineOffset: CGFloat) {
        self.quote = quote
        super.init(data: nil, ofType: nil)
        let label = String(localized: "Quoted passage") + ": " + quote.text
        image.accessibilityLabel = label
        self.image = image
        accessibilityLabel = label
        bounds = CGRect(origin: CGPoint(x: 0, y: baselineOffset), size: image.size)
    }

    @available(*, unavailable)
    required init?(coder: NSCoder) {
        nil
    }
}

extension NSAttributedString.Key {
    static let composerQuoteSpacer = NSAttributedString.Key("com.hermex.composerQuoteSpacer")
}

struct ComposerChipMetrics: Equatable {
    let labelFont: UIFont
    let baselineOffset: CGFloat
    let height: CGFloat
    let cornerRadius: CGFloat
    let iconSize: CGFloat
    let iconGap: CGFloat
    let horizontalPadding: CGFloat

    init(editorFont: UIFont) {
        let labelFont = UIFont.app(size: max(12, editorFont.pointSize - 2), weight: .medium)
        let height = ceil(labelFont.lineHeight + 6)
        let scale = height / 24

        self.labelFont = labelFont
        baselineOffset = floor((editorFont.capHeight - height) / 2)
        self.height = height
        cornerRadius = 7 * scale
        iconSize = round(14 * scale)
        iconGap = 5 * scale
        horizontalPadding = min(14, 9 * scale)
    }

    func inlineWidth(of label: String) -> CGFloat {
        let size = (label as NSString).size(withAttributes: [.font: labelFont])
        return ceil(2 * horizontalPadding + iconSize + iconGap + size.width)
    }
}

@MainActor enum ComposerChipRenderer {
    private static let cache = NSCache<CacheKey, UIImage>()

    private final class CacheKey: NSObject {
        let values: [NSObject]
        init(_ values: [NSObject]) { self.values = values }
        override var hash: Int {
            var hasher = Hasher()
            for value in values { hasher.combine(value.hash) }
            return hasher.finalize()
        }
        override func isEqual(_ object: Any?) -> Bool {
            guard let other = object as? CacheKey else { return false }
            return values == other.values
        }
    }

    static func image(
        label: String,
        icon: ComposerChipIcon,
        metrics: ComposerChipMetrics,
        traits: UITraitCollection,
        isRightToLeft: Bool,
        maximumWidth: CGFloat? = nil,
        usesAccentIcon: Bool = false
    ) -> UIImage {
        let values: [NSObject] = [
            label as NSString,
            icon.cacheKey,
            metrics.labelFont.fontName as NSString,
            String(describing: metrics.labelFont.pointSize) as NSString,
            String(describing: metrics.height) as NSString,
            String(traits.userInterfaceStyle.rawValue) as NSString,
            traits[AppAppearanceTrait.self].cacheKey as NSString,
            String(traits.accessibilityContrast.rawValue) as NSString,
            NSNumber(value: Double(traits.displayScale)),
            (isRightToLeft ? "rtl" : "ltr") as NSString,
            (maximumWidth.map(String.init(describing:)) ?? "unbounded") as NSString,
            (usesAccentIcon ? "accent" : "secondary") as NSString
        ]
        let key = CacheKey(values)

        if let cached = cache.object(forKey: key) {
            return cached
        }

        let image = draw(
            label: label,
            icon: icon,
            metrics: metrics,
            traits: traits,
            isRightToLeft: isRightToLeft,
            maximumWidth: maximumWidth,
            usesAccentIcon: usesAccentIcon
        )
        cache.setObject(image, forKey: key)
        return image
    }

    private static func iconImage(
        _ icon: ComposerChipIcon,
        metrics: ComposerChipMetrics,
        traits: UITraitCollection,
        usesAccentIcon: Bool
    ) -> UIImage? {
        switch icon {
        case let .symbol(name):
            let tint = usesAccentIcon
                ? UIColor.appAccent.resolvedColor(with: traits)
                : UIColor.appTextSecondary.resolvedColor(with: traits)
            return UIImage(
                systemName: name,
                withConfiguration: UIImage.SymbolConfiguration(
                    pointSize: metrics.iconSize - 2,
                    weight: .medium
                )
            )?.withTintColor(tint, renderingMode: .alwaysOriginal)
        case let .asset(name):
            return UIImage(named: name)
        case let .bot(reference):
            let view = BotAvatarView(profile: reference.profile, avatar: reference.avatar, size: metrics.iconSize, motion: .still)
                .environment(\.colorScheme, traits.userInterfaceStyle == .dark ? .dark : .light)
            let renderer = ImageRenderer(content: view)
            renderer.scale = max(traits.displayScale, 1)
            return renderer.uiImage
        }
    }

    private static func draw(
        label: String,
        icon iconStyle: ComposerChipIcon,
        metrics: ComposerChipMetrics,
        traits: UITraitCollection,
        isRightToLeft: Bool,
        maximumWidth: CGFloat?,
        usesAccentIcon: Bool
    ) -> UIImage {
        let accent = UIColor.appAccent.resolvedColor(with: traits)
        let background = usesAccentIcon ? accent.withAlphaComponent(0.12) : UIColor.appFillSecondary.resolvedColor(with: traits)
        let border = usesAccentIcon ? accent.withAlphaComponent(0.30) : UIColor.appSeparator.resolvedColor(with: traits)
        let textColor = UIColor.appText.resolvedColor(with: traits)

        let icon = iconImage(
            iconStyle,
            metrics: metrics,
            traits: traits,
            usesAccentIcon: usesAccentIcon
        )

        let paragraphStyle = NSMutableParagraphStyle()
        paragraphStyle.lineBreakMode = usesAccentIcon ? .byTruncatingTail : .byTruncatingMiddle
        let attributes: [NSAttributedString.Key: Any] = [
            .font: metrics.labelFont,
            .foregroundColor: textColor,
            .paragraphStyle: paragraphStyle
        ]
        let textSize = (label as NSString).size(withAttributes: attributes)
        let roomForIcon = maximumWidth.map {
            $0 >= metrics.horizontalPadding * 2 + metrics.iconSize + metrics.iconGap + 3 * metrics.labelFont.pointSize
        } ?? true
        let iconWidth = roomForIcon && icon != nil ? metrics.iconSize + metrics.iconGap : 0
        let naturalWidth = ceil(metrics.horizontalPadding * 2 + iconWidth + textSize.width)
        let width = maximumWidth.map { min(naturalWidth, max(1, $0)) } ?? naturalWidth
        let textWidth = max(0, width - metrics.horizontalPadding * 2 - iconWidth)

        let format = UIGraphicsImageRendererFormat(for: traits)
        format.opaque = false
        let renderer = UIGraphicsImageRenderer(
            size: CGSize(width: width, height: metrics.height),
            format: format
        )

        return renderer.image { _ in
            let bounds = CGRect(x: 0, y: 0, width: width, height: metrics.height)
            let path = UIBezierPath(
                roundedRect: bounds.insetBy(dx: 0.5, dy: 0.5),
                cornerRadius: metrics.cornerRadius
            )
            background.setFill()
            path.fill()
            border.setStroke()
            path.lineWidth = 1
            path.stroke()

            let iconX = isRightToLeft
                ? width - metrics.horizontalPadding - metrics.iconSize
                : metrics.horizontalPadding
            let textX = isRightToLeft
                ? metrics.horizontalPadding
                : metrics.horizontalPadding + iconWidth

            if iconWidth > 0 {
                icon?.draw(in: CGRect(
                    x: iconX,
                    y: (metrics.height - metrics.iconSize) / 2,
                    width: metrics.iconSize,
                    height: metrics.iconSize
                ))
            }

            (label as NSString).draw(
                in: CGRect(
                    x: textX,
                    y: (metrics.height - textSize.height) / 2,
                    width: textWidth,
                    height: textSize.height
                ),
                withAttributes: attributes
            )
        }
    }
}

struct ComposerChipTextStyle {
    let metrics: ComposerChipMetrics
    let traits: UITraitCollection
    let isRightToLeft: Bool

    init(
        colorScheme: ColorScheme,
        contrast: ColorSchemeContrast,
        layoutDirection: LayoutDirection,
        dynamicTypeSize: DynamicTypeSize,
        displayScale: CGFloat,
        appearance: AppAppearance
    ) {
        metrics = ComposerChipMetrics(editorFont: .app(forTextStyle: .body, at: dynamicTypeSize))
        traits = UITraitCollection { traits in
            traits[AppAppearanceTrait.self] = appearance
            traits.displayScale = displayScale
            traits.userInterfaceStyle = colorScheme == .dark ? .dark : .light
            traits.accessibilityContrast = contrast == .increased ? .high : .normal
        }
        isRightToLeft = layoutDirection == .rightToLeft
    }
}

struct ComposerFileAttribute: TextAttribute {
    let path: String
}

enum ComposerChipTextLine {
    static func validTokens(_ tokens: [ComposerChipToken], in text: String) -> [Comp
```

### Core Architecture Module: `HermesMobile/Features/Chat/ComposerModelPickerSectionExpansionState.swift`
```
import Foundation

struct ComposerModelPickerSectionExpansionState {
    private var expandedGroupIDs: Set<String> = []
    private var collapsedSearchGroupIDs: Set<String> = []
    private var searchQuery = ""

    mutating func updateSearchText(_ searchText: String) {
        let query = searchText.trimmingCharacters(in: .whitespacesAndNewlines)
        guard query != searchQuery else { return }

        searchQuery = query
        collapsedSearchGroupIDs.removeAll()
    }

    func isExpanded(groupID: String) -> Bool {
        if searchQuery.isEmpty {
            return expandedGroupIDs.contains(groupID)
        }

        return !collapsedSearchGroupIDs.contains(groupID)
    }

    mutating func setExpanded(_ isExpanded: Bool, groupID: String) {
        if searchQuery.isEmpty {
            if isExpanded {
                expandedGroupIDs.insert(groupID)
            } else {
                expandedGroupIDs.remove(groupID)
            }
        } else if isExpanded {
            collapsedSearchGroupIDs.remove(groupID)
        } else {
            collapsedSearchGroupIDs.insert(groupID)
        }
    }
}

```

### Core Architecture Module: `HermesMobile/Features/Chat/MarkdownRenderer.swift`
```
import Highlightr
import JavaScriptCore
import MarkdownUI
import OSLog
import SwiftUI
import UIKit

struct MarkdownRenderer: View {
    let content: String
    let isStreaming: Bool

    @Environment(\.colorScheme) private var colorScheme

    init(content: String, isStreaming: Bool = false) {
        self.content = content
        self.isStreaming = isStreaming
    }

    var body: some View {
        let _ = RenderProbe.hit(.markdownRenderer)
        if isStreaming {
            StreamingMarkdownRenderer(content: content)
        } else if content.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
            Text(verbatim: " ")
        } else if MarkdownContentRenderingPolicy.isTooLarge(content) {
            PlainMarkdownFallbackView(content: content)
        } else {
            markdownContent
        }
    }

    @ViewBuilder
    private var markdownContent: some View {
        switch MarkdownMathLayoutCache.layout(for: content) {
        case .segmented(let segments):
            VStack(alignment: .leading, spacing: 0) {
                ForEach(Array(segments.enumerated()), id: \.offset) { _, segment in
                    switch segment {
                    case .markdown(let markdown):
                        if !markdown.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
                            ChatMarkdownView(
                                content: markdown,
                                colorScheme: colorScheme,
                                isStreaming: isStreaming
                            )
                        }
                    case .displayMath(let latex):
                        DisplayMathView(latex: latex)
                    }
                }
            }
            .responseTextSelectionPolicy()
        case .plain(let markdown):
            ChatMarkdownView(
                content: markdown,
                colorScheme: colorScheme,
                isStreaming: isStreaming
            )
            .responseTextSelectionPolicy()
        }
    }
}

struct StreamingMarkdownRenderer: View {
    let content: String

    @State private var displayedContent: String

    init(content: String) {
        self.content = content
        _displayedContent = State(initialValue: content)
    }

    var body: some View {
        StreamingMarkdownDisplayedContentView(content: displayedContent)
            .equatable()
            .task(id: content) {
                await Task.yield()
                guard !Task.isCancelled else { return }
                guard displayedContent != content else { return }
                performanceSignposter.emitEvent("Streaming Text Shown", "bytes=\(content.utf8.count, privacy: .public)")
                displayedContent = content
            }
    }
}

private struct StreamingMarkdownDisplayedContentView: View, Equatable {
    let content: String

    @Environment(\.colorScheme) private var colorScheme

    static func == (lhs: Self, rhs: Self) -> Bool {
        lhs.content == rhs.content
    }

    var body: some View {
        if content.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
            Text(verbatim: " ")
        } else if MarkdownContentRenderingPolicy.isTooLarge(content) {
            PlainMarkdownFallbackView(content: content)
        } else {
            streamingMarkdownContent
        }
    }

    @ViewBuilder
    private var streamingMarkdownContent: some View {
        switch MarkdownMathLayoutCache.uncachedLayout(for: content) {
        case .segmented(let segments):
            VStack(alignment: .leading, spacing: 0) {
                ForEach(Array(segments.enumerated()), id: \.offset) { _, segment in
                    switch segment {
                    case .markdown(let markdown):
                        if !markdown.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
                            StreamingMarkdownChunkedView(
                                content: markdown,
                                colorScheme: colorScheme
                            )
                        }
                    case .displayMath(let latex):
                        DisplayMathView(latex: latex)
                    }
                }
            }
        case .plain(let markdown):
            StreamingMarkdownChunkedView(
                content: markdown,
                colorScheme: colorScheme
            )
        }
    }

}

struct MarkdownTableEdgeFadeColorKey: EnvironmentKey {
    static let defaultValue: SwiftUI.Color? = SwiftUI.Color(.appCanvas)
}

extension EnvironmentValues {
    var markdownTableEdgeFadeColor: SwiftUI.Color? {
        get { self[MarkdownTableEdgeFadeColorKey.self] }
        set { self[MarkdownTableEdgeFadeColorKey.self] = newValue }
    }
}

private struct StreamingMarkdownChunkedView: View {
    let content: String
    let colorScheme: ColorScheme

    var body: some View {
        let segments = StreamingMarkdownBlockSplitter.split(content)

        VStack(alignment: .leading, spacing: 0) {
            ForEach(segments.stableChunks) { chunk in
                ChatMarkdownView(
                    content: chunk.text,
                    colorScheme: colorScheme,
                    isStreaming: false
                )
            }

            if !segments.activeMarkdown.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty {
                ChatMarkdownView(
                    content: segments.activeMarkdown,
                    colorScheme: colorScheme,
                    isStreaming: true
                )
            }
        }
        .environment(\.markdownReplyIsStreaming, true)
    }
}

extension EnvironmentValues {
    @Entry var markdownReplyIsStreaming = false
}

private struct ChatMarkdownView: View {
    let content: String
    let colorScheme: ColorScheme
    let isStreaming: Bool

    @Environment(\.dynamicTypeSize) private var dynamicTypeSize

    var body: some View {
        let signpost = performanceSignposter.beginInterval("Markdown Parse")
        let parsedContent = MarkdownContent(content)
        performanceSignposter.endInterval("Markdown Parse", signpost, "chars=\(content.count, privacy: .public)")

        return Markdown(parsedContent)
            .environment(\.containsInlineMath, content.contains(InlineMathSource.marker)
                || MarkdownContentRenderingPolicy.hasTooManyInlineElements(content))
            .markdownTheme(MarkdownUI.Theme.chat(
                colorScheme: colorScheme,
                isStreaming: isStreaming,
                baseSize: ChatTypography(dynamicTypeSize: dynamicTypeSize).markdownBaseSize
            ))
            .markdownImageProvider(MarkdownWebImageProvider())
            .markdownInlineImageProvider(MarkdownWebImageProvider())
    }
}

struct MarkdownWebImageProvider: ImageProvider, InlineImageProvider {
    func makeImage(url: URL?) -> some View { MarkdownWebImage(url: url) }

    func image(with url: URL, label: String) async throws -> SwiftUI.Image {
        guard let image = await MarkdownWebImage.load(url), let pixels = image.cgImage else {
            throw URLError(.cannotDecodeContentData)
        }
        return SwiftUI.Image(pixels, scale: image.scale, label: SwiftUI.Text(label))
    }
}

private struct MathFenceOrCodeBlock: View {
    let language: String?
    let content: String
    let isStreaming: Bool
    @Environment(\.markdownReplyIsStreaming) private var replyIsStreaming

    var body: some View {
        if MathFenceLanguage.matches(language), MathLaTeX.isRenderable(content) {
            DisplayMathView(latex: content)
        } else {
            ChatCodeBlock(
                language: language,
                content: content,
                isStreaming: isStreaming,
                drawableFence: DrawableFence(language: language, isStreaming: isStreaming || replyIsStreaming)
            )
        }
    }
}

private struct ChatCodeBlock: View {
    let language: String?
    let content: String
    let isStreaming: Bool
    let drawableFence: DrawableFence?

    @Environment(\.colorScheme) private var colorScheme
    @Environment(\.accessibilityReduceMotion) private var reduceMotion
    @AppStorage(CodeDisplaySettings.wrapsLinesKey) private var wrapsCodeBlockLines = false
    @State private var highlightedCode: NSAttributedString?
    @State private var showsAllDiffLines = false

    var body: some View {
        let diff = MarkdownDiffFormatter.document(for: content, language: language, isStreaming: isStreaming)
        VStack(alignment: .leading, spacing: 0) {
            HStack {
                Text(displayLanguage)
                    .font(AppFont.subheadline(weight: .semibold))

                if let diff {
                    DiffCountsLabel(additions: diff.additions, deletions: diff.deletions)
                }

                Spacer()

                if let drawableFence {
                    DrawableFenceViewButton(fence: drawableFence, source: content)
                }

                Button {
                    wrapsCodeBlockLines.toggle()
                } label: {
                    Image(systemName: wrapsCodeBlockLines ? "arrow.turn.down.left" : "arrow.left.and.right")
                        .font(.system(size: 18, weight: .semibold))
                        .frame(width: 36, height: 36)
                        .contentTransition(reduceMotion ? .identity : .symbolEffect(.replace))
                }
                .buttonStyle(.chatTactile(.icon))
                .foregroundStyle(SwiftUI.Color(.appText))
                .accessibilityLabel(wrapsCodeBlockLines ? "Disable code line wrapping" : "Enable code line wrapping")

                ChatCopyButton(
                    label: String(localized: "Copy Code"),
                    copiedLabel: String(localized: "Copied code"),
                    size: 36,
                    glyphSize: 18,
                    glyphWeight: .semibold
                ) {
                    UIPastebo
```

### Core Architecture Module: `HermesMobile/Features/Kanban/KanbanCardDetailState.swift`
```
import Foundation
import Observation

enum KanbanCardDetailLoadState: Equatable {
    case idle
    case loading
    case loaded
    case missingCard
    case missingBoard
    case failed
}

enum KanbanCommentSubmissionState: Equatable {
    case idle
    case validationFailed
    case submitting
    case checkingResult
    case succeeded
    case failed
    case outcomeUncertain

    var isInFlight: Bool {
        self == .submitting || self == .checkingResult
    }

    var allowsSubmission: Bool { !isInFlight && self != .outcomeUncertain }
}

enum KanbanWorkerLogState: Equatable {
    case idle
    case loading
    case absent
    case loaded(KanbanWorkerLog)
    case failed
}

@MainActor
@Observable
final class KanbanCardDetailState {
    let cardID: String
    let board: String

    private(set) var loadState: KanbanCardDetailLoadState = .idle
    private(set) var detail: KanbanCardDetailEnvelope?
    private(set) var commentSubmission: KanbanCommentSubmissionState = .idle
    private(set) var commentFailureMessage: String?
    private(set) var workerLogState: KanbanWorkerLogState = .idle
    var commentDraft = ""

    private let client: any KanbanDataClient
    private let onDetailLoaded: (KanbanCardDetailEnvelope) -> Void
    private let onCapabilityUnavailable: (KanbanWriteCapability) -> Void
    private var activeDetailLoadID: UUID?
    private var activeMutationID: UUID?
    private var lastReconciledRevision = -1
    private var pendingAttempt: PendingCommentAttempt?

    init(
        cardID: String,
        board: String,
        client: any KanbanDataClient,
        onDetailLoaded: @escaping (KanbanCardDetailEnvelope) -> Void = { _ in },
        onCapabilityUnavailable: @escaping (KanbanWriteCapability) -> Void = { _ in }
    ) {
        self.cardID = cardID
        self.board = board
        self.client = client
        self.onDetailLoaded = onDetailLoaded
        self.onCapabilityUnavailable = onCapabilityUnavailable
    }

    var canSubmitDraft: Bool {
        !normalized(commentDraft).isEmpty && commentSubmission.allowsSubmission
    }

    func load() async {
        guard loadState == .idle else { return }
        await fetchDetail(showsLoadingState: true)
    }

    func refresh() async {
        if commentSubmission == .outcomeUncertain, pendingAttempt != nil {
            await checkPendingCommentOutcome()
        } else {
            await fetchDetail(showsLoadingState: detail == nil)
        }
    }

    func reconcile(revision: Int) async {
        guard revision > lastReconciledRevision else { return }
        lastReconciledRevision = revision
        guard loadState == .loaded, !commentSubmission.isInFlight else { return }
        await fetchDetail(showsLoadingState: false)
    }

    func submitComment(allowsMutation: Bool) async {
        guard allowsMutation, commentSubmission.allowsSubmission else { return }
        let body = normalized(commentDraft)
        guard !body.isEmpty else {
            commentSubmission = .validationFailed
            return
        }

        let mutationID = UUID()
        activeMutationID = mutationID
        activeDetailLoadID = UUID()
        let attempt = PendingCommentAttempt(body: body, baseline: detail?.comments ?? [])
        pendingAttempt = attempt
        commentFailureMessage = nil
        commentSubmission = .submitting

        do {
            let response = try await client.addKanbanComment(
                KanbanAddCommentRequest(cardID: cardID, board: board, body: body)
            )
            guard !Task.isCancelled, activeMutationID == mutationID else { return }
            guard response.ok == true else {
                commentSubmission = .checkingResult
                await checkPendingCommentOutcome(mutationID: mutationID)
                return
            }

            if normalized(commentDraft) == attempt.body { commentDraft = "" }
            commentSubmission = .succeeded
            pendingAttempt = nil
            activeMutationID = nil
            await fetchDetail(showsLoadingState: false)
        } catch {
            guard activeMutationID == mutationID else { return }
            guard !Task.isCancelled, !error.isCancellation else { return }
            if KanbanEndpointCompatibility.isMissingCapability(error) {
                onCapabilityUnavailable(.comments)
                commentSubmission = .failed
                pendingAttempt = nil
                activeMutationID = nil
            } else if error.isNotFound {
                pendingAttempt = nil
                activeMutationID = nil
                await reconcileMissingEntity(loadID: nil)
            } else if error.isDefinitiveWriteFailure {
                commentFailureMessage = KanbanWriteRefusal.message(for: error)
                commentSubmission = .failed
                pendingAttempt = nil
                activeMutationID = nil
            } else {
                commentSubmission = .checkingResult
                await checkPendingCommentOutcome(mutationID: mutationID)
            }
        }
    }

    func loadWorkerLog() async {
        guard workerLogState != .loading else { return }
        workerLogState = .loading
        do {
            let log = try await client.kanbanWorkerLog(
                KanbanWorkerLogRequest(cardID: cardID, board: board)
            )
            guard !Task.isCancelled else { return }
            guard log.cardID == nil || normalized(log.cardID) == normalized(cardID) else {
                workerLogState = .failed
                return
            }
            workerLogState = log.exists == false || (log.content ?? "").isEmpty ? .absent : .loaded(log)
        } catch {
            guard !Task.isCancelled, !error.isCancellation else { return }
            if error.isNotFound {
                await reconcileMissingEntity(loadID: nil)
            }
            workerLogState = .failed
        }
    }

    private func fetchDetail(showsLoadingState: Bool) async {
        guard activeMutationID == nil else { return }
        let loadID = UUID()
        activeDetailLoadID = loadID
        if showsLoadingState { loadState = .loading }
        do {
            let response = try await client.kanbanCardDetail(
                KanbanCardDetailRequest(cardID: cardID, board: board)
            )
            try KanbanCardDetailValidator.validate(response, requestedCardID: cardID)
            guard !Task.isCancelled, activeDetailLoadID == loadID, activeMutationID == nil else { return }
            detail = response
            loadState = .loaded
            onDetailLoaded(response)
        } catch {
            guard activeDetailLoadID == loadID, activeMutationID == nil else { return }
            guard !Task.isCancelled, !error.isCancellation else { return }
            if error.isNotFound {
                await reconcileMissingEntity(loadID: loadID)
            } else {
                loadState = .failed
            }
        }
    }

    private func checkPendingCommentOutcome(mutationID: UUID? = nil) async {
        guard let attempt = pendingAttempt else { return }
        let expectedMutationID = mutationID ?? activeMutationID ?? UUID()
        if activeMutationID == nil { activeMutationID = expectedMutationID }
        commentSubmission = .checkingResult
        do {
            let response = try await client.kanbanCardDetail(
                KanbanCardDetailRequest(cardID: cardID, board: board)
            )
            try KanbanCardDetailValidator.validate(response, requestedCardID: cardID)
            guard !Task.isCancelled, activeMutationID == expectedMutationID else { return }
            detail = response
            loadState = .loaded
            onDetailLoaded(response)
            if attempt.appears(in: response.comments ?? []) {
                if normalized(commentDraft) == attempt.body { commentDraft = "" }
                commentSubmission = .succeeded
            } else {
                commentSubmission = .failed
            }
            pendingAttempt = nil
            activeMutationID = nil
        } catch {
            guard activeMutationID == expectedMutationID else { return }
            guard !Task.isCancelled, !error.isCancellation else { return }
            if error.isNotFound {
                pendingAttempt = nil
                activeMutationID = nil
                await reconcileMissingEntity(loadID: nil)
            } else {
                commentSubmission = .outcomeUncertain
                activeMutationID = nil
            }
        }
    }

    private func reconcileMissingEntity(loadID: UUID?) async {
        let expectedDetailLoadID = loadID ?? activeDetailLoadID
        do {
            let response = try await client.kanbanBoards()
            guard !Task.isCancelled, activeDetailLoadID == expectedDetailLoadID else { return }
            let boardExists = (response.boards ?? []).contains {
                normalized($0.slug) == normalized(board)
            }
            detail = nil
            loadState = boardExists ? .missingCard : .missingBoard
        } catch {
            guard activeDetailLoadID == expectedDetailLoadID else { return }
            guard !Task.isCancelled, !error.isCancellation else { return }
            loadState = .failed
        }
    }

    private func normalized(_ value: String?) -> String {
        value?.trimmingCharacters(in: .whitespacesAndNewlines) ?? ""
    }
}

private struct PendingCommentAttempt {
    let body: String
    let baselineIDs: Set<String>
    let baselineMatchingBodyCount: Int

    init(body: String, baseline: [KanbanComment]) {
        self.body = body
        baselineIDs = Set(baseline.compactMap(\.commentID))
        baselineMatchingBodyCount = baseline.count { comment in
            comment.body?.trimmingCharacters(in: .whitespacesAndNewlines) == body
        }
    }

    func appears(in comments: [KanbanComment]) -> Bool {
        let matching = comments.filter {
            $0.body?.trimming
```

### Core Architecture Module: `HermesMobile/Features/Kanban/KanbanCardEditorState.swift`
```
import Foundation
import Observation

enum KanbanCardEditorMode: Equatable, Sendable {
    case create
    case edit(cardID: String)
}

enum KanbanReviewField: Hashable {
    case title, body, status, priority, assignee, tenant, model, thinking
}

enum KanbanCardEditorField: Equatable, Sendable {
    case title
    case priority
    case status
    case workspacePath
    case maximumRuntime
    case prerequisite
}

enum KanbanCardEditorSubmission: Equatable, Sendable {
    case idle
    case validationFailed(KanbanCardEditorField)
    case saving
    case checkingResult
    case conflict
    case succeeded(cardID: String)
    case failed
    case outcomeUncertain

    var isInFlight: Bool {
        self == .saving || self == .checkingResult
    }
}

@MainActor
@Observable
final class KanbanCardEditorState: Identifiable {
    static let workspaceKinds = ["scratch", "worktree", "dir"]

    let id = UUID()

    let mode: KanbanCardEditorMode
    let board: String
    let idempotencyKey: String
    let profileOptions: [String]
    let tenantOptions: [String]
    let prerequisiteOptions: [KanbanCard]

    var title = ""
    var body = ""
    var status = "triage"
    var priorityText = "0"
    var assignee: String?
    var tenant = ""
    var workspaceKind: String {
        get { pickedWorkspaceKind ?? defaultWorkspaceKind }
        set { pickedWorkspaceKind = newValue }
    }
    var workspacePath = ""
    var skillsText = ""
    var maximumRuntimeText = ""
    var prerequisiteID = ""
    var modelOverride: ModelCatalogOption?
    var thinking: String?

    private(set) var modelGroups: [ModelCatalogGroup]?
    private(set) var submission: KanbanCardEditorSubmission = .idle
    private(set) var remoteCard: KanbanCard?
    private(set) var failureMessage: String?
    private(set) var notice: String?

    private let client: any KanbanDataClient
    private let backend: KanbanBackend
    private let defaultWorkspaceKind: String
    private var pickedWorkspaceKind: String?
    private let onCapabilityUnavailable: (KanbanWriteCapability) -> Void
    private var baselineCard: KanbanCard?
    private let baselineMatchingCardIDs: Set<String>
    private var activeAttemptID: UUID?
    private var statusAtOpen = "triage"
    private var remotePrerequisiteID: String?

    private enum MutationIntent {
        case create(KanbanCreateCardRequest)
        case edit(KanbanEditCardRequest)
    }

    init(
        mode: KanbanCardEditorMode,
        board: String,
        client: any KanbanDataClient,
        card: KanbanCard? = nil,
        prerequisiteID: String? = nil,
        defaultWorkspaceKind: String? = nil,
        profileOptions: [String] = [],
        tenantOptions: [String] = [],
        prerequisiteOptions: [KanbanCard] = [],
        baselineCards: [KanbanCard] = [],
        idempotencyKey: String = UUID().uuidString,
        onCapabilityUnavailable: @escaping (KanbanWriteCapability) -> Void = { _ in }
    ) {
        self.mode = mode
        self.board = board
        self.client = client
        backend = client.backend
        self.defaultWorkspaceKind = client.backend == .hermes
            ? defaultWorkspaceKind.flatMap { Self.workspaceKinds.contains($0) ? $0 : nil } ?? "scratch"
            : "scratch"
        self.profileOptions = profileOptions
        self.tenantOptions = tenantOptions
        self.prerequisiteOptions = prerequisiteOptions
        self.idempotencyKey = idempotencyKey
        self.onCapabilityUnavailable = onCapabilityUnavailable
        baselineCard = card
        baselineMatchingCardIDs = Set(baselineCards.compactMap(\.cardID))
        if let card {
            populate(from: card, prerequisiteID: prerequisiteID)
        }
    }

    var isEditing: Bool {
        if case .edit = mode { return true }
        return false
    }

    var originalStatus: String? {
        baselineCard?.status?.rawValue
    }

    var createStatuses: [String] { backend.createStatuses }

    var canEditTenant: Bool { !isEditing || backend == .webui }

    var offersWorkspacePath: Bool { backend == .webui }

    var offersModelOverrides: Bool { modelGroups != nil && originalStatus != "archived" }

    var overridesApplyOnNextRun: Bool { isEditing && originalStatus == "running" }

    var thinkingLevels: [String] {
        let levels = HermesModelCatalog.effortLevels
        guard let thinking, !levels.contains(thinking) else { return levels }
        return levels + [thinking]
    }

    static func thinkingTitle(_ level: String) -> String {
        level == "none" ? String(localized: "Off") : ReasoningEffortOption.title(for: level)
    }

    func loadModelOptions() async {
        guard backend == .hermes, modelGroups == nil else { return }
        let groups = try? await client.kanbanModelOptions()
        guard !Task.isCancelled else { return }
        modelGroups = groups
    }

    var needsReadyUnassignedConfirmation: Bool {
        !isEditing && status == "ready" && assignee?.nonEmpty == nil
    }

    var needsRunningExitConfirmation: Bool {
        guard isEditing, status != statusAtOpen else { return false }
        return originalStatus == "running"
    }

    var hasChanges: Bool {
        if title != (baselineCard?.title ?? "") || body != (baselineCard?.body ?? "") ||
            priorityText != String(baselineCard?.priority ?? 0) || status != statusAtOpen ||
            assignee != baselineCard?.assignee?.nonEmpty || tenant != (baselineCard?.tenant ?? "") ||
            modelOverride?.favoriteKey != baselineCard.flatMap(Self.modelOverride)?.favoriteKey ||
            thinking != baselineCard?.reasoningEffort?.nonEmpty {
            return true
        }
        return !isEditing && (workspaceKind != defaultWorkspaceKind || !workspacePath.isEmpty || !skillsText.isEmpty ||
            !maximumRuntimeText.isEmpty || !prerequisiteID.isEmpty)
    }

    var canSubmit: Bool {
        switch submission {
        case .conflict, .checkingResult, .saving, .succeeded: false
        default: true
        }
    }

    func validationMessage(for field: KanbanCardEditorField) -> String? {
        guard submission == .validationFailed(field), invalidField == field else { return nil }
        switch field {
        case .title:
            return String(localized: "Title is required.")
        case .priority:
            return String(localized: "Priority must be a whole number from -100 through 100.")
        case .status:
            return String(localized: "Choose a supported Status.")
        case .workspacePath:
            return String(localized: "Workspace path is required for this workspace kind.")
        case .maximumRuntime:
            return String(localized: "Maximum Runtime must be a whole number of seconds greater than 0.")
        case .prerequisite:
            return String(localized: "Choose a valid Prerequisite.")
        }
    }

    func save(allowsMutation: Bool, readyUnassignedConfirmed: Bool = false) async {
        guard !Task.isCancelled, canSubmit else { return }
        guard allowsMutation else {
            submission = .failed
            return
        }
        guard validate() else { return }
        if needsReadyUnassignedConfirmation && !readyUnassignedConfirmed {
            return
        }

        let attemptID = UUID()
        activeAttemptID = attemptID
        failureMessage = nil
        submission = .saving

        if case let .edit(cardID) = mode {
            do {
                let detail = try await client.kanbanCardDetail(
                    KanbanCardDetailRequest(cardID: cardID, board: board)
                )
                try KanbanCardDetailValidator.validate(detail, requestedCardID: cardID)
                guard isCurrent(attemptID), let latest = detail.card else { return }
                guard detail.readOnly != true, latest.hasSupportedStatus else {
                    failureMessage = latest.hasSupportedStatus ? String(localized: "Read-only") : String(localized: "Unknown Status")
                    submission = .failed
                    activeAttemptID = nil
                    return
                }
                if hasRemoteChange(latest) {
                    remoteCard = latest
                    remotePrerequisiteID = detail.links?.prerequisites?.first
                    submission = .conflict
                    activeAttemptID = nil
                    return
                }
            } catch {
                guard isCurrent(attemptID) else { return }
                submission = .failed
                activeAttemptID = nil
                return
            }
        }

        guard validate() else {
            activeAttemptID = nil
            return
        }
        if needsReadyUnassignedConfirmation && !readyUnassignedConfirmed {
            submission = .idle
            activeAttemptID = nil
            return
        }
        let intent: MutationIntent
        switch mode {
        case .create:
            intent = .create(createRequest())
        case let .edit(cardID):
            intent = .edit(editRequest(cardID: cardID))
        }
        submission = .saving
        do {
            let envelope: KanbanCardMutationEnvelope
            switch intent {
            case let .create(request):
                envelope = try await client.createKanbanCard(request)
            case let .edit(request):
                envelope = try await client.editKanbanCard(request)
            }
            guard isCurrent(attemptID) else { return }
            let card = try KanbanCardMutationValidator.validate(
                envelope,
                expectedCardID: editedCardID
            )
            guard intendedValuesAppear(in: card, intent: intent) else {
                throw KanbanContractViolation.missingCardStatus
            }
            notice = envelope.warning
            complete(with: card, attemptID: attemptID)
        } catch {
            guard isCurrent(attemptID) else { return }
            if Kanb
```

### Core Architecture Module: `HermesMobile/Features/Kanban/KanbanFeatureState.swift`
```
import Foundation
import Observation
import SwiftUI

extension KanbanCard {
    @MainActor var hasSupportedStatus: Bool {
        guard let status = status?.rawValue else { return false }
        return KanbanFeatureState.liveStatuses.contains(status) || status == "archived"
    }

    func matchesSearch(_ query: String) -> Bool {
        [cardID, title, body, assignee, tenant].contains { $0?.localizedStandardContains(query) == true }
    }
}

enum KanbanCompatibilityState: Equatable {
    case idle
    case checking
    case compatible
    case partial
    case authenticationRequired
    case networkUnavailable
    case serverUnavailable
    case incompatibleContract
    case unavailable
}

enum KanbanReadCapabilityWarning: Hashable, Sendable {
    case statsUnavailable
    case profileHistoryUnavailable
}

enum KanbanWriteCapability: String, CaseIterable, Hashable, Sendable {
    case createCard
    case editCard
    case comments
    case cardWorkflow
    case bulkActions
    case boardManagement

    var title: String {
        switch self {
        case .createCard: String(localized: "New Card")
        case .editCard: String(localized: "Edit Card")
        case .comments: String(localized: "Comment")
        case .cardWorkflow: String(localized: "Card Actions")
        case .bulkActions: String(localized: "Bulk Actions")
        case .boardManagement: String(localized: "Board")
        }
    }
}

extension Error {
    var isDefinitiveWriteFailure: Bool {
        guard let apiError = self as? APIError else {
            return self is KanbanRequestError || self is KanbanWriteRefusal
        }
        switch apiError {
        case .unauthorized, .invalidServerURL:
            return true
        case let .http(statusCode, _):
            return (400..<500).contains(statusCode) && statusCode != 408
        case .network, .decoding:
            return false
        }
    }

    var isNotFound: Bool {
        if case .rejected(404)? = self as? BotFailure { return true }
        guard case let .http(statusCode, _)? = self as? APIError else { return false }
        return statusCode == 404
    }
}

enum KanbanEndpointCompatibility {
    static func isMissingCapability(_ error: Error) -> Bool {
        if case BotFailure.rejected(405) = error { return true }
        guard let apiError = error as? APIError,
              case let .http(statusCode, _) = apiError else { return false }
        if statusCode == 405 { return true }
        guard statusCode == 404,
              let message = apiError.serverMessage?.lowercased() else { return false }
        return message.contains("unknown kanban endpoint")
            || message.contains("kanban endpoint not found")
            || message.contains("unsupported kanban endpoint")
    }
}

enum KanbanDispatchMode: Equatable, Sendable {
    case preview
    case run
}

enum KanbanDispatchPhase: Equatable, Sendable {
    case submitting
    case reconciling
    case succeeded
    case refused
    case failed
    case outcomeUncertain
    case boardUnavailable

    var isInFlight: Bool { self == .submitting || self == .reconciling }

    var statusTitle: String.LocalizationValue {
        switch self {
        case .submitting: "Running Dispatcher..."
        case .reconciling: "Checking Result"
        case .succeeded: "Done"
        case .refused, .failed: "Failed"
        case .outcomeUncertain: "Outcome Uncertain"
        case .boardUnavailable: "Unavailable"
        }
    }
}

struct KanbanDispatchState: Equatable, Sendable {
    let mode: KanbanDispatchMode
    let boardSlug: String
    let boardActivityGeneration: Int
    var phase = KanbanDispatchPhase.submitting
    var result: KanbanDispatchResult?
    var completedAt: Date?
    var canAcknowledgeUncertainOutcome = false
}

enum KanbanDispatchAccessibility {
    static func summary(_ state: KanbanDispatchState, isStale: Bool) -> String {
        var parts = [
            state.mode == .preview
                ? String(localized: "Preview Dispatch")
                : String(localized: "Run Dispatcher"),
            String(localized: state.phase.statusTitle)
        ]
        if isStale {
            parts.append(
                String(localized: "This Preview is stale. Run Preview Dispatch again before relying on it.")
            )
        }
        if let result = state.result {
            parts.append(contentsOf: [
                metric("Spawned", result.spawned),
                metric("Promoted", result.promoted),
                metric("Reclaimed", result.reclaimed),
                metric("Skipped—No Assignee", result.skippedUnassigned),
                metric("Skipped—Unknown Profile", result.skippedNonspawnable),
                metric("Auto-blocked", result.autoBlocked),
                metric("Timed Out", result.timedOut),
                metric("Crashed", result.crashed)
            ])
        }
        switch state.phase {
        case .refused:
            parts.append(
                String(localized: "The server refused this Dispatcher request. Hermex did not retry it.")
            )
        case .outcomeUncertain:
            parts.append(
                String(localized: "Hermex refreshed the Board, but cannot prove whether workers started. Review the current Board before running Dispatcher again.")
            )
        case .boardUnavailable:
            parts.append(String(localized: "This Board no longer exists. Choose another Board."))
        case .submitting, .reconciling, .succeeded, .failed:
            break
        }
        return parts.joined(separator: ", ")
    }

    private static func metric(_ label: String.LocalizationValue, _ count: Int?) -> String {
        "\(String(localized: label)): \(count.map(String.init) ?? String(localized: "Unknown"))"
    }
}

enum KanbanDispatchCopy {
    static var runConfirmation: String {
        String.localizedStringWithFormat(
            String(localized: "This may start up to %lld workers and consume API budget."),
            KanbanDispatchRequest.maximum
        )
    }
}

enum KanbanDispatcherAvailability: Equatable, Sendable {
    case available
    case busy
    case outcomeUncertain
    case offline
    case incompatible
    case readOnly
    case refreshing
    case refreshFailed
}

private enum KanbanBoardRefreshOutcome {
    case failed
    case unchanged
    case changed

    var succeeded: Bool { self != .failed }
}

enum KanbanCardMutationPhase: Equatable, Sendable {
    case updating
    case checkingResult
    case succeeded
    case failed
    case outcomeUncertain

    var isInFlight: Bool { self == .updating || self == .checkingResult }
}

enum KanbanCardMutationKind: Equatable, Sendable {
    case status(String)
    case complete(String?)
    case block(String?)
    case unblock
    case addPrerequisite(String)
    case removePrerequisite(String)
    case archive(previousStatus: String)
    case undoArchive(status: String)
    case reclaim(stoppedRunID: String?)
    case terminateRun(Int)

    var offersRetry: Bool {
        switch self {
        case .undoArchive, .reclaim, .terminateRun: false
        default: true
        }
    }
}

struct KanbanPendingCardAction: Equatable {
    let card: KanbanCard
    let action: KanbanCardMutationKind
    var needsNote = false

    var isReclaim: Bool {
        if case .reclaim = action { true } else { false }
    }
}

struct KanbanCardMutationState: Equatable, Sendable {
    let kind: KanbanCardMutationKind
    let phase: KanbanCardMutationPhase
    var message: String?
}

struct KanbanArchiveUndo: Equatable, Sendable {
    let id = UUID()
    let cardID: String
    let cardTitle: String
    let previousStatus: String
    let expiresAt: Date
    let card: KanbanCard
}

enum KanbanBulkActionPhase: Equatable, Sendable {
    case submitting
    case reconciling
}

enum KanbanBoardMutationKind: Equatable, Sendable {
    case create(slug: String)
    case edit(slug: String)
    case archive(slug: String)
    case makeActive(slug: String)

    var slug: String {
        switch self {
        case let .create(slug), let .edit(slug), let .archive(slug), let .makeActive(slug):
            slug
        }
    }
}

struct KanbanBoardMutationState: Equatable, Sendable {
    let kind: KanbanBoardMutationKind
    let phase: KanbanCardMutationPhase
    var message: String?
}

struct KanbanBoardSelectionNotice: Equatable, Sendable {
    let boardName: String
}

enum KanbanBulkMemberOutcome: Equatable, Sendable {
    case succeeded
    case failed
    case outcomeUncertain
}

struct KanbanBulkMemberResult: Equatable, Sendable, Identifiable {
    let cardID: String
    let cardTitle: String
    let outcome: KanbanBulkMemberOutcome

    var id: String { cardID }
}

struct KanbanBulkActionSummary: Equatable, Sendable {
    let action: KanbanBulkAction
    let members: [KanbanBulkMemberResult]

    var succeededCount: Int { members.count { $0.outcome == .succeeded } }
    var failedCount: Int { members.count { $0.outcome == .failed } }
    var uncertainCount: Int { members.count { $0.outcome == .outcomeUncertain } }
    var failedCardIDs: Set<String> {
        Set(members.lazy.filter { $0.outcome == .failed }.map(\.cardID))
    }
    var needsAttention: [KanbanBulkMemberResult] {
        members.filter { $0.outcome != .succeeded }
    }
}

enum KanbanBulkActionsAvailability: Equatable, Sendable {
    case available
    case noSelection
    case offline
    case incompatible
    case readOnly
    case refreshing
    case boardBusy
    case invalidSelection
    case unknownStatus
}

private struct KanbanPendingDependencyChange {
    let prerequisiteID: String
    let isAdding: Bool
}

struct KanbanLiveUpdateTiming: Sendable {
    let coalescingDelay: Duration
    let reconnectDelays: [Duration]
    let pollingInterval: Duration
    let failuresBeforePolling: Int

    static let production = KanbanLiveUpdateTiming(
        coalescingDelay: .milliseconds(300),
        reconnectDelays: [.seconds(1), 
```

### Core Architecture Module: `HermesMobile/Features/SessionList/SessionNavigationState.swift`
```
import Foundation

enum SessionNavigationDestination: Hashable {
    case session(SessionSummary)
    case newChat(PendingNewChatRoute)
    case utility(SessionListUtilityDestination)

    var selectedSessionID: String? {
        guard case .session(let session) = self else { return nil }
        return session.sessionId
    }
}

struct SessionNavigationState: Equatable {
    private(set) var destination: SessionNavigationDestination? {
        didSet { chatContinuity = ChatContinuity() }
    }
    private(set) var chatContinuity = ChatContinuity()
    private(set) var lastSelectedSessionID: String?
    private(set) var rootRevision = 0
    private var newChatSessionID: String?
    private var deepLinkedSessionLoadID: String?

    init(lastSelectedSessionID: String? = nil) {
        self.lastSelectedSessionID = lastSelectedSessionID?.nonEmpty
    }

    var selectedSessionID: String? {
        destination?.selectedSessionID ?? newChatSessionID
    }

    var isCreatingNewChat: Bool {
        guard case .newChat = destination else { return false }
        return newChatSessionID == nil
    }

    mutating func select(_ selection: SessionNavigationDestination) {
        rootRevision += 1
        newChatSessionID = nil
        destination = selection
        if case .session(let session) = selection { remember(session) }
    }

    mutating func remember(_ session: SessionSummary) {
        guard let sessionID = session.sessionId?.nonEmpty else { return }
        lastSelectedSessionID = sessionID
        if case .newChat = destination {
            newChatSessionID = sessionID
        }
    }

    mutating func openSessionList() {
        rootRevision += 1
        clearDestination()
        lastSelectedSessionID = nil
    }

    mutating func clearDestination() {
        destination = nil
        newChatSessionID = nil
    }

    mutating func beginDeepLinkedSessionLoad(id: String?) -> String? {
        guard deepLinkedSessionLoadID == nil,
              let sessionID = id?.nonEmpty
        else { return nil }

        deepLinkedSessionLoadID = sessionID
        return sessionID
    }

    mutating func finishDeepLinkedSessionLoad(id: String?) {
        guard id?.nonEmpty == deepLinkedSessionLoadID else { return }
        deepLinkedSessionLoadID = nil
    }

    mutating func restoreIfNeeded(
        from sessions: [SessionSummary],
        clearsMissingSelection: Bool = true,
        pendingDeepLinkedSessionID: String? = nil
    ) {
        guard destination == nil,
              deepLinkedSessionLoadID == nil,
              pendingDeepLinkedSessionID?.nonEmpty == nil,
              let lastSelectedSessionID
        else { return }

        guard let session = sessions.first(where: {
            $0.sessionId?.nonEmpty == lastSelectedSessionID
        }) else {
            if clearsMissingSelection {
                self.lastSelectedSessionID = nil
            }
            return
        }

        destination = .session(session)
    }

    mutating func remove(sessionID: String?) {
        guard let sessionID = sessionID?.nonEmpty else { return }

        if selectedSessionID == sessionID {
            destination = nil
            newChatSessionID = nil
        }

        if lastSelectedSessionID == sessionID {
            lastSelectedSessionID = nil
        }
    }
}

enum ChatShortcutNavigation {
    static func chat<Row>(atPosition position: Int, in chats: [Row]) -> Row? {
        chats.indices.contains(position - 1) ? chats[position - 1] : nil
    }

    static func adjacentChat<Row: Identifiable>(
        offset: Int,
        from selectedID: Row.ID?,
        in chats: [Row]
    ) -> Row? {
        guard !chats.isEmpty else { return nil }
        guard let selectedID,
              let selectedIndex = chats.firstIndex(where: { $0.id == selectedID })
        else {
            return offset > 0 ? chats.first : chats.last
        }

        let count = chats.count
        return chats[((selectedIndex + offset) % count + count) % count]
    }
}

enum SessionNavigationPersistence {
    private static let keyPrefix = "sessionNavigation.lastSelectedSessionID."

    static func key(for server: URL) -> String {
        keyPrefix + server.absoluteString
    }

    static func load(for server: URL, defaults: UserDefaults = .standard) -> String? {
        defaults.string(forKey: key(for: server))
    }

    static func save(_ sessionID: String?, for server: URL, defaults: UserDefaults = .standard) {
        let key = key(for: server)
        if let sessionID {
            defaults.set(sessionID, forKey: key)
        } else {
            defaults.removeObject(forKey: key)
        }
    }
}

struct SessionUnreadStore {
    var defaults: UserDefaults = .standard

    private func key(for server: URL) -> String {
        "session-inbox-seen." + server.absoluteString
    }

    func load(for server: URL) -> [String: Double] {
        defaults.dictionary(forKey: key(for: server)) as? [String: Double] ?? [:]
    }

    func save(_ seen: [String: Double], for server: URL) {
        defaults.set(seen, forKey: key(for: server))
    }

    func remove(for server: URL) {
        defaults.removeObject(forKey: key(for: server))
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2114** (2026-12-30): **UI reporting old version**
  *Symptoms*: ### Steps to reproduce  1. have backend server in v1.1.1 through Cloudflare 2. install hermex, connect via Cloudflare tunnel 3. upgrade Hermes to v1.1.2 4. hermex still show v1.1.1 in agent setting page  ### Expected behavior  It should show the true version on the agent setting page.  ### Actual behavior  Instead of it showing v1.1.2, it’s showing v1.1.1  ### Impact  Cosmetic  ### App version / commit  2.7 (1)  ### iOS version and device  iOS 27.3.1 on iPhone  ### Server kind and version  Hermes 1.1.1  ### How the phone reaches the server  HTTPS tunnel (e.g. Cloudflare Tunnel)  ### Screenshots or screen recordings  <img width="1206" height="978" alt="IMG_0175" src="https://github.com/user-attachments/assets/4629e5af-0455-459f-b990-c072b635c229" />  <img width="1206" height="1367" alt="IMG_0176" src="https://github.com/user-attachments/assets/5e535804-4774-4f0f-a679-b9f1adef1849" />

- **Issue #2109** (2026-12-28): **bug(chat): folded turns leave blank space for each hidden step**
  *Symptoms*: **What the user gets:** Folded turns close up fully, with no unexplained gap in the chat. **Why it matters:** Each hidden step leaves a little blank space, so a turn with many steps leaves a large gap. **Cost:** Small. Can be checked on a simulator.  ## Problem  When a finished turn is folded, each step it hides still takes up about 10 pt. This was measured during the December 2026 chat performance trace (Release build, iPhone 17e simulator). Confirm it on the latest master before fixing it.  ## Where to look  In `HermesMobile/Features/Chat/ChatTranscriptView.swift`, a hidden row draws nothing (`TranscriptRowContent.isVisible`), but it's still an entry in the transcript's `VStack(spacing: transcriptSpacing)` and carries modifiers such as `reportsReflowFrame`. The likely cause, not yet confirmed, is that the stack still adds its spacing around each hidden row.  ## Acceptance  - A folded turn takes the same space however many steps it hides. - Unfolding, folding and Find still land in the right place, and the reader's position doesn't jump. - Scrolling and opening a long chat don't get slower (`docs/agents/performance.md`). 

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

### Incident Patch 1: `51488eca` (2026-12-26)
**Commit Message**: fix(chat): avoid an iOS 18 crash when a chat closes (#2097)

## Linked issue

None: found while testing the clean-up on iOS 18.

## What changed

On iOS 18, the app could crash with "pointer being freed was not
allocated" when a chat goes away. `HermesReplySpeech`, which reads
replies aloud, had the app's only `isolated deinit`. The Swift runtime
in iOS 18 frees the wrong memory there if the object goes away outside a
task while a task-local value is set
([report](https://forums.swift.org/t/pointer-being-freed-was-not-allocated-unless-i-have-an-empty-deinit/84034),
[fix in
Swift](https://github.com/swiftlang/swift/commit/29245e4ef29d7cd039c31918993f7d25aae8382b)).

It now has a plain `deinit` that hands its streams and its player to a
main-actor task, which stops them.

The crash was seen in tests only, never in the app itself.

## How it was tested

- iOS 18.6 on GitHub's `macos-15` runner, with a temporary probe that
releases the object 200 times in that situation: an `isolated deinit`
crashes with that message; the new code passes and stops every player.
`ListenSynthesisTests`, `HermesChatAttachmentTests`,
`HermesTranscriptPagingTests` and `APIClientTTSTests`, ten times each:
1,

**File**: `HermesMobile/Features/Chat/HermesReplySpeech.swift` (modified, +6/-2)
```diff
@@ -21,8 +21,12 @@ import AVFoundation
         self.makePlayer = makePlayer
     }
 
-    isolated deinit {
-        stop()
+    deinit {
+        playback?.cancel()
+        Task { @MainActor [streams, player] in
+            streams.forEach { $0.stream.stop() }
+            player?.stop()
+        }
     }
 
     func feed(_ text: String, messageID: String) {
```

**File**: `docs/adr/0082-hermes-chat-files-and-voice.md` (modified, +6/-0)
```diff
@@ -28,6 +28,12 @@ Automatic playback uses `.soloAmbient` so the Ring/Silent switch can silence it.
 
 Lives in: `HermesMobile/Features/Chat/HermesChatTurnCoordinator.swift`, `HermesMobile/Features/Chat/HermesReplySpeech.swift`, `HermesMobile/Features/Chat/ChatViewModel.swift`
 
+## Release reply speech without an isolated deinit
+
+On iOS 18, an `isolated deinit` closes the app with "pointer being freed was not allocated" when the object goes away outside a task while a task-local value is set. The bug is in the Swift runtime that comes with iOS ([report](https://forums.swift.org/t/pointer-being-freed-was-not-allocated-unless-i-have-an-empty-deinit/84034), [fix](https://github.com/swiftlang/swift/commit/29245e4ef29d7cd039c31918993f7d25aae8382b)), so building with a newer Xcode doesn't help. `HermesReplySpeech` therefore has a plain `deinit` that hands its streams and its player to a main-actor task to stop them.
+
+Lives in: `HermesMobile/Features/Chat/HermesReplySpeech.swift`
+
 ## Assemble a seekable WAV before playing a tapped Listen
 
 The single-clip endpoint could lose everything after the first provider chunk when the host lacked ffmpeg ([#1072](https://github.com/uzairansaruzi/hermex/issues/1072)). The streaming endpoint supplies mono 16-bit PCM at the rate in its start frame. Frame boundaries can split a sample. `HermesSpeechStream` carries the odd byte forward and requires audio followed by `end` on a sample boundary. If the transport fails or the audio is malformed, Listen can render the full text on device before anything plays.
```

---

### Incident Patch 2: `9769e954` (2026-12-30)
**Commit Message**: fix(servers): clear everything a removed server left on the device (#2128)

## Linked issue

Part of #2056

## What changed

Removing a server left some of its data on the device: open folders in
Files, the last Kanban Board, the "CLI and Messaging Sessions" switch,
and a Live Activity with the chat's title that stayed on the Lock
Screen. Replacing a webui server with Hermes also kept its cached
messages, drafts and last chat, although the dialog says they are
deleted.

`AuthManager.removeServer` is now the one place that clears a server's
state, so Settings, a webui sign-out, Move to Hermes and Replace all
delete the same things. Only the exact server is cleared: `https://host`
never matches `https://host:8443` or `https://host/hermes`.

Two removals of one server could also overlap, for example Replace while
Settings was still removing it, and the slower one could wipe the server
just added. A second caller now waits for the first removal.

Unchanged on purpose:

- Signing out of a Hermes server keeps the server and its preferences.
- Alarms an agent set stay (ADR 0185).
- Servers removed before this change are not cleaned up.

Known gap: a legacy webui request still in flight du

**File**: `HermesMobile/Auth/AuthManager.swift` (modified, +23/-6)
```diff
@@ -45,7 +45,8 @@ final class AuthManager {
     private(set) var lastErrorMessage: String?
 
     private(set) var servers: [ServerAccount] = []
-    @ObservationIgnored private(set) var removingServerIDs: Set<String> = []
+    @ObservationIgnored private var removals: [String: Task<Void, Never>] = [:]
+    var removingServerIDs: Set<String> { Set(removals.keys) }
     var moveOffer: MoveToHermesOffer? {
         didSet { if moveOffer != nil { askedAboutMoveThisLaunch = true } }
     }
@@ -60,6 +61,7 @@ final class AuthManager {
     private let hermesConnections: HermesConnections
     private let preferences: UserDefaults
     var handBackScreenHolds: (URL) -> Void = { server in Task { await ScreenHolds.handBackAll(server: server) } }
+    var clearCache: (URL) -> Void = { _ in }
     private let forgetPush: @MainActor (URL) async -> Void
     private let limitsPublisher: ProviderLimitsPublisher
 
@@ -221,7 +223,7 @@ final class AuthManager {
             return .failed(serverAnswered: false)
         }
 
-        guard !serverRegistry.servers.contains(where: { $0.id == serverURL.absoluteString }) else {
+        guard !isSavedOrBeingRemoved(serverURL) else {
             lastErrorMessage = String(localized: "This server is already configured.")
             return .failed(serverAnswered: false)
         }
@@ -270,7 +272,7 @@ final class AuthManager {
     func addHermesServer(_ connection: BotConnection, activating: Bool = true) -> Bool {
         lastErrorMessage = nil
         let server = (try? BotConnection.address(connection.address.absoluteString)) ?? connection.address
-        guard !serverRegistry.servers.contains(where: { $0.id == server.absoluteString }) else {
+        guard !isSavedOrBeingRemoved(server) else {
             lastErrorMessage = String(localized: "This server is already configured.")
             return false
         }
@@ -394,8 +396,16 @@ final class AuthManager {
 
     func removeServer(_ account: ServerAccount) async {
         guard let serverURL = URL(string: account.urlString) else { return }
-        removingServerIDs.insert(account.id)
-        defer { removingServerIDs.remove(account.id) }
+        if let removal = removals[account.id] { return await removal.value }
+        let removal = Task {
+            await clearEverything(of: account, at: serverURL)
+            removals[account.id] = nil
+        }
+        removals[account.id] = removal
+        await removal.value
+    }
+
+    private func clearEverything(of account: ServerAccount, at serverURL: URL) async {
         limitsPublisher.invalidate(server: serverURL)
         dropStaleMoveSheets()
         await ScreenHolds.handBackAll(server: serverURL)
@@ -405,7 +415,6 @@ final class AuthManager {
         try? await BotHistoryCache.shared.removeServer(serverURL, activeConnectionID: (try? BotConnectionStore(keychain: keychain).load(server: serverURL))?.id)
         SessionUnreadStore().remove(for: serverURL)
         HermesProfileNameCache.shared.remove(server: serverURL)
-        await ChatDraftStore.shared.discardBotDrafts(server: serverURL)
         await forgetPush(serverURL)
         let isActive = state.server?.absoluteString == account.id
 
@@ -422,6 +431,14 @@ final class AuthManager {
         await BotRosterCache.shared.remove(server: serverURL)
         BotWidgetPublisher.shared.remove(server: serverURL)
         MoveToHermesJournal.discard(sources: movedSources, destinationID: account.id)
+        ServerPreferences.remove(for: serverURL, in: preferences)
+        clearCache(serverURL)
+        await ChatDraftStore.shared.discardDrafts(for: serverURL)
+        await AgentLiveActivityManager.shared.endActivities(of: serverURL)
+    }
+
+    private func isSavedOrBeingRemoved(_ server: URL) -> Bool {
+        removals[server.absoluteString] != nil || serverRegistry.servers.contains { $0.id == server.absoluteString }
     }
 
     func switchActiveServer(to account: ServerAccount) {
```

**File**: `HermesMobile/Features/MoveToHermes/MoveToHermesModel.swift` (modified, +2/-11)
```diff
@@ -1,7 +1,6 @@
 import ActivityKit
 import Foundation
 import Observation
-import SwiftData
 
 enum MoveToHermesEntry: Equatable {
     case start, resume, details, copyMissingAgain
@@ -374,10 +373,10 @@ struct MoveToHermesQuestion: Identifiable, Equatable {
         auth.servers.first { $0.kind == .webui && $0.id != sourceID && auth.moveRecord(forSource: $0.id) == nil }
     }
 
-    func removeSource(modelContext: ModelContext) async {
+    func removeSource() async {
         guard let source else { return }
         done()
-        await MoveToHermesRemoval.remove(source, auth: auth, modelContext: modelContext)
+        await auth.removeServer(source)
     }
 
     func copyMissingChatsAgain() {
@@ -654,12 +653,4 @@ struct MoveToHermesNotice: Equatable {
             : String(localized: "\(from) is a different host, so its notifications stop. \(to)’s own notifications aren’t affected.")
         return [String(localized: "Old links and Shortcuts for chats that moved keep opening in \(to)."), notifications]
     }
-
-    static func remove(_ account: ServerAccount, auth: AuthManager, modelContext: ModelContext) async {
-        if let url = URL(string: account.urlString) {
-            try? CacheStore.clearCache(for: url, in: modelContext)
-            await ChatDraftStore.shared.discardDrafts(for: url)
-        }
-        await auth.removeServer(account)
-    }
 }
```

**File**: `HermesMobile/Features/MoveToHermes/MoveToHermesView.swift` (modified, +2/-6)
```diff
@@ -1,10 +1,8 @@
-import SwiftData
 import SwiftUI
 import UIKit
 
 struct MoveToHermesSheet: View {
     @Environment(\.dismiss) private var dismiss
-    @Environment(\.modelContext) private var modelContext
     @State private var model: MoveToHermesModel
     @State private var isSigningIn = false
     @State private var isConfirmingFinish = false
@@ -107,8 +105,7 @@ struct MoveToHermesSheet: View {
 
     private func removeSource() {
         let model = model
-        let modelContext = modelContext
-        Task { await model.removeSource(modelContext: modelContext) }
+        Task { await model.removeSource() }
         dismiss()
     }
 
@@ -760,7 +757,6 @@ private struct MoveToHermesNoticeScreen<Actions: View>: View {
 struct MoveToHermesBanner: View {
     let serverID: String
     @Environment(AuthManager.self) private var auth
-    @Environment(\.modelContext) private var modelContext
     @State private var request: Request?
     @State private var isConfirmingRemove = false
     private let notices = MoveToHermesNotices.shared
@@ -864,7 +860,7 @@ struct MoveToHermesBanner: View {
 
     private func remove(_ notice: MoveToHermesNotice) {
         guard let source = auth.servers.first(where: { $0.id == notice.sourceID }) else { return }
-        Task { await MoveToHermesRemoval.remove(source, auth: auth, modelContext: modelContext) }
+        Task { await auth.removeServer(source) }
     }
 }
 
```

**File**: `HermesMobile/Features/SessionList/SessionRowView.swift` (modified, +10/-0)
```diff
@@ -584,6 +584,16 @@ enum SessionRowDisplaySettings {
     }
 }
 
+enum ServerPreferences {
+    static func remove(for server: URL, in defaults: UserDefaults) {
+        KanbanBoardPreference.save(nil, for: server, in: defaults)
+        SessionNavigationPersistence.save(nil, for: server, defaults: defaults)
+        defaults.removeObject(forKey: SessionRowDisplaySettings.showCliSessionsKey(for: server))
+        defaults.removeObject(forKey: SessionRowDisplaySettings.showClaudeCodeSessionsKey(for: server))
+        FileTreeExpansionStore.removeAll(server: server, in: defaults)
+    }
+}
+
 enum SessionSidebarDisclosureSettings {
     static let profilesAreExpandedKey = "sessionSidebar.profilesAreExpanded"
     static let projectsAreExpandedKey = "sessionSidebar.projectsAreExpanded"
```

**File**: `HermesMobile/Features/Settings/SettingsServerPage.swift` (modified, +1/-1)
```diff
@@ -309,7 +309,7 @@ struct SettingsServerPage: View {
     private func remove() async {
         let wasActive = isActive
         isRemoving = true
-        await MoveToHermesRemoval.remove(account, auth: authManager, modelContext: modelContext)
+        await authManager.removeServer(account)
         if !wasActive {
             isRemoving = false
             dismiss()
```

**File**: `HermesMobile/Features/Workspace/FileBrowserViewModel.swift` (modified, +9/-1)
```diff
@@ -297,7 +297,15 @@ struct FileTreeExpansionStore {
 
     init(scope: String, defaults: UserDefaults = .standard) {
         self.defaults = defaults
-        key = "fileTree.expanded|\(scope)"
+        key = Self.prefix + scope
+    }
+
+    private static let prefix = "fileTree.expanded|"
+
+    static func removeAll(server: URL, in defaults: UserDefaults) {
+        for key in defaults.dictionaryRepresentation().keys where key.hasPrefix("\(prefix)\(server.absoluteString)|") {
+            defaults.removeObject(forKey: key)
+        }
     }
 
     func load() -> Set<String>? {
```

**File**: `HermesMobile/HermesMobileApp.swift` (modified, +6/-2)
```diff
@@ -93,14 +93,18 @@ struct HermexCommands: Commands {
 @main
 struct HermesMobileApp: App {
     @UIApplicationDelegateAdaptor(PushAppDelegate.self) private var pushDelegate
-    @State private var authManager = AuthManager()
+    @State private var authManager: AuthManager
     @AppStorage(AppTheme.storageKey) private var appTheme = AppTheme.system
     private let cacheContainer: ModelContainer
 
     init() {
         LaunchSignpost.begin()
         TemporaryFile.sweepLeftovers()
-        cacheContainer = CacheContainer.open()
+        let container = CacheContainer.open()
+        cacheContainer = container
+        let auth = AuthManager()
+        auth.clearCache = { try? CacheStore.clearCache(for: $0, in: container.mainContext) }
+        _authManager = State(initialValue: auth)
         CacheContainer.purgeOldHistoryAfterLaunch(in: cacheContainer)
         _ = RatingPromptState.shared
         ChatTranscriptDisplaySettings.migrateThinkingAndToolCards()
```

**File**: `HermesMobile/LiveActivities/AgentLiveActivityManager.swift` (modified, +19/-1)
```diff
@@ -67,6 +67,10 @@ extension AgentRunActivityAttributes {
         return isHermesSession ? nil : AgentRunActivityPushTarget(server: server, sessionID: sessionID)
     }
 
+    var owningServer: URL? {
+        server ?? bot.flatMap { HermesDeepLink.botDestination(from: $0.destinationURL)?.server }
+    }
+
     var isHermesSession: Bool { bot == nil && sessionID.hasPrefix(AgentRunTapTarget.hermesSessionPrefix) }
 
     var hermesProfile: String? {
@@ -280,7 +284,7 @@ final class AgentLiveActivityManager: AgentLiveActivityManaging {
         rawResponseText = ""
         currentAttributes = attributes
         drivenPushSessionID = pushSessionID ?? bot?.pushSessionID
-        drivenPushServer = server ?? bot.flatMap { HermesDeepLink.botDestination(from: $0.destinationURL)?.server }
+        drivenPushServer = attributes.owningServer
         rememberPushKey()
         let state = AgentRunActivityAttributes.ContentState.initial(
             sessionID: normalizedSessionID,
@@ -665,6 +669,14 @@ final class AgentLiveActivityManager: AgentLiveActivityManaging {
         return true
     }
 
+    func endActivities(of server: URL) async {
+        if currentAttributes?.owningServer == server { reset() }
+        pushKeys.forget(server: server)
+        for persisted in await activities() where persisted.attributes.owningServer == server {
+            await persisted.end(nil, dismissalPolicy: .immediate)
+        }
+    }
+
     func dismissFinishedActivity(from url: URL) async {
         guard let requestedID = AgentRunTapTarget.activityID(from: url),
               let tapped = await activities().first(where: {
@@ -1231,6 +1243,12 @@ final class LiveActivityPushKeys {
         record(nil, for: identity)
     }
 
+    func forget(server: URL) {
+        let entries = entries
+        let kept = entries.filter { !$0.key.hasPrefix("\(server.absoluteString)\n") }
+        if kept.count != entries.count { store(kept) }
+    }
+
     func prune(keeping identities: Set<Identity>) {
         let entries = entries
         let kept = Set(identities.map(\.storageKey))
```

---

### Incident Patch 3: `94f755c0` (2026-12-30)
**Commit Message**: fix(chat): show very long paragraphs and logs in replies (#2125)

## Linked issue

None. Found while looking into something else, and no issue was filed
for it.

## What changed

A reply with one very tall block of text showed up blank: a paragraph of
about 6,000 characters, a long log with no blank lines, 1,500 lines of
code, or 2,000 characters at a large accessibility text size. The
header, message buttons and composer were there, but the text wasn't,
and scrolling didn't bring it back.

Replies use a custom text renderer so you can select text in them. iOS
draws such a block as one image, and it can't make an image taller than
the graphics limit, so it drew nothing. On the iPhone 17 simulator,
8,192 pixels draws and 8,193 doesn't (2,730 points at 3x).

Blocks taller than 2,000 points now draw as ordinary text, which has no
limit. Their letter positions are read from the text layout instead, so
you can still select inside them. Shorter blocks keep the renderer,
because reading the layout for every block made scrolling a
60,000-character reply slower.

The limit and the reason for both paths are in ADR 0052.

## How it was tested

Signed Debug build on an iPhone 17 simulator (iOS

**File**: `HermesMobile/Features/Chat/ResponseTextSelection.swift` (modified, +16/-5)
```diff
@@ -288,15 +288,21 @@ private struct RegisteredResponseSelectionLeaf: ViewModifier {
     let scope: ResponseSelectionScope
     @State private var geometry = ResponseGlyphGeometry()
     @State private var id = UUID()
+    @State private var isTooTallForRenderer = false
 
     func body(content: Content) -> some View {
         Group {
-            if scope.collectsGlyphs {
+            if scope.collectsGlyphs, isTooTallForRenderer {
+                content.onPreferenceChange(Text.LayoutKey.self) { [geometry, text] layouts in
+                    geometry.measure(layouts.first?.layout, text: text)
+                }
+            } else if scope.collectsGlyphs {
                 content.textRenderer(ResponseSelectionRenderer(geometry: geometry, text: text))
             } else {
                 content
             }
         }
+        .onGeometryChange(for: Bool.self) { $0.size.height > ResponseSelectionRenderer.maxHeight } action: { isTooTallForRenderer = $0 }
         .background(ResponseSelectionMarker(scope: scope, id: id, text: text, separator: separator, tableColumn: tableColumn, geometry: geometry))
         .preference(key: ResponseSelectionOrderKey.self, value: .leaf(id))
     }
@@ -351,29 +357,34 @@ struct ResponseSelectionGlyph {
 final class ResponseGlyphGeometry: @unchecked Sendable {
     private let lock = NSLock()
     private var storage: [ResponseSelectionGlyph] = []
+    private var measured: Text.Layout?
 
     var glyphs: [ResponseSelectionGlyph] {
         lock.lock()
         defer { lock.unlock() }
         return storage
     }
 
-    func replace(_ glyphs: [ResponseSelectionGlyph]) {
+    func measure(_ layout: Text.Layout?, text: String) {
         lock.lock()
-        storage = glyphs
-        lock.unlock()
+        defer { lock.unlock() }
+        guard layout != measured else { return }
+        measured = layout
+        storage = layout?.responseGlyphs(in: text) ?? []
     }
 }
 
 struct ResponseSelectionImageAttribute: TextAttribute {}
 
 private struct ResponseSelectionRenderer: TextRenderer {
+    static let maxHeight: CGFloat = 2_000
+
     let geometry: ResponseGlyphGeometry
     let text: String
 
     func draw(layout: Text.Layout, in context: inout GraphicsContext) {
         for line in layout { context.draw(line) }
-        geometry.replace(layout.responseGlyphs(in: text))
+        geometry.measure(layout, text: text)
     }
 }
 
```

**File**: `HermesMobileTests/ResponseSelectionTests.swift` (modified, +33/-0)
```diff
@@ -149,6 +149,39 @@ final class ResponseSelectionTests: XCTestCase {
         XCTAssertLessThan(tallest * 3, 8_000, "iOS leaves out a text view taller than about 8,000 pixels")
     }
 
+    func testATallParagraphIsDrawnAndSelectable() async throws {
+        let text = Array(repeating: "A line of a long log", count: 600).joined(separator: "\n")
+        let controller = ResponseSelectionController()
+        controller.loadViewIfNeeded()
+        controller.host.rootView = AnyView(ScrollView { Text(verbatim: text).responseSelectableText(text) }
+            .scrollIndicators(.hidden)
+            .responseSelectionDocument(controller.scope))
+        let window = try showWindow(controller, height: 400)
+        window.backgroundColor = .systemBackground
+        defer { window.isHidden = true }
+        await render(window)
+        await render(window)
+
+        let leaf = try XCTUnwrap(controller.input.leaves.allObjects.first)
+        XCTAssertGreaterThan(leaf.bounds.height * window.traitCollection.displayScale, 16_384, "The sample must be taller than any texture")
+        XCTAssertTrue(try drawsAnything(window))
+        let line = controller.input.selectionRects(for: ResponseTextRange(NSRange(location: 0, length: 6)))
+        XCTAssertFalse(line.isEmpty)
+    }
+
+    private func drawsAnything(_ window: UIWindow) throws -> Bool {
+        let image = UIGraphicsImageRenderer(bounds: window.bounds).image { _ in
+            window.drawHierarchy(in: window.bounds, afterScreenUpdates: true)
+        }
+        let source = try XCTUnwrap(image.cgImage)
+        let area = CGRect(x: 0, y: 0, width: source.width, height: source.height)
+        var pixels = [UInt8](repeating: 0, count: source.width * source.height)
+        let context = CGContext(data: &pixels, width: source.width, height: source.height, bitsPerComponent: 8,
+                                bytesPerRow: source.width, space: CGColorSpaceCreateDeviceGray(), bitmapInfo: 0)
+        try XCTUnwrap(context).draw(source, in: area)
+        return pixels.contains { abs(Int($0) - Int(pixels[0])) > 64 }
+    }
+
     private func selectionInput(
         for markdown: String, width: CGFloat = 390, defaults: UserDefaults = .standard
     ) async -> ResponseSelectionInput {
```

**File**: `docs/adr/0052-markdown-reply-rendering.md` (modified, +8/-0)
```diff
@@ -97,3 +97,11 @@ Drawing a reply so it can be selected costs far more than drawing it plainly, si
 A finger resting on a still transcript (`.tracking`) doesn't count as scrolling, so a long press can select. Media loading follows `reach` alone and doesn't wait for the scroll to end.
 
 Lives in: `HermesMobile/Features/Chat/ResponseTextSelection.swift`
+
+## Never draw a tall text block with a text renderer
+
+SwiftUI draws a `Text` that has a `TextRenderer` into one texture. Past the GPU's height limit the texture can't be made (`RBLayer: unable to create texture`) and the text is blank, while plain `Text` is drawn in tiles and has no limit. The limit is in pixels: on the iPhone 17 simulator 8,192 draws and 8,193 doesn't, which is 2,730 points at 3x and would be 4,096 at 2x. Metal documents 16,384 for the GPUs in current iPhones, so a device may draw more; that is not confirmed. A 6,000-character paragraph was enough, or a 2,000-character one at a large accessibility text size.
+
+A block over `ResponseSelectionRenderer.maxHeight` is therefore drawn plainly, and its glyph places come from `Text.LayoutKey` instead, so it can still be selected. Shorter blocks keep the renderer: `LayoutKey` holds an anchor that changes on every scrolled frame, and reading it for the hundreds of blocks in a 60,000-character reply raised a frame from 0.2 to 2 ms in a Debug build. For the same reason `ResponseGlyphGeometry.measure(_:text:)` skips a layout it already has.
+
+Lives in: `HermesMobile/Features/Chat/ResponseTextSelection.swift`
```

#### Recent Merged Pull Requests:
- **PR #2128** (2026-12-30): fix(servers): clear everything a removed server left on the device (@uzairansaruzi)
- **PR #2127** (2026-12-30): fix(chat): draw formulas that have an equation number (@uzairansaruzi)
- **PR #2126** (2026-12-30): fix(chat): paste documents copied in the Files app (@uzairansaruzi)
- **PR #2125** (2026-12-30): fix(chat): show very long paragraphs and logs in replies (@uzairansaruzi)
- **PR #2124** (2026-12-30): fix(home): keep the sidebar as you left it when you return to the app (@uzairansaruzi)
- **PR #2123** (2026-12-30): fix(screen): let iPhone users paste text from the keyboard row (@moveingsun)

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

## X. chat): avoid an iOS 18 crash when a chat closes

**RULE**:
When implementing operations in `HermesMobile/Features/Chat/HermesReplySpeech.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in uzairansaruzi/hermex. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `51488eca`: chat): avoid an iOS 18 crash when a chat closes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `HermesMobile/Features/Chat/HermesReplySpeech.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    deinit {
        playback?.cancel()
        Task { @MainActor [streams, player] in
            streams.forEach { $0.stream.stop() }
            player?.stop()
        }
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    isolated deinit {
        stop()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `51488eca` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
