# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: envoyproxy-envoy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "envoyproxy-envoy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T19:13:08.442Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-envoyproxy-envoy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [envoyproxy-envoy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T19:13:08.442Z`  
> **Learning ID**: `LEARN-EVO-envoyproxy-envoy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from envoyproxy-envoy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/envoyproxy-envoy-learnings.md`  
> **Source**: github ([https://github.com/envoyproxy/envoy](https://github.com/envoyproxy/envoy))  
> **Source Version**: `04e8114e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T19:12:56.967Z  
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
> **Harvest Timestamp**: 2026-12-18T19:12:56.960Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `envoyproxy/envoy`
- **Description**: Cloud-native high-performance edge/middle/service proxy
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: Cargo.toml, go.mod, README.md
- **Stars / Engagement**: 29405 stars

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

### Incident Patch 1: `e2598550` (2026-12-18)
**Commit Message**: tcp_proxy: fix double counting of tunnel bytes (#48644)

fixes: https://github.com/envoyproxy/envoy/issues/48643

Relevant filter config (`connect` is an HTTP/1.1 upstream):

```yaml
name: envoy.filters.network.tcp_proxy
typed_config:
  "@type": type.googleapis.com/envoy.extensions.filters.network.tcp_proxy.v3.TcpProxy
  stat_prefix: tcp
  cluster: connect
  tunneling_config:
    hostname: database.example:1433
  access_log:
    - name: envoy.access_loggers.stdout
      typed_config:
        "@type": type.googleapis.com/envoy.extensions.access_loggers.stream.v3.StdoutAccessLog
        log_format:
          json_format:
            upstream_sent: "%UPSTREAM_WIRE_BYTES_SENT%"
            upstream_received: "%UPSTREAM_WIRE_BYTES_RECEIVED%"
            downstream_received: "%DOWNSTREAM_WIRE_BYTES_RECEIVED%"
            downstream_sent: "%DOWNSTREAM_WIRE_BYTES_SENT%"
```

[Reproducer](https://github.com/AntonKanug/connect-double-count): **100
payload bytes each way**, plus **71 request-header bytes** and **39
response-header bytes**.

| Counter | Envoy 1.40.0 | With this fix (matches expected) |
|---|---:|---:|
| `upstream_sent` | 271 | 171 |
| `upstream_received` | 239 | 139 |
| `downs

**File**: `changelogs/current/bug_fixes/tcp_proxy__tunnel-byte-accounting.rst` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+Fixed double counting of upstream wire bytes for TCP-over-HTTP tunnels. The HTTP codec now owns
+upstream byte accounting, including buffered early data, while raw TCP accounting is unchanged.
```

**File**: `envoy/tcp/upstream.h` (modified, +8/-0)
```diff
@@ -146,6 +146,14 @@ class GenericUpstream : public Event::DeferredDeletable {
    */
   virtual void encodeData(Buffer::Instance& data, bool end_stream) PURE;
 
+  /**
+   * Whether the upstream updates the upstream bytes meter in the downstream StreamInfo.
+   * Implementations returning true must account for both sent and received bytes in that meter.
+   * The TCP proxy will then only update its downstream bytes meter. Implementations returning
+   * false rely on the TCP proxy to account for upstream payload bytes.
+   */
+  virtual bool accountsForUpstreamBytes() const { return false; }
+
   /**
    * Adds a callback to be called when the data is sent to the kernel.
    * @param cb supplies the callback to be called
```

**File**: `source/common/tcp_proxy/tcp_proxy.cc` (modified, +8/-3)
```diff
@@ -952,6 +952,7 @@ void Filter::onGenericPoolReady(StreamInfo::StreamInfo* info,
         upstream_timing.upstream_connect_complete_;
   }
   upstream_ = std::move(upstream);
+  upstream_accounts_for_bytes_ = upstream_->accountsForUpstreamBytes();
   generic_conn_pool_.reset();
   read_callbacks_->upstreamHost(host);
   // No need to set information using address_provider in case routing via Router::UpstreamRequest
@@ -1146,7 +1147,9 @@ Network::FilterStatus Filter::onData(Buffer::Instance& data, bool end_stream) {
   }
 
   if (upstream_) {
-    getStreamInfo().getUpstreamBytesMeter()->addWireBytesSent(data.length());
+    if (!upstream_accounts_for_bytes_) {
+      getStreamInfo().getUpstreamBytesMeter()->addWireBytesSent(data.length());
+    }
     upstream_->encodeData(data, end_stream);
     resetIdleTimer(); // TODO(ggreenway) PERF: do we need to reset timer on both send and receive?
   } else if (receive_before_connect_) {
@@ -1364,7 +1367,9 @@ void Filter::onDownstreamEvent(Network::ConnectionEvent event) {
 void Filter::onUpstreamData(Buffer::Instance& data, bool end_stream) {
   ENVOY_CONN_LOG(trace, "upstream connection received {} bytes, end_stream={}",
                  read_callbacks_->connection(), data.length(), end_stream);
-  getStreamInfo().getUpstreamBytesMeter()->addWireBytesReceived(data.length());
+  if (!upstream_accounts_for_bytes_) {
+    getStreamInfo().getUpstreamBytesMeter()->addWireBytesReceived(data.length());
+  }
   getStreamInfo().getDownstreamBytesMeter()->addWireBytesSent(data.length());
   read_callbacks_->connection().write(data, end_stream);
   ASSERT(0 == data.length());
@@ -1482,7 +1487,7 @@ void Filter::onUpstreamConnection() {
     // Early data should only happen when receive_before_connect is enabled.
     ASSERT(receive_before_connect_);
 
-    if (early_data_buffer_.length() > 0) {
+    if (early_data_buffer_.length() > 0 && !upstream_accounts_for_bytes_) {
       getStreamInfo().getUpstreamBytesMeter()->addWireBytesSent(early_data_buffer_.length());
     }
     upstream_->encodeData(early_data_buffer_, early_data_end_stream_);
```

**File**: `source/common/tcp_proxy/tcp_proxy.h` (modified, +2/-0)
```diff
@@ -782,6 +782,8 @@ class Filter : public Network::ReadFilter,
   // The upstream handle (either TCP or HTTP). This is set in onGenericPoolReady and should persist
   // until either the upstream or downstream connection is terminated.
   std::unique_ptr<GenericUpstream> upstream_;
+  // HTTP upstreams account for bytes through their codec; raw TCP upstreams rely on this filter.
+  bool upstream_accounts_for_bytes_{false};
   // The connection pool used to set up |upstream_|.
   // This will be non-null from when an upstream connection is attempted until
   // it either succeeds or fails.
```

**File**: `source/common/tcp_proxy/upstream.h` (modified, +2/-0)
```diff
@@ -218,6 +218,7 @@ class HttpUpstream : public GenericUpstream, protected Http::StreamCallbacks {
   // GenericUpstream
   bool readDisable(bool disable) override;
   void encodeData(Buffer::Instance& data, bool end_stream) override;
+  bool accountsForUpstreamBytes() const override { return true; }
   void addBytesSentCallback(Network::Connection::BytesSentCb cb) override;
   Tcp::ConnectionPool::ConnectionData* onDownstreamEvent(Network::ConnectionEvent event,
                                                          absl::string_view details = "") override;
@@ -323,6 +324,7 @@ class CombinedUpstream : public GenericUpstream, public Envoy::Router::RouterFil
   void setRouterUpstreamRequest(UpstreamRequestPtr);
   void newStream(GenericConnectionPoolCallbacks& callbacks);
   void encodeData(Buffer::Instance& data, bool end_stream) override;
+  bool accountsForUpstreamBytes() const override { return true; }
   Tcp::ConnectionPool::ConnectionData* onDownstreamEvent(Network::ConnectionEvent event,
                                                          absl::string_view details = "") override;
   bool isValidResponse(const Http::ResponseHeaderMap&);
```

**File**: `test/common/tcp_proxy/BUILD` (modified, +1/-0)
```diff
@@ -93,6 +93,7 @@ envoy_cc_test(
     deps = [
         ":tcp_proxy_test_base",
         "//source/common/router:string_accessor_lib",
+        "//test/mocks/http:http_mocks",
         "//test/mocks/server:factory_context_mocks",
         "@envoy_api//envoy/config/accesslog/v3:pkg_cc_proto",
         "@envoy_api//envoy/extensions/access_loggers/file/v3:pkg_cc_proto",
```

**File**: `test/common/tcp_proxy/tcp_proxy_test.cc` (modified, +70/-0)
```diff
@@ -27,11 +27,13 @@
 #include "source/common/stream_info/bool_accessor_impl.h"
 #include "source/common/stream_info/uint64_accessor_impl.h"
 #include "source/common/tcp_proxy/tcp_proxy.h"
+#include "source/common/tcp_proxy/upstream.h"
 #include "source/common/upstream/upstream_impl.h"
 
 #include "test/common/tcp_proxy/tcp_proxy_test_base.h"
 #include "test/common/upstream/utility.h"
 #include "test/mocks/buffer/mocks.h"
+#include "test/mocks/http/stream_encoder.h"
 #include "test/mocks/network/mocks.h"
 #include "test/mocks/server/factory_context.h"
 #include "test/mocks/ssl/mocks.h"
@@ -1058,6 +1060,13 @@ TEST_P(TcpProxyTest, ReceiveBeforeConnectBuffersOnEarlyData) {
   Buffer::OwnedImpl response("world");
   EXPECT_CALL(filter_callbacks_.connection_, write(BufferEqual(&response), _));
   upstream_callbacks_->onUpstreamData(response, false);
+
+  EXPECT_EQ(early_data.size() + 5,
+            filter_->getStreamInfo().getUpstreamBytesMeter()->wireBytesSent());
+  EXPECT_EQ(5, filter_->getStreamInfo().getUpstreamBytesMeter()->wireBytesReceived());
+  EXPECT_EQ(5, filter_->getStreamInfo().getDownstreamBytesMeter()->wireBytesSent());
+  EXPECT_EQ(early_data.size() + 5,
+            filter_->getStreamInfo().getDownstreamBytesMeter()->wireBytesReceived());
 }
 
 TEST_P(TcpProxyTest, ReceiveBeforeConnectEarlyDataWithEndStream) {
@@ -1830,6 +1839,67 @@ TEST_P(TcpProxyTest, AccessLogBytesMeterData) {
   EXPECT_EQ(access_log_data_, "4 3 3 4");
 }
 
+TEST_P(TcpProxyTest, AccessLogBytesMeterDataWithHttpUpstream) {
+  setup(1, false, true,
+        accessLogConfig("%UPSTREAM_WIRE_BYTES_SENT% %UPSTREAM_WIRE_BYTES_RECEIVED% "
+                        "%DOWNSTREAM_WIRE_BYTES_SENT% %DOWNSTREAM_WIRE_BYTES_RECEIVED%"));
+  auto tunnel_config = defaultConfig();
+  tunnel_config.mutable_tunneling_config()->set_hostname("host.com:80");
+  TunnelingConfigHelperImpl tunnel_helper(factory_context_.scope(), tunnel_config,
+                                          factory_context_);
+  Filter::UpstreamCallbacks callbacks(filter_.get());
+  testing::StrictMock<Http::MockRequestEncoder> encoder;
+  EXPECT_CALL(encoder, getStream()).WillRepeatedly(ReturnRef(encoder.stream_));
+  EXPECT_CALL(encoder, encodeHeaders(_, false));
+  EXPECT_CALL(encoder, encodeData(_, false))
+      .Times(2)
+      .WillRepeatedly(Invoke([](Buffer::Instance& data, bool) { data.drain(data.length()); }));
+  auto upstream = std::make_unique<HttpUpstream>(callbacks, tunnel_helper, filter_->getStreamInfo(),
+                                                 Http::CodecType::HTTP2);
+  auto* http_upstream = upstream.get();
+  upstream->setRequestEncoder(encoder, false);
+
+  // The HTTP codec owns the shared upstream meter, including framing bytes.
+  const auto& codec_meter = encoder.stream_.bytesMeter();
+  filter_->getStreamInfo().setUpstreamBytesMeter(codec_meter);
+  codec_meter->addWireBytesSent(100);
+  codec_meter->addWireBytesReceived(200);
+
+  Buffer::OwnedImpl early_data("early");
+  filter_->onData(early_data, false);
+  Upstream::HostDescriptionConstSharedPtr host = upstream_hosts_.at(0);
+  filter_->onGenericPoolReady(nullptr, std::move(upstream), host,
+                              upstream_connections_.at(0)->connectionInfoProvider(), nullptr);
+  Buffer::OwnedImpl request("hello");
+  filter_->onData(request, false);
+  Buffer::OwnedImpl response("world");
+  http_upstream->responseDecoder().decodeData(response, false);
+
+  filter_callbacks_.connection_.raiseEvent(Network::ConnectionEvent::RemoteClose);
+  filter_.reset();
+  EXPECT_EQ(access_log_data_, "100 200 5 10");
+}
+
+TEST_P(TcpProxyTest, AccessLogBytesMeterDataWithTunnelingDisabled) {
+  auto config = accessLogConfig("%UPSTREAM_WIRE_BYTES_SENT% %UPSTREAM_WIRE_BYTES_RECEIVED% "
+                                "%DOWNSTREAM_WIRE_BYTES_SENT% %DOWNSTREAM_WIRE_BYTES_RECEIVED%");
+  config.mutable_tunneling_config()->set_hostname("host.com:80");
+  filter_callbacks_.connection_.streamInfo().filterState()->setData(
+      DisableTunnelingFilterStateKey, std::make_shared<StreamInfo::BoolAccessorImpl>(true),
+      StreamInfo::FilterState::LifeSpan::Connection);
+  setup(1, config);
+  raiseEventUpstreamConnected(0);
+
+  Buffer::OwnedImpl request("hello");
+  filter_->onData(request, false);
+  Buffer::OwnedImpl response("response");
+  upstream_callbacks_->onUpstreamData(response, false);
+
+  filter_callbacks_.connection_.raiseEvent(Network::ConnectionEvent::RemoteClose);
+  filter_.reset();
+  EXPECT_EQ(access_log_data_, "5 8 8 5");
+}
+
 // Test that access log fields %UPSTREAM_HOST% and %UPSTREAM_CLUSTER% are correctly logged with the
 // observability name.
 TEST_P(TcpProxyTest, AccessLogUpstreamHost) {
```

---

### Incident Patch 2: `a4c3a751` (2026-12-17)
**Commit Message**: fix otlp grpc buffer config, request timeout, and export logging (#50138)

Fixes three configuration and observability bugs in
`OpenTelemetry::GrpcAccessLoggerImpl` (aligning it with
`OpenTelemetry::HttpAccessLoggerImpl` and the documented
`OpenTelemetryAccessLogConfig` proto fields):

1. **Honor top-level `buffer_flush_interval` and `buffer_size_bytes`:**
- *Before:* `GrpcAccessLoggerImpl` passed `config.common_config()`
directly to `Common::GrpcAccessLogger`, silently ignoring top-level
`OpenTelemetryAccessLogConfig.buffer_flush_interval` and
`buffer_size_bytes` (always falling back to the 1s / 16 KiB defaults
when `common_config` was unset).
- *After:* `GrpcAccessLoggerImpl` reads top-level
`buffer_flush_interval` and `buffer_size_bytes`, falling back to the
deprecated `common_config` equivalents only when top-level fields are
unset (HTTP configs continue to ignore `common_config` buffer settings).
`AccessLogFactory::createAccessLogInstance` also rejects `0s` and
sub-millisecond `buffer_flush_interval` values (`< 1ms`) at config load
time so a `0ms` periodic flush timer cannot busy-loop worker threads
(negative/out-of-range durations are already rejected by
`MessageUtil::downcas

**File**: `changelogs/current/bug_fixes/access_log__otel-grpc-buffer-timeout-logging.rst` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+Fixed the OpenTelemetry gRPC access logger to honor top-level :ref:`buffer_flush_interval
+<envoy_v3_api_field_extensions.access_loggers.open_telemetry.v3.OpenTelemetryAccessLogConfig.buffer_flush_interval>`,
+:ref:`buffer_size_bytes
+<envoy_v3_api_field_extensions.access_loggers.open_telemetry.v3.OpenTelemetryAccessLogConfig.buffer_size_bytes>`,
+and :ref:`grpc_service.timeout
+<envoy_v3_api_field_config.core.v3.GrpcService.timeout>` (falling back to the deprecated
+``common_config`` equivalents when top-level fields are unset), reject zero or sub-millisecond
+flush intervals at config load time, and emit per-logger throttled warning logs on export failures
+and ``partial_success`` responses.
```

**File**: `source/extensions/access_loggers/common/grpc_access_logger.h` (modified, +13/-3)
```diff
@@ -1,5 +1,7 @@
 #pragma once
 
+#include <chrono>
+#include <cstdint>
 #include <memory>
 #include <optional>
 
@@ -109,13 +111,21 @@ class GrpcAccessLogger : public Detail::GrpcAccessLogger<HttpLogProto, TcpLogPro
       Event::Dispatcher& dispatcher, Stats::Scope& scope,
       std::optional<std::string> access_log_prefix,
       std::unique_ptr<GrpcAccessLogClient<LogRequest, LogResponse>> client)
-      : client_(std::move(client)), buffer_flush_interval_msec_(PROTOBUF_GET_MS_OR_DEFAULT(
-                                        config, buffer_flush_interval, 1000)),
+      : GrpcAccessLogger(std::chrono::milliseconds(
+                             PROTOBUF_GET_MS_OR_DEFAULT(config, buffer_flush_interval, 1000)),
+                         PROTOBUF_GET_WRAPPED_OR_DEFAULT(config, buffer_size_bytes, 16384),
+                         dispatcher, scope, std::move(access_log_prefix), std::move(client)) {}
+
+  GrpcAccessLogger(std::chrono::milliseconds buffer_flush_interval, uint64_t max_buffer_size_bytes,
+                   Event::Dispatcher& dispatcher, Stats::Scope& scope,
+                   std::optional<std::string> access_log_prefix,
+                   std::unique_ptr<GrpcAccessLogClient<LogRequest, LogResponse>> client)
+      : client_(std::move(client)), buffer_flush_interval_msec_(buffer_flush_interval),
         flush_timer_(dispatcher.createTimer([this]() {
           flush();
           flush_timer_->enableTimer(buffer_flush_interval_msec_);
         })),
-        max_buffer_size_bytes_(PROTOBUF_GET_WRAPPED_OR_DEFAULT(config, buffer_size_bytes, 16384)) {
+        max_buffer_size_bytes_(max_buffer_size_bytes) {
     flush_timer_->enableTimer(buffer_flush_interval_msec_);
     if (access_log_prefix.has_value()) {
       stats_ = std::make_unique<GrpcAccessLoggerStats>(GrpcAccessLoggerStats{
```

**File**: `source/extensions/access_loggers/common/grpc_access_logger_clients.h` (modified, +12/-5)
```diff
@@ -1,5 +1,6 @@
 #pragma once
 
+#include <chrono>
 #include <memory>
 #include <optional>
 
@@ -33,18 +34,23 @@ template <typename LogRequest, typename LogResponse> class GrpcAccessLogClient {
 protected:
   GrpcAccessLogClient(const Grpc::RawAsyncClientSharedPtr& client,
                       const Protobuf::MethodDescriptor& service_method,
-                      OptRef<const envoy::config::core::v3::RetryPolicy> retry_policy)
+                      OptRef<const envoy::config::core::v3::RetryPolicy> retry_policy,
+                      std::optional<std::chrono::milliseconds> timeout = std::nullopt)
       : client_(client), service_method_(service_method),
-        opts_(createRequestOptionsForRetry(retry_policy)) {}
+        opts_(createRequestOptions(retry_policy, timeout)) {}
 
   Grpc::AsyncClient<LogRequest, LogResponse> client_;
   const Protobuf::MethodDescriptor& service_method_;
   const Http::AsyncClient::RequestOptions opts_;
 
 private:
   Http::AsyncClient::RequestOptions
-  createRequestOptionsForRetry(OptRef<const envoy::config::core::v3::RetryPolicy> retry_policy) {
+  createRequestOptions(OptRef<const envoy::config::core::v3::RetryPolicy> retry_policy,
+                       std::optional<std::chrono::milliseconds> timeout) {
     auto opt = Http::AsyncClient::RequestOptions();
+    if (timeout.has_value()) {
+      opt.setTimeout(timeout);
+    }
 
     if (!retry_policy) {
       return opt;
@@ -66,8 +72,9 @@ class UnaryGrpcAccessLogClient : public GrpcAccessLogClient<LogRequest, LogRespo
   UnaryGrpcAccessLogClient(const Grpc::RawAsyncClientSharedPtr& client,
                            const Protobuf::MethodDescriptor& service_method,
                            OptRef<const envoy::config::core::v3::RetryPolicy> retry_policy,
-                           AsyncRequestCallbacksFactory callback_factory)
-      : GrpcAccessLogClient<LogRequest, LogResponse>(client, service_method, retry_policy),
+                           AsyncRequestCallbacksFactory callback_factory,
+                           std::optional<std::chrono::milliseconds> timeout = std::nullopt)
+      : GrpcAccessLogClient<LogRequest, LogResponse>(client, service_method, retry_policy, timeout),
         callbacks_factory_(callback_factory) {}
 
   bool isConnected() override { return false; }
```

**File**: `source/extensions/access_loggers/open_telemetry/BUILD` (modified, +4/-0)
```diff
@@ -46,11 +46,14 @@ envoy_cc_library(
     hdrs = ["grpc_access_log_impl.h"],
     deps = [
         ":otlp_log_utils_lib",
+        "//envoy/common:time_interface",
         "//envoy/event:dispatcher_interface",
         "//envoy/grpc:async_client_manager_interface",
         "//envoy/local_info:local_info_interface",
         "//envoy/thread_local:thread_local_interface",
+        "//source/common/common:minimal_logger_lib",
         "//source/common/config:utility_lib",
+        "//source/common/grpc:status_lib",
         "//source/common/grpc:typed_async_client_lib",
         "//source/common/protobuf",
         "//source/extensions/access_loggers/common:grpc_access_logger",
@@ -145,6 +148,7 @@ envoy_cc_extension(
         "//source/extensions/access_loggers/open_telemetry:access_log_proto_descriptors_lib",
         "//source/extensions/access_loggers/open_telemetry:grpc_access_log_lib",
         "//source/extensions/access_loggers/open_telemetry:http_access_log_lib",
+        "//source/extensions/access_loggers/open_telemetry:otlp_log_utils_lib",
         "//source/extensions/tracers/opentelemetry/resource_detectors:resource_detector_lib",
         "@envoy_api//envoy/extensions/access_loggers/open_telemetry/v3:pkg_cc_proto",
     ],
```

**File**: `source/extensions/access_loggers/open_telemetry/config.cc` (modified, +7/-0)
```diff
@@ -13,6 +13,7 @@
 #include "source/extensions/access_loggers/open_telemetry/access_log_impl.h"
 #include "source/extensions/access_loggers/open_telemetry/access_log_proto_descriptors.h"
 #include "source/extensions/access_loggers/open_telemetry/http_access_log_impl.h"
+#include "source/extensions/access_loggers/open_telemetry/otlp_log_utils.h"
 
 namespace Envoy {
 namespace Extensions {
@@ -71,6 +72,12 @@ ::Envoy::AccessLog::InstanceSharedPtr AccessLogFactory::createAccessLogInstance(
         "Specify exactly one of: grpc_service, http_service, or common_config.grpc_service.");
   }
 
+  // MessageUtil::downcastAndValidate rejects negative/out-of-range durations, but accepts 0s and
+  // sub-millisecond durations that truncate to 0ms and would spin the periodic flush timer.
+  if (getBufferFlushInterval(proto_config).count() == 0) {
+    throw EnvoyException("OpenTelemetry access logger buffer_flush_interval must be at least 1ms.");
+  }
+
   auto commands =
       THROW_OR_RETURN_VALUE(Formatter::SubstitutionFormatStringUtils::parseFormatters(
                                 proto_config.formatters(), context, std::move(command_parsers)),
```

**File**: `source/extensions/access_loggers/open_telemetry/grpc_access_log_impl.cc` (modified, +52/-5)
```diff
@@ -6,8 +6,8 @@
 #include "envoy/local_info/local_info.h"
 
 #include "source/common/config/utility.h"
+#include "source/common/grpc/status.h"
 #include "source/common/grpc/typed_async_client.h"
-#include "source/common/protobuf/utility.h"
 #include "source/extensions/access_loggers/common/grpc_access_logger_clients.h"
 #include "source/extensions/access_loggers/open_telemetry/otlp_log_utils.h"
 
@@ -24,6 +24,8 @@ namespace OpenTelemetry {
 namespace {
 using opentelemetry::proto::collector::logs::v1::ExportLogsServiceRequest;
 using opentelemetry::proto::collector::logs::v1::ExportLogsServiceResponse;
+
+constexpr std::chrono::seconds ExportWarningLogInterval{10};
 } // namespace
 
 GrpcAccessLoggerImpl::GrpcAccessLoggerImpl(
@@ -43,23 +45,68 @@ GrpcAccessLoggerImpl::GrpcAccessLoggerImpl(
     Server::Configuration::ServerFactoryContext& context,
     const ::Envoy::Extensions::Tracers::OpenTelemetry::ResourceProvider& resource_provider)
     : GrpcAccessLogger(
-          config.common_config(), dispatcher, scope, std::nullopt,
+          getBufferFlushInterval(config), getBufferSizeBytes(config), dispatcher, scope,
+          std::nullopt,
           std::make_unique<Common::UnaryGrpcAccessLogClient<ExportLogsServiceRequest,
                                                             ExportLogsServiceResponse>>(
               client,
               *Protobuf::DescriptorPool::generated_pool()->FindMethodByName(
                   "opentelemetry.proto.collector.logs.v1.LogsService.Export"),
-              GrpcCommon::optionalRetryPolicy(config.common_config()), genOTelCallbacksFactory())),
+              GrpcCommon::optionalRetryPolicy(config.common_config()), genOTelCallbacksFactory(),
+              getGrpcRequestTimeout(config))),
       stats_({ALL_GRPC_ACCESS_LOGGER_STATS(POOL_COUNTER_PREFIX(
-          scope, absl::StrCat(OtlpAccessLogStatsPrefix, config.stat_prefix())))}) {
+          scope, absl::StrCat(OtlpAccessLogStatsPrefix, config.stat_prefix())))}),
+      failure_log_throttle_(dispatcher.timeSource(), ExportWarningLogInterval),
+      partial_success_log_throttle_(dispatcher.timeSource(), ExportWarningLogInterval) {
   root_ = initOtlpMessageRoot(message_, config, context, resource_provider);
 }
 
+void GrpcAccessLoggerImpl::OTelLogRequestCallbacks::onSuccess(
+    Grpc::ResponsePtr<ExportLogsServiceResponse>&& resp, Tracing::Span&) {
+  const int64_t rejected_log_records =
+      (resp && resp->has_partial_success()) ? resp->partial_success().rejected_log_records() : 0;
+  if (resp && resp->has_partial_success()) {
+    const std::string& error_message = resp->partial_success().error_message();
+    if ((rejected_log_records != 0 || !error_message.empty()) &&
+        partial_success_log_throttle_.shouldLog()) {
+      ENVOY_LOG(warn,
+                "OTLP gRPC access log export partial success: {} of {} log records rejected: {}",
+                rejected_log_records, sending_log_entries_,
+                error_message.empty() ? "empty message" : error_message);
+    }
+  }
+  if (rejected_log_records <= 0) {
+    stats_.logs_written_.add(sending_log_entries_);
+  } else if (static_cast<uint64_t>(rejected_log_records) > sending_log_entries_) {
+    // For the unexpected case where partial rejected log entries are more than
+    // sending log entries, we just regard all of them are dropped.
+    stats_.logs_dropped_.add(sending_log_entries_);
+  } else {
+    const uint64_t rejected = static_cast<uint64_t>(rejected_log_records);
+    stats_.logs_dropped_.add(rejected);
+    stats_.logs_written_.add(sending_log_entries_ - rejected);
+  }
+
+  deletion_(this);
+}
+
+void GrpcAccessLoggerImpl::OTelLogRequestCallbacks::onFailure(Grpc::Status::GrpcStatus status,
+                                                              const std::string& message,
+                                                              Tracing::Span&) {
+  if (failure_log_throttle_.shouldLog()) {
+    ENVOY_LOG(warn, "OTLP gRPC access log export failed (status={}, dropped={}): {}",
+              Grpc::Utility::grpcStatusToString(status), sending_log_entries_, message);
+  }
+  stats_.logs_dropped_.add(sending_log_entries_);
+  deletion_(this);
+}
+
 std::function<GrpcAccessLoggerImpl::OTelLogRequestCallbacks&()>
 GrpcAccessLoggerImpl::genOTelCallbacksFactory() {
   return [this]() -> OTelLogRequestCallbacks& {
     auto callback = std::make_unique<OTelLogRequestCallbacks>(
-        this->stats_, this->batched_log_entries_, [this](OTelLogRequestCallbacks* p) {
+        this->stats_, this->failure_log_throttle_, this->partial_success_log_throttle_,
+        this->batched_log_entries_, [this](OTelLogRequestCallbacks* p) {
           if (this->callbacks_.contains(p)) {
             this->callbacks_.erase(p);
           }
```

**File**: `source/extensions/access_loggers/open_telemetry/grpc_access_log_impl.h` (modified, +41/-22)
```diff
@@ -1,7 +1,10 @@
 #pragma once
 
+#include <chrono>
 #include <memory>
+#include <optional>
 
+#include "envoy/common/time.h"
 #include "envoy/event/dispatcher.h"
 #include "envoy/extensions/access_loggers/grpc/v3/als.pb.h"
 #include "envoy/extensions/access_loggers/open_telemetry/v3/logs_service.pb.h"
@@ -10,6 +13,7 @@
 #include "envoy/server/factory_context.h"
 #include "envoy/thread_local/thread_local.h"
 
+#include "source/common/common/logger.h"
 #include "source/common/protobuf/protobuf.h"
 #include "source/extensions/access_loggers/common/grpc_access_logger.h"
 #include "source/extensions/tracers/opentelemetry/resource_detectors/resource_provider.h"
@@ -56,40 +60,53 @@ class GrpcAccessLoggerImpl
       const ::Envoy::Extensions::Tracers::OpenTelemetry::ResourceProvider& resource_provider);
 
 private:
+  // Per-logger periodic throttle backed by the worker dispatcher's TimeSource.
+  class WarningLogThrottle {
+  public:
+    WarningLogThrottle(TimeSource& time_source, std::chrono::milliseconds interval)
+        : time_source_(time_source), interval_(interval) {}
+
+    bool shouldLog() {
+      const MonotonicTime now = time_source_.monotonicTime();
+      if (!last_log_time_.has_value() || (now - *last_log_time_) >= interval_) {
+        last_log_time_ = now;
+        return true;
+      }
+      return false;
+    }
+
+  private:
+    TimeSource& time_source_;
+    const std::chrono::milliseconds interval_;
+    std::optional<MonotonicTime> last_log_time_;
+  };
+
   class OTelLogRequestCallbacks
       : public Grpc::AsyncRequestCallbacks<
-            opentelemetry::proto::collector::logs::v1::ExportLogsServiceResponse> {
+            opentelemetry::proto::collector::logs::v1::ExportLogsServiceResponse>,
+        public Logger::Loggable<Logger::Id::misc> {
   public:
-    OTelLogRequestCallbacks(Common::GrpcAccessLoggerStats& stats, uint32_t sending_log_entries,
+    OTelLogRequestCallbacks(Common::GrpcAccessLoggerStats& stats,
+                            WarningLogThrottle& failure_log_throttle,
+                            WarningLogThrottle& partial_success_log_throttle,
+                            uint32_t sending_log_entries,
                             std::function<void(OTelLogRequestCallbacks*)> deletion)
-        : stats_(stats), sending_log_entries_(sending_log_entries), deletion_(deletion) {}
+        : stats_(stats), failure_log_throttle_(failure_log_throttle),
+          partial_success_log_throttle_(partial_success_log_throttle),
+          sending_log_entries_(sending_log_entries), deletion_(deletion) {}
 
     void onCreateInitialMetadata(Http::RequestHeaderMap&) override {}
 
     void onSuccess(Grpc::ResponsePtr<
                        opentelemetry::proto::collector::logs::v1::ExportLogsServiceResponse>&& resp,
-                   Tracing::Span&) override {
-      const uint32_t partial_rejected_log_entries =
-          (resp && resp->has_partial_success()) ? resp->partial_success().rejected_log_records()
-                                                : 0;
-      // For the unexpected case where partial rejected log entries are more than
-      // sending log entries, we just regard all of them are dropped.
-      if (sending_log_entries_ < partial_rejected_log_entries) {
-        stats_.logs_dropped_.add(sending_log_entries_);
-      } else {
-        stats_.logs_dropped_.add(partial_rejected_log_entries);
-        stats_.logs_written_.add(sending_log_entries_ - partial_rejected_log_entries);
-      }
+                   Tracing::Span&) override;
 
-      deletion_(this);
-    }
-
-    void onFailure(Grpc::Status::GrpcStatus, const std::string&, Tracing::Span&) override {
-      stats_.logs_dropped_.add(sending_log_entries_);
-      deletion_(this);
-    }
+    void onFailure(Grpc::Status::GrpcStatus status, const std::string& message,
+                   Tracing::Span&) override;
 
     Common::GrpcAccessLoggerStats& stats_;
+    WarningLogThrottle& failure_log_throttle_;
+    WarningLogThrottle& partial_success_log_throttle_;
     const uint32_t sending_log_entries_;
     std::function<void(OTelLogRequestCallbacks*)> deletion_;
   };
@@ -107,6 +124,8 @@ class GrpcAccessLoggerImpl
 
   opentelemetry::proto::logs::v1::ScopeLogs* root_;
   Common::GrpcAccessLoggerStats stats_;
+  WarningLogThrottle failure_log_throttle_;
+  WarningLogThrottle partial_success_log_throttle_;
 
   // Hold the ownership of `OTelLogRequestCallbacks` and `OTelLogRequestCallbacks.deletion_` called
   // in the callback time will be responsible to remove itself from map for deletion. If
```

**File**: `source/extensions/access_loggers/open_telemetry/otlp_log_utils.cc` (modified, +31/-0)
```diff
@@ -1,6 +1,9 @@
 #include "source/extensions/access_loggers/open_telemetry/otlp_log_utils.h"
 
+#include <algorithm>
 #include <chrono>
+#include <cstdint>
+#include <optional>
 #include <string>
 
 #include "envoy/data/accesslog/v3/accesslog.pb.h"
@@ -84,22 +87,50 @@ const envoy::config::core::v3::GrpcService& getGrpcService(
   return config.common_config().grpc_service();
 }
 
+std::optional<std::chrono::milliseconds> getGrpcRequestTimeout(
+    const envoy::extensions::access_loggers::open_telemetry::v3::OpenTelemetryAccessLogConfig&
+        config) {
+  const auto& grpc_service = getGrpcService(config);
+  if (!grpc_service.has_timeout()) {
+    return std::nullopt;
+  }
+  const auto& timeout = grpc_service.timeout();
+  // An explicit timeout of 0 means no timeout.
+  if (timeout.seconds() == 0 && timeout.nanos() == 0) {
+    return std::nullopt;
+  }
+  const uint64_t timeout_ms = DurationUtil::durationToMilliseconds(timeout);
+  // Positive sub-millisecond timeouts round up to 1ms rather than disabling the timeout.
+  return std::chrono::milliseconds(std::max<uint64_t>(1, timeout_ms));
+}
+
 std::chrono::milliseconds getBufferFlushInterval(
     const envoy::extensions::access_loggers::open_telemetry::v3::OpenTelemetryAccessLogConfig&
         config) {
+  // Prefer top-level buffer_flush_interval, fall back to common_config.buffer_flush_interval
+  // (deprecated) for gRPC configs.
   if (config.has_buffer_flush_interval()) {
     return std::chrono::milliseconds(
         DurationUtil::durationToMilliseconds(config.buffer_flush_interval()));
   }
+  if (!config.has_http_service() && config.common_config().has_buffer_flush_interval()) {
+    return std::chrono::milliseconds(
+        DurationUtil::durationToMilliseconds(config.common_config().buffer_flush_interval()));
+  }
   return DefaultBufferFlushInterval;
 }
 
 uint64_t getBufferSizeBytes(
     const envoy::extensions::access_loggers::open_telemetry::v3::OpenTelemetryAccessLogConfig&
         config) {
+  // Prefer top-level buffer_size_bytes, fall back to common_config.buffer_size_bytes
+  // (deprecated) for gRPC configs.
   if (config.has_buffer_size_bytes()) {
     return config.buffer_size_bytes().value();
   }
+  if (!config.has_http_service() && config.common_config().has_buffer_size_bytes()) {
+    return config.common_config().buffer_size_bytes().value();
+  }
   return DefaultMaxBufferSizeBytes;
 }
 
```

---

### Incident Patch 3: `4b69656b` (2026-12-18)
**Commit Message**: test: Leave room above a fill in the labeled metric cache memory test (#50286)

LabeledMetricCacheMemory measured the heap of filling a cache against
400 KiB, and failed about 1
in 10 runs under GCC. A fill takes 409600 bytes, which is the whole
limit. The total is of the
whole process, so it also counts what is allocated elsewhere at the
time: 7888 bytes at a time, and
up to two of them in the runs seen. Any one of them took the fill over
the limit.

Set the limit to 432 KiB: 32 KiB above a fill, which is four of those
allocations, where there was
no room for one.

The test is from #50130.

Reproduced and validated with `Envoy/deflake`, `--config=gcc-ci`, the
case `ABIImpl.LabeledMetricCacheMemory` of
`//test/extensions/dynamic_modules/http:abi_impl_test`:

- Before, on `58f4282cf9` (where it failed in CI), 1000x: 103 failures,
94 at 417488 and 9 at 425376 bytes:
https://github.com/envoyproxy/envoy/actions/runs/50275875334
- After, with this change, 1000x: no failures:
https://github.com/envoyproxy/envoy/actions/runs/50280894690

Signed-off-by: Ryan Northey <[REDACTED_EMAIL]>

**File**: `test/extensions/dynamic_modules/http/abi_impl_test.cc` (modified, +4/-1)
```diff
@@ -5099,7 +5099,10 @@ TEST(ABIImpl, LabeledMetricCacheMemory) {
   }
   const size_t full_bytes = full_memory.consumedBytes();
   EXPECT_EQ(cache->sizeForTest(), ThreadLocalMetricVecCache::MaxEntries);
-  EXPECT_MEMORY_LE(full_bytes, 400 * 1024);
+  // A fill takes 409600 bytes. The total is of the whole process, so it also holds what is
+  // allocated elsewhere while the cache is filled, which was 7888 bytes at a time, up to two of
+  // them in a run. The limit is above all of that.
+  EXPECT_MEMORY_LE(full_bytes, 432 * 1024);
 }
 
 // A cached entry serves the record. A counter of another store, planted under a tuple's key, takes
```

#### Recent Merged Pull Requests:
- **PR #50299** (closed): deps: Bump `bazel-registry` -> 98f58b1 (@dependency-envoy[bot])
- **PR #50298** (2026-12-18): deps: Bump `bazel-registry` -> 42aa598 (+2 deps) (@dependency-envoy[bot])
- **PR #50297** (2026-12-18): deps: Bump `opentelemetry-cpp` -> 1.30.0 (@dependency-envoy[bot])
- **PR #50296** (closed): [WIP] deps: Bump `gperftools` -> 2.19.3 (@dependency-envoy[bot])
- **PR #50294** (2026-12-18): deps: Bump `boringssl` -> 0.20261208.0 (+2 deps) (@dependency-envoy[bot])
- **PR #50293** (2026-12-18): deps: Bump `proxy-wasm-cpp-host` -> 0.0.0-260704-f2db56a.envoy.2 (@dependency-envoy[bot])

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

## X. tcp_proxy: fix double counting of tunnel bytes

**RULE**:
When implementing operations in `changelogs/current/bug_fixes/tcp_proxy__tunnel-byte-accounting.rst`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in envoyproxy/envoy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e2598550`: tcp_proxy: fix double counting of tunnel bytes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelogs/current/bug_fixes/tcp_proxy__tunnel-byte-accounting.rst`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
Fixed double counting of upstream wire bytes for TCP-over-HTTP tunnels. The HTTP codec now owns
upstream byte accounting, including buffered early data, while raw TCP accounting is unchanged.
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e2598550` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
