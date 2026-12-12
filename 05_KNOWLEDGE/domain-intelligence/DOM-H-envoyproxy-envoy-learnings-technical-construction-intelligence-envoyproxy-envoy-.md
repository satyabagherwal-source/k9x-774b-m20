# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: envoyproxy-envoy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "envoyproxy-envoy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T09:13:56.418Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-envoyproxy-envoy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [envoyproxy-envoy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T09:13:56.418Z`  
> **Learning ID**: `LEARN-EVO-envoyproxy-envoy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from envoyproxy-envoy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/envoyproxy-envoy-learnings.md`  
> **Source**: github ([https://github.com/envoyproxy/envoy](https://github.com/envoyproxy/envoy))  
> **Source Version**: `07137ac6`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T09:13:45.550Z  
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
> **Harvest Timestamp**: 2026-12-12T09:13:45.545Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `envoyproxy/envoy`
- **Description**: Cloud-native high-performance edge/middle/service proxy
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: Cargo.toml, go.mod, README.md
- **Stars / Engagement**: 29371 stars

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
- **Issue #49979** (2026-12-11): **Assertion failure in CustomInlineHeaderRegistry::registerInlineHeader during server_fuzz_test fuzzing**
  *Symptoms*: [crash_inline_headers.zip](https://github.com/user-attachments/files/36063551/crash_inline_headers.zip)  Originally reported by @evdakim1234  ----------  ### Summary  During fuzz testing of Envoy v1.34.4 with ClusterFuzzLite and UndefinedBehaviorSanitizer (UBSan), an assertion failure was observed in the server_fuzz_test target.  The failure occurs in CustomInlineHeaderRegistry::registerInlineHeader() when the code attempts to register an inline HTTP header after the corresponding registry has already been finalized.  The observed behavior causes the fuzz target to abort. It is currently unclear whether this issue is limited to the fuzzing environment or can also occur during normal Envoy operation.  ### Details  Description  During fuzz testing of Envoy v1.34.4 using ClusterFuzzLite with UBSan, the server_fuzz_test target encountered an assertion failure in the custom inline HTTP header registration mechanism.  The failure occurs in CustomInlineHeaderRegistry::registerInlineHeader():  Source: envoy/http/header_map.h  Assertion:  ASSERT(!mutableFinalized<type>());  This assertion ensures that no additional inline headers are registered after the registry has been finalized.  Observed behavior  The fuzz target aborts when an attempt is made to register an inline header while the corresponding registry is already in the finalized state.  Possible cause  One possible explanation is related to repeated initialization of Envoy server instances within the same fuzzing process.  The

- **Issue #49753** (2026-12-09): **access_loggers/stats: `envoy --mode validate` exits with SIGSEGV after "configuration OK" when `stats_scope.sharing_name` is set**
  *Symptoms*: **Title:** access_loggers/stats: `envoy --mode validate` exits with SIGSEGV after "configuration OK" when `stats_scope.sharing_name` is set  **Description:**  `envoy --mode validate` crashes with SIGSEGV after it prints `configuration '...' OK` when the config has a stats access logger (`envoy.access_loggers.stats`) with `stats_scope.sharing_name` set. The same config without `sharing_name` validates and exits 0.  Root cause: when `sharing_name` is set, `ScopeProviderSingleton::getScope()` (`source/extensions/access_loggers/stats/scope_provider_singleton.cc`) installs a cleanup callback on the shared scope. The callback captures the main thread dispatcher by reference and posts the cache erase to it. The shared scope can outlive that dispatcher:  - `Stats::IsolatedStoreImpl`, which validation mode uses, holds strong references to every scope it creates until the store is destroyed. - In `Server::validateConfig()` the store is a local declared before the `ValidationInstance` that owns the dispatcher. The store is therefore destroyed last, and the scope's cleanup callback then calls `post()` on a destroyed dispatcher.  In the normal server (`ThreadLocalStoreImpl`), scopes are only weakly referenced. The shared scope goes away together with the listeners, while the dispatcher is still alive, so the bug does not show up there. Any other setup where a shared scope outlives the main thread dispatcher is exposed in the same way.  The bug was introduced with `sharing_name` in #43625 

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

### Incident Patch 1: `3233bacb` (2026-12-11)
**Commit Message**: watchdog: fix a crash in profile_action from a dangling factory context (#49512)

Commit Message: watchdog: fix a crash in profile_action from a dangling
factory context

Additional Description:
`GuardDogImpl` builds its actions from a `GuardDogActionFactoryContext`
that is a local in its constructor. `ProfileAction` kept a reference to
it and read `context_.api_` in `run()`, so the first watchdog event that
ran the action crashed the guard dog thread. With the action on
`MEGAMISS`, any main-thread stall over 1s crashes Envoy. This keeps
`Api::Api&` instead, and documents on `createGuardDogActionFromProto`
that the context is only valid during the call. Affects every release
since 1.16.

Originally opened through security disclosure process but was determined
to be a bug, not a CVE.

AI Disclaimer: code change created with AI assistance, fully reviewed by
me prior to opening.

Risk Level: Low
Testing: New unit test `DoesNotUseFactoryContextAfterConstruction` fails
without the fix and passes with it. Reproduced on released images from
1.16.0 to main.
Docs Changes: N/A
Release Notes: Added.
Platform Specific Features: N/A

---------

Signed-off-by: Derek Argueta <[REDACTED_EMAIL]>

**File**: `changelogs/current/bug_fixes/watchdog__profile-action-dangling-context.rst` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+Fixed a crash in ``envoy.watchdog.profile_action``: the first time its watchdog event fired, the
+action read a factory context that had been destroyed when the guard dog finished construction.
```

**File**: `envoy/server/guarddog_config.h` (modified, +2/-1)
```diff
@@ -54,7 +54,8 @@ class GuardDogActionFactory : public Config::TypedFactory {
    * Creates a particular GuardDog Action factory implementation.
    *
    * @param config supplies the configuration for the action.
-   * @param context supplies the GuardDog Action's context.
+   * @param context supplies the GuardDog Action's context. It is only valid during this call:
+   *        keep the references it holds (api_, dispatcher_, stats_), not the context itself.
    * @return GuardDogActionPtr the GuardDogAction object.
    */
   virtual GuardDogActionPtr createGuardDogActionFromProto(
```

**File**: `source/extensions/watchdog/profile_action/profile_action.cc` (modified, +4/-4)
```diff
@@ -43,7 +43,7 @@ ProfileAction::ProfileAction(
               absl::StrCat(context.guarddog_name_, ".profile_action.successfully_captured"),
               context.stats_.symbolTable())
               .statName())),
-      context_(context), timer_cb_(context_.dispatcher_.createTimer([this] {
+      api_(context.api_), timer_cb_(context.dispatcher_.createTimer([this] {
         if (Profiler::Cpu::profilerEnabled()) {
           Profiler::Cpu::stopProfiler();
           running_profile_ = false;
@@ -53,7 +53,7 @@ ProfileAction::ProfileAction(
           return;
         }
 
-        if (!context_.api_.fileSystem().fileExists(profile_filename_)) {
+        if (!api_.fileSystem().fileExists(profile_filename_)) {
           ENVOY_LOG_MISC(error, "Profile file {} wasn't created!", profile_filename_);
         } else {
           profiles_successfully_captured_.inc();
@@ -82,14 +82,14 @@ void ProfileAction::run(
     return;
   }
 
-  auto& fs = context_.api_.fileSystem();
+  auto& fs = api_.fileSystem();
   if (!fs.directoryExists(path_)) {
     ENVOY_LOG_MISC(error, "Profile Action: Directory path {} doesn't exist.", path_);
     return;
   }
 
   // Generate file path for output and try to profile
-  profile_filename_ = generateProfileFilePath(path_, context_.api_.timeSource());
+  profile_filename_ = generateProfileFilePath(path_, api_.timeSource());
 
   if (!Profiler::Cpu::profilerEnabled()) {
     if (Profiler::Cpu::startProfiler(profile_filename_)) {
```

**File**: `source/extensions/watchdog/profile_action/profile_action.h` (modified, +2/-1)
```diff
@@ -3,6 +3,7 @@
 #include <chrono>
 #include <optional>
 
+#include "envoy/api/api.h"
 #include "envoy/extensions/watchdog/profile_action/v3/profile_action.pb.h"
 #include "envoy/server/guarddog_config.h"
 #include "envoy/thread/thread.h"
@@ -33,7 +34,7 @@ class ProfileAction : public Server::Configuration::GuardDogAction {
   Stats::Counter& profiles_attempted_;
   Stats::Counter& profiles_successfully_captured_;
   uint64_t profiles_started_ = 0;
-  Server::Configuration::GuardDogActionFactoryContext& context_;
+  Api::Api& api_;
   Event::TimerPtr timer_cb_;
 };
 
```

**File**: `test/extensions/watchdog/profile_action/BUILD` (modified, +1/-0)
```diff
@@ -24,6 +24,7 @@ envoy_extension_cc_test(
         "//source/extensions/watchdog/profile_action:config",
         "//source/extensions/watchdog/profile_action:profile_action_lib",
         "//test/common/stats:stat_test_utility_lib",
+        "//test/mocks/api:api_mocks",
         "//test/mocks/event:event_mocks",
         "//test/test_common:environment_lib",
         "//test/test_common:simulated_time_system_lib",
```

**File**: `test/extensions/watchdog/profile_action/profile_action_test.cc` (modified, +28/-0)
```diff
@@ -1,4 +1,5 @@
 #include <memory>
+#include <optional>
 
 #include "envoy/common/time.h"
 #include "envoy/config/bootstrap/v3/bootstrap.pb.h"
@@ -15,6 +16,7 @@
 #include "source/extensions/watchdog/profile_action/profile_action.h"
 
 #include "test/common/stats/stat_test_utility.h"
+#include "test/mocks/api/mocks.h"
 #include "test/test_common/environment.h"
 #include "test/test_common/simulated_time_system.h"
 #include "test/test_common/test_time.h"
@@ -262,6 +264,32 @@ TEST_F(ProfileActionTest, ShouldNotProfileIfDirectoryDoesNotExist) {
   EXPECT_FALSE(api_->fileSystem().directoryExists(nonexistant_path));
 }
 
+// GuardDogImpl builds its actions from a factory context that is destroyed when its constructor
+// returns, so the action must not keep a reference to the context.
+TEST_F(ProfileActionTest, DoesNotUseFactoryContextAfterConstruction) {
+  envoy::extensions::watchdog::profile_action::v3::ProfileActionConfig config;
+  const std::string nonexistent_path = test_path_ + "/nonexistent_dir/";
+  config.set_profile_path(nonexistent_path);
+
+  std::optional<Server::Configuration::GuardDogActionFactoryContext> context;
+  context.emplace(Server::Configuration::GuardDogActionFactoryContext{*api_, *dispatcher_,
+                                                                      *stats_.rootScope(), "test"});
+  action_ = std::make_unique<ProfileAction>(config, *context);
+
+  // Put a context with a different Api in the same storage, as a later stack frame would.
+  testing::StrictMock<Api::MockApi> other_api;
+  EXPECT_CALL(other_api, fileSystem()).Times(0);
+  context.reset();
+  context.emplace(Server::Configuration::GuardDogActionFactoryContext{other_api, *dispatcher_,
+                                                                      *stats_.rootScope(), "test"});
+
+  const auto now = api_->timeSource().monotonicTime();
+  action_->run(envoy::config::bootstrap::v3::Watchdog::WatchdogAction::MEGAMISS,
+               {{Thread::ThreadId(10), now}}, now);
+
+  EXPECT_EQ(TestUtility::findCounter(stats_, "test.profile_action.attempted")->value(), 1);
+}
+
 TEST_F(ProfileActionTest, ShouldNotProfileIfNoTids) {
   // Create configuration.
   envoy::extensions::watchdog::profile_action::v3::ProfileActionConfig config;
```

---

### Incident Patch 2: `2cab0bda` (2026-12-11)
**Commit Message**: mcp: Fix Content-Length mismatch when rewriting trace context before end_stream (#50077)

<!--
!!!ATTENTION!!!

If you are fixing **any** crash or **any** potential security issue,
**do not
open a pull request**.

Instead, please
[open a GitHub Security
Advisory](https://github.com/envoyproxy/envoy/security/advisories/new)
(preferred). Alternatively, you may email
[REDACTED_EMAIL].

Thank you in advance for helping to keep Envoy secure.

!!!ATTENTION!!!

For an explanation of how to fill out the fields, please see the
relevant section
in
[PULL_REQUESTS.md](https://github.com/envoyproxy/envoy/blob/main/PULL_REQUESTS.md)

!!!ATTENTION!!!

Please check the [use of generative AI
policy](https://github.com/envoyproxy/envoy/blob/main/CONTRIBUTING.md?plain=1#L41).

You may use generative AI only if you fully understand the code. You
need to disclose
this usage in the PR description to ensure transparency.
-->

Commit Message:
Additional Description: This PR was created with help from generative AI
(Gemini). I fully understand the code.
Risk Level: Low, bug fix for behavior gated by experimental option
(`REWRITE_AND_REPARENT_SPAN`)
Testing: Added unit tests
Docs Changes:
Release Notes:
Pla

**File**: `source/extensions/filters/http/mcp/mcp_filter.cc` (modified, +35/-9)
```diff
@@ -4,6 +4,7 @@
 #include <array>
 #include <cstddef>
 #include <cstdint>
+#include <limits>
 #include <memory>
 #include <optional>
 #include <string>
@@ -37,6 +38,7 @@
 #include "absl/status/status.h"
 #include "absl/status/statusor.h"
 #include "absl/strings/match.h"
+#include "absl/strings/numbers.h"
 #include "absl/strings/str_cat.h"
 #include "absl/strings/str_join.h"
 #include "absl/strings/str_split.h"
@@ -623,7 +625,7 @@ Http::FilterDataStatus McpFilter::decodeData(Buffer::Instance& data, bool end_st
           return Http::FilterDataStatus::StopIterationNoBuffer;
         } else {
           passthrough_reason_ = Filters::Common::Mcp::Status::NotJsonRpc;
-          return completeParsing(data);
+          return completeParsing(data, end_stream);
         }
       }
 
@@ -636,7 +638,7 @@ Http::FilterDataStatus McpFilter::decodeData(Buffer::Instance& data, bool end_st
         // partial-parse error is expected and intentionally ignored.
         const absl::Status finalize_status = parser_->finishParse();
         ENVOY_LOG(trace, "mcp early termination finalize status: {}", finalize_status.message());
-        return completeParsing(data);
+        return completeParsing(data, end_stream);
       }
     }
 
@@ -666,7 +668,7 @@ Http::FilterDataStatus McpFilter::decodeData(Buffer::Instance& data, bool end_st
         return Http::FilterDataStatus::StopIterationNoBuffer;
       }
       passthrough_reason_ = Filters::Common::Mcp::Status::NotJsonRpc;
-      return completeParsing(data);
+      return completeParsing(data, end_stream);
     }
     if (!final_status.ok() || truncated_by_limit) {
       if (!shouldRejectRequest()) {
@@ -677,7 +679,7 @@ Http::FilterDataStatus McpFilter::decodeData(Buffer::Instance& data, bool end_st
           ENVOY_LOG(debug, "parse error in PASS_THROUGH mode; proceeding");
           passthrough_reason_ = Filters::Common::Mcp::Status::ParseError;
         }
-        return completeParsing(data);
+        return completeParsing(data, end_stream);
       }
       Filters::Common::Mcp::Status status = Filters::Common::Mcp::Status::ParseError;
       if (truncated_by_limit) {
@@ -687,7 +689,7 @@ Http::FilterDataStatus McpFilter::decodeData(Buffer::Instance& data, bool end_st
       sendErrorReply("reached end_stream or configured body size, don't get enough data.", status);
       return Http::FilterDataStatus::StopIterationNoBuffer;
     }
-    return completeParsing(data);
+    return completeParsing(data, end_stream);
   }
 
   return Http::FilterDataStatus::StopIterationAndWatermark;
@@ -893,7 +895,7 @@ McpFilter::ProtocolVersionValidationResult McpFilter::validateProtocolVersion()
   return ProtocolVersionValidationResult::Ok;
 }
 
-Http::FilterDataStatus McpFilter::completeParsing(Buffer::Instance& data) {
+Http::FilterDataStatus McpFilter::completeParsing(Buffer::Instance& data, bool end_stream) {
   parsing_complete_ = true;
   is_mcp_request_ = parser_->isValidMcpRequest();
 
@@ -999,7 +1001,7 @@ Http::FilterDataStatus McpFilter::completeParsing(Buffer::Instance& data) {
       const auto& meta_fields = meta_value->struct_value().fields();
       if (config_->propagateTraceContext().has_value()) {
         injectTraceContextIntoHeaders(meta_fields, *headers);
-        maybeReparentActiveSpan(meta_fields, *headers, data);
+        maybeReparentActiveSpan(meta_fields, *headers, data, end_stream);
       }
 
       if (config_->propagateBaggage().has_value()) {
@@ -1111,7 +1113,7 @@ void McpFilter::setDynamicMetadataStatus(Protobuf::Struct metadata) {
 // traceparent. We must rewrite the body so any upstream spans are descendants of the active span.
 void McpFilter::maybeReparentActiveSpan(
     const Protobuf::Map<std::string, Protobuf::Value>& meta_fields, Http::RequestHeaderMap& headers,
-    Buffer::Instance& data) {
+    Buffer::Instance& data, bool end_stream) {
   bool update_parent = false;
   bool rewrite_body_and_headers = false;
 
@@ -1159,12 +1161,36 @@ void McpFilter::maybeReparentActiveSpan(
       [&decoding_buffer](Buffer::Instance& b) { decoding_buffer = &b; });
   ASSERT(decoding_buffer != nullptr);
 
+  const uint64_t original_length = decoding_buffer->length();
   if (absl::Status status = JsonPathParser::rewriteTraceContext(*decoding_buffer, new_parent_id,
                                                                 active_span.getTracestate());
       !status.ok()) {
     ENVOY_LOG_EVERY_POW_2(warn, "MCP filter failed to rewrite traceparent: {}", status.ToString());
-  } else {
+    return;
+  } else if (end_stream) {
     headers.setContentLength(decoding_buffer->length());
+  } else if (headers.ContentLength() != nullptr) {
+    const uint64_t rewritten_length{decoding_buffer->length()};
+    if (rewritten_length != original_length) {
+      uint64_t content_length = 0;
+      if (!absl::SimpleAtoi(headers.getContentLengthValue(), &content_length)) {
+        headers.removeContentLength();
+      } else if (rewritten_length > original_leng
```

**File**: `source/extensions/filters/http/mcp/mcp_filter.h` (modified, +3/-2)
```diff
@@ -225,12 +225,13 @@ class McpFilter : public Http::PassThroughFilter, public Logger::Loggable<Logger
     Mismatch,
   };
   ProtocolVersionValidationResult validateProtocolVersion() const;
-  Http::FilterDataStatus completeParsing(Buffer::Instance& data);
+  Http::FilterDataStatus completeParsing(Buffer::Instance& data, bool end_stream);
   void setDynamicMetadataStatus(Protobuf::Struct metadata);
   void populateMetadataFromHeaders();
   bool shouldUseNewSpecSemantics() const;
   void maybeReparentActiveSpan(const Protobuf::Map<std::string, Protobuf::Value>& meta_fields,
-                               Http::RequestHeaderMap& headers, Buffer::Instance& data);
+                               Http::RequestHeaderMap& headers, Buffer::Instance& data,
+                               bool end_stream);
 
   McpFilterConfigSharedPtr config_;
   Http::StreamDecoderFilterCallbacks* decoder_callbacks_{};
```

**File**: `test/extensions/filters/http/mcp/mcp_filter_test.cc` (modified, +128/-0)
```diff
@@ -4355,6 +4355,134 @@ TEST_F(McpFilterTest, TraceContextReparentActiveSpan) {
   }
 }
 
+TEST_F(McpFilterTest, TraceContextRewriteContentLengthBeforeEndStream) {
+  using ::envoy::extensions::filters::http::mcp::v3::Mcp;
+
+  // SPELLCHECKER(off)
+  static constexpr absl::string_view kChunk1WithTracestate =
+      R"({"jsonrpc":"2.0","method":"tools/call","id":1,"params":{"name":"test","_meta":{"traceparent":"00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01","tracestate":"rojo=00f067aa0ba902b7"},"payload":")";
+  static constexpr absl::string_view kChunk1WithoutTracestate =
+      R"({"jsonrpc":"2.0","method":"tools/call","id":1,"params":{"name":"test","_meta":{"traceparent":"00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01"},"payload":")";
+  static constexpr absl::string_view kChunk2 = R"(remaining-body-bytes"}})";
+  // SPELLCHECKER(on)
+
+  struct TestCase {
+    absl::string_view label;
+    absl::string_view chunk1;
+    absl::string_view active_span_tracestate;
+    std::optional<std::string> incoming_content_length;
+    std::optional<std::string> expected_content_length;
+  };
+
+  // SPELLCHECKER(off)
+  // kChunk1WithTracestate has tracestate "rojo=00f067aa0ba902b7" (21 bytes).
+  // kChunk1WithoutTracestate inserts `,"tracestate":"<ts>"` (16 + ts.size() bytes).
+  // SPELLCHECKER(on)
+  const uint64_t total_with_ts = kChunk1WithTracestate.size() + kChunk2.size();
+  const uint64_t total_without_ts = kChunk1WithoutTracestate.size() + kChunk2.size();
+  // "a=1" is 3 bytes vs 21 bytes => delta = -18.
+  // "foobar=123" inserted => `,"tracestate":"foobar=123"` => delta = +26.
+  const TestCase kTestCases[] = {
+      {
+          .label = "chunked request (no Content-Length) does not add Content-Length",
+          .chunk1 = kChunk1WithoutTracestate,
+          .active_span_tracestate = "foobar=123",
+          .incoming_content_length = std::nullopt,
+          .expected_content_length = std::nullopt,
+      },
+      {
+          .label = "Content-Length unchanged when rewrite delta is zero",
+          .chunk1 = kChunk1WithTracestate,
+          .active_span_tracestate = "",
+          .incoming_content_length = absl::StrCat(total_with_ts),
+          .expected_content_length = absl::StrCat(total_with_ts),
+      },
+      {
+          .label = "Content-Length increased by positive rewrite delta",
+          .chunk1 = kChunk1WithoutTracestate,
+          .active_span_tracestate = "foobar=123",
+          .incoming_content_length = absl::StrCat(total_without_ts),
+          .expected_content_length = absl::StrCat(total_without_ts + 26),
+      },
+      {
+          .label = "Content-Length decreased by negative rewrite delta",
+          .chunk1 = kChunk1WithTracestate,
+          .active_span_tracestate = "a=1",
+          .incoming_content_length = absl::StrCat(total_with_ts),
+          .expected_content_length = absl::StrCat(total_with_ts - 18),
+      },
+      {
+          .label = "invalid Content-Length removed when rewrite delta is nonzero",
+          .chunk1 = kChunk1WithoutTracestate,
+          .active_span_tracestate = "foobar=123",
+          .incoming_content_length = "not-a-number",
+          .expected_content_length = std::nullopt,
+      },
+      {
+          .label = "Content-Length overflow removes header",
+          .chunk1 = kChunk1WithoutTracestate,
+          .active_span_tracestate = "foobar=123",
+          .incoming_content_length = absl::StrCat(std::numeric_limits<uint64_t>::max()),
+          .expected_content_length = std::nullopt,
+      },
+      {
+          .label = "Content-Length underflow removes header",
+          .chunk1 = kChunk1WithTracestate,
+          .active_span_tracestate = "a=1",
+          .incoming_content_length = "5",
+          .expected_content_length = std::nullopt,
+      },
+  };
+
+  for (const TestCase& tc : kTestCases) {
+    SCOPED_TRACE(tc.label);
+
+    Mcp proto_config;
+    proto_config.set_traffic_mode(Mcp::PASS_THROUGH);
+    proto_config.mutable_max_request_body_size()->set_value(tc.chunk1.size());
+    proto_config.mutable_propagate_trace_context()->set_mode(
+        Mcp::TraceContextPropagationConfig::REWRITE_AND_REPARENT_SPAN);
+    config_ = std::make_shared<McpFilterConfig>(proto_config, "test.", factory_context_.scope());
+    filter_ = std::make_unique<McpFilter>(config_);
+    filter_->setDecoderFilterCallbacks(decoder_callbacks_);
+
+    Http::TestRequestHeaderMapImpl headers{
+        {":method", "POST"},
+        {"content-type", "application/json"},
+        {"accept", "application/json, text/event-stream"},
+    };
+    if (tc.incoming_content_length.has_value()) {
+      headers.setCopy(Http::Headers::get().ContentLength, *tc.incoming_content_length);
+    }
+    ON_CALL(decoder_callbacks_, requestHeaders())
+        .WillByDefault(Return(Http::RequestHeaderMapOptRef(headers)));
+    EXPECT_EQ(Http::FilterHeadersStatus::StopIteration, filter_->decodeHeaders(headers, false));
+
+    Buffer::Own
```

---

### Incident Patch 3: `aa68caa1` (2026-12-11)
**Commit Message**: load_balancing_policies: allow temporary weight sum > UINT32_MAX with PENDING_DYNAMIC_REMOVAL (#48979)

Commit Message:
When active health checking retains removed hosts marked
`PENDING_DYNAMIC_REMOVAL` alongside newly validated endpoints in the
same priority, the combined `HostVector` weight sum can temporarily
exceed `UINT32_MAX` even though each individual EDS update satisfied
`validateEndpoints()`. In
`ThreadAwareLoadBalancerBase::normalizeHostWeights()`, this previously
triggered a false `IS_ENVOY_BUG` and skipped host weight normalization.

Allow the `uint64_t` host weight sum in `normalizeHostWeights()` to
exceed `UINT32_MAX` when at least one host in the vector carries
`PENDING_DYNAMIC_REMOVAL`, while still enforcing the `IS_ENVOY_BUG`
invariant when no `PENDING_DYNAMIC_REMOVAL` hosts are present.

Additional Description:
Standalone prerequisite bug fix for `graceful_host_removal` (#48961),
also applicable whenever active health checking retains
`PENDING_DYNAMIC_REMOVAL` hosts under `ignore_health_on_host_removal:
false`. Generative AI tooling was used to assist with porting,
splitting, and formatting this pull request; all code and tests were
reviewed and verified by the a

**File**: `changelogs/current/bug_fixes/load_balancing__pending-dynamic-removal-weight-sum.rst` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+Fixed ``ThreadAwareLoadBalancerBase`` triggering a false ``ENVOY_BUG`` and skipping weight
+normalization when hosts retained with ``PENDING_DYNAMIC_REMOVAL`` temporarily push a
+priority's combined host weight sum above ``UINT32_MAX``.
```

**File**: `source/extensions/load_balancing_policies/common/thread_aware_lb_impl.cc` (modified, +16/-8)
```diff
@@ -1,5 +1,6 @@
 #include "source/extensions/load_balancing_policies/common/thread_aware_lb_impl.h"
 
+#include <limits>
 #include <memory>
 #include <random>
 
@@ -18,19 +19,26 @@ namespace {
 void normalizeHostWeights(const HostVector& hosts, double normalized_locality_weight,
                           NormalizedHostWeightVector& normalized_host_weights,
                           double& min_normalized_weight, double& max_normalized_weight) {
-  // sum should be at most uint32_t max value, so we can validate it by accumulating into unit64_t
-  // and making sure there was no overflow
-  uint64_t sum = 0;
+  // Regular (non-PENDING_DYNAMIC_REMOVAL) host weights must sum to at most uint32_t max value for
+  // validated endpoints. Hosts temporarily retained with PENDING_DYNAMIC_REMOVAL are excluded from
+  // this validation sum so their retained weights do not trigger a false ENVOY_BUG alongside newly
+  // added endpoints, while all hosts contribute to total_sum for weight normalization.
+  uint64_t total_sum = 0;
+  uint64_t regular_sum = 0;
   for (const auto& host : hosts) {
-    sum += host->weight();
-    if (sum > std::numeric_limits<uint32_t>::max()) {
-      IS_ENVOY_BUG("weights should have been previously validated in validateEndpoints()");
-      return;
+    const uint32_t weight = host->weight();
+    total_sum += weight;
+    if (!host->healthFlagGet(Host::HealthFlag::PENDING_DYNAMIC_REMOVAL)) {
+      regular_sum += weight;
+      if (regular_sum > std::numeric_limits<uint32_t>::max()) {
+        IS_ENVOY_BUG("weights should have been previously validated in validateEndpoints()");
+        return;
+      }
     }
   }
 
   for (const auto& host : hosts) {
-    const double weight = host->weight() * normalized_locality_weight / sum;
+    const double weight = host->weight() * normalized_locality_weight / total_sum;
     normalized_host_weights.push_back({host, weight});
     min_normalized_weight = std::min(min_normalized_weight, weight);
     max_normalized_weight = std::max(max_normalized_weight, weight);
```

**File**: `test/extensions/load_balancing_policies/ring_hash/ring_hash_lb_test.cc` (modified, +37/-0)
```diff
@@ -1500,6 +1500,43 @@ TEST_P(RingHashLoadBalancerTest, HostnameFallbackToAddress) {
   }
 }
 
+TEST_P(RingHashLoadBalancerTest, HostWeightsExceedingUint32MaxWithPendingDynamicRemoval) {
+  HostSharedPtr retained_host = makeTestHost(info_, "tcp://127.0.0.1:80", 3000000000U);
+  retained_host->healthFlagSet(Host::HealthFlag::PENDING_DYNAMIC_REMOVAL);
+  HostSharedPtr new_host = makeTestHost(info_, "tcp://127.0.0.1:81", 3000000000U);
+  hostSet().hosts_ = {retained_host, new_host};
+  hostSet().healthy_hosts_ = hostSet().hosts_;
+  hostSet().runCallbacks({}, {});
+
+  init();
+  // Both hosts are normalized proportionally onto the ring even though their weights sum above
+  // UINT32_MAX.
+  EXPECT_EQ(1024, lb_->stats().size_.value());
+  EXPECT_EQ(512, lb_->stats().min_hashes_per_host_.value());
+  EXPECT_EQ(512, lb_->stats().max_hashes_per_host_.value());
+  LoadBalancerPtr lb = lb_->factory()->create(lb_params_);
+  TestLoadBalancerContext context(0);
+  EXPECT_NE(nullptr, lb->chooseHost(&context).host);
+
+  retained_host->healthFlagClear(Host::HealthFlag::PENDING_DYNAMIC_REMOVAL);
+  EXPECT_ENVOY_BUG(hostSet().runCallbacks({}, {}),
+                   "weights should have been previously validated in validateEndpoints()");
+}
+
+TEST_P(RingHashLoadBalancerTest, RegularHostWeightsExceedingUint32MaxWithPendingDynamicRemoval) {
+  init();
+
+  HostSharedPtr retained_host = makeTestHost(info_, "tcp://127.0.0.1:80", 100U);
+  retained_host->healthFlagSet(Host::HealthFlag::PENDING_DYNAMIC_REMOVAL);
+  HostSharedPtr regular_host_1 = makeTestHost(info_, "tcp://127.0.0.1:81", 3000000000U);
+  HostSharedPtr regular_host_2 = makeTestHost(info_, "tcp://127.0.0.1:82", 3000000000U);
+  hostSet().hosts_ = {retained_host, regular_host_1, regular_host_2};
+  hostSet().healthy_hosts_ = hostSet().hosts_;
+
+  EXPECT_ENVOY_BUG(hostSet().runCallbacks({}, {}),
+                   "weights should have been previously validated in validateEndpoints()");
+}
+
 } // namespace
 } // namespace Upstream
 } // namespace Envoy
```

#### Recent Merged Pull Requests:
- **PR #50077** (2026-12-11): mcp: Fix Content-Length mismatch when rewriting trace context before end_stream (@dmcardle)
- **PR #50073** (2026-12-11): ci/report: Fix the JUnit upload when there is only one artifact (@phlax)
- **PR #50066** (2026-12-11): ci/report: Upload the CI site's data in two jobs, and fetch less to make it (@phlax)
- **PR #50065** (2026-12-11): test: keep the days until a cert expires from failing across midnight (@phlax)
- **PR #50058** (closed): http: let a filter name a load shed point that skips it under overload (@codefromthecrypt)
- **PR #50054** (closed): dynamic_modules: give filters load shed points on listeners that bypass the overload manager (@codefromthecrypt)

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

## X. watchdog: fix a crash in profile_action from a dangling factory context

**RULE**:
When implementing operations in `changelogs/current/bug_fixes/watchdog__profile-action-dangling-context.rst`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in envoyproxy/envoy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3233bacb`: watchdog: fix a crash in profile_action from a dangling factory context. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelogs/current/bug_fixes/watchdog__profile-action-dangling-context.rst`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
Fixed a crash in ``envoy.watchdog.profile_action``: the first time its watchdog event fired, the
action read a factory context that had been destroyed when the guard dog finished construction.
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3233bacb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
