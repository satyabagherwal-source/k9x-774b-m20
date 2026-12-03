# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: envoyproxy-envoy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "envoyproxy-envoy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T18:47:44.617Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-envoyproxy-envoy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [envoyproxy-envoy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T18:47:44.617Z`  
> **Learning ID**: `LEARN-EVO-envoyproxy-envoy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from envoyproxy-envoy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/envoyproxy-envoy-learnings.md`  
> **Source**: github ([https://github.com/envoyproxy/envoy](https://github.com/envoyproxy/envoy))  
> **Source Version**: `403d1161`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T18:47:29.780Z  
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
> **Harvest Timestamp**: 2026-12-03T18:47:29.774Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `envoyproxy/envoy`
- **Description**: Cloud-native high-performance edge/middle/service proxy
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: Cargo.toml, go.mod, README.md
- **Stars / Engagement**: 29345 stars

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

  bool isThreadSafe() { return getFilterCallbacks()->dispatcher().isThreadSafe(); };
  Event::Dispatcher& getDispatcher() { return getFilterCallbacks()->dispatcher(); }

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
- **Issue #49689** (2026-11-30): **docs: broken link to "IP-address lookup using LC-tries" paper in IP Tagging filter docs**
  *Symptoms*: *Title*: *docs: broken link to "IP-address lookup using LC-tries" paper in IP Tagging filter docs*  *Description*:  In the IP Tagging HTTP filter documentation, the reference link for **"IP-address lookup using LC-tries"** (originally pointing to a KTH page) is no longer available at that location.      * **Documentation page:** https://www.envoyproxy.io/docs/envoy/latest/configuration/http/http_filters/ip_tagging_filter#ip-tagging   *i am willing to submit a PR*

- **Issue #49165** (2026-11-12): **compat/openssl: prefixer fails to link on aarch64 hosts (x86_64 libstdc++.a)**
  *Symptoms*: *Title*: *compat/openssl: prefixer fails to link on aarch64 hosts (x86_64 libstdc++.a)*  *Description*:  `bazel build --config=openssl` cannot build the `compat/openssl` `prefixer` tool on a Linux aarch64 host. The tool is compiled for aarch64 but linked against the **x86_64** `libstdc++.a`:  ``` ld.lld: error: external/envoy_toolshed++gcc_extension+gcc_runtime_linux_x86_64/lib64/libstdc++.a(compatibility.o) is incompatible with elf64-littleaarch64 ld.lld: error: external/envoy_toolshed++gcc_extension+gcc_runtime_linux_x86_64/lib64/libstdc++.a(compatibility-debug_list.o) is incompatible with elf64-littleaarch64 ... (repeated for every object) ld.lld: error: too many errors emitted, stopping now (use --error-limit=0 to see all errors) Target //compat/openssl/prefixer:prefixer failed to build ```  `//compat/openssl:prefixed_ossl_source` runs the `prefixer`, so this blocks every `--config=openssl` build (including `//source/exe:envoy-static`) on aarch64, although `bazel/SSL.md` lists "Supported architectures: Linux x86_64, aarch64, ppc64le" for OpenSSL.  *Repro steps*:  * Host: Linux aarch64 (I used an NVIDIA BlueField-3 DPU). Build container: the  `docker.io/envoyproxy/envoy-build` image pinned in `.github/config.yml`. Bazel 9.3.2. * Source: `main` at 93aab937d9074b05c1b1d86dcfa85367a4cebf20 (`VERSION.txt` = 1.41.0-dev).  ``` bazel build -c opt --config=openssl //compat/openssl/prefixer:prefixer ```  I only reproduced this on the host above. The cause below is independent of th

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

### Incident Patch 1: `f521ea5d` (2026-12-03)
**Commit Message**: dfp: publish coalesced host updates before the loop polls for new events (#49781)

## Description

`ProxyFilterIntegrationTest.ReloadClusterAndAttachToCache` flakes on
main since #49570. The dynamic forward proxy cluster queues its host set
publish on a zero delay timer, and that timer runs in the next event
loop pass after the file events the pass's poll returns. When the main
thread is slow to reach that pass, the CDS update the test writes after
its first request runs first and replaces the cluster with the publish
still pending. The worker never gets the host in its host set, so the
reload does not drain the pool the first request opened to it, and the
wait for the upstream disconnect times out.

This PR schedules the publish for the current pass instead, so it runs
before the loop polls for new events. DNS results already queued in the
pass still share one publish. A new integration test holds the main
thread in the pass that handles the DNS result while the request
completes and the CDS update is written. It fails on every run without
the change.

A review asked to also drain the pools of hosts with a pending publish
from the cluster's destructor, which would cover a cluster 

**File**: `source/extensions/clusters/dynamic_forward_proxy/cluster.cc` (modified, +7/-2)
```diff
@@ -384,7 +384,12 @@ void Cluster::queueHostUpdate(const Upstream::HostVector& hosts_added,
     pending_hosts_removed_.push_back(host);
   }
   if (!host_update_flush_->enabled()) {
-    host_update_flush_->scheduleCallbackNextIteration();
+    // Publish at the end of this event loop pass, after the events the pass already holds, so the
+    // DNS results among them share one publish. Publishing before the loop polls for new events
+    // keeps an event that becomes ready later, such as a cluster update, from destroying the
+    // cluster with the publish pending, which would leave the pools that requests opened to these
+    // hosts through the host map undrained.
+    host_update_flush_->scheduleCallbackCurrentIteration();
   }
 }
 
@@ -395,7 +400,7 @@ void Cluster::flushHostUpdates() {
   pending_hosts_removed_.clear();
   if (!added.empty() || !removed.empty()) {
     // updatePriorityState rebuilds the full host set from host_map_, so one call publishes every
-    // change queued since the last pass, as one update per worker.
+    // change queued since the last publish, as one update per worker.
     updatePriorityState(added, removed);
   }
 }
```

**File**: `source/extensions/clusters/dynamic_forward_proxy/cluster.h` (modified, +3/-3)
```diff
@@ -250,9 +250,9 @@ class Cluster : public Upstream::BaseDynamicClusterImpl,
   void updatePriorityState(const Upstream::HostVector& hosts_added,
                            const Upstream::HostVector& hosts_removed)
       ABSL_LOCKS_EXCLUDED(host_map_lock_);
-  // True if host-set changes are queued and published once per main-loop pass instead of once per
-  // DNS result (dfp_cluster_coalesce_host_updates). Never true with outlier detection or health
-  // checking. Creates the flush callback on first use.
+  // True if host-set changes are queued and published together at the end of the main-loop pass
+  // instead of once per DNS result (dfp_cluster_coalesce_host_updates). Never true with outlier
+  // detection or health checking. Creates the flush callback on first use.
   bool coalesceHostUpdates();
   void queueHostUpdate(const Upstream::HostVector& hosts_added,
                        const Upstream::HostVector& hosts_removed);
```

**File**: `test/extensions/clusters/dynamic_forward_proxy/cluster_test.cc` (modified, +3/-1)
```diff
@@ -396,7 +396,9 @@ TEST_F(ClusterTest, CoalescedAddsPublishOnce) {
   makeTestHost("host2:0", "1.2.3.5");
   makeTestHost("host3:0", "1.2.3.6");
 
-  EXPECT_CALL(*host_update_flush_, scheduleCallbackNextIteration());
+  // The publish runs at the end of the current loop pass, before the loop polls for new events.
+  EXPECT_CALL(*host_update_flush_, scheduleCallbackCurrentIteration());
+  EXPECT_CALL(*host_update_flush_, scheduleCallbackNextIteration()).Times(0);
   EXPECT_CALL(*this, onMemberUpdateCb(_, _)).Times(0);
   for (const std::string host : {"host1:0", "host2:0", "host3:0"}) {
     EXPECT_TRUE(update_callbacks_->onDnsHostAddOrUpdate(host, host_map_[host]).ok());
```

**File**: `test/extensions/filters/http/dynamic_forward_proxy/BUILD` (modified, +2/-0)
```diff
@@ -133,6 +133,7 @@ envoy_extension_cc_test(
     deps = [
         ":modify_host_filter_lib",
         ":test_resolver_lib",
+        "//source/common/common:cleanup_lib",
         "//source/extensions/clusters/dns:dns_cluster_lib",
         "//source/extensions/clusters/dynamic_forward_proxy:cluster",
         "//source/extensions/filters/http/dynamic_forward_proxy:config",
@@ -145,6 +146,7 @@ envoy_extension_cc_test(
         "//test/test_common:registry_lib",
         "//test/test_common:test_runtime_lib",
         "//test/test_common:threadsafe_singleton_injector_lib",
+        "@abseil-cpp//absl/synchronization",
         "@envoy_api//envoy/config/bootstrap/v3:pkg_cc_proto",
         "@envoy_api//envoy/config/cluster/v3:pkg_cc_proto",
         "@envoy_api//envoy/extensions/filters/network/http_connection_manager/v3:pkg_cc_proto",
```

**File**: `test/extensions/filters/http/dynamic_forward_proxy/proxy_filter_integration_test.cc` (modified, +46/-0)
```diff
@@ -4,6 +4,7 @@
 #include "envoy/extensions/transport_sockets/quic/v3/quic_transport.pb.h"
 #include "envoy/extensions/transport_sockets/tls/v3/cert.pb.h"
 
+#include "source/common/common/cleanup.h"
 #include "source/common/tls/context_config_impl.h"
 #include "source/common/tls/ssl_socket.h"
 
@@ -17,6 +18,8 @@
 #include "test/test_common/test_runtime.h"
 #include "test/test_common/threadsafe_singleton_injector.h"
 
+#include "absl/synchronization/notification.h"
+
 using testing::Eq;
 using testing::Ge;
 using testing::HasSubstr;
@@ -857,6 +860,49 @@ TEST_P(ProxyFilterIntegrationTest, ReloadClusterAndAttachToCache) {
   EXPECT_EQ(1, test_server_->counter("dns_cache.foo.host_added")->value());
 }
 
+// Verify that a cluster reload that is ready by the time the main thread finishes the event loop
+// pass in which it handled a DNS result still drains the connection pool that a request opened to
+// the new host.
+TEST_P(ProxyFilterIntegrationTest, ReloadClusterReadyInDnsResultPass) {
+  Network::OverrideAddrInfoDnsResolverFactory factory;
+  Registry::InjectFactory<Network::DnsResolverFactory> inject_factory(factory);
+  Registry::InjectFactory<Network::DnsResolverFactory>::forceAllowDuplicates();
+
+  initializeWithArgs();
+  // Hold the main thread in the event loop pass in which it handles the DNS result. The worker
+  // serves the request meanwhile, through the cluster's host map.
+  // Shared, so that the main thread can still be leaving the wait when the test body returns.
+  auto release_main_thread = std::make_shared<absl::Notification>();
+  Network::TestResolver::setAfterResolveCallback(
+      [release_main_thread]() { release_main_thread->WaitForNotification(); });
+  Cleanup release_on_exit([release_main_thread]() {
+    Network::TestResolver::setAfterResolveCallback(nullptr);
+    if (!release_main_thread->HasBeenNotified()) {
+      release_main_thread->Notify();
+    }
+  });
+
+  codec_client_ = makeHttpConnection(lookupPort("http"));
+  auto response = codec_client_->makeHeaderOnlyRequest(default_request_headers_);
+  test_server_->waitForCounter("dns_cache.foo.dns_query_attempt", Eq(1));
+  Network::TestResolver::unblockResolve();
+  waitForNextUpstreamRequest();
+  upstream_request_->encodeHeaders(default_response_headers_, true);
+  ASSERT_TRUE(response->waitForEndStream());
+  EXPECT_EQ("200", response->headers().getStatusValue());
+
+  // Write the cluster update before the main thread polls for events again.
+  cluster_.mutable_circuit_breakers()->add_thresholds()->mutable_max_connections()->set_value(100);
+  cds_helper_.setCds({cluster_});
+  release_main_thread->Notify();
+  test_server_->waitForCounter("cluster_manager.cluster_modified", Eq(1));
+  test_server_->waitForGauge("cluster_manager.warming_clusters", Eq(0));
+
+  // The reload drains the pool of the old cluster's host, which closes the idle connection.
+  ASSERT_TRUE(fake_upstream_connection_->waitForDisconnect());
+  fake_upstream_connection_.reset();
+}
+
 // Verify that we expire hosts.
 TEST_P(ProxyFilterWithSimtimeIntegrationTest, RemoveHostViaTTL) {
   initializeWithArgs();
```

**File**: `test/extensions/filters/http/dynamic_forward_proxy/test_resolver.cc` (modified, +1/-0)
```diff
@@ -6,6 +6,7 @@ namespace Network {
 absl::Mutex TestResolver::resolution_mutex_;
 std::list<absl::AnyInvocable<void(std::optional<std::string> dns_override)>>
     TestResolver::blocked_resolutions_;
+std::function<void()> TestResolver::after_resolve_callback_;
 
 REGISTER_FACTORY(TestResolverFactory, DnsResolverFactory);
 
```

**File**: `test/extensions/filters/http/dynamic_forward_proxy/test_resolver.h` (modified, +24/-1)
```diff
@@ -1,5 +1,8 @@
 #pragma once
 
+#include <functional>
+#include <utility>
+
 #include "envoy/network/dns_resolver.h"
 
 #include "source/common/api/os_sys_calls_impl.h"
@@ -34,10 +37,29 @@ class TestResolver : public GetAddrInfoDnsResolver {
     }
   }
 
+  // Sets a callback that runs once, on the dispatcher thread right after the callback of the next
+  // completed resolution returns, so it runs in the same event loop pass as that callback.
+  static void setAfterResolveCallback(std::function<void()> after_resolve) {
+    absl::MutexLock guard(resolution_mutex_);
+    after_resolve_callback_ = std::move(after_resolve);
+  }
+
   ActiveDnsQuery* resolve(const std::string& dns_name, DnsLookupFamily dns_lookup_family,
                           ResolveCb callback) override {
+    ResolveCb wrapped_callback = [callback](ResolutionStatus status, absl::string_view details,
+                                            std::list<DnsResponse>&& response) {
+      callback(status, details, std::move(response));
+      std::function<void()> after_resolve;
+      {
+        absl::MutexLock guard(resolution_mutex_);
+        after_resolve = std::exchange(after_resolve_callback_, nullptr);
+      }
+      if (after_resolve) {
+        after_resolve();
+      }
+    };
     std::unique_ptr<PendingQuery> new_query =
-        std::make_unique<PendingQuery>(dns_name, dns_lookup_family, callback);
+        std::make_unique<PendingQuery>(dns_name, dns_lookup_family, std::move(wrapped_callback));
     PendingQuery* raw_new_query = new_query.get();
     absl::MutexLock guard(resolution_mutex_);
     blocked_resolutions_.push_back(
@@ -57,6 +79,7 @@ class TestResolver : public GetAddrInfoDnsResolver {
   static absl::Mutex resolution_mutex_;
   static std::list<absl::AnyInvocable<void(std::optional<std::string> dns_override)>>
       blocked_resolutions_ ABSL_GUARDED_BY(resolution_mutex_);
+  static std::function<void()> after_resolve_callback_ ABSL_GUARDED_BY(resolution_mutex_);
 };
 
 class TestResolverFactory : public DnsResolverFactory, public Logger::Loggable<Logger::Id::dns> {
```

---

### Incident Patch 2: `35bc1427` (2026-12-03)
**Commit Message**: xds: Clarify the tests of the xDS failover crash on shutdown (#49761)

Follow up to #49741, for the review of it by @ravenblackx:

- **The names of the tests** that were added now say what is expected:
- `ShutdownWithPrimaryStreamAfterPrimaryFailure` ->
`ShutdownWithPrimaryStreamAfterPrimaryFailureDoesNotCrash`
- `FailoverEstablishedOnTimerAfterPrimaryTwoFailures` ->
`FailoverNotEstablishedUntilTimerAfterPrimaryTwoFailures`
- `EstablishNewStreamBeforeFailoverConnectTimer` ->
`EstablishNewStreamBeforeTimerDisablesTimerAndConnectsToFailover`
- `CloseStreamBeforeFailoverConnectTimer` ->
`CloseStreamBeforeTimerDisablesTimerAndDoesNotConnectToFailover`
- **The integration test says that it is a regression test**, and where
Envoy crashed before the fix. It also now has a validation of its own:
that there is no connection to the failover once the server has shut
down. That is only validated for EnvoyGrpc: a GoogleGrpc client may
connect when it is created, so with it there can be a connection to the
failover from before the shutdown.
- **The integration test is no longer skipped for GoogleGrpc.** It was
EnvoyGrpc that crashed, as it establishes a stream using the thread
local cluster, whi

**File**: `test/extensions/config_subscription/grpc/grpc_mux_failover_test.cc` (modified, +3/-3)
```diff
@@ -725,7 +725,7 @@ TEST_F(GrpcMuxFailoverTest, CloseStreamWhenConnectedToFailover) {
 
 // Validates that the failover stream is not established from the callback of
 // the primary stream that observes the second failure, but once the timer expires.
-TEST_F(GrpcMuxFailoverTest, FailoverEstablishedOnTimerAfterPrimaryTwoFailures) {
+TEST_F(GrpcMuxFailoverTest, FailoverNotEstablishedUntilTimerAfterPrimaryTwoFailures) {
   connectingToPrimary();
 
   EXPECT_CALL(grpc_mux_callbacks_, onEstablishmentFailure(true));
@@ -744,7 +744,7 @@ TEST_F(GrpcMuxFailoverTest, FailoverEstablishedOnTimerAfterPrimaryTwoFailures) {
 
 // Validates that a call to establishNewStream before the timer expires
 // disables the timer and establishes the failover stream.
-TEST_F(GrpcMuxFailoverTest, EstablishNewStreamBeforeFailoverConnectTimer) {
+TEST_F(GrpcMuxFailoverTest, EstablishNewStreamBeforeTimerDisablesTimerAndConnectsToFailover) {
   connectingToPrimary();
 
   EXPECT_CALL(grpc_mux_callbacks_, onEstablishmentFailure(true));
@@ -762,7 +762,7 @@ TEST_F(GrpcMuxFailoverTest, EstablishNewStreamBeforeFailoverConnectTimer) {
 
 // Validates that closing the stream before the timer expires disables the
 // timer, so that the failover stream is not established after it.
-TEST_F(GrpcMuxFailoverTest, CloseStreamBeforeFailoverConnectTimer) {
+TEST_F(GrpcMuxFailoverTest, CloseStreamBeforeTimerDisablesTimerAndDoesNotConnectToFailover) {
   connectingToPrimary();
 
   EXPECT_CALL(grpc_mux_callbacks_, onEstablishmentFailure(true));
```

**File**: `test/extensions/config_subscription/grpc/xds_failover_integration_test.cc` (modified, +22/-9)
```diff
@@ -369,14 +369,16 @@ TEST_P(XdsFailoverAdsIntegrationTest, StartupPrimaryNotResponding) {
   validateAllXdsResponsesAndDataplaneRequest(failover_xds_stream_.get());
 }
 
-// Validates that Envoy can be shut down while a stream to the primary is open, after a failure
-// of the primary and before the primary responded. The stream is closed as the server shuts
-// down, which is the second consecutive failure of the primary, and at that point a stream to
-// the failover cannot be established.
-TEST_P(XdsFailoverAdsIntegrationTest, ShutdownWithPrimaryStreamAfterPrimaryFailure) {
-  // With EnvoyGrpc a stream is established using the thread local cluster, which is being
-  // destroyed when the stream is closed.
-  SKIP_IF_GRPC_CLIENT(Grpc::ClientType::GoogleGrpc);
+// Regression test: validates that Envoy does not crash, and does not connect to the failover,
+// when it is shut down while a stream to the primary is open, after a failure of the primary and
+// before the primary responded.
+//
+// The stream is closed as the server shuts down, which is the second consecutive failure of the
+// primary, and so what triggers the failover. With EnvoyGrpc a stream is established using the
+// thread local cluster, which is being destroyed at that point: establishing the stream to the
+// failover from the callback of the primary stream, as was done, crashed. GoogleGrpc does not use
+// the thread local cluster, and is run to validate that the shutdown is the same for it.
+TEST_P(XdsFailoverAdsIntegrationTest, ShutdownWithPrimaryStreamAfterPrimaryFailureDoesNotCrash) {
   initialize();
 
   // Expect a connection to the primary. Reject the connection immediately.
@@ -391,10 +393,21 @@ TEST_P(XdsFailoverAdsIntegrationTest, ShutdownWithPrimaryStreamAfterPrimaryFailu
   createXdsConnection();
   ASSERT_TRUE(xds_connection_->waitForNewStream(*dispatcher_, xds_stream_));
 
-  // Shut the server down with the stream open.
+  // Shut the server down with the stream open. This is where Envoy crashed before the fix: there
+  // is no other failure to expect here, the validation is that the server shuts down, and that
+  // the test gets past this.
   test_server_.reset();
   ASSERT_TRUE(xds_connection_->waitForDisconnect());
   xds_connection_.reset();
+
+  // The connection to the failover is deferred, and is not made once the server is shutting down,
+  // so a failure is expected here. Setting smaller timeout to avoid long execution times.
+  // This is only validated for EnvoyGrpc: a GoogleGrpc client may connect when it is created,
+  // so with it there can be a connection to the failover from before the shutdown.
+  if (clientType() == Grpc::ClientType::EnvoyGrpc) {
+    EXPECT_FALSE(failover_xds_upstream_->waitForHttpConnection(
+        *dispatcher_, failover_xds_connection_, std::chrono::seconds(1)));
+  }
 }
 
 // Validates that when there's a failover defined, and the primary returns a
```

---

### Incident Patch 3: `eec824dd` (2026-12-03)
**Commit Message**: stats: build explicit tag names and tags only when creating a stat (#49793)

Commit Message: stats: build explicit tag names and tags only when
creating a stat

Additional Description:
In the explicit-tags mode, every lookup of a stat built its
tag-extracted name and merged the scope tags with the stat's own tags,
although only the flat name is needed to find an existing stat. The
tag-extracted name and the tags are only needed when the stat is
created, so most of that work was thrown away on every lookup.

- `TagStatNameJoiner`: the explicit-tags constructor now joins only the
flat name. The tag-extracted name is joined on first use, and the
effective tags are built on first use too. When only the scope tags or
only the stat's own tags are present, that span is returned as is
instead of being copied.
- `ThreadLocalStoreImpl::safeMakeStat` takes the joiner and reads the
tag-extracted name and tags only when it creates a stat.
- `TaggedCodeStatsImpl`: with an empty prefix (the router, ext_authz and
ratelimit call sites), the precomputed names are used directly instead
of building two joiners per counter.

The legacy tag-extraction mode is unaffected.

Benchmark (`-c opt`, `//test/co

**File**: `source/common/http/codes.cc` (modified, +12/-1)
```diff
@@ -300,6 +300,17 @@ void TaggedCodeStatsImpl::incCounter(Stats::Scope& scope,
 
 void TaggedCodeStatsImpl::incCounter(Stats::Scope& scope, Stats::StatName prefix,
                                      CodeStatName leaf) const {
+  if (prefix.empty()) {
+    // Most callers pass no prefix. The joiners below would only hand back the names as they are,
+    // so use them directly and skip building the joiners on every charge.
+    if (leaf.tag_.first.empty()) {
+      scope.counterFromStatName(leaf.name_).inc();
+    } else {
+      scope.counterFromTaggedName(leaf.base_name_, Stats::StatNameTagSpan{leaf.tag_}, leaf.name_)
+          .inc();
+    }
+    return;
+  }
   incCounter(scope, {prefix, leaf.base_name_},
              leaf.tag_.first.empty() ? Stats::StatNameTagSpan{} : Stats::StatNameTagSpan{leaf.tag_},
              {prefix, leaf.name_});
@@ -397,7 +408,7 @@ void TaggedCodeStatsImpl::chargeBasicResponseStat(Stats::Scope& scope, Stats::St
   ASSERT(&symbol_table_ == &scope.symbolTable());
 
   // Build a dynamic stat for the response code and increment it.
-  incCounter(scope, {prefix, basic_rq_names_.completed()});
+  incCounter(scope, prefix, basic_rq_names_.completed());
 
   if (!exclude_http_code_stats) {
     const CodeStatName rq_group = basic_rq_names_.statusClass(response_code);
```

**File**: `source/common/stats/tag_utility.cc` (modified, +38/-16)
```diff
@@ -28,7 +28,7 @@ StatNameVec nameAndTags(StatName tagged_prefix, StatName name, StatNameTagSpan n
 TagStatNameJoiner::TagStatNameJoiner(StatName prefix, StatName stat_name,
                                      std::optional<StatNameTagSpan> stat_name_tags,
                                      SymbolTable& symbol_table)
-    : stat_name_tags_(stat_name_tags) {
+    : tag_extracted_name_joined_(true), stat_name_tags_(stat_name_tags) {
   prefix_joiner_.join({prefix, stat_name}, symbol_table);
   tag_extracted_name_ = prefix_joiner_.statName();
 
@@ -43,24 +43,16 @@ TagStatNameJoiner::TagStatNameJoiner(StatName prefix, StatName stat_name,
 TagStatNameJoiner::TagStatNameJoiner(StatName prefix, StatNameTagSpan prefix_tags,
                                      StatName tagged_prefix, StatName name,
                                      StatNameTagSpan name_tags, StatName tagged_name,
-                                     SymbolTable& symbol_table) {
-  // The final tag-extracted name never includes tag values: it is the scope's tag-extracted
-  // prefix joined with the stat's tag-extracted name.
-  prefix_joiner_.join({prefix, name}, symbol_table);
-  tag_extracted_name_ = prefix_joiner_.statName();
-
-  // Effective tags = prefix tags (inherited from the scope) + name tags (provided by the
-  // caller). These are copied into effective_tags_, owned by this Joiner; the underlying symbols
-  // must remain valid (in the symbol table) for the Joiner's lifetime.
-  effective_tags_.reserve(prefix_tags.size() + name_tags.size());
-  effective_tags_.insert(effective_tags_.end(), prefix_tags.begin(), prefix_tags.end());
-  effective_tags_.insert(effective_tags_.end(), name_tags.begin(), name_tags.end());
-
-  if (effective_tags_.empty()) {
+                                     SymbolTable& symbol_table)
+    : prefix_(prefix), name_(name), prefix_tags_(prefix_tags), name_tags_(name_tags),
+      symbol_table_(&symbol_table) {
+  // Only the flat name is joined here, as it is all a lookup of an existing stat needs. The
+  // tag-extracted name and the effective tags are built on first use.
+  if (prefix_tags.empty() && name_tags.empty()) {
     // No tags: the tagged prefix and tagged name are strictly the same as the tag-extracted
     // prefix and tag-extracted name, respectively. In this case we can skip joining and just
     // reuse the tag-extracted name as the tagged (full) name.
-    name_with_tags_ = tag_extracted_name_;
+    name_with_tags_ = tagExtractedName();
     return;
   }
 
@@ -86,6 +78,36 @@ TagStatNameJoiner::TagStatNameJoiner(StatName prefix, StatNameTagSpan prefix_tag
   name_with_tags_ = full_name_joiner_.statName();
 }
 
+StatName TagStatNameJoiner::tagExtractedName() const {
+  if (!tag_extracted_name_joined_) {
+    // The final tag-extracted name never includes tag values: it is the scope's tag-extracted
+    // prefix joined with the stat's tag-extracted name.
+    prefix_joiner_.join({prefix_, name_}, *symbol_table_);
+    tag_extracted_name_ = prefix_joiner_.statName();
+    tag_extracted_name_joined_ = true;
+  }
+  return tag_extracted_name_;
+}
+
+std::optional<StatNameTagSpan> TagStatNameJoiner::effectiveTags() const {
+  if (stat_name_tags_.has_value()) {
+    return stat_name_tags_;
+  }
+  if (prefix_tags_.empty()) {
+    return name_tags_.empty() ? std::nullopt : std::optional<StatNameTagSpan>(name_tags_);
+  }
+  if (name_tags_.empty()) {
+    return prefix_tags_;
+  }
+  // Effective tags = prefix tags (inherited from the scope) + name tags (provided by the caller).
+  if (effective_tags_.empty()) {
+    effective_tags_.reserve(prefix_tags_.size() + name_tags_.size());
+    effective_tags_.insert(effective_tags_.end(), prefix_tags_.begin(), prefix_tags_.end());
+    effective_tags_.insert(effective_tags_.end(), name_tags_.begin(), name_tags_.end());
+  }
+  return StatNameTagSpan(effective_tags_);
+}
+
 bool isTagValueValid(absl::string_view name) {
   return Config::doesTagNameValueMatchInvalidCharRegex(name);
 }
```

**File**: `source/common/stats/tag_utility.h` (modified, +20/-17)
```diff
@@ -51,9 +51,10 @@ class TagStatNameJoiner {
   StatName nameWithTags() const { return name_with_tags_; }
 
   /**
-   * @return StatName the stat name without the tags appended.
+   * @return StatName the stat name without the tags appended. For the explicit-tags constructor
+   * this is joined on first use, as only a stat that has to be created needs it.
    */
-  StatName tagExtractedName() const { return tag_extracted_name_; }
+  StatName tagExtractedName() const;
 
   /**
    * @return the optional effective tags. std::nullopt (no explicit tags) is preserved so that
@@ -63,21 +64,22 @@ class TagStatNameJoiner {
    * the legacy constructor stores the caller-owned span directly (`stat_name_tags_`); the
    * explicit-tags constructor derives and owns them in `effective_tags_`.
    */
-  std::optional<StatNameTagSpan> effectiveTags() const {
-    if (stat_name_tags_.has_value()) {
-      return stat_name_tags_;
-    }
-    if (!effective_tags_.empty()) {
-      return StatNameTagSpan(effective_tags_);
-    }
-    return std::nullopt;
-  }
+  std::optional<StatNameTagSpan> effectiveTags() const;
 
 private:
+  // Set only by the explicit-tags constructor, for the tag-extracted name and the effective tags
+  // that are built on first use.
+  StatName prefix_;
+  StatName name_;
+  StatNameTagSpan prefix_tags_;
+  StatNameTagSpan name_tags_;
+  const SymbolTable* symbol_table_{};
+
   // TODO(snowp): This isn't really "tag extracted", but we'll use this for the sake of consistency
   // until we can change the naming convention throughout.
-  StatName tag_extracted_name_;
-  StatNameJoiner prefix_joiner_;
+  mutable StatName tag_extracted_name_;
+  mutable bool tag_extracted_name_joined_{};
+  mutable StatNameJoiner prefix_joiner_;
   StatNameJoiner full_name_joiner_;
   StatName name_with_tags_;
 
@@ -86,10 +88,11 @@ class TagStatNameJoiner {
   // lifetime. effectiveTags() returns this directly when set.
   std::optional<StatNameTagSpan> stat_name_tags_;
 
-  // Set only by the explicit-tags constructor: the inherited (prefix) tags followed by this
-  // element's own (name) tags, owned (copied) by this joiner. effectiveTags() returns a span over
-  // this when it is non-empty.
-  StatNameTagVec effective_tags_;
+  // Built by effectiveTags() for the explicit-tags constructor when both the inherited (prefix)
+  // tags and this element's own (name) tags are present: the prefix tags followed by the name
+  // tags, owned (copied) by this joiner. When only one of them is present it is returned as is.
+  // The prefix and name tags must outlive this joiner.
+  mutable StatNameTagVec effective_tags_;
 };
 
 bool isTagNameValid(absl::string_view name);
```

**File**: `source/common/stats/thread_local_store.cc` (modified, +7/-8)
```diff
@@ -609,11 +609,12 @@ bool ThreadLocalStoreImpl::checkAndRememberRejection(StatName name,
 
 template <class StatType>
 StatType& ThreadLocalStoreImpl::ScopeImpl::safeMakeStat(
-    StatName full_stat_name, StatName name_no_tags, std::optional<StatNameTagSpan> stat_name_tags,
+    const TagUtility::TagStatNameJoiner& joiner,
     StatNameHashMap<RefcountPtr<StatType>>& central_cache_map,
     StatsMatcher::FastResult fast_reject_result, StatNameStorageSet& central_rejected_stats,
     MakeStatFn<StatType> make_stat, StatRefMap<StatType>* tls_cache,
     StatNameHashSet* tls_rejected_stats, StatType& null_stat) {
+  const StatName full_stat_name = joiner.nameWithTags();
 
   if (tls_rejected_stats != nullptr &&
       tls_rejected_stats->find(full_stat_name) != tls_rejected_stats->end()) {
@@ -641,6 +642,7 @@ StatType& ThreadLocalStoreImpl::ScopeImpl::safeMakeStat(
     return null_stat;
   } else {
     // Stat creation here. Check limits.
+    const std::optional<StatNameTagSpan> stat_name_tags = joiner.effectiveTags();
     RefcountPtr<StatType> stat;
     if constexpr (std::is_same_v<StatType, Counter>) {
       if (limits_.max_counters.has_value() &&
@@ -672,7 +674,7 @@ StatType& ThreadLocalStoreImpl::ScopeImpl::safeMakeStat(
     }
     // The allocator keeps the tags a stat was created with, so extract only for a name it lacks.
     if (stat == nullptr) {
-      StatNameTagHelper tag_helper(parent_, name_no_tags, stat_name_tags);
+      StatNameTagHelper tag_helper(parent_, joiner.tagExtractedName(), stat_name_tags);
       stat = make_stat(parent_.alloc_, full_stat_name, tag_helper.tagExtractedName(),
                        tag_helper.statNameTags());
     }
@@ -765,8 +767,7 @@ Counter& ThreadLocalStoreImpl::ScopeImpl::getOrCreateCounterBase(
 
   const CentralCacheEntrySharedPtr& central_cache = centralCacheNoThreadAnalysis();
   return safeMakeStat<Counter>(
-      final_stat_name, joiner.tagExtractedName(), joiner.effectiveTags(), central_cache->counters_,
-      fast_reject_result, central_cache->rejected_stats_,
+      joiner, central_cache->counters_, fast_reject_result, central_cache->rejected_stats_,
       [](Allocator& allocator, StatName name, StatName tag_extracted_name, StatNameTagSpan tags)
           -> CounterSharedPtr { return allocator.makeCounter(name, tag_extracted_name, tags); },
       tls_cache, tls_rejected_stats, parent_.null_counter_);
@@ -863,8 +864,7 @@ ThreadLocalStoreImpl::ScopeImpl::getOrCreateGaugeBase(const TagUtility::TagStatN
 
   const CentralCacheEntrySharedPtr& central_cache = centralCacheNoThreadAnalysis();
   Gauge& gauge = safeMakeStat<Gauge>(
-      final_stat_name, joiner.tagExtractedName(), joiner.effectiveTags(), central_cache->gauges_,
-      fast_reject_result, central_cache->rejected_stats_,
+      joiner, central_cache->gauges_, fast_reject_result, central_cache->rejected_stats_,
       [import_mode](Allocator& allocator, StatName name, StatName tag_extracted_name,
                     StatNameTagSpan tags) -> GaugeSharedPtr {
         return allocator.makeGauge(name, tag_extracted_name, tags, import_mode);
@@ -1041,8 +1041,7 @@ TextReadout& ThreadLocalStoreImpl::ScopeImpl::getOrCreateTextReadoutBase(
 
   const CentralCacheEntrySharedPtr& central_cache = centralCacheNoThreadAnalysis();
   return safeMakeStat<TextReadout>(
-      final_stat_name, joiner.tagExtractedName(), joiner.effectiveTags(),
-      central_cache->text_readouts_, fast_reject_result, central_cache->rejected_stats_,
+      joiner, central_cache->text_readouts_, fast_reject_result, central_cache->rejected_stats_,
       [](Allocator& allocator, StatName name, StatName tag_extracted_name,
          StatNameTagSpan tags) -> TextReadoutSharedPtr {
         return allocator.makeTextReadout(name, tag_extracted_name, tags);
```

**File**: `source/common/stats/thread_local_store.h` (modified, +5/-7)
```diff
@@ -435,20 +435,18 @@ class ThreadLocalStoreImpl : Logger::Loggable<Logger::Id::stats>, public StoreRo
      * allocator, or creating it. Without explicit tags, extraction and make_stat are skipped
      * when the allocator already has the full name.
      *
-     * @param full_stat_name the full name of the stat with appended tags.
-     * @param name_no_tags the full name without appended tags, used for extraction when needed
-     *     or as the tag-extracted name when explicit tags are supplied.
-     * @param stat_name_tags optional explicit tags. A present but empty span is explicit;
-     *     extraction occurs only when absent and the allocator lacks the full name.
+     * @param joiner the joined names of the stat. Its full name with appended tags is the cache
+     *     key; its tag-extracted name and optional explicit tags are read only to create the stat.
+     *     A present but empty tag span is explicit; extraction occurs only when the tags are
+     *     absent and the allocator lacks the full name.
      * @param central_cache_map a map from name to the desired object in the central cache.
      * @param make_stat a function to obtain the stat on a cache miss when tags are explicit
      *     or the allocator lookup misses.
      * @param tls_ref possibly null reference to a cache entry for this stat, which will be
      *     used if non-empty, or filled in if empty (and non-null).
      */
     template <class StatType>
-    StatType& safeMakeStat(StatName full_stat_name, StatName name_no_tags,
-                           std::optional<StatNameTagSpan> stat_name_tags,
+    StatType& safeMakeStat(const TagUtility::TagStatNameJoiner& joiner,
                            StatNameHashMap<RefcountPtr<StatType>>& central_cache_map,
                            StatsMatcher::FastResult fast_reject_result,
                            StatNameStorageSet& central_rejected_stats,
```

**File**: `test/common/http/BUILD` (modified, +4/-0)
```diff
@@ -250,9 +250,13 @@ envoy_cc_benchmark_binary(
     srcs = ["codes_speed_test.cc"],
     deps = [
         "//source/common/http:codes_lib",
+        "//source/common/stats:allocator_lib",
         "//source/common/stats:isolated_store_lib",
         "//source/common/stats:stats_lib",
+        "//source/common/stats:tag_producer_lib",
+        "//source/common/stats:thread_local_store_lib",
         "@benchmark",
+        "@envoy_api//envoy/config/metrics/v3:pkg_cc_proto",
     ],
 )
 
```

**File**: `test/common/http/codes_speed_test.cc` (modified, +132/-0)
```diff
@@ -6,11 +6,15 @@
 #include <string>
 #include <vector>
 
+#include "envoy/config/metrics/v3/stats.pb.h"
 #include "envoy/stats/stats.h"
 
 #include "source/common/http/codes.h"
+#include "source/common/stats/allocator.h"
 #include "source/common/stats/isolated_store_impl.h"
 #include "source/common/stats/symbol_table.h"
+#include "source/common/stats/tag_producer_impl.h"
+#include "source/common/stats/thread_local_store.h"
 
 #include "benchmark/benchmark.h"
 
@@ -96,6 +100,90 @@ template <class SymbolTableClass> class CodeUtilitySpeedTest {
   const Stats::StatName vhost_name_;
 };
 
+// Charges the response stats to a ThreadLocalStoreImpl as the server does, with a tagged cluster
+// scope, in either the explicit-tags or the tag-extraction mode.
+class StoreCodeStatsSpeedTest {
+public:
+  explicit StoreCodeStatsSpeedTest(bool explicit_tags)
+      : alloc_(symbol_table_), store_(alloc_), pool_(symbol_table_), from_az_(pool_.add("from_az")),
+        req_vcluster_name_(pool_.add("req_vcluster_name")),
+        test_cluster_(pool_.add("test-cluster")), test_vhost_(pool_.add("test-vhost")),
+        to_az_(pool_.add("to_az")), vhost_name_(pool_.add("vhost_name")) {
+    store_.setTagProducer(Stats::TagProducerImpl::createTagProducer(
+                              envoy::config::metrics::v3::StatsConfig(), Stats::TagVector())
+                              .value());
+    store_.setUseExplicitTags(explicit_tags);
+    if (explicit_tags) {
+      code_stats_ = std::make_unique<Http::TaggedCodeStatsImpl>(symbol_table_);
+    } else {
+      code_stats_ = std::make_unique<Http::CodeStatsImpl>(symbol_table_);
+    }
+    cluster_scope_ = store_.createScopeWithTaggedName(
+        "cluster", {Stats::TagStringView{"envoy.cluster_name", "test-cluster"}},
+        "cluster.test-cluster.");
+  }
+
+  void addResponse(uint64_t code, bool canary, bool internal_request,
+                   Stats::StatName request_vhost_name = Stats::StatName(),
+                   Stats::StatName request_vcluster_name = Stats::StatName(),
+                   Stats::StatName from_az = Stats::StatName(),
+                   Stats::StatName to_az = Stats::StatName()) {
+    Http::CodeStats::ResponseStatInfo info{*store_.rootScope(),
+                                           *cluster_scope_,
+                                           Stats::StatName(),
+                                           code,
+                                           internal_request,
+                                           request_vhost_name,
+                                           Stats::StatName(),
+                                           request_vcluster_name,
+                                           from_az,
+                                           to_az,
+                                           canary};
+
+    code_stats_->chargeResponseStat(info, false);
+  }
+
+  void addResponses() {
+    addResponse(201, false, false);
+    addResponse(301, false, true);
+    addResponse(401, false, false);
+    addResponse(501, false, true);
+    addResponse(200, true, true);
+    addResponse(300, false, false);
+    addResponse(500, true, false);
+    addResponse(200, false, false, test_vhost_, test_cluster_);
+    addResponse(200, false, false, Stats::StatName(), Stats::StatName(), from_az_, to_az_);
+  }
+
+  void responseTiming() {
+    Http::CodeStats::ResponseTimingInfo info{*store_.rootScope(),
+                                             *cluster_scope_,
+                                             Stats::StatName(),
+                                             std::chrono::milliseconds(5),
+                                             true,
+                                             true,
+                                             vhost_name_,
+                                             Stats::StatName(),
+                                             req_vcluster_name_,
+                                             from_az_,
+                                             to_az_};
+    code_stats_->chargeResponseTiming(info);
+  }
+
+  Stats::SymbolTableImpl symbol_table_;
+  Stats::Allocator alloc_;
+  Stats::ThreadLocalStoreImpl store_;
+  Stats::ScopeSharedPtr cluster_scope_;
+  std::unique_ptr<Http::CodeStats> code_stats_;
+  Stats::StatNamePool pool_;
+  const Stats::StatName from_az_;
+  const Stats::StatName req_vcluster_name_;
+  const Stats::StatName test_cluster_;
+  const Stats::StatName test_vhost_;
+  const Stats::StatName to_az_;
+  const Stats::StatName vhost_name_;
+};
+
 } // namespace Http
 } // namespace Envoy
 
@@ -144,3 +232,47 @@ static void BM_ResponseTimingRealSymtabWithPrefix(benchmark::State& state) {
   }
 }
 BENCHMARK(BM_ResponseTimingRealSymtabWithPrefix);
+
+// NOLINTNEXTLINE(readability-identifier-naming)
+static void BM_AddResponsesStoreTagExtraction(benchmark::State& state) {
+  Envoy::Http::StoreCodeStatsSpeedTest context(false);
+
+  for (auto _ : state) {
+    UNREFERENCED_PARAMETER(_);
+   
```

**File**: `test/common/stats/tag_utility_test.cc` (modified, +6/-1)
```diff
@@ -101,7 +101,12 @@ TEST_F(TagUtilityTest, TagAwareInheritedPlusOwnTags) {
   EXPECT_EQ("cluster.rq", symbol_table_.toString(joiner.tagExtractedName()));
   EXPECT_EQ("cluster.foo.rq.method.get", symbol_table_.toString(joiner.nameWithTags()));
   ASSERT_TRUE(joiner.effectiveTags().has_value());
-  EXPECT_EQ(2, joiner.effectiveTags()->size());
+  ASSERT_EQ(2, joiner.effectiveTags()->size());
+  // Scope tags come first.
+  EXPECT_EQ("cluster_name", symbol_table_.toString((*joiner.effectiveTags())[0].first));
+  EXPECT_EQ("foo", symbol_table_.toString((*joiner.effectiveTags())[0].second));
+  EXPECT_EQ("method", symbol_table_.toString((*joiner.effectiveTags())[1].first));
+  EXPECT_EQ("get", symbol_table_.toString((*joiner.effectiveTags())[1].second));
 }
 
 // An empty operand makes the join a no-op, and the joiner references the other name directly
```

#### Recent Merged Pull Requests:
- **PR #49808** (2026-12-03): deps: Bump toolshed actions -> actions-v0.4.37 (@dependency-envoy[bot])
- **PR #49802** (2026-12-03): deps: Bump `bazel-registry` -> 81bc9d3 (+envoy-examples) (@dependency-envoy[bot])
- **PR #49798** (2026-12-03): [bp/v1.40] ext_proc: Do not send the request headers on after a local response has started (#49416) (@jwendell)
- **PR #49796** (2026-12-03): ci/scorecard: Bump scorecard-action to v2.6.0 (@phlax)
- **PR #49793** (2026-12-03): stats: build explicit tag names and tags only when creating a stat (@wbpcode)
- **PR #49790** (2026-12-03): dynamic_modules: defer every upstream bridge response send made during a module hook (@agrawroh)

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

## X. dfp: publish coalesced host updates before the loop polls for new events

**RULE**:
When implementing operations in `source/extensions/clusters/dynamic_forward_proxy/cluster.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in envoyproxy/envoy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f521ea5d`: dfp: publish coalesced host updates before the loop polls for new events. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `source/extensions/clusters/dynamic_forward_proxy/cluster.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    // Publish at the end of this event loop pass, after the events the pass already holds, so the
    // DNS results among them share one publish. Publishing before the loop polls for new events
    // keeps an event that becomes ready later, such as a cluster update, from destroying the
    // cluster with the publish pending, which would leave the pools that requests opened to these
    // hosts through the host map undrained.
    host_update_flush_->scheduleCallbackCurrentIteration();
    // change queued since the last publish, as one update per worker.
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    host_update_flush_->scheduleCallbackNextIteration();
    // change queued since the last pass, as one update per worker.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f521ea5d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
