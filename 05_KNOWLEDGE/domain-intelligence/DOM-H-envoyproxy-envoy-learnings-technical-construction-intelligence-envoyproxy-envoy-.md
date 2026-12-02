# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: envoyproxy-envoy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "envoyproxy-envoy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T23:18:32.884Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-envoyproxy-envoy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [envoyproxy-envoy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T23:18:32.884Z`  
> **Learning ID**: `LEARN-EVO-envoyproxy-envoy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from envoyproxy-envoy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/envoyproxy-envoy-learnings.md`  
> **Source**: github ([https://github.com/envoyproxy/envoy](https://github.com/envoyproxy/envoy))  
> **Source Version**: `f36e4cea`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T23:18:26.017Z  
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
> **Harvest Timestamp**: 2026-12-02T23:18:26.012Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `envoyproxy/envoy`
- **Description**: Cloud-native high-performance edge/middle/service proxy
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: Cargo.toml, go.mod, README.md
- **Stars / Engagement**: 29342 stars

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

### Incident Patch 1: `5545187a` (2026-12-02)
**Commit Message**: http: fix ConnectivityGrid empty host on synchronous pool failure (#49468)

Fix `ConnectivityGrid::newStream()` and missing host attribution in
`ConnPoolImplBase::newStreamImpl()` when an initial HTTP/3 connection
attempt fails synchronously (spotted by @paul-r-gall during review of
#49157).

When an initial pool attempt in `ConnectivityGrid::newStream()` fails
inline under the `newStream()` call stack (for example,
`Http3ConnPoolImpl` returning
`ConnectionResult::FailedToCreateConnection` when SDS TLS secrets are
not yet loaded), `WrapperCallbacks::onConnectionAttemptFailed()` can
start an asynchronous failover attempt on the Happy Eyeballs alternate
HTTP/3 pool or the HTTP/2 TCP pool and return without notifying the
caller. Previously, `ConnectivityGrid::newStream()` checked
`StreamCreationResult::ImmediateResult` from the single pool and
returned `nullptr` to the caller while `WrapperCallbacks` remained alive
waiting on the failover attempt. If the downstream stream reset or timed
out before that failover attempt completed, the caller had no
`Cancellable*` handle to cancel `WrapperCallbacks`, leaving
`inner_callbacks_` as a dangling pointer when the failover attempt later
comple

**File**: `source/common/conn_pool/conn_pool_base.cc` (modified, +3/-2)
```diff
@@ -448,10 +448,11 @@ ConnectionPool::Cancellable* ConnPoolImplBase::newStreamImpl(AttachContext& cont
                  result == ConnectionResult::LoadShed),
             fmt::format("Failed to create expected connection: {}", *this));
   if (result == ConnectionResult::FailedToCreateConnection) {
-    // This currently only happens for HTTP/3 if secrets aren't yet loaded.
+    // This can happen when instantiateActiveClient() returns nullptr (e.g. HTTP/3 secrets aren't
+    // yet loaded, or createConnection() fails such as on network namespace bind failures).
     // Trigger connection failure.
     pending->cancel(Envoy::ConnectionPool::CancelPolicy::CloseExcess);
-    onPoolFailure(nullptr, absl::string_view(),
+    onPoolFailure(host_, absl::string_view(),
                   ConnectionPool::PoolFailureReason::LocalConnectionFailure, context);
     return nullptr;
   } else if (result == ConnectionResult::LoadShed) {
```

**File**: `source/common/http/conn_pool_grid.cc` (modified, +26/-26)
```diff
@@ -68,8 +68,7 @@ ConnectivityGrid::WrapperCallbacks::ConnectionAttemptCallbacks::~ConnectionAttem
   }
 }
 
-ConnectivityGrid::StreamCreationResult
-ConnectivityGrid::WrapperCallbacks::ConnectionAttemptCallbacks::newStream() {
+void ConnectivityGrid::WrapperCallbacks::ConnectionAttemptCallbacks::newStream() {
   ASSERT(!parent_.grid_.isPoolHttp3(pool()) || parent_.stream_options_.can_use_http3_);
   Http::ResponseDecoder& decoder = parent_.decoder_;
   if (parent_.decoder_handle_ != nullptr) {
@@ -81,16 +80,15 @@ ConnectivityGrid::WrapperCallbacks::ConnectionAttemptCallbacks::newStream() {
       RELEASE_ASSERT(!Runtime::runtimeFeatureEnabled(
                          "envoy.reloadable_features.abort_when_accessing_dead_decoder"),
                      error_msg);
-      return StreamCreationResult::ImmediateResult;
+      return;
     }
   }
 
   auto* cancellable = pool().newStream(decoder, *this, parent_.stream_options_);
   if (cancellable == nullptr) {
-    return StreamCreationResult::ImmediateResult;
+    return;
   }
   cancellable_ = cancellable;
-  return StreamCreationResult::StreamCreationPending;
 }
 
 void ConnectivityGrid::WrapperCallbacks::ConnectionAttemptCallbacks::onPoolFailure(
@@ -100,14 +98,13 @@ void ConnectivityGrid::WrapperCallbacks::ConnectionAttemptCallbacks::onPoolFailu
   parent_.onConnectionAttemptFailed(this, reason, transport_failure_reason, host);
 }
 
-ConnectivityGrid::StreamCreationResult
-ConnectivityGrid::WrapperCallbacks::attemptSecondHttp3Connection() {
+void ConnectivityGrid::WrapperCallbacks::attemptSecondHttp3Connection() {
   has_tried_http3_alternate_address_ = true;
   auto attempt =
       std::make_unique<ConnectionAttemptCallbacks>(*this, *grid_.getOrCreateHttp3AlternativePool());
   LinkedList::moveIntoList(std::move(attempt), connection_attempts_);
   // Kick off a new stream attempt.
-  return connection_attempts_.front()->newStream();
+  connection_attempts_.front()->newStream();
 }
 
 bool ConnectivityGrid::WrapperCallbacks::shouldAttemptSecondHttp3Connection() {
@@ -139,7 +136,7 @@ void ConnectivityGrid::WrapperCallbacks::onConnectionAttemptFailed(
     return;
   }
   ENVOY_LOG(trace, "{} pool failed to create connection to host '{}'.",
-            describePool(attempt->pool()), host->hostname());
+            describePool(attempt->pool()), host != nullptr ? host->hostname() : "unknown");
   grid_.dispatcher_.deferredDelete(attempt->removeFromList(connection_attempts_));
 
   if (grid_.isPoolHttp3(attempt->pool())) {
@@ -166,8 +163,8 @@ void ConnectivityGrid::WrapperCallbacks::onConnectionAttemptFailed(
     return;
   }
 
-  // If the next connection attempt does not immediately fail, let it proceed.
-  if (tryAnotherConnection().has_value()) {
+  // If there is another pool to try, let that attempt proceed and handle completion/failure.
+  if (tryAnotherConnection()) {
     return;
   }
 
@@ -208,8 +205,7 @@ void ConnectivityGrid::WrapperCallbacks::deleteThis() {
   grid_.dispatcher_.deferredDelete(removeFromList(grid_.wrapped_callbacks_));
 }
 
-ConnectivityGrid::StreamCreationResult
-ConnectivityGrid::WrapperCallbacks::newStream(ConnectionPool::Instance& pool) {
+void ConnectivityGrid::WrapperCallbacks::newStream(ConnectionPool::Instance& pool) {
   ENVOY_LOG(trace, "{} pool attempting to create a new stream to host '{}'.", describePool(pool),
             grid_.origin_.hostname_);
   if (Runtime::runtimeFeatureEnabled(
@@ -223,7 +219,7 @@ ConnectivityGrid::WrapperCallbacks::newStream(ConnectionPool::Instance& pool) {
     next_attempt_timer_->enableTimer(grid_.next_attempt_duration_);
   }
   // Note that in the case of immediate attempt/failure, newStream will delete this.
-  return connection_attempts_.front()->newStream();
+  connection_attempts_.front()->newStream();
 }
 
 void ConnectivityGrid::WrapperCallbacks::onConnectionAttemptReady(
@@ -274,7 +270,9 @@ void ConnectivityGrid::WrapperCallbacks::ConnectionAttemptCallbacks::cancel(
     Envoy::ConnectionPool::CancelPolicy cancel_policy) {
   auto cancellable = cancellable_;
   cancellable_ = nullptr; // Prevent repeated cancellations.
-  cancellable->cancel(cancel_policy);
+  if (cancellable != nullptr) {
+    cancellable->cancel(cancel_policy);
+  }
 }
 
 void ConnectivityGrid::WrapperCallbacks::cancel(Envoy::ConnectionPool::CancelPolicy cancel_policy) {
@@ -301,21 +299,21 @@ void ConnectivityGrid::WrapperCallbacks::onNextAttemptTimer() {
     attemptSecondHttp3Connection();
   }
 }
-std::optional<ConnectivityGrid::StreamCreationResult>
-ConnectivityGrid::WrapperCallbacks::tryAnotherConnection() {
+bool ConnectivityGrid::WrapperCallbacks::tryAnotherConnection() {
   if (grid_.destroying_) {
-    return {};
+    return false;
   }
   if (has_attempted_http2_) {
-    // If there are no other pools to try, return an empty optional.
-    return {};
+    // If there are no other pools to try, return false.
+    return false;
   }
   // Create a new connection attempt for the next pool. If we 
```

**File**: `source/common/http/conn_pool_grid.h` (modified, +6/-11)
```diff
@@ -38,11 +38,6 @@ class ConnectivityGrid : public ConnectionPool::Instance,
     std::vector<Http::Protocol> protocols_;
   };
 
-  enum class StreamCreationResult {
-    ImmediateResult,
-    StreamCreationPending,
-  };
-
   // This is a class which wraps a caller's connection pool callbacks to
   // auto-retry pools in the case of connection failure.
   //
@@ -70,7 +65,7 @@ class ConnectivityGrid : public ConnectionPool::Instance,
       ~ConnectionAttemptCallbacks() override;
       void deleteIsPending() override {}
 
-      StreamCreationResult newStream();
+      void newStream();
 
       // ConnectionPool::Callbacks
       void onPoolFailure(ConnectionPool::PoolFailureReason reason,
@@ -98,12 +93,12 @@ class ConnectivityGrid : public ConnectionPool::Instance,
     void cancel(Envoy::ConnectionPool::CancelPolicy cancel_policy) override;
 
     // Attempt to create a new stream for pool.
-    StreamCreationResult newStream(ConnectionPool::Instance& pool);
+    void newStream(ConnectionPool::Instance& pool);
 
     // Called on pool failure or timeout to kick off another connection attempt.
-    // Returns the StreamCreationResult if there is a failover pool and a
-    // connection has been attempted, an empty optional otherwise.
-    std::optional<StreamCreationResult> tryAnotherConnection();
+    // Returns true if there is a failover pool and a connection has been
+    // attempted, false otherwise.
+    bool tryAnotherConnection();
 
     // This timer is registered when an initial HTTP/3 attempt is started.
     // The timeout for TCP failover and HTTP/3 happy eyeballs are the same, so
@@ -136,7 +131,7 @@ class ConnectivityGrid : public ConnectionPool::Instance,
     bool shouldAttemptSecondHttp3Connection();
     // This kicks off an HTTP/3 happy eyeballs attempt, connecting to the second
     // address in the host's address list.
-    ConnectivityGrid::StreamCreationResult attemptSecondHttp3Connection();
+    void attemptSecondHttp3Connection();
 
   private:
     // Removes this from the owning list, deleting it.
```

**File**: `test/common/http/conn_pool_grid_test.cc` (modified, +233/-4)
```diff
@@ -725,12 +725,20 @@ TEST_F(ConnectivityGridTest, ParallelH3NoTcp) {
 
   // Expect both pools to get a new stream attempt.
   EXPECT_CALL(*grid_->http3Pool(), newStream).WillOnce(Return(&cancel_));
-  EXPECT_CALL(*grid_->alternate(), newStream).WillOnce(Return(nullptr));
+  EXPECT_CALL(*grid_->alternate(), newStream)
+      .WillOnce(
+          [&](Http::ResponseDecoder&, ConnectionPool::Callbacks& callbacks,
+              const ConnectionPool::Instance::StreamOptions&) -> ConnectionPool::Cancellable* {
+            callbacks.onPoolReady(encoder_, host_, info_, std::nullopt);
+            return nullptr;
+          });
+  EXPECT_CALL(cancel_, cancel(_));
+  EXPECT_CALL(callbacks_.pool_ready_, ready());
   EXPECT_CALL(*grid_->http2Pool(), newStream).Times(0);
 
-  grid_->newStream(decoder_, callbacks_,
-                   {/*can_send_early_data=*/false,
-                    /*can_use_http3_=*/true});
+  EXPECT_EQ(nullptr, grid_->newStream(decoder_, callbacks_,
+                                      {/*can_send_early_data=*/false,
+                                       /*can_use_http3_=*/true}));
 }
 
 // Test all three connections in parallel, H3 failing and TCP connecting.
@@ -1921,6 +1929,227 @@ TEST_F(ConnectivityGridTest, DestroyGridWithActiveH2Attempts) {
   grid.reset();
 }
 
+TEST_F(ConnectivityGridTest, ImmediateH3FailureWithPendingHappyEyeballsCancelAvoidsUaf) {
+  TestScopedRuntime scoped_runtime;
+  scoped_runtime.mergeValues({{"envoy.reloadable_features.http3_happy_eyeballs", "true"}});
+
+  initialize();
+  grid_->alternate_immediate_ = false;
+  addHttp3AlternateProtocol();
+  grid_->getOrCreateHttp3Pool();
+
+  EXPECT_CALL(*grid_->http3Pool(), newStream)
+      .WillOnce(
+          [&](Http::ResponseDecoder&, ConnectionPool::Callbacks& callbacks,
+              const ConnectionPool::Instance::StreamOptions&) -> ConnectionPool::Cancellable* {
+            callbacks.onPoolFailure(ConnectionPool::PoolFailureReason::LocalConnectionFailure,
+                                    "h3 immediate failure", host_);
+            return nullptr;
+          });
+
+  auto caller_callbacks = std::make_unique<NiceMock<ConnPoolCallbacks>>();
+  EXPECT_CALL(caller_callbacks->pool_failure_, ready()).Times(0);
+  EXPECT_CALL(caller_callbacks->pool_ready_, ready()).Times(0);
+
+  ConnectionPool::Cancellable* cancel = grid_->newStream(decoder_, *caller_callbacks,
+                                                         {/*can_send_early_data_=*/false,
+                                                          /*can_use_http3_=*/true});
+  ASSERT_NE(cancel, nullptr);
+  EXPECT_NE(grid_->alternate(), nullptr);
+  EXPECT_EQ(grid_->http2Pool(), nullptr);
+
+  // Downstream resets/cancels while the Happy Eyeballs alternate H3 attempt is still pending,
+  // then destroys caller_callbacks.
+  EXPECT_CALL(cancel_, cancel(Envoy::ConnectionPool::CancelPolicy::Default));
+  cancel->cancel(Envoy::ConnectionPool::CancelPolicy::Default);
+  caller_callbacks.reset();
+  grid_.reset();
+}
+
+TEST_F(ConnectivityGridTest, ImmediateH3FailureWithPendingHappyEyeballsSucceedsLater) {
+  TestScopedRuntime scoped_runtime;
+  scoped_runtime.mergeValues({{"envoy.reloadable_features.http3_happy_eyeballs", "true"}});
+
+  initialize();
+  grid_->alternate_immediate_ = false;
+  addHttp3AlternateProtocol();
+  grid_->getOrCreateHttp3Pool();
+
+  EXPECT_CALL(*grid_->http3Pool(), newStream)
+      .WillOnce(
+          [&](Http::ResponseDecoder&, ConnectionPool::Callbacks& callbacks,
+              const ConnectionPool::Instance::StreamOptions&) -> ConnectionPool::Cancellable* {
+            callbacks.onPoolFailure(ConnectionPool::PoolFailureReason::LocalConnectionFailure,
+                                    "h3 immediate failure", host_);
+            return nullptr;
+          });
+
+  ConnectionPool::Cancellable* cancel = grid_->newStream(decoder_, callbacks_,
+                                                         {/*can_send_early_data_=*/false,
+                                                          /*can_use_http3_=*/true});
+  ASSERT_NE(cancel, nullptr);
+  ASSERT_NE(grid_->alternate(), nullptr);
+  ASSERT_EQ(grid_->callbackSize(), 1);
+
+  EXPECT_CALL(callbacks_.pool_ready_, ready());
+  grid_->callbacks(0)->onPoolReady(encoder_, host_, info_, std::nullopt);
+}
+
+TEST_F(ConnectivityGridTest, ImmediateH3FailureWithPendingTcpFallbackCancelAvoidsUaf) {
+  TestScopedRuntime scoped_runtime;
+  scoped_runtime.mergeValues({{"envoy.reloadable_features.http3_happy_eyeballs", "false"}});
+
+  initialize();
+  addHttp3AlternateProtocol();
+  grid_->getOrCreateHttp3Pool();
+
+  EXPECT_CALL(*grid_->http3Pool(), newStream)
+      .WillOnce(
+          [&](Http::ResponseDecoder&, ConnectionPool::Callbacks& callbacks,
+              const ConnectionPool::Instance::StreamOptions&) -> ConnectionPool::Cancellable* {
+            callbacks.onPoolFailure(ConnectionPool::PoolFailureReason::LocalConnectionFailure,
+                               
```

**File**: `test/common/http/http3/conn_pool_test.cc` (modified, +1/-0)
```diff
@@ -221,6 +221,7 @@ TEST_F(Http3ConnPoolImplTest, FailWithSecretsBecomeEmpty) {
                             {/*can_send_early_data_=*/false,
                              /*can_use_http3_=*/true}),
             nullptr);
+  EXPECT_EQ(callbacks.host_, host_);
 }
 
 void Http3ConnPoolImplTest::createNewStream() {
```

---

### Incident Patch 2: `bdb6f08a` (2026-12-02)
**Commit Message**: dfp: coalesce cluster host-set updates once per main loop pass (#49570)

**Commit Message:** dfp: coalesce cluster host-set updates once per main
loop pass

**Additional Description:**

The dynamic forward proxy cluster currently calls `updatePriorityState`
for every DNS host add or remove. Each call rebuilds the cluster's full
host set and publishes it to every worker, so a cluster that resolves
many new hostnames at a high rate spends its main thread on O(N)
rebuilds, one per DNS result.

This queues the added and removed hosts and publishes them once per main
thread loop pass. `updatePriorityState` rebuilds from `host_map_`, so a
single call covers every change queued since the last pass. A host added
and removed within the same pass is published as removed only, so
workers drain any connection pool they opened to it through the host
map. Host selection reads `host_map_`, which is still updated
immediately, so routing is unaffected; membership stats and the workers'
host set view can lag by at most one loop pass.

Clusters with outlier detection or health checking keep publishing once
per DNS result: those attach per-host monitors from the member update
callback, which has to ru

**File**: `changelogs/current/minor_behavior_changes/dynamic_forward_proxy__coalesce-host-updates.rst` (added, +13/-0)
```diff
@@ -0,0 +1,13 @@
+The dynamic forward proxy cluster now publishes host additions and removals from DNS results once
+per main thread event loop pass instead of once per DNS result, so a cluster that resolves many new
+hostnames at a high rate does far fewer full host set rebuilds on the main thread. Host selection
+by the cluster's load balancer reads the cluster's host map, which is still updated immediately.
+Membership stats and the workers' host set view may lag by at most one event loop pass, and
+``membership_change`` and ``cluster_manager.cluster_updated`` count once per publish rather than
+once per DNS result. Connection pools of a removed host are drained when the pending publish runs.
+A drain that reaches a worker before the pending publish, such as Envoy Mobile's on a network
+change, and a strict override host pick miss hosts added since the last publish, and updating or
+removing the cluster cancels the pending publish, so pools to those hosts close only on idle
+timeout. Clusters with outlier detection or health checking keep publishing once per DNS result.
+This behavior can be reverted by setting the runtime guard
+``envoy.reloadable_features.dfp_cluster_coalesce_host_updates`` to ``false``.
```

**File**: `source/common/runtime/runtime_features.cc` (modified, +1/-0)
```diff
@@ -57,6 +57,7 @@ RUNTIME_GUARD(envoy_reloadable_features_conn_pool_grid_early_return_on_teardown)
 RUNTIME_GUARD(envoy_reloadable_features_connectivity_grid_prevent_double_h2_scheduled);
 RUNTIME_GUARD(envoy_reloadable_features_decouple_explicit_drain_pools_and_dns_refresh);
 RUNTIME_GUARD(envoy_reloadable_features_default_client_tls_max_version_is_1_3);
+RUNTIME_GUARD(envoy_reloadable_features_dfp_cluster_coalesce_host_updates);
 RUNTIME_GUARD(envoy_reloadable_features_direct_local_reply_flush_saved_response_metadata);
 RUNTIME_GUARD(envoy_reloadable_features_disallow_quic_client_udp_mmsg);
 RUNTIME_GUARD(envoy_reloadable_features_disallow_redirect_prefix_rewrite_with_path_match_policy);
```

**File**: `source/extensions/clusters/dynamic_forward_proxy/cluster.cc` (modified, +55/-2)
```diff
@@ -346,11 +346,60 @@ absl::Status Cluster::onDnsHostAddOrUpdate(
   Upstream::HostVector hosts_removed;
   RETURN_IF_NOT_OK(addOrUpdateHost(host, host_info, hosts_added, hosts_removed));
   if (!hosts_added.empty() || !hosts_removed.empty()) {
-    updatePriorityState(hosts_added, hosts_removed);
+    if (coalesceHostUpdates()) {
+      queueHostUpdate(hosts_added, hosts_removed);
+    } else {
+      updatePriorityState(hosts_added, hosts_removed);
+    }
   }
   return absl::OkStatus();
 }
 
+bool Cluster::coalesceHostUpdates() {
+  // Outlier detection and health checking attach per-host state from the member update callback,
+  // which has to run before the DNS cache wakes the requests waiting on the host. Publishing
+  // immediately also keeps them from seeing a host removed that was never published to them, and
+  // the health checker does not check the session it looks up for a removed host.
+  if (Runtime::runtimeFeatureEnabled(
+          "envoy.reloadable_features.dfp_cluster_coalesce_host_updates") &&
+      outlierDetector() == nullptr && healthChecker() == nullptr) {
+    if (host_update_flush_ == nullptr) {
+      host_update_flush_ =
+          main_thread_dispatcher_.createSchedulableCallback([this]() { flushHostUpdates(); });
+    }
+    return true;
+  }
+  // Keep queueing until the scheduled flush runs, so every publish carries its exact delta.
+  return host_update_flush_ != nullptr && host_update_flush_->enabled();
+}
+
+void Cluster::queueHostUpdate(const Upstream::HostVector& hosts_added,
+                              const Upstream::HostVector& hosts_removed) {
+  ASSERT(main_thread_dispatcher_.isThreadSafe());
+  pending_hosts_added_.insert(hosts_added.begin(), hosts_added.end());
+  for (const auto& host : hosts_removed) {
+    // A host added and removed before the next publish is not added, but is still published as
+    // removed: workers may have opened connection pools to it through the host map.
+    pending_hosts_added_.erase(host);
+    pending_hosts_removed_.push_back(host);
+  }
+  if (!host_update_flush_->enabled()) {
+    host_update_flush_->scheduleCallbackNextIteration();
+  }
+}
+
+void Cluster::flushHostUpdates() {
+  Upstream::HostVector added(pending_hosts_added_.begin(), pending_hosts_added_.end());
+  Upstream::HostVector removed = std::move(pending_hosts_removed_);
+  pending_hosts_added_.clear();
+  pending_hosts_removed_.clear();
+  if (!added.empty() || !removed.empty()) {
+    // updatePriorityState rebuilds the full host set from host_map_, so one call publishes every
+    // change queued since the last pass, as one update per worker.
+    updatePriorityState(added, removed);
+  }
+}
+
 void Cluster::updatePriorityState(const Upstream::HostVector& hosts_added,
                                   const Upstream::HostVector& hosts_removed) {
   Upstream::PriorityStateManager priority_state_manager(*this, local_info_, nullptr);
@@ -377,7 +426,11 @@ void Cluster::onDnsHostRemove(const std::string& host) {
     host_map_.erase(host);
     ENVOY_LOG(debug, "removing dfproxy cluster host '{}'", host);
   }
-  updatePriorityState({}, hosts_removed);
+  if (coalesceHostUpdates()) {
+    queueHostUpdate({}, hosts_removed);
+  } else {
+    updatePriorityState({}, hosts_removed);
+  }
 }
 
 Upstream::HostSelectionResponse
```

**File**: `source/extensions/clusters/dynamic_forward_proxy/cluster.h` (modified, +14/-0)
```diff
@@ -12,6 +12,8 @@
 #include "source/extensions/common/dynamic_forward_proxy/cluster_store.h"
 #include "source/extensions/common/dynamic_forward_proxy/dns_cache.h"
 
+#include "absl/container/flat_hash_set.h"
+
 namespace Envoy {
 namespace Extensions {
 namespace Clusters {
@@ -248,6 +250,13 @@ class Cluster : public Upstream::BaseDynamicClusterImpl,
   void updatePriorityState(const Upstream::HostVector& hosts_added,
                            const Upstream::HostVector& hosts_removed)
       ABSL_LOCKS_EXCLUDED(host_map_lock_);
+  // True if host-set changes are queued and published once per main-loop pass instead of once per
+  // DNS result (dfp_cluster_coalesce_host_updates). Never true with outlier detection or health
+  // checking. Creates the flush callback on first use.
+  bool coalesceHostUpdates();
+  void queueHostUpdate(const Upstream::HostVector& hosts_added,
+                       const Upstream::HostVector& hosts_removed);
+  void flushHostUpdates() ABSL_LOCKS_EXCLUDED(host_map_lock_);
 
   const Extensions::Common::DynamicForwardProxy::DnsCacheManagerSharedPtr dns_cache_manager_;
   const Extensions::Common::DynamicForwardProxy::DnsCacheSharedPtr dns_cache_;
@@ -269,6 +278,11 @@ class Cluster : public Upstream::BaseDynamicClusterImpl,
   mutable absl::Mutex host_map_lock_;
   HostInfoMap host_map_ ABSL_GUARDED_BY(host_map_lock_);
 
+  // Main thread only. Created lazily by coalesceHostUpdates().
+  Event::SchedulableCallbackPtr host_update_flush_;
+  absl::flat_hash_set<Upstream::HostSharedPtr> pending_hosts_added_;
+  Upstream::HostVector pending_hosts_removed_;
+
   mutable absl::Mutex cluster_map_lock_;
   ClusterInfoMap cluster_map_ ABSL_GUARDED_BY(cluster_map_lock_);
 
```

**File**: `test/extensions/clusters/dynamic_forward_proxy/BUILD` (modified, +2/-0)
```diff
@@ -36,6 +36,8 @@ envoy_extension_cc_test(
         "//test/mocks/server:instance_mocks",
         "//test/mocks/server:options_mocks",
         "//test/mocks/ssl:ssl_mocks",
+        "//test/mocks/upstream:health_checker_mocks",
+        "//test/mocks/upstream:host_mocks",
         "//test/mocks/upstream:load_balancer_context_mock",
         "//test/mocks/upstream:load_balancer_mocks",
         "//test/mocks/upstream:priority_set_mocks",
```

**File**: `test/extensions/clusters/dynamic_forward_proxy/cluster_test.cc` (modified, +201/-1)
```diff
@@ -17,6 +17,8 @@
 #include "test/mocks/server/instance.h"
 #include "test/mocks/server/options.h"
 #include "test/mocks/ssl/mocks.h"
+#include "test/mocks/upstream/health_checker.h"
+#include "test/mocks/upstream/host.h"
 #include "test/mocks/upstream/load_balancer.h"
 #include "test/mocks/upstream/load_balancer_context.h"
 #include "test/mocks/upstream/priority_set.h"
@@ -25,9 +27,11 @@
 #include "test/test_common/status_utility.h"
 #include "test/test_common/test_runtime.h"
 
+using testing::_;
 using testing::AtLeast;
 using testing::DoAll;
 using testing::InSequence;
+using testing::NiceMock;
 using testing::Return;
 using testing::SizeIs;
 using testing::StrictMock;
@@ -40,7 +44,13 @@ namespace DynamicForwardProxy {
 class ClusterTest : public testing::Test,
                     public Extensions::Common::DynamicForwardProxy::DnsCacheManagerFactory {
 public:
-  void initialize(const std::string& yaml_config, bool uses_tls) {
+  void initialize(const std::string& yaml_config, bool uses_tls, bool coalesce = false) {
+    scoped_runtime_.mergeValues({{"envoy.reloadable_features.dfp_cluster_coalesce_host_updates",
+                                  coalesce ? "true" : "false"}});
+    if (coalesce) {
+      host_update_flush_ = new NiceMock<Event::MockSchedulableCallback>(
+          &server_context_.dispatcher_, &host_update_flush_destroyed_);
+    }
     envoy::config::cluster::v3::Cluster cluster_config =
         Upstream::parseClusterFromV3Yaml(yaml_config);
     envoy::extensions::clusters::dynamic_forward_proxy::v3::ClusterConfig config;
@@ -158,7 +168,10 @@ class ClusterTest : public testing::Test,
   MOCK_METHOD(void, onMemberUpdateCb,
               (const Upstream::HostVector& hosts_added, const Upstream::HostVector& hosts_removed));
 
+  TestScopedRuntime scoped_runtime_;
   NiceMock<Server::Configuration::MockServerFactoryContext> server_context_;
+  NiceMock<testing::MockFunction<void()>> host_update_flush_destroyed_;
+  Event::MockSchedulableCallback* host_update_flush_{};
   Stats::TestUtil::TestStore& stats_store_ = server_context_.store_;
   Api::ApiPtr api_{Api::createApiForTest(stats_store_)};
   Ssl::MockContextManager ssl_context_manager_;
@@ -376,6 +389,193 @@ TEST_F(ClusterTest, BasicFlow) {
   EXPECT_EQ(nullptr, lb_->chooseHost(setHostAndReturnContext("host1:0")).host);
 }
 
+// With coalescing, several DNS results in one loop pass publish one host-set update.
+TEST_F(ClusterTest, CoalescedAddsPublishOnce) {
+  initialize(default_yaml_config_, false, true);
+  makeTestHost("host1:0", "1.2.3.4");
+  makeTestHost("host2:0", "1.2.3.5");
+  makeTestHost("host3:0", "1.2.3.6");
+
+  EXPECT_CALL(*host_update_flush_, scheduleCallbackNextIteration());
+  EXPECT_CALL(*this, onMemberUpdateCb(_, _)).Times(0);
+  for (const std::string host : {"host1:0", "host2:0", "host3:0"}) {
+    EXPECT_TRUE(update_callbacks_->onDnsHostAddOrUpdate(host, host_map_[host]).ok());
+  }
+  EXPECT_EQ(0UL, cluster_->prioritySet().hostSetsPerPriority()[0]->hosts().size());
+  // Requests already see the new hosts before the publish.
+  EXPECT_CALL(*host_map_["host1:0"], touch());
+  EXPECT_EQ("1.2.3.4:0",
+            lb_->chooseHost(setHostAndReturnContext("host1:0")).host->address()->asString());
+
+  testing::Mock::VerifyAndClearExpectations(this);
+  EXPECT_CALL(*this, onMemberUpdateCb(SizeIs(3), SizeIs(0)));
+  host_update_flush_->invokeCallback();
+  EXPECT_EQ(3UL, cluster_->prioritySet().hostSetsPerPriority()[0]->hosts().size());
+}
+
+// A host added and removed in the same pass is published only as removed, so workers drain any
+// connection pools they opened to it through the host map.
+TEST_F(ClusterTest, CoalescedAddThenRemove) {
+  initialize(default_yaml_config_, false, true);
+  makeTestHost("host1:0", "1.2.3.4");
+
+  EXPECT_CALL(*this, onMemberUpdateCb(_, _)).Times(0);
+  EXPECT_TRUE(update_callbacks_->onDnsHostAddOrUpdate("host1:0", host_map_["host1:0"]).ok());
+  update_callbacks_->onDnsHostRemove("host1:0");
+  testing::Mock::VerifyAndClearExpectations(this);
+
+  EXPECT_CALL(*this, onMemberUpdateCb(SizeIs(0), SizeIs(1)));
+  host_update_flush_->invokeCallback();
+  EXPECT_EQ(0UL, cluster_->prioritySet().hostSetsPerPriority()[0]->hosts().size());
+  EXPECT_EQ(nullptr, lb_->chooseHost(setHostAndReturnContext("host1:0")).host);
+}
+
+// An address change that replaces a published host publishes the old host as removed and the new
+// host as added in one update.
+TEST_F(ClusterTest, CoalescedReplace) {
+  initialize(R"EOF(
+name: name
+connect_timeout: 0.25s
+cluster_type:
+  name: dynamic_forward_proxy
+  typed_config:
+    "@type": type.googleapis.com/envoy.extensions.clusters.dynamic_forward_proxy.v3.ClusterConfig
+    skip_draining_on_resolution: false
+    dns_cache_config:
+      name: foo
+      dns_lookup_family: AUTO
+)EOF",
+             false, true);
+  makeTestHost("host1:0", "1.2.3.4");
+
+  EXPECT_CALL(*this, onMemberUpdateCb(SizeIs(1), SizeIs(0)));
+  EXPECT_TRUE(update_callbacks
```

---

### Incident Patch 3: `f36e4cea` (2026-12-02)
**Commit Message**: ci/deflake: Pass `--` before `-l trace` (#49773)

The deflake target passes `--test_arg="-l trace"`, but the log level is
only
applied when it follows `--` (see `bazel/README.md`), so deflake runs
have had
no trace logs, and a failing run shows only the assertion.

The `--` has to come after `--gtest_filter`: passed before it, through
the
`bazel-args` input, the filter is not consumed and the test binary
rejects it.

Testing: `ProxyFilterIntegrationTest.ReloadClusterAndAttachToCache/IPv6`
deflaked on RBE with and without the change. Without it the failing run
has
no log lines, with it the failing runs carry the full trace.

Risk Level: low (CI only)

Signed-off-by: Ryan Northey <[REDACTED_EMAIL]>

**File**: `ci/do_ci.sh` (modified, +1/-0)
```diff
@@ -641,6 +641,7 @@ case $CI_TARGET in
             "${BAZEL_BUILD_OPTIONS[@]}"
             --test_arg=--gtest_filter="$ENVOY_DEFLAKE_TEST"
             --runs_per_test="${ENVOY_DEFLAKE_RUNS}"
+            --test_arg=--
             --test_arg="-l trace"
             --cache_test_results=no)
         if [[ -n "$ENVOY_DEFLAKE_JOBS" ]]; then
```

#### Recent Merged Pull Requests:
- **PR #49773** (2026-12-02): ci/deflake: Pass `--` before `-l trace` (@phlax)
- **PR #49772** (2026-12-02): repokitteh: Label PRs that target a release branch (@phlax)
- **PR #49770** (closed): dfp: Drain the pools of unpublished hosts when the cluster is destroyed (@phlax)
- **PR #49759** (2026-12-01): deps: Bump `bazel-registry` -> 8840d10 (+envoy-examples) (@dependency-envoy[bot])
- **PR #49749** (2026-12-01): mobile/ci: Remove the release validation workflow (@phlax)
- **PR #49747** (2026-12-01): deps: Bump `bazel-registry` -> 7795bf6 (+envoy_toolshed) (@dependency-envoy[bot])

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

## X. http: fix ConnectivityGrid empty host on synchronous pool failure

**RULE**:
When implementing operations in `source/common/conn_pool/conn_pool_base.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in envoyproxy/envoy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5545187a`: http: fix ConnectivityGrid empty host on synchronous pool failure. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `source/common/conn_pool/conn_pool_base.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    // This can happen when instantiateActiveClient() returns nullptr (e.g. HTTP/3 secrets aren't
    // yet loaded, or createConnection() fails such as on network namespace bind failures).
    onPoolFailure(host_, absl::string_view(),
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    // This currently only happens for HTTP/3 if secrets aren't yet loaded.
    onPoolFailure(nullptr, absl::string_view(),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5545187a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
