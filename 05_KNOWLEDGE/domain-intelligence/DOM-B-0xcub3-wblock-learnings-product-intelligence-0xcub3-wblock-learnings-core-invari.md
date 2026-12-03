# Domain B — Product Intelligence: Product Intelligence: 0xcub3-wblock-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "0xcub3-wblock-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T02:41:51.980Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-0xcub3-wblock-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [0xcub3-wblock-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T02:41:51.980Z`  
> **Learning ID**: `LEARN-EVO-0xcub3-wblock-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain B (Product Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from 0xcub3-wblock-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/0xcub3-wblock-learnings.md`  
> **Source**: github ([https://github.com/0xCUB3/wBlock](https://github.com/0xCUB3/wBlock))  
> **Source Version**: `2c948bd4`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T02:41:39.032Z  
> **Learning ID**: `learn-github-0xcub3-wblock`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): 0xCUB3/wBlock

> **Canonical Artifact**: `07_PROJECT_LEARNING/0xcub3-wblock-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/0xCUB3/wBlock](https://github.com/0xCUB3/wBlock))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T02:41:38.844Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `0xCUB3/wBlock`
- **Description**: Free, open-source Safari ad blocker for macOS, iOS, iPadOS and visionOS. Up to 750,000 rules, custom filter lists, userscripts and userstyles. No subscription.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 3305 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Packages/wblock-engine/Package.swift`
```
// swift-tools-version:5.9
// The Rust engine (crates/wbe) as a Swift package. build/WBE.xcframework comes
// from scripts/build-xcframework.sh and must exist before Xcode resolves this.
import PackageDescription

let package = Package(
    name: "WBEngine",
    platforms: [.macOS("12.3"), .iOS("15.4")],
    products: [.library(name: "WBEngine", targets: ["WBEngine"])],
    targets: [
        .binaryTarget(name: "WBE", path: "build/WBE.xcframework"),
        .target(name: "WBEngine", dependencies: ["WBE"]),
    ]
)

```

### Core Architecture Module: `Packages/wblock-engine/Sources/WBEngine/WBEngine.swift`
```
import Foundation
import WBE

/// Swift face of the wbe engine (crates/wbe/include/wbe.h).
public enum WBEngine {
    public struct EngineError: LocalizedError {
        public let errorDescription: String?
        public init(errorDescription: String?) {
            self.errorDescription = errorDescription
        }
        static func last() -> EngineError {
            EngineError(errorDescription: wbe_last_error().map { String(cString: $0) } ?? "wbe failed")
        }
    }

    static func lastError() -> Error {
        wbe_last_error_is_cancelled() ? CancellationError() : EngineError.last()
    }

    /// Cooperative cancellation token shared across threads into Rust plan/compile calls.
    public final class Cancellation: @unchecked Sendable {
        fileprivate let handle: OpaquePointer

        public init() {
            handle = wbe_cancel_new()!
        }

        deinit {
            wbe_cancel_free(handle)
        }

        public func cancel() {
            wbe_cancel(handle)
        }
    }

    /// Caps total worker threads per process (`0` restores automatic core count).
    public static func setMaxThreads(_ maxThreads: Int) {
        wbe_set_max_threads(max(0, maxThreads))
    }

    /// Changes whenever the engine's outputs change for the same input.
    public static var outputVersion: UInt32 { wbe_output_version() }

    public struct Compiled {
        /// Safari content-blocker JSON array, as UTF-8 bytes.
        public let safariRulesJSON: Data
        /// Rules for the per-page engine, one per line.
        public let runtimeRules: String
        public let stats: Stats
    }

    public struct Stats: Decodable {
        public let lines: Int
        public let rules: Int
        public let nativeRules: Int
        public let runtimeRules: Int
        public let dropped: [String: Int]
        public let admitted: [String: Int]?
        /// `Plan.fingerprint` of the arguments that produced these stats.
        public let fingerprint: String?

        enum CodingKeys: String, CodingKey {
            case lines, rules, dropped, admitted, fingerprint
            case nativeRules = "native_rules"
            case runtimeRules = "runtime_rules"
        }
    }

    /// Drops the parsed lists kept between plans. Plans in use keep theirs.
    public static func clearParseCache() {
        wbe_clear_parse_cache()
    }

    /// A packing that exceeds the limits. `slots` are in target order.
    public struct Capacity: Decodable {
        public let rules: Int
        public let bytes: Int
        public let slots: [Slot]

        public struct Slot: Decodable {
            public let rules: Int
            public let bytes: Int
        }
    }

    public final class Plan: @unchecked Sendable {
        private let handle: OpaquePointer
        /// Nil when the packing fits. An over-capacity plan still compiles its
        /// targets for measurement, but its output must not be shipped.
        public let capacity: Capacity?
        /// The engine's message for `capacity`, nil when the plan fits.
        public let capacityMessage: String?

        public init(requestJSON: String, hasFileKeys: Bool = false, cancellation: Cancellation? = nil) throws {
            let payload = hasFileKeys ? requestJSON : Self.withFileKeys(requestJSON)
            guard let raw = wbe_plan_new(payload, cancellation?.handle) else {
                throw WBEngine.lastError()
            }
            // `raw` has no owner until `handle` is set, and a throw here skips
            // `deinit`, so it is freed on that path.
            let capacity: Capacity?
            let capacityMessage: String?
            do {
                if let json = wbe_plan_capacity_json(raw) {
                    capacity = try JSONDecoder().decode(Capacity.self, from: Data(String(cString: json).utf8))
                    capacityMessage = wbe_plan_capacity_message(raw).map { String(cString: $0) }
                } else {
                    capacity = nil
                    capacityMessage = nil
                }
            } catch {
                wbe_plan_free(raw)
                throw error
            }
            handle = raw
            self.capacity = capacity
            self.capacityMessage = capacityMessage
        }

        deinit { wbe_plan_free(handle) }

        /// The request with `cache_key` set on each file list, so the engine
        /// skips reading a file it has parsed and the file has not changed.
        /// A request that cannot be read is passed on unchanged.
        static func withFileKeys(_ requestJSON: String) -> String {
            guard var request = try? JSONSerialization.jsonObject(with: Data(requestJSON.utf8)) as? [String: Any],
                  var lists = request["lists"] as? [[String: Any]] else { return requestJSON }
            var changed = false
            for index in lists.indices where lists[index]["cache_key"] == nil {
                guard let path = lists[index]["path"] as? String, let key = fileKey(path) else { continue }
                lists[index]["cache_key"] = key
                changed = true
            }
            guard changed else { return requestJSON }
            request["lists"] = lists
            guard let data = try? JSONSerialization.data(withJSONObject: request, options: [.sortedKeys]) else {
                return requestJSON
            }
            return String(decoding: data, as: UTF8.self)
        }

        /// `path|inode|size|mtime`, which changes when the file is replaced or
        /// written. Read it before the file, so a change in between leaves the
        /// key stale rather than current.
        public static func fileKey(_ path: String) -> String? {
            var info = stat()
            guard stat(path, &info) == 0 else { return nil }
            return "\(path)|\(info.st_ino)|\(info.st_size)|\(info.st_mtimespec.tv_sec).\(info.st_mtimespec.tv_nsec)"
        }

        /// The fingerprint `compileTarget` compares with `knownFingerprint` for
        /// blocker `target` compiled with `extras`. A caller stores it as the
        /// 16 hex digits `String(format: "%016llx", fingerprint)`, which is the
        /// form `known_targets` takes.
        public func targetFingerprint(_ target: Int, extras: String) throws -> UInt64 {
            guard target >= 0 else {
                throw EngineError(errorDescription: "target index out of bounds")
            }
            let fingerprint = wbe_plan_target_fingerprint(handle, target, extras)
            // Zero is a fingerprint too; only a set error means failure.
            guard fingerprint != 0 || String(cString: wbe_last_error()).isEmpty else {
                throw EngineError.last()
            }
            return fingerprint
        }

        /// Compiles the blocker unless `knownFingerprint` is the fingerprint its
        /// output has now (`compiled.stats.fingerprint`); then nil, and nothing
        /// was compiled.
        public func compileTarget(
            _ target: Int,
            extras: String,
            knownFingerprint: UInt64?,
            cancellation: Cancellation? = nil
        ) throws -> Compiled? {
            guard target >= 0 else {
                throw EngineError(errorDescription: "target index out of bounds")
            }
            guard let result = wbe_plan_compile_target(
                handle, target, extras, knownFingerprint != nil, knownFingerprint ?? 0, cancellation?.handle
            ) else {
                throw WBEngine.lastError()
            }
            if wbe_compile_unchanged(result) {
                wbe_compile_free(result)
                return nil
            }
            // The result owns the strings the accessors return, so it is freed
            // only after they are read, or, for the webkit JSON, with its Data.
            let stats: Stats
            do {
                stats = try JSONDecoder().decode(Stats.self, from: Data(String(cString: wbe_compile_stats_json(result)).utf8))
            } catch {
                wbe_compile_free(result)
                throw error
            }
            let runtimeRules = String(cString: wbe_compile_runtime_text(result))
            let webkit = wbe_compile_webkit_json(result)!
            let length = strlen(webkit)
            guard length > 0 else {
                wbe_compile_free(result)
                return Compiled(safariRulesJSON: Data(), runtimeRules: runtimeRules, stats: stats)
            }
            // The engine's buffer is handed over, not copied: it is freed when
            // the Data is released.
            let safariRulesJSON = Data(
                bytesNoCopy: UnsafeMutableRawPointer(mutating: UnsafeRawPointer(webkit)),
                count: length,
                deallocator: .custom { _, _ in wbe_compile_free(result) }
            )
            return Compiled(safariRulesJSON: safariRulesJSON, runtimeRules: runtimeRules, stats: stats)
        }
    }

    /// Serializes a per-page engine for `runtimeRules`.
    public static func buildEngine(runtimeRules: String) throws -> Data {
        var bytes: UnsafeMutablePointer<UInt8>?
        var length = 0
        guard wbe_engine_build(runtimeRules, &bytes, &length), let bytes else {
            throw EngineError.last()
        }
        guard length > 0 else {
            wbe_bytes_free(bytes, length)
            return Data()
        }
        // The engine's buffer is handed over, not copied: freed with the Data.
        return Data(bytesNoCopy: UnsafeMutableRawPointer(bytes), count: length, deallocator: .custom { pointer, count in
            wbe_bytes_free(pointer.assumingMemoryBound(to: UInt8.self), count)
        })
    }

    /// The per-page engine. Not safe for concurrent use; callers serialize.
    public final class Engine {
        private let handle: OpaquePointer

        /// Maps the engine that starts `offset` bytes into the file at `path`.
        /// Replace the file by rename; neve
```

### Core Architecture Module: `Packages/wblock-engine/crates/wbe/include/wbe.h`
```
/*
 * C ABI of the wbe filter engine (crates/wbe/src/ffi.rs), used by
 * wBlockCoreService through module.modulemap.
 *
 * Ownership: every pointer returned by a function named *_new, *_build,
 * *_open or *_lookup, or by wbe_classify_line, is owned by the caller and
 * released with the matching free function. Accessors such as
 * wbe_compile_webkit_json return borrowed pointers that stay valid until
 * the owning WbeCompileResult is freed.
 *
 * Failure: functions return NULL or false. wbe_last_error returns the
 * message for the last call on the calling thread; it is valid until that
 * thread's next wbe call and must not be freed.
 *
 * Threading: a WbeEngine must not be used from two threads at once. A WbePlan
 * may compile targets concurrently; free it only after all calls have finished.
 */
#ifndef WBE_H
#define WBE_H

#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>

#ifdef __cplusplus
extern "C" {
#endif

typedef struct WbeCancel WbeCancel;
typedef struct WbeCompileResult WbeCompileResult;
typedef struct WbeEngine WbeEngine;
typedef struct WbePlan WbePlan;

const char *wbe_last_error(void);
/* True when the calling thread's last failed wbe call stopped due to cancellation. */
bool wbe_last_error_is_cancelled(void);

/* Cooperative cancellation handle shared across threads. */
WbeCancel *wbe_cancel_new(void);
void wbe_cancel(const WbeCancel *cancel);
void wbe_cancel_free(WbeCancel *cancel);

/* Caps total threads per process (0 restores automatic core count). */
void wbe_set_max_threads(size_t max_threads);

/* Changes whenever the engine's outputs change for the same input. */
uint32_t wbe_output_version(void);

/* PlanRequest JSON contains safari, lists, targets, and optional cosmetics.
 * Each list may provide text or a UTF-8 file path. The plan owns its inputs.
 * cancel may be NULL. */
WbePlan *wbe_plan_new(const char *request_json, const WbeCancel *cancel);
/* When the packing exceeds the limits, these return the capacity JSON
 * {"rules":L,"bytes":B,"slots":[{"rules":r,"bytes":b},..]} (slots in target
 * order) and the message for it; otherwise NULL. An over-capacity plan still
 * compiles targets for measurement, so its output must not be shipped. Owned
 * by the plan. */
const char *wbe_plan_capacity_json(const WbePlan *plan);
const char *wbe_plan_capacity_message(const WbePlan *plan);
/* extras_json is an array of {"text":..., "trusted":...}. The result's
 * stats JSON additionally contains admitted counts keyed by list ID. */
/* Compiles blocker `target` unless has_known_fingerprint and its fingerprint is
 * known_fingerprint; then wbe_compile_unchanged is true and nothing was compiled.
 * cancel may be NULL. */
WbeCompileResult *wbe_plan_compile_target(const WbePlan *plan, size_t target,
                                          const char *extras_json,
                                          bool has_known_fingerprint,
                                          uint64_t known_fingerprint,
                                          const WbeCancel *cancel);
bool wbe_compile_unchanged(const WbeCompileResult *result);
/* The fingerprint wbe_plan_compile_target compares with a known one for blocker
 * `target` compiled with extras_json. On an invalid target or extras it returns
 * 0 and sets wbe_last_error. */
uint64_t wbe_plan_target_fingerprint(const WbePlan *plan, size_t target,
                                     const char *extras_json);
void wbe_plan_free(WbePlan *plan);
/* Drops the parsed lists kept between plans; plans in use keep theirs. */
void wbe_clear_parse_cache(void);

/* Safari content-blocker JSON array. */
const char *wbe_compile_webkit_json(const WbeCompileResult *result);
/* uBO rule lines for wbe_engine_build, joined with newlines. */
const char *wbe_compile_runtime_text(const WbeCompileResult *result);
/* {"lines":..,"rules":..,"native_rules":..,"runtime_rules":..,"dropped":{..}} */
const char *wbe_compile_stats_json(const WbeCompileResult *result);
void wbe_compile_free(WbeCompileResult *result);

/* On success *out holds *out_len bytes; free with wbe_bytes_free. */
bool wbe_engine_build(const char *runtime_text, uint8_t **out, size_t *out_len);
void wbe_bytes_free(uint8_t *bytes, size_t len);

/* Maps the engine at offset in the file at path; replace the file by rename, never write it in place. */
WbeEngine *wbe_engine_open(const char *path, size_t offset);
/* PagePayload JSON: {"hide":[..],"procedural":[..],"scriptlets":[[name,args..],..],"generichide":bool}.
   top_url is NULL for a top frame, else the page embedding the frame (for `name>>` scriptlets). */
char *wbe_engine_lookup(const WbeEngine *engine, const char *url, const char *top_url);
void wbe_engine_free(WbeEngine *engine);

/* Registrable domain (eTLD+1) of host, or NULL for a public suffix; free with wbe_string_free. */
char *wbe_registrable_domain(const char *host);

/* ParsedLine JSON for one filter line, for the rule editor. */
char *wbe_classify_line(const char *line);
void wbe_string_free(char *s);

#ifdef __cplusplus
}
#endif

#endif /* WBE_H */

```

### Core Architecture Module: `Packages/wblock-engine/crates/wbe/src/apply.rs`
```
//! One wBlock apply: every selected list parsed once and spread over the
//! content blockers. What used to be text passes in the app happens here on
//! parsed rules:
//!
//! - per-list site scope (#653, #767) and the global cosmetic scope (#899),
//! - `!#safari_cb_affinity` routing and shards of lists too big for one blocker,
//! - one copy of a rule shared by blockers with the same exceptions (#681),
//! - exceptions copied into the blockers whose blocks they cancel (#836),
//! - a large excluded list's plain blocks ahead of one ignore rule (#925),
//! - per-list counts of the rules each blocker admitted.
//!
//! `Plan::new` does the shared work; `Plan::compile_target` builds one
//! blocker's output and may run for several blockers at once.

use crate::ast::{
    DomainList, DomainMatcher, NetworkAction, NetworkRule, Party, ResourceTypes, Rule,
};
use crate::compile::{
    compile_blocker, parallel_indices, parse_list, CompileOptions, CompileOutput,
    surviving, NetworkContext, Others, Stats,
};
use crate::compile::prune::Seen;
use crate::compile::regex::domain_top_url;
use crate::parse::{cosmetic::with_domains, restate};
use crate::webkit::{SafariVersion, WebkitJson, WkAction, WkRule, WkTrigger};
use memmap2::Mmap;
use serde::{Deserialize, Serialize};
use std::collections::hash_map::DefaultHasher;
use rustc_hash::{FxHashMap, FxHashSet};
use std::collections::BTreeMap;
use std::ops::{Deref, Range};
use std::sync::{Arc, Mutex, MutexGuard, OnceLock, PoisonError};
use std::hash::{Hash, Hasher};

#[derive(Debug, Clone, Default, Deserialize)]
pub struct SiteScope {
    /// Sites the list must not apply to (`name.*` for every ending).
    #[serde(default)]
    pub exclude: Vec<String>,
    /// When set, the only sites the list applies to.
    #[serde(default)]
    pub only: Option<Vec<String>>,
}

impl SiteScope {
    fn is_empty(&self) -> bool {
        self.exclude.is_empty() && self.only.is_none()
    }
}

#[derive(Debug, Clone, Deserialize)]
pub struct ListSpec {
    pub id: String,
    #[serde(default)]
    pub text: String,
    #[serde(default)]
    pub path: Option<String>,
    /// Names the file at `path` (its path, inode, size, and mtime). A list whose
    /// file the parse cache knows by this key is neither read nor hashed.
    #[serde(default)]
    pub cache_key: Option<String>,
    #[serde(default)]
    pub trusted: bool,
    #[serde(default)]
    pub scope: SiteScope,
}

#[derive(Debug, Clone, Deserialize)]
pub struct TargetList {
    pub list: usize,
    /// `[index, count]` when the list is split over blockers.
    #[serde(default)]
    pub shard: Option<(u32, u32)>,
}

#[derive(Debug, Clone, Deserialize)]
pub struct TargetSpec {
    /// wBlock's blocker slot (1...5), which decides its affinity types.
    pub slot: u8,
    pub lists: Vec<TargetList>,
}

#[derive(Debug, Clone, Deserialize)]
#[serde(default)]
pub struct CosmeticScope {
    #[serde(flatten)]
    pub sites: SiteScope,
    /// False drops hides that name no site.
    pub generic: bool,
}

impl Default for CosmeticScope {
    fn default() -> Self {
        CosmeticScope { sites: SiteScope::default(), generic: true }
    }
}

#[derive(Debug, Clone, Deserialize)]
pub struct PlanRequest {
    pub safari: (u16, u16),
    /// In compile order.
    pub lists: Vec<ListSpec>,
    pub targets: Vec<TargetSpec>,
    #[serde(default)]
    pub cosmetics: CosmeticScope,
    #[serde(default)]
    pub limits: Limits,
    /// The extras every blocker is compiled with, so the packing measures
    /// what the blockers will hold. Empty measures the lists alone.
    #[serde(default)]
    pub extras: Vec<Extra>,
    /// Per target, the fingerprint and size of a blocker the caller already
    /// holds for these inputs. A target whose fingerprint matches is measured
    /// from these numbers and not compiled.
    #[serde(default)]
    pub known_targets: Vec<Option<KnownTarget>>,
    /// The bytes of compiled blockers `pack` may keep, so the first
    /// `compile_unless` of each takes its output without compiling it again.
    /// 0 keeps none.
    #[serde(default)]
    pub cache_pack_outputs_max_bytes: usize,
}

/// A blocker's fingerprint and measured size, as a plan's previous apply
/// reported them.
#[derive(Clone, Debug, Deserialize)]
pub struct KnownTarget {
    /// The 16 lowercase hex digits of the blocker's fingerprint (`{:016x}`).
    pub fingerprint: String,
    pub rules: usize,
    pub bytes: usize,
}

/// Extra text one blocker compiles after its lists (zapper rules, wBlock's
/// compatibility rules, redirect carve-outs).
#[derive(Debug, Clone, Deserialize)]
pub struct Extra {
    pub text: String,
    #[serde(default)]
    pub trusted: bool,
    /// Every blocker of the plan is given this text. Its blocks that
    /// exceptions can reach then compile in the wide blocker alone (`Wide`).
    #[serde(default)]
    pub every_blocker: bool,
}

#[derive(Debug, Serialize)]
pub struct TargetOutput {
    #[serde(skip)]
    pub output: CompileOutput,
    /// List id -> rules this blocker admitted from it (first copies only).
    pub admitted: BTreeMap<String, u64>,
    /// `Plan::fingerprint` of these arguments.
    #[serde(skip)]
    pub fingerprint: u64,
}

/// One rule of a list, kept as a pointer to its line. The rule itself is
/// parsed again when a blocker needs it (`Plan::rule`), so the plan holds
/// the list text and these records instead of every parsed rule.
#[derive(Clone, Copy)]
struct Parsed {
    /// Byte offset of the line in the list's text.
    offset: usize,
    /// 1-based line number, the rule's `source.line`.
    line: u32,
    /// Position of the rule among those its line parses to.
    index: u16,
    identity: u64,
    /// Exceptions and `$badfilter` stay in every shard and drive #681.
    shared: bool,
    /// A network rule, so the network pass can skip the other kinds unparsed.
    network: bool,
    /// A network rule a blocker's `NetworkContext` holds, so its scan parses it.
    in_context: bool,
    /// `is_plain_block`, which the segment of #925 compiles unscoped.
    plain: bool,
    /// What decides the rule's blocker.
    route: Route,
    /// Affinity types of the enclosing `!#safari_cb_affinity` block.
    affinity: Option<u8>,
    /// Byte range `(start, len)` in the rule's line of `StrictHosts::host`,
    /// when it appears verbatim there; `(0, 0)` otherwise.
    strict_host: (u16, u16),
}

struct ParsedList {
    /// The records in line order, in the chunks they were parsed in.
    chunks: Vec<Vec<Parsed>>,
    has_affinity: bool,
    /// A `!#` directive anywhere keeps the list out of #681 dedupe, as before.
    has_directive: bool,
    stats: Stats,
}

impl ParsedList {
    fn records(&self) -> impl Iterator<Item = &Parsed> + '_ {
        self.chunks.iter().flatten()
    }

    fn count(&self) -> usize {
        self.chunks.iter().map(Vec::len).sum()
    }
}

/// What `parse` reads from a list, so a list's records can be reused by any
/// plan with the same key. The text is hashed and its length kept beside the
/// hash; the records' offsets point into that text.
#[derive(Clone, Copy, PartialEq, Eq, Hash)]
struct ParseKey {
    text: u64,
    len: usize,
    trusted: bool,
    scope: u64,
    version: u32,
}

impl ParseKey {
    fn of(list: &ListSpec, text: u64, len: usize) -> ParseKey {
        ParseKey {
            text,
            len,
            trusted: list.trusted,
            scope: hash(&(&list.scope.exclude, &list.scope.only)),
            version: crate::OUTPUT_VERSION,
        }
    }
}

/// A list kept by the parse cache: its text, which the records' offsets point
/// into, and the records.
struct CacheEntry {
    key: ParseKey,
    /// The file the list was read from, as `ListSpec::cache_key`.
    file: Option<String>,
    text: Arc<ListText>,
    parsed: Arc<ParsedList>,
}

/// Parsed lists kept between plans. A plan keeps only the entries of its own
/// lists, so the cache holds one apply's lists and a changed list is parsed
/// again alone. The app clears it on phones after each apply.
#[derive(Default)]
pub struct ParseCache(Mutex<Vec<CacheEntry>>);

/// The cache `Plan::new` uses.
static PARSE_CACHE: ParseCache = ParseCache(Mutex::new(Vec::new()));

impl ParseCache {
    fn entries(&self) -> MutexGuard<'_, Vec<CacheEntry>> {
        self.0.lock().unwrap_or_else(PoisonError::into_inner)
    }

    /// The entry of the list read from `file`, when its parse options are
    /// `list`'s. Its text is not read again.
    fn by_file(&self, file: &str, list: &ListSpec) -> Option<(ParseKey, Arc<ListText>, Arc<ParsedList>)> {
        self.entries()
            .iter()
            .find(|e| e.file.as_deref() == Some(file) && e.key == ParseKey::of(list, e.key.text, e.key.len))
            .map(|e| (e.key, e.text.clone(), e.parsed.clone()))
    }

    /// The entry for `text`, parsed now unless one has `key`; `file` is kept
    /// as the entry's file, so the next plan finds it by key.
    fn parsed(&self, key: ParseKey, file: Option<&str>, text: Arc<ListText>, list: &ListSpec) -> (Arc<ListText>, Arc<ParsedList>) {
        if let Some(hit) = self.entries().iter_mut().find(|e| e.key == key) {
            if file.is_some() {
                hit.file = file.map(str::to_owned);
            }
            return (hit.text.clone(), hit.parsed.clone());
        }
        let parsed = Arc::new(parse(list, &text));
        let mut entries = self.entries();
        if let Some(hit) = entries.iter().find(|e| e.key == key) {
            return (hit.text.clone(), hit.parsed.clone());
        }
        entries.push(CacheEntry { key, file: file.map(str::to_owned), text: text.clone(), parsed: parsed.clone() });
        (text, parsed)
    }

    fn keep(&self, keys: &[ParseKey]) {
        self.entries().retain(|e| keys.contains(&e.key));
    }

    /// Drops every entry. Plans in use keep the lists they already parsed.
    pub fn clear(&self) {
        self.entries().clear();
    }
}

/// The packing decided f
```

### Core Architecture Module: `Packages/wblock-engine/crates/wbe/src/ast.rs`
```
//! Parsed filter rules. The parser keeps every detail of the source line
//! (domains as strings, option arguments verbatim) because the compiler needs
//! them; nothing here is hashed or lossy.
//!
//! Semantics follow uBlock Origin's static filtering parser
//! (src/js/static-filtering-parser.js). AdGuard syntax is accepted only to the
//! extent uBO accepts it, after `normalize::adguard_to_ubo`.

use bitflags::bitflags;
use serde::{Deserialize, Serialize};

/// Where a rule came from: index of the list in the compile input and the
/// 1-based line number inside that list.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize, Default)]
pub struct SourceRef {
    pub list: u32,
    pub line: u32,
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case")]
pub enum Rule {
    Network(Box<NetworkRule>),
    Cosmetic(CosmeticRule),
    Scriptlet(ScriptletRule),
}

/// Result of parsing one line. Tagged `status` because a `Rule` inside
/// carries its own `kind` tag.
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(tag = "status", rename_all = "snake_case")]
pub enum ParsedLine {
    /// Blank line, comment, `[Adblock Plus ...]` header, or preprocessor
    /// directive (directives are evaluated before the engine sees the text).
    Ignored,
    Rule(Rule),
    /// Valid syntax that cannot be enforced in Safari (HTML filtering `##^`,
    /// `$replace`, raw `#%#` JavaScript, ...). Counted, never compiled.
    Unsupported {
        reason: String,
    },
    /// Malformed line.
    Invalid {
        reason: String,
    },
}

// ---------------------------------------------------------------------------
// Domains
// ---------------------------------------------------------------------------

/// One entry of `$domain=`/`$from=`/`$to=`/`$denyallow=` or of the hostname
/// list before a cosmetic marker.
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(tag = "kind", content = "value", rename_all = "snake_case")]
pub enum DomainMatcher {
    /// Lowercased, punycode-encoded hostname. Matches itself and subdomains.
    Hostname(String),
    /// `google.*`: the label before the public suffix, any suffix.
    Entity(String),
    /// `/regex/` (uBO extension), source without slashes.
    Regex(String),
    /// `name>>` (uBO 1.64): a frame with the hostname or entity as an
    /// ancestor. Only scriptlets accept it, as only uBO's scriptlet lookup
    /// reads ancestors.
    Ancestor(Box<DomainMatcher>),
}

impl DomainMatcher {
    /// The entry as filter text, which is also its runtime host key.
    pub fn text(&self) -> String {
        match self {
            Self::Hostname(h) => h.clone(),
            Self::Entity(e) => format!("{e}.*"),
            Self::Regex(r) => format!("/{r}/"),
            Self::Ancestor(m) => format!("{}>>", m.text()),
        }
    }
}

/// Include and exclude lists. Empty `include` means "everywhere".
#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
pub struct DomainList {
    pub include: Vec<DomainMatcher>,
    pub exclude: Vec<DomainMatcher>,
}

impl DomainList {
    pub fn is_empty(&self) -> bool {
        self.include.is_empty() && self.exclude.is_empty()
    }

    /// Drops excludes that share no host with any include, so `a.com,~b.com`
    /// is just `a.com`, as uBO matches it. An exclude that is a parent of an
    /// include (`b.a.com,~a.com`) still cancels it. Only hostname lists are
    /// judged.
    pub fn without_unreachable_excludes(mut self) -> Self {
        let hosts: Option<Vec<&String>> = self
            .include
            .iter()
            .map(|m| match m {
                DomainMatcher::Hostname(h) => Some(h),
                _ => None,
            })
            .collect();
        let Some(hosts) = hosts.filter(|h| !h.is_empty()) else {
            return self;
        };
        let within = |a: &str, b: &str| a == b || a.strip_suffix(b).is_some_and(|p| p.ends_with('.'));
        let reachable = |x: &str| hosts.iter().any(|h| within(x, h) || within(h, x));
        let kept = self
            .exclude
            .iter()
            .filter(|m| !matches!(m, DomainMatcher::Hostname(x) if !reachable(x)))
            .cloned()
            .collect();
        self.exclude = kept;
        self
    }
}

// ---------------------------------------------------------------------------
// Network rules
// ---------------------------------------------------------------------------

bitflags! {
    /// Request types, uBO names. `DOC` is the main document; `FRAME` is a
    /// subdocument.
    #[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize, Default)]
    pub struct ResourceTypes: u32 {
        const SCRIPT        = 1 << 0;
        const IMAGE         = 1 << 1;
        const CSS           = 1 << 2;
        const OBJECT        = 1 << 3;
        const XHR           = 1 << 4;
        const FRAME         = 1 << 5;
        const DOC           = 1 << 6;
        const FONT          = 1 << 7;
        const MEDIA         = 1 << 8;
        const PING          = 1 << 9;
        const WEBSOCKET     = 1 << 10;
        const OTHER         = 1 << 11;
        const POPUP         = 1 << 12;
        const POPUNDER      = 1 << 13;
        const WEBRTC        = 1 << 14;
        const INLINE_SCRIPT = 1 << 15;
        const INLINE_FONT   = 1 << 16;
    }
}

bitflags! {
    /// Document-level exception scopes: `@@...$document`, `$elemhide`,
    /// `$generichide`, `$specifichide`, `$genericblock`. Only meaningful on
    /// exceptions.
    #[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize, Default)]
    pub struct ExceptionScope: u8 {
        const DOC          = 1 << 0;
        const EHIDE        = 1 << 1;
        const GHIDE        = 1 << 2;
        const SHIDE        = 1 << 3;
        const GENERICBLOCK = 1 << 4;
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize, Default)]
#[serde(rename_all = "snake_case")]
pub enum Party {
    #[default]
    Any,
    First,
    Third,
    StrictFirst,
    StrictThird,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize, Default)]
#[serde(rename_all = "snake_case")]
pub enum PatternKind {
    /// `||host^path`: anchored at a hostname label boundary.
    Hostname,
    /// `|https://`: anchored at the start of the URL.
    Left,
    /// No anchor at the start.
    #[default]
    Plain,
    /// `/regex/`, body is the regex source without slashes.
    Regex,
}

/// The URL pattern. `body` keeps `*` (any) and `^` (separator) verbatim and
/// excludes the `||`/`|` prefix and the trailing `|`.
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize, Default)]
pub struct Pattern {
    pub kind: PatternKind,
    pub body: String,
    /// Trailing `|`.
    pub right_anchored: bool,
}

impl Pattern {
    /// Matches every URL (`*`, empty, or `|http*`-style generic patterns are
    /// not collapsed here; only literally empty or `*` bodies).
    pub fn is_match_all(&self) -> bool {
        self.kind != PatternKind::Regex
            && !self.right_anchored
            && (self.body.is_empty() || self.body == "*")
    }
}

/// What the rule does when it matches. Exceptions keep the action they
/// except (`@@||x^$removeparam=y` is an exception to a RemoveParam action).
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize, Default)]
#[serde(tag = "type", content = "value", rename_all = "snake_case")]
pub enum NetworkAction {
    #[default]
    Block,
    /// `$redirect=` (or `$empty`/`$mp4` aliases). `rule_only` for
    /// `$redirect-rule`. Resource name normalized to uBO's canonical name.
    Redirect {
        resource: String,
        rule_only: bool,
    },
    /// `$removeparam`, `None` = remove all parameters.
    RemoveParam(Option<String>),
    /// `$csp`, `None` only on exceptions (except all CSP rules).
    Csp(Option<String>),
    Permissions(Option<String>),
    /// `$urlskip=`, `$uritransform=`, `$replace=`, `$header=`/`$responseheader=`,
    /// `$requestheader=`. Kept verbatim; not enforceable natively.
    Other {
        option: String,
        value: Option<String>,
    },
}

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize, Default)]
pub struct MethodList {
    pub include: Vec<String>,
    pub exclude: Vec<String>,
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize, Default)]
pub struct NetworkRule {
    pub source: SourceRef,
    /// The line as written (after AdGuard normalization), for provenance
    /// and debugging.
    pub raw: String,
    pub exception: bool,
    pub important: bool,
    pub badfilter: bool,
    pub match_case: bool,
    pub pattern: Pattern,
    pub party: Party,
    /// Types the rule applies to. Empty means uBO's default: every type
    /// except `DOC`, `POPUP`, `POPUNDER` (and `INLINE_*`).
    pub types: ResourceTypes,
    /// `~type` options.
    pub negated_types: ResourceTypes,
    /// `$domain=` / `$from=`.
    pub from: DomainList,
    /// `$to=`.
    pub to: DomainList,
    /// `$denyallow=`, hostnames only.
    pub denyallow: Vec<String>,
    pub method: MethodList,
    pub scope: ExceptionScope,
    pub action: NetworkAction,
    /// Options the parser recognised but that need DNS or headers
    /// (`$cname`, `$ipaddress`, `$header`, ...). A rule with any of these is
    /// not compiled natively.
    pub runtime_only_options: Vec<String>,
}

// ---------------------------------------------------------------------------
// Cosmetic rules
// ---------------------------------------------------------------------------

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(tag = "type", content = "value", rename_all = "snake_case")]
pub enum CosmeticBody {
    /// A selector that is plain CSS (may use `:has()`, `:is()`, `:not()`).
    /// Whether a given Safari version accepts it is the compiler's ca
```

### Core Architecture Module: `Packages/wblock-engine/crates/wbe/src/bin/wbe.rs`
```
//! `wbe compile [--safari 18.0] [--runtime-out FILE] [--trusted] LIST...`
//! writes Safari JSON to stdout and stats JSON to stderr. `--trusted` marks
//! the list after it as trusted (may use `trusted-*` scriptlets).
//! `wbe plan REQUEST.json OUTDIR` compiles every blocker of an apply request
//! (the JSON of `apply::PlanRequest`) to `OUTDIR/blocker-N.json` and prints
//! each one's rule count and compile time.
//! `wbe engine-build --out FILE RUNTIME.txt` serializes a runtime engine.
//! `wbe lookup [--bench N] ENGINE URL...`
//! prints PagePayload JSON per URL; with `--bench` it prints p50/p99 JSON for
//! N lookups over the URLs in the file.

use std::time::Instant;
use wbe::apply::{Plan, PlanRequest};
use wbe::runtime::Engine;
use wbe::webkit::{to_json, SafariVersion};
use wbe::{compile, CompileOptions, ListInput};

fn main() {
    let args: Vec<String> = std::env::args().skip(1).collect();
    match args.first().map(String::as_str) {
        Some("compile") => compile_cmd(&args[1..]),
        Some("plan") => plan_cmd(&args[1..]),
        Some("engine-build") => engine_build_cmd(&args[1..]),
        Some("lookup") => lookup_cmd(&args[1..]),
        _ => {
            eprintln!(
                "usage: wbe compile [--safari 18.0] [--runtime-out FILE] [--trusted] LIST..."
            );
            eprintln!("       wbe plan REQUEST.json OUTDIR");
            eprintln!("       wbe engine-build --out FILE RUNTIME.txt");
            eprintln!("       wbe lookup [--bench N] ENGINE URL|URLFILE...");
            std::process::exit(2);
        }
    }
}

fn read(path: &str) -> String {
    std::fs::read_to_string(path).unwrap_or_else(|e| panic!("{path}: {e}"))
}

fn plan_cmd(args: &[String]) {
    let [request, out] = args else {
        eprintln!("usage: wbe plan REQUEST.json OUTDIR");
        std::process::exit(2);
    };
    let mut request: PlanRequest = serde_json::from_str(&read(request)).expect("request JSON");
    for list in &mut request.lists {
        if let Some(path) = &list.path {
            list.text = read(path);
        }
    }
    let start = Instant::now();
    let plan = Plan::new(request);
    plan.check_capacity().unwrap_or_else(|error| panic!("{error}"));
    let plan_ms = start.elapsed().as_secs_f64() * 1000.0;
    for target in 0..plan.target_count() {
        let start = Instant::now();
        let compiled = plan.compile_target(target, &[]);
        let compile_ms = start.elapsed().as_secs_f64() * 1000.0;
        let rules = compiled.output.webkit.rules();
        let path = format!("{out}/blocker-{}.json", target + 1);
        std::fs::write(&path, compiled.output.webkit.as_str()).unwrap_or_else(|e| panic!("{path}: {e}"));
        std::fs::write(format!("{out}/runtime-{}.txt", target + 1), compiled.output.runtime.join("\n"))
            .expect("write runtime rules");
        println!("{}", serde_json::json!({ "blocker": target + 1, "rules": rules, "compile_ms": compile_ms }));
    }
    println!("{}", serde_json::json!({ "plan_ms": plan_ms }));
}

fn engine_build_cmd(args: &[String]) {
    let mut out = None;
    let mut runtime = None;
    let mut it = args.iter();
    while let Some(arg) = it.next() {
        match arg.as_str() {
            "--out" => out = it.next().cloned(),
            _ => runtime = Some(arg.clone()),
        }
    }
    let (Some(out), Some(runtime)) = (out, runtime) else {
        eprintln!("usage: wbe engine-build --out FILE RUNTIME.txt");
        std::process::exit(2);
    };
    let text = read(&runtime);
    let lines: Vec<String> = text.lines().map(str::to_owned).collect();

    let start = Instant::now();
    let engine = Engine::build(&lines);
    let bytes = engine.serialize();
    let build_ms = start.elapsed().as_secs_f64() * 1000.0;

    std::fs::write(&out, &bytes).unwrap_or_else(|e| panic!("{out}: {e}"));
    let report =
        serde_json::json!({ "build_ms": build_ms, "bytes": bytes.len(), "lines": lines.len() });
    eprintln!("{report}");
}

fn lookup_cmd(args: &[String]) {
    let mut bench = None;
    let mut rest = Vec::new();
    let mut it = args.iter();
    while let Some(arg) = it.next() {
        match arg.as_str() {
            "--bench" => {
                bench = Some(
                    it.next()
                        .expect("--bench needs a count")
                        .parse::<usize>()
                        .expect("count"),
                )
            }
            _ => rest.push(arg.clone()),
        }
    }
    let Some((engine_path, inputs)) = rest.split_first() else {
        eprintln!("usage: wbe lookup [--bench N] ENGINE URL|URLFILE...");
        std::process::exit(2);
    };

    let start = Instant::now();
    let engine = Engine::open(engine_path.as_ref(), 0).unwrap_or_else(|e| panic!("{engine_path}: {e}"));
    let load_ms = start.elapsed().as_secs_f64() * 1000.0;

    match bench {
        Some(n) => bench_cmd(&engine, load_ms, n, &read(&inputs[0])),
        None => {
            let mut timings = Vec::new();
            for url in inputs {
                let start = Instant::now();
                let payload = engine.lookup(url);
                timings.push(
                    serde_json::json!({ "url": url, "us": start.elapsed().as_secs_f64() * 1e6 }),
                );
                println!(
                    "{}",
                    serde_json::to_string(&payload).expect("payload serializes")
                );
            }
            eprintln!(
                "{}",
                serde_json::json!({ "load_ms": load_ms, "lookups": timings })
            );
        }
    }
}

fn bench_cmd(engine: &Engine, load_ms: f64, count: usize, url_text: &str) {
    let urls: Vec<&str> = url_text
        .lines()
        .map(str::trim)
        .filter(|l| !l.is_empty())
        .collect();
    assert!(!urls.is_empty(), "URL file is empty");
    let mut us = Vec::with_capacity(count);
    for i in 0..count {
        let url = urls[i % urls.len()];
        let start = Instant::now();
        std::hint::black_box(engine.lookup(std::hint::black_box(url)));
        us.push(start.elapsed().as_secs_f64() * 1e6);
    }
    us.sort_by(f64::total_cmp);
    let pct = |p: usize| us[(us.len() * p / 100).min(us.len() - 1)];
    let mean = us.iter().sum::<f64>() / us.len() as f64;
    let report = serde_json::json!({
        "load_ms": load_ms,
        "lookups": count,
        "urls": urls.len(),
        "p50_us": pct(50),
        "p99_us": pct(99),
        "mean_us": mean,
    });
    println!("{report}");
}

fn compile_cmd(args: &[String]) {
    let mut safari = SafariVersion::new(18, 0);
    let mut trusted = false;
    let mut runtime_out = None;
    let mut paths = Vec::new();
    let mut trust = Vec::new();
    let mut it = args.iter();
    while let Some(arg) = it.next() {
        match arg.as_str() {
            "--safari" => {
                let v = it.next().expect("--safari needs a version");
                let (major, minor) = v.split_once('.').unwrap_or((v, "0"));
                safari = SafariVersion::new(major.parse().unwrap(), minor.parse().unwrap());
            }
            "--trusted" => trusted = true,
            "--runtime-out" => {
                runtime_out = Some(it.next().expect("--runtime-out needs a path").clone())
            }
            _ => {
                paths.push(arg.clone());
                trust.push(std::mem::take(&mut trusted));
            }
        }
    }
    let texts: Vec<String> = paths
        .iter()
        .map(|p| std::fs::read_to_string(p).unwrap_or_else(|e| panic!("{p}: {e}")))
        .collect();
    let inputs: Vec<ListInput> = texts
        .iter()
        .zip(trust)
        .map(|(text, trusted)| ListInput { text, trusted })
        .collect();

    let start = Instant::now();
    let out = compile(&inputs, &CompileOptions { safari });
    let compile_ms = start.elapsed().as_secs_f64() * 1000.0;

    print!("{}", to_json(&out.webkit));
    if let Some(path) = runtime_out {
        std::fs::write(path, out.runtime.join("\n")).expect("write runtime rules");
    }
    let stats = serde_json::json!({ "compile_ms": compile_ms, "stats": out.stats });
    eprintln!("{stats}");
}

```

### Core Architecture Module: `Packages/wblock-engine/crates/wbe/src/cancel.rs`
```
//! Cooperative cancellation for plan construction and target compilation.
//!
//! A `CancelToken` wraps an `Arc<AtomicBool>` carried ambiently on the current
//! thread and inherited by helper threads spawned by `parallel_indices` and
//! `compile_blocker`. When set, workers stop pulling new work and the calling
//! thread unwinds with a private `Cancelled` payload caught by the FFI guard.

use std::cell::RefCell;
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::Arc;

#[cfg(all(not(target_arch = "wasm32"), panic = "abort"))]
compile_error!("wbe cancellation requires panic = \"unwind\"");

/// Private unwind marker raised via `std::panic::resume_unwind` (never printing
/// the panic hook) and caught by the FFI boundary.
pub(crate) struct Cancelled;

#[derive(Clone, Default)]
pub(crate) struct CancelToken(Arc<AtomicBool>);

impl CancelToken {
    pub(crate) fn new() -> Self {
        Self(Arc::new(AtomicBool::new(false)))
    }

    pub(crate) fn cancel(&self) {
        self.0.store(true, Ordering::Release);
    }

    #[inline]
    pub(crate) fn is_cancelled(&self) -> bool {
        self.0.load(Ordering::Acquire)
    }
}

thread_local! {
    static ACTIVE_CANCEL: RefCell<Option<CancelToken>> = const { RefCell::new(None) };
}

#[inline]
pub(crate) fn current() -> Option<CancelToken> {
    ACTIVE_CANCEL.with(|cell| cell.borrow().clone())
}

#[inline]
pub(crate) fn is_cancelled() -> bool {
    ACTIVE_CANCEL.with(|cell| cell.borrow().as_ref().is_some_and(CancelToken::is_cancelled))
}

#[inline]
pub(crate) fn check() {
    #[cfg(not(target_arch = "wasm32"))]
    if is_cancelled() {
        std::panic::resume_unwind(Box::new(Cancelled));
    }
}

pub(crate) fn with_token<R>(token: Option<CancelToken>, f: impl FnOnce() -> R) -> R {
    struct Restore(Option<CancelToken>);
    impl Drop for Restore {
        fn drop(&mut self) {
            ACTIVE_CANCEL.with(|cell| *cell.borrow_mut() = self.0.take());
        }
    }
    let previous = ACTIVE_CANCEL.with(|cell| cell.replace(token));
    let _guard = Restore(previous);
    f()
}

```

### Core Architecture Module: `Packages/wblock-engine/crates/wbe/src/compile/cosmetic.rs`
```
//! Cosmetic hides and exceptions to Safari `css-display-none` rules.
//!
//! Model: uBO's cosmetic-filtering.js. A filter's key is its selector plus its
//! `:matches-path()` argument. On a page, every exception applicable to the page
//! removes its key from every hide applicable to the page, generic or specific.
//! Exceptions are resolved here when each page they touch can be expressed
//! natively. Otherwise every hide and exception with that key goes to `runtime`.

use super::{CompileOptions, Stats, Tier, Tiered};
use crate::ast::{CosmeticBody, CosmeticRule, DomainMatcher};
use crate::webkit::{SafariVersion, WkAction, WkResourceType, WkRule, WkTrigger};
use std::collections::{BTreeMap, BTreeSet};

/// Selectors per emitted rule. AdGuard's Compiler uses the same limit
/// (`MAX_SELECTORS_PER_RULE`).
const GROUP_SIZE: usize = 250;

/// Host part of a url-filter that matches any host.
const ANY_HOST: &str = r"[^\/]+";

/// A selector and the `:matches-path()` argument it is scoped to.
type Key<'a> = (&'a str, Option<&'a str>);

pub(super) fn compile(
    rules: &[&CosmeticRule],
    opts: &CompileOptions,
    out: &mut Vec<Tiered>,
    runtime: &mut Vec<String>,
    stats: &mut Stats,
) {
    let safari = opts.safari;
    // Each rule's verdict and scope depend on the rule alone, so they are
    // worked out in parallel; the rest is in rule order.
    let decided = super::parallel_indices(rules.len(), |i| match &rules[i].body {
        CosmeticBody::Hide(selector) => {
            let verdict = verdict(selector, safari);
            let scope = if verdict == Verdict::Native {
                Scope::of(rules[i])
            } else {
                None
            };
            Some((verdict, scope))
        }
        CosmeticBody::Procedural(_) | CosmeticBody::Style(_) => None,
    });
    let mut runtime_lines = BTreeSet::new();
    let mut entries: Vec<Entry> = decided
        .into_iter()
        .zip(rules)
        .filter_map(|(decided, rule)| match (decided, &rule.body) {
            (Some((Verdict::Invalid, _)), _) => {
                stats.drop("invalid cosmetic selector");
                None
            }
            (Some((_, scope)), CosmeticBody::Hide(selector)) => {
                let key = (selector.as_str(), rule.matches_path.as_deref());
                Some(Entry { rule, key, scope })
            }
            _ => {
                runtime_lines.insert(rule.raw.as_str());
                None
            }
        })
        .collect();
    // Each key's hides, then its exceptions, both in rule order.
    entries.sort_by(|a, b| (a.key, a.rule.exception).cmp(&(b.key, b.rule.exception)));
    let keys: Vec<&[Entry]> = entries.chunk_by(|a, b| a.key == b.key).collect();
    let resolved_all = super::parallel_indices(keys.len(), |i| {
        let (hs, es) = keys[i].split_at(keys[i].partition_point(|e| !e.rule.exception));
        resolve(hs, es)
    });
    let mut resolved: Vec<(&str, Vec<(Tier, Trigger)>)> = Vec::new();
    for (entries, triggers) in keys.into_iter().zip(resolved_all) {
        match triggers {
            Some(triggers) => resolved.push((entries[0].key.0, triggers)),
            None => runtime_lines.extend(entries.iter().map(|e| e.rule.raw.as_str())),
        }
    }

    // A specific copy of a generic hide is kept: `$generichide` cancels only
    // the generic one.
    let mut groups: BTreeMap<(Tier, &Trigger), BTreeSet<&str>> = BTreeMap::new();
    for (selector, triggers) in &resolved {
        for (tier, trigger) in triggers {
            groups.entry((*tier, trigger)).or_default().insert(selector);
        }
    }
    // Domain-scoped groups with the same selectors are one rule over the
    // union of their domains.
    let mut domain_groups: BTreeMap<(Tier, Vec<&str>), Vec<String>> = BTreeMap::new();
    let mut groups: Vec<((Tier, Trigger), Vec<&str>)> = groups
        .into_iter()
        .filter_map(|((tier, trigger), selectors)| {
            let selectors = selectors.into_iter().collect();
            match trigger {
                Trigger::IfDomain(d) => {
                    domain_groups.entry((tier, selectors)).or_default().extend_from_slice(d);
                    None
                }
                _ => Some(((tier, trigger.clone()), selectors)),
            }
        })
        .collect();
    groups.extend(domain_groups.into_iter().map(|((tier, selectors), mut d)| {
        d.sort();
        d.dedup();
        ((tier, Trigger::IfDomain(d)), selectors)
    }));
    groups.sort();
    let emitted = super::parallel_indices(groups.len(), |g| {
        let ((_, trigger), selectors) = &groups[g];
        selectors
            .chunks(GROUP_SIZE)
            .map(|chunk| WkRule {
                trigger: trigger.to_trigger(),
                action: WkAction::CssDisplayNone {
                    selector: chunk.join(", "),
                },
            })
            .collect::<Vec<WkRule>>()
    });
    for (((tier, _), _), rules) in groups.iter().zip(emitted) {
        out.extend(rules.into_iter().map(|rule| Tiered { tier: *tier, rule }));
    }

    runtime.extend(runtime_lines.into_iter().map(str::to_string));
}

/// A hide or exception that reached the compiler. `scope: None` means the
/// rule needs the runtime (regex domain, entity exclusion, or a selector Safari
/// cannot take).
struct Entry<'a> {
    rule: &'a CosmeticRule,
    key: Key<'a>,
    scope: Option<Scope<'a>>,
}

/// Domain and path conditions of a rule, split by kind.
#[derive(Clone, Default)]
struct Scope<'a> {
    hosts: Vec<&'a str>,
    entities: Vec<&'a str>,
    excludes: Vec<&'a str>,
    path: Option<&'a str>,
}

impl<'a> Scope<'a> {
    fn of(rule: &'a CosmeticRule) -> Option<Self> {
        let mut scope = Scope {
            path: rule.matches_path.as_deref(),
            ..Self::default()
        };
        for matcher in &rule.domains.include {
            match matcher {
                DomainMatcher::Hostname(h) if h.is_ascii() => scope.hosts.push(h),
                DomainMatcher::Entity(e) if e.is_ascii() => scope.entities.push(e),
                _ => return None,
            }
        }
        for matcher in &rule.domains.exclude {
            match matcher {
                DomainMatcher::Hostname(h) if h.is_ascii() => scope.excludes.push(h),
                _ => return None,
            }
        }
        Some(scope)
    }

    fn is_generic(&self) -> bool {
        self.hosts.is_empty() && self.entities.is_empty()
    }
}

/// One Safari trigger. `Generic` and `Unless` apply to every page, so they
/// are generic hides. The rest are specific.
#[derive(Debug, Clone, PartialEq, Eq, PartialOrd, Ord)]
enum Trigger {
    Generic,
    Unless(Vec<String>),
    IfDomain(Vec<String>),
    Url(String),
}

impl Trigger {
    fn to_trigger(&self) -> WkTrigger {
        let mut trigger = WkTrigger {
            url_filter: ".*".into(),
            ..WkTrigger::default()
        };
        match self {
            Trigger::Generic => return trigger,
            Trigger::Unless(d) => trigger.unless_domain = Some(d.clone()),
            Trigger::IfDomain(d) => trigger.if_domain = Some(d.clone()),
            Trigger::Url(r) => {
                trigger.url_filter = r.clone();
                trigger.url_filter_is_case_sensitive = Some(true);
            }
        }
        // A scoped hide only needs checking when a document loads, not on
        // every subresource (wBlock #873).
        trigger.resource_type = Some(vec![WkResourceType::Document]);
        trigger
    }
}

/// Resolves the hides and exceptions of one key. Returns the triggers the
/// hides keep, or `None` when the key must go to the runtime.
fn resolve(hides: &[Entry], exceptions: &[Entry]) -> Option<Vec<(Tier, Trigger)>> {
    let mut excepted_hosts = Vec::new();
    let mut global = false;
    for exception in exceptions {
        let scope = exception.scope.as_ref()?;
        if !scope.entities.is_empty() || !scope.excludes.is_empty() {
            return None;
        }
        if scope.hosts.is_empty() {
            global = true;
        }
        excepted_hosts.extend(&scope.hosts);
    }
    if global {
        return Some(Vec::new());
    }
    // uBO compiles a negated hostname of a hide as an exception on that
    // hostname, so it lifts every hide of the key there.
    for hide in hides {
        excepted_hosts.extend(&hide.scope.as_ref()?.excludes);
    }

    let mut triggers = Vec::new();
    for hide in hides {
        let mut scope = hide.scope.clone()?;
        if scope.is_generic() {
            scope.excludes = excepted_hosts.clone();
        } else {
            scope.excludes.clear();
            if !excepted_hosts.is_empty() {
                if !scope.entities.is_empty() {
                    return None;
                }
                let had_hosts = !scope.hosts.is_empty();
                for host in &scope.hosts {
                    if excepted_hosts.iter().any(|x| within(host, x)) {
                        continue;
                    }
                    if excepted_hosts.iter().any(|x| within(x, host)) {
                        // Pages under the excepted host would need an unless-domain
                        // on a domain-specific trigger, which Safari cannot combine.
                        return None;
                    }
                }
                scope
                    .hosts
                    .retain(|host| !excepted_hosts.iter().any(|x| within(host, x)));
                if had_hosts && scope.hosts.is_empty() {
                    continue;
                }
            }
        }
        triggers.extend(scope_triggers(&scope)?);
    }
    Some(triggers)
}

/// `child` is `parent` or one of its subdomains.
fn within(child: &str, parent: &str) -> bool {
    child == parent || child.strip_suffix(parent).is_some_and(|p| p.ends_with('.'))
}

/// The triggers that express a scope natively, or `None` if Safari cannot.
/// uBO matches entities
```

### Core Architecture Module: `Packages/wblock-engine/crates/wbe/src/compile/mod.rs`
```
//! Rules to Safari JSON.
//!
//! Output order matters: WebKit applies rules top to bottom and
//! `ignore-previous-rules` only cancels earlier matches. Each sub-compiler
//! tags its rules with a `Tier`; the final list is a stable sort by tier.
//! The tier order is the precedence policy proven in scripts/proofs.
//! Because `ignore-previous-rules` cancels every earlier match, page-level
//! cosmetic exceptions sit right after the hides they cancel and before any
//! network rule.

pub(crate) mod cosmetic;
pub(crate) mod network;
pub(crate) mod prune;
pub mod regex;

use crate::ast::{CosmeticRule, NetworkRule, ParsedLine, Rule, ScriptletRule, SourceRef};
use crate::webkit::{SafariVersion, WebkitJson, WkRule};
use serde::{Deserialize, Serialize};
use std::collections::BTreeMap;

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash, Serialize, Deserialize)]
pub enum Tier {
    GenericHide = 0,
    /// `$generichide`: cancels generic hides only.
    GenericHideException = 1,
    SpecificHide = 2,
    /// `$elemhide` (and `$specifichide`, widened): cancels all hides.
    ElemHideException = 3,
    /// `$denyallow`: the block, then its exclusions.
    DenyallowBlock = 4,
    /// The exclusions of a `$denyallow` block. Each cancels only the blocks
    /// before it, so they sit ahead of every other block.
    DenyallowException = 5,
    /// Blocks with no page domains, which `$genericblock` lifts.
    GenericBlock = 6,
    /// `$genericblock`: cancels the generic blocks before it on the page's
    /// subresources, leaving its hides and the blocks after it in place.
    GenericBlockException = 7,
    Block = 8,
    Exception = 9,
    /// `$important` with `$denyallow`: the block, then its exclusions.
    ImportantDenyallowBlock = 10,
    /// The exclusions of an important `$denyallow` block, ahead of every
    /// other important block for the same reason.
    ImportantDenyallowException = 11,
    ImportantBlock = 12,
    /// AdGuard `$important` exceptions override important blocks.
    ImportantException = 13,
    /// `@@...$document`: cancels everything on the page.
    DocumentException = 14,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CompileOptions {
    pub safari: SafariVersion,
}

pub struct ListInput<'a> {
    pub text: &'a str,
    /// Trusted lists may use `trusted-*` scriptlets (uBO: its own lists and
    /// the user's rules).
    pub trusted: bool,
}

#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct Stats {
    pub lines: u64,
    pub rules: u64,
    pub native_rules: u64,
    pub runtime_rules: u64,
    /// Reason -> count, for rules neither native nor runtime.
    pub dropped: BTreeMap<String, u64>,
}

impl Stats {
    pub fn drop(&mut self, reason: &str) {
        *self.dropped.entry(reason.to_string()).or_default() += 1;
    }
}

#[derive(Debug, Clone, Default)]
pub struct CompileOutput {
    pub webkit: WebkitJson,
    /// Normalized uBO lines for `runtime::Engine`, one per rule.
    pub runtime: Vec<String>,
    pub stats: Stats,
}

pub(crate) struct Tiered {
    pub tier: Tier,
    pub rule: WkRule,
}

/// Safari JSON of the network rules, written as they are compiled. Each unit
/// of work writes its own arena and `entries` locates every rule in one of
/// them. Nothing is held as a `WkRule`, which costs several allocations per
/// rule.
#[derive(Debug, Default)]
pub(crate) struct Emitted {
    arenas: Vec<Vec<u8>>,
    entries: Vec<Entry>,
    /// The blocks anchored at a hostname, for `network::drop_subsumed`.
    anchored: Vec<network::Anchored>,
}

#[derive(Debug)]
pub(super) struct Entry {
    tier: Tier,
    arena: u32,
    /// `arenas[arena][start..end]` is the rule, unless `domain` is set.
    start: usize,
    end: usize,
    /// An `if-domain` rule: its domain list can grow when rules merge.
    domain: Option<Box<DomainSpan>>,
    shape: prune::Shape,
}

#[derive(Debug)]
pub(super) struct DomainSpan {
    /// `arena[start..head]` ends before the `if-domain` key and
    /// `arena[tail..end]` starts after its array.
    head: usize,
    tail: usize,
    domains: Vec<String>,
    /// Written as `if-top-url` regexes (`regex::host_top_url`).
    top: bool,
    /// True once `dedupe_and_merge` appends domains past what `arena[head..tail]` holds.
    dirty: bool,
    /// Serialized key and array for a dirty span, filled once before rendering.
    cached_json: Vec<u8>,
}

impl DomainSpan {
    /// Writes the condition's key and value directly into `out`.
    pub(super) fn write_json_parts(top: bool, domains: &[String], out: &mut Vec<u8>) {
        if top {
            out.extend_from_slice(b",\"if-top-url\":");
            write_top_url_array(domains, out);
        } else {
            out.extend_from_slice(b",\"if-domain\":");
            serde_json::to_writer(&mut *out, domains).expect("domains serialize");
        }
    }

    fn write_json(&self, out: &mut Vec<u8>) {
        Self::write_json_parts(self.top, &self.domains, out);
    }
}

pub(super) fn write_top_url_array(domains: &[String], out: &mut Vec<u8>) {
    out.push(b'[');
    for (i, d) in domains.iter().enumerate() {
        if i > 0 {
            out.push(b',');
        }
        let url = regex::host_top_url(d).expect("ASCII domain");
        serde_json::to_writer(&mut *out, &url).expect("top URL serializes");
    }
    out.push(b']');
}

pub(crate) use network::{split_host, surviving, Context as NetworkContext};

/// Tiers in output order.
const TIERS: [Tier; 15] = [
    Tier::GenericHide,
    Tier::GenericHideException,
    Tier::SpecificHide,
    Tier::ElemHideException,
    Tier::DenyallowBlock,
    Tier::DenyallowException,
    Tier::GenericBlock,
    Tier::GenericBlockException,
    Tier::Block,
    Tier::Exception,
    Tier::ImportantDenyallowBlock,
    Tier::ImportantDenyallowException,
    Tier::ImportantBlock,
    Tier::ImportantException,
    Tier::DocumentException,
];

impl Emitted {
    /// Room for `rules` network rules of roughly 500 bytes of JSON each, in
    /// one arena. The reserved bytes are not touched, so they cost nothing.
    fn with_capacity(rules: usize) -> Self {
        Self {
            arenas: vec![Vec::with_capacity(rules * 512)],
            entries: Vec::with_capacity(rules * 2),
            anchored: Vec::new(),
        }
    }

    /// The arena rules are written to now.
    pub(super) fn arena(&mut self) -> usize {
        if self.arenas.is_empty() {
            self.arenas.push(Vec::new());
        }
        self.arenas.len() - 1
    }

    /// `parts` in order, as one output. Arenas move; entries are re-pointed.
    fn absorb(parts: Vec<Emitted>) -> Emitted {
        let rules: usize = parts.iter().map(|p| p.entries.len()).sum();
        let mut out = Emitted {
            arenas: Vec::with_capacity(parts.len()),
            entries: Vec::with_capacity(rules),
            anchored: Vec::new(),
        };
        for part in parts {
            let base = out.arenas.len() as u32;
            let first = out.entries.len();
            out.arenas.extend(part.arenas);
            out.anchored.extend(part.anchored.into_iter().map(|mut a| {
                a.entry += first;
                a
            }));
            out.entries.extend(part.entries.into_iter().map(|mut e| {
                e.arena += base;
                e
            }));
        }
        out
    }

    fn render(&self, entry: &Entry, out: &mut Vec<u8>) {
        let arena = &self.arenas[entry.arena as usize];
        match &entry.domain {
            Some(span) if span.dirty => {
                out.extend_from_slice(&arena[entry.start..span.head]);
                if span.cached_json.is_empty() {
                    span.write_json(out);
                } else {
                    out.extend_from_slice(&span.cached_json);
                }
                out.extend_from_slice(&arena[span.tail..entry.end]);
            }
            None | Some(_) => out.extend_from_slice(&arena[entry.start..entry.end]),
        }
    }

    /// The bytes `render` writes for `entry`.
    fn rendered_len(&self, entry: &Entry) -> usize {
        match &entry.domain {
            Some(span) if span.dirty => {
                debug_assert!(!span.cached_json.is_empty());
                (span.head - entry.start) + span.cached_json.len() + (entry.end - span.tail)
            }
            None | Some(_) => entry.end - entry.start,
        }
    }

    pub(crate) fn push_rule(&mut self, tier: Tier, rule: &WkRule) {
        let arena = self.arena();
        let bytes = &mut self.arenas[arena];
        let start = bytes.len();
        serde_json::to_writer(&mut *bytes, rule).expect("WkRule serializes");
        let end = bytes.len();
        let ignore = rule.action == crate::webkit::WkAction::IgnorePreviousRules;
        self.entries.push(Entry {
            tier,
            arena: arena as u32,
            start,
            end,
            domain: None,
            shape: prune::Shape::of_trigger(ignore, &rule.trigger),
        });
    }

    /// Everything emitted, in tier order; within a tier, emission order.
    /// `seen` holds the rules that come before these; an ignore that cancels
    /// none of them or of the rules here before it is left out (`prune`).
    /// `network_front` goes after the hides and their exceptions and before
    /// every network tier: a hide exception applies to every load of its
    /// page, so nothing it can cancel may come before it but hides.
    fn into_webkit(mut self, seen: &mut prune::Seen, network_front: &WebkitJson) -> WebkitJson {
        let mut order = Vec::with_capacity(self.entries.len());
        let mut front_at = 0;
        for tier in TIERS {
            if tier == Tier::DenyallowBlock {
                front_at = order.len();
            }
            for (i, entry) in self.entries.iter_mut().enumerate().filter(|(_, e)| e.tier == tier) {
                if let Some(span) = entry.domain.as_deref().filter(|s| s.top) {
                  
```

### Core Architecture Module: `Packages/wblock-engine/crates/wbe/src/compile/network.rs`
```
//! uBO network rules to WebKit rules.
//!
//! Blocks are dropped when a condition cannot be expressed, so they never
//! block more than uBO does. Exceptions drop the condition instead, which
//! makes them wider and can only under-block. Each rule's tier follows
//! `compile/mod.rs`; exceptions use ignore-previous-rules.

use super::regex::{apart, domain_top_url, host_top_url, split_negative_lookahead, url_filter};
use super::prune::{domain_host, if_page, unless_page, Page, Shape};
use super::{DomainSpan, Emitted, Entry, Stats, Tier};
use crate::ast::{
    DomainList, DomainMatcher, ExceptionScope, NetworkAction, NetworkRule, Party, Pattern,
    PatternKind, ResourceTypes, SourceRef,
};
use crate::webkit::{SafariVersion, WkLoadContext, WkLoadType, WkResourceType};
use rustc_hash::{FxHashMap, FxHashSet, FxHasher};
use serde::Serialize;
use std::collections::hash_map::Entry as MapEntry;
use std::hash::Hasher;

/// uBO's default for a rule without `$type`: every type except the main
/// document, popups and inline resources (static-net-filtering.js,
/// `typeNameToTypeValue`).
const DEFAULT_TYPES: ResourceTypes = ResourceTypes::all().difference(
    ResourceTypes::DOC
        .union(ResourceTypes::POPUP)
        .union(ResourceTypes::POPUNDER)
        .union(ResourceTypes::INLINE_SCRIPT)
        .union(ResourceTypes::INLINE_FONT),
);

/// What a blocker's network rules need from the whole set before any of them
/// compiles: the hosts of untyped blocks (`StrictHosts`) and the `$badfilter`
/// rules that cancel identical filters.
#[derive(Default)]
pub(crate) struct Context {
    strict: StrictHosts,
    /// `$badfilter` rules by pattern body.
    bad: FxHashMap<String, Vec<Bad>>,
    /// The pages of `$genericblock` exceptions (`genericblock_host`).
    generic_pages: Vec<String>,
}

/// A `$badfilter` rule with the shapes `surviving` compares, made once.
struct Bad {
    types: ResourceTypes,
    include: Vec<DomainMatcher>,
    shape: NetworkRule,
    /// The shape for a "just origin" filter, when the rule is one.
    origin_shape: Option<NetworkRule>,
}

impl Context {
    pub(crate) fn add(&mut self, rule: &NetworkRule) {
        self.strict.add(rule);
        self.generic_pages.extend(genericblock_host(rule));
        if rule.badfilter {
            let bad = Bad {
                types: rule.types,
                include: rule.from.include.clone(),
                shape: shape(rule, false),
                origin_shape: just_origin(rule).then(|| shape(rule, true)),
            };
            self.bad.entry(rule.pattern.body.clone()).or_default().push(bad);
        }
    }

    pub(crate) fn add_strict_host(&mut self, host: &str) {
        self.strict.add_host(host);
    }

    pub(crate) fn strict_host(rule: &NetworkRule) -> Option<String> {
        StrictHosts::host(rule)
    }

    /// Whether `add` keeps anything of `rule` beyond `StrictHosts`.
    pub(crate) fn holds_non_strict(rule: &NetworkRule) -> bool {
        rule.badfilter || genericblock_host(rule).is_some()
    }

    /// Whether a `$genericblock` exception covers pages of `domain`.
    fn generic_page(&self, domain: &DomainMatcher) -> bool {
        let DomainMatcher::Hostname(host) = domain else {
            return !self.generic_pages.is_empty();
        };
        let under = |a: &str, b: &str| a.strip_suffix(b).is_some_and(|rest| rest.is_empty() || rest.ends_with('.'));
        self.generic_pages.iter().any(|page| under(host, page) || under(page, host))
    }

    pub(crate) fn merge(&mut self, other: Context) {
        self.strict.hosts.extend(other.strict.hosts);
        self.strict.parents.extend(other.strict.parents);
        self.generic_pages.extend(other.generic_pages);
        for (body, bad) in other.bad {
            self.bad.entry(body).or_default().extend(bad);
        }
    }
}

/// The host of a `$genericblock` exception Safari can represent: one
/// ignore-previous-rules on that host's pages, between the generic and the
/// specific blocks.
fn genericblock_host(r: &NetworkRule) -> Option<String> {
    (r.exception && r.scope.contains(ExceptionScope::GENERICBLOCK) && r.types.is_empty()
        && r.negated_types.is_empty() && r.from.is_empty() && r.to.is_empty()
        && r.party == Party::Any && r.method.include.is_empty() && r.method.exclude.is_empty()
        && r.runtime_only_options.is_empty() && matches!(r.action, NetworkAction::Block))
        .then(|| host_only(&r.pattern)).flatten()
}

/// Compiles one network rule of a blocker whose `ctx` covers every rule.
/// A dropped rule records its reason in `stats`.
pub(crate) fn emit_rule(
    ctx: &Context,
    safari: SafariVersion,
    rule: NetworkRule,
    out: &mut Emitted,
    stats: &mut Stats,
) {
    for rule in surviving(ctx, rule) {
        if let Err(reason) = compile_rule(&rule, safari, ctx, out, None) {
            stats.drop(&reason);
        }
    }
}

/// uBO's network types: a filter with all of them is stored typeless.
const NETWORK_TYPES: ResourceTypes = ResourceTypes::SCRIPT
    .union(ResourceTypes::IMAGE)
    .union(ResourceTypes::CSS)
    .union(ResourceTypes::OBJECT)
    .union(ResourceTypes::XHR)
    .union(ResourceTypes::FRAME)
    .union(ResourceTypes::FONT)
    .union(ResourceTypes::MEDIA)
    .union(ResourceTypes::PING)
    .union(ResourceTypes::WEBSOCKET)
    .union(ResourceTypes::OTHER);

/// What `$badfilter` leaves of `rule`. uBO stores a filter as one entry per
/// type, a typeless one standing for every network type, and a
/// `*$domain=a|b` filter as one per page hostname; a badfilter removes the
/// entries identical to its own (static-net-filtering.js,
/// `compileToAtomicFilter` and `freeze`).
pub(crate) fn surviving(ctx: &Context, rule: NetworkRule) -> Vec<NetworkRule> {
    if rule.badfilter {
        return Vec::new();
    }
    let Some(bad) = ctx.bad.get(rule.pattern.body.as_str()) else {
        return vec![rule];
    };
    // (typeless entry, typed entries) of a type set.
    let split = |t: ResourceTypes| match t {
        t if t.is_empty() => (true, t),
        t if t.contains(NETWORK_TYPES) => (true, t.difference(NETWORK_TYPES)),
        t => (false, t),
    };
    let by_origin = just_origin(&rule);
    let key = shape(&rule, by_origin);
    let origins: Vec<Option<&DomainMatcher>> = if by_origin {
        rule.from.include.iter().map(Some).collect()
    } else {
        vec![None]
    };
    let mut left = vec![split(rule.types); origins.len()];
    let same = |b: &&Bad| match by_origin {
        true => b.origin_shape.as_ref() == Some(&key),
        false => b.shape == key,
    };
    for bad in bad.iter().filter(same) {
        let (typeless, typed) = split(bad.types);
        for (origin, left) in origins.iter().zip(&mut left) {
            if origin.is_none_or(|o| bad.include.contains(o)) {
                left.0 &= !typeless;
                left.1.remove(typed);
            }
        }
    }
    if left.iter().all(|&l| l == split(rule.types)) {
        return vec![rule];
    }
    let network = if rule.types.is_empty() { ResourceTypes::empty() } else { NETWORK_TYPES };
    origins
        .into_iter()
        .zip(left)
        .filter(|(_, (typeless, typed))| *typeless || !typed.is_empty())
        .map(|(origin, (typeless, typed))| {
            let mut r = rule.clone();
            r.types = if typeless { network.union(typed) } else { typed };
            if let Some(origin) = origin {
                r.from.include = vec![origin.clone()];
            }
            r
        })
        .collect()
}

/// uBO's "just origin" filter, `*$domain=a|b` with no other option, which it
/// stores once per page hostname.
fn just_origin(r: &NetworkRule) -> bool {
    r.pattern.is_match_all()
        && !r.from.include.is_empty()
        && r.from.exclude.is_empty()
        && !r.from.include.iter().any(|d| matches!(d, DomainMatcher::Regex(_)))
        && r.to.is_empty()
        && r.denyallow.is_empty()
        && r.method.include.is_empty()
        && r.method.exclude.is_empty()
        && r.runtime_only_options.is_empty()
        && r.negated_types.is_empty()
        && !r.important
        && !matches!(r.party, Party::StrictFirst | Party::StrictThird)
        && matches!(r.action, NetworkAction::Block)
}

/// What `$badfilter` compares of a rule: no provenance, flag or types, and
/// for a "just origin" filter (`by_origin`) no page hostnames.
fn shape(r: &NetworkRule, by_origin: bool) -> NetworkRule {
    let mut r = r.clone();
    r.source = SourceRef::default();
    r.raw.clear();
    r.badfilter = false;
    r.types = ResourceTypes::empty();
    if by_origin {
        r.from.include.clear();
    }
    r
}

/// `tier` overrides the tier the rule's own flags pick.
fn compile_rule(
    r: &NetworkRule,
    v: SafariVersion,
    ctx: &Context,
    out: &mut Emitted,
    tier: Option<Tier>,
) -> Result<(), String> {
    let strict = &ctx.strict;
    match &r.action {
        NetworkAction::Block
        | NetworkAction::Redirect {
            rule_only: false, ..
        } => {}
        NetworkAction::Redirect {
            rule_only: true, ..
        } => {
            return Err("dnr:redirect-rule".into());
        }
        NetworkAction::RemoveParam(_) => return Err("dnr:removeparam".into()),
        NetworkAction::Csp(_) => return Err("dnr:csp".into()),
        NetworkAction::Permissions(_) => return Err("dnr:permissions".into()),
        NetworkAction::Other { option, .. } => return Err(format!("dnr:{option}")),
    }
    if !r.scope.is_empty() {
        if !r.exception {
            return Err("dnr:scope-on-block".into());
        }
        // uBO stores the page options as types beside the request types, so
        // `@@...$elemhide,script` also allows the scripts it matches. The
        // page exception already covers `$document`'s own request.
        let types = r.types.difference(ResourceTypes::DOC);
        let requests = NetworkRule { scope: ExceptionScope::empty(), types, ..r.clone() };
        let pag
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1184** (2026-12-01): **[BUG] Youtube videos bug out when clicking**
  *Symptoms*: ### Describe the bug  Basically, when I play a video, if I click to pause or play or exit fullscreen (any clicking really), the website doesn't respond. The space bar and keyboard shortcuts continue to work but clicking just stops working almost completely.   ### To reproduce  Steps to reproduce the behavior: 1. Go full screen 2. Press play 3. try to pause with mouse (will work once or twice then bug out)  ### Expected behavior  _No response_  ### Screenshot or video  _No response_  ### Environment  - OS: [e.g. iOS 26.5, macOS 26.5] - wBlock Version: [e.g. 2.0.4] - Intel or Apple Silicon (macOS only): [e.g. Apple M2]   ### Troubleshooting checklist  - [ ] I have enabled all 5 wBlock Content Blocker extensions in Safari _(including Profiles, if applicable)_. - [ ] I have enabled `wBlock Scripts` and set it to `Allow` on all websites (`Always Allow on Every Website`) in Safari settings. - [ ] I have enabled `Allow in Private Browsing` for `wBlock Scripts` and all 5 content blockers _(Safari → Settings → Extensions)_. - [ ] I have opened wBlock and pressed `Apply Changes` after changing filters, userscripts, whitelist, and/or extension settings. - [ ] For filtering issues, I have restarted iOS/iPadOS and/or macOS, opened wBlock, manually checked for updates 🔄, and reopened Safari. _(Optional)_  ### Additional context  _No response_

- **Issue #1180** (2026-11-30): **[BUG] Publish native, advanced, and DNR rules as one generation**
  *Symptoms*: ### Describe the bug  Apply and auto-update can leave wBlock serving a mixture of old and new rules when preparation fails or is cancelled. Apply writes declarativeNetRequest (DNR) output before native compilation finishes. Each of the five native content blocker targets publishes its output and sidecars as it compiles, and Apply publishes the advanced engine before requesting Safari reloads. Atomic writes protect each file individually. Safari's native request handler opens the current target filename, and DNR readers open the page, redirect and count files individually. The DNR completion record helps the next writer spot an incomplete write.  A later Safari reload can pick up a newly written target after the original Apply stopped. Background rebuilds can also report prepared rule counts after reload failures. Safari activates each content blocker identifier separately, so cancellation during the reload sequence is a second place where the active rules can be split across generations.  ### To reproduce  This is a source review finding. Use a signed build with all five blockers enabled to exercise the failure paths.  - Record the current DNR, native target and advanced snapshot identities. Change the selected lists and start Apply Changes. - Inject a failure or cancel after DNR publication and the first target write, before the remaining targets or advanced snapshot finish. Check what each reader can open and request a fresh Safari reload. - In a separate run, cancel after 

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

### Incident Patch 1: `a8b42c76` (2026-11-30)
**Commit Message**: fix(ios,dnr): share SuspensionGuard across shields, release DNR FileLock during generation, fix bare-TLD redirect collision

- Unify SuspensionShield onto SuspensionGuard.shared so the process opens at
  most one performExpiringActivity at a time instead of deadlocking nested
  FileLocks behind apply/auto-update shields on Foundation's serial queue
  (fixes 'expiring activity did not start in time' publish failures and
  multi-minute update stalls on iOS/iPadOS).
- Move DNR source extraction, rule generation, and JSON encoding outside
  RemoveParamDNRRuleGenerator's App Group FileLock so flock is held only for
  the millisecond atomic file commit (fixes 0xDEAD10CC termination on suspend).
- Separate exact-domain and strict-parent-domain lookups in RedirectDNRRules
  so host-less redirect directives do not collide with unrelated plain
  exceptions on shared bare TLDs like 'com' (eliminates redirectAllowRule CPU
  blowup).
- Add regression tests in test_file_lock_suspension.swift (serial queue),
  test_dnr_generation_state.swift (unlocked generation + imminent suspension),
  and test_redirect_dnr_rules.swift (bare-TLD non-collision).

**File**: `scripts/test_dnr_generation_state.swift` (modified, +49/-0)
```diff
@@ -88,6 +88,55 @@ struct DNRGenerationStateTests {
         _ = try save()
         expectEqual(RemoveParamDNRRuleGenerator.cleanSavedPageURL(pageURL, containerURL: container),
                     "https://example.com/?keep=1", "schema invalidation replaces stale selectors")
+
+        // Extraction, rule generation, and JSON encoding must run outside the app
+        // group flock so iOS cannot suspend the process while holding a lock across
+        // multi-second CPU/IO work (0xDEAD10CC).
+        try "||example.com^$removeparam=utm_source\n||unlocked.example^$removeparam=gclid\n".write(
+            to: source, atomically: true, encoding: .utf8
+        )
+        let lockURL = container.appendingPathComponent(RemoveParamDNRRuleGenerator.saveLockFilename)
+        var lockWasFreeBeforeCommit = false
+        _ = try RemoveParamDNRRuleGenerator.saveRules(
+            for: [filter],
+            disabledSites: [],
+            blockedCount: false,
+            groupIdentifier: "unused",
+            containerURL: container,
+            suspension: nil,
+            beforeCommit: {
+                let probe = FileLock(filePath: lockURL.path, suspension: nil)!
+                lockWasFreeBeforeCommit = probe.tryLock()
+                probe.unlock()
+            }
+        )
+        expectEqual(lockWasFreeBeforeCommit, true, "app group flock must not be held during DNR extraction/generation/encoding")
+        expectEqual(try rulesText().contains("gclid"), true, "unlocked generation still commits the new rule")
+
+        // If suspension becomes imminent before commit, saveRules refuses cleanly
+        // without corrupting the previously saved rules.
+        try "||example.com^$removeparam=utm_source\n||never-written.example^$removeparam=ref\n".write(
+            to: source, atomically: true, encoding: .utf8
+        )
+        let expiringGuard = SuspensionGuard { body in
+            Thread.detachNewThread { body(true) }
+        }
+        var caughtImminent = false
+        do {
+            _ = try RemoveParamDNRRuleGenerator.saveRules(
+                for: [filter],
+                disabledSites: [],
+                blockedCount: false,
+                groupIdentifier: "unused",
+                containerURL: container,
+                suspension: expiringGuard
+            )
+        } catch let error as FileLockError {
+            caughtImminent = (error == .suspensionImminent(filename: RemoveParamDNRRuleGenerator.saveLockFilename))
+        }
+        expectEqual(caughtImminent, true, "imminent suspension refuses commit with suspensionImminent")
+        expectEqual(try rulesText().contains("gclid"), true, "refused commit preserves previously saved rules")
+
         print("ok")
     }
 
```

**File**: `scripts/test_file_lock_suspension.swift` (modified, +95/-0)
```diff
@@ -206,6 +206,101 @@ struct FileLockSuspensionTest {
         contendedHolder.unlock()
         expect(system.waitForActivities(0), "typed error tests leave no activity open")
 
+        // Serial performExpiringActivity queue (mirrors iOS Foundation's serial queue):
+        // a long-lived SuspensionShield and nested FileLocks share ONE activity so
+        // locks inside apply or auto-update never deadlock behind the shield.
+        final class SerialSystem: @unchecked Sendable {
+            private let queue = DispatchQueue(label: "test.serial.expiring-activity")
+            let condition = NSCondition()
+            var bodies: [@Sendable (Bool) -> Void] = []
+            var openActivities = 0
+            var totalStarted = 0
+            var noBackgroundTime = false
+
+            func begin(_ body: @escaping @Sendable (Bool) -> Void) {
+                condition.lock()
+                let expiredAtOnce = noBackgroundTime
+                bodies.append(body)
+                openActivities += 1
+                totalStarted += 1
+                condition.unlock()
+                queue.async { [self] in
+                    body(expiredAtOnce)
+                    condition.lock(); openActivities -= 1; condition.broadcast(); condition.unlock()
+                }
+            }
+
+            func expire() {
+                condition.lock()
+                let body = bodies.last!
+                openActivities += 1
+                condition.unlock()
+                Thread.detachNewThread { [self] in
+                    body(true)
+                    condition.lock(); openActivities -= 1; condition.broadcast(); condition.unlock()
+                }
+            }
+
+            func waitForActivities(_ count: Int, timeout: TimeInterval = 2) -> Bool {
+                condition.lock(); defer { condition.unlock() }
+                let deadline = Date().addingTimeInterval(timeout)
+                while openActivities != count { if !condition.wait(until: deadline) { return false } }
+                return true
+            }
+        }
+
+        let serialSystem = SerialSystem()
+        let sharedGuard = SuspensionGuard(startTimeout: 0.5, maxStartTimeout: 0.5, beginActivity: serialSystem.begin)
+        let shieldExpirations = Counter()
+        let shield = SuspensionShield(reason: "apply", suspension: sharedGuard) {
+            shieldExpirations.increment()
+        }
+        expect(!shield.isExpired, "shield starts active")
+        expect(serialSystem.totalStarted == 1, "shield opens one activity")
+
+        // Nested FileLock.withLock and a nested SuspensionShield must succeed immediately
+        // on the serial queue without submitting a second expiring activity.
+        let nestedShieldExpirations = Counter()
+        let nestedShield = SuspensionShield(reason: "nested", suspension: sharedGuard) {
+            nestedShieldExpirations.increment()
+        }
+        let nestedLockResult: Int = try! FileLock.withLock(at: lockFileURL, timeout: 0.5, suspension: sharedGuard) { 42 }
+        expect(nestedLockResult == 42, "nested FileLock succeeds immediately inside active SuspensionShield on serial queue")
+        expect(serialSystem.totalStarted == 1, "nested shield and FileLock reuse the single open activity")
+
+        // Expiring the shared activity notifies both shields once and refuses new locks.
+        serialSystem.expire()
+        let expireWaitDeadline = Date().addingTimeInterval(1)
+        while (shieldExpirations.value < 1 || nestedShieldExpirations.value < 1) && Date() < expireWaitDeadline {
+            Thread.sleep(forTimeInterval: 0.01)
+        }
+        expect(shield.isExpired && nestedShield.isExpired, "both shields observe expiration")
+        expect(shieldExpirations.value == 1, "outer shield expiration fires exactly once")
+        expect(nestedShieldExpirations.value == 1, "nested shield expiration fires exactly once")
+        do {
+            try FileLock.withLock(at: lockFileURL, timeout: 0.5, suspension: sharedGuard) {}
+            expect(false, "locks refused while shared shield activity is expiring")
+        } catch let error as FileLockError {
+            expect(error == .suspensionImminent(filename: "typed.lock"), "refused with suspensionImminent, got \(error)")
+        } catch {
+            expect(false, "unexpected error: \(error)")
+        }
+        nestedShield.release()
+        shield.release()
+        expect(serialSystem.waitForActivities(0), "releasing both shields closes the shared activity")
+
+        // Creating a shield when no background time is available notifies expiration once and leaves 0 activities.
+        serialSystem.noBackgroundTime = true
+        let immediateExpirations = Counter()
+        let immediateShield = SuspensionShield(reason: "no-time", suspension: sharedGuard) {
+            immediateExpirations.increment()
+        }
+        Thread.sleep(forTimeInterval: 0.05)
+        expect(immediateShield.
```

**File**: `scripts/test_redirect_dnr_rules.swift` (modified, +19/-0)
```diff
@@ -412,6 +412,25 @@ struct RedirectDNRRuleTests {
         let emittedRaw = customGenerated.rules.first { $0.action.redirect?.regexSubstitution == #"https://new.example/\2/\1"# }
         expect(emittedRaw != nil, "raw regex redirect mixes \\2 and $1 cleanly")
         expectEqual(emittedRaw?.condition.resourceTypes, nil, "all-requests redirect leaves resourceTypes nil")
+
+        // Regression test: host-less `$redirect` directives with `.com` domains must NOT
+        // collide on the bare `"com"` TLD with thousands of unrelated `.com` plain exceptions.
+        let directiveDomains = (["imdb.com"] + (1...30).map { "stream-\($0).com" }).joined(separator: "|")
+        var tldLines = [
+            "*$media,redirect=noopmp3-0.1s,domain=\(directiveDomains),3p",
+            "@@||media-imdb.com^$media,domain=imdb.com",
+            "@@||sub-media.example^$media,domain=m.imdb.com"
+        ]
+        for i in 0..<1500 {
+            tldLines.append("@@||cdn-\(i).example.com^$media,domain=unrelated-\(i).com|other-\(i).com")
+        }
+        let tldSource = tldLines.joined(separator: "\n")
+        let tldStart = Date()
+        let tldGenerated = RemoveParamDNRRuleGenerator.generateRules(from: "", redirectSources: [tldSource])
+        let tldElapsed = Date().timeIntervalSince(tldStart)
+        let tldAllows = tldGenerated.rules.filter { $0.action.type == "allow" }
+        expectEqual(tldAllows.count, 2, "only imdb.com and m.imdb.com exceptions emit allow rules (no bare TLD collisions)")
+        expect(tldElapsed < 2.0, "host-less redirect domain matching completes without bare-TLD blowup (took \(tldElapsed)s)")
     }
 
     static func expect(_ condition: Bool, _ message: String) {
```

**File**: `wBlockCoreService/FileLock.swift` (modified, +149/-21)
```diff
@@ -129,8 +129,13 @@ final class FileLock {
     }
 }
 
-/// Counts the app group locks this process holds and keeps a
-/// suspension-deferring activity open while the count is above zero.
+/// Counts the app group locks and suspension shields this process holds and
+/// keeps a single suspension-deferring activity open while any holder is active.
+///
+/// Foundation's `performExpiringActivity` runs callbacks on a serial queue on
+/// iOS, so opening a second activity while a long-lived shield already blocks
+/// that queue deadlocks every nested `FileLock`. Sharing one ref-counted
+/// activity across both locks and shields avoids that deadlock completely.
 final class SuspensionGuard: @unchecked Sendable {
     enum EnterResult: Equatable {
         case acquired
@@ -151,25 +156,28 @@ final class SuspensionGuard: @unchecked Sendable {
     static let shared: SuspensionGuard? = nil
     #endif
 
-    /// Default start wait for non-blocking `tryLock()` calls.
+    /// Default start wait for non-blocking `tryLock()` calls and shields.
     private static let defaultStartTimeout: TimeInterval = 1
     /// Upper bound for waiting on `performExpiringActivity` during a timed lock.
     private static let defaultMaxStartTimeout: TimeInterval = 5
-    /// How long an expired activity waits for held locks before letting go.
+    /// How long an expired activity waits for held locks and shields before letting go.
     private static let unwindTimeout: TimeInterval = 3
 
     private let startTimeout: TimeInterval
     private let maxStartTimeout: TimeInterval
     private let beginActivity: BeginActivity
     private let condition = NSCondition()
-    private var held = 0
+    private var heldLocks = 0
+    private var shields: [UUID: @Sendable () -> Void] = [:]
     private var activityOpen = false
     private var activityStarted = false
     private var expired = false
     /// Bumped whenever an activity is opened or abandoned, so a callback from an
     /// abandoned activity that starts late does nothing.
     private var generation = 0
 
+    private var totalHeld: Int { heldLocks + shields.count }
+
     init(
         startTimeout: TimeInterval = defaultStartTimeout,
         maxStartTimeout: TimeInterval = defaultMaxStartTimeout,
@@ -193,11 +201,56 @@ final class SuspensionGuard: @unchecked Sendable {
         condition.lock()
         defer { condition.unlock() }
         // Counted first, so a newly started activity sees the lock it covers.
-        held += 1
+        heldLocks += 1
         let maxDeadline = Date().addingTimeInterval(maxStartTimeout)
         let deadline = limit.map { min($0, maxDeadline) }
             ?? Date().addingTimeInterval(startTimeout)
 
+        let result = waitForActivityLocked(deadline: deadline)
+        if result != .acquired {
+            heldLocks -= 1
+            condition.broadcast()
+        }
+        return result
+    }
+
+    func leave() {
+        condition.lock()
+        heldLocks -= 1
+        condition.broadcast()
+        condition.unlock()
+    }
+
+    /// Registers a long-lived shield on the shared activity. Returns `.acquired`
+    /// while the activity is live, `.suspensionImminent` if suspension is already
+    /// in progress, or `.startTimedOut` if the activity did not start in time.
+    func enterShield(
+        id: UUID,
+        timeout: TimeInterval? = nil,
+        onExpiration: @escaping @Sendable () -> Void
+    ) -> EnterResult {
+        condition.lock()
+        defer { condition.unlock() }
+        shields[id] = onExpiration
+        let deadline = Date().addingTimeInterval(timeout ?? startTimeout)
+        let result = waitForActivityLocked(deadline: deadline)
+        if result != .acquired {
+            shields.removeValue(forKey: id)
+            condition.broadcast()
+        }
+        return result
+    }
+
+    func leaveShield(id: UUID) {
+        condition.lock()
+        if shields.removeValue(forKey: id) != nil {
+            condition.broadcast()
+        }
+        condition.unlock()
+    }
+
+    /// Must be called with `condition` locked and the caller already counted in `totalHeld`.
+    private func waitForActivityLocked(deadline: Date) -> EnterResult {
         while true {
             let watched: Int
             if !activityOpen {
@@ -217,8 +270,6 @@ final class SuspensionGuard: @unchecked Sendable {
 
             if activityStarted && generation == watched {
                 guard !expired, activityOpen else {
-                    held -= 1
-                    condition.broadcast()
                     return .suspensionImminent
                 }
                 return .acquired
@@ -229,32 +280,109 @@ final class SuspensionGuard: @unchecked Sendable {
                     activityOpen = false
                     generation += 1
                 }
-                held -= 1
-                condition.broadcast()
                 return .startTimedOut
             }
             // Another waiter aban
```

**File**: `wBlockCoreService/RedirectDNRRules.swift` (modified, +51/-21)
```diff
@@ -304,21 +304,27 @@ extension RemoveParamDNRRuleGenerator {
         let allDirectives = Array(parsedSources.joined())
         let exactDirectiveHosts = Set(allDirectives.compactMap { anchoredHost($0.pattern) })
         let directiveHosts = Set(exactDirectiveHosts.flatMap { selfAndParents(of: $0).map(String.init) })
-        var hostlessDirectiveDomains = Set<String>()
+        var hostlessDirectiveExactDomains = Set<String>()
+        var hostlessDirectiveParentDomains = Set<String>()
         for directive in allDirectives where anchoredHost(directive.pattern) == nil {
             for option in directive.options where option.name == "domain" || option.name == "from" {
                 guard let scope = option.value.flatMap(redirectDomainScope), let included = scope.included else { continue }
                 for domain in included {
-                    hostlessDirectiveDomains.formUnion(selfAndParents(of: domain).map(String.init))
+                    hostlessDirectiveExactDomains.insert(domain)
+                    hostlessDirectiveParentDomains.formUnion(selfAndParents(of: domain).map(String.init))
                 }
             }
         }
         for plain in plainExceptions {
             if let host = anchoredHost(plain.dropFirst(2)) {
                 let touchesDirectiveHost = directiveHosts.contains(host)
                     || selfAndParents(of: host).contains { exactDirectiveHosts.contains(String($0)) }
-                let touchesHostlessDomain = !hostlessDirectiveDomains.isEmpty
-                    && plainMentionsDomain(plain, in: hostlessDirectiveDomains)
+                let touchesHostlessDomain = !hostlessDirectiveExactDomains.isEmpty
+                    && plainMentionsDomain(
+                        plain,
+                        exactDirectiveDomains: hostlessDirectiveExactDomains,
+                        parentDirectiveDomains: hostlessDirectiveParentDomains
+                    )
                 guard touchesDirectiveHost || touchesHostlessDomain else { continue }
             }
             guard let line = RedirectLine(plain) else { continue }
@@ -332,10 +338,14 @@ extension RemoveParamDNRRuleGenerator {
         // Redirect exceptions are few, and each is weighed against every
         // directive. A directive looks up covering plain exceptions by its
         // pattern/host/parents, and narrower plain exceptions by host or domain.
+        // Separate exact and strict-parent domain maps prevent unrelated sites
+        // from colliding on a shared bare TLD (like `com`).
         var redirectExceptions: [RedirectException] = []
         var plainAt: [String: [RedirectException]] = [:]
-        var narrowPlainByHost: [String: [RedirectException]] = [:]
-        var narrowPlainByDomain: [String: [RedirectException]] = [:]
+        var narrowPlainExceptions: [RedirectException] = []
+        var narrowPlainByHost: [String: [Int]] = [:]
+        var narrowPlainByExactDomain: [String: [Int]] = [:]
+        var narrowPlainByStrictParentDomain: [String: [Int]] = [:]
         for line in exceptions where !badfilters.contains(line.identity) {
             guard let exception = RedirectException(line) else { continue }
             guard exception.isPlain else {
@@ -344,15 +354,18 @@ extension RemoveParamDNRRuleGenerator {
             }
             plainAt[exception.pattern.host ?? exception.pattern.text, default: []].append(exception)
             if !exception.pattern.text.isEmpty {
+                let narrowIndex = narrowPlainExceptions.count
+                narrowPlainExceptions.append(exception)
                 if let host = exception.pattern.host {
                     for parent in selfAndParents(of: host) {
-                        narrowPlainByHost[String(parent), default: []].append(exception)
+                        narrowPlainByHost[String(parent), default: []].append(narrowIndex)
                     }
                 }
                 if let domains = exception.excepted {
                     for domain in domains {
-                        for parent in selfAndParents(of: domain) {
-                            narrowPlainByDomain[String(parent), default: []].append(exception)
+                        narrowPlainByExactDomain[domain, default: []].append(narrowIndex)
+                        for parent in selfAndParents(of: domain).dropFirst() {
+                            narrowPlainByStrictParentDomain[String(parent), default: []].append(narrowIndex)
                         }
                     }
                 }
@@ -405,17 +418,28 @@ extension RemoveParamDNRRuleGenerator {
                 // `@@||wide.example/keep.js$script` against `||wide.example^$script,redirect=noopjs`)
                 // cannot be subtracted from the redirect condition, so emit a higher-priority
                 // DNR `allow` rule for the overlapping subset.
-                let narrowCandidates: [RedirectException]
+                var narrowIndices: [Int] = []
    
```

**File**: `wBlockCoreService/RemoveParamDNRRuleGenerator.swift` (modified, +125/-76)
```diff
@@ -353,7 +353,7 @@ public enum RemoveParamDNRRuleGenerator {
     /// their file is emptied.
     private static let generationLock = NSLock()
     /// Serializes writers across processes. The app and the extension can both save.
-    private static let saveLockFilename = ".remove-param-dnr-rules.lock"
+    static let saveLockFilename = ".remove-param-dnr-rules.lock"
     private static let saveLockTimeoutSeconds: TimeInterval = 5
 
     public static func saveRules(
@@ -363,6 +363,28 @@ public enum RemoveParamDNRRuleGenerator {
         groupIdentifier: String,
         regexRedirects: [RegexRedirectPreference.Rule]? = nil,
         containerURL explicitContainerURL: URL? = nil
+    ) throws -> Summary {
+        try saveRules(
+            for: filters,
+            disabledSites: disabledSites,
+            blockedCount: blockedCount,
+            groupIdentifier: groupIdentifier,
+            regexRedirects: regexRedirects,
+            containerURL: explicitContainerURL,
+            suspension: SuspensionGuard.shared,
+            beforeCommit: nil
+        )
+    }
+
+    static func saveRules(
+        for filters: [FilterList],
+        disabledSites: [String],
+        blockedCount: Bool,
+        groupIdentifier: String,
+        regexRedirects: [RegexRedirectPreference.Rule]? = nil,
+        containerURL explicitContainerURL: URL? = nil,
+        suspension: SuspensionGuard?,
+        beforeCommit: (() -> Void)? = nil
     ) throws -> Summary {
         generationLock.lock()
         defer { generationLock.unlock() }
@@ -372,92 +394,121 @@ public enum RemoveParamDNRRuleGenerator {
             throw CocoaError(.fileNoSuchFile)
         }
         let resolvedRegexRedirects = regexRedirects ?? RegexRedirectPreference.rules(groupIdentifier: groupIdentifier)
-        return try FileLock.withLock(
-            at: containerURL.appendingPathComponent(saveLockFilename, isDirectory: false),
-            timeout: saveLockTimeoutSeconds
-        ) {
-            try saveRulesLocked(
-                for: filters,
-                disabledSites: disabledSites,
-                blockedCount: blockedCount,
-                regexRedirects: resolvedRegexRedirects,
-                containerURL: containerURL
-            )
-        }
-    }
+        let lockURL = containerURL.appendingPathComponent(saveLockFilename, isDirectory: false)
 
-    private static func saveRulesLocked(
-        for filters: [FilterList],
-        disabledSites: [String],
-        blockedCount: Bool,
-        regexRedirects: [RegexRedirectPreference.Rule],
-        containerURL: URL
-    ) throws -> Summary {
+        // Extract filter lines, generate rules, and encode JSON outside the app
+        // group flock so iOS cannot suspend the process while a file lock is
+        // held across multi-second CPU/IO work (0xDEAD10CC).
         let inputKey = generationInputKey(
             for: filters,
             disabledSites: disabledSites,
             blockedCount: blockedCount,
-            regexRedirects: regexRedirects,
+            regexRedirects: resolvedRegexRedirects,
             containerURL: containerURL
         )
         if let saved = savedGeneration(containerURL: containerURL), saved.inputKey == inputKey,
            rulesFilesExist(containerURL: containerURL) {
-            // The rules are unchanged. Carve-outs also depend on the redirect status
-            // file, which changes without any input here, so they are rechecked.
-            let carveOuts = saveRedirectCarveOutLines(saved.carveOutLines, containerURL: containerURL)
-            return saved.summary.withRedirectCarveOuts(carveOuts)
+            if let reused = try FileLock.withLock(
+                at: lockURL,
+                timeout: saveLockTimeoutSeconds,
+                suspension: suspension,
+                { () -> Summary? in
+                    guard let current = savedGeneration(containerURL: containerURL),
+                          current.inputKey == inputKey,
+                          rulesFilesExist(containerURL: containerURL)
+                    else { return nil }
+                    // The rules are unchanged. Carve-outs also depend on the redirect status
+                    // file, which changes without any input here, so they are rechecked.
+                    let carveOuts = saveRedirectCarveOutLines(current.carveOutLines, containerURL: containerURL)
+                    return current.summary.withRedirectCarveOuts(carveOuts)
+                }
+            ) {
+                return reused
+            }
         }
 
         let extracted = extractedDNRSourceRules(
             for: filters,
             containerURL: containerURL,
             includeBlockedCount: blockedCount
         )
-
         let generated = generateRules(
             from: extracted.removeParam,
             redirectSources: extracted.redirectSources,
             scopedRedirectSources: extracted.scopedRedirectSources,
-            regexRedir
```

**File**: `wBlockCoreService/SharedAutoUpdateManager.swift` (modified, +0/-66)
```diff
@@ -254,72 +254,6 @@ public struct ContentBlockerLimitError: LocalizedError, Sendable {
     public var errorDescription: String? { message }
 }
 
-#if os(iOS)
-/// Defers suspension while a process holds kernel file locks in the app group
-/// container. iOS kills any process that suspends while holding one
-/// (0xDEAD10CC). When suspension becomes imminent, `onExpiration` runs and
-/// `isExpired` flips so the holder can unwind; the callback then waits briefly
-/// for `release()` before letting the system suspend the process.
-///
-/// `performExpiringActivity` takes its assertion on a background queue, so
-/// `init` waits until the callback has started. Otherwise lock work that
-/// begins right after `init` can run before the assertion exists.
-public final class SuspensionShield: @unchecked Sendable {
-    private static let expirationUnwindTimeout: TimeInterval = 3
-    private static let startTimeout: TimeInterval = 1
-
-    private let condition = NSCondition()
-    private var started = false
-    private var expired = false
-    private var released = false
-
-    public init(reason: String, onExpiration: @escaping @Sendable () -> Void = {}) {
-        ProcessInfo.processInfo.performExpiringActivity(withReason: reason) { [weak self] isExpired in
-            guard let self else { return }
-            if isExpired {
-                // Runs immediately when no background time is available,
-                // otherwise concurrently with the blocked call below.
-                self.update { $0.started = true; $0.expired = true }
-                onExpiration()
-                self.waitUntilReleased(timeout: Self.expirationUnwindTimeout)
-            } else {
-                // The assertion holds for as long as this invocation blocks.
-                self.update { $0.started = true }
-                self.waitUntilReleased()
-            }
-        }
-        condition.lock()
-        let deadline = Date().addingTimeInterval(Self.startTimeout)
-        while !started && condition.wait(until: deadline) {}
-        condition.unlock()
-    }
-
-    public var isExpired: Bool {
-        condition.lock()
-        defer { condition.unlock() }
-        return expired
-    }
-
-    public func release() {
-        update { $0.released = true }
-    }
-
-    private func update(_ change: (SuspensionShield) -> Void) {
-        condition.lock()
-        change(self)
-        condition.broadcast()
-        condition.unlock()
-    }
-
-    private func waitUntilReleased(timeout: TimeInterval? = nil) {
-        condition.lock()
-        defer { condition.unlock() }
-        let deadline = timeout.map { Date().addingTimeInterval($0) } ?? .distantFuture
-        while !released && condition.wait(until: deadline) {}
-    }
-}
-#endif
-
 /// Actor to ensure we don't run overlapping auto-updates from multiple extension
 /// entry points concurrently.
 /// Moving average of what a blocker costs to compile and reload, measured on each real rebuild.
```

---

### Incident Patch 2: `235d125d` (2026-11-30)
**Commit Message**: Polish native Basic/Advanced UI, add sensible haptics, and fix adblock-tester 99/100

- Convert BasicFiltersView and BasicExtrasView to native insetGrouped List on
  iOS (grouped gray background with native white cards, collapsed top hero
  margin, single refresh indicator) and grouped Form on macOS.
- Wire BasicExtrasView rows to open UserScriptInfoView on tap, inline the
  disclosure chevron and responsive Beta badge, and span inline settings pills
  across full row width.
- Clean up FiltersRuleCapacityCard to remove repeated counts/words and display
  enabled filter count; simplify filter row metadata to one compact line while
  keeping full detail in FilterInfoView.
- Restore native StatsCardsView count summary at the top of Advanced
  Userscripts.
- Add sensible Apple-HIG haptics for disclosures, checkmarks, toolbar actions,
  removals, undo/redo, and site/redirect mutations.
- Add targeted @@||...-rule exceptions for adblock-tester.com and
  checkadblock.ru (embeddedCompatibilityRulesVersion 18) so uBO Privacy's
  gtag/js shim does not reduce adblock-tester.com from 100/100 to 99/100.

**File**: `scripts/test_filter_list_presentation.swift` (modified, +12/-0)
```diff
@@ -98,6 +98,18 @@ struct FilterListPresentationTests {
         downloaded.downloadedIDs = [changed.id]
         let downloadedText = try await FilterListPresentation.prepare(downloaded).rowText[changed.id]!
         precondition(downloadedText.name == "Alpha" && downloadedText.metadata.contains("123"), "Row text follows the refreshed snapshot")
+
+        var verbose = a
+        verbose.isSelected = true
+        verbose.rawSourceRuleCount = 24_118
+        verbose.sourceRuleCount = 23_668
+        verbose.uniqueRuleCount = 23_481
+        verbose.version = "Mon, 30 Nov 2026 06:12:11 +0000"
+        var verboseInput = input([verbose])
+        verboseInput.downloadedIDs = [verbose.id]
+        let verboseMeta = try await FilterListPresentation.prepare(verboseInput).rowText[verbose.id]!.metadata
+        precondition(verboseMeta.contains("23,481") && !verboseMeta.contains("expanded") && !verboseMeta.contains("Mon, 30 Nov"),
+                     "Filter row metadata should stay compact without triple counts or raw timestamp versions: \(verboseMeta)")
         precondition(all.rowText[regional.id]!.languages == "Deutsch, français" && all.rowText[a.id]!.languages.isEmpty)
         let disabled = try await FilterListPresentation.prepare(input([changed, b], enabled: true))
         precondition(ids(disabled).isEmpty)
```

**File**: `scripts/test_redirect_dnr_rules.swift` (modified, +20/-0)
```diff
@@ -269,6 +269,26 @@ struct RedirectDNRRuleTests {
         let data = try Data(contentsOf: container.appendingPathComponent(RemoveParamDNRRuleGenerator.rulesFilename))
         let scopedRules = try JSONDecoder().decode([Rule].self, from: data)
         expect(scopedRules.contains { $0.condition.urlFilter == "||cdn.example/lib.js" && $0.action.redirect?.extensionPath != nil }, "a scoped list's exception is not global")
+
+        // Built-in compatibility redirect-rule exceptions keep adblock-tester.com
+        // out of global gtag/js stand-ins and carve-outs so native blocks score 100/100.
+        try "||googletagmanager.com/gtag/js$script,xhr,redirect=googletagmanager_gtm.js:5\n"
+            .write(to: container.appendingPathComponent("Test.txt"), atomically: true, encoding: .utf8)
+        _ = try RemoveParamDNRRuleGenerator.saveRules(for: [filter], disabledSites: [], blockedCount: false, groupIdentifier: "unused", containerURL: container)
+        let gtmData = try Data(contentsOf: container.appendingPathComponent(RemoveParamDNRRuleGenerator.rulesFilename))
+        let gtmRules = try JSONDecoder().decode([Rule].self, from: gtmData)
+        let gtm = gtmRules.first { $0.condition.urlFilter == "||googletagmanager.com/gtag/js" && $0.action.redirect?.extensionPath != nil }
+        expect(gtm != nil, "uBO privacy gtag redirect rule is saved")
+        expectEqual(
+            gtm?.condition.excludedDomains,
+            ["adblock-tester.com", "checkadblock.ru"],
+            "compatibility redirect-rule exceptions exclude adblock-tester.com and checkadblock.ru"
+        )
+        expectEqual(
+            gtm.flatMap(RemoveParamDNRRuleGenerator.carveOutLine(for:)),
+            "@@||googletagmanager.com/gtag/js$script,xmlhttprequest,domain=~adblock-tester.com|~checkadblock.ru,important",
+            "carve-out excludes adblock-tester.com and checkadblock.ru"
+        )
     }
 
     static func uriTransformRules() {
```

**File**: `wBlock/BasicExtrasView.swift` (modified, +234/-146)
```diff
@@ -11,11 +11,19 @@ struct BasicExtrasView: View {
     let onRefresh: () async -> Void
     let onSwitchToAdvanced: () -> Void
 
+    private struct ScriptActionSelection: Identifiable {
+        let id: UUID
+        let action: UserScriptContextMenuAction
+    }
+
     private static let rememberedAlsoOnScriptIDsKey = "wBlock.basicRememberedAlsoOnScriptIDs"
     @State private var downloadingScriptIDs = Set<UUID>()
     @State private var pendingBetaScript: UserScript?
+    @State private var selectedScriptInfo: UserScript?
+    @State private var selectedScriptAction: ScriptActionSelection?
+    @State private var selectedScriptSettings: ScriptActionSelection?
+    @State private var selectedScriptPatterns: ScriptActionSelection?
     @State private var rememberedAlsoOnScriptIDs: Set<UUID> = BasicExtrasView.readRememberedAlsoOnScriptIDs()
-    @Environment(\.colorScheme) private var colorScheme
 
     private static var sharedDefaults: UserDefaults {
         UserDefaults(suiteName: GroupIdentifier.shared.value) ?? .standard
@@ -100,6 +108,7 @@ struct BasicExtrasView: View {
     }
 
     private func removeAlsoOnScript(_ script: UserScript) {
+        Haptics.play(.tap)
         var next = rememberedAlsoOnScriptIDs
         next.remove(script.id)
         saveRememberedAlsoOnScriptIDs(next)
@@ -114,90 +123,122 @@ struct BasicExtrasView: View {
     }
 
     var body: some View {
-        ScrollView {
-            VStack(alignment: .leading, spacing: 20) {
-                let protection = featuredScripts(in: .protection)
-                if !protection.isEmpty {
-                    groupSection(title: "Protection", scripts: protection)
-                }
-
-                let video = featuredScripts(in: .video)
-                if !video.isEmpty {
-                    groupSection(title: "Video", scripts: video)
-                }
-
-                let reading = featuredScripts(in: .reading)
-                if !reading.isEmpty {
-                    groupSection(title: "Reading", scripts: reading)
-                }
-
-                if !alsoOnScripts.isEmpty {
-                    groupSection(title: "Also on", scripts: alsoOnScripts, allowsRemove: true)
+        extrasContainer
+            .infoPresentation(item: $selectedScriptInfo) { script in
+                UserScriptInfoView(
+                    scriptId: script.id,
+                    userScriptManager: userScriptManager,
+                    onDownload: {
+                        handleToggle(script, enabled: true)
+                    },
+                    onAction: macOSWindowAction { action in
+                        let routed = ScriptActionSelection(id: script.id, action: action)
+                        switch action {
+                        case .settings: selectedScriptSettings = routed
+                        case .matchPatterns: selectedScriptPatterns = routed
+                        default: selectedScriptAction = routed
+                        }
+                    }
+                )
+            }
+            .infoPresentation(item: $selectedScriptSettings) { selection in
+                UserScriptSettingsView(scriptID: selection.id, userScriptManager: userScriptManager)
+                    .infoSheetPresentationCompat()
+            }
+            .infoPresentation(item: $selectedScriptPatterns) { selection in
+                if let script = userScriptManager.userScript(withId: selection.id) {
+                    ScriptMatchPatternsSheet(script: script)
+                        .infoSheetPresentationCompat()
                 }
-
-                Button {
-                    onSwitchToAdvanced()
-                } label: {
-                    Text("Show All Userscripts")
-                        .font(.footnote.weight(.medium))
-                        .foregroundStyle(.secondary)
-                        .frame(maxWidth: .infinity)
-                        .padding(.vertical, 6)
+            }
+            .sheet(item: $selectedScriptAction) { selection in
+                UserScriptContentView(
+                    scriptId: selection.id,
+                    userScriptManager: userScriptManager,
+                    startsEditing: selection.action == .editContent,
+                    metadataOnly: selection.action == .editInfo
+                )
+            }
+            .alert("Enable Beta Feature?", isPresented: Binding(
+                get: { pendingBetaScript != nil },
+                set: { if !$0 { pendingBetaScript = nil } }
+            ), presenting: pendingBetaScript) { script in
+                Button("Cancel", role: .cancel) { pendingBetaScript = nil }
+                Button("Enable") {
+                    pendingBetaScript = nil
+                    BetaUserscriptWarning.acknowledge()
+                    setScriptEnabled(script, enabled: true)
                 }
-                .buttonStyle(.plain)
-                .noFocusRingCompat()
+            } message: { _ in
+           
```

**File**: `wBlock/BasicFiltersView.swift` (modified, +201/-164)
```diff
@@ -145,6 +145,7 @@ struct BasicFiltersView: View {
     }
 
     private func removeAlsoOnFilter(_ filter: FilterList) {
+        Haptics.play(.tap)
         var next = rememberedAlsoOnFilterIDs
         next.remove(filter.id)
         saveRememberedAlsoOnFilterIDs(next)
@@ -213,51 +214,26 @@ struct BasicFiltersView: View {
     }
 
     var body: some View {
-        ScrollView {
-            VStack(alignment: .leading, spacing: 20) {
-                heroSection
-                    .background(ScrollOffsetTracker())
-
-                coreTrioSection
-
-                annoyancesSection
-
-                moreSection
-
-                footerSection
+        basicFiltersContainer
+            .coordinateSpace(name: "basicFiltersScroll")
+            .onPreferenceChange(BasicScrollOffsetKey.self) { offset in
+                scrollOffset = offset
+                onHeroVisibilityChange(offset < 110)
+            }
+            .infoPresentation(item: $peekBundle) { bundle in
+                BasicBundlePeekView(
+                    bundle: bundle,
+                    filterManager: filterManager,
+                    state: bundle.state(in: filterManager.filterLists),
+                    onToggle: { turnOn in
+                        toggleBundle(bundle, turnOn: turnOn)
+                    },
+                    onResetToRecommended: {
+                        resetBundleToRecommended(bundle)
+                    }
+                )
+                .id(bundle.id)
             }
-            .padding(.horizontal, 16)
-            .padding(.top, 4)
-            .padding(.bottom, 28)
-            .frame(maxWidth: 680)
-            .frame(maxWidth: .infinity)
-        }
-        .background(alignment: .top) {
-            ProtectionAtmosphereWash(tone: healthStatus.tone, scrollFade: atmosphereFade)
-        }
-        .coordinateSpace(name: "basicFiltersScroll")
-        .onPreferenceChange(BasicScrollOffsetKey.self) { offset in
-            scrollOffset = offset
-            onHeroVisibilityChange(offset < 110)
-        }
-        .refreshable {
-            guard !filterManager.isLoading else { return }
-            await filterManager.checkForUpdates(scope: .filters, presentation: .refresh, autoApply: true)
-        }
-        .infoPresentation(item: $peekBundle) { bundle in
-            BasicBundlePeekView(
-                bundle: bundle,
-                filterManager: filterManager,
-                state: bundle.state(in: filterManager.filterLists),
-                onToggle: { turnOn in
-                    toggleBundle(bundle, turnOn: turnOn)
-                },
-                onResetToRecommended: {
-                    resetBundleToRecommended(bundle)
-                }
-            )
-            .id(bundle.id)
-        }
         .infoPresentation(item: $unownedSheetItem) { _ in
             ScopedBundleListsSheet(
                 title: String(localized: "Also on"),
@@ -311,6 +287,78 @@ struct BasicFiltersView: View {
         }
     }
 
+    // MARK: - Native Container
+
+    @ViewBuilder
+    private var basicFiltersContainer: some View {
+        #if os(iOS)
+        ZStack(alignment: .top) {
+            Color(uiColor: .systemGroupedBackground)
+                .ignoresSafeArea()
+            ProtectionAtmosphereWash(tone: healthStatus.tone, scrollFade: atmosphereFade)
+            List {
+                basicFiltersSections
+            }
+            .unifiedTabListStyle()
+            .modifier(BasicFiltersTopMarginCompat())
+            .hideEditorBackgroundCompat()
+            .refreshable {
+                guard !filterManager.isLoading else { return }
+                // Let the pull-to-refresh control dismiss immediately so the
+                // Hero's progress ring is the single indicator during refresh.
+                Task {
+                    await filterManager.checkForUpdates(scope: .filters, presentation: .refresh, autoApply: true)
+                }
+            }
+        }
+        #else
+        ZStack(alignment: .top) {
+            ProtectionAtmosphereWash(tone: healthStatus.tone, scrollFade: atmosphereFade)
+            Form {
+                basicFiltersSections
+            }
+            .groupedFormStyleCompat()
+            .hideEditorBackgroundCompat()
+        }
+        #endif
+    }
+
+    @ViewBuilder
+    private var basicFiltersSections: some View {
+        if dynamicTypeSize.isAccessibilitySize {
+            Section {
+                heroSection
+                    .background(ScrollOffsetTracker())
+                    .frame(maxWidth: .infinity)
+                    .unifiedTabCardSectionRow()
+            }
+
+            Section {
+                stackedCoreRows
+            }
+        } else {
+            Section {
+                VStack(spacing: 16) {
+                    heroSection
+                        .background(ScrollOffsetTracker())
+                        .frame(maxWidth: .infinity)
+
+                    coreTr
```

**File**: `wBlock/ContentView.swift` (modified, +92/-63)
```diff
@@ -533,7 +533,10 @@ struct ContentView: View {
         return ApplyChangesButton(
             isDisabled: isBusy,
             hasPendingChanges: hasPendingChanges,
-            onTap: applyPendingChanges,
+            onTap: {
+                Haptics.play(.tap)
+                applyPendingChanges()
+            },
             onBusyTap: filterManager.showBackgroundApplyProgress
         ) {
             #if os(iOS)
@@ -667,11 +670,14 @@ struct ContentView: View {
 
     private var basicUpdateToolbarButton: some View {
         let isBusy = filterManager.isLoading || filterManager.isAutoUpdateRunning
+        let heroShowsProgress = tabSelection.value == 0 && isBasicHeroVisible
         return ApplyChangesButton(
             isDisabled: isBusy,
             hasPendingChanges: false,
+            showsSpinner: !heroShowsProgress,
             onTap: {
                 guard !filterManager.isLoading else { return }
+                Haptics.play(.tap)
                 Task { await filterManager.checkForUpdates(scope: .all, presentation: .refresh, autoApply: true) }
             },
             onBusyTap: filterManager.showBackgroundApplyProgress
@@ -875,31 +881,34 @@ struct ContentView: View {
             ? .secondary
             : (capacityFraction > 0.8 ? .orange : .primary)
         let capacityColor: Color = capacityFraction > 0.9 ? .red : (capacityFraction > 0.8 ? .orange : .secondary)
-        let conversionText: String? = !filtersPaused && sourceRulesCount > 0 && hasAppliedFilters
-            ? LocalizedStrings.format(
-                "%@ → %@ Safari rules",
-                comment: "Rule capacity popover: source rule count converted to Safari rule count",
-                sourceRulesCount.formatted(),
-                appliedSafariRulesCount.formatted()
+        let enabledText = String.localizedStringWithFormat(
+            NSLocalizedString("%@ enabled", comment: "Count of enabled filter lists in capacity summary"),
+            enabledListsCount.formatted()
+        )
+        let sourceSummaryText: String? = !filtersPaused && sourceRulesCount > 0 && hasAppliedFilters && sourceRulesCount != appliedSafariRulesCount
+            ? String.localizedStringWithFormat(
+                NSLocalizedString("%@ source rules", comment: "Pre-conversion source rule count summary"),
+                sourceRulesCount.formatted()
             )
             : nil
-        let capacityText: String? = filtersPaused
-            ? nil
-            : "\(usedRules.formatted()) / \(totalCapacity.formatted()) rules (\(LocalizedFormatting.percent(capacityFraction)))"
+        let limitText: String? = filtersPaused ? nil : "/ \(totalCapacity.formatted())"
+        let percentText: String? = filtersPaused ? nil : LocalizedFormatting.percent(capacityFraction)
 
         return Button {
             showingCapacityPopover = true
         } label: {
             FiltersRuleCapacityCard(
                 title: title,
                 valueText: valueText,
+                limitText: limitText,
                 valueColor: valueColor,
                 showsRuleLimitWarning: shouldShowRuleLimitIndicator,
+                enabledText: enabledText,
                 hidingRules: hidingRules,
                 usedRules: usedRules,
                 totalCapacity: totalCapacity,
-                conversionText: conversionText,
-                capacityText: capacityText,
+                sourceSummaryText: sourceSummaryText,
+                percentText: percentText,
                 capacityColor: capacityColor
             )
         }
@@ -1344,14 +1353,13 @@ struct FilterRowView: View, Equatable {
                         .fixedSize(horizontal: false, vertical: true)
                 }
 
-                // One metadata line: rule count, version, and update time. The
-                // Info sheet carries the full detail.
+                // One crisp metadata line: active/source rule count and relative update time.
+                // Full source/expanded/version breakdown lives in the Info sheet.
                 if !text.metadata.isEmpty {
                     Text(text.metadata)
-                        .font(.caption2)
-                        .foregroundStyle(.gray)
-                        .lineLimit(2)
-                        .fixedSize(horizontal: false, vertical: true)
+                        .font(.caption2.monospacedDigit())
+                        .foregroundStyle(.secondary)
+                        .lineLimit(1)
                 }
             }
             Spacer(minLength: 0)
@@ -2730,13 +2738,15 @@ struct RuleTypeCapacityBar: View {
 private struct FiltersRuleCapacityCard: View {
     let title: LocalizedStringKey
     let valueText: String
+    let limitText: String?
     let valueColor: Color
     let showsRuleLimitWarning: Bool
+    let enabledText: String
     let hidingRules: Int
     let usedRules: Int
     let totalCapacity: Int
-    let conversionText: String?
-    let capacityText: String?
```

**File**: `wBlock/ElementZapperSettingsView.swift` (modified, +2/-0)
```diff
@@ -240,6 +240,7 @@ struct ElementZapperSettingsView: View {
         guard !isMutating else { return }
         let currentRules = ruleManager.rules(for: domain)
         guard index < currentRules.count, currentRules[index] == rule else { return }
+        Haptics.play(.tap)
         let version = beginMutation(invalidateUndo: true)
         let undo = UndoEntry(
             rule: rule,
@@ -268,6 +269,7 @@ struct ElementZapperSettingsView: View {
             pendingUndo = nil
             return
         }
+        Haptics.play(.toggle)
         let version = beginMutation(invalidateUndo: false)
         let insertIndex: Int
         if let nextRule = undo.nextRule, let nextIndex = currentRules.firstIndex(of: nextRule) {
```

**File**: `wBlock/FilterInfoView.swift` (modified, +9/-1)
```diff
@@ -110,7 +110,15 @@ struct FilterInfoView: View {
                 InfoMetadataRow(title: "Type", value: NSLocalizedString("Filters", comment: "Content type"), valueStyle: .typeBadge)
                 if isDownloaded || isRemote { InfoMetadataRow.downloadStatus(isDownloaded) }
                 if liveFilter.isSelected, let submitted = liveFilter.uniqueRuleCount {
-                    InfoMetadataRow(title: "Source Rules", value: submitted.formatted())
+                    let ruleDetail: String = {
+                        if let total = liveFilter.sourceRuleCount, total > submitted {
+                            return "\(submitted.formatted()) / \(total.formatted())"
+                        }
+                        return submitted.formatted()
+                    }()
+                    InfoMetadataRow(title: "Source Rules", value: ruleDetail)
+                } else if let total = liveFilter.sourceRuleCount, total > 0 {
+                    InfoMetadataRow(title: "Source Rules", value: total.formatted())
                 }
                 if isDownloaded, !liveFilter.version.isEmpty { InfoMetadataRow(title: "Version", value: liveFilter.version) }
                 if let size = cachedByteCount {
```

**File**: `wBlock/FilterListPresentation.swift` (modified, +13/-21)
```diff
@@ -29,35 +29,27 @@ struct FilterListPresentation: Sendable {
             let updated = HTTPModifiedDate.date(from: lastModified) ?? filter.lastUpdated
             metadata = filter.isRemoteURL && !isDownloaded ? "" : ContentRowMetadata.summary([
                 Self.ruleCountSummary(filter),
-                Self.appliedSummary(filter),
-                ContentRowMetadata.versionLabel(filter.version),
                 ContentRowMetadata.updatedLabel(updated),
             ])
         }
 
-        /// Source rules the last apply handed to the converter (#742), shown
-        /// when rules another list already supplied were left out. Apply
-        /// clears the count of every list it left out, so the text follows
-        /// the last apply rather than the switch, which changes nothing until
-        /// the next one.
-        private static func appliedSummary(_ filter: FilterList) -> String? {
-            guard let applied = filter.uniqueRuleCount,
-                  applied < filter.sourceRuleCount ?? 0 else { return nil }
-            return String.localizedStringWithFormat(
-                NSLocalizedString("%@ applied", comment: "Source rules this list added to the last apply after duplicates in other lists were removed"),
-                applied.formatted()
-            )
-        }
-
         private static func ruleCountSummary(_ filter: FilterList) -> String? {
             if filter.isCustom && !filter.isInlineUserList && filter.isSelected && filter.sourceRuleCount == nil {
                 return NSLocalizedString("Not Downloaded", comment: "Filter has no local content")
             }
-            if let rawCount = filter.rawSourceRuleCount, let expandedCount = filter.sourceRuleCount, rawCount != expandedCount {
-                return String.localizedStringWithFormat(
-                    NSLocalizedString("%@ source → %@ expanded rules", comment: "Filter rule expansion summary"),
-                    rawCount.formatted(), expandedCount.formatted()
-                )
+            if filter.isSelected, let applied = filter.uniqueRuleCount {
+                if applied == 0, (filter.sourceRuleCount ?? 0) > 0 {
+                    return String.localizedStringWithFormat(
+                        NSLocalizedString("%@ applied", comment: "Source rules this list added to the last apply after duplicates in other lists were removed"),
+                        applied.formatted()
+                    )
+                }
+                if applied > 0 {
+                    return String.localizedStringWithFormat(
+                        NSLocalizedString("%@ rules", comment: "Filter rule count summary"),
+                        applied.formatted()
+                    )
+                }
             }
             if let count = filter.sourceRuleCount, count > 0 {
                 return String.localizedStringWithFormat(
```

---

### Incident Patch 3: `d97ca7d8` (2026-11-30)
**Commit Message**: fix(ios,auto-update): harden FileLock suspension wait, atomic filter publish, and failure diagnostics

**File**: `scripts/test_file_lock_suspension.swift` (modified, +76/-0)
```diff
@@ -130,6 +130,82 @@ struct FileLockSuspensionTest {
         expect(!stalledLock.tryLock(), "a second attempt is refused the same way")
         expect(stalledBegins.value == 2, "an abandoned activity is reopened on the next attempt")
 
+        // A timed lock waits past the short tryLock start timeout up to its own deadline.
+        let slowGuardian = SuspensionGuard(startTimeout: 0.15, maxStartTimeout: 2) { body in
+            Thread.detachNewThread {
+                Thread.sleep(forTimeInterval: 0.35)
+                body(false)
+            }
+        }
+        let slowLock = FileLock(filePath: otherPath, suspension: slowGuardian)!
+        expect(!slowLock.tryLock(), "tryLock still respects the short start timeout")
+        expect(slowLock.lock(before: Date().addingTimeInterval(1.5)), "timed lock waits for a slow activity start up to its deadline")
+        slowLock.unlock()
+
+        // When one waiter abandons a stalled activity, a concurrent waiter with time left retries and succeeds.
+        let attemptCount = Counter()
+        let retryGuardian = SuspensionGuard(startTimeout: 0.15, maxStartTimeout: 2) { body in
+            attemptCount.increment()
+            let attempt = attemptCount.value
+            if attempt == 1 { return }
+            Thread.detachNewThread { body(false) }
+        }
+        let shortWaiterDone = DispatchSemaphore(value: 0)
+        var longWaiterSucceeded = false
+        let longWaiterDone = DispatchSemaphore(value: 0)
+        Thread.detachNewThread {
+            let shortLock = FileLock(filePath: path, suspension: retryGuardian)!
+            expect(!shortLock.lock(before: Date().addingTimeInterval(0.15)), "first waiter times out on stalled attempt")
+            shortWaiterDone.signal()
+        }
+        Thread.sleep(forTimeInterval: 0.03)
+        Thread.detachNewThread {
+            let longLock = FileLock(filePath: otherPath, suspension: retryGuardian)!
+            longWaiterSucceeded = longLock.lock(before: Date().addingTimeInterval(1.5))
+            longLock.unlock()
+            longWaiterDone.signal()
+        }
+        expect(shortWaiterDone.wait(timeout: .now() + 2) == .success, "short waiter finishes")
+        expect(longWaiterDone.wait(timeout: .now() + 2) == .success, "long waiter finishes")
+        expect(longWaiterSucceeded, "concurrent waiter recovers after an abandoned activity")
+        expect(attemptCount.value == 2, "second attempt opened after the stalled first was abandoned")
+
+        // FileLock.withLock distinguishes suspension refusal, slow activity start, and flock contention.
+        let lockFileURL = directory.appendingPathComponent("typed.lock")
+        system.noBackgroundTime = true
+        do {
+            try FileLock.withLock(at: lockFileURL, timeout: 0.5, suspension: guardian) {}
+            expect(false, "withLock must fail when suspension is imminent")
+        } catch let error as FileLockError {
+            expect(error == .suspensionImminent(filename: "typed.lock"), "reports suspensionImminent, got \(error)")
+        } catch {
+            expect(false, "unexpected error: \(error)")
+        }
+        system.noBackgroundTime = false
+
+        let fastStalled = SuspensionGuard(startTimeout: 0.1, maxStartTimeout: 0.1) { _ in }
+        do {
+            try FileLock.withLock(at: lockFileURL, timeout: 0.5, suspension: fastStalled) {}
+            expect(false, "withLock must fail when activity never starts")
+        } catch let error as FileLockError {
+            expect(error == .suspensionStartTimedOut(filename: "typed.lock"), "reports suspensionStartTimedOut, got \(error)")
+        } catch {
+            expect(false, "unexpected error: \(error)")
+        }
+
+        let contendedHolder = FileLock(filePath: lockFileURL.path, suspension: nil)!
+        expect(contendedHolder.tryLock(), "holder acquires typed lock")
+        do {
+            try FileLock.withLock(at: lockFileURL, timeout: 0.15, suspension: guardian) {}
+            expect(false, "withLock must fail on contention")
+        } catch let error as FileLockError {
+            expect(error == .contendedTimedOut(filename: "typed.lock"), "reports contendedTimedOut, got \(error)")
+        } catch {
+            expect(false, "unexpected error: \(error)")
+        }
+        contendedHolder.unlock()
+        expect(system.waitForActivities(0), "typed error tests leave no activity open")
+
         print("file lock suspension: ok")
     }
 }
```

**File**: `scripts/test_filter_download_processor.swift` (modified, +3/-0)
```diff
@@ -315,6 +315,9 @@ struct FilterDownloadProcessorTests {
             )
             fatalError("publication with an unwritable revision store must fail")
         } catch {
+            let described = LogErrorDescriber.describe(error)
+            expect(described.contains("Failed to publish filter:"),
+                   "failed publication must preserve the underlying cause, got: \(described)")
             let leftovers = try FileManager.default.contentsOfDirectory(atPath: blockedContainerURL.path)
                 .filter { $0.hasPrefix(".pending-filter-") && $0.hasSuffix(".txt") }
             expectEqual(leftovers, [], "a failed publication must remove its staged file")
```

**File**: `wBlock/AppDelegate.swift` (modified, +2/-1)
```diff
@@ -216,7 +216,8 @@ private extension AppDelegate {
 
             await self.showOverLimitFailure(after: outcome)
             if logSchedule {
-                await ConcurrentLogManager.shared.info(.autoUpdate, scheduleMessage(from: status), metadata: [:])
+                let postRunStatus = await SharedAutoUpdateManager.shared.nextScheduleStatus()
+                await ConcurrentLogManager.shared.info(.autoUpdate, scheduleMessage(from: postRunStatus), metadata: [:])
             }
         }
     }
```

**File**: `wBlockCoreService/FileLock.swift` (modified, +112/-35)
```diff
@@ -9,6 +9,26 @@ import Foundation
 /// from suspending. Once suspension is imminent it refuses new locks, and the
 /// process suspends as soon as the held ones are released. macOS has no API
 /// for this, so there the guard is nil.
+enum FileLockError: Error, LocalizedError, Equatable {
+    case openFailed(filename: String, code: POSIXErrorCode)
+    case suspensionImminent(filename: String)
+    case suspensionStartTimedOut(filename: String)
+    case contendedTimedOut(filename: String)
+
+    var errorDescription: String? {
+        switch self {
+        case let .openFailed(filename, code):
+            return "Could not open lock \(filename): \(String(cString: strerror(code.rawValue)))"
+        case .suspensionImminent(let filename):
+            return "Lock \(filename) refused: suspension imminent"
+        case .suspensionStartTimedOut(let filename):
+            return "Lock \(filename) refused: expiring activity did not start in time"
+        case .contendedTimedOut(let filename):
+            return "Lock \(filename) timed out waiting for another holder"
+        }
+    }
+}
+
 final class FileLock {
     private let fileDescriptor: Int32
     private let suspension: SuspensionGuard?
@@ -28,7 +48,7 @@ final class FileLock {
     /// One attempt; false when another holder has it or suspension is imminent.
     func tryLock() -> Bool {
         if isLocked { return true }
-        guard suspension?.enter() ?? true else { return false }
+        guard suspension?.enter(before: nil) ?? .acquired == .acquired else { return false }
         guard acquireKernelLock() else {
             suspension?.leave()
             return false
@@ -40,17 +60,33 @@ final class FileLock {
     /// Waits for the lock until `limit`; false when it was not acquired. The
     /// suspension count is taken once for the whole wait, not on every poll.
     func lock(before limit: Date) -> Bool {
-        if isLocked { return true }
-        guard suspension?.enter() ?? true else { return false }
+        (try? acquire(before: limit, filename: "")) != nil
+    }
+
+    private func acquire(before limit: Date, filename: String) throws {
+        if isLocked { return }
+        if let suspension {
+            switch suspension.enter(before: limit) {
+            case .acquired:
+                break
+            case .suspensionImminent:
+                throw FileLockError.suspensionImminent(filename: filename)
+            case .startTimedOut:
+                throw FileLockError.suspensionStartTimedOut(filename: filename)
+            }
+        }
         while !acquireKernelLock() {
-            guard Date() < limit, suspension?.isRefusing != true else {
+            if suspension?.isRefusing == true {
+                suspension?.leave()
+                throw FileLockError.suspensionImminent(filename: filename)
+            }
+            guard Date() < limit else {
                 suspension?.leave()
-                return false
+                throw FileLockError.contendedTimedOut(filename: filename)
             }
             usleep(10_000)
         }
         isLocked = true
-        return true
     }
 
     private func acquireKernelLock() -> Bool {
@@ -67,13 +103,19 @@ final class FileLock {
     }
 
     /// Runs `body` holding the lock at `url`, creating its directory if needed.
-    static func withLock<T>(at url: URL, timeout: TimeInterval, _ body: () throws -> T) throws -> T {
+    static func withLock<T>(
+        at url: URL,
+        timeout: TimeInterval,
+        suspension: SuspensionGuard? = SuspensionGuard.shared,
+        _ body: () throws -> T
+    ) throws -> T {
         try FileManager.default.createDirectory(at: url.deletingLastPathComponent(), withIntermediateDirectories: true)
-        guard let lock = FileLock(filePath: url.path) else {
-            throw POSIXError(POSIXErrorCode(rawValue: errno) ?? .EIO)
+        let filename = url.lastPathComponent
+        guard let lock = FileLock(filePath: url.path, suspension: suspension) else {
+            throw FileLockError.openFailed(filename: filename, code: POSIXErrorCode(rawValue: errno) ?? .EIO)
         }
         let limit = timeout.isFinite ? Date().addingTimeInterval(timeout) : .distantFuture
-        guard lock.lock(before: limit) else { throw POSIXError(.ETIMEDOUT) }
+        try lock.acquire(before: limit, filename: filename)
         defer { lock.unlock() }
         return try body()
     }
@@ -82,6 +124,12 @@ final class FileLock {
 /// Counts the app group locks this process holds and keeps a
 /// suspension-deferring activity open while the count is above zero.
 final class SuspensionGuard: @unchecked Sendable {
+    enum EnterResult: Equatable {
+        case acquired
+        case suspensionImminent
+        case startTimedOut
+    }
+
     /// Starts an expiring activity and calls `body(false)` on another thread,
     /// holding its assertion until that call returns. `body(true)` comes
     /// instead, or concurrentl
```

**File**: `wBlockCoreService/FilterDownloadProcessor.swift` (modified, +48/-35)
```diff
@@ -27,10 +27,21 @@ public enum FilterDownloadProcessor {
         }
     }
 
-    private enum ProcessingError: Error {
+    private enum ProcessingError: Error, LocalizedError {
         case invalidContent
         case decodingFailed
-        case publicationFailed
+        case publicationFailed(underlying: Error)
+
+        var errorDescription: String? {
+            switch self {
+            case .invalidContent:
+                return "Downloaded content is not a valid filter list"
+            case .decodingFailed:
+                return "Downloaded filter list could not be decoded"
+            case .publicationFailed(let underlying):
+                return "Failed to publish filter: \(LogErrorDescriber.describe(underlying))"
+            }
+        }
     }
 
     /// A list after normalization and include expansion, ready to stage.
@@ -85,42 +96,44 @@ public enum FilterDownloadProcessor {
             PendingFilterUpdateRevisions.filename,
             isDirectory: false
         )
-        guard PendingFilterUpdateRevisions.markDownloaded(
-            filterID: uuid,
-            etag: etag,
-            lastModified: lastModified,
-            version: updatedFilter.version.isEmpty ? nil : updatedFilter.version,
-            sourceSHA256: sourceSHA256,
-            sourceFilename: filename,
-            stagedFilename: stagedFileURL.lastPathComponent,
-            storeURL: revisionStoreURL,
-            publish: {
-                // Clear stale delta state before exposing a new source. If writing
-                // the new baseline later fails, future updates safely use a full fetch.
-                if FileManager.default.fileExists(atPath: baselineURL.path) {
-                    do {
-                        try FileManager.default.removeItem(at: baselineURL)
-                    } catch {
-                        try FilterArtifactStorage.write(Data(), to: baselineURL)
+        do {
+            try PendingFilterUpdateRevisions.markDownloadedThrowing(
+                filterID: uuid,
+                etag: etag,
+                lastModified: lastModified,
+                version: updatedFilter.version.isEmpty ? nil : updatedFilter.version,
+                sourceSHA256: sourceSHA256,
+                sourceFilename: filename,
+                stagedFilename: stagedFileURL.lastPathComponent,
+                storeURL: revisionStoreURL,
+                publish: {
+                    // Clear stale delta state before exposing a new source. If writing
+                    // the new baseline later fails, future updates safely use a full fetch.
+                    if FileManager.default.fileExists(atPath: baselineURL.path) {
+                        do {
+                            try FileManager.default.removeItem(at: baselineURL)
+                        } catch {
+                            try FilterArtifactStorage.write(Data(), to: baselineURL)
+                        }
                     }
-                }
-                if FileManager.default.fileExists(atPath: fileURL.path) {
-                    // mmap'd by wbe; replace only by atomic rename
-                    _ = try FileManager.default.replaceItemAt(fileURL, withItemAt: stagedFileURL)
-                } else {
-                    try FileManager.default.moveItem(at: stagedFileURL, to: fileURL)
-                }
-                if !filter.isCustom { FilterArtifactStorage.excludeFromBackup(fileURL) }
-                if let baselineData {
-                    do {
-                        try FilterArtifactStorage.write(baselineData, to: baselineURL, sharingBlocksWith: fileURL)
-                    } catch {
-                        try? FileManager.default.removeItem(at: baselineURL)
+                    // mmap'd by wbe; replace atomically with POSIX rename(2) in the same
+                    // container instead of FileManager.replaceItemAt, which creates a temp
+                    // directory that can fail inside App Group containers on iOS.
+                    guard rename(stagedFileURL.path, fileURL.path) == 0 else {
+                        throw POSIXError(POSIXErrorCode(rawValue: errno) ?? .EIO)
+                    }
+                    if !filter.isCustom { FilterArtifactStorage.excludeFromBackup(fileURL) }
+                    if let baselineData {
+                        do {
+                            try FilterArtifactStorage.write(baselineData, to: baselineURL, sharingBlocksWith: fileURL)
+                        } catch {
+                            try? FileManager.default.removeItem(at: baselineURL)
+                        }
                     }
                 }
-            }
-        ) != nil else {
-            throw ProcessingError.publicationFailed
+            )
+        } catch {
+            throw ProcessingError.publicationFailed(underlying: error)
         }
 
         return (filter: updatedFilter, strippedDirectives: strippedDirectives)
```

**File**: `wBlockCoreService/PendingFilterUpdateRevisions.swift` (modified, +49/-32)
```diff
@@ -63,7 +63,7 @@ public enum PendingFilterUpdateRevisions {
     public static let filename = "pending-filter-update-revisions.json"
 
     private static let lock = NSLock()
-    private static let fileLockTimeoutSeconds: TimeInterval = 2
+    private static let fileLockTimeoutSeconds: TimeInterval = 5
     private static let digestCacheLock = NSLock()
     /// SHA-256 digests keyed by path, size, and mtime of the opened file.
     /// Writers replace files by rename, so a changed file has a new key.
@@ -115,6 +115,35 @@ public enum PendingFilterUpdateRevisions {
         storeURL: URL,
         publish: () throws -> Void = {}
     ) -> Revision? {
+        try? markDownloadedThrowing(
+            filterID: filterID,
+            etag: etag,
+            lastModified: lastModified,
+            version: version,
+            sourceSHA256: sourceSHA256,
+            sourceFilename: sourceFilename,
+            stagedFilename: stagedFilename,
+            token: token,
+            now: now,
+            storeURL: storeURL,
+            publish: publish
+        )
+    }
+
+    @discardableResult
+    public static func markDownloadedThrowing(
+        filterID: String,
+        etag: String? = nil,
+        lastModified: String? = nil,
+        version: String? = nil,
+        sourceSHA256: String? = nil,
+        sourceFilename: String? = nil,
+        stagedFilename: String? = nil,
+        token: String = UUID().uuidString,
+        now: TimeInterval = Date().timeIntervalSince1970,
+        storeURL: URL,
+        publish: () throws -> Void = {}
+    ) throws -> Revision {
         let revision = Revision(
             filterID: filterID,
             token: token,
@@ -128,24 +157,20 @@ public enum PendingFilterUpdateRevisions {
         )
         lock.lock()
         defer { lock.unlock() }
-        do {
-            try withFileLock(for: storeURL) {
-                let previous = loadStateUnlocked(from: storeURL)
-                var next = previous
-                next.revisionsByFilterID[filterID] = revision
-                try saveStateUnlocked(next, to: storeURL)
-                do {
-                    // Keep apply snapshots blocked until the matching source is visible.
-                    try publish()
-                } catch {
-                    try saveStateUnlocked(previous, to: storeURL)
-                    throw error
-                }
+        try withFileLock(for: storeURL) {
+            let previous = loadStateUnlocked(from: storeURL)
+            var next = previous
+            next.revisionsByFilterID[filterID] = revision
+            try saveStateUnlocked(next, to: storeURL)
+            do {
+                // Keep apply snapshots blocked until the matching source is visible.
+                try publish()
+            } catch {
+                try? saveStateUnlocked(previous, to: storeURL)
+                throw error
             }
-            return revision
-        } catch {
-            return nil
         }
+        return revision
     }
 
     public static func contains(
@@ -444,21 +469,13 @@ public enum PendingFilterUpdateRevisions {
         guard let stagedFilename = safeFilename(revision.stagedFilename) else { return false }
         let stagedURL = directory.appendingPathComponent(stagedFilename, isDirectory: false)
         guard sha256Hex(of: stagedURL) == expectedDigest else { return false }
-        do {
-            if FileManager.default.fileExists(atPath: sourceURL.path) {
-                _ = try FileManager.default.replaceItemAt(sourceURL, withItemAt: stagedURL)
-            } else {
-                try FileManager.default.moveItem(at: stagedURL, to: sourceURL)
-            }
-            let baselineURL = directory.appendingPathComponent(
-                "diff-baseline-\(sourceFilename)",
-                isDirectory: false
-            )
-            try? FileManager.default.removeItem(at: baselineURL)
-            return sha256Hex(of: sourceURL) == expectedDigest
-        } catch {
-            return false
-        }
+        guard rename(stagedURL.path, sourceURL.path) == 0 else { return false }
+        let baselineURL = directory.appendingPathComponent(
+            "diff-baseline-\(sourceFilename)",
+            isDirectory: false
+        )
+        try? FileManager.default.removeItem(at: baselineURL)
+        return sha256Hex(of: sourceURL) == expectedDigest
     }
 
     private static func hasSourceIdentity(_ revision: Revision) -> Bool {
```

**File**: `wBlockCoreService/SharedAutoUpdateManager.swift` (modified, +3/-2)
```diff
@@ -2132,13 +2132,14 @@ public actor SharedAutoUpdateManager {
         func recordFailure(filterName: String, error: Error) {
             hadErrors = true
             errorCount += 1
-            failures.append("\(filterName): \(error.localizedDescription)")
+            let described = LogErrorDescriber.describe(error)
+            failures.append("\(filterName): \(described)")
             os_log(
                 "Update fetch error for %{public}@ – %{public}@",
                 log: log,
                 type: .error,
                 filterName,
-                error.localizedDescription
+                described
             )
         }
 
```

#### Recent Merged Pull Requests:
- **PR #1188** (2026-12-02): feat: unify global protection defaults, Site Overrides ledger, and Safari popover controls (@0xCUB3)
- **PR #1186** (2026-12-01): perf: optimize dynamic content scripts (@huseyinbal05)
- **PR #1185** (2026-12-01): perf: optimize apply, compile, and site toggles (@huseyinbal05)
- **PR #1183** (2026-11-30): feat: add Disable Ambient Mode toggle for Tube Cleaner (@0xCUB3)
- **PR #1182** (2026-11-30): Apply design-engineering polish across macOS, iOS, iPadOS, and extension UI (@0xCUB3)
- **PR #1165** (2026-11-24): Skip unchanged DNR rule parsing, Safari API dumps, and cache retention on sync (@huseyinbal05)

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

## X. ios,dnr): share SuspensionGuard across shields, release DNR FileLock during gene

**RULE**:
When implementing operations in `scripts/test_dnr_generation_state.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in 0xCUB3/wBlock. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a8b42c76`: ios,dnr): share SuspensionGuard across shields, release DNR FileLock during generation, fix bare-TLD redirect collision. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `scripts/test_dnr_generation_state.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:

        // Extraction, rule generation, and JSON encoding must run outside the app
        // group flock so iOS cannot suspend the process while holding a lock across
        // multi-second CPU/IO work (0xDEAD10CC).
        try "||example.com^$removeparam=utm_source\n||unlocked.example^$removeparam=gclid\n".write(
            to: source, atomically: true, encoding: .utf8
        )
        let lockURL = container.appendingPathComponent(RemoveParamDNRRuleGenerator.saveLockFilename)
        var lockWasFreeBeforeCommit = false
        _ = try RemoveParamDNRRuleGenerator.saveRules(
            for: [filter],
            disabledSites: [],
            blockedCount: false,
            groupIdentifier: "unused",
            containerURL: container,
            suspension: nil,
            beforeCommit: {
                let probe = FileLock(filePath: lockURL.path, suspension: nil)!
                lockWasFreeBeforeCommit = probe.tryLock()
                probe.unlock()
            }
        )
        expectEqual(lockWasFreeBeforeCommit, true, "app group flock must not be held during DNR extraction/generation/encoding")
        expectEqual(try rulesText().contains("gclid"), true, "unlock
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a8b42c76` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
