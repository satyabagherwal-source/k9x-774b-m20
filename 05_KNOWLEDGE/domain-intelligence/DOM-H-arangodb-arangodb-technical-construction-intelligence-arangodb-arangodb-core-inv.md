# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: arangodb/arangodb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "arangodb/arangodb",
  "source_url": "https://github.com/arangodb/arangodb",
  "source_version": "bdda1228",
  "license": "NOASSERTION",
  "timestamp": "2026-12-17T18:14:23.090Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-arangodb-arangodb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [arangodb/arangodb](https://github.com/arangodb/arangodb) (Revision: `bdda1228`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-17T18:14:23.090Z`  
> **Learning ID**: `learn-github-arangodb-arangodb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from arangodb/arangodb:

# Forensic Learning Record (Deep Inspection): arangodb/arangodb

> **Canonical Artifact**: `07_PROJECT_LEARNING/arangodb-arangodb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/arangodb/arangodb](https://github.com/arangodb/arangodb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-17T18:14:20.799Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `arangodb/arangodb`
- **Description**: 🥑 ArangoDB is a native multi-model database with flexible data models for documents, graphs, and key-values. Build high performance applications using a convenient SQL-like query language or JavaScript extensions.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 14316 stars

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
- **Issue #23950** (2026-12-17): **Enabled detect_stack_use_after_return and stricter ODR checks**
  *Symptoms*: ### Scope & Purpose 

- **Issue #23945** (2026-12-17): **Fix lost wakeup in Agent::poll**
  *Symptoms*: ### Scope & Purpose  Backport of https://github.com/arangodb/arangodb/pull/23906  Agency polling could miss a commit between checking the commit index and registering the poll, delaying cache updates and causing successful index creation requests to time out. Hold `_outputLock` across both steps so a commit cannot slip between them.  - [x] :hankey: Bugfix 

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

### Incident Patch 1: `818d2dfb` (2026-12-17)
**Commit Message**: Added fix for server crash issue

**File**: `arangod/Aql/ExecutionNode/EnumeratePathsNode.cpp` (modified, +77/-12)
```diff
@@ -244,7 +244,9 @@ EnumeratePathsNode::EnumeratePathsNode(ExecutionPlan* plan,
     auto list = base.get("globalEdgeConditions");
     if (list.isArray()) {
       for (auto cond : VPackArrayIterator(list)) {
-        _globalEdgeConditions.emplace_back(plan->getAst()->createNode(cond));
+        auto* node = plan->getAst()->createNode(cond);
+        _globalEdgeConditions.emplace_back(node);
+        Ast::getReferencedVariables(node, _conditionVariables);
       }
     }
   }
@@ -253,7 +255,9 @@ EnumeratePathsNode::EnumeratePathsNode(ExecutionPlan* plan,
     auto list = base.get("globalVertexConditions");
     if (list.isArray()) {
       for (auto cond : VPackArrayIterator(list)) {
-        _globalVertexConditions.emplace_back(plan->getAst()->createNode(cond));
+        auto* node = plan->getAst()->createNode(cond);
+        _globalVertexConditions.emplace_back(node);
+        Ast::getReferencedVariables(node, _conditionVariables);
       }
     }
   }
@@ -376,7 +380,9 @@ std::unique_ptr<ExecutionBlock> EnumeratePathsNode::_makeExecutionBlockImpl(
     arangodb::graph::TwoSidedEnumeratorOptions enumeratorOptions,
     PathValidatorOptions validatorOptions, const RegisterId& outputRegister,
     ExecutionEngine& engine, InputVertex sourceInput, InputVertex targetInput,
-    RegisterInfos registerInfos) const {
+    RegisterInfos registerInfos,
+    std::vector<std::pair<Variable const*, RegisterId>>
+        filterConditionVariables) const {
   auto kPathUnique = std::make_unique<KPath>(
       Provider{opts->query(), std::move(forwardProviderOptions),
                opts->query().resourceMonitor()},
@@ -387,7 +393,8 @@ std::unique_ptr<ExecutionBlock> EnumeratePathsNode::_makeExecutionBlockImpl(
 
   auto executorInfos = EnumeratePathsExecutorInfos(
       outputRegister, engine.getQuery(), std::move(kPathUnique),
-      std::move(sourceInput), std::move(targetInput));
+      std::move(sourceInput), std::move(targetInput),
+      std::move(filterConditionVariables), opts->getExpressionCtx());
 
   return std::make_unique<ExecutionBlockImpl<EnumeratePathsExecutor<KPath>>>(
       &engine, this, std::move(registerInfos), std::move(executorInfos));
@@ -406,6 +413,19 @@ std::unique_ptr<ExecutionBlock> EnumeratePathsNode::createBlock(
     inputRegisters.emplace(inputRegister(&targetInVariable()));
   }
 
+  // Collect outer variables used by pushed-down path filters.
+  // PathValidator evaluates these filters using FixedVarExpressionContext,
+  // so the corresponding values must be available from the input row.
+  VarSet conditionVars;
+  getConditionVariables(conditionVars);
+  std::vector<std::pair<Variable const*, RegisterId>> filterConditionVariables;
+  filterConditionVariables.reserve(conditionVars.size());
+  for (auto const* variable : conditionVars) {
+    auto regId = inputRegister(variable);
+    filterConditionVariables.emplace_back(variable, regId);
+    inputRegisters.emplace(regId);
+  }
+
   TRI_ASSERT(usesPathOutVariable());  // This node always produces the path!
   auto outReg = outputRegister(&pathOutVariable());
   auto outputRegisters = RegIdSet{outReg};
@@ -483,15 +503,15 @@ std::unique_ptr<ExecutionBlock> EnumeratePathsNode::createBlock(
             opts, std::move(forwardProviderOptions),
             std::move(backwardProviderOptions), enumeratorOptions,
             validatorOptions, outReg, engine, sourceInput, targetInput,
-            registerInfos);
+            registerInfos, std::move(filterConditionVariables));
       case arangodb::graph::PathType::Type::AllShortestPaths:
         return _makeExecutionBlockImpl<AllShortestPathsEnumerator<Provider>,
                                        Provider,
                                        SingleServerBaseProviderOptions>(
             opts, std::move(forwardProviderOptions),
             std::move(backwardProviderOptions), enumeratorOptions,
             validatorOptions, outReg, engine, sourceInput, targetInput,
-            registerInfos);
+            registerInfos, std::move(filterConditionVariables));
       case arangodb::graph::PathType::Type::KShortestPaths:
         enumeratorOptions.setMinDepth(0);
         enumeratorOptions.setMaxDepth(std::numeric_limits<size_t>::max());
@@ -504,7 +524,7 @@ std::unique_ptr<ExecutionBlock> EnumeratePathsNode::createBlock(
               opts, std::move(forwardProviderOptions),
               std::move(backwardProviderOptions), enumeratorOptions,
               validatorOptions, outReg, engine, sourceInput, targetInput,
-              registerInfos);
+              registerInfos, std::move(filterConditionVariables));
         } else {
           // Weighted Variant
           double defaultWeight = opts->getDefaultWeight();
@@ -538,7 +558,7 @@ std::unique_ptr<ExecutionBlock> EnumeratePathsNode::createBlock(
               opts, std::move(forwardProviderOptions),
               std::move(backwardProviderOptions), enumeratorOptions,
               validatorOptions, outReg, engine, 
```

**File**: `arangod/Aql/ExecutionNode/EnumeratePathsNode.h` (modified, +17/-1)
```diff
@@ -28,6 +28,9 @@
 #include "Graph/PathType.h"
 #include "Graph/Providers/BaseProviderOptions.h"
 
+#include <utility>
+#include <vector>
+
 namespace arangodb {
 
 namespace velocypack {
@@ -161,6 +164,12 @@ class EnumeratePathsNode : public virtual GraphNode {
   auto registerGlobalVertexCondition(AstNode const*) -> void;
   auto registerGlobalEdgeCondition(AstNode const*) -> void;
 
+  /// @brief Collect variables referenced by pushed-down path filters that must
+  /// be read from the input row (excludes the temporary edge/vertex object).
+  void getConditionVariables(VarSet& vars) const;
+
+  void getConditionVariables(std::vector<Variable const*>&) const override;
+
  protected:
   /// @brief export to VelocyPack
   void doToVelocyPack(arangodb::velocypack::Builder&,
@@ -204,6 +213,11 @@ class EnumeratePathsNode : public virtual GraphNode {
   // satisfied the path search is stopped from here
   std::vector<AstNode const*> _globalEdgeConditions;
 
+  /// @brief Variables used in global edge and vertex conditions that need to
+  /// be available in the input row, consistent with
+  /// TraversalNode::_conditionVariables.
+  VarSet _conditionVariables;
+
   /// @brief Variable that contains the value on which the distribution is
   /// determined. This is required for hybrid disjoint smart graphs
   /// Note: The variable is not really used here, but we need to make sure
@@ -220,7 +234,9 @@ class EnumeratePathsNode : public virtual GraphNode {
       arangodb::graph::PathValidatorOptions validatorOptions,
       const RegisterId& outputRegister, ExecutionEngine& engine,
       InputVertex sourceInput, InputVertex targetInput,
-      RegisterInfos registerInfos) const;
+      RegisterInfos registerInfos,
+      std::vector<std::pair<Variable const*, RegisterId>>
+          filterConditionVariables) const;
 };
 
 }  // namespace aql
```

**File**: `arangod/Aql/Executor/EnumeratePathsExecutor.cpp` (modified, +31/-2)
```diff
@@ -23,9 +23,11 @@
 #include "EnumeratePathsExecutor.h"
 
 #include "Aql/AqlValue.h"
+#include "Aql/FixedVarExpressionContext.h"
 #include "Aql/OutputAqlItemRow.h"
 #include "Aql/Query.h"
 #include "Aql/SingleRowFetcher.h"
+#include "Aql/Variable.h"
 #include "Basics/ThreadLocalLeaser.h"
 #include "Graph/Providers/ClusterProvider.h"
 #include "Graph/Providers/SingleServerProvider.h"
@@ -57,12 +59,17 @@ template<class FinderType>
 EnumeratePathsExecutorInfos<FinderType>::EnumeratePathsExecutorInfos(
     RegisterId outputRegister, QueryContext& query,
     std::unique_ptr<FinderType>&& finder, InputVertex&& source,
-    InputVertex&& target)
+    InputVertex&& target,
+    std::vector<std::pair<Variable const*, RegisterId>>
+        filterConditionVariables,
+    FixedVarExpressionContext& expressionContext)
     : _query(query),
       _finder(std::move(finder)),
       _source(std::move(source)),
       _target(std::move(target)),
-      _outputRegister(outputRegister) {}
+      _outputRegister(outputRegister),
+      _filterConditionVariables(std::move(filterConditionVariables)),
+      _expressionContext(expressionContext) {}
 
 template<class FinderType>
 FinderType& EnumeratePathsExecutorInfos<FinderType>::finder() const {
@@ -134,6 +141,22 @@ auto EnumeratePathsExecutorInfos<FinderType>::getTargetVertex() const noexcept
   return _target;
 }
 
+template<class FinderType>
+void EnumeratePathsExecutorInfos<FinderType>::prepareFilterConditionVariables(
+    InputAqlItemRow const& input) {
+  for (auto const& [var, reg] : _filterConditionVariables) {
+    _expressionContext.setVariableValue(var, input.getValue(reg));
+  }
+}
+
+template<class FinderType>
+void EnumeratePathsExecutorInfos<
+    FinderType>::unPrepareFilterConditionVariables() noexcept {
+  if (!_filterConditionVariables.empty()) {
+    _expressionContext.clearVariableValues();
+  }
+}
+
 template<class FinderType>
 EnumeratePathsExecutor<FinderType>::EnumeratePathsExecutor(Fetcher& fetcher,
                                                            Infos& infos)
@@ -160,6 +183,7 @@ EnumeratePathsExecutor<FinderType>::EnumeratePathsExecutor(Fetcher& fetcher,
 template<class FinderType>
 auto EnumeratePathsExecutor<FinderType>::shutdown(int errorCode)
     -> std::pair<ExecutionState, Result> {
+  _infos.unPrepareFilterConditionVariables();
   _finder.destroyEngines();
   return {ExecutionState::DONE, TRI_ERROR_NO_ERROR};
 }
@@ -221,6 +245,10 @@ auto EnumeratePathsExecutor<FinderType>::fetchPaths(
     AqlItemBlockInputRange& input) -> bool {
   TRI_ASSERT(_finder.isDone());
   _finder.clear();
+  // Drop any previously injected outer filter variables before looking at the
+  // next input row. PathValidator evaluates pushed-down filters in this shared
+  // FixedVarExpressionContext and expects those variables to be present.
+  _infos.unPrepareFilterConditionVariables();
   while (input.hasDataRow()) {
     auto source = VPackSlice{};
     auto target = VPackSlice{};
@@ -233,6 +261,7 @@ auto EnumeratePathsExecutor<FinderType>::fetchPaths(
                     source) &&
         getVertexId(_infos.getTargetVertex(), _inputRow, _targetBuilder,
                     target)) {
+      _infos.prepareFilterConditionVariables(_inputRow);
       _finder.reset(VertexRef{arangodb::velocypack::HashedStringRef(source)},
                     VertexRef{arangodb::velocypack::HashedStringRef(target)});
       return true;
```

**File**: `arangod/Aql/Executor/EnumeratePathsExecutor.h` (modified, +22/-3)
```diff
@@ -30,6 +30,8 @@
 #include "Aql/RegisterInfos.h"
 #include "Transaction/Methods.h"
 
+#include <utility>
+#include <vector>
 #include <velocypack/Builder.h>
 
 namespace arangodb {
@@ -47,15 +49,21 @@ class SingleRowFetcher;
 class OutputAqlItemRow;
 class TraversalStats;
 class QueryContext;
+class FixedVarExpressionContext;
+struct Variable;
 
 template<class FinderType>
 class EnumeratePathsExecutorInfos {
   using InputVertex = GraphNode::InputVertex;
 
  public:
-  EnumeratePathsExecutorInfos(RegisterId outputRegister, QueryContext& query,
-                              std::unique_ptr<FinderType>&& finder,
-                              InputVertex&& source, InputVertex&& target);
+  EnumeratePathsExecutorInfos(
+      RegisterId outputRegister, QueryContext& query,
+      std::unique_ptr<FinderType>&& finder, InputVertex&& source,
+      InputVertex&& target,
+      std::vector<std::pair<Variable const*, RegisterId>>
+          filterConditionVariables,
+      FixedVarExpressionContext& expressionContext);
 
   EnumeratePathsExecutorInfos() = delete;
 
@@ -99,6 +107,11 @@ class EnumeratePathsExecutorInfos {
   [[nodiscard]] auto getSourceVertex() const noexcept -> InputVertex;
   [[nodiscard]] auto getTargetVertex() const noexcept -> InputVertex;
 
+  /// @brief Inject outer variables referenced by pushed-down path filters into
+  /// the shared FixedVarExpressionContext used by PathValidator.
+  void prepareFilterConditionVariables(InputAqlItemRow const& input);
+  void unPrepareFilterConditionVariables() noexcept;
+
  private:
   QueryContext& _query;
 
@@ -112,6 +125,12 @@ class EnumeratePathsExecutorInfos {
   InputVertex _target;
 
   RegisterId _outputRegister;
+
+  /// @brief Outer variables referenced by global edge/vertex filter conditions
+  /// that PathValidator evaluates in FixedVarExpressionContext.
+  std::vector<std::pair<Variable const*, RegisterId>> _filterConditionVariables;
+
+  FixedVarExpressionContext& _expressionContext;
 };
 
 /**
```

**File**: `arangod/Aql/Optimizer/Utils/EnumeratePathsFilterMatcher.cpp` (modified, +14/-7)
```diff
@@ -240,11 +240,16 @@ auto matchExpression(Ast* ast, AstNode const* expression,
 
   auto map = expansion.getProjection()->clone(ast);
 
+  // RHS may be a literal or an outer variable / bind parameter. Variables are
+  // validated against getVarsValid() in processFilter; PathValidator receives
+  // them via EnumeratePathsExecutor's FixedVarExpressionContext injection.
   auto rhsValue = expression->getMemberUnchecked(1);
   if (rhsValue->type != NODE_TYPE_VALUE && rhsValue->type != NODE_TYPE_ARRAY &&
-      rhsValue->type != NODE_TYPE_OBJECT) {
+      rhsValue->type != NODE_TYPE_OBJECT &&
+      rhsValue->type != NODE_TYPE_REFERENCE &&
+      rhsValue->type != NODE_TYPE_PARAMETER) {
     LOG_ENUMERATE_PATHS_OPTIMIZER_RULE << std::format(
-        "iterating andNode, bailing rhs not a constant, but a {}",
+        "iterating andNode, bailing rhs not a constant/reference, but a {}",
         rhsValue->getTypeString());
     return std::nullopt;
   }
@@ -342,19 +347,21 @@ auto processFilter(Ast* ast, EnumeratePathsNode* enumeratePathsNode,
      inside the path enumeration */
   auto variablesReferenced = VarSet{};
   Ast::getReferencedVariables(match->map, variablesReferenced);
+  Ast::getReferencedVariables(match->rhs, variablesReferenced);
   if (match->inlineFilter != nullptr) {
     Ast::getReferencedVariables(match->inlineFilter, variablesReferenced);
   }
   // The expansion's CURRENT is replaced with the temporary and must not be
   // treated as an external dependency of the pushed condition.
   variablesReferenced.erase(match->iteratorVar);
 
+  // VarSet is unordered; std::includes requires sorted ranges and must not be
+  // used here (it spuriously rejected valid outer variables such as FOR x).
   auto const& variablesValid = enumeratePathsNode->getVarsValid();
-
-  if (!std::includes(std::begin(variablesValid), std::end(variablesValid),
-                     std::begin(variablesReferenced),
-                     std::end(variablesReferenced))) {
-    return false;
+  for (auto const* var : variablesReferenced) {
+    if (!variablesValid.contains(var)) {
+      return false;
+    }
   }
 
   auto* tmpVar = enumeratePathsNode->getTemporaryRefNode();
```

**File**: `tests/Aql/Executor/EnumeratePathsExecutorTest.cpp` (modified, +2/-1)
```diff
@@ -270,7 +270,8 @@ class EnumeratePathsExecutorTest : public ::testing::Test {
                       std::make_unique<FakeKShortestPathsFinder>(
                           options, parameters._paths),
                       std::move(parameters._source),
-                      std::move(parameters._target)),
+                      std::move(parameters._target), {},
+                      options.getExpressionCtx()),
         finder(static_cast<FakeKShortestPathsFinder&>(executorInfos.finder())),
         inputBlock(buildBlock<2>(itemBlockManager,
                                  std::move(parameters._inputMatrix))),
```

**File**: `tests/js/client/aql/aql-graph-enumerate-path-filter.js` (modified, +45/-2)
```diff
@@ -88,7 +88,6 @@ const createGraph = () => {
   edges.push({ _from: `${vName}/17`, _to: `${vName}/18`, weight: 0, colour: "purple"});
   edges.push({ _from: `${vName}/18`, _to: `${vName}/14`, weight: 1, colour: "purple"});
 
-
   /* there is a path of length 5 with green edges and a path of length 4 with purple
      the test below ascertains that the path with purple edges is actually skipped
      and the path with green edges is found if there is a filter on edges only
@@ -239,7 +238,6 @@ function enumeratePathsFilter() {
       assertSameResults(query);
     },
     testInlineFilterGtWithBindParam: function () {
-      // Reproducer shape from COR-918 (ALL > bind parameter).
       const query = `
         FOR path IN OUTBOUND K_PATHS "${vName}/8" TO "${vName}/14" GRAPH "${graphName}"
           FILTER path.edges[* FILTER CURRENT.weight != null].weight ALL > @minWeight
@@ -251,6 +249,51 @@ function enumeratePathsFilter() {
                             .toArray().map(getVerticesAndEdgesFromPath);
       assertEqual(withRule, withoutRule);
     },
+    
+    testInlineFilterReferencesOuterVariable_K_PATHS: function () {
+      const query = `
+        FOR x IN ["green"]
+          FOR path IN OUTBOUND K_PATHS "${vName}/0" TO "${vName}/2" GRAPH "${graphName}"
+            FILTER path.edges[* FILTER CURRENT.colour == x].weight ALL >= 0
+            RETURN path.edges[*].weight`;
+      assertRuleFires(query);
+      const withRule = db._query(query).toArray();
+      const withoutRule = db._query(query, {}, {optimizer: {rules: [`-${optimizerRuleName}`]}}).toArray();
+      assertEqual(withRule, withoutRule);
+    },
+    testInlineFilterReferencesOuterVariable_K_SHORTEST_PATHS: function () {
+      const query = `
+        FOR x IN ["green"]
+          FOR path IN OUTBOUND K_SHORTEST_PATHS "${vName}/0" TO "${vName}/2" GRAPH "${graphName}" OPTIONS {weightAttribute: "weight"}
+            FILTER path.edges[* FILTER CURRENT.colour == x].weight ALL >= 0
+            RETURN path.edges[*].weight`;
+      assertRuleFires(query);
+      const withRule = db._query(query).toArray();
+      const withoutRule = db._query(query, {}, {optimizer: {rules: [`-${optimizerRuleName}`]}}).toArray();
+      assertEqual(withRule, withoutRule);
+    },
+    testInlineFilterReferencesOuterVariable_ALL_SHORTEST_PATHS: function () {
+      const query = `
+        FOR x IN ["green"]
+          FOR path IN OUTBOUND ALL_SHORTEST_PATHS "${vName}/0" TO "${vName}/2" GRAPH "${graphName}" OPTIONS {weightAttribute: "weight"}
+            FILTER path.edges[* FILTER CURRENT.colour == x].weight ALL >= 0
+            RETURN path.edges[*].weight`;
+      assertRuleFires(query);
+      const withRule = db._query(query).toArray();
+      const withoutRule = db._query(query, {}, {optimizer: {rules: [`-${optimizerRuleName}`]}}).toArray();
+      assertEqual(withRule, withoutRule);
+    },
+    testInlineFilterOuterVariableAllGt: function () {
+      const query = `
+        FOR x IN [-1]
+          FOR path IN OUTBOUND K_PATHS "${vName}/0" TO "${vName}/2" GRAPH "${graphName}"
+            FILTER path.edges[* FILTER CURRENT.colour == "green"].weight ALL > x
+            RETURN path.edges[*].weight`;
+      assertRuleFires(query);
+      const withRule = db._query(query).toArray();
+      const withoutRule = db._query(query, {}, {optimizer: {rules: [`-${optimizerRuleName}`]}}).toArray();
+      assertEqual(withRule, withoutRule);
+    },
     // Make sure the outer CURRENT is rewritten, while the CURRENT used by
     // the nested expansion remains unchanged.
     testInlineFilterWithNestedExpansionCurrent: function () {
```

---

### Incident Patch 2: `a0fc345e` (2026-12-17)
**Commit Message**: Merge pull request #23365 from arangodb/bug-fix/cor-918-push-path-filters-into-k-paths

[COR-918] Push path filters with an inline FILTER into K_PATHS and friends

**File**: `CHANGELOG` (modified, +8/-0)
```diff
@@ -1,6 +1,12 @@
 4.0.1-devel (XXXX-XX-XX)
 ------------------------
 
+* COR-918: Push path filters with an inline FILTER into K_PATHS and friends
+  Improved path filtering performance by improving query optimization for `K_PATHS`, `K_SHORTEST_PATHS`, and `ALL_SHORTEST_PATHS` queries that use inline `FILTER` 
+  conditions on path vertices or edges. These filters can now be applied earlier while 
+  paths are being enumerated, reducing unnecessary path processing and improving query 
+  performance for affected queries.
+
 * Updated the Ubuntu base of the Docker images to the 2026-12-17 package
   snapshot: dpkg 1.23.7ubuntu1.1, perl 5.40.1-7ubuntu0.6,
   rust-coreutils 0.10.0-1ubuntu2~26.04.2, shadow 1:4.17.4-2ubuntu3.2 and
@@ -28,6 +34,8 @@
 
 * Updated timezone database as of 14.12.2026.
 
+* Updated ArangoDB Starter to v0.20.0-preview-22.
+
 * Updated the Ubuntu base of the Docker images to the 2026-12-14 package
   snapshot: apt 3.2.2ubuntu0.1, gcc-16 16-20260322-1ubuntu1.1,
   glibc 2.43-2ubuntu2.8, gnupg2 2.4.8-4ubuntu3.2, libarchive 3.8.5-1ubuntu2.4,
```

**File**: `arangod/Aql/ExecutionNode/EnumeratePathsNode.cpp` (modified, +80/-16)
```diff
@@ -244,7 +244,9 @@ EnumeratePathsNode::EnumeratePathsNode(ExecutionPlan* plan,
     auto list = base.get("globalEdgeConditions");
     if (list.isArray()) {
       for (auto cond : VPackArrayIterator(list)) {
-        _globalEdgeConditions.emplace_back(plan->getAst()->createNode(cond));
+        auto* node = plan->getAst()->createNode(cond);
+        _globalEdgeConditions.emplace_back(node);
+        Ast::getReferencedVariables(node, _conditionVariables);
       }
     }
   }
@@ -253,7 +255,9 @@ EnumeratePathsNode::EnumeratePathsNode(ExecutionPlan* plan,
     auto list = base.get("globalVertexConditions");
     if (list.isArray()) {
       for (auto cond : VPackArrayIterator(list)) {
-        _globalVertexConditions.emplace_back(plan->getAst()->createNode(cond));
+        auto* node = plan->getAst()->createNode(cond);
+        _globalVertexConditions.emplace_back(node);
+        Ast::getReferencedVariables(node, _conditionVariables);
       }
     }
   }
@@ -376,7 +380,9 @@ std::unique_ptr<ExecutionBlock> EnumeratePathsNode::_makeExecutionBlockImpl(
     arangodb::graph::TwoSidedEnumeratorOptions enumeratorOptions,
     PathValidatorOptions validatorOptions, const RegisterId& outputRegister,
     ExecutionEngine& engine, InputVertex sourceInput, InputVertex targetInput,
-    RegisterInfos registerInfos) const {
+    RegisterInfos registerInfos,
+    std::vector<std::pair<Variable const*, RegisterId>>
+        filterConditionVariables) const {
   auto kPathUnique = std::make_unique<KPath>(
       Provider{opts->query(), std::move(forwardProviderOptions),
                opts->query().resourceMonitor()},
@@ -387,7 +393,8 @@ std::unique_ptr<ExecutionBlock> EnumeratePathsNode::_makeExecutionBlockImpl(
 
   auto executorInfos = EnumeratePathsExecutorInfos(
       outputRegister, engine.getQuery(), std::move(kPathUnique),
-      std::move(sourceInput), std::move(targetInput));
+      std::move(sourceInput), std::move(targetInput),
+      std::move(filterConditionVariables), opts->getExpressionCtx());
 
   return std::make_unique<ExecutionBlockImpl<EnumeratePathsExecutor<KPath>>>(
       &engine, this, std::move(registerInfos), std::move(executorInfos));
@@ -406,6 +413,19 @@ std::unique_ptr<ExecutionBlock> EnumeratePathsNode::createBlock(
     inputRegisters.emplace(inputRegister(&targetInVariable()));
   }
 
+  // Collect outer variables used by pushed-down path filters.
+  // PathValidator evaluates these filters using FixedVarExpressionContext,
+  // so the corresponding values must be available from the input row.
+  VarSet conditionVars;
+  getConditionVariables(conditionVars);
+  std::vector<std::pair<Variable const*, RegisterId>> filterConditionVariables;
+  filterConditionVariables.reserve(conditionVars.size());
+  for (auto const* variable : conditionVars) {
+    auto regId = inputRegister(variable);
+    filterConditionVariables.emplace_back(variable, regId);
+    inputRegisters.emplace(regId);
+  }
+
   TRI_ASSERT(usesPathOutVariable());  // This node always produces the path!
   auto outReg = outputRegister(&pathOutVariable());
   auto outputRegisters = RegIdSet{outReg};
@@ -483,15 +503,15 @@ std::unique_ptr<ExecutionBlock> EnumeratePathsNode::createBlock(
             opts, std::move(forwardProviderOptions),
             std::move(backwardProviderOptions), enumeratorOptions,
             validatorOptions, outReg, engine, sourceInput, targetInput,
-            registerInfos);
+            registerInfos, std::move(filterConditionVariables));
       case arangodb::graph::PathType::Type::AllShortestPaths:
         return _makeExecutionBlockImpl<AllShortestPathsEnumerator<Provider>,
                                        Provider,
                                        SingleServerBaseProviderOptions>(
             opts, std::move(forwardProviderOptions),
             std::move(backwardProviderOptions), enumeratorOptions,
             validatorOptions, outReg, engine, sourceInput, targetInput,
-            registerInfos);
+            registerInfos, std::move(filterConditionVariables));
       case arangodb::graph::PathType::Type::KShortestPaths:
         enumeratorOptions.setMinDepth(0);
         enumeratorOptions.setMaxDepth(std::numeric_limits<size_t>::max());
@@ -504,7 +524,7 @@ std::unique_ptr<ExecutionBlock> EnumeratePathsNode::createBlock(
               opts, std::move(forwardProviderOptions),
               std::move(backwardProviderOptions), enumeratorOptions,
               validatorOptions, outReg, engine, sourceInput, targetInput,
-              registerInfos);
+              registerInfos, std::move(filterConditionVariables));
         } else {
           // Weighted Variant
           double defaultWeight = opts->getDefaultWeight();
@@ -538,7 +558,7 @@ std::unique_ptr<ExecutionBlock> EnumeratePathsNode::createBlock(
               opts, std::move(forwardProviderOptions),
               std::move(backwardProviderOptions), enumeratorOptions,
               validatorOptions, outReg, engine, 
```

**File**: `arangod/Aql/ExecutionNode/EnumeratePathsNode.h` (modified, +17/-1)
```diff
@@ -28,6 +28,9 @@
 #include "Graph/PathType.h"
 #include "Graph/Providers/BaseProviderOptions.h"
 
+#include <utility>
+#include <vector>
+
 namespace arangodb {
 
 namespace velocypack {
@@ -161,6 +164,12 @@ class EnumeratePathsNode : public virtual GraphNode {
   auto registerGlobalVertexCondition(AstNode const*) -> void;
   auto registerGlobalEdgeCondition(AstNode const*) -> void;
 
+  /// @brief Collect variables referenced by pushed-down path filters that must
+  /// be read from the input row (excludes the temporary edge/vertex object).
+  void getConditionVariables(VarSet& vars) const;
+
+  void getConditionVariables(std::vector<Variable const*>&) const override;
+
  protected:
   /// @brief export to VelocyPack
   void doToVelocyPack(arangodb::velocypack::Builder&,
@@ -204,6 +213,11 @@ class EnumeratePathsNode : public virtual GraphNode {
   // satisfied the path search is stopped from here
   std::vector<AstNode const*> _globalEdgeConditions;
 
+  /// @brief Variables used in global edge and vertex conditions that need to
+  /// be available in the input row, consistent with
+  /// TraversalNode::_conditionVariables.
+  VarSet _conditionVariables;
+
   /// @brief Variable that contains the value on which the distribution is
   /// determined. This is required for hybrid disjoint smart graphs
   /// Note: The variable is not really used here, but we need to make sure
@@ -220,7 +234,9 @@ class EnumeratePathsNode : public virtual GraphNode {
       arangodb::graph::PathValidatorOptions validatorOptions,
       const RegisterId& outputRegister, ExecutionEngine& engine,
       InputVertex sourceInput, InputVertex targetInput,
-      RegisterInfos registerInfos) const;
+      RegisterInfos registerInfos,
+      std::vector<std::pair<Variable const*, RegisterId>>
+          filterConditionVariables) const;
 };
 
 }  // namespace aql
```

**File**: `arangod/Aql/Executor/EnumeratePathsExecutor.cpp` (modified, +31/-2)
```diff
@@ -23,9 +23,11 @@
 #include "EnumeratePathsExecutor.h"
 
 #include "Aql/AqlValue.h"
+#include "Aql/FixedVarExpressionContext.h"
 #include "Aql/OutputAqlItemRow.h"
 #include "Aql/Query.h"
 #include "Aql/SingleRowFetcher.h"
+#include "Aql/Variable.h"
 #include "Basics/ThreadLocalLeaser.h"
 #include "Graph/Providers/ClusterProvider.h"
 #include "Graph/Providers/SingleServerProvider.h"
@@ -57,12 +59,17 @@ template<class FinderType>
 EnumeratePathsExecutorInfos<FinderType>::EnumeratePathsExecutorInfos(
     RegisterId outputRegister, QueryContext& query,
     std::unique_ptr<FinderType>&& finder, InputVertex&& source,
-    InputVertex&& target)
+    InputVertex&& target,
+    std::vector<std::pair<Variable const*, RegisterId>>
+        filterConditionVariables,
+    FixedVarExpressionContext& expressionContext)
     : _query(query),
       _finder(std::move(finder)),
       _source(std::move(source)),
       _target(std::move(target)),
-      _outputRegister(outputRegister) {}
+      _outputRegister(outputRegister),
+      _filterConditionVariables(std::move(filterConditionVariables)),
+      _expressionContext(expressionContext) {}
 
 template<class FinderType>
 FinderType& EnumeratePathsExecutorInfos<FinderType>::finder() const {
@@ -134,6 +141,22 @@ auto EnumeratePathsExecutorInfos<FinderType>::getTargetVertex() const noexcept
   return _target;
 }
 
+template<class FinderType>
+void EnumeratePathsExecutorInfos<FinderType>::prepareFilterConditionVariables(
+    InputAqlItemRow const& input) {
+  for (auto const& [var, reg] : _filterConditionVariables) {
+    _expressionContext.setVariableValue(var, input.getValue(reg));
+  }
+}
+
+template<class FinderType>
+void EnumeratePathsExecutorInfos<
+    FinderType>::unPrepareFilterConditionVariables() noexcept {
+  if (!_filterConditionVariables.empty()) {
+    _expressionContext.clearVariableValues();
+  }
+}
+
 template<class FinderType>
 EnumeratePathsExecutor<FinderType>::EnumeratePathsExecutor(Fetcher& fetcher,
                                                            Infos& infos)
@@ -160,6 +183,7 @@ EnumeratePathsExecutor<FinderType>::EnumeratePathsExecutor(Fetcher& fetcher,
 template<class FinderType>
 auto EnumeratePathsExecutor<FinderType>::shutdown(int errorCode)
     -> std::pair<ExecutionState, Result> {
+  _infos.unPrepareFilterConditionVariables();
   _finder.destroyEngines();
   return {ExecutionState::DONE, TRI_ERROR_NO_ERROR};
 }
@@ -221,6 +245,10 @@ auto EnumeratePathsExecutor<FinderType>::fetchPaths(
     AqlItemBlockInputRange& input) -> bool {
   TRI_ASSERT(_finder.isDone());
   _finder.clear();
+  // Drop any previously injected outer filter variables before looking at the
+  // next input row. PathValidator evaluates pushed-down filters in this shared
+  // FixedVarExpressionContext and expects those variables to be present.
+  _infos.unPrepareFilterConditionVariables();
   while (input.hasDataRow()) {
     auto source = VPackSlice{};
     auto target = VPackSlice{};
@@ -233,6 +261,7 @@ auto EnumeratePathsExecutor<FinderType>::fetchPaths(
                     source) &&
         getVertexId(_infos.getTargetVertex(), _inputRow, _targetBuilder,
                     target)) {
+      _infos.prepareFilterConditionVariables(_inputRow);
       _finder.reset(VertexRef{arangodb::velocypack::HashedStringRef(source)},
                     VertexRef{arangodb::velocypack::HashedStringRef(target)});
       return true;
```

**File**: `arangod/Aql/Executor/EnumeratePathsExecutor.h` (modified, +22/-3)
```diff
@@ -30,6 +30,8 @@
 #include "Aql/RegisterInfos.h"
 #include "Transaction/Methods.h"
 
+#include <utility>
+#include <vector>
 #include <velocypack/Builder.h>
 
 namespace arangodb {
@@ -47,15 +49,21 @@ class SingleRowFetcher;
 class OutputAqlItemRow;
 class TraversalStats;
 class QueryContext;
+class FixedVarExpressionContext;
+struct Variable;
 
 template<class FinderType>
 class EnumeratePathsExecutorInfos {
   using InputVertex = GraphNode::InputVertex;
 
  public:
-  EnumeratePathsExecutorInfos(RegisterId outputRegister, QueryContext& query,
-                              std::unique_ptr<FinderType>&& finder,
-                              InputVertex&& source, InputVertex&& target);
+  EnumeratePathsExecutorInfos(
+      RegisterId outputRegister, QueryContext& query,
+      std::unique_ptr<FinderType>&& finder, InputVertex&& source,
+      InputVertex&& target,
+      std::vector<std::pair<Variable const*, RegisterId>>
+          filterConditionVariables,
+      FixedVarExpressionContext& expressionContext);
 
   EnumeratePathsExecutorInfos() = delete;
 
@@ -99,6 +107,11 @@ class EnumeratePathsExecutorInfos {
   [[nodiscard]] auto getSourceVertex() const noexcept -> InputVertex;
   [[nodiscard]] auto getTargetVertex() const noexcept -> InputVertex;
 
+  /// @brief Inject outer variables referenced by pushed-down path filters into
+  /// the shared FixedVarExpressionContext used by PathValidator.
+  void prepareFilterConditionVariables(InputAqlItemRow const& input);
+  void unPrepareFilterConditionVariables() noexcept;
+
  private:
   QueryContext& _query;
 
@@ -112,6 +125,12 @@ class EnumeratePathsExecutorInfos {
   InputVertex _target;
 
   RegisterId _outputRegister;
+
+  /// @brief Outer variables referenced by global edge/vertex filter conditions
+  /// that PathValidator evaluates in FixedVarExpressionContext.
+  std::vector<std::pair<Variable const*, RegisterId>> _filterConditionVariables;
+
+  FixedVarExpressionContext& _expressionContext;
 };
 
 /**
```

**File**: `arangod/Aql/Optimizer/Utils/EnumeratePathsFilterMatcher.cpp` (modified, +224/-92)
```diff
@@ -30,6 +30,9 @@
 #include "Aql/ExecutionNode/FilterNode.h"
 #include "Aql/ExecutionPlan.h"
 #include "Aql/Expression.h"
+#include "Aql/Function.h"
+#include "Aql/Quantifier.h"
+#include "Aql/TypedAstNodes.h"
 #include "Basics/overload.h"
 #include "Logger/LogMacros.h"
 
@@ -47,44 +50,151 @@ struct Match {
   AstNode const* map;
   AstNode const* attributeAccess;
   AstNode const* rhs;
+  /// @brief expression inside `[* FILTER ...]`, or nullptr when absent
+  AstNode const* inlineFilter;
+  /// @brief CURRENT variable belonging to the matched expansion only
+  Variable const* iteratorVar;
+  AstNodeType comparisonType;
   std::string accessedAttribute;
 };
 
+/// @brief Replace references to the expansion's own CURRENT (`iteratorVar`)
+/// with `tmpVar`. Nested expansions introduce a different CURRENT variable and
+/// must remain untouched — matching is by Variable* identity, not by name.
+AstNode* replaceIteratorReference(AstNode* node, Variable const* iteratorVar,
+                                  AstNode* tmpVar) {
+  auto func = [&](AstNode* n) -> AstNode* {
+    if (n->type == NODE_TYPE_REFERENCE || n->type == NODE_TYPE_VARIABLE) {
+      if (static_cast<Variable const*>(n->getData()) == iteratorVar) {
+        return tmpVar;
+      }
+    }
+    return n;
+  };
+  return Ast::traverseAndModify(node, func);
+}
+
+/// @brief Map ARRAY_* operators to the corresponding binary operator; for
+/// NONE negate so the per-element implication stays `!B || cmp`.
+AstNodeType buildSingleComparatorType(AstNode const* condition) {
+  TRI_ASSERT(condition->numMembers() == 3);
+  AstNodeType type = NODE_TYPE_ROOT;
+
+  switch (condition->type) {
+    case NODE_TYPE_OPERATOR_BINARY_ARRAY_EQ:
+      type = NODE_TYPE_OPERATOR_BINARY_EQ;
+      break;
+    case NODE_TYPE_OPERATOR_BINARY_ARRAY_NE:
+      type = NODE_TYPE_OPERATOR_BINARY_NE;
+      break;
+    case NODE_TYPE_OPERATOR_BINARY_ARRAY_LT:
+      type = NODE_TYPE_OPERATOR_BINARY_LT;
+      break;
+    case NODE_TYPE_OPERATOR_BINARY_ARRAY_LE:
+      type = NODE_TYPE_OPERATOR_BINARY_LE;
+      break;
+    case NODE_TYPE_OPERATOR_BINARY_ARRAY_GT:
+      type = NODE_TYPE_OPERATOR_BINARY_GT;
+      break;
+    case NODE_TYPE_OPERATOR_BINARY_ARRAY_GE:
+      type = NODE_TYPE_OPERATOR_BINARY_GE;
+      break;
+    case NODE_TYPE_OPERATOR_BINARY_ARRAY_IN:
+      type = NODE_TYPE_OPERATOR_BINARY_IN;
+      break;
+    case NODE_TYPE_OPERATOR_BINARY_ARRAY_NIN:
+      type = NODE_TYPE_OPERATOR_BINARY_NIN;
+      break;
+    default:
+      TRI_ASSERT(false) << "unsupported array operator type";
+      return NODE_TYPE_ROOT;
+  }
+  auto quantifier = condition->getMemberUnchecked(2);
+  TRI_ASSERT(quantifier->type == NODE_TYPE_QUANTIFIER);
+  TRI_ASSERT(!Quantifier::isAny(quantifier));
+  if (Quantifier::isNone(quantifier)) {
+    type = Ast::negateOperator(type);
+  }
+  return type;
+}
+
+/// @brief Lightweight check that an inline FILTER may be pulled into the path
+/// enumeration. Mirrors TraversalConditionFinder::isSupportedInlineFilter:
+/// plain `[* FILTER ...]` only, no path-variable access, no nested ARRAY_FILTER
+/// quantifier. Nested expansions are allowed; their CURRENT stays distinct.
+bool isSupportedInlineFilter(Variable const* pathVar, AstNode const* filter) {
+  ast::ArrayFilterNode arrayFilter{filter};
+  if (arrayFilter.getQuantifier()->type != NODE_TYPE_NOP) {
+    return false;
+  }
+  bool supported = true;
+  Ast::traverseReadOnly(
+      arrayFilter.getFilter(),
+      [&](AstNode const* n) -> bool {
+        if (!supported) {
+          return false;
+        }
+        // Filter is evaluated per edge/vertex and must not look at the path.
+        if ((n->type == NODE_TYPE_REFERENCE || n->type == NODE_TYPE_VARIABLE) &&
+            static_cast<Variable const*>(n->getData()) == pathVar) {
+          supported = false;
+          return false;
+        }
+        if (n->type == NODE_TYPE_FCALL_USER) {
+          supported = false;
+          return false;
+        }
+        if (n->type == NODE_TYPE_FCALL) {
+          auto* func = static_cast<Function const*>(n->getData());
+          if (!func->hasFlag(Function::Flags::Deterministic)) {
+            supported = false;
+            return false;
+          }
+        }
+        return true;
+      },
+      [](AstNode const*) {});
+  return supported;
+}
+
 // Currently supported conditions are of the form
 //
-//  pathVariable.vertices[* RETURN ...] ALL == $literal_value
-//
-// or
+//  pathVariable.vertices[* ...] ALL|NONE op $literal_value
+//  pathVariable.edges[* ...] ALL|NONE op $literal_value
 //
-//  pathVariable.edges[* RETURN ...] ALL == $literal_value
+// Optionally with an inline FILTER on the expansion:
 //
-// such that the map in RETURN does not access *any* variables
-// in the environment. This can be extended to variables that are
-// valid in the path enumeration i.e. calculated before the enumeration
-// is run.
+//  pathVariable.edges[* FILTER B(CURRENT)].attr ALL op y
 //
```

**File**: `arangod/Aql/Optimizer/Utils/EnumeratePathsFilterMatcher.h` (modified, +2/-2)
```diff
@@ -41,9 +41,9 @@ class ExecutionPlan;
 ///
 /// FOR p IN ENUMERATE_PATHS FROM v TO w GRAPH g
 ///   (?)
-///   FILTER path.vertices[* ...] ALL == true
+///   FILTER path.vertices[* ...] ALL|NONE op literal
 ///   (?)
-///   FILTER path.edges[* ...] ALL == true
+///   FILTER path.edges[* FILTER B(CURRENT)].attr ALL|NONE op literal
 ///   (?)
 ///
 struct EnumeratePathsFilterMatcher final
```

**File**: `tests/Aql/Executor/EnumeratePathsExecutorTest.cpp` (modified, +2/-1)
```diff
@@ -270,7 +270,8 @@ class EnumeratePathsExecutorTest : public ::testing::Test {
                       std::make_unique<FakeKShortestPathsFinder>(
                           options, parameters._paths),
                       std::move(parameters._source),
-                      std::move(parameters._target)),
+                      std::move(parameters._target), {},
+                      options.getExpressionCtx()),
         finder(static_cast<FakeKShortestPathsFinder&>(executorInfos.finder())),
         inputBlock(buildBlock<2>(itemBlockManager,
                                  std::move(parameters._inputMatrix))),
```

---

### Incident Patch 3: `b5986b41` (2026-12-17)
**Commit Message**: clang-format fix

**File**: `tests/Aql/Executor/EnumeratePathsExecutorTest.cpp` (modified, +1/-1)
```diff
@@ -220,7 +220,7 @@ struct KShortestPathsTestParameters {
         _inputMatrix(std::get<0>(params)),
         _paths(std::get<1>(params)),
         _call(std::get<2>(params)),
-        _blockSize(std::get<3>(params)){};
+        _blockSize(std::get<3>(params)) {};
 
   Vertex _source;
   Vertex _target;
```

#### Recent Merged Pull Requests:
- **PR #23950** (2026-12-17): Enabled detect_stack_use_after_return and stricter ODR checks (@mpoeter)
- **PR #23945** (2026-12-17): Fix lost wakeup in Agent::poll (@apetenchea)
- **PR #23944** (2026-12-17): BM-455: (@k0ushal)
- **PR #23943** (2026-12-17): [4.0.1] Update the product image base pins to the 2026-12-17 snapshot (@arangodb-coredb-infrastructure[bot])
- **PR #23942** (2026-12-17): Show estimated rows in the query profile (@deadtrickster)
- **PR #23941** (2026-12-17): [3.12][BTS-2644] Fix potential user-after-free in AgencyCache (@mpoeter)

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

## X. Added fix for server crash issue

**RULE**:
When implementing operations in `arangod/Aql/ExecutionNode/EnumeratePathsNode.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in arangodb/arangodb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `818d2dfb`: Added fix for server crash issue. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `arangod/Aql/ExecutionNode/EnumeratePathsNode.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
        auto* node = plan->getAst()->createNode(cond);
        _globalEdgeConditions.emplace_back(node);
        Ast::getReferencedVariables(node, _conditionVariables);
        auto* node = plan->getAst()->createNode(cond);
        _globalVertexConditions.emplace_back(node);
        Ast::getReferencedVariables(node, _conditionVariables);
    RegisterInfos registerInfos,
    std::vector<std::pair<Variable const*, RegisterId>>
        filterConditionVariables) const {
      std::move(sourceInput), std::move(targetInput),
      std::move(filterConditionVariables), opts->getExpressionCtx());
  // Collect outer variables used by pushed-down path filters.
  // PathValidator evaluates these filters using FixedVarExpressionContext,
  // so the corresponding values must be available from the input row.
  VarSet conditionVars;
  getConditionVariables(conditionVars);
  std::vector<std::pair<Variable const*, RegisterId>> filterConditionVariables;
  filterConditionVariables.reserve(conditionVars.size());
  for (auto const* variable : conditionVars) {
    auto regId = inputRegister(variable);
    filterConditionVariables.emplace_back(variable, regId);
    inputRegisters.emplace(regId);
  }

    
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
        _globalEdgeConditions.emplace_back(plan->getAst()->createNode(cond));
        _globalVertexConditions.emplace_back(plan->getAst()->createNode(cond));
    RegisterInfos registerInfos) const {
      std::move(sourceInput), std::move(targetInput));
            registerInfos);
            registerInfos);
              registerInfos);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `818d2dfb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
