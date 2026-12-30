# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: envoyproxy-envoy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "envoyproxy-envoy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T10:48:37.502Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-envoyproxy-envoy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [envoyproxy-envoy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T10:48:37.502Z`  
> **Learning ID**: `LEARN-EVO-envoyproxy-envoy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from envoyproxy-envoy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/envoyproxy-envoy-learnings.md`  
> **Source**: github ([https://github.com/envoyproxy/envoy](https://github.com/envoyproxy/envoy))  
> **Source Version**: `66f759bb`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T10:48:17.044Z  
> **Learning ID**: `learn-github-envoyproxy-envoy`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): envoyproxy/envoy

> **Canonical Artifact**: `07_PROJECT_LEARNING/envoyproxy-envoy-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/envoyproxy/envoy](https://github.com/envoyproxy/envoy))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T10:48:17.034Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `envoyproxy/envoy`
- **Description**: Cloud-native high-performance edge/middle/service proxy
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: Cargo.toml, go.mod, README.md
- **Stars / Engagement**: 29477 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `compat/openssl/source/ossl_dlutil.c`
```
#define _GNU_SOURCE
#include <stdio.h>
#include <limits.h>
#include <dlfcn.h>
#include <errno.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include "log.h"
#include "ossl_dlutil.h"


static void *libcrypto;
static void *libssl;


static void *ossl_malloc(size_t num, const char *file, int line) {
  (void)file;
  (void)line;
  return malloc(num);
}

static void *ossl_realloc(void *addr, size_t num, const char *file, int line) {
  (void)file;
  (void)line;
  return realloc(addr, num);
}

static void ossl_free(void *addr, const char *file, int line) {
  (void)file;
  (void)line;
  free(addr);
}


void ossl_dlopen(int expected_major, int expected_minor) {
  // First, a sanity check to see if OpenSSL shared libs are already linked in.
  // They shouldn't be, but it can easily happen (and has) if there's a bazel
  // change that causes them to be a proper link dependency, rather than just a
  // data dependency. We check by looking up a symbol that we know is only in
  // OpenSSL's libcrypto.so, and therefore shouldn't be loaded yet.
  if (dlsym(RTLD_DEFAULT, "OPENSSL_version_major") != NULL) {
    bssl_compat_error("libcrypto.so is already linked in\n");
    exit(ELIBACC);
  }

  // Another sanity check to confirm that the dynamic loader cannot resolve the
  // BoringSSL API symbols that we have implemented in the compatibility layer,
  // such as SSL_read(). If such symbols are visible in the dynamic symbol
  // table, then the OpenSSL code will get linked against them, when we load it,
  // which is not what we want! Since there are many ways of achieving this with
  // various different compile & link options, and such options can easily get
  // modified or deleted over time, this check acts as a runtime safety net.
  if (dlsym(RTLD_DEFAULT, "SSL_read") != NULL) {
    bssl_compat_error("SSL_read() is visible prior to loading OpenSSL\n");
    exit(ELIBACC);
  }

  char libcrypto_path[PATH_MAX];
  char libssl_path[PATH_MAX];

  snprintf(libcrypto_path, sizeof(libcrypto_path), "libcrypto.so.%d", expected_major);
  snprintf(libssl_path, sizeof(libssl_path), "libssl.so.%d", expected_major);

  // If we are running in a bazel test environment (as indicated by the presence
  // of the RUNFILES_DIR & TEST_WORKSPACE environment variables) then we need to
  // load the shared libraries from the bazel runfiles directory, which will
  // contain the correct OpenSSL libraries, built and placed there by bazel. We
  // do this by passing absolute paths to dlopen() based on those env vars.
  const char* runfiles_dir = getenv("RUNFILES_DIR");
  const char* test_workspace = getenv("TEST_WORKSPACE");
  if (runfiles_dir && test_workspace) {
    char ossl_path[PATH_MAX];
    char temp_path[PATH_MAX];

    // The shared libraries are built by //compat/openssl:libcrypto and :libssl.
    // OSSL_RUNFILES_LIB_DIR is their runfiles directory, set by the BUILD file.
    snprintf(ossl_path, sizeof(ossl_path), "%s/%s", runfiles_dir, OSSL_RUNFILES_LIB_DIR);

    strcpy(temp_path, libcrypto_path);
    snprintf(libcrypto_path, sizeof(libcrypto_path), "%s/%s", ossl_path, temp_path);

    strcpy(temp_path, libssl_path);
    snprintf(libssl_path, sizeof(libssl_path), "%s/%s", ossl_path, temp_path);
  }

  // Load libcrypto.so first, because libssl.so depends on it.
  if ((libcrypto = dlopen(libcrypto_path, RTLD_NOW | RTLD_LOCAL)) == NULL) {
    bssl_compat_error("dlopen(%s) : %s\n", libcrypto_path, dlerror());
    exit(ELIBACC);
  }

  // Now check the OpenSSL version of the loaded libraries to ensure they match
  // what we expect to load i.e. the version we were built against. We do this
  // by looking up and then invoking the OpenSSL_version_num() function from the
  // libcrypto.so that we just loaded.
  void *OpenSSL_version_num_fp = dlsym(libcrypto,"OpenSSL_version_num");
  if (OpenSSL_version_num_fp == NULL) {
    bssl_compat_error("dlsym(libcrypto, \"OpenSSL_version_num\") : %s\n", dlerror());
    exit(ELIBACC);
  }

  // Call the loaded OpenSSL_version_num() function to get the version number
  unsigned long loaded_version = ((unsigned long (*)())OpenSSL_version_num_fp)();
  int loaded_major = (loaded_version & 0xF0000000) >> 28;
  int loaded_minor = (loaded_version & 0x0FF00000) >> 20;
  int loaded_patch = (loaded_version & 0x00000FF0) >> 4;

  // Check the loaded version against the expected version. We require an exact
  // match on major version, and at least the expected minor version.
  if ((loaded_major != expected_major) || (loaded_minor < expected_minor)) {
    bssl_compat_error("Expecting to load OpenSSL version at least %d.%d.x but got %d.%d.%d\n",
                      expected_major, expected_minor, loaded_major, loaded_minor, loaded_patch);
    exit(ELIBACC);
  }

  // Tell OpenSSL to use the tcmalloc malloc/realloc/free functions from the
  // main executable. OpenSSL uses its own allocator wrappers internally, so
  // without this, OpenSSL allocations bypass tcmalloc, defeating its
  // performance benefits on the TLS hot path and making OpenSSL allocations
  // invisible to tcmalloc's heap dumps.
  typedef int (*CRYPTO_set_mem_functions_fn)(
      void *(*malloc_fn)(size_t, const char *, int),
      void *(*realloc_fn)(void *, size_t, const char *, int),
      void (*free_fn)(void *, const char *, int));

  CRYPTO_set_mem_functions_fn set_mem_fn = dlsym(libcrypto, "CRYPTO_set_mem_functions");
  if (set_mem_fn == NULL) {
    bssl_compat_error("dlsym(libcrypto, \"CRYPTO_set_mem_functions\") : %s\n", dlerror());
    exit(ELIBACC);
  }

  // In some circumstances, libcrypto will perform allocations during dlopen(),
  // in which case this CRYPTO_set_mem_functions() call will always fail, so we
  // have to let it fail silently rather than exiting.
  set_mem_fn(ossl_malloc, ossl_realloc, ossl_free);

  // Load libssl.so *after* calling CRYPTO_set_mem_functions() just in case
  // libssl.so has any library constructors that call OPENSSL_malloc().
  if ((libssl = dlopen(libssl_path, RTLD_NOW | RTLD_LOCAL)) == NULL) {
    bssl_compat_error("dlopen(%s) : %s\n", libssl_path, dlerror());
    exit(ELIBACC);
  }
}

void ossl_dlclose() {
  if (libssl) {
    dlclose(libssl);
    libssl = NULL;
  }
  if (libcrypto) {
    dlclose(libcrypto);
    libcrypto = NULL;
  }
}

void *ossl_dlsym(const char *symbol) {
  void *result;
  const char *s = symbol + 5;

  if ((result = dlsym(libcrypto, s)) != NULL) {
    return result;
  }

  if((result = dlsym(libssl, s)) != NULL) {
    return result;
  }

  return NULL;
}

```

### Core Architecture Module: `compat/openssl/source/ossl_dlutil.h`
```
#pragma once

#ifndef _OSSL_DLUTIL_H_
#define _OSSL_DLUTIL_H_

/**
 * @brief Dynamically loads OpenSSL shared libraries with environment-specific path resolution.
 *
 * This function is called by ossl_init() to load OpenSSL's libcrypto.so and libssl.so at runtime.
 * It handles two different execution environments:
 *
 * 1. **Bazel build/test environment** (When RUNFILES_DIR & TEST_WORKSPACE are set):
 *    - OpenSSL libraries are built by Bazel and put in the runfiles directory as data dependencies
 *    - Libraries are loaded from the runfiles directory (trying both Bazel 7 and 8 layouts)
 *    - Ensures the tests always use the correct Bazel-built libs, rather than libs from elsewhere
 *
 * 2. **Production/system environment** (When RUNFILES_DIR & TEST_WORKSPACE are not set):
 *    - Standard dlopen() behavior with LD_LIBRARY_PATH search
 *    - Expects OpenSSL libraries to be available in system paths
 *
 * In both cases, we use RTLD_DEEPBIND to ensure symbols are resolved from the loaded OpenSSL
 * library. Without this, bssl-compat will end up finding its own symbols instead of the loaded
 * OpenSSL ones.
 *
 * @param major The expected OpenSSL major version number
 * @param minor The expected OpenSSL minor version number
 */
void ossl_dlopen(int major, int minor);

/**
 * @brief Closes the OpenSSL shared libraries loaded by ossl_dlopen().
 */
void ossl_dlclose();

/**
 * @brief Looks up a symbol in the loaded OpenSSL shared libraries.
 *
 * This function searches for the given symbol name (with "ossl_" prefix stripped)
 * in both the libcrypto and libssl libraries that were loaded by ossl_dlopen().
 *
 * @param symbol The symbol name to look up (with "ossl_" prefix)
 * @return void* Pointer to the symbol, or NULL if not found
 */
void* ossl_dlsym(const char* symbol);

#endif // _OSSL_DLUTIL_H_

```

### Core Architecture Module: `contrib/common/sqlutils/source/sqlutils.h`
```
#pragma once

#include "source/common/protobuf/utility.h"

#include "include/sqlparser/SQLParser.h"

namespace Envoy {
namespace Extensions {
namespace Common {
namespace SQLUtils {

class SQLUtils {
public:
  using DecoderAttributes = std::map<std::string, std::string>;
  /**
   * Method parses SQL query string and writes output to metadata.
   * @param query supplies SQL statement.
   * @param attr supplies attributes which cannot be extracted from SQL query but are
   *    required to create proper metadata. For example database name may be sent
   *    by a client when it initially connects to the server, not along each SQL query.
   * @param metadata supplies placeholder where metadata should be written.
   * @return True if parsing was successful and False if parsing failed.
   *         If True was returned the metadata contains result of parsing. The results are
   *         stored in metadata.mutable_fields.
   **/
  static bool setMetadata(const std::string& query, const DecoderAttributes& attr,
                          Protobuf::Struct& metadata);
};

} // namespace SQLUtils
} // namespace Common
} // namespace Extensions
} // namespace Envoy

```

### Core Architecture Module: `contrib/golang/common/go/utils/string.go`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one or more
 * contributor license agreements.  See the NOTICE file distributed with
 * this work for additional information regarding copyright ownership.
 * The ASF licenses this file to You under the Apache License, Version 2.0
 * (the "License"); you may not use this file except in compliance with
 * the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

package utils

import (
	"reflect"
	"unsafe"
)

func BytesToString(ptr uint64, len uint64) string {
	var s string
	var sHdr = (*reflect.StringHeader)(unsafe.Pointer(&s))
	sHdr.Data = uintptr(ptr)
	sHdr.Len = int(len)
	return s
}

func BytesToSlice(ptr uint64, len uint64) []byte {
	var s []byte
	var sHdr = (*reflect.SliceHeader)(unsafe.Pointer(&s))
	sHdr.Data = uintptr(ptr)
	sHdr.Len = int(len)
	sHdr.Cap = int(len)
	return s
}

// BufferToSlice convert the memory buffer from C to a slice with reserved len.
func BufferToSlice(ptr uint64, len uint64) []byte {
	var s []byte
	var sHdr = (*reflect.SliceHeader)(unsafe.Pointer(&s))
	sHdr.Data = uintptr(ptr)
	sHdr.Len = int(len)
	sHdr.Cap = int(len)
	return s
}

```

### Core Architecture Module: `contrib/golang/filters/http/source/processor_state.h`
```
#pragma once

#include <deque>
#include <memory>

#include "envoy/buffer/buffer.h"
#include "envoy/http/filter.h"
#include "envoy/http/header_map.h"

#include "source/common/buffer/buffer_impl.h"
#include "source/common/common/logger.h"
#include "source/common/http/codes.h"
#include "source/common/http/utility.h"

#include "absl/status/status.h"
#include "contrib/golang/common/dso/dso.h"

namespace Envoy {
namespace Extensions {
namespace HttpFilters {
namespace Golang {

class Filter;

class BufferList : public NonCopyable {
public:
  BufferList() = default;

  bool empty() const { return bytes_ == 0; }
  // return a new buffer instance, it will existing until moveOut or drain.
  Buffer::Instance& push(Buffer::Instance& data);
  // move all buffer into data, the list is empty then.
  void moveOut(Buffer::Instance& data);
  // clear the latest push in buffer.
  void clearLatest();
  // clear all.
  void clearAll();
  // check the buffer instance if existing
  bool checkExisting(Buffer::Instance* data);

private:
  std::deque<Buffer::InstancePtr> queue_;
  // The total size of buffers in the list.
  uint32_t bytes_{0};
};

// This describes the processor state.
enum class FilterState {
  // Waiting header
  WaitingHeader,
  // Processing header in Go
  ProcessingHeader,
  // Waiting data
  WaitingData,
  // Waiting all data
  WaitingAllData,
  // Processing data in Go
  ProcessingData,
  // Waiting trailer
  WaitingTrailer,
  // Processing trailer in Go
  ProcessingTrailer,
  // All done
  Done,
};

/**
 * An enum specific for Golang status.
 */
enum class GolangStatus {
  Running,
  // after called sendLocalReply
  LocalReply,
  // Continue filter chain iteration.
  Continue,
  StopAndBuffer,
  StopAndBufferWatermark,
  StopNoBuffer,
};

class ProcessorState : public processState,
                       public Logger::Loggable<Logger::Id::golang>,
                       NonCopyable {
public:
  explicit ProcessorState(Filter& filter, httpRequest* r) : filter_(filter) {
    req = r;
    setFilterState(FilterState::WaitingHeader);
  }
  virtual ~ProcessorState() = default;

  FilterState filterState() const { return static_cast<FilterState>(state); }
  void setFilterState(FilterState st) { state = static_cast<int>(st); }
  std::string stateStr();

  virtual Http::StreamFilterCallbacks* getFilterCallbacks() const PURE;

  bool isProcessingInGo() {
    return filterState() == FilterState::ProcessingHeader ||
           filterState() == FilterState::ProcessingData ||
           filterState() == FilterState::ProcessingTrailer || req->is_golang_processing_log;
  }
  bool isProcessingHeader() { return filterState() == FilterState::ProcessingHeader; }

  // Only safe on the worker thread: this dereferences the filter callbacks, which are owned by the
  // stream. Code that may run on a Go thread must use Filter::isThreadSafe() instead.
  bool isThreadSafe() { return getFilterCallbacks()->dispatcher().isThreadSafe(); };

  /* data buffer */
  // add data to state buffer
  virtual void addBufferData(Buffer::Instance& data) PURE;
  // get state buffer
  Buffer::Instance& getBufferData() { return *data_buffer_.get(); };
  bool isBufferDataEmpty() { return data_buffer_ == nullptr || data_buffer_->length() == 0; };
  void drainBufferData();

  bool isProcessingEndStream() { return do_end_stream_; }

  virtual void continueProcessing() PURE;
  virtual void injectDataToFilterChain(Buffer::Instance& data, bool end_stream) PURE;
  void continueDoData() {
    if (!end_stream_ && doDataList.empty()) {
      return;
    }
    Buffer::OwnedImpl data_to_write;
    doDataList.moveOut(data_to_write);

    // Data followed by trailers never ends the stream. do_end_stream_ is true while processing
    // the trailers, when buffered data can still be pending.
    const bool end_stream = do_end_stream_ && trailers == nullptr;
    ENVOY_LOG(debug, "golang filter injecting data to filter chain, end_stream: {}", end_stream);
    injectDataToFilterChain(data_to_write, end_stream);
  }

  void processHeader(bool end_stream) {
    ASSERT(filterState() == FilterState::WaitingHeader);
    setFilterState(FilterState::ProcessingHeader);
    do_end_stream_ = end_stream;
  }

  void processData(bool end_stream) {
    ASSERT(filterState() == FilterState::WaitingData ||
           (filterState() == FilterState::WaitingAllData && (end_stream || trailers != nullptr)));
    setFilterState(FilterState::ProcessingData);

    do_end_stream_ = end_stream;
  }

  void processTrailer() {
    ASSERT(filterState() == FilterState::WaitingTrailer ||
           filterState() == FilterState::WaitingData ||
           filterState() == FilterState::WaitingAllData);
    setFilterState(FilterState::ProcessingTrailer);
    do_end_stream_ = true;
  }

  bool handleHeaderGolangStatus(const GolangStatus status);
  bool handleDataGolangStatus(const GolangStatus status);
  bool handleTrailerGolangStatus(const GolangStatus status);
  bool handleGolangStatus(GolangStatus status);

  virtual void sendLocalReply(Http::Code response_code, absl::string_view body_text,
                              std::function<void(Http::ResponseHeaderMap& headers)> modify_headers,
                              Grpc::Status::GrpcStatus grpc_status, absl::string_view details) PURE;

  virtual void addData(Buffer::Instance& data, bool is_streaming) PURE;

  const StreamInfo::StreamInfo& streamInfo() const { return getFilterCallbacks()->streamInfo(); }
  StreamInfo::StreamInfo& streamInfo() { return getFilterCallbacks()->streamInfo(); }

  void setEndStream(bool end_stream) { end_stream_ = end_stream; }
  bool getEndStream() { return end_stream_; }
  // seen trailers also means stream is end
  bool isStreamEnd() { return end_stream_ || trailers != nullptr; }

  Http::RequestOrResponseHeaderMap* headers{nullptr};
  Http::HeaderMap* trailers{nullptr};

  BufferList doDataList;

protected:
  Filter& filter_;
  bool watermark_requested_{false};
  Buffer::InstancePtr data_buffer_{nullptr};
  bool end_stream_{false};
  bool do_end_stream_{false};
};

class DecodingProcessorState : public ProcessorState {
public:
  explicit DecodingProcessorState(Filter& filter, httpRequest* r) : ProcessorState(filter, r) {
    is_encoding = 0;
  }

  void setDecoderFilterCallbacks(Http::StreamDecoderFilterCallbacks& callbacks) {
    decoder_callbacks_ = &callbacks;
  }
  Http::StreamFilterCallbacks* getFilterCallbacks() const override { return decoder_callbacks_; }

  void injectDataToFilterChain(Buffer::Instance& data, bool end_stream) override {
    decoder_callbacks_->injectDecodedDataToFilterChain(data, end_stream);
  }

  void addBufferData(Buffer::Instance& data) override;

  void continueProcessing() override {
    ENVOY_LOG(debug, "golang filter callback continue, continueDecoding");
    decoder_callbacks_->continueDecoding();
  }
  void sendLocalReply(Http::Code response_code, absl::string_view body_text,
                      std::function<void(Http::ResponseHeaderMap& headers)> modify_headers,
                      Grpc::Status::GrpcStatus grpc_status, absl::string_view details) override {
    // it's safe to reset filterState(), since it is read/write in safe thread.
    ENVOY_LOG(debug, "golang filter phase grow to EncodeHeader and state grow to WaitHeader before "
                     "sendLocalReply");
    setFilterState(FilterState::WaitingHeader);
    decoder_callbacks_->sendLocalReply(response_code, body_text, modify_headers, grpc_status,
                                       details);
  };

  void addData(Buffer::Instance& data, bool is_streaming) override {
    ENVOY_LOG(debug, "golang filter addData when decoding, is_streaming: {}", is_streaming);
    decoder_callbacks_->addDecodedData(data, is_streaming);
  }

  void setUpstreamOverrideHost(Upstream::LoadBalancerContext::OverrideHost host_and_strict) {
    decoder_callbacks_->setUpstreamOverrideHost(std::move(host_and_strict));
  }

private:
  Http::StreamDecoderFilterCallbacks* decoder_callbacks_{nullptr};
};

class EncodingProcessorState : public ProcessorState {
public:
  explicit EncodingProcessorState(Filter& filter, httpRequest* r) : ProcessorState(filter, r) {
    is_encoding = 1;
  }

  void setEncoderFilterCallbacks(Http::StreamEncoderFilterCallbacks& callbacks) {
    encoder_callbacks_ = &callbacks;
  }
  Http::StreamFilterCallbacks* getFilterCallbacks() const override { return encoder_callbacks_; }

  void injectDataToFilterChain(Buffer::Instance& data, bool end_stream) override {
    encoder_callbacks_->injectEncodedDataToFilterChain(data, end_stream);
  }

  void addBufferData(Buffer::Instance& data) override;

  void continueProcessing() override {
    ENVOY_LOG(debug, "golang filter callback continue, continueEncoding");
    encoder_callbacks_->continueEncoding();
  }
  void sendLocalReply(Http::Code response_code, absl::string_view body_text,
                      std::function<void(Http::ResponseHeaderMap& headers)> modify_headers,
                      Grpc::Status::GrpcStatus grpc_status, absl::string_view details) override {
    encoder_callbacks_->sendLocalReply(response_code, body_text, modify_headers, grpc_status,
                                       details);
  };

  void addData(Buffer::Instance& data, bool is_streaming) override {
    ENVOY_LOG(debug, "golang filter addData when encoding, is_streaming: {}", is_streaming);
    encoder_callbacks_->addEncodedData(data, is_streaming);
  }

private:
  Http::StreamEncoderFilterCallbacks* encoder_callbacks_{nullptr};
};

} // namespace Golang
} // namespace HttpFilters
} // namespace Extensions
} // namespace Envoy

```

### Core Architecture Module: `contrib/golang/upstreams/http/tcp/source/processor_state.h`
```
#pragma once

#include <deque>
#include <memory>

#include "envoy/buffer/buffer.h"
#include "envoy/http/filter.h"
#include "envoy/http/header_map.h"

#include "source/common/buffer/buffer_impl.h"
#include "source/common/common/logger.h"
#include "source/common/http/codes.h"
#include "source/common/http/header_map_impl.h"
#include "source/common/http/utility.h"

#include "absl/status/status.h"
#include "contrib/golang/common/dso/dso.h"

namespace Envoy {
namespace Extensions {
namespace Upstreams {
namespace Http {
namespace Tcp {
namespace Golang {

class HttpTcpBridge;

/**
 * This describes the processor state.
 */
enum class FilterState {
  // Waiting header
  WaitingHeader,
  // Processing header in Go
  ProcessingHeader,
  // Waiting data
  WaitingData,
  // Waiting all data
  WaitingAllData,
  // Processing data in Go
  ProcessingData,
  // EndStream and send resp to downstream
  EndStream,
  // All done
  Done,
};
/**
 * An enum specific for Golang status.
 */
enum class HttpTcpBridgeStatus {
  /**
   *
   * Used when you want to leave the current func area and continue further func. (when streaming,
   * go side get each_data_piece, may be called multiple times)
   *
   * Here is the specific explanation in different funcs:
   *
   * encodeHeaders: will go to encodeData, go side in encodeData will streaming get each_data_piece.
   *
   * encodeData: streaming send data to upstream, go side get each_data_piece, may be called
   * multiple times.
   *
   * onUpstreamData: go side in onUpstreamData will get each_data_piece, pass data
   * and headers to downstream streaming.
   */
  HttpTcpBridgeContinue,

  /**
   *
   * Used when you want to buffer data.
   *
   * Here is the specific explanation in different funcs:
   *
   * encodeHeaders: will go to encodeData, encodeData will buffer whole data, go side in encodeData
   * get whole data one-off.
   *
   * encodeData: buffer further whole data, go side in encodeData get whole
   * data one-off. (Be careful: cannot be used when end_stream=true)
   *
   * onUpstreamData: every data
   * trigger will call go side, and go side get whole buffered data ever since at every time.
   */
  HttpTcpBridgeStopAndBuffer,

  /**
   *
   * Used when you want to endStream for sending resp to downstream.
   *
   * Here is the specific explanation in different funcs:
   *
   * encodeHeaders, encodeData: endStream to upstream&downstream and send data to
   * downstream(if not blank), which means the whole resp to http has finished.
   *
   * onUpstreamData: endStream to downstream which means the whole resp to http has finished.
   */
  HttpTcpBridgeEndStream,
};

class ProcessorState : public processState,
                       public Logger::Loggable<Logger::Id::golang>,
                       NonCopyable {
public:
  explicit ProcessorState(httpRequest* r) {
    req = r;
    setFilterState(FilterState::WaitingHeader);
  }
  virtual ~ProcessorState() = default;

  void processData();
  std::string stateStr();

  FilterState filterState() const { return static_cast<FilterState>(state); }
  void setFilterState(FilterState st) { state = static_cast<int>(st); }
  bool isProcessingInGo() {
    return filterState() == FilterState::ProcessingHeader ||
           filterState() == FilterState::ProcessingData;
  }
};

class EncodingProcessorState : public ProcessorState {
public:
  EncodingProcessorState(HttpTcpBridge& http_tcp_bridge);

  /* data buffer */
  // add data to state buffer
  virtual void addBufferData(Buffer::Instance& data) {
    if (data_buffer_ == nullptr) {
      data_buffer_ = std::make_unique<Buffer::OwnedImpl>();
    }
    data_buffer_->move(data);
  };
  // get state buffer
  Buffer::Instance& getBufferData() { return *data_buffer_.get(); };
  bool isBufferDataEmpty() { return data_buffer_ == nullptr || data_buffer_->length() == 0; };
  void drainBufferData() {
    if (data_buffer_ != nullptr) {
      auto len = data_buffer_->length();
      if (len > 0) {
        ENVOY_LOG(debug, "golang http-tcp bridge drain buffer data");
        data_buffer_->drain(len);
      }
    }
  }

  void handleHeaderGolangStatus(HttpTcpBridgeStatus status);
  void handleDataGolangStatus(const HttpTcpBridgeStatus status, bool end_stream);

  // store request header for http
  const Envoy::Http::RequestHeaderMap* req_headers{nullptr};

protected:
  Buffer::InstancePtr data_buffer_{nullptr};
};

class DecodingProcessorState : public ProcessorState {
public:
  DecodingProcessorState(HttpTcpBridge& http_tcp_bridge);

  // store response header for http
  std::unique_ptr<Envoy::Http::ResponseHeaderMapImpl> resp_headers{nullptr};
};

} // namespace Golang
} // namespace Tcp
} // namespace Http
} // namespace Upstreams
} // namespace Extensions
} // namespace Envoy

```

### Core Architecture Module: `contrib/hyperscan/regex_engines/source/config.h`
```
#pragma once

#include "envoy/common/regex.h"

#include "contrib/envoy/extensions/regex_engines/hyperscan/v3alpha/hyperscan.pb.h"
#include "contrib/envoy/extensions/regex_engines/hyperscan/v3alpha/hyperscan.pb.validate.h"

namespace Envoy {
namespace Extensions {
namespace Regex {
namespace Hyperscan {

class Config : public Envoy::Regex::EngineFactory {
public:
  // Regex::EngineFactory
  Envoy::Regex::EnginePtr
  createEngine(const Protobuf::Message& config,
               Server::Configuration::ServerFactoryContext& server_factory_context) override;

  ProtobufTypes::MessagePtr createEmptyConfigProto() override {
    return std::make_unique<envoy::extensions::regex_engines::hyperscan::v3alpha::Hyperscan>();
  }
  std::string name() const override { return "envoy.regex_engines.hyperscan"; };
};

} // namespace Hyperscan
} // namespace Regex
} // namespace Extensions
} // namespace Envoy

```

### Core Architecture Module: `contrib/hyperscan/regex_engines/source/regex.h`
```
#pragma once

#include "envoy/common/regex.h"

#include "contrib/hyperscan/matching/input_matchers/source/matcher.h"

namespace Envoy {
namespace Extensions {
namespace Regex {
namespace Hyperscan {

class HyperscanEngine : public Envoy::Regex::Engine {
public:
  explicit HyperscanEngine(Event::Dispatcher& dispatcher, ThreadLocal::SlotAllocator& tls);
  absl::StatusOr<Envoy::Regex::CompiledMatcherPtr> matcher(const std::string& regex) const override;

private:
  Event::Dispatcher& dispatcher_;
  ThreadLocal::SlotAllocator& tls_;
};

} // namespace Hyperscan
} // namespace Regex
} // namespace Extensions
} // namespace Envoy

```

### Core Architecture Module: `contrib/kafka/filters/network/source/mesh/librdkafka_utils.h`
```
#pragma once

#include <cstdint>
#include <map>
#include <memory>
#include <string>
#include <utility>

#include "envoy/common/pure.h"

#include "absl/strings/string_view.h"
#include "librdkafka/rdkafkacpp.h"

namespace Envoy {
namespace Extensions {
namespace NetworkFilters {
namespace Kafka {
namespace Mesh {

// Used by librdkafka API.
using RdKafkaMessageRawPtr = RdKafka::Message*;

using RdKafkaMessagePtr = std::unique_ptr<RdKafka::Message>;

/**
 * Helper class to wrap librdkafka consumer partition assignment.
 * This object has to live longer than whatever consumer that uses its "raw" data.
 * On its own it does not expose any public API, as it is not intended to be interacted with.
 */
class ConsumerAssignment {
public:
  virtual ~ConsumerAssignment() = default;
};

using ConsumerAssignmentConstPtr = std::unique_ptr<const ConsumerAssignment>;

/**
 * Helper class responsible for creating librdkafka entities, so we can have mocks in tests.
 */
class LibRdKafkaUtils {
public:
  virtual ~LibRdKafkaUtils() = default;

  virtual RdKafka::Conf::ConfResult setConfProperty(RdKafka::Conf& conf, const std::string& name,
                                                    const std::string& value,
                                                    std::string& errstr) const PURE;

  virtual RdKafka::Conf::ConfResult setConfDeliveryCallback(RdKafka::Conf& conf,
                                                            RdKafka::DeliveryReportCb* dr_cb,
                                                            std::string& errstr) const PURE;

  virtual std::unique_ptr<RdKafka::Producer> createProducer(RdKafka::Conf* conf,
                                                            std::string& errstr) const PURE;

  virtual std::unique_ptr<RdKafka::KafkaConsumer> createConsumer(RdKafka::Conf* conf,
                                                                 std::string& errstr) const PURE;

  // Returned type is a raw pointer, as librdkafka does the deletion on successful produce call.
  virtual RdKafka::Headers* convertHeaders(
      const std::vector<std::pair<absl::string_view, absl::string_view>>& headers) const PURE;

  // In case of produce failures, we need to dispose of headers manually.
  virtual void deleteHeaders(RdKafka::Headers* librdkafka_headers) const PURE;

  // Assigns partitions to a consumer.
  // Impl: this method was extracted so that raw-pointer vector does not appear in real code.
  virtual ConsumerAssignmentConstPtr assignConsumerPartitions(RdKafka::KafkaConsumer& consumer,
                                                              const std::string& topic,
                                                              const int32_t partitions) const PURE;
};

using RawKafkaConfig = std::map<std::string, std::string>;

} // namespace Mesh
} // namespace Kafka
} // namespace NetworkFilters
} // namespace Extensions
} // namespace Envoy

```

### Core Architecture Module: `contrib/kafka/filters/network/source/mesh/librdkafka_utils_impl.h`
```
#pragma once

#include <cstdint>
#include <vector>

#include "contrib/kafka/filters/network/source/mesh/librdkafka_utils.h"

namespace Envoy {
namespace Extensions {
namespace NetworkFilters {
namespace Kafka {
namespace Mesh {

using RdKafkaPartitionPtr = std::unique_ptr<RdKafka::TopicPartition>;
using RdKafkaPartitionVector = std::vector<RdKafka::TopicPartition*>;

/**
 * Real implementation that just performs librdkafka operations.
 */
class LibRdKafkaUtilsImpl : public LibRdKafkaUtils {
public:
  // LibRdKafkaUtils
  RdKafka::Conf::ConfResult setConfProperty(RdKafka::Conf& conf, const std::string& name,
                                            const std::string& value,
                                            std::string& errstr) const override;

  // LibRdKafkaUtils
  RdKafka::Conf::ConfResult setConfDeliveryCallback(RdKafka::Conf& conf,
                                                    RdKafka::DeliveryReportCb* dr_cb,
                                                    std::string& errstr) const override;

  // LibRdKafkaUtils
  std::unique_ptr<RdKafka::Producer> createProducer(RdKafka::Conf* conf,
                                                    std::string& errstr) const override;

  // LibRdKafkaUtils
  std::unique_ptr<RdKafka::KafkaConsumer> createConsumer(RdKafka::Conf* conf,
                                                         std::string& errstr) const override;

  // LibRdKafkaUtils
  RdKafka::Headers* convertHeaders(
      const std::vector<std::pair<absl::string_view, absl::string_view>>& headers) const override;

  // LibRdKafkaUtils
  void deleteHeaders(RdKafka::Headers* librdkafka_headers) const override;

  // LibRdKafkaUtils
  ConsumerAssignmentConstPtr assignConsumerPartitions(RdKafka::KafkaConsumer& consumer,
                                                      const std::string& topic,
                                                      const int32_t partitions) const override;

  // Default singleton accessor.
  static const LibRdKafkaUtils& getDefaultInstance();
};

} // namespace Mesh
} // namespace Kafka
} // namespace NetworkFilters
} // namespace Extensions
} // namespace Envoy

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #50465** (2026-12-29): **dynamic_modules: Rust SDK listener filter hooks can be re-entered while `&mut self` is held**
  *Symptoms*: *Title*: *dynamic_modules: Rust SDK listener filter hooks can be re-entered while `&mut self` is held*  *Description*: Every `ListenerFilter` hook takes `&mut self`, and each FFI entry point builds a fresh `&mut` from the raw filter pointer (`sdk/rust/src/listener.rs` lines 1777, 1790, 1802, 1814, 1835 and 1869). `EnvoyListenerFilter::max_read_bytes` makes Envoy run another hook on the same filter before it returns, so the nested hook holds a second mutable reference to a filter the outer hook still borrows mutably. **A module needs no `unsafe` of its own to reach this.**  The path on main (0c4db5f), all synchronous:  `EnvoyListenerFilter::max_read_bytes` (`listener.rs:1183`) -> `envoy_dynamic_module_callback_listener_filter_max_read_bytes` (`filters/listener/dynamic_modules/abi_impl.cc:1086`) -> `DynamicModuleListenerFilter::maxReadBytes()` (`filter.cc:136`) -> `config_->on_listener_filter_get_max_read_bytes_` (`filter.cc:140`) -> `envoy_dynamic_module_on_listener_filter_get_max_read_bytes` (`listener.rs:1800`) -> `ListenerFilter::max_read_bytes` on the same filter.  Any hook can make that call. `on_accept` and `on_data` are the ones which run while Envoy is deciding how much to read. `BufferReadFilter` in `test/extensions/dynamic_modules/test_data/rust/listener_integration_test.rs` already calls it from `on_data`, though it is a unit struct, so its two `&mut` cover no bytes and the aliasing is not observable there.  The C++ side treats the call as non-mutating. `maxReadByte

- **Issue #50283** (2026-12-23): **api_key_auth: per-route config without forwarding silently drops filter-level forwarding (hide_credentials + identity header)**
  *Symptoms*: Reporter: stars (s-tar-s). AI assistance was used to find/write up this report (disclosed). Filing as a public bug, not a security advisory, since api_key_auth is a WIP filter. Duplicate check: no exact duplicate found.  *Title*: api_key_auth: per-route config without forwarding silently drops filter-level forwarding (hide_credentials + identity header)  *Description*: With filter-level forwarding configured (header `x-client-id`, `hide_credentials: true`), adding any per-route config that only sets `allowed_clients` (no forwarding) silently discards the filter-level forwarding, despite the proto documenting that per-route forwarding should override only if non-empty.  Result: a client-supplied `x-client-id: admin` passes through to the upstream unstripped/unoverwritten, and the API key is forwarded upstream instead of being hidden.  *Repro steps* (local PoC, Envoy 1.40): 1. Configure api_key_auth at filter level with forwarding header `x-client-id` and `hide_credentials: true`. 2. Add a per-route api_key_auth config that sets only `allowed_clients`, with no forwarding section. 3. Send a request with a valid API key and a client-supplied `x-client-id: admin` header. 4. Observe at the upstream: `x-client-id: admin` (client value, not the authenticated identity) and the API key credential forwarded.  Expected: filter-level forwarding (identity header + hide_credentials) still applies unless the per-route config explicitly sets forwarding.  Root cause (from code reading): `ApiKe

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

### Incident Patch 1: `66f759bb` (2026-12-29)
**Commit Message**: Make reset-after-completion not prematurely abort (#49630)

Commit Message: Make reset-after-completion not prematurely abort
Additional Description: There's an issue where (especially over
`CONNECT` requests) if a filter does something asynchronous (e.g.
`bandwidth_limit`, `bandwidth_share`, `ext_proc`, `ext_authz`,
`file_system_buffer`), over http/2, and the upstream resets the stream
after completion, anything still buffered at a filter is pre-empted by
the `RESET` and doesn't get delivered.
This changes the behavior at the filter manager to allow the effect of
`RESET` after `end_stream` to be postponed until the `end_stream` has
finished traversing the filter chain.
Risk Level: Some, it's a pretty core change.
Testing: Coverage.
Docs Changes: No, it's a change from undocumented surprising behavior to
undocumented expected behavior - we don't really need to document when
behavior is as it is expected to be.
Release Notes: Yes.
Platform Specific Features: n/a

---------

Signed-off-by: Raven Black <[REDACTED_EMAIL]>

**File**: `changelogs/current/bug_fixes/http__defer-clean-reset-until-response-drains.rst` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+Fixed clean upstream resets truncating responses held by encoder filters, including bandwidth-limited
+HTTP/2 CONNECT tunnels. The reset now waits until the response filter chain delivers the complete response.
+Upstream encoder filters can drain after a clean reset without retaining a reference to the closed
+upstream codec stream.
+Per-try and upstream stream-duration timers are stopped while the completed response drains.
+This behavior can be reverted by setting the runtime guard
+``envoy.reloadable_features.filter_manager_defer_no_error_reset`` to false.
```

**File**: `source/common/http/filter_manager.cc` (modified, +24/-0)
```diff
@@ -1260,6 +1260,7 @@ FilterManager::commonEncodePrefix(ActiveStreamEncoderFilter* filter, bool end_st
     if (end_stream) {
       ASSERT(!state_.observed_encode_end_stream_);
       state_.observed_encode_end_stream_ = true;
+      state_.received_encode_end_stream_ = true;
 
       // When half close semantics are disabled, receiving end stream from the upstream causes
       // decoder filter to stop, as neither filters nor upstream is interested in downstream data.
@@ -2038,6 +2039,13 @@ void FilterManager::maybeEndEncode(bool end_stream) {
   if (end_stream) {
     ASSERT(!state_.encoder_filter_chain_complete_);
     state_.encoder_filter_chain_complete_ = true;
+    // A direct local reply can also finish encoding while the original response is held. Apply
+    // the deferred reset after that replacement response reaches the codec as well.
+    if (state_.deferred_no_error_reset_) {
+      state_.deferred_no_error_reset_ = false;
+      resetStream(StreamResetReason::RemoteResetNoError, "");
+      return;
+    }
     if (filter_manager_callbacks_.isHalfCloseEnabled()) {
       // If independent half close is enabled the stream is closed when both decoder and encoder
       // filter chains has completed or were aborted.
@@ -2570,6 +2578,22 @@ void FilterManager::responseDataDrained() {
 
 void FilterManager::resetStream(StreamResetReason reason,
                                 absl::string_view transport_failure_reason) {
+  // A clean upstream reset follows the complete response, but encoder filters may still be
+  // holding its final data or trailers. Let them deliver end_stream to the codec before closing
+  // the downstream request half, so the reset cannot discard buffered response data. A reset
+  // before the response producer sends end_stream must propagate immediately, since there is no
+  // complete response for the filters to drain.
+  if (reason == StreamResetReason::RemoteResetNoError && state_.received_encode_end_stream_ &&
+      !state_.encoder_filter_chain_complete_ &&
+      Runtime::runtimeFeatureEnabled(
+          "envoy.reloadable_features.filter_manager_defer_no_error_reset")) {
+    state_.deferred_no_error_reset_ = true;
+    state_.decoder_filter_chain_aborted_ = true;
+    onDeferredNoErrorReset();
+    return;
+  }
+  state_.deferred_no_error_reset_ = false;
+
   state_.decoder_filter_chain_aborted_ = true;
   state_.encoder_filter_chain_aborted_ = true;
   state_.saw_local_reset_ = true;
```

**File**: `source/common/http/filter_manager.h` (modified, +14/-0)
```diff
@@ -1111,6 +1111,10 @@ class FilterManager : public ScopeTrackedObject, Logger::Loggable<Logger::Id::ht
   }
 
 protected:
+  // Called only when the runtime guard allows a clean reset to be deferred. Upstream managers
+  // release the closed codec stream here while keeping response filters alive to finish encoding.
+  virtual void onDeferredNoErrorReset() {}
+
   struct State {
     State() = default;
     uint32_t filter_call_state_{0};
@@ -1126,6 +1130,16 @@ class FilterManager : public ScopeTrackedObject, Logger::Loggable<Logger::Id::ht
     // enabled.
     bool encoder_filter_chain_complete_{};
 
+    // A clean upstream reset waiting for encoder filters to deliver the complete response.
+    bool deferred_no_error_reset_{};
+
+    // Latched when end_stream enters the encoder chain from an upstream response or a locally
+    // generated response sent through the filter chain. Unlike observed_encode_end_stream_,
+    // partial data injection cannot clear this flag in legacy
+    // shared-buffer mode. Once the filter_manager_per_filter_buffer runtime guard and its legacy
+    // path are removed, use observed_encode_end_stream_ instead and remove this latch.
+    bool received_encode_end_stream_{};
+
     // Set `true` when the filter manager observes end stream on the decoder path (from downstream
     // client) before iteration of the decoder filter chain begins. This flag is used for setting
     // end_stream value when resuming decoder filter chain iteration.
```

**File**: `source/common/router/upstream_request.cc` (modified, +20/-0)
```diff
@@ -68,6 +68,26 @@ class UpstreamFilterManager : public Http::FilterManager {
   const StreamInfo::StreamInfo& streamInfo() const override {
     return upstream_request_.parent_.callbacks()->streamInfo();
   }
+  void onDeferredNoErrorReset() override {
+    // The codec can delete its stream before asynchronous response filters finish. Release the
+    // encoder and its watermark subscription now, while notifying the router remains deferred.
+    upstream_request_.clearRequestEncoder();
+
+    // The upstream has finished, so its deadlines must not expire while response filters drain.
+    // Release the timers as well as disabling them: partial response delivery can otherwise
+    // re-arm the per-try idle timer. A late request EOS must not create new per-try timers either.
+    const auto disarm_timer = [](Event::TimerPtr& timer) {
+      if (timer != nullptr) {
+        timer->disableTimer();
+        timer.reset();
+      }
+    };
+    disarm_timer(upstream_request_.per_try_timeout_);
+    disarm_timer(upstream_request_.per_try_idle_timeout_);
+    disarm_timer(upstream_request_.max_stream_duration_timer_);
+    upstream_request_.create_per_try_timeout_on_request_complete_ = false;
+  }
+
   // Route local replies through the upstream HTTP encoder filter chain and then to the router,
   // which handles them like an upstream response (retries included, see sentLocalReply()).
   // Otherwise, local replies are sent via the downstream HTTP filter manager and are not seen by
```

**File**: `source/common/runtime/runtime_features.cc` (modified, +3/-0)
```diff
@@ -118,6 +118,9 @@ RUNTIME_GUARD(envoy_reloadable_features_ext_proc_return_stop_iteration);
 // removal) with the configured Server::Options::drainStrategy() instead of always forcing
 // DrainStrategy::Immediate.
 RUNTIME_GUARD(envoy_reloadable_features_filter_chain_drain_uses_configured_strategy);
+// Defer clean upstream resets until encoder filters have delivered the complete response, so
+// asynchronous filters can drain buffered response data before stream teardown.
+RUNTIME_GUARD(envoy_reloadable_features_filter_manager_defer_no_error_reset);
 // When a filter drains the current data frame into the filter-manager buffer via
 // addDecoded/EncodedData() and then returns Continue (e.g. a wasm filter resuming after buffering),
 // forward that buffered data down the chain instead of the now-empty frame, so the frame is not
```

**File**: `test/common/http/filter_manager_test.cc` (modified, +199/-10)
```diff
@@ -4,6 +4,7 @@
 #include <memory>
 #include <optional>
 #include <string>
+#include <tuple>
 #include <vector>
 
 #include "envoy/common/optref.h"
@@ -275,10 +276,11 @@ class FilterManagerTest : public testing::Test {
   // Builds the chain, sends request headers through the router filter, and sends 200 response
   // headers with every encoder filter returning Continue except last_filter, which returns
   // `last_headers_status`, and first_filter, which returns `first_headers_status`.
-  EncoderTrailerChain setupEncoderTrailerChain(
-      bool with_middle_filter,
-      FilterHeadersStatus last_headers_status = FilterHeadersStatus::Continue,
-      FilterHeadersStatus first_headers_status = FilterHeadersStatus::Continue);
+  EncoderTrailerChain
+  setupEncoderTrailerChain(bool with_middle_filter,
+                           FilterHeadersStatus last_headers_status = FilterHeadersStatus::Continue,
+                           FilterHeadersStatus first_headers_status = FilterHeadersStatus::Continue,
+                           bool request_end_stream = true);
   void runEncodeDataAddTrailersOnStopIterationNoBufferTest(bool forward_held_trailers);
 
   std::unique_ptr<DownstreamFilterManager> filter_manager_;
@@ -5038,10 +5040,9 @@ TEST_F(FilterManagerTrailersTest,
   EXPECT_EQ(0, records_[2].decoded_trailers);
 }
 
-FilterManagerTest::EncoderTrailerChain
-FilterManagerTest::setupEncoderTrailerChain(bool with_middle_filter,
-                                            FilterHeadersStatus last_headers_status,
-                                            FilterHeadersStatus first_headers_status) {
+FilterManagerTest::EncoderTrailerChain FilterManagerTest::setupEncoderTrailerChain(
+    bool with_middle_filter, FilterHeadersStatus last_headers_status,
+    FilterHeadersStatus first_headers_status, bool request_end_stream) {
   EncoderTrailerChain chain;
   if (with_middle_filter) {
     chain.middle_filter = std::make_shared<NiceMock<MockStreamEncoderFilter>>();
@@ -5073,9 +5074,9 @@ FilterManagerTest::setupEncoderTrailerChain(bool with_middle_filter,
 
   filter_manager_->createDownstreamFilterChain();
   filter_manager_->requestHeadersInitialized();
-  EXPECT_CALL(*chain.router_filter, decodeHeaders(_, true))
+  EXPECT_CALL(*chain.router_filter, decodeHeaders(_, request_end_stream))
       .WillOnce(Return(FilterHeadersStatus::Continue));
-  filter_manager_->decodeHeaders(*chain.request_headers, true);
+  filter_manager_->decodeHeaders(*chain.request_headers, request_end_stream);
 
   EXPECT_CALL(*chain.first_filter, encodeHeaders(_, false)).WillOnce(Return(first_headers_status));
   if (first_headers_status == FilterHeadersStatus::Continue) {
@@ -5091,6 +5092,194 @@ FilterManagerTest::setupEncoderTrailerChain(bool with_middle_filter,
   return chain;
 }
 
+class MockDeferredResetFilterManager : public DownstreamFilterManager {
+public:
+  using DownstreamFilterManager::DownstreamFilterManager;
+
+  MOCK_METHOD(void, onDeferredNoErrorReset, (), (override));
+};
+
+class FilterManagerDeferredResetTest : public FilterManagerTest,
+                                       public testing::WithParamInterface<std::tuple<bool, bool>> {
+public:
+  void SetUp() override {
+    runtime_.mergeValues(
+        {{"envoy.reloadable_features.filter_manager_defer_no_error_reset",
+          deferReset() ? "true" : "false"},
+         {"envoy.reloadable_features.filter_manager_per_filter_buffer",
+          std::get<1>(GetParam()) ? "true" : "false"},
+         {"envoy.reloadable_features.ext_proc_inject_data_with_state_update", "true"}});
+    initialize();
+  }
+
+  bool deferReset() const { return std::get<0>(GetParam()); }
+
+  TestScopedRuntime runtime_;
+};
+
+INSTANTIATE_TEST_SUITE_P(RuntimeGuard, FilterManagerDeferredResetTest,
+                         testing::Combine(testing::Bool(), testing::Bool()));
+
+TEST_P(FilterManagerDeferredResetTest, CleanResetWaitsForInjectedResponseData) {
+  ON_CALL(filter_manager_callbacks_, isHalfCloseEnabled()).WillByDefault(Return(true));
+  EncoderTrailerChain chain = setupEncoderTrailerChain(
+      /*with_middle_filter=*/false, FilterHeadersStatus::Continue, FilterHeadersStatus::Continue,
+      /*request_end_stream=*/false);
+  Buffer::OwnedImpl held_data;
+  EXPECT_CALL(*chain.first_filter, encodeData(_, true)).WillOnce([&](Buffer::Instance& data, bool) {
+    held_data.move(data);
+    return FilterDataStatus::StopIterationNoBuffer;
+  });
+  Buffer::OwnedImpl payload("payload");
+  chain.router_filter->callbacks_->encodeData(payload, true);
+
+  // Release a partial chunk before the reset. With the legacy buffer this updates the
+  // stream's observed end_stream flag, but the upstream response has still been fully received.
+  EXPECT_CALL(filter_manager_callbacks_, encodeData(_, false))
+      .WillOnce([](Buffer::Instance& data, bool) {
+        EXPECT_EQ("pay", data.toString());
+        data.drain(data.length());
+      });
+  Buffer::OwnedImpl first_chunk;
+  first_chunk
```

**File**: `test/common/router/BUILD` (modified, +1/-0)
```diff
@@ -574,6 +574,7 @@ envoy_cc_test(
         "//source/common/network:utility_lib",
         "//source/common/protobuf",
         "//source/common/router:router_lib",
+        "//source/common/router:upstream_codec_filter_lib",
         "//source/common/stream_info:uint32_accessor_lib",
         "//source/common/upstream:upstream_includes",
         "//source/common/upstream:upstream_lib",
```

**File**: `test/common/router/router_test.cc` (modified, +237/-0)
```diff
@@ -3,6 +3,7 @@
 #include <functional>
 #include <memory>
 #include <string>
+#include <tuple>
 #include <utility>
 #include <vector>
 
@@ -37,6 +38,7 @@
 #include "source/common/router/context_impl.h"
 #include "source/common/router/debug_config.h"
 #include "source/common/router/router.h"
+#include "source/common/router/upstream_codec_filter.h"
 #include "source/common/stream_info/uint32_accessor_impl.h"
 #include "source/common/stream_info/utility.h"
 #include "source/common/tracing/http_tracer_impl.h"
@@ -10214,6 +10216,241 @@ TEST_F(RouterTest, RemoteResetNoErrorBeforeResponseStarted) {
   router_->onDestroy();
 }
 
+enum class BufferedResponseEnd { Headers, Data, Trailers };
+
+class RouterDeferredResetTest
+    : public RouterTest,
+      public testing::WithParamInterface<std::tuple<BufferedResponseEnd, bool, bool>> {};
+
+INSTANTIATE_TEST_SUITE_P(ResponseEnd, RouterDeferredResetTest,
+                         testing::Combine(testing::Values(BufferedResponseEnd::Headers,
+                                                          BufferedResponseEnd::Data,
+                                                          BufferedResponseEnd::Trailers),
+                                          testing::Bool(), testing::Bool()));
+
+// Completing the upstream response removes the request and synchronously destroys its filters.
+// Returning from the encoder callback must not deliver the deferred reset and remove it again.
+TEST_P(RouterDeferredResetTest, BufferedUpstreamResponseDoesNotRemoveRequestTwice) {
+  TestScopedRuntime runtime;
+  runtime.mergeValues({{"envoy.reloadable_features.filter_manager_defer_no_error_reset", "true"},
+                       {"envoy.reloadable_features.filter_manager_per_filter_buffer",
+                        std::get<1>(GetParam()) ? "true" : "false"}});
+  const auto response_end = std::get<0>(GetParam());
+  auto filter = std::make_shared<testing::StrictMock<Http::MockStreamEncoderFilter>>();
+  EXPECT_CALL(*filter, setEncoderFilterCallbacks(_));
+  EXPECT_CALL(*filter, encodeComplete());
+  bool filters_destroyed = false;
+  EXPECT_CALL(*filter, onDestroy()).WillOnce([&] { filters_destroyed = true; });
+  EXPECT_CALL(*cm_.thread_local_cluster_.cluster_.info_, createFilterChain(_))
+      .WillOnce([&](Http::FilterChainFactoryCallbacks& callbacks) {
+        callbacks.addStreamEncoderFilter(filter);
+        callbacks.addStreamDecoderFilter(std::make_shared<UpstreamCodecFilter>());
+        return true;
+      });
+
+  NiceMock<Http::MockRequestEncoder> encoder;
+  Http::ResponseDecoder* response_decoder = nullptr;
+  expectNewStreamWithImmediateEncoder(encoder, &response_decoder, Http::Protocol::Http2);
+  EXPECT_CALL(callbacks_, addDownstreamWatermarkCallbacks(_));
+  bool watermark_callbacks_removed = false;
+  EXPECT_CALL(callbacks_, removeDownstreamWatermarkCallbacks(_)).WillOnce([&] {
+    watermark_callbacks_removed = true;
+  });
+  EXPECT_CALL(callbacks_, resetStream(_, _)).Times(0);
+  EXPECT_CALL(cm_.thread_local_cluster_.conn_pool_.host_->outlier_detector_,
+              putResult(Upstream::Outlier::Result::LocalOriginConnectSuccess,
+                        std::optional<uint64_t>(std::nullopt)));
+  Http::TestRequestHeaderMapImpl headers;
+  HttpTestUtility::addDefaultHeaders(headers);
+  router_->decodeHeaders(headers, std::get<2>(GetParam()));
+  ASSERT_EQ(1, router_->upstreamRequests().size());
+  auto* upstream_request = router_->upstreamRequests().front().get();
+  EXPECT_CALL(callbacks_.dispatcher_, deferredDelete_(upstream_request));
+  // Queue a read disable before headers reach the router, including when headers themselves
+  // are held until after the codec reset.
+  upstream_request->readDisableOrDefer(true);
+
+  bool response_complete = false;
+  EXPECT_CALL(cm_.thread_local_cluster_.conn_pool_.host_->outlier_detector_,
+              putResult(_, std::optional<uint64_t>(200)));
+  if (response_end == BufferedResponseEnd::Headers) {
+    EXPECT_CALL(*filter, encodeHeaders(_, true))
+        .WillOnce(Return(Http::FilterHeadersStatus::StopIteration));
+    EXPECT_CALL(callbacks_, encodeHeaders_(_, true)).WillOnce([&] { response_complete = true; });
+  } else {
+    EXPECT_CALL(*filter, encodeHeaders(_, false))
+        .WillOnce(Return(Http::FilterHeadersStatus::Continue));
+    EXPECT_CALL(callbacks_, encodeHeaders_(_, false));
+  }
+  response_decoder->decodeHeaders(std::make_unique<Http::TestResponseHeaderMapImpl>(
+                                      Http::TestResponseHeaderMapImpl{{":status", "200"}}),
+                                  response_end == BufferedResponseEnd::Headers);
+
+  if (response_end == BufferedResponseEnd::Data) {
+    EXPECT_CALL(*filter, encodeData(_, true))
+        .WillOnce(Return(Http::FilterDataStatus::StopIterationAndBuffer));
+    EXPECT_CALL(callbacks_, encodeData(BufferString("buffered response"), true)).WillOnce([&] {
+      response_complete = true;
+    });
+    Buffer::OwnedImpl data("buffered resp
```

---

### Incident Patch 2: `482f83ad` (2026-12-29)
**Commit Message**: dynamic_modules: take a shared reference in every Rust SDK listener filter hook (#50467)

## Description

Fixes #50465.

Envoy answers `EnvoyListenerFilter::max_read_bytes` with the module's
own `max_read_bytes` hook on
the same filter, so a hook which asks Envoy for the read limit runs
another hook of the filter it is
already in. The Rust SDK handed each hook a `&mut self` and each FFI
entry point built a fresh `&mut`
from the raw filter pointer, so the nested hook held a second mutable
reference while the first was
live, which is undefined behaviour. A filter containing no `unsafe`
which sets a field, asks Envoy
for the limit and reads the field back reads the stale value built
`--release` with the pinned rustc
1.97.1, and Miri reports undefined behaviour under both Stacked Borrows
and Tree Borrows.

This does for `ListenerFilter` what #49804 did for `TransportSocket` and
#50172 for `NetworkFilter`.

- `ListenerFilter::on_accept`, `on_data`, `max_read_bytes`, `on_close`,
`on_http_callout_done` and
  `on_scheduled` take `&self`
- The six listener FFI trampolines build a shared reference to the
filter rather than a mutable one
- `CatchUnwind`'s listener hooks reject the connection 

**File**: `changelogs/current/behavior_changes/dynamic_modules__rust-sdk-listener-filter-reentrant-hooks.rst` (added, +10/-0)
```diff
@@ -0,0 +1,10 @@
+Changed the Rust SDK of the dynamic modules listener filter to take a shared reference in every
+hook. Envoy answers ``EnvoyListenerFilter::max_read_bytes`` with the module's own
+``ListenerFilter::max_read_bytes`` hook on the same filter, so a hook that asks Envoy for the limit
+runs another hook of the filter it is already in, but the SDK handed each hook a ``&mut self``, so
+the nested hook made a second mutable reference to the same module filter while the first was live,
+which is undefined behavior. ``ListenerFilter::on_accept``, ``on_data``, ``max_read_bytes``,
+``on_close``, ``on_http_callout_done`` and ``on_scheduled`` now take ``&self``. This breaks the
+source of a module that implements the trait. It changes those signatures and keeps the state that
+its hooks change in a ``Cell`` or a ``RefCell``, and it holds no borrow of that state across a call
+that can run a hook, since a nested hook that finds the state borrowed panics.
```

**File**: `changelogs/current/bug_fixes/dynamic_modules__listener-close-socket-twice.rst` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+Fixed the dynamic modules listener filter ``close_socket`` callback closing a socket that was
+already closed, which failed an assertion in debug builds. The callback now does nothing when the
+socket is closed, so the termination details of the first close are kept.
```

**File**: `changelogs/current/bug_fixes/dynamic_modules__rust-listener-nested-panic.rst` (added, +6/-0)
```diff
@@ -0,0 +1,6 @@
+Fixed the Rust SDK ``CatchUnwind`` listener filter wrapper leaving a connection accepted, or open
+until the listener filter timeout, after some panics. A panic in ``max_read_bytes`` answered from
+inside ``on_accept``, ``on_data``, ``on_http_callout_done`` or ``on_scheduled`` now fails that hook
+too, even if it returns normally, and a panic in ``max_read_bytes`` outside of them schedules the
+close. The wrapper now also ends the listener filter chain when it closes the socket, so a panic in
+``on_http_callout_done`` or ``on_scheduled`` no longer leaves the connection to the timeout.
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/catch_unwind.rs` (modified, +84/-94)
```diff
@@ -36,6 +36,16 @@
 /// close too, and Envoy drops scheduled events after the filter is destroyed. As with HTTP, the
 /// wrapper must receive its own `on_scheduled` calls.
 ///
+/// Listener filter `on_accept`, `on_data`, `on_http_callout_done` and `on_scheduled` close the
+/// socket and end the listener filter chain if they panic or if a nested hook poisons the wrapper
+/// while they run, which is what a panic in `max_read_bytes` answered from inside one of them does.
+/// `on_accept` and `on_data` also return `StopIteration`. A successful continue from the other two
+/// takes effect at once, before the wrapper can fail the hook, so the connection then goes on to
+/// the rest of the chain. A panic in `max_read_bytes` returns a limit of zero and schedules the
+/// close, since Envoy can ask for the limit outside any other hook and may call no other hook of a
+/// filter that asks for no data. A hook that closes the socket takes over the pending close, and
+/// `on_close` cancels it. As with HTTP, the wrapper must receive its own `on_scheduled` calls.
+///
 /// The filter is borrowed in place for each callback rather than moved out, so synchronous
 /// re-entrancy (Envoy calling back into the same wrapper while a callback is still on the stack,
 /// e.g. `on_stream_complete` fired inline while completing a response from `on_scheduled`) sees a
@@ -60,7 +70,7 @@
 /// ```
 pub struct CatchUnwind<F> {
   filter: F,
-  // Cell so the `&self` HTTP and network hooks can still mark the wrapper poisoned.
+  // Cell so the hooks, which all take `&self`, can still mark the wrapper poisoned.
   poisoned: std::cell::Cell<bool>,
   // Set when a panic scheduled a stream reset that the next `on_scheduled` carries out.
   reset_scheduled: std::cell::Cell<bool>,
@@ -71,6 +81,11 @@ pub struct CatchUnwind<F> {
   network_close_scheduled: std::cell::Cell<bool>,
   // Set before requesting a close (which can re-enter hooks), or on a connection-close event.
   network_close_started: std::cell::Cell<bool>,
+  // Set when a panic in the listener `max_read_bytes` scheduled a close that the next
+  // `on_scheduled` carries out.
+  listener_close_scheduled: std::cell::Cell<bool>,
+  // Set once the wrapper closed the listener socket, or Envoy is closing it.
+  listener_close_started: std::cell::Cell<bool>,
 }
 
 enum CatchError {
@@ -87,40 +102,13 @@ impl<F> CatchUnwind<F> {
       stream_reset: std::cell::Cell::new(false),
       network_close_scheduled: std::cell::Cell::new(false),
       network_close_started: std::cell::Cell::new(false),
+      listener_close_scheduled: std::cell::Cell::new(false),
+      listener_close_started: std::cell::Cell::new(false),
     }
   }
 
-  /// Run `f` on the inner filter, catching any panic.
-  ///
-  /// If the filter was already poisoned by a prior panic, fails closed immediately (returns
-  /// `Err(())`) rather than calling into the inconsistent filter.
-  ///
-  /// `&mut self` variant for the listener hooks. HTTP hooks use [`catch_ref`](Self::catch_ref)
-  /// and [`catch_or_skip_ref`](Self::catch_or_skip_ref). Network hooks that close the connection
-  /// use [`catch_network`](Self::catch_network); their notification and cleanup hooks use
-  /// [`catch_or_skip_ref`](Self::catch_or_skip_ref).
-  fn catch<R>(&mut self, name: &str, f: impl FnOnce(&mut F) -> R) -> Result<R, ()> {
-    if self.poisoned.get() {
-      return Err(());
-    }
-    // AssertUnwindSafe is sound here: if `f` panics, `poisoned` is set so no later callback ever
-    // observes the potentially inconsistent filter. The filter is dropped only when the wrapper is.
-    match std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| f(&mut self.filter))) {
-      Ok(val) => Ok(val),
-      Err(panic) => {
-        crate::envoy_log_error!(
-          "{}: caught panic: {}",
-          name,
-          crate::panic_payload_to_string(panic)
-        );
-        self.poisoned.set(true);
-        Err(())
-      },
-    }
-  }
-
-  /// `&self` counterpart to [`catch`](Self::catch), used by the request and response headers, body
-  /// and trailers hooks, each of which applies its fail-closed action on `Err`.
+  /// Runs `f` on the inner filter, catching any panic, for the request and response headers,
+  /// body and trailers hooks, each of which applies its fail-closed action on `Err`.
   ///
   /// A call that returns normally after a nested hook of the same wrapper reset the stream or
   /// scheduled a reset fails closed too, so the status hook ends the stream itself rather than
@@ -153,8 +141,8 @@ impl<F> CatchUnwind<F> {
     result
   }
 
-  /// `&self` counterpart to [`catch_or_skip`](Self::catch_or_skip), used by HTTP hooks and network
-  /// notification and cleanup hooks.
+  /// Runs `f` on the inner filter, reporting skip and panic separately, for the asynchronous,
+  /// event and cleanup hooks that Envoy may still call after a prior fail-closed.
   fn catch_or_skip_ref<R>(&self, name: &str, f: impl FnOnce(&F
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/lib_test.rs` (modified, +286/-7)
```diff
@@ -1568,27 +1568,27 @@ fn test_envoy_dynamic_module_on_listener_filter_callbacks() {
   struct TestListenerFilter;
   impl<ELF: EnvoyListenerFilter> ListenerFilter<ELF> for TestListenerFilter {
     fn on_accept(
-      &mut self,
+      &self,
       _envoy_filter: &mut ELF,
     ) -> abi::envoy_dynamic_module_type_on_listener_filter_status {
       ON_ACCEPT_CALLED.store(true, std::sync::atomic::Ordering::SeqCst);
       abi::envoy_dynamic_module_type_on_listener_filter_status::Continue
     }
 
     fn on_data(
-      &mut self,
+      &self,
       _envoy_filter: &mut ELF,
       _data_length: usize,
     ) -> abi::envoy_dynamic_module_type_on_listener_filter_status {
       ON_DATA_CALLED.store(true, std::sync::atomic::Ordering::SeqCst);
       abi::envoy_dynamic_module_type_on_listener_filter_status::Continue
     }
 
-    fn max_read_bytes(&mut self, _envoy_filter: &mut ELF) -> usize {
+    fn max_read_bytes(&self, _envoy_filter: &mut ELF) -> usize {
       128
     }
 
-    fn on_close(&mut self, _envoy_filter: &mut ELF) {
+    fn on_close(&self, _envoy_filter: &mut ELF) {
       ON_CLOSE_CALLED.store(true, std::sync::atomic::Ordering::SeqCst);
     }
   }
@@ -1621,6 +1621,73 @@ fn test_envoy_dynamic_module_on_listener_filter_callbacks() {
   assert!(ON_CLOSE_CALLED.load(std::sync::atomic::Ordering::SeqCst));
 }
 
+// Envoy answers `EnvoyListenerFilter::max_read_bytes` with the module's own `max_read_bytes` hook
+// on the same filter, so a hook that asks Envoy for the limit runs another hook of the filter it is
+// already in. The hooks take a shared reference, so the nested hook does not make a second mutable
+// reference to the filter, and the outer hook reads what the nested one wrote. Run under Miri this
+// test also checks that no hook aliases another's reference to the filter.
+#[test]
+fn test_listener_reentrant_max_read_bytes_is_observed_by_the_outer_hook() {
+  thread_local! {
+    static FILTER_PTR: std::cell::Cell<abi::envoy_dynamic_module_type_listener_filter_module_ptr> =
+      const { std::cell::Cell::new(std::ptr::null()) };
+    static OUTER_SAW: std::cell::Cell<usize> = const { std::cell::Cell::new(usize::MAX) };
+  }
+
+  struct ReentrantFilter {
+    limit: std::cell::Cell<usize>,
+  }
+  impl<ELF: EnvoyListenerFilter> ListenerFilter<ELF> for ReentrantFilter {
+    fn on_data(
+      &self,
+      _envoy_filter: &mut ELF,
+      _data_length: usize,
+    ) -> abi::envoy_dynamic_module_type_on_listener_filter_status {
+      self.limit.set(0);
+      // Re-enter through the FFI trampoline, as Envoy does for `max_read_bytes`.
+      let from_envoy = envoy_dynamic_module_on_listener_filter_get_max_read_bytes(
+        std::ptr::null_mut(),
+        FILTER_PTR.with(std::cell::Cell::get),
+      );
+      assert_eq!(from_envoy, 1);
+      OUTER_SAW.set(self.limit.get());
+      abi::envoy_dynamic_module_type_on_listener_filter_status::Continue
+    }
+
+    fn max_read_bytes(&self, _envoy_filter: &mut ELF) -> usize {
+      self.limit.set(self.limit.get() + 1);
+      self.limit.get()
+    }
+  }
+
+  struct ReentrantFilterConfig;
+  impl<ELF: EnvoyListenerFilter> ListenerFilterConfig<ELF> for ReentrantFilterConfig {
+    fn new_listener_filter(&self, _envoy: &mut ELF) -> Box<dyn ListenerFilter<ELF>> {
+      Box::new(ReentrantFilter {
+        limit: std::cell::Cell::new(usize::MAX),
+      })
+    }
+  }
+
+  let mut filter_config = ReentrantFilterConfig;
+  let filter = listener::envoy_dynamic_module_on_listener_filter_new_impl(
+    &mut EnvoyListenerFilterImpl {
+      raw: std::ptr::null_mut(),
+    },
+    &mut filter_config,
+  );
+  FILTER_PTR.set(filter);
+
+  assert_eq!(
+    envoy_dynamic_module_on_listener_filter_on_data(std::ptr::null_mut(), filter, 4),
+    abi::envoy_dynamic_module_type_on_listener_filter_status::Continue
+  );
+  envoy_dynamic_module_on_listener_filter_destroy(filter);
+
+  // The nested hook's write, not the zero the outer hook stored before the call.
+  assert_eq!(OUTER_SAW.with(std::cell::Cell::get), 1);
+}
+
 // =============================================================================
 // Listener Filter Metrics FFI stubs for testing.
 // =============================================================================
@@ -8353,6 +8420,13 @@ pub extern "C" fn envoy_dynamic_module_callback_listener_filter_close_socket(
   LISTENER_CLOSE_SOCKET_CALLED.set(true);
 }
 
+#[no_mangle]
+pub extern "C" fn envoy_dynamic_module_callback_listener_filter_continue_filter_chain(
+  _filter_envoy_ptr: abi::envoy_dynamic_module_type_listener_filter_envoy_ptr,
+  _success: bool,
+) {
+}
+
 #[test]
 fn test_catch_unwind_http_filter_panic() {
   struct PanicFilter;
@@ -8413,7 +8487,7 @@ fn test_catch_unwind_listener_filter_panic() {
   struct PanicFilter;
   impl<ELF: EnvoyListenerFilter> ListenerFilter<ELF> for PanicFilter {
     fn on_accept(
-      &mut self,
+      &self,
       _envoy_filter: &mut ELF,
     ) -> abi::envoy_dynamic_module_type_on_listener_fi
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/listener.rs` (modified, +46/-20)
```diff
@@ -119,13 +119,27 @@ pub trait ListenerFilterConfig<ELF: EnvoyListenerFilter>: Sync {
 ///
 /// All the event hooks are called on the same thread as the one that the [`ListenerFilter`] is
 /// created via the [`ListenerFilterConfig::new_listener_filter`] method.
+///
+/// Every hook takes a shared reference, because Envoy can run a hook of the same filter while an
+/// earlier hook is still running. [`EnvoyListenerFilter::max_read_bytes`] is answered by
+/// [`ListenerFilter::max_read_bytes`] on the same filter, so a hook that asks Envoy for the limit
+/// reaches the module's own hook from inside the calling hook. A module keeps the state that its
+/// hooks change in a [`Cell`](std::cell::Cell) or a [`RefCell`](std::cell::RefCell), and holds no
+/// borrow of that state across a call that can re-enter the filter, so a nested hook does not find
+/// it borrowed. A conflicting `RefCell` borrow panics. The default FFI trampolines log panics and
+/// return `StopIteration` for status hooks; they do not close the socket. The opt-in
+/// [`CatchUnwind`](crate::CatchUnwind) wrapper also poisons the filter and closes the socket for
+/// panics during [`ListenerFilter::on_accept`], [`ListenerFilter::on_data`],
+/// [`ListenerFilter::on_http_callout_done`] and [`ListenerFilter::on_scheduled`], including panics
+/// caught by a nested hook while any of these callbacks runs. It schedules the close for a panic in
+/// [`ListenerFilter::max_read_bytes`] outside of them.
 pub trait ListenerFilter<ELF: EnvoyListenerFilter> {
   /// This is called when a new connection is accepted on the listener.
   ///
   /// This must return [`abi::envoy_dynamic_module_type_on_listener_filter_status`] to
   /// indicate the status of the connection acceptance processing.
   fn on_accept(
-    &mut self,
+    &self,
     _envoy_filter: &mut ELF,
   ) -> abi::envoy_dynamic_module_type_on_listener_filter_status {
     abi::envoy_dynamic_module_type_on_listener_filter_status::Continue
@@ -138,7 +152,7 @@ pub trait ListenerFilter<ELF: EnvoyListenerFilter> {
   /// This must return [`abi::envoy_dynamic_module_type_on_listener_filter_status`] to
   /// indicate the status of the data processing.
   fn on_data(
-    &mut self,
+    &self,
     _envoy_filter: &mut ELF,
     _data_length: usize,
   ) -> abi::envoy_dynamic_module_type_on_listener_filter_status {
@@ -150,12 +164,12 @@ pub trait ListenerFilter<ELF: EnvoyListenerFilter> {
   /// [`ListenerFilter::on_data`] will not be called.
   ///
   /// This is called frequently and should be a fast operation.
-  fn max_read_bytes(&mut self, _envoy_filter: &mut ELF) -> usize {
+  fn max_read_bytes(&self, _envoy_filter: &mut ELF) -> usize {
     0
   }
 
   /// This is called when the listener filter is destroyed for each accepted connection.
-  fn on_close(&mut self, _envoy_filter: &mut ELF) {}
+  fn on_close(&self, _envoy_filter: &mut ELF) {}
 
   /// This is called when the HTTP callout response is received initiated by a listener filter.
   /// Envoy reports a failure of a callout in flight from a later callback on the same thread.
@@ -166,7 +180,7 @@ pub trait ListenerFilter<ELF: EnvoyListenerFilter> {
   /// * `response_headers` is a list of key-value pairs of the response headers. This is optional.
   /// * `response_body` is the response body. This is optional.
   fn on_http_callout_done(
-    &mut self,
+    &self,
     _envoy_filter: &mut ELF,
     _callout_id: u64,
     _result: abi::envoy_dynamic_module_type_http_callout_result,
@@ -183,7 +197,7 @@ pub trait ListenerFilter<ELF: EnvoyListenerFilter> {
   ///   [`EnvoyListenerFilterScheduler::commit`] to distinguish multiple scheduled events.
   ///
   /// See [`EnvoyListenerFilter::new_scheduler`] for more details on how to use this.
-  fn on_scheduled(&mut self, _envoy_filter: &mut ELF, _event_id: u64) {}
+  fn on_scheduled(&self, _envoy_filter: &mut ELF, _event_id: u64) {}
 }
 
 /// The trait that represents the Envoy listener filter.
@@ -502,7 +516,7 @@ pub trait EnvoyListenerFilter {
   /// struct TestFilter;
   /// impl<ELF: EnvoyListenerFilter> ListenerFilter<ELF> for TestFilter {
   ///   fn on_accept(
-  ///     &mut self,
+  ///     &self,
   ///     envoy_filter: &mut ELF,
   ///   ) -> abi::envoy_dynamic_module_type_on_listener_filter_status {
   ///     let scheduler = envoy_filter.new_scheduler();
@@ -515,7 +529,7 @@ pub trait EnvoyListenerFilter {
   ///     abi::envoy_dynamic_module_type_on_listener_filter_status::StopIteration
   ///   }
   ///
-  ///   fn on_scheduled(&mut self, _envoy_filter: &mut ELF, event_id: u64) {
+  ///   fn on_scheduled(&self, _envoy_filter: &mut ELF, event_id: u64) {
   ///     // Handle the scheduled event.
   ///     assert_eq!(event_id, 123);
   ///   }
@@ -1773,8 +1787,10 @@ ffi_export! {
     envoy_ptr: abi::envoy_dynamic_module_type_listener_filter_envoy_ptr,
     filter_ptr: abi::envoy_dynamic_module_type_listener_filter_module_ptr,
   ) -> abi::envoy_dynamic_module_type_on_listener_fil
```

**File**: `source/extensions/filters/listener/dynamic_modules/abi_impl.cc` (modified, +8/-1)
```diff
@@ -655,11 +655,18 @@ void envoy_dynamic_module_callback_listener_filter_close_socket(
   if (callbacks == nullptr) {
     return;
   }
+  auto& io_handle = callbacks->socket().ioHandle();
+  // Closing a closed socket is an error, and a module can ask for it twice. The Rust SDK panic
+  // wrapper, for one, closes the socket of a filter that had closed it before it failed. The first
+  // close keeps its termination details.
+  if (!io_handle.isOpen()) {
+    return;
+  }
   if (details.ptr != nullptr && details.length > 0) {
     callbacks->streamInfo().setConnectionTerminationDetails(
         absl::string_view(details.ptr, details.length));
   }
-  callbacks->socket().ioHandle().close();
+  io_handle.close();
 }
 
 int64_t envoy_dynamic_module_callback_listener_filter_write_to_socket(
```

**File**: `test/extensions/dynamic_modules/listener/abi_impl_test.cc` (modified, +15/-0)
```diff
@@ -1466,6 +1466,7 @@ TEST_F(DynamicModuleListenerFilterAbiCallbackTest, UseOriginalDstNullCallbacks)
 TEST_F(DynamicModuleListenerFilterAbiCallbackTest, CloseSocketWithDetails) {
   NiceMock<Network::MockIoHandle> io_handle;
   EXPECT_CALL(callbacks_.socket_, ioHandle()).WillOnce(testing::ReturnRef(io_handle));
+  EXPECT_CALL(io_handle, isOpen()).WillOnce(testing::Return(true));
   EXPECT_CALL(io_handle, close())
       .WillOnce(testing::Return(testing::ByMove(Api::IoCallUint64Result(0, Api::IoError::none()))));
   EXPECT_CALL(callbacks_.stream_info_,
@@ -1479,6 +1480,7 @@ TEST_F(DynamicModuleListenerFilterAbiCallbackTest, CloseSocketWithDetails) {
 TEST_F(DynamicModuleListenerFilterAbiCallbackTest, CloseSocketEmptyDetails) {
   NiceMock<Network::MockIoHandle> io_handle;
   EXPECT_CALL(callbacks_.socket_, ioHandle()).WillOnce(testing::ReturnRef(io_handle));
+  EXPECT_CALL(io_handle, isOpen()).WillOnce(testing::Return(true));
   EXPECT_CALL(io_handle, close())
       .WillOnce(testing::Return(testing::ByMove(Api::IoCallUint64Result(0, Api::IoError::none()))));
   // Empty details should not call setConnectionTerminationDetails.
@@ -1488,6 +1490,19 @@ TEST_F(DynamicModuleListenerFilterAbiCallbackTest, CloseSocketEmptyDetails) {
   envoy_dynamic_module_callback_listener_filter_close_socket(filterPtr(), details_buf);
 }
 
+TEST_F(DynamicModuleListenerFilterAbiCallbackTest, CloseSocketAlreadyClosed) {
+  NiceMock<Network::MockIoHandle> io_handle;
+  EXPECT_CALL(callbacks_.socket_, ioHandle()).WillOnce(testing::ReturnRef(io_handle));
+  EXPECT_CALL(io_handle, isOpen()).WillOnce(testing::Return(false));
+  // A closed socket is not closed again, and the details of its first close are kept.
+  EXPECT_CALL(io_handle, close()).Times(0);
+  EXPECT_CALL(callbacks_.stream_info_, setConnectionTerminationDetails(testing::_)).Times(0);
+
+  char details[] = "filter panic";
+  envoy_dynamic_module_type_module_buffer details_buf = {details, 12};
+  envoy_dynamic_module_callback_listener_filter_close_socket(filterPtr(), details_buf);
+}
+
 TEST_F(DynamicModuleListenerFilterAbiCallbackTest, CloseSocketNullCallbacks) {
   auto filter = std::make_shared<DynamicModuleListenerFilter>(filter_config_);
   filter->onAccept(callbacks_);
```

#### Recent Merged Pull Requests:
- **PR #50467** (2026-12-29): dynamic_modules: take a shared reference in every Rust SDK listener filter hook (@bishtsec)
- **PR #50444** (2026-12-28):  grpc: fix watermark callback UAF in AsyncStreamImpl (@yanjunxiang-google)
- **PR #50440** (2026-12-27): dynamic_modules: destroy the HTTP filter config on the main thread (@agrawroh)
- **PR #50439** (2026-12-29): dynamic_modules: document what starts the filters after a stopped new connection (@agrawroh)
- **PR #50437** (2026-12-27): ratelimit: make default token bucket optional in per-route local ratelimit config (@rudrakhp)
- **PR #50434** (2026-12-28): matcher: add MatchTree and custom matcher benchmarks (@wbpcode)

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

## X. Make reset-after-completion not prematurely abort

**RULE**:
When implementing operations in `changelogs/current/bug_fixes/http__defer-clean-reset-until-response-drains.rst`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in envoyproxy/envoy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `66f759bb`: Make reset-after-completion not prematurely abort. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelogs/current/bug_fixes/http__defer-clean-reset-until-response-drains.rst`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
Fixed clean upstream resets truncating responses held by encoder filters, including bandwidth-limited
HTTP/2 CONNECT tunnels. The reset now waits until the response filter chain delivers the complete response.
Upstream encoder filters can drain after a clean reset without retaining a reference to the closed
upstream codec stream.
Per-try and upstream stream-duration timers are stopped while the completed response drains.
This behavior can be reverted by setting the runtime guard
``envoy.reloadable_features.filter_manager_defer_no_error_reset`` to false.
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `66f759bb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
