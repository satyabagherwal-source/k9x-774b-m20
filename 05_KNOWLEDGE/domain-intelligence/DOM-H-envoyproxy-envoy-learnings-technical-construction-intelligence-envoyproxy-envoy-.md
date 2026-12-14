# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: envoyproxy-envoy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "envoyproxy-envoy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T05:02:37.175Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-envoyproxy-envoy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [envoyproxy-envoy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T05:02:37.175Z`  
> **Learning ID**: `LEARN-EVO-envoyproxy-envoy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from envoyproxy-envoy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/envoyproxy-envoy-learnings.md`  
> **Source**: github ([https://github.com/envoyproxy/envoy](https://github.com/envoyproxy/envoy))  
> **Source Version**: `50c8e1be`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T05:02:29.602Z  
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
> **Harvest Timestamp**: 2026-12-14T05:02:29.598Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `envoyproxy/envoy`
- **Description**: Cloud-native high-performance edge/middle/service proxy
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: Cargo.toml, go.mod, README.md
- **Stars / Engagement**: 29375 stars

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
- **Issue #49979** (2026-12-11): **Assertion failure in CustomInlineHeaderRegistry::registerInlineHeader during server_fuzz_test fuzzing**
  *Symptoms*: [crash_inline_headers.zip](https://github.com/user-attachments/files/36063551/crash_inline_headers.zip)  Originally reported by @evdakim1234  ----------  ### Summary  During fuzz testing of Envoy v1.34.4 with ClusterFuzzLite and UndefinedBehaviorSanitizer (UBSan), an assertion failure was observed in the server_fuzz_test target.  The failure occurs in CustomInlineHeaderRegistry::registerInlineHeader() when the code attempts to register an inline HTTP header after the corresponding registry has already been finalized.  The observed behavior causes the fuzz target to abort. It is currently unclear whether this issue is limited to the fuzzing environment or can also occur during normal Envoy operation.  ### Details  Description  During fuzz testing of Envoy v1.34.4 using ClusterFuzzLite with UBSan, the server_fuzz_test target encountered an assertion failure in the custom inline HTTP header registration mechanism.  The failure occurs in CustomInlineHeaderRegistry::registerInlineHeader():  Source: envoy/http/header_map.h  Assertion:  ASSERT(!mutableFinalized<type>());  This assertion ensures that no additional inline headers are registered after the registry has been finalized.  Observed behavior  The fuzz target aborts when an attempt is made to register an inline header while the corresponding registry is already in the finalized state.  Possible cause  One possible explanation is related to repeated initialization of Envoy server instances within the same fuzzing process.  The

- **Issue #49767** (2026-12-13): **custom_response: LocalResponsePolicy with preserve_response_code_details reads freed memory (corrupted %RESPONSE_CODE_DETAILS%)**
  *Symptoms*: First reported privately (GHSA-cc79-j73r-87xq). The maintainers confirmed the bug and the suggested fix, and asked for a public issue because the `custom_response` filter and the `LocalResponsePolicy` extension are `wip` and outside the security process. ---  *Description*:  When the `envoy.filters.http.custom_response` filter replaces a local reply using a `LocalResponsePolicy` with `preserve_response_code_details: true`, the access-log value of `%RESPONSE_CODE_DETAILS%` is corrupted: the first 8 bytes of the original details are replaced by what looks like a heap address, and the rest of the original string follows.  - Expected: `rbac_access_denied_matched_policy[DENY]` - Actual: `À[µ?Wp\u0000\u0000ess_denied_matched_policy[DENY]`  In a minimal reproduction (below) it happens on **150 of 150** requests denied by RBAC on a route whose 403 is rewritten by the custom response. On a larger deployment we also saw it on upstream resets: `upstream_reset_before_response_started{connection_termination}` logged as `<8 bytes>_reset_before_response_started{connection_termination}`.  **Analysis.** `source/extensions/http/custom_response/local_response_policy/local_response_policy.cc`, `LocalResponsePolicy::encodeHeaders()` (added by #46600), identical on `main` as of 2026-12-02:  ```cpp   // Resolve details before sendLocalReply, which overwrites response_code_details.   absl::string_view details;   if (response_code_details_.has_value()) {     details = *response_code_details_;   } els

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

### Incident Patch 1: `50c8e1be` (2026-12-14)
**Commit Message**: stats: test and fix a race for histogram destruction (#49937)

Commit Message: fix histogram use-after-free in
ThreadLocalStoreImpl::shutdownThreading()
Additional Description: When iterating on #49906 , Copilot found this
pre-existing race. This PR breaks it out as a separate fix.

Fixes a use-after-free in `ThreadLocalStoreImpl::shutdownThreading()`
when `ParentHistogramImpl` instances are released during shutdown.

Previously, `shutdownThreading()` set `shutting_down_ = true` without
holding `hist_mutex_` and then cleared
`central_cache_entries_to_cleanup_` before locking `hist_mutex_` to mark
and clear `histogram_set_`:

1. `shutting_down_ = true` is written before `hist_mutex_` is acquired.
2. Either `central_cache_entries_to_cleanup_.clear()` (on the main
thread) or a concurrent thread dropping the last reference to a
`ParentHistogramImpl` enters
`ThreadLocalStoreImpl::decHistogramRefCount()`, observes `shutting_down_
== true`, skips `histogram_set_.erase()`, and frees the
`ParentHistogramImpl`.
3. `shutdownThreading()` then acquires `hist_mutex_` and iterates
`histogram_set_`, calling `histogram->setShuttingDown(true)` on the
freed pointer.

This change moves the `hist_mutex

**File**: `source/common/stats/thread_local_store.cc` (modified, +19/-10)
```diff
@@ -28,6 +28,7 @@ namespace Stats {
 const char ThreadLocalStoreImpl::DeleteScopeSync[] = "delete-scope";
 const char ThreadLocalStoreImpl::IterateScopeSync[] = "iterate-scope";
 const char ThreadLocalStoreImpl::MainDispatcherCleanupSync[] = "main-dispatcher-cleanup";
+const char ThreadLocalStoreImpl::ShutdownThreadingSync[] = "shutdown-threading";
 
 ThreadLocalStoreImpl::ThreadLocalStoreImpl(Allocator& alloc)
     : alloc_(alloc), tag_producer_(std::make_unique<TagProducerImpl>()),
@@ -284,9 +285,25 @@ void ThreadLocalStoreImpl::initializeThreading(Event::Dispatcher& main_thread_di
 }
 
 void ThreadLocalStoreImpl::shutdownThreading() {
-  // This will block both future cache fills as well as cache flushes.
-  shutting_down_ = true;
   ASSERT(!tls_.has_value() || tls_->isShutdown());
+  sync_.syncPoint(ShutdownThreadingSync);
+
+  // Set shutting_down_ and mark/clear histogram_set_ together under hist_mutex_
+  // so neither central_cache_entries_to_cleanup_.clear() below nor a concurrent
+  // thread releasing the final ParentHistogramImpl reference can observe
+  // shutting_down_ == true, skip erasing from histogram_set_, and free the
+  // histogram before the loop below marks it as shutting down.
+  {
+    Thread::LockGuard lock(hist_mutex_);
+    // This will block both future cache fills as well as cache flushes.
+    shutting_down_ = true;
+    for (ParentHistogramImpl* histogram : histogram_set_) {
+      histogram->setShuttingDown(true);
+    }
+    histogram_set_.clear();
+    sinked_histograms_.clear();
+    histograms_to_cleanup_.clear();
+  }
 
   // We can't call runOnAllThreads here as global threading has already been shutdown. It is okay
   // to simply clear the scopes and central cache entries here as they will be cleaned up during
@@ -296,14 +313,6 @@ void ThreadLocalStoreImpl::shutdownThreading() {
     scopes_to_cleanup_.clear();
     central_cache_entries_to_cleanup_.clear();
   }
-
-  Thread::LockGuard lock(hist_mutex_);
-  for (ParentHistogramImpl* histogram : histogram_set_) {
-    histogram->setShuttingDown(true);
-  }
-  histogram_set_.clear();
-  sinked_histograms_.clear();
-  histograms_to_cleanup_.clear();
 }
 
 void ThreadLocalStoreImpl::mergeHistograms(PostMergeCb merge_complete_cb) {
```

**File**: `source/common/stats/thread_local_store.h` (modified, +1/-0)
```diff
@@ -166,6 +166,7 @@ class ThreadLocalStoreImpl : Logger::Loggable<Logger::Id::stats>, public StoreRo
   static const char DeleteScopeSync[];
   static const char IterateScopeSync[];
   static const char MainDispatcherCleanupSync[];
+  static const char ShutdownThreadingSync[];
 
   explicit ThreadLocalStoreImpl(Allocator& alloc);
   ~ThreadLocalStoreImpl() override;
```

**File**: `test/common/stats/BUILD` (modified, +1/-0)
```diff
@@ -413,6 +413,7 @@ envoy_cc_test(
         "//test/mocks/stats:stats_mocks",
         "//test/test_common:logging_lib",
         "//test/test_common:test_time_lib",
+        "//test/test_common:thread_factory_for_test_lib",
         "//test/test_common:utility_lib",
         "@envoy_api//envoy/config/metrics/v3:pkg_cc_proto",
     ],
```

**File**: `test/common/stats/thread_local_store_test.cc` (modified, +65/-0)
```diff
@@ -29,6 +29,7 @@
 #include "test/mocks/stats/mocks.h"
 #include "test/mocks/thread_local/mocks.h"
 #include "test/test_common/logging.h"
+#include "test/test_common/thread_factory_for_test.h"
 #include "test/test_common/utility.h"
 
 #include "absl/strings/str_split.h"
@@ -3823,5 +3824,69 @@ TEST_F(ThreadLocalStoreExplicitTagsTest, TagStatCreationMatrixOnTaggedScope) {
   ASSERT_EQ(2, c4.tags().size());
 }
 
+// Regression test for shutdownThreading() setting shutting_down_ before
+// marking/clearing histogram_set_: if central_cache_entries_to_cleanup_.clear()
+// drops the last reference to a ParentHistogramImpl, decHistogramRefCount()
+// observes shutting_down_ == true, skips erasing from histogram_set_, and frees
+// the histogram before the subsequent histogram_set_ loop calls setShuttingDown().
+TEST_F(StatsThreadLocalStoreTest, ShutdownThreadingPendingScopeHistogramRelease) {
+  std::vector<Event::PostCb> posted_callbacks;
+  ON_CALL(main_thread_dispatcher_, post(_)).WillByDefault([&](Event::PostCb cb) {
+    posted_callbacks.push_back(std::move(cb));
+  });
+
+  // Create a histogram in a temporary scope before initializeThreading() so its
+  // sole reference is held by the scope's CentralCacheEntry (not in TLS cache).
+  ScopeSharedPtr temp_scope = store_->createScope("pending_shutdown.");
+  temp_scope->histogramFromString("h", Histogram::Unit::Unspecified);
+  ASSERT_EQ(1, store_->histograms().size());
+
+  store_->initializeThreading(main_thread_dispatcher_, tls_);
+
+  // Dropping temp_scope queues its CentralCacheEntry in
+  // central_cache_entries_to_cleanup_ and posts clearScopesFromCaches(), which
+  // has not run yet when shutdownThreading() executes.
+  temp_scope.reset();
+  ASSERT_EQ(1, posted_callbacks.size());
+
+  tls_.shutdownGlobalThreading();
+  store_->shutdownThreading();
+  tls_.shutdownThread();
+}
+
+// Regression test verifying that a worker releasing the final reference to a
+// ParentHistogramImpl while shutdownThreading() is paused just before acquiring
+// hist_mutex_ cannot observe shutting_down_ == true and free the histogram
+// without removing it from histogram_set_.
+TEST_F(StatsThreadLocalStoreTest, ShutdownThreadingConcurrentHistogramRelease) {
+  ON_CALL(main_thread_dispatcher_, post(_)).WillByDefault([](Event::PostCb) {});
+
+  ParentHistogramSharedPtr sole_histogram;
+  {
+    ScopeSharedPtr temp_scope = store_->createScope("concurrent_shutdown.");
+    temp_scope->histogramFromString("h", Histogram::Unit::Unspecified);
+    ASSERT_EQ(1, store_->histograms().size());
+    sole_histogram = store_->histograms()[0];
+  }
+  ASSERT_EQ(1, sole_histogram.use_count());
+
+  store_->initializeThreading(main_thread_dispatcher_, tls_);
+  tls_.shutdownGlobalThreading();
+
+  store_->sync().enable();
+  store_->sync().waitOn(ThreadLocalStoreImpl::ShutdownThreadingSync);
+
+  Thread::ThreadFactory& thread_factory = Thread::threadFactoryForTest();
+  Thread::ThreadPtr worker = thread_factory.createThread([&]() {
+    store_->sync().barrierOn(ThreadLocalStoreImpl::ShutdownThreadingSync);
+    sole_histogram.reset();
+    store_->sync().signal(ThreadLocalStoreImpl::ShutdownThreadingSync);
+  });
+
+  store_->shutdownThreading();
+  worker->join();
+  tls_.shutdownThread();
+}
+
 } // namespace Stats
 } // namespace Envoy
```

---

### Incident Patch 2: `aedd5713` (2026-12-13)
**Commit Message**: golang: fix use-after-free when Go calls back while the stream is destroyed (#50040)

Commit Message: golang: fix use-after-free when Go calls back while the
stream is destroyed

Additional Description:

When Go calls back into Envoy from a goroutine, e.g. `Continue()`, the
filter checked which thread it was on and posted to the worker thread
through `ProcessorState::isThreadSafe()` and
`ProcessorState::getDispatcher()`. Both are
`getFilterCallbacks()->dispatcher()`, which dereferences the filter
callbacks owned by the stream. The cgo wrapper keeps the `Filter` alive
for the call, but not the stream. If the worker thread ran `onDestroy()`
and freed the stream between the `hasDestroyed()` check and the post,
e.g. on a downstream reset, the Go thread read freed memory. `mutex_`
was not held across the two.

This affected `continueStatus`, `sendLocalReply`, `addData`,
`injectData`, `setHeader`, `removeHeader`, `setTrailer`, `removeTrailer`
and `setUpstreamOverrideHost`.

The change:

- `Filter::isThreadSafe()` compares thread ids, so it dereferences
nothing. `offThreadMutex()` uses it too.
- Posts that were not already under `mutex_` go through
`Filter::postToWorker()`, which holds `m

**File**: `changelogs/current/bug_fixes/golang__off-thread-dispatcher-use-after-free.rst` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+Fixed a use-after-free in the Go HTTP filter when a goroutine called back into Envoy, for example
+to continue the filter chain, while the stream was being destroyed on the worker thread. The filter
+looked up the dispatcher through the stream's filter callbacks, which could already be freed, and
+nothing stopped the stream from being destroyed between the filter's destroy check and its post to
+the worker thread.
```

**File**: `contrib/golang/filters/http/source/golang_filter.cc` (modified, +38/-38)
```diff
@@ -392,7 +392,7 @@ bool Filter::doTrailer(ProcessorState& state, Http::HeaderMap& trailers) {
 /*** APIs for go call C ***/
 
 void Filter::continueStatusInternal(ProcessorState& state, GolangStatus status) {
-  ASSERT(state.isThreadSafe());
+  ASSERT(isThreadSafe());
   auto saved_state = state.filterState();
 
   auto done = state.handleGolangStatus(status);
@@ -470,7 +470,7 @@ void Filter::sendLocalReplyInternal(
     ProcessorState& state, Http::Code response_code, absl::string_view body_text,
     std::function<void(Http::ResponseHeaderMap& headers)> modify_headers,
     Grpc::Status::GrpcStatus grpc_status, absl::string_view details) {
-  ASSERT(state.isThreadSafe());
+  ASSERT(isThreadSafe());
   ENVOY_LOG(debug, "sendLocalReply Internal, state: {}, response code: {}", state.stateStr(),
             int(response_code));
 
@@ -501,9 +501,9 @@ Filter::sendLocalReply(ProcessorState& state, Http::Code response_code, std::str
   // would re-enter the C++ state machine before handle*GolangStatus consumes the
   // returned status, tripping its ASSERT (see #44704).
   auto weak_ptr = weak_from_this();
-  state.getDispatcher().post([this, &state, weak_ptr, response_code, body_text, modify_headers,
-                              grpc_status, details] {
-    if (!weak_ptr.expired() && !hasDestroyed()) {
+  postToWorker([this, &state, weak_ptr, response_code, body_text, modify_headers, grpc_status,
+                details] {
+    if (auto self = weak_ptr.lock(); self != nullptr && !hasDestroyed()) {
       sendLocalReplyInternal(state, response_code, body_text, modify_headers, grpc_status, details);
     } else {
       ENVOY_LOG(debug, "golang filter has gone or destroyed in sendLocalReply");
@@ -540,8 +540,8 @@ CAPIStatus Filter::continueStatus(ProcessorState& state, GolangStatus status) {
   // would re-enter the C++ state machine before handle*GolangStatus consumes the
   // returned status, tripping its ASSERT (see #44704).
   auto weak_ptr = weak_from_this();
-  state.getDispatcher().post([this, &state, weak_ptr, status] {
-    if (!weak_ptr.expired() && !hasDestroyed()) {
+  postToWorker([this, &state, weak_ptr, status] {
+    if (auto self = weak_ptr.lock(); self != nullptr && !hasDestroyed()) {
       continueStatusInternal(state, status);
     } else {
       ENVOY_LOG(debug, "golang filter has gone or destroyed in continueStatus event");
@@ -573,7 +573,7 @@ CAPIStatus Filter::addData(ProcessorState& state, absl::string_view data, bool i
   // Off the worker thread, we cannot touch the filter-chain buffer directly, so post a copy of
   // the data to the dispatcher; the lambda re-checks hasDestroyed() under acquire ordering since
   // onDestroy may have run between post and dispatch.
-  if (state.isThreadSafe()) {
+  if (isThreadSafe()) {
     Buffer::OwnedImpl buffer;
     buffer.add(data);
     state.addData(buffer, is_streaming);
@@ -582,8 +582,8 @@ CAPIStatus Filter::addData(ProcessorState& state, absl::string_view data, bool i
 
   auto weak_ptr = weak_from_this();
   auto data_str = std::string(data);
-  state.getDispatcher().post([this, weak_ptr, &state, data_str, is_streaming] {
-    if (!weak_ptr.expired() && !hasDestroyed()) {
+  postToWorker([this, weak_ptr, &state, data_str, is_streaming] {
+    if (auto self = weak_ptr.lock(); self != nullptr && !hasDestroyed()) {
       Buffer::OwnedImpl buffer;
       buffer.add(data_str);
       state.addData(buffer, is_streaming);
@@ -615,15 +615,15 @@ CAPIStatus Filter::injectData(ProcessorState& state, absl::string_view data) {
     return CAPIStatus::CAPIInvalidPhase;
   }
 
-  if (state.isThreadSafe()) {
+  if (isThreadSafe()) {
     ENVOY_LOG(error, "injectData is not supported when calling inside the callback context");
     return CAPIStatus::CAPIInvalidScene;
   }
 
   auto data_to_write = std::make_shared<Buffer::OwnedImpl>(data);
   auto weak_ptr = weak_from_this();
-  state.getDispatcher().post([this, &state, weak_ptr, data_to_write] {
-    if (!weak_ptr.expired() && !hasDestroyed()) {
+  postToWorker([this, &state, weak_ptr, data_to_write] {
+    if (auto self = weak_ptr.lock(); self != nullptr && !hasDestroyed()) {
       ENVOY_LOG(debug, "golang filter inject data to filter chain, length: {}",
                 data_to_write->length());
       state.injectDataToFilterChain(*data_to_write, false);
@@ -737,7 +737,7 @@ CAPIStatus Filter::setHeader(ProcessorState& state, absl::string_view key, absl:
     return CAPIStatus::CAPIInvalidPhase;
   }
 
-  if (state.isThreadSafe()) {
+  if (isThreadSafe()) {
     // it's safe to write header in the safe thread.
     switch (act) {
     case HeaderAdd:
@@ -760,8 +760,8 @@ CAPIStatus Filter::setHeader(ProcessorState& state, absl::string_view key, absl:
     // dispatch a callback to write header in the envoy safe thread, to make the write operation
     // safety. otherwise, there might be race between reading in the envoy worker thread and writing
     // in the Go thread.
-    state.getDispatche
```

**File**: `contrib/golang/filters/http/source/golang_filter.h` (modified, +28/-8)
```diff
@@ -2,6 +2,7 @@
 
 #include <atomic>
 #include <optional>
+#include <thread>
 
 #include "envoy/access_log/access_log.h"
 #include "envoy/http/filter.h"
@@ -279,6 +280,7 @@ class Filter : public Http::StreamFilter,
     decoding_state_.setDecoderFilterCallbacks(callbacks);
     // We initializes dispatcher as soon as it is available.
     dispatcher_ = &callbacks.dispatcher();
+    worker_thread_id_ = std::this_thread::get_id();
   }
 
   // Http::StreamEncoderFilter
@@ -356,7 +358,19 @@ class Filter : public Http::StreamFilter,
   bool hasDestroyed() { return has_destroyed_.load(std::memory_order_acquire); };
   const StreamInfo::StreamInfo& streamInfo() const { return decoding_state_.streamInfo(); }
   StreamInfo::StreamInfo& streamInfo() { return decoding_state_.streamInfo(); }
-  bool isThreadSafe() { return decoding_state_.isThreadSafe(); };
+  // Whether the caller is on the worker thread of this stream. This is called from Go threads, so
+  // it must not dereference anything that the worker thread may be destroying at the same time:
+  // neither the filter callbacks, which are owned by the stream, nor the dispatcher.
+  bool isThreadSafe() const { return std::this_thread::get_id() == worker_thread_id_; };
+  // Posts to the worker thread, usually from a Go thread. mutex_ is held across the destroy check
+  // and the post, so that onDestroy() on the worker thread waits for it: the worker thread, and so
+  // its dispatcher, cannot go away in between. Nothing is posted once the filter is destroyed.
+  void postToWorker(Event::PostCb cb) ABSL_LOCKS_EXCLUDED(mutex_) {
+    Thread::LockGuard lock(mutex_);
+    if (!hasDestroyed()) {
+      dispatcher_->post(std::move(cb));
+    }
+  }
   // Lock for CAPI methods guarded by mutex_, null on the worker thread. See mutex_ below.
   Thread::BasicLockable* offThreadMutex() { return isThreadSafe() ? nullptr : &mutex_; }
   Event::Dispatcher& getDispatcher() { return *dispatcher_; }
@@ -410,9 +424,10 @@ class Filter : public Http::StreamFilter,
   DecodingProcessorState& decoding_state_;
   EncodingProcessorState& encoding_state_;
 
-  Event::Dispatcher* dispatcher_;
+  Event::Dispatcher* dispatcher_{nullptr};
+  std::thread::id worker_thread_id_;
 
-  // mutex_ has two distinct roles:
+  // mutex_ has three distinct roles:
   //
   // 1. Serialises off-thread Go callers that write to req_->strValue (getStringValue,
   //    getDynamicMetadata, getStringFilterState, getStringProperty, getSecret) so that
@@ -433,14 +448,19 @@ class Filter : public Http::StreamFilter,
   //    and committed to the deref, so the lock acquisition in onDestroy is what actually
   //    serialises the two sides.
   //
-  // Only off-thread callers take mutex_ (see offThreadMutex()). On the worker thread, onDestroy()
-  // cannot run concurrently with a CAPI call, and the Go side already serialises every
-  // req_->strValue writer under httpRequest.mutex.
+  // 3. Fences the destroy check and the post to the worker thread in postToWorker(). A Go
+  //    thread that has seen the filter as not destroyed must be able to post before the
+  //    worker thread, and its dispatcher, can go away. onDestroy() waits on mutex_ for it.
+  //
+  // For roles 1 and 2 only off-thread callers take mutex_ (see offThreadMutex()). On the worker
+  // thread, onDestroy() cannot run concurrently with a CAPI call, and the Go side already
+  // serialises every req_->strValue writer under httpRequest.mutex. postToWorker() always takes
+  // it, as it does not know which thread it is on; it must not be called with mutex_ held.
   //
   // The bare destroy-flag check (`if (hasDestroyed()) return CAPIFilterIsDestroy;`) does
   // NOT require this mutex; see has_destroyed_ below. CAPI methods whose only Envoy-side
-  // work is either Filter-owned (e.g. doDataList buffers) or runs on the worker thread
-  // (via dispatcher.post or under isThreadSafe()) do not need to take mutex_ at all.
+  // work is either Filter-owned (e.g. doDataList buffers) or runs inline on the worker thread
+  // (under isThreadSafe()) do not need to take mutex_ at all.
   Thread::MutexBasicLockable mutex_{};
   // Set exactly once by onDestroy() while holding mutex_ (acq_rel exchange), read lock-free
   // by hasDestroyed() (acquire load) from any thread. Concurrent cgo callers from Go bail
```

**File**: `contrib/golang/filters/http/source/processor_state.h` (modified, +2/-1)
```diff
@@ -101,8 +101,9 @@ class ProcessorState : public processState,
   }
   bool isProcessingHeader() { return filterState() == FilterState::ProcessingHeader; }
 
+  // Only safe on the worker thread: this dereferences the filter callbacks, which are owned by the
+  // stream. Code that may run on a Go thread must use Filter::isThreadSafe() instead.
   bool isThreadSafe() { return getFilterCallbacks()->dispatcher().isThreadSafe(); };
-  Event::Dispatcher& getDispatcher() { return getFilterCallbacks()->dispatcher(); }
 
   /* data buffer */
   // add data to state buffer
```

**File**: `contrib/golang/filters/http/test/golang_filter_test.cc` (modified, +69/-0)
```diff
@@ -1,5 +1,6 @@
 #include <cstdint>
 #include <memory>
+#include <thread>
 
 #include "envoy/config/core/v3/base.pb.h"
 
@@ -336,6 +337,74 @@ TEST_F(GolangHttpFilterTest, ContinueStatusFromInsideHeaderCgoCallbackPostsToDis
   delete filter->testReq();
 }
 
+// A Go thread that continues the filter must not go through the stream's filter callbacks to
+// find the dispatcher: they are owned by the stream, which the worker thread may be destroying.
+TEST_F(GolangHttpFilterTest, ContinueStatusFromGoThreadDoesNotUseFilterCallbacks) {
+  auto dso_lib = std::make_shared<NiceMock<Dso::MockHttpFilterDsoImpl>>();
+  ON_CALL(*dso_lib, envoyGoFilterNewHttpPluginConfig(_)).WillByDefault(Return(1));
+
+  const auto yaml = R"EOF(
+    library_id: test
+    library_path: test
+    plugin_name: test
+    )EOF";
+  envoy::extensions::filters::http::golang::v3alpha::Config proto_config;
+  TestUtility::loadFromYaml(yaml, proto_config);
+  NiceMock<Server::Configuration::MockFactoryContext> mock_context;
+  auto config = std::make_shared<FilterConfig>(proto_config, dso_lib, "", mock_context);
+  ASSERT_TRUE(config->newGoPluginConfig().ok());
+
+  NiceMock<Http::MockStreamDecoderFilterCallbacks> mock_callbacks;
+  NiceMock<Http::MockStreamEncoderFilterCallbacks> mock_enc_callbacks;
+  NiceMock<Envoy::Network::MockConnection> mock_connection;
+  auto addr = (*Network::Address::PipeInstance::create("/test/test.sock")).release();
+  Network::Address::InstanceConstSharedPtr addr_ptr(addr);
+  ON_CALL(mock_callbacks, connection())
+      .WillByDefault(Return(OptRef<const Network::Connection>{mock_connection}));
+  mock_connection.stream_info_.downstream_connection_info_provider_->setRemoteAddress(addr_ptr);
+  mock_connection.stream_info_.downstream_connection_info_provider_->setLocalAddress(addr_ptr);
+
+  auto filter = std::make_shared<TestFilter>(config, dso_lib, 0);
+  filter->setDecoderFilterCallbacks(mock_callbacks);
+  filter->setEncoderFilterCallbacks(mock_enc_callbacks);
+
+  // Go keeps processing the headers, as it would in a goroutine.
+  EXPECT_CALL(*dso_lib, envoyGoFilterOnHttpHeader(_, _, _, _))
+      .WillOnce(Return(static_cast<uint64_t>(GolangStatus::Running)));
+  Http::TestRequestHeaderMapImpl request_headers{{":path", "/"}};
+  EXPECT_EQ(Http::FilterHeadersStatus::StopIteration,
+            filter->decodeHeaders(request_headers, false));
+
+  // Capture the post rather than running it inline.
+  Event::PostCb captured_post;
+  EXPECT_CALL(mock_callbacks.dispatcher_, post(_)).WillOnce([&captured_post](Event::PostCb cb) {
+    captured_post = std::move(cb);
+  });
+  EXPECT_CALL(mock_callbacks, dispatcher()).Times(0);
+  EXPECT_CALL(mock_enc_callbacks, dispatcher()).Times(0);
+
+  CAPIStatus status = CAPIStatus::CAPIInternalFailure;
+  std::thread go_thread([&filter, &status] {
+    status = filter->continueStatus(filter->testDecodingState(), GolangStatus::Continue);
+  });
+  go_thread.join();
+
+  EXPECT_EQ(CAPIStatus::CAPIOK, status);
+  EXPECT_TRUE(captured_post != nullptr);
+  testing::Mock::VerifyAndClearExpectations(&mock_callbacks);
+  testing::Mock::VerifyAndClearExpectations(&mock_enc_callbacks);
+
+  // Once the filter is destroyed, nothing more is posted.
+  filter->onDestroy();
+  std::thread late_go_thread([&filter, &status] {
+    status = filter->continueStatus(filter->testDecodingState(), GolangStatus::Continue);
+  });
+  late_go_thread.join();
+  EXPECT_EQ(CAPIStatus::CAPIFilterIsDestroy, status);
+
+  delete filter->testReq();
+}
+
 } // namespace
 } // namespace Golang
 } // namespace HttpFilters
```

---

### Incident Patch 3: `92364e19` (2026-12-13)
**Commit Message**: dynamic_modules: reset the stream after a panic in a Rust HTTP filter event hook (#50092)

## Description

This PR makes the Rust SDK's `CatchUnwind` wrapper of an HTTP filter
reset the stream after a panic in a callout stream complete or reset
hook, or in a downstream watermark hook. Today the wrapper only marks
the filter failed there and leaves the stream to a later hook that
returns a status, so a stream that runs no such hook, such as one whose
filter waits for a callout stream after the whole request arrived, stays
open until a timeout. A configuration that disables its later hooks
through #49904 hits the same gap, so this PR should merge before that
one.

The wrapper schedules the reset rather than resetting from inside the
hook, since a watermark hook runs inside the codec's write of the
stream, and a callout stream complete or reset hook runs before the
module's send or reset of the callout returns, which a watermark hook
can make. A hook that returns a status and runs such a nested hook that
panics now ends the stream itself, and the wrapper drops a scheduled
reset once it ends the stream another way. This change was split out of
#49904 at review. This PR was written with

**File**: `changelogs/current/minor_behavior_changes/dynamic_modules__rust-sdk-catch-unwind-event-hook-panic-resets.rst` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+Changed the Rust SDK's ``CatchUnwind`` wrapper of a dynamic modules HTTP filter to reset the stream
+after a panic in the filter's HTTP callout stream complete or reset hook, or in a downstream
+watermark hook. It used to only mark the filter failed there and rely on a later hook that returns
+a status, such as the request body or response headers hook, to fail the stream, and a stream that
+runs no such hook, such as one whose filter waits for a callout stream after the whole request
+arrived, stayed open until a timeout. The reset runs from the next scheduled event of the filter,
+so it does not run from inside the hook that panicked. A hook that returns a status and runs a
+nested hook that panics and resets the stream or schedules a reset now sends the 500 response or
+resets the stream itself, rather than returning the filter's own status. The reset needs the
+wrapper's own scheduled event, so the wrapper must be the filter that Envoy calls rather than a
+part of another filter.
```

**File**: `docs/root/intro/arch_overview/advanced/dynamic_modules.rst` (modified, +9/-0)
```diff
@@ -181,6 +181,15 @@ stream complete and callout callbacks, so a module that releases a resource in o
 rely on it after a panic. A panic in a notification callback, such as a watermark or the local
 reply callback, is only logged, and the filter keeps running.
 
+With the wrapper, a panic in an HTTP filter's callout stream complete or reset callback, or in a
+downstream watermark callback, resets the stream, unlike the guard alone, which only logs a panic
+in a watermark callback. The wrapper schedules the reset rather than resetting from inside the
+callback, since a watermark callback runs inside the codec's write of the stream, and a callout
+stream complete or reset callback runs before the module's send or reset of the callout returns,
+which a watermark callback can make. The next scheduled event of the filter carries it out, so the
+wrapper must be the filter that Envoy calls. A status-returning callback that runs a nested
+callback that resets the stream or schedules a reset ends the stream itself.
+
 Getting started
 --------------------------
 
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/catch_unwind.rs` (modified, +116/-38)
```diff
@@ -8,7 +8,22 @@
 ///
 /// Subsequent callbacks on a poisoned wrapper are not forwarded to the filter:
 /// - Status-returning callbacks fail closed (apply the same fail-closed action as a panic).
-/// - Late async, event, and cleanup callbacks are silently skipped.
+/// - Late async, event, and cleanup callbacks are silently skipped, except that the next scheduled
+///   event carries out a stream reset that a panic scheduled.
+///
+/// An HTTP filter that panics in an asynchronous or event hook ends the stream, so the stream fails
+/// closed even when no later hook that returns a status runs to fail it, such as when the filter
+/// waits for a callout stream after the whole request arrived. A panic in `on_http_callout_done`,
+/// `on_scheduled` or a callout stream headers, data or trailers hook resets the stream from that
+/// hook. A panic in a callout stream complete or reset hook, or in a downstream watermark hook,
+/// schedules the reset instead, which the next scheduled event of the poisoned wrapper carries out,
+/// since a watermark hook runs inside the codec's write of the stream, and a callout stream
+/// complete or reset hook runs before the module's send or reset of the callout returns, which a
+/// watermark hook can make. A hook that returns a status and runs a nested hook that resets the
+/// stream or schedules a reset ends the stream itself, as a panic in its own call does, and
+/// whenever the wrapper ends the stream itself, it drops a reset that is still scheduled. Envoy
+/// drops the reset once the stream has completed. The reset needs the wrapper's own
+/// `on_scheduled`, so the wrapper must be the filter that Envoy calls rather than a part of one.
 ///
 /// The filter is borrowed in place for each callback rather than moved out, so synchronous
 /// re-entrancy (Envoy calling back into the same wrapper while a callback is still on the stack,
@@ -36,6 +51,11 @@ pub struct CatchUnwind<F> {
   filter: F,
   // Cell so the `&self` HTTP hooks can still mark the wrapper poisoned.
   poisoned: std::cell::Cell<bool>,
+  // Set when a panic scheduled a stream reset that the next `on_scheduled` carries out.
+  reset_scheduled: std::cell::Cell<bool>,
+  // Set once the wrapper reset the stream itself, from the hook that panicked or from a scheduled
+  // event.
+  stream_reset: std::cell::Cell<bool>,
 }
 
 enum CatchError {
@@ -48,6 +68,8 @@ impl<F> CatchUnwind<F> {
     Self {
       filter,
       poisoned: std::cell::Cell::new(false),
+      reset_scheduled: std::cell::Cell::new(false),
+      stream_reset: std::cell::Cell::new(false),
     }
   }
 
@@ -77,23 +99,38 @@ impl<F> CatchUnwind<F> {
     }
   }
 
-  /// `&self` counterpart to [`catch`](Self::catch), used by the HTTP filter hooks.
+  /// `&self` counterpart to [`catch`](Self::catch), used by the request and response headers, body
+  /// and trailers hooks, each of which applies its fail-closed action on `Err`.
+  ///
+  /// A call that returns normally after a nested hook of the same wrapper reset the stream or
+  /// scheduled a reset fails closed too, so the status hook ends the stream itself rather than
+  /// returning the filter's own status for a stream that is ending. Since every `Err` ends the
+  /// stream, it also drops a reset that is still scheduled, which would otherwise reset the stream
+  /// a second time.
   fn catch_ref<R>(&self, name: &str, f: impl FnOnce(&F) -> R) -> Result<R, ()> {
-    if self.poisoned.get() {
-      return Err(());
-    }
-    match std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| f(&self.filter))) {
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
+    let result = if self.poisoned.get() {
+      Err(())
+    } else {
+      match std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| f(&self.filter))) {
+        // The wrapper resets or schedules a reset only once it is poisoned, which it was not on
+        // entry, so either one here comes from a nested hook of this call.
+        Ok(_) if self.reset_scheduled.get() || self.stream_reset.get() => Err(()),
+        Ok(val) => Ok(val),
+        Err(panic) => {
+          crate::envoy_log_error!(
+            "{}: caught panic: {}",
+            name,
+            crate::panic_payload_to_string(panic)
+          );
+          self.poisoned.set(true);
+          Err(())
+        },
+      }
+    };
+    if result.is_err() {
+      self.reset_scheduled.set(false);
     }
+    result
   }
 
   /// `&self` counterpart to [`catch_or_skip`](Self::catch_or_skip), used by the HTTP filter hooks.
@@ -151,7 +188,7 @@ use crate::buffer::EnvoyBuffer;
 // ---------------------------------------------------------------------------
 // HttpFilter
 // ---------------------------------------------------------------------------
-use crate::h
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/lib_test.rs` (modified, +391/-0)
```diff
@@ -7560,6 +7560,397 @@ fn test_catch_unwind_http_scheduled_after_poison_is_skipped() {
   );
 }
 
+// A panic in a callout stream end hook or a downstream watermark hook schedules a stream reset,
+// since those hooks can run inside the stream's own teardown or write, so the stream fails closed
+// even when no later hook runs to fail it. The scheduled event resets the stream once.
+#[test]
+fn test_catch_unwind_http_event_hook_panic_schedules_the_reset() {
+  struct PanicFilter;
+  impl<EHF: EnvoyHttpFilter> HttpFilter<EHF> for PanicFilter {
+    fn on_http_stream_complete(&self, _envoy_filter: &mut EHF, _stream_handle: u64) {
+      panic!("intentional panic in on_http_stream_complete");
+    }
+    fn on_http_stream_reset(
+      &self,
+      _envoy_filter: &mut EHF,
+      _stream_handle: u64,
+      _reset_reason: abi::envoy_dynamic_module_type_http_stream_reset_reason,
+    ) {
+      panic!("intentional panic in on_http_stream_reset");
+    }
+    fn on_downstream_above_write_buffer_high_watermark(&self, _envoy_filter: &mut EHF) {
+      panic!("intentional panic in on_downstream_above_write_buffer_high_watermark");
+    }
+    fn on_downstream_below_write_buffer_low_watermark(&self, _envoy_filter: &mut EHF) {
+      panic!("intentional panic in on_downstream_below_write_buffer_low_watermark");
+    }
+  }
+
+  type Hook = fn(&CatchUnwind<PanicFilter>, &mut MockEnvoyHttpFilter);
+  let hooks: [Hook; 4] = [
+    |w, e| HttpFilter::on_http_stream_complete(w, e, 1),
+    |w, e| {
+      HttpFilter::on_http_stream_reset(
+        w,
+        e,
+        1,
+        abi::envoy_dynamic_module_type_http_stream_reset_reason::LocalReset,
+      )
+    },
+    |w, e| HttpFilter::on_downstream_above_write_buffer_high_watermark(w, e),
+    |w, e| HttpFilter::on_downstream_below_write_buffer_low_watermark(w, e),
+  ];
+  for hook in hooks {
+    let wrapper = CatchUnwind::new(PanicFilter);
+    let mut envoy_filter = MockEnvoyHttpFilter::default();
+    // The mock expects no reset yet, so a reset from inside the hook fails the test.
+    envoy_filter.expect_new_scheduler().times(1).returning(|| {
+      let mut scheduler = MockEnvoyHttpFilterScheduler::new();
+      scheduler.expect_commit().times(1).return_const(());
+      Box::new(scheduler)
+    });
+    hook(&wrapper, &mut envoy_filter);
+    // The wrapper is poisoned, so the same hook again neither calls the filter nor schedules.
+    hook(&wrapper, &mut envoy_filter);
+    envoy_filter.checkpoint();
+
+    envoy_filter.expect_reset_stream().times(1).return_const(());
+    HttpFilter::on_scheduled(&wrapper, &mut envoy_filter, 0);
+    // The reset runs once, and a later event on the poisoned wrapper is skipped.
+    HttpFilter::on_scheduled(&wrapper, &mut envoy_filter, 0);
+    envoy_filter.checkpoint();
+  }
+}
+
+// A status hook whose call poisons the wrapper through a nested hook, such as a callout stream
+// reset hook that a module's reset of its callout runs inline and that panics, fails the stream
+// closed itself, rather than returning the filter's own status and leaving the stream to the reset
+// that the nested hook scheduled.
+#[test]
+fn test_catch_unwind_http_status_hook_fails_closed_when_a_nested_hook_panics() {
+  thread_local! {
+    static WRAPPER_PTR: std::cell::Cell<*const std::ffi::c_void> =
+      const { std::cell::Cell::new(std::ptr::null()) };
+  }
+  struct NestedPanicFilter;
+  impl HttpFilter<MockEnvoyHttpFilter> for NestedPanicFilter {
+    fn on_request_headers(
+      &self,
+      envoy_filter: &mut MockEnvoyHttpFilter,
+      _end_of_stream: bool,
+    ) -> abi::envoy_dynamic_module_type_on_http_filter_request_headers_status {
+      let wrapper =
+        unsafe { &*(WRAPPER_PTR.with(|p| p.get()) as *const CatchUnwind<NestedPanicFilter>) };
+      HttpFilter::on_http_stream_reset(
+        wrapper,
+        envoy_filter,
+        1,
+        abi::envoy_dynamic_module_type_http_stream_reset_reason::LocalReset,
+      );
+      abi::envoy_dynamic_module_type_on_http_filter_request_headers_status::Continue
+    }
+    fn on_http_stream_reset(
+      &self,
+      _envoy_filter: &mut MockEnvoyHttpFilter,
+      _stream_handle: u64,
+      _reset_reason: abi::envoy_dynamic_module_type_http_stream_reset_reason,
+    ) {
+      panic!("intentional panic in on_http_stream_reset");
+    }
+  }
+
+  let wrapper = CatchUnwind::new(NestedPanicFilter);
+  WRAPPER_PTR.with(|p| p.set(&wrapper as *const CatchUnwind<NestedPanicFilter> as *const _));
+  let mut envoy_filter = MockEnvoyHttpFilter::default();
+  envoy_filter.expect_new_scheduler().times(1).returning(|| {
+    let mut scheduler = MockEnvoyHttpFilterScheduler::new();
+    scheduler.expect_commit().times(1).return_const(());
+    Box::new(scheduler)
+  });
+  envoy_filter
+    .expect_send_response()
+    .withf(|status, _, _, _| *status == 500)
+    .times(1)
+    .return_const(());
+  assert_eq!(
+    HttpFilter::on_request_headers(&wrapper, &mut envoy_filter, false),
+  
```

#### Recent Merged Pull Requests:
- **PR #50092** (2026-12-13): dynamic_modules: reset the stream after a panic in a Rust HTTP filter event hook (@agrawroh)
- **PR #50077** (2026-12-11): mcp: Fix Content-Length mismatch when rewriting trace context before end_stream (@dmcardle)
- **PR #50073** (2026-12-11): ci/report: Fix the JUnit upload when there is only one artifact (@phlax)
- **PR #50066** (2026-12-11): ci/report: Upload the CI site's data in two jobs, and fetch less to make it (@phlax)
- **PR #50065** (2026-12-11): test: keep the days until a cert expires from failing across midnight (@phlax)
- **PR #50058** (closed): http: let a filter name a load shed point that skips it under overload (@codefromthecrypt)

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

## X. stats: test and fix a race for histogram destruction

**RULE**:
When implementing operations in `source/common/stats/thread_local_store.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in envoyproxy/envoy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `50c8e1be`: stats: test and fix a race for histogram destruction. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `source/common/stats/thread_local_store.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
const char ThreadLocalStoreImpl::ShutdownThreadingSync[] = "shutdown-threading";
  sync_.syncPoint(ShutdownThreadingSync);

  // Set shutting_down_ and mark/clear histogram_set_ together under hist_mutex_
  // so neither central_cache_entries_to_cleanup_.clear() below nor a concurrent
  // thread releasing the final ParentHistogramImpl reference can observe
  // shutting_down_ == true, skip erasing from histogram_set_, and free the
  // histogram before the loop below marks it as shutting down.
  {
    Thread::LockGuard lock(hist_mutex_);
    // This will block both future cache fills as well as cache flushes.
    shutting_down_ = true;
    for (ParentHistogramImpl* histogram : histogram_set_) {
      histogram->setShuttingDown(true);
    }
    histogram_set_.clear();
    sinked_histograms_.clear();
    histograms_to_cleanup_.clear();
  }
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
  // This will block both future cache fills as well as cache flushes.
  shutting_down_ = true;

  Thread::LockGuard lock(hist_mutex_);
  for (ParentHistogramImpl* histogram : histogram_set_) {
    histogram->setShuttingDown(true);
  }
  histogram_set_.clear();
  sinked_histograms_.clear();
  histograms_to_cleanup_.clear();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `50c8e1be` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
