# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: infiniflow-infinity-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow-infinity-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T15:32:18.109Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-infiniflow-infinity-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow-infinity-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T15:32:18.109Z`  
> **Learning ID**: `LEARN-EVO-infiniflow-infinity-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from infiniflow-infinity-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/infiniflow-infinity-learnings.md`  
> **Source**: github ([https://github.com/infiniflow/infinity](https://github.com/infiniflow/infinity))  
> **Source Version**: `1fb7cf22`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T15:32:10.065Z  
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
> **Harvest Timestamp**: 2026-12-08T15:32:10.058Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `infiniflow/infinity`
- **Description**: The AI-native database built for LLM applications, providing incredibly fast hybrid search of dense vector, sparse vector, tensor (multi-vector), and full-text.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4790 stars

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
- **Issue #3586** (2026-11-26): **[Bug]:  Rust port: SIFT/GIST 1M HNSW query performance, recall differences, and peak RSS issues**
  *Symptoms*: ### Is there an existing issue for the same bug?  - [x] I have checked the existing issues.  ### Version or Commit ID  e7db7afb80d782150d413f366f85a953830d1332  ### Other environment information  ```Markdown CPU：AMD Ryzen 7 H 260 w/ Radeon 780M Graphics，8 核 16 线程 内存 / Swap：30 GiB RAM / 8 GiB Swap 系统：Ubuntu 26.04 LTS，Linux 7.0.0-38-generic  两端均为 Release 构建，单次只运行一端引擎，使用独立空数据库；同数据、同 SQL、同参数，索引编码均为 plain。 ```  ### Actual behavior and How to reproduce it  在 SIFT / GIST 1M HNSW 基准中观察到以下三个问题。下表为实测范围。  一、Rust 查询延迟更高、QPS 更低  数据集 | 指标 | C++                 | Rust                | Rust/C++ 比值 --          | --     | --                       | --                      | -- SIFT     | p50 | 0.57–0.59 ms | 1.45–1.52 ms | 2.46–2.64× SIFT     | p95 | 0.79–0.89 ms | 1.68–2.06 ms | 2.13–2.32× SIFT     | QPS | 1646–1660     | 647–701          | 2.35–2.57× GIST    | p50  | 1.82–1.84 ms | 3.85–4.14 ms | 2.09–2.27× GIST    | p95  | 2.36–2.48 ms | 4.46–4.92 ms |  1.80–2.08× GIST    | QPS | 542–547          | 244–261         | 2.08–2.24×  上述指标均超出 1.5× 性能观察线  二、recall@100 绝对差超过 0.01，但 Rust 更高  | 数据集 | C++ | Rust | Rust − C++ | |---|---:|---:|---:| | SIFT | 0.9832–0.9838 | 0.9953–0.9963 | +0.0115～+0.0131 | | GIST | 0.8684–0.8696 | 0.9355–0.9413 | +0.0659～+0.0729 |  按“绝对差 ≤0.01”的验收口径，两组均超线，但并非 Rust 召回退化。 由于 Rust 召回更高，上述查询性能倍数不代表同等召回率下的性能差距。  三、Rust 峰值 RSS 更高  | 数据集 | 指标 | C++ | Rust | Rust/C++ | |---|---|---:|---:|---:| | SIFT | 峰值 RSS | 1.89–1.91 GiB | 3.54 GiB | 1.85–1.87× | | SIFT | 稳态 RSS | 1.26–1.29

- **Issue #3573** (2026-11-30): **Rust port: GIST/SIFT 1M import memory blowup, fulltext cache and stemming inconsistencies, and vector benchmark gaps**
  *Symptoms*: 汇总 Rust 端口与 C++ 参考引擎在 GIST / SIFT 1M 导入、全文检索、向量检索基准中暴露的 6 个问题。分两部分：导入与全文检索（issue1）、向量检索性能（issue2）。  复现环境：Rust 二进制 `rust_engine/target/release/infinity`，Release 构建，单次只运行一端引擎，独立空数据库。  ---  ## 一、Rust 版 GIST 导入内存爆炸  数据：GIST 1M，100 万条 960 维 float32，fvecs 文件 3,844,000,000 字节。  ```sql CREATE TABLE gist (col1 EMBEDDING(FLOAT,960)); COPY gist FROM '/path/to/gist_base.fvecs' WITH (FORMAT fvecs); ```  | 引擎 | 导入峰值 / 耗时 | |---|---| | C++ | 高水位约 163 MiB，15–16 秒完成 | | Rust | 约 131 秒时 RSS 已达 24.046 GiB，触发保护中止，导入未完成 |  `MALLOC_ARENA_MAX=2` 下采样：RSS 24.046 GiB，RssAnon 24.034 GiB，RssFile 0.012 GiB。该值是中止前的采样峰值，不是完整导入的自然峰值，本次也没有确认的内核 OOM。  问题出在导入阶段，与是否建 HNSW 索引无关（HNSW 测试与暴力搜索测试共用这条 fvecs 导入路径）。  **分析**：二进制向量被全量转换成文本，并在发布、写块过程中产生完整副本。  1. `import.rs` 用 `std::fs::read` 一次性读入约 3.84 GB 文件，没有逐记录 / 分批读取。 2. `binary_vector_rows` 把每个 f32 格式化成字符串，再将一行拼成一个 `Literal::Str`，所有行累积在 `Vec<Vec<Literal>>` 中——除原始二进制外还多一份完整向量文本，且文本长度取决于数值与格式化方式，不能按原文件大小估算。 3. `publish_rows` 为所有行构造 `Vec<Value>`，embedding 仍为字符串；`coerce_row` 再用 `row.to_vec()` 深拷贝字符串进 append buffer。此时可能同时保留 Literal 文本、published Value 文本、正在生成的 buffer 文本。 4. `write_blocks_mode_with` 用 `pending_rows.clone()` 再次复制整个 append buffer。  这些副本并非始终同时驻留（原始字节和 published 都会在进入下一阶段前释放），但多处全量暂存与深拷贝与实测匿名内存占用相符。本次未做堆分配分析，无法确定触线瞬间的具体步骤。  CSV 已有 8192 行分批读取与分批发布，fvecs 走的是全量物化路径；但 CSV 仍会累积全部编码文本、提交和写块仍有全量复制，所以仅切换发布函数不足以保证解决问题。  **可能方向**：fvecs 改缓冲读取、按记录解析、按批次落块；优先直接传 f32 / 二进制列块，减少文本化与反向解析；调整提交、发布、写块接口去掉全量文本与 `pending_rows` 深拷贝；复用 8192 行分批机制同时控制暂存规模，并保持整条 COPY 的事务、回滚、恢复语义。  修复后
  **Post-Mortem & Fix Analysis**:
  > 核对结果：逐条对着 `upstream/main`（f16f3c56f）的代码核实，并实测了可量化的几项。6 个问题全部成立；其中第 2、3 条的描述需要修正。  测量环境：16 vCPU / 30 GiB，机器**非独占**（同时有其它会话在跑）。本地 Release 二进制基于 `upstream/main` 之后的本分支构建；已确认该分支相对 `upstream/main` 未改动下文涉及的 `import.rs`、`knn_scan.rs`、`expression/`、`lvq.rs`。  ---  ## 1. Rust 导入内存爆炸 —— 成立，机制完全对得上  | 环节 | 位置 | |---|---| | FVECS/BVECS/CSR 一律整文件读入（仅 CSV 流式） | `rust_engine/crates/executor/src/engine/import.rs:50` | | 每个 f32 格式化后拼成一条 `Literal::Str`，全部驻留 | `import.rs:562-615` | | `encode_row_stored` + `parse_stored_row` 再走一遍文本 | `engine/statements.rs:2140` | | `coerce_row` 深拷贝进 append buffer | `blocks/engine.rs:7587` | | `pending_rows.clone()` 全量复制 | `blocks/engine.rs:599` |  **实测**：SIFT 1M（0.52 GB fvecs，128 维）导入峰值 RSS **2.21 GiB（4.2×）**，26.9 s。按实测文本 335 B/行线性外推到 960 维约 2.4 KB/行 → 约 2.4 GB 文本 + 1M 行结构开销 + 一份解析结果 + append buffer，与 24 GiB 量级相符。  原文"多个副本不会同时驻留"的限定是正确的，无需修改。  ## 2. C++ 全文缓存 —— 定位对，但根因比"少调一次 Invalidate"更严重  代码事实核对无误：`PopulateFtIndexInner` 的自动 dump 分支（`src/storage/new_txn/new_txn_index_imp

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

### Incident Patch 1: `42580837` (2026-12-08)
**Commit Message**: fix(rust-engine): order negative BIGINT/DATETIME/TIMESTAMP secondary keys by value (#3642)

Fixes #3641

## Summary

`Key::ordered_bytes` gives the byte order of a secondary index's memory
tail and of every bitmap build's sort. For `Key::I64` it used
`ordered_u64_bits`, the float mapping, which flips every bit of a
negative value, so negative `BIGINT`, `DATETIME` and `TIMESTAMP` keys
sorted backwards (`-2` after `-1`). A range between two negative values
became a reversed `BTreeMap` range and panicked while the tail's lock
was held, so every later query on that index failed with a poisoned lock
until a restart. Other queries missed rows or returned nothing (the
table in #3641).

`I64` now flips only its sign bit, as `I32` and the narrower integers
already do; `from_ordered_bytes` inverts it. `ordered_bytes` is used
only in memory (tail keys, and the sort and decode between tail keys and
chunk keys); chunks store raw key bits, so the file format does not
change.

Directories written by `main` with negative keys (default and
`cardinality = low`, built over rows or dumped from the tail, `BIGINT`
and `DATETIME`): `main` panics on reading them back; with this change
every query matches 

**File**: `rust_engine/crates/executor/src/engine/integer_key_order_ut.rs` (added, +140/-0)
```diff
@@ -0,0 +1,140 @@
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
+//! Negative 64-bit keys in a secondary index.
+//!
+//! The memory tail and the bitmap build order keys by `Key::ordered_bytes`.
+//! An `i64` key once took the float mapping, which flips every bit of a
+//! negative value and so reverses the order of negative keys: a range between
+//! two negative values was empty (or panicked inside the tail's map), and a
+//! range reaching below zero lost the negative rows. Every query here runs on
+//! `t`, which carries the index, and on `u`, an unindexed copy holding the same
+//! rows.
+
+use super::*;
+use tempfile::tempdir;
+
+const LAYOUTS: [&str; 2] = ["", " WITH (cardinality = low)"];
+
+async fn ids(e: &Engine, sql: &str) -> Vec<i64> {
+    let mut out = Vec::new();
+    for result in e.execute(sql).await.unwrap() {
+        if let QueryResult::Rows { .. } = result {
+            out.extend(
+                result
+                    .rows_text()
+                    .iter()
+                    .map(|row| row[0].parse::<i64>().unwrap()),
+            );
+        }
+    }
+    out.sort_unstable();
+    out
+}
+
+async fn check(e: &Engine, what: &str, predicates: &[&str]) {
+    for predicate in predicates {
+        let want = ids(e, &format!("SELECT id FROM u WHERE {predicate};")).await;
+        let got = ids(e, &format!("SELECT id FROM t WHERE {predicate};")).await;
+        assert_eq!(got, want, "{what}: `{predicate}`, indexed vs. not");
+    }
+}
+
+/// Rows written after `CREATE INDEX` sit in the memory tail until a dump; the
+/// same queries then run against the dumped chunk and after a reopen.
+async fn check_tail_dump_reopen(ty: &str, values: &[&str], predicates: &[&str]) {
+    for layout in LAYOUTS {
+        let what = |stage: &str| format!("{ty}{layout}, {stage}");
+        let dir = tempdir().unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        for table in ["t", "u"] {
+            e.execute(&format!("CREATE TABLE {table} (id INT, v {ty});"))
+                .await
+                .unwrap();
+        }
+        e.execute(&format!("CREATE INDEX i ON t (v){layout};"))
+            .await
+            .unwrap();
+        let rows: Vec<String> = values
+            .iter()
+            .enumerate()
+            .map(|(id, v)| format!("({id}, {v})"))
+            .collect();
+        for table in ["t", "u"] {
+            e.execute(&format!("INSERT INTO {table} VALUES {};", rows.join(", ")))
+                .await
+                .unwrap();
+        }
+        check(&e, &what("in the tail"), predicates).await;
+        e.dump_index_transaction("t", "i").await.unwrap();
+        check(&e, &what("dumped"), predicates).await;
+        e.flush().await.unwrap();
+        drop(e);
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        check(&e, &what("reopened"), predicates).await;
+    }
+}
+
+#[tokio::test]
+async fn a_bigint_index_orders_negative_keys() {
+    check_tail_dump_reopen(
+        "BIGINT",
+        &[
+            "-5",
+            "-2",
+            "-1",
+            "0",
+            "3",
+            "-9223372036854775807",
+            "9223372036854775807",
+        ],
+        &[
+            "v > -3 AND v < 0",
+            "v >= -5 AND v <= -2",
+            "v < 3",
+            "v <= -1",
+            "v >= -2",
+            "v = -2",
+            "v < -9223372036854775806",
+        ],
+    )
+    .await;
+}
+
+#[tokio::test]
+async fn a_timestamp_index_orders_dates_before_1970() {
+    for ty in ["DATETIME", "TIMESTAMP"] {
+        check_tail_dump_reopen(
+            ty,
+            &[
+                "'1950-06-01 00:00:00'",
+                "'1960-01-01 12:00:00'",
+                "'1969-12-31 23:59:59'",
+                "'1970-01-01 00:00:00'",
+                "'2001-01-01 00:00:00'",
+            ],
+            &[
+                "v > '1955-01-01 00:00:00' AND v < '1969-12-31 23:59:59'",
+                "v < '1970-01-01 00:00:00'",
+                "v >= '1960-01-01 12:00:00'",
+                "v = '1960-01-01 12:00:00'",
+            ],
+        )
+        .await;
+    }
+}
```

**File**: `rust_engine/crates/executor/src/engine/mod.rs` (modified, +2/-0)
```diff
@@ -62,6 +62,8 @@ pub(crate) mod ddl;
 pub(crate) mod dml;
 #[cfg(test)]
 mod fulltext_big_ut;
+#[cfg(test)]
+mod integer_key_order_ut;
 pub(crate) mod statements;
 #[cfg(test)]
 mod tests_ut;
```

**File**: `rust_engine/crates/storage/src/secondary_index/secondary_segment_pgm.rs` (modified, +59/-2)
```diff
@@ -249,10 +249,14 @@ impl Key {
     /// slices its ordered `RcuMultiMap`, instead of decoding every key. It is
     /// **not** the chunk layout - a chunk stores the key's raw little-endian
     /// `OrderedKeyType` bits, which is what the reference writes.
+    ///
+    /// An `i64` flips only its sign bit, like the narrower integers. The float
+    /// mapping (`ordered_u64_bits`) also flips a negative value's other bits,
+    /// which reverses the order of negative integers.
     pub fn ordered_bytes(self) -> Vec<u8> {
         match self {
             Key::U64(v) => v.to_be_bytes().to_vec(),
-            Key::I64(v) => ordered_u64_bits(v as u64).to_be_bytes().to_vec(),
+            Key::I64(v) => ((v as u64) ^ (1 << 63)).to_be_bytes().to_vec(),
             Key::I32(v) => ((v as u32) ^ (1 << 31)).to_be_bytes().to_vec(),
             Key::F32(v) => ordered_u32_bits(v.to_bits()).to_be_bytes().to_vec(),
             Key::F64(v) => ordered_u64_bits(v.to_bits()).to_be_bytes().to_vec(),
@@ -267,7 +271,7 @@ impl Key {
         Some(match kind {
             KeyKind::U64 => Key::U64(u64::from_be_bytes(bytes.try_into().ok()?)),
             KeyKind::I64 => {
-                Key::I64(unordered_u64_bits(u64::from_be_bytes(bytes.try_into().ok()?)) as i64)
+                Key::I64((u64::from_be_bytes(bytes.try_into().ok()?) ^ (1 << 63)) as i64)
             }
             KeyKind::I32 => {
                 Key::I32(((u32::from_be_bytes(bytes.try_into().ok()?)) ^ (1 << 31)) as i32)
@@ -3025,4 +3029,57 @@ mod tests {
         let path = dir.path().join("json.idx");
         assert!(write_secondary_segment_typed(&path, KeyKind::Bytes, &[]).is_err());
     }
+
+    /// `ordered_bytes` is the order of the memory tail and of every bitmap
+    /// build, so two keys of one kind compare byte-wise as `Key::order`
+    /// compares them, and decode back to themselves. An `i64` once took the
+    /// float mapping, which flips a negative value's other bits: `-2` sorted
+    /// after `-1`.
+    #[test]
+    fn ordered_bytes_sort_as_keys_compare() {
+        let kinds: [Vec<Key>; 8] = [
+            [
+                i64::MIN,
+                i64::MIN + 1,
+                -(1 << 53) - 1,
+                -(1 << 53),
+                -2,
+                -1,
+                0,
+                1,
+                1 << 53,
+                i64::MAX,
+            ]
+            .map(Key::I64)
+            .to_vec(),
+            [i32::MIN, i32::MIN + 1, -2, -1, 0, 1, i32::MAX]
+                .map(Key::I32)
+                .to_vec(),
+            [i16::MIN, -2, -1, 0, 1, i16::MAX].map(Key::I16).to_vec(),
+            [i8::MIN, -2, -1, 0, 1, i8::MAX].map(Key::I8).to_vec(),
+            [0, 1, 1 << 63, u64::MAX].map(Key::U64).to_vec(),
+            [f64::MIN, -2.5, -1.0, 0.0, 1.0, f64::MAX]
+                .map(Key::F64)
+                .to_vec(),
+            [f32::MIN, -2.5, -1.0, 0.0, 1.0, f32::MAX]
+                .map(Key::F32)
+                .to_vec(),
+            [false, true].map(Key::Bool).to_vec(),
+        ];
+        for keys in kinds {
+            for a in &keys {
+                for b in &keys {
+                    assert_eq!(
+                        a.ordered_bytes().cmp(&b.ordered_bytes()),
+                        a.order(b),
+                        "{a:?} against {b:?}"
+                    );
+                }
+                assert_eq!(
+                    Key::from_ordered_bytes(a.kind(), &a.ordered_bytes()),
+                    Some(*a)
+                );
+            }
+        }
+    }
 }
```

---

### Incident Patch 2: `1fb7cf22` (2026-12-08)
**Commit Message**: fix: package the Rust engine and correct runtime configuration and cleanup (#3623)

**File**: `.github/workflows/release.yml` (modified, +268/-198)
```diff
@@ -1,5 +1,28 @@
 name: release
 
+# Builds one set of packages per architecture by calling scripts/release.sh on a
+# runner of that architecture, then publishes them to a single GitHub release.
+#
+# The script owns the packaging: it runs `cargo build --release`, assembles
+# `infinity` (binary + unit + config) and `infinity-dev` (static archives +
+# headers + pkg-config) at a dev version and, for official tags, a release
+# version. It links the static C++ runtime on Linux. This workflow only
+# decides *which* arch runs where, and does the one thing the script cannot do
+# per-arch: the multi-arch Docker image.
+#
+# Why one job per architecture rather than one job building all of them:
+#   - `release.sh` packages the host's own architecture only, deliberately. A
+#     cross-compiled Rust binary is a different toolchain problem (workflow 3
+#     of AGENTS.md section 3), and a package whose binary is the wrong machine
+#     code is worse than a missing package.
+#   - `ubuntu-24.04-arm` is a native arm64 runner, so arm64 needs no QEMU.
+#   - macOS is a separate job because it ships a tarball only and needs no
+#     dpkg/rpm.
+#
+# Both Linux runners are pinned to 24.04 rather than `-latest`: the binary links
+# against the runner's glibc, and 24.04 is the documented floor (glibc 2.39).
+# `-latest` would silently raise that floor when GitHub moves it.
+
 on:
   schedule:
     - cron: '0 13 * * *'  # This schedule runs every 13:00:00Z(21:00:00+08:00)
@@ -21,6 +44,11 @@ concurrency:
   group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
   cancel-in-progress: true
 
+env:
+  # Every job builds the same commit; a shallow clone is enough for that and
+  # makes the checkout faster than the C++ pipeline's `submodules: recursive`.
+  RUST_BACKTRACE: "1"
+
 jobs:
   prepare:
     runs-on: ubuntu-latest
@@ -47,203 +75,266 @@ jobs:
           echo "release_tag=${RELEASE_TAG}" >> ${GITHUB_OUTPUT}
           echo "prerelease=${PRERELEASE}" >> ${GITHUB_OUTPUT}
 
-  build:
+  # One job per architecture. `arch` names the runner and the package suffix;
+  # `target_cpu` is what release.sh uses to name an x86-64 microarchitecture
+  # level and is empty for arm64.
+  #
+  # Package sets are uploaded to the same release from every job (gh upload
+  # --clobber merges rather than replaces), so no arch waits for another.
+  packages:
     needs: prepare
+    name: packages (${{ matrix.arch }}${{ matrix.target_cpu && format('-{0}', matrix.target_cpu) || '' }})
     strategy:
+      fail-fast: false
       matrix:
+        # Only the x86-64-v3 baseline ships: v2 is below what the SIMD kernels
+        # are worth compiling against and v4 excludes every CPU older than
+        # Sapphire Rapids, so neither was ever a level anyone installed.
+        #
+        # `os` is spelled out on every entry, not only on macOS: a `!matrix.os`
+        # condition reading an *undefined* key is not obvious, and two rows
+        # differing only in `runs-on` are what make the job name ambiguous.
+        #
+        # The amd64 runner is pinned to `ubuntu-24.04` rather than
+        # `ubuntu-latest`: the binary is linked against the build host's glibc,
+        # and the documented floor (glibc 2.39) is exactly 24.04's. `-latest`
+        # moves to the next LTS on its own schedule, which would raise the floor
+        # of the published packages without a line changing here.
         include:
-          # - target: x64-v1
-          #   builder_image: infiniflow/infinity-x64-x64-v1-builder:latest
-          - target: x64-v2
-            builder_image: infiniflow/infinity-x64-x64-v2-builder:latest
-          - target: x64-v3
-            builder_image: infiniflow/infinity-x64-x64-v3-builder:latest
-          - target: x64-v4
-            builder_image: infiniflow/infinity-x64-x64-v4-builder:latest
-          - target: arm64
-            builder_image: infiniflow/infinity-x64-arm64-builder:latest
-    runs-on: ubuntu-latest
+          - os: linux
+            arch: amd64
+            runs-on: ubuntu-24.04
+            target_cpu: x86-64-v3
+          - os: linux
+            arch: arm64
+            runs-on: ubuntu-24.04-arm
+            target_cpu: ""
+          - os: darwin
+            arch: arm64
+            runs-on: macos-latest
+            target_cpu: ""
+    runs-on: ${{ matrix.runs-on }}
     steps:
-    - name: Check out code
-      uses: actions/checkout@v6
-      with:
-        submodules: recursive
-
-    - name: Start builder container
-      run: |
-        BUILDER_CONTAINER=infinity_builder
-        echo "BUILDER_CONTAINER=${BUILDER_CONTAINER}" >> ${GITHUB_ENV}
-        TZ=$(readlink -f /etc/localtime | awk -F '/zoneinfo/' '{print $2}')
-        docker run -d --name ${BUILDER_CONTAINER} -e TZ=${TZ} -e UV_INDEX=https://pypi.org/simple/ -v ${PWD}:/infinity ${{ matrix.builder_image }}
-
-    - name: Create libstdc++ modules JSON for cross-compilation
-      run: |
-        case ${{ matrix
```

**File**: `.gitignore` (modified, +4/-0)
```diff
@@ -167,3 +167,7 @@ vcpkg_installed/
 # test/data); the C++ CI copies it the same way.
 python/test/data/
 .scratch/
+
+# Snapshots written by the crapper/dryer/mutator quality tools
+# (ub-mode), at any depth: <root>/.metrics/crap.edn, dry.edn, mutate/.
+.metrics/
```

**File**: `AGENTS.md` (modified, +14/-44)
```diff
@@ -74,37 +74,12 @@ configure into an hour of compiling ~222 vcpkg ports from source:
 3. **Pass the overlay triplet and the chainload toolchain**, because the
    triplet definition lives in this repository, not in the image's vcpkg tree.
 
-The `ymake` wrapper does all of this (see §3.2). The raw commands it runs, for
-reference:
-
-```bash
-# $HOME is mounted at the same path, so a checkout under it is visible inside
-# the container at $PWD. A checkout elsewhere needs `-v "$PWD:$PWD"` as well.
-docker run -d --privileged --name infinity_build_x64_v3 \
-    -v $HOME:$HOME -v /boot:/boot -v /var/infinity:/var/infinity \
-    --network host infiniflow/infinity-x64-x64-v3-builder:latest
-
-# Once per container: libstdc++'s C++23 module metadata is not in the image.
-docker exec infinity_build_x64_v3 bash -c \
-  "cp $PWD/.github/workflows/x64-x64-libstdc++.modules.json \
-      /x86_64-linux-gnu/lib/gcc/x86_64-linux-gnu/15.2.0/libstdc++.modules.json"
-
-docker exec infinity_build_x64_v3 bash -c "
-  cd $PWD &&
-  SYS_ROOT=/x86_64-linux-gnu/x86_64-linux-gnu/sysroot/ GCC_TOOLCHAIN=/x86_64-linux-gnu \
-  cmake -G Ninja \
-    -DCMAKE_C_COMPILER=clang-20 -DCMAKE_CXX_COMPILER=clang++-20 \
-    -DCMAKE_TOOLCHAIN_FILE=\$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake \
-    -DVCPKG_CHAINLOAD_TOOLCHAIN_FILE=$PWD/cmake/toolchains/x86_64-linux-v3.cmake \
-    -DVCPKG_OVERLAY_TRIPLETS=$PWD/cmake/triplets \
-    -DVCPKG_TARGET_TRIPLET=x64-linux-v3 \
-    -DCMAKE_CXX_STDLIB_MODULES_JSON=/x86_64-linux-gnu/lib/gcc/x86_64-linux-gnu/15.2.0/libstdc++.modules.json \
-    -DCMAKE_BUILD_TYPE=Debug -S $PWD -B $PWD/cmake-build-debug"
-```
-
-`SYS_ROOT` and `GCC_TOOLCHAIN` are consumed by
+The `ymake` wrapper does all of this (see §3.2); `scripts/ymake.sh` is the
+readable form of the exact `docker run` / `docker exec` / `cmake` invocation,
+including the one-per-container copy of `libstdc++.modules.json` that the image
+lacks. `SYS_ROOT` and `GCC_TOOLCHAIN` are consumed by
 `cmake/triplets/x64-linux-v3.cmake`, which expands them into the per-port build
-commands. Without them the vcpkg ports fail to compile.
+commands; without them the vcpkg ports fail to compile.
 
 ### 3.2 `ymake` — the build shortcut
 
@@ -139,11 +114,10 @@ below are root-relative (`./scripts/ymake.sh`); from a subdirectory use
 - `init` wipes the build directory and reconfigures, so it costs a full rebuild
   of Infinity. It is applied implicitly when the build directory has no
   `CMakeCache.txt`. To reconfigure **without** wiping, run `cmake` by hand
-  inside the container with the same arguments (see §3.1), pointing `-B` at the
-  build directory you want (`cmake-build-debug`, `cmake-build-reldeb`,
-  `cmake-build-release`) and `-DCMAKE_BUILD_TYPE` at its matching type
-  (`Debug`, `RelWithDebInfo`, `Release`) — a Debug invocation against a Release
-  directory only rewrites the Debug one.
+  inside the container with the same arguments (see §3.1), pointing `-B` and
+  `-DCMAKE_BUILD_TYPE` at the build directory and type you want. CMake always
+  rewrites the directory `-B` names, even when its name does not match the
+  `CMAKE_BUILD_TYPE` you pass.
 - A configure on a fresh container resolves every vcpkg port from the image's
   binary cache; there is no compile step. If it starts building ports, the
   triplet or the cache mount is wrong — see §3.1.
@@ -469,10 +443,9 @@ so what a job *contains* matters as much as how long it takes. A function that
 mixes concerns is a poor job even when each part looks cheap:
 
 - **Separate CPU from I/O.** A function that decodes a block (CPU) and then
-  `fsync`s it (I/O) holds a pool thread through both. Under load the I/O half
-  sits waiting for the disk while the CPU half sits waiting for a thread,
-  and the two queues feed each other. Do the I/O in the caller (awaited) and
-  pool only the CPU, or the reverse.
+  `fsync`s it (I/O) holds a pool thread through both, and under load the two
+  queues feed each other. Do the I/O in the caller (awaited) and pool only the
+  CPU, or the reverse.
 - **Separate I/O from locks.** A job that takes a lock and then reads a file
   makes every other waiter queue behind the disk. Take the lock, copy what is
   needed, release it, then do the I/O.
@@ -588,11 +561,8 @@ async" wrapper:
   parked-worker path §7.2 forbids.
 - Move owned data into the job and return it, instead of cloning; the clone can
   cost more than the work you moved.
-- **The leaf must be pure CPU — split it if it is not.** A job that mixes
-  decoding with `fsync`, or takes a lock and then reads a file, holds a pool
-  thread through both and can deadlock against another job on the same
-  saturated pool. §7.5 gives the split rules; the fan-out signature enforces
-  the shape by taking a synchronous body that cannot await.
+- **The leaf must be pure CPU — split it if it is not** (§7.5). The fan-out
+  signature enforces the shape by taking a synchronous body that cannot await.
 - `block_in_place` is **not** an a
```

**File**: `README.md` (modified, +6/-6)
```diff
@@ -53,17 +53,17 @@ Supports a wide range of data types including strings, numerics, vectors, and mo
 
 - Intuitive Python API. See the [Python API](https://infiniflow.org/docs/dev/pysdk_api_reference)
 - A single-binary architecture with no dependencies, making deployment a breeze.
-- Embedded in Python as a module and friendly to AI developers.  
+- Embedded in Python as a module and friendly to AI developers.
 
 ## 🎮 Get Started
 
-This section provides guidance on deploying the Infinity database using Docker, with the client and server as separate processes. 
+This section provides guidance on deploying the Infinity database using Docker, with the client and server as separate processes.
 
 ### Prerequisites
 
-- CPU: x86_64 with AVX2 support.
+- CPU: x86-64-v3 (AVX2 and BMI2; a VM that exposes AVX2 but not BMI2 will fault with an illegal instruction).
 - OS:
-  - Linux with glibc 2.17+.
+  - Linux (the image carries its own glibc; native packages need glibc 2.39+).
   - Windows 10+ with WSL/WSL2.
   - MacOS
 - Python: Python 3.11+.
@@ -85,7 +85,7 @@ If you are on Windows 10+, you must enable WSL or WSL2 to deploy Infinity using
 1. Follow [this](https://learn.microsoft.com/en-us/windows/wsl/systemd) to enable systemd inside WSL2.
 2. Install docker-ce according to the [instructions here](https://docs.docker.com/engine/install/ubuntu).
 3. If you have installed Docker Desktop version 4.29+ for Windows: **Settings** **>** **Features in development**, then select **Enable host networking**.
-4. Pull the Docker image and start Infinity: 
+4. Pull the Docker image and start Infinity:
 
    ```bash
    sudo mkdir -p /var/infinity && sudo chown -R $USER /var/infinity
@@ -104,7 +104,7 @@ pip install infinity-sdk==0.7.5
 ```python
 import infinity
 
-infinity_obj = infinity.connect(infinity.NetworkAddress("<SERVER_IP_ADDRESS>", 23817)) 
+infinity_obj = infinity.connect(infinity.NetworkAddress("<SERVER_IP_ADDRESS>", 23817))
 db_object = infinity_object.get_database("default_db")
 table_object = db_object.create_table("my_table", {"num": {"type": "integer"}, "body": {"type": "varchar"}, "vec": {"type": "vector, 4, float"}})
 table_object.insert([{"num": 1, "body": "unnecessary and harmful", "vec": [1.0, 1.2, 0.8, 0.9]}])
```

**File**: `conf/postinst` (modified, +6/-0)
```diff
@@ -7,3 +7,9 @@ fi
 mkdir -p /var/infinity && chown -R infinity /var/infinity
 
 mkdir -p /usr/share/infinity/resource && chown -R infinity /usr/share/infinity/resource
+
+# The upgrade script stops the active unit. RPM runs this after removing the
+# old package, and Debian runs it after unpacking the new one.
+if [ -e /run/infinity.was-active ] && systemctl daemon-reload && systemctl start infinity; then
+    rm -f /run/infinity.was-active
+fi
```

**File**: `docs/getstarted/deploy_infinity_server.mdx` (modified, +14/-3)
```diff
@@ -15,14 +15,14 @@ This document provides guidance on deploying the Infinity database using binary,
 
 ## Prerequisites
 
-- CPU: x86_64 with AVX2 support.
+- CPU: x86-64-v3 (AVX2 and BMI2; a VM that exposes AVX2 but not BMI2 will fault with an illegal instruction).
 - OS: 
-  - Linux with glibc 2.17+.
+  - Linux with glibc 2.39+ (Ubuntu 24.04, Debian 13, RHEL 10 or later).
   - Windows 10+ with WSL/WSL2.
 
 ## Install Infinity server
 
-This section provides instructions on deploying Infinity using binary package on Linux x86_64. You can download the binary package (deb, rpm, or tgz) for your Linux system from https://github.com/infiniflow/infinity/releases. The prebuilt packages are compatible with Linux distributions based on glibc 2.17 or later, for example, RHEL 7, Debian 8, Ubuntu 14.04.
+This section provides instructions on deploying Infinity using binary package on Linux x86_64. You can download the binary package (deb, rpm, or tgz) for your Linux system from https://github.com/infiniflow/infinity/releases. The prebuilt packages require glibc 2.39 or later, for example Ubuntu 24.04, Debian 13, RHEL 10. On a host with an older glibc, `rpm -i` rejects the dependency and `dpkg -i` installs it unconfigured; a tarball installs but the server fails to start with a `GLIBC_2.39 not found` loader error, because the binary is built against the build host's libc.
 
 
 <Tabs
@@ -56,6 +56,17 @@ sudo systemctl start infinity
   </TabItem>
 </Tabs>
 
+For a Linux runtime tarball, unpack the archive and run `sudo ./install.sh` from its top-level directory. Before starting the systemd unit, create the `infinity` service account if needed and give it ownership of its working directory. For a fresh host:
+
+```bash
+sudo useradd --system --create-home --home-dir /var/infinity infinity
+sudo install -d -o infinity /var/infinity
+sudo systemctl daemon-reload
+sudo systemctl start infinity
+```
+
+On upgrade, the tarball installer keeps your `infinity_conf.toml` and writes the packaged settings beside it as `infinity_conf.toml.default`.
+
 ## Install Infinity client
 
 ```
```

**File**: `docs/getstarted/quickstart.mdx` (modified, +2/-2)
```diff
@@ -11,9 +11,9 @@ A quickstart guide.
 
 ## Prerequisites
 
-- CPU: x86_64 with AVX2 support.
+- CPU: x86-64-v3 (AVX2 and BMI2; a VM that exposes AVX2 but not BMI2 will fault with an illegal instruction).
 - OS:
-  - Linux with glibc 2.17+.
+  - Linux (the image carries its own glibc; native packages need glibc 2.39+).
   - Windows 10+ with WSL/WSL2.
   - MacOS
 - Python: Python 3.10+.
```

**File**: `rust_engine/.cargo/config.toml` (modified, +3/-4)
```diff
@@ -86,10 +86,9 @@ rustflags = [
 # `std::simd`'s `f32x8` can use 256-bit SVE registers instead of being split
 # across two 128-bit NEON ones. The default `generic` target has `neon` only.
 #
-# This is a bigger commitment than the x86 side: `sve2` is absent from ARMv8
-# parts, and a binary built this way faults on them. It is pinned because the
-# release lane and the arm64 test lane both run on that hardware; a build meant
-# for older ARM servers needs the override changed to `generic`.
+# `sve2` is absent from ARMv8 parts, and a binary built this way faults on them.
+# The ARMv9 test lane runs on that hardware. `scripts/release.sh` instead uses
+# `target-cpu=generic` with `-march=armv8-a` for the published Linux packages.
 #
 # The CI also sets `CFLAGS`/`CXXFLAGS_aarch64_unknown_linux_gnu=-mcpu=neoverse-n2`,
 # for the same reason as on x86_64: the RocksDB build script sees the `native`
```

---

### Incident Patch 3: `0822f049` (2026-12-08)
**Commit Message**: fix(rust-engine): read a VARCHAR cell back as its text when an index is built over stored rows (#3644)

**File**: `rust_engine/crates/executor/src/engine/mod.rs` (modified, +2/-0)
```diff
@@ -69,6 +69,8 @@ mod integer_key_order_ut;
 pub(crate) mod statements;
 #[cfg(test)]
 mod tests_ut;
+#[cfg(test)]
+mod varchar_readback_ut;
 
 pub(crate) mod export;
 pub(crate) mod import;
```

**File**: `rust_engine/crates/executor/src/engine/statements.rs` (modified, +41/-12)
```diff
@@ -4577,21 +4577,42 @@ impl Engine {
     /// every row, and a MULTIVECTOR column is rendered float by float - three
     /// secondary indexes reopening over the full walk cost 1.4 GB of tensor
     /// text each on rgrep's 62 k-row table.
+    ///
+    /// Each cell is read back with its column's declared type
+    /// ([`decode_owned_cell`]), as a visible scan reads it, so a `VARCHAR` cell
+    /// stays the text it was stored as. Inferring the type from the text gave
+    /// every index built from these rows `'007'` as the integer 7 and `'1e3'`
+    /// as the float 1000: a secondary index keyed the hash of `7`, a full-text
+    /// index the token `7`, and neither found the row by its own text.
     pub(crate) fn fetch_rows_including_deleted_wanted(
         &self,
         table: &str,
         first: usize,
         wanted: Option<&[usize]>,
     ) -> Result<Vec<(usize, Vec<Value>)>> {
         let name = self.table_key(table);
+        let types = self.column_types(&name).unwrap_or_default();
+        let keeps_text: Vec<bool> = types
+            .iter()
+            .map(|t| crate::blocks::keeps_cell_text(t))
+            .collect();
         // The blocks hold every row a segment ever held, tombstoned slots
         // included - which is what the index mirrors count. The append buffer
         // adds the rows above the last checkpoint, exactly as it does for a
         // visible scan.
         let mut rows: Vec<(usize, Vec<Value>)> = self
             .read_blocks_including_deleted_wanted(&name, first, wanted)
             .into_iter()
-            .map(|(seq, cells)| (seq, cells.iter().map(|c| parse_value(c)).collect()))
+            .map(|(seq, cells)| {
+                let row = cells
+                    .into_iter()
+                    .enumerate()
+                    .map(|(col, cell)| {
+                        decode_owned_cell(keeps_text.get(col).copied().unwrap_or(false), cell)
+                    })
+                    .collect();
+                (seq, row)
+            })
             .collect();
         let seen: std::collections::HashSet<usize> = rows.iter().map(|(seq, _)| *seq).collect();
         rows.extend(
@@ -4869,11 +4890,7 @@ impl Engine {
         }
     }
 
-    /// Decodes one stored cell of column `col`.
-    ///
-    /// A cell of a text column (`VARCHAR`/`JSON`) is returned as the text it
-    /// was stored as; only the other columns go through [`parse_value`], whose
-    /// inference would otherwise re-read `iNF` as the float `inf`.
+    /// Decodes one stored cell of column `col` ([`decode_owned_cell`]).
     pub(crate) fn decode_cell(
         &self,
         _table: &str,
@@ -4886,12 +4903,7 @@ impl Engine {
             .map(|t| crate::blocks::keeps_cell_text(t))
             .unwrap_or(false)
         {
-            // The stored form spells a NULL cell `null` and has no other way to
-            // say it, so that one spelling still decodes as NULL.
-            if cell.eq_ignore_ascii_case("null") {
-                return Ok(Value::Null);
-            }
-            return Ok(Value::Str(cell.to_string()));
+            return Ok(decode_owned_cell(true, cell.to_string()));
         }
         Ok(parse_value(cell))
     }
@@ -14647,6 +14659,23 @@ fn column_of(spec: &str) -> &str {
         .trim()
 }
 
+/// One stored cell as a value. A cell of a `VARCHAR` column (`keeps_text`,
+/// [`crate::blocks::keeps_cell_text`]) is the text it was stored as; every other
+/// cell goes through [`crate::blocks::parse_owned_value`], whose inference would
+/// read `'007'` as the integer 7 and `iNF` as the float `inf`.
+///
+/// The stored form spells a NULL cell `null` and has no other way to say it, so
+/// that one spelling still decodes as NULL.
+pub(crate) fn decode_owned_cell(keeps_text: bool, cell: String) -> Value {
+    if !keeps_text {
+        return crate::blocks::parse_owned_value(cell);
+    }
+    if cell.eq_ignore_ascii_case("null") {
+        return Value::Null;
+    }
+    Value::Str(cell)
+}
+
 /// The field qualifiers (`col:term`) a query string names, in order.
 ///
 /// Used to tell "the grammar did not parse" apart from "the grammar parsed but
```

**File**: `rust_engine/crates/executor/src/engine/varchar_readback_ut.rs` (added, +219/-0)
```diff
@@ -0,0 +1,219 @@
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
+//! An index built from rows the table already holds sees each `VARCHAR` cell
+//! as the text it was stored as.
+//!
+//! The rows an index build, an import or a reopen reads back used to have
+//! their type guessed from the text, so `'007'` came back as the integer 7,
+//! `'1e3'` as the float 1000 and `'-0'` as 0. A secondary index keyed the hash
+//! of that number's text and a full-text index its token, and a lookup of the
+//! cell's own text found nothing. A row the index took from an insert was
+//! keyed by its text, so the answer depended on how the row reached the index.
+
+use super::*;
+use std::path::Path;
+use tempfile::tempdir;
+
+/// Cells that read like a number, a boolean or an empty string - leading
+/// zeros, decimals, an exponent, a negative zero, a negative integer, `iNF`,
+/// `true`, empty text - and one that does not.
+const CELLS: [&str; 10] = [
+    "007",
+    "1.5",
+    "1.50",
+    "1e3",
+    "-0",
+    "-1",
+    "iNF",
+    "true",
+    "",
+    "plain text",
+];
+
+async fn open(dir: &Path) -> Engine {
+    Engine::open_async(dir, Default::default()).await.unwrap()
+}
+
+async fn ids(e: &Engine, sql: &str) -> Vec<String> {
+    let mut out = Vec::new();
+    for result in e.execute(sql).await.unwrap() {
+        if let QueryResult::Rows { .. } = result {
+            out.extend(result.rows_text().into_iter().map(|row| row[0].clone()));
+        }
+    }
+    out.sort_by_key(|id| id.parse::<i64>().unwrap());
+    out
+}
+
+/// Rows `from..to` of `table`, row `i` holding `CELLS[i % CELLS.len()]`.
+async fn insert(e: &Engine, table: &str, from: usize, to: usize) {
+    let values: Vec<String> = (from..to)
+        .map(|i| format!("({i}, '{}')", CELLS[i % CELLS.len()]))
+        .collect();
+    e.execute(&format!(
+        "INSERT INTO {table} VALUES {};",
+        values.join(", ")
+    ))
+    .await
+    .unwrap();
+}
+
+/// `table` answers `v = '<cell>'` for every cell as the unindexed copy `u`
+/// does, and `u` answers with the rows that hold the cell.
+async fn check(e: &Engine, table: &str, rows: usize, context: &str) {
+    for cell in CELLS {
+        let want: Vec<String> = (0..rows)
+            .filter(|i| CELLS[i % CELLS.len()] == cell)
+            .map(|i| i.to_string())
+            .collect();
+        let scan = ids(e, &format!("SELECT id FROM u WHERE v = '{cell}';")).await;
+        assert_eq!(scan, want, "{context}: the unindexed copy, v = '{cell}'");
+        let got = ids(e, &format!("SELECT id FROM {table} WHERE v = '{cell}';")).await;
+        assert_eq!(got, scan, "{context}: {table}, v = '{cell}'");
+    }
+}
+
+/// Both layouts a secondary index is written in: its build over rows the
+/// table holds (`b`), a dump of the rows its memory tail took from inserts
+/// (`d`), and a reopen that maps the chunks or indexes the rows again.
+#[tokio::test]
+async fn a_varchar_index_finds_a_number_like_cell_by_its_text() {
+    for option in ["", " WITH (cardinality = low)"] {
+        let dir = tempdir().unwrap();
+        let e = open(dir.path()).await;
+        for table in ["b", "d", "u"] {
+            e.execute(&format!("CREATE TABLE {table} (id INT, v VARCHAR);"))
+                .await
+                .unwrap();
+        }
+        insert(&e, "b", 0, 36).await;
+        insert(&e, "u", 0, 36).await;
+        e.flush().await.unwrap();
+        e.execute(&format!("CREATE INDEX i ON b (v){option};"))
+            .await
+            .unwrap();
+        check(&e, "b", 36, &format!("build{option}")).await;
+
+        e.execute(&format!("CREATE INDEX i ON d (v){option};"))
+            .await
+            .unwrap();
+        insert(&e, "d", 0, 36).await;
+        e.dump_index_transaction("d", "i").await.unwrap();
+        check(&e, "d", 36, &format!("dump{option}")).await;
+        e.flush().await.unwrap();
+        drop(e);
+
+        let e = open(dir.path()).await;
+        check(&e, "b", 36, &format!("build{option}, reopened")).await;
+        check(&e, "d", 36, &format!("dump{option}, reopened")).await;
+    }
+}
+
+/// `MATCH TEXT` on `b` (indexed over rows it held) and `f` (indexed row by
+/// row) finds each number-like cell by its own text, not by a number's.
+async fn check_fulltext(e: &Engine, context: &str) {
+    let rows_of = |cell: &str| -> Vec<String> {
+        (0..36usize)
+            .filter(|
```

#### Recent Merged Pull Requests:
- **PR #3645** (closed): fix(rust-engine): keep the rows a compaction races with: claim its segment, keep moved appends, conflict on concurrent changes (@nthuat)
- **PR #3644** (2026-12-08): fix(rust-engine): read a VARCHAR cell back as its text when an index is built over stored rows (@nthuat)
- **PR #3642** (2026-12-08): fix(rust-engine): order negative BIGINT/DATETIME/TIMESTAMP secondary keys by value (@nthuat)
- **PR #3638** (2026-12-08): fix(rust-engine): key a FLOAT/DOUBLE secondary index by its value, and step float bounds as floats (@nthuat)
- **PR #3636** (2026-12-08): fix(rust-engine): DROP INDEX … ON <table> drops only that table's index (@nthuat)
- **PR #3634** (2026-12-07): fix(rust-engine): keep each index's options and analyzer through a snapshot restore (@nthuat)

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

## X. rust-engine): order negative BIGINT/DATETIME/TIMESTAMP secondary keys by value

**RULE**:
When implementing operations in `rust_engine/crates/executor/src/engine/integer_key_order_ut.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `42580837`: rust-engine): order negative BIGINT/DATETIME/TIMESTAMP secondary keys by value. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust_engine/crates/executor/src/engine/integer_key_order_ut.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
// Copyright(C) 2026 InfiniFlow, Inc. All rights reserved.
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

//! Negative 64-bit keys in a secondary index.
//!
//! The memory tail and the bitmap build order keys by `Key::ordered_bytes`.
//! An `i64` key once took the float mapping, which flips every bit of a
//! negative value and so reverses the order of negative keys: a range between
//! two negative values was empty (or panicked inside the tail's map), and a
//! range reaching below zero lost the negative rows. Every query here runs on
//! `t`, which carries the index, and on `u`, an unindexed copy holding the same
//! rows.

use super::*;
use tempfile::tempdir;

const LAYOUTS: 
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `42580837` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
