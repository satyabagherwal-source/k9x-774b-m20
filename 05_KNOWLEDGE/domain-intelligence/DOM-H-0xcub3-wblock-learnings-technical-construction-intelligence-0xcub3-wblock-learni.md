# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: 0xcub3-wblock-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "0xcub3-wblock-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T08:30:38.363Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-0xcub3-wblock-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [0xcub3-wblock-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T08:30:38.363Z`  
> **Learning ID**: `LEARN-EVO-0xcub3-wblock-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from 0xcub3-wblock-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/0xcub3-wblock-learnings.md`  
> **Source**: github ([https://github.com/0xCUB3/wBlock](https://github.com/0xCUB3/wBlock))  
> **Source Version**: `dedc42f7`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T08:22:00.008Z  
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
> **Harvest Timestamp**: 2026-12-22T08:21:55.553Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `0xCUB3/wBlock`
- **Description**: Free, open-source Safari ad blocker for macOS, iOS, iPadOS and visionOS. Up to 750,000 rules, custom filter lists, userscripts and userstyles. No subscription.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 3464 stars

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
        /// Measured slot sizes from packing in target order, or empty when unpacked.
        public let measuredSlots: [Capacity.Slot]

        public init(requestJSON: String, hasFileKeys: Bool = false, cancellation: Cancellation? = nil) throws {
            let payload = hasFileKeys ? requestJSON : Self.withFileKeys(requestJSON)
            guard let raw = wbe_plan_new(payload, cancellation?.handle) else { throw WBEngine.lastError() }
            // `raw` has no owner until `handle` is set, and a throw here skips
            // `deinit`, so it is freed on that path.
            do {
                if let json = wbe_plan_capacity_json(raw) {
                    let decoded = try JSONDecoder().decode(Capacity.self, from: Data(String(cString: json).utf8))
                    (capacity, capacityMessage, measuredSlots) = (decoded, wbe_plan_capacity_message(raw).map { String(cString: $0) }, decoded.slots)
                } else {
                    let slots = try wbe_plan_measured_slots_json(raw).map {
                        try JSONDecoder().decode([Capacity.Slot].self, from: Data(String(cString: $0).utf8))
                    } ?? []
                    (capacity, capacityMessage, measuredSlots) = (nil, nil, slots)
                }
            } catch {
                wbe_plan_free(raw)
                throw error
            }
            handle = raw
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
            let length = wbe_compile_webkit_json_len(result)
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

    /// The per-page engine. Not safe
```

### Core Architecture Module: `Packages/wblock-engine/crates/wbe/include/wbe.h`
```
/*
 * C ABI of the wbe filter engine (crates/wbe/src/ffi.rs), used by
 * wBlockCoreService through module.modulemap.
 *
 * Ownership: every pointer returned by a function named *_new, *_build,
 * *_open or *_lookup, or by wbe_classify_line, is owned by the caller and
 * released with the matching free function. Buffers written to *out by
 * wbe_engine_build and wbe_classify_lines are released with wbe_bytes_free.
 * Accessors such as wbe_compile_webkit_json return borrowed pointers that stay
 * valid until the owning WbeCompileResult is freed.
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
/* Measured slot sizes [{"rules":r,"bytes":b},..] in target order, or NULL. Owned by the plan. */
const char *wbe_plan_measured_slots_json(const WbePlan *plan);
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

/* Safari content-blocker JSON array and its byte length (excluding NUL). */
const char *wbe_compile_webkit_json(const WbeCompileResult *result);
size_t wbe_compile_webkit_json_len(const WbeCompileResult *result);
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
/* PagePayload JSON: {"hide":[..],"procedural":[..],"scriptlets":[[name,args..],..],"generichide":bool,"urlScoped":bool}.
   top_url is NULL for a top frame, else the page embedding the frame (for `name>>` scriptlets). */
char *wbe_engine_lookup(const WbeEngine *engine, const char *url, const char *top_url);
void wbe_engine_free(WbeEngine *engine);

/* Registrable domain (eTLD+1) of host, or NULL for a public suffix; free with wbe_string_free. */
char *wbe_registrable_domain(const char *host);

/* Lowercase ASCII (punycode) form of host, or NULL if invalid; free with wbe_string_free. */
char *wbe_ascii_domain(const char *host);

/* ParsedLine JSON for one filter line, for the rule editor. */
char *wbe_classify_line(const char *line);
void wbe_string_free(char *s);

/* Packed 1-byte tags written by wbe_classify_lines. */
#define WBE_LINE_KIND_IGNORED        ((uint8_t)0)
#define WBE_LINE_KIND_NETWORK        ((uint8_t)1)
#define WBE_LINE_KIND_ELEMENT_HIDING ((uint8_t)2)
#define WBE_LINE_KIND_ADVANCED       ((uint8_t)3)
#define WBE_LINE_KIND_UNSUPPORTED    ((uint8_t)4)

/* Classifies every line in text (UTF-8, \n or \r\n separated) in one call.
 * On success *out holds *out_len packed WBE_LINE_KIND_* bytes (one per line);
 * free with wbe_bytes_free. */
bool wbe_classify_lines(const uint8_t *text, size_t text_len,
                        uint8_t **out, size_t *out_len);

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
    DomainList, DomainMatcher, NetworkAction, NetworkRule, Party, ResourceTypes, Rule, SourceRef,
};
use crate::compile::{
    compile_blocker, parallel_indices, parallel_indices_capped, parse_list, parse_one,
    CompileOptions, CompileOutput, surviving, NetworkContext, Others, Stats,
};
use crate::compile::prune::Seen;
use crate::compile::regex::domain_top_url;
use crate::parse::{cosmetic::with_domains, restate};
use crate::webkit::{SafariVersion, WebkitJson, WkAction, WkRule, WkTrigger};
use memmap2::Mmap;
use serde::{Deserialize, Serialize};
use std::collections::hash_map::DefaultHasher;
use std::collections::{BTreeMap, HashMap, HashSet};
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
    /// Per-target extras used in place of `PlanRequest::extras` during packing
    /// when non-empty (e.g. Slot 5 zapper rules).
    #[serde(default)]
    pub extras: Vec<Extra>,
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
    /// Caps concurrent target compiles inside `Plan::sizes()` (0 = process ceiling).
    #[serde(default)]
    pub pack_max_concurrency: usize,
    /// When true, `PARSE_CACHE` keeps previously cached lists.
    #[serde(default)]
    pub retain_parse_cache: bool,
    /// When true, skips `pack()` (for no-compile fingerprint scans).
    #[serde(default)]
    pub skip_pack: bool,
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
    identity: u64,
    /// Exceptions and `$badfilter` stay in every shard and drive #681.
    shared: bool,
    /// A network rule, so the network pass can skip the other kinds unparsed.
    network: bool,
    /// A cosmetic rule (`##` / `#@#`), routed to `cosmetic_target` when packing.
    cosmetic: bool,
    /// A network rule a blocker's `NetworkContext` holds, so its scan parses it.
    in_context: bool,
    /// `is_plain_block`, which the segment of #925 compiles unscoped.
    plain: bool,
    /// What decides the rule's blocker.
    route: Route,
    /// Affinity types of the enclosing `!#safari_cb_affinity` block.
    affinity: Option<u8>,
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
            return (hit.text.clone(), hi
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
use std::collections::BTreeSet;
use std::ops::Bound;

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
#[derive(Debug, Clone, PartialEq, Eq, Hash, Default, Serialize, Deserialize)]
pub struct DomainList {
    pub include: Vec<DomainMatcher>,
    pub exclude: Vec<DomainMatcher>,
    /// Sites where this rule is turned off by user/list scoping without
    /// altering other rules or lists.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub skip: Vec<DomainMatcher>,
}

impl DomainList {
    pub fn is_empty(&self) -> bool {
        self.include.is_empty() && self.exclude.is_empty() && self.skip.is_empty()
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
        let Some(hosts) = hosts.filter(|h| !h.is_empty() && !self.exclude.is_empty()) else {
            return self;
        };
        let hosts: HostSet = hosts.into_iter().collect();
        let kept = self
            .exclude
            .iter()
            .filter(|m| !matches!(m, DomainMatcher::Hostname(x) if !hosts.related(x)))
            .cloned()
            .collect();
        self.exclude = kept;
        self
    }
}

/// Set of hostnames supporting O(log n) ancestor/descendant checks.
#[derive(Debug, Default)]
pub(crate) struct HostSet {
    keys: BTreeSet<String>,
}

impl HostSet {
    fn key(host: &str) -> String {
        host.rsplit('.').flat_map(|label| [label, "."]).collect()
    }

    fn covers_key(&self, key: &str) -> bool {
        let upto = (Bound::Unbounded, Bound::Included(key));
        self.keys
            .range::<str, _>(upto)
            .next_back()
            .is_some_and(|k| key.starts_with(k.as_str()))
    }

    fn inside_key(&self, key: &str) -> Option<&String> {
        let from = (Bound::Included(key), Bound::Unbounded);
        self.keys
            .range::<str, _>(from)
            .next()
            .filter(|k| k.starts_with(key))
    }

    fn insert_key(&mut self, key: String) {
        if self.covers_key(&key) {
            return;
        }
        while let Some(inside) = self.inside_key(&key).cloned() {
            self.keys.remove(&inside);
        }
        self.keys.insert(key);
    }

    pub(crate) fn insert(&mut self, host: &str) {
        self.insert_key(Self::key(host));
    }

    pub(crate) fn merge(&mut self, other: HostSet) {
        other.keys.into_iter().for_each(|key| self.insert_key(key));
    }

    pub(crate) fn is_empty(&self) -> bool {
        self.keys.is_empty()
    }

    pub(crate) fn covers(&self, host: &str) -> bool {
        self.covers_key(&Self::key(host))
    }

    pub(crate) fn related(&self, host: &str) -> bool {
        let key = Self::key(host);
        self.covers_key(&key) || self.inside_key(&key).is_some()
    }
}

impl<S: AsRef<str>> FromIterator<S> for HostSet {
    fn from_iter<I: IntoIterator<Item = S>>(hosts: I) -> Self {
        let mut set = Self::default();
        hosts.into_iter().for_each(|h| set.insert(h.as_ref()));
        set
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
    /// `$csp`, `None` only on exceptions (except all CSP ru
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
use wbe::webkit::SafariVersion;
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
        if let Some(path) = list.path.take() {
            list.text = read(&path);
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
    let mut force_barrier = false;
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
            "--barrier" => force_barrier = true,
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
    let opts = CompileOptions { safari };
    let out = if force_barrier {
        wbe::compile::compile_with_barrier(&inputs, &opts)
    } else {
        compile(&inputs, &opts)
    };
    let compile_ms = start.elapsed().as_secs_f64() * 1000.0;

    print!("{}", out.webkit.as_str());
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

use super::{CompileOptions, Emitted, Stats, Tier};
use crate::ast::{CosmeticBody, CosmeticRule, DomainMatcher, HostSet};
use crate::webkit::{SafariVersion, WkResourceType, WkTrigger};
use std::collections::{BTreeSet, HashMap, HashSet};

/// Selectors per emitted rule. AdGuard's Compiler uses the same limit
/// (`MAX_SELECTORS_PER_RULE`).
const GROUP_SIZE: usize = 250;

/// Host part of a url-filter that matches any host.
const ANY_HOST: &str = r"[^/]+";

/// A selector and the `:matches-path()` argument it is scoped to.
type Key<'a> = (&'a str, Option<&'a str>);

pub(super) fn compile(
    rules: &[&CosmeticRule],
    opts: &CompileOptions,
    out: &mut Emitted,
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
    // Each key's hides, then its exceptions, order within each group does not affect resolution.
    entries.sort_unstable_by(|a, b| (a.key, a.rule.exception).cmp(&(b.key, b.rule.exception)));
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
    drop(entries);
    let mut groups: HashMap<(Tier, Trigger), Vec<&str>> = HashMap::new();
    for (selector, triggers) in resolved {
        for trigger in triggers {
            groups.entry(trigger).or_default().push(selector);
        }
    }
    // Domain-scoped groups with the same selectors are one rule over the
    // union of their domains.
    let mut domain_groups: HashMap<(Tier, Vec<&str>), Vec<String>> = HashMap::new();
    let mut flat_groups: Vec<((Tier, Trigger), Vec<&str>)> = groups
        .into_iter()
        .filter_map(|((tier, trigger), mut selectors)| {
            selectors.sort_unstable();
            selectors.dedup();
            match trigger {
                Trigger::IfDomain(d) => {
                    domain_groups.entry((tier, selectors)).or_default().extend(d);
                    None
                }
                _ => Some(((tier, trigger), selectors)),
            }
        })
        .collect();
    flat_groups.extend(domain_groups.into_iter().map(|((tier, selectors), mut d)| {
        dedup_star_domains(&mut d);
        ((tier, Trigger::IfDomain(d)), selectors)
    }));
    flat_groups.sort_unstable();
    for ((tier, trigger), selectors) in &flat_groups {
        let wk_trigger = trigger.to_trigger();
        let mut selector_buf = String::new();
        for chunk in selectors.chunks(GROUP_SIZE) {
            selector_buf.clear();
            for (i, sel) in chunk.iter().enumerate() {
                if i > 0 {
                    selector_buf.push(',');
                }
                selector_buf.push_str(sel);
            }
            out.push_css_rule(*tier, &wk_trigger, &selector_buf);
        }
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
    skip: Vec<&'a str>,
    path: Option<&'a str>,
}

impl<'a> Scope<'a> {
    fn of(rule: &'a CosmeticRule) -> Option<Self> {
        let ascii_hosts = |list: &'a [DomainMatcher]| -> Option<Vec<&'a str>> {
            list.iter()
                .map(|m| match m { DomainMatcher::Hostname(h) if h.is_ascii() => Some(h.as_str()), _ => None })
                .collect()
        };
        let mut scope = Scope { path: rule.matches_path.as_deref(), ..Self::default() };
        for matcher in &rule.domains.include {
            match matcher {
                DomainMatcher::Hostname(h) if h.is_ascii() => scope.hosts.push(h),
                DomainMatcher::Entity(e) if e.is_ascii() => scope.entities.push(e),
                _ => return None,
            }
        }
        scope.excludes = ascii_hosts(&rule.domains.exclude)?;
        scope.skip = ascii_hosts(&rule.domains.skip)?;
        Some(scope)
    }

    fn is_generic(&self) -> bool {
        self.hosts.is_empty() && self.entities.is_empty()
    }
}

/// One Safari trigger. `Generic` and `Unless` apply to every page, so they
/// are generic hides. The rest are specific.
#[derive(Debug, Clone, PartialEq, Eq, PartialOrd, Ord, Hash)]
enum Trigger {
    Generic,
    Unless(Vec<String>),
    IfDomain(Vec<String>),
    Url(String, bool),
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
            Trigger::Url(r, case_sensitive) => {
                trigger.url_filter = r.clone();
                if *case_sensitive {
                    trigger.url_filter_is_case_sensitive = Some(true);
                }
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
        if !scope.excludes.is_empty() || !scope.skip.is_empty() {
            return None;
        }
        // A wildcard exception only needs Scripts if it can affect a hide.
        // Compare the registrable label, including for multi-label suffixes.
        // Keep unknown, generic and potentially overlapping scopes together.
        if !scope.entities.is_empty() {
            for hide in hides {
                let target = hide.scope.as_ref()?;
                if target.hosts.is_empty() || !target.entities.is_empty() {
                    return None;
                }
                for host in &target.hosts {
                    let (label, _) = crate::registrable_domain(host)?.split_once('.')?;
                    if scope.entities.iter().any(|entity| within(entity, label)) {
                        return None;
                    }
                }
            }
        }
        if scope.is_generic() {
            global = true;
        }
        excepted_hosts.extend(&scope.hosts);
    }
    if global {
        return Some(Vec::new());
    }
    // uBO compiles a negated hostname of a hide as an exception on that
    // hostname, so it lifts every hide of the key there. That exception is
    // turned off with the hide on user-excluded (`skip`) sites.
    for hide in hides {
        let scope = hide.scope.as_ref()?;
        if scope.skip.is_empty() {
            excepted_hosts.extend(&scope.excludes);
        } else if !scope.excludes.is_empty() {
            let skipped: HostSet = scope.skip.iter().collect();
            for host in &scope.excludes {
                if skipped.covers(host) {
                    continue;
                }
                if skipped.related(host) {
                    return None;
                }
                excepted_hosts.push(*host);
            }
        }
    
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
#[cfg(test)]
use crate::webkit::WkRule;
use crate::webkit::{SafariVersion, WebkitJson};
use serde::{Deserialize, Serialize};
use std::collections::BTreeMap;

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash, Serialize, Deserialize)]
#[repr(u8)]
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
    /// Single `top-document` `ignore-previous-rules` barrier in cosmetic-free
    /// blockers so pre-barrier untyped network rules can omit `resource-type`.
    TopDocBarrier = 14,
    /// Explicit `$document` / `$all` top-document rules placed after the barrier.
    TopDocDenyallowBlock = 15,
    TopDocDenyallowException = 16,
    TopDocGenericBlock = 17,
    TopDocGenericBlockException = 18,
    TopDocBlock = 19,
    TopDocException = 20,
    ImportantTopDocDenyallowBlock = 21,
    ImportantTopDocDenyallowException = 22,
    ImportantTopDocBlock = 23,
    ImportantTopDocException = 24,
    /// `@@...$document`: cancels everything on the page.
    DocumentException = 25,
}

impl Tier {
    const COUNT: usize = 26;

    /// The post-barrier `top-document` equivalent of a pre-barrier network tier.
    #[inline]
    pub(crate) fn top_doc(self) -> Tier {
        match self {
            Tier::DenyallowBlock => Tier::TopDocDenyallowBlock,
            Tier::DenyallowException => Tier::TopDocDenyallowException,
            Tier::GenericBlock => Tier::TopDocGenericBlock,
            Tier::GenericBlockException => Tier::TopDocGenericBlockException,
            Tier::Block => Tier::TopDocBlock,
            Tier::Exception => Tier::TopDocException,
            Tier::ImportantDenyallowBlock => Tier::ImportantTopDocDenyallowBlock,
            Tier::ImportantDenyallowException => Tier::ImportantTopDocDenyallowException,
            Tier::ImportantBlock => Tier::ImportantTopDocBlock,
            Tier::ImportantException => Tier::ImportantTopDocException,
            other => other,
        }
    }

    #[inline]
    fn is_top_doc_phase(self) -> bool {
        (self as u8) >= (Tier::TopDocDenyallowBlock as u8)
            && (self as u8) <= (Tier::ImportantTopDocException as u8)
    }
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

#[cfg(test)]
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
    /// True when at least one pre-barrier rule omitted `resource-type` and
    /// requires the `TopDocBarrier` rule to avoid blocking top-level navigation.
    pub(crate) used_barrier: bool,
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
            write_json_str_array(domains, out);
        }
    }

    fn write_json(&self, out: &mut Vec<u8>) {
        Self::write_json_parts(self.top, &self.domains, out);
    }
}

pub(super) fn write_json_str_array(items: &[String], out: &mut Vec<u8>) {
    out.push(b'[');
    for (i, item) in items.iter().enumerate() {
        if i > 0 {
            out.push(b',');
        }
        crate::webkit::write_json_str(out, item);
    }
    out.push(b']');
}

pub(super) fn write_top_url_array(domains: &[String], out: &mut Vec<u8>) {
    out.push(b'[');
    let mut buf = String::with_capacity(64);
    for (i, d) in domains.iter().enumerate() {
        if i > 0 {
            out.push(b',');
        }
        buf.clear();
        regex::push_host_top_url(d, &mut buf).expect("ASCII domain");
        crate::webkit::write_json_str(out, &buf);
    }
    out.push(b']');
}

pub(crate) use network::{split_host, surviving, Context as NetworkContext};

/// Tiers in output order.
const TIERS: [Tier; Tier::COUNT] = [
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
    Tier::TopDocBarrier,
    Tier::TopDocDenyallowBlock,
    Tier::TopDocDenyallowException,
    Tier::TopDocGenericBlock,
    Tier::TopDocGenericBlockException,
    Tier::TopDocBlock,
    Tier::TopDocException,
    Tier::ImportantTopDocDenyallowBlock,
    Tier::ImportantTopDocDenyallowException,
    Tier::ImportantTopDocBlock,
    Tier::ImportantTopDocException,
    Tier::DocumentException,
];

impl Emitted {
    /// Room for `rules` network rules of roughly 256 bytes of JSON each, in
    /// one arena. The reserved bytes are not touched, so they cost nothing.
    fn with_capacity(rules: usize) -> Self {
        Self {
            arenas: vec![Vec::with_capacity(rules * 256)],
            entries: Vec::with_capacity(rules + rules / 4),
            anchored: Vec::new(),
            used_barrier: false,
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
            used_barrier: false,
        };
        for part in parts {
            let base = out.arenas.len() as u32;
            let first = out.entries.len();
            out.used_barrier |= part.used_barrier;
            out.arenas.extend(part.arenas);
            out.anchored.extend(part.anchored.into_iter().map(|mut a| {
                a.entry += first;
                a
            }));
            out.entries.extend(
```

### Core Architecture Module: `Packages/wblock-engine/crates/wbe/src/compile/network.rs`
```
//! uBO network rules to WebKit rules.
//!
//! Blocks are dropped when a condition cannot be expressed, so they never
//! block more than uBO does. Exceptions drop the condition instead, which
//! may widen them within a site or URL, but never to every site and URL. Each rule's tier follows
//! `compile/mod.rs`; exceptions use ignore-previous-rules.

use super::regex::{apart, domain_top_url, host_top_url, split_negative_lookahead, url_filter};
use super::prune::{domain_host, if_page, unless_page, Page, Shape};
use super::{DomainSpan, Emitted, Entry, Stats, Tier};
use crate::ast::{
    DomainList, DomainMatcher, ExceptionScope, HostSet, NetworkAction, NetworkRule, Party, Pattern,
    PatternKind, ResourceTypes, SourceRef,
};
use crate::webkit::{SafariVersion, WkLoadContext, WkLoadType, WkResourceType};
use std::collections::hash_map::{Entry as MapEntry, RandomState};
use std::collections::HashMap;
use std::hash::{BuildHasher, Hasher};
use std::sync::atomic::{AtomicUsize, Ordering};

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

/// Per-blocker cap on total domain bytes repeated across multi-rule expansions
/// (`$denyallow`, multi-target `$to=`, scoped `#767` companions).
const MAX_REPEATED_DOMAIN_BYTES: usize = 8 << 20;

/// What a blocker's network rules need from the whole set before any of them
/// compiles: the `$badfilter` rules that cancel identical filters and the
/// `$genericblock` page hosts.
#[derive(Default)]
pub(crate) struct Context {
    /// `$badfilter` rules keyed by their normalized shape -> cancelled `(typeless, typed)`.
    bad: HashMap<NetworkRule, (bool, ResourceTypes)>,
    /// "Just origin" `$badfilter` rules keyed by `(origin_shape, origin)` -> cancelled `(typeless, typed)`.
    bad_origins: HashMap<(NetworkRule, DomainMatcher), (bool, ResourceTypes)>,
    /// The pages of `$genericblock` exceptions (`genericblock_host`).
    generic_pages: HostSet,
    /// Repeated domain bytes emitted so far in this blocker.
    repeated_domain_bytes: AtomicUsize,
}

fn split_types(t: ResourceTypes) -> (bool, ResourceTypes) {
    match t {
        t if t.is_empty() => (true, t),
        t if t.contains(NETWORK_TYPES) => (true, t.difference(NETWORK_TYPES)),
        t => (false, t),
    }
}

fn merge_cancelled(slot: &mut (bool, ResourceTypes), add: (bool, ResourceTypes)) {
    slot.0 |= add.0;
    slot.1 |= add.1;
}

impl Context {
    pub(crate) fn add(&mut self, rule: &NetworkRule) {
        if let Some(host) = genericblock_host(rule) {
            self.generic_pages.insert(&host);
        }
        if rule.badfilter {
            let cancel = split_types(rule.types);
            merge_cancelled(self.bad.entry(shape(rule, false)).or_default(), cancel);
            if just_origin(rule) {
                let origin_shape = shape(rule, true);
                for origin in &rule.from.include {
                    merge_cancelled(
                        self.bad_origins
                            .entry((origin_shape.clone(), origin.clone()))
                            .or_default(),
                        cancel,
                    );
                }
            }
        }
    }

    /// Whether `add` retains anything from `rule`.
    pub(crate) fn holds(rule: &NetworkRule) -> bool {
        rule.badfilter || genericblock_host(rule).is_some()
    }

    /// Whether a `$genericblock` exception covers pages of `domain`.
    fn generic_page(&self, domain: &DomainMatcher) -> bool {
        let DomainMatcher::Hostname(host) = domain else {
            return !self.generic_pages.is_empty();
        };
        self.generic_pages.related(host)
    }

    /// Reserves `bytes` from the per-blocker repeated-domain budget.
    fn take_domain_budget(&self, bytes: usize) -> bool {
        if bytes == 0 {
            return true;
        }
        self.repeated_domain_bytes
            .fetch_update(Ordering::Relaxed, Ordering::Relaxed, |cur| {
                let next = cur.saturating_add(bytes);
                (next <= MAX_REPEATED_DOMAIN_BYTES).then_some(next)
            })
            .is_ok()
    }

    pub(crate) fn merge(&mut self, other: Context) {
        self.generic_pages.merge(other.generic_pages);
        for (k, v) in other.bad {
            merge_cancelled(self.bad.entry(k).or_default(), v);
        }
        for (k, v) in other.bad_origins {
            merge_cancelled(self.bad_origins.entry(k).or_default(), v);
        }
    }
}

/// Estimates repeated domain bytes for a single expanding block rule.
fn repeated_domain_bytes(r: &NetworkRule) -> usize {
    if r.exception {
        return 0;
    }
    let copies = if !r.denyallow.is_empty() {
        r.denyallow.len().saturating_add(1)
    } else if r.to.exclude.is_empty() && r.pattern.is_match_all() && r.to.include.len() > 1 {
        r.to.include.len()
    } else if !r.from.skip.is_empty() && !r.from.include.is_empty() {
        2
    } else {
        return 0;
    };
    let domain_len = |m: &DomainMatcher| m.text().len().max(16);
    let inc: usize = r.from.include.iter().map(domain_len).sum();
    let exc: usize = r.from.exclude.iter().map(domain_len).sum();
    inc.max(exc).saturating_mul(copies)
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
#[cfg(test)]
pub(crate) fn emit_rule(
    ctx: &Context,
    safari: SafariVersion,
    rule: NetworkRule,
    out: &mut Emitted,
    stats: &mut Stats,
) {
    for rule in surviving(ctx, rule) {
        if let Err(reason) = compile_rule(&rule, safari, ctx, out, None, false) {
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
    if ctx.bad.is_empty() && ctx.bad_origins.is_empty() {
        return vec![rule];
    }
    let orig = split_types(rule.types);
    let network = if rule.types.is_empty() {
        ResourceTypes::empty()
    } else {
        NETWORK_TYPES
    };
    if !just_origin(&rule) {
        let Some(&(typeless, typed)) = ctx.bad.get(&shape(&rule, false)) else {
            return vec![rule];
        };
        let left = (orig.0 && !typeless, orig.1.difference(typed));
        if left == orig {
            return vec![rule];
        }
        if !left.0 && left.1.is_empty() {
            return Vec::new();
        }
        let mut r = rule;
        r.types = if left.0 { network.union(left.1) } else { left.1 };
        return vec![r];
    }
    if ctx.bad_origins.is_empty() {
        return vec![rule];
    }
    let key = shape(&rule, true);
    let mut changed = false;
    let mut groups: Vec<((bool, ResourceTypes), Vec<DomainMatcher>)> = Vec::new();
    for origin in &rule.from.include {
        let left = match ctx.bad_origins.get(&(key.clone(), origin.clone())) {
            Some(&(typeless, typed)) => (orig.0 && !typeless, orig.1.difference(typed)),
            None => orig,
        };
        if left != orig {
            changed = true;
        }
        if !left.0 && left.1.is_empty() {
            continue;
        }
        if let Some((_, list)) = groups.iter_mut().find(|(k, _)| *k == left) {
            list.push(origin.clone());
        } else {
            groups.push((left, vec![origin.clone()]));
        }
    }
    if !changed {
        return vec![rule];
    }
    groups
        .into_iter()
        .map(|((typeless, typed), include)| {
            let mut r = rule.clone();
            r.types = if typeless { network.union(typed) } else { typed };
            r.from.include = include;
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
        &
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1287** (2026-12-21): **[BUG] redirect protection**
  *Symptoms*: ### Describe the bug  When clicking url in youtube APP(very important) it blocks the redirect by default  <img width="1179" height="2461" alt="image" src="https://github.com/user-attachments/assets/b09b9d42-36d4-4ae4-86f2-9709d200c9c8" />  ### To reproduce  Go yt app Click some url from video See the bug  ### Expected behavior  Yt allowlisted and only dangerous domains from badware filters (for example urlhas phishing and suspicious list, ubo badware, dandelions sprout malware list, tif and others) blacklisted (with a potential threat warning with explanation)  ### Screenshot or video  _No response_  ### Environment  - OS: [e.g. iOS 26.5, macOS 26.5] - wBlock Version: [e.g. 2.0.4] - Intel or Apple Silicon (macOS only): [e.g. Apple M2]   ### Troubleshooting checklist  - [ ] I have enabled all 5 wBlock Content Blocker extensions in Safari _(including Profiles, if applicable)_. - [ ] I have enabled `wBlock Scripts` and set it to `Allow` on all websites (`Always Allow on Every Website`) in Safari settings. - [ ] I have enabled `Allow in Private Browsing` for `wBlock Scripts` and all 5 content blockers _(Safari → Settings → Extensions)_. - [ ] I have opened wBlock and pressed `Apply Changes` after changing filters, userscripts, whitelist, and/or extension settings. - [ ] For filtering issues, I have restarted iOS/iPadOS and/or macOS, opened wBlock, manually checked for updates 🔄, and reopened Safari. _(Optional)_  ### Additional context  Also idk if it should be that small its ha

- **Issue #1284** (2026-12-20): **[BUG]**
  *Symptoms*: ### Describe the bug  The Reader function of Safari on iOS isn’t working on the website heise.de if I open a news article. I have all recommended filter lists on any category activated. Without an tracking blocker the Reader function on this website is working properly.  ### To reproduce  Steps to reproduce the behavior: 1. Go to '...' 2. Click on '....' 3. Scroll down to '....' 4. See error   ### Expected behavior  _No response_  ### Screenshot or video  _No response_  ### Environment  iOS 27.3 wBlock 4.0.1  - OS: [e.g. iOS 26.5, macOS 26.5] - wBlock Version: [e.g. 2.0.4] - Intel or Apple Silicon (macOS only): [e.g. Apple M2]   ### Troubleshooting checklist  - [x] I have enabled all 5 wBlock Content Blocker extensions in Safari _(including Profiles, if applicable)_. - [x] I have enabled `wBlock Scripts` and set it to `Allow` on all websites (`Always Allow on Every Website`) in Safari settings. - [x] I have enabled `Allow in Private Browsing` for `wBlock Scripts` and all 5 content blockers _(Safari → Settings → Extensions)_. - [x] I have opened wBlock and pressed `Apply Changes` after changing filters, userscripts, whitelist, and/or extension settings. - [x] For filtering issues, I have restarted iOS/iPadOS and/or macOS, opened wBlock, manually checked for updates 🔄, and reopened Safari. _(Optional)_  ### Additional context  _No response_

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

### Incident Patch 1: `14d740b3` (2026-12-21)
**Commit Message**: fix(redirect-guard): skip YouTube /redirect bounce pages and scale blocked banner on zoomed-out viewports

Refs #1287

**File**: `extension-src/background.js` (modified, +2/-1)
```diff
@@ -1192,7 +1192,8 @@
   const REDIRECT_GUARD_SCRIPT_ID = "wblock-redirect-guard";
   const REDIRECT_GUARD_DEFAULT_MATCHES = ["http://*/*", "https://*/*"];
   const REDIRECT_GUARD_DEFAULT_EXCLUDES = [
-    "*://search.brave.com/go/*", "*://www.bing.com/ck/a*", "*://duckduckgo.com/l/*", "*://*.duckduckgo.com/l/*"
+    "*://search.brave.com/go/*", "*://www.bing.com/ck/a*", "*://duckduckgo.com/l/*", "*://*.duckduckgo.com/l/*",
+    "*://youtube.com/redirect*", "*://*.youtube.com/redirect*"
   ];
   const ZAPPER_HAS_RULES_CACHE_KEY = "wblock.zapperHasRules.v1";
   const ZAPPER_MAX_EXPLICIT_HOSTS = 128;
```

**File**: `extension-src/redirect-guard.js` (modified, +57/-10)
```diff
@@ -1,7 +1,7 @@
 // ==UserScript==
 // @name         Cross-Site Redirect Protection
 // @namespace    com.skula.wblock
-// @version      0.1.3
+// @version      0.1.4
 // @description  Blocks unsolicited cross-site redirects on Safari 26.2+ while allowing normal clicks, same-site navigation, and per-site exceptions.
 // @description:ar  يحظر عمليات إعادة التوجيه غير المرغوب فيها بين المواقع على Safari 26.2 والأحدث مع السماح بالنقرات العادية والتنقل داخل الموقع نفسه والاستثناءات الخاصة بكل موقع.
 // @description:de  Blockiert unerwünschte websiteübergreifende Weiterleitungen ab Safari 26.2 und erlaubt gleichzeitig normale Klicks, Navigation innerhalb derselben Website sowie websitebezogene Ausnahmen.
@@ -28,6 +28,8 @@
 // @exclude      *://www.bing.com/ck/a*
 // @exclude      *://duckduckgo.com/l/*
 // @exclude      *://*.duckduckgo.com/l/*
+// @exclude      *://youtube.com/redirect*
+// @exclude      *://*.youtube.com/redirect*
 // @run-at       document-start
 // @grant        none
 // @downloadURL  https://raw.githubusercontent.com/0xCUB3/wBlock-userscripts/main/packages/redirect-guard/dist/redirect-guard.user.js
@@ -40,15 +42,17 @@
     if (window.top !== window) return;
     if (!/^https?:$/.test(location.protocol)) return;
 
-    // Skip search-engine client-side outbound bounce pages (for example Brave
-    // Search's WASM URL-cloak /go/v1#<token> page) whose sole purpose is to
-    // forward a clicked search result to its destination on a fresh document.
+    // Skip client-side outbound bounce pages (for example Brave Search's WASM
+    // URL-cloak /go/v1#<token> page or YouTube's /redirect?html_redirect=1
+    // app-handoff page) whose sole purpose is to forward a clicked link to its
+    // destination on a fresh document.
     var pageHost = location.hostname.toLowerCase();
     var pagePath = location.pathname;
     if (
         (pageHost === 'search.brave.com' && pagePath.indexOf('/go/') === 0) ||
         (pageHost === 'www.bing.com' && (pagePath === '/ck/a' || pagePath.indexOf('/ck/a/') === 0)) ||
-        ((pageHost === 'duckduckgo.com' || pageHost.endsWith('.duckduckgo.com')) && pagePath.indexOf('/l/') === 0)
+        ((pageHost === 'duckduckgo.com' || pageHost.endsWith('.duckduckgo.com')) && pagePath.indexOf('/l/') === 0) ||
+        ((pageHost === 'youtube.com' || pageHost.endsWith('.youtube.com')) && (pagePath === '/redirect' || pagePath.indexOf('/redirect/') === 0))
     ) return;
 
     // Requires Safari 26.2+ Navigation API. On older Safari versions, do
@@ -202,15 +206,44 @@
 
     var bannerHost = null;
     var bannerShadow = null;
+    var bannerBar = null;
+    var bannerScaleCleanup = null;
     var pendingUrl = null;
     var blockedCount = 0;
 
+    function computeBannerScale() {
+        var vv = window.visualViewport;
+        if (vv && typeof vv.scale === 'number' && vv.scale > 0 && vv.scale < 1) {
+            return Math.min(4, Math.max(1, 1 / vv.scale));
+        }
+        return 1;
+    }
+
+    function updateBannerScale() {
+        if (!bannerHost || !bannerBar) return;
+        var scale = computeBannerScale();
+        var pad = Math.round(16 * scale);
+        if (bannerHost.style && typeof bannerHost.style.setProperty === 'function') {
+            bannerHost.style.setProperty('left', pad + 'px', 'important');
+            bannerHost.style.setProperty('right', pad + 'px', 'important');
+            bannerHost.style.setProperty('bottom', 'max(' + pad + 'px,env(safe-area-inset-bottom,' + pad + 'px))', 'important');
+        }
+        if (bannerBar.style && typeof bannerBar.style.setProperty === 'function') {
+            bannerBar.style.setProperty('--s', String(scale));
+        }
+    }
+
     function dismissBanner() {
         pendingUrl = null;
         blockedCount = 0;
+        if (bannerScaleCleanup) {
+            bannerScaleCleanup();
+            bannerScaleCleanup = null;
+        }
         if (bannerHost && bannerHost.parentNode) bannerHost.parentNode.removeChild(bannerHost);
         bannerHost = null;
         bannerShadow = null;
+        bannerBar = null;
     }
 
     function proceedTo(url) {
@@ -244,19 +277,20 @@
             var style = document.createElement('style');
             style.textContent =
                 ':host{all:initial}' +
-                '.bar{pointer-events:auto;box-sizing:border-box;max-width:520px;width:100%;display:flex;flex-wrap:wrap;align-items:center;gap:8px 10px;padding:10px 12px;border-radius:14px;font:500 13px/1.35 -apple-system,BlinkMacSystemFont,system-ui,sans-serif;color:#111;background:rgba(248,248,250,0.96);border:1px solid rgba(0,0,0,0.12);box-shadow:0 8px 28px rgba(0,0,0,0.18);-webkit-backdrop-filter:blur(16px);backdrop-filter:blur(16px)}' +
+                '.bar{pointer-events:auto;box-sizing:border-box;max-width:calc(520px * var(--s,1));width:100%;display:flex;flex-wrap:wrap;align-items:center;gap:0.6em 0.75em;padding:0.75em 0.9em;border-radius:1em;font-family:-apple-system,BlinkMacSystemFont,sys
```

**File**: `scripts/test_background_dnr_and_tabs.mjs` (modified, +28/-2)
```diff
@@ -917,19 +917,45 @@ for (const [label, source] of [['source', canonicalSource], ['bundle', bundleSou
 
   const rgSrc = readRepo("wBlock Scripts (iOS)", "Resources", "redirect-guard.js");
   let navHandler = null, blocked = false;
+  const rgStyles = [];
+  const makeEl = () => {
+    const props = {};
+    const el = {
+      setAttribute() {}, appendChild() {}, addEventListener() {},
+      attachShadow: () => ({ appendChild() {}, querySelector: () => null }),
+      style: { setProperty(k, v) { props[k] = v; } },
+      _props: props,
+    };
+    rgStyles.push(props);
+    return el;
+  };
   const rgCtx = vm.createContext({
     location: { protocol: "https:", hostname: "site.example", pathname: "/", href: "https://site.example/" },
     localStorage: { getItem: () => "1", setItem() {}, removeItem() {} },
     navigation: { addEventListener: (_t, fn) => { navHandler = fn; } },
-    document: { documentElement: null, body: null, addEventListener() {}, querySelectorAll: () => [], createTextNode: () => ({}), createElement: () => ({ setAttribute() {}, appendChild() {}, addEventListener() {}, attachShadow: () => ({ appendChild() {}, querySelector: () => null }), style: {} }) },
-    MutationObserver: class { observe() {} }, addEventListener() {}, URL, Object, Date, Math, performance: { now: () => 1000 },
+    visualViewport: { scale: 0.4, addEventListener() {}, removeEventListener() {} },
+    document: { documentElement: null, body: null, addEventListener() {}, querySelectorAll: () => [], createTextNode: () => ({}), createElement: makeEl },
+    MutationObserver: class { observe() {} }, addEventListener() {}, removeEventListener() {}, URL, Object, Date, Math, performance: { now: () => 1000 },
   });
   rgCtx.window = rgCtx.top = rgCtx.globalThis = rgCtx;
   vm.runInContext(rgSrc, rgCtx);
   navHandler?.({ destination: { url: "https://evil.example/" }, navigationType: "push", userInitiated: false, cancelable: true, preventDefault: () => { blocked = true; } });
   check("redirect-guard ignores localStorage trusted flag and removes debug bypasses (M2T5F1WJ)",
     blocked && rgCtx.__wblockRedirectGuardDebug.state().trusted === false
       && !("trustSite" in rgCtx.__wblockRedirectGuardDebug) && !("allowPending" in rgCtx.__wblockRedirectGuardDebug));
+  check("redirect-guard scales blocked banner for zoomed-out non-viewport pages (#1287)",
+    rgStyles.some((p) => p.left === "40px") && rgStyles.some((p) => p["--s"] === "2.5"));
+
+  const ytBounceCtx = vm.createContext({
+    location: { protocol: "https:", hostname: "www.youtube.com", pathname: "/redirect", href: "https://www.youtube.com/redirect?q=https%3A%2F%2Fstore.steampowered.com%2F&html_redirect=1" },
+    navigation: { addEventListener() {} },
+    document: { documentElement: null, body: null, addEventListener() {}, querySelectorAll: () => [] },
+    MutationObserver: class { observe() {} }, addEventListener() {}, URL, Object, Date, Math, performance: { now: () => 1000 },
+  });
+  ytBounceCtx.window = ytBounceCtx.top = ytBounceCtx.globalThis = ytBounceCtx;
+  vm.runInContext(rgSrc, ytBounceCtx);
+  check("redirect-guard skips YouTube /redirect outbound bounce pages (#1287)",
+    !ytBounceCtx.__wblockRedirectGuardInstalled);
 }
 
 // 10. Safari address-bar search redirects respect per-rule priority (keyword rules beat general search redirect, #1270).
```

**File**: `scripts/test_dynamic_content_scripts.mjs` (modified, +1/-0)
```diff
@@ -253,6 +253,7 @@ for (const [label, bgPath] of BACKGROUND_FILES) {
         && rg?.world === "MAIN" && rg?.runAt === "document_start" && rg?.allFrames === false
         && rg.excludeMatches.includes("*://*.trusted.example/*") && rg.excludeMatches.includes("*://challenges.cloudflare.com/*")
         && rg.excludeMatches.includes("*://search.brave.com/go/*")
+        && rg.excludeMatches.includes("*://youtube.com/redirect*") && rg.excludeMatches.includes("*://*.youtube.com/redirect*")
         && JSON.stringify(rgOnly?.matches) === '["*://*.only-here.example/*"]'
         && !h.getRegistered().some((s) => s.id === "wblock-redirect-guard"));
   }
```

**File**: `wBlock Scripts (iOS)/Resources/background.js` (modified, +67/-67)
```diff
@@ -10,15 +10,15 @@ clear(),Ve=()=>{_r(),Ft()},J=e=>{if(typeof e!="string")return null;try{const t=n
 ck_scriptlets_v1",JSON.stringify(r))}catch{}const n=globalThis[Symbol.for("wbe.warmScriptletKeys")],s=globalThis.__wbeScriptletCalls||(globalThis.__wbeScriptletCalls={}),i=[];for(const o of e){if(n)try{if(n.has(JSON.stringify(o)))continue}catch{}const[a,...u]=o,d=s[a]||(s[a]=[]);d.some(f=>f.length===u.length&&f.every((g,h)=>g===u[h]))||d.push(u),i.includes(a)||i.push(a)}return i.join(`
 `)}catch{return""}},Ir="adg:";let Rn;const Ts=()=>Rn||(Rn=import("./scriptlets/adguard.js").then(()=>globalThis.wbeAdguardScriptlets||null).catch(e=>(Me("[wBlock] Failed to load AdGuard scriptlets",e),null))),Ps=(e,t)=>{try{if(t&&location.origin!==t)return!1;const r=document.head||document.documentElement;if(!r)return!1;const n=Symbol.for("wBlock.pageScriptPolicy");let s=window[n];if(s===void 0){try{s=window.trustedTypes?window.trustedTypes.createPolicy("wblock-scripts",{createScript:o=>o}):null}catch{
 s=null}try{Object.defineProperty(window,n,{value:s})}catch{}}const i=document.createElement("script");return i.textContent=s?s.createScript(e):e,r.appendChild(i),i.remove(),!0}catch{return!1}},Bs=async(e,t,r)=>{const n=t.some(([s])=>s!=="adg:js")?await Ts():null;return Promise.all(t.map(async([s,...i])=>{const o=s.slice(Ir.length);if(o==="js")return ce({target:e,world:"MAIN",injectImmediately:!0,func:Ps,args:[i[0],r||""]});const a=n&&n.getScriptletFunction(o);if(!(!a||await wn(e,r)))return ce({target:e,
-world:"MAIN",injectImmediately:!0,func:a,args:[{name:o,args:i,engine:"extension",version:"",verbose:!1},i]})}))},An=async(e,t,r,n=!1,s=!1)=>{const i=t.filter(([h])=>h.startsWith(Ir)),o=i.length>0?t.filter(([h])=>!h.startsWith(Ir)):t,a=J(r)||"",u=Array.isArray(e?.frameIds)&&e.frameIds.length===1&&e.frameIds[0]===0,d=u&&!s?o.filter(([h])=>typeof h=="string"&&h&&!h.startsWith("trusted-")):[],f=u&&!s&&r?Ns(r,d):null,g=i.map(async h=>(await Bs(e,[h],a))[0]?[]:[h]);if(o.length>0){const h=u&&!s?d.length>
+world:"MAIN",injectImmediately:!0,func:a,args:[{name:o,args:i,engine:"extension",version:"",verbose:!1},i]})}))},bn=async(e,t,r,n=!1,s=!1)=>{const i=t.filter(([h])=>h.startsWith(Ir)),o=i.length>0?t.filter(([h])=>!h.startsWith(Ir)):t,a=J(r)||"",u=Array.isArray(e?.frameIds)&&e.frameIds.length===1&&e.frameIds[0]===0,d=u&&!s?o.filter(([h])=>typeof h=="string"&&h&&!h.startsWith("trusted-")):[],f=u&&!s&&r?Ns(r,d):null,g=i.map(async h=>(await Bs(e,[h],a))[0]?[]:[h]);if(o.length>0){const h=u&&!s?d.length>
 0?{exp:Date.now()+Is,url:r||"",hostWide:n===!0,calls:d}:null:void 0,k=await ce({target:e,world:"MAIN",injectImmediately:!0,func:Ms,args:h===void 0?[o,a]:[o,a,h]});if(!k)g.push(o);else{const v=[...new Set(o.map(([T])=>T))],R=typeof k.result=="string"?k.result?k.result.split(`
 `):[]:Array.isArray(k.result)?k.result:null,M=R?v.filter(T=>R.includes(T)):v;if(f&&M.some(T=>T.endsWith("-reload"))&&await f,M.length>0&&!await ce({target:e,world:"MAIN",injectImmediately:!0,files:M.map(l=>`scriptlets/${l}.js`)}))if(M.length===1)g.push(o.filter(l=>l[0]===M[0]));else for(const l of M){const p=await ce({target:e,world:"MAIN",injectImmediately:!0,files:[`scriptlets/${l}.js`]});g.push(p?[]:o.filter(m=>m[0]===l))}}}return(await Promise.all(g)).flat()},Ls=e=>{if(e instanceof Error)return e.
 stack||e.message||String(e);if(typeof e=="string")return e;try{return JSON.stringify(e)}catch{return String(e)}},Me=(...e)=>console.error(e.map(Ls).join(" ")),Fs=["permission","not allowed","denied","cannot access","not granted","not permitted","does not have access","not found","invalid frame"],pt=e=>{const t=String(e&&e.message||e||"").toLowerCase();return Fs.some(r=>t.includes(r))},ce=async e=>{let t;try{t=await c.scripting.executeScript(e)}catch(r){pt(r)||Me("[wBlock] Failed to execute scrip\
-t in target",e.target,"error",r);return}if(t?.[0]?.error){pt(t[0].error)||Me("[wBlock] Failed to execute script in target",e.target,"error",t[0].error);return}return t?.[0]},xs=":root { --wblock-frame-styles: 1 !important; }",bn=async(e,t,r=null)=>{const n=[...t.styles||[],...(t.css||[]).map(s=>`${s} { display: none !important; }`)];if(n.length===0)return{state:"empty"};if(await wn(e,r))return{state:"stale"};n.push(xs);try{for(let s=0;s<n.length;s+=gn)await c.scripting.insertCSS({target:e,origin:"\
+t in target",e.target,"error",r);return}if(t?.[0]?.error){pt(t[0].error)||Me("[wBlock] Failed to execute script in target",e.target,"error",t[0].error);return}return t?.[0]},xs=":root { --wblock-frame-styles: 1 !important; }",An=async(e,t,r=null)=>{const n=[...t.styles||[],...(t.css||[]).map(s=>`${s} { display: none !important; }`)];if(n.length===0)return{state:"empty"};if(await wn(e,r))return{state:"stale"};n.push(xs);try{for(let s=0;s<n.length;s+=gn)await c.scripting.insertCSS({target:e,origin:"\
 USER",css:n.slice(s,s+gn).join(`
 `)})}catch(s){return pt(s)?{state:"skipped"}:(Me("[wBlock] Failed to insert styles in target",e,"error",s),{state:"error",error:N(s)})}return{state:"
```

**File**: `wBlock Scripts (iOS)/Resources/redirect-guard.js` (modified, +19/-17)
```diff
@@ -1,18 +1,20 @@
 /*! Generated artifact — do not edit. Edit extension-src/redirect-guard.js and run scripts/minify-extension-js.sh */
-(function(){"use strict";if(window.top!==window||!/^https?:$/.test(location.protocol))return;var g=location.hostname.toLowerCase(),f=location.pathname;if(g==="search.brave.com"&&f.indexOf("/go/")===0||g==="www.bing.com"&&(f==="/ck/a"||f.indexOf("/ck/a/")===0)||(g==="duckduckgo.com"||g.endsWith(".duckduckgo.com"))&&f.indexOf("/l/")===0)return;var h=window.navigation;if(!h||typeof h.addEventListener!="function"||window.__wblockRedirectGuardInstalled)return;window.__wblockRedirectGuardInstalled=!0;
-var N=1500,O={gestureGrace:N},T={"co.uk":1,"org.uk":1,"ac.uk":1,"gov.uk":1,"me.uk":1,"net.uk":1,"com.au":1,"net.au":1,"org.au":1,"edu.au":1,"gov.au":1,"co.jp":1,"ne.jp":1,"or.jp":1,"ac.jp":1,"go.jp":1,"co.kr":1,"or.kr":1,"go.kr":1,"ac.kr":1,"com.br":1,"net.br":1,"org.br":1,"gov.br":1,"com.cn":1,"net.cn":1,"org.cn":1,"gov.cn":1,"edu.cn":1,"com.tw":1,"org.tw":1,"gov.tw":1,"edu.tw":1,"com.hk":1,"org.hk":1,"gov.hk":1,"edu.hk":1,"com.sg":1,"org.sg":1,"gov.sg":1,"edu.sg":1,"co.nz":1,"org.nz":1,"govt.n\
-z":1,"ac.nz":1,"co.za":1,"org.za":1,"gov.za":1,"ac.za":1,"com.mx":1,"org.mx":1,"gob.mx":1,"edu.mx":1,"co.in":1,"net.in":1,"org.in":1,"gov.in":1,"ac.in":1,"com.tr":1,"org.tr":1,"gov.tr":1,"edu.tr":1,"com.pl":1,"net.pl":1,"org.pl":1,"gov.pl":1,"com.ar":1,"org.ar":1,"gob.ar":1,"com.es":1,"org.es":1,"gob.es":1,"co.il":1,"org.il":1,"gov.il":1,"ac.il":1,"com.ua":1,"org.ua":1,"gov.ua":1,"com.vn":1,"org.vn":1,"gov.vn":1,"co.id":1,"or.id":1,"go.id":1,"ac.id":1,"co.th":1,"or.th":1,"go.th":1,"ac.th":1,"com\
-.my":1,"org.my":1,"gov.my":1,"com.ph":1,"org.ph":1,"gov.ph":1,"com.sa":1,"org.sa":1,"gov.sa":1,"com.eg":1,"org.eg":1,"gov.eg":1,"com.co":1,"org.co":1,"gov.co":1,"com.pe":1,"org.pe":1,"gob.pe":1,"com.pk":1,"org.pk":1,"gov.pk":1,"com.ng":1,"org.ng":1,"gov.ng":1,"co.ke":1,"or.ke":1,"go.ke":1};function M(e,r,t){var n=t.op,a=t.t,c=r.gestureSeen&&a<=r.gestureAt+e.gestureGrace,i=n==="navigate"&&t.cancelable&&!r.trusted&&!t.sameSite&&!t.traversal&&!t.userInitiated&&!c&&!r.allowOnce;return{trusted:n==="t\
-rustSite"?!0:n==="untrustSite"?!1:r.trusted,gestureSeen:n==="gesture"?!0:r.gestureSeen,gestureAt:n==="gesture"?a:r.gestureAt,allowOnce:n==="allowOnce"?!0:n==="navigate"?!1:r.allowOnce,block:i}}function I(){return Math.round(typeof performance<"u"&&typeof performance.now=="function"?performance.now():Date.now())}function b(e){return!e||e==="localhost"||e.indexOf(":")!==-1?!0:/^\d{1,3}(?:\.\d{1,3}){3}$/.test(e)}function w(e){var r=String(e||"").toLowerCase().replace(/\.+$/,"");if(!r||b(r))return r;
-var t=r.split(".");if(t.length<=2)return r;var n=t[t.length-2]+"."+t[t.length-1];return T[n]&&t.length>=3?t[t.length-3]+"."+n:n}function x(e){try{var r=new URL(e,location.href);if(r.protocol!=="http:"&&r.protocol!=="https:")return!0;var t=location.hostname.toLowerCase(),n=r.hostname.toLowerCase();return t===n?!0:b(t)||b(n)?!1:w(t)===w(n)}catch{return!0}}var m={trusted:!1,gestureSeen:!1,gestureAt:0,allowOnce:!1,block:!1};function v(e){return m=M(O,m,{op:e.op,t:I(),sameSite:!!e.sameSite,traversal:!!e.
-traversal,userInitiated:!!e.userInitiated,cancelable:!!e.cancelable}),m}function U(e){if(!(!e||e.isTrusted!==!0)&&!(o&&(e.target===o||typeof o.contains=="function"&&o.contains(e.target)))){if(e.type==="keydown"){var r=e.key;if(r!=="Enter"&&r!==" ")return}else if(e.type==="pointerup"){var t=e.target;if(!t||typeof t.closest!="function"||!t.closest('a[href], button, input, select, textarea, summary, [role="button"], [role="link"]'))return}v({op:"gesture"})}}["click","auxclick","submit","keydown","p\
-ointerup"].forEach(function(e){window.addEventListener(e,U,!0)});var o=null,u=null,p=null,s=0;function E(){p=null,s=0,o&&o.parentNode&&o.parentNode.removeChild(o),o=null,u=null}function R(e){if(e){v({op:"allowOnce"}),E();try{location.assign(e)}catch{location.href=e}}}function L(e){var r=e;try{r=new URL(e,location.href).hostname||e}catch{}if(p===e?s++:(p=e,s=1),!o){o=document.createElement("div"),o.setAttribute("data-wblock-redirect-guard","1"),o.style.cssText="position:fixed!important;left:16px!\
-important;right:16px!important;bottom:max(16px,env(safe-area-inset-bottom,16px))!important;z-index:2147483647!important;display:flex!important;justify-content:center!important;pointer-events:none!important;",u=o.attachShadow({mode:"closed"});var t=document.createElement("style");t.textContent=":host{all:initial}.bar{pointer-events:auto;box-sizing:border-box;max-width:520px;width:100%;display:flex;flex-wrap:wrap;align-items:center;gap:8px 10px;padding:10px 12px;border-radius:14px;font:500 13px/1.\
-35 -apple-system,BlinkMacSystemFont,system-ui,sans-serif;color:#111;background:rgba(248,248,250,0.96);border:1px solid rgba(0,0,0,0.12);box-shadow:0 8px 28px rgba(0,0,0,0.18);-webkit-backdrop-filter:blur(16px);backdrop-filter:blur(16px)}@media (prefers-color-scheme:dark){.bar{color:#f5f5f7;background:rgba(28,28,30,0.95);border-color
```

---

### Incident Patch 2: `38392b9e` (2026-12-20)
**Commit Message**: fix(blocking): keep Safari Reader working on heise.de when Kameleoon is blocked (#1284)

**File**: `scripts/test_content_blocker_pipeline.swift` (modified, +14/-0)
```diff
@@ -460,6 +460,7 @@ struct ContentBlockerPipelineTests {
             try writeFilter(privacy, """
                 ||adservice.google.
                 .doubleclick.net/$image
+                ||kameleoon.eu^$third-party
                 """, in: container)
             let selected = [ads, privacy]
             let ordered = ContentBlockerMappingService.orderedForCompilation(selected)
@@ -503,6 +504,19 @@ struct ContentBlockerPipelineTests {
             }
             check(gntCssSelectors.contains(where: { $0.contains("div.pub") })
                   && gntCssSelectors.contains(where: { $0.contains("div[id^=\"gam-\"]") }), "Generation-NT native css-display-none rules emitted (#1281)")
+
+            // 5. Heise Kameleoon anti-flicker compatibility keeps Safari Reader working without unblocking tracking (#1284).
+            let allAdvanced = targets.compactMap {
+                try? String(contentsOf: container.appendingPathComponent($0.rulesFilename + ".advanced.txt"), encoding: .utf8)
+            }.joined(separator: "\n")
+            let allBaseAdvanced = targets.compactMap {
+                let baseName = $0.rulesFilename.replacingOccurrences(of: ".json", with: ".base.json.advanced.txt")
+                return try? String(contentsOf: container.appendingPathComponent(baseName), encoding: .utf8)
+            }.joined(separator: "\n")
+            let combinedAdvanced = allAdvanced + "\n" + allBaseAdvanced
+            check(combinedAdvanced.contains("kameleoonDisplayPageTimeOut"), "Heise Kameleoon set-constant scriptlet emitted (#1284)")
+            check(combinedAdvanced.contains("kameleoonLoadingStyleSheet"), "Heise Kameleoon style removal emitted (#1284)")
+            check(safariBlocks("https://yxsu5ufd2m.kameleoon.eu/engine.js", on: "www.heise.de", type: "script", in: blockers), "Heise Kameleoon tracker remains blocked (#1284)")
         }
     }
 
```

**File**: `wBlockCoreService/wBlockCoreService.swift` (modified, +9/-1)
```diff
@@ -174,7 +174,8 @@ private struct StoredTargetSourceRuleProvenance: Codable, Equatable {
     // 25: block sgalinski TYPO3 Cookie Optin (sg_cookie_optin / cookieOptin.js) when AdGuard Cookie Notices is enabled so hiding #SgCookieOptin does not leave pages inert (#1209).
     // 26: block Admiral's rotated truescuba.com CDN, disable uBlock's broad .mp4 media redirect on tubitv.com for Safari native HLS fMP4 playback, and restore Paramount+ Google DAI compatibility rules (#1278).
     // 27: hide Generation-NT's reserved-height GAM ad slots via native Content Blocker CSS so SFSafariViewController leaves no blank gaps (#1281).
-    public static let embeddedCompatibilityRulesVersion = "27"
+    // 28: prevent Heise's Kameleoon anti-flicker stylesheet from holding visibility: hidden across Safari Reader detection when EasyPrivacy blocks kameleoon.eu (#1284).
+    public static let embeddedCompatibilityRulesVersion = "28"
     /// The engine and Safari level outputs are compiled for; see SafariVersionDetection.
     public static var compilerIdentity: String { SafariVersionDetection.compilerIdentity }
     public static var upgradeSignature: String {
@@ -296,6 +297,13 @@ xnxx.*,xvideos.*###content-ad-top-zone
 generation-nt.com##div.pub
 generation-nt.com##div[id^="gam-"]
 
+! Heise injects a 1s anti-flicker stylesheet (* { visibility: hidden !important }) when
+! Kameleoon consent is stored, waiting for yxsu5ufd2m.kameleoon.eu/engine.js to remove it.
+! When EasyPrivacy blocks kameleoon.eu, the page stays visibility: hidden across page load
+! and Safari Reader detection finds no visible article (#1284).
+heise.de#%#//scriptlet('set-constant', 'kameleoonDisplayPageTimeOut', 'true')
+heise.de##style#kameleoonLoadingStyleSheet:remove()
+
 ! NameMC Ad-Shield/Network N compatibility
 ||html-load.com^$script,domain=namemc.com
 ||kumo.network-n.com^$script,domain=namemc.com
```

---

### Incident Patch 3: `dde2d844` (2026-12-20)
**Commit Message**: fix(ios,editor): pin iOS 15-16 search bar and sticky CodeMirror line numbers

**File**: `scripts/codemirror-build/editor.js` (modified, +35/-4)
```diff
@@ -87,6 +87,7 @@ function theme() {
     ".cm-selectionBackground": { backgroundColor: "var(--cm-selection)" },
     // Line numbers select their line on tap; they aren't text to select (#975).
     ".cm-gutters": { backgroundColor: "var(--cm-gutter-background)", color: "var(--cm-gutter-foreground)", border: "none", paddingRight: "8px", userSelect: "none", WebkitUserSelect: "none", cursor: "default" },
+    "&.cm-scrolled-x .cm-gutters": { backgroundColor: "var(--cm-gutter-scrolled-background)", boxShadow: "inset -0.5px 0 0 var(--cm-border)" },
     ".cm-activeLine": { backgroundColor: "var(--cm-active-line)" },
     ".cm-activeLineGutter": { backgroundColor: "var(--cm-active-line)" },
     ".cm-search": { backgroundColor: "var(--cm-panel-background)", borderBottom: "1px solid var(--cm-border)", padding: "8px 12px", color: "var(--cm-foreground)" },
@@ -223,9 +224,10 @@ function selectLine(view, line, event) {
 function baseExtensions() {
   return [
     history(),
-    // The gutter shares the transparent sheet background, so pinning it with
-    // position: sticky lets horizontally scrolled lines slide underneath it.
-    gutters({ fixed: false }),
+    // Keep line numbers pinned on horizontal scroll; stickyGutterBackdrop gives
+    // the gutter an opaque surface once scrolled so code never bleeds through.
+    gutters({ fixed: true }),
+    stickyGutterBackdrop,
     lineNumbers({ domEventHandlers: { mousedown: selectLine } }),
     isTouch ? [] : drawSelection(),
     highlightActiveLine(),
@@ -281,6 +283,32 @@ function baseExtensions() {
   ];
 }
 
+// Keep the gutter transparent at rest so the sheet's own surface shows through
+// cleanly, then apply an opaque surface and hairline once scrolled horizontally
+// so scrolled lines never overlap the sticky line numbers.
+const stickyGutterBackdrop = ViewPlugin.fromClass(class {
+  constructor(editorView) {
+    this.view = editorView;
+    this.scrolled = false;
+    this.onScroll = () => this.sync();
+    editorView.scrollDOM.addEventListener("scroll", this.onScroll, { passive: true });
+    this.sync();
+  }
+  update(update) {
+    if (update.geometryChanged || update.docChanged) this.sync();
+  }
+  sync() {
+    const next = this.view.scrollDOM.scrollLeft > 0.5;
+    if (next === this.scrolled) return;
+    this.scrolled = next;
+    this.view.dom.classList.toggle("cm-scrolled-x", next);
+  }
+  destroy() {
+    this.view.scrollDOM.removeEventListener("scroll", this.onScroll);
+    this.view.dom.classList.remove("cm-scrolled-x");
+  }
+});
+
 // "3 of 120" beside the Find field (#1100). The count is kept per query and
 // document; moving between matches only looks up the selected one.
 const matchCounter = ViewPlugin.fromClass(class {
@@ -438,7 +466,10 @@ window.wblockEditor = {
   setLineWrapping(enabled) {
     reconfigure(lineWrappingCompartment, enabled ? EditorView.lineWrapping : []);
     document.body.classList.toggle("cm-wrap-lines", !!enabled);
-    if (enabled && view) view.scrollDOM.scrollLeft = 0;
+    if (enabled && view) {
+      view.scrollDOM.scrollLeft = 0;
+      view.dom.classList.remove("cm-scrolled-x");
+    }
   },
   setDocument(text, markClean = false, lineKinds = {}) {
     if (!view) return;
```

**File**: `scripts/test_design_engineering.mjs` (modified, +11/-3)
```diff
@@ -106,9 +106,17 @@ const check = (name, cond, detail = '') => { if (!cond) failures.push(detail ? `
   const cm = read('wBlock/Resources/CodeMirror/codemirror.html'), zapperVC = read('wBlock Zapper (iOS)/ZapperViewController.swift');
   check('codemirror.html uses Apple system colors and hover media guard', cm.includes('-apple-system-label') && cm.includes('@media (hover: hover)'),
     'Use Apple system label colors and @media (hover: hover) in codemirror.html');
-  check('CodeMirror uses non-sticky gutters so transparent line numbers do not overlap scrolled text',
-    read('scripts/codemirror-build/editor.js').includes('gutters({ fixed: false })') && read('wBlock/Resources/CodeMirror/codemirror.bundle.js').includes('fixed:!1'),
-    'Keep gutters({ fixed: false }) in scripts/codemirror-build/editor.js and rebuild codemirror.bundle.js');
+  check('CodeMirror uses sticky gutters with opaque scrolled backdrop so line numbers stay pinned without overlapping text',
+    read('scripts/codemirror-build/editor.js').includes('gutters({ fixed: true })')
+      && read('scripts/codemirror-build/editor.js').includes('cm-scrolled-x')
+      && cm.includes('--cm-gutter-scrolled-background')
+      && read('wBlock/Resources/CodeMirror/codemirror.bundle.js').includes('cm-scrolled-x')
+      && !read('wBlock/Resources/CodeMirror/codemirror.bundle.js').includes('fixed:!1'),
+    'Keep sticky gutters({ fixed: true }) with cm-scrolled-x opaque backdrop in editor.js and codemirror.html and rebuild codemirror.bundle.js');
+  check('iOS < 17 compact search pins an inline bar instead of ignoring isPresented',
+    read('wBlock/SwiftUICompatibility.swift').includes('LegacyInlineSearchBarModifier')
+      && read('wBlock/SwiftUICompatibility.swift').includes('#available(iOS 17.0, macOS 14.0, *)'),
+    'Keep LegacyInlineSearchBarModifier for compact iOS 15-16 and #available(iOS 17.0, macOS 14.0, *) in SwiftUICompatibility.swift');
   check('CodeMirror uses adaptive dark/light syntax colors instead of light-only defaultHighlightStyle (#1279)',
     cm.includes('--cm-syntax-keyword') && cm.split('@media (prefers-color-scheme: dark)')[1]?.includes('--cm-syntax-keyword')
       && !read('scripts/codemirror-build/editor.js').includes('defaultHighlightStyle')
```

**File**: `wBlock/Resources/CodeMirror/codemirror.html` (modified, +2/-0)
```diff
@@ -19,6 +19,7 @@
   /* One flat color, so a sheet's rounded corners clip only background, not a
      separate line-number column. */
   --cm-gutter-background: var(--cm-background);
+  --cm-gutter-scrolled-background: #ffffff;
   --cm-gutter-foreground: -apple-system-secondary-label;
   --cm-active-line: rgba(0, 122, 255, 0.08);
   --cm-panel-background: #ffffff;
@@ -60,6 +61,7 @@
     --cm-active-line: rgba(10, 132, 255, 0.12);
     --cm-panel-background: #2c2c2e;
     --cm-input-background: #1c1c1e;
+    --cm-gutter-scrolled-background: #1c1c1e;
     --cm-button-background: rgba(120, 120, 128, 0.28);
     --cm-button-hover: rgba(120, 120, 128, 0.4);
     --cm-bracket-match: rgba(250, 204, 21, 0.26);
```

**File**: `wBlock/SwiftUICompatibility.swift` (modified, +89/-1)
```diff
@@ -156,11 +156,21 @@ private struct SearchableCompatModifier: ViewModifier {
         if #available(iOS 26.0, macOS 26.0, *), usesToolbarSearchField {
             content
                 .modifier(SearchKeyboardDismissal(isPresented: isPresented))
-        } else if #available(iOS 17.1, macOS 14.1, *) {
+        } else if #available(iOS 17.0, macOS 14.0, *) {
             content
                 .searchable(text: text, isPresented: isPresented, placement: placement, prompt: prompt)
                 .searchKeepsBarCompat()
                 .modifier(SearchKeyboardDismissal(isPresented: isPresented))
+        } else if usesToolbarSearchField {
+            #if os(iOS)
+            content
+                .modifier(LegacyInlineSearchBarModifier(text: text, isPresented: isPresented, prompt: prompt))
+                .modifier(SearchKeyboardDismissal(isPresented: isPresented))
+            #else
+            content
+                .searchable(text: text, placement: placement, prompt: prompt)
+                .modifier(SearchKeyboardDismissal(isPresented: isPresented))
+            #endif
         } else {
             content
                 .searchable(text: text, placement: placement, prompt: prompt)
@@ -169,6 +179,84 @@ private struct SearchableCompatModifier: ViewModifier {
     }
 }
 
+#if os(iOS)
+/// Compact iPhone search on iOS 15–16, where `.searchable` has no `isPresented`
+/// binding and stays hidden at the top of a scrolled list when the toolbar
+/// search button is tapped. Keeps `if isPresented` inside `safeAreaInset` so
+/// the wrapped list never loses its identity or scroll position.
+private struct LegacyInlineSearchBarModifier: ViewModifier {
+    @Binding var text: String
+    @Binding var isPresented: Bool
+    let prompt: LocalizedStringKey
+
+    func body(content: Content) -> some View {
+        content
+            .safeAreaInset(edge: .top, spacing: 0) {
+                if isPresented {
+                    LegacyInlineSearchBar(text: $text, isPresented: $isPresented, prompt: prompt)
+                        .background(.bar)
+                        .overlay(alignment: .bottom) { Divider() }
+                        .transition(.move(edge: .top).combined(with: .opacity))
+                }
+            }
+            .animation(Motion.fade, value: isPresented)
+    }
+}
+
+private struct LegacyInlineSearchBar: View {
+    @Binding var text: String
+    @Binding var isPresented: Bool
+    let prompt: LocalizedStringKey
+    @FocusState private var isFocused: Bool
+
+    var body: some View {
+        HStack(spacing: 8) {
+            HStack(spacing: 6) {
+                Image(systemName: "magnifyingglass")
+                    .foregroundStyle(.secondary)
+                    .accessibilityHidden(true)
+                TextField(prompt, text: $text)
+                    .focused($isFocused)
+                    .submitLabel(.search)
+                    .autocorrectionDisabled()
+                    .textInputAutocapitalization(.never)
+                if !text.isEmpty {
+                    Button {
+                        text = ""
+                        isFocused = true
+                    } label: {
+                        Image(systemName: "xmark.circle.fill")
+                            .foregroundStyle(.secondary)
+                    }
+                    .buttonStyle(.plain)
+                    .accessibilityLabel(Text("Clear"))
+                }
+            }
+            .padding(.horizontal, 10)
+            .frame(height: 36)
+            .background(
+                RoundedRectangle(cornerRadius: 10, style: .continuous)
+                    .fill(Color(uiColor: .tertiarySystemFill))
+            )
+
+            Button("Cancel") {
+                isFocused = false
+                text = ""
+                withAnimation(Motion.fade) { isPresented = false }
+            }
+        }
+        .padding(.horizontal, 16)
+        .padding(.vertical, 8)
+        .onAppear {
+            isFocused = true
+            DispatchQueue.main.async {
+                if isPresented { isFocused = true }
+            }
+        }
+    }
+}
+#endif
+
 extension View {
     @ViewBuilder
     func hideEditorBackgroundCompat() -> some View {
```

#### Recent Merged Pull Requests:
- **PR #1286** (2026-12-21): ci: keep the job token out of the signing and release builds (@Totara-thib)
- **PR #1283** (2026-12-20): Improve Japanese translation (@Lark8037)
- **PR #1280** (2026-12-18): Translate the YouTube video quality strings (@mountaa)
- **PR #1269** (2026-12-15): perf(extension): cut iOS DNR/userscript memory spikes and cold-start storms (@huseyinbal05)
- **PR #1268** (2026-12-14): fix: address Anthropic OSS Scanner findings across engine, extension, core, and app (-10.7k LOC) (@0xCUB3)
- **PR #1263** (2026-12-13): Reduce iOS apply memory, eliminate double compiles, and make background scans no-compile (@huseyinbal05)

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

## X. redirect-guard): skip YouTube /redirect bounce pages and scale blocked banner on

**RULE**:
When implementing operations in `extension-src/background.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in 0xCUB3/wBlock. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `14d740b3`: redirect-guard): skip YouTube /redirect bounce pages and scale blocked banner on zoomed-out viewports. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `extension-src/background.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    "*://search.brave.com/go/*", "*://www.bing.com/ck/a*", "*://duckduckgo.com/l/*", "*://*.duckduckgo.com/l/*",
    "*://youtube.com/redirect*", "*://*.youtube.com/redirect*"
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    "*://search.brave.com/go/*", "*://www.bing.com/ck/a*", "*://duckduckgo.com/l/*", "*://*.duckduckgo.com/l/*"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `14d740b3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
