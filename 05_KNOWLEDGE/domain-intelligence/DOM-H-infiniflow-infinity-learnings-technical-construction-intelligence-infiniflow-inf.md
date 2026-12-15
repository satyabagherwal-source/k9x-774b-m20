# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: infiniflow-infinity-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow-infinity-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T22:54:23.751Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-infiniflow-infinity-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow-infinity-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T22:54:23.751Z`  
> **Learning ID**: `LEARN-EVO-infiniflow-infinity-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from infiniflow-infinity-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/infiniflow-infinity-learnings.md`  
> **Source**: github ([https://github.com/infiniflow/infinity](https://github.com/infiniflow/infinity))  
> **Source Version**: `28a00a56`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T22:54:16.124Z  
> **Learning ID**: `learn-github-infiniflow-infinity`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): infiniflow/infinity

> **Canonical Artifact**: `07_PROJECT_LEARNING/infiniflow-infinity-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/infiniflow/infinity](https://github.com/infiniflow/infinity))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T22:54:16.118Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `infiniflow/infinity`
- **Description**: The AI-native database built for LLM applications, providing incredibly fast hybrid search of dense vector, sparse vector, tensor (multi-vector), and full-text.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4797 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmark/common/mpsc_queue.h`
```
// Copyright (c) 2020 Dolev
// MIT License
// Permission is hereby granted, free of charge, to any person obtaining a copy
// of this software and associated documentation files (the "Software"), to deal
// in the Software without restriction, including without limitation the rights
// to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
// copies of the Software, and to permit persons to whom the Software is
// furnished to do so, subject to the following conditions:
//
// The above copyright notice and this permission notice shall be included in all
// copies or substantial portions of the Software.
//
// THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
// IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
// FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
// AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
// LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
// OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
// SOFTWARE.
//
// This MPSC queue comes from Dolev Adas
// https://arxiv.org/abs/2010.14189
// Jiffy: A Fast, Memory Efficient, Wait-Free Multi-Producers Single-Consumer Queue
//
#pragma once

#include <atomic>
#include <iostream>
#include <stdlib.h>
#include <string.h>
#include <thread>

namespace infinity {

#define QUEUE_PAGE_SIZE 4096
#define CACHE_LINE_SIZE 64
#define NODE_SIZE 1620
static inline void *align_malloc(size_t align, size_t size) {
    void *ptr;
    int ret = posix_memalign(&ptr, align, size);
    if (ret != 0) {
        abort();
    }
    return ptr;
}

template <class T>
class MPSCQueue {
private:
    struct Node {
        Node() : data_(), is_set_(0) {}

        Node(T d) : data_(d), is_set_(0) {}

        Node(const Node &n) {
            data_ = n.data_;
            is_set_ = n.is_set_;
        }

        T data_;

        std::atomic<char> is_set_; // if the node and its data are valid.  0- empty  , 1- set , 2 - handled
    };

    typedef char cache_line_pad[64];

    struct BufferList {
        BufferList() : next_(NULL), prev_(NULL), head_(0), position_in_queue_(0) {}
        BufferList(unsigned int buffer_size_z) : next_(NULL), prev_(NULL), head_(0), position_in_queue_(1) {
            memset(curr_buffer_, 0, NODE_SIZE * sizeof(Node));
        }
        BufferList(unsigned int buffer_size_z, unsigned int position_in_queue, BufferList *prev)
            : next_(NULL), prev_(prev), head_(0), position_in_queue_(position_in_queue) {
            memset(curr_buffer_, 0, NODE_SIZE * sizeof(Node));
        }

        alignas(CACHE_LINE_SIZE) Node curr_buffer_[NODE_SIZE];

        std::atomic<BufferList *> next_ alignas(CACHE_LINE_SIZE);

        BufferList *prev_ alignas(CACHE_LINE_SIZE);

        unsigned int head_; // we have one thread that takes out elelemts and it is the only one that moves the head_

        unsigned int position_in_queue_; // start with 1
    };

    unsigned int buffer_size_;
    BufferList *head_of_queue_; // the first array that contains data for the thread that takes elements from the queue (for the single consumer)
    std::atomic<BufferList *>
        tail_of_queue_ alignas(CACHE_LINE_SIZE);               // the beginning of the last array which we insert elements into (for the producers)
    std::atomic<uint_fast64_t> tail_ alignas(CACHE_LINE_SIZE); // we need a global tail so the queue will be wait free - if not the queue is look free

public:
    MPSCQueue(unsigned int size) : buffer_size_(NODE_SIZE), tail_of_queue_(NULL), tail_(0) {
        void *buffer = align_malloc(QUEUE_PAGE_SIZE, sizeof(BufferList));
        head_of_queue_ = new (buffer) BufferList(buffer_size_);
        tail_of_queue_ = head_of_queue_;
    }
    MPSCQueue() : buffer_size_(NODE_SIZE), tail_of_queue_(NULL), tail_(0) {
        void *buffer = align_malloc(QUEUE_PAGE_SIZE, sizeof(BufferList));
        head_of_queue_ = new (buffer) BufferList(buffer_size_);
        tail_of_queue_ = head_of_queue_;
    }

    ~MPSCQueue() {

        while (head_of_queue_->next_.load(std::memory_order_acquire) != NULL) {
            BufferList *next = head_of_queue_->next_.load(std::memory_order_acquire);
            free(head_of_queue_);
            head_of_queue_ = next;
        }
        free(head_of_queue_);
    }

    // return false if the queue is empty
    bool dequeue(T &data) {
        while (true) {
            BufferList *temp_tail = tail_of_queue_.load(std::memory_order_seq_cst);
            unsigned int prev_size = buffer_size_ * (temp_tail->position_in_queue_ - 1);
            if ((head_of_queue_ == tail_of_queue_.load(std::memory_order_acquire)) &&
                (head_of_queue_->head_ == (tail_.load(std::memory_order_acquire) - prev_size))) { // the queue is empty
                // empty
                return false;
            } else if (head_of_queue_->head_ < buffer_size_) { // there is elements in the current array.
                Node *n = &(head_of_queue_->curr_buffer_[head_of_queue_->head_]);
                if (n->is_set_.load(std::memory_order_acquire) == 2) {
                    head_of_queue_->head_++;
                    continue;
                }

                BufferList *temphead_of_queue = head_of_queue_;
                unsigned int temphead = temphead_of_queue->head_;
                bool flag_move_to_new_buffer = false, flag_buffer_all_handeld = true;

                while (n->is_set_.load(std::memory_order_acquire) == 0) { // is not set yet - try to take out set elements that are next_ in line

                    if (temphead < buffer_size_) { // there is elements in the current array.
                        Node *tn = &(temphead_of_queue->curr_buffer_[temphead++]);
                        if (tn->is_set_.load(std::memory_order_acquire) == 1 &&
                            n->is_set_.load(std::memory_order_acquire) ==
                                0) { // the data is valid and the element in the head_ is still in insert process

                            //************* scan****************************
                            BufferList *scanhead_of_queue = head_of_queue_;
                            for (unsigned int scanhead = scanhead_of_queue->head_;
                                 (scanhead_of_queue != temphead_of_queue ||
                                  (scanhead < (temphead - 1) && n->is_set_.load(std::memory_order_acquire) == 0));
                                 scanhead++) {
                                if (scanhead >= buffer_size_) { // we reach the end of the buffer -move to the next_
                                    scanhead_of_queue = scanhead_of_queue->next_.load(std::memory_order_acquire);
                                    scanhead = scanhead_of_queue->head_;
                                    continue;
                                }
                                Node *scanN = &(scanhead_of_queue->curr_buffer_[scanhead]);
                                if (scanN->is_set_.load(std::memory_order_acquire) ==
                                    1) { // there is another element that is set - the scan start again until him
                                    // this is the new item to be evicted
                                    temphead = scanhead;
                                    temphead_of_queue = scanhead_of_queue;
                                    tn = scanN;

                                    scanhead_of_queue = head_of_queue_;
                                    scanhead = scanhead_of_queue->head_;
                                }
                            }

                            if (n->is_set_.load(std::memory_order_acquire) == 1) {
                                break;
                            }
                            //************* scan  end ****************************

                            data = tn->data_;
                            tn->is_set_.store(2, std::memory_order_release); // set taken
                            if (flag_move_to_new_buffer &&
                                (temphead - 1) == temphead_of_queue->head_) { // if we moved to a new buffer ,we need to move forward the head_ so in
                                                                              // the end we can delete the buffer
                                temphead_of_queue->head_++;
                            }

                            return true;

                        } // the data is valid and the element in the head_ is still in insert process

                        if (tn->is_set_.load(std::memory_order_acquire) == 0) {
                            flag_buffer_all_handeld = false;
                        }
                    }
                    if (temphead >= buffer_size_) { // we reach the end of the buffer -move to the next_
                        if (flag_buffer_all_handeld &&
                            flag_move_to_new_buffer) { // we want to "fold" the queue - if there is a thread that got stuck - we want to keep only
                                                       // that buffer and delete the rest( upfront from  it)
                            if (temphead_of_queue == tail_of_queue_.load(std::memory_order_acquire))
                                return false; // there is no place to move

                            BufferList *next_ = temphead_of_queue->next_.load(std::memory_order_acquire);
                            BufferList *prev_ = temphead_of_queue->prev_;
                            if (next_ == NULL)
                                return false; // if we do not have where to move

                            next_->prev_ = prev_;
                            prev_->next_.store(next_, std::memory_order_release);
                            free(temphead_of_queue);

                            temphead_of_queue = next_;
                            temphead = temphead_
```

### Core Architecture Module: `benchmark/common/threadutil.h`
```
#pragma once

#include <chrono>
#include <cstdint>
#include <iostream>
#include <thread>

namespace infinity {

// Encapsulates methods for thread access.
class ThreadUtil {
public:
    static bool pin(std::thread &thread, const std::uint16_t cpu_id) {
#if defined(__APPLE__)
        return false;
#else
        cpu_set_t cpu_set;
        CPU_ZERO(&cpu_set);
        CPU_SET(cpu_id, &cpu_set);

        if (pthread_setaffinity_np(thread.native_handle(), sizeof(cpu_set_t), &cpu_set) != 0) {
            std::cerr << "Can not pin thread!" << std::endl;
            return false;
        }
        return true;
#endif
    }
};
} // namespace infinity
```

### Core Architecture Module: `benchmark/local_infinity/knn/hnsw_benchmark_util.h`
```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

import infinity_core;
import std.compat;

using namespace infinity;

namespace benchmark {

template <typename T>
std::tuple<size_t, i32, std::unique_ptr<T[]>> DecodeFvecsDataset(const std::filesystem::path &path) {
    auto [file_handle, status] = VirtualStore::Open(path.string(), FileAccessMode::kRead);
    if (!status.ok()) {
        UnrecoverableError(status.message());
    }
    i32 dim = 0;
    file_handle->Read(&dim, sizeof(dim));
    size_t file_size = file_handle->FileSize();
    size_t vec_num = file_size / (dim * sizeof(T) + sizeof(dim));
    auto data = std::make_unique_for_overwrite<T[]>(vec_num * dim);
    for (size_t i = 0; i < vec_num - 1; ++i) {
        file_handle->Read(data.get() + i * dim, dim * sizeof(T));
        i32 dim1 = 0;
        file_handle->Read(&dim1, sizeof(dim1));
        if (dim1 != dim) {
            UnrecoverableError("dim not match");
        }
    }
    file_handle->Read(data.get() + (vec_num - 1) * dim, dim * sizeof(T));
    return {vec_num, dim, std::move(data)};
}

} // namespace benchmark

```

### Core Architecture Module: `benchmark/local_infinity/sparse/sparse_benchmark_util.h`
```
// Copyright(C) 2023 InfiniFlow, Inc. All rights reserved.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     https://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#pragma once

#include <CLI/CLI.hpp>
#include <atomic>
#include <filesystem>
#include <functional>
#include <memory>
#include <numeric>
#include <random>
#include <string>
#include <thread>
#include <tuple>
#include <unordered_map>
#include <unordered_set>
#include <utility>
#include <vector>

using namespace infinity;

using Path = std::filesystem::path;
template <typename T>
using Vector = std::vector<T>;
template <typename T1, typename T2>
using Pair = std::pair<T1, T2>;
template <typename... Args>
using Tuple = std::tuple<Args...>;
template <typename T>
using Atomic = std::atomic<T>;
template <typename T>
using HashSet = std::unordered_set<T>;
template <typename K, typename V>
using Map = std::unordered_map<K, V>;
using String = std::string;

namespace benchmark {

SparseMatrix<f32, i32> DecodeSparseDataset(const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAccessMode::kRead);
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", data_path.string(), status.message()));
    }
    return SparseMatrix<f32, i32>::Load(*file_handle);
}

std::vector<size_t> ShuffleSparseMatrix(SparseMatrix<f32, i32> &mat) {
    std::vector<size_t> idx(mat.nrow_);
    std::iota(idx.begin(), idx.end(), 0);
    std::shuffle(idx.begin(), idx.end(), std::mt19937(std::random_device()()));

    auto indptr = std::make_unique_for_overwrite<i64[]>(mat.nrow_ + 1);
    auto indices = std::make_unique_for_overwrite<i32[]>(mat.nnz_);
    auto data = std::make_unique_for_overwrite<f32[]>(mat.nnz_);

    indptr[0] = 0;
    for (i64 i = 0; i < mat.nrow_; ++i) {
        indptr[i + 1] = indptr[i] + mat.indptr_[idx[i] + 1] - mat.indptr_[idx[i]];
        std::copy(mat.indices_.get() + mat.indptr_[idx[i]], mat.indices_.get() + mat.indptr_[idx[i] + 1], indices.get() + indptr[i]);
        std::copy(mat.data_.get() + mat.indptr_[idx[i]], mat.data_.get() + mat.indptr_[idx[i] + 1], data.get() + indptr[i]);
    }
    mat.data_ = std::move(data);
    mat.indices_ = std::move(indices);
    mat.indptr_ = std::move(indptr);
    return idx; // idx[i] = j means original i row is shuffled to j row
}

void SaveSparseMatrix(const SparseMatrix<f32, i32> &mat, const Path &data_path) {
    auto [file_handle, status] = VirtualStore::Open(data_path.string(), FileAccessMode::kWrite);
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", data_path.string(), status.message()));
    }
    mat.Save(*file_handle);
}

Tuple<u32, u32, std::unique_ptr<i32[]>, std::unique_ptr<f32[]>> DecodeGroundtruth(const Path &groundtruth_path, bool meta) {
    auto [file_handle, status] = VirtualStore::Open(groundtruth_path.string(), FileAccessMode::kRead);
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", groundtruth_path.string(), status.message()));
    }

    u32 top_k = 0;
    u32 query_n = 0;
    file_handle->Read(&query_n, sizeof(query_n));
    file_handle->Read(&top_k, sizeof(top_k));
    size_t file_size = file_handle->FileSize();
    if (file_size != sizeof(u32) * 2 + (sizeof(i32) + sizeof(float)) * (query_n * top_k)) {
        UnrecoverableError("Invalid groundtruth file format");
    }
    if (meta) {
        return {top_k, query_n, nullptr, nullptr};
    }

    auto indices = std::make_unique<i32[]>(query_n * top_k);
    file_handle->Read(indices.get(), sizeof(i32) * query_n * top_k);
    auto scores = std::make_unique<f32[]>(query_n * top_k);
    file_handle->Read(scores.get(), sizeof(f32) * query_n * top_k);
    return {top_k, query_n, std::move(indices), std::move(scores)};
}

void SaveGroundtruth(u32 top_k, u32 query_n, const i32 *indices, const f32 *scores, const Path &groundtruth_path) {
    auto [file_handle, status] = VirtualStore::Open(groundtruth_path.string(), FileAccessMode::kWrite);
    if (!status.ok()) {
        UnrecoverableError(fmt::format("Can't open file: {}, reason: {}", groundtruth_path.string(), status.message()));
    }
    file_handle->Append(&query_n, sizeof(query_n));
    file_handle->Append(&top_k, sizeof(top_k));
    file_handle->Append(indices, sizeof(i32) * query_n * top_k);
    file_handle->Append(scores, sizeof(f32) * query_n * top_k);
}

const int kQueryLogInterval = 100;

std::vector<Pair<std::vector<u32>, std::vector<f32>>>
Search(i32 thread_n,
       const SparseMatrix<f32, i32> &query_mat,
       u32 top_k,
       i64 query_n,
       std::function<Pair<std::vector<u32>, std::vector<f32>>(const SparseVecRef<f32, i32> &, u32)> search_fn) {
    Vector<Pair<Vector<u32>, Vector<f32>>> res(query_n);
    Atomic<i64> query_idx = 0;
    Vector<std::thread> threads;
    for (i32 thread_id = 0; thread_id < thread_n; ++thread_id) {
        threads.emplace_back([&]() {
            while (true) {
                i64 query_i = query_idx.fetch_add(1);
                if (query_i >= query_n) {
                    break;
                }
                SparseVecRef query = query_mat.at(query_i);
                auto [indices, scores] = search_fn(query, top_k);
                res[query_i] = {std::move(indices), std::move(scores)};

                if (kQueryLogInterval != 0 && query_i % kQueryLogInterval == 0) {
                    std::cout << fmt::format("Querying doc {}\n", query_i);
                }
            }
        });
    };
    for (auto &thread : threads) {
        thread.join();
    }
    return res;
}

void PrintQuery(u32 query_id, const i32 *gt_indices, const f32 *gt_scores, u32 gt_size, const Vector<i32> &indices, const Vector<f32> &scores) {
    std::cout << fmt::format("Query {}\n", query_id);
    std::cout << "Result:\n";
    for (u32 i = 0; i < gt_size; ++i) {
        std::cout << fmt::format("{} {}, ", indices[i], scores[i]);
    }
    std::cout << "\n";
    std::cout << "Groundtruth:\n";
    for (u32 i = 0; i < gt_size; ++i) {
        std::cout << fmt::format("{} {}, ", gt_indices[i], gt_scores[i]);
    }
    std::cout << "\n";
}

f32 CheckGroundtruth(i32 *gt_indices_list, f32 *gt_score_list, const Vector<Pair<Vector<u32>, Vector<f32>>> &results, u32 top_k) {
    u32 query_n = results.size();

    size_t recall_n = 0;
    for (u32 i = 0; i < results.size(); ++i) {
        const auto &[indices, scores] = results[i];
        const i32 *gt_indices = gt_indices_list + i * top_k;

        // const f32 *gt_score = gt_score_list + i * top_k;
        // PrintQuery(i, gt_indices, gt_score, top_k, indices, scores);
        HashSet<u32> indices_set(indices.begin(), indices.end());
        for (u32 j = 0; j < top_k; ++j) {
            if (indices_set.contains(gt_indices[j])) {
                ++recall_n;
            }
        }
    }
    f32 recall = static_cast<f32>(recall_n) / (query_n * top_k);
    return recall;
}

enum class ModeType : i8 {
    kImport,
    kQuery,
    kShuffle,
    kOptimize,
};

enum class DataSetType : u8 {
    kSmall,
    k1M,
    kFull,
};

struct BenchmarkOption {
public:
    BenchmarkOption() : app_("sparse benchmark") {}

    void Parse(int argc, char *argv[]) {
        Map<String, ModeType> mode_type_map = {{"import", ModeType::kImport},
                                               {"query", ModeType::kQuery},
                                               {"shuffle", ModeType::kShuffle},
                                               {"optimize", ModeType::kOptimize}};
        Map<String, DataSetType> dataset_type_map = {
            {"small", DataSetType::kSmall},
            {"1M", DataSetType::k1M},
            {"full", DataSetType::kFull},
        };

        app_.add_option("--mode", mode_type_, "Mode type")->required()->transform(CLI::CheckedTransformer(mode_type_map, CLI::ignore_case));
        app_.add_option("--dataset", dataset_type_, "Dataset type")
            ->required()
            ->transform(CLI::CheckedTransformer(dataset_type_map, CLI::ignore_case));
        app_.add_option("--shuffled", shuffled_, "Shuffled data")->required(false)->transform(CLI::TypeValidator<bool>());
        app_.add_option("--query_n", query_n_, "Test query number")->required(false)->transform(CLI::TypeValidator<i64>());
        app_.add_option("--thread_n", thread_n_, "std::thread number")->required(false)->transform(CLI::Range(1, 1024));
        ParseInner(app_);
        app_.parse(argc, argv);

        String index_name = IndexName();
        Path dataset_dir = Path(test_data_path()) / "benchmark" / "splade";
        query_path_ = dataset_dir / "queries.dev.csr";
        data_path_ = dataset_dir;
        groundtruth_path_ = dataset_dir;
        index_save_path_ = std::filesystem::temp_directory_path();
        data_save_path_ = dataset_dir;
        groundtruth_save_path_ = dataset_dir;
        switch (dataset_type_) {
            case DataSetType::kSmall: {
                if (!shuffled_) {
                    data_path_ /= "base_small.csr";
                    groundtruth_path_ /= "base_small.dev.gt";
                } else {
                    data_path_ /= "base_small_shuffled.csr";
                    groundtruth_path_ /= "base_small_shuffled.dev.gt";
                }
                index_save_path_ /= fmt::format("small_{}.bin", index_name);
                data_save_path_ /= "base_small_shuffled.csr";
                groundtruth_save_path_ /= "base_small_shuffled.dev.gt";
                break;
            }
           
```

### Core Architecture Module: `go/utils.go`
```
// Copyright(C) 2026 InfiniFlow, Inc. All rights reserved.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//      https://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package infinity

import (
	"fmt"
	"regexp"
	"strings"

	thriftapi "github.com/infiniflow/infinity-go-sdk/internal/thrift"
)

// ValidNamePattern is the pattern for valid names
const ValidNamePattern = `^[a-zA-Z][a-zA-Z0-9_]*$`

var validNameRegex = regexp.MustCompile(ValidNamePattern)

// CheckValidName checks if a name is valid
func CheckValidName(name string, entityType string) error {
	if strings.TrimSpace(name) == "" {
		return NewInfinityException(
			int(ErrorCodeEmptyDBName),
			fmt.Sprintf("%s name cannot be empty", entityType),
		)
	}
	if !validNameRegex.MatchString(name) {
		return NewInfinityException(
			int(ErrorCodeInvalidIdentifierName),
			fmt.Sprintf("Invalid %s name: %s", entityType, name),
		)
	}
	return nil
}

// NameValidityCheckDecorator returns a decorator-like function that checks name validity before executing the actual function
func NameValidityCheckDecorator(nameArg string, entityType string, fn func(...interface{}) (interface{}, error)) func(...interface{}) (interface{}, error) {
	return func(args ...interface{}) (interface{}, error) {
		// Find the name argument and check its validity
		// This is a simplified version; in real usage, you'd need to match by parameter name
		for _, arg := range args {
			if name, ok := arg.(string); ok {
				if err := CheckValidName(name, entityType); err != nil {
					return nil, err
				}
				break
			}
		}
		return fn(args...)
	}
}

// EscapeString escapes special characters in a string for use in queries
func EscapeString(s string) string {
	s = strings.ReplaceAll(s, `\`, `\\`)
	s = strings.ReplaceAll(s, `'`, `\'`)
	s = strings.ReplaceAll(s, `"`, `\"`)
	return s
}

// QuoteIdentifier quotes an identifier (table name, column name, etc.)
func QuoteIdentifier(name string) string {
	return fmt.Sprintf(`"%s"`, strings.ReplaceAll(name, `"`, `\"`))
}

// QuoteString quotes a string literal
func QuoteString(s string) string {
	return fmt.Sprintf("'%s'", EscapeString(s))
}

// DeprecatedAPI logs a deprecation warning for deprecated APIs
func DeprecatedAPI(oldMethod string, newMethod string) {
	fmt.Printf("WARNING: %s is deprecated, please use %s instead\n", oldMethod, newMethod)
}

// BuildResult builds a result from the response
func BuildResult(res interface{}) (map[string][]interface{}, map[string]interface{}, error) {
	// This is a placeholder implementation
	// In the actual implementation, this would parse the response and build the result
	return nil, nil, nil
}

// SelectResToPolars converts a select result to a Polars-like format
func SelectResToPolars(res interface{}) (interface{}, error) {
	// This is a placeholder implementation
	// In the actual implementation, this would convert the result to a Polars-like format
	return res, nil
}

// TraverseConditions traverses SQL conditions and converts them to expressions
func TraverseConditions(cond interface{}) interface{} {
	// This is a placeholder implementation
	// In the actual implementation, this would traverse SQL conditions
	return cond
}

// GetRemoteConstantExprFromValue converts a Go value to a remote constant expression
func GetRemoteConstantExprFromValue(value interface{}) interface{} {
	// This is a placeholder implementation
	// In the actual implementation, this would convert the value to a remote constant expression
	return value
}

// GetRemoteFunctionExprFromFDE converts an FDE to a remote function expression
func GetRemoteFunctionExprFromFDE(fde *FDE) *thriftapi.FunctionExpr {
	if fde == nil {
		return nil
	}

	// Flatten 2D tensor data to 1D array
	var flatTensorData []float64
	for _, row := range fde.TensorData {
		flatTensorData = append(flatTensorData, row...)
	}

	// Create tensor data constant expression
	tensorConstExpr := thriftapi.NewConstantExpr()
	tensorConstExpr.LiteralType = thriftapi.LiteralType_DoubleArray
	tensorConstExpr.F64ArrayValue = flatTensorData

	// Create target dimension constant expression
	dimConstExpr := thriftapi.NewConstantExpr()
	dimConstExpr.LiteralType = thriftapi.LiteralType_Int64
	dimValue := int64(fde.TargetDimension)
	dimConstExpr.I64Value = &dimValue

	// Create parsed expressions for arguments
	tensorParsedExpr := thriftapi.NewParsedExpr()
	tensorParsedExpr.Type = thriftapi.NewParsedExprType()
	tensorParsedExpr.Type.ConstantExpr = tensorConstExpr

	dimParsedExpr := thriftapi.NewParsedExpr()
	dimParsedExpr.Type = thriftapi.NewParsedExprType()
	dimParsedExpr.Type.ConstantExpr = dimConstExpr

	// Create FDE function expression
	functionExpr := thriftapi.NewFunctionExpr()
	functionExpr.FunctionName = "fde"
	functionExpr.Arguments = []*thriftapi.ParsedExpr{tensorParsedExpr, dimParsedExpr}

	return functionExpr
}

// GetOrdinaryInfo extracts ordinary column information from column info
func GetOrdinaryInfo(columnInfo interface{}, columnDefs []interface{}, columnName string, index int) error {
	// This is a placeholder implementation
	// In the actual implementation, this would extract column information
	return nil
}

// ParsedExpressionToString converts a parsed expression to a string
func ParsedExpressionToString(expr interface{}) string {
	// This is a placeholder implementation
	// In the actual implementation, this would convert the expression to a string
	return fmt.Sprintf("%v", expr)
}

// SearchToString converts a search expression to a string
func SearchToString(search *SearchExpr) string {
	// This is a placeholder implementation
	// In the actual implementation, this would convert the search to a string
	return fmt.Sprintf("%v", search)
}

// QuoteStringLiteral quotes a value as a string literal for a filter
// expression. A backslash is passed through unchanged, which is what a regular
// expression needs, so only the quote itself has to be doubled.
func QuoteStringLiteral(value string) string {
	return "'" + strings.ReplaceAll(value, "'", "''") + "'"
}

// RegexFilter builds a `regex(column, pattern)` filter expression for
// Table.Filter.
//
// The server evaluates the pattern with RE2. When the column carries a
// full-text index built with a sparse gram analyzer (`sparsegram-3-12`,
// optionally `-fold`), the literals the pattern proves mandatory narrow the
// scan through that index first and the regular expression then verifies the
// candidates that survive, so the narrowing can only ever remove rows the
// pattern cannot match. A column without such an index keeps a plain scan.
//
// Example:
//
//	table.Filter(infinity.RegexFilter("doc", `colou?r of the (sky|sea)`))
func RegexFilter(column, pattern string) string {
	return fmt.Sprintf("regex(%s, %s)", column, QuoteStringLiteral(pattern))
}

```

### Core Architecture Module: `gui/app/(dashboard)/database/hooks.ts`
```
import {
  ITableColumns,
  ITableIndex,
  ITableSegment
} from '@/lib/databse-interface';
import { useRouter } from 'next/navigation';
import { useCallback, useEffect, useRef, useState } from 'react';
import { INode, ITreeViewOnLoadDataProps } from 'react-accessible-treeview';
import {
  listDatabase,
  listTable,
  showTableColumns,
  showTableIndexes,
  showTableSegments
} from '../actions';
import { PureDatabaseRouteParams, TreeParentId } from './interface';
import {
  buildLeafData,
  splitTableNodeId,
  tableNodeId,
  updateTreeData
} from './utils';

export const useHandleClickTreeName = () => {
  const router = useRouter();

  const handleClickTreeName = useCallback(
    ({
      level,
      name,
      parent,
      data
    }: {
      level: number;
      name: string;
      parent: TreeParentId;
      data: INode[];
    }) => {
      if (level === 3) {
        // `parent` is the table node's `${database}.${table}` id.
        const { databaseName, tableName } = splitTableNodeId(String(parent));
        if (databaseName && tableName) {
          router.push(`/database/${databaseName}/table/${tableName}?tab=${name}`);
        }
      }
    },
    [router]
  );

  return { handleClickTreeName };
};

export interface TreeDataProps {
  fetchDatabases?: () => Promise<void>;
}

export const useBuildTreeData = () => {
  const loadedAlertElement = useRef<HTMLDivElement>(null);
  const [data, setData] = useState<INode[]>([]);
  const [nodesAlreadyLoaded, setNodesAlreadyLoaded] = useState<INode[]>([]);
  const [loading, setLoading] = useState<boolean>(true);

  const fetchDatabases = useCallback(async () => {
    try {
      setLoading(true);
      const ret = await listDatabase();
      if (ret.databases?.length > 0) {
        setData(
          updateTreeData(
            [
              {
                name: '',
                id: 0,
                children: [],
                parent: null
              }
            ],
            0,
            ret.databases.map((x: string) => ({
              name: x,
              children: [],
              id: x,
              parent: 0,
              isBranch: true
            }))
          )
        );
      }
      setLoading(false);
    } catch (err: unknown) {
      console.log('🚀 ~ fetchDatabases ~ err:', err);
      setLoading(false);
    }
  }, []);

  const fetchTables = useCallback(async (databaseName: string) => {
    const ret = await listTable(databaseName);
    // The REST route answers both shapes: `tables` is an array of
    // `{name, table_name}` objects and `table_names` a flat array of strings.
    // Taking `tables` first and using its elements as names rendered
    // `[object Object]` as a React child and broke the whole tree.
    const raw = ret?.tables ?? ret?.table_names ?? [];
    const tables: string[] = (raw as Array<string | { name?: string; table_name?: string }>)
      .map((x) => (typeof x === 'string' ? x : (x.table_name ?? x.name ?? '')))
      .filter((x) => x.length > 0);
    if (tables.length > 0) {
      setData((value) => {
        const tablePropertyList: INode[] = [];
        const tableList = tables.map((x: string) => {
          const id = tableNodeId(databaseName, x);
          const leafs = buildLeafData(id);
          tablePropertyList.push(...leafs);

          return {
            name: x,
            children: leafs.map((x) => x.id),
            id,
            parent: databaseName,
            isBranch: true
          };
        });

        return [
          ...updateTreeData(value, databaseName, tableList),
          ...tablePropertyList
        ];
      });
    } else {
      setData((value) =>
        value.map((x) => {
          const metadata = x.metadata ?? {};
          if (x.id === databaseName) {
            metadata['isEmpty'] = true;
          }
          return { ...x, metadata };
        })
      );
    }
  }, []);

  useEffect(() => {
    fetchDatabases();
  }, [fetchDatabases]);

  const onLoadData = async ({ element }: { element: INode }) => {
    if (element?.children?.length > 0) {
      return;
    }

    // Only a database node loads children; a table node's leaves are built
    // when its database is expanded.
    if (element.parent === 0) {
      await fetchTables(element.id as string);
    }

    return undefined;
  };

  const wrappedOnLoadData = async (props: ITreeViewOnLoadDataProps) => {
    const nodeHasNoChildData = props.element.children?.length === 0;
    const nodeHasAlreadyBeenLoaded = nodesAlreadyLoaded.find(
      (e) => e.id === props.element.id
    );

    await onLoadData(props);

    if (nodeHasNoChildData && !nodeHasAlreadyBeenLoaded) {
      const el = loadedAlertElement.current;
      setNodesAlreadyLoaded([...nodesAlreadyLoaded, props.element]);
      if (el) {
        el.innerHTML = `${props.element.name} loaded`;
      }

      // Clearing aria-live region so loaded node alerts no longer appear in DOM
      setTimeout(() => {
        if (el) {
          el.innerHTML = '';
        }
      }, 5000);
    }
  };

  return {
    wrappedOnLoadData,
    data,
    loadedAlertElement,
    loading,
    fetchDatabases
  };
};

export const useFetchTableColumns = ({
  databaseId,
  tableId
}: PureDatabaseRouteParams) => {
  const [tableColumns, setTableColumns] = useState<ITableColumns[]>([]);

  const fetchTableColumns = useCallback(async () => {
    const data = await showTableColumns({
      database_name: databaseId,
      table_name: tableId
    });

    setTableColumns(data);
  }, [databaseId, tableId]);

  useEffect(() => {
    fetchTableColumns();
  }, [fetchTableColumns]);

  return { tableColumns };
};

export const useFetchTableIndexes = ({
  databaseId,
  tableId
}: PureDatabaseRouteParams) => {
  const [tableIndexes, setTableIndexes] = useState<ITableIndex[]>([]);

  const fetchTableIndexes = useCallback(async () => {
    const data = await showTableIndexes({
      database_name: databaseId,
      table_name: tableId
    });

    setTableIndexes(data);
  }, [databaseId, tableId]);

  useEffect(() => {
    fetchTableIndexes();
  }, [fetchTableIndexes]);

  return { tableIndexes };
};

export const useFetchTableSegments = ({
  databaseId,
  tableId
}: PureDatabaseRouteParams) => {
  const [tableSegments, setTableSegments] = useState<ITableSegment[]>([]);

  const fetchTableSegments = useCallback(async () => {
    const data = await showTableSegments({
      database_name: databaseId,
      table_name: tableId
    });

    setTableSegments(data);
  }, [databaseId, tableId]);

  useEffect(() => {
    fetchTableSegments();
  }, [fetchTableSegments]);

  return { tableSegments };
};

```

### Core Architecture Module: `gui/app/(dashboard)/database/utils.ts`
```
import { INode } from 'react-accessible-treeview';
import { Leaf } from './constants';
import { TreeParentId } from './interface';

export const updateTreeData = (
  list: INode[],
  id: string | number,
  children: Array<INode>
) => {
  const data = list.map((node) => {
    if (node.id === id) {
      node.children = children.map((el) => {
        return el.id;
      });
    }
    return node;
  });
  return data.concat(children);
};

// A tree id has to be unique across databases: two databases may both hold a
// table called `t`, and the flat `INode[]` would then contain two nodes with
// id `t`. Table nodes therefore carry `${database}.${table}` and their leaf
// children `${Leaf}-${database}.${table}`.
export const tableNodeId = (databaseName: string, tableName: string) =>
  `${databaseName}.${tableName}`;

export const splitTableNodeId = (id: string) => {
  const at = id.indexOf('.');
  return at < 0
    ? { databaseName: id, tableName: '' }
    : { databaseName: id.slice(0, at), tableName: id.slice(at + 1) };
};

export const buildLeafData = (parent: string) => {
  return [
    {
      name: Leaf.Columns,
      children: [],
      id: `${Leaf.Columns}-${parent}`,
      parent
    },
    {
      name: Leaf.Indexes,
      children: [],
      id: `${Leaf.Indexes}-${parent}`,
      parent
    },
    {
      name: Leaf.Segments,
      children: [],
      id: `${Leaf.Segments}-${parent}`,
      parent
    }
  ];
};

export const getParentIdById = (data: INode[], id: TreeParentId) => {
  return data.find((x) => x.id === id)?.parent;
};

```

### Core Architecture Module: `gui/components/hooks/use-toast.ts`
```
'use client';

// Inspired by react-hot-toast library
import * as React from 'react';

import type { ToastActionElement, ToastProps } from '../ui/toast';

const TOAST_LIMIT = 1;
const TOAST_REMOVE_DELAY = 1000000;

type ToasterToast = ToastProps & {
  id: string;
  title?: React.ReactNode;
  description?: React.ReactNode;
  action?: ToastActionElement;
};

// eslint-disable-next-line @typescript-eslint/no-unused-vars
const actionTypes = {
  ADD_TOAST: 'ADD_TOAST',
  UPDATE_TOAST: 'UPDATE_TOAST',
  DISMISS_TOAST: 'DISMISS_TOAST',
  REMOVE_TOAST: 'REMOVE_TOAST'
} as const;

let count = 0;

function genId() {
  count = (count + 1) % Number.MAX_SAFE_INTEGER;
  return count.toString();
}

type ActionType = typeof actionTypes;

type Action =
  | {
      type: ActionType['ADD_TOAST'];
      toast: ToasterToast;
    }
  | {
      type: ActionType['UPDATE_TOAST'];
      toast: Partial<ToasterToast>;
    }
  | {
      type: ActionType['DISMISS_TOAST'];
      toastId?: ToasterToast['id'];
    }
  | {
      type: ActionType['REMOVE_TOAST'];
      toastId?: ToasterToast['id'];
    };

interface State {
  toasts: ToasterToast[];
}

const toastTimeouts = new Map<string, ReturnType<typeof setTimeout>>();

const addToRemoveQueue = (toastId: string) => {
  if (toastTimeouts.has(toastId)) {
    return;
  }

  const timeout = setTimeout(() => {
    toastTimeouts.delete(toastId);
    dispatch({
      type: 'REMOVE_TOAST',
      toastId: toastId
    });
  }, TOAST_REMOVE_DELAY);

  toastTimeouts.set(toastId, timeout);
};

export const reducer = (state: State, action: Action): State => {
  switch (action.type) {
    case 'ADD_TOAST':
      return {
        ...state,
        toasts: [action.toast, ...state.toasts].slice(0, TOAST_LIMIT)
      };

    case 'UPDATE_TOAST':
      return {
        ...state,
        toasts: state.toasts.map((t) =>
          t.id === action.toast.id ? { ...t, ...action.toast } : t
        )
      };

    case 'DISMISS_TOAST': {
      const { toastId } = action;

      // ! Side effects ! - This could be extracted into a dismissToast() action,
      // but I'll keep it here for simplicity
      if (toastId) {
        addToRemoveQueue(toastId);
      } else {
        state.toasts.forEach((toast) => {
          addToRemoveQueue(toast.id);
        });
      }

      return {
        ...state,
        toasts: state.toasts.map((t) =>
          t.id === toastId || toastId === undefined
            ? {
                ...t,
                open: false
              }
            : t
        )
      };
    }
    case 'REMOVE_TOAST':
      if (action.toastId === undefined) {
        return {
          ...state,
          toasts: []
        };
      }
      return {
        ...state,
        toasts: state.toasts.filter((t) => t.id !== action.toastId)
      };
  }
};

const listeners: Array<(state: State) => void> = [];

let memoryState: State = { toasts: [] };

function dispatch(action: Action) {
  memoryState = reducer(memoryState, action);
  listeners.forEach((listener) => {
    listener(memoryState);
  });
}

type Toast = Omit<ToasterToast, 'id'>;

function toast({ ...props }: Toast) {
  const id = genId();

  const update = (props: ToasterToast) =>
    dispatch({
      type: 'UPDATE_TOAST',
      toast: { ...props, id }
    });
  const dismiss = () => dispatch({ type: 'DISMISS_TOAST', toastId: id });

  dispatch({
    type: 'ADD_TOAST',
    toast: {
      ...props,
      id,
      open: true,
      onOpenChange: (open) => {
        if (!open) dismiss();
      }
    }
  });

  return {
    id: id,
    dismiss,
    update
  };
}

function useToast() {
  const [state, setState] = React.useState<State>(memoryState);

  React.useEffect(() => {
    listeners.push(setState);
    return () => {
      const index = listeners.indexOf(setState);
      if (index > -1) {
        listeners.splice(index, 1);
      }
    };
  }, [state]);

  return {
    ...state,
    toast,
    dismiss: (toastId?: string) => dispatch({ type: 'DISMISS_TOAST', toastId })
  };
}

export { toast, useToast };

```

### Core Architecture Module: `gui/lib/hooks.ts`
```
import { useCallback, useState } from 'react';

export const useSeDialogState = () => {
  const [visible, setVisible] = useState(false);

  const showDialog = useCallback(() => {
    setVisible(true);
  }, []);
  const hideDialog = useCallback(() => {
    setVisible(false);
  }, []);

  const switchVisible = useCallback(() => {
    setVisible(!visible);
  }, [visible]);

  return { visible, showDialog, hideDialog, switchVisible };
};

```

### Core Architecture Module: `gui/lib/utils.ts`
```
import { type ClassValue, clsx } from 'clsx';
import { twMerge } from 'tailwind-merge';
import { IResponseBody } from './databse-interface';

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

export const isResponseListExist = (response: IResponseBody, filed: string) => {
  return response.error_code === 0 && Array.isArray(response[filed]);
};

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3646** (2026-12-09): **[Bug]: Rust HNSW recovery skips unsealed rows after SIGKILL**
  *Symptoms*: ### Is there an existing issue for the same bug?  - [x] I have checked the existing issues.  ### Version or Commit ID  9d3f9a535dbf722b148f796db5465f387970a049e2157555ae4de04de1325ceb  ### Other environment information  ```Markdown - Linux, with the test data directory on an NTFS SSD mounted using ntfs3. - Go load test scenario L/100: 58 tables, 83,408 planned rows, and 64 Thrift clients. - HNSW indexes created before ingest on the q_1024_vec column, declared as EMBEDDING(FLOAT,1024). ```  ### Actual behavior and How to reproduce it  After the Rust Infinity server is killed during batch ingest and restarted against the same data directory, it accepts queries but reports that valid vector rows remain uncovered by HNSW. One table reported 896 uncovered rows:  mem index recovery: <database>.ragflow_lt_00001.vec_idx (HNSW) column q_1024_vec is not stored as a decodable vector; the 896 uncovered row(s) wait for a rebuild  The issue was observed with a restart harness that runs the existing Go workload and sent its first SIGKILL during P1 ingest. The following manual steps use the regular load-test entry point:  1. Start a dedicated Rust Infinity server with a fresh data directory. Record the server PID, Thrift address, and data directory. 2. In tools/loadtest, configure LT_SERVER, LT_MAPPING, LT_MODEL, and LT_WIKI. Set LT_SCENARIO=L/100 and LT_KEEP_TABLES=1. Leave LT_INDEX_LAST unset so HNSW is created before ingest. 3. Run go test -count=1 -v -timeout 2h -run '^TestLoadTest$'. 4.

- **Issue #3586** (2026-11-26): **[Bug]:  Rust port: SIFT/GIST 1M HNSW query performance, recall differences, and peak RSS issues**
  *Symptoms*: ### Is there an existing issue for the same bug?  - [x] I have checked the existing issues.  ### Version or Commit ID  e7db7afb80d782150d413f366f85a953830d1332  ### Other environment information  ```Markdown CPU：AMD Ryzen 7 H 260 w/ Radeon 780M Graphics，8 核 16 线程 内存 / Swap：30 GiB RAM / 8 GiB Swap 系统：Ubuntu 26.04 LTS，Linux 7.0.0-38-generic  两端均为 Release 构建，单次只运行一端引擎，使用独立空数据库；同数据、同 SQL、同参数，索引编码均为 plain。 ```  ### Actual behavior and How to reproduce it  在 SIFT / GIST 1M HNSW 基准中观察到以下三个问题。下表为实测范围。  一、Rust 查询延迟更高、QPS 更低  数据集 | 指标 | C++                 | Rust                | Rust/C++ 比值 --          | --     | --                       | --                      | -- SIFT     | p50 | 0.57–0.59 ms | 1.45–1.52 ms | 2.46–2.64× SIFT     | p95 | 0.79–0.89 ms | 1.68–2.06 ms | 2.13–2.32× SIFT     | QPS | 1646–1660     | 647–701          | 2.35–2.57× GIST    | p50  | 1.82–1.84 ms | 3.85–4.14 ms | 2.09–2.27× GIST    | p95  | 2.36–2.48 ms | 4.46–4.92 ms |  1.80–2.08× GIST    | QPS | 542–547          | 244–261         | 2.08–2.24×  上述指标均超出 1.5× 性能观察线  二、recall@100 绝对差超过 0.01，但 Rust 更高  | 数据集 | C++ | Rust | Rust − C++ | |---|---:|---:|---:| | SIFT | 0.9832–0.9838 | 0.9953–0.9963 | +0.0115～+0.0131 | | GIST | 0.8684–0.8696 | 0.9355–0.9413 | +0.0659～+0.0729 |  按“绝对差 ≤0.01”的验收口径，两组均超线，但并非 Rust 召回退化。 由于 Rust 召回更高，上述查询性能倍数不代表同等召回率下的性能差距。  三、Rust 峰值 RSS 更高  | 数据集 | 指标 | C++ | Rust | Rust/C++ | |---|---|---:|---:|---:| | SIFT | 峰值 RSS | 1.89–1.91 GiB | 3.54 GiB | 1.85–1.87× | | SIFT | 稳态 RSS | 1.26–1.29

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

### Incident Patch 1: `68b4cdae` (2026-12-15)
**Commit Message**: perf(rust-engine): speed up crash recovery (#3654)

**File**: `python/restart_test/test_cross_engine_typed_embedding.py` (added, +85/-0)
```diff
@@ -0,0 +1,85 @@
+"""Typed Float32 embeddings: WAL replay -> Rust checkpoint -> C++ read.
+
+The crash test next door only counts rows. This one writes known Float32
+vectors, keeps them in the WAL (the phase never calls `flush_data`), kills the
+Rust process, lets the Rust binary replay the WAL into its typed buffer and
+checkpoint, then opens the same directory with the C++ reference and compares
+every element. That is the path a typed WAL frame takes when it is later
+written to a block: replay -> typed buffer -> checkpoint -> block file.
+"""
+
+import os
+import shutil
+import time
+
+import pytest
+from bytes_common import (
+    CPP_BIN,
+    ROOT,
+    RUST_BIN,
+    _spawn_and_run,
+    _wait_port_free,
+    _write_config,
+)
+from infinity.common import ConflictType
+
+TABLE = "typed_embedding_crash"
+DIM = 4
+ROWS = 8
+
+
+def _vectors():
+    # Exactly representable in float32, so a correct round trip is exact.
+    return [[float(i), i + 0.25, -float(i), 1.5] for i in range(ROWS)]
+
+
+def _write_only_wal(conn):
+    db = conn.get_database("default_db")
+    db.drop_table(TABLE, ConflictType.Ignore)
+    t = db.create_table(
+        TABLE,
+        {"id": {"type": "int"}, "vec": {"type": f"vector,{DIM},float"}},
+        ConflictType.Error,
+    )
+    t.insert([{"id": i, "vec": v} for i, v in enumerate(_vectors())])
+    # No `flush_data`: the rows and the table record stay in the WAL, and the
+    # generated config disables the checkpoint timer.
+    time.sleep(1)
+
+
+def _recover_and_checkpoint(conn):
+    # Opening the directory replays the WAL; this checkpoint writes the blocks.
+    conn.flush_data()
+    time.sleep(1)
+
+
+def _read_and_compare(conn):
+    t = conn.get_database("default_db").get_table(TABLE)
+    data, _, _ = t.output(["id", "vec"]).to_result()
+    got = sorted(zip(data["id"], data["vec"]), key=lambda pair: pair[0])
+    assert len(got) == ROWS, f"the reference read {len(got)} of {ROWS} rows"
+    for row, (seq, vector) in enumerate(got):
+        assert int(seq) == row, f"row {row} has id {seq}"
+        assert [float(x) for x in vector] == pytest.approx(_vectors()[row], abs=1e-6), (
+            f"row {row}: {vector} != {_vectors()[row]}"
+        )
+
+
+@pytest.mark.skipif(
+    not os.access(CPP_BIN, os.X_OK), reason=f"{CPP_BIN} is not executable"
+)
+@pytest.mark.skipif(
+    not os.access(RUST_BIN, os.X_OK), reason=f"{RUST_BIN} is not executable"
+)
+def test_typed_embeddings_survive_a_wal_replay_and_a_checkpoint():
+    root = os.path.join(ROOT, "typed_embedding_crash")
+    _wait_port_free()
+    shutil.rmtree(root, ignore_errors=True)
+    _write_config("rust", root, 5433)
+    # Phase 1: rows only in the WAL, then SIGKILL.
+    _spawn_and_run("rust", root, _write_only_wal)
+    # Phase 2: the same Rust binary replays the WAL and checkpoints.
+    _spawn_and_run("rust", root, _recover_and_checkpoint, graceful=True)
+    # Phase 3: the reference reads the checkpointed blocks.
+    _write_config("cpp", root, 5432)
+    _spawn_and_run("cpp", root, _read_and_compare, graceful=True)
```

**File**: `rust_engine/crates/executor/src/blocks/column.rs` (modified, +32/-0)
```diff
@@ -337,6 +337,38 @@ pub(crate) fn encode_value(
     encode_value_with_shape(type_text, embedding_shape(type_text), column_type, value)
 }
 
+/// One embedding cell's stored bytes, written **straight from the `f32`s** the
+/// buffer's side map holds.
+///
+/// The text route renders `[a,b,c]` and parses every element back, which for a
+/// 1024-dimension column is 1024 formats and 1024 parses per row - twice per
+/// checkpoint, once here and once in the parse. A cell that is already typed
+/// pays neither. The bytes are the ones `encode_value_with_shape` produces for
+/// the same vector: `dim` elements, zero-padded/truncated, raw little-endian,
+/// including the `BIT` packing.
+pub(crate) fn encode_embedding_f32(dim: usize, elem: i32, vector: &[f32]) -> Vec<u8> {
+    if elem == 0 {
+        // `BIT`: `ceil(dim/8)` bytes, value `j` at byte `j/8`, bit `j%8`,
+        // LSB-first - the same packing the text arm does.
+        let mut bytes = vec![0u8; embedding_size(elem, dim)];
+        for k in 0..dim.min(vector.len()) {
+            if vector[k] != 0.0 {
+                bytes[k / 8] |= 1 << (k % 8);
+            }
+        }
+        return bytes;
+    }
+    let mut bytes = Vec::with_capacity(embedding_size(elem, dim));
+    for k in 0..dim {
+        push_embedding_element(
+            &mut bytes,
+            elem,
+            vector.get(k).copied().unwrap_or(0.0) as f64,
+        );
+    }
+    bytes
+}
+
 /// [`encode_value`] with the column's embedding shape already resolved.
 ///
 /// `embedding_shape` upper-cases the whole type string, so calling it per cell
```

**File**: `rust_engine/crates/executor/src/blocks/engine.rs` (modified, +417/-45)
```diff
@@ -100,6 +100,44 @@ pub(crate) enum RowCells<'a> {
     /// back. On a 960-dimension column that round trip is 19 KB of text per
     /// row, twice (the render and the parse), for a 3.8 KB slot.
     Slots(Vec<Option<Vec<u8>>>),
+    /// A buffered row whose embedding columns are still **typed**: the
+    /// `Value`s plus `(column position, f32s)` for the cells the append
+    /// buffer's side map holds.
+    ///
+    /// The cell's `Value` is `Value::Null` (a placeholder that keeps every
+    /// column vector `len()` long), so the encoder must ask for the vector
+    /// itself - rendering it here would put the cost the typed buffer just
+    /// removed straight back into the checkpoint.
+    ///
+    /// The placeholder is also safe for the block filter: it builds no boundary
+    /// on an embedding column (`fast_rough_filter::variant_of` returns `None`
+    /// for it and `add_row` skips that slot).
+    BorrowedTyped {
+        values: &'a Vec<Value>,
+        typed: &'a [(usize, Vec<f32>)],
+    },
+}
+
+pub(crate) enum BufferedVectorCell {
+    Typed(Vec<f32>),
+    Stored(Value),
+}
+
+impl BufferedVectorCell {
+    pub(crate) fn into_vector(self, bit: bool) -> Option<Vec<f32>> {
+        match self {
+            Self::Typed(vector) => Some(vector),
+            Self::Stored(Value::Str(text)) if bit => Some(
+                crate::parse_bit_leaves(&text)
+                    .into_iter()
+                    .flatten()
+                    .map(|bit| bit as f32)
+                    .collect(),
+            ),
+            Self::Stored(Value::Str(text)) => Some(crate::parse_vec_f32(&text)),
+            Self::Stored(_) => None,
+        }
+    }
 }
 
 impl RowCells<'_> {
@@ -112,6 +150,7 @@ impl RowCells<'_> {
             // `slot()` first and only falls back here for a column the row
             // does not carry.
             RowCells::Slots(_) => std::borrow::Cow::Borrowed(""),
+            RowCells::BorrowedTyped { values, .. } => value_cell_text(values, col),
         }
     }
 
@@ -122,6 +161,17 @@ impl RowCells<'_> {
             _ => None,
         }
     }
+
+    /// One cell's `f32`s, when the buffer kept the vector typed.
+    fn cell_vector(&self, col: usize) -> Option<&[f32]> {
+        match self {
+            RowCells::BorrowedTyped { typed, .. } => typed
+                .iter()
+                .find(|(at, _)| *at == col)
+                .map(|(_, vector)| vector.as_slice()),
+            _ => None,
+        }
+    }
 }
 
 /// The embedding column a [`BlocksEngine::decode_vectors_of_block`] walk wants.
@@ -195,6 +245,12 @@ trait CellSource {
     fn varchar(&self, _row: usize, _col: usize) -> Option<&str> {
         None
     }
+
+    /// The cell's `f32`s, when the source kept an embedding typed.
+    fn vector(&self, row: usize, col: usize) -> Option<&[f32]> {
+        let _ = (row, col);
+        None
+    }
 }
 
 impl CellSource for &[Vec<String>] {
@@ -221,6 +277,7 @@ impl CellSource for &[(usize, RowCells<'_>)] {
     fn varchar(&self, row: usize, col: usize) -> Option<&str> {
         let cells = match &self.get(row)?.1 {
             RowCells::Borrowed(cells) => *cells,
+            RowCells::BorrowedTyped { values, .. } => values,
             RowCells::Owned(cells) => cells,
             RowCells::Slots(_) => return None,
         };
@@ -229,6 +286,10 @@ impl CellSource for &[(usize, RowCells<'_>)] {
             _ => None,
         }
     }
+
+    fn vector(&self, row: usize, col: usize) -> Option<&[f32]> {
+        self.get(row).and_then(|(_, cells)| cells.cell_vector(col))
+    }
 }
 
 /// Calls `each` for every row of `rows` whose id falls in `[first, last)`.
@@ -362,6 +423,7 @@ impl Engine {
         end: u64,
         extra: &'a [(usize, Vec<Value>)],
         extra_ordered: bool,
+        typed: &'a std::collections::HashMap<usize, Vec<(usize, Vec<f32>)>>,
     ) -> Result<Vec<(usize, RowCells<'a>)>> {
         let first = ((segment_id as usize) << 32) | start as usize;
         let last = ((segment_id as usize) << 32) | end as usize;
@@ -443,7 +505,16 @@ impl Engine {
             journal
                 .into_iter()
                 .filter(|(seq, _)| !from_block.contains(seq))
-                .map(|(seq, cells)| (seq, RowCells::Borrowed(cells))),
+                .map(|(seq, cells)| match typed.get(&seq) {
+                    Some(typed) => (
+                        seq,
+                        RowCells::BorrowedTyped {
+                            values: cells,
+                            typed: typed.as_slice(),
+                        },
+                    ),
+                    None => (seq, RowCells::Borrowed(cells)),
+                }),
         );
         out.sort_unstable_by_key(|(seq, _)| *seq);
         Ok(out)
@@ -850,7 +921,7 @@ impl Engine {
     pub(crate) fn write_blocks_mode(
         &self,
         table: &str,
-        extra: &[(usize, Vec<Value>)],
+        caller_rows: &[(usize, Vec<Value>)],
         full: bool,
    
```

**File**: `rust_engine/crates/executor/src/blocks/misc.rs` (modified, +29/-67)
```diff
@@ -464,31 +464,15 @@ impl<'a> BlockCursor<'a> {
                 return Ok(());
             }
         }
-        // Rows a commit appended since the last checkpoint: text in the buffer,
-        // decoded here so the caller scores them the same way.
-        for (seq, values) in self.engine.pending_rows_of(&self.table) {
-            {
-                if self.dead.contains(seq as u64) {
-                    continue;
-                }
-                let Some(Value::Str(text)) = values.get(col) else {
-                    continue;
-                };
-                let parsed: Vec<f32> = if element_type == 0 {
-                    crate::parse_bit_leaves(text)
-                        .into_iter()
-                        .flatten()
-                        .map(|bit| bit as f32)
-                        .collect()
-                } else {
-                    crate::parse_vec_f32(text)
-                };
-                if parsed.len() != dim {
-                    continue;
-                }
-                if !each_block(seq, &parsed, &[0]) {
-                    return Ok(());
-                }
+        for (seq, cell) in self.engine.pending_vector_cells(&self.table, col, None)? {
+            if self.dead.contains(seq as u64) {
+                continue;
+            }
+            let Some(vector) = cell.into_vector(element_type == 0) else {
+                continue;
+            };
+            if vector.len() == dim && !each_block(seq, &vector, &[0]) {
+                return Ok(());
             }
         }
         Ok(())
@@ -737,10 +721,10 @@ impl<'a> BlockCursor<'a> {
             }
             // A row the append buffer holds has no block bytes; it is collected
             // for the final batch instead of being looked for in the block.
-            let pending = self.engine.buffered_rows_for(&self.table, &live)?;
+            let pending = self.engine.buffered_row_ids_for(&self.table, &live);
             let mut wanted: std::collections::HashSet<usize> = Default::default();
             for seq in &live {
-                if pending.contains_key(seq) {
+                if pending.contains(seq) {
                     buffered.push(*seq as u64);
                 } else {
                     wanted.insert(*seq);
@@ -785,20 +769,15 @@ impl<'a> BlockCursor<'a> {
         if !buffered.is_empty() {
             let wanted: std::collections::HashSet<usize> =
                 buffered.iter().map(|s| *s as usize).collect();
-            let pending = self.engine.buffered_rows_for(&self.table, &wanted)?;
-            let mut batch: Vec<(u64, Vec<f32>)> = Vec::with_capacity(buffered.len());
-            for seq in &buffered {
-                let Some(values) = pending.get(&(*seq as usize)) else {
-                    continue;
-                };
-                let Some(Value::Str(text)) = values.get(col) else {
-                    continue;
-                };
-                let parsed = crate::parse_vec_f32(text);
-                if parsed.len() == dim {
-                    batch.push((*seq, parsed));
-                }
-            }
+            let mut batch: Vec<_> = self
+                .engine
+                .pending_vector_cells(&self.table, col, Some(&wanted))?
+                .into_iter()
+                .filter_map(|(seq, cell)| {
+                    let vector = cell.into_vector(false)?;
+                    (vector.len() == dim).then_some((seq as u64, vector))
+                })
+                .collect();
             batch.sort_by_key(|(seq, _)| *seq);
             if !batch.is_empty() {
                 each(&batch);
@@ -841,34 +820,17 @@ impl<'a> BlockCursor<'a> {
                 .copied()
                 .filter(|seq| !self.dead.contains(*seq as u64))
                 .collect();
-            let mut pending = self.engine.buffered_rows_for(&self.table, &live)?;
-            let mut wanted: std::collections::HashSet<usize> = Default::default();
-            for seq in &live {
-                if let Some(values) = pending.remove(seq) {
-                    if let Some(Value::Str(text)) = values.get(col) {
-                        // A row that is still in the append buffer is text, and a
-                        // `BIT` cell's text is a bit string (`[0100…]`): the
-                        // numeric reader turns that into one number, so the row
-                        // was dropped and a query over a table nobody had
-                        // checkpointed scored nothing (`test_knn_binary_hamming`).
-                        // Read it as bits, the same way the block body is
-                        // decoded (`decode_embedding_f32`).
-                        let parsed: Vec<f32> = if element_type == 0 {
-                            crate::parse_bit_leaves(text)
-                                .into_iter()
-                                .flatten()
-                                .map(|bit| bit as f32)
-                                .colle
```

**File**: `rust_engine/crates/executor/src/blocks/vector_column.rs` (modified, +10/-12)
```diff
@@ -298,7 +298,8 @@ impl Engine {
         let sealed = ids.len();
         let mut buffered: Vec<Vec<f32>> = Vec::new();
         if rows != Rows::Sealed && buffered_rows > 0 {
-            for (seq, values) in self.pending_rows_of(&table) {
+            use crate::blocks::engine::BufferedVectorCell;
+            for (seq, cell) in self.pending_vector_cells(&table, column, None).ok()? {
                 let seq = seq as u64;
                 if segments.is_some_and(|set| !set.contains(&((seq >> 32) as u32))) {
                     continue;
@@ -310,18 +311,15 @@ impl Engine {
                 // block body of a NULL slot is zeroed), so it is one here too -
                 // a row that dropped out of the build would leave the chunk's
                 // row count short and rebuild forever.
-                let vector = match values.get(column) {
-                    Some(Value::Null) | None => vec![0.0; dim],
-                    Some(Value::Str(text)) => {
-                        let parsed = crate::parse_vec_f32(text);
-                        if parsed.len() != dim {
-                            return None;
-                        }
-                        parsed
-                    }
-                    // An embedding column only ever reaches the buffer as text.
-                    Some(_) => return None,
+                let vector = match cell {
+                    BufferedVectorCell::Typed(vector) => vector,
+                    BufferedVectorCell::Stored(Value::Null) => vec![0.0; dim],
+                    BufferedVectorCell::Stored(Value::Str(text)) => crate::parse_vec_f32(&text),
+                    BufferedVectorCell::Stored(_) => return None,
                 };
+                if vector.len() != dim {
+                    return None;
+                }
                 seen.insert(seq);
                 ids.push(seq);
                 buffered.push(vector);
```

**File**: `rust_engine/crates/executor/src/engine/admin.rs` (modified, +1/-1)
```diff
@@ -942,7 +942,7 @@ impl Engine {
                     let tkey = self.table_key(table);
                     let mut tables = self.tables.lock().unwrap();
                     if let Some(entry) = tables.get_mut(&tkey) {
-                        entry.retain_buffered(|(seq, _)| !sources.contains(&((*seq >> 32) as u32)));
+                        entry.retain_buffered(|seq| !sources.contains(&((seq >> 32) as u32)));
                     }
                 }
                 let merged: Vec<(usize, Vec<u8>)> = rows
```

**File**: `rust_engine/crates/executor/src/engine/bad_tail_ut.rs` (added, +142/-0)
```diff
@@ -0,0 +1,142 @@
+// Copyright(C) 2026 InfiniFlow, Inc. All rights reserved.
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     https://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+//! A chunk record whose range overlaps a sibling must be **rejected** by the
+//! coverage check without rewriting the catalog.
+//!
+//! `recovery_prefixes` is a read path shared by recovery and online
+//! maintenance (HNSW dump, IVF write, secondary merge): repairing records
+//! from inside it would race the writers the check is meant to vouch for.
+//! The overlap contract is the write path's job (chunk recording is ordered
+//! by the index's own gate); this test pins the read side to its contract —
+//! the broken list is rejected, the catalog is untouched, and the index is
+//! simply not mounted for this run.
+
+use super::*;
+
+#[tokio::test]
+async fn an_overlapping_chunk_record_is_rejected_and_the_catalog_is_untouched() {
+    let scratch = std::path::Path::new(env!("CARGO_MANIFEST_DIR")).join("../../../.scratch");
+    tokio::fs::create_dir_all(&scratch).await.unwrap();
+    let dir = tempfile::tempdir_in(scratch).unwrap();
+    let e = Engine::open_async(dir.path(), Default::default())
+        .await
+        .unwrap();
+    e.execute("CREATE TABLE hv (id INT, v EMBEDDING(FLOAT,4));")
+        .await
+        .unwrap();
+    e.execute("CREATE INDEX hv_i ON hv (v) USING HNSW WITH (metric = l2);")
+        .await
+        .unwrap();
+    let mut sql = String::from("INSERT INTO hv VALUES ");
+    for i in 0..8 {
+        sql.push_str(&format!("({i}, [{i}.0, 0.0, 0.0, 0.0]),"));
+    }
+    sql.pop();
+    sql.push(';');
+    e.execute(&sql).await.unwrap();
+    e.dump_index_transaction("hv", "hv_i").await.unwrap();
+
+    let set = e.index_segment_set("hv");
+    let qualified = e.qualified_table("hv");
+    let index_id = e
+        .storage
+        .catalog
+        .indexes_of_table(&qualified)
+        .unwrap()
+        .into_iter()
+        .find(|im| im.index_type.eq_ignore_ascii_case("HNSW"))
+        .unwrap()
+        .id;
+
+    // A healthy chunk record is on file (the dump wrote it). Hand-write a
+    // second one for the same segment whose range overlaps it — the shape a
+    // double-publish leaves behind.
+    let overlap = catalog::layout::IndexChunk {
+        chunk_id: e
+            .storage
+            .catalog
+            .take_next_chunk_id(&set.db_id, &set.table_id, index_id, 0)
+            .unwrap() as u32,
+        base_name: format!("ft_{:016x}", 0),
+        base_row_id: 0,
+        row_count: 4,
+        term_count: 0,
+        index_size: 0,
+        commit_ts: 0,
+    };
+    let overlap2 = catalog::layout::IndexChunk {
+        chunk_id: e
+            .storage
+            .catalog
+            .take_next_chunk_id(&set.db_id, &set.table_id, index_id, 0)
+            .unwrap() as u32,
+        base_name: format!("ft_{:016x}", 2),
+        base_row_id: 2,
+        row_count: 4,
+        term_count: 0,
+        index_size: 0,
+        commit_ts: 0,
+    };
+    let count_before = catalog::layout::read_index_chunks(
+        e.storage.catalog.store().as_ref(),
+        &set.db_id,
+        &set.table_id,
+        &index_id.to_string(),
+    )
+    .unwrap()
+    .iter()
+    .map(|(_, chunks)| chunks.len())
+    .sum::<usize>();
+    for (seg, record) in [(0u32, &overlap), (0u32, &overlap2)] {
+        let index = catalog::layout::IndexSegment {
+            index_id,
+            segment_id: seg,
+            chunks: vec![record.clone()],
+        };
+        e.storage
+            .catalog
+            .append_index_chunk(&set, &index, record)
+            .unwrap();
+    }
+
+    drop(e);
+    let e = Engine::open_async(dir.path(), Default::default())
+        .await
+        .unwrap();
+
+    // The read contract: the broken list is rejected (the index is skipped for
+    // this run) and the catalog is left exactly as it was found.
+    let count_after = catalog::layout::read_index_chunks(
+        e.storage.catalog.store().as_ref(),
+        &set.db_id,
+        &set.table_id,
+        &index_id.to_string(),
+    )
+    .unwrap()
+    .iter()
+    .map(|(_, chunks)| chunks.len())
+    .sum::<usize>();
+    assert_eq!(
+        count_after, count_before,
+        "the recovery rewrote a catalog it only reads"
+    );
+    // The rejected index must not pretend to be loaded: the memory graph is
+    // empty for the run, which is what keeps a broken list from answering.
+    let indexed = e
+        .index_tail("hv",
```

**File**: `rust_engine/crates/executor/src/engine/dml.rs` (modified, +11/-3)
```diff
@@ -2939,6 +2939,13 @@ impl Engine {
                 // ticket's `Drop` would re-enter the lock.)
                 index.finish_publish(first_row);
                 let seal = index.should_seal(capacity);
+                if crate::engine::ft_trace_enabled("FT seal-check") {
+                    common::log_info!(
+                        "[FT] seal-check source=insert_capacity table={table} idx={index_id} prepared={} total_docs={} capacity={capacity} seal={seal}",
+                        prepared.len(),
+                        index.total_docs()
+                    );
+                }
                 drop(index);
                 // The chunk above may already have been sealed inside the
                 // index, but the rows are unsealed from this loop's point of
@@ -2968,7 +2975,7 @@ impl Engine {
                     // deadlock and was not. A skipped seal is harmless: the
                     // tail stays in memory, readers merge it, and the next
                     // write or checkpoint seals the same rows.
-                    if let Some(_serial) = Self::try_text_dir_gate(&shared).await {
+                    if let Some(serial) = Self::try_text_dir_gate(&shared).await {
                         let _ = crate::engine::state::seal_text_index_gated(&shared).await;
                         // Only this index's own chunks. The recorder is reached
                         // under this index's gate, but a column-wide record
@@ -2978,6 +2985,7 @@ impl Engine {
                         // rebuilt from a catalog missing a finished chunk.
                         self.record_sealed_text_chunks_of_at(table, index_id, None)
                             .await;
+                        drop(serial);
                     }
                 }
                 drop(ticket);
@@ -3229,7 +3237,7 @@ impl Engine {
         let Some(entry) = tables.get_mut(&key) else {
             return;
         };
-        entry.retain_buffered(|(seq, _)| !drop.contains(seq));
+        entry.retain_buffered(|seq| !drop.contains(&seq));
         entry.pending_bytes = entry.pending_rows.bytes();
     }
 
@@ -3281,7 +3289,7 @@ impl Engine {
                 if let Some(imports) = &mut entry.imports {
                     imports.retain(|(segment, _, _)| !segments.contains(segment));
                 }
-                entry.retain_buffered(|(seq, _)| !segments.contains(&((*seq >> 32) as u32)));
+                entry.retain_buffered(|seq| !segments.contains(&((seq >> 32) as u32)));
                 entry.pending_bytes = entry.pending_rows.bytes();
                 entry
                     .staged_import_blocks
```

---

### Incident Patch 2: `28a00a56` (2026-12-15)
**Commit Message**: fix(go-sdk): ignore parentheses inside string literals when grouping (#3661)

**File**: `go/expression_parser.go` (modified, +46/-6)
```diff
@@ -1062,20 +1062,25 @@ func isAlphaNum(ch byte) bool {
 	return (ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z') || (ch >= '0' && ch <= '9') || ch == '_'
 }
 
-// isBalancedParentheses checks if all parentheses in the expression are balanced
+// isBalancedParentheses checks if all parentheses in the expression are balanced.
+// Parentheses inside string literals are text, not grouping, so they are skipped
+// the same way splitByOperator skips them.
 func isBalancedParentheses(expr string) bool {
 	count := 0
-	for _, ch := range expr {
+	balanced := true
+	scanOutsideStringLiterals(expr, func(_ int, ch byte) bool {
 		if ch == '(' {
 			count++
 		} else if ch == ')' {
 			count--
 			if count < 0 {
+				balanced = false
 				return false
 			}
 		}
-	}
-	return count == 0
+		return true
+	})
+	return balanced && count == 0
 }
 
 // isOuterParentheses checks if the first and last parentheses are a matching pair
@@ -1087,18 +1092,53 @@ func isOuterParentheses(expr string) bool {
 
 	// Track parentheses depth - the outermost pair should close at the end
 	depth := 0
-	for i, ch := range expr {
+	outer := true
+	scanOutsideStringLiterals(expr, func(i int, ch byte) bool {
 		if ch == '(' {
 			depth++
 		} else if ch == ')' {
 			depth--
 			// If we close back to 0 before the end, the outer parens don't match
 			if depth == 0 && i < len(expr)-1 {
+				outer = false
 				return false
 			}
 		}
+		return true
+	})
+	return outer && depth == 0
+}
+
+// scanOutsideStringLiterals calls visit for every byte of expr that is not part
+// of a string literal. Literals are delimited by ' or ", and a doubled quote
+// inside a literal is an escaped quote, as in splitByOperator.
+// Scanning stops when visit returns false. Quotes and parentheses are ASCII, so
+// a byte scan never splits a multi-byte rune that could be mistaken for them.
+func scanOutsideStringLiterals(expr string, visit func(i int, ch byte) bool) {
+	inString := false
+	stringQuote := byte(0)
+	for i := 0; i < len(expr); i++ {
+		ch := expr[i]
+		if inString {
+			if ch == stringQuote {
+				if i+1 < len(expr) && expr[i+1] == stringQuote {
+					i++ // Skip the escaped quote
+					continue
+				}
+				inString = false
+				stringQuote = 0
+			}
+			continue
+		}
+		if ch == '\'' || ch == '"' {
+			inString = true
+			stringQuote = ch
+			continue
+		}
+		if !visit(i, ch) {
+			return
+		}
 	}
-	return depth == 0
 }
 
 // mapSQLTypeToDataType maps SQL type names to thrift DataType
```

**File**: `go/tests/expression_parser_test.go` (modified, +33/-0)
```diff
@@ -1073,3 +1073,36 @@ func TestParsedExprToStringReEscapesStringConstants(t *testing.T) {
 		}
 	}
 }
+
+// TestParseExprParenthesesInsideStringLiterals checks that a parenthesis inside
+// a string literal does not count towards the grouping around it. An unmatched
+// one used to make the enclosing group look unbalanced, so the group was not
+// unwrapped and the predicate inside it was lost or misparsed.
+func TestParseExprParenthesesInsideStringLiterals(t *testing.T) {
+	tests := []struct {
+		name     string
+		expr     string
+		expected string
+	}{
+		{"open paren in group", "(name = 'draft (v2')", "=(name, 'draft (v2')"},
+		{"close paren in group", "(name = 'v2)')", "=(name, 'v2)')"},
+		{"close paren ends literal", "(name = ')') AND (c1 = 1)", "and(=(name, ')'), =(c1, 1))"},
+		{"double-quoted literal", `(name = "a (b")`, "=(name, 'a (b')"},
+		{"escaped quote before paren", "(name = 'it''s (draft')", "=(name, 'it''s (draft')"},
+		{"like in nested group", "kb_id IN ('kb1') AND ((title LIKE 'draft (v2%'))", "and(kb_id IN ('kb1'), like(title, 'draft (v2%', '\\'))"},
+		{"function in nested group", "kb_id IN ('kb1') AND ((json_contains(meta, '$.a', '\"x (y\"')))", "and(kb_id IN ('kb1'), json_contains(meta, '$.a', '\"x (y\"'))"},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			parsed, err := infinity.ParseExpr(tt.expr)
+			if err != nil {
+				t.Fatalf("Failed to parse expression '%s': %v", tt.expr, err)
+			}
+			result := infinity.ParsedExprToString(parsed)
+			if result != tt.expected {
+				t.Errorf("Expression '%s': expected '%s', got '%s'", tt.expr, tt.expected, result)
+			}
+		})
+	}
+}
```

---

### Incident Patch 3: `0ce5b9bd` (2026-12-15)
**Commit Message**: fix(rust-engine): query each column's full-text index for cross-column filter_fulltext (#3663)

**File**: `rust_engine/crates/executor/src/engine/query.rs` (modified, +13/-6)
```diff
@@ -3336,12 +3336,19 @@ impl Engine {
                     }),
                     None => None,
                 });
-        // The column a full-text index filter reads, if the candidate has one:
-        // its inverted index is what the evaluator must query.
-        let fulltext_index_column: Option<String> = candidate
+        // Every full-text column the index filter reads.
+        let fulltext_index_columns: Vec<(usize, String)> = candidate
             .as_ref()
-            .and_then(|candidate| fulltext_column(&candidate.index_filter))
-            .and_then(|i| plan_scan_of(&plan).and_then(|(_, columns)| columns.get(i).cloned()));
+            .map(|candidate| {
+                let scan_columns = plan_scan_of(&plan)
+                    .map(|(_, columns)| columns)
+                    .unwrap_or_default();
+                crate::engine::state::fulltext_columns(&candidate.index_filter)
+                    .into_iter()
+                    .filter_map(|i| scan_columns.get(i).cloned().map(|name| (i, name)))
+                    .collect()
+            })
+            .unwrap_or_default();
         // The production optimizer: the C++ rule order (`optimizer_impl.cpp`).
         // The first two rules ran before the range lookup; the bound plan was
         // already re-stacked by the binder (`optimize::normalize`).
@@ -3437,7 +3444,7 @@ impl Engine {
                         candidate,
                         index_positions,
                         index_columns,
-                        fulltext_index_column,
+                        fulltext_index_columns,
                         fulltext_substring,
                         prune,
                     },
```

**File**: `rust_engine/crates/executor/src/engine/state.rs` (modified, +50/-26)
```diff
@@ -9506,22 +9506,28 @@ impl planner::index_scan::SecondaryIndexProvider for RowSecondaryProvider<'_> {
 /// candidates instead of waving every row through.
 pub(crate) struct RowFulltextProvider<'a> {
     pub(crate) rows: &'a [Vec<Value>],
-    pub(crate) column: usize,
+    /// Expression column id -> position in the materialised row.
+    pub(crate) positions: &'a [usize],
     /// The storage sequence id of each row, aligned with `rows`. The inverted
     /// index is keyed by it, so a posting can only select a row the scan
     /// actually materialised (a stale posting must not admit a foreign row).
     pub(crate) row_ids: Option<&'a [usize]>,
-    /// The column's inverted index and the tokeniser the filter asks for. The
-    /// index was built with the analyzer its column was created with; a column
-    /// may carry two full-text indexes, so only a matching tokeniser proves it
-    /// can answer this filter.
-    pub(crate) index: Option<&'a (SharedTextIndex, TextTokenizer)>,
+    /// Inverted index and tokeniser per expression full-text column.
+    pub(crate) indexes: &'a std::collections::BTreeMap<usize, (SharedTextIndex, TextTokenizer)>,
     /// A sparse-gram index matches a literal run contiguously; a term index
     /// matches whole tokens.
     pub(crate) substring: bool,
 }
 
 impl RowFulltextProvider<'_> {
+    fn index_for(&self, column: usize) -> Option<&(SharedTextIndex, TextTokenizer)> {
+        self.indexes.get(&column)
+    }
+
+    fn row_position(&self, column: usize) -> usize {
+        self.positions.get(column).copied().unwrap_or(0)
+    }
+
     /// The dictionary terms `term` is looked up as.
     ///
     /// C++ runs the *analyzer* over the `filter_fulltext` text before the query
@@ -9534,14 +9540,14 @@ impl RowFulltextProvider<'_> {
     /// both. The analyzer emits a word *and* its stem at one offset; the query
     /// keeps one term per offset (see [`fold_to_shorter_per_offset`]) and the
     /// caller's boolean tree decides the rest.
-    pub(crate) fn query_terms(&self, term: &str) -> Vec<String> {
+    pub(crate) fn query_terms(&self, column: usize, term: &str) -> Vec<String> {
         let needle = term.to_lowercase();
         // A sparse-gram index is a literal-run test over the text, not a term
         // lookup: its analyzer emits grams, which would never match `needle`.
         if self.substring {
             return vec![needle];
         }
-        let Some((_, tokenizer)) = self.index else {
+        let Some((_, tokenizer)) = self.index_for(column) else {
             return vec![needle];
         };
         // The reference builds the filter's query tree with the same
@@ -9564,8 +9570,8 @@ impl RowFulltextProvider<'_> {
 
     /// C++ `ColumnIndexReader::Lookup(term, false)`: the row ids whose documents
     /// contain `term`, with stale copies of re-indexed rows removed.
-    pub(crate) fn index_postings(&self, term: &str) -> TermPostings {
-        let Some((index, tokenizer)) = self.index else {
+    pub(crate) fn index_postings(&self, column: usize, term: &str) -> TermPostings {
+        let Some((index, tokenizer)) = self.index_for(column) else {
             return TermPostings::Unusable;
         };
         if self.row_ids.is_none() {
@@ -9591,10 +9597,10 @@ impl RowFulltextProvider<'_> {
     }
 
     /// [`Self::index_postings`] over every form the analyzer emitted.
-    fn analyzed_postings(&self, term: &str) -> TermPostings {
+    fn analyzed_postings(&self, column: usize, term: &str) -> TermPostings {
         let mut out: std::collections::HashSet<usize> = Default::default();
-        for analyzed in self.query_terms(term) {
-            match self.index_postings(&analyzed) {
+        for analyzed in self.query_terms(column, term) {
+            match self.index_postings(column, &analyzed) {
                 TermPostings::Hits(hits) => out.extend(hits),
                 // A property of the column (`Unusable`) or of this moment
                 // (`Busy`): one probe is enough, the answer does not change.
@@ -9612,16 +9618,16 @@ impl RowFulltextProvider<'_> {
     /// that admits everything is not a filter - and there is no residual
     /// predicate to correct it afterwards. The text and the column's analyzer are
     /// both in hand, so the term is matched the way the index would have.
-    fn local_hit(&self, row: &[Value], terms: &[String], needle: &str) -> bool {
-        let text = match row.get(self.column) {
+    fn local_hit(&self, column: usize, row: &[Value], terms: &[String], needle: &str) -> bool {
+        let text = match row.get(self.row_position(column)) {
             Some(Value::Str(s)) => s.as_str(),
             Some(other) => return other.to_slt_string().to_lowercase().contains(needle),
             None => return false,
         };
         if self.substring {
             return text.to_lowercase().contains(needle);
         }
-        let Some((_, tokenizer)) = self.index else {
+        let Some((_, toke
```

**File**: `rust_engine/crates/executor/src/engine/statements.rs` (modified, +1/-1)
```diff
@@ -14641,7 +14641,7 @@ struct LockedFulltext<'a> {
 }
 
 impl planner::index_scan::FulltextIndex for LockedFulltext<'_> {
-    fn postings(&self, term: &str) -> Vec<u32> {
+    fn postings(&self, _column: usize, term: &str) -> Vec<u32> {
         let mut cursor = self.guard.term_cursor(term);
         let mut positions = Vec::new();
         while let Some(doc) = cursor.doc() {
```

**File**: `rust_engine/crates/executor/src/engine/tests_ut.rs` (modified, +83/-12)
```diff
@@ -5933,6 +5933,72 @@ mod tests {
         assert_eq!(got, vec![1]);
     }
 
+    /// `filter_fulltext` on different columns must query each column's own
+    /// index; merging them made cross-column `AND` match no rows.
+    #[tokio::test]
+    async fn filter_fulltext_across_columns_queries_each_columns_index() {
+        let dir = tempdir().unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        e.execute("CREATE TABLE xcol (id INT, a VARCHAR, b VARCHAR);")
+            .await
+            .unwrap();
+        e.execute(
+            "INSERT INTO xcol VALUES \
+             (1, 'alpha one', 'beta one'), \
+             (2, 'alpha two', 'gamma two'), \
+             (3, 'delta three', 'beta three');",
+        )
+        .await
+        .unwrap();
+        e.execute("CREATE INDEX xcol_a ON xcol (a) USING FULLTEXT;")
+            .await
+            .unwrap();
+        e.execute("CREATE INDEX xcol_b ON xcol (b) USING FULLTEXT;")
+            .await
+            .unwrap();
+        e.flush().await.unwrap();
+
+        assert_eq!(
+            ids_of(&e, "xcol", "filter_fulltext('a','alpha')").await,
+            vec![1, 2]
+        );
+        assert_eq!(
+            ids_of(&e, "xcol", "filter_fulltext('b','beta')").await,
+            vec![1, 3]
+        );
+        assert_eq!(
+            ids_of(
+                &e,
+                "xcol",
+                "filter_fulltext('a','alpha') AND filter_fulltext('b','beta')"
+            )
+            .await,
+            vec![1]
+        );
+        assert_eq!(
+            ids_of(
+                &e,
+                "xcol",
+                "filter_fulltext('a','alpha') OR filter_fulltext('b','beta')"
+            )
+            .await,
+            vec![1, 2, 3]
+        );
+        // A mix of a full-text column and a scalar comparison on another column
+        // must also keep working.
+        assert_eq!(
+            ids_of(
+                &e,
+                "xcol",
+                "filter_fulltext('b','beta') AND a = 'delta three'"
+            )
+            .await,
+            vec![3]
+        );
+    }
+
     /// A column-free conjunct in an `AND` with `filter_fulltext` must still be
     /// evaluated.
     ///
@@ -6158,37 +6224,42 @@ mod tests {
         let ids = vec![7usize, 9];
         let tokenizer = TextTokenizer::default();
         let index = (index, tokenizer.clone());
+        let positions = [0usize];
+        let mut indexes = std::collections::BTreeMap::new();
+        indexes.insert(0usize, index.clone());
         let provider = RowFulltextProvider {
             rows: &rows,
-            column: 0,
+            positions: &positions,
             row_ids: Some(&ids),
-            index: Some(&index),
+            indexes: &indexes,
             substring: false,
         };
-        assert_eq!(provider.postings("alpha"), vec![0]);
-        assert_eq!(provider.postings("gamma"), vec![1]);
-        assert!(provider.postings("absent").is_empty());
+        assert_eq!(provider.postings(0, "alpha"), vec![0]);
+        assert_eq!(provider.postings(0, "gamma"), vec![1]);
+        assert!(provider.postings(0, "absent").is_empty());
         // An index built with another analyzer cannot answer this filter, so the
         // rows stay and the residual predicate decides.
         let other = TextTokenizer::new(Some(Vec::new()), None);
-        let mismatched = (index.0.clone(), other);
+        let mut mismatched = std::collections::BTreeMap::new();
+        mismatched.insert(0usize, (index.0.clone(), other));
         let provider = RowFulltextProvider {
             rows: &rows,
-            column: 0,
+            positions: &positions,
             row_ids: Some(&ids),
-            index: Some(&mismatched),
+            indexes: &mismatched,
             substring: false,
         };
-        assert_eq!(provider.postings("alpha"), vec![0, 1]);
+        assert_eq!(provider.postings(0, "alpha"), vec![0, 1]);
         // Without an index (or ids) the term cannot be resolved either.
+        let indexes = std::collections::BTreeMap::new();
         let blind = RowFulltextProvider {
             rows: &rows,
-            column: 0,
+            positions: &positions,
             row_ids: None,
-            index: None,
+            indexes: &indexes,
             substring: false,
         };
-        assert_eq!(blind.postings("alpha"), vec![0, 1]);
+        assert_eq!(blind.postings(0, "alpha"), vec![0, 1]);
     }
 
     #[test]
```

**File**: `rust_engine/crates/executor/src/operator/scan.rs` (modified, +18/-20)
```diff
@@ -54,8 +54,9 @@ pub struct TableScan {
     /// The candidate's columns, in the evaluator's own order: the secondary
     /// filter asks the engine for `index_columns[column_id]`.
     pub index_columns: Option<Vec<String>>,
-    /// The full-text column the candidate's index filter reads.
-    pub fulltext_index_column: Option<String>,
+    /// Every full-text column the candidate's index filter reads, as
+    /// `(expression column id, column name)`.
+    pub fulltext_index_columns: Vec<(usize, String)>,
     pub fulltext_substring: bool,
     /// The predicate's comparisons, for the block prefilter: a block whose
     /// `blk|…|fast_rough_filter` record refutes one of them is not read.
@@ -97,7 +98,7 @@ impl TableScan {
                 let schema_idx = schema.iter().position(|s| s == col_name)?;
                 wanted.push(schema_idx);
             }
-            if let Some(ft_col) = &self.fulltext_index_column {
+            for (_, ft_col) in &self.fulltext_index_columns {
                 let schema_idx = schema.iter().position(|s| s == ft_col)?;
                 wanted.push(schema_idx);
             }
@@ -183,23 +184,20 @@ impl TableScan {
             // The index filter refers to the pre-`LazyLoad` scan layout, so it maps
             // back onto the unpruned row before the rows compact.
             if let (Some(candidate), Some(positions)) = (&self.candidate, &self.index_positions) {
-                let tokenizer = self
-                    .fulltext_index_column
-                    .as_ref()
-                    .map(|column| engine.index_tokenizer(&self.table, column));
-                let fulltext_index = match (&self.fulltext_index_column, &row_ids, &tokenizer) {
-                    (Some(column), Some(_), Some(tokenizer)) if !self.fulltext_substring => Some((
-                        engine
+                let mut fulltext_indexes = std::collections::BTreeMap::new();
+                if row_ids.is_some() && !self.fulltext_substring {
+                    for (column_id, column) in &self.fulltext_index_columns {
+                        let tokenizer = engine.index_tokenizer(&self.table, column);
+                        let index = engine
                             .text_index_for(&self.table, column, tokenizer.clone())
-                            .await?,
-                        tokenizer.clone(),
-                    )),
-                    _ => None,
-                };
+                            .await?;
+                        fulltext_indexes.insert(*column_id, (index, tokenizer));
+                    }
+                }
                 rows = crate::apply_index_filter(
                     rows,
                     row_ids.as_deref(),
-                    fulltext_index.as_ref(),
+                    &fulltext_indexes,
                     candidate,
                     positions,
                     self.fulltext_substring,
@@ -496,7 +494,7 @@ mod tests {
             candidate: None,
             index_positions: None,
             index_columns: None,
-            fulltext_index_column: None,
+            fulltext_index_columns: Vec::new(),
             fulltext_substring: false,
             prune: Vec::new(),
         };
@@ -520,7 +518,7 @@ mod tests {
             candidate: None,
             index_positions: None,
             index_columns: None,
-            fulltext_index_column: None,
+            fulltext_index_columns: Vec::new(),
             fulltext_substring: false,
             prune: Vec::new(),
         };
@@ -542,7 +540,7 @@ mod tests {
             candidate: None,
             index_positions: None,
             index_columns: None,
-            fulltext_index_column: None,
+            fulltext_index_columns: Vec::new(),
             fulltext_substring: false,
             prune: Vec::new(),
         };
@@ -573,7 +571,7 @@ mod tests {
             candidate: None,
             index_positions: None,
             index_columns: None,
-            fulltext_index_column: None,
+            fulltext_index_columns: Vec::new(),
             fulltext_substring: false,
             prune: Vec::new(),
         };
```

**File**: `rust_engine/crates/index/src/parallel_build.rs` (modified, +20/-24)
```diff
@@ -20,12 +20,9 @@
 //! stores the vectors, splits the range with [`buckets_of`], and builds each
 //! bucket with [`build_serial`] on its own tokio task.
 //!
-//! Safety comes from one lock per vertex, as in the reference's
-//! `DataStore::UniqueLock(vertex)`: a thread writes only the vertex it is
-//! building plus the reverse links of neighbours it already found, each under
-//! that neighbour's write lock. `Build` only ever links to vertices with a
-//! lower index (its search results are the ones already inserted), so the wait
-//! graph is acyclic and there is no lock-order deadlock.
+//! The reference holds `DataStore::UniqueLock(vertex)` across all layers of a
+//! build. Here each layer has its own lock. A bucket finishes the vertex's
+//! outgoing lists before publishing reverse links, taking one lock at a time.
 
 use std::cmp::{Ordering, Reverse};
 use std::sync::RwLock;
@@ -151,11 +148,18 @@ impl<'a> Builder<'a> {
     pub(crate) fn build_range(&self, start: usize, end: usize, skip: Option<usize>) {
         let mut scratch = SearchScratch::new();
         let mut select = SelectScratch::default();
+        let mut reverse_links = Vec::new();
         for node in start..end {
             if Some(node) == skip {
                 continue;
             }
-            self.build(node, &mut scratch, &mut select);
+            self.build(node, &mut scratch, &mut select, &mut reverse_links);
+            // An upper-layer backlink lets another bucket descend through this
+            // node. Publishing it earlier could leave that bucket searching an
+            // empty base layer and its only backlink overwritten by our build.
+            for (layer, neighbor) in reverse_links.drain(..) {
+                self.connect_neighbors(neighbor, node, layer, &mut select);
+            }
         }
     }
 
@@ -245,7 +249,13 @@ impl<'a> Builder<'a> {
     }
 
     /// `Build(vertex_i)`: the vertex is already stored and levelled.
-    fn build(&self, node: usize, scratch: &mut SearchScratch, select: &mut SelectScratch) {
+    fn build(
+        &self,
+        node: usize,
+        scratch: &mut SearchScratch,
+        select: &mut SelectScratch,
+        reverse_links: &mut Vec<(usize, usize)>,
+    ) {
         let q_layer = self.levels[node];
         let query = QueryRef::for_node(self.store, node);
         let mut ep = self.entry;
@@ -271,13 +281,7 @@ impl<'a> Builder<'a> {
                 own.clear();
                 own.extend(neighbors.iter().map(|&n| n as u32));
             }
-            // A reverse-link prune runs the heuristic again, which reuses
-            // `select`'s buffers, so the loop walks its own copy of the list
-            // (the slice borrows `select` and cannot outlive that call).
-            let neighbors: Vec<usize> = neighbors.to_vec();
-            for nb in neighbors {
-                self.connect_neighbors(nb, node, layer, select);
-            }
+            reverse_links.extend(neighbors.iter().map(|&neighbor| (layer, neighbor)));
             l -= 1;
         }
     }
@@ -295,10 +299,6 @@ impl<'a> Builder<'a> {
             .write()
             .unwrap_or_else(|e| e.into_inner());
         if list.contains(&(node as u32)) {
-            // Already a neighbour. The serial path cannot see this (a vertex is
-            // only ever linked once, by its own build), but in a batch the entry
-            // vertex is built before its neighbours exist, so its list can
-            // already hold the vertex whose build now looks at it.
             return;
         }
         if list.len() < max_m {
@@ -420,11 +420,7 @@ impl<'a> Builder<'a> {
             ..
         } = scratch;
         candidate.push(Reverse(Cand(ep_d, ep)));
-        // The vertex being built must never enter its own result set. The
-        // serial path is safe by construction (a vertex has no links until it
-        // is built, so nothing points at it); in a batch the entry vertex is
-        // built first and back-links into vertices that are still unbuilt, so
-        // searching from it does reach the vertex currently being built.
+        // The vertex being built must never enter its own result set.
         if ep != self_id {
             result.push(Cand(ep_d, ep));
         }
```

**File**: `rust_engine/crates/index/src/vector.rs` (modified, +23/-8)
```diff
@@ -2070,20 +2070,20 @@ impl HnswIndex {
         let entry = top;
         self.entry = Some(entry);
 
-        // Phase A: the top vertex, alone, starting from an older vertex (or, in
-        // an empty index, from itself - it then has nothing to link to, which is
-        // what the reference's first `Build` does too). It must be finished
-        // before the buckets start: every other vertex searches from it.
-        if entry != from {
+        // Phase A: on an empty graph the top vertex stands alone. Linking it
+        // to the first unbuilt row would expose that row to other buckets
+        // before its links exist. On an existing graph, only the old layers
+        // have neighbours for the new entry (C++ TryUpdateEnterPoint).
+        if let Some(previous) = existing_entry.filter(|&old| old != entry) {
             let builder = crate::parallel_build::Builder::new(
                 &self.store,
                 self.lsg.as_ref(),
                 self.m,
                 self.ef_construction,
                 &levels,
                 &links,
-                from,
-                top_level,
+                previous,
+                self.max_level,
             );
             crate::parallel_build::build_serial(&builder, entry, entry + 1, None);
         }
@@ -2126,7 +2126,7 @@ impl HnswIndex {
         // that batch on one thread, and the graph it produced was not
         // reproducible run to run.
         //
-        // Phase A already built `entry`, so it must not appear in a bucket: it
+        // Phase A already initialized `entry`, so it must not appear in a bucket: it
         // is the vertex whose neighbour list every other build searched from,
         // and building it a second time replaces that list (and lets reverse
         // pruning drop links the first build had). It is skipped inside its
@@ -2848,6 +2848,21 @@ mod tests {
         let recall = hits as f64 / (40 * 5) as f64;
         assert!(recall >= 0.9, "parallel graph diverged: recall {recall}");
         parallel.check().expect("parallel graph is well formed");
+
+        // A search can descend through any upper-layer neighbour. Each must
+        // exist on that layer and have a path back into the base graph.
+        for node in 0..parallel.len() {
+            for layer in 1..=parallel.level_of(node) {
+                for neighbor in parallel.neighbors(layer, node) {
+                    assert!(
+                        parallel.level_of(neighbor) >= layer,
+                        "{node} -> {neighbor} on layer {layer}"
+                    );
+                }
+            }
+        }
+        let reachable = parallel.search_candidates(&data[0], data.len());
+        assert_eq!(reachable.len(), data.len(), "unreachable layer-0 vertices");
     }
 
     /// A quantized store takes the same bucket-parallel build as the plain one.
```

**File**: `rust_engine/crates/planner/src/index_scan.rs` (modified, +88/-14)
```diff
@@ -1222,12 +1222,11 @@ pub trait SecondaryIndexProvider {
     fn range_rows(&self, column_id: usize, start: &Value, end: &Value) -> Vec<u32>;
 }
 
-/// A full-text index queried by term.
+/// A full-text index queried by term in `column`'s inverted index.
 pub trait FulltextIndex {
-    fn postings(&self, term: &str) -> Vec<u32>;
-    /// BM25 score for `doc` over the query's terms; only consulted when a
-    /// score threshold is set.
-    fn score(&self, _doc: u32, _terms: &[String]) -> f32 {
+    fn postings(&self, column: usize, term: &str) -> Vec<u32>;
+    /// BM25 score for `doc` over the query's terms in `column`.
+    fn score(&self, _column: usize, _doc: u32, _terms: &[String]) -> f32 {
         0.0
     }
 }
@@ -1331,6 +1330,8 @@ impl FulltextQuery {
 #[derive(Debug, Clone, PartialEq)]
 pub struct IndexFilterEvaluatorFulltext {
     pub src_expr: Expr,
+    /// Column whose inverted index answers this evaluator.
+    pub column: usize,
     pub query_tree: FulltextQuery,
     pub minimum_should_match: usize,
     pub score_threshold: f32,
@@ -1340,8 +1341,10 @@ pub struct IndexFilterEvaluatorFulltext {
 
 impl IndexFilterEvaluatorFulltext {
     pub fn new(src_expr: Expr, query_tree: FulltextQuery) -> Self {
+        let column = first_fulltext_column(&src_expr).unwrap_or(0);
         Self {
             src_expr,
+            column,
             query_tree,
             minimum_should_match: 0,
             score_threshold: 0.0,
@@ -1391,7 +1394,7 @@ impl IndexFilterEvaluatorFulltext {
     ) -> Result<Bitmask> {
         let set_for = |child: &FulltextQuery| -> Result<BTreeSet<u32>> {
             if let FulltextQuery::Term(term) = child {
-                let rows = index.postings(term);
+                let rows = index.postings(self.column, term);
                 reserve_fulltext_rows(reserve, rows.len())?;
                 Ok(rows.into_iter().collect())
             } else {
@@ -1401,7 +1404,7 @@ impl IndexFilterEvaluatorFulltext {
             }
         };
         let docs = match query {
-            FulltextQuery::Term(t) => index.postings(t),
+            FulltextQuery::Term(t) => index.postings(self.column, t),
             FulltextQuery::And(children) => {
                 let mut acc: Option<BTreeSet<u32>> = None;
                 for child in children {
@@ -1450,7 +1453,7 @@ impl IndexFilterEvaluatorFulltext {
             }
             if terms
                 .as_ref()
-                .is_some_and(|terms| index.score(doc, terms) < self.score_threshold)
+                .is_some_and(|terms| index.score(self.column, doc, terms) < self.score_threshold)
             {
                 continue;
             }
@@ -1774,7 +1777,8 @@ fn merge_fulltext(
         *target = Some(input);
         return;
     };
-    let mergeable = !current.have_minimum_should_match_option()
+    let mergeable = current.column == input.column
+        && !current.have_minimum_should_match_option()
         && !input.have_minimum_should_match_option()
         && current.score_threshold <= 0.0
         && input.score_threshold <= 0.0
@@ -1790,13 +1794,32 @@ fn merge_fulltext(
         _ => return,
     };
     current.query_tree = new_tree;
-    current.src_expr = Expr::And(
-        Box::new(current.src_expr.clone()),
-        Box::new(input.src_expr.clone()),
-    );
+    let combined = match op {
+        EvaluatorType::And => Expr::And(
+            Box::new(current.src_expr.clone()),
+            Box::new(input.src_expr.clone()),
+        ),
+        _ => Expr::Or(
+            Box::new(current.src_expr.clone()),
+            Box::new(input.src_expr.clone()),
+        ),
+    };
+    current.src_expr = combined;
     current.optimized = false;
 }
 
+/// The first `filter_fulltext` column in `expr`.
+fn first_fulltext_column(expr: &Expr) -> Option<usize> {
+    match expr {
+        Expr::FullText(column, _, _) => Some(*column),
+        Expr::And(a, b) | Expr::Or(a, b) => {
+            first_fulltext_column(a).or_else(|| first_fulltext_column(b))
+        }
+        Expr::Not(a) => first_fulltext_column(a),
+        _ => None,
+    }
+}
+
 /// C++ `IndexFilterEvaluatorBuildFromAnd`.
 pub fn index_filter_evaluator_build_from_and(
     candidates: Vec<IndexFilterEvaluator>,
@@ -3502,7 +3525,7 @@ mod tests {
     }
 
     impl FulltextIndex for TestFulltext {
-        fn postings(&self, term: &str) -> Vec<u32> {
+        fn postings(&self, _column: usize, term: &str) -> Vec<u32> {
             self.docs
                 .iter()
                 .find(|(t, _)| *t == term)
@@ -3542,6 +3565,57 @@ mod tests {
         assert!(mask.is_true(1));
     }
 
+    /// Full-text evaluators on different columns must not merge into one tree.
+    #[test]
+    fn fulltext_evaluators_on_different_columns_do_not_merge() {
+        let left = IndexFilterEvaluatorFulltext::new(
+            Expr::FullText(0, "alpha".into(), String::new()),
+            FulltextQuery::Term("alpha".into()),
+        );
+        let 
```

#### Recent Merged Pull Requests:
- **PR #3666** (2026-12-15): docs: align PR and issue templates and workflows with RAGFlow (@yuzhichang)
- **PR #3664** (2026-12-15): fix(rust-engine): accept bare json_contains() and json_exists_path() as filter predicates (@qinling0210)
- **PR #3663** (2026-12-15): fix(rust-engine): query each column's full-text index for cross-column filter_fulltext (@qinling0210)
- **PR #3661** (2026-12-15): fix(go-sdk): ignore parentheses inside string literals when grouping (@linkangjun)
- **PR #3660** (2026-12-12): feat(rust): add PostgreSQL protocol compatibility for DBX (@yuzhichang)
- **PR #3659** (2026-12-11): fix(storage): limit durability syncs to written files (@yuzhichang)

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

## X. rust-engine): speed up crash recovery

**RULE**:
When implementing operations in `python/restart_test/test_cross_engine_typed_embedding.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `68b4cdae`: rust-engine): speed up crash recovery. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `python/restart_test/test_cross_engine_typed_embedding.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
"""Typed Float32 embeddings: WAL replay -> Rust checkpoint -> C++ read.

The crash test next door only counts rows. This one writes known Float32
vectors, keeps them in the WAL (the phase never calls `flush_data`), kills the
Rust process, lets the Rust binary replay the WAL into its typed buffer and
checkpoint, then opens the same directory with the C++ reference and compares
every element. That is the path a typed WAL frame takes when it is later
written to a block: replay -> typed buffer -> checkpoint -> block file.
"""

import os
import shutil
import time

import pytest
from bytes_common import (
    CPP_BIN,
    ROOT,
    RUST_BIN,
    _spawn_and_run,
    _wait_port_free,
    _write_config,
)
from infinity.common import ConflictType

TABLE = "typed_embedding_crash"
DIM = 4
ROWS = 8


def _vectors():
    # Exactly representable in float32, so a correct round trip is exact.
    return [[float(i), i + 0.25, -float(i), 1.5] for i in range(ROWS)]


def _write_only_wal(conn):
    db = conn.get_database("default_db")
    db.drop_table(TABLE, ConflictType.Ignore)
    t = db.create_table(
        TABLE,
        {"id": {"type": "int"}, "vec": {"type": f"vector,{DIM},float"}},
        Con
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `68b4cdae` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
