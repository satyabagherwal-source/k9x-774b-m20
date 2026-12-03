# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: alibaba-zvec-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "alibaba-zvec-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T06:24:41.591Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-alibaba-zvec-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alibaba-zvec-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T06:24:41.591Z`  
> **Learning ID**: `LEARN-EVO-alibaba-zvec-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from alibaba-zvec-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/alibaba-zvec-learnings.md`  
> **Source**: github ([https://github.com/alibaba/zvec](https://github.com/alibaba/zvec))  
> **Source Version**: `dafc8db7`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T06:24:32.230Z  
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
> **Harvest Timestamp**: 2026-12-03T06:24:32.225Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `alibaba/zvec`
- **Description**: A lightweight, lightning-fast, in-process vector database
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 16319 stars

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

### Incident Patch 1: `ed158e2b` (2026-12-03)
**Commit Message**: fix: preserve cross-platform index layouts and IVF query parameters (#827)

**File**: `src/ailego/buffer/vector_page_table.cc` (modified, +204/-116)
```diff
@@ -93,6 +93,26 @@ const size_t kVectorPageSize = MemoryHelper::PageSize();
 namespace {
 constexpr size_t kBlockingAioBatchSize = VecBufferPool::kWritebackBatchPages;
 
+size_t CachePageCount(size_t end) {
+  return end == 0 ? 0 : 1 + (end - 1) / kVectorPageSize;
+}
+
+size_t CacheReadBytes(size_t end, size_t offset, size_t capacity) {
+  return offset < end ? std::min(capacity, end - offset) : 0;
+}
+
+bool CompleteCacheRead(char *buffer, size_t capacity, size_t required,
+                       ssize_t received) {
+  if (required == 0 || received < 0 ||
+      static_cast<size_t>(received) < required) {
+    return false;
+  }
+  if (required < capacity) {
+    std::memset(buffer + required, 0, capacity - required);
+  }
+  return true;
+}
+
 // Writable metadata owns anonymous mappings, not malloc storage that can
 // remain resident after free. Refund only backing that was actually unmapped.
 void ReleaseWritableMapping(void *data, size_t bytes,
@@ -1212,8 +1232,8 @@ VecBufferPool::VecBufferPool(const std::string &filename, bool writable,
     throw std::runtime_error("Backing file changed while opening: " + filename);
   }
 #endif
-  file_size_ = st.st_size;
-  initial_file_size_ = file_size_;
+  initial_file_size_.store(st.st_size, std::memory_order_relaxed);
+  file_size_.store(st.st_size, std::memory_order_release);
 #if defined(__linux__) && !defined(__ANDROID__)
   // Select the process-wide backend; thread-local contexts are created lazily.
   io_backend_type_ = direct_io_enabled_ ? IOBackend::Instance().available()
@@ -1268,8 +1288,8 @@ int VecBufferPool::init() {
     }
   }
 
-  const size_t block_num =
-      file_size_ == 0 ? 0 : (file_size_ - 1) / kVectorPageSize + 1;
+  const size_t physical_end = file_size();
+  const size_t block_num = CachePageCount(physical_end);
   if (block_num > VectorPageTable::kMaxEntries) {
     LOG_ERROR(
         "VecBufferPool::init: file[%s] needs %zu entries, exceeding "
@@ -1349,7 +1369,7 @@ int VecBufferPool::init() {
     LOG_ERROR(
         "VecBufferPool::init: page_table_ init failed for file[%s], "
         "file_size=%zu, block_num=%zu, required_metadata=%zu",
-        file_name_.c_str(), file_size_, block_num,
+        file_name_.c_str(), physical_end, block_num,
         metadata_bytes_for_page_count(block_num, writable_));
     return -1;
   }
@@ -1380,7 +1400,7 @@ int VecBufferPool::init() {
   }
 #endif
   LOG_DEBUG("entry num: %zu, file_size: %zu", page_table_.entry_num(),
-            file_size_);
+            physical_end);
 
   initialized_ = true;
   if (writable_) {
@@ -1568,7 +1588,7 @@ char *VecBufferPool::acquire_writeback_block(block_id_t page_id, bool *failed) {
 }
 
 void VecBufferPool::register_metadata_range(size_t offset, size_t length) {
-  assert(length > 0 && offset <= file_size_ && length <= file_size_ - offset);
+  assert(length > 0 && CacheReadBytes(file_size(), offset, length) == length);
   const size_t end = offset + length;
   if (offset % kVectorPageSize == 0 && end % kVectorPageSize == 0) {
     return;
@@ -1629,7 +1649,9 @@ int VecBufferPool::writeback_page(size_t offset, size_t length,
   // Never grow the physical file past its recorded size: an index written
   // with a smaller format page size ends inside the final host page, and a
   // full-page writeback must not push the physical EOF beyond it.
-  const size_t end = std::min(offset + length, file_size_);
+  const size_t physical_end = std::min(offset + length, file_size());
+  const size_t end =
+      std::min(physical_end, committed_end_.load(std::memory_order_acquire));
   const auto write = [&](int fd, size_t begin, size_t limit) {
     if (begin >= limit) return 0;
     const size_t size = limit - begin;
@@ -1664,7 +1686,9 @@ int VecBufferPool::writeback_page(size_t offset, size_t length,
       }
     }
   }
-  return write(fd_, offset, end);
+  // A directory can end inside a host page even though the backing file
+  // was rounded up. Use buffered I/O for the partial write.
+  return write(end < physical_end ? meta_fd_ : fd_, offset, end);
 }
 
 bool VecBufferPool::flush_shared_page(block_id_t page_id) {
@@ -1699,14 +1723,22 @@ bool VecBufferPool::flush_writeback_batch(std::vector<block_id_t> &page_ids,
   std::sort(page_ids.begin(), page_ids.end());
   page_ids.erase(std::unique(page_ids.begin(), page_ids.end()), page_ids.end());
 
-  if (!has_unaligned_metadata_.load(std::memory_order_acquire)) {
+  const size_t writeback_end = committed_end_.load(std::memory_order_acquire);
+  const size_t physical_end = file_size();
+  if (writeback_end >= physical_end &&
+      !has_unaligned_metadata_.load(std::memory_order_acquire)) {
     return flush_whole_pages(page_ids.data(), page_ids.size(), staging);
   }
-  // Keep shared pages out of both contiguous pwrite runs and io_uring batches.
+  // Keep pages shared with metadata or the uncommitted tail out of whole-page
+  // writes, including contiguous runs and io_uring batches.
   bool all_ok = true;
   siz
```

**File**: `src/ailego/io/file.cc` (modified, +96/-30)
```diff
@@ -35,13 +35,32 @@ namespace ailego {
 
 namespace {
 
+size_t FileMappingOffsetAlignment() {
+#if defined(_WIN32)
+  static const size_t granularity = [] {
+    SYSTEM_INFO info{};
+    ::GetSystemInfo(&info);
+    return info.dwAllocationGranularity;
+  }();
+  return granularity;
+#else
+  return MemoryLimitPool::page_buffer_size();
+#endif
+}
+
+size_t MappedPageBytes(size_t bytes, size_t prefix) {
+  const size_t page = MemoryLimitPool::page_buffer_size();
+  if (!bytes ||
+      bytes > (std::numeric_limits<size_t>::max)() - prefix - (page - 1)) {
+    return 0;
+  }
+  return ((prefix + bytes + page - 1) / page) * page;
+}
+
 size_t ReserveMappedPages(size_t bytes, size_t page_offset = 0) {
-  if (bytes == 0) return 0;
+  const size_t rounded = MappedPageBytes(bytes, page_offset);
+  if (!rounded) return 0;
   auto &pool = MemoryLimitPool::get_instance();
-  const size_t page = pool.page_buffer_size();
-  if (bytes > (std::numeric_limits<size_t>::max)() - page_offset - (page - 1))
-    return 0;
-  const size_t rounded = ((page_offset + bytes + page - 1) / page) * page;
   return pool.try_reserve_materialization(rounded) ? rounded : 0;
 }
 
@@ -67,6 +86,21 @@ void FinishMappedPages(size_t bytes, bool materialized) {
 
 }  // namespace
 
+size_t File::MemoryMapFootprint(size_t offset, size_t len) {
+  return MappedPageBytes(len, offset % FileMappingOffsetAlignment());
+}
+
+bool File::TryMemoryUnmapFile(void *addr, size_t len, size_t offset) {
+  const size_t alignment = FileMappingOffsetAlignment();
+  const size_t excess = offset % alignment;
+  if (!addr || !len ||
+      reinterpret_cast<uintptr_t>(addr) % alignment != excess ||
+      len > (std::numeric_limits<size_t>::max)() - excess) {
+    return false;
+  }
+  return TryMemoryUnmap(static_cast<char *>(addr) - excess, len + excess);
+}
+
 #if !defined(_WIN64) && !defined(_WIN32)
 
 File::Identity File::Identify(NativeHandle handle) {
@@ -380,6 +414,18 @@ ssize_t File::offset() const {
 }
 
 void *File::MemoryMap(NativeHandle handle, ssize_t off, size_t len, int opts) {
+  if (off < 0 || len == 0) {
+    errno = EINVAL;
+    return nullptr;
+  }
+  // A file can have been written on a machine with a smaller page size.
+  // Keep the logical offset independent of the OS mapping boundary.
+  const size_t excess = static_cast<size_t>(off) % FileMappingOffsetAlignment();
+  if (len > std::numeric_limits<size_t>::max() - excess ||
+      ((opts & File::MMAP_HUGE_PAGE) && excess != 0)) {
+    errno = EINVAL;
+    return nullptr;
+  }
   int prot =
       ((opts & File::MMAP_READONLY) ? PROT_READ : PROT_READ | PROT_WRITE);
   int flags = (opts & File::MMAP_SHARED) ? MAP_SHARED : MAP_PRIVATE;
@@ -388,7 +434,7 @@ void *File::MemoryMap(NativeHandle handle, ssize_t off, size_t len, int opts) {
   // Populating the mapping is optional. Keep lazy access available when
   // process pressure leaves no room to fault in the whole extent.
   const size_t populate =
-      (opts & File::MMAP_POPULATE) ? ReserveMappedPages(len) : 0;
+      (opts & File::MMAP_POPULATE) ? ReserveMappedPages(len + excess) : 0;
   if (populate) {
     flags |= MAP_POPULATE;
   }
@@ -400,11 +446,12 @@ void *File::MemoryMap(NativeHandle handle, ssize_t off, size_t len, int opts) {
   }
 #endif
 
-  void *addr = mmap(nullptr, len, prot, flags, handle, off);
+  void *base = mmap(nullptr, len + excess, prot, flags, handle, off - excess);
 #if defined(MAP_POPULATE)
-  FinishMappedPages(populate, addr != MAP_FAILED);
+  FinishMappedPages(populate, base != MAP_FAILED);
 #endif
-  ailego_null_if_false(addr != MAP_FAILED);
+  ailego_null_if_false(base != MAP_FAILED);
+  void *addr = static_cast<char *>(base) + excess;
 
   const bool locked = (opts & File::MMAP_LOCKED) && MemoryLock(addr, len);
   if (!locked && (opts & File::MMAP_WARMUP)) {
@@ -450,12 +497,33 @@ void *File::MemoryMap(size_t len, int opts) {
 
 void *File::MemoryRemap(void *oldptr, size_t oldsize, void *newptr,
                         size_t newsize) {
+#if defined(__linux__) || defined(__linux) || defined(__NetBSD__)
+  const size_t page_size = getpagesize();
+  const size_t excess = reinterpret_cast<uintptr_t>(oldptr) % page_size;
+  if (!oldptr || oldsize == 0 || newsize == 0 ||
+      oldsize > std::numeric_limits<size_t>::max() - excess ||
+      newsize > std::numeric_limits<size_t>::max() - excess ||
+      (newptr && reinterpret_cast<uintptr_t>(newptr) % page_size != excess)) {
+    errno = EINVAL;
+    return nullptr;
+  }
+  void *oldbase = static_cast<char *>(oldptr) - excess;
+  void *newbase = newptr ? static_cast<char *>(newptr) - excess : nullptr;
+  void *base;
 #if defined(__linux) || defined(__linux__)
-  return newptr ? mremap(oldptr, oldsize, newsize, MREMAP_FIXED, newptr)
-                : mremap(oldptr, oldsize, newsize, MREMAP_MAYMOVE);
+  if (newbase == oldbase) {
+    base = mremap(oldbase, oldsize + excess, newsize + excess, 0);
+  } else if (newbase) {
+    base = mremap(oldbase, oldsize + excess
```

**File**: `src/core/algorithm/hnsw/hnsw_algorithm.cc` (modified, +286/-93)
```diff
@@ -54,20 +54,39 @@ int HnswAlgorithm<EntityType>::add_node(node_id_t id, level_t level,
                      ctx);
   }
 
-  // add neighbors from down level to top level, to avoid upper level visible
-  // to knn_search but the under layer level not ready
-  for (cur_level = 0; cur_level <= level; ++cur_level) {
-    add_neighbors(id, cur_level, ctx->level_topk(cur_level), ctx);
-    ctx->level_topk(cur_level).clear();
+  // Keep the selected candidates until every reverse link is handled. The
+  // queue node is reserved before the vector/key becomes visible.
+  auto &slot = ctx->insertion_slot();
+  if (slot.empty()) {
+    const int ready = ctx->prepare_insertion(level, true);
+    if (ready != 0) return ready;
+  } else {
+    ctx->level_topk(level);
   }
-
-  if (ailego_unlikely(level > cur_max_level)) {
-    spin_lock_.lock();
-    entity_.update_ep_and_level(id, level);
-    spin_lock_.unlock();
+  auto &insertion = slot.front();
+  insertion.id = id;
+  insertion.level = 0;
+  insertion.max_level = level;
+  insertion.may_promote = level > cur_max_level;
+  insertion.forward_done = false;
+  insertion.reverse_index = 0;
+  ctx->swap_build_candidates(insertion.candidates);
+  AILEGO_DEFER([&] {
+    if (!slot.empty()) {
+      for (auto &heap : insertion.candidates) heap.clear();
+      ctx->swap_build_candidates(insertion.candidates);
+    }
+  });
+  const int ret =
+      ctx->error() ? IndexError_Runtime : finish_insertion(insertion, ctx);
+  if (insertion.replayable &&
+      (ret == IndexError_NoMemory || ret == IndexError_ReadData)) {
+    std::lock_guard<std::mutex> lock(pending_mutex_);
+    pending_insertions_.splice(pending_insertions_.end(), slot);
+    pending_neighbors_.store(true, std::memory_order_release);
+    return 0;
   }
-
-  return 0;
+  return ret;
 }
 
 template <typename EntityType>
@@ -213,27 +232,50 @@ void HnswAlgorithm<EntityType>::select_entry_point(level_t level,
 }
 
 template <typename EntityType>
-void HnswAlgorithm<EntityType>::add_neighbors(node_id_t id, level_t level,
-                                              TopkHeap &topk_heap,
-                                              HnswContext *ctx) {
-  if (ailego_unlikely(topk_heap.size() == 0)) {
-    return;
-  }
-
-  HnswDistCalculator &dc = ctx->dist_calculator();
-
-  {
-    std::lock_guard<std::mutex> node_lock(lock_pool_[id & kLockMask]);
-    update_neighbors(dc, id, level, topk_heap, ctx);
+int HnswAlgorithm<EntityType>::finish_insertion(
+    HnswContext::PendingInsertion &insertion, HnswContext *ctx) {
+  auto &dc = ctx->dist_calculator();
+  const auto id = insertion.id;
+  // Publish each lower level before working on the level above it.
+  for (; insertion.level <= insertion.max_level; ++insertion.level) {
+    const auto level = insertion.level;
+    auto &heap = insertion.candidates[level];
+    if (heap.empty()) continue;
+    if (!insertion.forward_done) {
+      std::lock_guard<std::mutex> node_lock(lock_pool_[id & kLockMask]);
+      try {
+        const int ret = update_neighbors(dc, id, level, heap, ctx);
+        if (ret != 0) return ret;
+      } catch (const std::bad_alloc &) {
+        return IndexError_NoMemory;
+      }
+      insertion.forward_done = true;
+    }
+    while (insertion.reverse_index < heap.size()) {
+      const auto &edge = heap[insertion.reverse_index];
+      ctx->update_heap().clear();
+      int ret;
+      try {
+        ret = reverse_update_neighbors(dc, edge.first, level, id, edge.second,
+                                       ctx->update_heap(), ctx);
+      } catch (const std::bad_alloc &) {
+        // The candidate pair is still owned by this insertion.
+        return IndexError_NoMemory;
+      }
+      if (ret != 0) return ret;
+      ++insertion.reverse_index;
+    }
+    insertion.forward_done = false;
+    insertion.reverse_index = 0;
   }
 
-  // reverse update neighbors
-  for (size_t i = 0; i < topk_heap.size(); ++i) {
-    reverse_update_neighbors(dc, topk_heap[i].first, level, id,
-                             topk_heap[i].second, ctx->update_heap(), ctx);
+  if (insertion.may_promote) {
+    std::lock_guard<ailego::SpinMutex> lock(spin_lock_);
+    if (insertion.max_level > entity_.cur_max_level()) {
+      entity_.update_ep_and_level(id, insertion.max_level);
+    }
   }
-
-  return;
+  return 0;
 }
 
 // ============================================================================
@@ -258,7 +300,8 @@ void fast_search_neighbors(const EntityType &entity, HeapType &pool,
                            Visit visit, HnswDistCalculator &dc,
                            HnswContext *ctx, node_id_t entry_point,
                            dist_t entry_dist, uint32_t prefetch_lines,
-                           uint32_t prefetch_offset) {
+                           uint32_t prefetch_offset, std::mutex *node_locks,
+                           uint32_t lock_mask) {
   const uint32_t max_deg = entity.max_degree(0);  // level 0 only
 
   visit.set_visited(
```

**File**: `src/core/algorithm/hnsw/hnsw_algorithm.h` (modified, +34/-9)
```diff
@@ -14,6 +14,7 @@
 #pragma once
 
 #include <stdint.h>
+#include <atomic>
 #include <chrono>
 #include <type_traits>
 #include <vector>
@@ -33,11 +34,20 @@ class HnswAlgorithmBase {
 
   virtual ~HnswAlgorithmBase() = default;
 
+  bool has_pending_neighbors() const {
+    return pending_neighbors_.load(std::memory_order_acquire);
+  }
+
+  using MakeBuildContext = std::function<IndexContext::Pointer()>;
+  virtual int flush_neighbors(const MakeBuildContext &make_context) = 0;
   virtual int cleanup() = 0;
   virtual int add_node(node_id_t id, level_t level, HnswContext *ctx) = 0;
   virtual int search(HnswContext *ctx) const = 0;
   virtual int init() = 0;
   virtual uint32_t get_random_level() const = 0;
+
+ protected:
+  std::atomic<bool> pending_neighbors_{false};
 };
 
 //! hnsw graph algorithm implement, templated on EntityType
@@ -47,8 +57,9 @@ class HnswAlgorithm : public HnswAlgorithmBase {
   using MemBlockType = typename EntityType::MemoryBlock;
 
   //! Constructor
-  explicit HnswAlgorithm(EntityType &entity)
+  explicit HnswAlgorithm(EntityType &entity, bool read_only = false)
       : entity_(entity),
+        read_only_(read_only),
         mt_(std::chrono::system_clock::now().time_since_epoch().count()),
         lock_pool_(kLockCnt) {}
 
@@ -66,6 +77,8 @@ class HnswAlgorithm : public HnswAlgorithmBase {
   //! return 0 on success, or errCode in failure
   int add_node(node_id_t id, level_t level, HnswContext *ctx) override;
 
+  int flush_neighbors(const MakeBuildContext &make_context) override;
+
   //! do knn search in graph
   //! return 0 on success, or errCode in failure. results saved in ctx
   int search(HnswContext *ctx) const override;
@@ -109,9 +122,8 @@ class HnswAlgorithm : public HnswAlgorithmBase {
   void select_entry_point(level_t level, node_id_t *entry_point, dist_t *dist,
                           HnswContext *ctx) const;
 
-  //! update node id neighbors from topkHeap, and reverse link is also updated
-  void add_neighbors(node_id_t id, level_t level, TopkHeap &topk_heap,
-                     HnswContext *ctx);
+  int finish_insertion(HnswContext::PendingInsertion &insertion,
+                       HnswContext *ctx);
 
   //! Dispatch the prepared level-0 pool and visit-filter view to the concrete
   //! mmap/contiguous or page-pinned BufferStorage search kernel.
@@ -124,16 +136,22 @@ class HnswAlgorithm : public HnswAlgorithmBase {
   void search_neighbors(level_t level, node_id_t *entry_point, dist_t *dist,
                         TopkHeap &topk, HnswContext *ctx) const;
 
+  using NeighborList = HnswContext::NeighborList;
+  using NeighborKey = HnswContext::NeighborKey;
+  int write_neighbors(level_t level, node_id_t id, const NeighborList &list,
+                      HnswContext *ctx);
+  void retain_neighbors(NeighborKey key, HnswContext *ctx);
+
   //! Update the node's neighbors
-  void update_neighbors(HnswDistCalculator &dc, node_id_t id, level_t level,
-                        TopkHeap &topk_heap, HnswContext *ctx);
+  int update_neighbors(HnswDistCalculator &dc, node_id_t id, level_t level,
+                       TopkHeap &topk_heap, HnswContext *ctx);
 
   //! Checking linkId could be id's new neighbor, and add as neighbor if true
   //! @dc         distance calculator
   //! @updateHeap temporary heap in updating neighbors
-  void reverse_update_neighbors(HnswDistCalculator &dc, node_id_t id,
-                                level_t level, node_id_t link_id, dist_t dist,
-                                TopkHeap &update_heap, HnswContext *ctx);
+  int reverse_update_neighbors(HnswDistCalculator &dc, node_id_t id,
+                               level_t level, node_id_t link_id, dist_t dist,
+                               TopkHeap &update_heap, HnswContext *ctx);
 
   //! expand neighbors until group nums are reached
   void expand_neighbors_by_group(HnswContext *ctx) const;
@@ -151,7 +169,14 @@ class HnswAlgorithm : public HnswAlgorithmBase {
                                                                : 1U << 8};
   static constexpr uint32_t kLockMask{kLockCnt - 1U};
 
+  // A failed adjacency write follows publication of the node and key. Keep
+  // the complete desired list so later pruning and writeback see that update.
+  std::mutex pending_mutex_;
+  HnswContext::PendingNeighbors pending_lists_;
+  std::list<HnswContext::PendingInsertion> pending_insertions_;
+
   EntityType &entity_;
+  const bool read_only_;
   mutable std::mt19937 mt_{};
   std::vector<double> level_probas_{};
 
```

**File**: `src/core/algorithm/hnsw/hnsw_build_dumper.cc` (modified, +20/-13)
```diff
@@ -35,6 +35,7 @@ int HnswBuildDumper::cleanup() {
 }
 
 int HnswBuildDumper::create(const std::string &path) {
+  if (file_lock_) return IndexError_Duplicate;
   // HnswT<type>S<sequence> uses at most 27 bytes plus its terminator, even
   // with a uint64_t sequence. IndexVersion and IndexMeta are shorter.
   constexpr size_t entry_size = sizeof(IndexFormat::SegmentMeta) + 32;
@@ -46,10 +47,15 @@ int HnswBuildDumper::create(const std::string &path) {
   if (segment_count_ == 0) return IndexError_InvalidArgument;
   if (segment_count_ > max_capacity / entry_size) return IndexError_Overflow;
   metadata_remaining_ = segment_count_ * entry_size;
-  opened_ = true;
-  int ret = mapping_.create(path, metadata_remaining_);
+  int ret = mapping_.create_exclusive(path, metadata_remaining_);
   if (ret != 0) return ret;
-  if (!file_.open(path.c_str(), false, false)) return IndexError_OpenFile;
+  file_lock_.emplace(mapping_.file_.native_handle());
+  ret = file_lock_->try_lock();
+  if (ret != 0) {
+    file_lock_.reset();
+    mapping_.close();
+    return ret;
+  }
   const char *version = IndexVersion::Details();
   const size_t bytes = std::strlen(version);
   if (write(version, bytes) != bytes) return IndexError_WriteData;
@@ -58,30 +64,31 @@ int HnswBuildDumper::create(const std::string &path) {
 }
 
 int HnswBuildDumper::close() {
-  int ret = 0;
-  if (opened_) {
-    mapping_.refresh(0);
-    ret = mapping_.flush();
-    mapping_.close();
-    file_.close();
-    opened_ = false;
-  }
+  if (!file_lock_) return 0;
+  mapping_.refresh(0);
+  const int ret = mapping_.flush_locked();
+  file_lock_.reset();
+  mapping_.close();
+  pending_ = 0;
   return ret;
 }
 
 size_t HnswBuildDumper::write(const void *data, size_t bytes) {
+  if (!file_lock_) return 0;
   const size_t result =
-      file_.write(mapping_.index_size() + pending_, data, bytes);
+      mapping_.file_.write(mapping_.index_size() + pending_, data, bytes);
   pending_ += result;
   return result;
 }
 
 int HnswBuildDumper::append(const std::string &id, size_t data_size,
                             size_t padding_size, uint32_t crc) {
+  if (!file_lock_) return IndexError_Uninitialized;
   if (pending_ != data_size + padding_size) return IndexError_InvalidFormat;
   const size_t metadata_size = sizeof(IndexFormat::SegmentMeta) + id.size() + 1;
   if (metadata_size > metadata_remaining_) return IndexError_IndexFull;
-  int ret = mapping_.append(id, pending_);
+  // The file lock covers the streamed payload and its directory publication.
+  int ret = mapping_.append_impl(id, pending_, /*holds_file_lock=*/true);
   if (ret != 0) return ret;
   metadata_remaining_ -= metadata_size;
   auto segment = mapping_.map(id, false, false);
```

**File**: `src/core/algorithm/hnsw/hnsw_build_dumper.h` (modified, +3/-3)
```diff
@@ -13,9 +13,10 @@
 // limitations under the License.
 #pragma once
 
-#include <zvec/ailego/io/file.h>
+#include <optional>
 #include <zvec/core/framework/index_dumper.h>
 #include <zvec/core/framework/index_mapping.h>
+#include "core/framework/index_file_write_lock.h"
 
 namespace zvec::core {
 
@@ -39,11 +40,10 @@ class HnswBuildDumper final : public IndexDumper {
 
  private:
   IndexMapping mapping_;
-  ailego::File file_;
+  std::optional<IndexFileWriteLock> file_lock_;
   const size_t segment_count_;
   size_t metadata_remaining_{0};
   size_t pending_{0};
-  bool opened_{false};
 };
 
 }  // namespace zvec::core
```

**File**: `src/core/algorithm/hnsw/hnsw_chunk.cc` (modified, +31/-10)
```diff
@@ -20,6 +20,7 @@
 #include <zvec/core/framework/index_error.h>
 #include <zvec/core/framework/index_helper.h>
 #include <zvec/core/framework/index_streamer.h>
+#include "../streamer_layout.h"
 
 namespace zvec {
 namespace core {
@@ -56,6 +57,7 @@ int ChunkBroker::dump_meta(const IndexDumper::Pointer &dumper,
 
 int ChunkBroker::init_storage(uint32_t chunk_size) {
   chunk_meta_.clear();
+  StoreStreamerLayout(page_mask_ + 1, chunk_meta_.reserved);
   chunk_meta_.chunk_size = chunk_size;
   chunk_meta_.create_time = ailego::Realtime::Seconds();
   stats_.set_create_time(chunk_meta_.create_time);
@@ -101,6 +103,11 @@ int ChunkBroker::load_storage(uint32_t &chunk_size) {
     return IndexError_InvalidFormat;
   }
   std::memcpy(static_cast<void *>(&chunk_meta_), data_block.data(), size);
+  if (!LoadStreamerLayout(chunk_meta_.reserved, chunk_meta_segment_->capacity(),
+                          &page_mask_)) {
+    LOG_ERROR("Invalid or unsupported streamer layout");
+    return IndexError_InvalidFormat;
+  }
   if (chunk_meta_.chunk_size != chunk_size) {
     LOG_WARN(
         "chunk_size mismatch: config=%u, index=%zu. "
@@ -149,29 +156,42 @@ int ChunkBroker::open(IndexStorage::Pointer stg, uint32_t &chunk_size,
 
   const std::string segment_id =
       make_segment_id(CHUNK_TYPE_META, kDefaultChunkSeqId);
-  chunk_meta_segment_ = stg_->get(segment_id);
-  if (!chunk_meta_segment_) {
-    LOG_DEBUG("Create new index");
-    return init_storage(chunk_size);
+  int ret;
+  if (!stg_->has(segment_id)) {
+    ret = init_storage(chunk_size);
+  } else {
+    chunk_meta_segment_ = stg_->get(segment_id);
+    ret = chunk_meta_segment_ ? load_storage(chunk_size) : IndexError_ReadData;
   }
-
-  return load_storage(chunk_size);
+  if (ret != 0) {
+    // An existing but unreadable segment is not an empty index. In particular,
+    // do not create it again, or flush incomplete state during error cleanup.
+    chunk_meta_segment_.reset();
+    stg_.reset();
+    chunk_meta_.clear();
+  }
+  return ret;
 }
 
 int ChunkBroker::close() {
   // A loaded, unmodified index must not acquire a new timestamp on close.
   // Storage can still be dirty for a newly created index with no vectors.
-  int ret = stg_ && (dirty_ || stg_->is_dirty()) ? flush(0UL) : 0;
-
+  const int ret = stg_ && chunk_meta_segment_ && (dirty_ || stg_->is_dirty())
+                      ? flush(0UL)
+                      : 0;
+  if (ret != 0) return ret;
+  chunk_meta_segment_.reset();
   stg_.reset();
   check_crc_ = false;
   dirty_ = false;
 
-  return ret;
+  return 0;
 }
 
 int ChunkBroker::flush(uint64_t checkpoint) {
-  ailego_assert_with(chunk_meta_segment_, "invalid meta segment");
+  if (!stg_ || !chunk_meta_segment_) {
+    return IndexError_Uninitialized;
+  }
 
   chunk_meta_.update_time = ailego::Realtime::Seconds();
   stats_.set_update_time(chunk_meta_.update_time);
@@ -180,6 +200,7 @@ int ChunkBroker::flush(uint64_t checkpoint) {
       chunk_meta_segment_->write(0UL, &chunk_meta_, sizeof(HnswChunkMeta));
   if (ailego_unlikely(size != sizeof(HnswChunkMeta))) {
     LOG_ERROR("Storage write data failed, wsize=%zu", size);
+    return IndexError_WriteData;
   }
 
   stg_->refresh(checkpoint);
```

**File**: `src/core/algorithm/hnsw/hnsw_chunk.h` (modified, +10/-1)
```diff
@@ -56,6 +56,15 @@ class ChunkBroker {
 
   int flush(uint64_t checkpoint);
 
+  // Use the writer's alignment for logical chunk addressing and growth.
+  size_t align_size(size_t size) const {
+    return (size + page_mask_) & ~page_mask_;
+  }
+
+  size_t layout_page_size() const {
+    return page_mask_ + 1;
+  }
+
   int dump_meta(const IndexDumper::Pointer &dumper, size_t node_chunks,
                 size_t node_chunk_size, size_t max_index_size) const;
 
@@ -103,7 +112,7 @@ class ChunkBroker {
   //!
   //! Typical call sequence:
   //!   1. open(stg, chunk_size, check_crc)
-  //!   2. init_chunk_params(max_index_size, huge_page)
+  //!   2. init_chunk_params(max_index_size)
   //!   3. set_max_chunks_size(max_index_size_)           // <- must be here
   //!   4. alloc_chunk(...)
   void set_max_chunks_size(size_t max_chunks_size) {
```

#### Recent Merged Pull Requests:
- **PR #956** (closed): ci(release): use Trusted Publishing for PyPI and TestPyPI wheels (@Cuiyus)
- **PR #955** (closed): perf(index): share sealed IS NULL bitmaps (@iaojnh)
- **PR #953** (closed): perf(index): merge inverted postings from serialized bytes (@iaojnh)
- **PR #951** (2026-12-03): perf(turbo): share optimized AVX-512 FHT rotation with RaBitQ (@luoxiaojian)
- **PR #947** (2026-12-02): fix(core): fix invalid centroids in rotated INT8 IVF training (@JalinWang)
- **PR #945** (2026-12-03): perf(db): compact small RocksDB files and resolve merges on seal (@zhourrr)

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

## X. preserve cross-platform index layouts and IVF query parameters

**RULE**:
When implementing operations in `src/ailego/buffer/vector_page_table.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in alibaba/zvec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ed158e2b`: preserve cross-platform index layouts and IVF query parameters. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/ailego/buffer/vector_page_table.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
size_t CachePageCount(size_t end) {
  return end == 0 ? 0 : 1 + (end - 1) / kVectorPageSize;
}

size_t CacheReadBytes(size_t end, size_t offset, size_t capacity) {
  return offset < end ? std::min(capacity, end - offset) : 0;
}

bool CompleteCacheRead(char *buffer, size_t capacity, size_t required,
                       ssize_t received) {
  if (required == 0 || received < 0 ||
      static_cast<size_t>(received) < required) {
    return false;
  }
  if (required < capacity) {
    std::memset(buffer + required, 0, capacity - required);
  }
  return true;
}

  initial_file_size_.store(st.st_size, std::memory_order_relaxed);
  file_size_.store(st.st_size, std::memory_order_release);
  const size_t physical_end = file_size();
  const size_t block_num = CachePageCount(physical_end);
        file_name_.c_str(), physical_end, block_num,
            physical_end);
  assert(length > 0 && CacheReadBytes(file_size(), offset, length) == length);
  const size_t physical_end = std::min(offset + length, file_size());
  const size_t end =
      std::min(physical_end, committed_end_.load(std::memory_order_acquire));
  // A directory can end inside a host page even though the backing file
  // was
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
  file_size_ = st.st_size;
  initial_file_size_ = file_size_;
  const size_t block_num =
      file_size_ == 0 ? 0 : (file_size_ - 1) / kVectorPageSize + 1;
        file_name_.c_str(), file_size_, block_num,
            file_size_);
  assert(length > 0 && offset <= file_size_ && length <= file_size_ - offset);
  const size_t end = std::min(offset + length, file_size_);
  return write(fd_, offset, end);
  if (!has_unaligned_metadata_.load(std::memory_order_acquire)) {
  // Keep shared pages out of both contiguous pwrite runs and io_uring batches.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ed158e2b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
