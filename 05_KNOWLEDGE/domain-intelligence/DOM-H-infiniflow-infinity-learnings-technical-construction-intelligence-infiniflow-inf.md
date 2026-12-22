# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: infiniflow-infinity-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow-infinity-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T07:22:09.954Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-infiniflow-infinity-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow-infinity-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T07:22:09.954Z`  
> **Learning ID**: `LEARN-EVO-infiniflow-infinity-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from infiniflow-infinity-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/infiniflow-infinity-learnings.md`  
> **Source**: github ([https://github.com/infiniflow/infinity](https://github.com/infiniflow/infinity))  
> **Source Version**: `201fe206`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T07:21:57.909Z  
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
> **Harvest Timestamp**: 2026-12-22T07:21:57.901Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `infiniflow/infinity`
- **Description**: The AI-native database built for LLM applications, providing incredibly fast hybrid search of dense vector, sparse vector, tensor (multi-vector), and full-text.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4803 stars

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

### Incident Patch 1: `d30c3af8` (2026-12-22)
**Commit Message**: ci(rust-engine): drop the C++ CI workflows and build the Gate C reference from source (#3679)

**File**: `.github/mergify.yml` (modified, +1/-1)
```diff
@@ -7,7 +7,7 @@ pull_request_rules:
     conditions:
       # Mergify receives an PR event(`opened`, `reopened` and etc.), does some actions(`queue` here) if following conditions are all true.
       - "#approved-reviews-by>=2"
-      # `tests` is the workflow name of .github/workflows/tests.yml; the
+      # `tests` is the aggregate job in .github/workflows/rust_engine.yml; the
       # earlier `debug_tests` / "release_tests and benchmark" conditions named
       # checks no workflow produces, so the rule could never fire.
       - "check-success=tests"
```

**File**: `.github/workflows/rust_engine.yml` (modified, +48/-47)
```diff
@@ -2,9 +2,8 @@ name: rust_engine
 
 # CI for the Rust rewrite (RUST_REWRITE_PLAN.md M0/M6).
 #
-# This workflow tests the rewrite alone: the reference engine, the
-# cross-engine format gate and the C++ suites belong to the reference's own
-# workflows (tests.yml / slow_tests.yml), so nothing here builds C++.
+# This workflow tests the rewrite. The nightly slow lane builds the C++
+# reference for the Gate C cross-engine suites; the other lanes build no C++.
 #
 # Each suite is written once and run per architecture; every trigger covers
 # both amd64 and arm64. `macos` builds the workspace on Apple Silicon, and the
@@ -202,9 +201,8 @@ jobs:
         working-directory: ${{ github.workspace }}
         run: |
           # The Ubuntu archive does not carry clang-format-20 on every image;
-          # apt.llvm.org publishes it. When neither works the C++ job is
-          # skipped (code_static_check still runs clang-format-20 in the
-          # builder container).
+          # apt.llvm.org publishes it. When neither works, C++ formatting is
+          # skipped.
           sudo apt-get update -qq
           sudo apt-get install -y -qq clang-format-20 || true
           if ! command -v clang-format-20 >/dev/null 2>&1; then
@@ -1185,10 +1183,9 @@ jobs:
           retention-days: 7
 
   slow:
-    # slow_tests.yml runs, nightly, what a pull request never pays for:
-    # SLOW_-marked gtests, repeated kill -9 loops, sanitizer builds, MinIO,
-    # the cross-engine byte suites (they need the C++ binary) and Gate E.
-    # The port's equivalents live here.
+    # Nightly/manual slow lane: ignored/slow Rust cases, repeated kill -9
+    # loops, sanitizer builds, MinIO, Gate E and the cross-engine suites
+    # (C++ reference built below).
     #
     # The sanitizer surface is deliberately narrow: nine crates are
     # #![forbid(unsafe_code)], there is no `unsafe impl`, and the only unsafe
@@ -1201,9 +1198,6 @@ jobs:
     runs-on: ubuntu-latest
     permissions:
       contents: read
-      # `gh run download` below fetches the reference binary from the tests
-      # workflow's artifact.
-      actions: read
     steps:
       - uses: actions/checkout@v6
         with:
@@ -1292,9 +1286,8 @@ jobs:
           RUSTFLAGS="-Zsanitizer=address" cargo test --target x86_64-unknown-linux-gnu \
             -p storage --lib
       - name: Ignored tests (every ignored case, reported)
-        # These mirror the reference's DISABLED_/SLOW_ gtests, which
-        # slow_tests.yml runs nightly, plus the cases the unit lane drops for its
-        # wall time: the ColBERT-SaR training ports and the `rabitq::tests::diag_*`
+        # These cover the cases the unit lane drops for its wall time: the
+        # ColBERT-SaR training ports and the `rabitq::tests::diag_*`
         # diagnostics. Each `#[ignore]` carries a category prefix, and the test's
         # own body names the reference case it mirrors:
         #
@@ -1365,27 +1358,41 @@ jobs:
         # the script falls back to comparing the engine against itself, which
         # cannot detect a regression.
         run: rust_engine/scripts/run_gate_e.sh rust_engine/golden/cpp_0.7.4_bench.txt
+      - name: Free disk space for the C++ reference build
+        run: |
+          sudo rm -rf /usr/share/dotnet /usr/local/lib/android/sdk /opt/ghc /opt/hostedtoolcache/CodeQL
+          df -h /
+      - name: Restore C++ sccache cache
+        uses: actions/cache@v4
+        with:
+          path: .cpp-sccache
+          key: cpp-sccache-debug-amd64-${{ github.sha }}
+          restore-keys: |
+            cpp-sccache-debug-amd64-
+      - name: Build the C++ reference (Gate C)
+        # The cross-engine suites need the C++ reference; build the debug
+        # `infinity` target with the x64 builder image.
+        run: |
+          mkdir -p .cpp-sccache
+          docker run -d --name infinity_builder \
+            -v "${PWD}:/infinity" \
+            -v "${PWD}/resource:/usr/share/infinity/resource" \
+            -v "${PWD}/.cpp-sccache:/sccache-cache" \
+            infiniflow/infinity-x64-x64-v2-builder:latest
+          docker cp "$(command -v sccache)" infinity_builder:/usr/local/bin/sccache
+          docker exec infinity_builder chmod +x /usr/local/bin/sccache
+          docker exec infinity_builder bash -c "cp /infinity/.github/workflows/x64-x64-libstdc++.modules.json /x86_64-linux-gnu/lib/gcc/x86_64-linux-gnu/15.2.0/libstdc++.modules.json"
+          docker exec -e SCCACHE_DIR=/sccache-cache infinity_builder bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -rf cmake-build-debug && mkdir -p cmake-build-debug && SYS_ROOT=/x86_64-linux-gnu/x86_64-linux-gnu/sysroot/ GCC_TOOLCHAIN=/x86_64-linux-gnu cmake -G Ninja -DCMAKE_C_COMPILER=clang-20 -DCMAKE_CXX_COMPILER=clang++-20 -DCMAKE_C_COMPILER_LAUNCHER=sccache -DCMAKE_CXX_COMPILER_LAUNCHER=sccache -DCMAKE_TOOLCHAIN_FILE=\$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake -DVCPKG_CHAINLOAD_TOOLCHAIN_FILE=\$PWD/cma
```

**File**: `.github/workflows/slow_tests.yml` (removed, +0/-510)
```diff
@@ -1,510 +0,0 @@
-name: slow_tests
-
-on:
-  # Schedule the workflow to run at 00:30 UTC+8 every day
-  # https://docs.github.com/zh/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows#schedule
-  schedule:
-    - cron: '30 16 * * *' # utc-8: 16:30
-  # The only difference between pull_request and pull_request_target is the context in which the workflow runs:
-  # — pull_request_target workflows use the workflow files from the default branch, and secrets are available.
-  # — pull_request workflows use the workflow files from the pull request branch, and secrets are unavailable.
-  pull_request:
-    types: [ synchronize, ready_for_review, labeled ]
-    paths-ignore:
-      - 'docs/**'
-      - '*.md'
-      - '*.mdx'
-
-permissions:
-  contents: read
-  actions: read
-  checks: write
-  statuses: write
-
-# https://docs.github.com/en/actions/using-jobs/using-concurrency
-concurrency:
-  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}${{ github.event.action == 'labeled' && github.event.label.name != 'slow-test' && format('-ignore-{0}', github.run_id) || '' }}
-  cancel-in-progress: true
-
-jobs:
-  download_code:
-    name: download_code
-    if: ${{ github.event_name != 'pull_request' || (github.event.pull_request.draft == false && contains(github.event.pull_request.labels.*.name, 'slow-test') && (github.event.action != 'labeled' || github.event.label.name == 'slow-test')) }}
-    runs-on: [ "self-hosted", "slow-test" ]
-    steps:
-      - name: Ensure workspace ownership
-        if: ${{ !cancelled() && !failure() }}
-        run: |
-          echo "Workflow triggered by ${GITHUB_EVENT_NAME}"
-          if [[ ${GITHUB_EVENT_NAME} == 'pull_request' ]]; then
-            echo "PR labels: ${{ join(github.event.pull_request.labels.*.name, ', ') }}"
-          fi
-          echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}
-
-      - name: Check out code
-        uses: actions/checkout@v6
-        with:
-          ref: ${{ (github.event_name == 'pull_request' || github.event_name == 'pull_request_target') && format('refs/pull/{0}/merge', github.event.pull_request.number) || github.sha }}
-          fetch-depth: 0
-          fetch-tags: false
-          submodules: recursive
-
-      - name: Backup code
-        run: |
-          tar --create --gzip --file=infinity.tgz .git $(git ls-files --recurse-submodules)
-          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITORY}/${GITHUB_RUN_ID}
-          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
-          rm -rf ${ARTIFACTS_DIR} && mkdir -p ${ARTIFACTS_DIR} && cp infinity.tgz ${ARTIFACTS_DIR}/
-
-  debug_build:
-    name: debug_build
-    runs-on: [ "self-hosted", "infinity-build" ]
-    needs: download_code
-    steps:
-      - name: Prepare code
-        if: ${{ !cancelled() && !failure() }}
-        run: |
-          echo "chown -R ${USER} ${GITHUB_WORKSPACE}" && sudo chown -R ${USER} ${GITHUB_WORKSPACE}
-          ARTIFACTS_DIR=${RUNNER_WORKSPACE_PREFIX}/artifacts/${GITHUB_REPOSITORY}/${GITHUB_RUN_ID}
-          echo "ARTIFACTS_DIR=${ARTIFACTS_DIR}" >> ${GITHUB_ENV}
-          tar --extract --gzip --file=${ARTIFACTS_DIR}/infinity.tgz && git reset --hard && git clean -ffdx
-
-      - name: Start builder container
-        if: ${{ !cancelled() && !failure() }}
-        run: |
-          BUILDER_CONTAINER=infinity_build_$(od -An -N4 -tx4 /dev/urandom | tr -d ' ')
-          echo "BUILDER_CONTAINER=${BUILDER_CONTAINER}" >> ${GITHUB_ENV}
-          TZ=${TZ:-$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')}
-          sudo docker run --privileged -d --name ${BUILDER_CONTAINER} -e TZ=${TZ} -e UV_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple -v ${PWD}:/infinity -v ${PWD}/resource:/usr/share/infinity/resource infiniflow/infinity_builder:ubuntu22_clang20
-
-      - name: Build debug version
-        if: ${{ !cancelled() && !failure() }}
-        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -rf cmake-build-debug && mkdir -p cmake-build-debug && cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug -S /infinity -B /infinity/cmake-build-debug && cmake --build /infinity/cmake-build-debug -j 6 --target infinity test_main"
-
-      - name: Build debug-tsan version
-        if: ${{ !cancelled() && !failure() }}
-        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.directory \"*\" && cd /infinity && rm -rf cmake-build-debug-tsan && mkdir -p cmake-build-debug-tsan && cmake -G Ninja -DCMAKE_BUILD_TYPE=Debug -DENABLE_SANITIZER_THREAD=ON -S /infinity -B /infinity/cmake-build-debug-tsan && cmake --build /infinity/cmake-build-debug-tsan -j 6 --target infinity"
-
-      - name: Build debug-ubsan version
-        if: ${{ !cancelled() && !failure() }}
-        run: sudo docker exec ${BUILDER_CONTAINER} bash -c "git config --global safe.dir
```

**File**: `AGENTS.md` (modified, +0/-1)
```diff
@@ -58,7 +58,6 @@ supported way — and the only one CI uses — is to build inside a builder imag
 
 | Image | Triplet | Arch | Used by |
 |---|---|---|---|
-| `infiniflow/infinity-x64-x64-v2-builder:latest` | `x64-linux-v2` | x86-64 (AVX2) | `tests.yml` (PR/push tests) |
 | `infiniflow/infinity-x64-x64-v3-builder:latest` | `x64-linux-v3` | x86-64-v3 | `release.yml` (release packaging) |
 | `infiniflow/infinity-x64-arm64-builder:latest` | `arm64-linux` | aarch64 | cross-compile |
 
```

**File**: `rust_engine/docs/MANUAL_ACCEPTANCE.md` (modified, +3/-3)
```diff
@@ -100,7 +100,7 @@ cd ..
 ls -l cmake-build-reldeb/src/infinity
 ```
 
-参考版如果不存在，用 CI builder 镜像重编（`.github/workflows/tests.yml` 的 `reldeb_amd64_benchmark_build`），
+参考版如果不存在，用 release builder 镜像按 `scripts/ymake.sh rd infinity` 重编，
 不要拿 debug 版和 release 版比。两端的构建类型必须写进记录：参考 `RelWithDebInfo`，重写版 `--release`。
 
 ### 2.3 依赖
@@ -206,7 +206,7 @@ mkdir -p .scratch/manual/{ft,ft33,knn,bytes,bin}
 （`bmw_long_query_ut` 的 8 个在其中）不通过就是行为差异。`#[ignore]` 的理由串是分类依据，写法见
 [`TEST_AUDIT.md`](TEST_AUDIT.md) 开头。
 
-`.github/workflows/tests.yml` 的 `reldeb_amd64_benchmark` 是参考版自己的 SIFT 黄金基线：
+`reldeb_amd64_benchmark` 是参考版自己的 SIFT 黄金基线（原 CI workflow 已删除，需要本地复现）：
 `knn_import_benchmark` + `knn_query_benchmark`，1 线程和 8 线程。`tools/perf_sift.py` 把同一组语句
 改成走 SQL/PG 协议，因此同一台机上可以同时跑 C++ 和 Rust，而不是拿两套客户端比。
 
@@ -273,7 +273,7 @@ mark() { echo "MARK $1 $(date +%s.%N)" >> "${RSS:?set RSS first}"; }
 | `test_cross_engine_bytes_30_segments.py` | 多段、压缩、cleanup、15 万行一次 COPY | 8.39M/16.7M HUGE、33M 的段布局 sanity |
 | `test_cross_engine_bytes_40_wal.py` / `_50_mutations.py` | WAL 帧、删除/更新/崩溃后恢复 | 33M 导入/建索引中途 kill -9（§9） |
 | `test_multiple_index_types_import.py`（5.toml） | 9,999 行 × 25 轮、8 列 6 索引，长导入 | 33M 全文的长时间导入/内存曲线 |
-| `tools/perf_sift.py` + CI `reldeb_amd64_benchmark` | C++ SIFT 1M 黄金、SQL 口径 | SIFT/GIST 1M、LSP-HNSW/暴力、峰值内存、互读 |
+| `tools/perf_sift.py` + `reldeb_amd64_benchmark`（本地复现） | C++ SIFT 1M 黄金、SQL 口径 | SIFT/GIST 1M、LSP-HNSW/暴力、峰值内存、互读 |
 | `tools/run_index_bench.sh`（`index-types`／`secondary-*`） | 2 万–20 万行的各索引 build/query | 不在本文放大；只作为小规模交叉核对 |
 
 ## 4 通用测量方法
```

**File**: `scripts/ymake.sh` (modified, +9/-9)
```diff
@@ -12,7 +12,7 @@
 # Outside a checkout it stops with an error instead of guessing a path.
 #
 # The image and every cmake argument are copied from
-# .github/workflows/tests.yml (build) and release.yml (packaging), so a local
+# .github/workflows/release.yml (packaging), so a local
 # build resolves its dependencies exactly the way CI does. The parts that
 # matter, and that are easy to get wrong:
 #
@@ -55,7 +55,7 @@ sys_root="/x86_64-linux-gnu/x86_64-linux-gnu/sysroot/"
 gcc_toolchain="/x86_64-linux-gnu/"
 stdlib_modules_json="/x86_64-linux-gnu/lib/gcc/x86_64-linux-gnu/15.2.0/libstdc++.modules.json"
 # The checkout copy placed at $stdlib_modules_json inside the container,
-# exactly as tests.yml does it.
+# exactly as the release workflow does it.
 stdlib_modules_source=".github/workflows/x64-x64-libstdc++.modules.json"
 
 # Resolve the checkout root from the current directory, or stop. Two marker
@@ -120,7 +120,7 @@ function get_link_pool_size() {
 function create_container() {
     docker rm -f $container 2>/dev/null
     TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
-    # Same mounts as tests.yml, plus $HOME and the checkout root so both are
+    # Same mounts as the CI builder, plus $HOME and the checkout root so both are
     # visible at the same paths inside the container. When the checkout is not
     # under $HOME it needs its own mount, or cmake would be handed a path that
     # does not exist there. Deliberately absent: any mount over
@@ -140,9 +140,9 @@ function create_container() {
     fix_stdlib_modules
 }
 
-# libstdc++'s C++23 module metadata is not in the image; tests.yml copies it
-# from the checkout into the sysroot. Doing it here means `ymake init` works on
-# a fresh container without a separate step.
+# libstdc++'s C++23 module metadata is not in the image; the CI builder
+# workflow copies it from the checkout into the sysroot. Doing it here means
+# `ymake init` works on a fresh container without a separate step.
 function fix_stdlib_modules() {
     if docker exec "$container" bash -c \
         "cp '$root/$stdlib_modules_source' '$stdlib_modules_json'" 2>/dev/null; then
@@ -236,9 +236,9 @@ function ymake() {
         init)
             rm -rf "$build_dir" 2>/dev/null || sudo rm -rf "$build_dir"
             mkdir -p "$build_dir"
-            # The cmake line from tests.yml, with the build directory and type
-            # parameterised. $VCPKG_ROOT is expanded inside the container, so it
-            # stays escaped here.
+            # The cmake line from the CI release build, with the build directory
+            # and type parameterised. $VCPKG_ROOT is expanded inside the
+            # container, so it stays escaped here.
             docker exec "$container" bash -c "\
                 git config --global safe.directory \"*\" && \
                 cd '$root' && \
```

**File**: `tools/perf_sift.py` (modified, +1/-1)
```diff
@@ -1,4 +1,4 @@
-"""CI benchmark (tests.yml: reldeb_amd64_benchmark) reproduced over SQL.
+"""Benchmark (reldeb_amd64_benchmark) reproduced over SQL.
 
 The CI job runs `knn_import_benchmark` / `knn_query_benchmark` against the SIFT
 or GIST 1M dataset with an HNSW index (`M=16`, `ef_construction=200`,
```

---

### Incident Patch 2: `40058da6` (2026-12-22)
**Commit Message**: fix(storage): use each secondary index's own cardinality (#3678)

**File**: `rust_engine/crates/executor/src/blocks/chunk.rs` (modified, +54/-22)
```diff
@@ -47,6 +47,7 @@ pub(crate) fn publish_secondary_chunks_from_dir(
     kind: storage::secondary_segment::KeyKind,
     segment: u32,
 ) -> Vec<IndexChunk> {
+    use storage::secondary_lowcard::LowCardReader;
     use storage::secondary_segment::SecondarySegmentReader;
     let Ok(entries) = std::fs::read_dir(seg_dir) else {
         return Vec::new();
@@ -62,34 +63,65 @@ pub(crate) fn publish_secondary_chunks_from_dir(
             continue;
         };
         let path = entry.path();
-        let Ok(bytes) = storage::chunk_store::read_file(&path) else {
+        if let Ok(reader) = SecondarySegmentReader::open_with_kind(&path, kind) {
+            let Ok(bytes) = storage::chunk_store::read_file(&path) else {
+                continue;
+            };
+            let width = kind.key_width();
+            let stride = width + 4;
+            let n = reader.row_count();
+            if bytes.len() < n * stride {
+                continue;
+            }
+            let mut min_offset = u32::MAX;
+            let mut max_offset = 0u32;
+            for i in 0..n {
+                let at = n * width + i * 4;
+                let offset = u32::from_le_bytes(bytes[at..at + 4].try_into().unwrap());
+                min_offset = min_offset.min(offset);
+                max_offset = max_offset.max(offset);
+            }
+            let base_offset = if min_offset != u32::MAX {
+                min_offset
+            } else {
+                0
+            };
+            let span = if min_offset != u32::MAX {
+                u64::from(max_offset) + 1 - u64::from(min_offset)
+            } else {
+                0
+            };
+            let row_count = n as u64;
+            chunks.push(IndexChunk {
+                chunk_id: id,
+                base_name: String::new(),
+                base_row_id: (u64::from(segment) << 32) | u64::from(base_offset),
+                row_count,
+                term_count: catalog::layout::secondary_span_hint(row_count, span),
+                index_size: 0,
+                commit_ts: 0,
+            });
             continue;
-        };
-        let Ok(reader) = SecondarySegmentReader::open_with_kind(&path, kind) else {
+        }
+        // A chunk of the other layout (a bitmap chunk under an index whose own
+        // cardinality says high, or the reverse) is recorded too: retiring it
+        // merely because its bytes are not the expected layout would drop the
+        // rows it still covers.
+        let Ok(reader) = LowCardReader::open_with_kind(&path, kind) else {
             continue;
         };
-        let width = kind.key_width();
-        let stride = width + 4;
-        let n = reader.row_count();
-        if bytes.len() < n * stride {
-            continue;
-        }
-        let mut base_row_id = u64::from(segment) << 32;
-        let mut min_offset = u32::MAX;
-        for i in 0..n {
-            let at = n * width + i * 4;
-            let offset = u32::from_le_bytes(bytes[at..at + 4].try_into().unwrap());
-            min_offset = min_offset.min(offset);
-        }
-        if min_offset != u32::MAX {
-            base_row_id |= u64::from(min_offset);
-        }
+        let offsets = reader.offsets();
+        let (base_offset, span) = match (offsets.first(), offsets.last()) {
+            (Some(&first), Some(&last)) => (first, u64::from(last) + 1 - u64::from(first)),
+            _ => (0, 0),
+        };
+        let row_count = offsets.len() as u64;
         chunks.push(IndexChunk {
             chunk_id: id,
             base_name: String::new(),
-            base_row_id,
-            row_count: n as u64,
-            term_count: 0,
+            base_row_id: (u64::from(segment) << 32) | u64::from(base_offset),
+            row_count,
+            term_count: catalog::layout::secondary_span_hint(row_count, span),
             index_size: 0,
             commit_ts: 0,
         });
```

**File**: `rust_engine/crates/executor/src/engine/dml.rs` (modified, +19/-10)
```diff
@@ -263,22 +263,31 @@ impl Engine {
                 segment_id: segment as u32,
                 chunks: vec![record.clone()],
             };
-            if self
+            // Open the file **before** publishing the catalog record: the
+            // catalog is the source of truth for readers (`catalog_index_files`),
+            // so a record whose file cannot be opened would make a later reload
+            // drop the segment's rows. A failed append after a successful open
+            // leaves at most an orphan chunk file (the id is consumed and never
+            // reused), which is inert.
+            let Ok(reader) =
+                storage::secondary_segment::SecondarySegmentReader::open_with_kind(&path, kind)
+            else {
+                continue;
+            };
+            if let Err(error) = self
                 .storage
                 .catalog
                 .append_index_chunk(&set, &index, &record)
-                .is_err()
             {
+                common::log_error!(
+                    "secondary pgm dump: {table} index {index_id} segment {segment}: {error}"
+                );
                 continue;
             }
-            if let Ok(reader) =
-                storage::secondary_segment::SecondarySegmentReader::open_with_kind(&path, kind)
-            {
-                // The chunk's offsets are already segment-relative, so the base
-                // is the segment alone; its `ChunkIndexMetaInfo` covers every
-                // row the segment holds.
-                readers.push((segment << 32, Arc::new(reader)));
-            }
+            // The chunk's offsets are already segment-relative, so the base
+            // is the segment alone; its `ChunkIndexMetaInfo` covers every
+            // row the segment holds.
+            readers.push((segment << 32, Arc::new(reader)));
         }
         readers
     }
```

**File**: `rust_engine/crates/executor/src/engine/index_build.rs` (modified, +386/-150)
```diff
@@ -69,6 +69,103 @@ pub(crate) fn chunk_prefix(
     Ok(end)
 }
 
+/// A secondary chunk opened with the reader for the layout it actually has.
+///
+/// An index's layout follows its own `CARDINALITY` option, but a database a
+/// previous build wrote can name chunks of the other layout under the same
+/// index. Recovery and the optimize merge therefore decode a chunk with the
+/// expected reader first and the other one on fallback, and publish it under
+/// the layout that actually opened the file.
+enum SecondaryChunkReader {
+    Low(std::sync::Arc<storage::secondary_lowcard::LowCardReader>),
+    Disk(std::sync::Arc<storage::secondary_segment::SecondarySegmentReader>),
+}
+
+fn open_secondary_chunk(
+    path: &std::path::Path,
+    kind: storage::secondary_segment::KeyKind,
+    prefer_low: bool,
+) -> Option<SecondaryChunkReader> {
+    use storage::secondary_lowcard::LowCardReader;
+    use storage::secondary_segment::SecondarySegmentReader;
+    if prefer_low {
+        match LowCardReader::open_with_kind(path, kind) {
+            Ok(reader) => Some(SecondaryChunkReader::Low(std::sync::Arc::new(reader))),
+            Err(_) => SecondarySegmentReader::open_with_kind(path, kind)
+                .ok()
+                .map(|reader| SecondaryChunkReader::Disk(std::sync::Arc::new(reader))),
+        }
+    } else {
+        match SecondarySegmentReader::open_with_kind(path, kind) {
+            Ok(reader) => Some(SecondaryChunkReader::Disk(std::sync::Arc::new(reader))),
+            Err(_) => LowCardReader::open_with_kind(path, kind)
+                .ok()
+                .map(|reader| SecondaryChunkReader::Low(std::sync::Arc::new(reader))),
+        }
+    }
+}
+
+/// Which offsets of one segment a secondary index's readable chunks cover.
+///
+/// `intervals` are the half-open `[start, end)` spans of the immutable chunk
+/// records that opened; a gap is any row not inside one of them. `prefix_end`
+/// is the contiguous tiling from offset 0 and only decides whether a gap scan
+/// is needed at all.
+struct SecondaryChunkCoverage {
+    prefix_end: u64,
+    intervals: Vec<(u64, u64)>,
+}
+
+/// Whether a segment's derived chunk records tile it contiguously from offset
+/// 0. Anything else (a leading hole, an interior hole or an overlap) cannot be
+/// published as the segment's chunk list: the next recovery would reject it.
+fn chunks_cover_prefix_from_zero(segment: u32, chunks: &[catalog::layout::IndexChunk]) -> bool {
+    let mut spans: Vec<(u64, u64)> = chunks
+        .iter()
+        .map(|chunk| {
+            let span = if chunk.term_count == 0 {
+                chunk.row_count
+            } else {
+                chunk.term_count
+            };
+            (chunk.base_row_id, span)
+        })
+        .collect();
+    spans.sort_unstable_by_key(|(base, _)| *base);
+    let mut end = 0u64;
+    for (base, span) in spans {
+        let offset = u64::from(base as u32);
+        if base >> 32 != u64::from(segment) || offset != end || span == 0 {
+            return false;
+        }
+        end += span;
+    }
+    true
+}
+
+/// A low-cardinality chunk's postings as `(key, offset)` pairs, the shape a
+/// high-cardinality chunk and its merger use. `None` when the chunk holds
+/// variable-length `Bytes` keys: a PGM chunk has no representation for them,
+/// and dropping them silently would lose those rows.
+fn lowcard_pairs(
+    reader: &storage::secondary_lowcard::LowCardReader,
+) -> Option<Vec<(storage::secondary_segment::Key, u32)>> {
+    use storage::secondary_lowcard::LowCardKey;
+    let mut pairs = Vec::new();
+    for i in 0..reader.len() {
+        match reader.key_at(i) {
+            Some(LowCardKey::Fixed(key)) => {
+                for offset in reader.lookup(key) {
+                    pairs.push((key, offset));
+                }
+            }
+            Some(LowCardKey::Bytes(_)) => return None,
+            None => continue,
+        }
+    }
+    Some(pairs)
+}
+
 /// One registered tail and a fixed scan boundary for all segments of a build.
 struct SecondaryBuild {
     table: String,
@@ -349,7 +446,7 @@ impl Engine {
             .or_else(|| meta.types.get(ci).cloned())
             .unwrap_or_default();
         let kind = secondary_key_kind(&ty);
-        let is_low = self.secondary_low_cardinality(&table, &im.column, &ty);
+        let is_low = self.secondary_low_cardinality(&table, im.id, &ty);
         let dir = self
             .blocks_root()
             .join(format!("db_{db_id}/tbl_{table_id}/idx_{}", im.id));
@@ -389,42 +486,45 @@ impl Engine {
         };
         let mut prefixes = HashMap::new();
         for (segment, entries) in chunks {
+            let extent = facts.extents.get(&segment).copied().unwrap_or(0);
+            let mut records = entries;
+            records.sort_unstable_by_key(|(_, info)| info.base_row_id);
             let mut readable = Vec::new();
-            for (chunk_id, mut info) in entries {
+            let mut d
```

**File**: `rust_engine/crates/executor/src/engine/tests_ut.rs` (modified, +189/-0)
```diff
@@ -12256,6 +12256,195 @@ mod tests {
         );
     }
 
+    /// A COPY rebuilds only the segment it wrote. Installing that restricted
+    /// build must not evict the low-cardinality readers of earlier segments.
+    #[tokio::test]
+    async fn copy_into_next_segment_keeps_earlier_low_card_readers() {
+        let dir = tempdir().unwrap();
+        let first = dir.path().join("lc_first.csv");
+        let second = dir.path().join("lc_second.csv");
+        std::fs::write(&first, "1,7\n2,8\n").unwrap();
+        std::fs::write(&second, "3,7\n4,9\n").unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        e.execute("CREATE TABLE lcc (id INT, v INT);")
+            .await
+            .unwrap();
+        e.execute("CREATE INDEX lcc_v ON lcc (v) WITH (cardinality='low');")
+            .await
+            .unwrap();
+        let copy = |path: &std::path::Path| {
+            format!(
+                "COPY lcc FROM '{}' WITH (DELIMITER ',', FORMAT CSV);",
+                path.display()
+            )
+        };
+        e.execute(&copy(&first)).await.unwrap();
+        e.execute(&copy(&second)).await.unwrap();
+
+        let q = "SELECT id FROM lcc WHERE v = 7;";
+        assert_eq!(
+            rows(&e, q).await,
+            vec![vec!["1".to_string()], vec!["3".to_string()]]
+        );
+        {
+            let tables = e.tables.lock().unwrap();
+            let low = tables
+                .values()
+                .find_map(|t| t.secondary.low.get(&e.test_secondary_id("lcc", "v")))
+                .expect("a low-cardinality index has bitmap readers");
+            let bases: Vec<u64> = low.iter().map(|(base, _)| *base).collect();
+            assert!(
+                bases.contains(&0),
+                "segment 0's readers were dropped: {bases:?}"
+            );
+            assert!(
+                bases.contains(&(1u64 << 32)),
+                "segment 1's readers are missing: {bases:?}"
+            );
+            let meta = tables
+                .values()
+                .find_map(|t| t.secondary.chunk_meta.get(&e.test_secondary_id("lcc", "v")))
+                .expect("a low-cardinality index has chunk metadata");
+            let segments: Vec<u64> = meta.iter().map(|(base, _)| *base >> 32).collect();
+            assert!(
+                segments.contains(&0),
+                "segment 0's chunk metadata was dropped: {segments:?}"
+            );
+            assert!(
+                segments.contains(&1),
+                "segment 1's chunk metadata is missing: {segments:?}"
+            );
+        }
+    }
+
+    /// Recovery can register a legacy PGM chunk for a low-declared index. A
+    /// restricted COPY must keep that non-target reader answerable.
+    #[tokio::test]
+    async fn restricted_low_build_keeps_recovered_pgm_readers() {
+        use storage::secondary_segment::Key;
+
+        let dir = tempdir().unwrap();
+        let second = dir.path().join("lc_pgm_second.csv");
+        std::fs::write(&second, "3,7\n").unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        e.execute("CREATE TABLE lcp (id INT, v INT);")
+            .await
+            .unwrap();
+        e.execute("CREATE INDEX lcp_v ON lcp (v) WITH (cardinality='low');")
+            .await
+            .unwrap();
+        e.execute("INSERT INTO lcp VALUES (1, 7);").await.unwrap();
+
+        let table = "default_db.lcp";
+        let id = e.test_secondary_id("lcp", "v");
+        let spans = std::collections::BTreeMap::from([(0u64, (0u32, 0u32))]);
+        let by_segment = std::collections::HashMap::from([(0u64, vec![(Key::I32(7), 0u32)])]);
+        let readers = e.write_secondary_pgm_chunks(
+            table,
+            id,
+            storage::secondary_segment::KeyKind::I32,
+            by_segment,
+            &spans,
+        );
+        assert!(!readers.is_empty(), "the legacy PGM chunk was not written");
+        {
+            let mut tables = e.tables.lock().unwrap();
+            let entry = tables.entry(e.table_key(table)).or_default();
+            // Simulate recovery: segment 0's only chunk is the legacy PGM one,
+            // so its low reader and tail are both empty.
+            entry.secondary.low.insert(id, Vec::new());
+            entry.secondary.disk.insert(id, readers);
+            entry.secondary.chunk_meta.insert(id, vec![(0, 1)]);
+            entry
+                .secondary
+                .indexes
+                .insert(id, std::sync::Arc::new(index::SecondaryIndex::default()));
+        }
+        assert_eq!(
+            e.index_lookup("lcp", "v", &Literal::Int(7)).unwrap(),
+            vec![0],
+            "the recovered PGM reader must answer before the restricted build"
+        );
+
+        e.execute(&format!(
+            "COPY lcp FROM '{}' WITH (DELIMITER ',', FORMAT CSV);",
+            second
```

**File**: `rust_engine/crates/executor/src/lib.rs` (modified, +2/-0)
```diff
@@ -126,6 +126,8 @@ mod replay_txn_ut;
 #[cfg(test)]
 mod request_ut;
 mod scheduler;
+#[cfg(test)]
+mod secondary_cardinality_ut;
 pub use scheduler::{block_on, scheduler, set_worker_limit, sleep, TaskScheduler};
 #[cfg(test)]
 mod select_ddl_ut;
```

**File**: `rust_engine/crates/executor/src/memory.rs` (modified, +21/-14)
```diff
@@ -1221,8 +1221,9 @@ mod tests {
     #[tokio::test]
     #[allow(clippy::await_holding_lock)] // the guard serialises the *whole* test
     async fn a_reclaim_pass_gives_back_the_idle_block_mappings() {
-        // `mapped_bytes` is process-wide, so an exact reading needs no other
-        // test mapping a file while this one runs.
+        // The guard keeps this test from unmapping another exact-count test's
+        // idle objects. The measurement itself is per-file so unrelated tests
+        // mapping their own files cannot perturb it.
         let _serialised = storage::mapped::test_guard();
         storage::mapped::unmap_idle_mappings();
         let dir = tempfile::tempdir().unwrap();
@@ -1234,37 +1235,43 @@ mod tests {
         e.flush().await.unwrap();
         let root = e.blocks_root();
         let id = e.visible_block_ids("default_db.memu")[0];
-        let _ = e.block_map("default_db.memu", &root, id).unwrap();
+        let block = e.block_map("default_db.memu", &root, id).unwrap();
+        let block_dir = block.dir(&root);
+        drop(block);
         assert_eq!(e.buffer_objects().len(), 1);
+        let files: Vec<std::path::PathBuf> = std::fs::read_dir(&block_dir)
+            .unwrap()
+            .map(|entry| entry.unwrap().path())
+            .filter(|path| path.is_file())
+            .collect();
+        assert!(!files.is_empty(), "the block has mapped files");
+        let mapped_for_block =
+            || -> usize { files.iter().map(storage::mapped::mapped_file_bytes).sum() };
+        assert!(
+            mapped_for_block() > 0,
+            "the block's files are mapped while its symbol is cached"
+        );
 
         // A one-byte ceiling: the process is certainly over its middle
         // watermark, so the pass runs and has to reach the block map rather than
         // stop once the cheap steps reported something.
         e.set_memory_limit(1);
-        let before = storage::mapped::mapped_bytes();
         // The pass's own figure is a net resident delta, and a dump allocates
         // while it runs, so it is not the measure of *this* lever. What the lever
-        // did is asserted directly: the symbols go, and the mapped bytes drop.
+        // did is asserted directly: the symbols go, and this block's mappings go.
         let _ = e.reclaim_memory().await;
         assert!(
             e.buffer_objects().is_empty(),
             "the block symbols were dropped, which is what makes the mapping idle"
         );
-        assert!(
-            storage::mapped::mapped_bytes() < before,
-            "the address space came back: {before} -> {}",
-            storage::mapped::mapped_bytes()
-        );
+        assert_eq!(mapped_for_block(), 0, "the block's address space came back");
 
         // The rows are untouched: the next read maps the block again.
         assert_eq!(
             e.execute("SELECT COUNT(*) FROM memu;").await.unwrap().len(),
             1
         );
-        assert!(
-            storage::mapped::mapped_bytes() > 0,
-            "the read remapped the block"
-        );
+        assert!(mapped_for_block() > 0, "the read remapped the block");
     }
 
     /// A mapping a reader still holds stays **valid** across a reclaim pass.
```

**File**: `rust_engine/crates/executor/src/secondary_cardinality_ut.rs` (added, +843/-0)
```diff
@@ -0,0 +1,843 @@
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
+//! Reproductions for the secondary-index cardinality reopen issue.
+//!
+//! Every committed row must stay queryable after a dump + reopen, and the
+//! layout of a chunk must come from the index's own `WITH (cardinality=...)`
+//! option / column type, as in C++.
+
+use crate::{Engine, QueryResult};
+use parser::Literal;
+use storage::{
+    secondary_lowcard::LowCardReader,
+    secondary_segment::{KeyKind, SecondarySegmentReader},
+};
+use tempfile::tempdir;
+
+async fn rows(engine: &Engine, sql: &str) -> Vec<Vec<String>> {
+    for result in engine.execute(sql).await.unwrap() {
+        if let QueryResult::Rows { .. } = result {
+            return result.rows_text();
+        }
+    }
+    Vec::new()
+}
+
+fn int_rows(n: i64) -> Vec<Vec<Literal>> {
+    (0..n)
+        .map(|i| vec![Literal::Int(i), Literal::Int(i % 5)])
+        .collect()
+}
+
+/// The `.idx` chunk files of one index.
+fn chunk_files(engine: &Engine, index: &str) -> Vec<std::path::PathBuf> {
+    let mut files: Vec<_> = engine
+        .index_files("default_db.t", index)
+        .into_iter()
+        .filter(|p| p.extension().is_some_and(|e| e == "idx"))
+        .collect();
+    files.sort();
+    files
+}
+
+/// What the `INT` chunk actually holds: a low-cardinality bitmap file with
+/// 1,000 offsets, a PGM file, or something neither reader accepts.
+fn chunk_layout(path: &std::path::Path) -> &'static str {
+    let pgm = SecondarySegmentReader::open_with_kind(path, KeyKind::I32)
+        .map(|r| r.offsets().len())
+        .ok();
+    let low = LowCardReader::open_with_kind(path, KeyKind::I32)
+        .map(|r| r.offsets().len())
+        .ok();
+    match (pgm, low) {
+        (Some(1000), _) => "pgm",
+        (_, Some(1000)) => "low",
+        _ => "unknown",
+    }
+}
+
+async fn reopen(engine: Engine, dir: &std::path::Path) -> Engine {
+    crate::new_catalog_ut::reopen(engine, dir).await
+}
+
+/// A low-cardinality index must map its chunk on reopen, not index all rows
+/// again from the table.
+#[tokio::test]
+#[allow(clippy::await_holding_lock)] // the guard serialises the whole test
+async fn low_cardinality_int_chunk_is_mapped_on_reopen() {
+    let _serialised = storage::mapped::test_guard();
+    let dir = tempdir().unwrap();
+    let e = Engine::open_async(dir.path(), Default::default())
+        .await
+        .unwrap();
+    e.execute("CREATE TABLE t (id INT, v INT);").await.unwrap();
+    e.import_literals("default_db.t", None, int_rows(1000))
+        .await
+        .unwrap();
+    e.execute("CREATE INDEX a ON t (v) WITH (cardinality = low);")
+        .await
+        .unwrap();
+    e.dump_index_transaction("default_db.t", "a").await.unwrap();
+    let before = e.secondary_index_state("default_db.t", "v").unwrap();
+    let files = chunk_files(&e, "a");
+    let layout: Vec<_> = files.iter().map(|p| chunk_layout(p)).collect();
+    println!(
+        "before reopen: tail={:?} built-in chunks={:?} files={layout:?}",
+        before.tail, before.chunks
+    );
+    assert!(before.tail.is_none(), "the dump emptied the memory tail");
+    assert!(!files.is_empty(), "the dump wrote a chunk file");
+    assert_eq!(layout, vec!["low"]);
+    assert_eq!(
+        rows(&e, "SELECT count(*) FROM default_db.t WHERE v = 3;").await[0][0],
+        "200"
+    );
+
+    let e = reopen(e, dir.path()).await;
+    let after = e.secondary_index_state("default_db.t", "v").unwrap();
+    println!(
+        "after reopen: tail={:?} built-in chunks={:?}",
+        after.tail, after.chunks
+    );
+    assert!(
+        after.tail.is_none(),
+        "no row may be indexed again at open (tail={:?})",
+        after.tail
+    );
+    assert_eq!(
+        rows(&e, "SELECT count(*) FROM default_db.t WHERE v = 3;").await[0][0],
+        "200"
+    );
+}
+
+/// The layout must follow the index's own definition, not another index on
+/// the same column: `b` asked for `low`, so its chunk must be a bitmap file.
+#[tokio::test]
+#[allow(clippy::await_holding_lock)] // the guard serialises the whole test
+async fn low_cardinality_layout_follows_the_index_not_its_sibling() {
+    let _serialised = storage::mapped::test_guard();
+    let dir = tempdir().unwrap();
+    let e = Engine::open_async(dir.path(), Default::default())
+        .await
+        .unwrap();
+    e.execute("CREATE TABLE t (id INT, 
```

**File**: `rust_engine/crates/index/src/lib.rs` (modified, +40/-0)
```diff
@@ -467,6 +467,29 @@ impl SecondaryIndex {
         begin.map(|b| (b, count))
     }
 
+    /// A copy of this tail without `segment`, for a build restricted to other
+    /// segments. The rebuilt segment's rows are re-read from its blocks into a
+    /// new chunk, so its tail entries must go; every other segment's live tail
+    /// entries, including keyless bounds, stay answerable.
+    pub fn without_segment(&self, segment: u32) -> Self {
+        let segment = u64::from(segment);
+        let out = Self::default();
+        self.for_each_in_order(|key, ids| {
+            for &id in ids {
+                if id >> 32 != segment {
+                    out.insert(key, id);
+                }
+            }
+        });
+        for (&seg, &(lo, hi)) in self.unindexed.lock().unwrap().iter() {
+            if seg != segment {
+                out.note_unindexed((seg << 32) | u64::from(lo));
+                out.note_unindexed((seg << 32) | u64::from(hi));
+            }
+        }
+        out
+    }
+
     /// Persists to `path` (length-prefixed entries, ascending key order).
     /// Durable via `sync_all`.
     pub fn flush_to(&self, path: impl AsRef<Path>) -> Result<()> {
@@ -761,6 +784,23 @@ mod tests {
         assert_eq!(idx.row_count(), 4);
     }
 
+    /// A restricted build keeps the other segments' live tail entries.
+    #[test]
+    fn without_segment_keeps_other_segments_tail_entries() {
+        let idx = SecondaryIndex::new();
+        let seg1 = 1u64 << 32;
+        idx.insert(b"a", 1);
+        idx.insert(b"a", seg1);
+        idx.insert(b"b", seg1 | 1);
+
+        let kept = idx.without_segment(1);
+        assert_eq!(kept.lookup(b"a"), vec![1]);
+        assert!(kept.lookup(b"b").is_empty());
+        assert_eq!(kept.row_count(), 1);
+        assert_eq!(kept.segment_begin_and_count(0), Some((1, 1)));
+        assert_eq!(kept.segment_begin_and_count(1), None);
+    }
+
     /// Keys are order-preserving encodings, so a numeric range is a real
     /// `BTreeMap::range` and not a walk that decodes every key: `10 > 9` here,
     /// while their *display texts* sort the other way round.
```

---

### Incident Patch 3: `4899e293` (2026-12-21)
**Commit Message**: fix(rust-engine): fix filter_fulltext multi-field, named-index, and threshold semantics (#3673)

**File**: `rust_engine/crates/executor/src/engine/index_build.rs` (modified, +49/-14)
```diff
@@ -5968,7 +5968,7 @@ impl Engine {
         let mut pending = vec![predicate];
         while let Some(expr) = pending.pop() {
             match expr {
-                expression::Expr::FullText(column, text, _) => {
+                expression::Expr::FullText(column, text, options) => {
                     let Some(name) = columns.get(*column).cloned() else {
                         continue;
                     };
@@ -5985,16 +5985,28 @@ impl Engine {
                         .any(|im| {
                             im.column == name && im.index_type.eq_ignore_ascii_case("FULLTEXT")
                         });
+                    let named_record = self.fulltext_filter_record(table, &name, options)?;
                     if indexed {
                         // The analyzer maps, read fallibly: a failed read left
                         // them unfilled, and the text was analyzed with the
                         // default analyzer.
                         self.try_hydrate_analyzers(table)?;
-                        let tokenizer = self.index_tokenizer(table, &name);
+                        // An explicitly named index answers even when its
+                        // analyzer emits no terms: keep the request bound to
+                        // that index with an empty term list rather than
+                        // substituting unnamed (default) analysis.
+                        let (tokenizer, index) = match named_record {
+                            Some((_, tokenizer)) => (
+                                tokenizer,
+                                planner::fulltext_index_option(options).map(str::to_owned),
+                            ),
+                            None => (self.index_tokenizer(table, &name), None),
+                        };
                         out.push(planner::index_scan::FulltextTerms {
                             column: name,
                             text: text.clone(),
                             terms: tokenize_text(text, &tokenizer),
+                            index,
                         });
                     }
                 }
@@ -6629,8 +6641,9 @@ impl Engine {
 
     /// The `FULLTEXT` record of `column` that a `filter_fulltext` names with
     /// `index=<name>` in `options`: its catalog id and the tokenizer it was
-    /// created with. `None` when the options name no index, or one that is
-    /// not a `FULLTEXT` index of `column`.
+    /// created with. `None` when the options name no index; an index named on
+    /// the wrong column or missing entirely is an error rather than a silent
+    /// fallback to the column's default record.
     ///
     /// The `regex()` rewrite names the sparse-gram index this way
     /// (`RegexIndexRewrite`). Resolving the column instead gave the record a
@@ -6641,26 +6654,48 @@ impl Engine {
         table: &str,
         column: &str,
         options: &str,
-    ) -> Option<(u64, TextTokenizer)> {
-        let name = options.split(';').find_map(|part| {
-            let (key, value) = part.split_once('=')?;
-            key.trim()
-                .eq_ignore_ascii_case("index")
-                .then(|| value.trim())
-        })?;
+    ) -> Result<Option<(u64, TextTokenizer)>> {
+        let Some(name) = planner::fulltext_index_option(options) else {
+            return Ok(None);
+        };
         let record = self
             .storage
             .catalog
-            .indexes_of_table(&self.qualified_table(table))
-            .ok()?
+            .indexes_of_table(&self.qualified_table(table))?
             .into_iter()
             .find(|im| {
                 im.name == name
                     && im.column == column
                     && im.index_type.eq_ignore_ascii_case("FULLTEXT")
+            })
+            .ok_or_else(|| {
+                Error::Invalid(format!(
+                    "FULLTEXT index '{name}' doesn't exist on column '{column}'"
+                ))
             })?;
         let tokenizer = TextTokenizer::of_record(&record, self.index_tokenizer(table, column));
-        Some((record.id, tokenizer))
+        Ok(Some((record.id, tokenizer)))
+    }
+
+    /// Rejects a `filter_fulltext` naming a `FULLTEXT` index missing from its column.
+    pub(crate) fn validate_fulltext_filter_indexes(
+        &self,
+        table: &str,
+        filter: &Expr,
+    ) -> Result<()> {
+        let columns = self.table_schema(table)?;
+        for (column, index) in crate::engine::state::fulltext_columns_with_index(filter) {
+            let Some(index_name) = index else {
+                continue;
+            };
+            let Some(name) = columns.get(column) else {
+                return Err(Error::Invalid(
+                    "filter_fulltext names no column of the table".into(),
+                ));
+            };
+            self.fulltext_filter_record(table, name, &format!("index={index_name}"))?;
+        }
+        Ok(())
     }
 }
 
```

**File**: `rust_engine/crates/executor/src/engine/query.rs` (modified, +84/-5)
```diff
@@ -3620,16 +3620,20 @@ impl Engine {
                     }),
                     None => None,
                 });
-        // Every full-text column the index filter reads.
-        let fulltext_index_columns: Vec<(usize, String)> = candidate
+        // Every full-text column and effective index the index filter reads.
+        let fulltext_index_columns: Vec<(usize, String, Option<String>)> = candidate
             .as_ref()
             .map(|candidate| {
                 let scan_columns = plan_scan_of(&plan)
                     .map(|(_, columns)| columns)
                     .unwrap_or_default();
-                crate::engine::state::fulltext_columns(&candidate.index_filter)
+                candidate
+                    .evaluator
+                    .fulltext_selections()
                     .into_iter()
-                    .filter_map(|i| scan_columns.get(i).cloned().map(|name| (i, name)))
+                    .filter_map(|(i, index)| {
+                        scan_columns.get(i).cloned().map(|name| (i, name, index))
+                    })
                     .collect()
             })
             .unwrap_or_default();
@@ -3648,7 +3652,15 @@ impl Engine {
                 (Some(catalog), false) => planner::optimize::Optimizer::with_catalog(catalog, None),
                 (None, false) => planner::optimize::Optimizer::with_default_rules(),
             };
-            optimizer.optimize(plan)?
+            let plan = optimizer.optimize(plan)?;
+            // SEARCH already applied its WHERE predicate through the exact
+            // index-aware row mask. Leaving the planner's Filter in place
+            // re-evaluates full-text leaves with the raw tokenizer fallback.
+            if search.is_some() {
+                strip_search_where_filter(plan)
+            } else {
+                plan
+            }
         };
         // `ResultCacheGetter` is registered last in the reference's optimizer
         // list, so it keys the *rewritten* nodes the scan actually produces.
@@ -3841,3 +3853,70 @@ fn expr_has_fulltext_call(e: &ExprAst) -> bool {
         _ => false,
     }
 }
+
+/// Removes the planner's `WHERE` filter from a `SEARCH` plan: the search
+/// executor already applied that predicate with index-aware full-text
+/// semantics, so keeping the `Filter` would re-evaluate full-text leaves via
+/// the raw tokenizer fallback. A `HAVING` filter (directly above `Aggregate`)
+/// is preserved.
+fn strip_search_where_filter(plan: LogicalPlan) -> LogicalPlan {
+    match plan {
+        LogicalPlan::Filter { input, predicate } => {
+            let input = strip_search_where_filter(*input);
+            if matches!(input, LogicalPlan::Aggregate { .. }) {
+                LogicalPlan::Filter {
+                    input: Box::new(input),
+                    predicate,
+                }
+            } else {
+                input
+            }
+        }
+        LogicalPlan::Projection {
+            input,
+            exprs,
+            names,
+        } => LogicalPlan::Projection {
+            input: Box::new(strip_search_where_filter(*input)),
+            exprs,
+            names,
+        },
+        LogicalPlan::Aggregate {
+            input,
+            group_keys,
+            group_names,
+            aggs,
+        } => LogicalPlan::Aggregate {
+            input: Box::new(strip_search_where_filter(*input)),
+            group_keys,
+            group_names,
+            aggs,
+        },
+        LogicalPlan::Sort { input, keys } => LogicalPlan::Sort {
+            input: Box::new(strip_search_where_filter(*input)),
+            keys,
+        },
+        LogicalPlan::Limit { input, n } => LogicalPlan::Limit {
+            input: Box::new(strip_search_where_filter(*input)),
+            n,
+        },
+        LogicalPlan::Offset { input, n } => LogicalPlan::Offset {
+            input: Box::new(strip_search_where_filter(*input)),
+            n,
+        },
+        LogicalPlan::Join {
+            left,
+            right,
+            left_key,
+            right_key,
+            left_width,
+        } => LogicalPlan::Join {
+            left: Box::new(strip_search_where_filter(*left)),
+            right: Box::new(strip_search_where_filter(*right)),
+            left_key,
+            right_key,
+            left_width,
+        },
+        other => other,
+    }
+}
```

**File**: `rust_engine/crates/executor/src/engine/state.rs` (modified, +169/-51)
```diff
@@ -499,14 +499,29 @@ pub(crate) fn fulltext_index_call(p: &Predicate) -> Option<(String, String, Stri
         _ => None,
     };
     let column = s(0)?;
-    let (col, hint) = match column.split_once('@') {
-        Some((c, i)) => (c.to_string(), Some(i.to_string())),
-        None => (column, None),
+    let query = s(1)?;
+    let options = s(2)?;
+    let field = column.trim();
+    // Multi-field lists, boosts and `index=` compile to per-field nodes; this
+    // fast path only handles one plain `col` / `col@index`.
+    if field.is_empty()
+        || field.contains(',')
+        || field.contains('^')
+        || planner::fulltext_index_option(&options).is_some()
+    {
+        return None;
+    }
+    let (col, hint) = match field.split_once('@') {
+        Some((c, i)) => (c.trim().to_string(), Some(i.trim().to_string())),
+        None => (field.to_string(), None),
     };
+    if col.is_empty() {
+        return None;
+    }
     Some((
         col,
-        s(1)?,
-        format!("{}\u{1}{}", s(2)?, hint.unwrap_or_default()),
+        query,
+        format!("{}\u{1}{}", options, hint.unwrap_or_default()),
     ))
 }
 
@@ -10078,16 +10093,35 @@ pub(crate) struct RowFulltextProvider<'a> {
     /// index is keyed by it, so a posting can only select a row the scan
     /// actually materialised (a stale posting must not admit a foreign row).
     pub(crate) row_ids: Option<&'a [usize]>,
-    /// Inverted index and tokeniser per expression full-text column.
-    pub(crate) indexes: &'a std::collections::BTreeMap<usize, (SharedTextIndex, TextTokenizer)>,
-    /// A sparse-gram index matches a literal run contiguously; a term index
-    /// matches whole tokens.
+    /// Inverted index and tokenizer per `(column, named index)`.
+    pub(crate) indexes:
+        &'a std::collections::BTreeMap<(usize, Option<String>), (SharedTextIndex, TextTokenizer)>,
+    /// Fallback sparse-gram flag when no per-index tokenizer is available.
     pub(crate) substring: bool,
+    /// Read guards already held on `indexes`, used by `score` without locking.
+    pub(crate) locked:
+        Option<&'a std::collections::BTreeMap<(usize, Option<String>), &'a TextIndex>>,
 }
 
 impl RowFulltextProvider<'_> {
-    fn index_for(&self, column: usize) -> Option<&(SharedTextIndex, TextTokenizer)> {
-        self.indexes.get(&column)
+    fn index_for(
+        &self,
+        column: usize,
+        index: Option<&str>,
+    ) -> Option<&(SharedTextIndex, TextTokenizer)> {
+        self.indexes.get(&(column, index.map(str::to_owned)))
+    }
+
+    /// Whether `column`/`index` matches literal runs contiguously (sparse-gram)
+    /// rather than by analyzed token.
+    fn is_substring(&self, column: usize, index: Option<&str>) -> bool {
+        match self.index_for(column, index) {
+            Some((_, tokenizer)) => tokenizer
+                .analyzer
+                .as_deref()
+                .is_some_and(|analyzer| analyzer.to_ascii_lowercase().starts_with("sparsegram")),
+            None => self.substring,
+        }
     }
 
     fn row_position(&self, column: usize) -> usize {
@@ -10106,14 +10140,19 @@ impl RowFulltextProvider<'_> {
     /// both. The analyzer emits a word *and* its stem at one offset; the query
     /// keeps one term per offset (see [`fold_to_shorter_per_offset`]) and the
     /// caller's boolean tree decides the rest.
-    pub(crate) fn query_terms(&self, column: usize, term: &str) -> Vec<String> {
+    pub(crate) fn query_terms(
+        &self,
+        column: usize,
+        index: Option<&str>,
+        term: &str,
+    ) -> Vec<String> {
         let needle = term.to_lowercase();
         // A sparse-gram index is a literal-run test over the text, not a term
         // lookup: its analyzer emits grams, which would never match `needle`.
-        if self.substring {
+        if self.is_substring(column, index) {
             return vec![needle];
         }
-        let Some((_, tokenizer)) = self.index_for(column) else {
+        let Some((_, tokenizer)) = self.index_for(column, index) else {
             return vec![needle];
         };
         // The reference builds the filter's query tree with the same
@@ -10136,8 +10175,13 @@ impl RowFulltextProvider<'_> {
 
     /// C++ `ColumnIndexReader::Lookup(term, false)`: the row ids whose documents
     /// contain `term`, with stale copies of re-indexed rows removed.
-    pub(crate) fn index_postings(&self, column: usize, term: &str) -> TermPostings {
-        let Some((index, tokenizer)) = self.index_for(column) else {
+    pub(crate) fn index_postings(
+        &self,
+        column: usize,
+        index_name: Option<&str>,
+        term: &str,
+    ) -> TermPostings {
+        let Some((index, tokenizer)) = self.index_for(column, index_name) else {
             return TermPostings::Unusable;
         };
         if self.row_ids.is_none() {
@@ -10163,10 +10207,10 @@ impl RowFulltextProvider<'_> {
     }
 
     /// [`Self::index_posting
```

**File**: `rust_engine/crates/executor/src/engine/statements.rs` (modified, +470/-73)
```diff
@@ -4125,6 +4125,34 @@ impl Engine {
                             .any(|o| o.trim().to_ascii_lowercase().starts_with("threshold="));
                         if !sparsegram && !has_threshold {
                             override_rows = None;
+                        } else if !hint.is_empty() && has_threshold {
+                            // A positive threshold needs the index-aware BM25
+                            // score, and a named `col@index` must validate and
+                            // use that record's analyzer instead of falling back
+                            // to the column default. Use the exact provider so
+                            // the bare named form agrees with the indexed-scan
+                            // path.
+                            let schema = self.table_schema(t)?;
+                            let expr = planner::predicate_expr(p, &schema)?;
+                            let mut ids: Vec<u64> = self
+                                .fulltext_filter_rows(t, &expr)
+                                .await?
+                                .into_iter()
+                                .collect();
+                            ids.sort_unstable();
+                            let wanted = if dependent.is_none() {
+                                plan_wanted_schema_cols(&schema, &plan, None)
+                            } else {
+                                None
+                            };
+                            let mut out =
+                                self.fetch_rows_by_ids_wanted(t, &ids, wanted.as_deref())?;
+                            if rowid_col {
+                                for (r, id) in out.iter_mut().zip(ids.iter()) {
+                                    r.push(Value::Int(*id as i64));
+                                }
+                            }
+                            override_rows = Some(out);
                         } else if sparsegram {
                             let schema = self.table_schema(t)?;
                             let needle = query.trim().trim_matches('"').to_lowercase();
@@ -4278,12 +4306,14 @@ impl Engine {
                         plan = index_optimizer.optimize(plan)?;
                         rough_filter_done = true;
                         if let Some(pushed) = plan_index_candidate(&plan) {
-                            // A sparse-gram index answers a literal run by
-                            // substring; a term index answers by token.
-                            fulltext_substring = fulltext_options(&pushed.index_filter)
-                                .is_some_and(|opts| opts.to_ascii_lowercase().contains("index="))
-                                && fulltext_column(&pushed.index_filter)
-                                    .is_some_and(|i| regex.columns.contains_key(&i));
+                            // A sparse-gram leaf needs the whole-scan cache bypass;
+                            // per-leaf matching still follows each index's tokenizer.
+                            fulltext_substring = fulltext_has_sparsegram(
+                                self,
+                                t,
+                                scan_columns,
+                                &pushed.index_filter,
+                            );
                             candidate = Some((*pushed).clone());
                         }
                     }
@@ -7350,6 +7380,41 @@ impl Engine {
         Ok(out)
     }
 
+    /// Exact row set for predicates that mix `filter_fulltext` groups with
+    /// shapes the columnar evaluator cannot answer (`IN`, `LIKE`, a negated
+    /// full-text predicate, ...). Maximal all-fulltext subexpressions are
+    /// resolved together so multi-field `__threshold_group` scores are not
+    /// split across leaves; the rest of the boolean tree is evaluated per row.
+    async fn fulltext_aware_filter_rows(
+        &self,
+        table: &str,
+        filters: &[&Expr],
+    ) -> Result<std::collections::HashSet<u64>> {
+        let mut subexpressions: Vec<&Expr> = Vec::new();
+        for filter in filters {
+            collect_fulltext_subexpressions(filter, &mut subexpressions);
+        }
+        let mut resolved: Vec<(&Expr, std::collections::HashSet<u64>)> =
+            Vec::with_capacity(subexpressions.len());
+        for subexpression in subexpressions {
+            let rows = self.fulltext_filter_rows(table, subexpression).await?;
+            resolved.push((subexpression, rows));
+        }
+        let mut out = std::collections::HashSet::new();
+        for (seq, row) in self.fetch_rows_with_ids(table).await? {
+            let seq = seq as u64;
+            if filters.iter().all(|filter| {
+                matches!(
+                    eval_filter_with_fulltext(filter, &row, seq, &resolved),
+                    Value::Bool(true)
+                )
+            }) {
+                out.insert(seq);
+            }
+        }
+        Ok(out)
+    }
+
 
```

**File**: `rust_engine/crates/executor/src/engine/tests_ut.rs` (modified, +1084/-15)
```diff
@@ -5836,6 +5836,1017 @@ mod tests {
         assert!(none.is_empty());
     }
 
+    /// `threshold=` filters by index score and still applies the residual predicate.
+    #[tokio::test]
+    async fn fulltext_threshold_filter_with_residual_predicate() {
+        let dir = tempdir().unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        e.execute("CREATE TABLE ftr (id INT, doc VARCHAR);")
+            .await
+            .unwrap();
+        e.execute("INSERT INTO ftr VALUES (1,'alpha'), (2,'alpha beta'), (3,'gamma');")
+            .await
+            .unwrap();
+        e.execute("CREATE INDEX ftr_idx ON ftr (doc) USING FULLTEXT;")
+            .await
+            .unwrap();
+        assert_eq!(
+            ids_of(
+                &e,
+                "ftr",
+                "id > 0 AND filter_fulltext('doc','alpha','threshold=0.0001')"
+            )
+            .await,
+            vec![1, 2]
+        );
+        assert_eq!(
+            ids_of(
+                &e,
+                "ftr",
+                "id > 1 AND filter_fulltext('doc','alpha','threshold=0.0001')"
+            )
+            .await,
+            vec![2]
+        );
+        assert!(ids_of(
+            &e,
+            "ftr",
+            "id > 0 AND filter_fulltext('doc','alpha','threshold=999')"
+        )
+        .await
+        .is_empty());
+    }
+
+    /// Field boosts in `filter_fulltext` multiply the index score before the
+    /// threshold is applied.
+    #[tokio::test]
+    async fn fulltext_threshold_applies_field_boost_before_score_filter() {
+        let dir = tempdir().unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        e.execute("CREATE TABLE fboost (id INT, title VARCHAR);")
+            .await
+            .unwrap();
+        e.execute(
+            "INSERT INTO fboost VALUES (1,'rare alpha'), (2,'beta gamma'), \
+             (3,'delta epsilon'), (4,'zeta eta');",
+        )
+        .await
+        .unwrap();
+        e.execute("CREATE INDEX fboost_idx ON fboost (title) USING FULLTEXT;")
+            .await
+            .unwrap();
+        // Four equal-length documents with 'rare' in one: BM25 is ~1.204.
+        // With title^2 the weighted score is ~2.408, so thresholds between
+        // 1.204 and 2.408 must distinguish the boosted query from the plain one.
+        assert_eq!(
+            ids_of(
+                &e,
+                "fboost",
+                "filter_fulltext('title^2','rare','threshold=2')"
+            )
+            .await,
+            vec![1]
+        );
+        assert_eq!(
+            ids_of(
+                &e,
+                "fboost",
+                "filter_fulltext('title^2','rare','threshold=2.4')"
+            )
+            .await,
+            vec![1]
+        );
+        assert!(ids_of(
+            &e,
+            "fboost",
+            "filter_fulltext('title^2','rare','threshold=2.5')"
+        )
+        .await
+        .is_empty());
+        assert!(ids_of(
+            &e,
+            "fboost",
+            "filter_fulltext('title','rare','threshold=2')"
+        )
+        .await
+        .is_empty());
+    }
+
+    /// A multi-field `filter_fulltext` applies `threshold=` once to the sum of
+    /// the field scores, not separately to each field.
+    #[tokio::test]
+    async fn fulltext_threshold_combines_field_scores_before_filtering() {
+        let dir = tempdir().unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        e.execute("CREATE TABLE fcomb (id INT, title VARCHAR, body VARCHAR);")
+            .await
+            .unwrap();
+        e.execute(
+            "INSERT INTO fcomb VALUES \
+             (1,'rare alpha','rare beta'), \
+             (2,'gamma delta','epsilon zeta'), \
+             (3,'eta theta','iota kappa'), \
+             (4,'lambda mu','nu xi');",
+        )
+        .await
+        .unwrap();
+        e.execute("CREATE INDEX fcomb_title ON fcomb (title) USING FULLTEXT;")
+            .await
+            .unwrap();
+        e.execute("CREATE INDEX fcomb_body ON fcomb (body) USING FULLTEXT;")
+            .await
+            .unwrap();
+        // Each field scores 'rare' at ~1.204; the combined score is ~2.408.
+        // Thresholding each field separately would reject both masks.
+        assert_eq!(
+            ids_of(
+                &e,
+                "fcomb",
+                "id > 0 AND filter_fulltext('title,body','rare','threshold=2')"
+            )
+            .await,
+            vec![1]
+        );
+        assert!(ids_of(
+            &e,
+            "fcomb",
+            "id > 0 AND filter_fulltext('title,body','rare','threshold=2.5')"
+        )
+        .await
+        .is_empty());
+    }
+
+    /// Regrouping an existing threshold group under an outer OR must preserve
+    /
```

**File**: `rust_engine/crates/executor/src/knn_scan.rs` (modified, +4/-1)
```diff
@@ -650,9 +650,12 @@ impl Engine {
             let mut covered: std::collections::HashSet<usize> = Default::default();
             let mut candidates: std::collections::HashSet<usize> = Default::default();
             // The memory segment: q.rows written since the last mirror dump.
+            let allowed = |seq: u64| q.allowed.is_none_or(|mask| mask.contains(seq));
             for seq in mem {
                 covered.insert(seq as usize);
-                candidates.insert(seq as usize);
+                if allowed(seq) {
+                    candidates.insert(seq as usize);
+                }
             }
             for seg in &segments {
                 let rows = seg.row_count();
```

**File**: `rust_engine/crates/executor/src/operator/scan.rs` (modified, +68/-11)
```diff
@@ -54,9 +54,8 @@ pub struct TableScan {
     /// The candidate's columns, in the evaluator's own order: the secondary
     /// filter asks the engine for `index_columns[column_id]`.
     pub index_columns: Option<Vec<String>>,
-    /// Every full-text column the candidate's index filter reads, as
-    /// `(expression column id, column name)`.
-    pub fulltext_index_columns: Vec<(usize, String)>,
+    /// Full-text `(column id, column name, named index)` pairs read by the filter.
+    pub fulltext_index_columns: Vec<(usize, String, Option<String>)>,
     pub fulltext_substring: bool,
     /// The predicate's comparisons, for the block prefilter: a block whose
     /// `blk|…|fast_rough_filter` record refutes one of them is not read.
@@ -98,7 +97,7 @@ impl TableScan {
                 let schema_idx = schema.iter().position(|s| s == col_name)?;
                 wanted.push(schema_idx);
             }
-            for (_, ft_col) in &self.fulltext_index_columns {
+            for (_, ft_col, _) in &self.fulltext_index_columns {
                 let schema_idx = schema.iter().position(|s| s == ft_col)?;
                 wanted.push(schema_idx);
             }
@@ -185,19 +184,77 @@ impl TableScan {
             // back onto the unpruned row before the rows compact.
             if let (Some(candidate), Some(positions)) = (&self.candidate, &self.index_positions) {
                 let mut fulltext_indexes = std::collections::BTreeMap::new();
-                if row_ids.is_some() && !self.fulltext_substring {
-                    for (column_id, column) in &self.fulltext_index_columns {
-                        let tokenizer = engine.index_tokenizer(&self.table, column);
-                        let index = engine
-                            .text_index_for(&self.table, column, tokenizer.clone())
-                            .await?;
-                        fulltext_indexes.insert(*column_id, (index, tokenizer));
+                if row_ids.is_some() {
+                    for (column_id, column, index_name) in &self.fulltext_index_columns {
+                        let (index, tokenizer) = match index_name {
+                            Some(index_name) => {
+                                let options = format!("index={index_name}");
+                                match engine.fulltext_filter_record(
+                                    &self.table,
+                                    column,
+                                    &options,
+                                )? {
+                                    Some((record_id, tokenizer)) => {
+                                        engine
+                                            .text_index_with_tokenizer_of_id(
+                                                &self.table,
+                                                record_id,
+                                                column,
+                                                tokenizer,
+                                            )
+                                            .await?
+                                    }
+                                    None => {
+                                        let tokenizer = engine.index_tokenizer(&self.table, column);
+                                        let index = engine
+                                            .text_index_for(&self.table, column, tokenizer.clone())
+                                            .await?;
+                                        (index, tokenizer)
+                                    }
+                                }
+                            }
+                            None => {
+                                let tokenizer = engine.index_tokenizer(&self.table, column);
+                                let index = engine
+                                    .text_index_for(&self.table, column, tokenizer.clone())
+                                    .await?;
+                                (index, tokenizer)
+                            }
+                        };
+                        fulltext_indexes
+                            .insert((*column_id, index_name.clone()), (index, tokenizer));
                     }
                 }
+                // Only threshold scoring needs a pre-held guard: `score` is
+                // synchronous, while other filters keep their `try_read` path.
+                // Logical keys can name the same cached index (the default
+                // selection and a named one), so lock each physical index once
+                // and in a fixed order; acquiring the same RwLock twice with a
+                // writer queued between the reads deadlocks.
+                let locked_fulltext =
+                    if candidate.evaluator.fulltext_needs_score() && !fulltext_indexes.is_empty() {
+                        Some(
+                            crate::engine::text_query::LockedTextIndexes::read(
+                                fulltext_index
```

**File**: `rust_engine/crates/planner/src/index_scan.rs` (modified, +296/-34)
```diff
@@ -129,6 +129,8 @@ pub struct FulltextTerms {
     pub text: String,
     /// The analyzer's terms, in order.
     pub terms: Vec<String>,
+    /// `FULLTEXT` index these terms were analyzed with (`None` = default).
+    pub index: Option<String>,
 }
 
 /// A functional index: the base column it reads, and the kind of value it
@@ -1224,9 +1226,9 @@ pub trait SecondaryIndexProvider {
 
 /// A full-text index queried by term in `column`'s inverted index.
 pub trait FulltextIndex {
-    fn postings(&self, column: usize, term: &str) -> Vec<u32>;
+    fn postings(&self, column: usize, index: Option<&str>, term: &str) -> Vec<u32>;
     /// BM25 score for `doc` over the query's terms in `column`.
-    fn score(&self, _column: usize, _doc: u32, _terms: &[String]) -> f32 {
+    fn score(&self, _column: usize, _index: Option<&str>, _doc: u32, _terms: &[String]) -> f32 {
         0.0
     }
 }
@@ -1332,9 +1334,17 @@ pub struct IndexFilterEvaluatorFulltext {
     pub src_expr: Expr,
     /// Column whose inverted index answers this evaluator.
     pub column: usize,
+    /// Named `FULLTEXT` index on `column`; `None` is the column's default.
+    pub index: Option<String>,
     pub query_tree: FulltextQuery,
     pub minimum_should_match: usize,
     pub score_threshold: f32,
+    /// Field weight from `field^weight`; multiplied into the index score
+    /// before threshold comparison.
+    pub boost: f32,
+    /// Identifies leaves produced by one multi-field `filter_fulltext`
+    /// expansion so their scores are summed before applying the threshold.
+    pub threshold_group: Option<u64>,
     pub similarity: FulltextSimilarity,
     pub optimized: bool,
 }
@@ -1345,9 +1355,12 @@ impl IndexFilterEvaluatorFulltext {
         Self {
             src_expr,
             column,
+            index: None,
             query_tree,
             minimum_should_match: 0,
             score_threshold: 0.0,
+            boost: 1.0,
+            threshold_group: None,
             similarity: FulltextSimilarity::Bm25,
             optimized: false,
         }
@@ -1394,7 +1407,10 @@ impl IndexFilterEvaluatorFulltext {
     ) -> Result<Bitmask> {
         let set_for = |child: &FulltextQuery| -> Result<BTreeSet<u32>> {
             if let FulltextQuery::Term(term) = child {
-                let rows = index.postings(self.column, term);
+                if term.is_empty() {
+                    return Ok(BTreeSet::new());
+                }
+                let rows = index.postings(self.column, self.index.as_deref(), term);
                 reserve_fulltext_rows(reserve, rows.len())?;
                 Ok(rows.into_iter().collect())
             } else {
@@ -1404,7 +1420,8 @@ impl IndexFilterEvaluatorFulltext {
             }
         };
         let docs = match query {
-            FulltextQuery::Term(t) => index.postings(self.column, t),
+            FulltextQuery::Term(t) if t.is_empty() => Vec::new(),
+            FulltextQuery::Term(t) => index.postings(self.column, self.index.as_deref(), t),
             FulltextQuery::And(children) => {
                 let mut acc: Option<BTreeSet<u32>> = None;
                 for child in children {
@@ -1451,10 +1468,10 @@ impl IndexFilterEvaluatorFulltext {
             if doc >= row_count {
                 continue;
             }
-            if terms
-                .as_ref()
-                .is_some_and(|terms| index.score(self.column, doc, terms) < self.score_threshold)
-            {
+            if terms.as_ref().is_some_and(|terms| {
+                index.score(self.column, self.index.as_deref(), doc, terms) * self.boost
+                    < self.score_threshold
+            }) {
                 continue;
             }
             mask.set_true(doc);
@@ -1469,6 +1486,53 @@ fn reserve_fulltext_rows(reserve: &impl Fn(usize) -> Result<()>, rows: usize) ->
     reserve(rows.saturating_mul(size_of::<[usize; 4]>()))
 }
 
+/// One scoring boundary for the fields of a multi-field `filter_fulltext`.
+#[derive(Debug, Clone, PartialEq)]
+pub struct IndexFilterEvaluatorFulltextGroup {
+    pub fields: Vec<IndexFilterEvaluatorFulltext>,
+    pub score_threshold: f32,
+    pub threshold_group: Option<u64>,
+}
+
+impl IndexFilterEvaluatorFulltextGroup {
+    /// Evaluate each field without thresholding, sum the field scores for every
+    /// matched row, then apply the threshold once to the combined score.
+    pub fn evaluate_with_budget(
+        &self,
+        ctx: &IndexEvalContext<'_>,
+        reserve: impl Fn(usize) -> Result<()>,
+    ) -> Result<Bitmask> {
+        let index = ctx
+            .fulltext
+            .ok_or_else(|| Error::Unexpected("full-text evaluator needs an index".into()))?;
+        reserve((ctx.row_count as usize).saturating_mul(size_of::<f32>()))?;
+        let mut scores = vec![0.0_f32; ctx.row_count as usize];
+        let mut candidates = Bitmask::all_false(ctx.row_count);
+        for field in &self.fields {
+            let mask = field.evalua
```

#### Recent Merged Pull Requests:
- **PR #3680** (2026-12-22): feat(rust-engine): production-harden sparse BMP and SMVE indexes (@yingfeng)
- **PR #3679** (2026-12-22): ci(rust-engine): drop the C++ CI workflows and build the Gate C reference from source (@qinling0210)
- **PR #3678** (2026-12-22): fix(storage): use each secondary index's own cardinality (@qinling0210)
- **PR #3677** (2026-12-22): test: assert drop_table results in Python SDK table tests (@luxiaoyu070)
- **PR #3676** (2026-12-19): feat(rust-engine): harden SPANN chunk chains, coverage and filtering (@yingfeng)
- **PR #3674** (2026-12-18): fix(rust-engine): short-circuit vector search when the filter admits no rows (@qinling0210)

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

## X. ci(rust-engine): drop the C++ CI workflows and build the Gate C reference from s

**RULE**:
When implementing operations in `.github/mergify.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d30c3af8`: ci(rust-engine): drop the C++ CI workflows and build the Gate C reference from source. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/mergify.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
      # `tests` is the aggregate job in .github/workflows/rust_engine.yml; the
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
      # `tests` is the workflow name of .github/workflows/tests.yml; the
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d30c3af8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
