# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: databendlabs-databend-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs-databend-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T12:52:39.743Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-databendlabs-databend-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs-databend-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T12:52:39.743Z`  
> **Learning ID**: `LEARN-EVO-databendlabs-databend-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from databendlabs-databend-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/databendlabs-databend-learnings.md`  
> **Source**: github ([https://github.com/databendlabs/databend](https://github.com/databendlabs/databend))  
> **Source Version**: `62731fa8`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T12:52:31.608Z  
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
> **Harvest Timestamp**: 2026-12-13T12:52:31.601Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `databendlabs/databend`
- **Description**: Data Agent Ready Warehouse : One for  Analytics, Search, AI, Python Sandbox.  — rebuilt from scratch. Unified architecture on your S3.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9527 stars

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
- **Issue #21444** (2026-12-13): **feat(storage): accelerate REFRESH INDEX via unified distributed RefreshSource, prefix LIST, LIMIT, and OCC rebase**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  Accelerates `REFRESH <INVERTED|NGRAM|VECTOR|SPATIAL> INDEX` by unifying it onto the distributed `RefreshSource` 3-stage pipeline (shared with `REFRESH VIRTUAL COLUMN`, keeping in-place `NGRAM` local on the coordinator for bloom cache coherence), parallelizing planning with bounded adaptive prefix `LIST` and `LIMIT <n>` early-stop, and enabling per-segment OCC rebase on commit so concurrent `INSERT`/compaction/DML no longer aborts long refreshes.  ### Execution Paths (`main` vs `this PR`, 3-host cluster example)  ```text 3 physical hosts (N1..N3) refreshing 2,928 blocks across 59 segments (while concurrent DML runs):  main (coordinator-only, serial scan, strict prev_snapshot_id):   Plan (N1 only):     serial 59× segment GET + 59× stats GET + 2,928× S3 HEAD          [ignores LIMIT]   Build (N1 only):     N1: read ─> duplicate ─> build(blocking S3 PUT) ─> join ─> assemble     N2, N3: idle                                                     [2 hosts wasted]   Commit:     prev_snapshot_id = Some(S0) ──> any concurrent INSERT aborts (code 4025)  this PR (parallel plan + bounded prefix LIST, unified distributed RefreshSource, per-segment OCC rebase):   Plan (N1):     parallel segment GET (skip stats) + bounded S3 LIST (1,000 keys/req) + LIMIT early-stop   Build (RefreshSource Mod-reshuffled across N1..N3, 3-stage prefetch/CPU/async-PUT; NGRAM stays loc

- **Issue #21443** (2026-12-13): **feat(query): support single-node range-partitioned RECLUSTER FINAL**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  Extends the pure in-memory range-partitioned `RECLUSTER FINAL` engine (#21436) to single-node deployments and renames `enable_distributed_range_recluster` → `enable_range_recluster` (default `1`).  ### Why  On a single node, linear `RECLUSTER FINAL` caps each round to uncompressed `min(recluster_block_size, 30% RAM)` (`~5.8 GiB` on a 32 GiB node), forcing large tables into dozens of overlapping rounds with `1.4–3.1×` write amplification and incomplete depth convergence (`avg 1.7–3.0`). Running the compressed-bucket range engine locally lets a single node pack larger waves in RAM, stream tight single-range blocks directly from S3 in Phase B, and converge in far fewer rounds to `depth 1.00 / 1`.  ### Execution Path (`nodes == 1`)  ```text Multi-node (unchanged):   ReclusterRangeSource ─> Exchange(GlobalShuffle) ─> ReclusterRangeSink ─> Exchange(Merge) ─> CommitSink  Single-node (this PR, when wave > memory_threshold):   ReclusterRangeSource ─> ReclusterRangeSink (local Phase-A scatter + FastZstd RAM buffer, shared Phase-B sort/write) ─> CommitSink ```  - **Small tables (`total_bytes <= memory_threshold`)** stay on the 1-round linear path (no sampling or compression overhead). - **Large tables (`total_bytes > memory_threshold`)** run local Phase-A range routing (per-worker transient buffer capped at `32 MiB`) + tight-block direct S3 streaming + Phase-B streaming bucket s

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

### Incident Patch 1: `3c6634fa` (2026-12-12)
**Commit Message**: fix(query): skip inactive rows in concat and concat_ws (#21439)

concat ignored the evaluation context and copied every argument into
every row, so a wide prefix inside a sparse CASE branch was materialized
for all rows of the block.

Fixes #21367

**File**: `src/query/functions/src/scalars/string_multi_args.rs` (modified, +40/-3)
```diff
@@ -113,7 +113,7 @@ pub fn register(registry: &mut FunctionRegistry) {
                                 max: None,
                             }))
                         }),
-                        eval: scalar_evaluator(|args, _| {
+                        eval: scalar_evaluator(|args, ctx| {
                             let len = args.iter().find_map(|arg| match arg {
                                 Value::Column(col) => Some(col.len()),
                                 _ => None,
@@ -124,11 +124,19 @@ pub fn register(registry: &mut FunctionRegistry) {
                                 .collect::<Vec<_>>();
 
                             let size = len.unwrap_or(1);
+                            let active_rows = string_active_rows(len, ctx);
+                            let inactive = |idx: usize| {
+                                active_rows.as_ref().is_some_and(|rows| !rows.get_bit(idx))
+                            };
                             let mut builder = StringColumnBuilder::with_capacity(size);
 
                             match &args[0] {
                                 Value::Scalar(sep) => {
                                     for idx in 0..size {
+                                        if inactive(idx) {
+                                            builder.commit_row();
+                                            continue;
+                                        }
                                         for (arg_index, arg) in args.iter().skip(1).enumerate() {
                                             if arg_index != 0 {
                                                 builder.put_str(sep);
@@ -140,6 +148,10 @@ pub fn register(registry: &mut FunctionRegistry) {
                                 }
                                 Value::Column(c) => {
                                     for idx in 0..size {
+                                        if inactive(idx) {
+                                            builder.commit_row();
+                                            continue;
+                                        }
                                         for (arg_index, arg) in args.iter().skip(1).enumerate() {
                                             if arg_index != 0 {
                                                 builder.put_str(unsafe { c.index_unchecked(idx) });
@@ -179,14 +191,18 @@ pub fn register(registry: &mut FunctionRegistry) {
                     },
                     eval: FunctionEval::Scalar {
                         calc_domain: Box::new(FunctionDomain::Full),
-                        eval: scalar_evaluator(|args, _| {
+                        eval: scalar_evaluator(|args, ctx| {
                             type T = NullableType<StringType>;
                             let len = args.iter().find_map(|arg| match arg {
                                 Value::Column(col) => Some(col.len()),
                                 _ => None,
                             });
 
                             let size = len.unwrap_or(1);
+                            let active_rows = string_active_rows(len, ctx);
+                            let inactive = |idx: usize| {
+                                active_rows.as_ref().is_some_and(|rows| !rows.get_bit(idx))
+                            };
                             let new_args = args
                                 .iter()
                                 .map(|arg| arg.try_downcast::<T>().unwrap())
@@ -202,6 +218,10 @@ pub fn register(registry: &mut FunctionRegistry) {
                                     nullable_builder.validity.extend_constant(size, true);
 
                                     for idx in 0..size {
+                                        if inactive(idx) {
+                                            builder.commit_row();
+                                            continue;
+                                        }
                                         for (i, s) in new_args
                                             .iter()
                                             .skip(1)
@@ -221,6 +241,11 @@ pub fn register(registry: &mut FunctionRegistry) {
                                     let validity = &mut nullable_builder.validity;
 
                                     for idx in 0..size {
+                                        if inactive(idx) {
+                                            builder.commit_row();
+                                            validity.push(false);
+                                            continue;
+                                        }
                                         unsafe {
                                             match new_args[0].index_unchecked(idx) {
                                                 Some(sep) => {
@@ -700,7 +725,14 @@ fn inner_regexp_extract(
     }
 }
 
-fn concat_fn(args: &[Value<AnyType>], _: &mut EvalContext) -> Value<AnyType> {
+// Rows of a column call that the caller reads, `N
```

**File**: `src/query/functions/tests/it/scalars/string.rs` (modified, +125/-0)
```diff
@@ -14,16 +14,26 @@
 
 use std::io::Write;
 
+use databend_common_expression::Column;
+use databend_common_expression::DataBlock;
+use databend_common_expression::EvaluateOptions;
+use databend_common_expression::Evaluator;
 use databend_common_expression::FromData;
+use databend_common_expression::FunctionContext;
+use databend_common_expression::Value;
+use databend_common_expression::type_check;
+use databend_common_expression::types::Bitmap;
 use databend_common_expression::types::BooleanType;
 use databend_common_expression::types::Decimal128Type;
 use databend_common_expression::types::Decimal256Type;
 use databend_common_expression::types::DecimalSize;
 use databend_common_expression::types::StringType;
 use databend_common_expression::types::i256;
 use databend_common_expression::types::number::*;
+use databend_common_functions::BUILTIN_FUNCTIONS;
 use goldenfile::Mint;
 
+use super::parser;
 use super::run_ast;
 
 #[test]
@@ -845,3 +855,118 @@ fn test_to_uuid(file: &mut impl Write) {
         ),
     )]);
 }
+
+#[test]
+fn test_concat_skips_inactive_rows() {
+    // The rows that select another branch, e.g. of a `CASE`, must not copy the wide
+    // argument into the result.
+    let wide = "x".repeat(4096);
+    let columns = [
+        ("s", StringType::from_data(vec!["a", "b", "c", "d"])),
+        (
+            "n",
+            StringType::from_data_with_validity(vec!["a", "b", "c", "d"], vec![
+                true, true, false, true,
+            ]),
+        ),
+        (
+            "sep",
+            StringType::from_data_with_validity(vec!["-", "-", "-", "-"], vec![
+                true, true, true, false,
+            ]),
+        ),
+    ];
+    let active = Bitmap::from_iter([true, false, true, true]);
+    let cases = [
+        (format!("concat('{wide}', s)"), vec![
+            Some(format!("{wide}a")),
+            None,
+            Some(format!("{wide}c")),
+            Some(format!("{wide}d")),
+        ]),
+        (format!("concat('{wide}', n)"), vec![
+            Some(format!("{wide}a")),
+            None,
+            None,
+            Some(format!("{wide}d")),
+        ]),
+        (format!("concat_ws(',', '{wide}', s)"), vec![
+            Some(format!("{wide},a")),
+            None,
+            Some(format!("{wide},c")),
+            Some(format!("{wide},d")),
+        ]),
+        (format!("concat_ws(',', '{wide}', n)"), vec![
+            Some(format!("{wide},a")),
+            None,
+            Some(wide.clone()),
+            Some(format!("{wide},d")),
+        ]),
+        (format!("concat_ws(sep, '{wide}', s)"), vec![
+            Some(format!("{wide}-a")),
+            None,
+            Some(format!("{wide}-c")),
+            None,
+        ]),
+    ];
+
+    let block = DataBlock::new(
+        columns
+            .iter()
+            .map(|(_, column)| column.clone().into())
+            .collect(),
+        4,
+    );
+    let func_ctx = FunctionContext::default();
+    let evaluator = Evaluator::new(&block, &func_ctx, &BUILTIN_FUNCTIONS);
+    for (text, expected) in cases {
+        let raw_expr = parser::parse_raw_expr(
+            &text,
+            &columns
+                .iter()
+                .map(|(name, column)| (*name, column.data_type()))
+                .collect::<Vec<_>>(),
+            &BUILTIN_FUNCTIONS,
+        );
+        let expr = type_check::check(raw_expr, &BUILTIN_FUNCTIONS).unwrap();
+        let Value::Column(result) = evaluator
+            .partial_run(
+                &expr,
+                Some(active.clone()),
+                &mut EvaluateOptions::default(),
+                false,
+            )
+            .unwrap()
+        else {
+            panic!("expected a column result for {}", &text[..12]);
+        };
+
+        // Only the active rows hold the expected values; inactive rows are unspecified.
+        for (row, expected) in expected.iter().enumerate() {
+            if !active.get_bit(row) {
+                continue;
+            }
+            let value = result.index(row).unwrap();
+            assert_eq!(
+                value.as_string().map(|s| s.to_string()),
+                expected.clone(),
+                "{}.., row {row}",
+                &text[..12]
+            );
+        }
+
+        let Column::String(strings) = result.remove_nullable() else {
+            panic!("expected a string column for {}", &text[..12]);
+        };
+        let active_bytes: usize = (0..strings.len())
+            .filter(|row| active.get_bit(*row))
+            .map(|row| strings.index(row).unwrap().len())
+            .sum();
+        assert_eq!(
+            strings.total_bytes_len(),
+            active_bytes,
+            "{}.. copies inactive rows",
+            &text[..12]
+        );
+    }
+}
```

**File**: `src/query/functions/tests/it/scalars/testdata/string.txt` (modified, +1/-1)
```diff
@@ -1937,7 +1937,7 @@ evaluation (internal):
 | Column | Data                                                                                |
 +--------+-------------------------------------------------------------------------------------+
 | a      | Column(NullableColumn { column: StringColumn[a, b, c, d], validity: [0b____1011] }) |
-| Output | NullableColumn { column: StringColumn[a3, b3, c3, d3], validity: [0b____1011] }     |
+| Output | NullableColumn { column: StringColumn[a3, b3, , d3], validity: [0b____1011] }       |
 +--------+-------------------------------------------------------------------------------------+
 
 
```

**File**: `tests/sqllogictests/suites/query/functions/02_0031_function_strings_concat.test` (modified, +30/-0)
```diff
@@ -33,3 +33,33 @@ NULL
 NULL
 NULL
 
+
+# Rows that select another CASE branch skip the concat, and keep row alignment and NULLs.
+query IT
+SELECT id, CASE WHEN enabled THEN CONCAT('p-', s) ELSE 'other' END
+FROM (VALUES
+    (0, TRUE,  'a'),
+    (1, FALSE, 'b'),
+    (2, TRUE,  NULL),
+    (3, FALSE, NULL),
+    (4, TRUE,  'e')
+) AS t(id, enabled, s)
+ORDER BY id
+----
+0 p-a
+1 other
+2 NULL
+3 other
+4 p-e
+
+query IT
+SELECT number, CASE WHEN number % 3 = 1 THEN repeat('x', 3) || to_varchar(number) END
+FROM numbers(6)
+ORDER BY number
+----
+0 NULL
+1 xxx1
+2 NULL
+3 NULL
+4 xxx4
+5 NULL
```

**File**: `tests/sqllogictests/suites/query/functions/02_0033_function_strings_concat_ws.test` (modified, +32/-0)
```diff
@@ -36,3 +36,35 @@ NULL
 statement ok
 SELECT CONCAT_WS(',', NULL)
 
+
+# Rows that select another CASE branch skip the concat_ws, and keep row alignment and NULLs.
+query IT
+SELECT id, CASE WHEN enabled THEN CONCAT_WS(sep, 'p', s) ELSE 'other' END
+FROM (VALUES
+    (0, TRUE,  '-',  'a'),
+    (1, FALSE, '-',  'b'),
+    (2, TRUE,  NULL, 'c'),
+    (3, TRUE,  '-',  NULL),
+    (4, FALSE, NULL, NULL),
+    (5, TRUE,  '+',  'f')
+) AS t(id, enabled, sep, s)
+ORDER BY id
+----
+0 p-a
+1 other
+2 NULL
+3 p
+4 other
+5 p+f
+
+query IT
+SELECT number, CASE WHEN number % 3 = 1 THEN CONCAT_WS(',', 'x', to_varchar(number)) END
+FROM numbers(6)
+ORDER BY number
+----
+0 NULL
+1 x,1
+2 NULL
+3 NULL
+4 x,4
+5 NULL
```

---

### Incident Patch 2: `62731fa8` (2026-12-13)
**Commit Message**: feat(storage): accelerate REFRESH INDEX via unified distributed RefreshSource, prefix LIST, LIMIT, and OCC rebase (#21444)

* feat(storage): accelerate REFRESH INDEX via unified distributed RefreshSource, prefix LIST, LIMIT, and OCC rebase

* fix(storage): rebase refresh segments per-segment under concurrent compaction/DML

* fix(storage): match actual _i_i_v2/_i_v_v2 prefix constants in refresh presence checker

* refactor(storage): slim refresh index diff, keep in-place NGRAM local, isolate rebase tests

* fix(storage): bound prefix LIST entries and fix sqllogictest snapshot queries

**File**: `src/query/service/src/interpreters/interpreter_table_index_refresh.rs` (modified, +51/-54)
```diff
@@ -24,10 +24,13 @@ use databend_common_expression::types::UInt64Type;
 use databend_common_meta_app::schema::TableIndexType;
 use databend_common_sql::plans::RefreshTableIndexPlan;
 use databend_common_storages_fuse::FuseTable;
-use databend_common_storages_fuse::operations::do_refresh_table_index;
+use databend_common_storages_fuse::operations::plan_refresh_table_index;
 
 use crate::interpreters::Interpreter;
+use crate::physical_plans::RefreshKind;
+use crate::physical_plans::build_refresh_physical_plan;
 use crate::pipelines::PipelineBuildResult;
+use crate::schedulers::build_query_pipeline_without_render_result_set;
 use crate::sessions::QueryContext;
 use crate::sessions::TableContextTableAccess;
 
@@ -63,88 +66,82 @@ impl Interpreter for RefreshTableIndexInterpreter {
                 .ctx
                 .get_table(&self.plan.catalog, &self.plan.database, &self.plan.table)
                 .await?;
-            // check mutability
             table.check_mutable()?;
 
             let index_name = self.plan.index_name.clone();
-            let segment_locs = self.plan.segment_locs.clone();
             let table_meta = &table.get_table_info().meta;
             let Some(index) = table_meta.indexes.get(&index_name) else {
                 return Err(ErrorCode::RefreshIndexError(format!(
                     "{} index {} does not exist",
                     self.plan.index_type, index_name
                 )));
             };
-            let table_schema = &table_meta.schema;
-            let mut field_indices = Vec::with_capacity(index.column_ids.len());
-            for column_id in &index.column_ids {
-                for (index, field) in table_schema.fields.iter().enumerate() {
-                    if field.column_id() == *column_id {
-                        field_indices.push(index);
-                        break;
-                    }
-                }
+            let expected_type = match self.plan.index_type {
+                ast::TableIndexType::Inverted => TableIndexType::Inverted,
+                ast::TableIndexType::Ngram => TableIndexType::Ngram,
+                ast::TableIndexType::Vector => TableIndexType::Vector,
+                ast::TableIndexType::Spatial => TableIndexType::Spatial,
+            };
+            if index.index_type != expected_type {
+                return Err(ErrorCode::RefreshIndexError(format!(
+                    "Index {index_name} is not a {expected_type} index"
+                )));
             }
-            if field_indices.len() != index.column_ids.len() {
+            let table_schema = &table_meta.schema;
+            let valid_columns = index
+                .column_ids
+                .iter()
+                .all(|col_id| table_schema.fields.iter().any(|f| f.column_id() == *col_id));
+            if !valid_columns {
                 return Err(ErrorCode::RefreshIndexError(format!(
                     "{} index {} is invalid",
                     self.plan.index_type, index_name
                 )));
             }
-            let index_version = index.version.clone();
-            let index_schema = table_schema.project(&field_indices);
 
             let fuse_table = FuseTable::try_from_table(table.as_ref())?;
-
-            let index_type = match self.plan.index_type {
-                ast::TableIndexType::Inverted => TableIndexType::Inverted,
-                ast::TableIndexType::Ngram => TableIndexType::Ngram,
-                ast::TableIndexType::Vector => TableIndexType::Vector,
-                ast::TableIndexType::Spatial => TableIndexType::Spatial,
+            let Some(planned) = plan_refresh_table_index(
+                fuse_table,
+                self.ctx.clone(),
+                &[index_name],
+                self.plan.segment_locs.clone(),
+                self.plan.limit,
+            )
+            .await?
+            else {
+                let result_block =
+                    DataBlock::new_from_columns(vec![UInt64Type::from_data(vec![0])]);
+                return PipelineBuildResult::from_blocks(vec![result_block]);
             };
 
-            let mut build_res = PipelineBuildResult::create();
-            let refreshed_blocks = match self.plan.index_type {
-                ast::TableIndexType::Inverted => {
-                    // TODO: Refactor refresh inverted index
-                    fuse_table
-                        .do_refresh_inverted_index(
-                            self.ctx.clone(),
-                            index_name,
-                            index_version,
-                            &index.options,
-                            index_schema.into(),
-                            segment_locs,
-                            &mut build_res.main_pipeline,
-                        )
-                        .await?
-                }
-                _ => {
-                    do_refresh_table_index(
-                        fuse_table,
-                        self.ctx.clone(),

```

**File**: `src/query/service/src/interpreters/interpreter_virtual_column_refresh.rs` (modified, +17/-58)
```diff
@@ -15,31 +15,22 @@
 use std::sync::Arc;
 
 use databend_common_catalog::lock::LockTableOption;
-use databend_common_catalog::table::Table;
 use databend_common_catalog::table::TableExt;
 use databend_common_exception::Result;
 use databend_common_expression::DataBlock;
 use databend_common_expression::FromData;
 use databend_common_expression::types::UInt64Type;
-use databend_common_sql::executor::physical_plans::FragmentKind;
-use databend_common_sql::executor::physical_plans::MutationKind;
 use databend_common_sql::plans::RefreshVirtualColumnPlan;
 use databend_common_storages_fuse::FuseTable;
-use databend_common_storages_fuse::operations::PlannedVirtualColumnRefresh;
 use databend_common_storages_fuse::operations::plan_refresh_virtual_column;
 
 use crate::interpreters::Interpreter;
 use crate::interpreters::common::check_expected_table_id;
-use crate::physical_plans::CommitSink;
-use crate::physical_plans::CommitType;
-use crate::physical_plans::Exchange;
-use crate::physical_plans::PhysicalPlan;
-use crate::physical_plans::PhysicalPlanMeta;
-use crate::physical_plans::RefreshSource;
+use crate::physical_plans::RefreshKind;
+use crate::physical_plans::build_refresh_physical_plan;
 use crate::pipelines::PipelineBuildResult;
 use crate::schedulers::build_query_pipeline_without_render_result_set;
 use crate::sessions::QueryContext;
-use crate::sessions::TableContextCluster;
 use crate::sessions::TableContextTableAccess;
 use crate::sessions::TableContextTableManagement;
 
@@ -52,52 +43,6 @@ impl RefreshVirtualColumnInterpreter {
     pub fn try_create(ctx: Arc<QueryContext>, plan: RefreshVirtualColumnPlan) -> Result<Self> {
         Ok(Self { ctx, plan })
     }
-
-    fn build_physical_plan(
-        &self,
-        fuse_table: &FuseTable,
-        planned: PlannedVirtualColumnRefresh,
-    ) -> Result<PhysicalPlan> {
-        let table_info = fuse_table.get_table_info().clone();
-        let table_meta_timestamps = self
-            .ctx
-            .get_table_meta_timestamps(fuse_table, Some(planned.snapshot.clone()))?;
-        let is_distributed = !self.ctx.get_cluster().is_empty() && planned.parts.len() > 1;
-
-        let mut root = PhysicalPlan::new(RefreshSource {
-            meta: PhysicalPlanMeta::new("RefreshSource"),
-            parts: planned.parts,
-            table_info: table_info.clone(),
-            segment_layouts: planned.segment_layouts,
-            presampled_blocks: planned.presampled_blocks,
-        });
-        if is_distributed {
-            root = PhysicalPlan::new(Exchange {
-                input: root,
-                kind: FragmentKind::Merge,
-                keys: vec![],
-                allow_adjust_parallelism: true,
-                ignore_exchange: false,
-                meta: PhysicalPlanMeta::new("Exchange"),
-            });
-        }
-        let mut commit_plan = PhysicalPlan::new(CommitSink {
-            input: root,
-            table_info,
-            snapshot: Some(planned.snapshot),
-            commit_type: CommitType::Mutation {
-                kind: MutationKind::Refresh,
-                merge_meta: false,
-            },
-            update_stream_meta: vec![],
-            recluster_info: None,
-            table_meta_timestamps,
-            meta: PhysicalPlanMeta::new("CommitSink"),
-            expected_ttl: None,
-        });
-        commit_plan.adjust_plan_id(&mut 0);
-        Ok(commit_plan)
-    }
 }
 
 #[async_trait::async_trait]
@@ -171,7 +116,21 @@ impl Interpreter for RefreshVirtualColumnInterpreter {
             };
 
             let refreshed_blocks = planned.parts.len() as u64;
-            let physical_plan = self.build_physical_plan(fuse_table, planned)?;
+            let table_meta_timestamps = self
+                .ctx
+                .get_table_meta_timestamps(fuse_table, Some(planned.snapshot.clone()))?;
+            let physical_plan = build_refresh_physical_plan(
+                &self.ctx,
+                fuse_table,
+                planned.snapshot,
+                planned.parts,
+                RefreshKind::VirtualColumn {
+                    segment_layouts: planned.segment_layouts,
+                    presampled_blocks: planned.presampled_blocks,
+                },
+                vec![],
+                table_meta_timestamps,
+            )?;
             let mut commit_res =
                 build_query_pipeline_without_render_result_set(&self.ctx, &physical_plan).await?;
 
```

**File**: `src/query/service/src/physical_plans/mod.rs` (modified, +2/-0)
```diff
@@ -119,7 +119,9 @@ pub use physical_recluster::Recluster;
 pub use physical_recluster_range::RECLUSTER_RANGE_BUCKET_OVERFLOW;
 pub use physical_recluster_range::ReclusterRangeSink;
 pub use physical_recluster_range::ReclusterRangeSource;
+pub use physical_refresh_source::RefreshKind;
 pub use physical_refresh_source::RefreshSource;
+pub use physical_refresh_source::build_refresh_physical_plan;
 pub use physical_replace_async_source::ReplaceAsyncSourcer;
 pub use physical_replace_deduplicate::*;
 pub use physical_replace_into::ReplaceInto;
```

**File**: `src/query/service/src/physical_plans/physical_commit_sink.rs` (modified, +17/-4)
```diff
@@ -18,6 +18,7 @@ use std::sync::Arc;
 use databend_common_catalog::plan::ReclusterInfoSideCar;
 use databend_common_exception::Result;
 use databend_common_expression::DataSchemaRef;
+use databend_common_meta_app::schema::TableIndex;
 use databend_common_meta_app::schema::TableInfo;
 use databend_common_meta_app::schema::UpdateStreamMetaReq;
 use databend_common_pipeline::core::ExecutionInfo;
@@ -149,13 +150,20 @@ impl IPhysicalPlan for CommitSink {
                     )
                 })
             }
-            CommitType::Mutation { kind, merge_meta } => {
+            CommitType::Mutation { .. } | CommitType::Refresh { .. } => {
+                let (kind, merge_meta, expected_indexes) = match &self.commit_type {
+                    CommitType::Mutation { kind, merge_meta } => (*kind, *merge_meta, &[][..]),
+                    CommitType::Refresh { expected_indexes } => {
+                        (MutationKind::Refresh, false, expected_indexes.as_slice())
+                    }
+                    CommitType::Truncate { .. } => unreachable!(),
+                };
                 let cluster_key_info = table.cluster_key_info();
                 let acquire_commit_lock = self
                     .recluster_info
                     .as_ref()
                     .is_some_and(|info| info.acquire_commit_lock);
-                if *merge_meta {
+                if merge_meta {
                     builder.main_pipeline.add_accumulating_transformer(move || {
                         TransformMergeCommitMeta::create(cluster_key_info.clone())
                     });
@@ -184,7 +192,7 @@ impl IPhysicalPlan for CommitSink {
                                 vec![],
                                 recluster_info.removed_segment_indexes,
                                 recluster_info.removed_statistics,
-                                *kind,
+                                kind,
                                 self.table_meta_timestamps,
                             )
                             .with_retained_blocks(
@@ -194,7 +202,8 @@ impl IPhysicalPlan for CommitSink {
                         });
                 }
 
-                let snapshot_gen = MutationGenerator::new(self.snapshot.clone(), *kind);
+                let snapshot_gen = MutationGenerator::new(self.snapshot.clone(), kind)
+                    .with_expected_indexes(expected_indexes.to_vec());
                 builder.main_pipeline.add_sink(|input| {
                     FuseCommitSink::try_create(
                         table,
@@ -224,4 +233,8 @@ pub enum CommitType {
         kind: MutationKind,
         merge_meta: bool,
     },
+    Refresh {
+        #[serde(default)]
+        expected_indexes: Vec<TableIndex>,
+    },
 }
```

**File**: `src/query/service/src/physical_plans/physical_refresh_source.rs` (modified, +332/-87)
```diff
@@ -25,42 +25,144 @@ use databend_common_catalog::plan::VirtualColumnLayout;
 use databend_common_catalog::table::Table;
 use databend_common_exception::Result;
 use databend_common_expression::DataBlock;
+use databend_common_meta_app::schema::TableIndex;
+use databend_common_meta_app::schema::TableIndexType;
 use databend_common_meta_app::schema::TableInfo;
 use databend_common_pipeline::sources::EmptySource;
 use databend_common_pipeline::sources::PrefetchAsyncSourcer;
 use databend_common_pipeline_transforms::TransformPipelineHelper;
+use databend_common_sql::executor::physical_plans::FragmentKind;
 use databend_common_storages_fuse::FuseTable;
 use databend_common_storages_fuse::io::VirtualColumnBuilder;
 use databend_common_storages_fuse::operations::BuildVirtualColumnTransform;
+use databend_common_storages_fuse::operations::IndexRefreshPartSource;
 use databend_common_storages_fuse::operations::VirtualColumnRefreshPartInfo;
 use databend_common_storages_fuse::operations::VirtualColumnRefreshSource;
 use databend_common_storages_fuse::operations::WriteVirtualColumnTransform;
 use databend_common_storages_fuse::operations::virtual_column_source_fields;
+use databend_storages_common_table_meta::meta::TableMetaTimestamps;
+use databend_storages_common_table_meta::meta::TableSnapshot;
 use parking_lot::Mutex;
 
+use crate::physical_plans::CommitSink;
+use crate::physical_plans::CommitType;
+use crate::physical_plans::Exchange;
 use crate::physical_plans::physical_plan::IPhysicalPlan;
 use crate::physical_plans::physical_plan::PhysicalPlan;
 use crate::physical_plans::physical_plan::PhysicalPlanMeta;
 use crate::pipelines::PipelineBuilder;
+use crate::sessions::QueryContext;
+use crate::sessions::TableContextCluster;
 use crate::sessions::TableContextPartitionStats;
 use crate::sessions::TableContextProgress;
 
+/// Block-level maintenance refresh flavor executed by [`RefreshSource`].
+#[derive(Clone, serde::Serialize, serde::Deserialize)]
+pub enum RefreshKind {
+    VirtualColumn {
+        segment_layouts: HashMap<usize, Arc<VirtualColumnLayout>>,
+        #[serde(skip, default)]
+        presampled_blocks: Arc<Mutex<HashMap<String, DataBlock>>>,
+    },
+    TableIndex {
+        /// Sorted active index names aligned with `IndexRefreshPartInfo::missing`.
+        index_names: Vec<String>,
+        table_meta_timestamps: TableMetaTimestamps,
+    },
+}
+
+/// Unified distributed source for block-level Fuse refresh operations
+/// (`REFRESH VIRTUAL COLUMN` and `REFRESH <type> INDEX`).
 #[derive(Clone, serde::Serialize, serde::Deserialize)]
 pub struct RefreshSource {
     pub meta: PhysicalPlanMeta,
     pub parts: Partitions,
     pub table_info: TableInfo,
-    pub segment_layouts: HashMap<usize, Arc<VirtualColumnLayout>>,
-    #[serde(skip, default)]
-    pub presampled_blocks: Arc<Mutex<HashMap<String, DataBlock>>>,
+    pub kind: RefreshKind,
+}
+
+/// Whether a refresh plan can fan out across cluster workers.
+///
+/// NGRAM refresh rewrites fixed-path `_i_b/` files in place and only invalidates caches on the
+/// writing node, so it stays local on the coordinator to prevent stale bloom-footer offsets.
+fn should_distribute_refresh(
+    cluster_non_empty: bool,
+    part_count: usize,
+    expected_indexes: &[TableIndex],
+) -> bool {
+    let has_in_place_ngram = expected_indexes
+        .iter()
+        .any(|idx| idx.index_type == TableIndexType::Ngram);
+    !has_in_place_ngram && cluster_non_empty && part_count > 1
+}
+
+/// Builds the shared local/distributed `RefreshSource -> [Exchange(Merge)] -> CommitSink`
+/// physical plan used by both `REFRESH VIRTUAL COLUMN` and `REFRESH <type> INDEX`.
+pub fn build_refresh_physical_plan(
+    ctx: &Arc<QueryContext>,
+    fuse_table: &FuseTable,
+    snapshot: Arc<TableSnapshot>,
+    parts: Partitions,
+    kind: RefreshKind,
+    expected_indexes: Vec<TableIndex>,
+    table_meta_timestamps: TableMetaTimestamps,
+) -> Result<PhysicalPlan> {
+    let table_info = fuse_table.get_table_info().clone();
+    let is_distributed = should_distribute_refresh(
+        !ctx.get_cluster().is_empty(),
+        parts.len(),
+        &expected_indexes,
+    );
+
+    let mut root = PhysicalPlan::new(RefreshSource {
+        meta: PhysicalPlanMeta::new("RefreshSource"),
+        parts,
+        table_info: table_info.clone(),
+        kind,
+    });
+    if is_distributed {
+        root = PhysicalPlan::new(Exchange {
+            input: root,
+            kind: FragmentKind::Merge,
+            keys: vec![],
+            allow_adjust_parallelism: true,
+            ignore_exchange: false,
+            meta: PhysicalPlanMeta::new("Exchange"),
+        });
+    }
+    let mut commit_plan = PhysicalPlan::new(CommitSink {
+        input: root,
+        table_info,
+        snapshot: Some(snapshot),
+        commit_type: CommitType::Refresh { expected_indexes },
+        update_stream_meta: vec![],
+        recluster_info: None,
+        table_meta_timestamps,
+    
```

**File**: `src/query/service/tests/it/indexes/inverted_index/index_refresh.rs` (modified, +12/-22)
```diff
@@ -130,6 +130,7 @@ async fn test_fuse_do_refresh_inverted_index() -> anyhow::Result<()> {
         table: fixture.default_table_name(),
         index_name: index_name.clone(),
         segment_locs: None,
+        limit: None,
     };
     let interpreter = RefreshTableIndexInterpreter::try_create(ctx.clone(), refresh_index_plan)?;
     let _ = interpreter
@@ -382,16 +383,6 @@ async fn test_refresh_batch_shared_reads_and_hint_scope() -> anyhow::Result<()>
                     .await?,
                 segments.len() as u64
             );
-            // Retain the sum of per-index budgets after fan-in, not just the lane count.
-            let indexes_per_block = if mode == RefreshBatchMode::VirtualMetadata {
-                8
-            } else {
-                4
-            };
-            assert_eq!(
-                pipeline.get_max_threads(),
-                indexes_per_block * segments.len()
-            );
             PipelineCompleteExecutor::try_create(
                 pipeline,
                 ExecutorSettings::try_create(ctx.clone())?,
@@ -564,26 +555,25 @@ async fn test_refresh_batch_conflict_does_not_publish_snapshot() -> anyhow::Resu
         &mut pipeline,
     )
     .await?;
-    // Metadata-only DDL invalidates the table version but does not publish a new snapshot.
+    // Replacing one of the refreshed indexes concurrently invalidates the refresh plan.
     let catalog = ctx.get_catalog(&fixture.default_catalog_name()).await?;
     catalog
         .create_table_index(CreateTableIndexReq {
-            create_option: CreateOption::Create,
+            create_option: CreateOption::CreateOrReplace,
             tenant: ctx.get_tenant(),
             table_id: table.get_id(),
-            name: "concurrent".into(),
-            column_ids: vec![8],
-            sync_creation: true,
-            options: BTreeMap::new(),
+            name: "inv1".into(),
+            column_ids: vec![1],
+            sync_creation: false,
+            options: BTreeMap::from([("tokenizer".into(), "whitespace".into())]),
             index_type: TableIndexType::Inverted,
         })
         .await?;
-    assert!(
-        PipelineCompleteExecutor::try_create(pipeline, ExecutorSettings::try_create(ctx)?)?
-            .execute()
-            .await
-            .is_err()
-    );
+    let err = PipelineCompleteExecutor::try_create(pipeline, ExecutorSettings::try_create(ctx)?)?
+        .execute()
+        .await
+        .unwrap_err();
+    assert_eq!(err.code(), ErrorCode::REFRESH_INDEX_ERROR);
     let (failed, _) = refresh_batch_blocks(&fixture).await?;
     assert_eq!(failed.snapshot_id, before.snapshot_id);
     // Preserve the old Ngram in-place behavior. This test promises metadata
```

**File**: `src/query/service/tests/it/indexes/inverted_index/pruning.rs` (modified, +1/-0)
```diff
@@ -550,6 +550,7 @@ async fn test_block_pruner() -> anyhow::Result<()> {
         table: test_tbl_name.to_string(),
         index_name: index_name.clone(),
         segment_locs: None,
+        limit: None,
     };
     let interpreter = RefreshTableIndexInterpreter::try_create(ctx.clone(), refresh_index_plan)?;
     let _ = interpreter
```

**File**: `src/query/service/tests/it/indexes/spatial_index/index_refresh.rs` (modified, +2/-0)
```diff
@@ -153,6 +153,7 @@ async fn test_fuse_do_refresh_spatial_index() -> anyhow::Result<()> {
         table: fixture.default_table_name(),
         index_name: index_name1.clone(),
         segment_locs: None,
+        limit: None,
     };
     let interpreter = RefreshTableIndexInterpreter::try_create(ctx.clone(), refresh_index_plan1)?;
     let _ = interpreter
@@ -171,6 +172,7 @@ async fn test_fuse_do_refresh_spatial_index() -> anyhow::Result<()> {
         table: fixture.default_table_name(),
         index_name: index_name2.clone(),
         segment_locs: None,
+        limit: None,
     };
     let interpreter = RefreshTableIndexInterpreter::try_create(ctx.clone(), refresh_index_plan2)?;
     let _ = interpreter
```

#### Recent Merged Pull Requests:
- **PR #21444** (2026-12-13): feat(storage): accelerate REFRESH INDEX via unified distributed RefreshSource, prefix LIST, LIMIT, and OCC rebase (@bohutang)
- **PR #21443** (2026-12-13): feat(query): support single-node range-partitioned RECLUSTER FINAL (@bohutang)
- **PR #21439** (2026-12-12): fix(query): skip inactive rows in concat and concat_ws (@KKould)
- **PR #21438** (2026-12-12): fix(storage): name index v2 objects by segment_block_timestamp (@zhang2014)
- **PR #21436** (2026-12-13): feat(query): distributed range-partitioned RECLUSTER FINAL (@bohutang)
- **PR #21434** (2026-12-12): fix(storage): prevent delete hangs, abort dropped-table cleanup, fix backtrace (@SkyFan2002)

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

## X. query): skip inactive rows in concat and concat_ws

**RULE**:
When implementing operations in `src/query/functions/src/scalars/string_multi_args.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3c6634fa`: query): skip inactive rows in concat and concat_ws. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/query/functions/src/scalars/string_multi_args.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                        eval: scalar_evaluator(|args, ctx| {
                            let active_rows = string_active_rows(len, ctx);
                            let inactive = |idx: usize| {
                                active_rows.as_ref().is_some_and(|rows| !rows.get_bit(idx))
                            };
                                        if inactive(idx) {
                                            builder.commit_row();
                                            continue;
                                        }
                                        if inactive(idx) {
                                            builder.commit_row();
                                            continue;
                                        }
                        eval: scalar_evaluator(|args, ctx| {
                            let active_rows = string_active_rows(len, ctx);
                            let inactive = |idx: usize| {
                                active_rows.as_ref().is_some_and(|rows| !rows.get_bit(idx))
                            };
                                        if inactive(idx) {
                                            builder.commit_row(
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                        eval: scalar_evaluator(|args, _| {
                        eval: scalar_evaluator(|args, _| {
fn concat_fn(args: &[Value<AnyType>], _: &mut EvalContext) -> Value<AnyType> {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3c6634fa` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
