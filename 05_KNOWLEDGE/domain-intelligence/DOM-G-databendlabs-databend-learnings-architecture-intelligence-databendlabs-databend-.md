# Domain G — Architecture Intelligence: Architecture Intelligence: databendlabs-databend-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs-databend-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T22:15:31.820Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-databendlabs-databend-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs-databend-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T22:15:31.820Z`  
> **Learning ID**: `LEARN-EVO-databendlabs-databend-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from databendlabs-databend-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/databendlabs-databend-learnings.md`  
> **Source**: github ([https://github.com/databendlabs/databend](https://github.com/databendlabs/databend))  
> **Source Version**: `c1bf22f3`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T22:15:25.663Z  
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
> **Harvest Timestamp**: 2026-12-15T22:15:25.550Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `databendlabs/databend`
- **Description**: Data Agent Ready Warehouse : One for  Analytics, Search, AI, Python Sandbox.  — rebuilt from scratch. Unified architecture on your S3.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9530 stars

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
- **Issue #21477** (2026-12-15): **chore(ast): bump databend-common-ast to 0.3.0 and support stable Rust**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  BendSQL uses the published AST for client-side parameter binding and ORM table names. The latest crates.io release (0.2.5) predates both `TIMESTAMP_NTZ` (#21221) and escaped backticks in identifiers (#20445). For example, `SELECT CAST(? AS TIMESTAMP_NTZ)` can leave the placeholder unsubstituted even though the server accepts the type (databendlabs/bendsql#859). This prepares the existing parser for release without changing SQL grammar or enabling NTZ on the server.  - **Why 0.3.0:** This is a verified source break for BendSQL, not just a change in AST shape. `all_reserved_keywords()` now returns `impl Iterator<Item = String>` instead of `Vec<String>`. Building BendSQL against this AST failed at `keywords.push("GENDATA".to_string())` (E0599). Using `.chain(std::iter::once(...))` fixed the CLI build. `TableRef.branch` was also removed (#20992), though BendSQL does not use it. A 0.2.x release could break existing builds on a routine Cargo update; 0.3 makes migration explicit. - **Why publish a second crate:** The new visitor API (#19724) derives `Walk` and `WalkMut` through a private path-only dependency. Cargo cannot package the AST that way. Keep the local path for development, add a registry version and make the macro crate publishable. Release `databend-common-ast-visit-derive` 0.1.0 **before** `databend-common-ast` 0.3.0. - **Why one stable visitor API:** We first i

- **Issue #21476** (2026-12-15): **feat(query): width-aware CBO costing, unified MERGE source RowFetch, and in-place HLL fix**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  All 3 changes are default-on with **zero new settings**:  1. **Width-aware CBO join & exchange costing** (`max(1.0, projected_bytes / 512 B)` via column `in_memory_size` and constructor-based estimation for synthesized `VARIANT` views, cached per `Group`):    ```sql    SELECT f.id, k.tag, f.payload              -- wide_feed:   400K rows × 5 KB VARIANT (~2.0 GB)    FROM wide_feed f JOIN narrow_keys k        -- narrow_keys: 1.2M rows × 20 B (~24 MB)      ON f.id = k.id;    ```    - `main`: `400K < 1.2M` → builds `HashJoin` on `wide_feed` (`~2.0 GB`, Broadcast)    - `PR`: `400K × (5 KB / 512 B) = 4.0M > 1.2M` → builds on `narrow_keys` (`~24 MB`, `~80×` smaller; `<= 512 B` rows and constructed-`VARIANT` views stay unpenalized; broadcast OOM guard retains conservative complex-type floor)  2. **Unified `MERGE INTO` source-side `RowFetch` (CoW & `MutationInPlace`)**:    ```sql    -- target_wide: 2.28M rows × 122 cols; src_wide: 1.52M rows × 122 cols    -- 85% matched rows fail s.ver > t.ver; 10% update + 5% insert    MERGE INTO target_wide t USING src_wide s ON t.id = s.id    WHEN MATCHED AND s.ver > t.ver THEN UPDATE SET ...    WHEN NOT MATCHED THEN INSERT ...;    ```    - `main`: scans `6.96 GiB` of all 122 source columns into `HashJoin` Build & `Exchange` → `21.3 GiB` 3-node peak RSS, `1.17 GiB` disk spill, `35.75s` (both `enable_mutation_in_place_update = 0` and `= 1`)  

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

### Incident Patch 1: `80abfa6b` (2026-12-15)
**Commit Message**: fix(storage): stop a disk cache reset from failing on a leftover deleted at the same time (#21449)

* fix(storage): let a disk cache reset race the deletion of an earlier reset

A reset first removes the layout set aside by an earlier one. The
background deletion of an earlier disk cache over the same directory
can remove it between the check and the removal, which failed the
reset with NotFound.

* test(storage): give enqueue_with the time to find room on a loaded host

The entry that waits for room had 30 ms in all, 10 of them spent before
the gate opens, to see the entry ahead of it written; on a loaded CI
runner that ran out and the enqueue returned false.

**File**: `src/query/storages/common/cache/src/disk/disk_cache.rs` (modified, +10/-5)
```diff
@@ -708,11 +708,16 @@ fn delete_in_background(pool: Arc<DiskPool>, victims: Vec<String>) {
 fn set_aside_layout(tenant_root: &Path) -> Result<()> {
     let layout = tenant_root.join(LAYOUT_DIR);
     let aside = tenant_root.join(format!("{LAYOUT_DIR}.reset"));
-    if aside.exists() {
-        // Left by a reset that did not get to delete it.
-        fs::remove_dir_all(&aside).map_err(|e| {
-            ErrorCode::StorageOther(format!("failed to remove disk cache {aside:?}: {e}"))
-        })?;
+    // Left by a reset that did not get to delete it. The background deletion of an earlier
+    // cache over the same directory may be removing it at the same time.
+    match fs::remove_dir_all(&aside) {
+        Ok(()) => {}
+        Err(e) if e.kind() == std::io::ErrorKind::NotFound => {}
+        Err(e) => {
+            return Err(ErrorCode::StorageOther(format!(
+                "failed to remove disk cache {aside:?}: {e}"
+            )));
+        }
     }
     match fs::rename(&layout, &aside) {
         Ok(()) => Ok(()),
```

**File**: `src/query/storages/common/cache/tests/it/disk/disk_writer.rs` (modified, +2/-1)
```diff
@@ -812,7 +812,8 @@ async fn test_enqueue_with_makes_the_bytes_once_there_is_room() {
         dir.path().to_path_buf(),
         WriterOptions {
             over_watermark: made_gate,
-            ..options(1, 100, Duration::from_millis(30))
+            // Long enough for "c" to get room once "a" is written, on a loaded host too.
+            ..options(1, 100, Duration::from_millis(500))
         },
     ));
     let made = Arc::new(AtomicUsize::new(0));
```

---

### Incident Patch 2: `6111508d` (2026-12-15)
**Commit Message**: fix(storage): validate bloom filter header when decoding (#21466)

* fix(storage): validate bloom filter header when decoding

BloomFilter::from_bytes used the hash count, size and word count read from
the index file as is. Reject a hash count outside what the writer produces,
a size beyond the bitmap, and a word count beyond the data, so a corrupted
index file is skipped by pruning instead of being used.

* fix(storage): bound bloom filter hash count by bitmap bits

Filters written before #20410 used `ceil(size / items * ln2)` hashes with
`size` in bytes, so a 1 MiB ngram filter over fewer than 677 distinct ngrams
has more than 1074 hashes. Bound the hash count by `8 * size` instead of by
the current writer's maximum, so those filters still decode while the `find`
loop stays linear in the bytes already read.

* chore(storage): drop comments on bloom filter hash count bound

**File**: `src/query/storages/common/index/src/filters/bloom_filter.rs` (modified, +66/-1)
```diff
@@ -154,8 +154,32 @@ impl Filter for BloomFilter {
         let hashes = read_u64(buf, &mut offset)?;
         let seed = read_u64(buf, &mut offset)?;
         let words = read_u64(buf, &mut offset)?;
-        let filter_len = read_u64(buf, &mut offset)? as usize;
+        let filter_len = read_u64(buf, &mut offset)?;
+
+        // The bytes come from an index file, which may be corrupted. `find` loops `hashes` times
+        // and indexes the bitmap by positions below `8 * size`, so bound both before using them.
+        let max_filter_len = ((buf.len() - offset) / std::mem::size_of::<UnderType>()) as u64;
+        if filter_len > max_filter_len {
+            return Err(BloomCodecError {
+                msg: format!(
+                    "bloom filter has {filter_len} words, but only {max_filter_len} words of data"
+                ),
+            });
+        }
+        let max_size = filter_len * std::mem::size_of::<UnderType>() as u64;
+        if size == 0 || size > max_size {
+            return Err(BloomCodecError {
+                msg: format!("bloom filter size {size} is not in [1, {max_size}]"),
+            });
+        }
+        let max_hashes = 8 * size;
+        if !(1..=max_hashes).contains(&hashes) {
+            return Err(BloomCodecError {
+                msg: format!("bloom filter hash count {hashes} is not in [1, {max_hashes}]"),
+            });
+        }
 
+        let filter_len = filter_len as usize;
         let mut filter = Vec::with_capacity(filter_len);
         for _ in 0..filter_len {
             filter.push(read_u64(buf, &mut offset)?);
@@ -385,6 +409,47 @@ mod tests {
         assert!(digests.iter().all(|digest| decoded.find(*digest)));
     }
 
+    #[test]
+    fn test_decode_legacy_filter_with_many_hashes() {
+        let mut legacy_filter = BloomFilter::with_params(1 << 20, 726818, 7);
+        legacy_filter.add(11);
+
+        let bytes = legacy_filter.to_bytes().unwrap();
+        let (decoded, consumed) = BloomFilter::from_bytes(&bytes).unwrap();
+
+        assert_eq!(consumed, bytes.len());
+        assert_eq!(decoded, legacy_filter);
+        assert!(decoded.find(11));
+    }
+
+    fn encode(size: u64, hashes: u64, filter_len: u64, words: &[u64]) -> Vec<u8> {
+        let mut bytes = Vec::new();
+        for value in [size, hashes, 7, words.len() as u64, filter_len] {
+            bytes.extend(value.to_le_bytes());
+        }
+        for word in words {
+            bytes.extend(word.to_le_bytes());
+        }
+        bytes
+    }
+
+    #[test]
+    fn test_decode_rejects_corrupted_header() {
+        let words = [u64::MAX; 2];
+        assert!(BloomFilter::from_bytes(&encode(16, 8 * 16, 2, &words)).is_ok());
+
+        // An unbounded hash count makes `find` loop over an all-ones bitmap without end.
+        for hashes in [0, 8 * 16 + 1, u64::MAX] {
+            assert!(BloomFilter::from_bytes(&encode(16, hashes, 2, &words)).is_err());
+        }
+        // A size beyond the bitmap makes `find` index past it.
+        for size in [0, 17, u64::MAX] {
+            assert!(BloomFilter::from_bytes(&encode(size, 3, 2, &words)).is_err());
+        }
+        // A word count beyond the data would allocate before reading it.
+        assert!(BloomFilter::from_bytes(&encode(16, 3, u64::MAX, &words)).is_err());
+    }
+
     #[test]
     fn test_hashes_for_false_positive_rate() {
         assert_eq!(
```

---

### Incident Patch 3: `035ccd64` (2026-12-15)
**Commit Message**: feat(query): width-aware CBO costing, unified MERGE source RowFetch, and in-place HLL fix (#21476)

* feat(query): width-aware CBO costing, MERGE source RowFetch, cluster-prefix writes, and in-place HLL fix

* refactor(query): unify MERGE source RowFetch with in-place updates and remove cluster-prefix writes

- Unify source-side RowFetch across both default CoW Mutation and opt-in
  MutationInPlace (enable_mutation_in_place_update = 1), sharing
  build_source_row_fetch_all / build_source_row_fetch_split helpers and
  handling identity EvalScalar pass-throughs for SELECT * subquery sources.
- Remove cluster-prefix write / compaction changes from this PR to keep
  the change surface focused on high-ROI width-aware CBO join costing,
  MERGE source-side RowFetch, and the in-place column HLL stats fix.
- Add standalone and 3-node cluster sqllogictests for width-aware CBO
  joins, MERGE source RowFetch (CoW + in-place), and in-place HLL parity.

* style: apply rustfmt fixes for CI check

* fix(planner): preserve conservative complex-type floor in broadcast memory budget

* fix(planner): address Codex P2 review findings on mark-join traversal and heuristic broadcast width

- Swap LeftMark

**File**: `src/query/service/src/physical_plans/mod.rs` (modified, +1/-0)
```diff
@@ -130,6 +130,7 @@ pub use physical_replace_async_source::ReplaceAsyncSourcer;
 pub use physical_replace_deduplicate::*;
 pub use physical_replace_into::ReplaceInto;
 pub use physical_row_fetch::RowFetch;
+pub use physical_row_fetch::RowFetchBranch;
 pub use physical_sequence::*;
 pub use physical_sort::Sort;
 pub use physical_sort::SortStep;
```

**File**: `src/query/service/src/physical_plans/physical_hash_join.rs` (modified, +20/-11)
```diff
@@ -680,17 +680,26 @@ impl PhysicalPlanBuilder {
         {
             let probe_expr = probe_key.as_expr(&BUILTIN_FUNCTIONS);
             let build_expr = build_key.as_expr(&BUILTIN_FUNCTIONS);
-            let common_ty = common_super_type(
-                probe_expr.data_type().clone(),
-                build_expr.data_type().clone(),
-                cast_rules,
-            )
-            .ok_or_else(|| {
-                ErrorCode::IllegalDataType(format!(
-                    "Cannot find common type for probe key {:?} and build key {:?}",
-                    probe_expr, build_expr
-                ))
-            })?;
+            let probe_ty = probe_expr.data_type();
+            let build_ty = build_expr.data_type();
+            let common_ty = common_super_type(probe_ty.clone(), build_ty.clone(), cast_rules)
+                .or_else(|| {
+                    (probe_ty.is_nullable() != build_ty.is_nullable())
+                        .then(|| {
+                            common_super_type(
+                                probe_ty.wrap_nullable(),
+                                build_ty.wrap_nullable(),
+                                cast_rules,
+                            )
+                        })
+                        .flatten()
+                })
+                .ok_or_else(|| {
+                    ErrorCode::IllegalDataType(format!(
+                        "Cannot find common type for probe key {:?} and build key {:?}",
+                        probe_expr, build_expr
+                    ))
+                })?;
             *probe_key = check_cast(
                 probe_expr.span(),
                 false,
```

**File**: `src/query/service/src/physical_plans/physical_limit.rs` (modified, +3/-0)
```diff
@@ -315,6 +315,9 @@ impl PhysicalPlanBuilder {
                 need_wrap_nullable: false,
                 cache_policy: CachePolicy::DEFAULT,
                 enable_block_id_repartition: false,
+                split_row_id_col_offset: None,
+                branch: crate::physical_plans::RowFetchBranch::All,
+                base_input_schema: None,
                 stat_info: Some(stat_info.clone()),
             });
         }
```

**File**: `src/query/service/src/physical_plans/physical_mutation.rs` (modified, +406/-57)
```diff
@@ -20,6 +20,7 @@ use std::sync::Arc;
 
 use databend_common_catalog::cache_policy::CachePolicy;
 use databend_common_catalog::plan::NUM_ROW_ID_PREFIX_BITS;
+use databend_common_catalog::plan::Partitions;
 use databend_common_catalog::table::Table;
 use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
@@ -66,6 +67,9 @@ use databend_common_sql::parse_computed_field_index_expr;
 use databend_common_sql::plans::BoundColumnRef;
 use databend_common_sql::plans::ConstantExpr;
 use databend_common_sql::plans::FunctionCall;
+use databend_common_sql::plans::JoinType;
+use databend_common_sql::plans::PhysicalRelOperator;
+use databend_common_sql::plans::SourceLazyTable;
 use databend_common_sql::plans::TruncateMode;
 use databend_common_storages_fuse::FuseTable;
 use databend_common_storages_fuse::operations::TransformMatchedBlockMutation;
@@ -92,6 +96,7 @@ use crate::physical_plans::MutationSplit;
 use crate::physical_plans::PartialUpdateWrite;
 use crate::physical_plans::PhysicalPlanBuilder;
 use crate::physical_plans::RowFetch;
+use crate::physical_plans::RowFetchBranch;
 use crate::physical_plans::format::MutationFormatter;
 use crate::physical_plans::format::PhysicalFormat;
 use crate::physical_plans::physical_plan::IPhysicalPlan;
@@ -270,7 +275,8 @@ impl IPhysicalPlan for Mutation {
         let table = FuseTable::try_from_table(tbl.as_ref())?;
         let block_thresholds = table.get_block_thresholds();
 
-        let input_schema = DataSchema::from(table.schema_with_stream()).into();
+        let input_schema =
+            DataSchema::from(&table.schema_with_stream().remove_virtual_computed_fields()).into();
         let cluster_stats_gen =
             table.get_cluster_stats_gen(builder.ctx.clone(), 0, block_thresholds, input_schema)?;
 
@@ -425,6 +431,7 @@ impl PhysicalPlanBuilder {
             distributed,
             predicate_column_index,
             row_id_index,
+            source_lazy_tables,
             row_id_shuffle,
             no_effect,
             truncate_table,
@@ -483,8 +490,24 @@ impl PhysicalPlanBuilder {
                 }
             }
         }
+        // Re-verify candidate source lazy tables against the finalized physical PExpr
+        // (e.g. an optimizer pass may fold a source scan to ConstantTableScan or rewrite to an MV).
+        let (active_source_lazy_tables, active_source_lazy_cols) =
+            verify_pexpr_source_lazy_tables(s_expr.child(0)?, source_lazy_tables);
+        for src in source_lazy_tables {
+            if !active_source_lazy_tables
+                .iter()
+                .any(|active| active.table_index == src.table_index)
+            {
+                required.extend(src.lazy_columns.iter().copied());
+            }
+        }
+        for src in &active_source_lazy_tables {
+            required.insert(src.row_id_index);
+        }
+
         // Not-matched expressions are evaluated on the not-matched branch directly.
-        // That branch may bypass RowFetch, so these columns must be in the mutation input.
+        // Columns not covered by active source-side RowFetch must be in the mutation input.
         let mut unmatched_required = BTreeSet::new();
         for unmatched_evaluator in unmatched_evaluators {
             if let Some(condition) = &unmatched_evaluator.condition {
@@ -496,7 +519,11 @@ impl PhysicalPlanBuilder {
                 value.collect_used_columns(&mut unmatched_required);
             }
         }
-        required.extend(unmatched_required);
+        required.extend(
+            unmatched_required
+                .into_iter()
+                .filter(|col| !active_source_lazy_cols.contains(col)),
+        );
         for filter_value in direct_filter {
             filter_value.collect_used_columns(&mut maybe_udfs);
         }
@@ -659,6 +686,7 @@ impl PhysicalPlanBuilder {
                 table.as_ref(),
                 mutation_build_info,
                 all_matched_guarded,
+                &active_source_lazy_tables,
             );
         }
 
@@ -704,8 +732,8 @@ impl PhysicalPlanBuilder {
                 plan,
                 bind_context,
                 mutation_input_schema.clone(),
-                database_name,
-                &table_name,
+                *row_id_index,
+                row_id_offset,
             )?;
         }
 
@@ -737,26 +765,110 @@ impl PhysicalPlanBuilder {
             plan = PhysicalPlan::new(MutationSplit {
                 input: plan,
                 split_index: row_id_offset,
-                has_row_fetch: lazy_columns.is_some(),
+                // Skip pre-split target block_id exchange when source RowFetch runs first
+                // (source and target RowFetch will each perform their own branched exchange).
+                has_row_fetch: lazy_columns.is_some() && active_source_lazy_tables.is_empty(),
                 matched_guard: pre_row_fetch_guard.clone(),
                 meta: PhysicalPlanMeta::new("MutationSplit"
```

**File**: `src/query/service/src/physical_plans/physical_mutation_in_place.rs` (modified, +116/-15)
```diff
@@ -59,6 +59,7 @@ use databend_common_sql::plans::DedupMode;
 use databend_common_sql::plans::InPlaceUpdate;
 use databend_common_sql::plans::MatchedEvaluator;
 use databend_common_sql::plans::Mutation;
+use databend_common_sql::plans::SourceLazyTable;
 use databend_common_sql::plans::UnmatchedEvaluator;
 use databend_common_storages_fuse::FuseTable;
 use databend_common_storages_fuse::operations::BlockIdPartitionExchange;
@@ -82,11 +83,14 @@ use super::CommitType;
 use super::mutation_guard::build_matched_pre_filter;
 use super::physical_mutation::PREDICATE_COLUMN_INDEX;
 use super::physical_mutation::build_block_id_shuffle_exchange;
+use super::physical_mutation::build_source_row_fetch_all;
+use super::physical_mutation::build_source_row_fetch_split;
 use super::physical_mutation::generate_update_list;
 use crate::physical_plans::CommitSink;
 use crate::physical_plans::Exchange;
 use crate::physical_plans::Filter;
 use crate::physical_plans::MutationBuildInfo;
+use crate::physical_plans::MutationSplit;
 use crate::physical_plans::PhysicalPlanBuilder;
 use crate::physical_plans::format::MutationInPlaceFormatter;
 use crate::physical_plans::format::PhysicalFormat;
@@ -126,6 +130,13 @@ pub struct MutationInPlace {
     /// `MixedMatched` only: drops the matched rows that no matched clause takes. A
     /// `MatchedOnly` input is filtered before the shuffle instead.
     pub matched_guard: Option<RemoteExpr>,
+    /// True when `MutationSplit` (and branched source `RowFetch`) already ran upstream,
+    /// producing interleaved `[matched_0, unmatched_0, ...]` lanes.
+    #[serde(default)]
+    pub pre_split: bool,
+    /// Schema of the matched lanes (populated when branched source `RowFetch` runs upstream).
+    #[serde(default)]
+    pub matched_schema: Option<DataSchemaRef>,
     pub spec: InPlaceUpdateSpec,
     pub unmatched: UnMatchedExprs,
     pub unmatched_schema: DataSchemaRef,
@@ -199,7 +210,22 @@ impl IPhysicalPlan for MutationInPlace {
 
         let mixed = matches!(self.strategy, MutationStrategy::MixedMatched);
         let matched_lanes = if mixed {
-            self.build_split(builder)?
+            if self.pre_split {
+                let width = builder.main_pipeline.output_len();
+                if width < 2 || !width.is_multiple_of(2) {
+                    return Err(ErrorCode::Internal(format!(
+                        "in-place pre-split expects an even number of lanes, got {width}"
+                    )));
+                }
+                let lanes = width / 2;
+                let rule = (0..width)
+                    .map(|index| index / 2 + (index % 2) * lanes)
+                    .collect();
+                builder.main_pipeline.reorder_inputs(rule);
+                lanes
+            } else {
+                self.build_split(builder)?
+            }
         } else {
             builder.main_pipeline.output_len()
         };
@@ -258,7 +284,10 @@ impl MutationInPlace {
         let max_io = settings.get_max_storage_io_requests()? as usize;
         let ctx = builder.ctx.clone();
         let func_ctx = builder.func_ctx.clone();
-        let input_schema = self.input.output_schema()?;
+        let input_schema = match &self.matched_schema {
+            Some(schema) => schema.clone(),
+            None => self.input.output_schema()?,
+        };
         // `_row_id` is sorted as UInt64: a matched row has one, also out of an outer join.
         let row_id = input_schema.field(self.payload[0]);
         let mut operators = vec![];
@@ -552,6 +581,7 @@ impl PhysicalPlanBuilder {
     /// Builds the `MutationInPlace` plan of a MERGE INTO or UPDATE ... FROM over its built
     /// input, then the commit. With `all_matched_guarded`, the rows that no matched clause takes
     /// are dropped before they are sorted, see [`build_matched_pre_filter`].
+    #[allow(clippy::too_many_arguments)]
     pub(crate) fn build_mutation_in_place(
         &self,
         mut plan: PhysicalPlan,
@@ -560,6 +590,7 @@ impl PhysicalPlanBuilder {
         table: &dyn Table,
         mutation_build_info: MutationBuildInfo,
         all_matched_guarded: bool,
+        active_source_lazy_tables: &[SourceLazyTable],
     ) -> Result<PhysicalPlan> {
         let Mutation {
             bind_context,
@@ -570,16 +601,15 @@ impl PhysicalPlanBuilder {
             distributed,
             row_id_index,
             row_id_shuffle,
-            database_name,
-            table_name,
             ..
         } = mutation;
         let target = InPlaceTarget::try_create(table, mutation)?;
+        let pre_input_schema = plan.output_schema()?;
         let matched_guard = if all_matched_guarded {
             build_matched_pre_filter(
                 &self.ctx.get_function_context()?,
                 matched_evaluators,
-                plan.output_schema()?.as_ref(),
+                pre_input_schema.as_ref(),
             )?
         } else {
             None
@@ -596,13 +626,36 @@ impl PhysicalPlanBu
```

**File**: `src/query/service/src/physical_plans/physical_mutation_manipulate.rs` (modified, +9/-1)
```diff
@@ -50,6 +50,10 @@ pub struct MutationManipulate {
     pub strategy: MutationStrategy,
     pub row_id_idx: usize,
     pub unmatched_schema: DataSchemaRef,
+    /// Optional explicit schema for matched ports when sibling `RowFetch(UnmatchedOnly)` sits
+    /// above `RowFetch(MatchedOnly)` on `MixedMatched` MERGE INTO.
+    #[serde(default)]
+    pub matched_schema: Option<DataSchemaRef>,
     pub target_table_index: usize,
     /// When true, `matched` is a single unconditional update whose expressions do not wrap
     /// `if(_predicate, ..., target_col)` and overwritten target columns may be absent from input.
@@ -95,6 +99,7 @@ impl IPhysicalPlan for MutationManipulate {
             strategy: self.strategy.clone(),
             row_id_idx: self.row_id_idx,
             unmatched_schema: self.unmatched_schema.clone(),
+            matched_schema: self.matched_schema.clone(),
             target_table_index: self.target_table_index,
             direct_update_without_predicate: self.direct_update_without_predicate,
         })
@@ -134,7 +139,10 @@ impl IPhysicalPlan for MutationManipulate {
             .ctx
             .build_table_by_table_info(&self.table_info, None)?;
 
-        let input_schema = self.input.output_schema()?;
+        let input_schema = match &self.matched_schema {
+            Some(schema) => schema.clone(),
+            None => self.input.output_schema()?,
+        };
         let mut pipe_items = Vec::with_capacity(builder.main_pipeline.output_len());
         for _ in (0..builder.main_pipeline.output_len()).step_by(step) {
             if need_match {
```

**File**: `src/query/service/src/physical_plans/physical_row_fetch.rs` (modified, +98/-28)
```diff
@@ -35,8 +35,6 @@ use databend_common_storages_fuse::operations::BlockIdPartitionExchange;
 use databend_common_storages_fuse::operations::row_fetch_processor;
 use itertools::Itertools;
 
-use crate::physical_plans::MutationSplit;
-use crate::physical_plans::PhysicalPlanCast;
 use crate::physical_plans::explain::PlanStatsInfo;
 use crate::physical_plans::format::PhysicalFormat;
 use crate::physical_plans::format::RowFetchFormatter;
@@ -45,6 +43,21 @@ use crate::physical_plans::physical_plan::PhysicalPlan;
 use crate::physical_plans::physical_plan::PhysicalPlanMeta;
 use crate::pipelines::PipelineBuilder;
 
+/// Selects which pipeline lanes receive `TransformRowsFetcher`.
+#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
+pub enum RowFetchBranch {
+    /// Every lane receives `TransformRowsFetcher`, with optional local `BlockIdPartitionExchange`.
+    #[default]
+    All,
+    /// Post-`MutationSplit` interleaved ports: even ports (`i % 2 == 0`, matched) fetch; odd pass through.
+    MatchedOnly,
+    /// Post-`MutationSplit` interleaved ports: odd ports (`i % 2 == 1`, unmatched) fetch; even pass through.
+    UnmatchedOnly,
+    /// Post-`MutationSplit` interleaved ports: every port fetches in-place without repartitioning,
+    /// preserving even/odd lane interleaving and sharing one segment cache.
+    MatchedAndUnmatched,
+}
+
 #[derive(Clone, Debug, serde::Serialize, serde::Deserialize)]
 pub struct RowFetch {
     pub meta: PhysicalPlanMeta,
@@ -64,6 +77,17 @@ pub struct RowFetch {
     /// UPDATE...FROM). Not applicable to SELECT+LIMIT where the exchange would
     /// destroy sort order.
     pub enable_block_id_repartition: bool,
+    /// Optional target `_row_id` column offset used to preserve `MutationSplit` even (matched) /
+    /// odd (unmatched) port parity when repartitioning post-split `RowFetch` lanes by block_id.
+    #[serde(default)]
+    pub split_row_id_col_offset: Option<usize>,
+    #[serde(default)]
+    pub branch: RowFetchBranch,
+    /// Optional explicit branch schema before this RowFetch (used when sibling MatchedOnly /
+    /// UnmatchedOnly RowFetch operators stack above MutationSplit so EXPLAIN output_schema
+    /// stays accurate for this branch).
+    #[serde(default)]
+    pub base_input_schema: Option<DataSchemaRef>,
 
     /// Only used for explain
     pub stat_info: Option<PlanStatsInfo>,
@@ -126,7 +150,11 @@ impl IPhysicalPlan for RowFetch {
 
     #[recursive::recursive]
     fn output_schema(&self) -> Result<DataSchemaRef> {
-        let mut fields = self.input.output_schema()?.fields().clone();
+        let base = match &self.base_input_schema {
+            Some(schema) => schema.clone(),
+            None => self.input.output_schema()?,
+        };
+        let mut fields = base.fields().clone();
         fields.extend_from_slice(&self.fetched_fields);
         Ok(DataSchemaRefExt::create(fields))
     }
@@ -167,6 +195,9 @@ impl IPhysicalPlan for RowFetch {
             need_wrap_nullable: self.need_wrap_nullable,
             cache_policy: self.cache_policy,
             enable_block_id_repartition: self.enable_block_id_repartition,
+            split_row_id_col_offset: self.split_row_id_col_offset,
+            branch: self.branch,
+            base_input_schema: self.base_input_schema.clone(),
             stat_info: self.stat_info.clone(),
         })
     }
@@ -189,14 +220,15 @@ impl IPhysicalPlan for RowFetch {
             semaphores,
         )?;
 
-        if !MutationSplit::check_physical_plan(&self.input) {
-            // For MatchedOnly MERGE INTO, add block_id repartition before RowFetch
-            // to reduce duplicate block reads.
-            // Not applicable to SELECT+LIMIT: pipeline.exchange() merges partitions
-            // with non-deterministic output order, which would destroy the sort
-            // order produced by Sort+Limit.
-            if self.enable_block_id_repartition {
-                if max_threads > 1
+        match self.branch {
+            RowFetchBranch::All => {
+                // For MatchedOnly / NotMatchedOnly MERGE INTO, add block_id repartition before
+                // RowFetch to reduce duplicate block reads.
+                // Not applicable to SELECT+LIMIT: pipeline.exchange() merges partitions
+                // with non-deterministic output order, which would destroy the sort
+                // order produced by Sort+Limit.
+                if self.enable_block_id_repartition
+                    && max_threads > 1
                     && builder
                         .settings
                         .get_enable_mutation_block_id_repartition()?
@@ -205,26 +237,64 @@ impl IPhysicalPlan for RowFetch {
                         Arc::new(BlockIdPartitionExchange::create(self.row_id_col_offset));
                     builder.main_pipeline.exchange(max_threads, exchange)?;
                 }
+                builder.main_pipeline.add_transform(processor)?;
```

**File**: `src/query/service/src/physical_plans/physical_table_scan.rs` (modified, +7/-1)
```diff
@@ -541,7 +541,13 @@ impl PhysicalPlanBuilder {
             Some(project_internal_columns)
         };
 
-        if scan.is_lazy_table {
+        if scan.is_lazy_table
+            || self
+                .metadata
+                .read()
+                .row_id_index_by_table_index(scan.table_index)
+                .is_some()
+        {
             let mut metadata = self.metadata.write();
             metadata.set_table_source(scan.table_index, source.clone());
         }
```

#### Recent Merged Pull Requests:
- **PR #21477** (2026-12-15): chore(ast): bump databend-common-ast to 0.3.0 and support stable Rust (@youngsofun)
- **PR #21476** (2026-12-15): feat(query): width-aware CBO costing, unified MERGE source RowFetch, and in-place HLL fix (@bohutang)
- **PR #21473** (closed): fix(query): keep failing predicates above rows that views hide (@KKould)
- **PR #21472** (2026-12-15): fix(query): ignore count-min sketches whose shape does not match their counters (@KKould)
- **PR #21470** (2026-12-15): refactor(query): reduce Parquet decoding and grouping overhead (@sundy-li)
- **PR #21469** (2026-12-15): chore: deps: bump databend-meta to v260629.13.0 (@drmingdrmer)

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

## X. storage): stop a disk cache reset from failing on a leftover deleted at the same

**RULE**:
When implementing operations in `src/query/storages/common/cache/src/disk/disk_cache.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `80abfa6b`: storage): stop a disk cache reset from failing on a leftover deleted at the same time. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/query/storages/common/cache/src/disk/disk_cache.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    // Left by a reset that did not get to delete it. The background deletion of an earlier
    // cache over the same directory may be removing it at the same time.
    match fs::remove_dir_all(&aside) {
        Ok(()) => {}
        Err(e) if e.kind() == std::io::ErrorKind::NotFound => {}
        Err(e) => {
            return Err(ErrorCode::StorageOther(format!(
                "failed to remove disk cache {aside:?}: {e}"
            )));
        }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    if aside.exists() {
        // Left by a reset that did not get to delete it.
        fs::remove_dir_all(&aside).map_err(|e| {
            ErrorCode::StorageOther(format!("failed to remove disk cache {aside:?}: {e}"))
        })?;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `80abfa6b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
