# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: infiniflow/infinity Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow/infinity",
  "source_url": "https://github.com/infiniflow/infinity",
  "source_version": "2a1acb65",
  "license": "Apache-2.0",
  "timestamp": "2026-12-01T02:11:26.018Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-infiniflow-infinity",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow/infinity](https://github.com/infiniflow/infinity) (Revision: `2a1acb65`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-01T02:11:26.018Z`  
> **Learning ID**: `learn-github-infiniflow-infinity`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from infiniflow/infinity:

# Forensic Learning Record (Deep Inspection): infiniflow/infinity

> **Canonical Artifact**: `07_PROJECT_LEARNING/infiniflow-infinity-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/infiniflow/infinity](https://github.com/infiniflow/infinity))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T02:11:24.392Z  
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

### Incident Patch 1: `81817097` (2026-11-30)
**Commit Message**: Fix Rust multi-field BM25 matching and false index dump conflicts (#3599)

### Summary

This fixes two Rust engine failures observed during multi-table
full-text workloads.

- Multi-field BM25 queries now evaluate `minimum_should_match` against
the analyzed field clauses. A query with eight terms and three standard
fields has 24 optional clauses, so `30%` requires seven matches. Plain
term lists and explicit `OR` expressions now agree. The query uses the
selected index and analyzer for each field, preserves keyword boosts,
and waits for index writers before resolving postings.
- Dumping different indexes on the same table no longer returns a
non-retryable transaction conflict when a completed dump remains visible
to conflict detection. Dumps targeting the same index retain their
conflict protection.

### Verification

- The Rust workspace suite passed with 2,342 tests passing and 85
ignored. Workspace Clippy passed with warnings denied, and formatting
checks passed.
- SQL regression tests cover percentage and integer thresholds, repeated
matches across fields, explicit index selection, mixed analyzers, and
keyword scoring. A read-lock regression test covers index aliases during
a w

**File**: `rust_engine/crates/executor/src/dump_mem_index_ut.rs` (modified, +52/-0)
```diff
@@ -88,6 +88,58 @@ async fn dump(engine: &Engine) {
         .unwrap();
 }
 
+#[tokio::test]
+async fn serial_dumps_of_different_indexes_with_pending_visibility() {
+    let scratch = std::path::Path::new(env!("CARGO_MANIFEST_DIR")).join("../../../.scratch");
+    tokio::fs::create_dir_all(&scratch).await.unwrap();
+    let dir = tempfile::tempdir_in(scratch).unwrap();
+    let engine = Engine::open_async(dir.path(), Default::default())
+        .await
+        .unwrap();
+    engine
+        .execute("CREATE TABLE docs (a VARCHAR, b VARCHAR);")
+        .await
+        .unwrap();
+    for column in ["a", "b"] {
+        engine
+            .execute(&format!(
+                "CREATE INDEX ft_{column} ON docs ({column}) USING FULLTEXT;"
+            ))
+            .await
+            .unwrap();
+    }
+    engine
+        .execute("INSERT INTO docs VALUES ('alpha', 'bravo');")
+        .await
+        .unwrap();
+
+    // An earlier unfinished bottom keeps the visibility clock behind both
+    // dumps. The second RPC now sees the first dump in its conflict candidates.
+    let turn = engine.txn.reserve_commit_ts();
+    let earlier = turn.ts();
+    engine.txn.register_bottom(earlier);
+    drop(turn);
+    engine.dump_index_transaction("docs", "ft_a").await.unwrap();
+    engine.dump_index_transaction("docs", "ft_b").await.unwrap();
+    engine.txn.finish_bottom(earlier);
+    let log = storage::WalManager::read_all(&dir.path().join("wal/wal.log"))
+        .await
+        .unwrap();
+    let dumped: Vec<_> = log
+        .iter()
+        .flat_map(|entry| &entry.cmds)
+        .filter_map(|cmd| match cmd {
+            storage::WalCmd::DumpIndex {
+                index_name,
+                chunk_infos,
+                ..
+            } if !chunk_infos.is_empty() => Some(index_name.as_str()),
+            _ => None,
+        })
+        .collect();
+    assert_eq!(dumped, ["ft_a", "ft_b"]);
+}
+
 /// `NewTxn::Import` for one 8192-row block: always opens a new segment.
 async fn import_block(engine: &Engine) {
     engine
```

**File**: `rust_engine/crates/executor/src/engine/index_build.rs` (modified, +20/-17)
```diff
@@ -1547,9 +1547,8 @@ impl Engine {
             }
         }
         let mut dump_txn = self.txn.begin();
-        // `NewTxn::DumpMemIndex`: two dumps never run together (the reference
-        // calls it unrecoverable), and an update on the same segment conflicts
-        // with it.
+        // Conflict with a competing dump of this index; other indexes publish
+        // independent chunks and WAL commands.
         dump_txn.set_op(TxnOp::DumpMemIndex {
             table: table.to_string(),
             index: index.to_string(),
@@ -4873,25 +4872,29 @@ impl Engine {
         let Some(name) = self.analyzer_recorded_for_index(table, index_name) else {
             return fallback;
         };
-        let delimiters = match analyzer::parse_analyzer_name(&name) {
+        TextTokenizer::from_analyzer_name(&name)
+    }
+}
+
+impl TextTokenizer {
+    pub(crate) fn from_analyzer_name(name: &str) -> Self {
+        let mut tokenizer = Self::default();
+        match analyzer::parse_analyzer_name(name) {
             Ok(analyzer::AnalyzerName::Whitespace { delimiters }) => {
-                Some(delimiters.chars().collect())
+                tokenizer.delims = Some(delimiters.chars().collect());
             }
-            // A record that names the standard family keeps the column's
-            // delimiters: the delimiters are a property of the *tokeniser*
-            // family, and `standard` splits the standard way.
-            _ => None,
-        };
-        let mut tokenizer = TextTokenizer::new(delimiters, analyzer_family(&name));
-        tokenizer.stemmer = match analyzer::parse_analyzer_name(&name) {
             Ok(analyzer::AnalyzerName::Standard { language }) => {
-                match analyzer::standard_stemmer(language) {
-                    analyzer::Stemmer::Snowball(rust_stemmers::Algorithm::English) => None,
-                    stemmer => Some(stemmer),
+                let stemmer = analyzer::standard_stemmer(language);
+                if !matches!(
+                    stemmer,
+                    analyzer::Stemmer::Snowball(rust_stemmers::Algorithm::English)
+                ) {
+                    tokenizer.stemmer = Some(stemmer);
                 }
             }
-            _ => None,
-        };
+            Ok(_) => tokenizer.analyzer = Some(name.to_owned()),
+            Err(_) => {}
+        }
         tokenizer
     }
 }
```

**File**: `rust_engine/crates/executor/src/engine/query.rs` (modified, +1/-1)
```diff
@@ -2273,7 +2273,7 @@ impl Engine {
                 if has_rows && index_type.eq_ignore_ascii_case("FULLTEXT") {
                     let tokenizer = self.index_tokenizer(table, column);
                     if let Some(index_id) = created_index_id {
-                        self.text_index_for_id(table, index_id, column, tokenizer)
+                        self.text_index_with_tokenizer_of_id(table, index_id, column, tokenizer)
                             .await?;
                     }
                 }
```

**File**: `rust_engine/crates/executor/src/engine/state.rs` (modified, +21/-0)
```diff
@@ -10808,6 +10808,11 @@ impl FieldGroupField {
 /// Depth-first list of the columns a query tree names (`GetQueryColumnsTerms`).
 pub(crate) fn collect_query_columns(node: &QueryNode, out: &mut Vec<String>) {
     match node {
+        QueryNode::Keyword { column, .. } => {
+            if !out.contains(column) {
+                out.push(column.clone());
+            }
+        }
         QueryNode::Term(term) => {
             if !out.contains(&term.column) {
                 out.push(term.column.clone());
@@ -10837,6 +10842,10 @@ pub(crate) fn collect_query_columns(node: &QueryNode, out: &mut Vec<String>) {
 pub(crate) fn query_leaf_terms(tree: &QueryNode) -> Option<Vec<(String, String)>> {
     fn walk(node: &QueryNode, out: &mut Vec<(String, String)>) -> bool {
         match node {
+            QueryNode::Keyword { column, terms, .. } => {
+                out.extend(terms.iter().map(|t| (column.clone(), t.clone())));
+                true
+            }
             QueryNode::Term(term) => {
                 out.push((term.column.clone(), term.term.clone()));
                 true
@@ -10861,6 +10870,7 @@ pub(crate) fn query_leaf_terms(tree: &QueryNode) -> Option<Vec<(String, String)>
 /// `minimum_should_match` when it is given as a percentage.
 pub(crate) fn query_term_count(node: &QueryNode) -> usize {
     match node {
+        QueryNode::Keyword { .. } => 0,
         QueryNode::Term(_) => 1,
         QueryNode::Phrase(phrase) => phrase.terms.len(),
         QueryNode::And(children)
@@ -10912,6 +10922,17 @@ pub(crate) fn eval_field_query_node(
 ) -> Option<(f64, usize)> {
     let (k1, b) = bm25;
     match node {
+        QueryNode::Keyword {
+            column,
+            terms,
+            boost,
+        } => {
+            let fi = fields.iter().position(|field| &field.name == column)?;
+            tokens[fi]
+                .iter()
+                .any(|(token, _)| terms.contains(token))
+                .then_some((f64::from(*boost), 0))
+        }
         QueryNode::Term(term) => {
             let fi = fields.iter().position(|field| field.name == term.column)?;
             let field = &fields[fi];
```

**File**: `rust_engine/crates/executor/src/engine/statements.rs` (modified, +175/-204)
```diff
@@ -8835,66 +8835,6 @@ impl Engine {
                 None => return Ok((Vec::new(), hidden.to_vec())),
             }
         }
-        // `whitespace`/`keyword` split only on whitespace (so `2023-01-01` stays
-        // one token); `whitespace-<chars>` splits **only** on the listed
-        // delimiters (the C++ `WhitespaceAnalyzer` does not also split on
-        // whitespace — see `whitespace_analyzer_impl.cpp`); a column indexed
-        // with a real analyzer (`ik`, `rag-chinese`, `ngram`, …) tokenises with
-        // that analyzer; anything else uses the standard tokenizer.
-        let tokenizer: TextTokenizer = match_columns(&m.column)
-            .iter()
-            .map(|c| self.index_tokenizer(table, c))
-            .find(|tok| tok.delims.is_some() || tok.analyzer.is_some())
-            .unwrap_or_default();
-        // One unit per quoted phrase / bare word. The analyzer decides what a
-        // `"a b"` group tokenises to, so quotes are stripped first.
-        let units: Vec<(bool, Vec<String>, f64, u32)> = query_units(&query)
-            .into_iter()
-            .map(|(phrase, text, boost, slop)| {
-                (phrase, tokenize_text(&text, &tokenizer), boost, slop)
-            })
-            .filter(|(_, toks, _, _)| !toks.is_empty())
-            .collect();
-        // One entry per matched column: `(schema index, field boost, tokeniser)`.
-        // `similarity=boolean` scores each field on its own, so a `keyword`
-        // column next to a `standard` one must not share the other's analyzer.
-        let field_specs: Vec<(usize, f64, TextTokenizer)> = m
-            .column
-            .split(',')
-            .filter_map(|spec| {
-                let name = spec
-                    .split('^')
-                    .next()
-                    .unwrap_or(spec)
-                    .split('@')
-                    .next()
-                    .unwrap_or(spec)
-                    .trim();
-                let boost = spec
-                    .split('^')
-                    .nth(1)
-                    .and_then(|v| v.trim().parse::<f64>().ok())
-                    .unwrap_or(1.0);
-                let ci = schema.iter().position(|s| s == name)?;
-                Some((ci, boost, self.index_tokenizer(table, name)))
-            })
-            .collect();
-        let terms: Vec<String> = units
-            .iter()
-            .flat_map(|(_, u, _, _)| u.iter().cloned())
-            .collect();
-        if terms.is_empty() {
-            return Ok((Vec::new(), hidden.to_vec()));
-        }
-        let min_should = params
-            .split(';')
-            .filter_map(|p| p.split_once('='))
-            .find(|(k, _)| k.trim().eq_ignore_ascii_case("minimum_should_match"))
-            .map(|(_, v)| minimum_should_match(v.trim(), terms.len()))
-            .unwrap_or(1);
-        // With `operator=and`, each OR-separated group is a clause: a run of
-        // several words must appear as a phrase (iresearch's `AndQuery`).
-        let min_should = if require_all { units.len() } else { min_should };
         let topn = parse_topn_param(&params).or(topn_positional).unwrap_or(10);
         // `block_max=…`: the reference's `EarlyTermAlgo` switch
         // (`bound_select_statement_impl.cpp:168-183`). The port has one block-max
@@ -8954,7 +8894,14 @@ impl Engine {
         // (`bound_select_statement_impl.cpp:200-210`), so the query string is
         // analysed into terms instead of being parsed. `TO BE OR NOT` with
         // `operator=and` is four ANDed terms, not a boolean expression.
-        if !has_operator_opt && super::text_query::has_query_syntax(&query) {
+        let msm_spec = super::state::search_option(&params, "minimum_should_match");
+        // Parse once per field with its own analyzer. Both the percentage and
+        // the matching clauses must refer to the same expanded query tree.
+        let multi_field_msm = !boolean && cols.len() > 1 && msm_spec.is_some();
+        if query.trim().is_empty() {
+            return Ok((Vec::new(), hidden.to_vec()));
+        }
+        if multi_field_msm || (!has_operator_opt && super::text_query::has_query_syntax(&query)) {
             // `similarity=boolean` has no definition on the tree path (it scores
             // each field separately and counts matched terms, which is the WAND
             // path's channel), so it stays an error instead of being silently
@@ -8980,6 +8927,14 @@ impl Engine {
             let allowed = self
                 .allowed_rows(table, pred, in_filter.as_ref(), opt_filter.as_ref(), &dead)
                 .await?;
+            use crate::invertedindex::search::query_builder::OperatorOption;
+            let operator = if require_all {
+                OperatorOption::And
+            } else if has_operator_opt {
+                OperatorOption::Or
+            } else {
+                OperatorOption::InfinitySyntax
+            };
             if let Some(hits) = s
```

**File**: `rust_engine/crates/executor/src/engine/text_query.rs` (modified, +155/-22)
```diff
@@ -72,45 +72,73 @@ pub(crate) fn has_query_syntax(query: &str) -> bool {
     matches!(token.as_str(), "AND" | "OR" | "NOT") || token.contains(':')
 }
 
+/// Acquire each physical index once, in the same order for every multi-field
+/// reader. Otherwise queued writers can make two opposite read orders deadlock.
+pub(crate) struct LockedTextIndexes<'a>(
+    HashMap<usize, tokio::sync::RwLockReadGuard<'a, crate::TextIndex>>,
+);
+
+impl<'a> LockedTextIndexes<'a> {
+    pub(crate) async fn read(indexes: impl IntoIterator<Item = &'a SharedTextIndex>) -> Self {
+        let mut ordered: Vec<_> = indexes.into_iter().collect();
+        ordered.sort_unstable_by_key(|index| std::sync::Arc::as_ptr(index) as usize);
+        ordered.dedup_by(|a, b| std::sync::Arc::ptr_eq(a, b));
+        let mut guards = HashMap::with_capacity(ordered.len());
+        for index in ordered {
+            guards.insert(std::sync::Arc::as_ptr(index) as usize, index.read().await);
+        }
+        Self(guards)
+    }
+
+    pub(crate) fn get(&self, index: &SharedTextIndex) -> &crate::TextIndex {
+        &self.0[&(std::sync::Arc::as_ptr(index) as usize)]
+    }
+}
+
 /// `TermLookup` over a table's full-text columns.
 ///
-/// A leaf resolves to a materialised `TermDocIterator`/`PhraseDocIterator`, so
-/// the returned iterator owns its postings and the index lock is only held for
-/// the duration of the lookup.
-pub(crate) struct TextTermLookup {
+/// Wait for the selected indexes before resolving leaves. Materialised iterators
+/// own their postings and can release these guards before ranking.
+pub(crate) struct TextTermLookup<'a> {
     /// Column name (`m.column` entry, boost stripped) to its index.
-    indexes: HashMap<String, SharedTextIndex>,
+    fields: &'a HashMap<String, SharedTextIndex>,
+    guards: LockedTextIndexes<'a>,
     delta_term: f64,
     delta_phrase: f64,
     /// `bm25_param_k1` / `bm25_param_b`.
     k1: f64,
     b: f64,
 }
 
-impl TextTermLookup {
-    pub(crate) fn new(
-        indexes: HashMap<String, SharedTextIndex>,
+impl<'a> TextTermLookup<'a> {
+    pub(crate) async fn new(
+        indexes: &'a HashMap<String, SharedTextIndex>,
         delta_term: f64,
         delta_phrase: f64,
         bm25: (f64, f64),
     ) -> Self {
+        let guards = LockedTextIndexes::read(indexes.values()).await;
         Self {
-            indexes,
+            fields: indexes,
+            guards,
             delta_term,
             delta_phrase,
             k1: bm25.0,
             b: bm25.1,
         }
     }
+
+    fn index(&self, column: &str) -> Option<&crate::TextIndex> {
+        Some(self.guards.get(self.fields.get(column)?))
+    }
 }
 
-impl TermLookup for TextTermLookup {
+impl TermLookup for TextTermLookup<'_> {
     /// `TermQueryNode::CreateSearch` (`query_builder_impl.cpp`): one term's
     /// posting list, scored by `TermDocIterator` (BM25 with the column's corpus
     /// statistics).
     fn lookup(&self, column: &str, term: &str, boost: f64) -> Option<Box<dyn DocIterator>> {
-        let index = self.indexes.get(column)?;
-        let text = index.try_read().ok()?;
+        let text = self.index(column)?;
         // `TextIndex::merge` is the port's `ColumnIndexReader::Lookup`: every
         // sealed segment plus the unsealed tail, with stale duplicates resolved.
         let merged = text.merge(&[term.to_string()]);
@@ -145,8 +173,7 @@ impl TermLookup for TextTermLookup {
         slop: u32,
         boost: f64,
     ) -> Option<Box<dyn DocIterator>> {
-        let index = self.indexes.get(column)?;
-        let text = index.try_read().ok()?;
+        let text = self.index(column)?;
         let mut postings: Vec<PhrasePostings> = Vec::with_capacity(terms.len());
         let mut rows: HashSet<u64> = HashSet::new();
         for term in terms {
@@ -182,9 +209,6 @@ impl TermLookup for TextTermLookup {
             .with_bm25(self.k1, self.b),
         ))
     }
-
-    // The block-max WAND path is the fast path and stays in `statements.rs`; a
-    // tree query is not a flat OR of term leaves.
 }
 
 /// `rank_features=<col>^<tag>^<weight>`: each listed tag's per-row index
@@ -213,6 +237,89 @@ impl RankFeatureScores {
     }
 }
 
+/// Stream a flat, field-expanded OR through block-max WAND. Resolve the share
+/// before removing leaves with empty postings: they still count in the query.
+#[allow(clippy::too_many_arguments)]
+pub(crate) fn flat_or_hits(
+    tree: &QueryNode,
+    lookup: &TextTermLookup<'_>,
+    msm: &str,
+    topn: usize,
+    dead: &common::RowBitmap,
+    allowed: Option<&crate::engine::wand::DocFilter>,
+    threshold: Option<f64>,
+    bm25: (f64, f64),
+    delta: f64,
+    naive_scan: bool,
+) -> Option<Vec<(u64, f64)>> {
+    use crate::engine::wand::{BlockMaxWandIterator, Bm25Ranker, WandMode};
+    use crate::{WandField, WandStream, WandUnit};
+
+    let QueryNode::Or(leaves) = tree.clone().optimize().ok()? else {
+        return None;
+    };
+    let min
```

**File**: `rust_engine/crates/executor/src/invertedindex/search/blockmax_wand_iterator.rs` (modified, +21/-30)
```diff
@@ -537,6 +537,7 @@ pub(crate) struct BlockMaxWandIterator<'a> {
     filter: Option<&'a DocFilter>,
     k: usize,
     min_should: usize,
+    count_field_clauses: bool,
     mode: WandMode,
     ranker: Bm25Ranker,
     cursors: Vec<Cursor<'a>>,
@@ -575,8 +576,7 @@ pub(crate) struct BlockMaxWandIterator<'a> {
     prefix: Vec<usize>,
     /// Score every candidate instead of pruning (the reference's
     /// `EarlyTermAlgo::kNaive`, i.e. `block_max=false`): no pivot, no block
-    /// bound, no early termination. It exists to measure what the pruning is
-    /// worth, and is never selected unless asked for.
+    /// bound, no early termination. Signed weights also require this mode.
     naive: bool,
     /// Top-k, sorted by score (desc) then doc id (asc), like the scan path.
     best: Vec<(u64, f64)>,
@@ -687,12 +687,16 @@ impl<'a> BlockMaxWandIterator<'a> {
         order.sort_unstable();
         let order_scratch = vec![0u128; order.len()];
         let num_cursors = cursors.len();
+        // A document can skip a negative clause and score zero for it. Adding
+        // its negative bound would let WAND prune a qualifying document.
+        let naive = cursors.iter().any(|cursor| cursor.weight < 0.0);
         Self {
             fields: field_count,
             dead,
             filter: None,
             k,
             min_should,
+            count_field_clauses: mode == WandMode::Boolean,
             mode,
             ranker,
             cursors,
@@ -703,7 +707,7 @@ impl<'a> BlockMaxWandIterator<'a> {
             prefix_len: 0,
             total_upper,
             prefix: Vec::new(),
-            naive: false,
+            naive,
             best: Vec::new(),
             threshold: f32::NEG_INFINITY,
             doc_id: None,
@@ -858,21 +862,21 @@ impl<'a> BlockMaxWandIterator<'a> {
         }
     }
 
-    /// How many query units the current candidate matched, in [`Self::offer`]'s
-    /// definition: distinct terms for BM25, `(field, term)` pairs for boolean.
-    #[cfg(test)]
+    /// Each cursor in an expanded OR represents a separate field clause.
+    pub fn with_field_clauses(mut self) -> Self {
+        self.count_field_clauses = true;
+        self
+    }
+
     fn matched_units(&self) -> usize {
-        match self.mode {
-            WandMode::Bm25 => {
-                let mut seen = HashSet::new();
-                for &entry in &self.order[..self.prefix_len] {
-                    let i = (entry & 0xffff_ffff) as usize;
-                    seen.insert(self.cursors[i].term);
-                }
-                seen.len()
-            }
-            WandMode::Boolean => self.prefix_len,
+        if self.count_field_clauses || self.min_should <= 1 {
+            return self.prefix_len;
         }
+        self.order[..self.prefix_len]
+            .iter()
+            .map(|entry| self.cursors[(*entry & 0xffff_ffff) as usize].term)
+            .collect::<HashSet<_>>()
+            .len()
     }
 
     /// The document and exact score `step` stopped on.
@@ -1031,20 +1035,7 @@ impl<'a> BlockMaxWandIterator<'a> {
     /// Keeps the candidate if it survives minimum_should_match, the tombstone
     /// filter and the k-th score (ties broken by the smaller doc id).
     fn offer(&mut self, doc_id: u64, score: f64) {
-        // minimum_should_match: BM25 counts distinct query units across fields;
-        // boolean counts every (field, term) match.
-        let matched = match self.mode {
-            WandMode::Bm25 => {
-                let mut seen = HashSet::new();
-                for &entry in &self.order[..self.prefix_len] {
-                    let i = (entry & 0xffff_ffff) as usize;
-                    seen.insert(self.cursors[i].term);
-                }
-                seen.len()
-            }
-            WandMode::Boolean => self.prefix_len,
-        };
-        if matched < self.min_should.max(1) || self.dead.contains(doc_id) {
+        if self.matched_units() < self.min_should.max(1) || self.dead.contains(doc_id) {
             return;
         }
         let better = if self.best.len() < self.k {
```

**File**: `rust_engine/crates/executor/src/invertedindex/search/query_builder.rs` (modified, +71/-55)
```diff
@@ -33,15 +33,14 @@
 //! than one analysed term becomes a phrase carrying `~slop` (default 0), while
 //! an unquoted run becomes an `OR` of its terms.
 
-use std::collections::HashMap;
+use std::collections::{HashMap, HashSet};
 
 use crate::query_builder::{
     DocIterator, PhraseDocIterator, PhrasePostings, PhraseQueryNode, QueryNode, TermDocIterator,
     TermLookup, TermQueryNode,
 };
 use crate::tokenize_index_positions;
 use crate::TextTokenizer;
-use analyzer::{Analyzer, AnalyzerPool, WhitespaceAnalyzer};
 
 /// The reference's `FulltextQueryOperatorOption`. `InfinitySyntax` runs the
 /// query-string grammar; `Or`/`And` analyze the whole query text and combine
@@ -88,6 +87,7 @@ pub struct SearchDriver {
     /// `column -> index -> analyzer`; an empty inner map means `standard`.
     field2analyzer: HashMap<String, HashMap<String, String>>,
     default_field: String,
+    default_index_aliases: HashSet<String>,
     operator_option: OperatorOption,
 }
 
@@ -99,10 +99,16 @@ impl SearchDriver {
         Self {
             field2analyzer,
             default_field: default_field.into(),
+            default_index_aliases: HashSet::new(),
             operator_option: OperatorOption::InfinitySyntax,
         }
     }
 
+    pub(crate) fn with_default_index_aliases(mut self, aliases: HashSet<String>) -> Self {
+        self.default_index_aliases = aliases;
+        self
+    }
+
     pub fn with_operator(mut self, operator_option: OperatorOption) -> Self {
         self.operator_option = operator_option;
         self
@@ -154,31 +160,35 @@ impl SearchDriver {
     ) -> Result<QueryNode, QueryParseError> {
         let (field, index) = split_field_index(default_field);
         let analyzer_name = self.analyzer_name(&field, &index);
-        if analyzer_name != "keyword" && self.operator_option == OperatorOption::InfinitySyntax {
+        if !is_keyword(&analyzer_name) && self.operator_option == OperatorOption::InfinitySyntax {
             let tokens = lex(query)?;
             Parser::new(tokens, self, default_field).parse_top()
         } else {
             // Analyze the whole query text and combine the terms with the
             // configured operator (`SearchDriver::ParseSingle`'s else branch).
-            let terms = root_terms(self.analyzer_terms(&analyzer_name, query)?);
+            let terms = root_terms(self.analyzer_terms(&analyzer_name, query));
             if terms.is_empty() {
                 return Err(QueryParseError::EmptyQuery);
             }
+            if is_keyword(&analyzer_name) {
+                return Ok(QueryNode::Keyword {
+                    column: self.lookup_column(default_field).to_owned(),
+                    terms: terms.into_iter().map(|(text, _)| text).collect(),
+                    boost: 1.0,
+                });
+            }
             let nodes: Vec<QueryNode> = terms
                 .into_iter()
                 .map(|(term, _)| {
                     QueryNode::Term(TermQueryNode {
-                        column: field.clone(),
+                        column: self.lookup_column(default_field).to_owned(),
                         term,
                         boost: 1.0,
                     })
                 })
                 .collect();
-            if nodes.len() == 1 && analyzer_name != "keyword" {
+            if nodes.len() == 1 {
                 Ok(nodes.into_iter().next().expect("length checked"))
-            } else if analyzer_name == "keyword" {
-                // `KeywordQueryNode`: every term matches any of the children.
-                Ok(QueryNode::Or(nodes))
             } else {
                 match self.operator_option {
                     OperatorOption::And => Ok(QueryNode::And(nodes)),
@@ -188,6 +198,22 @@ impl SearchDriver {
         }
     }
 
+    fn lookup_column<'a>(&self, spec: &'a str) -> &'a str {
+        // A column-only lookup (the row evaluator) keys all postings by column.
+        // In the catalog, only the default index shares the bare column's postings.
+        if let Some((column, _)) = spec.split_once('@') {
+            if self.default_index_aliases.contains(spec)
+                || self
+                    .field2analyzer
+                    .get(column)
+                    .is_some_and(|names| names.len() == 1 && names.contains_key(""))
+            {
+                return column;
+            }
+        }
+        spec
+    }
+
     /// `GetAnalyzerName`: the analyzer of `index` on `field`, defaulting to
     /// `standard`. With no index named, a sparse-gram analyzer is skipped so a
     /// regular analyzer is preferred (as `IndexReader::GetDefaultIndexName`).
@@ -198,6 +224,9 @@ impl SearchDriver {
         if index2analyzer.is_empty() {
             return "standard".to_string();
         }
+        if let Some(name) = index2analyzer.get(index) {
+            return name.clone();
+        }
         if index.is_empty() {
             let mut first_analyzer = String::new();
 
```

---

### Incident Patch 2: `aab3a6dd` (2026-11-30)
**Commit Message**: rust_engine: bound the Rust engine's query, commit and crash paths: no committed row goes missing, no writer waits on a checkpoint (#3597)

**File**: `rust_engine/Cargo.lock` (modified, +1/-0)
```diff
@@ -559,6 +559,7 @@ dependencies = [
  "server",
  "sqllogictest",
  "storage",
+ "tokio",
  "txn",
 ]
 
```

**File**: `rust_engine/Cargo.toml` (modified, +3/-0)
```diff
@@ -84,6 +84,9 @@ tokio = { version = "1", default-features = false, features = [
     # `tokio::fs::*`: the server's `SHOW` handlers stat the block mirror; the
     # async form keeps the reactor thread out of the syscall.
     "fs",
+    # `tokio::signal`: the CLI takes SIGTERM/SIGINT so a supervisor's stop
+    # reaches the shutdown dump instead of killing the process first.
+    "signal",
 ] }
 common = { path = "crates/common" }
 storage = { path = "crates/storage" }
```

**File**: `rust_engine/crates/cli/Cargo.toml` (modified, +3/-0)
```diff
@@ -24,6 +24,9 @@ txn.workspace = true
 parser.workspace = true
 executor.workspace = true
 server.workspace = true
+# `tokio::select!` and `tokio::signal::*` for the shutdown path: the supervisor's
+# stop has to interrupt the accept loop, not the process.
+tokio.workspace = true
 # The `.slt` parser and validator the reference's own runner is built from; the
 # conformance command drives the engine through it, so there is one
 # implementation of the format, not two.
```

**File**: `rust_engine/crates/cli/src/config.rs` (modified, +32/-0)
```diff
@@ -187,6 +187,19 @@ pub struct Config {
     unsealed_reclaim_interval: u64,
     /// `[buffer] unsealed_max_tables_per_round`: `0` means no limit.
     unsealed_max_tables_per_round: u64,
+    /// `[buffer] unsealed_max_tail_age` in seconds: how long a table's
+    /// unsealed rows may sit before a reclaim round dumps them, whatever the
+    /// byte quota says. `0` disables the age trigger.
+    ///
+    /// This is the key that caps the **gap a restart has to rebuild**
+    /// (`docs/checkpoint.md` R2). It is separate from the quota because a
+    /// lightly written table never crosses the quota and would otherwise
+    /// accumulate a tail for the whole session.
+    unsealed_max_tail_age: u64,
+    /// `[buffer] recovery_budget` in seconds: how long the open path may spend
+    /// filling index gaps before leaving the rest to the query path's exact
+    /// scan. `0` means no bound, which is the desktop default.
+    recovery_budget: u64,
 
     checkpoint_interval: u64,
     wal_compact_threshold: i64,
@@ -254,6 +267,8 @@ impl Default for Config {
             mem_index_memory_quota: None,
             unsealed_reclaim_interval: 30,
             unsealed_max_tables_per_round: 100,
+            unsealed_max_tail_age: 60,
+            recovery_budget: 0,
             checkpoint_interval: DEFAULT_CHECKPOINT_INTERVAL_SECS,
             wal_compact_threshold: 1024 * 1024 * 1024,
             wal_flush: txn::DEFAULT_WAL_FLUSH.as_str().into(),
@@ -482,6 +497,10 @@ impl Config {
             ("buffer", "unsealed_max_tables_per_round") => {
                 self.unsealed_max_tables_per_round = integer()? as u64
             }
+            ("buffer", "unsealed_max_tail_age") => {
+                self.unsealed_max_tail_age = parse_time_info(&string())?
+            }
+            ("buffer", "recovery_budget") => self.recovery_budget = parse_time_info(&string())?,
             ("buffer", "result_cache") => self.result_cache = string(),
             ("buffer", "cache_result_capacity") => self.cache_result_capacity = integer()? as u64,
             ("wal", "wal_dir") => self.wal_dir = string(),
@@ -694,6 +713,14 @@ impl Config {
     pub fn unsealed_max_tables_per_round(&self) -> u64 {
         self.unsealed_max_tables_per_round
     }
+    /// `[buffer] unsealed_max_tail_age` in seconds; `0` disables the age bound.
+    pub fn unsealed_max_tail_age(&self) -> u64 {
+        self.unsealed_max_tail_age
+    }
+    /// `[buffer] recovery_budget` in seconds; `0` means no bound.
+    pub fn recovery_budget(&self) -> u64 {
+        self.recovery_budget
+    }
     /// `[buffer] buffer_manager_size` in bytes.
     /// `[buffer] buffer_manager_size` in bytes.
     ///
@@ -809,6 +836,11 @@ impl Config {
                 "unsealed_max_tables_per_round",
                 self.unsealed_max_tables_per_round.to_string(),
             ),
+            (
+                "unsealed_max_tail_age",
+                format!("{}s", self.unsealed_max_tail_age),
+            ),
+            ("recovery_budget", format!("{}s", self.recovery_budget)),
             ("mem_index_capacity", self.mem_index_capacity.to_string()),
             ("lru_num", self.lru_num.to_string()),
             ("temp_dir", self.temp_dir.clone()),
```

**File**: `rust_engine/crates/cli/src/main.rs` (modified, +72/-5)
```diff
@@ -283,17 +283,70 @@ async fn serve_from_config(path: Option<&str>, maintenance: bool) -> common::Res
         }
         Err(e) => eprintln!("postgres front end disabled: {e}"),
     }
-    let server = server::Server::bind_with_engine(&addr, engine)?;
+    let server = server::Server::bind_with_engine(&addr, engine.clone())?;
     println!("serving on {}", server.local_addr()?);
     // The Thrift front end is awaited **in place**: this future is the main
     // task, so its accept loop and the other two front ends share the workers
-    // without a second entry into the runtime.
-    server.serve().await;
-    // `serve` returns only after SIGINT/SIGTERM stopped the accept loop and the
-    // live connections finished; there is nothing left to serve.
+    // without a second entry into the runtime. `select!` rather than a bare
+    // `.await`: SIGTERM's default disposition kills the process before anything
+    // after the await could run, so the signal has to stop the accept loop for
+    // the shutdown below to be reachable at all.
+    tokio::select! {
+        _ = server.serve() => {}
+        _ = shutdown_signal() => {}
+    }
+    // The embedded host's shutdown, which a server did not have
+    // (`docs/checkpoint.md` §5 item 6). Without it a stopped server's last
+    // writes stay in memory: the next open replays them from the WAL and
+    // rebuilds them into every index, and a table the reclaim round never had to
+    // touch carries the whole session's gap.
+    if engine.has_work_since_checkpoint().await {
+        engine.set_flush_dumps_mem_index(true);
+        if let Err(e) = engine.flush().await {
+            eprintln!("shutdown: final checkpoint failed: {e}");
+        }
+    }
+    // The secondary tails, always: writing one reads no row, and sealing it is
+    // what lets the next open skip a scan of the whole table.
+    engine.dump_secondary_indexes().await;
+    // `WalManager::Cleanup` is the only path that removes a sealed segment, and
+    // normally the background trigger runs it. Stopping is the other moment it
+    // matters: without it the log keeps every segment it ever wrote.
+    if let Err(e) = engine.cleanup().await {
+        eprintln!("shutdown: final cleanup failed: {e}");
+    }
     Ok(())
 }
 
+/// Resolves on SIGINT or SIGTERM, whichever arrives first.
+///
+/// A supervisor stops a server with SIGTERM, and the default disposition ends
+/// the process immediately - which is why the shutdown dump was unreachable.
+/// The handler is installed when this future is first polled, i.e. after the
+/// front ends are bound.
+async fn shutdown_signal() {
+    #[cfg(unix)]
+    {
+        use tokio::signal::unix::{signal, SignalKind};
+        let (Ok(mut term), Ok(mut int)) = (
+            signal(SignalKind::terminate()),
+            signal(SignalKind::interrupt()),
+        ) else {
+            // Without a handler the process keeps the default behaviour, which
+            // is exactly what it did before this function existed.
+            return std::future::pending::<()>().await;
+        };
+        tokio::select! {
+            _ = term.recv() => {}
+            _ = int.recv() => {}
+        }
+    }
+    #[cfg(not(unix))]
+    {
+        let _ = tokio::signal::ctrl_c().await;
+    }
+}
+
 async fn configure_server(
     engine: &Arc<Engine>,
     text: &str,
@@ -385,6 +438,20 @@ async fn configure_server(
             engine.set_unsealed_max_tables_per_round(tables);
         }
     }
+    // `[buffer] unsealed_max_tail_age`: the age bound that caps the gap a
+    // restart has to rebuild (`docs/checkpoint.md` R2). An absent key keeps the
+    // engine's 60 s; `"0s"` disables the trigger for a deployment that would
+    // rather dump on size alone.
+    if let Some(secs) = configured_interval(text, "unsealed_max_tail_age")? {
+        engine.set_unsealed_max_tail_age(secs);
+    }
+    // `[buffer] recovery_budget`: how long the open path may spend filling
+    // index gaps before the query path's exact scan takes over. A server wants
+    // this bounded (R3 of `docs/checkpoint.md`); an absent key keeps 0, which is
+    // the desktop's "pay it once, at open".
+    if let Some(secs) = configured_interval(text, "recovery_budget")? {
+        engine.set_recovery_budget_ms(secs.saturating_mul(1000));
+    }
     if !maintenance {
         engine
             .start_background_tasks(
```

**File**: `rust_engine/crates/executor/src/blocks/engine.rs` (modified, +303/-107)
```diff
@@ -2342,15 +2342,19 @@ impl Engine {
             .load(std::sync::atomic::Ordering::Relaxed)
     }
 
-    /// `only` publishes a single index's chunks for the dump transaction that
-    /// seals it: every record it writes carries that transaction's commit ts.
-    /// The checkpoint passes `None` and mirrors the whole table with the ts the
-    /// last dump recorded.
+    /// Publishes one index's chunks for the dump transaction that sealed it:
+    /// every record it writes carries that transaction's commit ts.
+    ///
+    /// The index is **named**, not optional. A record's ts is the commit of the
+    /// dump that produced it, so a pass that mirrored a whole table would have
+    /// to invent one for records it did not write - the `None` form did exactly
+    /// that and had no caller left. The checkpoint publishes through
+    /// [`Self::dump_index_transaction`], which names its index for this reason.
     pub(crate) async fn publish_index_chunks(
         &self,
         table: &str,
         table_id: u64,
-        only: Option<(&str, u64)>,
+        only: (&str, u64),
     ) -> Result<()> {
         self.publish_index_chunks_inner(table, table_id, only, false)
             .await
@@ -2369,7 +2373,7 @@ impl Engine {
         &self,
         table: &str,
         table_id: u64,
-        only: Option<(&str, u64)>,
+        only: (&str, u64),
     ) -> Result<()> {
         self.publish_index_chunks_inner(table, table_id, only, true)
             .await
@@ -2379,13 +2383,11 @@ impl Engine {
         &self,
         table: &str,
         table_id: u64,
-        only: Option<(&str, u64)>,
+        only: (&str, u64),
         force_rebuild: bool,
     ) -> Result<()> {
         let mut indexes = self.storage.catalog.indexes_of_table(table)?;
-        if let Some((name, _)) = only {
-            indexes.retain(|im| im.name == name);
-        }
+        indexes.retain(|im| im.name == only.0);
         self.publish_index_chunks_of(table, table_id, &indexes, only, force_rebuild)
             .await
     }
@@ -2395,7 +2397,7 @@ impl Engine {
         table: &str,
         table_id: u64,
         indexes: &[catalog::IndexMeta],
-        only: Option<(&str, u64)>,
+        only: (&str, u64),
         force_rebuild: bool,
     ) -> Result<()> {
         let db_id = self.database_id_of(table);
@@ -2445,7 +2447,7 @@ impl Engine {
                     if !im.index_type.eq_ignore_ascii_case("BMP") {
                         continue;
                     }
-                    if only.is_some_and(|(name, _)| name != im.name) {
+                    if only.0 != im.name {
                         continue;
                     }
                     let Some(shared) = entry.sparse.get(&im.id) else {
@@ -2464,7 +2466,7 @@ impl Engine {
             if im.table != table && im.table != self.qualified_table(table) {
                 continue;
             }
-            if only.is_some_and(|(name, _)| name != im.name) {
+            if only.0 != im.name {
                 continue;
             }
             // The list already carries the C++ id; only a hand-written
@@ -2496,19 +2498,6 @@ impl Engine {
                     self.column_types(table).ok()?.get(ci).cloned()
                 })
                 .unwrap_or_default();
-            // The chunk record names the transaction whose dump sealed it
-            // (`SegmentIndexMeta::AddChunkIndexID1`); the port's last `DumpIndex`
-            // for this index is that transaction.
-            let dump_ts = self
-                .storage
-                .catalog
-                .store()
-                .get(&crate::dump_ts_key(&self.qualified_table(table), &im.name))
-                .ok()
-                .flatten()
-                .filter(|v| v.len() >= 8)
-                .map(|v| u64::from_le_bytes(v[..8].try_into().unwrap()))
-                .unwrap_or(0);
             // The chunk records this index already has, by first row id: a
             // re-dump of a block rewrites its own chunk under its own id
             // instead of appending a second one.
@@ -2530,10 +2519,7 @@ impl Engine {
                 // produced it. A segment filled by `COPY` was populated inside
                 // the import transaction (`PopulateIndex`), so its chunks
                 // carry the import's ts; a later explicit dump stamps its own.
-                let chunk_ts = match only {
-                    Some((_, ts)) => ts,
-                    None => dump_ts.max(self.import_ts(table, *segment).unwrap_or(0)),
-                };
+                let chunk_ts = only.1;
                 // A plain `CREATE INDEX` leaves the type empty, which is the
                 // secondary default everywhere else (`is_secondary_kind`).
                 let chunks = if crate::is_secondary_kind(&im.index_type) {
@@ -6878,12 +6864,28 @@ impl Engine {
             .get_table_by_name(&table)?
             .ok_or_else(|| Error::NotFound(format!("table '{table}'")))?;
         let
```

**File**: `rust_engine/crates/executor/src/engine/admin.rs` (modified, +9/-5)
```diff
@@ -480,8 +480,11 @@ impl Engine {
                     let _ = self
                         .build_hnsw_index_of(table, &im.column, Some(im.id))
                         .await;
+                    // `build_hnsw_index_of` above rebuilt **every** segment's
+                    // graph, so this dump covers all of them and the whole
+                    // index may be released (`None` = all).
                     let _ = self.dump_hnsw_index(table, &im.name).await;
-                    self.release_hnsw_memory(table, im.id);
+                    self.release_hnsw_memory(table, im.id, None);
                 } else if im.index_type.eq_ignore_ascii_case("IVF") {
                     let _ = self.write_ivf_index(table, &im.name).await;
                     let key = self.table_key(table);
@@ -513,7 +516,7 @@ impl Engine {
                         continue;
                     }
                     let _ = self
-                        .publish_index_chunks(table, meta.id, Some((im.name.as_str(), compact_ts)))
+                        .publish_index_chunks(table, meta.id, (im.name.as_str(), compact_ts))
                         .await;
                 }
             }
@@ -551,7 +554,7 @@ impl Engine {
             .filter(|im| im.index_type.eq_ignore_ascii_case("SPANN"))
         {
             if let Err(e) = self
-                .publish_index_chunks(&im.table, meta.id, Some((im.name.as_str(), ts)))
+                .publish_index_chunks(&im.table, meta.id, (im.name.as_str(), ts))
                 .await
             {
                 eprintln!("[SPANN] rebuild {} after compaction: {e}", im.name);
@@ -1093,7 +1096,7 @@ impl Engine {
                 continue;
             };
             let _ = self
-                .publish_index_chunks(&im.table, meta.id, Some((im.name.as_str(), ts)))
+                .publish_index_chunks(&im.table, meta.id, (im.name.as_str(), ts))
                 .await;
         }
     }
@@ -1265,7 +1268,7 @@ impl Engine {
                 // from its previous chunk and the uncovered rows are scored
                 // exactly (§9.7).
                 let _ = self
-                    .publish_index_chunks_forced(&im.table, meta.id, Some((im.name.as_str(), ts)))
+                    .publish_index_chunks_forced(&im.table, meta.id, (im.name.as_str(), ts))
                     .await;
             }
             // The counts as they are **after** the publication above: the chunk
@@ -1496,6 +1499,7 @@ impl Engine {
         // filesystem durable before `txn.flush()` raises `synced` (even when
         // `data/` and `wal/` live on separate filesystems).
         storage::wal::WalManager::sync_dir_fs(&self.dir.join("data")).await?;
+        mark("sync_data");
         // The checkpoint's one store flush, at the end as in
         // `NewTxn::Checkpoint` (`kv_store()->Flush()`, `new_txn_impl.cpp:1814`).
         // It covers everything the mirror published - `catalog|seg|…`,
```

**File**: `rust_engine/crates/executor/src/engine/dml.rs` (modified, +82/-35)
```diff
@@ -83,45 +83,59 @@ impl PreparedText {
     }
 }
 
-/// One run's claim on the text index: taken before its documents are tokenised,
-/// released once they are published into the tail.
+/// One run's claim on the text index: taken before its documents are published
+/// into the tail, released once they are in it.
 ///
 /// The seal picks the rows it writes from the tail, and a chunk's `.len` covers
 /// every row of its span. Without this claim, a writer that publishes row 9000
 /// and seals while row 8000 is still being tokenised would write 8000 with
 /// length 0, and the chunk that later publishes 8000 would start before the end
 /// of that one - two chunks over one row.
 ///
-/// `Drop` releases the claim, so a panic in the write path cannot leave the
-/// barrier stuck forever.
-/// Holds a "this run's rows are text-pending" mark for as long as it lives.
+/// **The announce must land, and it used to be best effort.** It was taken with
+/// `try_write`, on the reading that a seal missing the mark "still sees the
+/// rows, just not the early warning" - but the rows are not there yet: the
+/// writer has stamped them into the tail as zero-length documents
+/// (`index_delete_row`) and their postings arrive a statement later. A seal
+/// claimed in that window writes a chunk whose `.len` covers rows it holds no
+/// postings for, and the coverage ledger then counts them as indexed, so the
+/// replay after a restart skips them too. Measured by `index_combination_soak`
+/// as `ix_23: SEARCH MATCH TEXT row150 answered []` with `seg1 span=150
+/// live=100`: fifty committed rows, permanently unsearchable.
 ///
-/// `try_write`, not `write().await`: `Drop` is synchronous, and the mark it
-/// releases is best-effort bookkeeping (a seal that misses it under
-/// contention still sees the rows, just not the early warning). An async
-/// `Drop` does not exist, so the ticket cannot await.
-struct PublishTicket<'a> {
-    index: &'a tokio::sync::RwLock<crate::engine::text_index::TextIndex>,
+/// So the announce awaits the lock. Releasing stays in `Drop` (a panic in the
+/// write path must not leave the barrier up forever), where a contended
+/// `try_write` hands the ticket to a task instead of dropping it: an
+/// unreleased ticket would keep every later seal of this index refused.
+struct PublishTicket {
+    index: SharedTextIndex,
     from_row: u64,
 }
 
-impl<'a> PublishTicket<'a> {
-    fn announce(
-        index: &'a tokio::sync::RwLock<crate::engine::text_index::TextIndex>,
-        from_row: u64,
-    ) -> Self {
-        if let Ok(mut guard) = index.try_write() {
-            guard.announce_publish(from_row);
+impl PublishTicket {
+    async fn announce(index: &SharedTextIndex, from_row: u64) -> Self {
+        index.write().await.announce_publish(from_row);
+        Self {
+            index: Arc::clone(index),
+            from_row,
         }
-        Self { index, from_row }
     }
 }
 
-impl Drop for PublishTicket<'_> {
+impl Drop for PublishTicket {
     fn drop(&mut self) {
         if let Ok(mut guard) = self.index.try_write() {
             guard.finish_publish(self.from_row);
+            return;
         }
+        // The lock is held by a reader or another writer: release the ticket
+        // from a task that can wait for it. Released work is a map entry, so
+        // this is a bounded job with no I/O.
+        let index = Arc::clone(&self.index);
+        let from_row = self.from_row;
+        crate::scheduler::scheduler().spawn_task(async move {
+            index.write().await.finish_publish(from_row);
+        });
     }
 }
 
@@ -394,20 +408,6 @@ impl Engine {
         }
     }
 
-    /// The commit ts of the `COPY` that opened `segment`, if it was imported.
-    pub(crate) fn import_ts(&self, table: &str, segment: u32) -> Option<u64> {
-        let journals = self.ensure_journals(table);
-        let _ = journals;
-        let tables = self.tables.lock().unwrap();
-        let entry = tables.get(&self.table_key(table))?;
-        let (_, _, ts) = entry
-            .imports
-            .as_ref()?
-            .iter()
-            .find(|(id, _, _)| *id == segment)?;
-        Some(*ts)
-    }
-
     /// Records how many rows `segment` held when its `COPY` finished.
     pub(crate) fn note_import_rows(&self, table: &str, segment: u32, rows: u64) {
         self.note_import(table, segment, Some(rows), None);
@@ -1073,6 +1073,9 @@ impl Engine {
                     // C++ `AppendMemIndex`: a segment that reached
                     // `mem_index_capacity` rows is dumped right after the batch.
                     engine.dump_hnsw_over_capacity(&index_table).await;
+                    engine
+                        .dump_sparse_and_multivector_over_capacity(&index_table)
+                        .await;
                     engine.dump_secondary_over_capacity_blocking(&index_table);
                 }
                 // Fold this batch's index growth into the engine-wide to
```

#### Recent Merged Pull Requests:
- **PR #3600** (2026-11-30): rust_engine: don't cut a tie before the exact pass, and mirror the rows a replay put back (@yingfeng)
- **PR #3599** (2026-11-30): Fix Rust multi-field BM25 matching and false index dump conflicts (@yuzhichang)
- **PR #3597** (2026-11-30): rust_engine: bound the Rust engine's query, commit and crash paths: no committed row goes missing, no writer waits on a checkpoint (@yingfeng)
- **PR #3596** (2026-11-29): executor: parallel text-index publish, and a candidate mask for a filter_fulltext conjunct (@yuzhichang)
- **PR #3595** (2026-11-29): rust_engine: map every immutable file once and read it in place; table-level reclaim on resident pages (@yuzhichang)
- **PR #3594** (2026-11-30): Compose decomposed (NFD) input in the RAG tokenizer (@nthuat)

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

## X. Rust multi-field BM25 matching and false index dump conflicts

**RULE**:
When implementing operations in `rust_engine/crates/executor/src/dump_mem_index_ut.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `81817097`: Rust multi-field BM25 matching and false index dump conflicts. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust_engine/crates/executor/src/dump_mem_index_ut.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#[tokio::test]
async fn serial_dumps_of_different_indexes_with_pending_visibility() {
    let scratch = std::path::Path::new(env!("CARGO_MANIFEST_DIR")).join("../../../.scratch");
    tokio::fs::create_dir_all(&scratch).await.unwrap();
    let dir = tempfile::tempdir_in(scratch).unwrap();
    let engine = Engine::open_async(dir.path(), Default::default())
        .await
        .unwrap();
    engine
        .execute("CREATE TABLE docs (a VARCHAR, b VARCHAR);")
        .await
        .unwrap();
    for column in ["a", "b"] {
        engine
            .execute(&format!(
                "CREATE INDEX ft_{column} ON docs ({column}) USING FULLTEXT;"
            ))
            .await
            .unwrap();
    }
    engine
        .execute("INSERT INTO docs VALUES ('alpha', 'bravo');")
        .await
        .unwrap();

    // An earlier unfinished bottom keeps the visibility clock behind both
    // dumps. The second RPC now sees the first dump in its conflict candidates.
    let turn = engine.txn.reserve_commit_ts();
    let earlier = turn.ts();
    engine.txn.register_bottom(earlier);
    drop(turn);
    engine.dump_index_transaction("docs", "ft_a").await.unwrap();
    engine.dump_in
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `81817097` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
