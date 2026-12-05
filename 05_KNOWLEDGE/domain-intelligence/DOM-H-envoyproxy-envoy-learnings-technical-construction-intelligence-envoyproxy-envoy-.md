# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: envoyproxy-envoy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "envoyproxy-envoy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T15:14:08.294Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-envoyproxy-envoy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [envoyproxy-envoy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T15:14:08.294Z`  
> **Learning ID**: `LEARN-EVO-envoyproxy-envoy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 80%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from envoyproxy-envoy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/envoyproxy-envoy-learnings.md`  
> **Source**: github ([https://github.com/envoyproxy/envoy](https://github.com/envoyproxy/envoy))  
> **Source Version**: `816c7385`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T15:13:55.021Z  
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
> **Harvest Timestamp**: 2026-12-05T15:13:55.016Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `envoyproxy/envoy`
- **Description**: Cloud-native high-performance edge/middle/service proxy
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: Cargo.toml, go.mod, README.md
- **Stars / Engagement**: 29346 stars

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

### Incident Patch 1: `7438b991` (2026-12-04)
**Commit Message**: test/ext_proc: Fix use after free in the router retry tests (#49851)

`ExtProcIntegrationTestUpstream.RouterRetrySendBody` and
`RouterRetrySendTrailers` fail with tsan, eg in
[postsubmit](https://github.com/envoyproxy/envoy/actions/runs/47418088476/job/145339194598):

```
WARNING: ThreadSanitizer: heap-use-after-free (virtual call vs free)
  Read of size 8 by thread T1584:
    #0 Envoy::Http::StreamCallbackHelper::runResetCallbacks(...)
    #1 Envoy::Http::Http2::ConnectionImpl::onStreamClose(...)
    ...
    #6 nghttp2_session_on_rst_stream_received
  Previous write of size 8 by main thread:
    #3 Envoy::FakeStream::~FakeStream()
    ...
    #7 Envoy::FakeHttpConnection::waitForNewStream(...)
    #8 ...::ExtProcIntegrationTestUpstream::testRouterRetryWithExtProcUpstream(bool)
```

The tests left the stream to the processor of the first attempt open.
Envoy half closes it, and resets it when the processor has not closed it
by a timeout (1s, `ext_proc_graceful_grpc_close`). The reset was handled
on the thread of the fake upstream about when the test freed the stream,
by waiting for the stream of the retry into the same variable.

Close the first stream from the processor when Envoy 

**File**: `test/extensions/filters/http/ext_proc/ext_proc_integration_test.cc` (modified, +8/-0)
```diff
@@ -1881,6 +1881,14 @@ class ExtProcIntegrationTestUpstream : public ExtProcIntegrationTest {
     }
     EXPECT_TRUE(upstream_request_->complete());
     processResponseHeadersMessage(*grpc_upstreams_[0], true, std::nullopt);
+    // Envoy half closes the stream to the processor of the first attempt, and resets it if the
+    // processor has not closed it by a timeout. Close it, so that it is not reset later on, on
+    // the thread of the fake upstream, while the test frees it.
+    ASSERT_TRUE(processor_stream_->waitForEndStream(*dispatcher_));
+    processor_stream_->finishGrpcStream(Grpc::Status::Ok);
+    // The retry has its own stream to the processor. The first is kept until the end of the
+    // test, as the fake upstream may still be closing it.
+    FakeStreamPtr first_processor_stream = std::move(processor_stream_);
     // Upstream receives a retry request and returns a 200 response, which should not trigger a
     // retry.
     ASSERT_TRUE(fake_upstream_connection_->waitForNewStream(*dispatcher_, upstream_request_));
```

---

### Incident Patch 2: `8d749605` (2026-12-04)
**Commit Message**: test/postgres: Fix flaky RequireSSL (#49849)

`DownstreamSSLPostgresIntegrationTest.RequireSSL` flakes, eg in
[postsubmit](https://github.com/envoyproxy/envoy/actions/runs/47418088465/job/145339172919)
(arm64 release):

```
contrib/postgres_proxy/filters/network/test/postgres_integration_test.cc:209: Failure
Value of: tcp_client->write(data.toString())
  Actual: false (Failed to complete write or unexpected disconnect. disconnected_: true bytes_drained: 37 bytes_expected: 37)
Expected: true
```

The filter replies with an error and closes the connection as soon as it
has the message. When the client saw that before its write returned, the
write was failed as an unexpected disconnect, with all of it written.

Do not verify the write, as `TerminateSSLNoStartTlsTransportSocket` in
the same file does for the same reason. It is the only other write there
that Envoy answers by closing.

Reproduced with `Envoy/deflake`, with the flags of the release job
(x64):

-
[before](https://github.com/envoyproxy/envoy/actions/runs/47424151693):
the test alone, 1000 runs at bf66e66cf4, 2 failed with the failure above
(IPv4 and IPv6)
- [after](https://github.com/envoyproxy/envoy/actions/runs/474249906

**File**: `contrib/postgres_proxy/filters/network/test/postgres_integration_test.cc` (modified, +4/-1)
```diff
@@ -205,8 +205,11 @@ TEST_P(DownstreamSSLPostgresIntegrationTest, RequireSSL) {
   ASSERT_TRUE(fake_upstreams_[0]->waitForRawConnection(fake_upstream_connection));
 
   // Send the non SSL message.
+  // The filter replies with an error and closes the connection as soon as it has the message,
+  // which can be before the write returns: so the write is not verified, as a disconnect by then
+  // would fail it.
   createInitialPostgresRequest(data);
-  ASSERT_TRUE(tcp_client->write(data.toString()));
+  ASSERT_TRUE(tcp_client->write(data.toString(), false, false));
   data.drain(data.length());
 
   // Message will be processed by Postgres filter which
```

---

### Incident Patch 3: `0562d86f` (2026-12-05)
**Commit Message**: dynamic_modules: fail closed after an HTTP filter hook panics in the Rust SDK (#49805)

## Description

The Rust SDK catches a panic in an HTTP filter hook at the FFI boundary,
logs it and returns a stop status, but it keeps calling the filter and
sends nothing. A later body hook that returns the default Continue then
releases the request headers that the panicking hook had stopped, and a
request with no body waits for the stream idle timeout.

This marks the filter as failed on the first panic, never calls it
again, and ends the stream once: a request-path hook sends a 500 unless
a local reply was already sent, and a response-path or asynchronous hook
resets the stream, as the CatchUnwind wrapper does.


---

**Commit Message:** dynamic_modules: fail closed after an HTTP filter
hook panics in the Rust SDK
**Risk Level:** Low
**Testing:** Added Tests
**Docs Changes:** Added
**Release Notes**: Added

Signed-off-by: Rohit Agrawal <[REDACTED_EMAIL]>

**File**: `changelogs/current/minor_behavior_changes/dynamic_modules__rust-sdk-http-panic-fails-closed.rst` (added, +12/-0)
```diff
@@ -0,0 +1,12 @@
+Changed the Rust SDK of the dynamic modules HTTP filter to stop the filter and end the stream after
+one of its request, response or asynchronous hooks panics. The SDK used to log the panic, return a
+stop status and keep calling the filter, so a later body hook that returned the default
+``Continue`` released the request headers that the panicking hook had stopped, and a request with no
+body waited for the stream idle timeout. A panic in a request hook now sends a 500 response, unless
+a local reply was already sent for the stream, and a panic in a response hook or an asynchronous
+hook resets the stream. The filter is not called again after that, its cleanup hooks included, so a
+module that continued to serve a stream after a caught panic in one of those hooks no longer does.
+A panic in a notification hook, such as a watermark or the local reply hook, is only logged, as
+before.
+The 500 that ``CatchUnwind`` sends after a request hook panics now carries the response code details
+``dynamic_module_filter_panic``, where it carried ``dynamic_module``.
```

**File**: `docs/root/intro/arch_overview/advanced/dynamic_modules.rst` (modified, +12/-2)
```diff
@@ -166,8 +166,18 @@ and returns a fail-closed default:
 
 The SDK always guards each callback at the FFI boundary so a panic can never unwind into
 Envoy and corrupt the process, regardless of whether ``CatchUnwind`` is used. The wrapper
-adds graceful filter-level teardown on top of that guard. The affected request or
-connection is terminated. Other traffic is unaffected.
+adds graceful filter-level teardown on top of that guard. An HTTP filter is also torn down by the
+guard without the wrapper, as described below. The affected request or connection is terminated.
+Other traffic is unaffected.
+
+For an HTTP filter the guard fails closed without the wrapper. After a request-path, response-path
+or asynchronous callback panics, the SDK does not call the filter again and returns the stop status
+of each later callback that has one, and it ends the stream once. A request-path callback sends a
+500 response, unless a local reply was already sent for the stream, and a response-path or
+asynchronous callback resets the stream. The filter is not called again, which includes its
+stream complete and callout callbacks, so a module that releases a resource in one of them cannot
+rely on it after a panic. A panic in a notification callback, such as a watermark or the local
+reply callback, is only logged, and the filter keeps running.
 
 Getting started
 --------------------------
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/catch_unwind.rs` (modified, +3/-3)
```diff
@@ -154,18 +154,18 @@ use crate::buffer::EnvoyBuffer;
 use crate::http::{EnvoyHttpFilter, HttpFilter};
 
 /// Fail-closed 500 response sent when an HTTP filter panics on the request path.
-fn send_500<EHF: EnvoyHttpFilter>(envoy: &mut EHF) {
+pub(crate) fn send_500<EHF: EnvoyHttpFilter>(envoy: &mut EHF) {
   envoy.send_response(
     500,
     &[("content-type", b"text/plain")],
     Some(b"Internal Server Error: filter panic"),
-    None,
+    Some("dynamic_module_filter_panic"),
   );
 }
 
 /// Reset the stream when an HTTP filter panics on the response path.
 /// We can't send a 500 at this point because response headers may already be sent downstream.
-fn reset_stream<EHF: EnvoyHttpFilter>(envoy: &mut EHF) {
+pub(crate) fn reset_stream<EHF: EnvoyHttpFilter>(envoy: &mut EHF) {
   envoy.reset_stream(
     abi::envoy_dynamic_module_type_http_filter_stream_reset_reason::LocalReset,
     "filter panic",
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/http.rs` (modified, +122/-14)
```diff
@@ -237,6 +237,11 @@ pub trait HttpFilterConfig<EHF: EnvoyHttpFilter>: Sync {
 /// its reference to the filter while the hook is still running, so the filter is dropped as that
 /// hook returns; the SDK catches a panic from there, but a `Drop` that panics while another panic
 /// is already unwinding aborts the process.
+///
+/// When a request, response or asynchronous hook panics, the SDK ends the stream, with a 500
+/// response for a request hook and a reset for the others, and does not call the filter again,
+/// `on_stream_complete` and the callout stream hooks included. A panic in `on_stream_complete`, in
+/// a watermark hook or in `on_local_reply` is only logged, and the filter keeps running.
 pub trait HttpFilter<EHF: EnvoyHttpFilter> {
   /// This is called when the request headers are received.
   /// The `envoy_filter` can be used to interact with the underlying Envoy filter object.
@@ -5128,15 +5133,48 @@ pub fn envoy_dynamic_module_on_http_filter_per_route_config_new_impl(
   }
 }
 
+/// What the SDK does to the stream the first time a hook of the in-module HTTP filter panics, on
+/// top of returning the hook's fail-closed status.
+#[derive(Clone, Copy, Debug, PartialEq, Eq)]
+enum PanicAction {
+  /// Send a 500 local reply, unless the stream already has a local reply. Used by the request
+  /// path, where nothing has been sent downstream yet.
+  LocalReply,
+  /// Reset the stream. Used by the response path and the asynchronous hooks, where a response may
+  /// already be on its way downstream.
+  ResetStream,
+  /// Only log, and leave the filter live. Used by the notification hooks, which cannot change the
+  /// outcome of the stream, so a panic in one neither stops the filter nor ends the stream.
+  /// Poisoning would stop the status hooks that follow with nothing to end the stream.
+  LogOnly,
+}
+
+/// The in-module HTTP filter together with the SDK's own per-stream state.
+///
+/// `poisoned` is set when a hook panicked. The module's state may be inconsistent after that, so
+/// no later hook calls into the filter, and every hook that returns a status keeps returning the
+/// fail-closed one. Without it Envoy keeps calling the filter, and a default `Continue` from a body
+/// hook releases the headers that the panicking hook had stopped.
+struct InModuleHttpFilterBlock {
+  filter: Box<dyn HttpFilter<EnvoyHttpFilterImpl>>,
+  poisoned: std::cell::Cell<bool>,
+  /// Set once Envoy reports a local reply on the stream, by any filter of the downstream chain.
+  /// Envoy answers a local reply that is made after the response headers were encoded by resetting
+  /// the stream, which would cut off the reply that was reported first, so a panic then sends no
+  /// 500 of its own. A filter in the upstream chain is never told of a local reply, so it sends
+  /// one.
+  local_reply_seen: std::cell::Cell<bool>,
+}
+
 /// Shared handle to the in-module HTTP filter.
 ///
 /// Behind an [`Rc`] so that a hook which triggers a synchronous `on_http_filter_destroy` (e.g. via
 /// `recreate_stream`) only drops Envoy's reference; the hook's own clone keeps the filter alive
 /// until it returns, preventing a use-after-free. Single-threaded, so `Rc` (not `Arc`) suffices.
 ///
-/// `Box<dyn HttpFilter>` is sized, so this `Rc` is a thin pointer and round-trips through the
-/// opaque module handle as-is, with no outer `Box`.
-type InModuleHttpFilter = Rc<Box<dyn HttpFilter<EnvoyHttpFilterImpl>>>;
+/// The block is sized, so this `Rc` is a thin pointer and round-trips through the opaque module
+/// handle as-is, with no outer `Box`.
+type InModuleHttpFilter = Rc<InModuleHttpFilterBlock>;
 
 /// Run `hook` against the in-module filter behind `filter_ptr`, catching panics.
 ///
@@ -5145,26 +5183,52 @@ type InModuleHttpFilter = Rc<Box<dyn HttpFilter<EnvoyHttpFilterImpl>>>;
 /// last, so releasing it runs the filter's `Drop`; doing that while unwinding a hook panic would be
 /// a panic during unwind, which aborts the process. Here each panic is caught and logged instead.
 ///
-/// Returns `Err(())` if the hook panicked, leaving the caller to supply a fallback value.
+/// A hook that panics and has an `action` other than [`PanicAction::LogOnly`] poisons the filter
+/// and then runs the action once, so the stream ends instead of waiting for the filter to continue
+/// it. A poisoned filter is never called again, and its hooks return `Err(())` at once with no
+/// action. A [`PanicAction::LogOnly`] hook only logs. `envoy_ptr` is only used for the action.
+///
+/// Returns `Err(())` if the hook panicked or was skipped, leaving the caller to supply a fallback
+/// value.
 ///
 /// # Safety
 ///
 /// `filter_ptr` must be a pointer previously returned by `envoy_dynamic_module_on_http_filter_new`
-/// and not yet fully released.
+/// and not yet fully released, and `envoy_ptr` the Envoy filter that owns it.
 unsafe fn with_in_module_filter<R>(
   name: &'static str,
+  envoy_ptr: abi::envoy_dynamic_module_type_
```

**File**: `source/extensions/dynamic_modules/sdk/rust/src/lib_test.rs` (modified, +642/-3)
```diff
@@ -480,6 +480,612 @@ fn test_panicking_hook_and_drop_after_reentrant_destroy_does_not_abort() {
   );
 }
 
+// Trampoline tests for a panicking in-module HTTP filter. The probe filter records each hook that
+// reaches it and panics in the one named by `PROBE_PANIC_ON`, and the stubs of `send_response` and
+// `reset_stream` record what the SDK did to the stream.
+thread_local! {
+  static PROBE_LOG: std::cell::RefCell<Vec<&'static str>> =
+    const { std::cell::RefCell::new(Vec::new()) };
+  static PROBE_PANIC_ON: std::cell::Cell<&'static str> = const { std::cell::Cell::new("") };
+  static PROBE_PTR: std::cell::Cell<abi::envoy_dynamic_module_type_http_filter_module_ptr> =
+    const { std::cell::Cell::new(std::ptr::null()) };
+  // Makes the probe's request headers hook run its request body hook first, as Envoy does when a
+  // call a hook makes re-enters the filter.
+  static PROBE_NESTED: std::cell::Cell<bool> = const { std::cell::Cell::new(false) };
+}
+
+fn probe_hit(name: &'static str) {
+  PROBE_LOG.with(|log| log.borrow_mut().push(name));
+  let panic_on = PROBE_PANIC_ON.with(std::cell::Cell::get);
+  let both_request_hooks =
+    panic_on == "both_request_hooks" && (name == "on_request_headers" || name == "on_request_body");
+  if panic_on == name || both_request_hooks {
+    panic!("probe panic in {name}");
+  }
+}
+
+struct ProbeHttpFilterConfig;
+impl<EHF: EnvoyHttpFilter> HttpFilterConfig<EHF> for ProbeHttpFilterConfig {
+  fn new_http_filter(&self, _envoy: &mut EHF) -> Box<dyn HttpFilter<EHF>> {
+    Box::new(ProbeHttpFilter)
+  }
+}
+
+struct ProbeHttpFilter;
+impl<EHF: EnvoyHttpFilter> HttpFilter<EHF> for ProbeHttpFilter {
+  fn on_request_headers(
+    &self,
+    _envoy_filter: &mut EHF,
+    _end_of_stream: bool,
+  ) -> abi::envoy_dynamic_module_type_on_http_filter_request_headers_status {
+    if PROBE_NESTED.with(|nested| nested.replace(false)) {
+      unsafe {
+        envoy_dynamic_module_on_http_filter_request_body(
+          std::ptr::null_mut(),
+          PROBE_PTR.with(std::cell::Cell::get),
+          false,
+        );
+      }
+    }
+    probe_hit("on_request_headers");
+    abi::envoy_dynamic_module_type_on_http_filter_request_headers_status::Continue
+  }
+
+  fn on_request_body(
+    &self,
+    _envoy_filter: &mut EHF,
+    _end_of_stream: bool,
+  ) -> abi::envoy_dynamic_module_type_on_http_filter_request_body_status {
+    probe_hit("on_request_body");
+    abi::envoy_dynamic_module_type_on_http_filter_request_body_status::Continue
+  }
+
+  fn on_request_trailers(
+    &self,
+    _envoy_filter: &mut EHF,
+  ) -> abi::envoy_dynamic_module_type_on_http_filter_request_trailers_status {
+    probe_hit("on_request_trailers");
+    abi::envoy_dynamic_module_type_on_http_filter_request_trailers_status::Continue
+  }
+
+  fn on_response_headers(
+    &self,
+    _envoy_filter: &mut EHF,
+    _end_of_stream: bool,
+  ) -> abi::envoy_dynamic_module_type_on_http_filter_response_headers_status {
+    probe_hit("on_response_headers");
+    abi::envoy_dynamic_module_type_on_http_filter_response_headers_status::Continue
+  }
+
+  fn on_response_body(
+    &self,
+    _envoy_filter: &mut EHF,
+    _end_of_stream: bool,
+  ) -> abi::envoy_dynamic_module_type_on_http_filter_response_body_status {
+    probe_hit("on_response_body");
+    abi::envoy_dynamic_module_type_on_http_filter_response_body_status::Continue
+  }
+
+  fn on_response_trailers(
+    &self,
+    _envoy_filter: &mut EHF,
+  ) -> abi::envoy_dynamic_module_type_on_http_filter_response_trailers_status {
+    probe_hit("on_response_trailers");
+    abi::envoy_dynamic_module_type_on_http_filter_response_trailers_status::Continue
+  }
+
+  fn on_stream_complete(&self, _envoy_filter: &mut EHF) {
+    probe_hit("on_stream_complete");
+  }
+
+  fn on_scheduled(&self, _envoy_filter: &mut EHF, _event_id: u64) {
+    probe_hit("on_scheduled");
+  }
+
+  fn on_http_callout_done(
+    &self,
+    _envoy_filter: &mut EHF,
+    _callout_id: u64,
+    _result: abi::envoy_dynamic_module_type_http_callout_result,
+    _response_headers: Option<&[(EnvoyBuffer, EnvoyBuffer)]>,
+    _response_body: Option<&[EnvoyBuffer]>,
+  ) {
+    probe_hit("on_http_callout_done");
+  }
+
+  fn on_http_stream_headers(
+    &self,
+    _envoy_filter: &mut EHF,
+    _stream_handle: u64,
+    _response_headers: &[(EnvoyBuffer, EnvoyBuffer)],
+    _end_stream: bool,
+  ) {
+    probe_hit("on_http_stream_headers");
+  }
+
+  fn on_http_stream_data(
+    &self,
+    _envoy_filter: &mut EHF,
+    _stream_handle: u64,
+    _response_data: &[EnvoyBuffer],
+    _end_stream: bool,
+  ) {
+    probe_hit("on_http_stream_data");
+  }
+
+  fn on_http_stream_trailers(
+    &self,
+    _envoy_filter: &mut EHF,
+    _stream_handle: u64,
+    _response_trailers: &[(EnvoyBuffer, EnvoyBuffer)],
+  ) {
+    probe_hit("on_http_stream_trailers");
+  }
+
+  fn on_http_stream_complete(&self, _envoy_filter: &mut EHF, _stream_handle: u64) {
+    probe_hit("on_http_stream_com
```

#### Recent Merged Pull Requests:
- **PR #49863** (2026-12-05): Fix concatenation in the multivalue header formatter (@yanavlasov)
- **PR #49861** (2026-12-05): reverse_connection: add new hosts in one priority set update per main thread pass (@agrawroh)
- **PR #49860** (2026-12-05): reverse_tunnel: count idle tunnel closes by reason (@agrawroh)
- **PR #49858** (2026-12-05): deps: Bump toolshed actions -> actions-v0.4.40 (@dependency-envoy[bot])
- **PR #49851** (2026-12-04): test/ext_proc: Fix use after free in the router retry tests (@phlax)
- **PR #49849** (2026-12-04): test/postgres: Fix flaky RequireSSL (@phlax)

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

## X. test/ext_proc: Fix use after free in the router retry tests

**RULE**:
When implementing operations in `test/extensions/filters/http/ext_proc/ext_proc_integration_test.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in envoyproxy/envoy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7438b991`: test/ext_proc: Fix use after free in the router retry tests. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `test/extensions/filters/http/ext_proc/ext_proc_integration_test.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    // Envoy half closes the stream to the processor of the first attempt, and resets it if the
    // processor has not closed it by a timeout. Close it, so that it is not reset later on, on
    // the thread of the fake upstream, while the test frees it.
    ASSERT_TRUE(processor_stream_->waitForEndStream(*dispatcher_));
    processor_stream_->finishGrpcStream(Grpc::Status::Ok);
    // The retry has its own stream to the processor. The first is kept until the end of the
    // test, as the fake upstream may still be closing it.
    FakeStreamPtr first_processor_stream = std::move(processor_stream_);
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7438b991` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
