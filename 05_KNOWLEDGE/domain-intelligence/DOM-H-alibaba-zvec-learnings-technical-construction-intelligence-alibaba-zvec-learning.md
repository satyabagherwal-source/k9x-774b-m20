# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: alibaba-zvec-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "alibaba-zvec-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T05:12:44.397Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-alibaba-zvec-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alibaba-zvec-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T05:12:44.397Z`  
> **Learning ID**: `LEARN-EVO-alibaba-zvec-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from alibaba-zvec-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/alibaba-zvec-learnings.md`  
> **Source**: github ([https://github.com/alibaba/zvec](https://github.com/alibaba/zvec))  
> **Source Version**: `77cb6a06`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T05:12:34.522Z  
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
> **Harvest Timestamp**: 2026-12-22T05:12:34.516Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `alibaba/zvec`
- **Description**: A lightweight, lightning-fast, in-process vector database
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 16362 stars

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

// Nonempty only for a build that opted in to Buffer Pool workspaces.
inline const std::string CLUSTER_TRAINING_STORAGE_PATH =
    "zvec.cluster.training.storage_path";
// True when cluster workspaces should be charged against MemoryLimitPool.
inline const std::string CLUSTER_BUDGET_WORKSPACE =
    "zvec.cluster.budget_workspace";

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
 
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #984** (2026-12-14): **[Bug] Repeated multi-segment scalar Top 10 queries can abort in Arrow plan completion on macOS arm64**
  *Symptoms*: Repeated unfiltered scalar Top 10 queries can terminate a read-only C++ client on macOS arm64. I reproduced the same crash on upstream main at `e3e5140d` and on two revisions of #980. The client issues one query at a time and never writes during the run.  ### Reproduction  1. Build in CMake Release mode. On the affected machine I used an Apple M3 Pro, macOS 27.2.1, Apple Clang 21 and the bundled Arrow 21. Set `GlobalConfig::ConfigData::query_thread_count` to 4. 2. Create a collection with a non-nullable 32-dimensional FP32 Flat/L2 field, a non-nullable INT32 field `serial`, two range-indexed fields (INT64 and a 1 KiB string) and an FTS string field. Set `schema.set_max_doc_count_per_segment(1024)`. Insert eight batches of 1,024 documents, using `std::to_string(i)` as the primary key and `i` as `serial` for rows 0–8191. After each batch create and release a collection iterator to seal the segment. Call `optimize(OptimizeOptions{1})`, then close the collection. The benchmark verified eight nonempty persisted segments with 1,024 rows each. 3. In a fresh process open the fixture read-only with mmap and run the loop below. Repeat the process because the failure is intermittent. No vector, text search or predicate is required in the query.  ```cpp auto opened = Collection::Open(path, CollectionOptions{true, true}); if (!opened) throw std::runtime_error(opened.error().c_str()); auto collection = *opened; for (int i = 0; i < 304; ++i) {   SearchQuery q;   q.topk_ = 10;   q.output_fie

- **Issue #983** (2026-12-11): **[Bug] optimize() can return another document’s vector after merging segments with trailing NULL vectors**
  *Symptoms*: After `optimize()` merges two segments, a primary-key fetch can return a vector belonging to a different document. The following reproduces with the public C++ `Collection` API, using inserts only. The schema has no full-text index.  ### Reproduction  1. Create a writable collection with a nullable 4-dimensional `VECTOR_FP32` field named `vec` and a Flat/L2 index. 2. Insert primary key `"0"` with `vec = [1,0,0,0]`, then `"1"` with `vec` omitted. For an omitted vector, skip `Doc::set` for that field. 3. Call `collection->create_iterator()` and let the iterator go out of scope. This seals the first segment. 4. Insert `"2"` with `vec = [3,0,0,0]`, then `"3"` with `vec` omitted. 5. Fetch `"2"` using `collection->fetch({"2"}, std::nullopt, true)`. Its vector is `[3,0,0,0]`. 6. Call `collection->optimize(OptimizeOptions{1})`. It succeeds. Fetch primary keys `"0"`, `"1"` and `"2"` individually with vectors enabled.  | Primary key | Expected after optimize | Observed after optimize | | --- | --- | --- | | `"0"` | `[1,0,0,0]` | `[1,0,0,0]` | | `"1"` | Document with `vec` absent | Document with `[3,0,0,0]`, the vector inserted for `"2"` | | `"2"` | Document with `[3,0,0,0]` | Fetch reports success and the map contains `"2"`, but its document pointer is null |  Reproduced on macOS arm64 in a Debug build based on `132086d6` (#980). This reproduction reads by primary key and does not use the FTS projection described in #982. Related nullable-vector reports include #691 and #791. 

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

### Incident Patch 1: `99dbc122` (2026-12-21)
**Commit Message**: fix(db): harden FTS/segment concurrency, DDL scan, and GroupBy validation (#1016)

**File**: `src/db/collection.cc` (modified, +103/-54)
```diff
@@ -62,12 +62,12 @@
 #include "db/index/segment/segment.h"
 #include "db/index/segment/segment_helper.h"
 #include "db/index/segment/segment_manager.h"
+#include "db/sqlengine/analyzer/query_analyzer.h"
 #include "db/sqlengine/sqlengine.h"
 #include "zvec/core/interface/index.h"
 
 namespace zvec {
 
-
 enum class WriteMode : uint8_t {
   UNDEFINED = 0,
   INSERT,
@@ -2315,21 +2315,35 @@ Result<DocPtrList> CollectionImpl::query_unsafe(
     }
   }
 
-  auto segments = get_all_segments();
-  // FTS expressions still require validation when the collection is empty.
-  if (segments.empty() && !query.target_.get_fts_clause()) {
-    return DocPtrList();
+  const SearchQuery *exec_query = &query;
+  std::optional<SearchQuery> sanitized_query;
+  if (need_sanitize) {
+    // Sparse needs sanitization: make a mutable copy and sort indices in place.
+    sanitized_query.emplace(query);
+    auto ss = sanitize_sparse_vector(sanitized_query->target_, field_schema);
+    CHECK_RETURN_STATUS_EXPECTED(ss);
+    exec_query = &sanitized_query.value();
   }
 
-  if (!need_sanitize) {
-    return sql_engine_->execute(schema_, query, segments);
-  }
+  for (int attempt = 0; attempt < 2; ++attempt) {
+    const bool started_without_deletions =
+        !options_.read_only_ && delete_store_ && delete_store_->empty();
+    auto segments = get_all_segments();
+    // FTS expressions still require validation when the collection is empty.
+    if (segments.empty() && !exec_query->target_.get_fts_clause()) {
+      return DocPtrList();
+    }
 
-  // Sparse needs sanitization: make a mutable copy and sort indices in place.
-  SearchQuery sanitized_query = query;
-  auto ss = sanitize_sparse_vector(sanitized_query.target_, field_schema);
-  CHECK_RETURN_STATUS_EXPECTED(ss);
-  return sql_engine_->execute(schema_, std::move(sanitized_query), segments);
+    auto result = sql_engine_->execute(schema_, *exec_query, segments);
+    if (attempt == 0 && result.has_value() && started_without_deletions &&
+        !delete_store_->empty()) {
+      // The first deletion arrived while this query ran unfiltered; reacquire
+      // segments and rebuild the whole plan once with active delete filters.
+      continue;
+    }
+    return result;
+  }
+  return tl::make_unexpected(Status::InternalError("Query execution failed"));
 }
 
 Result<DocPtrList> CollectionImpl::query_unsafe(const MultiQuery &query) const {
@@ -2379,42 +2393,58 @@ Result<DocPtrList> CollectionImpl::query_unsafe(const MultiQuery &query) const {
     field_schemas.push_back(std::move(field_ptr));
   }
 
-  auto segments = get_all_segments();
-
-  auto execute_query = [&](SearchQuery &pending) -> Result<DocPtrList> {
-    auto engine = sqlengine::SQLEngine::create(std::make_shared<Profiler>());
-    return engine->execute(schema_, std::move(pending), segments);
-  };
+  std::vector<DocPtrList> query_results;
+  for (int attempt = 0; attempt < 2; ++attempt) {
+    const bool started_without_deletions =
+        !options_.read_only_ && delete_store_ && delete_store_->empty();
+    auto segments = get_all_segments();
+
+    auto execute_query = [&](const SearchQuery &pending) -> Result<DocPtrList> {
+      try {
+        auto engine =
+            sqlengine::SQLEngine::create(std::make_shared<Profiler>());
+        return engine->execute(schema_, pending, segments);
+      } catch (const std::bad_alloc &) {
+        return tl::make_unexpected(
+            Status(StatusCode::RESOURCE_EXHAUSTED, std::string{}));
+      }
+    };
 
-  std::vector<Result<DocPtrList>> results(pending_queries.size());
+    std::vector<Result<DocPtrList>> results(pending_queries.size());
 
-  // Single-segment queries have no segment-level fanout; multi-segment queries
-  // already use the query pool per sub-query.
-  if (segments.size() == 1) {
-    auto group = GlobalResource::Instance().query_thread_pool()->make_group();
-    for (size_t i = 0; i < pending_queries.size(); ++i) {
-      group->execute(
-          [&, i]() { results[i] = execute_query(pending_queries[i]); });
+    // Single-segment queries have no segment-level fanout; multi-segment
+    // queries already use the query pool per sub-query.
+    if (segments.size() == 1) {
+      auto group = GlobalResource::Instance().query_thread_pool()->make_group();
+      for (size_t i = 0; i < pending_queries.size(); ++i) {
+        group->execute(
+            [&, i]() { results[i] = execute_query(pending_queries[i]); });
+      }
+      group->wait_finish();
+    } else {
+      for (size_t i = 0; i < pending_queries.size(); ++i) {
+        results[i] = execute_query(pending_queries[i]);
+      }
     }
-    group->wait_finish();
-  } else {
+
+    query_results.clear();
+    query_results.reserve(pending_queries.size());
     for (size_t i = 0; i < pending_queries.size(); ++i) {
-      results[i] = execute_query(pending_queries[i]);
+      if (!results[i]) {
+        return tl::make_unexpected(results[i].error());
+      }
+      query_resul
```

**File**: `src/db/common/rocksdb_context.cc` (modified, +4/-4)
```diff
@@ -377,9 +377,9 @@ Status RocksdbContext::close() {
   }
 
   delete_cf_handles();
+  auto db = std::move(db_);
 
-  if (auto s = db_->Close(); s.ok()) {
-    db_.reset();
+  if (auto s = db->Close(); s.ok()) {
     LOG_DEBUG("Closed RocksDB[%s]", db_path_.c_str());
     return Status::OK();
   } else {
@@ -682,14 +682,14 @@ rocksdb::Status RocksdbContext::compact_cf(rocksdb::ColumnFamilyHandle *cf,
 
 
 void RocksdbContext::delete_cf_handles() {
+  auto handles = std::move(cf_handles_);
   if (db_ != nullptr) {
-    for (auto cf : cf_handles_) {
+    for (auto cf : handles) {
       if (cf != nullptr) {
         db_->DestroyColumnFamilyHandle(cf);
       }
     }
   }
-  cf_handles_.clear();
 }
 
 
```

**File**: `src/db/index/column/fts_column/fts_indexer.cc` (modified, +7/-1)
```diff
@@ -23,7 +23,13 @@
 namespace zvec {
 
 FtsIndexer::~FtsIndexer() {
-  close();
+  try {
+    close();
+  } catch (const std::exception &e) {
+    LOG_ERROR("FtsIndexer: exception during destructor close: %s", e.what());
+  } catch (...) {
+    LOG_ERROR("FtsIndexer: unknown exception during destructor close");
+  }
 }
 
 FtsIndexer::Ptr FtsIndexer::CreateAndOpen(const std::string &working_dir,
```

**File**: `src/db/index/column/fts_column/iterator/fts_candidate_iterator.cc` (modified, +5/-0)
```diff
@@ -37,6 +37,11 @@ uint32_t CandidateDocIterator::next_doc() {
 }
 
 uint32_t CandidateDocIterator::advance(uint32_t target) {
+  // If already positioned at or past target (or exhausted), stay put so
+  // repeated advance(cur_doc) calls from ConjunctionIterator do not skip cur.
+  if (pos_ > 0 && cached_doc_id_ >= target) {
+    return cached_doc_id_;
+  }
   // Start from pos_: everything before it is already consumed.
   auto begin = ids_.begin() + pos_;
   auto it = std::lower_bound(begin, ids_.end(), target);
```

**File**: `src/db/index/column/vector_column/engine_helper.hpp` (modified, +3/-4)
```diff
@@ -34,17 +34,16 @@ class ProximaEngineHelper {
  public:
   static Result<vector_column_params::VectorDataBuffer>
   move_from_engine_vector_buffer(
-      const core_interface::VectorDataBuffer &&vector_data_buffer,
-      bool is_sparse) {
+      core_interface::VectorDataBuffer &&vector_data_buffer, bool is_sparse) {
     if (is_sparse) {
-      auto sparse_vector_buffer = std::get<core_interface::SparseVectorBuffer>(
+      auto &sparse_vector_buffer = std::get<core_interface::SparseVectorBuffer>(
           vector_data_buffer.vector_buffer);
       return vector_column_params::VectorDataBuffer{
           vector_column_params::SparseVectorBuffer{
               std::move(sparse_vector_buffer.indices),
               std::move(sparse_vector_buffer.values)}};
     }
-    auto dense_vector_buffer = std::get<core_interface::DenseVectorBuffer>(
+    auto &dense_vector_buffer = std::get<core_interface::DenseVectorBuffer>(
         vector_data_buffer.vector_buffer);
     return vector_column_params::VectorDataBuffer{
         vector_column_params::DenseVectorBuffer{
```

**File**: `src/db/index/common/delete_store.h` (modified, +5/-5)
```diff
@@ -74,7 +74,7 @@ class DeleteStore : public std::enable_shared_from_this<DeleteStore> {
   Status load(const std::string &file_path) {
     Status status = bitmap_.deserialize(file_path);
     if (status.ok()) {
-      empty_.store(bitmap_.cardinality() == 0, std::memory_order_relaxed);
+      empty_.store(bitmap_.cardinality() == 0, std::memory_order_release);
       LOG_INFO("Opened delete store, count[%lu]", bitmap_.cardinality());
     } else {
       LOG_ERROR("Failed to load delete store from file[%s]", file_path.c_str());
@@ -110,7 +110,7 @@ class DeleteStore : public std::enable_shared_from_this<DeleteStore> {
 
   void mark_deleted(uint64_t doc_id) {
     bitmap_.add(doc_id);
-    empty_.store(false, std::memory_order_relaxed);
+    empty_.store(false, std::memory_order_release);
     modified_since_last_flush_ = true;
   }
 
@@ -119,7 +119,7 @@ class DeleteStore : public std::enable_shared_from_this<DeleteStore> {
   }
 
   std::shared_ptr<IndexFilter> make_filter() const {
-    return empty_.load(std::memory_order_relaxed)
+    return empty_.load(std::memory_order_acquire)
                ? nullptr
                : std::make_shared<Filter>(shared_from_this());
   };
@@ -147,13 +147,13 @@ class DeleteStore : public std::enable_shared_from_this<DeleteStore> {
   Ptr clone() const {
     auto ptr = std::make_shared<DeleteStore>(collection_name_);
     ptr->bitmap_ = bitmap_;
-    ptr->empty_.store(bitmap_.cardinality() == 0, std::memory_order_relaxed);
+    ptr->empty_.store(bitmap_.cardinality() == 0, std::memory_order_release);
     ptr->modified_since_last_flush_ = false;
     return ptr;
   }
 
   bool empty() const {
-    return empty_.load(std::memory_order_relaxed);
+    return empty_.load(std::memory_order_acquire);
   }
 
  private:
```

**File**: `src/db/index/common/index_params.cc` (modified, +6/-2)
```diff
@@ -269,8 +269,12 @@ FtsIndexParams::FtsIndexParams(FtsIndexParams &&other) noexcept
 
 FtsIndexParams::~FtsIndexParams() {
   if (state_ && state_->pipeline && state_->pipeline->valid()) {
-    auto internal = to_internal(*this);
-    fts::TokenizerPipelineManager::Instance().release(internal);
+    try {
+      auto internal = to_internal(*this);
+      fts::TokenizerPipelineManager::Instance().release(internal);
+    } catch (...) {
+      // Destructors must never throw on OOM while releasing cached pipelines.
+    }
   }
 }
 
```

**File**: `src/db/index/segment/segment.cc` (modified, +270/-57)
```diff
@@ -25,6 +25,7 @@
 #include <new>
 #include <numeric>
 #include <optional>
+#include <set>
 #include <stdexcept>
 #include <string>
 #include <string_view>
@@ -465,7 +466,7 @@ class SegmentImpl : public Segment,
   Status open_fts_indexers(bool create);
   Status close_fts_indexers();
   Status flush_fts_indexers();
-  Status dump_fts_indexers();
+  static Status dump_fts_indexers(const FtsIndexer::Ptr &fts_indexer);
 
   Status insert_array_to_invert_indexer(
       const FieldSchema::Ptr &schema,
@@ -558,6 +559,10 @@ class SegmentImpl : public Segment,
   IDMap::Ptr id_map_;
   DeleteStore::Ptr delete_store_;
 
+  // Leaf lock for doc_ids_ mutations and lock-free-of-seg_mtx_ point lookups
+  // in get_global_doc_id(). Lock order: seg_mtx_ -> doc_ids_mtx_. Never hold
+  // doc_ids_mtx_ while acquiring any other lock or awaiting FTS iterators.
+  mutable std::shared_mutex doc_ids_mtx_;
   // Maps segment-local doc ID (array index) to global doc ID (stored value)
   std::vector<uint64_t> doc_ids_;
 
@@ -576,11 +581,21 @@ class SegmentImpl : public Segment,
   WalFilePtr retired_wal_{nullptr};
 
   bool sealed_{false};
+  bool sealing_{false};
 
-  // Single lock for all mutable segment state: doc_ids_, the forward stores,
-  // the indexer maps, the column set and the block metadata. Write paths take
-  // it exclusive, read accessors shared. Public entries lock; the *_unsafe
-  // helpers and the memory-component rebuild assume the caller holds it.
+  // Segment-level lock for mutable segment state: the forward stores, the
+  // indexer maps, the column set, the block metadata, and sealing_/sealed_.
+  // Write paths take it exclusive, read accessors shared. Public entries lock;
+  // the *_unsafe helpers and the memory-component rebuild assume the caller
+  // holds it.
+  //
+  // Lock order: seg_mtx_ -> doc_ids_mtx_. Mutations to doc_ids_ hold both
+  // exclusive seg_mtx_ and exclusive doc_ids_mtx_, while get_global_doc_id()
+  // takes only shared doc_ids_mtx_ (never seg_mtx_). dump() releases seg_mtx_
+  // while sealing FTS indexers (with sealing_ == true blocking mutators) so
+  // in-flight FTS filter callbacks can safely acquire shared seg_mtx_.
+  // Note: doc_count() reads doc_ids_ without locking and relies on caller
+  // synchronization (Collection::write_mtx_ or sealed-segment immutability).
   mutable std::shared_mutex seg_mtx_;
 
   static constexpr size_t INVALID_CHUNK_LAYOUT_ID =
@@ -621,7 +636,8 @@ class SegmentImpl::CombinedRecordBatchReader : public arrow::RecordBatchReader {
  public:
   CombinedRecordBatchReader(
       std::vector<std::shared_ptr<arrow::RecordBatchReader>> readers,
-      const std::vector<std::string> &columns);
+      const std::vector<std::string> &columns,
+      const std::shared_ptr<arrow::Schema> &target_schema);
 
   ~CombinedRecordBatchReader() override;
 
@@ -1122,7 +1138,10 @@ Status SegmentImpl::internal_insert(Doc &doc, uint64_t previous_id) {
   mem_block.max_doc_id_ = g_doc_id;
   mem_block.doc_count_ = mem_block.doc_count_ + 1;
 
-  doc_ids_.push_back(g_doc_id);
+  {
+    std::lock_guard<std::shared_mutex> doc_id_lock(doc_ids_mtx_);
+    doc_ids_.push_back(g_doc_id);
+  }
 
   return Status::OK();
 }
@@ -1143,6 +1162,9 @@ Status SegmentImpl::internal_delete(const Doc &doc) {
 
 Status SegmentImpl::insert(Doc &doc) {
   std::lock_guard lock(seg_mtx_);
+  if (sealing_) {
+    return Status::NotSupported("Segment is being dumped.");
+  }
 
   uint64_t existing_id;
   auto s = id_map_->get(doc.pk_ref(), &existing_id);
@@ -1163,6 +1185,9 @@ Status SegmentImpl::insert(Doc &doc) {
 
 Status SegmentImpl::update(Doc &doc, uint64_t previous_id) {
   std::lock_guard lock(seg_mtx_);
+  if (sealing_) {
+    return Status::NotSupported("Segment is being dumped.");
+  }
   if (previous_id == INVALID_DOC_ID) {
     auto s = id_map_->get(doc.pk_ref(), &previous_id);
     CHECK_RETURN_STATUS(s);
@@ -1183,6 +1208,9 @@ Status SegmentImpl::update(Doc &doc, uint64_t previous_id) {
 
 Status SegmentImpl::upsert(Doc &doc) {
   std::lock_guard lock(seg_mtx_);
+  if (sealing_) {
+    return Status::NotSupported("Segment is being dumped.");
+  }
 
   uint64_t previous_id;
   auto s = id_map_->get(doc.pk_ref(), &previous_id);
@@ -1207,6 +1235,9 @@ Status SegmentImpl::upsert(Doc &doc) {
 
 Status SegmentImpl::Delete(const std::string &pk) {
   std::lock_guard lock(seg_mtx_);
+  if (sealing_) {
+    return Status::NotSupported("Segment is being dumped.");
+  }
 
   uint64_t g_doc_id;
   auto s = id_map_->get(pk, &g_doc_id);
@@ -1234,6 +1265,9 @@ Status SegmentImpl::Delete(const std::string &pk) {
 // Note: Here we have no way to determine if g_doc_id is valid
 Status SegmentImpl::Delete(uint64_t g_doc_id) {
   std::lock_guard lock(seg_mtx_);
+  if (sealing_) {
+    return Status::NotSupported("Segment is being dumped.");
+  }
   if (delete_store_->is_deleted(g_doc_id)) {
     return Status::NotFound("g_doc_id:", g_doc_id, " already deleted");
   }
@@ -1900,7 +1934,10 @@ Inverted
```

---

### Incident Patch 2: `67e3c08d` (2026-12-21)
**Commit Message**: fix(ailego): synchronize last-pin release with eviction requeue failures (#1020)

**File**: `src/ailego/buffer/vector_page_table.cc` (modified, +238/-198)
```diff
@@ -619,19 +619,32 @@ void VectorPageTable::discard_unused_tail(size_t new_entry_num) {
 char *VectorPageTable::acquire_block(block_id_t block_id, bool record_reuse) {
   assert(block_id < entry_num_.load(std::memory_order_relaxed));
   Entry &e = entry_at(block_id);
-  // Pin only resident pages; negative values are transition sentinels.
+  // Pinning a recoverable page also transfers responsibility to its last pin.
   int count = e.ref_count.load(std::memory_order_acquire);
-  while (ailego_likely(count >= 0)) {
-    if (e.ref_count.compare_exchange_weak(count, count + 1,
+  for (;;) {
+    int pinned;
+    if (ailego_likely(count >= 0)) {
+      pinned = count + 1;
+    } else if (count == kRecoverableRefCount) {
+      pinned = 1;
+    } else {
+      return nullptr;
+    }
+    if (e.ref_count.compare_exchange_weak(count, pinned,
                                           std::memory_order_acquire,
                                           std::memory_order_relaxed)) {
       if (record_reuse) {
         const uint32_t sample = next_hit_sample();
+        // Every hit-counter sample is also a reuse-policy sample.
+        constexpr uint32_t kReuseMask = kReusePolicySampleRate - 1;
+        static_assert(((kHitSampleRate - 1) & kReuseMask) == kReuseMask);
+        if ((sample & kReuseMask) != 0) {
+          return e.buffer.load(std::memory_order_acquire);
+        }
         // Reuse policy is approximate: a genuinely hot page is sampled
         // quickly, while the common hit path avoids repeated atomic metadata
         // updates. Also stop policy work after pressure has subsided.
-        if ((sample & (kReusePolicySampleRate - 1)) == 0 &&
-            adaptive_priority_enabled_ &&
+        if (adaptive_priority_enabled_ &&
             has_evicted_.load(std::memory_order_relaxed)) {
           const uint8_t ghost_state =
               e.ghost_state.load(std::memory_order_relaxed);
@@ -643,7 +656,7 @@ char *VectorPageTable::acquire_block(block_id_t block_id, bool record_reuse) {
           // one sampled reuse can validate its renewed hot history.
           const bool needs_policy_update =
               ghost_state == kGhostAdmitted || priority < kNormalPriority;
-          if (needs_policy_update &&
+          if (ailego_unlikely(needs_policy_update) &&
               MemoryLimitPool::get_instance().under_cache_pressure()) {
             // A sampled reuse after ghost admission validates that the page is
             // still hot. Its next protected residency may leave another ghost.
@@ -672,7 +685,6 @@ char *VectorPageTable::acquire_block(block_id_t block_id, bool record_reuse) {
       return e.buffer.load(std::memory_order_acquire);
     }
   }
-  return nullptr;
 }
 
 VectorPageTable::LoadClaimResult VectorPageTable::try_claim_block_load(
@@ -681,7 +693,7 @@ VectorPageTable::LoadClaimResult VectorPageTable::try_claim_block_load(
   Entry &entry = entry_at(block_id);
   int state = entry.ref_count.load(std::memory_order_acquire);
   while (true) {
-    if (state >= 0) {
+    if (state >= 0 || state == kRecoverableRefCount) {
       return LoadClaimResult::kResident;
     }
     if (state == kLoadingRefCount) {
@@ -709,7 +721,7 @@ bool VectorPageTable::wait_for_block_transition(block_id_t block_id) const {
   static constexpr auto kHardTimeout = std::chrono::seconds(30);
   while (true) {
     const int state = entry.ref_count.load(std::memory_order_acquire);
-    if (state != kLoadingRefCount && state != kEvictingRefCount) {
+    if (state != kLoadingRefCount && !is_evicting_state(state)) {
       return true;
     }
 
@@ -790,16 +802,11 @@ char *VectorPageTable::publish_claimed_block(block_id_t block_id, char *buffer,
   }
   register_loaded_block(block_id);
   entry.buffer.store(buffer, std::memory_order_release);
-  entry.in_evict_queue.store(true, std::memory_order_relaxed);
+  // The install pin must be visible to a concurrent failure notification.
   entry.ref_count.store(1, std::memory_order_release);
+  entry.in_evict_queue.store(true, std::memory_order_release);
 
-  BlockEvictionQueue::BlockType block;
-  block.owner = this;
-  block.owner_key = block_id;
-  block.version = owner_version_;
-  if (!BlockEvictionQueue::get_instance().add_single_block(
-          block, static_cast<int>(
-                     entry.evict_priority.load(std::memory_order_relaxed)))) {
+  if (!enqueue_block(block_id)) {
     // The final release will take the rare fallback registration path.
     eviction_requeue_failed(block_id, owner_version_);
   }
@@ -839,31 +846,103 @@ bool VectorPageTable::cancel_block_load(block_id_t block_id) {
                                                  std::memory_order_relaxed);
 }
 
-void VectorPageTable::release_block(block_id_t block_id) {
-  assert(block_id < entry_num_.load(std::memory_order_relaxed));
-  Entry &e = entry_at(block_id);
+bool VectorPageTable::enqueue_block(block_id_t block_id) {
+  BlockEvictionQueue::BlockType block;
+  block.owner = this;
+  blo
```

**File**: `src/include/zvec/ailego/buffer/vector_page_table.h` (modified, +24/-7)
```diff
@@ -168,13 +168,7 @@ class ZVEC_AILEGO_API VectorPageTable : public EvictableBlockOwner {
                                version_t version) override {
     if (version == owner_version_ &&
         owner_key < entry_num_.load(std::memory_order_acquire)) {
-      eviction_recovery_needed_.store(true, std::memory_order_release);
-      Entry &e = entry_at(owner_key);
-      e.in_evict_queue.store(false, std::memory_order_relaxed);
-      // Reclaim released pages whose queue slot was consumed.
-      if (e.ref_count.load(std::memory_order_acquire) == 0) {
-        (void)do_evict_block(owner_key, /*force=*/false);
-      }
+      handle_unqueued_block(owner_key, /*enqueue_failed=*/true);
     }
   }
 
@@ -449,6 +443,18 @@ class ZVEC_AILEGO_API VectorPageTable : public EvictableBlockOwner {
   static constexpr int kUnloadedRefCount = std::numeric_limits<int>::min();
   static constexpr int kLoadingRefCount = kUnloadedRefCount + 1;
   static constexpr int kEvictingRefCount = std::numeric_limits<int>::min() / 2;
+  // A failed requeue asks the exclusive owner to recheck membership.
+  static constexpr int kEvictingUnqueuedRefCount = kEvictingRefCount + 1;
+  // Only the dirty check is allowed here. Last releasers retry this state.
+  static constexpr int kReclaimingCleanRefCount = kEvictingRefCount + 2;
+  // Resident and unpinned. Unlike ordinary zero, recovery may claim it.
+  static constexpr int kRecoverableRefCount = -1;
+
+  static bool is_evicting_state(int state) {
+    return state == kEvictingRefCount || state == kEvictingUnqueuedRefCount ||
+           state == kReclaimingCleanRefCount;
+  }
+
   static constexpr uint8_t kNoGhostHistory = 0;
   static constexpr uint8_t kEvictedHot = 1;
   static constexpr uint8_t kGhostAdmitted = 2;
@@ -504,6 +510,17 @@ class ZVEC_AILEGO_API VectorPageTable : public EvictableBlockOwner {
                                  ReadOnlyMetadataEntry *metadata_entries,
                                  size_t count);
   bool do_evict_block(block_id_t block_id, bool force);
+  bool demote_for_eviction(Entry &entry);
+  static bool claim_released(Entry &entry, int next, int &previous);
+  void handle_unqueued_block(block_id_t block_id, bool enqueue_failed);
+  bool enqueue_block(block_id_t block_id);
+  // Both return false with exclusive ownership still held.
+  bool requeue_exclusive(block_id_t block_id);
+  static bool release_queued_block(Entry &entry);
+  void publish_recoverable(Entry &entry);
+  // Deferred or failed writeback leaves the caller in control of the page.
+  bool finish_eviction(block_id_t block_id, bool force);
+  void unload_block(Entry &entry);
   static version_t next_owner_version();
 
   // Prevent stale queue entries from targeting a reused owner address.
```

**File**: `tests/ailego/buffer/vector_page_table_test.cc` (modified, +419/-6)
```diff
@@ -173,11 +173,55 @@ struct VectorPageTableTestPeer {
   static bool begin_clean_reclaim(VectorPageTable &table, block_id_t id) {
     int released = 0;
     return table.entry_at(id).ref_count.compare_exchange_strong(
-        released, VectorPageTable::kEvictingRefCount);
+        released, VectorPageTable::kReclaimingCleanRefCount);
   }
 
   static void abort_clean_reclaim(VectorPageTable &table, block_id_t id) {
-    table.entry_at(id).ref_count.store(0, std::memory_order_release);
+    table.entry_at(id).ref_count.exchange(0, std::memory_order_acq_rel);
+  }
+
+  // Model a release thread descheduled between decrementing ref_count to 0 and
+  // entering the fallback requeue path.
+  static int drop_pin_only(VectorPageTable &table, block_id_t id) {
+    return table.entry_at(id).ref_count.fetch_sub(1, std::memory_order_acq_rel);
+  }
+
+  static void resume_fallback_requeue(VectorPageTable &table, block_id_t id) {
+    table.handle_unqueued_block(id, /*enqueue_failed=*/false);
+  }
+
+  static bool begin_eviction(VectorPageTable &table, block_id_t id) {
+    int previous;
+    return table.claim_released(table.entry_at(id),
+                                VectorPageTable::kEvictingRefCount, previous);
+  }
+
+  static bool exit_queued(VectorPageTable &table, block_id_t id) {
+    return table.release_queued_block(table.entry_at(id));
+  }
+
+  // Resume an old notification after its fetch_add observed an earlier
+  // exclusive owner. It must not invalidate a later successful registration.
+  static bool mark_unqueued(VectorPageTable &table, block_id_t id) {
+    int expected = VectorPageTable::kEvictingRefCount;
+    return table.entry_at(id).ref_count.compare_exchange_strong(
+        expected, VectorPageTable::kEvictingUnqueuedRefCount);
+  }
+
+  static void defer_eviction(VectorPageTable &table, block_id_t id) {
+    table.publish_recoverable(table.entry_at(id));
+  }
+
+  static int ref_count(const VectorPageTable &table, block_id_t id) {
+    return table.entry_at(id).ref_count.load(std::memory_order_acquire);
+  }
+
+  static bool in_evict_queue(const VectorPageTable &table, block_id_t id) {
+    return table.entry_at(id).in_evict_queue.load(std::memory_order_acquire);
+  }
+
+  static bool eviction_recovery_needed(const VectorPageTable &table) {
+    return table.eviction_recovery_needed_.load(std::memory_order_acquire);
   }
 };
 
@@ -286,6 +330,7 @@ class BufferPoolTest : public ::testing::Test {
                      slab_headers_for_pages(capacity_pages) +
                      VectorPageTable::metadata_bytes_for_entries(entry_num)));
   }
+  void check_failed_priority_rewrite(bool pinned);
   void TearDown() override {
     for (const auto &p : files_) std::remove(p.c_str());
     files_.clear();
@@ -1350,9 +1395,8 @@ TEST_F(BufferPoolTest, ExternalReadReleasesInstallPinOnQueueLogFailure) {
 }
 
 TEST_F(BufferPoolTest, RecoversDirtyPageAfterQueueRegistrationFailure) {
-  // Keep the single resident page below the background-reclaim watermark so
-  // only this thread advances the failed-flush/recovery sequence.
   init_table_pool(/*capacity_pages=*/16, /*entry_num=*/1);
+  QueueResidentSampleTestPeer::stop_background();
   auto &queue = BlockEvictionQueue::get_instance();
   BlockEvictionQueue::BlockType discarded;
   // Earlier tests can leave stale global queue entries. batch_recycle(1)
@@ -1375,11 +1419,12 @@ TEST_F(BufferPoolTest, RecoversDirtyPageAfterQueueRegistrationFailure) {
   ASSERT_EQ(table.set_block_acquired(/*block_id=*/0, buffer, /*offset=*/0),
             buffer);
   table.mark_dirty(/*block_id=*/0);
-  // Force the queue's priority-rewrite path to reject registration. The
-  // failed flush then leaves a released resident page for recovery to find.
+  // A failed priority rewrite attempts eviction once. Recovery must only
+  // retry registration, even when the queue still rejects this priority.
   table.set_evict_priority(/*block_id=*/0, std::numeric_limits<uint8_t>::max());
   table.release_block(/*block_id=*/0);
   EXPECT_EQ(0u, queue.batch_recycle(1));
+  EXPECT_EQ(0u, table.recover_eviction_queue());
   EXPECT_EQ(1u, flush_attempts);
   EXPECT_TRUE(table.is_loaded(/*block_id=*/0));
   EXPECT_TRUE(table.is_block_dirty(/*block_id=*/0));
@@ -3934,3 +3979,371 @@ TEST_F(BufferPoolTest, AbortedCleanReclaimKeepsDirtyPageInEvictionQueue) {
   EXPECT_FALSE(table.is_loaded(0));
   EXPECT_EQ(0u, PoolPayloadBudget::get_instance().stats().page_used);
 }
+
+TEST_F(BufferPoolTest, DelayedReleaseRechecksResidencyBeforeRequeue) {
+  init_table_pool(/*capacity_pages=*/2, /*entry_num=*/1);
+  QueueResidentSampleTestPeer::stop_background();
+  auto &queue = BlockEvictionQueue::get_instance();
+  auto &memory = MemoryLimitPool::get_instance();
+  VectorPageTable table;
+  ASSERT_TRUE(table.init(1));
+  char *buffer = nullptr;
+  ASSERT_TRUE(memory.try_acquire_buffer(kVectorPageSize, buffer));
+  ASSERT_EQ(buffer, table.set_block_acquired(0, buffer, 0));
+
+  // Pause the last release
```

---

### Incident Patch 3: `ddb2da68` (2026-12-21)
**Commit Message**: fix(db): preserve pending writes and roll back failed DDL and compaction (#1013)

**File**: `src/db/collection.cc` (modified, +231/-156)
```diff
@@ -19,6 +19,7 @@
 #include <cstdint>
 #include <filesystem>
 #include <limits>
+#include <list>
 #include <memory>
 #include <mutex>
 #include <shared_mutex>
@@ -48,6 +49,7 @@
 #include "db/common/global_resource.h"
 #include "db/common/profiler.h"
 #include "db/common/typedef.h"
+#include "db/common/unpublished_artifact_guard.h"
 #include "db/common/utils.h"
 #include "db/doc_iterator_internal.h"
 #include "db/index/column/vector_column/engine_helper.hpp"
@@ -212,9 +214,6 @@ class CollectionImpl : public Collection {
 
   void cleanup_unpublished_indexes(const SegmentMeta &segment);
 
-  void discard_optimize_outputs(const std::vector<SegmentTask::Ptr> &tasks,
-                                const std::vector<std::string> &moved_dirs);
-
   Status acquire_file_lock(bool create = false);
 
   Status init_version_manager();
@@ -226,10 +225,23 @@ class CollectionImpl : public Collection {
   Status switch_to_new_segment_for_writing(
       const CollectionSchema::Ptr &schema = nullptr);
 
+  bool has_pending_segment_switch() const;
+
+  Status commit_pending_segment_switch();
+
+  Status publish_pending_segment_switch();
+
+  Status ensure_writing_segment_sealed_for_maintenance();
+
   Status commit_schema_change_with_new_writing_segment(
       const CollectionSchema::Ptr &new_schema,
-      const Segment::Ptr &old_writing_segment, const Version &old_version,
-      Version *new_version, uint64_t writing_min_doc_id);
+      const Segment::Ptr &old_writing_segment, Version new_version,
+      uint64_t writing_min_doc_id,
+      const std::function<void()> &on_committed = nullptr,
+      bool retire_old_writing_segment = true);
+
+  static void retire_writing_segment(
+      const Segment::Ptr &old_writing_segment) noexcept;
 
   Result<WriteResults> write_impl(std::vector<Doc> &docs, WriteMode mode);
 
@@ -373,13 +385,17 @@ class CollectionImpl : public Collection {
 
   // Only this handle's unpublished outputs go here. Sealed segment and block
   // IDs allocated by this handle are never reused during its lifetime.
-  std::unordered_set<std::string> pending_index_unlinks_;
+  std::list<std::string> pending_index_unlinks_;
 
   std::atomic<SegmentID> segment_id_allocator_;
   std::atomic<SegmentID> tmp_segment_id_allocator_{0};
 
   // writing segment
   Segment::Ptr writing_segment_;
+  // Uncommitted version from a segment switch whose manifest save failed.
+  // Must be committed before accepting new writes, syncs, or further switches.
+  // Guarded by write_mtx_ (or exclusive schema_handle_mtx_).
+  std::optional<Version> pending_segment_switch_version_;
   // non-writing segments, sort by doc_id range
   SegmentManager::Ptr segment_manager_;
 
@@ -573,8 +589,16 @@ Status CollectionImpl::sync_wal() {
   CHECK_DESTROY_RETURN_STATUS(destroyed_, false);
   CHECK_CLOSED_RETURN_STATUS(closed_, false);
   Segment::Ptr segment;
+  bool has_pending_switch = false;
   {
     std::shared_lock write_lock(write_mtx_);
+    has_pending_switch = has_pending_segment_switch();
+    segment = writing_segment_;
+  }
+  if (has_pending_switch) {
+    std::lock_guard write_lock(write_mtx_);
+    auto s = publish_pending_segment_switch();
+    CHECK_RETURN_STATUS(s);
     segment = writing_segment_;
   }
   if (!segment) {
@@ -588,6 +612,8 @@ Status CollectionImpl::flush_unsafe() {
     return Status::InternalError(
         "flush writing segment failed because writing segment is nullptr");
   }
+  auto s = publish_pending_segment_switch();
+  CHECK_RETURN_STATUS(s);
   return writing_segment_->flush();
 }
 
@@ -708,14 +734,11 @@ Status CollectionImpl::create_index(const std::string &column_name,
   // forbidden writing until index is ready
   std::lock_guard write_lock(write_mtx_);
 
-  if (writing_segment_->has_record()) {
-    s = switch_to_new_segment_for_writing();
-    CHECK_RETURN_STATUS(s);
-  }
+  s = ensure_writing_segment_sealed_for_maintenance();
+  CHECK_RETURN_STATUS(s);
 
   auto old_writing_segment = writing_segment_;
-  Version old_version = version_manager_->get_current_version();
-  Version new_version = old_version;
+  Version new_version = version_manager_->get_current_version();
   auto writing_min_doc_id = old_writing_segment->meta()->min_doc_id();
 
   // DDL tasks only run on persisted segments. Non-empty writing segment has
@@ -768,8 +791,12 @@ Status CollectionImpl::create_index(const std::string &column_name,
   }
 
   s = commit_schema_change_with_new_writing_segment(
-      new_schema, old_writing_segment, old_version, &new_version,
-      writing_min_doc_id);
+      new_schema, old_writing_segment, std::move(new_version),
+      writing_min_doc_id, [&]() {
+        for (auto &task : tasks) {
+          task->disarm_unpublished_artifacts();
+        }
+      });
   CHECK_RETURN_STATUS(s);
 
   // 4. remove old segments or block
@@ -885,14 +912,11 @@ Status CollectionImpl::drop_index(const std::string &column_name) {
   // forbidden writing until index is ready
   std::lock_guard write_lock(wr
```

**File**: `src/db/common/rocksdb_context.cc` (modified, +30/-3)
```diff
@@ -77,6 +77,9 @@ Status RocksdbContext::create(Args args) {
     }
     cf_descriptors.emplace_back(column_name, cf_options);
   }
+  // Reserve capacity for all handles (including default CF) before creating
+  // column families so transferring raw handles cannot throw and leak them.
+  cf_handles_.reserve(args.column_names.size() + 1);
   std::vector<rocksdb::ColumnFamilyHandle *> created;
   if (!cf_descriptors.empty()) {
     s = db->CreateColumnFamilies(cf_descriptors, &created);
@@ -337,6 +340,26 @@ void RocksdbContext::prepare_options(
 }
 
 
+RocksdbContext::RocksdbContext() = default;
+
+
+RocksdbContext::~RocksdbContext() {
+  try {
+    std::lock_guard<std::mutex> lock(mutex_);
+    if (db_ != nullptr) {
+      delete_cf_handles();
+      db_->Close();
+      db_.reset();
+    }
+  } catch (...) {
+    if (db_ != nullptr) {
+      delete_cf_handles();
+      db_.reset();
+    }
+  }
+}
+
+
 Status RocksdbContext::close() {
   std::lock_guard<std::mutex> lock(mutex_);
 
@@ -356,8 +379,8 @@ Status RocksdbContext::close() {
   delete_cf_handles();
 
   if (auto s = db_->Close(); s.ok()) {
-    LOG_DEBUG("Closed RocksDB[%s]", db_path_.c_str());
     db_.reset();
+    LOG_DEBUG("Closed RocksDB[%s]", db_path_.c_str());
     return Status::OK();
   } else {
     LOG_ERROR("Failed to close RocksDB[%s], code[%d], reason[%s]",
@@ -659,8 +682,12 @@ rocksdb::Status RocksdbContext::compact_cf(rocksdb::ColumnFamilyHandle *cf,
 
 
 void RocksdbContext::delete_cf_handles() {
-  for (auto cf : cf_handles_) {
-    db_->DestroyColumnFamilyHandle(cf);
+  if (db_ != nullptr) {
+    for (auto cf : cf_handles_) {
+      if (cf != nullptr) {
+        db_->DestroyColumnFamilyHandle(cf);
+      }
+    }
   }
   cf_handles_.clear();
 }
```

**File**: `src/db/common/rocksdb_context.h` (modified, +3/-1)
```diff
@@ -43,7 +43,7 @@ struct RocksdbContext {
   };
   std::unique_ptr<rocksdb::DB> db_{nullptr};
   std::string db_path_;
-  bool read_only_;
+  bool read_only_{false};
   bool enable_hash_skiplist_{false};
   std::vector<rocksdb::ColumnFamilyHandle *> cf_handles_;
   rocksdb::Options create_opts_;
@@ -54,6 +54,8 @@ struct RocksdbContext {
       per_cf_merge_ops_;
   std::mutex mutex_;
 
+  RocksdbContext();
+  ~RocksdbContext();
 
  public:
   // Create a Rocksdb instance
```

**File**: `src/db/common/unpublished_artifact_guard.h` (added, +126/-0)
```diff
@@ -0,0 +1,126 @@
+// Copyright 2025-present the zvec project
+// SPDX-License-Identifier: Apache-2.0
+#pragma once
+
+#include <list>
+#include <string>
+#include <utility>
+#include "db/common/file_helper.h"
+
+namespace zvec {
+
+// RAII guard for files and directories created before manifest
+// publication. Declare before any open handles (indexers, writers, stores,
+// segments) so handles close before cleanup removes the paths.
+template <typename FileOps>
+class BasicUnpublishedArtifactGuard {
+ public:
+  BasicUnpublishedArtifactGuard() = default;
+
+  explicit BasicUnpublishedArtifactGuard(
+      const BasicUnpublishedArtifactGuard *parent) noexcept
+      : pending_index_unlinks_(parent ? parent->pending_index_unlinks_
+                                      : nullptr) {}
+  BasicUnpublishedArtifactGuard(const BasicUnpublishedArtifactGuard &) = delete;
+  BasicUnpublishedArtifactGuard &operator=(
+      const BasicUnpublishedArtifactGuard &) = delete;
+
+  // Optimize owns the retry list for the lifetime of all nested build guards.
+  void set_pending_index_unlinks(std::list<std::string> *pending) noexcept {
+    pending_index_unlinks_ = pending;
+  }
+
+  ~BasicUnpublishedArtifactGuard() noexcept {
+    // Path conversion can allocate. Keep cleaning up even during unwinding.
+    for (auto it = files_.end(); it != files_.begin();) {
+      --it;
+      try {
+        if (!pending_index_unlinks_) {
+          FileOps::RemoveFile(*it);
+        } else if (!FileOps::RemoveUnpublishedIndex(
+                       ailego::FileHelper::PathFromUtf8(*it))) {
+          it = files_.erase(it);
+        }
+      } catch (...) {
+      }
+    }
+    if (pending_index_unlinks_) {
+      // Only failed paths remain. Queue them without allocating during unwind.
+      pending_index_unlinks_->splice(pending_index_unlinks_->end(), files_);
+    }
+    for (auto it = dirs_.rbegin(); it != dirs_.rend(); ++it) {
+      try {
+        FileOps::RemoveDirectory(*it);
+      } catch (...) {
+      }
+    }
+  }
+
+  // Pre-allocates the list node and path before a filesystem operation so
+  // arming after success cannot throw. Unarmed entries never delete.
+  class PendingDirectory {
+   public:
+    explicit PendingDirectory(std::string path) {
+      entry_.push_back(std::move(path));
+    }
+    PendingDirectory(const PendingDirectory &) = delete;
+    PendingDirectory &operator=(const PendingDirectory &) = delete;
+    PendingDirectory(PendingDirectory &&) noexcept = default;
+    PendingDirectory &operator=(PendingDirectory &&) noexcept = default;
+
+   private:
+    friend class BasicUnpublishedArtifactGuard;
+    std::list<std::string> entry_;
+  };
+
+  static PendingDirectory prepare_directory(std::string path) {
+    return PendingDirectory(std::move(path));
+  }
+
+  void arm(PendingDirectory &pending) noexcept {
+    dirs_.splice(dirs_.end(), pending.entry_);
+  }
+
+  void add_file(std::string path) {
+    files_.push_back(std::move(path));
+  }
+
+  void add_directory(std::string path) {
+    dirs_.push_back(std::move(path));
+  }
+
+  // Snapshot creation may leave a partial directory on failure. Never
+  // assume ownership of a path that was already there.
+  void track_new_directory(const std::string &path) {
+    if (!FileOps::DirectoryExists(path)) {
+      add_directory(path);
+    }
+  }
+
+  // A successful build belongs to its enclosing task until publication.
+  // Direct segment callers without a task take ownership immediately.
+  void release_to(BasicUnpublishedArtifactGuard *parent) noexcept {
+    if (!parent) {
+      disarm();
+      return;
+    }
+    if (parent == this) return;
+    // Transfer existing nodes without allocating or moving individual paths.
+    parent->files_.splice(parent->files_.end(), files_);
+    parent->dirs_.splice(parent->dirs_.end(), dirs_);
+  }
+
+  void disarm() noexcept {
+    files_.clear();
+    dirs_.clear();
+  }
+
+ private:
+  std::list<std::string> *pending_index_unlinks_{nullptr};
+  std::list<std::string> files_;
+  std::list<std::string> dirs_;
+};
+
+using UnpublishedArtifactGuard = BasicUnpublishedArtifactGuard<FileHelper>;
+
+}  // namespace zvec
```

**File**: `src/db/index/column/fts_column/fts_indexer.cc` (modified, +3/-0)
```diff
@@ -108,6 +108,7 @@ Status FtsIndexer::open(const FieldSchemaPtrList &fts_fields, bool create,
     if (!term_freq_cf) {
       // $TF is removed first when sealing; this field cannot accept writes.
       indexer->reset_side_cfs();
+      has_sealed_field_ = true;
     }
     indexers_[name] = indexer;
   }
@@ -310,6 +311,7 @@ Status FtsIndexer::seal(const std::string &field_name) {
 
   // Drop $TF first: its absence identifies completed conversion on recovery.
   indexer->reset_side_cfs();
+  has_sealed_field_ = true;
   for (const auto &suffix : {kFtsTfSuffix, kFtsMaxTfSuffix, kFtsDocLenSuffix}) {
     if (auto status = fts_ctx_->drop_cf(field_name + suffix); !status.ok()) {
       return status;
@@ -342,6 +344,7 @@ Status FtsIndexer::seal_all() {
   // and any failure must stop cleanup, preserving the recovery invariant.
   for (const auto &[name, indexer] : indexers_) {
     indexer->reset_side_cfs();
+    has_sealed_field_ = true;
   }
   for (const auto &[name, _] : indexers_) {
     for (const auto &suffix :
```

**File**: `src/db/index/column/fts_column/fts_indexer.h` (modified, +5/-0)
```diff
@@ -86,6 +86,10 @@ class FtsIndexer {
     return indexers_.find(field_name) != indexers_.end();
   }
 
+  bool has_sealed_field() const {
+    return has_sealed_field_;
+  }
+
  private:
   friend class FtsSealRetryTest;
 
@@ -95,6 +99,7 @@ class FtsIndexer {
   std::string working_dir_;
   std::shared_ptr<RocksdbContext> fts_ctx_;
   std::unordered_map<std::string, fts::FtsColumnIndexerPtr> indexers_;
+  bool has_sealed_field_{false};
 };
 
 }  // namespace zvec
```

**File**: `src/db/index/column/inverted_column/inverted_column_indexer_util.cc` (modified, +4/-1)
```diff
@@ -21,7 +21,10 @@ namespace zvec {
 
 
 InvertedColumnIndexer::~InvertedColumnIndexer() {
-  LOG_INFO("Closed %s", id().c_str());
+  try {
+    LOG_INFO("Closed %s", id().c_str());
+  } catch (...) {
+  }
 }
 
 
```

**File**: `src/db/index/column/inverted_column/inverted_indexer.cc` (modified, +23/-16)
```diff
@@ -201,29 +201,35 @@ Status InvertedIndexer::create_column_indexer(const FieldSchema &field) {
       std::dynamic_pointer_cast<InvertIndexParams>(field.index_params());
 
   Status s;
+  bool committed{false};
   bool cf_terms_created{false};
   bool cf_array_len_created{false};
   bool cf_ranges_created{false};
   bool cf_reversed_terms_created{false};
   AILEGO_DEFER([&]() {
-    if (s.ok()) {
-      LOG_INFO("Created a new InvertedColumnIndexer[%s] in %s",
-               field.name().c_str(), id().c_str());
-    } else {
-      if (cf_terms_created) {
-        rocksdb_context_.drop_cf(field.name() + INVERT_SUFFIX_TERMS);
-      }
-      if (cf_array_len_created) {
-        rocksdb_context_.drop_cf(field.name() + INVERT_SUFFIX_ARRAY_LEN);
+    if (committed) {
+      try {
+        LOG_INFO("Created a new InvertedColumnIndexer[%s] in %s",
+                 field.name().c_str(), id().c_str());
+      } catch (...) {
       }
-      if (cf_ranges_created) {
-        rocksdb_context_.drop_cf(field.name() + INVERT_SUFFIX_RANGES);
-      }
-      if (cf_reversed_terms_created) {
-        rocksdb_context_.drop_cf(field.name() + INVERT_SUFFIX_REVERSED_TERMS);
+    } else {
+      auto drop_if_created = [&](bool created, const std::string &suffix) {
+        if (!created) return;
+        try {
+          rocksdb_context_.drop_cf(field.name() + suffix);
+        } catch (...) {
+        }
+      };
+      drop_if_created(cf_terms_created, INVERT_SUFFIX_TERMS);
+      drop_if_created(cf_array_len_created, INVERT_SUFFIX_ARRAY_LEN);
+      drop_if_created(cf_ranges_created, INVERT_SUFFIX_RANGES);
+      drop_if_created(cf_reversed_terms_created, INVERT_SUFFIX_REVERSED_TERMS);
+      try {
+        LOG_ERROR("Failed to create InvertedColumnIndexer[%s] in %s",
+                  field.name().c_str(), id().c_str());
+      } catch (...) {
       }
-      LOG_ERROR("Failed to create InvertedColumnIndexer[%s] in %s",
-                field.name().c_str(), id().c_str());
     }
   });
 
@@ -263,6 +269,7 @@ Status InvertedIndexer::create_column_indexer(const FieldSchema &field) {
   if (column_indexer) {
     fields_.emplace_back(field);
     indexers_.emplace(field.name(), std::move(column_indexer));
+    committed = true;
     s = Status::OK();
   } else {
     s = Status::InternalError();
```

#### Recent Merged Pull Requests:
- **PR #1025** (2026-12-22): ci: run code quality checks on Ubuntu ARM64 (@egolearner)
- **PR #1022** (2026-12-22): test(core): stabilize Flat streamer OOM checks during eviction (@iaojnh)
- **PR #1021** (closed): fix(db): handle allocation failures during segment switches and nested index builds (@iaojnh)
- **PR #1020** (2026-12-21): fix(ailego): synchronize last-pin release with eviction requeue failures (@iaojnh)
- **PR #1018** (2026-12-21): build(rabitq): upgrade to RaBitQ 0.10.1 (@gouyt13)
- **PR #1016** (2026-12-21): fix(db): harden FTS/segment concurrency, DDL scan, and GroupBy validation (@egolearner)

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

## X. db): harden FTS/segment concurrency, DDL scan, and GroupBy validation

**RULE**:
When implementing operations in `src/db/collection.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in alibaba/zvec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `99dbc122`: db): harden FTS/segment concurrency, DDL scan, and GroupBy validation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/db/collection.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include "db/sqlengine/analyzer/query_analyzer.h"
  const SearchQuery *exec_query = &query;
  std::optional<SearchQuery> sanitized_query;
  if (need_sanitize) {
    // Sparse needs sanitization: make a mutable copy and sort indices in place.
    sanitized_query.emplace(query);
    auto ss = sanitize_sparse_vector(sanitized_query->target_, field_schema);
    CHECK_RETURN_STATUS_EXPECTED(ss);
    exec_query = &sanitized_query.value();
  for (int attempt = 0; attempt < 2; ++attempt) {
    const bool started_without_deletions =
        !options_.read_only_ && delete_store_ && delete_store_->empty();
    auto segments = get_all_segments();
    // FTS expressions still require validation when the collection is empty.
    if (segments.empty() && !exec_query->target_.get_fts_clause()) {
      return DocPtrList();
    }
    auto result = sql_engine_->execute(schema_, *exec_query, segments);
    if (attempt == 0 && result.has_value() && started_without_deletions &&
        !delete_store_->empty()) {
      // The first deletion arrived while this query ran unfiltered; reacquire
      // segments and rebuild the whole plan once with active delete filters.
      continue;
    }
    return resul
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:

  auto segments = get_all_segments();
  // FTS expressions still require validation when the collection is empty.
  if (segments.empty() && !query.target_.get_fts_clause()) {
    return DocPtrList();
  if (!need_sanitize) {
    return sql_engine_->execute(schema_, query, segments);
  }
  // Sparse needs sanitization: make a mutable copy and sort indices in place.
  SearchQuery sanitized_query = query;
  auto ss = sanitize_sparse_vector(sanitized_query.target_, field_schema);
  CHECK_RETURN_STATUS_EXPECTED(ss);
  return sql_engine_->execute(schema_, std::move(sanitized_query), segments);
  auto segments = get_all_segments();

  auto execute_query = [&](SearchQuery &pending) -> Result<DocPtrList> {
    auto engine = sqlengine::SQLEngine::create(std::make_shared<Profiler>());
    return engine->execute(schema_, std::move(pending), segments);
  };
  std::vector<Result<DocPtrList>> results(pending_queries.size());
  // Single-segment queries have no segment-level fanout; multi-segment queries
  // already use the query pool per sub-query.
  if (segments.size() == 1) {
    auto group = GlobalResource::Instance().query_thread_pool()->make_group();
    for (size_t i = 0; i < pending_queri
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `99dbc122` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
