# Domain I — Content & Information Intelligence: Content & Information Intelligence: alibaba-zvec-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "alibaba-zvec-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T16:36:53.628Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-alibaba-zvec-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alibaba-zvec-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T16:36:53.628Z`  
> **Learning ID**: `LEARN-EVO-alibaba-zvec-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from alibaba-zvec-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/alibaba-zvec-learnings.md`  
> **Source**: github ([https://github.com/alibaba/zvec](https://github.com/alibaba/zvec))  
> **Source Version**: `3a748b9a`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T16:35:28.917Z  
> **Learning ID**: `learn-github-alibaba-zvec`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): alibaba/zvec

> **Canonical Artifact**: `07_PROJECT_LEARNING/alibaba-zvec-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/alibaba/zvec](https://github.com/alibaba/zvec))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-11T16:35:28.912Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `alibaba/zvec`
- **Description**: A lightweight, lightning-fast, in-process vector database
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 16339 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `python/zvec/tool/util.py`
```
# Copyright 2025-present the zvec project
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
from __future__ import annotations

import importlib
from typing import Any, Optional


def require_module(module: str, mitigation: Optional[str] = None) -> Any:
    """Import a Python module and raise a user-friendly error if it is not available.

    This utility helps provide actionable error messages when optional dependencies
    are missing. It attempts to import the given module and, on failure, suggests
    a `pip install` command based on either the module name or an optional
    mitigation package name.

    Args:
        module (str): The full module name to import (e.g., ``"numpy"``, ``"pandas.io.parquet"``).
        mitigation (Optional[str], optional): The package name to suggest for installation
            if the import fails. If not provided, the top-level package of `module`
            will be used (e.g., ``"pandas"`` for ``"pandas.io.parquet"``).

    Returns:
        Any: The imported module object.

    Raises:
        ImportError: If the module cannot be imported, with a clear installation hint.

    Examples:
        >>> import zvec
        >>> np = zvec.require_module("numpy")
        >>> pq = zvec.require_module("pyarrow.parquet", mitigation="pyarrow")

    Note:
        This function is intended for lazy-loading optional dependencies
        with helpful error messages, not for core dependencies.
    """
    try:
        return importlib.import_module(module)
    except ImportError as e:
        package = mitigation or module
        msg = f"Required package '{package}' is not installed. "
        if "." in module:
            top_level = module.split(".", maxsplit=1)[0]
            msg += f"Module '{module}' is part of '{top_level}', "
            if mitigation:
                msg += f"please pip install '{mitigation}'."
            else:
                msg += f"please pip install '{top_level}'."
        else:
            msg += f"Please pip install '{package}'."
        raise ImportError(msg) from e

```

### Core Architecture Module: `src/ailego/utility/bit_string_helper.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <vector>
#include <zvec/ailego/internal/platform.h>

namespace zvec {

namespace ailego {

class BitStringWriter {
 public:
  BitStringWriter(uint8_t *buffer, size_t buffer_size)
      : buffer_(buffer), buffer_size_(buffer_size), offset_(0) {
    ::memset(buffer_, 0, buffer_size_);
  }

  bool write(uint64_t data, int nbit) {
    if (buffer_size_ * 8 < nbit + offset_) {
      return false;
    }

    int bits_remain = 8 - (offset_ & 7);

    if (nbit <= bits_remain) {
      buffer_[offset_ >> 3] |= data << (offset_ & 7);
      offset_ += nbit;
    } else {
      size_t j = offset_ >> 3;
      buffer_[j++] |= data << (offset_ & 7);
      offset_ += nbit;
      data >>= bits_remain;
      while (data != 0) {
        buffer_[j++] |= data;
        data >>= 8;
      }
    }

    return true;
  }

  size_t offset() {
    return offset_;
  }

 private:
  uint8_t *buffer_;
  size_t buffer_size_;
  size_t offset_;
};

class BitStringReader {
 public:
  BitStringReader(const uint8_t *buffer, size_t buffer_size)
      : buffer_(buffer), buffer_size_(buffer_size), offset_(0) {}

  bool read(uint64_t &data, int nbit) {
    if (buffer_size_ * 8 < nbit + offset_) {
      return false;
    }

    int bits_remain = 8 - (offset_ & 7);

    uint64_t result = buffer_[offset_ >> 3] >> (offset_ & 7);
    if (nbit <= bits_remain) {
      result &= (1 << nbit) - 1;
      offset_ += nbit;

      data = result;
    } else {
      int temp = bits_remain;
      size_t i = (offset_ >> 3) + 1;
      offset_ += nbit;
      nbit -= bits_remain;

      while (nbit > 8) {
        result |= ((uint64_t)buffer_[i++]) << temp;
        temp += 8;
        nbit -= 8;
      }

      uint64_t last_byte = buffer_[i];

      last_byte &= (1 << nbit) - 1;
      result |= last_byte << temp;

      data = result;
    }

    return true;
  }

  size_t offset() {
    return offset_;
  }

 private:
  const uint8_t *buffer_;
  size_t buffer_size_;
  size_t offset_;
};

}  // namespace ailego

}  // namespace zvec

```

### Core Architecture Module: `src/ailego/utility/bitset_helper.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <vector>
#include <zvec/ailego/internal/platform.h>

namespace zvec {

namespace ailego {

/*! Bitset Helper
 */
class BitsetHelper {
 public:
  //! Constructor
  BitsetHelper() = default;

  //! Constructor
  BitsetHelper(void *buf, size_t len)
      : array_(reinterpret_cast<uint32_t *>(buf)),
        size_(len / sizeof(uint32_t)) {}

  //! Mount a buffer as bitset
  void mount(void *buf, size_t len) {
    array_ = reinterpret_cast<uint32_t *>(buf);
    size_ = len / sizeof(uint32_t);
  }

  //! Umount the buffer
  void umount() {
    array_ = nullptr;
    size_ = 0u;
  }

  // ！Clear the bitset
  void clear() {
    memset(array_, 0, sizeof(uint32_t) * size_);
  }

  //! Test a bit in bitset
  bool test(size_t num) const {
    ailego_assert_with((size_ << 5) > num, "overflow argument");
    return ((array_[num >> 5] & (1u << (num & 0x1f))) != 0);
  }

  //! Set a bit in bitset
  void set(size_t num) {
    ailego_assert_with((size_ << 5) > num, "overflow argument");
    uint32_t mask = (1u << (num & 0x1f));
    array_[num >> 5] |= mask;
  }

  //! Reset a bit in bitset
  void reset(size_t num) {
    ailego_assert_with((size_ << 5) > num, "overflow argument");
    uint32_t mask = (1u << (num & 0x1f));
    array_[num >> 5] &= ~mask;
  }

  //! Toggle a bit in bitset
  void flip(size_t num) {
    ailego_assert_with((size_ << 5) > num, "overflow argument");
    uint32_t mask = (1u << (num & 0x1f));
    array_[num >> 5] ^= mask;
  }

  //! Extract the bitset to an array
  void extract(size_t base, std::vector<size_t> *out) const {
    const uint32_t *iter = array_;
    const uint32_t *last = array_ + size_;

    for (; iter != last; ++iter) {
      uint32_t w = *iter;

      while (w != 0) {
        uint32_t c = ailego_ctz32(w);
        w &= ~(1u << c);
        out->push_back(base + c);
      }
      base += 32u;
    }
  }

  //! Extract the bitset to an array
  void extract(std::vector<size_t> *out) const {
    this->extract(0, out);
  }

  //! Check if all bits are set to true
  bool test_all() const;

  //! Check if any bits are set to true
  bool test_any() const;

  //! Check if none of the bits are set to true
  bool test_none() const;

  //! Compute the cardinality of a bitset
  size_t cardinality() const;

  //! Calculate the size of buffer if it contains N bits
  static size_t BufferSize(size_t n) {
    return (((n + 0x1f) >> 5) << 2);
  }

  //! Calculate the count of bits can be contained
  static size_t BitsCount(size_t len) {
    return ((len >> 2) << 2);
  }

  //! Check if all bits are set to true
  static bool TestAll(const uint32_t *arr, size_t size);

  //! Check if cube bits are set to true
  static bool TestAny(const uint32_t *arr, size_t size);

  //! Check if none of the bits are set to true
  static bool TestNone(const uint32_t *arr, size_t size);

  //! Compute the AND cardinality between two bitsets
  static size_t BitwiseAndCardinality(const uint32_t *lhs, const uint32_t *rhs,
                                      size_t size);

  //! Compute the OR cardinality between two bitsets
  static size_t BitwiseOrCardinality(const uint32_t *lhs, const uint32_t *rhs,
                                     size_t size);

  //! Compute the ANDNOT cardinality between two bitsets
  static size_t BitwiseAndnotCardinality(const uint32_t *lhs,
                                         const uint32_t *rhs, size_t size);

  //! Compute the XOR cardinality between two bitsets
  static size_t BitwiseXorCardinality(const uint32_t *lhs, const uint32_t *rhs,
                                      size_t size);

  //! Compute the cardinality of a bitset
  static size_t Cardinality(const uint32_t *arr, size_t size);

  //! Perform binary AND
  static void BitwiseAnd(uint32_t *lhs, const uint32_t *rhs, size_t size);

  //! Perform binary AND_NOT
  static void BitwiseAndnot(uint32_t *lhs, const uint32_t *rhs, size_t size);

  //! Perform binary OR
  static void BitwiseOr(uint32_t *lhs, const uint32_t *rhs, size_t size);

  //! Perform binary XOR
  static void BitwiseXor(uint32_t *lhs, const uint32_t *rhs, size_t size);

  //! Perform binary NOT
  static void BitwiseNot(uint32_t *arr, size_t size);

 private:
  uint32_t *array_{nullptr};
  size_t size_{0u};
};

}  // namespace ailego

}  // namespace zvec

```

### Core Architecture Module: `src/ailego/utility/concurrency_helper.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <cstdint>

namespace zvec {
namespace ailego {

class ConcurrencyHelper {
 public:
  ConcurrencyHelper();

  //! get hardware concurrency from either vm or container
  static uint32_t container_aware_concurrency();

 private:
  uint32_t concurrency_{0};
};

}  // namespace ailego
}  // namespace zvec
```

### Core Architecture Module: `src/ailego/utility/dl_helper.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <string>
#include <zvec/ailego/internal/platform.h>

namespace zvec {
namespace ailego {

/*! Dynamic Library Helper
 */
struct DLHelper {
  //! Load library from path
  static void *Load(const char *path, std::string *err);

  //! Unload a library
  static void Unload(void *handle);

  //! Retrieve a symbol from a library handle
  static void *Symbol(void *handle, const char *symbol);

  //! Load library from path
  static void *Load(const std::string &path, std::string *err) {
    return DLHelper::Load(path.c_str(), err);
  }

  //! Retrieve a symbol from a library handle
  static void *Symbol(void *handle, const std::string &symbol) {
    return DLHelper::Symbol(handle, symbol.c_str());
  }
};

}  // namespace ailego
}  // namespace zvec

```

### Core Architecture Module: `src/ailego/utility/math_helper.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <array>
#include <cmath>
#include <limits>
#include <type_traits>
#include <zvec/ailego/utility/float_helper.h>
namespace zvec {
namespace ailego {

/*! Math Helper
 */
struct MathHelper {
  //! Calculate the absolute value
  template <typename T, typename R = float>
  static inline auto Absolute(const T &x) ->
      typename std::enable_if<std::is_arithmetic<T>::value, R>::type {
    return static_cast<R>(std::abs(x));
  }

  //! Calculate the absolute value
  template <typename R = float>
  static inline R Absolute(const Float16 &x) {
    return static_cast<R>(Float16::Absolute(x));
  }

  //! Calculate the absolute difference
  template <typename T, typename R = float>
  static inline auto AbsoluteDifference(const T &x, const T &y) ->
      typename std::enable_if<std::is_integral<T>::value, R>::type {
    auto m = ((x ^ y) & -(x < y));
    auto d =
        static_cast<typename std::make_unsigned<T>::type>((x ^ m) - (y ^ m));
    return static_cast<R>(d);
  }

  //! Calculate the absolute difference
  template <typename T, typename R = float>
  static inline auto AbsoluteDifference(const T &x, const T &y) ->
      typename std::enable_if<std::is_floating_point<T>::value, R>::type {
    return static_cast<R>(std::abs(x - y));
  }

  //! Calculate the absolute difference
  template <typename R = float>
  static inline R AbsoluteDifference(const Float16 &x, const Float16 &y) {
    return static_cast<R>(std::abs(x - y));
  }

  //! Calculate the squared difference
  template <typename T, typename R = float>
  static inline auto SquaredDifference(const T &x, const T &y) ->
      typename std::enable_if<std::is_integral<T>::value, R>::type {
    auto m = ((x ^ y) & -(x < y));
    auto d =
        static_cast<typename std::make_unsigned<T>::type>((x ^ m) - (y ^ m));
    return static_cast<R>(d * d);
  }

  //! Calculate the squared difference
  template <typename T, typename R = float>
  static inline auto SquaredDifference(const T &x, const T &y) ->
      typename std::enable_if<std::is_floating_point<T>::value, R>::type {
    auto d = x - y;
    return static_cast<R>(d * d);
  }

  //! Calculate the squared difference
  template <typename R = float>
  static inline R SquaredDifference(const Float16 &x, const Float16 &y) {
    auto d = x - y;
    return static_cast<R>(d * d);
  }

  //! Test whether two integral numbers are equal
  template <class T>
  static inline auto IsAlmostEqual(const T &x, const T &y, int) ->
      typename std::enable_if<std::is_integral<T>::value, bool>::type {
    return (x == y);
  }

  //! Test whether two floating point numbers are equal
  template <class T>
  static inline auto IsAlmostEqual(const T &x, const T &y, int ulp) ->
      typename std::enable_if<std::is_floating_point<T>::value, bool>::type {
    // the machine epsilon has to be scaled to the magnitude of the values used
    // and multiplied by the desired precision in ULPs (units in the last place)
    return ((std::fabs(x - y) <=
             std::numeric_limits<T>::epsilon() * std::fabs(x + y) * ulp) ||
            (std::fabs(x - y) < std::numeric_limits<T>::min()));
  }
};

}  // namespace ailego
}  // namespace zvec

```

### Core Architecture Module: `src/ailego/utility/matrix_helper.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <zvec/ailego/internal/platform.h>

namespace zvec {
namespace ailego {

struct MatrixHelper {
  //! Transpose a matrix
  template <typename T, size_t M>
  static inline void Transpose(const void *src, size_t n, void *dst) {
    for (size_t i = 0; i < M; ++i) {
      for (size_t j = 0; j < n; ++j) {
        *(reinterpret_cast<T *>(dst) + (j * M + i)) =
            *(reinterpret_cast<const T *>(src) + (i * n + j));
      }
    }
  }

  //! Reverse transpose a matrix
  template <typename T, size_t M>
  static inline void ReverseTranspose(const void *src, size_t n, void *dst) {
    for (size_t i = 0; i < n; ++i) {
      for (size_t j = 0; j < M; ++j) {
        *(reinterpret_cast<T *>(dst) + (j * n + i)) =
            *(reinterpret_cast<const T *>(src) + (i * M + j));
      }
    }
  }

  //! Transpose a matrix
  template <typename T>
  static inline void Transpose(const void *src, size_t m, size_t n, void *dst) {
    for (size_t i = 0; i < m; ++i) {
      for (size_t j = 0; j < n; ++j) {
        *(reinterpret_cast<T *>(dst) + (j * m + i)) =
            *(reinterpret_cast<const T *>(src) + (i * n + j));
      }
    }
  }

  //! Reverse transpose a matrix
  template <typename T>
  static inline void ReverseTranspose(const void *src, size_t m, size_t n,
                                      void *dst) {
    for (size_t i = 0; i < n; ++i) {
      for (size_t j = 0; j < m; ++j) {
        *(reinterpret_cast<T *>(dst) + (j * n + i)) =
            *(reinterpret_cast<const T *>(src) + (i * m + j));
      }
    }
  }
};

}  // namespace ailego
}  // namespace zvec

```

### Core Architecture Module: `src/ailego/utility/memory_helper.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <zvec/ailego/internal/platform.h>

namespace zvec {
namespace ailego {

/*! Memory Helper
 */
struct MemoryHelper {
  //! Retrieve the page size of memory
  static size_t PageSize();

  //! Retrieve the huge page size of memory
  static size_t HugePageSize();

  //! Round `size` up to a multiple of the huge page size.
  static size_t AlignHugePageSize(size_t size);

  //! Allocate a large, page-aligned block that prefers transparent huge pages.
  //!
  //! On Linux the block is obtained via anonymous mmap and hinted with
  //! MADV_HUGEPAGE; on other platforms it falls back to a page-aligned
  //! allocation without the huge-page hint (which is a performance hint, not a
  //! correctness requirement).  Returns nullptr on failure.
  //!
  //! `size` is rounded up to the huge page size internally, and the same
  //! rounded value is what the corresponding FreeHugePage call expects, so
  //! callers should treat the returned block as exactly AlignHugePageSize(size)
  //! bytes.
  //!
  //! `zero_fill` requests zeroed memory: when true the returned block is
  //! guaranteed to be zero-initialized. When false the caller does not require
  //! zeroing, but the implementation is still free to return zeroed memory and
  //! does so on the anonymous-mmap path (MAP_ANONYMOUS pages are always zero),
  //! where an explicit memset is skipped to preserve lazy paging. In other
  //! words, true => always zeroed; false => zeroing is not guaranteed either
  //! way. Never assume non-zero contents.
  //!
  //! Blocks returned here MUST be released with FreeHugePage (never free()),
  //! because the underlying allocator differs per platform.
  static void *AllocateHugePage(size_t size, bool zero_fill = true);

  //! Release a block previously returned by AllocateHugePage.
  //!
  //! `size` must be the same value originally passed to AllocateHugePage; it is
  //! required because the Linux mmap path needs the length for munmap.
  static void FreeHugePage(void *ptr, size_t size);

  //! Allocate an aligned block, choosing the backing allocator by size.
  //!
  //! When `size` is at least the huge page size, the block is obtained via
  //! AllocateHugePage (huge-page-backed, page-aligned). Otherwise a regular
  //! `alignment`-aligned allocation is used, which avoids wasting a full huge
  //! page on small buffers. Returns nullptr on failure.
  //!
  //! `alignment` must be a power of two; it defaults to the target cache line.
  //!
  //! `zero_fill` follows the same contract as AllocateHugePage: true guarantees
  //! zeroed memory; false does not require zeroing but the implementation may
  //! still return zeroed memory (it does on the huge-page mmap path). Never
  //! assume non-zero contents.
  //!
  //! Blocks returned here MUST be released with FreeAligned, passing the same
  //! `size`, because the chosen allocator (and therefore the matching free) is
  //! derived from `size`.
  static void *AllocateAligned(size_t size,
                               size_t alignment = AILEGO_CACHE_LINE_SIZE,
                               bool zero_fill = true);

  //! Release a block previously returned by AllocateAligned.
  //!
  //! `size` must be the same value originally passed to AllocateAligned so the
  //! same allocator path is selected for releasing the block.
  static void FreeAligned(void *ptr, size_t size);

  //! Retrieve the VSZ and RSS of self process in bytes
  static bool SelfUsage(size_t *vsz, size_t *rss);

  //! Retrieve the RSS of self process in bytes
  static size_t SelfRSS();

  //! Retrieve the peak RSS of self process in bytes
  static size_t SelfPeakRSS();

  //! Retrieve the total size of physical memory (RAM) in bytes
  static size_t TotalRamSize();

  //! Retrieve the available size of physical memory (RAM) in bytes
  static size_t AvailableRamSize();

  //! Retrieve the used size of physical memory (RAM) in bytes
  static size_t UsedRamSize();

  //! Retrieve the total size of physical memory (RAM) in bytes in container
  static size_t ContainerAwareTotalRamSize();
};

}  // namespace ailego
}  // namespace zvec

```

### Core Architecture Module: `src/ailego/utility/mobile_memory.h`
```
// Copyright 2025-present the zvec project
// SPDX-License-Identifier: Apache-2.0
#pragma once

#include <zvec/ailego/buffer/process_rss_budget.h>
#if defined(__APPLE__)
#include <TargetConditionals.h>
#if TARGET_OS_IPHONE && !TARGET_OS_SIMULATOR && !TARGET_OS_MACCATALYST
#include <mach/mach.h>
#include <os/proc.h>
#endif
#endif

namespace zvec::ailego {

inline ProcessRssBudget::NativeReader NativeApplicationMemoryReader() {
#if defined(__APPLE__) && TARGET_OS_IPHONE && !TARGET_OS_SIMULATOR && \
    !TARGET_OS_MACCATALYST
  return +[](ProcessRssBudget::NativeSample *sample) -> bool {
    if (__builtin_available(iOS 13.0, tvOS 13.0, watchOS 6.0, *)) {
      task_vm_info_data_t info{};
      mach_msg_type_number_t count = TASK_VM_INFO_COUNT;
      if (::task_info(::mach_task_self(), TASK_VM_INFO,
                      reinterpret_cast<task_info_t>(&info),
                      &count) != KERN_SUCCESS ||
          count < TASK_VM_INFO_REV1_COUNT)
        return false;
      sample->footprint = static_cast<size_t>(info.phys_footprint);
      sample->available = ::os_proc_available_memory();
      return true;
    }
    return false;
  };
#else
  // Simulator memory limits describe the host, not a device application.
  // It still exercises RSS and the explicit host-pressure notification path.
  return nullptr;
#endif
}

}  // namespace zvec::ailego

```

### Core Architecture Module: `src/core/algorithm/cluster/cluster_params.h`
```
// Copyright 2025-present the zvec project
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.
#pragma once

#include <string>

namespace zvec {
namespace core {

//! General
inline const std::string GENERAL_CLUSTER_COUNT = "zvec.general.cluster.count";
inline const std::string GENERAL_THREAD_COUNT =
    "zvec.general.cluster.thread_count";

//! Optimize K-means
inline const std::string OPTKMEANS_CLUSTER_COUNT =
    "zvec.optkmeans.cluster.count";
inline const std::string OPTKMEANS_CLUSTER_MAX_ITERATIONS =
    "zvec.optkmeans.cluster.max_iterations";
inline const std::string OPTKMEANS_CLUSTER_EPSILON =
    "zvec.optkmeans.cluster.epsilon";
inline const std::string OPTKMEANS_CLUSTER_SHARD_FACTOR =
    "zvec.optkmeans.cluster.shard_factor";
inline const std::string OPTKMEANS_CLUSTER_PURGE_EMPTY =
    "zvec.optkmeans.cluster.purge_empty";
inline const std::string OPTKMEANS_CLUSTER_MARKOV_CHAIN_LENGTH =
    "zvec.optkmeans.cluster.markov_chain_length";
inline const std::string OPTKMEANS_CLUSTER_ASSUMPTION_FREE =
    "zvec.optkmeans.cluster.assumption_free";

//! K-means
inline const std::string KMEANS_CLUSTER_COUNT = "zvec.kmeans.cluster.count";
inline const std::string KMEANS_CLUSTER_SHARD_FACTOR =
    "zvec.kmeans.cluster.shard_factor";
inline const std::string KMEANS_CLUSTER_EPSILON = "zvec.kmeans.cluster.epsilon";
inline const std::string KMEANS_CLUSTER_MAX_ITERATIONS =
    "zvec.kmeans.cluster.max_iterations";
inline const std::string KMEANS_CLUSTER_PURGE_EMPTY =
    "zvec.kmeans.cluster.purge_empty";
inline const std::string KMEANS_CLUSTER_BATCH = "zvec.kmeans.cluster.batch";
inline const std::string KMEANS_CLUSTER_SEEKER_CLASS =
    "zvec.kmeans.cluster.seeker_class";
inline const std::string KMEANS_CLUSTER_SEEKER_PARAMS =
    "zvec.kmeans.cluster.seeker_params";

//! Mini Batch K-means
inline const std::string MINIBATCHKMEANS_CLUSTER_COUNT =
    "zvec.minibatchkmeans.cluster.count";
inline const std::string MINIBATCHKMEANS_CLUSTER_SHARD_FACTOR =
    "zvec.minibatchkmeans.cluster.shard_factor";
inline const std::string MINIBATCHKMEANS_CLUSTER_EPSILON =
    "zvec.minibatchkmeans.cluster.epsilon";
inline const std::string MINIBATCHKMEANS_CLUSTER_MAX_ITERATIONS =
    "zvec.minibatchkmeans.cluster.max_iterations";
inline const std::string MINIBATCHKMEANS_CLUSTER_PURGE_EMPTY =
    "zvec.minibatchkmeans.cluster.purge_empty";
inline const std::string MINIBATCHKMEANS_CLUSTER_TRY_COUNT =
    "zvec.minibatchkmeans.cluster.try_count";
inline const std::string MINIBATCHKMEANS_CLUSTER_BATCH_COUNT =
    "zvec.minibatchkmeans.cluster.batch_count";
inline const std::string MINIBATCHKMEANS_CLUSTER_SEEKER_CLASS =
    "zvec.minibatchkmeans.cluster.seeker_class";
inline const std::string MINIBATCHKMEANS_CLUSTER_SEEKER_PARAMS =
    "zvec.minibatchkmeans.cluster.seeker_params";

//! K-means++
inline const std::string KMEANSPP_CLUSTER_COUNT = "zvec.kmeanspp.cluster.count";
inline const std::string KMEANSPP_CLUSTER_SHARD_FACTOR =
    "zvec.kmeanspp.cluster.shard_factor";
inline const std::string KMEANSPP_CLUSTER_CLASS = "zvec.kmeanspp.cluster.class";
inline const std::string KMEANSPP_CLUSTER_PARAMS =
    "zvec.kmeanspp.cluster.params";

//! K-MC2
inline const std::string KMC2_CLUSTER_COUNT = "zvec.kmc2.cluster.count";
inline const std::string KMC2_CLUSTER_SHARD_FACTOR =
    "zvec.kmc2.cluster.shard_factor";
inline const std::string KMC2_CLUSTER_MARKOV_CHAIN_LENGTH =
    "zvec.kmc2.cluster.markov_chain_length";
inline const std::string KMC2_CLUSTER_ASSUMPTION_FREE =
    "zvec.kmc2.cluster.assumption_free";
inline const std::string KMC2_CLUSTER_CLASS = "zvec.kmc2.cluster.class";
inline const std::string KMC2_CLUSTER_PARAMS = "zvec.kmc2.cluster.params";

//! Bisecting K-means
inline const std::string BIKMEANS_CLUSTER_COUNT = "zvec.bikmeans.cluster.count";
inline const std::string BIKMEANS_CLUSTER_INIT_COUNT =
    "zvec.bikmeans.cluster.init_count";
inline const std::string BIKMEANS_CLUSTER_PURGE_EMPTY =
    "zvec.bikmeans.cluster.purge_empty";
inline const std::string BIKMEANS_CLUSTER_FIRST_CLASS =
    "zvec.bikmeans.cluster.first_class";
inline const std::string BIKMEANS_CLUSTER_SECOND_CLASS =
    "zvec.bikmeans.cluster.second_class";
inline const std::string BIKMEANS_CLUSTER_FIRST_PARAMS =
    "zvec.bikmeans.cluster.first_params";
inline const std::string BIKMEANS_CLUSTER_SECOND_PARAMS =
    "zvec.bikmeans.cluster.second_params";

//! K-medoids
inline const std::string KMEDOIDS_CLUSTER_COUNT = "zvec.kmedoids.cluster.count";
inline const std::string KMEDOIDS_CLUSTER_SHARD_FACTOR =
    "zvec.kmedoids.cluster.shard_factor";
inline const std::string KMEDOIDS_CLUSTER_EPSILON =
    "zvec.kmedoids.cluster.epsilon";
inline const std::string KMEDOIDS_CLUSTER_MAX_ITERATIONS =
    "zvec.kmedoids.cluster.max_iterations";
inline const std::string KMEDOIDS_CLUSTER_PURGE_EMPTY =
    "zvec.kmedoids.cluster.purge_empty";
inline const std::string KMEDOIDS_CLUSTER_BENCH_RATIO =
    "zvec.kmedoids.cluster.bench_ratio";
inline const std::string KMEDOIDS_CLUSTER_ONLY_MEANS =
    "zvec.kmedoids.cluster.only_means";
inline const std::string KMEDOIDS_CLUSTER_WITHOUT_MEANS =
    "zvec.kmedoids.cluster.without_means";
inline const std::string KMEDOIDS_CLUSTER_SEEKER_CLASS =
    "zvec.kmedoids.cluster.seeker_class";
inline const std::string KMEDOIDS_CLUSTER_SEEKER_PARAMS =
    "zvec.kmedoids.cluster.seeker_params";

//! Stratified
inline const std::string STRATIFIED_CLUSTER_COUNT =
    "zvec.stratified.cluster.count";
inline const std::string STRATIFIED_CLUSTER_FIRST_CLASS =
    "zvec.stratified.cluster.first_class";
inline const std::string STRATIFIED_CLUSTER_SECOND_CLASS =
    "zvec.stratified.cluster.second_class";
inline const std::string STRATIFIED_CLUSTER_FIRST_COUNT =
    "zvec.stratified.cluster.first_count";
inline const std::string STRATIFIED_CLUSTER_SECOND_COUNT =
    "zvec.stratified.cluster.second_count";
inline const std::string STRATIFIED_CLUSTER_FIRST_PARAMS =
    "zvec.stratified.cluster.first_params";
inline const std::string STRATIFIED_CLUSTER_SECOND_PARAMS =
    "zvec.stratified.cluster.second_params";
inline const std::string STRATIFIED_CLUSTER_AUTO_TUNING =
    "zvec.stratified.cluster.auto_tuning";
inline const std::string STRATIFIED_CLUSTER_SECOND_POOL_COUNT =
    "zvec.stratified.cluster.second_pool_count";

//! Gap Statistics
inline const std::string GAPSTATS_CLUSTER_ESTIMATER_K_MIN =
    "zvec.gapstats.cluster_estimater.k_min";
inline const std::string GAPSTATS_CLUSTER_ESTIMATER_K_MAX =
    "zvec.gapstats.cluster_estimater.k_max";
inline const std::string GAPSTATS_CLUSTER_ESTIMATER_K_MIN_STEP =
    "zvec.gapstats.cluster_estimater.k_min_step";
inline const std::string GAPSTATS_CLUSTER_ESTIMATER_K_MAX_STEP =
    "zvec.gapstats.cluster_estimater.k_max_step";
inline const std::string GAPSTATS_CLUSTER_ESTIMATER_TRY_COUNT =
    "zvec.gapstats.cluster_estimater.try_count";
inline const std::string GAPSTATS_CLUSTER_ESTIMATER_SHARD_FACTOR =
    "zvec.gapstats.cluster_estimater.shard_factor";
inline const std::string GAPSTATS_CLUSTER_ESTIMATER_ENABLE_MC2 =
    "zvec.gapstats.cluster_estimater.enable_mc2";
inline const std::string GAPSTATS_CLUSTER_ESTIMATER_MARKOV_CHAIN_LENGTH =
    "zvec.gapstats.cluster_estimater.markov_chain_length";
inline const std::string GAPSTATS_CLUSTER_ESTIMATER_CLUSTER_CLASS =
    "zvec.gapstats.cluster_estimater.cluster_class";

inline const std::string CLUSTER_TRAINER_SAMPLE_COUNT =
    "zvec.cluster.trainer.sample_count";
inline const std::string CLUSTER_TRAINER_SAMPLE_RATIO =
    "zvec.cluster.trainer.sample_ratio";
inline const std::string CLUSTER_TRAINER_THREAD_COUNT =
    "zvec.cluster.trainer.thread_count";
inline const std::string CLUSTER_TRAINER_FILE_NAME =
    "zvec.cluster.trainer.file_name";
inline const std::string CLUSTER_TRAINER_CLASS_NAME =
    "zvec.cluster.trainer.class_name";

inline const std::string STRATIFIED_TRAINER_SAMPLE_COUNT =
    "zvec.stratified.trainer.sample_count";
inline const std::string STRATIFIED_TRAINER_SAMPLE_RATIO =
    "zvec.stratified.trainer.sample_ratio";
inline const std::string STRATIFIED_TRAINER_THREAD_COUNT =
    "zvec.stratified.trainer.thread_count";
inline const std::string STRATIFIED_TRAINER_FILE_NAME =
    "zvec.stratified.trainer.file_name";
inline const std::string STRATIFIED_TRAINER_CLASS_NAME =
    "zvec.stratified.trainer.class_name";
inline const std::string STRATIFIED_TRAINER_CLUSTER_COUNT =
    "zvec.stratified.trainer.cluster_count";
inline const std::string STRATIFIED_TRAINER_AUTOAUNE =
    "zvec.stratified.trainer.autotune";
inline const std::string STRATIFIED_TRAINER_PARAMS_IN_LEVEL_PREFIX =
    "zvec.stratified.trainer.cluster_params_in_level_";

inline const std::string MULTI_CHUNK_CLUSTER_COUNT =
    "zvec.cluster.multi_chunk_cluster.count";
inline const std::string MULTI_CHUNK_CLUSTER_CHUNK_COUNT =
    "zvec.cluster.multi_chunk_cluster.chunk_count";
inline const std::string MULTI_CHUNK_CLUSTER_THREAD_COUNT =
    "zvec.cluster.multi_chunk_cluster.thread_count";
inline const std::string MULTI_CHUNK_CLUSTER_EPSILON =
    "zvec.cluster.multi_chunk_cluster.epsilon";
inline const std::string MULTI_CHUNK_CLUSTER_MAX_ITERATIONS =
    "zvec.cluster.multi_chunk_cluster.max_iterations";
inline const std::string MULTI_CHUNK_CLUSTER_MARKOV_CHAIN_LENGTH =
    "zvec.cluster.multi_chunk_cluster.markov_chain_length";
}  // namespace core
}  // namespace zvec

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #983** (2026-12-11): **[Bug] optimize() can return another document’s vector after merging segments with trailing NULL vectors**
  *Symptoms*: After `optimize()` merges two segments, a primary-key fetch can return a vector belonging to a different document. The following reproduces with the public C++ `Collection` API, using inserts only. The schema has no full-text index.  ### Reproduction  1. Create a writable collection with a nullable 4-dimensional `VECTOR_FP32` field named `vec` and a Flat/L2 index. 2. Insert primary key `"0"` with `vec = [1,0,0,0]`, then `"1"` with `vec` omitted. For an omitted vector, skip `Doc::set` for that field. 3. Call `collection->create_iterator()` and let the iterator go out of scope. This seals the first segment. 4. Insert `"2"` with `vec = [3,0,0,0]`, then `"3"` with `vec` omitted. 5. Fetch `"2"` using `collection->fetch({"2"}, std::nullopt, true)`. Its vector is `[3,0,0,0]`. 6. Call `collection->optimize(OptimizeOptions{1})`. It succeeds. Fetch primary keys `"0"`, `"1"` and `"2"` individually with vectors enabled.  | Primary key | Expected after optimize | Observed after optimize | | --- | --- | --- | | `"0"` | `[1,0,0,0]` | `[1,0,0,0]` | | `"1"` | Document with `vec` absent | Document with `[3,0,0,0]`, the vector inserted for `"2"` | | `"2"` | Document with `[3,0,0,0]` | Fetch reports success and the map contains `"2"`, but its document pointer is null |  Reproduced on macOS arm64 in a Debug build based on `132086d6` (#980). This reproduction reads by primary key and does not use the FTS projection described in #982. Related nullable-vector reports include #691 and #791. 

- **Issue #982** (2026-12-11): **[Bug] FTS hits with omitted nullable vectors fail or return a zero vector with include_vector enabled**
  *Symptoms*: Full-text search should return a matching document when one of its requested vector fields is nullable and was omitted at insert time. The field should remain absent in the returned `Doc`. A genuine all-zero dense vector should still be returned.  I reproduced two cases with the public C++ API on a single writing segment, before calling `flush()` or `optimize()`. This was a macOS arm64 Debug build of #980 at `132086d6`, with a local change wiring FTS output to the existing `FetchVectorOp`. The published PR commit alone does not yet contain that FTS vector projection.  ### Reproduction  Create an FTS-indexed string field `content` (whitespace tokenizer) and a nullable 4-dimensional `VECTOR_FP32` field `vec` (Flat/L2). Give every document `content = "hello"`. Run each case in a fresh collection, inserting rows in the order shown. Omit `vec` by skipping `Doc::set` for that field. The per-document insert statuses are OK.  | Inserted vector values | FTS result with vectors requested | | --- | --- | | `[1,2,3,4]`, omitted | The entire query fails with `fetch vector failed:Failed to fetch vector from index`. The same query with vectors disabled returns both hits. | | `[1,2,3,4]`, omitted, `[3,2,3,4]` | All three hits are returned. The middle document has `[0,0,0,0]` for `vec`. |  ```cpp SearchQuery q; q.topk_ = 3; q.target_.field_name_ = "content"; q.target_.clause_ = FtsClause{"hello", ""}; q.include_vector_ = true; auto hits = collection->query(q); ```  The trailing-row failure al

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

### Incident Patch 1: `2c9b4849` (2026-12-11)
**Commit Message**: fix(buffer): relay ExternalCache loader-slot wakeups to prevent deadlock (#985)

**File**: `src/include/zvec/ailego/buffer/external_cache.h` (modified, +68/-5)
```diff
@@ -163,6 +163,36 @@ class ExternalCache : public EvictableBlockOwner {
     }
 
     // Bound concurrent loaders because payload size is unknown up front.
+    // Pass the loader-slot notification to the next waiter if a woken thread
+    // exits or joins an in-flight load without consuming the freed slot.
+    struct SlotWakeupRelay {
+      ExternalCache &cache;
+      std::unique_lock<Mutex> &lock;
+      bool pending{false};
+
+      void relay_locked() {
+        if (!pending) return;
+        pending = false;
+        if (cache.active_loads_ < cache.max_concurrent_loads_ &&
+            cache.loader_slot_waiters_ != 0) {
+          cache.loader_slot_cv_.notify_one();
+        }
+      }
+
+      ~SlotWakeupRelay() {
+        if (!pending) return;
+        bool wake_next = false;
+        if (lock.owns_lock()) {
+          wake_next = cache.active_loads_ < cache.max_concurrent_loads_ &&
+                      cache.loader_slot_waiters_ != 0;
+          lock.unlock();
+        }
+        if (wake_next) {
+          cache.loader_slot_cv_.notify_one();
+        }
+      }
+    } slot_wakeup{*this, lock};
+
     int metadata_retries = 0;
     while (true) {
       iter = table_.find(key);
@@ -172,25 +202,43 @@ class ExternalCache : public EvictableBlockOwner {
           return value;
         }
         if (iter->second.loading) {
+          slot_wakeup.relay_locked();
           return wait_for_loading(key, lock);
         }
       }
       if (active_loads_ < max_concurrent_loads_) {
         try {
           claim_load(key, iter);
+          slot_wakeup.pending = false;
           break;
         } catch (const std::bad_alloc &) {
           release_empty_buckets();
           // Node/key/bucket allocation rolled back. Reclamation can call
           // this cache, so neither it nor a budget wait may hold mutex_.
           if (metadata_retries++ == kRecycleAttempts) return Value{};
+          const bool wake_next = slot_wakeup.pending &&
+                                 active_loads_ < max_concurrent_loads_ &&
+                                 loader_slot_waiters_ != 0;
+          slot_wakeup.pending = false;
           lock.unlock();
+          if (wake_next) {
+            loader_slot_cv_.notify_one();
+          }
           BlockEvictionQueue::get_instance().batch_recycle(256);
           lock.lock();
           continue;
         }
       }
-      loader_slot_cv_.wait(lock);
+      slot_wakeup.pending = false;
+      ++loader_slot_waiters_;
+      try {
+        loader_slot_cv_.wait(lock);
+      } catch (...) {
+        --loader_slot_waiters_;
+        throw;
+      }
+      --loader_slot_waiters_;
+      slot_wakeup.pending = true;
     }
 
     iter->second.loading = true;
@@ -242,9 +290,12 @@ class ExternalCache : public EvictableBlockOwner {
       if (active_loads_ != 0) {
         --active_loads_;
       }
+      const bool wake_slot_waiter = loader_slot_waiters_ != 0;
       lock.unlock();
       claimed_load_state->cv.notify_all();
-      loader_slot_cv_.notify_one();
+      if (wake_slot_waiter) {
+        loader_slot_cv_.notify_one();
+      }
       return Value{};
     }
     Entry &entry = iter->second;
@@ -287,9 +338,14 @@ class ExternalCache : public EvictableBlockOwner {
     // owns claimed_load_state through notification, even without waiters.
     if (claimed_load_state->waiters == 0) entry.load_state.reset();
     --active_loads_;
+    const bool wake_slot_waiter = loader_slot_waiters_ != 0;
     lock.unlock();
     claimed_load_state->cv.notify_all();
-    loader_slot_cv_.notify_one();
+    // Wake one waiter per freed slot; if that waiter hits a cached or
+    // in-flight key instead of claiming a slot, SlotWakeupRelay forwards it.
+    if (wake_slot_waiter) {
+      loader_slot_cv_.notify_one();
+    }
     return value;
   }
 
@@ -693,8 +749,11 @@ class ExternalCache : public EvictableBlockOwner {
       if (active_loads_ != 0) {
         --active_loads_;
       }
+      const bool wake_slot_waiter = loader_slot_waiters_ != 0;
       lock.unlock();
-      loader_slot_cv_.notify_one();
+      if (wake_slot_waiter) {
+        loader_slot_cv_.notify_one();
+      }
       return;
     }
     finish_loading_locked(iter, lock, std::move(failure));
@@ -719,9 +778,12 @@ class ExternalCache : public EvictableBlockOwner {
       table_.erase(iter);
       release_empty_buckets();
     }
+    const bool wake_slot_waiter = loader_slot_waiters_ != 0;
     lock.unlock();
     load_state->cv.notify_all();
-    loader_slot_cv_.notify_one();
+    if (wake_slot_waiter) {
+      loader_slot_cv_.notify_one();
+    }
   }
 
   void clear_noexcept(Payload &payload) noexcept {
@@ -760,6 +822,7 @@ class ExternalCache : public EvictableBlockOwner {
       owner_keys_;
   eviction_key_t next_owner_key_{1};
   size_t active_loads_{0};
+  size_t loader_slot_waiters_{0};
   const size_t max_concurrent_loads_;
   Mutex mutex_;
   std::condition_variable_any loader_slot_cv_;
```

**File**: `tests/ailego/buffer/vector_page_table_test.cc` (modified, +55/-0)
```diff
@@ -25,6 +25,7 @@
 #include <cerrno>
 #include <chrono>
 #include <cstdio>
+#include <cstdlib>
 #include <cstring>
 #include <functional>
 #include <future>
@@ -57,6 +58,7 @@
 #endif
 
 #if defined(__APPLE__)
+#include <TargetConditionals.h>
 #include <mach/mach.h>
 #include <unistd.h>
 #endif
@@ -164,6 +166,12 @@ struct ExternalCacheTestPeer {
     std::unique_lock<std::shared_mutex> lock(cache.mutex_);
     return cache.finish_waiting(key, state, lock);
   }
+
+  template <typename Cache>
+  static size_t loader_slot_waiters(Cache &cache) {
+    std::shared_lock<std::shared_mutex> lock(cache.mutex_);
+    return cache.loader_slot_waiters_;
+  }
 };
 
 }  // namespace zvec::ailego
@@ -2060,6 +2068,53 @@ TEST_F(BufferPoolTest, DistinctExternalCacheLoadsRespectInflightLimit) {
   }
 }
 
+#if GTEST_HAS_DEATH_TEST && !defined(__ANDROID__) && \
+    (!defined(__APPLE__) || !TARGET_OS_IPHONE)
+TEST_F(BufferPoolTest, ExternalCacheSlotWakeupDoesNotStrandWaiters) {
+  const auto run = [this] {
+    // Bound the child process even if a worker never wakes up.
+    std::thread([] {
+      std::this_thread::sleep_for(std::chrono::seconds(30));
+      std::_Exit(1);
+    }).detach();
+
+    init_pool(/*capacity_pages=*/16);
+    if (HasFatalFailure()) return 2;
+    auto state = std::make_shared<BlockingLoadState>();
+    BlockingExternalCache cache(BlockingLoader{state},
+                                /*max_concurrent_loads=*/1);
+    const size_t key_a = kVectorPageSize;
+    const size_t key_b = kVectorPageSize + 1;
+    const size_t key_c = kVectorPageSize + 2;
+    // Three loads must wake four queued callers, including three for key B.
+    const std::array<size_t, 5> keys = {key_a, key_b, key_b, key_b, key_c};
+    const auto acquire = [&cache](size_t key) {
+      if (!cache.acquire(key)) std::_Exit(3);
+    };
+    std::array<std::thread, keys.size()> workers;
+    workers.front() = std::thread(acquire, keys.front());
+    while (state->load_calls.load(std::memory_order_acquire) == 0) {
+      std::this_thread::yield();
+    }
+    for (size_t i = 1; i < keys.size(); ++i) {
+      workers[i] = std::thread(acquire, keys[i]);
+    }
+    while (ExternalCacheTestPeer::loader_slot_waiters(cache) != keys.size() - 1) {
+      std::this_thread::yield();
+    }
+
+    state->finish.store(true, std::memory_order_release);
+    for (auto &worker : workers) worker.join();
+    for (size_t key : keys) cache.release(key);
+    return 0;
+  };
+
+  // Re-exec so the child does not inherit locks from other threads.
+  ::testing::FLAGS_gtest_death_test_style = "threadsafe";
+  ASSERT_EXIT(std::_Exit(run()), testing::ExitedWithCode(0), "");
+}
+#endif
+
 TEST_F(BufferPoolTest, WaitingExternalLoadRechecksCapacityBeforeLoading) {
   auto &pool = PoolPayloadBudget::get_instance();
   ASSERT_EQ(0, pool.init(2 * kVectorPageSize));
```

---

### Incident Patch 2: `3a748b9a` (2026-12-11)
**Commit Message**: fix(db): prevent lost writes and stale row versions after WAL recovery (#966)

**File**: `src/db/collection.cc` (modified, +18/-31)
```diff
@@ -239,7 +239,7 @@ class CollectionImpl : public Collection {
 
   std::vector<Segment::Ptr> get_all_persist_segments() const;
 
-  Segment::Ptr local_segment_by_doc_id(
+  Segment::Ptr find_segment_by_doc_id(
       uint64_t doc_id, const std::vector<Segment::Ptr> &segments) const;
 
   SegmentID allocate_segment_id() {
@@ -302,10 +302,7 @@ class CollectionImpl : public Collection {
 
   Status handle_insert(Doc &doc);
 
-  Status internal_fetch_by_doc(const Doc &doc, Doc::Ptr *doc_out);
-
  private:
-  // Helper functions for add/alter/drop column
   Status validate(const std::string &column, const FieldSchema::Ptr &schema,
                   const std::string &expression, const std::string &rename,
                   ColumnOp op);
@@ -1543,20 +1540,23 @@ Result<WriteResults> CollectionImpl::upsert(std::vector<Doc> &docs) {
   return write_impl(docs, WriteMode::UPSERT);
 }
 
-Status CollectionImpl::internal_fetch_by_doc(const Doc &doc,
-                                             Doc::Ptr *doc_out) {
-  // Called from handle_update(), i.e. under write_impl()'s write_mtx_.
-  auto segments = get_all_segments_unsafe();
+Status CollectionImpl::handle_upsert(Doc &doc) {
+  return writing_segment_->upsert(doc);
+}
+
+Status CollectionImpl::handle_update(Doc &doc) {
   uint64_t doc_id;
-  bool has = id_map_->has(doc.pk_ref(), &doc_id);
-  if (!has) {
-    return Status::NotFound("Document not found");
+  auto s = id_map_->get(doc.pk_ref(), &doc_id);
+  CHECK_RETURN_STATUS(s);
+  if (doc_id == INVALID_DOC_ID) {
+    return Status::NotFound("doc with id '", doc.pk_ref(), "' not found");
   }
   if (delete_store_->is_deleted(doc_id)) {
-    return Status::NotFound("Document already deleted");
+    return Status::NotFound("doc with id '", doc.pk_ref(),
+                            "' has been deleted");
   }
 
-  auto segment = local_segment_by_doc_id(doc_id, segments);
+  auto segment = find_segment_by_doc_id(doc_id, get_all_segments_unsafe());
   if (!segment) {
     LOG_WARN("doc_id: %zu segment not found", (size_t)doc_id);
     return Status::InternalError("Segment not found");
@@ -1567,21 +1567,8 @@ Status CollectionImpl::internal_fetch_by_doc(const Doc &doc,
     LOG_WARN("doc_id: %zu fetch doc failed", (size_t)doc_id);
     return Status::InternalError("Fetch doc failed");
   }
-  *doc_out = old_doc;
-  return Status::OK();
-}
-
-Status CollectionImpl::handle_upsert(Doc &doc) {
-  return writing_segment_->upsert(doc);
-}
-
-Status CollectionImpl::handle_update(Doc &doc) {
-  Doc::Ptr old_doc{nullptr};
-  auto s = internal_fetch_by_doc(doc, &old_doc);
-  CHECK_RETURN_STATUS(s);
-
   old_doc->merge(doc);
-  return writing_segment_->update(*old_doc);
+  return writing_segment_->update(*old_doc, doc_id);
 }
 
 Status CollectionImpl::handle_insert(Doc &doc) {
@@ -2010,7 +1997,7 @@ CollectionImpl::resolve_internal_ids(const std::vector<int64_t> &ids) const {
       resolved.emplace_back(std::nullopt);
       continue;
     }
-    const auto segment = local_segment_by_doc_id(doc_id, read_only_segments_);
+    const auto segment = find_segment_by_doc_id(doc_id, read_only_segments_);
     if (!segment || segment->doc_count_snapshot() == 0) {
       resolved.emplace_back(std::nullopt);
       continue;
@@ -2314,7 +2301,7 @@ Result<DocPtrMap> CollectionImpl::fetch(
       if (doc_id == INVALID_DOC_ID || delete_store_->is_deleted(doc_id)) {
         continue;
       }
-      auto segment = local_segment_by_doc_id(doc_id, segments);
+      auto segment = find_segment_by_doc_id(doc_id, segments);
       if (!segment) {
         LOG_WARN("doc_id: %zu segment not found", (size_t)doc_id);
         continue;
@@ -2344,7 +2331,7 @@ Result<DocPtrMap> CollectionImpl::fetch(
       results.insert({pk, nullptr});
       continue;
     }
-    auto segment = local_segment_by_doc_id(doc_id, segments);
+    auto segment = find_segment_by_doc_id(doc_id, segments);
     if (!segment) {
       LOG_WARN("doc_id: %zu segment not found", (size_t)doc_id);
       results.insert({pk, nullptr});
@@ -2718,7 +2705,7 @@ Status CollectionImpl::acquire_file_lock(bool create) {
   return Status::OK();
 }
 
-Segment::Ptr CollectionImpl::local_segment_by_doc_id(
+Segment::Ptr CollectionImpl::find_segment_by_doc_id(
     uint64_t doc_id, const std::vector<Segment::Ptr> &segments) const {
   size_t left = 0;
   size_t right = segments.size();
```

**File**: `src/db/index/common/id_map.cc` (modified, +0/-17)
```diff
@@ -139,23 +139,6 @@ void IDMap::remove(const std::string &key) {
 }
 
 
-bool IDMap::has(const std::string &key, uint64_t *doc_id) const {
-  std::string value;
-  auto s = rocksdb_context_.db_->Get(rocksdb_context_.read_opts_, key, &value);
-  if (s.ok()) {
-    if (doc_id) {
-      *doc_id = *(uint64_t *)(value.data());
-    }
-    return true;
-  } else {
-    if (doc_id) {
-      *doc_id = INVALID_DOC_ID;
-    }
-    return false;
-  }
-}
-
-
 Status IDMap::get(const std::string &key, uint64_t *doc_id) const {
   auto *db = rocksdb_context_.db_.get();
   rocksdb::PinnableSlice value;
```

**File**: `src/db/index/common/id_map.h` (modified, +0/-2)
```diff
@@ -62,8 +62,6 @@ class IDMap {
 
   void remove(const std::string &key);
 
-  bool has(const std::string &key, uint64_t *doc_id = nullptr) const;
-
   // A missing key yields INVALID_DOC_ID. Other read failures return an error.
   Status get(const std::string &key, uint64_t *doc_id) const;
 
```

**File**: `src/db/index/segment/segment.cc` (modified, +94/-57)
```diff
@@ -39,9 +39,6 @@
 #include <zvec/db/schema.h>
 #include <zvec/db/status.h>
 #include <zvec/db/type.h>
-#if RABITQ_SUPPORTED
-#include "core/algorithm/hnsw_rabitq/rabitq_params.h"
-#endif
 #include "db/common/constants.h"
 #include "db/common/file_helper.h"
 #include "db/common/global_resource.h"
@@ -142,7 +139,7 @@ class SegmentImpl : public Segment,
 
   Status insert(Doc &doc) override;
 
-  Status update(Doc &doc) override;
+  Status update(Doc &doc, uint64_t previous_id) override;
 
   Status upsert(Doc &doc) override;
 
@@ -334,7 +331,7 @@ class SegmentImpl : public Segment,
   Status insert_scalar_indexer(Doc &doc);
   Status insert_fts_indexer(Doc &doc);
   Status insert_vector_indexer(Doc &doc);
-  Status internal_insert(Doc &doc);
+  Status internal_insert(Doc &doc, uint64_t previous_id = INVALID_DOC_ID);
   Status internal_update(Doc &doc);
   Status internal_upsert(Doc &doc);
   Status internal_delete(const Doc &doc);
@@ -989,15 +986,10 @@ Status SegmentImpl::insert_vector_indexer(Doc &doc) {
   return Status::OK();
 }
 
-Status SegmentImpl::internal_insert(Doc &doc) {
+Status SegmentImpl::internal_insert(Doc &doc, uint64_t previous_id) {
   uint64_t g_doc_id = doc_id_allocator_.fetch_add(1);
   doc.set_doc_id(g_doc_id);
 
-  if (ready_for_dump_block()) {
-    auto s = flush_unsafe();
-    CHECK_RETURN_STATUS(s);
-  }
-
   // init writing memory components
   if (!memory_store_) {
     auto s = init_memory_components();
@@ -1007,6 +999,9 @@ Status SegmentImpl::internal_insert(Doc &doc) {
   // write idmap
   auto s = id_map_->upsert(doc.pk_ref(), g_doc_id);
   CHECK_RETURN_STATUS(s);
+  if (previous_id != INVALID_DOC_ID) {
+    delete_store_->mark_deleted(previous_id);
+  }
 
   // write forward
   s = memory_store_->insert(doc);
@@ -1036,17 +1031,14 @@ Status SegmentImpl::internal_insert(Doc &doc) {
 }
 
 Status SegmentImpl::internal_update(Doc &doc) {
-  delete_store_->mark_deleted(doc.doc_id());
-  return internal_insert(doc);
+  return internal_insert(doc, doc.doc_id());
 }
 
 Status SegmentImpl::internal_upsert(Doc &doc) {
-  uint64_t g_doc_id;
-  bool exist = id_map_->has(doc.pk_ref(), &g_doc_id);
-  if (exist) {
-    delete_store_->mark_deleted(g_doc_id);
-  }
-  return internal_insert(doc);
+  uint64_t previous_id;
+  auto s = id_map_->get(doc.pk_ref(), &previous_id);
+  CHECK_RETURN_STATUS(s);
+  return internal_insert(doc, previous_id);
 }
 
 Status SegmentImpl::internal_delete(const Doc &doc) {
@@ -1058,29 +1050,34 @@ Status SegmentImpl::internal_delete(const Doc &doc) {
 Status SegmentImpl::insert(Doc &doc) {
   std::lock_guard lock(seg_mtx_);
 
-  if (id_map_ && id_map_->has(doc.pk_ref())) {
-    return Status::AlreadyExists("insert failed: doc_id[", doc.pk_ref(),
-                                 "] already exists in collection");
+  uint64_t existing_id;
+  auto s = id_map_->get(doc.pk_ref(), &existing_id);
+  CHECK_RETURN_STATUS(s);
+  if (existing_id != INVALID_DOC_ID) {
+    return Status::AlreadyExists("doc with id '", doc.pk_ref(),
+                                 "' already exists");
   }
 
   doc.set_operator(Operator::INSERT);
 
   // append WAL
-  auto s = append_wal(doc);
+  s = append_wal(doc);
   CHECK_RETURN_STATUS(s);
 
   return internal_insert(doc);
 }
 
-Status SegmentImpl::update(Doc &doc) {
+Status SegmentImpl::update(Doc &doc, uint64_t previous_id) {
   std::lock_guard lock(seg_mtx_);
-  uint64_t g_doc_id;
-  if (!id_map_->has(doc.pk_ref(), &g_doc_id)) {
-    return Status::NotFound("update failed: doc_id[", doc.pk_ref(),
-                            "] not found in collection");
+  if (previous_id == INVALID_DOC_ID) {
+    auto s = id_map_->get(doc.pk_ref(), &previous_id);
+    CHECK_RETURN_STATUS(s);
+    if (previous_id == INVALID_DOC_ID) {
+      return Status::NotFound("doc with id '", doc.pk_ref(), "' not found");
+    }
   }
 
-  doc.set_doc_id(g_doc_id);
+  doc.set_doc_id(previous_id);
   doc.set_operator(Operator::UPDATE);
 
   // append WAL
@@ -1093,20 +1090,34 @@ Status SegmentImpl::update(Doc &doc) {
 Status SegmentImpl::upsert(Doc &doc) {
   std::lock_guard lock(seg_mtx_);
 
-  doc.set_operator(Operator::UPSERT);
-
-  // append WAL
-  auto s = append_wal(doc);
+  uint64_t previous_id;
+  auto s = id_map_->get(doc.pk_ref(), &previous_id);
   CHECK_RETURN_STATUS(s);
 
-  return internal_upsert(doc);
+  // The ID map may already contain the new ID when this WAL is replayed.
+  const bool replacing = previous_id != INVALID_DOC_ID;
+  const auto input_id = doc.doc_id();
+  if (replacing) {
+    doc.set_doc_id(previous_id);
+  }
+  doc.set_operator(replacing ? Operator::UPDATE : Operator::INSERT);
+  s = append_wal(doc);
+  doc.set_operator(Operator::UPSERT);
+  if (!s.ok()) {
+    doc.set_doc_id(input_id);
+    return s;
+  }
+
+  return replacing ? internal_update(doc) : internal_insert(doc);
 }
 
 Status SegmentImpl::Delete(const std::string &pk) {
   std::lock_guard lock(seg_mtx_);
 
   uint64_t g_doc_id;
-  if (!id_map_->has(pk, &g_doc_id)) {
+  au
```

**File**: `src/db/index/segment/segment.h` (modified, +2/-1)
```diff
@@ -25,6 +25,7 @@
 #include <zvec/db/options.h>
 #include <zvec/db/schema.h>
 #include <zvec/db/status.h>
+#include "db/common/constants.h"
 #include "db/index/column/fts_column/fts_column_indexer.h"
 #include "db/index/column/fts_column/fts_indexer.h"
 #include "db/index/column/inverted_column/inverted_column_indexer.h"
@@ -175,7 +176,7 @@ class Segment {
 
   virtual Status upsert(Doc &doc) = 0;
 
-  virtual Status update(Doc &doc) = 0;
+  virtual Status update(Doc &doc, uint64_t previous_id = INVALID_DOC_ID) = 0;
 
   // NOLINTNEXTLINE(readability-identifier-naming): 'delete' is a keyword
   virtual Status Delete(const std::string &pk) = 0;
```

**File**: `tests/db/collection_test.cc` (modified, +136/-0)
```diff
@@ -605,6 +605,41 @@ TEST_F(CollectionTest, Feature_CreateAndOpen_MultiThread) {
   ASSERT_FALSE(has_error.load());
 }
 
+TEST_F(CollectionTest, UpsertsRecoverWhenIdMapIsAheadOfManifest) {
+  ASSERT_NO_FATAL_FAILURE(create(make_schema()));
+  std::vector<Doc> initial{make_doc("existing", 1)};
+  ASSERT_NO_FATAL_FAILURE(expect_write(collection_->insert(initial), 1));
+  ASSERT_TRUE(collection_->flush().ok());
+
+  std::vector<Doc> upserts{make_doc("fresh", 2), make_doc("existing", 3),
+                           make_doc("fresh", 4)};
+  ASSERT_NO_FATAL_FAILURE(expect_write(collection_->upsert(upserts), 3));
+
+  // Fail the delete snapshot after the ID map is flushed, leaving the old
+  // manifest and the completed upserts' WAL for the next open.
+  auto manifest = VersionManager::Recovery(col_path);
+  ASSERT_TRUE(manifest.has_value()) << manifest.error().message();
+  auto next_snapshot = FileHelper::MakeFilePath(
+      col_path, FileID::DELETE_FILE,
+      manifest.value()->delete_snapshot_path_suffix() + 1);
+  ASSERT_TRUE(FileHelper::CreateDirectory(next_snapshot));
+  auto status = collection_->close();
+  ASSERT_FALSE(status.ok());
+  ASSERT_NE(status.message().find(next_snapshot), std::string::npos)
+      << status.message();
+  ASSERT_TRUE(FileHelper::RemoveDirectory(next_snapshot));
+
+  ASSERT_NO_FATAL_FAILURE(reopen());
+  ASSERT_NO_FATAL_FAILURE(expect_value("existing", 3));
+  ASSERT_NO_FATAL_FAILURE(expect_value("fresh", 4));
+  SearchQuery query;
+  query.topk_ = 10;
+  query.filter_ = "value < 3";
+  auto stale = collection_->query(query);
+  ASSERT_TRUE(stale.has_value()) << stale.error().message();
+  EXPECT_TRUE(stale.value().empty());
+}
+
 TEST_F(CollectionTest, Feature_Write_InvalidIdRejectsWholeBatch) {
   ASSERT_NO_FATAL_FAILURE(create(make_schema()));
   std::vector<Doc> initial{make_doc("existing", 1)};
@@ -1421,6 +1456,37 @@ TEST_F(CollectionTest, Feature_Upsert_Nullable) {
 }
 
 
+TEST_F(CollectionTest, UpdateAcrossSegmentsUsesPrimaryKeyForReplacement) {
+  auto schema = make_schema();
+  ASSERT_TRUE(schema
+                  .add_field(std::make_shared<FieldSchema>(
+                      "unchanged", DataType::INT32, true))
+                  .ok());
+  ASSERT_NO_FATAL_FAILURE(create(schema));
+  std::vector<Doc> initial{make_doc("target", 1), make_doc("other", 2)};
+  initial[0].set<int32_t>("unchanged", 17);
+  ASSERT_NO_FATAL_FAILURE(expect_write(collection_->insert(initial), 2));
+  // Seal the original rows so the update writes to a different segment.
+  ASSERT_TRUE(collection_->optimize().ok());
+
+  auto other = collection_->fetch({"other"});
+  ASSERT_TRUE(other.has_value()) << other.error().message();
+  ASSERT_NE(other->at("other"), nullptr);
+  std::vector<Doc> update{make_doc("target", 3)};
+  update.front().set_doc_id(other->at("other")->doc_id());
+  ASSERT_NO_FATAL_FAILURE(expect_write(collection_->update(update), 1));
+  ASSERT_NO_FATAL_FAILURE(reopen());
+  ASSERT_NO_FATAL_FAILURE(expect_value("target", 3));
+  ASSERT_NO_FATAL_FAILURE(expect_value("target", 17, "unchanged"));
+  ASSERT_NO_FATAL_FAILURE(expect_value("other", 2));
+  SearchQuery query;
+  query.filter_ = "value = 1";
+  query.topk_ = 1;
+  auto previous = collection_->query(query);
+  ASSERT_TRUE(previous.has_value()) << previous.error().message();
+  EXPECT_TRUE(previous->empty());
+}
+
 TEST_F(CollectionTest, Feature_Update_General) {
   auto func = [&](bool enable_mmap, int doc_count) {
     auto schema = TestHelper::CreateNormalSchema();
@@ -3603,6 +3669,76 @@ TEST_F(CollectionTest, Feature_Fetch_IDMapBatchLookup) {
   EXPECT_EQ(ids, (std::vector<uint64_t>{29, INVALID_DOC_ID, 17, 29}));
 }
 
+TEST_F(CollectionTest, WritesDistinguishInvalidIDMapValuesFromMissingKeys) {
+  ASSERT_NO_FATAL_FAILURE(create(make_schema()));
+  std::vector<Doc> initial{make_doc("mapped", 1)};
+  ASSERT_NO_FATAL_FAILURE(expect_write(collection_->insert(initial), 1));
+  ASSERT_TRUE(collection_->close().ok());
+
+  // Preserve the actual row ID, but make the stored value the wrong length.
+  {
+    auto path = FileHelper::MakeFilePath(col_path, FileID::ID_FILE, 0);
+    rocksdb::DB *raw_db = nullptr;
+    auto opened = rocksdb::DB::Open(rocksdb::Options{}, path, &raw_db);
+    ASSERT_TRUE(opened.ok()) << opened.ToString();
+    std::unique_ptr<rocksdb::DB> db(raw_db);
+    std::string value;
+    ASSERT_TRUE(db->Get({}, "mapped", &value).ok());
+    ASSERT_EQ(value.size(), sizeof(uint64_t));
+    value.push_back('x');
+    ASSERT_TRUE(db->Put({}, "mapped", value).ok());
+  }
+  ASSERT_NO_FATAL_FAILURE(reopen());
+
+  std::vector<Doc> inserted{make_doc("inserted", 2)};
+  ASSERT_NO_FATAL_FAILURE(expect_write(collection_->insert(inserted), 1));
+  auto manifest = VersionManager::Recovery(col_path);
+  ASSERT_TRUE(manifest.has_value()) << manifest.error().message();
+  auto segment = manifest.value()->get_current_version().writing_segment_meta();
+  auto wal = FileHelper::MakeWalPath(col_path, segment->id(),
+       
```

**File**: `tests/db/crash_recovery/write_recovery_test.cc` (modified, +240/-1)
```diff
@@ -17,13 +17,16 @@
 #include <cstdint>
 #include <cstdlib>
 #include <filesystem>
+#include <map>
 #include <string>
 #include <thread>
 #include <vector>
 #include <gtest/gtest.h>
 #include <zvec/db/collection.h>
 #include <zvec/db/doc.h>
 #include <zvec/db/schema.h>
+#include "db/common/file_helper.h"
+#include "db/index/common/version_manager.h"
 #include "tests/test_util.h"
 #include "utility.h"
 
@@ -155,6 +158,7 @@ void RunGeneratorAndCrash(const std::string &start, const std::string &end,
 class CrashRecoveryTest : public ::testing::Test {
  protected:
   void SetUp() override {
+    ::testing::FLAGS_gtest_death_test_style = "threadsafe";
     zvec::test_util::RemoveTestPath("./write_recovery_test_db");
     ASSERT_NO_THROW(data_generator_bin = LocateDataGenerator());
   }
@@ -165,13 +169,248 @@ class CrashRecoveryTest : public ::testing::Test {
 };
 
 
+static CollectionSchema MakeRecoverySchema() {
+  return {collection_name,
+          {std::make_shared<FieldSchema>("value", DataType::INT32, false)}};
+}
+
+static Doc MakeRecoveryDoc(const std::string &key, int32_t value) {
+  Doc doc;
+  doc.set_pk(key);
+  doc.set<int32_t>("value", value);
+  return doc;
+}
+
+static void UpsertDocs(Collection &collection, std::vector<Doc> docs) {
+  auto result = collection.upsert(docs);
+  ASSERT_TRUE(result.has_value()) << result.error().message();
+  ASSERT_EQ(result->size(), docs.size());
+  for (const auto &status : *result) {
+    ASSERT_TRUE(status.ok()) << status.message();
+  }
+}
+
+static void FailWritesBeforeIdMapWrite(Collection &collection,
+                                       std::vector<Doc> docs,
+                                       Operator op = Operator::UPSERT) {
+  auto manifest = VersionManager::Recovery(dir_path);
+  ASSERT_TRUE(manifest.has_value()) << manifest.error().message();
+  auto segment = (*manifest)->get_current_version().writing_segment_meta();
+  auto path = FileHelper::MakeForwardBlockPath(
+      dir_path, segment->id(), segment->writing_forward_block()->id());
+  ASSERT_TRUE(std::filesystem::create_directory(path));
+  auto results = op == Operator::UPDATE ? collection.update(docs)
+                                        : collection.upsert(docs);
+  ASSERT_TRUE(results.has_value()) << results.error().message();
+  ASSERT_EQ(results->size(), docs.size());
+  for (const auto &status : *results) {
+    ASSERT_FALSE(status.ok());
+    ASSERT_NE(status.message().find(path), std::string::npos)
+        << status.message();
+  }
+  ASSERT_TRUE(std::filesystem::remove(path));
+}
+
+static void ExpectRecoveredRows(
+    Collection &collection, const std::map<std::string, int32_t> &expected) {
+  auto stats = collection.stats();
+  ASSERT_TRUE(stats.has_value()) << stats.error().message();
+  EXPECT_EQ(stats->doc_count, expected.size());
+  for (const auto &[key, value] : expected) {
+    auto fetched = collection.fetch({key});
+    ASSERT_TRUE(fetched.has_value()) << fetched.error().message();
+    auto row = fetched->find(key);
+    ASSERT_NE(row, fetched->end()) << key;
+    ASSERT_NE(row->second, nullptr) << key;
+    EXPECT_EQ(row->second->get<int32_t>("value"), value) << key;
+  }
+
+  SearchQuery query;
+  query.topk_ = 10;
+  query.filter_ = "value >= 0";
+  auto rows = collection.query(query);
+  ASSERT_TRUE(rows.has_value()) << rows.error().message();
+  std::map<std::string, int32_t> actual;
+  for (const auto &row : *rows) {
+    auto value = row->get<int32_t>("value");
+    ASSERT_TRUE(value.has_value());
+    EXPECT_TRUE(actual.emplace(row->pk(), *value).second) << row->pk();
+  }
+  EXPECT_EQ(actual, expected);
+}
+
+TEST_F(CrashRecoveryTest, InsertAtBlockRotationSurvivesClose) {
+  const CollectionOptions small_block{false, true, 1};
+  auto created =
+      Collection::CreateAndOpen(dir_path, MakeRecoverySchema(), small_block);
+  ASSERT_TRUE(created.has_value()) << created.error().message();
+  // The first row fills the block. Stop as soon as the next insert succeeds.
+  std::vector<Doc> docs{MakeRecoveryDoc("first", 1),
+                        MakeRecoveryDoc("next", 2)};
+  auto result = (*created)->insert(docs);
+  ASSERT_TRUE(result.has_value()) << result.error().message();
+  ASSERT_EQ(result->size(), 2u);
+  ASSERT_TRUE(result->at(0).ok()) << result->at(0).message();
+  ASSERT_TRUE(result->at(1).ok()) << result->at(1).message();
+  auto status = (*created)->close();
+  ASSERT_TRUE(status.ok()) << status.message();
+
+  auto opened = Collection::Open(dir_path, small_block);
+  ASSERT_TRUE(opened.has_value()) << opened.error().message();
+  ExpectRecoveredRows(**opened, {{"first", 1}, {"next", 2}});
+}
+
+class ReplacementAtBlockRotationTest
+    : public CrashRecoveryTest,
+      public ::testing::WithParamInterface<Operator> {};
+
+TEST_P(ReplacementAtBlockRotationTest, SurvivesProcessExit) {
+  const CollectionOptions small_block{false, true, 1};
+  ASSERT_EXIT(
+      {
+        auto created = Collection::CreateAndOpen(dir_path, MakeRecoverySchem
```

**File**: `tests/db/index/segment/segment_test.cc` (modified, +11/-3)
```diff
@@ -32,6 +32,7 @@
 #include <arrow/table.h>
 #include <gtest/gtest.h>
 #include <zvec/ailego/buffer/block_eviction_queue.h>
+#include "db/common/constants.h"
 #include "db/common/file_helper.h"
 #include "db/index/common/delete_store.h"
 #include "db/index/common/id_map.h"
@@ -126,7 +127,9 @@ TEST_P(SegmentTest, TokenizerFailureBeforeWrite) {
   auto doc = test::TestHelper::CreateDoc(0, *schema_);
   EXPECT_FALSE(segment->insert(doc).ok());
   EXPECT_FALSE(segment->has_record());
-  EXPECT_FALSE(id_map_->has(doc.pk_ref()));
+  uint64_t mapped_id = 0;
+  ASSERT_TRUE(id_map_->get(doc.pk_ref(), &mapped_id).ok());
+  EXPECT_EQ(mapped_id, INVALID_DOC_ID);
 
   auto existing = test::TestHelper::CreateDoc(1, *schema_);
   existing.set_null("content");
@@ -137,10 +140,12 @@ TEST_P(SegmentTest, TokenizerFailureBeforeWrite) {
   const auto old_id = existing.doc_id();
   existing.set<std::string>("content", "replacement");
   EXPECT_FALSE(segment->update(existing).ok());
+  existing.set_doc_id(old_id + 1);
   EXPECT_FALSE(segment->upsert(existing).ok());
+  EXPECT_EQ(existing.doc_id(), old_id + 1);
+  EXPECT_EQ(existing.get_operator(), Operator::UPSERT);
   EXPECT_FALSE(FileHelper::FileExists(wal_path));
-  uint64_t mapped_id;
-  ASSERT_TRUE(id_map_->has(existing.pk_ref(), &mapped_id));
+  ASSERT_TRUE(id_map_->get(existing.pk_ref(), &mapped_id).ok());
   EXPECT_EQ(mapped_id, old_id);
   EXPECT_FALSE(delete_store_->is_deleted(old_id));
   EXPECT_EQ(segment->doc_count(), 1);
@@ -564,12 +569,15 @@ TEST_P(SegmentTest, UpdateDoc) {
 
   // Create a new document to update
   Doc update_doc = test::TestHelper::CreateDoc(5, *schema_);
+  update_doc.set_doc_id(1);
   update_doc.set<std::string>("name", "updated_name");
   update_doc.set<uint32_t>("age", 99);
 
   // Update the document
   auto status = segment->update(update_doc);
   EXPECT_TRUE(status.ok()) << "Update failed: " << status.message();
+  EXPECT_TRUE(delete_store_->is_deleted(5));
+  EXPECT_FALSE(delete_store_->is_deleted(1));
 
   // after update
   count = segment->doc_count(delete_store_->make_filter());
```

---

### Incident Patch 3: `46af9b08` (2026-12-11)
**Commit Message**: fix(sqlengine): align output schemas across multi-segment query plans (#980)

**File**: `src/db/sqlengine/analyzer/query_analyzer.cc` (modified, +11/-6)
```diff
@@ -14,6 +14,7 @@
 
 #include "query_analyzer.h"
 #include <cstddef>
+#include <unordered_set>
 #include <zvec/ailego/logger/logger.h>
 #include <zvec/ailego/pattern/expected.hpp>
 #include <zvec/ailego/utility/string_helper.h>
@@ -206,6 +207,7 @@ Result<QueryInfo::Ptr> QueryAnalyzer::create_queryinfo_from_sqlinfo(
   }
 
   // set select element info
+  std::unordered_set<std::string> seen_select_fields;
   for (const auto &select_elem_info : select_info->selected_elems()) {
     if (select_elem_info->is_empty()) {
       continue;  // leave query_field to be null
@@ -215,24 +217,27 @@ Result<QueryInfo::Ptr> QueryAnalyzer::create_queryinfo_from_sqlinfo(
       query_info->set_asterisk(true);
       for (auto &forward_field : schema.forward_fields()) {
         if (!zvec::FieldSchema::is_vector_field(
-                forward_field->element_data_type())) {
+                forward_field->element_data_type()) &&
+            seen_select_fields.insert(forward_field->name()).second) {
           query_info->add_query_field(std::make_shared<QueryFieldInfo>(
               forward_field->name(), "", "", "", false));
         }
       }
       continue;
     }
 
-    query_info->add_query_field(std::make_shared<QueryFieldInfo>(
-        select_elem_info->field_name(), select_elem_info->alias(),
-        select_elem_info->func_name(), select_elem_info->func_param(),
-        select_elem_info->is_func_param_asterisk()));
+    if (seen_select_fields.insert(select_elem_info->field_name()).second) {
+      query_info->add_query_field(std::make_shared<QueryFieldInfo>(
+          select_elem_info->field_name(), select_elem_info->alias(),
+          select_elem_info->func_name(), select_elem_info->func_param(),
+          select_elem_info->is_func_param_asterisk()));
+    }
   }
 
   if (select_info->include_vector()) {
     query_info->set_include_vector(true);
     for (auto &index_field : schema.vector_fields()) {
-      if (!query_info->exists_in_query_fields(index_field->name())) {
+      if (seen_select_fields.insert(index_field->name()).second) {
         query_info->add_query_field(std::make_shared<QueryFieldInfo>(
             index_field->name(), "", "", "", false));
       }
```

**File**: `src/db/sqlengine/planner/fts_recall_node.cc` (modified, +12/-2)
```diff
@@ -17,6 +17,7 @@
 #include <zvec/ailego/logger/logger.h>
 #include <zvec/db/config.h>
 #include "db/sqlengine/common/util.h"
+#include "db/sqlengine/planner/ops/fetch_vector_op.h"
 
 namespace cp = arrow::compute;
 
@@ -27,12 +28,14 @@ FtsRecallNode::FtsRecallNode(Segment::Ptr segment, QueryInfo::Ptr query_info,
     : segment_(std::move(segment)),
       query_info_(std::move(query_info)),
       doc_filter_(std::move(doc_filter)),
-      fetched_columns_(query_info_->get_all_fetched_scalar_field_names()),
+      fetched_columns_(query_info_->get_selected_scalar_field_names()),
       batch_size_(batch_size) {
   auto table = segment_->fetch(fetched_columns_, std::vector<int>{});
   // Append BM25 score column so downstream fill_doc_score() surfaces it to
   // the Python Doc.score, matching the vector-recall path.
   schema_ = Util::append_field(*table->schema(), FIELD_SCORE, arrow::float32());
+  schema_ =
+      FetchVectorOp::append_vector_schema(*query_info_, std::move(schema_));
 }
 
 arrow::AsyncGenerator<std::optional<cp::ExecBatch>> FtsRecallNode::gen() {
@@ -101,7 +104,14 @@ arrow::AsyncGenerator<std::optional<cp::ExecBatch>> FtsRecallNode::gen() {
           arrow::Status::ExecutionError("add score column failed:",
                                         with_score.status().ToString()));
     }
-    cp::ExecBatch exec_batch(*with_score.ValueUnsafe());
+    record_batch = std::move(with_score.ValueUnsafe());
+    auto vec_status = FetchVectorOp::append_vector_columns(
+        *self->segment_, *self->query_info_, indices, &record_batch);
+    if (!vec_status.ok()) {
+      return arrow::Future<std::optional<cp::ExecBatch>>::MakeFinished(
+          vec_status);
+    }
+    cp::ExecBatch exec_batch(*record_batch);
     return arrow::Future<std::optional<cp::ExecBatch>>::MakeFinished(
         std::move(exec_batch));
   };
```

**File**: `src/db/sqlengine/planner/invert_recall_node.h` (modified, +4/-3)
```diff
@@ -26,11 +26,12 @@ namespace zvec::sqlengine {
 class InvertRecallNode : public std::enable_shared_from_this<InvertRecallNode> {
  public:
   InvertRecallNode(Segment::Ptr segment, QueryInfo::Ptr query_info,
-                   int batch_size)
+                   int batch_size, bool need_extra_columns = true)
       : segment_(std::move(segment)),
         query_info_(std::move(query_info)),
-        // need fetch for forward filter, order by
-        fetched_columns_(query_info_->get_all_fetched_scalar_field_names()),
+        fetched_columns_(need_extra_columns
+                             ? query_info_->get_all_fetched_scalar_field_names()
+                             : query_info_->get_selected_scalar_field_names()),
         seg_filter_(segment_->get_filter()),
         batch_size_(batch_size) {
     auto table = segment_->fetch(fetched_columns_, std::vector<int>{});
```

**File**: `src/db/sqlengine/planner/ops/fetch_vector_op.cc` (modified, +40/-0)
```diff
@@ -125,6 +125,46 @@ Result<std::shared_ptr<arrow::Array>> FetchVectorOp::fetch_sparse_vector(
   return fetch_sparse_vector_helper(indexer.get(), rows.begin(), rows.end());
 }
 
+std::shared_ptr<arrow::Schema> FetchVectorOp::append_vector_schema(
+    const QueryInfo &query_info, std::shared_ptr<arrow::Schema> schema) {
+  if (!query_info.is_include_vector()) {
+    return schema;
+  }
+  for (const auto &field : query_info.selected_vector_fields()) {
+    if (field.field_schema_ptr->is_dense_vector()) {
+      schema = Util::append_field(*schema, field.field_name, arrow::binary());
+    } else {
+      schema =
+          Util::append_field(*schema, field.field_name, Util::sparse_type());
+    }
+  }
+  return schema;
+}
+
+arrow::Status FetchVectorOp::append_vector_columns(
+    const Segment &segment, const QueryInfo &query_info,
+    const std::vector<int> &rows, std::shared_ptr<arrow::RecordBatch> *batch) {
+  if (!query_info.is_include_vector()) {
+    return arrow::Status::OK();
+  }
+  for (const auto &field : query_info.selected_vector_fields()) {
+    Result<std::shared_ptr<arrow::Array>> array_res;
+    if (field.field_schema_ptr->is_dense_vector()) {
+      array_res = fetch_dense_vector(segment, field.field_name, rows);
+    } else {
+      array_res = fetch_sparse_vector(segment, field.field_name, rows);
+    }
+    if (!array_res) {
+      return arrow::Status::ExecutionError("fetch vector failed:",
+                                           array_res.error().c_str());
+    }
+    ARROW_ASSIGN_OR_RAISE(
+        *batch, (*batch)->AddColumn((*batch)->num_columns(), field.field_name,
+                                    std::move(array_res.value())));
+  }
+  return arrow::Status::OK();
+}
+
 std::unique_ptr<cp::FunctionOptions> FetchVectorOp::FunctionOptionsType::Copy(
     const cp::FunctionOptions &) const {
   return std::make_unique<FetchVectorFunctionOptions>();
```

**File**: `src/db/sqlengine/planner/ops/fetch_vector_op.h` (modified, +8/-0)
```diff
@@ -18,6 +18,7 @@
 #include <zvec/db/status.h>
 #include "db/index/column/vector_column/combined_vector_column_indexer.h"
 #include "db/index/segment/segment.h"
+#include "db/sqlengine/analyzer/query_info.h"
 
 namespace zvec::sqlengine {
 
@@ -59,6 +60,13 @@ class FetchVectorOp {
       const Segment &segment, const std::string &vector_name,
       const std::vector<int> &rows);
 
+  static std::shared_ptr<arrow::Schema> append_vector_schema(
+      const QueryInfo &query_info, std::shared_ptr<arrow::Schema> schema);
+
+  static arrow::Status append_vector_columns(
+      const Segment &segment, const QueryInfo &query_info,
+      const std::vector<int> &rows, std::shared_ptr<arrow::RecordBatch> *batch);
+
   static arrow::Status register_op();
 
   class FunctionOptionsType : public cp::FunctionOptionsType {
```

**File**: `src/db/sqlengine/planner/plan_info.h` (modified, +4/-0)
```diff
@@ -37,6 +37,10 @@ class PlanInfo {
     return schema_;
   }
 
+  arrow::acero::Declaration take_plan() {
+    return std::move(plan_);
+  }
+
  private:
   arrow::acero::Declaration plan_;
   std::shared_ptr<arrow::Schema> schema_;
```

**File**: `src/db/sqlengine/planner/query_planner.cc` (modified, +168/-80)
```diff
@@ -344,6 +344,90 @@ Result<PlanInfo::Ptr> QueryPlanner::make_plan(
   return make_physical_plan(segments, trace_id, query_infos);
 }
 
+static Status validate_segment_schemas(
+    const std::vector<PlanInfo::Ptr> &segment_plans) {
+  const auto base_schema = segment_plans.front()->schema();
+  for (size_t idx = 1; idx < segment_plans.size(); ++idx) {
+    const auto seg_schema = segment_plans[idx]->schema();
+    if (!base_schema || !seg_schema ||
+        base_schema->num_fields() != seg_schema->num_fields()) {
+      return Status::InternalError(
+          "Segment plan schema mismatch: segment[0] fields=",
+          base_schema ? base_schema->num_fields() : -1, " vs segment[", idx,
+          "] fields=", seg_schema ? seg_schema->num_fields() : -1);
+    }
+    for (int f = 0; f < base_schema->num_fields(); ++f) {
+      const auto &base_field = base_schema->field(f);
+      const auto &seg_field = seg_schema->field(f);
+      if (base_field->name() != seg_field->name() ||
+          !base_field->type()->Equals(*seg_field->type())) {
+        return Status::InternalError(
+            "Segment plan field mismatch at index ", f, ": segment[0]=(",
+            base_field->name(), ":", base_field->type()->ToString(),
+            ") vs segment[", idx, "]=(", seg_field->name(), ":",
+            seg_field->type()->ToString(), ")");
+      }
+    }
+  }
+  return Status::OK();
+}
+
+Result<std::shared_ptr<arrow::Schema>> append_output_projection(
+    const Segment &seg, QueryInfo &query_info,
+    const std::shared_ptr<arrow::Schema> &input_schema, ac::Declaration *node) {
+  const auto &selected_scalars = query_info.get_selected_scalar_field_names();
+  std::vector<cp::Expression> expressions;
+  std::vector<std::string> names;
+  arrow::FieldVector output_fields;
+  const size_t vector_count = query_info.is_include_vector()
+                                  ? query_info.selected_vector_fields().size()
+                                  : 0;
+  expressions.reserve(selected_scalars.size() + vector_count);
+  names.reserve(selected_scalars.size() + vector_count);
+  output_fields.reserve(selected_scalars.size() + vector_count);
+
+  for (const auto &field_name : selected_scalars) {
+    auto field = input_schema->GetFieldByName(field_name);
+    if (!field) {
+      return tl::make_unexpected(Status::InternalError(
+          "Selected scalar field not found in input schema: ", field_name));
+    }
+    expressions.emplace_back(cp::field_ref(field_name));
+    names.emplace_back(field_name);
+    output_fields.emplace_back(std::move(field));
+  }
+
+  if (query_info.is_include_vector()) {
+    for (const auto &vector_field : query_info.selected_vector_fields()) {
+      auto indexer = seg.get_combined_vector_indexer(vector_field.field_name);
+      if (!indexer) {
+        return tl::make_unexpected(Status::InvalidArgument(
+            "vector indexer not found:", vector_field.field_name));
+      }
+      if (vector_field.field_schema_ptr->is_dense_vector()) {
+        expressions.emplace_back(
+            cp::call("fetch_vector", {cp::field_ref(LOCAL_ROW_ID)},
+                     std::make_shared<FetchVectorOp::Options>(indexer, true)));
+        output_fields.emplace_back(
+            arrow::field(vector_field.field_name, arrow::binary()));
+      } else {
+        expressions.emplace_back(
+            cp::call("fetch_sparse_vector", {cp::field_ref(LOCAL_ROW_ID)},
+                     std::make_shared<FetchVectorOp::Options>(indexer, false)));
+        output_fields.emplace_back(
+            arrow::field(vector_field.field_name, Util::sparse_type()));
+      }
+      names.emplace_back(vector_field.field_name);
+    }
+  }
+
+  *node = ac::Declaration{
+      "project",
+      {std::move(*node)},
+      ac::ProjectNodeOptions{std::move(expressions), std::move(names)}};
+  return arrow::schema(std::move(output_fields));
+}
+
 Result<PlanInfo::Ptr> QueryPlanner::make_physical_plan(
     const std::vector<Segment::Ptr> &segments, const std::string & /*trace_id*/,
     std::vector<sqlengine::QueryInfo::Ptr> *query_infos) {
@@ -354,7 +438,7 @@ Result<PlanInfo::Ptr> QueryPlanner::make_physical_plan(
         Status::InvalidArgument("segment not found:", table_name));
   }
 
-  QueryInfo *query_info = (*query_infos)[0].get();
+  const auto query_info = query_infos->front();
   LOG_DEBUG("Making plan for collection[%s] query_info[%s]", table_name.c_str(),
             query_info->to_string().c_str());
   int topn = query_info->query_topn();
@@ -376,19 +460,16 @@ Result<PlanInfo::Ptr> QueryPlanner::make_physical_plan(
         segment_query_info->invert_cond() != nullptr &&
         segment_query_info->filter_cond() == nullptr;
     if (optimizer) {
-      // Optimize by change query info if needed.
-      if (!optimizer->optimize(segment.get(), segment_query_info.get())) {
-        LOG_DEBUG(
-            "Not optimized. collection[%s] segment[%zu] "
-            "segment_query_info[%s]",
-           
```

**File**: `src/db/sqlengine/planner/vector_recall_node.cc` (modified, +6/-39)
```diff
@@ -33,32 +33,17 @@ namespace zvec::sqlengine {
 
 VectorRecallNode::VectorRecallNode(Segment::Ptr segment,
                                    QueryInfo::Ptr query_info,
-                                   DocFilter::Ptr doc_filter, int batch_size,
-                                   bool single_stage_search)
+                                   DocFilter::Ptr doc_filter, int batch_size)
     : segment_(std::move(segment)),
       query_info_(std::move(query_info)),
       doc_filter_(doc_filter),
       batch_size_(batch_size),
-      // need fetch filter fields if single stage search, otherwise only fetch
-      // selectd scalar fields, as forward filter is already performed and order
-      // by only support vector score
-      fetched_columns_(single_stage_search
-                           ? query_info_->get_all_fetched_scalar_field_names()
-                           : query_info_->get_selected_scalar_field_names()) {
+      fetched_columns_(query_info_->get_selected_scalar_field_names()) {
   auto table = segment_->fetch(fetched_columns_, std::vector<int>{});
   schema_ = table->schema();
   schema_ = Util::append_field(*schema_, FIELD_SCORE, arrow::float32());
-  if (query_info_->is_include_vector()) {
-    for (auto &field : query_info_->selected_vector_fields()) {
-      if (field.field_schema_ptr->is_dense_vector()) {
-        schema_ =
-            Util::append_field(*schema_, field.field_name, arrow::binary());
-      } else {
-        schema_ =
-            Util::append_field(*schema_, field.field_name, Util::sparse_type());
-      }
-    }
-  }
+  schema_ =
+      FetchVectorOp::append_vector_schema(*query_info_, std::move(schema_));
   if (query_info_->group_by()) {
     schema_ = Util::append_field(*schema_, FIELD_GROUP_ID, arrow::utf8());
   }
@@ -248,26 +233,8 @@ VectorRecallNode::State::collect_batch() {
       record_batch->AddColumn(record_batch->num_columns(), FIELD_SCORE,
                               score_array.MoveValueUnsafe()));
 
-  if (self_->query_info_->is_include_vector()) {
-    for (auto &field : self_->query_info_->selected_vector_fields()) {
-      Result<std::shared_ptr<arrow::Array>> array_res;
-      if (field.field_schema_ptr->is_dense_vector()) {
-        array_res = FetchVectorOp::fetch_dense_vector(
-            *self_->segment_, field.field_name, indices);
-      } else {
-        array_res = FetchVectorOp::fetch_sparse_vector(
-            *self_->segment_, field.field_name, indices);
-      }
-      if (!array_res) {
-        return arrow::Status::ExecutionError("fetch vector failed:",
-                                             array_res.error().c_str());
-      }
-      ARROW_ASSIGN_OR_RAISE(
-          record_batch,
-          record_batch->AddColumn(record_batch->num_columns(), field.field_name,
-                                  std::move(array_res.value())));
-    }
-  }
+  ARROW_RETURN_NOT_OK(FetchVectorOp::append_vector_columns(
+      *self_->segment_, *self_->query_info_, indices, &record_batch));
 
   if (self_->query_info_->group_by()) {
     auto group_id_array = group_id_builder.Finish();
```

#### Recent Merged Pull Requests:
- **PR #986** (closed): ci: replace pull_request_target auto-assign workflows with scheduled workflow (@zhourrr)
- **PR #985** (2026-12-11): fix(buffer): relay ExternalCache loader-slot wakeups to prevent deadlock (@iaojnh)
- **PR #980** (2026-12-11): fix(sqlengine): align output schemas across multi-segment query plans (@zhourrr)
- **PR #976** (2026-12-10): docs(readme): split official and community SDKs (@chinaux)
- **PR #971** (2026-12-09): perf(fts): vectorize bitpacked postings on ARM64 (@egolearner)
- **PR #970** (2026-12-11): fix(core): bound index unpacking and validate packed layouts (@egolearner)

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

## X. buffer): relay ExternalCache loader-slot wakeups to prevent deadlock

**RULE**:
When implementing operations in `src/include/zvec/ailego/buffer/external_cache.h`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in alibaba/zvec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2c9b4849`: buffer): relay ExternalCache loader-slot wakeups to prevent deadlock. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/include/zvec/ailego/buffer/external_cache.h`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    // Pass the loader-slot notification to the next waiter if a woken thread
    // exits or joins an in-flight load without consuming the freed slot.
    struct SlotWakeupRelay {
      ExternalCache &cache;
      std::unique_lock<Mutex> &lock;
      bool pending{false};

      void relay_locked() {
        if (!pending) return;
        pending = false;
        if (cache.active_loads_ < cache.max_concurrent_loads_ &&
            cache.loader_slot_waiters_ != 0) {
          cache.loader_slot_cv_.notify_one();
        }
      }

      ~SlotWakeupRelay() {
        if (!pending) return;
        bool wake_next = false;
        if (lock.owns_lock()) {
          wake_next = cache.active_loads_ < cache.max_concurrent_loads_ &&
                      cache.loader_slot_waiters_ != 0;
          lock.unlock();
        }
        if (wake_next) {
          cache.loader_slot_cv_.notify_one();
        }
      }
    } slot_wakeup{*this, lock};

          slot_wakeup.relay_locked();
          slot_wakeup.pending = false;
          const bool wake_next = slot_wakeup.pending &&
                                 active_loads_ < max_concurrent_loads_ &&
                                 loader_slot_waiter
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
      loader_slot_cv_.wait(lock);
      loader_slot_cv_.notify_one();
    loader_slot_cv_.notify_one();
      loader_slot_cv_.notify_one();
    loader_slot_cv_.notify_one();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2c9b4849` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
