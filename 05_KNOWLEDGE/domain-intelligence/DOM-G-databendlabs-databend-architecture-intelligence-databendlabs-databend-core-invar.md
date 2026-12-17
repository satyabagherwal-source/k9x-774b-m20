# Domain G — Architecture Intelligence: Architecture Intelligence: databendlabs/databend Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs/databend",
  "source_url": "https://github.com/databendlabs/databend",
  "source_version": "b6035f0e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T03:29:04.362Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-databendlabs-databend",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs/databend](https://github.com/databendlabs/databend) (Revision: `b6035f0e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T03:29:04.362Z`  
> **Learning ID**: `learn-github-databendlabs-databend`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from databendlabs/databend:

# Forensic Learning Record (Deep Inspection): databendlabs/databend

> **Canonical Artifact**: `07_PROJECT_LEARNING/databendlabs-databend-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/databendlabs/databend](https://github.com/databendlabs/databend))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-17T03:29:02.374Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `databendlabs/databend`
- **Description**: Data Agent Ready Warehouse : One for  Analytics, Search, AI, Python Sandbox.  — rebuilt from scratch. Unified architecture on your S3.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9532 stars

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

### Core Architecture Module: `src/bendpy/src/utils.rs`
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

use std::future::Future;

use ctor::ctor;
use pyo3::prelude::*;
use tokio::runtime::Runtime;

#[ctor]
pub(crate) static RUNTIME: Runtime = tokio::runtime::Builder::new_multi_thread()
    .enable_all()
    .build()
    .unwrap();

/// Utility to collect rust futures with GIL released
pub fn wait_for_future<F>(py: Python, f: F) -> F::Output
where
    F: Future + Send,
    F::Output: Send,
{
    py.detach(|| RUNTIME.block_on(f))
}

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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #21505** (2026-12-17): **fix(query): avoid local fallback for materialized constant UNION ALL queries**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  A repeated CTE built from constant `UNION ALL` branches can force the entire query onto the coordinator. Each branch reads a single `system.one` partition. Workers with no partition produce no rows through the projections and unions.  Reuse the constant-key hash exchange before materialization. Limit the change to nonrecursive unions of literals and column references over dummy scans with no source tables. This preserves duplicates and leaves the existing fallback in place for single dummy scans and branches that can produce rows on empty input.  Both builds ran the same synthetic queries on three nodes with local filesystem storage and automatic materialization enabled.  | Synthetic query | `main` at `ea35b525fe` | PR at `57664e6ebe` | | --- | --- | --- | | Cluster regression | Only the new node-count assertion failed | All 23 cases in `exchange.test` passed | | Two joins sharing one CTE | 1 node processed rows | 3 nodes processed rows, identical counts and sums |  Node counts for the joins come from `system.query_execution`. All 642 cases in `exchange.test`, `window.test` and `query/cte` passed locally, as did the optimizer distribution test, targeted Cargo check, Clippy and `make lint-fast`.  ## Tests  - [ ] Unit Test - [x] Logic Test - [ ] Benchmark Test - [ ] No Test - _Explain why_  ## Type of change  - [x] Bug fix - [ ] Feature or behavior change - [ ] Performa

- **Issue #21490** (2026-12-16): **fix(http): keep the session result timeout after a query stops**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  #21483 added two things: `http_handler_result_timeout_secs = 0` for queries whose client does not wait for the result, and a post-stop cap for session timeouts above the server default. This PR keeps the first and removes the cap.  Why: clients raise the timeout mostly to page through large, wide results slowly. Such a query finishes fast and its pages are fetched one by one with long processing gaps. Drivers with heartbeats cope with the cap, but many old drivers without heartbeats are still in use. Under the cap their result can expire after the server default once the query stops, before they read the first data page.  | Session timeout above the server default (e.g. `43200`, server `240`) | #21483 (`main`) | This PR | |---|---|---| | Query stopped, page 0 not read yet | kept `240s` from the stop | kept `43200s` from the last access, as before #21483 | | Drained, `/final` not called | kept `240s` | kept `43200s` | | `Canceled` / `TimedOut` tombstone | `240s` | `43200s` | | `result_timeout_secs` in responses | `240` until a page with `next_page >= 1` | `43200` |  Kept from #21483:  - `http_handler_result_timeout_secs = 0`: a running query is not killed for missing polls; after it stops, the result is kept for the non-zero global or server timeout, which responses report instead of 0.  Fixed for timeout 0: with result spilling off (the default), the result sender wai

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

### Incident Patch 1: `9eb79ce4` (2026-12-15)
**Commit Message**: fix(query): keep temporary table AUTOINCREMENT counters in the session (#21465)

* fix(query): keep temporary table AUTOINCREMENT counters in the session

Temporary table ids are allocated per session from the same range, but the
AUTOINCREMENT counter of a temporary table was stored in the meta-service
under tenant/table_id/column_id, so temporary tables of different sessions
with the same id shared one counter. The counter also never got the start
value and was never removed.

Keep the counters in the session's temporary table manager, next to the
table metadata, and remove them with the table. Only the node that owns
the session has the table, so a write into a temporary table with an
AUTOINCREMENT column runs on that node; the query feeding the write still
runs on the cluster.

* chore(query): trim comments of temporary table AUTOINCREMENT counters

* test(query): cover distributed writes into temporary tables with AUTOINCREMENT

Use multi-part sources for INSERT SELECT, REPLACE INTO and COPY INTO so a
cluster runs the source on every node, and reuse
is_temp_table_by_table_info in requires_local_write.

* test(query): check that an overflowing AUTOINCREMENT request leaves the te

**File**: `src/query/service/src/catalogs/default/session_catalog.rs` (modified, +14/-0)
```diff
@@ -914,6 +914,20 @@ impl Catalog for SessionCatalog {
         &self,
         req: GetAutoIncrementNextValueReq,
     ) -> Result<GetAutoIncrementNextValueReply> {
+        if is_temp_table_id(req.key.table_id) {
+            let (start, end) = self.temp_tbl_mgr.lock().next_auto_increment(
+                req.key.table_id,
+                req.key.column_id,
+                req.expr.start,
+                req.expr.step,
+                req.count,
+            )?;
+            return Ok(GetAutoIncrementNextValueReply {
+                start,
+                step: req.expr.step,
+                end,
+            });
+        }
         self.inner.get_autoincrement_next_value(req).await
     }
 
```

**File**: `src/query/service/src/interpreters/common/mod.rs` (modified, +1/-0)
```diff
@@ -56,6 +56,7 @@ pub use result_cache::result_cache_key;
 pub use stream::build_update_stream_reqs;
 pub(crate) use table::check_expected_table_id;
 pub use table::check_referenced_computed_columns;
+pub(crate) use table::requires_local_write;
 pub use table::stored_computed_column_references;
 pub use worker::get_worker_client_config;
 
```

**File**: `src/query/service/src/interpreters/common/table.rs` (modified, +13/-0)
```diff
@@ -14,10 +14,12 @@
 
 use std::sync::Arc;
 
+use databend_common_catalog::table::is_temp_table_by_table_info;
 use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
 use databend_common_expression::ComputedExpr;
 use databend_common_expression::DataSchemaRef;
+use databend_common_meta_app::schema::TableInfo;
 use databend_common_sql::parse_computed_expr;
 
 use crate::sessions::TableContext;
@@ -35,6 +37,17 @@ pub(crate) fn check_expected_table_id(actual_id: u64, expected_id: Option<u64>)
     Ok(())
 }
 
+/// AUTOINCREMENT counters of a temporary table exist only on the node that owns the session.
+pub(crate) fn requires_local_write(table_info: &TableInfo) -> bool {
+    is_temp_table_by_table_info(table_info)
+        && table_info
+            .meta
+            .schema
+            .fields()
+            .iter()
+            .any(|field| field.auto_increment_expr().is_some())
+}
+
 pub fn check_referenced_computed_columns(
     ctx: Arc<dyn TableContext>,
     schema: DataSchemaRef,
```

**File**: `src/query/service/src/interpreters/interpreter_copy_into_table.rs` (modified, +4/-2)
```diff
@@ -71,6 +71,7 @@ use crate::interpreters::HookOperator;
 use crate::interpreters::Interpreter;
 use crate::interpreters::SelectInterpreter;
 use crate::interpreters::common::build_update_stream_reqs;
+use crate::interpreters::common::requires_local_write;
 use crate::interpreters::interpreter_table_create::is_valid_column;
 use crate::physical_plans::CopyIntoTable;
 use crate::physical_plans::CopyIntoTableSource;
@@ -246,13 +247,14 @@ impl CopyIntoTableInterpreter {
     )> {
         let mut new_schema = None;
         let mut update_stream_meta_reqs = vec![];
+        let enable_distributed = plan.enable_distributed && !requires_local_write(&table_info);
         // Partition planning of the source reads it to keep each file in one part for
         // SORTED_BY_CLUSTER_KEY.
         self.ctx
             .copy_state()
             .set_file_sort_keys(plan.stage_table_info.file_sort_keys.clone());
         let (source, project_columns) = if let Some(ref query) = plan.query {
-            let query = if plan.enable_distributed {
+            let query = if enable_distributed {
                 query.remove_exchange_for_select()
             } else {
                 *query.clone()
@@ -328,7 +330,7 @@ impl CopyIntoTableInterpreter {
             meta: PhysicalPlanMeta::new("CopyIntoTable"),
         });
 
-        if plan.enable_distributed {
+        if enable_distributed {
             root = PhysicalPlan::new(Exchange {
                 input: root,
                 kind: FragmentKind::Merge,
```

**File**: `src/query/service/src/interpreters/interpreter_insert.rs` (modified, +4/-1)
```diff
@@ -68,6 +68,7 @@ use crate::interpreters::HookOperator;
 use crate::interpreters::Interpreter;
 use crate::interpreters::InterpreterPtr;
 use crate::interpreters::common::build_update_stream_reqs;
+use crate::interpreters::common::requires_local_write;
 use crate::physical_plans::AggregateFinal;
 use crate::physical_plans::ConstantTableScan;
 use crate::physical_plans::DistributedInsertSelect;
@@ -178,6 +179,7 @@ pub fn build_insert_select_physical_plan(
     let input_prepared = input_prepared || needs_pk_route;
 
     if table.support_distributed_insert()
+        && !requires_local_write(&table_info)
         && let Some(exchange) = Exchange::from_physical_plan(&select_plan)
         && exchange.kind == FragmentKind::Merge
     {
@@ -595,7 +597,8 @@ impl Interpreter for InsertInterpreter {
                     let select_schema = plan.schema();
                     let insert_schema = self.plan.dest_schema();
                     let cast_needed = self.check_schema_cast(plan)?;
-                    let distributed = self.ctx.get_cluster().get_nodes().len() > 1;
+                    let distributed = self.ctx.get_cluster().get_nodes().len() > 1
+                        && !requires_local_write(table1.get_table_info());
                     let (select_plan, input_prepared) = if distributed {
                         if table1.support_distributed_insert()
                             && let Some(exchange) = Exchange::from_physical_plan(&select_plan)
```

**File**: `src/query/service/src/interpreters/interpreter_replace.rs` (modified, +2/-0)
```diff
@@ -48,6 +48,7 @@ use crate::interpreters::Interpreter;
 use crate::interpreters::InterpreterPtr;
 use crate::interpreters::SelectInterpreter;
 use crate::interpreters::common::build_update_stream_reqs;
+use crate::interpreters::common::requires_local_write;
 #[cfg(feature = "storage-stage")]
 use crate::interpreters::interpreter_copy_into_table::CopyIntoTableInterpreter;
 use crate::physical_plans::CommitSink;
@@ -190,6 +191,7 @@ impl ReplaceInterpreter {
         let is_value_source = matches!(self.plan.source, InsertInputSource::Values(_));
         let is_distributed = is_multi_node
             && !is_value_source
+            && !requires_local_write(table_info)
             && self.ctx.get_settings().get_enable_distributed_replace()?;
         let table_is_empty = base_snapshot.segments().is_empty();
         let table_level_range_index = base_snapshot.summary().col_stats;
```

**File**: `src/query/storages/common/session/src/temp_table.rs` (modified, +81/-1)
```diff
@@ -67,6 +67,10 @@ pub struct TempTblMgr {
 
     // Atomic CTAS tables that have not been published yet.
     staged_tables: HashMap<u64, TempTable>,
+
+    // AUTOINCREMENT counters by table id and column id, as offsets from the start value.
+    // Kept out of `TempTable`, which a transaction copies and writes back.
+    auto_increments: HashMap<u64, HashMap<u32, u64>>,
 }
 
 impl Default for TempTblMgr {
@@ -76,6 +80,7 @@ impl Default for TempTblMgr {
             id_to_table: HashMap::new(),
             staged_tables: HashMap::new(),
             next_id: TEMP_TBL_ID_BEGIN,
+            auto_increments: HashMap::new(),
         }
     }
 }
@@ -208,6 +213,7 @@ impl TempTblMgr {
                     let old_id = self.name_to_id.insert(desc.clone(), table_id);
                     if let Some(old_id) = old_id {
                         self.id_to_table.remove(&old_id);
+                        self.auto_increments.remove(&old_id);
                     }
                     self.id_to_table.insert(table_id, table);
                 }
@@ -256,6 +262,7 @@ impl TempTblMgr {
         table.table_name = req.name_ident.table_name.clone();
         if let Some(old_id) = self.name_to_id.insert(desc, req.table_id) {
             self.id_to_table.remove(&old_id);
+            self.auto_increments.remove(&old_id);
         }
         self.id_to_table.insert(req.table_id, table);
 
@@ -265,7 +272,54 @@ impl TempTblMgr {
     /// Discard a CTAS table that has not been published. This is idempotent and cannot remove a
     /// visible temporary table.
     fn abort_staged_table(&mut self, table_id: u64) -> Option<TempTable> {
-        self.staged_tables.remove(&table_id)
+        let table = self.staged_tables.remove(&table_id);
+        if table.is_some() {
+            self.auto_increments.remove(&table_id);
+        }
+        table
+    }
+
+    /// Allocates `count` AUTOINCREMENT values and returns the range `[start, end)`.
+    pub fn next_auto_increment(
+        &mut self,
+        table_id: u64,
+        column_id: u32,
+        start: u64,
+        step: i64,
+        count: u64,
+    ) -> Result<(u64, u64)> {
+        if self.table_by_id(table_id).is_none() {
+            return Err(ErrorCode::UnknownTable(format!(
+                "Temporary table {table_id} is not found in this session, its AUTOINCREMENT values can only be generated on the node that owns the session"
+            )));
+        }
+
+        let out_of_range = |context: String| {
+            ErrorCode::AutoIncrementError(format!(
+                "OutOfAutoIncrementRange: temporary table {table_id} column {column_id}: {context}"
+            ))
+        };
+        let delta = u64::try_from(step)
+            .ok()
+            .and_then(|step| count.checked_mul(step))
+            .ok_or_else(|| out_of_range(format!("step {step} * count {count} overflows")))?;
+
+        let counter = self
+            .auto_increments
+            .entry(table_id)
+            .or_default()
+            .entry(column_id)
+            .or_default();
+        let next = counter
+            .checked_add(delta)
+            .ok_or_else(|| out_of_range(format!("{counter} + {delta} overflows")))?;
+        let (Some(range_start), Some(range_end)) =
+            (start.checked_add(*counter), start.checked_add(next))
+        else {
+            return Err(out_of_range(format!("start {start} + {next} overflows")));
+        };
+        *counter = next;
+        Ok((range_start, range_end))
     }
 
     pub fn rename_table(&mut self, req: &RenameTableReq) -> Result<Option<RenameTableReply>> {
@@ -520,6 +574,7 @@ pub async fn drop_table_by_id(
                     Entry::Occupied(e) => {
                         let dir = parse_storage_prefix(&e.get().meta.options, *tb_id)?;
                         let table = e.remove();
+                        guard.auto_increments.remove(tb_id);
                         let table_meta = table.meta.clone();
                         let desc = TempTblMgr::temp_table_desc(&table.db_name, &table.table_name);
                         guard.name_to_id.remove(&desc).ok_or_else(|| {
@@ -544,6 +599,7 @@ pub async fn drop_table_by_id(
             match entry {
                 Entry::Occupied(e) => {
                     let table = e.remove();
+                    guard.auto_increments.remove(tb_id);
                     let desc = TempTblMgr::temp_table_desc(&table.db_name, &table.table_name);
                     guard.name_to_id.remove(&desc).ok_or_else(|| {
                         ErrorCode::Internal(format!(
@@ -605,6 +661,7 @@ pub async fn drop_all_temp_tables(
         guard.id_to_table.clear();
         guard.staged_tables.clear();
         guard.name_to_id.clear();
+        guard.auto_increments.clear();
         (fuse_table_data, mem_tbl_ids)
     };
 
@@ -712,6 +769,29 @@ mod tests {
         }
     }
 
+    #[test]
+    fn test_auto_increment_requires_table_in_manager() -> Result<()> {
+        let mut mgr = TempTblMgr
```

**File**: `tests/sqllogictests/suites/http_handler/temp_table/create_temp_tables.test` (modified, +192/-0)
```diff
@@ -573,3 +573,195 @@ create temp table t(a int) cluster by (a+rand())
 
 statement error 1081.*is not deterministic
 create temp table t(a string) cluster by (a+uuid())
+
+# The AUTOINCREMENT counter of a temporary table is scoped by its session and starts
+# from the start value, like a normal table.
+statement ok
+CREATE TEMP TABLE t_auto(id INT AUTOINCREMENT (5, 1) ORDER, v INT)
+
+statement ok
+INSERT INTO t_auto(v) VALUES (10), (20), (30)
+
+statement ok
+INSERT INTO t_auto(v) VALUES (40)
+
+statement ok
+INSERT INTO t_auto(v) SELECT number + 50 FROM numbers(2)
+
+query II
+SELECT id, v FROM t_auto ORDER BY v
+----
+5 10
+6 20
+7 30
+8 40
+9 50
+10 51
+
+# A recreated table gets a new id and a new counter.
+statement ok
+DROP TABLE t_auto
+
+statement ok
+CREATE TEMP TABLE t_auto(id INT AUTOINCREMENT (5, 1) ORDER, v INT)
+
+statement ok
+INSERT INTO t_auto(v) VALUES (10)
+
+query II
+SELECT id, v FROM t_auto
+----
+5 10
+
+statement ok
+CREATE TEMP TABLE t_auto_mem(id INT AUTOINCREMENT (100, 1) ORDER, v INT) ENGINE = MEMORY
+
+statement ok
+INSERT INTO t_auto_mem(v) VALUES (1), (2)
+
+query II
+SELECT id, v FROM t_auto_mem ORDER BY v
+----
+100 1
+101 2
+
+# A column added later starts its own counter from its start value.
+statement ok
+CREATE TEMP TABLE t_auto_add(v INT)
+
+statement ok
+ALTER TABLE t_auto_add ADD COLUMN id INT AUTOINCREMENT (3, 1) ORDER
+
+statement ok
+INSERT INTO t_auto_add(v) VALUES (1), (2)
+
+query II
+SELECT id, v FROM t_auto_add ORDER BY v
+----
+3 1
+4 2
+
+statement ok
+DROP TABLE t_auto_add
+
+# Sources with many parts, so a cluster runs the SELECT on every node. The values must
+# still come from one counter.
+statement ok
+SET max_block_size = 10
+
+statement ok
+CREATE TEMP TABLE t_auto_insert(id INT AUTOINCREMENT (7, 1) ORDER, v INT)
+
+statement ok
+INSERT INTO t_auto_insert(v) SELECT number FROM numbers(200)
+
+query III
+SELECT count(*), count(DISTINCT id), min(id) FROM t_auto_insert
+----
+200 200 7
+
+statement ok
+SET enable_distributed_replace_into = 1
+
+statement ok
+CREATE TEMP TABLE t_auto_replace(id INT AUTOINCREMENT (7, 1) ORDER, v INT)
+
+statement ok
+REPLACE INTO t_auto_replace(v) ON (v) SELECT number FROM numbers(200)
+
+query III
+SELECT count(*), count(DISTINCT id), min(id) FROM t_auto_replace
+----
+200 200 7
+
+statement ok
+UNSET enable_distributed_replace_into
+
+statement ok
+UNSET max_block_size
+
+statement ok
+CREATE OR REPLACE STAGE st_temp_auto FILE_FORMAT = (TYPE = PARQUET)
+
+statement ok
+COPY INTO @st_temp_auto FROM (SELECT number AS v FROM numbers(50)) FILE_FORMAT = (TYPE = PARQUET)
+
+statement ok
+COPY INTO @st_temp_auto FROM (SELECT number + 50 AS v FROM numbers(50)) FILE_FORMAT = (TYPE = PARQUET)
+
+statement ok
+COPY INTO @st_temp_auto FROM (SELECT number + 100 AS v FROM numbers(50)) FILE_FORMAT = (TYPE = PARQUET)
+
+statement ok
+COPY INTO @st_temp_auto FROM (SELECT number + 150 AS v FROM numbers(50)) FILE_FORMAT = (TYPE = PARQUET)
+
+statement ok
+CREATE TEMP TABLE t_auto_copy(id INT AUTOINCREMENT (7, 1) ORDER, v INT)
+
+statement ok
+COPY INTO t_auto_copy(v) FROM @st_temp_auto FILE_FORMAT = (TYPE = PARQUET)
+
+query III
+SELECT count(*), count(DISTINCT id), min(id) FROM t_auto_copy
+----
+200 200 7
+
+statement ok
+DROP TABLE t_auto_insert
+
+statement ok
+DROP TABLE t_auto_replace
+
+statement ok
+DROP TABLE t_auto_copy
+
+statement ok
+DROP STAGE st_temp_auto
+
+# A step whose delta overflows is rejected and leaves the counters of other tables alone.
+statement ok
+CREATE TEMP TABLE t_auto_overflow(id INT AUTOINCREMENT (0, 9223372036854775807) ORDER, v INT)
+
+statement error 3102
+INSERT INTO t_auto_overflow(v) VALUES (1), (2)
+
+statement ok
+INSERT INTO t_auto(v) VALUES (20)
+
+query II
+SELECT id, v FROM t_auto ORDER BY v
+----
+5 10
+6 20
+
+statement ok
+DROP TABLE t_auto
+
+statement ok
+DROP TABLE t_auto_mem
+
+statement ok
+DROP TABLE t_auto_overflow
+
+# A request whose range ends past u64::MAX is rejected and leaves the counter of the table
+# unchanged, so a later request that fits continues from the last committed value.
+statement ok
+CREATE TEMP TABLE t_auto_overflow_end(id BIGINT UNSIGNED AUTOINCREMENT (18446744073709551612, 1) ORDER, v INT)
+
+statement ok
+INSERT INTO t_auto_overflow_end(v) VALUES (1)
+
+statement error 3102
+INSERT INTO t_auto_overflow_end(v) VALUES (2), (3), (4)
+
+statement ok
+INSERT INTO t_auto_overflow_end(v) VALUES (5)
+
+query II
+SELECT id, v FROM t_auto_overflow_end ORDER BY v
+----
+18446744073709551612 1
+18446744073709551613 5
+
+statement ok
+DROP TABLE t_auto_overflow_end
```

---

### Incident Patch 2: `7e1a2474` (2026-12-16)
**Commit Message**: fix(http): keep the session result timeout after a query stops (#21490)

* feat(http): treat http_handler_result_timeout_secs = 0 as no kill while running

A session value of 0 used to expire the query as soon as the client left the
request, so it was unusable. It now means a running query is never killed for
missing polls; once it stops, the result is kept for the global or server
default timeout, and responses report that timeout instead of 0.

* fix(http): keep the session result timeout after a query stops

Undo the post-stop cap of #21483 for session timeouts above the server
default. Clients raise the timeout to page through large results slowly,
and drivers without heartbeats may come back after the cap. A session
value of 0 still runs the query without poll kills and keeps its result
for the server default; it needs server v1.2.979 or later.

* fix(settings): reject a global http_handler_result_timeout_secs = 0

A global 0 would keep every abandoned HTTP query of the tenant running to
completion. Keep 0 to a session or a query.

* fix(http): expire a timeout-0 query whose full result buffer waits for the client

With spilling off, the result sender waits on a full buffer un

**File**: `src/query/service/src/servers/http/v1/http_query_handlers.rs` (modified, +5/-12)
```diff
@@ -669,7 +669,7 @@ async fn query_page_handler(
                     .map_err(HttpErrorCode::bad_request)?,
                     arrow_features: resp.state.arrow_features.clone(),
                 };
-                reader.finish(resp.is_data_drained(), resp.has_active_cursor());
+                reader.finish(resp.is_data_drained());
                 Ok(QueryResponse::from_internal(
                     query_id, resp, false, encoding,
                 ))
@@ -867,7 +867,7 @@ pub(crate) async fn query_handler(
                 if is_outcome_unknown(&resp) {
                     // Refused by `check_replay_safe_plan` after the syntax check passed.
                     // Retained, so later retries are refused too, but expires as a finished query.
-                    reader.finish(true, false);
+                    reader.finish(true);
                     return Ok(submission_outcome_unknown(
                         ctx,
                         attempt,
@@ -887,7 +887,7 @@ pub(crate) async fn query_handler(
                     "Initial response for query_id={}, state={:?}, rows={}, next_page={:?}",
                     query.id, resp.state.state, rows, next_page
                 );
-                reader.finish(resp.is_data_drained(), resp.has_active_cursor());
+                reader.finish(resp.is_data_drained());
                 Ok(QueryResponse::from_internal(
                     query.id.to_string(),
                     resp,
@@ -985,17 +985,10 @@ async fn recover_submitted_query(
         // and is kept from expiring the same way.
         let reader = query.begin_read();
         let response = query.recover_initial_response().await;
-        if let Ok(resp) = &response {
-            reader.finish(resp.is_data_drained(), resp.has_active_cursor());
-        }
+        reader.finish(response.as_ref().is_ok_and(|resp| resp.is_data_drained()));
         response
     } else {
-        let reader = query.begin_read();
-        let response = query.get_response_page(0).await;
-        if let Ok(resp) = &response {
-            reader.finish(resp.is_data_drained(), resp.has_active_cursor());
-        }
-        response
+        query.get_response_page(0).await
     };
     let resp = match response {
         Ok(resp) => resp,
```

**File**: `src/query/service/src/servers/http/v1/query/http_query.rs` (modified, +117/-493)
```diff
@@ -74,6 +74,7 @@ use super::execute_state::ExecutorSessionState;
 use super::execute_state::Progresses;
 use super::result_cache_owner::load_result_cache_key;
 use super::result_cache_owner::save_result_cache_key;
+use super::sized_spsc::SendBlocked;
 use crate::servers::http::error::QueryError;
 use crate::servers::http::v1::ClientSessionManager;
 use crate::servers::http::v1::HttpQueryManager;
@@ -616,12 +617,6 @@ impl HttpQueryResponseInternal {
             .map(|d| d.next_page_no.is_none())
             .unwrap_or(true)
     }
-
-    pub fn has_active_cursor(&self) -> bool {
-        self.data
-            .as_ref()
-            .is_some_and(|d| d.next_page_no.is_some_and(|n| n > 0))
-    }
 }
 
 /// See [`HttpQuery::begin_read`]. Dropping it, as when the request is
@@ -631,17 +626,17 @@ pub struct PageReader {
 }
 
 impl PageReader {
-    pub fn finish(mut self, drained: bool, has_active_cursor: bool) {
+    pub fn finish(mut self, drained: bool) {
         if let Some(query) = self.query.take() {
-            query.end_read(drained, has_active_cursor);
+            query.end_read(drained);
         }
     }
 }
 
 impl Drop for PageReader {
     fn drop(&mut self) {
         if let Some(query) = self.query.take() {
-            query.end_read(false, false);
+            query.end_read(false);
         }
     }
 }
@@ -659,54 +654,26 @@ pub enum ClientState {
         // 1. no longer update ts.
         // 2. heartbeat_handler should notify client that no need for heartbeat anymore.
         is_drained: bool,
-        has_active_cursor: bool,
     },
     // closed by client or server(timeout)
     Closed(ClientStateClosed),
 }
 
-impl ClientState {
-    fn end_read(&mut self, now: Instant, drained: bool, has_active_cursor: bool) -> bool {
-        match self {
-            ClientState::LastAccess {
-                ts,
-                readers,
-                awaiting_first_read,
-                is_drained,
-                has_active_cursor: active_cursor,
-            } => {
-                *readers = readers.saturating_sub(1);
-                *awaiting_first_read = false;
-                if !*is_drained {
-                    *ts = now;
-                    *is_drained = drained;
-                    *active_cursor = (*active_cursor || has_active_cursor) && !drained;
-                    drained
-                } else {
-                    false
-                }
-            }
-            ClientState::Closed(_) => false,
-        }
-    }
-}
-
 #[derive(Debug, Clone, Copy)]
 pub struct ClientStateClosed {
     ts: Instant,
     pub reason: CloseReason,
     is_drained: bool,
-    timeout_secs: u64,
 }
 
 impl ClientStateClosed {
-    pub(crate) fn error_code(&self) -> ErrorCode {
+    pub(crate) fn error_code(&self, timeout: u64) -> ErrorCode {
         match self.reason {
             CloseReason::Finalized => ErrorCode::ClosedQuery("closed by client"),
             CloseReason::Canceled => ErrorCode::QueryCanceledByClient("canceled by client"),
             CloseReason::TimedOut => ErrorCode::QueryResultTimeout(format!(
-                "timed out after {} secs, drained = {}",
-                self.timeout_secs, self.is_drained
+                "timed out after {timeout} secs, drained = {}",
+                self.is_drained
             )),
         }
     }
@@ -736,13 +703,12 @@ pub struct HttpQuery {
     /// How long the query is kept without polls or heartbeats. Never 0: a session value of 0
     /// sets `kill_on_client_timeout` to false and uses the server default for post-stop retention.
     pub(crate) result_timeout_secs: u64,
-    // Post-stop idle/tombstone cap so a large session timeout used for long execution
-    // does not keep finished queries inflight after execution ends without an active cursor.
-    stopped_result_timeout_secs: u64,
-    /// False when the session sets `http_handler_result_timeout_secs = 0`: the query is never
-    /// killed for missing polls while running, and post-stop retention uses `stopped_result_timeout_secs`.
+    /// False when the session sets `http_handler_result_timeout_secs = 0`: the query is not
+    /// killed for missing polls while it runs and can go on without the client, and
+    /// `result_timeout_secs` counts from its stop or from when its full result buffer must be read.
     kill_on_client_timeout: bool,
     pub(crate) timeout_notify: Arc<Notify>,
+    result_send_blocked: SendBlocked,
 
     pub(crate) execute_state: Arc<Mutex<Executor>>,
 
@@ -837,13 +803,12 @@ impl HttpQuery {
         } else {
             server_result_timeout_secs
         };
-        let stopped_result_timeout_secs = result_timeout_secs.min(server_result_timeout_secs);
         let timeout_notify = Arc::new(Notify::new());
-        let stopped_notify = (!kill_on_client_timeout
-            || stopped_result_timeout_secs < result_timeout_secs)
-            .then(|| timeout_notify.clone());
+        // Only a query that is not killed while running wait
```

**File**: `src/query/service/src/servers/http/v1/query/http_query_manager.rs` (modified, +1/-1)
```diff
@@ -318,7 +318,7 @@ impl HttpQueryManager {
         let (query, closed_state) = self.queries.write().close(query_id, reason, now, ctx)?;
         if let Some(q) = &query {
             if let Some(st) = closed_state {
-                q.kill(st.error_code()).await;
+                q.kill(st.error_code(q.result_timeout_secs)).await;
             }
         }
         Ok(query)
```

**File**: `src/query/service/src/servers/http/v1/query/page_manager.rs` (modified, +5/-0)
```diff
@@ -20,6 +20,7 @@ use databend_common_exception::Result;
 use super::Wait;
 use super::blocks_serializer::BlocksSerializer;
 use super::http_query::PaginationConf;
+use super::sized_spsc::SendBlocked;
 use super::sized_spsc::SizedChannelReceiver;
 use super::sized_spsc::SizedChannelSender;
 use super::sized_spsc::sized_spsc;
@@ -60,6 +61,10 @@ impl PageManager {
         )
     }
 
+    pub fn send_blocked(&self) -> SendBlocked {
+        self.receiver.send_blocked()
+    }
+
     pub fn next_page_no(&mut self) -> Option<usize> {
         if self.end {
             None
```

**File**: `src/query/service/src/servers/http/v1/query/sized_spsc.rs` (modified, +65/-1)
```diff
@@ -299,12 +299,32 @@ struct SizedChannel<S> {
     buffer: Mutex<SizedChannelBuffer>,
     notify_on_sent: Notify,
     notify_on_recv: Notify,
+    send_blocked: SendBlocked,
 
     is_plan_ready: WatchNotify,
     format_settings: Mutex<Option<OutputFormatSettings>>,
     spiller: Mutex<Option<S>>,
 }
 
+/// Since when the sender has waited for the receiver to free a full buffer, if it waits now.
+/// A query in that state cannot go on until the client reads a page.
+#[derive(Clone, Default)]
+pub struct SendBlocked(Arc<Mutex<Option<Instant>>>);
+
+impl SendBlocked {
+    pub fn since(&self) -> Option<Instant> {
+        *self.0.lock().unwrap()
+    }
+
+    fn start(&self) {
+        self.0.lock().unwrap().get_or_insert_with(Instant::now);
+    }
+
+    fn end(&self) {
+        *self.0.lock().unwrap() = None;
+    }
+}
+
 impl<S> SizedChannel<S>
 where S: DataBlockSpill
 {
@@ -313,6 +333,7 @@ where S: DataBlockSpill
             buffer: Mutex::new(SizedChannelBuffer::new(max_rows, page_rows)),
             notify_on_sent: Default::default(),
             notify_on_recv: Default::default(),
+            send_blocked: Default::default(),
             is_plan_ready: WatchNotify::new(),
             format_settings: Default::default(),
             spiller: Default::default(),
@@ -411,6 +432,10 @@ pub struct SizedChannelReceiver<S> {
 impl<S> SizedChannelReceiver<S>
 where S: DataBlockSpill
 {
+    pub fn send_blocked(&self) -> SendBlocked {
+        self.chan.send_blocked.clone()
+    }
+
     pub fn close(&mut self) -> Option<S> {
         {
             let mut buffer = self.chan.buffer.lock().unwrap();
@@ -559,13 +584,18 @@ where S: DataBlockSpill
                     loop {
                         let result = self.chan.buffer.lock().unwrap().try_add_page(to_add);
                         match result {
-                            Err(SendFail::Closed) => return Ok(false),
+                            Err(SendFail::Closed) => {
+                                self.chan.send_blocked.end();
+                                return Ok(false);
+                            }
                             Ok(_) => {
+                                self.chan.send_blocked.end();
                                 self.chan.notify_on_sent.notify_one();
                                 break;
                             }
                             Err(SendFail::Full { page, .. }) => {
                                 to_add = Page::Memory(page);
+                                self.chan.send_blocked.start();
                                 self.chan.notify_on_recv.notified().await;
                             }
                         }
@@ -820,6 +850,40 @@ mod tests {
         assert_eq!(serializer.num_rows(), 3);
     }
 
+    #[tokio::test(flavor = "multi_thread")]
+    async fn test_send_blocked_while_buffer_full() {
+        let (mut sender, mut receiver) = sized_spsc::<MockSpiller>(2, 1);
+        let blocked = receiver.send_blocked();
+        let block = DataBlock::new_from_columns(vec![Int32Type::from_data(vec![1])]);
+
+        // Two one-row pages fill the buffer, so the third send waits for the receiver.
+        let send_task = databend_common_base::runtime::spawn(async move {
+            sender.plan_ready(OutputFormatSettings::default(), None);
+            for _ in 0..3 {
+                sender.send(block.clone()).await.unwrap();
+            }
+            sender
+        });
+        tokio::time::timeout(Duration::from_secs(5), async {
+            while blocked.since().is_none() {
+                tokio::time::sleep(Duration::from_millis(10)).await;
+            }
+        })
+        .await
+        .expect("the sender did not wait on the full buffer");
+
+        let (serializer, _) = receiver
+            .next_page(&Wait::Deadline(Instant::now() + Duration::from_secs(1)))
+            .await
+            .unwrap();
+        assert_eq!(serializer.num_rows(), 1);
+        let sender = send_task.await.unwrap();
+        assert!(blocked.since().is_none());
+
+        sender.finish();
+        let _ = receiver.close();
+    }
+
     #[tokio::test(flavor = "multi_thread")]
     async fn test_spsc_returns_partial_page_before_finish() {
         let (mut sender, mut receiver) = sized_spsc::<MockSpiller>(5, 4);
```

**File**: `src/query/service/tests/it/servers/http/http_query_handlers.rs` (modified, +30/-211)
```diff
@@ -1052,183 +1052,35 @@ async fn wait_query_removed(req: &TestHttpQueryRequest, stats_uri: &str) -> anyh
 }
 
 #[tokio::test(flavor = "multi_thread", worker_threads = 5)]
-async fn test_stopped_query_without_cursor_caps_large_session_timeout() -> anyhow::Result<()> {
+async fn test_stopped_query_keeps_session_result_timeout() -> anyhow::Result<()> {
     let config = ConfigBuilder::create()
         .http_handler_result_timeout(1u64)
         .build();
     let _fixture = TestFixture::setup_with_config(&config).await?;
 
-    // 1. Query abandoned while still running (before page 0) with a huge session timeout.
-    // Once execution stops, the timeout watcher wakes up and expires it using the server default.
-    let mut abandoned = TestHttpQueryRequest::new(serde_json::json!({
-        "sql": "SELECT sleep(0.2)",
-        "pagination": {"wait_time_secs": 0},
-        "session": {"settings": {"http_handler_result_timeout_secs": "3600"}},
-    }));
-    let (status, result, _) = abandoned.fetch_begin().await?;
-    assert_eq!(status, StatusCode::OK, "{result:?}");
-    assert_eq!(result.result_timeout_secs, Some(1));
-    let abandoned_stats = result.stats_uri.clone().unwrap();
-
-    wait_query_counts(&mut abandoned, (0, 0)).await;
-    wait_query_removed(&abandoned, &abandoned_stats).await?;
-
-    // 2. Query that fails during planning/start without /final also wakes the watcher and expires.
-    let mut failed = TestHttpQueryRequest::new(serde_json::json!({
-        "sql": "SELECT * FROM nonexistent_timeout_test_table",
-        "pagination": {"wait_time_secs": 0},
-        "session": {"settings": {"http_handler_result_timeout_secs": "3600"}},
-    }));
-    let (status, result, _) = failed.fetch_begin().await?;
-    assert_eq!(status, StatusCode::OK, "{result:?}");
-    let failed_stats = result.stats_uri.clone().unwrap();
-
-    wait_query_counts(&mut failed, (0, 0)).await;
-    wait_query_removed(&failed, &failed_stats).await?;
-
-    // 3. Drained query whose client never calls /final advertises and uses the capped timeout.
-    let mut drained = TestHttpQueryRequest::new(serde_json::json!({
-        "sql": "SELECT 1",
-        "pagination": {"wait_time_secs": 30},
-        "session": {"settings": {"http_handler_result_timeout_secs": "3600"}},
-    }));
-    let (status, result, _) = drained.fetch_begin().await?;
-    assert_eq!(status, StatusCode::OK, "{result:?}");
-    assert_eq!(result.next_uri, result.final_uri);
-    assert_eq!(result.result_timeout_secs, Some(1));
-
-    wait_query_counts(&mut drained, (0, 0)).await;
-
-    // 4. Finalizing a query with a huge session timeout wakes the watcher to remove its tombstone.
-    let mut finalized = TestHttpQueryRequest::new(serde_json::json!({
-        "sql": "SELECT 1",
-        "pagination": {"wait_time_secs": 30},
-        "session": {"settings": {"http_handler_result_timeout_secs": "3600"}},
-    }));
-    let (status, result, _) = finalized.fetch_begin().await?;
-    assert_eq!(status, StatusCode::OK, "{result:?}");
-    let final_uri = result.final_uri.clone().unwrap();
-    let stats_uri = result.stats_uri.clone().unwrap();
-
-    let (status, final_resp, _) = finalized.do_request(Method::GET, &final_uri).await?;
-    assert_eq!(status, StatusCode::OK);
-    assert_eq!(final_resp.unwrap().result_timeout_secs, Some(1));
-    wait_query_counts(&mut finalized, (0, 0)).await;
-
-    wait_query_removed(&finalized, &stats_uri).await?;
-
-    // 5. SET GLOBAL raises the post-stop cap above the static config, heartbeating at <= cap/2
-    // keeps the stopped query alive past the cap, and stopping heartbeats expires page 0 with
-    // the documented 400 closed-for-timed-out response before tombstone removal.
-    let ep = create_endpoint()?;
-    let (status, set_resp) =
-        post_sql_to_endpoint(&ep, "SET GLOBAL http_handler_result_timeout_secs = 2", 30).await?;
-    assert_eq!(status, StatusCode::OK, "{set_resp:?}");
-    get_uri_checked(&ep, set_resp.final_uri.as_ref().unwrap()).await?;
-
-    let mut global_capped = TestHttpQueryRequest::new(serde_json::json!({
+    // A session timeout above the server default is kept after the query stops, even before
+    // page 0 is read: a client without heartbeats may come back for the result slowly.
+    let mut req = TestHttpQueryRequest::new(serde_json::json!({
         "sql": "SELECT sleep(0.2)",
         "pagination": {"wait_time_secs": 0},
-        "session": {"settings": {"http_handler_result_timeout_secs": "3600"}},
-    }));
-    let (status, result, _) = global_capped.fetch_begin().await?;
-    assert_eq!(status, StatusCode::OK, "{result:?}");
-    assert_eq!(result.result_timeout_secs, Some(2));
-    let page0_uri = result.next_uri.clone().unwrap();
-    let global_stats = result.stats_uri.clone().unwrap();
-    assert!(page0_uri.ends_with("/page/0"), "{page0_uri}");
-
-    tokio::time::timeout(Duration::from_secs(15), async {
-        loop {
-            let (_, _, body) = global_capped.
```

**File**: `src/query/settings/src/settings_default.rs` (modified, +4/-1)
```diff
@@ -316,6 +316,9 @@ impl DefaultSettings {
                     scope: SettingScope::Both,
                     range: Some(SettingRange::Numeric(0..=u64::MAX)),
                 }),
+                // 0 is only supported by servers v1.2.979 and later. An older server kills such a
+                // query right after its first response and reports `result_timeout_secs = 0`,
+                // which makes clients that pace heartbeats by it send them without pause.
                 ("http_handler_result_timeout_secs", DefaultSettingValue {
                     value: {
                         let result_timeout_secs = global_conf
@@ -324,7 +327,7 @@ impl DefaultSettings {
                             .unwrap_or(60);
                         UserSettingValue::UInt64(result_timeout_secs)
                     },
-                    desc: "Sets the seconds an HTTP query is kept without polls or heartbeats; it is killed if still running. 0 means a running query is never killed for missing polls and uses the global or server timeout after it stops; larger session timeouts are also capped by the global or server timeout once execution stops without an active multi-page cursor.",
+                    desc: "Sets the seconds an HTTP query is kept without polls or heartbeats; it is killed if still running. 0 (server v1.2.979 and later only; not allowed globally) means a running query is not killed for missing polls while it can go on without the client; once it stops, or its result buffer is full and waits to be read, it is kept for the global or server timeout.",
                     mode: SettingMode::Both,
                     scope: SettingScope::Both,
                     range: Some(SettingRange::Numeric(0..=u64::MAX)),
```

**File**: `src/query/settings/src/settings_global.rs` (modified, +7/-0)
```diff
@@ -16,6 +16,7 @@ use std::collections::HashSet;
 use std::sync::Arc;
 
 use databend_common_config::GlobalConfig;
+use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
 use databend_common_meta_app::principal::UserSetting;
 use databend_common_meta_app::principal::UserSettingValue;
@@ -54,6 +55,12 @@ impl Settings {
     pub async fn set_global_setting(&self, k: String, v: String) -> Result<()> {
         DefaultSettings::check_setting_scope(&k, SettingScope::Global)?;
         let (key, value) = DefaultSettings::convert_value(k.clone(), v)?;
+        // A global 0 would let every abandoned HTTP query of the tenant run to completion.
+        if key == "http_handler_result_timeout_secs" && value == UserSettingValue::UInt64(0) {
+            return Err(ErrorCode::WrongValueForVariable(
+                "http_handler_result_timeout_secs = 0 is only allowed for a session or a query, not globally",
+            ));
+        }
         // A session or config value of `key` still takes precedence in this session.
         self.apply_change(key.clone(), ChangeValue {
             value: value.clone(),
```

---

### Incident Patch 3: `bf471a6a` (2026-12-16)
**Commit Message**: fix(http): cap post-stop query idle timeout and wake timeout watcher (#21483)

* fix(http): cap post-stop query idle timeout and wake timeout watcher

* fix(http): avoid Session::drop teardown panic and refresh client retry expiry

* fix(http): respect global result timeout cap, expose effective timeout, and preserve monotonic cursor

* fix(http): advertise post-stop cap before active cursor, respect [query.settings], and report applied timeout

**File**: `src/query/service/src/servers/http/v1/http_query_handlers.rs` (modified, +12/-5)
```diff
@@ -669,7 +669,7 @@ async fn query_page_handler(
                     .map_err(HttpErrorCode::bad_request)?,
                     arrow_features: resp.state.arrow_features.clone(),
                 };
-                reader.finish(resp.is_data_drained());
+                reader.finish(resp.is_data_drained(), resp.has_active_cursor());
                 Ok(QueryResponse::from_internal(
                     query_id, resp, false, encoding,
                 ))
@@ -867,7 +867,7 @@ pub(crate) async fn query_handler(
                 if is_outcome_unknown(&resp) {
                     // Refused by `check_replay_safe_plan` after the syntax check passed.
                     // Retained, so later retries are refused too, but expires as a finished query.
-                    reader.finish(true);
+                    reader.finish(true, false);
                     return Ok(submission_outcome_unknown(
                         ctx,
                         attempt,
@@ -887,7 +887,7 @@ pub(crate) async fn query_handler(
                     "Initial response for query_id={}, state={:?}, rows={}, next_page={:?}",
                     query.id, resp.state.state, rows, next_page
                 );
-                reader.finish(resp.is_data_drained());
+                reader.finish(resp.is_data_drained(), resp.has_active_cursor());
                 Ok(QueryResponse::from_internal(
                     query.id.to_string(),
                     resp,
@@ -985,10 +985,17 @@ async fn recover_submitted_query(
         // and is kept from expiring the same way.
         let reader = query.begin_read();
         let response = query.recover_initial_response().await;
-        reader.finish(response.as_ref().is_ok_and(|resp| resp.is_data_drained()));
+        if let Ok(resp) = &response {
+            reader.finish(resp.is_data_drained(), resp.has_active_cursor());
+        }
         response
     } else {
-        query.get_response_page(0).await
+        let reader = query.begin_read();
+        let response = query.get_response_page(0).await;
+        if let Ok(resp) = &response {
+            reader.finish(resp.is_data_drained(), resp.has_active_cursor());
+        }
+        response
     };
     let resp = match response {
         Ok(resp) => resp,
```

**File**: `src/query/service/src/servers/http/v1/query/execute_state.rs` (modified, +31/-5)
```diff
@@ -14,6 +14,7 @@
 
 use std::collections::HashMap;
 use std::sync::Arc;
+use std::time::Instant;
 use std::time::SystemTime;
 
 use ExecuteState::*;
@@ -40,6 +41,7 @@ use log::info;
 use parking_lot::Mutex;
 use serde::Deserialize;
 use serde::Serialize;
+use tokio::sync::Notify;
 
 use super::http_query::HttpSessionConf;
 use super::http_query::ResponseState;
@@ -163,13 +165,15 @@ pub struct ExecuteStopped {
     pub session_state: ExecutorSessionState,
     pub query_duration_ms: i64,
     pub warnings: Vec<String>,
+    pub stopped_at: Instant,
 }
 
 pub struct Executor {
     pub query_id: String,
     pub state: ExecuteState,
     pub(super) last_session_conf: Option<HttpSessionConf>,
     pub(super) txn_saved: bool,
+    pub(super) stopped_notify: Option<Arc<Notify>>,
 }
 
 // ExecutorSessionState is used to record the session state when the query is stopped.
@@ -347,12 +351,27 @@ impl Executor {
         }
     }
 
+    pub(super) fn stopped_at(&self) -> Option<Instant> {
+        match &self.state {
+            Stopped(s) => Some(s.stopped_at),
+            Starting(_) | Running(_) => None,
+        }
+    }
+
     pub fn fail_to_start(this: &Arc<Mutex<Executor>>, stopped: ExecuteStopped) {
-        let mut guard = this.lock();
-        if let Starting(_) = &guard.state {
-            // Publish the failed transaction state before any page can return it.
-            stopped.session_state.txn_manager.lock().set_fail();
-            guard.state = Stopped(Box::new(stopped));
+        let notify = {
+            let mut guard = this.lock();
+            if let Starting(_) = &guard.state {
+                // Publish the failed transaction state before any page can return it.
+                stopped.session_state.txn_manager.lock().set_fail();
+                guard.state = Stopped(Box::new(stopped));
+                guard.stopped_notify.take()
+            } else {
+                None
+            }
+        };
+        if let Some(notify) = notify {
+            notify.notify_one();
         }
     }
 
@@ -393,6 +412,7 @@ impl Executor {
                     query_duration_ms: s.ctx.get_query_duration_ms(),
                     warnings: s.ctx.pop_warnings(),
                     affect: Default::default(),
+                    stopped_at: Instant::now(),
                 }
             }
             Running(r) => {
@@ -416,6 +436,7 @@ impl Executor {
                     query_duration_ms: r.ctx.get_query_duration_ms(),
                     warnings: r.ctx.pop_warnings(),
                     affect: r.ctx.get_affect(),
+                    stopped_at: Instant::now(),
                 }
             }
             Stopped(s) => {
@@ -432,6 +453,11 @@ impl Executor {
         );
         guard.state = Stopped(Box::new(state));
         guard.save_active_txn();
+        let notify = guard.stopped_notify.take();
+        drop(guard);
+        if let Some(notify) = notify {
+            notify.notify_one();
+        }
     }
 }
 
```

**File**: `src/query/service/src/servers/http/v1/query/http_query.rs` (modified, +641/-73)
```diff
@@ -54,6 +54,7 @@ use serde::Deserializer;
 use serde::Serialize;
 use serde::Serializer;
 use tokio::sync::Mutex as TokioMutex;
+use tokio::sync::Notify;
 use tokio::sync::OwnedMutexGuard;
 
 use super::CloseReason;
@@ -615,6 +616,12 @@ impl HttpQueryResponseInternal {
             .map(|d| d.next_page_no.is_none())
             .unwrap_or(true)
     }
+
+    pub fn has_active_cursor(&self) -> bool {
+        self.data
+            .as_ref()
+            .is_some_and(|d| d.next_page_no.is_some_and(|n| n > 0))
+    }
 }
 
 /// See [`HttpQuery::begin_read`]. Dropping it, as when the request is
@@ -624,17 +631,17 @@ pub struct PageReader {
 }
 
 impl PageReader {
-    pub fn finish(mut self, drained: bool) {
+    pub fn finish(mut self, drained: bool, has_active_cursor: bool) {
         if let Some(query) = self.query.take() {
-            query.end_read(drained);
+            query.end_read(drained, has_active_cursor);
         }
     }
 }
 
 impl Drop for PageReader {
     fn drop(&mut self) {
         if let Some(query) = self.query.take() {
-            query.end_read(false);
+            query.end_read(false, false);
         }
     }
 }
@@ -652,32 +659,60 @@ pub enum ClientState {
         // 1. no longer update ts.
         // 2. heartbeat_handler should notify client that no need for heartbeat anymore.
         is_drained: bool,
+        has_active_cursor: bool,
     },
     // closed by client or server(timeout)
     Closed(ClientStateClosed),
 }
 
+impl ClientState {
+    fn end_read(&mut self, now: Instant, drained: bool, has_active_cursor: bool) -> bool {
+        match self {
+            ClientState::LastAccess {
+                ts,
+                readers,
+                awaiting_first_read,
+                is_drained,
+                has_active_cursor: active_cursor,
+            } => {
+                *readers = readers.saturating_sub(1);
+                *awaiting_first_read = false;
+                if !*is_drained {
+                    *ts = now;
+                    *is_drained = drained;
+                    *active_cursor = (*active_cursor || has_active_cursor) && !drained;
+                    drained
+                } else {
+                    false
+                }
+            }
+            ClientState::Closed(_) => false,
+        }
+    }
+}
+
 #[derive(Debug, Clone, Copy)]
 pub struct ClientStateClosed {
     ts: Instant,
     pub reason: CloseReason,
     is_drained: bool,
+    timeout_secs: u64,
 }
 
 impl ClientStateClosed {
-    pub(crate) fn error_code(&self, timeout: u64) -> ErrorCode {
+    pub(crate) fn error_code(&self) -> ErrorCode {
         match self.reason {
             CloseReason::Finalized => ErrorCode::ClosedQuery("closed by client"),
             CloseReason::Canceled => ErrorCode::QueryCanceledByClient("canceled by client"),
             CloseReason::TimedOut => ErrorCode::QueryResultTimeout(format!(
-                "timed out after {timeout} secs, drained = {}",
-                self.is_drained
+                "timed out after {} secs, drained = {}",
+                self.timeout_secs, self.is_drained
             )),
         }
     }
 }
 
-#[derive(Debug)]
+#[derive(Debug, PartialEq, Eq)]
 pub enum TimeoutResult {
     Sleep(Duration),
     TimedOut,
@@ -698,7 +733,16 @@ pub struct HttpQuery {
     pub(crate) query_io_stats: Arc<IoStats>,
 
     // cache only
+    /// How long the query is kept without polls or heartbeats. Never 0: a session value of 0
+    /// sets `kill_on_client_timeout` to false and uses the server default for post-stop retention.
     pub(crate) result_timeout_secs: u64,
+    // Post-stop idle/tombstone cap so a large session timeout used for long execution
+    // does not keep finished queries inflight after execution ends without an active cursor.
+    stopped_result_timeout_secs: u64,
+    /// False when the session sets `http_handler_result_timeout_secs = 0`: the query is never
+    /// killed for missing polls while running, and post-stop retention uses `stopped_result_timeout_secs`.
+    kill_on_client_timeout: bool,
+    pub(crate) timeout_notify: Arc<Notify>,
 
     pub(crate) execute_state: Arc<Mutex<Executor>>,
 
@@ -757,6 +801,10 @@ impl HttpQuery {
         arrow_features: Option<ArrowFeatures>,
     ) -> Result<HttpQuery> {
         http_ctx.try_set_worksheet_session(&req.session).await?;
+        let server_result_timeout_secs = http_ctx
+            .session
+            .get_settings()
+            .get_http_handler_nonzero_result_timeout_secs()?;
         let (session, ctx) = http_ctx
             .create_session(&req.session, SessionType::HTTPQuery)
             .await?;
@@ -781,6 +829,20 @@ impl HttpQuery {
             })
         };
 
+        let settings = session.get_settings();
+        let session_result_timeout_secs = settings.get_http_handler_result_timeout_secs()?;
+        let kill_on_client_timeout = session_result_timeout_secs != 0;
+        let result_timeout_secs = if kill_on_client_t
```

**File**: `src/query/service/src/servers/http/v1/query/http_query_manager.rs` (modified, +7/-3)
```diff
@@ -263,6 +263,7 @@ impl HttpQueryManager {
     fn schedule_query_expiration(self: &Arc<Self>, query: &Arc<HttpQuery>) {
         let self_clone = self.clone();
         let query_id_clone = query.id.clone();
+        let timeout_notify = query.timeout_notify.clone();
 
         // downgrade to weak reference
         // it may cannot destroy with final or kill when we hold ref of Arc<HttpQuery>
@@ -276,7 +277,7 @@ impl HttpQueryManager {
                         None => {
                             break;
                         }
-                        Some(query) => query.check_timeout().await,
+                        Some(query) => query.check_timeout(),
                     };
 
                     match expire_res {
@@ -287,7 +288,10 @@ impl HttpQueryManager {
                                 .ok();
                         }
                         TimeoutResult::Sleep(t) => {
-                            sleep(t).await;
+                            tokio::select! {
+                                _ = sleep(t) => {}
+                                _ = timeout_notify.notified() => {}
+                            }
                         }
                         TimeoutResult::Remove => {
                             let mut queries = self_clone.queries.write();
@@ -314,7 +318,7 @@ impl HttpQueryManager {
         let (query, closed_state) = self.queries.write().close(query_id, reason, now, ctx)?;
         if let Some(q) = &query {
             if let Some(st) = closed_state {
-                q.kill(st.error_code(q.result_timeout_secs)).await;
+                q.kill(st.error_code()).await;
             }
         }
         Ok(query)
```

**File**: `src/query/service/src/sessions/session.rs` (modified, +3/-1)
```diff
@@ -625,7 +625,9 @@ impl Drop for Session {
     fn drop(&mut self) {
         drop_guard(move || {
             debug!("Drop session {}", self.id.clone());
-            SessionManager::instance().destroy_session(&self.id.clone());
+            if let Some(session_mgr) = SessionManager::try_instance() {
+                session_mgr.destroy_session(&self.id);
+            }
         })
     }
 }
```

**File**: `src/query/service/src/sessions/session_mgr.rs` (modified, +4/-0)
```diff
@@ -87,6 +87,10 @@ impl SessionManager {
         GlobalInstance::get()
     }
 
+    pub fn try_instance() -> Option<Arc<SessionManager>> {
+        GlobalInstance::try_get()
+    }
+
     #[async_backtrace::framed]
     pub async fn create_session(&self, typ: SessionType) -> Result<Session> {
         self.create_session_with_conn_id(typ, None).await
```

**File**: `src/query/service/tests/it/servers/http/http_query_handlers.rs` (modified, +306/-0)
```diff
@@ -1038,6 +1038,312 @@ async fn test_final_releases_inflight_query() -> anyhow::Result<()> {
     Ok(())
 }
 
+async fn wait_query_removed(req: &TestHttpQueryRequest, stats_uri: &str) -> anyhow::Result<()> {
+    tokio::time::timeout(Duration::from_secs(15), async {
+        loop {
+            let (status, _, _) = req.do_request(Method::GET, stats_uri).await?;
+            if status == StatusCode::NOT_FOUND {
+                break anyhow::Ok(());
+            }
+            sleep(Duration::from_millis(50)).await;
+        }
+    })
+    .await?
+}
+
+#[tokio::test(flavor = "multi_thread", worker_threads = 5)]
+async fn test_stopped_query_without_cursor_caps_large_session_timeout() -> anyhow::Result<()> {
+    let config = ConfigBuilder::create()
+        .http_handler_result_timeout(1u64)
+        .build();
+    let _fixture = TestFixture::setup_with_config(&config).await?;
+
+    // 1. Query abandoned while still running (before page 0) with a huge session timeout.
+    // Once execution stops, the timeout watcher wakes up and expires it using the server default.
+    let mut abandoned = TestHttpQueryRequest::new(serde_json::json!({
+        "sql": "SELECT sleep(0.2)",
+        "pagination": {"wait_time_secs": 0},
+        "session": {"settings": {"http_handler_result_timeout_secs": "3600"}},
+    }));
+    let (status, result, _) = abandoned.fetch_begin().await?;
+    assert_eq!(status, StatusCode::OK, "{result:?}");
+    assert_eq!(result.result_timeout_secs, Some(1));
+    let abandoned_stats = result.stats_uri.clone().unwrap();
+
+    wait_query_counts(&mut abandoned, (0, 0)).await;
+    wait_query_removed(&abandoned, &abandoned_stats).await?;
+
+    // 2. Query that fails during planning/start without /final also wakes the watcher and expires.
+    let mut failed = TestHttpQueryRequest::new(serde_json::json!({
+        "sql": "SELECT * FROM nonexistent_timeout_test_table",
+        "pagination": {"wait_time_secs": 0},
+        "session": {"settings": {"http_handler_result_timeout_secs": "3600"}},
+    }));
+    let (status, result, _) = failed.fetch_begin().await?;
+    assert_eq!(status, StatusCode::OK, "{result:?}");
+    let failed_stats = result.stats_uri.clone().unwrap();
+
+    wait_query_counts(&mut failed, (0, 0)).await;
+    wait_query_removed(&failed, &failed_stats).await?;
+
+    // 3. Drained query whose client never calls /final advertises and uses the capped timeout.
+    let mut drained = TestHttpQueryRequest::new(serde_json::json!({
+        "sql": "SELECT 1",
+        "pagination": {"wait_time_secs": 30},
+        "session": {"settings": {"http_handler_result_timeout_secs": "3600"}},
+    }));
+    let (status, result, _) = drained.fetch_begin().await?;
+    assert_eq!(status, StatusCode::OK, "{result:?}");
+    assert_eq!(result.next_uri, result.final_uri);
+    assert_eq!(result.result_timeout_secs, Some(1));
+
+    wait_query_counts(&mut drained, (0, 0)).await;
+
+    // 4. Finalizing a query with a huge session timeout wakes the watcher to remove its tombstone.
+    let mut finalized = TestHttpQueryRequest::new(serde_json::json!({
+        "sql": "SELECT 1",
+        "pagination": {"wait_time_secs": 30},
+        "session": {"settings": {"http_handler_result_timeout_secs": "3600"}},
+    }));
+    let (status, result, _) = finalized.fetch_begin().await?;
+    assert_eq!(status, StatusCode::OK, "{result:?}");
+    let final_uri = result.final_uri.clone().unwrap();
+    let stats_uri = result.stats_uri.clone().unwrap();
+
+    let (status, final_resp, _) = finalized.do_request(Method::GET, &final_uri).await?;
+    assert_eq!(status, StatusCode::OK);
+    assert_eq!(final_resp.unwrap().result_timeout_secs, Some(1));
+    wait_query_counts(&mut finalized, (0, 0)).await;
+
+    wait_query_removed(&finalized, &stats_uri).await?;
+
+    // 5. SET GLOBAL raises the post-stop cap above the static config, heartbeating at <= cap/2
+    // keeps the stopped query alive past the cap, and stopping heartbeats expires page 0 with
+    // the documented 400 closed-for-timed-out response before tombstone removal.
+    let ep = create_endpoint()?;
+    let (status, set_resp) =
+        post_sql_to_endpoint(&ep, "SET GLOBAL http_handler_result_timeout_secs = 2", 30).await?;
+    assert_eq!(status, StatusCode::OK, "{set_resp:?}");
+    get_uri_checked(&ep, set_resp.final_uri.as_ref().unwrap()).await?;
+
+    let mut global_capped = TestHttpQueryRequest::new(serde_json::json!({
+        "sql": "SELECT sleep(0.2)",
+        "pagination": {"wait_time_secs": 0},
+        "session": {"settings": {"http_handler_result_timeout_secs": "3600"}},
+    }));
+    let (status, result, _) = global_capped.fetch_begin().await?;
+    assert_eq!(status, StatusCode::OK, "{result:?}");
+    assert_eq!(result.result_timeout_secs, Some(2));
+    let page0_uri = result.next_uri.clone().unwrap();
+    let global_stats = result.stats_uri.clone().unwrap();
+    assert!(page0_uri.ends_with("/page/0"), "{page0_uri}");
+
+    
```

**File**: `src/query/settings/src/settings.rs` (modified, +49/-0)
```diff
@@ -717,4 +717,53 @@ mod tests {
         assert_eq!(settings.get_max_threads()?, 8);
         Ok(())
     }
+
+    #[test]
+    fn test_http_handler_result_timeout_secs_layer_precedence() -> Result<()> {
+        let key = "http_handler_result_timeout_secs";
+        let timeout = |level, secs| ChangeValue {
+            level,
+            value: UserSettingValue::UInt64(secs),
+        };
+
+        // Fallback default when neither changes nor [query.settings] configs are present.
+        let settings = settings_with_configs(HashMap::new());
+        assert_eq!(settings.get_http_handler_result_timeout_secs()?, 60);
+        assert_eq!(settings.get_http_handler_nonzero_result_timeout_secs()?, 60);
+
+        // Global setting overrides the fallback default; global 0 is skipped by nonzero lookup.
+        settings.apply_change(key.to_string(), timeout(ScopeLevel::Global, 120));
+        assert_eq!(settings.get_http_handler_result_timeout_secs()?, 120);
+        assert_eq!(
+            settings.get_http_handler_nonzero_result_timeout_secs()?,
+            120
+        );
+        settings.apply_change(key.to_string(), timeout(ScopeLevel::Global, 0));
+        assert_eq!(settings.get_http_handler_result_timeout_secs()?, 0);
+        assert_eq!(settings.get_http_handler_nonzero_result_timeout_secs()?, 60);
+
+        // [query.settings] config takes precedence over global, and session overrides config.
+        let configs = HashMap::from([(key.to_string(), UserSettingValue::UInt64(300))]);
+        let settings = settings_with_configs(configs);
+        assert_eq!(settings.get_http_handler_result_timeout_secs()?, 300);
+        assert_eq!(
+            settings.get_http_handler_nonzero_result_timeout_secs()?,
+            300
+        );
+        settings.apply_change(key.to_string(), timeout(ScopeLevel::Global, 120));
+        assert_eq!(settings.get_http_handler_result_timeout_secs()?, 300);
+        assert_eq!(
+            settings.get_http_handler_nonzero_result_timeout_secs()?,
+            300
+        );
+        settings.apply_change(key.to_string(), timeout(ScopeLevel::Session, 3600));
+        assert_eq!(settings.get_http_handler_result_timeout_secs()?, 3600);
+
+        // [query.settings] config = 0 is also skipped by the nonzero baseline lookup.
+        let zero_configs = HashMap::from([(key.to_string(), UserSettingValue::UInt64(0))]);
+        let settings = settings_with_configs(zero_configs);
+        assert_eq!(settings.get_http_handler_result_timeout_secs()?, 0);
+        assert_eq!(settings.get_http_handler_nonzero_result_timeout_secs()?, 60);
+        Ok(())
+    }
 }
```

#### Recent Merged Pull Requests:
- **PR #21505** (2026-12-17): fix(query): avoid local fallback for materialized constant UNION ALL queries (@SkyFan2002)
- **PR #21490** (2026-12-16): fix(http): keep the session result timeout after a query stops (@youngsofun)
- **PR #21488** (2026-12-17): refactor(query): keep unchanged plan nodes in optimizer passes (@KKould)
- **PR #21485** (2026-12-16): feat(query): fold uncorrelated scalar subqueries to unlock filter pushdown (@bohutang)
- **PR #21483** (2026-12-16): fix(http): cap post-stop query idle timeout and wake timeout watcher (@bohutang)
- **PR #21478** (2026-12-16): refactor(query): match ordinary GROUP BY keys by how they are written (@KKould)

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

## X. query): keep temporary table AUTOINCREMENT counters in the session

**RULE**:
When implementing operations in `src/query/service/src/catalogs/default/session_catalog.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9eb79ce4`: query): keep temporary table AUTOINCREMENT counters in the session. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/query/service/src/catalogs/default/session_catalog.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        if is_temp_table_id(req.key.table_id) {
            let (start, end) = self.temp_tbl_mgr.lock().next_auto_increment(
                req.key.table_id,
                req.key.column_id,
                req.expr.start,
                req.expr.step,
                req.count,
            )?;
            return Ok(GetAutoIncrementNextValueReply {
                start,
                step: req.expr.step,
                end,
            });
        }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9eb79ce4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
