# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: facebook-folly-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "facebook-folly-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T21:09:20.513Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-facebook-folly-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [facebook-folly-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T21:09:20.513Z`  
> **Learning ID**: `LEARN-EVO-facebook-folly-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), F (Design Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from facebook-folly-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/facebook-folly-learnings.md`  
> **Source**: github ([https://github.com/facebook/folly](https://github.com/facebook/folly))  
> **Source Version**: `edf4ac3b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T21:09:01.186Z  
> **Learning ID**: `learn-github-meta-folly`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): meta/folly

> **Canonical Artifact**: `07_PROJECT_LEARNING/facebook-folly-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/facebook/folly](https://github.com/facebook/folly))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-04T21:09:01.177Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `meta/folly`
- **Description**: An open-source C++ library developed and used at Facebook.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 30579 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `folly/BenchmarkUtil.cpp`
```
/*
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

#include <folly/BenchmarkUtil.h>

#include <array> // @manual
#include <filesystem>
#include <fstream>
#include <limits>
#include <stdexcept>
#include <string>

#include <fmt/format.h>

#include <folly/lang/Align.h>
#include <folly/lang/Exception.h>
#include <folly/portability/Sched.h>
#include <folly/portability/Windows.h>
#include <folly/system/arch/x86.h>

#if defined(__APPLE__) || defined(__FreeBSD__)
#include <sys/sysctl.h>
#endif

namespace folly {

namespace detail {

size_t bm_llc_size_fallback() {
#if defined(__linux__)

  /// sysctl is deprecated on Linux; walk sysfs

  int cpu = sched_getcpu();
  if (cpu < 0) {
    return 0;
  }

  auto dir = std::filesystem::path(
      fmt::format("/sys/devices/system/cpu/cpu{}/cache", cpu));

  size_t size = 0;
  for (const auto& entry : std::filesystem::directory_iterator(dir)) {
    if (entry.path().filename().native().starts_with("index")) {
      std::ifstream size_ifs(entry.path() / "size");
      std::string size_str;
      size_ifs >> size_str;
      size_t size_num = std::stoul(size_str);
      if (size_str.back() == 'K') {
        size_num *= 1024;
      } else if (size_str.back() == 'M') {
        size_num *= 1024 * 1024;
      }
      size = std::max(size, size_num);
    }
  }

  return size;

#elif defined(__APPLE__) || defined(__FreeBSD__)

  auto names = std::array{
      "hw.l3cachesize", // FreeBSD, Intel Mac
      "hw.l2cachesize", // Apple Silicon
  };
  for (auto name : names) {
    uint64_t size = 0;
    size_t len = sizeof(size);
    if (sysctlbyname(name, &size, &len, NULL, 0) == 0 && size > 0) {
      return size;
    }
  }

  return 0;

#elif defined(_WIN32)

  DWORD length = 0;
  GetLogicalProcessorInformation(nullptr, &length);
  if (GetLastError() != ERROR_INSUFFICIENT_BUFFER || length == 0) {
    return 0;
  }
  if (length % sizeof(SYSTEM_LOGICAL_PROCESSOR_INFORMATION) != 0) {
    return 0;
  }

  size_t const count = length / sizeof(SYSTEM_LOGICAL_PROCESSOR_INFORMATION);
  std::vector<SYSTEM_LOGICAL_PROCESSOR_INFORMATION> infos(count);
  if (!GetLogicalProcessorInformation(infos.data(), &length)) {
    return 0;
  }

  size_t size = 0;
  for (auto const& info : infos) {
    if (info.Relationship == RelationCache) {
      size = std::max<size_t>(size, info.Cache.Size);
    }
  }
  return size;

#else

  return 0;

#endif
}

} // namespace detail

size_t bm_llc_size() {
  return kIsArchX86 || kIsArchAmd64
      ? folly::x86_cpuid_get_llc_cache_info().cache_size()
      : detail::bm_llc_size_fallback();
}

void bm_llc_evict(size_t value) {
  constexpr auto words_per_line =
      folly::hardware_constructive_interference_size / sizeof(size_t);
  static_assert(words_per_line > 0);

  static auto const word_count = [] {
    auto const llc_size = bm_llc_size();
    if (llc_size == 0) {
      throw_exception<std::runtime_error>("Unable to determine LLC size");
    }
    auto const max_llc_bytes =
        align_floor(std::numeric_limits<size_t>::max() / 2, sizeof(size_t));
    if (llc_size > max_llc_bytes) {
      throw_exception<std::length_error>("LLC eviction region is too large");
    }
    auto const llc_words =
        align_ceil(llc_size, sizeof(size_t)) / sizeof(size_t);
    return 2 * llc_words;
  }();
  static std::unique_ptr<size_t volatile[]> const region{
      new size_t[word_count]};
  detail::bm_llc_evict_touch({region.get(), word_count}, words_per_line, value);
}

void detail::bm_llc_evict_touch(
    std::span<size_t volatile> region, size_t words_per_line, size_t value) {
  for (size_t i = 0; i < region.size(); i += words_per_line) {
    region[i] = value;
  }
  if (!region.empty()) {
    region.back() = value;
  }
}

} // namespace folly

```

### Core Architecture Module: `folly/BenchmarkUtil.h`
```
/*
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

#pragma once

#include <span>

#include <folly/Portability.h>
#include <folly/lang/Hint.h>

namespace folly {

/**
 * Call doNotOptimizeAway(var) to ensure that var will be computed even
 * post-optimization.  Use it for variables that are computed during
 * benchmarking but otherwise are useless. The compiler tends to do a
 * good job at eliminating unused variables, and this function fools it
 * into thinking var is in fact needed.
 *
 * Call makeUnpredictable(var) when you don't want the optimizer to use
 * its knowledge of var to shape the following code.  This is useful
 * when constant propagation or power reduction is possible during your
 * benchmark but not in real use cases.
 */

template <class T>
FOLLY_ALWAYS_INLINE void doNotOptimizeAway(const T& datum) {
  compiler_must_not_elide(datum);
}

template <typename T>
FOLLY_ALWAYS_INLINE void makeUnpredictable(T& datum) {
  compiler_must_not_predict(datum);
}

namespace detail {
size_t bm_llc_size_fallback();

/// bm_llc_evict_touch
///
/// Writes the first word of each stride and the last word of the region.
/// words_per_line must be positive.
void bm_llc_evict_touch(
    std::span<size_t volatile> region, size_t words_per_line, size_t value);
} // namespace detail

/// bm_llc_size
///
/// Calculates the size of the LLC (Last Level Cache, typically L3 on x86-64).
size_t bm_llc_size();

/// bm_llc_evict
///
/// Applies cache pressure with a region twice the detected LLC size.
/// Eviction is best effort, not a guarantee that subsequent accesses reach
/// DRAM.
void bm_llc_evict(size_t value);

} // namespace folly

```

### Core Architecture Module: `folly/ConcurrentBSkipList-detail.h`
```
/*
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

// ConcurrentBSkipList-detail.h — Internal seqlock primitive, node types, and
// allocator support for ConcurrentBSkipList. Included by ConcurrentBSkipList.h.
// Do NOT include directly.

#pragma once

#include <array>
#include <atomic>
#include <cstddef>
#include <cstdint>
#include <cstring>
#include <limits>
#include <memory>
#include <optional>
#include <type_traits>
#include <utility>
#include <variant>

#include <glog/logging.h>
#include <folly/Portability.h>
#include <folly/Utility.h>
#include <folly/lang/Align.h>
#include <folly/portability/Asm.h>
#include <folly/synchronization/RWSpinLock.h>
#include <folly/synchronization/RelaxedAtomic.h>
#include <folly/synchronization/SanitizeThread.h>

namespace folly {
// Separate (SoA): parallel keys_[] and payloads_[] arrays.
// Inline (AoS): interleaved {key, payload} records per slot.
enum class LeafStoragePolicy {
  Separate,
  Inline,
};

// How Skipper reads a key slot under concurrent writes. Default per T:
//   trivially-copyable + lock-free hardware atomic (≤8B) -> RelaxedAtomic
//   otherwise                                            -> Locked
enum class KeyReadPolicy {
  // Acquire the leaf shared mutex on every read. Always correct.
  Locked,
  // Atomic load (relaxed). T must be hardware-atomic + trivially copyable
  // (e.g. uint32_t, uint64_t, 16B struct on x86 with cmpxchg16b).
  RelaxedAtomic,
};

template <
    typename,
    typename,
    int,
    folly::KeyReadPolicy,
    folly::LeafStoragePolicy,
    typename>
class ConcurrentBSkipList;
} // namespace folly

namespace folly::bskip_detail {

// ---------------------------------------------------------------------------
// Seqlock for ConcurrentBSkipList OLC reader/writer bracketing.
//
// Standard seqlock protocol:
//   Writer: store(version+1, relaxed) → fence(release) → write data →
//           store(version+2, release)
//   Reader: load(version, acquire) → read data → fence(acquire) →
//           load(version, relaxed) → compare
//
// Key design choices:
//   - Typed field access (AtomicSlot<T>) instead of byte-at-a-time
//     memcpy. A 16-byte key read is one vmovdqa/ldp instruction.
//     Possible because we restrict keys to hardware-atomic types
//     (static_assert in InternalTraits).
//   - Spin-retry on odd version (writer in flight) before returning
//     to the caller, sized to absorb brief alloc-free insert epochs.
//   - RAII WriteGuard tied to the node's seqlock lifetime.
//
// Writers must be externally synchronized (node mutex held).
// ---------------------------------------------------------------------------

class Seqlock {
 public:
  class WriteGuard : folly::NonCopyableNonMovable {
   public:
    explicit WriteGuard(Seqlock& seq) : seq_(seq) { seq_.beginWrite(); }
    ~WriteGuard() { seq_.endWrite(); }

   private:
    Seqlock& seq_;
  };

  // NOTE: caller must hold the node mutex for the lifetime of this guard.
  // Only one writer may increment the seqlock at a time.
  [[nodiscard]] WriteGuard writeGuard() { return WriteGuard{*this}; }

  template <int kReadSpins>
  uint32_t readBegin() const {
    if constexpr (kReadSpins > 0) {
      for (int spin = 0; spin < kReadSpins; ++spin) {
        uint32_t v = version_.load(std::memory_order_acquire);
        if (!(v & 1)) {
          return v;
        }
        folly::asm_volatile_pause();
      }
    }
    return version_.load(std::memory_order_acquire);
  }

  bool validate(uint32_t v) const {
    std::atomic_thread_fence(std::memory_order_acquire);
    return version_.load(std::memory_order_relaxed) == v;
  }

  bool isInWriteEpoch() const noexcept {
    return (version_.load(std::memory_order_relaxed) & 1u) != 0;
  }

  // Writer is externally synchronized (node mutex held). Relaxed store is
  // sufficient; the release fence orders it before subsequent data writes.
  void beginWrite() {
    uint32_t prev = version_.load(std::memory_order_relaxed);
    DCHECK_EQ(prev & 1u, 0u) << "beginWrite while already in write epoch";
    DCHECK_LT(prev, std::numeric_limits<uint32_t>::max() - 1)
        << "version overflow";
    version_.store(prev + 1, std::memory_order_relaxed);
    std::atomic_thread_fence(std::memory_order_release);
  }

  void endWrite() {
    version_.store(
        version_.load(std::memory_order_relaxed) + 1,
        std::memory_order_release);
  }

  void annotateVersionField(const char* file, int line) const {
    annotate_benign_race_sized(
        &version_,
        sizeof(version_),
        "BSkipList OLC: seqlock version field",
        file,
        line);
  }

 private:
  mutable std::atomic<uint32_t> version_;
};

// ---------------------------------------------------------------------------
// Node types, storage primitives, and allocator support
// ---------------------------------------------------------------------------

// Zero-size payload slot for [[no_unique_address]] in void-payload templates.
using Empty = std::monostate;

enum class BSkipTestHookEvent {
  ProbeNextLeafLoadNext,
  ProbeNextLeafValidateNext,
  OlcLoadNext,
  LeafKeyPostLoadValidate,
  SplitPublishComplete,
};

// Signature defined unconditionally so callers compile regardless of whether
// FOLLY_BSKIP_TEST_HOOKS is set; only bodies depend on the macro.
using BSkipTestHook = void (*)(
    BSkipTestHookEvent event,
    std::memory_order order,
    const void* node,
    const void* peer);

#ifdef FOLLY_BSKIP_TEST_HOOKS
inline std::atomic<BSkipTestHook> gBSkipTestHook{nullptr};

FOLLY_ALWAYS_INLINE void setBSkipTestHook(BSkipTestHook hook) {
  gBSkipTestHook.store(hook, std::memory_order_relaxed);
}

FOLLY_ALWAYS_INLINE void invokeBSkipTestHook(
    BSkipTestHookEvent event,
    std::memory_order order,
    const void* node,
    const void* peer) {
  if (auto hook = gBSkipTestHook.load(std::memory_order_relaxed)) {
    hook(event, order, node, peer);
  }
}
#else
FOLLY_ALWAYS_INLINE void setBSkipTestHook(BSkipTestHook) {}
FOLLY_ALWAYS_INLINE void invokeBSkipTestHook(
    BSkipTestHookEvent, std::memory_order, const void*, const void*) {}
#endif

// Tuning knobs separated from InternalTraits so they can be adjusted without
// touching the Traits template parameter set.
struct BSkipTuning {
  // Same-leaf optimistic-miss retries before broader escalation. Sized to
  // absorb a brief writer epoch.
  static constexpr int kSeqlockRetries = 3;
  // Cached-path OLC + one root-reload retry before falling back to locked HOH.
  static constexpr int kOlcAttempts = 2;
  // Spin budget for an active writer before AdaptiveReadGuard takes the
  // shared lock. ARM: fewer spins because isb is heavier than x86 pause.
  static constexpr int kReadSpins = folly::kIsArchAArch64 ? 48 : 256;
};

// ---------------------------------------------------------------------------
// Storage primitive for optimistic-read paths. Locked-mode uses plain T
// (leaf mutex provides exclusion); optimistic mode uses AtomicSlot<T>.
// ---------------------------------------------------------------------------

// Lock-free read slot for hardware-atomic T. The atomic load instruction
// IS the bracket: a writer's store either fully precedes or fully follows
// the reader's load and never tears. Readers need no surrounding protocol.
//
// Wraps folly::relaxed_atomic<T>; synthesized copy/move ops let
// std::array element-assignment compile in splitKeys/moveChildren (raw
// std::atomic isn't copyable).
//
// Alignment inherits from std::atomic<T> and is STRICTER than alignof(T)
// when the lock-free instruction is wider than T's natural alignment
// (e.g. 16-byte cmpxchg16b on an 8-byte-aligned 16-byte struct). Do NOT
// replace this wrapper with std::atomic_ref<T> over raw T storage:
// atomic_ref surrenders that alignment guarantee back to the caller AND
// regressed children_ traversal on 16B-key benchmarks (misaligned loads).
template <typename T>
struct AtomicSlot {
  AtomicSlot() = default;
  ~AtomicSlot() = default;
  /* implicit */ AtomicSlot(const T& v) : val_(v) {}
  AtomicSlot(const AtomicSlot& o) : val_(o.val_.load()) {}
  AtomicSlot(AtomicSlot&& o) noexcept : val_(o.val_.load()) {}
  AtomicSlot& operator=(const AtomicSlot& o) {
    val_.store(o.val_.load());
    return *this;
  }
  AtomicSlot& operator=(AtomicSlot&& o) noexcept {
    val_.store(o.val_.load());
    return *this;
  }
  AtomicSlot& operator=(const T& v) {
    val_.store(v);
    return *this;
  }
  /* implicit */ operator T() const { return val_.load(); }

  folly::relaxed_atomic<T> val_;
};

// Non-void PayloadT only (InternalTraits gates instantiation).
template <typename KeyStorage, typename PayloadT>
struct InlineLeafRecord {
  KeyStorage key{};
  PayloadT payload{};
};

namespace detail_hw_atomic {
// Concept so the && short-circuits: std::atomic<void>::is_always_lock_free
// is ill-formed, but trivially_copyable<void> fails first.
template <typename T>
concept Check =
    std::is_trivially_copyable_v<T> && std::atomic<T>::is_always_lock_free;
} // namespace detail_hw_atomic

template <typename T>
inline constexpr bool kIsHardwareAtomic = detail_hw_atomic::Check<T>;

// Optimistic readers may call Comp on stale-but-complete key values
// (hw-atomic guarantees no tearing). The comparator must be safe on any
// complete value — no pointer dereferences, no side effects.
template <typename T>
inline constexpr folly::KeyReadPolicy kDefaultReadPolicy = kIsHardwareAtomic<T>
    ? 
```

### Core Architecture Module: `folly/ConcurrentBSkipList.h`
```
/*
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

// Concurrent B-tree/skip-list hybrid: HOH writes; reads escalate optimistic
// leaf scan → OLC descent → locked HOH.
//
// Level 0 = leaves; higher levels = routing keys + children. B is per-node
// key capacity; P is the promotion denominator (see topLevelForKey).
//
// Requirements on T: specialize std::numeric_limits (min/max are reserved
// sentinels). Hash must be deterministic across the container's lifetime.
//
// Most users want the named aliases at the bottom: ConcurrentBSkipSet,
// ConcurrentBSkipMap, ConcurrentBSkipInlineMap.
//
// Locking:
//   - HOH always couples locks top-down; horizontal moves crab.
//   - growthLock_ never overlaps any HOH lock.
//   - remove() tombstones; nodes are never reclaimed.
//
// Thread-safe: add, remove, contains, find, updatePayload, addOrUpdate.
// Skipper is safe against concurrent list mutation; one Skipper per thread.
// Destructor is not thread-safe.

#pragma once

#include <array>
#include <atomic>
#include <cstdint>
#include <functional>
#include <limits>
#include <memory>
#include <mutex>
#include <optional>
#include <shared_mutex>
#include <type_traits>
#include <utility>
#include <variant>

#include <glog/logging.h>
#include <folly/CPortability.h>
#include <folly/ConcurrentBSkipList-detail.h>
#include <folly/MicroLock.h>
#include <folly/Utility.h>
#include <folly/lang/Align.h>
#include <folly/lang/Assume.h>
#include <folly/small_vector.h>
#include <folly/synchronization/RWSpinLock.h>
#include <folly/synchronization/RelaxedAtomic.h>

namespace folly {
// add()/addOrUpdate() collapse this to bool via didInsert(); use directly
// to distinguish Updated from AlreadyPresent.
enum class BSkipInsertOutcome {
  // didInsert() == true:
  Inserted,
  Revived,
  // didInsert() == false:
  Updated,
  AlreadyPresent,
};

constexpr bool didInsert(BSkipInsertOutcome outcome) {
  return outcome == BSkipInsertOutcome::Inserted ||
      outcome == BSkipInsertOutcome::Revived;
}

namespace bskip_detail {
// Live exact-match handling: Add → AlreadyPresent; AddOrUpdate → fire updater.
enum class InsertSemantics { Add, AddOrUpdate };
} // namespace bskip_detail

// Two-layer config: per-axis template params (B, ReadPolicy, StoragePolicy)
// take their defaults from compile-time computation; Policy supplies the
// rest (Hash, Comp, NodeAlloc, kPromotionProbInverse, kMaxHeight). The named
// aliases at the bottom forward Policy::k* into the per-axis params.
// ConcurrentBSkipDefaultPolicy is defined at the bottom of this header.
template <
    typename T,
    typename PromotionHash = std::hash<T>,
    typename Compare = std::less<T>,
    typename Allocator = std::allocator<char>>
struct ConcurrentBSkipDefaultPolicy;

template <
    typename T,
    typename PayloadType = void,
    int B = 16,
    KeyReadPolicy ReadPolicy = bskip_detail::kDefaultReadPolicy<T>,
    LeafStoragePolicy StoragePolicy =
        LeafStoragePolicy::Separate, // accepts folly::LeafStoragePolicy values
    typename Policy = ConcurrentBSkipDefaultPolicy<T>>
// If you add a template parameter, also extend FOLLY_BSKIP_FRIEND_LIST in
// ConcurrentBSkipList-detail.h to match.
class ConcurrentBSkipList {
  using Comp = typename Policy::Comp;
  using Hash = typename Policy::Hash;
  using NodeAlloc = typename Policy::NodeAlloc;
  static constexpr uint8_t kPromotionProbInverse =
      Policy::kPromotionProbInverse;
  static constexpr uint8_t kMaxHeight = Policy::kMaxHeight;

  // Cross-parameter checks (T sentinels, payload triviality, etc.) live in
  // InternalTraits.
  static_assert(kMaxHeight > 0, "kMaxHeight must be > 0");
  static_assert(B <= 64, "B must be <= 64 (tombstone bitmap is uint64_t)");
  static_assert(
      kPromotionProbInverse > 1,
      "kPromotionProbInverse must be > 1 (height assignment uses log_P digits)");
  static_assert(
      (kPromotionProbInverse & (kPromotionProbInverse - 1)) == 0,
      "kPromotionProbInverse must be a power of 2");
  // Stateless Hash/Comp: promotion height is part of a key's structural
  // identity, so two instantiations must agree on Hash{}(k) and Comp.
  static_assert(std::is_empty_v<Hash>, "Hash must be stateless");
  static_assert(std::is_empty_v<Comp>, "Comp must be stateless");

  using Traits = bskip_detail::InternalTraits<
      T,
      Comp,
      B,
      kPromotionProbInverse,
      ReadPolicy,
      PayloadType,
      StoragePolicy>;
  using Node = bskip_detail::BSkipNode<Traits>;
  using LeafNode = bskip_detail::BSkipNodeLeaf<Traits>;
  using InternalNode = bskip_detail::BSkipNodeInternal<Traits>;

  template <typename LookupKey>
  static bool isSentinel(const LookupKey& k) {
    return Traits::equal(k, Traits::kMinSentinel) ||
        Traits::equal(k, Traits::kMaxSentinel);
  }

 public:
  using key_type = T;
  using payload_type = PayloadType;
  static constexpr bool kHasPayload = Traits::kHasPayload;
  static constexpr bool kInlinePayloadStorage = Traits::kInlinePayload;
  using leaf_node_type = LeafNode;
  static constexpr KeyReadPolicy kReadPolicy = ReadPolicy;

  using FindResult = std::conditional_t<
      kHasPayload,
      std::optional<std::pair<T, PayloadType>>,
      std::optional<T>>;

  ConcurrentBSkipList() : ConcurrentBSkipList(NodeAlloc{}) {}

  explicit ConcurrentBSkipList(const NodeAlloc& alloc) : alloc_(alloc) {
    beginLeaf_.level_ = 0;
    beginLeaf_.numElements_.store(1);
    beginLeaf_.storeKey(0, Traits::kMinSentinel);
    // Tombstone the sentinel at slot 0 so scans skip it.
    beginLeaf_.tombstones_.store(1);
    headers_[0] = &beginLeaf_;
  }

  // Not thread-safe. Must outlive every Skipper instance — Skipper's OLC
  // path relies on nodes never being reclaimed under it.
  ~ConcurrentBSkipList() {
    uint8_t height = height_.load(std::memory_order_relaxed);
    for (uint8_t level = 0; level < height; ++level) {
      // Single-threaded teardown; no concurrent access.
      Node* node = headers_[level].load(std::memory_order_relaxed);
      while (node != nullptr) {
        Node* nextNode = node->next_.load(std::memory_order_relaxed);
        if (node != static_cast<Node*>(&beginLeaf_)) {
          deallocByLevel(node);
        }
        node = nextNode;
      }
    }
  }

  ConcurrentBSkipList(const ConcurrentBSkipList&) = delete;
  ConcurrentBSkipList& operator=(const ConcurrentBSkipList&) = delete;
  ConcurrentBSkipList(ConcurrentBSkipList&&) = delete;
  ConcurrentBSkipList& operator=(ConcurrentBSkipList&&) = delete;

  // Returns true on fresh insert or tombstone revive; false if already present.
  bool add(const T& key) {
    return didInsert(insertImpl<bskip_detail::InsertSemantics::Add>(key));
  }

  // Existing live keys are not overwritten; use addOrUpdate for that.
  template <typename RequestedPayload = PayloadType>
  bool add(const T& key, const RequestedPayload& payload)
    requires(!std::is_void_v<RequestedPayload>)
  {
    auto initialValueSetter =
        [&payload](const T&, std::optional<RequestedPayload>& slot) {
          if (!slot) {
            slot = payload;
          }
        };
    return didInsert(
        insertImpl<bskip_detail::InsertSemantics::Add>(
            key, initialValueSetter));
  }

  // Fused upsert. Updater runs under the leaf mutex + seqlock write epoch;
  // must not allocate, take other locks, or throw. Returns true on insert/
  // revive, false on update.
  // Updater:
  //   void payload:    void(const T&)
  //   payload-bearing: void(const T&, std::optional<PayloadType>& slot)
  //     - empty slot in / left empty out: default-constructed payload.
  //     - filled slot: caller's value is stored.
  template <typename Updater>
  bool addOrUpdate(const T& key, Updater&& updater) {
    return didInsert(
        insertImpl<bskip_detail::InsertSemantics::AddOrUpdate>(
            key, std::forward<Updater>(updater)));
  }

  bool remove(const T& key) {
    DCHECK(!isSentinel(key))
        << "sentinel keys are reserved; inserting/removing them is undefined";
    return traverseHohLeaf<HeldNodeLockMode::Exclusive>(
        key,
        [&](LeafNode* leaf, uint8_t slot) {
          if (leaf->tombstoned(slot)) {
            return false;
          }
          auto guard = leaf->seq_.writeGuard();
          leaf->setTombstone(slot);
          size_.fetch_sub(1);
          return true;
        },
        [] { return false; });
  }

  template <typename RequestedPayload = PayloadType>
  std::optional<RequestedPayload> removeAndGetPayload(const T& key)
    requires(!std::is_void_v<RequestedPayload>)
  {
    DCHECK(!isSentinel(key))
        << "sentinel keys are reserved; inserting/removing them is undefined";
    return traverseHohLeaf<HeldNodeLockMode::Exclusive>(
        key,
        [&](LeafNode* leaf, uint8_t slot) -> std::optional<RequestedPayload> {
          if (leaf->tombstoned(slot)) {
            return std::nullopt;
          }
          auto oldPayload = leaf->loadPayload(slot);
          auto guard = leaf->seq_.writeGuard();
          leaf->setTombstone(slot);
          size_.fetch_sub(1);
          return oldPayload;
        },
        [] { return std::optional<RequestedPayload>{}; });
  }

  // Updates the payload of a live (non-tombstoned) key. Returns false if the
  // key is absent or tombstoned; use add() + updatePayload() or addOrUpdate().
  // Updater runs under the leaf mutex + seqlock write epoch; bounded work only.
  template <typename Updater>
  b
```

### Core Architecture Module: `folly/ConcurrentBitSet.h`
```
/*
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

#pragma once

#include <array>
#include <atomic>
#include <cassert>
#include <cstddef>
#include <limits>

#include <folly/Portability.h>

namespace folly {

/**
 * An atomic bitset of fixed size (specified at compile time).
 *
 * Formerly known as AtomicBitSet. It was renamed while fixing a bug
 * to avoid any silent breakages during run time.
 */
template <size_t N>
class ConcurrentBitSet {
 public:
  /**
   * Construct a ConcurrentBitSet; all bits are initially false.
   */
  ConcurrentBitSet();

  ConcurrentBitSet(const ConcurrentBitSet&) = delete;
  ConcurrentBitSet& operator=(const ConcurrentBitSet&) = delete;

  /**
   * Set bit idx to true, using the given memory order. Returns the
   * previous value of the bit.
   *
   * Note that the operation is a read-modify-write operation due to the use
   * of fetch_or.
   */
  bool set(size_t idx, std::memory_order order = std::memory_order_seq_cst);

  /**
   * Set bit idx to false, using the given memory order. Returns the
   * previous value of the bit.
   *
   * Note that the operation is a read-modify-write operation due to the use
   * of fetch_and.
   */
  bool reset(size_t idx, std::memory_order order = std::memory_order_seq_cst);

  /**
   * Set bit idx to the given value, using the given memory order. Returns
   * the previous value of the bit.
   *
   * Note that the operation is a read-modify-write operation due to the use
   * of fetch_and or fetch_or.
   *
   * Yes, this is an overload of set(), to keep as close to std::bitset's
   * interface as possible.
   */
  bool set(
      size_t idx,
      bool value,
      std::memory_order order = std::memory_order_seq_cst);

  /**
   * Read bit idx.
   */
  bool test(
      size_t idx, std::memory_order order = std::memory_order_seq_cst) const;

  /**
   * Same as test() with the default memory order.
   */
  bool operator[](size_t idx) const;

  /**
   * Return the size of the bitset.
   */
  constexpr size_t size() const { return N; }

 private:
  // Pick the largest lock-free type available
#if (ATOMIC_LLONG_LOCK_FREE == 2)
  using BlockType = unsigned long long;
#elif (ATOMIC_LONG_LOCK_FREE == 2)
  typedef unsigned long BlockType;
#else
  // Even if not lock free, what can we do?
  typedef unsigned int BlockType;
#endif
  using AtomicBlockType = std::atomic<BlockType>;

  static constexpr size_t kBitsPerBlock =
      std::numeric_limits<BlockType>::digits;

  static constexpr size_t blockIndex(size_t bit) { return bit / kBitsPerBlock; }

  static constexpr size_t bitOffset(size_t bit) { return bit % kBitsPerBlock; }

  // avoid casts
  static constexpr BlockType kOne = 1;
  static constexpr size_t kNumBlocks = (N + kBitsPerBlock - 1) / kBitsPerBlock;
  std::array<AtomicBlockType, kNumBlocks> data_;
};

// value-initialize to zero
template <size_t N>
inline ConcurrentBitSet<N>::ConcurrentBitSet() : data_() {}

template <size_t N>
inline bool ConcurrentBitSet<N>::set(size_t idx, std::memory_order order) {
  assert(idx < N);
  BlockType mask = kOne << bitOffset(idx);
  return data_[blockIndex(idx)].fetch_or(mask, order) & mask;
}

template <size_t N>
inline bool ConcurrentBitSet<N>::reset(size_t idx, std::memory_order order) {
  assert(idx < N);
  BlockType mask = kOne << bitOffset(idx);
  return data_[blockIndex(idx)].fetch_and(~mask, order) & mask;
}

template <size_t N>
inline bool ConcurrentBitSet<N>::set(
    size_t idx, bool value, std::memory_order order) {
  return value ? set(idx, order) : reset(idx, order);
}

template <size_t N>
inline bool ConcurrentBitSet<N>::test(
    size_t idx, std::memory_order order) const {
  assert(idx < N);
  BlockType mask = kOne << bitOffset(idx);
  return data_[blockIndex(idx)].load(order) & mask;
}

template <size_t N>
inline bool ConcurrentBitSet<N>::operator[](size_t idx) const {
  return test(idx);
}

} // namespace folly

```

### Core Architecture Module: `folly/ConcurrentLazy.h`
```
/*
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

#pragma once

#include <type_traits>
#include <utility>

#include <folly/functional/Invoke.h>
#include <folly/synchronization/DelayedInit.h>

namespace folly {

/*
 * ConcurrentLazy is for thread-safe, delayed initialization of a value. This
 * combines the benefits of both `folly::Lazy` and `folly::DelayedInit` to
 * compute the value, once, at access time.
 *
 * There are a few differences between the non-concurrent Lazy, most notably:
 *
 *   - this only safely initializes the value; thread-safety of the underlying
 *     value is left up to the caller.
 *   - the underlying types are not copyable or moveable, which means that this
 *     type is also not copyable or moveable.
 *
 * Otherwise, all design considerations from `folly::Lazy` are reflected here.
 */

template <class Ctor>
struct ConcurrentLazy {
  using result_type = invoke_result_t<Ctor>;

  static_assert(
      !std::is_const<Ctor>::value, "Func should not be a const-qualified type");
  static_assert(
      !std::is_reference<Ctor>::value, "Func should not be a reference type");

  template <typename F>
    requires std::constructible_from<Ctor, F>
  explicit ConcurrentLazy(F&& f) noexcept(
      std::is_nothrow_constructible_v<Ctor, F>)
      : ctor_(static_cast<F&&>(f)) {}

  const result_type& operator()() const {
    return value_.try_emplace_with(std::ref(ctor_));
  }

  result_type& operator()() { return value_.try_emplace_with(std::ref(ctor_)); }

 private:
  mutable folly::DelayedInit<result_type> value_;
  mutable Ctor ctor_;
};

template <class Func>
ConcurrentLazy<std::remove_cvref_t<Func>> concurrent_lazy(Func&& func) {
  return ConcurrentLazy<std::remove_cvref_t<Func>>(static_cast<Func&&>(func));
}

} // namespace folly

```

### Core Architecture Module: `folly/ConcurrentSkipList-inl.h`
```
/*
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

#pragma once

#include <algorithm>
#include <atomic>
#include <climits>
#include <cmath>
#include <memory>
#include <mutex>
#include <random>
#include <type_traits>
#include <vector>

#include <glog/logging.h>

#include <folly/ConstexprMath.h>
#include <folly/CppAttributes.h>
#include <folly/Memory.h>
#include <folly/ThreadLocal.h>
#include <folly/memory/Allocator.h>
#include <folly/synchronization/MicroSpinLock.h>

namespace folly {
namespace detail {

template <typename ValT, typename NodeT>
class csl_iterator;

template <typename T>
class SkipListNode {
  enum : uint16_t {
    IS_HEAD_NODE = 1,
    MARKED_FOR_REMOVAL = (1 << 1),
    FULLY_LINKED = (1 << 2),
  };

 public:
  using value_type = T;

  SkipListNode(const SkipListNode&) = delete;
  SkipListNode& operator=(const SkipListNode&) = delete;

  template <typename NodeAlloc, typename U>
    requires std::is_convertible_v<U, T>
  static SkipListNode* create(
      NodeAlloc& alloc, int height, U&& data, bool isHead = false) {
    DCHECK(height >= 1 && height < 64) << height;

    size_t size =
        sizeof(SkipListNode) + height * sizeof(std::atomic<SkipListNode*>);
    auto storage = std::allocator_traits<NodeAlloc>::allocate(alloc, size);
    // do placement new
    return new (storage)
        SkipListNode(uint8_t(height), std::forward<U>(data), isHead);
  }

  template <typename NodeAlloc>
  static void destroy(NodeAlloc& alloc, SkipListNode* node) {
    size_t size = sizeof(SkipListNode) +
        node->height_ * sizeof(std::atomic<SkipListNode*>);
    node->~SkipListNode();
    std::allocator_traits<NodeAlloc>::deallocate(
        alloc, typename std::allocator_traits<NodeAlloc>::pointer(node), size);
  }

  template <typename NodeAlloc>
  struct DestroyIsNoOp
      : StrictConjunction<
            AllocatorHasTrivialDeallocate<NodeAlloc>,
            std::is_trivially_destructible<SkipListNode>> {};

  // copy the head node to a new head node assuming lock acquired
  SkipListNode* copyHead(SkipListNode* node) {
    DCHECK(node != nullptr && height_ > node->height_);
    setFlags(node->getFlags());
    for (uint8_t i = 0; i < node->height_; ++i) {
      setSkip(i, node->skip(i));
    }
    return this;
  }

  inline SkipListNode* skip(int layer) const {
    DCHECK_LT(layer, height_);
    return skip_[layer].load(std::memory_order_acquire);
  }

  // next valid node as in the linked list
  SkipListNode* next() {
    SkipListNode* node;
    for (node = skip(0); (node != nullptr && node->markedForRemoval());
         node = node->skip(0)) {
    }
    return node;
  }

  void setSkip(uint8_t h, SkipListNode* next) {
    DCHECK_LT(h, height_);
    skip_[h].store(next, std::memory_order_release);
  }

  value_type& data() { return data_; }
  const value_type& data() const { return data_; }
  int maxLayer() const { return height_ - 1; }
  int height() const { return height_; }

  std::unique_lock<MicroSpinLock> acquireGuard() {
    return std::unique_lock<MicroSpinLock>(spinLock_);
  }

  bool fullyLinked() const { return getFlags() & FULLY_LINKED; }
  bool markedForRemoval() const { return getFlags() & MARKED_FOR_REMOVAL; }
  bool isHeadNode() const { return getFlags() & IS_HEAD_NODE; }

  void setIsHeadNode() { setFlags(uint16_t(getFlags() | IS_HEAD_NODE)); }
  void setFullyLinked() { setFlags(uint16_t(getFlags() | FULLY_LINKED)); }
  void setMarkedForRemoval() {
    setFlags(uint16_t(getFlags() | MARKED_FOR_REMOVAL));
  }

 private:
  // Note! this can only be called from create() as a placement new.
  template <typename U>
  SkipListNode(uint8_t height, U&& data, bool isHead)
      : height_(height), data_(std::forward<U>(data)) {
    spinLock_.init();
    setFlags(0);
    if (isHead) {
      setIsHeadNode();
    }
    // need to explicitly init the dynamic atomic pointer array
    for (uint8_t i = 0; i < height_; ++i) {
      new (&skip_[i]) std::atomic<SkipListNode*>(nullptr);
    }
  }

  ~SkipListNode() {
    for (uint8_t i = 0; i < height_; ++i) {
      skip_[i].~atomic();
    }
  }

  uint16_t getFlags() const { return flags_.load(std::memory_order_acquire); }
  void setFlags(uint16_t flags) {
    flags_.store(flags, std::memory_order_release);
  }

  // TODO(xliu): on x86_64, it's possible to squeeze these into
  // skip_[0] to maybe save 8 bytes depending on the data alignments.
  // NOTE: currently this is x86_64 only anyway, due to the
  // MicroSpinLock.
  std::atomic<uint16_t> flags_;
  const uint8_t height_;
  MicroSpinLock spinLock_;

  value_type data_;

  std::atomic<SkipListNode*> skip_[0];
};

class SkipListRandomHeight {
  enum { kMaxHeight = 64 };

 public:
  // make it a singleton.
  static SkipListRandomHeight* instance() {
    static SkipListRandomHeight instance_;
    return &instance_;
  }

  int getHeight(int maxHeight) const {
    DCHECK_LE(maxHeight, kMaxHeight) << "max height too big!";
    double p = randomProb();
    for (int i = 0; i < maxHeight; ++i) {
      if (p < lookupTable_[i]) {
        return i + 1;
      }
    }
    return maxHeight;
  }

  size_t getSizeLimit(int height) const {
    DCHECK_LT(height, kMaxHeight);
    return sizeLimitTable_[height];
  }

 private:
  SkipListRandomHeight() { initLookupTable(); }

  void initLookupTable() {
    // set skip prob = 1/E
    static const double kProbInv = exp(1);
    static const double kProb = 1.0 / kProbInv;
    static const size_t kMaxSizeLimit = std::numeric_limits<size_t>::max();

    double sizeLimit = 1;
    double p = lookupTable_[0] = (1 - kProb);
    sizeLimitTable_[0] = 1;
    for (int i = 1; i < kMaxHeight - 1; ++i) {
      p *= kProb;
      sizeLimit *= kProbInv;
      lookupTable_[i] = lookupTable_[i - 1] + p;
      sizeLimitTable_[i] = folly::constexpr_clamp_cast<size_t>(sizeLimit);
    }
    lookupTable_[kMaxHeight - 1] = 1;
    sizeLimitTable_[kMaxHeight - 1] = kMaxSizeLimit;
  }

  static double randomProb() {
    static ThreadLocal<std::mt19937_64> rng_;
    // The top 53 bits scaled by 2^-53 give a uniform double in [0, 1).
    return static_cast<double>((*rng_)() >> 11) * 0x1.0p-53;
  }

  double lookupTable_[kMaxHeight];
  size_t sizeLimitTable_[kMaxHeight];
};

template <typename NodeType, typename NodeAlloc, typename = void>
class NodeRecycler;

template <typename NodeType, typename NodeAlloc>
  requires(!NodeType::template DestroyIsNoOp<NodeAlloc>::value)
class NodeRecycler<NodeType, NodeAlloc, void> {
 public:
  explicit NodeRecycler(const NodeAlloc& alloc)
      : refs_(0), dirty_(false), alloc_(alloc) {
    lock_.init();
  }

  explicit NodeRecycler() : refs_(0), dirty_(false) { lock_.init(); }

  ~NodeRecycler() {
    CHECK_EQ(refs(), 0);
    if (nodes_) {
      for (auto& node : *nodes_) {
        NodeType::destroy(alloc_, node);
      }
    }
  }

  void add(NodeType* node) {
    std::lock_guard g(lock_);
    if (nodes_.get() == nullptr) {
      nodes_ = std::make_unique<std::vector<NodeType*>>(1, node);
    } else {
      nodes_->push_back(node);
    }
    DCHECK_GT(refs(), 0);
    dirty_.store(true, std::memory_order_relaxed);
  }

  int addRef() { return refs_.fetch_add(1, std::memory_order_acq_rel); }

  int releaseRef() {
    // This if statement is purely an optimization. It's possible that this
    // misses an opportunity to delete, but that's OK, we'll try again at
    // the next opportunity. It does not harm the thread safety. For this
    // reason, we can use relaxed loads to make the decision.
    if (!dirty_.load(std::memory_order_relaxed) || refs() > 1) {
      return refs_.fetch_add(-1, std::memory_order_acq_rel);
    }

    std::unique_ptr<std::vector<NodeType*>> newNodes;
    int ret;
    {
      // The order at which we lock, add, swap, is very important for
      // correctness.
      std::lock_guard g(lock_);
      ret = refs_.fetch_add(-1, std::memory_order_acq_rel);
      if (ret == 1) {
        // When releasing the last reference, it is safe to remove all the
        // current nodes in the recycler, as we already acquired the lock here
        // so no more new nodes can be added, even though new accessors may be
        // added after this.
        newNodes.swap(nodes_);
        dirty_.store(false, std::memory_order_relaxed);
      }
    }
    // TODO(xliu) should we spawn a thread to do this when there are large
    // number of nodes in the recycler?
    if (newNodes) {
      for (auto& node : *newNodes) {
        NodeType::destroy(alloc_, node);
      }
    }
    return ret;
  }

  NodeAlloc& alloc() { return alloc_; }

 private:
  int refs() const { return refs_.load(std::memory_order_relaxed); }

  std::unique_ptr<std::vector<NodeType*>> nodes_;
  std::atomic<int32_t> refs_; // current number of visitors to the list
  std::atomic<bool> dirty_; // whether *nodes_ is non-empty
  MicroSpinLock lock_; // protects access to *nodes_
  [[FOLLY_ATTR_NO_UNIQUE_ADDRESS]] NodeAlloc alloc_;
};

// In case of arena allocator, no recycling is necessary, and it's possible
// to save on ConcurrentSkipList size.
template <typename NodeType, typename NodeAlloc>
  requires NodeType::template
DestroyIsNoOp<NodeAlloc>::value class NodeRecycler<NodeType, NodeAlloc, void> {
 public:
  explicit NodeRecycler(const NodeAlloc& alloc) : alloc_(alloc) {}

  void addRef() {}
  void releaseRef() {}

  void add(NodeType* /* node */) {}

  NodeAlloc& alloc() { return alloc_; }

 private:
  [[FOLLY_ATTR_NO_UNIQUE_ADDRESS]] No
```

### Core Architecture Module: `folly/ConcurrentSkipList.h`
```
/*
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

// A concurrent skip list (CSL) implementation.
// Ref: http://www.cs.tau.ac.il/~shanir/nir-pubs-web/Papers/OPODIS2006-BA.pdf

/*

This implements a sorted associative container that supports only
unique keys.  (Similar to std::set.)

Features:

  1. Small memory overhead: ~40% less memory overhead compared with
     std::set (1.6 words per node versus 3). It has an minimum of 4
     words (7 words if there nodes got deleted) per-list overhead
     though.

  2. Read accesses (count, find iterator, skipper) are lock-free and
     mostly wait-free (the only wait a reader may need to do is when
     the node it is visiting is in a pending stage, i.e. deleting,
     adding and not fully linked).  Write accesses (remove, add) need
     to acquire locks, but locks are local to the predecessor nodes
     and/or successor nodes.

  3. Good high contention performance, comparable single-thread
     performance.  In the multithreaded case (12 workers), CSL tested
     10x faster than a RWSpinLocked std::set for an averaged sized
     list (1K - 1M nodes).

     Comparable read performance to std::set when single threaded,
     especially when the list size is large, and scales better to
     larger lists: when the size is small, CSL can be 20-50% slower on
     find()/contains().  As the size gets large (> 1M elements),
     find()/contains() can be 30% faster.

     Iterating through a skiplist is similar to iterating through a
     linked list, thus is much (2-6x) faster than on a std::set
     (tree-based).  This is especially true for short lists due to
     better cache locality.  Based on that, it's also faster to
     intersect two skiplists.

  4. Lazy removal with GC support.  The removed nodes get deleted when
     the last Accessor to the skiplist is destroyed.

Caveats:

  1. Write operations are usually 30% slower than std::set in a single
     threaded environment.

  2. Need to have a head node for each list, which has a 4 word
     overhead.

  3. When the list is quite small (< 1000 elements), single threaded
     benchmarks show CSL can be 10x slower than std:set.

  4. The interface requires using an Accessor to access the skiplist.
    (See below.)

  5. Currently x64 only, due to use of MicroSpinLock.

  6. Freed nodes will not be reclaimed as long as there are ongoing
     uses of the list.

Sample usage:

     typedef ConcurrentSkipList<int> SkipListT;
     shared_ptr<SkipListT> sl(SkipListT::createInstance(init_head_height);
     {
       // It's usually good practice to hold an accessor only during
       // its necessary life cycle (but not in a tight loop as
       // Accessor creation incurs ref-counting overhead).
       //
       // Holding it longer delays garbage-collecting the deleted
       // nodes in the list.
       SkipListT::Accessor accessor(sl);
       accessor.insert(23);
       accessor.erase(2);
       for (auto &elem : accessor) {
         // use elem to access data
       }
       ... ...
     }

 Another useful type is the Skipper accessor.  This is useful if you
 want to skip to locations in the way std::lower_bound() works,
 i.e. it can be used for going through the list by skipping to the
 node no less than a specified key.  The Skipper keeps its location as
 state, which makes it convenient for things like implementing
 intersection of two sets efficiently, as it can start from the last
 visited position.

     {
       SkipListT::Accessor accessor(sl);
       SkipListT::Skipper skipper(accessor);
       skipper.to(30);
       if (skipper) {
         CHECK_LE(30, *skipper);
       }
       ...  ...
       // GC may happen when the accessor gets destructed.
     }
*/

#pragma once

#include <algorithm>
#include <atomic>
#include <limits>
#include <memory>
#include <type_traits>

#include <glog/logging.h>

#include <folly/ConcurrentSkipList-inl.h>
#include <folly/Likely.h>
#include <folly/Memory.h>
#include <folly/detail/Iterators.h>
#include <folly/memory/Allocator.h>
#include <folly/synchronization/MicroSpinLock.h>

namespace folly {

template <
    typename T,
    typename Comp = std::less<T>,
    // All nodes are allocated using provided SysAllocator,
    // it should be thread-safe.
    typename NodeAlloc = SysAllocator<char>,
    int MAX_HEIGHT = 24>
class ConcurrentSkipList {
  // MAX_HEIGHT needs to be at least 2 to suppress compiler
  // warnings/errors (Werror=uninitialized triggered due to preds_[1]
  // being treated as a scalar in the compiler).
  static_assert(
      MAX_HEIGHT >= 2 && MAX_HEIGHT < 64,
      "MAX_HEIGHT can only be in the range of [2, 64)");
  using ScopedLocker = std::unique_lock<folly::MicroSpinLock>;
  using SkipListType = ConcurrentSkipList<T, Comp, NodeAlloc, MAX_HEIGHT>;

 public:
  using NodeType = detail::SkipListNode<T>;
  using value_type = T;
  using key_type = T;

  using iterator = detail::csl_iterator<value_type, NodeType>;
  using const_iterator = detail::csl_iterator<const value_type, NodeType>;

  class Accessor;
  class Skipper;

  explicit ConcurrentSkipList(int height, const NodeAlloc& alloc)
      : recycler_(alloc),
        head_(NodeType::create(recycler_.alloc(), height, value_type(), true)) {
  }

  explicit ConcurrentSkipList(int height)
      : recycler_(),
        head_(NodeType::create(recycler_.alloc(), height, value_type(), true)) {
  }

  // Convenience function to get an Accessor to a new instance.
  static Accessor create(int height, const NodeAlloc& alloc) {
    return Accessor(createInstance(height, alloc));
  }

  static Accessor create(int height = 1) {
    return Accessor(createInstance(height));
  }

  // Create a shared_ptr skiplist object with initial head height.
  static std::shared_ptr<SkipListType> createInstance(
      int height, const NodeAlloc& alloc) {
    return std::make_shared<ConcurrentSkipList>(height, alloc);
  }

  static std::shared_ptr<SkipListType> createInstance(int height = 1) {
    return std::make_shared<ConcurrentSkipList>(height);
  }

  size_t size() const { return size_.load(std::memory_order_relaxed); }
  bool empty() const { return size() == 0; }

  //===================================================================
  // Below are implementation details.
  // Please see ConcurrentSkipList::Accessor for stdlib-like APIs.
  //===================================================================

  ~ConcurrentSkipList() {
    if constexpr (NodeType::template DestroyIsNoOp<NodeAlloc>::value) {
      // Avoid traversing the list if using arena allocator.
      return;
    }
    for (NodeType* current = head_.load(std::memory_order_relaxed); current;) {
      NodeType* tmp = current->skip(0);
      NodeType::destroy(recycler_.alloc(), current);
      current = tmp;
    }
  }

 private:
  static bool greater(const value_type& data, const NodeType* node) {
    return node && Comp()(node->data(), data);
  }

  static bool less(const value_type& data, const NodeType* node) {
    return (node == nullptr) || Comp()(data, node->data());
  }

  static int findInsertionPoint(
      NodeType* cur,
      int cur_layer,
      const value_type& data,
      NodeType* preds[],
      NodeType* succs[]) {
    int foundLayer = -1;
    NodeType* pred = cur;
    NodeType* foundNode = nullptr;
    for (int layer = cur_layer; layer >= 0; --layer) {
      NodeType* node = pred->skip(layer);
      while (greater(data, node)) {
        pred = node;
        node = node->skip(layer);
      }
      if (foundLayer == -1 && !less(data, node)) { // the two keys equal
        foundLayer = layer;
        foundNode = node;
      }
      preds[layer] = pred;

      // if found, succs[0..foundLayer] need to point to the cached foundNode,
      // as foundNode might be deleted at the same time thus pred->skip() can
      // return nullptr or another node.
      succs[layer] = foundNode ? foundNode : node;
    }
    return foundLayer;
  }

  int height() const { return head_.load(std::memory_order_acquire)->height(); }

  int maxLayer() const { return height() - 1; }

  size_t incrementSize(int delta) {
    return size_.fetch_add(delta, std::memory_order_relaxed) + delta;
  }

  // Returns the node if found, nullptr otherwise.
  NodeType* find(const value_type& data) {
    auto ret = findNode(data);
    if (ret.second && !ret.first->markedForRemoval()) {
      return ret.first;
    }
    return nullptr;
  }

  // lock all the necessary nodes for changing (adding or removing) the list.
  // returns true if all the lock acquired successfully and the related nodes
  // are all validate (not in certain pending states), false otherwise.
  bool lockNodesForChange(
      int nodeHeight,
      ScopedLocker guards[MAX_HEIGHT],
      NodeType* preds[MAX_HEIGHT],
      NodeType* succs[MAX_HEIGHT],
      bool adding = true) {
    NodeType *pred, *succ, *prevPred = nullptr;
    bool valid = true;
    for (int layer = 0; valid && layer < nodeHeight; ++layer) {
      pred = preds[layer];
      DCHECK(pred != nullptr)
          << "layer=" << layer << " height=" << height()
          << " nodeheight=" << nodeHeight;
      succ = succs[layer];
      if (pred != prevPred) {
        guards[layer] = pred->acquireGuard();
        prevPred = pred;
      }
      valid = !pred->markedForRemoval() &&
          pred->skip(layer) == succ; // check again after locking

      if (adding) { // when adding a node, the succ shouldn't be
```

### Core Architecture Module: `folly/FileUtil.cpp`
```
/*
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

#include <folly/FileUtil.h>

#include <cerrno>
#include <string>
#include <system_error>

#include <folly/detail/FileUtilDetail.h>
#include <folly/detail/FileUtilVectorDetail.h>
#include <folly/net/NetOps.h>
#include <folly/portability/Fcntl.h>
#include <folly/portability/Sockets.h>
#include <folly/portability/Stdlib.h>
#include <folly/portability/SysFile.h>
#include <folly/portability/SysStat.h>

namespace folly {
namespace {
iovec getIOVecFor(ByteRange);
} // namespace

using namespace fileutil_detail;

int openNoInt(const char* name, int flags, mode_t mode) {
  // Android NDK bionic with FORTIFY has this definition:
  // https://android.googlesource.com/platform/bionic/+/9349b9e51b/libc/include/bits/fortify/fcntl.h
  // ```
  // __BIONIC_ERROR_FUNCTION_VISIBILITY
  // int open(const char* pathname, int flags, mode_t modes, ...) __overloadable
  //         __errorattr(__open_too_many_args_error);
  // ```
  // This is originally to prevent open() with incorrect parameters.
  //
  // However, combined with folly wrapNotInt, template deduction will fail.
  // In this case, we create a custom lambda to bypass the error.
  // The solution is referenced from
  // https://github.com/llvm/llvm-project/commit/0a0e411204a2baa520fd73a8d69b664f98b428ba
  //
  auto openWrapper = [&] { return fileops::open(name, flags, mode); };
  return wrapNoInt(openWrapper);
}

static int filterCloseReturn(int r) {
  // Ignore EINTR.  On Linux, close() may only return EINTR after the file
  // descriptor has been closed, so you must not retry close() on EINTR --
  // in the best case, you'll get EBADF, and in the worst case, you'll end up
  // closing a different file (one opened from another thread).
  //
  // Interestingly enough, the Single Unix Specification says that the state
  // of the file descriptor is unspecified if close returns EINTR.  In that
  // case, the safe thing to do is also not to retry close() -- leaking a file
  // descriptor is definitely better than closing the wrong file.
  if (r == -1 && errno == EINTR) {
    return 0;
  }
  return r;
}

int closeNoInt(int fd) {
  return filterCloseReturn(fileops::close(fd));
}

int closeNoInt(NetworkSocket fd) {
  return filterCloseReturn(netops::close(fd));
}

int fsyncNoInt(int fd) {
  return wrapNoInt(fsync, fd);
}

int dupNoInt(int fd) {
  return wrapNoInt(dup, fd);
}

int dup2NoInt(int oldFd, int newFd) {
  return wrapNoInt(dup2, oldFd, newFd);
}

int fdatasyncNoInt(int fd) {
#if defined(__APPLE__)
  return wrapNoInt(fcntl, fd, F_FULLFSYNC);
#elif defined(__FreeBSD__) || defined(_MSC_VER)
  return wrapNoInt(fsync, fd);
#else
  return wrapNoInt(fdatasync, fd);
#endif
}

int ftruncateNoInt(int fd, off_t len) {
  return wrapNoInt(ftruncate, fd, len);
}

int truncateNoInt(const char* path, off_t len) {
  return wrapNoInt(truncate, path, len);
}

int flockNoInt(int fd, int operation) {
  return wrapNoInt(flock, fd, operation);
}

int shutdownNoInt(NetworkSocket fd, int how) {
  return wrapNoInt(netops::shutdown, fd, how);
}

ssize_t readNoInt(int fd, void* buf, size_t count) {
  return wrapNoInt(folly::fileops::read, fd, buf, count);
}

ssize_t preadNoInt(int fd, void* buf, size_t count, off_t offset) {
  return wrapNoInt(pread, fd, buf, count, offset);
}

ssize_t readvNoInt(int fd, const iovec* iov, int count) {
  return wrapNoInt(readv, fd, iov, count);
}

ssize_t preadvNoInt(int fd, const iovec* iov, int count, off_t offset) {
  return wrapNoInt(preadv, fd, iov, count, offset);
}

ssize_t writeNoInt(int fd, const void* buf, size_t count) {
  return wrapNoInt(folly::fileops::write, fd, buf, count);
}

ssize_t pwriteNoInt(int fd, const void* buf, size_t count, off_t offset) {
  return wrapNoInt(pwrite, fd, buf, count, offset);
}

ssize_t writevNoInt(int fd, const iovec* iov, int count) {
  return wrapNoInt(writev, fd, iov, count);
}

ssize_t pwritevNoInt(int fd, const iovec* iov, int count, off_t offset) {
  return wrapNoInt(pwritev, fd, iov, count, offset);
}

ssize_t readFull(int fd, void* buf, size_t count) {
  return wrapFull(folly::fileops::read, fd, buf, count);
}

ssize_t preadFull(int fd, void* buf, size_t count, off_t offset) {
  return wrapFull(pread, fd, buf, count, offset);
}

ssize_t writeFull(int fd, const void* buf, size_t count) {
  return wrapFull(folly::fileops::write, fd, const_cast<void*>(buf), count);
}

ssize_t pwriteFull(int fd, const void* buf, size_t count, off_t offset) {
  return wrapFull(pwrite, fd, const_cast<void*>(buf), count, offset);
}

#ifndef _WIN32
ssize_t readvFull(int fd, iovec* iov, int count) {
  return wrapvFull(readv, fd, iov, count);
}

ssize_t preadvFull(int fd, iovec* iov, int count, off_t offset) {
  return wrapvFull(preadv, fd, iov, count, offset);
}

ssize_t writevFull(int fd, iovec* iov, int count) {
  return wrapvFull(writev, fd, iov, count);
}

ssize_t pwritevFull(int fd, iovec* iov, int count, off_t offset) {
  return wrapvFull(pwritev, fd, iov, count, offset);
}
#else // _WIN32

// On Windows, the *vFull() functions wrap the simple read/pread/write/pwrite
// functions.  While folly/portability/SysUio.cpp does define readv() and
// writev() implementations for Windows, these attempt to lock the file to
// provide atomicity.  The *vFull() functions do not provide any atomicity
// guarantees, so we can avoid the locking logic.

ssize_t readvFull(int fd, iovec* iov, int count) {
  return wrapvFull(folly::fileops::read, fd, iov, count);
}

ssize_t preadvFull(int fd, iovec* iov, int count, off_t offset) {
  return wrapvFull(pread, fd, iov, count, offset);
}

ssize_t writevFull(int fd, iovec* iov, int count) {
  return wrapvFull(folly::fileops::write, fd, iov, count);
}

ssize_t pwritevFull(int fd, iovec* iov, int count, off_t offset) {
  return wrapvFull(pwrite, fd, iov, count, offset);
}
#endif // _WIN32

WriteFileAtomicOptions& WriteFileAtomicOptions::setPermissions(
    mode_t _permissions) {
  permissions = _permissions;
  return *this;
}

WriteFileAtomicOptions& WriteFileAtomicOptions::setSyncType(
    SyncType _syncType) {
  syncType = _syncType;
  return *this;
}

WriteFileAtomicOptions& WriteFileAtomicOptions::setTemporaryDirectory(
    std::string _temporaryDirectory) {
  temporaryDirectory = std::move(_temporaryDirectory);
  return *this;
}

namespace {
void throwIfWriteFileAtomicFailed(
    std::string_view function, std::string_view filename, std::int64_t rc) {
  if (rc != 0) {
    auto msg =
        std::string{function} + "() failed to update " + std::string{filename};
    throw std::system_error(rc, std::generic_category(), msg);
  }
}

// We write the data to a temporary file name first, then atomically rename
// it into place.
//
// If SyncType::WITH_SYNC is used, this ensures that the file contents will
// always be valid, even if we crash or are killed partway through writing out
// data.
int writeFileAtomicNoThrowImpl(
    std::string_view filename,
    iovec* iov,
    int count,
    const WriteFileAtomicOptions& options) {
  // create a null-terminated version of the filename
  auto filePathString = std::string{filename};
  auto temporaryFilePathString = fileutil_detail::getTemporaryFilePathString(
      filePathString, options.temporaryDirectory);

  auto tmpFD = mkstemp(const_cast<char*>(temporaryFilePathString.data()));
  if (tmpFD == -1) {
    return errno;
  }
  bool success = false;
  SCOPE_EXIT {
    if (tmpFD != -1) {
      fileops::close(tmpFD);
    }
    if (!success) {
      unlink(temporaryFilePathString.c_str());
    }
  };

  auto rc = writevFull(tmpFD, iov, count);
  if (rc == -1) {
    return errno;
  }

  rc = fchmod(tmpFD, options.permissions);
  if (rc == -1) {
    return errno;
  }

  // To guarantee atomicity across power failues on POSIX file systems,
  // the temporary file must be explicitly sync'ed before the rename.
  if (options.syncType == SyncType::WITH_SYNC) {
    rc = fsyncNoInt(tmpFD);
    if (rc == -1) {
      return errno;
    }
  }

  // Close the file before renaming to make sure all data has
  // been successfully written.
  rc = fileops::close(tmpFD);
  tmpFD = -1;
  if (rc == -1) {
    return errno;
  }

  rc = rename(temporaryFilePathString.c_str(), filePathString.c_str());
  if (rc == -1) {
    return errno;
  }
  success = true;
  return 0;
}
} // namespace

int writeFileAtomicNoThrow(
    std::string_view filename,
    iovec* iov,
    int count,
    mode_t permissions,
    SyncType syncType) {
  return writeFileAtomicNoThrowImpl(
      filename,
      iov,
      count,
      WriteFileAtomicOptions{}
          .setPermissions(permissions)
          .setSyncType(syncType));
}

int writeFileAtomicNoThrow(
    std::string_view filename,
    std::string_view data,
    const WriteFileAtomicOptions& options) {
  auto iov = getIOVecFor(ByteRange{data});
  return writeFileAtomicNoThrowImpl(filename, &iov, 1, options);
}

void writeFileAtomic(
    std::string_view filename,
    iovec* iov,
    int count,
    mode_t permissions,
    SyncType syncType) {
  auto rc = writeFileAtomicNoThrowImpl(
      filename,
      iov,
      count,
      WriteFileAtomicOptions{}
          .setPermissions(permissions)
          .setSyncType(syncType));
  throwIfWriteFileAtomicFailed(__func__, filename, rc);
}

void writeFileAtomic(
    std::string_view filename,
    ByteRange data,
    mode_t permissions,
    SyncType syncType) {
  auto iov = getIOVecFor(data);
  writeFileAtomic(fil
```

### Core Architecture Module: `folly/FileUtil.h`
```
/*
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

#pragma once

#include <sys/stat.h>
#include <sys/types.h>

#include <cassert>
#include <filesystem>
#include <limits>
#include <string_view>

#include <folly/Portability.h>
#include <folly/Range.h>
#include <folly/ScopeGuard.h>
#include <folly/net/NetworkSocket.h>
#include <folly/portability/Fcntl.h>
#include <folly/portability/SysUio.h>
#include <folly/portability/Unistd.h>

namespace folly {

/**
 * Convenience wrappers around some commonly used system calls.  The *NoInt
 * wrappers retry on EINTR.  The *Full wrappers retry on EINTR and also loop
 * until all data is written.  Note that *Full wrappers weaken the thread
 * semantics of underlying system calls.
 */
int openNoInt(const char* name, int flags, mode_t mode = 0666);
// Two overloads, as we may be closing either a file or a socket.
int closeNoInt(int fd);
int closeNoInt(NetworkSocket fd);
int dupNoInt(int fd);
int dup2NoInt(int oldFd, int newFd);
int fsyncNoInt(int fd);
int fdatasyncNoInt(int fd);
int ftruncateNoInt(int fd, off_t len);
int truncateNoInt(const char* path, off_t len);
int flockNoInt(int fd, int operation);
int shutdownNoInt(NetworkSocket fd, int how);

ssize_t readNoInt(int fd, void* buf, size_t count);
ssize_t preadNoInt(int fd, void* buf, size_t count, off_t offset);
ssize_t readvNoInt(int fd, const iovec* iov, int count);
ssize_t preadvNoInt(int fd, const iovec* iov, int count, off_t offset);

ssize_t writeNoInt(int fd, const void* buf, size_t count);
ssize_t pwriteNoInt(int fd, const void* buf, size_t count, off_t offset);
ssize_t writevNoInt(int fd, const iovec* iov, int count);
ssize_t pwritevNoInt(int fd, const iovec* iov, int count, off_t offset);

/**
 * Wrapper around read() (and pread()) that, in addition to retrying on
 * EINTR, will loop until all data is read.
 *
 * This wrapper is only useful for blocking file descriptors (for non-blocking
 * file descriptors, you have to be prepared to deal with incomplete reads
 * anyway), and only exists because POSIX allows read() to return an incomplete
 * read if interrupted by a signal (instead of returning -1 and setting errno
 * to EINTR).
 *
 * Note that this wrapper weakens the thread safety of read(): the file pointer
 * is shared between threads, but the system call is atomic.  If multiple
 * threads are reading from a file at the same time, you don't know where your
 * data came from in the file, but you do know that the returned bytes were
 * contiguous.  You can no longer make this assumption if using readFull().
 * You should probably use pread() when reading from the same file descriptor
 * from multiple threads simultaneously, anyway.
 *
 * Note that readvFull and preadvFull require iov to be non-const, unlike
 * readv and preadv.  The contents of iov after these functions return
 * is unspecified.
 */
[[nodiscard]] ssize_t readFull(int fd, void* buf, size_t count);
[[nodiscard]] ssize_t preadFull(int fd, void* buf, size_t count, off_t offset);
[[nodiscard]] ssize_t readvFull(int fd, iovec* iov, int count);
[[nodiscard]] ssize_t preadvFull(int fd, iovec* iov, int count, off_t offset);

/**
 * Similar to readFull and preadFull above, wrappers around write() and
 * pwrite() that loop until all data is written.
 *
 * Generally, the write() / pwrite() system call may always write fewer bytes
 * than requested, just like read().  In certain cases (such as when writing to
 * a pipe), POSIX provides stronger guarantees, but not in the general case.
 * For example, Linux (even on a 64-bit platform) won't write more than 2GB in
 * one write() system call.
 *
 * Note that writevFull and pwritevFull require iov to be non-const, unlike
 * writev and pwritev.  The contents of iov after these functions return
 * is unspecified.
 *
 * These functions return -1 on error, or the total number of bytes written
 * (which is always the same as the number of requested bytes) on success.
 */
ssize_t writeFull(int fd, const void* buf, size_t count);
ssize_t pwriteFull(int fd, const void* buf, size_t count, off_t offset);
ssize_t writevFull(int fd, iovec* iov, int count);
ssize_t pwritevFull(int fd, iovec* iov, int count, off_t offset);

/**
 * Read entire file (if num_bytes is defaulted) or no more than
 * num_bytes (otherwise) into container *out. The container is assumed
 * to be contiguous, with element size equal to 1, and offer size(),
 * reserve(), and random access (e.g. std::vector<char>, std::string,
 * fbstring).
 *
 * Returns: true on success or false on failure. In the latter case
 * errno will be set appropriately by the failing system primitive.
 */
template <class Container>
bool readFile(
    int fd,
    Container& out,
    size_t num_bytes = std::numeric_limits<size_t>::max()) {
  static_assert(
      sizeof(out[0]) == 1,
      "readFile: only containers with byte-sized elements accepted");

  size_t soFar = 0; // amount of bytes successfully read
  SCOPE_EXIT {
    assert(out.size() >= soFar); // resize better doesn't throw
    out.resize(soFar);
  };

  // Obtain file size:
  struct stat buf;
  if (fstat(fd, &buf) == -1) {
    return false;
  }
  // Some files (notably under /proc and /sys on Linux) lie about
  // their size, so treat the size advertised by fstat under advise
  // but don't rely on it. In particular, if the size is zero, we
  // should attempt to read stuff. If not zero, we'll attempt to read
  // one extra byte.
  constexpr size_t initialAlloc = 1024 * 4;
  out.resize(
      std::min(
          buf.st_size > 0 ? (size_t(buf.st_size) + 1) : initialAlloc,
          num_bytes));

  while (soFar < out.size()) {
    const auto actual = readFull(fd, &out[soFar], out.size() - soFar);
    if (actual == -1) {
      return false;
    }
    soFar += actual;
    if (soFar < out.size()) {
      // File exhausted
      break;
    }
    // Ew, allocate more memory. Use exponential growth to avoid
    // quadratic behavior. Cap size to num_bytes.
    out.resize(std::min(out.size() * 3 / 2, num_bytes));
  }

  return true;
}

/**
 * Same as above, but takes in a file name instead of fd
 */
template <class Container>
bool readFile(
    const char* file_name,
    Container& out,
    size_t num_bytes = std::numeric_limits<size_t>::max()) {
  assert(file_name);

  const auto fd = openNoInt(file_name, O_RDONLY | O_CLOEXEC);
  if (fd == -1) {
    return false;
  }

  SCOPE_EXIT {
    // Ignore errors when closing the file
    closeNoInt(fd);
  };

  return readFile(fd, out, num_bytes);
}

/**
 * Same as above, but takes a std::filesystem::path instead of fd
 */
template <class Container>
  requires(std::same_as<std::filesystem::path::value_type, char>)
bool readFile(
    const std::filesystem::path& path,
    Container& out,
    size_t num_bytes = std::numeric_limits<size_t>::max()) {
  return readFile(path.c_str(), out, num_bytes);
}

/**
 * Writes container to file. The container is assumed to be
 * contiguous, with element size equal to 1, and offering STL-like
 * methods empty(), size(), and indexed access
 * (e.g. std::vector<char>, std::string, fbstring, StringPiece).
 *
 * "flags" dictates the open flags to use. Default is to create file
 * if it doesn't exist and truncate it.
 *
 * Returns: true on success or false on failure. In the latter case
 * errno will be set appropriately by the failing system primitive.
 *
 * Note that this function may leave the file in a partially written state on
 * failure.  Use writeFileAtomic() if you want to ensure that the existing file
 * state will be unchanged on error.
 */
template <class Container>
bool writeFile(
    const Container& data,
    const char* filename,
    int flags = O_WRONLY | O_CREAT | O_TRUNC,
    mode_t mode = 0666) {
  static_assert(
      sizeof(data[0]) == 1, "writeFile works with element size equal to 1");
  int fd = fileops::open(filename, flags, mode);
  if (fd == -1) {
    return false;
  }
  bool ok = data.empty() ||
      writeFull(fd, &data[0], data.size()) == static_cast<ssize_t>(data.size());
  return closeNoInt(fd) == 0 && ok;
}

/**
 * Same as above, but takes a std::filesystem::path instead of filename
 */
template <class Container>
  requires(std::same_as<std::filesystem::path::value_type, char>)
bool writeFile(
    const Container& data,
    const std::filesystem::path& filename,
    int flags = O_WRONLY | O_CREAT | O_TRUNC,
    mode_t mode = 0666) {
  return writeFile(data, filename.c_str(), flags, mode);
}

/* For atomic writes, do we sync to guarantee ordering or not? */
enum class SyncType {
  WITH_SYNC,
  WITHOUT_SYNC,
};

class WriteFileAtomicOptions {
 public:
  WriteFileAtomicOptions() = default;

  mode_t permissions{0644};
  SyncType syncType{SyncType::WITHOUT_SYNC};
  std::string temporaryDirectory;

  // The mode bits used for the temporary file
  WriteFileAtomicOptions& setPermissions(mode_t);

  // The default implementation does not sync the data to storage before the
  // rename.  Therefore, the write is *not* atomic in the event of a power
  // failure or OS crash.  To guarantee atomicity in these cases, specify
  // syncType = WITH_SYNC, which will incur a performance cost of waiting for
  // the data to be persisted to storage.  Note that the return of the function
  // does not guarantee the directory modifications have been written to disk; a
  // further sync of the directory after the function returns is required to
  // ensure the modification is durable.
  Write
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #348** (2016-03-19): **Commit 2a0cb937 breaks compilation on OS X Yosemite**
  *Symptoms*: OS X Yosemite doesn't seem to know about __NR_gettid, but does know about SYS_gettid. 
  **Post-Mortem & Fix Analysis**:
  > Already fixed. 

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

### Incident Patch 1: `edf4ac3b` (2026-12-04)
**Commit Message**: Remove wall-clock races from EventBase tests

Summary:
Busy runners can deliver several timers in one loop turn. Check that timers do not fire early and fire in order, rather than imposing a small lateness budget. Measure each rearm from when it was scheduled, and cancel the third arm as soon as the second callback has armed it. Keep the callbacks under test for EventBase destruction pending until teardown.

Drive `ReadPersist` writes from completed reads and make `ReadWrite`'s peer drain happen after the one-shot read, so socket readiness order no longer depends on timer spacing. Keep the callback counts and byte-count checks.

___

landed-with-radar-review

Differential Revision: D136321691

fbshipit-source-id: 2475721c04ba45362aa476ce8261031a8fde18eb

**File**: `folly/io/async/test/EventBaseTestLib.h` (modified, +88/-89)
```diff
@@ -14,6 +14,7 @@
  * limitations under the License.
  */
 
+#include <array>
 #include <atomic>
 #include <iostream>
 #include <memory>
@@ -338,47 +339,41 @@ TYPED_TEST_P(EventBaseTest, ReadPersist) {
   auto evbPtr = this->makeEventBase();
   folly::EventBase& eb = *evbPtr;
   SocketPair sp;
+  static constexpr std::array<size_t, 3> kReadSizes{1024, 2211, 4096};
+  static constexpr size_t kUnreadSize = 100;
 
-  // Register for read events
-  TestHandler handler(&eb, sp[0]);
-  handler.registerHandler(EventHandler::READ | EventHandler::PERSIST);
+  class PersistentReader : public TestHandler {
+   public:
+    PersistentReader(EventBase* evb, int readFd, int writeFd)
+        : TestHandler(evb, readFd), writeFd_(writeFd) {}
 
-  // Register several timeouts to perform writes
-  ScheduledEvent events[] = {
-      {10, EventHandler::WRITE, 1024, 0},
-      {20, EventHandler::WRITE, 2211, 0},
-      {30, EventHandler::WRITE, 4096, 0},
-      {100, EventHandler::WRITE, 100, 0},
-      {0, 0, 0, 0},
-  };
-  TimePoint start;
-  scheduleEvents(&eb, sp[1], events);
+    void handlerReady(uint16_t events) noexcept override {
+      TestHandler::handlerReady(events);
+      const auto reads = log.size();
+      if (reads < kReadSizes.size()) {
+        writeToFD(writeFd_, kReadSizes[reads]);
+      } else if (reads == kReadSizes.size()) {
+        unregisterHandler();
+        writeToFD(writeFd_, kUnreadSize);
+      }
+    }
 
-  // Schedule a timeout to unregister the handler after the third write
-  eb.tryRunAfterDelay(std::bind(&TestHandler::unregisterHandler, &handler), 85);
+   private:
+    int writeFd_;
+  };
 
-  // Loop
+  PersistentReader handler(&eb, sp[0], sp[1]);
+  handler.registerHandler(EventHandler::READ | EventHandler::PERSIST);
+  writeToFD(sp[1], kReadSizes.front());
   eb.loop();
-  TimePoint end;
 
-  // The handler should have received the first 3 events,
-  // then been unregistered after that.
-  ASSERT_EQ(handler.log.size(), 3);
-  for (int n = 0; n < 3; ++n) {
-    ASSERT_EQ(handler.log[n].events, EventHandler::READ);
-    T_CHECK_TIMEOUT(
-        start,
-        handler.log[n].timestamp,
-        std::chrono::milliseconds(events[n].milliseconds));
-    ASSERT_EQ(handler.log[n].bytesRead, events[n].length);
-    ASSERT_EQ(handler.log[n].bytesWritten, 0);
+  ASSERT_EQ(handler.log.size(), kReadSizes.size());
+  for (size_t n = 0; n < kReadSizes.size(); ++n) {
+    EXPECT_EQ(handler.log[n].events, EventHandler::READ);
+    EXPECT_EQ(handler.log[n].bytesRead, kReadSizes[n]);
+    EXPECT_EQ(handler.log[n].bytesWritten, 0);
   }
-  T_CHECK_TIMEOUT(
-      start, end, std::chrono::milliseconds(events[3].milliseconds));
-
-  // Make sure the data from the last write is still waiting to be read
-  size_t bytesRemaining = readUntilEmpty(sp[0]);
-  ASSERT_EQ(bytesRemaining, events[3].length);
+  EXPECT_EQ(readUntilEmpty(sp[0]), kUnreadSize);
 }
 
 /**
@@ -588,33 +583,20 @@ TYPED_TEST_P(EventBaseTest, ReadWrite) {
   TestHandler handler(&eb, sp[0]);
   handler.registerHandler(EventHandler::READ_WRITE);
 
-  // Register timeouts to perform a write then a read.
-  ScheduledEvent events[] = {
-      {10, EventHandler::WRITE, 2345, 0},
-      {40, EventHandler::READ, 0, 0},
-      {0, 0, 0, 0},
-  };
-  TimePoint start;
-  scheduleEvents(&eb, sp[1], events);
-
-  // Loop
+  // Make the socket readable while it is not writable.
+  constexpr size_t kReadSize = 2345;
+  writeToFD(sp[1], kReadSize);
   eb.loop();
-  TimePoint end;
 
-  // Since we didn't use the EventHandler::PERSIST flag, the handler should
-  // have only noticed readability, then unregistered itself.  Check that only
-  // one event was logged.
   ASSERT_EQ(handler.log.size(), 1);
-  ASSERT_EQ(handler.log[0].events, EventHandler::READ);
-  T_CHECK_TIMEOUT(
-      start,
-      handler.log[0].timestamp,
-      std::chrono::milliseconds(events[0].milliseconds));
-  ASSERT_EQ(handler.log[0].bytesRead, events[0].length);
-  ASSERT_EQ(handler.log[0].bytesWritten, 0);
-  ASSERT_EQ(events[1].result, sock0WriteLength);
-  T_CHECK_TIMEOUT(
-      start, end, std::chrono::milliseconds(events[1].milliseconds));
+  EXPECT_EQ(handler.log[0].events, EventHandler::READ);
+  EXPECT_EQ(handler.log[0].bytesRead, kReadSize);
+  EXPECT_EQ(handler.log[0].bytesWritten, 0);
+
+  // Make the socket writable only after the one-shot read was dispatched.
+  EXPECT_EQ(readUntilEmpty(sp[1]), sock0WriteLength);
+  eb.loop();
+  EXPECT_EQ(handler.log.size(), 1);
 }
 
 /**
@@ -1109,17 +1091,23 @@ TYPED_TEST_P(EventBaseTest, RunAfterDelayDestruction) {
     // Schedule a timeout to stop the event loop after 40ms
     eb.tryRunAfterDelay(std::bind(&EventBase::terminateLoopSoon, &eb), 40);
 
-    // Schedule 2 timeouts that would fire after the event loop stops
-    eb.tryRunAfterDelay(std::bind(&TimePoint::reset, &timestamp3), 80);
-    eb.tryRunAfterDelay(std::bind(&TimePoint::reset, &timestamp4), 160);
+    // Keep these pending for destruction, even if the loop wake
```

---

### Incident Patch 2: `bb765b55` (2026-12-04)
**Commit Message**: Fix folly::result value checks folding to false in C++23

Summary:
Under C++23, `folly::result` copy and move assignment can silently skip copying the value: after `r = other;`, `r` reports a value but keeps its old one, or an uninitialized one if it held an error. It still compiles; only tests catch it. On the C++23 canary (D130974586) this fails `result_test` and two Cathode tests (`CapacityTrackerTest.RequestCapacity` segfaults, `I420GstSampleConverterTest.CheckDimensions` gets a null frame).

**Cause.** The assignment operators start with `const bool this_v = this->eos_.is_result_has_value();`. A `const bool` local is a candidate for constant initialization, so clang first tries to evaluate the initializer at compile time, with `std::is_constant_evaluated()` true. C++23 (P2280) lets that attempt refer to `*this` of a runtime object, as long as it reads nothing from it. The packed `rich_exception_ptr` storage's `get_bits()` returns 0 during constant evaluation without reading `data_` (it can't inspect pointer bits there), so `has_sigil()` short-circuits to `false`, the attempt succeeds, and the "has value" checks are compiled as the constant `false`. The generated `result<int>::

**File**: `folly/result/detail/rich_exception_ptr_storage.h` (modified, +6/-0)
```diff
@@ -332,6 +332,12 @@ class rich_exception_ptr_packed_storage
       // Consteval code paths cannot get bit-level access to pointers, so we
       // must assume 0.  `rich_exception_ptr_separate_storage::get_bits` and
       // `rich_exception_ptr_packed_storage::apply_bits...` assert this.
+      //
+      // Still read the data (consteval states store `immortal_storage_`):
+      // since C++23 (P2280), a trial constant evaluation of a runtime object,
+      // like the initializer of `const bool b = res.has_value()`, can reach
+      // here without reading `*this`, and would wrongly fold to 0 bits.
+      [[maybe_unused]] const auto* storage = data_.immortal_storage_;
       return static_cast<bits_t>(0);
     }
     return static_cast<bits_t>(data_.uintptr_ & 0x7);
```

**File**: `folly/result/test/BUCK` (modified, +18/-0)
```diff
@@ -162,6 +162,24 @@ fb_dirsync_cpp_unittest(
     ],
 )
 
+# `result_test` built as C++23, whose constant evaluation rules (P2280) can
+# change runtime behavior that C++20 builds never see.
+# TODO(T301760058): Remove once fbcode builds as C++23 by default.
+fb_dirsync_cpp_unittest(
+    name = "result_cxx23_test",
+    srcs = ["result_test.cpp"],
+    # @lint-ignore BUCKLINT[cxx_language_standard] Linux-only test of C++23 behavior.
+    compiler_flags = ["-std=gnu++23"],
+    deps = [
+        ":common",
+        "//folly/coro:gtest_helpers",
+        "//folly/coro:traits",
+        "//folly/coro/safe:now_task",
+        "//folly/result:gtest_helpers",
+        "//folly/result:or_unwind_epitaph",
+    ],
+)
+
 fb_dirsync_cpp_unittest(
     name = "rich_error_code_bench",
     srcs = ["rich_error_code_bench.cpp"],
```

---

### Incident Patch 3: `3d304968` (2026-12-03)
**Commit Message**: IOBuf free callback calls through a freed executor after its asyncio loop is gone

Summary:
An `IOBuf` wrapping a Python buffer keeps a raw `folly::Executor*` for its free
callback, which schedules the decref there when the buffer is released on a
thread that may not touch Python objects. For a buffer wrapped inside an asyncio
loop that is the loop's executor, which is routinely destroyed first, so a later
release makes a virtual call through freed memory.

This is a use-after-free that crashes in the buffer's free callback.

`AsyncioExecutor` now owns a small handle, shared with every buffer wrapped
through it and cleared under a mutex before any of the executor is torn down;
the callback uses the executor only while the handle still names it. Holding a
reference to the executor instead was tried twice and reverted, because a
teardown that waits on a buffer's lifetime can wait forever with the interpreter
lock held. The new `iobuf_from_asyncio_memoryview` takes the handle, and
`iobuf_from_memoryview` keeps its raw pointer with the contract, now stated,
that its caller keeps the executor alive.

Reviewed By: yfeldblum

Differential Revision: D134644552

fbshipit-source-id: 795455b6

**File**: `folly/python/AsyncioExecutor.h` (modified, +62/-1)
```diff
@@ -25,22 +25,71 @@
 #include <folly/portability/GFlags.h>
 #include <folly/python/Weak.h>
 
+#include <memory>
+#include <mutex>
+
 FOLLY_GFLAGS_DECLARE_uint32(folly_asyncio_executor_drive_time_slice_ms);
 
 namespace folly {
 namespace python {
 
+class AsyncioExecutor;
+
+/**
+ * A weak handle to an executor: it never keeps the executor alive, and it
+ * outlives it, so that a callback which may run after the loop is gone can
+ * discover that rather than call into freed memory. `executor` is null once the
+ * executor has been destroyed; it may only be read, and used, under `mutex`.
+ *
+ * The lock is held for the duration of an enqueue and never for the lifetime of
+ * what was enqueued, so holding a handle does not delay the executor's
+ * destruction.
+ */
+struct AsyncioExecutorWeakHandle {
+  std::mutex mutex;
+  AsyncioExecutor* executor{nullptr};
+};
+
 class AsyncioExecutor : public DrivableExecutor {
  public:
-  ~AsyncioExecutor() override { DCHECK_EQ(keepAliveCounter_, 0); }
+  AsyncioExecutor() { weakHandle_->executor = this; }
+
+  ~AsyncioExecutor() override {
+    // Backstop only. By the time a base destructor runs, a derived class's
+    // members are already gone, so a subclass that can be deleted directly
+    // must invalidate in its own destructor.
+    invalidateWeakHandle();
+    DCHECK_EQ(keepAliveCounter_, 0);
+  }
+
+  /**
+   * A callback that may outlive the loop holds this instead of a raw pointer.
+   * Invalidated on every destruction route, so it also covers executors this
+   * class never owned and never calls drop() on, such as those installed by
+   * setExecutorForLoop.
+   */
+  const std::shared_ptr<AsyncioExecutorWeakHandle>& weakHandle() const {
+    return weakHandle_;
+  }
 
  protected:
+  /**
+   * Idempotent, and ordered before any member teardown by every caller: a
+   * callback that is inside the locked region blocks the invalidation until it
+   * has finished enqueuing, and a callback that arrives afterwards sees null.
+   */
+  void invalidateWeakHandle() noexcept {
+    std::lock_guard guard(weakHandle_->mutex);
+    weakHandle_->executor = nullptr;
+  }
+
   /**
    * This function must be called before the parent python loop is closed. It
    * takes care of draining any pending callbacks and destroying the executor
    * instance.
    */
   void drop() noexcept {
+    invalidateWeakHandle();
     keepAliveRelease();
 
     /**
@@ -80,6 +129,8 @@ class AsyncioExecutor : public DrivableExecutor {
 
  private:
   std::atomic<size_t> keepAliveCounter_{1};
+  std::shared_ptr<AsyncioExecutorWeakHandle> weakHandle_{
+      std::make_shared<AsyncioExecutorWeakHandle>()};
 };
 
 // Helper to ensure that `drop` is called reliably
@@ -111,6 +162,16 @@ class NotificationQueueAsyncioExecutor
       std::chrono::milliseconds driveTimeSlice) noexcept
       : driveTimeSlice_(driveTimeSlice) {}
 
+  // Ordered before `queue_` is destroyed, which a base destructor would not be.
+  ~NotificationQueueAsyncioExecutor() override { invalidateWeakHandle(); }
+  NotificationQueueAsyncioExecutor(const NotificationQueueAsyncioExecutor&) =
+      delete;
+  NotificationQueueAsyncioExecutor& operator=(
+      const NotificationQueueAsyncioExecutor&) = delete;
+  NotificationQueueAsyncioExecutor(NotificationQueueAsyncioExecutor&&) = delete;
+  NotificationQueueAsyncioExecutor& operator=(
+      NotificationQueueAsyncioExecutor&&) = delete;
+
   struct Stats {
     size_t driveCount{0};
   };
```

**File**: `folly/python/BUCK` (modified, +4/-1)
```diff
@@ -287,7 +287,10 @@ fb_dirsync_cpp_library(
     platforms = CYTHON_DEFAULT_PLATFORMS,
     use_raw_headers = True,
     xplat_impl = folly_xplat_library,
-    deps = [":weak"],
+    deps = [
+        ":asyncio_executor",
+        ":weak",
+    ],
     exported_deps = [
         "fbsource//third-party/python:python",
         "//folly:executor",
```

**File**: `folly/python/executor.h` (modified, +3/-1)
```diff
@@ -51,7 +51,9 @@ FOLLY_PYTHON_EXECUTOR_API folly::Executor* getExecutor();
 
 // Returns -1 if an executor was already set for loop, 0 otherwise. A NULL
 // executor clears the current executor (caller is responsible for freeing
-// any existing executor).
+// any existing executor). Free an executor you installed only on the loop's
+// own thread or after the loop has stopped running, once you have cleared it
+// here; a buffer being wrapped on the loop's thread may still be reading it.
 FOLLY_PYTHON_EXECUTOR_API int setExecutorForLoop(
     PyObject* loop, AsyncioExecutor* executor);
 
```

**File**: `folly/python/iobuf.pyx` (modified, +6/-2)
```diff
@@ -14,7 +14,7 @@
 
 import sys
 from builtins import memoryview as py_memoryview
-from folly.executor cimport get_running_executor
+from folly.executor cimport cAsyncioExecutor, get_running_executor
 from cpython cimport Py_buffer
 from cpython.bytes cimport PyBytes_AS_STRING, PyBytes_FromStringAndSize
 from weakref import WeakValueDictionary
@@ -30,6 +30,10 @@ cdef extern from "Python.h":
     Py_ssize_t PY_SSIZE_T_MAX
 
 
+cdef extern from "folly/python/iobuf_ext.h" namespace "folly::python":
+    unique_ptr[cIOBuf] iobuf_from_asyncio_memoryview(cAsyncioExecutor*, PyObject*, void*, uint64_t)
+
+
 cdef bytes iobuf_chain_to_bytes(cIOBuf* head):
     if head == NULL:
         raise ValueError("Cannot convert a null IOBuf")
@@ -68,7 +72,7 @@ cdef unique_ptr[cIOBuf] from_python_buffer(memoryview view):
     if not view.is_c_contig() and not view.is_f_contig():
         raise ValueError("View must be contiguous")
     return move(
-        iobuf_from_memoryview(
+        iobuf_from_asyncio_memoryview(
             get_running_executor(True),
             <PyObject*>view,
             view.view.buf,
```

**File**: `folly/python/iobuf_ext.cpp` (modified, +102/-63)
```diff
@@ -16,7 +16,10 @@
 
 #include <cstdint>
 #include <cstring>
+#include <memory>
+#include <mutex>
 
+#include <folly/python/AsyncioExecutor.h>
 #include <folly/python/Weak.h>
 #include <folly/python/iobuf_ext.h>
 
@@ -34,8 +37,12 @@ namespace folly::python {
 namespace {
 
 struct PyBufferData {
-  folly::Executor* executor;
-  PyObject* py_object;
+  // At most one of these is set. `weakHandle` is the safe form: it survives its
+  // executor and reports that it has gone. `executor` is the raw form kept for
+  // callers that guarantee their executor outlives the buffer.
+  std::shared_ptr<AsyncioExecutorWeakHandle> weakHandle;
+  folly::Executor* executor{nullptr};
+  PyObject* py_object{nullptr};
   // The interpreter the buffer was wrapped under, by ID rather than address:
   // once an interpreter ends, a later one can be allocated where it was. A
   // thread attached to a different one holds that interpreter's lock, not
@@ -47,77 +54,109 @@ struct PyBufferData {
   int64_t interpId{-1};
 };
 
+// False when no executor is available any more, so the caller must fall back.
+bool scheduleDecref(const PyBufferData& py_data, PyObject* pyObject) {
+  auto decref = [pyObject]() {
+    if (!Py_IsFinalizing()) {
+      PyGILState_STATE gil_state = PyGILState_Ensure();
+      Py_DECREF(pyObject);
+      PyGILState_Release(gil_state);
+    }
+  };
+
+  if (py_data.weakHandle) {
+    std::lock_guard guard(py_data.weakHandle->mutex);
+    if (auto* executor = py_data.weakHandle->executor) {
+      executor->add(std::move(decref));
+      return true;
+    }
+    return false;
+  }
+
+  if (py_data.executor != nullptr) {
+    py_data.executor->add(std::move(decref));
+    return true;
+  }
+
+  return false;
+}
+
+void releasePyBuffer(void* /* buf */, void* userData) {
+  auto* py_data = (PyBufferData*)userData;
+  auto* pyObject = py_data->py_object;
+  // First of all make sure python is not finalizing, in that case don't
+  // bother taking care of memory the process is about to die anyway.
+  if (!Py_IsFinalizing()) {
+    // Only a thread attached to the interpreter that owns the object may
+    // decref it inline. `PyGILState_Check()` cannot tell: CPython stops
+    // checking once any subinterpreter has been created and then reports true
+    // on every thread.
+    if (isAttachedToInterpreter(py_data->interpId)) {
+      // if we have the GIL, we can just decref the object.
+      Py_DECREF(pyObject);
+    } else if (!scheduleDecref(*py_data, pyObject)) {
+      // The task must take the GIL itself: deallocating without it is
+      // undefined behavior (faults on Windows).
+      /*
+        This is the last ditch effort. We don't have the GIL and we have
+        no asyncio executor.  In this case we will attempt to use the
+        pendingCall interface to cpython.  This is likely to fail under
+        heavy load due to lock contention.
+      */
+      int ret = Py_AddPendingCall(
+          [](void* userData1) {
+            Py_DECREF((PyObject*)userData1);
+            return 0;
+          },
+          (void*)pyObject);
+      if (ret == -1) {
+        // That failed, we are out of options
+        // Grab the gil and decref the object
+        // This is better than leaking memory
+        PyGILState_STATE gil_state = PyGILState_Ensure();
+        Py_DECREF(pyObject);
+        PyGILState_Release(gil_state);
+      }
+    }
+  }
+  delete py_data;
+}
+
+std::unique_ptr<folly::IOBuf> takeOwnershipOfPyBuffer(
+    PyBufferData* py_data, PyObject* py_object, void* buf, uint64_t length) {
+  Py_INCREF(py_object);
+  py_data->py_object = py_object;
+  // -1 only if a caller ever wraps while unattached: no thread matches it, so
+  // the decref is never made inline.
+  PyThreadState* tstate = attachedThreadState();
+  py_data->interpId = tstate != nullptr
+      ? PyInterpreterState_GetID(PyThreadState_GetInterpreter(tstate))
+      : -1;
+  return folly::IOBuf::takeOwnership(buf, length, releasePyBuffer, py_data);
+}
+
 } // namespace
 
 std::unique_ptr<folly::IOBuf> iobuf_from_memoryview(
     folly::Executor* executor,
     PyObject* py_object,
     void* buf,
     uint64_t length) {
-  Py_INCREF(py_object);
   auto* pyUserData = new PyBufferData();
   pyUserData->executor = executor;
-  pyUserData->py_object = py_object;
-  // -1 only if a caller ever wraps while unattached: no thread matches it, so
-  // the decref is never made inline.
-  PyThreadState* tstate = attachedThreadState();
-  pyUserData->interpId = tstate != nullptr
-      ? PyInterpreterState_GetID(PyThreadState_GetInterpreter(tstate))
-      : -1;
+  return takeOwnershipOfPyBuffer(pyUserData, py_object, buf, length);
+}
 
-  return folly::IOBuf::takeOwnership(
-      buf,
-      length,
-      [](void* /* buf */, void* userData) {
-        auto* py_data = (PyBufferData*)userData;
-        auto* pyObject = py_data->py_object;
-        // First of all make sure python is not finalizing, in that case don't
-        // bother taking c
```

**File**: `folly/python/iobuf_ext.h` (modified, +14/-0)
```diff
@@ -32,11 +32,25 @@
 namespace folly::python {
 
 #if !defined(__APPLE__) || !(TARGET_OS_SIMULATOR || TARGET_OS_IPHONE)
+class AsyncioExecutor;
+
 // Returns a C++ IOBuf that shares ownership of the given Python memoryview
 // object. The C++ IOBuf can then be exposed and used as a Python IOBuf object.
+//
+// The caller must guarantee that `executor` outlives every buffer wrapped
+// through it, including every clone: the release callback can run long after
+// this call, on a thread without the GIL, and will use `executor` then. An
+// executor bound to an asyncio loop cannot offer that guarantee -- use
+// iobuf_from_asyncio_memoryview for one.
 std::unique_ptr<folly::IOBuf> iobuf_from_memoryview(
     folly::Executor* executor, PyObject* py_object, void* buf, uint64_t length);
 
+// As above, but makes no demand on the executor's lifetime: it is tracked, and
+// a release that happens after the executor is gone falls back to the
+// interpreter's pending-call machinery instead of using freed memory.
+std::unique_ptr<folly::IOBuf> iobuf_from_asyncio_memoryview(
+    AsyncioExecutor* executor, PyObject* py_object, void* buf, uint64_t length);
+
 #endif // Apple mobile OSes ship no Python interpreter
 
 // Returns a C++ IOBuf that OWNS a copy of the data from buf. Unlike
```

**File**: `folly/python/test/BUCK` (modified, +1/-0)
```diff
@@ -198,6 +198,7 @@ fb_dirsync_cpp_unittest(
         "//folly:portability",
         "//folly/executors:manual_executor",
         "//folly/portability:gtest",
+        "//folly/python:asyncio_executor",
         "//folly/python:iobuf_ext",
     ],
 )
```

**File**: `folly/python/test/IOBufExtTest.cpp` (modified, +189/-20)
```diff
@@ -16,11 +16,17 @@
 
 #include <Python.h>
 
+#include <atomic>
+#include <memory>
+#include <mutex>
+#include <string>
 #include <thread>
+#include <vector>
 
 #include <folly/Portability.h>
 #include <folly/executors/ManualExecutor.h>
 #include <folly/portability/GTest.h>
+#include <folly/python/AsyncioExecutor.h>
 #include <folly/python/iobuf_ext.h>
 
 namespace folly::python {
@@ -38,49 +44,212 @@ struct IOBufExtTest : public testing::Test {
   PyGILState_STATE gstate_{PyGILState_UNLOCKED};
 };
 
-// Regression test: When the executor passed to
-// iobuf_from_memoryview is destroyed before the IOBuf, the free callback
-// dereferences a dangling Executor* pointer.
-// DISABLED: This test crashes (ASAN heap-use-after-free) until the fix lands.
-TEST_F(
-    IOBufExtTest, DISABLED_testFreeCallbackShouldSurviveExecutorDestruction) {
-  // Create a Python bytes object to serve as the backing buffer.
+// Regression: the free callback used to keep a raw Executor* and call add()
+// on it after the loop that owned the executor had gone.
+TEST_F(IOBufExtTest, testFreeCallbackShouldSurviveExecutorDestruction) {
   PyObject* pyBytes = PyBytes_FromStringAndSize("hello", 5);
   ASSERT_NE(pyBytes, nullptr);
   auto initialRefcnt = Py_REFCNT(pyBytes);
 
   std::unique_ptr<folly::IOBuf> iobuf;
   {
-    // Create an executor with a limited lifetime.
-    auto executor = std::make_unique<folly::ManualExecutor>();
-
-    // Wrap the Python buffer in an IOBuf, passing the executor.
-    // iobuf_from_memoryview does Py_INCREF internally.
-    iobuf = iobuf_from_memoryview(
+    auto executor = NotificationQueueAsyncioExecutor::create();
+    iobuf = iobuf_from_asyncio_memoryview(
         executor.get(),
         pyBytes,
         PyBytes_AS_STRING(pyBytes),
         PyBytes_GET_SIZE(pyBytes));
     ASSERT_NE(iobuf, nullptr);
     EXPECT_EQ(Py_REFCNT(pyBytes), initialRefcnt + 1);
+    // drop() runs here, and with it delete this.
+  }
+
+  std::thread([&iobuf]() { iobuf.reset(); }).join();
+
+  Py_MakePendingCalls();
+
+  EXPECT_EQ(Py_REFCNT(pyBytes), initialRefcnt);
+  Py_DECREF(pyBytes);
+}
+
+// An executor installed by setExecutorForLoop is owned by its C++ caller, not
+// by the Python wrapper, so its drop() is driven from outside folly.
+TEST_F(IOBufExtTest, testFreeCallbackShouldSurviveExternallyOwnedExecutor) {
+  struct ExternalExecutor : public DroppableAsyncioExecutor<ExternalExecutor> {
+    void add(folly::Func) override {}
+    void drive() noexcept override {}
+  };
 
-    // Executor is destroyed here while IOBuf still holds a raw pointer to it.
+  PyObject* pyBytes = PyBytes_FromStringAndSize("extern", 6);
+  ASSERT_NE(pyBytes, nullptr);
+  auto initialRefcnt = Py_REFCNT(pyBytes);
+
+  std::unique_ptr<folly::IOBuf> iobuf;
+  {
+    auto executor = ExternalExecutor::create();
+    iobuf = iobuf_from_asyncio_memoryview(
+        executor.get(),
+        pyBytes,
+        PyBytes_AS_STRING(pyBytes),
+        PyBytes_GET_SIZE(pyBytes));
+    ASSERT_NE(iobuf, nullptr);
+    EXPECT_EQ(Py_REFCNT(pyBytes), initialRefcnt + 1);
   }
 
-  // Destroy the IOBuf from a thread that has never held the GIL, just like
-  // the ServiceRouter fiber thread in production. Before the fix, this
-  // crashed (SIGSEGV) via executor->add() on the dangling pointer. After
-  // the fix, it falls through to Py_AddPendingCall.
   std::thread([&iobuf]() { iobuf.reset(); }).join();
 
-  // Py_AddPendingCall queues the decref; flush it.
   Py_MakePendingCalls();
 
-  // The Python object's refcount should be back to the initial value.
   EXPECT_EQ(Py_REFCNT(pyBytes), initialRefcnt);
   Py_DECREF(pyBytes);
 }
 
+// Releases that straddle the executor's destruction. The ordering and the
+// locking are both load-bearing: reading the pointer under the lock but
+// enqueuing after unlocking, or invalidating only in the base destructor,
+// are both wrong and are both invisible to a test that releases strictly
+// before or strictly after teardown.
+template <typename ExecutorT>
+void raceReleaseAgainstDrop(PyGILState_STATE& gstate) {
+  constexpr int kRounds = 200;
+  constexpr int kBuffers = 200;
+
+  PyObject* pyBytes = PyBytes_FromStringAndSize("race", 4);
+  ASSERT_NE(pyBytes, nullptr);
+  auto initialRefcnt = Py_REFCNT(pyBytes);
+
+  for (int round = 0; round < kRounds; ++round) {
+    auto executor = ExecutorT::create();
+    std::vector<std::unique_ptr<folly::IOBuf>> buffers;
+    buffers.reserve(kBuffers);
+    for (int i = 0; i < kBuffers; ++i) {
+      buffers.push_back(iobuf_from_asyncio_memoryview(
+          executor.get(),
+          pyBytes,
+          PyBytes_AS_STRING(pyBytes),
+          PyBytes_GET_SIZE(pyBytes)));
+    }
+
+    std::atomic<int> released{0};
+    // The releasing thread needs the GIL for the fallback decref, and the
+    // pending-call queue is small, so this thread must not hold it while
+    // joining.
+    PyGILState_Release(gstate);
+    PyThreadState* saved = PyEval_SaveThread();
+    {
+      std
```

#### Recent Merged Pull Requests:
- **PR #2767** (closed): Add rseq-backed getcpu support to CacheLocality and AccessSpreader (@mapleFU)
- **PR #2763** (closed): fix(map-util): format enum keys as underlying value on fmt 9 too (@sinhaparth5)
- **PR #2759** (closed): Pack capacityScale in PackedSizeAndChunkShift to avoid cold chunks_[0] loads in clearImpl (@suyashmahar)
- **PR #2757** (closed): Fix Subprocess.cpp build with clang and glibc >= 2.40 fortify (@adiroy28852)
- **PR #2756** (2026-11-18): Re-sync with internal repository (@meta-codesync[bot])
- **PR #2755** (closed): Fix dead fmt format-syntax link in logging docs (@farisbasha)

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

## X. Remove wall-clock races from EventBase tests

**RULE**:
When implementing operations in `folly/io/async/test/EventBaseTestLib.h`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meta/folly. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `edf4ac3b`: Remove wall-clock races from EventBase tests. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `folly/io/async/test/EventBaseTestLib.h`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include <array>
  static constexpr std::array<size_t, 3> kReadSizes{1024, 2211, 4096};
  static constexpr size_t kUnreadSize = 100;
  class PersistentReader : public TestHandler {
   public:
    PersistentReader(EventBase* evb, int readFd, int writeFd)
        : TestHandler(evb, readFd), writeFd_(writeFd) {}
    void handlerReady(uint16_t events) noexcept override {
      TestHandler::handlerReady(events);
      const auto reads = log.size();
      if (reads < kReadSizes.size()) {
        writeToFD(writeFd_, kReadSizes[reads]);
      } else if (reads == kReadSizes.size()) {
        unregisterHandler();
        writeToFD(writeFd_, kUnreadSize);
      }
    }
   private:
    int writeFd_;
  };
  PersistentReader handler(&eb, sp[0], sp[1]);
  handler.registerHandler(EventHandler::READ | EventHandler::PERSIST);
  writeToFD(sp[1], kReadSizes.front());
  ASSERT_EQ(handler.log.size(), kReadSizes.size());
  for (size_t n = 0; n < kReadSizes.size(); ++n) {
    EXPECT_EQ(handler.log[n].events, EventHandler::READ);
    EXPECT_EQ(handler.log[n].bytesRead, kReadSizes[n]);
    EXPECT_EQ(handler.log[n].bytesWritten, 0);
  EXPECT_EQ(readUntilEmpty(sp[0]), kUnreadSize);
  // Make the socket readab
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
  // Register for read events
  TestHandler handler(&eb, sp[0]);
  handler.registerHandler(EventHandler::READ | EventHandler::PERSIST);
  // Register several timeouts to perform writes
  ScheduledEvent events[] = {
      {10, EventHandler::WRITE, 1024, 0},
      {20, EventHandler::WRITE, 2211, 0},
      {30, EventHandler::WRITE, 4096, 0},
      {100, EventHandler::WRITE, 100, 0},
      {0, 0, 0, 0},
  };
  TimePoint start;
  scheduleEvents(&eb, sp[1], events);
  // Schedule a timeout to unregister the handler after the third write
  eb.tryRunAfterDelay(std::bind(&TestHandler::unregisterHandler, &handler), 85);
  // Loop
  TimePoint end;
  // The handler should have received the first 3 events,
  // then been unregistered after that.
  ASSERT_EQ(handler.log.size(), 3);
  for (int n = 0; n < 3; ++n) {
    ASSERT_EQ(handler.log[n].events, EventHandler::READ);
    T_CHECK_TIMEOUT(
        start,
        handler.log[n].timestamp,
        std::chrono::milliseconds(events[n].milliseconds));
    ASSERT_EQ(handler.log[n].bytesRead, events[n].length);
    ASSERT_EQ(handler.log[n].bytesWritten, 0);
  T_CHECK_TIMEOUT(
      start, end, std::chrono::milliseconds(events[3].milliseconds));

  // 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `edf4ac3b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
