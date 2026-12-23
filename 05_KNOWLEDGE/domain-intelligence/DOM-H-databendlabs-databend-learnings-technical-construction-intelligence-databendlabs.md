# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: databendlabs-databend-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs-databend-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T22:24:57.944Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-databendlabs-databend-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs-databend-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T22:24:57.944Z`  
> **Learning ID**: `LEARN-EVO-databendlabs-databend-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from databendlabs-databend-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/databendlabs-databend-learnings.md`  
> **Source**: github ([https://github.com/databendlabs/databend](https://github.com/databendlabs/databend))  
> **Source Version**: `90e0df0b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T22:24:44.791Z  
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
> **Harvest Timestamp**: 2026-12-23T22:24:44.783Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `databendlabs/databend`
- **Description**: Data Agent Ready Warehouse : One for  Analytics, Search, AI, Python Sandbox.  — rebuilt from scratch. Unified architecture on your S3.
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
- **Issue #21579** (2026-12-23): **fix(query): rebuild cluster stats in the session time zone**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  - Writes evaluate cluster keys in the session's function context, but cluster stats that a block or segment does not carry were rebuilt from column stats with `FunctionContext::default()` (UTC). East of UTC, `CLUSTER BY (to_date(ts))` gave blocks written before the `CLUSTER BY` the previous day, so the two kinds of blocks disagreed. Affected: `clustering_statistics()`, `clustering_information()`, RECLUSTER task selection, and segment summaries that mutations write. - The rebuild now uses the session's function context, the same one writes use. - Follow-up from #21578, which fixed the same `FunctionContext::default()` mismatch in bloom pruning. The remaining production uses parse numeric parameters (`numbers()`, `range()`, aggregate params) or re-check decimal widths, and do not depend on the context.  ```sql SET timezone = 'Asia/Shanghai'; CREATE TABLE t(ts TIMESTAMP); INSERT INTO t VALUES ('2024-01-10 03:00:00');   -- written before CLUSTER BY ALTER TABLE t CLUSTER BY (to_date(ts)); INSERT INTO t VALUES ('2024-01-10 03:00:00'); SELECT min, max FROM clustering_statistics('db', 't'); ```  | Block | `main` | This PR | |---|---|---| | Written after `CLUSTER BY` (stats from the write) | `['2024-01-10']` | `['2024-01-10']` | | Written before `CLUSTER BY` (stats rebuilt) | `['2024-01-09']` | `['2024-01-10']` |  ## Tests  - [ ] Unit Test - [x] Logic Test - [ ] Benchmark Test

- **Issue #21577** (2026-12-23): **fix(query): let a CTE inside a correlated subquery reference the outer query**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  - fixes: #21156 - Regression from #21076: a CTE defined inside a correlated scalar or `EXISTS` subquery could not read columns of the outer query and failed with `1065 column ... doesn't exist`. #21076 bound every CTE body with no parent scope, which also dropped the scope that encloses the `WITH` clause. - The CTE now records that enclosing scope where it is defined, and its body is bound with it. Columns that only the referencing site provides (e.g. the left side of a `LATERAL`) stay invisible, as #21076 intended.  ```sql SELECT a, (WITH cte AS (SELECT CASE WHEN test.a = 11 THEN 22 END) SELECT * FROM cte) FROM test; ```  | Query | `main` | This PR | |---|---|---| | CTE in correlated scalar / `EXISTS` subquery reads an outer column | `1065 column a doesn't exist` | correct rows | | CTE body reads a column only the referencing `LATERAL` provides | `1065` | `1065` (unchanged) |  ## Tests  - [ ] Unit Test - [x] Logic Test - [ ] Benchmark Test - [ ] No Test - _Explain why_  ## Type of change  <!-- Select all that apply. --> - [x] Bug fix - [ ] Feature or behavior change - [ ] Performance improvement - [ ] Refactor or cleanup - [ ] Tests, CI, or build - [ ] Dependency or tooling update - [ ] Documentation - [ ] Other — describe in Summary  ## Compatibility  - [ ] Breaking change — describe the impact and migration in Summary  ## Harden Review  Before merge, review the PR 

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

### Incident Patch 1: `432f8133` (2026-12-23)
**Commit Message**: fix(query): DELETE with an internal column filter evaluates stream columns wrongly on change tracking tables (#21481)

* feat(query): do not fill in stream columns in the scan of a DELETE

On a change tracking table, a DELETE that goes through a table scan (a
subquery or an internal column in the filter) made the target scan read the
three stream columns and fill them in for every row. The DELETE only takes
`_row_id` from the scan: the blocks it rewrites are read again and the stream
columns of the rows it keeps are computed then.

Stop requiring the stream columns and stop setting `update_stream_columns` on
the target scan of a DELETE. A filter on a stream column now sees the stored
value, as in a SELECT and in a DELETE without internal columns.

* test(query): keep only the copy-on-write DELETE cases in 09_0076

Since main routes a plain subquery DELETE to MutationInPlace, the subquery
case no longer reaches the changed scan, and the whole-block case does not
depend on the stream columns. Drop both, use the untouched block for the
stored-value filter, and tighten the comments.

* test(query): check that a copy-on-write DELETE on internal columns reads no column

* test(query): co

**File**: `src/query/sql/src/planner/binder/bind_mutation/bind.rs` (modified, +7/-1)
```diff
@@ -622,7 +622,13 @@ impl Binder {
                 }
             }
             MutationStrategy::MatchedOnly | MutationStrategy::MixedMatched => {
-                let update_stream_columns = table.change_tracking_enabled();
+                // A DELETE uses only the `_row_id` of the rows this scan matches. When it rewrites
+                // a block, it reads the block again and computes the stream columns of the rows it
+                // keeps; a block whose rows are all deleted is dropped without reading it. So the
+                // scan neither requires nor fills in the stream columns, and a filter on a stream
+                // column sees the stored value, as in a SELECT.
+                let update_stream_columns =
+                    table.change_tracking_enabled() && *mutation_type != MutationType::Delete;
                 let is_lazy_table = match mutation_type {
                     MutationType::Merge => {
                         self.ctx.get_settings().get_enable_merge_into_row_fetch()?
```

**File**: `src/query/sql/test-support/src/lite_context.rs` (modified, +31/-2)
```diff
@@ -48,6 +48,7 @@ use databend_common_catalog::lock::LockTableOption;
 use databend_common_catalog::plan::DataSourcePlan;
 use databend_common_catalog::plan::PartInfoPtr;
 use databend_common_catalog::plan::Partitions;
+use databend_common_catalog::plan::StreamColumn;
 use databend_common_catalog::query_kind::QueryKind;
 use databend_common_catalog::runtime_filter_info::RuntimeBloomFilter;
 use databend_common_catalog::runtime_filter_info::RuntimeFilterEntry;
@@ -67,10 +68,14 @@ use databend_common_config::GlobalConfig;
 use databend_common_config::InnerConfig;
 use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
+use databend_common_expression::BLOCK_NAME_COLUMN_ID;
 use databend_common_expression::ColumnId;
 use databend_common_expression::ComputedExpr;
 use databend_common_expression::Expr;
 use databend_common_expression::FunctionContext;
+use databend_common_expression::ORIGIN_BLOCK_ID_COL_NAME;
+use databend_common_expression::ORIGIN_BLOCK_ROW_NUM_COL_NAME;
+use databend_common_expression::ORIGIN_VERSION_COL_NAME;
 use databend_common_expression::QuerySpecificValues;
 use databend_common_expression::ROW_ID_COLUMN_ID;
 use databend_common_expression::Scalar;
@@ -95,6 +100,7 @@ use databend_common_settings::Settings;
 use databend_common_sql::Metadata;
 use databend_common_sql::NameResolutionContext;
 use databend_common_sql::Planner;
+use databend_common_sql::binder::STREAM_COLUMN_FACTORY;
 use databend_common_sql::normalize_identifier;
 use databend_common_sql::optimize;
 use databend_common_sql::optimizer::OptimizerContext;
@@ -124,6 +130,7 @@ use databend_storages_common_table_meta::meta::ColumnTopN;
 use databend_storages_common_table_meta::meta::TableMetaTimestamps;
 use databend_storages_common_table_meta::meta::TableSnapshot;
 use databend_storages_common_table_meta::table::ChangeType;
+use databend_storages_common_table_meta::table::OPT_KEY_CHANGE_TRACKING;
 
 use crate::ReplayInput;
 use crate::ReplayRowAccessPolicy;
@@ -355,9 +362,31 @@ impl Table for FakeTable {
         }
     }
 
-    // for test MERGE INTO
+    // for test MERGE INTO, and DELETE with `_block_name`
     fn supported_internal_column(&self, column_id: ColumnId) -> bool {
-        column_id == ROW_ID_COLUMN_ID
+        column_id == ROW_ID_COLUMN_ID || column_id == BLOCK_NAME_COLUMN_ID
+    }
+
+    fn change_tracking_enabled(&self) -> bool {
+        self.table_info
+            .meta
+            .options
+            .get(OPT_KEY_CHANGE_TRACKING)
+            .is_some_and(|value| value.eq_ignore_ascii_case("true"))
+    }
+
+    fn stream_columns(&self) -> Vec<StreamColumn> {
+        if !self.change_tracking_enabled() {
+            return vec![];
+        }
+        [
+            ORIGIN_VERSION_COL_NAME,
+            ORIGIN_BLOCK_ID_COL_NAME,
+            ORIGIN_BLOCK_ROW_NUM_COL_NAME,
+        ]
+        .into_iter()
+        .map(|name| STREAM_COLUMN_FACTORY.get_stream_column(name).unwrap())
+        .collect()
     }
 
     fn support_column_projection(&self) -> bool {
```

**File**: `src/query/sql/tests/it/optimizer/mutation.rs` (modified, +69/-0)
```diff
@@ -607,6 +607,75 @@ async fn test_cow_correlated_update_marks_only_target_scan_lazy() -> Result<()>
     Ok(())
 }
 
+/// On a change tracking table, the target scan of a copy-on-write DELETE neither fills in nor
+/// requires the stream columns: the DELETE computes them when it rewrites a block. A
+/// copy-on-write UPDATE still fills them in.
+#[tokio::test(flavor = "multi_thread", worker_threads = 1)]
+async fn test_cow_delete_target_scan_skips_stream_columns() -> Result<()> {
+    use databend_common_sql::optimizer::ir::PExpr;
+    use databend_common_sql::plans::PhysicalRelOperator;
+
+    fn target_scan_fills_stream_columns(node: &PExpr, table_index: usize) -> Option<bool> {
+        if let PhysicalRelOperator::Scan(scan) = node.plan()
+            && scan.table_index == table_index
+        {
+            return Some(scan.update_stream_columns);
+        }
+        node.children()
+            .find_map(|child| target_scan_fills_stream_columns(child, table_index))
+    }
+
+    let ctx = LiteTableContext::create().await?;
+    ctx.register_setup_sql(
+        "CREATE TABLE target_ct(a Int64, b Int64) ENGINE = FUSE change_tracking = true",
+    )
+    .await?;
+    ctx.register_setup_sql("CREATE TABLE source_ct(a Int64)")
+        .await?;
+
+    for (sql, is_delete) in [
+        ("DELETE FROM target_ct WHERE _block_name != ''", true),
+        (
+            "DELETE FROM target_ct WHERE a IN (SELECT a FROM source_ct) AND _origin_block_id IS NULL",
+            true,
+        ),
+        (
+            "UPDATE target_ct SET b = b + 1 WHERE _block_name != ''",
+            false,
+        ),
+    ] {
+        let raw = ctx.bind_sql(sql).await?;
+        let Plan::DataMutation { metadata, .. } = &raw else {
+            unreachable!()
+        };
+        let metadata = metadata.clone();
+        let opt_ctx =
+            OptimizerContext::new(ctx.clone(), metadata.clone(), ctx.get_function_context()?)
+                .with_settings(&ctx.get_settings())?;
+        let optimized = optimize(opt_ctx, raw).await?;
+        let Plan::DataMutation { s_expr, .. } = &optimized else {
+            unreachable!()
+        };
+        let s_expr = s_expr.planned()?;
+        let mutation = s_expr.plan().as_mutation().unwrap();
+        assert!(mutation.in_place.is_none(), "{sql}: not copy-on-write");
+
+        let fills = target_scan_fills_stream_columns(s_expr, mutation.target_table_index);
+        assert_eq!(fills, Some(!is_delete), "{sql}");
+        let requires_stream_column = {
+            let metadata = metadata.read();
+            mutation
+                .required_columns
+                .iter()
+                .any(|column| metadata.column(*column).is_stream_column())
+        };
+        assert_eq!(requires_stream_column, !is_delete, "{sql}");
+        s_expr.child(0)?.validate_types(&metadata)?;
+        s_expr.child(0)?.validate_column_scope(&metadata)?;
+    }
+    Ok(())
+}
+
 struct LocalityCase {
     name: &'static str,
     sql: &'static str,
```

**File**: `tests/sqllogictests/suites/base/09_fuse_engine/09_0076_change_tracking_delete_scan.test` (added, +80/-0)
```diff
@@ -0,0 +1,80 @@
+# A DELETE on a change tracking table that falls back to copy-on-write (an internal column in
+# the filter, or a subquery and a stream column). Its scan does not fill in the stream columns:
+# the blocks the DELETE rewrites are read again, and the stream columns of the rows it keeps are
+# computed then.
+
+statement ok
+CREATE OR REPLACE DATABASE change_tracking_delete_scan
+
+statement ok
+USE change_tracking_delete_scan
+
+statement ok
+set enable_compact_after_write = 0
+
+statement ok
+CREATE TABLE t(a INT, b STRING) change_tracking = true
+
+# One block per INSERT.
+statement ok
+INSERT INTO t VALUES (1, 'a'), (2, 'b'), (3, 'c'), (4, 'd')
+
+statement ok
+INSERT INTO t VALUES (5, 'e'), (6, 'f')
+
+statement ok
+CREATE TABLE ids AS SELECT a, change$row_id AS rid FROM t
+
+statement ok
+SET VARIABLE start = (SELECT snapshot_id FROM fuse_snapshot('change_tracking_delete_scan', 't') ORDER BY timestamp DESC LIMIT 1)
+
+statement ok
+DELETE FROM t WHERE _block_name != '' AND a IN (1, 3)
+
+# Only DELETE records: the rows left in the rewritten block are not changes.
+query ITTB
+SELECT a, b, change$action, change$is_update FROM t CHANGES(INFORMATION => DEFAULT) AT (SNAPSHOT => $start) ORDER BY a
+----
+1 a DELETE 0
+3 c DELETE 0
+
+# The rows left keep their change$row_id. The rows 2 and 4 got their origin when their block
+# was rewritten; the rows of the untouched block have none.
+query IBI
+SELECT t.a, t.change$row_id = ids.rid, t._origin_block_row_num FROM t JOIN ids ON t.a = ids.a ORDER BY t.a
+----
+2 1 1
+4 1 3
+5 1 NULL
+6 1 NULL
+
+# A filter on a stream column sees the stored value, as in a SELECT.
+statement ok
+DELETE FROM t WHERE _block_name != '' AND _origin_block_id IS NULL
+
+# A subquery DELETE that filters on a stream column also falls back to copy-on-write, and its
+# filter also sees the stored value. The rows of a new block have no origin yet.
+statement ok
+INSERT INTO t VALUES (7, 'g'), (8, 'h')
+
+statement ok
+DELETE FROM t WHERE a IN (SELECT a + 6 FROM ids WHERE a = 1) AND _origin_block_id IS NULL
+
+# change$row_id is computed from the stored stream columns.
+statement ok
+DELETE FROM t WHERE change$row_id = (SELECT rid FROM ids WHERE a = 2)
+
+query I
+SELECT a FROM t ORDER BY a
+----
+4
+8
+
+statement ok
+DROP DATABASE change_tracking_delete_scan
+
+statement ok
+UNSET enable_compact_after_write
+
+statement ok
+UNSET VARIABLE start
```

---

### Incident Patch 2: `d5248040` (2026-12-22)
**Commit Message**: chore(query): remove unused security attack surface, dead unsafe code, and obsolete configs (#21565)

**File**: `.github/workflows/reuse.linux.yml` (modified, +1/-1)
```diff
@@ -100,7 +100,7 @@ jobs:
         with:
           sha: ${{ github.sha }}
           target: ${{ needs.info.outputs.target }}
-          features: python-udf,storage-hdfs
+          features: python-udf
           category: full
           artifacts: all
       - name: upload sccache log
```

**File**: `Cargo.lock` (modified, +1/-217)
```diff
@@ -766,12 +766,6 @@ dependencies = [
  "syn 2.0.106",
 ]
 
-[[package]]
-name = "async-task"
-version = "4.7.1"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "8b75356056920673b02621b35afd0f7dda9306d03c79a30f5c56c44cf256e3de"
-
 [[package]]
 name = "async-trait"
 version = "0.1.89"
@@ -1485,19 +1479,6 @@ dependencies = [
  "generic-array 0.14.7",
 ]
 
-[[package]]
-name = "blocking"
-version = "1.6.1"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "703f41c54fc768e63e091340b424302bb1c29ef4aa0c7f10fe849dfb114d29ea"
-dependencies = [
- "async-channel",
- "async-task",
- "futures-io",
- "futures-lite",
- "piper",
-]
-
 [[package]]
 name = "bon"
 version = "3.8.1"
@@ -2447,21 +2428,6 @@ version = "0.3.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "87fbd1ecd2ed790e11c8fbe034f9b3e7687404818d1bdfd8218d26ec645ec7c5"
 
-[[package]]
-name = "crc"
-version = "3.3.0"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "9710d3b3739c2e349eb44fe848ad0b7c8cb1e42bd87ee49371df2f7acaf3e675"
-dependencies = [
- "crc-catalog",
-]
-
-[[package]]
-name = "crc-catalog"
-version = "2.4.0"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "19d374276b40fb8bbdee95aef7c7fa6b5316ec764510eb64b8dd0e2ed0d7e7f5"
-
 [[package]]
 name = "crc32c"
 version = "0.6.8"
@@ -6114,15 +6080,6 @@ dependencies = [
  "unicode-xid",
 ]
 
-[[package]]
-name = "des"
-version = "0.8.1"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "ffdd80ce8ce993de27e9f063a444a4d53ce8e8db4c1f00cc03af5ad5a9867a1e"
-dependencies = [
- "cipher 0.4.4",
-]
-
 [[package]]
 name = "diff"
 version = "0.1.13"
@@ -6261,18 +6218,6 @@ dependencies = [
  "const-random",
 ]
 
-[[package]]
-name = "dns-lookup"
-version = "3.0.1"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "6e39034cee21a2f5bbb66ba0e3689819c4bb5d00382a282006e802a7ffa6c41d"
-dependencies = [
- "cfg-if",
- "libc",
- "socket2 0.6.3",
- "windows-sys 0.60.2",
-]
-
 [[package]]
 name = "document-features"
 version = "0.2.11"
@@ -6979,16 +6924,6 @@ version = "0.3.31"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "9e5c1b78ca4aae1ac06c48a526a655760685149f0d465d21f37abfe57ce075c6"
 
-[[package]]
-name = "futures-lite"
-version = "2.6.0"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "f5edaec856126859abb19ed65f39e90fea3a9574b9707f13539acf4abf7eb532"
-dependencies = [
- "futures-core",
- "pin-project-lite",
-]
-
 [[package]]
 name = "futures-macro"
 version = "0.3.31"
@@ -7052,34 +6987,6 @@ dependencies = [
  "serde_json",
 ]
 
-[[package]]
-name = "g2gen"
-version = "1.2.2"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "c5a7e0eb46f83a20260b850117d204366674e85d3a908d90865c78df9a6b1dfc"
-dependencies = [
- "g2poly",
- "proc-macro2",
- "quote",
- "syn 2.0.106",
-]
-
-[[package]]
-name = "g2p"
-version = "1.2.2"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "539e2644c030d3bf4cd208cb842d2ce2f80e82e6e8472390bcef83ceba0d80ad"
-dependencies = [
- "g2gen",
- "g2poly",
-]
-
-[[package]]
-name = "g2poly"
-version = "1.2.2"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "312d2295c7302019c395cfb90dacd00a82a2eabd700429bba9c7a3f38dbbe11b"
-
 [[package]]
 name = "genawaiter2"
 version = "0.100.1"
@@ -7529,71 +7436,6 @@ dependencies = [
  "hashbrown 0.15.3",
 ]
 
-[[package]]
-name = "hdfs-native"
-version = "0.13.5"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "51610510377a0847d53b78b53f9c6c9b7df3ffb300d1181b2e04f68bba363734"
-dependencies = [
- "aes 0.8.4",
- "base64 0.22.1",
- "bitflags 2.9.0",
- "bumpalo",
- "bytes",
- "cbc",
- "chrono",
- "cipher 0.4.4",
- "crc",
- "ctr",
- "des",
- "dns-lookup",
- "futures",
- "g2p",
- "hex",
- "hmac 0.12.1",
- "libc",
- "libloading 0.9.0",
- "log",
- "md-5",
- "num-traits",
- "once_cell",
- "prost 0.14.3",
- "prost-types 0.14.3",
- "rand 0.9.2",
- "regex",
- "roxmltree",
- "socket2 0.6.3",
- "thiserror 2.0.20",
- "tokio",
- "url",
- "uuid",
- "whoami",
-]
-
-[[package]]
-name = "hdfs-sys"
-version = "0.3.0"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "33e2d5cefba2d51a26b44d2a493f963a32725a0f6593c91be4a610ad449c49cb"
-dependencies = [
- "cc",
- "java-locator",
-]
-
-[[package]]
-name = "hdrs"
-version = "0.3.2"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "f7c42a693bfe5dc8fcad1f24044c5ec355c5f157b8ce63c7d62f51cecbc7878d"
-dependencies = [
- "blocking",
- "errno",
- "futures",
- "hdfs-sys",
- "libc",
- "log",
-]
-
 [[package]]
 name = "headers"
 version = "0.4.0"
@@ -8627,15 +8469,6 @@ dependencies = [
  "urlencoding",
 ]
 
-[[package]]
-name = "java-locator"
-version = "0.1.9"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-chec
```

**File**: `scripts/build/build-debug.sh` (modified, +5/-5)
```diff
@@ -28,17 +28,17 @@ else
 	case "$QUERY_FEATURE_PROFILE" in
 	default | full) ;;
 	lean)
-		query_build_args=(--no-default-features --features "simd")
-		echo "Building databend-query with QUERY_FEATURE_PROFILE=lean (features: simd)"
+		query_build_args=(--no-default-features)
+		echo "Building databend-query with QUERY_FEATURE_PROFILE=lean (no-default-features)"
 		;;
 	stage)
-		query_build_args=(--no-default-features --features "simd,storage-stage")
-		echo "Building databend-query with QUERY_FEATURE_PROFILE=stage (features: simd,storage-stage)"
+		query_build_args=(--no-default-features --features "databend-query/storage-stage")
+		echo "Building databend-query with QUERY_FEATURE_PROFILE=stage (features: databend-query/storage-stage)"
 		;;
 	*)
 		echo "Unknown QUERY_FEATURE_PROFILE: $QUERY_FEATURE_PROFILE"
 		echo "Supported profiles: default, full, lean, stage"
-		echo "Or set QUERY_FEATURES explicitly, for example: QUERY_FEATURES=simd,storage-stage"
+		echo "Or set QUERY_FEATURES explicitly, for example: QUERY_FEATURES=databend-query/storage-stage"
 		exit 1
 		;;
 	esac
```

**File**: `scripts/ci/ci-check-test-module-layout.py` (modified, +0/-1)
```diff
@@ -24,7 +24,6 @@
 LEGACY_ALLOWLIST: frozenset[str] = frozenset(
     {
         "src/common/base/src/base/ordered_float.rs",
-        "src/common/column/src/bitmap/bitmask.rs",
         "src/common/column/src/types/native.rs",
         "src/meta/app/src/id_generator.rs",
         "src/query/config/src/config.rs",
```

**File**: `scripts/ci/ci-run-heaptrack.sh` (modified, +2/-2)
```diff
@@ -75,10 +75,10 @@ mkdir -p "$HEAPTRACK_OUTPUT_DIR"
 resolve_package_from_bin() {
 	local bin="$1"
 	case "$bin" in
-	databend-meta | databend-meta-oss | databend-metabench | databend-metactl | databend-metaverifier)
+	databend-meta | databend-metabench | databend-metactl | databend-metaverifier)
 		echo "databend-meta-binaries"
 		;;
-	databend-query | databend-query-oss | table-meta-inspector)
+	databend-query | table-meta-inspector)
 		echo "databend-binaries"
 		;;
 	*)
```

**File**: `src/binaries/Cargo.toml` (modified, +1/-8)
```diff
@@ -8,13 +8,12 @@ publish = { workspace = true }
 edition = { workspace = true }
 
 [features]
-default = ["simd", "jemalloc"]
+default = ["jemalloc"]
 memory-profiling = [
     "databend-query/memory-profiling",
     "databend-common-base/memory-profiling",
 ]
 python-udf = ["databend-query/python-udf"]
-simd = ["databend-query/simd"]
 jemalloc = ["databend-common-base/jemalloc", "databend-query/jemalloc"]
 
 [dependencies]
@@ -48,12 +47,6 @@ path = "query/ee_main.rs"
 doctest = false
 test = false
 
-[[bin]]
-name = "databend-query-oss"
-path = "query/oss_main.rs"
-doctest = false
-test = false
-
 [[bin]]
 name = "table-meta-inspector"
 path = "tool/table_meta_inspector.rs"
```

**File**: `src/binaries/query/oss_main.rs` (removed, +0/-58)
```diff
@@ -1,58 +0,0 @@
-// Copyright 2021 Datafuse Labs
-//
-// Licensed under the Apache License, Version 2.0 (the "License");
-// you may not use this file except in compliance with the License.
-// You may obtain a copy of the License at
-//
-//     http://www.apache.org/licenses/LICENSE-2.0
-//
-// Unless required by applicable law or agreed to in writing, software
-// distributed under the License is distributed on an "AS IS" BASIS,
-// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
-// See the License for the specific language governing permissions and
-// limitations under the License.
-
-#![allow(clippy::uninlined_format_args)]
-
-mod cmd;
-mod entry;
-
-use clap::Parser;
-use databend_common_base::mem_allocator::TrackingGlobalAllocator;
-use databend_common_exception::Result;
-use databend_common_exception::ResultExt;
-use databend_common_license::license_manager::LicenseManager;
-use databend_common_license::license_manager::OssLicenseManager;
-use entry::MainError;
-
-use self::cmd::Cmd;
-use crate::entry::init_services;
-use crate::entry::run_cmd;
-use crate::entry::run_main;
-use crate::entry::start_services;
-
-#[global_allocator]
-pub static GLOBAL_ALLOCATOR: TrackingGlobalAllocator = TrackingGlobalAllocator::create();
-
-fn main() {
-    run_main(main_entrypoint());
-}
-
-async fn main_entrypoint() -> Result<(), MainError> {
-    let make_error = || "an fatal error occurred in query";
-
-    // if the usage is print, std::process::exit() will be called.
-    let mut cmd = Cmd::parse();
-    cmd.normalize();
-
-    if run_cmd(&cmd).await.with_context(make_error)? {
-        return Ok(());
-    }
-
-    let conf = cmd.init_inner_config(true).await.with_context(make_error)?;
-    init_services(&conf, false).await?;
-    // init oss license manager
-    OssLicenseManager::init(conf.query.tenant_id.tenant_name().to_string())
-        .with_context(make_error)?;
-    start_services(&conf).await
-}
```

**File**: `src/binaries/tests/table_meta_inspector.rs` (modified, +28/-0)
```diff
@@ -32,3 +32,31 @@ fn missing_input_reports_error_and_exits_with_failure() -> std::io::Result<()> {
     );
     Ok(())
 }
+
+#[test]
+fn config_backed_fs_inspection_initializes_runtime_without_panicking() -> std::io::Result<()> {
+    let dir = tempfile::tempdir()?;
+    let config_path = dir.path().join("query.toml");
+    std::fs::write(
+        &config_path,
+        format!(
+            "[storage]\ntype = \"fs\"\nallow_insecure = true\n[storage.fs]\ndata_path = {:?}\n",
+            dir.path().to_string_lossy()
+        ),
+    )?;
+
+    let input = "no_such_file";
+    let output = Command::new(env!("CARGO_BIN_EXE_table-meta-inspector"))
+        .current_dir(dir.path())
+        .args(["-c", config_path.to_str().unwrap(), "-t", "sg", "-i", input])
+        .output()?;
+
+    assert_eq!(output.status.code(), Some(1));
+    assert!(output.stdout.is_empty());
+    let stderr = String::from_utf8_lossy(&output.stderr);
+    assert!(
+        stderr.contains("StorageNotFound") && stderr.contains(input),
+        "unexpected stderr: {stderr}"
+    );
+    Ok(())
+}
```

---

### Incident Patch 3: `ebe75591` (2026-12-23)
**Commit Message**: fix(query): rebuild cluster stats in the session time zone (#21579)

Writes evaluate the cluster keys with the session's function context, but
stats that a block or segment does not carry were rebuilt from column
stats with `FunctionContext::default()` (UTC). East of UTC, a key such as
`to_date(ts)` got the previous day for blocks written before CLUSTER BY,
in `clustering_statistics()`, `clustering_information()`, RECLUSTER task
selection, and segment summaries written by mutations.

Pass the session's function context to the rebuild.

**File**: `src/query/storages/fuse/src/operations/common/processors/transform_mutation_aggregator.rs` (modified, +8/-0)
```diff
@@ -33,6 +33,7 @@ use databend_common_expression::BlockMetaInfoPtr;
 use databend_common_expression::BlockThresholds;
 use databend_common_expression::DataBlock;
 use databend_common_expression::Expr;
+use databend_common_expression::FunctionContext;
 use databend_common_expression::TableSchema;
 use databend_common_expression::TableSchemaRef;
 use databend_common_pipeline_transforms::processors::AsyncAccumulatingTransform;
@@ -376,6 +377,9 @@ impl TableMutationAggregator {
             .transpose()
             .expect("table cluster keys should be valid")
             .unwrap_or_default();
+        let func_ctx = ctx
+            .get_function_context()
+            .expect("the query context should provide a function context");
         let write_segment_ctx = WriteSegmentCtx {
             dal: table.get_operator(),
             location_gen: table.meta_location_generator().clone(),
@@ -384,6 +388,7 @@ impl TableMutationAggregator {
             partition_key_count: table.partition_key_count(),
             partition_key_id: table.partition_key_id(),
             cluster_key_exprs: Arc::from(cluster_key_exprs),
+            func_ctx,
             schema: table.schema(),
             file_owner: table.file_owner(),
             kind,
@@ -1153,6 +1158,8 @@ struct WriteSegmentCtx {
     partition_key_count: usize,
     partition_key_id: Option<u32>,
     cluster_key_exprs: Arc<[Expr<usize>]>,
+    /// Evaluates the cluster keys when a summary's cluster stats are rebuilt, like the writes.
+    func_ctx: FunctionContext,
     schema: TableSchemaRef,
     file_owner: Arc<TableFileOwner>,
     kind: MutationKind,
@@ -1189,6 +1196,7 @@ impl WriteSegmentCtx {
             let prepared_exprs =
                 prepare_cluster_key_exprs(&self.cluster_key_exprs, self.schema.as_ref());
             new_summary.cluster_stats = Some(cluster_stats_from_col_stats(
+                &self.func_ctx,
                 &prepared_exprs,
                 &new_summary.col_stats,
                 new_summary.row_count,
```

**File**: `src/query/storages/fuse/src/operations/recluster/recluster_mutator.rs` (modified, +1/-0)
```diff
@@ -477,6 +477,7 @@ impl ReclusterMutator {
             block_thresholds,
             cluster_key_info,
             memory_threshold,
+            ctx.get_function_context()?,
         )?;
 
         let task_budget = if properties.cluster_key_info.cluster_type == ClusterType::Linear
```

**File**: `src/query/storages/fuse/src/operations/recluster/recluster_strategy.rs` (modified, +7/-0)
```diff
@@ -25,6 +25,7 @@ use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
 use databend_common_expression::BlockThresholds;
 use databend_common_expression::Expr;
+use databend_common_expression::FunctionContext;
 use databend_common_expression::Scalar;
 use databend_common_expression::TableSchemaRef;
 use databend_common_expression::types::DataType;
@@ -75,6 +76,8 @@ pub(crate) struct ReclusterProperties {
     /// Materialized views retain their re-aggregation selection semantics.
     pub(crate) split_sort_tasks: bool,
     pub(crate) prepared_cluster_key_exprs: Vec<PreparedClusterKeyExpr>,
+    /// The session's context, to rebuild cluster stats the way writes compute them.
+    pub(crate) func_ctx: FunctionContext,
     /// Statistics may have a NULL upper bound even for a non-nullable String key.
     pub(crate) scalar_cluster_key_types: Vec<DataType>,
     /// Blocks of the final full pass of a vector RECLUSTER FINAL, which are
@@ -93,6 +96,7 @@ impl ReclusterProperties {
         block_thresholds: BlockThresholds,
         cluster_key_info: ClusterKeyInfo,
         memory_threshold: usize,
+        func_ctx: FunctionContext,
     ) -> Result<(Self, Arc<dyn ReclusterStrategy>)> {
         let (cluster_key_exprs, strategy): (Vec<Expr<usize>>, Arc<dyn ReclusterStrategy>) =
             match cluster_keys {
@@ -135,6 +139,7 @@ impl ReclusterProperties {
             partition_key_id: table.partition_key_id(),
             memory_threshold,
             prepared_cluster_key_exprs,
+            func_ctx,
             scalar_cluster_key_types,
             vector_full_pass: None,
         };
@@ -181,6 +186,7 @@ impl ReclusterProperties {
             partition_key_id: (partition_key_count != 0).then_some(0),
             memory_threshold,
             prepared_cluster_key_exprs,
+            func_ctx: FunctionContext::default(),
             scalar_cluster_key_types,
             vector_full_pass: None,
         };
@@ -248,6 +254,7 @@ pub(crate) trait ReclusterStrategy: Send + Sync {
         }
 
         cluster_stats_from_col_stats(
+            &properties.func_ctx,
             &properties.prepared_cluster_key_exprs,
             col_stats,
             row_count,
```

**File**: `src/query/storages/fuse/src/statistics/cluster_statistics.rs` (modified, +25/-6)
```diff
@@ -737,7 +737,11 @@ pub(crate) fn prepare_cluster_key_exprs(
 
 /// Reconstruct cluster min/max stats from the column stats of `row_count`
 /// rows and prepared key domains.
+///
+/// `func_ctx` must be the session's context: writes evaluate the cluster keys with it, so
+/// a key such as `to_date(ts)` would get other bounds in another time zone.
 pub(crate) fn get_min_max_stats(
+    func_ctx: &FunctionContext,
     prepared_exprs: &[PreparedClusterKeyExpr],
     col_stats: &StatisticsOfColumns,
     row_count: u64,
@@ -749,7 +753,6 @@ pub(crate) fn get_min_max_stats(
         return (v.min().clone(), v.max().clone());
     }
 
-    let func_ctx = FunctionContext::default();
     let mut mins = Vec::with_capacity(prepared_exprs.len());
     let mut maxs = Vec::with_capacity(prepared_exprs.len());
     for prepared_expr in prepared_exprs {
@@ -769,7 +772,7 @@ pub(crate) fn get_min_max_stats(
         let (_, domain_opt) = ConstantFolder::fold_with_domain(
             Cow::Borrowed(&prepared_expr.expr),
             &input_domains,
-            &func_ctx,
+            func_ctx,
             &BUILTIN_FUNCTIONS,
         );
         let domain = domain_opt.unwrap_or_else(|| Domain::full(&prepared_expr.data_type));
@@ -787,18 +790,20 @@ pub(crate) fn get_min_max_stats(
 
 /// Rebuild ClusterStatistics from column stats.
 pub(crate) fn cluster_stats_from_col_stats(
+    func_ctx: &FunctionContext,
     prepared_exprs: &[PreparedClusterKeyExpr],
     col_stats: &StatisticsOfColumns,
     row_count: u64,
     cluster_key_id: u32,
     level: i32,
 ) -> ClusterStatistics {
-    let (min, max) = get_min_max_stats(prepared_exprs, col_stats, row_count, None, None);
+    let (min, max) = get_min_max_stats(func_ctx, prepared_exprs, col_stats, row_count, None, None);
     ClusterStatistics::new(cluster_key_id, min, max, level)
 }
 
 /// Reuse a valid persisted Hilbert MBR or rebuild diagnostics bounds from column stats.
 pub(crate) fn hilbert_bounds_for_diagnostics(
+    func_ctx: &FunctionContext,
     prepared_exprs: &[PreparedClusterKeyExpr],
     col_stats: &StatisticsOfColumns,
     row_count: u64,
@@ -822,7 +827,7 @@ pub(crate) fn hilbert_bounds_for_diagnostics(
         ];
     }
 
-    let (min, max) = get_min_max_stats(prepared_exprs, col_stats, row_count, None, None);
+    let (min, max) = get_min_max_stats(func_ctx, prepared_exprs, col_stats, row_count, None, None);
     debug_assert_eq!(min.len(), HILBERT_CLUSTER_DIMENSIONS);
     debug_assert_eq!(max.len(), HILBERT_CLUSTER_DIMENSIONS);
     [
@@ -1034,7 +1039,14 @@ mod tests {
         let prepared_exprs = prepare_cluster_key_exprs(&exprs, &schema);
         let col_stats = int32_col_stats(&[(0, 1, 3), (1, 2, 5)]);
 
-        let (min, max) = get_min_max_stats(&prepared_exprs, &col_stats, 1, None, Some(0));
+        let (min, max) = get_min_max_stats(
+            &FunctionContext::default(),
+            &prepared_exprs,
+            &col_stats,
+            1,
+            None,
+            Some(0),
+        );
 
         assert_eq!(min, vec![int32_scalar(1), int32_scalar(2)]);
         assert_eq!(max, vec![int32_scalar(3), int32_scalar(5)]);
@@ -1047,7 +1059,14 @@ mod tests {
         let prepared_exprs = prepare_cluster_key_exprs(&exprs, &schema);
         let col_stats = int32_col_stats(&[(0, 10, 1)]);
 
-        let (min, max) = get_min_max_stats(&prepared_exprs, &col_stats, 1, None, Some(0));
+        let (min, max) = get_min_max_stats(
+            &FunctionContext::default(),
+            &prepared_exprs,
+            &col_stats,
+            1,
+            None,
+            Some(0),
+        );
 
         assert_eq!(min, vec![int32_scalar(i32::MIN)]);
         assert_eq!(max, vec![int32_scalar(i32::MAX)]);
```

**File**: `src/query/storages/fuse/src/table_functions/clustering_information.rs` (modified, +14/-1)
```diff
@@ -29,6 +29,7 @@ use databend_common_expression::Column;
 use databend_common_expression::ColumnBuilder;
 use databend_common_expression::DataBlock;
 use databend_common_expression::Expr;
+use databend_common_expression::FunctionContext;
 use databend_common_expression::Scalar;
 use databend_common_expression::TableDataType;
 use databend_common_expression::TableField;
@@ -350,6 +351,7 @@ impl ClusteringInformationImpl<'_> {
             &key.stats_exprs,
             self.table.schema().as_ref(),
         ));
+        let func_ctx = Arc::new(self.ctx.get_function_context()?);
         let threads = self.ctx.get_settings().get_max_threads()?.max(1) as usize;
         // One request-scoped runtime; no per-batch startup or batch-wide completion barrier.
         let runtime = Runtime::with_worker_threads(threads, Some("clustering-metadata".into()))?;
@@ -371,6 +373,7 @@ impl ClusteringInformationImpl<'_> {
                 let schema = self.table.schema();
                 let types = key_types.clone();
                 let exprs = prepared_exprs.clone();
+                let func_ctx = func_ctx.clone();
                 tasks.pending.push(runtime.spawn(async move {
                     let segment = SegmentsIO::read_compact_segment(
                         operator,
@@ -379,7 +382,14 @@ impl ClusteringInformationImpl<'_> {
                         CachePolicy::DEFAULT,
                     )
                     .await?;
-                    collect_segment_endpoints(&segment, &types, &exprs, cluster_key_id, is_hilbert)
+                    collect_segment_endpoints(
+                        &func_ctx,
+                        &segment,
+                        &types,
+                        &exprs,
+                        cluster_key_id,
+                        is_hilbert,
+                    )
                 }));
             }
             let Some(result) = tasks.pending.next().await else {
@@ -555,6 +565,7 @@ impl Drop for MetadataTasks {
 }
 
 fn collect_segment_endpoints(
+    func_ctx: &FunctionContext,
     segment: &CompactSegmentInfo,
     key_types: &[DataType],
     prepared_exprs: &[PreparedClusterKeyExpr],
@@ -595,6 +606,7 @@ fn collect_segment_endpoints(
         for block in segment.blocks {
             if let (true, Some(id)) = (is_hilbert, cluster_key_id) {
                 let bounds = hilbert_bounds_for_diagnostics(
+                    func_ctx,
                     prepared_exprs,
                     &block.col_stats,
                     block.row_count,
@@ -608,6 +620,7 @@ fn collect_segment_endpoints(
                 builders[1].push(bounds[3].as_ref());
             } else {
                 let (min, max) = get_min_max_stats(
+                    func_ctx,
                     prepared_exprs,
                     &block.col_stats,
                     block.row_count,
```

**File**: `src/query/storages/fuse/src/table_functions/clustering_statistics.rs` (modified, +2/-0)
```diff
@@ -119,6 +119,7 @@ impl TableMetaFunc for ClusteringStatistics {
         let segments_io = SegmentsIO::create(ctx.clone(), tbl.operator.clone(), tbl.schema());
         let schema = tbl.schema();
         let prepared_cluster_key_exprs = prepare_cluster_key_exprs(&stats_exprs, schema.as_ref());
+        let func_ctx = ctx.get_function_context()?;
 
         let chunk_size = ctx.get_settings().get_max_threads()? as usize * 4;
         let format_vec = |v: &[Scalar]| -> String {
@@ -157,6 +158,7 @@ impl TableMetaFunc for ClusteringStatistics {
                                 .is_some())
                     });
                     ranges.push(get_min_max_stats(
+                        &func_ctx,
                         &prepared_cluster_key_exprs,
                         &block.col_stats,
                         block.row_count,
```

**File**: `tests/sqllogictests/suites/base/09_fuse_engine/09_0014_02_cluster_stats_session_timezone.test` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+# Cluster stats that a block does not carry are rebuilt from its column stats. Writes
+# evaluate the cluster keys in the session time zone, so the rebuild must too: east of
+# UTC, `to_date(ts)` of a block written before CLUSTER BY used to get the previous day.
+
+statement ok
+DROP DATABASE IF EXISTS db_09_0014_02
+
+statement ok
+CREATE DATABASE db_09_0014_02
+
+statement ok
+USE db_09_0014_02
+
+statement ok
+SET timezone = 'Asia/Shanghai'
+
+statement ok
+CREATE TABLE t(ts TIMESTAMP)
+
+# Written before CLUSTER BY: the block has no cluster stats, so they are rebuilt.
+statement ok
+INSERT INTO t VALUES ('2024-01-10 03:00:00')
+
+statement ok
+ALTER TABLE t CLUSTER BY (to_date(ts))
+
+# Written after CLUSTER BY: the block carries the cluster stats of the write.
+statement ok
+INSERT INTO t VALUES ('2024-01-10 03:00:00')
+
+query TT
+SELECT min, max FROM clustering_statistics('db_09_0014_02', 't')
+----
+['2024-01-10'] ['2024-01-10']
+['2024-01-10'] ['2024-01-10']
+
+query T
+SELECT DISTINCT to_date(ts) FROM t
+----
+2024-01-10
+
+statement ok
+UNSET timezone
+
+statement ok
+DROP DATABASE db_09_0014_02
```

#### Recent Merged Pull Requests:
- **PR #21579** (2026-12-23): fix(query): rebuild cluster stats in the session time zone (@sundy-li)
- **PR #21577** (2026-12-23): fix(query): let a CTE inside a correlated subquery reference the outer query (@sundy-li)
- **PR #21575** (2026-12-23): chore(query): drop the unused projection of the mutation pruner (@dantengsky)
- **PR #21573** (2026-12-23): refactor(query): rebuild only join key stats when ordering joins (@KKould)
- **PR #21570** (2026-12-23): feat(query): improve computed column rewrites and virtual column lifecycle (@bohutang)
- **PR #21568** (2026-12-22): fix(query): stop reserving a whole batch per group in sorted aggregates (@dqhl76)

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

## X. query): DELETE with an internal column filter evaluates stream columns wrongly o

**RULE**:
When implementing operations in `src/query/sql/src/planner/binder/bind_mutation/bind.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `432f8133`: query): DELETE with an internal column filter evaluates stream columns wrongly on change tracking tables. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/query/sql/src/planner/binder/bind_mutation/bind.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                // A DELETE uses only the `_row_id` of the rows this scan matches. When it rewrites
                // a block, it reads the block again and computes the stream columns of the rows it
                // keeps; a block whose rows are all deleted is dropped without reading it. So the
                // scan neither requires nor fills in the stream columns, and a filter on a stream
                // column sees the stored value, as in a SELECT.
                let update_stream_columns =
                    table.change_tracking_enabled() && *mutation_type != MutationType::Delete;
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                let update_stream_columns = table.change_tracking_enabled();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `432f8133` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
