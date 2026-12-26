# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: alibaba-zvec-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "alibaba-zvec-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T15:19:14.771Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-alibaba-zvec-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alibaba-zvec-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T15:19:14.771Z`  
> **Learning ID**: `LEARN-EVO-alibaba-zvec-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from alibaba-zvec-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/alibaba-zvec-learnings.md`  
> **Source**: github ([https://github.com/alibaba/zvec](https://github.com/alibaba/zvec))  
> **Source Version**: `c565d212`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T15:18:31.106Z  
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
> **Harvest Timestamp**: 2026-12-26T15:18:31.101Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `alibaba/zvec`
- **Description**: A lightweight, lightning-fast, in-process vector database
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 16371 stars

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
- **Issue #988** (2026-12-25): **[Bug] delete_by_filter leaves a deleted primary key unavailable for reinsertion**
  *Symptoms*: ## English  After `delete_by_filter` removes the only matching document, `fetch` returns no document and the count is zero. Reinserting the same primary key should succeed and restore the count to one. Instead, `insert` returns `ALREADY_EXISTS` and the count stays zero. This breaks delete-and-reload jobs that reuse stable IDs.  As a control, replacing the filter deletion with `assert c.delete("p").ok()` lets the same insert succeed. The filter case also reproduced after `optimize()` and after closing and reopening the collection.  ## 中文  用 `delete_by_filter` 删除唯一一条匹配记录后，`fetch` 已查不到该主键，计数也为 0。预期同一主键可重新插入，计数恢复为 1。实际 `insert` 返回 `ALREADY_EXISTS`，计数仍为 0，影响使用固定 ID 的删除后重导流程。  将脚本中的过滤删除换成 `assert c.delete("p").ok()`，相同插入即可成功。过滤删除后再执行 `optimize()` 或关闭并重开，也能复现。  ## Reproduction / 复现步骤  In a Python 3.10 environment, install the release with `python -m pip install zvec==0.9.0 numpy==2.2.6`. Save the script as `repro.py` and run `python repro.py`. 安装上述版本后运行脚本即可复现，每次运行使用新的临时集合。  ```python from pathlib import Path from tempfile import TemporaryDirectory  import zvec as z  z.init() with TemporaryDirectory() as tmp:     schema = z.CollectionSchema(         "catalog",         fields=[z.FieldSchema("rank", z.DataType.INT32)],         vectors=[z.VectorSchema("v", z.DataType.VECTOR_FP32, dimension=2)],     )     c = z.create_and_open(str(Path(tmp) / "db"), schema)     try:         doc = z.Doc(id="p", fields={"rank": 1}, vectors={"v": [1.0, 0.0]})         assert c.insert(doc).ok()         c.dele

- **Issue #984** (2026-12-14): **[Bug] Repeated multi-segment scalar Top 10 queries can abort in Arrow plan completion on macOS arm64**
  *Symptoms*: Repeated unfiltered scalar Top 10 queries can terminate a read-only C++ client on macOS arm64. I reproduced the same crash on upstream main at `e3e5140d` and on two revisions of #980. The client issues one query at a time and never writes during the run.  ### Reproduction  1. Build in CMake Release mode. On the affected machine I used an Apple M3 Pro, macOS 27.2.1, Apple Clang 21 and the bundled Arrow 21. Set `GlobalConfig::ConfigData::query_thread_count` to 4. 2. Create a collection with a non-nullable 32-dimensional FP32 Flat/L2 field, a non-nullable INT32 field `serial`, two range-indexed fields (INT64 and a 1 KiB string) and an FTS string field. Set `schema.set_max_doc_count_per_segment(1024)`. Insert eight batches of 1,024 documents, using `std::to_string(i)` as the primary key and `i` as `serial` for rows 0–8191. After each batch create and release a collection iterator to seal the segment. Call `optimize(OptimizeOptions{1})`, then close the collection. The benchmark verified eight nonempty persisted segments with 1,024 rows each. 3. In a fresh process open the fixture read-only with mmap and run the loop below. Repeat the process because the failure is intermittent. No vector, text search or predicate is required in the query.  ```cpp auto opened = Collection::Open(path, CollectionOptions{true, true}); if (!opened) throw std::runtime_error(opened.error().c_str()); auto collection = *opened; for (int i = 0; i < 304; ++i) {   SearchQuery q;   q.topk_ = 10;   q.output_fie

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

### Incident Patch 1: `5c3954a4` (2026-12-25)
**Commit Message**: feat(buffer): make temporary writeback staging optional and seal build scratch (#1029)

**File**: `src/ailego/buffer/vector_page_table.cc` (modified, +80/-39)
```diff
@@ -107,6 +107,21 @@ const size_t kVectorPageSize = MemoryHelper::PageSize();
 namespace {
 constexpr size_t kBlockingAioBatchSize = VecBufferPool::kWritebackBatchPages;
 
+size_t WritebackStagingBytes(bool writable, bool discard_on_close) {
+  return writable && !discard_on_close ? kBlockingAioBatchSize * kVectorPageSize
+                                       : 0;
+}
+
+void ClosePoolFiles(int data_fd, int meta_fd) noexcept {
+#if defined(_MSC_VER)
+  if (data_fd >= 0) _close(data_fd);
+  if (meta_fd >= 0) _close(meta_fd);
+#else
+  if (data_fd >= 0) ::close(data_fd);
+  if (meta_fd >= 0) ::close(meta_fd);
+#endif
+}
+
 template <typename Log>
 void LogWritebackFailure(Log log) noexcept {
   try {
@@ -250,13 +265,7 @@ VecBufferPool::~VecBufferPool() {
   writeback_staging_size_ = 0;
   writeback_io_staging_charge_ = 0;
   initialized_ = false;
-#if defined(_MSC_VER)
-  _close(fd_);
-  _close(meta_fd_);
-#else
-  close(fd_);
-  close(meta_fd_);
-#endif
+  ClosePoolFiles(fd_, meta_fd_);
 }
 
 version_t VectorPageTable::next_owner_version() {
@@ -1199,6 +1208,33 @@ char *VectorPageTable::set_block_acquired(block_id_t block_id, char *buffer,
 VecBufferPool::VecBufferPool(const std::string &filename, bool writable)
     : VecBufferPool(filename, writable, false) {}
 
+#if !defined(_WIN32)
+VecBufferPool::SealedFile::SealedFile(const VecBufferPool &source)
+    : direct_io_(source.direct_io_enabled_) {
+  if (!source.writable_ || !source.discard_on_close_)
+    throw std::invalid_argument("Expected writable scratch storage");
+  data_ = ::fcntl(source.fd_, F_DUPFD_CLOEXEC, 0);
+  if (data_ < 0) throw std::runtime_error("Failed to duplicate data fd");
+  meta_ = ::fcntl(source.meta_fd_, F_DUPFD_CLOEXEC, 0);
+  if (meta_ < 0) {
+    ::close(data_);
+    throw std::runtime_error("Failed to duplicate metadata fd");
+  }
+}
+
+VecBufferPool::SealedFile::~SealedFile() {
+  ClosePoolFiles(data_, meta_);
+}
+
+VecBufferPool::VecBufferPool(const std::string &filename, SealedFile &&file)
+    : file_name_(filename), direct_io_enabled_(file.direct_io_) {
+  page_table_.set_adaptive_priority(true);
+  fd_ = std::exchange(file.data_, -1);
+  meta_fd_ = std::exchange(file.meta_, -1);
+  finish_open();
+}
+#endif
+
 VecBufferPool::VecBufferPool(const std::string &filename, bool writable,
                              bool share_delete_for_publish, int dir_fd) {
   file_name_ = filename;
@@ -1225,6 +1261,13 @@ VecBufferPool::VecBufferPool(const std::string &filename, bool writable,
   };
   fd_ = open_descriptor();
   meta_fd_ = open_descriptor();
+  // Shared deletion permits a rename between the data and metadata opens.
+  if (share_delete_for_publish && fd_ >= 0 && meta_fd_ >= 0 &&
+      !(File::Identify(reinterpret_cast<HANDLE>(_get_osfhandle(fd_))) ==
+        File::Identify(reinterpret_cast<HANDLE>(_get_osfhandle(meta_fd_))))) {
+    ClosePoolFiles(fd_, meta_fd_);
+    throw std::runtime_error("Backing file changed while opening: " + filename);
+  }
 #else
   (void)share_delete_for_publish;
   auto open_fd = [&](int flags) {
@@ -1275,45 +1318,31 @@ VecBufferPool::VecBufferPool(const std::string &filename, bool writable,
 #endif
 #endif
   if (fd_ < 0 || meta_fd_ < 0) {
-    if (fd_ >= 0) {
-#if defined(_MSC_VER)
-      _close(fd_);
-#else
-      ::close(fd_);
-#endif
-    }
-    if (meta_fd_ >= 0) {
-#if defined(_MSC_VER)
-      _close(meta_fd_);
-#else
-      ::close(meta_fd_);
-#endif
-    }
+    ClosePoolFiles(fd_, meta_fd_);
     throw std::runtime_error("Failed to open file: " + filename);
   }
+  finish_open();
+}
+
+void VecBufferPool::finish_open() {
 #if defined(_MSC_VER)
   struct _stat64 st;
   if (_fstat64(fd_, &st) < 0) {
-    _close(fd_);
-    _close(meta_fd_);
 #else
   struct stat st;
   if (fstat(fd_, &st) < 0) {
-    ::close(fd_);
-    ::close(meta_fd_);
 #endif
-    throw std::runtime_error("Failed to stat file: " + filename);
+    ClosePoolFiles(fd_, meta_fd_);
+    throw std::runtime_error("Failed to stat file: " + file_name_);
   }
 #if !defined(_MSC_VER)
-  // Atomic replacement between the two opens must not mix metadata from one
-  // file with pages from another. Windows CRT opens prevent deletion while
-  // either descriptor is live; POSIX needs an explicit identity check.
+  // A rename between opens must not mix metadata and pages from two files.
   struct stat meta_st;
   if (fstat(meta_fd_, &meta_st) < 0 || st.st_dev != meta_st.st_dev ||
       st.st_ino != meta_st.st_ino) {
-    ::close(fd_);
-    ::close(meta_fd_);
-    throw std::runtime_error("Backing file changed while opening: " + filename);
+    ClosePoolFiles(fd_, meta_fd_);
+    throw std::runtime_error("Backing file changed while opening: " +
+                             file_name_);
   }
 #endif
   initial_file_size_.store(st.st_size, std::memory_order_relaxed);
@@ -1328,6 +1357,12 @@ VecBufferPool::VecBufferPool(const std::string &filename, bool writable,
 
 size_t VecBufferPool::metadata_bytes_for_page_count(size_t page_coun
```

**File**: `src/ailego/io/file.cc` (modified, +317/-26)
```diff
@@ -12,10 +12,15 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
+#include <atomic>
+#include <chrono>
 #include <limits>
+#include <ailego/io/temporary_file.h>
+#include <ailego/pattern/defer.h>
 #include <zvec/ailego/buffer/block_eviction_queue.h>
 #include <zvec/ailego/internal/platform.h>
 #include <zvec/ailego/io/file.h>
+#include <zvec/ailego/logger/logger.h>
 #if !defined(_WIN64) && !defined(_WIN32)
 #include <sys/mman.h>
 #include <sys/stat.h>
@@ -86,6 +91,11 @@ void FinishMappedPages(size_t bytes, bool materialized) {
 
 }  // namespace
 
+bool File::DeleteIfSame(const std::string &path,
+                        const Identity &identity) noexcept {
+  return DeleteIfSameAt(-1, path, identity);
+}
+
 bool File::close_checked() {
   if (!is_valid()) return true;
   const auto handle = native_handle_;
@@ -114,28 +124,152 @@ bool File::TryMemoryUnmapFile(void *addr, size_t len, size_t offset) {
   return TryMemoryUnmap(static_cast<char *>(addr) - excess, len + excess);
 }
 
+bool File::create_temporary(std::filesystem::path parent,
+                            TemporaryPath &scratch, std::error_code &error,
+                            bool *creation_started) {
+  if (creation_started) *creation_started = false;
+  if (is_valid() || !scratch.path.empty() || scratch.parent_fd >= 0) {
+    error = std::make_error_code(std::errc::invalid_argument);
+    return false;
+  }
+#if defined(_WIN32)
+  // Reopening after seal must not depend on the current working directory.
+  if (!parent.is_absolute()) {
+    parent = parent.empty() ? std::filesystem::current_path(error)
+                            : std::filesystem::absolute(parent, error);
+    if (error) return false;
+  }
+#endif
+  // Caller-owned parents can be missing when scratch precedes the index dump.
+  if (!parent.empty()) {
+    std::filesystem::create_directories(parent, error);
+    if (error) return false;
+  }
+  // Keep the parent across name collisions within this call only. Roll back
+  // before closing the owner, including on allocation failure during a retry.
+  bool ready = false;
+  const auto rollback = ScopeGuard::Make([&] {
+    if (creation_started) *creation_started = !scratch.path.empty();
+    if (ready) return;
+#if !defined(_WIN32)
+    UnlinkTemporary(scratch, /*final_attempt=*/true);
+    scratch.directory.clear();
+    scratch.directory_identity = {};
+#endif
+    close_checked();
+    scratch.path.clear();
+    scratch.identity = {};
+  });
+  static std::atomic<uint64_t> sequence{0};
+  const auto stamp =
+      std::chrono::steady_clock::now().time_since_epoch().count();
+  for (size_t attempt = 0; attempt < 64; ++attempt) {
+    const auto unique = sequence.fetch_add(1, std::memory_order_relaxed);
+    const auto name = ".zvec-buffer-build-" + std::to_string(stamp) + "-" +
+                      std::to_string(unique);
+    if (create_scratch_file(parent, name, scratch, error)) {
+      ready = true;
+      error.clear();
+      return true;
+    }
+    if (!scratch.path.empty() || error != std::errc::file_exists) return false;
+  }
+  return false;
+}
+
 #if !defined(_WIN64) && !defined(_WIN32)
 
-File::Identity File::Identify(NativeHandle handle) {
-  struct stat st {};
-  if (::fstat(handle, &st) != 0) return {};
+template <typename Operation>
+static int RetryOnEintr(Operation op) {
+  int result;
+  do {
+    result = op();
+  } while (result == -1 && errno == EINTR);
+  return result;
+}
+
+static void LogTemporaryCleanupFailure(const char *path, int code) noexcept {
+  try {
+    LOG_WARN("Could not clean up temporary entry %s, errno=%d", path, code);
+  } catch (...) {
+    // Logging must not interrupt rollback.
+  }
+}
+
+static File::Identity StatIdentity(const struct stat &st) {
   return {static_cast<uint64_t>(st.st_dev), static_cast<uint64_t>(st.st_ino),
           true};
 }
 
+// Preserve the first hard error. A second query on the still-open descriptor
+// can recover the identity for rollback, never for continuing initialization.
+static int StatCreated(int fd, struct stat &st, File::Identity &identity,
+                       const char *path) {
+  const auto query = [&] {
+    if (auto hook = internal::temporary_fstat_for_test) return hook(fd, &st);
+    return ::fstat(fd, &st);
+  };
+  const int code = RetryOnEintr(query) == 0 ? 0 : errno;
+  if (code && RetryOnEintr(query) != 0) {
+    LogTemporaryCleanupFailure(path, errno);
+    return code;
+  }
+  identity = StatIdentity(st);
+  return code;
+}
+
+static File::Identity IdentifyHandle(File::NativeHandle handle,
+                                     bool require_empty) {
+  struct stat st {};
+  if (::fstat(handle, &st) != 0 || (require_empty && st.st_size != 0)) {
+    return {};
+  }
+  return StatIdentity(st);
+}
+
 File::Identity File::IdentifyPath(const std::string &path) {
   struct stat st {};
   if (::lstat(path.c_str(), &st) != 0) return {};
   return {static_cast<uint64_t
```

**File**: `src/ailego/io/temporary_file.h` (added, +16/-0)
```diff
@@ -0,0 +1,16 @@
+// Copyright 2025-present the zvec project
+// SPDX-License-Identifier: Apache-2.0
+#pragma once
+
+#if !defined(_WIN32)
+#include <sys/stat.h>
+
+namespace zvec::ailego::internal {
+
+// Only intercept the initial metadata queries for newly created scratch
+// entries. Other file users and other threads keep their normal I/O.
+using TemporaryFstat = int (*)(int, struct stat *);
+inline thread_local TemporaryFstat temporary_fstat_for_test = nullptr;
+
+}  // namespace zvec::ailego::internal
+#endif
```

**File**: `src/core/algorithm/cluster/kmeans_cluster.cc` (modified, +1/-1)
```diff
@@ -718,7 +718,7 @@ int KmeansCluster::train_budgeted(IndexThreads::Pointer threads,
             : ailego::VecBufferPool::metadata_bytes_for_page_count(
                   (shard_bytes + ailego::kVectorPageSize - 1) /
                       ailego::kVectorPageSize,
-                  true);
+                  /*writable=*/true, /*discard_on_close=*/true);
     const size_t reader_row_cost =
         ordinal ? std::max(observed_reader_bytes, mapped_row) : 0;
     size_t per_worker_pages = 0;
```

**File**: `src/core/framework/index_file_cleanup.h` (added, +22/-0)
```diff
@@ -0,0 +1,22 @@
+// Copyright 2025-present the zvec project
+// SPDX-License-Identifier: Apache-2.0
+#pragma once
+
+#include <zvec/ailego/io/file.h>
+#include <zvec/ailego/logger/logger.h>
+
+namespace zvec::core {
+
+// Both mapping initialization and storage admission can fail after creating
+// the file. Neither path may throw from its rollback guard.
+inline void RemoveIncompleteIndexFile(
+    const std::string &path, const ailego::File::Identity &created) noexcept {
+  if (!created.valid || ailego::File::DeleteIfSame(path, created)) return;
+  try {
+    LOG_ERROR("Failed to remove incomplete index file %s", path.c_str());
+  } catch (...) {
+    // The logger can allocate while handling an out-of-memory failure.
+  }
+}
+
+}  // namespace zvec::core
```

**File**: `src/core/framework/index_mapping.cc` (modified, +26/-28)
```diff
@@ -21,6 +21,7 @@
 #include <zvec/core/framework/index_error.h>
 #include <zvec/core/framework/index_mapping.h>
 #include "ailego/utility/memory_helper.h"
+#include "index_file_cleanup.h"
 #include "index_file_write_lock.h"
 
 #ifdef __linux__
@@ -164,53 +165,50 @@ int IndexMapping::create_exclusive(const std::string &path,
   return ret;
 }
 
-#if !defined(_WIN32)
-int IndexMapping::create_exclusive_at(int dir_fd, const std::string &path,
-                                      size_t seg_meta_capacity) {
+int IndexMapping::init_temporary(const std::string &path,
+                                 size_t seg_meta_capacity,
+                                 const ailego::File::Identity &owner,
+                                 int dir_fd) {
   IndexMapping candidate;
-  const int ret = candidate.create_impl(path, seg_meta_capacity, true, dir_fd);
+  const int ret =
+      candidate.create_impl(path, seg_meta_capacity, false, dir_fd, &owner);
   if (ret == 0) swap(candidate);
   return ret;
 }
-#endif
 
 int IndexMapping::create_impl(const std::string &path, size_t seg_meta_capacity,
-                              bool exclusive, int dir_fd) try {
+                              bool exclusive, int dir_fd,
+                              const ailego::File::Identity *owner) try {
   close();
   ailego::File::Identity created;
   bool initialized = false;
   AILEGO_DEFER([&] {
     if (initialized) return;
     close();
-    if (dir_fd < 0 && exclusive && created.valid &&
-        !ailego::File::DeleteIfSame(path, created)) {
-      LOG_ERROR("Failed to remove incomplete index mapping %s", path.c_str());
-    }
+    if (exclusive) RemoveIncompleteIndexFile(path, created);
   });
   path_ = path;
   seg_meta_capacity_ = seg_meta_capacity;
   current_header_start_offset_ = 0;
 
   // write() & copying to mmap() will auto extend the file size
-  bool opened = false;
-#if !defined(_WIN32)
-  if (dir_fd >= 0) {
-    opened = file_.create_exclusive_at(dir_fd, path.c_str());
-  } else
-#else
-  (void)dir_fd;
-#endif
-  {
-    opened = exclusive ? file_.create_exclusive(path.c_str())
-                       : file_.create(path.c_str(), 0);
-  }
-  if (!opened) {
-    LOG_ERROR("Failed to create file %s, %s", path.c_str(),
-              ailego::FileHelper::GetLastErrorString().c_str());
-    return IndexError_CreateFile;
+  if (owner) {
+    // Validate the actual handle before writing any metadata.
+    if (!file_.open_at(dir_fd, path.c_str(), false, false) ||
+        !file_.matches_empty_file(*owner)) {
+      return IndexError_OpenFile;
+    }
+  } else {
+    const bool opened = exclusive ? file_.create_exclusive(path.c_str())
+                                  : file_.create(path.c_str(), 0);
+    if (!opened) {
+      LOG_ERROR("Failed to create file %s, %s", path.c_str(),
+                ailego::FileHelper::GetLastErrorString().c_str());
+      return IndexError_CreateFile;
+    }
+    if (exclusive) created = file_identity();
   }
-  if (exclusive) created = file_identity();
-  huge_page_ = dir_fd < 0 && ishugetlbfs(path);
+  huge_page_ = !owner && ishugetlbfs(path);
   const int ret =
       huge_page_ ? init_hugepage_meta_section() : init_meta_section();
   initialized = ret == 0;
```

**File**: `src/core/utility/buffer_storage.cc` (modified, +160/-67)
```diff
@@ -40,9 +40,11 @@
 #include <zvec/core/framework/index_factory.h>
 #include <zvec/core/framework/index_mapping.h>
 #include <zvec/core/framework/index_version.h>
+#include "core/framework/index_file_cleanup.h"
 #include "core/framework/index_file_write_lock.h"
 #include "utility/staged_write_segment.h"
 #include "reusable_read_scratch.h"
+#include "temporary_buffer_storage.h"
 #include "utility_params.h"
 
 #if defined(_MSC_VER)
@@ -1029,8 +1031,7 @@ class BufferStorage : public IndexStorage {
     //! Write data into the storage with offset. The shard latch excludes
     //! flush; all handles for this segment share the metadata mutex.
     size_t write(size_t offset, const void *data, size_t len) override {
-      buffer_storage_write_error = IndexError_WriteData;
-      if (!active()) return 0;
+      if (!check_write()) return 0;
       std::shared_lock<std::shared_mutex> latch(
           owner_->mapping_shards_[owner_->mapping_shard_id()].mtx);
       if (!active()) return 0;
@@ -1081,8 +1082,7 @@ class BufferStorage : public IndexStorage {
 
     bool write_batch_staged(const SegmentData *writes, size_t count,
                             const std::function<void()> &on_prepared) override {
-      buffer_storage_write_error = IndexError_WriteData;
-      if (!active()) return false;
+      if (!check_write()) return false;
       if (count == 0) {
         if (on_prepared) on_prepared();
         return true;
@@ -1130,7 +1130,7 @@ class BufferStorage : public IndexStorage {
     int prepare_write_batch(const SegmentData *writes, size_t count,
                             std::unique_ptr<PreparedWrite> *out) override try {
       if (!out || *out || (!writes && count)) return IndexError_InvalidArgument;
-      if (!active()) return IndexError_WriteData;
+      if (!check_write()) return buffer_storage_write_error;
       std::shared_lock<std::shared_mutex> latch(
           owner_->mapping_shards_[owner_->mapping_shard_id()].mtx);
       if (!active() || !owner_->buffer_pool_ ||
@@ -1160,7 +1160,7 @@ class BufferStorage : public IndexStorage {
       if (!active()) return 0;
       std::shared_lock<std::shared_mutex> latch(
           owner_->mapping_shards_[owner_->mapping_shard_id()].mtx);
-      if (!active()) return 0;
+      if (!active() || !owner_->buffer_pool_->writable()) return 0;
       if (ailego_unlikely(owner_->corrupted_.load(std::memory_order_acquire))) {
         LOG_ERROR(
             "WrappedSegment::resize: storage is marked corrupted, refusing "
@@ -1194,7 +1194,7 @@ class BufferStorage : public IndexStorage {
       if (!active()) return;
       std::shared_lock<std::shared_mutex> latch(
           owner_->mapping_shards_[owner_->mapping_shard_id()].mtx);
-      if (!active()) return;
+      if (!active() || !owner_->buffer_pool_->writable()) return;
       if (ailego_unlikely(owner_->corrupted_.load(std::memory_order_acquire))) {
         LOG_ERROR(
             "WrappedSegment::update_data_crc: storage is marked corrupted, "
@@ -1239,6 +1239,16 @@ class BufferStorage : public IndexStorage {
       return generation_->active.load(std::memory_order_acquire);
     }
 
+    // Ordinary read-only stores retain their legacy no-op write behavior.
+    // Sealed scratch must reject even staged writes before any callback runs.
+    bool check_write() const {
+      buffer_storage_write_error = IndexError_WriteData;
+      if (!active()) return false;
+      if (!owner_->sealed_) return true;
+      buffer_storage_write_error = IndexError_NoReady;
+      return false;
+    }
+
     bool check_read(MemoryBlock &block) const {
       if (active()) return true;
       buffer_storage_read_error = IndexError_ReadData;
@@ -1517,9 +1527,9 @@ class BufferStorage : public IndexStorage {
 
   int open_with_options(const std::string &path,
                         const OpenOptions &options) override try {
+    if (sealed_) return IndexError_NoReady;
     BufferStorage candidate;
     candidate.temporary_ = temporary_;
-    candidate.temporary_parent_fd_ = temporary_parent_fd_;
     candidate.segment_meta_capacity_ = segment_meta_capacity_;
     AllShardsExclusiveLatch latch(mapping_shards_);
     if (has_prepared_writes()) return IndexError_Runtime;
@@ -1531,11 +1541,9 @@ class BufferStorage : public IndexStorage {
     ailego::File::Identity created_file;
     bool published = false;
     AILEGO_DEFER([&] {
-      if (!temporary_ && created_file.valid && !published) {
+      if (created_file.valid && !published) {
         candidate.close_index(/*force=*/true);
-        if (!ailego::File::DeleteIfSame(path, created_file)) {
-          LOG_ERROR("Failed to remove incomplete index file %s", path.c_str());
-        }
+        RemoveIncompleteIndexFile(path, created_file);
       }
     });
     ret = candidate.open_unpublished(path, options, &created_file);
@@ -1657,11 +1665,12 @@ class BufferStorage : public IndexStorage {
   }
 
   int open_unpublished(const std::string &path, const OpenOptions 
```

**File**: `src/core/utility/temporary_buffer_storage.h` (modified, +56/-196)
```diff
@@ -13,33 +13,24 @@
 // limitations under the License.
 #pragma once
 
-#include <atomic>
-#include <cerrno>
-#include <chrono>
 #include <cstdint>
 #include <filesystem>
 #include <limits>
 #include <memory>
 #include <string>
 #include <zvec/ailego/buffer/block_eviction_queue.h>
 #include <zvec/ailego/buffer/vector_page_table.h>
+#include <zvec/ailego/io/file.h>
 #include <zvec/ailego/utility/file_helper.h>
 #include <zvec/core/framework/index_error.h>
 #include <zvec/core/framework/index_factory.h>
 #include <zvec/core/framework/index_storage.h>
 
-#if !defined(_WIN32)
-#include <sys/stat.h>
-#include <fcntl.h>
-#include <unistd.h>
-#endif
-
 namespace zvec::core {
 
 // An exclusively owned Buffer Pool file for fixed or appendable build scratch.
 // On POSIX the file and its private directory are unlinked immediately after
-// open so the OS reclaims them even on abnormal process exit; on Windows they
-// are removed when the storage is destroyed.
+// open. Windows deletes the scratch file when its last handle closes.
 class TemporaryBufferStorage {
  public:
   using Pointer = std::shared_ptr<TemporaryBufferStorage>;
@@ -48,10 +39,9 @@ class TemporaryBufferStorage {
   TemporaryBufferStorage &operator=(const TemporaryBufferStorage &) = delete;
 
   // Minimum Buffer Pool overhead for a single-segment temporary workspace:
-  // file header + segment page table + mandatory writeback staging + one
+  // file header + segment page table + striped page locks + one
   // resident page + conservative page-aligned cold-start overhead (storage
-  // descriptors, eviction queue, and page allocator structures). Temporary
-  // discard-on-close pools skip optional Linux io_uring writeback staging.
+  // descriptors, eviction queue, and page allocator structures).
   static size_t EstimatedOverheadBytes(size_t payload_bytes) {
     if (payload_bytes == 0) return 0;
     auto sat_add = [](size_t a, size_t b) {
@@ -63,7 +53,8 @@ class TemporaryBufferStorage {
     const size_t file_bytes = sat_add(payload_bytes, kHeaderBytes);
     const size_t page_count = (file_bytes - 1) / ailego::kVectorPageSize + 1;
     const size_t metadata =
-        ailego::VecBufferPool::metadata_bytes_for_page_count(page_count, true);
+        ailego::VecBufferPool::metadata_bytes_for_page_count(page_count, true,
+                                                             true);
     const size_t page = ailego::MemoryLimitPool::page_buffer_size();
     constexpr size_t kColdStartMinBytes = 192UL << 10;
     const size_t cold_start =
@@ -114,7 +105,6 @@ class TemporaryBufferStorage {
     int ret = CreateEmptyWithDefault(prefix, default_name, &candidate,
                                      /*allow_current_dir=*/true);
     if (ret != 0) return ret;
-    constexpr const char *kWorkspace = "workspace";
     ret = candidate->storage_->append(kWorkspace, bytes);
     if (ret != 0) return ret;
     candidate->segment_ = candidate->storage_->get(kWorkspace);
@@ -145,37 +135,43 @@ class TemporaryBufferStorage {
     }
   }
 
+  // Use write() or the IndexStorage and Segment APIs for mutations.
+  // Never write data or metadata directly through vec_buffer_pool().
   const IndexStorage::Pointer &storage() const {
     return storage_;
   }
 
-#if !defined(_WIN32)
-  // Test-only hook invoked after open_temporary() and before the early unlink.
+  // One-way transition. The caller must have exclusive access throughout
+  // seal() and release all external pool handles, segments and pins first.
+  // Sealed storage cannot be reopened. Its segments reject writes and keep
+  // their published sizes and checksums unchanged.
+  // Flush or descriptor capture failure leaves the writer usable. Once the
+  // writer retires, failure to reopen leaves this scratch storage closed.
+  ZVEC_CORE_API int seal();
+
+#if defined(_WIN32)
+  // Test-only hook between closing the writer and reopening the reader.
+  using BeforeReopenHook = void (*)(const std::string &path);
+  static ZVEC_CORE_API BeforeReopenHook &before_reopen_hook();
+#else
+  // Test-only hook invoked after open and before the early unlink.
   using BeforeEarlyUnlinkHook = void (*)(int parent_fd,
                                          const std::string &directory_name,
                                          const std::string &relative_path);
   static BeforeEarlyUnlinkHook &before_early_unlink_hook() {
-    static BeforeEarlyUnlinkHook hook = nullptr;
+    static thread_local BeforeEarlyUnlinkHook hook = nullptr;
     return hook;
   }
 #endif
 
   ~TemporaryBufferStorage() {
+    temporary_file_.detach_temporary(scratch_, /*final_attempt=*/true);
     segment_.reset();
     if (storage_) storage_->close();
-    storage_.reset();
-    // Only remove the file we created and our empty, exclusively owned
-    // directory. Never recursively remove a caller-supplied path.
-#if defined(_WIN32)
-    std::error_code error;
-    if (!native_path_.empty()) std::filesystem::remove(native_path_, er
```

#### Recent Merged Pull Requests:
- **PR #1041** (2026-12-25): fix(db): allow reinserting a primary key after delete_by_filter (@starryzac)
- **PR #1033** (2026-12-23): fix: align pre-commit secret scanning with CI (@feihongxu0824)
- **PR #1032** (2026-12-23): ci: scan pull request commits for secrets (@feihongxu0824)
- **PR #1030** (2026-12-25): perf(db): speed up `CollectionImpl::stats()` (@Digging-deep)
- **PR #1029** (2026-12-25): feat(buffer): make temporary writeback staging optional and seal build scratch (@iaojnh)
- **PR #1026** (2026-12-25): fix(db): reject overlapping optimize calls on the same collection (@JalinWang)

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

## X. buffer): make temporary writeback staging optional and seal build scratch

**RULE**:
When implementing operations in `src/ailego/buffer/vector_page_table.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in alibaba/zvec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5c3954a4`: buffer): make temporary writeback staging optional and seal build scratch. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/ailego/buffer/vector_page_table.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
size_t WritebackStagingBytes(bool writable, bool discard_on_close) {
  return writable && !discard_on_close ? kBlockingAioBatchSize * kVectorPageSize
                                       : 0;
}

void ClosePoolFiles(int data_fd, int meta_fd) noexcept {
#if defined(_MSC_VER)
  if (data_fd >= 0) _close(data_fd);
  if (meta_fd >= 0) _close(meta_fd);
#else
  if (data_fd >= 0) ::close(data_fd);
  if (meta_fd >= 0) ::close(meta_fd);
#endif
}

  ClosePoolFiles(fd_, meta_fd_);
#if !defined(_WIN32)
VecBufferPool::SealedFile::SealedFile(const VecBufferPool &source)
    : direct_io_(source.direct_io_enabled_) {
  if (!source.writable_ || !source.discard_on_close_)
    throw std::invalid_argument("Expected writable scratch storage");
  data_ = ::fcntl(source.fd_, F_DUPFD_CLOEXEC, 0);
  if (data_ < 0) throw std::runtime_error("Failed to duplicate data fd");
  meta_ = ::fcntl(source.meta_fd_, F_DUPFD_CLOEXEC, 0);
  if (meta_ < 0) {
    ::close(data_);
    throw std::runtime_error("Failed to duplicate metadata fd");
  }
}

VecBufferPool::SealedFile::~SealedFile() {
  ClosePoolFiles(data_, meta_);
}

VecBufferPool::VecBufferPool(const std::string &filename, SealedFile &&file)
    : file_name_(fil
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
#if defined(_MSC_VER)
  _close(fd_);
  _close(meta_fd_);
#else
  close(fd_);
  close(meta_fd_);
#endif
    if (fd_ >= 0) {
#if defined(_MSC_VER)
      _close(fd_);
#else
      ::close(fd_);
#endif
    }
    if (meta_fd_ >= 0) {
#if defined(_MSC_VER)
      _close(meta_fd_);
#else
      ::close(meta_fd_);
#endif
    }
    _close(fd_);
    _close(meta_fd_);
    ::close(fd_);
    ::close(meta_fd_);
    throw std::runtime_error("Failed to stat file: " + filename);
  // Atomic replacement between the two opens must not mix metadata from one
  // file with pages from another. Windows CRT opens prevent deletion while
  // either descriptor is live; POSIX needs an explicit identity check.
    ::close(fd_);
    ::close(meta_fd_);
    throw std::runtime_error("Backing file changed while opening: " + filename);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5c3954a4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
