# Domain I — Content & Information Intelligence: Content & Information Intelligence: databendlabs-databend-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs-databend-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T06:19:26.759Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-databendlabs-databend-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs-databend-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T06:19:26.759Z`  
> **Learning ID**: `LEARN-EVO-databendlabs-databend-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from databendlabs-databend-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/databendlabs-databend-learnings.md`  
> **Source**: github ([https://github.com/databendlabs/databend](https://github.com/databendlabs/databend))  
> **Source Version**: `79c75085`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T06:19:18.282Z  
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
> **Harvest Timestamp**: 2026-12-25T06:19:18.276Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `databendlabs/databend`
- **Description**: Data Agent Ready Warehouse : One for  Analytics, Search, Agent.  — rebuilt from scratch. Unified architecture on your S3.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9543 stars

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

### Core Architecture Module: `src/bendsave/src/utils.rs`
```
// Copyright 2023 Databend Cloud
//
// Licensed under the Elastic License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     https://www.elastic.co/licensing/elastic-license
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use anyhow::Result;
use futures::SinkExt;
use futures::StreamExt;
use log::info;
use opendal::Operator;

/// The backup path for databend meta.
pub static DATABEND_META_BACKUP_PATH: &str = "databend_meta.db";

/// Copy the entire storage from one operator to another.
pub async fn storage_copy(src: Operator, dst: Operator) -> Result<()> {
    let mut list = src.lister_with("/").recursive(true).await?;
    while let Some(entry) = list.next().await.transpose()? {
        if entry.metadata().is_dir() {
            continue;
        }

        let src_meta = src.stat(entry.path()).await?;

        // Skip if the file is already exists.
        if let Ok(dst_meta) = dst.stat(entry.path()).await {
            if src_meta.content_length() == dst_meta.content_length()
                && src_meta.etag() == dst_meta.etag()
            {
                continue;
            }
        }

        let mut stream = src
            .reader_with(entry.path())
            .chunk(8 * 1024 * 1024)
            .await?
            .into_bytes_stream(..)
            .await?;

        let mut file = dst
            .writer_with(entry.path())
            .chunk(8 * 1024 * 1024)
            .await?
            .into_bytes_sink();
        file.send_all(&mut stream).await?;
        file.close().await?;
        info!("file {} has been copied", entry.path());
    }
    info!("storage copy has been finished");
    Ok(())
}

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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #21603** (2026-12-24): **ci(release): start minio before the release sqllogic test**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  - #21545 pointed the CI deployment `[storage]` at minio on `127.0.0.1:9900` and started minio from `setup_test`. - The Release workflow runs `ci-run-sqllogic-tests.sh base` directly without `setup_test`, so databend-query fails its storage check (`StorageUnavailable`, code 3901) and `Basic Sqllogic Test` fails on both architectures. - This PR runs `setup_minio` before that step in the `query` build group.  | | `main` | This PR | |---|---|---| | Release `Basic Sqllogic Test` | query fails to start: `127.0.0.1:9900` unreachable | minio starts first, query starts on it | | `tools` build group | no test | unchanged, no minio |  ## Tests  - [ ] Unit Test - [ ] Logic Test - [ ] Benchmark Test - [x] No Test - Workflow-only change; the next Release run exercises it.  ## Type of change  <!-- Select all that apply. --> - [x] Bug fix - [ ] Feature or behavior change - [ ] Performance improvement - [ ] Refactor or cleanup - [x] Tests, CI, or build - [ ] Dependency or tooling update - [ ] Documentation - [ ] Other — describe in Summary  ## Compatibility  - [ ] Breaking change — describe the impact and migration in Summary  ## Harden Review  Before merge, review the PR using the [Harden skill](https://github.com/evotai/evot-skills/blob/main/skills/harden/SKILL.md). Record the result below.  - [ ] Passed (no open P0 or P1 issues) - Models: None  ## AI assistance  - AI usage: Agent d

- **Issue #21601** (2026-12-24): **fix(storage): keep native operator presign on GlobalQueryRuntime**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  Follow-up to #21593: routes OpenDAL `RuntimeLayer::presign` onto `GlobalQueryRuntime` (when initialized) instead of bouncing native S3/GCS/OSS/COS URL signing back onto `GlobalIORuntime`, keeping batch HMAC/RSA signing off storage I/O workers while leaving regular storage I/O (`read`/`write`/`list`/`stat`/`delete`) on `GlobalIORuntime`.  ### Execution Paths (main vs this PR)  ```text SQL: SELECT get_presigned_url(@my_stage, f.name, 600) FROM list_stage('@my_stage/') AS f Scale: 65,536 distinct paths in one batch on native S3/GCS backend  main:    QueryRuntime(batch) -> RuntimeLayer::presign -> spawn(IO-worker) x65k [CPU on IO] this PR: QueryRuntime(batch) -> RuntimeLayer::presign -> inline(QueryRuntime)  [0 IO hops] ```  ### `main` vs `This PR`  | Dimension | `main` | **This PR** | |---|---|---| | Native `op.presign_*` runtime | `RuntimeAccessor::presign` respawns onto `GlobalIORuntime` (undoes outer offload) | Runs inline on `GlobalQueryRuntime` (or offloads there when called from `GlobalIORuntime`) | | Cross-runtime spawns per 65k batch | 65,536 spawns back to `GlobalIORuntime` | **0** extra spawns | | Storage I/O (`read`/`write`/`list`/`stat`/`delete`) | Routed to `GlobalIORuntime` | Unchanged (`GlobalIORuntime`) | | Fallback without `GlobalQueryRuntime` | Routed to `GlobalIORuntime` | Unchanged (`GlobalIORuntime`) |  ## Tests  - [x] Unit Test - [ ] Logic Test - [ 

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

### Incident Patch 1: `79c75085` (2026-12-25)
**Commit Message**: fix(query): bloom pruning casts `date = <TIMESTAMP>` constants in the session time zone (#21578)

For `CAST(date_col AS TIMESTAMP) = <TIMESTAMP>`, the bloom pruner probes
the filter with the constant cast back to DATE. It computed that cast with
`FunctionContext::default()` (UTC), while the filter casts the column in
the session time zone. East of UTC the probe looked for the previous day,
so the block holding the matching date was pruned: SELECT returned no
rows and DELETE/UPDATE affected 0 rows.

Pass the pruner's function context to the bloom index visitors and use it
for the inverse cast and the domain check.

Fixes #21164

**File**: `src/query/storages/common/index/src/bloom_index.rs` (modified, +39/-24)
```diff
@@ -411,6 +411,7 @@ impl BloomIndex {
         };
         let (expr, domains) = Self::rewrite_expr_all(
             indexes,
+            &first.func_ctx,
             expr,
             eq_scalar_map,
             like_scalar_map,
@@ -446,6 +447,7 @@ impl BloomIndex {
     ) -> Result<(Expr<String>, HashMap<String, Domain>)> {
         Self::rewrite_expr_all(
             std::slice::from_ref(self),
+            &self.func_ctx,
             expr,
             eq_scalar_map,
             like_scalar_map,
@@ -457,6 +459,7 @@ impl BloomIndex {
 
     fn rewrite_expr_all(
         indexes: &[BloomIndex],
+        func_ctx: &FunctionContext,
         expr: Expr<String>,
         eq_scalar_map: &HashMap<Scalar, u64>,
         like_scalar_map: &NgramLikeScalarMap,
@@ -498,6 +501,7 @@ impl BloomIndex {
         let visitor = RewriteVisitor {
             new_col_id: 1,
             indexes,
+            func_ctx,
             data_schema,
             eq_scalar_map,
             like_scalar_map,
@@ -792,11 +796,13 @@ impl BloomIndex {
 
     /// Find all columns that can be use for index in the expression.
     pub fn filter_index_field(
+        func_ctx: &FunctionContext,
         expr: &Expr<String>,
         bloom_fields: Vec<TableField>,
         ngram_fields: Vec<TableField>,
     ) -> Result<BloomIndexResult> {
         let mut visitor = Visitor(ShortListVisitor {
+            func_ctx,
             bloom_fields,
             ngram_fields,
             bloom_founds: Vec::new(),
@@ -1601,6 +1607,9 @@ trait EqVisitor {
 struct RewriteVisitor<'a> {
     new_col_id: usize,
     indexes: &'a [BloomIndex],
+    /// The session's context, so that the inverse cast of a constant agrees with the
+    /// cast the filter applies to the column (`DATE` to `TIMESTAMP` depends on the time zone).
+    func_ctx: &'a FunctionContext,
     data_schema: TableSchemaRef,
     eq_scalar_map: &'a HashMap<Scalar, u64>,
     like_scalar_map: &'a NgramLikeScalarMap,
@@ -1755,7 +1764,7 @@ impl EqVisitor for RewriteVisitor<'_> {
         if ConstantFolder::<String>::fold_with_domain(
             Cow::Borrowed(cast),
             self.domains,
-            &FunctionContext::default(),
+            self.func_ctx,
             &BUILTIN_FUNCTIONS,
         )
         .1
@@ -1764,11 +1773,7 @@ impl EqVisitor for RewriteVisitor<'_> {
             return Ok(ControlFlow::Break(None));
         }
 
-        let Some(s) = cast_const(
-            &FunctionContext::default(),
-            src_type.to_owned(),
-            constant.clone(),
-        ) else {
+        let Some(s) = cast_const(self.func_ctx, src_type.to_owned(), constant.clone()) else {
             return Ok(ControlFlow::Break(None));
         };
         if s.is_null() {
@@ -1790,7 +1795,9 @@ impl EqVisitor for RewriteVisitor<'_> {
     }
 }
 
-struct ShortListVisitor {
+struct ShortListVisitor<'a> {
+    /// See `RewriteVisitor::func_ctx`.
+    func_ctx: &'a FunctionContext,
     bloom_fields: Vec<TableField>,
     ngram_fields: Vec<TableField>,
     bloom_founds: Vec<TableField>,
@@ -1799,7 +1806,7 @@ struct ShortListVisitor {
     ngram_scalars: Vec<(usize, Scalar)>,
 }
 
-impl ShortListVisitor {
+impl ShortListVisitor<'_> {
     fn found_field<'a>(fields: &'a [TableField], name: &str) -> Option<(usize, &'a TableField)> {
         fields
             .iter()
@@ -1808,7 +1815,7 @@ impl ShortListVisitor {
     }
 }
 
-impl EqVisitor for ShortListVisitor {
+impl EqVisitor for ShortListVisitor<'_> {
     fn enter_target(
         &mut self,
         _: Span,
@@ -1863,11 +1870,7 @@ impl EqVisitor for ShortListVisitor {
                 return Ok(ControlFlow::Break(None));
             };
 
-            let Some(s) = cast_const(
-                &FunctionContext::default(),
-                src_type.to_owned(),
-                constant.clone(),
-            ) else {
+            let Some(s) = cast_const(self.func_ctx, src_type.to_owned(), constant.clone()) else {
                 return Ok(ControlFlow::Break(None));
             };
 
@@ -1885,11 +1888,7 @@ impl EqVisitor for ShortListVisitor {
                 return Ok(ControlFlow::Break(None));
             }
 
-            let Some(s) = cast_const(
-                &FunctionContext::default(),
-                src_type.to_owned(),
-                constant.clone(),
-            ) else {
+            let Some(s) = cast_const(self.func_ctx, src_type.to_owned(), constant.clone()) else {
                 return Ok(ControlFlow::Break(None));
             };
 
@@ -2188,8 +2187,13 @@ mod tests {
                 arr_c(Int64Type::from_data(ids), i64_ty.clone()),
                 col_ref.clone(),
             );
-            let found =
-                BloomIndex::filter_index_field(&e, schema.fields().clone(), vec![]).unwrap();
+            let found = BloomIndex::filter_index_field(
+                &FunctionContext::default(),
+                &e,
+                schema.fields().clone(),
+                vec![],
+            )
+  
```

**File**: `src/query/storages/common/index/tests/it/bloom_pruner.rs` (modified, +27/-7)
```diff
@@ -343,7 +343,13 @@ fn test_bloom_filter_casts_string_literal_to_integer_column_type() {
     let field = TableField::new("x", TableDataType::Number(NumberDataType::Int32));
     let expr = eq_expr_with_string_constant(column_type.clone(), "20240604");
 
-    let result = BloomIndex::filter_index_field(&expr, vec![field.clone()], vec![]).unwrap();
+    let result = BloomIndex::filter_index_field(
+        &FunctionContext::default(),
+        &expr,
+        vec![field.clone()],
+        vec![],
+    )
+    .unwrap();
 
     assert_eq!(result.bloom_fields, vec![field]);
     assert_eq!(result.bloom_scalars, vec![(
@@ -378,7 +384,9 @@ fn test_bloom_filter_does_not_cast_number_literal_to_string_column_type() {
     )
     .unwrap();
 
-    let result = BloomIndex::filter_index_field(&expr, vec![field], vec![]).unwrap();
+    let result =
+        BloomIndex::filter_index_field(&FunctionContext::default(), &expr, vec![field], vec![])
+            .unwrap();
 
     assert!(result.bloom_fields.is_empty());
     assert!(result.bloom_scalars.is_empty());
@@ -390,7 +398,9 @@ fn test_bloom_filter_does_not_cast_string_literal_to_float_column_type() {
     let field = TableField::new("x", TableDataType::Number(NumberDataType::Float64));
     let expr = eq_expr_with_string_constant(column_type, "0");
 
-    let result = BloomIndex::filter_index_field(&expr, vec![field], vec![]).unwrap();
+    let result =
+        BloomIndex::filter_index_field(&FunctionContext::default(), &expr, vec![field], vec![])
+            .unwrap();
 
     assert!(result.bloom_fields.is_empty());
     assert!(result.bloom_scalars.is_empty());
@@ -406,9 +416,13 @@ fn test_bloom_filter_rewrites_string_literal_integer_comparison() {
     let block = DataBlock::new_from_columns(vec![Int32Type::from_data(vec![1, 2])]);
     let expr = eq_expr_with_string_constant(column_type, "20240604");
 
-    let result =
-        BloomIndex::filter_index_field(&expr, bloom_columns.values().cloned().collect(), vec![])
-            .unwrap();
+    let result = BloomIndex::filter_index_field(
+        &FunctionContext::default(),
+        &expr,
+        bloom_columns.values().cloned().collect(),
+        vec![],
+    )
+    .unwrap();
     let mut eq_scalar_map = HashMap::<Scalar, u64>::new();
     for (_, scalar, ty) in result.bloom_scalars.into_iter() {
         eq_scalar_map.entry(scalar).or_insert_with_key(|scalar| {
@@ -977,7 +991,13 @@ fn eval_index_expr(
         .iter()
         .map(|arg| arg.field().clone())
         .collect::<Vec<_>>();
-    let result = BloomIndex::filter_index_field(&expr, bloom_fields, ngram_fields).unwrap();
+    let result = BloomIndex::filter_index_field(
+        &FunctionContext::default(),
+        &expr,
+        bloom_fields,
+        ngram_fields,
+    )
+    .unwrap();
 
     let mut eq_scalar_map = HashMap::<Scalar, u64>::new();
     for (_, scalar, ty) in result.bloom_scalars.into_iter() {
```

**File**: `src/query/storages/fuse/src/pruning/bloom_pruner.rs` (modified, +7/-3)
```diff
@@ -156,7 +156,7 @@ pub(crate) async fn should_prune_runtime_inlist_by_bloom_index(
         .filter(|field| BloomIndex::supported_type(field.data_type()))
         .cloned()
         .collect::<Vec<_>>();
-    let result = BloomIndex::filter_index_field(expr, bloom_fields, vec![])?;
+    let result = BloomIndex::filter_index_field(func_ctx, expr, bloom_fields, vec![])?;
     if result.bloom_fields.is_empty() {
         return Ok(false);
     }
@@ -273,8 +273,12 @@ impl BloomPrunerCreator {
         let bloom_column_fields = bloom_columns_map.values().cloned().collect::<Vec<_>>();
         let ngram_column_fields: Vec<TableField> =
             ngram_args.iter().map(|arg| arg.field().clone()).collect();
-        let mut result =
-            BloomIndex::filter_index_field(expr, bloom_column_fields, ngram_column_fields)?;
+        let mut result = BloomIndex::filter_index_field(
+            &func_ctx,
+            expr,
+            bloom_column_fields,
+            ngram_column_fields,
+        )?;
 
         if result.bloom_fields.is_empty() && result.ngram_fields.is_empty() {
             return Ok(None);
```

**File**: `tests/sqllogictests/suites/base/09_fuse_engine/09_0009_06_bloom_cast_session_timezone.test` (added, +74/-0)
```diff
@@ -0,0 +1,74 @@
+# Bloom pruning of `date_col = <TIMESTAMP>` probes the filter with the constant cast
+# back to DATE. That cast must use the session time zone, like the filter does.
+# East of UTC, the probe used to look for the previous day and skip the block that
+# holds the matching date. Issue #21164.
+
+statement ok
+DROP DATABASE IF EXISTS db_09_0009_06
+
+statement ok
+CREATE DATABASE db_09_0009_06
+
+statement ok
+USE db_09_0009_06
+
+statement ok
+SET timezone = 'Asia/Shanghai'
+
+statement ok
+CREATE TABLE t(id INT, d DATE)
+
+# Block 1 holds 2024-01-10 but not 2024-01-09; block 2 holds 2024-01-09.
+# Both blocks overlap in range, so only bloom pruning can tell them apart.
+statement ok
+INSERT INTO t SELECT number, add_days('2024-01-02'::DATE, (number * 2)::INT64) FROM numbers(30)
+
+statement ok
+INSERT INTO t SELECT number + 100, add_days('2023-12-01'::DATE, (number * 2 + 1)::INT64) FROM numbers(60)
+
+query IT
+SELECT id, d FROM t WHERE d = TIMESTAMP '2024-01-10 00:00:00'
+----
+4 2024-01-10
+
+query IT
+SELECT id, d FROM t WHERE d = to_timestamp('2024-01-10 00:00:00')
+----
+4 2024-01-10
+
+query I
+SELECT count(*) FROM t WHERE d IN (TIMESTAMP '2024-01-02 00:00:00', TIMESTAMP '2024-01-10 00:00:00')
+----
+2
+
+query IT
+SELECT id, d FROM t WHERE d::TIMESTAMP = TIMESTAMP '2024-01-12 00:00:00'
+----
+5 2024-01-12
+
+# A timestamp that is not midnight matches no date.
+query I
+SELECT count(*) FROM t WHERE d = TIMESTAMP '2024-01-10 08:00:00'
+----
+0
+
+query I
+UPDATE t SET id = 50 WHERE d = TIMESTAMP '2024-01-12 00:00:00'
+----
+1
+
+query I
+DELETE FROM t WHERE d = TIMESTAMP '2024-01-10 00:00:00'
+----
+1
+
+statement ok
+UNSET timezone
+
+query IT
+SELECT id, d FROM t WHERE d IN ('2024-01-10', '2024-01-12') ORDER BY id
+----
+50 2024-01-12
+
+statement ok
+DROP DATABASE db_09_0009_06
```

---

### Incident Patch 2: `19ddf87f` (2026-12-24)
**Commit Message**: fix(query): validate UDF results and enforce Arrow conversion rules by type and source (#21559)

* fix(query): check the shape of external UDF results

A UDF server or script runtime returns a record batch that the caller adds
to the input block as is, and later operators index it by the rows of that
block without bounds checks. Check that a server result has one column of
each declared return type and the number of rows it was called with, and
that a script result has a result column for every input row.

* fix(iceberg): declare the optional fields of inspect tables nullable

iceberg_snapshot and iceberg_manifest convert the batches iceberg-rust
scans into a schema written by hand, which declared fields not nullable
that iceberg-rust declares optional: parent_id, operation, manifest_list
and summary of a snapshot, and lower_bound and upper_bound of a partition
summary. The first snapshot has no parent, and a partition of only NULLs
has no bounds, so their NULLs were read as zeros and empty strings, and
are now rejected by the conversion. Declare these fields nullable, as
iceberg-rust does.

* fix(storage): read legacy Parquet extension types only from their own entries

Parquet fi

**File**: `src/common/storage/src/parquet.rs` (modified, +118/-30)
```diff
@@ -43,39 +43,52 @@ pub async fn read_parquet_schema_async_rs(
     infer_schema_with_extension(meta.file_metadata())
 }
 
+/// The extension types that Parquet files unloaded by Databend from #12002 until #16386 name in
+/// their key-value metadata, under the name of each column of such a type. Those files have no
+/// `ARROW:schema` that carries the types. The names are those files' format, so they are kept
+/// here as written then rather than taken from the extension types Databend writes now.
+const LEGACY_EXTENSION_TYPES: [&str; 6] = [
+    "EmptyArray",
+    "EmptyMap",
+    "Variant",
+    "Bitmap",
+    "Geometry",
+    "Geography",
+];
+
+/// The Arrow schema of a Parquet file with the extension types of Databend: those its
+/// `ARROW:schema` carries, and for a column without one, a legacy key-value entry named after
+/// the column whose value is one of [`LEGACY_EXTENSION_TYPES`]. Other key-value entries are the
+/// metadata of other writers, whatever their keys.
 pub fn infer_schema_with_extension(meta: &FileMetaData) -> Result<ArrowSchema> {
-    let mut arrow_schema = parquet_to_arrow_schema(meta.schema_descr(), meta.key_value_metadata())?;
-    // Convert data types to extension types using meta information.
-    // Mainly used for types such as Variant and Bitmap,
-    // as they have the same physical type as String.
-    if let Some(metas) = meta.key_value_metadata() {
-        let mut new_fields = Vec::with_capacity(arrow_schema.fields.len());
-        for field in arrow_schema.fields.iter() {
-            let mut new_field = field.clone();
-            for meta in metas {
-                match &meta.value {
-                    Some(ty) if field.name() == &meta.key => {
-                        let f = arrow_schema::Field::new(
-                            field.name(),
-                            field.data_type().clone(),
-                            field.is_nullable(),
-                        )
-                        .with_metadata(HashMap::from([(
-                            EXTENSION_KEY.to_string(),
-                            ty.to_string(),
-                        )]));
-                        new_field = Arc::new(f);
-                        break;
-                    }
-                    _ => {}
-                }
-            }
-            new_fields.push(new_field);
+    let arrow_schema = parquet_to_arrow_schema(meta.schema_descr(), meta.key_value_metadata())?;
+    let mut legacy: HashMap<&str, &str> = HashMap::new();
+    for kv in meta.key_value_metadata().into_iter().flatten() {
+        if let Some(value) = kv.value.as_deref()
+            && LEGACY_EXTENSION_TYPES.contains(&value)
+        {
+            legacy.entry(kv.key.as_str()).or_insert(value);
         }
-        arrow_schema = ArrowSchema::new_with_metadata(new_fields, arrow_schema.metadata);
     }
-
-    Ok(arrow_schema)
+    if legacy.is_empty() {
+        return Ok(arrow_schema);
+    }
+    let fields = arrow_schema
+        .fields
+        .iter()
+        .map(|field| match legacy.get(field.name().as_str()) {
+            Some(extension) if !field.metadata().contains_key(EXTENSION_KEY) => {
+                let mut metadata = field.metadata().clone();
+                metadata.insert(EXTENSION_KEY.to_string(), extension.to_string());
+                Arc::new(field.as_ref().clone().with_metadata(metadata))
+            }
+            _ => field.clone(),
+        })
+        .collect::<Vec<_>>();
+    Ok(ArrowSchema::new_with_metadata(
+        fields,
+        arrow_schema.metadata,
+    ))
 }
 
 /// Layout of Parquet file
@@ -218,6 +231,7 @@ mod tests {
 
     use crate::parquet::ParquetSchemaTreeNode;
     use crate::parquet::build_parquet_schema_tree;
+    use crate::parquet::infer_schema_with_extension;
 
     #[test]
     fn test_build_parquet_schema_tree() {
@@ -269,4 +283,78 @@ mod tests {
         ]);
         assert_eq!(tree, expected_tree);
     }
+
+    fn file_metadata(
+        schema: &arrow_schema::Schema,
+        key_values: Vec<(&str, &str)>,
+    ) -> parquet::file::metadata::FileMetaData {
+        let schema_descr = ArrowSchemaConverter::new().convert(schema).unwrap();
+        let key_values = key_values
+            .into_iter()
+            .map(|(key, value)| {
+                parquet::file::metadata::KeyValue::new(key.to_string(), value.to_string())
+            })
+            .collect();
+        parquet::file::metadata::FileMetaData::new(
+            1,
+            0,
+            None,
+            Some(key_values),
+            std::sync::Arc::new(schema_descr),
+            None,
+        )
+    }
+
+    fn extension(schema: &arrow_schema::Schema, name: &str) -> Option<String> {
+        schema
+            .field_with_name(name)
+            .unwrap()
+            .metadata()
+            .get(databend_common_expression::converts::arrow::EXTENSION_KEY)
+            .cloned()
+    }
+
+    /// A legacy unloaded file names an extension type by a key-va
```

**File**: `src/query/expression/src/block.rs` (modified, +0/-38)
```diff
@@ -17,7 +17,6 @@ use std::collections::HashSet;
 use std::fmt::Debug;
 use std::ops::Range;
 
-use arrow_array::ArrayRef;
 use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
 use enum_as_inner::EnumAsInner;
@@ -902,43 +901,6 @@ impl DataBlock {
         self.meta
     }
 
-    // If default_vals[i].is_some(), then DataBlock.column[i] = num_rows * default_vals[i].
-    // Else, DataBlock.column[i] = self.column.
-    // For example, Schema.field is [a,b,c] and default_vals is [Some("a"), None, Some("c")],
-    // then the return block column will be ["a"*num_rows, chunk.column[0], "c"*num_rows].
-    pub fn create_with_opt_default_value(
-        arrays: Vec<ArrayRef>,
-        schema: &DataSchema,
-        default_vals: &[Option<Scalar>],
-        num_rows: usize,
-    ) -> Result<DataBlock> {
-        let mut chunk_idx: usize = 0;
-        let schema_fields = schema.fields();
-
-        let mut entries = Vec::with_capacity(default_vals.len());
-        for (i, default_val) in default_vals.iter().enumerate() {
-            let field = &schema_fields[i];
-            let data_type = field.data_type();
-
-            let entry = match default_val {
-                Some(default_val) => BlockEntry::new_const_column(
-                    data_type.clone(),
-                    default_val.to_owned(),
-                    num_rows,
-                ),
-                None => {
-                    let value = Value::from_arrow_rs(arrays[chunk_idx].clone(), data_type)?;
-                    chunk_idx += 1;
-                    BlockEntry::new(value, || (data_type.clone(), num_rows))
-                }
-            };
-
-            entries.push(entry);
-        }
-
-        Ok(DataBlock::new(entries, num_rows))
-    }
-
     pub fn create_with_default_value(
         schema: &DataSchema,
         default_vals: &[Scalar],
```

**File**: `src/query/expression/src/converts/arrow/from.rs` (modified, +657/-365)
```diff
@@ -12,20 +12,27 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
+//! Conversion of Arrow data into Databend types.
+//!
+//! The inverse of `to.rs`: the type of an Arrow field (`extension_type`, `arrow_type`), and
+//! the column of an Arrow array (`Conversion`).
+
 use std::sync::Arc;
 
 use arrow_array::Array;
 use arrow_array::ArrayRef;
+use arrow_array::OffsetSizeTrait;
 use arrow_array::RecordBatch;
+use arrow_buffer::BooleanBufferBuilder;
+use arrow_buffer::NullBuffer;
 use arrow_schema::DataType as ArrowDataType;
 use arrow_schema::Field;
 use arrow_schema::Schema;
+use arrow_schema::TimeUnit;
 use databend_common_column::binary::BinaryColumn;
-use databend_common_column::binview::StringColumn;
 use databend_common_column::bitmap::Bitmap;
 use databend_common_column::buffer::Buffer;
-use databend_common_column::types::months_days_micros;
-use databend_common_column::types::timestamp_tz;
+use databend_common_column::types::NativeType;
 use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
 
@@ -60,6 +67,7 @@ use crate::types::DecimalSize;
 use crate::types::GeographyColumn;
 use crate::types::NumberColumn;
 use crate::types::NumberDataType;
+use crate::types::StringColumn;
 use crate::types::VectorColumn;
 use crate::types::VectorDataType;
 use crate::types::opaque::OpaqueColumn;
@@ -74,138 +82,9 @@ impl TryFrom<&Field> for DataField {
 impl TryFrom<&Field> for TableField {
     type Error = ErrorCode;
     fn try_from(arrow_f: &Field) -> Result<TableField> {
-        let mut data_type = match arrow_f
-            .metadata()
-            .get(EXTENSION_KEY)
-            .map(|x| x.as_str())
-            .unwrap_or("")
-        {
-            ARROW_EXT_TYPE_EMPTY_ARRAY => TableDataType::EmptyArray,
-            ARROW_EXT_TYPE_EMPTY_MAP => TableDataType::EmptyMap,
-            ARROW_EXT_TYPE_BITMAP => TableDataType::Bitmap,
-            ARROW_EXT_TYPE_VARIANT => TableDataType::Variant,
-            ARROW_EXT_TYPE_GEOMETRY => TableDataType::Geometry,
-            ARROW_EXT_TYPE_GEOGRAPHY => TableDataType::Geography,
-            ARROW_EXT_TYPE_INTERVAL => TableDataType::Interval,
-            ARROW_EXT_TYPE_VECTOR => match arrow_f.data_type() {
-                ArrowDataType::FixedSizeList(field, dimension) => {
-                    let vector_ty = match field.data_type() {
-                        ArrowDataType::Int8 => VectorDataType::Int8(*dimension as u64),
-                        ArrowDataType::Float32 => VectorDataType::Float32(*dimension as u64),
-                        _ => {
-                            return Err(ErrorCode::Internal(format!(
-                                "Unsupported FixedSizeList Arrow type: {:?}",
-                                field.data_type()
-                            )));
-                        }
-                    };
-                    TableDataType::Vector(vector_ty)
-                }
-                arrow_type => {
-                    return Err(ErrorCode::Internal(format!(
-                        "Unsupported Arrow type: {:?}",
-                        arrow_type
-                    )));
-                }
-            },
-            ARROW_EXT_TYPE_TIMESTAMP_TIMEZONE => TableDataType::TimestampTz,
-            ARROW_EXT_TYPE_TIMESTAMP_NTZ => TableDataType::TimestampNtz,
-            ARROW_EXT_TYPE_OPAQUE => {
-                let ArrowDataType::FixedSizeList(_, size) = arrow_f.data_type() else {
-                    unreachable!()
-                };
-                TableDataType::Opaque(*size as _)
-            }
-            _ => match arrow_f.data_type() {
-                ArrowDataType::Null => TableDataType::Null,
-                ArrowDataType::Boolean => TableDataType::Boolean,
-                ArrowDataType::Int8 => TableDataType::Number(NumberDataType::Int8),
-                ArrowDataType::Int16 => TableDataType::Number(NumberDataType::Int16),
-                ArrowDataType::Int32 => TableDataType::Number(NumberDataType::Int32),
-                ArrowDataType::Int64 => TableDataType::Number(NumberDataType::Int64),
-                ArrowDataType::UInt8 => TableDataType::Number(NumberDataType::UInt8),
-                ArrowDataType::UInt16 => TableDataType::Number(NumberDataType::UInt16),
-                ArrowDataType::UInt32 => TableDataType::Number(NumberDataType::UInt32),
-                ArrowDataType::UInt64 => TableDataType::Number(NumberDataType::UInt64),
-                ArrowDataType::Float32 => TableDataType::Number(NumberDataType::Float32),
-                ArrowDataType::Float64 => TableDataType::Number(NumberDataType::Float64),
-
-                ArrowDataType::FixedSizeBinary(_)
-                | ArrowDataType::Binary
-                | ArrowDataType::LargeBinary
-                | ArrowDataType::BinaryView => TableDataType::Binary,
-                ArrowDataType::Utf8 | ArrowDataType::LargeUtf8 | ArrowDataType::Utf8View => {
-  
```

**File**: `src/query/expression/src/converts/arrow/mod.rs` (modified, +4/-0)
```diff
@@ -16,6 +16,10 @@ mod from;
 mod to;
 pub use self::to::table_schema_arrow_leaf_paths;
 
+/// Databend's Arrow field metadata key for the logical type, distinct from Arrow's
+/// `ARROW:extension:name`. Even on import, Databend treats this key as a type declaration:
+/// an unknown name or incompatible layout is an error. Only an absent key permits inference
+/// from the physical type alone, so an older reader cannot silently read a new type as binary.
 pub const EXTENSION_KEY: &str = "Extension";
 pub const ARROW_EXT_TYPE_EMPTY_ARRAY: &str = "EmptyArray";
 pub const ARROW_EXT_TYPE_EMPTY_MAP: &str = "EmptyMap";
```

**File**: `src/query/expression/src/utils/udf_client.rs` (modified, +106/-41)
```diff
@@ -236,7 +236,7 @@ impl UDFFlightClient {
                     "Decode UDF schema failed on UDF function {func_name}: {err}"
                 ))
             })
-            .and_then(|schema| DataSchema::try_from(&schema))?;
+            .and_then(|schema| DataSchema::from_foreign_arrow(&schema))?;
 
         let fields_num = schema.fields().len();
         if fields_num == 0 {
@@ -329,57 +329,32 @@ impl UDFFlightClient {
         record_request_external_duration(func_name, request_duration);
 
         let result_batch = result_batch?;
-        let schema = DataSchema::try_from(&(*result_batch.schema()))?;
-        let mut result_block =
-            DataBlock::from_record_batch(&schema, &result_batch).map_err(|err| {
-                ErrorCode::UDFDataError(format!(
-                    "Cannot convert arrow record batch to data block: {err}"
-                ))
-            })?;
-
+        let schema = DataSchema::from_foreign_arrow(&result_batch.schema())?;
         let result_fields = schema.fields();
-        if result_fields.is_empty() || result_block.is_empty() {
+        let result_rows = result_batch.num_rows();
+        if result_fields.is_empty() || result_rows == 0 {
             return Err(ErrorCode::EmptyDataFromServer(
                 "Get empty data from UDF Server",
             ));
         }
-
         if let Some(expected_rows) = num_rows {
-            if result_block.num_rows() != expected_rows {
+            if result_rows != expected_rows {
                 return Err(ErrorCode::UDFDataError(format!(
-                    "UDF server should return {} rows, but it returned {} rows",
-                    expected_rows,
-                    result_block.num_rows()
+                    "UDF server should return {expected_rows} rows, but it returned {result_rows} rows"
                 )));
             }
         }
-        record_request_external_batch_rows(func_name, result_block.num_rows());
+        record_request_external_batch_rows(func_name, result_rows);
+        // Only a table function is called without knowing the number of rows.
+        check_result_types(return_type, num_rows.is_none(), result_fields)?;
 
-        if return_type.remove_nullable().is_tuple() && result_fields.len() > 1 {
-            if let DataType::Tuple(tys) = return_type.remove_nullable() {
-                if tys
-                    .iter()
-                    .zip(result_fields.iter().map(|f| f.data_type()))
-                    .any(|(ty_a, ty_b)| ty_a != ty_b)
-                {
-                    return Err(ErrorCode::UDFSchemaMismatch(format!(
-                        "UDF server return incorrect type, expected: {}, but got: {}",
-                        tys.iter().map(|ty| ty.to_string()).join(","),
-                        result_fields
-                            .iter()
-                            .map(|f| f.data_type())
-                            .map(|ty| ty.to_string())
-                            .join(", ")
-                    )));
-                }
-            }
-        } else if result_fields[0].data_type() != return_type {
-            return Err(ErrorCode::UDFSchemaMismatch(format!(
-                "UDF server return incorrect type, expected: {}, but got: {}",
-                return_type,
-                result_fields[0].data_type()
-            )));
-        }
+        let mut result_block =
+            // A UDF server declares its own Arrow types: only their Databend types are checked.
+            DataBlock::from_foreign_record_batch(&schema, &result_batch).map_err(|err| {
+                ErrorCode::UDFDataError(format!(
+                    "Cannot convert arrow record batch to data block: {err}"
+                ))
+            })?;
         for (entry, field) in result_block
             .columns_mut()
             .iter_mut()
@@ -431,6 +406,37 @@ impl UDFFlightClient {
     }
 }
 
+/// Checks the columns returned by the UDF server against the declared return type.
+///
+/// A scalar function returns exactly one column of the return type, a table function
+/// returns one column for each field of its tuple return type. The callers use the
+/// returned columns as the declared types, so every column must match, not only the first.
+fn check_result_types(
+    return_type: &DataType,
+    is_table_function: bool,
+    result_fields: &[DataField],
+) -> Result<()> {
+    let expected_types = match return_type {
+        DataType::Tuple(tys) if is_table_function => tys.as_slice(),
+        _ => std::slice::from_ref(return_type),
+    };
+    if !expected_types
+        .iter()
+        .eq(result_fields.iter().map(|f| f.data_type()))
+    {
+        return Err(ErrorCode::UDFSchemaMismatch(format!(
+            "UDF server return incorrect type, expected: {}, but got: {}",
+            expected_types.iter().map(|ty| ty.to_string()).join(", "),
+            result_fields
+                .iter()
+                .map(|f| f.data_type())
+                .map(|ty| ty.
```

**File**: `src/query/expression/tests/it/arrow.rs` (modified, +96/-4)
```diff
@@ -51,8 +51,10 @@ fn test_from_arrow_rs() {
 
     let array_dict = Arc::new(DictionaryArray::new(array_k, array_v)) as _;
 
+    // Strings of an import, plain and as a dictionary.
     for arr in [array, array_dict] {
-        let column = Column::from_arrow_rs(arr.clone(), &DataType::String.wrap_nullable()).unwrap();
+        let column =
+            Column::from_foreign_arrow(arr.clone(), &DataType::String.wrap_nullable()).unwrap();
         let c = column.into_arrow_rs();
         assert_eq!(c.len(), arr.len());
     }
@@ -107,12 +109,12 @@ fn test_from_arrow_rs_rejects_other_type() {
         );
     }
 
-    // All NULL reads back as a constant NULL only for a nullable type.
+    // All NULL reads back as a constant NULL only for a nullable type; a type that is not
+    // nullable has no NULL.
     let all_null = Arc::new(Int8Array::from(vec![None, None])) as ArrayRef;
     assert!(Value::from_arrow_rs(all_null.clone(), &int64).is_err());
     let int8_type = DataType::Number(NumberDataType::Int8);
-    let value = Value::from_arrow_rs(all_null.clone(), &int8_type).unwrap();
-    assert!(value.as_column().is_some());
+    assert!(Value::from_arrow_rs(all_null.clone(), &int8_type).is_err());
     let value = Value::from_arrow_rs(all_null, &int8_type.wrap_nullable()).unwrap();
     assert_eq!(value.as_scalar(), Some(&Scalar::Null));
 
@@ -222,3 +224,93 @@ fn test_timestamp_ntz_arrow_field_keeps_type() -> Result<()> {
     );
     Ok(())
 }
+
+#[test]
+fn test_foreign_arrow_cannot_name_opaque() {
+    use std::collections::HashMap;
+
+    use arrow_schema::DataType as ArrowDataType;
+    use arrow_schema::Field;
+    use arrow_schema::Schema;
+    use databend_common_exception::ErrorCode;
+    use databend_common_expression::TableDataType;
+    use databend_common_expression::TableField;
+    use databend_common_expression::TableSchema;
+    use databend_common_expression::converts::arrow::ARROW_EXT_TYPE_OPAQUE;
+    use databend_common_expression::converts::arrow::EXTENSION_KEY;
+
+    // The layout Databend writes for OPAQUE(2), which is internal to the engine.
+    let opaque = Field::new(
+        "o",
+        ArrowDataType::FixedSizeList(
+            Arc::new(Field::new_list_field(ArrowDataType::UInt64, false)),
+            2,
+        ),
+        false,
+    )
+    .with_metadata(HashMap::from([(
+        EXTENSION_KEY.to_string(),
+        ARROW_EXT_TYPE_OPAQUE.to_string(),
+    )]));
+    assert_eq!(
+        TableField::try_from(&opaque).unwrap().data_type,
+        TableDataType::Opaque(2)
+    );
+
+    let nested = [
+        opaque.clone(),
+        Field::new_list("l", opaque.clone(), false),
+        Field::new_struct(
+            "s",
+            vec![Field::new("i", ArrowDataType::Int32, false), opaque],
+            false,
+        ),
+    ];
+    for field in nested {
+        let err = TableField::from_foreign_arrow(&field).unwrap_err();
+        assert_eq!(err.code(), ErrorCode::BAD_DATA_VALUE_TYPE, "{err}");
+        let err = TableSchema::from_foreign_arrow(&Schema::new(vec![field])).unwrap_err();
+        assert_eq!(err.code(), ErrorCode::BAD_DATA_VALUE_TYPE, "{err}");
+    }
+
+    // Other types are inferred as before.
+    let int = Field::new("i", ArrowDataType::Int32, true);
+    assert_eq!(
+        TableField::from_foreign_arrow(&int).unwrap(),
+        TableField::try_from(&int).unwrap()
+    );
+}
+
+/// The HTTP handler writes VARIANT as JSON text in Arrow query results, which a saved result
+/// carries into a file; the error says so.
+#[test]
+fn test_variant_json_text_error_names_query_result() {
+    use std::collections::HashMap;
+
+    use arrow_schema::DataType as ArrowDataType;
+    use arrow_schema::Field;
+    use databend_common_exception::ErrorCode;
+    use databend_common_expression::TableField;
+    use databend_common_expression::converts::arrow::ARROW_EXT_TYPE_VARIANT;
+    use databend_common_expression::converts::arrow::EXTENSION_KEY;
+
+    let variant = |data_type| {
+        Field::new("v", data_type, true).with_metadata(HashMap::from([(
+            EXTENSION_KEY.to_string(),
+            ARROW_EXT_TYPE_VARIANT.to_string(),
+        )]))
+    };
+    for (data_type, query_result) in [
+        (ArrowDataType::LargeUtf8, true),
+        (ArrowDataType::Utf8, true),
+        (ArrowDataType::Int32, false),
+    ] {
+        let err = TableField::from_foreign_arrow(&variant(data_type.clone())).unwrap_err();
+        assert_eq!(err.code(), ErrorCode::BAD_DATA_VALUE_TYPE, "{err}");
+        assert_eq!(
+            err.message().contains("query result"),
+            query_result,
+            "{data_type}: {err}"
+        );
+    }
+}
```

**File**: `src/query/expression/tests/it/arrow_conversion.rs` (added, +631/-0)
```diff
@@ -0,0 +1,631 @@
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
+//! What `TableField::try_from` infers for each Arrow field, and the Arrow arrays that
+//! `Column::from_arrow_rs` and `Column::from_foreign_arrow` accept for each type, kept as a
+//! golden file.
+
+use std::collections::HashMap;
+use std::io::Write;
+use std::sync::Arc;
+
+use arrow_array::Array;
+use arrow_array::ArrayRef;
+use arrow_array::BinaryArray;
+use arrow_array::BinaryViewArray;
+use arrow_array::BooleanArray;
+use arrow_array::Date32Array;
+use arrow_array::Date64Array;
+use arrow_array::Decimal64Array;
+use arrow_array::Decimal128Array;
+use arrow_array::Decimal256Array;
+use arrow_array::DictionaryArray;
+use arrow_array::FixedSizeBinaryArray;
+use arrow_array::FixedSizeListArray;
+use arrow_array::Float32Array;
+use arrow_array::Float64Array;
+use arrow_array::Int8Array;
+use arrow_array::Int32Array;
+use arrow_array::Int64Array;
+use arrow_array::LargeBinaryArray;
+use arrow_array::LargeListArray;
+use arrow_array::LargeStringArray;
+use arrow_array::ListArray;
+use arrow_array::MapArray;
+use arrow_array::NullArray;
+use arrow_array::StringArray;
+use arrow_array::StringViewArray;
+use arrow_array::StructArray;
+use arrow_array::TimestampMicrosecondArray;
+use arrow_array::TimestampNanosecondArray;
+use arrow_array::TimestampSecondArray;
+use arrow_array::UInt64Array;
+use arrow_array::types::Float32Type;
+use arrow_array::types::Int32Type;
+use arrow_array::types::Int64Type;
+use arrow_buffer::NullBuffer;
+use arrow_buffer::OffsetBuffer;
+use arrow_buffer::i256;
+use arrow_schema::DataType as ArrowDataType;
+use arrow_schema::Field;
+use arrow_schema::Fields;
+use arrow_schema::TimeUnit;
+use databend_common_expression::Column;
+use databend_common_expression::TableField;
+use databend_common_expression::converts::arrow::EXTENSION_KEY;
+use databend_common_expression::types::DataType;
+use databend_common_expression::types::DecimalSize;
+use databend_common_expression::types::NumberDataType;
+use databend_common_expression::types::VectorDataType;
+use goldenfile::Mint;
+
+/// The inputs of the conversions, each with the producers that write it, which make it a case
+/// a conversion must keep accepting. An input no producer writes shows what is rejected.
+fn sources() -> Vec<(&'static str, ArrayRef)> {
+    let item = |ty| Arc::new(Field::new_list_field(ty, true));
+    let struct_fields = Fields::from(vec![
+        Field::new("a", ArrowDataType::Int8, true),
+        Field::new("b", ArrowDataType::Utf8, true),
+    ]);
+    let entries = StructArray::new(
+        Fields::from(vec![
+            Field::new("key", ArrowDataType::Utf8, false),
+            Field::new("value", ArrowDataType::Int32, true),
+        ]),
+        vec![
+            Arc::new(StringArray::from(vec!["k1", "k2", "k3"])),
+            Arc::new(Int32Array::from(vec![1, 2, 3])),
+        ],
+        None,
+    );
+    let map_field = Arc::new(Field::new("entries", entries.data_type().clone(), false));
+    vec![
+        // Numbers and booleans have one layout, written by every producer.
+        ("int8", Arc::new(Int8Array::from(vec![1, 2, -3]))),
+        ("int32", Arc::new(Int32Array::from(vec![1, 2, 3]))),
+        ("int64", Arc::new(Int64Array::from(vec![1, 2, i64::MAX]))),
+        ("uint64", Arc::new(UInt64Array::from(vec![1, 2, u64::MAX]))),
+        (
+            "float32",
+            Arc::new(Float32Array::from(vec![1.5, -2.0, 3.25])),
+        ),
+        (
+            "float64",
+            Arc::new(Float64Array::from(vec![1.5, 0.0, 1e300])),
+        ),
+        (
+            "boolean",
+            Arc::new(BooleanArray::from(vec![true, false, false])),
+        ),
+        // Fuse reading dictionary pages (`dictionary_values_as_utf8`), the error column of
+        // Python script UDFs (arrow-udf-runtime), databend-udf before d016db3 (2024-01), and
+        // Parquet strings read without `ARROW:schema`.
+        (
+            "utf8",
+            Arc::new(StringArray::from(vec!["1", "", "2020-01-02"])),
+        ),
+        // Databend before #16610 (2024-11), databend-udf since d016db3, and pyarrow
+        // `large_string`.
+        (
+            "large_utf8",
+            Arc::new(LargeStringArray::from(vec!["x", "{\"a\":1}", "3"])),
+        ),
+        // Databend since #16610.
+        (
+            "utf8_view",
+            Arc::new(StringViewArray::from(vec!["a", "bb",
```

**File**: `src/query/expression/tests/it/main.rs` (modified, +1/-0)
```diff
@@ -26,6 +26,7 @@ extern crate core;
 mod aggregate;
 mod aggregate_group_keys;
 mod arrow;
+mod arrow_conversion;
 mod block;
 mod block_thresholds;
 mod block_vec;
```

---

### Incident Patch 3: `90fccff9` (2026-12-24)
**Commit Message**: fix(query): read script names in subqueries as variables when SQL names nothing (#21569)

* fix(query): read script names in subqueries as variables when SQL names nothing

#21219 rejected every bare variable name and `r.col` in nested SQL of a
script expression. The planner now reads such a name as the script value
where SQL resolves nothing by it, and keeps the error where it also names
a column, alias, outer column or lambda parameter. Views, stream queries
and virtual computed columns never see script names.

* test(query): cover stream and star expansion script name scoping

Add EE logic tests showing that the generated change query of a stream
and the virtual computed columns that `*` expands to never see script
names. Pass the clause scope of a script name to its resolution, which
drops an unreachable branch.

* fix(query): read only written column references as script names

The binder builds unqualified column references of its own, such as the
source columns of an UNPIVOT and the arguments of a row access policy.
They name columns, never script values, but matched a script name of the
same name and failed as ambiguous. Such references have no span, unlike
those the parser

**File**: `src/query/ast/src/ast/common.rs` (modified, +6/-0)
```diff
@@ -42,6 +42,8 @@ pub enum IdentifierType {
     None,
     Hole,
     Variable,
+    /// A column reference that a script marks as a script variable reference.
+    ScriptVarRef,
 }
 
 impl Identifier {
@@ -57,6 +59,10 @@ impl Identifier {
         self.ident_type == IdentifierType::Variable
     }
 
+    pub fn is_script_var_ref(&self) -> bool {
+        self.ident_type == IdentifierType::ScriptVarRef
+    }
+
     /// The identifier that `IDENTIFIER(..)` stands for once its variable holds `name`,
     /// shared by scripts and the planner. The value is one unquoted name, so it is
     /// quoted unless it is lexed as one identifier token: otherwise `Display` would
```

**File**: `src/query/script/src/compiler.rs` (modified, +70/-36)
```diff
@@ -39,7 +39,6 @@ use databend_common_ast::ast::SetExpr;
 use databend_common_ast::ast::Statement;
 use databend_common_ast::ast::TableReference;
 use databend_common_ast::ast::UnaryOperator;
-use databend_common_ast::span::merge_span;
 use databend_common_ast::visit::VisitControl;
 use databend_common_ast::visit::VisitorMut;
 use databend_common_ast::visit::WalkMut;
@@ -51,6 +50,8 @@ use crate::ir::IterRef;
 use crate::ir::LabelRef;
 use crate::ir::Ref;
 use crate::ir::ScriptIR;
+use crate::ir::ScriptVarRef;
+use crate::ir::ScriptVarSource;
 use crate::ir::SetRef;
 use crate::ir::StatementTemplate;
 use crate::ir::VarRef;
@@ -379,7 +380,7 @@ impl Compiler {
     fn compile_expr(&mut self, expr: &Expr, to_var: VarRef) -> Result<Vec<ScriptIR>> {
         let mut output = vec![];
 
-        let (mut lines, expr) = self.quote_expr(expr)?;
+        let (mut lines, expr, names) = self.quote_expr(expr)?;
         output.append(&mut lines);
 
         // QUERY 'SELECT <expr>', expr_result
@@ -407,7 +408,8 @@ impl Compiler {
             offset: None,
             ignore_result: false,
         }));
-        let stmt = StatementTemplate::new(expr.whole_span(), select_stmt);
+        let stmt =
+            StatementTemplate::new(expr.whole_span(), select_stmt).with_script_var_refs(names);
         let set_ref = SetRef::new_internal(expr.span(), "expr_result", &mut self.ref_allocator);
         output.push(ScriptIR::Query {
             stmt,
@@ -452,10 +454,18 @@ impl Compiler {
         };
 
         // QUERY 'SELECT * FROM generate_series(<start>, <end>, <step>)', for_index_set
-        let (mut lines, lower_bound) = self.quote_expr(lower_bound)?;
+        let (mut lines, lower_bound, mut names) = self.quote_expr(lower_bound)?;
         output.append(&mut lines);
-        let (mut lines, upper_bound) = self.quote_expr(upper_bound)?;
+        let (mut lines, upper_bound, upper_names) = self.quote_expr(upper_bound)?;
         output.append(&mut lines);
+        for name in upper_names {
+            if !names
+                .iter()
+                .any(|n| n.table == name.table && n.column == name.column)
+            {
+                names.push(name);
+            }
+        }
         let (start, end, step) = if is_reverse {
             (upper_bound, lower_bound, -1)
         } else {
@@ -500,7 +510,7 @@ impl Compiler {
             offset: None,
             ignore_result: false,
         }));
-        let stmt = StatementTemplate::new(variable.span, select_stmt);
+        let stmt = StatementTemplate::new(variable.span, select_stmt).with_script_var_refs(names);
         let to_set = SetRef::new_internal(variable.span, "for_index_set", &mut self.ref_allocator);
         output.push(ScriptIR::Query {
             stmt,
@@ -860,44 +870,43 @@ impl Compiler {
         Ok(())
     }
 
-    /// Reject names in nested SQL that older versions resolved to script
-    /// variables, so they cannot silently change meaning now that nested SQL
-    /// follows SQL name resolution.
-    fn check_nested_sql_column_ref(&self, expr: &Expr) -> Result<()> {
+    /// A bare variable name or `r.col` of a row variable. `IDENTIFIER(:v)` is none.
+    fn script_var_ref(&self, expr: &Expr) -> Option<ScriptVarRef> {
         let Expr::ColumnRef {
-            span,
             column:
                 ColumnRef {
                     database: None,
                     table,
                     column: ColumnID::Name(column),
                 },
+            ..
         } = expr
         else {
-            return Ok(());
+            return None;
         };
-
-        match table {
-            None if matches!(self.lookup_ref(column), Ok(RefItem::Var(_))) => {
-                let name = self.normalize_ident(column);
-                Err(ErrorCode::ScriptSemanticError(format!(
-                    "`{name}` is ambiguous in a subquery: use `:{name}` for the \
-                     script variable, or qualify the column with its table name"
-                ))
-                .set_span(*span))
-            }
-            Some(iter) if matches!(self.lookup_ref(iter), Ok(RefItem::Iter(_))) => {
-                let span = merge_span(*span, column.span);
-                let iter = self.normalize_ident(iter);
-                let column = self.normalize_ident(column);
-                Err(ErrorCode::ScriptSemanticError(format!(
-                    "`{iter}.{column}` is ambiguous in a subquery: assign `{iter}.{column}` \
-                     to a variable and use it as `:var`, or use a table alias other than `{iter}`"
-                ))
-                .set_span(span))
-            }
-            _ => Ok(()),
+        let plain = |ident: &Identifier| ident.ident_type == IdentifierType::None;
+        if !plain(column) || table.as_ref().is_some_and(|table| !plain(table)) {
+            return None;
         }
+
+        let value = match table {
+            None => match self.lookup_ref(column) {
+                Ok(RefItem::
```

**File**: `src/query/script/src/executor.rs` (modified, +43/-7)
```diff
@@ -16,13 +16,16 @@ use std::collections::HashMap;
 
 use databend_common_ast::Span;
 use databend_common_ast::ast::Expr;
+use databend_common_ast::ast::Statement;
 use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
 
 use crate::ir::ColumnAccess;
 use crate::ir::IterRef;
 use crate::ir::LabelRef;
 use crate::ir::ScriptIR;
+use crate::ir::ScriptVarRef;
+use crate::ir::ScriptVarSource;
 use crate::ir::SetRef;
 use crate::ir::VarRef;
 
@@ -31,7 +34,7 @@ pub trait Client {
     type Set: Clone;
 
     #[allow(async_fn_in_trait)]
-    async fn query(&self, query: &str) -> Result<Self::Set>;
+    async fn query(&self, stmt: &Statement, names: Vec<ScriptVarValue>) -> Result<Self::Set>;
     fn var_to_ast(&self, scalar: &Self::Var) -> Result<Expr>;
     fn read_from_set(&self, block: &Self::Set, row: usize, col: &ColumnAccess)
     -> Result<Self::Var>;
@@ -48,6 +51,13 @@ pub enum ReturnValue<C: Client> {
     Set(C::Set),
 }
 
+#[derive(Debug, Clone)]
+pub struct ScriptVarValue {
+    pub table: Option<String>,
+    pub column: String,
+    pub value: Expr,
+}
+
 #[derive(Debug)]
 struct Cursor {
     set: SetRef,
@@ -120,14 +130,13 @@ impl<C: Client> Executor<C> {
             .clone();
         match &line {
             ScriptIR::Query { stmt, to_set } => {
-                let sql = stmt
-                    .subst(self.client.unquoted_ident_case_sensitive()?, |var| {
-                        self.client.var_to_ast(self.get_var(&var)?)
-                    })?
-                    .to_string();
+                let query = stmt.subst(self.client.unquoted_ident_case_sensitive()?, |var| {
+                    self.client.var_to_ast(self.get_var(&var)?)
+                })?;
+                let names = self.script_var_values(&stmt.script_var_refs)?;
                 let block = self
                     .client
-                    .query(&sql)
+                    .query(&query, names)
                     .await
                     .map_err(|err| err.set_span(stmt.span))?;
                 self.sets.insert(to_set.clone(), block);
@@ -202,6 +211,33 @@ impl<C: Client> Executor<C> {
         Ok(())
     }
 
+    /// A row variable column missing from the current row has no value; SQL resolves it.
+    fn script_var_values(&self, names: &[ScriptVarRef]) -> Result<Vec<ScriptVarValue>> {
+        let mut values = Vec::with_capacity(names.len());
+        for name in names {
+            let value = match &name.value {
+                ScriptVarSource::Var(var) => self.client.var_to_ast(self.get_var(var)?)?,
+                ScriptVarSource::Column { iter, column } => {
+                    let cursor = self.get_iter(iter)?;
+                    if cursor.row >= cursor.len {
+                        continue;
+                    }
+                    let block = self.get_set(&cursor.set)?;
+                    let Ok(scalar) = self.client.read_from_set(block, cursor.row, column) else {
+                        continue;
+                    };
+                    self.client.var_to_ast(&scalar)?
+                }
+            };
+            values.push(ScriptVarValue {
+                table: name.table.clone(),
+                column: name.column.clone(),
+                value,
+            });
+        }
+        Ok(values)
+    }
+
     fn get_var(&self, var: &VarRef) -> Result<&C::Var> {
         self.vars
             .get(var)
```

**File**: `src/query/script/src/ir.rs` (modified, +52/-2)
```diff
@@ -157,19 +157,69 @@ impl Display for ColumnAccess {
 
 impl Display for StatementTemplate {
     fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
-        write!(f, "{}", self.stmt)
+        write!(f, "{}", self.stmt)?;
+        if !self.script_var_refs.is_empty() {
+            write!(f, " NAMES [")?;
+            for (i, name) in self.script_var_refs.iter().enumerate() {
+                if i > 0 {
+                    write!(f, ", ")?;
+                }
+                write!(f, "{name}")?;
+            }
+            write!(f, "]")?;
+        }
+        Ok(())
     }
 }
 
 #[derive(Debug, Clone)]
 pub struct StatementTemplate {
     pub span: Span,
     pub stmt: Statement,
+    pub script_var_refs: Vec<ScriptVarRef>,
+}
+
+/// A bare name `x` or `r.col` in nested SQL. The planner reads it as the script
+/// variable if SQL resolves nothing by it, and as ambiguous if SQL resolves it too.
+#[derive(Debug, Clone)]
+pub struct ScriptVarRef {
+    /// The row variable of `r.col`, or `None` for a bare name.
+    pub table: Option<String>,
+    pub column: String,
+    pub value: ScriptVarSource,
+}
+
+#[derive(Debug, Clone)]
+pub enum ScriptVarSource {
+    Var(VarRef),
+    Column { iter: IterRef, column: ColumnAccess },
+}
+
+impl Display for ScriptVarRef {
+    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
+        if let Some(table) = &self.table {
+            write!(f, "{table}.")?;
+        }
+        write!(f, "{} = ", self.column)?;
+        match &self.value {
+            ScriptVarSource::Var(var) => write!(f, "{var}"),
+            ScriptVarSource::Column { iter, column } => write!(f, "{iter}.{column}"),
+        }
+    }
 }
 
 impl StatementTemplate {
     pub fn new(span: Span, stmt: Statement) -> Self {
-        StatementTemplate { span, stmt }
+        StatementTemplate {
+            span,
+            stmt,
+            script_var_refs: vec![],
+        }
+    }
+
+    pub fn with_script_var_refs(mut self, names: Vec<ScriptVarRef>) -> Self {
+        self.script_var_refs = names;
+        self
     }
 
     /// The statement with the values of its variables in place. `unquoted_ident_case_sensitive`
```

**File**: `src/query/script/src/lib.rs` (modified, +1/-0)
```diff
@@ -22,3 +22,4 @@ mod executor;
 pub use executor::Client;
 pub use executor::Executor;
 pub use executor::ReturnValue;
+pub use executor::ScriptVarValue;
```

**File**: `src/query/script/tests/it/main.rs` (modified, +80/-43)
```diff
@@ -25,6 +25,7 @@ use std::sync::Mutex;
 use databend_common_ast::Range;
 use databend_common_ast::ast::Expr;
 use databend_common_ast::ast::Literal;
+use databend_common_ast::ast::Statement;
 use databend_common_ast::parser::Dialect;
 use databend_common_ast::parser::ParseMode;
 use databend_common_ast::parser::run_parser;
@@ -34,6 +35,7 @@ use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
 use databend_common_script::Client;
 use databend_common_script::Executor;
+use databend_common_script::ScriptVarValue;
 use databend_common_script::compile;
 use databend_common_script::ir::ColumnAccess;
 use goldenfile::Mint;
@@ -386,6 +388,45 @@ fn test_script() {
             RETURN y;
         "#,
     );
+    // Bare names in nested SQL reach the planner as script variable references.
+    run_script(
+        file,
+        r#"
+            LET id := 1;
+            LET y := (SELECT number FROM numbers(3) WHERE number = id);
+            RETURN y;
+        "#,
+    );
+    run_script(
+        file,
+        r#"
+            LET x RESULTSET := SELECT * FROM numbers(3);
+            FOR r IN x DO
+                LET y := (SELECT number FROM numbers(3) AS t WHERE t.number = r.number + 1);
+                RETURN y;
+            END FOR;
+        "#,
+    );
+    // A row variable whose row has no such column leaves the name to SQL.
+    run_script(
+        file,
+        r#"
+            LET x RESULTSET := SELECT * FROM numbers(3);
+            FOR r IN x DO
+                LET y := (SELECT t.number FROM numbers(3) AS t WHERE t.number = r.missing);
+                RETURN y;
+            END FOR;
+        "#,
+    );
+    // LIMIT and OFFSET read no column: a bare name there is the variable.
+    run_script(
+        file,
+        r#"
+            LET n := 2;
+            LET y := (SELECT count(*) FROM (SELECT number FROM numbers(3) LIMIT n OFFSET n));
+            RETURN y;
+        "#,
+    );
     run_script(
         file,
         r#"
@@ -461,40 +502,6 @@ fn test_script_error() {
             LET x := (SELECT :missing);
         "#,
     );
-    // Nested SQL names that older versions resolved to script variables must
-    // not silently resolve to columns.
-    run_script(
-        file,
-        r#"
-            LET id := 1;
-            LET y := (SELECT number FROM numbers(3) WHERE number = id);
-        "#,
-    );
-    run_script(
-        file,
-        r#"
-            LET number := 1;
-            LET y := (SELECT t.number FROM numbers(3) AS t WHERE t.number = number);
-        "#,
-    );
-    run_script(
-        file,
-        r#"
-            LET x RESULTSET := SELECT * FROM numbers(3);
-            FOR r IN x DO
-                LET y := (SELECT r.number FROM numbers(3) AS r WHERE r.number = 1);
-            END FOR;
-        "#,
-    );
-    run_script(
-        file,
-        r#"
-            LET x RESULTSET := SELECT * FROM numbers(3);
-            FOR r IN x DO
-                LET y := (SELECT number FROM numbers(3) AS t WHERE t.number = r.number);
-            END FOR;
-        "#,
-    );
     run_script(
         file,
         r#"
@@ -613,6 +620,22 @@ fn mock_client() -> MockClient {
             "SELECT (SELECT t.number FROM numbers(3) AS t WHERE t.number = 1)",
             MockSet::unnamed(vec![vec![Literal::UInt64(1)]]),
         )
+        .response_when(
+            "SELECT (SELECT number FROM numbers(3) WHERE number = id) NAMES [id = 1]",
+            MockSet::unnamed(vec![vec![Literal::UInt64(1)]]),
+        )
+        .response_when(
+            "SELECT (SELECT number FROM numbers(3) AS t WHERE t.number = r.number + 1) NAMES [r.number = 0]",
+            MockSet::unnamed(vec![vec![Literal::UInt64(1)]]),
+        )
+        .response_when(
+            "SELECT (SELECT t.number FROM numbers(3) AS t WHERE t.number = r.missing)",
+            MockSet::unnamed(vec![vec![Literal::UInt64(1)]]),
+        )
+        .response_when(
+            "SELECT (SELECT COUNT(*) FROM (SELECT number FROM numbers(3) LIMIT n OFFSET n)) NAMES [n = 2]",
+            MockSet::unnamed(vec![vec![Literal::UInt64(1)]]),
+        )
         .response_when(
             "SELECT EXISTS (SELECT * FROM numbers(1) AS t WHERE t.number = 0)",
             MockSet::unnamed(vec![vec![Literal::Boolean(true)]]),
@@ -793,20 +816,30 @@ impl Client for MockClient {
         Ok(false)
     }
 
-    async fn query(&self, query: &str) -> Result<Self::Set> {
-        if let Some(block) = self.responses.get(query) {
-            self.query_log
-                .lock()
-                .unwrap()
-                .push((query.to_string(), block.clone()));
+    async fn query(&self, query: &Statement, names: Vec<ScriptVarValue>) -> Result<Self::Set> {
+        let logged = if names.is_empty() {
+            query.to_string()
+        } else {
+            let names = names
+                .iter()
+                .map(|name| match &name.table {
+                    Some(table) => format!("{t
```

**File**: `src/query/script/tests/it/testdata/script-error.txt` (modified, +0/-54)
```diff
@@ -102,60 +102,6 @@ error:
   |                  ^^^^^^^^ `missing` is not defined
 
 
----------- Input ----------
-LET id := 1;
-LET y := (SELECT number FROM numbers(3) WHERE number = id);
----------- Output ----------
-error: 
-  --> SQL:2:56
-  |
-1 | LET id := 1;
-2 | LET y := (SELECT number FROM numbers(3) WHERE number = id);
-  |                                                        ^^ `id` is ambiguous in a subquery: use `:id` for the script variable, or qualify the column with its table name
-
-
----------- Input ----------
-LET number := 1;
-LET y := (SELECT t.number FROM numbers(3) AS t WHERE t.number = number);
----------- Output ----------
-error: 
-  --> SQL:2:65
-  |
-1 | LET number := 1;
-2 | LET y := (SELECT t.number FROM numbers(3) AS t WHERE t.number = number);
-  |                                                                 ^^^^^^ `number` is ambiguous in a subquery: use `:number` for the script variable, or qualify the column with its table name
-
-
----------- Input ----------
-LET x RESULTSET := SELECT * FROM numbers(3);
-FOR r IN x DO
-    LET y := (SELECT r.number FROM numbers(3) AS r WHERE r.number = 1);
-END FOR;
----------- Output ----------
-error: 
-  --> SQL:3:22
-  |
-1 | LET x RESULTSET := SELECT * FROM numbers(3);
-2 | FOR r IN x DO
-3 |     LET y := (SELECT r.number FROM numbers(3) AS r WHERE r.number = 1);
-  |                      ^^^^^^^^ `r.number` is ambiguous in a subquery: assign `r.number` to a variable and use it as `:var`, or use a table alias other than `r`
-
-
----------- Input ----------
-LET x RESULTSET := SELECT * FROM numbers(3);
-FOR r IN x DO
-    LET y := (SELECT number FROM numbers(3) AS t WHERE t.number = r.number);
-END FOR;
----------- Output ----------
-error: 
-  --> SQL:3:67
-  |
-1 | LET x RESULTSET := SELECT * FROM numbers(3);
-2 | FOR r IN x DO
-3 |     LET y := (SELECT number FROM numbers(3) AS t WHERE t.number = r.number);
-  |                                                                   ^^^^^^^^ `r.number` is ambiguous in a subquery: assign `r.number` to a variable and use it as `:var`, or use a table alias other than `r`
-
-
 ---------- Input ----------
 LET x := 1;
 FOR r IN x DO
```

**File**: `src/query/script/tests/it/testdata/script.txt` (modified, +116/-0)
```diff
@@ -1039,6 +1039,122 @@ BLOCK: ($0): (1)
 Some(Var(UInt64(1)))
 
 
+---------- Input ----------
+LET id := 1;
+LET y := (SELECT number FROM numbers(3) WHERE number = id);
+RETURN y;
+---------- IR -------------
+QUERY SELECT 1, __expr_result1(1)
+ITER __expr_result1(1), __expr_result_iter2(2)
+READ __expr_result_iter2(2), $0, id(0)
+QUERY SELECT (SELECT number FROM numbers(3) WHERE number = id) NAMES [id = id(0)], __expr_result4(4)
+ITER __expr_result4(4), __expr_result_iter5(5)
+READ __expr_result_iter5(5), $0, y(3)
+QUERY SELECT :3, __expr_result7(7)
+ITER __expr_result7(7), __expr_result_iter8(8)
+READ __expr_result_iter8(8), $0, __return_val6(6)
+RETURN __return_val6(6)
+---------- QUERY ---------
+QUERY: SELECT 1
+BLOCK: ($0): (1)
+QUERY: SELECT (SELECT number FROM numbers(3) WHERE number = id) NAMES [id = 1]
+BLOCK: ($0): (1)
+QUERY: SELECT 1
+BLOCK: ($0): (1)
+---------- Output ---------
+Some(Var(UInt64(1)))
+
+
+---------- Input ----------
+LET x RESULTSET := SELECT * FROM numbers(3);
+FOR r IN x DO
+    LET y := (SELECT number FROM numbers(3) AS t WHERE t.number = r.number + 1);
+    RETURN y;
+END FOR;
+---------- IR -------------
+QUERY SELECT * FROM numbers(3), x(0)
+ITER x(0), r(3)
+__LOOP1(1):
+JUMP_IF_ENDED r(3), __LOOP_END2(2)
+QUERY SELECT (SELECT number FROM numbers(3) AS t WHERE t.number = r.number + 1) NAMES [r.number = r(3)."number"], __expr_result5(5)
+ITER __expr_result5(5), __expr_result_iter6(6)
+READ __expr_result_iter6(6), $0, y(4)
+QUERY SELECT :4, __expr_result8(8)
+ITER __expr_result8(8), __expr_result_iter9(9)
+READ __expr_result_iter9(9), $0, __return_val7(7)
+RETURN __return_val7(7)
+NEXT r(3)
+GOTO __LOOP1(1)
+__LOOP_END2(2):
+---------- QUERY ---------
+QUERY: SELECT * FROM numbers(3)
+BLOCK: (number): (0), (1), (2)
+QUERY: SELECT (SELECT number FROM numbers(3) AS t WHERE t.number = r.number + 1) NAMES [r.number = 0]
+BLOCK: ($0): (1)
+QUERY: SELECT 1
+BLOCK: ($0): (1)
+---------- Output ---------
+Some(Var(UInt64(1)))
+
+
+---------- Input ----------
+LET x RESULTSET := SELECT * FROM numbers(3);
+FOR r IN x DO
+    LET y := (SELECT t.number FROM numbers(3) AS t WHERE t.number = r.missing);
+    RETURN y;
+END FOR;
+---------- IR -------------
+QUERY SELECT * FROM numbers(3), x(0)
+ITER x(0), r(3)
+__LOOP1(1):
+JUMP_IF_ENDED r(3), __LOOP_END2(2)
+QUERY SELECT (SELECT t.number FROM numbers(3) AS t WHERE t.number = r.missing) NAMES [r.missing = r(3)."missing"], __expr_result5(5)
+ITER __expr_result5(5), __expr_result_iter6(6)
+READ __expr_result_iter6(6), $0, y(4)
+QUERY SELECT :4, __expr_result8(8)
+ITER __expr_result8(8), __expr_result_iter9(9)
+READ __expr_result_iter9(9), $0, __return_val7(7)
+RETURN __return_val7(7)
+NEXT r(3)
+GOTO __LOOP1(1)
+__LOOP_END2(2):
+---------- QUERY ---------
+QUERY: SELECT * FROM numbers(3)
+BLOCK: (number): (0), (1), (2)
+QUERY: SELECT (SELECT t.number FROM numbers(3) AS t WHERE t.number = r.missing)
+BLOCK: ($0): (1)
+QUERY: SELECT 1
+BLOCK: ($0): (1)
+---------- Output ---------
+Some(Var(UInt64(1)))
+
+
+---------- Input ----------
+LET n := 2;
+LET y := (SELECT count(*) FROM (SELECT number FROM numbers(3) LIMIT n OFFSET n));
+RETURN y;
+---------- IR -------------
+QUERY SELECT 2, __expr_result1(1)
+ITER __expr_result1(1), __expr_result_iter2(2)
+READ __expr_result_iter2(2), $0, n(0)
+QUERY SELECT (SELECT COUNT(*) FROM (SELECT number FROM numbers(3) LIMIT n OFFSET n)) NAMES [n = n(0)], __expr_result4(4)
+ITER __expr_result4(4), __expr_result_iter5(5)
+READ __expr_result_iter5(5), $0, y(3)
+QUERY SELECT :3, __expr_result7(7)
+ITER __expr_result7(7), __expr_result_iter8(8)
+READ __expr_result_iter8(8), $0, __return_val6(6)
+RETURN __return_val6(6)
+---------- QUERY ---------
+QUERY: SELECT 2
+BLOCK: ($0): (2)
+QUERY: SELECT (SELECT COUNT(*) FROM (SELECT number FROM numbers(3) LIMIT n OFFSET n)) NAMES [n = 2]
+BLOCK: ($0): (1)
+QUERY: SELECT 1
+BLOCK: ($0): (1)
+---------- Output ---------
+Some(Var(UInt64(1)))
+
+
 ---------- Input ----------
 LET ok := EXISTS (SELECT * FROM numbers(1) AS t WHERE t.number = 0);
 RETURN ok;
```

#### Recent Merged Pull Requests:
- **PR #21603** (2026-12-24): ci(release): start minio before the release sqllogic test (@zhang2014)
- **PR #21601** (2026-12-24): fix(storage): keep native operator presign on GlobalQueryRuntime (@bohutang)
- **PR #21600** (2026-12-24): fix(query): merge the shortest sort spill runs first (@dqhl76)
- **PR #21599** (2026-12-24): refactor(query): remove the legacy hash join (@dqhl76)
- **PR #21595** (2026-12-24): fix(query): check nested inverted index search queries and WKT input (@b41sh)
- **PR #21594** (2026-12-24): fix(ci): pin BendSQL 0.35.0 and normalize query error headers (@youngsofun)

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

## X. query): bloom pruning casts `date = <TIMESTAMP>` constants in the session time z

**RULE**:
When implementing operations in `src/query/storages/common/index/src/bloom_index.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `79c75085`: query): bloom pruning casts `date = <TIMESTAMP>` constants in the session time zone. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/query/storages/common/index/src/bloom_index.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            &first.func_ctx,
            &self.func_ctx,
        func_ctx: &FunctionContext,
            func_ctx,
        func_ctx: &FunctionContext,
            func_ctx,
    /// The session's context, so that the inverse cast of a constant agrees with the
    /// cast the filter applies to the column (`DATE` to `TIMESTAMP` depends on the time zone).
    func_ctx: &'a FunctionContext,
            self.func_ctx,
        let Some(s) = cast_const(self.func_ctx, src_type.to_owned(), constant.clone()) else {
struct ShortListVisitor<'a> {
    /// See `RewriteVisitor::func_ctx`.
    func_ctx: &'a FunctionContext,
impl ShortListVisitor<'_> {
impl EqVisitor for ShortListVisitor<'_> {
            let Some(s) = cast_const(self.func_ctx, src_type.to_owned(), constant.clone()) else {
            let Some(s) = cast_const(self.func_ctx, src_type.to_owned(), constant.clone()) else {
            let found = BloomIndex::filter_index_field(
                &FunctionContext::default(),
                &e,
                schema.fields().clone(),
                vec![],
            )
  
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            &FunctionContext::default(),
        let Some(s) = cast_const(
            &FunctionContext::default(),
            src_type.to_owned(),
            constant.clone(),
        ) else {
struct ShortListVisitor {
impl ShortListVisitor {
impl EqVisitor for ShortListVisitor {
            let Some(s) = cast_const(
                &FunctionContext::default(),
                src_type.to_owned(),
                constant.clone(),
            ) else {
            let Some(s) = cast_const(
                &FunctionContext::default(),
                src_type.to_owned(),
                constant.clone(),
            ) else {
            let found =
                BloomIndex::filter_index_field(&e, schema.fields().clone(), vec![]).unwrap();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `79c75085` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
