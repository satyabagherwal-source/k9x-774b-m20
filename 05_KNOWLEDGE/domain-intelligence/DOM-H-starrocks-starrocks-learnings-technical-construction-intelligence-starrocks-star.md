# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: starrocks-starrocks-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "starrocks-starrocks-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T16:16:30.988Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-starrocks-starrocks-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [starrocks-starrocks-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T16:16:30.988Z`  
> **Learning ID**: `LEARN-EVO-starrocks-starrocks-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from starrocks-starrocks-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/starrocks-starrocks-learnings.md`  
> **Source**: github ([https://github.com/StarRocks/starrocks](https://github.com/StarRocks/starrocks))  
> **Source Version**: `1db6fb2d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T16:16:25.076Z  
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
> **Harvest Timestamp**: 2026-11-30T16:16:25.070Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `StarRocks/starrocks`
- **Description**: The world's fastest open query engine for sub-second analytics both on and off the data lakehouse. With the flexibility to support nearly any scenario, StarRocks provides best-in-class performance for multi-dimensional analytics, real-time analytics, and ad-hoc queries. A Linux Foundation project.
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 12299 stars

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
    /// Returns the number of bytes left in the stream.
    int _bytes_left() { return _buffer_end - _buffer_pos; }

    /// Maximum byte length of a vlq encoded integer of type T.
    t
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

inline bool BitReader::GetZigZagVlqInt(int32_t* v) {
    uint32_t u;
    if (!GetVlqInt(&u)) return false;
    u = (u >> 1) ^ (~(u & 1) + 1);
    *v = static_cast<int32_t>(u);
    return true;
}

inline bool BitReader::GetVlqInt(uint64_t* v) {
    uint64_t tmp = 0;

    for (int i = 0; i < MAX_VLQ_BYTE_LEN_INT64; i++) {
        uint8_t byte = 0;
        if (PREDICT_FALSE(!GetAligned<uint8_t>(1, &byte))) {
    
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

### Incident Patch 1: `1060b369` (2026-11-30)
**Commit Message**: [BugFix] Fix IO reads stalling on the StarOSWorker shard lock (#84944)

Signed-off-by: Kevin Cai <[REDACTED_EMAIL]>
Co-authored-by: Kevin Cai <[REDACTED_EMAIL]>

**File**: `be/src/compute_env/staros/staros_worker.cpp` (modified, +115/-92)
```diff
@@ -18,6 +18,8 @@
 #include <google/protobuf/util/message_differencer.h>
 #include <starlet.h>
 
+#include <algorithm>
+
 #include "base/concurrency/await.h"
 #include "base/container/lru_cache.h"
 #include "base/crypto/sha.h"
@@ -70,9 +72,7 @@ static size_t fs_cache_capacity(int32_t filesystems) {
 }
 
 StarOSWorker::StarOSWorker(TableMetricsManager* table_metrics_mgr)
-        : _mtx(),
-          _cache_mtx(),
-          _shards(),
+        : _cache_mtx(),
           _borrowed_cache(new_lru_cache(kBorrowedShardInfoCacheCapacity)),
           _fs_cache(new_lru_cache(fs_cache_capacity(config::starlet_filesystem_instance_cache_capacity))),
           _table_metrics_mgr(table_metrics_mgr) {}
@@ -97,25 +97,42 @@ std::optional<uint64_t> StarOSWorker::get_table_id(const ShardInfo& shard) {
     return table_id;
 }
 
+void StarOSWorker::update_shard_count(int64_t delta) {
+    std::lock_guard l(_shard_count_mtx);
+    const int64_t count = _shard_count.fetch_add(delta, std::memory_order_relaxed) + delta;
+    StarOSWorkerMetrics::instance()->staros_shard_count.set_value(count);
+}
+
 absl::Status StarOSWorker::add_shard(const ShardInfo& shard) {
-    std::unique_lock l(_mtx);
-    auto it = _shards.find(shard.id);
-    if (it != _shards.end() && it->second.shard_info.path_info.has_fs_info() && shard.path_info.has_fs_info() &&
-        it->second.shard_info.path_info.fs_info().version() < shard.path_info.fs_info().version()) {
-        auto st = invalidate_fs(it->second.shard_info);
-        if (!st.ok()) {
-            return st;
-        }
+    // Copied before taking the lock, so the lock only covers the map update.
+    ShardInfoDetails details(shard);
+    absl::Status st;
+    const bool inserted = _shards.lazy_emplace_l(
+            shard.id,
+            [&](ShardInfoDetails& existing) {
+                const auto& old_info = existing.shard_info;
+                if (old_info.path_info.has_fs_info() && shard.path_info.has_fs_info() &&
+                    old_info.path_info.fs_info().version() < shard.path_info.fs_info().version()) {
+                    st = invalidate_fs(old_info);
+                    if (!st.ok()) {
+                        return;
+                    }
+                }
+                existing = std::move(details);
+            },
+            [&](const auto& construct) {
+                construct(shard.id, std::move(details));
+                update_shard_count(1);
+            });
+    if (!st.ok()) {
+        return st;
     }
-    auto ret = _shards.insert_or_assign(shard.id, ShardInfoDetails(shard));
-    StarOSWorkerMetrics::instance()->staros_shard_count.set_value(_shards.size());
-    l.unlock();
     {
         // The owner's copy supersedes any borrowed one.
         std::lock_guard bl(_borrowed_mtx);
         _borrowed_cache->erase(CacheKey(borrowed_cache_key(shard.id)));
     }
-    if (ret.second) {
+    if (inserted) {
         if (_table_metrics_mgr != nullptr) {
             if (auto table_id = get_table_id(shard); table_id.has_value()) {
                 _table_metrics_mgr->register_table(*table_id);
@@ -147,27 +164,29 @@ absl::Status StarOSWorker::invalidate_fs(const ShardInfo& info) {
 }
 
 absl::Status StarOSWorker::remove_shard(const ShardId id) {
-    std::unique_lock l(_mtx);
-    auto iter = _shards.find(id);
-    if (iter != _shards.end()) {
-        if (_table_metrics_mgr != nullptr) {
-            if (auto table_id = get_table_id(iter->second.shard_info); table_id.has_value()) {
-                _table_metrics_mgr->unregister_table(*table_id);
+    std::optional<uint64_t> table_id;
+    // The table id is read under the same lock as the erase, so it is the removed entry's.
+    if (!_shards.erase_if_locked(id, [&](const ShardInfoDetails& details) {
+            if (_table_metrics_mgr != nullptr) {
+                table_id = get_table_id(details.shard_info);
             }
-        }
-        _shards.erase(iter);
-        StarOSWorkerMetrics::instance()->staros_shard_count.set_value(_shards.size());
+            return true;
+        })) {
+        return absl::OkStatus();
+    }
+    update_shard_count(-1);
+    if (table_id.has_value()) {
+        _table_metrics_mgr->unregister_table(*table_id);
     }
     return absl::OkStatus();
 }
 
 absl::StatusOr<staros::starlet::ShardInfo> StarOSWorker::get_shard_info(ShardId id) const {
-    std::shared_lock l(_mtx);
-    auto it = _shards.find(id);
-    if (it == _shards.end()) {
+    ShardInfo info;
+    if (!_shards.if_contains(id, [&](const ShardInfoDetails& details) { info = details.shard_info; })) {
         return absl::NotFoundError(fmt::format("failed to get shardinfo {}", id));
     }
-    return it->second.shard_info;
+    return info;
 }
 
 absl::StatusOr<staros::starlet::ShardInfo> StarOSWorker::retrieve_shard_info(ShardId id) {
@@ -195,14 +214,9 @@ static bool same_storage(const staros::starlet::ShardInfo& a, const staros::star
 
 absl::StatusOr<std::string> StarOSWorker::export_shard_info(Sh
```

**File**: `be/src/compute_env/staros/staros_worker.h` (modified, +48/-4)
```diff
@@ -18,6 +18,7 @@
 
 #include <starlet.h>
 
+#include <atomic>
 #include <functional>
 #include <memory>
 #include <mutex>
@@ -31,6 +32,8 @@
 
 #include "absl/status/status.h"
 #include "absl/status/statusor.h"
+#include "base/hash/hash.h"
+#include "base/phmap/phmap.h"
 #include "base/time/time.h"
 #include "fslib/configuration.h"
 #include "fslib/file_system.h"
@@ -68,6 +71,7 @@ class StarOSWorker : public staros::starlet::Worker {
     // get shard info directly from local cache, if the shard is assigned to this worker
     absl::StatusOr<ShardInfo> get_shard_info(ShardId id) const override;
 
+    // Walk one submap at a time: a shard added or removed meanwhile may or may not be in the result.
     std::vector<ShardInfo> shards() const override;
 
     std::vector<ShardId> shard_ids() const;
@@ -113,6 +117,42 @@ class StarOSWorker : public staros::starlet::Worker {
         ShardInfoDetails(ShardInfo info) : shard_info(std::move(info)) {}
     };
 
+    // The owned shards, sized for 100K to `kMaxExpectedShards` per worker. Each of the 2^kShardMapSubmapBits
+    // submaps has its own lock, so lookups, walks and rehashes contend only within one submap.
+    // - Ids are hashed with `StdHash`: phmap here does not mix hashes, and unmixed ids crowd a few submaps.
+    // - Only the locked API is used. phmap's `erase_if` is not: it steps into the next submap unlocked.
+    // - `fs_cache_key` is read under the shared lock and changed under the unique one.
+    static constexpr size_t kMaxExpectedShards = 10'000'000;
+    static constexpr size_t kShardMapSubmapBits = 10;
+    // A submap of about 10K shards rehashes in a few ms; one of about 80K stalled lookups for over 20 ms.
+    static constexpr size_t kMaxShardsPerSubmap = 16 * 1024;
+    static_assert((kMaxExpectedShards >> kShardMapSubmapBits) <= kMaxShardsPerSubmap,
+                  "too few submaps for the expected number of shards");
+    using ShardMapBase =
+            phmap::parallel_flat_hash_map<ShardId, ShardInfoDetails, StdHash<ShardId>, phmap::EqualTo<ShardId>,
+                                          phmap::Allocator<std::pair<const ShardId, ShardInfoDetails>>,
+                                          kShardMapSubmapBits, std::shared_mutex>;
+    class ShardMap : public ShardMapBase {
+    public:
+        // Erases |id| if |pred| accepts its value; the lookup, |pred| and the erase hold one submap lock.
+        template <class Pred>
+        bool erase_if_locked(ShardId id, Pred&& pred) {
+            bool erased = false;
+            const size_t hashval = this->hash(id);
+            this->with_submap_m(ShardMapBase::subidx(hashval), [&](auto& set) {
+                auto it = set.find(id, hashval);
+                if (it != set.end() && pred(std::as_const(it->second))) {
+                    set._erase(it);
+                    erased = true;
+                }
+            });
+            return erased;
+        }
+    };
+
+    // Adds |delta| to `_shard_count` and publishes the result to `staros_shard_count`.
+    void update_shard_count(int64_t delta);
+
     // A value of `_borrowed_cache`. Never changed once inserted: a change inserts a new value.
     struct BorrowedShardInfo {
         ShardInfo shard_info;
@@ -160,6 +200,8 @@ class StarOSWorker : public staros::starlet::Worker {
     }
     std::optional<uint64_t> get_table_id(const ShardInfo& shard_info);
 
+    // From a borrowed shard info if one is kept, otherwise from starmgr.
+    absl::StatusOr<std::shared_ptr<FileSystem>> get_unowned_shard_filesystem(ShardId id, const Configuration& conf);
     absl::StatusOr<std::shared_ptr<FileSystem>> build_filesystem_on_demand(ShardId id, const Configuration& conf);
     std::optional<BorrowedShardInfo> get_borrowed_shard_info(ShardId id) const;
     std::optional<std::shared_ptr<FileSystem>> get_borrowed_shard_filesystem(ShardId id, const Configuration& conf);
@@ -190,13 +232,15 @@ class StarOSWorker : public staros::starlet::Worker {
             const std::string& key);
 
 private:
-    mutable std::shared_mutex _mtx;
+    ShardMap _shards;
+    // Owned shard count, as `_shards.size()` reads the submaps unlocked. Increased under the inserting
+    // submap's lock, so it never drops below the real count; `_shard_count_mtx` keeps the gauge in step.
+    std::atomic<int64_t> _shard_count{0};
+    std::mutex _shard_count_mtx;
     std::shared_mutex _cache_mtx;
-    std::mutex _fs_cache_key_reset_mtx; // Protects fs_cache_key reset operations
-    std::unordered_map<ShardId, ShardInfoDetails> _shards;
     // Shards this worker does not own, see `borrow_shard_info` and `retrieve_shard_info`. The cache is
     // thread-safe on its own; `_borrowed_mtx` orders the writes to it against each other and against
-    // `add_shard`. Never taken inside `_mtx`; `keep_borrowed_shard_info` takes `_mtx` inside it.
+    // `add_shard`. Never taken inside a submap lock; `keep_borrowed_shard_info` takes one inside it.
     mutable std::mu
```

**File**: `be/test/compute_env/staros/staros_worker_test.cpp` (modified, +259/-0)
```diff
@@ -28,11 +28,15 @@
 #include <shard.pb.h>
 
 #include <algorithm>
+#include <atomic>
+#include <chrono>
 #include <condition_variable>
 #include <functional>
 #include <iterator>
 #include <limits>
 #include <mutex>
+#include <random>
+#include <set>
 #include <string>
 #include <thread>
 #include <utility>
@@ -280,6 +284,38 @@ TEST_F(StarOSWorkerTest, TableMetricsPreserveTableShardReferenceCounts) {
     EXPECT_EQ(0, sink.count(google::GLOG_WARNING, "tableId"));
 }
 
+// erase_if_locked erases a shard only when it is present and the predicate accepts it, and the predicate
+// sees the entry that is erased.
+TEST_F(StarOSWorkerTest, shard_map_erase_if_locked_erases_the_entry_it_checks) {
+    StarOSWorker::ShardMap shards;
+    StarOSWorker::ShardInfo info;
+    info.id = 7;
+    info.properties.emplace("tableId", "42");
+    shards.try_emplace(info.id, info);
+
+    int calls = 0;
+    EXPECT_FALSE(shards.erase_if_locked(8, [&](const auto&) {
+        calls++;
+        return true;
+    }));
+    EXPECT_EQ(0, calls);
+    EXPECT_FALSE(shards.erase_if_locked(7, [&](const auto&) {
+        calls++;
+        return false;
+    }));
+    EXPECT_EQ(1, calls);
+    EXPECT_TRUE(shards.contains(7));
+
+    std::string table_id;
+    EXPECT_TRUE(shards.erase_if_locked(7, [&](const auto& details) {
+        table_id = details.shard_info.properties.at("tableId");
+        return true;
+    }));
+    EXPECT_EQ("42", table_id);
+    EXPECT_FALSE(shards.contains(7));
+    EXPECT_TRUE(shards.empty());
+}
+
 TEST_F(StarOSWorkerTest, test_fs_cache) {
     staros::starlet::fslib::register_builtin_filesystems();
     staros::starlet::ShardInfo shard_info;
@@ -455,6 +491,229 @@ static StarOSWorker::ShardInfo make_s3_shard_info(StarOSWorker::ShardId id, cons
     return info;
 }
 
+static std::set<StarOSWorker::ShardId> owned_shard_ids(const StarOSWorker& worker) {
+    auto ids = worker.shard_ids();
+    std::set<StarOSWorker::ShardId> id_set(ids.begin(), ids.end());
+    EXPECT_EQ(ids.size(), id_set.size()) << "a shard id is listed twice";
+    return id_set;
+}
+
+// Every id pattern a worker may own, dense, strided or near the end of the id space, stays reachable
+// through a lookup and through each walk over all the owned shards.
+TEST_F(StarOSWorkerTest, owned_shards_are_reachable_for_every_id_pattern) {
+    using ShardId = StarOSWorker::ShardId;
+    StarOSWorker worker;
+    auto& shard_count_metric = StarOSWorkerMetrics::instance()->staros_shard_count;
+    std::set<ShardId> expected;
+    for (ShardId i = 0; i < 1000; i++) {
+        expected.insert(10000 + i);
+        expected.insert((i + 1) << 7);
+        expected.insert((i + 1) << 20);
+        expected.insert(std::numeric_limits<ShardId>::max() - i);
+    }
+    for (auto id : expected) {
+        StarOSWorker::ShardInfo info;
+        info.id = id;
+        info.hash_code = static_cast<int>(id % 1000);
+        ASSERT_TRUE(worker.add_shard(info).ok());
+    }
+
+    auto expect_owned = [&](const std::set<ShardId>& ids) {
+        EXPECT_EQ(ids.size(), shard_count_metric.value());
+        for (auto id : ids) {
+            auto info = worker.get_shard_info(id);
+            ASSERT_TRUE(info.ok()) << id;
+            EXPECT_EQ(id, info->id);
+            EXPECT_EQ(static_cast<int>(id % 1000), info->hash_code);
+        }
+        EXPECT_EQ(ids, owned_shard_ids(worker));
+        std::set<ShardId> from_infos;
+        for (const auto& info : worker.shards()) {
+            from_infos.insert(info.id);
+        }
+        EXPECT_EQ(ids, from_infos);
+        auto worker_info = worker.worker_info();
+        ASSERT_TRUE(worker_info.ok());
+        EXPECT_EQ(ids, worker_info->shards);
+    };
+    expect_owned(expected);
+
+    std::set<ShardId> removed;
+    bool remove = false;
+    for (auto it = expected.begin(); it != expected.end();) {
+        remove = !remove;
+        if (remove) {
+            ASSERT_TRUE(worker.remove_shard(*it).ok());
+            removed.insert(*it);
+            it = expected.erase(it);
+        } else {
+            ++it;
+        }
+    }
+    expect_owned(expected);
+    for (auto id : removed) {
+        EXPECT_TRUE(absl::IsNotFound(worker.get_shard_info(id).status())) << id;
+    }
+}
+
+// The ids a worker owns can share a stride. Such shards must still spread over all the submaps, or
+// their lookups contend on one lock again and a submap outgrows `kMaxShardsPerSubmap` before the worker
+// reaches `kMaxExpectedShards`.
+TEST_F(StarOSWorkerTest, strided_shard_ids_spread_over_the_submaps) {
+    using ShardId = StarOSWorker::ShardId;
+    constexpr size_t kSubmaps = size_t{1} << StarOSWorker::kShardMapSubmapBits;
+    constexpr size_t kShardsPerSubmap = 64;
+    for (int shift : {0, 7, 20, 32}) {
+        StarOSWorker worker;
+        for (ShardId i = 0; i < kSubmaps * kShardsPerSubmap; i++) {
+            StarOSWorker::ShardInfo info;
+            info.id = 1 + (i << shift);
+            ASSERT_TRUE(worker.add_shard(info).ok
```

---

### Incident Patch 2: `895ab777` (2026-11-30)
**Commit Message**: [BugFix] Honor the TimeUnit in Locker try-lock methods (#84970)

Signed-off-by: trueeyu <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `fe/fe-core/src/main/java/com/starrocks/common/util/concurrent/lock/Locker.java` (modified, +16/-3)
```diff
@@ -169,13 +169,25 @@ private boolean checkExistenceInLock(Database database, long tableId, LockType l
         }
     }
 
+    /**
+     * Convert a (timeout, unit) pair into the millisecond timeout {@link LockManager#lock} expects.
+     * A positive timeout never rounds down to 0, which {@link LockManager} reads as "wait forever";
+     * 0 and negative values are passed through unchanged so their existing meaning is kept.
+     */
+    private static long toLockTimeoutMs(long timeout, TimeUnit unit) {
+        if (timeout <= 0) {
+            return timeout;
+        }
+        return Math.max(1L, unit.toMillis(timeout));
+    }
+
     /**
      * Try to acquire the database lock of the given type through {@link LockManager} within the timeout.
      */
     public boolean tryLockDatabase(Long dbId, LockType lockType, long timeout, TimeUnit unit) {
         Preconditions.checkState(dbId != null);
         try {
-            lock(dbId, lockType, timeout);
+            lock(dbId, lockType, toLockTimeoutMs(timeout, unit));
             return true;
         } catch (LockTimeoutException e) {
             return false;
@@ -288,13 +300,14 @@ public boolean tryLockTablesWithIntensiveDbLock(Long dbId, List<Long> tableList,
         boolean dbLockHeld = false;
         List<Long> ridLockedList = new ArrayList<>();
         boolean success = false;
+        long timeoutMs = toLockTimeoutMs(timeout, unit);
         try {
-            this.lock(dbId, intentionType, timeout);
+            this.lock(dbId, intentionType, timeoutMs);
             dbLockHeld = true;
 
             Collections.sort(tableListClone);
             for (Long rid : tableListClone) {
-                this.lock(rid, lockType, timeout);
+                this.lock(rid, lockType, timeoutMs);
                 ridLockedList.add(rid);
             }
             success = true;
```

**File**: `fe/fe-core/src/main/java/com/starrocks/metric/MaterializedViewMetricsEntity.java` (modified, +3/-3)
```diff
@@ -233,7 +233,7 @@ public Long getValue() {
                 MaterializedView mv = (MaterializedView) table;
                 Locker locker = new Locker();
                 if (!locker.tryLockTablesWithIntensiveDbLock(db.getId(), Lists.newArrayList(table.getId()),
-                        LockType.READ, 1, TimeUnit.SECONDS)) {
+                        LockType.READ, 1, TimeUnit.MILLISECONDS)) {
                     return 0L;
                 }
                 try {
@@ -261,7 +261,7 @@ public Long getValue() {
                 MaterializedView mv = (MaterializedView) table;
                 Locker locker = new Locker();
                 if (!locker.tryLockTablesWithIntensiveDbLock(db.getId(), Lists.newArrayList(table.getId()),
-                        LockType.READ, 1, TimeUnit.SECONDS)) {
+                        LockType.READ, 1, TimeUnit.MILLISECONDS)) {
                     return 0L;
                 }
                 try {
@@ -314,7 +314,7 @@ public Integer getValue() {
 
                 Locker locker = new Locker();
                 if (!locker.tryLockTablesWithIntensiveDbLock(db.getId(), Lists.newArrayList(table.getId()),
-                        LockType.READ, 1, TimeUnit.SECONDS)) {
+                        LockType.READ, 1, TimeUnit.MILLISECONDS)) {
                     return 0;
                 }
                 try {
```

**File**: `fe/fe-core/src/test/java/com/starrocks/common/lock/LockerTryLockTimeUnitTest.java` (added, +146/-0)
```diff
@@ -0,0 +1,146 @@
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
+package com.starrocks.common.lock;
+
+import com.google.common.collect.ImmutableList;
+import com.starrocks.common.util.concurrent.lock.LockManager;
+import com.starrocks.common.util.concurrent.lock.LockType;
+import com.starrocks.common.util.concurrent.lock.Locker;
+import com.starrocks.server.GlobalStateMgr;
+import org.junit.jupiter.api.AfterEach;
+import org.junit.jupiter.api.Assertions;
+import org.junit.jupiter.api.BeforeEach;
+import org.junit.jupiter.api.Test;
+
+import java.util.concurrent.Callable;
+import java.util.concurrent.ExecutorService;
+import java.util.concurrent.Executors;
+import java.util.concurrent.Future;
+import java.util.concurrent.TimeUnit;
+
+/**
+ * The try-lock methods of {@link Locker} take a (timeout, unit) pair. The unit used to be dropped and the
+ * timeout read as milliseconds, so {@code tryLock(..., 1, TimeUnit.SECONDS)} gave up after 1 ms and failed
+ * whenever any other thread happened to hold a conflicting lock for a moment.
+ */
+public class LockerTryLockTimeUnitTest {
+    private static final long DB_ID = 2_000_001L;
+    private static final long TABLE_ID = 2_000_002L;
+
+    private ExecutorService other;
+
+    @BeforeEach
+    public void setUp() {
+        GlobalStateMgr.getCurrentState().setLockManager(new LockManager());
+        // The lock owner is the thread, so the contender must run on another one.
+        other = Executors.newSingleThreadExecutor(r -> {
+            Thread t = new Thread(r, "locker-time-unit-contender");
+            t.setDaemon(true);
+            return t;
+        });
+    }
+
+    @AfterEach
+    public void tearDown() {
+        other.shutdownNow();
+        GlobalStateMgr.getCurrentState().setLockManager(new LockManager());
+    }
+
+    @Test
+    public void tryLockTableWaitsForTheGivenSeconds() throws Exception {
+        Locker holder = new Locker();
+        holder.lockTablesWithIntensiveDbLock(DB_ID, ImmutableList.of(TABLE_ID), LockType.READ);
+        try {
+            long start = System.nanoTime();
+            boolean locked = runOnOtherThread(() -> {
+                Locker locker = new Locker();
+                boolean ok = locker.tryLockTableWithIntensiveDbLock(DB_ID, TABLE_ID, LockType.WRITE,
+                        1, TimeUnit.SECONDS);
+                if (ok) {
+                    locker.unLockTableWithIntensiveDbLock(DB_ID, TABLE_ID, LockType.WRITE);
+                }
+                return ok;
+            });
+            long elapsedMs = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - start);
+            Assertions.assertFalse(locked, "WRITE must not be granted while READ is held");
+            Assertions.assertTrue(elapsedMs >= 900, "a 1 second try-lock gave up after " + elapsedMs + " ms");
+        } finally {
+            holder.unLockTablesWithIntensiveDbLock(DB_ID, ImmutableList.of(TABLE_ID), LockType.READ);
+        }
+    }
+
+    @Test
+    public void tryLockTableIsGrantedWhenTheHolderReleasesWithinTheTimeout() throws Exception {
+        Locker holder = new Locker();
+        holder.lockTablesWithIntensiveDbLock(DB_ID, ImmutableList.of(TABLE_ID), LockType.READ);
+        Future<Boolean> contender;
+        try {
+            contender = other.submit(() -> {
+                Locker locker = new Locker();
+                boolean ok = locker.tryLockTableWithIntensiveDbLock(DB_ID, TABLE_ID, LockType.WRITE,
+                        30, TimeUnit.SECONDS);
+                if (ok) {
+                    locker.unLockTableWithIntensiveDbLock(DB_ID, TABLE_ID, LockType.WRITE);
+                }
+                return ok;
+            });
+            // Long enough that a timeout read as 30 ms would already have expired.
+            Thread.sleep(200);
+        } finally {
+            holder.unLockTablesWithIntensiveDbLock(DB_ID, ImmutableList.of(TABLE_ID), LockType.READ);
+        }
+        Assertions.assertTrue(contender.get(30, TimeUnit.SECONDS),
+                "WRITE must be granted once READ is released inside the 30 second timeout");
+    }
+
+    @Test
+    public void tryLockDatabaseWaitsForTheGivenSeconds() throws Exception {
+        Locker holder = new Locker();
+        holder.lockDatabase(DB_ID, LockType.READ);
+        try {
+            long start = System.nanoTime();
+            boolean locked = runOnOtherThread(() -> {
+          
```

---

### Incident Patch 3: `fc61cde5` (2026-11-30)
**Commit Message**: [BugFix] Do not cache a Parquet offset index whose read failed (#84830)

Co-authored-by: stdpain <[REDACTED_EMAIL]>
Co-authored-by: Hyper-FF <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `be/src/formats/parquet/scalar_column_reader.cpp` (modified, +21/-0)
```diff
@@ -106,6 +106,10 @@ void RawColumnReader::collect_column_io_range(std::vector<SharedBufferedInputStr
 }
 
 void RawColumnReader::select_offset_index(const SparseRange<uint64_t>& range, const uint64_t rg_first_row) {
+    if (_offset_index_unusable) {
+        // Read every page through the plain reader, which follows the page headers.
+        return;
+    }
     if (_offset_index_ctx == nullptr) {
         if (!get_chunk_metadata()->__isset.offset_index_offset) {
             return;
@@ -117,6 +121,10 @@ void RawColumnReader::select_offset_index(const SparseRange<uint64_t>& range, co
     }
     size_t page_num = _offset_index_ctx->offset_index.page_locations.size();
     size_t range_size = range.size();
+    if (page_num == 0 || range_size == 0) {
+        // Nothing to map the range onto; keep reading every page through the plain reader.
+        return;
+    }
 
     size_t range_idx = 0;
     Range<uint64_t> r = range[range_idx++];
@@ -316,6 +324,19 @@ StatusOr<bool> RawColumnReader::_page_index_zone_map_filter(const std::vector<co
 
     const size_t page_num = column_index.min_values.size();
     const std::vector<bool> null_pages = column_index.null_pages;
+    // The loops below index all of these by page. A file whose ColumnIndex and OffsetIndex disagree on the
+    // page count cannot be pruned safely, so read it without page filtering. Neither index can be trusted
+    // then, so keep the OffsetIndex out of the read path too (see select_offset_index()).
+    if (offset_index->page_locations.size() != page_num) {
+        _offset_index_unusable = true;
+    }
+    if (page_num == 0 || offset_index->page_locations.size() != page_num || null_pages.size() != page_num ||
+        column_index.max_values.size() != page_num) {
+        LOG(INFO) << "Skip page index filtering, inconsistent page index: column index pages " << page_num
+                  << ", max values " << column_index.max_values.size() << ", null pages " << null_pages.size()
+                  << ", offset index pages " << offset_index->page_locations.size();
+        return false;
+    }
 
     MutableColumnPtr min_column = ColumnHelper::create_column(col_type, true);
     MutableColumnPtr max_column = ColumnHelper::create_column(col_type, true);
```

**File**: `be/src/formats/parquet/scalar_column_reader.h` (modified, +15/-8)
```diff
@@ -90,8 +90,12 @@ class RawColumnReader : public ColumnReader {
 
     StatusOr<tparquet::OffsetIndex*> get_offset_index(const uint64_t rg_first_row) override {
         if (_offset_index_ctx == nullptr) {
-            _offset_index_ctx = std::make_unique<ColumnOffsetIndexCtx>();
-            _offset_index_ctx->rg_first_row = rg_first_row;
+            // Build the context aside and publish it only after the offset index has been read and parsed.
+            // Page index filtering is optional, so callers swallow a failure here; a context published
+            // before a failed read would leave an empty OffsetIndex behind, and the next caller would index
+            // its page_locations with the page count of the ColumnIndex.
+            auto ctx = std::make_unique<ColumnOffsetIndexCtx>();
+            ctx->rg_first_row = rg_first_row;
             int64_t offset_index_offset = get_chunk_metadata()->offset_index_offset;
             uint32_t offset_index_length = get_chunk_metadata()->offset_index_length;
             std::vector<uint8_t> offset_index_data;
@@ -111,13 +115,12 @@ class RawColumnReader : public ColumnReader {
                                                 offset_index_data.data(), offset_index_length, &plaintext));
                 auto plaintext_len = static_cast<uint32_t>(plaintext.size());
                 RETURN_IF_ERROR(deserialize_thrift_msg(reinterpret_cast<const uint8_t*>(plaintext.data()),
-                                                       &plaintext_len, TProtocolType::COMPACT,
-                                                       &_offset_index_ctx->offset_index));
-                return &_offset_index_ctx->offset_index;
+                                                       &plaintext_len, TProtocolType::COMPACT, &ctx->offset_index));
+            } else {
+                RETURN_IF_ERROR(deserialize_thrift_msg(offset_index_data.data(), &offset_index_length,
+                                                       TProtocolType::COMPACT, &ctx->offset_index));
             }
-
-            RETURN_IF_ERROR(deserialize_thrift_msg(offset_index_data.data(), &offset_index_length,
-                                                   TProtocolType::COMPACT, &_offset_index_ctx->offset_index));
+            _offset_index_ctx = std::move(ctx);
         }
         return &_offset_index_ctx->offset_index;
     }
@@ -174,6 +177,10 @@ class RawColumnReader : public ColumnReader {
 
     const tparquet::ColumnChunk* _chunk_metadata = nullptr;
     std::unique_ptr<ColumnOffsetIndexCtx> _offset_index_ctx;
+    // Set when the OffsetIndex disagrees with the ColumnIndex on the page count. Either may be the broken
+    // one, so the OffsetIndex is not trusted for indexed reading either: StoredColumnReaderWithIndex stops
+    // after the pages it lists, and a truncated index would drop the remaining pages.
+    bool _offset_index_unusable = false;
 
     // LOGICAL column saved when a PHYSICAL column is swapped into the slot
     // during read_range().  Restored by _restore_physical_column() or at
```

**File**: `be/test/formats/CMakeLists.txt` (modified, +1/-0)
```diff
@@ -19,6 +19,7 @@ set(FORMAT_CORE_TEST_FILES
     parquet/geo_annotation_wire_test.cpp
     parquet/geo_metadata_test.cpp
     parquet/meta_helper_test.cpp
+    parquet/page_index_failed_read_test.cpp
     parquet/parquet_schema_test.cpp
     parquet/stored_column_reader_test.cpp
     parquet/parquet_timezone_conversion_test.cpp
```

**File**: `be/test/formats/parquet/page_index_failed_read_test.cpp` (added, +226/-0)
```diff
@@ -0,0 +1,226 @@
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
+#include <gtest/gtest.h>
+
+#include <cstring>
+#include <memory>
+#include <string>
+#include <vector>
+
+#include "base/testutil/assert.h"
+#include "common/object_pool.h"
+#include "common/util/thrift_util.h"
+#include "formats/parquet/metadata.h"
+#include "formats/parquet/scalar_column_reader.h"
+#include "formats/parquet/stored_column_reader_with_index.h"
+#include "fs/fs.h"
+#include "io/string_input_stream.h"
+#include "storage_primitive/column_predicate_factory.h"
+#include "types/type_descriptor.h"
+
+namespace starrocks::parquet {
+namespace {
+
+std::string plain_int32(int32_t v) {
+    std::string s(sizeof(v), '\0');
+    memcpy(s.data(), &v, sizeof(v));
+    return s;
+}
+
+template <typename T>
+std::string serialize_compact(T* obj) {
+    ThriftSerializer serializer(true, 64);
+    std::vector<uint8_t> bytes;
+    EXPECT_TRUE(serializer.serialize(obj, &bytes).ok());
+    return {bytes.begin(), bytes.end()};
+}
+
+// Two pages: [1, 1] for rows [0, 50) and [10, 10] for rows [50, 100).
+tparquet::ColumnIndex two_page_column_index() {
+    tparquet::ColumnIndex index;
+    index.__set_null_pages({false, false});
+    index.__set_min_values({plain_int32(1), plain_int32(10)});
+    index.__set_max_values({plain_int32(1), plain_int32(10)});
+    index.__set_boundary_order(tparquet::BoundaryOrder::UNORDERED);
+    index.__set_null_counts({0, 0});
+    return index;
+}
+
+tparquet::OffsetIndex offset_index_of(const std::vector<int64_t>& first_rows) {
+    tparquet::OffsetIndex index;
+    std::vector<tparquet::PageLocation> locations;
+    for (size_t i = 0; i < first_rows.size(); i++) {
+        tparquet::PageLocation location;
+        location.__set_offset(4 + 100 * i);
+        location.__set_compressed_page_size(100);
+        location.__set_first_row_index(first_rows[i]);
+        locations.push_back(location);
+    }
+    index.__set_page_locations(locations);
+    return index;
+}
+
+class PageIndexFailedReadTest : public ::testing::Test {
+protected:
+    void SetUp() override {
+        tparquet::SchemaElement root;
+        root.__set_name("root");
+        root.__set_num_children(1);
+        tparquet::SchemaElement col;
+        col.__set_name("c");
+        col.__set_type(tparquet::Type::INT32);
+        col.__set_repetition_type(tparquet::FieldRepetitionType::OPTIONAL);
+        tparquet::FileMetaData thrift;
+        thrift.__set_schema({root, col});
+        ASSERT_TRUE(_metadata.init(thrift, true).ok());
+        _field = _metadata.schema().get_stored_column_by_field_idx(0);
+        ASSERT_NE(nullptr, _field);
+
+        tparquet::ColumnMetaData column;
+        column.__set_type(tparquet::Type::INT32);
+        column.__set_num_values(100);
+        column.__set_data_page_offset(4);
+        _chunk.__set_meta_data(column);
+
+        _predicate = _pool.add(new_column_eq_predicate_from_datum(get_type_info(TYPE_INT), 1, Datum(int32_t(10))));
+        ASSERT_NE(nullptr, _predicate);
+    }
+
+    // Lays out the ColumnIndex at offset 0 and the OffsetIndex right after it. With `offset_index` null the
+    // OffsetIndex points past the end of the file, so reading it fails.
+    void build_file(tparquet::OffsetIndex* offset_index) {
+        auto column_index = two_page_column_index();
+        std::string bytes = serialize_compact(&column_index);
+        _chunk.__set_column_index_offset(0);
+        _chunk.__set_column_index_length(static_cast<int32_t>(bytes.size()));
+        if (offset_index != nullptr) {
+            std::string offset_bytes = serialize_compact(offset_index);
+            _chunk.__set_offset_index_offset(static_cast<int64_t>(bytes.size()));
+            _chunk.__set_offset_index_length(static_cast<int32_t>(offset_bytes.size()));
+            bytes += offset_bytes;
+        } else {
+            _chunk.__set_offset_index_offset(static_cast<int64_t>(bytes.size()) + 4096);
+            _chunk.__set_offset_index_length(64);
+        }
+        _file = std::make_unique<RandomAccessFile>(std::make_shared<io::StringInputStream>(std::move(bytes)),
+                                                   "page-index.parquet");
+        _opts.file = _file.get();
+        _opts.file_meta_data = &_metadata;
+    }
+
+    StatusOr<bool> filter(ScalarColumnReader* reader, SparseRange<uint64_t>* ranges) {
+        return reader->page_index_
```

#### Recent Merged Pull Requests:
- **PR #85009** (2026-11-30): [Enhancement] Parse datetime strings in the FE the way the BE casts them (backport #84994) (@mergify[bot])
- **PR #85008** (2026-11-30): [BugFix] Do not answer Iceberg MIN/MAX from file stats when the filter is on a partition transform source column (backport #84993) (@mergify[bot])
- **PR #85007** (2026-11-30): [BugFix] Do not answer Iceberg MIN/MAX from file stats when the filter is on a partition transform source column (backport #84993) (@mergify[bot])
- **PR #85006** (2026-11-30): [BugFix] Do not answer Iceberg MIN/MAX from file stats when the filter is on a partition transform source column (backport #84993) (@mergify[bot])
- **PR #84998** (2026-11-30): [BugFix] Fix IO reads stalling on the StarOSWorker shard lock (backport #84944) (@mergify[bot])
- **PR #84997** (2026-11-30): [BugFix] Fix IO reads stalling on the StarOSWorker shard lock (backport #84944) (@mergify[bot])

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

## X. [BugFix] Fix IO reads stalling on the StarOSWorker shard lock

**RULE**:
When implementing operations in `be/src/compute_env/staros/staros_worker.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in StarRocks/starrocks. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1060b369`: [BugFix] Fix IO reads stalling on the StarOSWorker shard lock. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `be/src/compute_env/staros/staros_worker.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
#include <algorithm>

        : _cache_mtx(),
void StarOSWorker::update_shard_count(int64_t delta) {
    std::lock_guard l(_shard_count_mtx);
    const int64_t count = _shard_count.fetch_add(delta, std::memory_order_relaxed) + delta;
    StarOSWorkerMetrics::instance()->staros_shard_count.set_value(count);
}

    // Copied before taking the lock, so the lock only covers the map update.
    ShardInfoDetails details(shard);
    absl::Status st;
    const bool inserted = _shards.lazy_emplace_l(
            shard.id,
            [&](ShardInfoDetails& existing) {
                const auto& old_info = existing.shard_info;
                if (old_info.path_info.has_fs_info() && shard.path_info.has_fs_info() &&
                    old_info.path_info.fs_info().version() < shard.path_info.fs_info().version()) {
                    st = invalidate_fs(old_info);
                    if (!st.ok()) {
                        return;
                    }
                }
                existing = std::move(details);
            },
            [&](const auto& construct) {
                construct(shard.id, std::move(details));
                update_shard_count(1);
            });
    if (!st.o
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
        : _mtx(),
          _cache_mtx(),
          _shards(),
    std::unique_lock l(_mtx);
    auto it = _shards.find(shard.id);
    if (it != _shards.end() && it->second.shard_info.path_info.has_fs_info() && shard.path_info.has_fs_info() &&
        it->second.shard_info.path_info.fs_info().version() < shard.path_info.fs_info().version()) {
        auto st = invalidate_fs(it->second.shard_info);
        if (!st.ok()) {
            return st;
        }
    auto ret = _shards.insert_or_assign(shard.id, ShardInfoDetails(shard));
    StarOSWorkerMetrics::instance()->staros_shard_count.set_value(_shards.size());
    l.unlock();
    if (ret.second) {
    std::unique_lock l(_mtx);
    auto iter = _shards.find(id);
    if (iter != _shards.end()) {
        if (_table_metrics_mgr != nullptr) {
            if (auto table_id = get_table_id(iter->second.shard_info); table_id.has_value()) {
                _table_metrics_mgr->unregister_table(*table_id);
        }
        _shards.erase(iter);
        StarOSWorkerMetrics::instance()->staros_shard_count.set_value(_shards.size());
    std::shared_lock l(_mtx);
    auto it = _shards.find(id);
    if (it == _shards.end()) {
    return it->second.sh
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1060b369` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
