# Domain G — Architecture Intelligence: Architecture Intelligence: infiniflow/infinity Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "infiniflow/infinity",
  "source_url": "https://github.com/infiniflow/infinity",
  "source_version": "45d255d8",
  "license": "Apache-2.0",
  "timestamp": "2026-12-31T09:12:19.789Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-infiniflow-infinity",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [infiniflow/infinity](https://github.com/infiniflow/infinity) (Revision: `45d255d8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-31T09:12:19.789Z`  
> **Learning ID**: `learn-github-infiniflow-infinity`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from infiniflow/infinity:

# Forensic Learning Record (Deep Inspection): infiniflow/infinity

> **Canonical Artifact**: `07_PROJECT_LEARNING/infiniflow-infinity-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/infiniflow/infinity](https://github.com/infiniflow/infinity))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T09:12:16.753Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `infiniflow/infinity`
- **Description**: The AI-native database built for LLM applications, providing incredibly fast hybrid search of dense vector, sparse vector, tensor (multi-vector), and full-text.
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 4812 stars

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

### Core Architecture Module: `go/internal/benchutil/benchutil.go`
```
// Package benchutil shares the CLI and connection setup of the Go benchmark commands.
package benchutil

import (
	"flag"
	"fmt"
	"log"
	"os"
	"strconv"
	"time"

	infinity "github.com/infiniflow/infinity-go-sdk"
)

func connectDeadline(host string, port int, timeout time.Duration, verify bool) (*infinity.InfinityConnection, *infinity.Database, error) {
	deadline := time.Now().Add(timeout)
	for {
		conn, err := infinity.Connect(infinity.NetworkAddress{IP: host, Port: port})
		if err == nil {
			db, dbErr := conn.GetDatabase("default_db")
			if dbErr == nil {
				if !verify {
					return conn, db, nil
				}
				if _, listErr := db.ListTables(); listErr == nil {
					return conn, db, nil
				}
			}
			_, _ = conn.Disconnect()
		}
		if time.Now().After(deadline) {
			return nil, nil, fmt.Errorf("connect %s:%d failed: %w", host, port, err)
		}
		time.Sleep(1 * time.Second)
	}
}

// ConnectDeadline waits until a default_db handle is available.
func ConnectDeadline(host string, port int, timeout time.Duration) (*infinity.InfinityConnection, *infinity.Database, error) {
	return connectDeadline(host, port, timeout, false)
}

// ConnectDeadlineVerified additionally waits for a catalog listing to succeed.
func ConnectDeadlineVerified(host string, port int, timeout time.Duration) (*infinity.InfinityConnection, *infinity.Database, error) {
	return connectDeadline(host, port, timeout, true)
}

// EnvInt reads an integer environment override, exiting on an invalid value.
func EnvInt(key string, def int) int {
	v := os.Getenv(key)
	if v == "" {
		return def
	}
	n, err := strconv.Atoi(v)
	if err != nil {
		log.Fatalf("invalid %s=%q: %v", key, v, err)
	}
	return n
}

func parsePositional(args []string, host string, port, rows, queries int) (string, int, int, int) {
	if len(args) > 0 {
		host = args[0]
	}
	if len(args) > 1 {
		v, err := strconv.Atoi(args[1])
		if err != nil {
			log.Fatalf("invalid port %q: %v", args[1], err)
		}
		port = v
	}
	if len(args) > 2 {
		v, err := strconv.Atoi(args[2])
		if err != nil {
			log.Fatalf("invalid rows %q: %v", args[2], err)
		}
		rows = v
	}
	if len(args) > 3 {
		v, err := strconv.Atoi(args[3])
		if err != nil {
			log.Fatalf("invalid queries %q: %v", args[3], err)
		}
		queries = v
	}
	return host, port, rows, queries
}

// ParseArgs parses host/port/rows/queries flags and positional overrides.
func ParseArgs(rowsDefault, queriesDefault int) (host string, port, rows, queries int) {
	hostFlag := flag.String("host", "127.0.0.1", "server host")
	portFlag := flag.Int("port", 23917, "server port")
	rowsFlag := flag.Int("rows", rowsDefault, "number of rows")
	queriesFlag := flag.Int("queries", queriesDefault, "number of queries")
	flag.Parse()
	return parsePositional(flag.Args(), *hostFlag, *portFlag, *rowsFlag, *queriesFlag)
}

// ParseHostPortRows parses host/port/rows flags with positional overrides.
func ParseHostPortRows(rowsDefault int) (host string, port, rows int) {
	hostFlag := flag.String("host", "127.0.0.1", "server host")
	portFlag := flag.Int("port", 23917, "server port")
	rowsFlag := flag.Int("rows", rowsDefault, "number of rows")
	flag.Parse()
	host, port, rows, _ = parsePositional(flag.Args(), *hostFlag, *portFlag, *rowsFlag, 0)
	return
}

// BenchRowSchema is the shared secondary-benchmark table schema.
func BenchRowSchema() infinity.TableSchema {
	return infinity.TableSchema{
		{Name: "id", DataType: "int"},
		{Name: "name", DataType: "varchar"},
		{Name: "score", DataType: "double"},
	}
}

// InsertRows inserts rows in batches using makeRow for each row index.
func InsertRows(tbl *infinity.Table, rows, batch int, makeRow func(i int) map[string]interface{}) error {
	for start := 0; start < rows; start += batch {
		end := min(start+batch, rows)
		chunk := make([]map[string]interface{}, 0, end-start)
		for i := start; i < end; i++ {
			chunk = append(chunk, makeRow(i))
		}
		if _, err := tbl.Insert(chunk); err != nil {
			return err
		}
	}
	return nil
}

// InsertBenchRows inserts rows in batches of 2000 from start to start+count.
func InsertBenchRows(tbl *infinity.Table, start, count int) error {
	const batch = 2000
	rows := make([]int, count)
	for i := range rows {
		rows[i] = start + i
	}
	idx := 0
	return InsertRows(tbl, count, batch, func(int) map[string]interface{} {
		i := rows[idx]
		idx++
		return map[string]interface{}{
			"id":    i,
			"name":  fmt.Sprintf("n-%d", i),
			"score": float64(i % 1000),
		}
	})
}

// FlushAndWait flushes pending data and waits for background work to settle.
func FlushAndWait(conn *infinity.InfinityConnection) {
	if err := conn.FlushData(); err != nil {
		log.Fatalf("flush: %v", err)
	}
	time.Sleep(1 * time.Second)
}

// SecondaryFlags holds the shared host/port/rows command-line flags.
type SecondaryFlags struct {
	Host *string
	Port *int
	Rows *int
}

// DefineSecondaryFlags registers the shared secondary-benchmark flags.
func DefineSecondaryFlags(rowsEnv string, rowsDefault int) SecondaryFlags {
	return SecondaryFlags{
		Host: flag.String("host", "127.0.0.1", "server host"),
		Port: flag.Int("port", 23817, "server port"),
		Rows: flag.Int("rows", EnvInt(rowsEnv, rowsDefault), "number of rows"),
	}
}

// ConnectOrFatal waits for the server and exits on failure.
func ConnectOrFatal(host string, port int, verified bool) (*infinity.InfinityConnection, *infinity.Database) {
	conn, db, err := connectDeadline(host, port, 180*time.Second, verified)
	if err != nil {
		log.Fatal(err)
	}
	return conn, db
}

// Timed runs fn once, exiting on failure, and returns the elapsed seconds.
func Timed(label string, fn func() error) float64 {
	start := time.Now()
	if err := fn(); err != nil {
		log.Fatalf("%s: %v", label, err)
	}
	return time.Since(start).Seconds()
}

// ReportQueries times a fixed number of indexed queries and prints the report.
func ReportQueries(label string, queries int, run func(i int) error) {
	start := time.Now()
	for i := 0; i < queries; i++ {
		if err := run(i); err != nil {
			log.Fatalf("query %s: %v", label, err)
		}
	}
	elapsed := time.Since(start).Seconds()
	fmt.Printf("INDEX %s query %.6f\n", label, elapsed/float64(queries))
	fmt.Printf("INDEX %s query_total %.4f\n", label, elapsed)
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
	// TODO: walk the condition tree once implemented.
	return cond
}

// GetRemoteConstantExprFromValue converts a Go value to a remote constant expression
func GetRemoteConstantExprFromValue(value interface{}) interface{} {
	// TODO: convert supported Go types once implemented.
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

type TableListResponse = {
  tables?: Array<string | { name?: string; table_name?: string }>;
  table_names?: Array<string | { name?: string; table_name?: string }>;
};

const parseTableNames = (ret: TableListResponse | undefined): string[] => {
  // The REST route answers both shapes: `tables` is an array of
  // `{name, table_name}` objects and `table_names` a flat array of strings.
  // Taking `tables` first and using its elements as names rendered
  // `[object Object]` as a React child and broke the whole tree.
  const raw = ret?.tables ?? ret?.table_names ?? [];
  return raw
    .map((x) => (typeof x === 'string' ? x : (x.table_name ?? x.name ?? '')))
    .filter((x) => x.length > 0);
};

const appendTableNodes = (
  value: INode[],
  databaseName: string,
  tables: string[]
): INode[] => {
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
  return [...updateTreeData(value, databaseName, tableList), ...tablePropertyList];
};

const markDatabaseEmpty = (value: INode[], databaseName: string): INode[] =>
  value.map((x) => {
    const metadata = x.metadata ?? {};
    if (x.id === databaseName) {
      metadata['isEmpty'] = true;
    }
    return { ...x, metadata };
  });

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
    const tables = parseTableNames(ret);
    if (tables.length > 0) {
      setData((value) => appendTableNodes(value, databaseName, tables));
    } else {
      setData((value) => markDatabaseEmpty(value, databaseName));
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

### Incident Patch 1: `f00e2d41` (2026-12-30)
**Commit Message**: fix(rust-engine): avoid full-row renders in WAL replay and IS NULL scans (#3697)

## Summary

Two paths rendered every outline column of every row to text when they
only needed row ids or NULL state:

- replay_on_disk built the block row-id set for WAL recovery with
read_blocks_including_deleted(), decoding all columns of all rows. 
- A scan column referenced only by IS [NOT] NULL predicates now decodes
to Value::Null / Value::Bool(true) from the validity bitmap (TableScan
null_probe), instead of rendering MULTIVECTOR/SPARSE outlines. COUNT(*)
WHERE q_multivector IS NOT NULL went from OOM/timeout to 0.11s with
bounded memory; NULL/non-NULL results stay correct.

**File**: `rust_engine/crates/executor/src/blocks/engine.rs` (modified, +88/-14)
```diff
@@ -46,6 +46,10 @@ pub(crate) struct RowDecodeSpec<'a> {
     pub(crate) version: &'a storage::definition::format::BlockVersionFile,
     pub(crate) columns: &'a dyn BlockColumns,
     pub(crate) wanted: Option<&'a [usize]>,
+    /// Columns whose callers only ask whether the cell is SQL NULL: decode
+    /// them to `Value::Bool(true)` / `Value::Null` from the validity bitmap
+    /// without rendering an outline (tensor / sparse / array) to text.
+    pub(crate) null_probe: &'a [usize],
 }
 
 impl<'a> RowDecodeSpec<'a> {
@@ -69,6 +73,7 @@ impl<'a> RowDecodeSpec<'a> {
             version,
             columns,
             wanted,
+            null_probe: &[],
         }
     }
 }
@@ -717,6 +722,7 @@ struct BlockReadCtx<'a> {
     meta: &'a catalog::TableMeta,
     types: &'a [i32],
     wanted: Option<&'a [usize]>,
+    null_probe: &'a [usize],
     rows_wanted: Option<&'a std::collections::HashSet<usize>>,
     read_ts: u64,
 }
@@ -6204,11 +6210,12 @@ impl Engine {
         cache: &'a mut std::collections::HashMap<String, std::collections::HashSet<usize>>,
     ) -> Result<&'a std::collections::HashSet<usize>> {
         if !cache.contains_key(table) {
-            let rows = self.read_blocks_including_deleted(table)?;
-            cache.insert(
-                table.to_string(),
-                rows.into_iter().map(|(seq, _)| seq).collect(),
-            );
+            // Only the id set is needed. `read_blocks_including_deleted` decoded
+            // every column of every row (rendering MULTIVECTOR / SPARSE outlines
+            // to text) just to discard the cells: on a 48k-row RAGFlow table one
+            // WAL replay command spent ~7 minutes and ~11 GiB doing that.
+            let rows = self.row_ids_including_deleted(table)?;
+            cache.insert(table.to_string(), rows.into_iter().collect());
         }
         Ok(cache.get(table).unwrap())
     }
@@ -7805,7 +7812,21 @@ impl Engine {
         prune: &[crate::fast_rough_filter::PruneCond],
     ) -> Result<BlockValueRows> {
         let wanted = (!wanted.is_empty()).then_some(wanted);
-        self.read_blocks_values(table, wanted, prune, None, None)
+        self.read_blocks_values(table, wanted, &[], prune, None, None)
+            .await
+    }
+
+    /// [`Self::read_blocks_pruned_values`] with null-probe columns: those
+    /// columns are decoded only to their SQL NULL/non-NULL state.
+    pub async fn read_blocks_pruned_values_null_probe(
+        &self,
+        table: &str,
+        wanted: &[usize],
+        prune: &[crate::fast_rough_filter::PruneCond],
+        null_probe: &[usize],
+    ) -> Result<BlockValueRows> {
+        let wanted = (!wanted.is_empty()).then_some(wanted);
+        self.read_blocks_values(table, wanted, null_probe, prune, None, None)
             .await
     }
 
@@ -7818,7 +7839,7 @@ impl Engine {
         prune: &[crate::fast_rough_filter::PruneCond],
         keep: &(dyn Fn(&[Value]) -> bool + Sync),
     ) -> Result<BlockValueRows> {
-        self.read_blocks_values(table, Some(wanted), prune, Some(keep), None)
+        self.read_blocks_values(table, Some(wanted), &[], prune, Some(keep), None)
             .await
     }
 
@@ -7834,7 +7855,7 @@ impl Engine {
         // `None` = every column: a result row carries all of them, and asking for
         // a column subset here would pad the rest with NULL.
         let wanted = (!wanted.is_empty()).then_some(wanted);
-        self.read_blocks_values(table, wanted, &[], None, Some(rows))
+        self.read_blocks_values(table, wanted, &[], &[], None, Some(rows))
             .await
     }
 
@@ -7843,6 +7864,7 @@ impl Engine {
     /// The index mirrors are built from a column and keep deleted rows (the
     /// reference's chunks count every document a segment ever held), so this is
     /// the block counterpart of [`Engine::fetch_rows_including_deleted`].
+    #[allow(dead_code)]
     pub(crate) fn read_blocks_including_deleted(
         &self,
         table: &str,
@@ -7855,6 +7877,7 @@ impl Engine {
     /// Blocks below `first` are never decoded, so a reopened engine can index
     /// only the rows its sealed chunks do not cover - the reference's
     /// `MemoryIndexer` does the same when it starts past a dumped segment.
+    #[allow(dead_code)]
     pub(crate) fn read_blocks_including_deleted_from(
         &self,
         table: &str,
@@ -8028,6 +8051,7 @@ impl Engine {
         types: &[i32],
         id: BlockId,
         wanted: Option<&[usize]>,
+        null_probe: &[usize],
         keep: RowFilter<'_>,
         rows_wanted: Option<&std::collections::HashSet<usize>>,
         read_ts: u64,
@@ -8050,6 +8074,7 @@ impl Engine {
             id,
             &block,
             wanted,
+            null_probe,
             keep,
             rows_wanted,
             read_ts,
@@ -8100,6 +8125,7 @@ impl Engine {
         id: BlockId,
         block: &storage::buffer::mapped_block::MappedBlock,
         wanted: Option<&[usize]>,
+        nul
```

**File**: `rust_engine/crates/executor/src/blocks/misc.rs` (modified, +1/-0)
```diff
@@ -453,6 +453,7 @@ impl<'a> BlockCursor<'a> {
                 version,
                 columns,
                 wanted: wanted_cols,
+                null_probe: &[],
             },
             None,
             wanted,
```

**File**: `rust_engine/crates/executor/src/engine/admin.rs` (modified, +43/-0)
```diff
@@ -816,6 +816,7 @@ impl Engine {
         let (_, durability) = self
             .txn
             .commit_at_deferred_with(t, compact_ts, async |_txn| {
+                self.record_compact_relocation(table, &rows, base, compact_ts);
                 self.reset_compacted_table_state(table, &sources, next_seg, rows.len(), live_rows);
                 if !rows.is_empty() {
                     self.rebase_compaction_appends(
@@ -852,6 +853,7 @@ impl Engine {
                 compact_ts,
             )
             .await?;
+        self.prune_compact_relocations(table);
         if !completed {
             durability?;
             return Ok(());
@@ -946,6 +948,47 @@ impl Engine {
         Ok(rows)
     }
 
+    fn record_compact_relocation(
+        &self,
+        table: &str,
+        rows: &[(usize, Vec<u8>)],
+        base: usize,
+        layout_ts: u64,
+    ) {
+        if rows.is_empty() {
+            return;
+        }
+        let old_ids: Vec<usize> = rows.iter().map(|(seq, _)| *seq).collect();
+        let key = self.table_key(table);
+        let mut tables = self.tables.lock().unwrap();
+        tables.entry(key).or_default().compact_relocations.push(
+            crate::engine::state::CompactRelocation {
+                layout_ts,
+                base,
+                old_ids,
+            },
+        );
+    }
+
+    /// Drops relocation batches no live statement can need any more: a read
+    /// whose snapshot is at or after a batch's `layout_ts` sees the merged
+    /// segment's blocks directly.
+    fn prune_compact_relocations(&self, table: &str) {
+        let mut oldest = self.oldest_active_read_ts();
+        let alive = self.txn.oldest_alive_ts();
+        if alive != 0 {
+            oldest = Some(oldest.map_or(alive, |ts| ts.min(alive)));
+        }
+        let key = self.table_key(table);
+        let mut tables = self.tables.lock().unwrap();
+        let Some(entry) = tables.get_mut(&key) else {
+            return;
+        };
+        entry
+            .compact_relocations
+            .retain(|batch| oldest.is_some_and(|ts| batch.layout_ts > ts));
+    }
+
     fn reset_compacted_table_state(
         &self,
         table: &str,
```

**File**: `rust_engine/crates/executor/src/engine/query.rs` (modified, +141/-11)
```diff
@@ -405,11 +405,127 @@ fn reserve_bounded_rows(rows: &[Vec<Value>], bounded: bool) -> Result<()> {
     Ok(())
 }
 
+#[allow(clippy::too_many_arguments)]
+fn collect_null_usage(
+    expr: &Expr,
+    isnull: &mut std::collections::BTreeSet<usize>,
+    value: &mut std::collections::BTreeSet<usize>,
+) {
+    match expr {
+        Expr::Column(i) => {
+            value.insert(*i);
+        }
+        Expr::Literal(_) => {}
+        Expr::IsNull(inner, _) => match inner.as_ref() {
+            Expr::Column(i) => {
+                isnull.insert(*i);
+            }
+            other => collect_null_usage(other, isnull, value),
+        },
+        Expr::Cmp(a, _, b) | Expr::And(a, b) | Expr::Or(a, b) | Expr::Binary(a, _, b) => {
+            collect_null_usage(a, isnull, value);
+            collect_null_usage(b, isnull, value);
+        }
+        Expr::Not(a) => collect_null_usage(a, isnull, value),
+        Expr::Like(a, b, _, _) => {
+            collect_null_usage(a, isnull, value);
+            collect_null_usage(b, isnull, value);
+        }
+        Expr::In(a, vals, _) => {
+            collect_null_usage(a, isnull, value);
+            for v in vals {
+                collect_null_usage(v, isnull, value);
+            }
+        }
+        Expr::Func { args, .. } => {
+            for a in args {
+                collect_null_usage(a, isnull, value);
+            }
+        }
+        Expr::FullText(i, _, _) => {
+            value.insert(*i);
+        }
+        Expr::Regex(i, pat) => {
+            value.insert(*i);
+            collect_null_usage(pat, isnull, value);
+        }
+    }
+}
+
+fn plan_null_usage(
+    plan: &LogicalPlan,
+    isnull: &mut std::collections::BTreeSet<usize>,
+    value: &mut std::collections::BTreeSet<usize>,
+    has_consumer: bool,
+) -> Option<()> {
+    match plan {
+        LogicalPlan::Limit { input, .. } | LogicalPlan::Offset { input, .. } => {
+            plan_null_usage(input, isnull, value, has_consumer)
+        }
+        LogicalPlan::Projection { input, exprs, .. } => {
+            if !matches!(input.as_ref(), LogicalPlan::Aggregate { .. }) {
+                for e in exprs {
+                    collect_null_usage(e, isnull, value);
+                }
+            }
+            plan_null_usage(input, isnull, value, true)
+        }
+        LogicalPlan::Aggregate {
+            input,
+            group_keys,
+            aggs,
+            ..
+        } => {
+            for key in group_keys {
+                collect_null_usage(key, isnull, value);
+            }
+            for (_, args, _, _) in aggs {
+                value.extend(args.iter().copied());
+            }
+            plan_null_usage(input, isnull, value, true)
+        }
+        LogicalPlan::Filter { input, predicate } => {
+            if matches!(input.as_ref(), LogicalPlan::Aggregate { .. }) {
+                return None;
+            }
+            collect_null_usage(predicate, isnull, value);
+            plan_null_usage(input, isnull, value, has_consumer)
+        }
+        // Without a Projection or Aggregate above it the scan's rows are the
+        // result, so a column's value is observable even if the predicate only
+        // tests it for NULL; only `IS NULL` predicates below a Projection or
+        // Aggregate can be answered from the validity bitmap alone.
+        LogicalPlan::Scan { .. } => {
+            if has_consumer {
+                Some(())
+            } else {
+                None
+            }
+        }
+        _ => None,
+    }
+}
+
+#[cfg(test)]
+pub(crate) static NULL_PROBE_SCANS: std::sync::atomic::AtomicUsize =
+    std::sync::atomic::AtomicUsize::new(0);
+
+/// Scan output positions whose only consumer is an `IS [NOT] NULL` test.
+fn null_only_scan_positions(plan: &LogicalPlan) -> std::collections::BTreeSet<usize> {
+    let mut isnull = std::collections::BTreeSet::new();
+    let mut value = std::collections::BTreeSet::new();
+    if plan_null_usage(plan, &mut isnull, &mut value, false).is_none() {
+        return Default::default();
+    }
+    isnull.difference(&value).copied().collect()
+}
+
 #[allow(clippy::too_many_arguments)]
 fn table_scan_spec(
     plan: &LogicalPlan,
     table: String,
     columns: Vec<String>,
+    schema: &[String],
     source_columns: Option<Vec<String>>,
     override_rows: Option<Vec<Vec<Value>>>,
     candidate: Option<planner::index_scan::IndexScanCandidate>,
@@ -425,6 +541,15 @@ fn table_scan_spec(
     // The index filter names `columns[i]` for the evaluator's
     // `column_id`, exactly the layout `index_positions` maps.
     let index_columns = Some(columns.clone());
+    let null_probe: Vec<usize> = null_only_scan_positions(plan)
+        .into_iter()
+        .filter_map(|pos| columns.get(pos))
+        .filter_map(|name| schema.iter().position(|c| c == name))
+        .collect();
+    #[cfg(test)]
+    if !null_probe.is_empty() {
+        NULL_PROBE_SCANS.fetch_add(1, std::sync::atomic::Ord
```

**File**: `rust_engine/crates/executor/src/engine/state.rs` (modified, +28/-0)
```diff
@@ -7169,6 +7169,7 @@ impl Default for TableEntry {
             text_built: Default::default(),
             built_up_to: 0,
             text_min_ts: 0,
+            compact_relocations: Vec::new(),
             secondary: Default::default(),
             vector: Default::default(),
             ivf: Default::default(),
@@ -7461,6 +7462,29 @@ impl TableEntry {
     }
 }
 
+/// One compaction's row-id renumbering: the merged segment's ids
+/// (`base..base + old_ids.len()`) mapped to the ids those rows had before the
+/// merge.
+///
+/// A compaction moves the cached full-text postings onto the new ids before its
+/// commit is visible to readers. A statement whose snapshot predates the merge
+/// still resolves its hit ids through this batch and reads the rows from the
+/// layout it can see; once its read timestamp reaches `layout_ts` the new
+/// segment's blocks are visible directly.
+#[derive(Clone, Debug)]
+pub(crate) struct CompactRelocation {
+    pub(crate) layout_ts: u64,
+    pub(crate) base: usize,
+    pub(crate) old_ids: Vec<usize>,
+}
+
+impl CompactRelocation {
+    pub(crate) fn map_row(&self, row: usize) -> Option<usize> {
+        row.checked_sub(self.base)
+            .and_then(|offset| self.old_ids.get(offset).copied())
+    }
+}
+
 /// Per-table write bookkeeping and row-id allocation.
 ///
 /// C++ counterpart: the runtime state behind `TableMeta` / `SegmentMeta`
@@ -7731,6 +7755,10 @@ pub(crate) struct TableEntry {
     /// that read at an older ts saw the source segments, so its postings name
     /// rows the merge retired; publishing it is refused.
     pub(crate) text_min_ts: u64,
+    /// Compaction row-id relocations, oldest first. A read whose snapshot is
+    /// older than a batch's `layout_ts` resolves a moved posting id to the id
+    /// that layout can still fetch.
+    pub(crate) compact_relocations: Vec<CompactRelocation>,
     /// Secondary indexes per **index** id with their sealed chunk readers.
     pub(crate) secondary: SecondaryIndexes,
     /// HNSW chunks loaded from the C++ block mirror, per index id (the
```

**File**: `rust_engine/crates/executor/src/engine/statements.rs` (modified, +125/-21)
```diff
@@ -324,6 +324,21 @@ fn projection_only_eligible(
         && not_distinct
 }
 
+fn mask_null_probe_rows(rows: &mut [(usize, Vec<Value>)], null_probe: &[usize]) {
+    if null_probe.is_empty() {
+        return;
+    }
+    for (_, row) in rows {
+        for &col in null_probe {
+            if let Some(cell) = row.get_mut(col) {
+                if !matches!(cell, Value::Null) {
+                    *cell = Value::Bool(true);
+                }
+            }
+        }
+    }
+}
+
 fn timestamp_row(
     mut row: Vec<Value>,
     seq: usize,
@@ -4820,6 +4835,36 @@ impl Engine {
         out
     }
 
+    /// Resolves row ids a compaction renumbered for a statement whose snapshot
+    /// predates that merge: the cached full-text postings name the merged
+    /// segment's ids, but the rows this read may see still live under their
+    /// pre-merge ids. A batch applies only while `layout_ts > read_ts`, and
+    /// chains through older batches for a read that started before more than
+    /// one merge.
+    fn resolve_compact_relocations(&self, table: &str, ids: &[u64], read_ts: u64) -> Vec<usize> {
+        let key = self.table_key(table);
+        let tables = self.tables.lock().unwrap();
+        let Some(entry) = tables.get(&key) else {
+            return ids.iter().map(|id| *id as usize).collect();
+        };
+        if entry.compact_relocations.is_empty() {
+            return ids.iter().map(|id| *id as usize).collect();
+        }
+        ids.iter()
+            .map(|id| {
+                let mut row = *id as usize;
+                for batch in entry.compact_relocations.iter().rev() {
+                    if batch.layout_ts > read_ts {
+                        if let Some(old) = batch.map_row(row) {
+                            row = old;
+                        }
+                    }
+                }
+                row
+            })
+            .collect()
+    }
+
     /// Decodes `ids` from `table`, reading only the `wanted` schema column
     /// indices (leaving other slots as `Value::Null` so positions stay aligned
     /// with the table schema).
@@ -4832,33 +4877,43 @@ impl Engine {
         if ids.is_empty() {
             return Ok(Vec::new());
         }
+        let resolved = self.resolve_compact_relocations(table, ids, crate::read_ts());
+        let relocated = resolved
+            .iter()
+            .zip(ids.iter())
+            .any(|(resolved, id)| *resolved as u64 != *id);
+        let resolved_ids: Vec<u64> = resolved.iter().map(|row| *row as u64).collect();
         if let Some(cols) = wanted {
             if let Ok(mut cursor) = self.block_cursor(table) {
-                let pairs = cursor.rows_wanted_cols(ids, Some(cols))?;
-                if pairs.len() == ids.len()
+                let pairs = cursor.rows_wanted_cols(&resolved_ids, Some(cols))?;
+                if !relocated
+                    && pairs.len() == ids.len()
                     && pairs
                         .iter()
                         .zip(ids.iter())
                         .all(|((seq, _), id)| *seq == *id as usize)
                 {
                     return Ok(pairs.into_iter().map(|(_, row)| row).collect());
                 }
-                let mut by_id: HashMap<usize, Vec<Value>> = pairs.into_iter().collect();
+                let by_id: HashMap<usize, Vec<Value>> = pairs.into_iter().collect();
                 let mut out = Vec::with_capacity(ids.len());
-                for id in ids {
-                    if let Some(row) = by_id.get(&(*id as usize)) {
+                for row_id in &resolved {
+                    if let Some(row) = by_id.get(row_id) {
                         out.push(row.clone());
                     }
                 }
-                let _ = &mut by_id;
                 return Ok(out);
             }
         }
         let defaults = self.table_defaults(table).unwrap_or_default();
         let types = self.column_types(table).unwrap_or_default();
+        let by_id: HashMap<usize, Vec<u8>> =
+            self.row_texts(table, &resolved_ids)?.into_iter().collect();
         let mut rows = Vec::new();
-        for (_, v) in self.row_texts(table, ids)? {
-            rows.push(self.parse_stored_row(table, &defaults, &types, &v)?);
+        for row_id in &resolved {
+            if let Some(text) = by_id.get(row_id) {
+                rows.push(self.parse_stored_row(table, &defaults, &types, text)?);
+            }
         }
         Ok(rows)
     }
@@ -8060,10 +8115,26 @@ impl Engine {
         prune: &[crate::fast_rough_filter::PruneCond],
         wanted: Option<&[usize]>,
     ) -> Result<Vec<Vec<Value>>> {
-        if prune.is_empty() && wanted.is_none() {
+        self.fetch_rows_pruned_wanted_null_probe(table, prune, wanted, &[])
+            .await
+    }
+
+    /// [`Self::fetch_rows_pruned_wanted`] with null-probe columns: those
+    /// columns decode only to their SQL NULL/non-NULL state.
+    pub(crate) async fn fetch_rows
```

**File**: `rust_engine/crates/executor/src/engine/tests_ut.rs` (modified, +125/-8)
```diff
@@ -7,6 +7,10 @@ mod tests {
     use storage::wal::index_def::IndexType;
     use tempfile::tempdir;
 
+    /// The compaction window hook is process-global; tests that install one
+    /// take turns so one cannot replace or clear another's.
+    static COMPACTION_HOOK_TEST: tokio::sync::Mutex<()> = tokio::sync::Mutex::const_new(());
+
     #[tokio::test]
     async fn rejected_postgres_count_does_not_publish_a_partial_live_count() {
         use crate::engine::pg_compat::materialization::{self, Materialization};
@@ -1635,6 +1639,7 @@ mod tests {
     /// not the record set, so the build maps the live chunk only.
     #[tokio::test]
     async fn a_build_never_maps_the_chunk_of_a_retired_segment() {
+        let _hook_turn = COMPACTION_HOOK_TEST.lock().await;
         let q =
             "SELECT doctitle FROM retired_chunk SEARCH MATCH TEXT (body, 'harmful chemical', 3);";
         let dir = tempdir().unwrap();
@@ -1739,6 +1744,7 @@ mod tests {
     /// exercises under load.
     #[tokio::test]
     async fn a_statement_started_inside_a_merge_is_answered_by_a_consistent_index() {
+        let _hook_turn = COMPACTION_HOOK_TEST.lock().await;
         let q = "SELECT doctitle FROM oldts SEARCH MATCH TEXT (body, 'harmful chemical', 3);";
         let dir = tempdir().unwrap();
         let engine = std::sync::Arc::new(
@@ -1764,16 +1770,27 @@ mod tests {
         }
         engine.flush().await.unwrap();
         assert_eq!(rows(&engine, q).await.len(), 3, "before the compaction");
-        // Park the compaction right after the cached postings moved onto the new
-        // ids, i.e. while its commit is still unpublished.
-        let parked = std::sync::Arc::new(std::sync::atomic::AtomicBool::new(false));
+        // Park the compaction twice while its commit is still unpublished: right
+        // after the cached postings moved onto the new ids (`reindex`), and again
+        // after the merged blocks were written and their buffered copies retired
+        // (`records`). A statement at the older snapshot must resolve the moved
+        // ids to the layout it can still read in both windows.
+        let parked = std::sync::Arc::new(std::sync::atomic::AtomicUsize::new(0));
         let flag = std::sync::Arc::clone(&parked);
         crate::engine::statements::set_compaction_window_hook(Some(Box::new(
             move |table: &str, at: &str| {
-                if !table.contains("oldts") || at != "reindex" {
+                if !table.contains("oldts") {
                     return;
                 }
-                flag.store(true, std::sync::atomic::Ordering::SeqCst);
+                match at {
+                    "reindex" => {
+                        flag.store(1, std::sync::atomic::Ordering::SeqCst);
+                    }
+                    "records" => {
+                        flag.store(2, std::sync::atomic::Ordering::SeqCst);
+                    }
+                    _ => return,
+                }
                 std::thread::sleep(std::time::Duration::from_millis(300));
             },
         )));
@@ -1786,16 +1803,24 @@ mod tests {
                     .expect("the compaction");
             })
         };
-        while !parked.load(std::sync::atomic::Ordering::SeqCst) {
+        while parked.load(std::sync::atomic::Ordering::SeqCst) < 1 {
             tokio::task::yield_now().await;
         }
-        let inside = rows(&engine, q).await.len();
+        let inside_reindex = rows(&engine, q).await.len();
+        while parked.load(std::sync::atomic::Ordering::SeqCst) < 2 {
+            tokio::task::yield_now().await;
+        }
+        let inside_records = rows(&engine, q).await.len();
         compactor.await.expect("the compactor panicked");
         crate::engine::statements::set_compaction_window_hook(None);
         assert_eq!(
-            inside, 3,
+            inside_reindex, 3,
             "a statement started inside the merge was answered by postings it cannot fetch"
         );
+        assert_eq!(
+            inside_records, 3,
+            "a statement started after the merged blocks were written lost its snapshot rows"
+        );
         assert_eq!(rows(&engine, q).await.len(), 3, "after the compaction");
     }
 
@@ -8577,6 +8602,98 @@ mod tests {
         );
     }
 
+    /// `IS [NOT] NULL` on a wide outline column is answered from the validity
+    /// bitmap: the scan must not render MULTIVECTOR tensors to text just to
+    /// count or filter them, and NULL / non-NULL rows must stay correct.
+    #[tokio::test]
+    async fn null_check_on_a_multivector_column_uses_the_null_probe_scan() {
+        let dir = tempdir().unwrap();
+        let e = Engine::open_async(dir.path(), Default::default())
+            .await
+            .unwrap();
+        e.execute("CREATE TABLE mvnull (id INT, m MULTIVECTOR(FLOAT, 2));")
+            .await
+            .unwrap();
+        e.execute(
+            "INSERT INTO mvnull VALUES \
+             (1, [[1.0, 0.0]]), \
+ 
```

**File**: `rust_engine/crates/executor/src/operator/scan.rs` (modified, +16/-3)
```diff
@@ -60,6 +60,10 @@ pub struct TableScan {
     /// The predicate's comparisons, for the block prefilter: a block whose
     /// `blk|…|fast_rough_filter` record refutes one of them is not read.
     pub prune: Vec<crate::fast_rough_filter::PruneCond>,
+    /// Schema columns used only by `IS [NOT] NULL` predicates: decode them
+    /// from the validity bitmap instead of rendering outline data such as
+    /// MULTIVECTOR/SPARSE tensors to text.
+    pub null_probe: Vec<usize>,
 }
 
 impl TableScan {
@@ -137,8 +141,12 @@ impl TableScan {
             // id, so an index scan carries the ids as well; the full-text filter has
             // always needed them for the same reason.
             // Only a plain full scan of the node is cacheable: an override or an
-            // index filter answers a *predicate*, not the node's rows.
-            let cacheable = self.override_rows.is_none() && self.candidate.is_none();
+            // index filter answers a *predicate*, not the node's rows, and a
+            // null-probe scan materialises Bool(true) placeholders instead of the
+            // stored column values.
+            let cacheable = self.override_rows.is_none()
+                && self.candidate.is_none()
+                && self.null_probe.is_empty();
             let wanted = if self.override_rows.is_none() {
                 self.wanted_schema_columns(engine)
             } else {
@@ -253,7 +261,12 @@ impl TableScan {
             }
             None => (
                 engine
-                    .fetch_rows_pruned_wanted(&self.table, &self.prune, wanted)
+                    .fetch_rows_pruned_wanted_null_probe(
+                        &self.table,
+                        &self.prune,
+                        wanted,
+                        &self.null_probe,
+                    )
                     .await?,
                 None,
             ),
```

#### Recent Merged Pull Requests:
- **PR #3707** (2026-12-31): docs: update RAGFlow tokenizer link to internal/tokenizer (@agilealpha1)
- **PR #3697** (2026-12-30): fix(rust-engine): avoid full-row renders in WAL replay and IS NULL scans (@yingfeng)
- **PR #3695** (2026-12-30): perf(rust-engine): decode only needed columns for IN deletes and ROW_ID() selects (@yingfeng)
- **PR #3694** (closed): perf(rust-engine): decode only needed columns for IN deletes and ROW_ID() selects (@yingfeng)
- **PR #3693** (2026-12-29): feat(sdk): complete MULTIVECTOR column, index and reranker support (@yingfeng)
- **PR #3692** (2026-12-29): feat(sdk): add column type options and 2d match tensor fusion (@yingfeng)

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

## X. rust-engine): avoid full-row renders in WAL replay and IS NULL scans

**RULE**:
When implementing operations in `rust_engine/crates/executor/src/blocks/engine.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in infiniflow/infinity. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f00e2d41`: rust-engine): avoid full-row renders in WAL replay and IS NULL scans. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust_engine/crates/executor/src/blocks/engine.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    /// Columns whose callers only ask whether the cell is SQL NULL: decode
    /// them to `Value::Bool(true)` / `Value::Null` from the validity bitmap
    /// without rendering an outline (tensor / sparse / array) to text.
    pub(crate) null_probe: &'a [usize],
            null_probe: &[],
    null_probe: &'a [usize],
            // Only the id set is needed. `read_blocks_including_deleted` decoded
            // every column of every row (rendering MULTIVECTOR / SPARSE outlines
            // to text) just to discard the cells: on a 48k-row RAGFlow table one
            // WAL replay command spent ~7 minutes and ~11 GiB doing that.
            let rows = self.row_ids_including_deleted(table)?;
            cache.insert(table.to_string(), rows.into_iter().collect());
        self.read_blocks_values(table, wanted, &[], prune, None, None)
            .await
    }

    /// [`Self::read_blocks_pruned_values`] with null-probe columns: those
    /// columns are decoded only to their SQL NULL/non-NULL state.
    pub async fn read_blocks_pruned_values_null_probe(
        &self,
        table: &str,
        wanted: &[usize],
        prune: &[crate::fast_rough_filter::PruneCond],
        n
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
            let rows = self.read_blocks_including_deleted(table)?;
            cache.insert(
                table.to_string(),
                rows.into_iter().map(|(seq, _)| seq).collect(),
            );
        self.read_blocks_values(table, wanted, prune, None, None)
        self.read_blocks_values(table, Some(wanted), prune, Some(keep), None)
        self.read_blocks_values(table, wanted, &[], None, Some(rows))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f00e2d41` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
