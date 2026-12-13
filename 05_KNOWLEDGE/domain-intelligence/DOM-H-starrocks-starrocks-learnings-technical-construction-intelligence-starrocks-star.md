# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: starrocks-starrocks-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "starrocks-starrocks-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T06:35:56.988Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-starrocks-starrocks-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [starrocks-starrocks-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T06:35:56.988Z`  
> **Learning ID**: `LEARN-EVO-starrocks-starrocks-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from starrocks-starrocks-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/starrocks-starrocks-learnings.md`  
> **Source**: github ([https://github.com/StarRocks/starrocks](https://github.com/StarRocks/starrocks))  
> **Source Version**: `68ec08ce`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T06:35:47.290Z  
> **Learning ID**: `learn-github-starrocks-starrocks`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): StarRocks/starrocks

> **Canonical Artifact**: `07_PROJECT_LEARNING/starrocks-starrocks-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/StarRocks/starrocks](https://github.com/StarRocks/starrocks))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-13T06:35:47.284Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `StarRocks/starrocks`
- **Description**: The world's fastest open query engine for sub-second analytics both on and off the data lakehouse. With the flexibility to support nearly any scenario, StarRocks provides best-in-class performance for multi-dimensional analytics, real-time analytics, and ad-hoc queries. A Linux Foundation project.
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 12346 stars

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

### Incident Patch 1: `9d76568b` (2026-12-13)
**Commit Message**: [BugFix] Stage the IVM change window under the MV write lock (#86651)

Signed-off-by: Youngwb <[REDACTED_EMAIL]>
Co-authored-by: Youngwb <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `fe/fe-core/src/main/java/com/starrocks/load/loadv2/IVMInsertLoadTxnCallback.java` (modified, +5/-4)
```diff
@@ -83,11 +83,12 @@ public void beforeCommitted(TransactionState txnState) throws TransactionExcepti
         }
         this.capturedOwner = asyncRefreshContext.getTempTvrOwnerStartTaskRunId();
         // The window is read back from the MV at commit time. If another run has put its own there, that window ends
-        // past what this insert read, and committing it would skip the changes in between for good.
-        if (!Strings.isNullOrEmpty(stagingOwner) && capturedOwner != null && !capturedOwner.equals(stagingOwner)) {
+        // past what this insert read, and committing it would skip the changes in between for good. If none is there,
+        // committing would apply the window without recording it, and the next refresh would read it again.
+        if (!Strings.isNullOrEmpty(stagingOwner) && !stagingOwner.equals(capturedOwner)) {
             throw new TransactionException(String.format("Materialized view %s cannot commit its incremental refresh: "
-                    + "task run %s replaced the change window that task run %s staged",
-                    mv.getName(), capturedOwner, stagingOwner));
+                    + "the change window that task run %s staged is %s", mv.getName(), stagingOwner,
+                    capturedOwner == null ? "gone" : "replaced by task run " + capturedOwner));
         }
 
         // apply the delta into baseTableInfoTvrDeltaMap
```

**File**: `fe/fe-core/src/main/java/com/starrocks/scheduler/mv/MVRefreshPinState.java` (modified, +37/-7)
```diff
@@ -17,10 +17,16 @@
 import com.starrocks.catalog.BaseTableInfo;
 import com.starrocks.catalog.MaterializedView;
 import com.starrocks.catalog.Table;
+import com.starrocks.common.Config;
 import com.starrocks.common.tvr.TvrVersionRange;
+import com.starrocks.common.util.concurrent.lock.LockTimeoutException;
+import com.starrocks.common.util.concurrent.lock.LockType;
+import com.starrocks.common.util.concurrent.lock.Locker;
 import com.starrocks.server.GlobalStateMgr;
 
 import java.util.Map;
+import java.util.concurrent.TimeUnit;
+import java.util.function.Consumer;
 
 /**
  * Where a refresh run plans against: the base-table snapshot it pins its scan to. A refresh keeps it on the
@@ -49,9 +55,32 @@ public boolean isPinnedBy(String startTaskRunId) {
     /** The frozen version range of each base table; empty when nothing is frozen. */
     public abstract Map<BaseTableInfo, TvrVersionRange> getFrozenTvrMap();
 
-    public abstract void freeze(String startTaskRunId, Map<BaseTableInfo, TvrVersionRange> frozen);
-
-    public abstract void clear();
+    public abstract void freeze(String startTaskRunId, Map<BaseTableInfo, TvrVersionRange> frozen)
+            throws LockTimeoutException;
+
+    public abstract void clear() throws LockTimeoutException;
+
+    /**
+     * Updates the temp TVR state of {@code mv}'s live refresh scheme under the MV write lock. Every writer that
+     * replaces the scheme copies it and publishes the copy under that lock, so an update made outside it can land
+     * between the copy and the publish and be lost.
+     */
+    public static void updateTempTvrState(MaterializedView mv,
+                                          Consumer<MaterializedView.AsyncRefreshContext> update)
+            throws LockTimeoutException {
+        Locker locker = new Locker();
+        if (!locker.tryLockTableWithIntensiveDbLock(mv.getDbId(), mv.getId(), LockType.WRITE,
+                Config.mv_refresh_try_lock_timeout_ms, TimeUnit.MILLISECONDS)) {
+            throw new LockTimeoutException(String.format("Materialized view %s refresh failed: failed to acquire "
+                    + "its write lock within %d ms to update its staged change window", mv.getName(),
+                    Config.mv_refresh_try_lock_timeout_ms));
+        }
+        try {
+            update.accept(mv.getRefreshScheme().getAsyncRefreshContext());
+        } finally {
+            locker.unLockTableWithIntensiveDbLock(mv.getDbId(), mv.getId(), LockType.WRITE);
+        }
+    }
 
     /** The snapshot of {@code table} to read. */
     public abstract TvrVersionRange acquireSnapshot(BaseTableInfo baseTableInfo, Table table);
@@ -78,13 +107,14 @@ public Map<BaseTableInfo, TvrVersionRange> getFrozenTvrMap() {
         }
 
         @Override
-        public void freeze(String startTaskRunId, Map<BaseTableInfo, TvrVersionRange> frozen) {
-            refreshContext().replaceTempBaseTableInfoTvrDeltaMap(startTaskRunId, frozen);
+        public void freeze(String startTaskRunId, Map<BaseTableInfo, TvrVersionRange> frozen)
+                throws LockTimeoutException {
+            updateTempTvrState(mv, context -> context.replaceTempBaseTableInfoTvrDeltaMap(startTaskRunId, frozen));
         }
 
         @Override
-        public void clear() {
-            refreshContext().clearTempBaseTableInfoTvrDeltaState();
+        public void clear() throws LockTimeoutException {
+            updateTempTvrState(mv, MaterializedView.AsyncRefreshContext::clearTempBaseTableInfoTvrDeltaState);
         }
 
         @Override
```

**File**: `fe/fe-core/src/main/java/com/starrocks/scheduler/mv/MVRefreshProcessor.java` (modified, +1/-1)
```diff
@@ -355,7 +355,7 @@ public boolean isPinnedMode() {
      * hydrating it here unconditionally would let a failed IVM attempt's staged delta be retried as
      * a pin.
      */
-    public void freezeSnapshotBeforePartitionAlign() {
+    public void freezeSnapshotBeforePartitionAlign() throws LockTimeoutException {
     }
 
     // Hydrate pinnedTvrMap and each PCTTableSnapshotInfo.pinnedRange from the run's frozen TVR map.
```

**File**: `fe/fe-core/src/main/java/com/starrocks/scheduler/mv/ivm/MVIVMRefreshProcessor.java` (modified, +3/-3)
```diff
@@ -53,6 +53,7 @@
 import com.starrocks.scheduler.TaskRunContext;
 import com.starrocks.scheduler.mv.BaseTableSnapshotInfo;
 import com.starrocks.scheduler.mv.MVRefreshExecutor;
+import com.starrocks.scheduler.mv.MVRefreshPinState;
 import com.starrocks.scheduler.mv.MVRefreshProcessor;
 import com.starrocks.scheduler.mv.pct.PCTPredicateBuilder;
 import com.starrocks.scheduler.persist.MVTaskRunExtraMessage;
@@ -341,10 +342,9 @@ public Constants.TaskRunState execProcessExecPlan(TaskRunContext taskRunContext,
         ctx.setTvrStagingOwner(owner);
         try {
             try (Timer ignored = Tracers.watchScope("MVRefreshMaterializedView")) {
-                MaterializedView.AsyncRefreshContext mvRefreshContext =
-                        mv.getRefreshScheme().getAsyncRefreshContext();
                 logger.info("staged tvr delta map: {}", stagedTvrDeltaMap);
-                mvRefreshContext.replaceTempBaseTableInfoTvrDeltaMap(owner, stagedTvrDeltaMap);
+                MVRefreshPinState.updateTempTvrState(mv, mvRefreshContext ->
+                        mvRefreshContext.replaceTempBaseTableInfoTvrDeltaMap(owner, stagedTvrDeltaMap));
                 executor.executePlan(execPlan, insertStmt);
             }
 
```

**File**: `fe/fe-core/src/main/java/com/starrocks/scheduler/mv/pct/MVPCTRefreshProcessor.java` (modified, +22/-10)
```diff
@@ -47,6 +47,7 @@
 import com.starrocks.scheduler.TaskRunContext;
 import com.starrocks.scheduler.mv.BaseTableSnapshotInfo;
 import com.starrocks.scheduler.mv.MVRefreshExecutor;
+import com.starrocks.scheduler.mv.MVRefreshPinState;
 import com.starrocks.scheduler.mv.MVRefreshProcessor;
 import com.starrocks.scheduler.mv.MVVersionManager;
 import com.starrocks.scheduler.persist.MVTaskRunExtraMessage;
@@ -111,9 +112,14 @@ public MVPCTRefreshProcessor(Database db, MaterializedView mv,
         super(db, mv, mvContext, mvEntity, refreshMode, MVPCTRefreshProcessor.class);
     }
 
-    private Runnable beforePartitionAlignHook;
+    @FunctionalInterface
+    public interface PartitionAlignHook {
+        void run() throws LockTimeoutException;
+    }
+
+    private PartitionAlignHook beforePartitionAlignHook;
 
-    public void setBeforePartitionAlignHook(Runnable beforePartitionAlignHook) {
+    public void setBeforePartitionAlignHook(PartitionAlignHook beforePartitionAlignHook) {
         this.beforePartitionAlignHook = beforePartitionAlignHook;
     }
 
@@ -122,8 +128,8 @@ public void setBeforePartitionAlignHook(Runnable beforePartitionAlignHook) {
      * the same frozen snapshot.
      */
     @Override
-    public void freezeSnapshotBeforePartitionAlign() {
-        final Runnable hook = this.beforePartitionAlignHook;
+    public void freezeSnapshotBeforePartitionAlign() throws LockTimeoutException {
+        final PartitionAlignHook hook = this.beforePartitionAlignHook;
         this.beforePartitionAlignHook = null;
         if (hook != null) {
             hook.run();
@@ -507,12 +513,18 @@ public void updateVersionMeta(ExecPlan execPlan,
         // Clear only if we still own it (defence-in-depth behind the early-SKIP in
         // getProcessExecPlan); otherwise a stale batch would wipe a newer job's pending state.
         if (isLastBatch) {
-            MaterializedView.AsyncRefreshContext ctxAfter = mv.getRefreshScheme().getAsyncRefreshContext();
-            if (ownsPinningState(ctxAfter, startTaskRunId)) {
-                ctxAfter.clearTempBaseTableInfoTvrDeltaState();
-            } else {
-                logger.warn("Skip clearTempBaseTableInfoTvrDeltaState: pinning owner={}, startTaskRunId={}",
-                        ctxAfter.getTempTvrOwnerStartTaskRunId(), startTaskRunId);
+            try {
+                MVRefreshPinState.updateTempTvrState(mv, ctxAfter -> {
+                    if (ownsPinningState(ctxAfter, startTaskRunId)) {
+                        ctxAfter.clearTempBaseTableInfoTvrDeltaState();
+                    } else {
+                        logger.warn("Skip clearTempBaseTableInfoTvrDeltaState: pinning owner={}, startTaskRunId={}",
+                                ctxAfter.getTempTvrOwnerStartTaskRunId(), startTaskRunId);
+                    }
+                });
+            } catch (LockTimeoutException e) {
+                // The write is committed; a slot left owned is what a run that fails after its write leaves too.
+                logger.warn("Skip clearTempBaseTableInfoTvrDeltaState: {}", e.getMessage());
             }
         }
     }
```

**File**: `fe/fe-core/src/test/java/com/starrocks/scheduler/mv/ivm/IvmExplainPinStateIsolationTest.java` (modified, +3/-2)
```diff
@@ -269,10 +269,11 @@ public void testCommitRefusesAWindowAnotherRunStaged() throws Exception {
         commitCallback(mv, "this-run").beforeCommitted(own);
         Assertions.assertNotNull(commitInfoOf(own));
 
-        // A window cleared under the run (ALTER ... ACTIVE / INACTIVE) still commits, with nothing to record.
+        // A window cleared under the run (ALTER ... ACTIVE / INACTIVE) fails the commit instead of applying it unrecorded.
         refreshContext(mv).clearTempBaseTableInfoTvrDeltaState();
         TransactionState cleared = insertTxnState();
-        commitCallback(mv, "this-run").beforeCommitted(cleared);
+        Assertions.assertThrows(TransactionException.class,
+                () -> commitCallback(mv, "this-run").beforeCommitted(cleared));
         Assertions.assertNull(commitInfoOf(cleared));
     }
 
```

**File**: `fe/fe-core/src/test/java/com/starrocks/scheduler/mv/ivm/IvmStagedWindowLockTest.java` (added, +202/-0)
```diff
@@ -0,0 +1,202 @@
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
+package com.starrocks.scheduler.mv.ivm;
+
+import com.starrocks.alter.AlterMVJobExecutor;
+import com.starrocks.catalog.BaseTableInfo;
+import com.starrocks.catalog.MaterializedView;
+import com.starrocks.common.tvr.TvrTableSnapshot;
+import com.starrocks.common.tvr.TvrVersionRange;
+import com.starrocks.common.util.concurrent.lock.LockTimeoutException;
+import com.starrocks.common.util.concurrent.lock.LockType;
+import com.starrocks.common.util.concurrent.lock.Locker;
+import com.starrocks.load.loadv2.IVMInsertLoadTxnCallback;
+import com.starrocks.qe.ConnectContext;
+import com.starrocks.scheduler.MVTaskRunProcessor;
+import com.starrocks.scheduler.mv.MVRefreshPinState;
+import com.starrocks.scheduler.persist.MVTaskRunExtraMessage;
+import com.starrocks.sql.ast.AlterMaterializedViewStmt;
+import com.starrocks.transaction.InsertTxnCommitAttachment;
+import com.starrocks.transaction.TransactionException;
+import com.starrocks.transaction.TransactionState;
+import com.starrocks.utframe.UtFrameUtils;
+import mockit.Invocation;
+import mockit.Mock;
+import mockit.MockUp;
+import org.junit.jupiter.api.Assertions;
+import org.junit.jupiter.api.Test;
+
+import java.util.Map;
+import java.util.concurrent.CountDownLatch;
+import java.util.concurrent.TimeUnit;
+import java.util.concurrent.atomic.AtomicBoolean;
+import java.util.concurrent.atomic.AtomicReference;
+
+/**
+ * An IVM refresh stages the window it reads into the live refresh scheme, and its commit reads it back from there.
+ * Other writers replace the whole scheme with a copy they took under the MV write lock; a staging landing between
+ * that copy and its publish would be dropped, and the commit would apply the window without advancing the bookmark.
+ */
+public class IvmStagedWindowLockTest extends MVIVMIcebergTestBase {
+    private static final String BASE_TABLE = "iceberg0.unpartitioned_db.t0";
+    private static final String MV_QUERY = "SELECT id, data, date FROM `iceberg0`.`unpartitioned_db`.`t0` as a;";
+    private static final String ALTER_THREAD = "alter-refresh-manual";
+
+    @Test
+    public void testStagingWaitsForAlterRefreshSchemeToPublish() throws Exception {
+        MaterializedView mv = createMaterializedViewWithRefreshMode(MV_QUERY, "incremental");
+        seedTvrBaselineAtVersionZero(mv);
+        advanceTableVersionTo(1L);
+        mockListTableDeltaTraitsPerVersion(0L, 0L);
+
+        Thread refreshThread = Thread.currentThread();
+        CountDownLatch alterCopied = new CountDownLatch(1);
+        AtomicBoolean refreshResumed = new AtomicBoolean();
+        AtomicBoolean staged = new AtomicBoolean();
+        AtomicBoolean stagedBeforeAlterPublished = new AtomicBoolean();
+        AtomicBoolean armed = new AtomicBoolean(true);
+        AtomicReference<Throwable> alterError = new AtomicReference<>();
+        AtomicReference<Thread> alterThread = new AtomicReference<>();
+
+        new MockUp<MaterializedView>() {
+            @Mock
+            public void setRefreshScheme(Invocation inv, MaterializedView.MvRefreshScheme copiedScheme)
+                    throws Exception {
+                if (ALTER_THREAD.equals(Thread.currentThread().getName())) {
+                    // The ALTER holds the MV write lock and has taken its copy. Publish once the refresh has either
+                    // staged or parked waiting for that lock.
+                    alterCopied.countDown();
+                    long deadline = System.nanoTime() + TimeUnit.SECONDS.toNanos(30);
+                    while (!staged.get() && !(refreshResumed.get() && isParked(refreshThread))) {
+                        Assertions.assertTrue(System.nanoTime() < deadline, "the refresh neither staged nor waited");
+                        Thread.sleep(10);
+                    }
+                    stagedBeforeAlterPublished.set(staged.get());
+                }
+                inv.proceed();
+            }
+        };
+        new MockUp<MaterializedView.AsyncRefreshContext>() {
+            @Mock
+            public void replaceTempBaseTableInfoTvrDeltaMap(Invocation inv, String owner,
+                                                            Map<BaseTableInfo, TvrVersionRange> tvrMap) {
+                inv.proceed();
+                staged.set(true);
+            }
+        };
+        new MockUp<ConnectContext>
```

---

### Incident Patch 2: `3ecda050` (2026-12-13)
**Commit Message**: [BugFix] Build TIME as DOUBLE when a connector sink sorts or spills, and refuse VARIANT instead of crashing (#86682)

Co-authored-by: fanglu-phoenix <[REDACTED_EMAIL]>
Co-authored-by: fanglu-phoenix <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `be/src/connector/common/partition_chunk_writer.h` (modified, +5/-1)
```diff
@@ -37,6 +37,7 @@
 namespace starrocks {
 
 class RuntimeState;
+class SlotDescriptor;
 class TupleDescriptor;
 class LoadChunkSpiller;
 class LoadSpillBlockManager;
@@ -72,6 +73,8 @@ struct SpillPartitionChunkWriterContext : PartitionChunkWriterContext {
     TupleDescriptor* tuple_desc = nullptr;
     std::shared_ptr<std::vector<std::unique_ptr<ColumnEvaluator>>> column_evaluators;
     std::shared_ptr<SortOrdering> sort_ordering;
+    // A column the merge chunk cannot hold (e.g. VARIANT); set by SpillPartitionChunkWriterFactory::init.
+    const SlotDescriptor* unmergeable_slot = nullptr;
 };
 
 class PartitionChunkWriter {
@@ -238,6 +241,7 @@ class SpillPartitionChunkWriter final : public PartitionChunkWriter {
     SchemaPtr _schema;
     std::unordered_map<int, int> _col_index_map; // result chunk index -> chunk index
     bool _spill_mode = false;
+    const SlotDescriptor* _unmergeable_slot = nullptr;
 
     static const int64_t kWaitMilliseconds;
 };
@@ -278,7 +282,7 @@ class SpillPartitionChunkWriterFactory final : public PartitionChunkWriterFactor
 
     ~SpillPartitionChunkWriterFactory() override = default;
 
-    Status init() override { return _ctx->file_writer_factory->init(); }
+    Status init() override;
 
     PartitionChunkWriterPtr create(std::string partition,
                                    std::vector<int8_t> partition_field_null_list) const override {
```

**File**: `be/src/connector/common/spill_partition_chunk_writer.cpp` (modified, +39/-2)
```diff
@@ -39,7 +39,8 @@ namespace starrocks::connector {
 namespace {
 
 FieldPtr build_field_from_type_desc(const TypeDescriptor& type_desc, std::string_view name, int32_t id, bool nullable) {
-    TypeInfoPtr type_info = get_type_info(type_desc);
+    // TIME has no storage type: build it as DOUBLE, its runtime column type; nested TIME comes through the sub-fields.
+    TypeInfoPtr type_info = type_desc.type == TYPE_TIME ? get_type_info(TYPE_DOUBLE) : get_type_info(type_desc);
     DCHECK(type_info != nullptr);
 
     if (type_desc.children.empty()) {
@@ -84,12 +85,37 @@ FieldPtr build_field_from_type_desc(const TypeDescriptor& type_desc, std::string
     return field;
 }
 
+// Whether the merge chunk can hold the type; TIME is built as DOUBLE (see build_field_from_type_desc).
+bool has_storage_type(const TypeDescriptor& type_desc) {
+    if (type_desc.is_array_type() || type_desc.is_map_type() || type_desc.is_struct_type()) {
+        return std::all_of(type_desc.children.begin(), type_desc.children.end(), has_storage_type);
+    }
+    if (type_desc.type == TYPE_TIME) {
+        return true;
+    }
+    TypeInfoPtr type_info = get_type_info(type_desc);
+    return type_info != nullptr && type_info->type() != TYPE_NONE;
+}
+
 FieldPtr build_field_from_slot_desc(const SlotDescriptor& slot) {
     return build_field_from_type_desc(slot.type(), slot.col_name(), slot.id(), slot.is_nullable());
 }
 
 } // namespace
 
+Status SpillPartitionChunkWriterFactory::init() {
+    // Once per sink: find a column the merge chunk cannot hold, so the writers neither sort nor spill it.
+    if (_ctx->tuple_desc != nullptr) {
+        for (const auto* slot : _ctx->tuple_desc->slots()) {
+            if (!has_storage_type(slot->type())) {
+                _ctx->unmergeable_slot = slot;
+                break;
+            }
+        }
+    }
+    return _ctx->file_writer_factory->init();
+}
+
 SpillPartitionChunkWriter::SpillPartitionChunkWriter(std::string partition,
                                                      std::vector<int8_t> partition_field_null_list,
                                                      const std::shared_ptr<SpillPartitionChunkWriterContext>& ctx)
@@ -110,6 +136,7 @@ SpillPartitionChunkWriter::SpillPartitionChunkWriter(std::string partition,
     CHECK(executor != nullptr) << "LoadSpillBlockMergeExecutor init failed";
     _block_merge_token = executor->create_token();
     _tuple_desc = ctx->tuple_desc;
+    _unmergeable_slot = ctx->unmergeable_slot;
     _writer_id = generate_uuid();
     _spill_mode = _sort_ordering != nullptr;
 }
@@ -127,6 +154,15 @@ SpillPartitionChunkWriter::~SpillPartitionChunkWriter() {
 }
 
 Status SpillPartitionChunkWriter::init() {
+    // A sorted write needs the merge chunk. Fail here, not in the factory: a writer is created only when its
+    // partition gets rows, so a statement that writes none (e.g. a MERGE that only deletes) still succeeds.
+    if (_sort_ordering != nullptr && _unmergeable_slot != nullptr) {
+        return Status::NotSupported(fmt::format(
+                "writing a sorted table does not support column {} of type {} yet; set connector_sink_sort_scope "
+                "to 'host' to sort the rows before the sink (by identity sort fields only), or to 'none' to write "
+                "them unsorted",
+                _unmergeable_slot->col_name(), _unmergeable_slot->type().debug_string()));
+    }
     std::string root_location = _location_provider->root_location();
     auto* services = _state->query_execution_services();
     DCHECK(services != nullptr);
@@ -169,7 +205,8 @@ Status SpillPartitionChunkWriter::flush() {
     RETURN_IF(!_file_writer, Status::OK());
     // Change to spill mode if memory is insufficent.
     if (!_spill_mode) {
-        _spill_mode = true;
+        // Spilling needs the merge chunk: without it, keep committing files to release memory.
+        _spill_mode = _unmergeable_slot == nullptr;
         return commit_file();
     }
     return _spill();
```

**File**: `be/test/connector/common/partition_chunk_writer_test.cpp` (modified, +108/-2)
```diff
@@ -20,6 +20,7 @@
 
 #include <future>
 #include <limits>
+#include <set>
 
 #include "base/concurrency/await.h"
 #include "base/testutil/assert.h"
@@ -404,7 +405,11 @@ TEST_F(PartitionChunkWriterTest, spill_writer_for_complex_types) {
     c3.type.field_names.emplace_back("c3_name");
     c3.type.field_names.emplace_back("c3_age");
 
-    parquet::Utils::SlotDesc slot_descs[] = {c1, c2, c3, {""}};
+    // ARRAY<TIME>: TIME has no storage type and is spilled as DOUBLE.
+    parquet::Utils::SlotDesc c4{"c4", TypeDescriptor::from_logical_type(LogicalType::TYPE_ARRAY)};
+    c4.type.children.push_back(TypeDescriptor(TYPE_TIME));
+
+    parquet::Utils::SlotDesc slot_descs[] = {c1, c2, c3, c4, {""}};
     TupleDescriptor* tuple_desc = parquet::Utils::create_tuple_descriptor(_runtime_state.get(), &_pool, slot_descs);
 
     // Create partition writer
@@ -524,6 +529,15 @@ TEST_F(PartitionChunkWriterTest, spill_writer_for_complex_types) {
                 nullable_column->resize(4);
             }
 
+            // Fill ARRAY<TIME>: [1.5,2.5], [], [3.5], []
+            {
+                auto* times_col = chunk->get_column_raw_ptr_by_index(3);
+                times_col->append_datum(Datum(DatumArray{Datum(1.5), Datum(2.5)}));
+                times_col->append_datum(Datum(DatumArray{}));
+                times_col->append_datum(Datum(DatumArray{Datum(3.5)}));
+                times_col->append_datum(Datum(DatumArray{}));
+            }
+
             auto st = partition_writer->write(chunk);
             EXPECT_TRUE(st.ok());
             EXPECT_GT(partition_writer->get_written_bytes(), 0);
@@ -555,6 +569,18 @@ TEST_F(PartitionChunkWriterTest, spill_writer_for_complex_types) {
         EXPECT_EQ(writer_helper->written_rows(), 0);
         // Each chunk has 4 rows, 3 chunks in total
         EXPECT_EQ(writer_helper->result_rows(), 12);
+
+        // The TIME values come back unchanged.
+        std::multiset<double> times;
+        for (const auto& result : writer_helper->result_chunks()) {
+            for (size_t i = 0; i < result->num_rows(); ++i) {
+                Datum time_array = result->get_column_by_index(3)->get(i); // get_array() refers into this Datum
+                for (const Datum& t : time_array.get_array()) {
+                    times.insert(t.get_double());
+                }
+            }
+        }
+        EXPECT_EQ(std::multiset<double>({1.5, 1.5, 1.5, 2.5, 2.5, 2.5, 3.5, 3.5, 3.5}), times);
     }
 
     std::filesystem::remove_all(fs_base_path);
@@ -1320,8 +1346,10 @@ void PartitionChunkWriterTest::test_sorted_spill_with_null(bool is_asc, bool is_
     std::filesystem::create_directories(fs_base_path + "/c1");
     DeferOp cleanup([&]() { std::filesystem::remove_all(fs_base_path); });
 
-    parquet::Utils::SlotDesc slot_descs[] = {{"c1", TYPE_VARCHAR_DESC}, {""}};
+    // c2 is TIME (no storage type, sorted and spilled as DOUBLE), derived from c1 so each row's TIME can be checked.
+    parquet::Utils::SlotDesc slot_descs[] = {{"c1", TYPE_VARCHAR_DESC}, {"c2", TypeDescriptor(TYPE_TIME)}, {""}};
     TupleDescriptor* tuple_desc = parquet::Utils::create_tuple_descriptor(_runtime_state.get(), &_pool, slot_descs);
+    auto time_of = [](const std::string& c1) { return (c1[0] == 'c' ? 3600 : 0) + (c1.back() - '0') + 0.25; };
 
     auto writer_helper = WriterHelper::instance();
     writer_helper->reset();
@@ -1351,6 +1379,7 @@ void PartitionChunkWriterTest::test_sorted_spill_with_null(bool is_asc, bool is_
                                              sort_ordering});
     auto partition_chunk_writer_factory =
             std::make_unique<SpillPartitionChunkWriterFactory>(partition_chunk_writer_ctx);
+    ASSERT_OK(partition_chunk_writer_factory->init());
     std::vector<int8_t> partition_field_null_list;
     auto partition_writer = std::dynamic_pointer_cast<SpillPartitionChunkWriter>(
             partition_chunk_writer_factory->create("c1", partition_field_null_list));
@@ -1370,6 +1399,10 @@ void PartitionChunkWriterTest::test_sorted_spill_with_null(bool is_asc, bool is_
         column->append_datum(Slice("ccc" + suffix));
         column->append_nulls(1);
         column->append_datum(Slice("aaa" + suffix));
+        auto* time_column = chunk->get_column_raw_ptr_by_index(1);
+        time_column->append_datum(Datum(time_of("ccc" + suffix)));
+        time_column->append_nulls(1);
+        time_column->append_datum(Datum(time_of("aaa" + suffix)));
 
         EXPECT_OK(partition_writer->write(chunk));
         EXPECT_OK(partition_writer->flush());
@@ -1393,6 +1426,11 @@ void PartitionChunkWriterTest::test_sorted_spill_with_null(bool is_asc, bool is_
     for (size_t i = 0; i < column->size(); ++i) {
         auto datum = column->get(i);
         actual.emplace_back(datum.is_null() ? "NULL" : datum.get_slice().to_string());
+        auto time = result_chunk->get_column_by_index(1)->get(i);
+        ASSERT_EQ(datum.is_null(), time.is_null()) << "row " << i;
+        if (!time.is_null()) 
```

---

### Incident Patch 3: `68ec08ce` (2026-12-13)
**Commit Message**: [BugFix] Skip MV rewrite for ANN queries and count OFFSET toward ANN candidates (#86696)

Signed-off-by: sevev <[REDACTED_EMAIL]>
Co-authored-by: zhangqiang <[REDACTED_EMAIL]>

**File**: `fe/fe-core/src/main/java/com/starrocks/sql/optimizer/QueryOptimizer.java` (modified, +7/-0)
```diff
@@ -365,6 +365,13 @@ private void prepareMvRewrite(ConnectContext connectContext, OptExpression logic
                     "Skip mv rewrite because the query reads a table at an explicit time-travel version");
             return;
         }
+        // MV rewrite would change the plan of an ANN search (approx_* vector function): the search needs the scanned
+        // table's vector index, which a union with an MV, or an MV without that index, does not offer.
+        if (MvUtils.containsApproxVectorFunction(logicOperatorTree)) {
+            OptimizerTraceUtil.logMVPrepare(connectContext,
+                    "Skip mv rewrite because the query runs an ANN search (approx_* vector function)");
+            return;
+        }
         // prepare related mvs if needed and initialize mv rewrite strategy
         new MvRewritePreprocessor(connectContext, columnRefFactory, context, requiredColumns)
                 .prepare(logicOperatorTree);
```

**File**: `fe/fe-core/src/main/java/com/starrocks/sql/optimizer/rule/transformation/RewriteToVectorPlanRule.java` (modified, +2/-1)
```diff
@@ -134,7 +134,8 @@ public List<OptExpression> transform(OptExpression input, OptimizerContext conte
 
         opts.setEnableUseANN(true);
         opts.setRefineDistance(doRefine);
-        opts.setLimitK(topNOp.getLimit());
+        // The TopN above still skips OFFSET rows, so each segment has to return LIMIT + OFFSET candidates.
+        opts.setLimitK(topNOp.getLimit() + Math.max(0L, topNOp.getOffset()));
         opts.setResultOrder(info.isAscending);
         opts.setDistanceColumnName("__vector_" + info.outColumnRef.getName());
         opts.setQueryVector(info.vectorQuery);
```

**File**: `fe/fe-core/src/main/java/com/starrocks/sql/optimizer/rule/transformation/materialization/MvUtils.java` (modified, +21/-0)
```diff
@@ -106,6 +106,7 @@
 import com.starrocks.sql.optimizer.operator.logical.LogicalViewScanOperator;
 import com.starrocks.sql.optimizer.operator.physical.PhysicalScanOperator;
 import com.starrocks.sql.optimizer.operator.scalar.BinaryPredicateOperator;
+import com.starrocks.sql.optimizer.operator.scalar.CallOperator;
 import com.starrocks.sql.optimizer.operator.scalar.ColumnRefOperator;
 import com.starrocks.sql.optimizer.operator.scalar.CompoundPredicateOperator;
 import com.starrocks.sql.optimizer.operator.scalar.ConstantOperator;
@@ -262,6 +263,26 @@ public static boolean containsTimeTravelScan(OptExpression root) {
         return root.getInputs().stream().anyMatch(MvUtils::containsTimeTravelScan);
     }
 
+    // Whether the plan computes an approx_* vector function, the functions an ANN search orders by.
+    public static boolean containsApproxVectorFunction(OptExpression root) {
+        Operator op = root.getOp();
+        List<ScalarOperator> exprs = new ArrayList<>();
+        if (op instanceof LogicalProjectOperator project) {
+            exprs.addAll(project.getColumnRefMap().values());
+        }
+        if (op.getProjection() != null) {
+            exprs.addAll(op.getProjection().getColumnRefMap().values());
+        }
+        return exprs.stream().anyMatch(MvUtils::isApproxVectorCall)
+                || root.getInputs().stream().anyMatch(MvUtils::containsApproxVectorFunction);
+    }
+
+    private static boolean isApproxVectorCall(ScalarOperator expr) {
+        return (expr instanceof CallOperator call
+                && FunctionSet.VECTOR_COMPUTE_FUNCTIONS.contains(call.getFnName().toLowerCase()))
+                || expr.getChildren().stream().anyMatch(MvUtils::isApproxVectorCall);
+    }
+
     public static List<MaterializedView> collectMaterializedViews(OptExpression optExpression) {
         List<MaterializedView> mvs = new ArrayList<>();
         collectMaterializedViews(optExpression, mvs);
```

**File**: `fe/fe-core/src/test/java/com/starrocks/planner/IndexTopNMvRewriteTest.java` (added, +152/-0)
```diff
@@ -0,0 +1,152 @@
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
+package com.starrocks.planner;
+
+import com.starrocks.common.FeConstants;
+import org.junit.jupiter.api.BeforeAll;
+import org.junit.jupiter.api.Test;
+
+import java.util.List;
+
+/**
+ * An ANN (approx_* vector function) query over a table that MVs cover skips MV rewrite: a union with compensation
+ * from the base table, or an MV without the same vector index, loses the ANN index. Queries without these functions
+ * still use MVs.
+ */
+public class IndexTopNMvRewriteTest extends MaterializedViewTestBase {
+
+    private static final String INDEX_DEFS =
+            "INDEX idx_vec (embedding) USING VECTOR ('index_type' = 'hnsw', 'dim' = '8', "
+                    + "'metric_type' = 'l2_distance', 'is_vector_normed' = 'false', 'M' = '16', "
+                    + "'efconstruction' = '40')";
+
+    private static final String ANN_ORDER_BY =
+            " ORDER BY approx_l2_distance(embedding, [1,1,1,1,1,1,1,1]) LIMIT 5";
+
+    @BeforeAll
+    public static void beforeClass() throws Exception {
+        MaterializedViewTestBase.beforeClass();
+        FeConstants.enablePruneEmptyOutputScan = false;
+
+        starRocksAssert.withTable("CREATE TABLE t_index_topn ("
+                + " k BIGINT NOT NULL,"
+                + " content VARCHAR(65533) NOT NULL,"
+                + " embedding ARRAY<FLOAT> NOT NULL, "
+                + INDEX_DEFS
+                + ") DUPLICATE KEY(k) DISTRIBUTED BY HASH(k) BUCKETS 1 "
+                + "PROPERTIES ('replication_num' = '1');");
+        // A partial MV (k < 20000) with the same indexes: a query over the whole table can only use it
+        // through union rewrite, while a query on k < 10000 is fully answered by it.
+        starRocksAssert.withMaterializedView("CREATE MATERIALIZED VIEW mv_index_topn "
+                + "(k, content, embedding, " + INDEX_DEFS + ") "
+                + "DISTRIBUTED BY HASH(k) BUCKETS 1 REFRESH DEFERRED MANUAL "
+                + "PROPERTIES ('replication_num' = '1') "
+                + "AS SELECT k, content, embedding FROM t_index_topn WHERE k < 20000;");
+    }
+
+    @Test
+    public void testAnnTopNSkipsMvUnionRewrite() throws Exception {
+        String plan = getVerboseExplain("SELECT k FROM t_index_topn" + ANN_ORDER_BY);
+        assertNotContains(plan, "UNION", "mv_index_topn", "VECTORINDEX: OFF");
+        assertContains(plan, "table: t_index_topn", "VECTORINDEX: ON");
+        assertContains(plan, "LimitK: 5, Order: ASC");
+    }
+
+    @Test
+    public void testPlainTopNStillUsesMvUnionRewrite() throws Exception {
+        String plan = getVerboseExplain("SELECT k FROM t_index_topn ORDER BY k LIMIT 5");
+        assertContains(plan, "UNION", "table: mv_index_topn", "table: t_index_topn");
+    }
+
+    @Test
+    public void testAnnTopNKeepsTheBaseTableWhenAnMvCoversIt() throws Exception {
+        // The MV answers k < 10000 on its own; the ANN search still runs on the base table's vector index.
+        String plan = getVerboseExplain("SELECT k FROM t_index_topn WHERE k < 10000" + ANN_ORDER_BY);
+        assertNotContains(plan, "UNION", "mv_index_topn", "VECTORINDEX: OFF");
+        assertContains(plan, "table: t_index_topn", "VECTORINDEX: ON");
+    }
+
+    @Test
+    public void testAnnTopNSkipsTextMatchRewrite() throws Exception {
+        // The subquery is the MV's own definition, which text-based rewrite would replace with the MV.
+        connectContext.getSessionVariable().setEnableMaterializedViewTextMatchRewrite(true);
+        try {
+            String plan = getVerboseExplain("SELECT k FROM (SELECT k, content, embedding FROM t_index_topn "
+                    + "WHERE k < 20000) t" + ANN_ORDER_BY);
+            assertNotContains(plan, "mv_index_topn", "VECTORINDEX: OFF");
+            assertContains(plan, "table: t_index_topn", "VECTORINDEX: ON");
+        } finally {
+            connectContext.getSessionVariable().setEnableMaterializedViewTextMatchRewrite(false);
+        }
+    }
+
+    @Test
+    public void testAnnTopNThroughSubqueryAliasSkipsMvRewrite() throws Exception {
+        // The order key is the distance a subquery outputs under another name.
+        String plan = getVerboseExplain("SELECT k FROM (SELECT k, approx_l2_distance(embedding, [1,1,1,1,1,1,1,1]) "
+                + "AS d FROM t_index_topn WHERE k < 30000) t ORDER BY d LIMIT 
```

**File**: `fe/fe-core/src/test/java/com/starrocks/planner/VectorIndexTest.java` (modified, +9/-0)
```diff
@@ -263,6 +263,15 @@ public void testMeetOrderByRequirement() throws Exception {
         }
     }
 
+    // The TopN above the ANN scan still skips the OFFSET rows, so each segment must return LIMIT + OFFSET candidates.
+    @Test
+    public void testOffsetCountsTowardAnnCandidates() throws Exception {
+        String plan = getVerboseExplain("select c1 from test_l2 "
+                + "order by approx_l2_distance([1.1,2.2,3.3,4.4,5.5], c1) limit 10 offset 5");
+        assertContains(plan, "VECTORINDEX: ON");
+        assertContains(plan, "LimitK: 15, Order: ASC");
+    }
+
     @Test
     public void testNotMeetOrderByRequirement() throws Exception {
         String sql;
```

**File**: `fe/fe-core/src/test/java/com/starrocks/sql/optimizer/rule/transformation/materialization/IndexSearchMvPartitionRewriteTest.java` (added, +61/-0)
```diff
@@ -0,0 +1,61 @@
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
+package com.starrocks.sql.optimizer.rule.transformation.materialization;
+
+import com.starrocks.sql.plan.PlanTestBase;
+import com.starrocks.thrift.TExplainLevel;
+import org.junit.jupiter.api.BeforeAll;
+import org.junit.jupiter.api.Test;
+
+/**
+ * An ANN top-k over a partitioned table whose partitioned MV is only partly refreshed. MV rewrite would answer the
+ * stale partitions from the base table through a union, which hides the scan from the vector index rewrite.
+ */
+public class IndexSearchMvPartitionRewriteTest extends MVTestBase {
+    private static final String VECTOR_INDEX = "INDEX idx_vec (embedding) USING VECTOR ('index_type' = 'hnsw', "
+            + "'dim' = '8', 'metric_type' = 'l2_distance', 'is_vector_normed' = 'false', 'M' = '16', "
+            + "'efconstruction' = '40')";
+
+    @BeforeAll
+    public static void beforeClass() throws Exception {
+        MVTestBase.beforeClass();
+        starRocksAssert.withTable("CREATE TABLE t_vec_pt (k1 INT NOT NULL, embedding ARRAY<FLOAT> NOT NULL, "
+                + VECTOR_INDEX + ") DUPLICATE KEY(k1) "
+                + "PARTITION BY RANGE(k1) (PARTITION p1 VALUES LESS THAN ('3'), "
+                + "PARTITION p2 VALUES LESS THAN ('6'), PARTITION p3 VALUES LESS THAN ('9')) "
+                + "DISTRIBUTED BY HASH(k1) BUCKETS 1 PROPERTIES ('replication_num' = '1');");
+        cluster.runSql(DB_NAME, "insert into t_vec_pt values (1, [1,1,1,1,1,1,1,1]), (4, [2,2,2,2,2,2,2,2])");
+        starRocksAssert.withMaterializedView("CREATE MATERIALIZED VIEW mv_vec_pt (k1, embedding, " + VECTOR_INDEX
+                + ") PARTITION BY (k1) DISTRIBUTED BY HASH(k1) BUCKETS 1 REFRESH DEFERRED MANUAL "
+                + "PROPERTIES ('replication_num' = '1') AS SELECT k1, embedding FROM t_vec_pt;");
+        // Only p1 is refreshed: p2 holds a row the MV does not have yet.
+        starRocksAssert.refreshMvPartition("REFRESH MATERIALIZED VIEW mv_vec_pt PARTITION START ('1') END ('3')");
+    }
+
+    @Test
+    public void testPlainTopNCompensatesStalePartitions() throws Exception {
+        // The setup really produces a compensation union: a plain top-N reads the MV and the stale base partitions.
+        String plan = getFragmentPlan("SELECT k1 FROM t_vec_pt ORDER BY k1 LIMIT 5", TExplainLevel.VERBOSE);
+        PlanTestBase.assertContains(plan, "UNION", "mv_vec_pt", "t_vec_pt");
+    }
+
+    @Test
+    public void testAnnTopNSkipsStalePartitionCompensation() throws Exception {
+        String plan = getFragmentPlan("SELECT k1 FROM t_vec_pt "
+                + "ORDER BY approx_l2_distance(embedding, [1,1,1,1,1,1,1,1]) LIMIT 5", TExplainLevel.VERBOSE);
+        PlanTestBase.assertNotContains(plan, "UNION", "mv_vec_pt", "VECTORINDEX: OFF");
+        PlanTestBase.assertContains(plan, "t_vec_pt", "VECTORINDEX: ON");
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #86823** (2026-12-13): [BugFix] Keep a restored table's related-MV set concurrent so load triggers don't drop MVs (backport #86648) (@mergify[bot])
- **PR #86822** (2026-12-13): [BugFix] Keep a restored table's related-MV set concurrent so load triggers don't drop MVs (backport #86648) (@mergify[bot])
- **PR #86807** (closed): [BugFix] Write bool properties as true or false in the Python client (@ThanhNguyxn07)
- **PR #86801** (2026-12-13): [BugFix] Resolve DEFAULT to NULL for nullable columns in INSERT VALUES (backport #86757) (@mergify[bot])
- **PR #86800** (2026-12-13): [BugFix] Print EXPLAIN LOGICAL filter predicates with ExpressionPrinter (backport #86798) (@mergify[bot])
- **PR #86798** (2026-12-12): [BugFix] Print EXPLAIN LOGICAL filter predicates with ExpressionPrinter (@trueeyu)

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

## X. [BugFix] Stage the IVM change window under the MV write lock

**RULE**:
When implementing operations in `fe/fe-core/src/main/java/com/starrocks/load/loadv2/IVMInsertLoadTxnCallback.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in StarRocks/starrocks. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9d76568b`: [BugFix] Stage the IVM change window under the MV write lock. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `fe/fe-core/src/main/java/com/starrocks/load/loadv2/IVMInsertLoadTxnCallback.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
        // past what this insert read, and committing it would skip the changes in between for good. If none is there,
        // committing would apply the window without recording it, and the next refresh would read it again.
        if (!Strings.isNullOrEmpty(stagingOwner) && !stagingOwner.equals(capturedOwner)) {
                    + "the change window that task run %s staged is %s", mv.getName(), stagingOwner,
                    capturedOwner == null ? "gone" : "replaced by task run " + capturedOwner));
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
        // past what this insert read, and committing it would skip the changes in between for good.
        if (!Strings.isNullOrEmpty(stagingOwner) && capturedOwner != null && !capturedOwner.equals(stagingOwner)) {
                    + "task run %s replaced the change window that task run %s staged",
                    mv.getName(), capturedOwner, stagingOwner));
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9d76568b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
