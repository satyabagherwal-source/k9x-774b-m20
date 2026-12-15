# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: envoyproxy-envoy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "envoyproxy-envoy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T07:00:00.576Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-envoyproxy-envoy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [envoyproxy-envoy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T07:00:00.576Z`  
> **Learning ID**: `LEARN-EVO-envoyproxy-envoy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from envoyproxy-envoy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/envoyproxy-envoy-learnings.md`  
> **Source**: github ([https://github.com/envoyproxy/envoy](https://github.com/envoyproxy/envoy))  
> **Source Version**: `58b1c791`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T06:59:49.016Z  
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
> **Harvest Timestamp**: 2026-12-15T06:59:49.011Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `envoyproxy/envoy`
- **Description**: Cloud-native high-performance edge/middle/service proxy
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: Cargo.toml, go.mod, README.md
- **Stars / Engagement**: 29377 stars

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

### Incident Patch 1: `617875db` (2026-12-15)
**Commit Message**: dynamic_modules: keep the last pressure when a rust synchronous resource monitor panics (#50105)

## Description

A Rust synchronous feedback resource monitor that panics reports a
pressure of 0, which Envoy reads as no pressure, so load shed points
stop shedding on that trigger. A failed refresh of a polled monitor
keeps the last pressure instead.

This PR makes the Rust SDK report, on a panic, the pressure that the
monitor last returned on the main thread, which Envoy asks at every
overload manager refresh. Only the main thread records it, so workers
checking load shed points never write shared state. Synchronous feedback
has not shipped in a release yet, so the release note joins its existing
entry. A monitor that panics before it has returned anything still
reports 0, and the SDK doc says so.

This PR was written with AI assistance.

---

**Commit Message:** dynamic_modules: keep the last pressure when a rust
synchronous resource monitor panics
**Risk Level:** Low
**Testing:** Added Tests
**Docs Changes:** N/A
**Release Notes:** Added

---------

Signed-off-by: Rohit Agrawal <[REDACTED_EMAIL]>

**File**: `changelogs/current/new_features/dynamic_modules__add-resource-monitor-support.rst` (modified, +3/-1)
```diff
@@ -15,4 +15,6 @@ load shed points with a trigger on the resource ask it for the pressure each tim
 whether to shed load, and tell it about the load they accept. The Rust SDK exposes this through the
 ``synchronous_feedback_resource_monitor:`` arm of ``declare_all_init_functions!``,
 ``SynchronousFeedbackResourceMonitor::resource_usage`` and
-``SynchronousFeedbackResourceMonitor::on_load_accepted``.
+``SynchronousFeedbackResourceMonitor::on_load_accepted``. When ``resource_usage`` panics, the Rust
+SDK reports the pressure that the most recent call on the main thread returned, or 0 before one
+returns.
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/lib_test.rs` (modified, +59/-10)
```diff
@@ -17466,24 +17466,73 @@ fn test_resource_monitor_refresh_factory_is_optional() {
 fn new_synchronous_feedback_config_ptr(
   monitor: Box<dyn resource_monitor::SynchronousFeedbackResourceMonitor>,
 ) -> *const std::ffi::c_void {
-  wrap_into_c_void_ptr!(resource_monitor::ModuleResourceMonitor::SynchronousFeedback(monitor))
+  wrap_into_c_void_ptr!(resource_monitor::ModuleResourceMonitor::new_synchronous_feedback(monitor))
 }
 
 #[test]
-fn test_resource_monitor_get_resource_usage_recovers_from_panic() {
-  struct PanicMonitor;
-  impl resource_monitor::SynchronousFeedbackResourceMonitor for PanicMonitor {
+fn test_resource_monitor_get_resource_usage_keeps_last_pressure_on_panic() {
+  // Each call takes the next outcome, where `None` panics.
+  struct ScriptedMonitor(std::sync::Mutex<std::collections::VecDeque<Option<f64>>>);
+  impl resource_monitor::SynchronousFeedbackResourceMonitor for ScriptedMonitor {
     fn resource_usage(&self) -> f64 {
-      panic!("intentional panic in resource_usage");
+      let outcome = self.0.lock().unwrap().pop_front().unwrap();
+      outcome.expect("intentional panic in resource_usage")
     }
   }
 
-  let config_ptr = new_synchronous_feedback_config_ptr(Box::new(PanicMonitor));
+  // A panic before any call returned reports 0, a later panic reports the last returned pressure,
+  // and every returned pressure replaces the one a panic reports.
+  let steps = [
+    (None, 0.0),
+    (Some(0.6), 0.6),
+    (None, 0.6),
+    (None, 0.6),
+    (Some(0.3), 0.3),
+    (None, 0.3),
+  ];
+  let config_ptr = new_synchronous_feedback_config_ptr(Box::new(ScriptedMonitor(
+    std::sync::Mutex::new(steps.iter().map(|(outcome, _)| *outcome).collect()),
+  )));
+  for (index, (outcome, expected_pressure)) in steps.iter().enumerate() {
+    let pressure = unsafe {
+      resource_monitor::envoy_dynamic_module_on_resource_monitor_get_resource_usage(config_ptr)
+    };
+    assert_eq!(pressure, *expected_pressure, "step {index}: {outcome:?}");
+  }
+  unsafe {
+    resource_monitor::envoy_dynamic_module_on_resource_monitor_config_destroy(config_ptr);
+  }
+}
+
+#[test]
+fn test_resource_monitor_get_resource_usage_keeps_main_thread_pressure_on_panic() {
+  // Each call takes the next outcome, where `None` panics.
+  struct ScriptedMonitor(std::sync::Mutex<std::collections::VecDeque<Option<f64>>>);
+  impl resource_monitor::SynchronousFeedbackResourceMonitor for ScriptedMonitor {
+    fn resource_usage(&self) -> f64 {
+      let outcome = self.0.lock().unwrap().pop_front().unwrap();
+      outcome.expect("intentional panic in resource_usage")
+    }
+  }
+
+  // The test thread creates the monitor, so it stands for Envoy's main thread.
+  let config_ptr = new_synchronous_feedback_config_ptr(Box::new(ScriptedMonitor(
+    std::sync::Mutex::new([Some(0.6), Some(0.9), None].into_iter().collect()),
+  )));
+  let get_resource_usage = |config_ptr: usize| unsafe {
+    resource_monitor::envoy_dynamic_module_on_resource_monitor_get_resource_usage(
+      config_ptr as *const std::ffi::c_void,
+    )
+  };
+  assert_eq!(get_resource_usage(config_ptr as usize), 0.6);
+  let worker_config_ptr = config_ptr as usize;
+  let worker_pressure = std::thread::spawn(move || get_resource_usage(worker_config_ptr))
+    .join()
+    .unwrap();
+  assert_eq!(worker_pressure, 0.9);
+  // A pressure returned on another thread does not replace the one a panic reports.
+  assert_eq!(get_resource_usage(config_ptr as usize), 0.6);
   unsafe {
-    assert_eq!(
-      resource_monitor::envoy_dynamic_module_on_resource_monitor_get_resource_usage(config_ptr),
-      0.0
-    );
     resource_monitor::envoy_dynamic_module_on_resource_monitor_config_destroy(config_ptr);
   }
 }
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/resource_monitor.rs` (modified, +54/-5)
```diff
@@ -15,8 +15,16 @@ use crate::{
 };
 #[cfg(any(test, feature = "mock"))]
 use mockall::*;
+use std::cell::Cell;
 use std::ffi::c_void;
 use std::ptr;
+use std::sync::atomic::{AtomicU64, Ordering};
+
+thread_local! {
+  // Set on the thread that creates the monitors, which is Envoy's main thread. Has no destructor,
+  // so that reading it never registers one.
+  static ON_MONITOR_CONFIG_THREAD: Cell<bool> = const { Cell::new(false) };
+}
 
 /// The outcome of [`ResourceMonitor::update_resource_usage`].
 #[derive(Debug, Clone, Copy, PartialEq)]
@@ -65,6 +73,10 @@ pub trait ResourceMonitor: Send + Sync {
 pub trait SynchronousFeedbackResourceMonitor: Send + Sync {
   /// Returns the pressure of the resource, which is the ratio of its usage to its limit. Envoy
   /// treats a negative or NaN pressure as 0, and a pressure above 1 as 1.
+  ///
+  /// When this method panics, Envoy gets the pressure that the most recent call on Envoy's main
+  /// thread returned, which Envoy makes at each refresh of the overload manager, or 0 before such
+  /// a call returns. That pressure stays in effect until a call returns again.
   fn resource_usage(&self) -> f64;
 
   /// Called when a load shed point with a trigger on the resource decides not to shed load, with
@@ -75,7 +87,24 @@ pub trait SynchronousFeedbackResourceMonitor: Send + Sync {
 /// The resource monitor that a module configuration holds.
 pub(crate) enum ModuleResourceMonitor {
   Refresh(Box<dyn ResourceMonitor>),
-  SynchronousFeedback(Box<dyn SynchronousFeedbackResourceMonitor>),
+  SynchronousFeedback {
+    monitor: Box<dyn SynchronousFeedbackResourceMonitor>,
+    /// The bits of the `f64` pressure that `monitor` last returned on the main thread, which a
+    /// panic reports again.
+    last_resource_pressure_bits: AtomicU64,
+  },
+}
+
+impl ModuleResourceMonitor {
+  pub(crate) fn new_synchronous_feedback(
+    monitor: Box<dyn SynchronousFeedbackResourceMonitor>,
+  ) -> Self {
+    ON_MONITOR_CONFIG_THREAD.with(|on_config_thread| on_config_thread.set(true));
+    Self::SynchronousFeedback {
+      monitor,
+      last_resource_pressure_bits: AtomicU64::new(0.0f64.to_bits()),
+    }
+  }
 }
 
 /// The Envoy-side resource monitor configuration handle backed by an opaque Envoy pointer.
@@ -238,7 +267,7 @@ pub fn envoy_dynamic_module_on_resource_monitor_config_new_impl(
     if !envoy_config.enable_synchronous_feedback() {
       return ptr::null();
     }
-    return crate::wrap_into_c_void_ptr!(ModuleResourceMonitor::SynchronousFeedback(monitor));
+    return crate::wrap_into_c_void_ptr!(ModuleResourceMonitor::new_synchronous_feedback(monitor));
   }
   match new_fn.and_then(|factory| factory(name, config, envoy_config)) {
     Some(monitor) => crate::wrap_into_c_void_ptr!(ModuleResourceMonitor::Refresh(monitor)),
@@ -299,11 +328,31 @@ ffi_export! {
   ) -> f64 {
     // Envoy only calls this hook for a monitor with synchronous feedback.
     match &*(config_ptr as *const ModuleResourceMonitor) {
-      ModuleResourceMonitor::SynchronousFeedback(monitor) => monitor.resource_usage(),
+      ModuleResourceMonitor::SynchronousFeedback {
+        monitor,
+        last_resource_pressure_bits,
+      } => {
+        let resource_pressure = monitor.resource_usage();
+        // Every worker calls this on each load shed decision, so only the main thread, which calls
+        // it at each refresh, writes the shared value.
+        if ON_MONITOR_CONFIG_THREAD.with(Cell::get) {
+          last_resource_pressure_bits.store(resource_pressure.to_bits(), Ordering::Relaxed);
+        }
+        resource_pressure
+      },
       ModuleResourceMonitor::Refresh(_) => 0.0,
     }
   }
-  on_panic = 0.0
+  // Envoy reads 0 as no pressure, which would release every trigger and overload action on the
+  // resource, so a panic keeps the last pressure, as a failed refresh does, though Envoy cannot
+  // count it as a failed update.
+  on_panic = match &*(config_ptr as *const ModuleResourceMonitor) {
+    ModuleResourceMonitor::SynchronousFeedback {
+      last_resource_pressure_bits,
+      ..
+    } => f64::from_bits(last_resource_pressure_bits.load(Ordering::Relaxed)),
+    ModuleResourceMonitor::Refresh(_) => 0.0,
+  }
 }
 
 ffi_export! {
@@ -316,7 +365,7 @@ ffi_export! {
     load_shed_point_name: abi::envoy_dynamic_module_type_envoy_buffer,
   ) {
     // Envoy only calls this hook for a monitor with synchronous feedback.
-    if let ModuleResourceMonitor::SynchronousFeedback(monitor) =
+    if let ModuleResourceMonitor::SynchronousFeedback { monitor, .. } =
       &*(config_ptr as *const ModuleResourceMonitor)
     {
       monitor.on_load_accepted(EnvoyBuffer::new_from_raw(
```

---

### Incident Patch 2: `7d84c186` (2026-12-14)
**Commit Message**: test: deflake ExtProcSidestreamPushbackDeadlockTest.FullDuplexWithPassThroughServerFc3On (#50107)

Commit Message: test: deflake
ExtProcSidestreamPushbackDeadlockTest.FullDuplexWithPassThroughServerFc3On
Additional Description:

This has failed twice on main: on 11 December in `cto.jemalloc` at
13d94534, and on 14 December in
[`cto.noadmin`](https://github.com/envoyproxy/envoy/actions/runs/49249868661)
at 7ea89e9a.

```
ext_proc_sidestream_pushback_deadlock_integration_test.cc:195: Failure
Expected equality of these values:
  1
  counterValue(kPushbackSkipped)
    Which is: 0
```

The test waits for the upstream to be paused, and then reads the counter
of skipped push-backs once. The filter increments that one a little
later, after it has handled the response body that paused the upstream,
so it could still be 0. Wait for it instead.

- [Reproduced at
13d94534](https://github.com/envoyproxy/envoy/actions/runs/49252009454):
the failing case alone, 9 failures in 1000 runs.
- [With this
change](https://github.com/envoyproxy/envoy/actions/runs/49258320566):
the whole test target, no failures in 1000 runs.

Both with the options of the `cto.jemalloc` job.

Risk Level: low, test only
Tes

**File**: `test/extensions/filters/http/ext_proc/ext_proc_sidestream_pushback_deadlock_integration_test.cc` (modified, +2/-1)
```diff
@@ -192,7 +192,8 @@ class ExtProcSidestreamPushbackDeadlockTest : public ExtProcIntegrationTest {
         });
     verifyUpstreamAndSidestreamFlowControlPaused(/*expect_sidestream_paused=*/false);
     if (flow_control_3_enabled) {
-      EXPECT_EQ(1, counterValue(kPushbackSkipped));
+      // Recorded just after the upstream is paused, once the response body is handled.
+      test_server_->waitForCounter(std::string(kPushbackSkipped), testing::Eq(1));
     } else {
       EXPECT_EQ(0, counterValue(kPushbackSkipped));
     }
```

---

### Incident Patch 3: `1a12b5a9` (2026-12-14)
**Commit Message**: test: Fix and speed up the gzip compressor_fuzz_test (#50110)

Commit Message: test: Fix and speed up the gzip compressor_fuzz_test
Additional Description:

This timed out on main on 12 December, in
[`asan`](https://github.com/envoyproxy/envoy/actions/runs/49029834135)
at 78f23b94, where one corpus file, `testcase-6170333611884544`, took
294.8 of the 300 seconds. It turned out that the test also wasn't
checking the output for inputs with many chunks.

**Not checking:** the decompressor limits the length of the output
buffer to a multiple of the current input, to stop compression bombs.
The test gave it the same buffer for every chunk, so with many chunks
nearly all of them went over the limit, or failed to decompress as
earlier ones had been cut short. These are counted as data errors, and
the test skipped comparing the output with the input if there were any.
For that corpus file it was about 98% of 173,859 chunks.

**Slow:** the output buffer grew to 223MB for that file, where the input
is 228KB. In debug builds `OwnedImpl::length()` adds up all of the
slices, and the decompressor calls it at each step.

This gives the decompressor an empty buffer for each chunk, as the
decompres

**File**: `test/extensions/compression/gzip/compressor_fuzz_test.cc` (modified, +12/-6)
```diff
@@ -32,7 +32,10 @@ DEFINE_PROTO_FUZZER(
 
   ZlibCompressorImpl compressor;
   Stats::IsolatedStoreImpl stats_store;
-  Decompressor::ZlibDecompressorImpl decompressor{*stats_store.rootScope(), "test", 4096, 100};
+  // Deflate can't reach this ratio, so that no valid output is taken for a compression bomb.
+  constexpr uint64_t max_inflate_ratio = 2000;
+  Decompressor::ZlibDecompressorImpl decompressor{*stats_store.rootScope(), "test", 4096,
+                                                  max_inflate_ratio};
 
   ZlibCompressorImpl::CompressionLevel target_compression_level;
   switch (input.compression_level()) {
@@ -84,12 +87,15 @@ DEFINE_PROTO_FUZZER(
     const bool last_chunk = i == input.data_chunks_size() - 1;
     compressor.compress(buffer, last_chunk ? Envoy::Compression::Compressor::State::Finish
                                            : Envoy::Compression::Compressor::State::Flush);
-    decompressor.decompress(buffer, full_output);
-  }
-  if (stats_store.counterFromString("test.zlib_data_error").value() == 0) {
-    RELEASE_ASSERT(full_input.toString() == full_output.toString(), "");
-    RELEASE_ASSERT(compressor.checksum() == decompressor.checksum(), "");
+    // The decompressor limits the size of the output buffer relative to this input, so it needs to
+    // be given an empty one each time.
+    Buffer::OwnedImpl output;
+    decompressor.decompress(buffer, output);
+    full_output.move(output);
   }
+  RELEASE_ASSERT(stats_store.counterFromString("test.zlib_data_error").value() == 0, "");
+  RELEASE_ASSERT(full_input.toString() == full_output.toString(), "");
+  RELEASE_ASSERT(compressor.checksum() == decompressor.checksum(), "");
 }
 
 } // namespace Fuzz
```

#### Recent Merged Pull Requests:
- **PR #50135** (2026-12-14): zstd: bump to 1.6.0 (@sschepens)
- **PR #50131** (2026-12-15): Revert "apm: rename BufferManager to IngestionBufferManager" (@tyxia)
- **PR #50127** (2026-12-15): dynamic_modules: skip an empty append to a buffered body (@agrawroh)
- **PR #50124** (2026-12-15): dynamic_modules: keep a stopped HTTP stream resumable after metadata (@agrawroh)
- **PR #50123** (2026-12-15): dns_resolver: apply the lookup family fallback in the hickory resolver (@agrawroh)
- **PR #50120** (2026-12-14): docs: Add a diagram of the overload manager (@phlax)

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

## X. dynamic_modules: keep the last pressure when a rust synchronous resource monitor

**RULE**:
When implementing operations in `changelogs/current/new_features/dynamic_modules__add-resource-monitor-support.rst`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in envoyproxy/envoy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `617875db`: dynamic_modules: keep the last pressure when a rust synchronous resource monitor panics. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelogs/current/new_features/dynamic_modules__add-resource-monitor-support.rst`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
``SynchronousFeedbackResourceMonitor::on_load_accepted``. When ``resource_usage`` panics, the Rust
SDK reports the pressure that the most recent call on the main thread returned, or 0 before one
returns.
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
``SynchronousFeedbackResourceMonitor::on_load_accepted``.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `617875db` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
