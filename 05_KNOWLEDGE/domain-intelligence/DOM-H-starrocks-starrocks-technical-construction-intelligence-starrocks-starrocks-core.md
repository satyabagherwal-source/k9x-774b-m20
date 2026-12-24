# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: StarRocks/starrocks Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "StarRocks/starrocks",
  "source_url": "https://github.com/StarRocks/starrocks",
  "source_version": "5e22f60e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-24T15:15:50.899Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-starrocks-starrocks",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [StarRocks/starrocks](https://github.com/StarRocks/starrocks) (Revision: `5e22f60e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-24T15:15:50.899Z`  
> **Learning ID**: `learn-github-starrocks-starrocks`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from StarRocks/starrocks:

# Forensic Learning Record (Deep Inspection): StarRocks/starrocks

> **Canonical Artifact**: `07_PROJECT_LEARNING/starrocks-starrocks-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/StarRocks/starrocks](https://github.com/StarRocks/starrocks))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T15:15:48.522Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `StarRocks/starrocks`
- **Description**: The world's fastest open query engine for sub-second analytics both on and off the data lakehouse. With the flexibility to support nearly any scenario, StarRocks provides best-in-class performance for multi-dimensional analytics, real-time analytics, and ad-hoc queries. A Linux Foundation project.
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 12374 stars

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

### Incident Patch 1: `5e22f60e` (2026-12-24)
**Commit Message**: [BugFix] Lock the dictionary tables of other databases while planning a Broker Load (#88179)

Co-authored-by: tqqq <[REDACTED_EMAIL]>
Co-authored-by: tqqq <[REDACTED_EMAIL]>

**File**: `fe/fe-core/src/main/java/com/starrocks/load/Load.java` (modified, +29/-2)
```diff
@@ -125,6 +125,7 @@
 import java.util.Optional;
 import java.util.Set;
 import java.util.concurrent.TimeUnit;
+import java.util.function.Supplier;
 import java.util.stream.Collectors;
 
 import static com.starrocks.catalog.DefaultExpr.isValidDefaultFunction;
@@ -281,16 +282,42 @@ public static ConnectContext createLoadConnectContext(String dbName) {
     public static PlannerMetaLocker lockTablesToPlan(Database db, OlapTable table, List<ImportColumnDesc> columnDescs,
                                                      Expr whereExpr, long timeoutMs) throws StarRocksException {
         List<Expr> exprs = Lists.newArrayList();
+        addExprs(exprs, columnDescs, whereExpr);
+        return lockToPlan(() -> PlannerMetaLocker.forLoad(createLoadConnectContext(db.getFullName()), db, table, exprs),
+                timeoutMs);
+    }
+
+    /**
+     * READ-lock {@code db} as a whole, and the dictionary tables of other databases that planning a Broker Load of
+     * {@code fileGroups} into {@code tables} of {@code db} reads; see
+     * {@link PlannerMetaLocker#forLoadUnderDatabaseLock}.
+     *
+     * @return the locker holding the locks, which the caller unlocks
+     */
+    public static PlannerMetaLocker lockDatabaseToPlan(Database db, List<OlapTable> tables,
+                                                       List<BrokerFileGroup> fileGroups) throws StarRocksException {
+        List<Expr> exprs = Lists.newArrayList();
+        for (BrokerFileGroup fileGroup : fileGroups) {
+            addExprs(exprs, fileGroup.getColumnExprList(), fileGroup.getWhereExpr());
+        }
+        return lockToPlan(() -> PlannerMetaLocker.forLoadUnderDatabaseLock(
+                createLoadConnectContext(db.getFullName()), db, tables, exprs), -1);
+    }
+
+    private static void addExprs(List<Expr> exprs, List<ImportColumnDesc> columnDescs, Expr whereExpr) {
         if (columnDescs != null) {
             columnDescs.stream().map(ImportColumnDesc::getExpr).filter(Objects::nonNull).forEach(exprs::add);
         }
         if (whereExpr != null) {
             exprs.add(whereExpr);
         }
+    }
+
+    private static PlannerMetaLocker lockToPlan(Supplier<PlannerMetaLocker> newLocker, long timeoutMs)
+            throws StarRocksException {
         long deadlineNs = System.nanoTime() + TimeUnit.MILLISECONDS.toNanos(timeoutMs);
         for (int attempt = 1; ; attempt++) {
-            PlannerMetaLocker locker =
-                    PlannerMetaLocker.forLoad(createLoadConnectContext(db.getFullName()), db, table, exprs);
+            PlannerMetaLocker locker = newLocker.get();
             try {
                 if (timeoutMs < 0) {
                     locker.lock();
```

**File**: `fe/fe-core/src/main/java/com/starrocks/load/loadv2/BrokerLoadJob.java` (modified, +9/-3)
```diff
@@ -64,6 +64,7 @@
 import com.starrocks.load.BrokerFileGroupAggInfo.FileGroupAggKey;
 import com.starrocks.load.EtlJobType;
 import com.starrocks.load.FailMsg;
+import com.starrocks.load.Load;
 import com.starrocks.metric.MetricRepo;
 import com.starrocks.metric.TableMetricsEntity;
 import com.starrocks.metric.TableMetricsRegistry;
@@ -76,6 +77,7 @@
 import com.starrocks.server.GlobalStateMgr;
 import com.starrocks.server.LeaderLease;
 import com.starrocks.service.FrontendOptions;
+import com.starrocks.sql.analyzer.PlannerMetaLocker;
 import com.starrocks.sql.ast.AlterLoadStmt;
 import com.starrocks.sql.ast.BrokerDesc;
 import com.starrocks.sql.ast.LoadStmt;
@@ -542,6 +544,9 @@ private static TPartialUpdateMode resolvePartialUpdateThriftMode(String partialU
      * if the table was dropped or replaced by DROP/CREATE under the same id,
      * fail the load cleanly rather than planning against the wrong object.
      *
+     * <p>dict_mapping may read dictionary tables of other databases, which the
+     * DB lock does not cover: they are locked along with it.
+     *
      * <p>The tasks are built for {@code attemptTxnId} and returned, not
      * registered: {@link #registerLoadingTasks} registers them as one step.
      */
@@ -550,8 +555,9 @@ private List<LoadLoadingTask> buildLoadingTasksUnderReadLock(
             PreSplitProfile currentPreSplitProfile, long attemptTxnId) throws StarRocksException {
         TPartialUpdateMode partialUpdateThriftMode = resolvePartialUpdateThriftMode(partialUpdateMode);
         List<LoadLoadingTask> tasks = Lists.newArrayList();
-        Locker locker = new Locker();
-        locker.lockDatabase(db.getId(), LockType.READ);
+        PlannerMetaLocker locker = Load.lockDatabaseToPlan(db,
+                perTableInputs.stream().map(PreSplitHookInput::targetTable).toList(),
+                perTableInputs.stream().flatMap(input -> input.fileGroups().stream()).toList());
         try {
             for (PreSplitHookInput input : perTableInputs) {
                 OlapTable snapshotTable = input.targetTable();
@@ -598,7 +604,7 @@ private List<LoadLoadingTask> buildLoadingTasksUnderReadLock(
                 tasks.add(task);
             }
         } finally {
-            locker.unLockDatabase(db.getId(), LockType.READ);
+            locker.unlock();
         }
         return tasks;
     }
```

**File**: `fe/fe-core/src/main/java/com/starrocks/sql/analyzer/PlannerMetaLocker.java` (modified, +51/-16)
```diff
@@ -13,6 +13,7 @@
 // limitations under the License.
 package com.starrocks.sql.analyzer;
 
+import com.google.common.base.Preconditions;
 import com.google.common.base.Strings;
 import com.google.common.collect.Maps;
 import com.starrocks.catalog.Column;
@@ -104,6 +105,12 @@ public class PlannerMetaLocker implements AutoCloseable {
      */
     private Map<Long, Set<Long>> tables = Maps.newTreeMap(Long::compareTo);
 
+    /**
+     * The database to READ-lock as a whole, in its turn among {@link #tables}, instead of only its tables there; null
+     * for none. See {@link #forLoadUnderDatabaseLock}.
+     */
+    private Long wholeDbId = null;
+
     /**
      * Stack of acquisitions still owed a matching {@code unlock()}. Each successful
      * {@link #lock()} / {@link #tryLock} pushes the list of {@code (dbId, tableIds)} entries it
@@ -177,16 +184,35 @@ public boolean mayReachExternalTablePolicy() {
      */
     public static PlannerMetaLocker forLoad(ConnectContext session, Database db, OlapTable destTable,
                                             Collection<Expr> exprs) {
-        return new PlannerMetaLocker(session, db, destTable, exprs);
+        return new PlannerMetaLocker(session, db, List.of(destTable), exprs);
+    }
+
+    /**
+     * {@link #forLoad} for a load into several tables of {@code db} that is planned under the READ lock of the whole
+     * database. The database is locked in its turn among those of the dictionary tables: taking it on its own, before
+     * or after them, would break the order by database id. Such a locker supports {@link #lock()} but not
+     * {@link #tryLock}.
+     */
+    public static PlannerMetaLocker forLoadUnderDatabaseLock(ConnectContext session, Database db,
+                                                             Collection<OlapTable> destTables,
+                                                             Collection<Expr> exprs) {
+        PlannerMetaLocker locker = new PlannerMetaLocker(session, db, destTables, exprs);
+        locker.wholeDbId = db.getId();
+        locker.dbs.put(db.getId(), db);
+        locker.tables.computeIfAbsent(db.getId(), id -> new HashSet<>());
+        return locker;
     }
 
-    private PlannerMetaLocker(ConnectContext session, Database db, OlapTable destTable, Collection<Expr> exprs) {
+    private PlannerMetaLocker(ConnectContext session, Database db, Collection<OlapTable> destTables,
+                              Collection<Expr> exprs) {
         TableCollector collector = new TableCollector(session, dbs, tables);
-        Pair<Database, Table> dest = new Pair<>(db, destTable);
-        collector.put(dest);
-        // The full schema: a load also computes the generated columns a running schema change is adding
-        // (Load#initColumns), which the base schema does not have yet.
-        collector.visitGeneratedColumns(destTable.getFullSchema());
+        for (OlapTable destTable : destTables) {
+            Pair<Database, Table> dest = new Pair<>(db, destTable);
+            collector.put(dest);
+            // The full schema: a load also computes the generated columns a running schema change is adding
+            // (Load#initColumns), which the base schema does not have yet.
+            collector.visitGeneratedColumns(destTable.getFullSchema());
+        }
         exprs.forEach(collector::visit);
         this.queryId = session.getQueryId();
         this.session = session;
@@ -336,6 +362,7 @@ private interface TablesAcquirer {
     }
 
     private boolean tryLock(TablesAcquirer acquirer) {
+        Preconditions.checkState(wholeDbId == null, "a whole database lock has no bounded wait");
         Locker locker = new Locker(queryId);
 
         boolean isLockSuccess = false;
@@ -408,9 +435,12 @@ public void lock() {
         List<Map.Entry<Long, Set<Long>>> lockedEntries = new ArrayList<>(tables.size());
         try {
             for (Map.Entry<Long, Set<Long>> entry : tables.entrySet()) {
-                Database database = dbs.get(entry.getKey());
-                List<Long> tableIds = new ArrayList<>(entry.getValue());
-                locker.lockTablesWithIntensiveDbLock(database.getId(), tableIds, LockType.READ);
+                if (entry.getKey().equals(wholeDbId)) {
+                    locker.lockDatabase(wholeDbId, LockType.READ);
+                } else {
+                    locker.lockTablesWithIntensiveDbLock(entry.getKey(), new ArrayList<>(entry.getValue()),
+                            LockType.READ);
+                }
                 lockedEntries.add(entry);
             }
             // Record this acquisition so the matching unlock() releases exactly what it locked.
@@ -427,8 +457,7 @@ public void lock() {
             for (int i = lockedEntries.size() - 1; i >= 0; i--) {
                 Map.Entry<Long, Set<Long>> entry = lockedEntries.get(i);
                 try {
-                    locker.unLockTablesWithIntensiveDbLock(
-                            entry.getK
```

**File**: `fe/fe-core/src/test/java/com/starrocks/load/loadv2/BrokerLoadDictTableLockTest.java` (added, +212/-0)
```diff
@@ -0,0 +1,212 @@
+// Copyright 2021-present StarRocks, Inc. All rights reserved.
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
+package com.starrocks.load.loadv2;
+
+import com.starrocks.alter.reshard.presplit.PreSplitProfile;
+import com.starrocks.catalog.Database;
+import com.starrocks.catalog.OlapTable;
+import com.starrocks.common.jmockit.Deencapsulation;
+import com.starrocks.common.util.concurrent.lock.LockType;
+import com.starrocks.common.util.concurrent.lock.Locker;
+import com.starrocks.load.BrokerFileGroup;
+import com.starrocks.load.streamload.StreamLoadInfo;
+import com.starrocks.qe.ConnectContext;
+import com.starrocks.server.GlobalStateMgr;
+import com.starrocks.sql.analyzer.PlannerMetaLocker;
+import com.starrocks.sql.ast.BrokerDesc;
+import com.starrocks.thrift.TFileType;
+import com.starrocks.thrift.TStreamLoadPutRequest;
+import com.starrocks.utframe.StarRocksAssert;
+import com.starrocks.utframe.UtFrameUtils;
+import mockit.Invocation;
+import mockit.Mock;
+import mockit.MockUp;
+import org.junit.jupiter.api.Assertions;
+import org.junit.jupiter.api.BeforeAll;
+import org.junit.jupiter.api.Test;
+import org.mockito.Mockito;
+
+import java.util.List;
+import java.util.Map;
+import java.util.concurrent.CompletableFuture;
+import java.util.concurrent.CountDownLatch;
+import java.util.concurrent.TimeUnit;
+import java.util.concurrent.atomic.AtomicInteger;
+
+// The dictionary tables of other databases that dict_mapping reads in a Broker Load are locked while it is planned,
+// along with the whole destination database.
+public class BrokerLoadDictTableLockTest {
+    private static Database loadDb;
+    private static Database dictDb;
+    private static OlapTable plain;
+    private static OlapTable generated;
+    private static OlapTable dict;
+
+    @BeforeAll
+    public static void beforeClass() throws Exception {
+        UtFrameUtils.createMinStarRocksCluster();
+        ConnectContext ctx = UtFrameUtils.createDefaultCtx();
+        StarRocksAssert starRocksAssert = new StarRocksAssert(ctx);
+        starRocksAssert.withDatabase("dict_db").withDatabase("load_db");
+        starRocksAssert.useDatabase("load_db");
+        starRocksAssert.withTable("CREATE TABLE dict_db.dict (k VARCHAR NOT NULL, v BIGINT NOT NULL AUTO_INCREMENT) "
+                + "PRIMARY KEY(k) DISTRIBUTED BY HASH(k) BUCKETS 1 PROPERTIES('replication_num' = '1')");
+        starRocksAssert.withTable("CREATE TABLE plain (k VARCHAR NOT NULL, v BIGINT) "
+                + "DUPLICATE KEY(k) DISTRIBUTED BY HASH(k) BUCKETS 1 PROPERTIES('replication_num' = '1')");
+        starRocksAssert.withTable("CREATE TABLE generated (k VARCHAR NOT NULL, "
+                + "v BIGINT AS dict_mapping('dict_db.dict', k)) "
+                + "DUPLICATE KEY(k) DISTRIBUTED BY HASH(k) BUCKETS 1 PROPERTIES('replication_num' = '1')");
+        loadDb = GlobalStateMgr.getCurrentState().getLocalMetastore().getDb("load_db");
+        dictDb = GlobalStateMgr.getCurrentState().getLocalMetastore().getDb("dict_db");
+        plain = (OlapTable) loadDb.getTable("plain");
+        generated = (OlapTable) loadDb.getTable("generated");
+        dict = (OlapTable) dictDb.getTable("dict");
+    }
+
+    private static TStreamLoadPutRequest request(String columns, String where) {
+        TStreamLoadPutRequest request = new TStreamLoadPutRequest();
+        request.setDb("load_db");
+        request.setTbl("plain");
+        request.setUser("root");
+        request.setTxnId(1024);
+        request.setFileType(TFileType.FILE_STREAM);
+        if (columns != null) {
+            request.setColumns(columns);
+        }
+        if (where != null) {
+            request.setWhere(where);
+        }
+        return request;
+    }
+
+    // Whether another thread can take the WRITE lock of the table now.
+    private static boolean writable(Database db, OlapTable table) {
+        return CompletableFuture.supplyAsync(() -> {
+            Locker locker = new Locker();
+            if (!locker.tryLockTableWithIntensiveDbLock(db.getId(), table.getId(), LockType.WRITE, 50,
+                    TimeUnit.MILLISECONDS)) {
+                return false;
+            }
+            locker.unLockTableWithIntensiveDbLock(db.getId(), table.getId(), LockType.WRITE);
+            return true;
+        }).join();
+    }
+
+    // Plan a Broker Load into the table, running onPrepare where the loading task is planned.
+    private static void planBrokerLoa
```

---

### Incident Patch 2: `a7621c89` (2026-12-24)
**Commit Message**: [BugFix] Lock the dictionary tables dict_mapping reads while planning a load (#88171)

Co-authored-by: tqqq <[REDACTED_EMAIL]>
Co-authored-by: tqqq <[REDACTED_EMAIL]>

**File**: `fe/fe-core/src/main/java/com/starrocks/common/util/concurrent/lock/Locker.java` (modified, +20/-3)
```diff
@@ -32,6 +32,7 @@
 import java.util.Set;
 import java.util.UUID;
 import java.util.concurrent.TimeUnit;
+import java.util.function.LongSupplier;
 
 public class Locker {
     private static final Logger LOG = LogManager.getLogger(Locker.class);
@@ -291,6 +292,23 @@ private void rollbackPartialIntensiveLock(Long dbId, LockType intentionType,
      */
     public boolean tryLockTablesWithIntensiveDbLock(Long dbId, List<Long> tableList, LockType lockType,
                                                     long timeout, TimeUnit unit) {
+        long timeoutMs = toLockTimeoutMs(timeout, unit);
+        return tryLockTablesWithIntensiveDbLock(dbId, tableList, lockType, () -> timeoutMs);
+    }
+
+    /**
+     * As above, but all the acquisitions together wait until {@code deadlineNs}, a {@link System#nanoTime} value,
+     * instead of each for the whole timeout.
+     */
+    public boolean tryLockTablesWithIntensiveDbLockUntil(Long dbId, List<Long> tableList, LockType lockType,
+                                                         long deadlineNs) {
+        // At least 1 ms: 0 would wait without bound, and a lock that is free is taken even at the deadline.
+        return tryLockTablesWithIntensiveDbLock(dbId, tableList, lockType,
+                () -> Math.max(1, TimeUnit.NANOSECONDS.toMillis(deadlineNs - System.nanoTime())));
+    }
+
+    private boolean tryLockTablesWithIntensiveDbLock(Long dbId, List<Long> tableList, LockType lockType,
+                                                     LongSupplier timeoutMs) {
         Preconditions.checkState(lockType.equals(LockType.READ) || lockType.equals(LockType.WRITE));
         LockTargetValidator.validateTableIds(tableList);
         List<Long> tableListClone = new ArrayList<>(tableList);
@@ -300,14 +318,13 @@ public boolean tryLockTablesWithIntensiveDbLock(Long dbId, List<Long> tableList,
         boolean dbLockHeld = false;
         List<Long> ridLockedList = new ArrayList<>();
         boolean success = false;
-        long timeoutMs = toLockTimeoutMs(timeout, unit);
         try {
-            this.lock(dbId, intentionType, timeoutMs);
+            this.lock(dbId, intentionType, timeoutMs.getAsLong());
             dbLockHeld = true;
 
             Collections.sort(tableListClone);
             for (Long rid : tableListClone) {
-                this.lock(rid, lockType, timeoutMs);
+                this.lock(rid, lockType, timeoutMs.getAsLong());
                 ridLockedList.add(rid);
             }
             success = true;
```

**File**: `fe/fe-core/src/main/java/com/starrocks/load/Load.java` (modified, +40/-0)
```diff
@@ -73,6 +73,7 @@
 import com.starrocks.sql.analyzer.ExpressionAnalyzer;
 import com.starrocks.sql.analyzer.Field;
 import com.starrocks.sql.analyzer.IndexAnalyzer;
+import com.starrocks.sql.analyzer.PlannerMetaLocker;
 import com.starrocks.sql.analyzer.RelationFields;
 import com.starrocks.sql.analyzer.RelationId;
 import com.starrocks.sql.analyzer.ResolvedAIFunctionDetector;
@@ -101,6 +102,7 @@
 import com.starrocks.sql.ast.expression.NullLiteral;
 import com.starrocks.sql.ast.expression.SlotRef;
 import com.starrocks.sql.ast.expression.StringLiteral;
+import com.starrocks.sql.common.StarRocksPlannerException;
 import com.starrocks.sql.optimizer.operator.scalar.ColumnRefOperator;
 import com.starrocks.thrift.TBrokerScanRangeParams;
 import com.starrocks.thrift.TFileFormatType;
@@ -119,8 +121,10 @@
 import java.util.List;
 import java.util.Map;
 import java.util.Map.Entry;
+import java.util.Objects;
 import java.util.Optional;
 import java.util.Set;
+import java.util.concurrent.TimeUnit;
 import java.util.stream.Collectors;
 
 import static com.starrocks.catalog.DefaultExpr.isValidDefaultFunction;
@@ -268,6 +272,42 @@ public static ConnectContext createLoadConnectContext(String dbName) {
         return connectContext;
     }
 
+    /**
+     * READ-lock the tables planning a load into {@code table} reads; see {@link PlannerMetaLocker#forLoad}.
+     *
+     * @param timeoutMs bound on the wait for all the locks together, or negative for none
+     * @return the locker holding the locks, which the caller unlocks, or null when the wait timed out
+     */
+    public static PlannerMetaLocker lockTablesToPlan(Database db, OlapTable table, List<ImportColumnDesc> columnDescs,
+                                                     Expr whereExpr, long timeoutMs) throws StarRocksException {
+        List<Expr> exprs = Lists.newArrayList();
+        if (columnDescs != null) {
+            columnDescs.stream().map(ImportColumnDesc::getExpr).filter(Objects::nonNull).forEach(exprs::add);
+        }
+        if (whereExpr != null) {
+            exprs.add(whereExpr);
+        }
+        long deadlineNs = System.nanoTime() + TimeUnit.MILLISECONDS.toNanos(timeoutMs);
+        for (int attempt = 1; ; attempt++) {
+            PlannerMetaLocker locker =
+                    PlannerMetaLocker.forLoad(createLoadConnectContext(db.getFullName()), db, table, exprs);
+            try {
+                if (timeoutMs < 0) {
+                    locker.lock();
+                } else if (!locker.tryLockUntil(deadlineNs)) {
+                    return null;
+                }
+                return locker;
+            } catch (StarRocksPlannerException e) {
+                // A dictionary table was dropped or recreated before it was locked: resolve the names again rather than
+                // fail the load, which would pause a routine load job.
+                if (attempt == 3) {
+                    throw new StarRocksException(e.getMessage(), e);
+                }
+            }
+        }
+    }
+
     public static List<ImportColumnDesc> getMaterializedShadowColumnDesc(Table tbl, String dbName, boolean analyze) {
         List<ImportColumnDesc> shadowColumnDescs = Lists.newArrayList();
         for (Column column : tbl.getFullSchema()) {
```

**File**: `fe/fe-core/src/main/java/com/starrocks/load/batchwrite/MergeCommitTask.java` (modified, +6/-10)
```diff
@@ -44,9 +44,8 @@
 import com.starrocks.common.util.RuntimeProfile;
 import com.starrocks.common.util.TimeUtils;
 import com.starrocks.common.util.concurrent.lock.LockTimeoutException;
-import com.starrocks.common.util.concurrent.lock.LockType;
-import com.starrocks.common.util.concurrent.lock.Locker;
 import com.starrocks.http.rest.TransactionResult;
+import com.starrocks.load.Load;
 import com.starrocks.load.LoadConstants;
 import com.starrocks.load.loadv2.LoadErrorUtils;
 import com.starrocks.load.loadv2.LoadJob;
@@ -59,6 +58,7 @@
 import com.starrocks.qe.scheduler.Coordinator;
 import com.starrocks.server.GlobalStateMgr;
 import com.starrocks.sql.LoadPlanner;
+import com.starrocks.sql.analyzer.PlannerMetaLocker;
 import com.starrocks.task.LoadEtlTask;
 import com.starrocks.thrift.TLoadInfo;
 import com.starrocks.thrift.TNetworkAddress;
@@ -519,12 +519,9 @@ private ConnectContext createConnectContext(OlapTable table) {
     private LoadPlanner createLoadPlan(Database database, OlapTable table, ConnectContext connectContext, long timeoutMs)
             throws Exception {
         try (Timer ignored = Tracers.watchScope(Tracers.Module.BASE, "LoadPlanner")) {
-            Locker locker = new Locker();
-            boolean locked =
-                    locker.tryLockTablesWithIntensiveDbLock(database.getId(), Lists.newArrayList(table.getId()),
-                            LockType.READ,
-                            timeoutMs, TimeUnit.MILLISECONDS);
-            if (!locked) {
+            PlannerMetaLocker locker = Load.lockTablesToPlan(database, table, streamLoadInfo.getColumnExprDescs(),
+                    streamLoadInfo.getWhereExpr(), timeoutMs);
+            if (locker == null) {
                 throw new LockTimeoutException(
                         String.format("Timed out acquiring read lock. db=%s, table=%s, timeoutMs=%s",
                                 tableRef.getDbName(), tableRef.getTableName(), timeoutMs));
@@ -542,8 +539,7 @@ private LoadPlanner createLoadPlan(Database database, OlapTable table, ConnectCo
                 loadPlanner.plan();
                 return loadPlanner;
             } finally {
-                locker.unLockTablesWithIntensiveDbLock(database.getId(), Lists.newArrayList(table.getId()),
-                        LockType.READ);
+                locker.unlock();
             }
         }
     }
```

**File**: `fe/fe-core/src/main/java/com/starrocks/load/routineload/CoordinatedRoundExecutor.java` (modified, +4/-6)
```diff
@@ -16,7 +16,6 @@
 
 import com.google.common.annotations.VisibleForTesting;
 import com.google.common.collect.ImmutableMap;
-import com.google.common.collect.Lists;
 import com.starrocks.catalog.Database;
 import com.starrocks.catalog.OlapTable;
 import com.starrocks.catalog.PhysicalPartition;
@@ -29,8 +28,6 @@
 import com.starrocks.common.Status;
 import com.starrocks.common.util.DebugUtil;
 import com.starrocks.common.util.KafkaUtil;
-import com.starrocks.common.util.concurrent.lock.LockType;
-import com.starrocks.common.util.concurrent.lock.Locker;
 import com.starrocks.lake.CommitRateLimiter;
 import com.starrocks.lake.compaction.CompactionMgr;
 import com.starrocks.lake.compaction.PartitionIdentifier;
@@ -48,6 +45,7 @@
 import com.starrocks.server.GlobalStateMgr;
 import com.starrocks.server.RunMode;
 import com.starrocks.sql.LoadPlanner;
+import com.starrocks.sql.analyzer.PlannerMetaLocker;
 import com.starrocks.system.ComputeNode;
 import com.starrocks.task.LoadEtlTask;
 import com.starrocks.thrift.TKafkaRLTaskProgress;
@@ -295,8 +293,8 @@ boolean plan() {
             info.setComputeResource(task.getComputeResource());
             ConnectContext context = createConnectContext(info);
 
-            Locker locker = new Locker();
-            locker.lockTablesWithIntensiveDbLock(db.getId(), Lists.newArrayList(table.getId()), LockType.READ);
+            PlannerMetaLocker locker =
+                    Load.lockTablesToPlan(db, table, info.getColumnExprDescs(), info.getWhereExpr(), -1);
             try (var scope = context.bindScope()) {
                 // Under the ingestion slowdown the rounds are as short as their commits need and follow one another
                 // at once; otherwise a caught-up job consumes about as long as a window's data takes.
@@ -330,7 +328,7 @@ boolean plan() {
                 planner.plan();
                 coordinator = job.getCoordinatorFactory().createStreamLoadScheduler(planner);
             } finally {
-                locker.unLockTablesWithIntensiveDbLock(db.getId(), Lists.newArrayList(table.getId()), LockType.READ);
+                locker.unlock();
             }
             coordinator.setLoadJobType(TLoadJobType.ROUTINE_LOAD);
             if (coordinator instanceof DefaultCoordinator) {
```

**File**: `fe/fe-core/src/main/java/com/starrocks/load/routineload/RoutineLoadJob.java` (modified, +6/-5)
```diff
@@ -90,6 +90,7 @@
 import com.starrocks.server.RunMode;
 import com.starrocks.server.WarehouseManager;
 import com.starrocks.sql.LoadPlanner;
+import com.starrocks.sql.analyzer.PlannerMetaLocker;
 import com.starrocks.sql.ast.ColumnSeparator;
 import com.starrocks.sql.ast.CreateRoutineLoadStmt;
 import com.starrocks.sql.ast.ImportColumnDesc;
@@ -1087,11 +1088,11 @@ public TExecPlanFragmentParams plan(TUniqueId loadId, long txnId, String label,
         StreamLoadMgr streamLoadManager = GlobalStateMgr.getCurrentState().getStreamLoadMgr();
         TExecPlanFragmentParams planParams = null;
         StreamLoadTask streamLoadTask;
-        Locker locker = new Locker();
-        locker.lockTablesWithIntensiveDbLock(db.getId(), Lists.newArrayList(table.getId()), LockType.READ);
+        StreamLoadInfo info = StreamLoadInfo.fromRoutineLoadJob(this);
+        info.setTxnId(txnId);
+        PlannerMetaLocker locker = Load.lockTablesToPlan(db, (OlapTable) table, info.getColumnExprDescs(),
+                info.getWhereExpr(), -1);
         try {
-            StreamLoadInfo info = StreamLoadInfo.fromRoutineLoadJob(this);
-            info.setTxnId(txnId);
 
             Coordinator coord = null;
             if (Config.enable_pipeline_routine_load && beId != RoutineLoadTaskInfo.INVALID_BE_ID) {
@@ -1186,7 +1187,7 @@ public TExecPlanFragmentParams plan(TUniqueId loadId, long txnId, String label,
             planParams.setDb_name(db.getFullName());
             planParams.setLoad_job_id(txnId);
         } finally {
-            locker.unLockTablesWithIntensiveDbLock(db.getId(), Lists.newArrayList(table.getId()), LockType.READ);
+            locker.unlock();
         }
 
         // Register the task after releasing the table lock. addLoadTask waits for the StreamLoadMgr write lock, whose
```

**File**: `fe/fe-core/src/main/java/com/starrocks/service/FrontendServiceImpl.java` (modified, +7/-6)
```diff
@@ -134,6 +134,7 @@
 import com.starrocks.leader.CheckpointController;
 import com.starrocks.leader.LeaderImpl;
 import com.starrocks.load.EtlJobType;
+import com.starrocks.load.Load;
 import com.starrocks.load.LoadJobRedaction;
 import com.starrocks.load.LoadJobVisibility;
 import com.starrocks.load.LoadJobVisibility.VisibleTask;
@@ -190,6 +191,7 @@
 import com.starrocks.sql.analyzer.AlterTableClauseAnalyzer;
 import com.starrocks.sql.analyzer.AnalyzerUtils;
 import com.starrocks.sql.analyzer.Authorizer;
+import com.starrocks.sql.analyzer.PlannerMetaLocker;
 import com.starrocks.sql.analyzer.SemanticException;
 import com.starrocks.sql.ast.AddPartitionClause;
 import com.starrocks.sql.ast.CancelAlterTableStmt;
@@ -1908,15 +1910,14 @@ TExecPlanFragmentParams streamLoadPutImpl(ConnectContext context, TStreamLoadPut
         // Otherwise, it will result in error like "call frontend service failed"
         timeoutMs = timeoutMs * 3 / 4;
 
-        Locker locker = new Locker();
-        if (!locker.tryLockTablesWithIntensiveDbLock(db.getId(), Lists.newArrayList(table.getId()), LockType.READ,
-                timeoutMs, TimeUnit.MILLISECONDS)) {
+        StreamLoadInfo streamLoadInfo = StreamLoadInfo.fromTStreamLoadPutRequest(request, db);
+        PlannerMetaLocker locker = Load.lockTablesToPlan(db, (OlapTable) table, streamLoadInfo.getColumnExprDescs(),
+                streamLoadInfo.getWhereExpr(), timeoutMs);
+        if (locker == null) {
             throw new LockTimeoutException(
                     "get database read lock timeout, database=" + dbName + ", timeout=" + timeoutMs + "ms");
         }
         try {
-            StreamLoadInfo streamLoadInfo = StreamLoadInfo.fromTStreamLoadPutRequest(request, db);
-
             TExecPlanFragmentParams plan;
             Coordinator coord;
             StreamLoadTask streamLoadTask;
@@ -2015,7 +2016,7 @@ TExecPlanFragmentParams streamLoadPutImpl(ConnectContext context, TStreamLoadPut
 
             return plan;
         } finally {
-            locker.unLockTablesWithIntensiveDbLock(db.getId(), Lists.newArrayList(table.getId()), LockType.READ);
+            locker.unlock();
         }
     }
 
```

**File**: `fe/fe-core/src/main/java/com/starrocks/sql/LoadPlanner.java` (modified, +13/-7)
```diff
@@ -20,6 +20,7 @@
 import com.google.common.collect.Lists;
 import com.google.common.collect.Sets;
 import com.starrocks.catalog.Column;
+import com.starrocks.catalog.Database;
 import com.starrocks.catalog.OlapTable;
 import com.starrocks.catalog.Partition;
 import com.starrocks.catalog.PartitionNames;
@@ -29,11 +30,10 @@
 import com.starrocks.common.DdlException;
 import com.starrocks.common.IdGenerator;
 import com.starrocks.common.LoadException;
+import com.starrocks.common.MetaNotFoundException;
 import com.starrocks.common.Pair;
 import com.starrocks.common.StarRocksException;
 import com.starrocks.common.util.DebugUtil;
-import com.starrocks.common.util.concurrent.lock.LockType;
-import com.starrocks.common.util.concurrent.lock.Locker;
 import com.starrocks.load.BrokerFileGroup;
 import com.starrocks.load.EtlJobType;
 import com.starrocks.load.Load;
@@ -54,7 +54,9 @@
 import com.starrocks.planner.TupleDescriptor;
 import com.starrocks.qe.ConnectContext;
 import com.starrocks.qe.SessionVariable;
+import com.starrocks.server.GlobalStateMgr;
 import com.starrocks.server.WarehouseManager;
+import com.starrocks.sql.analyzer.PlannerMetaLocker;
 import com.starrocks.sql.analyzer.SemanticException;
 import com.starrocks.sql.ast.AggregateType;
 import com.starrocks.sql.ast.BrokerDesc;
@@ -309,8 +311,8 @@ public void setJsonOptions(LoadJob.JSONOptions options) {
     }
 
     /**
-     * {@link #plan()} under the destination table's READ lock, for a caller that holds no table or database lock of its
-     * own: the transaction stream load (StreamLoadTask).
+     * {@link #plan()} under the READ locks of the destination table and the dictionary tables planning reads, for a
+     * caller that holds no table or database lock of its own: the transaction stream load (StreamLoadTask).
      *
      * <p>The load's slots (the tuple descriptor) and the sink's schema param -- the index columns and the schema id the
      * BE writes with, see OlapTableSink#complete -- must come from one version of the table schema. A fast schema
@@ -320,12 +322,16 @@ public void setJsonOptions(LoadJob.JSONOptions options) {
      * does not take it itself because a file load's scan node set-up may reach remote storage.
      */
     public void planUnderTableLock() throws StarRocksException {
-        Locker locker = new Locker();
-        locker.lockTableWithIntensiveDbLock(dbId, destTable.getId(), LockType.READ);
+        Database db = GlobalStateMgr.getCurrentState().getLocalMetastore().getDb(dbId);
+        if (db == null) {
+            throw new MetaNotFoundException("db " + dbId + " does not exist");
+        }
+        PlannerMetaLocker locker = Load.lockTablesToPlan(db, (OlapTable) destTable, columnDescs,
+                streamLoadInfo == null ? null : streamLoadInfo.getWhereExpr(), -1);
         try {
             plan();
         } finally {
-            locker.unLockTableWithIntensiveDbLock(dbId, destTable.getId(), LockType.READ);
+            locker.unlock();
         }
     }
 
```

**File**: `fe/fe-core/src/main/java/com/starrocks/sql/analyzer/PlannerMetaLocker.java` (modified, +51/-3)
```diff
@@ -168,6 +168,33 @@ public boolean mayReachExternalTablePolicy() {
         return mayReachExternalTablePolicy;
     }
 
+    /**
+     * Locks what planning a load into {@code destTable} reads: the table itself, and the dictionary tables dict_mapping
+     * names in {@code exprs} (the load's column mappings and filter) or in the table's generated columns. Unlike the
+     * constructor, this leaves the session's statement databases alone.
+     *
+     * @param session the names in the expressions resolve in it, as they do when the load's expressions are analyzed
+     */
+    public static PlannerMetaLocker forLoad(ConnectContext session, Database db, OlapTable destTable,
+                                            Collection<Expr> exprs) {
+        return new PlannerMetaLocker(session, db, destTable, exprs);
+    }
+
+    private PlannerMetaLocker(ConnectContext session, Database db, OlapTable destTable, Collection<Expr> exprs) {
+        TableCollector collector = new TableCollector(session, dbs, tables);
+        Pair<Database, Table> dest = new Pair<>(db, destTable);
+        collector.put(dest);
+        // The full schema: a load also computes the generated columns a running schema change is adding
+        // (Load#initColumns), which the base schema does not have yet.
+        collector.visitGeneratedColumns(destTable.getFullSchema());
+        exprs.forEach(collector::visit);
+        this.queryId = session.getQueryId();
+        this.session = session;
+        this.walkedViews = collector.walkedViews;
+        this.walkedSyncMVs = collector.walkedSyncMVs;
+        this.walkedDicts = collector.walkedDicts;
+    }
+
     private PlannerMetaLocker(UUID queryId, long acquireTimeoutMs) {
         this.queryId = queryId;
         this.acquireTimeoutMs = acquireTimeoutMs;
@@ -291,15 +318,32 @@ private boolean locksTable(long tableId) {
      * Try to acquire the lock, return false if the lock cannot be obtained.
      */
     public boolean tryLock(long timeout, TimeUnit unit) {
+        return tryLock((locker, dbId, tableIds) ->
+                locker.tryLockTablesWithIntensiveDbLock(dbId, tableIds, LockType.READ, timeout, unit));
+    }
+
+    /**
+     * {@link #tryLock}, where all the acquisitions together wait until {@code deadlineNs}, a {@link System#nanoTime}
+     * value, instead of each for the whole timeout.
+     */
+    public boolean tryLockUntil(long deadlineNs) {
+        return tryLock((locker, dbId, tableIds) ->
+                locker.tryLockTablesWithIntensiveDbLockUntil(dbId, tableIds, LockType.READ, deadlineNs));
+    }
+
+    private interface TablesAcquirer {
+        boolean tryLock(Locker locker, long dbId, List<Long> tableIds);
+    }
+
+    private boolean tryLock(TablesAcquirer acquirer) {
         Locker locker = new Locker(queryId);
 
         boolean isLockSuccess = false;
         List<Map.Entry<Long, Set<Long>>> lockedEntries = new ArrayList<>(tables.size());
         try {
             for (Map.Entry<Long, Set<Long>> entry : tables.entrySet()) {
                 Database database = dbs.get(entry.getKey());
-                if (!locker.tryLockTablesWithIntensiveDbLock(database.getId(), new ArrayList<>(entry.getValue()),
-                        LockType.READ, timeout, unit)) {
+                if (!acquirer.tryLock(locker, database.getId(), new ArrayList<>(entry.getValue()))) {
                     return false;
                 }
                 lockedEntries.add(entry);
@@ -1036,10 +1080,14 @@ private void visitGeneratedColumns(Pair<Database, Table> dbAndTable) {
             if (dbAndTable == null || !(dbAndTable.second instanceof OlapTable table) || !table.hasGeneratedColumn()) {
                 return;
             }
+            visitGeneratedColumns(table.getBaseSchema());
+        }
+
+        private void visitGeneratedColumns(List<Column> columns) {
             // Only the dictionary names, string literals, matter here: walk the stored expressions as they are. No lock
             // is held, and getGeneratedColumnExpr would write the current column names into the table's own copy. Do
             // not lock the table instead: this walk has no wait bound, and may run with other tables locked.
-            for (Column column : table.getBaseSchema()) {
+            for (Column column : columns) {
                 Expr expr = column.getStoredGeneratedColumnExpr();
                 if (expr != null) {
                     visitOutsideTheStatement(false, () -> visit(expr));
```

---

### Incident Patch 3: `50897afc` (2026-12-24)
**Commit Message**: [BugFix] Fix Iceberg identity+bucket manifest count, subfield join keys, dict_mapping lock gaps and Hive CREATE TABLE LIKE partitioning (#88094)

Signed-off-by: tqqq <[REDACTED_EMAIL]>
Co-authored-by: tqqq <[REDACTED_EMAIL]>

**File**: `fe/fe-core/src/main/java/com/starrocks/catalog/Column.java` (modified, +8/-0)
```diff
@@ -684,6 +684,14 @@ public Expr getGeneratedColumnExpr(List<Column> schema) {
         return res;
     }
 
+    /**
+     * The generated-column expression as stored, shared and read-only: its column names may be stale after a rename.
+     * For a reader that needs no column names; others use {@link #getGeneratedColumnExpr(Map)}.
+     */
+    public Expr getStoredGeneratedColumnExpr() {
+        return generatedColumnExpr == null ? null : generatedColumnExpr.getExpr();
+    }
+
     public void setGeneratedColumnExpr(ColumnIdExpr expr) {
         generatedColumnExpr = expr;
     }
```

**File**: `fe/fe-core/src/main/java/com/starrocks/connector/hive/HiveMetastoreOperations.java` (modified, +5/-5)
```diff
@@ -209,7 +209,8 @@ public boolean createTable(CreateTableStmt stmt, List<Column> partitionColumns)
                 .setPartitionColumnNames(partitionColNames)
                 .setDataColumnNames(stmt.getColumns().stream()
                         .map(Column::getName)
-                        .collect(Collectors.toList()).subList(0, stmt.getColumns().size() - partitionColNames.size()))
+                        .filter(name -> partitionColNames.stream().noneMatch(name::equalsIgnoreCase))
+                        .collect(Collectors.toList()))
                 .setFullSchema(stmt.getColumns())
                 .setTableLocation(tablePath == null ? null : tablePath.toString())
                 .setProperties(stmt.getProperties())
@@ -255,10 +256,9 @@ public boolean createTable(CreateTableStmt stmt) throws DdlException {
     }
 
     public boolean createTableLike(CreateTableLikeStmt stmt) throws DdlException {
-        String existedDbName = stmt.getExistedDbName();
-        String existedTableName = stmt.getExistedTableName();
-        Table likeTable = getTable(existedDbName, existedTableName);
-        return createTable(stmt.getCreateTableStmt(), likeTable.getPartitionColumns());
+        // The analyzer put the partition columns of the source table aside, or a user-written PARTITION BY on the
+        // CREATE TABLE it built; the former is passed directly, as `createTable` takes it.
+        return createTable(stmt.getCreateTableStmt(), stmt.getInheritedPartitionColumns());
     }
 
     public void dropTable(String dbName, String tableName) {
```

**File**: `fe/fe-core/src/main/java/com/starrocks/connector/iceberg/IcebergManifestConjuncts.java` (modified, +11/-10)
```diff
@@ -30,7 +30,6 @@
 import org.apache.iceberg.expressions.Evaluator;
 import org.apache.iceberg.expressions.Expression;
 import org.apache.iceberg.expressions.ManifestEvaluator;
-import org.apache.iceberg.expressions.Projections;
 import org.apache.iceberg.types.Conversions;
 import org.apache.iceberg.types.Type;
 import org.apache.iceberg.types.Types;
@@ -199,9 +198,11 @@ Truth truth(ManifestFile manifest, int conjunct) {
             return truth(stringDate, spec.partitionType().fields().get(position).type(), summary);
         }
         Types.StructType partitionType = spec.partitionType();
-        Evaluator evaluator = new Evaluator(partitionType, Projections.inclusive(spec, false).project(expression),
-                false);
-        int size = partitionType.fields().size();
+        // The identity value is the column's value: evaluate the conjunct on the column alone. A projection onto
+        // the whole spec would also test the other fields of the column (a bucket, a truncate), which the one-value
+        // row leaves NULL, and drop a manifest that keeps every row.
+        Types.NestedField source = schema.caseInsensitiveFindField(columns.get(conjunct));
+        Evaluator evaluator = new Evaluator(Types.StructType.of(source), expression, false);
         boolean nullKept = keepsNull.get(conjunct);
         ByteBuffer lower = summary.lowerBound();
         ByteBuffer upper = summary.upperBound();
@@ -213,15 +214,15 @@ Truth truth(ManifestFile manifest, int conjunct) {
             return Truth.UNKNOWN;
         }
         Type type = partitionType.fields().get(position).type();
-        boolean lowerKept = evaluator.eval(row(size, position, Conversions.fromByteBuffer(type, lower)));
+        boolean lowerKept = evaluator.eval(row(Conversions.fromByteBuffer(type, lower)));
         if (lower.equals(upper)) {
             // one value, and maybe NULLs
             if (containsNull && lowerKept != nullKept) {
                 return Truth.UNKNOWN;
             }
             return lowerKept ? Truth.TRUE : Truth.FALSE;
         }
-        boolean upperKept = evaluator.eval(row(size, position, Conversions.fromByteBuffer(type, upper)));
+        boolean upperKept = evaluator.eval(row(Conversions.fromByteBuffer(type, upper)));
         if (convex.get(conjunct) && lowerKept && upperKept && (!containsNull || nullKept)) {
             return Truth.TRUE;
         }
@@ -269,17 +270,17 @@ private int identityPosition(PartitionSpec spec, String column) {
         return -1;
     }
 
-    // A partition tuple holding `value` at `position` only.
-    private static StructLike row(int size, int position, Object value) {
+    // A one-field row holding the column's value.
+    private static StructLike row(Object value) {
         return new StructLike() {
             @Override
             public int size() {
-                return size;
+                return 1;
             }
 
             @Override
             public <T> T get(int pos, Class<T> javaClass) {
-                return pos == position && value != null ? javaClass.cast(value) : null;
+                return value != null ? javaClass.cast(value) : null;
             }
 
             @Override
```

**File**: `fe/fe-core/src/main/java/com/starrocks/sql/analyzer/CreateTableLikeAnalyzer.java` (modified, +8/-0)
```diff
@@ -16,6 +16,7 @@
 
 import com.google.common.collect.Lists;
 import com.starrocks.catalog.Column;
+import com.starrocks.catalog.HiveTable;
 import com.starrocks.catalog.OlapTable;
 import com.starrocks.catalog.Table;
 import com.starrocks.catalog.TableName;
@@ -92,6 +93,13 @@ public static void analyze(CreateTableLikeStmt stmt, ConnectContext context) {
             }
             if (stmt.getPartitionDesc() != null) {
                 parsedCreateTableStmt.setPartitionDesc(stmt.getPartitionDesc());
+            } else if (table instanceof HiveTable hiveTable && !hiveTable.getPartitionColumnNames().isEmpty()) {
+                // The DDL of a Hive table carries no PARTITION BY: take the partition columns of the source table
+                // resolved here, in its own catalog, not by its name in the catalog of the new table. Keep them
+                // outside the parsed DDL: they are cloned metadata, not a user-written PARTITION BY, and need not
+                // pass the clause's checks (Hive allows decimal or floating partition keys, legacy tables can order
+                // their columns differently).
+                stmt.setInheritedPartitionColumns(hiveTable.getPartitionColumns());
             }
 
             com.starrocks.sql.analyzer.Analyzer.analyze(parsedCreateTableStmt, context);
```

**File**: `fe/fe-core/src/main/java/com/starrocks/sql/analyzer/PlannerMetaLocker.java` (modified, +69/-2)
```diff
@@ -37,6 +37,9 @@
 import com.starrocks.sql.ast.DeleteStmt;
 import com.starrocks.sql.ast.InsertStmt;
 import com.starrocks.sql.ast.MergeIntoStmt;
+import com.starrocks.sql.ast.MergeWhenClause;
+import com.starrocks.sql.ast.MergeWhenMatchedUpdateClause;
+import com.starrocks.sql.ast.MergeWhenNotMatchedInsertClause;
 import com.starrocks.sql.ast.ParseNode;
 import com.starrocks.sql.ast.QueryRelation;
 import com.starrocks.sql.ast.QueryStatement;
@@ -124,6 +127,10 @@ public class PlannerMetaLocker implements AutoCloseable {
     private record WalkedView(TableName name, View view, String inlineViewDef, long sqlMode) {
     }
 
+    /** A dict_mapping dictionary table, as it resolved for the lock set. */
+    private record WalkedDict(TableName name, Table table) {
+    }
+
     /** A [_SYNC_MV_] relation, with the ids of the tables its index name resolved to for the lock set. */
     private record WalkedSyncMV(TableName indexName, Set<Long> baseTableIds) {
     }
@@ -132,6 +139,7 @@ private record WalkedSyncMV(TableName indexName, Set<Long> baseTableIds) {
     private final ConnectContext session;
     private final List<WalkedView> walkedViews;
     private final List<WalkedSyncMV> walkedSyncMVs;
+    private final List<WalkedDict> walkedDicts;
     private boolean walkedViewsChecked = false;
     // Whether the statement reads an external table a policy may apply to; see mayReachExternalTablePolicy.
     private boolean mayReachExternalTablePolicy = false;
@@ -146,6 +154,7 @@ public PlannerMetaLocker(ConnectContext session, StatementBase statementBase) {
         this.session = session;
         this.walkedViews = collector.walkedViews;
         this.walkedSyncMVs = collector.walkedSyncMVs;
+        this.walkedDicts = collector.walkedDicts;
         this.mayReachExternalTablePolicy = collector.mayReachExternalTablePolicy;
     }
 
@@ -165,6 +174,7 @@ private PlannerMetaLocker(UUID queryId, long acquireTimeoutMs) {
         this.session = null;
         this.walkedViews = List.of();
         this.walkedSyncMVs = List.of();
+        this.walkedDicts = List.of();
     }
 
     /**
@@ -205,6 +215,16 @@ private void checkWalkedViewsOnFirstLock() {
                         ErrorType.INTERNAL_ERROR);
             }
         }
+        // The analyzer looks a dict_mapping dictionary up by name again, under the lock: a table dropped and
+        // recreated under that name between the walk and this lock would be read without it.
+        for (WalkedDict walked : walkedDicts) {
+            Pair<Database, Table> current = resolveTable(session, walked.name());
+            if (current == null || current.second != walked.table()) {
+                unlock();
+                throw new StarRocksPlannerException(String.format("Dictionary table %s was changed while the "
+                        + "statement was being planned, please retry", walked.name()), ErrorType.INTERNAL_ERROR);
+            }
+        }
     }
 
     /**
@@ -557,6 +577,7 @@ private static class TableCollector extends AstTraverser<Void, Void> {
         private boolean inRecursiveWithClause = false;
         private final List<WalkedView> walkedViews = new ArrayList<>();
         private final List<WalkedSyncMV> walkedSyncMVs = new ArrayList<>();
+        private final List<WalkedDict> walkedDicts = new ArrayList<>();
         // Whether the relations being walked get a policy injected by the analyzer, besides the ones the statement
         // flags itself: everything in the body of a view so flagged (see QueryAnalyzer#inheritPolicyRewriteFlag).
         private boolean inBodyRewrittenByPolicy = false;
@@ -581,6 +602,7 @@ public Void visitInsertStatement(InsertStmt node, Void context) {
             TableName tableName = TableName.fromTableRef(tableRef);
             Pair<Database, Table> dbAndTable = resolveTable(session, tableName);
             put(dbAndTable);
+            visitGeneratedColumns(dbAndTable);
             return super.visitInsertStatement(node, context);
         }
 
@@ -590,6 +612,7 @@ public Void visitUpdateStatement(UpdateStmt node, Void context) {
             TableName tableName = TableName.fromTableRef(tableRef);
             Pair<Database, Table> dbAndTable = resolveTable(session, tableName);
             put(dbAndTable);
+            visitGeneratedColumns(dbAndTable);
             // Same reason as the MERGE INTO override below: this runs before Analyzer.analyze, so
             // getQueryStatement() is null and super's traversal reaches nothing. Until the analyzer folds
             // them into one query, the tables an UPDATE reads live in the raw FROM clause, the CTEs, the
@@ -607,6 +630,7 @@ public Void visitDeleteStatement(DeleteStmt node, Void context) {
             TableName tableName = TableName.fromTableRef(tableRef);
             Pair<Database, Table> dbAndTable = resolveTable(session, tableName);
             put(dbAndTable);
+            visitGeneratedColumns(dbAndTable);
             // See the UPDATE ove
```

**File**: `fe/fe-core/src/main/java/com/starrocks/sql/ast/CreateTableLikeStmt.java` (modified, +13/-0)
```diff
@@ -15,8 +15,10 @@
 
 package com.starrocks.sql.ast;
 
+import com.starrocks.catalog.Column;
 import com.starrocks.sql.parser.NodePosition;
 
+import java.util.List;
 import java.util.Map;
 
 public class CreateTableLikeStmt extends DdlStmt {
@@ -29,6 +31,9 @@ public class CreateTableLikeStmt extends DdlStmt {
     private final Map<String, String> properties;
 
     private CreateTableStmt createTableStmt;
+    // The source table's partition columns, when the statement names no PARTITION BY: kept apart from the parsed
+    // DDL so cloning an existing table's partition layout skips the validation of a user-written clause.
+    private List<Column> inheritedPartitionColumns = List.of();
 
     public CreateTableLikeStmt(boolean ifNotExists, TableRef tableRef,
                                TableRef existedTableRef,
@@ -97,6 +102,14 @@ public void setCreateTableStmt(CreateTableStmt createTableStmt) {
         this.createTableStmt = createTableStmt;
     }
 
+    public List<Column> getInheritedPartitionColumns() {
+        return inheritedPartitionColumns;
+    }
+
+    public void setInheritedPartitionColumns(List<Column> inheritedPartitionColumns) {
+        this.inheritedPartitionColumns = inheritedPartitionColumns;
+    }
+
     public PartitionDesc getPartitionDesc() {
         return partitionDesc;
     }
```

**File**: `fe/fe-core/src/main/java/com/starrocks/statistic/columns/PredicateColumnsMgr.java` (modified, +45/-0)
```diff
@@ -30,6 +30,7 @@
 import com.starrocks.sql.optimizer.OptExpression;
 import com.starrocks.sql.optimizer.Utils;
 import com.starrocks.sql.optimizer.base.ColumnRefFactory;
+import com.starrocks.sql.optimizer.operator.logical.LogicalProjectOperator;
 import com.starrocks.sql.optimizer.operator.scalar.BinaryPredicateOperator;
 import com.starrocks.sql.optimizer.operator.scalar.CallOperator;
 import com.starrocks.sql.optimizer.operator.scalar.ColumnRefOperator;
@@ -70,6 +71,9 @@ public class PredicateColumnsMgr {
             .maximumSize(10000)
             .<String, List<ExternalColumnUsage>>build();
 
+    // how many projections a column ref is followed through to the subfield path it stands for
+    private static final int MAX_PROJECTED_SUBFIELD_DEPTH = 4;
+
     public static PredicateColumnsMgr getInstance() {
         return INSTANCE;
     }
@@ -154,6 +158,11 @@ private void addOrUpdateColumnUsage(List<ColumnRefOperator> refs, ColumnRefFacto
     // name a path.
     private void addOrUpdateSubfieldUsage(ScalarOperator expr, ColumnRefFactory factory, ColumnUsage.UseCase useCase,
                                           OptExpression optExpr) {
+        addOrUpdateSubfieldUsage(expr, factory, useCase, optExpr, 0);
+    }
+
+    private void addOrUpdateSubfieldUsage(ScalarOperator expr, ColumnRefFactory factory, ColumnUsage.UseCase useCase,
+                                          OptExpression optExpr, int depth) {
         if (!Config.enable_external_predicate_columns_collection
                 || !Config.enable_external_subfield_statistics_auto_collection) {
             return;
@@ -173,6 +182,42 @@ private void addOrUpdateSubfieldUsage(ScalarOperator expr, ColumnRefFactory fact
                 LOG.warn("failed to resolve subfield {} from expr {}", subfield, optExpr);
             }
         }
+        if (depth >= MAX_PROJECTED_SUBFIELD_DEPTH) {
+            return;
+        }
+        // A rewrite can move the path into a projection below and leave a column ref in its place (a join's
+        // `ON s.a = t.b` becomes `ON x = t.b` over a Project `x: s.a`): follow the ref to the path it stands for.
+        for (ColumnRefOperator ref : Utils.collect(expr, ColumnRefOperator.class)) {
+            ScalarOperator projected = projectedExpression(ref, optExpr);
+            if (projected != null && !Utils.collect(projected, SubfieldOperator.class).isEmpty()) {
+                addOrUpdateSubfieldUsage(projected, factory, useCase, optExpr, depth + 1);
+            }
+        }
+    }
+
+    // The expression a projection under `optExpr` (a Project, or an operator's projection) computes `ref` with; null
+    // when `ref` is not computed by one, or is just renamed.
+    private static ScalarOperator projectedExpression(ColumnRefOperator ref, OptExpression optExpr) {
+        if (optExpr == null) {
+            return null;
+        }
+        Map<ColumnRefOperator, ScalarOperator> map = null;
+        if (optExpr.getOp() instanceof LogicalProjectOperator project) {
+            map = project.getColumnRefMap();
+        } else if (optExpr.getOp().getProjection() != null) {
+            map = optExpr.getOp().getProjection().getColumnRefMap();
+        }
+        ScalarOperator impl = map == null ? null : map.get(ref);
+        if (impl != null && !impl.equals(ref)) {
+            return impl;
+        }
+        for (OptExpression child : optExpr.getInputs()) {
+            ScalarOperator found = projectedExpression(ref, child);
+            if (found != null) {
+                return found;
+            }
+        }
+        return null;
     }
 
     private void addOrUpdateColumnUsage(Table table, Column column, ColumnUsage.UseCase useCase) {
```

**File**: `fe/fe-core/src/test/java/com/starrocks/connector/hive/HiveMetastoreOperationsTest.java` (modified, +62/-0)
```diff
@@ -670,4 +670,66 @@ public Path getDefaultLocation(String dbName, String tableName) {
         createTableLikeStmt.setCreateTableStmt(stmt);
         Assertions.assertTrue(mockedHmsOps.createTableLike(createTableLikeStmt));
     }
+
+    @Test
+    public void testCreateTableLikeInheritedPartitionColumns() throws DdlException {
+        new MockUp<HiveUtils>() {
+            public void createDirectory(Path path, Configuration conf) {
+            }
+        };
+        List<org.apache.hadoop.hive.metastore.api.Table> created = new ArrayList<>();
+        HiveMetastoreTest.MockedHiveMetaClient capturingClient = new HiveMetastoreTest.MockedHiveMetaClient() {
+            @Override
+            public void createTable(org.apache.hadoop.hive.metastore.api.Table table) {
+                created.add(table);
+            }
+        };
+        ExecutorService capturingExecutor = Executors.newFixedThreadPool(1);
+        try {
+            CachingHiveMetastore capturingMetastore = new CachingHiveMetastore(
+                    new HiveMetastore(capturingClient, "hive_catalog", null), capturingExecutor, capturingExecutor,
+                    expireAfterWriteSec, refreshAfterWriteSec, 1000, false);
+            HiveMetastoreOperations ops = new HiveMetastoreOperations(capturingMetastore, true,
+                    new Configuration(), MetastoreType.HMS, "hive_catalog") {
+                @Override
+                public Path getDefaultLocation(String dbName, String tableName) {
+                    return new Path("mytable_location");
+                }
+            };
+
+            // The source table's partition columns arrive beside the CREATE TABLE, the statement names no
+            // PARTITION BY of its own. A legacy Hive mapping may list a partition column before a data column.
+            CreateTableStmt stmt = new CreateTableStmt(
+                    false, false,
+                    new TableRef(QualifiedName.of(Lists.newArrayList("hive_catalog", "hive_db", "hive_table_1")),
+                            null, NodePosition.ZERO),
+                    Lists.newArrayList(
+                            new ColumnDef("col1", new TypeDef(TypeFactory.createType(PrimitiveType.INT))),
+                            new ColumnDef("col2", new TypeDef(TypeFactory.createType(PrimitiveType.INT)))),
+                    "hive", null, null, null, new HashMap<>(), new HashMap<>(), "my table comment");
+            List<Column> columns = stmt.getColumnDefs().stream()
+                    .map(def -> ColumnBuilder.buildGeneratedColumn(null, def))
+                    .collect(Collectors.toList());
+            stmt.setColumns(columns);
+
+            CreateTableLikeStmt createTableLikeStmt = new CreateTableLikeStmt(
+                    false,
+                    new TableRef(QualifiedName.of(Lists.newArrayList("hive_catalog", "hive_db", "hive_table_1")),
+                            null, NodePosition.ZERO),
+                    new TableRef(QualifiedName.of(Lists.newArrayList("hive_catalog", "hive_db", "hive_table")),
+                            null, NodePosition.ZERO),
+                    null, null, new HashMap<>(), NodePosition.ZERO);
+            createTableLikeStmt.setCreateTableStmt(stmt);
+            createTableLikeStmt.setInheritedPartitionColumns(Lists.newArrayList(columns.get(0)));
+            Assertions.assertTrue(ops.createTableLike(createTableLikeStmt));
+
+            Assertions.assertEquals(1, created.size());
+            Assertions.assertEquals(1, created.get(0).getPartitionKeys().size());
+            Assertions.assertEquals("col1", created.get(0).getPartitionKeys().get(0).getName());
+            Assertions.assertEquals(1, created.get(0).getSd().getCols().size());
+            Assertions.assertEquals("col2", created.get(0).getSd().getCols().get(0).getName());
+        } finally {
+            capturingExecutor.shutdown();
+        }
+    }
 }
```

#### Recent Merged Pull Requests:
- **PR #88195** (2026-12-24): [BugFix] Estimate a column's remaining predicates within the range the scan row count applied (backport #88177) (@mergify[bot])
- **PR #88194** (2026-12-24): [BugFix] Fix the predicate column record and the re-derived statistics of external scans (backport #88182) (@mergify[bot])
- **PR #88189** (2026-12-24): [Tool] close_msg of ci-merged.yml is off (@huailiu1122)
- **PR #88188** (2026-12-24): [BugFix] Rebuild the Paimon partition summary after a rollback (backport #88170) (@mergify[bot])
- **PR #88187** (2026-12-24): [Refactor] Move the remaining connector checks of external statistics collection into table capabilities (backport #88172) (@mergify[bot])
- **PR #88186** (2026-12-24): [BugFix] Lock the dictionary tables dict_mapping reads while planning a load (backport #88171) (@mergify[bot])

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

## X. [BugFix] Lock the dictionary tables of other databases while planning a Broker L

**RULE**:
When implementing operations in `fe/fe-core/src/main/java/com/starrocks/load/Load.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in StarRocks/starrocks. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5e22f60e`: [BugFix] Lock the dictionary tables of other databases while planning a Broker Load. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `fe/fe-core/src/main/java/com/starrocks/load/Load.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
import java.util.function.Supplier;
        addExprs(exprs, columnDescs, whereExpr);
        return lockToPlan(() -> PlannerMetaLocker.forLoad(createLoadConnectContext(db.getFullName()), db, table, exprs),
                timeoutMs);
    }

    /**
     * READ-lock {@code db} as a whole, and the dictionary tables of other databases that planning a Broker Load of
     * {@code fileGroups} into {@code tables} of {@code db} reads; see
     * {@link PlannerMetaLocker#forLoadUnderDatabaseLock}.
     *
     * @return the locker holding the locks, which the caller unlocks
     */
    public static PlannerMetaLocker lockDatabaseToPlan(Database db, List<OlapTable> tables,
                                                       List<BrokerFileGroup> fileGroups) throws StarRocksException {
        List<Expr> exprs = Lists.newArrayList();
        for (BrokerFileGroup fileGroup : fileGroups) {
            addExprs(exprs, fileGroup.getColumnExprList(), fileGroup.getWhereExpr());
        }
        return lockToPlan(() -> PlannerMetaLocker.forLoadUnderDatabaseLock(
                createLoadConnectContext(db.getFullName()), db, tables, exprs), -1);
    }

    private static void addExprs(List<Expr>
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
            PlannerMetaLocker locker =
                    PlannerMetaLocker.forLoad(createLoadConnectContext(db.getFullName()), db, table, exprs);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5e22f60e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
