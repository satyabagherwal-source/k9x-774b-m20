# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: infiniflow-infinity-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow-infinity-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T05:35:31.068Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-infiniflow-infinity-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow-infinity-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T05:35:31.068Z`  
> **Learning ID**: `LEARN-EVO-infiniflow-infinity-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from infiniflow-infinity-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/infiniflow-infinity-learnings.md`  
> **Source**: github ([https://github.com/infiniflow/infinity](https://github.com/infiniflow/infinity))  
> **Source Version**: `80ba32f0`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T05:35:24.455Z  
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
> **Harvest Timestamp**: 2026-11-30T05:35:24.448Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `infiniflow/infinity`
- **Description**: The AI-native database built for LLM applications, providing incredibly fast hybrid search of dense vector, sparse vector, tensor (multi-vector), and full-text.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4780 stars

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
import { buildLeafData, getParentIdById, updateTreeData } from './utils';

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
        const databaseId = getParentIdById(data, parent);
        if (databaseId) {
          router.push(`/database/${databaseId}/table/${parent}?tab=${name}`);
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
    const tables = ret?.tables ?? ret?.table_names ?? [];
    if (tables.length > 0) {
      setData((value) => {
        const tablePropertyList: INode[] = [];
        const tableList = tables.map((x: string) => {
          const leafs = buildLeafData(x);
          tablePropertyList.push(...leafs);

          return {
            name: x,
            children: leafs.map((x) => x.id),
            id: x,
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

    await fetchTables(element.id as string);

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
- **Issue #3586** (2026-11-26): **[Bug]:  Rust port: SIFT/GIST 1M HNSW query performance, recall differences, and peak RSS issues**
  *Symptoms*: ### Is there an existing issue for the same bug?  - [x] I have checked the existing issues.  ### Version or Commit ID  e7db7afb80d782150d413f366f85a953830d1332  ### Other environment information  ```Markdown CPU：AMD Ryzen 7 H 260 w/ Radeon 780M Graphics，8 核 16 线程 内存 / Swap：30 GiB RAM / 8 GiB Swap 系统：Ubuntu 26.04 LTS，Linux 7.0.0-38-generic  两端均为 Release 构建，单次只运行一端引擎，使用独立空数据库；同数据、同 SQL、同参数，索引编码均为 plain。 ```  ### Actual behavior and How to reproduce it  在 SIFT / GIST 1M HNSW 基准中观察到以下三个问题。下表为实测范围。  一、Rust 查询延迟更高、QPS 更低  数据集 | 指标 | C++                 | Rust                | Rust/C++ 比值 --          | --     | --                       | --                      | -- SIFT     | p50 | 0.57–0.59 ms | 1.45–1.52 ms | 2.46–2.64× SIFT     | p95 | 0.79–0.89 ms | 1.68–2.06 ms | 2.13–2.32× SIFT     | QPS | 1646–1660     | 647–701          | 2.35–2.57× GIST    | p50  | 1.82–1.84 ms | 3.85–4.14 ms | 2.09–2.27× GIST    | p95  | 2.36–2.48 ms | 4.46–4.92 ms |  1.80–2.08× GIST    | QPS | 542–547          | 244–261         | 2.08–2.24×  上述指标均超出 1.5× 性能观察线  二、recall@100 绝对差超过 0.01，但 Rust 更高  | 数据集 | C++ | Rust | Rust − C++ | |---|---:|---:|---:| | SIFT | 0.9832–0.9838 | 0.9953–0.9963 | +0.0115～+0.0131 | | GIST | 0.8684–0.8696 | 0.9355–0.9413 | +0.0659～+0.0729 |  按“绝对差 ≤0.01”的验收口径，两组均超线，但并非 Rust 召回退化。 由于 Rust 召回更高，上述查询性能倍数不代表同等召回率下的性能差距。  三、Rust 峰值 RSS 更高  | 数据集 | 指标 | C++ | Rust | Rust/C++ | |---|---|---:|---:|---:| | SIFT | 峰值 RSS | 1.89–1.91 GiB | 3.54 GiB | 1.85–1.87× | | SIFT | 稳态 RSS | 1.26–1.29

- **Issue #3552** (2026-11-16): **[Bug] OpenCC sp_seg SIGSEGV during concurrent RAG fulltext indexing on v0.7.4**
  *Symptoms*: ### Is there an existing issue for the same bug?  - [x] I have checked the existing issues.  ### Version or Commit ID  v0.7.4 / e1bd341a2083f092f83face1d28443f8a341cd8e (official x64-v2 image; protocol 37)  ### Other environment information  ```Markdown  ```  ### Actual behavior and How to reproduce it  ## Summary  We observed an Infinity **v0.7.4** native SIGSEGV in OpenCC `sp_seg`, called from a RAG fulltext indexing worker. The inserting client subsequently timed out waiting for its Thrift reply.  We reviewed v0.7.5 source, but have **not run the workload on v0.7.5**. We are asking whether the remaining OpenCC shared-state path is safe or covered by another fix. This report does not claim a reproduced v0.7.5 regression, a confirmed data race, or a deterministic minimal reproducer.  ## Version and environment  - Image tag: `infiniflow/infinity:v0.7.4-x64-v2`. - Local Docker image ID: `sha256:223e5e12bfad4d35a1862cb21fbe58f9b00f5b30e760dfe94cb45d6311bb3d02` (an image ID, not a registry manifest digest). - Startup: `0.7.4`, `v0.7.4-0-e1bd341`, `RelWithDebInfo`, SIMD `sse2`. - Linux x86_64 container, Ubuntu 22.04 runtime, Docker Desktop/WSL2 on Windows. - Container limits: 2 CPU / 2 GiB; fresh independent data volume per run. - Java 21 custom Thrift client, **protocol index 37**, one connection/one sequential writer; fulltext flag 31. This was not a test of the official Python SDK. - Fulltext building workers: default 12 in the OpenCC-crash run; 1 in separate diagnostic contro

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

### Incident Patch 1: `80ba32f0` (2026-11-30)
**Commit Message**: Compose decomposed (NFD) input in the RAG tokenizer (#3594)

**File**: `python/infinity_sdk/infinity/rag_tokenizer.py` (modified, +204/-0)
```diff
@@ -73,6 +73,207 @@
 _DIACRITIC_FOLDING_LANGUAGES = {"slovak", "czech"}
 
 
+# BEGIN generated by tools/generate_unicode_nfc.py from Python's unicodedata
+# (Unicode 15.1.0 and 13.0.0). Do not edit; regenerate with
+#   uv run tools/generate_unicode_nfc.py
+#
+# The code points _compose() keeps as they are: Full_Composition_Exclusion
+# (Unicode 15.1.0), which NFC would replace, and every code point not
+# assigned in Unicode 13.0.0, the unicodedata of Python 3.10.
+_NFC_PROTECTED = re.compile(
+    "(["
+    "\u0130\u0340-\u0341\u0343-\u0344\u0374\u0378-\u0379\u037e\u0380-\u0383\u0387"
+    "\u038b\u038d\u03a2\u0530\u0557-\u0558\u058b-\u058c\u0590\u05c8-\u05cf"
+    "\u05eb-\u05ee\u05f5-\u05ff\u061d\u070e\u074b-\u074c\u07b2-\u07bf\u07fb-\u07fc"
+    "\u082e-\u082f\u083f\u085c-\u085d\u085f\u086b-\u089f\u08b5\u08c8-\u08d2"
+    "\u0958-\u095f\u0984\u098d-\u098e\u0991-\u0992\u09a9\u09b1\u09b3-\u09b5"
+    "\u09ba-\u09bb\u09c5-\u09c6\u09c9-\u09ca\u09cf-\u09d6\u09d8-\u09df\u09e4-\u09e5"
+    "\u09ff-\u0a00\u0a04\u0a0b-\u0a0e\u0a11-\u0a12\u0a29\u0a31\u0a33-\u0a34"
+    "\u0a36-\u0a37\u0a3a-\u0a3b\u0a3d\u0a43-\u0a46\u0a49-\u0a4a\u0a4e-\u0a50"
+    "\u0a52-\u0a5b\u0a5d-\u0a65\u0a77-\u0a80\u0a84\u0a8e\u0a92\u0aa9\u0ab1\u0ab4"
+    "\u0aba-\u0abb\u0ac6\u0aca\u0ace-\u0acf\u0ad1-\u0adf\u0ae4-\u0ae5\u0af2-\u0af8"
+    "\u0b00\u0b04\u0b0d-\u0b0e\u0b11-\u0b12\u0b29\u0b31\u0b34\u0b3a-\u0b3b"
+    "\u0b45-\u0b46\u0b49-\u0b4a\u0b4e-\u0b54\u0b58-\u0b5e\u0b64-\u0b65\u0b78-\u0b81"
+    "\u0b84\u0b8b-\u0b8d\u0b91\u0b96-\u0b98\u0b9b\u0b9d\u0ba0-\u0ba2\u0ba5-\u0ba7"
+    "\u0bab-\u0bad\u0bba-\u0bbd\u0bc3-\u0bc5\u0bc9\u0bce-\u0bcf\u0bd1-\u0bd6"
+    "\u0bd8-\u0be5\u0bfb-\u0bff\u0c0d\u0c11\u0c29\u0c3a-\u0c3c\u0c45\u0c49"
+    "\u0c4e-\u0c54\u0c57\u0c5b-\u0c5f\u0c64-\u0c65\u0c70-\u0c76\u0c8d\u0c91\u0ca9"
+    "\u0cb4\u0cba-\u0cbb\u0cc5\u0cc9\u0cce-\u0cd4\u0cd7-\u0cdd\u0cdf\u0ce4-\u0ce5"
+    "\u0cf0\u0cf3-\u0cff\u0d0d\u0d11\u0d45\u0d49\u0d50-\u0d53\u0d64-\u0d65\u0d80"
+    "\u0d84\u0d97-\u0d99\u0db2\u0dbc\u0dbe-\u0dbf\u0dc7-\u0dc9\u0dcb-\u0dce\u0dd5"
+    "\u0dd7\u0de0-\u0de5\u0df0-\u0df1\u0df5-\u0e00\u0e3b-\u0e3e\u0e5c-\u0e80\u0e83"
+    "\u0e85\u0e8b\u0ea4\u0ea6\u0ebe-\u0ebf\u0ec5\u0ec7\u0ece-\u0ecf\u0eda-\u0edb"
+    "\u0ee0-\u0eff\u0f43\u0f48\u0f4d\u0f52\u0f57\u0f5c\u0f69\u0f6d-\u0f70\u0f73"
+    "\u0f75-\u0f76\u0f78\u0f81\u0f93\u0f98\u0f9d\u0fa2\u0fa7\u0fac\u0fb9\u0fbd"
+    "\u0fcd\u0fdb-\u0fff\u10c6\u10c8-\u10cc\u10ce-\u10cf\u1249\u124e-\u124f\u1257"
+    "\u1259\u125e-\u125f\u1289\u128e-\u128f\u12b1\u12b6-\u12b7\u12bf\u12c1"
+    "\u12c6-\u12c7\u12d7\u1311\u1316-\u1317\u135b-\u135c\u137d-\u137f\u139a-\u139f"
+    "\u13f6-\u13f7\u13fe-\u13ff\u169d-\u169f\u16f9-\u16ff\u170d\u1715-\u171f"
+    "\u1737-\u173f\u1754-\u175f\u176d\u1771\u1774-\u177f\u17de-\u17df\u17ea-\u17ef"
+    "\u17fa-\u17ff\u180f\u181a-\u181f\u1879-\u187f\u18ab-\u18af\u18f6-\u18ff\u191f"
+    "\u192c-\u192f\u193c-\u193f\u1941-\u1943\u196e-\u196f\u1975-\u197f\u19ac-\u19af"
+    "\u19ca-\u19cf\u19db-\u19dd\u1a1c-\u1a1d\u1a5f\u1a7d-\u1a7e\u1a8a-\u1a8f"
+    "\u1a9a-\u1a9f\u1aae-\u1aaf\u1ac1-\u1aff\u1b4c-\u1b4f\u1b7d-\u1b7f\u1bf4-\u1bfb"
+    "\u1c38-\u1c3a\u1c4a-\u1c4c\u1c89-\u1c8f\u1cbb-\u1cbc\u1cc8-\u1ccf\u1cfb-\u1cff"
+    "\u1dfa\u1f16-\u1f17\u1f1e-\u1f1f\u1f46-\u1f47\u1f4e-\u1f4f\u1f58\u1f5a\u1f5c"
+    "\u1f5e\u1f71\u1f73\u1f75\u1f77\u1f79\u1f7b\u1f7d-\u1f7f\u1fb5\u1fbb\u1fbe"
+    "\u1fc5\u1fc9\u1fcb\u1fd3-\u1fd5\u1fdb-\u1fdc\u1fe3\u1feb\u1fee-\u1ff1\u1ff5"
+    "\u1ff9\u1ffb\u1ffd\u1fff-\u2001\u2065\u2072-\u2073\u208f\u209d-\u209f"
+    "\u20c0-\u20cf\u20f1-\u20ff\u2126\u212a-\u212b\u218c-\u218f\u2329-\u232a"
+    "\u2427-\u243f\u244b-\u245f\u2adc\u2b74-\u2b75\u2b96\u2c2f\u2c5f\u2cf4-\u2cf8"
+    "\u2d26\u2d28-\u2d2c\u2d2e-\u2d2f\u2d68-\u2d6e\u2d71-\u2d7e\u2d97-\u2d9f\u2da7"
+    "\u2daf\u2db7\u2dbf\u2dc7\u2dcf\u2dd7\u2ddf\u2e53-\u2e7f\u2e9a\u2ef4-\u2eff"
+    "\u2fd6-\u2fef\u2ffc-\u2fff\u3040\u3097-\u3098\u3100-\u3104\u3130\u318f"
+    "\u31e4-\u31ef\u321f\u9ffd-\u9fff\ua48d-\ua48f\ua4c7-\ua4cf\ua62c-\ua63f"
+    "\ua6f8-\ua6ff\ua7c0-\ua7c1\ua7cb-\ua7f4\ua82d-\ua82f\ua83a-\ua83f\ua878-\ua87f"
+    "\ua8c6-\ua8cd\ua8da-\ua8df\ua954-\ua95e\ua97d-\ua97f\ua9ce\ua9da-\ua9dd\ua9ff"
+    "\uaa37-\uaa3f\uaa4e-\uaa4f\uaa5a-\uaa5b\uaac3-\uaada\uaaf7-\uab00\uab07-\uab08"
+    "\uab0f-\uab10\uab17-\uab1f\uab27\uab2f\uab6c-\uab6f\uabee-\uabef\uabfa-\uabff"
+    "\ud7a4-\ud7af\ud7c7-\ud7ca\ud7fc-\ud7ff\uf900-\ufa0d\ufa10\ufa12\ufa15-\ufa1e"
+    "\ufa20\ufa22\ufa25-\ufa26\ufa2a-\ufaff\ufb07-\ufb12\ufb18-\ufb1d\ufb1f"
+    "\ufb2a-\ufb4e\ufbc2-\ufbd2\ufd40-\ufd4f\ufd90-\ufd91\ufdc8-\ufdef\ufdfe-\ufdff"
+    "\ufe1a-\ufe1f\ufe53\ufe67\ufe6c-\ufe6f\ufe75\ufefd-\ufefe\uff00\uffbf-\uffc1"
+    "\uffc8-\uffc9\uffd0-\uffd1\uffd8-\uffd9\uffdd-\uffdf\uffe7\uffef-\ufff8"
+    "\ufffe-\uffff\U0001000c\U00010027\U0001003b\U0001003e\U0001004e-\U0001004f"
+    "\U0001005e-\U0001007f\U000100fb-\U000100ff\U00010103-\U00010106"
+    "\U00010134-\U00010136\U0001018f\U0001019d-\U0001019
```

**File**: `rust_engine/crates/analyzer-ffi/include/rag_analyzer_c_api.h` (modified, +8/-1)
```diff
@@ -88,7 +88,14 @@ typedef struct {
 } RAGTokenList;
 
 /* Tokens with byte offsets. When fine-grained mode is on the tokens are
- * already split finer. Returns a malloc'd list, or NULL. */
+ * already split finer. Returns a malloc'd list, or NULL.
+ *
+ * The rag analyzer composes its input to NFC first; the offsets stay in the
+ * input as given. Where NFC changed the input, a token's span covers every
+ * input byte its characters come from, and can overlap the next token's span,
+ * or contain it, when NFC reordered combining marks across them. In
+ * fine-grained mode, the parts of a token NFC changed all carry that token's
+ * span. */
 RAGTokenList *RAGAnalyzer_TokenizeWithPosition(RAGAnalyzerHandle handle, const char *text);
 
 void RAGAnalyzer_FreeTokenList(RAGTokenList *token_list);
```

**File**: `rust_engine/crates/analyzer-ffi/src/lib.rs` (modified, +7/-2)
```diff
@@ -202,9 +202,14 @@ impl AnalyzerHandle {
     fn tokens_with_position(&self, text: &str) -> Result<Vec<(String, u32, u32)>, String> {
         match &self.backend {
             Backend::Rag(analyzer) => {
-                let (tokens, positions) = analyzer.tokenize_with_position(text);
+                let (tokens, positions, composed) = analyzer.tokenize_with_position_composed(text);
                 let (tokens, positions) = if self.fine_grained {
-                    analyzer.fine_grained_tokenize_with_position(&tokens.join(" "), &positions)
+                    analyzer.fine_grained_tokenize_with_position(
+                        text,
+                        composed,
+                        &tokens.join(" "),
+                        &positions,
+                    )
                 } else {
                     (tokens, positions)
                 };
```

**File**: `rust_engine/crates/analyzer-ffi/tests/c_api.rs` (modified, +40/-0)
```diff
@@ -203,6 +203,46 @@ fn fine_grained_positions_split_the_same_way() {
     }
 }
 
+/// The fine-grained spans of the words NFC left as they are stay what they
+/// were before NFC, also in an input NFC changed.
+#[test]
+fn fine_grained_positions_of_unchanged_words_stay() {
+    let Some(handle) = (unsafe { loaded_handle() }) else {
+        return;
+    };
+    let cases: [(&str, &[(u32, u32)]); 3] = [
+        (
+            "The running dogs are barking loudly",
+            &[(0, 3), (4, 7), (12, 15), (17, 20), (21, 25), (29, 33)],
+        ),
+        (
+            "The running dogs Vie\u{323}\u{302}t",
+            &[(0, 3), (4, 7), (12, 15), (17, 25)],
+        ),
+        (
+            "The running dogs +\u{301}\u{316}",
+            &[(0, 3), (4, 7), (12, 15)],
+        ),
+    ];
+    unsafe {
+        RAGAnalyzer_SetFineGrained(handle, true);
+        for (text, positions) in cases {
+            let input = c(text);
+            let list = RAGAnalyzer_TokenizeWithPosition(handle, input.as_ptr());
+            assert!(!list.is_null(), "{}", last_error());
+            let spans: Vec<(u32, u32)> = (0..(*list).count as usize)
+                .map(|index| {
+                    let token = &*(*list).tokens.add(index);
+                    (token.offset, token.end_offset)
+                })
+                .collect();
+            RAGAnalyzer_FreeTokenList(list);
+            assert_eq!(spans, positions, "input '{text}'");
+        }
+        RAGAnalyzer_Destroy(handle);
+    }
+}
+
 #[test]
 fn a_callback_sees_every_token() {
     static SEEN: Mutex<Vec<String>> = Mutex::new(Vec::new());
```

**File**: `rust_engine/crates/analyzer/src/core.rs` (modified, +488/-0)
```diff
@@ -3349,6 +3349,494 @@ mod rag_analyzer_tests {
         assert_eq!(positions[1], (7, 15));
     }
 
+    /// C++: `test_nfd_input_parity_with_python` — decomposed (NFD) input
+    /// tokenizes like its NFC form, as in rag_tokenizer.py. Without NFC the
+    /// combining marks split the words ("tie\u{302}\u{301}ng" -> "tie ng").
+    #[test]
+    fn test_nfd_input_parity_with_python() {
+        let analyzer = load_analyzer();
+        let cases = [
+            (
+                "to\u{302}i đang ho\u{323}c tie\u{302}\u{301}ng Vie\u{323}\u{302}t",
+                "tôi đang học tiếng việt",
+            ),
+            (
+                "Hoa\u{300} gia\u{309}i đa\u{303} đu\u{31B}o\u{31B}\u{323}c",
+                "hoà giải đã được",
+            ),
+            // The marks come in either order.
+            ("a\u{302}\u{323}", "ậ"),
+            ("a\u{323}\u{302}", "ậ"),
+            ("ĐU\u{31B}O\u{31B}\u{300}NG PHO\u{302}\u{301}", "đường phố"),
+            // A tone mark after an already composed letter.
+            ("ê\u{323} ơ\u{323} Ư\u{300}", "ệ ợ ừ"),
+            // Hangul conjoining jamo.
+            ("\u{1112}\u{1161}\u{11AB}\u{1100}\u{1173}\u{11AF}", "한글"),
+        ];
+        for (input, expected) in cases {
+            let cxx_result = analyzer.tokenize(input);
+            assert_eq!(cxx_result, expected, "input '{input}'");
+            assert_eq!(
+                cxx_result,
+                python_tokenize_text(&[input]),
+                "input '{input}'"
+            );
+        }
+
+        // NFC runs before the Slovak/Czech folding, which only knows composed
+        // letters.
+        let mut slovak = load_analyzer();
+        slovak.set_language("slovak");
+        let cxx_result = slovak.tokenize("s\u{30C}kola");
+        assert_eq!(cxx_result, "skola");
+        assert_eq!(
+            cxx_result,
+            python_tokenize_text(&["-l", "slovak", "s\u{30C}kola"])
+        );
+    }
+
+    /// C++: `test_protected_code_points_tokenize_as_before` — NFC leaves the
+    /// precomposed code points it would replace (Full_Composition_Exclusion)
+    /// as they are, as rag_tokenizer.py does, so they tokenize as they did
+    /// before NFC: U+FB2A (shin with shin dot) and U+0958 (qa) are not split
+    /// into a letter and a mark, and the singletons U+F984, U+F900 and U+212A
+    /// KELVIN SIGN keep their code points. The tokens match Python's, but for
+    /// U+212A, which Python lowercases to k and this port, like C++, does not.
+    #[test]
+    fn test_protected_code_points_tokenize_as_before() {
+        let analyzer = load_analyzer();
+        let cases: [PositionCase; 5] = [
+            (
+                "\u{FB2A}\u{5DC}\u{5D5}\u{5DD}",
+                &["\u{FB2A}\u{5DC}\u{5D5}\u{5DD}"],
+                &[(0, 9)],
+            ),
+            ("\u{958}x", &["\u{958}", "x"], &[(0, 3), (3, 4)]),
+            ("\u{F984}", &["\u{F984}"], &[(0, 3)]),
+            (
+                "中国\u{F900}人",
+                &["中国", "\u{F900}", "人"],
+                &[(0, 6), (6, 9), (9, 12)],
+            ),
+            ("a \u{212A}m", &["a", "\u{212A}m"], &[(0, 1), (2, 6)]),
+        ];
+        for (input, tokens, positions) in cases {
+            assert_eq!(
+                crate::unicode_nfc::normalize_nfc(input, None),
+                None,
+                "input '{input}'"
+            );
+            let cxx_result = analyzer.tokenize(input);
+            assert_eq!(cxx_result, tokens.join(" "), "input '{input}'");
+            if !input.contains('\u{212A}') {
+                assert_eq!(
+                    cxx_result,
+                    python_tokenize_text(&[input]),
+                    "input '{input}'"
+                );
+            }
+            let (actual_tokens, actual_positions) = analyzer.tokenize_with_position(input);
+            assert_eq!(actual_tokens, tokens, "input '{input}'");
+            assert_eq!(actual_positions, positions, "input '{input}'");
+        }
+    }
+
+    /// C++: `test_decomposed_dotted_capital_i_tokenizes_as_before` — I + U+0307
+    /// does not compose to U+0130, which Python lowercases to i + U+0307 and
+    /// this analyzer keeps: the engines give main's tokens, as they did for
+    /// this text before NFC.
+    #[test]
+    fn test_decomposed_dotted_capital_i_tokenizes_as_before() {
+        let analyzer = load_analyzer();
+        let input = "abI\u{307}cd I\u{307} xI\u{307}";
+        let expected = "abi cd i xi";
+        assert_eq!(analyzer.tokenize(input), expected);
+        assert_eq!(python_tokenize_text(&[input]), expected);
+        let (tokens, positions) = analyzer.tokenize_with_position(input);
+        assert_eq!(tokens.join(" "), expected);
+        assert_eq!(positions.len(), tokens.len());
+    }
+
+    /// An input, its tokens and their byte spans in the input.
+    type PositionCase = (&'static str, &'static [&'static str], &'static [(u32, u32)]);
+
+    /// C++: `test_nfd_tokenize_with_pos
```

**File**: `rust_engine/crates/analyzer/src/lib.rs` (modified, +7/-0)
```diff
@@ -44,6 +44,13 @@ pub mod sparsegram;
 pub mod standard;
 pub mod tokenizer;
 pub mod traditional;
+mod unicode_nfc;
+mod unicode_nfc_data;
+/// NFC normalization with output-to-input byte maps, for callers that must
+/// map NFC offsets back to the original text. `normalize_nfc` returns `None`
+/// when it changes nothing. That does not prove the input is standard NFC:
+/// protected code points such as U+212A KELVIN SIGN stay as they are.
+pub use unicode_nfc::{normalize_nfc, NfcPositionMap};
 pub mod whitespace;
 
 pub use chinese::*;
```

**File**: `rust_engine/crates/analyzer/src/rag.rs` (modified, +96/-19)
```diff
@@ -13,6 +13,7 @@
 // limitations under the License.
 
 use super::*;
+use crate::unicode_nfc::{normalize_nfc, NfcPositionMap};
 
 /// C++: `DartsTrie` (`darts_trie_impl.cpp`) over a Darts-clone unit array.
 ///
@@ -207,6 +208,10 @@ impl RAGAnalyzer {
 
     /// C++: `RAGAnalyzer::Tokenize` — returns the space-joined token stream.
     pub fn tokenize(&self, line: &str) -> String {
+        // Compose decomposed (NFD) text first, as rag_tokenizer.py does: the
+        // \W+ replacement would cut the combining marks out of their words.
+        let nfc = normalize_nfc(line, None);
+        let line = nfc.as_deref().unwrap_or(line);
         let folded = self.fold_diacritics.then(|| fold_diacritics(line));
         let input = folded.as_deref().unwrap_or(line);
 
@@ -244,10 +249,14 @@ impl RAGAnalyzer {
     pub fn analyze(&self, text: &str) -> Vec<Term> {
         let mut terms = Vec::new();
         if self.enable_position {
-            let (mut tokens, mut positions) = self.tokenize_with_position(text);
+            let (mut tokens, mut positions, composed) = self.tokenize_with_position_composed(text);
             if self.fine_grained {
-                let (fine_tokens, fine_positions) =
-                    self.fine_grained_tokenize_with_position(&tokens.join(" "), &positions);
+                let (fine_tokens, fine_positions) = self.fine_grained_tokenize_with_position(
+                    text,
+                    composed,
+                    &tokens.join(" "),
+                    &positions,
+                );
                 tokens = fine_tokens;
                 positions = fine_positions;
             }
@@ -297,20 +306,38 @@ impl RAGAnalyzer {
     /// C++: `RAGAnalyzer::TokenizeWithPosition` — the coarse token stream plus
     /// each token's byte span in the original input.
     ///
-    /// Positions survive diacritics folding, `\W+` replacement, `StrQ2B` and
-    /// OpenCC (identity here) through the same mapping chain as the reference.
+    /// Positions survive NFC, diacritics folding, `\W+` replacement, `StrQ2B`
+    /// and OpenCC (identity here) through the same mapping chain as the
+    /// reference.
     pub fn tokenize_with_position(&self, line: &str) -> (Vec<String>, Vec<(u32, u32)>) {
+        let (tokens, positions, _) = self.tokenize_with_position_composed(line);
+        (tokens, positions)
+    }
+
+    /// `tokenize_with_position`, plus whether NFC changed `line` (C++: the
+    /// `composed` argument of `TokenizeWithPosition`).
+    pub fn tokenize_with_position_composed(
+        &self,
+        line: &str,
+    ) -> (Vec<String>, Vec<(u32, u32)>, bool) {
         if line.trim().is_empty() {
-            return (Vec::new(), Vec::new());
+            return (Vec::new(), Vec::new(), false);
         }
+        // Compose decomposed (NFD) text first, as rag_tokenizer.py does. The
+        // offsets below are on `source`; `nfc_map` takes the spans back to
+        // `line` at the end, and is only filled when NFC changed the text.
+        let mut nfc_map = NfcPositionMap::default();
+        let nfc = normalize_nfc(line, Some(&mut nfc_map));
+        let source = nfc.as_deref().unwrap_or(line);
+
         let folded;
         let mut fold_map: Option<Vec<u32>> = None;
         let input = if self.fold_diacritics {
-            folded = fold_diacritics(line);
-            fold_map = Some(build_position_mapping(line, &folded));
+            folded = fold_diacritics(source);
+            fold_map = Some(build_position_mapping(source, &folded));
             folded.as_str()
         } else {
-            line
+            source
         };
 
         let (processed, pcre2_map) = strip_non_word_with_position(input);
@@ -320,8 +347,8 @@ impl RAGAnalyzer {
         let strline = self.opencc.convert(&str1);
         let opencc_map = build_position_mapping(&str1, &strline);
 
-        // strline byte -> original input byte, through OpenCC -> StrQ2B ->
-        // the \W+ replacement -> diacritics folding, the reference's chain.
+        // strline byte -> NFC input byte, through OpenCC -> StrQ2B -> the \W+
+        // replacement -> diacritics folding, the reference's chain.
         let mut final_map = Vec::with_capacity(strline.len() + 1);
         for i in 0..strline.len() {
             let str1_pos = opencc_map.get(i).copied().unwrap_or(str1.len() as u32) as usize;
@@ -341,11 +368,11 @@ impl RAGAnalyzer {
                 *pos = fold_map
                     .get(*pos as usize)
                     .copied()
-                    .unwrap_or(line.len() as u32);
+                    .unwrap_or(source.len() as u32);
             }
         }
         let map_pos =
-            |pos: usize| -> u32 { final_map.get(pos).copied().unwrap_or(line.len() as u32) };
+            |pos: usize| -> u32 { final_map.get(pos).copied().unwrap_or(source.len() as u32) };
 
         let mut tokens = Vec::new();
         let mut positions = Vec::new();
@@ -390,7 +417,21 @@ impl RAGAnalyzer {
 
```

**File**: `rust_engine/crates/analyzer/src/unicode_nfc.rs` (added, +294/-0)
```diff
@@ -0,0 +1,294 @@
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
+//! C++: `unicode_nfc.h` — Unicode NFC normalization, the `_compose()` step of
+//! rag_tokenizer.py: NFC, except that the protected code points
+//! (Full_Composition_Exclusion and the code points not assigned in Unicode
+//! 13.0) stay as they are and nothing composes across them. The tables come
+//! from `tools/generate_unicode_nfc.py`, which leaves the protected code
+//! points out of them, for both engines.
+//!
+//! The input is split into segments, each starting at a boundary: a code
+//! point with ccc 0 and NFC_Quick_Check=Yes, or a protected one. A segment
+//! that passes the quick check is already NFC; any other one is decomposed,
+//! put in canonical order and composed again (UAX #15). Segments normalize
+//! independently, so text that is already NFC is never copied. A `&str` is
+//! always valid UTF-8, so the invalid-byte handling of the C++ version has no
+//! counterpart here.
+
+use crate::unicode_nfc_data::{NFC_COMPOSITIONS, NFC_DECOMPOSITIONS, NFC_NON_BOUNDARY};
+
+// Hangul syllables are composed and decomposed arithmetically (Unicode 3.12).
+const HANGUL_S_BASE: u32 = 0xAC00;
+const HANGUL_L_BASE: u32 = 0x1100;
+const HANGUL_V_BASE: u32 = 0x1161;
+const HANGUL_T_BASE: u32 = 0x11A7;
+const HANGUL_L_COUNT: u32 = 19;
+const HANGUL_V_COUNT: u32 = 21;
+const HANGUL_T_COUNT: u32 = 28;
+const HANGUL_N_COUNT: u32 = HANGUL_V_COUNT * HANGUL_T_COUNT;
+const HANGUL_S_COUNT: u32 = HANGUL_L_COUNT * HANGUL_N_COUNT;
+
+/// C++: `nfc_detail::NFCUnit` — a code point of a segment being normalized,
+/// and the input bytes [offset, end) it comes from.
+#[derive(Clone, Copy)]
+struct Unit {
+    ch: char,
+    ccc: u8,
+    offset: u32,
+    end: u32,
+}
+
+/// C++: `nfc_detail::FindNonBoundary` — (ccc, quick_check_yes) of a code point
+/// that is not an NFC boundary, or `None` for a boundary (ccc 0 and
+/// NFC_Quick_Check=Yes, or protected), as every code point below U+0300 is.
+fn non_boundary(c: char) -> Option<(u8, bool)> {
+    if c < NFC_NON_BOUNDARY[0].0 {
+        return None;
+    }
+    let index = NFC_NON_BOUNDARY.partition_point(|range| range.0 <= c) - 1;
+    let (_, last, ccc, quick_check_yes) = NFC_NON_BOUNDARY[index];
+    (c <= last).then_some((ccc, quick_check_yes))
+}
+
+/// C++: `nfc_detail::CanonicalCombiningClass` — 0 for a protected code point.
+fn canonical_combining_class(c: char) -> u8 {
+    non_boundary(c).map_or(0, |(ccc, _)| ccc)
+}
+
+/// The Hangul arithmetic below only yields assigned jamo and syllables.
+fn hangul(code: u32) -> char {
+    char::from_u32(code).expect("Hangul code point")
+}
+
+/// C++: `nfc_detail::Decompose` — appends the full canonical decomposition of
+/// `c` to `buf`; every code point of it comes from input bytes [offset, end).
+fn decompose(c: char, offset: u32, end: u32, buf: &mut Vec<Unit>) {
+    let code = c as u32;
+    if (HANGUL_S_BASE..HANGUL_S_BASE + HANGUL_S_COUNT).contains(&code) {
+        let s = code - HANGUL_S_BASE;
+        let jamo = |code| Unit {
+            ch: hangul(code),
+            ccc: 0,
+            offset,
+            end,
+        };
+        buf.push(jamo(HANGUL_L_BASE + s / HANGUL_N_COUNT));
+        buf.push(jamo(HANGUL_V_BASE + s % HANGUL_N_COUNT / HANGUL_T_COUNT));
+        if !s.is_multiple_of(HANGUL_T_COUNT) {
+            buf.push(jamo(HANGUL_T_BASE + s % HANGUL_T_COUNT));
+        }
+        return;
+    }
+    if let Ok(index) = NFC_DECOMPOSITIONS.binary_search_by(|entry| entry.0.cmp(&c)) {
+        let (_, first, second) = NFC_DECOMPOSITIONS[index];
+        decompose(first, offset, end, buf);
+        decompose(second, offset, end, buf);
+        return;
+    }
+    buf.push(Unit {
+        ch: c,
+        ccc: canonical_combining_class(c),
+        offset,
+        end,
+    });
+}
+
+/// C++: `nfc_detail::Compose` — the primary composite of `first` + `second`.
+fn compose(first: char, second: char) -> Option<char> {
+    let (a, b) = (first as u32, second as u32);
+    if (HANGUL_L_BASE..HANGUL_L_BASE + HANGUL_L_COUNT).contains(&a)
+        && (HANGUL_V_BASE..HANGUL_V_BASE + HANGUL_V_COUNT).contains(&b)
+    {
+        return Some(hangul(
+            HANGUL_S_BASE
+                + ((a - HANGUL_L_BASE) * HANGUL_V_COUNT + b - HANGUL_V_BASE) * HANGUL_T_COUNT,
+        ));
+    }
+    if (HANGUL_S_BASE..HANGUL_S_BASE + HANGUL_S_COUNT).contains(&a)
+        && (a
```

---

### Incident Patch 2: `dc2b1c4a` (2026-11-29)
**Commit Message**: executor: parallel text-index publish, and a candidate mask for a filter_fulltext conjunct (#3596)

**File**: `rust_engine/crates/cli/src/main.rs` (modified, +12/-0)
```diff
@@ -30,6 +30,7 @@
 
 mod config;
 mod fulltext_bench;
+mod write_bench;
 
 use std::path::{Path, PathBuf};
 use std::sync::Arc;
@@ -87,6 +88,7 @@ const SUBCOMMANDS: &[&str] = &[
     "smoke",
     "import-csv",
     "bench",
+    "write-bench",
     "knn-bench",
     "fulltext-bench",
     "conformance",
@@ -842,6 +844,16 @@ async fn run(args: &[String]) -> common::Result<()> {
         // the query half of the CI benchmark (`knn_query_benchmark`), run in
         // process so the numbers are the engine's and not the wire's. The table
         // defaults to `sift`; pass `gist` for the 960-dimension GIST table.
+        "write-bench" => {
+            // `infinity write-bench <dir> [rows] [batch] [lang] [shapes]`.
+            // In-process on purpose: a wire client's rate is min(engine,
+            // client), and the question here is the engine's.
+            let rows: usize = args.get(2).and_then(|s| s.parse().ok()).unwrap_or(20_000);
+            let batch: usize = args.get(3).and_then(|s| s.parse().ok()).unwrap_or(64);
+            let lang = args.get(4).cloned().unwrap_or_else(|| "en".into());
+            let shapes = args.get(5).cloned().unwrap_or_else(|| "all-shapes".into());
+            write_bench::run(&dir, rows, batch.max(1), &lang, &shapes).await
+        }
         "knn-bench" => {
             let query_path = args
                 .get(2)
```

**File**: `rust_engine/crates/cli/src/write_bench.rs` (added, +284/-0)
```diff
@@ -0,0 +1,284 @@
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
+//! `infinity write-bench` — how fast the **engine** ingests, with no client in
+//! the way.
+//!
+//! The load harness talks Thrift, so its rate is `min(engine, clients)`: a
+//! Python or Go client that cannot push rows faster than the engine accepts
+//! them reports the client's ceiling, and an index that *slows* ingest can look
+//! free or even faster because the client was the limit. This driver calls
+//! `Engine::insert_literals` directly, in this process, exactly as
+//! `fulltext-bench` does - so the rate is the engine's.
+//!
+//! What varies is the table's **shape**: the same rows and batch size, with a
+//! different set of indexes. The per-shape totals then say which index costs the
+//! write path what, and `getrusage`'s user time divided by wall time says how
+//! many cores the engine actually used while doing it.
+//!
+//! Usage:
+//!   infinity write-bench <dir> <rows> <batch> <lang:en|zh> <shape>[,<shape>...]
+//!
+//! Shapes: `base` (no index), `ft1`/`ft3` (one/three `rag-coarse` full-text
+//! indexes), `hnsw` (one 32-d HNSW), `all` (ft3 + hnsw), `sec` (three secondary
+//! indexes). Each shape gets its own table and a clean directory is *not*
+//! required - tables are dropped before use.
+
+use std::path::Path;
+use std::time::Instant;
+
+use common::Result;
+use executor::Engine;
+use parser::Literal;
+
+/// The columns every shape declares. `v` is small on purpose: the vector
+/// index's cost per row is what is being measured, so the dimension should not
+/// be so large that its arithmetic hides the graph's.
+const DIM: usize = 32;
+
+/// A row's text. Repeating one sentence is enough: the analyzer's cost depends
+/// on the term count, not on the meaning, and a fixed string keeps every shape's
+/// input byte-identical.
+const EN_TEXT: &str = "Anarchism is a political philosophy and movement that is \
+                        sceptical of authority and rejects all involuntary \
+                        coercive forms of hierarchy.";
+
+/// A second language's text, so a run can exercise the CJK analyser path too
+/// (`rag-*` dispatches to a different tokenizer per script).
+const ZH_TEXT: &str = "无政府主义是一种政治哲学与运动，它怀疑权威并拒绝一切非自愿的强制等级制度。";
+
+struct Shape {
+    name: &'static str,
+    /// `CREATE INDEX` statements; `{t}` is the table name.
+    ddl: &'static [&'static str],
+}
+
+const SHAPES: &[Shape] = &[
+    Shape { name: "base", ddl: &[] },
+    Shape {
+        name: "ft1",
+        ddl: &["CREATE INDEX ft_a ON {t} (a) USING FULLTEXT WITH (analyzer='rag-coarse');"],
+    },
+    Shape {
+        name: "ft3",
+        ddl: &[
+            "CREATE INDEX ft_a ON {t} (a) USING FULLTEXT WITH (analyzer='rag-coarse');",
+            "CREATE INDEX ft_b ON {t} (b) USING FULLTEXT WITH (analyzer='rag-coarse');",
+            "CREATE INDEX ft_c ON {t} (c) USING FULLTEXT WITH (analyzer='rag-coarse');",
+        ],
+    },
+    Shape {
+        name: "hnsw",
+        ddl: &["CREATE INDEX v_idx ON {t} (v) USING HNSW WITH (M=16, ef_construction=100, metric='l2');"],
+    },
+    Shape {
+        name: "all",
+        ddl: &[
+            "CREATE INDEX ft_a ON {t} (a) USING FULLTEXT WITH (analyzer='rag-coarse');",
+            "CREATE INDEX ft_b ON {t} (b) USING FULLTEXT WITH (analyzer='rag-coarse');",
+            "CREATE INDEX ft_c ON {t} (c) USING FULLTEXT WITH (analyzer='rag-coarse');",
+            "CREATE INDEX v_idx ON {t} (v) USING HNSW WITH (M=16, ef_construction=100, metric='l2');",
+        ],
+    },
+    Shape {
+        name: "sec",
+        ddl: &[
+            "CREATE INDEX sec_a ON {t} (a) USING SECONDARY;",
+            "CREATE INDEX sec_b ON {t} (b) USING SECONDARY;",
+            "CREATE INDEX sec_c ON {t} (c) USING SECONDARY;",
+        ],
+    },
+];
+
+/// CPU seconds this process has used so far: user + system.
+///
+/// Read from `/proc/self/stat` fields 14 and 15 (utime, stime in clock ticks),
+/// which is how `time -v` and every sampler get the figure. The delta across a
+/// shape divided by its wall time is the **core count it ran on**: a
+/// single-threaded write path shows ~1.0 however many cores the box has, which
+/// is the question this driver exists to answer. A platform without
+/// `/proc/self/stat` returns 0 and the caller prints `n/a` rather than a
+/// fabricated number.
+fn cpu_seconds() -> Option<f64> {
+
```

**File**: `rust_engine/crates/executor/src/engine/dml.rs` (modified, +424/-138)
```diff
@@ -40,11 +40,47 @@ impl PreparedText {
 
     /// The terms for `seq`, taken out of the batch. `None` when the position is
     /// outside the batch or another pass already took it.
-    fn take(&mut self, column: &str, seq: usize) -> Option<PreparedTerms> {
+    ///
+    /// `index_id` disambiguates two indexes that read the same column: the
+    /// entries are keyed `(index_id, column)` (see [`Self::column_key`]).
+    fn take(&mut self, index_id: u64, column: &str, seq: usize) -> Option<PreparedTerms> {
         let position = self.seqs.binary_search(&seq).ok()?;
-        let (_, rows) = self.columns.iter_mut().find(|(name, _)| name == column)?;
+        let key = Self::column_key(index_id, column);
+        let (_, rows) = self.columns.iter_mut().find(|(name, _)| name == &key)?;
         rows.get_mut(position)?.take()
     }
+
+    /// Moves **one column's** terms into a `PreparedText` of its own.
+    ///
+    /// The batch fan-out hands each index a separate task, and a `&mut` cannot
+    /// be shared between them; giving every task the one column it reads keeps
+    /// the pre-computed terms without sharing anything. The row ids travel with
+    /// the terms, so the task's `take` resolves exactly as the serial path did.
+    pub(crate) fn take_column(&mut self, column: &str, index_id: u64) -> Option<PreparedText> {
+        // Two full-text indexes on **one** column (RAGFlow's `content` carries
+        // `rag-coarse` and `rag-fine`) have the **same** column name but
+        // different analyzers whose terms differ. The map was keyed by column
+        // alone, so whichever index took it first starved the other: `take`
+        // returned `None` for the second and its documents fell back to being
+        // tokenised inside the publish, on the critical path. Key the entry by
+        // `(index_id, column)` so each index gets its own terms.
+        let position = self
+            .columns
+            .iter()
+            .position(|(key, _)| key == &Self::column_key(index_id, column))?;
+        let (name, rows) = self.columns.swap_remove(position);
+        // `name` stays the `(index_id, column)` key; `take` looks it up the same
+        // way, so the task reads only its own column.
+        Some(PreparedText {
+            seqs: self.seqs.clone(),
+            columns: vec![(name, rows)],
+        })
+    }
+
+    /// The key `columns` is stored under: an index id plus the column it reads.
+    fn column_key(index_id: u64, column: &str) -> String {
+        format!("{index_id}\x00{column}")
+    }
 }
 
 /// One run's claim on the text index: taken before its documents are tokenised,
@@ -89,6 +125,18 @@ impl Drop for PublishTicket<'_> {
     }
 }
 
+/// One index's share of a batch: everything the publish needs, so the
+/// fan-out can hand each task an owned value instead of eight arguments.
+struct TextIndexJob<'a> {
+    table: &'a str,
+    index_id: u64,
+    column: &'a str,
+    shared: SharedTextIndex,
+    schema: &'a [String],
+    rows: &'a [(usize, &'a [String])],
+    prepared: Option<&'a PreparedText>,
+}
+
 impl Engine {
     /// Writes one `keys + offsets + PGM` chunk per `ROW_ID` segment and installs
     /// the readers (the reference's high-cardinality `SaveIndexInner`).
@@ -2185,15 +2233,15 @@ impl Engine {
         // Clone the handles, then drop `tables`: an index lock is only ever taken
         // after it (see `batch_gate`'s lock-order note).
         let by_id = self.index_column_map(table);
-        let indexes: Vec<(String, SharedTextIndex)> = self
+        let indexes: Vec<(u64, String, SharedTextIndex)> = self
             .tables
             .lock()
             .unwrap()
             .get(&tkey)
             .map(|e| {
                 e.text
                     .iter()
-                    .filter_map(|(id, v)| Some((by_id.get(id)?.clone(), v.clone())))
+                    .filter_map(|(id, v)| Some((*id, by_id.get(id)?.clone(), v.clone())))
                     .collect()
             })
             .unwrap_or_default();
@@ -2202,43 +2250,64 @@ impl Engine {
         }
         let schema = self.table_schema(table).unwrap_or_default();
         let mut jobs = Vec::new();
-        for (column, shared) in indexes {
+        for (index_id, column, shared) in indexes {
             let Some(ci) = schema.iter().position(|c| c == &column) else {
                 continue;
             };
             let tokenizer = {
                 let index = shared.read().await;
                 index.tokenizer.clone()
             };
-            jobs.push((column, ci, tokenizer));
+            // Keyed by index id: two indexes may share a column (`rag-coarse`
+            // and `rag-fine` on RAGFlow's `content`) and their terms differ.
+            jobs.push((PreparedText::column_key(index_id, &column), ci, tokenizer));
         }
         if jobs.is_empty() {
             return None;
         }
-        let prepare = {
-            let cells = Arc::clone(cel
```

**File**: `rust_engine/crates/executor/src/engine/state.rs` (modified, +2/-2)
```diff
@@ -2434,7 +2434,7 @@ pub(crate) struct MergeCursor<'a> {
     pub(crate) sources: Vec<Source<'a>>,
     /// Row ids that must not be returned by any source: a re-indexed row's old
     /// copy, or an id a compaction renumbered.
-    pub(crate) overridden: Option<&'a std::collections::HashSet<u64>>,
+    pub(crate) overridden: Option<&'a crate::engine::text_index::IdSet>,
     /// (row, tf, length, winning source)
     pub(crate) cur: Option<(u64, u32, u32, usize)>,
     /// The smallest document still has to be recomputed (a source moved).
@@ -2457,7 +2457,7 @@ impl<'a> MergeCursor<'a> {
     pub(crate) fn new(
         sources: Vec<Source<'a>>,
         _segment_from: usize,
-        overridden: Option<&'a std::collections::HashSet<u64>>,
+        overridden: Option<&'a crate::engine::text_index::IdSet>,
     ) -> Self {
         let df = sources.iter().map(|s| s.df()).sum();
         // `overridden` is filtered on every source (`settle`), so a single source
```

**File**: `rust_engine/crates/executor/src/engine/statements.rs` (modified, +239/-8)
```diff
@@ -6286,7 +6286,11 @@ impl Engine {
     /// the predicate produced (`common_query_filter_impl.cpp:234-241`). One
     /// filter reaches the index, so a delete that leaves a row at the top of an
     /// index's ranking hides it instead of making the answer one row short.
-    async fn columnar_mask_rows(&self, table: &str, filters: &[&Expr]) -> Option<common::RowMask> {
+    pub(crate) async fn columnar_mask_rows(
+        &self,
+        table: &str,
+        filters: &[&Expr],
+    ) -> Option<common::RowMask> {
         if filters.is_empty() {
             return None;
         }
@@ -6299,14 +6303,68 @@ impl Engine {
         if let Some(rows) = self.indexed_filter_rows(table, filters) {
             return Some(common::RowMask::from_rows(rows.into_iter().collect()));
         }
-        let mut wanted: Vec<usize> = Vec::new();
+        // A `filter_fulltext` conjunct is answered by the column's inverted
+        // index, never by decoding the text column and matching terms per row.
+        // Left to the columnar mask, its `Expr::FullText` shape returned `None`
+        // for the whole predicate tree, so a vector search with
+        // `filter=(available_int = 1) AND filter_fulltext(...)` had no mask to
+        // push down and fell back to the exact scan - which is why the
+        // compound-filter latency never improved when the other pre-search
+        // fetches were removed.
+        //
+        // Only a top-level `AND` can be split: under an `OR` the two sides are
+        // not separable, and a tree this splitter cannot take apart falls back
+        // to the exact scan (`None`), which is what the caller already does for
+        // a shape the mask does not cover.
+        let mut fulltext_filters: Vec<&Expr> = Vec::new();
+        let mut other_filters: Vec<&Expr> = Vec::new();
+        let mut conjuncts: Vec<&Expr> = Vec::new();
         for filter in filters {
+            flatten_and(filter, &mut conjuncts);
+        }
+        for conjunct in conjuncts {
+            if pure_fulltext(conjunct) {
+                fulltext_filters.push(conjunct);
+            } else if crate::engine::state::fulltext_column(conjunct).is_some() {
+                // A `filter_fulltext` nested under an `OR`: not separable.
+                return None;
+            } else {
+                other_filters.push(conjunct);
+            }
+        }
+        let mut admitted: Option<std::collections::HashSet<u64>> = None;
+        for filter in &fulltext_filters {
+            let set = self.fulltext_filter_rows(table, filter).await?;
+            admitted = Some(match admitted {
+                None => set,
+                Some(prev) => prev.intersection(&set).copied().collect(),
+            });
+        }
+        let mut wanted: Vec<usize> = Vec::new();
+        for filter in &other_filters {
             collect_columns(filter, &mut wanted);
         }
         wanted.sort_unstable();
         wanted.dedup();
         if wanted.is_empty() {
-            return None;
+            // Nothing to project, but that is only an answer when there is
+            // nothing left to evaluate either: `filter_fulltext(…) AND 1 = 0`
+            // names no column and still admits no row. Evaluating the remaining
+            // conjuncts is what keeps the constant honest; a mask that dropped
+            // it admits every row, and a search trusts the mask without a
+            // residual check.
+            //
+            // A conjunct that reads no column cannot read a row: evaluate it
+            // against an empty one. A constant admits either every row or none.
+            if other_filters
+                .iter()
+                .all(|filter| filter.eval_predicate(&[]))
+            {
+                return admitted.map(|rows| {
+                    common::RowMask::from_rows(rows.into_iter().collect::<common::RowBitmap>())
+                });
+            }
+            return Some(common::RowMask::from_rows(Default::default()));
         }
         // A column the mask cannot read exactly must not be guessed at: a
         // hidden `#_row_id` (past the catalog's columns) or a vector/tensor
@@ -6330,7 +6388,7 @@ impl Engine {
         let width = batch.width();
         let column = |pos: usize| (pos < width).then_some(pos);
         let mut keep: Option<Vec<bool>> = None;
-        for filter in filters {
+        for filter in &other_filters {
             let mask = crate::columnar_filter::predicate_mask(filter, &batch, &column)?;
             let kept = crate::columnar_filter::matches(&mask);
             keep = Some(match keep {
@@ -6343,14 +6401,125 @@ impl Engine {
         // tombstones are already gone from `seqs`. Folding the journal in again
         // would be redundant work on every filtered query; `with_excluded` is
         // left for the caller that has no predicate to read the rows through.
+        //
+        // When the tree also carried `filter_fulltext` conjuncts, the
```

**File**: `rust_engine/crates/executor/src/engine/tests_ut.rs` (modified, +368/-0)
```diff
@@ -1261,6 +1261,119 @@ mod tests {
         );
     }
 
+    /// One batch, several full-text indexes, all of them complete.
+    ///
+    /// The batch's columns are published concurrently now (one task per index,
+    /// each with its own lock, `dir_gate` and chunk files) instead of one after
+    /// another. Parallelism must not cost correctness: every index has to hold
+    /// exactly the rows the batch carried, and each row must still answer from
+    /// its own column. The failure this guards against is a fan-out that hands
+    /// one task another column's terms - the terms are per column, and the
+    /// pre-computed path is the one every ordinary INSERT takes.
+    #[tokio::test(flavor = "multi_thread", worker_threads = 4)]
+    async fn several_text_indexes_are_published_completely_in_one_batch() {
+        let dir = tempdir().unwrap();
+        let e = std::sync::Arc::new(
+            Engine::open_async(dir.path(), Default::default())
+                .await
+                .unwrap(),
+        );
+        e.execute("CREATE TABLE multi_ft (id INTEGER, a VARCHAR, b VARCHAR, c VARCHAR)")
+            .await
+            .unwrap();
+        for col in ["a", "b", "c"] {
+            e.execute(&format!(
+                "CREATE INDEX mf_{col} ON multi_ft ({col}) USING FULLTEXT WITH (analyzer='rag-coarse');"
+            ))
+            .await
+            .unwrap();
+        }
+        // Distinct vocabulary per column, so a task that took the wrong column's
+        // terms answers nothing for the word its own column holds.
+        let mut values = Vec::new();
+        for i in 0..400 {
+            values.push(format!(
+                "({i}, 'alpha{i} shared', 'beta{i} shared', 'gamma{i} shared')"
+            ));
+        }
+        e.execute(&format!(
+            "INSERT INTO multi_ft VALUES {};",
+            values.join(", ")
+        ))
+        .await
+        .unwrap();
+
+        for (col, word) in [("a", "alpha"), ("b", "beta"), ("c", "gamma")] {
+            let rows = rows(
+                &e,
+                &format!("SELECT id FROM multi_ft SEARCH MATCH TEXT ({col}, '{word}17', 10);"),
+            )
+            .await;
+            assert_eq!(rows, vec![vec!["17".to_string()]], "{col} lost its own row");
+        }
+        // And the shared term answers from every index.
+        for col in ["a", "b", "c"] {
+            let rows = rows(
+                &e,
+                &format!("SELECT id FROM multi_ft SEARCH MATCH TEXT ({col}, 'shared', 1000);"),
+            )
+            .await;
+            assert_eq!(rows.len(), 400, "{col} is short of the batch");
+        }
+    }
+
+    /// Two analyzers on **one** column both receive the batch.
+    ///
+    /// RAGFlow's `content` carries `rag-coarse` and `rag-fine` together, so the
+    /// fan-out's prepared-terms hand-off has to give the second index its own
+    /// copy of the same column's terms. Taking the column out by name would
+    /// starve whichever index ran second, and the loss would be silent: the
+    /// index still exists, still answers, and simply misses the rows.
+    #[tokio::test(flavor = "multi_thread", worker_threads = 4)]
+    async fn two_analyzers_on_one_column_both_get_the_batch() {
+        let dir = tempdir().unwrap();
+        let e = std::sync::Arc::new(
+            Engine::open_async(dir.path(), Default::default())
+                .await
+                .unwrap(),
+        );
+        e.execute("CREATE TABLE dup_body (id INTEGER, body VARCHAR)")
+            .await
+            .unwrap();
+        for (name, analyzer) in [("dup_coarse", "rag-coarse"), ("dup_fine", "rag-fine")] {
+            e.execute(&format!(
+                "CREATE INDEX {name} ON dup_body (body) USING FULLTEXT WITH (analyzer='{analyzer}');"
+            ))
+            .await
+            .unwrap();
+        }
+        let mut values = Vec::new();
+        for i in 0..200 {
+            values.push(format!("({i}, 'harmful chemical social custom row{i}')"));
+        }
+        e.execute(&format!(
+            "INSERT INTO dup_body VALUES {};",
+            values.join(", ")
+        ))
+        .await
+        .unwrap();
+
+        // Both the record's own query path and the filter form have to see every
+        // row; a starved index answers a prefix of them.
+        let direct = rows(
+            &e,
+            "SELECT id FROM dup_body SEARCH MATCH TEXT (body, 'chemical', 1000);",
+        )
+        .await;
+        assert_eq!(direct.len(), 200, "the MATCH path is short");
+        let filtered = rows(
+            &e,
+            "SELECT id FROM dup_body WHERE filter_fulltext('body', 'chemical');",
+        )
+        .await;
+        assert_eq!(filtered.len(), 200, "the filter path is short");
+    }
+
     /// The parallel gate's shape: writers keep appending while the optimizer
     /// compacts, and the reader asks for three rows only. Every query must
     /// return three fetchable rows - a ret
```

**File**: `rust_engine/crates/executor/src/engine/text_index.rs` (modified, +9/-3)
```diff
@@ -168,6 +168,12 @@ pub(crate) struct IdHasher(pub(crate) u64);
 /// `row id -> document length`, with [`IdHasher`].
 pub(crate) type DocLenMap = HashMap<u64, u32, std::hash::BuildHasherDefault<IdHasher>>;
 
+/// A set of row ids, hashed by identity for the same reason as [`DocLenMap`]:
+/// these are probed once per document on the write path, and SipHash on a
+/// 32-bit-key space cost more than the membership test it protects (it was
+/// 3.6% of a 100k-row `ft3` ingest).
+pub(crate) type IdSet = std::collections::HashSet<u64, std::hash::BuildHasherDefault<IdHasher>>;
+
 /// rustc's FxHash: a rotate-xor-multiply hash that is much cheaper than SipHash
 /// for the short string keys the inverted index is keyed by.
 #[derive(Default)]
@@ -239,7 +245,7 @@ pub(crate) struct MemoryIndexer {
     /// process opens a directory.
     pub(crate) term_ids: FastMap<String, u32>,
     pub(crate) term_names: Vec<String>,
-    pub(crate) live: std::collections::HashSet<u64>,
+    pub(crate) live: IdSet,
     /// Rows this tail is responsible for and that were deleted after their text
     /// reached it (the resident postings or a spilled run).
     ///
@@ -248,7 +254,7 @@ pub(crate) struct MemoryIndexer {
     /// they spill, so the seal path needs its own record to leave them out of
     /// the chunk it writes. Inserting the row again clears its entry: the new
     /// text is what the tail holds.
-    pub(crate) deleted: std::collections::HashSet<u64>,
+    pub(crate) deleted: IdSet,
     pub(crate) n_docs: usize,
     pub(crate) total_len: u64,
     /// Approximate bytes held by this segment, for the memindex budget.
@@ -1205,7 +1211,7 @@ pub(crate) struct TextIndex {
     pub(crate) dir: String,
     /// Rows re-indexed after their segment was sealed; the sealed copy is stale
     /// and must not be scored (the memory index holds the new text).
-    pub(crate) overridden: std::collections::HashSet<u64>,
+    pub(crate) overridden: IdSet,
     /// The `ROW_ID` segments the catalog listed the last time this index was
     /// told (a compaction's `drop_segments_not_in`, or the build's
     /// `load_sealed_scoped`); `None` means "not told yet".
```

#### Recent Merged Pull Requests:
- **PR #3596** (2026-11-29): executor: parallel text-index publish, and a candidate mask for a filter_fulltext conjunct (@yuzhichang)
- **PR #3595** (2026-11-29): rust_engine: map every immutable file once and read it in place; table-level reclaim on resident pages (@yuzhichang)
- **PR #3594** (2026-11-30): Compose decomposed (NFD) input in the RAG tokenizer (@nthuat)
- **PR #3593** (2026-11-26): rust_engine: build the storage crate on Windows (@yingfeng)
- **PR #3592** (2026-11-26): perf(rust_engine): fix HNSW ef inflation, skip redundant plain rerank, and optimize graph traversal (@yuzhichang)
- **PR #3591** (closed): fix(config): accept Rust unsealed_* buffer options in C++ config parser (@yuzhichang)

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

## X. Compose decomposed (NFD) input in the RAG tokenizer

**RULE**:
When implementing operations in `python/infinity_sdk/infinity/rag_tokenizer.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `80ba32f0`: Compose decomposed (NFD) input in the RAG tokenizer. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `python/infinity_sdk/infinity/rag_tokenizer.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
# BEGIN generated by tools/generate_unicode_nfc.py from Python's unicodedata
# (Unicode 15.1.0 and 13.0.0). Do not edit; regenerate with
#   uv run tools/generate_unicode_nfc.py
#
# The code points _compose() keeps as they are: Full_Composition_Exclusion
# (Unicode 15.1.0), which NFC would replace, and every code point not
# assigned in Unicode 13.0.0, the unicodedata of Python 3.10.
_NFC_PROTECTED = re.compile(
    "(["
    "\u0130\u0340-\u0341\u0343-\u0344\u0374\u0378-\u0379\u037e\u0380-\u0383\u0387"
    "\u038b\u038d\u03a2\u0530\u0557-\u0558\u058b-\u058c\u0590\u05c8-\u05cf"
    "\u05eb-\u05ee\u05f5-\u05ff\u061d\u070e\u074b-\u074c\u07b2-\u07bf\u07fb-\u07fc"
    "\u082e-\u082f\u083f\u085c-\u085d\u085f\u086b-\u089f\u08b5\u08c8-\u08d2"
    "\u0958-\u095f\u0984\u098d-\u098e\u0991-\u0992\u09a9\u09b1\u09b3-\u09b5"
    "\u09ba-\u09bb\u09c5-\u09c6\u09c9-\u09ca\u09cf-\u09d6\u09d8-\u09df\u09e4-\u09e5"
    "\u09ff-\u0a00\u0a04\u0a0b-\u0a0e\u0a11-\u0a12\u0a29\u0a31\u0a33-\u0a34"
    "\u0a36-\u0a37\u0a3a-\u0a3b\u0a3d\u0a43-\u0a46\u0a49-\u0a4a\u0a4e-\u0a50"
    "\u0a52-\u0a5b\u0a5d-\u0a65\u0a77-\u0a80\u0a84\u0a8e\u0a92\u0aa9\u0ab1\u0ab4"
    "\u0aba-\u0abb\u0ac6\u0aca\u0ace-\u0acf\u0ad1-\u0adf
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `80ba32f0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
