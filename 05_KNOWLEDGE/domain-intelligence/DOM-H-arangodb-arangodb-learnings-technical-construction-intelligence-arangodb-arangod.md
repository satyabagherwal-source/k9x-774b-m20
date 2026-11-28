# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: arangodb-arangodb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "arangodb-arangodb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-28T22:38:11.901Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-arangodb-arangodb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [arangodb-arangodb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-28T22:38:11.901Z`  
> **Learning ID**: `LEARN-EVO-arangodb-arangodb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from arangodb-arangodb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/arangodb-arangodb-learnings.md`  
> **Source**: github ([https://github.com/arangodb/arangodb](https://github.com/arangodb/arangodb))  
> **Source Version**: `901e3c77`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-28T22:36:40.302Z  
> **Learning ID**: `learn-github-arangodb-arangodb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): arangodb/arangodb

> **Canonical Artifact**: `07_PROJECT_LEARNING/arangodb-arangodb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/arangodb/arangodb](https://github.com/arangodb/arangodb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-28T22:36:40.296Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `arangodb/arangodb`
- **Description**: 🥑 ArangoDB is a native multi-model database with flexible data models for documents, graphs, and key-values. Build high performance applications using a convenient SQL-like query language or JavaScript extensions.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 14302 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `3rdParty/fastText/src/utils.h`
```
/**
 * Copyright (c) 2016-present, Facebook, Inc.
 * All rights reserved.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

#pragma once

#include "real.h"

#include <algorithm>
#include <chrono>
#include <fstream>
#include <ostream>
#include <vector>

#if defined(__clang__) || defined(__GNUC__)
#define FASTTEXT_DEPRECATED(msg) __attribute__((__deprecated__(msg)))
#elif defined(_MSC_VER)
#define FASTTEXT_DEPRECATED(msg) __declspec(deprecated(msg))
#else
#define FASTTEXT_DEPRECATED(msg)
#endif

namespace fasttext {

using Predictions = std::vector<std::pair<real, int32_t>>;

namespace utils {

int64_t size(std::ifstream&);

void seek(std::ifstream&, int64_t);

template <typename T>
bool contains(const std::vector<T>& container, const T& value) {
  return std::find(container.begin(), container.end(), value) !=
      container.end();
}

template <typename T1, typename T2>
bool containsSecond(
    const std::vector<std::pair<T1, T2>>& container,
    const T2& value) {
  return std::find_if(
             container.begin(),
             container.end(),
             [&value](const std::pair<T1, T2>& item) {
               return item.second == value;
             }) != container.end();
}

double getDuration(
    const std::chrono::steady_clock::time_point& start,
    const std::chrono::steady_clock::time_point& end);

class ClockPrint {
 public:
  explicit ClockPrint(int32_t duration);
  friend std::ostream& operator<<(std::ostream& out, const ClockPrint& me);

 private:
  int32_t duration_;
};

bool compareFirstLess(const std::pair<double, double>& l, const double& r);

} // namespace utils

} // namespace fasttext

```

### Core Architecture Module: `3rdParty/fuerte/include/fuerte/loop.h`
```
////////////////////////////////////////////////////////////////////////////////
/// DISCLAIMER
///
/// Copyright 2016 ArangoDB GmbH, Cologne, Germany
///
/// Licensed under the Apache License, Version 2.0 (the "License");
/// you may not use this file except in compliance with the License.
/// You may obtain a copy of the License at
///
///     http://www.apache.org/licenses/LICENSE-2.0
///
/// Unless required by applicable law or agreed to in writing, software
/// distributed under the License is distributed on an "AS IS" BASIS,
/// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
/// See the License for the specific language governing permissions and
/// limitations under the License.
///
/// Copyright holder is ArangoDB GmbH, Cologne, Germany
///
/// @author Jan Christoph Uhde
/// @author Ewout Prangsma
////////////////////////////////////////////////////////////////////////////////
#pragma once

#ifndef ARANGO_CXX_DRIVER_SERVER
#define ARANGO_CXX_DRIVER_SERVER

#include <fuerte/asio_ns.h>

#include <memory>
#include <mutex>
#include <thread>
#include <utility>
#include <vector>

// run / runWithWork / poll for Loop mapping to ioservice
// free function run with threads / with thread group barrier and work

namespace arangodb { namespace fuerte { inline namespace v1 {

// need partial rewrite so it can be better integrated in client applications

using asio_work_guard = asio_ns::executor_work_guard<asio_ns::io_context::executor_type>;

/// @brief EventLoopService implements single-threaded event loops
/// Idea is to shard connections across io context's to avoid
/// unnecessary synchronization overhead. Please note that on
/// linux epoll has max 64 instances, so there is a limit on the
/// number of io_context instances.
class EventLoopService {
 public:
  // Initialize an EventLoopService with a given number of threads
  //  and a given number of io_contexts
  explicit EventLoopService(unsigned int threadCount = 1,
                            char const* name = "");
  virtual ~EventLoopService();

  // Prevent copying
  EventLoopService(EventLoopService const& other) = delete;
  EventLoopService& operator=(EventLoopService const& other) = delete;

  // io_service returns a reference to the boost io_service.
  std::shared_ptr<asio_ns::io_context>& nextIOContext();

  asio_ns::ssl::context& sslContext();

  // stop and join threads
  void stop();

 private:
  /// number of last used io_context
  std::atomic<uint32_t> _lastUsed;

  /// protect ssl context creation
  std::mutex _sslContextMutex;
  /// global SSL context to use here
  std::unique_ptr<asio_ns::ssl::context> _sslContext;

  /// io contexts
  std::vector<std::shared_ptr<asio_ns::io_context>> _ioContexts;
  /// Threads powering each io_context
  std::vector<std::thread> _threads;
  /// Used to keep the io-context alive.
  std::vector<asio_work_guard> _guards;
};
}}}  // namespace arangodb::fuerte::v1
#endif

```

### Core Architecture Module: `3rdParty/fuerte/src/loop.cpp`
```
////////////////////////////////////////////////////////////////////////////////
/// DISCLAIMER
///
/// Copyright 2016 ArangoDB GmbH, Cologne, Germany
///
/// Licensed under the Apache License, Version 2.0 (the "License");
/// you may not use this file except in compliance with the License.
/// You may obtain a copy of the License at
///
///     http://www.apache.org/licenses/LICENSE-2.0
///
/// Unless required by applicable law or agreed to in writing, software
/// distributed under the License is distributed on an "AS IS" BASIS,
/// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
/// See the License for the specific language governing permissions and
/// limitations under the License.
///
/// Copyright holder is ArangoDB GmbH, Cologne, Germany
///
/// @author Jan Christoph Uhde
////////////////////////////////////////////////////////////////////////////////

#include <fuerte/loop.h>
#include <fuerte/types.h>

#include "debugging.h"

#include <memory>

#ifdef __linux__
#include <sys/prctl.h>
#endif

namespace arangodb { namespace fuerte { inline namespace v1 {

EventLoopService::EventLoopService(unsigned int threadCount, char const* name)
    : _lastUsed(0) {
  _ioContexts.reserve(threadCount);
  _guards.reserve(threadCount);
  _threads.reserve(threadCount);
  for (unsigned i = 0; i < threadCount; i++) {
    _ioContexts.emplace_back(std::make_shared<asio_ns::io_context>(1));
    _guards.emplace_back(asio_ns::make_work_guard(*_ioContexts.back()));
    asio_ns::io_context* ctx = _ioContexts.back().get();
    _threads.emplace_back([=]() {
#ifdef __linux__
      // set name of threadpool thread, so threads can be distinguished from
      // each other
      if (name != nullptr && *name != '\0') {
        prctl(PR_SET_NAME, name, 0, 0, 0);
      }
#endif
      ctx->run();
    });
  }
}

EventLoopService::~EventLoopService() { stop(); }
  
// io_service returns a reference to the boost io_service.
std::shared_ptr<asio_ns::io_context>& EventLoopService::nextIOContext() {
  FUERTE_ASSERT(!_ioContexts.empty());
  return _ioContexts[_lastUsed.fetch_add(1, std::memory_order_relaxed) %
                     _ioContexts.size()];
}

asio_ns::ssl::context& EventLoopService::sslContext() {
  std::lock_guard<std::mutex> guard(_sslContextMutex);
  if (!_sslContext) {
#if (OPENSSL_VERSION_NUMBER >= 0x10100000L)
    _sslContext = std::make_unique<asio_ns::ssl::context>(asio_ns::ssl::context::tls);
#else
    _sslContext = std::make_unique<asio_ns::ssl::context>(asio_ns::ssl::context::sslv23);
#endif
    _sslContext->set_default_verify_paths();
  }
  return *_sslContext;
}

void EventLoopService::stop() {
  // allow run() to exit, wait for threads to finish only then stop the context
  std::for_each(_guards.begin(), _guards.end(), [](auto& g) { g.reset(); });
  std::this_thread::sleep_for(std::chrono::milliseconds(50));
  std::for_each(_ioContexts.begin(), _ioContexts.end(),
                [](auto& c) { c->stop(); });
  std::this_thread::sleep_for(std::chrono::milliseconds(50));
  std::for_each(_threads.begin(), _threads.end(), [](auto& t) {
    if (t.joinable()) {
      t.join();
    }
  });
  _threads.clear();
  _ioContexts.clear();
  _guards.clear();
}

}}}  // namespace arangodb::fuerte::v1

```

### Core Architecture Module: `3rdParty/icu-legacy/icu64/common/bytesinkutil.cpp`
```
// © 2017 and later: Unicode, Inc. and others.
// License & terms of use: http://www.unicode.org/copyright.html

// bytesinkutil.cpp
// created: 2017sep14 Markus W. Scherer

#include "unicode/utypes.h"
#include "unicode/bytestream.h"
#include "unicode/edits.h"
#include "unicode/stringoptions.h"
#include "unicode/utf8.h"
#include "unicode/utf16.h"
#include "bytesinkutil.h"
#include "charstr.h"
#include "cmemory.h"
#include "uassert.h"

U_NAMESPACE_BEGIN

UBool
ByteSinkUtil::appendChange(int32_t length, const char16_t *s16, int32_t s16Length,
                           ByteSink &sink, Edits *edits, UErrorCode &errorCode) {
    if (U_FAILURE(errorCode)) { return FALSE; }
    char scratch[200];
    int32_t s8Length = 0;
    for (int32_t i = 0; i < s16Length;) {
        int32_t capacity;
        int32_t desiredCapacity = s16Length - i;
        if (desiredCapacity < (INT32_MAX / 3)) {
            desiredCapacity *= 3;  // max 3 UTF-8 bytes per UTF-16 code unit
        } else if (desiredCapacity < (INT32_MAX / 2)) {
            desiredCapacity *= 2;
        } else {
            desiredCapacity = INT32_MAX;
        }
        char *buffer = sink.GetAppendBuffer(U8_MAX_LENGTH, desiredCapacity,
                                            scratch, UPRV_LENGTHOF(scratch), &capacity);
        capacity -= U8_MAX_LENGTH - 1;
        int32_t j = 0;
        for (; i < s16Length && j < capacity;) {
            UChar32 c;
            U16_NEXT_UNSAFE(s16, i, c);
            U8_APPEND_UNSAFE(buffer, j, c);
        }
        if (j > (INT32_MAX - s8Length)) {
            errorCode = U_INDEX_OUTOFBOUNDS_ERROR;
            return FALSE;
        }
        sink.Append(buffer, j);
        s8Length += j;
    }
    if (edits != nullptr) {
        edits->addReplace(length, s8Length);
    }
    return TRUE;
}

UBool
ByteSinkUtil::appendChange(const uint8_t *s, const uint8_t *limit,
                           const char16_t *s16, int32_t s16Length,
                           ByteSink &sink, Edits *edits, UErrorCode &errorCode) {
    if (U_FAILURE(errorCode)) { return FALSE; }
    if ((limit - s) > INT32_MAX) {
        errorCode = U_INDEX_OUTOFBOUNDS_ERROR;
        return FALSE;
    }
    return appendChange((int32_t)(limit - s), s16, s16Length, sink, edits, errorCode);
}

void
ByteSinkUtil::appendCodePoint(int32_t length, UChar32 c, ByteSink &sink, Edits *edits) {
    char s8[U8_MAX_LENGTH];
    int32_t s8Length = 0;
    U8_APPEND_UNSAFE(s8, s8Length, c);
    if (edits != nullptr) {
        edits->addReplace(length, s8Length);
    }
    sink.Append(s8, s8Length);
}

namespace {

// See unicode/utf8.h U8_APPEND_UNSAFE().
inline uint8_t getTwoByteLead(UChar32 c) { return (uint8_t)((c >> 6) | 0xc0); }
inline uint8_t getTwoByteTrail(UChar32 c) { return (uint8_t)((c & 0x3f) | 0x80); }

}  // namespace

void
ByteSinkUtil::appendTwoBytes(UChar32 c, ByteSink &sink) {
    U_ASSERT(0x80 <= c && c <= 0x7ff);  // 2-byte UTF-8
    char s8[2] = { (char)getTwoByteLead(c), (char)getTwoByteTrail(c) };
    sink.Append(s8, 2);
}

void
ByteSinkUtil::appendNonEmptyUnchanged(const uint8_t *s, int32_t length,
                                      ByteSink &sink, uint32_t options, Edits *edits) {
    U_ASSERT(length > 0);
    if (edits != nullptr) {
        edits->addUnchanged(length);
    }
    if ((options & U_OMIT_UNCHANGED_TEXT) == 0) {
        sink.Append(reinterpret_cast<const char *>(s), length);
    }
}

UBool
ByteSinkUtil::appendUnchanged(const uint8_t *s, const uint8_t *limit,
                              ByteSink &sink, uint32_t options, Edits *edits,
                              UErrorCode &errorCode) {
    if (U_FAILURE(errorCode)) { return FALSE; }
    if ((limit - s) > INT32_MAX) {
        errorCode = U_INDEX_OUTOFBOUNDS_ERROR;
        return FALSE;
    }
    int32_t length = (int32_t)(limit - s);
    if (length > 0) {
        appendNonEmptyUnchanged(s, length, sink, options, edits);
    }
    return TRUE;
}

CharStringByteSink::CharStringByteSink(CharString* dest) : dest_(*dest) {
}

CharStringByteSink::~CharStringByteSink() = default;

void
CharStringByteSink::Append(const char* bytes, int32_t n) {
    UErrorCode status = U_ZERO_ERROR;
    dest_.append(bytes, n, status);
    // Any errors are silently ignored.
}

char*
CharStringByteSink::GetAppendBuffer(int32_t min_capacity,
                                    int32_t desired_capacity_hint,
                                    char* scratch,
                                    int32_t scratch_capacity,
                                    int32_t* result_capacity) {
    if (min_capacity < 1 || scratch_capacity < min_capacity) {
        *result_capacity = 0;
        return nullptr;
    }

    UErrorCode status = U_ZERO_ERROR;
    char* result = dest_.getAppendBuffer(
            min_capacity,
            desired_capacity_hint,
            *result_capacity,
            status);
    if (U_SUCCESS(status)) {
        return result;
    }

    *result_capacity = scratch_capacity;
    return scratch;
}

U_NAMESPACE_END

```

### Core Architecture Module: `3rdParty/icu-legacy/icu64/common/bytesinkutil.h`
```
// © 2017 and later: Unicode, Inc. and others.
// License & terms of use: http://www.unicode.org/copyright.html

// bytesinkutil.h
// created: 2017sep14 Markus W. Scherer

#include "unicode/utypes.h"
#include "unicode/bytestream.h"
#include "unicode/edits.h"
#include "cmemory.h"
#include "uassert.h"

U_NAMESPACE_BEGIN

class ByteSink;
class CharString;
class Edits;

class U_COMMON_API ByteSinkUtil {
public:
    ByteSinkUtil() = delete;  // all static

    /** (length) bytes were mapped to valid (s16, s16Length). */
    static UBool appendChange(int32_t length,
                              const char16_t *s16, int32_t s16Length,
                              ByteSink &sink, Edits *edits, UErrorCode &errorCode);

    /** The bytes at [s, limit[ were mapped to valid (s16, s16Length). */
    static UBool appendChange(const uint8_t *s, const uint8_t *limit,
                              const char16_t *s16, int32_t s16Length,
                              ByteSink &sink, Edits *edits, UErrorCode &errorCode);

    /** (length) bytes were mapped/changed to valid code point c. */
    static void appendCodePoint(int32_t length, UChar32 c, ByteSink &sink, Edits *edits = nullptr);

    /** The few bytes at [src, nextSrc[ were mapped/changed to valid code point c. */
    static inline void appendCodePoint(const uint8_t *src, const uint8_t *nextSrc, UChar32 c,
                                       ByteSink &sink, Edits *edits = nullptr) {
        appendCodePoint((int32_t)(nextSrc - src), c, sink, edits);
    }

    /** Append the two-byte character (U+0080..U+07FF). */
    static void appendTwoBytes(UChar32 c, ByteSink &sink);

    static UBool appendUnchanged(const uint8_t *s, int32_t length,
                                 ByteSink &sink, uint32_t options, Edits *edits,
                                 UErrorCode &errorCode) {
        if (U_FAILURE(errorCode)) { return FALSE; }
        if (length > 0) { appendNonEmptyUnchanged(s, length, sink, options, edits); }
        return TRUE;
    }

    static UBool appendUnchanged(const uint8_t *s, const uint8_t *limit,
                                 ByteSink &sink, uint32_t options, Edits *edits,
                                 UErrorCode &errorCode);

private:
    static void appendNonEmptyUnchanged(const uint8_t *s, int32_t length,
                                        ByteSink &sink, uint32_t options, Edits *edits);
};

class CharStringByteSink : public ByteSink {
public:
    CharStringByteSink(CharString* dest);
    ~CharStringByteSink() override;

    CharStringByteSink() = delete;
    CharStringByteSink(const CharStringByteSink&) = delete;
    CharStringByteSink& operator=(const CharStringByteSink&) = delete;

    void Append(const char* bytes, int32_t n) override;

    char* GetAppendBuffer(int32_t min_capacity,
                          int32_t desired_capacity_hint,
                          char* scratch,
                          int32_t scratch_capacity,
                          int32_t* result_capacity) override;

private:
    CharString& dest_;
};

U_NAMESPACE_END

```

### Core Architecture Module: `3rdParty/icu-legacy/icu64/common/cpputils.h`
```
// © 2016 and later: Unicode, Inc. and others.
// License & terms of use: http://www.unicode.org/copyright.html
/*
******************************************************************************
*
*   Copyright (C) 1997-2011, International Business Machines
*   Corporation and others.  All Rights Reserved.
*
******************************************************************************
*   file name:  cpputils.h
*   encoding:   UTF-8
*   tab size:   8 (not used)
*   indentation:4
*/

#ifndef CPPUTILS_H
#define CPPUTILS_H

#include "unicode/utypes.h"
#include "unicode/unistr.h"
#include "cmemory.h"

/*==========================================================================*/
/* Array copy utility functions */
/*==========================================================================*/

static
inline void uprv_arrayCopy(const double* src, double* dst, int32_t count)
{ uprv_memcpy(dst, src, (size_t)count * sizeof(*src)); }

static
inline void uprv_arrayCopy(const double* src, int32_t srcStart,
              double* dst, int32_t dstStart, int32_t count)
{ uprv_memcpy(dst+dstStart, src+srcStart, (size_t)count * sizeof(*src)); }

static
inline void uprv_arrayCopy(const int8_t* src, int8_t* dst, int32_t count)
    { uprv_memcpy(dst, src, (size_t)count * sizeof(*src)); }

static
inline void uprv_arrayCopy(const int8_t* src, int32_t srcStart,
              int8_t* dst, int32_t dstStart, int32_t count)
{ uprv_memcpy(dst+dstStart, src+srcStart, (size_t)count * sizeof(*src)); }

static
inline void uprv_arrayCopy(const int16_t* src, int16_t* dst, int32_t count)
{ uprv_memcpy(dst, src, (size_t)count * sizeof(*src)); }

static
inline void uprv_arrayCopy(const int16_t* src, int32_t srcStart,
              int16_t* dst, int32_t dstStart, int32_t count)
{ uprv_memcpy(dst+dstStart, src+srcStart, (size_t)count * sizeof(*src)); }

static
inline void uprv_arrayCopy(const int32_t* src, int32_t* dst, int32_t count)
{ uprv_memcpy(dst, src, (size_t)count * sizeof(*src)); }

static
inline void uprv_arrayCopy(const int32_t* src, int32_t srcStart,
              int32_t* dst, int32_t dstStart, int32_t count)
{ uprv_memcpy(dst+dstStart, src+srcStart, (size_t)count * sizeof(*src)); }

static
inline void
uprv_arrayCopy(const UChar *src, int32_t srcStart,
        UChar *dst, int32_t dstStart, int32_t count)
{ uprv_memcpy(dst+dstStart, src+srcStart, (size_t)count * sizeof(*src)); }

/**
 * Copy an array of UnicodeString OBJECTS (not pointers).
 * @internal
 */
static inline void
uprv_arrayCopy(const icu::UnicodeString *src, icu::UnicodeString *dst, int32_t count)
{ while(count-- > 0) *dst++ = *src++; }

/**
 * Copy an array of UnicodeString OBJECTS (not pointers).
 * @internal
 */
static inline void
uprv_arrayCopy(const icu::UnicodeString *src, int32_t srcStart,
               icu::UnicodeString *dst, int32_t dstStart, int32_t count)
{ uprv_arrayCopy(src+srcStart, dst+dstStart, count); }

/**
 * Checks that the string is readable and writable.
 * Sets U_ILLEGAL_ARGUMENT_ERROR if the string isBogus() or has an open getBuffer().
 */
inline void
uprv_checkCanGetBuffer(const icu::UnicodeString &s, UErrorCode &errorCode) {
    if(U_SUCCESS(errorCode) && s.isBogus()) {
        errorCode=U_ILLEGAL_ARGUMENT_ERROR;
    }
}

#endif /* _CPPUTILS */

```

### Core Architecture Module: `3rdParty/icu-legacy/icu64/common/locutil.cpp`
```
// © 2016 and later: Unicode, Inc. and others.
// License & terms of use: http://www.unicode.org/copyright.html
/*
 *******************************************************************************
 * Copyright (C) 2002-2014, International Business Machines Corporation and
 * others. All Rights Reserved.
 *******************************************************************************
 */
#include "unicode/utypes.h"

#if !UCONFIG_NO_SERVICE || !UCONFIG_NO_TRANSLITERATION

#include "unicode/resbund.h"
#include "unicode/uenum.h"
#include "cmemory.h"
#include "ustrfmt.h"
#include "locutil.h"
#include "charstr.h"
#include "ucln_cmn.h"
#include "uassert.h"
#include "umutex.h"

// see LocaleUtility::getAvailableLocaleNames
static icu::UInitOnce   LocaleUtilityInitOnce = U_INITONCE_INITIALIZER;
static icu::Hashtable * LocaleUtility_cache = NULL;

#define UNDERSCORE_CHAR ((UChar)0x005f)
#define AT_SIGN_CHAR    ((UChar)64)
#define PERIOD_CHAR     ((UChar)46)

/*
 ******************************************************************
 */

/**
 * Release all static memory held by Locale Utility.  
 */
U_CDECL_BEGIN
static UBool U_CALLCONV service_cleanup(void) {
    if (LocaleUtility_cache) {
        delete LocaleUtility_cache;
        LocaleUtility_cache = NULL;
    }
    return TRUE;
}


static void U_CALLCONV locale_utility_init(UErrorCode &status) {
    using namespace icu;
    U_ASSERT(LocaleUtility_cache == NULL);
    ucln_common_registerCleanup(UCLN_COMMON_SERVICE, service_cleanup);
    LocaleUtility_cache = new Hashtable(status);
    if (U_FAILURE(status)) {
        delete LocaleUtility_cache;
        LocaleUtility_cache = NULL;
        return;
    }
    if (LocaleUtility_cache == NULL) {
        status = U_MEMORY_ALLOCATION_ERROR;
        return;
    }
    LocaleUtility_cache->setValueDeleter(uhash_deleteHashtable);
}

U_CDECL_END

U_NAMESPACE_BEGIN

UnicodeString&
LocaleUtility::canonicalLocaleString(const UnicodeString* id, UnicodeString& result)
{
  if (id == NULL) {
    result.setToBogus();
  } else {
    // Fix case only (no other changes) up to the first '@' or '.' or
    // end of string, whichever comes first.  In 3.0 I changed this to
    // stop at first '@' or '.'.  It used to run out to the end of
    // string.  My fix makes the tests pass but is probably
    // structurally incorrect.  See below.  [alan 3.0]

    // TODO: Doug, you might want to revise this...
    result = *id;
    int32_t i = 0;
    int32_t end = result.indexOf(AT_SIGN_CHAR);
    int32_t n = result.indexOf(PERIOD_CHAR);
    if (n >= 0 && n < end) {
        end = n;
    }
    if (end < 0) {
        end = result.length();
    }
    n = result.indexOf(UNDERSCORE_CHAR);
    if (n < 0) {
      n = end;
    }
    for (; i < n; ++i) {
      UChar c = result.charAt(i);
      if (c >= 0x0041 && c <= 0x005a) {
        c += 0x20;
        result.setCharAt(i, c);
      }
    }
    for (n = end; i < n; ++i) {
      UChar c = result.charAt(i);
      if (c >= 0x0061 && c <= 0x007a) {
        c -= 0x20;
        result.setCharAt(i, c);
      }
    }
  }
  return result;

#if 0
    // This code does a proper full level 2 canonicalization of id.
    // It's nasty to go from UChar to char to char to UChar -- but
    // that's what you have to do to use the uloc_canonicalize
    // function on UnicodeStrings.

    // I ended up doing the alternate fix (see above) not for
    // performance reasons, although performance will certainly be
    // better, but because doing a full level 2 canonicalization
    // causes some tests to fail.  [alan 3.0]

    // TODO: Doug, you might want to revisit this...
    result.setToBogus();
    if (id != 0) {
        int32_t buflen = id->length() + 8; // space for NUL
        char* buf = (char*) uprv_malloc(buflen);
        char* canon = (buf == 0) ? 0 : (char*) uprv_malloc(buflen);
        if (buf != 0 && canon != 0) {
            U_ASSERT(id->extract(0, INT32_MAX, buf, buflen) < buflen);
            UErrorCode ec = U_ZERO_ERROR;
            uloc_canonicalize(buf, canon, buflen, &ec);
            if (U_SUCCESS(ec)) {
                result = UnicodeString(canon);
            }
        }
        uprv_free(buf);
        uprv_free(canon);
    }
    return result;
#endif
}

Locale&
LocaleUtility::initLocaleFromName(const UnicodeString& id, Locale& result)
{
    enum { BUFLEN = 128 }; // larger than ever needed

    if (id.isBogus() || id.length() >= BUFLEN) {
        result.setToBogus();
    } else {
        /*
         * We need to convert from a UnicodeString to char * in order to
         * create a Locale.
         *
         * Problem: Locale ID strings may contain '@' which is a variant
         * character and cannot be handled by invariant-character conversion.
         *
         * Hack: Since ICU code can handle locale IDs with multiple encodings
         * of '@' (at least for EBCDIC; it's not known to be a problem for
         * ASCII-based systems),
         * we use regular invariant-character conversion for everything else
         * and manually convert U+0040 into a compiler-char-constant '@'.
         * While this compilation-time constant may not match the runtime
         * encoding of '@', it should be one of the encodings which ICU
         * recognizes.
         *
         * There should be only at most one '@' in a locale ID.
         */
        char buffer[BUFLEN];
        int32_t prev, i;
        prev = 0;
        for(;;) {
            i = id.indexOf((UChar)0x40, prev);
            if(i < 0) {
                // no @ between prev and the rest of the string
                id.extract(prev, INT32_MAX, buffer + prev, BUFLEN - prev, US_INV);
                break; // done
            } else {
                // normal invariant-character conversion for text between @s
                id.extract(prev, i - prev, buffer + prev, BUFLEN - prev, US_INV);
                // manually "convert" U+0040 at id[i] into '@' at buffer[i]
                buffer[i] = '@';
                prev = i + 1;
            }
        }
        result = Locale::createFromName(buffer);
    }
    return result;
}

UnicodeString&
LocaleUtility::initNameFromLocale(const Locale& locale, UnicodeString& result)
{
    if (locale.isBogus()) {
        result.setToBogus();
    } else {
        result.append(UnicodeString(locale.getName(), -1, US_INV));
    }
    return result;
}

const Hashtable*
LocaleUtility::getAvailableLocaleNames(const UnicodeString& bundleID)
{
    // LocaleUtility_cache is a hash-of-hashes.  The top-level keys
    // are path strings ('bundleID') passed to
    // ures_openAvailableLocales.  The top-level values are
    // second-level hashes.  The second-level keys are result strings
    // from ures_openAvailableLocales.  The second-level values are
    // garbage ((void*)1 or other random pointer).

    UErrorCode status = U_ZERO_ERROR;
    umtx_initOnce(LocaleUtilityInitOnce, locale_utility_init, status);
    Hashtable *cache = LocaleUtility_cache;
    if (cache == NULL) {
        // Catastrophic failure.
        return NULL;
    }

    Hashtable* htp;
    umtx_lock(NULL);
    htp = (Hashtable*) cache->get(bundleID);
    umtx_unlock(NULL);

    if (htp == NULL) {
        htp = new Hashtable(status);
        if (htp && U_SUCCESS(status)) {
            CharString cbundleID;
            cbundleID.appendInvariantChars(bundleID, status);
            const char* path = cbundleID.isEmpty() ? NULL : cbundleID.data();
            icu::LocalUEnumerationPointer uenum(ures_openAvailableLocales(path, &status));
            for (;;) {
                const UChar* id = uenum_unext(uenum.getAlias(), NULL, &status);
                if (id == NULL) {
                    break;
                }
                htp->put(UnicodeString(id), (void*)htp, status);
            }
            if (U_FAILURE(status)) {
                delete htp;
                return NULL;
            }
            umtx_lock(NULL);
            Hashtable *t = static_cast<Hashtable *>(cache->get(bundleID));
            if (t != NULL) {
                // Another thread raced through this code, creating the cache entry first.
                // Discard ours and return theirs.
                umtx_unlock(NULL);
                delete htp;
                htp = t;
            } else {
                cache->put(bundleID, (void*)htp, status);
                umtx_unlock(NULL);
            }
        }
    }
    return htp;
}

UBool
LocaleUtility::isFallbackOf(const UnicodeString& root, const UnicodeString& child)
{
    return child.indexOf(root) == 0 &&
      (child.length() == root.length() ||
       child.charAt(root.length()) == UNDERSCORE_CHAR);
}

U_NAMESPACE_END

/* !UCONFIG_NO_SERVICE */
#endif



```

### Core Architecture Module: `3rdParty/icu-legacy/icu64/common/locutil.h`
```
// © 2016 and later: Unicode, Inc. and others.
// License & terms of use: http://www.unicode.org/copyright.html
/**
 *******************************************************************************
 * Copyright (C) 2002-2005, International Business Machines Corporation and    *
 * others. All Rights Reserved.                                                *
 *******************************************************************************
 *
 *******************************************************************************
 */
#ifndef LOCUTIL_H
#define LOCUTIL_H

#include "unicode/utypes.h"
#include "hash.h"

#if !UCONFIG_NO_SERVICE || !UCONFIG_NO_TRANSLITERATION


U_NAMESPACE_BEGIN

// temporary utility functions, till I know where to find them
// in header so tests can also access them

class U_COMMON_API LocaleUtility {
public:
  static UnicodeString& canonicalLocaleString(const UnicodeString* id, UnicodeString& result);
  static Locale& initLocaleFromName(const UnicodeString& id, Locale& result);
  static UnicodeString& initNameFromLocale(const Locale& locale, UnicodeString& result);
  static const Hashtable* getAvailableLocaleNames(const UnicodeString& bundleID);
  static UBool isFallbackOf(const UnicodeString& root, const UnicodeString& child);
};

U_NAMESPACE_END


#endif

#endif

```

### Core Architecture Module: `3rdParty/icu-legacy/icu64/common/putil.cpp`
```
// © 2016 and later: Unicode, Inc. and others.
// License & terms of use: http://www.unicode.org/copyright.html
/*
******************************************************************************
*
*   Copyright (C) 1997-2016, International Business Machines
*   Corporation and others.  All Rights Reserved.
*
******************************************************************************
*
*  FILE NAME : putil.c (previously putil.cpp and ptypes.cpp)
*
*   Date        Name        Description
*   04/14/97    aliu        Creation.
*   04/24/97    aliu        Added getDefaultDataDirectory() and
*                            getDefaultLocaleID().
*   04/28/97    aliu        Rewritten to assume Unix and apply general methods
*                            for assumed case.  Non-UNIX platforms must be
*                            special-cased.  Rewrote numeric methods dealing
*                            with NaN and Infinity to be platform independent
*                             over all IEEE 754 platforms.
*   05/13/97    aliu        Restored sign of timezone
*                            (semantics are hours West of GMT)
*   06/16/98    erm         Added IEEE_754 stuff, cleaned up isInfinite, isNan,
*                             nextDouble..
*   07/22/98    stephen     Added remainder, max, min, trunc
*   08/13/98    stephen     Added isNegativeInfinity, isPositiveInfinity
*   08/24/98    stephen     Added longBitsFromDouble
*   09/08/98    stephen     Minor changes for Mac Port
*   03/02/99    stephen     Removed openFile().  Added AS400 support.
*                            Fixed EBCDIC tables
*   04/15/99    stephen     Converted to C.
*   06/28/99    stephen     Removed mutex locking in u_isBigEndian().
*   08/04/99    jeffrey R.  Added OS/2 changes
*   11/15/99    helena      Integrated S/390 IEEE support.
*   04/26/01    Barry N.    OS/400 support for uprv_getDefaultLocaleID
*   08/15/01    Steven H.   OS/400 support for uprv_getDefaultCodepage
*   01/03/08    Steven L.   Fake Time Support
******************************************************************************
*/

// Defines _XOPEN_SOURCE for access to POSIX functions.
// Must be before any other #includes.
#include "uposixdefs.h"

// First, the platform type. Need this for U_PLATFORM.
#include "unicode/platform.h"

#if U_PLATFORM == U_PF_MINGW && defined __STRICT_ANSI__
/* tzset isn't defined in strict ANSI on MinGW. */
#undef __STRICT_ANSI__
#endif

/*
 * Cygwin with GCC requires inclusion of time.h after the above disabling strict asci mode statement.
 */
#include <time.h>

#if !U_PLATFORM_USES_ONLY_WIN32_API
#include <sys/time.h>
#endif

/* include the rest of the ICU headers */
#include "unicode/putil.h"
#include "unicode/ustring.h"
#include "putilimp.h"
#include "uassert.h"
#include "umutex.h"
#include "cmemory.h"
#include "cstring.h"
#include "locmap.h"
#include "ucln_cmn.h"
#include "charstr.h"

/* Include standard headers. */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>
#include <locale.h>
#include <float.h>

#ifndef U_COMMON_IMPLEMENTATION
#error U_COMMON_IMPLEMENTATION not set - must be set for all ICU source files in common/ - see http://userguide.icu-project.org/howtouseicu
#endif


/* include system headers */
#if U_PLATFORM_USES_ONLY_WIN32_API
    /*
     * TODO: U_PLATFORM_USES_ONLY_WIN32_API includes MinGW.
     * Should Cygwin be included as well (U_PLATFORM_HAS_WIN32_API)
     * to use native APIs as much as possible?
     */
#ifndef WIN32_LEAN_AND_MEAN
#   define WIN32_LEAN_AND_MEAN
#endif
#   define VC_EXTRALEAN
#   define NOUSER
#   define NOSERVICE
#   define NOIME
#   define NOMCX
#   include <windows.h>
#   include "unicode/uloc.h"
#   include "wintz.h"
#elif U_PLATFORM == U_PF_OS400
#   include <float.h>
#   include <qusec.h>       /* error code structure */
#   include <qusrjobi.h>
#   include <qliept.h>      /* EPT_CALL macro  - this include must be after all other "QSYSINCs" */
#   include <mih/testptr.h> /* For uprv_maximumPtr */
#elif U_PLATFORM == U_PF_OS390
#   include "unicode/ucnv.h"   /* Needed for UCNV_SWAP_LFNL_OPTION_STRING */
#elif U_PLATFORM_IS_DARWIN_BASED || U_PLATFORM_IS_LINUX_BASED || U_PLATFORM == U_PF_BSD || U_PLATFORM == U_PF_SOLARIS
#   include <limits.h>
#   include <unistd.h>
#   if U_PLATFORM == U_PF_SOLARIS
#       ifndef _XPG4_2
#           define _XPG4_2
#       endif
#   endif
#elif U_PLATFORM == U_PF_QNX
#   include <sys/neutrino.h>
#endif

/*
 * Only include langinfo.h if we have a way to get the codeset. If we later
 * depend on more feature, we can test on U_HAVE_NL_LANGINFO.
 *
 */

#if U_HAVE_NL_LANGINFO_CODESET
#include <langinfo.h>
#endif

/**
 * Simple things (presence of functions, etc) should just go in configure.in and be added to
 * icucfg.h via autoheader.
 */
#if U_PLATFORM_IMPLEMENTS_POSIX
#   if U_PLATFORM == U_PF_OS400
#    define HAVE_DLFCN_H 0
#    define HAVE_DLOPEN 0
#   else
#   ifndef HAVE_DLFCN_H
#    define HAVE_DLFCN_H 1
#   endif
#   ifndef HAVE_DLOPEN
#    define HAVE_DLOPEN 1
#   endif
#   endif
#   ifndef HAVE_GETTIMEOFDAY
#    define HAVE_GETTIMEOFDAY 1
#   endif
#else
#   define HAVE_DLFCN_H 0
#   define HAVE_DLOPEN 0
#   define HAVE_GETTIMEOFDAY 0
#endif

U_NAMESPACE_USE

/* Define the extension for data files, again... */
#define DATA_TYPE "dat"

/* Leave this copyright notice here! */
static const char copyright[] = U_COPYRIGHT_STRING;

/* floating point implementations ------------------------------------------- */

/* We return QNAN rather than SNAN*/
#define SIGN 0x80000000U

/* Make it easy to define certain types of constants */
typedef union {
    int64_t i64; /* This must be defined first in order to allow the initialization to work. This is a C89 feature. */
    double d64;
} BitPatternConversion;
static const BitPatternConversion gNan = { (int64_t) INT64_C(0x7FF8000000000000) };
static const BitPatternConversion gInf = { (int64_t) INT64_C(0x7FF0000000000000) };

/*---------------------------------------------------------------------------
  Platform utilities
  Our general strategy is to assume we're on a POSIX platform.  Platforms which
  are non-POSIX must declare themselves so.  The default POSIX implementation
  will sometimes work for non-POSIX platforms as well (e.g., the NaN-related
  functions).
  ---------------------------------------------------------------------------*/

#if U_PLATFORM_USES_ONLY_WIN32_API || U_PLATFORM == U_PF_OS400
#   undef U_POSIX_LOCALE
#else
#   define U_POSIX_LOCALE    1
#endif

/*
    WARNING! u_topNBytesOfDouble and u_bottomNBytesOfDouble
    can't be properly optimized by the gcc compiler sometimes (i.e. gcc 3.2).
*/
#if !IEEE_754
static char*
u_topNBytesOfDouble(double* d, int n)
{
#if U_IS_BIG_ENDIAN
    return (char*)d;
#else
    return (char*)(d + 1) - n;
#endif
}

static char*
u_bottomNBytesOfDouble(double* d, int n)
{
#if U_IS_BIG_ENDIAN
    return (char*)(d + 1) - n;
#else
    return (char*)d;
#endif
}
#endif   /* !IEEE_754 */

#if IEEE_754
static UBool
u_signBit(double d) {
    uint8_t hiByte;
#if U_IS_BIG_ENDIAN
    hiByte = *(uint8_t *)&d;
#else
    hiByte = *(((uint8_t *)&d) + sizeof(double) - 1);
#endif
    return (hiByte & 0x80) != 0;
}
#endif



#if defined (U_DEBUG_FAKETIME)
/* Override the clock to test things without having to move the system clock.
 * Assumes POSIX gettimeofday() will function
 */
UDate fakeClock_t0 = 0; /** Time to start the clock from **/
UDate fakeClock_dt = 0; /** Offset (fake time - real time) **/
UBool fakeClock_set = FALSE; /** True if fake clock has spun up **/

static UDate getUTCtime_real() {
    struct timeval posixTime;
    gettimeofday(&posixTime, NULL);
    return (UDate)(((int64_t)posixTime.tv_sec * U_MILLIS_PER_SECOND) + (posixTime.tv_usec/1000));
}

static UDate getUTCtime_fake() {
    static UMutex fakeClockMutex = U_MUTEX_INTIALIZER;
    umtx_lock(&fakeClockMutex);
    if(!fakeClock_set) {
        UDate real = getUTCtime_real();
        const char *fake_start = getenv("U_FAKETIME_START");
        if((fake_start!=NULL) && (fake_start[0]!=0)) {
            sscanf(fake_start,"%lf",&fakeClock_t0);
            fakeClock_dt = fakeClock_t0 - real;
            fprintf(stderr,"U_DEBUG_FAKETIME was set at compile time, so the ICU clock will start at a preset value\n"
                    "env variable U_FAKETIME_START=%.0f (%s) for an offset of %.0f ms from the current time %.0f\n",
                    fakeClock_t0, fake_start, fakeClock_dt, real);
        } else {
          fakeClock_dt = 0;
            fprintf(stderr,"U_DEBUG_FAKETIME was set at compile time, but U_FAKETIME_START was not set.\n"
                    "Set U_FAKETIME_START to the number of milliseconds since 1/1/1970 to set the ICU clock.\n");
        }
        fakeClock_set = TRUE;
    }
    umtx_unlock(&fakeClockMutex);

    return getUTCtime_real() + fakeClock_dt;
}
#endif

#if U_PLATFORM_USES_ONLY_WIN32_API
typedef union {
    int64_t int64;
    FILETIME fileTime;
} FileTimeConversion;   /* This is like a ULARGE_INTEGER */

/* Number of 100 nanoseconds from 1/1/1601 to 1/1/1970 */
#define EPOCH_BIAS  INT64_C(116444736000000000)
#define HECTONANOSECOND_PER_MILLISECOND   10000

#endif

/*---------------------------------------------------------------------------
  Universal Implementations
  These are designed to work on all platforms.  Try these, and if they
  don't work on your platform, then special case your platform with new
  implementations.
---------------------------------------------------------------------------*/

U_CAPI UDate U_EXPORT2
uprv_getUTCtime()
{
#if defined(U_DEBUG_FAKETIME)
    return getUTCtime_fake(); /* Hook for overriding the clock */
#else
    return uprv_getRawUTCtime();
#endif
}

/* Return UTC (GMT) time measured in milliseconds since 0:00 on 1/1/70.*/
U_CAPI UDate U_EXPORT2
uprv_getRawUTCtime()
{
#if U_PLATFORM_USES_ONLY_WIN32_API

    FileTimeConversion winTime;
    GetSystemTimeAsFileTime(&winTime.fileTime);
    return (UDate)((winTime.int64 -
```

### Core Architecture Module: `3rdParty/icu-legacy/icu64/common/putilimp.h`
```
// © 2016 and later: Unicode, Inc. and others.
// License & terms of use: http://www.unicode.org/copyright.html
/*
******************************************************************************
*
*   Copyright (C) 1997-2016, International Business Machines
*   Corporation and others.  All Rights Reserved.
*
******************************************************************************
*
*  FILE NAME : putilimp.h
*
*   Date        Name        Description
*   10/17/04    grhoten     Move internal functions from putil.h to this file.
******************************************************************************
*/

#ifndef PUTILIMP_H
#define PUTILIMP_H

#include "unicode/utypes.h"
#include "unicode/putil.h"

/**
 * \def U_SIGNED_RIGHT_SHIFT_IS_ARITHMETIC
 * Nearly all CPUs and compilers implement a right-shift of a signed integer
 * as an Arithmetic Shift Right which copies the sign bit (the Most Significant Bit (MSB))
 * into the vacated bits (sign extension).
 * For example, (int32_t)0xfff5fff3>>4 becomes 0xffff5fff and -1>>1=-1.
 *
 * This can be useful for storing a signed value in the upper bits
 * and another bit field in the lower bits.
 * The signed value can be retrieved by simple right-shifting.
 *
 * This is consistent with the Java language.
 *
 * However, the C standard allows compilers to implement a right-shift of a signed integer
 * as a Logical Shift Right which copies a 0 into the vacated bits.
 * For example, (int32_t)0xfff5fff3>>4 becomes 0x0fff5fff and -1>>1=0x7fffffff.
 *
 * Code that depends on the natural behavior should be guarded with this macro,
 * with an alternate path for unusual platforms.
 * @internal
 */
#ifdef U_SIGNED_RIGHT_SHIFT_IS_ARITHMETIC
    /* Use the predefined value. */
#else
    /*
     * Nearly all CPUs & compilers implement a right-shift of a signed integer
     * as an Arithmetic Shift Right (with sign extension).
     */
#   define U_SIGNED_RIGHT_SHIFT_IS_ARITHMETIC 1
#endif

/** Define this to 1 if your platform supports IEEE 754 floating point,
   to 0 if it does not. */
#ifndef IEEE_754
#   define IEEE_754 1
#endif

/**
 * uintptr_t is an optional part of the standard definitions in stdint.h.
 * The opengroup.org documentation for stdint.h says
 * "On XSI-conformant systems, the intptr_t and uintptr_t types are required;
 * otherwise, they are optional."
 * We assume that when uintptr_t is defined, UINTPTR_MAX is defined as well.
 *
 * Do not use ptrdiff_t since it is signed. size_t is unsigned.
 */
/* TODO: This check fails on some z environments. Filed a ticket #9357 for this. */
#if !defined(__intptr_t_defined) && !defined(UINTPTR_MAX) && (U_PLATFORM != U_PF_OS390)
typedef size_t uintptr_t;
#endif

/*===========================================================================*/
/** @{ Information about POSIX support                                       */
/*===========================================================================*/

#ifdef U_HAVE_NL_LANGINFO_CODESET
    /* Use the predefined value. */
#elif U_PLATFORM_USES_ONLY_WIN32_API || U_PLATFORM == U_PF_ANDROID || U_PLATFORM == U_PF_QNX
#   define U_HAVE_NL_LANGINFO_CODESET 0
#else
#   define U_HAVE_NL_LANGINFO_CODESET 1
#endif

#ifdef U_NL_LANGINFO_CODESET
    /* Use the predefined value. */
#elif !U_HAVE_NL_LANGINFO_CODESET
#   define U_NL_LANGINFO_CODESET -1
#elif U_PLATFORM == U_PF_OS400
   /* not defined */
#else
#   define U_NL_LANGINFO_CODESET CODESET
#endif

#if defined(U_TZSET) || defined(U_HAVE_TZSET)
    /* Use the predefined value. */
#elif U_PLATFORM_USES_ONLY_WIN32_API
    // UWP doesn't support tzset or environment variables for tz
#if U_PLATFORM_HAS_WINUWP_API == 0
#   define U_TZSET _tzset
#endif
#elif U_PLATFORM == U_PF_OS400
   /* not defined */
#else
#   define U_TZSET tzset
#endif

#if defined(U_TIMEZONE) || defined(U_HAVE_TIMEZONE)
    /* Use the predefined value. */
#elif U_PLATFORM == U_PF_ANDROID
#   define U_TIMEZONE timezone
#elif defined(__UCLIBC__)
    // uClibc does not have __timezone or _timezone.
#elif defined(_NEWLIB_VERSION)
#   define U_TIMEZONE _timezone
#elif defined(__GLIBC__)
    // glibc
#   define U_TIMEZONE __timezone
#elif U_PLATFORM_IS_LINUX_BASED
    // not defined
#elif U_PLATFORM_USES_ONLY_WIN32_API
#   define U_TIMEZONE _timezone
#elif U_PLATFORM == U_PF_BSD && !defined(__NetBSD__)
   /* not defined */
#elif U_PLATFORM == U_PF_OS400
   /* not defined */
#elif U_PLATFORM == U_PF_IPHONE
   /* not defined */
#else
#   define U_TIMEZONE timezone
#endif

#if defined(U_TZNAME) || defined(U_HAVE_TZNAME)
    /* Use the predefined value. */
#elif U_PLATFORM_USES_ONLY_WIN32_API
    /* not usable on all windows platforms */
#if U_PLATFORM_HAS_WINUWP_API == 0
#   define U_TZNAME _tzname
#endif
#elif U_PLATFORM == U_PF_OS400
   /* not defined */
#else
#   define U_TZNAME tzname
#endif

#ifdef U_HAVE_MMAP
    /* Use the predefined value. */
#elif U_PLATFORM_USES_ONLY_WIN32_API
#   define U_HAVE_MMAP 0
#else
#   define U_HAVE_MMAP 1
#endif

#ifdef U_HAVE_POPEN
    /* Use the predefined value. */
#elif U_PLATFORM_USES_ONLY_WIN32_API
#   define U_HAVE_POPEN 0
#elif U_PLATFORM == U_PF_OS400
#   define U_HAVE_POPEN 0
#else
#   define U_HAVE_POPEN 1
#endif

/**
 * \def U_HAVE_DIRENT_H
 * Defines whether dirent.h is available.
 * @internal
 */
#ifdef U_HAVE_DIRENT_H
    /* Use the predefined value. */
#elif U_PLATFORM_USES_ONLY_WIN32_API
#   define U_HAVE_DIRENT_H 0
#else
#   define U_HAVE_DIRENT_H 1
#endif

/** @} */

/*===========================================================================*/
/** @{ GCC built in functions for atomic memory operations                   */
/*===========================================================================*/

/**
 * \def U_HAVE_GCC_ATOMICS
 * @internal
 */
#ifdef U_HAVE_GCC_ATOMICS
    /* Use the predefined value. */
#elif U_PLATFORM == U_PF_MINGW
    #define U_HAVE_GCC_ATOMICS 0
#elif U_GCC_MAJOR_MINOR >= 404 || defined(__clang__)
    /* TODO: Intel icc and IBM xlc on AIX also support gcc atomics.  (Intel originated them.)
     *       Add them for these compilers.
     * Note: Clang sets __GNUC__ defines for version 4.2, so misses the 4.4 test here.
     */
#   define U_HAVE_GCC_ATOMICS 1
#else
#   define U_HAVE_GCC_ATOMICS 0
#endif

/** @} */

/**
 * \def U_HAVE_STD_ATOMICS
 * Defines whether to use the C++11 std::atomic functions.
 * If false, ICU will fall back to compiler or platform specific alternatives.
 * Note: support for these fall back options for atomics will be removed in a future version
 *       of ICU, and the use of C++ 11 atomics will be required.
 * @internal
 */
#ifdef U_HAVE_STD_ATOMICS
    /* Use the predefined value. */
#else
#    define U_HAVE_STD_ATOMICS 1
#endif

/**
 *  \def U_HAVE_CLANG_ATOMICS
 *  Defines whether Clang c11 style built-in atomics are available.
 *  These are used in preference to gcc atomics when both are available.
 */
#ifdef U_HAVE_CLANG_ATOMICS
    /* Use the predefined value. */
#elif __has_builtin(__c11_atomic_load) && \
    __has_builtin(__c11_atomic_store) && \
    __has_builtin(__c11_atomic_fetch_add) && \
    __has_builtin(__c11_atomic_fetch_sub)
#    define U_HAVE_CLANG_ATOMICS 1
#else
#    define U_HAVE_CLANG_ATOMICS 0
#endif


/**
 * \def U_HAVE_STD_MUTEX
 * Defines whether to use the C++11 std::mutex functions.
 * If false, ICU will fall back to compiler or platform specific alternatives.
 * std::mutex is preferred, and used by default unless this setting is overridden.
 * Note: support for other options for mutexes will be removed in a future version
 *       of ICU, and the use of std::mutex will be required.
 * @internal
 */
#ifdef U_HAVE_STD_MUTEX
    /* Use the predefined value. */
#else
#    define U_HAVE_STD_MUTEX 1
#endif

/*===========================================================================*/
/** @{ Programs used by ICU code                                             */
/*===========================================================================*/

/**
 * \def U_MAKE_IS_NMAKE
 * Defines whether the "make" program is Windows nmake.
 */
#ifdef U_MAKE_IS_NMAKE
    /* Use the predefined value. */
#elif U_PLATFORM == U_PF_WINDOWS
#   define U_MAKE_IS_NMAKE 1
#else
#   define U_MAKE_IS_NMAKE 0
#endif

/** @} */

/*==========================================================================*/
/* Platform utilities                                                       */
/*==========================================================================*/

/**
 * Platform utilities isolates the platform dependencies of the
 * library.  For each platform which this code is ported to, these
 * functions may have to be re-implemented.
 */

/**
 * Floating point utility to determine if a double is Not a Number (NaN).
 * @internal
 */
U_INTERNAL UBool   U_EXPORT2 uprv_isNaN(double d);
/**
 * Floating point utility to determine if a double has an infinite value.
 * @internal
 */
U_INTERNAL UBool   U_EXPORT2 uprv_isInfinite(double d);
/**
 * Floating point utility to determine if a double has a positive infinite value.
 * @internal
 */
U_INTERNAL UBool   U_EXPORT2 uprv_isPositiveInfinity(double d);
/**
 * Floating point utility to determine if a double has a negative infinite value.
 * @internal
 */
U_INTERNAL UBool   U_EXPORT2 uprv_isNegativeInfinity(double d);
/**
 * Floating point utility that returns a Not a Number (NaN) value.
 * @internal
 */
U_INTERNAL double  U_EXPORT2 uprv_getNaN(void);
/**
 * Floating point utility that returns an infinite value.
 * @internal
 */
U_INTERNAL double  U_EXPORT2 uprv_getInfinity(void);

/**
 * Floating point utility to truncate a double.
 * @internal
 */
U_INTERNAL double  U_EXPORT2 uprv_trunc(double d);
/**
 * Floating point utility to calculate the floor of a double.
 * @internal
 */
U_INTERNAL double  U_EXPORT2 uprv_floor(double d);
/**
 * Floating point utility to calculate the ceiling of a double.
 * @internal
 */
U_INTERNAL double  U_EXPORT2 uprv_ceil(double d);
/**
 * Floating point utility to calculate the absolute value of a
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #23789** (2026-11-28): **split the wallclock longest test in this suite into 3 so the bucket d…**
  *Symptoms*: backport of  https://github.com/arangodb/arangodb/pull/23788

- **Issue #23788** (2026-11-28): **Split the wallclock longest test in this suite into 3 so the bucket distribution can improve**
  *Symptoms*: ### Scope & Purpose  Split test to be able to get a better distributed buckets   - [x] :hankey: Bugfix 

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

### Incident Patch 1: `59393325` (2026-11-28)
**Commit Message**: split the wallclock longest test in this suite into 3 so the bucket distribution can improve (#23788)

**File**: `tests/js/client/shell/large/shell-index-background-nocov.js` (modified, +0/-140)
```diff
@@ -214,73 +214,6 @@ function backgroundIndexSuite() {
       }
     },
 
-    testInsertParallelUnique: function () {
-      let c = require("internal").db._collection(cn);
-      // first lets add some initial documents
-      let x = 0;
-      while (x < 5000) {
-        let docs = []; 
-        for (let i = 0; i < 1000; i++) {
-          docs.push({value: x++});
-        } 
-        c.save(docs);
-      }
-
-      const idxDef = {type: 'persistent', fields: ['value'], unique: true, inBackground: true};
-      // lets insert the rest via tasks
-      for (let i = 1; i < 5; ++i) {
-        if (i === 2) { // create the index in a task
-          let command = `const c = require("internal").db._collection("${cn}"); 
-          let idx = c.ensureIndex(${JSON.stringify(idxDef)});
-          c.save({_key: 'myindex', index: idx});`;
-          clients.push(launchPlainSnippetInBG(command,"UnitTestsIndexCreateIDX" + i));
-        }
-        let command = `const c = require("internal").db._collection("${cn}"); 
-                       let x = ${i} * 5000; 
-                       while (x < ${i + 1} * 5000) {
-                         let docs = []; 
-                         for (let i = 0; i < 1000; i++) {
-                           docs.push({value: x++})
-                         } 
-                         c.save(docs);
-                       }`;
-        clients.push(launchPlainSnippetInBG(command, "UnitTestsIndexInsert" + i));
-      }
-
-      // wait for insertion tasks to complete
-      joinBGShells(IM.options, clients, waitFor, cn);
-      clients = [];
-      
-      // basic checks
-      assertEqual(c.count(), 25001);
-
-      // verify that the index was created
-      let idx = c.document('myindex').index;
-      assertNotUndefined(idx);
-      idxDef.inBackground = false;
-      let cmp = c.ensureIndex(idxDef);
-      assertEqual(cmp.id, idx.id);
-
-      for (let i = 0; i < 25000; i++) {
-        const cursor = db._query("FOR doc IN @@coll FILTER doc.value == @val RETURN 1", 
-                               {'@coll': cn, 'val': i}, {count:true});
-        assertEqual(cursor.count(), 1);
-      }
-
-      let indexes = c.indexes(true);
-      for (let i of indexes) {
-        switch (i.type) {
-          case 'primary':
-            break;
-          case 'persistent':
-            assertEqual(i.selectivityEstimate, 1.0);
-            break;
-          default:
-            fail();
-        }
-      }
-    },
-
     testInsertParallelUniqueConstraintViolation: function () {
       let c = require("internal").db._collection(cn);
       // first lets add some initial documents
@@ -409,79 +342,6 @@ function backgroundIndexSuite() {
       }
     },
 
-    testUpdateParallel: function () {
-      let c = require("internal").db._collection(cn);
-      // first lets add some initial documents
-      let x = 0;
-      while (x < 100000) {
-        let docs = []; 
-        for(let i = 0; i < 1000; i++) {
-          docs.push({_key: "test_" + x, value: x});
-          ++x;
-        } 
-        c.save(docs);
-      }
-      
-      assertEqual(c.count(), 100000);
-
-      // lets update all via tasks
-      for (let i = 0; i < 10; ++i) {
-        if (i === 5) { // create the index in a task
-          let command = `const c = require("internal").db._collection("${cn}"); 
-          c.ensureIndex({type: 'persistent', fields: ['value'], unique: false, inBackground: true});`;
-          clients.push(launchPlainSnippetInBG(command, "UnitTestsIndexCreateIDX" + i));
-        }
-        let command = `const c = require("internal").db._collection("${cn}"); 
-                       if (!c) {
-                         throw new Error('could not find collection');
-                       }
-                       let x = ${i * 10000}; 
-                       while (x < ${(i + 1) * 10000}) {
-                         let updated = false;
-                         const current = x++;
-                         const key = "test_" + current
-                         const doc = {value: current + 100000};
-                         while (!updated) {
-                           try {
-                             const res = c.update(key, doc);
-                             updated = true;
-                           } catch (err) {}
-                         }
-                       }`;
-        clients.push(launchPlainSnippetInBG(command, "UnitTestsIndexUpdate" + i));
-      }
-
-      // wait for insertion tasks to complete
-      joinBGShells(IM.options, clients, waitFor, cn);
-      clients = [];
-      
-      // basic checks
-      assertEqual(c.count(), 100000);
-      // check for new entries via index
-      const newCursor = db._query("FOR doc IN @@coll FILTER doc.value >= @val RETURN 1", 
-                                  {'@coll': cn, 'val': 100000}, {count:true});
-      assertEqual(newCursor.count(), 100000);
-
-      // check for old entries via index
-      const oldCursor = db._query("FOR doc IN @@
```

**File**: `tests/js/client/shell/large/shell-index-background-unique-nocov.js` (added, +124/-0)
```diff
@@ -0,0 +1,124 @@
+/*jshint globalstrict:false, strict:false */
+/*global fail, assertEqual, assertNotEqual, assertTrue, assertFalse, assertNotUndefined, arango */
+
+// //////////////////////////////////////////////////////////////////////////////
+// / DISCLAIMER
+// /
+// / Copyright 2014-2024 ArangoDB GmbH, Cologne, Germany
+// / Copyright 2004-2014 triAGENS GmbH, Cologne, Germany
+// /
+// / Licensed under the Business Source License 1.1 (the "License");
+// / you may not use this file except in compliance with the License.
+// / You may obtain a copy of the License at
+// /
+// /     https://github.com/arangodb/arangodb/blob/devel/LICENSE
+// /
+// / Unless required by applicable law or agreed to in writing, software
+// / distributed under the License is distributed on an "AS IS" BASIS,
+// / WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// / See the License for the specific language governing permissions and
+// / limitations under the License.
+// /
+// / Copyright holder is ArangoDB GmbH, Cologne, Germany
+// /
+// //////////////////////////////////////////////////////////////////////////////
+
+const jsunity = require("jsunity");
+const internal = require("internal");
+const db = internal.db;
+const {
+  launchPlainSnippetInBG,
+  joinBGShells
+} = require('@arangodb/testutils/client-tools').run;
+let IM = global.instanceManager;
+const waitFor = IM.options.isInstrumented ? 150 * 7 : 150;
+
+
+function backgroundIndexUniqueSuite() {
+  'use strict';
+  const cn = "UnitTestsCollectionIdx";
+  let clients = [];
+
+  return {
+
+    setUp : function () {
+      db._drop(cn);
+      db._create(cn);
+    },
+
+    tearDown : function () {
+      db._drop(cn);
+    },
+
+    testInsertParallelUnique: function () {
+      let c = require("internal").db._collection(cn);
+      // first lets add some initial documents
+      let x = 0;
+      while (x < 5000) {
+        let docs = []; 
+        for (let i = 0; i < 1000; i++) {
+          docs.push({value: x++});
+        } 
+        c.save(docs);
+      }
+
+      const idxDef = {type: 'persistent', fields: ['value'], unique: true, inBackground: true};
+      // lets insert the rest via tasks
+      for (let i = 1; i < 5; ++i) {
+        if (i === 2) { // create the index in a task
+          let command = `const c = require("internal").db._collection("${cn}"); 
+          let idx = c.ensureIndex(${JSON.stringify(idxDef)});
+          c.save({_key: 'myindex', index: idx});`;
+          clients.push(launchPlainSnippetInBG(command,"UnitTestsIndexCreateIDX" + i));
+        }
+        let command = `const c = require("internal").db._collection("${cn}"); 
+                       let x = ${i} * 5000; 
+                       while (x < ${i + 1} * 5000) {
+                         let docs = []; 
+                         for (let i = 0; i < 1000; i++) {
+                           docs.push({value: x++})
+                         } 
+                         c.save(docs);
+                       }`;
+        clients.push(launchPlainSnippetInBG(command, "UnitTestsIndexInsert" + i));
+      }
+
+      // wait for insertion tasks to complete
+      joinBGShells(IM.options, clients, waitFor, cn);
+      clients = [];
+      
+      // basic checks
+      assertEqual(c.count(), 25001);
+
+      // verify that the index was created
+      let idx = c.document('myindex').index;
+      assertNotUndefined(idx);
+      idxDef.inBackground = false;
+      let cmp = c.ensureIndex(idxDef);
+      assertEqual(cmp.id, idx.id);
+
+      for (let i = 0; i < 25000; i++) {
+        const cursor = db._query("FOR doc IN @@coll FILTER doc.value == @val RETURN 1", 
+                               {'@coll': cn, 'val': i}, {count:true});
+        assertEqual(cursor.count(), 1);
+      }
+
+      let indexes = c.indexes(true);
+      for (let i of indexes) {
+        switch (i.type) {
+          case 'primary':
+            break;
+          case 'persistent':
+            assertEqual(i.selectivityEstimate, 1.0);
+            break;
+          default:
+            fail();
+        }
+      }
+    },
+  };
+}
+
+jsunity.run(backgroundIndexUniqueSuite);
+
+return jsunity.done();
```

**File**: `tests/js/client/shell/large/shell-index-background-update-nocov.js` (added, +131/-0)
```diff
@@ -0,0 +1,131 @@
+/*jshint globalstrict:false, strict:false */
+/*global fail, assertEqual, assertNotEqual, assertTrue, assertFalse, assertNotUndefined, arango */
+
+// //////////////////////////////////////////////////////////////////////////////
+// / DISCLAIMER
+// /
+// / Copyright 2014-2024 ArangoDB GmbH, Cologne, Germany
+// / Copyright 2004-2014 triAGENS GmbH, Cologne, Germany
+// /
+// / Licensed under the Business Source License 1.1 (the "License");
+// / you may not use this file except in compliance with the License.
+// / You may obtain a copy of the License at
+// /
+// /     https://github.com/arangodb/arangodb/blob/devel/LICENSE
+// /
+// / Unless required by applicable law or agreed to in writing, software
+// / distributed under the License is distributed on an "AS IS" BASIS,
+// / WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// / See the License for the specific language governing permissions and
+// / limitations under the License.
+// /
+// / Copyright holder is ArangoDB GmbH, Cologne, Germany
+// /
+// //////////////////////////////////////////////////////////////////////////////
+
+const jsunity = require("jsunity");
+const internal = require("internal");
+const db = internal.db;
+const { waitForEstimatorSync } = require('@arangodb/test-helper');
+const {
+  launchPlainSnippetInBG,
+  joinBGShells
+} = require('@arangodb/testutils/client-tools').run;
+let IM = global.instanceManager;
+const waitFor = IM.options.isInstrumented ? 150 * 7 : 150;
+
+
+function backgroundIndexUpdateSuite() {
+  'use strict';
+  const cn = "UnitTestsCollectionIdx";
+  let clients = [];
+
+  return {
+
+    setUp : function () {
+      db._drop(cn);
+      db._create(cn);
+    },
+
+    tearDown : function () {
+      db._drop(cn);
+    },
+
+    testUpdateParallel: function () {
+      let c = require("internal").db._collection(cn);
+      // first lets add some initial documents
+      let x = 0;
+      while (x < 100000) {
+        let docs = []; 
+        for(let i = 0; i < 1000; i++) {
+          docs.push({_key: "test_" + x, value: x});
+          ++x;
+        } 
+        c.save(docs);
+      }
+      
+      assertEqual(c.count(), 100000);
+
+      // lets update all via tasks
+      for (let i = 0; i < 10; ++i) {
+        if (i === 5) { // create the index in a task
+          let command = `const c = require("internal").db._collection("${cn}"); 
+          c.ensureIndex({type: 'persistent', fields: ['value'], unique: false, inBackground: true});`;
+          clients.push(launchPlainSnippetInBG(command, "UnitTestsIndexCreateIDX" + i));
+        }
+        let command = `const c = require("internal").db._collection("${cn}"); 
+                       if (!c) {
+                         throw new Error('could not find collection');
+                       }
+                       let x = ${i * 10000}; 
+                       while (x < ${(i + 1) * 10000}) {
+                         let updated = false;
+                         const current = x++;
+                         const key = "test_" + current
+                         const doc = {value: current + 100000};
+                         while (!updated) {
+                           try {
+                             const res = c.update(key, doc);
+                             updated = true;
+                           } catch (err) {}
+                         }
+                       }`;
+        clients.push(launchPlainSnippetInBG(command, "UnitTestsIndexUpdate" + i));
+      }
+
+      // wait for insertion tasks to complete
+      joinBGShells(IM.options, clients, waitFor, cn);
+      clients = [];
+      
+      // basic checks
+      assertEqual(c.count(), 100000);
+      // check for new entries via index
+      const newCursor = db._query("FOR doc IN @@coll FILTER doc.value >= @val RETURN 1", 
+                                  {'@coll': cn, 'val': 100000}, {count:true});
+      assertEqual(newCursor.count(), 100000);
+
+      // check for old entries via index
+      const oldCursor = db._query("FOR doc IN @@coll FILTER doc.value < @val RETURN 1", 
+                                  {'@coll': cn, 'val': 100000}, {count:true});
+      assertEqual(oldCursor.count(), 0);
+
+      waitForEstimatorSync(); // make sure estimates are consistent
+      let indexes = c.indexes(true);
+      for (let i of indexes) {
+        switch (i.type) {
+          case 'primary':
+            break;
+          case 'persistent':
+            assertTrue(Math.abs(i.selectivityEstimate - 1.0) < 0.005, i);
+          break;
+          default:
+            fail();
+        }
+      }
+    },
+  };
+}
+
+jsunity.run(backgroundIndexUpdateSuite);
+
+return jsunity.done();
```

**File**: `tests/tests.yml` (modified, +1/-1)
```diff
@@ -441,7 +441,7 @@
       priority: 500
       type: cluster
       size: large
-      buckets: 5
+      buckets: 4
     args:
       dumpAgencyOnError: true
 - shell_client_transaction:
```

---

### Incident Patch 2: `901e3c77` (2026-11-28)
**Commit Message**: Fix CHANGELOG for 4.0.0+ releases and add release-package-* CMake presets

**File**: `CHANGELOG` (modified, +272/-183)
```diff
@@ -1,5 +1,6 @@
-4.0.0 (XXXX-XX-XX)
-------------------
+4.0.0-devel (XXXX-XX-XX)
+------------------------
+
 * COR-1287: Documents with a missing or malformed vector attribute are now
   rejected while a vector index is ingesting, instead of being accepted and
   making the index build fail. Addresses GitHub issue #23696.
@@ -9,11 +10,11 @@
   that you can write e.g. `RETURN SPLIT(@param, " ")[-1]` in addition to
   `RETURN LAST(SPLIT(@param, " ")) `.
 
-* A MATCH edge with * 1..1 (e.g. -[e:knows * 1..1]-) is now treated as a single edge 
-  The edge variable holds the edge document, path variables contain one edge and one vertex,
-  and undirected self-loops are matched only once. Previously, it was treated as a
-  variable-length traversal, causing the edge variable to hold a path object and undirected
-  self-loops to be matched twice.
+* A MATCH edge with * 1..1 (e.g. -[e:knows * 1..1]-) is now treated as a single
+  edge. The edge variable holds the edge document, path variables contain one
+  edge and one vertex, and undirected self-loops are matched only once.
+  Previously, it was treated as a variable-length traversal, causing the edge
+  variable to hold a path object and undirected self-loops to be matched twice.
 
 * COR-1016: Added query time budgeting to NFA to DFA pattern determinization.
 
@@ -29,100 +30,50 @@
 
 * BTS-2543: Fix memory and file handle leaks in the zip file functions when a
   path access check failed or threw an exception.
-  
-* COR-1299: Prevent --tls.cafile / --tls.keyfile to work with --server.fips-enable.
+
+* COR-1299: Prevent --tls.cafile / --tls.keyfile to work with
+  --server.fips-enable.
 
 * BTS-2480: Fixed LogicalCollection cleanup on errors in openExistingDatabase().
 
 * Rebuilt included rclone v1.75.1 with go1.26.11 and non-vulnerable
   dependencies.
 
-* Updated ArangoDB Starter to v0.20.0-preview-22.
-
-* BTS-2098: Fix arangorestore failing with "duplicate value for `id` or
-  `name`" when restoring a dump that contains arangosearch views into a single
-  server. The view links could get the same id as an index from the dump.
-  arangorestore now also reports the first failed collection job instead of a
-  follow-up error from creating search-alias views.
-
-* Fixed a data race in the bundled ICU 64 library when several threads ran their
-  first AQL string search (e.g. `CONTAINS`) concurrently.
-
 * COR-1197: Added FIPS 140-3 support. A server built with `USE_FIPS` loads the
   OpenSSL FIPS provider when started with `--server.fips-enable true` and then
   uses only FIPS-approved cryptography. A nightly `arangodb/core-fips-preview`
   Docker image is provided. Docker images are now based on Ubuntu 26.04 instead
   of Alpine.
 
-* Patch FAISS v1.16.0 with alubsan fix.
-
-* COR-1276: Fix a cluster crash for vector search queries that filter on or return only
-  the vector attribute of a vector index without `storedValues`.
-
-* COR-1088: Removing MD5 as password hash for Users, SHA256 is default for many years now.
-  SHA1 and SHA224 will lead to a warning and will be deleted in some future release.
+* COR-1088: Removing MD5 as password hash for Users, SHA256 is default for many
+  years now. SHA1 and SHA224 will lead to a warning and will be deleted in some
+  future release.
 
-* BTS-2450: Remove exhausted neighbour cursors, fixes a memory leak in traversal queries
+* BTS-2450: Remove exhausted neighbour cursors, fixes a memory leak in traversal
+  queries.
 
 * Updated compilers to clang-22.1.8 (previously clang-19.1.7) and to g++-14
   (previously g++-13).
 
-* Update libunwind from 1.7.2 to 1.8.3.
-
-* COR-1263 / github issue #23383:
-  - Fixed the extra counting issue in NGRAM_MATCH
-  - Added unit tests
+* COR-367: Update libunwind from 1.7.2 to 1.8.3.
 
 * Creating a collection via `POST /_api/collection` no longer silently corrects
   invalid request bodies. Such requests are now rejected with HTTP 400 instead
   of being accepted with a deprecation warning. This affects, for example,
-  unknown attributes, `null` attribute values, `type` given as a string or as an unknown number,
-  attributes of the wrong type, `replicationFactor: 0` (use `"satellite"`), and
-  cluster attributes that were ignored before, such as `numberOfShards` together
-  with `distributeShardsLike`, or `writeConcern` on a single server.
-
-* Updated FAISS to v1.16.0.
-
-* COR-1259, BTS-2196: Fix silent out-of-sync shards if a query is aborted and
-  the leader had intermediate commits while the follower didn't.
-
-* COR-1177: Fix AQL REPEAT() separators bypassing the 16MB output limit, and
-  REPEAT() with an empty value and no separator taking time proportional to
-  the repetition count.
-
-* COR-1179: Fix AQL SUBSTRING_BYTES() reading past the end of the string when
-  extending left from the end, which could return extra characters.
+  unknown attributes, `null` attribute values, `type` given as a string or as an
+  unknown number, attributes of the wrong type, `replica
```

**File**: `CMakePresets.json` (modified, +75/-2)
```diff
@@ -308,7 +308,7 @@
     },
     {
       "hidden": true,
-      "name": "nightly-package-base",
+      "name": "package-base",
       "binaryDir": "${sourceDir}/build-presets/${presetName}",
       "inherits": [
         "common-base",
@@ -318,13 +318,32 @@
         "CMAKE_INSTALL_PREFIX": "/",
         "USE_MINIMAL_DEBUGINFO": "On",
         "USE_STRICT_OPENSSL_VERSION": "On",
-        "BUILD_REPO_INFO": "nightly",
         "CMAKE_C_FLAGS": "-fno-stack-protector",
         "CMAKE_CXX_FLAGS": "-fno-stack-protector",
         "CMAKE_EXE_LINKER_FLAGS": "-Wl,--build-id=sha1 -fno-stack-protector -fuse-ld=lld -fopenmp=libomp -L/opt/omp -llapack -lgfortran",
         "CMAKE_SHARED_LINKER_FLAGS": "-fuse-ld=lld"
       }
     },
+    {
+      "hidden": true,
+      "name": "nightly-package-base",
+      "inherits": [
+        "package-base"
+      ],
+      "cacheVariables": {
+        "BUILD_REPO_INFO": "nightly"
+      }
+    },
+    {
+      "hidden": true,
+      "name": "release-package-base",
+      "inherits": [
+        "package-base"
+      ],
+      "cacheVariables": {
+        "BUILD_REPO_INFO": "release"
+      }
+    },
     {
       "name": "nightly-package-x64",
       "inherits": [
@@ -363,6 +382,44 @@
       },
       "displayName": "Nightly FIPS build (dynamic glibc, Enterprise, ARM64)"
     },
+    {
+      "name": "release-package-x64",
+      "inherits": [
+        "release-package-base",
+        "x64"
+      ],
+      "displayName": "Release package build (static release, Enterprise, x64)"
+    },
+    {
+      "name": "release-package-arm64",
+      "inherits": [
+        "release-package-base",
+        "arm64"
+      ],
+      "displayName": "Release package build (static release, Enterprise, ARM64)"
+    },
+    {
+      "name": "release-package-x64-fips",
+      "inherits": [
+        "fips",
+        "release-package-x64"
+      ],
+      "cacheVariables": {
+        "CMAKE_EXE_LINKER_FLAGS": "-Wl,--build-id=sha1 -fno-stack-protector -fuse-ld=lld"
+      },
+      "displayName": "Release FIPS build (dynamic glibc, Enterprise, x64)"
+    },
+    {
+      "name": "release-package-arm64-fips",
+      "inherits": [
+        "fips",
+        "release-package-arm64"
+      ],
+      "cacheVariables": {
+        "CMAKE_EXE_LINKER_FLAGS": "-Wl,--build-id=sha1 -fno-stack-protector -fuse-ld=lld"
+      },
+      "displayName": "Release FIPS build (dynamic glibc, Enterprise, ARM64)"
+    },
     {
       "hidden": true,
       "name": "developer-base",
@@ -516,6 +573,22 @@
       "name": "nightly-package-arm64-fips",
       "configurePreset": "nightly-package-arm64-fips"
     },
+    {
+      "name": "release-package-x64",
+      "configurePreset": "release-package-x64"
+    },
+    {
+      "name": "release-package-arm64",
+      "configurePreset": "release-package-arm64"
+    },
+    {
+      "name": "release-package-x64-fips",
+      "configurePreset": "release-package-x64-fips"
+    },
+    {
+      "name": "release-package-arm64-fips",
+      "configurePreset": "release-package-arm64-fips"
+    },
     {
       "name": "developer-x64",
       "configurePreset": "developer-x64"
```

#### Recent Merged Pull Requests:
- **PR #23789** (2026-11-28): split the wallclock longest test in this suite into 3 so the bucket d… (@dothebart)
- **PR #23788** (2026-11-28): Split the wallclock longest test in this suite into 3 so the bucket distribution can improve (@dothebart)
- **PR #23786** (2026-11-27): Fix changelog (@jbajic)
- **PR #23781** (2026-11-26): Bug fix 3.12/adjust bucket count (@dothebart)
- **PR #23778** (2026-11-26): adjust bucket counts to the reality (@dothebart)
- **PR #23771** (2026-11-28): Rename OpenAPI files to `openapi-{v0|v1|experimental}.json` (@Simran-B)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
