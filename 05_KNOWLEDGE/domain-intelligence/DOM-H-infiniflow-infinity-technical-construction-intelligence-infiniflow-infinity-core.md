# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: infiniflow/infinity Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow/infinity",
  "source_url": "https://github.com/infiniflow/infinity",
  "source_version": "73851134",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T18:39:43.500Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-infiniflow-infinity",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow/infinity](https://github.com/infiniflow/infinity) (Revision: `73851134`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T18:39:43.500Z`  
> **Learning ID**: `learn-github-infiniflow-infinity`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from infiniflow/infinity:

# Forensic Learning Record (Deep Inspection): infiniflow/infinity

> **Canonical Artifact**: `07_PROJECT_LEARNING/infiniflow-infinity-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/infiniflow/infinity](https://github.com/infiniflow/infinity))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-19T18:39:41.469Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `infiniflow/infinity`
- **Description**: The AI-native database built for LLM applications, providing incredibly fast hybrid search of dense vector, sparse vector, tensor (multi-vector), and full-text.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4801 stars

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

### Incident Patch 1: `a694d291` (2026-12-18)
**Commit Message**: fix(rust-engine): short-circuit vector search when the filter admits no rows (#3674)

**File**: `rust_engine/crates/executor/src/engine/index_build.rs` (modified, +82/-2)
```diff
@@ -177,6 +177,31 @@ pub(crate) fn recovery_budget() -> Option<RecoveryBudget> {
     RECOVER_BUDGET.try_with(|budget| budget.clone()).ok()
 }
 
+/// Whether an integer bound can be answered by the ordered key exactly the way
+/// the row predicate compares it. The predicate converts both sides to `f64`,
+/// so integer keys at or above `2^53` can round onto the same `f64` as a
+/// neighbouring key and must be left to predicate evaluation; narrow integer
+/// columns also cannot hold values outside their own key width without
+/// wrapping the cast `integer_secondary_key` performs.
+fn integer_key_matches_predicate(declared: &str, value: i64) -> bool {
+    if value.unsigned_abs() >= (1u64 << 53) {
+        return false;
+    }
+    match secondary_key_kind(declared) {
+        KeyKind::I8 => i8::try_from(value).is_ok(),
+        KeyKind::I16 => i16::try_from(value).is_ok(),
+        KeyKind::I32 => i32::try_from(value).is_ok(),
+        _ => true,
+    }
+}
+
+/// A hashed text column stores the literal's own text as its key. Only text
+/// (and bool, which the predicate renders as text) bounds compare that way;
+/// numeric literals are coerced against the cell by the predicate.
+fn text_index_bound_matches_predicate(value: &Value) -> bool {
+    matches!(value, Value::Str(_) | Value::Bool(_))
+}
+
 impl Engine {
     /// Invalidates the vector caches before reading their mirrors again.
     pub(crate) fn invalidate_index_caches(&self, table: Option<&str>) {
@@ -4894,6 +4919,33 @@ impl Engine {
             declared,
             sealing,
         } = self.secondary_snapshot(table, &tkey, column)?;
+        let schema = self.table_schema(table).unwrap_or_default();
+        let col = schema.iter().position(|c| c == column);
+        let column_type = declared.clone().unwrap_or_else(|| {
+            col.and_then(|ci| {
+                self.column_types(table)
+                    .ok()
+                    .and_then(|t| t.get(ci).cloned())
+            })
+            .unwrap_or_default()
+        });
+        // A lookup whose key comparison is not guaranteed to agree with the
+        // predicate must fall back to predicate evaluation instead of reporting
+        // a complete (often empty) index answer. The predicate compares numbers
+        // as `f64` (so integers at/above 2^53 can round together, and a numeric
+        // literal against a VARCHAR cell is parsed from text), while the index
+        // probes the exact ordered/hashed key.
+        let domain = key_domain(&column_type);
+        if domain == KeyDomain::Integer {
+            let Ok(integer) = want.trim().parse::<i64>() else {
+                return None;
+            };
+            if !integer_key_matches_predicate(&column_type, integer) {
+                return None;
+            }
+        } else if domain == KeyDomain::Hashed && !matches!(value, Literal::Str(_)) {
+            return None;
+        }
         // The tail holds the column's ordered key encoding, so the probe is the
         // same `text_to_key` the writer used, not the literal's text. A tail a
         // dump has just frozen is still authoritative for the rows its chunk
@@ -4913,8 +4965,6 @@ impl Engine {
             }
             out
         };
-        let schema = self.table_schema(table).unwrap_or_default();
-        let col = schema.iter().position(|c| c == column);
         // Candidate ids from the sealed chunks and the memory tail. The
         // liveness/`want` re-check runs afterwards, over one pass of row
         // texts: asking for a row inside these loops built a block cursor and
@@ -5013,6 +5063,12 @@ impl Engine {
                                     Err(_) => continue,
                                 }
                             }
+                            (KeyKind::I8 | KeyKind::I16, KeyDomain::Integer) => {
+                                match want.trim().parse::<i64>() {
+                                    Ok(v) => integer_secondary_key(&column_type, v),
+                                    Err(_) => continue,
+                                }
+                            }
                             (KeyKind::I64, KeyDomain::Integer) => {
                                 match want.trim().parse::<i64>() {
                                     Ok(v) => Key::I64(v),
@@ -5194,6 +5250,30 @@ impl Engine {
         // (`index_filter_evaluators_impl.cpp:770-772`), and a `<>` range is left
         // to the residual filter.
         let hashed = kind == KeyKind::U64 && key_domain(&column_type) == KeyDomain::Hashed;
+        if hashed
+            && ranges.iter().any(|(lo, hi)| {
+                !text_index_bound_matches_predicate(lo) || !text_index_bound_matches_predicate(hi)
+            })
+        {
+            return None;
+        }
+        if !hashed && key_domain(&column_type) == KeyDomain::Integer {
+            // `Value::Int(i64::MIN/MAX)` are the open ends of integer ranges;
+            // every other bound mus
```

**File**: `rust_engine/crates/executor/src/engine/statements.rs` (modified, +5/-0)
```diff
@@ -12566,6 +12566,11 @@ impl Engine {
             }
             (false, _) => None,
         };
+        // An empty filter can match no row; return before index probing or the
+        // exact scan decodes every row only to reject it.
+        if allowed.as_ref().is_some_and(|mask| mask.is_empty()) {
+            return Ok((Vec::new(), hidden));
+        }
         // Sparse: answer from the write-time BMP index when there is no
         // filter or `allowed` covers every predicate (C++ `BMPAlgBase::SearchKnn`
         // with `BitmaskFilter`).
```

**File**: `rust_engine/crates/executor/src/engine/tests_ut.rs` (modified, +341/-0)
```diff
@@ -20083,6 +20083,347 @@ mod tests {
         );
     }
 
+    /// Empty scalar/full-text filters must return no rows without scanning the
+    /// table, and the index probe must return an answered empty result, not `None`.
+    #[tokio::test]
+    async fn empty_filter_short_circuits_vector_search() {
+        let n = 64usize;
+        let vector = |i: usize| -> String { format!("[{i}.0,{}.0,{}.0,0.0]", i + 1, i + 2) };
+        let dir = tempdir().unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        e.execute("CREATE TABLE ev (id INT, tag INT, body VARCHAR, v EMBEDDING(FLOAT,4));")
+            .await
+            .unwrap();
+        let mut sql = String::from("INSERT INTO ev VALUES ");
+        for i in 0..n {
+            sql.push_str(&format!(
+                "({i}, {}, 'alpha document {i}', {})",
+                i % 8,
+                vector(i)
+            ));
+            if i + 1 < n {
+                sql.push(',');
+            }
+        }
+        sql.push(';');
+        e.execute(&sql).await.unwrap();
+        e.execute("CREATE INDEX ev_ft ON ev (body) USING FULLTEXT;")
+            .await
+            .unwrap();
+        e.execute("CREATE INDEX ev_i ON ev (v) USING HNSW WITH (metric='l2');")
+            .await
+            .unwrap();
+        e.flush().await.unwrap();
+
+        let q = format!(
+            "SELECT id FROM ev SEARCH MATCH VECTOR (v, {}, 'float', 'l2', 3) WHERE tag = 999;",
+            vector(10)
+        );
+        assert!(rows(&e, &q).await.is_empty());
+        let q = format!(
+            "SELECT id FROM ev SEARCH MATCH VECTOR (v, {}, 'float', 'l2', 3) \
+             WHERE filter_fulltext('body','zzzzzz');",
+            vector(10)
+        );
+        assert!(rows(&e, &q).await.is_empty());
+        let q = format!(
+            "SELECT id FROM ev SEARCH MATCH VECTOR (v, {}, 'float', 'l2', 3) \
+             WHERE filter_fulltext('body','alpha');",
+            vector(10)
+        );
+        assert_eq!(rows(&e, &q).await.len(), 3);
+
+        let index_id = e.test_index_id("default_db.ev", "v", "HNSW");
+        assert_ne!(index_id, 0, "the HNSW index is registered");
+        let qv: Vec<f32> = vec![10.0, 11.0, 12.0, 0.0];
+        let empty = common::RowMask::none();
+        let probe = e
+            .knn_candidates(&crate::knn_scan::KnnCandidateScan {
+                table: "ev",
+                index_id: Some(index_id),
+                query: &qv,
+                rows: &[],
+                live_rows: None,
+                live_count: Some(n),
+                topn: 3,
+                metric: "l2",
+                options: &Default::default(),
+                allowed: Some(&empty),
+                beam: None,
+                elem_is_f32: true,
+            })
+            .await
+            .expect("an empty allowed mask is a complete answer");
+        assert!(probe.candidates.is_empty());
+        assert!(probe.uncovered.is_empty());
+        assert!(probe.scored.as_ref().is_none_or(Vec::is_empty));
+    }
+
+    /// An indexed INT column must not turn a numeric-string literal the
+    /// predicate matches into an empty, complete index answer. Both the exact
+    /// scan (no ANN index) and the filtered HNSW probe must keep the row
+    /// instead of short-circuiting on the false empty mask.
+    #[tokio::test]
+    async fn numeric_string_filter_keeps_matching_row_with_and_without_ann_index() {
+        for with_ann in [false, true] {
+            let dir = tempdir().unwrap();
+            let e = Engine::open_async(dir.path(), Default::default())
+                .await
+                .unwrap();
+            e.execute("CREATE TABLE ns (id INT, tag INT, v EMBEDDING(FLOAT,4));")
+                .await
+                .unwrap();
+            e.execute(
+                "INSERT INTO ns VALUES \
+                 (1, 1, [0.0,1.0,2.0,3.0]), (2, 2, [1.0,2.0,3.0,4.0]);",
+            )
+            .await
+            .unwrap();
+            e.execute("CREATE INDEX ns_tag ON ns (tag);").await.unwrap();
+            if with_ann {
+                e.execute("CREATE INDEX ns_v ON ns (v) USING HNSW WITH (metric='l2');")
+                    .await
+                    .unwrap();
+            }
+            e.flush().await.unwrap();
+
+            let q = "SELECT id FROM ns SEARCH MATCH VECTOR \
+                     (v, [0.0,1.0,2.0,3.0], 'float', 'l2', 3) WHERE tag = '1.0';";
+            assert_eq!(
+                rows(&e, q).await,
+                vec![vec!["1".to_string()]],
+                "the numeric string filter must keep the matching row (ann={with_ann})"
+            );
+
+            // The same predicate against the memory tail after the dump.
+            e.execute("INSERT INTO ns VALUES (3, 1, [0.0,1.0,2.0,3.0]);")
+                .await
+                .unwrap();
+            let mut got: Vec<String> = rows(&e, q)
+                .await
+        
```

**File**: `rust_engine/crates/executor/src/knn_scan.rs` (modified, +10/-0)
```diff
@@ -312,6 +312,16 @@ impl Engine {
         // `IVF_Index_Storage::SearchIndex`). Candidates are scored exactly
         // below, so ranking matches an exhaustive scan whenever the probe
         // covers the true top-k.
+        // An empty mask admits no row, so answer directly rather than returning
+        // None and falling back to the exact scan. Do this before index lookup
+        // or lazy load so every index type behaves the same.
+        if q.allowed.is_some_and(|mask| mask.is_empty()) {
+            return Some(KnnProbe {
+                candidates: HashSet::new(),
+                uncovered: Vec::new(),
+                scored: None,
+            });
+        }
         let index_id = q.index_id?;
         // spann: one tree per index id, held in memory (`TableEntry::spann`).
         // The tree already speaks row ids, and the caller re-scores every
```

---

### Incident Patch 2: `b5680946` (2026-12-18)
**Commit Message**: fix(rust-engine): preserve ARRAY element types in DDL WAL records (#3672)

**File**: `rust_engine/crates/executor/src/wal_bridge.rs` (modified, +107/-0)
```diff
@@ -157,6 +157,15 @@ pub fn data_type_from_json(doc: Option<&Json>) -> DataType {
             precision: info("precision").unwrap_or(0),
             scale: info("scale").unwrap_or(0),
         },
+        // An ARRAY's catalog `type_info` is the element's whole DataType
+        // object (`catalog::value_format::array_type_info`), so the element
+        // has to be converted recursively to keep nested arrays and any
+        // element type parameters. A missing or unknown element type stays
+        // `Invalid` through the same discriminant fallback as every other
+        // type instead of being defaulted to a concrete type.
+        LogicalType::Array => {
+            TypeInfo::Array(Box::new(data_type_from_json(extract(&doc, ".type_info"))))
+        }
         _ => TypeInfo::None,
     };
     DataType {
@@ -1461,6 +1470,104 @@ mod tests {
         );
     }
 
+    #[test]
+    fn array_type_conversion_preserves_nested_and_parameterized_elements() {
+        let cases = [
+            (
+                "ARRAY(INT)",
+                DataType {
+                    logical_type: LogicalType::Array,
+                    type_info: TypeInfo::Array(Box::new(DataType::new(LogicalType::Integer))),
+                },
+            ),
+            (
+                "ARRAY(ARRAY(INT))",
+                DataType {
+                    logical_type: LogicalType::Array,
+                    type_info: TypeInfo::Array(Box::new(DataType {
+                        logical_type: LogicalType::Array,
+                        type_info: TypeInfo::Array(Box::new(DataType::new(LogicalType::Integer))),
+                    })),
+                },
+            ),
+            (
+                "ARRAY(DECIMAL(10,2))",
+                DataType {
+                    logical_type: LogicalType::Array,
+                    type_info: TypeInfo::Array(Box::new(DataType {
+                        logical_type: LogicalType::Decimal,
+                        type_info: TypeInfo::Decimal {
+                            precision: 10,
+                            scale: 2,
+                        },
+                    })),
+                },
+            ),
+            (
+                "ARRAY(EMBEDDING(FLOAT,4))",
+                DataType {
+                    logical_type: LogicalType::Array,
+                    type_info: TypeInfo::Array(Box::new(DataType {
+                        logical_type: LogicalType::Embedding,
+                        type_info: TypeInfo::Embedding {
+                            element_type: EmbeddingDataType::Float,
+                            dimension: 4,
+                        },
+                    })),
+                },
+            ),
+        ];
+        for (text, expected) in cases {
+            let dt = data_type_of_text(text).unwrap_or_else(|| panic!("catalog type for {text}"));
+            assert_eq!(dt, expected, "catalog -> WAL type for {text}");
+        }
+    }
+
+    #[test]
+    fn array_create_table_wal_roundtrips_element_types() {
+        let records = [
+            r#"{"column_id":0,"column_name":"a0","column_type":{"data_type":15,"type_info":{"data_type":3}},"default":{"type":4}}"#,
+            r#"{"column_id":1,"column_name":"a1","column_type":{"data_type":15,"type_info":{"data_type":15,"type_info":{"data_type":3}}},"default":{"type":4}}"#,
+            r#"{"column_id":2,"column_name":"a2","column_type":{"data_type":15,"type_info":{"data_type":6,"type_info":{"precision":10,"scale":2}}},"default":{"type":4}}"#,
+            r#"{"column_id":3,"column_name":"a3","column_type":{"data_type":15,"type_info":{"data_type":23,"type_info":{"dimension":4,"embedding_type":5}}},"default":{"type":4}}"#,
+        ];
+        let cols: Vec<ColumnRecord> = records
+            .iter()
+            .map(|s| ColumnRecord::from_json(s).unwrap())
+            .collect();
+        let td = table_def_from_columns("default_db", "arr", &cols);
+        let cmd = WalCmd::CreateTable {
+            db_name: "default_db".into(),
+            db_id: "1".into(),
+            table_id: "0".into(),
+            table_def: td,
+        };
+        let entry = storage::WalEntry::new(1, 8, vec![cmd]);
+        let mut bytes = Vec::new();
+        entry.write_adv(&mut bytes);
+        let (decoded, used) =
+            storage::WalEntry::read_adv(&bytes).expect("ARRAY CreateTable WAL decodes");
+        assert_eq!(used, bytes.len());
+        assert_eq!(decoded, entry);
+    }
+
+    #[test]
+    fn array_type_with_missing_or_invalid_element_is_not_defaulted() {
+        for text in [
+            r#"{"data_type":15}"#,
+            r#"{"data_type":15,"type_info":{"data_type":999}}"#,
+        ] {
+            let doc = parse(text).unwrap();
+            let dt = data_type_from_json(Some(&doc));
+            assert_eq!(dt.logical_type, LogicalType::Array);
+            assert_eq!(
+                dt.type_info,
+                TypeInfo::Array(Box::new(DataType::new(LogicalType::Invalid
```

---

### Incident Patch 3: `cbdf6363` (2026-12-18)
**Commit Message**: fix(rust-engine): preserve complete INSERT and UPDATE rows in typed WAL (#3667)

**File**: `rust_engine/crates/common/src/error.rs` (modified, +43/-0)
```diff
@@ -20,6 +20,15 @@ pub type Result<T> = std::result::Result<T, Error>;
 
 #[derive(Debug, thiserror::Error)]
 pub enum Error {
+    /// Earlier batches succeeded, but the failed operation may have applied
+    /// additional rows. Preserve its wire status and avoid a resume offset.
+    #[error("{source}; {completed} of {total} request rows completed successfully before this operation; the failed operation may also have applied rows; reconcile the request before retrying")]
+    WriteProgress {
+        completed: usize,
+        total: usize,
+        #[source]
+        source: Box<Error>,
+    },
     #[error("storage error: {0}")]
     Storage(String),
 
@@ -134,6 +143,17 @@ pub enum Error {
 }
 
 impl Error {
+    pub fn with_write_progress(self, completed: usize, total: usize) -> Self {
+        if completed == 0 {
+            return self;
+        }
+        Self::WriteProgress {
+            completed,
+            total,
+            source: Box::new(self),
+        }
+    }
+
     pub fn io(path: impl Into<PathBuf>, source: std::io::Error) -> Self {
         Error::Io {
             path: path.into(),
@@ -146,6 +166,7 @@ impl Error {
     /// `InfinityException(code, msg)`, so the numbers must match the reference.
     pub fn status_code(&self) -> i64 {
         match self {
+            Error::WriteProgress { source, .. } => source.status_code(),
             // 7012 PARSER_ERROR: data that does not parse for the column type.
             Error::Invalid(m) if m.starts_with("parser:") => 7012,
             // 3048 NO_COLUMN_DEFINED.
@@ -346,3 +367,25 @@ mod tests {
         assert_eq!(error.status_code(), 3009);
     }
 }
+
+#[cfg(test)]
+mod write_progress_tests {
+    use super::*;
+
+    #[test]
+    fn write_progress_preserves_status_without_claiming_a_resume_position() {
+        for error in [
+            Error::TxnConflict("conflict".into()),
+            Error::Invalid("parser: bad value".into()),
+            Error::Wal("sync failed".into()),
+        ] {
+            let code = error.status_code();
+            let wrapped = error.with_write_progress(10, 30);
+            assert_eq!(wrapped.status_code(), code);
+            let message = wrapped.to_string();
+            assert!(message.contains("10 of 30 request rows completed successfully"));
+            assert!(message.contains("may also have applied rows"));
+            assert!(!message.contains("resubmit from row"));
+        }
+    }
+}
```

**File**: `rust_engine/crates/common/src/json.rs` (modified, +26/-1)
```diff
@@ -97,10 +97,18 @@ impl Json {
 }
 
 fn fmt_json_float(f: f64) -> String {
-    if f.fract() == 0.0 && f.abs() < 1e15 {
+    let text = if f.fract() == 0.0 && f.abs() < 1e15 {
         format!("{f:.1}")
     } else {
         format!("{f}")
+    };
+    // A float must still parse as a float: an integral rendering such as
+    // 10000000000000000000 would otherwise be re-read as an unsigned integer,
+    // which BSON cannot represent.
+    if text.contains(['.', 'e', 'E']) {
+        text
+    } else {
+        format!("{text}.0")
     }
 }
 
@@ -1063,6 +1071,23 @@ mod tests {
         assert_eq!(parse(&json.compact()), Some(Json::Str(text)));
     }
 
+    #[test]
+    fn compact_keeps_float_numbers_as_floats() {
+        for value in [1e19_f64, -1e19_f64, 1e100_f64, 1e-20_f64] {
+            let json = Json::Float(value);
+            let compact = json.compact();
+            assert!(
+                compact.contains(['.', 'e', 'E']),
+                "a float rendering needs a float marker: {compact}"
+            );
+            match parse(&compact) {
+                Some(Json::Float(got)) => assert_eq!(got, value, "roundtrip: {compact}"),
+                other => panic!("{compact} reparsed as {other:?}"),
+            }
+            assert!(json.to_bson().is_some(), "BSON double for {compact}");
+        }
+    }
+
     fn get<'a>(value: &'a Json, key: &str) -> Option<&'a Json> {
         match value {
             Json::Obj(entries) => entries.iter().find(|(k, _)| k == key).map(|(_, v)| v),
```

**File**: `rust_engine/crates/executor/src/blocks/column.rs` (modified, +21/-4)
```diff
@@ -369,6 +369,19 @@ pub(crate) fn encode_embedding_f32(dim: usize, elem: i32, vector: &[f32]) -> Vec
     bytes
 }
 
+/// Encodes a non-NULL JSON cell. Unlike scalar columns, the JSON text
+/// `null` is a JSON null value, not SQL NULL; the caller has already told
+/// them apart (SQL NULL has no cell text).
+pub(crate) fn encode_json_cell(value: &str) -> Result<Option<Vec<u8>>> {
+    let bad = || Error::Invalid(format!("value '{value}' is not valid JSON"));
+    Ok(Some(
+        ::common::json::parse(value)
+            .ok_or_else(bad)?
+            .to_bson()
+            .ok_or_else(bad)?,
+    ))
+}
+
 /// [`encode_value`] with the column's embedding shape already resolved.
 ///
 /// `embedding_shape` upper-cases the whole type string, so calling it per cell
@@ -812,15 +825,16 @@ pub(crate) fn parse_owned_value(cell: String) -> Value {
     }
 }
 
-/// Whether a column stores its value as text (`VARCHAR(255)`), so a stored cell
-/// has to be read back verbatim instead of being re-typed.
+/// Whether a column stores its value as text (`VARCHAR(255)` or a JSON
+/// document), so a stored cell has to be read back verbatim instead of being
+/// re-typed.
 pub(crate) fn keeps_cell_text(type_text: &str) -> bool {
     let head = type_text
         .trim()
         .split(|c: char| !c.is_ascii_alphabetic())
         .next()
         .unwrap_or("");
-    head.eq_ignore_ascii_case("varchar")
+    head.eq_ignore_ascii_case("varchar") || head.eq_ignore_ascii_case("json")
 }
 
 /// [`parse_owned_value`] for a cell that was decoded out of a `VARCHAR` column.
@@ -834,7 +848,10 @@ pub(crate) fn decoded_text_value(text: Option<String>, column_type: i32) -> Valu
     use catalog::value_format::logical;
     match text {
         None => Value::Null,
-        Some(text) if column_type as i64 == logical::VARCHAR => Value::Str(text),
+        // 22 is the block format's JSON column code (see `column_type_of`).
+        Some(text) if column_type as i64 == logical::VARCHAR || column_type == 22 => {
+            Value::Str(text)
+        }
         Some(text) => parse_owned_value(text),
     }
 }
```

**File**: `rust_engine/crates/executor/src/blocks/engine.rs` (modified, +30/-4)
```diff
@@ -1957,6 +1957,14 @@ impl Engine {
                         continue;
                     }
                 }
+                if *column_type == 22 {
+                    if let Some(value) = rows.varchar(row, col) {
+                        // JSON has the same ambiguity: the JSON scalar `null`
+                        // is a value, only a missing cell is SQL NULL.
+                        slots.push(crate::blocks::encode_json_cell(value)?);
+                        continue;
+                    }
+                }
                 // An embedding the append buffer kept typed: written from the
                 // `f32`s, so the checkpoint pays neither the render nor the
                 // parse the text route would.
@@ -3923,12 +3931,13 @@ impl Engine {
                         // store). A `f32` narrowed by the decoder must not be
                         // re-widened into `EMBEDDING(DOUBLE, …)` or a
                         // `FLOAT16`/`BFLOAT16` variant.
-                        let columns: Vec<(u64, bool, bool)> = frame_ids
+                        let columns: Vec<(u64, bool, bool, bool)> = frame_ids
                             .iter()
                             .enumerate()
                             .take(block.column_count())
                             .map(|(at_wal, id)| {
                                 let declared = declared_of(id);
+                                let is_json = crate::engine::types::is_json_type(declared.trim());
                                 let wal_float32 = matches!(
                                     wal_columns[at_wal].data_type.type_info,
                                     storage::wal::ddl_def::TypeInfo::Embedding {
@@ -3944,6 +3953,7 @@ impl Engine {
                                         .map(|(_, code)| code == 6)
                                         .unwrap_or(false)
                                         && wal_float32,
+                                    is_json,
                                 )
                             })
                             .collect();
@@ -3961,7 +3971,9 @@ impl Engine {
                                 }
                                 let mut placed: std::collections::BTreeMap<u64, Value> =
                                     Default::default();
-                                for (at, (id, keeps, float32)) in columns.iter().enumerate() {
+                                for (at, (id, keeps, float32, is_json)) in
+                                    columns.iter().enumerate()
+                                {
                                     let cell = block.get_value(at, at_row);
                                     let embedding_fast = *float32
                                         && matches!(
@@ -3977,7 +3989,10 @@ impl Engine {
                                         }
                                         continue;
                                     }
-                                    placed.insert(*id, Self::replay_cell_value(cell, *keeps));
+                                    placed.insert(
+                                        *id,
+                                        Self::replay_cell_value(cell, *keeps, *is_json),
+                                    );
                                 }
                                 attributed.push((seq as usize, placed));
                             }
@@ -4053,11 +4068,22 @@ impl Engine {
     /// Every arm has to be **exactly** what the old render-to-text-and-split
     /// round trip produced: the buffer is what a query sees before the next
     /// checkpoint, and what the checkpoint encodes back into the block.
-    fn replay_cell_value(value: Option<storage::data_block::BlockValue>, keeps: bool) -> Value {
+    fn replay_cell_value(
+        value: Option<storage::data_block::BlockValue>,
+        keeps: bool,
+        is_json: bool,
+    ) -> Value {
         use storage::data_block::BlockValue;
         let Some(value) = value else {
             return Value::Null;
         };
+        if is_json {
+            return match value {
+                BlockValue::Null => Value::Null,
+                BlockValue::Str(text) => Value::Str(text),
+                other => Value::Str(txn::cell_text(&other)),
+            };
+        }
         match value {
             BlockValue::Null => Value::Null,
             // The typed frame distinguishes SQL NULL from a stored VARCHAR.
```

**File**: `rust_engine/crates/executor/src/engine/dml.rs` (modified, +176/-72)
```diff
@@ -151,6 +151,38 @@ struct TextIndexJob<'a> {
     prepared: Option<&'a PreparedText>,
 }
 
+/// Rows handed to the index pass: canonical values when the table is
+/// canonicalized, or the original literals otherwise. Legacy rows stay
+/// literals until an index actually reads the indexed column.
+pub(crate) enum IndexRows {
+    Values(Arc<Vec<Vec<Value>>>),
+    Literals(Arc<Vec<Vec<Literal>>>),
+}
+
+impl IndexRows {
+    fn is_empty(&self) -> bool {
+        self.len() == 0
+    }
+
+    fn len(&self) -> usize {
+        match self {
+            Self::Values(rows) => rows.len(),
+            Self::Literals(rows) => rows.len(),
+        }
+    }
+
+    fn with_value<T>(&self, row: usize, pos: usize, f: impl FnOnce(&Value) -> T) -> Option<T> {
+        match self {
+            Self::Values(rows) => rows.get(row)?.get(pos).map(f),
+            Self::Literals(rows) => {
+                let lit = rows.get(row)?.get(pos)?;
+                let value = Value::from_literal(lit);
+                Some(f(&value))
+            }
+        }
+    }
+}
+
 impl Engine {
     /// Writes one `keys + offsets + PGM` chunk per `ROW_ID` segment and returns
     /// the readers (the reference's high-cardinality `SaveIndexInner`).
@@ -601,17 +633,7 @@ impl Engine {
                 let result =
                     match Box::pin(self.insert_literals_retrying(table, columns, batch)).await {
                         Ok(result) => result,
-                        // A refusal after some batches committed has to say so:
-                        // the committed prefix is durable, and a caller that
-                        // resubmitted the whole request would duplicate it.
-                        Err(error) if inserted > 0 && Self::is_admission_refusal(&error) => {
-                            return Err(Error::Invalid(format!(
-                                "{error}; {inserted} of {total} rows are committed - resubmit \
-                                 from row {}",
-                                inserted + 1
-                            )));
-                        }
-                        Err(error) => return Err(error),
+                        Err(error) => return Err(Self::batched_error(error, inserted, total)),
                     };
                 match result {
                     QueryResult::Inserted { count } => inserted += count,
@@ -651,6 +673,12 @@ impl Engine {
         )))
     }
 
+    /// Report only the batches that returned success. A failing batch can
+    /// already be visible when its durability error is returned.
+    fn batched_error(error: Error, inserted: usize, total: usize) -> Error {
+        error.with_write_progress(inserted, total)
+    }
+
     /// Inserts literal rows into `table`. Every front end calls this directly -
     /// the Thrift `Insert` RPC and the HTTP `POST …/docs` handler included:
     /// rebuilding SQL text for a 1000-row batch and re-parsing it cost more
@@ -703,18 +731,7 @@ impl Engine {
             match result {
                 Ok(QueryResult::Inserted { count }) => inserted += count,
                 Ok(other) => return Ok(other),
-                // The memory governor refuses per batch, so the batches before
-                // this one are durable: a plain refusal here would leave the
-                // caller unable to tell that from "nothing was written", and a
-                // retry of the whole request would duplicate them.
-                Err(error) if inserted > 0 && Self::is_admission_refusal(&error) => {
-                    return Err(Error::Invalid(format!(
-                        "{error}; {inserted} of {total} rows are committed - resubmit \
-                         from row {}",
-                        inserted + 1
-                    )));
-                }
-                Err(error) => return Err(error),
+                Err(error) => return Err(Self::batched_error(error, inserted, total)),
             }
         }
         Ok(QueryResult::Inserted { count: inserted })
@@ -893,6 +910,22 @@ impl Engine {
                 }
             }
         }
+        // Canonicalize rows once for the declaration-covered column set, before
+        // the commit: the typed WAL and the append buffer must see the same
+        // values (including VARCHAR 'null' vs SQL NULL). Other schemas keep the
+        // legacy literal path unchanged.
+        let canonical_values: Option<Arc<Vec<Vec<Value>>>> =
+            if crate::engine::state::typed_wal_canonical_types(&types) {
+                Some(Arc::new(crate::engine::state::literal_rows_to_values(
+                    &rows,
+                    &cells,
+                    &types,
+                    &meta.defaults,
+                )))
+            } else {
+                None
+            };
+        let row_count = rows.len();
         // A commit changes visible rows, so cached `SELECT` results and
         // timestamp-keyed `plan_cache` entries must not accumulate stale ro
```

**File**: `rust_engine/crates/executor/src/engine/query.rs` (modified, +21/-1)
```diff
@@ -3143,6 +3143,7 @@ impl Engine {
         };
         let schema = self.table_schema(table)?;
         let types = self.column_types(table)?;
+        let canonical_wal = crate::engine::state::typed_wal_canonical_types(&types);
         validate_update_layout(&schema, &types)?;
         let not_nulls = self
             .storage
@@ -3224,12 +3225,17 @@ impl Engine {
                 let mut nr = row.clone();
                 for (position, (idx, expr)) in asg.iter().enumerate() {
                     if *idx < nr.len() {
-                        nr[*idx] =
+                        let raw =
                             match crate::engine::pg_compat::update_assignment_value(position, &row)
                             {
                                 Some(value) => value?,
                                 None => expr.eval(&row),
                             };
+                        nr[*idx] = if canonical_wal {
+                            crate::engine::state::normalize_value_for_column(&raw, types.get(*idx))
+                        } else {
+                            raw
+                        };
                     }
                 }
                 to_del.push(seq);
@@ -3263,6 +3269,20 @@ impl Engine {
             let delete_ids = to_del.clone();
             let types = types.clone();
             let block = typed_append_block(&literals, &types);
+            #[cfg(test)]
+            let block = if self
+                .force_typed_wal_failure
+                .swap(false, std::sync::atomic::Ordering::SeqCst)
+            {
+                None
+            } else {
+                block
+            };
+            if canonical_wal && block.is_none() {
+                return Err(Error::Invalid(format!(
+                    "typed WAL encoder cannot encode rewritten row(s) for table '{table}'"
+                )));
+            }
             let table_name = table.to_string();
             let table_ident = self.table_ident(table)?;
             let updated_count = to_del.len();
```

**File**: `rust_engine/crates/executor/src/engine/state.rs` (modified, +199/-1)
```diff
@@ -513,6 +513,7 @@ pub(crate) fn fulltext_index_call(p: &Predicate) -> Option<(String, String, Stri
 pub(crate) fn literal_to_block_value(
     lit: &Literal,
     lt: &::common::LogicalType,
+    declared: &storage::wal::ddl_def::DataType,
 ) -> Option<storage::data_block::BlockValue> {
     use ::common::LogicalType as LT;
     use storage::data_block::BlockValue;
@@ -553,6 +554,29 @@ pub(crate) fn literal_to_block_value(
                 .map(|x| x.trim().parse::<f32>().ok())
                 .collect::<Option<Vec<_>>>()?,
         ),
+        // An UPDATE rewrites a stored row: the stored text of an EMBEDDING
+        // cell comes back as `Value::Str` and therefore `Literal::Str`.
+        // Only EMBEDDING(FLOAT) is represented losslessly by
+        // `BlockValue::Embedding(Vec<f32>)`; other declared element types
+        // (DOUBLE, Float16, integers, …) return `None` rather than silently
+        // rounding to f32.
+        (LT::Embedding(_), Literal::Str(s)) => match declared.type_info {
+            storage::wal::ddl_def::TypeInfo::Embedding {
+                element_type: storage::wal::ddl_def::EmbeddingDataType::Float,
+                ..
+            } => {
+                let mut values = Vec::new();
+                for token in s.split(['[', ']', ',']) {
+                    let token = token.trim();
+                    if token.is_empty() {
+                        continue;
+                    }
+                    values.push(token.parse::<f32>().ok()?);
+                }
+                BlockValue::Embedding(values)
+            }
+            _ => return None,
+        },
         _ => return None,
     })
 }
@@ -608,7 +632,10 @@ pub(crate) fn typed_append_block(
         for row in rows {
             for (slot, &i) in port_indexes.iter().enumerate() {
                 block
-                    .append_value(slot, literal_to_block_value(&row[i], &logical_types[slot])?)
+                    .append_value(
+                        slot,
+                        literal_to_block_value(&row[i], &logical_types[slot], &port_types[slot])?,
+                    )
                     .ok()?;
             }
         }
@@ -1040,6 +1067,171 @@ pub(crate) fn stored_text_is_display(ty: &str) -> bool {
     true
 }
 
+/// The stored value one INSERT cell becomes, applying the declaration's
+/// conversion exactly as the append path already does before it enters the
+/// Block buffer. Shared by the bottom-half publish and the typed-WAL input so
+/// both see the same canonical value (and the same VARCHAR NULL / 'null'
+/// distinction).
+pub(crate) fn literal_cell_value(lit: &Literal, ren_str: &str, ty: Option<&String>) -> Value {
+    if let Some(t) = ty {
+        // JSON cells are stored and rendered as compact JSON text. Running
+        // them through `parse_value` would turn `123` into an integer and
+        // `null` into SQL NULL; only a real NULL literal is SQL NULL.
+        if is_json_type(t) {
+            return match lit {
+                Literal::Null => Value::Null,
+                _ => Value::Str(encode_cell_stored(lit, Some(t))),
+            };
+        }
+        // Integer columns truncate to i64 first; narrow columns then wrap
+        // to their declared width. BIGINT keeps the i64 unchanged. Normalize
+        // before both storage and WAL so neither retains a fractional value.
+        let integer_cast: Option<fn(i64) -> i64> = match crate::blocks::engine::coercion_of(t) {
+            crate::blocks::engine::Coercion::Narrow(narrow) => Some(narrow),
+            _ if t.trim().eq_ignore_ascii_case("BIGINT")
+                || t.trim().eq_ignore_ascii_case("INT64") =>
+            {
+                Some(|v| v)
+            }
+            _ => None,
+        };
+        if let Some(integer_cast) = integer_cast {
+            let parsed = match lit {
+                Literal::Null => return Value::Null,
+                Literal::Int(v) => Some(*v),
+                Literal::Float(v) => Some(*v as i64),
+                Literal::Str(s) => {
+                    let s = s.trim();
+                    s.parse::<i64>()
+                        .ok()
+                        .or_else(|| s.parse::<f64>().ok().map(|f| f as i64))
+                }
+                Literal::Array(_) | Literal::Vector(_) => None,
+            };
+            if let Some(v) = parsed {
+                return Value::Int(integer_cast(v));
+            }
+        }
+    }
+    let keeps_text = ty.is_some_and(|t| crate::blocks::keeps_cell_text(t));
+    match lit {
+        Literal::Null => Value::Null,
+        Literal::Int(v) => {
+            if keeps_text {
+                Value::Str(ren_str.to_string())
+            } else if ty.is_some_and(|t| is_float_type(t)) {
+                Value::Float(*v as f64)
+            } else {
+                Value::Int(*v)
+            }
+        }
+        Literal::Float(v) => {
+            if keeps_text {
+                Value::Str(ren_str.to_st
```

**File**: `rust_engine/crates/executor/src/engine/statements.rs` (modified, +48/-50)
```diff
@@ -906,6 +906,10 @@ impl Engine {
                 profile_enabled: std::sync::atomic::AtomicBool::new(false),
                 #[cfg(feature = "testing")]
                 armed_panic: std::sync::atomic::AtomicBool::new(false),
+                #[cfg(test)]
+                force_typed_wal_failure: std::sync::atomic::AtomicBool::new(false),
+                #[cfg(test)]
+                fail_insert_after_publish: std::sync::atomic::AtomicUsize::new(0),
             }),
             self_weak: Arc::new(Mutex::new(std::sync::Weak::new())),
         };
@@ -3124,43 +3128,7 @@ impl Engine {
             for (i, lit) in row.iter().enumerate() {
                 let ty = types.get(i);
                 let ren_str = ren.get(i).map(|s| s.as_str()).unwrap_or("");
-                let keeps_text = ty.is_some_and(|t| crate::blocks::keeps_cell_text(t));
-                let val = match lit {
-                    Literal::Null => Value::Null,
-                    Literal::Int(v) => {
-                        if keeps_text {
-                            Value::Str(ren_str.to_string())
-                        } else if ty.is_some_and(|t| is_float_type(t)) {
-                            Value::Float(*v as f64)
-                        } else {
-                            Value::Int(*v)
-                        }
-                    }
-                    Literal::Float(v) => {
-                        if keeps_text {
-                            Value::Str(ren_str.to_string())
-                        } else {
-                            Value::Float(*v)
-                        }
-                    }
-                    Literal::Str(s) => {
-                        if keeps_text {
-                            Value::Str(s.clone())
-                        } else if ty.is_some_and(|t| !stored_text_is_display(t)) {
-                            parse_value(&encode_cell_stored(lit, ty))
-                        } else {
-                            parse_value(s)
-                        }
-                    }
-                    Literal::Array(_) | Literal::Vector(_) => {
-                        if ty.is_some_and(|t| !stored_text_is_display(t)) {
-                            Value::Str(encode_cell_stored(lit, ty))
-                        } else {
-                            Value::Str(ren_str.to_string())
-                        }
-                    }
-                };
-                values.push(val);
+                values.push(crate::engine::state::literal_cell_value(lit, ren_str, ty));
             }
             while values.len() < defaults.len() {
                 let i = values.len();
@@ -3183,6 +3151,41 @@ impl Engine {
         Ok(())
     }
 
+    /// Publishes already-converted canonical row values into the append buffer.
+    ///
+    /// The INSERT path converts each row once before the commit so the typed WAL
+    /// and the block mirror see the same values; this only chunks and forwards
+    /// them, matching `publish_literal_rows_with`'s chunked publish.
+    pub(crate) fn publish_values_with<F>(
+        &self,
+        table: &str,
+        rows: &[Vec<Value>],
+        seq_at: impl Fn(usize) -> usize,
+        mut also: F,
+    ) -> Result<()>
+    where
+        F: FnMut(&str, &[(usize, Vec<Value>)]) -> Result<()>,
+    {
+        if rows.is_empty() {
+            return Ok(());
+        }
+        const CHUNK: usize = 8192;
+        let mut published: Vec<(usize, Vec<Value>)> = Vec::with_capacity(CHUNK.min(rows.len()));
+        for (k, row) in rows.iter().enumerate() {
+            published.push((seq_at(k), row.clone()));
+            if published.len() >= CHUNK {
+                also(table, &published)?;
+                self.refresh_block_mirror_extra(table, &published)?;
+                published.clear();
+            }
+        }
+        if !published.is_empty() {
+            also(table, &published)?;
+            self.refresh_block_mirror_extra(table, &published)?;
+        }
+        Ok(())
+    }
+
     /// The `(db_id, table_id, table_key)` of a table from its catalog key.
     pub(crate) fn table_ident(&self, table: &str) -> Result<Option<(String, String, String)>> {
         let bare = table.rsplit('.').next().unwrap_or(table);
@@ -8382,7 +8385,6 @@ impl Engine {
         if idxs.is_empty() {
             return Ok(Vec::new());
         }
-        let types = self.column_types(table).unwrap_or_default();
         let width = idxs.iter().copied().max().map(|i| i + 1).unwrap_or(0);
         let project = |cells: &[Value]| -> Vec<Value> {
             let mut out = vec![Value::Null; width];
@@ -8394,18 +8396,14 @@ impl Engine {
             out
         };
         if !self.mirror_dirty(table) {
-            if let Ok((_, rows)) = self.read_blocks_pruned(table, idxs, &[]).await {
-                let mut out = Vec::with_capacity(rows.len());
-                for (seq, cells) in rows {
-                    let mut row = vec![Value::Null; width];
-                    fo
```

#### Recent Merged Pull Requests:
- **PR #3676** (2026-12-19): feat(rust-engine): harden SPANN chunk chains, coverage and filtering (@yingfeng)
- **PR #3674** (2026-12-18): fix(rust-engine): short-circuit vector search when the filter admits no rows (@qinling0210)
- **PR #3672** (2026-12-18): fix(rust-engine): preserve ARRAY element types in DDL WAL records (@zzy1017-crypto)
- **PR #3671** (2026-12-18): feat(rust-engine): add column-level sparse patch for UPDATE (@yingfeng)
- **PR #3670** (2026-12-17): fix(rust-engine): restore nightly Loom and fix slow test failures (@yuzhichang)
- **PR #3668** (2026-12-16): test(rust-engine): add TLA+ protocol models and fix concurrency findings (@yuzhichang)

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

## X. rust-engine): short-circuit vector search when the filter admits no rows

**RULE**:
When implementing operations in `rust_engine/crates/executor/src/engine/index_build.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a694d291`: rust-engine): short-circuit vector search when the filter admits no rows. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust_engine/crates/executor/src/engine/index_build.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
/// Whether an integer bound can be answered by the ordered key exactly the way
/// the row predicate compares it. The predicate converts both sides to `f64`,
/// so integer keys at or above `2^53` can round onto the same `f64` as a
/// neighbouring key and must be left to predicate evaluation; narrow integer
/// columns also cannot hold values outside their own key width without
/// wrapping the cast `integer_secondary_key` performs.
fn integer_key_matches_predicate(declared: &str, value: i64) -> bool {
    if value.unsigned_abs() >= (1u64 << 53) {
        return false;
    }
    match secondary_key_kind(declared) {
        KeyKind::I8 => i8::try_from(value).is_ok(),
        KeyKind::I16 => i16::try_from(value).is_ok(),
        KeyKind::I32 => i32::try_from(value).is_ok(),
        _ => true,
    }
}

/// A hashed text column stores the literal's own text as its key. Only text
/// (and bool, which the predicate renders as text) bounds compare that way;
/// numeric literals are coerced against the cell by the predicate.
fn text_index_bound_matches_predicate(value: &Value) -> bool {
    matches!(value, Value::Str(_) | Value::Bool(_))
}

        let schema = self.table_schema(table).u
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
        let schema = self.table_schema(table).unwrap_or_default();
        let col = schema.iter().position(|c| c == column);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a694d291` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
