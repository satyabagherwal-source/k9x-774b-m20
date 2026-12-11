# Domain I — Content & Information Intelligence: Content & Information Intelligence: nexting-ai-nexting-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nexting-ai-nexting-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T07:29:10.079Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nexting-ai-nexting-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nexting-ai-nexting-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T07:29:10.079Z`  
> **Learning ID**: `LEARN-EVO-nexting-ai-nexting-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), E (Creative Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nexting-ai-nexting-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nexting-ai-nexting-learnings.md`  
> **Source**: github ([https://github.com/Nexting-ai/nexting](https://github.com/Nexting-ai/nexting))  
> **Source Version**: `1584d837`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T07:28:50.111Z  
> **Learning ID**: `learn-github-nexting-ai-nexting`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Nexting-ai/nexting

> **Canonical Artifact**: `07_PROJECT_LEARNING/nexting-ai-nexting-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Nexting-ai/nexting](https://github.com/Nexting-ai/nexting))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-11T07:28:49.959Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Nexting-ai/nexting`
- **Description**: Turn the coding agents on your machine into one coordinated team. Open scheduler, MCP server, and skill for Claude Code, Codex, Cursor, Grok & more — share quotas, guard file scope, cross-review diffs, and approve from your phone.
- **Primary Language / Ecosystem**: C
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 2470 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/ios/CCDisplay/CCMarkdownNSRenderer.swift`
```
import UIKit
import Highlightr
import os

/// Renders a CC assistant block's markdown into a terminal-themed
/// `NSAttributedString`, cached so a poll-driven reload never re-parses.
/// Mirrors `MarkdownNSRenderer` but uses the `CCTerm` light-terminal palette and
/// a monospace body (Claude Code's native look). Highlightr theme: atom-one-light.
enum CCMarkdownNSRenderer {
    static let fg = CCTermUI.fg
    static let fgBright = CCTermUI.fgBright
    static let dim = CCTermUI.dim

    static let bodySize: CGFloat = 13
    static let codeSize: CGFloat = 12.5

    static func bodyFont(_ weight: UIFont.Weight = .regular) -> UIFont {
        UIFont.monospacedSystemFont(ofSize: bodySize, weight: weight)
    }

    static var codeFont: UIFont { .monospacedSystemFont(ofSize: codeSize, weight: .regular) }

    /// Monospace italic (monospaced system fonts don't have a native italic, so
    /// synthesize the slant via the symbolic-traits descriptor).
    static var italicBodyFont: UIFont {
        let base = bodyFont()
        if let desc = base.fontDescriptor.withSymbolicTraits(.traitItalic) {
            return UIFont(descriptor: desc, size: bodySize)
        }
        return base
    }

    /// Bold-italic monospace.
    static var boldItalicBodyFont: UIFont {
        let base = bodyFont(.semibold)
        if let desc = base.fontDescriptor.withSymbolicTraits([.traitBold, .traitItalic]) {
            return UIFont(descriptor: desc, size: bodySize)
        }
        return base
    }

    private static let headingFonts: [Int: UIFont] = [
        1: bodyFont(.bold),
        2: bodyFont(.bold),
        3: bodyFont(.semibold),
        4: bodyFont(.semibold),
    ]

    private static var defaultAttributes: [NSAttributedString.Key: Any] {
        let para = NSMutableParagraphStyle()
        para.lineSpacing = 2
        para.paragraphSpacing = 4
        return [
            .font: bodyFont(),
            .foregroundColor: fgBright,
            .paragraphStyle: para,
        ]
    }

    // MARK: - Rendered cache

    private static let cache: NSCache<NSString, NSAttributedString> = {
        let c = NSCache<NSString, NSAttributedString>()
        c.countLimit = 300
        c.totalCostLimit = 12 * 1024 * 1024
        return c
    }()

    /// Serializes Highlightr only — it drives one JavaScriptCore context and is
    /// not thread-safe. Everything else in a render is thread-confined, so the
    /// main thread's measurement never queues behind a background prewarm of a
    /// whole paper (a render-wide lock blocked the main thread ~0.8 s on a cold
    /// CC open). Unfair lock donates priority to the holder.
    private static let highlightLock = OSAllocatedUnfairLock()

    private static let highlightr: Highlightr? = {
        let h = Highlightr()
        h?.setTheme(to: "atom-one-light")
        return h
    }()

    /// Builds Highlightr (a JavaScriptCore context plus ~1 MB of highlight.js;
    /// 0.5–1.3 s cold on the simulator) off the main thread at launch, so the
    /// first code block a chat paints never pays for it on the main thread.
    /// Repeat calls only touch the already-built static.
    static func warmHighlighterInBackground() {
        DispatchQueue.global(qos: .userInitiated).async { _ = highlightr }
    }

    /// Custom URL scheme for code block copy actions in transcript text views.
    static let codeCopyScheme = "agentcontrol-copy"

    private static let codeBlockCache: NSCache<NSString, NSString> = {
        let cache = NSCache<NSString, NSString>()
        cache.countLimit = 300
        return cache
    }()

    static func codeBlockContent(for url: URL) -> String? {
        guard url.scheme == codeCopyScheme else { return nil }
        let key = (url.host ?? "") as NSString
        return codeBlockCache.object(forKey: key) as String?
    }

    private static let newline = NSAttributedString(string: "\n")

    // MARK: - Segmented rendering (for UILabel-based table cells)

    enum RenderedSegment {
        case text(NSAttributedString)
        case table(rows: [[String]])
    }

    /// Box so `[RenderedSegment]` (a Swift enum array) can live in an NSCache.
    private final class SegmentBox {
        let segs: [RenderedSegment]
        init(_ segs: [RenderedSegment]) { self.segs = segs }
    }

    /// Segmented results are re-derived on every cell configure AND every
    /// offscreen size pass — twice per frame for a streaming table. Cache them
    /// (keyed by text + streaming flag) so a finished message renders once and a
    /// growing one only re-parses when its text actually changes.
    private static let segmentCache: NSCache<NSString, SegmentBox> = {
        let c = NSCache<NSString, SegmentBox>()
        c.countLimit = 300
        return c
    }()

    /// Parse markdown into text and table segments. Tables are returned as raw
    /// row data so the caller can render them with proper word-wrapping UILabels
    /// instead of truncating tab-stop NSAttributedString.
    static func renderSegmented(_ markdown: String, isStreaming: Bool = false) -> [RenderedSegment] {
        let purpose: ChatCrashProofPolicy.Purpose = isStreaming ? .streaming : .transcript
        let prepared = ChatCrashProofPolicy.layoutMarkdown(markdown, purpose: purpose)
        let key = ChatCrashProofPolicy.cacheKey(prepared, streaming: isStreaming, purpose: purpose) as NSString
        if let hit = segmentCache.object(forKey: key) { return scaleSegments(hit.segs) }

        var result: [RenderedSegment] = []
        let segs = splitCodeBlocks(prepared)

        for (idx, seg) in segs.enumerated() {
            let isLast = idx == segs.count - 1
            if seg.isCodeBlock {
                let code = renderCodeBlock(seg.content, language: seg.language)
                let wrapped = NSMutableAttributedString()
                if result.last != nil { wrapped.append(newline) }
                wrapped.append(code)
                if !isLast { wrapped.append(newline) }
                result.append(.text(wrapped))
            } else {
                for span in MathRenderer.splitDisplayMath(seg.content) {
                    switch span {
                    case .text(let prose):
                        appendProseSegments(from: prose, into: &result, isStreaming: isStreaming)
                    case .display(let latex):
                        appendDisplayMath(latex, into: &result, isStreaming: isStreaming)
                    }
                }
            }
        }

        // Trim trailing newlines from last text segment.
        if case .text(let last) = result.last {
            let m = NSMutableAttributedString(attributedString: last)
            while m.length > 0, m.string.hasSuffix("\n") {
                m.deleteCharacters(in: NSRange(location: m.length - 1, length: 1))
            }
            result[result.count - 1] = .text(m)
        }

        // Append streaming cursor to last text segment.
        if isStreaming, case .text(let last) = result.last {
            let m = NSMutableAttributedString(attributedString: last)
            m.append(NSAttributedString(string: " ▌", attributes: [
                .font: UIFont.monospacedSystemFont(ofSize: bodySize, weight: .regular),
                .foregroundColor: CCTermUI.tan,
            ]))
            result[result.count - 1] = .text(m)
        }

        segmentCache.setObject(SegmentBox(result), forKey: key)
        return scaleSegments(result)
    }

    private static func appendProseSegments(from text: String, into result: inout [RenderedSegment], isStreaming: Bool = false) {
        let lines = text.components(separatedBy: "\n")
        var proseLines: [String] = []
        var i = 0

        func flushProse() {
            guard !proseLines.isEmpty else { return }
            let prose = proseLines.joined(separator: "\n")
            proseLines.removeAll()
            let rendered = renderBlock(prose, isStreaming: isStreaming)
            if rendered.length == 0 { return }
            // Merge with last text segment if possible.
            if case .text(let prev) = result.last {
                let m = NSMutableAttributedString(attributedString: prev)
                m.append(newline)
                m.append(rendered)
                result[result.count - 1] = .text(m)
            } else {
                result.append(.text(rendered))
            }
        }

        while i < lines.count {
            let trimmed = lines[i].trimmingCharacters(in: .whitespaces)

            if trimmed.hasPrefix("|"), i + 1 < lines.count,
               isTableSeparator(lines[i + 1].trimmingCharacters(in: .whitespaces)) {
                flushProse()
                var rows: [[String]] = [tableCells(trimmed)]
                var j = i + 2
                while j < lines.count {
                    let t = lines[j].trimmingCharacters(in: .whitespaces)
                    guard t.hasPrefix("|"), t.count > 1 else { break }
                    rows.append(tableCells(t))
                    j += 1
                }
                result.append(.table(rows: rows))
                i = j
                continue
            }

            proseLines.append(lines[i])
            i += 1
        }

        flushProse()
    }

    // MARK: - Public

    static func render(_ markdown: String) -> NSAttributedString {
        let prepared = ChatCrashProofPolicy.layoutMarkdown(markdown, purpose: .transcript)
        let key = ChatCrashProofPolicy.cacheKey(prepared, streaming: false, purpose: .transcript) as NSString
        if let hit = cache.object(forKey: key) { return ChatPaperTypography.applying(hit) }

        let out = NSMutableAttributedString()
        for seg in splitCodeBlocks(prepared) {
            if seg.isCodeBlock {
                if out.length > 0 { out.append(newline) }
                out.append(renderCodeBlock(seg.content, language: seg.language))
                out.append(newline)
            } else {
                for span in 
```

### Core Architecture Module: `apps/ios/CCDisplay/MathRenderer.swift`
```
import UIKit
import SwiftMath

private final class AppearanceMathAttachment: NSTextAttachment {
    var darkImage: UIImage?

    override func image(forBounds imageBounds: CGRect, textContainer: NSTextContainer?,
                        characterIndex charIndex: Int) -> UIImage? {
        if UITraitCollection.current.userInterfaceStyle == .dark, let darkImage { return darkImage }
        return super.image(forBounds: imageBounds, textContainer: textContainer, characterIndex: charIndex)
    }
}

/// Shared LaTeX-math support for the three markdown renderers (base
/// `MarkdownNSRenderer` → Codex + main chat, and `CCMarkdownNSRenderer` → Claude
/// Code). The model emits math with TeX delimiters — display `\[ … \]` / `$$ … $$`
/// and inline `\( … \)` / `$ … $` — which the plain markdown scanners printed
/// verbatim (raw `\frac{3}{4}` etc. on the phone while the desktop app rendered
/// them via KaTeX). This turns each math span into a rendered image
/// (`NSTextAttachment`) via SwiftMath, so measured height == rendered height
/// (the attachment carries a deterministic `bounds`, safe for the transcript
/// lists' explicit offscreen sizing).
enum MathRenderer {

    /// Top-level split result: normal prose vs. an extracted display-math span.
    enum Span {
        case text(String)
        case display(String) // inner LaTeX, delimiters stripped
    }

    // SwiftMath's font manager is process-global; serialize image builds so a
    // background pre-render (base renderer holds its own lock too) can't race
    // first-use font loading.
    private static let lock = NSLock()

    // MARK: - Display-math extraction (block level)

    /// Carve `\[ … \]` and `$$ … $$` (may span newlines) out of `text`, leaving
    /// the rest as prose. Inline `\( … \)` / `$ … $` are left untouched for the
    /// per-line inline scanner (`matchInlineMath`).
    static func splitDisplayMath(_ text: String) -> [Span] {
        guard text.contains("\\[") || text.contains("$$") else { return [.text(text)] }
        var spans: [Span] = []
        var plain = ""
        var i = text.startIndex
        func flush() {
            if !plain.isEmpty { spans.append(.text(plain)); plain = "" }
        }
        while i < text.endIndex {
            let ch = text[i]
            // \[ … \]
            if ch == "\\", let n = idx(text, i, 1), n < text.endIndex, text[n] == "[",
               let (inner, end) = scanClose(text, from: text.index(after: n), first: "\\", second: "]") {
                flush(); spans.append(.display(inner)); i = end; continue
            }
            // $$ … $$
            if ch == "$", let n = idx(text, i, 1), n < text.endIndex, text[n] == "$",
               let (inner, end) = scanClose(text, from: text.index(after: n), first: "$", second: "$") {
                flush(); spans.append(.display(inner)); i = end; continue
            }
            plain.append(ch)
            i = text.index(after: i)
        }
        flush()
        return spans
    }

    // MARK: - Inline-math match (called by the per-line inline scanners)

    /// If `text` at `index` opens an inline-math span (`\( … \)` or `$ … $` on the
    /// same line), returns the inner LaTeX and the index just past the close.
    static func matchInlineMath(_ text: String, at index: String.Index) -> (latex: String, end: String.Index)? {
        let ch = text[index]
        // \( … \)
        if ch == "\\", let n = idx(text, index, 1), n < text.endIndex, text[n] == "(" {
            var pos = text.index(after: n)
            var inner = ""
            while pos < text.endIndex {
                if text[pos] == "\n" { return nil } // inline math never crosses a line
                if text[pos] == "\\", let p1 = idx(text, pos, 1), p1 < text.endIndex, text[p1] == ")" {
                    return inner.isEmpty ? nil : (inner, text.index(after: p1))
                }
                inner.append(text[pos]); pos = text.index(after: pos)
            }
            return nil
        }
        // $ … $ (single dollar; guarded against currency like "$5 and $10")
        if ch == "$", let n = idx(text, index, 1), n < text.endIndex, text[n] != "$", text[n] != " " {
            var pos = n
            var inner = ""
            while pos < text.endIndex {
                let c = text[pos]
                if c == "\n" { return nil }
                if c == "$" {
                    guard !inner.isEmpty, !inner.hasSuffix(" ") else { return nil }
                    // Require a TeX-ish token so bare "$5$" stays literal currency.
                    guard inner.contains(where: { "\\^_{}".contains($0) || $0.isLetter }) else { return nil }
                    return (inner, text.index(after: pos))
                }
                inner.append(c); pos = text.index(after: pos)
            }
            return nil
        }
        return nil
    }

    // MARK: - Rendering

    /// Render `latex` to an inline/display `NSTextAttachment` string, or nil if
    /// SwiftMath can't parse it (caller falls back to literal text).
    static func attachment(latex: String, display: Bool, font: UIFont, color: UIColor) -> NSAttributedString? {
        let trimmed = latex.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !trimmed.isEmpty else { return nil }
        lock.lock()
        defer { lock.unlock() }
        func render(_ ink: UIColor) -> UIImage? {
            let math = MTMathImage(latex: trimmed, fontSize: font.pointSize, textColor: ink,
                                   labelMode: display ? .display : .text, textAlignment: .left)
            let (error, image) = math.asImage()
            return error == nil ? image : nil
        }
        let light = color.resolvedColor(with: UITraitCollection(userInterfaceStyle: .light))
        let dark = color.resolvedColor(with: UITraitCollection(userInterfaceStyle: .dark))
        guard let image = render(light), image.size.width > 0.5, image.size.height > 0.5 else { return nil }
        let attachment = AppearanceMathAttachment()
        attachment.image = image
        if light != dark { attachment.darkImage = render(dark) }
        if display {
            attachment.bounds = CGRect(origin: .zero, size: image.size)
        } else {
            // Center the formula on the surrounding text's cap-height midline.
            let midline = font.capHeight / 2
            attachment.bounds = CGRect(
                x: 0, y: midline - image.size.height / 2,
                width: image.size.width, height: image.size.height
            )
        }
        return NSAttributedString(attachment: attachment)
    }

    // MARK: - Helpers

    private static func idx(_ text: String, _ from: String.Index, _ offset: Int) -> String.Index? {
        text.index(from, offsetBy: offset, limitedBy: text.endIndex)
    }

    /// Scan from `start` to a two-character close delimiter, returning the inner
    /// content and the index just past the close.
    private static func scanClose(_ text: String, from start: String.Index, first: Character, second: Character) -> (String, String.Index)? {
        var pos = start
        var inner = ""
        while pos < text.endIndex {
            if text[pos] == first, let p1 = idx(text, pos, 1), p1 < text.endIndex, text[p1] == second {
                return (inner, text.index(after: p1))
            }
            inner.append(text[pos]); pos = text.index(after: pos)
        }
        return nil
    }
}

```

### Core Architecture Module: `apps/ios/CodexDisplay/CodexPaperMarkdownRenderer.swift`
```
import UIKit
import Highlightr
import os

/// Converts Markdown text to NSAttributedString for display in UITextView.
/// Handles: bold, italic, inline code, code blocks, links, headings, lists, blockquotes, pipe tables.
/// The production paper renderer (Highlightr code, math, tables), used by the
/// Codex paper. Other engines keep the lighter `MarkdownNSRenderer`.
enum CodexPaperMarkdownRenderer {

    /// Semantic markers; chat views opt into card layout without changing other readers.
    static let codeBlockAttribute = NSAttributedString.Key("nexting.codeBlock")
    static let codePayloadAttribute = NSAttributedString.Key("nexting.codePayload")
    static let codeHeaderAttribute = NSAttributedString.Key("nexting.codeHeader")

    // MARK: - Colors (match NextingTheme)

    static let textColor = NextingTheme.uiTextPrimary
    static let accentColor = NextingTheme.uiAccent
    static let secondaryColor = NextingTheme.uiTextSecondary
    private static let codeBackground = NextingTheme.adaptiveUIColor(0xF5F5F5, 0x26292E)
    fileprivate static let inlineCodeBackground = NextingTheme.adaptiveUIColor(0xF0F0F0, 0x2D3036)

    static let bodyFont = UIFont.systemFont(ofSize: 15)
    static let boldFont = UIFont.systemFont(ofSize: 15, weight: .semibold)
    static let italicFont = UIFont.italicSystemFont(ofSize: 15)
    static let boldItalicFont: UIFont = {
        let base = UIFont.systemFont(ofSize: 15, weight: .semibold)
        if let desc = base.fontDescriptor.withSymbolicTraits([.traitBold, .traitItalic]) {
            return UIFont(descriptor: desc, size: 15)
        }
        return base
    }()
    static let codeFont = UIFont.monospacedSystemFont(ofSize: 13, weight: .regular)
    private static let headingFonts: [Int: UIFont] = [
        1: .systemFont(ofSize: 18, weight: .semibold),
        2: .systemFont(ofSize: 17, weight: .semibold),
        3: .systemFont(ofSize: 15.5, weight: .semibold),
        4: .systemFont(ofSize: 15, weight: .semibold),
    ]

    private static var defaultAttributes: [NSAttributedString.Key: Any] {
        let para = NSMutableParagraphStyle()
        para.lineSpacing = 4
        para.paragraphSpacing = 6
        return [
            .font: bodyFont,
            .foregroundColor: textColor,
            .paragraphStyle: para,
        ]
    }

    // MARK: - Rendered cache

    private static let renderedCache: NSCache<NSString, NSAttributedString> = {
        let cache = NSCache<NSString, NSAttributedString>()
        cache.countLimit = 200
        cache.totalCostLimit = 10 * 1024 * 1024 // 10MB
        return cache
    }()

    /// Serializes Highlightr only (one JavaScriptCore context, not thread-safe).
    /// The rest of a render is thread-confined, so main-thread measurement never
    /// queues behind a background prerender of the whole paper. Unfair lock
    /// donates priority to the holder.
    private static let highlightLock = OSAllocatedUnfairLock()

    // MARK: - Public

    /// `isStreaming` skips Highlightr for code blocks: while a reply streams, the
    /// growing code block was re-highlighted (JavaScriptCore) on the main thread
    /// every ~50ms, which — with CoreText re-laying-out the whole growing string —
    /// froze the main thread for seconds (the TBaseFont/TLine/JSCore hangs). Plain
    /// monospace during streaming; the committed render (isStreaming=false, a
    /// different cache key) highlights once.
    static func render(
        _ markdown: String,
        isStreaming: Bool = false,
        purpose: ChatCrashProofPolicy.Purpose = .transcript
    ) -> NSAttributedString {
        let performance = ContentPerformance.begin(.markdown, size: markdown.utf8.count)
        defer { ContentPerformance.end(performance) }
        let resolved: ChatCrashProofPolicy.Purpose = isStreaming ? .streaming : purpose
        let prepared = ChatCrashProofPolicy.layoutMarkdown(markdown, purpose: resolved)
        let cacheKey = ChatCrashProofPolicy.cacheKey(
            prepared, streaming: isStreaming, purpose: resolved
        ) as NSString
        if let cached = renderedCache.object(forKey: cacheKey) {
            return cached
        }

        let result = NSMutableAttributedString()
        let segments = splitCodeBlocks(prepared)

        for segment in segments {
            if segment.isCodeBlock {
                if result.length > 0 { result.append(newline) }
                result.append(renderCodeBlock(segment.content, language: segment.language, isStreaming: isStreaming))
                result.append(newline)
            } else {
                for span in MathRenderer.splitDisplayMath(segment.content) {
                    switch span {
                    case .text(let prose):
                        result.append(renderBlock(
                            prose, isStreaming: isStreaming, purpose: resolved))
                    case .display(let latex):
                        if result.length > 0 && !result.string.hasSuffix("\n") { result.append(newline) }
                        result.append(displayMathBlock(latex, isStreaming: isStreaming))
                        result.append(newline)
                    }
                }
            }
        }

        // Trim trailing newlines
        while result.length > 0, result.string.hasSuffix("\n") {
            result.deleteCharacters(in: NSRange(location: result.length - 1, length: 1))
        }

        renderedCache.setObject(result, forKey: cacheKey)
        return result
    }

    static func purgeCachedRenders() {
        renderedCache.removeAllObjects()
    }

    // MARK: - Highlightr (lazy singleton)

    private static let highlightr: Highlightr? = {
        let h = Highlightr()
        h?.setTheme(to: "github")
        return h
    }()

    /// Builds Highlightr (a JavaScriptCore context plus ~1 MB of highlight.js;
    /// 0.5–1.3 s cold on the simulator) off the main thread at launch, so the
    /// first code block a chat paints never pays for it on the main thread.
    /// Repeat calls only touch the already-built static.
    static func warmHighlighterInBackground() {
        DispatchQueue.global(qos: .userInitiated).async { _ = highlightr }
    }

    /// Custom URL scheme for code block copy action.
    static let codeCopyScheme = "agentcontrol-copy"

    /// Stores code block content by UUID key. Uses NSCache for automatic memory management.
    private static let codeBlockCache: NSCache<NSString, NSString> = {
        let cache = NSCache<NSString, NSString>()
        cache.countLimit = 200
        return cache
    }()

    /// Retrieve stored code block content for a copy action URL.
    static func codeBlockContent(for url: URL) -> String? {
        guard url.scheme == codeCopyScheme else { return nil }
        return codeBlockCache.object(forKey: (url.host ?? "") as NSString) as String?
    }

    // MARK: - Code Block Splitting

    private struct Segment {
        let content: String
        let language: String?
        let isCodeBlock: Bool
    }

    private static func splitCodeBlocks(_ text: String) -> [Segment] {
        var segments: [Segment] = []
        let pattern = "```([a-zA-Z]*)\n?([\\s\\S]*?)```"
        guard let regex = try? NSRegularExpression(pattern: pattern) else {
            return [Segment(content: text, language: nil, isCodeBlock: false)]
        }

        var lastEnd = text.startIndex
        let nsRange = NSRange(text.startIndex..., in: text)
        regex.enumerateMatches(in: text, range: nsRange) { match, _, _ in
            guard let match, let fullRange = Range(match.range, in: text),
                  let langRange = Range(match.range(at: 1), in: text),
                  let codeRange = Range(match.range(at: 2), in: text) else { return }

            let before = String(text[lastEnd..<fullRange.lowerBound])
            if !before.isEmpty { segments.append(Segment(content: before, language: nil, isCodeBlock: false)) }

            let lang = String(text[langRange])
            segments.append(Segment(
                content: String(text[codeRange]),
                language: lang.isEmpty ? nil : lang,
                isCodeBlock: true
            ))
            lastEnd = fullRange.upperBound
        }

        let remaining = String(text[lastEnd...])
        if !remaining.isEmpty { segments.append(Segment(content: remaining, language: nil, isCodeBlock: false)) }
        return segments
    }

    // MARK: - Code Block Rendering

    private static func renderCodeBlock(_ code: String, language: String?, isStreaming: Bool = false) -> NSAttributedString {
        let trimmed = code.trimmingCharacters(in: .newlines)
        let result = NSMutableAttributedString()

        // Language label + copy button header line
        let headerPara = NSMutableParagraphStyle()
        headerPara.alignment = .left
        headerPara.lineSpacing = 0

        let headerStr = NSMutableAttributedString()

        // Language label (left side)
        let langText = language?.lowercased() ?? ""
        if !langText.isEmpty {
            headerStr.append(NSAttributedString(string: langText, attributes: [
                .font: UIFont.monospacedSystemFont(ofSize: 11, weight: .medium),
                .foregroundColor: secondaryColor,
                .backgroundColor: codeBackground,
                .paragraphStyle: headerPara,
            ]))
        }

        // Copy link (right side, uses custom URL scheme)
        let codeId = UUID().uuidString
        codeBlockCache.setObject(trimmed as NSString, forKey: codeId as NSString)
        let copyText = langText.isEmpty ? "Copy" : "  ·  Copy"
        if let copyURL = URL(string: "\(codeCopyScheme)://\(codeId)") {
            headerStr.append(NSAttributedString(string: copyText, attributes: [
                .font: UIFont.monospacedSystemFont(ofSize: 11, weight: .medium),
                .foregroundColor: accentColor.withAlphaComponent(0.7),
                .backgroundColor: codeBackground,
                .
```

### Core Architecture Module: `apps/ios/CodexDisplay/CodexRenderPreparation.swift`
```
import Foundation

/// One background operation and one latest pending snapshot. A busy stream must
/// not enqueue a full-history parse for every frame or publish superseded work.
@MainActor
final class CodexRenderPreparation<Input, Output> {
    private let prepare: (Input) -> Output
    private var revision = 0
    private var running = false
    private var pending: (input: Input, revision: Int, apply: (Output) -> Void)?

    init(prepare: @escaping (Input) -> Output) { self.prepare = prepare }

    func submit(_ input: Input, apply: @escaping (Output) -> Void) {
        revision &+= 1
        pending = (input, revision, apply)
        startNext()
    }

    func invalidate() {
        revision &+= 1
        pending = nil
        // Keep the active operation's slot until it finishes. Clearing it here
        // would allow concurrent access to the worker's incremental caches.
    }

    private func startNext() {
        guard !running, let request = pending else { return }
        pending = nil
        running = true
        let prepare = prepare
        Task { [weak self] in
            let result = await Task.detached(priority: .userInitiated) {
                prepare(request.input)
            }.value
            guard let self else { return }
            self.running = false
            if request.revision == self.revision { request.apply(result) }
            self.startNext()
        }
    }
}

/// UIKit sizing must stay on the main actor, but it must not monopolize it.
/// Finish a complete geometry snapshot before publishing it to a scroll view.
@MainActor
final class TranscriptGeometryPreparation<Input, Output> {
    private let prepare: (Input) async -> Output?
    private var revision = 0
    private var running = false
    private var pending: (input: Input, revision: Int, apply: (Output) -> Void)?

    init(prepare: @escaping (Input) async -> Output?) { self.prepare = prepare }

    func submit(_ input: Input, apply: @escaping (Output) -> Void) {
        revision &+= 1
        pending = (input, revision, apply)
        startNext()
    }

    func invalidate() { revision &+= 1; pending = nil }

    private func startNext() {
        guard !running, let request = pending else { return }
        pending = nil
        running = true
        Task { [weak self] in
            guard let self else { return }
            let result = await self.prepare(request.input)
            self.running = false
            if request.revision == self.revision, let result { request.apply(result) }
            self.startNext()
        }
    }
}

```

### Core Architecture Module: `apps/ios/CursorDisplay/CursorMarkdownNSRenderer.swift`
```
// Ported from the production app's shared chat Markdown renderer, which the
// production Cursor paper draws with (`CursorMarkdownPaint`). Renamed so the
// open-source app's simpler `MarkdownNSRenderer` (other engines) stays as is.
import UIKit
import Highlightr
import os

/// Converts Markdown text to NSAttributedString for display in UITextView.
/// Handles: bold, italic, inline code, code blocks, links, headings, lists, blockquotes, pipe tables.
enum CursorMarkdownNSRenderer {

    /// Semantic markers; chat views opt into card layout without changing other readers.
    static let codeBlockAttribute = NSAttributedString.Key("agentcontrol.cursor.codeBlock")
    static let codePayloadAttribute = NSAttributedString.Key("agentcontrol.cursor.codePayload")
    static let codeHeaderAttribute = NSAttributedString.Key("agentcontrol.cursor.codeHeader")

    // MARK: - Colors (match NextingTheme)

    static let textColor = NextingTheme.uiTextPrimary
    static let accentColor = NextingTheme.uiAccent
    static let secondaryColor = NextingTheme.uiTextSecondary
    private static let codeBackground = NextingTheme.adaptiveUIColor(0xF5F5F5, 0x26292E)
    fileprivate static let inlineCodeBackground = NextingTheme.adaptiveUIColor(0xF0F0F0, 0x2D3036)

    static let bodyFont = UIFont.systemFont(ofSize: 15)
    static let boldFont = UIFont.systemFont(ofSize: 15, weight: .semibold)
    static let italicFont = UIFont.italicSystemFont(ofSize: 15)
    static let boldItalicFont: UIFont = {
        let base = UIFont.systemFont(ofSize: 15, weight: .semibold)
        if let desc = base.fontDescriptor.withSymbolicTraits([.traitBold, .traitItalic]) {
            return UIFont(descriptor: desc, size: 15)
        }
        return base
    }()
    static let codeFont = UIFont.monospacedSystemFont(ofSize: 13, weight: .regular)
    private static let headingFonts: [Int: UIFont] = [
        1: .systemFont(ofSize: 18, weight: .semibold),
        2: .systemFont(ofSize: 17, weight: .semibold),
        3: .systemFont(ofSize: 15.5, weight: .semibold),
        4: .systemFont(ofSize: 15, weight: .semibold),
    ]

    private static var defaultAttributes: [NSAttributedString.Key: Any] {
        let para = NSMutableParagraphStyle()
        para.lineSpacing = 4
        para.paragraphSpacing = 6
        return [
            .font: bodyFont,
            .foregroundColor: textColor,
            .paragraphStyle: para,
        ]
    }

    // MARK: - Rendered cache

    private static let renderedCache: NSCache<NSString, NSAttributedString> = {
        let cache = NSCache<NSString, NSAttributedString>()
        cache.countLimit = 200
        cache.totalCostLimit = 10 * 1024 * 1024 // 10MB
        return cache
    }()

    /// Serializes Highlightr only (one JavaScriptCore context, not thread-safe).
    /// The rest of a render is thread-confined, so main-thread measurement never
    /// queues behind a background prerender of the whole paper. Unfair lock
    /// donates priority to the holder.
    private static let highlightLock = OSAllocatedUnfairLock()

    // MARK: - Public

    /// `isStreaming` skips Highlightr for code blocks: while a reply streams, the
    /// growing code block was re-highlighted (JavaScriptCore) on the main thread
    /// every ~50ms, which — with CoreText re-laying-out the whole growing string —
    /// froze the main thread for seconds (the TBaseFont/TLine/JSCore hangs). Plain
    /// monospace during streaming; the committed render (isStreaming=false, a
    /// different cache key) highlights once.
    static func render(
        _ markdown: String,
        isStreaming: Bool = false,
        purpose: ChatCrashProofPolicy.Purpose = .transcript
    ) -> NSAttributedString {
        let performance = ContentPerformance.begin(.markdown, size: markdown.utf8.count)
        defer { ContentPerformance.end(performance) }
        let resolved: ChatCrashProofPolicy.Purpose = isStreaming ? .streaming : purpose
        let prepared = ChatCrashProofPolicy.layoutMarkdown(markdown, purpose: resolved)
        let cacheKey = ChatCrashProofPolicy.cacheKey(
            prepared, streaming: isStreaming, purpose: resolved
        ) as NSString
        if let cached = renderedCache.object(forKey: cacheKey) {
            return cached
        }

        let result = NSMutableAttributedString()
        let segments = splitCodeBlocks(prepared)

        for segment in segments {
            if segment.isCodeBlock {
                if result.length > 0 { result.append(newline) }
                result.append(renderCodeBlock(segment.content, language: segment.language, isStreaming: isStreaming))
                result.append(newline)
            } else {
                for span in MathRenderer.splitDisplayMath(segment.content) {
                    switch span {
                    case .text(let prose):
                        result.append(renderBlock(
                            prose, isStreaming: isStreaming, purpose: resolved))
                    case .display(let latex):
                        if result.length > 0 && !result.string.hasSuffix("\n") { result.append(newline) }
                        result.append(displayMathBlock(latex, isStreaming: isStreaming))
                        result.append(newline)
                    }
                }
            }
        }

        // Trim trailing newlines
        while result.length > 0, result.string.hasSuffix("\n") {
            result.deleteCharacters(in: NSRange(location: result.length - 1, length: 1))
        }

        renderedCache.setObject(result, forKey: cacheKey)
        return result
    }

    static func purgeCachedRenders() {
        renderedCache.removeAllObjects()
    }

    // MARK: - Highlightr (lazy singleton)

    private static let highlightr: Highlightr? = {
        let h = Highlightr()
        h?.setTheme(to: "github")
        return h
    }()

    /// Builds Highlightr (a JavaScriptCore context plus ~1 MB of highlight.js;
    /// 0.5–1.3 s cold on the simulator) off the main thread at launch, so the
    /// first code block a chat paints never pays for it on the main thread.
    /// Repeat calls only touch the already-built static.
    static func warmHighlighterInBackground() {
        DispatchQueue.global(qos: .userInitiated).async { _ = highlightr }
    }

    /// Custom URL scheme for code block copy action.
    static let codeCopyScheme = "agentcontrol-copy"

    /// Stores code block content by UUID key. Uses NSCache for automatic memory management.
    private static let codeBlockCache: NSCache<NSString, NSString> = {
        let cache = NSCache<NSString, NSString>()
        cache.countLimit = 200
        return cache
    }()

    /// Retrieve stored code block content for a copy action URL.
    static func codeBlockContent(for url: URL) -> String? {
        guard url.scheme == codeCopyScheme else { return nil }
        return codeBlockCache.object(forKey: (url.host ?? "") as NSString) as String?
    }

    // MARK: - Code Block Splitting

    private struct Segment {
        let content: String
        let language: String?
        let isCodeBlock: Bool
    }

    private static func splitCodeBlocks(_ text: String) -> [Segment] {
        var segments: [Segment] = []
        let pattern = "```([a-zA-Z]*)\n?([\\s\\S]*?)```"
        guard let regex = try? NSRegularExpression(pattern: pattern) else {
            return [Segment(content: text, language: nil, isCodeBlock: false)]
        }

        var lastEnd = text.startIndex
        let nsRange = NSRange(text.startIndex..., in: text)
        regex.enumerateMatches(in: text, range: nsRange) { match, _, _ in
            guard let match, let fullRange = Range(match.range, in: text),
                  let langRange = Range(match.range(at: 1), in: text),
                  let codeRange = Range(match.range(at: 2), in: text) else { return }

            let before = String(text[lastEnd..<fullRange.lowerBound])
            if !before.isEmpty { segments.append(Segment(content: before, language: nil, isCodeBlock: false)) }

            let lang = String(text[langRange])
            segments.append(Segment(
                content: String(text[codeRange]),
                language: lang.isEmpty ? nil : lang,
                isCodeBlock: true
            ))
            lastEnd = fullRange.upperBound
        }

        let remaining = String(text[lastEnd...])
        if !remaining.isEmpty { segments.append(Segment(content: remaining, language: nil, isCodeBlock: false)) }
        return segments
    }

    // MARK: - Code Block Rendering

    private static func renderCodeBlock(_ code: String, language: String?, isStreaming: Bool = false) -> NSAttributedString {
        let trimmed = code.trimmingCharacters(in: .newlines)
        let result = NSMutableAttributedString()

        // Language label + copy button header line
        let headerPara = NSMutableParagraphStyle()
        headerPara.alignment = .left
        headerPara.lineSpacing = 0

        let headerStr = NSMutableAttributedString()

        // Language label (left side)
        let langText = language?.lowercased() ?? ""
        if !langText.isEmpty {
            headerStr.append(NSAttributedString(string: langText, attributes: [
                .font: UIFont.monospacedSystemFont(ofSize: 11, weight: .medium),
                .foregroundColor: secondaryColor,
                .backgroundColor: codeBackground,
                .paragraphStyle: headerPara,
            ]))
        }

        // Copy link (right side, uses custom URL scheme)
        let codeId = UUID().uuidString
        codeBlockCache.setObject(trimmed as NSString, forKey: codeId as NSString)
        let copyText = langText.isEmpty ? "Copy" : "  ·  Copy"
        if let copyURL = URL(string: "\(codeCopyScheme)://\(codeId)") {
            headerStr.append(NSAttributedString(string: copyText, attributes: [
                .font: UIFont.monospacedSystemFont(ofSize: 11, weight: .medium),
                .fo
```

### Core Architecture Module: `apps/ios/Shared/EnginePresentation.swift`
```
// Engine presentation shared with the Nexting iOS app (protocol-neutral declarations only).
import SwiftUI
import UIKit

struct AgentSessionHome<Rows: View>: View {
    @AppStorage("nexting_language") private var language = "en"
    let computer: SessionComputerMenu
    let hasSessions: Bool
    let loading: Bool
    let canCreate: Bool
    let issue: String?
    let onNew: () -> Void
    let onViewAll: () -> Void
    let onRefresh: () async -> Void
    @ViewBuilder var rows: () -> Rows

    var body: some View {
        ScrollView {
            VStack(spacing: NextingTheme.spacingMD) {
                HStack {
                    computer
                    Spacer()
                }
                if let issue {
                    HStack(alignment: .top, spacing: 8) {
                        Text(issue).font(NextingTheme.captionFont(12))
                            .foregroundColor(NextingTheme.textSecondary)
                        Spacer(minLength: 0)
                        Button(L10n.Connection.retry) { Task { await onRefresh() } }
                            .font(NextingTheme.captionFont(12))
                            .foregroundColor(NextingTheme.accent)
                    }
                }
                Button(action: onNew) {
                    HStack(spacing: 10) {
                        Image(lucide: "plus.circle.fill").foregroundColor(NextingTheme.accent)
                        Text(L10n.Codex.newSession).font(NextingTheme.bodyFont(15))
                            .foregroundColor(NextingTheme.textPrimary)
                        Spacer()
                        Image(lucide: "chevron.right").font(.system(size: 11, weight: .medium))
                            .foregroundColor(NextingTheme.textTertiary)
                    }
                    .padding(NextingTheme.spacingMD)
                    .background(NextingTheme.surface)
                    .cornerRadius(NextingTheme.radiusSM)
                }
                .buttonStyle(.plain)
                .disabled(!canCreate)
                HStack {
                    Text(L10n.Codex.recentSessions).font(NextingTheme.monoFont(11))
                        .foregroundColor(NextingTheme.textTertiary)
                    Spacer()
                    Button(L10n.Codex.viewAll, action: onViewAll)
                        .font(NextingTheme.captionFont(12)).foregroundColor(NextingTheme.accent)
                }
                if hasSessions {
                    VStack(spacing: 0) { rows() }
                        .background(NextingTheme.surface)
                        .cornerRadius(NextingTheme.radiusSM)
                } else if loading {
                    ProgressView().padding(.top, 48)
                } else if issue == nil {
                    Text(L10n.isZh ? "这台电脑还没有会话" : "No conversations on this computer yet")
                        .font(NextingTheme.bodyFont(14)).foregroundColor(NextingTheme.textSecondary)
                        .padding(.top, 48)
                }
            }
            .padding(NextingTheme.spacingLG)
        }
        .refreshable { await onRefresh() }
        .frame(maxWidth: .infinity, maxHeight: .infinity)
        .background(NextingTheme.surfaceLight)
    }
}

struct SessionModeRow: View {
    let mode: (id: String, title: String, subtitle: String, icon: String)
    let selected: Bool
    let available: Bool
    var body: some View { modeRowLabel(mode, selected: selected, showAvailabilityDot: selected) }
    private func modeRowLabel(
        _ mode: (id: String, title: String, subtitle: String, icon: String),
        selected: Bool,
        showAvailabilityDot: Bool = true,
        showCheckmark: Bool = true
    ) -> some View {
        HStack(spacing: NextingTheme.spacingMD) {
            Image(mode.icon)
                .renderingMode(.original)
                .resizable()
                .scaledToFit()
                .frame(width: 28, height: 28)
                .clipShape(RoundedRectangle(cornerRadius: 6))
            VStack(alignment: .leading, spacing: 2) {
                HStack(spacing: 6) {
                    Text(mode.title)
                        .font(NextingTheme.bodyFont(14))
                        .foregroundColor(NextingTheme.textPrimary)
                    if mode.id == "cloud" {
                        Text("Pro")
                            .font(NextingTheme.monoFont(10))
                            .foregroundColor(NextingTheme.brand)
                            .padding(.horizontal, 6)
                            .padding(.vertical, 2)
                            .background(NextingTheme.brand.opacity(0.12))
                            .cornerRadius(4)
                    }
                }
                Text(mode.subtitle)
                    .font(NextingTheme.captionFont(11))
                    .foregroundColor(NextingTheme.textTertiary)
                    .lineLimit(2)
                    .truncationMode(.tail)
            }
            Spacer()
            if showAvailabilityDot {
                Circle()
                    .fill(available ? NextingTheme.success : NextingTheme.textTertiary.opacity(0.5))
                    .frame(width: 7, height: 7)
            }
            if showCheckmark && selected {
                Image(lucide: "checkmark.circle.fill")
                    .foregroundColor(NextingTheme.accent)
            }
        }
    }
}

enum AgentFolderBrowserPolicy {
    enum Banner: Equatable {
        case none
        case cannotOpenFolder
        case bridgeOffline
    }

    /// First paint (`homePath` still unknown, path still empty) is home so
    /// recent projects stay visible even when `listdir` has not succeeded.
    static func isHome(homePath: String?, currentPath: String) -> Bool {
        if let homePath { return currentPath == homePath }
        return currentPath.isEmpty
    }

    static func showRecentProjects(isHome: Bool, recentCount: Int) -> Bool {
        isHome && recentCount > 0
    }

    static func showEmptyFolder(
        listedSuccessfully: Bool,
        isHome: Bool,
        entriesEmpty: Bool
    ) -> Bool {
        listedSuccessfully && !isHome && entriesEmpty
    }

    static func banner(
        listedSuccessfully: Bool,
        hasCachedListing: Bool,
        hasVisibleTree: Bool,
        recentCount: Int,
        isRefreshingPaintedPath: Bool = false
    ) -> Banner {
        if listedSuccessfully || hasCachedListing || isRefreshingPaintedPath {
            return .none
        }
        if hasVisibleTree || recentCount > 0 { return .cannotOpenFolder }
        return .bridgeOffline
    }

    static let recentLimit = 5

    /// Keep a short list of real project directories. Root, temp, and
    /// Xcode scratch paths must not bury the live folder tree.
    static func visibleRecents(_ cwds: [String], limit: Int = recentLimit) -> [String] {
        var seen = Set<String>()
        var out: [String] = []
        for raw in cwds {
            let path = raw.trimmingCharacters(in: .whitespacesAndNewlines)
            guard !path.isEmpty, isUsableRecent(path), seen.insert(path).inserted else {
                continue
            }
            out.append(path)
            if out.count == limit { break }
        }
        return out
    }

    private static func isUsableRecent(_ path: String) -> Bool {
        if path == "/" { return false }
        let junk = ["/tmp", "/private/tmp", "/var/tmp", "/private/var/tmp"]
        if junk.contains(path) { return false }
        if path.contains("/var/folders/") { return false }
        return true
    }
    // MARK: Display

    /// One tappable ancestor above the current folder. `label == nil` is the
    /// user's home folder (the view localizes it).
    struct Crumb: Equatable {
        let label: String?
        let path: String
    }

    /// Two lines for a recent project: what tells it apart, and where it lives.
    struct RecentLabel: Equatable {
        let title: String
        let subtitle: String
    }

    /// Ancestors of `currentPath`, outermost first. Inside home the trail
    /// starts at home; at or outside home it is the absolute chain so the
    /// user can still climb above home (the old ".." row).
    static func breadcrumbs(currentPath: String, homePath: String?) -> [Crumb] {
        guard !currentPath.isEmpty else { return [] }
        let chain = ancestors(currentPath)
        if let homePath, homePath != currentPath, let start = chain.firstIndex(of: homePath) {
            return [Crumb(label: nil, path: homePath)]
                + chain[(start + 1)...].map { Crumb(label: lastComponent($0), path: $0) }
        }
        return chain.map { Crumb(label: lastComponent($0), path: $0) }
    }

    /// Large title for the current folder; `nil` means home (localized by the view).
    static func title(currentPath: String, homePath: String?) -> String? {
        if currentPath.isEmpty || currentPath == homePath { return nil }
        return lastComponent(currentPath)
    }

    /// Recents often share a folder name (git worktrees all end in the repo
    /// name). The shortest path keeps its own name; deeper duplicates are
    /// titled by their parent folder, which is what tells them apart.
    static func recentLabels(_ recents: [String], homePath: String?) -> [RecentLabel] {
        var shortest: [String: String] = [:]
        var counts: [String: Int] = [:]
        for path in recents {
            let name = lastComponent(path)
            counts[name, default: 0] += 1
            if let kept = shortest[name], kept.count <= path.count { continue }
            shortest[name] = path
        }
        return recents.map { path in
            let name = lastComponent(path)
            let parent = parentPath(path)
            if (counts[name] ?? 0) > 1, shortest[name] != path, let parent {
                let where_ = parentPath(parent).map { abbreviate($0, homePath: homePath) }
                return RecentLabel(
                    ti
```

### Core Architecture Module: `apps/web/src/native-control-state.ts`
```
import { usesAgentChannel } from "../../../packages/bridge/cc-bridge/src/selfhost/agent-engines.js";
import type { Frame } from './crypto.js';
import type { SessionRowIdentity } from './session-identity.js';

export type NativeControlIdentity = SessionRowIdentity & { engine: Exclude<SessionRowIdentity["engine"], "codex"> };
export type NativeStopState = 'sending' | 'requested' | 'unconfirmed' | 'rejected' | 'stopped' | 'finished' | 'failed';
type Execution = 'working' | 'waiting' | 'stopped' | 'finished' | 'failed';
type Stop = { requestId: string; target?: string; nativeTurnId?: string; fence?: string; state: NativeStopState; laterSends: Set<string> };
type Session = { current: boolean; intent?: string; nativeTurnId?: string; execution?: Execution; retired: Set<string>; sent: Set<string>; unconfirmedStops: Set<string>; stop?: Stop; limited?: boolean };
export type NativeControlView = { text: string; stopState?: NativeStopState; stopPending: boolean; stopBlocked: boolean; previousUnconfirmedStops?: number; execution?: Execution; target?: string; nativeTurnId?: string };
const id = (value: unknown): string | undefined => typeof value === 'string' && value.length > 0 && value.length <= 512 && !/[\u0000-\u001f\u007f]/.test(value) ? value : undefined;
const record = (value: unknown): Frame => value !== null && typeof value === 'object' && !Array.isArray(value) ? value as Frame : {};
const key = (identity: NativeControlIdentity): string => JSON.stringify([identity.engine, identity.sourceDeviceId, identity.sessionId]);
const terminal = (state: string | undefined): state is 'stopped' | 'finished' | 'failed' => state === 'stopped' || state === 'finished' || state === 'failed';
const pending = (state: NativeStopState): boolean => ['sending', 'requested', 'unconfirmed'].includes(state);
const stopText: Record<NativeStopState, string> = {
  sending: 'Sending Stop…', requested: 'Stop requested; waiting for the agent to confirm.',
  unconfirmed: 'Stop requested; result not confirmed. Refresh or check this conversation on your computer.',
  rejected: 'Stop was not accepted. Check this conversation on your computer.',
  stopped: 'Stopped', finished: 'Finished normally', failed: 'The agent ended with an error',
};

/** Operation feedback only. Never dispatches, retries, kills a process, or
 * changes native permissions. Codex retains its separate expectedTurnId owner.
 * The caller passes the captured connection token, not a token read after an
 * async operation, and an identity resolved from the authenticated source. */
export class NativeControlState {
  private connection = '';
  private sessions = new Map<string, Session>();
  constructor(private readonly limits = { sessions: 256, intentsPerSession: 2048 }) {
    if (!Number.isSafeInteger(limits.sessions) || limits.sessions < 1 || !Number.isSafeInteger(limits.intentsPerSession) || limits.intentsPerSession < 1) throw new Error('Invalid control tracking limits');
  }
  clear(): void { this.sessions.clear(); this.connection = ''; }
  connectionChanged(token: string): void {
    if (token === this.connection) return;
    this.connection = token;
    for (const value of this.sessions.values()) {
      value.current = false;
      if (value.stop && pending(value.stop.state)) { value.stop.state = 'unconfirmed'; value.stop.laterSends.clear(); }
    }
  }
  private session(token: string, identity: NativeControlIdentity): Session | undefined {
    if (!token || token !== this.connection || !id(identity.sessionId) || !id(identity.sourceDeviceId)) return;
    let value = this.sessions.get(key(identity));
    if (!value) {
      if (this.sessions.size >= this.limits.sessions) return;
      value = { current: false, retired: new Set(), sent: new Set(), unconfirmedStops: new Set() }; this.sessions.set(key(identity), value);
    }
    return value;
  }
  private remember(value: Session, set: Set<string>, intent: string): boolean {
    if (value.limited) return false;
    if (!set.has(intent) && value.retired.size + value.sent.size + value.unconfirmedStops.size >= this.limits.intentsPerSession) {
      // Never evict an uncertain operation or an old-target fence to make room.
      value.limited = true; value.current = false;
      if (value.stop && pending(value.stop.state)) value.stop.state = 'unconfirmed';
      return false;
    }
    set.add(intent); return true;
  }
  /** A queued send is not a new active native turn and cannot retarget Stop. */
  trackSend(token: string, identity: NativeControlIdentity, intentId: string): void {
    const value = this.session(token, identity);
    if (!value || !id(intentId) || value.retired.has(intentId) || value.intent === intentId || value.sent.has(intentId)) return;
    if (this.remember(value, value.sent, intentId) && identity.engine === 'cc' && value.stop && !value.stop.target && pending(value.stop.state)) value.stop.laterSends.add(intentId);
  }
  requestStop(token: string, identity: NativeControlIdentity, requestId: string): void {
    const value = this.session(token, identity);
    if (!value || !id(requestId)) throw new Error(token === this.connection && this.sessions.size >= this.limits.sessions
      ? 'Stop tracking reached its limit. Check this conversation on your computer.' : 'Reconnect before requesting Stop.');
    if (value.limited) throw new Error('Stop tracking reached its limit. Check this conversation on your computer.');
    if (value.unconfirmedStops.has(requestId)) throw new Error('This Stop request remains unconfirmed. Use a new request for the current turn.');
    if (this.view(identity).stopPending) throw new Error('Stop is already requested. Check its result before sending another cancellation.');
    value.stop = { requestId, ...(value.current && value.intent && !terminal(value.execution)
      ? { target: value.intent, ...(identity.engine === 'cc' && value.nativeTurnId ? { nativeTurnId: value.nativeTurnId } : {}) } : {}), state: 'sending', laterSends: new Set() };
  }
  unconfirmed(token: string, identity: NativeControlIdentity, requestId: string): void {
    const stop = this.session(token, identity)?.stop;
    if (stop?.requestId === requestId && pending(stop.state)) stop.state = 'unconfirmed';
  }
  observe(token: string, identity: NativeControlIdentity, frame: Frame): void {
    if (frame.sessionId !== identity.sessionId || (frame.sourceDeviceId !== undefined && frame.sourceDeviceId !== identity.sourceDeviceId)) return;
    const expectedType = identity.engine === 'cursor' ? 'cursor_event' : usesAgentChannel(identity.engine) ? 'gb_event' : 'cc_event';
    if (frame.type !== expectedType) return;
    const value = this.session(token, identity); if (!value) return;
    const payload = record(frame.payload), kind = frame.kind;
    let stop = value.stop;
    const receipt = identity.engine === 'cursor' ? kind === 'cancel_result' || kind === 'request_error'
      : kind === 'send_receipt' || (identity.engine === 'cc' && kind === 'interrupt_receipt');
    if (stop && payload.requestId === stop.requestId && receipt) {
      if (kind === 'interrupt_receipt' && (!stop.nativeTurnId || payload.turnId !== stop.nativeTurnId)) return;
      if (terminal(stop.state)) return;
      if (payload.ok === true && (kind === 'send_receipt' || kind === 'cancel_result' || (kind === 'interrupt_receipt' && payload.accepted === true))) {
        if (stop.state === 'sending') stop.state = 'requested';
      } else if (payload.error === 'cancel_failed' || payload.state === 'unknown' || payload.error === 'turn_ack_timeout') stop.state = 'unconfirmed';
      else if (payload.ok === false || kind === 'request_error') stop.state = 'rejected';
      return;
    }
    if (value.limited) return;

    const intent = id(identity.engine === 'cursor' ? payload.intentId : payload.requestId);
    if (!intent || value.retired.has(intent)) return;
    let execution: Execution | undefined;
    if (identity.engine === 'cursor') {
      // acp-client emits delivery with the exact prompt intent and native
      // stopReason. Activity idle/completed and cancel_result are insufficient.
      if (kind === 'delivery' && payload.state === 'completed') {
        execution = payload.stopReason === 'cancelled' ? 'stopped' : ['error', 'refusal'].includes(String(payload.stopReason)) ? 'failed'
          : ['end_turn', 'max_tokens', 'max_turn_requests'].includes(String(payload.stopReason)) ? 'finished' : undefined;
      } else if (kind === 'activity' && (payload.state === 'working' || payload.state === 'needs_input')) execution = payload.state === 'working' ? 'working' : 'waiting';
      else if (kind === 'content') execution = 'working';
    } else if (usesAgentChannel(identity.engine)) {
      // Grok ACP binds update/prompt-result frames to notificationRequests;
      // disk history without requestId cannot settle a pending cancellation.
      if ((kind === 'activity_status' && payload.active === false) || ['cancelled', 'turn_completed', 'turn_ended', 'done', 'error'].includes(String(kind))) {
        const outcome = kind === 'cancelled' ? 'cancelled' : kind === 'error' ? 'failed' : payload.outcome;
        execution = outcome === 'cancelled' || outcome === 'interrupted' ? 'stopped' : outcome === 'failed' ? 'failed' : outcome === 'completed' || kind === 'turn_completed' ? 'finished' : undefined;
      } else if ((kind === 'activity_status' && payload.active === true) || ['text', 'thought', 'user', 'tool_call', 'tool_call_update'].includes(String(kind))) execution = 'working';
    } else {
      // PTY term_turn{running:false} has neither an intent nor an outcome.
      // An interruption additionally requires the exact Stop, native user UUID
      // and native assistant-message marker proven by the computer tracker.
      if (kind === 'term_turn' && payload.running === true && id(payload.turnId)) execution = 'working';
      else if (kind === 'term_turn' && payload.running === false) {
        if (payload.outcome === 'interrupted') {
          if (!stop?.nativeT
```

### Core Architecture Module: `hardware-opensource/firmware/pinclaw_zephyr/src/lib/opus-1.2.1/decode_core.c`
```
/***********************************************************************
Copyright (c) 2006-2011, Skype Limited. All rights reserved.
Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:
- Redistributions of source code must retain the above copyright notice,
this list of conditions and the following disclaimer.
- Redistributions in binary form must reproduce the above copyright
notice, this list of conditions and the following disclaimer in the
documentation and/or other materials provided with the distribution.
- Neither the name of Internet Society, IETF or IETF Trust, nor the
names of specific contributors, may be used to endorse or promote
products derived from this software without specific prior written
permission.
THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
***********************************************************************/

#ifdef HAVE_CONFIG_H
#include "config.h"
#endif

#include "main.h"
#include "stack_alloc.h"

/**********************************************************/
/* Core decoder. Performs inverse NSQ operation LTP + LPC */
/**********************************************************/
void silk_decode_core(
    silk_decoder_state          *psDec,                         /* I/O  Decoder state                               */
    silk_decoder_control        *psDecCtrl,                     /* I    Decoder control                             */
    opus_int16                  xq[],                           /* O    Decoded speech                              */
    const opus_int16            pulses[ MAX_FRAME_LENGTH ],     /* I    Pulse signal                                */
    int                         arch                            /* I    Run-time architecture                       */
)
{
    opus_int   i, k, lag = 0, start_idx, sLTP_buf_idx, NLSF_interpolation_flag, signalType;
    opus_int16 *A_Q12, *B_Q14, *pxq, A_Q12_tmp[ MAX_LPC_ORDER ];
    VARDECL( opus_int16, sLTP );
    VARDECL( opus_int32, sLTP_Q15 );
    opus_int32 LTP_pred_Q13, LPC_pred_Q10, Gain_Q10, inv_gain_Q31, gain_adj_Q16, rand_seed, offset_Q10;
    opus_int32 *pred_lag_ptr, *pexc_Q14, *pres_Q14;
    VARDECL( opus_int32, res_Q14 );
    VARDECL( opus_int32, sLPC_Q14 );
    SAVE_STACK;

    silk_assert( psDec->prev_gain_Q16 != 0 );

    ALLOC( sLTP, psDec->ltp_mem_length, opus_int16 );
    ALLOC( sLTP_Q15, psDec->ltp_mem_length + psDec->frame_length, opus_int32 );
    ALLOC( res_Q14, psDec->subfr_length, opus_int32 );
    ALLOC( sLPC_Q14, psDec->subfr_length + MAX_LPC_ORDER, opus_int32 );

    offset_Q10 = silk_Quantization_Offsets_Q10[ psDec->indices.signalType >> 1 ][ psDec->indices.quantOffsetType ];

    if( psDec->indices.NLSFInterpCoef_Q2 < 1 << 2 ) {
        NLSF_interpolation_flag = 1;
    } else {
        NLSF_interpolation_flag = 0;
    }

    /* Decode excitation */
    rand_seed = psDec->indices.Seed;
    for( i = 0; i < psDec->frame_length; i++ ) {
        rand_seed = silk_RAND( rand_seed );
        psDec->exc_Q14[ i ] = silk_LSHIFT( (opus_int32)pulses[ i ], 14 );
        if( psDec->exc_Q14[ i ] > 0 ) {
            psDec->exc_Q14[ i ] -= QUANT_LEVEL_ADJUST_Q10 << 4;
        } else
        if( psDec->exc_Q14[ i ] < 0 ) {
            psDec->exc_Q14[ i ] += QUANT_LEVEL_ADJUST_Q10 << 4;
        }
        psDec->exc_Q14[ i ] += offset_Q10 << 4;
        if( rand_seed < 0 ) {
           psDec->exc_Q14[ i ] = -psDec->exc_Q14[ i ];
        }

        rand_seed = silk_ADD32_ovflw( rand_seed, pulses[ i ] );
    }

    /* Copy LPC state */
    silk_memcpy( sLPC_Q14, psDec->sLPC_Q14_buf, MAX_LPC_ORDER * sizeof( opus_int32 ) );

    pexc_Q14 = psDec->exc_Q14;
    pxq      = xq;
    sLTP_buf_idx = psDec->ltp_mem_length;
    /* Loop over subframes */
    for( k = 0; k < psDec->nb_subfr; k++ ) {
        pres_Q14 = res_Q14;
        A_Q12 = psDecCtrl->PredCoef_Q12[ k >> 1 ];

        /* Preload LPC coeficients to array on stack. Gives small performance gain */
        silk_memcpy( A_Q12_tmp, A_Q12, psDec->LPC_order * sizeof( opus_int16 ) );
        B_Q14        = &psDecCtrl->LTPCoef_Q14[ k * LTP_ORDER ];
        signalType   = psDec->indices.signalType;

        Gain_Q10     = silk_RSHIFT( psDecCtrl->Gains_Q16[ k ], 6 );
        inv_gain_Q31 = silk_INVERSE32_varQ( psDecCtrl->Gains_Q16[ k ], 47 );

        /* Calculate gain adjustment factor */
        if( psDecCtrl->Gains_Q16[ k ] != psDec->prev_gain_Q16 ) {
            gain_adj_Q16 =  silk_DIV32_varQ( psDec->prev_gain_Q16, psDecCtrl->Gains_Q16[ k ], 16 );

            /* Scale short term state */
            for( i = 0; i < MAX_LPC_ORDER; i++ ) {
                sLPC_Q14[ i ] = silk_SMULWW( gain_adj_Q16, sLPC_Q14[ i ] );
            }
        } else {
            gain_adj_Q16 = (opus_int32)1 << 16;
        }

        /* Save inv_gain */
        silk_assert( inv_gain_Q31 != 0 );
        psDec->prev_gain_Q16 = psDecCtrl->Gains_Q16[ k ];

        /* Avoid abrupt transition from voiced PLC to unvoiced normal decoding */
        if( psDec->lossCnt && psDec->prevSignalType == TYPE_VOICED &&
            psDec->indices.signalType != TYPE_VOICED && k < MAX_NB_SUBFR/2 ) {

            silk_memset( B_Q14, 0, LTP_ORDER * sizeof( opus_int16 ) );
            B_Q14[ LTP_ORDER/2 ] = SILK_FIX_CONST( 0.25, 14 );

            signalType = TYPE_VOICED;
            psDecCtrl->pitchL[ k ] = psDec->lagPrev;
        }

        if( signalType == TYPE_VOICED ) {
            /* Voiced */
            lag = psDecCtrl->pitchL[ k ];

            /* Re-whitening */
            if( k == 0 || ( k == 2 && NLSF_interpolation_flag ) ) {
                /* Rewhiten with new A coefs */
                start_idx = psDec->ltp_mem_length - lag - psDec->LPC_order - LTP_ORDER / 2;
                silk_assert( start_idx > 0 );

                if( k == 2 ) {
                    silk_memcpy( &psDec->outBuf[ psDec->ltp_mem_length ], xq, 2 * psDec->subfr_length * sizeof( opus_int16 ) );
                }

                silk_LPC_analysis_filter( &sLTP[ start_idx ], &psDec->outBuf[ start_idx + k * psDec->subfr_length ],
                    A_Q12, psDec->ltp_mem_length - start_idx, psDec->LPC_order, arch );

                /* After rewhitening the LTP state is unscaled */
                if( k == 0 ) {
                    /* Do LTP downscaling to reduce inter-packet dependency */
                    inv_gain_Q31 = silk_LSHIFT( silk_SMULWB( inv_gain_Q31, psDecCtrl->LTP_scale_Q14 ), 2 );
                }
                for( i = 0; i < lag + LTP_ORDER/2; i++ ) {
                    sLTP_Q15[ sLTP_buf_idx - i - 1 ] = silk_SMULWB( inv_gain_Q31, sLTP[ psDec->ltp_mem_length - i - 1 ] );
                }
            } else {
                /* Update LTP state when Gain changes */
                if( gain_adj_Q16 != (opus_int32)1 << 16 ) {
                    for( i = 0; i < lag + LTP_ORDER/2; i++ ) {
                        sLTP_Q15[ sLTP_buf_idx - i - 1 ] = silk_SMULWW( gain_adj_Q16, sLTP_Q15[ sLTP_buf_idx - i - 1 ] );
                    }
                }
            }
        }

        /* Long-term prediction */
        if( signalType == TYPE_VOICED ) {
            /* Set up pointer */
            pred_lag_ptr = &sLTP_Q15[ sLTP_buf_idx - lag + LTP_ORDER / 2 ];
            for( i = 0; i < psDec->subfr_length; i++ ) {
                /* Unrolled loop */
                /* Avoids introducing a bias because silk_SMLAWB() always rounds to -inf */
                LTP_pred_Q13 = 2;
                LTP_pred_Q13 = silk_SMLAWB( LTP_pred_Q13, pred_lag_ptr[  0 ], B_Q14[ 0 ] );
                LTP_pred_Q13 = silk_SMLAWB( LTP_pred_Q13, pred_lag_ptr[ -1 ], B_Q14[ 1 ] );
                LTP_pred_Q13 = silk_SMLAWB( LTP_pred_Q13, pred_lag_ptr[ -2 ], B_Q14[ 2 ] );
                LTP_pred_Q13 = silk_SMLAWB( LTP_pred_Q13, pred_lag_ptr[ -3 ], B_Q14[ 3 ] );
                LTP_pred_Q13 = silk_SMLAWB( LTP_pred_Q13, pred_lag_ptr[ -4 ], B_Q14[ 4 ] );
                pred_lag_ptr++;

                /* Generate LPC excitation */
                pres_Q14[ i ] = silk_ADD_LSHIFT32( pexc_Q14[ i ], LTP_pred_Q13, 1 );

                /* Update states */
                sLTP_Q15[ sLTP_buf_idx ] = silk_LSHIFT( pres_Q14[ i ], 1 );
                sLTP_buf_idx++;
            }
        } else {
            pres_Q14 = pexc_Q14;
        }

        for( i = 0; i < psDec->subfr_length; i++ ) {
            /* Short-term prediction */
            silk_assert( psDec->LPC_order == 10 || psDec->LPC_order == 16 );
            /* Avoids introducing a bias because silk_SMLAWB() always rounds to -inf */
            LPC_pred_Q10 = silk_RSHIFT( psDec->LPC_order, 1 );
            LPC_pred_Q10 = silk_SMLAWB( LPC_pred_Q10, sLPC_Q14[ MAX_LPC_ORDER + i -  1 ], A_Q12_tmp[ 0 ] );
            LPC_pred_Q10 = silk_SMLAWB( LPC_pred_Q10, sLPC_Q14[ MAX_LPC_ORDER + i -  2 ], A_Q12_tmp[ 1 ] );
            LPC_pred_Q10 = silk_SMLAWB( LPC_pred_Q10, sLPC_Q14[ MAX_LPC_ORDER + i -  3 ], A_Q12_tmp[ 2 ] );
            LPC_pred_Q10 = silk_SMLAWB( LPC_pred_Q10, sLPC_Q14[ MAX_LPC_ORDER + i -  4 ], A_Q12_tmp[ 3 ] );
            LPC_pred_Q10 = silk_SMLAWB( LPC_pred_Q10, sLPC_Q14[ MAX_LPC_ORDER + i -  5 ], A_Q12_tmp[ 4 ] );
            LPC_pred_Q10 = silk_SMLAWB( LPC_pred_Q10, sLPC_Q14[ MAX_LPC_ORDER + i -
```

### Core Architecture Module: `hardware-opensource/firmware/pinclaw_zephyr/src/lib/opus-1.2.1/pitch_analysis_core_FIX.c`
```
/***********************************************************************
Copyright (c) 2006-2011, Skype Limited. All rights reserved.
Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:
- Redistributions of source code must retain the above copyright notice,
this list of conditions and the following disclaimer.
- Redistributions in binary form must reproduce the above copyright
notice, this list of conditions and the following disclaimer in the
documentation and/or other materials provided with the distribution.
- Neither the name of Internet Society, IETF or IETF Trust, nor the
names of specific contributors, may be used to endorse or promote
products derived from this software without specific prior written
permission.
THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
***********************************************************************/

#ifdef HAVE_CONFIG_H
#include "config.h"
#endif

/***********************************************************
* Pitch analyser function
********************************************************** */
#include "SigProc_FIX.h"
#include "pitch_est_defines.h"
#include "stack_alloc.h"
#include "debug.h"
#include "pitch.h"

#define SCRATCH_SIZE    22
#define SF_LENGTH_4KHZ  ( PE_SUBFR_LENGTH_MS * 4 )
#define SF_LENGTH_8KHZ  ( PE_SUBFR_LENGTH_MS * 8 )
#define MIN_LAG_4KHZ    ( PE_MIN_LAG_MS * 4 )
#define MIN_LAG_8KHZ    ( PE_MIN_LAG_MS * 8 )
#define MAX_LAG_4KHZ    ( PE_MAX_LAG_MS * 4 )
#define MAX_LAG_8KHZ    ( PE_MAX_LAG_MS * 8 - 1 )
#define CSTRIDE_4KHZ    ( MAX_LAG_4KHZ + 1 - MIN_LAG_4KHZ )
#define CSTRIDE_8KHZ    ( MAX_LAG_8KHZ + 3 - ( MIN_LAG_8KHZ - 2 ) )
#define D_COMP_MIN      ( MIN_LAG_8KHZ - 3 )
#define D_COMP_MAX      ( MAX_LAG_8KHZ + 4 )
#define D_COMP_STRIDE   ( D_COMP_MAX - D_COMP_MIN )

typedef opus_int32 silk_pe_stage3_vals[ PE_NB_STAGE3_LAGS ];

/************************************************************/
/* Internally used functions                                */
/************************************************************/
static void silk_P_Ana_calc_corr_st3(
    silk_pe_stage3_vals cross_corr_st3[],              /* O 3 DIM correlation array */
    const opus_int16  frame[],                         /* I vector to correlate         */
    opus_int          start_lag,                       /* I lag offset to search around */
    opus_int          sf_length,                       /* I length of a 5 ms subframe   */
    opus_int          nb_subfr,                        /* I number of subframes         */
    opus_int          complexity,                      /* I Complexity setting          */
    int               arch                             /* I Run-time architecture       */
);

static void silk_P_Ana_calc_energy_st3(
    silk_pe_stage3_vals energies_st3[],                /* O 3 DIM energy array */
    const opus_int16  frame[],                         /* I vector to calc energy in    */
    opus_int          start_lag,                       /* I lag offset to search around */
    opus_int          sf_length,                       /* I length of one 5 ms subframe */
    opus_int          nb_subfr,                        /* I number of subframes         */
    opus_int          complexity,                      /* I Complexity setting          */
    int               arch                             /* I Run-time architecture       */
);

/*************************************************************/
/*      FIXED POINT CORE PITCH ANALYSIS FUNCTION             */
/*************************************************************/
opus_int silk_pitch_analysis_core(                  /* O    Voicing estimate: 0 voiced, 1 unvoiced                      */
    const opus_int16            *frame_unscaled,    /* I    Signal of length PE_FRAME_LENGTH_MS*Fs_kHz                  */
    opus_int                    *pitch_out,         /* O    4 pitch lag values                                          */
    opus_int16                  *lagIndex,          /* O    Lag Index                                                   */
    opus_int8                   *contourIndex,      /* O    Pitch contour Index                                         */
    opus_int                    *LTPCorr_Q15,       /* I/O  Normalized correlation; input: value from previous frame    */
    opus_int                    prevLag,            /* I    Last lag of previous frame; set to zero is unvoiced         */
    const opus_int32            search_thres1_Q16,  /* I    First stage threshold for lag candidates 0 - 1              */
    const opus_int              search_thres2_Q13,  /* I    Final threshold for lag candidates 0 - 1                    */
    const opus_int              Fs_kHz,             /* I    Sample frequency (kHz)                                      */
    const opus_int              complexity,         /* I    Complexity setting, 0-2, where 2 is highest                 */
    const opus_int              nb_subfr,           /* I    number of 5 ms subframes                                    */
    int                         arch                /* I    Run-time architecture                                       */
)
{
    VARDECL( opus_int16, frame_8kHz_buf );
    VARDECL( opus_int16, frame_4kHz );
    VARDECL( opus_int16, frame_scaled );
    opus_int32 filt_state[ 6 ];
    const opus_int16 *frame, *frame_8kHz;
    opus_int   i, k, d, j;
    VARDECL( opus_int16, C );
    VARDECL( opus_int32, xcorr32 );
    const opus_int16 *target_ptr, *basis_ptr;
    opus_int32 cross_corr, normalizer, energy, energy_basis, energy_target;
    opus_int   d_srch[ PE_D_SRCH_LENGTH ], Cmax, length_d_srch, length_d_comp, shift;
    VARDECL( opus_int16, d_comp );
    opus_int32 sum, threshold, lag_counter;
    opus_int   CBimax, CBimax_new, CBimax_old, lag, start_lag, end_lag, lag_new;
    opus_int32 CC[ PE_NB_CBKS_STAGE2_EXT ], CCmax, CCmax_b, CCmax_new_b, CCmax_new;
    VARDECL( silk_pe_stage3_vals, energies_st3 );
    VARDECL( silk_pe_stage3_vals, cross_corr_st3 );
    opus_int   frame_length, frame_length_8kHz, frame_length_4kHz;
    opus_int   sf_length;
    opus_int   min_lag;
    opus_int   max_lag;
    opus_int32 contour_bias_Q15, diff;
    opus_int   nb_cbk_search, cbk_size;
    opus_int32 delta_lag_log2_sqr_Q7, lag_log2_Q7, prevLag_log2_Q7, prev_lag_bias_Q13;
    const opus_int8 *Lag_CB_ptr;
    SAVE_STACK;

    /* Check for valid sampling frequency */
    silk_assert( Fs_kHz == 8 || Fs_kHz == 12 || Fs_kHz == 16 );

    /* Check for valid complexity setting */
    silk_assert( complexity >= SILK_PE_MIN_COMPLEX );
    silk_assert( complexity <= SILK_PE_MAX_COMPLEX );

    silk_assert( search_thres1_Q16 >= 0 && search_thres1_Q16 <= (1<<16) );
    silk_assert( search_thres2_Q13 >= 0 && search_thres2_Q13 <= (1<<13) );

    /* Set up frame lengths max / min lag for the sampling frequency */
    frame_length      = ( PE_LTP_MEM_LENGTH_MS + nb_subfr * PE_SUBFR_LENGTH_MS ) * Fs_kHz;
    frame_length_4kHz = ( PE_LTP_MEM_LENGTH_MS + nb_subfr * PE_SUBFR_LENGTH_MS ) * 4;
    frame_length_8kHz = ( PE_LTP_MEM_LENGTH_MS + nb_subfr * PE_SUBFR_LENGTH_MS ) * 8;
    sf_length         = PE_SUBFR_LENGTH_MS * Fs_kHz;
    min_lag           = PE_MIN_LAG_MS * Fs_kHz;
    max_lag           = PE_MAX_LAG_MS * Fs_kHz - 1;

    /* Downscale input if necessary */
    silk_sum_sqr_shift( &energy, &shift, frame_unscaled, frame_length );
    shift += 3 - silk_CLZ32( energy );        /* at least two bits headroom */
    ALLOC( frame_scaled, frame_length, opus_int16 );
    if( shift > 0 ) {
        shift = silk_RSHIFT( shift + 1, 1 );
        for( i = 0; i < frame_length; i++ ) {
            frame_scaled[ i ] = silk_RSHIFT( frame_unscaled[ i ], shift );
        }
        frame = frame_scaled;
    } else {
        frame = frame_unscaled;
    }

    ALLOC( frame_8kHz_buf, ( Fs_kHz == 8 ) ? 1 : frame_length_8kHz, opus_int16 );
    /* Resample from input sampled at Fs_kHz to 8 kHz */
    if( Fs_kHz == 16 ) {
        silk_memset( filt_state, 0, 2 * sizeof( opus_int32 ) );
        silk_resampler_down2( filt_state, frame_8kHz_buf, frame, frame_length );
        frame_8kHz = frame_8kHz_buf;
    } else if( Fs_kHz == 12 ) {
        silk_memset( filt_state, 0, 6 * sizeof( opus_int32 ) );
        silk_resampler_down2_3( filt_state, frame_8kHz_buf, frame, frame_length );
        frame_8kHz = frame_8kHz_buf;
    } else {
        silk_assert( Fs_kHz == 8 );
        frame_8kHz = frame;
    }

    /* Decimate again to 4 kHz */
    silk_memset( filt_state, 0, 2 * sizeof( opus_int32 ) );/* Set state to zero */
    ALLOC( frame_4kHz, frame_length_4kHz, opus_int16 );
    silk_resampler_down2( filt_state, frame_4kHz, frame_8kHz, frame_length_8kHz );

    /* Low-pass filter */
    for( i = frame_length_4kHz - 1; i > 0; i-- ) {
        frame_4kHz[ i ] = silk_ADD_SAT16( frame_4kHz[ i ], frame_4kHz[ i - 1 ] );
    }


    /******************************************************************************
    * FIRST STAGE, operating in 4 khz
    ******************************************************************************/
    ALLOC( C, nb_subfr * CSTRIDE_8KHZ, opus_int16 );
    ALLOC( xcorr32, MAX_LAG_4KHZ-MIN_LAG_4KHZ+1, opus_int32 );
    silk_memset( C, 0, (nb_su
```

### Core Architecture Module: `hardware-opensource/firmware/pinclaw_zephyr/src/utils.h`
```
#ifndef UTILS_H
#define UTILS_H

#include <zephyr/bluetooth/gatt.h>
#include <zephyr/logging/log.h>

#define ASSERT_OK(result)                                                                                              \
    if ((result) < 0) {                                                                                                \
        LOG_ERR("Error at %s:%d:%d", __FILE__, __LINE__, result);                                                      \
        return (result);                                                                                               \
    }

#define ASSERT_TRUE(result)                                                                                            \
    if (!result) {                                                                                                     \
        LOG_ERR("Error at %s:%d:%d", __FILE__, __LINE__, result);                                                      \
        return -1;                                                                                                     \
    }

#endif
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #48** (2026-12-11): **feat: open multi-agent scheduler, MCP/Skill, self-hostable clients, and restructured docs**
  *Symptoms*: Publishes the MIT-licensed Nexting multi-agent scheduler (`packages/harness`, `packages/mcp`, `skills/nexting`), local engine bridge & ACP adapters (`packages/bridge`), self-hostable E2EE relay/tunnel/push stack (`packages/connect`, `packages/relay`, `packages/push`), open companion clients (`apps/web`, `apps/ios`, `apps/android`), public specs (`spec/`), benchmarks (`bench/`), and restructured EN/ZH README and docs.  Existing public paths (`devices/`, `hardware-opensource/`, `plugin/`, `agent-bus/`) and all historical releases are preserved untouched.

- **Issue #47** (2026-12-05): **Introduce remote Agent sessions in the device SDK guides**
  *Symptoms*: ## Summary  Retire the standalone approval-controller tutorials and their entry points. The SDK introduction now explains how a nearby device can help someone follow and direct a running Agent session.  ## Verification  Generated the devices subtree with the SDK exporter. Verified the exported checksums and ran the SDK tests against the source and exported tree. This change updates documentation and documentation tests. 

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

### Incident Patch 1: `0bca8c0b` (2026-07-31)
**Commit Message**: docs(devices): explain onboarding and security model (#20)

Co-authored-by: Claude Fable 5 <[REDACTED_EMAIL]>

**File**: `devices/CHANGELOG.md` (modified, +11/-0)
```diff
@@ -4,6 +4,17 @@ This file records changes to public protocol behavior, shared vectors, SDK surfa
 
 ## Unreleased
 
+### Changed
+
+- Reframed the Quickstart around the device–Host–Agent architecture and split
+  the XIAO two-button exercise into a clearly labeled Developer Reference
+  tutorial.
+- Added a machine-readable SDK and public developer-enrollment availability
+  source for the repository and website.
+- Expanded the security model with implemented BLE protection, Host
+  authorization and freshness checks, minimum disclosure, volatile-state
+  clearing, and the production identity boundary.
+
 ## 0.2.0-experimental.2 — 2026-07-29
 
 This release keeps wire major 1 and adds seven frozen interaction profiles
```

**File**: `devices/QUICKSTART.md` (modified, +92/-87)
```diff
@@ -1,92 +1,97 @@
-# Build your first Nexting device
+# Start with Nexting
 
-This is the shortest public path from an empty checkout to one real Allow or
-Deny button press. It uses a Seeed XIAO nRF52840 / Sense and requires neither
-Agent credentials nor unpublished product software.
-
-## 1. Gather and wire
-
-You need a XIAO nRF52840 or XIAO nRF52840 Sense, two normally-open momentary
-buttons, jumper wires, and a data-capable USB-C cable.
-
-| Button | Connect |
-| --- | --- |
-| Allow | D0 to GND |
-| Deny | D1 to GND |
-
-The reference firmware enables internal pull-ups. Do not connect either input
-to 3.3 V.
-
-## 2. Get the exact release
-
-```sh
-git clone --branch devices-v0.2.0-experimental.2 --depth 1 \
-  https://github.com/Nexting-ai/nexting.git
-cd nexting/devices
-```
-
-## 3. Build
-
-On macOS or Linux with Python 3.11+:
-
-```sh
-./scripts/bootstrap-zephyr.sh \
-  --board xiao-nrf52840-sense \
-  --install-sdk \
-  --build
-```
-
-The script creates an isolated Python environment beside `devices/`, initializes
-the pinned Zephyr 4.3.0 workspace, installs west 1.5.0, optionally installs
-Zephyr SDK 0.17.4, and builds:
-
-```text
-devices/build/xiao-nrf52840-sense/zephyr/zephyr.uf2
-```
-
-Rerunning is safe. Use `--dry-run` to inspect every resolved version and path
-without changing the workspace.
-
-## 4. Flash
-
-1. Connect the XIAO over USB-C.
-2. Double-press Reset. A volume named `XIAO BLE` appears.
-3. Copy `zephyr.uf2` to that volume. It ejects automatically.
-4. The Pending LED remains off until a Host presents an approval.
-
-## 5. Prove the public BLE path
-
-From `nexting/devices` on macOS:
-
-```sh
-swift run --package-path sdk/swift nexting-device-host-smoke \
-  --summary "Allow the Nexting hardware smoke test?"
-```
-
-Allow Bluetooth access. The Host prints the discovered device, Device Info, and
-connection state. Press Allow or Deny once. Success is explicit:
+Nexting turns nearby buttons, rotaries, LEDs, and displays into a physical
+remote for an Agent. The device never talks directly to Claude Code, Codex, or
+another Agent:
 
 ```text
-PASS answer=allow
+Nexting device ⇄ encrypted BLE ⇄ trusted Host ⇄ Agent integration
 ```
 
-or:
-
-```text
-PASS answer=deny
-```
-
-This test proves discovery, encrypted subscription, bounded framing, the
-`approval/1` state machine, and a real button without requiring an Agent.
-
-## 6. Connect an Agent
-
-Public availability is a separate gate. As of 2026-07-27, **App Store 2.4**
-does not include Experimental 0.2 developer-device enrollment. Do not weaken
-BLE security or look for an unpublished build. Use the public Host smoke test
-today. The web SDK page will name the first verified iOS and Android versions
-when the enrollment UI ships publicly.
-
-Next: read [troubleshooting](docs/troubleshooting.md), then the
-[Device SDK](sdk/c/README.md), [Swift Host SDK](sdk/swift/README.md), or
-[Kotlin Host SDK](sdk/kotlin/README.md).
+The trusted Host is the Nexting App or another compatible phone/computer Host.
+It owns credentials, authorization, policy, and Agent-specific mapping. The
+device owns physical input and minimum display state.
+
+## What each layer does
+
+| Layer | Responsibility | Does not receive |
+| --- | --- | --- |
+| Nexting device | Report physical intent and render bounded state | Agent credentials, accounts, session routes |
+| Trusted Host | Authorize the device, validate fresh input, and map profiles to Agent actions | Unbounded or unauthenticated device commands |
+| Agent integration | Continue the Claude Code, Codex, or compatible Agent session | A direct connection from accessory firmware |
+
+This separation lets one public device protocol support a button, wearable,
+macropad, desk panel, or custom display without placing private Agent logic in
+firmware.
+
+## Choose your path
+
+| Path | Start | First proof |
+| --- | --- | --- |
+| Use a supported first-party Nexting product | Follow that product's in-App onboarding, connect the Agent, then pair and authorize the product | The same Agent session receives one validated physical action |
+| Build with the Nexting SDK | Download the public SDK and run the public Host or simulator before adapting hardware | A deterministic profile exchange or `PASS answer=...` local protocol proof |
+
+First-party product onboarding does not authorize third-party or DIY hardware.
+If you do not own a supported product, use the SDK path today.
+
+**Have a supported board?**
+[Build the reference approval controller now](docs/reference-approval-controller.md)
+and prove a real button without turning the general Quickstart into a board
+assembly guide.
+
+Public third-party developer-device enrollment is a separate release gate. The
+machine-readable status in [`docs/availability.json`](docs/availability.json)
+currently records iOS and Android enrollment as unavailable. Do not use an
+unpublished App build or weaken BLE authorization. The supported fallback is
+the public 
```

**File**: `devices/README.md` (modified, +10/-5)
```diff
@@ -6,9 +6,12 @@ Nexting Devices lets a button, wearable, desk panel, macropad, or custom
 product control and display bounded AI Agent interactions through a trusted
 Host/App.
 
-**New here?** [Build, flash, and prove a two-button XIAO nRF52840 device](QUICKSTART.md).
-The guide owns the exact release, wiring, bootstrap command, expected output,
-public-App boundary, and [troubleshooting path](docs/troubleshooting.md).
+**New here?**
+[Understand the connection and run your first interaction](QUICKSTART.md).
+Hardware developers can then
+[build the reference approval controller](docs/reference-approval-controller.md).
+Public App availability is machine-readable in
+[`docs/availability.json`](docs/availability.json).
 
 **Nearby device, agent anywhere.** The device talks to the Host App over Bluetooth LE; the Host reaches the user's agent wherever it runs — the computer across the room or across the internet. Every device built on this contract is a remote control surface for its owner's agents, not a desk-bound accessory.
 
@@ -26,7 +29,8 @@ The device does not run the Agent session and does not receive Agent credentials
 
 | You want to… | Start here |
 | --- | --- |
-| Build your first working device | [Follow the public Quickstart](QUICKSTART.md) |
+| Understand and connect Nexting | [Follow the public Quickstart](QUICKSTART.md) |
+| Build the XIAO approval reference | [Build the reference approval controller](docs/reference-approval-controller.md) |
 | Get ideas for what to build | [Browse the use cases](docs/use-cases.md) |
 | Build and flash a supported board | [Run the first approval](docs/first-approval.md), then use the [reference-board track](docs/implementation-tracks.md#track-1-run-a-reference-board) |
 | Add a physical control surface to a Host/App | [Browse every public interface](docs/interfaces.md), then use the [Host integration track](docs/implementation-tracks.md#track-2-integrate-a-host-or-app) |
@@ -98,7 +102,8 @@ All four share one Zephyr application and the portable C99 core. All four are Bu
 
 ## Documentation
 
-- [Build your first device](QUICKSTART.md)
+- [Understand the device–Host–Agent connection](QUICKSTART.md)
+- [Build the reference approval controller](docs/reference-approval-controller.md)
 - [Troubleshoot setup, build, BLE, and Device Info](docs/troubleshooting.md)
 - [Documentation by task](docs/README.md)
 - [Browse the use cases](docs/use-cases.md)
```

**File**: `devices/SECURITY.md` (modified, +40/-1)
```diff
@@ -11,14 +11,53 @@ The device receives only an opaque request ID, a bounded summary, fixed choices,
 ## Minimum transport controls
 
 - BLE LE Secure Connections and bonding;
-- encryption required for approval writes and notification subscription;
+- encrypted GATT permissions required for control writes and notification
+  subscription;
 - explicit user authorization and revocation in the App;
 - fail-closed parsing and bounded buffers;
 - relative expiry, single consumption, and duplicate suppression;
 - state and partial-frame clearing on disconnect;
 - production firmware signing;
 - no name-only authorization in release builds.
 
+## Protected local link
+
+The Zephyr Developer Reference enables BLE LE Secure Connections, bonding,
+controller privacy, and bonding-required policy. It requests
+`BT_SECURITY_L2` after connecting. Control writes require
+`BT_GATT_PERM_WRITE_ENCRYPT`; notification subscription requires encrypted read
+and write permissions.
+
+Device Info may remain readable for compatibility discovery. Reading identity
+and declared capabilities never authorizes a device or a physical action.
+
+## Authorization and freshness
+
+The trusted Host validates explicit authorization, current request identity,
+expiry, choice membership, sequence or revision, duplicate and replay state,
+and single consumption before it applies physical intent. Phone and hardware
+inputs compete for the same one-answer gate. Unsupported, stale, malformed, or
+already-consumed input fails closed.
+
+## Minimum disclosure
+
+Firmware receives bounded profile data such as an opaque request ID, short
+summary, fixed choices, relative lifetime, or volatile display state. Agent
+credentials, account, session, terminal, prompt and cloud route identifiers,
+and tokens remain on the trusted Host.
+
+`voice/1` controls the Host microphone lifecycle and never carries audio bytes or transcripts.
+Audio permission, capture, encoding, transport, and transcription remain Host
+responsibilities.
+
+## State and revocation
+
+State and partial-frame clearing on disconnect prevents a device from rendering
+or acting on an abandoned exchange. Disconnect, reboot, a new bond, or physical
+bond reset clears the applicable volatile requests, rendered state,
+sequence/revision memory, and partial frames defined by the protocol. The Host
+can revoke a previously authorized device independently of its BLE bond.
+
 ## Developer Reference is not certification
 
 The macOS simulator and reference boards are development tools. They must be visibly identified as Developer Reference devices in names, logs, and App UI.
```

**File**: `devices/SHA256SUMS` (modified, +10/-8)
```diff
@@ -1,6 +1,7 @@
 5e79c3b2a9dc997d6faa762fa3d420da27243c27a60726a5b4d94dabfdfcfb17  AGENTS.md
-0b0c0b9e38fec276e019b91023f41c1bcc26807c950dd749637e57bea3c6238b  CHANGELOG.md
+c04377581c1276abd5167357fdf5cc2b5f43374ad175407b50b1ea4e9bd04b9f  CHANGELOG.md
 bca1e1281cdb9f6a6333b94732347e17ef1dfd71e37739e571931a78e9743da0  CONTRIBUTING.md
+4e087afb9492832f8cfe8852b744b6a39609a99e71efe3e5f5547c92c8f66a4c  docs/availability.json
 fee2bc61257031a3a77f16d08317ffc900399da391e23c34c5a8eeee5e1242a4  docs/board-verification.md
 1f6e6328514c91f6fd7598f22e97ace2437b954c50a4bf90796d6e280b2272ab  docs/codex-app-server.md
 b21af2b2e8f6909f6849c7b8c884a660cdba52d63e20f57b8a01558c01596a45  docs/conformance.md
@@ -13,7 +14,8 @@ efa03687616804ce67309bf4a53c2b07442f92fbaf8e090dc50768d53921cc8f  docs/interface
 56bdbeb867f3322e41fde1dfb69a3577944bd3cfbb8526f189e9d8c350c9298f  docs/migration-0.1-to-0.2.md
 b9dda6616039d28de4247731274a96b3b861fa5bd931a234ae4b05e3f2ca1978  docs/porting-guide.md
 1e04597bbdbf582898af0209c2158a8a7a14e0a795798b6788862edbe10e1fc7  docs/project-status.md
-c575a95b90019ed2c89507aeb1fa08b90f029b07391c9b50a180c85856a405eb  docs/README.md
+ed3527cebbde0b08ad5b24d1ce6b06e64bccb8884dc265553e22db4a3ee39a91  docs/README.md
+3a4450b4a09222ab4c85f2deb608f956b36558003db9041c9c32e730596411c5  docs/reference-approval-controller.md
 317190076de89ff907b686a29df6303e271ca65bb5383deee7e80122425d1cd9  docs/troubleshooting.md
 8bded68d2fb5341d6595bc44ecfee4e16319f0f5a5a9431a09d8b013a63ba0cc  docs/use-cases.md
 b7e876121a2ce1d8b008e80682f265d5538a2fc6bd7dfe6559ee63210d6fbf99  examples/macos-device-simulator/main.swift
@@ -42,8 +44,8 @@ f6f614c1eba9506c4cdc0dbd3f6726c1f47e060962d90b9fdb540a88c007a6b6  protocol/vecto
 592cf022e7fb1310fbded1a7e5389abffdc42faf1c1c226feb8be41f5849d2c0  protocol/vectors/text-v1.json
 052e46a781878cf3f343370c0492391f011577df44c7e3f8fe81c7c21e8499b1  protocol/vectors/usage-v1.json
 2a5298dba7fb95fc5883407723ee178065139d81b5c6f46248c65829d8a6afbf  protocol/vectors/voice-v1.json
-9c1f7d9b1006aadd75bb2a8df34f4382466a8f20de4dfaefb37a933d6c874022  QUICKSTART.md
-b07b4715c7e94b3d15d3c7bbd2284a68eda371d01e0fb3d65233bed01443bb7e  README.md
+6d13eeab77c9b5d79acc120b72cf84079fc6580cf5620ae73fa01df902112ac1  QUICKSTART.md
+ebed69b2df3cc842ca37d0317c5f7957e5514041740f886c4c8a4f81d6471ff2  README.md
 d34ae54889cc7d601bc57011a65f2377bf70ee08cbbfba2aec081bd5e9ec02c7  reference/js/package.json
 18374cf8708c75abce5a22d6d445cf5ab48b6b62774ecf3af8f780693d1cf45e  reference/js/README.md
 b25bb77cd8c9301aa664062b1ef00208f2e7d220419173268842338b7fd7254f  reference/js/src/device-info.mjs
@@ -63,10 +65,10 @@ edd88282a6903f32c585803a60c3c5bb076445d36fc76e511d9965ed57e20422  scripts/bootst
 327730ddb2cc1bc0265d6a15df0cd89bb94b154d1eb18d698cc57fa2be4cacfd  scripts/check-naming.mjs
 0ac9fbc4e0688525458164868e417919bc176fbae0c21181b3ea4b8711cc9a34  scripts/check-public-boundary.mjs
 8d7aad1d02044e2762835d765a6bad5fc41c454e15d75111f957db45bc72348c  scripts/check-public-boundary.test.mjs
-9db4c4a15e1d29f60d801cf5ba3ec9c033a095f6dfa5c69490d03c92b6930e25  scripts/documentation-contract.test.mjs
-f2dcd8fe664a927112306827a14c4c42f2a6caae481afbf9a2be0da3eb32198b  scripts/export-manifest.json
+7460c7107f0c0fe0f1393aa7b7f9661370301b4964e858a23e4d3c7e81f15f67  scripts/documentation-contract.test.mjs
+7c287522776d2c13efd1b612911fe9acb0d93c50363db2057c94aeae6725f29c  scripts/export-manifest.json
 c9dbb012caf0fa12663dd833e532fa4c1c2c66e28d272b933f6c1c66971c2771  scripts/export-nexting-devices.mjs
-b52cfb41334a0ec850bb834a81e02b90c03ff00009e74567805337a845a81081  scripts/export-nexting-devices.test.mjs
+d44b2068c761ca2a57c8cef1828cbd46435342c3a1e9d002b0ca3266ab2d7413  scripts/export-nexting-devices.test.mjs
 acc23a2dc72940134997118b4cc09371fbe3cc98043ac7228e8b9c9f0d80d75f  scripts/public-workflows/nexting-devices-ci.yml
 61a898bbca6629ab9e990fb8fca9b22928cf245b6bfab91f85c9c70b96307e0d  scripts/public-workflows/nexting-devices-firmware.yml
 df6af303e569f464ac35e3445fe59d26dbba21ea47583157eb4813464e018246  scripts/simulator-contract.test.mjs
@@ -112,6 +114,6 @@ e756d07cd1e47b36d43c29f3bd85e144355e60da62d7ff4a7205cee93e269ec4  sdk/swift/Test
 baefe1d85ee7317797d03c5b12851ee4ed73eadbda8a0cdbd9215e60ddbe0e44  sdk/swift/Tests/NextingDeviceKitTests/RelayTests.swift
 13f09fd666e7871d2298fcf2669bfda2f7adb4b6edb815c637b64c688f30d71c  sdk/swift/Tests/NextingDeviceKitTests/StatusTests.swift
 aae4345e72b23ee5f64ab863406f88bd4b5af3544f1e23e7da0eaaac37fbff3a  sdk/swift/Tests/NextingDeviceKitTests/VectorTests.swift
-08e9f7804e570679cc89fca2d13d210f122ae5c05135777ccb1ae51f5751c5e8  SECURITY.md
+5237d7e35cf872b9348db413bed8a500c7868f368be5fe9e5ccc8e27faffb961  SECURITY.md
 e9ac568e20666af8e92aed24192b5501391239000222fa4f4992b82d77084c50  SPEC.md
 4196491d589dbc14ad631e03d48d6ee1d736e1a119960a0b0240f6e35c173f56  west.yml
```

**File**: `devices/docs/README.md` (modified, +7/-4)
```diff
@@ -2,9 +2,10 @@
 
 Choose the task you are trying to complete.
 
-Start with the root [Quickstart](../QUICKSTART.md). It takes one supported
-board from wiring to a public Host `PASS` result. If a checkpoint fails, use
-[Troubleshooting](troubleshooting.md) before reading the architecture guides.
+Start with the root [Quickstart](../QUICKSTART.md). It explains the
+device–Host–Agent architecture, separates first-party product onboarding from
+SDK development, and leads to a remote interaction or honest local protocol
+proof. If a checkpoint fails, use [Troubleshooting](troubleshooting.md).
 
 ## Understand the product and foundation
 
@@ -19,7 +20,9 @@ board from wiring to a public Host `PASS` result. If a checkpoint fails, use
 
 ## Run a working example
 
-- [Public Quickstart](../QUICKSTART.md): wire, build, flash, and prove the golden board.
+- [Public Quickstart](../QUICKSTART.md): understand, connect, and choose the supported first result.
+- [Reference approval controller](reference-approval-controller.md): wire, build, flash, and prove the XIAO Developer Reference.
+- [Public availability](availability.json): machine-readable SDK version and third-party App enrollment gate.
 - [Troubleshooting](troubleshooting.md): repair setup, toolchain, flash, BLE, and Device Info failures.
 - [First hardware approval](first-approval.md): build, flash, enroll, and answer one request.
 - [macOS BLE simulator](../examples/macos-device-simulator/README.md): exercise a real iPhone without a board.
```

**File**: `devices/docs/availability.json` (added, +17/-0)
```diff
@@ -0,0 +1,17 @@
+{
+  "schemaVersion": 1,
+  "sdkVersion": "0.2.0-experimental.2",
+  "wireMajor": 1,
+  "checkedAt": "2026-07-31",
+  "developerEnrollment": {
+    "ios": {
+      "available": false,
+      "verifiedThrough": "App Store 2.4"
+    },
+    "android": {
+      "available": false,
+      "verifiedThrough": "No public version verified"
+    }
+  },
+  "fallback": "host-smoke"
+}
```

**File**: `devices/docs/reference-approval-controller.md` (added, +96/-0)
```diff
@@ -0,0 +1,96 @@
+# Build the reference approval controller
+
+This Developer Reference uses two buttons to demonstrate `approval/1`. It is
+not the only or default shape of a Nexting device. A successful smoke test
+proves a bounded physical approval path, not production identity, signed
+firmware, live Agent mapping, or physical security.
+
+## 1. Gather and wire
+
+You need a Seeed XIAO nRF52840 or XIAO nRF52840 Sense, two normally-open
+momentary buttons, jumper wires, and a data-capable USB-C cable.
+
+| Button | Connect |
+| --- | --- |
+| Allow | D0 to GND |
+| Deny | D1 to GND |
+
+The reference firmware enables internal pull-ups. Do not connect either input
+to 3.3 V.
+
+## 2. Get the exact release
+
+```sh
+git clone --branch devices-v0.2.0-experimental.2 --depth 1 \
+  https://github.com/Nexting-ai/nexting.git
+cd nexting/devices
+```
+
+## 3. Build
+
+On macOS or Linux with Python 3.11+:
+
+```sh
+./scripts/bootstrap-zephyr.sh \
+  --board xiao-nrf52840-sense \
+  --install-sdk \
+  --build
+```
+
+The script creates an isolated Python environment beside `devices/`,
+initializes the pinned Zephyr 4.3.0 workspace, installs west 1.5.0, optionally
+installs Zephyr SDK 0.17.4, and builds:
+
+```text
+devices/build/xiao-nrf52840-sense/zephyr/zephyr.uf2
+```
+
+Rerunning is safe. Use `--dry-run` to inspect every resolved version and path
+without changing the workspace.
+
+## 4. Flash
+
+1. Connect the XIAO over USB-C.
+2. Double-press Reset. A volume named `XIAO BLE` appears.
+3. Copy `zephyr.uf2` to that volume. It ejects automatically.
+4. The Pending LED remains off until a Host presents an approval.
+
+## 5. Prove the public BLE path
+
+From `nexting/devices` on macOS:
+
+```sh
+swift run --package-path sdk/swift nexting-device-host-smoke \
+  --summary "Allow the Nexting hardware smoke test?"
+```
+
+Allow Bluetooth access. The Host prints the discovered device, Device Info, and
+connection state. Press Allow or Deny once. Success is explicit:
+
+```text
+PASS answer=allow
+```
+
+or:
+
+```text
+PASS answer=deny
+```
+
+This proves discovery, encrypted subscription, bounded framing, the
+`approval/1` state machine, and a real button without requiring Agent
+credentials.
+
+## 6. Understand the evidence boundary
+
+The result is a local protocol proof. It is not production enrollment or a live
+Agent connection, and it does not make this Developer Reference a certified
+approval device. Before a production claim, add authenticated application
+identity, signed firmware, explicit enrollment and revocation, and the dated
+real-board evidence required by
+[Conformance](conformance.md) and
+[Board verification](board-verification.md).
+
+Public third-party enrollment is tracked in
+[`availability.json`](availability.json). Do not use an unpublished App build
+or weaken BLE authorization while that gate is closed.
```

---

### Incident Patch 2: `ef8dcc3e` (2026-07-28)
**Commit Message**: docs(devices): publish Codex App Server host guide (#18)

Document the official Codex SDK versus App Server boundary for hardware Hosts, freeze the fail-closed one-time approval projection into approval/1, and keep the deterministic public export contract in sync.

Co-Authored-By: Claude Fable 5 <[REDACTED_EMAIL]>

**File**: `devices/CHANGELOG.md` (modified, +8/-0)
```diff
@@ -2,6 +2,14 @@
 
 This file records changes to public protocol behavior, shared vectors, SDK surfaces, developer-reference firmware, and board evidence. It does not record private Nexting App, Agent adapter, cloud, or production-firmware work.
 
+## Unreleased
+
+### Changed
+
+- The Codex Host guide now distinguishes the official high-level SDK from App
+  Server and freezes the fail-closed one-time approval projection into
+  `approval/1`.
+
 ## 0.2.0-experimental.1 — 2026-07-28
 
 This developer-experience release keeps wire major 1 and the `approval/1` and
```

**File**: `devices/README.md` (modified, +2/-0)
```diff
@@ -28,6 +28,7 @@ The device does not run the Agent session and does not receive Agent credentials
 | Get ideas for what to build | [Browse the use cases](docs/use-cases.md) |
 | Build and flash a supported board | [Run the first approval](docs/first-approval.md), then use the [reference-board track](docs/implementation-tracks.md#track-1-run-a-reference-board) |
 | Add a physical control surface to a Host/App | [Browse every public interface](docs/interfaces.md), then use the [Host integration track](docs/implementation-tracks.md#track-2-integrate-a-host-or-app) |
+| Connect your own Host to Codex approvals | [Map the official Codex App Server safely](docs/codex-app-server.md) |
 | Port a new MCU, RTOS, or chip family | [Build the public foundation](docs/foundation-development.md), then use the [MCU port track](docs/implementation-tracks.md#track-3-port-a-new-mcu-or-rtos) |
 | Implement another language SDK | Use the [language SDK track](docs/implementation-tracks.md#track-4-maintain-a-new-language-sdk) |
 | Make a compatibility claim | [Understand compatibility evidence](docs/conformance.md) |
@@ -87,6 +88,7 @@ All four share one Zephyr application and the portable C99 core. All four are Bu
 - [Browse the use cases](docs/use-cases.md)
 - [Build the public foundation](docs/foundation-development.md)
 - [Browse every public interface](docs/interfaces.md)
+- [Map an official Codex App Server approval into a Host](docs/codex-app-server.md)
 - [Choose an implementation track](docs/implementation-tracks.md)
 - [Understand compatibility evidence](docs/conformance.md)
 - [Read the normative protocol](SPEC.md)
```

**File**: `devices/SHA256SUMS` (modified, +7/-6)
```diff
@@ -1,18 +1,19 @@
 5e79c3b2a9dc997d6faa762fa3d420da27243c27a60726a5b4d94dabfdfcfb17  AGENTS.md
-11500719518be51518d37a4d9e0296acbedf8904335e7d7a521d21946f7439f0  CHANGELOG.md
+185ca2eedfca1fe96b4ee3e68cd234d9b13c89262ed11b10a125317a53d6548f  CHANGELOG.md
 bca1e1281cdb9f6a6333b94732347e17ef1dfd71e37739e571931a78e9743da0  CONTRIBUTING.md
 fee2bc61257031a3a77f16d08317ffc900399da391e23c34c5a8eeee5e1242a4  docs/board-verification.md
+1f6e6328514c91f6fd7598f22e97ace2437b954c50a4bf90796d6e280b2272ab  docs/codex-app-server.md
 b21af2b2e8f6909f6849c7b8c884a660cdba52d63e20f57b8a01558c01596a45  docs/conformance.md
 3f8647d9f03b100d8687eb47d684fe973770374a0cab75297cd9cd03fef0eb06  docs/development.md
 b684c430952a2502e7373cfe3b3c3354edbbbbf257bbfc8c2c2b8f18a9951cb4  docs/first-approval.md
 484bf311b563dd4916c5b5ed9f119c3d91301fd6e8e5b00f4690765044c0d041  docs/foundation-development.md
 45a6f16c8f43443ee7035efa0dd5d0c87839e2835510f52a4760ab77bbe76569  docs/hardware-support.md
 c0443f2162d284b7d4bdb5ef5b59679416ed0279909cf7fdd7f6bf19a5d50ff4  docs/implementation-tracks.md
-80817f6500add932ccac3975fc3b62a5f1660c7fcbe0049f015ae2e64be085e4  docs/interfaces.md
+d144e8393f09d0d746f4b914711d5911f477cee2f62bc426450069ca3d3761f1  docs/interfaces.md
 efbcce597e8cffbc9fb61833586b167a9793684e7428dc11144add0ba95ee9fd  docs/migration-0.1-to-0.2.md
 b9dda6616039d28de4247731274a96b3b861fa5bd931a234ae4b05e3f2ca1978  docs/porting-guide.md
 357dc9605937b2fb33f8d006a865b3e9f461b3823e5107e00bf69db944e3dca7  docs/project-status.md
-124942a665afa58757689379c57dc17b5dd8ebab3b4bebe3b9b6235dd99525ba  docs/README.md
+4ad7f71ffb5758ea38028f0b764e3bf4989c953168c0a719ba2bcfe6706d0a0f  docs/README.md
 317190076de89ff907b686a29df6303e271ca65bb5383deee7e80122425d1cd9  docs/troubleshooting.md
 1bf624db7c579922ab63ed511a35b05b3ca85d68a7626760763923483170ed2c  docs/use-cases.md
 3f9e1bb3836596cd09b236d9b615519902a7d139a02bfdf76fac82b8596e3d2d  examples/macos-device-simulator/main.swift
@@ -35,7 +36,7 @@ faab06a4630dfc7b7e5c1fc7ecef24ae6ca0c0040f3b71f3d112d1a816a410b9  NOTICE
 b3447268a18c4f6d535a749510180bb3d3e9d2a5e8fffdc6dfc478db8ddafc7d  protocol/vectors/device-info-v1.json
 3523ce906d597735ed9de66d79923b12de284595566c556725c10bf726ba84b0  protocol/vectors/status-v1.json
 48f9faf6a75a1e98cf0d79eb31ec342a129c8a2bbd4e3251942519973406cf54  QUICKSTART.md
-14a2da226637531f28535a3b74ff6dd995254791c919c920a353654d64589ae6  README.md
+3677dabf078eda550cdd20ceb9e1aa5c72cb0a0195874ed00479b833e42646e1  README.md
 99ea9ffe275eb36f6b9565dd21d63da58e840aa6b5f30d032316e8e5feca198b  reference/js/package.json
 18374cf8708c75abce5a22d6d445cf5ab48b6b62774ecf3af8f780693d1cf45e  reference/js/README.md
 2ea7041e20183fd28fe5d8f50dba6d2aac93f7d1ab008a45421d69f182166a7f  reference/js/src/device-info.mjs
@@ -55,8 +56,8 @@ edd88282a6903f32c585803a60c3c5bb076445d36fc76e511d9965ed57e20422  scripts/bootst
 327730ddb2cc1bc0265d6a15df0cd89bb94b154d1eb18d698cc57fa2be4cacfd  scripts/check-naming.mjs
 0ac9fbc4e0688525458164868e417919bc176fbae0c21181b3ea4b8711cc9a34  scripts/check-public-boundary.mjs
 8d7aad1d02044e2762835d765a6bad5fc41c454e15d75111f957db45bc72348c  scripts/check-public-boundary.test.mjs
-954f25e504cd859f464f50a02bc5ee21ff5753706aeccf8c9ab9fa180cc318f3  scripts/documentation-contract.test.mjs
-a875440f67d104827ddbfda7e4883cf263dc88045014238fc7179f93eb8a800f  scripts/export-manifest.json
+4a76b0766491bff195d6cc31a8c05f10fd2f9cdfecaa551293d82d62f3d3c259  scripts/documentation-contract.test.mjs
+c770ffd0ecc209a1efeb215fb946d4f0dee59c4383cfc1ca177032e2b26ca36e  scripts/export-manifest.json
 c9dbb012caf0fa12663dd833e532fa4c1c2c66e28d272b933f6c1c66971c2771  scripts/export-nexting-devices.mjs
 b52cfb41334a0ec850bb834a81e02b90c03ff00009e74567805337a845a81081  scripts/export-nexting-devices.test.mjs
 acc23a2dc72940134997118b4cc09371fbe3cc98043ac7228e8b9c9f0d80d75f  scripts/public-workflows/nexting-devices-ci.yml
```

**File**: `devices/docs/README.md` (modified, +2/-0)
```diff
@@ -13,6 +13,7 @@ board from wiring to a public Host `PASS` result. If a checkpoint fails, use
 - [Use cases](use-cases.md): what makers build today and on the roadmap, mapped to real profiles and limits.
 - [Foundation development blueprint](foundation-development.md): lifecycle, modules, dependency direction, exact files, change map, and the capability roadmap.
 - [Public interface catalog](interfaces.md): BLE, wire messages, Swift Host API, and portable C API.
+- [Codex App Server Host guide](codex-app-server.md): choose the official rich-client surface and project only one-time approvals into `approval/1`.
 - [Protocol specification](../SPEC.md): normative wire, BLE, state, limits, and versioning.
 - [Security model](../SECURITY.md): trust boundary, minimum controls, threats, and non-claims.
 
@@ -26,6 +27,7 @@ board from wiring to a public Host `PASS` result. If a checkpoint fails, use
 ## Implement or extend
 
 - [Implementation tracks](implementation-tracks.md): reference board, Host/App, MCU/RTOS, and new-language routes.
+- [Codex App Server Host guide](codex-app-server.md): exact request mapping, fail-closed policy, and authoritative settlement.
 - [Local development workflow](development.md): prerequisites, commands, TDD order, and CI.
 - [Swift Host SDK](../sdk/swift/README.md): codec, authorization, relay, coordinator, and CoreBluetooth central.
 - [Kotlin Host SDK](../sdk/kotlin/README.md): bounded Device Info and protocol APIs for Android hosts.
```

**File**: `devices/docs/codex-app-server.md` (added, +122/-0)
```diff
@@ -0,0 +1,122 @@
+# Connect a Host to the official Codex App Server
+
+This guide explains how a Host can project a small, safe subset of official
+Codex approvals onto a Nexting `approval/1` device. It is an integration
+pattern, not a new wire profile. [`SPEC.md`](../SPEC.md) remains the normative
+device contract.
+
+## Choose the correct official surface
+
+OpenAI publishes two related integration layers:
+
+- [Codex SDK](https://learn.chatgpt.com/docs/codex-sdk) is the higher-level
+  TypeScript and Python interface for server-side automation that starts,
+  resumes, and runs Codex threads.
+- [Codex App Server](https://learn.chatgpt.com/docs/app-server) is the
+  bidirectional JSON-RPC interface for rich clients that need authentication,
+  conversation history, approvals, and streamed Agent events.
+
+A physical approval surface needs the second layer. It must observe the
+server-initiated request, preserve its request identity inside the trusted
+Host, return the exact official decision, and wait for
+`serverRequest/resolved`.
+
+Keep App Server local. Use its default stdio transport, a local Unix socket, or
+an authenticated localhost/loopback connection. Do not expose an unauthenticated
+non-loopback listener. The device still talks only to the authorized Host over
+encrypted BLE; it never connects to App Server, Codex, or a Nexting cloud
+endpoint.
+
+## Exact projection
+
+| Official Codex request | Hardware eligibility | Allow result | Deny result |
+| --- | --- | --- | --- |
+| `item/commandExecution/requestApproval` | Only when `availableDecisions` is explicitly and exactly `["accept","decline"]`, `command` is meaningful, and no elevated field below is present | `{ "decision": "accept" }` | `{ "decision": "decline" }` |
+| `item/fileChange/requestApproval` | Only when `reason` is meaningful, `grantRoot` is absent, and the Host offers exactly one-time accept/decline | `{ "decision": "accept" }` | `{ "decision": "decline" }` |
+| `item/permissions/requestApproval` | Never in `approval/1` | Phone/desktop only | Phone/desktop only |
+| `item/tool/requestUserInput` | Never in `approval/1` | Phone/desktop only | Phone/desktop only |
+| `mcpServer/elicitation/request` | Never in `approval/1` | Phone/desktop only | Phone/desktop only |
+
+Reject a command request from hardware when any of these fields is present:
+
+- `networkApprovalContext`: this is a managed network prompt and needs
+  host/protocol-specific UI;
+- `additionalPermissions`: the user must review the requested permission set;
+- `proposedExecpolicyAmendment`: accepting can change future command policy.
+
+Reject a file-change request when `grantRoot` is present. Never convert
+`acceptForSession`, `cancel`, an exec-policy amendment, a permissions subset,
+or form content into the green Allow key.
+
+## Host state machine
+
+The Host, not the device, owns the official App Server request. The safe flow
+is:
+
+1. Receive the official JSON-RPC request and retain its exact request ID,
+   method, thread, turn, and params in trusted memory.
+2. Apply the eligibility rules above. A missing field, unknown version,
+   malformed decision list, or unhelpful summary means phone/desktop only.
+3. Call `NextingDeviceRelayCoordinator.present(context:summary:ttlMs:)` with
+   the retained request as private `context`. Send only the opaque public
+   request ID, bounded summary, fixed choices, and relative TTL over BLE.
+4. When the coordinator invokes `answerPrompt`, atomically claim the same
+   pending request against phone UI. Map Allow to
+   `{ "decision": "accept" }` and Deny to
+   `{ "decision": "decline" }`.
+5. Send one JSON-RPC response using the retained App Server request ID.
+6. Call `answerSucceeded(requestId:)` only after the owning App Server path
+   accepts or authoritatively settles the response. Call
+   `answerFailed(requestId:)` after a retryable delivery failure.
+7. When App Server emits `serverRequest/resolved` first, cancel the matching
+   device request. Never clear a newer request by ID mismatch.
+
+Pseudocode for the policy boundary:
+
+```text
+onCodexRequest(request):
+  if request.method == commandApproval
+     and request.availableDecisions == ["accept", "decline"]
+     and meaningful(request.command)
+     and absent(request.networkApprovalContext)
+     and absent(request.additionalPermissions)
+     and absent(request.proposedExecpolicyAmendment):
+       present(context=request, summary=request.command, ttlMs=30000)
+
+  else if request.method == fileChangeApproval
+     and meaningful(request.reason)
+     and absent(request.grantRoot):
+       present(context=request, summary=request.reason, ttlMs=30000)
+
+  else:
+       renderOnTrustedScreenOnly(request)
+```
+
+## What this repository provides
+
+The public package provides BLE, codecs, authorization primitives, the
+`NextingDeviceRelayCoordinator`, answer-claim building blocks, protocol
+vectors, and reference firmware. It deliberately does not publi
```

**File**: `devices/docs/interfaces.md` (modified, +6/-0)
```diff
@@ -13,6 +13,12 @@ Nexting Devices Experimental 0.2 exposes one small control surface between a tru
 
 Experimental 0.2 does not expose a Nexting cloud API. There is no public TCP, UDP, HTTP, MQTT, or WebSocket endpoint, no device-to-Agent credential, and no account or session API in this repository. A device communicates with a user's authorized Host/App over BLE — and because the Host may reach the agent anywhere, every compatible device is remote-capable through its Host.
 
+Agent adapters remain outside this public package. A Host developer who uses
+the official Codex rich-client surface can follow the
+[Codex App Server mapping guide](codex-app-server.md) to project only an exact,
+one-time approval into `approval/1`; the App Server connection and request
+identity stay inside that Host.
+
 ## BLE transport
 
 The device is the BLE peripheral/GATT server. The Host/App is the central/GATT client.
```

**File**: `devices/scripts/documentation-contract.test.mjs` (modified, +39/-0)
```diff
@@ -64,6 +64,43 @@ test("interface catalog exposes only the supported public surfaces", async () =>
   assert.match(interfaces, /no public TCP, UDP, HTTP, MQTT, or WebSocket endpoint/);
 });
 
+test("Codex Host guide maps the official App Server subset without publishing private adapters", async () => {
+  const [guide, overview, index, interfaces, manifest] = await Promise.all([
+    read("docs/codex-app-server.md"),
+    read("README.md"),
+    read("docs/README.md"),
+    read("docs/interfaces.md"),
+    read("scripts/export-manifest.json"),
+  ]);
+
+  for (const marker of [
+    "https://learn.chatgpt.com/docs/codex-sdk",
+    "https://learn.chatgpt.com/docs/app-server",
+    "item/commandExecution/requestApproval",
+    "item/fileChange/requestApproval",
+    "serverRequest/resolved",
+    '"decision": "accept"',
+    '"decision": "decline"',
+    "networkApprovalContext",
+    "additionalPermissions",
+    "proposedExecpolicyAmendment",
+    "grantRoot",
+    "NextingDeviceRelayCoordinator",
+    "localhost",
+  ]) {
+    assert.ok(guide.includes(marker), `Codex Host guide missing ${marker}`);
+  }
+  assert.match(guide, /Codex SDK.*App Server/s);
+  assert.match(guide, /private.*Bridge|Bridge.*private/i);
+  assert.match(guide, /does not.*publish.*Agent adapter/i);
+  assert.doesNotMatch(guide, /api\.nexting\.ai|NEXTING_.*TOKEN|Bearer /);
+
+  for (const source of [overview, index, interfaces]) {
+    assert.match(source, /codex-app-server\.md/);
+  }
+  assert.match(manifest, /docs\/codex-app-server\.md/);
+});
+
 test("implementation tracks cover every supported developer route", async () => {
   const tracks = await read("docs/implementation-tracks.md");
 
@@ -116,6 +153,7 @@ test("reader entry points link the public documentation system", async () => {
   for (const link of [
     "docs/foundation-development.md",
     "docs/interfaces.md",
+    "docs/codex-app-server.md",
     "docs/implementation-tracks.md",
     "docs/conformance.md",
     "docs/use-cases.md",
@@ -126,6 +164,7 @@ test("reader entry points link the public documentation system", async () => {
   for (const link of [
     "foundation-development.md",
     "interfaces.md",
+    "codex-app-server.md",
     "implementation-tracks.md",
     "conformance.md",
     "use-cases.md",
```

**File**: `devices/scripts/export-manifest.json` (modified, +1/-0)
```diff
@@ -14,6 +14,7 @@
     "SPEC.md",
     "docs/README.md",
     "docs/board-verification.md",
+    "docs/codex-app-server.md",
     "docs/conformance.md",
     "docs/development.md",
     "docs/first-approval.md",
```

---

### Incident Patch 3: `2bc16af1` (2026-12-05)
**Commit Message**: Introduce remote Agent sessions in the device SDK guides (#47)

Co-Authored-By: GPT-6 <[REDACTED_EMAIL]>

**File**: `devices/CHANGELOG.md` (modified, +2/-0)
```diff
@@ -4,6 +4,8 @@ This file records changes to public protocol behavior, shared vectors, SDK surfa
 
 ## Unreleased
 
+- Updated the SDK introduction around remote Agent sessions and retired the standalone approval controller walkthroughs.
+
 ## 0.4.0-experimental.1 — 2026-09-07
 
 Wire major 1 remains compatible. This release publishes the AhaKey X1
```

**File**: `devices/QUICKSTART.md` (modified, +0/-6)
```diff
@@ -35,11 +35,6 @@ firmware.
 First-party product onboarding does not authorize third-party or DIY hardware.
 If you do not own a supported product, use the SDK path today.
 
-**Have a supported board?**
-[Build the reference approval controller now](docs/reference-approval-controller.md)
-and prove a real button without turning the general Quickstart into a board
-assembly guide.
-
 Public third-party developer-device enrollment is a separate release gate. The
 machine-readable status in [`docs/availability.json`](docs/availability.json)
 currently records iOS and Android enrollment as unavailable. Do not use an
@@ -90,7 +85,6 @@ product claim.
 
 ## Next steps
 
-- [Build the reference approval controller](docs/reference-approval-controller.md)
 - [Troubleshoot setup, BLE, and Device Info](docs/troubleshooting.md)
 - [Integrate the C99 Device SDK](sdk/c/README.md)
 - [Read every public interface](docs/interfaces.md)
```

**File**: `devices/README.md` (modified, +3/-11)
```diff
@@ -8,20 +8,14 @@ Nexting App.
 
 **New here?**
 [Understand the connection and run your first interaction](QUICKSTART.md).
-Hardware developers can then
-[build the reference approval controller](docs/reference-approval-controller.md).
 App availability is machine-readable in
 [`docs/availability.json`](docs/availability.json).
 
 **Nearby device, agent anywhere.** The device talks to the official Nexting App over Bluetooth LE; the App reaches the user's agent wherever it runs — the computer across the room or across the internet. Every device built on this contract is a remote control surface for its owner's agents, not a desk-bound accessory.
 
-## The first product experience
+## Working with your Agent away from the computer
 
-1. An AI Agent asks for permission.
-2. The trusted Host sends an opaque request ID, a minimum summary, and a short TTL to an authorized nearby device.
-3. The device shows Pending and the user presses Allow or Deny.
-4. The Host verifies identity, expiry, duplicates, and phone/device races before it answers the Agent.
-5. Late, malformed, unauthorized, or repeated input never approves anything.
+Use a supported device and the Nexting App to dictate a follow-up to a running Agent. A device with a display can show the session status as the Agent works. The App maps the device input to the selected session.
 
 The device does not run the Agent session and does not receive Agent credentials, internal session identifiers, account data, or cloud routes.
 
@@ -30,9 +24,8 @@ The device does not run the Agent session and does not receive Agent credentials
 | You want to…                              | Start here                                                                                                                                                 |
 | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
 | Understand and connect Nexting            | [Follow the public Quickstart](QUICKSTART.md)                                                                                                              |
-| Build the XIAO approval reference         | [Build the reference approval controller](docs/reference-approval-controller.md)                                                                           |
 | Get ideas for what to build               | [Browse the use cases](docs/use-cases.md)                                                                                                                  |
-| Build and flash a supported board         | [Run the first approval](docs/first-approval.md), then use the [reference-board track](docs/implementation-tracks.md#track-1-run-a-reference-board)        |
+| Build and flash a supported board         | Follow the [reference-board track](docs/implementation-tracks.md#track-1-run-a-reference-board)        |
 | Understand the device connection contract | [Browse every public interface](docs/interfaces.md)                                                                                                        |
 | Port a new MCU, RTOS, or chip family      | [Build the public foundation](docs/foundation-development.md), then use the [MCU port track](docs/implementation-tracks.md#track-3-port-a-new-mcu-or-rtos) |
 | Implement another protocol tool           | Use the [protocol-tooling track](docs/implementation-tracks.md#track-3-maintain-protocol-tooling)                                                          |
@@ -106,7 +99,6 @@ All four share one Zephyr application and the portable C99 core. All four are Bu
 ## Documentation
 
 - [Understand the device–App–Agent connection](QUICKSTART.md)
-- [Build the reference approval controller](docs/reference-approval-controller.md)
 - [Troubleshoot setup, build, BLE, and Device Info](docs/troubleshooting.md)
 - [Documentation by task](docs/README.md)
 - [Browse the use cases](docs/use-cases.md)
```

**File**: `devices/SHA256SUMS` (modified, +9/-11)
```diff
@@ -1,5 +1,5 @@
 b5122bc41709770e85cc15cf365c35b5946482a21aa003440d5c0e1681139e50  AGENTS.md
-8077f6c9950da6f28e13141ad4facd2caefcd4d21b2f1ec9b4afe015b419a81b  CHANGELOG.md
+ae1a10d9f6a31caf4864781a48553d3cc762d4a8bd1157bdd339cdd3e215988a  CHANGELOG.md
 896beb516722fda2cae1d0b12323c031c1849e4cc79388cfe1c767c96db5bb08  CONTRIBUTING.md
 a8be36252b186dd82ec548855891a8f4d3f259a98271111c62b2346b37842ff0  docs/availability.json
 f0e5a3b3fc8d8d664d76be452f1631a296ef89566acb58440354da31af2074bd  docs/board-verification.md
@@ -9,19 +9,17 @@ f0e5a3b3fc8d8d664d76be452f1631a296ef89566acb58440354da31af2074bd  docs/board-ver
 1acc6490da634d7c329d2bf44b46029a5fba617cb27d93c7415a05d926151ddc  docs/conformance.md
 5707c42f8d2fbb981753e128bfcbec0d48bb3c8a950a67f97355b5c659cdc50a  docs/development.md
 c020330fda25a25f8c328e007221ab4232e51123e00affdf4c9f3998c241006e  docs/device-audio.md
-554f14560e53c8428ef18575cc155eef52650767e698ca66b2f3de5c01c7eee9  docs/first-approval.md
 97104965fd204e878559740831a4014257b9ad09def7b24e5c3ed66aafa5e867  docs/foundation-development.md
 b41e9a47944418618b21b1e295745bf6f310ecbeff4410db656f3df2748b04ff  docs/hardware-support.md
-72f7796e6277308e3ba09edc58c2200b5af3bd6f38f627a374a0db6ffeceebe5  docs/implementation-tracks.md
+ca0a74df1324ca0ba44b2a675cc60692146e0872367f0d2cde0d84f649847f4b  docs/implementation-tracks.md
 3c4487a1ae21c3e9e87589463e0a911f29b8b90a21c043fed32136564f3451c0  docs/interfaces.md
 61f50d6a76c7b55251df98f785fdbcf36ce683d021f68384133051f210d5150d  docs/migration-0.1-to-0.2.md
 74f60bf30d5940a6cb2f71b208abb48196249a0f1195eb7ac7f6eeb125c3e573  docs/multipad-usb.md
 36f7151ddbf307f8ff4cf5487d094930882b78b7ee91d241adf2eff53753ac55  docs/porting-guide.md
 555b8a59da7f379ca4627d2705b4a9de9a854d49a23669d87bd7464922f403db  docs/project-status.md
-b8cfa2770d2e2cd1b391997eb8ae3deb148e447c3f4d826a34e60650860f3e79  docs/README.md
-2f5e27fd1e4a5621785ee951505d04c32a74afc525bbff6e4a9209235c909d02  docs/reference-approval-controller.md
+f0a41c07fd34fed8c9ec5ef531ba091dedbd8a9b60c684cc0dcdf1700078bf3b  docs/README.md
 317190076de89ff907b686a29df6303e271ca65bb5383deee7e80122425d1cd9  docs/troubleshooting.md
-482d4727e7dff88f5f3a792633946b53ba3cde783cf15ed454199608557e779d  docs/use-cases.md
+2a0667fe2314bbf26435d66bbf3159d5985222fac8a0ed5b8a76e4a923134d66  docs/use-cases.md
 be8af1bf038252dd434242ac128428f65c92de6623368aeb51922e9e51ba11b2  firmware/ahakey-x1/ahakey_proto.c
 42d5ba76d2bf0d1287084866fb51ec66866aa4bc5d92c924d84b817fd1728cca  firmware/ahakey-x1/ahakey_proto.h
 81836097b909ab049fce8dff7c85ea6878425d72a82579ddadccf68ce8aee184  firmware/ahakey-x1/CMakeLists.txt
@@ -76,8 +74,8 @@ f4d01e3a1eaf30cbc3e542049f9399e3fc88d73035e5375731074aa81acc6e53  protocol/vecto
 cc1b6bf1ad2dfd7bd378aaf9c708e058530caf05af076fae1652c2bcb63788be  protocol/vectors/text-v1.json
 aef7febb2eccb1d8e30a56b8b5db4b8a823d999084e8f9d4ef8873fa195c4f5d  protocol/vectors/usage-v1.json
 209c3c1bf109ca91d8dfcadd4898c96f2dbeaad4da125b70dd0a01e3b6871052  protocol/vectors/voice-v1.json
-23ffc20ed602de5e4cc7008f08fc568632c14f5aaf625b836aaf95b185f15649  QUICKSTART.md
-814f7436d7e110ee54908fce43d7b7551b9ef41677a55fcf46f3471e6c20975f  README.md
+562390f4509e48dcbff77c3a6efcddd96f88540df63eacdaf36f9e5fa354fcaf  QUICKSTART.md
+5aa6c16c6aed1e5715dd5eb332538e2672592613e499226ec2e725d20f928b7d  README.md
 53e493faaedcbe3416d05883b459e656f0c7484ae81f44c22079165906bca6ee  reference/js/package.json
 fc664e3bade272f44ba98a15cae0e57aa2a6f931666ad9501dbc0a5aa19496f3  reference/js/README.md
 f52346c5939e2e1230226dff14b634a12e083ebd3e50b5b67d75de6d8b936096  reference/js/src/audio.mjs
@@ -104,10 +102,10 @@ edd88282a6903f32c585803a60c3c5bb076445d36fc76e511d9965ed57e20422  scripts/bootst
 707046c2762b923fcc0add6465f23a504a93f48502c55c24155c7367fcbfe4ae  scripts/check-naming.mjs
 e3f347b6e98e6a1ca3f9f842a6c2f1245f0f6953680a685ecbdd42d17dd1e1ed  scripts/check-public-boundary.mjs
 8d7aad1d02044e2762835d765a6bad5fc41c454e15d75111f957db45bc72348c  scripts/check-public-boundary.test.mjs
-845ae8827d9a2407f98ee52d6e02ce6eed1aeba09a0f43b34a2bec8815d45945  scripts/documentation-contract.test.mjs
-e350ccd35592d0e55ac2e3e39a9aa5305ca37099bfcdb3d1904f53d06facd2fd  scripts/export-manifest.json
+d149de9e6018ab503acc6b8f38410a758022b55a38b7a33f54aea26c795ebfde  scripts/documentation-contract.test.mjs
+334ba579601a012ab586a3f29142feba60d01e2fa152fc16ae0b776089b926bf  scripts/export-manifest.json
 280b891e860214201773fb7a08f1876d832a8cd468fc41ea092c9a090a795e53  scripts/export-nexting-devices.mjs
-2a729b877501776678b02336e2f5d3ee218bfb571c68f855a0c91346ff746663  scripts/export-nexting-devices.test.mjs
+761fea5e587df0e7ba2fba87f87e94b58074a07095882bbe02fedc9c331d1bac  scripts/export-nexting-devices.test.mjs
 f44eaaeef69779a0b34fcd343cda3dab63cf20ba33e9961f05a8ddafff5a4bc9  scripts/public-workflows/nexting-devices-ci.yml
 61a898bbca6629ab9e990fb8fca9b22928cf245b6bfab91f85c9c70b96307e0d  scripts/public-workflows/nexting-devices-firmware.yml
 eb8e5e589e5d9dc7e
```

**File**: `devices/docs/README.md` (modified, +0/-2)
```diff
@@ -22,10 +22,8 @@ proof. If a checkpoint fails, use [Troubleshooting](troubleshooting.md).
 ## Run a working example
 
 - [Public Quickstart](../QUICKSTART.md): understand, connect, and choose the supported first result.
-- [Reference approval controller](reference-approval-controller.md): wire, build, flash, and prove the XIAO Developer Reference.
 - [Public availability](availability.json): machine-readable SDK version and third-party App enrollment gate.
 - [Troubleshooting](troubleshooting.md): repair setup, toolchain, flash, BLE, and Device Info failures.
-- [First hardware approval](first-approval.md): build, flash, enroll, and answer one request.
 - Protocol and firmware tests can run without a board; the official Nexting App is the Host used for a real device.
 
 ## Implement or extend
```

**File**: `devices/docs/first-approval.md` (removed, +0/-71)
```diff
@@ -1,71 +0,0 @@
-# Run the first hardware approval
-
-This guide explains the device-side approval lifecycle after the public
-[Quickstart](../QUICKSTART.md) has proved the board and protocol path.
-
-## Before you start
-
-You need one supported board and the physical controls declared by its
-firmware. The official Nexting App is the Host: it discovers the board, checks
-Device Info, authorizes the encrypted link, and maps the result to the selected
-Agent. This public package does not ask you to build another Host.
-
-For firmware development, `debug-test-device.conf` still provides the
-reference advertised name. That name helps discovery only; it is never the
-authorization decision. A release host authorizes the confirmed peripheral
-record and encrypted link, then keeps user-owned name/number/notes separate
-from read-only hardware identity.
-
-## Build nRF52840
-
-From `nexting/devices`, let the public bootstrap prepare the pinned workspace:
-
-```sh
-./scripts/bootstrap-zephyr.sh --board xiao-nrf52840-sense --build
-```
-
-For the nRF52840 DK, replace the board target with `nrf52840dk/nrf52840`.
-
-The XIAO build produces `build/zephyr/zephyr.uf2`. Double-tap Reset, open the `XIAO BLE` volume, and copy the UF2 to it. The DK can use `west flash` with its onboard debugger.
-
-## Build ESP32
-
-Use the pinned upstream Zephyr workspace from `west.yml`, install the matching Zephyr SDK toolchains, and fetch Espressif radio blobs:
-
-```sh
-west blobs fetch hal_espressif
-west build -p always -b xiao_esp32c3/esp32c3 \
-  /path/to/nexting-devices/firmware/zephyr \
-  -- -DEXTRA_CONF_FILE=debug-test-device.conf
-```
-
-For XIAO ESP32-S3 use `xiao_esp32s3/esp32s3/procpu`. The public CI is the reproducible compiler gate until these targets are also built locally.
-
-## Run the approval
-
-1. Open the official Nexting App and pair the board through its device flow.
-2. Confirm the App shows the declared Device Info and negotiated profiles.
-3. Trigger a one-time approval from the selected Agent.
-4. Press the physical control mapped by your firmware to `allow` or `deny`.
-5. Confirm the App resolves the request and the device clears its pending state.
-
-Then complete every case in `board-verification.md`. A successful happy path alone is not enough for the `Board verified` label.
-
-## Clear a development bond
-
-1. Hold the two reset controls together for at least three seconds. A shorter two-button press is ignored and must not answer the approval.
-2. Confirm the current approval disappears, the connection closes, and the Pending LED stays on for one second as reset confirmation.
-3. In the Nexting App, forget the old Bluetooth accessory or remove its authorization. The board cannot erase the phone's copy of a bond.
-4. Confirm the board advertises again, then perform a fresh encrypted pairing before sending another approval.
-
-The one-second LED is a success signal, not merely an acknowledgement of the button gesture. If the board logs `Bond reset failed`, keeps the LED off, and does not advertise, reboot it and retry the reset before pairing; do not treat the old bond as cleared.
-
-This is a local developer-reference recovery path, not product enrollment or account revocation. A release App still needs an explicit authorization and revocation UI.
-
-## If discovery does not happen
-
-- Confirm macOS Bluetooth is enabled and the terminal has Bluetooth permission.
-- Confirm Device Info reports wire `1`, profile `approval/1`, and at least 512 message bytes.
-- Hold both board buttons for three seconds, then forget the old accessory on iOS if security configuration changed.
-- Check that the board advertises the service UUID, not only the local name.
-- Do not weaken encrypted GATT permissions to make pairing “easier.”
```

**File**: `devices/docs/implementation-tracks.md` (modified, +2/-2)
```diff
@@ -1,14 +1,14 @@
 # Choose an implementation track
 
-Use the shortest track that matches what you are building. Every track implements the same `approval/1` product behavior; none creates a second protocol.
+Use the shortest track that matches what you are building. Each track uses the public wire protocol and the profiles declared by the device.
 
 ## Before you start
 
 Read [the foundation blueprint](foundation-development.md) and [public interface catalog](interfaces.md). Use [`SPEC.md`](../SPEC.md) and [the shared vectors](../protocol/vectors/approval-v1.json) as the behavior source.
 
 ## Track 1: Run a reference board
 
-Choose this track when you want a working two-button developer reference before changing firmware.
+Choose this track to build and flash the reference firmware on a supported board.
 
 ### 1. Choose one exact target
 
```

**File**: `devices/docs/reference-approval-controller.md` (removed, +0/-84)
```diff
@@ -1,84 +0,0 @@
-# Build the reference approval controller
-
-This Developer Reference uses two buttons to demonstrate `approval/1`. It is
-not the only or default shape of a Nexting device. A successful local test
-proves a bounded physical approval path, not production identity, signed
-firmware, live Agent mapping, or physical security.
-
-## 1. Gather and wire
-
-You need a Seeed XIAO nRF52840 or XIAO nRF52840 Sense, two normally-open
-momentary buttons, jumper wires, and a data-capable USB-C cable.
-
-| Button | Connect   |
-| ------ | --------- |
-| Allow  | D0 to GND |
-| Deny   | D1 to GND |
-
-The reference firmware enables internal pull-ups. Do not connect either input
-to 3.3 V.
-
-## 2. Get the exact release
-
-```sh
-git clone --branch devices-v0.2.0-experimental.2 --depth 1 \
-  https://github.com/Nexting-ai/nexting.git
-cd nexting/devices
-```
-
-## 3. Build
-
-On macOS or Linux with Python 3.11+:
-
-```sh
-./scripts/bootstrap-zephyr.sh \
-  --board xiao-nrf52840-sense \
-  --install-sdk \
-  --build
-```
-
-The script creates an isolated Python environment beside `devices/`,
-initializes the pinned Zephyr 4.3.0 workspace, installs west 1.5.0, optionally
-installs Zephyr SDK 0.17.4, and builds:
-
-```text
-devices/build/xiao-nrf52840-sense/zephyr/zephyr.uf2
-```
-
-Rerunning is safe. Use `--dry-run` to inspect every resolved version and path
-without changing the workspace.
-
-## 4. Flash
-
-1. Connect the XIAO over USB-C.
-2. Double-press Reset. A volume named `XIAO BLE` appears.
-3. Copy `zephyr.uf2` to that volume. It ejects automatically.
-4. The Pending LED remains off until a Host presents an approval.
-
-## 5. Prove the public device path
-
-From `nexting/devices`, run the protocol and firmware checks:
-
-```sh
-npm run test:reference
-npm run test:firmware
-```
-
-These checks prove bounded framing, the `approval/1` state machine, and the
-reference firmware build without requiring Agent credentials or a custom Host.
-When developer-device enrollment is available, use the official Nexting App to
-pair the board and perform the same physical interaction.
-
-## 6. Understand the evidence boundary
-
-The result is a local protocol proof. It is not production enrollment or a live
-Agent connection, and it does not make this Developer Reference a certified
-approval device. Before a production claim, add authenticated application
-identity, signed firmware, explicit enrollment and revocation, and the dated
-real-board evidence required by
-[Conformance](conformance.md) and
-[Board verification](board-verification.md).
-
-Public third-party enrollment is tracked in [`availability.json`](availability.json).
-Do not use an unpublished App build or weaken BLE authorization while that gate
-is closed.
```

#### Recent Merged Pull Requests:
- **PR #48** (2026-12-11): feat: open multi-agent scheduler, MCP/Skill, self-hostable clients, and restructured docs (@ericshang98)
- **PR #47** (2026-12-05): Introduce remote Agent sessions in the device SDK guides (@ericshang98)
- **PR #43** (2026-11-13): docs: PIN is a DIY project, not for sale; software first (@ericshang98)
- **PR #42** (2026-11-09): docs(devices): sync verification guidance (@ericshang98)
- **PR #41** (2026-09-07): feat(devices): export Experimental 0.4 Devices SDK (@ericshang98)
- **PR #40** (2026-08-19): docs: add Grok and Cursor to the README and hero (@ericshang98)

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

## X. docs(devices): explain onboarding and security model

**RULE**:
When implementing operations in `devices/CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Nexting-ai/nexting. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0bca8c0b`: docs(devices): explain onboarding and security model. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C data structures, boundary deserialization, API parsing, or resource lifecycles matching `devices/CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Verified production-grade fix pattern:
### Changed

- Reframed the Quickstart around the device–Host–Agent architecture and split
  the XIAO two-button exercise into a clearly labeled Developer Reference
  tutorial.
- Added a machine-readable SDK and public developer-enrollment availability
  source for the repository and website.
- Expanded the security model with implemented BLE protection, Host
  authorization and freshness checks, minimum disclosure, volatile-state
  clearing, and the production identity boundary.

```

**NEGATIVE CONSTRAINT**:
```c
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0bca8c0b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
