# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: infiniflow-infinity-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow-infinity-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T09:12:18.200Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-infiniflow-infinity-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow-infinity-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T09:12:18.200Z`  
> **Learning ID**: `LEARN-EVO-infiniflow-infinity-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from infiniflow-infinity-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/infiniflow-infinity-learnings.md`  
> **Source**: github ([https://github.com/infiniflow/infinity](https://github.com/infiniflow/infinity))  
> **Source Version**: `e3c907b1`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T09:12:08.618Z  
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
> **Harvest Timestamp**: 2026-12-07T09:09:46.093Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `infiniflow/infinity`
- **Description**: The AI-native database built for LLM applications, providing incredibly fast hybrid search of dense vector, sparse vector, tensor (multi-vector), and full-text.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4787 stars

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

### Incident Patch 1: `e3c907b1` (2026-12-07)
**Commit Message**: fix(rust-engine): keep a table's full-text analyzers as a restart reads them (#3628)

**File**: `rust_engine/crates/executor/src/engine/ddl.rs` (modified, +15/-1)
```diff
@@ -388,7 +388,18 @@ impl Engine {
             // A build that is running right now may target an index being
             // dropped; the bump keeps it from publishing after the fact.
             if !text_ids.is_empty() {
-                entry.text_epoch = entry.text_epoch.wrapping_add(1);
+                let current = entry.text_epoch;
+                let next = current.wrapping_add(1);
+                entry.text_epoch = next;
+                // The caches left index rows a drop does not move, so the ones
+                // current before it stay current, as a compaction re-stamps the
+                // ones it keeps. Left on the old epoch, `DROP INDEX` of one
+                // `FULLTEXT` index made every other one answer "not loaded".
+                for built in entry.text_built.values_mut() {
+                    if built.0 == current {
+                        built.0 = next;
+                    }
+                }
             }
             for id in &text_ids {
                 entry.text_built.remove(id);
@@ -434,6 +445,9 @@ impl Engine {
                 entry.hnsw_topup = true;
             }
         }
+        // The analyzer maps still name the dropped records, so a query could be
+        // analyzed with a dropped index's analyzer until a restart.
+        self.reload_analyzers(table);
         self.recompute_memindex_total();
     }
 
```

**File**: `rust_engine/crates/executor/src/engine/index_build.rs` (modified, +125/-40)
```diff
@@ -150,6 +150,37 @@ impl TailState {
     }
 }
 
+#[cfg(test)]
+type AnalyzerFillHook = Box<dyn FnOnce(&Engine)>;
+
+#[cfg(test)]
+thread_local! {
+    /// Runs inside [`Engine::hydrate_analyzers`] after it read the catalog and
+    /// before it fills the maps. The tests use it to land a DDL in exactly that
+    /// window, which is otherwise a race.
+    static ANALYZER_FILL_HOOK: std::cell::RefCell<Option<AnalyzerFillHook>> =
+        const { std::cell::RefCell::new(None) };
+}
+
+/// Installs [`ANALYZER_FILL_HOOK`] for this thread; it runs once.
+#[cfg(test)]
+pub(crate) fn set_analyzer_fill_hook(hook: AnalyzerFillHook) {
+    ANALYZER_FILL_HOOK.with(|slot| *slot.borrow_mut() = Some(hook));
+}
+
+#[cfg(test)]
+thread_local! {
+    /// How many of the next catalog reads of [`Engine::try_hydrate_analyzers`]
+    /// on this thread fail, as a storage error would.
+    static ANALYZER_READ_FAILS: std::cell::Cell<u32> = const { std::cell::Cell::new(0) };
+}
+
+/// Fails the next `count` analyzer fills' catalog reads on this thread.
+#[cfg(test)]
+pub(crate) fn fail_analyzer_reads(count: u32) {
+    ANALYZER_READ_FAILS.with(|fails| fails.set(count));
+}
+
 impl Engine {
     /// Rebuilds all declared indexes from stored rows (called on open).
     pub(crate) fn rebuild_indexes(&self) -> Result<()> {
@@ -5227,7 +5258,7 @@ impl Engine {
         table: &str,
         columns: &[String],
         predicate: &expression::Expr,
-    ) -> Vec<planner::index_scan::FulltextTerms> {
+    ) -> Result<Vec<planner::index_scan::FulltextTerms>> {
         let mut out = Vec::new();
         let mut pending = vec![predicate];
         while let Some(expr) = pending.pop() {
@@ -5239,16 +5270,21 @@ impl Engine {
                     // A column with no full-text index is rejected by the
                     // executor before the evaluator runs; leaving it out keeps
                     // the words as written rather than inventing an analyzer.
+                    // A failed read is an error: read as no index, an indexed
+                    // column kept the words as written too.
                     let indexed = self
                         .storage
                         .catalog
-                        .indexes_of_table(table)
-                        .unwrap_or_default()
+                        .indexes_of_table(table)?
                         .iter()
                         .any(|im| {
                             im.column == name && im.index_type.eq_ignore_ascii_case("FULLTEXT")
                         });
                     if indexed {
+                        // The analyzer maps, read fallibly: a failed read left
+                        // them unfilled, and the text was analyzed with the
+                        // default analyzer.
+                        self.try_hydrate_analyzers(table)?;
                         let tokenizer = self.index_tokenizer(table, &name);
                         out.push(planner::index_scan::FulltextTerms {
                             column: name,
@@ -5265,7 +5301,7 @@ impl Engine {
                 _ => {}
             }
         }
-        out
+        Ok(out)
     }
 
     pub(crate) fn index_name_pairs(&self, table: &str) -> Result<Vec<(String, String)>> {
@@ -5695,36 +5731,71 @@ impl Engine {
 
     /// Fills a table's analyzer maps from the catalog's index records.
     ///
-    /// `CREATE INDEX … WITH (analyzer=…)` is the only writer of `analyzers`,
-    /// `analyzers_by_index` and `column_index_analyzers`, so a reopened process
-    /// starts with all three empty: `index_tokenizer` then fell back to the
+    /// A reopened process starts with `analyzers`, `analyzers_by_index` and
+    /// `column_index_analyzers` empty: `index_tokenizer` then fell back to the
     /// default analyzer, and an index rebuilt from the persisted rows
     /// re-tokenised every row with it. That silently changed the answer of a
     /// `ngram`/`ik`/`rag-chinese` column and dropped the doc payload of a
     /// `rankfeatures` one. Each `FULLTEXT` record keeps its analyzer in its
-    /// catalog `options`, so the maps are rebuilt from there once per table.
+    /// catalog `options`, so the maps are rebuilt from there.
+    ///
+    /// This is also how a running process sees its own `CREATE INDEX` and
+    /// `DROP INDEX` ([`Self::reload_analyzers`]), so it holds what a restart
+    /// would. Those statements used to patch the maps themselves, each with
+    /// its own rule: an index declared without an analyzer was recorded
+    /// nowhere, so it was built and queried with the column's other index's
+    /// analyzer instead of the `standard` its record names, and a dropped
+    /// index's analyzer stayed the column's, so `regex()` was rewritten
+    /// against a sparse-gram index that was gone.
+    ///
+    /// A catalog read that fails leaves the maps as they were and not marked
+    /// filled, so the next reader tries again; [`Self::try_hydrate_analyzers`]
+    /
```

**File**: `rust_engine/crates/executor/src/engine/query.rs` (modified, +25/-26)
```diff
@@ -2280,29 +2280,10 @@ impl Engine {
                 // in-memory registry (the reference keys `MemIndex` by
                 // `(index_id, segment)`); a column may carry several indexes.
                 let created_index_id = Some(created_meta.id);
-                // remember the analyzer so fulltext matching can tokenise compatibly
-                // The option name is `ANALYZER` in SQL but `analyzer` over the
-                // API (the reference lower-cases every `InitParameter` there),
-                // so match it case-insensitively.
-                if let Some((_, a)) = opts
-                    .iter()
-                    .find(|(k, _)| k.eq_ignore_ascii_case("ANALYZER"))
-                {
-                    // C++ keeps `InitParameter::param_value_` verbatim: the
-                    // name is case sensitive and its suffix carries parameters
-                    // (`whitespace-<delims>`, `ngram-<n>`, `rag-fine-<lang>`).
-                    let a = a.trim().trim_matches(|c| c == '\'' || c == '"').to_string();
-                    let key = self.table_key(table);
-                    let mut tables = self.tables.lock().unwrap();
-                    let entry = tables.entry(key).or_default();
-                    entry.analyzers.insert(column.clone(), a.clone());
-                    entry
-                        .column_index_analyzers
-                        .entry(column.clone())
-                        .or_default()
-                        .insert(name.clone(), a.clone());
-                    entry.analyzers_by_index.insert(name.clone(), a);
-                }
+                // The next query reads the new record's analyzer back from the
+                // catalog, as a restart reads it: a record declared without one
+                // names `standard` there.
+                self.reload_analyzers(table);
                 // A functional index is materialised from its base column; the
                 // expression itself is not a column of the table.
                 let has_rows = self
@@ -2352,10 +2333,28 @@ impl Engine {
                 // moved the cost into the first query and produced an index that
                 // did not exist on disk until somebody searched.
                 if has_rows && index_type.eq_ignore_ascii_case("FULLTEXT") {
-                    let tokenizer = self.index_tokenizer(table, column);
+                    // Built with the analyzer of the record just created, taken
+                    // from the record rather than from the table's analyzer
+                    // maps: a fill of those can fail or overlap another DDL,
+                    // and the index would then hold another analyzer's
+                    // postings. The name as the catalog stores it, so a
+                    // restart builds the index the same way: trimmed of spaces
+                    // and quotes, and `standard` for a record declared without.
+                    let analyzer = created_meta
+                        .options
+                        .iter()
+                        .find(|(key, _)| key.eq_ignore_ascii_case("ANALYZER"))
+                        .map_or("standard", |(_, value)| {
+                            value.trim().trim_matches(|c| c == '\'' || c == '"')
+                        });
                     if let Some(index_id) = created_index_id {
-                        self.text_index_with_tokenizer_of_id(table, index_id, column, tokenizer)
-                            .await?;
+                        self.text_index_for_id(
+                            table,
+                            index_id,
+                            column,
+                            TextTokenizer::from_analyzer_name(analyzer),
+                        )
+                        .await?;
                     }
                 }
                 if index_type.eq_ignore_ascii_case("HNSW") {
```

**File**: `rust_engine/crates/executor/src/engine/state.rs` (modified, +11/-4)
```diff
@@ -5619,6 +5619,7 @@ impl Default for TableEntry {
             imports: None,
             analyzers_by_index: Default::default(),
             analyzers_loaded: false,
+            analyzers_epoch: 0,
             column_index_analyzers: Default::default(),
             comments: Default::default(),
             hnsw_mem: Default::default(),
@@ -6064,7 +6065,8 @@ pub(crate) struct TableEntry {
     pub(crate) delete_ts: Option<Vec<u64>>,
     /// Segments allocated by the row-id allocator, by id.
     pub(crate) segments: std::collections::BTreeMap<u32, SegmentEntry>,
-    /// Full-text analyzer per column (`CREATE INDEX … WITH (analyzer=…)`).
+    /// Full-text analyzer per column: that of its first `FULLTEXT` record by
+    /// name (`CREATE INDEX … WITH (analyzer=…)`).
     pub(crate) analyzers: HashMap<String, String>,
     /// Import extent per sealed segment `(segment, rows, first create ts)`,
     /// rebuilt from the block `version` records and the segment's prefilter.
@@ -6073,10 +6075,15 @@ pub(crate) struct TableEntry {
     pub(crate) analyzers_by_index: HashMap<String, String>,
     /// Whether the three analyzer maps above were reconciled with the catalog.
     ///
-    /// `CREATE INDEX` is their only writer, so a reopened process has them empty
-    /// until the first `CREATE INDEX`; [`Self::hydrate_analyzers`] fills them once
-    /// per table from the index records' `options`.
+    /// [`Self::hydrate_analyzers`] is their only writer: it fills them from the
+    /// index records' `options`, and a DDL that creates or drops an index
+    /// clears this flag so the next reader fills them again, as a restart does.
     pub(crate) analyzers_loaded: bool,
+    /// Bumped by every DDL that clears [`Self::analyzers_loaded`].
+    ///
+    /// A reader that read the catalog before such a DDL committed must not
+    /// mark its maps loaded, or they would miss that DDL until the next one.
+    pub(crate) analyzers_epoch: u64,
     /// Every full-text index of a column, index name → analyzer, sorted by
     /// index name (`SearchDriver::GetAnalyzerName` walks exactly this shape).
     pub(crate) column_index_analyzers: HashMap<String, std::collections::BTreeMap<String, String>>,
```

**File**: `rust_engine/crates/executor/src/engine/statements.rs` (modified, +48/-67)
```diff
@@ -1891,6 +1891,13 @@ impl Engine {
         columns: &[String],
     ) -> planner::regex_rewrite::RegexIndexCatalog {
         use planner::regex_rewrite::RegexIndexCatalog;
+        // The maps as the catalog has them now: left as they were before a
+        // `DROP INDEX`, they still named a dropped sparse-gram index, and the
+        // rewrite then read an index that is gone and admitted no row. When
+        // they cannot be read, no rewrite: `regex()` stays an exact filter.
+        if self.try_hydrate_analyzers(table).is_err() {
+            return RegexIndexCatalog::new();
+        }
         let key = self.table_key(table);
         let mut catalog = RegexIndexCatalog::new();
         let tables = self.tables.lock().unwrap();
@@ -2710,27 +2717,6 @@ impl Engine {
             .and_then(|e| e.analyzers.get(&column).cloned())
     }
 
-    /// The analyzer **recorded for the index itself**, never the column's.
-    ///
-    /// [`Self::analyzer_of_index`] falls back to the column's analyzer when the
-    /// record names none, which is right for a query written without `@index`
-    /// but wrong for a cold handle being built *for* a record: a record with
-    /// no analyzer means the default tokeniser, not a loan of the other
-    /// index's delimiters.
-    pub(crate) fn analyzer_recorded_for_index(
-        &self,
-        table: &str,
-        index_name: &str,
-    ) -> Option<String> {
-        self.hydrate_analyzers(table);
-        let key = self.table_key(table);
-        self.tables
-            .lock()
-            .unwrap()
-            .get(&key)
-            .and_then(|e| e.analyzers_by_index.get(index_name).cloned())
-    }
-
     /// `(column, min_n, max_n, fold)` for every full-text index whose analyzer
     /// is a sparse gram analyzer. Only these indexes can consume the literal
     /// runs of a `regex()` predicate (C++ `SparseGramParams`).
@@ -4040,7 +4026,8 @@ impl Engine {
                     // (C++ builds a `SearchDriver` from the column's analyzer).
                     if let Some(pred) = where_pred.as_ref() {
                         let bound = planner::predicate_expr(pred, scan_columns)?;
-                        catalog.fulltext_terms = self.fulltext_query_terms(t, scan_columns, &bound);
+                        catalog.fulltext_terms =
+                            self.fulltext_query_terms(t, scan_columns, &bound)?;
                     }
                     scan_catalog = Some(catalog.clone());
                     unmatchable = planner::index_scan::ApplyFastRoughFilter::build(&plan, &catalog)
@@ -5400,17 +5387,16 @@ impl Engine {
         column: &str,
         tokenizer: TextTokenizer,
     ) -> Result<(SharedTextIndex, TextTokenizer)> {
-        let index_name = self
+        let record = self
             .storage
             .catalog
             .indexes_of_table(&self.qualified_table(table))
             .ok()
-            .and_then(|list| list.into_iter().find(|im| im.id == index_id))
-            .map(|im| im.name);
-        let tokenizer = index_name
-            .as_deref()
-            .and_then(|name| self.index_tokenizer_of(table, name))
-            .unwrap_or(tokenizer);
+            .and_then(|list| list.into_iter().find(|im| im.id == index_id));
+        let tokenizer = match &record {
+            Some(record) => TextTokenizer::of_record(record, tokenizer),
+            None => tokenizer,
+        };
         let index = self
             .text_index_for_id(table, index_id, column, tokenizer.clone())
             .await?;
@@ -5449,30 +5435,6 @@ impl Engine {
             .cloned()
     }
 
-    /// The tokeniser one full-text record was created with.
-    ///
-    /// All three settings come from the **record**, not from the column: a
-    /// column may carry two `FULLTEXT` indexes with different analyzers, and
-    /// taking the delimiters or the stemmer from the column gave the second
-    /// record the first one's tokenisation.
-    fn index_tokenizer_of(&self, table: &str, index_name: &str) -> Option<TextTokenizer> {
-        // A record with no analyzer entry at all keeps the column's tokeniser,
-        // which is what the write path has always used.
-        let fallback = self.index_tokenizer(table, &self.index_column_named(table, index_name)?);
-        Some(self.index_tokenizer_of_name(table, index_name, fallback))
-    }
-
-    /// The column a full-text record named `index_name` covers.
-    fn index_column_named(&self, table: &str, index_name: &str) -> Option<String> {
-        self.storage
-            .catalog
-            .indexes_of_table(&self.qualified_table(table))
-            .ok()?
-            .into_iter()
-            .find(|im| im.name == index_name)
-            .map(|im| im.column)
-    }
-
     /// The catalog id of the full-text index on `column` - the first one when
     /// the column has several, which is what the reference's
     /// `TableIndexMeta::GetIndexBase` resolves for a plain `MATCH TEXT`.
@@ -
```

**File**: `rust_engine/crates/executor/src/engine/tests_ut.rs` (modified, +343/-2)
```diff
@@ -12139,6 +12139,340 @@ mod tests {
         assert!((pick(&sealed, "2") - pick(&ranked, "2")).abs() < 1e-4);
     }
 
+    /// An index created while a reader fills the analyzer maps from the
+    /// catalog is in the maps the next reader sees.
+    ///
+    /// The fill read the catalog before the record existed and filled the maps
+    /// after the `CREATE INDEX` had asked for a refill. Marking them filled
+    /// anyway left the index without its analyzer until the next DDL or a
+    /// restart, so it was built and queried with another one.
+    #[tokio::test]
+    async fn an_index_created_during_an_analyzer_fill_is_seen_by_the_next_reader() {
+        let dir = tempdir().unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        e.execute("CREATE TABLE af (id INT, doc VARCHAR);")
+            .await
+            .unwrap();
+        crate::engine::index_build::set_analyzer_fill_hook(Box::new(|engine: &Engine| {
+            // A concurrent `CREATE INDEX`: its record commits, then it asks
+            // for a refill.
+            engine
+                .storage
+                .catalog
+                .create_index_typed(
+                    "af_kw",
+                    "af",
+                    "doc",
+                    "FULLTEXT",
+                    &[("ANALYZER".to_string(), "keyword".to_string())],
+                )
+                .unwrap();
+            engine.reload_analyzers("af");
+        }));
+        // The fill the hook ran in, then the next reader.
+        e.hydrate_analyzers("af");
+        e.hydrate_analyzers("af");
+        let by_index = e.tables.lock().unwrap()[&e.table_key("af")]
+            .analyzers_by_index
+            .get("af_kw")
+            .cloned();
+        assert_eq!(by_index.as_deref(), Some("keyword"));
+    }
+
+    /// A catalog read that fails while the analyzer maps are filled leaves
+    /// them as they were and not marked filled, and the next reader fills them.
+    ///
+    /// Read as no records, it cleared maps that were right and marked them
+    /// filled, so the table's queries went on without their analyzers until
+    /// the next DDL.
+    #[tokio::test]
+    async fn a_failed_analyzer_read_keeps_the_maps_and_is_tried_again() {
+        let dir = tempdir().unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        for sql in [
+            "CREATE TABLE ar (id INT, doc VARCHAR);",
+            "CREATE INDEX ar_kw ON ar (doc) USING FULLTEXT WITH (analyzer='keyword');",
+        ] {
+            e.execute(sql).await.unwrap();
+        }
+        e.hydrate_analyzers("ar");
+        let maps = |e: &Engine| {
+            let tables = e.tables.lock().unwrap();
+            let entry = tables.get(&e.table_key("ar")).unwrap();
+            (
+                entry.analyzers_by_index.get("ar_kw").cloned(),
+                entry.analyzers_loaded,
+            )
+        };
+        assert_eq!(maps(&e), (Some("keyword".to_string()), true));
+        e.reload_analyzers("ar");
+        crate::engine::index_build::fail_analyzer_reads(1);
+        assert!(e.try_hydrate_analyzers("ar").is_err());
+        assert_eq!(maps(&e), (Some("keyword".to_string()), false));
+        e.hydrate_analyzers("ar");
+        assert_eq!(maps(&e), (Some("keyword".to_string()), true));
+    }
+
+    /// `CREATE INDEX` builds a `FULLTEXT` index with the analyzer its own
+    /// record names, without reading the table's analyzer maps.
+    ///
+    /// The build took its analyzer from the maps, so a failed fill left the
+    /// new index out of them and it was built with the column's other one.
+    /// The next fill is set to fail before the statement: a build that read
+    /// the maps would spend that failure and hold `standard` terms.
+    #[tokio::test]
+    async fn create_index_builds_with_its_own_analyzer_not_the_analyzer_maps() {
+        let dir = tempdir().unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        for sql in [
+            "CREATE TABLE ac (id INT, doc VARCHAR);",
+            "INSERT INTO ac VALUES (1, 'Running Families');",
+            "CREATE INDEX ac_std ON ac (doc) USING FULLTEXT WITH (analyzer='standard');",
+        ] {
+            e.execute(sql).await.unwrap();
+        }
+        e.hydrate_analyzers("ac");
+        crate::engine::index_build::fail_analyzer_reads(1);
+        e.execute("CREATE INDEX ac_kw ON ac (doc) USING FULLTEXT WITH (analyzer='keyword');")
+            .await
+            .unwrap();
+        assert!(
+            e.try_hydrate_analyzers("ac").is_err(),
+            "CREATE INDEX read the analyzer maps"
+        );
+        e.hydrate_analyzers("ac");
+        // `keyword` keeps `Running` as written; `standard` would hold `run`.
+        for (word, want) in [("Running", vec!["1"]), ("run", vec![
```

**File**: `rust_engine/crates/executor/tests/field_query_column_analyzer.rs` (added, +298/-0)
```diff
@@ -0,0 +1,298 @@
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
+//! A column-less field query, `MATCH TEXT ('', 'doc:<word>', …)`, answers as
+//! `MATCH TEXT ('doc', '<word>', …)` on a column with two `FULLTEXT` indexes,
+//! before and after a restart.
+//!
+//! Both score against the index a plain `MATCH` resolves to. The field query
+//! analyzed the word with the column's entry in the analyzer map instead: the
+//! index created last, or after a restart the first by name.
+
+use executor::{Engine, QueryResult};
+
+const ROWS: &str = "INSERT INTO t VALUES (1, 'running families run family'), \
+                    (2, 'la maison bleue'), (3, 'les maisons bleues'), \
+                    (4, 'harmful chemical reaction');";
+
+fn fulltext(name: &str, analyzer: &str) -> String {
+    format!("CREATE INDEX {name} ON t (doc) USING FULLTEXT WITH (analyzer='{analyzer}');")
+}
+
+async fn scratch_dir() -> tempfile::TempDir {
+    let scratch = std::path::Path::new(env!("CARGO_MANIFEST_DIR")).join("../../../.scratch");
+    tokio::fs::create_dir_all(&scratch).await.unwrap();
+    tempfile::tempdir_in(scratch).unwrap()
+}
+
+async fn open(dir: &tempfile::TempDir) -> Engine {
+    Engine::open_async(dir.path(), Default::default())
+        .await
+        .unwrap()
+}
+
+/// Each `(id, score)` row `sql` returns, sorted by id.
+async fn hits(engine: &Engine, sql: &str) -> Vec<(i64, f64)> {
+    match &engine.execute(sql).await.unwrap()[0] {
+        QueryResult::Rows { rows, .. } => {
+            let mut hits: Vec<(i64, f64)> = rows
+                .iter()
+                .map(|row| {
+                    (
+                        row[0].to_slt_string().parse().unwrap(),
+                        row[1].to_slt_string().parse().unwrap(),
+                    )
+                })
+                .collect();
+            hits.sort_by_key(|(id, _)| *id);
+            hits
+        }
+        other => panic!("{sql}: expected rows, got {other:?}"),
+    }
+}
+
+/// The ids of the rows `sql` returns, sorted.
+async fn ids(engine: &Engine, sql: &str) -> Vec<i64> {
+    match &engine.execute(sql).await.unwrap()[0] {
+        QueryResult::Rows { rows, .. } => {
+            let mut ids: Vec<i64> = rows
+                .iter()
+                .map(|row| row[0].to_slt_string().parse().unwrap())
+                .collect();
+            ids.sort_unstable();
+            ids
+        }
+        other => panic!("{sql}: expected rows, got {other:?}"),
+    }
+}
+
+/// `(word, rows)` for [`ROWS`] alone.
+const ROWS_ANSWERS: [(&str, &[i64]); 3] =
+    [("famili", &[1]), ("families", &[1]), ("maison", &[2, 3])];
+
+/// For each `(word, want)`, the field query and the plain one return the same
+/// rows with the same scores, and the plain one returns `want`.
+async fn assert_field_query_answers(engine: &Engine, what: &str, cases: &[(&str, &[i64])]) {
+    for &(word, want) in cases {
+        let plain = hits(
+            engine,
+            &format!("SELECT id, SCORE() FROM t SEARCH MATCH TEXT ('doc', '{word}', 'topn=10');"),
+        )
+        .await;
+        let field = hits(
+            engine,
+            &format!("SELECT id, SCORE() FROM t SEARCH MATCH TEXT ('', 'doc:{word}', 'topn=10');"),
+        )
+        .await;
+        let ids: Vec<i64> = plain.iter().map(|(id, _)| *id).collect();
+        assert_eq!(ids, want, "{what}: MATCH TEXT ('doc', '{word}')");
+        let same = plain.len() == field.len()
+            && plain
+                .iter()
+                .zip(&field)
+                .all(|(a, b)| a.0 == b.0 && (a.1 - b.1).abs() < 1e-4);
+        assert!(
+            same,
+            "{what}: 'doc:{word}' gave {field:?}, 'doc' gave {plain:?}"
+        );
+    }
+}
+
+#[tokio::test]
+async fn a_field_query_answers_as_a_plain_match_on_its_column() {
+    // The column's entry in the analyzer map is not the one a plain `MATCH`
+    // resolves to (the first index by name that is not sparse-gram): before
+    // a restart, when another index was created last; after it, when another
+    // index's name sorts first.
+    for indexes in [
+        [
+            fulltext("ft_b", "standard"),
+            fulltext("ft_0", "sparsegram-3-12"),
+        ],
+        [
+            fulltext("ft_0", "sparsegram-3-12"),
+            fulltext("ft_b", "standard"),
+        ],
+        [fulltext("ft_a", "standard"), fulltext("ft_z", "ngram-
```

---

### Incident Patch 2: `2dd0a490` (2026-12-06)
**Commit Message**: fix(rust-engine): read the sparse-gram index the regex() rewrite names (#3626)

Fixes #3625

## Summary

**Problem.** In `rust_engine`, on a column with a sparse-gram `FULLTEXT`
index and a regular one, `regex()` returns no row for a pattern inside a
word whenever the rewrite narrows it through the sparse-gram index. That
happens in-process when that index was created last, and after a restart
when its name sorts first. Rows for `regex(doc, 'hemic')` over 1
`harmful chemical reaction`, 2 `chemical processes are harmful`, 3
`nothing here`, 4 `abcdefgh famil xyz`:

| Indexes on `doc` | `main`, in-process | `main`, after a restart | This
branch, both |
|---|---|---|---|
| `ft_b` (standard), then `ft_s` (sparse-gram) | none | 1, 2 | 1, 2 |
| `a_sg` (sparse-gram), then `b_std` (standard) | 1, 2 | none | 1, 2 |
| `ft_s` (sparse-gram), then `ft_b` (standard) | 1, 2 | 1, 2 | 1, 2 |

**File**: `rust_engine/crates/executor/src/engine/index_build.rs` (modified, +37/-0)
```diff
@@ -5822,6 +5822,43 @@ impl Engine {
         analyzer_family(&name)
     }
 
+    /// The `FULLTEXT` record of `column` that a `filter_fulltext` names with
+    /// `index=<name>` in `options`: its catalog id and the tokenizer it was
+    /// created with. `None` when the options name no index, or one that is
+    /// not a `FULLTEXT` index of `column`.
+    ///
+    /// The `regex()` rewrite names the sparse-gram index this way
+    /// (`RegexIndexRewrite`). Resolving the column instead gave the record a
+    /// plain `MATCH` reads, the regular one when the column has both, which
+    /// holds no n-grams, so the filter admitted no row.
+    pub(crate) fn fulltext_filter_record(
+        &self,
+        table: &str,
+        column: &str,
+        options: &str,
+    ) -> Option<(u64, TextTokenizer)> {
+        let name = options.split(';').find_map(|part| {
+            let (key, value) = part.split_once('=')?;
+            key.trim()
+                .eq_ignore_ascii_case("index")
+                .then(|| value.trim())
+        })?;
+        let record = self
+            .storage
+            .catalog
+            .indexes_of_table(&self.qualified_table(table))
+            .ok()?
+            .into_iter()
+            .find(|im| {
+                im.name == name
+                    && im.column == column
+                    && im.index_type.eq_ignore_ascii_case("FULLTEXT")
+            })?;
+        let tokenizer =
+            self.index_tokenizer_of_name(table, name, self.index_tokenizer(table, column));
+        Some((record.id, tokenizer))
+    }
+
     /// The tokeniser **one catalog record** was created with.
     ///
     /// All three settings - analyzer family, delimiters, stemmer - come from
```

**File**: `rust_engine/crates/executor/src/engine/statements.rs` (modified, +49/-7)
```diff
@@ -1908,10 +1908,20 @@ impl Engine {
             else {
                 continue;
             };
+            // This column's index with that analyzer: `analyzers_by_index`
+            // spans every column, and another column's sparse-gram index of
+            // the same analyzer is not one `fulltext_filter_record` reads for
+            // this one.
             let index_name = entry
-                .analyzers_by_index
-                .iter()
-                .find(|(_, a)| *a == analyzer)
+                .column_index_analyzers
+                .get(column)
+                .and_then(|by_index| by_index.iter().find(|(_, a)| *a == analyzer))
+                .or_else(|| {
+                    entry
+                        .analyzers_by_index
+                        .iter()
+                        .find(|(_, a)| *a == analyzer)
+                })
                 .map(|(name, _)| name.clone())
                 .unwrap_or_else(|| format!("{column}_ft_index"));
             catalog = catalog.with_column(i, index_name, min_n, max_n, fold);
@@ -7368,8 +7378,30 @@ impl Engine {
         // The analyzed form of the query, as the indexed scan builds it: the
         // evaluator's query tree must hold the terms the index itself stores,
         // not the words as written.
+        //
+        // An `index=<name>` option names the record to read, and its terms are
+        // that record's: `fulltext_query_terms` analyzes with the column's
+        // tokenizer, which the scan pairs with the column's index.
+        // A text the named record makes no term of, such as one shorter than
+        // a sparse-gram index's grams, is answered from the column's index, as
+        // before; the `regex()` rewrite never sends one.
+        let named = crate::engine::state::fulltext_options(filter)
+            .and_then(|options| self.fulltext_filter_record(table, &column, options))
+            .filter(|(_, tokenizer)| match filter {
+                Expr::FullText(_, text, _) => {
+                    !crate::engine::state::tokenize_text(text, tokenizer).is_empty()
+                }
+                _ => false,
+            });
         let mut catalog = self.index_catalog(table, &columns);
         catalog.fulltext_terms = self.fulltext_query_terms(table, &columns, filter);
+        if let (Some((_, tokenizer)), Expr::FullText(_, text, _)) = (&named, filter) {
+            for terms in &mut catalog.fulltext_terms {
+                if terms.column == column && &terms.text == text {
+                    terms.terms = crate::engine::state::tokenize_text(text, tokenizer);
+                }
+            }
+        }
         let pushed = planner::index_scan::FilterExpressionPushDown::push_down_to_index_scan(
             filter, &catalog,
         )?;
@@ -7408,10 +7440,20 @@ impl Engine {
         // statement when the column has none (`IndexSource`); it never falls back
         // to reading the text column row by row. Doing that here made a missing
         // index look like a slow query instead of the schema mistake it is.
-        let tokenizer = self.index_tokenizer(table, &column);
-        let (index, tokenizer) = self
-            .text_index_with_tokenizer(table, &column, tokenizer)
-            .await?;
+        //
+        // The record an `index=<name>` option names (above); the column alone
+        // resolves to the one a plain `MATCH` reads.
+        let (index, tokenizer) = match named {
+            Some((id, tokenizer)) => {
+                self.text_index_with_tokenizer_of_id(table, id, &column, tokenizer)
+                    .await?
+            }
+            None => {
+                let tokenizer = self.index_tokenizer(table, &column);
+                self.text_index_with_tokenizer(table, &column, tokenizer)
+                    .await?
+            }
+        };
         // A writer holding the column invalidates this whole answer, and the
         // `FulltextIndex` trait cannot report it: `postings` returns positions
         // only. `RowFulltextProvider` falls back to `local_hit` on a busy index,
```

**File**: `rust_engine/crates/executor/tests/regex_sparsegram_next_to_regular.rs` (added, +174/-0)
```diff
@@ -0,0 +1,174 @@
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
+//! `regex()` on a column with a sparse-gram `FULLTEXT` index and a regular one
+//! returns the rows the pattern matches, before and after a restart.
+//!
+//! The rewrite narrows `regex()` through the sparse-gram index when the column
+//! resolves to it: in-process, when it was created last; after a restart, when
+//! its name sorts first.
+
+use executor::{Engine, QueryResult};
+
+const ROWS: &str = "INSERT INTO t VALUES (1, 'harmful chemical reaction'), \
+                    (2, 'chemical processes are harmful'), (3, 'nothing here'), \
+                    (4, 'abcdefgh famil xyz'), (5, 'medical chemicals'), \
+                    (6, 'the chemist'), (7, 'typical local'), (8, 'go to it');";
+
+fn sparsegram(name: &str) -> String {
+    format!("CREATE INDEX {name} ON t (doc) USING FULLTEXT WITH (analyzer='sparsegram-3-12');")
+}
+
+fn regular(name: &str) -> String {
+    format!("CREATE INDEX {name} ON t (doc) USING FULLTEXT WITH (analyzer='standard');")
+}
+
+async fn scratch_dir() -> tempfile::TempDir {
+    let scratch = std::path::Path::new(env!("CARGO_MANIFEST_DIR")).join("../../../.scratch");
+    tokio::fs::create_dir_all(&scratch).await.unwrap();
+    tempfile::tempdir_in(scratch).unwrap()
+}
+
+async fn open(dir: &tempfile::TempDir) -> Engine {
+    Engine::open_async(dir.path(), Default::default())
+        .await
+        .unwrap()
+}
+
+/// The `id` of each row `sql` returns, sorted.
+async fn ids(engine: &Engine, sql: &str) -> Vec<i64> {
+    match &engine.execute(sql).await.unwrap()[0] {
+        QueryResult::Rows { rows, .. } => {
+            let mut ids: Vec<i64> = rows
+                .iter()
+                .map(|row| row[0].to_slt_string().parse().unwrap())
+                .collect();
+            ids.sort_unstable();
+            ids
+        }
+        other => panic!("{sql}: expected rows, got {other:?}"),
+    }
+}
+
+/// Each statement with the rows it must return.
+fn statements(sparsegram: &str) -> Vec<(String, Vec<i64>)> {
+    // Substrings inside a word (`hemic`, `armful`, `cdefg`, `ical`), which
+    // only the sparse-gram index holds; and whole words, which the regular
+    // index holds too.
+    let mut statements: Vec<(String, Vec<i64>)> = [
+        ("hemic", vec![1, 2, 5]),
+        ("armful", vec![1, 2]),
+        ("cdefg", vec![4]),
+        ("ical", vec![1, 2, 5, 7]),
+        ("chemical (reaction|processes)", vec![1, 2]),
+        ("abcdefgh", vec![4]),
+    ]
+    .into_iter()
+    .map(|(pattern, want)| {
+        (
+            format!("SELECT id FROM t WHERE regex(doc, '{pattern}');"),
+            want,
+        )
+    })
+    .collect();
+    // A hand-written filter that names the sparse-gram index: `chemical` is
+    // in rows 1, 2 and 5, and `to`, shorter than the index's grams, in row 8.
+    for (text, want) in [("chemical", vec![1, 2, 5]), ("to", vec![8])] {
+        statements.push((
+            format!(
+                "SELECT id FROM t WHERE \
+                 filter_fulltext('doc', '{text}', 'index={sparsegram};operator=and');"
+            ),
+            want,
+        ));
+    }
+    statements
+}
+
+#[tokio::test]
+async fn regex_answers_next_to_a_regular_fulltext_index() {
+    // The sparse-gram index created last, or first; its name sorting first,
+    // or last; and the rows written before the indexes, or after. The last
+    // setup never narrows through the sparse-gram index: a control.
+    for (setup, sparse) in [
+        (
+            vec![ROWS.to_owned(), regular("ft_b"), sparsegram("ft_s")],
+            "ft_s",
+        ),
+        (
+            vec![regular("ft_b"), sparsegram("ft_s"), ROWS.to_owned()],
+            "ft_s",
+        ),
+        (
+            vec![ROWS.to_owned(), sparsegram("a_sg"), regular("b_std")],
+            "a_sg",
+        ),
+        (
+            vec![ROWS.to_owned(), sparsegram("ft_s"), regular("ft_b")],
+            "ft_s",
+        ),
+    ] {
+        let dir = scratch_dir().await;
+        {
+            let engine = open(&dir).await;
+            engine
+                .execute("CREATE TABLE t (id INTEGER, doc VARCHAR);")
+                .await
+                .unwrap();
+            for sql in &setup {
+                engine.execute(sql).await.unwrap();
+            }
+            for (sql, want) in statements(sparse) {
+               
```

#### Recent Merged Pull Requests:
- **PR #3629** (2026-12-07): perf(rust-engine): extend simple literal LIKE fast paths (@zzy1017-crypto)
- **PR #3628** (2026-12-07): fix(rust-engine): keep a table's full-text analyzers as a restart reads them (@nthuat)
- **PR #3626** (2026-12-06): fix(rust-engine): read the sparse-gram index the regex() rewrite names (@nthuat)
- **PR #3624** (2026-12-05): perf: improve plaid performance (@yingfeng)
- **PR #3622** (2026-12-04): analyzer: port the RAGFlow tokenizer fixes to both engines; sdk: fix the pool lock and add a socket timeout (#3614) (@yuzhichang)
- **PR #3621** (2026-12-05): fix(rust-engine): load every FULLTEXT index of a column at open (@nthuat)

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

## X. rust-engine): keep a table's full-text analyzers as a restart reads them

**RULE**:
When implementing operations in `rust_engine/crates/executor/src/engine/ddl.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e3c907b1`: rust-engine): keep a table's full-text analyzers as a restart reads them. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust_engine/crates/executor/src/engine/ddl.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
                let current = entry.text_epoch;
                let next = current.wrapping_add(1);
                entry.text_epoch = next;
                // The caches left index rows a drop does not move, so the ones
                // current before it stay current, as a compaction re-stamps the
                // ones it keeps. Left on the old epoch, `DROP INDEX` of one
                // `FULLTEXT` index made every other one answer "not loaded".
                for built in entry.text_built.values_mut() {
                    if built.0 == current {
                        built.0 = next;
                    }
                }
        // The analyzer maps still name the dropped records, so a query could be
        // analyzed with a dropped index's analyzer until a restart.
        self.reload_analyzers(table);
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
                entry.text_epoch = entry.text_epoch.wrapping_add(1);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e3c907b1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
