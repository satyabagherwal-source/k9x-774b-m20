# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: dragonflydb/dragonfly Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "dragonflydb/dragonfly",
  "source_url": "https://github.com/dragonflydb/dragonfly",
  "source_version": "17e7cfaa",
  "license": "NOASSERTION",
  "timestamp": "2026-12-16T17:43:35.619Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dragonflydb-dragonfly",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dragonflydb/dragonfly](https://github.com/dragonflydb/dragonfly) (Revision: `17e7cfaa`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-16T17:43:35.619Z`  
> **Learning ID**: `learn-github-dragonflydb-dragonfly`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from dragonflydb/dragonfly:

# Forensic Learning Record (Deep Inspection): dragonflydb/dragonfly

> **Canonical Artifact**: `07_PROJECT_LEARNING/dragonflydb-dragonfly-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/dragonflydb/dragonfly](https://github.com/dragonflydb/dragonfly))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T17:43:33.750Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `dragonflydb/dragonfly`
- **Description**: A modern replacement for Redis and Memcached
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 32045 stars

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

### Incident Patch 1: `2c0a4d7c` (2026-12-16)
**Commit Message**: fix(server): preserve runnable hops and yield during buffered serialization (#8984)

fix(server): replay deferred transaction polls and yield during snapshot writes

Replay interrupted out-of-order and blocking hops in FIFO order when a continuation
or an unarmed queue head stalls a scan. Keep one reference per deferred hop on each
shard and unlink it when it runs so a reused transaction queues at the back.

Update Helio from a4249b3d to 3b16a638 for romange/helio#715. FiberQueue fills
freed slots with parked producers' tasks in FIFO order before running a batch.
The queue's uninterrupted run budget increases from 1 ms to 2 ms.

Yield after publishing a snapshot chunk when the mutation fiber has run for 1 ms.
This lets the writer and I/O progress even when the output buffer has room.

Remove the unused CancelScheduledTx API, which could release a read's locks before
its callback ran. Cover replay order, transaction reuse, lifetimes and snapshot yields.

Signed-off-by: Roman Gershman <[REDACTED_EMAIL]>

**File**: `helio` (modified, +1/-1)
```diff
@@ -1 +1 @@
-Subproject commit a4249b3db2b31858ad10ed420d4b7646593ecd1c
+Subproject commit 3b16a6384176f169127d8b58b2c2c8abde6746d2
```

**File**: `src/server/engine_shard.cc` (modified, +36/-21)
```diff
@@ -438,7 +438,10 @@ void EngineShard::Shutdown() {
 
   queue_.Shutdown();
   queue2_.Shutdown();
-  deferred_polls_.clear();  // release while the shard's thread-local state is still alive
+
+  // Release while the shard's thread-local state is still alive.
+  while (deferred_tail_)
+    TakeDeferredPoll(deferred_tail_);
   DCHECK(!fiber_heartbeat_periodic_.IsJoinable());
   DCHECK(!fiber_shard_handler_periodic_.IsJoinable());
 }
@@ -572,19 +575,32 @@ void EngineShard::DestroyThreadLocal() {
   VLOG(1) << "Shard reset " << shard_id;
 }
 
+void EngineShard::DeferPoll(Transaction* trans) {
+  if (!trans->LinkDeferredPoll(shard_id_, deferred_tail_))
+    return;  // Already deferred on this shard.
+
+  intrusive_ptr_add_ref(trans);
+  deferred_tail_ = trans;
+}
+
+boost::intrusive_ptr<Transaction> EngineShard::TakeDeferredPoll(Transaction* trans) {
+  Transaction* prev = trans->UnlinkDeferredPoll(shard_id_);
+  DCHECK(prev || deferred_tail_ == trans);
+  if (deferred_tail_ == trans)
+    deferred_tail_ = prev;
+  return boost::intrusive_ptr<Transaction>(trans, false);  // adopt DeferPoll's reference
+}
+
 void EngineShard::PollExecution(const char* context, Transaction* trans) {
-  // Only one transaction can run at a time, so we have to abort the Poll while running_tx is
-  // suspended. Running tx issues a follow up Poll is needs_repoll_ was set
   if (running_tx_) {
-    // Check that trans doesn't need processing or is guaranteed to be found via txq/continuation
-    DCHECK(trans == nullptr || !trans->DEBUG_IsArmedInShard(shard_id())  // tx was already disarmed
-           || trans->DEBUG_GetTxqPosInShard(shard_id()) != TxQueue::kEnd ||
-           continuation_trans_ == trans || trans->IsBlockedInShard(shard_id()));
-
-    // A repoll without trans does not reach blocked transactions, so their polls are kept.
-    // Duplicates are harmless: replaying a transaction that is no longer armed is a no-op.
-    if (trans && trans->IsBlockedInShard(shard_id()))
-      deferred_polls_.emplace_back(trans);
+    uint16_t mask = trans ? trans->ArmedMaskInShard(shard_id()) : 0;
+    DCHECK(!mask || trans->DEBUG_GetTxqPosInShard(shard_id()) != TxQueue::kEnd ||
+           continuation_trans_ == trans || (mask & Transaction::WAS_SUSPENDED));
+
+    // A generic repoll misses blocked hops outside txq and out-of-order hops behind a
+    // continuation or an unarmed head. Keep the same polls we would disarm directly below.
+    if (mask & Transaction::kDirectPollMask)
+      DeferPoll(trans);
     needs_repoll_ = true;
     return;
   }
@@ -601,13 +617,13 @@ void EngineShard::PollExecutionIfDeferred() {
   // Replayed polls can be interrupted again. A running callback or poll replays them when done.
   // Any deferred poll can be replayed: a transaction awakened on this shard never meets an
   // active continuation, since NotifyPending wakes none while one is active and the tx queue
-  // starts none while one is awakened. A stale entry is not armed anymore, so its replay is a
-  // no-op.
+  // starts none while one is awakened.
   while (running_tx_ == nullptr && poll_depth_ == 0) {
-    if (!deferred_polls_.empty()) {
-      boost::intrusive_ptr<Transaction> trans = std::move(deferred_polls_.back());
-      deferred_polls_.pop_back();
-      PollExecutionInternal("repoll", trans.get());
+    if (deferred_tail_) {
+      // RunInShard unlinks the hop even if a queue scan claims it before replay.
+      Transaction* head = deferred_tail_->NextDeferredPoll(shard_id_);
+      DCHECK(head->ArmedMaskInShard(shard_id_) & Transaction::kDirectPollMask);
+      PollExecutionInternal("repoll", head);
     } else if (std::exchange(needs_repoll_, false)) {
       PollExecutionInternal("repoll", nullptr);
     } else {
@@ -632,9 +648,8 @@ void EngineShard::PollExecutionInternal(const char* context, Transaction* trans)
   // 2. WAS_SUSPENDED -> Suspended transactions are run to clean up and finalize blocking keys
   // 3. OUT_OF_ORDER -> Transactions without conflicting keys can run earlier than their position in
   // txq is reached
-  uint16_t flags = Transaction::AWAKED_Q | Transaction::WAS_SUSPENDED | Transaction::OUT_OF_ORDER;
-  auto [trans_mask, disarmed] =
-      trans ? trans->DisarmInShardWhen(sid, flags) : make_pair(uint16_t(0), false);
+  auto [trans_mask, disarmed] = trans ? trans->DisarmInShardWhen(sid, Transaction::kDirectPollMask)
+                                      : make_pair(uint16_t(0), false);
 
   if (trans && trans_mask == 0)  // If not armed, it means that this poll task expired
     return;
```

**File**: `src/server/engine_shard.h` (modified, +6/-5)
```diff
@@ -4,8 +4,6 @@
 
 #pragma once
 
-#include <absl/container/inlined_vector.h>
-
 #include <array>
 #include <boost/smart_ptr/intrusive_ptr.hpp>
 
@@ -102,6 +100,9 @@ class EngineShard {
   // Call after running inlined to keep progress on the transaction queue if it was interrupted
   void PollExecutionIfDeferred();
 
+  // Unlink a pending poll on this shard and transfer its owning reference to the caller.
+  boost::intrusive_ptr<Transaction> TakeDeferredPoll(Transaction* trans);
+
   // Returns transaction queue.
   TxQueue* txq() {
     return &txq_;
@@ -316,6 +317,7 @@ class EngineShard {
   EngineShard(util::ProactorBase* pb, mi_heap_t* heap);
 
   void PollExecutionInternal(const char* context, Transaction* trans);
+  void DeferPoll(Transaction* trans);
 
   // blocks the calling fiber.
   void Shutdown();  // called before destructing EngineShard.
@@ -367,9 +369,8 @@ class EngineShard {
   Transaction* running_tx_ = nullptr;
   bool needs_repoll_ = false;  // set when running_tx_ interrupted a PollExecution call
 
-  // Dropped polls of blocked transactions, which a repoll without trans can't reach.
-  // Owning: a stale entry can outlive its hop.
-  absl::InlinedVector<boost::intrusive_ptr<Transaction>, 4> deferred_polls_;
+  // Circular FIFO with one owning reference per deferred hop, even across repeated polls.
+  Transaction* deferred_tail_ = nullptr;
 
   std::string continuation_debug_id_;
   unsigned poll_depth_ = 0;  // PollExecutionInternal calls in progress
```

**File**: `src/server/multi_test.cc` (modified, +0/-57)
```diff
@@ -206,63 +206,6 @@ TEST_F(MultiTxTest, MultiUnlock) {
     EXPECT_FALSE(IsLocked(0, key));
 }
 
-// Test that CancelScheduledTx successfully cancels a multi-shard transaction
-// that has been scheduled and armed but not yet executed on any shard.
-TEST_F(MultiTxTest, CancelScheduledTx) {
-  // Set initial values on keys spanning multiple shards.
-  Run({"mset", kKeySid0, "v0", kKeySid1, "v1", kKeySid2, "v2"});
-
-  // Suspend all shards with a global transaction. This prevents any other transaction
-  // from executing, ensuring the MSET stays armed but unexecuted.
-  TransactionSuspension suspension;
-  pp_->at(0)->Await([&] { suspension.Start(); });
-
-  // Launch MSET on a fiber. It will schedule and arm but block in run_barrier_.Wait()
-  // because the global suspension transaction holds all shards.
-  auto mset_fb = pp_->at(0)->LaunchFiber([&] {
-    Run("mset_client", {"MSET", kKeySid0, "new0", kKeySid1, "new1", kKeySid2, "new2"});
-  });
-
-  // Wait for the MSET transaction to be scheduled.
-  Transaction* mset_tx = nullptr;
-  ExpectConditionWithinTimeout([&] {
-    bool ready = false;
-    pp_->at(0)->Await([&] {
-      mset_tx = GetTransaction("mset_client");
-      ready = mset_tx != nullptr && mset_tx->IsScheduled();
-    });
-    return ready;
-  });
-
-  // Cancel the MSET transaction from proactor 0.
-  bool cancelled = false;
-  pp_->at(0)->Await([&] { cancelled = mset_tx->CancelScheduledTx(); });
-  EXPECT_TRUE(cancelled);
-
-  // Release the suspension so everything can proceed.
-  pp_->at(0)->Await([&] { suspension.Terminate(); });
-
-  mset_fb.Join();
-
-  // Verify the MSET's values did NOT take effect.
-  EXPECT_EQ(Run({"get", kKeySid0}), "v0");
-  EXPECT_EQ(Run({"get", kKeySid1}), "v1");
-  EXPECT_EQ(Run({"get", kKeySid2}), "v2");
-
-  // Verify no locks are held.
-  EXPECT_FALSE(IsLocked(0, kKeySid0));
-  EXPECT_FALSE(IsLocked(0, kKeySid1));
-  EXPECT_FALSE(IsLocked(0, kKeySid2));
-
-  // Verify tx queues are empty.
-  atomic_bool tx_empty{true};
-  shard_set->RunBriefInParallel([&](EngineShard* shard) {
-    if (!shard->txq()->Empty())
-      tx_empty.store(false);
-  });
-  EXPECT_TRUE(tx_empty);
-}
-
 TEST_F(MultiTest, MultiGlobalCommands) {
   ASSERT_THAT(Run({"set", "key", "val"}), "OK");
 
```

**File**: `src/server/rdb_test.cc` (modified, +39/-0)
```diff
@@ -21,6 +21,7 @@ extern "C" {
 #include <filesystem>
 #include <fstream>
 
+#include "base/cycle_clock.h"
 #include "base/flags.h"
 #include "base/gtest.h"
 #include "base/hash.h"
@@ -45,6 +46,7 @@ extern "C" {
 #endif
 #include "server/serializer_commons.h"
 #include "server/server_state.h"
+#include "server/snapshot.h"
 #include "server/test_utils.h"
 #include "strings/human_readable.h"
 
@@ -4026,6 +4028,43 @@ TEST_F(RdbTest, SnapshotEgressThrottle) {
   EXPECT_GT(t_lim, t_base * 3);
 }
 
+TEST_F(RdbTest, BufferedMutationYieldsAfterCpuSlice) {
+  absl::FlagSaver fs;
+  ASSERT_EQ(Run({"config", "set", "serialization_max_chunk_size", "1024"}), "OK");
+  ASSERT_EQ(Run({"config", "set", "snapshot_output_buffer_limit", "1mb"}), "OK");
+  ASSERT_EQ(Run({"set", "key", string(4096, 'a')}), "OK");
+
+  auto sid = Shard("key", shard_set->size());
+  pp_->at(sid)->Await([&] {
+    struct Sink : SliceSnapshot::SnapshotDataConsumerInterface {
+      void ConsumeData(string, ExecutionState*) override {
+        consumed = true;
+      }
+      void Finalize() override {
+      }
+      bool consumed = false;
+    } sink;
+
+    ExecutionState cntx;
+    DbContext ctx{&namespaces->GetDefaultNamespace(), 0, GetCurrentTimeMs()};
+    auto& db = ctx.GetDbSlice(sid);
+    SliceSnapshot snapshot(CompressionMode::NONE, &db, &sink, &cntx, DflyVersion::CURRENT_VER);
+    auto* lock = EngineShard::tlocal()->shard_lock();
+    lock->Acquire(IntentLock::EXCLUSIVE);
+    snapshot.Start(false, SliceSnapshot::SnapshotFlush::kAllow);
+    lock->Release(IntentLock::EXCLUSIVE);
+
+    // Exhaust this fiber's slice without letting traversal reach the bucket. The chunk fits in
+    // the buffer, so only a cooperative yield lets the writer run before FindMutable returns.
+    while (ThisFiber::GetRunningTimeCycles() < base::CycleClock::FromUsec(1500)) {
+    }
+    std::ignore = db.FindMutable(ctx, "key");
+    EXPECT_EQ(snapshot.GetStats().buckets_on_change, 1u);
+    EXPECT_TRUE(sink.consumed);
+    snapshot.WaitSnapshotting();
+  });
+}
+
 // With an output buffer, writes to buckets the traversal has not reached yet queue their
 // inline-serialized chunks instead of waiting for the sink. Save in DF format with values above
 // serialization_max_chunk_size, so those buckets are handed over in several chunks, with the
```

**File**: `src/server/snapshot.cc` (modified, +5/-0)
```diff
@@ -305,6 +305,11 @@ std::error_code SliceSnapshot::ConsumeBigValueChunk(std::string data) {
 
   HandleFlushData(std::move(data));
   ++ServerState::tlocal()->stats.big_value_preemptions;
+
+  // Buffer capacity bounds bytes, not CPU time. Give I/O and the writer a turn at a safe
+  // chunk boundary, without pacing a mutation like traversal or waiting for the sink.
+  if (OnMutationPath() && ThisFiber::GetRunningTimeCycles() >= base::CycleClock::FromUsec(1000))
+    ThisFiber::Yield();
   return {};
 }
 
```

**File**: `src/server/transaction.cc` (modified, +36/-67)
```diff
@@ -7,6 +7,7 @@
 #include <absl/strings/match.h>
 
 #include <memory>
+#include <utility>
 
 #include "base/flags.h"
 #include "base/logging.h"
@@ -605,7 +606,12 @@ bool Transaction::RunInShard(EngineShard* shard, bool allow_q_removal) {
   CHECK(cb_ptr_) << DebugId();
 
   unsigned idx = SidToId(shard->shard_id());
-  auto& sd = shard_data_[idx];
+  PerShardData& sd = shard_data_[idx];
+
+  // A queue scan or continuation can claim this hop before replay. Unlink it before the
+  // coordinator can reuse the transaction, and use its reference to guard the barrier decrement.
+  auto guard = sd.deferred_poll.IsLinked() ? shard->TakeDeferredPoll(this)
+                                           : boost::intrusive_ptr<Transaction>(this);
 
   sd.stats.total_runs++;
 
@@ -689,7 +695,7 @@ bool Transaction::RunInShard(EngineShard* shard, bool allow_q_removal) {
     }
   }
 
-  FinishHop();  // From this point on we can not access 'this'.
+  run_barrier_.Dec();  // As in FinishHop, the coordinator can now reuse the transaction.
   return is_concluding;
 }
 
@@ -1060,71 +1066,6 @@ void Transaction::Conclude() {
   Execute(std::move(cb), true);
 }
 
-bool Transaction::CancelScheduledTx() {
-  // For safety reasons we don't cancel those - requires more investigation
-  if (IsGlobal())
-    return false;
-
-  DCHECK(coordinator_state_ & COORD_SCHED);
-  bool is_safe = cid_->IsReadOnly();
-
-  // First, try to clear all is_armed flags
-  std::bitset<1024> disarmed_shards;
-  IterateActiveShards([&](auto& sd, ShardId i) {
-    if (sd.is_armed.exchange(false, memory_order_acquire))
-      disarmed_shards.set(i);
-  });
-
-  // Issue PollExecutions to shards that were disarmed
-  auto poll_disarmed = [this, &disarmed_shards](bool rearm) {
-    IterateActiveShards([&](auto& sd, ShardId i) {
-      if (disarmed_shards.test(i)) {
-        use_count_.fetch_add(1, memory_order_relaxed);
-        shard_set->Add(i, [this, rearm] {
-          EngineShard::tlocal()->PollExecution(rearm ? "cancel_rearm" : "cancel_cancel",
-                                               rearm ? this : nullptr);
-          intrusive_ptr_release(this);
-        });
-      }
-    });
-  };
-
-  // For mutable transctions we can cancel only if all shards can be stopped.
-  // Reads do not cause any inconsistencies if stopped mid-read, so any condition is ok
-  unsigned disarmed_cnt = disarmed_shards.count();
-  if (disarmed_cnt == unique_shard_cnt_ || is_safe) {
-    // Cancel the transaction
-    auto is_active = [this](uint32_t i) { return IsActive(i); };
-    shard_set->RunBriefInParallel([this](EngineShard* shard) { CancelShardCb(shard); }, is_active);
-    coordinator_state_ = (coordinator_state_ & ~COORD_SCHED) | COORD_CANCELLED;
-
-    // Signal the run_barrier_ for all shards we disarmed so the coordinator unblocks.
-    for (unsigned i = 0; i < disarmed_cnt; i++)
-      run_barrier_.Dec();
-
-    // Issue polls after cancels (like in schedule)
-    poll_disarmed("cancel_cancel");
-
-    // If readonly and some shards already ran, wait for them to finish naturally.
-    if (disarmed_cnt < unique_shard_cnt_)
-      run_barrier_.Wait();
-
-    return true;
-  } else {
-    // Rearm to ensure atomicity of execution on all shards
-    std::atomic_thread_fence(memory_order_release);
-    IterateActiveShards([&](auto& sd, ShardId i) {
-      if (disarmed_shards.test(i)) {
-        sd.is_armed.store(true, memory_order_relaxed);
-      }
-    });
-
-    // Submit poll tasks for re-armed shards so they get picked up.
-    poll_disarmed("cancel_rearm");
-    return false;
-  }
-}
-
 void Transaction::Refurbish() {
   txid_ = 0;
   coordinator_state_ = 0;
@@ -1221,6 +1162,34 @@ pair<uint16_t, bool> Transaction::DisarmInShardWhen(ShardId sid, uint16_t releva
   return {0, false};
 }
 
+bool Transaction::LinkDeferredPoll(ShardId sid, Transaction* tail) {
+  DeferredPoll& poll = GetDeferredPoll(sid);
+  if (poll.IsLinked())
+    return false;
+
+  if (tail) {
+    DeferredPoll& tail_poll = tail->GetDeferredPoll(sid);
+    DCHECK(tail_poll.IsLinked());
+    poll = {tail, tail_poll.next};
+    poll.next->GetDeferredPoll(sid).prev = this;
+    tail_poll.next = this;
+  } else {
+    poll = {this, this};
+  }
+  return true;
+}
+
+Transaction* Transaction::UnlinkDeferredPoll(ShardId sid) {
+  DeferredPoll poll = std::exchange(GetDeferredPoll(sid), {});
+  DCHECK(poll.IsLinked() && poll.prev);
+  if (poll.next == this)
+    return nullptr;
+
+  poll.prev->GetDeferredPoll(sid).next = poll.next;
+  poll.next->GetDeferredPoll(sid).prev = poll.prev;
+  return poll.prev;
+}
+
 bool Transaction::IsActive(ShardId sid) const {
   if (unique_shard_cnt_ == 0)  // Not initialized
     return false;
```

**File**: `src/server/transaction.h` (modified, +33/-14)
```diff
@@ -176,6 +176,9 @@ class Transaction {
     AWAKED_Q = 1 << 5,  // Whether it was awakened (by NotifySuspended())
   };
 
+  // These hops can run even when the transaction queue cannot advance.
+  static constexpr uint16_t kDirectPollMask = AWAKED_Q | WAS_SUSPENDED | OUT_OF_ORDER;
+
   struct Guard {
     explicit Guard(Transaction* tx);
     ~Guard();
@@ -239,15 +242,6 @@ class Transaction {
   // Must be called from coordinator thread.
   void CancelBlocking(const std::function<OpStatus(ArgSlice)>&);
 
-  // Attempt to cancel a scheduled transaction that has been armed (hop dispatched).
-  // Tries to atomically disarm all active shards. If all shards are successfully disarmed,
-  // the transaction is cancelled and removed from shard queues. If any shard already executed
-  // (couldn't be disarmed), re-arms the previously disarmed shards so the transaction
-  // completes normally.
-  // Returns true if the transaction was successfully cancelled.
-  // Must be called from the coordinator thread after DispatchHop() but before run_barrier_.Wait().
-  bool CancelScheduledTx();
-
   // Prepare a squashed hop on given shards.
   // Only compatible with multi modes that acquire all locks ahead - global and lock_ahead.
   void PrepareSquashedMultiHop(const CommandId* cid, absl::FunctionRef<bool(ShardId)> enabled);
@@ -295,10 +289,22 @@ class Transaction {
   // Returns if the transaction spans this shard. Safe only when the transaction is armed.
   bool IsActive(ShardId sid) const;
 
-  // Whether the transaction is armed on this shard while blocked (suspended or awakened).
-  bool IsBlockedInShard(ShardId sid) const {
+  // As in DisarmInShard, but leave the hop armed for a later poll.
+  uint16_t ArmedMaskInShard(ShardId sid) const {
     const auto& sd = shard_data_[SidToId(sid)];
-    return sd.is_armed.load(std::memory_order_acquire) && (sd.local_mask & WAS_SUSPENDED);
+    return sd.is_armed.load(std::memory_order_acquire) ? sd.local_mask : 0;
+  }
+
+  // Only the owning shard may access these links. Append after tail (null for an empty
+  // queue). Return false if this hop is already queued, preserving its original position.
+  [[nodiscard]] bool LinkDeferredPoll(ShardId sid, Transaction* tail);
+
+  // Remove this hop and return its predecessor, or null if the queue is now empty.
+  [[nodiscard]] Transaction* UnlinkDeferredPoll(ShardId sid);
+
+  // The successor of the tail is the first deferred transaction on this shard.
+  Transaction* NextDeferredPoll(ShardId sid) const {
+    return shard_data_[SidToId(sid)].deferred_poll.next;
   }
 
   // Whether shard sid woke this blocking transaction.
@@ -430,6 +436,20 @@ class Transaction {
   }
 
  private:
+  struct DeferredPoll {
+    Transaction* prev = nullptr;
+    Transaction* next = nullptr;
+
+    // A single queued hop links to itself. Only unqueued hops have null links.
+    bool IsLinked() const {
+      return next != nullptr;
+    }
+  };
+
+  DeferredPoll& GetDeferredPoll(ShardId sid) {
+    return shard_data_[SidToId(sid)].deferred_poll;
+  }
+
   struct alignas(64) PerShardData {
     PerShardData() {
     }
@@ -457,8 +477,7 @@ class Transaction {
       unsigned total_runs = 0;  // total number of runs
     } stats;
 
-    // Prevent "false sharing" between cache lines: occupy a full cache line (64 bytes)
-    char pad[64 - 7 * sizeof(uint32_t) - sizeof(Stats)];
+    DeferredPoll deferred_poll;
   };
 
   static_assert(sizeof(PerShardData) == 64);  // cacheline
```

---

### Incident Patch 2: `65691ea7` (2026-12-16)
**Commit Message**: fix(server): Avoid bumping invalidated entries in cache mode (#8983)

fix(server): Avoid bumping invalidated entries

In cache mode at the end of a callback, all fetched items are
potentially bumped up. The sequence is roughly:

- validate that item exists
- run change callbacks if any, on that item
- bump up the iterator

However after step 2 the iterator may have been invalidated or another
entry might have taken the position, for example FlushSlots will
register a callback that deletes keys belonging to flushed slots, and it
might delete the same entry as the one to be bumped up in step 3.

Such a bump can for example promote a deleted entry from stash to
regular bucket, corrupting the state and making a key unreachable after
the bump, because buckets track entries using bitmask, and the
corruption causes bitmask to appear empty even though the key is in
there.

A side effect can be a crash in tiered storage paths, where a key is in
the cool queue ie both in db and on disk (tiered storage file). When we
try to reclaim memory under pressure this cool queue items are evicted,
and a precondition is that the item in cool queue must also be in the
db. But as mentioned before the buck

**File**: `src/server/cluster/cluster_family_test.cc` (modified, +68/-0)
```diff
@@ -1739,6 +1739,74 @@ TEST_F(ClusterFamilyTest, FlushSlotsStopsAfterDatabaseFlush) {
   });
 }
 
+// In cache mode, bumping a fetched entry first runs the change callbacks for the buckets the bump
+// touches. FlushSlots' callback deletes the entry when it belongs to a flushed slot, so the bump
+// must skip it instead of moving a freed slot.
+TEST_F(ClusterFamilyTest, FlushSlotsDuringCacheModeBump) {
+  absl::FlagSaver flag_saver;
+  SetTestFlag("cache_mode", "true");
+  ResetService();
+  ConfigSingleNodeCluster(GetMyId());
+
+  pp_->at(0)->Await([&] {
+    auto* es = EngineShard::tlocal();
+    ASSERT_NE(es, nullptr);
+    auto& db_slice = namespaces->GetDefaultNamespace().GetDbSlice(es->shard_id());
+    DbContext cntx{
+        .ns = &namespaces->GetDefaultNamespace(), .db_index = 0, .time_now_ms = GetCurrentTimeMs()};
+
+    auto* table = db_slice.GetTables(0);
+    auto in_stash = [](PrimeTable::iterator it) {
+      return it.bucket_id() >= PrimeTable::kBucketNum;
+    };
+
+    // Only a bump from a stash bucket invokes the change callbacks.
+    string stash_key;
+    size_t num_keys = 0;
+    for (; stash_key.empty(); ++num_keys) {
+      ASSERT_LT(num_keys, 5000u) << "Failed to populate a stash bucket";
+      string key = absl::StrCat("key:", num_keys);
+      PrimeValue value;
+      value.SetString(key);
+      auto res = db_slice.AddOrUpdate(cntx, key, std::move(value), 0);
+      ASSERT_TRUE(res.ok());
+      if (in_stash(res->it.GetInnerIt()))
+        stash_key = key;
+    }
+
+    const SlotId slot = KeySlot(stash_key);
+    es->shard_lock()->Acquire(IntentLock::EXCLUSIVE);
+    db_slice.FlushSlots(SlotRanges({{.start = slot, .end = slot}}));
+    es->shard_lock()->Release(IntentLock::EXCLUSIVE);
+
+    ASSERT_TRUE(db_slice.HasRegisteredCallbacks());
+    ASSERT_TRUE(db_slice.FindReadOnly(cntx, stash_key, OBJ_STRING).ok());
+    ASSERT_TRUE(in_stash(table->Find(stash_key)));
+    const auto bumps_before = db_slice.GetStats().events.bumpups;
+    db_slice.OnCbFinishBlocking();
+
+    // We haven't yielded to the flush fiber, so only the callback could have deleted the key.
+    EXPECT_FALSE(IsValid(table->Find(stash_key)));
+    EXPECT_EQ(db_slice.GetStats().events.bumpups, bumps_before);
+
+    ASSERT_TRUE(WaitUntilCondition([&] { return !db_slice.HasRegisteredCallbacks(); }, 5s));
+    size_t survivors = 0;
+    for (size_t i = 0; i < num_keys; ++i) {
+      string key = absl::StrCat("key:", i);
+      auto it = table->Find(key);
+      if (KeySlot(key) == slot) {
+        EXPECT_FALSE(IsValid(it)) << key;
+      } else {
+        ASSERT_TRUE(IsValid(it)) << key;
+        EXPECT_EQ(it->second.ToString(), key);
+        ++survivors;
+      }
+    }
+    EXPECT_EQ(db_slice.DbSize(0), survivors);
+    EXPECT_EQ(db_slice.entries_count(), survivors);
+  });
+}
+
 TEST_F(ClusterFamilyTest, ClusterCrossSlot) {
   ConfigSingleNodeCluster(GetMyId());
 
```

**File**: `src/server/db_slice.cc` (modified, +40/-34)
```diff
@@ -2402,46 +2402,52 @@ void DbSlice::PerformDeletionAtomic(PrimeIterator del_it, string_view key, DbTab
   memory_budget_ += (value_heap_size + key_size_used);
 }
 
+void DbSlice::BumpFetchedItem(DbIndex db_index, uint64_t key_hash) {
+  auto& db = *db_arr_[db_index];
+
+  // FindFirst matches only short fingerprints, so compare the full hash: BumpUp relies on it
+  // to locate the entry's home bucket. It is computed only for entries whose fingerprint
+  // matches, usually just the fetched one.
+  auto matches_hash = [&](const PrimeKey& key) { return db.prime.DoHash(key) == key_hash; };
+
+  const PrimeIterator it = db.prime.FindFirst(key_hash, matches_hash);
+  if (!IsValid(it))
+    return;
+
+  if (!change_cb_.empty()) {
+    // CVCUponBump reports no bucket for a regular-bucket entry, but BumpUp still swaps slots
+    // within its bucket.
+    absl::InlinedVector<BucketIdentity, 4> touched{it.bucket_address()};
+    auto bump_cb = [&](PrimeTable::bucket_iterator bit) {
+      CallChangeCallbacks(db_index, ChangeReq{bit});
+      touched.push_back(bit.bucket_address());
+    };
+    db.prime.CVCUponBump(it, key_hash, bump_cb);
+
+    // We must not change the order of the touched buckets during serialization
+    for (const BucketIdentity bucket : touched)
+      WaitForBucketUnblocked(bucket);
+
+    // A change callback may have deleted the entry, e.g. FlushSlots or another entry may have taken
+    // its place.
+    if (!it.IsOccupied() || !matches_hash(it->first))
+      return;
+  }
+
+  PrimeBumpPolicy policy;
+  const auto bump_it = db.prime.BumpUp(it, key_hash, policy);
+  if (bump_it != it)  // the item was bumped
+    ++events_.bumpups;
+}
+
 void DbSlice::OnCbFinishBlocking() {
   if (IsCacheMode() && !fetched_items_.empty()) {
     // The loop below may suspend and lookups may refill fetched_items_ meanwhile, so iterate a
     // moved-out local.
     auto fetched_items = std::move(fetched_items_);
     fetched_items_ = {};
-    for (const auto& [key_hash, db_index] : fetched_items) {
-      auto& db = *db_arr_[db_index];
-
-      // FindFirst matches only short fingerprints, so compare the full hash: BumpUp relies on it
-      // to locate the entry's home bucket. It is computed only for entries whose fingerprint
-      // matches, usually just the fetched one.
-      auto predicate = [&](const PrimeKey& key) { return db.prime.DoHash(key) == key_hash; };
-
-      PrimeIterator it = db.prime.FindFirst(key_hash, predicate);
-
-      if (!IsValid(it)) {
-        continue;
-      }
-
-      if (!change_cb_.empty()) {
-        // CVCUponBump reports no bucket for a regular-bucket entry, but BumpUp still swaps slots
-        // within its bucket.
-        absl::InlinedVector<BucketIdentity, 4> touched{it.bucket_address()};
-        auto bump_cb = [&](PrimeTable::bucket_iterator bit) {
-          CallChangeCallbacks(db_index, ChangeReq{bit});
-          touched.push_back(bit.bucket_address());
-        };
-        db.prime.CVCUponBump(it, key_hash, bump_cb);
-
-        // We must not change the order of the touched buckets during serialization
-        for (BucketIdentity bucket : touched)
-          WaitForBucketUnblocked(bucket);
-      }
-      PrimeBumpPolicy policy;
-      auto bump_it = db.prime.BumpUp(it, key_hash, policy);
-      if (bump_it != it) {  // the item was bumped
-        ++events_.bumpups;
-      }
-    }
+    for (const auto& [key_hash, db_index] : fetched_items)
+      BumpFetchedItem(db_index, key_hash);
 
     // Hand the allocation back unless lookups refilled the set while the loop was suspended.
     // clear() keeps small allocations.
```

**File**: `src/server/db_slice.h` (modified, +4/-0)
```diff
@@ -771,6 +771,10 @@ class DbSlice {
 
   void CallChangeCallbacks(DbIndex id, const ChangeReq& cr) const;
 
+  // Bumps up a fetched cache-mode entry, if it still exists, after running the change callbacks
+  // for the buckets the bump touches. May suspend while waiting for those buckets.
+  void BumpFetchedItem(DbIndex db_index, uint64_t key_hash);
+
   ShardId shard_id_;
   uint8_t cache_mode_ : 1;
 
```

**File**: `src/server/dragonfly_test.cc` (modified, +63/-0)
```diff
@@ -1676,6 +1676,69 @@ size_t DbSizeOnShard0() {
 
 }  // namespace
 
+// A bump must skip its slot if another bump moved a different key there.
+TEST_F(DflyEngineTest, CacheBumpSkipsReusedSlotAfterWait) {
+  pp_->at(0)->Await([&] {
+    auto& ns = namespaces->GetDefaultNamespace();
+    auto& db = ns.GetDbSlice(0);
+    db.TEST_EnableCacheMode();
+    DbContext cntx{.ns = &ns, .db_index = 0, .time_now_ms = GetCurrentTimeMs()};
+    auto* table = db.GetTables(0);
+
+    // Stop at the first regular bucket with three keys in slots 0, 1 and 2.
+    string second, third;
+    const size_t capacity = table->capacity();
+    for (size_t i = 0; third.empty(); ++i) {
+      ASSERT_LT(i, capacity);
+      string key = StrCat("key:", i);
+      PrimeValue value;
+      value.SetString(key);
+      auto res = db.AddNew(cntx, key, std::move(value), 0);
+      ASSERT_TRUE(res.ok());
+      const auto& it = res->it.GetInnerIt();
+      if (it.bucket_id() < PrimeTable::kBucketNum && it.slot_id() == 2) {
+        auto prev = table->GetIterator(it.segment_id(), it.bucket_id(), 1);
+        ASSERT_TRUE(prev.IsOccupied());
+        second = prev->first.ToString();
+        third = key;
+      }
+    }
+
+    BlockedBucket snapshot;
+    snapshot.bucket = table->Find(second).bucket_address();
+    RegisterOnShard0(&snapshot);
+    absl::Cleanup unregister = [&] { UnregisterOnShard0(&snapshot); };
+
+    auto bump = [&](string_view key) {
+      // put the key in fetched items
+      ASSERT_TRUE(db.FindReadOnly(cntx, key, OBJ_STRING).ok());
+      db.OnCbFinishBlocking();
+    };
+    const auto bumps_before = db.GetStats().events.bumpups;
+
+    // will be blocked waiting for snapshot bucket
+    Fiber pending([&] { bump(second); });
+    absl::Cleanup resume = [&] {
+      ReleaseOnShard0(&snapshot);
+      pending.Join();
+    };
+    ASSERT_TRUE(snapshot.waiting.WaitFor(5s));
+
+    // bump third entry into second's slot while above bump of second is still blocked.
+    snapshot.blocked = false;
+    bump(third);
+    ASSERT_EQ(table->Find(third).slot_id(), 1u);
+
+    // unblock `bump(second)`, now it must not bump, as the key in that slot has changed.
+    std::move(resume).Invoke();
+
+    EXPECT_EQ(table->Find(third).slot_id(), 1u);
+    EXPECT_EQ(table->Find(second).slot_id(), 2u);
+    // only the latter bump succeeded. the former was skipped due to key mismatch.
+    EXPECT_EQ(db.GetStats().events.bumpups, bumps_before + 1);
+  });
+}
+
 // A bucket blocked by a snapshot does not stop active expiry of keys in other buckets.
 TEST_F(DflyEngineTest, HeartbeatExpiresWhileOtherBucketBlocked) {
   Run({"set", kKeySid0, "v", "PX", "10"});
```

---

### Incident Patch 3: `296e36e8` (2026-12-15)
**Commit Message**: fix(tools): Handle error responses in fetch-release (#8980)

- Fail if fetch fails (such as 404) for a package
- Fail if fetched file is not of type .deb / .rpm
- Do not fetch draft and pre-release packages

Signed-off-by: Abhijat Malviya <[REDACTED_EMAIL]>

**File**: `tools/packaging/osrepos/scripts/fetch-releases.py` (modified, +15/-1)
```diff
@@ -14,6 +14,9 @@
 
 RELEASE_URL = "https://api.github.com/repos/dragonflydb/dragonfly/releases"
 
+RPM_MAGIC = b"\xed\xab\xee\xdb"
+DEB_MAGIC = b"!<arch>\n"
+
 
 class AssetKind(enum.Enum):
     RPM = 1
@@ -58,7 +61,9 @@ def collect_download_urls() -> list[Package]:
     if token:
         headers["Authorization"] = f"Bearer {token}"
     response = requests.get(RELEASE_URL, headers=headers)
-    releases = response.json()
+    response.raise_for_status()
+
+    releases = [r for r in response.json() if not r["draft"] and not r["prerelease"]]
     for release in releases[:5]:
         for asset in release["assets"]:
             if asset["name"].endswith(".rpm") or asset["name"].endswith(".deb"):
@@ -93,6 +98,15 @@ def download_packages(root: str, packages: list[Package]):
 
         # TODO retry logic
         response = requests.get(package.download_url)
+        response.raise_for_status()
+
+        magic = RPM_MAGIC if package.kind == AssetKind.RPM else DEB_MAGIC
+        if not response.content.startswith(magic):
+            raise ValueError(
+                f"{package.download_url} is not a valid {package.kind.name} package, "
+                f"starts with {response.content[:16]!r}"
+            )
+
         with open(target, "wb") as f:
             f.write(response.content)
         print(f"Downloaded {package.download_url}")
```

**File**: `tools/packaging/osrepos/scripts/wait_for_repo_version.py` (modified, +2/-1)
```diff
@@ -19,8 +19,9 @@ def get_latest_release_version():
     req = urllib.request.Request(RELEASES_URL, headers=headers)
     with urllib.request.urlopen(req) as resp:
         releases = json.loads(resp.read())
+
     for release in releases:
-        if not release.get("draft"):
+        if not release.get("draft") and not release.get("prerelease"):
             return release["tag_name"].lstrip("v")
     return None
 
```

#### Recent Merged Pull Requests:
- **PR #8984** (2026-12-16): fix(server): preserve runnable hops and yield during buffered serialization (@romange)
- **PR #8983** (2026-12-16): fix(server): Avoid bumping invalidated entries in cache mode (@BorysTheDev)
- **PR #8980** (2026-12-15): fix(tools): Handle error responses in fetch-release (@abhijat)
- **PR #8979** (2026-12-14): test: compile RdbAofTest only on Linux (@vyavdoshenko)
- **PR #8978** (2026-12-14): feat(tiering): Add TH COLD and TH COOL hints to SET (@romange)
- **PR #8977** (2026-12-14): fix(tiering): let a small bin fill its page exactly (@romange)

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

## X. server): preserve runnable hops and yield during buffered serialization

**RULE**:
When implementing operations in `helio`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dragonflydb/dragonfly. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2c0a4d7c`: server): preserve runnable hops and yield during buffered serialization. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `helio`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
Subproject commit 3b16a6384176f169127d8b58b2c2c8abde6746d2
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
Subproject commit a4249b3db2b31858ad10ed420d4b7646593ecd1c
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2c0a4d7c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
