# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: 0xcub3-wblock-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "0xcub3-wblock-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T13:00:32.617Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-0xcub3-wblock-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [0xcub3-wblock-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T13:00:32.617Z`  
> **Learning ID**: `LEARN-EVO-0xcub3-wblock-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from 0xcub3-wblock-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/0xcub3-wblock-learnings.md`  
> **Source**: github ([https://github.com/0xCUB3/wBlock](https://github.com/0xCUB3/wBlock))  
> **Source Version**: `fa5c136b`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T13:00:10.368Z  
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
> **Harvest Timestamp**: 2026-12-15T13:00:10.233Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `0xCUB3/wBlock`
- **Description**: Free, open-source Safari ad blocker for macOS, iOS, iPadOS and visionOS. Up to 750,000 rules, custom filter lists, userscripts and userstyles. No subscription.
- **Primary Language / Ecosystem**: Swift
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 3428 stars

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
- **Issue #1267** (2026-12-14): **[BUG] YouTube detects ad blocker**
  *Symptoms*: ### Describe the bug  I have wBlock on my iPad, iPhone, and Mac with Tube Cleaner turned on. It’s worked smoothly most of the time,  but the past few days, YouTube.com is detecting the ad blocker unless I turn off Tube Cleaner.  ### To reproduce  Steps to reproduce the behavior:  1. Turn on Tube Cleaner in wBlock Extras. 2. Go to YouTube.com. 3. Click on any video that usually has ads.  ### Expected behavior  _No response_  ### Screenshot or video  <img width="1660" height="1068" alt="image" src="https://github.com/user-attachments/assets/3f82e672-ec50-4869-8036-300fddc1ddf1" />  ### Environment  - OS: iOS 27.2.1 - wBlock Version: 4.0.1   ### Troubleshooting checklist  - [x] I have enabled all 5 wBlock Content Blocker extensions in Safari _(including Profiles, if applicable)_. - [x] I have enabled `wBlock Scripts` and set it to `Allow` on all websites (`Always Allow on Every Website`) in Safari settings. - [x] I have enabled `Allow in Private Browsing` for `wBlock Scripts` and all 5 content blockers _(Safari → Settings → Extensions)_. - [x] I have opened wBlock and pressed `Apply Changes` after changing filters, userscripts, whitelist, and/or extension settings. - [x] For filtering issues, I have restarted iOS/iPadOS and/or macOS, opened wBlock, manually checked for updates 🔄, and reopened Safari. _(Optional)_  ### Additional context  _No response_

- **Issue #1264** (2026-12-14): **[BUG] Ads on Facebook Reals aren't blocking**
  *Symptoms*: ### Describe the bug  https://www.facebook.com/watch/?ref=saved&v=1156824053468284  ### To reproduce  Steps to reproduce the behavior: 1. Go to '...' 2. Click on '....' 3. Scroll down to '....' 4. See error   ### Expected behavior  _No response_  ### Screenshot or video  _No response_  ### Environment  - OS: [e.g. iOS 26.5, macOS 26.5] - wBlock Version: [e.g. 2.0.4] - Intel or Apple Silicon (macOS only): [e.g. Apple M2]   ### Troubleshooting checklist  - [ ] I have enabled all 5 wBlock Content Blocker extensions in Safari _(including Profiles, if applicable)_. - [ ] I have enabled `wBlock Scripts` and set it to `Allow` on all websites (`Always Allow on Every Website`) in Safari settings. - [ ] I have enabled `Allow in Private Browsing` for `wBlock Scripts` and all 5 content blockers _(Safari → Settings → Extensions)_. - [ ] I have opened wBlock and pressed `Apply Changes` after changing filters, userscripts, whitelist, and/or extension settings. - [ ] For filtering issues, I have restarted iOS/iPadOS and/or macOS, opened wBlock, manually checked for updates 🔄, and reopened Safari. _(Optional)_  ### Additional context  _No response_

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

### Incident Patch 1: `75da185e` (2026-12-14)
**Commit Message**: fix(app): roll back partial content-blocking pause outputs on failed resume

**File**: `wBlock/AppFilterManager+ApplyPipeline.swift` (modified, +16/-4)
```diff
@@ -1192,16 +1192,28 @@ extension AppFilterManager {
                 isBlockingPaused = false
                 statusDescription = LocalizedStrings.text("Blocking resumed", comment: "Apply pipeline resume status")
             } else {
+                let failureDescription = statusDescription
                 BlockingPauseStore.setPausedComponents(priorPaused)
                 UserScriptManager.invalidateDocumentStartExecutionCache()
                 ZapperRuleManager.notifySafariRulesChanged()
-                if wasContentBlockingPaused { _ = await clearAllExtensionsAndEngine(ignoringCancellation: true) }
+                if wasContentBlockingPaused {
+                    _ = await clearAllExtensionsAndEngine(ignoringCancellation: true)
+                } else if priorPaused.contains(.filters) || priorPaused.contains(.elementZapper) {
+                    if !Task.isCancelled && !ApplyCancellation.isCancelled {
+                        await applyChangesUnlocked(allowUserInteraction: false, prepareState: false, skipPreApplyUpdates: true, allowPausedResume: false)
+                    }
+                    if !lastApplySucceeded {
+                        _ = await clearAllExtensionsAndEngine(ignoringCancellation: true)
+                        markNonSelectionChangesPending(persist: false)
+                    }
+                }
                 lastApplySucceeded = false
+                hasError = true
                 pausedComponents = priorPaused
                 isBlockingPaused = !priorPaused.isEmpty
-                if statusDescription.isEmpty {
-                    statusDescription = LocalizedStrings.text("Failed to resume blocking.", comment: "Apply pipeline resume failure status")
-                }
+                statusDescription = failureDescription.isEmpty
+                    ? LocalizedStrings.text("Failed to resume blocking.", comment: "Apply pipeline resume failure status")
+                    : failureDescription
             }
         }
         let resumed = started && lastApplySucceeded && !BlockingPauseStore.isPaused()
```

---

### Incident Patch 2: `e525be08` (2026-12-14)
**Commit Message**: fix(app): harden iCloud sync, apply/backup pipelines, and consolidate UI and tests

Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-0CJ80U89.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-1V8N62AU.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-2JH0VFDU.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-2QRGMSOE.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-5QQD1JD0.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-6IOL32IZ.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-6QZCA3TG.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-7H3HH17N.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-8MV7TKST.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-8TLINTXA.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-9A06W0A4.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-9SQEKCTS.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-AM6FHVT6.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-AWO9D8ZD.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-B

**File**: `scripts/test_auto_update_and_locks.swift` (modified, +51/-117)
```diff
@@ -9,85 +9,49 @@ import Foundation
 // PendingFilterUpdateRevisions, StagedFilterDownloads, SharedAutoUpdateLease,
 // and FileLock / SuspensionGuard / SuspensionShield.
 
-private func fail(_ message: String) -> Never {
-    fputs("FAIL: \(message)\n", stderr)
-    exit(1)
-}
-
-private func expect(_ condition: Bool, _ message: String) {
-    if !condition { fail(message) }
-}
-
+private func fail(_ message: String) -> Never { fputs("FAIL: \(message)\n", stderr); exit(1) }
+private func expect(_ condition: Bool, _ message: String) { if !condition { fail(message) } }
 private func expectEqual<T: Equatable>(_ actual: T, _ expected: T, _ message: String) {
     if actual != expected { fail("\(message): actual=\(String(describing: actual)) expected=\(String(describing: expected))") }
 }
-
 private final class EventLog: @unchecked Sendable {
-    private let lock = NSLock()
-    private var events: [String] = []
-    func record(_ e: String) { lock.lock(); events.append(e); lock.unlock() }
-    func snapshot() -> [String] { lock.lock(); defer { lock.unlock() }; return events }
+    private let lock = NSLock(); private var events: [String] = []
+    func record(_ e: String) { lock.withLock { events.append(e) } }
+    func snapshot() -> [String] { lock.withLock { events } }
 }
-
 private actor Gate {
-    private var opened = false
-    private var cont: CheckedContinuation<Void, Never>?
-    func wait() async { if opened { return }; await withCheckedContinuation { cont = $0 } }
+    private var opened = false, cont: CheckedContinuation<Void, Never>?
+    func wait() async { if !opened { await withCheckedContinuation { cont = $0 } } }
     func release() { opened = true; cont?.resume(); cont = nil }
 }
-
-private actor CompletionFlag {
-    private(set) var completed = false
-    func mark() { completed = true }
-}
-
+private actor CompletionFlag { private(set) var completed = false; func mark() { completed = true } }
 private final class AtomicCounter: @unchecked Sendable {
-    private let lock = NSLock()
-    private var count = 0
-    func increment() { lock.lock(); count += 1; lock.unlock() }
-    var value: Int { lock.lock(); defer { lock.unlock() }; return count }
+    private let lock = NSLock(); private var count = 0
+    func increment() { lock.withLock { count += 1 } }
+    var value: Int { lock.withLock { count } }
 }
-
 private final class FakeActivitySystem: @unchecked Sendable {
     private let serialQueue: DispatchQueue?
     let condition = NSCondition()
-    var bodies: [@Sendable (Bool) -> Void] = []
-    var openActivities = 0
-    var totalStarted = 0
-    var noBackgroundTime = false
-
-    init(serial: Bool = false) {
-        self.serialQueue = serial ? DispatchQueue(label: "test.serial.expiring-activity") : nil
-    }
-
+    var bodies: [@Sendable (Bool) -> Void] = [], openActivities = 0, totalStarted = 0, noBackgroundTime = false
+    init(serial: Bool = false) { self.serialQueue = serial ? DispatchQueue(label: "test.serial.expiring-activity") : nil }
     func begin(_ body: @escaping @Sendable (Bool) -> Void) {
-        condition.lock()
-        let expiredAtOnce = noBackgroundTime
-        bodies.append(body); openActivities += 1; totalStarted += 1
-        condition.broadcast()
-        condition.unlock()
-        let work: @Sendable () -> Void = { [self] in
-            body(expiredAtOnce)
-            condition.lock(); openActivities -= 1; condition.broadcast(); condition.unlock()
-        }
+        condition.lock(); let expiredAtOnce = noBackgroundTime; bodies.append(body); openActivities += 1; totalStarted += 1; condition.broadcast(); condition.unlock()
+        let work: @Sendable () -> Void = { [self] in body(expiredAtOnce); condition.lock(); openActivities -= 1; condition.broadcast(); condition.unlock() }
         if let q = serialQueue { q.async(execute: work) } else { Thread.detachNewThread(work) }
     }
-
     func expire() {
         condition.lock(); let body = bodies.last!; openActivities += 1; condition.unlock()
-        Thread.detachNewThread { [self] in
-            body(true)
-            condition.lock(); openActivities -= 1; condition.broadcast(); condition.unlock()
-        }
+        Thread.detachNewThread { [self] in body(true); condition.lock(); openActivities -= 1; condition.broadcast(); condition.unlock() }
     }
-
     func waitForActivities(_ count: Int, timeout: TimeInterval = 2) -> Bool {
-        condition.lock(); defer { condition.unlock() }
-        let deadline = Date().addingTimeInterval(timeout)
-        while openActivities != count { if !condition.wait(until: deadline) { return false } }
-        return true
+        condition.lock(); defer { condition.unlock() }; let deadline = Date().addingTimeInterval(timeout)
+        while openActivities != count { if !condition.wait(until: deadline) { return false } }; return true
     }
 }
+@MainActor private func openStore(_ dir: URL) async -> ProtobufDataManager {
+    let m = ProtobufDataManager.make
```

**File**: `scripts/test_background_config_cache.mjs` (modified, +313/-228)
```diff
@@ -7,29 +7,79 @@ import assert from "node:assert/strict";
 import vm from "node:vm";
 import { readFileSync } from "node:fs";
 import {
-  BACKGROUND_FILES,
-  createSuite,
-  deferred,
-  makeBackgroundHarness,
-  readRepo,
-  settle,
-  sleep,
+  BACKGROUND_FILES, createSuite, deferred, makeBackgroundHarness, readRepo, settle, sleep,
 } from "./helpers/extension-harness.mjs";
 
 const suite = createSuite("background config cache, retention, and frame-style checks");
 const { check } = suite;
-
 const canonicalSource = readRepo("extension-src", "background.js");
 const bundleSource = readRepo("wBlock Scripts (iOS)", "Resources", "background.js");
-
 const CACHE_KEY = "wblockConfigCacheV2";
 const WARMUP_URL = "https://warmup.wblock.invalid/";
-const makeConfig = (css, engineTimestamp, procedural = [], scriptlets = [], extra = {}) => ({
-  css, procedural, scriptlets, engineTimestamp, ...extra,
-});
+const makeConfig = (css, engineTimestamp, procedural = [], scriptlets = [], extra = {}) => ({ css, procedural, scriptlets, engineTimestamp, ...extra });
 const topFrameSender = (url) => ({ url, frameId: 0, tab: { id: 7, url } });
-const frameSender = (url, topUrl, frameId = 1) => ({ url, frameId, tab: { id: 7, url: topUrl } });
-const loadBg = (opts = {}) => makeBackgroundHarness({ source: bundleSource, tabs: [{ id: 7 }], ...opts });
+const frameSender = (url, topUrl, frameId = 1, extra = {}) => ({ url, frameId, tab: { id: 7, url: topUrl }, ...extra });
+const initTop = (st, url, extra = {}) => st.onMessage({ type: "InitContentScript", ...extra }, topFrameSender(url));
+const hasCss = (st, s) => st.cssInserted.some((i) => String(i.css).includes(s));
+const makeFakeIDB = (initial = {}) => {
+  const dbs = new Map(Object.entries(initial).map(([db, st]) => [db, new Map(Object.entries(st).map(([s, o]) => [s, new Map(Object.entries(o))]))]));
+  return {
+    dbs,
+    open(name) {
+      const req = { result: null, onupgradeneeded: null, onsuccess: null, onerror: null };
+      queueMicrotask(() => {
+        const created = !dbs.has(name);
+        const stores = dbs.get(name) || dbs.set(name, new Map()).get(name);
+        req.result = {
+          objectStoreNames: { contains: (s) => stores.has(s) },
+          createObjectStore: (s) => { if (!stores.has(s)) stores.set(s, new Map()); },
+          transaction(s) {
+            const map = stores.get(s) || stores.set(s, new Map()).get(s);
+            const tx = { oncomplete: null, onerror: null, onabort: null };
+            const done = (r = {}) => { queueMicrotask(() => tx.oncomplete?.()); return r; };
+            tx.objectStore = () => ({
+              get: (k) => done({ result: map.get(k) }),
+              put: (v, k) => (map.set(k, structuredClone(v)), done()),
+              delete: (k) => (map.delete(k), done()),
+            });
+            return tx;
+          },
+          close() {},
+        };
+        if (created) req.onupgradeneeded?.();
+        req.onsuccess?.();
+      });
+      return req;
+    },
+    getConfigCache: () => dbs.get("wblockConfigCache")?.get("cache")?.get("topFrames"),
+    getZapperSite: (host) => dbs.get("wblockZapperState")?.get("sites")?.get(host),
+  };
+};
+const withFakeIDB = async (initial, fn) => {
+  const orig = globalThis.indexedDB;
+  const idb = makeFakeIDB(initial);
+  globalThis.indexedDB = idb;
+  try { return await fn(idb); }
+  finally { if (orig === undefined) delete globalThis.indexedDB; else globalThis.indexedDB = orig; }
+};
+const loadBg = (opts = {}) => {
+  const frameOrigins = new Map(), userExec = opts.executeScript;
+  const h = makeBackgroundHarness({
+    source: bundleSource, tabs: [{ id: 7 }], ...opts,
+    executeScript: async (inj) => typeof inj.func === "function" && (!inj.args?.length) && /location\.origin/.test(String(inj.func))
+      ? [{ result: frameOrigins.get(`${inj.target?.tabId}:${inj.target?.frameIds?.[0] ?? 0}`) }]
+      : (userExec ? userExec(inj) : [{}]),
+  });
+  const orig = h.onMessage;
+  h.onMessage = (msg, sender) => {
+    if (sender?.tab?.id && typeof sender.url === "string" && /^https?:\/\//i.test(sender.url)) {
+      try { frameOrigins.set(`${sender.tab.id}:${sender.frameId ?? 0}`, new URL(sender.url).origin); } catch {}
+    }
+    return orig(msg, sender);
+  };
+  h.setFrameOrigin = (tabId, frameId, origin) => frameOrigins.set(`${tabId}:${frameId}`, origin);
+  return h;
+};
 
 // 1. Native userscript relays use authenticated frame/site metadata, never content-supplied fields.
 {
@@ -116,77 +166,60 @@ const loadBg = (opts = {}) => makeBackgroundHarness({ source: bundleSource, tabs
   check("cached frame config follows its tab's site state", disabledResult.disabled === true && frameState.cssInserted.length === cssBefore);
 }
 
-// 3. Persistent cache: cold-start hydration while native hangs, engine invalidation, re-persist, clearCache, first-run miss.
+// 3. Persistent cache (extension-origin IndexedDB): cold-start hydration while native hangs, engine inval
```

**File**: `scripts/test_background_dnr_and_tabs.mjs` (modified, +135/-184)
```diff
@@ -8,23 +8,33 @@ import { existsSync, readFileSync } from "node:fs";
 import path from "node:path";
 import vm from "node:vm";
 import {
-  BACKGROUND_FILES,
-  createSuite,
-  deferred,
-  makeBackgroundHarness,
-  readRepo,
-  resDir,
-  settle,
-  sleep,
-  withMockEnv,
+  BACKGROUND_FILES, createSuite, deferred, makeBackgroundHarness, readRepo, resDir, settle, sleep, withMockEnv,
 } from "./helpers/extension-harness.mjs";
 
 const suite = createSuite("background DNR, GPC, action-state, shut-out tab, and $popup checks");
 const { check } = suite;
-
 const canonicalSource = readRepo("extension-src", "background.js");
 const bundleSource = readRepo("wBlock Scripts (iOS)", "Resources", "background.js");
 const emptyPayload = { payload: { css: [], procedural: [], scriptlets: [], engineTimestamp: 1 } };
+const mkRP = (id, param, condition = { urlFilter: `^${param}=` }, priority = 1) => ({
+  id, priority, action: { type: "redirect", redirect: { transform: { queryTransform: { removeParams: [param] } } } }, condition,
+});
+const mkAllow = (id, condition = {}, priority = 10000) => ({ id, priority, action: { type: "allow" }, condition });
+const mkExtRedir = (id, extensionPath, priority = 15000, condition = {}) => ({ id, priority, action: { type: "redirect", redirect: { extensionPath } }, condition });
+const rpPage = (version, rules, extra = {}) => (m) => ({
+  ok: true, version, count: rules.length, rules: m.offset === 0 ? rules : [], ruleIdBase: 1500000, ruleIdLimit: 1650000, ...extra,
+});
+const paged = (version, list) => (m) => ({
+  ok: true, version, count: list.length, rules: list.slice(m.offset, m.offset + (m.limit || 250)), ruleIdBase: 1500000, ruleIdLimit: 1650000,
+});
+const mkStartupResp = (extra = {}) => ({
+  ok: true,
+  dynamicScripts: { userScriptsActive: false, zapperActive: false, zapperHosts: [], zapperPaused: false, hasAnyZapperHostState: false },
+  noAutoplay: { active: false }, globalPrivacyControl: { enabled: false },
+  removeParamDNR: { ok: true, version: "rp-combo", count: 1, rules: [], unchanged: true, ruleIdBase: 1500000, ruleIdLimit: 1650000 },
+  blockedCountDNR: { ok: true, enabled: false, version: "", count: 0, rules: [], unchanged: true },
+  ...extra,
+});
 
 // 1. RemoveParam DNR compatibility, capacity, atomicity, isolation, and Safari 17 regexSubstitution.
 {
@@ -33,20 +43,20 @@ const emptyPayload = { payload: { css: [], procedural: [], scriptlets: [], engin
       source,
       nativeHandler: (m) => (m.action === "getCleanPageURL" ? { ok: true, cleanUrl: "https://docs.example/?keep=1" } : emptyPayload),
     });
-    const res = await st.onMessage({ action: "wblock:getCleanURL", url: "https://docs.example/?utm_new=x&keep=1" });
-    check(`[${label}] wblock:getCleanURL uses native source selectors`, res.cleanUrl === "https://docs.example/?keep=1");
+    const sender = { tab: { id: 7, url: "https://docs.example/?utm_new=x&keep=1" }, frameId: 0, url: "https://docs.example/?utm_new=x&keep=1" };
+    const res = await st.onMessage({ action: "wblock:getCleanURL", url: "https://docs.example/?utm_new=x&keep=1" }, sender);
+    const cross = await st.onMessage({ action: "wblock:getCleanURL", url: "https://other.example/?utm_new=x" }, sender);
+    check(`[${label}] wblock:getCleanURL uses native source selectors and rejects cross-origin URLs`,
+      res.cleanUrl === "https://docs.example/?keep=1" && cross.cleanUrl === "https://other.example/?utm_new=x");
   }
 
   // Legacy Safari rule downgrades & atomic replacement
   const legacyRules = [
-    { id: 1500000, priority: 20000, action: { type: "allow" }, condition: { requestDomains: ["disabled.example"], resourceTypes: ["main_frame"] } },
-    { id: 1500001, priority: 1, action: { type: "redirect", redirect: { transform: { queryTransform: { removeParams: ["utm"] } } } }, condition: { initiatorDomains: ["page.example"], urlFilter: "^utm=" } },
-    { id: 1500002, priority: 1, action: { type: "redirect", redirect: { transform: { queryTransform: { removeParams: ["id"] } } } }, condition: { requestDomains: ["target.example"], urlFilter: "^id=" } },
+    mkAllow(1500000, { requestDomains: ["disabled.example"], resourceTypes: ["main_frame"] }, 20000),
+    mkRP(1500001, "utm", { initiatorDomains: ["page.example"], urlFilter: "^utm=" }),
+    mkRP(1500002, "id", { requestDomains: ["target.example"], urlFilter: "^id=" }),
   ];
-  const leg = makeBackgroundHarness({
-    source: canonicalSource, dnrLimit: null,
-    removeParamHandler: (m) => ({ ok: true, version: "legacy", count: legacyRules.length, rules: m.offset === 0 ? legacyRules : [], ruleIdBase: 1500000, ruleIdLimit: 1650000 }),
-  });
+  const leg = makeBackgroundHarness({ source: canonicalSource, dnrLimit: null, removeParamHandler: rpPage("legacy", legacyRules) });
   await settle(20);
   const up = leg.dnrUpdates[0];
   check("old Safari DNR uses one atomic replacement with host URL filters and drops initiator rules",
@@ -56,131 +66,91 @@ const emptyPayload = { payload: {
```

**File**: `scripts/test_backup_restore.swift` (modified, +201/-414)
```diff
@@ -1,92 +1,54 @@
 import Foundation
 import wBlockCoreService
 
-// Keep export/restore preference side effects entirely in memory.
 @MainActor final class UserDefaults {
-    static let standard = UserDefaults()
-    var values: [String: Any] = [:]
+    static let standard = UserDefaults(); var values: [String: Any] = [:]
     func string(forKey key: String) -> String? { nil }
     func bool(forKey key: String) -> Bool { values[key] as? Bool ?? false }
     func set(_ value: Any?, forKey key: String) { values[key] = value }
 }
-enum ListDisplayOrder {
-    static let filtersEnabledOnlyKey = "filtersShowEnabledOnly"
-}
+enum ListDisplayOrder { static let filtersEnabledOnlyKey = "filtersShowEnabledOnly" }
 enum CosmeticFilteringPreference {
     typealias Sites = wBlockCoreService.CosmeticFilteringPreference.Sites
-    static func isEnabled() -> Bool { true }
-    static func sites() -> Sites { .all }
-    static func setEnabled(_ value: Bool) {}
-    static func setSites(_ value: Sites) {}
+    static func isEnabled() -> Bool { true }; static func sites() -> Sites { .all }
+    static func setEnabled(_ value: Bool) {}; static func setSites(_ value: Sites) {}
 }
 enum TubeCleanerDeArrowPreference {
     typealias Features = wBlockCoreService.TubeCleanerDeArrowPreference.Features
     typealias Settings = wBlockCoreService.TubeCleanerDeArrowPreference.Settings
-    static func features() -> Features { .init() }
-    static func settings() -> Settings { .init() }
+    static func features() -> Features { .init() }; static func settings() -> Settings { .init() }
 }
 enum PlayerCleanerPreference {
     typealias Features = wBlockCoreService.PlayerCleanerPreference.Features
     static func features() -> Features { .init() }
 }
-
-// Compile the production BackupManager with in-memory service doubles. Only
-// the identity-derived inline files are real, and live inside a unique temp dir.
-// The address and replacement tables are seams the test sets; the real tables
-// are covered by test_filter_catalog_migrations.
 struct FilterListLoader {
-    nonisolated(unsafe) static var directory: URL!
-    nonisolated(unsafe) static var unavailableIDs: Set<UUID> = []
-    nonisolated(unsafe) static var migrations: [String: URL] = [:]
-    nonisolated(unsafe) static var replacedNames: Set<String> = []
-    nonisolated(unsafe) static var retiredURLs: Set<String> = []
-    nonisolated(unsafe) static var withdrawnReplacements: [String: [String]] = [:]
+    nonisolated(unsafe) static var directory: URL!, unavailableIDs: Set<UUID> = [], migrations: [String: URL] = [:], replacedNames: Set<String> = [], retiredURLs: Set<String> = [], withdrawnReplacements: [String: [String]] = [:]
     func localFileURL(for filter: FilterList) -> URL? {
-        guard !Self.unavailableIDs.contains(filter.id) else { return nil }
-        return Self.directory.appendingPathComponent(ContentBlockerIncrementalCache.localFilename(for: filter))
+        Self.unavailableIDs.contains(filter.id) ? nil : Self.directory.appendingPathComponent(ContentBlockerIncrementalCache.localFilename(for: filter))
     }
     static func migratedURL(for urlString: String) -> URL? { migrations[urlString] }
-    static func canonicalFilterURLString(_ urlString: String) -> String {
-        migratedURL(for: urlString)?.absoluteString ?? urlString
-    }
+    static func canonicalFilterURLString(_ urlString: String) -> String { migratedURL(for: urlString)?.absoluteString ?? urlString }
     static func isReplacedList(_ list: FilterList) -> Bool { !list.isCustom && replacedNames.contains(list.name) }
     static func isRetiredBuiltInURL(_ url: URL) -> Bool { retiredURLs.contains(url.absoluteString) }
     static func withdrawnReplacementNames(forURL urlString: String) -> [String]? { withdrawnReplacements[urlString] }
 }
-actor ConcurrentLogManager {
-    static let shared = ConcurrentLogManager()
-    func operation(_ event: String, fields: [String: String]) {}
-}
+actor ConcurrentLogManager { static let shared = ConcurrentLogManager(); func operation(_ event: String, fields: [String: String]) {} }
 @MainActor final class CloudSyncManager {
-    static let shared = CloudSyncManager()
-    var clearedURLs: [String] = []
+    static let shared = CloudSyncManager(); var clearedURLs: [String] = []
     func clearDeletedCustomListURL(_ url: String) { clearedURLs.append(url) }
 }
 @MainActor final class ProtobufDataManager {
     static let shared = ProtobufDataManager()
-    var lastError: Error?
-    var disabledSites: [String] = []
-    var filterDisabledSites: [String] = []
-    var isNoAutoplayEnabled = false
-    var noAutoplayAllowedSites: [String] = []
-    var noAutoplayBlockedSites: [String] = []
-    var isGlobalPrivacyControlEnabled = false
-    var userScriptsDisabledSites: [String] = []
-    var autoUpdateEnabled = true
-    var autoUpdateFiltersDisabled = false
-    var autoUpdateUserScriptsDisabled = false
-    var autoUpdateIntervalHours = 6.0
-    var disabledHo
```

**File**: `scripts/test_catalog_and_app_presentation.swift` (modified, +33/-56)
```diff
@@ -11,38 +11,19 @@ import wBlockCoreService
 // Consolidated catalog, setup, migrations, presentation, duplicates, basic mode,
 // apply baseline/progress, Safari setup query isolation, and AdGuard syntax highlighter suite.
 
-private func fail(_ message: String) -> Never {
-    fputs("FAIL: \(message)\n", stderr)
-    exit(1)
-}
-
-private func expect(_ condition: Bool, _ message: String) {
-    if !condition { fail(message) }
-}
-
+private func fail(_ message: String) -> Never { fputs("FAIL: \(message)\n", stderr); exit(1) }
+private func expect(_ condition: Bool, _ message: String) { if !condition { fail(message) } }
 private func expectEqual<T: Equatable>(_ actual: T, _ expected: T, _ message: String) {
     if actual != expected { fail("\(message)\nactual: \(actual)\nexpected: \(expected)") }
 }
-
 private final class TestCatalogLoader: FilterListLoader {
-    let container: URL
-    init(container: URL) { self.container = container }
+    let container: URL; init(container: URL) { self.container = container }
     override func getSharedContainerURL() -> URL? { container }
 }
-
 private final class SafariQueryProbe: @unchecked Sendable {
-    private let lock = NSLock()
-    private var calls = 0
-    private var offMainCalls = 0
-    func record() {
-        lock.lock(); defer { lock.unlock() }
-        calls += 1
-        if !Thread.isMainThread { offMainCalls += 1 }
-    }
-    func verify(expected: Int) -> Bool {
-        lock.lock(); defer { lock.unlock() }
-        return calls == expected && offMainCalls == 0
-    }
+    private let lock = NSLock(); private var calls = 0, offMainCalls = 0
+    func record() { lock.withLock { calls += 1; if !Thread.isMainThread { offMainCalls += 1 } } }
+    func verify(expected: Int) -> Bool { lock.withLock { calls == expected && offMainCalls == 0 } }
 }
 
 @main
@@ -96,6 +77,10 @@ struct CatalogAndAppPresentationSuite {
         let named = FilterList(name: "🔒 Mine", url: URL(string: "https://example.com/mine.txt")!, category: .custom, isCustom: true, hasUserProvidedName: true)
         expectEqual(FilterListSetup.hydrate([locked, named], defaults: defaults).map(\.name), ["Privacy Essentials", "🔒 Mine"], "emoji strip policy")
         expectEqual(FilterListContentProcessing.parseMetadata(from: "! Title: 🔒 Privacy Essentials 2\n").title, "Privacy Essentials 2", "metadata emoji strip")
+        for hidden in [FilterListCategory.all, .scripts, .scriptOther] {
+            var bad = inline; bad.category = hidden
+            expectEqual(FilterListSetup.hydrate([bad], defaults: defaults).map(\.category), [.custom], "hidden custom category normalizes to Custom")
+        }
     }
 
     // MARK: - 2. ForeignFilterGroups & Regional Fallbacks
@@ -254,20 +239,13 @@ struct CatalogAndAppPresentationSuite {
         let loader = TestCatalogLoader(container: container)
 
         for (url, trusted) in [
-            ("https://filters.adtidy.org/extension/chromium/filters/2.txt", true),
-            ("https://filters.adtidy.org/extension/ublock/filters/2_without_easylist.txt", true),
-            ("https://filters.adtidy.org/extension/ublock/filters/4.txt", true),
-            ("https://filters.adtidy.org/ios/filters/20.txt", true),
-            ("https://filters.adtidy.org/ios/filters/101.txt", false),
-            ("https://raw.githubusercontent.com/AdguardTeam/FiltersRegistry/master/platforms/extension/safari/filters/17_optimized.txt", true),
-            ("https://raw.githubusercontent.com/AdguardTeam/AdguardFilters/master/BaseFilter/sections/general.txt", true),
-            ("https://filters.adtidy.org/extension/chromium/filters/101.txt", false),
-            ("https://raw.githubusercontent.com/AdguardTeam/FiltersRegistry/master/platforms/extension/safari/filters/118_optimized.txt", false),
-            ("https://raw.githubusercontent.com/uBlockOrigin/uAssets/master/filters/filters.txt", true),
-            ("https://cdn.jsdelivr.net/gh/uBlockOrigin/uAssetsCDN@main/filters/filters.txt", true),
-            ("http://ublockorigin.github.io/uAssets/filters/filters.txt", false),
-            ("https://raw.githubusercontent.com/uBlockOrigin/../other/repo/main/list.txt", false),
-            ("https://raw.githubusercontent.com/uBlockOrigin/%2e%2e/other/repo/main/list.txt", false),
+            ("https://filters.adtidy.org/extension/chromium/filters/2.txt", true), ("https://filters.adtidy.org/extension/ublock/filters/2_without_easylist.txt", true),
+            ("https://filters.adtidy.org/extension/ublock/filters/4.txt", true), ("https://filters.adtidy.org/ios/filters/20.txt", true),
+            ("https://filters.adtidy.org/ios/filters/101.txt", false), ("https://raw.githubusercontent.com/AdguardTeam/FiltersRegistry/master/platforms/extension/safari/filters/17_optimized.txt", true),
+            ("https://raw.githubusercontent.com/AdguardTeam/AdguardFilters/master/BaseFilter/sections/general.txt", true), ("https://filters.adtidy.org/extension/chromium/filters/101.txt",
```

**File**: `scripts/test_cloud_sync.swift` (modified, +81/-66)
```diff
@@ -6,18 +6,8 @@ import SwiftProtobuf
 // local/remote userscript reconciliation & policies, status policy, regex
 // redirect policy/merge/notifications, and duplicate userscript resolution & repair.
 
-private func expect(_ condition: Bool, _ message: String) {
-    if !condition { fputs("FAIL: \(message)\n", stderr); exit(1) }
-}
-
-private func makeRedirectRule(
-    id: UUID = UUID(),
-    pattern: String,
-    replacement: String,
-    excludePattern: String? = nil,
-    isEnabled: Bool = true,
-    isDocumentOnly: Bool = true
-) -> RegexRedirectPreference.Rule {
+private func expect(_ condition: Bool, _ message: String) { if !condition { fputs("FAIL: \(message)\n", stderr); exit(1) } }
+private func makeRedirectRule(id: UUID = UUID(), pattern: String, replacement: String, excludePattern: String? = nil, isEnabled: Bool = true, isDocumentOnly: Bool = true) -> RegexRedirectPreference.Rule {
     .init(id: id, pattern: pattern, replacement: replacement, excludePattern: excludePattern, isEnabled: isEnabled, isDocumentOnly: isDocumentOnly)
 }
 
@@ -76,6 +66,31 @@ struct CloudSyncSuite {
             canonicalize: { $0 == reg118 ? ep4 : $0 }, olderVersionsReconcile: { _ in false }, adoptLegacyAddresses: true
         )
         expect(adopted.selected == [ep4] && adopted.known == [ep4], "fresh 4.0 adopts moved 3.x lists")
+
+        // Mirror copies of built-in lists are refused by isImportable (ANT-2026-KYGS1H2N).
+        let uBlockAds = "https://ublockorigin.github.io/uAssetsCDN/filters/filters.min.txt"
+        let uBlockAdsMirror = "https://raw.githubusercontent.com/uBlockOrigin/uAssets/master/filters/filters.txt"
+        for copy in [uBlockAds, uBlockAdsMirror, uBlockAdsMirror + "/#copy"] {
+            expect(!CloudSyncCustomFilterReconciler.isImportable(copy, builtInURLs: [uBlockAds], canonicalize: { $0 }), "mirror copy rejected: \(copy)")
+        }
+        expect(CloudSyncCustomFilterReconciler.isImportable(uBlockAdsMirror, builtInURLs: [], canonicalize: { $0 }), "mirror importable without built-in")
+        expect(CloudSyncCustomFilterReconciler.isImportable("https://raw.githubusercontent.com/uBlockOrigin/uAssets/master/filters/other.txt", builtInURLs: [uBlockAds], canonicalize: { $0 }), "sibling on mirror host importable")
+
+        // Custom list folded into built-in enters baseline so remote deselection holds (ANT-2026-0CJ80U89).
+        let folded = CloudSyncCustomFilterReconciler.foldedBuiltInBaselineURLs(
+            baselineSelectedCustomURLs: [uBlockAdsMirror], currentCustomURLs: [], currentDeletedURLs: [],
+            remoteSelectedCustomURLs: [], builtInURLs: [URL(string: uBlockAds)!], canonicalize: { $0 }
+        )
+        expect(folded == [uBlockAds], "folded custom list included in built-in baseline")
+        let afterFoldDeselect = CloudSyncCustomFilterReconciler.remoteBuiltInSelection(
+            local: [uBlockAds], baseline: folded, remote: [], remoteKnown: [uBlockAds], remoteCustomURLs: [],
+            canonicalize: { $0 }, olderVersionsReconcile: { _ in false }
+        )
+        expect(afterFoldDeselect.selected.isEmpty, "folded built-in honors remote deselection")
+        expect(CloudSyncCustomFilterReconciler.foldedBuiltInBaselineURLs(
+            baselineSelectedCustomURLs: [uBlockAdsMirror], currentCustomURLs: [], currentDeletedURLs: [uBlockAdsMirror],
+            remoteSelectedCustomURLs: [], builtInURLs: [URL(string: uBlockAds)!], canonicalize: { $0 }
+        ).isEmpty, "locally deleted custom copy excluded from folded baseline")
     }
 
     // MARK: - 2. Local UserScripts
@@ -111,6 +126,11 @@ struct CloudSyncSuite {
         expect(CloudSyncLocalUserScriptReconciler.localScriptsNeverSyncedToUpload(localScripts: [a, b], remoteScripts: [b], deletedNames: [], deletedIdentities: [], lastSyncedNames: [], lastSyncedIdentities: []) == [a], "never synced upload")
         expect(CloudSyncLocalUserScriptReconciler.localScriptsToDeleteDuringRemoteApply(localScripts: [a, b], remoteScripts: [b], deletedNames: ["duplicate"], lastSyncedNames: ["duplicate"]).isEmpty, "identity protects from name tombstone")
 
+        // Identity tombstone blocks matching legacy identity-less remote by content hash or deletedIdentityNames (ANT-2026-2JH0VFDU).
+        let contentHashID = UserScriptImportIdentity.forContent(named.content)
+        expect(CloudSyncLocalUserScriptReconciler.remoteScriptsAllowedAfterTombstones([named], deletedNames: [], deletedIdentities: [contentHashID]).isEmpty, "content identity tombstone blocks legacy remote")
+        expect(CloudSyncLocalUserScriptReconciler.remoteScriptsAllowedAfterTombstones([named], deletedNames: [], deletedIdentities: ["file:/old.js"], deletedIdentityNames: ["legacy name"]).isEmpty, "deleted identity name blocks legacy remote")
+
         let suite = "CloudSyncSuite.LocalUserScript.\(UUID().uuidString)"
         let defaults = UserDefaults(suiteName: suite)!
         defer { defaults.removePersistentDomain(forName: suite) }
@@
```

**File**: `scripts/test_content_blocker_cache_fast_paths.swift` (modified, +3/-2)
```diff
@@ -85,7 +85,8 @@ struct ContentBlockerCacheFastPathsTests {
         let updatedDisabled = ["allowed.example", "second.example"]
         let updatedRun = try fastUpdate(updatedDisabled)
         let updatedText = String(decoding: try Data(contentsOf: outputURL), as: UTF8.self)
-        check(updatedRun.outputChanged && updatedRun.safariRulesCount == compiled.safariRulesCount && updatedText.contains("*second.example"),
+        check(updatedRun.outputChanged && updatedRun.safariRulesCount == compiled.safariRulesCount
+              && updatedText.contains("if-top-url") && updatedText.contains("second\\\\.example"),
               "changed disabledSites updates output and batches into single ignore rule")
         let updatedRepeat = try fastUpdate(updatedDisabled)
         check(!updatedRepeat.outputChanged && updatedRepeat.safariRulesCount == updatedRun.safariRulesCount,
@@ -136,7 +137,7 @@ struct ContentBlockerCacheFastPathsTests {
         check(largePrimed.outputChanged && largePrimed.safariRulesCount == 50_001, "50k base primes PublishedOutputState")
         let largeToggled = try fastUpdate(updatedDisabled + ["third.example"])
         let largeToggledText = String(decoding: try Data(contentsOf: outputURL), as: UTF8.self)
-        check(largeToggled.outputChanged && largeToggled.safariRulesCount == 50_001 && largeToggledText.contains("*third.example"),
+        check(largeToggled.outputChanged && largeToggled.safariRulesCount == 50_001 && largeToggledText.contains("third\\\\.example"),
               "verified 50k base toggles site without re-counting")
 
         try smallBase.write(to: baseURL, options: .atomic)
```

**File**: `scripts/test_content_blocker_pipeline.swift` (modified, +114/-319)
```diff
@@ -32,43 +32,30 @@ struct ContentBlockerPipelineTests {
         print("PASS: content blocker pipeline suite")
     }
 
-    // MARK: - Shared Helpers
-
-    private static func check(_ condition: Bool, _ message: String) {
-        guard condition else { fputs("FAIL: \(message)\n", stderr); exit(1) }
-    }
-
+    private static func check(_ condition: Bool, _ message: String) { guard condition else { fputs("FAIL: \(message)\n", stderr); exit(1) } }
     private static func checkEqual<T: Equatable>(_ actual: T, _ expected: T, _ message: String) {
-        guard actual == expected else {
-            fputs("FAIL: \(message)\nactual: \(actual)\nexpected: \(expected)\n", stderr)
-            exit(1)
-        }
+        guard actual == expected else { fputs("FAIL: \(message)\nactual: \(actual)\nexpected: \(expected)\n", stderr); exit(1) }
     }
-
-    private static func withTempContainer<T>(_ name: String, _ body: (URL, String) throws -> T) throws -> T {
+    private static func makeTempDir(_ name: String) throws -> (URL, String) {
         let group = "group.wblock.test.\(name).\(UUID().uuidString.prefix(8))"
-        let dir = FileManager.default.temporaryDirectory
-            .appendingPathComponent("wblock-\(name)-\(UUID().uuidString)", isDirectory: true)
+        let dir = FileManager.default.temporaryDirectory.appendingPathComponent("wblock-\(name)-\(UUID().uuidString)", isDirectory: true)
         try FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)
-        defer {
-            try? FileManager.default.removeItem(at: dir)
-            UserDefaults().removePersistentDomain(forName: group)
-        }
+        return (dir, group)
+    }
+    private static func withTempContainer<T>(_ name: String, _ body: (URL, String) throws -> T) throws -> T {
+        let (dir, group) = try makeTempDir(name)
+        defer { try? FileManager.default.removeItem(at: dir); UserDefaults().removePersistentDomain(forName: group) }
         return try body(dir, group)
     }
-
     private static func withTempContainerAsync<T>(_ name: String, _ body: (URL, String) async throws -> T) async throws -> T {
-        let group = "group.wblock.test.\(name).\(UUID().uuidString.prefix(8))"
-        let dir = FileManager.default.temporaryDirectory
-            .appendingPathComponent("wblock-\(name)-\(UUID().uuidString)", isDirectory: true)
-        try FileManager.default.createDirectory(at: dir, withIntermediateDirectories: true)
-        defer {
-            try? FileManager.default.removeItem(at: dir)
-            UserDefaults().removePersistentDomain(forName: group)
-        }
+        let (dir, group) = try makeTempDir(name)
+        defer { try? FileManager.default.removeItem(at: dir); UserDefaults().removePersistentDomain(forName: group) }
         return try await body(dir, group)
     }
-
+    private static func mkFilter(_ name: String, url: String? = nil, cat: FilterListCategory = .ads, custom: Bool = false, selected: Bool = true, rules: Int? = nil, updated: TimeInterval? = nil) -> FilterList {
+        FilterList(name: name, url: URL(string: url ?? "https://example.com/\(name).txt")!, category: cat, isCustom: custom, isSelected: selected,
+                   sourceRuleCount: rules, lastUpdated: updated.map { Date(timeIntervalSince1970: $0) })
+    }
     private static func writeFilter(_ filter: FilterList, _ text: String, in container: URL, bumpMtime: Bool = false) throws {
         let url = container.appendingPathComponent(ContentBlockerIncrementalCache.localFilename(for: filter))
         try text.write(to: url, atomically: true, encoding: .utf8)
@@ -77,116 +64,50 @@ struct ContentBlockerPipelineTests {
             try FileManager.default.setAttributes([.modificationDate: next], ofItemAtPath: url.path)
         }
     }
-
     private static func readRules(_ filename: String, in container: URL) throws -> [[String: Any]] {
-        let data = try Data(contentsOf: container.appendingPathComponent(filename))
-        return try JSONSerialization.jsonObject(with: data) as? [[String: Any]] ?? []
+        try JSONSerialization.jsonObject(with: Data(contentsOf: container.appendingPathComponent(filename))) as? [[String: Any]] ?? []
+    }
+    private static func compileTarget(_ filters: [FilterList], ordered: [FilterList]? = nil, target: ContentBlockerTargetInfo, all: [ContentBlockerTargetInfo]? = nil,
+                                      disabled: [String] = [], extra: String? = nil, group: String, container: URL) throws -> ContentBlockerService.ContentBlockerTargetOutcome {
+        try ContentBlockerService.compileTargetRules(
+            filters: filters, orderedSelectedFilters: ordered ?? ContentBlockerMappingService.orderedForCompilation(filters),
+            targetInfo: target, allTargets: all ?? [target], disabledSites: disabled, extraRulesText: extra, groupIdentifier: group, containerURL: container)
     }
-
-    // MARK: - Rule Analysis & AppliedRuleCounts (#675, #1169, #1199)
```

---

### Incident Patch 3: `6d715619` (2026-12-14)
**Commit Message**: fix(core): harden filter trust, DNR/removeparam bounds, userscripts, and core services

Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-0EYJ2DVK.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-0HX49HUT.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-0WGQEJYE.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-1UJJWS8W.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-2KY2MYH7.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-30VGZFR5.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-35MO4NNE.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-37W0RU3H.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-3A2X8CMP.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-3MYNIHU2.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-4H6XVYKU.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-4PGLOOZT.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-55YICUFK.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-2026-5UASFCGE.
Discovered by Anthropic's OSS Scanner, as vulnerability ANT-20

**File**: `wBlockCoreService/BlockedCountDNRRules.swift` (modified, +62/-38)
```diff
@@ -24,7 +24,7 @@ extension RemoveParamDNRRuleGenerator {
     /// Removeparam, redirects, GPC and the CSP rule must stay above this.
     public static let blockedCountPriority = 1
     /// Bump when `extractBlockedCountLines` changes, so cached lists rescan.
-    static let blockedCountExtractionFormat = 4
+    static let blockedCountExtractionFormat = 5
 
     /// Exception options that lift every block on the page, not just one host.
     private static let pageWideExceptionOptions: Set<String> = ["document", "doc", "urlblock", "genericblock", "all"]
@@ -66,24 +66,19 @@ extension RemoveParamDNRRuleGenerator {
         let isException = line.hasPrefix("@@")
         let body = isException ? String(line.dropFirst(2)) : line
         // A regex may contain `$`, and `$uritransform` replacements may contain `/$1/`.
-        // Find `/$` where the `/` is not escaped by a backslash, or fall back to last `$`.
+        // Single forward UTF-8 pass finds the last unescaped `/$` in O(n) without Substring copies.
         let regexOptionsStart: String.Index? = body.hasPrefix("/") ? {
-            var searchEnd = body.endIndex
-            while let range = body[..<searchEnd].range(of: "/$", options: .backwards) {
-                var backslashes = 0
-                var cursor = range.lowerBound
-                while cursor > body.startIndex {
-                    let prev = body.index(before: cursor)
-                    guard body[prev] == "\\" else { break }
-                    backslashes += 1
-                    cursor = prev
-                }
-                if backslashes % 2 == 0 {
-                    return body.index(before: range.upperBound)
-                }
-                searchEnd = range.lowerBound
+            let utf8 = body.utf8
+            var found: String.Index?
+            var escaped = false
+            var afterSlash = false
+            for index in utf8.indices {
+                let byte = utf8[index]
+                if afterSlash, byte == UInt8(ascii: "$") { found = index }
+                afterSlash = byte == UInt8(ascii: "/") && !escaped
+                escaped = byte == UInt8(ascii: "\\") && !escaped
             }
-            return nil
+            return found
         }() : nil
         let isRegex = body.hasPrefix("/") && (regexOptionsStart != nil
             || body.hasSuffix("/") && body.count > 1)
@@ -103,22 +98,25 @@ extension RemoveParamDNRRuleGenerator {
         if !names.isDisjoint(with: modifierExceptionOptions) { return [] }
         let sites = options.first { $0.name == "domain" }.flatMap { $0.value }
             .map { $0.split(separator: "|").map { $0.trimmingCharacters(in: .whitespaces).lowercased() } }
-        let includedSites = sites?.filter { !$0.hasPrefix("~") && isCountableHost($0) } ?? []
+        let includedSites = sites?.compactMap { site -> String? in
+            guard !site.hasPrefix("~"), let ascii = asciiDomain(site), isCountableHost(ascii) else { return nil }
+            return ascii
+        } ?? []
         // DNR cannot express negated or `name.*` sites. Widening such an
         // exception to everywhere only means fewer requests get counted.
         let scopedSites = sites != nil && includedSites.count == sites?.count ? includedSites : []
 
         if !names.isDisjoint(with: pageWideExceptionOptions) {
             if !includedSites.isEmpty { return includedSites.map { ["S", $0] } }
-            return anchoredHost(pattern).flatMap { isCountableHost($0) ? [["S", $0]] : nil } ?? []
+            return pageWideHost(from: pattern, isRegex: isRegex).map { [["S", $0]] } ?? []
         }
         if !names.isDisjoint(with: nonBlockingExceptionOptions) { return [] }
 
-        let host = isRegex ? nil : anchoredHost(pattern).flatMap { isCountableHost($0) ? $0 : nil }
+        let host = isRegex ? nil : anchoredHost(pattern).flatMap { asciiDomain($0) }.flatMap { isCountableHost($0) ? $0 : nil }
         let urlFilter = !isRegex && isCountableURLFilter(pattern) ? pattern : ""
         if host == nil, isCatchAll(pattern) || isRegex,
            let targets = options.first(where: { $0.name == "to" })?.value {
-            let hosts = targets.split(separator: "|").map { $0.lowercased() }.filter(isCountableHost)
+            let hosts = targets.split(separator: "|").compactMap { asciiDomain(String($0)) }.filter(isCountableHost)
             if !hosts.isEmpty { return hosts.map { ["E", $0, "", scopedSites.joined(separator: "|")] } }
         }
         // Widened to everywhere, a catch-all like `*` or `|http` would
@@ -155,8 +153,42 @@ extension RemoveParamDNRRuleGenerator {
         return ["P", host, pattern, Set(types).sorted().joined(separator: ","), flag]
     }
 
+    /// Extracts a countable ASCII host from `||host`, URL-form (`|https://host/`, `https://host/`, `://host/`),
+    /// or simple anchored regex (`/^https?:\/\/host\//`) `$document` exceptions so counting copies never override them.
+    private static func pageWideHo
```

**File**: `wBlockCoreService/BuiltInUserScripts.swift` (modified, +6/-0)
```diff
@@ -56,6 +56,12 @@ enum BuiltInUserScripts {
     static let popupBlockerName = "AdGuard Popup Blocker"
     static let popupBlockerStableURL =
         "https://userscripts.adtidy.org/release/popup-blocker/2.5/popupblocker.user.js"
+    /// Release and beta builds, which the extension runs in the page itself. Keep in
+    /// step with POPUP_BLOCKER_URLS in userscript-injector.js.
+    static let popupBlockerURLs: Set<String> = [
+        popupBlockerStableURL,
+        "https://userscripts.adtidy.org/beta/popup-blocker/2.5/popupblocker.user.js"
+    ]
     static let adGuardExtraURL =
         "https://userscripts.adtidy.org/release/adguard-extra/1.0/adguard-extra.user.js"
     static let adGuardExtraHostManifestURL =
```

**File**: `wBlockCoreService/CompilationScope.swift` (modified, +18/-0)
```diff
@@ -69,6 +69,24 @@ final class CompilationScope: @unchecked Sendable {
         return entries.count
     }
 
+    private final class Reading<Value> {
+        let value: Value
+        init(_ value: Value) { self.value = value }
+    }
+
+    /// Reads external plan state (list files, file keys, carve-outs, cosmetic sites)
+    /// once per active scope so concurrent edits cannot split blockers across plans.
+    /// Does not affect `entryCount`, caches `nil` optionals, and runs directly outside a scope.
+    static func reading<Value>(_ key: String, _ read: () -> Value) -> Value {
+        guard let scope = current else { return read() }
+        scope.lock.lock()
+        defer { scope.lock.unlock() }
+        if let known = scope.auxValues[key] as? Reading<Value> { return known.value }
+        let value = read()
+        scope.auxValues[key] = Reading(value)
+        return value
+    }
+
     func cachedAux<Key: Hashable, Value>(_ key: Key, _ compute: () -> Value) -> Value {
         lock.lock()
         if let existing = auxValues[key] as? Value {
```

**File**: `wBlockCoreService/ConditionalEvaluator.swift` (modified, +13/-10)
```diff
@@ -61,54 +61,57 @@ public enum ConditionalEvaluator {
         return result
     }
 
-    /// Strips the `!#if ` prefix and delegates to `evaluateExpression(_:)`.
+    private static let maxConditionLength = 4096
+    private static let maxExpressionDepth = 64
+
+    /// Strips the `!#if ` prefix and delegates to `evaluateExpression(_:depth:)`.
     private static func evaluateCondition(_ ifLine: String) -> Bool {
         let prefix = "!#if "
         guard ifLine.hasPrefix(prefix) else { return false }
         let expression = String(ifLine.dropFirst(prefix.count))
             .trimmingCharacters(in: .whitespaces)
-        guard !expression.isEmpty else { return false }
-        return evaluateExpression(expression)
+        guard !expression.isEmpty, expression.utf8.count <= maxConditionLength else { return false }
+        return evaluateExpression(expression, depth: 0)
     }
 
     /// Recursively evaluates a boolean expression.
     ///
     /// Precedence (lowest to highest): `||`, `&&`, `!`, parentheses.
     /// Parentheses are resolved first by substituting the innermost group, then recursing.
-    private static func evaluateExpression(_ raw: String) -> Bool {
+    private static func evaluateExpression(_ raw: String, depth: Int) -> Bool {
         let expr = raw.trimmingCharacters(in: .whitespaces)
-        guard !expr.isEmpty else { return false }
+        guard !expr.isEmpty, depth < maxExpressionDepth else { return false }
 
         // Step 1: Resolve innermost parenthesized group first (highest precedence)
         if let openIdx = expr.lastIndex(of: "("),
            let afterOpen = expr.index(openIdx, offsetBy: 1, limitedBy: expr.endIndex),
            let closeIdx = expr[afterOpen...].firstIndex(of: ")") {
             let inner = String(expr[afterOpen..<closeIdx])
-            let innerResult = evaluateExpression(inner)
+            let innerResult = evaluateExpression(inner, depth: depth + 1)
             let before = expr[..<openIdx]
             let after = expr[expr.index(after: closeIdx)...]
             let rebuilt = before + (innerResult ? "true" : "false") + after
-            return evaluateExpression(String(rebuilt))
+            return evaluateExpression(String(rebuilt), depth: depth + 1)
         }
 
         // Step 2: OR has lowest precedence — split on first occurrence
         if let orRange = expr.range(of: "||") {
             let left = String(expr[..<orRange.lowerBound]).trimmingCharacters(in: .whitespaces)
             let right = String(expr[orRange.upperBound...]).trimmingCharacters(in: .whitespaces)
-            return evaluateExpression(left) || evaluateExpression(right)
+            return evaluateExpression(left, depth: depth + 1) || evaluateExpression(right, depth: depth + 1)
         }
 
         // Step 3: AND
         if let andRange = expr.range(of: "&&") {
             let left = String(expr[..<andRange.lowerBound]).trimmingCharacters(in: .whitespaces)
             let right = String(expr[andRange.upperBound...]).trimmingCharacters(in: .whitespaces)
-            return evaluateExpression(left) && evaluateExpression(right)
+            return evaluateExpression(left, depth: depth + 1) && evaluateExpression(right, depth: depth + 1)
         }
 
         // Step 4: NOT — only recognised at position 0
         if expr.hasPrefix("!") {
             let operand = String(expr.dropFirst()).trimmingCharacters(in: .whitespaces)
-            return !evaluateExpression(operand)
+            return !evaluateExpression(operand, depth: depth + 1)
         }
 
         // wbe supports both AdGuard and uBO syntax. Unknown flags are false.
```

**File**: `wBlockCoreService/ContentBlockerReloadPolicy.swift` (modified, +3/-1)
```diff
@@ -47,6 +47,7 @@ public enum ContentBlockerReloadPolicy {
         _ targets: [ContentBlockerTargetInfo],
         groupIdentifier: String,
         maxConcurrent: Int = 1,
+        failIfPaused: Bool = false,
         reload: (@Sendable (ContentBlockerTargetInfo) async -> ContentBlockerService.ReloadAttemptResult)? = nil,
         onResult: (TargetReload) async -> Void = { _ in }
     ) async -> (results: [TargetReload], durationMs: Int) {
@@ -55,7 +56,8 @@ public enum ContentBlockerReloadPolicy {
             await ContentBlockerService.reloadIfNeeded(
                 identifier: target.bundleIdentifier,
                 targetRulesFilename: target.rulesFilename,
-                groupIdentifier: groupIdentifier
+                groupIdentifier: groupIdentifier,
+                failIfPaused: failIfPaused
             )
         }
         var results: [TargetReload] = []
```

**File**: `wBlockCoreService/CosmeticFilteringPreference.swift` (modified, +13/-1)
```diff
@@ -9,6 +9,7 @@
 //
 
 import Foundation
+internal import WBEngine
 
 public enum CosmeticFilteringPreference {
     public static let storageKey = "cosmeticFilteringEnabled"
@@ -110,7 +111,8 @@ public enum CosmeticFilteringPreference {
                 hostUTF8.formIndex(after: &hostIndex)
                 prefixUTF8.formIndex(after: &prefixIndex)
             }
-            if matched, hostUTF8[hostIndex] == UInt8(ascii: ".") {
+            if matched, hostUTF8[hostIndex] == UInt8(ascii: "."),
+               isDomainEnding(normalizedHost[hostUTF8.index(after: hostIndex)...], of: normalizedHost) {
                 return true
             }
 
@@ -124,6 +126,16 @@ public enum CosmeticFilteringPreference {
         return false
     }
 
+    /// Whether `ending` is exactly the public suffix of `host`. What follows
+    /// the name in a `name.*` entry is a domain ending and nothing more:
+    /// `name.co.uk` is covered, `name.evil.com` is not.
+    private static func isDomainEnding(_ ending: Substring, of host: String) -> Bool {
+        guard let root = WBEngine.registrableDomain(of: host),
+              let dot = root.firstIndex(of: ".")
+        else { return false }
+        return root[root.index(after: dot)...] == ending
+    }
+
     public enum OverrideState: String, Sendable, Equatable {
         case none
         case included
```

**File**: `wBlockCoreService/DisabledSitesNormalizer.swift` (modified, +7/-0)
```diff
@@ -20,6 +20,13 @@ public enum DisabledSitesNormalizer {
         if let portStart = candidate.firstIndex(of: ":") {
             candidate = String(candidate[..<portStart])
         }
+        // Strip a single trailing ASCII DNS root dot on hostnames ("example.com." -> "example.com").
+        if candidate.hasSuffix(".") {
+            let withoutDot = String(candidate.dropLast())
+            if !isIPv4Address(withoutDot) {
+                candidate = withoutDot
+            }
+        }
         // Every site entry already covers its subdomains, so "*.example.com"
         // means the same as "example.com" (#870).
         if candidate.hasPrefix("*.") {
```

**File**: `wBlockCoreService/FilterDiffUpdater.swift` (modified, +20/-8)
```diff
@@ -79,6 +79,8 @@ public struct FilterDiffPatchBlock: Sendable, Equatable {
 
 /// Pure parser + applier for uBlock-Origin-style differential updates.
 public enum FilterDiffUpdater {
+    /// Upper bound on lines in a baseline or patch (2x maxRules) so line-feed bodies cannot exhaust memory.
+    public static let maxLines = 2_000_000
     /// Parses `! Diff-Path:`, `! Diff-Name:` and `! Diff-Expires:` from the first
     /// ~1 KB of a filter list's raw text.
     ///
@@ -179,7 +181,7 @@ public enum FilterDiffUpdater {
     /// Parses a `.patch` file into a map of `diff-name` -> block. Returns `nil`
     /// if the file contains no valid block (or any block is structurally invalid).
     public static func parsePatchFile(_ patchText: String) -> [String: FilterDiffPatchBlock]? {
-        let diffLines = splitLF(patchText)
+        guard let diffLines = splitLF(patchText) else { return nil }
         let lineCount = diffLines.count
         var index = 0
         var result: [String: FilterDiffPatchBlock] = [:]
@@ -189,11 +191,15 @@ public enum FilterDiffUpdater {
             index += 1
             if !line.hasPrefix("diff ") { continue }
 
-            let tokens = line.split(omittingEmptySubsequences: true, whereSeparator: { $0.isWhitespace })
             var name: String?
             var checksum: String?
             var declaredLines = 0
-            for token in tokens {
+            // Stream tokens in place so an overlong diff header cannot allocate an array of Substrings.
+            var rest = line
+            while let start = rest.firstIndex(where: { !$0.isWhitespace }) {
+                let end = rest[start...].firstIndex(where: { $0.isWhitespace }) ?? rest.endIndex
+                let token = rest[start..<end]
+                rest = rest[end...]
                 guard let colonIndex = token.firstIndex(of: ":") else { continue }
                 let key = token[..<colonIndex]
                 if key.isEmpty { continue }
@@ -225,7 +231,8 @@ public enum FilterDiffUpdater {
             } else {
                 blockText = ""
             }
-            index += declaredLines
+            // Advance by the clamped count so an attacker-supplied `lines:` value cannot overflow Int.
+            index += available
 
             if result[resolvedName] == nil {
                 result[resolvedName] = FilterDiffPatchBlock(
@@ -245,8 +252,7 @@ public enum FilterDiffUpdater {
     public static func applyRCSDiff(_ rcsDiff: String, to baseline: String) -> String? {
         // Match uBO: split on `\n` only (preserves a trailing empty element when
         // the baseline ends with a newline, which acts as a sentinel for appends).
-        let baseLines = splitLF(baseline)
-        let diffLines = splitLF(rcsDiff)
+        guard let baseLines = splitLF(baseline), let diffLines = splitLF(rcsDiff) else { return nil }
         let diffCount = diffLines.count
 
         var output: [Substring] = []
@@ -350,16 +356,22 @@ public enum FilterDiffUpdater {
         return try! NSRegularExpression(pattern: pattern, options: [])
     }()
 
-    private static func splitLF(_ text: String) -> [Substring] {
+    /// Splits `text` on `\n` only. Returns nil when it has more than `maxLines` lines.
+    private static func splitLF(_ text: String) -> [Substring]? {
         var text = text
         text.makeContiguousUTF8()
         let utf8 = text.utf8
+        var lineFeeds = 0
+        for byte in utf8 where byte == 0x0A {
+            lineFeeds += 1
+            guard lineFeeds < maxLines else { return nil }
+        }
         func line(_ from: Int, _ to: Int) -> Substring {
             text[utf8.index(utf8.startIndex, offsetBy: from)..<utf8.index(utf8.startIndex, offsetBy: to)]
         }
         return utf8.withContiguousStorageIfAvailable { bytes in
             var result: [Substring] = []
-            result.reserveCapacity(max(16, bytes.count / 48))
+            result.reserveCapacity(lineFeeds + 1)
             var start = 0
             for i in 0..<bytes.count where bytes[i] == 0x0A {
                 result.append(line(start, i))
```

#### Recent Merged Pull Requests:
- **PR #1269** (2026-12-15): perf(extension): cut iOS DNR/userscript memory spikes and cold-start storms (@huseyinbal05)
- **PR #1268** (2026-12-14): fix: address Anthropic OSS Scanner findings across engine, extension, core, and app (-10.7k LOC) (@0xCUB3)
- **PR #1263** (2026-12-13): Reduce iOS apply memory, eliminate double compiles, and make background scans no-compile (@huseyinbal05)
- **PR #1261** (2026-12-13): perf(dnr): isolate disabled-site rules and skip advanced rules on site toggles (@huseyinbal05)
- **PR #1260** (2026-12-13): perf(extension): host-key rule cache and eliminate double XPC on stale hits (@huseyinbal05)
- **PR #1253** (2026-12-12): Replace the redundant Apply Now button with inline redirect save feedback (@0xCUB3)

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

## X. app): roll back partial content-blocking pause outputs on failed resume

**RULE**:
When implementing operations in `wBlock/AppFilterManager+ApplyPipeline.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in 0xCUB3/wBlock. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `75da185e`: app): roll back partial content-blocking pause outputs on failed resume. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `wBlock/AppFilterManager+ApplyPipeline.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
                let failureDescription = statusDescription
                if wasContentBlockingPaused {
                    _ = await clearAllExtensionsAndEngine(ignoringCancellation: true)
                } else if priorPaused.contains(.filters) || priorPaused.contains(.elementZapper) {
                    if !Task.isCancelled && !ApplyCancellation.isCancelled {
                        await applyChangesUnlocked(allowUserInteraction: false, prepareState: false, skipPreApplyUpdates: true, allowPausedResume: false)
                    }
                    if !lastApplySucceeded {
                        _ = await clearAllExtensionsAndEngine(ignoringCancellation: true)
                        markNonSelectionChangesPending(persist: false)
                    }
                }
                hasError = true
                statusDescription = failureDescription.isEmpty
                    ? LocalizedStrings.text("Failed to resume blocking.", comment: "Apply pipeline resume failure status")
                    : failureDescription
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
                if wasContentBlockingPaused { _ = await clearAllExtensionsAndEngine(ignoringCancellation: true) }
                if statusDescription.isEmpty {
                    statusDescription = LocalizedStrings.text("Failed to resume blocking.", comment: "Apply pipeline resume failure status")
                }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `75da185e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
