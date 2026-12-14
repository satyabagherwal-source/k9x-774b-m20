# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: alibaba-zvec-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "alibaba-zvec-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T15:04:17.622Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-alibaba-zvec-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alibaba-zvec-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T15:04:17.622Z`  
> **Learning ID**: `LEARN-EVO-alibaba-zvec-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from alibaba-zvec-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/alibaba-zvec-learnings.md`  
> **Source**: github ([https://github.com/alibaba/zvec](https://github.com/alibaba/zvec))  
> **Source Version**: `8507d62e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T15:04:09.127Z  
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
> **Harvest Timestamp**: 2026-12-14T15:04:09.121Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `alibaba/zvec`
- **Description**: A lightweight, lightning-fast, in-process vector database
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 16350 stars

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

### Incident Patch 1: `0b9b76a2` (2026-12-14)
**Commit Message**: fix: prevent write loss during block rotation and harden WAL recovery (#768)

**File**: `src/db/index/common/doc.cc` (modified, +242/-433)
```diff
@@ -12,10 +12,12 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
+#include <algorithm>
 #include <cmath>
 #include <cstdint>
 #include <cstdlib>
 #include <cstring>
+#include <limits>
 #include <stdexcept>
 #include <zvec/ailego/internal/platform.h>
 #include <zvec/db/doc.h>
@@ -122,28 +124,11 @@ namespace {
 
 template <typename T>
 T byte_swap(T value) {
-  if constexpr (std::is_same_v<T, float16_t>) {
-    uint16_t val;
-    std::memcpy(&val, static_cast<const void *>(&value), sizeof(val));
-    val = ailego_bswap16(val);
-    float16_t result;
-    std::memcpy(static_cast<void *>(&result), &val, sizeof(result));
-    return result;
-  } else if constexpr (sizeof(T) == 1) {
-    return value;
-  } else if constexpr (sizeof(T) == 2) {
-    return (value << 8) | ((value >> 8) & 0xFF);
-  } else if constexpr (sizeof(T) == 4) {
-    return static_cast<T>(ailego_bswap32(static_cast<uint32_t>(value)));
-  } else if constexpr (sizeof(T) == 8) {
-    return static_cast<T>(ailego_bswap64(static_cast<uint64_t>(value)));
-  } else {
-    T result = 0;
-    for (size_t i = 0; i < sizeof(T); ++i) {
-      result |= ((value >> (i * 8)) & 0xFF) << ((sizeof(T) - 1 - i) * 8);
-    }
-    return result;
-  }
+  T result;
+  const auto *source = reinterpret_cast<const uint8_t *>(&value);
+  auto *destination = reinterpret_cast<uint8_t *>(&result);
+  std::reverse_copy(source, source + sizeof(T), destination);
+  return result;
 }
 
 template <typename T>
@@ -156,18 +141,194 @@ void write_value_to_buffer(std::vector<uint8_t> &buffer, const T &value) {
   buffer.insert(buffer.end(), bytes, bytes + sizeof(T));
 }
 
-template <typename T>
-T read_value_from_buffer(const uint8_t *&data) {
-  T value;
-  std::memcpy(&value, data, sizeof(T));
-  data += sizeof(T);
+uint32_t checked_length(size_t size) {
+  if (size > std::numeric_limits<uint32_t>::max()) {
+    throw std::length_error("Document length exceeds uint32_t");
+  }
+  return static_cast<uint32_t>(size);
+}
 
+template <typename T>
+void write_numeric_vector(std::vector<uint8_t> &buffer,
+                          const std::vector<T> &values) {
+  write_value_to_buffer(buffer, checked_length(values.size()));
+  if (values.empty()) return;
   if (IS_BIG_ENDIAN) {
-    value = byte_swap<T>(value);
+    for (const auto &value : values) {
+      write_value_to_buffer(buffer, value);
+    }
+  } else {
+    const auto *bytes = reinterpret_cast<const uint8_t *>(values.data());
+    buffer.insert(buffer.end(), bytes, bytes + values.size() * sizeof(T));
   }
-  return value;
 }
 
+class DocBufferReader {
+ public:
+  DocBufferReader(const uint8_t *data, size_t size)
+      : data_(data), remaining_(size) {}
+
+  size_t remaining() const {
+    return remaining_;
+  }
+
+  template <typename T>
+  bool read_native(T &value) {
+    return read_bytes(&value, sizeof(T));
+  }
+
+  bool read_string_bytes(std::string &value, size_t size) {
+    if (size > remaining_) return false;
+    value.assign(reinterpret_cast<const char *>(data_), size);
+    data_ += size;
+    remaining_ -= size;
+    return true;
+  }
+
+  bool read_value(Doc::Value &value) {
+    uint8_t type;
+    if (!read_native(type)) return false;
+    switch (type) {
+      case TYPE_EMPTY:
+        value.emplace<std::monostate>();
+        return true;
+      case TYPE_BOOL:
+        return read(value.emplace<bool>());
+      case TYPE_INT32:
+        return read(value.emplace<int32_t>());
+      case TYPE_UINT32:
+        return read(value.emplace<uint32_t>());
+      case TYPE_INT64:
+        return read(value.emplace<int64_t>());
+      case TYPE_UINT64:
+        return read(value.emplace<uint64_t>());
+      case TYPE_FLOAT:
+        return read(value.emplace<float>());
+      case TYPE_DOUBLE:
+        return read(value.emplace<double>());
+      case TYPE_STRING:
+        return read(value.emplace<std::string>());
+      case TYPE_VECTOR_BOOL:
+        return read(value.emplace<std::vector<bool>>());
+      case TYPE_VECTOR_INT8:
+        return read(value.emplace<std::vector<int8_t>>());
+      case TYPE_VECTOR_INT16:
+        return read(value.emplace<std::vector<int16_t>>());
+      case TYPE_VECTOR_INT32:
+        return read(value.emplace<std::vector<int32_t>>());
+      case TYPE_VECTOR_INT64:
+        return read(value.emplace<std::vector<int64_t>>());
+      case TYPE_VECTOR_UINT32:
+        return read(value.emplace<std::vector<uint32_t>>());
+      case TYPE_VECTOR_UINT64:
+        return read(value.emplace<std::vector<uint64_t>>());
+      case TYPE_VECTOR_FLOAT16:
+        return read(value.emplace<std::vector<float16_t>>());
+      case TYPE_VECTOR_FLOAT:
+        return read(value.emplace<std::vector<float>>());
+      case TYPE_VECTOR_DOUBLE:
+        return read(value.emplace<std::vector<double>>());
+      case TYPE_VECTOR_STRING:
+        return read(value.emplace<std::vector<std::string>>());
+      case TYPE_VECTOR_PAIR_INT_FLO
```

**File**: `src/db/index/segment/segment.cc` (modified, +167/-173)
```diff
@@ -17,11 +17,15 @@
 #include <atomic>
 #include <cstddef>
 #include <cstdint>
+#include <exception>
 #include <limits>
 #include <map>
 #include <memory>
 #include <mutex>
+#include <new>
+#include <stdexcept>
 #include <string>
+#include <string_view>
 #include <unordered_map>
 #include <unordered_set>
 #include <ailego/parallel/multi_thread_list.h>
@@ -32,6 +36,7 @@
 #include <zvec/ailego/logger/logger.h>
 #include <zvec/ailego/parallel/thread_pool.h>
 #include <zvec/ailego/parallel/thread_queue.h>
+#include <zvec/ailego/utility/string_helper.h>
 #include <zvec/ailego/utility/time_helper.h>
 #include <zvec/db/config.h>
 #include <zvec/db/doc.h>
@@ -333,12 +338,12 @@ class SegmentImpl : public Segment,
   Status insert_vector_indexer(Doc &doc);
   Status internal_insert(Doc &doc, uint64_t previous_id = INVALID_DOC_ID);
   Status internal_update(Doc &doc);
-  Status internal_upsert(Doc &doc);
   Status internal_delete(const Doc &doc);
 
   Status recover();
-  Status open_wal_file();
+  Result<Doc::Ptr> read_wal_document(WalFile &wal, uint64_t *next_doc_id) const;
   Status append_wal(const Doc &doc);
+  Status remove_retired_wal();
   Status update_version(uint32_t delete_snapshot_path_suffix);
 
   Result<uint64_t> get_global_doc_id(uint32_t segment_doc_id) const;
@@ -477,6 +482,8 @@ class SegmentImpl : public Segment,
 
   // WAL
   WalFilePtr wal_file_{nullptr};
+  // Once the checkpoint is published, only removal may be retried.
+  WalFilePtr retired_wal_{nullptr};
 
   bool sealed_{false};
 
@@ -1034,13 +1041,6 @@ Status SegmentImpl::internal_update(Doc &doc) {
   return internal_insert(doc, doc.doc_id());
 }
 
-Status SegmentImpl::internal_upsert(Doc &doc) {
-  uint64_t previous_id;
-  auto s = id_map_->get(doc.pk_ref(), &previous_id);
-  CHECK_RETURN_STATUS(s);
-  return internal_insert(doc, previous_id);
-}
-
 Status SegmentImpl::internal_delete(const Doc &doc) {
   delete_store_->mark_deleted(doc.doc_id());
   id_map_->remove(doc.pk_ref());
@@ -2420,6 +2420,7 @@ Status SegmentImpl::flush() {
 Status SegmentImpl::flush_unsafe() {
   CHECK_SEGMENT_READONLY_RETURN_STATUS;
 
+  if (retired_wal_) return remove_retired_wal();
   if (wal_file_ == nullptr || !wal_file_->has_record()) {
     return Status::OK();
   }
@@ -2507,24 +2508,23 @@ Status SegmentImpl::flush_unsafe() {
   s = update_version(delete_snapshot_path_suffix);
   CHECK_RETURN_STATUS(s);
 
-  // clear WAL file
-  if (wal_file_) {
-    auto ret = wal_file_->remove();
-    if (ret != 0) {
-      LOG_ERROR("WAL cleanup failed: unable to remove file, segment[%d]", id());
-      return Status::InternalError("Failed to remove WAL file: segment[", id(),
-                                   "]");
-    }
-    wal_file_.reset();
-    LOG_INFO("WAL cleanup completed: segment[%d]", id());
-  }
+  retired_wal_ = std::move(wal_file_);
+  s = remove_retired_wal();
 
   if (delete_snapshot_path_suffix_current != UINT32_MAX) {
     std::string delete_store_path = FileHelper::MakeFilePath(
         path_, FileID::DELETE_FILE, delete_snapshot_path_suffix_current);
     FileHelper::RemoveFile(delete_store_path);
   }
 
+  return s;
+}
+
+Status SegmentImpl::remove_retired_wal() {
+  if (retired_wal_->remove() != 0) {
+    return Status::InternalError("Failed to remove WAL for segment ", id());
+  }
+  retired_wal_.reset();
   return Status::OK();
 }
 
@@ -4917,111 +4917,98 @@ Status SegmentImpl::init_memory_components() {
 }
 
 Status SegmentImpl::recover() {
-  // recover mem block meta
-  auto &mem_block = segment_meta_->writing_forward_block().value();
-  doc_id_allocator_.store(mem_block.min_doc_id());
-
-  std::string wal_file_path =
-      FileHelper::MakeWalPath(path_, segment_meta_->id(), mem_block.id_);
-  if (!FileHelper::FileExists(wal_file_path)) {
-    LOG_INFO("WAL recovery skipped: no WAL file exists [%s]",
-             wal_file_path.c_str());
-    return Status::OK();
-  }
-
-  WalFilePtr recover_wal_file;
-  WalOptions wal_option;
-  wal_option.create_new = false;
-  wal_option.read_only = options_.read_only_;
-  if (WalFile::CreateAndOpen(wal_file_path, wal_option, &recover_wal_file) !=
-      0) {
-    LOG_ERROR("WAL recovery failed: unable to open WAL file [%s]",
-              wal_file_path.c_str());
-    return Status::InternalError("Failed to open WAL file for recovery: ",
-                                 wal_file_path);
-  }
-  std::array<uint64_t, static_cast<size_t>(Operator::DELETE) + 1>
-      recovered_doc_count{};
-  uint64_t total_recovered_doc_count{0};
-
-  int ret = recover_wal_file->prepare_for_read();
-  if (ret != 0) {
-    LOG_ERROR(
-        "WAL recovery failed: unable to prepare file for reading, path[%s], "
-        "segment[%d], ret[%d]",
-        wal_file_path.c_str(), id(), ret);
-    return Status::InternalError(
-        "Failed to prepare WAL file for reading: path[", wal_file_path,
-        "], segment[", id(), "], ret[", ret, "]");
+  const auto &block = segment_meta_->writing_forward_block().value();
+  con
```

**File**: `src/db/index/storage/wal/local_wal_file.cc` (modified, +205/-183)
```diff
@@ -13,243 +13,265 @@
 // limitations under the License.
 
 #include "local_wal_file.h"
-#ifndef _MSC_VER
-#include <unistd.h>
+#include <exception>
+#include <limits>
+#include <new>
+#ifndef _WIN32
+#include <sys/uio.h>
+#include <cerrno>
 #endif
 #include <zvec/ailego/hash/crc32c.h>
-#include <zvec/ailego/logger/logger.h>
-#include "db/common/error_code.h"
 #include "db/common/file_helper.h"
 #include "db/common/typedef.h"
 
-#define MAX_RECORD_SIZE 4194304  // 4Mb
-
 namespace zvec {
 
-int LocalWalFile::append(std::string &&data) {
-  CHECK_STATUS(read_only_, false);
-  WalRecord record;
-  record.length_ = data.size();
-  record.crc_ = ailego::Crc32c::Hash(
-      reinterpret_cast<const void *>(data.data()), record.length_, 0);
-  record.content_ = std::forward<std::string>(data);
-
-  if (write_record(record) < 0) {
-    WLOG_ERROR("Wal write record error. record.length_[%zu]",
-               (size_t)record.length_);
-    return -1;
+
+namespace {
+
+struct WalHeader {
+  uint64_t version{0};
+  uint64_t reserved[7]{};
+};
+static_assert(sizeof(WalHeader) == 64);
+
+struct RecordHeader {
+  uint32_t length;
+  uint32_t crc;
+};
+static_assert(sizeof(RecordHeader) == 8);
+
+bool WriteRecord(ailego::File &file, RecordHeader header,
+                 std::string_view payload) {
+  size_t written = 0;
+#ifndef _WIN32
+  // Some platforms reject writev requests larger than INT_MAX bytes.
+  if (payload.size() <= std::numeric_limits<int>::max() - sizeof(header)) {
+    iovec parts[] = {{&header, sizeof(header)},
+                     {const_cast<char *>(payload.data()), payload.size()}};
+    ssize_t n;
+    do {
+      n = ::writev(file.native_handle(), parts, 2);
+    } while (n < 0 && errno == EINTR);
+    if (n <= 0) return false;
+    written = static_cast<size_t>(n);
+    if (written == sizeof(header) + payload.size()) return true;
   }
-  // if max_docs_wal_flush_ is 0, no need flush
-  if (max_docs_wal_flush_ != 0 && docs_count_ >= max_docs_wal_flush_) {
-    if (!file_.flush()) {
-      WLOG_ERROR("Wal flush error. docs_count_[%zu] max_docs_wal_flush_[%zu]",
-                 (size_t)docs_count_, (size_t)max_docs_wal_flush_);
-    }
-    docs_count_ = 0;
+#endif
+  // A short writev can stop inside either the header or the payload.
+  // File::write retries short writes and splits large transfers into chunks.
+  if (written < sizeof(header)) {
+    const auto *bytes = reinterpret_cast<const char *>(&header);
+    const size_t remaining = sizeof(header) - written;
+    if (file.write(bytes + written, remaining) != remaining) return false;
+  } else {
+    payload.remove_prefix(written - sizeof(header));
   }
-  return 0;
+  return file.write(payload.data(), payload.size()) == payload.size();
 }
 
-std::string LocalWalFile::next() {
-  WalRecord record;
-  if (read_record(record) > 0) {
-    uint32_t tmp_crc = ailego::Crc32c::Hash(
-        reinterpret_cast<const void *>(record.content_.data()), record.length_,
-        0);
-    if (tmp_crc == record.crc_) {
-      return std::move(record.content_);
-    } else {
-      WLOG_ERROR(
-          "Wal next error. record.length_[%zu] crc_[%zu] != tmp_crc[%zu]",
-          (size_t)record.length_, (size_t)record.crc_, (size_t)tmp_crc);
-    }
-  }
-  // end of file or read error
-  return std::string();
-}
+}  // namespace
 
-int LocalWalFile::open(const WalOptions &wal_option) {
-  CHECK_STATUS(opened_, false);
-  if (wal_option.read_only && wal_option.create_new) {
-    WLOG_ERROR("Cannot create a read-only WAL file");
-    return -1;
-  }
-  if (wal_option.create_new) {
-    if (FileHelper::FileExists(wal_path_)) {
-      WLOG_ERROR("Wal open error. file already exist create_new[%d]",
-                 wal_option.create_new);
-      return -1;
-    }
+int LocalWalFile::open(const WalOptions &options) {
+  std::lock_guard<std::mutex> lock(file_mutex_);
+  if (file_.is_valid() || (options.create_new && options.read_only)) return -1;
 
-    if (!file_.create(wal_path_, false)) {
-      WLOG_ERROR("Wal create error. create_new[%d]", wal_option.create_new);
+  if (options.create_new) {
+    if (!file_.create_exclusive(wal_path_.c_str())) {
+      WLOG_ERROR("Cannot create WAL");
       return -1;
     }
-
-    // write wal header
-    int write_size = file_.write((const void *)&header_, sizeof(header_));
-    if (write_size != sizeof(header_)) {
-      WLOG_ERROR("Wal write header error. create_new[%d]",
-                 wal_option.create_new);
+    const WalHeader header{};
+    if (file_.write(&header, sizeof(header)) != sizeof(header)) {
+      WLOG_ERROR("Cannot write WAL header");
+      const auto identity = file_.identity();
+      file_.close();
+      ailego::File::DeleteIfSame(wal_path_, identity);
       return -1;
     }
-
+    file_size_ = sizeof(header);
+    state_ = State::APPENDING;
   } else {
-    if (!FileHelper::FileExists(wal_path_)) {
-      WLOG_ERROR("Wal open error. file is not exist create_new[%d]",
-                 wal_option.c
```

**File**: `src/db/index/storage/wal/local_wal_file.h` (modified, +35/-65)
```diff
@@ -13,88 +13,58 @@
 // limitations under the License.
 #pragma once
 
-#include <atomic>
-#include <condition_variable>
-#include <deque>
-#include <fstream>
 #include <mutex>
-#include <thread>
-#include <unordered_map>
 #include <zvec/ailego/io/file.h>
 #include "wal_file.h"
 
 namespace zvec {
 
-/*
- * Wal Header info
- */
-struct WalHeader {
-  uint64_t wal_version{0U};
-  uint64_t reserved_[7];
-};
-
-static_assert(sizeof(WalHeader) % 64 == 0,
-              "Wal Header must be aligned with 64 bytes");
-
-class WalRecord {
- public:
-  uint32_t length_;
-  uint32_t crc_;
-  std::string content_;
-};
-
-class LocalWalFile : public WalFile {
+class LocalWalFile final : public WalFile {
  public:
-  LocalWalFile(const LocalWalFile &) = delete;
-  LocalWalFile &operator=(const LocalWalFile &) = delete;
+  explicit LocalWalFile(const std::string &wal_path) : wal_path_(wal_path) {}
 
-  //! Constructor
-  LocalWalFile(const std::string &wal_path) : wal_path_(wal_path) {}
-
-  //! Destructor
-  ~LocalWalFile() override {
-    if (opened_) {
-      close();
-    }
-  }
-
- public:
-  int append(std::string &&data) override;
+  int append(std::string_view data) override;
   int prepare_for_read() override;
-  std::string next() override;
+  Result<std::optional<std::string>> next() override;
 
- public:
   int open(const WalOptions &wal_option) override;
-
   int close() override;
-
   int flush() override;
-
   int remove() override;
-
-  bool has_record() override {
-    return file_.size() > sizeof(header_);
-  }
-
- private:
-  int write_record(WalRecord &record);
-  int read_record(WalRecord &record);
-
- private:
-  ailego::File file_;
-  const static int32_t LENGTH_SIZE{4};
-  const static int32_t CRC_SIZE{4};
+  bool has_record() override;
 
  private:
-  std::string wal_path_{};
+  // 1. UNCHECKED - An existing WAL is open but has not been validated.
+  // 2. READING - The header is valid and next() reads from read_offset_.
+  // 3. APPENDING - The cursor is at a valid record boundary at EOF.
+  // 4. FAILED - Reopen the WAL before reading, appending or flushing again.
+  enum class State { UNCHECKED, READING, APPENDING, FAILED };
+
+  // The caller holds file_mutex_ for these operations.
+  int start_read();
+  Result<std::optional<std::string>> read_record();
+  int start_append();
+  int sync_file();
+
+  const std::string wal_path_;
   std::mutex file_mutex_;
-  uint32_t max_docs_wal_flush_{0};
-  std::atomic<uint64_t> docs_count_{0UL};
-  WalHeader header_;
-
-  bool opened_{false};
+  ailego::File file_;
+  State state_{State::UNCHECKED};
   bool read_only_{false};
+  uint32_t max_docs_wal_flush_{0};
+  uint32_t docs_count_{0};
+
+  // Cached WAL size in bytes, including the file header and any incomplete
+  // final record. Only this handle writes the file. In APPENDING, the file
+  // cursor is at this offset, ready for the next write.
+  size_t file_size_{0};
+
+  // Byte offset of the next record to read. Each scan starts just after the
+  // file header. We advance only after reading a complete record and verifying
+  // its payload CRC.
+  // If the final record is incomplete, this offset stays at its start so
+  // start_append() can truncate the file here before writing again.
+  size_t read_offset_{0};
 };
 
-
-};  // namespace zvec
+}  // namespace zvec
```

**File**: `src/db/index/storage/wal/wal_file.cc` (modified, +5/-4)
```diff
@@ -24,10 +24,11 @@ WalFilePtr WalFile::Create(const std::string &wal_path) {
 int WalFile::CreateAndOpen(const std::string &wal_path,
                            const WalOptions &wal_options,
                            WalFilePtr *wal_file) {
-  *wal_file = std::make_shared<LocalWalFile>(wal_path);
-
-  return (*wal_file)->open(wal_options);
+  auto file = Create(wal_path);
+  const int ret = file->open(wal_options);
+  if (ret == 0) *wal_file = std::move(file);
+  return ret;
 }
 
 
-};  // namespace zvec
\ No newline at end of file
+};  // namespace zvec
```

**File**: `src/db/index/storage/wal/wal_file.h` (modified, +15/-3)
```diff
@@ -13,8 +13,12 @@
 // limitations under the License.
 #pragma once
 
+#include <cstdint>
 #include <memory>
+#include <optional>
 #include <string>
+#include <string_view>
+#include <zvec/db/status.h>
 
 
 namespace zvec {
@@ -40,14 +44,22 @@ class WalFile {
   //! Create an instance
   static WalFilePtr Create(const std::string &wal_path);
 
-  //! Crate an instance and open
+  //! Create an instance and open
   static int CreateAndOpen(const std::string &wal_path,
                            const WalOptions &wal_options, WalFilePtr *wal_file);
 
  public:
-  virtual int append(std::string &&data) = 0;
+  // The caller owns the bytes. No reference is retained after append returns.
+  virtual int append(std::string_view data) = 0;
+
+  // Prepare before next(), including after an intervening append.
   virtual int prepare_for_read() = 0;
-  virtual std::string next() = 0;
+
+  // next() returns one of three results.
+  // 1. Success with a string containing the CRC-verified payload.
+  // 2. Success with std::nullopt at EOF or for an incomplete final record.
+  // 3. An error status if the read fails or a record is corrupt.
+  virtual Result<std::optional<std::string>> next() = 0;
 
  public:
   //! Open and initialize WalFile
```

**File**: `src/include/zvec/db/doc.h` (modified, +0/-5)
```diff
@@ -310,14 +310,9 @@ class ZVEC_API Doc {
  private:
   static void serialize_value(std::vector<uint8_t> &buffer, const Value &value);
 
-  static Value deserialize_value(const uint8_t *&data, uint8_t type);
-  static Value deserialize_value(const uint8_t *&data);
-
   static void write_to_buffer(std::vector<uint8_t> &buffer, const void *src,
                               size_t size);
 
-  static void read_from_buffer(const uint8_t *&data, void *dest, size_t size);
-
   struct ValueEqual;
 
  private:
```

**File**: `tests/db/crash_recovery/wal_recovery_test.cc` (added, +794/-0)
```diff
@@ -0,0 +1,794 @@
+// Copyright 2025-present the zvec project
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+#include <cstdint>
+#include <cstdlib>
+#include <cstring>
+#include <filesystem>
+#include <fstream>
+#include <iostream>
+#include <iterator>
+#include <limits>
+#include <map>
+#include <memory>
+#include <string>
+#include <utility>
+#include <vector>
+#include <gtest/gtest.h>
+#include <zvec/ailego/utility/file_helper.h>
+#include <zvec/db/collection.h>
+#include <zvec/db/doc.h>
+#include <zvec/db/schema.h>
+#include "db/common/constants.h"
+#include "db/index/common/id_map.h"
+#include "db/index/common/version_manager.h"
+#include "db/index/storage/wal/wal_file.h"
+
+namespace zvec {
+namespace {
+
+std::string ReadFileBytes(const std::string &path) {
+  std::ifstream file(path, std::ios::binary);
+  return std::string(std::istreambuf_iterator<char>(file), {});
+}
+
+std::string FindWal(const std::string &path) {
+  for (const auto &entry :
+       std::filesystem::recursive_directory_iterator(path)) {
+    if (entry.path().extension() == ".wal") return entry.path().string();
+  }
+  return {};
+}
+
+std::map<std::string, std::string> ReadManifests(const std::string &path) {
+  std::map<std::string, std::string> result;
+  for (const auto &entry :
+       std::filesystem::recursive_directory_iterator(path)) {
+    if (entry.path().filename().string().rfind("manifest", 0) == 0) {
+      result.emplace(entry.path().string(),
+                     ReadFileBytes(entry.path().string()));
+    }
+  }
+  return result;
+}
+
+// Only called in ASSERT_EXIT children. Intentionally skip collection cleanup.
+void WriteStringDocsAndExit(const std::string &path,
+                            const std::vector<std::string> &ids,
+                            const std::vector<std::string> &values) {
+  CollectionSchema schema("wal_recovery");
+  if (!schema
+           .add_field(
+               std::make_shared<FieldSchema>("text", DataType::STRING, false))
+           .ok()) {
+    std::_Exit(1);
+  }
+  auto created = Collection::CreateAndOpen(path, schema, CollectionOptions{});
+  if (!created.has_value()) std::_Exit(2);
+  auto collection = std::move(created).value();
+  std::vector<Doc> docs;
+  for (size_t i = 0; i < ids.size(); ++i) {
+    Doc doc;
+    doc.set_pk(ids[i]);
+    doc.set<std::string>("text", values[i]);
+    docs.push_back(std::move(doc));
+  }
+  auto result = collection->insert(docs);
+  if (!result.has_value()) std::_Exit(3);
+  for (const auto &status : result.value()) {
+    if (!status.ok()) std::_Exit(4);
+  }
+  std::_Exit(0);
+}
+
+std::string FindIdMap(const std::string &path) {
+  for (const auto &entry : std::filesystem::directory_iterator(path)) {
+    if (entry.is_directory() &&
+        entry.path().filename().string().rfind("idmap", 0) == 0) {
+      return entry.path().string();
+    }
+  }
+  return {};
+}
+
+void WriteUpsertsAndExit(const std::string &path, bool persisted_base,
+                         bool append_suffix, bool separate_segment = false) {
+  CollectionSchema schema("wal_recovery");
+  if (!schema
+           .add_field(
+               std::make_shared<FieldSchema>("text", DataType::STRING, false))
+           .ok()) {
+    std::_Exit(1);
+  }
+  auto created = Collection::CreateAndOpen(path, schema, CollectionOptions{});
+  if (!created.has_value()) std::_Exit(2);
+  auto collection = std::move(created).value();
+  Doc doc;
+  doc.set_pk("target");
+  if (persisted_base) {
+    doc.set<std::string>("text", "original");
+    std::vector<Doc> docs{doc};
+    auto inserted = collection->insert(docs);
+    if (!inserted.has_value() || !inserted.value().front().ok() ||
+        !collection->flush().ok())
+      std::_Exit(3);
+    if (separate_segment && !collection->optimize().ok()) std::_Exit(6);
+  }
+  for (const auto &value : {"first", "second"}) {
+    doc.set<std::string>("text", value);
+    std::vector<Doc> docs{doc};
+    auto updated = collection->upsert(docs);
+    if (!updated.has_value() || !updated.value().front().ok()) std::_Exit(4);
+  }
+  if (append_suffix) {
+    doc.set_pk("broken");
+    std::vector<Doc> docs{doc};
+    auto inserted = collection->insert(docs);
+    if (!inserted.has_value() || !inserted.value().front().ok()) std::_Exit(5);
+  }
+  std::_Exit(0);
+}
+
+void ReadWalDocuments(const std::string &path, std::vector<Doc::Ptr> *docs) {
+  const auto wal_path = FindWal(path);
+  ASSERT_FALSE(wal_path.empty());
```

#### Recent Merged Pull Requests:
- **PR #996** (2026-12-14): ci(android): free runner disk space for AVD and fail fast on emulator exit (@egolearner)
- **PR #995** (2026-12-14): ci: install the ccache binary on Intel macOS (@iaojnh)
- **PR #987** (2026-12-12): ci: replace pull_request_target auto-assign workflows with scheduled workflow (@zhourrr)
- **PR #986** (closed): ci: replace pull_request_target auto-assign workflows with scheduled workflow (@zhourrr)
- **PR #985** (2026-12-11): fix(buffer): relay ExternalCache loader-slot wakeups to prevent deadlock (@iaojnh)
- **PR #980** (2026-12-11): fix(sqlengine): align output schemas across multi-segment query plans (@zhourrr)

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

## X. prevent write loss during block rotation and harden WAL recovery

**RULE**:
When implementing operations in `src/db/index/common/doc.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in alibaba/zvec. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0b9b76a2`: prevent write loss during block rotation and harden WAL recovery. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/db/index/common/doc.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include <algorithm>
#include <limits>
  T result;
  const auto *source = reinterpret_cast<const uint8_t *>(&value);
  auto *destination = reinterpret_cast<uint8_t *>(&result);
  std::reverse_copy(source, source + sizeof(T), destination);
  return result;
uint32_t checked_length(size_t size) {
  if (size > std::numeric_limits<uint32_t>::max()) {
    throw std::length_error("Document length exceeds uint32_t");
  }
  return static_cast<uint32_t>(size);
}
template <typename T>
void write_numeric_vector(std::vector<uint8_t> &buffer,
                          const std::vector<T> &values) {
  write_value_to_buffer(buffer, checked_length(values.size()));
  if (values.empty()) return;
    for (const auto &value : values) {
      write_value_to_buffer(buffer, value);
    }
  } else {
    const auto *bytes = reinterpret_cast<const uint8_t *>(values.data());
    buffer.insert(buffer.end(), bytes, bytes + values.size() * sizeof(T));
class DocBufferReader {
 public:
  DocBufferReader(const uint8_t *data, size_t size)
      : data_(data), remaining_(size) {}

  size_t remaining() const {
    return remaining_;
  }

  template <typename T>
  bool read_native(T &value) {
    return read_bytes(&va
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
  if constexpr (std::is_same_v<T, float16_t>) {
    uint16_t val;
    std::memcpy(&val, static_cast<const void *>(&value), sizeof(val));
    val = ailego_bswap16(val);
    float16_t result;
    std::memcpy(static_cast<void *>(&result), &val, sizeof(result));
    return result;
  } else if constexpr (sizeof(T) == 1) {
    return value;
  } else if constexpr (sizeof(T) == 2) {
    return (value << 8) | ((value >> 8) & 0xFF);
  } else if constexpr (sizeof(T) == 4) {
    return static_cast<T>(ailego_bswap32(static_cast<uint32_t>(value)));
  } else if constexpr (sizeof(T) == 8) {
    return static_cast<T>(ailego_bswap64(static_cast<uint64_t>(value)));
  } else {
    T result = 0;
    for (size_t i = 0; i < sizeof(T); ++i) {
      result |= ((value >> (i * 8)) & 0xFF) << ((sizeof(T) - 1 - i) * 8);
    }
    return result;
  }
template <typename T>
T read_value_from_buffer(const uint8_t *&data) {
  T value;
  std::memcpy(&value, data, sizeof(T));
  data += sizeof(T);
    value = byte_swap<T>(value);
  return value;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0b9b76a2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
