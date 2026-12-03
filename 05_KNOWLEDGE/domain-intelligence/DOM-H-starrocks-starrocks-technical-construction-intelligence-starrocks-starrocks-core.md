# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: StarRocks/starrocks Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "StarRocks/starrocks",
  "source_url": "https://github.com/StarRocks/starrocks",
  "source_version": "0777e710",
  "license": "Apache-2.0",
  "timestamp": "2026-12-03T18:26:57.945Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-starrocks-starrocks",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [StarRocks/starrocks](https://github.com/StarRocks/starrocks) (Revision: `0777e710`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-03T18:26:57.945Z`  
> **Learning ID**: `learn-github-starrocks-starrocks`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from StarRocks/starrocks:

# Forensic Learning Record (Deep Inspection): StarRocks/starrocks

> **Canonical Artifact**: `07_PROJECT_LEARNING/starrocks-starrocks-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/StarRocks/starrocks](https://github.com/StarRocks/starrocks))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T18:26:56.575Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `StarRocks/starrocks`
- **Description**: The world's fastest open query engine for sub-second analytics both on and off the data lakehouse. With the flexibility to support nearly any scenario, StarRocks provides best-in-class performance for multi-dimensional analytics, real-time analytics, and ad-hoc queries. A Linux Foundation project.
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 12313 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `be/src/agent/task_worker_pool.cpp`
```
// Copyright 2021-present StarRocks, Inc. All rights reserved.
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

// This file is based on code available under the Apache license here:
//   https://github.com/apache/incubator-doris/blob/master/be/src/agent/task_worker_pool.cpp

// Licensed to the Apache Software Foundation (ASF) under one
// or more contributor license agreements.  See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership.  The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License.  You may obtain a copy of the License at
//
//   http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing,
// software distributed under the License is distributed on an
// "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
// KIND, either express or implied.  See the License for the
// specific language governing permissions and limitations
// under the License.

#include "agent/task_worker_pool.h"

#include <atomic>
#include <chrono>
#include <condition_variable>
#include <ctime>
#include <sstream>
#include <string>

#include "agent/agent_metrics.h"
#include "agent/agent_server.h"
#include "agent/finish_task.h"
#include "agent/publish_version.h"
#include "agent/publish_version_manager.h"
#include "agent/report_task.h"
#include "agent/resource_group_usage_recorder.h"
#include "agent/task_signatures_manager.h"
#include "base/simd/simd.h"
#include "cache/datacache.h"
#include "cache/datacache_utils.h"
#include "common/config_agent_fwd.h"
#include "common/config_metrics_fwd.h"
#include "common/config_network_fwd.h"
#include "common/status.h"
#include "common/system/backend_options.h"
#include "common/system/master_info.h"
#include "common/thread/thread.h"
#include "common/util/misc.h"
#include "compute_env/workgroup/work_group.h"
#include "compute_env/workgroup/work_group_manager.h"
#include "data_workflows/clone/engine_clone_task.h"
#include "data_workflows/load/engine_batch_load_task.h"
#include "exec/exec_env.h"
#include "exec/pipeline/query_context.h"
#include "exec/runtime/query_context_manager.h"
#include "fs/fs_util.h"
#include "gen_cpp/DataCache_types.h"
#include "gen_cpp/Types_types.h"
#include "runtime/current_thread.h"
#include "storage/data_dir.h"
#include "storage/lake/tablet_manager.h"
#include "storage/snapshot_manager.h"
#include "storage/storage_engine.h"
#include "storage/storage_metrics.h"
#include "storage/update_manager.h"
#include "storage/utils.h"
#include "storage_primitive/storage_ids.h"

namespace starrocks {

namespace {
static void wait_for_disk_report_notify(const std::function<bool()>& stop_waiting) {
    auto deadline = std::chrono::steady_clock::now() + std::chrono::seconds(config::report_disk_state_interval_seconds);
    bool notified = false;
    do {
        // take 1 second per step
        notified = StorageEngine::instance()->wait_for_report_notify(1, false);
    } while (!notified && std::chrono::steady_clock::now() < deadline && !stop_waiting());
}

static void wait_for_tablet_report_notify(const std::function<bool()>& stop_waiting) {
    auto deadline = std::chrono::steady_clock::now() + std::chrono::seconds(config::report_tablet_interval_seconds);
    bool notified = false;
    do {
        // take 1 second per step
        notified = StorageEngine::instance()->wait_for_report_notify(1, true);
    } while (!notified
             // if the regular report is stopped, there will be no deadline
             && (ReportOlapTableTaskWorkerPool::is_regular_report_stopped() ||
                 std::chrono::steady_clock::now() < deadline) &&
             !stop_waiting());
}
} // namespace

const size_t PUBLISH_VERSION_BATCH_SIZE = 10;

std::atomic<int64_t> g_report_version(time(nullptr) * 10000);

using std::swap;

int64_t curr_report_version() {
    return g_report_version.load();
}

int64_t next_report_version() {
    return ++g_report_version;
}

template <class AgentTaskRequest>
TaskWorkerPool<AgentTaskRequest>::TaskWorkerPool(ExecEnv* env, int worker_count)
        : _env(env), _worker_thread_condition_variable(new std::condition_variable()), _worker_count(worker_count) {
    _backend.__set_host(BackendOptions::get_localhost());
    _backend.__set_be_port(config::be_port);
    _backend.__set_http_port(config::be_http_port);
}

template <class AgentTaskRequest>
TaskWorkerPool<AgentTaskRequest>::~TaskWorkerPool() {
    stop();
    for (uint32_t i = 0; i < _worker_count; ++i) {
        if (_worker_threads[i].joinable()) {
            _worker_threads[i].join();
        }
    }
    delete _worker_thread_condition_variable;
}

template <class AgentTaskRequest>
void TaskWorkerPool<AgentTaskRequest>::start() {
    for (uint32_t i = 0; i < _worker_count; i++) {
        _spawn_callback_worker_thread(_callback_function);
    }
}

template <class AgentTaskRequest>
void TaskWorkerPool<AgentTaskRequest>::stop() {
    _stopped = true;
    _worker_thread_condition_variable->notify_all();
}

template <class AgentTaskRequest>
size_t TaskWorkerPool<AgentTaskRequest>::_push_task(AgentTaskRequestPtr task) {
    std::unique_lock l(_worker_thread_lock);
    _tasks.emplace_back(std::move(task));
    _worker_thread_condition_variable->notify_one();
    return _tasks.size();
}

template <class AgentTaskRequest>
typename TaskWorkerPool<AgentTaskRequest>::AgentTaskRequestPtr TaskWorkerPool<AgentTaskRequest>::_pop_task() {
    std::unique_lock l(_worker_thread_lock);
    _worker_thread_condition_variable->wait(l, [&]() { return !_tasks.empty() || _stopped; });
    if (!_stopped) {
        auto ret = std::move(_tasks.front());
        _tasks.pop_front();
        return ret;
    }
    return nullptr;
}

template <class AgentTaskRequest>
typename TaskWorkerPool<AgentTaskRequest>::AgentTaskRequestPtr TaskWorkerPool<AgentTaskRequest>::_pop_task(
        TPriority::type pri) {
    std::unique_lock l(_worker_thread_lock);
    _worker_thread_condition_variable->wait(l, [&]() { return !_tasks.empty() || _stopped; });
    if (_stopped) {
        return nullptr;
    }
    for (int64_t i = static_cast<int64_t>(_tasks.size()) - 1; i >= 0; --i) {
        auto& task = _tasks[i];
        if (task->isset.priority && task->priority == pri) {
            auto ret = std::move(task);
            _tasks.erase(_tasks.begin() + i);
            return ret;
        }
    }
    return nullptr;
}

template <class AgentTaskRequest>
void TaskWorkerPool<AgentTaskRequest>::submit_task(const TAgentTaskRequest& task) {
    const TTaskType::type task_type = task.task_type;
    int64_t signature = task.signature;

    std::string type_str;
    EnumToString(TTaskType, task_type, type_str);

    std::pair<bool, size_t> register_pair = register_task_info(task_type, signature);
    if (register_pair.first) {
        // Set the receiving time of task so that we can determine whether it is timed out later
        auto new_task = _convert_task(task, time(nullptr));
        size_t task_count = _push_task(std::move(new_task));
        VLOG(1) << "Submit task success. type=" << type_str << ", signature=" << signature
                << ", task_count_in_queue=" << task_count;
    } else {
        LOG(INFO) << "Submit task failed, already exists type=" << type_str << ", signature=" << signature;
    }
}

template <class AgentTaskRequest>
void TaskWorkerPool<AgentTaskRequest>::submit_tasks(const std::vector<const TAgentTaskRequest*>& tasks) {
    DCHECK(!tasks.empty());
    std::string type_str;
    size_t task_count = tasks.size();
    const TTaskType::type task_type = tasks[0]->task_type;
    EnumToString(TTaskType, task_type, type_str);
    const auto recv_time = time(nullptr);
    auto failed_task = batch_register_task_info(tasks);

    size_t non_zeros = SIMD::count_nonzero(failed_task);

    std::stringstream fail_ss;
    std::stringstream succ_ss;
    size_t fail_counter = non_zeros;
    size_t succ_counter = task_count - non_zeros;
    for (int i = 0; i < failed_task.size(); ++i) {
        if (failed_task[i] == 1) {
            fail_ss << tasks[i]->signature;
            fail_counter--;
            if (fail_counter > 0) {
                fail_ss << ",";
            }
        } else {
            succ_ss << tasks[i]->signature;
            succ_counter--;
            if (succ_counter > 0) {
                succ_ss << ",";
            }
        }
    }
    if (fail_ss.str().length() > 0) {
        LOG(INFO) << "fail to register task. type=" << type_str << ", signatures=[" << fail_ss.str() << "]";
    }

    size_t queue_size = 0;
    {
        std::unique_lock l(_worker_thread_lock);
        if (UNLIKELY(task_type == TTaskType::REALTIME_PUSH &&
                     tasks[0]->push_req.push_type == TPushType::CANCEL_DELETE)) {
            for (size_t i = 0; i < task_count; i++) {
                if (failed_task[i] == 0) {
                    auto new_task = _convert_task(*tasks[i], recv_time);
                    _tasks.emplace_front(std::move(new_task));
                }
            }
        } else {
            for (size_t i = 0; i < task_count; i++) {
                if (failed_task[i] == 0) {
                    auto new_task = _convert_task(*tasks[i], recv_time);
                    _tasks.emplace_back(std::move(new_task));
                }
            }
        }
        queue_size = _tasks.size();
        _worker_thread_condition_variable
```

### Core Architecture Module: `be/src/agent/task_worker_pool.h`
```
// Copyright 2021-present StarRocks, Inc. All rights reserved.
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

// This file is based on code available under the Apache license here:
//   https://github.com/apache/incubator-doris/blob/master/be/src/agent/task_worker_pool.h

// Licensed to the Apache Software Foundation (ASF) under one
// or more contributor license agreements.  See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership.  The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License.  You may obtain a copy of the License at
//
//   http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing,
// software distributed under the License is distributed on an
// "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
// KIND, either express or implied.  See the License for the
// specific language governing permissions and limitations
// under the License.

#pragma once
#include <atomic>
#include <condition_variable>
#include <deque>
#include <memory>
#include <mutex>
#include <thread>
#include <vector>

#include "agent/agent_common.h"
#include "agent/status.h"
#include "agent/utils.h"
#include "common/system/cpu_usage_info.h"
#include "gen_cpp/AgentService_types.h"
#include "gen_cpp/HeartbeatService_types.h"
#include "storage/storage_engine.h"

namespace starrocks {

class ExecEnv;

int64_t curr_report_version();
int64_t next_report_version();

class TaskWorkerPoolBase {
public:
    static AgentStatus get_tablet_info(TTabletId tablet_id, TSchemaHash schema_hash, int64_t signature,
                                       TTabletInfo* tablet_info);

protected:
    static std::atomic<int64_t> _s_report_version;
};

template <class AgentTaskRequest>
class TaskWorkerPool : public TaskWorkerPoolBase {
public:
    typedef void* (*CALLBACK_FUNCTION)(void*);

    TaskWorkerPool(ExecEnv* env, int worker_num);
    virtual ~TaskWorkerPool();

    // start the task worker callback thread
    void start();

    // stop the task worker callback thread
    void stop();

    // Submit task to task pool
    //
    // Input parameters:
    // * task: the task need callback thread to do
    void submit_task(const TAgentTaskRequest& task);
    void submit_tasks(const std::vector<const TAgentTaskRequest*>& task);

    size_t num_queued_tasks() const;

    TaskWorkerPool(const TaskWorkerPool&) = delete;
    const TaskWorkerPool& operator=(const TaskWorkerPool&) = delete;

protected:
    void _spawn_callback_worker_thread(CALLBACK_FUNCTION callback_func);

    using AgentTaskRequestPtr = std::shared_ptr<AgentTaskRequest>;

    virtual AgentTaskRequestPtr _convert_task(const TAgentTaskRequest& task, time_t recv_time) = 0;

    size_t _push_task(AgentTaskRequestPtr task);
    AgentTaskRequestPtr _pop_task();
    AgentTaskRequestPtr _pop_task(TPriority::type pri);

    TBackend _backend;
    ExecEnv* _env;

    // Protect task queue
    mutable std::mutex _worker_thread_lock;
    std::condition_variable* _worker_thread_condition_variable;
    std::deque<AgentTaskRequestPtr> _tasks;

    uint32_t _worker_count = 0;
    uint32_t _sleeping_count = 0;
    CALLBACK_FUNCTION _callback_function = nullptr;

    std::atomic<bool> _stopped{false};
    std::vector<std::thread> _worker_threads;
}; // class TaskWorkerPool

class PushTaskWorkerPool : public TaskWorkerPool<PushReqAgentTaskRequest> {
public:
    PushTaskWorkerPool(ExecEnv* env, int worker_num) : TaskWorkerPool(env, worker_num) {
        _callback_function = _worker_thread_callback;
    }

private:
    static void* _worker_thread_callback(void* arg_this);

    AgentTaskRequestPtr _convert_task(const TAgentTaskRequest& task, time_t recv_time) override {
        return std::make_shared<PushReqAgentTaskRequest>(task, task.push_req, recv_time);
    }
};

class PublishVersionTaskWorkerPool : public TaskWorkerPool<PublishVersionAgentTaskRequest> {
public:
    PublishVersionTaskWorkerPool(ExecEnv* env, int worker_num) : TaskWorkerPool(env, worker_num) {
        _callback_function = _worker_thread_callback;
    }

private:
    static void* _worker_thread_callback(void* arg_this);

    AgentTaskRequestPtr _convert_task(const TAgentTaskRequest& task, time_t recv_time) override {
        return std::make_shared<PublishVersionAgentTaskRequest>(task, task.publish_version_req, recv_time);
    }
};

class DeleteTaskWorkerPool : public TaskWorkerPool<PushReqAgentTaskRequest> {
public:
    DeleteTaskWorkerPool(ExecEnv* env, int worker_num) : TaskWorkerPool(env, worker_num) {
        _callback_function = _worker_thread_callback;
    }

private:
    static void* _worker_thread_callback(void* arg_this);

    AgentTaskRequestPtr _convert_task(const TAgentTaskRequest& task, time_t recv_time) override {
        return std::make_shared<PushReqAgentTaskRequest>(task, task.push_req, recv_time);
    }
};

class ReportTaskWorkerPool : public TaskWorkerPool<AgentTaskRequestWithoutReqBody> {
public:
    ReportTaskWorkerPool(ExecEnv* env, int worker_num) : TaskWorkerPool(env, worker_num) {
        _callback_function = _worker_thread_callback;
    }

private:
    static void* _worker_thread_callback(void* arg_this);

    AgentTaskRequestPtr _convert_task(const TAgentTaskRequest& task, time_t recv_time) override {
        return std::make_shared<AgentTaskRequestWithoutReqBody>(task, recv_time);
    }
};

class ReportDiskStateTaskWorkerPool : public TaskWorkerPool<AgentTaskRequestWithoutReqBody> {
public:
    ReportDiskStateTaskWorkerPool(ExecEnv* env, int worker_num) : TaskWorkerPool(env, worker_num) {
        _callback_function = _worker_thread_callback;
    }

private:
    static void* _worker_thread_callback(void* arg_this);

    AgentTaskRequestPtr _convert_task(const TAgentTaskRequest& task, time_t recv_time) override {
        return std::make_shared<AgentTaskRequestWithoutReqBody>(task, recv_time);
    }
};

class ReportOlapTableTaskWorkerPool : public TaskWorkerPool<AgentTaskRequestWithoutReqBody> {
public:
    ReportOlapTableTaskWorkerPool(ExecEnv* env, int worker_num) : TaskWorkerPool(env, worker_num) {
        _callback_function = _worker_thread_callback;
    }

    static void set_regular_report_stopped(bool stop) { _regular_report_stopped.store(stop); }

    static bool is_regular_report_stopped() { return _regular_report_stopped.load(); }

private:
    static std::atomic<bool> _regular_report_stopped;

    static void* _worker_thread_callback(void* arg_this);

    AgentTaskRequestPtr _convert_task(const TAgentTaskRequest& task, time_t recv_time) override {
        return std::make_shared<AgentTaskRequestWithoutReqBody>(task, recv_time);
    }
};

class ReportWorkgroupTaskWorkerPool : public TaskWorkerPool<AgentTaskRequestWithoutReqBody> {
public:
    ReportWorkgroupTaskWorkerPool(ExecEnv* env, int worker_num) : TaskWorkerPool(env, worker_num) {
        _callback_function = _worker_thread_callback;
    }

private:
    static void* _worker_thread_callback(void* arg_this);

    AgentTaskRequestPtr _convert_task(const TAgentTaskRequest& task, time_t recv_time) override {
        return std::make_shared<AgentTaskRequestWithoutReqBody>(task, recv_time);
    }
};

class ReportResourceUsageTaskWorkerPool : public TaskWorkerPool<AgentTaskRequestWithoutReqBody> {
public:
    ReportResourceUsageTaskWorkerPool(ExecEnv* env, int worker_num) : TaskWorkerPool(env, worker_num) {
        _callback_function = _worker_thread_callback;
    }

private:
    static void* _worker_thread_callback(void* arg_this);

    AgentTaskRequestPtr _convert_task(const TAgentTaskRequest& task, time_t recv_time) override {
        return std::make_shared<AgentTaskRequestWithoutReqBody>(task, recv_time);
    }

private:
    CpuUsageRecorder _cpu_usage_recorder;
};

class ReportDataCacheMetricsTaskWorkerPool final : public TaskWorkerPool<AgentTaskRequestWithoutReqBody> {
public:
    ReportDataCacheMetricsTaskWorkerPool(ExecEnv* env, int worker_num) : TaskWorkerPool(env, worker_num) {
        _callback_function = _worker_thread_callback;
    }

private:
    static void* _worker_thread_callback(void* arg_this);

    AgentTaskRequestPtr _convert_task(const TAgentTaskRequest& task, time_t recv_time) override {
        return std::make_shared<AgentTaskRequestWithoutReqBody>(task, recv_time);
    }
};

} // namespace starrocks

```

### Core Architecture Module: `be/src/agent/utils.cpp`
```
// Copyright 2021-present StarRocks, Inc. All rights reserved.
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

// This file is based on code available under the Apache license here:
//   https://github.com/apache/incubator-doris/blob/master/be/src/agent/utils.cpp

// Licensed to the Apache Software Foundation (ASF) under one
// or more contributor license agreements.  See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership.  The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License.  You may obtain a copy of the License at
//
//   http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing,
// software distributed under the License is distributed on an
// "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
// KIND, either express or implied.  See the License for the
// specific language governing permissions and limitations
// under the License.

#include "agent/utils.h"

#include <sstream>

#include "common/status.h"
#include "common/system/master_info.h"
#include "platform/thrift_rpc_helper.h"

using std::map;
using std::string;
using std::stringstream;
using std::vector;

namespace starrocks {

AgentStatus MasterServerClient::finish_task(const TFinishTaskRequest& request, TMasterResult* result) {
    Status client_status;
    TNetworkAddress network_address = get_master_address();

    client_status = ThriftRpcHelper::rpc<FrontendServiceClient>(
            network_address.hostname, network_address.port,
            [&result, &request](FrontendServiceConnection& client) { client->finishTask(*result, request); });

    if (!client_status.ok()) {
        LOG(WARNING) << "Fail to finish_task. "
                     << "host=" << network_address.hostname << ", port=" << network_address.port
                     << ", error=" << client_status;
        return STARROCKS_ERROR;
    }

    return STARROCKS_SUCCESS;
}

AgentStatus MasterServerClient::report(const TReportRequest& request, TMasterResult* result) {
    Status client_status;
    TNetworkAddress network_address = get_master_address();

    client_status = ThriftRpcHelper::rpc<FrontendServiceClient>(
            network_address.hostname, network_address.port,
            [&result, &request](FrontendServiceConnection& client) { client->report(*result, request); });

    if (!client_status.ok()) {
        LOG(WARNING) << "Fail to report to master. "
                     << "host=" << network_address.hostname << ", port=" << network_address.port
                     << ", error=" << client_status;
        return STARROCKS_ERROR;
    }

    return STARROCKS_SUCCESS;
}

} // namespace starrocks

```

### Core Architecture Module: `be/src/agent/utils.h`
```
// Copyright 2021-present StarRocks, Inc. All rights reserved.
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

// This file is based on code available under the Apache license here:
//   https://github.com/apache/incubator-doris/blob/master/be/src/agent/utils.h

// Licensed to the Apache Software Foundation (ASF) under one
// or more contributor license agreements.  See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership.  The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License.  You may obtain a copy of the License at
//
//   http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing,
// software distributed under the License is distributed on an
// "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
// KIND, either express or implied.  See the License for the
// specific language governing permissions and limitations
// under the License.

#pragma once

#include "agent/status.h"
#include "common/util/thrift_client_cache.h"
#include "gen_cpp/FrontendService.h"
#include "gen_cpp/FrontendService_types.h"
#include "gen_cpp/HeartbeatService_types.h"

namespace starrocks {

class MasterServerClient {
public:
    explicit MasterServerClient() = default;
    virtual ~MasterServerClient() = default;

    // Reprot finished task to the master server
    //
    // Input parameters:
    // * request: The infomation of finished task
    //
    // Output parameters:
    // * result: The result of report task
    virtual AgentStatus finish_task(const TFinishTaskRequest& request, TMasterResult* result);

    // Report tasks/olap tablet/disk state to the master server
    //
    // Input parameters:
    // * request: The infomation to report
    //
    // Output parameters:
    // * result: The result of report task
    virtual AgentStatus report(const TReportRequest& request, TMasterResult* result);

    MasterServerClient(const MasterServerClient&) = delete;
    const MasterServerClient& operator=(const MasterServerClient&) = delete;
};

} // namespace starrocks

```

### Core Architecture Module: `be/src/base/bit/bit_stream_utils.h`
```
// Copyright 2021-present StarRocks, Inc. All rights reserved.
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

// This file is based on code available under the Apache license here:
//   https://github.com/apache/incubator-doris/blob/master/be/src/util/bit_stream_utils.h

// Licensed to the Apache Software Foundation (ASF) under one
// or more contributor license agreements.  See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership.  The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License.  You may obtain a copy of the License at
//
//   http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing,
// software distributed under the License is distributed on an
// "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
// KIND, either express or implied.  See the License for the
// specific language governing permissions and limitations
// under the License.
#pragma once

#include "base/bit/bit_util.h"
#include "base/string/faststring.h"

using starrocks::BitUtil;

namespace starrocks {

// Utility class to write bit/byte streams.  This class can write data to either be
// bit packed or byte aligned (and a single stream that has a mix of both).
class BitWriter {
public:
    // buffer: buffer to write bits to.
    explicit BitWriter(faststring* buffer) : buffer_(buffer) { Clear(); }

    void Clear() {
        buffered_values_ = 0;
        byte_offset_ = 0;
        bit_offset_ = 0;
        buffer_->clear();
    }

    // Returns a pointer to the underlying buffer
    faststring* buffer() const { return buffer_; }

    // The number of current bytes written, including the current byte (i.e. may include a
    // fraction of a byte). Includes buffered values.
    int bytes_written() const { return byte_offset_ + BitUtil::Ceil(bit_offset_, 8); }

    // Writes a value to buffered_values_, flushing to buffer_ if necessary.  This is bit
    // packed.
    void PutValue(uint64_t v, int num_bits);

    // Writes v to the next aligned byte using num_bits. If T is larger than num_bits, the
    // extra high-order bits will be ignored.
    template <typename T>
    void PutAligned(T v, int num_bits);

    // Write a Vlq encoded int to the buffer. The value is written byte aligned.
    // For more details on vlq: en.wikipedia.org/wiki/Variable-length_quantity
    void PutVlqInt(uint32_t v);

    // Writes an int zigzag encoded.
    void PutZigZagVlqInt(int32_t v);

    // Write a Vlq encoded int64 to the buffer.  Returns false if there was not enough room.
    // The value is written byte aligned.
    // For more details on vlq: en.wikipedia.org/wiki/Variable-length_quantity
    void PutVlqInt(uint64_t v);

    // Writes an int64 zigzag encoded.
    void PutZigZagVlqInt(int64_t v);

    // Get the index to the next aligned byte and advance the underlying buffer by num_bytes.
    size_t GetByteIndexAndAdvance(int num_bytes) {
        uint8_t* ptr = GetNextBytePtr(num_bytes);
        return ptr - buffer_->data();
    }

    // Get a pointer to the next aligned byte and advance the underlying buffer by num_bytes.
    uint8_t* GetNextBytePtr(int num_bytes);

    // Flushes all buffered values to the buffer. Call this when done writing to the buffer.
    // If 'align' is true, buffered_values_ is reset and any future writes will be written
    // to the next byte boundary.
    void Flush(bool align = false);

    // Maximum byte length of a vlq encoded int
    static const int MAX_VLQ_BYTE_LEN = 5;

private:
    // Bit-packed values are initially written to this variable before being memcpy'd to
    // buffer_. This is faster than writing values byte by byte directly to buffer_.
    uint64_t buffered_values_;

    faststring* buffer_;
    int byte_offset_; // Offset in buffer_
    int bit_offset_;  // Offset in buffered_values_
};

// Utility class to read bit/byte stream.  This class can read bits or bytes
// that are either byte aligned or not.  It also has utilities to read multiple
// bytes in one read (e.g. encoded int).
class BitReader {
public:
    // 'buffer' is the buffer to read from.  The buffer's length is 'buffer_len'.
    BitReader(const uint8_t* buffer, int buffer_len);

    BitReader() = default;

    // Gets the next value from the buffer.  Returns true if 'v' could be read or false if
    // there are not enough bytes left. num_bits must be <= 32.
    template <typename T>
    bool GetValue(int num_bits, T* v);

    template <typename T>
    bool GetBatch(int num_bits, T* v, int num_values);

    // Reads a 'num_bytes'-sized value from the buffer and stores it in 'v'. T needs to be a
    // little-endian native type and big enough to store 'num_bytes'. The value is assumed
    // to be byte-aligned so the stream will be advanced to the start of the next byte
    // before 'v' is read. Returns false if there are not enough bytes left.
    template <typename T>
    bool GetAligned(int num_bytes, T* v);

    // Reads a vlq encoded int from the stream.  The encoded int must start at the
    // beginning of a byte. Return false if there were not enough bytes in the buffer.
    bool GetVlqInt(uint32_t* v);

    // Reads a zigzag encoded int `into` v.
    bool GetZigZagVlqInt(int32_t* v);

    // Reads a vlq encoded int64 from the stream.  The encoded int must start at
    // the beginning of a byte. Return false if there were not enough bytes in
    // the buffer.
    bool GetVlqInt(uint64_t* v);

    // Reads a zigzag encoded int64 `into` v.
    bool GetZigZagVlqInt(int64_t* v);

    // Returns the number of bytes left in the stream, not including the current byte (i.e.,
    // there may be an additional fraction of a byte).
    int bytes_left() const { return max_bytes_ - (byte_offset_ + BitUtil::Ceil(bit_offset_, 8)); }

    // Current position in the stream, by bit.
    int position() const { return byte_offset_ * 8 + bit_offset_; }

    // Rewind the stream by 'num_bits' bits
    bool Rewind(int num_bits);

    // Advance the stream by 'num_bits' bits
    bool Advance(int num_bits);

    // Advance the stream by 'num_bits' bits in O(1). Returns false and keeps the position
    // when fewer than 'num_bits' bits are left.
    bool SkipBits(int64_t num_bits);

    // Seek to a specific bit in the buffer
    bool SeekToBit(uint stream_position);

    // Maximum byte length of a vlq encoded int
    static const int MAX_VLQ_BYTE_LEN = 5;
    static const int MAX_VLQ_BYTE_LEN_INT64 = 10;

    bool is_initialized() const { return buffer_ != nullptr; }

    // Byte access for decoders that parse byte-aligned data themselves (e.g. RLE run headers): only valid
    // while is_byte_aligned(); advance_bytes() then moves past the bytes consumed that way.
    bool is_byte_aligned() const { return bit_offset_ == 0; }
    const uint8_t* aligned_byte_ptr() const { return buffer_ + byte_offset_; }
    int aligned_bytes_left() const { return max_bytes_ - byte_offset_; }
    void advance_bytes(int num_bytes);

    void reset(const uint8_t* buffer, int buffer_len);

private:
    // Used by SeekToBit() and GetValue() to fetch the
    // the next word into buffer_.
    void BufferValues();

    const uint8_t* buffer_ = nullptr;
    int max_bytes_ = 0;

    // Bytes are memcpy'd from buffer_ and values are read from this variable. This is
    // faster than reading values byte by byte directly from buffer_.
    uint64_t buffered_values_ = 0;

    int byte_offset_ = 0; // Offset in buffer_
    int bit_offset_ = 0;  // Offset in buffered_values_
};

class BatchedBitReader {
public:
    BatchedBitReader() = default;

    void reset(const uint8_t* buffer, int64_t buffer_len) {
        _buffer_pos = buffer;
        _buffer_end = buffer + buffer_len;
    }

    // Reads an unpacked 'num_bytes'-sized value from the buffer and stores it in 'v'. T
    // needs to be a little-endian native type and big enough to store 'num_bytes'.
    // Returns false if there are not enough bytes left.
    template <typename T>
    bool get_bytes(int num_bytes, T* v);

    bool skip_bytes(int num_bytes);

    // Gets up to 'num_values' bit-packed values, starting from the current byte in the
    // buffer and advance the read position. 'bit_width' must be <= 64.
    // If 'bit_width' * 'num_values' is not a multiple of 8, the trailing bytes are
    // skipped and the next UnpackBatch() call will start reading from the next byte.
    //
    // If the caller does not want to drop trailing bits, 'num_values' must be exactly the
    // total number of values the caller wants to read from a run of bit-packed values, or
    // 'bit_width' * 'num_values' must be a multiple of 8. This condition is always
    // satisfied if 'num_values' is a multiple of 32.
    //
    // The output type 'T' must be an unsigned integer.
    //
    // Returns the number of values read.
    template <typename T>
    int unpack_batch(int bit_width, int num_values, T* v);

    /// Read an unsigned ULEB-128 encoded int from the stream. The encoded int must start
    /// at the beginning of a byte. Return false if there were not enough bytes in the
    /// buffer or the int is invalid. For more details on ULEB-128:
    /// https://en.wikipedia.org/wiki/LEB128
    /// UINT_T must be an unsigned integer type.
    template <typename UINT_T>
    bool get_lleb_128(UINT_T* v);

private:
    /// 
```

### Core Architecture Module: `be/src/base/bit/bit_stream_utils.inline.h`
```
// Copyright 2021-present StarRocks, Inc. All rights reserved.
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

// This file is based on code available under the Apache license here:
//   https://github.com/apache/incubator-doris/blob/master/be/src/util/bit_stream_utils.inline.h

// Licensed to the Apache Software Foundation (ASF) under one
// or more contributor license agreements.  See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership.  The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License.  You may obtain a copy of the License at
//
//   http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing,
// software distributed under the License is distributed on an
// "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
// KIND, either express or implied.  See the License for the
// specific language governing permissions and limitations
// under the License.
#pragma once

#include <arrow/util/ubsan.h>

#include <algorithm>

#include "base/bit/bit_packing.h"
#include "base/bit/bit_stream_utils.h"
#include "base/utility/alignment.h"
#include "glog/logging.h"

using starrocks::BitUtil;

namespace starrocks {

inline void BitWriter::PutValue(uint64_t v, int num_bits) {
    DCHECK_LE(num_bits, 64);
    // Truncate the higher-order bits. This is necessary to
    // support signed values.
    v &= ~0ULL >> (64 - num_bits);

    buffered_values_ |= v << bit_offset_;
    bit_offset_ += num_bits;

    if (PREDICT_FALSE(bit_offset_ >= 64)) {
        // Flush buffered_values_ and write out bits of v that did not fit
        buffer_->reserve(ALIGN_UP(byte_offset_ + 8, 8));
        buffer_->resize(byte_offset_ + 8);
        DCHECK_LE(byte_offset_ + 8, buffer_->capacity());
        memcpy(buffer_->data() + byte_offset_, &buffered_values_, 8);
        buffered_values_ = 0;
        byte_offset_ += 8;
        bit_offset_ -= 64;
        buffered_values_ = BitUtil::ShiftRightZeroOnOverflow(v, (num_bits - bit_offset_));
    }
    DCHECK_LT(bit_offset_, 64);
}

inline void BitWriter::Flush(bool align) {
    int num_bytes = BitUtil::Ceil(bit_offset_, 8);
    buffer_->reserve(ALIGN_UP(byte_offset_ + num_bytes, 8));
    buffer_->resize(byte_offset_ + num_bytes);
    DCHECK_LE(byte_offset_ + num_bytes, buffer_->capacity());
    memcpy(buffer_->data() + byte_offset_, &buffered_values_, num_bytes);

    if (align) {
        buffered_values_ = 0;
        byte_offset_ += num_bytes;
        bit_offset_ = 0;
    }
}

inline uint8_t* BitWriter::GetNextBytePtr(int num_bytes) {
    Flush(/* align */ true);
    buffer_->reserve(ALIGN_UP(byte_offset_ + num_bytes, 8));
    buffer_->resize(byte_offset_ + num_bytes);
    uint8_t* ptr = buffer_->data() + byte_offset_;
    byte_offset_ += num_bytes;
    DCHECK_LE(byte_offset_, buffer_->capacity());
    return ptr;
}

template <typename T>
inline void BitWriter::PutAligned(T val, int num_bytes) {
    DCHECK_LE(num_bytes, sizeof(T));
    uint8_t* ptr = GetNextBytePtr(num_bytes);
    memcpy(ptr, &val, num_bytes);
}

inline void BitWriter::PutVlqInt(uint32_t v) {
    [[maybe_unused]] int num_bytes = 0;
    while ((v & 0xFFFFFF80) != 0L) {
        PutAligned<uint8_t>((v & 0x7F) | 0x80, 1);
        v >>= 7;
        DCHECK_LE(++num_bytes, MAX_VLQ_BYTE_LEN);
    }
    PutAligned<uint8_t>(v & 0x7F, 1);
}

inline void BitWriter::PutZigZagVlqInt(int32_t v) {
    uint32_t u_v = ::arrow::util::SafeCopy<uint32_t>(v);
    u_v = (u_v << 1) ^ static_cast<uint32_t>(v >> 31);
    PutVlqInt(u_v);
}

inline void BitWriter::PutVlqInt(uint64_t v) {
    while ((v & 0xFFFFFFFFFFFFFF80ULL) != 0ULL) {
        PutAligned<uint8_t>(static_cast<uint8_t>((v & 0x7F) | 0x80), 1);
        v >>= 7;
    }
    PutAligned<uint8_t>(static_cast<uint8_t>(v & 0x7F), 1);
}

inline void BitWriter::PutZigZagVlqInt(int64_t v) {
    uint64_t u_v = ::arrow::util::SafeCopy<uint64_t>(v);
    u_v = (u_v << 1) ^ static_cast<uint64_t>(v >> 63);
    PutVlqInt(u_v);
}

inline BitReader::BitReader(const uint8_t* buffer, int buffer_len) {
    reset(buffer, buffer_len);
}

inline void BitReader::reset(const uint8_t* buffer, int buffer_len) {
    buffer_ = buffer;
    max_bytes_ = buffer_len;
    byte_offset_ = 0;
    bit_offset_ = 0;
    buffered_values_ = 0;
    BufferValues();
}

inline void BitReader::BufferValues() {
    int bytes_remaining = max_bytes_ - byte_offset_;
    if (PREDICT_TRUE(bytes_remaining >= 8)) {
        memcpy(&buffered_values_, buffer_ + byte_offset_, 8);
    } else {
        memcpy(&buffered_values_, buffer_ + byte_offset_, bytes_remaining);
    }
}

inline void BitReader::advance_bytes(int num_bytes) {
    DCHECK(is_byte_aligned());
    DCHECK_LE(num_bytes, aligned_bytes_left());
    byte_offset_ += num_bytes;
    BufferValues();
}

template <typename T>
inline bool BitReader::GetValue(int num_bits, T* v) {
    DCHECK_LE(num_bits, 64);
    DCHECK_LE(num_bits, sizeof(T) * 8);

    if (PREDICT_FALSE(byte_offset_ * 8 + bit_offset_ + num_bits > max_bytes_ * 8)) return false;

    *v = BitUtil::TrailingBits(buffered_values_, bit_offset_ + num_bits) >> bit_offset_;

    bit_offset_ += num_bits;
    if (bit_offset_ >= 64) {
        byte_offset_ += 8;
        bit_offset_ -= 64;
        BufferValues();
        // Read bits of v that crossed into new buffered_values_
        *v |= BitUtil::ShiftLeftZeroOnOverflow(BitUtil::TrailingBits(buffered_values_, bit_offset_),
                                               (num_bits - bit_offset_));
    }
    DCHECK_LE(bit_offset_, 64);
    return true;
}

template <typename T>
inline bool BitReader::GetBatch(int num_bits, T* v, int num_values) {
    int i = 0;
    for (; i < num_values && bit_offset_ != 0; ++i) {
        if (PREDICT_FALSE(!GetValue(num_bits, v + i))) {
            return false;
        }
    }
    if (i < num_values) {
        DCHECK(bit_offset_ == 0);
        int expected_values = num_values - i;
        auto ret = BitPacking::UnpackValues(num_bits, buffer_ + byte_offset_, max_bytes_ - byte_offset_,
                                            expected_values, v + i);
        if (ret.second != expected_values) {
            return false;
        }
        size_t bits_read = expected_values * num_bits;
        byte_offset_ += bits_read / 8;
        bit_offset_ += bits_read % 8;
        BufferValues();
    }
    return true;
}

inline bool BitReader::Rewind(int num_bits) {
    bit_offset_ -= num_bits;
    if (bit_offset_ >= 0) {
        return true;
    }
    // NOTE(yanz): I think use loop instead of algebraic operation
    // because num_bits is usually very small, and the loop is faster
    // and easier to read.
    while (bit_offset_ < 0) {
        int seek_back = std::min(byte_offset_, 8);
        byte_offset_ -= seek_back;
        bit_offset_ += seek_back * 8;
    }

    if (byte_offset_ < 0) {
        return false;
    }
    BufferValues();
    return true;
}

inline bool BitReader::Advance(int num_bits) {
    bit_offset_ += num_bits;
    if (bit_offset_ < 64) {
        return true;
    }
    // NOTE(yanz): I think use loop instead of algebraic operation
    // because num_bits is usually very small, and the loop is faster
    // and easier to read.
    while (bit_offset_ >= 64) {
        byte_offset_ += 8;
        bit_offset_ -= 64;
    }
    if (byte_offset_ > max_bytes_) {
        return false;
    } else if (byte_offset_ == max_bytes_) {
        // no values to read.
        if (bit_offset_ != 0) {
            return false;
        }
        return true;
    }
    BufferValues();
    return true;
}

inline bool BitReader::SkipBits(int64_t num_bits) {
    DCHECK_GE(num_bits, 0);
    const int64_t target = static_cast<int64_t>(byte_offset_) * 8 + bit_offset_ + num_bits;
    if (PREDICT_FALSE(target > static_cast<int64_t>(max_bytes_) * 8)) return false;
    byte_offset_ = static_cast<int>(target / 8);
    bit_offset_ = static_cast<int>(target % 8);
    BufferValues();
    return true;
}

inline bool BitReader::SeekToBit(uint stream_position) {
    DCHECK_LT(stream_position, max_bytes_ * 8);
    int delta = static_cast<int>(stream_position) - position();
    if (delta == 0) {
        return true;
    } else if (delta < 0) {
        return Rewind(-delta);
    } else {
        return Advance(delta);
    }
}

template <typename T>
inline bool BitReader::GetAligned(int num_bytes, T* v) {
    DCHECK_LE(num_bytes, sizeof(T));
    int bytes_read = BitUtil::Ceil(bit_offset_, 8);
    if (PREDICT_FALSE(byte_offset_ + bytes_read + num_bytes > max_bytes_)) return false;

    // Advance byte_offset to next unread byte and read num_bytes
    byte_offset_ += bytes_read;
    memcpy(v, buffer_ + byte_offset_, num_bytes);
    byte_offset_ += num_bytes;

    // Reset buffered_values_
    bit_offset_ = 0;
    BufferValues();
    return true;
}

// Copy the same logic from arrow, we need to return false instead of DCHECK(false) when facing corrupted files
inline bool BitReader::GetVlqInt(uint32_t* v) {
    uint32_t tmp = 0;

    for (int i = 0; i < MAX_VLQ_BYTE_LEN; i++) {
        uint8_t byte = 0;
        if (PREDICT_FALSE(!GetAligned<uint8_t>(1, &byte))) {
            return false;
        }
        tmp |= static_cast<uint32_t>(byte & 0x7F) << (7 * i);

        if ((byte & 0x80) == 0) {
            *v = tmp;
            return true;
        }
    }

    return false;
}

inline bool BitReade
```

### Core Architecture Module: `be/src/base/bit/bit_util.h`
```
// Copyright 2021-present StarRocks, Inc. All rights reserved.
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

// This file is based on code available under the Apache license here:
//   https://github.com/apache/incubator-doris/blob/master/be/src/util/bit_util.h

// Licensed to the Apache Software Foundation (ASF) under one
// or more contributor license agreements.  See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership.  The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License.  You may obtain a copy of the License at
//
//   http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing,
// software distributed under the License is distributed on an
// "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
// KIND, either express or implied.  See the License for the
// specific language governing permissions and limitations
// under the License.

#pragma once

#include <endian.h>

#include "base/compiler_util.h"
#include "gutil/bits.h"
#include "gutil/endian.h"
#include "gutil/port.h"

namespace starrocks {

// Utility class to do standard bit tricks
// TODO: is this in boost or something else like that?
class BitUtil {
public:
    // Returns the ceil of value/divisor
    static inline int64_t ceil(int64_t value, int64_t divisor) { return value / divisor + (value % divisor != 0); }

    // Returns 'value' rounded up to the nearest multiple of 'factor'
    static inline int64_t round_up(int64_t value, int64_t factor) { return (value + (factor - 1)) / factor * factor; }

    // Safe wrapper for std::aligned_alloc that handles platform-specific requirements
    // On macOS: ensures alignment >= sizeof(void*) and size is non-zero
    // On all platforms: ensures size is a multiple of alignment
    static inline void* safe_aligned_alloc(size_t alignment, size_t size) {
#ifdef __APPLE__
        // macOS specific: aligned_alloc requires alignment >= sizeof(void*) (8 bytes)
        alignment = std::max(alignment, sizeof(void*));
        // macOS specific: size must not be zero
        if (size == 0) size = alignment;
#endif
        // Ensure size is a multiple of alignment (required on macOS, safe on all platforms)
        size = round_up(size, alignment);
        return std::aligned_alloc(alignment, size);
    }

    // Returns the smallest power of two that contains v. Taken from
    // http://graphics.stanford.edu/~seander/bithacks.html#RoundUpPowerOf2
    // TODO: Pick a better name, as it is not clear what happens when the input is
    // already a power of two.
    static inline int64_t next_power_of_two(int64_t v) {
        --v;
        v |= v >> 1;
        v |= v >> 2;
        v |= v >> 4;
        v |= v >> 8;
        v |= v >> 16;
        v |= v >> 32;
        ++v;
        return v;
    }

    // Non hw accelerated pop count.
    // TODO: we don't use this in any perf sensitive code paths currently.  There
    // might be a much faster way to implement this.
    static inline int popcount_no_hw(uint64_t x) {
        int count = 0;

        for (; x != 0; ++count) {
            x &= x - 1;
        }

        return count;
    }

    // Returns the number of set bits in x
    static inline int popcount(uint64_t x) {
#if defined(__clang__) || defined(__GNUC__)
        return __builtin_popcountll(x);
#else
        return popcount_no_hw(x);
#endif
    }

    static inline int count_one_bits(uint32_t x) {
#ifdef __POPCNT__
        return __builtin_popcount(x);
#else
        return Bits::CountOnes(x);
#endif
    }

    // Returns the 'num_bits' least-significant bits of 'v'.
    static inline uint64_t trailing_bits(uint64_t v, int num_bits) {
        if (UNLIKELY(num_bits == 0)) {
            return 0;
        }

        if (UNLIKELY(num_bits >= 64)) {
            return v;
        }

        int n = 64 - num_bits;
        return (v << n) >> n;
    }

    // Returns ceil(log2(x)).
    // TODO: this could be faster if we use __builtin_clz.  Fix this if this ever shows up
    // in a hot path.
    static inline int log2(uint64_t x) {
        DCHECK_GT(x, 0);

        if (x == 1) {
            return 0;
        }

        // Compute result = ceil(log2(x))
        //                = floor(log2(x - 1)) + 1, for x > 1
        // by finding the position of the most significant bit (1-indexed) of x - 1
        // (floor(log2(n)) = MSB(n) (0-indexed))
        --x;
        int result = 1;

        while (x >>= 1) {
            ++result;
        }

        return result;
    }

    // Returns the rounded up to 64 multiple. Used for conversions of bits to i64.
    static inline uint32_t round_up_numi64(uint32_t bits) { return (bits + 63) >> 6; }

    // Returns the rounded up to 32 multiple. Used for conversions of bits to i32.
    constexpr static inline uint32_t round_up_numi32(uint32_t bits) { return (bits + 31) >> 5; }

    template <typename T>
    static T big_endian(T value) {
        if constexpr (std::is_same_v<T, __int128>) {
            return BigEndian::FromHost128(value);
        } else if constexpr (std::is_same_v<T, unsigned __int128>) {
            return BigEndian::FromHost128(value);
        } else if constexpr (std::is_same_v<T, int64_t>) {
            return BigEndian::FromHost64(value);
        } else if constexpr (std::is_same_v<T, uint64_t>) {
            return BigEndian::FromHost64(value);
        } else if constexpr (std::is_same_v<T, int32_t>) {
            return BigEndian::FromHost32(value);
        } else if constexpr (std::is_same_v<T, uint32_t>) {
            return BigEndian::FromHost32(value);
        } else if constexpr (std::is_same_v<T, int16_t>) {
            return BigEndian::FromHost16(value);
        } else if constexpr (std::is_same_v<T, uint16_t>) {
            return BigEndian::FromHost16(value);
        } else if constexpr (std::is_same_v<T, int8_t>) {
            return value;
        } else if constexpr (std::is_same_v<T, uint8_t>) {
            return value;
        } else {
            static_assert(std::is_integral_v<T>, "endian change should be integer type");
            return value;
        }
    }

    template <typename T>
    static T big_endian_to_host(T value) {
        if constexpr (std::is_same_v<T, __int128>) {
            return BigEndian::ToHost128(value);
        } else if constexpr (std::is_same_v<T, unsigned __int128>) {
            return BigEndian::ToHost128(value);
        } else if constexpr (std::is_same_v<T, int64_t>) {
            return BigEndian::ToHost64(value);
        } else if constexpr (std::is_same_v<T, uint64_t>) {
            return BigEndian::ToHost64(value);
        } else if constexpr (std::is_same_v<T, int32_t>) {
            return BigEndian::ToHost32(value);
        } else if constexpr (std::is_same_v<T, uint32_t>) {
            return BigEndian::ToHost32(value);
        } else if constexpr (std::is_same_v<T, int16_t>) {
            return BigEndian::ToHost16(value);
        } else if constexpr (std::is_same_v<T, uint16_t>) {
            return BigEndian::ToHost16(value);
        } else if constexpr (std::is_same_v<T, int8_t>) {
            return value;
        } else if constexpr (std::is_same_v<T, uint8_t>) {
            return value;
        } else {
            static_assert(std::is_integral_v<T>, "endian change should be integer type");
            return value;
        }
    }

    /// Returns the smallest power of two that contains v. If v is a power of two, v is
    /// returned. Taken from
    /// http://graphics.stanford.edu/~seander/bithacks.html#RoundUpPowerOf2
    static inline int64_t RoundUpToPowerOfTwo(int64_t v) {
        --v;
        v |= v >> 1;
        v |= v >> 2;
        v |= v >> 4;
        v |= v >> 8;
        v |= v >> 16;
        v |= v >> 32;
        ++v;
        return v;
    }

    // Wrap the gutil/ version for convenience.
    static inline int Log2FloorNonZero64(uint64_t n) { return Bits::Log2FloorNonZero64(n); }

    // Wrap the gutil/ version for convenience.
    static inline int Log2Floor64(uint64_t n) { return Bits::Log2Floor64(n); }

    static inline int Log2Ceiling64(uint64_t n) {
        int floor = Log2Floor64(n);
        // Check if zero or a power of two. This pattern is recognised by gcc and optimised
        // into branch-free code.
        if (0 == (n & (n - 1))) {
            return floor;
        } else {
            return floor + 1;
        }
    }

    static inline int Log2CeilingNonZero64(uint64_t n) {
        int floor = Log2FloorNonZero64(n);
        // Check if zero or a power of two. This pattern is recognised by gcc and optimised
        // into branch-free code.
        if (0 == (n & (n - 1))) {
            return floor;
        } else {
            return floor + 1;
        }
    }

    constexpr static inline int64_t Ceil(int64_t value, int64_t divisor) {
        return value / divisor + (value % divisor != 0);
    }

    constexpr static inline bool IsPowerOf2(int64_t value) { return value > 0 && (value & (value - 1)) == 0; }

    constexpr static inline int64_t RoundDown(int64_t value, int64_t factor) { return (value / factor) * factor; }

    /// Specialized round up and down functions for frequently used factors,
    /// like 8 (bits->bytes), 32 (bits->i32), and 64 (bits->i64)
    /// Returns the rounded up number of bytes that fit the number of bits.
    constexpr
```

### Core Architecture Module: `be/src/base/bthreads/util.h`
```
// Copyright 2021-present StarRocks, Inc. All rights reserved.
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

#include <base/system/errno.h>
#include <bthread/bthread.h>
#include <fmt/format.h>

#include <functional>

#include "base/statusor.h"

namespace starrocks::bthreads {

namespace {
typedef std::function<void()> FunctorArg;

static void* bthread_func(void* arg) {
    auto func_arg = static_cast<FunctorArg*>(arg);
    func_arg->operator()();
    delete func_arg;
    return nullptr;
}
} // namespace

// Starts a new bthread that runs the specified function.
// Note: The function provided must not throw any exceptions.
inline StatusOr<bthread_t> start_bthread(std::function<void()> func) {
    auto arg = std::make_unique<FunctorArg>(std::move(func));
    bthread_t bid;
    int rc = bthread_start_background(&bid, nullptr, bthread_func, arg.get());
    if (rc != 0) {
        return Status::InternalError(fmt::format("fail to create bthread: {}", ::berror(rc)));
    }
    arg.release(); // If the thread was started successfully then don't delete the argument.
    return bid;
}

// Starts a new bthread that runs the specified function, then waits for the new bthread
// to complete before returning to the caller.
// Note: The function provided must not throw any exceptions.
inline Status start_bthread_and_join(std::function<void()> func) {
    ASSIGN_OR_RETURN(auto bid, start_bthread(std::move(func)));
    int rc = bthread_join(bid, nullptr);
    if (rc != 0) {
        return Status::InternalError(fmt::format("fail to join bthread {}: {}", bid, ::berror(rc)));
    }
    return Status::OK();
}

} // namespace starrocks::bthreads

```

### Core Architecture Module: `be/src/base/compiler_util.h`
```
// Copyright 2021-present StarRocks, Inc. All rights reserved.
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

// Backward-compatible shim. Canonical definitions live in gutil to avoid
// introducing BE module dependencies into gutil.
#include "gutil/compiler_util.h"

```

### Core Architecture Module: `be/src/base/compression/compression_utils.h`
```
// Copyright 2021-present StarRocks, Inc. All rights reserved.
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

#include <string>

#include "base/statusor.h"
#include "gen_cpp/Types_types.h"
#include "gen_cpp/types.pb.h"

namespace starrocks {

class CompressionUtils {
public:
    // Convert compression thrift type to proto type.
    // Return ComressionTypePB::UNKNOWN_COMPRESSION if input type is not recognized
    static CompressionTypePB to_compression_pb(TCompressionType::type t_type) {
        switch (t_type) {
        case TCompressionType::NO_COMPRESSION:
            return CompressionTypePB::NO_COMPRESSION;
        case TCompressionType::SNAPPY:
            return CompressionTypePB::SNAPPY;
        case TCompressionType::LZ4:
            return CompressionTypePB::LZ4;
        case TCompressionType::LZ4_FRAME:
            return CompressionTypePB::LZ4_FRAME;
        case TCompressionType::ZLIB:
            return CompressionTypePB::ZLIB;
        case TCompressionType::ZSTD:
            return CompressionTypePB::ZSTD;
        case TCompressionType::GZIP:
            return CompressionTypePB::GZIP;
        case TCompressionType::DEFLATE:
            return CompressionTypePB::DEFLATE;
        case TCompressionType::BZIP2:
            return CompressionTypePB::BZIP2;
        default:
            break;
        }
        return CompressionTypePB::UNKNOWN_COMPRESSION;
    }

    static CompressionTypePB to_compression_pb(const std::string& ext) {
        if (ext == "gzip" || ext == "gz") {
            return CompressionTypePB::GZIP;
        } else if (ext == "bz2") {
            return CompressionTypePB::BZIP2;
        } else if (ext == "zlib") {
            return CompressionTypePB::ZLIB;
        } else if (ext == "deflate") {
            return CompressionTypePB::DEFLATE;
        } else if (ext == "lz4") {
            return CompressionTypePB::LZ4;
        } else if (ext == "snappy") {
            return CompressionTypePB::SNAPPY;
        } else if (ext == "lzo") {
            return CompressionTypePB::LZO;
        } else if (ext == "zstd" || ext == "zst") {
            return CompressionTypePB::ZSTD;
        } else {
            return CompressionTypePB::UNKNOWN_COMPRESSION;
        }
    }

    static StatusOr<std::string> to_compression_ext(TCompressionType::type compression_type) {
        switch (compression_type) {
        case TCompressionType::NO_COMPRESSION:
            return std::string();
        case TCompressionType::GZIP:
            return ".gz";
        case TCompressionType::ZSTD:
            return ".zst";
        case TCompressionType::LZ4:
            return ".lz4";
        case TCompressionType::LZ4_FRAME:
            // LZ4_FRAME and LZ4 share the same extension; read path auto-detects the format.
            return ".lz4";
        case TCompressionType::SNAPPY:
            return ".snappy";
        case TCompressionType::DEFLATE:
            return ".deflate";
        case TCompressionType::ZLIB:
            return ".zlib";
        case TCompressionType::BZIP2:
            return ".bz2";
        case TCompressionType::DEFAULT_COMPRESSION:
            return std::string();
        default:
            return Status::InvalidArgument("Unsupported compression type: " +
                                           std::to_string(static_cast<int>(compression_type)));
        }
    }
};

} // namespace starrocks

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #39507** (2024-01-18): **[BUG] (MV_REWRITE_FAIL) TPCDS-query94 case#0**
  *Symptoms*: # Version 	main(c898f4735c443735075c46c6c6312fca3adb3af6) # Bug Reproduce Steps ## 0.Prepare MV(create/refresh/analyze) ```sql DROP MATERIALIZED VIEW IF EXISTS __mv; ``` ```sql CREATE MATERIALIZED VIEW __mv (_ca0004, _ca0005, _ca0006, web_company_name, ca_state, d_date) REFRESH ASYNC START("2023-12-01 10:00:00") EVERY(INTERVAL 1 DAY) PROPERTIES (   "replicated_storage" = "true",   "replication_num" = "1",   "storage_medium" = "HDD" ) AS SELECT   (count(DISTINCT _ta0001.ws_order_number)) AS _ca0004   ,(sum(_ta0001.ws_ext_ship_cost)) AS _ca0005   ,(sum(_ta0001.ws_net_profit)) AS _ca0006   ,_ta0001.web_company_name   ,_ta0001.ca_state   ,_ta0001.d_date FROM   (     SELECT       web_sales.ws_order_number       ,web_sales.ws_net_profit       ,web_sales.ws_ext_ship_cost       ,web_site.web_company_name       ,customer_address.ca_state       ,date_dim.d_date     FROM       web_sales       INNER JOIN       date_dim       ON (web_sales.ws_ship_date_sk = date_dim.d_date_sk)       INNER JOIN       customer_address       ON (web_sales.ws_ship_addr_sk = customer_address.ca_address_sk)       INNER JOIN       web_site       ON (web_sales.ws_web_site_sk = web_site.web_site_sk)     WHERE       (date_dim.d_date <= "1999-04-02")       AND (customer_address.ca_state = "IL")       AND ("1999-02-01" <= date_dim.d_date)       AND (web_site.web_company_name = "pri")   ) _ta0001 GROUP BY   _ta0001.web_company_name   , _ta0001.ca_state   , _ta0001.d_date; ``` ```sql REFRESH MATERIALIZED VIEW __mv WITH

- **Issue #39506** (2024-01-18): **[BUG] (MV_REWRITE_FAIL) TPCDS-query49 case#1**
  *Symptoms*: # Version 	main(c898f4735c443735075c46c6c6312fca3adb3af6) # Bug Reproduce Steps ## 0.Prepare MV(create/refresh/analyze) ```sql DROP MATERIALIZED VIEW IF EXISTS __mv; ``` ```sql CREATE MATERIALIZED VIEW __mv (_ca0008, _ca0009, _ca0010, _ca0011, d_year, d_moy, cr_return_amount, cs_quantity, cs_net_paid, cs_net_profit, cs_item_sk) DISTRIBUTED BY HASH (d_year, d_moy, cr_return_amount, cs_quantity, cs_net_paid, cs_net_profit, cs_item_sk) REFRESH ASYNC START("2023-12-01 10:00:00") EVERY(INTERVAL 1 DAY) PROPERTIES (   "replicated_storage" = "true",   "replication_num" = "1",   "storage_medium" = "HDD" ) AS SELECT   (sum(_ta0001._ca0005)) AS _ca0008   ,(sum(_ta0001._ca0002)) AS _ca0009   ,(sum(_ta0001._ca0003)) AS _ca0010   ,(sum(_ta0001._ca0004)) AS _ca0011   ,_ta0001.d_year   ,_ta0001.d_moy   ,_ta0001.cr_return_amount   ,_ta0001.cs_quantity   ,_ta0001.cs_net_paid   ,_ta0001.cs_net_profit   ,_ta0001.cs_item_sk FROM   (     SELECT       catalog_sales.cs_item_sk       ,catalog_sales.cs_net_profit       ,catalog_sales.cs_quantity       ,date_dim.d_year       ,catalog_returns.cr_return_amount       ,date_dim.d_moy       ,(coalesce(catalog_returns.cr_return_quantity, 0)) AS _ca0002       ,(coalesce(catalog_sales.cs_quantity, 0)) AS _ca0003       ,(coalesce(catalog_returns.cr_return_amount, 0.00)) AS _ca0004       ,(coalesce(catalog_sales.cs_net_paid, 0.00)) AS _ca0005       ,catalog_sales.cs_net_paid     FROM       catalog_sales       INNER JOIN       catalog_returns       ON (catalog_sa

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

### Incident Patch 1: `b48618c9` (2026-12-03)
**Commit Message**: [BugFix] Do not rewrite array_distinct(array_agg(x)) when the overload changes the type (#85338)

Signed-off-by: stephen <[REDACTED_EMAIL]>
Signed-off-by: stephen <[REDACTED_EMAIL]>
Co-authored-by: stephen <[REDACTED_EMAIL]>

**File**: `fe/fe-core/src/main/java/com/starrocks/sql/optimizer/rule/transformation/ArrayDistinctAfterAggRule.java` (modified, +13/-0)
```diff
@@ -170,6 +170,19 @@ public List<OptExpression> transform(OptExpression input, OptimizerContext conte
                     newFn = DecimalV3FunctionAnalyzer.rectifyAggregationFunction(
                             (AggregateFunction) newFn, oldFn.getArgs()[0], oldFn.getReturnType());
                 }
+                // The lookup above accepts a match reached through an implicit cast, so a non-null
+                // result does not mean array_agg_distinct actually supports this argument. JSON is
+                // implicitly castable to BOOLEAN, and BOOLEAN is the first entry of NUMERIC_TYPES, so a
+                // JSON argument resolves to array_agg_distinct(BOOLEAN) -> ARRAY<BOOLEAN>. Rewriting to
+                // that would leave the aggregation returning ARRAY<BOOLEAN> while the column ref it
+                // replaces still carries ARRAY<JSON>, which the plan validator rejects. Keep
+                // array_distinct(array_agg(x)) instead: it answers correctly for these types.
+                // Checked after the decimal rectification above, which is what aligns the return type
+                // for decimals.
+                if (!newFn.getReturnType().matchesType(oldFn.getReturnType())) {
+                    replaceMap.put(entry.getKey(), entry.getValue());
+                    continue;
+                }
                 CallOperator newCall = new CallOperator(newFn.getFunctionName().getFunction(), newFn.getReturnType(),
                         entry.getValue().getArguments(), newFn);
                 ColumnRefOperator oldCol = entry.getKey();
```

**File**: `fe/fe-core/src/test/java/com/starrocks/sql/plan/ArrayDistinctAfterAggTest.java` (modified, +60/-0)
```diff
@@ -50,4 +50,64 @@ public void testArrayDistinctAfterAggWithPredicate() throws Exception {
         sqlPlan = getFragmentPlan(sql);
         assertNotContains(sqlPlan, "array_agg_distinct");
     }
+
+    /**
+     * array_agg_distinct is registered for numeric, string, date and time only -- see
+     * FunctionSet.registerBuiltinArrayAggDistinctFunction. The rule already handles "no such overload"
+     * by leaving the aggregation alone, but the lookup uses IS_NONSTRICT_SUPERTYPE_OF, which accepts a
+     * match reached through an implicit cast. JSON casts to BOOLEAN, so the lookup returned the BOOLEAN
+     * overload instead of null: the rule then built a CallOperator returning ARRAY<BOOLEAN> while the
+     * ColumnRefOperator it rewrote kept the original ARRAY<JSON>, and the plan failed validation with
+     *
+     *   Invalid plan: ... the type of arg N: array_agg_distinct is defined as ARRAY&lt;JSON&gt;,
+     *   but the actual type is ARRAY&lt;BOOLEAN&gt;
+     *
+     * Declining the rewrite is not merely a way to avoid the crash: array_distinct answers correctly
+     * for JSON. It buckets on the serialized bytes and falls back to JSON's own comparison on a hash
+     * collision, and velocypack normalizes member order and numeric form as parse_json builds a value.
+     */
+    @Test
+    public void testSkipRewriteWhenTheOverloadWouldChangeTheResultType() throws Exception {
+        String sql = "select array_distinct(array_agg(v_json)) from tjson group by v_int";
+        String plan = getFragmentPlan(sql);
+        assertNotContains(plan, "array_agg_distinct");
+        assertCContains(plan, "array_agg");
+
+        sql = "select array_length(array_distinct(array_agg(v_json))) from tjson group by v_int";
+        plan = getFragmentPlan(sql);
+        assertNotContains(plan, "array_agg_distinct");
+
+        // The predicate path goes through the same rewrite.
+        sql = "select array_distinct(array_agg(v_json)) from tjson group by v_int having "
+                + "array_length(array_distinct(array_agg(v_json))) > 1";
+        plan = getFragmentPlan(sql);
+        assertNotContains(plan, "array_agg_distinct");
+
+        // A type array_agg_distinct really does support still gets the rewrite. Grouping by the JSON
+        // column is not an option here -- JSON cannot be a group-by key at all -- so this control uses
+        // the same shape the tests above it use.
+        sql = "select array_distinct(array_agg(v_int)) from tjson group by v_int";
+        plan = getFragmentPlan(sql);
+        assertCContains(plan, "array_agg_distinct");
+    }
+
+    /**
+     * The return-type check guarding the rewrite above must stay narrow: every type
+     * array_agg_distinct is actually registered for resolves to an overload returning the same
+     * ARRAY<T> array_agg returns, so none of them lose the optimization. Type.matchesType is what
+     * keeps this true for the near misses -- it ignores nullability, string length and decimal
+     * precision, and only decimal scale has to agree.
+     */
+    @Test
+    public void testRewriteStillAppliesToEverySupportedArgumentType() throws Exception {
+        String[] columns = {"t1a", "t1b", "t1c", "t1d", "t1e", "t1f", "id_datetime", "id_date", "id_decimal"};
+        for (String column : columns) {
+            String sql = String.format("select array_distinct(array_agg(%s)) from test_all_type group by t1b", column);
+            assertCContains(getFragmentPlan(sql), "array_agg_distinct");
+        }
+
+        String sql = "select array_distinct(array_agg(id_bool)) from test_bool group by t1b";
+        assertCContains(getFragmentPlan(sql), "array_agg_distinct");
+    }
+
 }
```

**File**: `test/sql/test_json/R/test_json_array_agg_distinct_type` (added, +53/-0)
```diff
@@ -0,0 +1,53 @@
+-- name: test_json_array_agg_distinct_type
+create table t (k int, g int, j json) duplicate key(k)
+  distributed by hash(k) buckets 1 properties("replication_num"="1");
+-- result:
+-- !result
+insert into t values
+  (1, 1, parse_json('{"a":1}')),
+  (2, 1, parse_json('{"a":1}')),
+  (3, 1, parse_json('{"a":2}')),
+  (4, 2, parse_json('[1,2]')),
+  (5, 2, parse_json('[1,2]')),
+  (6, 3, null),
+  (7, 3, parse_json('{"a":1}')),
+  (8, 4, parse_json('{"b":9}'));
+-- result:
+-- !result
+select g, array_length(d) as cnt,
+       array_contains(d, parse_json('{"a":1}')) as has_a1,
+       array_contains(d, parse_json('{"a":2}')) as has_a2,
+       array_contains(d, parse_json('[1,2]')) as has_arr,
+       array_contains(d, null) as has_null
+from (select g, array_distinct(array_agg(j)) d from t group by g) x order by g;
+-- result:
+1	2	1	1	0	0
+2	1	0	0	1	0
+3	2	1	0	0	1
+4	1	0	0	0	0
+-- !result
+select g, array_distinct(array_agg(j)) from t where g in (2, 4) group by g order by g;
+-- result:
+2	['[1, 2]']
+4	['{"b": 9}']
+-- !result
+select g from t group by g having array_length(array_distinct(array_agg(j))) > 1 order by g;
+-- result:
+1
+3
+-- !result
+function: assert_explain_not_contains('select g, array_distinct(array_agg(j)) from t group by g', 'array_agg_distinct')
+-- result:
+None
+-- !result
+function: assert_explain_contains('select g, array_distinct(array_agg(k)) from t group by g', 'array_agg_distinct')
+-- result:
+None
+-- !result
+select g, array_length(array_distinct(array_agg(k))) as cnt from t group by g order by g;
+-- result:
+1	3
+2	2
+3	2
+4	1
+-- !result
```

**File**: `test/sql/test_json/T/test_json_array_agg_distinct_type` (added, +42/-0)
```diff
@@ -0,0 +1,42 @@
+-- name: test_json_array_agg_distinct_type
+-- ArrayDistinctAfterAggRule rewrites array_distinct(array_agg(x)) into array_agg_distinct(x). The
+-- overload lookup uses IS_NONSTRICT_SUPERTYPE_OF, which accepts a match reached through an implicit
+-- cast, so it did not return null for JSON: JSON casts to BOOLEAN and BOOLEAN is the first entry of
+-- NUMERIC_TYPES, so the lookup handed back array_agg_distinct(BOOLEAN) -> ARRAY<BOOLEAN>. The rule
+-- then built that call while the column ref it replaced still carried ARRAY<JSON>, and the query died
+-- in plan validation with "the type of arg N: array_agg_distinct is defined as ARRAY<JSON>, but the
+-- actual type is ARRAY<BOOLEAN>". The rule now declines the rewrite when the overload would change the
+-- result type, which leaves array_distinct(array_agg(x)) in place. That form answers correctly for
+-- JSON: it buckets on the serialized bytes and falls back to JSON's own comparison on a hash
+-- collision, and velocypack normalizes member order and numeric form when parse_json builds a value.
+create table t (k int, g int, j json) duplicate key(k)
+  distributed by hash(k) buckets 1 properties("replication_num"="1");
+insert into t values
+  (1, 1, parse_json('{"a":1}')),
+  (2, 1, parse_json('{"a":1}')),
+  (3, 1, parse_json('{"a":2}')),
+  (4, 2, parse_json('[1,2]')),
+  (5, 2, parse_json('[1,2]')),
+  (6, 3, null),
+  (7, 3, parse_json('{"a":1}')),
+  (8, 4, parse_json('{"b":9}'));
+-- The query that used to fail outright, and it has to deduplicate rather than merely run. array_agg
+-- gives its elements no defined order, so the contents are asserted with array_length and
+-- array_contains instead of by writing the array out.
+select g, array_length(d) as cnt,
+       array_contains(d, parse_json('{"a":1}')) as has_a1,
+       array_contains(d, parse_json('{"a":2}')) as has_a2,
+       array_contains(d, parse_json('[1,2]')) as has_arr,
+       array_contains(d, null) as has_null
+from (select g, array_distinct(array_agg(j)) d from t group by g) x order by g;
+-- A one-element result has no order to depend on, so these two can be written out directly.
+select g, array_distinct(array_agg(j)) from t where g in (2, 4) group by g order by g;
+-- The predicate side goes through the same rewrite as the projection.
+select g from t group by g having array_length(array_distinct(array_agg(j))) > 1 order by g;
+-- This is the plan change the fix makes: for JSON the aggregation keeps array_agg with array_distinct
+-- above it, because no array_agg_distinct overload can return ARRAY<JSON>.
+function: assert_explain_not_contains('select g, array_distinct(array_agg(j)) from t group by g', 'array_agg_distinct')
+-- The guard has to stay narrow: a type array_agg_distinct really is registered for still gets the
+-- rewrite, and still answers the same.
+function: assert_explain_contains('select g, array_distinct(array_agg(k)) from t group by g', 'array_agg_distinct')
+select g, array_length(array_distinct(array_agg(k))) as cnt from t group by g order by g;
```

---

### Incident Patch 2: `0777e710` (2026-12-03)
**Commit Message**: [BugFix] Keep the first validation when the tablet sink resends a chunk after creating partitions (#85328)

Signed-off-by: meegoo <[REDACTED_EMAIL]>
Signed-off-by: Kevin Cai <[REDACTED_EMAIL]>
Co-authored-by: mervinsr <[REDACTED_EMAIL]>
Co-authored-by: meegoo <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>
Co-authored-by: Kevin Cai <[REDACTED_EMAIL]>

**File**: `be/src/data_sink/tablet/olap_table_sink.cpp` (modified, +18/-7)
```diff
@@ -785,12 +785,23 @@ Status OlapTableSink::_send_chunk(RuntimeState* state, Chunk* chunk, bool nonblo
     DCHECK(chunk->num_rows() > 0);
     size_t num_rows = chunk->num_rows();
     size_t serialize_size = serde::ProtobufChunkSerde::max_serialized_size(*chunk);
+    // This call resends the chunk of the last call, which returned EAgain to wait for the partitions it requested.
+    // That call already converted and validated the chunk, and the validation rewrote it: _validate_data replaced
+    // the nullable column of each NOT NULL slot with its data column, so the chunk no longer shows which rows held a
+    // NULL there. Validating it again would let those rows through with whatever value lies under the NULL, and log
+    // the errors of the other failed rows twice. Keep the first validation and go on from the partition lookup, as
+    // the blocking path does once the partitions exist.
+    const bool resend = _has_automatic_partition;
 
     {
         SCOPED_TIMER(_ts_profile->prepare_data_timer);
         {
             SCOPED_RAW_TIMER(&_convert_batch_ns);
-            if (!_output_expr_ctxs.empty()) {
+            if (resend) {
+                if (!_output_expr_ctxs.empty()) {
+                    chunk = _output_chunk.get();
+                }
+            } else if (!_output_expr_ctxs.empty()) {
                 _output_chunk = std::make_unique<Chunk>();
                 for (size_t i = 0; i < _output_expr_ctxs.size(); ++i) {
                     ASSIGN_OR_RETURN(ColumnPtr tmp, _output_expr_ctxs[i]->evaluate(chunk));
@@ -816,19 +827,19 @@ Status OlapTableSink::_send_chunk(RuntimeState* state, Chunk* chunk, bool nonblo
             DCHECK_EQ(chunk->get_slot_id_to_index_map().size(), _output_tuple_desc->slots().size());
         }
 
-        {
-            SCOPED_TIMER(_ts_profile->alloc_auto_increment_timer);
-            RETURN_IF_ERROR(_fill_auto_increment_id(chunk));
-        }
-
-        {
+        if (!resend) {
+            {
+                SCOPED_TIMER(_ts_profile->alloc_auto_increment_timer);
+                RETURN_IF_ERROR(_fill_auto_increment_id(chunk));
+            }
             SCOPED_RAW_TIMER(&_validate_data_ns);
             if (_flexible_partial_update) {
                 RETURN_IF_ERROR(_resolve_flexible_column_sets(chunk));
             }
             _validate_selection.assign(num_rows, VALID_SEL_OK);
             _validate_data(state, chunk);
         }
+        DCHECK_EQ(_validate_selection.size(), num_rows);
         {
             uint32_t num_rows_after_validate = SIMD::count_nonzero(_validate_selection);
             std::vector<int> invalid_row_indexs;
```

**File**: `be/src/data_sink/tablet/olap_table_sink.h` (modified, +2/-0)
```diff
@@ -308,6 +308,8 @@ class OlapTableSink : public AsyncDataSink {
     std::vector<std::vector<std::string>> _partition_not_exist_row_values;
     bool _enable_automatic_partition = false;
     bool _dynamic_overwrite = false;
+    // A nonblocking send returned EAgain to wait for the partitions it requested. The next send is the resend of its
+    // chunk, which that send already validated.
     bool _has_automatic_partition = false;
     std::atomic<bool> _is_automatic_partition_running = false;
     Status _automatic_partition_status;
```

**File**: `be/test/data_sink/tablet/olap_table_sink_test.cpp` (modified, +209/-0)
```diff
@@ -39,6 +39,7 @@
 #include "compute_env/global_dict/fragment_dict_state.h"
 #include "compute_env/load_path/base_load_path_mgr.h"
 #include "exec/exec_env.h"
+#include "exprs/expr_executor.h"
 #include "runtime/chunk_helper.h"
 #include "runtime/descriptor_helper.h"
 #include "runtime/descriptors.h"
@@ -640,6 +641,214 @@ TEST_F(OlapTableSinkFlexibleTest, prepare_fails_without_column_params) {
     EXPECT_EQ(nullptr, FlexiblePartialUpdateRegistry::instance()->get(_txn_id));
 }
 
+// Automatic partition: a chunk with rows whose partition the table lacks makes the nonblocking send request the
+// partition and return EAgain, and OlapTableSinkOperator sends the same chunk again once the partition exists. The
+// first send already validated the chunk, and in doing so replaced the nullable column of each NOT NULL slot with
+// its data column, so the chunk no longer shows which rows held a NULL there.
+class OlapTableSinkAutomaticPartitionTest : public OlapTableSinkTest {
+public:
+    void SetUp() override {
+        OlapTableSinkTest::SetUp();
+        _desc_tbl = _build_automatic_partition_descriptor_table();
+        _data_sink = _build_automatic_partition_data_sink();
+    }
+
+protected:
+    // Output slot index of each column.
+    enum { kK = 0, kP, kV, kS };
+
+    // k BIGINT NOT NULL (the key), p INT NOT NULL (the partition column), v INT NOT NULL, s VARCHAR(3) NULL.
+    static TDescriptorTable _build_automatic_partition_descriptor_table() {
+        TDescriptorTableBuilder dtb;
+        TTupleDescriptorBuilder tuple_builder;
+        tuple_builder.add_slot(
+                TSlotDescriptorBuilder().type(TYPE_BIGINT).column_name("k").column_pos(0).nullable(false).build());
+        tuple_builder.add_slot(
+                TSlotDescriptorBuilder().type(TYPE_INT).column_name("p").column_pos(1).nullable(false).build());
+        tuple_builder.add_slot(
+                TSlotDescriptorBuilder().type(TYPE_INT).column_name("v").column_pos(2).nullable(false).build());
+        tuple_builder.add_slot(TSlotDescriptorBuilder()
+                                       .type(TYPE_VARCHAR)
+                                       .length(3)
+                                       .column_name("s")
+                                       .column_pos(3)
+                                       .nullable(true)
+                                       .build());
+        tuple_builder.build(&dtb);
+        return dtb.desc_tbl();
+    }
+
+    // Range partitioned on p, and no partition yet: FE sends only the shadow partition of automatic partition,
+    // which takes no row.
+    TDataSink _build_automatic_partition_data_sink() {
+        TDataSink data_sink = _build_data_sink();
+        TOlapTableSink& table_sink = data_sink.olap_table_sink;
+        table_sink.keys_type = TKeysType::PRIMARY_KEYS;
+        table_sink.schema.indexes[0].columns = {"k", "p", "v", "s"};
+        TOlapTablePartitionParam& partition = table_sink.partition;
+        partition.distributed_columns = {"k"};
+        partition.__set_partition_columns({"p"});
+        partition.__set_enable_automatic_partition(true);
+        partition.partitions[0].__set_is_shadow_partition(true);
+        return data_sink;
+    }
+
+    static TExprNode _int_literal(int32_t value) {
+        TExprNode node;
+        node.node_type = TExprNodeType::INT_LITERAL;
+        node.num_children = 0;
+        node.type = TypeDescriptor(TYPE_INT).to_thrift();
+        node.__set_is_nullable(false);
+        TIntLiteral literal;
+        literal.value = value;
+        node.__set_int_literal(literal);
+        return node;
+    }
+
+    // The partition FE creates for the request: [0, 100) on p, in the tablet of the shadow partition.
+    TOlapTablePartition _created_partition() const {
+        TOlapTablePartition partition;
+        partition.id = 1;
+        partition.indexes = _data_sink.olap_table_sink.partition.partitions[0].indexes;
+        partition.__set_start_keys({_int_literal(0)});
+        partition.__set_end_keys({_int_literal(100)});
+        return partition;
+    }
+
+    // The chunk the sink is given, every column nullable as the scanner of a load makes them
+    // (FileScanner::materialize). Every row goes to p = 1, which no partition takes yet:
+    //   row 0: (1, 1, 10, "a")
+    //   row 1: (NULL, 1, 20, "b")  a NULL key
+    //   row 2: (3, 1, NULL, "c")   a NULL in NOT NULL v
+    //   row 3: (4, 1, 40, "long")  a string too long for VARCHAR(3)
+    //   row 4: (5, 1, 50, NULL)
+    static ChunkPtr _build_chunk(const std::vector<SlotDescriptor*>& slots) {
+        auto chunk = std::make_shared<Chunk>();
+        auto k = ColumnHelper::create_column(slots[kK]->type(), true);
+        k->append_datum(Datum(int64_t(1)));
+        k->append_nulls(1);
+        for (int64_t v : {3, 4, 5}) {
+            k->append_datum(Datum(v));
+        }
+        chunk->append_column(std::move(k), slots[kK]->id());
+
+        auto p = ColumnHelper::create_column
```

**File**: `test/sql/test_automatic_partition/R/test_automatic_partition_resend` (added, +64/-0)
```diff
@@ -0,0 +1,64 @@
+-- name: test_automatic_partition_resend_keeps_null_filtered
+create database db_${uuid0};
+-- result:
+-- !result
+use db_${uuid0};
+-- result:
+-- !result
+CREATE TABLE t_key (k1 BIGINT NOT NULL, dt DATETIME NOT NULL, v1 BIGINT NOT NULL, v2 VARCHAR(32) NULL) PRIMARY KEY (k1, dt) PARTITION BY date_trunc('day', dt) DISTRIBUTED BY HASH(k1) BUCKETS 2 PROPERTIES ("replication_num" = "1");
+-- result:
+-- !result
+CREATE TABLE t_strict (k1 BIGINT NOT NULL, dt DATETIME NOT NULL, v1 BIGINT NOT NULL, v2 VARCHAR(32) NULL) PRIMARY KEY (k1, dt) PARTITION BY date_trunc('day', dt) DISTRIBUTED BY HASH(k1) BUCKETS 2 PROPERTIES ("replication_num" = "1");
+-- result:
+-- !result
+CREATE TABLE t_val (k1 BIGINT NOT NULL, dt DATETIME NOT NULL, v1 BIGINT NOT NULL, v2 VARCHAR(32) NULL) PRIMARY KEY (k1, dt) PARTITION BY date_trunc('day', dt) DISTRIBUTED BY HASH(k1) BUCKETS 2 PROPERTIES ("replication_num" = "1");
+-- result:
+-- !result
+INSERT INTO t_key VALUES (0, '2026-12-02 00:00:00', 999, 'orig');
+-- result:
+-- !result
+INSERT INTO t_strict VALUES (0, '2026-12-02 00:00:00', 999, 'orig');
+-- result:
+-- !result
+shell: { r=$(printf '1,2026-12-03 00:00:00,10,a\n\\N,2026-12-02 00:00:00,20,b\n2,2026-12-02 00:00:00,30,c' | curl -s --location-trusted -u root: -X PUT -H "Expect:100-continue" -H "enable_merge_commit:true" -H "merge_commit_async:false" -H "merge_commit_interval_ms:1000" -H "merge_commit_parallel:1" -H "max_filter_ratio:1" -H "column_separator:," --data-binary @- ${url}/api/db_${uuid0}/t_key/_stream_load); printf '%s' "$r" | jq -r '.Status'; l=$(printf '%s' "$r" | jq -r '.Label'); for i in $(seq 1 30); do s=$(${mysql_cmd} -Ne "select STATE, SCAN_ROWS, SINK_ROWS, FILTERED_ROWS from information_schema.loads where LABEL = '$l'"); case "$s" in FINISHED*|CANCELLED*) break;; esac; sleep 1; done; printf '%s\n' "$s"; }
+-- result:
+0
+Success
+FINISHED	3	2	1
+-- !result
+select * from t_key order by dt, k1;
+-- result:
+0	2026-12-02 00:00:00	999	orig
+2	2026-12-02 00:00:00	30	c
+1	2026-12-03 00:00:00	10	a
+-- !result
+function: print_query_columns("show partitions from t_key", "PartitionName")
+-- result:
+p20261202
+p20261203
+-- !result
+shell: { r=$(printf '1,2026-12-03 00:00:00,10,a\n\\N,2026-12-02 00:00:00,20,b\n2,2026-12-02 00:00:00,30,c' | curl -s --location-trusted -u root: -X PUT -H "Expect:100-continue" -H "enable_merge_commit:true" -H "merge_commit_async:false" -H "merge_commit_interval_ms:1000" -H "merge_commit_parallel:1" -H "column_separator:," --data-binary @- ${url}/api/db_${uuid0}/t_strict/_stream_load); printf '%s' "$r" | jq -r '.Status, (.Message | contains("data quality issue"))'; l=$(printf '%s' "$r" | jq -r '.Label'); for i in $(seq 1 30); do s=$(${mysql_cmd} -Ne "select STATE, SCAN_ROWS, SINK_ROWS, FILTERED_ROWS from information_schema.loads where LABEL = '$l'"); case "$s" in FINISHED*|CANCELLED*) break;; esac; sleep 1; done; printf '%s\n' "$s"; }
+-- result:
+0
+Fail
+true
+CANCELLED	3	2	1
+-- !result
+select * from t_strict order by dt, k1;
+-- result:
+0	2026-12-02 00:00:00	999	orig
+-- !result
+shell: { r=$(printf '1,2026-12-03 00:00:00,10,a\n2,2026-12-03 00:00:00,\\N,b\n3,2026-12-03 00:00:00,30,c' | curl -s --location-trusted -u root: -X PUT -H "Expect:100-continue" -H "enable_merge_commit:true" -H "merge_commit_async:false" -H "merge_commit_interval_ms:1000" -H "merge_commit_parallel:1" -H "max_filter_ratio:1" -H "column_separator:," --data-binary @- ${url}/api/db_${uuid0}/t_val/_stream_load); printf '%s' "$r" | jq -r '.Status'; l=$(printf '%s' "$r" | jq -r '.Label'); for i in $(seq 1 30); do s=$(${mysql_cmd} -Ne "select STATE, SCAN_ROWS, SINK_ROWS, FILTERED_ROWS from information_schema.loads where LABEL = '$l'"); case "$s" in FINISHED*|CANCELLED*) break;; esac; sleep 1; done; printf '%s\n' "$s"; }
+-- result:
+0
+Success
+FINISHED	3	2	1
+-- !result
+select * from t_val order by dt, k1;
+-- result:
+1	2026-12-03 00:00:00	10	a
+3	2026-12-03 00:00:00	30	c
+-- !result
+drop database db_${uuid0} force;
+-- result:
+-- !result
```

**File**: `test/sql/test_automatic_partition/T/test_automatic_partition_resend` (added, +29/-0)
```diff
@@ -0,0 +1,29 @@
+-- name: test_automatic_partition_resend_keeps_null_filtered
+-- A Merge Commit load runs on the pipeline engine and its plan has no output exprs, so the tablet sink validates the
+-- chunk in place. When one chunk holds a row whose partition does not exist yet and a row with a NULL in a NOT NULL
+-- column, the sink requests the partition and gets the same chunk again once it exists: the NULL row must stay
+-- filtered on that second send, not be written with the value under the NULL.
+create database db_${uuid0};
+use db_${uuid0};
+CREATE TABLE t_key (k1 BIGINT NOT NULL, dt DATETIME NOT NULL, v1 BIGINT NOT NULL, v2 VARCHAR(32) NULL) PRIMARY KEY (k1, dt) PARTITION BY date_trunc('day', dt) DISTRIBUTED BY HASH(k1) BUCKETS 2 PROPERTIES ("replication_num" = "1");
+CREATE TABLE t_strict (k1 BIGINT NOT NULL, dt DATETIME NOT NULL, v1 BIGINT NOT NULL, v2 VARCHAR(32) NULL) PRIMARY KEY (k1, dt) PARTITION BY date_trunc('day', dt) DISTRIBUTED BY HASH(k1) BUCKETS 2 PROPERTIES ("replication_num" = "1");
+CREATE TABLE t_val (k1 BIGINT NOT NULL, dt DATETIME NOT NULL, v1 BIGINT NOT NULL, v2 VARCHAR(32) NULL) PRIMARY KEY (k1, dt) PARTITION BY date_trunc('day', dt) DISTRIBUTED BY HASH(k1) BUCKETS 2 PROPERTIES ("replication_num" = "1");
+INSERT INTO t_key VALUES (0, '2026-12-02 00:00:00', 999, 'orig');
+INSERT INTO t_strict VALUES (0, '2026-12-02 00:00:00', 999, 'orig');
+
+-- Row 1 needs the new partition p20261203. Row 2 has a NULL key, which would become 0 and overwrite the existing row.
+-- Each load prints its status, then its own state and scan / sink / filtered rows, looked up by the label it returns
+-- once the state is final. The commands sit in { ...; }: SQL-Tester takes a leading name= as a variable to set.
+shell: { r=$(printf '1,2026-12-03 00:00:00,10,a\n\\N,2026-12-02 00:00:00,20,b\n2,2026-12-02 00:00:00,30,c' | curl -s --location-trusted -u root: -X PUT -H "Expect:100-continue" -H "enable_merge_commit:true" -H "merge_commit_async:false" -H "merge_commit_interval_ms:1000" -H "merge_commit_parallel:1" -H "max_filter_ratio:1" -H "column_separator:," --data-binary @- ${url}/api/db_${uuid0}/t_key/_stream_load); printf '%s' "$r" | jq -r '.Status'; l=$(printf '%s' "$r" | jq -r '.Label'); for i in $(seq 1 30); do s=$(${mysql_cmd} -Ne "select STATE, SCAN_ROWS, SINK_ROWS, FILTERED_ROWS from information_schema.loads where LABEL = '$l'"); case "$s" in FINISHED*|CANCELLED*) break;; esac; sleep 1; done; printf '%s\n' "$s"; }
+select * from t_key order by dt, k1;
+function: print_query_columns("show partitions from t_key", "PartitionName")
+
+-- The same load with the default max_filter_ratio 0 fails on the data quality check, for the one filtered row, and
+-- leaves the existing row as it was.
+shell: { r=$(printf '1,2026-12-03 00:00:00,10,a\n\\N,2026-12-02 00:00:00,20,b\n2,2026-12-02 00:00:00,30,c' | curl -s --location-trusted -u root: -X PUT -H "Expect:100-continue" -H "enable_merge_commit:true" -H "merge_commit_async:false" -H "merge_commit_interval_ms:1000" -H "merge_commit_parallel:1" -H "column_separator:," --data-binary @- ${url}/api/db_${uuid0}/t_strict/_stream_load); printf '%s' "$r" | jq -r '.Status, (.Message | contains("data quality issue"))'; l=$(printf '%s' "$r" | jq -r '.Label'); for i in $(seq 1 30); do s=$(${mysql_cmd} -Ne "select STATE, SCAN_ROWS, SINK_ROWS, FILTERED_ROWS from information_schema.loads where LABEL = '$l'"); case "$s" in FINISHED*|CANCELLED*) break;; esac; sleep 1; done; printf '%s\n' "$s"; }
+select * from t_strict order by dt, k1;
+
+-- A NULL in the NOT NULL value column, all rows in the new partition p20261203.
+shell: { r=$(printf '1,2026-12-03 00:00:00,10,a\n2,2026-12-03 00:00:00,\\N,b\n3,2026-12-03 00:00:00,30,c' | curl -s --location-trusted -u root: -X PUT -H "Expect:100-continue" -H "enable_merge_commit:true" -H "merge_commit_async:false" -H "merge_commit_interval_ms:1000" -H "merge_commit_parallel:1" -H "max_filter_ratio:1" -H "column_separator:," --data-binary @- ${url}/api/db_${uuid0}/t_val/_stream_load); printf '%s' "$r" | jq -r '.Status'; l=$(printf '%s' "$r" | jq -r '.Label'); for i in $(seq 1 30); do s=$(${mysql_cmd} -Ne "select STATE, SCAN_ROWS, SINK_ROWS, FILTERED_ROWS from information_schema.loads where LABEL = '$l'"); case "$s" in FINISHED*|CANCELLED*) break;; esac; sleep 1; done; printf '%s\n' "$s"; }
+select * from t_val order by dt, k1;
+drop database db_${uuid0} force;
```

---

### Incident Patch 3: `05a9ed12` (2026-12-03)
**Commit Message**: [Enhancement] Skip building polygons for GEOGRAPHY ST_Length (#85284)

Signed-off-by: trueeyu <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `be/src/geo/geo_measurements.cpp` (modified, +5/-0)
```diff
@@ -241,6 +241,11 @@ StatusOr<long double> spherical_measurement_impl(const WkbGeometry& geometry, Ge
         return static_cast<long double>(line.length_meters());
     }
     case WkbGeometryType::POLYGON: {
+        // A polygon has no length (OGC). spherical_measurement has already validated the whole
+        // geometry, so building the polygon could not fail here and would only be thrown away.
+        if (kind == GeoMeasurementKind::LENGTH) {
+            return 0;
+        }
         GeoPolygon polygon;
         if (spherical_polygon(geometry, &polygon) != GEO_PARSE_OK) {
             return Status::InvalidArgument("Invalid GEOGRAPHY POLYGON");
```

**File**: `be/test/exprs/geography_functions_test.cpp` (modified, +41/-0)
```diff
@@ -3223,6 +3223,47 @@ TEST_F(geographyFunctionsTest, nativeGeographySphericalCallersMatchConstructedVa
     EXPECT_GT(rejected, 0);
 }
 
+TEST_F(geographyFunctionsTest, nativeGeographyLengthSkipsPolygonComponents) {
+    gflags::FlagSaver restore_flags;
+    FLAGS_s2debug = false;
+    // Each case pairs a geometry with the line-only geometry that has the same length.
+    const std::pair<const char*, const char*> cases[] = {
+            {"POLYGON ((0 0, 2 0, 1 2, 0 0))", "LINESTRING EMPTY"},
+            {"POLYGON ((0 0, 10 0, 10 10, 0 10, 0 0), (2 2, 4 2, 4 4, 2 4, 2 2))", "LINESTRING EMPTY"},
+            {"MULTIPOLYGON (((0 0, 2 0, 1 2, 0 0)), ((10 0, 12 0, 11 2, 10 0)))", "LINESTRING EMPTY"},
+            {"GEOMETRYCOLLECTION (POLYGON ((0 0, 2 0, 1 2, 0 0)), LINESTRING (0 0, 1 1))", "LINESTRING (0 0, 1 1)"},
+            {"GEOMETRYCOLLECTION (MULTIPOLYGON (((0 0, 2 0, 1 2, 0 0)), ((10 0, 12 0, 11 2, 10 0))), "
+             "MULTILINESTRING ((0 0, 1 1), (5 5, 6 7)))",
+             "MULTILINESTRING ((0 0, 1 1), (5 5, 6 7))"},
+    };
+    for (const auto& [text, lines_text] : cases) {
+        SCOPED_TRACE(text);
+        WkbGeometry geometry, lines;
+        ASSERT_TRUE(WkbCodec::parse_wkt(text, &geometry).ok());
+        ASSERT_TRUE(WkbCodec::parse_wkt(lines_text, &lines).ok());
+        auto length = spherical_measurement(geometry, GeoMeasurementKind::LENGTH);
+        ASSERT_TRUE(length.ok()) << length.status();
+        auto expected = spherical_measurement(lines, GeoMeasurementKind::LENGTH);
+        ASSERT_TRUE(expected.ok()) << expected.status();
+        EXPECT_EQ(*expected, *length);
+        // Area still builds the polygon components.
+        auto area = spherical_measurement(geometry, GeoMeasurementKind::AREA);
+        ASSERT_TRUE(area.ok()) << area.status();
+        EXPECT_GT(*area, 0);
+    }
+    // Invalid polygon components are still rejected by the up-front validation, with the same message.
+    for (const auto* text : {"POLYGON ((0 0, 2 2, 0 2, 2 0, 0 0))",
+                             "MULTIPOLYGON (((0 0, 2 0, 1 2, 0 0)), ((10 0, 12 2, 10 2, 12 0, 10 0)))",
+                             "GEOMETRYCOLLECTION (POLYGON ((0 0, 2 2, 0 2, 2 0, 0 0)), LINESTRING (0 0, 1 1))"}) {
+        SCOPED_TRACE(text);
+        WkbGeometry geometry;
+        ASSERT_TRUE(WkbCodec::parse_wkt(text, &geometry).ok());
+        auto length = spherical_measurement(geometry, GeoMeasurementKind::LENGTH);
+        ASSERT_FALSE(length.ok());
+        EXPECT_EQ("Measurement requires a valid GEOGRAPHY", length.status().message());
+    }
+}
+
 TEST_F(geographyFunctionsTest, nativeGeographySingleRingValidityWrappers) {
     gflags::FlagSaver restore_flags;
     FLAGS_s2debug = false;
```

#### Recent Merged Pull Requests:
- **PR #85565** (closed): Feature/78128 sse c 4.1.7 (@aleskanderl)
- **PR #85564** (2026-12-03): [BugFix] Keep the first validation when the tablet sink resends a chunk after creating partitions (backport #85328) (@mergify[bot])
- **PR #85563** (2026-12-03): [BugFix] Keep the first validation when the tablet sink resends a chunk after creating partitions (backport #85328) (@mergify[bot])
- **PR #85559** (2026-12-03): [BugFix] Ignore loading tasks of a previous broker load attempt (backport #85133) (backport #85199) (@mergify[bot])
- **PR #85558** (2026-12-03): [BugFix] Honor the timezone header in merge commit and parallel transaction stream loads (backport #85170) (backport #85191) (@mergify[bot])
- **PR #85557** (2026-12-03): [BugFix] Grow page builder buffers with the page instead of reserving a full page up front (backport #85167) (backport #85194) (@mergify[bot])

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

## X. [BugFix] Do not rewrite array_distinct(array_agg(x)) when the overload changes t

**RULE**:
When implementing operations in `fe/fe-core/src/main/java/com/starrocks/sql/optimizer/rule/transformation/ArrayDistinctAfterAggRule.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in StarRocks/starrocks. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b48618c9`: [BugFix] Do not rewrite array_distinct(array_agg(x)) when the overload changes the type. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `fe/fe-core/src/main/java/com/starrocks/sql/optimizer/rule/transformation/ArrayDistinctAfterAggRule.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
                // The lookup above accepts a match reached through an implicit cast, so a non-null
                // result does not mean array_agg_distinct actually supports this argument. JSON is
                // implicitly castable to BOOLEAN, and BOOLEAN is the first entry of NUMERIC_TYPES, so a
                // JSON argument resolves to array_agg_distinct(BOOLEAN) -> ARRAY<BOOLEAN>. Rewriting to
                // that would leave the aggregation returning ARRAY<BOOLEAN> while the column ref it
                // replaces still carries ARRAY<JSON>, which the plan validator rejects. Keep
                // array_distinct(array_agg(x)) instead: it answers correctly for these types.
                // Checked after the decimal rectification above, which is what aligns the return type
                // for decimals.
                if (!newFn.getReturnType().matchesType(oldFn.getReturnType())) {
                    replaceMap.put(entry.getKey(), entry.getValue());
                    continue;
                }
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b48618c9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
