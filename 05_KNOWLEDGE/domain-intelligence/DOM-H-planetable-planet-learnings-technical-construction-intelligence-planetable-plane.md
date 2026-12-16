# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: planetable-planet-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "planetable-planet-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T00:00:13.895Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-planetable-planet-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [planetable-planet-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T00:00:13.895Z`  
> **Learning ID**: `LEARN-EVO-planetable-planet-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from planetable-planet-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/planetable-planet-learnings.md`  
> **Source**: github ([https://github.com/Planetable/Planet](https://github.com/Planetable/Planet))  
> **Source Version**: `9fb630f0`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T00:00:03.696Z  
> **Learning ID**: `learn-github-planetable-planet`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Planetable/Planet

> **Canonical Artifact**: `07_PROJECT_LEARNING/planetable-planet-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Planetable/Planet](https://github.com/Planetable/Planet))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T00:00:03.691Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Planetable/Planet`
- **Description**: Build and host decentralized blogs and websites on your Mac
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1808 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Planet/Helper/ENSUtils.swift`
```
import Foundation
import os

struct ENSUtils {
    static func isIPNS(_ str: String) -> Bool {
        if !str.hasPrefix("k") {
            return false
        }
        if str.hasPrefix("k51") && str.count == 62 {
            return true
        }
        if str.hasPrefix("k2") && str.count == 56 {
            return true
        }
        return false
    }

    static func getCID(from contenthash: URL) async throws -> String? {
        if contenthash.scheme?.lowercased() == "ipns" {
            let ipns = String(contenthash.absoluteString.dropFirst("ipns://".count))
            return try await IPFSDaemon.shared.resolveIPNSorDNSLink(name: ipns)
        } else if contenthash.scheme?.lowercased() == "ipfs" {
            return String(contenthash.absoluteString.dropFirst("ipfs://".count))
        }
        // unsupported contenthash scheme
        return nil
    }
}

```

### Core Architecture Module: `Planet/Helper/FeedUtils.swift`
```
import AppKit
import Foundation
import FeedKit
import SwiftSoup

struct AvailableFeed: Codable {
    let url: String
    let mime: String
}

struct FeedDiscoveryResult {
    let feedData: Data?
    let feedURL: URL?
    let htmlDocument: Document?
    let htmlURL: URL?
}

struct FeedUtils {
    private struct HTMLAvatarCandidate: Sendable {
        let url: URL
        let source: String
        let sourceRank: Int
    }

    private struct DownloadedHTMLAvatarCandidate: Sendable {
        let candidate: HTMLAvatarCandidate
        let data: Data
    }

    private struct AvatarDownloadTimeoutError: Error {}

    private static let htmlAvatarDownloadTimeout: TimeInterval = 2.0
    private static let maxHTMLAvatarCandidates = 12

    static func isFeed(mime: String) -> Bool {
        mime.contains("application/xml")
            || mime.contains("text/xml")
            || mime.contains("application/atom+xml")
            || mime.contains("application/rss+xml")
            || mime.contains("application/json")
            || mime.contains("application/feed+json")
    }

    static func getHTMLDocument(url: URL) async throws -> Document? {
        guard let (data, _) = try? await URLSession.shared.data(from: url)
        else {
            return nil
        }
        guard let htmlString = String(data: data, encoding: .utf8)
        else {
            return nil
        }
        return try? SwiftSoup.parse(htmlString)
    }

    // TODO: Make an UI for this choice
    static func selectBestFeed(_ feeds: [AvailableFeed]) -> AvailableFeed? {
        if feeds.count == 1 {
            if let feed = feeds.first {
                return feed
            }
        }
        for feed in feeds {
            if feed.mime.contains("json") {
                return feed
            }
        }
        if let feed = feeds.first {
            return feed
        }
        return nil
    }

    static func findFeed(url: URL) async throws -> FeedDiscoveryResult {
        guard let (data, response) = try? await URLSession.shared.data(from: url) else {
            throw PlanetError.NetworkError
        }
        guard let httpResponse = response as? HTTPURLResponse,
              httpResponse.ok,
              let mime = httpResponse.mimeType?.lowercased()
        else {
            return FeedDiscoveryResult(
                feedData: nil,
                feedURL: nil,
                htmlDocument: nil,
                htmlURL: nil
            )
        }
        if isFeed(mime: mime) {
            return FeedDiscoveryResult(
                feedData: data,
                feedURL: url,
                htmlDocument: nil,
                htmlURL: nil
            )
        }
        if mime.contains("text/html") {
            // parse HTML and find <link rel="alternate">
            guard let homepageHTML = String(data: data, encoding: .utf8),
                  let soup = try? SwiftSoup.parse(homepageHTML)
            else {
                return FeedDiscoveryResult(
                    feedData: nil,
                    feedURL: nil,
                    htmlDocument: nil,
                    htmlURL: nil
                )
            }
            let availableFeeds = try soup.select("link[rel=alternate]")
                .compactMap { elem in
                    let mime = try? elem.attr("type")
                    let href = try? elem.attr("href")
                    if let mime = mime, let href = href, isFeed(mime: mime) {
                        let availableFeedURLString = URL(string: href, relativeTo: url)?.absoluteString
                        if let urlString = availableFeedURLString {
                            return AvailableFeed(url: urlString, mime: mime)
                        }
                    }
                    return nil
                }
            debugPrint("FeedUtils: availableFeeds: \(availableFeeds)")
            if availableFeeds.count == 0 {
                return FeedDiscoveryResult(
                    feedData: nil,
                    feedURL: nil,
                    htmlDocument: soup,
                    htmlURL: url
                )
            }
            guard let bestFeed = selectBestFeed(availableFeeds) else {
                return FeedDiscoveryResult(
                    feedData: nil,
                    feedURL: nil,
                    htmlDocument: soup,
                    htmlURL: url
                )
            }
            debugPrint("FeedUtils: proceeds with the selection: \(bestFeed)")
            guard let feedURL = URL(string: bestFeed.url) else {
                return FeedDiscoveryResult(
                    feedData: nil,
                    feedURL: nil,
                    htmlDocument: soup,
                    htmlURL: url
                )
            }
            // fetch feed
            guard let (data, response) = try? await URLSession.shared.data(from: feedURL) else {
                throw PlanetError.NetworkError
            }
            guard let httpResponse = response as? HTTPURLResponse,
                  httpResponse.ok
            else {
                return FeedDiscoveryResult(
                    feedData: nil,
                    feedURL: nil,
                    htmlDocument: soup,
                    htmlURL: url
                )
            }
            return FeedDiscoveryResult(
                feedData: data,
                feedURL: feedURL,
                htmlDocument: soup,
                htmlURL: url
            )
        }
        // unknown HTTP response
        return FeedDiscoveryResult(
            feedData: nil,
            feedURL: nil,
            htmlDocument: nil,
            htmlURL: nil
        )
    }

    static func findAvatarFromHTMLImages(htmlDocument: Document, htmlURL: URL) async throws -> Data? {
        let candidates = try htmlAvatarCandidates(htmlDocument: htmlDocument, htmlURL: htmlURL)
        guard !candidates.isEmpty else {
            return nil
        }

        let downloads = await downloadHTMLAvatarCandidates(candidates)
        guard let bestDownload = downloads.max(by: { lhs, rhs in
            if lhs.data.count == rhs.data.count {
                return lhs.candidate.sourceRank < rhs.candidate.sourceRank
            }
            return lhs.data.count < rhs.data.count
        })
        else {
            return nil
        }

        debugPrint(
            "FeedAvatar: selected \(bestDownload.candidate.source) at \(bestDownload.candidate.url.absoluteString) (\(bestDownload.data.count) bytes)"
        )
        return bestDownload.data
    }

    private static func htmlAvatarCandidates(htmlDocument: Document, htmlURL: URL) throws -> [HTMLAvatarCandidate] {
        var candidates: [HTMLAvatarCandidate] = []

        for elem in try htmlDocument.select("meta[content]").array() {
            guard let content = try? elem.attr("content"),
                  let avatarURL = avatarURL(from: content, relativeTo: htmlURL)
            else {
                continue
            }

            let property = (try? elem.attr("property").lowercased()) ?? ""
            let name = (try? elem.attr("name").lowercased()) ?? ""
            let itemprop = (try? elem.attr("itemprop").lowercased()) ?? ""
            let itempropTokens = itemprop.split(separator: " ").map(String.init)

            if property == "og:image" {
                candidates.append(HTMLAvatarCandidate(url: avatarURL, source: "og:image", sourceRank: 4000))
            }
            else if property == "twitter:image" || name == "twitter:image" {
                candidates.append(HTMLAvatarCandidate(url: avatarURL, source: "twitter:image", sourceRank: 3500))
            }
            else if itempropTokens.contains("logo") {
                candidates.append(HTMLAvatarCandidate(url: avatarURL, source: "itemprop=logo", sourceRank: 3000))
            }
        }

        let iconElems = try htmlDocument.select("link[rel][href]").array().filter { elem in
            guard let rel = try? elem.attr("rel").lowercased() else {
                return false
            }
            return rel.contains("icon")
        }

        for elem in iconElems.sorted(by: { elemA, elemB in
            iconScore(for: elemA) > iconScore(for: elemB)
        }) {
            guard let avatarURLString = try? elem.attr("href"),
                  let avatarURL = avatarURL(from: avatarURLString, relativeTo: htmlURL)
            else {
                continue
            }

            let rel = (try? elem.attr("rel")) ?? "icon"
            let sourceRank = min(iconScore(for: elem), 1000)
            candidates.append(HTMLAvatarCandidate(url: avatarURL, source: "link rel=\(rel)", sourceRank: sourceRank))
        }

        var seen: Set<String> = []
        return candidates.filter { candidate in
            seen.insert(candidate.url.absoluteString).inserted
        }
    }

    private static func avatarURL(from string: String, relativeTo htmlURL: URL) -> URL? {
        let trimmed = string.trimmingCharacters(in: .whitespacesAndNewlines)
        guard !trimmed.isEmpty,
              !trimmed.lowercased().hasPrefix("data:")
        else {
            return nil
        }

        return URL(string: trimmed, relativeTo: htmlURL)?.absoluteURL
    }

    private static func iconScore(for element: Element) -> Int {
        guard let sizes = try? element.attr("sizes").lowercased() else {
            return 0
        }
        if sizes == "any" {
            return Int.max
        }
        let bestSize = sizes
            .split(separator: " ")
            .compactMap { size -> Int? in
                let components = size.split(separator: "x")
                guard let first = components.first else {
                    return nil
                }
                return Int(first)
            }
            .max()
        return bestSize ?? 0
    }

    private static func downloadHTMLAvatarCandidates(_ candidates: [HTMLAvatarCandidate]) async -> [DownloadedHTMLAv
```

### Core Architecture Module: `Planet/Helper/JSONUtils.swift`
```
import Foundation

struct SerializationError: Error {
}

extension Decoder {
    func getContext<T>(key: String) throws -> T {
        let infoKey = CodingUserInfoKey(rawValue: key)!
        if let context = userInfo[infoKey] as? T {
            return context
        }
        throw SerializationError()
    }
}

extension JSONDecoder {
    static let shared = JSONDecoder()

    func setContext<T>(_ context: T, key: String) {
        let infoKey = CodingUserInfoKey(rawValue: key)!
        userInfo[infoKey] = context
    }
}

extension JSONEncoder {
    static let shared: JSONEncoder = {
        let encoder = JSONEncoder()
        encoder.outputFormatting = [
            .sortedKeys,
            .prettyPrinted,
            .withoutEscapingSlashes
        ]
        return encoder
    }()
}

```

### Core Architecture Module: `Planet/Helper/MarkdownUtils.swift`
```
import Foundation
import HTMLEntities
import Stencil
import SwiftSoup
import libcmark_gfm

struct StencilExtension {
    static let escapeJSTable: [Character: String] = {
        var table: [Character: String] = [
            "\\": "\\u005C",
            "'": "\\u0027",
            "\"": "\\u0022",
            ">": "\\u003E",
            "<": "\\u003C",
            "&": "\\u0026",
            "=": "\\u003D",
            "-": "\\u002D",
            ";": "\\u003B",
            "\u{2028}": "\\u2028",
            "\u{2029}": "\\u2029",
        ]
        for i in 0..<32 {
            let char = Character(Unicode.Scalar(i)!)
            let escapedString = String(format: "\\u%04X", i)
            table[char] = escapedString
        }
        return table
    }()

    static let common: Extension = {
        let ext = Extension()
        ext.registerFilter("md2html") { value in
            if let value = value,
                let md = value as? String
            {
                if let html = CMarkRenderer.renderMarkdownHTML(markdown: md) {
                    return html
                }
            }
            return value
        }
        ext.registerFilter("absoluteImageURL") { (value: Any?, arguments: [Any?]) in
            if let input = value as? String,
                let doc = try? SwiftSoup.parseBodyFragment(input)
            {
                let images = try? doc.select("img")
                if let images = images {
                    for image in images {
                        // A browser drops the spaces around a src, so " a.png" is a.png
                        if let src = try? image.attr("src").trimmingCharacters(in: StencilExtension.htmlWhitespace) {
                            if !StencilExtension.isArticleRelative(src) {
                                continue
                            }
                            else {
                                // Convert relative img src to absolute full URL
                                if arguments.count > 1,
                                    let site = arguments[0] as? String,
                                    let articleID = arguments[1] as? UUID
                                {
                                    let prefix = "\(site)/\(articleID.uuidString)/"
                                    let absoluteURL = prefix + src
                                    let _ = try? image.attr("src", absoluteURL)
                                }
                            }
                        }
                    }
                }
                if let output = try? doc.body()?.html() {
                    return output
                }
            }
            return value
        }
        ext.registerFilter("formatDate") { value in
            if let value = value,
                let date = value as? Date
            {
                let format = DateFormatter()
                format.dateStyle = .medium
                format.timeStyle = .medium
                return format.string(from: date)
            }
            return value
        }
        ext.registerFilter("formatDateC") { value in
            if let value = value,
                let date = value as? Date
            {
                let formatter = DateFormatter()
                formatter.dateFormat = "yyyy-MM-dd'T'HH:mm:ssZZZZZ"
                let formattedDate = formatter.string(from: date)
                return formattedDate
            }
            return value
        }
        ext.registerFilter("ymd") { value in
            if let value = value,
                let date = value as? Date
            {
                let format = DateFormatter()
                format.dateStyle = .medium
                format.timeStyle = .none
                return format.string(from: date)
            }
            return value
        }
        ext.registerFilter("mdyydot") { value in
            if let value = value,
                let date = value as? Date
            {
                let formatter = DateFormatter()
                formatter.dateFormat = "M.d.yy"
                let formattedDate = formatter.string(from: date)
                return formattedDate
            }
            return value
        }
        ext.registerFilter("hhmmss") { value in
            if let value = value,
                let seconds = value as? Int
            {
                let hours = seconds / 3600
                let minutes = (seconds % 3600) / 60
                let seconds = seconds % 60
                return String(format: "%02d:%02d:%02d", hours, minutes, seconds)
            }
            return "00:00:00"
        }
        ext.registerFilter("rfc822") { value in
            if let value = value,
                let date = value as? Date
            {
                let RFC822DateFormatter = DateFormatter()
                RFC822DateFormatter.locale = Locale(identifier: "en_US_POSIX")
                RFC822DateFormatter.dateFormat = "EEE, dd MMM yyyy HH:mm:ss Z"
                return RFC822DateFormatter.string(from: date)
            }
            return value
        }
        ext.registerFilter("escapejs") { value in
            if let value = value,
                let str = value as? String
            {
                var escapedString = ""
                for char in str {
                    if let escapedChar = escapeJSTable[char] {
                        escapedString.append(escapedChar)
                    }
                    else {
                        escapedString.append(char)
                    }
                }
                return escapedString
            }
            return ""
        }
        ext.registerFilter("escape") { value in
            if let value = value,
                let str = value as? String
            {
                return str.htmlEscape()
            }
            return value
        }
        return ext
    }()

    /// The ASCII whitespace HTML strips from both ends of a URL attribute.
    static let htmlWhitespace = CharacterSet(charactersIn: " \t\n\r\u{0C}")

    /// Whether an image source names a file beside the article, the only kind
    /// absoluteImageURL moves: not empty, not from the root or another host
    /// (/ or //), not a query or fragment alone, and with no scheme (https:,
    /// data:, ipfs:). A scheme is what a browser reads as one, a letter then
    /// letters, digits, + - or . up to the first colon, so "Shot 10:30.png"
    /// is still a file.
    static func isArticleRelative(_ src: String) -> Bool {
        guard let first = src.unicodeScalars.first, !"/?#".unicodeScalars.contains(first) else {
            return false
        }
        guard let colon = src.unicodeScalars.firstIndex(of: ":"), colon != src.unicodeScalars.startIndex else {
            return true
        }
        for (i, c) in src.unicodeScalars[..<colon].enumerated() {
            let letter = ("a"..."z").contains(c) || ("A"..."Z").contains(c)
            let other = ("0"..."9").contains(c) || c == "+" || c == "-" || c == "."
            if !letter && (i == 0 || !other) {
                return true
            }
        }
        return false
    }
}

struct CMarkRenderer {
    // cmark_gfm_core_extensions_ensure_registered() is not thread-safe: concurrent first calls
    // register the extensions more than once, which renumbers the global table node types under
    // any parse in flight and trips cmark's assertions. A static let is initialized exactly once.
    private static let registerExtensions: Void = {
        cmark_gfm_core_extensions_ensure_registered()
    }()

    static func replaceYouTubeLinks(_ text: String) -> String {
        let pattern = #"https?:\/\/(?:www\.)?youtu(?:be\.com\/watch\?v=|\.be\/)([\w\-\_]*)(&(amp;)?‌​[\w\?‌​=]*)?"#

        do {
            let regex = try NSRegularExpression(pattern: pattern, options: [])
            let newText = regex.stringByReplacingMatches(in: text, options: [], range: NSRange(location: 0, length: text.utf16.count), withTemplate: "<iframe width=\"100%\" style=\"aspect-ratio: 16/9\" src=\"https://www.youtube.com/embed/$1\" title=\"YouTube Video\" frameborder=\"0\" allow=\"accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture\" allowfullscreen></iframe>")
            return newText
        } catch {
            debugPrint("Invalid regex pattern")
            return text
        }
    }

    // Reference: https://github.com/tw93/MiaoYan/blob/master/Mac/Business/Markdown.swift
    static func renderMarkdownHTML(markdown: String) -> String? {
        // Process 1: Replace all YouTube links with embed code
        let inputText: String = CMarkRenderer.replaceYouTubeLinks(markdown)

        _ = registerExtensions

        guard let parser = cmark_parser_new(CMARK_OPT_FOOTNOTES) else { return nil }
        defer { cmark_parser_free(parser) }

        for name in ["table", "autolink", "strikethrough", "tasklist"] {
            if let ext = cmark_find_syntax_extension(name) {
                cmark_parser_attach_syntax_extension(parser, ext)
            }
        }

        cmark_parser_feed(parser, inputText, inputText.utf8.count)

        guard let node = cmark_parser_finish(parser) else { return nil }
        defer { cmark_node_free(node) }

        // use GitHub flavored rules: render line break in <p> as <br>
        // Reference: https://github.com/theacodes/cmarkgfm/blob/master/README.rst#advanced-usage
        guard let htmlBuffer = cmark_render_html(node, CMARK_OPT_UNSAFE | CMARK_OPT_HARDBREAKS, nil) else { return nil }
        defer { free(htmlBuffer) }

        guard let html = String(validatingUTF8: htmlBuffer) else { return nil }
        return html
    }
}

```

### Core Architecture Module: `Planet/Helper/PodcastUtils.swift`
```
//
//  PodcastUtils.swift
//  Planet
//
//  Created by Xin Liu on 10/8/22.
//

import Foundation

struct PodcastUtils {
    static let categories: [String: [String]] = [
        "Arts": [
            "Books",
            "Design",
            "Fashion & Beauty",
            "Food",
            "Performing Arts",
            "Visual Arts"
        ],
        "Business": [
            "Careers",
            "Entrepreneurship",
            "Investing",
            "Management",
            "Marketing",
            "Non-Profit"
        ],
        "Comedy": [
            "Comedy Interviews",
            "Improv",
            "Stand-Up"
        ],
        "Education": [
            "Courses",
            "How To",
            "Language Learning",
            "Self-Improvement"
        ],
        "Fiction": [
            "Comedy Fiction",
            "Drama",
            "Science Fiction"
        ],
        "Government": [
        ],
        "History": [
        ],
        "Health & Fitness": [
            "Alternative Health",
            "Fitness",
            "Medicine",
            "Mental Health",
            "Nutrition",
            "Sexuality"
        ],
        "Kids & Family": [
            "Education for Kids",
            "Parenting",
            "Pets & Animals",
            "Stories for Kids"
        ],
        "Leisure": [
            "Animation & Manga",
            "Automotive",
            "Aviation",
            "Crafts",
            "Games",
            "Hobbies",
            "Home & Garden",
            "Video Games"
        ],
        "Music": [
            "Music Commentary",
            "Music History",
            "Music Interviews"
        ],
        "News": [
            "Business News",
            "Daily News",
            "Entertainment News",
            "News Commentary",
            "Politics",
            "Sports News",
            "Tech News"
        ],
        "Religion & Spirituality": [
            "Buddhism",
            "Christianity",
            "Hinduism",
            "Islam",
            "Judaism",
            "Religion",
            "Spirituality"
        ],
        "Science": [
            "Astronomy",
            "Chemistry",
            "Earth Sciences",
            "Life Sciences",
            "Mathematics",
            "Natural Sciences",
            "Nature",
            "Physics",
            "Social Sciences"
        ],
        "Society & Culture": [
            "Documentary",
            "Personal Journals",
            "Philosophy",
            "Places & Travel",
            "Relationships"
        ],
        "Sports": [
            "Baseball",
            "Basketball",
            "Cricket",
            "Fantasy Sports",
            "Football",
            "Golf",
            "Hockey",
            "Rugby",
            "Soccer",
            "Swimming",
            "Tennis",
            "Volleyball",
            "Wilderness",
            "Wrestling"
        ],
        "Technology": [
        ],
        "True Crime": [
        ],
        "TV & Film": [
            "After Shows",
            "Film History",
            "Film Interviews",
            "Film Reviews",
            "TV Reviews"
        ]
    ]
}

```

### Core Architecture Module: `Planet/Helper/URLUtils.swift`
```
//
//  URLUtils.swift
//  Planet
//
//  Created by Shu Lyu on 2022-05-07.
//

import Cocoa
import Foundation
import ImageIO

struct URLUtils {
    private static func userDirectory(_ directory: FileManager.SearchPathDirectory) -> URL {
        do {
            return try FileManager.default.url(
                for: directory,
                in: .userDomainMask,
                appropriateFor: nil,
                create: true
            )
        }
        catch {
            debugPrint("Failed to resolve user directory \(directory): \(error)")
            return FileManager.default.urls(for: directory, in: .userDomainMask).first
                ?? FileManager.default.temporaryDirectory
        }
    }

    static let applicationSupportPath = userDirectory(.applicationSupportDirectory)

    static let documentsPath = userDirectory(.documentDirectory)

    static let cachesPath = userDirectory(.cachesDirectory)

    static let legacyPlanetsPath = applicationSupportPath.appendingPathComponent(
        "planets",
        isDirectory: true
    )

    static let legacyTemplatesPath = applicationSupportPath.appendingPathComponent(
        "templates",
        isDirectory: true
    )

    static let legacyDraftPath = applicationSupportPath.appendingPathComponent(
        "drafts",
        isDirectory: true
    )

    static func repoPath() -> URL {
        if let libraryLocation = UserDefaults.standard.string(forKey: .settingsLibraryLocation),
            FileManager.default.fileExists(atPath: libraryLocation)
        {
            let libraryURL = URL(fileURLWithPath: libraryLocation)
            let planetURL = libraryURL.appendingPathComponent("Planet", isDirectory: true)
            if FileManager.default.fileExists(atPath: planetURL.path) {
                do {
                    let bookmarkKey = libraryURL.path.md5()
                    if let bookmarkData = UserDefaults.standard.data(forKey: bookmarkKey) {
                        var isStale = false
                        let url = try URL(
                            resolvingBookmarkData: bookmarkData,
                            options: .withSecurityScope,
                            relativeTo: nil,
                            bookmarkDataIsStale: &isStale
                        )
                        if isStale {
                            let updatedBookmarkData = try url.bookmarkData(
                                options: .withSecurityScope,
                                includingResourceValuesForKeys: nil,
                                relativeTo: nil
                            )
                            UserDefaults.standard.set(updatedBookmarkData, forKey: bookmarkKey)
                        }
                        if url.startAccessingSecurityScopedResource() {
                            return planetURL
                        }
                        else {
                            UserDefaults.standard.removeObject(forKey: .settingsLibraryLocation)
                            debugPrint(
                                "failed to start accessing security scoped resource, abort & restore to default."
                            )
                        }
                    }
                }
                catch {
                    UserDefaults.standard.removeObject(forKey: .settingsLibraryLocation)
                    debugPrint(
                        "failed to get planet library location: \(error), restore to default."
                    )
                }
            }
            else {
                UserDefaults.standard.removeObject(forKey: .settingsLibraryLocation)
            }
        }
        return Self.defaultRepoPath
    }

    static let defaultRepoPath: URL = {
        let url = Self.documentsPath.appendingPathComponent("Planet", isDirectory: true)
        try? FileManager.default.createDirectory(at: url, withIntermediateDirectories: true)
        return url
    }()

    static let temporaryPath: URL = {
        let url = Self.cachesPath.appendingPathComponent("tmp", isDirectory: true)
        try? FileManager.default.createDirectory(at: url, withIntermediateDirectories: true)
        return url
    }()
}

struct AIEndpointSecurityPolicy {
    private static let allowedInsecureIPv4Ranges: [(network: UInt32, mask: UInt32)] = [
        (network: 0x7F000000, mask: 0xFF000000),
        (network: 0x0A000000, mask: 0xFF000000),
        (network: 0x64000000, mask: 0xFF000000),
        (network: 0xC0A80000, mask: 0xFFFF0000),
    ]

    static let insecureHTTPErrorDescription = L10n(
        "HTTP AI endpoints are only allowed for localhost, 127.0.0.0/8, 10.0.0.0/8, 100.0.0.0/8, and 192.168.0.0/16. Use HTTPS for other hosts."
    )

    static func modelsURL(base: String) throws -> URL {
        try endpointURL(base: base, pathComponents: ["models"])
    }

    static func chatCompletionsURL(base: String) throws -> URL {
        try endpointURL(base: base, pathComponents: ["chat", "completions"])
    }

    private static func endpointURL(base: String, pathComponents: [String]) throws -> URL {
        let trimmedBase = base.trimmingCharacters(in: .whitespacesAndNewlines)
        guard let baseURL = URL(string: trimmedBase) else {
            throw validationError(L10n("Invalid URL"))
        }
        guard let scheme = baseURL.scheme?.lowercased(), scheme == "http" || scheme == "https" else {
            throw validationError(L10n("Invalid URL"))
        }
        guard let host = baseURL.host?.lowercased(), !host.isEmpty else {
            throw validationError(L10n("Invalid URL"))
        }
        if scheme == "http" && !isAllowedInsecureHost(host) {
            throw validationError(insecureHTTPErrorDescription)
        }
        return pathComponents.reduce(baseURL) { partialURL, pathComponent in
            partialURL.appendingPathComponent(pathComponent)
        }
    }

    private static func isAllowedInsecureHost(_ host: String) -> Bool {
        if host == "localhost" {
            return true
        }
        guard let address = ipv4Address(host) else {
            return false
        }
        return allowedInsecureIPv4Ranges.contains { range in
            (address & range.mask) == range.network
        }
    }

    private static func ipv4Address(_ host: String) -> UInt32? {
        let octets = host.split(separator: ".", omittingEmptySubsequences: false)
        guard octets.count == 4 else {
            return nil
        }

        var address: UInt32 = 0
        for octet in octets {
            guard let value = UInt8(String(octet)) else {
                return nil
            }
            address = (address << 8) | UInt32(truncatingIfNeeded: value)
        }
        return address
    }

    private static func validationError(_ description: String) -> NSError {
        NSError(
            domain: "PlanetAIEndpointSecurityPolicy",
            code: 1,
            userInfo: [NSLocalizedDescriptionKey: description]
        )
    }
}

extension URL {
    var isHTTP: Bool {
        if let scheme = scheme?.lowercased(),
            scheme == "http" || scheme == "https"
        {
            return true
        }
        return false
    }

    var isImage: Bool {
        let ext = pathExtension.lowercased()
        return ["jpg", "jpeg", "png", "gif", "webp", "heic", "heif", "avif", "svg", "tiff", "bmp"].contains(ext)
    }

    var pathQueryFragment: String {
        var s = path
        if let query = query {
            s += "?\(query)"
        }
        if let fragment = fragment {
            s += "#\(fragment)"
        }
        return s
    }

    var isPlanetLink: Bool {
        let components = URLComponents(url: self, resolvingAgainstBaseURL: false)
        if components?.scheme == "planet" && !isPlanetWindowGroupLink {
            return true
        }
        return false
    }

    var isPlanetWindowGroupLink: Bool {
        let windowGroups: [String] = [
            "planet://Template"
        ]
        return windowGroups.contains(self.absoluteString)
    }

    var asNSImage: NSImage {
        let ext = pathExtension.lowercased()
        if ["jpg", "jpeg", "png", "gif", "tiff", "bmp"].contains(ext),
            let image = NSImage(contentsOf: self)
        {
            return image
        }
        if let rep = NSWorkspace.shared.icon(forFile: self.path)
            .bestRepresentation(
                for: NSRect(x: 0, y: 0, width: 128, height: 128),
                context: nil,
                hints: nil
            )
        {
            let image = NSImage(size: rep.size)
            image.addRepresentation(rep)
            return image
        }
        return NSImage()
    }

    var isJPEG: Bool {
        return pathExtension.lowercased() == "jpg" || pathExtension.lowercased() == "jpeg"
    }

    func removeGPSInfo() {
        do {
            let data = try Data(contentsOf: self)
            guard let source = CGImageSourceCreateWithData(data as CFData, nil) else { return }
            let count = CGImageSourceGetCount(source)
            guard let type = CGImageSourceGetType(source) else { return }
            let mutableData = NSMutableData()
            guard let destination = CGImageDestinationCreateWithData(
                mutableData,
                type,
                count,
                nil
            ) else { return }
            for i in 0..<count {
                guard let image = CGImageSourceCreateImageAtIndex(source, i, nil) else { continue }
                let properties =
                    CGImageSourceCopyPropertiesAtIndex(source, i, nil) as? [CFString: Any] ?? [:]
                var newProperties = properties
                newProperties.removeValue(forKey: kCGImagePropertyGPSDictionary)
                // newProperties.removeValue(forKey: kCGImagePropertyExifDictionary)
                // newProperties.removeValue(forKey: kCGImagePropertyTIFFDictionary)
                CGImageDestinationAddImage(destination, imag
```

### Core Architecture Module: `Planet/Helper/ViewUtils.swift`
```
import SwiftUI

extension NSTextField {
    // remove focus glow (blue ring) from text field
    // Reference: https://developer.apple.com/forums/thread/124617
    open override var focusRingType: NSFocusRingType {
        get { .none }
        set {}
    }
}

extension NSImage {
    func getLargestCenterSquare() -> NSRect {
        let width = size.width
        let height = size.height
        let min = min(width, height)
        let x = (width - min) / 2
        let y = (height - min) / 2
        return NSRect(x: x, y: y, width: min, height: min)
    }

    /// Return a circularized NSImage
    func circleCropped() -> NSImage {
        let imageSize = self.size
        let radius = min(imageSize.width, imageSize.height) / 2
        let circlePath = NSBezierPath(
            ovalIn: CGRect(
                x: (imageSize.width - 2 * radius) / 2,
                y: (imageSize.height - 2 * radius) / 2,
                width: 2 * radius,
                height: 2 * radius
            )
        )

        let imageRect = CGRect(origin: .zero, size: imageSize)
        let newImage = NSImage(size: imageSize)

        newImage.lockFocus()
        NSGraphicsContext.current?.imageInterpolation = .high
        circlePath.addClip()
        self.draw(at: CGPoint.zero, from: imageRect, operation: .sourceOver, fraction: 1.0)
        newImage.unlockFocus()

        return newImage
    }

    // Resize image reference: https://stackoverflow.com/a/42915296/12861158
    // Crop the largest center square of the image, and shrink if it is bigger than the given size
    // Example when resize with max length of 160:
    // 300x200 -> center square: (50, 0) to (250, 200) -> resize to 160x160
    // 100x120 -> center square: (0, 10) to (100, 110) -> no resize, 100x100
    // TODO: SwiftUI Image has `resizable` and `aspectRatio` modifier, check if these options can resize image for us
    func resizeSquare(maxLength: Int) -> NSImage? {
        let sourceRect = getLargestCenterSquare()
        let resizeLength = min(maxLength, Int(sourceRect.width))
        let resizeSize = NSSize(width: resizeLength, height: resizeLength)
        let targetRect = NSRect(x: 0, y: 0, width: resizeLength, height: resizeLength)

        if let bitmapRep = NSBitmapImageRep(
            bitmapDataPlanes: nil,
            pixelsWide: resizeLength,
            pixelsHigh: resizeLength,
            bitsPerSample: 8,
            samplesPerPixel: 4,
            hasAlpha: true,
            isPlanar: false,
            colorSpaceName: .deviceRGB,
            bytesPerRow: 0,
            bitsPerPixel: 0
        ) {
            bitmapRep.size = resizeSize
            NSGraphicsContext.saveGraphicsState()
            NSGraphicsContext.current = NSGraphicsContext(bitmapImageRep: bitmapRep)
            draw(in: targetRect, from: sourceRect, operation: .copy, fraction: 1.0)
            NSGraphicsContext.restoreGraphicsState()
            let resizedImage = NSImage(size: resizeSize)
            resizedImage.addRepresentation(bitmapRep)
            return resizedImage
        }
        return nil
    }

    var PNGData: Data? {
        if let tiff = tiffRepresentation,
            let bitmap = NSBitmapImageRep(data: tiff),
            let png = bitmap.representation(using: .png, properties: [:])
        {
            return png
        }
        return nil
    }

    var JPEGData: Data? {
        if let tiff = tiffRepresentation,
            let bitmap = NSBitmapImageRep(data: tiff),
            let jpeg = bitmap.representation(using: .jpeg, properties: [:])
        {
            return jpeg
        }
        return nil
    }

    var temporaryURL: URL? {
        // create name for the image
        let imageName = UUID().uuidString + ".png"
        let imagePath = (NSTemporaryDirectory() as NSString).appendingPathComponent(imageName)

        // convert the UIImage to data
        guard let data = self.PNGData else { return nil }

        // write the image data to the temporary directory
        try? data.write(to: URL(fileURLWithPath: imagePath))

        // return the URL of the image
        return URL(fileURLWithPath: imagePath)
    }
}

extension Color {
    init(hex: UInt, alpha: Double = 1) {
        self.init(
            .sRGB,
            red: Double((hex >> 16) & 0xFF) / 255,
            green: Double((hex >> 08) & 0xFF) / 255,
            blue: Double((hex >> 00) & 0xFF) / 255,
            opacity: alpha
        )
    }

    init(hex: String) {
        let hex = hex.trimmingCharacters(in: CharacterSet.alphanumerics.inverted)
        var int: UInt64 = 0
        Scanner(string: hex).scanHexInt64(&int)
        self.init(
            .sRGB,
            red: Double((int & 0xFF0000) >> 16) / 255,
            green: Double((int & 0x00FF00) >> 8) / 255,
            blue: Double(int & 0x0000FF) / 255,
            opacity: 1
        )
    }

    func toHexValue() -> String {
        var components: (CGFloat, CGFloat, CGFloat, CGFloat) {
            let c = NSColor(self).usingColorSpace(.deviceRGB)!

            return (c.redComponent, c.greenComponent, c.blueComponent, c.alphaComponent)
        }
        return String(
            format: "#%02X%02X%02X",
            Int(components.0 * 0xFF),
            Int(components.1 * 0xFF),
            Int(components.2 * 0xFF)
        )
    }
}

/// macOS 12's SwiftUI List corrupts its scroll offset when
/// ScrollViewProxy.scrollTo runs while the list content is still settling
/// (initial layout, or a wholesale replacement such as switching to a freshly
/// followed planet). On macOS 13+, `perform` runs the scroll action
/// immediately; on macOS 12 it defers the action until the list content has
/// been stable for `settleDelay`. Only the latest deferred action is kept.
/// Call `noteContentChange` whenever the list content is replaced.
@MainActor
final class ListScrollSettleGate {
    private var lastContentChange = Date()
    private var deferredTask: Task<Void, Never>?
    private let settleDelay: TimeInterval
    private let maxWait: TimeInterval

    init(settleDelay: TimeInterval = 0.6, maxWait: TimeInterval = 5) {
        self.settleDelay = settleDelay
        self.maxWait = maxWait
    }

    func noteContentChange() {
        lastContentChange = Date()
    }

    func perform(_ action: @escaping () -> Void) {
        if #available(macOS 13.0, *) {
            action()
            return
        }
        deferredTask?.cancel()
        deferredTask = Task { @MainActor [weak self] in
            let startedAt = Date()
            while true {
                guard let self, !Task.isCancelled else { return }
                let remaining = self.settleDelay - Date().timeIntervalSince(self.lastContentChange)
                if remaining <= 0 {
                    break
                }
                // Content keeps churning; give up rather than risking a
                // corrupted offset from scrolling mid-layout.
                if Date().timeIntervalSince(startedAt) > self.maxWait {
                    return
                }
                try? await Task.sleep(nanoseconds: UInt64(max(remaining, 0.05) * 1_000_000_000))
            }
            guard !Task.isCancelled else { return }
            action()
        }
    }

    func cancel() {
        deferredTask?.cancel()
        deferredTask = nil
    }
}

enum ViewVisibility: CaseIterable {
    case visible  // view is fully visible
    case invisible  // view is hidden but takes up space
    case gone  // view is fully removed from the view hierarchy
}

extension View {
    @ViewBuilder func visibility(_ visibility: ViewVisibility) -> some View {
        if visibility != .gone {
            if visibility == .visible {
                self
            }
            else {
                hidden()
            }
        }
    }

    @ViewBuilder func onWidthChange(_ action: @escaping (CGFloat) -> Void) -> some View {
        self
            .background(
                GeometryReader { reader in
                    Color.clear
                        .onChange(of: reader.frame(in: .global).width) { newValue in
                            action(newValue)
                        }
                }
            )
    }
}

struct ViewUtils {
    static let presetGradients = [
        Gradient(colors: [Color(hex: 0x88D3FA), Color(hex: 0x4C9FED)]),  // Sky Blue
        Gradient(colors: [Color(hex: 0xFACE76), Color(hex: 0xF5AD67)]),  // Orange
        Gradient(colors: [Color(hex: 0xD8A9F0), Color(hex: 0xCA77E9)]),  // Pink
        Gradient(colors: [Color(hex: 0xF39066), Color(hex: 0xF0636E)]),  // Red
        Gradient(colors: [Color(hex: 0xACDB86), Color(hex: 0x74C771)]),  // Green
        Gradient(colors: [Color(hex: 0x8AB2FB), Color(hex: 0x6469FA)]),  // Violet
        Gradient(colors: [Color(hex: 0x7FE9D7), Color(hex: 0x5DC6B8)]),  // Cyan
    ]

    static let emojiList: [String] = [
        "🐶",
        "🐱",
        "🐭",
        "🐹",
        "🐰",
        "🦊",
        "🐻",
        "🐼",
        "🐨",
        "🐯",
        "🦁",
        "🐮",
        "🐷",
        "🐸",
        "🐵",
        "🙈",
        "🙉",
        "🙊",
        "🐒",
        "🐔",
        "🐧",
        "🐦",
        "🐤",
        "🐣",
        "🐥",
        "🦆",
        "🦅",
        "🦉",
        "🦇",
        "🐺",
        "🐗",
        "🐴",
        "🦄",
        "🐝",
        "🐛",
        "🦋",
        "🐌",
        "🐞",
        "🐜",
        "🕷",
        "🕸",
        "🦂",
        "🐢",
        "🐍",
        "🦎",
        "🦖",
        "🦕",
        "🐙",
        "🦑",
        "🦐",
        "🦞",
        "🦀",
        "🐡",
        "🐠",
        "🐟",
        "🐬",
        "🐳",
        "🐋",
        "🦈",
        "🦭",
        "🐊",
        "🐅",
        "🐆",
        "🦓",
        "🦍",
        "🦧",
        "🦣",
        "🐘",
        "🦛",
        "🦏",
        "🐪",
        "🐫",
        "🦒",
        "🦘",
    ]

    static func getPresetGradient(from uuid: UUID) -> G
```

### Core Architecture Module: `Planet/IPFS/IPFSState.swift`
```
import Foundation


class IPFSState: ObservableObject {
    static let shared = IPFSState()

    static let lastUserLaunchState: String = "PlanetIPFSLastUserLaunchStateKey"
    private let offlineRetryIntervalNanoseconds: UInt64 = 3_000_000_000

    /// A string to be displayed when IPFS daemon is unable to start.
    @Published var reasonIPFSNotRunning: String? = nil

    @Published var isShowingStatus = false
    @Published var isShowingStatusWindow = false

    @Published private(set) var isOperating = false
    @Published private(set) var online = false
    @Published private(set) var apiPort: UInt16 = 5981
    @Published private(set) var gatewayPort: UInt16 = 18181
    @Published private(set) var swarmPort: UInt16 = 4001
    @Published private(set) var isCalculatingRepoSize: Bool = false
    @Published private(set) var repoSize: Int64?
    @Published private(set) var serverInfo: ServerInfo?
    @Published private(set) var bandwidths: [Int: IPFSBandwidth] = [:]
    private var statusRetryTask: Task<Void, Never>?
    private var isTerminating = false

    init() {
        debugPrint("IPFS State Manager Init")
        Task(priority: .userInitiated) {
            await IPFSDaemon.shared.setupIPFS()
            guard self.reasonIPFSNotRunning == nil else {
                return
            }
            do {
                try await Task.sleep(nanoseconds: 500_000_000)
                if self.shouldAutoLaunchDaemon() {
                    try await IPFSDaemon.shared.launch()
                }
            } catch {
                debugPrint("Failed to launch: \(error.localizedDescription), will try again shortly.")
            }
            await self.updateStatus()
        }
    }

    deinit {
        statusRetryTask?.cancel()
    }

    // MARK: -

    static let formatter = {
        let byteCountFormatter = ByteCountFormatter()
        byteCountFormatter.allowedUnits = .useAll
        byteCountFormatter.countStyle = .decimal
        return byteCountFormatter
    }()

    // MARK: -

    @MainActor
    func updateOperatingStatus(_ flag: Bool) {
        self.isOperating = flag
    }

    @MainActor
    func prepareForTermination() {
        isTerminating = true
        cancelStatusRetry()
    }

    @MainActor
    func updateOnlineStatus(_ flag: Bool) {
        self.online = flag
        if flag {
            cancelStatusRetry()
        } else {
            if !isTerminating && shouldAutoLaunchDaemon() {
                scheduleOfflineRetryIfNeeded()
            } else {
                cancelStatusRetry()
            }
        }
    }

    @MainActor
    func updateUserLaunchPreference(_ enabled: Bool) {
        UserDefaults.standard.setValue(enabled, forKey: Self.lastUserLaunchState)
        if enabled {
            if !online {
                scheduleOfflineRetryIfNeeded()
            }
        } else {
            cancelStatusRetry()
        }
    }

    @MainActor
    func updateAPIPort(_ port: UInt16) {
        self.apiPort = port
    }

    @MainActor
    func updateSwarmPort(_ port: UInt16) {
        self.swarmPort = port
    }

    @MainActor
    func updateGatewayPort(_ port: UInt16) {
        self.gatewayPort = port
    }

    @MainActor
    func updateServerInfo(_ info: ServerInfo) {
        self.serverInfo = info
        debugPrint("Updated ServerInfo: \(info)")
    }

    @MainActor
    func updateBandwidths(data: IPFSBandwidth) {
        let now = Int(Date().timeIntervalSince1970)
        bandwidths[now] = data
        if bandwidths.count > 120 {
            bandwidths = bandwidths.suffix(120).reduce(into: [:]) { $0[$1.key] = $1.value }
        }
    }

    func getGateway() -> String {
        return "http://127.0.0.1:\(gatewayPort)"
    }

    // MARK: -

    func updateStatus() async {
        let healthStatus = await IPFSDaemon.shared.healthStatus(
            apiPort: self.apiPort,
            gatewayPort: self.gatewayPort
        )
        let onlineStatus = healthStatus.isOnline
        await MainActor.run {
            self.updateOnlineStatus(onlineStatus)
        }
        if onlineStatus {
            await self.updateServerInfo()
        }
    }

    func updateAppSettings() {
        // refresh published folders
        Task.detached(priority: .utility) { @MainActor in
            PlanetPublishedServiceStore.shared.reloadPublishedFolders()
        }
        // process unpublished folders
        Task.detached(priority: .utility) {
            NotificationCenter.default.post(
                name: .dashboardProcessUnpublishedFolders,
                object: nil
            )
        }
        // update webview rule list.
        Task.detached(priority: .utility) {
            NotificationCenter.default.post(
                name: .updateRuleList,
                object: NSNumber(value: self.apiPort)
            )
        }
        // refresh key manager
        Task.detached(priority: .utility) { @MainActor in
            NotificationCenter.default.post(name: .keyManagerReloadUI, object: nil)
        }
    }

    func updateTrafficStatus() async {
        guard online else { return }
        guard let stats = try? await IPFSDaemon.shared.getStatsBW() else { return }
        await MainActor.run {
            updateBandwidths(data: stats)
        }
    }

    func calculateRepoSize() async throws {
        guard !isCalculatingRepoSize else { return }
        await MainActor.run {
            self.isCalculatingRepoSize = true
        }
        defer {
            Task { @MainActor in
                self.isCalculatingRepoSize = false
            }
        }
        let repoPath = IPFSCommand.IPFSRepositoryPath
        guard FileManager.default.fileExists(atPath: repoPath.path) else { throw PlanetError.DirectoryNotExistsError }
        let data = try await IPFSDaemon.shared.api(path: "repo/stat")
        let decoder = JSONDecoder()
        let repoState: IPFSRepoState = try decoder.decode(IPFSRepoState.self, from: data)
        let path = URL(fileURLWithPath: repoState.repoPath)
        guard path == repoPath else { throw PlanetError.IPFSAPIError }
        await MainActor.run {
            self.repoSize = repoState.repoSize
        }
    }

    // MARK: -

    @MainActor
    private func scheduleOfflineRetryIfNeeded() {
        guard shouldAutoLaunchDaemon(), reasonIPFSNotRunning == nil else {
            cancelStatusRetry()
            return
        }
        guard statusRetryTask == nil else { return }
        let retryInterval = offlineRetryIntervalNanoseconds
        statusRetryTask = Task(priority: .utility) { [weak self] in
            guard let self else { return }
            while !Task.isCancelled {
                if !self.shouldAutoLaunchDaemon() {
                    await MainActor.run {
                        self.cancelStatusRetry()
                    }
                    break
                }
                do {
                    try await Task.sleep(nanoseconds: retryInterval)
                } catch {
                    break
                }
                guard !Task.isCancelled else { break }
                if !self.shouldAutoLaunchDaemon() {
                    await MainActor.run {
                        self.cancelStatusRetry()
                    }
                    break
                }
                await self.updateStatus()
            }
        }
    }

    @MainActor
    private func cancelStatusRetry() {
        statusRetryTask?.cancel()
        statusRetryTask = nil
    }

    private func shouldAutoLaunchDaemon() -> Bool {
        if UserDefaults.standard.value(forKey: Self.lastUserLaunchState) != nil, !UserDefaults.standard.bool(forKey: Self.lastUserLaunchState) {
            return false
        }
        return true
    }

    private func updateServerInfo() async {
        var hostName: String = ""
        if let host = Host.current().localizedName {
            hostName = host
        }
        let version = Bundle.main.infoDictionary?["CFBundleShortVersionString"] as? String ?? ""
        var ipfsPeerID = ""
        do {
            let data = try await IPFSDaemon.shared.api(path: "id")
            let decoder = JSONDecoder()
            let idInfo = try decoder.decode(IPFSID.self, from: data)
            ipfsPeerID = idInfo.id
        } catch {
            ipfsPeerID = ""
        }
        var ipfsVersion = ""
        do {
            let data = try await IPFSDaemon.shared.api(path: "version")
            let decoder = JSONDecoder()
            let versionInfo = try decoder.decode(IPFSVersion.self, from: data)
            ipfsVersion = versionInfo.version
        } catch {
            ipfsVersion = ""
        }
        var peers = 0
        do {
            let data = try await IPFSDaemon.shared.api(path: "swarm/peers")
            let decoder = JSONDecoder()
            let swarmPeers = try decoder.decode(IPFSPeers.self, from: data)
            peers = swarmPeers.peers?.count ?? 0
        } catch {
            peers = 0
        }
        let info = ServerInfo(hostName: hostName, version: version, ipfsPeerID: ipfsPeerID, ipfsVersion: ipfsVersion, ipfsPeerCount: peers)
        Task { @MainActor in
            self.updateServerInfo(info)
        }
    }
}

```

### Core Architecture Module: `Planet/API/PlanetAPIAuthMiddleware.swift`
```
import Foundation
import Vapor

struct PlanetAPIAuthMiddleware: AsyncMiddleware {
    let username: String
    let password: String
    let realm: String = "Planet API Server"

    func respond(to request: Request, chainingTo next: AsyncResponder) async throws -> Response {
        guard let authorization = request.headers.basicAuthorization else {
            return Response(
                status: .unauthorized,
                headers: [
                    "WWW-Authenticate": "Basic realm=\"\(realm)\""
                ]
            )
        }

        if authorization.username == username && authorization.password == password {
            return try await next.respond(to: request)
        }
        else {
            return Response(
                status: .unauthorized,
                headers: [
                    "WWW-Authenticate": "Basic realm=\"\(realm)\""
                ]
            )
        }
    }
}

```

### Core Architecture Module: `Planet/API/PlanetAPIConsoleView.swift`
```
//
//  PlanetAPIConsoleView.swift
//  Planet
//

import SwiftUI
import AppKit


private struct AttributedConsoleView: NSViewRepresentable {
    @ObservedObject var viewModel: PlanetAPIConsoleViewModel
    
    init() {
        _viewModel = ObservedObject(wrappedValue: PlanetAPIConsoleViewModel.shared)
    }
    
    func makeNSView(context: Context) -> NSScrollView {
        let scrollView = NSScrollView()
        scrollView.drawsBackground = true
        scrollView.borderType = .noBorder
        scrollView.hasVerticalScroller = true
        scrollView.hasHorizontalRuler = false
        scrollView.autoresizingMask = [.width, .height]
        scrollView.translatesAutoresizingMaskIntoConstraints = false
        
        let textView = NSTextView()
        textView.autoresizingMask = .width
        textView.backgroundColor = NSColor.textBackgroundColor
        textView.drawsBackground = true
        textView.isHorizontallyResizable = false
        textView.isVerticallyResizable = true
        textView.maxSize = NSSize(width: CGFloat.greatestFiniteMagnitude, height: CGFloat.greatestFiniteMagnitude)
        textView.minSize = NSSize(width: 480, height: 320)
        textView.textColor = NSColor.labelColor
        textView.allowsUndo = false
        textView.isEditable = false
        textView.isSelectable = true
        textView.textContainerInset = NSSize(width: 16, height: 10)
        textView.textContainer?.widthTracksTextView = true
        
        scrollView.documentView = textView
        return scrollView
    }
    
    func updateNSView(_ nsView: NSScrollView, context: Context) {
        guard let textView = nsView.documentView as? NSTextView else { return }
        let attributedText = NSMutableAttributedString()
        let dateFormatter = DateFormatter()
        dateFormatter.dateFormat = "HH:mm:ss.SSS"
        for log in viewModel.logs {
            let timestampString = dateFormatter.string(from: log.timestamp)
            let logText: String = {
                if log.originIP != "" {
                    return "\(timestampString) \(log.originIP) \(log.statusCode) \(log.requestURL)\n"
                }
                return "\(timestampString) \(log.statusCode) \(log.requestURL)\n"
            }()
            let attributedLog = NSMutableAttributedString(string: logText)
            
            // Set base color for both light and dark theme
            attributedLog.addAttribute(.foregroundColor, value: NSColor.textColor, range: NSRange(location: 0, length: attributedLog.length))
            
            // Set base font
            attributedLog.addAttribute(.font, value: NSFont.monospacedSystemFont(ofSize: self.viewModel.baseFontSize, weight: .regular), range: NSRange(location: 0, length: attributedLog.length))
            
            // Match timestamp
            let timestampRange = NSRange(location: 0, length: timestampString.count)
            attributedLog.addAttribute(.foregroundColor, value: NSColor.placeholderTextColor, range: timestampRange)

            // Match IP address
            let ipAddressPattern = "\\b((?:\\d{1,3}\\.){3}\\d{1,3}|(?:[a-fA-F0-9]{1,4}:){7}[a-fA-F0-9]{1,4})\\b"
            let ipRegex = try! NSRegularExpression(pattern: ipAddressPattern, options: [])
            let ipMatches = ipRegex.matches(in: logText, options: [], range: NSRange(location: timestampString.count + 1, length: logText.utf16.count - timestampString.count - 1))
            var ipRange: NSRange?
            if let ipMatch = ipMatches.first {
                ipRange = ipMatch.range
                attributedLog.addAttribute(.foregroundColor, value: NSColor.textColor, range: ipRange!)
            }
            
            // Match status code
            let regexPattern = "\\b(\\d{3})\\b"
            let regex = try! NSRegularExpression(pattern: regexPattern, options: [])
            let searchStart = (ipRange?.location ?? timestampString.count) + (ipRange?.length ?? 0) + 1
            let searchRange = NSRange(location: searchStart, length: logText.utf16.count - searchStart)
            let matches = regex.matches(in: logText, options: [], range: searchRange)
            for match in matches {
                if match.numberOfRanges > 0 {
                    let statusCodeRange = match.range(at: 1)
                    let statusCodeString = (logText as NSString).substring(with: statusCodeRange)
                    if let statusCode = Int(statusCodeString) {
                        var color: NSColor
                        switch statusCode {
                            case 200..<300:
                                color = .green
                            case 400..<500:
                                color = .orange
                            case 500..<600:
                                color = .red
                            default:
                                color = .textColor
                        }
                        attributedLog.addAttribute(.foregroundColor, value: color, range: statusCodeRange)
                        attributedLog.addAttribute(.font, value: NSFont.monospacedSystemFont(ofSize: self.viewModel.baseFontSize, weight: .bold), range: statusCodeRange)
                    }
                }
            }
            
            // Match request method
            if let methodRange = logText.range(of: log.requestURL.split(separator: " ").first ?? "") {
                let nsRange = NSRange(methodRange, in: logText)
                attributedLog.addAttribute(.font, value: NSFont.monospacedSystemFont(ofSize: self.viewModel.baseFontSize, weight: .semibold), range: nsRange)
            }
            
            attributedText.append(attributedLog)
            
            // Add error description if available
            if log.errorDescription != "" {
                let errorDescription = log.errorDescription + "\n"
                let attributedErrorDescription = NSMutableAttributedString(string: errorDescription)
                let errorRange = NSRange(location: 0, length: attributedErrorDescription.length)
                attributedErrorDescription.addAttribute(.font, value: NSFont.monospacedSystemFont(ofSize: self.viewModel.baseFontSize, weight: .medium), range: errorRange)
                attributedErrorDescription.addAttribute(.foregroundColor, value: NSColor.secondaryLabelColor, range: errorRange)
                attributedText.append(attributedErrorDescription)
            }
        }
        textView.textStorage?.setAttributedString(attributedText)
        textView.scrollToEndOfDocument(nil)
    }
}

struct PlanetAPIConsoleView: View {
    var body: some View {
        AttributedConsoleView()
            .frame(minWidth: 480, idealWidth: 480, maxWidth: .infinity, minHeight: 320, idealHeight: 320, maxHeight: .infinity)
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #458** (2026-03-14): **Sepia 模板的文章链接没有用 Slug**
  *Symptoms*: blog 首页每篇文章的“发布时间”的链接没有用设置的slug  <img width="926" height="1286" alt="Image" src="https://github.com/user-attachments/assets/9fab4bee-b009-4f0f-bc48-366d464bac23" />  <img width="1060" height="1082" alt="Image" src="https://github.com/user-attachments/assets/649f35dd-d817-4c31-b40b-6df955b349a0" />
  **Post-Mortem & Fix Analysis**:
  > Thanks.  Fixed in template source code.  Will ship with the latest Planet major update soon.

- **Issue #398** (2025-02-17): **Tags not updated when aggregating**
  *Symptoms*: If the tags of the source article change, they will not be updated when aggregating.  https://github.com/Planetable/Planet/blob/dcf6ac56a65bc544b49a5eded47e8449442f1f52/Planet/Entities/MyPlanetModel%2BAggregate.swift#L308 
  **Post-Mortem & Fix Analysis**:
  > The latest Insider build `insider-20250127-1` has a fix for this issue.  <img width="734" alt="Image" src="https://github.com/user-attachments/assets/322613c2-028a-43ac-af97-795951e5e2ff" />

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

### Incident Patch 1: `9fb630f0` (2026-12-11)
**Commit Message**: Prevent app quit hang when IPFS daemon wedges during shutdown

go-ipfs 0.15 can hang indefinitely on `ipfs shutdown` after closing its API
and gateway listeners, leaving `process.waitUntilExit()` blocked on a Swift
Concurrency thread and preventing `NSApplication` from ever receiving
`reply(toApplicationShouldTerminate: true)`.

- Add non-blocking `IPFSCommand.run(timeout:)` with thread-safe pipe capture,
  bounded EOF draining on normal exit, and `SIGTERM` -> `SIGKILL` cleanup on
  timeout or task cancellation.
- Update `IPFSDaemon.shutdown(forAppTermination:)` and `launch()` to run
  `ipfs shutdown` asynchronously with a 3s timeout, wait for clean daemon exit,
  escalate `SIGTERM` -> `SIGKILL` with `pid > 0` guards if still running,
  deduplicate concurrent shutdowns, and abort superseded launches via a
  monotonic generation counter.
- Add `IPFSState.prepareForTermination()` to cancel offline status retries
  during quit.
- Guard `PlanetStatusManager.terminate()` against re-entrancy, invalidate the
  scheduled tasks timer on the main thread, cancel cleanup work on timeout,
  and enforce an 8s hard termination deadline with a nonisolated daemon kill
  fallback so quitting always 

**File**: `Planet/IPFS/IPFSCommand.swift` (modified, +312/-0)
```diff
@@ -1,5 +1,211 @@
 import Foundation
 
+struct IPFSCommandResult: Sendable {
+    let ret: Int
+    let out: Data
+    let err: Data
+    let timedOut: Bool
+}
+
+private final class LockedDataBuffer: @unchecked Sendable {
+    private let lock = NSLock()
+    private var data = Data()
+
+    func append(_ chunk: Data) {
+        lock.lock()
+        data.append(chunk)
+        lock.unlock()
+    }
+
+    func snapshot() -> Data {
+        lock.lock()
+        let copy = data
+        lock.unlock()
+        return copy
+    }
+}
+
+private final class PipeEOFTracker: @unchecked Sendable {
+    private let condition = NSCondition()
+    private var remainingPipes = 2
+
+    func markEOF() {
+        condition.lock()
+        if remainingPipes > 0 {
+            remainingPipes -= 1
+            if remainingPipes == 0 {
+                condition.broadcast()
+            }
+        }
+        condition.unlock()
+    }
+
+    func waitForAll(timeout: TimeInterval) {
+        let clamped = timeout.isFinite ? min(max(timeout, 0), 5.0) : 0.1
+        let deadline = Date(timeIntervalSinceNow: clamped)
+        condition.lock()
+        while remainingPipes > 0 {
+            if !condition.wait(until: deadline) {
+                break
+            }
+        }
+        condition.unlock()
+    }
+}
+
+private final class AsyncProcessRunner: @unchecked Sendable {
+    private let process: Process
+    private let outputPipe: Pipe
+    private let errorPipe: Pipe
+    private let outputBuffer: LockedDataBuffer
+    private let errorBuffer: LockedDataBuffer
+    private let eofTracker: PipeEOFTracker
+    private let lock = NSLock()
+
+    private var continuation: CheckedContinuation<IPFSCommandResult, Never>?
+    private var timeoutWorkItem: DispatchWorkItem?
+    private var pendingResult: IPFSCommandResult?
+    private var didTimeOut = false
+    private var didFinish = false
+
+    init(
+        process: Process,
+        outputPipe: Pipe,
+        errorPipe: Pipe,
+        outputBuffer: LockedDataBuffer,
+        errorBuffer: LockedDataBuffer,
+        eofTracker: PipeEOFTracker
+    ) {
+        self.process = process
+        self.outputPipe = outputPipe
+        self.errorPipe = errorPipe
+        self.outputBuffer = outputBuffer
+        self.errorBuffer = errorBuffer
+        self.eofTracker = eofTracker
+    }
+
+    private static func clampedTimeout(
+        _ timeout: TimeInterval,
+        minimum: TimeInterval,
+        fallback: TimeInterval
+    ) -> TimeInterval {
+        guard timeout.isFinite else { return fallback }
+        return min(max(timeout, minimum), 86_400)
+    }
+
+    func attach(continuation: CheckedContinuation<IPFSCommandResult, Never>, timeout: TimeInterval) {
+        let clamped = Self.clampedTimeout(timeout, minimum: 0.1, fallback: 3.0)
+        lock.lock()
+        if let pendingResult {
+            self.pendingResult = nil
+            lock.unlock()
+            continuation.resume(returning: pendingResult)
+            return
+        }
+        self.continuation = continuation
+        let workItem: DispatchWorkItem?
+        if didFinish {
+            workItem = nil
+        } else {
+            let item = DispatchWorkItem { [weak self] in
+                self?.terminateForTimeout()
+            }
+            self.timeoutWorkItem = item
+            workItem = item
+        }
+        lock.unlock()
+
+        if let workItem {
+            DispatchQueue.global(qos: .userInitiated).asyncAfter(
+                deadline: .now() + clamped,
+                execute: workItem
+            )
+        }
+    }
+
+    func handleProcessTermination(status: Int) {
+        finish(status: status)
+    }
+
+    func terminateForTimeout() {
+        lock.lock()
+        if didFinish || didTimeOut {
+            lock.unlock()
+            return
+        }
+        didTimeOut = true
+        let workItem = timeoutWorkItem
+        timeoutWorkItem = nil
+        lock.unlock()
+
+        workItem?.cancel()
+
+        if process.isRunning {
+            process.terminate()
+            if !waitForExit(timeout: 0.5) && process.isRunning {
+                let pid = process.processIdentifier
+                if pid > 0 && process.isRunning {
+                    _ = Darwin.kill(pid, SIGKILL)
+                    _ = waitForExit(timeout: 0.5)
+                }
+            }
+        }
+
+        finish(status: -1)
+    }
+
+    private func waitForExit(timeout: TimeInterval) -> Bool {
+        let clamped = Self.clampedTimeout(timeout, minimum: 0.0, fallback: 0.5)
+        let timeoutNanoseconds = UInt64(clamped * 1_000_000_000)
+        let deadline = DispatchTime.now().uptimeNanoseconds &+ timeoutNanoseconds
+        while process.isRunning && DispatchTime.now().uptimeNanoseconds < deadline {
+            Thread.sleep(forTimeInterval: 0.05)
+        }
+        return !process.isRunning
+    }
+
+    private func finish(status: Int) {
+        lock.lock()
+        if didFinish {

```

**File**: `Planet/IPFS/IPFSDaemon.swift` (modified, +261/-29)
```diff
@@ -12,11 +12,55 @@ struct IPFSDaemonHealthStatus: Sendable {
     }
 }
 
+private final class TrackedDaemonProcessBox: @unchecked Sendable {
+    private let lock = NSLock()
+    private var process: Process?
+
+    func set(_ process: Process?) {
+        lock.lock()
+        self.process = process
+        lock.unlock()
+    }
+
+    func get() -> Process? {
+        lock.lock()
+        let current = process
+        lock.unlock()
+        return current
+    }
+
+    func clearIfMatching(_ target: Process) {
+        lock.lock()
+        if process === target {
+            process = nil
+        }
+        lock.unlock()
+    }
+
+    func clearIfNotRunning() {
+        lock.lock()
+        if let current = process, !current.isRunning {
+            process = nil
+        }
+        lock.unlock()
+    }
+}
+
 actor IPFSDaemon {
     static let shared = IPFSDaemon()
 
+    private static let shutdownCommandTimeout: TimeInterval = 3.0
+    private static let daemonGracefulExitTimeout: TimeInterval = 2.0
+    private static let daemonTerminateGraceTimeout: TimeInterval = 1.0
+    private static let daemonKillWaitTimeout: TimeInterval = 0.5
+
     private var settingUp: Bool = false
+    private var launching: Bool = false
+    private var isTerminating: Bool = false
+    private var launchGeneration: UInt64 = 0
+    private var shutdownTask: Task<Void, Never>?
     private var daemonProcess: Process?
+    private let trackedDaemonProcess = TrackedDaemonProcessBox()
     private var swarmPort: UInt16!
     private var apiPort: UInt16!
     private var gatewayPort: UInt16!
@@ -303,13 +347,13 @@ actor IPFSDaemon {
         Self.logger.info("IPFS Setup Completed")
 
         if launch {
-            try? self.launch()
+            try? await self.launch()
         }
     }
 
     func healthStatus(apiPort: UInt16, gatewayPort: UInt16) -> IPFSDaemonHealthStatus {
         if let daemonProcess, !daemonProcess.isRunning {
-            self.daemonProcess = nil
+            clearDaemonProcess(daemonProcess)
         }
 
         let hasTrackedProcess = daemonProcess?.isRunning == true
@@ -322,23 +366,50 @@ actor IPFSDaemon {
         )
     }
 
-    func launch() throws {
+    func launch() async throws {
         Self.logger.info("Launching daemon")
+        if isTerminating {
+            Self.logger.info("Application is terminating, skipping daemon launch")
+            return
+        }
+        if let existingShutdown = shutdownTask {
+            await existingShutdown.value
+        }
+        if isTerminating {
+            Self.logger.info("Application is terminating, skipping daemon launch")
+            return
+        }
         if let daemonProcess, daemonProcess.isRunning {
             Self.logger.info("Daemon is already running")
             Task.detached(priority: .utility) {
                 await IPFSState.shared.updateStatus()
             }
             return
         }
+        if launching {
+            Self.logger.info("Daemon launch is already in progress")
+            return
+        }
         if swarmPort == nil || apiPort == nil || gatewayPort == nil {
             Self.logger.info("IPFS is not ready, abort launching process, trying to setup again.")
             Task.detached(priority: .utility) {
                 await self.setupIPFS(andLaunch: true)
             }
             throw PlanetError.IPFSError
         }
-        _ = try? IPFSCommand.shutdownDaemon().run()
+        launching = true
+        defer {
+            launching = false
+        }
+        launchGeneration &+= 1
+        let generation = launchGeneration
+        if Self.hasAPIFile() {
+            _ = await runShutdownCommand(timeout: Self.shutdownCommandTimeout)
+        }
+        if isTerminating || launchGeneration != generation {
+            Self.logger.info("Daemon launch superseded by shutdown or termination, aborting")
+            return
+        }
         do {
             Task { @MainActor in
                 IPFSState.shared.updateOperatingStatus(true)
@@ -374,7 +445,7 @@ actor IPFSDaemon {
                     }
                 }
             )
-            self.daemonProcess = launchedProcess
+            setDaemonProcess(launchedProcess)
         }
         catch {
             Self.logger.error(
@@ -392,50 +463,207 @@ actor IPFSDaemon {
         }
     }
 
-    func shutdown() throws {
+    func shutdown(forAppTermination: Bool = false) async throws {
+        launchGeneration &+= 1
+        if forAppTermination {
+            isTerminating = true
+        }
+        if let existingTask = shutdownTask {
+            await existingTask.value
+            return
+        }
+        let task = Task {
+            await self.performShutdown()
+        }
+        shutdownTask = task
+        await task.value
+        if shutdownTask == task {
+            shutdownTask = nil
+        }
+    }
+
+    nonisolated func forceTerminateTrackedDaemonForAppQuit() {
+        guard let process = trackedDa
```

**File**: `Planet/IPFS/IPFSState.swift` (modified, +8/-1)
```diff
@@ -23,6 +23,7 @@ class IPFSState: ObservableObject {
     @Published private(set) var serverInfo: ServerInfo?
     @Published private(set) var bandwidths: [Int: IPFSBandwidth] = [:]
     private var statusRetryTask: Task<Void, Never>?
+    private var isTerminating = false
 
     init() {
         debugPrint("IPFS State Manager Init")
@@ -63,13 +64,19 @@ class IPFSState: ObservableObject {
         self.isOperating = flag
     }
 
+    @MainActor
+    func prepareForTermination() {
+        isTerminating = true
+        cancelStatusRetry()
+    }
+
     @MainActor
     func updateOnlineStatus(_ flag: Bool) {
         self.online = flag
         if flag {
             cancelStatusRetry()
         } else {
-            if shouldAutoLaunchDaemon() {
+            if !isTerminating && shouldAutoLaunchDaemon() {
                 scheduleOfflineRetryIfNeeded()
             } else {
                 cancelStatusRetry()
```

**File**: `Planet/Labs/Status Manager/PlanetStatusManager.swift` (modified, +78/-7)
```diff
@@ -7,10 +7,41 @@ import Foundation
 import SwiftUI
 
 
+private final class CancellableTaskBox: @unchecked Sendable {
+    private let lock = NSLock()
+    private var task: Task<Void, Never>?
+    private var cancelled = false
+
+    func set(_ task: Task<Void, Never>) {
+        lock.lock()
+        let shouldCancel = cancelled
+        if !shouldCancel {
+            self.task = task
+        }
+        lock.unlock()
+        if shouldCancel {
+            task.cancel()
+        }
+    }
+
+    func cancel() {
+        lock.lock()
+        cancelled = true
+        let current = task
+        task = nil
+        lock.unlock()
+        current?.cancel()
+    }
+}
+
 class PlanetStatusManager: ObservableObject {
     static let shared = PlanetStatusManager()
 
+    private static let terminationTimeoutNanoseconds: UInt64 = 8_000_000_000
+
     @Published private(set) var isClear: Bool = true
+    private var isTerminating: Bool = false
+    @MainActor private var didReplyToTermination: Bool = false
 
     @MainActor
     func updateStatus() {
@@ -27,6 +58,9 @@ class PlanetStatusManager: ObservableObject {
 
     // PlanetStatusManager controls current app termination status, if there're ongoing processes, notify user (with options) before termination.
     func reply() -> NSApplication.TerminateReply {
+        if isTerminating {
+            return .terminateLater
+        }
         if isClear {
             terminate()
         } else {
@@ -59,24 +93,61 @@ class PlanetStatusManager: ObservableObject {
     }
 
     private func terminate() {
+        guard !isTerminating else { return }
+        isTerminating = true
         debugPrint("Main application is terminating...")
-        Task.detached(priority: .userInitiated) {
+
+        if Thread.isMainThread {
+            ScheduledTasksManager.shared.stopTasks()
+        }
+
+        let shouldStopAPI = UserDefaults.standard.bool(forKey: .settingsAPIEnabled)
+        let cleanupTaskBox = CancellableTaskBox()
+
+        let timeoutTask = Task.detached(priority: .userInitiated) {
+            try? await Task.sleep(nanoseconds: Self.terminationTimeoutNanoseconds)
+            guard !Task.isCancelled else { return }
+            debugPrint("Application termination timed out; forcing IPFS daemon exit and completing quit.")
+            cleanupTaskBox.cancel()
+            IPFSDaemon.shared.forceTerminateTrackedDaemonForAppQuit()
+            await MainActor.run {
+                self.finishTermination(timedOut: true)
+            }
+        }
+
+        let cleanupTask = Task.detached(priority: .userInitiated) {
+            await MainActor.run {
+                ScheduledTasksManager.shared.stopTasks()
+                IPFSState.shared.prepareForTermination()
+            }
             await withTaskGroup(of: Void.self) { group in
-                if UserDefaults.standard.bool(forKey: .settingsAPIEnabled) {
+                if shouldStopAPI {
                     group.addTask {
                         try? await PlanetAPIController.shared.stop(skipStatus: true)
                     }
                 }
                 group.addTask {
-                    try? await IPFSDaemon.shared.shutdown()
-                }
-                group.addTask {
-                    ScheduledTasksManager.shared.stopTasks()
+                    try? await IPFSDaemon.shared.shutdown(forAppTermination: true)
                 }
                 await group.waitForAll()
             }
-            await NSApplication.shared.reply(toApplicationShouldTerminate: true)
+            timeoutTask.cancel()
+            await MainActor.run {
+                self.finishTermination(timedOut: false)
+            }
+        }
+        cleanupTaskBox.set(cleanupTask)
+    }
+
+    @MainActor
+    private func finishTermination(timedOut: Bool) {
+        guard !didReplyToTermination else { return }
+        didReplyToTermination = true
+        if timedOut {
+            debugPrint("Main application terminated after shutdown timeout")
+        } else {
             debugPrint("Main application terminated")
         }
+        NSApplication.shared.reply(toApplicationShouldTerminate: true)
     }
 }
```

**File**: `Planet/versioning.xcconfig` (modified, +1/-1)
```diff
@@ -1 +1 @@
-CURRENT_PROJECT_VERSION = 2863
+CURRENT_PROJECT_VERSION = 2864
```

#### Recent Merged Pull Requests:
- **PR #462** (2026-03-26): Add Apple native framework ideas for enhancing Planet (@livid)
- **PR #442** (closed): Add sleep helper to control user idle sleep event. (@kailuo)
- **PR #439** (2025-08-22): Fix memory leaks in CMarkRenderer. (@kailuo)
- **PR #437** (2025-08-22): Fix Podcast Feed Rendering (@kailuo)
- **PR #433** (2025-06-14): Fix writer drag-n-drop animation (@kailuo)
- **PR #429** (closed): Migrate console logging to Blackbird database. (@kailuo)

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

## X. Prevent app quit hang when IPFS daemon wedges during shutdown

**RULE**:
When implementing operations in `Planet/IPFS/IPFSCommand.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Planetable/Planet. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9fb630f0`: Prevent app quit hang when IPFS daemon wedges during shutdown. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Planet/IPFS/IPFSCommand.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
struct IPFSCommandResult: Sendable {
    let ret: Int
    let out: Data
    let err: Data
    let timedOut: Bool
}

private final class LockedDataBuffer: @unchecked Sendable {
    private let lock = NSLock()
    private var data = Data()

    func append(_ chunk: Data) {
        lock.lock()
        data.append(chunk)
        lock.unlock()
    }

    func snapshot() -> Data {
        lock.lock()
        let copy = data
        lock.unlock()
        return copy
    }
}

private final class PipeEOFTracker: @unchecked Sendable {
    private let condition = NSCondition()
    private var remainingPipes = 2

    func markEOF() {
        condition.lock()
        if remainingPipes > 0 {
            remainingPipes -= 1
            if remainingPipes == 0 {
                condition.broadcast()
            }
        }
        condition.unlock()
    }

    func waitForAll(timeout: TimeInterval) {
        let clamped = timeout.isFinite ? min(max(timeout, 0), 5.0) : 0.1
        let deadline = Date(timeIntervalSinceNow: clamped)
        condition.lock()
        while remainingPipes > 0 {
            if !condition.wait(until: deadline) {
                break
            }
        }
        conditi
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9fb630f0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
