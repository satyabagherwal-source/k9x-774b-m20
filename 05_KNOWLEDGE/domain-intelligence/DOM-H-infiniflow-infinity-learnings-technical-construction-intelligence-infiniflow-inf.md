# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: infiniflow-infinity-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow-infinity-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T19:27:06.522Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-infiniflow-infinity-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow-infinity-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T19:27:06.522Z`  
> **Learning ID**: `LEARN-EVO-infiniflow-infinity-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from infiniflow-infinity-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/infiniflow-infinity-learnings.md`  
> **Source**: github ([https://github.com/infiniflow/infinity](https://github.com/infiniflow/infinity))  
> **Source Version**: `d24c9383`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T19:26:57.880Z  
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
> **Harvest Timestamp**: 2026-12-12T19:26:57.874Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `infiniflow/infinity`
- **Description**: The AI-native database built for LLM applications, providing incredibly fast hybrid search of dense vector, sparse vector, tensor (multi-vector), and full-text.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4794 stars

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

### Incident Patch 1: `ab58e99e` (2026-12-11)
**Commit Message**: fix(storage): limit durability syncs to written files

**File**: `rust_engine/crates/cli/src/main.rs` (modified, +24/-19)
```diff
@@ -69,15 +69,12 @@ async fn open_catalog(dir: PathBuf) -> common::Result<Catalog> {
 /// Opens the transaction manager: one RocksDB for the catalog and every other
 /// record, like the engine. Blocking for the same reason as [`open_catalog`].
 async fn open_txn(dir: PathBuf) -> common::Result<(TxnManager, Arc<dyn MetaStore>)> {
-    // No `spawn_blocking`: the WAL open is async now, so there is no long
-    // blocking call left to move. The catalog's RocksDB open and one
-    // `create_dir_all` stay synchronous - both are the reference's own
-    // `KVInstance::Init`, and a `mkdir` is a single syscall.
-    let store: Arc<dyn MetaStore> = Arc::new(RocksMetaStore::open(catalog_dir(&dir))?);
-    std::fs::create_dir_all(dir.join("wal")).map_err(|e| common::Error::Io {
-        path: dir.join("wal"),
-        source: e,
-    })?;
+    let catalog_path = catalog_dir(&dir);
+    let store: Arc<dyn MetaStore> = Arc::new(
+        executor::scheduler()
+            .spawn_blocking(move || RocksMetaStore::open(catalog_path))
+            .await?,
+    );
     let m = TxnManager::open(wal_path(&dir), store.clone()).await?;
     Ok((m, store))
 }
@@ -210,12 +207,17 @@ async fn serve_from_config(path: Option<&str>, maintenance: bool) -> common::Res
         .parent()
         .map(Path::to_path_buf)
         .unwrap_or_else(|| PathBuf::from("/var/infinity"));
-    for sub in ["catalog", "persistence", "wal", "log", "tmp"] {
-        std::fs::create_dir_all(root.join(sub)).map_err(|e| common::Error::Io {
-            path: root.join(sub),
-            source: e,
-        })?;
-    }
+    let root_to_create = root.clone();
+    executor::scheduler()
+        .spawn_blocking(move || {
+            for sub in ["catalog", "persistence", "wal", "log", "tmp"] {
+                let path = root_to_create.join(sub);
+                storage::format::create_dir_all_synced(&path)
+                    .map_err(|e| common::Error::io(path, e))?;
+            }
+            Ok::<(), common::Error>(())
+        })
+        .await?;
     let host = toml_value(&text, "server_address").unwrap_or_else(|| "0.0.0.0".into());
     let client_port = toml_value(&text, "client_port").unwrap_or_else(|| "23817".into());
     let http_port = toml_value(&text, "http_port").unwrap_or_else(|| "23820".into());
@@ -257,7 +259,9 @@ async fn serve_from_config(path: Option<&str>, maintenance: bool) -> common::Res
         // alone opens an empty engine in which the block files have nothing to
         // belong to.
         for (dir, prefix) in [("data", "data"), ("catalog", "catalog")] {
-            match storage::s3::restore_tree(client, &root.join(dir), prefix) {
+            let root = root.join(dir);
+            let result = storage::s3::restore_tree(client, &root, prefix).await;
+            match result {
                 Ok(n) if n > 0 => println!("object store: restored {n} {prefix} file(s) from s3"),
                 Ok(_) => {}
                 Err(e) => common::log_error!("object store: restoring {prefix} failed: {e}"),
@@ -797,7 +801,7 @@ async fn run(args: &[String]) -> common::Result<()> {
             let mut t = m.begin();
             t.put(k.clone().into_bytes(), v.clone().into_bytes());
             let ts = m.commit(t).await?;
-            m.flush()?;
+            m.flush().await?;
             println!("committed {k}={v} at ts={ts}");
             Ok(())
         }
@@ -849,7 +853,8 @@ async fn run(args: &[String]) -> common::Result<()> {
         }
         "query" => {
             let sql = args[2..].join(" ");
-            let e = Engine::open_async(&dir, Default::default()).await?;
+            let e = Arc::new(Engine::open_async(&dir, Default::default()).await?);
+            e.install_engine_handle();
             for r in e.execute(&sql).await? {
                 print_result(&r);
             }
@@ -1175,7 +1180,7 @@ async fn run_smoke(dir: &Path) -> common::Result<()> {
             );
             m.commit(t).await?;
         }
-        m.flush()?;
+        m.flush().await?;
     }
     // 3. "restart": reopen catalog and replay WAL into a *fresh* kv to prove recovery
     let c = open_catalog(dir.to_path_buf()).await?;
```

**File**: `rust_engine/crates/executor/src/blocks/chunk.rs` (modified, +34/-104)
```diff
@@ -121,7 +121,7 @@ pub(crate) fn publish_bmp_chunks(
         if *chunk_segment != u64::from(segment) {
             continue;
         }
-        if std::fs::create_dir_all(seg_dir).is_err() {
+        if storage::format::create_dir_all_synced(seg_dir).is_err() {
             // Keep the image: the caller's queue was drained before this ran,
             // and a chunk it never wrote has no record - the documents would be
             // gone at the next restart. It is returned to the caller so the next
@@ -156,79 +156,6 @@ pub(crate) fn publish_bmp_chunks(
     (chunks, failed)
 }
 
-/// The full-text chunks on disk, one per block, named `ft_{base_row_id:016x}`.
-///
-/// The chunk **id** is the catalog's, never the chunk's position in the
-/// directory: `DumpMemIndex`'s full-text case calls `AddNewChunkIndex1` with the
-/// id `GetAndSetNextChunkID` handed out, and that counter only moves forward.
-/// Numbering the files `0..n` in row order handed a retired id to a later
-/// chunk (`Cleanup` removes the file but not the counter), and a re-dump of an
-/// already-recorded block rewrote its record under a different id. `existing`
-/// maps a chunk's first row id to the id its record already owns, so a
-/// re-publish keeps it; `next_id` supplies the ones no record names yet.
-pub(crate) fn publish_fulltext_chunks(
-    seg_dir: &Path,
-    existing: &std::collections::HashMap<u64, u32>,
-    next_id: &mut u32,
-) -> Vec<IndexChunk> {
-    let mut chunks = Vec::new();
-    let Ok(entries) = std::fs::read_dir(seg_dir) else {
-        return chunks;
-    };
-    for entry in entries.flatten() {
-        let name = entry.file_name().to_string_lossy().to_string();
-        let Some(hex) = name
-            .strip_prefix("ft_")
-            .and_then(|rest| rest.strip_suffix(".dic"))
-        else {
-            continue;
-        };
-        // A merged chunk is `ft_{base:016x}_{rows:x}` (`fulltext_base_name`
-        // with a row count, written by `optimize_chunks`); a plain one is just
-        // the base. Both record their first row id the same way, and the file
-        // name is what a record has to repeat.
-        let (base_hex, merged_rows) = match hex.split_once('_') {
-            Some((first, rows)) => (first, u64::from_str_radix(rows, 16).ok()),
-            None => (hex, None),
-        };
-        let Ok(base_row_id) = u64::from_str_radix(base_hex, 16) else {
-            continue;
-        };
-        let base = storage::definition::format::fulltext_base_name(base_row_id, merged_rows);
-        // The `.len` file is the chunk's per-document column length
-        // (`u32[row_cnt]`, `RawFileWorker` in `chunk_index_meta_impl.cpp:157`),
-        // so it carries both numbers the reference records in the chunk info:
-        // the document count and the total term count
-        // (`MemoryIndexer::GetDocTermCount` sums the lengths). The reference
-        // needs the term count: a full-text query drops the whole search when
-        // it is zero (`TermQueryNode::CreateSearch`, `query_node_impl.cpp:435`).
-        let Some((row_count, term_count)) =
-            fulltext_chunk_counts(&seg_dir.join(format!("{base}.len")))
-        else {
-            continue;
-        };
-        let chunk_id = match existing.get(&base_row_id) {
-            Some(id) => *id,
-            None => {
-                let id = *next_id;
-                *next_id += 1;
-                id
-            }
-        };
-        chunks.push(IndexChunk {
-            chunk_id,
-            base_name: base,
-            base_row_id,
-            row_count,
-            term_count,
-            index_size: 0,
-            commit_ts: 0,
-        });
-    }
-    chunks.sort_by_key(|c| c.chunk_id);
-    chunks
-}
-
 /// Discover chunk files for index kinds without a dedicated catalog publisher.
 pub(crate) fn publish_chunk_files(
     seg_dir: &Path,
@@ -279,28 +206,6 @@ pub(crate) fn publish_chunk_files(
     chunks
 }
 
-/// The document count and the total term count of a full-text chunk, read
-/// from its `.len` file.
-///
-/// The file is the chunk's per-document column length, a bare `u32[row_cnt]`
-/// (`RawFileWorker` in `chunk_index_meta_impl.cpp:157`). The reference
-/// records the same two numbers in the chunk info: the document count and the
-/// sum of the lengths (`MemoryIndexer::GetDocTermCount`,
-/// `memory_indexer_impl.cpp:636`).
-pub(crate) fn fulltext_chunk_counts(len_path: &Path) -> Option<(u64, u64)> {
-    let bytes = storage::chunk_store::read_file(len_path).ok()?;
-    if bytes.len() % 4 != 0 {
-        return None;
-    }
-    let mut doc_count = 0u64;
-    let mut term_count = 0u64;
-    for chunk in bytes.as_chunks::<4>().0 {
-        doc_count += 1;
-        term_count += u32::from_le_bytes([chunk[0], chunk[1], chunk[2], chunk[3]]) as u64;
-    }
-    Some((doc_count, term_count))
-}
-
 /// `chunk_{id}.idx` files under `dir`, ordered by chunk id. The reference
 /// appends one chunk per memo
```

**File**: `rust_engine/crates/executor/src/blocks/engine.rs` (modified, +440/-427)
```diff
@@ -440,10 +440,13 @@ impl Engine {
     /// [`Self::write_blocks_bounded`] for an async caller: it awaits the
     /// table's bottom gate instead of blocking on it.
     pub async fn write_blocks_bounded_async(&self, table: &str, bound_ts: u64) -> Result<usize> {
-        let gate = self.bottom_gate(table);
-        let _turn =
-            crate::engine::statements::lock_or_report(&gate, "block write: bottom gate").await;
-        self.write_blocks_mode(table, &[], false, bound_ts)
+        let turn = self.bottom_gate(table).lock_owned().await;
+        let table = table.to_owned();
+        self.flush_leaf(move |engine| {
+            let _turn = turn;
+            engine.write_blocks_bounded_locked(&table, bound_ts)
+        })
+        .await
     }
 
     /// [`Self::write_blocks`] with the checkpoint's upper bound spelled out.
@@ -490,12 +493,14 @@ impl Engine {
         table: &str,
         bound_ts: u64,
     ) -> Result<usize> {
-        let gate = self.bottom_gate(table);
-        let _turn = gate.lock().await;
+        let turn = self.bottom_gate(table).lock_owned().await;
         let engine = std::sync::Arc::clone(self);
         let table = table.to_string();
         crate::scheduler::scheduler()
-            .spawn_blocking(move || engine.write_blocks_mode(&table, &[], false, bound_ts))
+            .spawn_blocking(move || {
+                let _turn = turn;
+                engine.write_blocks_mode(&table, &[], false, bound_ts)
+            })
             .await
     }
 
@@ -512,17 +517,116 @@ impl Engine {
     /// marker cannot be trusted here: one of these callers runs inside a
     /// `before_wal` callback that may execute on a different thread than the
     /// one that set it.)
+    #[cfg(test)]
     pub(crate) fn write_blocks_commit(&self, table: &str, ts: u64) -> Result<usize> {
         self.write_blocks_mode(table, &[], false, ts)
     }
 
-    /// [`Self::write_blocks_commit`] for an **import**, whose blocks the
-    /// reference keeps in memory: the files are written (so `SHOW BLOCKS` and a
-    /// reader see them) but not fsynced, and the next checkpoint is what makes
-    /// them durable. Matches `WalCmdImportV2`, which carries the extent and
-    /// no rows.
-    pub(crate) fn write_blocks_import(&self, table: &str, ts: u64) -> Result<usize> {
-        self.write_blocks_mode_with(table, &[], false, ts, false)
+    /// Completes only the blocks named by the Import frame. In-flight
+    /// appends and timestamps for other segments cannot clip these extents.
+    pub(crate) fn publish_import_blocks(
+        &self,
+        table: &str,
+        extents: &[(u32, usize)],
+        ts: u64,
+    ) -> Result<()> {
+        let meta = self
+            .storage
+            .catalog
+            .get_table_by_name(table)?
+            .ok_or_else(|| Error::NotFound(format!("table '{table}'")))?;
+        let db = self.database_id_of(table);
+        let root = self.blocks_root();
+        let table_key = self.table_key(table);
+        let db_id = db.to_string();
+        let table_id = meta.id.to_string();
+        let store = self.storage.catalog.store();
+        let mut segments = Vec::with_capacity(extents.len());
+        for &(segment, rows) in extents {
+            if rows == 0 {
+                return Err(Error::Storage(format!(
+                    "COPY reserved an empty segment {segment}"
+                )));
+            }
+            let mut blocks = Vec::new();
+            let mut segment_filter = crate::fast_rough_filter::Filters::new(&meta.types);
+            for start in (0..rows).step_by(DEFAULT_BLOCK_CAPACITY) {
+                let block = (start / DEFAULT_BLOCK_CAPACITY) as u16;
+                let expected = (rows - start).min(DEFAULT_BLOCK_CAPACITY);
+                let staged_filter = {
+                    let tables = self.tables.lock().unwrap();
+                    tables
+                        .get(&table_key)
+                        .and_then(|entry| entry.staged_import_blocks.get(&(segment, block)))
+                        .filter(|staged| staged.rows == expected)
+                        .map(|staged| staged.filter.clone())
+                }
+                .ok_or_else(|| {
+                    Error::Storage(format!(
+                        "COPY block {segment}/{block} was not staged completely"
+                    ))
+                })?;
+                let dir = root.join(storage::format::block_dir(db, meta.id, segment, block));
+                for (&id, ty) in meta.ids.iter().zip(&meta.types) {
+                    let path = dir.join(storage::format::column_file(id));
+                    std::fs::metadata(&path).map_err(|e| Error::io(&path, e))?;
+                    if column_type_of(ty).is_some_and(is_var_buffer_type) {
+                        let path = dir.join(storage::format::column_outline_file(id));
+                        std::fs::metadata(&path).map_err(|e| Error::io(&path, e))?;
+                    }
```

**File**: `rust_engine/crates/executor/src/blocks/misc.rs` (modified, +45/-0)
```diff
@@ -1010,6 +1010,51 @@ mod tests {
     use crate::QueryResult;
     use tempfile::tempdir;
 
+    #[tokio::test]
+    #[allow(clippy::await_holding_lock)] // Pause the blocking writer at its mirror lock.
+    async fn cancelling_a_block_write_keeps_the_bottom_gate_until_it_finishes() {
+        let dir = tempdir().unwrap();
+        let e = std::sync::Arc::new(
+            Engine::open_async(dir.path(), Default::default())
+                .await
+                .unwrap(),
+        );
+        e.install_engine_handle();
+        e.execute("CREATE TABLE cancel_block_write (id INT);")
+            .await
+            .unwrap();
+        e.execute("INSERT INTO cancel_block_write VALUES (42);")
+            .await
+            .unwrap();
+        let table = e.qualified_table("cancel_block_write");
+        let mirror = mirror_write_lock(&table);
+        let paused = mirror.lock().unwrap();
+        e.block_index_for(&table).unwrap();
+        let writing = {
+            let e = std::sync::Arc::clone(&e);
+            let table = table.clone();
+            crate::scheduler::scheduler().spawn_task(async move {
+                e.write_blocks(&table).await.unwrap();
+            })
+        };
+        let wait = std::time::Duration::from_secs(5);
+        tokio::time::timeout(wait, async {
+            while e.tables.lock().unwrap()[&table].block_index.is_some() {
+                tokio::task::yield_now().await;
+            }
+        })
+        .await
+        .unwrap();
+        writing.abort();
+        assert!(writing.await.unwrap_err().is_cancelled());
+        let gate = e.bottom_gate(&table);
+        assert!(gate.try_lock().is_err());
+        drop(paused);
+
+        let _finished = tokio::time::timeout(wait, gate.lock()).await.unwrap();
+        assert_eq!(e.visible_block_ids(&table).len(), 1);
+    }
+
     async fn row_strings(engine: &Engine, sql: &str) -> Vec<Vec<String>> {
         let mut out = Vec::new();
         for r in engine.execute(sql).await.unwrap() {
```

**File**: `rust_engine/crates/executor/src/engine/admin.rs` (modified, +47/-41)
```diff
@@ -388,7 +388,13 @@ impl Engine {
         // (`PopulateIndex(…, kCompact)` runs inside the transaction, so
         // `current_ts()` - still the previous commit here - is not it).
         crate::engine::with_chunk_ts(compact_ts, async {
-            self.populate_secondary_indexes(table);
+            let table = table.to_owned();
+            let _ = self
+                .flush_leaf(move |engine| {
+                    engine.populate_secondary_indexes(&table);
+                    Ok(())
+                })
+                .await;
         })
         .await;
         let qualified = self.qualified_table(table);
@@ -419,7 +425,7 @@ impl Engine {
             // that is torn in two (`Engine::with_text_dir_gate`).
             let sources_owned: Vec<u32> = sources.to_vec();
             Self::with_text_dir_gate(&shared, async {
-                crate::engine::state::seal_text_index_gated(&shared).await;
+                let _ = crate::engine::state::seal_text_index_gated(&shared).await;
                 self.rewrite_text_chunk_segments(&qualified, im.id, merged_segment, &sources_owned);
             })
             .await;
@@ -668,8 +674,7 @@ impl Engine {
         // published rows into a source segment between them would be retired
         // without ever being copied. `EngineTxn` commits take this gate but not
         // `batch_gate`, so the batch gate alone does not exclude them.
-        let compact_gate = self.bottom_gate(table);
-        let compact_turn = compact_gate.lock().await;
+        let compact_turn = std::sync::Arc::new(self.bottom_gate(table).lock_owned().await);
         // Compaction moves rows between segments without changing how many are
         // live, so the counter survives even though the mirror's row-id
         // snapshot does not (it stops matching the moment the first row moves).
@@ -694,7 +699,13 @@ impl Engine {
             // No bound: every buffered row of this table is already committed
             // (a checkpoint's bound only decides which rows the *files* claim),
             // so this writes them all.
-            let _ = self.write_blocks_bounded_locked(table, u64::MAX);
+            let table = table.to_owned();
+            let writing = std::sync::Arc::clone(&compact_turn);
+            self.flush_leaf(move |engine| {
+                let _writing = writing;
+                engine.write_blocks_bounded_locked(&table, u64::MAX)
+            })
+            .await?;
         }
         // The layout the row ids were allocated in, before anything moves:
         // `next_seg` counts from every segment, and the append log is rebased
@@ -754,18 +765,10 @@ impl Engine {
         // between left the frame and the deprecations durable while the merged
         // segment had no blocks at all - the table came back with those rows
         // gone.
-        // Ensure merged block/index-chunk files are durable on the data
-        // filesystem before committing the compaction, so a concurrent
-        // checkpoint's `txn.flush()` cannot advance `synced` past this commit
-        // while its files are still only in the page cache.
-        storage::wal::WalManager::sync_dir_fs(&self.dir.join("data")).await?;
         let turn = self.txn.reserve_commit_ts();
         let compact_ts = turn.ts();
-        // `compact_turn` (taken at the top of this pass) is still held, which is
-        // what makes the commit and the pre-write above one step with respect to
-        // every other writer of this table. The callback below is a synchronous
-        // `FnOnce` on a runtime worker that already holds the commit turn and
-        // `commit_lock`, so it can neither `.await` nor take the gate.
+        // Keep `compact_turn` through block publication and WAL append so the
+        // source and merged segments stay ordered with other table writers.
         self.txn
             .commit_at_deferred_with(t, compact_ts, async |_txn| {
                 // Drop every source position that no compacted row reuses. The
@@ -938,25 +941,25 @@ impl Engine {
                 // Same rule as an import: the published rows and the block they
                 // land in are one step, or a checkpoint between them writes a block
                 // whose bitmap coverage came from a journal without these rows.
-                let _held = crate::engine::statements::HeldBottom::enter(&self.table_key(table));
-                self.publish_encoded_rows(table, &merged)?;
-                // The moved rows are published under their new ids now: add them
-                // to the full-text caches the merge kept (see the note where the
-                // caches are no longer dropped).
-                // Inside the commit callback: no `.await` is allowed here, so
-                // the thread-local form is the one that applies.
-                self.reindex_compacted_text(table, &rows, base, compact_ts)
-                    .await;
-                // `PrepareCommitCompact`: the merged s
```

**File**: `rust_engine/crates/executor/src/engine/dml.rs` (modified, +298/-243)
```diff
@@ -195,7 +195,7 @@ impl Engine {
                 continue;
             };
             let seg_dir = self.index_segment_dir(table, index_id, segment as u32);
-            if std::fs::create_dir_all(&seg_dir).is_err() {
+            if storage::format::create_dir_all_synced(&seg_dir).is_err() {
                 continue;
             }
             let path = seg_dir.join(format!("chunk_{next}.idx"));
@@ -942,6 +942,8 @@ impl Engine {
         // inside the commit, after the conflict check, so the ids follow
         // commit-ts order and a transaction that loses the conflict never
         // spends one.
+        let import = self.import_gate(table);
+        let _append = import.read().await;
         let turn = self.txn.begin_write();
         let ts = turn.ts();
         // A `std::sync::Mutex` shared with the `before_wal` callback: it only
@@ -1333,6 +1335,8 @@ impl Engine {
         });
         // `GetWriteCommitTS` -> `SubmitForAllocation`: the ids are taken in
         // commit-ts order, so a checkpoint always sees a dense prefix.
+        let import = self.import_gate(table);
+        let _append = import.read().await;
         let turn = self.txn.begin_write();
         let ts = turn.ts();
         let count = rows.len();
@@ -2530,7 +2534,8 @@ impl Engine {
             self.dump_hnsw_over_capacity(index_table).await;
             self.dump_sparse_and_multivector_over_capacity(index_table)
                 .await;
-            self.dump_secondary_over_capacity_blocking(index_table);
+            self.dump_secondary_over_capacity_after_commit(index_table)
+                .await;
         }
         // This batch's index growth, folded into the engine-wide total (plan
         // 4.2): one table's delta, not a scan of every table. It belongs here,
@@ -2964,7 +2969,7 @@ impl Engine {
                     // tail stays in memory, readers merge it, and the next
                     // write or checkpoint seals the same rows.
                     if let Some(_serial) = Self::try_text_dir_gate(&shared).await {
-                        crate::engine::state::seal_text_index_gated(&shared).await;
+                        let _ = crate::engine::state::seal_text_index_gated(&shared).await;
                         // Only this index's own chunks. The recorder is reached
                         // under this index's gate, but a column-wide record
                         // would drain a sibling index's `unrecorded` queue too:
@@ -3050,7 +3055,7 @@ impl Engine {
     ///
     /// `done` is the batch position `slots` starts at, `take` how many rows of
     /// that batch this run covers, and `base` the row id of `slots[done]`.
-    pub(crate) fn stage_complete_slot_blocks(
+    pub(crate) async fn stage_complete_slot_blocks(
         &self,
         table: &str,
         done: usize,
@@ -3070,7 +3075,7 @@ impl Engine {
             let (segment, block) = crate::blocks::block_of(base + k);
             *blocks.entry((segment, block)).or_default() += 1;
         }
-        let types = self.table_schema(table).unwrap_or_default();
+        let types = self.column_types(table)?;
         let shape = crate::fast_rough_filter::Filters::new(&types);
         // The block's fast rough filter needs a `Value` per tracked cell. Fixed
         // width columns can give one from their slot (`decode_scalar_value`), so
@@ -3116,7 +3121,8 @@ impl Engine {
                     }
                 }
             }
-            self.write_import_block(table, root, segment, block, &rows)?;
+            self.write_import_block(table, root, segment, block, &rows)
+                .await?;
             let mut tables = self.tables.lock().unwrap();
             tables
                 .entry(self.table_key(table))
@@ -3139,22 +3145,17 @@ impl Engine {
         Ok(written)
     }
 
-    pub(crate) fn stage_complete_import_blocks_with<F>(
+    pub(crate) async fn stage_import_blocks(
         &self,
         table: &str,
         rows: &[(usize, Vec<Value>)],
         root: &std::path::Path,
-        mut slots: F,
-    ) -> Result<Vec<usize>>
-    where
-        F: FnMut(usize) -> Option<Vec<Option<Vec<u8>>>>,
-    {
+    ) -> Result<()> {
         if rows.is_empty() {
-            return Ok(Vec::new());
+            return Ok(());
         }
-        // Group by block; a block is written only when every one of its slots
-        // is present, so the file always describes the window the commit will
-        // read it as.
+        // The COPY reader hands us block-aligned batches. The statement's
+        // final batch can fill a prefix of its last block.
         type BlockKey = (u32, u16);
         type BlockRows<'a> = Vec<(usize, &'a Vec<Value>)>;
         let mut by_block: std::collections::BTreeMap<BlockKey, BlockRows<'_>> = Default::default();
@@ -3165,17 +3166,18 @@ impl Engine {
                 .push((*seq, values));
         }
         let capacity = storage::definition::format::DEFAULT_BLOCK_CAPACITY;
-        let typ
```

**File**: `rust_engine/crates/executor/src/engine/import.rs` (modified, +313/-639)
```diff
@@ -18,169 +18,13 @@
 
 use super::*;
 
-/// Stored text an import keeps in memory before it spills to disk.
-///
-/// The import commits once, so its rows cannot reach the block writer early;
-/// holding every row's stored text until then made the peak the *statement*
-/// (11 KiB per row at 1536d - 5.8 GiB for one 500k-row segment, measured on
-/// `spann_scale_1536d`). Past this much text the rows go to a scratch file and
-/// are replayed a batch at a time, so the import's memory is a batch whatever
-/// the file's size.
-const IMPORT_SPILL_BYTES: usize = 64 * 1024 * 1024;
-
-/// The rows one `COPY` stages for the block writer, spilled past
-/// [`IMPORT_SPILL_BYTES`].
-pub(crate) struct StagedRows {
-    /// Rows kept in memory (the whole set while it stays under the threshold).
-    memory: Vec<(usize, String)>,
-    /// The scratch file once the threshold is crossed: path and writer.
-    spill: Option<(std::path::PathBuf, std::io::BufWriter<std::fs::File>)>,
-    /// Rows staged so far, in both modes.
-    count: usize,
-    /// Bytes of stored text held so far, in both modes.
-    bytes: usize,
-}
-
-impl StagedRows {
-    pub(crate) fn new() -> Self {
-        Self {
-            memory: Vec::new(),
-            spill: None,
-            count: 0,
-            bytes: 0,
-        }
-    }
-
-    pub(crate) fn is_empty(&self) -> bool {
-        self.count == 0
-    }
-
-    /// Stages one row's stored text, moving the set to disk when it grows past
-    /// the threshold. `dir` is where the scratch file lives.
-    fn push(&mut self, seq: usize, text: String, dir: &std::path::Path) -> Result<()> {
-        self.count += 1;
-        self.bytes += text.len();
-        if self.spill.is_none() {
-            if self.bytes <= IMPORT_SPILL_BYTES {
-                self.memory.push((seq, text));
-                return Ok(());
-            }
-            std::fs::create_dir_all(dir).map_err(|e| Error::io(dir, e))?;
-            let path = dir.join(format!(
-                "import-spill-{}-{}.rows",
-                std::process::id(),
-                self.count
-            ));
-            let file = std::fs::File::create(&path).map_err(|e| Error::io(&path, e))?;
-            let mut writer = std::io::BufWriter::with_capacity(1 << 20, file);
-            for (seq, text) in self.memory.drain(..) {
-                Self::write_row(&mut writer, &path, seq, &text)?;
-            }
-            self.spill = Some((path, writer));
-            // The row that crossed the threshold goes to the file too, below:
-            // returning here dropped exactly one row per segment, and the block
-            // writer caught it ("block 0.0 holds 8191 of the 8192 rows
-            // committed at ts 10").
-        }
-        let (path, writer) = self.spill.as_mut().unwrap();
-        let path = path.clone();
-        Self::write_row(writer, &path, seq, &text)
-    }
-
-    fn write_row(
-        writer: &mut impl std::io::Write,
-        path: &std::path::Path,
-        seq: usize,
-        text: &str,
-    ) -> Result<()> {
-        let len = u32::try_from(text.len())
-            .map_err(|_| Error::Invalid("import: a row's stored text exceeds 4 GiB".into()))?;
-        writer
-            .write_all(&(seq as u64).to_le_bytes())
-            .and_then(|()| writer.write_all(&len.to_le_bytes()))
-            .and_then(|()| writer.write_all(text.as_bytes()))
-            .map_err(|e| Error::io(path, e))
-    }
-
-    /// Pushes what the writer still holds to the file, so [`Self::replay`] can
-    /// read it back.
-    fn flush(&mut self) -> Result<()> {
-        use std::io::Write;
-        if let Some((path, writer)) = self.spill.as_mut() {
-            let path = path.clone();
-            writer.flush().map_err(|e| Error::io(&path, e))?;
-        }
-        Ok(())
-    }
-
-    /// Hands every staged row to `row`, in staging order, calling `batch_done`
-    /// at each boundary in `batches` (one entry per import batch).
-    ///
-    /// One pass for the whole set: the caller publishes a batch, writes the
-    /// block it landed in, and drops it, so the append buffer never holds more
-    /// than one batch either.
-    pub(crate) fn replay_batches(
-        &self,
-        batches: &[usize],
-        mut row: impl FnMut(usize, &str) -> Result<()>,
-        mut batch_done: impl FnMut(usize) -> Result<()>,
-    ) -> Result<()> {
-        let mut batch = 0usize;
-        let mut left = batches.first().copied().unwrap_or(0);
-        let mut end_batch = |batch: &mut usize, left: &mut usize| -> Result<()> {
-            batch_done(*batch)?;
-            *batch += 1;
-            *left = batches.get(*batch).copied().unwrap_or(0);
-            Ok(())
-        };
-        let Some((path, _)) = self.spill.as_ref() else {
-            for (seq, text) in &self.memory {
-                row(*seq, text.as_str())?;
-                left = left.saturating_sub(1);
-                if left == 0 {
-                    end_batch(
```

**File**: `rust_engine/crates/executor/src/engine/index_build.rs` (modified, +241/-227)
```diff
@@ -118,99 +118,106 @@ pub(crate) fn fail_analyzer_reads(count: u32) {
 }
 
 impl Engine {
-    /// Rebuilds all declared indexes from stored rows (called on open).
-    pub(crate) fn rebuild_indexes(&self) -> Result<()> {
-        // A new index may have appeared since the last write.
-        for e in self.tables.lock().unwrap().values_mut() {
-            e.hnsw_topup = true;
-            // Sealed chunk readers are reloaded from the mirror below.
-            e.vector.clear();
-            e.ivf.clear();
-            e.ivf_mem.clear();
+    /// Invalidates the vector caches before reading their mirrors again.
+    pub(crate) fn invalidate_index_caches(&self, table: Option<&str>) {
+        let key = table.map(|name| self.table_key(name));
+        let mut tables = self.tables.lock().unwrap();
+        let invalidate = |entry: &mut crate::engine::TableEntry| {
+            entry.hnsw_topup = true;
+            entry.vector.clear();
+            entry.ivf.clear();
+            entry.ivf_mem.clear();
+        };
+        if let Some(key) = key {
+            tables.get_mut(&key).into_iter().for_each(invalidate);
+        } else {
+            tables.values_mut().for_each(invalidate);
         }
+    }
+
+    /// Opens one declared index's mirrors and fills its recoverable gaps.
+    pub(crate) fn rebuild_index(&self, im: &IndexMeta) -> Result<()> {
         let profile = std::env::var_os("INFINITY_PROFILE_OPEN").is_some();
-        for im in self.storage.catalog.list_indexes()? {
-            let started = std::time::Instant::now();
-            if (im.index_type.eq_ignore_ascii_case("BMP")
-                || im.index_type.eq_ignore_ascii_case("SPARSE"))
-                && !self.can_recover_whole_index(&im)?
-            {
-                continue;
-            }
-            if is_secondary_kind(&im.index_type) {
-                let function = self.functional_from_meta(&im);
-                if let Some(function) = &function {
-                    self.register_functional_index(
-                        &im.table,
-                        &im.column,
-                        &function.base,
-                        &function.func,
-                        &function.returns,
-                    );
-                }
-                self.load_secondary_index(&im, function.as_ref())?;
-            }
-            // A vector index's persisted HNSW graph, loaded so the search path
-            // can walk it (best-effort: a table without a mirror just brute
-            // forces).
-            if im.index_type.eq_ignore_ascii_case("HNSW") {
-                let segments = self.load_vector_indexes(&im.table, &im.name);
-                if !segments.is_empty() {
-                    let tkey = self.table_key(&im.table);
-                    self.tables
-                        .lock()
-                        .unwrap()
-                        .entry(tkey)
-                        .or_default()
-                        .vector
-                        .insert(im.id, segments.into_iter().map(Arc::new).collect());
-                }
-            }
-            // A BMP index maps its chunks and rebuilds its tail from the rows
-            // they do not cover, like a secondary index: without this the
-            // registry has no entry after a reopen, so the write hook
-            // (`update_sparse_indexes`) has nothing to feed and the next
-            // `DumpIndex` seals an empty tail - which is why the second run of
-            // a mutated table produced no second chunk.
-            if (im.index_type.eq_ignore_ascii_case("BMP")
-                || im.index_type.eq_ignore_ascii_case("SPARSE"))
-                && self
-                    .table_schema(&im.table)?
-                    .iter()
-                    .any(|c| c == &im.column)
-            {
-                let width = self
-                    .table_schema(&im.table)
-                    .ok()
-                    .and_then(|s| s.iter().position(|c| c == &im.column))
-                    .and_then(|i| self.column_types(&im.table).ok()?.get(i).cloned())
-                    .map(|ty| sparse_idx_width(&ty));
-                if let Some(width) = width {
-                    let _ = self.sparse_index_by_id(&im.table, &im.column, im.id, width);
-                }
+        let started = std::time::Instant::now();
+        if (im.index_type.eq_ignore_ascii_case("BMP")
+            || im.index_type.eq_ignore_ascii_case("SPARSE"))
+            && !self.can_recover_whole_index(im)?
+        {
+            return Ok(());
+        }
+        if is_secondary_kind(&im.index_type) {
+            let function = self.functional_from_meta(im);
+            if let Some(function) = &function {
+                self.register_functional_index(
+                    &im.table,
+                    &im.column,
+                    &function.base,
+                    &function.func,
+                    &function.returns,
+                );
             }
```

#### Recent Merged Pull Requests:
- **PR #3660** (2026-12-12): feat(rust): add PostgreSQL protocol compatibility for DBX (@yuzhichang)
- **PR #3659** (2026-12-11): fix(storage): limit durability syncs to written files (@yuzhichang)
- **PR #3658** (2026-12-11): fix(go): return pool capacity for dead connections (@yuzhichang)
- **PR #3657** (2026-12-10): ci(release): stop scheduled nightly releases (@yuzhichang)
- **PR #3656** (2026-12-10): fix(release): include platform in package filenames (@yuzhichang)
- **PR #3655** (2026-12-10): fix(release): package only the requested version (@yuzhichang)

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

## X. storage): limit durability syncs to written files

**RULE**:
When implementing operations in `rust_engine/crates/cli/src/main.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ab58e99e`: storage): limit durability syncs to written files. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust_engine/crates/cli/src/main.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    let catalog_path = catalog_dir(&dir);
    let store: Arc<dyn MetaStore> = Arc::new(
        executor::scheduler()
            .spawn_blocking(move || RocksMetaStore::open(catalog_path))
            .await?,
    );
    let root_to_create = root.clone();
    executor::scheduler()
        .spawn_blocking(move || {
            for sub in ["catalog", "persistence", "wal", "log", "tmp"] {
                let path = root_to_create.join(sub);
                storage::format::create_dir_all_synced(&path)
                    .map_err(|e| common::Error::io(path, e))?;
            }
            Ok::<(), common::Error>(())
        })
        .await?;
            let root = root.join(dir);
            let result = storage::s3::restore_tree(client, &root, prefix).await;
            match result {
            m.flush().await?;
            let e = Arc::new(Engine::open_async(&dir, Default::default()).await?);
            e.install_engine_handle();
        m.flush().await?;
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    // No `spawn_blocking`: the WAL open is async now, so there is no long
    // blocking call left to move. The catalog's RocksDB open and one
    // `create_dir_all` stay synchronous - both are the reference's own
    // `KVInstance::Init`, and a `mkdir` is a single syscall.
    let store: Arc<dyn MetaStore> = Arc::new(RocksMetaStore::open(catalog_dir(&dir))?);
    std::fs::create_dir_all(dir.join("wal")).map_err(|e| common::Error::Io {
        path: dir.join("wal"),
        source: e,
    })?;
    for sub in ["catalog", "persistence", "wal", "log", "tmp"] {
        std::fs::create_dir_all(root.join(sub)).map_err(|e| common::Error::Io {
            path: root.join(sub),
            source: e,
        })?;
    }
            match storage::s3::restore_tree(client, &root.join(dir), prefix) {
            m.flush()?;
            let e = Engine::open_async(&dir, Default::default()).await?;
        m.flush()?;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ab58e99e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
