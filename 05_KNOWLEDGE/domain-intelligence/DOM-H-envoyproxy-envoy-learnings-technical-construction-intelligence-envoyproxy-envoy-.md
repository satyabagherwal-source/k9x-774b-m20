# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: envoyproxy-envoy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "envoyproxy-envoy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T22:30:11.003Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-envoyproxy-envoy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [envoyproxy-envoy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T22:30:11.003Z`  
> **Learning ID**: `LEARN-EVO-envoyproxy-envoy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from envoyproxy-envoy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/envoyproxy-envoy-learnings.md`  
> **Source**: github ([https://github.com/envoyproxy/envoy](https://github.com/envoyproxy/envoy))  
> **Source Version**: `1d2c493b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T22:29:20.567Z  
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
> **Harvest Timestamp**: 2026-12-19T22:29:20.561Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `envoyproxy/envoy`
- **Description**: Cloud-native high-performance edge/middle/service proxy
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: Cargo.toml, go.mod, README.md
- **Stars / Engagement**: 29407 stars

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

- **Issue #49940** (2026-12-15): **admin: /logging rejects warn, which --log-level accepts**
  *Symptoms*: *Title*: *admin: `/logging` rejects warn, which `--log-level` accepts*  *Description*: Since #9560 was addressed, the command line accepts `warn` as an alias for `warning` (`--log-level warn`, `--component-log-level upstream:warn`). The admin `/logging` endpoint does not: `level=warn`, `paths=upstream:warn` and `upstream=warn` return `400 error: unknown logger level`. So a level that works at startup cannot be set again at runtime.  *Expected*: `/logging` accepts `warn` too.  *Repro steps*: Envoy 1.40.2:  ```sh envoy -c admin.yaml --log-level warn   # admin only, 127.0.0.1:19901 curl -X POST '127.0.0.1:19901/logging?level=warn'            # 400 curl -X POST '127.0.0.1:19901/logging?level=warning'         # 200 curl -X POST '127.0.0.1:19901/logging?paths=upstream:warn'   # 400 ```  The CLI handles the alias in OptionsImplBase::parseAndValidateLogLevel, while admin uses LogsHandler::parseLogLevel, which only knows the spdlog names. 
  **Post-Mortem & Fix Analysis**:
  > Confirmed on `main`: the command line maps `warn` in `OptionsImplBase::parseAndValidateLogLevel`, and the admin `/logging` handler uses its own `LogsHandler::parseLogLevel` without that alias.  @paaaaay5 has a draft fix in #49953.  cc @yanavlasov  (bot assisted)
  > Thanks for confirming! #49953 is now ready for review. 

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

### Incident Patch 1: `5daaa3d6` (2026-12-18)
**Commit Message**: dynamic_modules: revert 48974 - let a stats sink retain its flush snapshot past the flush hook (#50302)

Commit Message: Revert "dynamic_modules: let a stats sink retain its
flush snapshot past the flush hook (#48974)"

We want to roll this back, at least for now, so it doesn't block
https://github.com/envoyproxy/envoy/pull/43958 which has the potential
to greatly reduce overhead preparing and destroying the sink snapshot.

Additional Description:

Retaining a snapshot takes a reference on every stat in it, so every
stat in the flush snapshot must
stay alive for the whole flush, even when a module releases an earlier
retained snapshot inside its
flush hook. That conflicts with #43958, which drops the per-stat
references from the flush snapshot
for a 3.5x faster flush, and keeping both would give back much of that
gain. The API is unreleased,
so this removes it before it ships.

- Removes envoy_dynamic_module_callback_stat_sink_snapshot_retain and
_release, the Rust SDK's
MetricSnapshot::retain and RetainedMetricSnapshot, their tests, and the
changelog entry.
- Keeps later stats sink changes such as fixed tags (#49694).
- A module can still process a flush off the main thread by cop

**File**: `changelogs/current/new_features/dynamic_modules__stat-sink-snapshot-retain.rst` (removed, +0/-7)
```diff
@@ -1,7 +0,0 @@
-Added ``envoy_dynamic_module_callback_stat_sink_snapshot_retain`` and
-``envoy_dynamic_module_callback_stat_sink_snapshot_release`` to the dynamic modules stats sink ABI.
-A module can keep a flush snapshot readable after the flush hook returns and read it on another
-thread, so formatting the stats no longer has to run on the main thread. A retained snapshot holds
-a reference on each stat and reports the values copied when it was retained. The Rust SDK exposes
-this as ``MetricSnapshot::retain``, which returns a ``Send`` ``RetainedMetricSnapshot`` that
-releases the snapshot when it is dropped.
```

**File**: `source/extensions/dynamic_modules/abi/abi.h` (modified, +2/-54)
```diff
@@ -19181,9 +19181,7 @@ typedef const void* envoy_dynamic_module_type_stat_sink_config_module_ptr;
  * envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr is an opaque handle to the metric
  * snapshot for a single flush. It is passed to the snapshot read-back callbacks.
  *
- * OWNERSHIP: Envoy owns the pointer. Valid only during the flush event hook. A handle returned by
- * envoy_dynamic_module_callback_stat_sink_snapshot_retain is instead valid until the module passes
- * it to envoy_dynamic_module_callback_stat_sink_snapshot_release.
+ * OWNERSHIP: Envoy owns the pointer. Valid only during the flush event hook.
  */
 typedef void* envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr;
 
@@ -19238,8 +19236,7 @@ void envoy_dynamic_module_on_stat_sink_config_destroy(
  * The module can iterate over counters, gauges, and text readouts via the snapshot callbacks.
  *
  * This is called on the main thread during the periodic stats flush. Implementations must not
- * block. A module that needs the snapshot after this call returns, for example to format it off
- * the main thread, keeps it with envoy_dynamic_module_callback_stat_sink_snapshot_retain.
+ * block.
  *
  * @param config_module_ptr is the pointer to the in-module configuration object.
  * @param snapshot_envoy_ptr is the opaque snapshot handle. Valid only during this call.
@@ -19283,52 +19280,6 @@ void envoy_dynamic_module_on_stat_sink_config_scheduled(
 // Stats Sink Callbacks
 // =============================================================================
 
-/**
- * envoy_dynamic_module_callback_stat_sink_snapshot_retain keeps the snapshot readable after the
- * flush event hook returns, so a module can read and format it off the main thread.
- *
- * Envoy takes a reference on every stat in the snapshot and copies their values: counter values and
- * deltas, gauge values, text readout values, and histogram sample counts, sums, and buckets. The
- * snapshot callbacks on the returned handle report those copied values, so every read reflects the
- * time of this call. Stat names and tags are read on demand from the referenced stats.
- *
- * The returned handle may be read and released on any thread, but by one thread at a time. The
- * module must release it with envoy_dynamic_module_callback_stat_sink_snapshot_release, and must
- * do so before envoy_dynamic_module_on_stat_sink_config_destroy returns. A stat stays in the
- * store while a handle references it, even after its scope is removed or it is evicted, so it
- * keeps appearing in later flush snapshots and a stat created again under its name gets it back
- * with its value. A handle still held when the next flush starts keeps such stats in that flush,
- * and retaining every flush before releasing the previous one keeps them indefinitely.
- *
- * With the handle passed to envoy_dynamic_module_on_stat_sink_flush, this must be called on the
- * main thread during that hook. With a retained handle that has not been released, it may be called
- * on any thread, by the thread currently reading that handle. The new handle then reports the
- * values that handle copied, so they date from the first retain rather than from this call. Its
- * cost is linear in the number of stats but does no name decoding.
- *
- * @param snapshot_envoy_ptr is the handle passed to envoy_dynamic_module_on_stat_sink_flush, or a
- *        handle previously returned by this callback and not yet released.
- * @return a new snapshot handle that every snapshot callback accepts. The module owns its lifetime
- *         and must release it as described above.
- */
-ENVOY_DYNAMIC_MODULE_CALLBACK_EXPORT
-envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr
-envoy_dynamic_module_callback_stat_sink_snapshot_retain(
-    envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr snapshot_envoy_ptr);
-
-/**
- * envoy_dynamic_module_callback_stat_sink_snapshot_release drops a snapshot handle returned by
- * envoy_dynamic_module_callback_stat_sink_snapshot_retain, along with its stat references. It may
- * be called on any thread. The handle must not be used afterwards.
- *
- * @param retained_snapshot_envoy_ptr is a handle returned by
- *        envoy_dynamic_module_callback_stat_sink_snapshot_retain. It must not be the handle passed
- *        to envoy_dynamic_module_on_stat_sink_flush.
- */
-ENVOY_DYNAMIC_MODULE_CALLBACK_EXPORT
-void envoy_dynamic_module_callback_stat_sink_snapshot_release(
-    envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr retained_snapshot_envoy_ptr);
-
 /**
  * envoy_dynamic_module_callback_stat_sink_snapshot_get_counter_count returns the number of
  * counters in the metric snapshot.
@@ -19509,9 +19460,6 @@ bool envoy_dynamic_module_callback_stat_sink_snapshot_get_histogram_bucket(
  * can use the raw name returned by envoy_dynamic_module_callback_stat_sink_snapshot_get_histogram
  * to associate those observations with an owned copy of this name and its tags. No tag extraction
  * or histogram stat
```

**File**: `source/extensions/dynamic_modules/abi_impl.cc` (modified, +0/-7)
```diff
@@ -3282,13 +3282,6 @@ WEAK_STUB_VOID(envoy_dynamic_module_callback_transport_socket_add_wire_bytes,
 // Stats sink snapshot callbacks. Real implementations live in
 // source/extensions/stat_sinks/dynamic_modules/abi_impl.cc when the stats sink extension is linked.
 
-WEAK_STUB(envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr,
-          envoy_dynamic_module_callback_stat_sink_snapshot_retain, nullptr,
-          envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr)
-
-WEAK_STUB_VOID(envoy_dynamic_module_callback_stat_sink_snapshot_release,
-               envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr)
-
 WEAK_STUB(size_t, envoy_dynamic_module_callback_stat_sink_snapshot_get_counter_count, 0,
           envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr)
 
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/abi.rs` (modified, +3/-54)
```diff
@@ -18989,9 +18989,7 @@ pub type envoy_dynamic_module_type_stat_sink_config_module_ptr = *const ::std::o
 /** envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr is an opaque handle to the metric
  snapshot for a single flush. It is passed to the snapshot read-back callbacks.
 
- OWNERSHIP: Envoy owns the pointer. Valid only during the flush event hook. A handle returned by
- envoy_dynamic_module_callback_stat_sink_snapshot_retain is instead valid until the module passes
- it to envoy_dynamic_module_callback_stat_sink_snapshot_release.*/
+ OWNERSHIP: Envoy owns the pointer. Valid only during the flush event hook.*/
 pub type envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr = *mut ::std::os::raw::c_void;
 /** envoy_dynamic_module_type_stat_sink_config_scheduler_module_ptr is a raw pointer to the
  DynamicModuleStatsSinkConfigScheduler class in Envoy.
@@ -19040,8 +19038,7 @@ unsafe extern "C" {
  The module can iterate over counters, gauges, and text readouts via the snapshot callbacks.
 
  This is called on the main thread during the periodic stats flush. Implementations must not
- block. A module that needs the snapshot after this call returns, for example to format it off
- the main thread, keeps it with envoy_dynamic_module_callback_stat_sink_snapshot_retain.
+ block.
 
  @param config_module_ptr is the pointer to the in-module configuration object.
  @param snapshot_envoy_ptr is the opaque snapshot handle. Valid only during this call.*/
@@ -19086,51 +19083,6 @@ unsafe extern "C" {
     );
 }
 #[cfg_attr(envoy_dynamic_module_dll, link(name = "envoy", kind = "raw-dylib"))]
-unsafe extern "C" {
-    /** envoy_dynamic_module_callback_stat_sink_snapshot_retain keeps the snapshot readable after the
- flush event hook returns, so a module can read and format it off the main thread.
-
- Envoy takes a reference on every stat in the snapshot and copies their values: counter values and
- deltas, gauge values, text readout values, and histogram sample counts, sums, and buckets. The
- snapshot callbacks on the returned handle report those copied values, so every read reflects the
- time of this call. Stat names and tags are read on demand from the referenced stats.
-
- The returned handle may be read and released on any thread, but by one thread at a time. The
- module must release it with envoy_dynamic_module_callback_stat_sink_snapshot_release, and must
- do so before envoy_dynamic_module_on_stat_sink_config_destroy returns. A stat stays in the
- store while a handle references it, even after its scope is removed or it is evicted, so it
- keeps appearing in later flush snapshots and a stat created again under its name gets it back
- with its value. A handle still held when the next flush starts keeps such stats in that flush,
- and retaining every flush before releasing the previous one keeps them indefinitely.
-
- With the handle passed to envoy_dynamic_module_on_stat_sink_flush, this must be called on the
- main thread during that hook. With a retained handle that has not been released, it may be called
- on any thread, by the thread currently reading that handle. The new handle then reports the
- values that handle copied, so they date from the first retain rather than from this call. Its
- cost is linear in the number of stats but does no name decoding.
-
- @param snapshot_envoy_ptr is the handle passed to envoy_dynamic_module_on_stat_sink_flush, or a
-        handle previously returned by this callback and not yet released.
- @return a new snapshot handle that every snapshot callback accepts. The module owns its lifetime
-         and must release it as described above.*/
-    pub fn envoy_dynamic_module_callback_stat_sink_snapshot_retain(
-        snapshot_envoy_ptr: envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr,
-    ) -> envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr;
-}
-#[cfg_attr(envoy_dynamic_module_dll, link(name = "envoy", kind = "raw-dylib"))]
-unsafe extern "C" {
-    /** envoy_dynamic_module_callback_stat_sink_snapshot_release drops a snapshot handle returned by
- envoy_dynamic_module_callback_stat_sink_snapshot_retain, along with its stat references. It may
- be called on any thread. The handle must not be used afterwards.
-
- @param retained_snapshot_envoy_ptr is a handle returned by
-        envoy_dynamic_module_callback_stat_sink_snapshot_retain. It must not be the handle passed
-        to envoy_dynamic_module_on_stat_sink_flush.*/
-    pub fn envoy_dynamic_module_callback_stat_sink_snapshot_release(
-        retained_snapshot_envoy_ptr: envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr,
-    );
-}
-#[cfg_attr(envoy_dynamic_module_dll, link(name = "envoy", kind = "raw-dylib"))]
 unsafe extern "C" {
     /** envoy_dynamic_module_callback_stat_sink_snapshot_get_counter_count returns the number of
  counters in the metric snapshot.
@@ -19329,10 +19281,7 @@ unsafe extern "C" {
  A module aggregating observations from envoy_dynamic_module_on_stat_sink_on_histogram_com
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/lib_test.rs` (modified, +0/-62)
```diff
@@ -13544,10 +13544,6 @@ static SS_DEFINE_GAUGE_FROZEN: AtomicBool = AtomicBool::new(false);
 static SS_SCHEDULER_COMMITS: std::sync::Mutex<Vec<u64>> = std::sync::Mutex::new(Vec::new());
 static SS_SCHEDULER_NEW_COUNT: AtomicUsize = AtomicUsize::new(0);
 static SS_SCHEDULER_DELETE_COUNT: AtomicUsize = AtomicUsize::new(0);
-// (source handle, retained handle) for every retain call, and every handle passed to release.
-static SS_SNAPSHOT_RETAINS: std::sync::Mutex<Vec<(usize, usize)>> =
-  std::sync::Mutex::new(Vec::new());
-static SS_SNAPSHOT_RELEASES: std::sync::Mutex<Vec<usize>> = std::sync::Mutex::new(Vec::new());
 
 fn reset_stat_sink_stubs() {
   SS_DEFINE_GAUGE_NAMES.lock().unwrap().clear();
@@ -13556,30 +13552,6 @@ fn reset_stat_sink_stubs() {
   SS_SCHEDULER_COMMITS.lock().unwrap().clear();
   SS_SCHEDULER_NEW_COUNT.store(0, std::sync::atomic::Ordering::SeqCst);
   SS_SCHEDULER_DELETE_COUNT.store(0, std::sync::atomic::Ordering::SeqCst);
-  SS_SNAPSHOT_RETAINS.lock().unwrap().clear();
-  SS_SNAPSHOT_RELEASES.lock().unwrap().clear();
-}
-
-#[no_mangle]
-pub extern "C" fn envoy_dynamic_module_callback_stat_sink_snapshot_retain(
-  snapshot: abi::envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr,
-) -> abi::envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr {
-  // Allocate a token so the retained handle is distinct from its source and release receives a
-  // real, non-null pointer, just like the host. The snapshot read stubs ignore the handle.
-  let retained = Box::into_raw(Box::new(0u8)) as *mut std::ffi::c_void;
-  SS_SNAPSHOT_RETAINS
-    .lock()
-    .unwrap()
-    .push((snapshot as usize, retained as usize));
-  retained
-}
-
-#[no_mangle]
-pub extern "C" fn envoy_dynamic_module_callback_stat_sink_snapshot_release(
-  snapshot: abi::envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr,
-) {
-  SS_SNAPSHOT_RELEASES.lock().unwrap().push(snapshot as usize);
-  unsafe { drop(Box::from_raw(snapshot as *mut u8)) };
 }
 
 #[no_mangle]
@@ -13749,40 +13721,6 @@ fn test_envoy_stat_sink_config_scheduler_mock() {
   mock_scheduler.commit(42);
 }
 
-#[test]
-fn test_metric_snapshot_retain_reads_on_another_thread_and_releases_on_drop() {
-  let _guard = STAT_SINK_TEST_LOCK.lock().unwrap();
-  reset_stat_sink_stubs();
-
-  let mut dummy = 0u8;
-  let flush_ptr = &mut dummy as *mut _ as *mut std::ffi::c_void;
-  let snapshot = stats_sink::MetricSnapshot::new(flush_ptr);
-  let retained = snapshot.retain();
-  let retains = SS_SNAPSHOT_RETAINS.lock().unwrap().clone();
-  assert_eq!(retains.len(), 1);
-  let (source, retained_ptr) = retains[0];
-  assert_eq!(source, flush_ptr as usize);
-  assert_ne!(retained_ptr, flush_ptr as usize);
-  assert!(SS_SNAPSHOT_RELEASES.lock().unwrap().is_empty());
-
-  // The retained snapshot is Send, so it moves to a worker, which reads it through the same
-  // MetricSnapshot methods and drops it there.
-  let worker = std::thread::spawn(move || {
-    let mut name = Vec::new();
-    let counter = retained.counter(0, &mut name).unwrap();
-    (name, counter, retained.to_owned())
-  });
-  let (name, counter, owned) = worker.join().unwrap();
-  assert_eq!(name.as_slice(), b"counter_0");
-  assert_eq!(counter.value, 10);
-  assert_eq!(counter.delta, 5);
-  assert_eq!(owned.counters.len(), 2);
-  assert_eq!(owned.histograms.len(), 1);
-
-  // Dropping it on the worker released exactly the handle retain returned, and only once.
-  assert_eq!(*SS_SNAPSHOT_RELEASES.lock().unwrap(), vec![retained_ptr]);
-}
-
 #[test]
 fn test_envoy_stat_sink_config_scheduler_commit_and_delete() {
   use crate::stats_sink::EnvoyStatSinkConfigScheduler;
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/stats_sink.rs` (modified, +1/-68)
```diff
@@ -43,9 +43,7 @@ pub struct HistogramBucket {
 /// Read-only view over the metrics captured for a single flush.
 ///
 /// The snapshot is owned by Envoy and is valid only until the [`StatSink::on_flush`] call
-/// returns. To read it after that, for example on a Tokio worker, call
-/// [`retain`](Self::retain). Stat names and text-readout values are decoded directly into a
-/// caller-provided
+/// returns. Stat names and text-readout values are decoded directly into a caller-provided
 /// `Vec<u8>`, which the SDK clears and grows as needed, so a single buffer can be reused across
 /// every entry to avoid allocating a string per metric. The bytes are the same UTF-8 form
 /// produced by Envoy's stats subsystem.
@@ -432,26 +430,6 @@ impl<'a> MetricSnapshot<'a> {
     )
   }
 
-  /// Keeps this snapshot readable after [`StatSink::on_flush`] returns.
-  ///
-  /// Envoy takes a reference on every stat and copies their values, so the returned
-  /// [`RetainedMetricSnapshot`] reports the values as of this call. Unlike
-  /// [`to_owned`](Self::to_owned), this decodes no names on the main thread. Names and tags are
-  /// decoded when they are read from the retained snapshot, on whichever thread holds it.
-  ///
-  /// On the snapshot passed to [`StatSink::on_flush`], this must be called on the main thread,
-  /// from that hook. On a [`RetainedMetricSnapshot`], it may be called on whichever thread holds
-  /// it, and the new snapshot reports the values copied by the first retain, not values as of this
-  /// call.
-  #[must_use]
-  pub fn retain(&self) -> RetainedMetricSnapshot {
-    let envoy_ptr =
-      unsafe { abi::envoy_dynamic_module_callback_stat_sink_snapshot_retain(self.envoy_ptr) };
-    RetainedMetricSnapshot {
-      snapshot: MetricSnapshot::new(envoy_ptr),
-    }
-  }
-
   /// Copies the whole snapshot into an [`OwnedMetricSnapshot`].
   ///
   /// The returned value owns its data and is `Send`, so it can be moved to another thread to
@@ -515,48 +493,6 @@ impl<'a> MetricSnapshot<'a> {
   }
 }
 
-/// A [`MetricSnapshot`] that stays readable after [`StatSink::on_flush`] returns, created by
-/// [`MetricSnapshot::retain`].
-///
-/// It dereferences to [`MetricSnapshot`], so it is read with the same methods, which report the
-/// values copied when it was retained. It is `Send` but not `Sync`: move it to another thread, for
-/// example into a Tokio task, to read and format the metrics off the main thread, where only that
-/// thread reads it. Dropping it releases the Envoy-side snapshot and its stat references.
-///
-/// A stat stays in the store while a retained snapshot references it, even after its scope is
-/// removed or it is evicted, so it keeps appearing in later flush snapshots, and a stat created
-/// again under its name gets it back with its value. A retained snapshot still held when the next
-/// flush starts keeps such stats in that flush, and retaining every flush before dropping the
-/// previous one keeps them indefinitely. To let removed stats go, drop each retained snapshot
-/// before the next [`StatSink::on_flush`].
-///
-/// Every retained snapshot must be dropped before the [`StatSink`] that retained it is dropped, so
-/// a sink that hands them to worker threads should stop and join those workers in its [`Drop`]
-/// implementation.
-pub struct RetainedMetricSnapshot {
-  snapshot: MetricSnapshot<'static>,
-}
-
-// SAFETY: by ABI contract a retained snapshot handle may be read and released on any thread, by one
-// thread at a time. Not implementing Sync is what keeps it to one thread at a time.
-unsafe impl Send for RetainedMetricSnapshot {}
-
-impl std::ops::Deref for RetainedMetricSnapshot {
-  type Target = MetricSnapshot<'static>;
-
-  fn deref(&self) -> &Self::Target {
-    &self.snapshot
-  }
-}
-
-impl Drop for RetainedMetricSnapshot {
-  fn drop(&mut self) {
-    unsafe {
-      abi::envoy_dynamic_module_callback_stat_sink_snapshot_release(self.snapshot.envoy_ptr);
-    }
-  }
-}
-
 /// An owned counter entry copied from a counter in a [`MetricSnapshot`].
 #[derive(Debug, Clone, Default, PartialEq, Eq)]
 pub struct OwnedCounter {
@@ -703,9 +639,6 @@ where
 /// [`on_histogram_complete`]: StatSink::on_histogram_complete
 pub trait StatSink: Send + Sync {
   /// Called with a snapshot of the metrics that passed the configured sink predicates.
-  ///
-  /// This runs on the main thread. To format the snapshot elsewhere, call
-  /// [`MetricSnapshot::retain`] and move the [`RetainedMetricSnapshot`] to a worker.
   fn on_flush(&self, snapshot: &MetricSnapshot<'_>);
 
   /// Called for every completed histogram sample. The name is valid only for this call.
```

**File**: `source/extensions/stat_sinks/dynamic_modules/BUILD` (modified, +0/-4)
```diff
@@ -18,19 +18,15 @@ envoy_cc_library(
     hdrs = ["flush_context.h"],
     deps = [
         ":sink_config_lib",
-        "//envoy/common:time_interface",
         "//envoy/stats:histogram_interface",
-        "//envoy/stats:primitive_stats_interface",
         "//envoy/stats:sink_interface",
         "//envoy/stats:stats_interface",
         "//source/common/common:assert_lib",
-        "//source/common/common:thread_lib",
         "//source/common/stats:symbol_table_lib",
         "//source/extensions/dynamic_modules:abi_impl",
         "//source/extensions/dynamic_modules/abi",
         "@abseil-cpp//absl/container:inlined_vector",
         "@abseil-cpp//absl/strings:string_view",
-        "@abseil-cpp//absl/types:span",
     ],
     alwayslink = True,
 )
```

**File**: `source/extensions/stat_sinks/dynamic_modules/abi_impl.cc` (modified, +17/-169)
```diff
@@ -9,22 +9,19 @@
 #include "envoy/stats/stats.h"
 
 #include "source/common/common/assert.h"
-#include "source/common/common/thread.h"
 #include "source/common/stats/symbol_table.h"
 #include "source/extensions/dynamic_modules/abi/abi.h"
 #include "source/extensions/stat_sinks/dynamic_modules/flush_context.h"
 #include "source/extensions/stat_sinks/dynamic_modules/sink_config.h"
 
 #include "absl/container/inlined_vector.h"
 #include "absl/strings/string_view.h"
-#include "absl/types/span.h"
 
 namespace {
 
 using Envoy::Extensions::StatSinks::DynamicModules::DynamicModuleStatsSinkConfig;
 using Envoy::Extensions::StatSinks::DynamicModules::DynamicModuleStatsSinkConfigScheduler;
 using Envoy::Extensions::StatSinks::DynamicModules::DynamicModuleStatsSinkFlushContext;
-using Envoy::Extensions::StatSinks::DynamicModules::DynamicModuleStatsSinkRetainedSnapshot;
 
 DynamicModuleStatsSinkFlushContext*
 toFlushContext(envoy_dynamic_module_type_stat_sink_snapshot_envoy_ptr ptr) {
@@ -165,155 +162,10 @@ bool getTag(DynamicModuleStatsSinkFlushContext& context, const MetricRefs& metri
   return true;
 }
 
-// The value of the counter at index. A retained snapshot reports the value copied at retain time.
-uint64_t counterValue(const DynamicModuleStatsSinkFlushContext& context, size_t index,
-                      const Envoy::Stats::Counter& counter) {
-  return context.frozen_ != nullptr ? context.frozen_->counter_values_[index] : counter.value();
-}
-
-// The value of the gauge at index. A retained snapshot reports the value copied at retain time.
-uint64_t gaugeValue(const DynamicModuleStatsSinkFlushContext& context, size_t index,
-                    const Envoy::Stats::Gauge& gauge) {
-  return context.frozen_ != nullptr ? context.frozen_->gauge_values_[index] : gauge.value();
-}
-
-// The cumulative values of a histogram. bounds (upper bounds) and counts (cumulative counts) are
-// the same length.
-struct HistogramValues {
-  uint64_t sample_count;
-  double sample_sum;
-  absl::Span<const double> bounds;
-  absl::Span<const uint64_t> counts;
-};
-
-// The cumulative values of the histogram at index. A retained snapshot reports the values copied
-// at retain time, while the flush hook's handle reads the histogram's cumulative statistics, which
-// only the main thread may do.
-HistogramValues histogramValues(const DynamicModuleStatsSinkFlushContext& context, size_t index,
-                                const Envoy::Stats::ParentHistogram& histogram) {
-  if (context.frozen_ != nullptr) {
-    const auto& frozen = *context.frozen_;
-    const size_t begin = frozen.histogram_bucket_offsets_[index];
-    const size_t size = frozen.histogram_bucket_offsets_[index + 1] - begin;
-    return {frozen.histogram_sample_counts_[index], frozen.histogram_sample_sums_[index],
-            absl::MakeConstSpan(frozen.histogram_bucket_bounds_).subspan(begin, size),
-            absl::MakeConstSpan(frozen.histogram_bucket_counts_).subspan(begin, size)};
-  }
-  const Envoy::Stats::HistogramStatistics& stats = histogram.cumulativeStatistics();
-  return {stats.sampleCount(), stats.sampleSum(), stats.supportedBuckets(),
-          stats.computedBuckets()};
-}
-
 } // namespace
 
-namespace Envoy {
-namespace Extensions {
-namespace StatSinks {
-namespace DynamicModules {
-
-DynamicModuleStatsSinkRetainedSnapshot::DynamicModuleStatsSinkRetainedSnapshot(
-    DynamicModuleStatsSinkFlushContext& source)
-    : snapshot_time_(source.snapshot_.snapshotTime()),
-      fixed_tags_(source.fixed_tags_.begin(), source.fixed_tags_.end()) {
-  // The flush hook's handle reads live stats, and its histogram statistics are only stable on the
-  // main thread. A retained source only exposes its frozen values and stats it already references,
-  // so adding references to them is a lock-free increment from a count of at least one, which is
-  // safe on whichever thread holds the source.
-  if (source.frozen_ == nullptr) {
-    ASSERT_IS_MAIN_OR_TEST_THREAD();
-  }
-  // Each RefcountPtr built from a raw stat pointer takes one reference through the stat's intrusive
-  // count, exactly as Envoy's own snapshot does. The snapshot only hands out const references, and
-  // taking a reference does not change anything the snapshot exposes, so casting away const is
-  // safe.
-  const auto& counters = source.snapshot_.counters();
-  snapped_counters_.reserve(counters.size());
-  counters_.reserve(counters.size());
-  frozen_.counter_values_.reserve(counters.size());
-  for (size_t i = 0; i < counters.size(); i++) {
-    const Stats::Counter& counter = counters[i].counter_.get();
-    snapped_counters_.emplace_back(const_cast<Stats::Counter*>(&counter));
-    counters_.push_back({counters[i].delta_, counter});
-    frozen_.counter_values_.push_back(counterValue(source, i, counter));
-  }
-
-  const auto& gauges = source.snapshot_.gauges();
-  snapped_gauges_.reserve(gauges.size());
-  gauges_.reserve(gauges.size());
-  frozen_.gauge_values_.reserve(
```

---

### Incident Patch 2: `1d2c493b` (2026-12-19)
**Commit Message**: dynamic_modules: fail closed after nested Rust network hook panics (#50309)

**File**: `changelogs/current/bug_fixes/dynamic_modules__rust-network-nested-panic.rst` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+Fixed the Rust SDK ``CatchUnwind`` network filter wrapper to close the connection when a nested
+hook panics during ``on_new_connection``, ``on_read``, ``on_write``, ``on_http_callout_done``,
+``on_scheduled``, ``on_timer_fired`` or ``on_write_buffer_drained``, even if the outer hook returns
+normally. The status hooks also return ``StopIteration``.
+Panics in ``on_event`` while the connection is open, or in the write-buffer watermark hooks,
+schedule a connection close, including notifications raised outside the wrapper's own data-path
+or asynchronous callbacks. An enclosing callback can close the connection sooner without closing
+it again when the scheduled event runs. Panic closes use ``Abort`` to discard pending writes
+instead of waiting for the peer to drain buffered output.
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/catch_unwind.rs` (modified, +110/-31)
```diff
@@ -9,7 +9,7 @@
 /// Subsequent callbacks on a poisoned wrapper are not forwarded to the filter:
 /// - Status-returning callbacks fail closed (apply the same fail-closed action as a panic).
 /// - Late async, event, and cleanup callbacks are silently skipped, except that the next scheduled
-///   event carries out a stream reset that a panic scheduled.
+///   event carries out a stream reset or connection close that a panic scheduled.
 ///
 /// An HTTP filter that panics in an asynchronous or event hook ends the stream, so the stream fails
 /// closed even when no later hook that returns a status runs to fail it, such as when the filter
@@ -25,6 +25,17 @@
 /// drops the reset once the stream has completed. The reset needs the wrapper's own
 /// `on_scheduled`, so the wrapper must be the filter that Envoy calls rather than a part of one.
 ///
+/// Network data-path hooks and `on_http_callout_done`, `on_scheduled`, `on_timer_fired` and
+/// `on_write_buffer_drained` close the connection if they panic or if a nested hook poisons the
+/// wrapper while they run. Data-path hooks also return `StopIteration`. Panics in network
+/// watermark hooks or `on_event` while the connection is open schedule a close instead, so the
+/// connection fails closed even if no later data-path hook runs, without closing it during a
+/// write-buffer or connection-event notification. Panic closes use `Abort`, discarding buffered
+/// output instead of waiting for a stalled peer to drain it. A data-path or asynchronous hook that
+/// closes the connection takes over any pending close. Connection-close events cancel the pending
+/// close too, and Envoy drops scheduled events after the filter is destroyed. As with HTTP, the
+/// wrapper must receive its own `on_scheduled` calls.
+///
 /// The filter is borrowed in place for each callback rather than moved out, so synchronous
 /// re-entrancy (Envoy calling back into the same wrapper while a callback is still on the stack,
 /// e.g. `on_stream_complete` fired inline while completing a response from `on_scheduled`) sees a
@@ -56,6 +67,10 @@ pub struct CatchUnwind<F> {
   // Set once the wrapper reset the stream itself, from the hook that panicked or from a scheduled
   // event.
   stream_reset: std::cell::Cell<bool>,
+  // Network watermark panics defer closing until a scheduled event or an enclosing hook returns.
+  network_close_scheduled: std::cell::Cell<bool>,
+  // Set before requesting a close (which can re-enter hooks), or on a connection-close event.
+  network_close_started: std::cell::Cell<bool>,
 }
 
 enum CatchError {
@@ -70,6 +85,8 @@ impl<F> CatchUnwind<F> {
       poisoned: std::cell::Cell::new(false),
       reset_scheduled: std::cell::Cell::new(false),
       stream_reset: std::cell::Cell::new(false),
+      network_close_scheduled: std::cell::Cell::new(false),
+      network_close_started: std::cell::Cell::new(false),
     }
   }
 
@@ -78,8 +95,10 @@ impl<F> CatchUnwind<F> {
   /// If the filter was already poisoned by a prior panic, fails closed immediately (returns
   /// `Err(())`) rather than calling into the inconsistent filter.
   ///
-  /// `&mut self` variant for the listener hooks; HTTP hooks use [`catch_ref`] and the network
-  /// hooks use [`catch_or_skip_ref`].
+  /// `&mut self` variant for the listener hooks. HTTP hooks use [`catch_ref`](Self::catch_ref)
+  /// and [`catch_or_skip_ref`](Self::catch_or_skip_ref). Network hooks that close the connection
+  /// use [`catch_network`](Self::catch_network); their notification and cleanup hooks use
+  /// [`catch_or_skip_ref`](Self::catch_or_skip_ref).
   fn catch<R>(&mut self, name: &str, f: impl FnOnce(&mut F) -> R) -> Result<R, ()> {
     if self.poisoned.get() {
       return Err(());
@@ -134,8 +153,8 @@ impl<F> CatchUnwind<F> {
     result
   }
 
-  /// `&self` counterpart to [`catch_or_skip`](Self::catch_or_skip), used by the HTTP and network
-  /// filter hooks.
+  /// `&self` counterpart to [`catch_or_skip`](Self::catch_or_skip), used by HTTP hooks and network
+  /// notification and cleanup hooks.
   fn catch_or_skip_ref<R>(&self, name: &str, f: impl FnOnce(&F) -> R) -> Result<R, CatchError> {
     if self.poisoned.get() {
       return Err(CatchError::Poisoned);
@@ -154,6 +173,17 @@ impl<F> CatchUnwind<F> {
     }
   }
 
+  /// Fails closed even if a nested hook caught the panic and the outer hook returned normally,
+  /// so a panic while this call ran counts as its own. A previously poisoned wrapper is skipped.
+  fn catch_network<R>(&self, name: &str, f: impl FnOnce(&F) -> R) -> Result<R, CatchError> {
+    let result = self.catch_or_skip_ref(name, f)?;
+    if self.poisoned.get() {
+      Err(CatchError::Panicked)
+    } else {
+      Ok(result)
+    }
+  }
+
   /// Like [`catch`](Self::catch), but reports skip vs panic separately.
   ///
   /// This is intended for async, event, and cleanup callbacks that Envoy may still
@@ -487,20 +517,42 @@ impl<EHF: EnvoyHttpFilter, F: HttpFilter<EHF>> Http
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/lib_test.rs` (modified, +422/-0)
```diff
@@ -8113,6 +8113,428 @@ fn test_catch_unwind_network_on_write_panic() {
   assert!(NETWORK_CLOSE_CALLED.get());
 }
 
+// Connection events can be the last callback on an idle connection. A panic must schedule
+// closing an open connection, while LocalClose and RemoteClose must not schedule another close.
+#[test]
+fn test_catch_unwind_network_connection_event_panic_schedules_close() {
+  struct EventFilter {
+    panic: bool,
+    calls: std::rc::Rc<std::cell::Cell<usize>>,
+  }
+  impl NetworkFilter<MockEnvoyNetworkFilter> for EventFilter {
+    fn on_event(
+      &self,
+      _envoy: &mut MockEnvoyNetworkFilter,
+      _event: abi::envoy_dynamic_module_type_network_connection_event,
+    ) {
+      self.calls.set(self.calls.get() + 1);
+      assert!(!self.panic, "intentional connection-event panic");
+    }
+  }
+
+  use abi::envoy_dynamic_module_type_network_connection_event as Event;
+  for event in [
+    Event::Connected,
+    Event::ConnectedZeroRtt,
+    Event::LocalClose,
+    Event::RemoteClose,
+  ] {
+    for panic in [true, false] {
+      let already_closed = matches!(event, Event::LocalClose | Event::RemoteClose);
+      let calls = std::rc::Rc::new(std::cell::Cell::new(0));
+      let wrapper = CatchUnwind::new(EventFilter {
+        panic,
+        calls: calls.clone(),
+      });
+      let mut envoy = MockEnvoyNetworkFilter::default();
+      envoy.expect_close().times(0);
+      envoy
+        .expect_new_scheduler()
+        .times(if panic && !already_closed { 1 } else { 0 })
+        .returning(|| {
+          let mut scheduler = network::MockEnvoyNetworkFilterScheduler::new();
+          scheduler
+            .expect_commit()
+            .with(mockall::predicate::eq(0))
+            .times(1)
+            .return_const(());
+          Box::new(scheduler)
+        });
+      NetworkFilter::on_event(&wrapper, &mut envoy, event);
+      NetworkFilter::on_event(&wrapper, &mut envoy, event);
+      assert_eq!(calls.get(), if panic { 1 } else { 2 });
+      envoy.checkpoint();
+
+      envoy
+        .expect_close()
+        .with(mockall::predicate::eq(
+          abi::envoy_dynamic_module_type_network_connection_close_type::Abort,
+        ))
+        .times(if panic && !already_closed { 1 } else { 0 })
+        .return_const(());
+      // The connection closes from the scheduled event, without waiting for another data hook.
+      NetworkFilter::on_scheduled(&wrapper, &mut envoy, 0);
+      NetworkFilter::on_scheduled(&wrapper, &mut envoy, 0);
+      if panic {
+        assert_eq!(
+          NetworkFilter::on_read(&wrapper, &mut envoy, 0, false),
+          abi::envoy_dynamic_module_type_on_network_filter_data_status::StopIteration
+        );
+      }
+      assert_eq!(calls.get(), if panic { 1 } else { 2 });
+    }
+  }
+}
+
+// A watermark raised by another filter's write has no enclosing wrapper hook to close the
+// connection. It must schedule a close even when no more data ever reaches this filter.
+#[test]
+fn test_catch_unwind_network_watermark_panic_schedules_close() {
+  struct PanicFilter;
+  impl NetworkFilter<MockEnvoyNetworkFilter> for PanicFilter {
+    fn on_above_write_buffer_high_watermark(&self, _envoy: &mut MockEnvoyNetworkFilter) {
+      panic!("intentional panic in high watermark hook");
+    }
+    fn on_below_write_buffer_low_watermark(&self, _envoy: &mut MockEnvoyNetworkFilter) {
+      panic!("intentional panic in low watermark hook");
+    }
+    fn on_scheduled(&self, _envoy: &mut MockEnvoyNetworkFilter, _event_id: u64) {
+      panic!("a poisoned filter must not receive scheduled events");
+    }
+  }
+
+  use abi::envoy_dynamic_module_type_network_connection_event as Event;
+  for high_watermark in [true, false] {
+    for event in [
+      None,
+      Some(Event::Connected),
+      Some(Event::ConnectedZeroRtt),
+      Some(Event::LocalClose),
+      Some(Event::RemoteClose),
+    ] {
+      let wrapper = CatchUnwind::new(PanicFilter);
+      let mut envoy = MockEnvoyNetworkFilter::default();
+      envoy.expect_close().times(0);
+      envoy.expect_new_scheduler().times(1).returning(|| {
+        let mut scheduler = network::MockEnvoyNetworkFilterScheduler::new();
+        scheduler
+          .expect_commit()
+          .with(mockall::predicate::eq(0))
+          .times(1)
+          .return_const(());
+        Box::new(scheduler)
+      });
+      if high_watermark {
+        NetworkFilter::on_above_write_buffer_high_watermark(&wrapper, &mut envoy);
+      } else {
+        NetworkFilter::on_below_write_buffer_low_watermark(&wrapper, &mut envoy);
+      }
+      // Neither repeated nor opposite watermark notifications may schedule again.
+      NetworkFilter::on_above_write_buffer_high_watermark(&wrapper, &mut envoy);
+      NetworkFilter::on_below_write_buffer_low_watermark(&wrapper, &mut envoy);
+      envoy.checkpoint();
+
+      if let Some(event) = event {
+        NetworkFilter::on_event(&wrapper, &mut envoy, event);
+      }
+      let
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/network.rs` (modified, +15/-4)
```diff
@@ -136,11 +136,22 @@ pub trait NetworkFilterConfig<ENF: EnvoyNetworkFilter>: Sync {
 /// [`NetworkFilter::on_above_write_buffer_high_watermark`] as well, as
 /// [`EnvoyNetworkFilter::inject_write_data`] can. Starting secure transport writes the buffered
 /// clear-text bytes first, which can run the watermark hooks or close the connection and run
-/// [`NetworkFilter::on_event`]. A module keeps the state that its hooks change in a
+/// [`NetworkFilter::on_event`]. [`EnvoyNetworkFilter::set_buffer_limits`] can also run a watermark
+/// hook before returning, and [`EnvoyNetworkFilter::close_with_details`] can run `on_event` when
+/// it closes the connection immediately. A module keeps the state that its hooks change in a
 /// [`Cell`](std::cell::Cell) or a [`RefCell`](std::cell::RefCell), and holds no borrow of that
-/// state across `close`, `write`, `inject_write_data` or a secure transport switch, so a nested
-/// hook does not find it borrowed. A nested hook that does panics, which the SDK turns into a
-/// close of the connection for the hooks that return a status, and logs for the others.
+/// state across any call that can re-enter the filter, including these connection methods, so a
+/// nested hook does not find it borrowed. A conflicting `RefCell` borrow panics. The default FFI
+/// trampolines log panics and return `StopIteration` for status hooks; they do not close the
+/// connection. The opt-in [`CatchUnwind`](crate::CatchUnwind) wrapper also poisons the filter and
+/// closes the connection for panics during status hooks, [`NetworkFilter::on_http_callout_done`],
+/// [`NetworkFilter::on_scheduled`], [`NetworkFilter::on_timer_fired`] and
+/// [`NetworkFilter::on_write_buffer_drained`], including panics caught by a nested hook while any
+/// of these callbacks runs. Panics in watermark hooks or [`NetworkFilter::on_event`] while the
+/// connection is open schedule a close through the wrapper's own [`NetworkFilter::on_scheduled`]
+/// hook, so the connection closes even if no later data-path hook runs. Panic closes use `Abort`
+/// and discard buffered output rather than waiting for the peer to drain it. An enclosing callback
+/// that closes the connection, or a connection-close event, cancels the pending close.
 pub trait NetworkFilter<ENF: EnvoyNetworkFilter> {
   /// This is called when a new TCP connection is established.
   ///
```

---

### Incident Patch 3: `680deb3a` (2026-12-19)
**Commit Message**: internal listener: add UUID shared object (#48987)

Define a UUID object for sharing via user space sockets.
This prevents any chance of collision between two downstreams sharing an
upstream TCP connection pool to an internal listener.

AI assistance was used.

Risk Level: low, updates guidance and tests
Testing: yes
Docs Changes: yes 
Release Notes: yes

---------

Signed-off-by: Kuat Yessenov <[REDACTED_EMAIL]>

**File**: `docs/root/configuration/advanced/well_known_filter_state.rst` (modified, +20/-0)
```diff
@@ -215,6 +215,26 @@ configuration with a :ref:`factory lookup key
   <arch_overview_advanced_filter_state_sharing>`. Please use with care as it can lead to significant
   increase in the number of upstream connections when used with HTTP upstreams.
 
+``envoy.uuid``
+  A factory for objects holding a random version 4 UUID generated by Envoy using a cryptographically
+  secure random number generator. The input value is ignored, so the UUID cannot be influenced by
+  the request data. When :ref:`shared with the upstream <arch_overview_advanced_filter_state_sharing>`,
+  the full 128-bit UUID is added to the upstream connection pool key, which guarantees that the
+  stream uses a dedicated upstream connection, for example, a dedicated tunnel connection to an
+  internal listener for each terminated ``CONNECT`` request. The canonical string form of the UUID
+  can be accessed in access logs using ``%FILTER_STATE(<object_key>:PLAIN)%``.
+
+  Example configuration:
+
+  .. code-block:: yaml
+
+    object_key: my.tunnel.id
+    factory_key: envoy.uuid
+    format_string:
+      text_format_source:
+        inline_string: ""
+    shared_with_upstream: ONCE
+
 ``envoy.bool``
   A generic boolean object factory for creating filter state entries with boolean values.
   Accepts the following case-insensitive values: ``true``, ``t``, ``yes``, ``y``, ``1`` for true;
```

**File**: `docs/root/intro/arch_overview/advanced/data_sharing_between_filters.rst` (modified, +26/-0)
```diff
@@ -121,3 +121,29 @@ each distinct special header value, so that no two requests with different
 header values share an upstream connection. The same procedure applies to each
 shared hashable object individually, creating a combination matrix of the
 upstream connections per distinct combination of the object values.
+
+Note that the default 64-bit hash of an object, e.g. the hash of the
+``envoy.hashable_string`` object, is not cryptographically secure, so distinct
+values may produce the same hash and share an upstream connection. When each
+stream must use a dedicated upstream connection, e.g. to give every terminated
+``CONNECT`` request its own tunnel connection to an :ref:`internal listener
+<config_internal_listener>`, use the :ref:`envoy.uuid
+<well_known_filter_state>` object factory instead. It creates an object with a
+random UUID generated by Envoy, and the full 128-bit UUID is added to the
+upstream connection pool key:
+
+.. code-block:: yaml
+
+  name: envoy.filters.http.set_filter_state
+  typed_config:
+    "@type": type.googleapis.com/envoy.extensions.filters.http.set_filter_state.v3.Config
+    on_request_headers:
+    - object_key: tunnel.id
+      factory_key: envoy.uuid
+      format_string:
+        text_format_source:
+          inline_string: ""
+      shared_with_upstream: ONCE
+
+Use ``TRANSITIVE`` instead of ``ONCE`` if the connections created by the
+internal listener must also be unique per stream.
```

**File**: `envoy/common/hashable.h` (modified, +18/-0)
```diff
@@ -2,6 +2,7 @@
 
 #include <cstdint>
 #include <optional>
+#include <vector>
 
 #include "envoy/common/pure.h"
 
@@ -21,6 +22,23 @@ class Hashable {
    * produced for this instance.
    */
   virtual std::optional<uint64_t> hash() const PURE;
+
+  /**
+   * Append a hash key for this object to the given byte vector. This is used where a key wider
+   * than 64 bits is desirable, e.g. when computing the upstream connection pool key, so that
+   * objects can contribute their full identity (e.g. a 128-bit UUID) rather than a
+   * non-cryptographic 64-bit digest of it.
+   *
+   * The default implementation appends the bytes of hash(), if any, in host byte order.
+   * @param key supplies the byte vector to append to.
+   */
+  virtual void hashKey(std::vector<uint8_t>& key) const {
+    if (const std::optional<uint64_t> value = hash(); value.has_value()) {
+      const uint64_t raw = value.value();
+      const auto* bytes = reinterpret_cast<const uint8_t*>(&raw);
+      key.insert(key.end(), bytes, bytes + sizeof(raw));
+    }
+  }
 };
 
 } // namespace Envoy
```

**File**: `source/common/common/BUILD` (modified, +1/-0)
```diff
@@ -378,6 +378,7 @@ envoy_cc_library(
     external_deps = ["ssl"],
     deps = [
         ":assert_lib",
+        ":safe_memcpy_lib",
         "//envoy/common:random_generator_interface",
     ],
 )
```

**File**: `source/common/common/random_generator.cc` (modified, +11/-3)
```diff
@@ -1,6 +1,7 @@
 #include "source/common/common/random_generator.h"
 
 #include "source/common/common/assert.h"
+#include "source/common/common/safe_memcpy.h"
 
 #include "openssl/rand.h"
 
@@ -47,7 +48,7 @@ uint64_t RandomUtility::random() {
   return buffered[buffered_idx++];
 }
 
-std::string RandomUtility::uuid() {
+RandomUtility::UuidBytes RandomUtility::uuidBytes() {
   // Prefetch 2048 bytes of randomness. buffered_idx is initialized to sizeof(buffered),
   // i.e. out-of-range value, so the buffer will be filled with randomness on the first
   // call to this function.
@@ -79,14 +80,21 @@ std::string RandomUtility::uuid() {
 
   // Consume 16 bytes from the buffer.
   ASSERT(buffered_idx + 16 <= sizeof(buffered));
-  uint8_t* rand = &buffered[buffered_idx];
-  buffered_idx += 16;
+  UuidBytes rand;
+  static_assert(sizeof(rand) == 16);
+  safeMemcpyUnsafeSrc(&rand, &buffered[buffered_idx]);
+  buffered_idx += sizeof(rand);
 
   // Create UUID from Truly Random or Pseudo-Random Numbers.
   // See: https://tools.ietf.org/html/rfc4122#section-4.4
   rand[6] = (rand[6] & 0x0f) | 0x40; // UUID version 4 (random)
   rand[8] = (rand[8] & 0x3f) | 0x80; // UUID variant 1 (RFC4122)
+  return rand;
+}
+
+std::string RandomUtility::uuid() { return uuidToString(uuidBytes()); }
 
+std::string RandomUtility::uuidToString(const UuidBytes& rand) {
   // Convert UUID to a string representation, e.g. a121e9e1-feae-4136-9e0e-6fac343d56c9.
   static const char* const hex = "0123456789abcdef";
   char uuid[CONSTEXPR_UUID_LENGTH];
```

**File**: `source/common/common/random_generator.h` (modified, +16/-0)
```diff
@@ -1,6 +1,8 @@
 #pragma once
 
+#include <array>
 #include <cstdint>
+#include <string>
 
 #include "envoy/common/random_generator.h"
 
@@ -14,8 +16,22 @@ namespace Random {
  */
 class RandomUtility {
 public:
+  // Binary form of a UUID, as specified in RFC 4122.
+  using UuidBytes = std::array<uint8_t, 16>;
+
   static uint64_t random();
   static std::string uuid();
+
+  /**
+   * @return a version 4 (random) UUID in the binary form. 122 bits are drawn from the
+   * cryptographically secure random number generator of the SSL library.
+   */
+  static UuidBytes uuidBytes();
+
+  /**
+   * @return the canonical string form of the UUID, e.g. a121e9e1-feae-4136-9e0e-6fac343d56c9.
+   */
+  static std::string uuidToString(const UuidBytes& uuid);
 };
 
 /**
```

**File**: `source/common/network/transport_socket_options_impl.cc` (modified, +1/-3)
```diff
@@ -46,9 +46,7 @@ void CommonUpstreamTransportSocketFactory::hashKey(
 
   for (const auto& object : options->downstreamSharedFilterStateObjects()) {
     if (auto hashable = dynamic_cast<const Hashable*>(object.data_.get()); hashable != nullptr) {
-      if (auto hash = hashable->hash(); hash) {
-        pushScalarToByteVector(hash.value(), key);
-      }
+      hashable->hashKey(key);
     }
   }
 }
```

**File**: `source/common/stream_info/BUILD` (modified, +13/-0)
```diff
@@ -102,3 +102,16 @@ envoy_cc_library(
         "//envoy/stream_info:bool_accessor_interface",
     ],
 )
+
+envoy_cc_library(
+    name = "uuid_object_lib",
+    hdrs = ["uuid_object_impl.h"],
+    deps = [
+        "//envoy/common:hashable_interface",
+        "//envoy/stream_info:filter_state_interface",
+        "//source/common/common:hash_lib",
+        "//source/common/common:random_generator_lib",
+        "//source/common/protobuf",
+        "@abseil-cpp//absl/strings",
+    ],
+)
```

#### Recent Merged Pull Requests:
- **PR #50309** (2026-12-19): dynamic_modules: fail closed after nested Rust network hook panics (@mathetake)
- **PR #50302** (2026-12-18): dynamic_modules: revert 48974 - let a stats sink retain its flush snapshot past the flush hook (@jmarantz)
- **PR #50300** (2026-12-18): deps: Bump `bazel-registry` -> 9f53d68 (+gperftools) (@dependency-envoy[bot])
- **PR #50299** (closed): deps: Bump `bazel-registry` -> 98f58b1 (@dependency-envoy[bot])
- **PR #50298** (2026-12-18): deps: Bump `bazel-registry` -> 42aa598 (+2 deps) (@dependency-envoy[bot])
- **PR #50297** (2026-12-18): deps: Bump `opentelemetry-cpp` -> 1.30.0 (@dependency-envoy[bot])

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
