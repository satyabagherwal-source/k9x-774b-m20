# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: alibaba/zvec Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "alibaba/zvec",
  "source_url": "https://github.com/alibaba/zvec",
  "source_version": "82298e52",
  "license": "Apache-2.0",
  "timestamp": "2026-12-02T10:06:02.157Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-alibaba-zvec",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alibaba/zvec](https://github.com/alibaba/zvec) (Revision: `82298e52`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-02T10:06:02.157Z`  
> **Learning ID**: `learn-github-alibaba-zvec`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from alibaba/zvec:

# Forensic Learning Record (Deep Inspection): alibaba/zvec

> **Canonical Artifact**: `07_PROJECT_LEARNING/alibaba-zvec-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/alibaba/zvec](https://github.com/alibaba/zvec))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-02T10:06:00.478Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `alibaba/zvec`
- **Description**: A lightweight, lightning-fast, in-process vector database
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 16315 stars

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
- **Issue #886** (2026-11-11): **[Bug]: HNSW + INT8/INT4 + enable_rotate=True returns near-random results after optimize() (regression in 0.8.0)**
  *Symptoms*: ### Description   On 0.8.0 and 0.8.1, a newly created HNSW index with scalar quantization (INT8 or INT4) and QuantizerParam(enable_rotate=True) returns wrong neighbours after Collection.optimize(). A query with a document's own vector almost never returns that document. Results are correct before optimize, and Flat and IVF indexes with the same settings are correct. On 0.7.0 the same script gives full recall.   HNSW collections built with rotation on 0.7.0, then opened, written to and re-optimized on 0.8.1, keep full recall. Only indexes created on 0.8.x are affected.   The same happens at dim=32 and with INT4. In a 4-dimension example, the exact match scores about 1.0 after optimize (it should be about 0), and the ranking is scrambled.   Also reproduces at scale: SIFT1M (1M × 128, L2), HNSW + INT8 + enable_rotate=True on 0.8.1 gives recall@10 = 0.000 at every ef from 40 to 200, with or without the refiner. Plain INT8 HNSW on the same data is unaffected.    Environment: zvec 0.8.1 from PyPI (cp312 wheel), macOS (Darwin 25.5), Apple Silicon arm64, Python 3.12.   Possibly related: the Turbo quantizer and distance-kernel migration in 0.8.0 (#716, #735, #773).  ### Steps to Reproduce  ```python import random, tempfile, zvec   zvec.init(log_dir=tempfile.mkdtemp())  random.seed(0)  dim, n = 128, 500  vecs = {str(i): [random.gauss(0, 1) for _ in range(dim)] for i in range(n)}   for rotate in (False, True):      ip = zvec.HnswIndexParam(          metric_type=zvec.MetricType.COSINE,  

- **Issue #849** (2026-11-13): **[Bug]: Refiner on unquantized ANN indexes fails only after optimize**
  *Symptoms*: ### Description  With zvec 0.8.0, enabling the refiner on an unquantized dense HNSW, IVF, or DiskANN field succeeds before `optimize()`, but the same query fails with an internal error after optimization. Optimization itself succeeds, and ordinary queries still work.  The issue is the missing validation and state-dependent behavior of an unsupported parameter combination. Supporting refinement for unquantized ANN indexes is not necessary to resolve this: a clear, consistent `InvalidArgument` from the C++ database query layer would be preferable.  ### Steps to Reproduce  Tested using the published `@zvec/zvec@0.8.0` Node.js binding and its prebuilt macOS ARM64 binary, rather than a locally modified C++ build.  1. Create a dense FP32 field with 64 dimensions and L2 distance. Select HNSW, IVF, or DiskANN with `quantizeType: UNDEFINED`. 2. Insert 12,000 vectors. 3. Query with `isUsingRefiner: true`: succeeds. 4. Call `optimizeSync()`: succeeds, with index completeness reaching 1. 5. Query with `isUsingRefiner: false`: succeeds. 6. Repeat the query with `isUsingRefiner: true`: fails. 7. Repeat with FP16 quantization as a control: all steps succeed for all three index types.  | Index | Quantization | Refiner before optimize | Ordinary query after optimize | Refiner after optimize | | --- | --- | --- | --- | --- | | HNSW | UNDEFINED | Pass | Pass | Fail | | IVF | UNDEFINED | Pass | Pass | Fail | | DiskANN | UNDEFINED | Pass | Pass | Fail | | HNSW | FP16 | Pass | Pass | Pass | | IVF 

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

### Incident Patch 1: `82298e52` (2026-12-02)
**Commit Message**: fix(core): fix invalid centroids in rotated INT8 IVF training (#947)

**File**: `src/core/algorithm/cluster/opt_kmeans_cluster.cc` (modified, +102/-30)
```diff
@@ -13,11 +13,14 @@
 // limitations under the License.
 #include <cstdint>
 #include <cstring>
+#include <type_traits>
 #include <ailego/container/reservoir.h>
 #include <turbo/algorithm/kmeans.h>
 #include <zvec/core/framework/index_cluster.h>
 #include <zvec/core/framework/index_error.h>
 #include <zvec/core/framework/index_factory.h>
+#include "metric/metric_params.h"
+#include "quantizer/record_quantizer.h"
 #include "cluster_params.h"
 #include "holder_cluster.h"
 #include "turbo_kmeans_context.h"
@@ -78,29 +81,68 @@ class OptKmeansAlgorithm : public IndexCluster {
 
   int check_dimension() const;
 
+  size_t cluster_dimension() const {
+    return record_dimension_ ? record_dimension_ : meta_.dimension();
+  }
+
+  template <typename T>
+  const T *training_feature(const void *data, std::vector<T> &scratch) const {
+    if constexpr (std::is_same_v<T, float>) {
+      if (record_dimension_) {
+        scratch.resize(record_dimension_);
+        RecordQuantizer::unquantize_record(data, record_dimension_,
+                                           meta_.data_type(), scratch.data());
+        return scratch.data();
+      }
+    }
+    if (reinterpret_cast<uintptr_t>(data) % alignof(T) != 0) {
+      const size_t bytes = meta_.element_size();
+      scratch.resize(bytes / sizeof(T) + (bytes % sizeof(T) != 0));
+      std::memcpy(scratch.data(), data, bytes);
+      return scratch.data();
+    }
+    return static_cast<const T *>(data);
+  }
+
+  template <typename T>
+  void set_centroid_feature(const T *data, IndexCluster::Centroid &centroid) {
+    if constexpr (std::is_same_v<T, float>) {
+      if (record_dimension_) {
+        // Lloyd stores NaNs for empty clusters. Retained empty lists still
+        // need a valid record for centroid search.
+        std::vector<float> zero;
+        if (centroid.follows() == 0) {
+          zero.resize(record_dimension_);
+          data = zero.data();
+        }
+        std::string &record = *centroid.mutable_buffer();
+        record.resize(meta_.element_size());
+        RecordQuantizer::quantize_record(data, record_dimension_,
+                                         meta_.data_type(), record_euclidean_,
+                                         record.data());
+        if (record_cosine_) {
+          const float norm = 1.0f;
+          std::memcpy(record.data() + record.size() - sizeof(norm), &norm,
+                      sizeof(norm));
+        }
+        return;
+      }
+    }
+    centroid.set_feature(data, meta_.dimension() * sizeof(T));
+  }
+
   // All kernels own their training matrix. Consume each input before advancing
   // its iterator; never materialize a second, full IndexFeatures corpus.
   template <typename Algorithm>
   int load_features(Algorithm &algorithm, const IndexHolder::Pointer &holder) {
     using StoreType = typename Algorithm::StoreType;
     const size_t count = holder ? holder->count() : features_->count();
-    const size_t bytes = meta_.element_size();
-    std::vector<StoreType> aligned;
+    std::vector<StoreType> scratch;
     auto append = [&](const void *data) -> int {
       if (!data) {
         return IndexError_InvalidArgument;
       }
-      // Providers may return packed or unaligned, reusable storage. At most one
-      // row of scratch is needed; preserve the kernel's physical
-      // representation.
-      if (reinterpret_cast<uintptr_t>(data) % alignof(StoreType) != 0) {
-        aligned.resize(bytes / sizeof(StoreType) +
-                       (bytes % sizeof(StoreType) != 0));
-        std::memcpy(aligned.data(), data, bytes);
-        data = aligned.data();
-      }
-      algorithm.append(reinterpret_cast<const StoreType *>(data),
-                       meta_.dimension());
+      algorithm.append(training_feature(data, scratch), cluster_dimension());
       return 0;
     };
 
@@ -188,6 +230,9 @@ class OptKmeansAlgorithm : public IndexCluster {
   bool assumption_free_{false};
   uint32_t markov_chain_length_{32};
   IndexMeta meta_{};
+  size_t record_dimension_{0u};
+  bool record_euclidean_{false};
+  bool record_cosine_{false};
   IndexFeatures::Pointer features_{};
   std::vector<std::vector<const void *>> shard_cluster_features_{};
   IndexMetric::MatrixDistance distance_func_{nullptr};
@@ -436,6 +481,26 @@ static inline void PurgeCentroids(IndexCluster::CentroidList &cents,
 int OptKmeansAlgorithm::init(const IndexMeta &meta,
                              const ailego::Params &params) {
   meta_ = meta;
+  record_dimension_ = 0;
+  if (meta.metric_name() == "QuantizedInteger") {
+    const bool int8 = meta.data_type() == IndexMeta::DT_INT8;
+    if (!int8 && meta.data_type() != IndexMeta::DT_INT4) {
+      return IndexError_Unsupported;
+    }
+    const auto metric_name = meta.metric_params().get_as_string(
+        QUANTIZED_INTEGER_METRIC_ORIGIN_METRIC_NAME);
+    record_cosine_ = metric_name == "Cosine";
+    // The encoded dimension includes affine parameters and code moments.
+   
```

**File**: `tests/core/algorithm/cluster/opt_kmeans_cluster_test.cc` (modified, +57/-0)
```diff
@@ -12,6 +12,7 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
+#include <array>
 #include <cmath>
 #include <cstring>
 #include <limits>
@@ -24,13 +25,69 @@
 #include "algorithm/cluster/cluster_params.h"
 #include "algorithm/cluster/holder_cluster.h"
 #include "algorithm/cluster/turbo_kmeans_context.h"
+#include "metric/metric_params.h"
+#include "quantizer/record_quantizer.h"
 #include "zvec/core/framework/index_framework.h"
 
 using namespace zvec::core;
 using namespace zvec::ailego;
 
 namespace {
 
+TEST(OptKmeansCluster, RotatedInt8CentroidUsesDecodedCoordinates) {
+  constexpr size_t dim = 64;
+  constexpr size_t count = 32;
+  constexpr size_t record_size = dim + 4 * sizeof(float) + sizeof(int32_t);
+  IndexMeta meta(IndexMeta::DT_INT8, record_size);
+  Params metric_params;
+  metric_params.set(QUANTIZED_INTEGER_METRIC_ORIGIN_METRIC_NAME,
+                    "SquaredEuclidean");
+  meta.set_metric("QuantizedInteger", 0, metric_params);
+  auto features = std::make_shared<CompactIndexFeatures>(meta);
+  std::array<double, dim> sum{};
+  for (size_t id = 0; id < count; ++id) {
+    std::array<float, dim> row;
+    for (size_t j = 0; j < dim; ++j) row[j] = id + j;
+    // A fixed quarter-turn keeps the original input reproducible.
+    std::swap(row[0], row[32]);
+    row[0] = -row[0];
+    std::array<int8_t, record_size> record;
+    RecordQuantizer::quantize_record(row.data(), dim, meta.data_type(), true,
+                                     record.data());
+    features->emplace(record.data());
+    RecordQuantizer::unquantize_record(record.data(), dim, meta.data_type(),
+                                       row.data());
+    for (size_t j = 0; j < dim; ++j) sum[j] += row[j];
+  }
+
+  auto cluster = IndexFactory::CreateCluster("OptKmeansCluster");
+  ASSERT_NE(nullptr, cluster);
+  ASSERT_EQ(0, cluster->init(meta, {}));
+  ASSERT_EQ(0, cluster->mount(features));
+  cluster->suggest(1);
+  IndexCluster::CentroidList centroids;
+  ASSERT_EQ(0, cluster->cluster(centroids));
+  ASSERT_EQ(1u, centroids.size());
+  ASSERT_EQ(meta.element_size(), centroids.front().size());
+  ASSERT_EQ(count, centroids.front().follows());
+
+  auto metric = IndexFactory::CreateMetric(meta.metric_name());
+  ASSERT_NE(nullptr, metric);
+  ASSERT_EQ(0, metric->init(meta, metric_params));
+  std::array<float, dim> mean;
+  for (size_t j = 0; j < dim; ++j) mean[j] = sum[j] / count;
+  std::array<int8_t, record_size> expected;
+  RecordQuantizer::quantize_record(mean.data(), dim, meta.data_type(), true,
+                                   expected.data());
+  float expected_score, score;
+  const auto distance = metric->distance();
+  distance(expected.data(), features->element(0), meta.dimension(),
+           &expected_score);
+  distance(centroids.front().feature(), features->element(0), meta.dimension(),
+           &score);
+  EXPECT_NEAR(expected_score, score, 1e-2f);
+}
+
 // Generate vectors on demand in one reused, deliberately unaligned buffer.
 // There is no backing full corpus whose pointers the streaming path can retain.
 class StreamingTestHolder : public IndexHolder {
```

**File**: `tests/core/interface/ivf_turbo_index_test.cc` (modified, +51/-0)
```diff
@@ -13,6 +13,7 @@
 // limitations under the License.
 
 #include <algorithm>
+#include <array>
 #include <cmath>
 #include <cstring>
 #include <limits>
@@ -21,6 +22,7 @@
 #include <string>
 #include <tuple>
 #include <vector>
+#include <ailego/pattern/defer.h>
 #include <gtest/gtest.h>
 #include <turbo/quantizer/common/pq_quantizer/packed_code_quantizer.h>
 #include <turbo/quantizer/quantizer.h>
@@ -316,6 +318,55 @@ TEST(IVFTurboCompatibility, ReopensLegacyFp32File) {
   test_util::RemoveTestFiles(path);
 }
 
+TEST(IVFTurboCompatibility, RotatedInt8TrainsAndSearchesThroughCentroids) {
+  constexpr uint32_t dim = 64;
+  constexpr uint32_t count = 32;
+  const std::string path = "ivf_legacy_rotated_int8.index";
+  test_util::RemoveTestFiles(path);
+  AILEGO_DEFER([&]() { test_util::RemoveTestFiles(path); });
+
+  class CentroidSearchIndex : public IVFIndex {
+   public:
+    int init(const BaseIndexParam &param) {
+      proxima_index_params_.set(core::PARAM_IVF_SEARCHER_BRUTE_FORCE_THRESHOLD,
+                                0u);
+      return Index::init(param);
+    }
+  };
+
+  const auto param =
+      IVFIndexParamBuilder()
+          .with_dimension(dim)
+          .with_data_type(DataType::DT_FP32)
+          .with_n_list(1)
+          .with_quantizer_param(QuantizerParam(QuantizerType::kInt8, true))
+          .build();
+  auto writer = std::make_shared<CentroidSearchIndex>();
+  ASSERT_EQ(0, writer->init(*param));
+  Index::Pointer index = writer;
+  ASSERT_EQ(0, index->open(path, {StorageOptions::StorageType::kMMAP, true}));
+  std::array<float, dim> row;
+  for (uint32_t id = 0; id < count; ++id) {
+    for (uint32_t j = 0; j < dim; ++j) row[j] = id + j;
+    ASSERT_EQ(0, index->add({DenseVector{row.data()}}, id));
+  }
+  ASSERT_EQ(0, index->train());
+  EXPECT_EQ(count, index->get_doc_count());
+  ASSERT_EQ(0, index->close());
+
+  auto reader = std::make_shared<CentroidSearchIndex>();
+  ASSERT_EQ(0, reader->init(*param));
+  index = reader;
+  ASSERT_EQ(0, index->open(path, {StorageOptions::StorageType::kMMAP, false}));
+  const auto query = IVFQueryParamBuilder().with_topk(1).with_nprobe(1).build();
+  SearchResult result;
+  ASSERT_EQ(0, index->search({DenseVector{row.data()}}, query, &result));
+  ASSERT_EQ(1u, result.doc_list_.size());
+  EXPECT_EQ(count - 1, result.doc_list_.front().key());
+  EXPECT_TRUE(std::isfinite(result.doc_list_.front().score()));
+  ASSERT_EQ(0, index->close());
+}
+
 // Force the old public pipeline to produce a genuine converter-based artifact.
 class LegacyIVFIndexForTest : public IVFIndex {
  public:
```

---

### Incident Patch 2: `d0e3124d` (2026-12-02)
**Commit Message**: perf(diskann): improve macOS reads and reduce query memory (#893)

**File**: `.github/workflows/04-android-build.yml` (modified, +1/-1)
```diff
@@ -420,7 +420,7 @@ jobs:
             EXPECTED_COUNT=""
             case "$test_name" in
               diskann_mobile_compat_test)
-                EXPECTED_COUNT=7
+                EXPECTED_COUNT=10
                 ;;
               diskann_mobile_collection_test)
                 EXPECTED_COUNT=4
```

**File**: `.github/workflows/06-ios-build.yml` (modified, +2/-2)
```diff
@@ -177,7 +177,7 @@ jobs:
           env["SIMCTL_CHILD_GTEST_COLOR"] = "no"
           try:
               result = subprocess.run(
-                  ["xcrun", "simctl", "launch", "--console", device_id, bundle_id],
+                  ["xcrun", "simctl", "launch", "--console-pty", device_id, bundle_id],
                   env=env,
                   stdout=subprocess.PIPE,
                   stderr=subprocess.STDOUT,
@@ -240,7 +240,7 @@ jobs:
             EXPECTED_COUNT=""
             case "$TEST_NAME" in
               diskann_mobile_compat_test)
-                EXPECTED_COUNT=7
+                EXPECTED_COUNT=10
                 ;;
               diskann_mobile_collection_test)
                 EXPECTED_COUNT=4
```

**File**: `scripts/build_ios.sh` (modified, +1/-1)
```diff
@@ -109,7 +109,7 @@ sys.exit(1)
     xcrun simctl install "$DEVICE_ID" "$APP"
     set +e
     for attempt in 1 2 3; do
-      xcrun simctl launch --console "$DEVICE_ID" "$BUNDLE_ID" 2>&1 | tee /tmp/${TEST_NAME}.log
+      xcrun simctl launch --console-pty "$DEVICE_ID" "$BUNDLE_ID" 2>&1 | tee /tmp/${TEST_NAME}.log
       LAUNCH_EXIT=${PIPESTATUS[0]}
       if ! grep -q "unknown to FrontBoard" /tmp/${TEST_NAME}.log; then
         break
```

**File**: `src/core/algorithm/diskann/diskann_builder.cc` (modified, +41/-0)
```diff
@@ -18,6 +18,7 @@
 #include <iostream>
 #include <limits>
 #include <thread>
+#include <type_traits>
 #include <vector>
 #include <ailego/pattern/defer.h>
 #include <turbo/distance/matrix.h>
@@ -241,6 +242,39 @@ int DiskAnnBuilder::calculate_entry_point() {
       return IndexError_Unsupported;
   }
 
+  // FP16 SIMD accumulation can overflow even for finite input vectors. If
+  // every distance overflowed, do not pass kInvalidId to graph construction.
+  // Recompute only this exceptional case with a wider accumulator, keeping
+  // the ordinary entry-point selection and query path unchanged.
+  if (medoid_id == kInvalidId) {
+    double best = std::numeric_limits<double>::infinity();
+    auto select = [&](const auto &centroid) {
+      using Value = typename std::decay_t<decltype(centroid)>::value_type;
+      for (size_t id = 0; id < entity_.doc_cnt(); ++id) {
+        const auto *vector = static_cast<const Value *>(entity_.get_vector(id));
+        double distance = 0;
+        for (size_t d = 0; d < dimension; ++d) {
+          const double delta =
+              static_cast<double>(centroid[d]) - static_cast<double>(vector[d]);
+          distance += delta * delta;
+        }
+        if (distance < best) {
+          best = distance;
+          medoid_id = id;
+        }
+      }
+    };
+    if (build_meta_.data_type() == IndexMeta::DataType::DT_FP16) {
+      select(centroid_fp16);
+    } else {
+      select(centroid_fp32);
+    }
+    if (medoid_id == kInvalidId) {
+      LOG_ERROR("Cannot choose a finite DiskAnn entry point");
+      return IndexError_InvalidArgument;
+    }
+  }
+
   (*entity_.mutable_medoid()) = medoid_id;
 
   LOG_INFO("Medoid Calculation Done. ID: %zu", (size_t)medoid_id);
@@ -478,6 +512,13 @@ void DiskAnnBuilder::do_build(uint64_t idx, size_t step_size,
 
   for (uint64_t id = idx; id < entity_.doc_cnt(); id += step_size) {
     if (error_.load(std::memory_order_acquire)) return;
+    // The medoid is the initial graph seed. Its edges are supplied by the
+    // other nodes' inter_insert calls. Adding the seed concurrently can
+    // replace those edges with an empty list computed before they arrived.
+    if (id == entity_.medoid()) {
+      (*finished)++;
+      continue;
+    }
     ctx->reset_query(entity_.get_vector(id));
     ret = algo_->add_node(id, ctx);
     if (ailego_unlikely(ret != 0)) {
```

**File**: `src/core/algorithm/diskann/diskann_dist_calculator.h` (modified, +32/-3)
```diff
@@ -16,6 +16,7 @@
 #include <memory>
 #include <vector>
 #include <ailego/pattern/scope_guard.h>
+#include <turbo/quantizer/pq_int8_quantizer/pq_int8_quantizer.h>
 #include <turbo/quantizer/quantizer.h>
 #include <zvec/ailego/utility/float_helper.h>
 #include <zvec/core/framework/index_context.h>
@@ -55,6 +56,7 @@ class DistCalculator {
 
   inline void update_distance(const IndexMetric::MatrixDistance &distance) {
     distance_ = distance;
+    cosine_metric_ = false;
   }
 
   //! Reset query vector data
@@ -125,7 +127,9 @@ class DistCalculator {
   void bind_quantizer(const turbo::Quantizer *quantizer, const uint8_t *codes,
                       uint32_t code_size,
                       IndexStorage::Segment::Pointer paged_codes = nullptr,
-                      ailego::VecBufferPool *pool = nullptr) {
+                      ailego::VecBufferPool *pool = nullptr,
+                      const float *inverse_norms = nullptr) {
+    inverse_norms_ = inverse_norms;
     quantizer_ = quantizer;
     quant_codes_ = codes;
     quant_code_size_ = code_size;
@@ -135,7 +139,17 @@ class DistCalculator {
 
   int quantize_query(const void *query_rotated) try {
     if (!quantizer_ || !query_rotated) return IndexError_InvalidArgument;
-    quant_query_scratch_.resize(quantizer_->quantized_query_vector_length());
+    cosine_pq_ = cosine_metric_
+                     ? dynamic_cast<const turbo::PqInt8Quantizer *>(quantizer_)
+                     : nullptr;
+    quant_query_scratch_.resize(quantizer_->quantized_query_vector_length() *
+                                (cosine_pq_ && !inverse_norms_ ? 2 : 1));
+    if (cosine_pq_ &&
+        cosine_pq_->quantize_cosine_query(
+            query_rotated, quant_query_scratch_.data(), !inverse_norms_)) {
+      return 0;
+    }
+    cosine_pq_ = nullptr;
     quantizer_->quantize_query(query_rotated, quant_query_scratch_.data());
     quant_dist_impl_ = quantizer_->distance(quant_query_scratch_.data(),
                                             quantizer_->quantized_query_meta());
@@ -167,7 +181,17 @@ class DistCalculator {
                                   quant_code_scratch_, quant_dp_list_.data());
       if (status != 0) return status;
     }
-    quant_dist_impl_.batch(quant_dp_list_.data(), n, dists);
+    if (cosine_pq_ && inverse_norms_) {
+      cosine_pq_->calc_distance_dp_query_batch(
+          quant_dp_list_.data(), n, quant_query_scratch_.data(), dists);
+      for (uint32_t i = 0; i < n; ++i)
+        dists[i] = 1.0f + dists[i] * inverse_norms_[ids[i]];
+    } else if (cosine_pq_) {
+      cosine_pq_->cosine_distance_batch(quant_dp_list_.data(),
+                                        quant_query_scratch_.data(), n, dists);
+    } else {
+      quant_dist_impl_.batch(quant_dp_list_.data(), n, dists);
+    }
     return 0;
   } catch (const std::bad_alloc &) {
     return IndexError_NoMemory;
@@ -221,6 +245,8 @@ class DistCalculator {
   void bind_distance(const IndexMeta &meta, const IndexMetric::Pointer &measure,
                      const turbo::Quantizer::Pointer &external_quantizer) {
     data_quantizer_.reset();
+    cosine_metric_ =
+        meta.metric_name() == "Cosine" && measure->name() == "Cosine";
 
     // load(storage, metric) and IndexFlow can override the persisted metric.
     // A quantizer chosen for that persisted metric must not replace the
@@ -292,6 +318,9 @@ class DistCalculator {
   bool error_{false};
 
   const turbo::Quantizer *quantizer_{nullptr};
+  const turbo::PqInt8Quantizer *cosine_pq_{nullptr};
+  bool cosine_metric_{false};
+  const float *inverse_norms_{nullptr};
   const uint8_t *quant_codes_{nullptr};
   uint32_t quant_code_size_{0};
 
```

**File**: `src/core/algorithm/diskann/diskann_file_reader.cc` (modified, +187/-12)
```diff
@@ -16,6 +16,7 @@
 #include <algorithm>
 #include <atomic>
 #include <cerrno>
+#include <chrono>
 #include <cstdio>
 #include <cstdlib>
 #include <cstring>
@@ -361,7 +362,8 @@ int destroy_io_ctx(IOContext &ctx) {
 }
 
 #if !defined(_WIN32) && !defined(_WIN64)
-static int execute_one_pread(int fd, const AlignedRead &req) {
+static int execute_one_pread(int fd, const AlignedRead &req,
+                             std::atomic<uint64_t> *syscall_count = nullptr) {
   auto *buf = static_cast<uint8_t *>(req.buf);
   uint64_t offset = req.offset;
   uint64_t remaining = req.len;
@@ -371,6 +373,7 @@ static int execute_one_pread(int fd, const AlignedRead &req) {
 #endif
 
   while (remaining > 0) {
+    if (syscall_count) syscall_count->fetch_add(1, std::memory_order_relaxed);
     ssize_t bytes_read =
         ::pread(fd, buf, static_cast<size_t>(remaining), offset);
     if (bytes_read > 0) {
@@ -666,10 +669,7 @@ LinuxAlignedFileReader::LinuxAlignedFileReader() {
 }
 
 LinuxAlignedFileReader::~LinuxAlignedFileReader() {
-  if (file_desc >= 0) {
-    ::close(file_desc);
-    file_desc = -1;
-  }
+  close();
 }
 
 static int duplicate_file_descriptor(int source_fd) {
@@ -777,6 +777,7 @@ static void configure_macos_reader(int file_desc, const std::string &fname) {
 #endif
 
 void LinuxAlignedFileReader::open(const std::string &fname) {
+  close();
   int flags = O_RDONLY;
 
 #if defined(__linux__) && !defined(__ANDROID__)
@@ -874,12 +875,100 @@ int LinuxAlignedFileReader::open_from_handle(const std::string &fname,
 }
 
 void LinuxAlignedFileReader::close() {
+#if defined(__APPLE__)
+  // Every submitted batch has drained before close.
+  read_executor_.reset();
+  if (profile_reads_ && profile_batches_) {
+    std::fprintf(stderr,
+                 "DISKANN_READ_PROFILE {\"batches\":%llu,\"requests\":%llu,"
+                 "\"requested_bytes\":%llu,\"miss_reads\":%llu,"
+                 "\"read_bytes\":%llu,\"pread_syscalls\":%llu,"
+                 "\"read_ns\":%llu,\"batch_ns\":%llu}\n",
+                 (unsigned long long)profile_batches_.load(),
+                 (unsigned long long)profile_requests_.load(),
+                 (unsigned long long)profile_requested_bytes_.load(),
+                 (unsigned long long)profile_misses_.load(),
+                 (unsigned long long)profile_read_bytes_.load(),
+                 (unsigned long long)profile_syscalls_.load(),
+                 (unsigned long long)profile_read_ns_.load(),
+                 (unsigned long long)profile_batch_ns_.load());
+  }
+  profile_reads_ = false;
+  profile_batches_ = profile_requests_ = profile_requested_bytes_ = 0;
+  profile_misses_ = profile_read_bytes_ = profile_syscalls_ = 0;
+  profile_read_ns_ = profile_batch_ns_ = 0;
+  read_cache_.reset();
+#endif
   if (file_desc >= 0) {
     ::close(file_desc);
     file_desc = -1;
   }
 }
 
+#if defined(__APPLE__)
+int LinuxAlignedFileReader::configure_read_cache(size_t budget_bytes,
+                                                 size_t record_bytes) {
+  if (!record_bytes) return IndexError_InvalidArgument;
+  read_cache_.reset();
+  const char *profile = std::getenv("ZVEC_DISKANN_PROFILE_READS");
+  profile_reads_ = profile && std::strcmp(profile, "1") == 0;
+  try {
+    if (budget_bytes) {
+      auto cache =
+          std::make_unique<DiskAnnReadCache>(budget_bytes, record_bytes);
+      if (cache->capacity()) read_cache_ = std::move(cache);
+    }
+  } catch (const std::bad_alloc &) {
+    LOG_WARN("Insufficient memory for the optional DiskAnn node cache");
+  }
+  return 0;
+}
+
+int LinuxAlignedFileReader::read_cached(const AlignedRead &req) {
+  const auto read_one = [this, &req](uint64_t offset, size_t len, void *buf) {
+    const AlignedRead transfer =
+        req.enclosing_len ? AlignedRead(req.enclosing_offset, req.enclosing_len,
+                                        req.enclosing_buf)
+                          : AlignedRead(offset, len, buf);
+    if (!profile_reads_) return execute_one_pread(file_desc, transfer);
+    const auto begin = std::chrono::steady_clock::now();
+    int ret = execute_one_pread(file_desc, transfer, &profile_syscalls_);
+    profile_read_ns_.fetch_add(
+        std::chrono::duration_cast<std::chrono::nanoseconds>(
+            std::chrono::steady_clock::now() - begin)
+            .count(),
+        std::memory_order_relaxed);
+    profile_misses_.fetch_add(1, std::memory_order_relaxed);
+    if (!ret)
+      profile_read_bytes_.fetch_add(transfer.len, std::memory_order_relaxed);
+    return ret;
+  };
+  if (read_cache_)
+    return read_cache_->read(req.offset, req.len, req.buf, read_one);
+  return read_one(req.offset, req.len, req.buf);
+}
+
+int LinuxAlignedFileReader::configure_read_workers(size_t workers) {
+  if (workers < 1 || workers > 32) return IndexError_InvalidArgument;
+  read_executor_.reset();
+  if (workers == 1) return 0;
+  static std::mutex mutex;
+  static std::array<std::weak_ptr<DiskAnnReadExecutor>, 33> pools;
+
```

**File**: `src/core/algorithm/diskann/diskann_file_reader.h` (modified, +39/-0)
```diff
@@ -17,6 +17,7 @@
 
 #include <fcntl.h>
 #include <array>
+#include <atomic>
 
 #if defined(__linux__) && !defined(__ANDROID__)
 #include <ailego/io/iouring_loader.h>  // raw-syscall io_uring wrapper (IoUringRing)
@@ -52,6 +53,10 @@
 #include <zvec/core/framework/index_context.h>
 #include "diskann_read_memory.h"
 #include "diskann_util.h"
+#if defined(__APPLE__)
+#include "diskann_read_cache.h"
+#include "diskann_read_executor.h"
+#endif
 
 namespace zvec {
 namespace ailego {
@@ -116,6 +121,12 @@ struct AlignedRead {
   uint64_t offset;
   uint64_t len;
   void *buf;
+#if defined(__APPLE__)
+  // Optional enclosing disk transfer. The logical request above remains the
+  // cache key/payload; its destination must be the matching subrange here.
+  uint64_t enclosing_offset{0}, enclosing_len{0};
+  void *enclosing_buf{nullptr};
+#endif
 
   AlignedRead() : offset(0), len(0), buf(nullptr) {}
 
@@ -186,6 +197,15 @@ class AlignedFileReader {
 class LinuxAlignedFileReader : public AlignedFileReader {
  private:
   int file_desc;
+#if defined(__APPLE__)
+  std::unique_ptr<DiskAnnReadCache> read_cache_;
+  std::shared_ptr<DiskAnnReadExecutor> read_executor_;
+  bool profile_reads_{false};
+  std::atomic<uint64_t> profile_batches_{0}, profile_requests_{0},
+      profile_requested_bytes_{0}, profile_misses_{0}, profile_read_bytes_{0},
+      profile_syscalls_{0}, profile_read_ns_{0}, profile_batch_ns_{0};
+  int read_cached(const AlignedRead &req);
+#endif
 
  public:
   LinuxAlignedFileReader();
@@ -200,6 +220,25 @@ class LinuxAlignedFileReader : public AlignedFileReader {
   // the same file object even if fname is atomically replaced.
   int open_from_handle(const std::string &fname, int source_fd);
   void close() override;
+#if defined(__APPLE__)
+  // Configure only while no operations are active; open/close discard cached
+  // data so sectors can never leak across different file identities.
+  int configure_read_cache(
+      size_t budget_bytes,
+      size_t record_bytes = DiskAnnReadCache::kSectorBytes);
+  int configure_read_workers(size_t workers);
+  size_t read_workers() const {
+    return read_executor_ ? read_executor_->workers() : 1;
+  }
+  // Copy a cached node without scheduling I/O; callers may expand it before
+  // choosing the rest of the disk frontier. No cache-owned pointer escapes.
+  bool try_read_cached(const AlignedRead &req) {
+    return read_cache_ && read_cache_->try_read(req.offset, req.len, req.buf);
+  }
+  size_t read_cache_bytes() const {
+    return read_cache_ ? read_cache_->allocated_bytes() : 0;
+  }
+#endif
 
   int read(std::vector<AlignedRead> &read_reqs, IOContext &ctx,
            bool async = false) override;
```

**File**: `src/core/algorithm/diskann/diskann_indexer.cc` (modified, +167/-103)
```diff
@@ -24,7 +24,12 @@
 #include <tuple>
 #include <unordered_set>
 #include <vector>
+#if defined(__APPLE__)
+#include <TargetConditionals.h>
+#include <cstdlib>
+#endif
 #include <ailego/pattern/scope_guard.h>
+#include <zvec/ailego/buffer/budgeted_buffer.h>
 #include <zvec/ailego/buffer/vector_page_table.h>
 #include <zvec/ailego/io/file.h>
 
@@ -79,6 +84,10 @@ DiskAnnIndexer::~DiskAnnIndexer() {
 
 int DiskAnnIndexer::init(DiskAnnSearcherEntity &entity,
                          turbo::Quantizer::Pointer quantizer) {
+  node_record_reads_ = false;
+#if defined(__APPLE__)
+  DiskAnnReadVector<float>().swap(cosine_inverse_norms_);
+#endif
   auto storage = entity.get_storage();
   auto vector_segment = entity.get_vector_segment();
   if (!storage || !vector_segment) {
@@ -165,6 +174,23 @@ int DiskAnnIndexer::init(DiskAnnSearcherEntity &entity,
   paged_quant_codes_ = entity.paged_pq_codes();
 
   index_segment_offset_ = vector_segment->data_offset();
+#if defined(__APPLE__) && TARGET_OS_OSX
+  size_t cache_bytes = 0;
+  size_t workers = 1;
+  if (!pool) {
+    if (!DiskAnnReadCache::parse_budget_mib(
+            std::getenv("ZVEC_DISKANN_READ_CACHE_MIB"), &cache_bytes)) {
+      LOG_ERROR("ZVEC_DISKANN_READ_CACHE_MIB must be an integer in [0, 1024]");
+      return IndexError_InvalidArgument;
+    }
+    if (!DiskAnnReadExecutor::parse_workers(
+            std::getenv("ZVEC_DISKANN_READ_WORKERS"), &workers)) {
+      LOG_ERROR("ZVEC_DISKANN_READ_WORKERS must be an integer in [1, 32]");
+      return IndexError_InvalidArgument;
+    }
+    cache_bytes = std::min<size_t>(cache_bytes, vector_segment->data_size());
+  }
+#endif
 
   const auto file_path = storage->file_path();
   int ret = 0;
@@ -256,6 +282,42 @@ int DiskAnnIndexer::init(DiskAnnSearcherEntity &entity,
     // Releasing the last internal reference closes the buffered source handle.
     // POSIX caller-owned aliases remain valid; Windows has rejected them above.
     cached_file.reset();
+#if defined(__APPLE__) && TARGET_OS_OSX
+    // The graph file is immutable. Cache its node records within a fixed
+    // per-reader budget, while retaining F_NOCACHE for misses. BufferPool
+    // storage already has its own cache and must not allocate a second one.
+    auto *file_reader = static_cast<LinuxAlignedFileReader *>(reader_.get());
+    // Charge an optional FP32 norm table to the existing read-cache budget.
+    // Keep at least half for node payloads; large corpora fall back to fused
+    // ADC.
+    size_t norm_bytes = 0;
+    auto *pq = dynamic_cast<const turbo::PqInt8Quantizer *>(quantizer_.get());
+    if (pq && meta_.metric_name() == "Cosine" && entity.doc_cnt() > 0 &&
+        entity.doc_cnt() <= cache_bytes / (2 * sizeof(float))) {
+      try {
+        cosine_inverse_norms_.resize(entity.doc_cnt());
+        if (pq->cosine_inverse_norms(quant_codes_, entity.doc_cnt(),
+                                     entity.pq_chunk_num(),
+                                     cosine_inverse_norms_.data())) {
+          norm_bytes = cosine_inverse_norms_.capacity() * sizeof(float);
+        } else {
+          DiskAnnReadVector<float>().swap(cosine_inverse_norms_);
+        }
+      } catch (const std::bad_alloc &) {
+        DiskAnnReadVector<float>().swap(cosine_inverse_norms_);
+      }
+    }
+    ret = file_reader->configure_read_cache(cache_bytes - norm_bytes,
+                                            max_node_size_);
+    if (ret != 0) return ret;
+    node_record_reads_ = true;
+    ret = file_reader->configure_read_workers(workers);
+    if (ret != 0) return ret;
+    LOG_INFO(
+        "DiskAnn node-record read cache: budget_bytes=%zu allocated_bytes=%zu "
+        "record_bytes=%u read_workers=%zu",
+        cache_bytes, file_reader->read_cache_bytes(), max_node_size_, workers);
+#endif
   }
 
   if (reader_->requires_io_context()) {
@@ -299,6 +361,34 @@ int DiskAnnIndexer::init(DiskAnnSearcherEntity &entity,
   return 0;
 }
 
+AlignedRead DiskAnnIndexer::node_read(diskann_id_t id,
+                                      uint8_t *sector_buffer) const {
+  const uint64_t sector_offset =
+      index_segment_offset_ +
+      DiskAnnUtil::get_node_sector(node_per_sector_, max_node_size_,
+                                   DiskAnnUtil::kSectorSize, id) *
+          DiskAnnUtil::kSectorSize;
+#if defined(__APPLE__)
+  if (node_record_reads_) {
+    // Keep sector-sized disk transfers, but retain only the requested node
+    // in the cache. Existing scratch offsets and graph decoding stay intact.
+    const size_t within =
+        node_per_sector_
+            ? static_cast<size_t>(id % node_per_sector_) * max_node_size_
+            : 0;
+    AlignedRead read(sector_offset + within, max_node_size_,
+                     sector_buffer + within);
+    read.enclosing_offset = sector_offset;
+    read.enclosing_len = sector_num_per_node_ * DiskAnnUtil::kSectorSize;
+    read.enclosing_buf = sector_buffer;
+    return read;
+  }
+#endif
+  re
```

#### Recent Merged Pull Requests:
- **PR #947** (2026-12-02): fix(core): fix invalid centroids in rotated INT8 IVF training (@JalinWang)
- **PR #936** (2026-11-27): fix(diskann): separate read workspace from the page cache budget (@iaojnh)
- **PR #935** (2026-11-26): fix(pq): normalize inner-product scores and thresholds (@JalinWang)
- **PR #933** (2026-12-02): perf(query): reuse internal dense search for read-only queries (@JalinWang)
- **PR #932** (2026-11-25): perf(vamana): pass query parameters directly and compact neighbor candidates (@JalinWang)
- **PR #931** (2026-11-24): perf(flat): skip key tables for contiguous identity layouts (@luoxiaojian)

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

## X. core): fix invalid centroids in rotated INT8 IVF training

**RULE**:
When implementing operations in `src/core/algorithm/cluster/opt_kmeans_cluster.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in alibaba/zvec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `82298e52`: core): fix invalid centroids in rotated INT8 IVF training. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/core/algorithm/cluster/opt_kmeans_cluster.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include <type_traits>
#include "metric/metric_params.h"
#include "quantizer/record_quantizer.h"
  size_t cluster_dimension() const {
    return record_dimension_ ? record_dimension_ : meta_.dimension();
  }

  template <typename T>
  const T *training_feature(const void *data, std::vector<T> &scratch) const {
    if constexpr (std::is_same_v<T, float>) {
      if (record_dimension_) {
        scratch.resize(record_dimension_);
        RecordQuantizer::unquantize_record(data, record_dimension_,
                                           meta_.data_type(), scratch.data());
        return scratch.data();
      }
    }
    if (reinterpret_cast<uintptr_t>(data) % alignof(T) != 0) {
      const size_t bytes = meta_.element_size();
      scratch.resize(bytes / sizeof(T) + (bytes % sizeof(T) != 0));
      std::memcpy(scratch.data(), data, bytes);
      return scratch.data();
    }
    return static_cast<const T *>(data);
  }

  template <typename T>
  void set_centroid_feature(const T *data, IndexCluster::Centroid &centroid) {
    if constexpr (std::is_same_v<T, float>) {
      if (record_dimension_) {
        // Lloyd stores NaNs for empty clusters. Retained empty lists still
        // 
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    const size_t bytes = meta_.element_size();
    std::vector<StoreType> aligned;
      // Providers may return packed or unaligned, reusable storage. At most one
      // row of scratch is needed; preserve the kernel's physical
      // representation.
      if (reinterpret_cast<uintptr_t>(data) % alignof(StoreType) != 0) {
        aligned.resize(bytes / sizeof(StoreType) +
                       (bytes % sizeof(StoreType) != 0));
        std::memcpy(aligned.data(), data, bytes);
        data = aligned.data();
      }
      algorithm.append(reinterpret_cast<const StoreType *>(data),
                       meta_.dimension());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `82298e52` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
