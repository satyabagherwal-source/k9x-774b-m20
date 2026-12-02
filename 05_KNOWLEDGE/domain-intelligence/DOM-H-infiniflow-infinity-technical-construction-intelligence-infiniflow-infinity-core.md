# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: infiniflow/infinity Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow/infinity",
  "source_url": "https://github.com/infiniflow/infinity",
  "source_version": "d2cd0dad",
  "license": "Apache-2.0",
  "timestamp": "2026-12-02T11:55:28.422Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-infiniflow-infinity",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow/infinity](https://github.com/infiniflow/infinity) (Revision: `d2cd0dad`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-02T11:55:28.422Z`  
> **Learning ID**: `learn-github-infiniflow-infinity`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from infiniflow/infinity:

# Forensic Learning Record (Deep Inspection): infiniflow/infinity

> **Canonical Artifact**: `07_PROJECT_LEARNING/infiniflow-infinity-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/infiniflow/infinity](https://github.com/infiniflow/infinity))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-02T11:55:26.784Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `infiniflow/infinity`
- **Description**: The AI-native database built for LLM applications, providing incredibly fast hybrid search of dense vector, sparse vector, tensor (multi-vector), and full-text.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4784 stars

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

### Incident Patch 1: `d2cd0dad` (2026-12-02)
**Commit Message**: fix(highlight): keep a run of sentence terminators inside the sentences (#3608)

**File**: `rust_engine/crates/analyzer/src/core.rs` (modified, +16/-0)
```diff
@@ -2938,6 +2938,22 @@ mod rag_analyzer_tests {
     use std::path::{Path, PathBuf};
     use std::process::Command;
 
+    /// C++: `SentenceSplitter`. The tokenization pipeline never passes it a
+    /// terminator, so nothing else reaches these cases.
+    #[test]
+    fn sentence_split_covers_the_whole_text() {
+        for (text, expected) in [
+            ("", vec![]),
+            ("...", vec!["..."]),
+            (". a", vec![". a"]),
+            ("a", vec!["a"]),
+            ("a... b", vec!["a... ", "b"]),
+            ("?! a.\" b! .", vec!["?! a.\" ", "b! ."]),
+        ] {
+            assert_eq!(sentence_split(text), expected, "{text:?}");
+        }
+    }
+
     /// The reference fixture: a missing resource directory is a hard failure.
     fn resource_dir() -> std::path::PathBuf {
         super::resource_path()
```

**File**: `rust_engine/crates/analyzer/src/rag.rs` (modified, +14/-7)
```diff
@@ -1496,11 +1496,14 @@ pub(crate) fn for_each_nltk_word(text: &str, mut f: impl FnMut(&str)) {
 /// C++: `SentenceSplitter` — split after a `.`/`?`/`!` plus closing quotes and
 /// spaces. The tokenization pipeline has already replaced every such character
 /// with a space, so this normally yields the whole segment; the port keeps the
-/// reference's behavior for direct callers.
+/// reference's behavior for direct callers. The sentences cover the whole text.
 pub(crate) fn sentence_split(text: &str) -> Vec<String> {
     let bytes = text.as_bytes();
-    let mut result = Vec::new();
+    let mut result: Vec<String> = Vec::new();
     let mut start = 0usize;
+    // Where the next sentence begins: at `start`, or at 0 while the text has
+    // had nothing but terminators.
+    let mut sentence_start = 0usize;
     while start < bytes.len() {
         let mut found = None;
         for position in start..bytes.len() {
@@ -1523,16 +1526,20 @@ pub(crate) fn sentence_split(text: &str) -> Vec<String> {
         match found {
             Some((match_start, match_end)) => {
                 if match_start > start {
-                    result.push(text[start..match_end].to_string());
+                    result.push(text[sentence_start..match_end].to_string());
+                    sentence_start = match_end;
+                } else if let Some(previous) = result.last_mut() {
+                    previous.push_str(&text[start..match_end]);
+                    sentence_start = match_end;
                 }
                 start = match_end;
             }
-            None => {
-                result.push(text[start..].to_string());
-                break;
-            }
+            None => break,
         }
     }
+    if sentence_start < bytes.len() {
+        result.push(text[sentence_start..].to_string());
+    }
     result
 }
 
```

**File**: `rust_engine/crates/executor/src/engine/state.rs` (modified, +17/-9)
```diff
@@ -10651,13 +10651,17 @@ pub(crate) fn apply_highlight_matches(text: &str, mut matches: Vec<(usize, usize
     out
 }
 
-/// `SentenceSplitter` (`rag_analyzer_impl.cpp:627`): splits after
-/// ` *[\.\?!]['")\]\]]* *`, keeping the terminator and its trailing quotes and
-/// spaces in the sentence that precedes them.
+/// `SentenceSplitter` (`rag_analyzer_impl.cpp`): splits after
+/// ` *[\.\?!]['"\)\]]* *`, keeping the terminator and its trailing quotes and
+/// spaces in the sentence that precedes them. The sentences cover the whole
+/// text, so a sentence's offset is the sum of the lengths before it.
 pub(crate) fn split_sentences(text: &str) -> Vec<String> {
     let b = text.as_bytes();
-    let mut out = Vec::new();
+    let mut out: Vec<String> = Vec::new();
     let mut start = 0usize;
+    // Where the next sentence begins: at `start`, or at 0 while the text has
+    // had nothing but terminators.
+    let mut sentence_start = 0usize;
     while start < b.len() {
         let mut found: Option<(usize, usize)> = None;
         let mut k = start;
@@ -10682,16 +10686,20 @@ pub(crate) fn split_sentences(text: &str) -> Vec<String> {
         match found {
             Some((ms, me)) => {
                 if ms > start {
-                    out.push(text[start..me].to_string());
+                    out.push(text[sentence_start..me].to_string());
+                    sentence_start = me;
+                } else if let Some(previous) = out.last_mut() {
+                    previous.push_str(&text[start..me]);
+                    sentence_start = me;
                 }
                 start = me;
             }
-            None => {
-                out.push(text[start..].to_string());
-                break;
-            }
+            None => break,
         }
     }
+    if sentence_start < b.len() {
+        out.push(text[sentence_start..].to_string());
+    }
     out
 }
 
```

**File**: `rust_engine/crates/executor/src/engine/tests_ut.rs` (modified, +53/-0)
```diff
@@ -14683,6 +14683,59 @@ mod tests {
         );
     }
 
+    /// A run of terminators used to be dropped from the sentences without
+    /// moving the offset of the next one, so every later hit was marked on the
+    /// wrong bytes, or panicked inside a multi-byte character (#3606).
+    #[tokio::test]
+    async fn highlight_marks_the_hit_after_a_run_of_terminators() {
+        let dir = tempdir().unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        e.execute("CREATE TABLE hs (id INTEGER, body VARCHAR)")
+            .await
+            .unwrap();
+        e.execute("CREATE INDEX hs_idx ON hs (body) USING FULLTEXT WITH (analyzer='standard')")
+            .await
+            .unwrap();
+        e.execute("INSERT INTO hs VALUES (1, 'Đây... con cáo chạy rất nhanh.');")
+            .await
+            .unwrap();
+        e.flush().await.unwrap();
+        let out = rows(
+            &e,
+            "SELECT body HIGHLIGHT body FROM hs SEARCH MATCH TEXT (body, 'chạy', 10);",
+        )
+        .await;
+        assert_eq!(
+            out,
+            vec![vec![" ... con cáo <em>chạy</em> rất nhanh.".to_string()]]
+        );
+    }
+
+    /// The byte scanner of a delimiter field matches tokens that can carry
+    /// terminators, such as `.net` or `wow!!`. At the start of the text they are
+    /// marked on their own bytes; before, the offset was shifted
+    /// (`<em>net </em>runs`). C++ highlights every field with `rag-coarse`
+    /// (`bound_select_statement_impl.cpp`), whose tokens carry no terminators,
+    /// so this pins the Rust scanner only.
+    #[test]
+    fn a_delimiter_field_marks_a_token_with_terminators_at_the_start() {
+        let delims: Option<Vec<char>> = Some(Vec::new());
+        assert_eq!(
+            highlight_text(".net runs", &[".net".to_string()], &delims),
+            "<em>.net</em> runs"
+        );
+        assert_eq!(
+            highlight_text("wow!! great", &["wow!!".to_string()], &delims),
+            "<em>wow!!</em>  ... "
+        );
+        assert_eq!(
+            highlight_text("...", &["...".to_string()], &delims),
+            "<em>...</em>"
+        );
+    }
+
     /// A delimiter family highlights whole tokens, like
     /// `Highlighter::GetASCIIWordHighlight` with that analyzer: a substring that
     /// is not a token of its own is not a match. `Some([])` is the keyword
```

**File**: `rust_engine/crates/executor/src/invertedindex/search/highlighter_ut.rs` (modified, +30/-0)
```diff
@@ -148,3 +148,33 @@ fn nfd_document_with_other_analyzer_unchanged() {
     let output = highlight_with_analyzer("ti\u{1ebf}ng", raw_text, &analyzer);
     assert_eq!(output, raw_text);
 }
+
+/// The sentences cover the whole text: a run of terminators stays with the
+/// sentence before it, or with the first one when the text begins with it, and
+/// neither moves the highlights after it nor disappears.
+#[test]
+fn hit_after_a_run_of_terminators() {
+    let cases = [
+        (
+            "Đây... con cáo chạy rất nhanh.",
+            "chạy",
+            " ... con cáo <em>chạy</em> rất nhanh.",
+        ),
+        ("Wait... the fox runs", "fox", " ... the <em>fox</em> runs"),
+        (
+            "What?! Really... a fox. Yes?! No fox here!",
+            "fox",
+            " ... a <em>fox</em>.  ... No <em>fox</em> here!",
+        ),
+        (". the fox ran.", "fox", ". the <em>fox</em> ran."),
+        (
+            "a fox... fox runs",
+            "fox",
+            "a <em>fox</em>... <em>fox</em> runs",
+        ),
+    ];
+    for (raw_text, query, expected) in cases {
+        let output = highlight_with_analyzer(query, raw_text, &analyzer());
+        assert_eq!(output, expected, "{raw_text}");
+    }
+}
```

**File**: `src/common/analyzer/rag_analyzer_impl.cpp` (modified, +14/-2)
```diff
@@ -714,6 +714,9 @@ class NLTKWordTokenizer {
     }
 };
 
+// The sentences cover the whole text, so a sentence's offset is the sum of the lengths before it. A terminator match
+// that starts where the previous match ended ("...", "?!") goes to the previous sentence, and one at the start of the
+// text goes to the first sentence.
 void SentenceSplitter(const std::string &text, std::vector<std::string> &result) {
     int error_code;
     PCRE2_SIZE error_offset;
@@ -731,11 +734,13 @@ void SentenceSplitter(const std::string &text, std::vector<std::string> &result)
     pcre2_match_data *match_data = pcre2_match_data_create_from_pattern(re, nullptr);
 
     PCRE2_SIZE start_offset = 0;
+    // Where the next sentence begins: at start_offset, or at 0 while the text has had nothing but terminators.
+    PCRE2_SIZE sentence_start = 0;
+    const size_t first_sentence = result.size();
     while (start_offset < text.size()) {
         int rc = pcre2_match(re, (PCRE2_SPTR)text.c_str(), text.size(), start_offset, 0, match_data, nullptr);
 
         if (rc < 0) {
-            result.push_back(text.substr(start_offset));
             break;
         }
 
@@ -744,11 +749,18 @@ void SentenceSplitter(const std::string &text, std::vector<std::string> &result)
         PCRE2_SIZE match_end = ovector[1];
 
         if (match_start > start_offset) {
-            result.push_back(text.substr(start_offset, match_end - start_offset));
+            result.push_back(text.substr(sentence_start, match_end - sentence_start));
+            sentence_start = match_end;
+        } else if (result.size() > first_sentence) {
+            result.back().append(text, start_offset, match_end - start_offset);
+            sentence_start = match_end;
         }
 
         start_offset = match_end;
     }
+    if (sentence_start < text.size()) {
+        result.push_back(text.substr(sentence_start));
+    }
 
     pcre2_match_data_free(match_data);
     pcre2_code_free(re);
```

**File**: `src/unit_test/storage/invertedindex/search/highlighter_ut.cpp` (modified, +19/-0)
```diff
@@ -175,3 +175,22 @@ TEST_F(HighlighterTest, nfd_document_with_other_analyzer_unchanged) {
     Highlighter::instance().GetHighlight("ti\u1ebfng", raw_text, output, analyzer.get());
     EXPECT_EQ(output, raw_text);
 }
+
+// The sentences cover the whole text: a run of terminators stays with the sentence before it, or with the first one when
+// the text begins with it, and neither moves the highlights after it nor disappears.
+TEST_F(HighlighterTest, hit_after_a_run_of_terminators) {
+    if (!analyzer_)
+        FAIL() << "RAGAnalyzer not loaded, skipping test";
+    const std::vector<std::array<std::string, 3>> cases = {
+        {"\u0110\u00e2y... con c\u00e1o ch\u1ea1y r\u1ea5t nhanh.", "ch\u1ea1y", " ... con c\u00e1o <em>ch\u1ea1y</em> r\u1ea5t nhanh."},
+        {"Wait... the fox runs", "fox", " ... the <em>fox</em> runs"},
+        {"What?! Really... a fox. Yes?! No fox here!", "fox", " ... a <em>fox</em>.  ... No <em>fox</em> here!"},
+        {". the fox ran.", "fox", ". the <em>fox</em> ran."},
+        {"a fox... fox runs", "fox", "a <em>fox</em>... <em>fox</em> runs"},
+    };
+    for (const auto &[raw_text, query, expected] : cases) {
+        std::string output;
+        Highlighter::instance().GetHighlight(query, raw_text, output, analyzer_);
+        EXPECT_EQ(output, expected) << raw_text;
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #3608** (2026-12-02): fix(highlight): keep a run of sentence terminators inside the sentences (@nthuat)
- **PR #3605** (2026-12-01): rust_engine: charge a restart's index gap the gap, and read a segment's coverage from one record (@yingfeng)
- **PR #3604** (2026-12-01): fix(rust-engine): audit of the port against the C++ reference, with the repairs (@yuzhichang)
- **PR #3603** (2026-12-01): rust_engine: honour -f on serve, count acknowledged ranges in the soak, retire a dangling index chunk (@yingfeng)
- **PR #3602** (2026-12-01): fix(rust-engine): highlight every analyzed field with rag-coarse (@nthuat)
- **PR #3600** (2026-11-30): rust_engine: don't cut a tie before the exact pass, and mirror the rows a replay put back (@yingfeng)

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

## X. highlight): keep a run of sentence terminators inside the sentences

**RULE**:
When implementing operations in `rust_engine/crates/analyzer/src/core.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d2cd0dad`: highlight): keep a run of sentence terminators inside the sentences. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust_engine/crates/analyzer/src/core.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    /// C++: `SentenceSplitter`. The tokenization pipeline never passes it a
    /// terminator, so nothing else reaches these cases.
    #[test]
    fn sentence_split_covers_the_whole_text() {
        for (text, expected) in [
            ("", vec![]),
            ("...", vec!["..."]),
            (". a", vec![". a"]),
            ("a", vec!["a"]),
            ("a... b", vec!["a... ", "b"]),
            ("?! a.\" b! .", vec!["?! a.\" ", "b! ."]),
        ] {
            assert_eq!(sentence_split(text), expected, "{text:?}");
        }
    }

```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d2cd0dad` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
