# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: databendlabs-databend-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs-databend-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T18:52:41.200Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-databendlabs-databend-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs-databend-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T18:52:41.200Z`  
> **Learning ID**: `LEARN-EVO-databendlabs-databend-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from databendlabs-databend-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/databendlabs-databend-learnings.md`  
> **Source**: github ([https://github.com/databendlabs/databend](https://github.com/databendlabs/databend))  
> **Source Version**: `42439f41`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T18:52:31.985Z  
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
> **Harvest Timestamp**: 2026-12-12T18:52:31.979Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `databendlabs/databend`
- **Description**: Data Agent Ready Warehouse : One for  Analytics, Search, AI, Python Sandbox.  — rebuilt from scratch. Unified architecture on your S3.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9526 stars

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
- **Issue #21438** (2026-12-12): **fix(storage): name index v2 objects by segment_block_timestamp**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  VACUUM can remove an inverted or vector index v2 object that a later snapshot still references. Reads of that block then fail with `StorageNotFound` (seen in production from `OPTIMIZE TABLE ... RECLUSTER` merging inverted indexes).  **Cause.** Vacuum removes `h`-prefixed objects that the gc root does not reference and whose name timestamp is before the gc root's. That is only safe if a name is never older than a snapshot committed while the writing statement runs.  | Object | Name timestamp on `main` | Safe | |---|---|---| | block, segment | `segment_block_timestamp` (snapshot timestamp + delta, checked at commit) | yes | | `_i_i_v2` inverted index | `Uuid::now_v7()` | no | | `_i_v_v2` vector index | `Uuid::now_v7()` | no |  ``` writer A: write h<T1>.index ................. commit (references h<T1>.index) writer B:        start > T1 ... commit S vacuum later picks S as gc root: h<T1>.index is unreferenced by S and T1 < S.timestamp -> removed ```  **Changes.**  - `gen_inverted_index_v2_location` and `gen_vector_index_v2_location` name objects from `segment_block_timestamp`, as blocks are. The timestamps are passed to the four write paths: index build with the block, stream block builder, recluster index merge, `REFRESH ... INDEX`. - `REFRESH INVERTED INDEX` now rebuilds an index whose file is missing or has another size than the metadata records, as vector index refres

- **Issue #21434** (2026-12-12): **fix(storage): prevent delete hangs, abort dropped-table cleanup, fix backtrace**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  Fixes three issues observed when `VACUUM ALL` hung in stage 2 (`VACUUM DROP TABLE`) on S3-compatible object storage:  - **Guard OpenDAL `0.55.0` `Deleter::close()` infinite loop & deduplicate delete batches**:   - In OpenDAL `0.55.0`, `Deleter` counts every `delete()` call in `cur_size` while `BatchDeleter` deduplicates into a `HashSet` and skips its `debug_assert!` checks in release builds, so duplicate listed keys, zero-progress `Ok(0)` flushes, or mismatched batch-delete responses can cause `Deleter::close()` to spin forever with no error or timeout.   - Added a `queued` progress guard in `RuntimeIO::<oio::Delete>` (`src/common/storage/src/runtime_layer.rs`) protecting all storage operators without adding another OpenDAL layer: reporting more deleted paths than `queued` fails immediately with a permanent `ErrorKind::Unexpected`, while reporting zero progress with queued paths remaining returns a temporary `ErrorKind::Unexpected` so an outer `RetryLayer` still retries recoverable all-temporary S3 `DeleteObjects` responses with backoff and terminates stuck/duplicate batches once retries are exhausted.   - Deduplicated per-batch paths in `AdaptiveDeleter::delete_batch` while preserving input order (so `remove_files` callers keep directories and manifests after their contents, reporting unique deleted count for `remove_all` and input-prefix accounting for `remove_files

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

### Incident Patch 1: `42439f41` (2026-12-12)
**Commit Message**: fix(storage): prevent delete hangs, abort dropped-table cleanup, fix backtrace (#21434)

* fix(storage): prevent delete hangs, abort dropped-table cleanup, fix backtrace

* fix(storage): make zero-progress delete guard retryable and refine vacuum/backtrace fixes

* fix(storage): preserve input order when deduplicating delete batches

**File**: `src/common/storage/src/adaptive_deleter.rs` (modified, +42/-10)
```diff
@@ -12,6 +12,7 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
+use std::collections::HashSet;
 use std::sync::Arc;
 use std::time::Instant;
 
@@ -210,7 +211,11 @@ impl AdaptiveDeleter {
                 break;
             }
             let slot = self.shared.acquire().await;
-            let outcome = self.shared.clone().delete_batch(slot, batch, true).await;
+            let outcome = self
+                .shared
+                .clone()
+                .delete_batch(slot, batch, BatchCount::Input)
+                .await;
             report.absorb(self.shared.complete(outcome));
             if report.error.is_some() {
                 break;
@@ -286,6 +291,7 @@ impl AdaptiveDeleter {
         // Directories only exist on filesystem-style backends: deepest first, the prefix last.
         if run.first_error.is_none() {
             dirs.sort_unstable_by(|a, b| b.len().cmp(&a.len()).then_with(|| b.cmp(a)));
+            dirs.dedup();
             if prefix_is_dir && prefix != "/" {
                 dirs.push(prefix);
             }
@@ -305,24 +311,50 @@ impl AdaptiveDeleter {
     }
 }
 
+#[derive(Clone, Copy)]
+enum BatchCount {
+    None,
+    Input,
+    Unique,
+}
+
 impl Shared {
     /// One delete request's worth of paths. The slot travels with the outcome and is
     /// released only once the policy has seen the result, or by `Drop` on cancellation.
     async fn delete_batch(
         self: Arc<Self>,
         slot: Slot,
         paths: Vec<String>,
-        counted: bool,
+        count: BatchCount,
     ) -> BatchOutcome {
-        let n = if counted { paths.len() } else { 0 };
+        let input_len = paths.len();
         let mut attempted = 0;
         let before = self.retry_stats.retried();
         let result = async {
             let mut deleter = self.operator.deleter().await?;
-            attempted = paths.len();
-            deleter.delete_iter(paths).await?;
+            attempted = input_len;
+            // Deduplicate per batch while preserving input order (remove_files callers rely
+            // on directories and manifests following their contents): OpenDAL 0.55's
+            // BatchDeleter uses a HashSet while Deleter counts every delete() call, so
+            // duplicates make Deleter::close() loop forever.
+            let unique: Vec<&str> = if paths.len() > 1 {
+                let mut seen = HashSet::with_capacity(paths.len());
+                paths
+                    .iter()
+                    .map(String::as_str)
+                    .filter(|path| seen.insert(*path))
+                    .collect()
+            } else {
+                paths.iter().map(String::as_str).collect()
+            };
+            let unique_len = unique.len();
+            deleter.delete_iter(unique).await?;
             deleter.close().await?;
-            Ok(n)
+            Ok(match count {
+                BatchCount::None => 0,
+                BatchCount::Input => input_len,
+                BatchCount::Unique => unique_len,
+            })
         }
         .await;
         let retried = self.retry_stats.retried().saturating_sub(before) as usize;
@@ -430,17 +462,17 @@ impl Run {
 
     /// Start deleting the objects at `paths` once a slot is free.
     async fn push(&mut self, paths: Vec<String>) {
-        self.admit(paths, true).await
+        self.admit(paths, BatchCount::Unique).await
     }
 
     /// Start removing a directory entry once a slot is free; not counted as an object.
     async fn push_dir(&mut self, dir: String) {
-        self.admit(vec![dir], false).await
+        self.admit(vec![dir], BatchCount::None).await
     }
 
     /// Wait for a slot, settling this call's own finished batches meanwhile so their outcome
     /// reaches the policy promptly. Nothing is admitted once a batch has failed.
-    async fn admit(&mut self, paths: Vec<String>, counted: bool) {
+    async fn admit(&mut self, paths: Vec<String>, count: BatchCount) {
         let slot = loop {
             if self.first_error.is_some() {
                 return;
@@ -461,7 +493,7 @@ impl Run {
             return;
         }
         self.batches.push(Box::pin(
-            self.shared.clone().delete_batch(slot, paths, counted),
+            self.shared.clone().delete_batch(slot, paths, count),
         ));
     }
 
```

**File**: `src/common/storage/src/runtime_layer.rs` (modified, +283/-20)
```diff
@@ -19,6 +19,8 @@ use std::sync::Arc;
 use databend_common_base::runtime::Runtime;
 use databend_common_base::runtime::ThreadTracker;
 use opendal::Buffer;
+use opendal::Error;
+use opendal::ErrorKind;
 use opendal::Metadata;
 use opendal::Result;
 use opendal::raw::Access;
@@ -214,6 +216,7 @@ pub struct RuntimeIO<R: 'static> {
     inner: Option<R>,
     runtime: Arc<Runtime>,
     spawn_task_name: String,
+    queued: usize,
 }
 
 impl<R> RuntimeIO<R> {
@@ -230,6 +233,7 @@ impl<R> RuntimeIO<R> {
             inner: Some(inner),
             runtime,
             spawn_task_name,
+            queued: 0,
         }
     }
 }
@@ -377,34 +381,66 @@ impl<R: oio::List> oio::List for RuntimeIO<R> {
 
 impl<R: oio::Delete> oio::Delete for RuntimeIO<R> {
     fn delete(&mut self, path: &str, args: OpDelete) -> Result<()> {
-        self.inner.as_mut().unwrap().delete(path, args)
+        self.inner
+            .as_mut()
+            .expect("deleter must be valid")
+            .delete(path, args)?;
+        self.queued += 1;
+        Ok(())
     }
 
     async fn flush(&mut self) -> Result<usize> {
-        if self.runtime.is_current() {
-            return self
-                .inner
+        let res = if self.runtime.is_current() {
+            self.inner
                 .as_mut()
                 .expect("deleter must be valid")
                 .flush()
-                .await;
-        }
-
-        let mut r = self.inner.take().expect("deleter must be valid");
-        let runtime = self.runtime.clone();
+                .await
+        } else {
+            let mut r = self.inner.take().expect("deleter must be valid");
+            let runtime = self.runtime.clone();
+
+            let (r, res) = runtime
+                .spawn_named(
+                    async move {
+                        let res = r.flush().await;
+                        (r, res)
+                    },
+                    self.spawn_task_name.clone(),
+                )
+                .await
+                .expect("join must success");
+            self.inner = Some(r);
+            res
+        };
 
-        let (r, res) = runtime
-            .spawn_named(
-                async move {
-                    let res = r.flush().await;
-                    (r, res)
-                },
-                self.spawn_task_name.clone(),
+        // Guard OpenDAL 0.55's Deleter::close() against looping forever or underflowing
+        // cur_size when the inner deleter deduplicates paths or reports zero progress.
+        let deleted = res?;
+        if deleted > self.queued {
+            return Err(Error::new(
+                ErrorKind::Unexpected,
+                format!(
+                    "deleter flush reported {} deleted paths exceeding {} queued",
+                    deleted, self.queued
+                ),
+            ));
+        }
+        if deleted == 0 && self.queued > 0 {
+            // Mark temporary so an outer RetryLayer retries recoverable all-temporary
+            // batch delete responses with backoff, while permanently stuck or duplicate
+            // batches terminate once retries are exhausted instead of looping forever.
+            return Err(Error::new(
+                ErrorKind::Unexpected,
+                format!(
+                    "deleter flush made no progress with {} queued path(s) remaining",
+                    self.queued
+                ),
             )
-            .await
-            .expect("join must success");
-        self.inner = Some(r);
-        res
+            .set_temporary());
+        }
+        self.queued -= deleted;
+        Ok(deleted)
     }
 }
 
@@ -537,4 +573,231 @@ mod tests {
         );
         Ok(())
     }
+
+    #[derive(Debug)]
+    struct MockBatchDeleteAccess;
+
+    #[derive(Clone, Debug)]
+    struct MockBatchDelete;
+
+    impl oio::BatchDelete for MockBatchDelete {
+        async fn delete_once(&self, _path: String, _args: OpDelete) -> Result<()> {
+            Ok(())
+        }
+
+        async fn delete_batch(
+            &self,
+            batch: Vec<(String, OpDelete)>,
+        ) -> Result<oio::BatchDeleteResult> {
+            Ok(oio::BatchDeleteResult {
+                succeeded: batch,
+                failed: Vec::new(),
+            })
+        }
+    }
+
+    impl Access for MockBatchDeleteAccess {
+        type Reader = ();
+        type Writer = ();
+        type Lister = ();
+        type Deleter = oio::BatchDeleter<MockBatchDelete>;
+
+        fn info(&self) -> Arc<AccessorInfo> {
+            let info = AccessorInfo::default();
+            info.set_native_capability(opendal::Capability {
+                delete: true,
+                delete_max_size: Some(100),
+                ..Default::default()
+            });
+            Arc::new(info)
+        }
+
+        async fn delete(&self) -> Result<(RpDelete, Self::Deleter)> {
+            Ok((RpDelete::default(), oio::BatchDeleter::new(MockBatchDelete)))
+        }
+    }
+
+
```

**File**: `src/common/storage/tests/it/adaptive_deleter.rs` (modified, +170/-0)
```diff
@@ -1067,3 +1067,173 @@ impl<D: opendal::raw::oio::Delete> opendal::raw::oio::Delete for GateDeleter<D>
         self.inner.flush().await
     }
 }
+
+#[derive(Debug)]
+struct DuplicateListingBatchAccess {
+    entries: Vec<(String, opendal::EntryMode)>,
+    submitted: Arc<Mutex<Vec<String>>>,
+    deleted: Arc<Mutex<Vec<String>>>,
+}
+
+struct VecEntryLister(std::collections::VecDeque<opendal::raw::oio::Entry>);
+
+impl opendal::raw::oio::List for VecEntryLister {
+    async fn next(&mut self) -> opendal::Result<Option<opendal::raw::oio::Entry>> {
+        Ok(self.0.pop_front())
+    }
+}
+
+#[derive(Clone, Debug)]
+struct RecordingBatchDelete {
+    deleted: Arc<Mutex<Vec<String>>>,
+}
+
+impl opendal::raw::oio::BatchDelete for RecordingBatchDelete {
+    async fn delete_once(
+        &self,
+        path: String,
+        _args: opendal::raw::OpDelete,
+    ) -> opendal::Result<()> {
+        self.deleted.lock().push(path);
+        Ok(())
+    }
+
+    async fn delete_batch(
+        &self,
+        batch: Vec<(String, opendal::raw::OpDelete)>,
+    ) -> opendal::Result<opendal::raw::oio::BatchDeleteResult> {
+        self.deleted
+            .lock()
+            .extend(batch.iter().map(|(path, _)| path.clone()));
+        Ok(opendal::raw::oio::BatchDeleteResult {
+            succeeded: batch,
+            failed: Vec::new(),
+        })
+    }
+}
+
+struct BoundedFlushDeleter<D> {
+    inner: D,
+    submitted: Arc<Mutex<Vec<String>>>,
+    flushes: usize,
+    max_flushes: usize,
+}
+
+impl<D: opendal::raw::oio::Delete> opendal::raw::oio::Delete for BoundedFlushDeleter<D> {
+    fn delete(&mut self, path: &str, args: opendal::raw::OpDelete) -> opendal::Result<()> {
+        self.submitted.lock().push(path.to_owned());
+        self.inner.delete(path, args)
+    }
+
+    async fn flush(&mut self) -> opendal::Result<usize> {
+        self.flushes += 1;
+        if self.flushes > self.max_flushes {
+            return Err(opendal::Error::new(
+                ErrorKind::Unexpected,
+                "deleter flush exceeded budget (possible infinite loop)",
+            ));
+        }
+        self.inner.flush().await
+    }
+}
+
+impl opendal::raw::Access for DuplicateListingBatchAccess {
+    type Reader = ();
+    type Writer = ();
+    type Lister = VecEntryLister;
+    type Deleter = BoundedFlushDeleter<opendal::raw::oio::BatchDeleter<RecordingBatchDelete>>;
+
+    fn info(&self) -> Arc<opendal::raw::AccessorInfo> {
+        let info = opendal::raw::AccessorInfo::default();
+        info.set_native_capability(opendal::Capability {
+            stat: true,
+            list: true,
+            list_with_recursive: true,
+            delete: true,
+            delete_max_size: Some(100),
+            ..Default::default()
+        });
+        Arc::new(info)
+    }
+
+    async fn stat(
+        &self,
+        path: &str,
+        _args: opendal::raw::OpStat,
+    ) -> opendal::Result<opendal::raw::RpStat> {
+        let mode = if path.ends_with('/') {
+            opendal::EntryMode::DIR
+        } else {
+            opendal::EntryMode::FILE
+        };
+        Ok(opendal::raw::RpStat::new(opendal::Metadata::new(mode)))
+    }
+
+    async fn list(
+        &self,
+        _path: &str,
+        _args: opendal::raw::OpList,
+    ) -> opendal::Result<(opendal::raw::RpList, Self::Lister)> {
+        let entries = self
+            .entries
+            .iter()
+            .map(|(path, mode)| opendal::raw::oio::Entry::new(path, opendal::Metadata::new(*mode)))
+            .collect();
+        Ok((opendal::raw::RpList::default(), VecEntryLister(entries)))
+    }
+
+    async fn delete(&self) -> opendal::Result<(opendal::raw::RpDelete, Self::Deleter)> {
+        Ok((opendal::raw::RpDelete::default(), BoundedFlushDeleter {
+            inner: opendal::raw::oio::BatchDeleter::new(RecordingBatchDelete {
+                deleted: self.deleted.clone(),
+            }),
+            submitted: self.submitted.clone(),
+            flushes: 0,
+            max_flushes: 8,
+        }))
+    }
+}
+
+#[tokio::test(flavor = "multi_thread")]
+async fn test_dedup_duplicate_paths_in_batch_deleter() {
+    let submitted = Arc::new(Mutex::new(Vec::new()));
+    let deleted = Arc::new(Mutex::new(Vec::new()));
+    let op = opendal::OperatorBuilder::new(DuplicateListingBatchAccess {
+        entries: vec![
+            ("t/b".to_string(), opendal::EntryMode::FILE),
+            ("t/a".to_string(), opendal::EntryMode::FILE),
+            ("t/b".to_string(), opendal::EntryMode::FILE),
+            ("t/sub/".to_string(), opendal::EntryMode::DIR),
+            ("t/sub/".to_string(), opendal::EntryMode::DIR),
+        ],
+        submitted: submitted.clone(),
+        deleted: deleted.clone(),
+    })
+    .finish();
+    let deleter = AdaptiveDeleter::new(op, Arc::new(RetryStats::default()), config()).unwrap();
+
+    // Without batch deduplication, OpenDAL 0.55's Deleter::close() would loop until
+    // BoundedFlushDelet
```

**File**: `src/query/ee/src/storages/fuse/operations/handler.rs` (modified, +2/-1)
```diff
@@ -44,11 +44,12 @@ impl VacuumHandler for RealVacuumHandler {
 
     async fn do_vacuum_drop_tables(
         &self,
+        ctx: Arc<dyn TableContext>,
         threads_nums: usize,
         tables: Vec<TableInfo>,
         safe_clone_table_ids: HashSet<u64>,
     ) -> VacuumDropTablesResult {
-        vacuum_drop_tables(threads_nums, tables, safe_clone_table_ids).await
+        vacuum_drop_tables(ctx, threads_nums, tables, safe_clone_table_ids).await
     }
 
     async fn do_vacuum_temporary_files(
```

**File**: `src/query/ee/src/storages/fuse/operations/vacuum_drop_tables.rs` (modified, +107/-10)
```diff
@@ -13,39 +13,96 @@
 // limitations under the License.
 
 use std::collections::HashSet;
+use std::pin::pin;
+use std::sync::Arc;
 use std::time::Instant;
 
 use databend_common_base::runtime::execute_futures_in_parallel;
+use databend_common_catalog::table_context::TableContext;
 use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
+use databend_common_exception::ResultExt;
 use databend_common_meta_app::schema::TableInfo;
 use databend_common_meta_app::schema::parse_clone_group_id;
+use databend_common_storage::AdaptiveConcurrencyConfig;
+use databend_common_storage::AdaptiveDeleter;
+use databend_common_storage::RetryStats;
 use databend_common_storages_fuse::FuseTable;
 use databend_enterprise_vacuum_handler::vacuum_handler::VacuumDropTablesResult;
 use databend_storages_common_table_meta::table::is_fuse_backed_engine;
 use log::error;
 use log::info;
 use opendal::Operator;
 
+fn check_aborting(ctx: Option<&dyn TableContext>) -> Result<()> {
+    if let Some(ctx) = ctx {
+        ctx.check_aborting()
+            .with_context(|| "vacuum drop table aborted")?;
+    }
+    Ok(())
+}
+
+#[async_backtrace::framed]
+pub async fn do_vacuum_drop_table(
+    ctx: Option<Arc<dyn TableContext>>,
+    tables: Vec<(TableInfo, Operator)>,
+) -> VacuumDropTablesResult {
+    do_vacuum_drop_table_inner(ctx, tables, true).await
+}
+
 #[async_backtrace::framed]
-pub async fn do_vacuum_drop_table(tables: Vec<(TableInfo, Operator)>) -> VacuumDropTablesResult {
+async fn do_vacuum_drop_table_inner(
+    ctx: Option<Arc<dyn TableContext>>,
+    tables: Vec<(TableInfo, Operator)>,
+    report_per_table_status: bool,
+) -> VacuumDropTablesResult {
     let mut failed_tables = HashSet::new();
     for (table_info, operator) in tables {
-        let result = vacuum_drop_single_table(&table_info, operator).await;
-        if result.is_err() {
-            let table_id = table_info.ident.table_id;
-            failed_tables.insert(table_id);
+        check_aborting(ctx.as_deref())?;
+        match vacuum_drop_single_table(
+            ctx.as_deref(),
+            &table_info,
+            operator,
+            report_per_table_status,
+        )
+        .await
+        {
+            Ok(()) => {}
+            Err(err) => {
+                // Never swallow query abort into failed_tables; exit immediately so the caller
+                // skips metadata GC and leaves un-vacuumed tables intact for the next run.
+                if err.is_abort() {
+                    return Err(err);
+                }
+                check_aborting(ctx.as_deref())?;
+                let table_id = table_info.ident.table_id;
+                failed_tables.insert(table_id);
+            }
         }
     }
     Ok(failed_tables)
 }
 
-async fn vacuum_drop_single_table(table_info: &TableInfo, operator: Operator) -> Result<()> {
+async fn vacuum_drop_single_table(
+    ctx: Option<&dyn TableContext>,
+    table_info: &TableInfo,
+    operator: Operator,
+    report_per_table_status: bool,
+) -> Result<()> {
     let dir = format!(
         "{}/",
         FuseTable::parse_storage_prefix_from_table_info(table_info)?
     );
 
+    if report_per_table_status {
+        if let Some(ctx) = ctx {
+            ctx.set_status_info(&format!(
+                "Vacuuming dropped table {:?} dir {:?}",
+                table_info.name, dir
+            ));
+        }
+    }
+
     info!(
         "vacuum drop table {:?} dir {:?}, is_external_table:{:?}",
         table_info.name,
@@ -55,7 +112,35 @@ async fn vacuum_drop_single_table(table_info: &TableInfo, operator: Operator) ->
 
     let start = Instant::now();
 
-    operator.remove_all(&dir).await.inspect_err(|err| {
+    // Use single-request AdaptiveDeleter so each batch is deduplicated before OpenDAL's
+    // Deleter without adding inner request concurrency on top of the outer worker pool.
+    let deleter = AdaptiveDeleter::new(
+        operator,
+        Arc::new(RetryStats::default()),
+        AdaptiveConcurrencyConfig {
+            initial: 1,
+            min: 1,
+            max: 1,
+            ..Default::default()
+        },
+    )
+    .expect("single-request adaptive delete bounds must be valid");
+
+    let remove_fut = deleter.remove_all(&dir);
+    let res = if let Some(ctx) = ctx {
+        let abort_notify = ctx.get_abort_notify();
+        match futures::future::select(pin!(abort_notify.notified()), pin!(remove_fut)).await {
+            futures::future::Either::Left(((), _)) => {
+                check_aborting(Some(ctx))?;
+                return Err(ErrorCode::aborting().with_context("vacuum drop table aborted"));
+            }
+            futures::future::Either::Right((res, _)) => res,
+        }
+    } else {
+        remove_fut.await
+    };
+
+    res.inspect_err(|err| {
         error!("failed to remove all in directory {}: {}", dir, err);
     })?;
 
@@ -70,9 +155,11 @@ async fn vacuum_drop_single_table(table_info: &TableInfo, operator: O
```

**File**: `src/query/ee/tests/it/storages/fuse/operations/vacuum.rs` (modified, +217/-8)
```diff
@@ -114,6 +114,7 @@ async fn test_fuse_do_vacuum_drop_tables() -> anyhow::Result<()> {
 
     {
         vacuum_drop_tables(
+            ctx.clone(),
             threads_nums,
             vec![table.get_table_info().clone()],
             HashSet::new(),
@@ -182,20 +183,31 @@ async fn test_vacuum_drop_clone_group_reclaims_only_authorized_leaf() -> anyhow:
         OPT_KEY_CLONE_GROUP_ID.to_string(),
         "not-a-table-id".to_string(),
     );
-    let failed =
-        vacuum_drop_tables(1, vec![malformed_info], HashSet::from([source.get_id()])).await?;
+    let failed = vacuum_drop_tables(
+        ctx.clone(),
+        1,
+        vec![malformed_info],
+        HashSet::from([source.get_id()]),
+    )
+    .await?;
     assert_eq!(failed, HashSet::from([source.get_id()]));
     source_fuse.get_operator_ref().stat(&source_marker).await?;
 
     // An ancestor is deferred unless the coordinator proves it has no existing clone child.
-    let failed =
-        vacuum_drop_tables(1, vec![source.get_table_info().clone()], HashSet::new()).await?;
+    let failed = vacuum_drop_tables(
+        ctx.clone(),
+        1,
+        vec![source.get_table_info().clone()],
+        HashSet::new(),
+    )
+    .await?;
     assert_eq!(failed, HashSet::from([source.get_id()]));
     source_fuse.get_operator_ref().stat(&source_marker).await?;
     clone_fuse.get_operator_ref().stat(&clone_marker).await?;
 
     // A leaf clone can be reclaimed independently while its live source directory remains.
     let failed = vacuum_drop_tables(
+        ctx.clone(),
         1,
         vec![clone.get_table_info().clone()],
         HashSet::from([clone.get_id()]),
@@ -676,7 +688,7 @@ async fn test_fuse_do_vacuum_drop_table_deletion_error() -> anyhow::Result<()> {
     let operator = OperatorBuilder::new(faulty_accessor.clone()).finish();
 
     let tables = vec![(table_info, operator)];
-    let failed_tables = do_vacuum_drop_table(tables).await?;
+    let failed_tables = do_vacuum_drop_table(None, tables).await?;
     assert!(!failed_tables.is_empty());
     // verify that accessor.delete() was called
     assert!(faulty_accessor.hit_delete_operation());
@@ -704,7 +716,7 @@ async fn test_fuse_vacuum_drop_tables_in_parallel_with_deletion_error() -> anyho
         // with one table and one thread, `vacuum_drop_tables_by_table_info` will NOT run in parallel
         let tables = vec![table];
         let num_threads = 1;
-        let failed_tables = vacuum_drop_tables_by_table_info(num_threads, tables).await?;
+        let failed_tables = vacuum_drop_tables_by_table_info(None, num_threads, tables).await?;
         // verify that accessor.delete() was called
         assert!(faulty_accessor.hit_delete_operation());
 
@@ -721,7 +733,7 @@ async fn test_fuse_vacuum_drop_tables_in_parallel_with_deletion_error() -> anyho
         // with 2 tables and 2 threads, `vacuum_drop_tables_by_table_info` will run in parallel (one table per thread)
         let tables = vec![table.clone(), table];
         let num_threads = 2;
-        let failed_tables = vacuum_drop_tables_by_table_info(num_threads, tables).await?;
+        let failed_tables = vacuum_drop_tables_by_table_info(None, num_threads, tables).await?;
         // verify that accessor.delete() was called
         assert!(faulty_accessor.hit_delete_operation());
         // verify that errors of deletions are not swallowed
@@ -752,7 +764,7 @@ async fn test_fuse_do_vacuum_drop_table_external_storage() -> anyhow::Result<()>
     let operator = OperatorBuilder::new(accessor.clone()).finish();
 
     let tables = vec![(table_info, operator)];
-    let failed_tables = do_vacuum_drop_table(tables).await?;
+    let failed_tables = do_vacuum_drop_table(None, tables).await?;
     assert!(!failed_tables.is_empty());
 
     // verify that accessor.delete() was NOT called
@@ -761,6 +773,203 @@ async fn test_fuse_do_vacuum_drop_table_external_storage() -> anyhow::Result<()>
     Ok(())
 }
 
+#[tokio::test(flavor = "multi_thread")]
+async fn test_fuse_vacuum_drop_tables_abort_and_status() -> anyhow::Result<()> {
+    use databend_common_catalog::table_context::TableContext;
+    use opendal::raw::OpList;
+    use opendal::raw::RpList;
+    use opendal::raw::oio;
+
+    #[derive(Debug)]
+    struct BlockingListAccessor {
+        started: Arc<tokio::sync::Notify>,
+    }
+
+    struct PendingLister;
+    impl oio::List for PendingLister {
+        async fn next(&mut self) -> opendal::Result<Option<oio::Entry>> {
+            std::future::pending().await
+        }
+    }
+
+    impl Access for BlockingListAccessor {
+        type Reader = ();
+        type Writer = ();
+        type Lister = PendingLister;
+        type Deleter = ();
+
+        fn info(&self) -> Arc<AccessorInfo> {
+            let info = AccessorInfo::default();
+            info.set_native_capability(opendal::Capability {
+                stat: true,
+                list: true,
+                list_with_recursive: true,
+        
```

**File**: `src/query/ee_features/vacuum_handler/src/vacuum_handler.rs` (modified, +3/-1)
```diff
@@ -36,6 +36,7 @@ pub trait VacuumHandler: Sync + Send {
 
     async fn do_vacuum_drop_tables(
         &self,
+        ctx: Arc<dyn TableContext>,
         threads_nums: usize,
         tables: Vec<TableInfo>,
         safe_clone_table_ids: HashSet<u64>,
@@ -88,12 +89,13 @@ impl VacuumHandlerWrapper {
     #[async_backtrace::framed]
     pub async fn do_vacuum_drop_tables(
         &self,
+        ctx: Arc<dyn TableContext>,
         threads_nums: usize,
         tables: Vec<TableInfo>,
         safe_clone_table_ids: HashSet<u64>,
     ) -> VacuumDropTablesResult {
         self.handler
-            .do_vacuum_drop_tables(threads_nums, tables, safe_clone_table_ids)
+            .do_vacuum_drop_tables(ctx, threads_nums, tables, safe_clone_table_ids)
             .await
     }
 
```

**File**: `src/query/service/src/interpreters/interpreter_vacuum_drop_tables.rs` (modified, +19/-1)
```diff
@@ -20,6 +20,7 @@ use chrono::Duration;
 use databend_common_catalog::catalog::Catalog;
 use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
+use databend_common_exception::ResultExt;
 use databend_common_license::license::Feature::Vacuum;
 use databend_common_license::license_manager::LicenseManagerSwitch;
 use databend_common_meta_api::GarbageCollectionApi;
@@ -44,6 +45,7 @@ use crate::sessions::TableContextLicense;
 use crate::sessions::TableContextQueryState;
 use crate::sessions::TableContextSettings;
 use crate::sessions::TableContextTableAccess;
+use crate::sessions::TableContextTelemetry;
 
 pub struct VacuumDropTablesInterpreter {
     ctx: Arc<QueryContext>,
@@ -112,6 +114,9 @@ impl VacuumDropTablesInterpreter {
 
         // first gc drop table ids
         for c in drop_db_table_ids.chunks(chunk_size) {
+            self.ctx
+                .check_aborting()
+                .with_context(|| "vacuum drop table aborted")?;
             info!("vacuum drop {} table ids: {:?}", c.len(), c);
             let req = GcDroppedTableReq {
                 tenant: self.ctx.get_tenant(),
@@ -128,6 +133,9 @@ impl VacuumDropTablesInterpreter {
 
         // then gc drop db ids
         for c in drop_db_ids.chunks(chunk_size) {
+            self.ctx
+                .check_aborting()
+                .with_context(|| "vacuum drop table aborted")?;
             info!("vacuum drop {} db ids: {:?}", c.len(), c);
             let req = GcDroppedTableReq {
                 tenant: self.ctx.get_tenant(),
@@ -162,6 +170,8 @@ impl Interpreter for VacuumDropTablesInterpreter {
                 .check_enterprise_enabled(self.ctx.get_license_key(), Vacuum)?;
 
             let ctx = self.ctx.clone();
+            ctx.check_aborting()
+                .with_context(|| "vacuum drop table aborted")?;
             let duration =
                 Duration::days(ctx.get_settings().get_data_retention_time_in_days()? as i64);
 
@@ -202,6 +212,8 @@ impl Interpreter for VacuumDropTablesInterpreter {
                     None,
                 ))
                 .await?;
+            ctx.check_aborting()
+                .with_context(|| "vacuum drop table aborted")?;
 
             // map: table id to its belonging db id
             let mut containing_db = BTreeMap::new();
@@ -278,6 +290,8 @@ impl Interpreter for VacuumDropTablesInterpreter {
             let mut deferred_clone_ids = HashSet::new();
             let mut safe_clone_table_ids = HashSet::new();
             for (group_id, candidate_ids) in candidate_clone_groups {
+                ctx.check_aborting()
+                    .with_context(|| "vacuum drop table aborted")?;
                 let bindings = catalog.list_clone_group_bindings(group_id).await?;
                 let members = match FuseTable::clone_descendant_ids(group_id, group_id, &bindings) {
                     Ok(members) => members,
@@ -308,7 +322,7 @@ impl Interpreter for VacuumDropTablesInterpreter {
             let handler = get_vacuum_handler();
             let threads_nums = self.ctx.get_settings().get_max_vacuum_threads()? as usize;
             let unreclaimed_fuse_table_ids = handler
-                .do_vacuum_drop_tables(threads_nums, fuse_tables, safe_clone_table_ids)
+                .do_vacuum_drop_tables(ctx.clone(), threads_nums, fuse_tables, safe_clone_table_ids)
                 .await?;
             // A clone member that still has descendants is deferred, not failed: its metadata is
             // retained until the lineage lets it go, so do not warn about it on every run.
@@ -370,6 +384,10 @@ impl Interpreter for VacuumDropTablesInterpreter {
                 info!("failed table ids: {:?}", failed_table_ids);
             }
 
+            ctx.set_status_info(&format!(
+                "Cleaning metadata for {} dropped items",
+                success_dropped_ids.len()
+            ));
             let num_meta_keys_removed = self.gc_drop_tables(catalog, success_dropped_ids).await?;
             let reclaimed_count = tables_count - unreclaimed_table_ids.len();
 
```

---

### Incident Patch 2: `17ee84ec` (2026-12-12)
**Commit Message**: fix(storage): name index v2 objects by segment_block_timestamp (#21438)

* fix(storage): name index v2 objects by segment_block_timestamp

Vacuum removes unreferenced `h`-prefixed objects named before its gc root.
Inverted and vector index v2 objects were named from the wall clock, so a
snapshot committed while the writing statement ran could later become the
gc root and have the still-referenced index object removed.

Name them from `segment_block_timestamp`, as blocks and segments are, and
let REFRESH rebuild an inverted index whose file is gone.

* refactor(storage): rename collect_inverted_index_metas to collect_block_index_metas

It also orders vector index metas.

**File**: `src/query/service/src/physical_plans/physical_recluster.rs` (modified, +1/-0)
```diff
@@ -583,6 +583,7 @@ impl Recluster {
                     builder.ctx.clone(),
                     index_merge_table.clone(),
                     index_merge.clone(),
+                    self.table_meta_timestamps,
                 )
             });
         }
```

**File**: `src/query/service/src/pipelines/processors/horizontal_recluster.rs` (modified, +18/-6)
```diff
@@ -1515,8 +1515,12 @@ mod tests {
         use databend_common_storages_fuse::operations::ReclusterIndexRowRange;
         use databend_common_storages_fuse::operations::TransformReclusterIndexMerge;
         let inputs = ReclusterIndexMergeInputs::try_create(fuse, &task)?.unwrap();
-        let mut collector =
-            TransformReclusterIndexMerge::new(admission_ctx.clone(), fuse.clone(), inputs);
+        let mut collector = TransformReclusterIndexMerge::new(
+            admission_ctx.clone(),
+            fuse.clone(),
+            inputs,
+            TestFixture::default_table_meta_timestamps(),
+        );
         for source_row in (0..2).rev() {
             let mut meta = blocks[0].1.as_ref().clone();
             meta.row_count = 2;
@@ -1566,12 +1570,20 @@ mod tests {
             assert!(block_meta.block_meta.inverted_index_size.unwrap() >= meta.size);
         }
         let inputs = ReclusterIndexMergeInputs::try_create(fuse, &task)?.unwrap();
-        let mut cancelled =
-            TransformReclusterIndexMerge::new(admission_ctx.clone(), fuse.clone(), inputs.clone());
+        let mut cancelled = TransformReclusterIndexMerge::new(
+            admission_ctx.clone(),
+            fuse.clone(),
+            inputs.clone(),
+            TestFixture::default_table_meta_timestamps(),
+        );
         assert!(cancelled.on_finish(false)?.is_empty());
         let cancelled_ctx = fixture.new_query_ctx().await?;
-        let mut cancelled =
-            TransformReclusterIndexMerge::new(cancelled_ctx.clone(), fuse.clone(), inputs);
+        let mut cancelled = TransformReclusterIndexMerge::new(
+            cancelled_ctx.clone(),
+            fuse.clone(),
+            inputs,
+            TestFixture::default_table_meta_timestamps(),
+        );
         cancelled_ctx.kill(ErrorCode::aborting());
         assert!(cancelled.on_finish(true).is_err());
         let source_metas = task.inverted_index_sources.clone();
```

**File**: `src/query/storages/fuse/src/io/locations.rs` (modified, +53/-6)
```diff
@@ -222,16 +222,24 @@ impl TableMetaLocationGenerator {
     }
 
     /// Generates a new immutable vector-index bundle location for one index build,
-    /// `_i_v_v2/{index_version}/h{uuid}.index`, mirroring inverted-index V2. The
-    /// `h`-prefixed object UUID lets vacuum select candidates by name and age.
-    pub fn gen_vector_index_v2_location(&self, index_version: &str) -> Location {
+    /// `_i_v_v2/{index_version}/h{uuid}.index`, mirroring inverted-index V2.
+    ///
+    /// The `h`-prefixed object UUID carries `segment_block_timestamp`, as a block's does:
+    /// vacuum removes unreferenced objects named before its gc root, so the name must not
+    /// be older than a snapshot committed while this statement runs.
+    pub fn gen_vector_index_v2_location(
+        &self,
+        index_version: &str,
+        table_meta_timestamps: TableMetaTimestamps,
+    ) -> Location {
+        let index_object_id = uuid_from_date_time(table_meta_timestamps.segment_block_timestamp);
         (
             format!(
                 "{}{}/{}{}.index",
                 self.vector_index_v2_location_prefix(),
                 index_version,
                 VACUUM2_OBJECT_KEY_PREFIX,
-                Uuid::now_v7().as_simple(),
+                index_object_id.as_simple(),
             ),
             u64::from(VECTOR_BUNDLE_VERSION),
         )
@@ -441,8 +449,15 @@ impl TableMetaLocationGenerator {
     ///
     /// The `h`-prefixed object UUID is independent from the data block UUID, so rebuilding the
     /// same index generation never overwrites an object still referenced by an older snapshot.
-    pub fn gen_inverted_index_v2_location(&self, index_version: &str) -> String {
-        let index_object_id = Uuid::now_v7();
+    /// It carries `segment_block_timestamp`, as a block's does: vacuum removes unreferenced
+    /// objects named before its gc root, so the name must not be older than a snapshot
+    /// committed while this statement runs.
+    pub fn gen_inverted_index_v2_location(
+        &self,
+        index_version: &str,
+        table_meta_timestamps: TableMetaTimestamps,
+    ) -> String {
+        let index_object_id = uuid_from_date_time(table_meta_timestamps.segment_block_timestamp);
         format!(
             "{}{}/{}{}.index",
             self.inverted_index_v2_location_prefix(),
@@ -558,4 +573,36 @@ mod tests {
         assert!(generation.chars().all(|ch| ch.is_ascii_hexdigit()));
         assert!(!first.contains("block_v4"));
     }
+
+    /// Vacuum removes unreferenced index objects named before its gc root. A name from the
+    /// wall clock is older than a snapshot committed while the writing statement runs.
+    #[test]
+    fn test_index_v2_locations_carry_segment_block_timestamp() {
+        use chrono::Duration;
+        use databend_storages_common_table_meta::meta::try_extract_uuid_v7_timestamp_from_path;
+
+        let generator = TableMetaLocationGenerator::new("table".to_string());
+        let timestamps = TableMetaTimestamps::new(None, Duration::hours(1));
+        let expected = timestamps.segment_block_timestamp.timestamp_millis();
+        let (block, _) = generator.gen_block_location(timestamps).0;
+
+        let inverted = generator.gen_inverted_index_v2_location("version", timestamps);
+        let (vector, _) = generator.gen_vector_index_v2_location("version", timestamps);
+        for location in [&block, &inverted, &vector] {
+            let timestamp = try_extract_uuid_v7_timestamp_from_path(location)
+                .unwrap()
+                .unwrap();
+            assert_eq!(timestamp.timestamp_millis(), expected, "{location}");
+        }
+        assert_ne!(
+            inverted,
+            generator.gen_inverted_index_v2_location("version", timestamps)
+        );
+        assert_ne!(
+            vector,
+            generator
+                .gen_vector_index_v2_location("version", timestamps)
+                .0
+        );
+    }
 }
```

**File**: `src/query/storages/fuse/src/io/write/block_index.rs` (modified, +6/-2)
```diff
@@ -35,6 +35,7 @@ use databend_storages_common_table_meta::meta::BlockMeta;
 use databend_storages_common_table_meta::meta::Location;
 use databend_storages_common_table_meta::meta::StatisticsOfSpatialColumns;
 use databend_storages_common_table_meta::meta::StatisticsOfVectorColumns;
+use databend_storages_common_table_meta::meta::TableMetaTimestamps;
 use opendal::Buffer;
 use opendal::Operator;
 
@@ -52,6 +53,7 @@ pub struct BlockIndexWriteContext {
     pub func_ctx: FunctionContext,
     pub physical_schema: TableSchemaRef,
     pub meta_locations: TableMetaLocationGenerator,
+    pub table_meta_timestamps: TableMetaTimestamps,
     pub bloom_location: Location,
     pub operator: Operator,
     pub write_settings: WriteSettings,
@@ -106,8 +108,9 @@ impl WrittenInvertedIndex {
     }
 }
 
-/// Builds the per-block inverted index metas in the deterministic order `BlockMeta` expects.
-pub fn collect_inverted_index_metas(
+/// Builds the per-block metas of inverted or vector indexes in the deterministic order
+/// `BlockMeta` expects.
+pub fn collect_block_index_metas(
     metas: impl IntoIterator<Item = BlockIndexMeta>,
 ) -> Vec<BlockIndexMeta> {
     let mut metas = metas.into_iter().collect::<Vec<_>>();
@@ -184,6 +187,7 @@ pub type BlockIndexMergeCheck = Box<dyn Fn() -> io::Result<()> + Send + Sync>;
 pub struct BlockIndexMergeContext {
     pub operator: Operator,
     pub locations: TableMetaLocationGenerator,
+    pub table_meta_timestamps: TableMetaTimestamps,
     pub outputs: Vec<Vec<BlockIndexSourceRows>>,
     pub check_interrupt: BlockIndexMergeCheck,
 }
```

**File**: `src/query/storages/fuse/src/io/write/block_writer.rs` (modified, +4/-3)
```diff
@@ -75,7 +75,7 @@ use crate::io::write::block_index::BlockIndexSpec;
 use crate::io::write::block_index::BlockIndexWriteContext;
 use crate::io::write::block_index::PendingBlockIndexOutput;
 use crate::io::write::block_index::PendingIndexFile;
-use crate::io::write::block_index::collect_inverted_index_metas;
+use crate::io::write::block_index::collect_block_index_metas;
 use crate::operations::column_parquet_metas;
 use crate::statistics::ClusterStatsGenerator;
 use crate::statistics::ClusterStatsState;
@@ -191,6 +191,7 @@ impl BlockBuilder {
             func_ctx: self.ctx.get_function_context()?,
             physical_schema: self.source_schema.clone(),
             meta_locations: self.meta_locations.clone(),
+            table_meta_timestamps: self.table_meta_timestamps,
             bloom_location: self.meta_locations.block_bloom_index_location(&block_id),
             operator: self.operator.clone(),
             write_settings: self.write_settings.clone(),
@@ -290,7 +291,7 @@ impl BlockBuilder {
             inverted_index_size = Some(inverted_index_size.unwrap_or(0) + inverted.total_size);
             inverted_index_metas.push(inverted.to_block_index_meta());
         }
-        let inverted_index_metas = collect_inverted_index_metas(inverted_index_metas);
+        let inverted_index_metas = collect_block_index_metas(inverted_index_metas);
         let block_meta = BlockMeta {
             row_count,
             block_size,
@@ -316,7 +317,7 @@ impl BlockBuilder {
                 .filter(|v| !v.files.is_empty())
                 .map(|v| v.files.iter().map(|(_, file)| file.size()).sum()),
             vector_index_location: None,
-            vector_index_metas: Some(collect_inverted_index_metas(
+            vector_index_metas: Some(collect_block_index_metas(
                 block_indexes
                     .vector
                     .as_ref()
```

**File**: `src/query/storages/fuse/src/io/write/inverted_index_merge.rs` (modified, +6/-1)
```diff
@@ -90,7 +90,7 @@ impl BlockIndexMerge for InvertedIndexMerge {
         for rows in context.outputs {
             let location = context
                 .locations
-                .gen_inverted_index_v2_location(&self.version);
+                .gen_inverted_index_v2_location(&self.version, context.table_meta_timestamps);
             locations.push((location.clone(), INVERTED_INDEX_FILE_FORMAT_VERSION));
             let rows = rows
                 .into_iter()
@@ -218,6 +218,11 @@ mod tests {
             func_ctx: Default::default(),
             physical_schema: schema,
             meta_locations: locations,
+            table_meta_timestamps:
+                databend_storages_common_table_meta::meta::TableMetaTimestamps::new(
+                    None,
+                    chrono::Duration::hours(1),
+                ),
             bloom_location: ("bloom.parquet".into(), 0),
             operator: Operator::new(Memory::default()).unwrap().finish(),
             write_settings: WriteSettings::default(),
```

**File**: `src/query/storages/fuse/src/io/write/inverted_index_writer.rs` (modified, +7/-3)
```diff
@@ -39,6 +39,7 @@ use databend_storages_common_io::BLOCKING_WRITE_MAX_CHUNKS;
 use databend_storages_common_io::BlockingWrite;
 use databend_storages_common_io::create_blocking_write;
 use databend_storages_common_table_meta::meta::Location;
+use databend_storages_common_table_meta::meta::TableMetaTimestamps;
 use databend_storages_common_table_meta::table::INVERTED_INDEX_OPT_FILTERS;
 use databend_storages_common_table_meta::table::INVERTED_INDEX_OPT_INDEX_RECORD;
 use databend_storages_common_table_meta::table::INVERTED_INDEX_OPT_MODE;
@@ -102,8 +103,9 @@ impl InvertedIndexBuilder {
     pub fn gen_inverted_index_location(
         &self,
         location_generator: &TableMetaLocationGenerator,
+        table_meta_timestamps: TableMetaTimestamps,
     ) -> String {
-        location_generator.gen_inverted_index_v2_location(&self.version)
+        location_generator.gen_inverted_index_v2_location(&self.version, table_meta_timestamps)
     }
 
     pub(crate) fn into_write_spec(self) -> InvertedIndexWriteSpec {
@@ -129,8 +131,10 @@ impl BlockIndexSpec for InvertedIndexWriteSpec {
 
     fn new_writer(&self, context: BlockIndexWriteContext) -> Result<Box<dyn BlockIndexWriter>> {
         let location = (
-            self.builder
-                .gen_inverted_index_location(&context.meta_locations),
+            self.builder.gen_inverted_index_location(
+                &context.meta_locations,
+                context.table_meta_timestamps,
+            ),
             INVERTED_INDEX_FILE_FORMAT_VERSION,
         );
         Ok(Box::new(InvertedIndexBlockWriter {
```

**File**: `src/query/storages/fuse/src/io/write/stream/block_builder.rs` (modified, +17/-12)
```diff
@@ -70,7 +70,7 @@ use crate::io::write::block_index::PendingIndexFile;
 use crate::io::write::block_index::PendingSpatialIndex;
 use crate::io::write::block_index::PendingVectorIndex;
 use crate::io::write::block_index::WrittenInvertedIndex;
-use crate::io::write::block_index::collect_inverted_index_metas;
+use crate::io::write::block_index::collect_block_index_metas;
 use crate::io::write::stream::ColumnStatisticsState;
 use crate::io::write::stream::block_builder::ArrowParquetWriter::Initialized;
 use crate::operations::column_parquet_metas;
@@ -208,7 +208,10 @@ impl StreamBlockBuilder {
         let mut inverted_index_writers =
             Vec::with_capacity(properties.inverted_index_builders.len());
         for builder in &properties.inverted_index_builders {
-            let location = builder.gen_inverted_index_location(&properties.meta_locations);
+            let location = builder.gen_inverted_index_location(
+                &properties.meta_locations,
+                properties.table_meta_timestamps,
+            );
             let writer = InvertedIndexWriter::try_create(
                 Arc::new(builder.schema.clone()),
                 &builder.options,
@@ -389,19 +392,21 @@ impl StreamBlockBuilder {
                     .as_ref()
                     .and_then(|state| state.draft_virtual_block_meta.path_statistics.clone())
             });
-        let (vector_index_state, vector_stats) = if let Some(ref mut vector_index_builder) =
-            self.vector_index_builder
-        {
-            let result = vector_index_builder.finalize_block(&self.properties.meta_locations)?;
-            (result.files, result.statistics)
-        } else {
-            (Vec::new(), None)
-        };
+        let (vector_index_state, vector_stats) =
+            if let Some(ref mut vector_index_builder) = self.vector_index_builder {
+                let result = vector_index_builder.finalize_block(
+                    &self.properties.meta_locations,
+                    self.properties.table_meta_timestamps,
+                )?;
+                (result.files, result.statistics)
+            } else {
+                (Vec::new(), None)
+            };
 
         let vector_index_size = (!vector_index_state.is_empty())
             .then(|| vector_index_state.iter().map(|(meta, _)| meta.size).sum());
         let vector_index_metas =
-            collect_inverted_index_metas(vector_index_state.iter().map(|(meta, _)| meta.clone()));
+            collect_block_index_metas(vector_index_state.iter().map(|(meta, _)| meta.clone()));
 
         let (spatial_index_state, spatial_stats) =
             if let Some(ref mut spatial_index_builder) = self.spatial_index_builder {
@@ -427,7 +432,7 @@ impl StreamBlockBuilder {
             inverted_index_size = Some(inverted_index_size.unwrap_or(0) + inverted.total_size);
             inverted_index_metas.push(inverted.to_block_index_meta());
         }
-        let inverted_index_metas = collect_inverted_index_metas(inverted_index_metas);
+        let inverted_index_metas = collect_block_index_metas(inverted_index_metas);
         let block_meta = BlockMeta {
             row_count: self.row_count as u64,
             block_size: self.block_size as u64,
```

---

### Incident Patch 3: `37ff5d0d` (2026-12-12)
**Commit Message**: fix(query): cascade removal of unused chained materialized CTEs (#21430)

**File**: `src/query/sql/src/planner/optimizer/optimizers/operator/cte/cleanup_unused_cte.rs` (modified, +94/-40)
```diff
@@ -27,40 +27,20 @@ use crate::plans::PhysicalRelOperator;
 pub struct CleanupUnusedCTEOptimizer;
 
 impl CleanupUnusedCTEOptimizer {
-    /// Collect all CTE names that are referenced by MaterializeCTERef nodes and count their references
-    fn collect_referenced_ctes(s_expr: &PExpr) -> Result<HashMap<String, usize>> {
-        let mut referenced_ctes = HashMap::new();
-        Self::collect_referenced_ctes_recursive(s_expr, &mut referenced_ctes)?;
-        Ok(referenced_ctes)
-    }
-
-    /// Recursively traverse the expression tree to find MaterializeCTERef nodes and count references
+    /// Remove unused CTEs bottom-up and accumulate surviving `MaterializedCTERef` counts
+    /// visible to enclosing `Sequence` scopes into `referenced_ctes`.
     #[recursive::recursive]
-    fn collect_referenced_ctes_recursive(
-        s_expr: &PExpr,
+    fn remove_unused_ctes(
+        mut s_expr: PExpr,
         referenced_ctes: &mut HashMap<String, usize>,
-    ) -> Result<()> {
-        // Check if current node is a MaterializeCTERef
+    ) -> Result<PExpr> {
         if let PhysicalRelOperator::MaterializedCTERef(consumer) = s_expr.plan() {
             *referenced_ctes
                 .entry(consumer.cte_name.clone())
                 .or_insert(0) += 1;
+            return Ok(s_expr);
         }
 
-        // Recursively process children
-        for child in s_expr.children() {
-            Self::collect_referenced_ctes_recursive(child, referenced_ctes)?;
-        }
-
-        Ok(())
-    }
-
-    /// Remove unused CTEs from the expression tree and update ref_count
-    #[recursive::recursive]
-    fn remove_unused_ctes(
-        mut s_expr: PExpr,
-        referenced_ctes: &HashMap<String, usize>,
-    ) -> Result<PExpr> {
         if let PhysicalRelOperator::Sequence(_) = s_expr.plan()
             && matches!(
                 s_expr.left_child().plan(),
@@ -76,37 +56,39 @@ impl CleanupUnusedCTEOptimizer {
                 unreachable!()
             };
 
-            let ref_count = referenced_ctes.get(&cte.cte_name).cloned().unwrap_or(0);
+            let mut right_referenced_ctes = HashMap::new();
+            let right_child_expr =
+                Self::remove_unused_ctes(right_child, &mut right_referenced_ctes)?;
+            let ref_count = right_referenced_ctes.remove(&cte.cte_name).unwrap_or(0);
+            for (cte_name, count) in right_referenced_ctes {
+                *referenced_ctes.entry(cte_name).or_insert(0) += count;
+            }
             if ref_count == 0 {
-                // Return the right child (main query) and skip the left child (CTE definition)
-                return Self::remove_unused_ctes(right_child, referenced_ctes);
+                // Skip the unused CTE definition so references inside it do not keep upstream CTEs alive.
+                return Ok(right_child_expr);
             }
 
             cte.ref_count = ref_count;
-            // Rebuild the left child with updated ref_count
             assert_eq!(left_child.children.len(), 1);
             let left_input = Self::remove_unused_ctes(
                 Arc::unwrap_or_clone(left_child.children.pop().unwrap()),
                 referenced_ctes,
             )?;
             let left_child_expr = PExpr::create_unary(cte, left_input);
-            let right_child_expr = Self::remove_unused_ctes(right_child, referenced_ctes)?;
             return Ok(PExpr::create_binary(
                 s_expr.plan,
                 left_child_expr,
                 right_child_expr,
             ));
         }
 
-        // Process children recursively
         let mut optimized_children = Vec::with_capacity(s_expr.arity());
         for child in std::mem::take(&mut s_expr.children) {
             let optimized_child =
                 Self::remove_unused_ctes(Arc::unwrap_or_clone(child), referenced_ctes)?;
             optimized_children.push(Arc::new(optimized_child));
         }
 
-        // Create new expression with optimized children
         Ok(s_expr.replace_children(optimized_children))
     }
 }
@@ -118,11 +100,8 @@ impl Optimizer<PExpr> for CleanupUnusedCTEOptimizer {
     }
 
     async fn optimize(&mut self, s_expr: PExpr) -> Result<PExpr> {
-        // Collect all referenced CTEs and their ref_count
-        let referenced_ctes = Self::collect_referenced_ctes(&s_expr)?;
-
-        // Remove unused CTEs and update ref_count
-        Self::remove_unused_ctes(s_expr, &referenced_ctes)
+        let mut referenced_ctes = HashMap::new();
+        Self::remove_unused_ctes(s_expr, &mut referenced_ctes)
     }
 }
 
@@ -202,11 +181,86 @@ mod tests {
             Arc::new(cte_ref("outer")),
         );
 
-        let referenced_ctes = CleanupUnusedCTEOptimizer::collect_referenced_ctes(&root).unwrap();
         let optimized =
-            CleanupUnusedCTEOptimizer::remove_unused_ctes(root, &referenced_ctes).unwrap();
+            CleanupUnusedCTEOptimizer::remove_unused_ctes(root, &mut HashMap::new()).unwrap();
 
      
```

**File**: `tests/sqllogictests/suites/query/cleanup_unused_cte.test` (modified, +42/-1)
```diff
@@ -109,4 +109,45 @@ select number as c from numbers(3) order by c;
 ----
 0
 1
-2 
\ No newline at end of file
+2
+
+# Test case 9: Chained auto-materialized CTEs whose middle CTE is eliminated by a false join
+query I
+SETTINGS (enable_auto_materialize_cte = 1)
+WITH
+    empty_t AS (SELECT 1 AS k WHERE 1 = 0),
+    a AS (SELECT number AS k FROM numbers(5)),
+    b AS (SELECT k FROM a UNION ALL SELECT k FROM a),
+    c AS (
+        SELECT t.k
+        FROM (SELECT k FROM b UNION ALL SELECT k FROM b) t
+        INNER JOIN empty_t e ON t.k = e.k
+    )
+SELECT k FROM c
+UNION ALL
+SELECT k FROM c
+ORDER BY k;
+----
+
+# Test case 10: Upstream auto-materialized CTE referenced by both an eliminated CTE and a live branch
+query I
+SETTINGS (enable_auto_materialize_cte = 1)
+WITH
+    empty_t AS (SELECT 1 AS k WHERE 1 = 0),
+    a AS (SELECT number AS k FROM numbers(3)),
+    b AS (SELECT k FROM a UNION ALL SELECT k FROM a),
+    c AS (
+        SELECT t.k
+        FROM (SELECT k FROM b UNION ALL SELECT k FROM b) t
+        INNER JOIN empty_t e ON t.k = e.k
+    )
+SELECT k FROM c
+UNION ALL
+SELECT k FROM c
+UNION ALL
+SELECT k FROM a
+ORDER BY k;
+----
+0
+1
+2
```

#### Recent Merged Pull Requests:
- **PR #21438** (2026-12-12): fix(storage): name index v2 objects by segment_block_timestamp (@zhang2014)
- **PR #21434** (2026-12-12): fix(storage): prevent delete hangs, abort dropped-table cleanup, fix backtrace (@SkyFan2002)
- **PR #21432** (2026-12-11): chore(query): log optimizer_skip_list once per statement (@dqhl76)
- **PR #21431** (closed): fix(query): skip HTTP queries closed while Starting and bound queue waits by the statement timeout (@youngsofun)
- **PR #21430** (2026-12-12): fix(query): cascade removal of unused chained materialized CTEs (@SkyFan2002)
- **PR #21426** (2026-12-11): fix(storage): share byte-bounded projected segment metadata in row fetch (@bohutang)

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

## X. storage): prevent delete hangs, abort dropped-table cleanup, fix backtrace

**RULE**:
When implementing operations in `src/common/storage/src/adaptive_deleter.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `42439f41`: storage): prevent delete hangs, abort dropped-table cleanup, fix backtrace. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/common/storage/src/adaptive_deleter.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::collections::HashSet;
            let outcome = self
                .shared
                .clone()
                .delete_batch(slot, batch, BatchCount::Input)
                .await;
            dirs.dedup();
#[derive(Clone, Copy)]
enum BatchCount {
    None,
    Input,
    Unique,
}

        count: BatchCount,
        let input_len = paths.len();
            attempted = input_len;
            // Deduplicate per batch while preserving input order (remove_files callers rely
            // on directories and manifests following their contents): OpenDAL 0.55's
            // BatchDeleter uses a HashSet while Deleter counts every delete() call, so
            // duplicates make Deleter::close() loop forever.
            let unique: Vec<&str> = if paths.len() > 1 {
                let mut seen = HashSet::with_capacity(paths.len());
                paths
                    .iter()
                    .map(String::as_str)
                    .filter(|path| seen.insert(*path))
                    .collect()
            } else {
                paths.iter().map(String::as_str).collect()
            };
            let unique_len = unique.len();
            deleter.delete_iter(
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            let outcome = self.shared.clone().delete_batch(slot, batch, true).await;
        counted: bool,
        let n = if counted { paths.len() } else { 0 };
            attempted = paths.len();
            deleter.delete_iter(paths).await?;
            Ok(n)
        self.admit(paths, true).await
        self.admit(vec![dir], false).await
    async fn admit(&mut self, paths: Vec<String>, counted: bool) {
            self.shared.clone().delete_batch(slot, paths, counted),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `42439f41` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
