# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: dragonflydb/dragonfly Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "dragonflydb/dragonfly",
  "source_url": "https://github.com/dragonflydb/dragonfly",
  "source_version": "36773a14",
  "license": "NOASSERTION",
  "timestamp": "2026-12-17T22:57:41.593Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dragonflydb-dragonfly",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dragonflydb/dragonfly](https://github.com/dragonflydb/dragonfly) (Revision: `36773a14`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-17T22:57:41.593Z`  
> **Learning ID**: `learn-github-dragonflydb-dragonfly`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from dragonflydb/dragonfly:

# Forensic Learning Record (Deep Inspection): dragonflydb/dragonfly

> **Canonical Artifact**: `07_PROJECT_LEARNING/dragonflydb-dragonfly-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/dragonflydb/dragonfly](https://github.com/dragonflydb/dragonfly))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-17T22:57:39.523Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `dragonflydb/dragonfly`
- **Description**: A modern replacement for Redis and Memcached
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 32047 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.claude/skills/benchmark/scripts/bench_util.py`
```
"""Shared helpers for benchmark scripts (collect_metrics, make_charts, plot_fill)."""

import os
import sys


def find_first(d, *names):
    """Return the value of the first key in d whose lowercase form contains any of names."""
    if not isinstance(d, dict):
        return None
    for k, v in d.items():
        kl = k.lower()
        for name in names:
            if name.lower() in kl:
                return v
    return None


def percentile_latency_us(d, percentile="99"):
    """Return percentile latency in microseconds across old and new bench JSON schemas."""
    if not isinstance(d, dict):
        return None

    def matches(key):
        lk = key.lower()
        return percentile in lk and ("percentile" in lk or f"p{percentile}" in lk or "th" in lk)

    # Newer dfly_bench/memtier-compatible JSON nests percentile latencies in milliseconds.
    nested = find_first(d, "Percentile Latencies")
    if isinstance(nested, dict):
        for key, value in nested.items():
            if matches(key):
                return value * 1000

    for key, value in d.items():
        if not matches(key):
            continue
        # Older benchmark fixtures use "Percentile 99.00" directly in microseconds.
        # Newer time-series samples use "p99.00" directly in milliseconds.
        if key.lower().startswith(f"p{percentile}"):
            return value * 1000
        return value

    return None


def import_matplotlib():
    """Import matplotlib with Agg backend; exit with a helpful message if missing."""
    try:
        import matplotlib

        matplotlib.use("Agg")
        import matplotlib.pyplot as plt

        return plt
    except ImportError:
        print("matplotlib required: pip install matplotlib", file=sys.stderr)
        sys.exit(1)


def parse_series_specs(specs):
    """Yield (label, path) from a list of 'LABEL=path' strings, warning on bad entries."""
    for spec in specs:
        if "=" not in spec:
            print(f"warning: bad --series '{spec}', expected LABEL=path", file=sys.stderr)
            continue
        label, path = spec.split("=", 1)
        yield label, path


def save_figure(fig, out_path, dpi=120):
    """Create output directory if needed, save figure, and print the path."""
    d = os.path.dirname(out_path)
    if d:
        os.makedirs(d, exist_ok=True)
    fig.tight_layout()
    fig.savefig(out_path, dpi=dpi)
    print(f"wrote {out_path}")

```

### Core Architecture Module: `src/core/allocation_tracker.h`
```
// Copyright 2024, DragonflyDB authors.  All rights reserved.
// See LICENSE for licensing terms.
//
#pragma once

#include <absl/container/inlined_vector.h>
#include <mimalloc.h>

#include <cstddef>

namespace dfly {

// Allows "tracking" of memory allocations by size bands. Tracking is naive in that it only prints
// the stack trace of the memory allocation, if matched by size & sampling criteria.
// Supports up to 4 different bands in parallel.
//
// Thread-local. Must be configured in all relevant threads separately.
//
// #define INJECT_ALLOCATION_TRACKER before #include exactly once to override new/delete
class AllocationTracker {
 public:
  struct TrackingInfo {
    size_t lower_bound = 0;
    size_t upper_bound = 0;
    double sample_odds = 0.0;
  };

  // Returns a thread-local reference.
  static AllocationTracker& Get();

  // Will track memory allocations in range [lower, upper]. Sample odds must be between [0, 1],
  // where 1 means all allocations are tracked and 0 means none.
  bool Add(const TrackingInfo& info);

  // Removes all tracking exactly matching lower_bound and upper_bound.
  // Returns true if the tracking range [lower_bound, upper_bound] was removed
  // and false, otherwise.
  bool Remove(size_t lower_bound, size_t upper_bound);

  // Clears *all* tracking.
  void Clear();

  absl::Span<const TrackingInfo> GetRanges() const;

  void ProcessNew(void* ptr, size_t size);
  void ProcessDelete(void* ptr);

 private:
  void UpdateAbsSizes();

  absl::InlinedVector<TrackingInfo, 4> tracking_;
  bool inside_tracker_ = false;
  size_t abs_min_size_ = 0;
  size_t abs_max_size_ = 0;
};

}  // namespace dfly

#ifdef INJECT_ALLOCATION_TRACKER
// Code here is copied from mimalloc-new-delete, and modified to add tracking
void operator delete(void* p) noexcept {
  dfly::AllocationTracker::Get().ProcessDelete(p);
  mi_free(p);
};
void operator delete[](void* p) noexcept {
  dfly::AllocationTracker::Get().ProcessDelete(p);
  mi_free(p);
};

void operator delete(void* p, const std::nothrow_t&) noexcept {
  dfly::AllocationTracker::Get().ProcessDelete(p);
  mi_free(p);
}
void operator delete[](void* p, const std::nothrow_t&) noexcept {
  dfly::AllocationTracker::Get().ProcessDelete(p);
  mi_free(p);
}

void* operator new(std::size_t n) noexcept(false) {
  auto v = mi_new(n);
  dfly::AllocationTracker::Get().ProcessNew(v, n);
  return v;
}
void* operator new[](std::size_t n) noexcept(false) {
  auto v = mi_new(n);
  dfly::AllocationTracker::Get().ProcessNew(v, n);
  return v;
}

void* operator new(std::size_t n, const std::nothrow_t& tag) noexcept {
  (void)(tag);
  auto v = mi_new_nothrow(n);
  dfly::AllocationTracker::Get().ProcessNew(v, n);
  return v;
}
void* operator new[](std::size_t n, const std::nothrow_t& tag) noexcept {
  (void)(tag);
  auto v = mi_new_nothrow(n);
  dfly::AllocationTracker::Get().ProcessNew(v, n);
  return v;
}

#if (__cplusplus >= 201402L || _MSC_VER >= 1916)
void operator delete(void* p, std::size_t n) noexcept {
  dfly::AllocationTracker::Get().ProcessDelete(p);
  mi_free_size(p, n);
};
void operator delete[](void* p, std::size_t n) noexcept {
  dfly::AllocationTracker::Get().ProcessDelete(p);
  mi_free_size(p, n);
};
#endif

#if (__cplusplus > 201402L || defined(__cpp_aligned_new))
void operator delete(void* p, std::align_val_t al) noexcept {
  dfly::AllocationTracker::Get().ProcessDelete(p);
  mi_free_aligned(p, static_cast<size_t>(al));
}
void operator delete[](void* p, std::align_val_t al) noexcept {
  dfly::AllocationTracker::Get().ProcessDelete(p);
  mi_free_aligned(p, static_cast<size_t>(al));
}
void operator delete(void* p, std::size_t n, std::align_val_t al) noexcept {
  dfly::AllocationTracker::Get().ProcessDelete(p);
  mi_free_size_aligned(p, n, static_cast<size_t>(al));
};
void operator delete[](void* p, std::size_t n, std::align_val_t al) noexcept {
  dfly::AllocationTracker::Get().ProcessDelete(p);
  mi_free_size_aligned(p, n, static_cast<size_t>(al));
};
void operator delete(void* p, std::align_val_t al, const std::nothrow_t&) noexcept {
  dfly::AllocationTracker::Get().ProcessDelete(p);
  mi_free_aligned(p, static_cast<size_t>(al));
}
void operator delete[](void* p, std::align_val_t al, const std::nothrow_t&) noexcept {
  dfly::AllocationTracker::Get().ProcessDelete(p);
  mi_free_aligned(p, static_cast<size_t>(al));
}

void* operator new(std::size_t n, std::align_val_t al) noexcept(false) {
  auto v = mi_new_aligned(n, static_cast<size_t>(al));
  dfly::AllocationTracker::Get().ProcessNew(v, n);
  return v;
}
void* operator new[](std::size_t n, std::align_val_t al) noexcept(false) {
  auto v = mi_new_aligned(n, static_cast<size_t>(al));
  dfly::AllocationTracker::Get().ProcessNew(v, n);
  return v;
}
void* operator new(std::size_t n, std::align_val_t al, const std::nothrow_t&) noexcept {
  auto v = mi_new_aligned_nothrow(n, static_cast<size_t>(al));
  dfly::AllocationTracker::Get().ProcessNew(v, n);
  return v;
}
void* operator new[](std::size_t n, std::align_val_t al, const std::nothrow_t&) noexcept {
  auto v = mi_new_aligned_nothrow(n, static_cast<size_t>(al));
  dfly::AllocationTracker::Get().ProcessNew(v, n);
  return v;
}
#endif
#endif  // INJECT_ALLOCATION_TRACKER

```

### Core Architecture Module: `src/core/bloom.h`
```
// Copyright 2024, DragonflyDB authors.  All rights reserved.
// See LICENSE for licensing terms.
//

#pragma once

#include <cstdint>
#include <nonstd/expected.hpp>
#include <string>
#include <string_view>
#include <vector>

#include "base/pmr/memory_resource.h"

namespace dfly {

enum class SBFLoadResult : uint8_t {
  kOk,
  kBadVersion,
  kBadInput,
  kTruncatedInput,
  kOutOfRange,
};

const char* ToString(SBFLoadResult res);

// Max false-positive probability a persisted filter may carry. BF.LOADCHUNK and the rdb loader
// must agree on it, else a filter can be built that its own snapshot refuses to load back.
inline constexpr double kMaxSBFFpProb = 0.5;

/// Bloom filter based on the design of https://github.com/jvirkki/libbloom
class Bloom {
 public:
  Bloom() = default;
  Bloom(const Bloom&) = delete;
  Bloom& operator=(const Bloom&) = delete;

  // Note, that Destroy() must be called before calling the d'tor
  ~Bloom();

  // Initializes a new Bloom object
  // entries - entries are silently rounded up to the minimum capacity.
  // fp_prob - False-positive probability of collision. Must be in (0, 1) range.
  // heap
  void Init(uint64_t entries, double fp_prob, PMR_NS::memory_resource* resource);

  // Direct initializer. len*8 must be power of 2.
  void Init(uint8_t* blob, size_t len, unsigned hash_cnt);

  // Destroys the object, must be called before destructing the object.
  // resource - resource with which the object was initialized.
  void Destroy(PMR_NS::memory_resource* resource);

  Bloom(Bloom&& o) noexcept;

  bool Exists(std::string_view str) const;

  // Equivalent to the Exist above but accepts two fingerprints of the item.
  bool Exists(const uint64_t fp[2]) const;

  // Adds an item to the bloom filter.
  // Returns true if element was not present and was added,
  // false - if element (or a collision) had already been added previously.
  bool Add(std::string_view str);
  bool Add(const uint64_t fp[2]);

  size_t bitlen() const {
    return 1ULL << bit_log_;
  }

  // Max element capacity for this bloom filter.
  // Note that capacity is floor(bit_len / bpe), where bpe (bits per element) is
  // derived from fp_prob.
  size_t Capacity(double fp_prob) const;

  std::string_view data() const {
    return std::string_view{reinterpret_cast<const char*>(bf_), bitlen() / 8};
  }

  unsigned hash_cnt() const {
    return hash_cnt_;
  }

  uint8_t* mutable_data() {
    return bf_;
  }

 private:
  bool IsSet(size_t index) const;
  bool Set(size_t index);  // return true if bit was set (i.e was 0 before)

  uint8_t hash_cnt_ = 0;
  uint8_t bit_log_ = 0;    // log of bit length of the filter. bit length is always power of 2.
  uint8_t* bf_ = nullptr;  // pointer to the blob.
};

/**
 * @brief Scalable bloom filter.
 * Based on https://gsd.di.uminho.pt/members/cbm/ps/dbloom.pdf
 * Please note that for SBF, the original paper assumes partitioning of bit space into K
 * disjoint segments where K is number of hash functions. This is done to reduce index collisions.
 * We do not do this, because we use power of 2 bit lengths.
 * TODO: to test the actual rate of this filter.
 */
class SBF {
 public:
  SBF(uint64_t initial_capacity, double fp_prob, double grow_factor, PMR_NS::memory_resource* mr);
  SBF(const SBF&) = delete;

  // C'tor used for loading persisted filters into SBF.
  // Should be followed by AllocateFilter.
  SBF(double grow_factor, double fp_prob, size_t max_capacity, size_t prev_size,
      size_t current_size, PMR_NS::memory_resource* mr);
  ~SBF();

  SBF& operator=(SBF&& src) noexcept;

  uint8_t* AllocateFilter(size_t alloc_size, unsigned hash_cnt);

  bool Add(std::string_view str);
  bool Exists(std::string_view str) const;

  size_t current_size() const {
    return current_size_;
  }

  size_t prev_size() const {
    return prev_size_;
  }

  double grow_factor() const {
    return grow_factor_;
  }

  // expected fp probability for the current filter.
  double fp_probability() const {
    return fp_prob_;
  }

  uint32_t num_filters() const {
    return filters_.size();
  }

  std::string_view data(size_t idx) const {
    return filters_[idx].data();
  }

  unsigned hashfunc_cnt(size_t idx) const {
    return filters_[idx].hash_cnt();
  }

  // max capacity of the current filter.
  size_t max_capacity() const {
    return max_capacity_;
  }

  // Total design capacity across all filters (completed filters plus the current one).
  size_t total_capacity() const {
    return prev_size_ + max_capacity_;
  }

  // Total number of items inserted across all filters.
  size_t total_items() const {
    return prev_size_ + current_size_;
  }

  size_t MallocUsed() const;

  uint8_t* filter_data(size_t idx) {
    return filters_[idx].mutable_data();
  }

  struct StateUpdate {
    double fp_prob;
    size_t max_capacity;
    size_t current_size;
    size_t prev_size;
  };

  void ApplyStateUpdate(const StateUpdate& update);

 private:
  // multiple filters from the smallest to the largest.
  std::vector<Bloom, PMR_NS::polymorphic_allocator<Bloom>> filters_;
  double grow_factor_;
  double fp_prob_;
  size_t prev_size_ = 0;
  size_t current_size_ = 0;
  size_t max_capacity_;
};

// Pair of values returned to a client.
struct SBFChunk {
  // The cursor can have the following values:
  // 1: The data field is a header that should be used to reconstruct the SBF object itself.
  // >1: Filter data. First metadata about filter and SBF, then bytes to copy to filter
  // 0: The filter is fully consumed. The data field must be empty.
  int64_t cursor;
  // Bytes containing either the SBF metadata or filter data, depending on cursor value
  // Maximum size returned is 16MiB. Will always contain data from exactly one filter, does not
  // span multiple filters.
  std::string data;
};

// This class allows sending the contents of an SBF to the caller in chunks, where each chunk is a
// maximum of 16MiB in size. The first chunk sent back contains only the SBF metadata. Following
// chunks contain filter data and a state of the SBF. The loader uses per filter data to update the
// SBF as it encounters new filter items.

/*
SCANDUMP wire output format (all fields little-endian)

  cursor=1 returns the SBF header (12 bytes):
  +-------------------+--------------------+
  | version (4B)      | grow_factor (8B)   |
  +-------------------+--------------------+

  cursor>1 chunks carry filter data. Each filter begins with
  44 bytes of metadata, followed by the raw filter bytes.
  A single filter may span multiple chunks.

  First chunk of a filter:
  +-----------------+----------------+------------+---------------------+
  | hash_cnt 4B     | data_length 8B | fp_prob 8B | max_capacity 8B     |
  +-----------------+----------------+------------+---------------------+
  | current_size 8B | prev_size 8B   | filter bytes (up to 16MiB - 44B) |
  +-----------------+----------------+------------ ... -----------------+

  Continuation chunks (same filter, if >16MiB):
  +------------------------ ... -------------------------+
  | filter bytes (up to 16MiB)                           |
  +------------------------ ... -------------------------+

  cursor=0 signals end of iteration (empty data).
*/

class SBFDumpIterator {
 public:
  static constexpr uint64_t kMaxChunkSize = 16 * 1024 * 1024;

  // The cursor is input from client, used to seek within a given SBF. 0 is used to start iteration
  // from the beginning.
  SBFDumpIterator(const SBF& sbf, int64_t cursor);

  // Returns (next cursor, data between current and next cursor)
  // Once the filter is fully read returns 0,""
  SBFChunk Next();

 private:
  std::string SerializeHeader() const;

  // Converts a cursor to the specific filter and the offset inside it
  // O(n) in number of filters
  void ResolveCursorToPos();

  std::string BuildFilterHeader(std::string_view filter_data) const;
  std::string BuildFilterContinuation(std::string_view filter_data) const;

  const SBF& sbf_;
  int64_t cursor_;
  uint32_t filter_index_ = 0;
  size_t byte_offset_ = 0;
};

// Creates an SBF from a dump header chunk (the chunk returned with cursor=1).
nonstd::expected<SBF*, SBFLoadResult> LoadSBFHeader(std::string_view header_data,
                                                    PMR_NS::memory_resource* mr);

// Loads a data chunk into an existing SBF. The cursor and data are the values
// returned by SBFDumpIterator for chunks with cursor > 1.
SBFLoadResult LoadSBFChunk(int64_t cursor, std::string_view data, SBF* sbf);

}  // namespace dfly

```

### Core Architecture Module: `src/core/bptree_set.h`
```
// Copyright 2023, Roman Gershman.  All rights reserved.
// See LICENSE for licensing terms.
//

#pragma once

#include <functional>
#include <optional>

#include "core/detail/bptree_internal.h"
#include "core/detail/stateless_allocator.h"

namespace dfly {

template <typename T> struct DefaultCompareTo {
  int operator()(const T& a, const T& b) const {
    std::less<T> cmp;
    return cmp(a, b) ? -1 : (cmp(b, a) ? 1 : 0);
  }
};

template <typename T> struct BPTreePolicy {
  using KeyT = T;

  // The three way comparator that should accept a query ( or key) on the left, and the key
  // on the right.
  using KeyCompareTo = DefaultCompareTo<T>;
};

template <typename T, typename Policy = BPTreePolicy<T>> class BPTree {
  BPTree(const BPTree&) = delete;
  BPTree& operator=(const BPTree&) = delete;

  using BPTreeNode = detail::BPTreeNode<T>;
  using BPTreePath = detail::BPTreePath<T>;

 public:
  using KeyT = typename Policy::KeyT;

  BPTree(PMR_NS::memory_resource* mr = PMR_NS::get_default_resource()) : mr_(mr) {
  }

  ~BPTree() {
    Clear();
  }

  // true if inserted, false if skipped.
  bool Insert(KeyT item);

  bool Contains(KeyT item) const;

  bool Delete(KeyT item);

  std::optional<uint32_t> GetRank(KeyT item, bool reverse = false) const;

  size_t Height() const {
    return height_;
  }

  size_t Size() const {
    return count_;  // number of items in the tree
  }

  bool Empty() const {
    return count_ == 0;
  }

  size_t NodeCount() const {
    // number of nodes in the tree (usually, order of magnitude smaller than Size()).
    return num_nodes_;
  }

  void Clear();

  const BPTreeNode* DEBUG_root() const {
    return root_;
  }

  BPTreePath FromRank(uint32_t rank) const {
    BPTreePath path;
    ToRank(rank, &path);
    return path;
  }

  /// @brief Iterates over all items in the range [rank_start, rank_end] by rank.
  /// @param rank_start
  /// @param rank_end - inclusive.
  /// @param cb - callback to be called for each item in the range.
  ///             Should return false to stop iteration.
  bool Iterate(uint32_t rank_start, uint32_t rank_end, std::function<bool(KeyT)> cb) const;

  /// @brief Iterates over all items in the range [rank_start, rank_end] by rank in reverse order.
  /// @param rank_start
  /// @param rank_end
  /// @param cb - callback to be called for each item in the range.
  ///             Should return false to stop iteration.
  bool IterateReverse(uint32_t rank_start, uint32_t rank_end, std::function<bool(KeyT)> cb) const;

  /// @brief Returns the path to the first item in the tree for which comp(q, key) >= 0.
  /// @param item
  /// @return the path if such item exists, empty path otherwise.
  template <typename Q> BPTreePath GEQ(Q&& query) const;

  /// @brief Returns the path to the largest item in the tree such that comp(q, key) <= 0.
  /// @param key
  /// @return the path if such item exists, empty path otherwise.
  template <typename Q> BPTreePath LEQ(Q&& query) const;

  /// @brief Deletes the element pointed by path.
  /// @param path
  void Delete(BPTreePath path);

  /// @brief Forces an update to the key. Assumes key has the same value.
  /// Replaces old with new_obj.
  void ForceUpdate(KeyT old, KeyT new_obj);

 private:
  BPTreeNode* CreateNode(bool leaf);

  void DestroyNode(BPTreeNode* node);

  void InsertToFullLeaf(KeyT item, const BPTreePath& path);

  // Returns true if insertion was handled by rebalancing.
  bool RebalanceLeafAndInsert(const BPTreePath& path, unsigned parent_depth, KeyT item,
                              unsigned insert_pos);

  void IncreaseSubtreeCounts(const BPTreePath& path, unsigned depth, int32_t delta);

  // Charts the path towards key. Returns true if key is found.
  // In that case comp(q, path->Last().first->Key(path->Last().second)) == 0.
  // Fills the tree path not including the key itself. In case key was not found,
  // returns the path to the item that is greater than the key.
  template <typename Q> bool Locate(Q&& q, BPTreePath* path) const;

  // Sets the tree path to item at specified rank. Rank is 0-based and must be less than Size().
  // returns the index of the key in the last node of the path.
  void ToRank(uint32_t rank, BPTreePath* path) const;

  BPTreeNode* root_ = nullptr;  // root node or NULL if empty tree
  uint32_t count_ = 0;          // number of items in tree
  uint32_t height_ = 0;         // height of tree from root to leaf
  uint32_t num_nodes_ = 0;      // number of nodes in tree
  PMR_NS::memory_resource* mr_;
};

template <typename T, typename Policy> bool BPTree<T, Policy>::Contains(KeyT item) const {
  BPTreePath path;
  bool found = Locate(item, &path);
  return found;
}

template <typename T, typename Policy> void BPTree<T, Policy>::Clear() {
  if (!root_)
    return;

  BPTreePath path;
  BPTreeNode* node = root_;

  auto deep_left = [&](unsigned pos) {
    do {
      path.Push(node, pos);
      node = node->Child(pos);
      pos = 0;
    } while (!node->IsLeaf());
  };

  if (!root_->IsLeaf())
    deep_left(0);

  while (true) {
    DestroyNode(node);

    if (path.Depth() == 0) {
      break;
    }
    node = path.Last().first;
    unsigned pos = path.Last().second;
    path.Pop();
    if (pos < node->NumItems()) {
      deep_left(pos + 1);
    }
  }
  root_ = nullptr;
  height_ = count_ = 0;
}

template <typename T, typename Policy> bool BPTree<T, Policy>::Insert(KeyT item) {
  if (!root_) {
    root_ = CreateNode(true);
    root_->InitSingle(item);
    count_ = height_ = 1;

    return true;
  }

  BPTreePath path;
  bool found = Locate(item, &path);

  if (found) {
    return false;
  }

  assert(path.Depth() > 0u);

  BPTreeNode* leaf = path.Last().first;
  assert(leaf->IsLeaf());

  if (leaf->NumItems() == detail::BPNodeLayout<T>::kMaxLeafKeys) {
    InsertToFullLeaf(item, path);
  } else {
    unsigned pos = path.Last().second;
    leaf->LeafInsert(pos, item);
    if (path.Depth() > 1)
      IncreaseSubtreeCounts(path, path.Depth() - 2, 1);
  }
  count_++;
  return true;
}

template <typename T, typename Policy> bool BPTree<T, Policy>::Delete(KeyT item) {
  if (!root_)
    return false;

  BPTreePath path;
  bool found = Locate(item, &path);
  if (!found)
    return false;

  Delete(path);
  return true;
}

template <typename T, typename Policy>
std::optional<uint32_t> BPTree<T, Policy>::GetRank(KeyT item, bool reverse) const {
  if (!root_)
    return std::nullopt;

  BPTreePath path;
  bool found = Locate(item, &path);
  if (!found)
    return std::nullopt;

  if (reverse) {
    return count_ - path.Rank() - 1;
  }

  return path.Rank();
}

template <typename T, typename Policy>
template <typename Q>
bool BPTree<T, Policy>::Locate(Q&& q, BPTreePath* path) const {
  assert(root_);
  BPTreeNode* node = root_;
  typename Policy::KeyCompareTo cmp;
  auto cmp_cb = [&](const KeyT& key) { return cmp(q, key); };

  while (true) {
    typename BPTreeNode::SearchResult res = node->BSearch(cmp_cb);
    path->Push(node, res.index);
    if (res.found) {
      return true;
    }
    assert(res.index <= node->NumItems());

    if (node->IsLeaf()) {
      break;
    }
    node = node->Child(res.index);
  }
  return false;
}

template <typename T, typename Policy>
void BPTree<T, Policy>::InsertToFullLeaf(KeyT item, const BPTreePath& path) {
  using Layout = detail::BPNodeLayout<T>;
  using Comp [[maybe_unused]] = typename Policy::KeyCompareTo;

  assert(path.Depth() > 0u);

  BPTreeNode* node = path.Last().first;
  assert(node->IsLeaf() && node->AvailableSlotCount() == 0);

  unsigned insert_pos = path.Last().second;
  unsigned level = path.Depth() - 1;
  if (level > 0 && RebalanceLeafAndInsert(path, level - 1, item, insert_pos)) {
    // Update the tree count of the ascendants.
    IncreaseSubtreeCounts(path, level - 1, 1);
    return;
  }

  KeyT median;
  BPTreeNode* right = CreateNode(true);
  node->Split(right, &median);

  assert(node->NumItems() < Layout::kMaxLeafKeys);

  if (insert_pos <= node->NumItems()) {
    assert(Comp()(item, median) < 0);
    node->LeafInsert(insert_pos, item);
  } else {
    assert(Comp()(item, median) > 0);
    right->LeafInsert(insert_pos - node->NumItems() - 1, item);
  }

  // we must add the newly created `right` to the parent and update its tree count.
  while (level > 0) {
    --level;
    // level up, now node is parent.
    node = path.Node(level);
    unsigned pos = path.Position(level);  // position of the child node in parent.

    assert(!node->IsLeaf() && pos <= node->NumItems());
    assert(right);

    // Terminal case: Node is not full so we can just add `right` to it.
    if (node->NumItems() < Layout::kMaxInnerKeys) {
      // We do not update the subtree count of the node here because the surpus of another item
      // resulted with the additional key in this node.
      node->InnerInsert(pos, median, right);
      node->IncreaseTreeCount(1);
      right = nullptr;
      break;
    }

    // We need to insert right into a node as position pos. Node is full so we must handle it
    // either via rebalancing "node" or via its splitting. Rebalancing is a better case, we try
    // it first.
    if (level > 0) {
      // see if we can rebalance node (right's parent) via node's parent.
      BPTreeNode* parent = path.Node(level - 1);
      unsigned parent_pos = path.Position(level - 1);
      assert(parent->Child(parent_pos) == node);

      auto [new_node, inner_pos] = parent->RebalanceChild(parent_pos, pos);
      if (new_node) {
        // we rebalanced inner_full so we can insert (median, right) and stop propagating.
        new_node->InnerInsert(inner_pos, median, right);

        if (new_node != node) {
          // Fix subtree counts if right was migrated to the sibling.
          node->IncreaseTreeCount(-right->TreeCount());
          new_node->IncreaseTreeCount(right->TreeCount() + 1);
        } else {
          node->IncreaseTreeCount(1);
        }
        right = nullptr;
        break;
      }
    }

    // node is 
```

### Core Architecture Module: `src/core/cms.h`
```
// Copyright 2026, DragonflyDB authors.  All rights reserved.
// See LICENSE for licensing terms.
//

#pragma once

#include <cstdint>
#include <string_view>

#include "base/pmr/memory_resource.h"

namespace dfly {

/// Count-Min Sketch implementation compatible with Redis CMS commands.
class CMS {
 public:
  // Create a CMS with given width and depth dimensions.
  // width: number of counters per row
  // depth: number of rows (hash functions)
  CMS(uint32_t width, uint32_t depth, PMR_NS::memory_resource* mr);

  CMS(const CMS&) = delete;
  CMS& operator=(const CMS&) = delete;

  CMS(CMS&& other) noexcept;
  CMS& operator=(CMS&& other) noexcept;

  ~CMS();

  // Tag type to disambiguate CMS construction by error rate and probability.
  struct ErrorRateTag {};

  // Create a CMS from error rate and probability parameters.
  // error: relative error (e.g. 0.01 for 1%), must be in (0, 1).
  // probability: probability of exceeding the error, must be in (0, 1).
  // width = ceil(e / error), depth = ceil(ln(1 / probability)).
  CMS(ErrorRateTag, double error, double probability, PMR_NS::memory_resource* mr);

  // Increment the count for an item by the given value.
  // Returns the new estimated count for the item.
  int64_t IncrBy(std::string_view item, int64_t increment);

  // Query the estimated count for an item.
  int64_t Query(std::string_view item) const;

  // Merge another CMS into this one with the given weight.
  // The other CMS must have the same dimensions.
  // Returns false if dimensions don't match.
  bool MergeFrom(const CMS& other, int64_t weight = 1);

  // Reset all counters and total count to zero.
  void Reset();

  // Load serialized counter state. data must have exactly NumCounters() elements.
  void Load(int64_t total_incr_count, const int64_t* data);

  // Accessors for CMS properties
  uint32_t width() const {
    return width_;
  }

  uint32_t depth() const {
    return depth_;
  }

  // Total count of all IncrBy operations (used by CMS.INFO).
  int64_t total_count() const {
    return count_;
  }

  // Memory usage in bytes
  size_t MallocUsed() const {
    return NumCounters() * sizeof(int64_t);
  }

  size_t NumCounters() const {
    return static_cast<size_t>(width_) * depth_;
  }

  const int64_t* Data() const {
    return counters_;
  }

 private:
  uint32_t width_;
  uint32_t depth_;
  PMR_NS::memory_resource* mr_ = nullptr;
  int64_t count_ = 0;  // Total count of all IncrBy operations
  int64_t* counters_ = nullptr;
};

}  // namespace dfly

```

### Core Architecture Module: `src/core/collection_entry.h`
```
// Copyright 2026, DragonflyDB authors.  All rights reserved.
// See LICENSE for licensing terms.
//

#pragma once

#include <absl/strings/str_cat.h>

#include <cstddef>
#include <string>
#include <string_view>

namespace dfly {

// Stores either:
// - A single long long value (longval) when value = nullptr
// - A single char* (value) when value != nullptr
struct CollectionEntry {
  CollectionEntry(const char* value, size_t length) : value_{value}, length_{length} {
  }
  explicit CollectionEntry(long long longval) : value_{nullptr}, longval_{longval} {
  }

  CollectionEntry(const CollectionEntry&) = default;
  CollectionEntry& operator=(const CollectionEntry&) = default;

  std::string ToString() const {
    if (value_)
      return {value_, length_};
    else
      return absl::StrCat(longval_);
  }

  bool IsString() const {
    return value_ != nullptr;
  }

  bool is_int() const {
    return value_ == nullptr;
  }

  const char* data() const {
    return value_;
  }

  size_t size() const {
    return length_;
  }

  long long as_long() const {
    return longval_;
  }

  // Assumes value is not null.
  std::string_view view() const {
    return {value_, length_};
  }

  // compatibility method
  std::string to_string() const {
    return ToString();
  }

  // compatibility method
  long long ival() const {
    return longval_;
  }

  bool operator==(std::string_view sv) const;
  friend bool operator==(std::string_view sv, const CollectionEntry& entry) {
    return entry == sv;
  }

 private:
  const char* value_;
  union {
    size_t length_;
    long long longval_;
  };
};

inline bool CollectionEntry::operator==(std::string_view sv) const {
  if (value_ == nullptr) {
    char buf[absl::numbers_internal::kFastToBufferSize];
    char* end = absl::numbers_internal::FastIntToBuffer(longval_, buf);
    return sv == std::string_view(buf, end - buf);
  }
  return view() == sv;
}

}  // namespace dfly

```

### Core Architecture Module: `src/core/compact_object.h`
```
// Copyright 2024, DragonflyDB authors.  All rights reserved.
// See LICENSE for licensing terms.
//

#pragma once

#include <absl/base/internal/endian.h>
#include <absl/types/span.h>

#include <memory>
#include <optional>
#include <type_traits>
#include <utility>

#include "base/pmr/memory_resource.h"
#include "common/borrowed_string.h"
#include "common/string_or_view.h"
#include "core/json/json_object.h"
#include "core/mi_memory_resource.h"
#include "core/small_string.h"

typedef struct stream stream;

namespace dfly {

namespace tiering {
struct TieredCoolRecord;
}

enum class TieringHint : uint8_t { kDefault, kCold, kCool };

constexpr unsigned kEncodingIntSet = 0;
constexpr unsigned kEncodingStrMap2 = 2;  // for set/map encodings of strings using DenseSet
constexpr unsigned kEncodingQL2 = 1;
constexpr unsigned kEncodingListPack = 3;

class SBF;
class TOPK;
class CMS;
class CuckooFilter;
struct CuckooFilterOptions;
class PageUsage;

using cmn::StringOrView;
namespace detail {

// Storage for the five Redis collection types (LIST/SET/HASH/ZSET/STREAM).
// The CompactObj tag identifies the type; this struct holds the inner pointer,
// a per-collection size/byte-count, and an encoding byte. All type-aware
// dispatch (Free/Size/MallocUsed/DefragIfNeeded) is performed by CompactObj.
class RobjWrapper {
 public:
  using MemoryResource = PMR_NS::memory_resource;

  RobjWrapper() : sz_(0), encoding_(0), reserved_(0) {
  }

  // Used when sz_ is used to denote memory usage (e.g. OBJ_STREAM).
  void SetSize(uint64_t size) {
    sz_ = size;
  }
  size_t Size() const {
    return sz_;
  }

  void Init(unsigned encoding, void* inner) {
    encoding_ = encoding;
    inner_obj_ = inner;
    sz_ = 0;
  }

  unsigned encoding() const {
    return encoding_;
  }
  void* inner_obj() const {
    return inner_obj_;
  }

  void set_inner_obj(void* ptr) {
    inner_obj_ = ptr;
  }

 private:
  void* inner_obj_ = nullptr;

  // Semantics depend on the collection tag; only OBJ_STREAM currently uses it
  // (tracking bytes used, for memory accounting).
  uint64_t sz_ : 56;

  uint64_t encoding_ : 4;
  uint64_t reserved_ : 4;
} __attribute__((packed));

static_assert(sizeof(RobjWrapper) == 16);

// Raw, large (non-inline) string storage. Used when a string value does not
// fit in CompactObj's inline buffer and is not better represented as INT/SMALL/EXTERNAL.
struct LargeString {
  using MemoryResource = PMR_NS::memory_resource;

  void* ptr;
  uint64_t sz : 56;

  // Hint: outstanding readers may be borrowing `ptr`. Mutations consult
  // TL::pin_map and hand the buffer to its PendingRead instead of freeing.
  uint64_t read_pending : 1;
  uint64_t reserved : 7;

  size_t Size() const {
    return sz;
  }

  size_t MallocUsed() const;

  std::string_view AsView() const {
    return std::string_view{reinterpret_cast<char*>(ptr), sz};
  }

  uint64_t HashCode() const;

  bool Equal(std::string_view sv) const {
    return AsView() == sv;
  }

  // Replace contents with s, growing the underlying allocation if needed.
  // Precondition: !s.empty(). Use Free() for clearing a value.
  void SetString(std::string_view s, MemoryResource* mr);

  // Allocate room for `size` bytes; ptr must be null.
  void ReserveString(size_t size, MemoryResource* mr);

  // Append s. Precondition: existing capacity >= sz + s.size().
  void AppendString(std::string_view s, MemoryResource* mr);

  // Free underlying allocation; resets to {nullptr, 0}.
  void Free(MemoryResource* mr);

  // Re-allocate the backing buffer if its memory page is under-utilized.
  bool DefragIfNeeded(PageUsage* page_usage);

 private:
  void ReallocateString(MemoryResource* mr);
} __attribute__((packed));

static_assert(sizeof(LargeString) == 16);

}  // namespace detail

using CompactObjType = unsigned;

constexpr CompactObjType kInvalidCompactObjType = std::numeric_limits<CompactObjType>::max();

class CompactObj {
  static constexpr unsigned kInlineLen = 16;

 public:
 private:
  void operator=(const CompactObj&) = delete;
  CompactObj(const CompactObj&) = delete;

 protected:
  // 0-16 is reserved for inline lengths of string type.
  enum TagEnum : uint8_t {
    INT_TAG = 17,
    SMALL_TAG = 18,
    CUCKOO_FILTER_TAG = 19,
    EXTERNAL_TAG = 20,
    JSON_TAG = 21,
    SBF_TAG = 22,
    CMS_TAG = 23,
    SDS_TTL_TAG = 24,
    TOPK_TAG = 25,
    LARGE_STR_TAG = 26,  // detail::LargeString — raw, large non-inline string
    LIST_TAG = 27,
    SET_TAG = 28,
    HASH_TAG = 29,
    ZSET_TAG = 30,
    STREAM_TAG = 31,
  };

  // String encoding types.
  // With ascii compression it compresses 8 bytes to 7 but also 7 to 7.
  // Therefore, in order to know the original length we introduce 2 states that
  // correct the length upon decoding. ASCII1_ENC rounds down the decoded length,
  // while ASCII2_ENC rounds it up. See DecodedLen implementation for more info.
  enum EncodingEnum : uint8_t {
    NONE_ENC = 0,
    ASCII1_ENC = 1,
    ASCII2_ENC = 2,
  };

 public:
  // Utility class for working with string encodings.
  struct StrEncoding {
    StrEncoding(uint8_t enc, bool is_key) : enc_(static_cast<EncodingEnum>(enc)), is_key_(is_key) {
    }

    size_t DecodedSize(std::string_view blob) const;         // Size of decoded blob
    size_t Decode(std::string_view blob, char* dest) const;  // Decode into dest, return size
    StringOrView Decode(std::string_view blob) const;

    // Decode a byte at offset into dest. Return true if decoded successfully,
    // false if idx is out of bounds.
    bool DecodeByte(std::string_view blob, size_t idx, uint8_t* dest) const;

   private:
    friend class CompactObj;

    size_t DecodedSize(size_t compr_size) const;

    EncodingEnum enc_;
    bool is_key_;
  };

  using MemoryResource = detail::RobjWrapper::MemoryResource;

  // Different representations of external values
  enum class ExternalRep : uint8_t {
    STRING,          // OBJ_STRING, Basic representation with various string encodings
    SERIALIZED_MAP,  // OBJ_HASH, Serialized map
    LIST_NODE        // OBJ_LIST, QList::Node
  };

  explicit CompactObj(bool is_key)
      : is_key_{is_key}, taglen_{0}, encoding_{0} {  // default - empty string
  }

  CompactObj(std::string_view str, bool is_key) : CompactObj(is_key) {
    SetString(str);
  }

  CompactObj(CompactObj&& cs) noexcept : CompactObj(cs.is_key_) {
    operator=(std::move(cs));
  };

  ~CompactObj();

  CompactObj& operator=(CompactObj&& o) noexcept;

  // Returns object size depending on the semantics.
  // For strings - returns the length of the string.
  // For containers - returns number of elements in the container.
  size_t Size() const;

  std::string_view GetSlice(std::string* scratch) const;

  // Read-only fast path. Returns a cmn::BorrowedString iff this CompactObj
  // holds a string value that can be borrowed, otherwise std::nullopt
  // (caller uses GetSlice/GetString/ToString). The borrowed bytes are valid
  // until the pin is released.
  //
  // For NONE_ENC: `encoded` is the user-visible bytes; the reply can stream
  // them directly. For ASCII1/ASCII2_ENC: `encoded` is the packed source
  // (`encoded.size() < decoded_size`) and the reply must decode in chunks.
  //
  // Side effects on success: stamps the LargeString's read_pending bit and
  // registers an internal pin in the thread-local pin map. The returned
  // BorrowedString carries the pin and its release fn; destruction (or
  // explicit Unpin()) releases it.
  std::optional<cmn::BorrowedString> TryBorrow() const;

  // Test helpers for inspecting the pin's refcount / orphaned state through
  // an active BorrowedString. Implemented in compact_object.cc where the
  // internal pin type is visible.
  static uint32_t TEST_PinRefcnt(const cmn::BorrowedString& bs) noexcept;
  static bool TEST_PinOrphaned(const cmn::BorrowedString& bs) noexcept;

  std::string ToString() const {
    std::string res;
    GetString(&res);
    return res;
  }

  uint64_t HashCode() const;
  static uint64_t HashCode(std::string_view str);

  bool HasFlag() const {
    return mask_bits_.mc_flag;
  }

  void SetFlag(bool e) {
    mask_bits_.mc_flag = e;
  }

  bool WasTouched() const {
    return mask_bits_.touched;
  }

  void SetTouched(bool e) {
    mask_bits_.touched = e;
  }

  bool DefragIfNeeded(PageUsage* page_usage);

  void SetOmitDefrag(bool v) {
    mask_bits_.omit_defrag = v;
  }

  bool OmitDefrag() const {
    return mask_bits_.omit_defrag;
  }

  bool HasStashPending() const {
    return mask_bits_.io_pending;
  }

  void SetStashPending(bool b) {
    mask_bits_.io_pending = b;
  }

  bool IsSticky() const {
    return mask_bits_.sticky;
  }

  void SetSticky(bool e) {
    mask_bits_.sticky = e;
  }

  unsigned Encoding() const;
  CompactObjType ObjType() const;

  void* RObjPtr() const {
    return u_.r_obj.inner_obj();
  }

  void SetRObjPtr(void* ptr) {
    u_.r_obj.set_inner_obj(ptr);
  }

  // takes ownership over obj_inner.
  // type should not be OBJ_STRING.
  void InitRobj(CompactObjType type, unsigned encoding, void* obj_inner);

  // Sets the abstract time used by per-member lazy expiry on StringSet/StringMap.
  // The value should typically be obtained via MemberTimeSeconds(now_ms).
  // Safe to call unconditionally — no-op if the underlying encoding is not kEncodingStrMap2.
  void SetMemberTime(uint32_t seconds) const;

  // Returns the abstract time previously set via SetMemberTime, or 0 if encoding
  // is not kEncodingStrMap2.
  uint32_t MemberTime() const;

  // Returns true if any member of the underlying StringSet/StringMap has expiration.
  // Returns false if encoding is not kEncodingStrMap2.
  bool HasMemberExpiration() const;

  // For STR object.
  void SetInt(int64_t val);
  std::optional<int64_t> TryGetInt() const;

  void GetString(std::string* res) const;

  // `str` must not point into the storage of this object.
  void SetString(std::string_view str);
  void ReserveString(size_t size);
  void AppendString(std::string_view str);

 
```

### Core Architecture Module: `src/core/cuckoo.h`
```
// Copyright 2026, DragonflyDB authors.  All rights reserved.
// See LICENSE for licensing terms.
//

#pragma once

#include <cstdint>
#include <memory_resource>
#include <string>
#include <string_view>
#include <utility>
#include <vector>

namespace dfly {

struct CuckooFilterOptions {
  static constexpr uint8_t kDefaultSlotsPerBucket = 2;
  static constexpr uint16_t kDefaultMaxIterations = 20;
  static constexpr uint16_t kDefaultExpansion = 1;

  uint64_t capacity = 0;
  uint8_t slots_per_bucket = kDefaultSlotsPerBucket;
  uint16_t max_iterations = kDefaultMaxIterations;
  uint16_t expansion = kDefaultExpansion;
};

class CuckooFilter {
 public:
  using Options = CuckooFilterOptions;

  CuckooFilter(const Options& options, std::pmr::memory_resource* mr);

  // Inserts a pre-computed hash. Returns false only if the filter is full
  // and expansion is disabled (expansion_ == 0) or memory allocation fails.
  // Allows duplicate insertions — use InsertUnique to prevent them.
  bool Insert(uint64_t hash);

  // Inserts only if hash is not already present. Returns false if the item
  // already exists or the filter is full.
  bool InsertUnique(uint64_t hash);

  // Returns true if hash is present in the filter. May return false positives
  // but never false negatives.
  // TODO(kostas): SIMD for the inner bucket scan. Establish a baseline bench and then add SIMD.
  bool Exists(uint64_t hash) const;

  // Returns the number of fingerprint matches for hash across both candidate buckets and
  // all sub-filters. Each successful Insert of the same item occupies its own slot (Insert
  // never deduplicates), so this reflects how many times the item was added minus how many
  // times it was deleted. Like Exists, can overcount on fingerprint collisions.
  size_t Count(uint64_t hash) const;

  // Removes one occurrence of hash from the filter. Returns true if found and removed.
  // This is the key advantage over Bloom filters, which do not support deletion.
  bool Delete(uint64_t hash);

  static uint64_t Hash(std::string_view item);

  size_t NumItems() const {
    return num_items_;
  }

  // For tests. Returns the number of times an insertion found both candidate buckets full
  // and had to evict an existing fingerprint to its alternate bucket before the new
  // fingerprint could be placed.
  size_t NumKOInserts() const {
    return num_ko_inserts_;
  }

  // Returns approximate heap bytes used by this filter's SubFilter data.
  size_t MallocUsed() const;

  // Base bucket count from construction; never changes as the filter grows (each new
  // sub-filter scales its own bucket count by expansion_ instead).
  uint64_t NumBuckets() const {
    return num_buckets_;
  }

  size_t NumFilters() const {
    return filters_.size();
  }

  uint64_t NumDeletes() const {
    return num_deletes_;
  }

  uint8_t SlotsPerBucket() const {
    return slots_per_bucket_;
  }

  uint16_t MaxIterations() const {
    return max_iterations_;
  }

  // Already rounded up to the next power of two (or 0 if expansion is disabled).
  uint16_t Expansion() const {
    return expansion_;
  }

  // Returns the raw bytes of the idx'th sub-filter. For RDB serialization.
  std::string_view FilterBytes(size_t idx) const {
    const SubFilter& sf = filters_[idx];
    return {reinterpret_cast<const char*>(sf.data()), sf.size()};
  }

  struct SerializedDataView {
    uint8_t slots_per_bucket;
    uint16_t max_iterations;
    uint16_t expansion;
    uint64_t num_buckets;
    uint64_t num_items;
    uint64_t num_deletes;
    const std::vector<std::string>& filters;
  };

  // Restores complete internal state from previously-serialized data (RDB load).
  void Deserialize(const SerializedDataView& data);

  // Appends a single sub-filter from its raw bytes. For chunked RDB load (append mode).
  void AppendFilter(std::string_view blob);

  // Reclaims space by moving items from newer sub-filters back into older ones, freeing the
  // newest sub-filter once it's been fully emptied. Only ever frees filters_.back(), one at
  // a time, working from the newest sub-filter down to (but not including) filters_[0].
  // If `cont` is false then the algorithm stops at the first sub-filter that can't be fully
  // emptied; If `cont` is true (CF.COMPACT), keeps trying older sub-filters regardless.
  void Compact(bool cont);

 private:
  using SubFilter = std::pmr::vector<uint8_t>;

  struct LookupParams {
    uint8_t fp;
    uint64_t h1;  // raw (unmodded) first candidate index
    uint64_t h2;  // raw (unmodded) alternate index
  };

  LookupParams LookupParamsFromHash(uint64_t hash) const;

  // Returns {h1 % num_buckets, h2 % num_buckets} for the given SubFilter.
  std::pair<uint64_t, uint64_t> BucketIndices(const SubFilter& sf, const LookupParams& p) const;

  uint64_t NumBuckets(const SubFilter& sf) const;

  // Appends a new SubFilter sized num_buckets_ * expansion_^filters_.size().
  // This is a Redis engineering choice to avoid rehashing on growth; the original
  // Fan et al. paper describes a single fixed-size filter only.
  bool AddNewSubFilter();

  // When both candidate buckets are full, evicts a fingerprint from h1, places ours
  // there, then tries to reinsert the evicted fingerprint into its own alternate bucket.
  // Repeats up to max_iterations_ times. On failure, rolls back all swaps.
  bool KOInsert(const LookupParams& p, SubFilter& sf);

  // Attempts to relocate every occupied slot in filters_[filter_idx] into some earlier
  // sub-filter. Returns true if every slot was relocated or already empty (i.e. this
  // sub-filter is now empty and safe to free if it's the last one).
  bool CompactSingleFilter(size_t filter_idx);

  // Tries to move the fingerprint located by the parameters into the
  // first earlier sub-filter (lowest index first) with room for it.
  // Returns true if the slot was already empty or the fingerprint was relocated
  // Returns false if no earlier sub-filter had room
  bool RelocateSlot(size_t filter_idx, uint64_t bucket_idx, uint8_t slot_idx);

  uint8_t slots_per_bucket_;
  uint16_t max_iterations_;
  uint16_t expansion_;

  uint64_t num_buckets_ = 0;
  uint64_t num_items_ = 0;
  uint64_t num_deletes_ = 0;
  uint64_t num_ko_inserts_ = 0;

  std::pmr::memory_resource* mr_;
  std::pmr::vector<SubFilter> filters_;
};

}  // namespace dfly

```

### Core Architecture Module: `src/core/dash.h`
```
// Copyright 2022, DragonflyDB authors.  All rights reserved.
// See LICENSE for licensing terms.
//
#pragma once

#include <array>
#include <optional>
#include <ranges>
#include <utility>
#include <vector>

#include "absl/random/random.h"
#include "base/pmr/memory_resource.h"
#include "core/dash_internal.h"

namespace dfly {

// DASH: Dynamic And Scalable Hashing.

template <typename _Key, typename _Value, typename Policy>
class DashTable : public detail::DashTableBase {
  DashTable(const DashTable&) = delete;
  DashTable& operator=(const DashTable&) = delete;

  using Base = detail::DashTableBase;
  using SegmentType = detail::Segment<_Key, _Value, Policy>;
  using SegmentIterator = typename SegmentType::Iterator;

 public:
  using Key_t = _Key;
  using Value_t = _Value;
  using Segment_t = SegmentType;

  //! Total number of buckets in a segment (including stash).
  static constexpr double kTaxAmount = SegmentType::kTaxSize;
  static constexpr size_t kSegBytes = sizeof(SegmentType);

  // How many bytes the non-stash part is taking.
  static constexpr size_t kSegRegularBytes =
      kSegBytes - (SegmentType::kStashBucketNum * SegmentType::kBucketSz);

  static constexpr size_t kSegCapacity = SegmentType::capacity();
  static constexpr size_t kSlotNum = SegmentType::kSlotNum;
  static constexpr size_t kBucketNum = SegmentType::kBucketNum;

  // if IsSingleBucket is true - iterates only over a single bucket.
  template <bool IsConst, bool IsSingleBucket = false> class Iterator;
  struct BucketSet;

  using const_iterator = Iterator<true>;
  using iterator = Iterator<false>;

  using const_bucket_iterator = Iterator<true, true>;
  using bucket_iterator = Iterator<false, true>;
  using Cursor = detail::DashCursor;

  struct SegmentVisitResult {
    using SegmentRef = std::pair<uint32_t, SegmentType*>;
    Cursor next;
    // pointer must be consumed without yielding, or it can be invalidated.
    std::optional<SegmentRef> id_and_pointer{std::nullopt};
  };

  struct HotBuckets {
    static constexpr size_t kRegularBuckets = 4;
    static constexpr size_t kNumBuckets = kRegularBuckets + SegmentType::kStashBucketNum;

    struct ByType {
      bucket_iterator regular_buckets[kRegularBuckets];
      bucket_iterator stash_buckets[SegmentType::kStashBucketNum];
    } probes;

    // id must be in the range [0, kNumBuckets).
    bucket_iterator at(unsigned id) const {
      if (id < kRegularBuckets) {
        return probes.regular_buckets[id];
      }
      return probes.stash_buckets[id - kRegularBuckets];
    }

    unsigned num_buckets;
    // key_hash of a key that we try to insert.
    // I use it as pseudo-random number in my gc/eviction heuristics.
    uint64_t key_hash;
  };

  struct DefaultEvictionPolicy {
    static constexpr bool can_gc = false;
    static constexpr bool can_evict = false;

    bool CanGrow(const DashTable&) {
      return true;
    }

    void OnMove(Cursor source, Cursor dest) {
    }

    void RecordSplit(SegmentType* segment) {
    }
    /*
       /// Required interface in case can_gc is true
       // Returns number of garbage collected items deleted. 0 - means nothing has been
       // deleted.
       unsigned GarbageCollect(const EvictionBuckets& eb, DashTable* me) const {
         return 0;
       }

       // Required interface in case can_gc is true
       // returns number of items evicted from the table.
       // 0 means - nothing has been evicted.
       unsigned Evict(const EvictionBuckets& eb, DashTable* me) {
         return 0;
       }
   */
  };

  DashTable(size_t capacity_log = 1, const Policy& policy = Policy{},
            PMR_NS::memory_resource* mr = PMR_NS::get_default_resource());
  ~DashTable();

  // Makes ~DashTable() a no-op; use when the arena backing it is about to be bulk-freed.
  void SetArenaDestruct() {
    arena_destruct_ = true;
  }

  void Reserve(size_t size);

  // false for duplicate, true if inserted.
  template <typename U, typename V> std::pair<iterator, bool> Insert(U&& key, V&& value) {
    DefaultEvictionPolicy policy;
    return InsertInternal(std::forward<U>(key), std::forward<V>(value), policy,
                          InsertMode::kInsertIfNotFound);
  }

  template <typename U, typename V, typename EvictionPolicy>
  std::pair<iterator, bool> Insert(U&& key, V&& value, EvictionPolicy& ev) {
    return InsertInternal(std::forward<U>(key), std::forward<V>(value), ev,
                          InsertMode::kInsertIfNotFound);
  }

  template <typename U, typename V> iterator InsertNew(U&& key, V&& value) {
    DefaultEvictionPolicy policy;
    return InsertNew(std::forward<U>(key), std::forward<V>(value), policy);
  }

  template <typename U, typename V, typename EvictionPolicy>
  iterator InsertNew(U&& key, V&& value, EvictionPolicy& ev) {
    return InsertInternal(std::forward<U>(key), std::forward<V>(value), ev,
                          InsertMode::kForceInsert)
        .first;
  }

  template <typename U> const_iterator Find(U&& key) const;
  template <typename U> iterator Find(U&& key);

  // Same as Find(key), for a caller that already has key_hash == DoHash(key).
  template <typename U> iterator Find(U&& key, uint64_t key_hash) {
    assert(key_hash == DoHash(key));
    return FindFirst(key_hash, EqPred(key));
  }

  // Prefetches the memory where the key would resize into the cache.
  template <typename U> void Prefetch(U&& key) const;

  // Find first entry with given key hash that evaulates to true on pred.
  // Pred accepts either (const key&) or (const key&, const value&)
  template <typename Pred> iterator FindFirst(uint64_t key_hash, Pred&& pred);

  // it must be valid.
  void Erase(iterator it);

  size_t Erase(const Key_t& k);

  iterator begin() {
    iterator it{this, 0, 0, 0};
    it.Seek2Occupied();
    return it;
  }

  const_iterator cbegin() const {
    const_iterator it{this, 0, 0, 0};
    it.Seek2Occupied();
    return it;
  }

  iterator end() const {
    return iterator{};
  }
  const_iterator cend() const {
    return const_iterator{};
  }

  using Base::depth;
  using Base::Empty;
  using Base::size;
  using Base::unique_segments;

  // Direct access to the segment for debugging purposes.
  Segment_t* GetSegment(unsigned segment_id) {
    return segment_[segment_id];
  }

  // - If there is no buddy for segment_id return segment_id.
  //   Otherwise, return buddy_id.
  // - A buddy is a sibling segment that was created from the
  //   same parent during split and can be merged back together.
  //   It's the adjacent subtree of the same depth.
  unsigned FindBuddyId(unsigned segment_id) {
    auto* seg = GetSegment(segment_id);
    uint8_t depth = seg->local_depth();

    if (depth <= 1) {
      return segment_id;
    }

    const size_t bit_pos = global_depth_ - depth;
    const size_t buddy_idx = segment_id ^ (1u << bit_pos);
    assert(buddy_idx < segment_.size());

    auto* buddy = GetSegment(buddy_idx);
    // There is no adjacent subtree of the same depth
    if (buddy->local_depth() != depth) {
      return segment_id;
    }

    return buddy_idx;
  }

  // Result of Merge(): `merged` is true iff the two segments were merged. When `merged` is
  // false, `declined_depth_guard` tells apart the two ways it can fail: true means Merge
  // refused to run because it would violate the initial_depth invariant (no items were
  // touched); false means a real rollback happened (items were moved into `keep` then moved
  // back after a failed insertion).
  struct MergeResult {
    bool merged = false;
    bool declined_depth_guard = false;
  };

  // - Moves all items from `buddy_id` to `keep_id` (merges the two segments).
  //   After merge completes, `buddy_id` segment is deleted.
  // - If an insertion fails we rollback and abort the merge.
  // - Merge can run only if there are no active snapshots.
  // - Prefer calling this function only when the combined size of both segments
  //   than x * segment_capacity. With x: 0 < x < 0.25 as statistically this won't
  //   trigger rollbacks.
  MergeResult Merge(unsigned keep_id, unsigned buddy_id) {
    auto* keep = GetSegment(keep_id);
    auto* buddy = GetSegment(buddy_id);

    assert((keep->local_depth() == buddy->local_depth()));
    // assert((keep->SlowSize() + buddy->SlowSize() < (0.25 * buddy->capacity())));
    assert(keep->local_depth() != 1);
    assert(keep != buddy);
    assert(keep_id < buddy_id);  // Callers must iterate low to high to ensure correct orientation

    // Don't merge below initial_depth to maintain Clear() invariant
    // After merge, keep will have depth-1, which determines unique_segments
    uint8_t depth_after_merge = keep->local_depth() - 1;
    if (depth_after_merge < initial_depth_) {
      return {.merged = false, .declined_depth_guard = true};
    }

    bool should_rollback = false;

    // Decrease depth (merge back to parent)
    keep->set_local_depth(keep->local_depth() - 1);

    // Move all items from buddy to keep
    buddy->TraverseAll([&](const auto& it) {
      if (should_rollback) {
        return;
      }

      uint64_t hash = DoHash(buddy->Key(it.index, it.slot));

      auto& src_bucket = buddy->GetBucket(it.index);
      auto res =
          keep->InsertUniq(std::move(src_bucket.key[it.slot]), std::move(src_bucket.value[it.slot]),
                           hash, false, [](auto&&...) {});

      if (!res.found()) {
        should_rollback = true;
        return;
      }

      // Clear the slot in buddy so rollback can reuse the space
      src_bucket.Delete(it.slot);
    });

    if (should_rollback) {
      auto hash_fn = [this](const auto& k) { return policy_.HashFn(k); };
      keep->Split(hash_fn, buddy, [](auto&&...) {});

      return {.merged = false, .declined_depth_guard = false};
    }

    // Same as Split()
    uint32_t buddy_chunk_size = 1u << (global_depth_ - buddy->local_depth());
    uint32_t buddy_start = buddy_id & ~(buddy_chunk_size - 1u);
    for (size_t i = buddy_start; i < buddy_start 
```

### Core Architecture Module: `src/core/dash_internal.h`
```
// Copyright 2024, DragonflyDB authors.  All rights reserved.
// See LICENSE for licensing terms.
//

#pragma once

#include <absl/base/internal/endian.h>

#include <array>
#include <cassert>
#include <cstdint>
#include <cstdio>
#include <cstring>
#include <type_traits>

#include "base/pmr/memory_resource.h"
#include "core/sse_port.h"

namespace dfly {
namespace detail {

template <unsigned NUM_SLOTS> class SlotBitmap {
  static_assert(NUM_SLOTS > 0 && NUM_SLOTS <= 28);
  static constexpr bool SINGLE = NUM_SLOTS <= 14;
  static constexpr unsigned kLen = SINGLE ? 1 : 2;
  static constexpr unsigned kAllocMask = (1u << NUM_SLOTS) - 1;
  static constexpr unsigned kBitmapLenMask = (1 << 4) - 1;

 public:
  // probe - true means the entry is probing, i.e. not owning.
  // probe=true GetProbe returns index of probing entries, i.e. hosted but not owned by this bucket.
  // probe=false - mask of owning entries
  uint32_t GetProbe(bool probe) const {
    if constexpr (SINGLE)
      return ((val_[0].d >> 4) & kAllocMask) ^ ((!probe) * kAllocMask);
    else
      return (val_[1].d & kAllocMask) ^ ((!probe) * kAllocMask);
  }

  // GetBusy returns the busy mask.
  uint32_t GetBusy() const {
    return SINGLE ? val_[0].d >> 18 : val_[0].d;
  }

  bool IsFull() const {
    return Size() == NUM_SLOTS;
  }

  unsigned Size() const {
    return SINGLE ? (val_[0].d & kBitmapLenMask) : __builtin_popcount(val_[0].d);
  }

  // Precondition: Must have empty slot
  // returns result in [0, NUM_SLOTS) range.
  int FindEmptySlot() const {
    uint32_t mask = ~(GetBusy());

    // returns the index for first set bit (FindLSBSetNonZero). mask must be non-zero.
    int slot = __builtin_ctz(mask);
    assert(slot < int(NUM_SLOTS));
    return slot;
  }

  // mask is NUM_SLOTS bits saying which slots needs to be freed (1 - should clear).
  void ClearSlots(uint32_t mask);

  void Clear() {
    if (SINGLE) {
      val_[0].d = 0;
    } else {
      val_[0].d = val_[1].d = 0;
    }
  }

  void ClearSlot(unsigned index);
  void SetSlot(unsigned index, bool probe);

  // cell 0 corresponds to first lsb bit in the busy mask, hence we need to shift left
  // the bitmap in order to shift right the cell-array.
  // Returns true if discarded the last slot (i.e. it was busy).
  bool ShiftLeft();

  void Swap(unsigned slot_a, unsigned slot_b);

 private:
  // SINGLE:
  //   val_[0] is [14 bit- busy][14bit-probing, whether the key does not belong to this
  //   bucket][4bit-count]
  // kLen == 2:
  //  val_[0] is 28 bit busy
  //  val_[1] is 28 bit probing
  //  count is implemented via popcount of val_[0].
  struct Unaligned {
    // Apparently with wrapping struct we can persuade compiler to declare an unaligned int.
    // https://stackoverflow.com/questions/19915303/packed-qualifier-ignored
    uint32_t d __attribute__((packed, aligned(1)));

    Unaligned() : d(0) {
    }
  };

  Unaligned val_[kLen];
};  // SlotBitmap

template <unsigned NUM_SLOTS> class BucketBase {
  // We can not allow more than 4 stash fps because we hold stash positions in single byte
  // stash_pos_ variable that uses 2 bits per stash bucket to point which bucket holds that fp.
  // Hence we can point at most from 4 fps to 4 stash buckets.
  // If any of those limits need to be raised we should increase stash_pos_ similarly to how we did
  // with SlotBitmap.
  static constexpr unsigned kStashFpLen = 4;
  static constexpr unsigned kStashPresentBit = 1 << 4;

  using FpArray = std::array<uint8_t, NUM_SLOTS>;
  using StashFpArray = std::array<uint8_t, kStashFpLen>;

 public:
  using SlotId = uint8_t;
  static constexpr SlotId kNanSlot = 255;

  bool IsFull() const {
    return Size() == NUM_SLOTS;
  }

  bool IsEmpty() const {
    return GetBusy() == 0;
  }

  unsigned Size() const {
    return slotb_.Size();
  }

  void Delete(SlotId sid) {
    slotb_.ClearSlot(sid);
  }

  unsigned Find(uint8_t fp_hash, bool probe) const {
    unsigned mask = CompareFP(fp_hash) & GetBusy();
    return mask & GetProbe(probe);
  }

  uint8_t Fp(unsigned i) const {
    assert(i < finger_arr_.size());
    return finger_arr_[i];
  }

  void SetStashPtr(unsigned stash_pos, uint8_t meta_hash, BucketBase* next);

  // returns 0 if stash was cleared from this bucket, 1 if it was cleared from next bucket.
  unsigned UnsetStashPtr(uint8_t fp_hash, unsigned stash_pos, BucketBase* next);

  // probe - true means the entry is probing, i.e. not owning.
  // probe=true GetProbe returns index of probing entries, i.e. hosted but not owned by this bucket.
  // probe=false - mask of owning entries
  uint32_t GetProbe(bool probe) const {
    return slotb_.GetProbe(probe);
  }

  // GetBusy returns the busy mask.
  uint32_t GetBusy() const {
    return slotb_.GetBusy();
  }

  bool IsBusy(unsigned slot) const {
    return (GetBusy() & (1u << slot)) != 0;
  }

  // mask is saying which slots needs to be freed (1 - should clear).
  void ClearSlots(uint32_t mask) {
    slotb_.ClearSlots(mask);
  }

  void Clear() {
    slotb_.Clear();
  }

  void ClearStashPtrs() {
    stash_busy_ = 0;
    stash_pos_ = 0;
    stash_probe_mask_ = 0;
    overflow_count_ = 0;
  }

  bool HasStash() const {
    return stash_busy_ & kStashPresentBit;
  }

  void SetHash(unsigned slot_id, uint8_t meta_hash, bool probe);

  bool HasStashOverflow() const {
    return overflow_count_ > 0;
  }

  // func accepts an fp_index in range [0, kStashFpLen) and
  // stash position [0, STASH_BUCKET_NUM) that with fingerprint=fp. func must return
  // a slot id if it found whatever it searched for when iterating or kNanSlot to continue.
  // IterateStash returns: first - stash position [0, STASH_BUCKET_NUM), second - slot id
  // pointing to that stash.
  template <typename F>
  std::pair<unsigned, SlotId> IterateStash(uint8_t fp, bool is_probe, F&& func) const;

  void Swap(unsigned slot_a, unsigned slot_b) {
    slotb_.Swap(slot_a, slot_b);
    std::swap(finger_arr_[slot_a], finger_arr_[slot_b]);
  }

 protected:
  uint32_t CompareFP(uint8_t fp) const;
  bool ShiftRight();

  // Returns true if stash_pos was stored, false overwise
  bool SetStash(uint8_t fp, unsigned stash_pos, bool probe);
  bool ClearStash(uint8_t fp, unsigned stash_pos, bool probe);

  SlotBitmap<NUM_SLOTS> slotb_;  // allocation bitmap + pointer bitmap + counter

  /*only use the first 14 bytes, can be accelerated by
    SSE instruction,0-13 for finger, 14-17 for overflowed*/
  FpArray finger_arr_;
  StashFpArray stash_arr_;

  uint8_t stash_busy_ = 0;  // kStashFpLen+1 bits are used
  uint8_t stash_pos_ = 0;   // 4x2 bits for pointing to stash bucket.

  // stash_probe_mask_ indicates whether the overflow fingerprint is for the neighbour (1)
  // or for this bucket (0). kStashFpLen bits are used.
  uint8_t stash_probe_mask_ = 0;

  // number of overflowed items stored in stash buckets that do not have fp hashes.
  uint8_t overflow_count_ = 0;
};  // BucketBase

static_assert(sizeof(BucketBase<12>) == 24);
static_assert(alignof(BucketBase<14>) == 1);
static_assert(alignof(BucketBase<12>) == 1);

// Optional version support as part of DashTable.
// This works like this: each slot has 2 bytes for version and a bucket has another 6.
// therefore all slots in the bucket shared the same 6 high bytes of 8-byte version.
// In order to achieve this we store high6(max{version(entry)}) for every entry.
// Hence our version control may have false positives, i.e. signal that an entry has changed
// when in practice its neighbour incremented the high6 part of its bucket.
template <unsigned NUM_SLOTS> class VersionedBB : public BucketBase<NUM_SLOTS> {
  using Base = BucketBase<NUM_SLOTS>;

 public:
  // one common version per bucket.
  void SetVersion(uint64_t version);

  uint64_t GetVersion() const {
    uint64_t c = absl::little_endian::Load64(version_);
    // c |= low_[slot_id];
    return c;
  }

  void UpdateVersion(uint64_t version) {
    uint64_t c = std::max(GetVersion(), version);
    absl::little_endian::Store64(version_, c);
  }

  void Clear() {
    Base::Clear();
    // low_.fill(0);
    memset(version_, 0, sizeof(version_));
  }

  bool ShiftRight() {
    bool res = Base::ShiftRight();
    return res;
  }

  void Swap(unsigned slot_a, unsigned slot_b) {
    Base::Swap(slot_a, slot_b);
  }

 private:
  uint8_t version_[8] = {0};
};

static_assert(alignof(VersionedBB<14>) == 1);
static_assert(sizeof(VersionedBB<12>) == 12 * 2 + 8);
static_assert(sizeof(VersionedBB<14>) <= 14 * 2 + 8);

// Segment - static-hashtable of size kSlotNum*(kBucketNum + kStashBucketNum).
struct DefaultSegmentPolicy {
  static constexpr unsigned kSlotNum = 12;
  static constexpr unsigned kBucketNum = 64;
  static constexpr bool kUseVersion = true;
};

using PhysicalBid = uint8_t;
using LogicalBid = uint8_t;

template <typename KeyType, typename ValueType, typename Policy = DefaultSegmentPolicy>
class Segment {
 public:
  static constexpr unsigned kSlotNum = Policy::kSlotNum;
  static constexpr unsigned kBucketNum = Policy::kBucketNum;
  static constexpr unsigned kStashBucketNum = 4;
  static constexpr bool kUseVersion = Policy::kUseVersion;

 private:
  static_assert(kBucketNum + kStashBucketNum < 255);
  static constexpr unsigned kFingerBits = 8;

  using BucketType = std::conditional_t<kUseVersion, VersionedBB<kSlotNum>, BucketBase<kSlotNum>>;

  struct Bucket : public BucketType {
    using BucketType::kNanSlot;
    using typename BucketType::SlotId;

    KeyType key[kSlotNum];
    ValueType value[kSlotNum];

    template <typename U, typename V>
    void Insert(uint8_t slot, U&& u, V&& v, uint8_t meta_hash, bool probe) {
      assert(slot < kSlotNum);

      key[slot] = std::forward<U>(u);
      value[slot] = std::forward<V>(v);

      this->SetHash(slot, meta_hash, probe);
    }

    // Returns slot id if insertion is successful, -1 if no free slots are found.
    template <typename U, typename V>
    int TryInsertToBucket(U&& key, V&& value, uint8_t meta_hash, bool probe) {
      if (this->IsFull()
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #8951** (2026-12-07): **Memory freed inside transparent huge pages isn't returned to the OS: host memory stays high while RSS drops; MEMORY DEFRAGMENT/DECOMMIT make the gap bigger**
  *Symptoms*: **Describe the bug** On Linux with transparent huge pages (THP) available (`madvise` or `always`), memory freed by Dragonfly is mostly **not returned to the OS**, even though `used_memory` and `used_memory_rss` both go down. After deleting ~60% of the keys, Dragonfly reports `used_memory_rss` = 1378 MiB while the host still has ~2063 MiB allocated to the process, so **~685 MiB is invisible to RSS**. `MEMORY DEFRAGMENT` and `MEMORY DECOMMIT` lower RSS further but return nothing, which grows the invisible part to ~880 MiB.  With `MIMALLOC_ALLOW_THP=0` the same workload returns the memory as expected (invisible part stays ~20–30 MiB, close to measurement noise).  Cause, as far as we can tell: - mimalloc marks all of Dragonfly's arenas `MADV_HUGEPAGE`; in our test ~1.8 GiB of a 2 GiB heap was in huge pages (`AnonHugePages`). - Dragonfly sets `mi_option_purge_delay = 0` (`src/server/dfly_main.cc`), so mimalloc purges each freed range immediately with `MADV_DONTNEED`, at 64 KiB granularity, i.e. **parts of 2 MiB huge pages**. - Partly unmapped huge pages are split lazily (`thp_deferred_split_page`): the freed sub-pages stay allocated and charged to the cgroup but no longer count in RSS. - With the default `khugepaged/max_ptes_none = 511`, khugepaged later **re-collapses** those blocks into full huge pages around the remaining live data, so the memory comes back into RSS and becomes permanent (it can no longer be reclaimed).  Consequences: - Container memory keeps growing with each 

- **Issue #8944** (2026-12-08): **Client tracking table (client_tracking_map_) grows without bound on reads of missing keys; eviction removes all data but cannot free it**
  *Symptoms*: **Describe the bug** With `CLIENT TRACKING` enabled (default or OPTIN mode, e.g. rueidis client-side caching), every tracked read of a key that **does not exist** adds an entry to `DbSlice::client_tracking_map_` via `TrackKey()`. If that key is never written afterwards, the entry is never removed: entries are only erased in `QueueInvalidationTrackingMessageAtomic()` (key modified/expired/evicted) or by `FlushDb()`. Closing the connection, `CLIENT TRACKING OFF` and `DEL` of the missing key don't free it. There's no size limit in `TrackKey()`.  The map is allocated from the shard's memory resource, so it counts toward `used_memory`, but eviction only removes data keys. Under `cache_mode`, once tracking memory pushes `used_memory` past `maxmemory`, Dragonfly evicts **every** key, `used_memory` stays above the limit, and all writes fail with OOM. Since writes are the only thing that clears entries for missing keys, the instance stays stuck until restart or `FLUSHALL`.  Redis/Valkey bound this with `tracking-table-max-keys` (default 1,000,000, present since tracking shipped in Redis 6.0): when exceeded, entries are invalidated and dropped. Dragonfly has no equivalent.  In production (v1.39.0, `maxmemory` 6.4 GiB, rueidis with client-side caching) we saw `used_memory` stuck at ~5.8 GiB with only ~20–70K keys for ~24h, rejecting all writes until we restarted.  Related: #8563 fixed the same removal path (`QueueInvalidationTrackingMessageAtomic`) for expiry/eviction, where the lookup 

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

### Incident Patch 1: `e56ec2f5` (2026-12-17)
**Commit Message**: fix(server): bound negative COUNT in HRANDFIELD/ZRANDMEMBER/SRANDMEMBER (#8653)

A negative COUNT (with-duplicates mode) sized an allocation/result directly from
its magnitude with no upper bound, so a tiny command against a one-element
collection could force a multi-GB allocation and OOM the instance. The MPOP
COUNT bound from #8130 was never applied to the RAND family.

- Reject COUNT below -kMaxRandCount (64K) in all three commands; the
  positive/unique path stays clamped to the collection size. This also rejects
  INT_MIN before abs()/std::abs() can overflow on it.
- Add a regression test per family: over-limit negative -> error, INT_MIN ->
  error (not crash), at-limit allowed, positive still clamped to size.

Signed-off-by: Josip Stanesic <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `src/server/family_utils.h` (modified, +6/-0)
```diff
@@ -30,6 +30,12 @@ typedef struct streamCG streamCG;
 
 namespace dfly {
 
+// Upper bound on a negative COUNT (with-duplicates mode) for the RAND-family commands
+// (HRANDFIELD/ZRANDMEMBER/SRANDMEMBER). The magnitude otherwise sizes an allocation directly, so
+// an unbounded value is a memory-amplification DoS; 64K selections is well beyond any reasonable
+// use. Larger magnitudes are rejected with an error.
+inline constexpr int kMaxRandCount = 1 << 16;
+
 struct ExpiryOption {
   ExpT type = ExpT::EX;
   std::optional<int64_t> value;
```

**File**: `src/server/hset_family.cc` (modified, +4/-0)
```diff
@@ -1614,6 +1614,10 @@ void CmdHRandField(CmdArgParser parser, CommandContext* cmd_cntx) {
   if (!parser.Finalize())
     return rb->SendError(parser.TakeError().MakeReply());
 
+  if (count < -kMaxRandCount) {
+    return rb->SendError(absl::StrCat("COUNT magnitude exceeds the maximum of ", kMaxRandCount));
+  }
+
   auto cb = [&](Transaction* t, EngineShard* shard) -> OpResult<StringVec> {
     auto& db_slice = t->GetDbSlice(shard->shard_id());
     DbContext db_context = t->GetDbContext();
```

**File**: `src/server/hset_family_test.cc` (modified, +24/-0)
```diff
@@ -21,6 +21,7 @@ extern "C" {
 #include "core/oah_map.h"
 #include "facade/facade_test.h"
 #include "server/dflycmd.h"
+#include "server/family_utils.h"
 #include "server/journal/journal.h"
 #include "server/journal/serializer.h"
 #include "server/test_utils.h"
@@ -1216,6 +1217,29 @@ TEST_F(HSetFamilyTest, HGetExErrors) {
   EXPECT_THAT(Run({"HGETEX", "strkey", "FIELDS", "1", "f"}), ErrArg("WRONGTYPE"));
 }
 
+TEST_F(HSetFamilyTest, HRandFieldNegativeCountBound) {
+  // Regression: a negative COUNT (with-duplicates) must not size an allocation by its unbounded
+  // magnitude. Magnitudes above kMaxRandCount are rejected at parse time, before any allocation;
+  // valid magnitudes and positive counts are unaffected.
+  Run({"HSET", "k", "a", "0"});
+
+  // Over the bound -> rejected (no allocation, no OOM).
+  EXPECT_THAT(Run({"hrandfield", "k", "-200000000"}),
+              ErrArg("COUNT magnitude exceeds the maximum"));
+  EXPECT_THAT(Run({"hrandfield", "k", "-" + std::to_string(dfly::kMaxRandCount + 1)}),
+              ErrArg("COUNT magnitude exceeds the maximum"));
+  // INT32_MIN previously hit abs() signed-overflow UB; now rejected, never a crash.
+  EXPECT_THAT(Run({"hrandfield", "k", "-2147483648"}),
+              ErrArg("COUNT magnitude exceeds the maximum"));
+  // At the bound -> allowed (duplicates).
+  EXPECT_THAT(Run({"hrandfield", "k", "-" + std::to_string(dfly::kMaxRandCount)}).GetVec(),
+              SizeIs(dfly::kMaxRandCount));
+  // A small negative COUNT still returns duplicates.
+  EXPECT_THAT(Run({"hrandfield", "k", "-4"}).GetVec(), ElementsAre("a", "a", "a", "a"));
+  // Positive COUNT stays clamped to the hash size and is never rejected.
+  EXPECT_THAT(Run({"hrandfield", "k", "1000000"}).GetVec(), ElementsAre("a"));
+}
+
 TEST_F(HSetFamilyTest, RandomFieldAllExpired) {
   TEST_current_time_ms = kMemberExpiryBase * 1000;
   for (int i = 0; i < 10; ++i) {
```

**File**: `src/server/set_family.cc` (modified, +5/-0)
```diff
@@ -1382,6 +1382,11 @@ void CmdSRandMember(CmdArgParser parser, CommandContext* cmd_cntx) {
   if (!parser.Finalize())
     return cmd_cntx->SendError(parser.TakeError().MakeReply());
 
+  if (count < -kMaxRandCount) {
+    return cmd_cntx->SendError(
+        absl::StrCat("COUNT magnitude exceeds the maximum of ", kMaxRandCount));
+  }
+
   cmn::BackedArguments vals;
   auto cb = [&](Transaction* t, EngineShard* shard) {
     return OpRandMember(t->GetOpArgs(shard), key, count, &vals);
```

**File**: `src/server/set_family_test.cc` (modified, +18/-0)
```diff
@@ -9,6 +9,7 @@
 #include "base/logging.h"
 #include "core/oah_set.h"
 #include "facade/facade_test.h"
+#include "server/family_utils.h"
 #include "server/test_utils.h"
 
 extern "C" {
@@ -260,6 +261,23 @@ TEST_F(SetFamilyTest, SRandMemberRestoredEmptySet) {
   EXPECT_THAT(Run({"srandmember", "es"}), ArgType(RespExpr::NIL));
 }
 
+TEST_F(SetFamilyTest, SRandMemberNegativeCountBound) {
+  // Regression: an unbounded negative COUNT must not drive the result allocation.
+  Run({"SADD", "s", "a"});
+
+  EXPECT_THAT(Run({"srandmember", "s", "-200000000"}),
+              ErrArg("COUNT magnitude exceeds the maximum"));
+  EXPECT_THAT(Run({"srandmember", "s", "-" + std::to_string(dfly::kMaxRandCount + 1)}),
+              ErrArg("COUNT magnitude exceeds the maximum"));
+  EXPECT_THAT(Run({"srandmember", "s", "-2147483648"}),
+              ErrArg("COUNT magnitude exceeds the maximum"));
+  EXPECT_THAT(Run({"srandmember", "s", "-" + std::to_string(dfly::kMaxRandCount)}).GetVec(),
+              SizeIs(dfly::kMaxRandCount));
+  EXPECT_THAT(Run({"srandmember", "s", "-4"}).GetVec(), ElementsAre("a", "a", "a", "a"));
+  // Positive COUNT stays clamped to the set size.
+  EXPECT_THAT(Run({"srandmember", "s", "1000000"}).GetVec(), ElementsAre("a"));
+}
+
 TEST_F(SetFamilyTest, SRandMember) {
   // Test IntSet
   Run({"sadd", "x", "1", "2", "3"});
```

**File**: `src/server/zset_family.cc` (modified, +4/-0)
```diff
@@ -2733,6 +2733,10 @@ void CmdZRandMember(CmdArgParser parser, CommandContext* cmd_cntx) {
 
   RETURN_ON_PARSE_ERROR(parser, cmd_cntx);
 
+  if (count < -kMaxRandCount) {
+    return rb->SendError(absl::StrCat("COUNT magnitude exceeds the maximum of ", kMaxRandCount));
+  }
+
   const auto cb = [&](Transaction* t, EngineShard* shard) {
     return OpRandMember(count, params, t->GetOpArgs(shard), key);
   };
```

**File**: `src/server/zset_family_test.cc` (modified, +19/-0)
```diff
@@ -9,6 +9,7 @@
 #include "base/gtest.h"
 #include "base/logging.h"
 #include "facade/facade_test.h"
+#include "server/family_utils.h"
 #include "server/test_utils.h"
 
 using namespace testing;
@@ -241,6 +242,24 @@ TEST_F(ZSetFamilyTest, ZRem) {
   EXPECT_THAT(Run({"zrange", "x", "(-inf", "(+inf", "byscore"}), RespElementsAre("a"));
 }
 
+TEST_F(ZSetFamilyTest, ZRandMemberNegativeCountBound) {
+  // Regression: an unbounded negative COUNT must not drive the result allocation.
+  Run({"ZADD", "z", "1", "a"});
+
+  EXPECT_THAT(Run({"zrandmember", "z", "-200000000"}),
+              ErrArg("COUNT magnitude exceeds the maximum"));
+  EXPECT_THAT(Run({"zrandmember", "z", "-" + std::to_string(dfly::kMaxRandCount + 1)}),
+              ErrArg("COUNT magnitude exceeds the maximum"));
+  // INT_MIN previously hit std::abs() signed-overflow UB; now rejected, never a crash.
+  EXPECT_THAT(Run({"zrandmember", "z", "-2147483648"}),
+              ErrArg("COUNT magnitude exceeds the maximum"));
+  EXPECT_THAT(Run({"zrandmember", "z", "-" + std::to_string(dfly::kMaxRandCount)}).GetVec(),
+              SizeIs(dfly::kMaxRandCount));
+  EXPECT_THAT(Run({"zrandmember", "z", "-4"}).GetVec(), ElementsAre("a", "a", "a", "a"));
+  // Positive COUNT stays clamped to the set size.
+  EXPECT_THAT(Run({"zrandmember", "z", "1000000"}).GetVec(), ElementsAre("a"));
+}
+
 TEST_F(ZSetFamilyTest, ZRandMember) {
   auto resp = Run({"ZAdd", "x", "1", "a", "2", "b", "3", "c"});
   EXPECT_THAT(resp, IntArg(3));
```

---

### Incident Patch 2: `96a505f3` (2026-12-16)
**Commit Message**: test(fakeredis): sync the fakeredis test suite with fakeredis-py v2.41.0 (#8961)

Copy the tests from fakeredis-py v2.41.0 and bump fakeredis to ^2.41.0, redis-py to >=8.1 and
jsonpath-ng to 1.8.0 (fakeredis 2.41 reads Index.indices, which jsonpath-ng 1.7.0 lacks). Move
the dragonfly-only tests to test_dragonfly_local/ and document how to update the suite.

Add a dragonfly_skips.py pytest plugin next to test/, where CI can import it, that skips the
listed real-server variants, each with its reason, only once the server turns out to be
dragonfly. It fails the run on an entry whose test no longer exists and matches the listed ids
against each part of a parametrized id. It skips:
- tests where dragonfly main already differs from what fakeredis emulates, including the SORT
  divergence tests that #8900 made obsolete;
- test_dragonfly/ tests that pin the last release, where main now keeps shard channels apart
  (#8906), flattens ZPOPMIN/ZPOPMAX without COUNT and pairs ZUNION/ZINTER WITHSCORES under
  RESP3 (#8841, #8861), replies to INCRBYFLOAT/HINCRBYFLOAT with a bulk string (#8861) and no
  longer checks the SMOVE destination of a missing source (#8875), all as Redis does;
- the RESP3

**File**: `.github/workflows/test-fakeredis.yml` (modified, +2/-3)
```diff
@@ -55,16 +55,15 @@ jobs:
 
           # The order of redirect is important
           ./dragonfly --proactor_threads=4  --noversion_check --port=6380  \
-           --lua_resp2_legacy_float 1> /tmp/dragonfly.log 2>&1 &
+           1> /tmp/dragonfly.log 2>&1 &
 
       - name: Run tests
         working-directory: tests/fakeredis
         run: |
           # Some tests are pending on #5383
           poetry run pytest test/ \
           --ignore test/test_hypothesis/test_transaction.py \
-          --ignore test/test_hypothesis/test_zset.py \
-          --ignore test/test_hypotesis_joint/test_joint.py \
+          --ignore test/test_hypothesis/test_joint.py \
           --junit-xml=results-tests.xml  --html=report-tests.html -v
         continue-on-error: false  # Fail the job if tests fail
 
```

**File**: `tests/fakeredis/README.md` (modified, +38/-9)
```diff
@@ -24,20 +24,49 @@ The results are then compared to ensure that the two implementations are consist
 
 ## Tests
 
-- `test_connection.py`: Tests for the connection parameters to the Dragonfly server.
-- `test_zadd.py`: Considering the various options for the ZADD command, it has its own set of tests.
-- `test_json/*.py`: Tests for the JSON commands.
-- `test_stack/*.py`: Tests for the stack commands, bloom filter, cuckoo filter, CMS, TDigest, time-series, top-k.
-- `test_mixins/*.py`: Tests for various generic commands: bitmap, geospacial, hash, list, pubsub, scripting, streams,
-  string, etc.
-- `test_hypothesis.py`: Hypothesis tests for the mixins commands. These tests are using [hypothesis][1] and generate
+The tests under `test/` are copied from the [fakeredis-py][2] repository at the tag matching the `fakeredis` version
+pinned in `pyproject.toml` (currently `v2.41.0`). Every test runs against both fakeredis and dragonfly, with RESP2 and
+RESP3 connections.
+
+- `test_mixins/*.py`: Tests for generic commands: bitmap, geo, hash, list, pubsub, scripting, streams, string, etc.
+  `test_mixins/test_specific_redis_versions/` holds tests for commands added in specific Redis versions.
+- `test_stack/*.py`: Tests for the stack commands: JSON, bloom filter, cuckoo filter, CMS, TDigest, time-series, top-k.
+- `test_dragonfly/*.py`: Tests for dragonfly-specific commands and behaviors (`CL.THROTTLE`, `SADDEX`, ...).
+- `test_async/*.py`: Tests using the asyncio clients.
+- `test_hypothesis/*.py`: Hypothesis tests for the mixins commands. These tests are using [hypothesis][1] and generate
   random tests with edge cases. Note these tests take significantly more time to run.
+- `test_dragonfly_local/*.py`: Tests that exist only in dragonfly and are not part of fakeredis-py. Some keep
+  fakeredis-py tests running against dragonfly where a whole test or module is excluded from it: `test_cms.py` runs the
+  CMS tests with one assertion adapted, `test_hypothesis_hash.py` the hash machine without the HPERSIST dragonfly
+  lacks, and `test_hypothesis_zset.py` the zset machine with a COUNT on every ZPOPMIN/ZPOPMAX.
+
+`dragonfly_skips.py`, next to `test/`, is a pytest plugin skipping, when the real server is dragonfly, the real-server
+variants of tests where dragonfly main already behaves differently than fakeredis, which emulates the latest dragonfly
+release. Each entry gives the reason. The run fails if an entry names a test that no longer exists.
+
+### Updating to a newer fakeredis version
+
+1. Bump `fakeredis` in `pyproject.toml` and run `poetry lock`.
+2. Replace `test/` (except `test_dragonfly_local/`) with the `test/` directory of fakeredis-py at the matching tag,
+   leaving out `test_internals/`, `test_kividb/`, `test_valkey/` and `test_tcp_server/`, which do not run against a
+   real server, and `CLAUDE.md`, which holds notes for fakeredis-py contributors.
+3. Change the real server port from `6390` to `6380`: `grep -rl 6390 test | xargs sed -i 's/\b6390\b/6380/g'`.
+4. Reapply the local fixes, unless fakeredis-py already has them: `conftest.py` must accept the `df-dev` version a
+   dragonfly built from source reports, and `testtools.py` must not import `lupa` just to probe for it (pyflakes).
+5. Format the files with black, from the repository root:
+   `pre-commit run --files $(git ls-files -co --exclude-standard tests/fakeredis/test)`.
+6. Run the tests against a dragonfly built from main with the skips turned off,
+   `poetry run pytest -p no:dragonfly_skips test/`, and remove the entries of `dragonfly_skips.py` whose variants
+   pass. Then run the tests again as usual: they must all pass or be skipped.
 
 ## General info
 
 - `@pytest.mark.unsupported_server_types("dragonfly")` decorator indicates to pytest that the test should not run on
   dragonfly.
-  - Some tests are skipped the commands are CURRENTLY not supported (e.g., `GEORARIUS`).
-  - Others are skipped because they cause an expected behavior, and usually marked with TODO comment as well.
+  - Some tests are skipped because the commands are CURRENTLY not supported (e.g., `GEORADIUS`).
+  - Others are skipped because dragonfly intentionally behaves differently, usually with a comment explaining why.
+- `@pytest.mark.supported_server_versions(min_redis_ver=..., max_redis_ver=...)` skips tests for Redis versions other
+  than the `redis_version` dragonfly reports.
 
 [1]: https://hypothesis.readthedocs.io/en/latest/
+[2]: https://github.com/cunla/fakeredis-py
```

**File**: `tests/fakeredis/dragonfly_skips.py` (added, +217/-0)
```diff
@@ -0,0 +1,217 @@
+"""Skips for fakeredis-py tests that dragonfly main no longer agrees with.
+
+The tests under `test/` are copied verbatim from fakeredis-py, which emulates the behavior of the
+latest dragonfly *release*. When dragonfly main changes a behavior (usually to match Redis) before
+fakeredis catches up, the real-server variant of the test fails while the fakeredis variant still
+passes. Such variants are listed here instead of being edited in the copied files, so that the
+next fakeredis update can drop the entries it fixes.
+
+Only the listed real-server parameter ids are skipped, and only when the real server is dragonfly;
+the fakeredis variants keep running. An entry without parameter ids skips a differential
+hypothesis machine, which has no fakeredis variant, as a whole.
+
+Run with `-p no:dragonfly_skips` to run the listed variants too, e.g. to find the entries a
+fakeredis update made obsolete. An entry whose test no longer exists fails the run.
+"""
+
+import pytest
+
+_RESP3_NULL = (
+    "dragonfly now replies with RESP3 nil for a null array and with a map for XREAD (#8085); "
+    "fakeredis still emulates the RESP2-style replies under RESP3"
+)
+_MULTI = (
+    "dragonfly now keeps a transaction open after a refused command and aborts its EXEC, as Redis "
+    "does; fakeredis still emulates ending the transaction"
+)
+_EXPIRY = "dragonfly now caps absolute expiry times beyond its horizon and words option conflicts as Redis does"
+_MPOP_COUNT = "dragonfly now rejects a non-positive LMPOP/ZMPOP COUNT, as Redis does"
+_GEOSEARCH = "dragonfly now sorts GEOSEARCH ... COUNT results ascending, as Redis does"
+_HPERSIST = "dragonfly does not implement HPERSIST, which fakeredis accepts in dragonfly mode"
+_SORT = (
+    "dragonfly now returns nil for a SORT GET pattern without '*' and reads a hash field for "
+    "'->field' (#8900), as Redis does"
+)
+_SHARD_CHANNELS = (
+    "dragonfly now keeps shard channels apart from regular channels and serves PUBSUB "
+    "SHARDCHANNELS and SHARDNUMSUB outside cluster mode (#8906), as Redis does"
+)
+_ZSET_REPLIES = (
+    "dragonfly now replies to ZPOPMIN/ZPOPMAX without COUNT with a flat pair in both protocols, "
+    "and to ZUNION/ZINTER WITHSCORES with pairs under RESP3 (#8841, #8861), as Redis does"
+)
+_FLOAT_INCR = (
+    "dragonfly now replies to INCRBYFLOAT/HINCRBYFLOAT with a bulk string, also to Lua (#8861), "
+    "as Redis does"
+)
+_SMOVE = (
+    "dragonfly now replies 0 to SMOVE from a missing source without checking the destination "
+    "(#8875), as Redis does"
+)
+
+_JSON_RESP3 = (
+    "dragonfly now answers a JSON legacy path with the bare value and wraps the whole JSON.TYPE "
+    "reply in one array under RESP3 (#8845), as Redis does"
+)
+
+_RESP2 = ("Strict2",)
+_RESP3 = ("Strict3",)
+_BOTH = ("Strict2", "Strict3")
+_ASYNC_RESP3 = ("real_resp3",)
+
+# test node id (without parameters) -> (real-server parameter ids to skip, reason).
+# Parameter ids of None skip an unparametrized test (a hypothesis machine) altogether.
+DIVERGENCES: dict[str, tuple[tuple[str, ...] | None, str]] = {
+    "test/test_async/test_asyncredis.py::test_async_xread": (_ASYNC_RESP3, _RESP3_NULL),
+    "test/test_async/test_blocking.py::test_blocking_timeout": (_ASYNC_RESP3, _RESP3_NULL),
+    "test/test_dragonfly/test_dragonfly_divergences.py::"
+    "test_xinfo_stream_reports_the_entries_of_an_empty_stream_as_a_null_array": (
+        _RESP3,
+        _RESP3_NULL,
+    ),
+    "test/test_mixins/test_list_commands.py::test_blocking_operations_when_empty": (
+        _RESP3,
+        _RESP3_NULL,
+    ),
+    "test/test_mixins/test_list_commands.py::test_blpop_transaction": (_RESP3, _RESP3_NULL),
+    "test/test_mixins/test_streams_commands.py::test_xinfo_stream_redis7": (_RESP3, _RESP3_NULL),
+    "test/test_mixins/test_streams_commands.py::test_xread": (_RESP3, _RESP3_NULL),
+    "test/test_mixins/test_streams_commands.py::test_xread_blocking": (_RESP3, _RESP3_NULL),
+    "test/test_mixins/test_streams_commands.py::test_xreadgroup": (_RESP3, _RESP3_NULL),
+    "test/test_mixins/test_streams_commands.py::test_xreadgroup_pel_read": (_RESP3, _RESP3_NULL),
+    "test/test_dragonfly/test_dragonfly_divergences.py::test_watch_inside_multi_ends_the_transaction": (
+        _BOTH,
+        _MULTI,
+    ),
+    "test/test_dragonfly/test_dragonfly_divergences.py::test_a_command_that_cannot_be_queued_ends_the_transaction": (
+        _BOTH,
+        _MULTI,
+    ),
+    "test/test_dragonfly/test_dragonfly_divergences.py::test_an_unknown_command_leaves_the_transaction_alone": (
+        _BOTH,
+        _MULTI,
+    ),
+    "test/test_dragonfly/test_dragonfly_divergences.py::test_a_stopped_transaction_keeps_its_queue_for_the_next_multi": (
+        _BOTH,
+        _MULTI,
+    ),
+    "test/test_dragonfly/test_dragonfly_divergences.py::test_discard_throws_the_kept_queue_away": (
+        _BOTH,
+        _MULTI,
+    ),
+    "test/test_dragonfly/test_dragonfly_di
```

**File**: `tests/fakeredis/poetry.lock` (modified, +56/-45)
```diff
@@ -1,4 +1,4 @@
-# This file is automatically @generated by Poetry 2.1.1 and should not be changed by hand.
+# This file is automatically @generated by Poetry 2.5.1 and should not be changed by hand.
 
 [[package]]
 name = "async-timeout"
@@ -40,7 +40,7 @@ description = "Backport of asyncio.Runner, a context manager that controls event
 optional = false
 python-versions = "<3.11,>=3.8"
 groups = ["main"]
-markers = "python_version < \"3.11\""
+markers = "python_version == \"3.10\""
 files = [
     {file = "backports_asyncio_runner-1.2.0-py3-none-any.whl", hash = "sha256:0da0a936a8aeb554eccb426dc55af3ba63bcdc69fa1a600b5bb305413a4477b5"},
     {file = "backports_asyncio_runner-1.2.0.tar.gz", hash = "sha256:a5aa7b2b7d8f8bfcaa2b57313f70792df84e32a2a746f585213373f900b42162"},
@@ -145,7 +145,7 @@ description = "Backport of PEP 654 (exception groups)"
 optional = false
 python-versions = ">=3.7"
 groups = ["main"]
-markers = "python_version < \"3.11\""
+markers = "python_version == \"3.10\""
 files = [
     {file = "exceptiongroup-1.2.2-py3-none-any.whl", hash = "sha256:3111b9d131c238bec2f8f516e123e14ba243563fb135d3fe885990585aa7795b"},
     {file = "exceptiongroup-1.2.2.tar.gz", hash = "sha256:47c2edf7c6738fafb49fd34290706d1a1a2f4d1c6df275526b62cbb4aa5393cc"},
@@ -156,30 +156,34 @@ test = ["pytest (>=6)"]
 
 [[package]]
 name = "fakeredis"
-version = "2.28.1"
+version = "2.41.0"
 description = "Python implementation of redis API, can be used for testing purposes."
 optional = false
-python-versions = "<4.0,>=3.7"
+python-versions = ">=3.8"
 groups = ["main"]
 files = [
-    {file = "fakeredis-2.28.1-py3-none-any.whl", hash = "sha256:38c7c17fba5d5522af9d980a8f74a4da9900a3441e8f25c0fe93ea4205d695d1"},
-    {file = "fakeredis-2.28.1.tar.gz", hash = "sha256:5e542200b945aa0a7afdc0396efefe3cdabab61bc0f41736cc45f68960255964"},
+    {file = "fakeredis-2.41.0-py3-none-any.whl", hash = "sha256:9a2bb58889e8bf646b991324ac4d226a3ae74a3bdde7b6e533c7072c853f236e"},
+    {file = "fakeredis-2.41.0.tar.gz", hash = "sha256:a10d97197e6c6e9e98affc10abba9fb0efa9bc5671bbc425dca7f47063c2c577"},
 ]
 
 [package.dependencies]
-jsonpath-ng = {version = ">=1.6,<2.0", optional = true, markers = "extra == \"json\""}
-lupa = {version = ">=2.1,<3.0", optional = true, markers = "extra == \"lua\""}
-pyprobables = {version = ">=0.6,<0.7", optional = true, markers = "extra == \"bf\" or extra == \"cf\" or extra == \"probabilistic\""}
-redis = {version = ">=4.3", markers = "python_full_version > \"3.8.0\""}
-sortedcontainers = ">=2,<3"
-typing-extensions = {version = ">=4.7,<5.0", markers = "python_version < \"3.11\""}
+jsonpath-ng = {version = ">=1.6", optional = true, markers = "extra == \"json\""}
+lupa = {version = ">=2.1", optional = true, markers = "extra == \"lua\""}
+pyprobables = {version = ">=0.6", optional = true, markers = "extra == \"bf\" or extra == \"cf\" or extra == \"probabilistic\""}
+redis = ">=4.3"
+sortedcontainers = ">=2"
+typing-extensions = {version = ">=4.7", markers = "python_version < \"3.11\""}
+valkey = {version = ">=6", optional = true, markers = "extra == \"valkey\""}
 
 [package.extras]
-bf = ["pyprobables (>=0.6,<0.7)"]
-cf = ["pyprobables (>=0.6,<0.7)"]
-json = ["jsonpath-ng (>=1.6,<2.0)"]
-lua = ["lupa (>=2.1,<3.0)"]
-probabilistic = ["pyprobables (>=0.6,<0.7)"]
+bf = ["pyprobables (>=0.6)"]
+cf = ["pyprobables (>=0.6)"]
+digest = ["xxhash (>=3)"]
+json = ["jsonpath-ng (>=1.6)"]
+lua = ["lupa (>=2.1)"]
+probabilistic = ["pyprobables (>=0.6)"]
+valkey = ["valkey (>=6)"]
+vectorset = ["jsonpath-ng (>=1.6) ; python_version >= \"3.11\"", "numpy (>=2.4.0) ; python_version >= \"3.11\""]
 
 [[package]]
 name = "hypothesis"
@@ -248,20 +252,16 @@ i18n = ["Babel (>=2.7)"]
 
 [[package]]
 name = "jsonpath-ng"
-version = "1.7.0"
+version = "1.8.0"
 description = "A final implementation of JSONPath for Python that aims to be standard compliant, including arithmetic and binary comparison operators and providing clear AST for metaprogramming."
 optional = false
 python-versions = "*"
 groups = ["main"]
 files = [
-    {file = "jsonpath-ng-1.7.0.tar.gz", hash = "sha256:f6f5f7fd4e5ff79c785f1573b394043b39849fb2bb47bcead935d12b00beab3c"},
-    {file = "jsonpath_ng-1.7.0-py2-none-any.whl", hash = "sha256:898c93fc173f0c336784a3fa63d7434297544b7198124a68f9a3ef9597b0ae6e"},
-    {file = "jsonpath_ng-1.7.0-py3-none-any.whl", hash = "sha256:f3d7f9e848cba1b6da28c55b1c26ff915dc9e0b1ba7e752a53d6da8d5cbd00b6"},
+    {file = "jsonpath_ng-1.8.0-py3-none-any.whl", hash = "sha256:b8dde192f8af58d646fc031fac9c99fe4d00326afc4148f1f043c601a8cfe138"},
+    {file = "jsonpath_ng-1.8.0.tar.gz", hash = "sha256:54252968134b5e549ea5b872f1df1168bd7defe1a52fed5a358c194e1943ddc3"},
 ]
 
-[package.dependencies]
-ply = "*"
-
 [[package]]
 name = "lupa"
 version = "2.4"
@@ -466,18 +466,6 @@ files = [
 dev = ["pre-commit", "tox"]
 testing = ["pytest", "pytest-benchmark"]
 
-[[package]]
-name = "ply"
-version = "3.11"
-description = "Python Lex & Yacc"
-optional = fal
```

**File**: `tests/fakeredis/pyproject.toml` (modified, +13/-6)
```diff
@@ -18,8 +18,8 @@ maintainers = [
 
 [tool.poetry.dependencies]
 python = "^3.10"
-redis = ">=5"
-fakeredis = { version = "^2.26.1", extras = ["json", "bf", "cf", "lua"] }
+redis = ">=8.1"
+fakeredis = { version = "^2.41.0", extras = ["json", "bf", "cf", "lua", "probabilistic", "valkey"] }
 hypothesis = "^6.111"
 pytest = "^9.0.3"
 pytest-timeout = "^2.3.1"
@@ -32,18 +32,25 @@ pytest-html = "^4.1"
 asyncio_default_fixture_loop_scope = "function"
 markers = [
     "slow: marks tests as slow (deselect with '-m \"not slow\"')",
-    "fake: run tests only with fake redis",
-    "real: run tests with a locally running real Redis server",
+    "fake: select the fakeredis fixture variants",
+    "fake_only: restrict a single test to the fakeredis fixture variants, skipping its real-server params",
+    "real: select the real-server fixture variants (requires a server on localhost:6380)",
     "disconnected",
-    "min_server",
-    "max_server",
+    "supported_server_versions",
     "decode_responses",
     "unsupported_server_types",
+    "resp2_only: run tests only with RESP2",
+    "resp3_only: run tests only with RESP3",
+    "load_lua_modules: run tests that load Lua modules",
+    "tcp_server: run tests against a TCP server",
 ]
 asyncio_mode = "strict"
 generate_report_on_test = true
 render_collapsed = "failed,error"
 addopts = [
     "--self-contained-html",
     "--import-mode=importlib",
+    # Not under test/: Ubuntu's Python ships a stdlib `test` package, which hides ours when pytest
+    # loads a -p plugin, before it collects anything.
+    "-p", "dragonfly_skips",
 ]
```

**File**: `tests/fakeredis/test/conftest.py` (modified, +224/-66)
```diff
@@ -1,10 +1,38 @@
-from typing import Callable, Tuple, Union, Optional
+import time
+from collections.abc import Generator
+from dataclasses import dataclass
+from threading import Thread
+from typing import Any, Callable
 
-import fakeredis
 import pytest
 import pytest_asyncio
 import redis
-from fakeredis._server import _create_version
+import valkey
+
+import fakeredis
+from fakeredis._clients._tcp_server import TCP_SERVER_TEST_PORT, TcpFakeServer
+from fakeredis._core._server import _create_version
+from fakeredis._typing import AsyncClientType, ClientType, ServerType, VersionType
+from test.testtools import REDIS_PY_VERSION
+
+
+@dataclass
+class ServerDetails:
+    server_type: ServerType
+    redis_version: VersionType
+    valkey_version: VersionType | None
+    dragonfly_version: VersionType | None
+    kividb_version: VersionType | None
+
+    @property
+    def server_version(self) -> VersionType:
+        if self.server_type in ("dragonfly", "kividb"):
+            # Dragonfly and KiviDB number their own releases (1.x) unrelated to the Redis version they emulate, so
+            # FakeServer must be built with the Redis-compatible version they report rather than their own.
+            return self.redis_version
+        elif self.server_type == "valkey":
+            return self.valkey_version or self.redis_version
+        return self.redis_version
 
 
 def _check_lua_module_supported() -> bool:
@@ -17,36 +45,84 @@ def _check_lua_module_supported() -> bool:
 
 
 @pytest.fixture(scope="session")
-def real_redis_version() -> Tuple[str, Union[None, Tuple[int, ...]]]:
-    """Returns server's version or None if server is not running"""
+def real_server_address() -> tuple[str, int]:
+    """Returns real server address"""
+    return "localhost", 6380
+
+
+@pytest.fixture(scope="session")
+def real_server_details(real_server_address: tuple[str, int]) -> ServerDetails:
+    """Returns server's version or exit if server is not running"""
     client = None
     try:
-        client = redis.StrictRedis("localhost", port=6380, db=2)
+        client = redis.Redis(real_server_address[0], port=real_server_address[1], db=2)
         client_info = client.info()
-        server_type = "dragonfly" if "dragonfly_version" in client_info else "redis"
-        server_version = client_info["redis_version"] if server_type != "dragonfly" else (7, 0)
-        server_version = _create_version(server_version) or (7,)
-        return server_type, server_version
-    except redis.ConnectionError:
-        pytest.exit("Redis is not running")
+        server_type: ServerType = "redis"
+        if "dragonfly_version" in client_info:
+            server_type = "dragonfly"
+        elif "kividb_version" in client_info:
+            # KiviDB reports both redis_version and its own kividb_version, and no server_name.
+            server_type = "kividb"
+        if "server_name" in client_info:
+            server_type = client_info["server_name"]
+        redis_version = _create_version(client_info["redis_version"]) or (7,)
+        valkey_version = (
+            _create_version(client_info["valkey_version"])
+            if "valkey_version" in client_info
+            else None
+        )
+        # A dragonfly built from source reports `df-dev` rather than a release such as `df-v1.40.2`.
+        df_version = client_info.get("dragonfly_version", "")[4:]
+        dragonfly_version = _create_version(df_version) if df_version[:1].isdigit() else None
+        kividb_version = (
+            _create_version(client_info["kividb_version"])
+            if "kividb_version" in client_info
+            else None
+        )
+        return ServerDetails(
+            server_type, redis_version, valkey_version, dragonfly_version, kividb_version
+        )
+    except redis.ConnectionError as e:
+        pytest.exit(f"Real server is not running {e}")
         return "redis", (6,)
     finally:
         if hasattr(client, "close"):
             client.close()  # Absent in older versions of redis-py
 
 
 @pytest_asyncio.fixture(name="fake_server")
-def _fake_server(request) -> fakeredis.FakeServer:
-    min_server_marker = request.node.get_closest_marker("min_server")
-    server_version = min_server_marker.args[0] if min_server_marker else "7"
-    server = fakeredis.FakeServer(version=server_version)
+def _fake_server(
+    request: pytest.FixtureRequest, real_server_details: ServerDetails
+) -> fakeredis.FakeServer:
+    server = fakeredis.FakeServer(
+        server_type=real_server_details.server_type, version=real_server_details.server_version
+    )
     server.connected = request.node.get_closest_marker("disconnected") is None
     return server
 
 
+@pytest_asyncio.fixture(name="tcp_server_address")
+def _tcp_fake_server(real_server_details: ServerDetails) -> Generator[tuple[str, int], Any, None]:
+    server_address = ("127.0.0.1", TCP_SERVER_TEST_PORT)
+    server = TcpFakeServer(
+        server_address,
+        server_type=real
```

**File**: `tests/fakeredis/test/test_async/test_asyncredis.py` (added, +348/-0)
```diff
@@ -0,0 +1,348 @@
+import asyncio
+import sys
+import threading
+import time
+from unittest import mock
+
+import pytest
+import redis
+import redis.asyncio
+import redis.asyncio.client
+import valkey
+
+import fakeredis
+from fakeredis import FakeServer, aioredis
+from fakeredis._typing import AsyncClientType, async_timeout
+from test import testtools
+from test.conftest import ServerDetails
+from test.testtools import resp_conversion
+
+pytestmark = []
+pytestmark.extend(
+    [
+        pytest.mark.asyncio,
+    ]
+)
+
+
+async def test_ping(async_redis: AsyncClientType):
+    pong = await async_redis.ping()
+    assert pong is True
+
+
+async def test_types(async_redis: AsyncClientType):
+    await async_redis.hset("hash", mapping={"key1": "value1", "key2": "value2", "key3": 123})
+    result = await async_redis.hgetall("hash")
+    assert result == {b"key1": b"value1", b"key2": b"value2", b"key3": b"123"}
+
+
+async def test_transaction(async_redis: AsyncClientType):
+    async with async_redis.pipeline(transaction=True) as tr:
+        tr.set("key1", "value1")
+        tr.set("key2", "value2")
+        ok1, ok2 = await tr.execute()
+    assert ok1
+    assert ok2
+    result = await async_redis.get("key1")
+    assert result == b"value1"
+
+
+async def test_transaction_fail(async_redis: AsyncClientType):
+    await async_redis.set("foo", "1")
+    async with async_redis.pipeline(transaction=True) as tr:
+        await tr.watch("foo")
+        await async_redis.set("foo", "2")  # Different connection
+        tr.multi()
+        tr.get("foo")
+        with pytest.raises(Exception) as exc_info:
+            await tr.execute()
+        assert isinstance(exc_info.value, (redis.asyncio.WatchError, valkey.asyncio.WatchError))
+
+
+async def test_pubsub(async_redis: AsyncClientType):
+    queue = asyncio.Queue()
+
+    async def reader(ps: redis.asyncio.client.PubSub):
+        while True:
+            message = await ps.get_message(ignore_subscribe_messages=True, timeout=5)
+            if message is not None:
+                if message.get("data") == b"stop":
+                    break
+                queue.put_nowait(message)
+
+    async with async_timeout(5), async_redis.pubsub() as ps:
+        await ps.subscribe("channel")
+        task = asyncio.get_running_loop().create_task(reader(ps))
+        await async_redis.publish("channel", "message1")
+        await async_redis.publish("channel", "message2")
+        result1 = await queue.get()
+        result2 = await queue.get()
+        assert result1 == {
+            "channel": b"channel",
+            "pattern": None,
+            "type": "message",
+            "data": b"message1",
+        }
+        assert result2 == {
+            "channel": b"channel",
+            "pattern": None,
+            "type": "message",
+            "data": b"message2",
+        }
+        await async_redis.publish("channel", "stop")
+        await task
+
+
+@pytest.mark.slow
+async def test_pubsub_timeout(async_redis: AsyncClientType):
+    async with async_redis.pubsub() as ps:
+        await ps.subscribe("channel")
+        await ps.get_message(timeout=0.5)  # Subscription message
+        message = await ps.get_message(timeout=0.5)
+        assert message is None
+
+
+@pytest.mark.slow
+async def test_pubsub_disconnect(async_redis: AsyncClientType):
+    async with async_redis.pubsub() as ps:
+        await ps.subscribe("channel")
+        await ps.connection.disconnect()
+        message = await ps.get_message(timeout=0.5)  # Subscription message
+        assert message is not None
+        message = await ps.get_message(timeout=0.5)
+        assert message is None
+
+
+async def test_get_message_timeout_does_not_busy_poll(async_redis: AsyncClientType):
+    """Waiting for a response must be event-driven, not a poll loop.
+
+    ``can_read`` used to wait for the response queue to become non-empty by
+    looping over ``asyncio.sleep(0.01)``, waking the event loop 100 times a
+    second for every idle reader. Waiting out a ``get_message`` timeout must
+    not call ``asyncio.sleep`` at all.
+    """
+    async with async_redis.pubsub() as ps:
+        await ps.subscribe("channel")
+        message = await ps.get_message(timeout=5)
+        assert message["type"] == "subscribe"
+
+        with mock.patch("asyncio.sleep", wraps=asyncio.sleep) as sleep_spy:
+            message = await ps.get_message(timeout=0.3)
+        assert message is None
+        assert sleep_spy.call_count == 0
+
+
+async def test_pubsub_publish_from_another_thread(
+    async_redis: AsyncClientType, request: pytest.FixtureRequest, real_server_details: ServerDetails
+):
+    """Regression: a sync client publishing from another thread must wake an
+    async subscriber promptly. ``can_read`` waits on an ``asyncio.Event`` set
+    by ``put_response``, which runs on the publisher's thread here, so the
+    wakeup must go through ``call_soon_threadsafe`` -- otherwise the
+    subscriber's event 
```

**File**: `tests/fakeredis/test/test_async/test_blocking.py` (added, +116/-0)
```diff
@@ -0,0 +1,116 @@
+import asyncio
+
+import pytest
+import pytest_asyncio
+import redis
+import valkey
+
+from fakeredis._typing import AsyncClientType
+from test.conftest import ServerDetails
+from test.testtools import empty_blocking_reply, resp_conversion
+
+pytestmark = []
+pytestmark.extend(
+    [
+        pytest.mark.asyncio,
+    ]
+)
+
+
+@pytest_asyncio.fixture
+async def conn(async_redis: AsyncClientType):
+    """A single connection, rather than a pool."""
+    async with async_redis.client() as conn:
+        yield conn
+
+
+async def test_blocking_ready(async_redis: AsyncClientType, conn: AsyncClientType):
+    """Blocking command which does not need to block."""
+    await async_redis.rpush("list", "x")
+    result = await conn.blpop("list", timeout=1)
+    assert result == resp_conversion(async_redis, [b"list", b"x"], (b"list", b"x"))
+
+
+@pytest.mark.slow
+async def test_blocking_timeout(conn: AsyncClientType, real_server_details: ServerDetails):
+    """Blocking command that times out without completing."""
+    result = await conn.blpop("missing", timeout=1)
+    assert result == empty_blocking_reply(conn, real_server_details.server_type)
+
+
+@pytest.mark.slow
+async def test_blocking_unblock(async_redis: AsyncClientType, conn: AsyncClientType):
+    """Blocking command that gets unblocked after some time."""
+
+    async def unblock():
+        await asyncio.sleep(0.1)
+        await async_redis.rpush("list", "y")
+
+    task = asyncio.get_running_loop().create_task(unblock())
+    result = await conn.blpop("list", timeout=1)
+    assert result == resp_conversion(async_redis, [b"list", b"y"], (b"list", b"y"))
+    await task
+
+
+async def _block_on_blpop(conn: AsyncClientType) -> asyncio.Task:
+    task = asyncio.get_running_loop().create_task(conn.blpop("missing", timeout=5))
+    # Give the client time to actually park in the blocking command.
+    await asyncio.sleep(0.3)
+    return task
+
+
+@pytest.mark.slow
+@pytest.mark.unsupported_server_types("dragonfly")
+@pytest.mark.supported_server_versions(min_redis_ver="6")
+async def test_blocking_client_unblock_timeout(async_redis: AsyncClientType, conn: AsyncClientType):
+    """CLIENT UNBLOCK wakes a blocked client as though the command had timed out."""
+    client_id = await conn.client_id()
+    task = await _block_on_blpop(conn)
+    try:
+        assert await async_redis.execute_command("CLIENT", "UNBLOCK", str(client_id)) == 1
+        assert await asyncio.wait_for(task, timeout=3) is None
+    finally:
+        if not task.done():
+            task.cancel()
+
+
+@pytest.mark.slow
+@pytest.mark.unsupported_server_types("dragonfly")
+@pytest.mark.supported_server_versions(min_redis_ver="6")
+async def test_blocking_client_unblock_error(async_redis: AsyncClientType, conn: AsyncClientType):
+    """CLIENT UNBLOCK ... ERROR makes the blocked command fail instead."""
+    client_id = await conn.client_id()
+    task = await _block_on_blpop(conn)
+    try:
+        assert await async_redis.execute_command("CLIENT", "UNBLOCK", str(client_id), "ERROR") == 1
+        with pytest.raises((redis.ResponseError, valkey.ResponseError), match="UNBLOCKED"):
+            await asyncio.wait_for(task, timeout=3)
+    finally:
+        if not task.done():
+            task.cancel()
+
+
+@pytest.mark.unsupported_server_types("dragonfly")
+@pytest.mark.supported_server_versions(min_redis_ver="6")
+async def test_client_unblock_not_blocked(async_redis: AsyncClientType, conn: AsyncClientType):
+    assert await async_redis.execute_command("CLIENT", "UNBLOCK", str(await conn.client_id())) == 0
+
+
+@pytest.mark.slow
+@pytest.mark.unsupported_server_types("dragonfly", "valkey", "kividb")
+@pytest.mark.supported_server_versions(min_redis_ver="8.10")
+async def test_ts_read_timeout_returns_samples_added_while_blocked(
+    async_redis: AsyncClientType, conn: AsyncClientType
+):
+    """A TS.READ that times out short of min_count answers with the samples there are by then."""
+    pytest.importorskip("probables")
+    await async_redis.execute_command("TS.CREATE", "ts")
+
+    async def add():
+        await asyncio.sleep(0.1)
+        await async_redis.execute_command("TS.ADD", "ts", 1000, 1)
+
+    task = asyncio.get_running_loop().create_task(add())
+    result = await conn.execute_command("TS.READ", "ts", 0, "BLOCK", 500, 5)
+    await task
+    assert [[t, float(v)] for t, v in result] == [[1000, 1.0]]
```

---

### Incident Patch 3: `76a0677b` (2026-12-17)
**Commit Message**: chore(CI): Fix issues with OS repo workflow (#8990)

- Add retry config to apt system
- apt update in a 5 count loop to handle mirror sync issues
- extract step to do apt update,install which is unconditional
- use token to fetch releases, used to fetch un-authenticated
- after setting up repos for dragonfly, only update our own repos

fixes intermittent issues due to mirror sync which broke apt-update

Signed-off-by: Abhijat Malviya <[REDACTED_EMAIL]>

**File**: `.github/workflows/package-install.yml` (modified, +14/-4)
```diff
@@ -18,6 +18,8 @@ jobs:
       - uses: actions/checkout@v7
       - name: Wait for repo version
         if: github.event_name == 'workflow_run'
+        env:
+          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
         run: python3 tools/packaging/osrepos/scripts/wait_for_repo_version.py
       - name: Install on fedora
         run: |
@@ -41,18 +43,26 @@ jobs:
       image: ghcr.io/romange/ubuntu:noble
     steps:
       - uses: actions/checkout@v7
+      - name: Install prerequisites
+        run: |
+          printf 'Acquire::Retries "5";\nAcquire::http::Timeout "30";\n' > /etc/apt/apt.conf.d/80-retries
+          for i in 1 2 3 4 5; do
+            apt-get update && break
+            [ "$i" = 5 ] && exit 1
+            sleep $((i * 20))
+          done
+          apt-get install -y python3 curl
       - name: Wait for repo version
         if: github.event_name == 'workflow_run'
+        env:
+          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
         run: |
-          apt update && apt install -y python3
           python3 tools/packaging/osrepos/scripts/wait_for_repo_version.py
       - name: Install on ubuntu
         run: |
-          apt update
-          apt install -y curl
           curl -Lo /usr/share/keyrings/dragonfly-keyring.public https://packages.dragonflydb.io/pgp-key.public
           curl -Lo /etc/apt/sources.list.d/dragonfly.sources https://packages.dragonflydb.io/dragonfly.sources
-          apt update
+          apt-get update -o Dir::Etc::sourcelist=/etc/apt/sources.list.d/dragonfly.sources -o Dir::Etc::sourceparts=- -o APT::Get::List-Cleanup=0
 
           echo "=== Packages index ==="
           curl -s https://packages.dragonflydb.io/deb/dists/noble/main/binary-amd64/Packages
```

#### Recent Merged Pull Requests:
- **PR #8991** (closed): chore(helm-chart): update to v2.0.9 (@github-actions[bot])
- **PR #8990** (2026-12-17): chore(CI): Fix issues with OS repo workflow (@abhijat)
- **PR #8989** (2026-12-17): chore(helm-chart): update to v2.2.1 (@github-actions[bot])
- **PR #8988** (2026-12-16): chore(helm-chart): update to v2.0.9 (@github-actions[bot])
- **PR #8987** (2026-12-17): perf(server): Run the known Lua unlock script as DELEX IFEQ (@romange)
- **PR #8984** (2026-12-16): fix(server): preserve runnable hops and yield during buffered serialization (@romange)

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

## X. server): bound negative COUNT in HRANDFIELD/ZRANDMEMBER/SRANDMEMBER

**RULE**:
When implementing operations in `src/server/family_utils.h`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dragonflydb/dragonfly. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e56ec2f5`: server): bound negative COUNT in HRANDFIELD/ZRANDMEMBER/SRANDMEMBER. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/server/family_utils.h`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
// Upper bound on a negative COUNT (with-duplicates mode) for the RAND-family commands
// (HRANDFIELD/ZRANDMEMBER/SRANDMEMBER). The magnitude otherwise sizes an allocation directly, so
// an unbounded value is a memory-amplification DoS; 64K selections is well beyond any reasonable
// use. Larger magnitudes are rejected with an error.
inline constexpr int kMaxRandCount = 1 << 16;

```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e56ec2f5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
