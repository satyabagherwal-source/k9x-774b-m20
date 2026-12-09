# Domain G — Architecture Intelligence: Architecture Intelligence: infiniflow-infinity-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow-infinity-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T16:14:46.868Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-infiniflow-infinity-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow-infinity-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T16:14:46.868Z`  
> **Learning ID**: `LEARN-EVO-infiniflow-infinity-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from infiniflow-infinity-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/infiniflow-infinity-learnings.md`  
> **Source**: github ([https://github.com/infiniflow/infinity](https://github.com/infiniflow/infinity))  
> **Source Version**: `84a783a8`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T16:14:39.292Z  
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
> **Harvest Timestamp**: 2026-12-09T16:14:39.285Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `infiniflow/infinity`
- **Description**: The AI-native database built for LLM applications, providing incredibly fast hybrid search of dense vector, sparse vector, tensor (multi-vector), and full-text.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4791 stars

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

### Incident Patch 1: `84a783a8` (2026-12-09)
**Commit Message**: fix(storage): recover unsealed vector rows after restart (#3649)

**File**: `rust_engine/crates/catalog/src/layout.rs` (modified, +49/-27)
```diff
@@ -2708,7 +2708,7 @@ pub fn append_index_chunk(
     chunk: &IndexChunk,
 ) -> Result<usize> {
     let idx_str = index.index_id.to_string();
-    let mut written = 0usize;
+    let mut batch = Vec::with_capacity(5);
     // `AddSegmentIndexID1`: the pair exists from the moment a chunk does.
     let seg_key =
         key::catalog_index_segment_key(&set.db_id, &set.table_id, &idx_str, index.segment_id);
@@ -2720,8 +2720,10 @@ pub fn append_index_chunk(
             (Some(a), None) | (None, Some(a)) => a,
             (None, None) => CPP_MIRROR_TS,
         };
-        store.put(seg_key.as_bytes(), paired_ts.to_string().as_bytes())?;
-        written += 1;
+        batch.push((
+            seg_key.into_bytes(),
+            Some(paired_ts.to_string().into_bytes()),
+        ));
     }
     // `AddChunkIndexID1`: the id key is what `LoadChunkIDs1` enumerates. A ts
     // is required - a "0" would make the reference's replay skip the dump that
@@ -2739,10 +2741,12 @@ pub fn append_index_chunk(
     let value = existing
         .or_else(|| (chunk.commit_ts != 0).then(|| chunk.commit_ts.to_string().into_bytes()));
     let Some(value) = value else {
-        return Ok(written);
+        if !batch.is_empty() {
+            store.atomic_batch(&batch)?;
+        }
+        return Ok(batch.len());
     };
-    store.put(id_key.as_bytes(), &value)?;
-    written += 1;
+    batch.push((id_key.into_bytes(), Some(value)));
     // `SetChunkInfo`. `nlohmann::json::dump()` orders an object's keys, so the
     // byte order of the record is fixed: base_name, base_row_id, index_size,
     // row_count, term_count.
@@ -2762,8 +2766,7 @@ pub fn append_index_chunk(
         chunk.row_count,
         chunk.term_count
     );
-    store.put(key.as_bytes(), value.as_bytes())?;
-    written += 1;
+    batch.push((key.into_bytes(), Some(value.into_bytes())));
     // `GetAndSetNextChunkID`: only ever moves forward.
     let next_key = key::catalog_index_segment_tag_key(
         &set.db_id,
@@ -2777,19 +2780,13 @@ pub fn append_index_chunk(
         .and_then(|v| String::from_utf8_lossy(&v).parse::<u32>().ok())
         .unwrap_or(0);
     if chunk.chunk_id >= current {
-        store.put(
-            next_key.as_bytes(),
-            (chunk.chunk_id + 1).to_string().as_bytes(),
-        )?;
-        written += 1;
+        batch.push((
+            next_key.into_bytes(),
+            Some((chunk.chunk_id + 1).to_string().into_bytes()),
+        ));
     }
-    // [`index_coverage_key`] follows the append: the digest names the chunks and
-    // their offsets, so a seal that did not extend it would leave a restart
-    // believing the segment covers less than it does - a gap it would then fill
-    // with rows that are already indexed. Read-modify-write under the same
-    // transaction that writes the record, so the two cannot disagree for longer
-    // than a failed commit; a digest that is absent or unreadable is simply left
-    // absent, and the reader falls back to the records.
+    // Finish reading the digest before publishing anything. An error on this
+    // read or the final write leaves the whole chunk available for retry.
     let coverage_key = index_coverage_key(&set.db_id, &set.table_id, &idx_str, index.segment_id);
     let mut covered: Vec<(u64, ChunkInfo)> = store
         .get(coverage_key.as_bytes())?
@@ -2810,12 +2807,12 @@ pub fn append_index_chunk(
         },
     ));
     covered.sort_unstable_by_key(|(id, _)| *id);
-    store.put(
-        coverage_key.as_bytes(),
-        encode_index_coverage(&covered).as_bytes(),
-    )?;
-    written += 1;
-    Ok(written)
+    batch.push((
+        coverage_key.into_bytes(),
+        Some(encode_index_coverage(&covered).into_bytes()),
+    ));
+    store.atomic_batch(&batch)?;
+    Ok(batch.len())
 }
 
 /// Replaces one segment's chunk list with `chunks`
@@ -2909,6 +2906,12 @@ pub fn replace_segment_chunks(
     if next > 0 {
         batch.push((next_key.into_bytes(), Some(next.to_string().into_bytes())));
     }
+    // A replacement can retain the same IDs while changing their row ranges.
+    // Invalidate the old digest in the batch that publishes the new records.
+    batch.push((
+        index_coverage_key(&set.db_id, &set.table_id, &idx_str, segment).into_bytes(),
+        None,
+    ));
     let written = batch.len();
     store.atomic_batch(&batch)?;
     Ok(written)
@@ -3058,13 +3061,32 @@ pub struct ChunkInfo {
     pub base_row_id: u64,
     /// Data rows the chunk covers.
     pub row_count: u64,
-    /// `(term, row)` postings; only full-text chunks fill it.
+    /// Full-text term postings, or the optional physical slot count for secondary chunks.
     pub term_count: u64,
     /// Bytes the index occupies on disk.
     pub index_size: u64,
 }
 
+/// Secondary file readers size the payload by key count. Catalog and WAL
+/// records use the otherwise unused term count for a wider physical span.
+/// Zero preserves the existing encoding of d
```

**File**: `rust_engine/crates/catalog/src/lib.rs` (modified, +37/-0)
```diff
@@ -3408,6 +3408,43 @@ mod tests {
         (Catalog::with_store(store), counts)
     }
 
+    #[test]
+    fn index_chunk_and_coverage_publish_in_one_batch() {
+        let dir = tempdir().unwrap();
+        let (c, counts) = counting_catalog(dir.path());
+        let set = layout::SegmentSet {
+            db_id: "1".into(),
+            table_id: "0".into(),
+            segments: Vec::new(),
+        };
+        let segment = layout::IndexSegment {
+            index_id: 1,
+            segment_id: 0,
+            chunks: Vec::new(),
+        };
+        let chunk = layout::IndexChunk {
+            chunk_id: 0,
+            base_name: String::new(),
+            base_row_id: 0,
+            row_count: 3,
+            term_count: 4,
+            index_size: 0,
+            commit_ts: 7,
+        };
+        counts.reset();
+        let written = c.append_index_chunk(&set, &segment, &chunk).unwrap();
+        assert_eq!(counts.get("puts"), 0);
+        assert_eq!(counts.get("batches"), 1);
+        assert_eq!(counts.get("items"), written);
+        let covered = layout::read_index_coverage(c.store().as_ref(), "1", "0", "1")
+            .unwrap()
+            .unwrap();
+        assert_eq!(
+            covered,
+            layout::read_index_chunks(c.store().as_ref(), "1", "0", "1").unwrap()
+        );
+    }
+
     /// `DROP TABLE` is one commit: the name and the table record go together.
     #[test]
     fn drop_table_is_one_batch() {
```

**File**: `rust_engine/crates/executor/src/blocks/chunk.rs` (modified, +4/-77)
```diff
@@ -98,39 +98,6 @@ pub(crate) fn publish_secondary_chunks_from_dir(
     chunks
 }
 
-/// The chunks a low-cardinality segment directory already holds.
-pub(crate) fn publish_lowcard_chunks_from_dir(seg_dir: &Path, segment: u32) -> Vec<IndexChunk> {
-    use storage::secondary_lowcard::LowCardReader;
-    let Ok(entries) = std::fs::read_dir(seg_dir) else {
-        return Vec::new();
-    };
-    let mut chunks = Vec::new();
-    for entry in entries.flatten() {
-        let name = entry.file_name().to_string_lossy().to_string();
-        let Some(id) = name
-            .strip_prefix("chunk_")
-            .and_then(|rest| rest.strip_suffix(".idx"))
-            .and_then(|id| id.parse::<u32>().ok())
-        else {
-            continue;
-        };
-        let Ok(reader) = LowCardReader::open(&entry.path()) else {
-            continue;
-        };
-        chunks.push(IndexChunk {
-            chunk_id: id,
-            base_name: String::new(),
-            base_row_id: u64::from(segment) << 32,
-            row_count: reader.len() as u64,
-            term_count: 0,
-            index_size: 0,
-            commit_ts: 0,
-        });
-    }
-    chunks.sort_by_key(|c| c.chunk_id);
-    chunks
-}
-
 /// Publishes the chunks one BMP dump produced, from the memory index it sealed.
 ///
 /// `pending` is the images `SparseIndex::seal` just encoded - **one per
@@ -262,14 +229,10 @@ pub(crate) fn publish_fulltext_chunks(
     chunks
 }
 
-/// The `chunk_{id}.idx` files of an index that writes them in place (HNSW, IVF,
-/// PLAID). An HNSW chunk's header carries its vector count, so a multi-chunk
-/// index can be described exactly; the other kinds still write one chunk, which
-/// covers the whole snapshot.
+/// Discover chunk files for index kinds without a dedicated catalog publisher.
 pub(crate) fn publish_chunk_files(
     seg_dir: &Path,
     rows: u64,
-    hnsw: bool,
     segment: u32,
     deprecated: &std::collections::HashSet<u64>,
 ) -> Vec<IndexChunk> {
@@ -292,52 +255,16 @@ pub(crate) fn publish_chunk_files(
             ids.push(id);
         }
     }
-    if !hnsw {
-        // One chunk per dump, under **its own** id: a literal 0 would append a
-        // second record next to the one `write_ivf_index` published.
-        //
-        // The chunks **tile** the segment: a dump covers the rows its memory
-        // index buffered since the previous dump (`IVFIndexInMem`'s
-        // `begin_row_id_`/`input_row_count_`), so chunk *k* starts where chunk
-        // *k-1* ended. Their row counts come from the chunk header
-        // (`[row_count][embedding_count][dimension][centroid_count]`); the
-        // `rows` argument is only the fallback for a directory whose header
-        // cannot be read.
-        ids.sort_unstable();
-        let mut chunks = Vec::new();
-        let mut base_row_id = 0u64;
-        for id in ids {
-            let row_count = storage::chunk_store::chunk_store()
-                .read(&seg_dir.join(format!("chunk_{id}.idx")))
-                .ok()
-                .filter(|bytes| bytes.len() >= 8)
-                .map(|bytes| u64::from(u32::from_le_bytes(bytes[0..4].try_into().unwrap())))
-                .unwrap_or(rows);
-            chunks.push(IndexChunk {
-                chunk_id: id,
-                base_name: String::new(),
-                base_row_id: (u64::from(segment) << 32) | base_row_id,
-                row_count,
-                term_count: 0,
-                index_size: 0,
-                commit_ts: 0,
-            });
-            base_row_id += row_count;
-        }
-        return chunks;
-    }
     ids.sort_unstable();
     let mut chunks = Vec::new();
     let mut base_row_id = 0u64;
     for id in ids {
-        // `[M][ef_construction][cur_vec_num]…` — the third u64 is this chunk's
-        // vector count (`HnswHeader::cur_vec_num`, `knn_format.rs:44`).
         let row_count = storage::chunk_store::chunk_store()
             .read(&seg_dir.join(format!("chunk_{id}.idx")))
             .ok()
-            .filter(|bytes| bytes.len() >= 24)
-            .map(|bytes| u64::from_le_bytes(bytes[16..24].try_into().unwrap()))
-            .unwrap_or(0);
+            .filter(|bytes| bytes.len() >= 8)
+            .map(|bytes| u64::from(u32::from_le_bytes(bytes[0..4].try_into().unwrap())))
+            .unwrap_or(rows);
         chunks.push(IndexChunk {
             chunk_id: id,
             base_name: String::new(),
```

**File**: `rust_engine/crates/executor/src/blocks/engine.rs` (modified, +195/-291)
```diff
@@ -2447,6 +2447,7 @@ impl Engine {
         // index is the rows that chunk now covers, so it is cleared once the
         // records are appended below.
         let mut spann_ready: Vec<u64> = Vec::new();
+        let mut spann_tails = std::collections::HashMap::new();
         // `(index id, segment, the chain that now answers for it)`: a delta
         // installs the chain it built, so neither the next query nor the next
         // checkpoint has to open the layers again.
@@ -2520,6 +2521,11 @@ impl Engine {
             // rows each). Measured, not assumed: a probe with two flushes over
             // one block gives `row_count` 200/200/200 for full-text, secondary
             // and BMP and 100+100 for HNSW.
+            // Secondary writers publish their physical spans directly. A staged
+            // file can belong to a failed catalog append and must remain invisible.
+            if crate::is_secondary_kind(&im.index_type) {
+                continue;
+            }
             let declared = self
                 .table_schema(table)
                 .ok()
@@ -2550,29 +2556,7 @@ impl Engine {
                 // the import transaction (`PopulateIndex`), so its chunks
                 // carry the import's ts; a later explicit dump stamps its own.
                 let chunk_ts = only.1;
-                // A plain `CREATE INDEX` leaves the type empty, which is the
-                // secondary default everywhere else (`is_secondary_kind`).
-                let chunks = if crate::is_secondary_kind(&im.index_type) {
-                    // The dump already wrote each chunk into the segment's own
-                    // directory under the id the catalog handed out, so the
-                    // records are read back from there. Deriving them from the
-                    // `secondary/` spill set instead named chunk 0 for every
-                    // dump and made the last one overwrite the others.
-                    let low = declared.trim().to_uppercase().starts_with("BOOL")
-                        || declared.trim().to_uppercase().starts_with("JSON")
-                        || im.options.iter().any(|(k, v)| {
-                            k.eq_ignore_ascii_case("CARDINALITY") && v.eq_ignore_ascii_case("low")
-                        });
-                    if low {
-                        publish_lowcard_chunks_from_dir(&seg_dir, *segment)
-                    } else {
-                        publish_secondary_chunks_from_dir(
-                            &seg_dir,
-                            crate::secondary_key_kind(&declared),
-                            *segment,
-                        )
-                    }
-                } else if im.index_type.eq_ignore_ascii_case("BMP") {
+                let chunks = if im.index_type.eq_ignore_ascii_case("BMP") {
                     // Rebuilt from the rows: the reference's chunk is the block and
                     // every dump extends it, while the port's spill files are per
                     // dump, so merging has to happen here. The id a record already
@@ -2979,7 +2963,7 @@ impl Engine {
                     {
                         continue;
                     }
-                    let (row_count, index_size) = if rebuild {
+                    let (base_offset, row_count, index_size) = if rebuild {
                         // `spann_build_progress`: 0 is idle, non-zero is "a
                         // segment is being streamed". The build is a single
                         // call into the index crate, so this is the granularity
@@ -2993,18 +2977,31 @@ impl Engine {
                         let Some(size) = built else {
                             continue;
                         };
-                        (*seg_rows, size)
+                        (0, *seg_rows, size)
                     } else {
+                        let mut previous = recorded_chunks
+                            .iter()
+                            .find(|(s, _)| s == segment)
+                            .map(|(_, entries)| entries.clone())
+                            .unwrap_or_default();
+                        let prefix = match crate::engine::index_build::chunk_prefix(
+                            *segment,
+                            &mut previous,
+                            *seg_rows,
+                        ) {
+                            Ok(prefix) if prefix < *seg_rows => prefix,
+                            Ok(_) => continue,
+                            Err(reason) => {
+                                common::log_error!("SPANN dump: {table}.{} segment {segment}: {reason}; skipping delta", im.name);
+                                continue;
+                            }
+                        };
                         // §5.2-b/§5.3/§5.4: the rows written since the last dump
                         // are assigned into the tree the chain already holds (one
                         // descent, one leaf page 
```

**File**: `rust_engine/crates/executor/src/engine/admin.rs` (modified, +13/-86)
```diff
@@ -1275,25 +1275,7 @@ impl Engine {
             let Ok(Some(meta)) = self.storage.catalog.get_table_by_name(&im.table) else {
                 continue;
             };
-            let Ok(index_id) = self.index_position(&im.table, &im.name) else {
-                continue;
-            };
-            let db_id = self.database_id_of(&im.table);
-            let recorded: std::collections::HashMap<(u32, u64), u64> =
-                catalog::layout::read_index_chunks(
-                    self.storage.catalog.store().as_ref(),
-                    &db_id.to_string(),
-                    &meta.id.to_string(),
-                    &index_id.to_string(),
-                )
-                .unwrap_or_default()
-                .into_iter()
-                .flat_map(|(segment, chunks)| {
-                    chunks
-                        .into_iter()
-                        .map(move |(id, info)| ((segment, id), info.row_count))
-                })
-                .collect();
+            let prefixes = self.recovery_prefixes(&im, &meta, false)?;
             let segments = self.segment_row_counts(&im.table);
             // Rows the chains still hold but the table no longer has: a
             // `DELETE` leaves tombstones and a chunk keeps the member, so the
@@ -1312,15 +1294,14 @@ impl Engine {
                 if live.len() > max_open {
                     over_cap = true;
                 }
-                let covered = live
-                    .iter()
-                    .map(|(id, _)| *id)
-                    .max()
-                    .and_then(|id| recorded.get(&(*segment, id)).copied())
-                    .unwrap_or(0);
-                covered_total += covered;
-                if covered != *rows {
-                    needs_dump = true;
+                // Legacy delta records describe cumulative membership. They cannot
+                // stand alone; OPTIMIZE replaces the chain with a full snapshot.
+                match prefixes.get(segment).copied().unwrap_or(Some(0)) {
+                    Some(end) => {
+                        covered_total += end;
+                        needs_dump |= end != *rows;
+                    }
+                    None => needs_dump = true,
                 }
             }
             // The dead-row test is table-wide: `segment_row_counts` is a high
@@ -1334,64 +1315,10 @@ impl Engine {
             if !needs_dump && !over_cap && !dead_share {
                 continue;
             }
-            if needs_dump || dead_share {
-                // Forced: the deprecation loop below drops every layer but the
-                // newest, which is only correct when the newest one is a full
-                // snapshot. A delta here would leave the chain short of rows.
-                // Failure is not fatal to the pass: the index keeps answering
-                // from its previous chunk and the uncovered rows are scored
-                // exactly (§9.7).
-                let _ = self
-                    .publish_index_chunks_forced(&im.table, meta.id, (im.name.as_str(), ts))
-                    .await;
-            }
-            // The counts as they are **after** the publication above: the chunk
-            // it wrote is in the catalog now, and the snapshot test below has to
-            // see it - the table read before the publication cannot.
-            let published_rows: std::collections::HashMap<(u32, u64), u64> =
-                catalog::layout::read_index_chunks(
-                    self.storage.catalog.store().as_ref(),
-                    &db_id.to_string(),
-                    &meta.id.to_string(),
-                    &index_id.to_string(),
-                )
-                .unwrap_or_default()
-                .into_iter()
-                .flat_map(|(segment, chunks)| {
-                    chunks
-                        .into_iter()
-                        .map(move |(id, info)| ((segment, id), info.row_count))
-                })
-                .collect();
-            for (segment, rows) in &segments {
-                let Some(dir) = self.spann_chunk_dir(&im.table, &im.name, *segment) else {
-                    continue;
-                };
-                let live = self.live_chunk_files(&im.table, &im.name, *segment, &dir);
-                let Some(newest) = live.iter().map(|(id, _)| *id).max() else {
-                    continue;
-                };
-                // Only a newest layer that is a **full snapshot** can stand
-                // alone: dropping the older layers of a chain whose newest
-                // layer is a delta would delete the rows only they hold. The
-                // record's row count is the test (`published_index_chunks`
-                // writes a snapshot's count as the segment's row count).
-                let newest_rows = published_rows
-                    .get(&(*segment, newest))
-                    .copied()
-                    .unwrap_or(0);
-           
```

**File**: `rust_engine/crates/executor/src/engine/dml.rs` (modified, +17/-13)
```diff
@@ -160,6 +160,7 @@ impl Engine {
         index_id: u64,
         kind: storage::secondary_segment::KeyKind,
         by_segment: HashMap<u64, Vec<(storage::secondary_segment::Key, u32)>>,
+        spans: &std::collections::BTreeMap<u64, (u32, u32)>,
     ) {
         use storage::secondary_segment::write_secondary_segment_typed;
         // A rebuild writes straight into the segment's own directory under the
@@ -213,13 +214,16 @@ impl Engine {
             // `ChunkIndexMetaInfo::base_row_id_` names the chunk's **first
             // row**: a segment dumped twice has two chunks, and the second
             // starts where the first ended rather than at the segment's base.
-            let first = entries.iter().map(|(_, offset)| *offset).min().unwrap_or(0);
+            let (first, last) = spans[&segment];
             let record = catalog::layout::IndexChunk {
                 chunk_id: next,
                 base_name: String::new(),
                 base_row_id: (segment << 32) | u64::from(first),
                 row_count: row_count as u64,
-                term_count: 0,
+                term_count: catalog::layout::secondary_span_hint(
+                    row_count as u64,
+                    u64::from(last) + 1 - u64::from(first),
+                ),
                 index_size: 0,
                 commit_ts: chunk_commit_ts(self),
             };
@@ -1488,10 +1492,8 @@ impl Engine {
             };
             // `SecondaryIndexInMemT::InsertInner` skips a row whose null bit is
             // set: a NULL is not a key.
-            if matches!(value, Literal::Null) {
-                continue;
-            }
             let keys = match &target.func {
+                _ if matches!(value, Literal::Null) => Vec::new(),
                 // A float literal's text has six decimals (`to_slt_string`), so
                 // a float column keys the value itself.
                 None if key_domain(&target.declared) == KeyDomain::Float => {
@@ -1507,6 +1509,9 @@ impl Engine {
                     }
                 }
             };
+            if keys.is_empty() {
+                target.index.note_unindexed(seq as u64);
+            }
             for key in keys {
                 target.index.insert(&key, seq as u64);
             }
@@ -1579,6 +1584,9 @@ impl Engine {
                         }
                     }
                 };
+                if keys.is_empty() {
+                    target.index.note_unindexed(seq);
+                }
                 for key in keys {
                     target.index.insert(&key, seq);
                 }
@@ -1714,6 +1722,9 @@ impl Engine {
                     None => Vec::new(),
                 },
             };
+            if keys.is_empty() {
+                target.index.note_unindexed(seq as u64);
+            }
             for key in keys {
                 target.index.insert(&key, seq as u64);
             }
@@ -1826,16 +1837,9 @@ impl Engine {
             let Some((dims, options)) = entry.hnsw_options.get(id).copied() else {
                 continue;
             };
-            // `HnswIndexInMem::begin_row_id_`: the segment's first row.
-            let begin_row_id = (seq >> 32) << 32;
             let mem = entry.hnsw_mem.entry((*id, segment)).or_insert_with(|| {
                 Arc::new(tokio::sync::Mutex::new(
-                    crate::hnsw_mem::HnswIndexInMem::new_with(
-                        dims,
-                        &options,
-                        segment,
-                        begin_row_id,
-                    ),
+                    crate::hnsw_mem::HnswIndexInMem::new_with(dims, &options, segment),
                 ))
             });
             out.push((*id, column.clone(), std::sync::Arc::clone(&*mem)));
```

**File**: `rust_engine/crates/executor/src/engine/index_build.rs` (modified, +531/-610)
```diff
@@ -26,92 +26,28 @@ use index::maintain::IndexMaintainer;
 /// every start to report that nothing happened.
 const SLOW_INDEX_RECOVERY_MS: u128 = 20;
 
-/// One chunk's offsets as sorted, non-overlapping half-open ranges.
-///
-/// The **set** form (`BTreeSet<u32>`) was the cost of a reopen: an 8.4 M row
-/// secondary index inserted every offset of every chunk into a tree - hundreds
-/// of megabytes of nodes - to answer "does this row have a chunk", a question a
-/// range list answers with a comparison. Both readers hand the offsets out in
-/// order, so one pass compresses them.
-fn offset_ranges(offsets: impl IntoIterator<Item = u32>) -> Vec<(u32, u32)> {
-    let mut sorted: Vec<u32> = offsets.into_iter().collect();
-    sorted.sort_unstable();
-    sorted.dedup();
-    let mut out: Vec<(u32, u32)> = Vec::new();
-    for offset in sorted {
-        match out.last_mut() {
-            // `last.1` is exclusive, so the range grows only when the next
-            // offset is exactly its end.
-            Some(last) if last.1 == offset => last.1 = offset.saturating_add(1),
-            _ => out.push((offset, offset.saturating_add(1))),
-        }
-    }
-    out
-}
-
-/// [`offset_ranges`] of several chunks of one segment, merged.
-fn merge_ranges(mut ranges: Vec<(u32, u32)>) -> Vec<(u32, u32)> {
-    ranges.sort_unstable();
-    let mut out: Vec<(u32, u32)> = Vec::with_capacity(ranges.len());
-    for (begin, end) in ranges {
-        match out.last_mut() {
-            Some(last) if begin <= last.1 => last.1 = last.1.max(end),
-            _ => out.push((begin, end)),
+/// End offset of the continuous chunk prefix. An invalid segment has no
+/// recoverable tail. Offsets are checked before adding the chunk length.
+pub(crate) fn chunk_prefix(
+    segment: u32,
+    entries: &mut [(u64, catalog::layout::ChunkInfo)],
+    extent: u64,
+) -> std::result::Result<u64, String> {
+    entries.sort_unstable_by_key(|(_, info)| info.base_row_id);
+    let mut end = 0;
+    for (id, chunk) in entries {
+        let base = chunk.base_row_id;
+        let offset = u64::from(base as u32);
+        if base >> 32 != u64::from(segment)
+            || offset != end
+            || chunk.row_count == 0
+            || chunk.row_count > extent.min(1u64 << 32).saturating_sub(offset)
+        {
+            return Err(format!("chunk {id} has base {base} and length {}, expected segment {segment} offset {end} within {extent} slots", chunk.row_count));
         }
+        end += chunk.row_count;
     }
-    out
-}
-
-/// Where a secondary index's published chunks reach: per segment, the offsets
-/// they hold as merged ranges.
-type CoveredRanges = std::collections::BTreeMap<u32, Vec<(u32, u32)>>;
-
-/// Whether `offset` is one of `ranges`.
-fn ranges_contain(ranges: &[(u32, u32)], offset: u32) -> bool {
-    // The ranges are sorted and disjoint, so the candidate is the last one that
-    // starts at or before `offset`.
-    let at = ranges.partition_point(|(begin, _)| *begin <= offset);
-    at > 0 && offset < ranges[at - 1].1
-}
-
-/// The ids in `rows` that no range of `ranges` covers.
-///
-/// Both are sorted (and the ranges are merged and disjoint, as
-/// [`merge_covered_ranges`] leaves them), so one pass with a moving range
-/// pointer answers every id. The `iter().any()` this replaces was
-/// O(rows × chunks), and a test is what made that cost visible: on an 8.4 M row
-/// table with hundreds of chunks the restart compared every row against every
-/// range - hundreds of millions of comparisons, seconds of startup spent
-/// deciding which rows were missing before one of them was read.
-///
-/// `rows` is the id list [`Engine::row_ids_including_deleted`] returns, which is
-/// sorted and deduped; the pointer only moves forward, so an unsorted list would
-/// silently mis-classify.
-fn ids_outside(ranges: &[(u64, u64)], rows: &[usize]) -> Vec<usize> {
-    let mut at = 0usize;
-    let mut gap = Vec::new();
-    for &row in rows {
-        let seq = row as u64;
-        // The ranges before `at` end at or below `seq`, so they cannot hold it.
-        while at < ranges.len() && ranges[at].1 <= seq {
-            at += 1;
-        }
-        // `ranges[at]` is the first range ending above `seq`: the id is covered
-        // only when it starts at or below it.
-        if at == ranges.len() || seq < ranges[at].0 {
-            gap.push(row);
-        }
-    }
-    gap
-}
-
-/// How many offsets below `limit` the ranges cover.
-fn ranges_covered_below(ranges: &[(u32, u32)], limit: u32) -> u64 {
-    ranges
-        .iter()
-        .filter(|(begin, _)| *begin < limit)
-        .map(|(begin, end)| u64::from((*end).min(limit).saturating_sub(*begin)))
-        .sum()
+    Ok(end)
 }
 
 /// One secondary index column's readers, snapshotted under the table lock so
@@ -195,31 +131,24 @@ impl Engine {
         let profile = std::env::var_os("INFINITY_PROFILE_OPEN").is_some();
         for im in self.storage.catalog.list_ind
```

**File**: `rust_engine/crates/executor/src/engine/state.rs` (modified, +3/-0)
```diff
@@ -5705,6 +5705,7 @@ impl Default for TableEntry {
             column_index_analyzers: Default::default(),
             comments: Default::default(),
             hnsw_mem: Default::default(),
+            invalid_hnsw_coverage: Default::default(),
             hnsw_options: Default::default(),
             index_pending_bytes: Default::default(),
             hnsw_probed: false,
@@ -6263,6 +6264,8 @@ pub(crate) struct TableEntry {
     /// HNSW chunks loaded from the C++ block mirror, per index id (the
     /// reference's `TableIndexMeta` chain for the index, on-disk form).
     pub(crate) vector: HashMap<u64, Vec<Arc<crate::blocks::LoadedVectorIndex>>>,
+    /// HNSW indexes whose rejected chunk spans make a sum of labels unreliable.
+    pub(crate) invalid_hnsw_coverage: std::collections::HashSet<u64>,
     /// IVF chunks loaded from the C++ mirror, per index id.
     pub(crate) ivf: HashMap<u64, Vec<Arc<index::ivf::IvfSegment>>>,
     /// IVF memory segment per index id: rows written since the last mirror
```

#### Recent Merged Pull Requests:
- **PR #3649** (2026-12-09): fix(storage): recover unsealed vector rows after restart (@yuzhichang)
- **PR #3645** (closed): fix(rust-engine): keep the rows a compaction races with: claim its segment, keep moved appends, conflict on concurrent changes (@nthuat)
- **PR #3644** (2026-12-08): fix(rust-engine): read a VARCHAR cell back as its text when an index is built over stored rows (@nthuat)
- **PR #3642** (2026-12-08): fix(rust-engine): order negative BIGINT/DATETIME/TIMESTAMP secondary keys by value (@nthuat)
- **PR #3638** (2026-12-08): fix(rust-engine): key a FLOAT/DOUBLE secondary index by its value, and step float bounds as floats (@nthuat)
- **PR #3636** (2026-12-08): fix(rust-engine): DROP INDEX … ON <table> drops only that table's index (@nthuat)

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

## X. storage): recover unsealed vector rows after restart

**RULE**:
When implementing operations in `rust_engine/crates/catalog/src/layout.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `84a783a8`: storage): recover unsealed vector rows after restart. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust_engine/crates/catalog/src/layout.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    let mut batch = Vec::with_capacity(5);
        batch.push((
            seg_key.into_bytes(),
            Some(paired_ts.to_string().into_bytes()),
        ));
        if !batch.is_empty() {
            store.atomic_batch(&batch)?;
        }
        return Ok(batch.len());
    batch.push((id_key.into_bytes(), Some(value)));
    batch.push((key.into_bytes(), Some(value.into_bytes())));
        batch.push((
            next_key.into_bytes(),
            Some((chunk.chunk_id + 1).to_string().into_bytes()),
        ));
    // Finish reading the digest before publishing anything. An error on this
    // read or the final write leaves the whole chunk available for retry.
    batch.push((
        coverage_key.into_bytes(),
        Some(encode_index_coverage(&covered).into_bytes()),
    ));
    store.atomic_batch(&batch)?;
    Ok(batch.len())
    // A replacement can retain the same IDs while changing their row ranges.
    // Invalidate the old digest in the batch that publishes the new records.
    batch.push((
        index_coverage_key(&set.db_id, &set.table_id, &idx_str, segment).into_bytes(),
        None,
    ));
    /// Full-text term postings, or the optional physical slot coun
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    let mut written = 0usize;
        store.put(seg_key.as_bytes(), paired_ts.to_string().as_bytes())?;
        written += 1;
        return Ok(written);
    store.put(id_key.as_bytes(), &value)?;
    written += 1;
    store.put(key.as_bytes(), value.as_bytes())?;
    written += 1;
        store.put(
            next_key.as_bytes(),
            (chunk.chunk_id + 1).to_string().as_bytes(),
        )?;
        written += 1;
    // [`index_coverage_key`] follows the append: the digest names the chunks and
    // their offsets, so a seal that did not extend it would leave a restart
    // believing the segment covers less than it does - a gap it would then fill
    // with rows that are already indexed. Read-modify-write under the same
    // transaction that writes the record, so the two cannot disagree for longer
    // than a failed commit; a digest that is absent or unreadable is simply left
    // absent, and the reader falls back to the records.
    store.put(
        coverage_key.as_bytes(),
        encode_index_coverage(&covered).as_bytes(),
    )?;
    written += 1;
    Ok(written)
    /// `(term, row)` postings; only full-text chunks fill it.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `84a783a8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
