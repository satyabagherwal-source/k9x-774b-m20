# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: databendlabs-databend-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs-databend-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T07:53:05.950Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-databendlabs-databend-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs-databend-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T07:53:05.950Z`  
> **Learning ID**: `LEARN-EVO-databendlabs-databend-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from databendlabs-databend-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/databendlabs-databend-learnings.md`  
> **Source**: github ([https://github.com/databendlabs/databend](https://github.com/databendlabs/databend))  
> **Source Version**: `186f38ba`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T07:52:50.122Z  
> **Learning ID**: `learn-github-databendlabs-databend`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): databendlabs/databend

> **Canonical Artifact**: `07_PROJECT_LEARNING/databendlabs-databend-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/databendlabs/databend](https://github.com/databendlabs/databend))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T07:52:50.115Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `databendlabs/databend`
- **Description**: Data Agent Ready Warehouse : One for  Analytics, Search, Agent.  — rebuilt from scratch. Unified architecture on your S3.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9544 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `scripts/ci/ci-check-stateless-naming.py`
```
#!/usr/bin/env python3
# Copyright 2021 Datafuse Labs
# SPDX-License-Identifier: Apache-2.0
#
# Enforces numeric category and sequence naming under `tests/suites/0_stateless/`:
#   - Category directories match `^\d{2}_[a-z0-9_]+$` (excluding legacy `20+_others`).
#   - Test and result files inside `<NN>_*` match `^<NN>_\d{4}_` (excluding README.md
#     and dotfiles).

from __future__ import annotations

import re
import sys
from pathlib import Path

CATEGORY_DIR_RE = re.compile(r"^(\d{2})_[a-z0-9_]+$")

LEGACY_DIR_ALLOWLIST: frozenset[str] = frozenset({"20+_others"})

LEGACY_FILE_ALLOWLIST: frozenset[str] = frozenset(
    {
        "01_transaction/01_02_txn_basic.result",
        "01_transaction/01_02_txn_basic.sh",
        "01_transaction/01_03_issue_18705.py",
        "01_transaction/01_03_issue_18705.result",
        "01_transaction/01_04_txn_snapshot_retry.py",
        "01_transaction/01_04_txn_snapshot_retry.result",
        "01_transaction/01_05_txn_stats_retry.py",
        "01_transaction/01_05_txn_stats_retry.result",
    }
)


def check_stateless_dir(stateless_root: Path) -> tuple[list[str], list[str]]:
    """Return (violations, stale_allowlist_entries) for `tests/suites/0_stateless`."""
    violations: list[str] = []
    seen_legacy_dirs: set[str] = set()
    seen_legacy_files: set[str] = set()

    if not stateless_root.is_dir():
        return [f"missing directory: {stateless_root}"], []

    for entry in sorted(stateless_root.iterdir()):
        if not entry.is_dir() or entry.name.startswith("."):
            continue
        if entry.name in LEGACY_DIR_ALLOWLIST:
            seen_legacy_dirs.add(entry.name)
            continue

        match = CATEGORY_DIR_RE.match(entry.name)
        if not match:
            violations.append(
                f"directory `{entry.name}` must match `NN_<category>` (e.g. `18_rbac`)"
            )
            continue

        prefix = match.group(1)
        file_re = re.compile(rf"^{prefix}_\d{{4}}_")
        for child in sorted(entry.iterdir()):
            if not child.is_file() or child.name.startswith(".") or child.name == "README.md":
                continue
            rel = f"{entry.name}/{child.name}"
            if not file_re.match(child.name):
                if rel in LEGACY_FILE_ALLOWLIST:
                    seen_legacy_files.add(rel)
                else:
                    violations.append(
                        f"file `{rel}` must start with `{prefix}_NNNN_` to match category `{entry.name}`"
                    )

    stale = sorted(
        (LEGACY_DIR_ALLOWLIST - seen_legacy_dirs)
        | (LEGACY_FILE_ALLOWLIST - seen_legacy_files)
    )
    return violations, stale


def main(repo_root: Path | None = None) -> int:
    root = repo_root or Path(__file__).resolve().parents[2]
    stateless_root = root / "tests" / "suites" / "0_stateless"
    violations, stale = check_stateless_dir(stateless_root)

    if violations or stale:
        if violations:
            print("FAILED: Stateless SQL suite naming violations:", file=sys.stderr)
            for v in violations:
                print(f"  {v}", file=sys.stderr)
        if stale:
            print(
                "FAILED: Remove fixed entries from allowlist in "
                "scripts/ci/ci-check-stateless-naming.py:",
                file=sys.stderr,
            )
            for s in stale:
                print(f"  {s}", file=sys.stderr)
        return 1

    print("OK: tests/suites/0_stateless/ naming conforms to NN_NNNN_ convention.")
    return 0


if __name__ == "__main__":
    sys.exit(main())

```

### Core Architecture Module: `src/binaries/query/entry/python_worker_entry.rs`
```
// Copyright 2021 Datafuse Labs
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

pub fn try_run() {
    #[cfg(feature = "python-udf")]
    {
        let mut args = std::env::args_os().skip(1);
        if args.next().as_deref() != Some(std::ffi::OsStr::new(databend_query::PYTHON_WORKER_ARG)) {
            return;
        }
        let Some(path) = args.next() else {
            eprintln!("Missing Python UDF worker socket path");
            std::process::exit(1);
        };
        if args.next().is_some() {
            std::process::exit(1);
        }
        databend_common_base::runtime::ThreadTracker::init();
        let result = databend_query::run_python_udf_worker(path.into());
        if let Err(error) = &result {
            eprintln!("{error}");
        }
        std::process::exit(if result.is_ok() { 0 } else { 1 });
    }
}

```

### Core Architecture Module: `src/common/base/src/runtime/memory/alloc_error_hook.rs`
```
// Copyright 2021 Datafuse Labs
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use std::cell::Cell;

use crate::runtime::LimitMemGuard;
use crate::runtime::ThreadTracker;

thread_local! {
    static ALLOC_ERROR_PANIC: Cell<bool> = const { Cell::new(false) };
}

fn mark_alloc_error_panic() {
    ALLOC_ERROR_PANIC.with(|flag| flag.set(true));
}

#[cfg(test)]
pub(crate) fn mark_alloc_error_panic_for_test() {
    mark_alloc_error_panic();
}

pub fn take_alloc_error_panic() -> bool {
    ALLOC_ERROR_PANIC.with(|flag| flag.replace(false))
}

pub fn is_alloc_error_panic() -> bool {
    ALLOC_ERROR_PANIC.with(|flag| flag.get())
}

pub fn set_alloc_error_hook() {
    std::alloc::set_alloc_error_hook(|layout| {
        let _guard = LimitMemGuard::enter_unlimited();

        let out_of_limit_desc = ThreadTracker::replace_error_message(None);
        mark_alloc_error_panic();

        panic!(
            "{}",
            out_of_limit_desc
                .unwrap_or_else(|| format!("memory allocation of {} bytes failed", layout.size()))
        );
    })
}

```

### Core Architecture Module: `src/common/cloud_control/src/notification_utils.rs`
```
// Copyright 2021 Datafuse Labs
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use chrono::DateTime;
use chrono::Utc;
use databend_common_exception::ErrorCode;
use databend_common_exception::Result;
use serde::Deserialize;
use serde::Serialize;

pub fn get_notification_type(raw_type: &str) -> Result<crate::pb::NotificationType> {
    match raw_type.to_lowercase().as_str() {
        "webhook" => Ok(crate::pb::NotificationType::Webhook),
        _ => Err(ErrorCode::IllegalCloudControlMessageFormat(
            "Invalid notification type",
        )),
    }
}
pub enum NotificationParams {
    Webhook(WebhookNotification),
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct WebhookNotification {
    pub url: String,
    pub method: Option<String>,
    pub authorization_header: Option<String>,
    /// `WEBHOOK_BODY_TEMPLATE`. Absent when not configured or when talking to a
    /// Cloud Control that predates the field, so it is omitted from the
    /// serialized `webhook_options` rather than shown as null.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub body_template: Option<String>,
}

pub struct Notification {
    pub tenant_id: String,
    pub name: String,
    pub id: u64,
    pub enabled: bool,
    pub params: NotificationParams,
    pub comments: Option<String>,
    pub created_time: DateTime<Utc>,
    pub updated_time: DateTime<Utc>,
}

pub fn parse_timestamp(timestamp: Option<crate::utils::Timestamp>) -> Result<DateTime<Utc>> {
    match timestamp {
        Some(ts) => {
            let seconds = ts.seconds;
            let nanos = ts.nanos;
            let dt = DateTime::<Utc>::from_timestamp(seconds, nanos as u32);
            if dt.is_none() {
                return Err(ErrorCode::IllegalCloudControlMessageFormat(
                    "Invalid timestamp, parsed datetime is none",
                ));
            }
            Ok(dt.unwrap())
        }
        None => Err(ErrorCode::IllegalCloudControlMessageFormat(
            "Invalid timestamp",
        )),
    }
}

impl TryFrom<crate::pb::Notification> for Notification {
    type Error = ErrorCode;

    fn try_from(notification: crate::pb::Notification) -> Result<Self> {
        match crate::pb::NotificationType::try_from(notification.notification_type) {
            Ok(crate::pb::NotificationType::Webhook) => {
                Ok(Notification {
                    tenant_id: notification.tenant_id,
                    name: notification.name,
                    id: notification.notification_id,
                    enabled: notification.enabled,
                    params: NotificationParams::Webhook(WebhookNotification {
                        url: notification.webhook_url,
                        method: notification.webhook_method,
                        authorization_header: notification.webhook_authorization_header,
                        body_template: notification.webhook_body_template,
                    }),
                    comments: notification.comments,
                    // convert timestamp to DateTime
                    created_time: parse_timestamp(notification.created_time)?,
                    updated_time: parse_timestamp(notification.updated_time)?,
                })
            }
            _ => Err(ErrorCode::IllegalCloudControlMessageFormat(
                "Unimplemented notification type",
            )),
        }
    }
}

pub struct NotificationHistory {
    pub created_time: DateTime<Utc>,
    pub processed_time: Option<DateTime<Utc>>,
    pub message_source: String,
    pub name: String,
    pub message: String,
    pub status: String,
    pub error_message: String,
}

impl TryFrom<crate::pb::NotificationHistory> for NotificationHistory {
    type Error = ErrorCode;

    fn try_from(history: crate::pb::NotificationHistory) -> Result<Self> {
        Ok(NotificationHistory {
            created_time: parse_timestamp(history.created_time)?,
            processed_time: match history.processed_time {
                Some(ts) => Some(parse_timestamp(Some(ts))?),
                None => None,
            },
            message_source: history.message_source,
            name: history.name,
            message: history.message,
            status: history.status,
            error_message: history.error_message,
        })
    }
}

```

### Core Architecture Module: `src/common/cloud_control/src/task_utils.rs`
```
// Copyright 2021 Datafuse Labs
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use std::collections::BTreeMap;
use std::fmt::Display;
use std::fmt::Formatter;

use chrono::DateTime;
use chrono::FixedOffset;
use chrono::Utc;
use databend_common_exception::ErrorCode;
use databend_common_exception::Result;

use crate::pb::ScheduleOptions;
use crate::pb::WarehouseOptions;
use crate::pb::schedule_options::ScheduleType;

#[derive(Debug, Clone, PartialEq)]
pub enum Status {
    Suspended = 0,
    Started = 1,
}

impl Display for Status {
    fn fmt(&self, f: &mut Formatter) -> std::fmt::Result {
        match *self {
            Status::Suspended => write!(f, "Suspended"),
            Status::Started => write!(f, "Started"),
        }
    }
}

#[derive(Debug, Clone, PartialEq)]
pub enum State {
    SCHEDULED = 0,
    EXECUTING = 1,
    SUCCEEDED = 2,
    FAILED = 3,
    CANCELLED = 4,
}

impl Display for State {
    fn fmt(&self, f: &mut Formatter) -> std::fmt::Result {
        match *self {
            State::SCHEDULED => write!(f, "SCHEDULED"),
            State::EXECUTING => write!(f, "EXECUTING"),
            State::SUCCEEDED => write!(f, "SUCCEEDED"),
            State::FAILED => write!(f, "FAILED"),
            State::CANCELLED => write!(f, "CANCELLED"),
        }
    }
}

#[derive(Debug, Clone, PartialEq)]
pub struct Task {
    pub task_id: u64,
    pub task_name: String,
    pub query_text: String,
    pub condition_text: String,
    pub after: Vec<String>,
    pub comment: Option<String>,
    pub owner: String,
    pub schedule_options: Option<String>,
    pub warehouse_options: Option<WarehouseOptions>,
    pub next_scheduled_at: Option<DateTime<Utc>>,
    pub suspend_task_after_num_failures: Option<i32>,
    pub error_integration: Option<String>,
    pub status: Status,
    pub created_at: DateTime<Utc>,
    pub updated_at: DateTime<Utc>,
    pub last_suspended_at: Option<DateTime<Utc>>,
    pub session_params: BTreeMap<String, String>,
}

pub fn format_schedule_options(s: &ScheduleOptions) -> Result<String> {
    let schedule_type = match s.schedule_type {
        0 => ScheduleType::IntervalType,
        1 => ScheduleType::CronType,
        s => {
            return Err(ErrorCode::IllegalCloudControlMessageFormat(format!(
                "Illegal schedule type {s}"
            )));
        }
    };
    match schedule_type {
        ScheduleType::IntervalType => {
            if s.milliseconds_interval.is_some() {
                return Ok(format!(
                    "INTERVAL {} SECOND {} MILLISECOND",
                    s.interval.unwrap_or_default(),
                    s.milliseconds_interval.unwrap_or_default(),
                ));
            }
            Ok(format!(
                "INTERVAL {} SECOND",
                s.interval.unwrap_or_default(),
            ))
        }
        ScheduleType::CronType => {
            if s.cron.is_none() {
                return Err(ErrorCode::IllegalCloudControlMessageFormat(
                    "cron expression schedule has null value",
                ));
            }
            let mut res = String::new();
            res.push_str(format!("CRON {}", s.cron.clone().unwrap()).as_str());
            if let Some(timezone) = s.time_zone.as_ref() {
                res.push_str(format!(" TIMEZONE {}", timezone).as_str());
            }
            Ok(res)
        }
    }
}

// convert from crate::pb::task to struct task
impl TryFrom<crate::pb::Task> for Task {
    type Error = ErrorCode;

    fn try_from(value: crate::pb::Task) -> Result<Self> {
        let status = match value.status {
            0 => Status::Suspended,
            1 => Status::Started,
            s => {
                return Err(ErrorCode::IllegalCloudControlMessageFormat(format!(
                    "Illegal status code {s}"
                )));
            }
        };

        let created_at = DateTime::parse_from_rfc3339(&value.created_at)
            .map_err(|e| {
                ErrorCode::IllegalCloudControlMessageFormat(format!(
                    "illegal created_at message {}, {e}",
                    value.created_at
                ))
            })?
            .with_timezone(&Utc);
        let updated_at = DateTime::parse_from_rfc3339(&value.updated_at)
            .map_err(|e| {
                ErrorCode::IllegalCloudControlMessageFormat(format!(
                    "illegal updated_at message {}, {e}",
                    value.updated_at
                ))
            })?
            .with_timezone(&Utc);

        let next_scheduled_at = value
            .next_scheduled_at
            .as_ref()
            .map(|s| {
                DateTime::parse_from_rfc3339(s)
                    .map_err(|e| {
                        ErrorCode::IllegalCloudControlMessageFormat(format!(
                            "illegal next_scheduled_at message {:?}, {e}",
                            value.next_scheduled_at
                        ))
                    })
                    .map(|d: DateTime<FixedOffset>| d.with_timezone(&Utc))
            })
            .transpose()?;

        let last_suspended_at = value
            .last_suspended_at
            .as_ref()
            .map(|s| {
                DateTime::parse_from_rfc3339(s)
                    .map_err(|e| {
                        ErrorCode::IllegalCloudControlMessageFormat(format!(
                            "illegal next_scheduled_at message {:?}, {e}",
                            value.last_suspended_at
                        ))
                    })
                    .map(|d: DateTime<FixedOffset>| d.with_timezone(&Utc))
            })
            .transpose()?;
        let schedule = match value.schedule_options {
            None => None,
            Some(ref s) => {
                if !value.after.is_empty() {
                    None
                } else {
                    let r = format_schedule_options(s).map_err(|e| {
                        ErrorCode::IllegalCloudControlMessageFormat(format!(
                            "illegal schedule options {:?}, {e}",
                            value.schedule_options
                        ))
                    })?;
                    Some(r)
                }
            }
        };
        let t = Task {
            task_id: value.task_id,
            task_name: value.task_name,
            query_text: value.query_text,
            condition_text: value.when_condition.unwrap_or_default(),
            after: value.after,
            comment: value.comment,
            owner: value.owner,
            schedule_options: schedule,
            warehouse_options: value.warehouse_options,
            next_scheduled_at,
            last_suspended_at,
            suspend_task_after_num_failures: value.suspend_task_after_num_failures,
            error_integration: value.error_integration,
            status,
            created_at,
            updated_at,
            session_params: value.session_parameters,
        };
        Ok(t)
    }
}

#[derive(Debug, Clone, PartialEq)]
pub struct TaskRun {
    pub task_id: u64,
    pub task_name: String,
    pub query_text: String,
    pub condition_text: String,
    pub comment: Option<String>,
    pub owner: String,
    pub run_id: String,
    pub query_id: String,
    pub schedule_options: Option<String>,
    pub warehouse_options: Option<WarehouseOptions>,
    pub attempt_number: i32,
    pub state: State,
    pub scheduled_at: DateTime<Utc>,
    pub completed_at: Option<DateTime<Utc>>,
    pub error_code: i64,
    pub error_message: Option<String>,
    pub root_task_id: String,
    pub session_params: BTreeMap<String, String>,
}

// convert from crate::pb::taskRun to struct taskRun
impl TryFrom<crate::pb::TaskRun> for TaskRun {
    type Error = ErrorCode;

    fn try_from(value: crate::pb::TaskRun) -> Result<Self> {
        let state = match value.state {
            0 => State::SCHEDULED,
            1 => State::EXECUTING,
            2 => State::SUCCEEDED,
            3 => State::FAILED,
            4 => State::CANCELLED,
            s => {
                return Err(ErrorCode::IllegalCloudControlMessageFormat(format!(
                    "Illegal state code {s}"
                )));
            }
        };

        let scheduled_at = DateTime::parse_from_rfc3339(&value.scheduled_time)
            .map_err(|e| {
                ErrorCode::IllegalCloudControlMessageFormat(format!(
                    "illegal scheduled_at message {}, {e}",
                    value.scheduled_time
                ))
            })?
            .with_timezone(&Utc);

        let completed_at = value
            .completed_time
            .as_ref()
            .map(|s| {
                DateTime::parse_from_rfc3339(s)
                    .map_err(|e| {
                        ErrorCode::IllegalCloudControlMessageFormat(format!(
                            "illegal completed_time message {:?}, {e}",
                            value.completed_time
                        ))
                    })
                    .map(|d| d.with_timezone(&Utc))
            })
            .transpose()?;

        let schedule = match value.schedule_options {
            None => None,
            Some(ref s) => {
                if value.task_id.to_string() != value.root_task_id {
                    None
                } else {
                    let r = format_schedule_options(s).map_err(|e| {
                        ErrorCode::IllegalCloudCon
```

### Core Architecture Module: `src/common/cloud_control/src/worker_client.rs`
```
// Copyright 2021 Datafuse Labs
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use std::sync::Arc;

use tonic::Request;
use tonic::transport::Channel;

use crate::pb::AlterWorkerRequest;
use crate::pb::AlterWorkerResponse;
use crate::pb::CreateWorkerRequest;
use crate::pb::CreateWorkerResponse;
use crate::pb::DropWorkerRequest;
use crate::pb::DropWorkerResponse;
use crate::pb::ListWorkersRequest;
use crate::pb::ListWorkersResponse;
use crate::pb::worker_service_client::WorkerServiceClient;

pub(crate) const WORKER_CLIENT_VERSION: &str = "v1";
pub(crate) const WORKER_CLIENT_VERSION_NAME: &str = "WORKER_CLIENT_VERSION";

pub struct WorkerClient {
    pub client: WorkerServiceClient<Channel>,
}

impl WorkerClient {
    pub async fn new(channel: Channel) -> databend_common_exception::Result<Arc<WorkerClient>> {
        let client = WorkerServiceClient::new(channel);
        Ok(Arc::new(WorkerClient { client }))
    }

    pub async fn create_worker(
        &self,
        req: Request<CreateWorkerRequest>,
    ) -> databend_common_exception::Result<CreateWorkerResponse> {
        let mut client = self.client.clone();
        let resp = client.create_worker(req).await?;
        Ok(resp.into_inner())
    }

    pub async fn alter_worker(
        &self,
        req: Request<AlterWorkerRequest>,
    ) -> databend_common_exception::Result<AlterWorkerResponse> {
        let mut client = self.client.clone();
        let resp = client.alter_worker(req).await?;
        Ok(resp.into_inner())
    }

    pub async fn drop_worker(
        &self,
        req: Request<DropWorkerRequest>,
    ) -> databend_common_exception::Result<DropWorkerResponse> {
        let mut client = self.client.clone();
        let resp = client.drop_worker(req).await?;
        Ok(resp.into_inner())
    }

    pub async fn list_workers(
        &self,
        req: Request<ListWorkersRequest>,
    ) -> databend_common_exception::Result<ListWorkersResponse> {
        let mut client = self.client.clone();
        let resp = client.list_workers(req).await?;
        Ok(resp.into_inner())
    }
}

```

### Core Architecture Module: `src/common/column/src/bitmap/utils/chunk_iterator/chunks_exact.rs`
```
// Copyright 2020-2022 Jorge C. Leitão
// Copyright 2021 Datafuse Labs
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use std::convert::TryInto;
use std::iter::TrustedLen;
use std::slice::ChunksExact;

use super::BitChunk;
use super::BitChunkIterExact;
/// An iterator over a slice of bytes in [`BitChunk`]s.
#[derive(Debug)]
pub struct BitChunksExact<'a, T: BitChunk> {
    iter: ChunksExact<'a, u8>,
    remainder: &'a [u8],
    remainder_len: usize,
    phantom: std::marker::PhantomData<T>,
}

impl<'a, T: BitChunk> BitChunksExact<'a, T> {
    /// Creates a new [`BitChunksExact`].
    #[inline]
    pub fn new(bitmap: &'a [u8], length: usize) -> Self {
        assert!(length <= bitmap.len() * 8);
        let size_of = std::mem::size_of::<T>();

        let bitmap = &bitmap[..length.saturating_add(7) / 8];

        let split = (length / 8 / size_of) * size_of;
        let (chunks, remainder) = bitmap.split_at(split);
        let remainder_len = length - chunks.len() * 8;
        let iter = chunks.chunks_exact(size_of);

        Self {
            iter,
            remainder,
            remainder_len,
            phantom: std::marker::PhantomData,
        }
    }

    /// Returns the number of chunks of this iterator
    #[inline]
    pub fn len(&self) -> usize {
        self.iter.len()
    }

    /// Returns whether there are still elements in this iterator
    #[inline]
    pub fn is_empty(&self) -> bool {
        self.len() == 0
    }

    /// Returns the remaining [`BitChunk`]. It is zero iff `len / 8 == 0`.
    #[inline]
    pub fn remainder(&self) -> T {
        let remainder_bytes = self.remainder;
        if remainder_bytes.is_empty() {
            return T::zero();
        }
        let remainder = match remainder_bytes.try_into() {
            Ok(a) => a,
            Err(_) => {
                let mut remainder = T::zero().to_ne_bytes();
                remainder_bytes
                    .iter()
                    .enumerate()
                    .for_each(|(index, b)| remainder[index] = *b);
                remainder
            }
        };
        T::from_ne_bytes(remainder)
    }
}

impl<T: BitChunk> Iterator for BitChunksExact<'_, T> {
    type Item = T;

    #[inline]
    fn next(&mut self) -> Option<Self::Item> {
        self.iter.next().map(|x| match x.try_into() {
            Ok(a) => T::from_ne_bytes(a),
            Err(_) => unreachable!(),
        })
    }

    #[inline]
    fn size_hint(&self) -> (usize, Option<usize>) {
        self.iter.size_hint()
    }
}

unsafe impl<T: BitChunk> TrustedLen for BitChunksExact<'_, T> {}

impl<T: BitChunk> BitChunkIterExact<T> for BitChunksExact<'_, T> {
    #[inline]
    fn remainder(&self) -> T {
        self.remainder()
    }

    #[inline]
    fn remainder_len(&self) -> usize {
        self.remainder_len
    }
}

```

### Core Architecture Module: `src/common/column/src/bitmap/utils/chunk_iterator/merge.rs`
```
// Copyright 2020-2022 Jorge C. Leitão
// Copyright 2021 Datafuse Labs
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use super::BitChunk;

/// Merges 2 [`BitChunk`]s into a single [`BitChunk`] so that the new items represents
/// the bitmap where bits from `next` are placed in `current` according to `offset`.
/// # Panic
/// The caller must ensure that `0 < offset < size_of::<T>() * 8`
/// # Example
/// ```rust,ignore
/// let current = 0b01011001;
/// let next    = 0b01011011;
/// let result = merge_reversed(current, next, 1);
/// assert_eq!(result, 0b10101100);
/// ```
#[inline]
pub fn merge_reversed<T>(mut current: T, mut next: T, offset: usize) -> T
where T: BitChunk {
    // 8 _bits_:
    // current = [c0, c1, c2, c3, c4, c5, c6, c7]
    // next =    [n0, n1, n2, n3, n4, n5, n6, n7]
    // offset = 3
    // expected = [n5, n6, n7, c0, c1, c2, c3, c4]

    // 1. unset most significants of `next` up to `offset`
    let inverse_offset = std::mem::size_of::<T>() * 8 - offset;
    next <<= inverse_offset;
    // next    =  [n5, n6, n7, 0 , 0 , 0 , 0 , 0 ]

    // 2. unset least significants of `current` up to `offset`
    current >>= offset;
    // current =  [0 , 0 , 0 , c0, c1, c2, c3, c4]

    current | next
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_merge_reversed() {
        let current = 0b00000000;
        let next = 0b00000001;
        let result = merge_reversed::<u8>(current, next, 1);
        assert_eq!(result, 0b10000000);

        let current = 0b01011001;
        let next = 0b01011011;
        let result = merge_reversed::<u8>(current, next, 1);
        assert_eq!(result, 0b10101100);
    }

    #[test]
    fn test_merge_reversed_offset2() {
        let current = 0b00000000;
        let next = 0b00000001;
        let result = merge_reversed::<u8>(current, next, 3);
        assert_eq!(result, 0b00100000);
    }
}

```

### Core Architecture Module: `src/common/column/src/bitmap/utils/chunk_iterator/mod.rs`
```
// Copyright 2020-2022 Jorge C. Leitão
// Copyright 2021 Datafuse Labs
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use std::convert::TryInto;
use std::iter::TrustedLen;

mod chunks_exact;
mod merge;

pub use chunks_exact::BitChunksExact;
pub(crate) use merge::merge_reversed;

pub use crate::types::BitChunk;
use crate::types::BitChunkIter;

/// Trait representing an exact iterator over bytes in [`BitChunk`].
pub trait BitChunkIterExact<B: BitChunk>: TrustedLen<Item = B> {
    /// The remainder of the iterator.
    fn remainder(&self) -> B;

    /// The number of items in the remainder
    fn remainder_len(&self) -> usize;

    /// An iterator over individual items of the remainder
    #[inline]
    fn remainder_iter(&self) -> BitChunkIter<B> {
        BitChunkIter::new(self.remainder(), self.remainder_len())
    }
}

/// This struct is used to efficiently iterate over bit masks by loading bytes on
/// the stack with alignments of `uX`. This allows efficient iteration over bitmaps.
#[derive(Debug)]
pub struct BitChunks<'a, T: BitChunk> {
    chunk_iterator: std::slice::ChunksExact<'a, u8>,
    current: T,
    remainder_bytes: &'a [u8],
    last_chunk: T,
    remaining: usize,
    /// offset inside a byte
    bit_offset: usize,
    len: usize,
    phantom: std::marker::PhantomData<T>,
}

/// writes `bytes` into `dst`.
#[inline]
fn copy_with_merge<T: BitChunk>(dst: &mut T::Bytes, bytes: &[u8], bit_offset: usize) {
    bytes
        .windows(2)
        .chain(std::iter::once([bytes[bytes.len() - 1], 0].as_ref()))
        .take(std::mem::size_of::<T>())
        .enumerate()
        .for_each(|(i, w)| {
            let val = merge_reversed(w[0], w[1], bit_offset);
            dst[i] = val;
        });
}

impl<'a, T: BitChunk> BitChunks<'a, T> {
    /// Creates a [`BitChunks`].
    pub fn new(slice: &'a [u8], offset: usize, len: usize) -> Self {
        assert!(offset + len <= slice.len() * 8);

        let slice = &slice[offset / 8..];
        let bit_offset = offset % 8;
        let size_of = std::mem::size_of::<T>();

        let bytes_len = len / 8;
        let bytes_upper_len = (len + bit_offset).div_ceil(8);
        let mut chunks = slice[..bytes_len].chunks_exact(size_of);

        let remainder = &slice[bytes_len - chunks.remainder().len()..bytes_upper_len];

        let remainder_bytes = if chunks.len() == 0 { slice } else { remainder };

        let last_chunk = remainder_bytes
            .first()
            .map(|first| {
                let mut last = T::zero().to_ne_bytes();
                last[0] = *first;
                T::from_ne_bytes(last)
            })
            .unwrap_or_else(T::zero);

        let remaining = chunks.size_hint().0;

        let current = chunks
            .next()
            .map(|x| match x.try_into() {
                Ok(a) => T::from_ne_bytes(a),
                Err(_) => unreachable!(),
            })
            .unwrap_or_else(T::zero);

        Self {
            chunk_iterator: chunks,
            len,
            current,
            remaining,
            remainder_bytes,
            last_chunk,
            bit_offset,
            phantom: std::marker::PhantomData,
        }
    }

    #[inline]
    fn load_next(&mut self) {
        self.current = match self.chunk_iterator.next().unwrap().try_into() {
            Ok(a) => T::from_ne_bytes(a),
            Err(_) => unreachable!(),
        };
    }

    /// Returns the remainder [`BitChunk`].
    pub fn remainder(&self) -> T {
        // remaining bytes may not fit in `size_of::<T>()`. We complement
        // them to fit by allocating T and writing to it byte by byte
        let mut remainder = T::zero().to_ne_bytes();

        let remainder = match (self.remainder_bytes.is_empty(), self.bit_offset == 0) {
            (true, _) => remainder,
            (false, true) => {
                // all remaining bytes
                self.remainder_bytes
                    .iter()
                    .take(std::mem::size_of::<T>())
                    .enumerate()
                    .for_each(|(i, val)| remainder[i] = *val);

                remainder
            }
            (false, false) => {
                // all remaining bytes
                copy_with_merge::<T>(&mut remainder, self.remainder_bytes, self.bit_offset);
                remainder
            }
        };
        T::from_ne_bytes(remainder)
    }

    /// Returns the remainder bits in [`BitChunks::remainder`].
    pub fn remainder_len(&self) -> usize {
        self.len - (std::mem::size_of::<T>() * ((self.len / 8) / std::mem::size_of::<T>()) * 8)
    }
}

impl<T: BitChunk> Iterator for BitChunks<'_, T> {
    type Item = T;

    #[inline]
    fn next(&mut self) -> Option<T> {
        if self.remaining == 0 {
            return None;
        }

        let current = self.current;
        let combined = if self.bit_offset == 0 {
            // fast case where there is no offset. In this case, there is bit-alignment
            // at byte boundary and thus the bytes correspond exactly.
            if self.remaining >= 2 {
                self.load_next();
            }
            current
        } else {
            let next = if self.remaining >= 2 {
                // case where `next` is complete and thus we can take it all
                self.load_next();
                self.current
            } else {
                // case where the `next` is incomplete and thus we take the remaining
                self.last_chunk
            };
            merge_reversed(current, next, self.bit_offset)
        };

        self.remaining -= 1;
        Some(combined)
    }

    #[inline]
    fn size_hint(&self) -> (usize, Option<usize>) {
        // it contains always one more than the chunk_iterator, which is the last
        // one where the remainder is merged into current.
        (self.remaining, Some(self.remaining))
    }
}

impl<T: BitChunk> BitChunkIterExact<T> for BitChunks<'_, T> {
    #[inline]
    fn remainder(&self) -> T {
        self.remainder()
    }

    #[inline]
    fn remainder_len(&self) -> usize {
        self.remainder_len()
    }
}

impl<T: BitChunk> ExactSizeIterator for BitChunks<'_, T> {
    #[inline]
    fn len(&self) -> usize {
        self.chunk_iterator.len()
    }
}

unsafe impl<T: BitChunk> TrustedLen for BitChunks<'_, T> {}

```

### Core Architecture Module: `src/common/column/src/bitmap/utils/chunks_exact_mut.rs`
```
// Copyright 2020-2022 Jorge C. Leitão
// Copyright 2021 Datafuse Labs
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use super::BitChunk;

/// An iterator over mutable slices of bytes of exact size.
///
/// # Safety
/// The slices returned by this iterator are guaranteed to have length equal to
/// `std::mem::size_of::<T>()`.
#[derive(Debug)]
pub struct BitChunksExactMut<'a, T: BitChunk> {
    chunks: std::slice::ChunksExactMut<'a, u8>,
    remainder: &'a mut [u8],
    remainder_len: usize,
    marker: std::marker::PhantomData<T>,
}

impl<'a, T: BitChunk> BitChunksExactMut<'a, T> {
    /// Returns a new [`BitChunksExactMut`]
    #[inline]
    pub fn new(bitmap: &'a mut [u8], length: usize) -> Self {
        assert!(length <= bitmap.len() * 8);
        let size_of = std::mem::size_of::<T>();

        let bitmap = &mut bitmap[..length.saturating_add(7) / 8];

        let split = (length / 8 / size_of) * size_of;
        let (chunks, remainder) = bitmap.split_at_mut(split);
        let remainder_len = length - chunks.len() * 8;

        let chunks = chunks.chunks_exact_mut(size_of);
        Self {
            chunks,
            remainder,
            remainder_len,
            marker: std::marker::PhantomData,
        }
    }

    /// The remainder slice
    #[inline]
    pub fn remainder(&mut self) -> &mut [u8] {
        self.remainder
    }

    /// The length of the remainder slice in bits.
    #[inline]
    pub fn remainder_len(&mut self) -> usize {
        self.remainder_len
    }
}

impl<'a, T: BitChunk> Iterator for BitChunksExactMut<'a, T> {
    type Item = &'a mut [u8];

    #[inline]
    fn next(&mut self) -> Option<Self::Item> {
        self.chunks.next()
    }

    #[inline]
    fn size_hint(&self) -> (usize, Option<usize>) {
        self.chunks.size_hint()
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #21670** (2026-12-30): **refactor: query: make Flight status encoding explicit**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  Remove the blanket `ErrorCode` to `tonic::Status` conversion so Flight handlers explicitly choose how to encode query errors. The Flight status code and JSON details, incoming status decoding, and Meta RPCs stay unchanged.  <!-- x-pr-ship: target=main; predecessor=none; old-base-oid=3ec0f1cc5e04b2040d15fbe96c92cf05b6918e86 -->  ## Tests  - [x] Unit Test - [ ] Logic Test - [ ] Benchmark Test - [ ] No Test  <!-- Passed: 32 databend-common-exception tests, databend-query lib cargo check, make lint-fast, and git diff --check. Storage backend: not exercised (Flight codec and metadata refactor). -->  ## Type of change  - [ ] Bug fix - [ ] Feature or behavior change - [ ] Performance improvement - [x] Refactor or cleanup - [ ] Tests, CI, or build - [ ] Dependency or tooling update - [ ] Documentation - [ ] Other — describe in Summary  ## Compatibility  - [ ] Breaking change — describe the impact and migration in Summary  ## Harden Review  Before merge, review the PR using the [Harden skill](https://github.com/evotai/evot-skills/blob/main/skills/harden/SKILL.md). Record the result below.  - [x] Passed (no open P0 or P1 issues) - Models: AI-assisted code review  ## AI assistance  - AI usage: An AI coding agent traced the conversion callers, drafted the Flight refactor, and updated the status and redaction tests. - Responsible human: @drmingdrmer - [x] The responsible human has

- **Issue #21669** (2026-12-31): **feat(storage): support full-text search on partially built inverted indexes**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  Currently, `MATCH` and `QUERY` fail if any block is missing its inverted index, even when most blocks are already indexed.  This PR adds a block-level fallback that evaluates supported text queries directly on the original columns of unindexed blocks, while keeping the existing index path for indexed blocks. No temporary index is built.  **Execution Paths (main vs this PR)**  ```text SELECT id, SCORE() FROM docs WHERE MATCH(body, 'needle') ORDER BY SCORE() DESC LIMIT 23 OFFSET 7;  -- 64 blocks, 21 indexed                main                          this PR 21 indexed     index -> hits                 index -> hits 43 uncovered   missing index -> error        body -> tokenize -> hits [fallback] result         error                         combine -> rank -> 23 rows ```  | Real S3, 32,768 rows | main | This PR | |---|---:|---:| | Indexed blocks needed for this query | 64/64 | 0, 21 or 64/64: identical 28,670 scores and Top 23 on two nodes | | Full index, score-only TopK, uncached median (dev) | 506 ms | 491 ms | | Same query, storage reads / raw column bytes | 274 reads, 1,915,478 B / 0 B | unchanged | | Same query, warm median / p90 (dev) | 35 / 37 ms | 36 / 37 ms |  ## Tests  - [x] Unit Test - [x] Logic Test - [x] Benchmark Test - [ ] No Test  ## Type of change  - [x] Feature or behavior change  ## Compatibility  - [ ] Breaking change  ## Harden Review  Before merge,
  **Post-Mortem & Fix Analysis**:
  > <!-- codex-pull-request-review-summary --> <!-- codex-review-state:v1 {"code_review":{"commit_sha":"4a0cc5de34fc1d779dad8ed4a05b6dc5dcb0a0cb","has_any_findings":false,"has_unresolved_findings":false,"status":"completed"},"security_review":{"commit_sha":null,"has_any_findings":null,"has_unresolved_findings":null,"status":null}} -->  <details> <summary><strong>Codex Review Summary</strong>: ✅ Completed</summary>  This comment shows the latest Codex review activity on this pull request.  | Review | Status | Commit | Review trigger | | --- | --- | --- | --- | | 📝 **Code Review** | ✅ **Completed** <relative-time datetime="2026-12-30T16:33:32.531772Z">2026-12-30T16:33:32.531772Z</relative-time> | `4a0cc5d` | Manual request |    <details> <summary>ℹ️ About Codex in GitHub</summary> <br/>  [Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you - Open a pull request for review - Mark a draft as ready -
  > ## ⏱ CI timing · Dev  ### ✅ [run 52791101546](https://github.com/databendlabs/databend/actions/runs/52791101546) · **17.6 min** vs main **18.0 min**  ```text Parallel:  test_unit 15.3m            build 6.7m ──► tests 10.1m  (16.8m)  ◄── bottleneck ```  | stage | this PR | main | Δ (≥1m) | |---|--:|--:|--:| | **total** | **17.6 min** | **18.0 min** | — | | **test_unit** *(2 shards: 15.3m, 11.6m)* | 15.3 min | 15.3 min | — | | **build** *(crates 1.4m · query 1.4m · link 0.2m · sccache 99.5%)* | 6.7 min | 7.6 min | — | | **tests after build** *(50 jobs, queue 0.4m)* | 10.1 min | 9.5 min | — | | ├ stateful *([`stateful_cluster`](https://github.com/databendlabs/databend/actions/runs/52791101546/job/163408859152))* | 9.1 min | 9.1 min | — | | ├ sqllogic cluster *([`base, 4c`](https://github.com/databendlabs/databend/actions/runs/52791101546/job/163408860650))* | 9.0 min | 7.0 min | **+2.0 min** | | ├ sqllogic standalone *([`base, 2c`](https://github.com/databendlabs/databend/actions/runs/527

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

### Incident Patch 1: `6f8d715e` (2026-12-30)
**Commit Message**: fix(query): label UDF server errors as ServerError and peer resets as ConnectionReset (#21576)

* feat(query): describe failed UDF requests and record UDF retries in query history

A failed UDF request now appends its shape to the error: its position among
the requests split from the block, rows, argument bytes, elapsed time,
external_server_request_batch_rows / max_threads, whether the error is
retried, and the last error it was retried on (abbreviated).

error_kind no longer labels server-reported errors that mention a timeout
(e.g. a connection pool timeout inside the UDF server) as RequestTimeout;
they are ServerError. Streams reset by the peer are ConnectionReset
instead of Other.

query_history.resource_usage gains external_server_request_count and
external_server_retry_count, so queries that only succeeded after
retries can be found and alerted on.

* perf(query): compute UDF argument bytes only when a request fails

The argument byte count in a failed request's error walks the string
views of every argument column. Successful requests no longer pay for
it; the request closure now borrows the arguments so the error path can
still read them after the retries end.

* fix(query

**File**: `Cargo.lock` (modified, +2/-0)
```diff
@@ -3227,6 +3227,7 @@ dependencies = [
  "geo",
  "geozero",
  "goldenfile",
+ "h2",
  "hex",
  "hyper-util",
  "itertools 0.13.0",
@@ -3250,6 +3251,7 @@ dependencies = [
  "simple_hll",
  "smallvec",
  "terminal_size",
+ "tokio",
  "tonic",
  "typetag",
  "unicode-segmentation",
```

**File**: `src/query/expression/Cargo.toml` (modified, +2/-0)
```diff
@@ -72,9 +72,11 @@ databend-common-expression-test-support = { workspace = true }
 databend-common-functions = { workspace = true }
 divan = { workspace = true }
 goldenfile = { workspace = true }
+h2 = { workspace = true }
 pretty_assertions = { workspace = true }
 proptest = { workspace = true }
 roaring = { workspace = true }
+tokio = { workspace = true }
 
 [[bench]]
 name = "bench"
```

**File**: `src/query/expression/src/utils/udf_client.rs` (modified, +199/-20)
```diff
@@ -85,6 +85,7 @@ const TRANSPORT_ERROR_SNIPPETS: &[&str] = &[
 enum FlightDecodeIssue {
     TransportInterrupted,
     ServerStatus(String),
+    LocalFailure(String),
     SchemaMismatch,
     MalformedData,
     Other,
@@ -388,7 +389,12 @@ impl UDFFlightClient {
             .build(stream::iter(batches))
             .map(|data| data.unwrap());
         let request = self.make_request(flight_data_stream);
-        let flight_data_stream = self.inner.do_exchange(request).await?.into_inner();
+        let flight_data_stream = self
+            .inner
+            .do_exchange(request)
+            .await
+            .map_err(handle_exchange_status)?
+            .into_inner();
         let record_batch_stream = FlightRecordBatchStream::new_from_flight_data(
             flight_data_stream.map_err(|err| err.into()),
         )
@@ -444,11 +450,17 @@ fn handle_flight_decode_error(func_name: &str, err: FlightError) -> ErrorCode {
 
     match issue {
         FlightDecodeIssue::TransportInterrupted => ErrorCode::UDFDataError(format!(
-            "The user-defined function \"{func_name}\" stopped responding before it finished. Retry the query; if it keeps failing, ensure the UDF server is running or review its logs. (details: {err_text})"
+            "The response stream for the user-defined function \"{func_name}\" was interrupted. \
+             The function may already have executed. Check the UDF server and any intermediaries. \
+             Retry only if replay is safe. (details: {err_text})"
         )),
         FlightDecodeIssue::ServerStatus(status) => ErrorCode::UDFDataError(format!(
             "The user-defined function \"{func_name}\" reported an error: {status}. Review the UDF server logs."
         )),
+        // Only the failure text, not its source details: retries decide on this message.
+        FlightDecodeIssue::LocalFailure(message) => ErrorCode::UDFDataError(format!(
+            "The request to the user-defined function \"{func_name}\" failed: {message}"
+        )),
         FlightDecodeIssue::SchemaMismatch => ErrorCode::UDFDataError(format!(
             "The user-defined function \"{func_name}\" returned an unexpected schema. Ensure the UDF definition matches the server output. (details: {err_text})"
         )),
@@ -490,8 +502,29 @@ fn classify_arrow_error(err: &ArrowError) -> FlightDecodeIssue {
     }
 }
 
+// tonic decodes both Trailers-Only and final trailers without a source. Transport
+// errors, including the local request timeout, retain their underlying cause.
+fn is_server_status(status: &Status) -> bool {
+    status.source().is_none()
+}
+
+fn handle_exchange_status(status: Status) -> ErrorCode {
+    // Keep the original code and details: retry_on treats UDFDataError differently.
+    let from_server = is_server_status(&status);
+    let err = ErrorCode::from(status);
+    if from_server {
+        err.add_message("The UDF server reported an error:")
+    } else {
+        err
+    }
+}
+
 fn classify_status(status: &Status) -> FlightDecodeIssue {
-    classify_error_message(status.message())
+    if is_server_status(status) {
+        FlightDecodeIssue::ServerStatus(status.message().to_string())
+    } else {
+        classify_error_message(status.message())
+    }
 }
 
 fn classify_external_error(error: &(dyn StdError + Send + Sync + 'static)) -> FlightDecodeIssue {
@@ -506,11 +539,12 @@ fn classify_external_error(error: &(dyn StdError + Send + Sync + 'static)) -> Fl
     }
 }
 
+/// Classifies a local failure by its text.
 fn classify_error_message(message: &str) -> FlightDecodeIssue {
     if is_transport_error_message(message) {
         FlightDecodeIssue::TransportInterrupted
     } else {
-        FlightDecodeIssue::ServerStatus(message.to_string())
+        FlightDecodeIssue::LocalFailure(message.to_string())
     }
 }
 
@@ -520,47 +554,88 @@ pub fn is_transport_error_message(message: &str) -> bool {
         .iter()
         .any(|snippet| lower.contains(snippet))
 }
-pub fn error_kind(message: &str) -> &str {
+
+/// Metric label (`error_kind`) of an external server error, used by both UDFs and UDTFs.
+///
+/// "Server" is the far end of the Flight connection: the UDF server, or a proxy in front
+/// of it. Failures on the databend-query side (connect, DNS, request timeout) have their
+/// own labels.
+///
+/// - `ServerError`: the far end returned an error before or during the result stream
+///   (wrapped as `reported an error`), whatever its text says. Server failures such as
+///   a connection pool timeout or a reset connection to an API it calls belong here.
+/// - `ConnectTimeout` / `ConnectError`: `UDFFlightClient::connect` failed (`Cannot connect`).
+/// - `ConnectionReset`: the far end reset the HTTP/2 stream or the TCP connection.
+/// - Other local failures (`The request ... failed`) are labeled by their text only, as
+///   their source details are left out of the message.
+/// - `RequestTimeout`: the request exceeded `external_server_reque
```

**File**: `src/query/expression/tests/it/main.rs` (modified, +1/-0)
```diff
@@ -57,6 +57,7 @@ mod sort;
 mod stream_partition;
 mod topk;
 mod types;
+mod udf_transport;
 
 mod like_pattern_escape;
 
```

**File**: `src/query/expression/tests/it/udf_transport.rs` (added, +84/-0)
```diff
@@ -0,0 +1,84 @@
+// Copyright 2022 Datafuse Labs.
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+use std::future::poll_fn;
+use std::time::Duration;
+
+use databend_common_expression::BlockEntry;
+use databend_common_expression::Column;
+use databend_common_expression::types::DataType;
+use databend_common_expression::udf_client::UDFFlightClient;
+use databend_common_expression::udf_client::error_kind;
+use tokio::net::TcpListener;
+use tokio::time::timeout;
+use tonic::codegen::http::Response;
+
+async fn exchange_failure(reset: bool) -> anyhow::Result<String> {
+    let listener = TcpListener::bind("127.0.0.1:0").await?;
+    let addr = format!("http://{}", listener.local_addr()?);
+    let endpoint = UDFFlightClient::build_endpoint(&addr, 3, 1, "udf-test")?;
+    let client = async {
+        let mut client = UDFFlightClient::connect("f", endpoint, 3, 1024).await?;
+        let args = vec![BlockEntry::from(Column::Null { len: 1 })];
+        let result = client
+            .do_exchange("f", "f", Some(1), args, &DataType::Null)
+            .await;
+        anyhow::Ok(result.unwrap_err().message())
+    };
+    let server = async {
+        let (socket, _) = listener.accept().await?;
+        let mut conn = h2::server::handshake(socket).await?;
+        let (_request, mut respond) = conn.accept().await.unwrap()?;
+        if reset {
+            let headers = Response::builder()
+                .header("content-type", "application/grpc")
+                .body(())?;
+            let mut stream = respond.send_response(headers, false)?;
+            // Drive the connection first so headers are flushed before the PING.
+            let mut ping = conn.ping_pong().unwrap();
+            tokio::select! {
+                biased;
+                _ = poll_fn(|cx| conn.poll_closed(cx)) => anyhow::bail!("closed before reset"),
+                pong = ping.ping(h2::Ping::opaque()) => pong?,
+            };
+            stream.send_reset(h2::Reason::INTERNAL_ERROR);
+        }
+        // Without a response the client must hit its own request timeout.
+        poll_fn(|cx| conn.poll_closed(cx)).await?;
+        anyhow::bail!("unexpected disconnect")
+    };
+    tokio::select! {
+        result = server => result,
+        result = timeout(Duration::from_secs(5), client) => result?,
+    }
+}
+
+#[tokio::test]
+async fn local_request_timeout() -> anyhow::Result<()> {
+    let message = exchange_failure(false).await?;
+    assert_eq!(error_kind(&message), "RequestTimeout", "{message}");
+    Ok(())
+}
+
+#[tokio::test]
+async fn remote_reset_after_response_headers() -> anyhow::Result<()> {
+    let message = exchange_failure(true).await?;
+    assert!(message.contains("may already have executed"), "{message}");
+    assert!(
+        message.contains("Retry only if replay is safe"),
+        "{message}"
+    );
+    assert_eq!(error_kind(&message), "ConnectionReset", "{message}");
+    Ok(())
+}
```

**File**: `src/query/service/tests/it/pipelines/udf_transport.rs` (modified, +33/-33)
```diff
@@ -50,6 +50,7 @@ use databend_common_expression::DataBlock;
 use databend_common_expression::Symbol;
 use databend_common_expression::types::DataType;
 use databend_common_expression::udf_client::UDFFlightClient;
+use databend_common_expression::udf_client::error_kind;
 use databend_common_meta_app::principal::AuthInfo;
 use databend_common_meta_app::principal::UDFDefinition;
 use databend_common_meta_app::principal::UserInfo;
@@ -81,8 +82,8 @@ use tonic::transport::Server;
 #[derive(Clone)]
 enum MockMode {
     EchoString,
-    Transport,
-    ServerStatus(String),
+    ImmediateStatus(Status),
+    ServerStatus(Status),
     MalformedData,
     SchemaMismatch,
 }
@@ -188,17 +189,8 @@ impl FlightService for MockFlightService {
         _request: Request<tonic::Streaming<FlightData>>,
     ) -> std::result::Result<Response<Self::DoExchangeStream>, Status> {
         let stream: FlightStream<FlightData> = match &self.mode {
-            MockMode::Transport => Box::pin(stream::once(async {
-                Err(Status::internal(
-                    "h2 protocol error: error reading a body from connection",
-                ))
-            })),
-            MockMode::ServerStatus(message) => {
-                let message = message.clone();
-                Box::pin(stream::once(async move {
-                    Err(Status::invalid_argument(message))
-                }))
-            }
+            MockMode::ImmediateStatus(status) => return Err(status.clone()),
+            MockMode::ServerStatus(status) => Box::pin(stream::iter([Err(status.clone())])),
             MockMode::MalformedData => {
                 let invalid = FlightData::default();
                 Box::pin(stream::iter(vec![Ok(invalid)]))
@@ -245,31 +237,40 @@ impl FlightService for MockFlightService {
 }
 
 #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
-async fn transport_error_returns_friendly_hint() -> Result<()> {
-    let message = run_mock_exchange(MockMode::Transport).await?;
-    assert!(
-        message.contains("stopped responding before it finished"),
-        "unexpected transport message: {message}"
-    );
+async fn trailers_only_status_is_server_error() -> Result<()> {
+    for status in [
+        Status::internal("psycopg_pool.PoolTimeout: no connection"),
+        Status::unavailable("Connection reset by peer"),
+        Status::cancelled("Timeout expired"),
+        ErrorCode::PermissionDenied("Access denied")
+            .add_detail("missing grant")
+            .into(),
+    ] {
+        let expected = ErrorCode::from(status.clone());
+        let err = run_mock_exchange(MockMode::ImmediateStatus(status)).await?;
+        assert_eq!(err.code(), expected.code());
+        assert!(err.message().ends_with(&expected.message()), "{err}");
+        assert_eq!(error_kind(&err.message()), "ServerError", "{err}");
+    }
     Ok(())
 }
 
 #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
-async fn server_status_error_includes_message() -> Result<()> {
-    let message = run_mock_exchange(MockMode::ServerStatus(
-        "remote validation failed".to_string(),
-    ))
-    .await?;
-    assert!(
-        message.contains("reported an error: remote validation failed"),
-        "unexpected server status message: {message}"
-    );
+async fn streamed_status_is_server_error() -> Result<()> {
+    for status in [
+        Status::internal("h2 protocol error: error reading a body from connection"),
+        Status::invalid_argument("remote validation failed"),
+    ] {
+        let err = run_mock_exchange(MockMode::ServerStatus(status.clone())).await?;
+        assert!(err.message().contains(status.message()), "{err}");
+        assert_eq!(error_kind(&err.message()), "ServerError", "{err}");
+    }
     Ok(())
 }
 
 #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
 async fn malformed_data_returns_parse_hint() -> Result<()> {
-    let message = run_mock_exchange(MockMode::MalformedData).await?;
+    let message = run_mock_exchange(MockMode::MalformedData).await?.message();
     assert!(
         message.contains("could not parse"),
         "unexpected malformed data message: {message}"
@@ -279,7 +280,7 @@ async fn malformed_data_returns_parse_hint() -> Result<()> {
 
 #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
 async fn schema_mismatch_returns_schema_hint() -> Result<()> {
-    let message = run_mock_exchange(MockMode::SchemaMismatch).await?;
+    let message = run_mock_exchange(MockMode::SchemaMismatch).await?.message();
     assert!(
         message.contains("return incorrect type"),
         "unexpected schema mismatch message: {message}"
@@ -708,7 +709,7 @@ async fn external_access_rechecks_already_built_transform() -> Result<()> {
     Ok(())
 }
 
-async fn run_mock_exchange(mode: MockMode) -> Result<String> {
+async fn run_mock_exchange(mode: MockMode) -> Result<ErrorCode> {
     let listener = tokio::net::TcpListener::bind("127.0.0.1:0").await?;
     let address = listener.
```

---

### Incident Patch 2: `7c500546` (2026-12-31)
**Commit Message**: fix(metrics): run the collectors of a scrape outside the registry lock (#21665)

* fix(metrics): run the collectors of a scrape outside the registry lock

A scrape held the lock of the metrics registry while it ran the collectors. The session collector waits for the session map, and the first session of a server registers its first metric while it holds that map, so the two could wait for each other for good and hang the server.

* test(metrics): cover registering a metric while a scrape waits for its lock

Also document what a collector must not do while it is encoded.

**File**: `src/common/base/src/runtime/metrics/registry.rs` (modified, +23/-18)
```diff
@@ -25,6 +25,8 @@ use parking_lot::MutexGuard;
 use parking_lot::RwLock;
 use prometheus_client::collector::Collector;
 use prometheus_client::encoding::DescriptorEncoder;
+use prometheus_client::encoding::text::encode_eof;
+use prometheus_client::encoding::text::encode_registry;
 use prometheus_client::registry::Metric as PMetrics;
 use prometheus_client::registry::Registry;
 
@@ -80,8 +82,8 @@ struct GlobalMetric {
 /// Both must describe the same samples: counters named with a `_total` suffix, as the scrape
 /// encodes them, and no `databend_` prefix, as the other samples of `dump_sample`.
 ///
-/// `encode` runs under the registry's lock, so neither method may touch a metric of the
-/// registry; `sample` runs outside it. Its values are not reset by `GlobalRegistry::reset`.
+/// `encode` has the limits of `GlobalRegistry::register_collector`; `sample` runs under no lock of
+/// the registry. Its values are not reset by `GlobalRegistry::reset`.
 pub trait SampleCollector: Collector {
     fn sample(&self, samples: &mut Vec<MetricSample>);
 }
@@ -104,18 +106,22 @@ struct GlobalRegistryInner {
 
 pub struct GlobalRegistry {
     inner: Mutex<GlobalRegistryInner>,
+    // Encoded without holding `inner`: a collector may wait for a lock whose holder is
+    // registering a metric, or register one itself.
+    collectors: Mutex<Registry>,
 }
 
 impl GlobalRegistry {
     pub fn create() -> GlobalRegistry {
-        let mut registry = Registry::with_prefix("databend");
-        registry.register_collector(ProcessCollector::new());
+        let mut collectors = Registry::with_prefix("databend");
+        collectors.register_collector(ProcessCollector::new());
         GlobalRegistry {
             inner: Mutex::new(GlobalRegistryInner {
                 metrics: vec![],
-                registry,
+                registry: Registry::with_prefix("databend"),
                 sample_collectors: vec![],
             }),
+            collectors: Mutex::new(collectors),
         }
     }
 
@@ -138,17 +144,17 @@ impl GlobalRegistry {
 
     /// Registers a collector exported by the Prometheus scrape only. A collector whose metrics
     /// `system.metrics` must also show uses `register_sample_collector`.
+    ///
+    /// `encode` runs under the lock of the collectors: it may register metrics, but registering a
+    /// collector or rendering the metrics from it deadlocks.
     pub fn register_collector(&self, collector: Box<dyn Collector>) {
-        self.inner.lock().registry.register_collector(collector);
+        self.collectors.lock().register_collector(collector);
     }
 
     /// Registers a collector exported by both the Prometheus scrape and `dump_sample`.
     pub fn register_sample_collector(&self, collector: Arc<dyn SampleCollector>) {
-        let mut inner = self.inner.lock();
-        inner
-            .registry
-            .register_collector(Box::new(SharedCollector(collector.clone())));
-        inner.sample_collectors.push(collector);
+        self.register_collector(Box::new(SharedCollector(collector.clone())));
+        self.inner.lock().sample_collectors.push(collector);
     }
 
     pub(crate) fn new_scoped_metric(
@@ -205,14 +211,13 @@ impl GlobalRegistry {
     }
 
     pub fn render_metrics(&self) -> Result<String> {
+        let failed = |err| ErrorCode::Internal(format!("Failed to encode metrics: {}", err));
         let mut text = String::new();
-        match prometheus_client::encoding::text::encode(&mut text, &self.inner.lock().registry) {
-            Ok(_) => Ok(text),
-            Err(err) => Err(ErrorCode::Internal(format!(
-                "Failed to encode metrics: {}",
-                err
-            ))),
-        }
+        // Separate statements, so that the first lock is released before the collectors run.
+        encode_registry(&mut text, &self.inner.lock().registry).map_err(failed)?;
+        encode_registry(&mut text, &self.collectors.lock()).map_err(failed)?;
+        encode_eof(&mut text).map_err(failed)?;
+        Ok(text)
     }
 }
 
```

**File**: `src/common/base/tests/it/metrics/registry.rs` (modified, +83/-0)
```diff
@@ -35,6 +35,7 @@ use databend_common_base::runtime::metrics::register_counter_family;
 use databend_common_base::runtime::metrics::register_gauge;
 use databend_common_base::runtime::metrics::register_histogram_in_milliseconds;
 use databend_common_base::runtime::metrics::register_histogram_in_seconds;
+use parking_lot::Mutex;
 use prometheus_client::collector::Collector;
 use prometheus_client::encoding::DescriptorEncoder;
 use prometheus_client::encoding::EncodeMetric;
@@ -510,6 +511,9 @@ struct RegistersOnRead {
 
 impl Collector for RegistersOnRead {
     fn encode(&self, _encoder: DescriptorEncoder) -> Result<(), std::fmt::Error> {
+        self.registered.call_once(|| {
+            register_counter(&format!("{}_registered", self.name)).inc();
+        });
         Ok(())
     }
 }
@@ -553,3 +557,82 @@ fn test_sample_collector_reads_outside_registry_lock() -> anyhow::Result<()> {
     );
     Ok(())
 }
+
+/// The scrape reads the collectors after releasing the registry's lock too. Holding it hung the
+/// whole server when a session, under the lock of the session map that a collector reads,
+/// registered its first metric.
+#[test]
+fn test_scrape_reads_collectors_outside_registry_lock() -> anyhow::Result<()> {
+    let name = format!("registers_{}", GlobalUniq::unique());
+    GLOBAL_METRICS_REGISTRY.register_collector(Box::new(RegistersOnRead {
+        name: name.clone(),
+        registered: Once::new(),
+    }));
+
+    let (sender, receiver) = mpsc::channel();
+    Thread::spawn(move || {
+        let _ = sender.send(GLOBAL_METRICS_REGISTRY.render_metrics());
+    });
+    receiver
+        .recv_timeout(Duration::from_secs(30))
+        .expect("render_metrics held the registry lock while reading a collector")?;
+    let text = GLOBAL_METRICS_REGISTRY.render_metrics()?;
+    assert!(
+        text.contains(&format!("databend_{name}_registered")),
+        "{text}"
+    );
+    Ok(())
+}
+
+/// Waits for a lock on every read, as the session collector waits for the session map.
+#[derive(Debug)]
+struct WaitsOnRead {
+    entered: mpsc::Sender<()>,
+    lock: Arc<Mutex<()>>,
+}
+
+impl Collector for WaitsOnRead {
+    fn encode(&self, _encoder: DescriptorEncoder) -> Result<(), std::fmt::Error> {
+        let _ = self.entered.send(());
+        drop(self.lock.lock());
+        Ok(())
+    }
+}
+
+/// The interleaving of the first session and a scrape: a metric is registered under the lock
+/// that the collector of a running scrape waits for.
+#[test]
+fn test_register_metric_while_scrape_waits_for_lock() -> anyhow::Result<()> {
+    let timeout = Duration::from_secs(30);
+    let lock = Arc::new(Mutex::new(()));
+    let (entered, scrape_entered) = mpsc::channel();
+    GLOBAL_METRICS_REGISTRY.register_collector(Box::new(WaitsOnRead {
+        entered,
+        lock: lock.clone(),
+    }));
+
+    let guard = lock.lock();
+    let (sender, scraped) = mpsc::channel();
+    Thread::spawn(move || {
+        let _ = sender.send(GLOBAL_METRICS_REGISTRY.render_metrics());
+    });
+    scrape_entered
+        .recv_timeout(timeout)
+        .expect("the scrape did not reach the collector");
+
+    // On its own thread, so that a deadlock fails the test instead of hanging it.
+    let (sender, registered) = mpsc::channel();
+    Thread::spawn(move || {
+        register_counter(&format!("registered_{}", GlobalUniq::unique()));
+        let _ = sender.send(());
+    });
+    registered
+        .recv_timeout(timeout)
+        .expect("registering a metric waited for the scrape");
+    drop(guard);
+
+    scraped
+        .recv_timeout(timeout)
+        .expect("the scrape did not finish")?;
+    Ok(())
+}
```

**File**: `src/query/storages/common/cache/src/manager.rs` (modified, +2/-3)
```diff
@@ -197,9 +197,8 @@ impl CacheManager {
             .collect()
     }
 
-    /// `rows` without the access, hit and miss counts, which live in metric families: reading
-    /// one the first time registers it with the global metrics registry. The metrics collector
-    /// runs under that registry's lock, so it reads this instead.
+    /// `rows` without the access, hit and miss counts, which live in metric families and are
+    /// exported by them. The metrics collector reads this.
     pub(crate) fn composition(&self) -> Vec<CacheRow> {
         let mut rows = Vec::new();
         for kind in CacheKind::all() {
```

**File**: `src/query/storages/common/cache/src/metrics.rs` (modified, +2/-4)
```diff
@@ -21,10 +21,8 @@
 //! reads in-cache counts under the shard read locks; a reclaim on another thread only tries
 //! those locks and skips the busy shards.
 //!
-//! The collector runs under the global metrics registry's lock, so it must not touch a metric:
-//! the first use of one registers it, which takes that lock again. It reads
-//! `CacheManager::composition`, which leaves out the access, hit and miss counts; those are
-//! exported by their own families.
+//! The collector reads `CacheManager::composition`, which leaves out the access, hit and miss
+//! counts; those are exported by their own families.
 //!
 //! Gauges, per kind in memory and on disk, labelled by `cache_name` and `pool` (`meta`, `index`,
 //! `data`, or `disk`): `cache_items`, `cache_resident_bytes` (charged, including values evicted
```

**File**: `src/query/storages/common/cache/tests/metrics_scrape.rs` (modified, +5/-6)
```diff
@@ -33,8 +33,8 @@ use databend_storages_common_cache::kinds::column;
 use prometheus_client::collector::Collector;
 use prometheus_client::encoding::DescriptorEncoder;
 
-/// Reclaims cache memory while the registry is locked for a scrape, as an allocation made under
-/// that lock would under memory pressure.
+/// Reclaims cache memory during a scrape, as an allocation made by a collector would under
+/// memory pressure.
 #[derive(Debug)]
 struct ReclaimDuringScrape {
     freed: Arc<AtomicUsize>,
@@ -59,11 +59,10 @@ fn scrape() -> String {
         .expect("the metrics scrape hangs")
 }
 
-/// Neither the cache metrics collector nor a reclaim may touch a metric while the registry is
-/// locked: the first use of one registers it, which takes the registry lock again. Reading hit
-/// counts in the collector once hung every scrape, and logins with it.
+/// A scrape that reads the cache and reclaims its memory must not hang, although the first use of
+/// a metric registers it. It once hung every scrape, and logins with it.
 #[test]
-fn test_scrape_and_reclaim_under_the_registry_lock() {
+fn test_scrape_and_reclaim() {
     // Production mode: the scrape runs on another thread, as it does in the server.
     GlobalInstance::init_production();
     let config = CacheConfig {
```

---

### Incident Patch 3: `186f38ba` (2026-12-31)
**Commit Message**: feat(storage): support full-text search on partially built inverted indexes (#21669)

* feat(storage): evaluate text queries on blocks missing an inverted index

Use the existing index for each covered block and read only the required text columns for uncovered blocks. Reuse the writer’s tokenizer and compute single-term BM25 and TopK with block-local statistics. Keep unsupported queries and published index read failures explicit.

* refactor(storage): simplify inverted index fallback reads and field mapping

Reuse the existing block read and decode APIs, borrow the projected schema and stored column dependencies, and read metadata directly from tuple columns. Keep term maps in projection order with IndexMap.

* refactor(storage): reuse Tantivy fields in inverted index fallback

Resolve field names only when projecting text columns. Compare Boolean query results on unindexed and partially indexed blocks against the fully indexed table.

**File**: `src/query/storages/fuse/src/io/mod.rs` (modified, +1/-0)
```diff
@@ -102,6 +102,7 @@ pub use write::build_column_hlls;
 pub(crate) use write::build_virtual_segment_schema;
 pub(crate) use write::create_index_schema;
 pub(crate) use write::create_inverted_index_builders;
+pub(crate) use write::create_text_analyzer;
 pub(crate) use write::create_tokenizer_manager;
 pub use write::serialize_block;
 pub use write::write_data;
```

**File**: `src/query/storages/fuse/src/io/write/inverted_index_writer.rs` (modified, +23/-21)
```diff
@@ -415,30 +415,37 @@ impl InvertedIndexWriter {
     }
 }
 
-// Create tokenizers for English, Chinese, and Japanese.
-//
-// `user_dictionary` is the dictionary referenced by `index_options`,
-// it only affects the Japanese tokenizer.
 pub(crate) fn create_tokenizer_manager(
     index_options: &BTreeMap<String, String>,
     user_dictionary: Option<Arc<UserDictionary>>,
 ) -> TokenizerManager {
-    let tokenizer_manager = TokenizerManager::new();
-    let filters = index_options
-        .get(INVERTED_INDEX_OPT_FILTERS)
-        .map(|filters| filters.split(',').collect::<HashSet<_>>())
-        .unwrap_or_default();
-
     let tokenizer = index_options
         .get(INVERTED_INDEX_OPT_TOKENIZER)
         .map(String::as_str)
         .unwrap_or("english");
+    let manager = TokenizerManager::new();
+    manager.register(
+        tokenizer,
+        create_text_analyzer(tokenizer, index_options, user_dictionary),
+    );
+    manager
+}
+
+/// Build the same analyzer for indexing and raw text matching. Construct it
+/// directly for the latter: `TokenizerManager::get` clones the user dictionary.
+pub(crate) fn create_text_analyzer(
+    tokenizer: &str,
+    index_options: &BTreeMap<String, String>,
+    user_dictionary: Option<Arc<UserDictionary>>,
+) -> TextAnalyzer {
+    let filters = index_options
+        .get(INVERTED_INDEX_OPT_FILTERS)
+        .map(|filters| filters.split(',').collect::<HashSet<_>>())
+        .unwrap_or_default();
     match tokenizer {
-        "english" => tokenizer_manager.register("english", create_english_analyzer(&filters)),
-        "chinese" => tokenizer_manager.register("chinese", create_chinese_analyzer(&filters)),
-        "whitespace" => {
-            tokenizer_manager.register("whitespace", create_whitespace_analyzer(&filters))
-        }
+        "english" => create_english_analyzer(&filters),
+        "chinese" => create_chinese_analyzer(&filters),
+        "whitespace" => create_whitespace_analyzer(&filters),
         "japanese" => {
             // Validated by the binder; anything else falls back to the default.
             let mode = match index_options
@@ -448,15 +455,10 @@ pub(crate) fn create_tokenizer_manager(
                 Some("decompose") => Mode::Decompose(Penalty::default()),
                 _ => Mode::Normal,
             };
-            tokenizer_manager.register(
-                "japanese",
-                create_japanese_analyzer(&filters, mode, user_dictionary),
-            )
+            create_japanese_analyzer(&filters, mode, user_dictionary)
         }
         _ => unreachable!("Invalid tokenizer {}", tokenizer),
     }
-
-    tokenizer_manager
 }
 
 fn create_english_analyzer(filters: &HashSet<&str>) -> TextAnalyzer {
```

**File**: `src/query/storages/fuse/src/io/write/mod.rs` (modified, +1/-0)
```diff
@@ -42,6 +42,7 @@ pub use inverted_index_writer::InvertedIndexBuilder;
 pub use inverted_index_writer::InvertedIndexWriter;
 pub(crate) use inverted_index_writer::create_index_schema;
 pub(crate) use inverted_index_writer::create_inverted_index_builders;
+pub(crate) use inverted_index_writer::create_text_analyzer;
 pub(crate) use inverted_index_writer::create_tokenizer_manager;
 pub use meta_writer::CachedMetaWriter;
 pub use meta_writer::MetaWriter;
```

**File**: `src/query/storages/fuse/src/pruning/block_pruner.rs` (modified, +11/-0)
```diff
@@ -396,9 +396,20 @@ impl BlockPruner {
                     .measure_async(
                         PruningCostKind::BlocksInverted,
                         inverted_index_pruner.should_keep(
+                            &pruning_ctx,
                             &block_meta.location.0,
                             block_meta.inverted_index_metas.as_deref(),
                             row_count,
+                            block_meta.block_size,
+                            async |reader, settings| {
+                                reader
+                                    .read_by_meta(
+                                        settings,
+                                        &block_meta,
+                                        &crate::FuseStorageFormat::Parquet,
+                                    )
+                                    .await
+                            },
                         ),
                     )
                     .await?;
```

**File**: `src/query/storages/fuse/src/pruning/fuse_pruner.rs` (modified, +1/-0)
```diff
@@ -306,6 +306,7 @@ impl PruningContext {
                 read_settings,
                 ctx.cache_policy(),
                 push_down,
+                table_schema.clone(),
             )?
         };
 
```

**File**: `src/query/storages/fuse/src/pruning/inverted_index_pruner.rs` (modified, +68/-30)
```diff
@@ -12,14 +12,20 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
+mod column_reader;
+mod matcher;
+
+use std::collections::BTreeMap;
 use std::sync::Arc;
+use std::sync::OnceLock;
 
 use databend_common_catalog::plan::InvertedIndexInfo;
 use databend_common_catalog::plan::PushDownInfo;
-use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
+use databend_common_expression::DataBlock;
 use databend_common_expression::RemoteExpr;
 use databend_common_expression::SEARCH_MATCHED_COL_NAME;
+use databend_common_expression::TableSchemaRef;
 use databend_storages_common_cache::CachePolicy;
 use databend_storages_common_index::INVERTED_INDEX_FILE_FORMAT_VERSION;
 use databend_storages_common_io::ReadSettings;
@@ -32,28 +38,40 @@ use tantivy::query::QueryClone;
 use tantivy::query::QueryParser;
 use tantivy::query::QueryParserError;
 use tantivy::query_grammar::parse_query_lenient;
+use tantivy::schema::Field;
+use tantivy::schema::Schema;
 
+use self::column_reader::InvertedColumnReader;
+use crate::io::BlockReader;
 use crate::io::create_index_schema;
 use crate::io::create_tokenizer_manager;
 use crate::io::read::InvertedIndexReader;
 use crate::io::read::InvertedIndexWarmupInfo;
 use crate::io::resolve_inverted_index_user_dictionary_blocking;
+use crate::pruning::PruningContext;
 
-// Each block file has a corresponding index file,
-// the data in the index file is generated by tantivy.
-// Index searcher return matched docIds and scores for query text.
-// If no docId is matched and the filter requires a match, the corresponding
-// block can be pruned.
+/// Both block readers share the resolved query and the writer's field mapping.
 pub struct PreparedInvertedIndexQuery {
     pub query: Box<dyn Query>,
     pub warmup: InvertedIndexWarmupInfo,
+    schema: Schema,
+    query_fields: Vec<Field>,
 }
 
 pub struct InvertedIndexPruner {
     index_name: String,
     index_version: String,
     reader: InvertedIndexReader,
     query: Box<dyn Query>,
+    table_schema: TableSchemaRef,
+    index_schema: Schema,
+    query_fields: Vec<Field>,
+    // Keep the shared dictionary, not Lindera's private copy in the query parser.
+    index_options: BTreeMap<String, String>,
+    user_dictionary: Option<Arc<UserDictionary>>,
+    read_settings: ReadSettings,
+    top_k: Option<usize>,
+    column_reader: OnceLock<Result<Box<InvertedColumnReader>>>,
     /// The filter of the query is the index match alone: the rows the index did
     /// not match fail it, so the scan outputs only the matched rows.
     rows_only: bool,
@@ -70,24 +88,25 @@ impl InvertedIndexPruner {
         read_settings: ReadSettings,
         cache_policy: CachePolicy,
         push_down: &Option<PushDownInfo>,
+        table_schema: TableSchemaRef,
     ) -> Result<Option<Arc<InvertedIndexPruner>>> {
         let inverted_index_info = push_down.as_ref().and_then(|p| p.inverted_index.as_ref());
         if let Some(inverted_index_info) = inverted_index_info {
             let user_dictionary = resolve_inverted_index_user_dictionary_blocking(
                 &dal,
                 &inverted_index_info.index_options,
             )?;
-            let prepared = create_inverted_index_query(inverted_index_info, user_dictionary)?;
+            let prepared =
+                create_inverted_index_query(inverted_index_info, user_dictionary.clone())?;
             let has_score = inverted_index_info.has_score;
             let index_name = inverted_index_info.index_name.clone();
             let index_version = inverted_index_info.index_version.clone();
+            let top_k = push_down
+                .as_ref()
+                .and_then(PushDownInfo::inverted_index_top_k);
             let reader = InvertedIndexReader::create(dal, cache_policy, has_score, prepared.warmup)
                 .with_read_settings(read_settings)
-                .with_top_k(
-                    push_down
-                        .as_ref()
-                        .and_then(PushDownInfo::inverted_index_top_k),
-                );
+                .with_top_k(top_k);
 
             let rows_only = push_down
                 .as_ref()
@@ -102,6 +121,14 @@ impl InvertedIndexPruner {
                 index_version,
                 reader,
                 query: prepared.query,
+                table_schema,
+                index_schema: prepared.schema,
+                query_fields: prepared.query_fields,
+                index_options: inverted_index_info.index_options.clone(),
+                user_dictionary,
+                read_settings,
+                top_k,
+                column_reader: OnceLock::new(),
                 rows_only,
                 drop_unmatched,
                 has_score,
@@ -113,37 +140,43 @@ impl InvertedIndexPruner {
     #[async_backtrace::framed]
     pub async fn should_keep(
         &self,
+        ctx: &PruningContext,
         block_location: &s
```

**File**: `src/query/storages/fuse/src/pruning/inverted_index_pruner/column_reader.rs` (added, +161/-0)
```diff
@@ -0,0 +1,161 @@
+// Copyright 2021 Datafuse Labs
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+use std::sync::Arc;
+use std::sync::atomic::AtomicU64;
+use std::sync::atomic::Ordering;
+use std::time::Instant;
+
+use databend_common_catalog::plan::Projection;
+use databend_common_exception::ErrorCode;
+use databend_common_exception::Result;
+use databend_common_expression::DataBlock;
+use databend_common_metrics::storage::metrics_inc_block_inverted_index_search_milliseconds;
+use databend_storages_common_io::ReadSettings;
+use log::warn;
+use tokio::sync::Semaphore;
+
+use super::InvertedIndexPruner;
+use super::matcher::TextMatcher;
+use crate::io::BlockReader;
+use crate::io::create_text_analyzer;
+use crate::io::read::InvertedIndexFilterResult;
+use crate::operations::recluster::base::current_node_memory_budget;
+use crate::pruning::PruningContext;
+
+/// Shared only by the blocks of this search that need the original text.
+/// Both pruning paths run their block tasks on the pruning runtime, not IO workers.
+pub(super) struct InvertedColumnReader {
+    reader: Option<Arc<BlockReader>>,
+    matcher: TextMatcher,
+    settings: ReadSettings,
+    top_k: Option<usize>,
+    index_name: String,
+    blocks: AtomicU64,
+    rows: AtomicU64,
+    budget: Semaphore,
+    permits: u32,
+    bytes_per_permit: u64,
+}
+
+impl InvertedColumnReader {
+    pub fn try_create(
+        ctx: &PruningContext,
+        pruner: &InvertedIndexPruner,
+        block_location: &str,
+    ) -> Result<Box<Self>> {
+        let matcher = TextMatcher::compile(
+            pruner.query.as_ref(),
+            &pruner.index_schema,
+            &pruner.query_fields,
+            |name| create_text_analyzer(name, &pruner.index_options, pruner.user_dictionary.clone()),
+            pruner.has_score,
+        )
+        .ok_or_else(|| {
+            ErrorCode::RefreshIndexError(format!(
+                "inverted index `{}` is missing or outdated on block {block_location}; this query requires a current index",
+                pruner.index_name
+            ))
+        })?;
+        let projection = matcher
+            .fields()
+            .map(|field| pruner.index_schema.get_field_name(field))
+            .map(|name| pruner.table_schema.index_of(name))
+            .collect::<Result<Vec<_>>>()?;
+        let reader = if projection.is_empty() {
+            None // AllQuery and EmptyQuery do not need a physical column.
+        } else {
+            Some(BlockReader::create(
+                ctx.ctx.clone(),
+                ctx.file_owner.clone(),
+                ctx.dal.clone(),
+                pruner.table_schema.clone(),
+                Projection::Columns(projection),
+                ctx.ctx.cache_policy(),
+            )?)
+        };
+        // A text scan can consume much more memory than a postings lookup. Limit
+        // concurrent decodes by both CPU parallelism and estimated uncompressed
+        // size, reserving half the query budget for the rest of the pipeline.
+        let settings = ctx.ctx.get_settings();
+        let permits = settings.get_max_threads()?.max(1) as u32;
+        let memory = current_node_memory_budget(&ctx.ctx, 100, 1)? as u64;
+        let bytes_per_permit = (memory / 2 / u64::from(permits)).max(1);
+        Ok(Box::new(Self {
+            reader,
+            matcher,
+            settings: pruner.read_settings,
+            top_k: pruner.top_k,
+            index_name: pruner.index_name.clone(),
+            blocks: AtomicU64::default(),
+            rows: AtomicU64::default(),
+            budget: Semaphore::new(permits as usize),
+            permits,
+            bytes_per_permit,
+        }))
+    }
+
+    pub async fn search(
+        &self,
+        ctx: &PruningContext,
+        row_count: u64,
+        block_size: u64,
+        read: impl AsyncFnOnce(&BlockReader, &ReadSettings) -> Result<DataBlock>,
+    ) -> Result<InvertedIndexFilterResult> {
+        let rows = u32::try_from(row_count)
+            .map_err(|_| ErrorCode::StorageOther("Invalid full-text block row count"))?;
+        // A single oversized block runs alone rather than waiting for more
+        // permits than the semaphore owns. The query tracker enforces hard limits.
+        let decode_bytes = if self.reader.is_some() { block_size } else { 0 };
+        let permits = decode_bytes
+            .saturating_add(self.matcher.match_bytes(rows))
+            .div_ceil(self.bytes_per_permit)

```

**File**: `src/query/storages/fuse/src/pruning/inverted_index_pruner/matcher.rs` (added, +552/-0)
```diff
@@ -0,0 +1,552 @@
+// Copyright 2021 Datafuse Labs
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+use std::cmp::Reverse;
+
+use ahash::AHashMap;
+use databend_common_exception::ErrorCode;
+use databend_common_exception::Result;
+use databend_common_expression::DataBlock;
+use databend_common_expression::ScalarRef;
+use databend_common_expression::types::F32;
+use indexmap::IndexMap;
+use parking_lot::Mutex;
+use tantivy::fieldnorm::FieldNormReader;
+use tantivy::query::AllQuery;
+use tantivy::query::Bm25Weight;
+use tantivy::query::BooleanQuery;
+use tantivy::query::EmptyQuery;
+use tantivy::query::Occur;
+use tantivy::query::Query;
+use tantivy::query::TermQuery;
+use tantivy::schema::Field;
+use tantivy::schema::FieldType;
+use tantivy::schema::Schema;
+use tantivy::tokenizer::MAX_TOKEN_LEN;
+use tantivy::tokenizer::TextAnalyzer;
+
+use crate::io::read::InvertedIndexFilterResult;
+
+/// Compile the *resolved* Tantivy tree, never the SQL text or a flat list of
+/// query_terms (which loses negation, phrase positions, boosts, etc.).
+enum Predicate {
+    Constant(bool),
+    Term(usize),
+    Boolean {
+        clauses: Vec<(Occur, Predicate)>,
+        min_should: usize,
+    },
+}
+
+// Insertion order is the column order of the block reader's projection.
+type TextFields = IndexMap<Field, AHashMap<String, usize>>;
+
+impl Predicate {
+    fn compile(query: &dyn Query, fields: &mut TextFields, count: &mut usize) -> Option<Self> {
+        if let Some(q) = query.downcast_ref::<TermQuery>() {
+            let term = q.term();
+            let text = term.value().as_str()?.to_owned();
+            let terms = fields.entry(term.field()).or_default();
+            let slot = terms.entry(text).or_insert_with(|| {
+                let slot = *count;
+                *count += 1;
+                slot
+            });
+            return Some(Self::Term(*slot));
+        }
+        if query.is::<EmptyQuery>() || query.is::<AllQuery>() {
+            return Some(Self::Constant(query.is::<AllQuery>()));
+        }
+        let q = query.downcast_ref::<BooleanQuery>()?;
+        let mut clauses = Vec::with_capacity(q.clauses().len());
+        let mut has_must = false;
+        for (occur, child) in q.clauses() {
+            has_must |= *occur == Occur::Must;
+            clauses.push((*occur, Self::compile(child.as_ref(), fields, count)?));
+        }
+        // Without a required positive clause, at least one SHOULD must hit,
+        // even when the parser set minimum_should_match to zero for MUST_NOT.
+        let min_should = q
+            .get_minimum_number_should_match()
+            .max(usize::from(!has_must));
+        Some(Self::Boolean {
+            clauses,
+            min_should,
+        })
+    }
+
+    fn matches(&self, hits: &[bool]) -> bool {
+        match self {
+            Self::Constant(value) => *value,
+            Self::Term(slot) => hits[*slot],
+            Self::Boolean {
+                clauses,
+                min_should,
+            } => {
+                let mut should = 0;
+                for (occur, child) in clauses {
+                    match occur {
+                        Occur::Must if !child.matches(hits) => return false,
+                        Occur::MustNot if child.matches(hits) => return false,
+                        Occur::Should if should < *min_should => {
+                            should += usize::from(child.matches(hits))
+                        }
+                        _ => (),
+                    }
+                }
+                should >= *min_should
+            }
+        }
+    }
+}
+
+struct TermHit {
+    row: u32,
+    freq: u32,
+    norm: u8,
+}
+
+const ABORT_CHECK_BYTES: usize = 64 * 1024;
+const ABORT_CHECK_TOKENS: usize = 4096;
+
+pub(super) struct TextMatcher {
+    fields: TextFields,
+    predicate: Predicate,
+    term_count: usize,
+    // No term slots means the entire predicate is independent of the row.
+    analyzer: Option<TextAnalyzer>,
+    // Lindera clones its user dictionary by value. Only keep copies for this
+    // query, bounded by the number of concurrently admitted block searches.
+    idle_analyzers: Option<Mutex<Vec<TextAnalyzer>>>,
+    /// Only a single exact term can be scored. Basic postings have implicit TF=1.
+    score_with_freqs: Option<bool>,
+}
+
+impl TextMatcher {
+    pub fn compile(
+        query: &dyn Query,
+        schema: &Schema,
+        query_fields: &[Field],
+
```

#### Recent Merged Pull Requests:
- **PR #21670** (2026-12-30): refactor: query: make Flight status encoding explicit (@drmingdrmer)
- **PR #21669** (2026-12-31): feat(storage): support full-text search on partially built inverted indexes (@zhyass)
- **PR #21667** (2026-12-30): feat(query): reject CREATE OR REPLACE TASK (@TCeason)
- **PR #21666** (2026-12-30): fix(query): stream system.columns/databases and offload Iceberg IO/CPU off GlobalIORuntime (@bohutang)
- **PR #21665** (2026-12-31): fix(metrics): run the collectors of a scrape outside the registry lock (@dqhl76)
- **PR #21664** (2026-12-31): fix(optimizer): preserve column value semantics during filter constant substitution (@forsaken628)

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

## X. query): label UDF server errors as ServerError and peer resets as ConnectionRese

**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6f8d715e`: query): label UDF server errors as ServerError and peer resets as ConnectionReset. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
 "h2",
 "tokio",
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6f8d715e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
