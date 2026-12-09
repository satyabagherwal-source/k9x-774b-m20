# Domain G — Architecture Intelligence: Architecture Intelligence: databendlabs-databend-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs-databend-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T15:29:36.307Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-databendlabs-databend-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs-databend-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T15:29:36.307Z`  
> **Learning ID**: `LEARN-EVO-databendlabs-databend-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from databendlabs-databend-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/databendlabs-databend-learnings.md`  
> **Source**: github ([https://github.com/databendlabs/databend](https://github.com/databendlabs/databend))  
> **Source Version**: `c7a07f47`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T15:29:29.853Z  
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
> **Harvest Timestamp**: 2026-12-09T15:29:29.848Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `databendlabs/databend`
- **Description**: Data Agent Ready Warehouse : One for  Analytics, Search, AI, Python Sandbox.  — rebuilt from scratch. Unified architecture on your S3.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9523 stars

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
- **Issue #21397** (2026-12-09): **fix(query): prevent sync pipeline chains from starving async tasks and remote merge exchange**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  Fixes distributed `MERGE INTO` / mutation coordinator starvation where saturated local `Event::Sync` workers starved remote `Exchange(Merge)` receivers (`ExchangeSourceReader`) and caused remote worker nodes' CoW throughput to collapse by ~65× until the coordinator finished its local blocks.  ### Root Cause  During a multi-node `MERGE INTO` with heavy local block rewrites (`TransformMatchedBlockMutation` occupying all `max_threads` executor threads):  1. **`TableMutationAggregator` bounced every `MutationLogs` block through `Event::Async`**: `TableMutationAggregator::transform` performs only in-memory map/vector accumulation (zero `.await` calls; only `on_finish` writes segments asynchronously), yet `AsyncAccumulatingTransformer` spawned an async task per block. With all `max_threads` threads busy in long sync block rewrites, the single aggregator could only be re-scheduled once per thread completion, throttling cluster-wide log consumption well below the 4-node production rate. 2. **Local vs remote port ratio skew before `Exchange(Merge)`**: `add_matched_mutation_workers` left `worker_width` local matched ports exposed into `via_exchange_source` alongside 1 `ExchangeSourceReader` port per remote node, causing FIFO `ResizeProcessor` backpressure to serve local vs remote blocks at `worker_width : 1` whenever the downstream aggregator fell behind. 3. **Long `Event::Sync

- **Issue #21394** (2026-12-09): **feat(query): resolve settings as query > session > config > global**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  Settings now resolve as query > session > config > global > default.  Before, the last write won: `load_changes` and `SET GLOBAL` inserted global values over session and config values that were already set. Now a value only replaces one of the same or a lower level.  - Query level: unchanged, `QueryContext::get_settings` already puts query values in front of session values. - Config covers `[query.settings]` and the explicit fields `parquet_fast_read_bytes`, `max_storage_io_requests`, `databend_enterprise_license`. - Exception: `enterprise_license` keeps global > config, so a tenant can still replace the license in the config file. - `UNSET x` removes only the session value, `UNSET GLOBAL x` only the global value. Both then reload config and global values and report the value now in effect.  | Same session | main | this PR | | --- | --- | --- | | `SET x=1; SET GLOBAL x=2;` | x = 2 | x = 1 (SESSION) | | `SET x=1; UNSET GLOBAL x;` | x = default | x = 1 (SESSION) | | config `x=3`, `SET GLOBAL x=2` | x = 2 | x = 3 | | `UNSET x` on one session | reloads globals over other session values in that `Settings` | only touches x |  Breaking: `SET GLOBAL` no longer changes a setting the current session has set, or one the node config sets (except `enterprise_license`). To apply a global value to the current session, `UNSET x` first; to let it apply on a node, remove the key from t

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

### Incident Patch 1: `4b0ec6aa` (2026-12-09)
**Commit Message**: fix(query): check row counts and row ids in row fetch and parquet reads (#21363)

* fix(query): check row counts and row ids in row fetch and parquet reads

* fix(query): handle empty selections and TopK row counts in parquet read policies

- read_all returns an empty block when the row selection keeps no rows, so the
  row group is skipped instead of failing.
- PredicateAndTopkPolicy slices the prefetched block by the row count left
  after TopK.
- Add tests for PredicateAndTopkPolicy and for NoPrefetchPolicy with a filter.

* fix(query): resolve scan and row fetch columns by column id

A table column whose name matches a stream column or an internal column made
the scan, the mutation source and RowFetch resolve the name to the wrong
column. Check the column id of the resolved field, reject scans where two bound
columns share a name, and check the types of the fetched columns against the
bound columns when building RowFetch.

Stream columns are no longer lazy columns: the row fetcher reads the table
schema, which does not have them.

Also return an error for a row id pointing to a block without rows.

* fix(query): check column types when resolving table columns by name

A table c

**File**: `AGENTS.md` (modified, +1/-0)
```diff
@@ -2,6 +2,7 @@
 
 - Maintainer explicit guidance overrides docs and repository practice.
 - A clean full workspace build takes ~20 minutes; run targeted `cargo check -p <crate>` / `cargo test -p <crate>` and `make lint-fast` first (avoid full workspace `make lint` during iteration).
+- Cover behavior that SQL can reach with sqllogictests (`tests/sqllogictests/suites/`), not unit tests. Do not add unit tests that create tables, commit snapshots, or run whole SQL statements to check what a logic test can check. Write a unit test only when it checks one unit in isolation, such as a function, a decoder, or a state that SQL cannot produce (for example corrupted metadata).
 - Whenever you start databend-query yourself on a dev host or sandbox (performance verification, A/B benchmarks, manual checks, reproductions), use real object storage: `[storage] type = "s3"`. Never use local FS (`type = "fs"`, the default in `scripts/ci/deploy/config/*.toml`); local-FS numbers hide object-storage latency and do not count as validation. If the host provides an S3 bucket (e.g. sandbox storage preconfigured in `~/.aws/config`), set `bucket` / `root` / `region` and leave keys unset; if no object storage is available, ask the user instead of falling back to local FS. State the storage backend in PR benchmark results.
 - Core `databend-meta` server code lives in the separate `databend-meta` repository (`src/meta/` holds types, protos, compat conversions, and tooling).
 - PRs follow [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) and [`AI_POLICY.md`](AI_POLICY.md); fetch existing PR bodies before editing and preserve untouched sections.
```

**File**: `src/query/service/src/interpreters/interpreter_copy_into_table.rs` (modified, +3/-0)
```diff
@@ -68,6 +68,7 @@ use crate::interpreters::HookOperator;
 use crate::interpreters::Interpreter;
 use crate::interpreters::SelectInterpreter;
 use crate::interpreters::common::build_update_stream_reqs;
+use crate::interpreters::interpreter_table_create::is_valid_column;
 use crate::physical_plans::CopyIntoTable;
 use crate::physical_plans::CopyIntoTableSource;
 use crate::physical_plans::Exchange;
@@ -422,6 +423,7 @@ impl CopyIntoTableInterpreter {
                     let new_fields: Vec<_> = new_fields.into_iter().sorted().collect();
                     for (_, f) in new_fields {
                         let mut tf: TableField = (&f).try_into()?;
+                        is_valid_column(tf.name())?;
                         tf.data_type = tf.data_type.wrap_nullable();
                         if let Some(exprs) = &mut stage_table_info.default_exprs {
                             exprs.push(RemoteDefaultExpr::RemoteExpr(RemoteExpr::Constant {
@@ -576,6 +578,7 @@ impl CopyIntoTableInterpreter {
                 let new_fields = new_fields.into_iter().sorted_by(|a, b| a.0.cmp(&b.0));
                 let new_fields_count = new_fields.len();
                 for (_, mut field) in new_fields {
+                    is_valid_column(field.name())?;
                     field.data_type = field.data_type.wrap_nullable();
                     if let Some(exprs) = &mut stage_table_info.default_exprs {
                         exprs.push(RemoteDefaultExpr::RemoteExpr(RemoteExpr::Constant {
```

**File**: `src/query/service/src/physical_plans/physical_limit.rs` (modified, +2/-1)
```diff
@@ -260,7 +260,7 @@ impl PhysicalPlanBuilder {
             }
 
             let mut has_inner_column = false;
-            let fetched_fields = lazy_columns
+            let fetched_fields: Vec<DataField> = lazy_columns
                 .iter()
                 .map(|index| {
                     let col = metadata.column(*index);
@@ -292,6 +292,7 @@ impl PhysicalPlanBuilder {
                 true,
                 true,
             );
+            RowFetch::check_fetched_fields(&table_schema, &cols_to_fetch, &fetched_fields, false)?;
 
             let row_id_col_offset =
                 row_id_col_offsets
```

**File**: `src/query/service/src/physical_plans/physical_mutation.rs` (modified, +10/-4)
```diff
@@ -649,7 +649,7 @@ impl PhysicalPlanBuilder {
                 lazy_columns,
                 *target_table_index,
                 row_id_offset,
-            );
+            )?;
         }
 
         let output_schema = plan.output_schema()?;
@@ -918,7 +918,7 @@ fn build_mutation_row_fetch(
     lazy_columns: ColumnSet,
     target_table_index: usize,
     row_id_offset: usize,
-) -> PhysicalPlan {
+) -> Result<PhysicalPlan> {
     let metadata = metadata.read();
 
     let lazy_columns = lazy_columns
@@ -958,8 +958,14 @@ fn build_mutation_row_fetch(
         true,
         true,
     );
+    RowFetch::check_fetched_fields(
+        &table_schema,
+        &cols_to_fetch,
+        &fetched_fields,
+        need_wrap_nullable,
+    )?;
 
-    PhysicalPlan::new(RowFetch {
+    Ok(PhysicalPlan::new(RowFetch {
         input: plan,
         source: Box::new(source),
         row_id_col_offset: row_id_offset,
@@ -971,7 +977,7 @@ fn build_mutation_row_fetch(
         enable_block_id_repartition: true,
         stat_info: None,
         meta: PhysicalPlanMeta::new("RowFetch"),
-    })
+    }))
 }
 
 #[allow(clippy::too_many_arguments)]
```

**File**: `src/query/service/src/physical_plans/physical_row_fetch.rs` (modified, +45/-0)
```diff
@@ -18,10 +18,13 @@ use std::sync::Arc;
 use databend_common_catalog::cache_policy::CachePolicy;
 use databend_common_catalog::plan::DataSourcePlan;
 use databend_common_catalog::plan::Projection;
+use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
 use databend_common_expression::DataField;
 use databend_common_expression::DataSchemaRef;
 use databend_common_expression::DataSchemaRefExt;
+use databend_common_expression::TableSchema;
+use databend_common_expression::types::DataType;
 use databend_common_pipeline::core::InputPort;
 use databend_common_pipeline::core::OutputPort;
 use databend_common_pipeline::core::Pipe;
@@ -65,6 +68,48 @@ pub struct RowFetch {
     pub stat_info: Option<PlanStatsInfo>,
 }
 
+impl RowFetch {
+    /// Checks that the columns of `cols_to_fetch` match `fetched_fields` in number and types.
+    ///
+    /// The row fetcher reads `cols_to_fetch` from `table_schema` and appends them to the input
+    /// block, while the output schema of [`RowFetch`] appends `fetched_fields`, whose types
+    /// come from the bound columns.
+    pub fn check_fetched_fields(
+        table_schema: &TableSchema,
+        cols_to_fetch: &Projection,
+        fetched_fields: &[DataField],
+        need_wrap_nullable: bool,
+    ) -> Result<()> {
+        let projected_schema = cols_to_fetch.project_schema(table_schema);
+        let fetched_types = projected_schema.fields().iter().map(|field| {
+            let data_type = DataType::from(field.data_type());
+            match need_wrap_nullable {
+                true => data_type.wrap_nullable(),
+                false => data_type,
+            }
+        });
+        if projected_schema.num_fields() != fetched_fields.len()
+            || fetched_types
+                .zip(fetched_fields)
+                .any(|(data_type, field)| &data_type != field.data_type())
+        {
+            return Err(ErrorCode::TableSchemaMismatch(format!(
+                "columns to fetch [{}] do not match the bound columns [{}]",
+                projected_schema
+                    .fields()
+                    .iter()
+                    .map(|field| format!("{} {}", field.name(), field.data_type()))
+                    .join(", "),
+                fetched_fields
+                    .iter()
+                    .map(|field| format!("{} {}", field.name(), field.data_type()))
+                    .join(", "),
+            )));
+        }
+        Ok(())
+    }
+}
+
 #[typetag::serde]
 impl IPhysicalPlan for RowFetch {
     fn as_any(&self) -> &dyn Any {
```

**File**: `src/query/sql/src/planner/binder/select.rs` (modified, +5/-2)
```diff
@@ -737,8 +737,11 @@ impl Binder {
         let mut lazy_table_indexes = BTreeSet::new();
         let mut supported_lazy_cols = ColumnSet::new();
         for index in lazy_cols.iter() {
-            let table_index = match metadata.column(*index) {
-                ColumnEntry::BaseTableColumn(c) => c.table_index,
+            let column = metadata.column(*index);
+            let table_index = match column {
+                // The row fetcher reads the columns of the table schema, and stream columns are
+                // not part of it.
+                ColumnEntry::BaseTableColumn(c) if !column.is_stream_column() => c.table_index,
                 _ => continue,
             };
             let table = metadata.table(table_index).table();
```

**File**: `src/query/storages/common/table_meta/src/meta/v4/snapshot.rs` (modified, +60/-0)
```diff
@@ -22,7 +22,11 @@ use chrono::TimeDelta;
 use chrono::Utc;
 use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
+use databend_common_expression::ColumnId;
 use databend_common_expression::TableSchema;
+use databend_common_expression::is_internal_column;
+use databend_common_expression::is_internal_column_id;
+use databend_common_expression::is_stream_column_id;
 use databend_common_frozen_api::FrozenAPI;
 use databend_common_frozen_api::frozen_api;
 use databend_common_io::prelude::BinaryRead;
@@ -342,6 +346,62 @@ impl TableSnapshot {
         ensure_segments_unique(&self.segments)
     }
 
+    /// Columns of a table are bound and projected by name, and read from blocks by column id,
+    /// so a schema loaded from storage must not repeat a column name or a column id. Stream
+    /// columns and internal columns are appended to the table schema and looked up by name,
+    /// and told apart from table columns by their column ids, so a table column must not take
+    /// their names or column ids. DDL applies the same rules to the columns it creates.
+    pub fn ensure_schema_columns_valid(&self) -> Result<()> {
+        let fields = self.schema.fields();
+        let mut names = HashSet::with_capacity(fields.len());
+        let mut column_ids = HashSet::with_capacity(fields.len());
+        for field in fields {
+            if !names.insert(field.name().as_str()) {
+                return Err(
+                    self.invalid_schema(format!("duplicate column name {:?}", field.name()))
+                );
+            }
+            if is_internal_column(field.name()) {
+                return Err(self.invalid_schema(format!("reserved column name {:?}", field.name())));
+            }
+            // A field takes the column ids from its own up to one per leaf column.
+            let num_leaf_columns = field.data_type().num_leaf_columns();
+            let first = field.column_id();
+            let last = ColumnId::try_from(num_leaf_columns.saturating_sub(1))
+                .ok()
+                .and_then(|offset| first.checked_add(offset))
+                .ok_or_else(|| {
+                    self.invalid_schema(format!(
+                        "column ids of column {:?} out of range",
+                        field.name()
+                    ))
+                })?;
+            for column_id in first..=last {
+                if is_internal_column_id(column_id) || is_stream_column_id(column_id) {
+                    return Err(self.invalid_schema(format!(
+                        "reserved column id {column_id} in column {:?}",
+                        field.name()
+                    )));
+                }
+                // A tuple without fields has no leaf column, and does not take its column id.
+                if num_leaf_columns > 0 && !column_ids.insert(column_id) {
+                    return Err(self.invalid_schema(format!(
+                        "duplicate column id {column_id} in column {:?}",
+                        field.name()
+                    )));
+                }
+            }
+        }
+        Ok(())
+    }
+
+    fn invalid_schema(&self, reason: String) -> ErrorCode {
+        ErrorCode::StorageOther(format!(
+            "{reason} in the schema of table snapshot {}",
+            self.snapshot_id
+        ))
+    }
+
     /// Cumulative logical change counters, or `None` when absent or invalidated.
     ///
     /// The returned totals are only meaningful relative to another snapshot from
```

**File**: `src/query/storages/common/table_meta/src/readers/snapshot_reader.rs` (modified, +117/-0)
```diff
@@ -51,6 +51,7 @@ impl VersionedReader<TableSnapshot> for SnapshotVersion {
                 TableSnapshotV2::from(ts).into()
             }
         };
+        r.ensure_schema_columns_valid()?;
         Ok(r)
     }
 }
@@ -96,3 +97,119 @@ impl TableSnapshotAccessor for Option<Arc<TableSnapshot>> {
             .and_then(|snapshot| snapshot.summary.additional_stats_meta.clone())
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use std::io::Cursor;
+    use std::marker::PhantomData;
+
+    use chrono::TimeDelta;
+    use databend_common_expression::ColumnId;
+    use databend_common_expression::ORIGIN_VERSION_COLUMN_ID;
+    use databend_common_expression::ROW_ID_COLUMN_ID;
+    use databend_common_expression::TableDataType;
+    use databend_common_expression::TableField;
+    use databend_common_expression::types::NumberDataType;
+
+    use super::*;
+    use crate::meta::TableMetaTimestamps;
+
+    fn encoded_snapshot(fields: Vec<TableField>) -> Vec<u8> {
+        TableSnapshot::try_new(
+            None,
+            None,
+            TableSchema {
+                fields,
+                metadata: Default::default(),
+                next_column_id: 100,
+            },
+            Statistics::default(),
+            vec![],
+            None,
+            None,
+            TableMetaTimestamps::new(None, TimeDelta::hours(1)),
+        )
+        .unwrap()
+        .to_bytes()
+        .unwrap()
+    }
+
+    fn field(name: &str, data_type: TableDataType, column_id: ColumnId) -> TableField {
+        TableField::new_from_column_id(name, data_type, column_id)
+    }
+
+    #[test]
+    fn test_read_snapshot_with_invalid_columns() {
+        let int = TableDataType::Number(NumberDataType::Int64);
+        let tuple = TableDataType::Tuple {
+            fields_name: vec!["x".to_string(), "y".to_string()],
+            fields_type: vec![int.clone(), int.clone()],
+        };
+        let reader = SnapshotVersion::V4(PhantomData);
+        let read = |fields| reader.read(Cursor::new(encoded_snapshot(fields)));
+
+        // The fields of the tuple take the column ids 1 and 2.
+        let snapshot = read(vec![
+            field("a", int.clone(), 0),
+            field("t", tuple.clone(), 1),
+            field("b", int.clone(), 3),
+        ])
+        .unwrap();
+        assert_eq!(snapshot.schema.num_fields(), 3);
+        // A tuple without fields has no leaf column, so the next column may take its column id.
+        let empty_tuple = TableDataType::Tuple {
+            fields_name: vec![],
+            fields_type: vec![],
+        };
+        let snapshot = read(vec![
+            field("a", int.clone(), 0),
+            field("e", empty_tuple, 1),
+            field("b", int.clone(), 1),
+        ])
+        .unwrap();
+        assert_eq!(snapshot.schema.num_fields(), 3);
+
+        for (fields, reason) in [
+            (
+                vec![
+                    field("a", int.clone(), 0),
+                    field("b", int.clone(), 1),
+                    field("a", int.clone(), 2),
+                ],
+                "duplicate column name \"a\"",
+            ),
+            (
+                vec![field("a", int.clone(), 0), field("b", int.clone(), 0)],
+                "duplicate column id 0",
+            ),
+            (
+                vec![field("t", tuple.clone(), 0), field("b", int.clone(), 1)],
+                "duplicate column id 1",
+            ),
+            // Names and column ids of stream columns and internal columns.
+            (
+                vec![
+                    field("a", int.clone(), 0),
+                    field("_origin_version", TableDataType::String, 1),
+                ],
+                "reserved column name \"_origin_version\"",
+            ),
+            (
+                vec![field("a", int.clone(), ROW_ID_COLUMN_ID)],
+                "reserved column id",
+            ),
+            (
+                vec![field("t", tuple.clone(), ORIGIN_VERSION_COLUMN_ID - 1)],
+                "reserved column id",
+            ),
+            // The column ids of the tuple would go past the largest column id.
+            (
+                vec![field("t", tuple, ColumnId::MAX)],
+                "column ids of column \"t\" out of range",
+            ),
+        ] {
+            let err = read(fields).unwrap_err();
+            assert!(err.message().contains(reason), "{reason}: {err}");
+        }
+    }
+}
```

---

### Incident Patch 2: `52ac0813` (2026-12-08)
**Commit Message**: refactor(query): register typed scalar functions through one builder (#21342)

* refactor(query): register typed scalar functions through one builder

Write the vectorized dispatchers, the typed function builder and the register_* shorthands once over the argument tuple instead of once per arity, and keep a single nullable variant implementation. Nullable variants now compute their domain the same way for every registration path.

* refactor(query): keep column_from_iter for 3 and 4 argument kernels

Routing vectorize_3_arg and vectorize_4_arg through the builder dispatcher made a 3 argument Int64 kernel 2.2x slower: column_from_iter collects a number column in one pass, while the dispatcher pushes each row into a builder.

* fix(query): declare fallible scalar functions as MayThrow

A function whose domain is `Full` promises that it does not fail: its
nullable variant then has no NULL where no argument is NULL, so range
pruning folds `f(x) IS NULL` to FALSE and `f(x) IS NOT NULL` to TRUE
without evaluating `f`. Functions such as `h3_to_geo` and `bitmap_count`
declared `Full` while their kernel may fail, so a block was pruned or
its filter skipped and the error was lost.

Declare t

**File**: `src/query/expression/src/constant_folder/fold_rules.rs` (modified, +31/-9)
```diff
@@ -350,6 +350,17 @@ impl FoldRules {
             first_arg_type,
             arg_domains,
         );
+        let monotonicity_domain = || {
+            calculate_monotonicity_domain(
+                func_ctx,
+                return_type,
+                first_arg_type?,
+                arg_domains.first()?,
+                generics,
+                &function.signature.name,
+                eval.as_ref(),
+            )
+        };
         match (res, monotonic) {
             // `is_monotonic` only holds for exactly one argument.
             //
@@ -360,21 +371,32 @@ impl FoldRules {
             (
                 FunctionDomain::MayThrow | FunctionDomain::MayThrowDomain(_) | FunctionDomain::Full,
                 true,
-            ) => calculate_monotonicity_domain(
-                func_ctx,
-                return_type,
-                first_arg_type?,
-                arg_domains.first()?,
-                generics,
-                &function.signature.name,
-                eval.as_ref(),
-            ),
+            ) => monotonicity_domain(),
+            // A domain that knows only where the call is NULL, as the nullable variant of a call
+            // that may return any value has, is refined as `Full` is.
+            (FunctionDomain::Domain(domain), true)
+                if Self::has_full_values(&domain, return_type) =>
+            {
+                monotonicity_domain().or(Some(domain))
+            }
             (FunctionDomain::MayThrow | FunctionDomain::MayThrowDomain(_), _) => None,
             (FunctionDomain::Full, _) => Some(Domain::full(return_type)),
             (FunctionDomain::Domain(domain), _) => Some(domain),
         }
     }
 
+    /// Whether `domain`, of a value of `data_type`, may take every value that is not NULL.
+    fn has_full_values(domain: &Domain, data_type: &DataType) -> bool {
+        let value = match domain {
+            Domain::Nullable(NullableDomain {
+                value: Some(value), ..
+            }) => value.as_ref(),
+            Domain::Nullable(NullableDomain { value: None, .. }) => return false,
+            domain => domain,
+        };
+        *value == Domain::full(&data_type.remove_nullable())
+    }
+
     /// Decides how constant conditions simplify an `if` call with `arg_count`
     /// arguments. `constant_arg` returns the constant value of an argument, if any.
     ///
```

**File**: `src/query/expression/src/function.rs` (modified, +63/-27)
```diff
@@ -1273,19 +1273,20 @@ mod tests {
     use super::EvalContext;
     use super::EvalErrors;
     use super::FunctionContext;
+    use super::FunctionID;
+    use super::FunctionRegistry;
     use super::ScalarFunction;
     use crate::Constant;
     use crate::Expr;
     use crate::FromData;
+    use crate::FunctionDomain;
     use crate::Scalar;
-    use crate::combine_nullable_1_arg;
     use crate::function::function_factory::PassthroughNullable;
-    use crate::passthrough_nullable_1_arg;
     use crate::scalar_evaluator;
     use crate::types::AnyType;
     use crate::types::DataType;
     use crate::types::Int64Type;
-    use crate::types::NullableType;
+    use crate::types::NumberDataType;
     use crate::types::NumberScalar;
     use crate::utils::display::MAX_ERROR_ARG_CHARS;
     use crate::utils::display::MAX_ERROR_MESSAGE_CHARS;
@@ -1331,43 +1332,58 @@ mod tests {
     /// rows of the caller.
     #[test]
     fn call_function_scopes_errors_to_the_rows_that_ran() {
-        let wrappers: [(&str, Box<dyn ScalarFunction>); 3] = [
+        let mut registry = FunctionRegistry::empty();
+        registry.register_passthrough_nullable_1_arg::<Int64Type, Int64Type, _>(
+            "passthrough",
+            |_, _| FunctionDomain::Full,
+            |value, ctx| {
+                ctx.set_all_error("error");
+                value
+            },
+        );
+        registry.register_combine_nullable_1_arg::<Int64Type, Int64Type, _, _>(
+            "combine",
+            |_, _| FunctionDomain::Full,
+            |_, ctx| {
+                ctx.set_all_error("error");
+                Value::Scalar(Some(1))
+            },
+        );
+        // The overload 1 of a function registered with its nullable variant is the variant.
+        let nullable_variant = |name: &str| {
+            registry
+                .get(&FunctionID::Builtin {
+                    name: name.to_string(),
+                    id: 1,
+                })
+                .unwrap()
+        };
+        let passthrough = nullable_variant("passthrough");
+        let combine = nullable_variant("combine");
+        let wrappers: [(&str, &dyn ScalarFunction); 3] = [
             (
                 "PassthroughNullable",
-                Box::new(PassthroughNullable(
+                &PassthroughNullable(
                     |_: &[Value<AnyType>], ctx: &mut EvalContext| {
                         ctx.set_all_error("error");
                         Value::Scalar(Scalar::Number(NumberScalar::Int64(1)))
                     },
-                )),
+                    DataType::Number(NumberDataType::Int64),
+                ),
             ),
             (
-                "passthrough_nullable_1_arg",
-                scalar_evaluator(|args, ctx| {
-                    let arg = args[0].try_downcast::<NullableType<Int64Type>>().unwrap();
-                    passthrough_nullable_1_arg::<Int64Type, Int64Type>(|value, ctx| {
-                        ctx.set_all_error("error");
-                        value
-                    })(arg, ctx)
-                    .upcast()
-                }),
+                "register_passthrough_nullable_1_arg",
+                passthrough.eval.as_scalar().unwrap().2.as_ref(),
             ),
             (
-                "combine_nullable_1_arg",
-                scalar_evaluator(|args, ctx| {
-                    let arg = args[0].try_downcast::<NullableType<Int64Type>>().unwrap();
-                    combine_nullable_1_arg::<Int64Type, Int64Type>(|_, ctx| {
-                        ctx.set_all_error("error");
-                        Value::Scalar(Some(1))
-                    })(arg, ctx)
-                    .upcast()
-                }),
+                "register_combine_nullable_1_arg",
+                combine.eval.as_scalar().unwrap().2.as_ref(),
             ),
         ];
         let scalar = || Value::Scalar(Scalar::Number(NumberScalar::Int64(10)));
         let column = || Value::Column(Int64Type::from_opt_data(vec![Some(1), None, Some(3)]));
         let func_ctx = FunctionContext::default();
-        for (name, function) in &wrappers {
+        for (name, function) in wrappers {
             for (arg, not_null) in [(scalar(), [true; 3]), (column(), [true, false, true])] {
                 for validity in [
                     None,
@@ -1376,7 +1392,7 @@ mod tests {
                 ] {
                     let mut ctx = context(&func_ctx, 3);
                     ctx.validity = validity.clone();
-                    ctx.call_function(function.as_ref(), name, std::slice::from_ref(&arg));
+                    ctx.call_function(function, name, std::slice::from_ref(&arg));
                     let expected = (0..3)
                         .map(|row| {
                             not_null[row] && validity.as_ref().is_none_or(|v| v.get_bit(row))
@@ -1388,14 +1404,34 @@ mod tests {
             }
 
             let mut ctx = context(&func_ctx, 0);
-            ctx.call_functio
```

**File**: `src/query/expression/src/function/function_builder.rs` (modified, +284/-585)
```diff
@@ -25,23 +25,13 @@ use super::FunctionSignature;
 use super::NullableInput;
 use super::ScalarFunction;
 use super::ScalarFunctionDomain;
-use super::function_factory::PassthroughNullableDomain;
-use super::register_vectorize::PartialEvalPolicy;
-use super::register_vectorize::VectorizedFn1;
-use super::register_vectorize::VectorizedFn2;
-use super::register_vectorize::passthrough_nullable_1_arg;
-use super::register_vectorize::passthrough_nullable_2_arg;
-use super::register_vectorize::try_vectorize_with_builder_1_arg;
-use super::register_vectorize::vectorize_1_arg;
-use super::register_vectorize::vectorize_1_arg_with_policy;
-use super::register_vectorize::vectorize_2_arg;
-use super::register_vectorize::vectorize_2_arg_with_policy;
+use super::register_vectorize::*;
 use crate::EvalContext;
 use crate::FunctionContext;
 use crate::FunctionDomain;
 use crate::Scalar;
-use crate::VectorizedFn0;
 use crate::function_stat::DeriveStat;
+use crate::function_stat::ScalarFunctionStat;
 use crate::property::Domain;
 use crate::stat_distribution::ReturnStat;
 use crate::stat_distribution::StatBinaryArg;
@@ -51,7 +41,6 @@ use crate::types::AccessType;
 use crate::types::AnyType;
 use crate::types::ArgType;
 use crate::types::DataType;
-use crate::types::NullableType;
 use crate::types::ReturnType;
 use crate::values::Value;
 
@@ -65,15 +54,37 @@ impl FunctionRegistry {
     }
 }
 
+/// The overload that a typed function registers for its arguments nullable, see
+/// [`NullableInput`].
+#[derive(Clone, Copy, Debug, PartialEq, Eq)]
+pub enum NullableVariant {
+    /// The overload returns NULL where an argument is NULL, see
+    /// [`NullableInput::PassthroughVariant`].
+    Passthrough,
+    /// As `Passthrough`, for a function that returns a nullable result, see
+    /// [`NullableInput::CombineVariant`].
+    Combine,
+}
+
+impl NullableVariant {
+    /// How the overload whose nullable variant is the overload `variant` takes nullable
+    /// arguments.
+    fn input(self, variant: usize) -> NullableInput {
+        match self {
+            NullableVariant::Passthrough => NullableInput::PassthroughVariant { variant },
+            NullableVariant::Combine => NullableInput::CombineVariant { variant },
+        }
+    }
+}
+
 pub struct FunctionBuilder<'a, const IS_FACTORY: bool> {
     registry: &'a mut FunctionRegistry,
     name: String,
     property: Option<FunctionProperty>,
     aliases: Vec<String>,
     functions: Vec<Function>,
-    /// The positions in `functions` of the functions followed by their
-    /// passthrough nullable variant.
-    passthrough_pairs: Vec<usize>,
+    /// The positions in `functions` of the functions followed by their nullable variant.
+    nullable_pairs: Vec<(usize, NullableVariant)>,
     factory: Option<FunctionFactory>,
 }
 
@@ -88,7 +99,7 @@ impl<'a, const IS_FACTORY: bool> FunctionBuilder<'a, IS_FACTORY> {
             property: None,
             aliases: Vec::new(),
             functions: Vec::new(),
-            passthrough_pairs: Vec::new(),
+            nullable_pairs: Vec::new(),
             factory: None,
         }
     }
@@ -114,12 +125,10 @@ impl<'a, const IS_FACTORY: bool> FunctionBuilder<'a, IS_FACTORY> {
             registry.properties.insert(name.to_string(), property);
         }
 
-        if !aliases.is_empty() {
-            for alias in aliases {
-                let previous = registry.aliases.insert(alias, name.to_string());
-                if previous.is_some() {
-                    unreachable!();
-                }
+        for alias in aliases {
+            let previous = registry.aliases.insert(alias, name.to_string());
+            if previous.is_some() {
+                unreachable!();
             }
         }
     }
@@ -136,8 +145,8 @@ impl<'a> ScalarBuilder<'a> {
             name,
             property,
             aliases,
-            mut functions,
-            passthrough_pairs,
+            functions,
+            nullable_pairs,
             ..
         } = self;
 
@@ -147,15 +156,14 @@ impl<'a> ScalarBuilder<'a> {
         );
 
         let first = registry.next_function_id(&name);
-        for function in functions.drain(..) {
+        for function in functions {
             assert_eq!(function.signature.name, name);
             registry.register_function(function);
         }
-        for position in passthrough_pairs {
+        // Ids follow the order of `functions`, and a nullable variant comes right after its base.
+        for (position, nullable) in nullable_pairs {
             let id = first + position;
-            registry.record_nullable_input(&name, id, NullableInput::PassthroughVariant {
-                variant: id + 1,
-            });
+            registry.record_nullable_input(&name, id, nullable.input(id + 1));
         }
 
         Self::register_common(registry, &name, property, aliases);
@@ -216,9 +224,9 @@ pub trait ScalarFunctionCollect {
     fn name(&self) -> &str;
     fn collect(&mut self, fu
```

**File**: `src/query/expression/src/function/function_factory.rs` (modified, +63/-39)
```diff
@@ -13,11 +13,10 @@
 // limitations under the License.
 
 use std::fmt::Debug;
-use std::ops::BitAnd;
 use std::sync::Arc;
 
 use databend_common_column::bitmap::Bitmap;
-use databend_common_column::bitmap::MutableBitmap;
+use smallvec::SmallVec;
 
 use super::EvalContext;
 use super::Function;
@@ -27,6 +26,8 @@ use super::FunctionFactory;
 use super::FunctionFactoryClosure;
 use super::ScalarFunction;
 use super::ScalarFunctionDomain;
+use crate::Column;
+use crate::ColumnBuilder;
 use crate::Domain;
 use crate::FunctionDomain;
 use crate::FunctionSignature;
@@ -119,6 +120,7 @@ impl Function {
                 .all(|ty| !ty.is_nullable_or_null())
         );
 
+        let return_type = signature.return_type.clone();
         let signature = FunctionSignature {
             name: signature.name.clone(),
             args_type: signature
@@ -132,8 +134,8 @@ impl Function {
         Function {
             signature,
             eval: FunctionEval::Scalar {
-                calc_domain: Box::new(PassthroughNullableDomain(calc_domain)),
-                eval: Box::new(PassthroughNullable(eval)),
+                calc_domain: Box::new(PassthroughNullableDomain(calc_domain, return_type.clone())),
+                eval: Box::new(PassthroughNullable(eval, return_type)),
                 derive_stat,
             },
         }
@@ -204,7 +206,7 @@ impl Function {
     }
 }
 
-pub struct PassthroughNullableDomain<T>(pub T);
+pub struct PassthroughNullableDomain<T>(pub T, pub DataType);
 
 impl<T> ScalarFunctionDomain for PassthroughNullableDomain<T>
 where T: ScalarFunctionDomain
@@ -231,7 +233,7 @@ where T: ScalarFunctionDomain
             }
         }
 
-        self.0.domain_eval(ctx, &args_domain).map(|result_domain| {
+        expand_full(self.0.domain_eval(ctx, &args_domain), &self.1).map(|result_domain| {
             let (result_has_null, result_domain) = match result_domain {
                 Domain::Nullable(NullableDomain { has_null, value }) => (has_null, value),
                 domain => (false, Some(Box::new(domain))),
@@ -244,55 +246,77 @@ where T: ScalarFunctionDomain
     }
 }
 
-pub struct PassthroughNullable<T>(pub T);
+/// `Full` as the full domain of `return_type`, so that the nullable variant is NULL only where an
+/// argument is NULL.
+fn expand_full(domain: FunctionDomain<AnyType>, return_type: &DataType) -> FunctionDomain<AnyType> {
+    match domain {
+        FunctionDomain::Full if !return_type.has_generic() => {
+            FunctionDomain::Domain(Domain::full(return_type))
+        }
+        domain => domain,
+    }
+}
+
+/// The nullable variant of the function `T`, whose return type is `DataType`: the call runs for
+/// the rows where no argument is NULL, and the result is NULL where an argument is.
+pub struct PassthroughNullable<T>(pub T, pub DataType);
 
 impl<T> ScalarFunction for PassthroughNullable<T>
 where T: ScalarFunction
 {
     fn eval<'a>(&self, args: &[Value<AnyType>], ctx: &mut EvalContext<'a>) -> Value<AnyType> {
-        type T = NullableType<AnyType>;
-        type Result = AnyType;
-
-        let mut bitmap: Option<MutableBitmap> = None;
-        let mut nonull_args: Vec<Value<Result>> = Vec::with_capacity(args.len());
-
-        let mut len = ctx.num_rows;
+        // The validity of the column arguments, `None` if all arguments are scalars. The bitmap
+        // of the first column is shared, and a second column ANDs into a new one.
+        let mut args_validity: Option<Bitmap> = None;
+        let mut nonull_args: SmallVec<[Value<AnyType>; 4]> = SmallVec::with_capacity(args.len());
         for arg in args {
-            let arg = arg.try_downcast::<T>().unwrap();
             match arg {
-                Value::Scalar(None) => return Value::Scalar(Scalar::Null),
-                Value::Scalar(Some(s)) => {
-                    nonull_args.push(Value::Scalar(s));
+                Value::Scalar(Scalar::Null) => return Value::Scalar(Scalar::Null),
+                Value::Scalar(scalar) => nonull_args.push(Value::Scalar(scalar.clone())),
+                Value::Column(Column::Nullable(column)) => {
+                    nonull_args.push(Value::Column(column.column().clone()));
+                    let validity = column.validity();
+                    args_validity = Some(match args_validity {
+                        Some(merged) => &merged & validity,
+                        None => validity.clone(),
+                    });
                 }
-                Value::Column(v) => {
-                    len = v.len();
-                    let (column, validity) = v.destructure();
-                    nonull_args.push(Value::Column(column));
-                    bitmap = match bitmap {
-                        Some(m) => Some(m.bitand(&validity)),
-                        None => Some(validity.make_mut()),
-                    };
+                Value::Column(column) => {
+                    unreachable!("nullable variant expects nullable columns, got {colu
```

**File**: `src/query/expression/src/function/register.rs` (modified, +78/-741)
```diff
@@ -12,24 +12,50 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-use std::marker::PhantomData;
+//! Shorthands for typed functions of the [`ScalarBuilder`](super::function_builder::ScalarBuilder).
 
 use super::register_vectorize::*;
 use crate::EvalContext;
-use crate::Function;
 use crate::FunctionContext;
 use crate::FunctionDomain;
-use crate::FunctionEval;
 use crate::FunctionRegistry;
-use crate::FunctionSignature;
-use crate::NullableInput;
-use crate::ScalarFunction;
-use crate::ScalarFunctionDomain;
-use crate::property::Domain;
-use crate::types::nullable::NullableDomain;
 use crate::types::*;
 use crate::values::Value;
 
+/// `register_*` of a vectorized kernel `func` of the arguments `$I`, which returns `$Out`, built
+/// with the builder methods `$method`.
+macro_rules! register_vectorized {
+    ($register:ident, [$($I:ident),+], $Out:ty $(, $method:ident)*) => {
+        pub fn $register<$($I: ArgType,)+ O: ArgType, F, G>(
+            &mut self,
+            name: &str,
+            calc_domain: F,
+            func: G,
+        ) where
+            F: Fn(&FunctionContext, $(&$I::Domain),+) -> FunctionDomain<$Out>
+                + 'static
+                + Clone
+                + Copy
+                + Send
+                + Sync,
+            G: Fn($(Value<$I>,)+ &mut EvalContext) -> Value<$Out>
+                + 'static
+                + Clone
+                + Copy
+                + Send
+                + Sync,
+        {
+            self.scalar_builder(name)
+                .function()
+                .typed::<($($I,)+), $Out>()
+                $(.$method())*
+                .calc_domain(calc_domain)
+                .vectorized(func)
+                .register();
+        }
+    };
+}
+
 impl FunctionRegistry {
     pub fn register_1_arg<I1: ArgType, O: ArgType, G>(
         &mut self,
@@ -43,35 +69,13 @@ impl FunctionRegistry {
             + Copy
             + Send
             + Sync,
-    {
-        self.register_1_arg_with_policy::<I1, O, G>(
-            name,
-            calc_domain,
-            PartialEvalPolicy::EvaluateAll,
-            func,
-        );
-    }
-
-    pub fn register_1_arg_with_policy<I1: ArgType, O: ArgType, G>(
-        &mut self,
-        name: &str,
-        calc_domain: fn(&FunctionContext, &I1::Domain) -> FunctionDomain<O>,
-        policy: PartialEvalPolicy,
-        func: G,
-    ) where
-        G: Fn(I1::ScalarRef<'_>, &mut EvalContext) -> O::Scalar
-            + 'static
-            + Clone
-            + Copy
-            + Send
-            + Sync,
     {
         self.scalar_builder(name)
             .function()
             .typed_1_arg::<I1, O>()
             .passthrough_nullable()
             .calc_domain(calc_domain)
-            .each_row_with_policy(policy, func)
+            .each_row(func)
             .register();
     }
 
@@ -87,35 +91,13 @@ impl FunctionRegistry {
             + Copy
             + Send
             + Sync,
-    {
-        self.register_2_arg_with_policy::<I1, I2, O, G>(
-            name,
-            calc_domain,
-            PartialEvalPolicy::EvaluateAll,
-            func,
-        );
-    }
-
-    pub fn register_2_arg_with_policy<I1: ArgType, I2: ArgType, O: ArgType, G>(
-        &mut self,
-        name: &str,
-        calc_domain: fn(&FunctionContext, &I1::Domain, &I2::Domain) -> FunctionDomain<O>,
-        policy: PartialEvalPolicy,
-        func: G,
-    ) where
-        G: Fn(I1::ScalarRef<'_>, I2::ScalarRef<'_>, &mut EvalContext) -> O::Scalar
-            + 'static
-            + Clone
-            + Copy
-            + Send
-            + Sync,
     {
         self.scalar_builder(name)
             .function()
             .typed_2_arg::<I1, I2, O>()
             .passthrough_nullable()
             .calc_domain(calc_domain)
-            .each_row_with_policy(policy, func)
+            .each_row(func)
             .register();
     }
 
@@ -198,337 +180,52 @@ impl FunctionRegistry {
     {
         self.scalar_builder(name)
             .function()
-            .typed_1_arg()
+            .typed_1_arg::<I1, O>()
             .passthrough_nullable()
             .calc_domain(calc_domain)
             .vectorized(func)
             .register();
     }
 
-    pub fn register_passthrough_nullable_2_arg<I1: ArgType, I2: ArgType, O: ArgType, F, G>(
-        &mut self,
-        name: &str,
-        calc_domain: F,
-        func: G,
-    ) where
-        F: Fn(&FunctionContext, &I1::Domain, &I2::Domain) -> FunctionDomain<O>
-            + 'static
-            + Clone
-            + Copy
-            + Send
-            + Sync,
-        G: Fn(Value<I1>, Value<I2>, &mut EvalContext) -> Value<O>
-            + 'static
-            + Clone
-            + Copy
-            + Send
-            + Sync,
-    {
-        let has_nullable = &[I1::data_type(), I2::data_type(), O::data_type()]
-            .iter()
-            .any(|ty| ty.
```

**File**: `src/query/expression/src/function/register_vectorize.rs` (modified, +373/-695)
```diff
@@ -18,6 +18,7 @@ use std::fmt::Display;
 use databend_common_column::bitmap::Bitmap;
 
 use crate::EvalContext;
+use crate::property::Domain;
 use crate::types::array::ArrayColumnBuilder;
 use crate::types::binary::BinaryColumnBuilder;
 use crate::types::string::StringColumnBuilder;
@@ -40,6 +41,97 @@ pub trait VectorizedFn4<I1, I2, I3, I4, O: AccessType> = Fn(Value<I1>, Value<I2>
     + Send
     + Sync;
 
+/// The argument types of a typed scalar function, as a tuple: `()`, `(I1,)`, `(I1, I2)`,
+/// `(I1, I2, I3)` or `(I1, I2, I3, I4)`. The dispatchers of `register_vectorize` and the typed
+/// builders of `function_builder` are written once over it instead of once per arity.
+pub trait TypedArgs: 'static {
+    const ARITY: usize;
+
+    /// The values of the arguments: `(Value<I1>, ...)`.
+    type Values;
+    /// The values of the arguments in one row: `(I1::ScalarRef<'a>, ...)`.
+    type ScalarRefs<'a>;
+    /// The domains of the arguments: `(I1::Domain, ...)`.
+    type Domains;
+
+    fn downcast_values(args: &[Value<AnyType>]) -> Self::Values;
+
+    fn downcast_domains(domains: &[Domain]) -> Self::Domains;
+
+    /// Whether every argument is a scalar, so that a call computes one row for all the rows.
+    fn all_scalars(values: &Self::Values) -> bool;
+
+    /// The values of the arguments in the row `row`, a scalar argument being the same in
+    /// every row.
+    ///
+    /// # Safety
+    ///
+    /// `row` is in bounds of every column argument.
+    unsafe fn index_unchecked(values: &Self::Values, row: usize) -> Self::ScalarRefs<'_>;
+}
+
+/// [`TypedArgs`] whose types are [`ArgType`]s, so that they have their data types.
+pub trait TypedArgTypes: TypedArgs {
+    fn data_types() -> Vec<DataType>;
+}
+
+fn downcast_value<T: AccessType>(index: usize, value: &Value<AnyType>) -> Value<T> {
+    value.try_downcast().unwrap_or_else(|_| match value {
+        Value::Scalar(scalar) => {
+            unreachable!("can't downcast argument {index} from {scalar:?}")
+        }
+        Value::Column(column) => unreachable!(
+            "can't downcast argument {index} from {}",
+            column.data_type()
+        ),
+    })
+}
+
+macro_rules! impl_typed_args {
+    ($($I:ident $index:tt),*) => {
+        #[allow(unused_variables, unused_unsafe, clippy::unused_unit)]
+        impl<$($I: AccessType),*> TypedArgs for ($($I,)*) {
+            const ARITY: usize = 0 $(+ { let _ = $index; 1 })*;
+
+            type Values = ($(Value<$I>,)*);
+            type ScalarRefs<'a> = ($($I::ScalarRef<'a>,)*);
+            type Domains = ($($I::Domain,)*);
+
+            fn downcast_values(args: &[Value<AnyType>]) -> Self::Values {
+                debug_assert_eq!(args.len(), Self::ARITY, "wrong number of arguments");
+                ($(downcast_value::<$I>($index, &args[$index]),)*)
+            }
+
+            fn downcast_domains(domains: &[Domain]) -> Self::Domains {
+                debug_assert_eq!(domains.len(), Self::ARITY, "wrong number of argument domains");
+                ($($I::try_downcast_domain(&domains[$index]).unwrap(),)*)
+            }
+
+            #[inline(always)]
+            fn all_scalars(values: &Self::Values) -> bool {
+                true $(&& values.$index.as_scalar().is_some())*
+            }
+
+            #[inline(always)]
+            unsafe fn index_unchecked(values: &Self::Values, row: usize) -> Self::ScalarRefs<'_> {
+                unsafe { ($(values.$index.index_unchecked(row),)*) }
+            }
+        }
+
+        impl<$($I: ArgType),*> TypedArgTypes for ($($I,)*) {
+            fn data_types() -> Vec<DataType> {
+                vec![$($I::data_type()),*]
+            }
+        }
+    };
+}
+
+impl_typed_args!();
+impl_typed_args!(I1 0);
+impl_typed_args!(I1 0, I2 1);
+impl_typed_args!(I1 0, I2 1, I3 2);
+impl_typed_args!(I1 0, I2 1, I3 2, I4 3);
+
 #[derive(Debug, Clone, Copy, Default, PartialEq, Eq)]
 pub enum PartialEvalPolicy {
     /// Evaluate every row regardless of `EvalContext::validity`.
@@ -211,260 +303,56 @@ pub fn vectorize_2_arg_with_policy<I1: AccessType, I2: AccessType, O: ReturnType
     }
 }
 
-pub fn vectorize_3_arg<I1: AccessType, I2: AccessType, I3: AccessType, O: ReturnType>(
-    func: impl Fn(
-        I1::ScalarRef<'_>,
-        I2::ScalarRef<'_>,
-        I3::ScalarRef<'_>,
-        &mut EvalContext,
-    ) -> O::Scalar
-    + Copy
-    + Send
-    + Sync,
-) -> impl VectorizedFn3<I1, I2, I3, O> {
-    move |arg1, arg2, arg3, ctx| {
-        let generics = ctx.generics;
-
-        let input_all_scalars =
-            arg1.as_scalar().is_some() && arg2.as_scalar().is_some() && arg3.as_scalar().is_some();
-        let process_rows = if input_all_scalars { 1 } else { ctx.num_rows };
-
-        let iter = (0..process_rows).map(|index| {
-            let arg1 = unsafe { arg1.index_unchecked(index) };
-            let arg2 = unsafe { arg2.index_unchecked(index) };
-            let arg3 = unsafe { arg3.index_unchecked(index) };
-      
```

**File**: `src/query/expression/src/property.rs` (modified, +6/-3)
```diff
@@ -162,12 +162,15 @@ pub enum FunctionDomain<T: AccessType> {
     /// A call counts it as `MayThrow`: a row that fails is an error, so the call has no domain.
     /// The domain is used by a cast step under `TRY_CAST`, and by `error_to_null`, where a failed
     /// row is NULL. Only the number casts and `to_date(String)` return it. Other functions that
-    /// compute a domain but may fail still return `MayThrow`, e.g. the decimal casts, and the
-    /// nullable variants of `register_passthrough_nullable_2_arg` and wider lose it through
-    /// `normalize`; neither is changed for now.
+    /// compute a domain but may fail still return `MayThrow`, e.g. the decimal casts; this is
+    /// not changed for now.
     MayThrowDomain(T::Domain),
     /// The function must not return error, and the return value can be
     /// any valid value the type can represent.
+    ///
+    /// The nullable variant of the function is then NULL only where an argument is, so that
+    /// `f(x) IS NULL` may fold to FALSE without evaluating `f`. A function that may fail returns
+    /// `MayThrow` instead.
     Full,
     /// The function must not return error, and have further information
     /// about the range of the output value.
```

**File**: `src/query/expression/tests/it/nullable_input.rs` (modified, +338/-0)
```diff
@@ -14,7 +14,11 @@
 
 use std::sync::Arc;
 
+use databend_common_expression::Domain;
+use databend_common_expression::EvalContext;
+use databend_common_expression::FromData;
 use databend_common_expression::Function;
+use databend_common_expression::FunctionContext;
 use databend_common_expression::FunctionDomain;
 use databend_common_expression::FunctionEval;
 use databend_common_expression::FunctionFactory;
@@ -26,12 +30,18 @@ use databend_common_expression::Scalar;
 use databend_common_expression::Value;
 use databend_common_expression::domain_evaluator;
 use databend_common_expression::scalar_evaluator;
+use databend_common_expression::types::AnyType;
 use databend_common_expression::types::BooleanType;
 use databend_common_expression::types::DataType;
 use databend_common_expression::types::Int32Type;
+use databend_common_expression::types::Int64Type;
 use databend_common_expression::types::NullableType;
 use databend_common_expression::types::NumberDataType;
+use databend_common_expression::types::NumberDomain;
+use databend_common_expression::types::SimpleDomain;
 use databend_common_expression::types::StringType;
+use databend_common_expression::types::nullable::NullableDomain;
+use databend_common_expression::vectorize_2_arg;
 
 fn builtin(name: &str, id: usize) -> FunctionID {
     FunctionID::Builtin {
@@ -234,3 +244,331 @@ fn nullable_variant_needs_the_arguments_of_its_overload() {
         },
     );
 }
+
+fn overload(registry: &FunctionRegistry, name: &str, id: usize) -> Arc<Function> {
+    registry.get(&builtin(name, id)).unwrap()
+}
+
+fn int64_domain(min: i64, max: i64) -> Domain {
+    Domain::Number(NumberDomain::Int64(SimpleDomain { min, max }))
+}
+
+fn nullable_domain(has_null: bool, value: Domain) -> Domain {
+    Domain::Nullable(NullableDomain {
+        has_null,
+        value: Some(Box::new(value)),
+    })
+}
+
+fn domain_eval(function: &Function, domains: &[Domain]) -> FunctionDomain<AnyType> {
+    let (calc_domain, _, _) = function.eval.as_scalar().unwrap();
+    calc_domain.domain_eval(&FunctionContext::default(), domains)
+}
+
+fn eval(function: &Function, args: &[Value<AnyType>], num_rows: usize) -> Value<AnyType> {
+    let func_ctx = FunctionContext::default();
+    let mut ctx = EvalContext {
+        generics: &[],
+        num_rows,
+        func_ctx: &func_ctx,
+        validity: None,
+        errors: None,
+        suppress_error: false,
+        strict_eval: false,
+    };
+    let (_, _, eval) = function.eval.as_scalar().unwrap();
+    let output = eval.eval(args, &mut ctx);
+    assert_eq!(ctx.errors, None);
+    output
+}
+
+fn rows(value: Value<AnyType>) -> Vec<Scalar> {
+    let column = value.into_column().unwrap();
+    (0..column.len())
+        .map(|row| column.index(row).unwrap().to_owned())
+        .collect()
+}
+
+fn int64_rows(rows: &[Option<i64>]) -> Vec<Scalar> {
+    rows.iter()
+        .map(|row| row.map_or(Scalar::Null, Scalar::from))
+        .collect()
+}
+
+/// The domain that a function of `register_domain_functions` returns for the domain of its first
+/// argument.
+trait ResultDomain {
+    fn domain(arg: SimpleDomain<i64>) -> FunctionDomain<Int64Type>;
+}
+
+struct Full;
+struct MayThrow;
+struct OfArg;
+
+impl ResultDomain for Full {
+    fn domain(_: SimpleDomain<i64>) -> FunctionDomain<Int64Type> {
+        FunctionDomain::Full
+    }
+}
+
+impl ResultDomain for MayThrow {
+    fn domain(arg: SimpleDomain<i64>) -> FunctionDomain<Int64Type> {
+        FunctionDomain::MayThrowDomain(arg)
+    }
+}
+
+impl ResultDomain for OfArg {
+    fn domain(arg: SimpleDomain<i64>) -> FunctionDomain<Int64Type> {
+        FunctionDomain::Domain(arg)
+    }
+}
+
+/// Registers, for each way to register a function with its nullable variant, a function whose
+/// domain is `D`.
+fn register_domain_functions<D: ResultDomain>(registry: &mut FunctionRegistry) {
+    registry
+        .scalar_builder("builder2")
+        .function()
+        .typed_2_arg::<Int64Type, Int64Type, Int64Type>()
+        .passthrough_nullable()
+        .calc_domain(|_, lhs, _| D::domain(*lhs))
+        .each_row(|a, _, _| a)
+        .register();
+    registry.register_1_arg::<Int64Type, Int64Type, _>(
+        "register1",
+        |_, value| D::domain(*value),
+        |a, _| a,
+    );
+    registry.register_2_arg::<Int64Type, Int64Type, Int64Type, _>(
+        "register2",
+        |_, lhs, _| D::domain(*lhs),
+        |a, _, _| a,
+    );
+    registry.register_passthrough_nullable_1_arg::<Int64Type, Int64Type, _>(
+        "passthrough1",
+        |_, value| D::domain(*value),
+        |a, _| a,
+    );
+    registry.register_passthrough_nullable_2_arg::<Int64Type, Int64Type, Int64Type, _, _>(
+        "passthrough2",
+        |_, lhs, _| D::domain(*lhs),
+        |a, _, _| a,
+    );
+    registry.register_3_arg::<Int64Type, Int64Type, Int64Type, Int64Type, _, _>(
+        "register3",
+        |_, lhs, _, _| D::domain(*lhs),
+        |a, _, _, _| a,
+    );
+    regis
```

---

### Incident Patch 3: `05c123a2` (2026-12-09)
**Commit Message**: fix(query): keep aggregate group keys consistent across hashing and row storage (#21373)

* fix(query): read aggregate group keys the way they are written

The aggregate hash table sizes, writes, compares, hashes and reads a group
key through separate dispatches, and two of them disagreed with the rest:

- visit_row_type, behind copy, row match and flush, sent AggregateState to
  the serialized fallback, while rowformat_size and the writer use its
  state type. A fixed size state type was read back as a length and an
  address. It now dispatches on the physical type.
- match_const_column had no arm for a nullable EmptyArray or EmptyMap
  constant, which stores only its validity, and read the following keys as
  a serialized value. combine_group_hash_const_nonnull wrote no hash for
  it, so a constant block hashed unlike a full one. It is now compared by
  its validity alone and hashed like its column.

Add a property test of the group keys of the table over generated key
types and block shapes (full, constant, encoded), batches and combines,
and sqllogictests for nullable [] and {} constant keys.

* refactor(query): decide the row format of every group key type in one place

visit_

**File**: `src/query/expression/src/aggregate/group_hash.rs` (modified, +34/-3)
```diff
@@ -212,14 +212,37 @@ fn combine_group_hash_const<const IS_FIRST: bool>(
                 combine_group_hash_const_nonnull::<IS_FIRST>(scalar, values);
             }
         }
-        _ => combine_group_hash_const_nonnull::<IS_FIRST>(scalar, values),
+        DataType::Boolean
+        | DataType::Binary
+        | DataType::String
+        | DataType::Number(_)
+        | DataType::Decimal(_)
+        | DataType::Timestamp
+        | DataType::TimestampTz
+        | DataType::TimestampNtz
+        | DataType::Date
+        | DataType::Interval
+        | DataType::Array(_)
+        | DataType::Map(_)
+        | DataType::Bitmap
+        | DataType::Tuple(_)
+        | DataType::Variant
+        | DataType::Geometry
+        | DataType::Geography
+        | DataType::Vector(_)
+        | DataType::Opaque(_)
+        | DataType::AggregateState(_) => {
+            combine_group_hash_const_nonnull::<IS_FIRST>(scalar, values)
+        }
+        DataType::Generic(_) | DataType::StageLocation => unreachable!(),
     }
 }
 
 fn combine_group_hash_const_nonnull<const IS_FIRST: bool>(scalar: &Scalar, values: &mut [u64]) {
     let hash = match scalar {
         Scalar::Null => unreachable!(),
-        Scalar::EmptyArray | Scalar::EmptyMap => return,
+        // A nullable singleton constant must hash like its column, see `HashVisitor::visit_column`.
+        Scalar::EmptyArray | Scalar::EmptyMap => NULL_HASH_VAL,
         Scalar::Number(v) => with_number_type!(|NUM_TYPE| match v {
             NumberScalar::NUM_TYPE(value) => value.agg_hash(),
         }),
@@ -240,7 +263,15 @@ fn combine_group_hash_const_nonnull<const IS_FIRST: bool>(scalar: &Scalar, value
         Scalar::String(value) => value.as_bytes().agg_hash(),
         Scalar::Binary(value) | Scalar::Variant(value) => value.agg_hash(),
         Scalar::Geography(value) => value.0.agg_hash(),
-        _ => scalar.as_ref().agg_hash(),
+        Scalar::TimestampTz(_)
+        | Scalar::Interval(_)
+        | Scalar::Array(_)
+        | Scalar::Map(_)
+        | Scalar::Bitmap(_)
+        | Scalar::Tuple(_)
+        | Scalar::Geometry(_)
+        | Scalar::Vector(_)
+        | Scalar::Opaque(_) => scalar.as_ref().agg_hash(),
     };
     apply_const_hash::<IS_FIRST>(values, hash);
 }
```

**File**: `src/query/expression/src/aggregate/payload_row.rs` (modified, +127/-43)
```diff
@@ -46,48 +46,26 @@ use crate::types::NumberColumn;
 use crate::types::NumberDataType;
 use crate::types::NumberScalar;
 use crate::types::NumberType;
+use crate::types::OpaqueColumn;
+use crate::types::OpaqueType;
 use crate::types::StringType;
 use crate::types::TimestampNtzType;
 use crate::types::TimestampType;
+use crate::types::TimestampTzType;
 use crate::types::decimal::Decimal;
 use crate::types::decimal::DecimalColumn;
 use crate::types::i256;
+use crate::types::opaque::OpaqueScalar;
 use crate::utils::bitmap::is_hybrid_encoding;
 use crate::with_decimal_mapped_type;
 use crate::with_number_mapped_type;
+use crate::with_opaque_mapped_type;
+use crate::with_opaque_size;
+use crate::with_opaque_type;
 
+/// The bytes the group values of the type take in a row, besides their validity.
 pub(super) fn rowformat_size(data_type: &DataType) -> usize {
-    match data_type {
-        DataType::Null | DataType::EmptyArray | DataType::EmptyMap => 0,
-        DataType::Boolean => 1,
-        DataType::Number(n) => n.bit_width() as usize / 8,
-        DataType::Decimal(size) => {
-            if size.can_carried_by_64() {
-                8
-            } else if size.can_carried_by_128() {
-                16
-            } else {
-                32
-            }
-        }
-        DataType::Timestamp => 8,
-        DataType::TimestampTz => 16,
-        DataType::TimestampNtz => 8,
-        DataType::Date => 4,
-        DataType::Interval => 16,
-        // use address instead
-        DataType::Binary
-        | DataType::String
-        | DataType::Bitmap
-        | DataType::Variant
-        | DataType::Geometry
-        | DataType::Geography => 4 + 8, // u32 len + address
-        DataType::Nullable(x) => rowformat_size(x),
-        DataType::Array(_) | DataType::Map(_) | DataType::Tuple(_) | DataType::Vector(_) => 4 + 8,
-        DataType::Generic(_) | DataType::StageLocation => unreachable!(),
-        DataType::Opaque(size) => size * 8,
-        DataType::AggregateState(state) => rowformat_size(state.physical_type()),
-    }
+    visit_row_type(&data_type.remove_nullable(), RowSize)
 }
 
 /// Runs `$body` with `$T` the value type of a frame of reference / dictionary encodable
@@ -281,6 +259,13 @@ pub(super) unsafe fn serialize_column_to_rowformat(
                 }
             }
         }
+        Column::TimestampTz(buffer) => {
+            for row in select_vector {
+                unsafe {
+                    address[*row].write(offset, &buffer[*row]);
+                }
+            }
+        }
         Column::Interval(buffer) => {
             for row in select_vector {
                 unsafe {
@@ -299,8 +284,11 @@ pub(super) unsafe fn serialize_column_to_rowformat(
             )
         },
 
-        // for complex column
-        other => {
+        other @ (Column::Array(_)
+        | Column::Map(_)
+        | Column::Tuple(_)
+        | Column::Vector(_)
+        | Column::Geography(_)) => {
             for row in select_vector {
                 let s = unsafe { other.index_unchecked(row.to_usize()) }.to_owned();
                 scratch.clear();
@@ -312,6 +300,16 @@ pub(super) unsafe fn serialize_column_to_rowformat(
                 }
             }
         }
+        Column::Opaque(column) => with_opaque_mapped_type!(|T| match column {
+            OpaqueColumn::T(buffer) => unsafe {
+                serialize_fixed_size_column_to_rowformat::<OpaqueType<T>>(
+                    buffer,
+                    select_vector,
+                    address,
+                    offset,
+                );
+            },
+        }),
     }
 }
 
@@ -381,6 +379,11 @@ pub(super) unsafe fn serialize_const_column_to_rowformat(
                     address[*row].write(offset, value);
                 }
             }
+            Scalar::TimestampTz(value) => {
+                for row in select_vector {
+                    address[*row].write(offset, value);
+                }
+            }
             Scalar::Interval(value) => {
                 for row in select_vector {
                     address[*row].write(offset, value);
@@ -402,14 +405,25 @@ pub(super) unsafe fn serialize_const_column_to_rowformat(
                     address[*row].write_bytes(offset, data);
                 }
             }
-            other => {
+            other @ (Scalar::Array(_)
+            | Scalar::Map(_)
+            | Scalar::Tuple(_)
+            | Scalar::Vector(_)
+            | Scalar::Geography(_)) => {
                 scratch.clear();
                 bincode_serialize_into_buf(scratch, other).unwrap();
                 let data = arena.alloc_slice_copy(scratch);
                 for row in select_vector {
                     address[*row].write_bytes(offset, data);
                 }
             }
+            Scalar::Opaque(scalar) => with_opaque_type!(|T| match scalar {
+                OpaqueScalar::T(value) => {
+                    for row in select_vector {
+                
```

**File**: `src/query/expression/src/values.rs` (modified, +4/-0)
```diff
@@ -552,6 +552,10 @@ impl Scalar {
             DataType::Geometry => Scalar::Geometry(vec![]),
             DataType::Geography => Scalar::Geography(Geography::default()),
             DataType::Vector(ty) => Scalar::Vector(ty.default_value()),
+            DataType::Opaque(size) => with_opaque_size!(|N| match *size {
+                N => OpaqueType::<N>::upcast_scalar_with_type([0; N], ty),
+                _ => unreachable!("Unsupported Opaque size: {size}"),
+            }),
             DataType::AggregateState(state) => Scalar::default_value(state.physical_type()),
             _ => unimplemented!(),
         }
```

**File**: `src/query/expression/tests/it/aggregate_group_keys.rs` (added, +456/-0)
```diff
@@ -0,0 +1,456 @@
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
+//! The group keys of an `AggregateHashTable`, whatever their types and the shape of the blocks
+//! that bring them: the table holds one group per distinct key, gives back the keys it was
+//! given, and does not depend on how the keys are represented, batched or combined.
+
+#![allow(clippy::arc_with_non_send_sync)]
+
+use std::sync::Arc;
+
+use bumpalo::Bump;
+use databend_common_expression::AggregateHashTable;
+use databend_common_expression::BlockEntry;
+use databend_common_expression::Column;
+use databend_common_expression::ColumnBuilder;
+use databend_common_expression::DataBlock;
+use databend_common_expression::FromData;
+use databend_common_expression::HashTableConfig;
+use databend_common_expression::PayloadFlushState;
+use databend_common_expression::ProbeState;
+use databend_common_expression::ProjectedBlock;
+use databend_common_expression::RandomOptions;
+use databend_common_expression::Scalar;
+use databend_common_expression::types::ALL_NUMERICS_TYPES;
+use databend_common_expression::types::AggregateStateDataType;
+use databend_common_expression::types::ArgType;
+use databend_common_expression::types::BinaryType;
+use databend_common_expression::types::DataType;
+use databend_common_expression::types::DecimalSize;
+use databend_common_expression::types::DictColumn;
+use databend_common_expression::types::EncodedColumn;
+use databend_common_expression::types::ForColumn;
+use databend_common_expression::types::OpaqueType;
+use databend_common_expression::types::StringType;
+use databend_common_expression::types::UInt64Type;
+use databend_common_expression::types::VariantType;
+use databend_common_expression::types::VectorDataType;
+use databend_common_expression::with_opaque_size;
+use proptest::prelude::*;
+use proptest::test_runner::TestCaseResult;
+
+const MAX_KEYS: usize = 4;
+const MAX_POOL: usize = 4;
+const MAX_BATCHES: usize = 4;
+const MAX_BATCH_ROWS: usize = 40;
+
+/// How a key column of a batch is given to the table.
+#[derive(Debug, Clone, Copy)]
+enum Shape {
+    Full,
+    /// The first value of the batch, for all its rows.
+    Const,
+    /// Dictionary encoded when supported, full otherwise.
+    Dict,
+}
+
+#[derive(Debug, Clone)]
+struct Batch {
+    /// The value of each key column, by row, as an index into the pool of the column.
+    picks: Vec<Vec<usize>>,
+    shapes: Vec<Shape>,
+}
+
+#[derive(Debug, Clone)]
+struct Case {
+    types: Vec<DataType>,
+    seed: u64,
+    pool_size: usize,
+    batches: Vec<Batch>,
+}
+
+fn leaf_types() -> Vec<DataType> {
+    let mut types = vec![
+        DataType::Null,
+        DataType::EmptyArray,
+        DataType::EmptyMap,
+        DataType::Boolean,
+        DataType::String,
+        DataType::Binary,
+        DataType::Bitmap,
+        DataType::Variant,
+        DataType::Geometry,
+        DataType::Geography,
+        DataType::Timestamp,
+        DataType::TimestampNtz,
+        DataType::TimestampTz,
+        DataType::Date,
+        DataType::Interval,
+        DataType::Vector(VectorDataType::Int8(2)),
+        DataType::Vector(VectorDataType::Float32(3)),
+    ];
+    types.extend(ALL_NUMERICS_TYPES.iter().copied().map(DataType::Number));
+    types.extend(
+        [(10, 2), (30, 3), (60, 4)]
+            .into_iter()
+            .map(|(p, s)| DataType::Decimal(DecimalSize::new_unchecked(p, s))),
+    );
+    types.extend((1..=6).map(DataType::Opaque));
+    types
+}
+
+/// A state stored as the type.
+fn aggregate_state(state_type: DataType) -> DataType {
+    DataType::AggregateState(Box::new(AggregateStateDataType {
+        function_name: "sum".to_string(),
+        params: vec![],
+        argument_types: vec![],
+        state_type: Box::new(state_type),
+        state_version: 0,
+    }))
+}
+
+fn key_type() -> impl Strategy<Value = DataType> {
+    let data_type = prop::sample::select(leaf_types()).prop_recursive(2, 6, 2, |inner| {
+        prop_oneof![
+            inner.clone().prop_map(|ty| ty.wrap_nullable()),
+            inner.clone().prop_map(|ty| DataType::Array(Box::new(ty))),
+            prop::collection::vec(inner, 1..=2).prop_map(DataType::Tuple),
+        ]
+    });
+    // A state is a column of its own, not a field of another value. Its state type is not
+    // nullable, and not `Null`, the server never makes such states.
+    (data_type, any::<bool>(), any::<bool>()).prop_ma
```

**File**: `src/query/expression/tests/it/main.rs` (modified, +1/-0)
```diff
@@ -24,6 +24,7 @@ use databend_common_expression::types::NumberDataType;
 extern crate core;
 
 mod aggregate;
+mod aggregate_group_keys;
 mod arrow;
 mod block;
 mod block_thresholds;
```

**File**: `src/query/functions/tests/it/scalars/control.rs` (modified, +1/-2)
```diff
@@ -181,8 +181,7 @@ fn test_if_with_opaque_result() {
     use databend_common_expression::type_check::check_function;
     use databend_common_functions::BUILTIN_FUNCTIONS;
 
-    // `Scalar::default_value` has no `Opaque` value: a branch that no enabled
-    // row reaches, and the inner value of a NULL branch, must not need one.
+    // Exercise both column branches and a typed NULL branch with Opaque results.
     let column_ref = |id: usize, data_type: &DataType| {
         Expr::ColumnRef(ColumnRef {
             span: None,
```

**File**: `tests/sqllogictests/suites/query/aggregate_singleton_keys.test` (modified, +12/-0)
```diff
@@ -70,6 +70,18 @@ NULL 1 2
 NULL 2 2
 NULL 3 1
 
+# A nullable [] or {} key stores only its validity. A constant one must hash like a column
+# of it, and comparing it must not read the keys after it as its value.
+query I
+SELECT count(*) FROM (SELECT [] AS k, id, id::UINT64 AS b FROM singleton_keys_src UNION SELECT NULL, 1, 1)
+----
+4
+
+query I
+SELECT count(*) FROM (SELECT {} AS k, id, id::UINT64 AS b FROM singleton_keys_src UNION SELECT NULL, 1, 1)
+----
+4
+
 statement ok
 SET max_threads = 4
 
```

#### Recent Merged Pull Requests:
- **PR #21397** (closed): fix(query): prevent sync pipeline chains from starving async tasks and remote merge exchange (@bohutang)
- **PR #21394** (2026-12-09): feat(query): resolve settings as query > session > config > global (@zhang2014)
- **PR #21391** (2026-12-09): fix(query): bind executed subqueries in the view's namespace (@KKould)
- **PR #21389** (2026-12-09): fix(query): harden task_history() query construction (@KKould)
- **PR #21387** (2026-12-09): fix(storage): use the condition cache only for standard tables (@KKould)
- **PR #21385** (2026-12-09): fix(storage): include the schema in disk cache keys (@b41sh)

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

## X. query): check row counts and row ids in row fetch and parquet reads

**RULE**:
When implementing operations in `AGENTS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4b0ec6aa`: query): check row counts and row ids in row fetch and parquet reads. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `AGENTS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Cover behavior that SQL can reach with sqllogictests (`tests/sqllogictests/suites/`), not unit tests. Do not add unit tests that create tables, commit snapshots, or run whole SQL statements to check what a logic test can check. Write a unit test only when it checks one unit in isolation, such as a function, a decoder, or a state that SQL cannot produce (for example corrupted metadata).
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4b0ec6aa` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
