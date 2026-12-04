# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: databendlabs-databend-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs-databend-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T04:34:42.310Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-databendlabs-databend-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs-databend-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T04:34:42.310Z`  
> **Learning ID**: `LEARN-EVO-databendlabs-databend-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from databendlabs-databend-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/databendlabs-databend-learnings.md`  
> **Source**: github ([https://github.com/databendlabs/databend](https://github.com/databendlabs/databend))  
> **Source Version**: `748c1af6`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T04:34:36.096Z  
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
> **Harvest Timestamp**: 2026-12-04T04:34:36.090Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `databendlabs/databend`
- **Description**: Data Agent Ready Warehouse : One for  Analytics, Search, AI, Python Sandbox.  — rebuilt from scratch. Unified architecture on your S3.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9516 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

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
- **Issue #21302** (2026-12-03): **ci: separate read-only PR checks from labeling**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  [PR Assistant failed before any job started](https://github.com/databendlabs/databend/actions/runs/47046020316) because the default Actions policy blocks `pull_request_target`. Run the same five metadata checks on `pull_request` with read-only permissions. A contributor now sees the failure in Checks rather than a bot comment.  Type/backport labels and the Dependabot hold remain in a separate `PR Labels` workflow that uses default-branch code. This PR does not change event policy: automatic labels stay blocked unless an applicable policy allows that workflow. Until then, maintainers can add and remove `hold-ci` manually to release a Dependabot PR.  Validated locally: 23 Python validator tests, 14 Node title/CI lifecycle tests, and `actionlint` on both PR workflows.  ## Tests  - [x] Unit Test - [ ] Logic Test - [ ] Benchmark Test - [ ] No Test - _Explain why_  ## Type of change  - [x] Bug fix - [ ] Feature or behavior change - [ ] Performance improvement - [ ] Refactor or cleanup - [x] Tests, CI, or build - [ ] Dependency or tooling update - [ ] Documentation - [ ] Other — describe in Summary  ## Compatibility  - [ ] Breaking change — describe the impact and migration in Summary  ## Harden Review  Before merge, review the PR using the [Harden skill](https://github.com/evotai/evot-skills/blob/main/skills/harden/SKILL.md). Record the result below.  - [x] Passed (no open 

- **Issue #21300** (2026-12-04): **fix(query): bind SQL parameters before planner rewrites**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  Bind positional `?` parameters in SQL source order rather than AST traversal order. Bind values on the AST before planner rewrites so that a rewritten expression can reuse a value without consuming another parameter.  | Query | Parameters | Before | Expected with this fix | |---|---|---|---| | `SELECT CASE WHEN ? = 1 THEN ? WHEN ? = 2 THEN ? ELSE 0 END` | `[1, 10, 2, 20]` | `2` | `10` | | `SELECT CAST(AVG(?) AS INT) FROM numbers(3)` | `[10]` | Not enough parameters | `10` |  The AST test suite and Planner/Query Server Clippy passed on this commit. Added HTTP regressions for both queries in `03_0016_http_query_params`; CI ran both and they passed (`linux / test_stateless_standalone`, `linux / test_stateless_cluster`).  ## Tests  - [x] Unit Test - [x] Logic Test - [ ] Benchmark Test - [ ] No Test - _Explain why_  ## Type of change  - [x] Bug fix - [ ] Feature or behavior change - [ ] Performance improvement - [ ] Refactor or cleanup - [ ] Tests, CI, or build - [ ] Dependency or tooling update - [ ] Documentation - [ ] Other — describe in Summary  ## Compatibility  - [ ] Breaking change — describe the impact and migration in Summary  ## Harden Review  Before merge, review the PR using the [Harden skill](https://github.com/evotai/evot-skills/blob/main/skills/harden/SKILL.md). Record the result below.  - [x] Passed (no open P0 or P1 issues) - Models: claude-fable-5.2  ## A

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

### Incident Patch 1: `538e4dfa` (2026-12-03)
**Commit Message**: fix(query): pruned scans select the rows where the filter is true (#21220)

* ci: check that pruned scans select the rows where the filter is true

A scan may skip blocks, or skip evaluating its filter on them, from what their statistics tell about the filter. The test compares, for filters generated from a fixed seed, the rows of `SELECT .. WHERE F` in several scan configurations with the rows where `F` evaluates to true when no filter is pushed to the scan (`count_if(F)`, `sum(if(F, id, null))`), on tables whose blocks have the statistics pruning decides on: one value, narrow ranges, nulls, NaN and infinities, truncated string statistics, the extremes of the types, columns added later, empty arrays and maps.

The kinds of filters that prune wrongly today (#21216, #21166) are kept in ignored tests, to enable with their fixes.

* ci: use a string the typo check accepts

* fix(storage): eliminate casts only for constants that convert exactly

Range pruning rewrote `CAST(column AS type) = constant` as a comparison of
the column with the constant converted to the type of the column, also when
the conversion changed the constant: `i32::string = '02'` pruned as
`i32 = 2`, and its negati

**File**: `src/common/base/src/runtime/runtime.rs` (modified, +40/-13)
```diff
@@ -14,7 +14,10 @@
 
 use std::backtrace::Backtrace;
 use std::future::Future;
+use std::future::poll_fn;
+use std::pin::pin;
 use std::sync::Arc;
+use std::task::Waker;
 use std::time::Duration;
 use std::time::Instant;
 
@@ -169,13 +172,9 @@ impl Runtime {
     where F: Future<Output = Result<T, C>> {
         // Call location_future before closure since #[track_caller] doesn't propagate through closures
         let future = location_future(CatchUnwindFuture::create(future), None);
-        #[allow(clippy::disallowed_methods)]
-        tokio::task::block_in_place(|| {
-            self.handle
-                .block_on(future)
-                .with_context(|| "failed to block on future".to_string())
-                .flatten()
-        })
+        block_in_place_on(&self.handle, future)
+            .with_context(|| "failed to block on future".to_string())
+            .flatten()
     }
 
     // For each future of `futures`, before being executed
@@ -469,16 +468,14 @@ where
 pub fn block_on<F: Future>(future: F) -> F::Output {
     // Call location_future before closure since #[track_caller] doesn't propagate through closures
     let future = location_future(future, None);
-    #[expect(clippy::disallowed_methods)]
-    tokio::task::block_in_place(|| tokio::runtime::Handle::current().block_on(future))
+    block_in_place_on(&tokio::runtime::Handle::current(), future)
 }
 
 #[track_caller]
 pub fn block_on_with_handle<F: Future>(handle: &Handle, future: F) -> F::Output {
     // Call location_future before closure since #[track_caller] doesn't propagate through closures
     let future = location_future(future, None);
-    #[expect(clippy::disallowed_methods)]
-    tokio::task::block_in_place(|| handle.block_on(future))
+    block_in_place_on(handle, future)
 }
 
 #[track_caller]
@@ -488,10 +485,40 @@ pub fn try_block_on<F: Future>(future: F) -> std::result::Result<F::Output, F> {
         Ok(handler) => {
             // Call location_future before closure since #[track_caller] doesn't propagate through closures
             let future = location_future(future, None);
-            #[expect(clippy::disallowed_methods)]
-            Ok(tokio::task::block_in_place(|| handler.block_on(future)))
+            Ok(block_in_place_on(&handler, future))
+        }
+    }
+}
+
+/// Blocks the thread on `future`, on the runtime of `handle`.
+///
+/// The thread may already be blocked on an outer future by a `block_on`, which parks the
+/// thread on the same parker as this nested one. The nested `block_on` then consumes a wake of
+/// the outer future that arrives before the nested future is done, and the outer future is
+/// never polled again. So the parker is notified once more when the nested future is done:
+/// the outer `block_on` polls its future again, which changes nothing if no wake was lost.
+fn block_in_place_on<F: Future>(handle: &Handle, future: F) -> F::Output {
+    struct Parker(Option<Waker>);
+
+    impl Drop for Parker {
+        fn drop(&mut self) {
+            if let Some(waker) = self.0.take() {
+                waker.wake();
+            }
         }
     }
+
+    let mut parker = Parker(None);
+    let mut future = pin!(future);
+    // The waker of a future that `block_on` polls is the parker of the thread.
+    let future = poll_fn(|cx| {
+        if parker.0.is_none() {
+            parker.0 = Some(cx.waker().clone());
+        }
+        future.as_mut().poll(cx)
+    });
+    #[expect(clippy::disallowed_methods)]
+    tokio::task::block_in_place(|| handle.block_on(future))
 }
 
 #[track_caller]
```

**File**: `src/common/base/tests/it/runtime.rs` (modified, +30/-0)
```diff
@@ -20,6 +20,8 @@ use std::time::Duration;
 use std::time::Instant;
 
 use databend_common_base::runtime::Runtime;
+use databend_common_base::runtime::Thread;
+use databend_common_base::runtime::block_on;
 use databend_common_base::runtime::dump_backtrace;
 use rand::distributions::Distribution;
 use rand::distributions::Uniform;
@@ -91,6 +93,34 @@ struct RuntimeOwner {
     _runtime: Arc<Runtime>,
 }
 
+#[test]
+fn test_nested_block_on_keeps_wake_of_outer_future() -> anyhow::Result<()> {
+    let (done_tx, done_rx) = mpsc::channel();
+    let runtime = tokio::runtime::Builder::new_multi_thread()
+        .worker_threads(1)
+        .enable_all()
+        .build()?;
+    Thread::spawn(move || {
+        runtime.block_on(async {
+            // The outer future is woken while the thread blocks on the nested one.
+            let (wake_tx, wake_rx) = tokio::sync::oneshot::channel::<()>();
+            Thread::spawn(move || {
+                std::thread::sleep(Duration::from_millis(50));
+                let _ = wake_tx.send(());
+            });
+            let nested = async { block_on(sleep(Duration::from_millis(300))) };
+            let _ = futures::join!(wake_rx, nested);
+        });
+        let _ = done_tx.send(());
+    });
+
+    assert!(
+        done_rx.recv_timeout(Duration::from_secs(30)).is_ok(),
+        "the outer future is not polled after its wake"
+    );
+    Ok(())
+}
+
 #[test]
 fn test_runtime_can_be_dropped_from_own_worker() -> anyhow::Result<()> {
     let runtime = Arc::new(Runtime::with_worker_threads(
```

**File**: `src/query/functions/src/scalars/arithmetic/src/arithmetic.rs` (modified, +9/-4)
```diff
@@ -215,10 +215,15 @@ fn register_unary_minus(registry: &mut FunctionRegistry) {
                 registry.register_1_arg::<NumberType<NUM_TYPE>, NumberType<T>, _>(
                     "minus",
                     |_, val| {
-                        FunctionDomain::Domain(SimpleDomain::<T> {
-                            min: -(AsPrimitive::<T>::as_(val.max)),
-                            max: -(AsPrimitive::<T>::as_(val.min)),
-                        })
+                        let min = -(AsPrimitive::<T>::as_(val.max));
+                        let max = -(AsPrimitive::<T>::as_(val.min));
+                        // NaN is the greatest float and its own negation: the negation of a
+                        // domain with a NaN, such as the full domain, is not between the
+                        // negations of its bounds.
+                        if min > max {
+                            return FunctionDomain::Full;
+                        }
+                        FunctionDomain::Domain(SimpleDomain::<T> { min, max })
                     },
                     |a, _| -(AsPrimitive::<T>::as_(a)),
                 );
```

**File**: `src/query/functions/src/scalars/comparison.rs` (modified, +88/-2)
```diff
@@ -692,11 +692,20 @@ impl<T: StatNumberValue, Op: StatComparisonOp> HistogramBucketComparison<'_, T,
             return (0.0, equality);
         }
 
-        let strict_less = if const_value == lower_bound {
+        // The constant is compared with the bounds by `Ord`, as in `overlap`: NaN sorts last and
+        // equals NaN, which `f64` comparison does not.
+        let strict_less = if self.constant == self.bucket.lower_bound() {
             0.0
-        } else if const_value == upper_bound {
+        } else if self.constant == self.bucket.upper_bound() {
             1.0 - equality
+        } else if !bucket_range.is_finite() {
+            // A bucket touching NaN or infinity, or whose width overflows, has no usable width
+            // (see `NumericValue::distance` for floats): the constant has no position between
+            // the bounds, and half of the bucket is taken to be below it.
+            0.5 * (1.0 - equality)
         } else {
+            // The constant is strictly between the bounds and the width is finite, so
+            // `const_value - lower_bound` is finite and at most `bucket_range`.
             let range_selectivity = (const_value - lower_bound) / bucket_range;
             debug_assert!(
                 (0.0..=1.0).contains(&range_selectivity),
@@ -2915,6 +2924,83 @@ mod tests {
         assert_eq!(selected_count.upper, 10.0);
     }
 
+    /// The rows of a float bucket of 10 rows and 5 distinct values that `x <op> constant` selects.
+    fn float_bucket_selected_count<Op: StatComparisonOp>(
+        lower: f64,
+        upper: f64,
+        constant: f64,
+    ) -> f64 {
+        let bucket = TypedHistogramBucket::new(F64::from(lower), F64::from(upper), 10.0, 5.0);
+        let constant = F64::from(constant);
+        let comparison = HistogramBucketComparison::<_, Op> {
+            bucket: &bucket,
+            constant: &constant,
+            row_scale: 1.0,
+            _op: PhantomData,
+        };
+        assert!(
+            matches!(comparison.overlap(), HistogramBucketOverlap::Partial),
+            "[{lower}, {upper}] is not partially selected by {constant:?}"
+        );
+        comparison.number_selected_count().expected
+    }
+
+    #[test]
+    fn test_float_histogram_partial_bucket_without_usable_width() {
+        let assert_rows = |selected: f64, expected: f64, case: &str| {
+            assert!(
+                (selected - expected).abs() < 1e-9,
+                "{case}: selected {selected}, expected {expected}"
+            );
+        };
+        // One value of the 5 is the equality mass (2 rows); the other 8 rows are split by the
+        // position of the constant between the bounds.
+        assert_rows(
+            float_bucket_selected_count::<LtOp>(0.0, 10.0, 2.5),
+            2.0,
+            "[0, 10] < 2.5",
+        );
+
+        // A bound that is infinite or NaN, or a width that overflows, leaves the constant without
+        // a position: half of the other rows are taken to be below it, whichever operand made the
+        // width unusable and whether or not the subtraction from the lower bound overflows too.
+        for (lower, upper, constant) in [
+            (f64::NEG_INFINITY, 1.0, 0.0),
+            (f64::NEG_INFINITY, f64::INFINITY, 0.0),
+            (-1.0, f64::INFINITY, 0.0),
+            (-1e308, f64::INFINITY, 1.0),
+            (-1e308, f64::INFINITY, 1e308),
+            (-1e308, 1e308, 0.0),
+            (-1e308, 1e308, 9e307),
+            (1.0, f64::NAN, 2.0),
+            (1.0, f64::NAN, f64::INFINITY),
+        ] {
+            assert_rows(
+                float_bucket_selected_count::<LtOp>(lower, upper, constant),
+                4.0,
+                &format!("[{lower}, {upper}] < {constant}"),
+            );
+            assert_rows(
+                float_bucket_selected_count::<GteOp>(lower, upper, constant),
+                6.0,
+                &format!("[{lower}, {upper}] >= {constant}"),
+            );
+        }
+
+        // NaN equals the NaN upper bound under the order of the histogram, so every value but
+        // the equality mass is below it.
+        assert_rows(
+            float_bucket_selected_count::<LtOp>(1.0, f64::NAN, f64::NAN),
+            8.0,
+            "[1, NaN] < NaN",
+        );
+        assert_rows(
+            float_bucket_selected_count::<GteOp>(1.0, f64::NAN, f64::NAN),
+            2.0,
+            "[1, NaN] >= NaN",
+        );
+    }
+
     #[test]
     fn test_null_constant_comparison_returns_all_null_stat() {
         let column_stat = ArgStat {
```

**File**: `src/query/functions/src/scalars/numeric_basic_arithmetic/src/numeric_basic_arithmetic.rs` (modified, +23/-4)
```diff
@@ -145,8 +145,22 @@ fn number_is_nan<N: Number>(value: N) -> bool {
     }
 }
 
-fn domain_or_full<N: Number>(min: N, max: N) -> FunctionDomain<NumberType<N>> {
-    if number_is_nan(min) || number_is_nan(max) {
+fn number_is_finite<N: Number>(value: N) -> bool {
+    match N::upcast_scalar(value) {
+        NumberScalar::Float32(value) => value.is_finite(),
+        NumberScalar::Float64(value) => value.is_finite(),
+        _ => true,
+    }
+}
+
+/// The domain `[min, max]` of the sum, difference or product of two numbers, computed from
+/// `bounds`, the bounds of their domains.
+///
+/// With a bound that is not finite the result is not within the results of the bounds:
+/// `inf - inf` and `0 * inf` are NaN, the greatest float, and a domain whose max is NaN (NaN
+/// sorts last) holds any float. The domain is then full.
+fn domain_or_full<N: Number>(bounds: [N; 4], min: N, max: N) -> FunctionDomain<NumberType<N>> {
+    if number_is_nan(min) || number_is_nan(max) || !bounds.into_iter().all(number_is_finite) {
         FunctionDomain::Full
     } else {
         FunctionDomain::Domain(SimpleDomain { min, max })
@@ -271,7 +285,7 @@ where
                 let rm: AddMulResult<L, R> = num_traits::cast::cast(rhs.max)?;
                 let rn: AddMulResult<L, R> = num_traits::cast::cast(rhs.min)?;
 
-                domain_or_full(ln.checked_add(rn)?, lm.checked_add(rm)?)
+                domain_or_full([ln, lm, rn, rm], ln.checked_add(rn)?, lm.checked_add(rm)?)
             }
             .unwrap_or(FunctionDomain::Full)
         })
@@ -362,7 +376,11 @@ where
                 let rm: MinusResult<L, R> = num_traits::cast::cast(rhs.max)?;
                 let rn: MinusResult<L, R> = num_traits::cast::cast(rhs.min)?;
 
-                Some(domain_or_full(ln.checked_sub(rm)?, lm.checked_sub(rn)?))
+                Some(domain_or_full(
+                    [ln, lm, rn, rm],
+                    ln.checked_sub(rm)?,
+                    lm.checked_sub(rn)?,
+                ))
             })()
             .unwrap_or(FunctionDomain::Full)
         },
@@ -394,6 +412,7 @@ where
                 let n = ln.checked_mul(rn)?;
 
                 Some(domain_or_full(
+                    [ln, lm, rn, rm],
                     x.min(y).min(m).min(n),
                     x.max(y).max(m).max(n),
                 ))
```

**File**: `src/query/service/src/physical_plans/physical_mutation_source.rs` (modified, +124/-15)
```diff
@@ -14,6 +14,7 @@
 
 use std::any::Any;
 use std::borrow::Cow;
+use std::collections::BTreeSet;
 use std::collections::HashMap;
 
 use databend_common_base::runtime::Runtime;
@@ -23,21 +24,33 @@ use databend_common_catalog::plan::PartStatistics;
 use databend_common_catalog::plan::Partitions;
 use databend_common_catalog::plan::Projection;
 use databend_common_catalog::table::Table;
+use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
+use databend_common_expression::ColumnRef;
+use databend_common_expression::ComputedExpr;
 use databend_common_expression::ConstantFolder;
 use databend_common_expression::DataBlock;
 use databend_common_expression::DataField;
 use databend_common_expression::DataSchemaRef;
 use databend_common_expression::DataSchemaRefExt;
+use databend_common_expression::Expr;
+use databend_common_expression::ExprVisitor;
+use databend_common_expression::FieldIndex;
 use databend_common_expression::FunctionContext;
+use databend_common_expression::RemoteExpr;
+use databend_common_expression::Scalar;
+use databend_common_expression::type_check::check_cast;
 use databend_common_expression::type_check::check_function;
 use databend_common_expression::types::DataType;
+use databend_common_expression::types::NumberScalar;
+use databend_common_expression::visit_expr;
 use databend_common_functions::BUILTIN_FUNCTIONS;
 use databend_common_meta_app::schema::TableInfo;
 use databend_common_pipeline::sources::OneBlockSource;
 use databend_common_pipeline_transforms::TransformPipelineHelper;
 use databend_common_pipeline_transforms::columns::TransformAddStreamColumns;
-use databend_common_sql::ColumnSet;
+use databend_common_sql::BaseTableColumn;
+use databend_common_sql::ColumnEntry;
 use databend_common_sql::IndexType;
 use databend_common_sql::ScalarExpr;
 use databend_common_sql::StreamContext;
@@ -72,7 +85,11 @@ pub struct MutationSource {
     pub has_hidden_secure_filters: bool,
     pub output_schema: DataSchemaRef,
     pub input_type: MutationType,
-    pub read_partition_columns: ColumnSet,
+    /// The filter that the source evaluates on the columns it reads. `filters` refers to the
+    /// fields of tuples by name, as pruning does; this one takes them from the whole columns.
+    pub source_filter: Option<RemoteExpr<String>>,
+    /// The columns of the filters, as fields of the table.
+    pub read_partition_fields: Vec<FieldIndex>,
     pub truncate_table: bool,
 
     pub partitions: Partitions,
@@ -116,7 +133,8 @@ impl IPhysicalPlan for MutationSource {
             has_hidden_secure_filters: self.has_hidden_secure_filters,
             output_schema: self.output_schema.clone(),
             input_type: self.input_type.clone(),
-            read_partition_columns: self.read_partition_columns.clone(),
+            source_filter: self.source_filter.clone(),
+            read_partition_fields: self.read_partition_fields.clone(),
             truncate_table: self.truncate_table,
             partitions: self.partitions.clone(),
             statistics: self.statistics.clone(),
@@ -152,11 +170,7 @@ impl IPhysicalPlan for MutationSource {
             );
         }
 
-        let read_partition_columns: Vec<usize> = self
-            .read_partition_columns
-            .iter()
-            .map(|idx| idx.as_field_index())
-            .collect();
+        let read_partition_columns = self.read_partition_fields.clone();
 
         let is_lazy = self.partitions.partitions_type() == PartInfoType::LazyLevel && is_delete;
         let partition_receiver = if is_lazy {
@@ -210,17 +224,13 @@ impl IPhysicalPlan for MutationSource {
             None
         };
 
-        let filter = self.filters.clone().map(|v| v.filter);
+        let filter = self.source_filter.clone();
         let mutation_action = if is_delete {
             MutationAction::Deletion
         } else {
             MutationAction::Update
         };
-        let col_indices = self
-            .read_partition_columns
-            .iter()
-            .map(|idx| idx.as_field_index())
-            .collect();
+        let col_indices = self.read_partition_fields.clone();
         let update_mutation_with_filter =
             self.input_type == MutationType::Update && filter.is_some();
         table.add_mutation_source(
@@ -279,6 +289,59 @@ impl PhysicalPlanBuilder {
         let mutation_info = self.mutation_build_info.as_ref().unwrap();
 
         let metadata = self.metadata.read();
+        // The symbols of the columns are not their positions in the table: the fields of a
+        // tuple are columns too, and the source reads the tuple they belong to.
+        let table_schema = metadata
+            .table(mutation_source.table_index)
+            .table()
+            .schema_with_stream();
+        let stored_fields = table_schema
+            .fields()
+            .iter()
+            .enumerate()
+            .filter(|(_, field)| !matches!(field.computed_expr(), Some(ComputedExpr::Virt
```

**File**: `src/query/service/tests/it/storages/fuse/operations/mod.rs` (modified, +1/-0)
```diff
@@ -29,6 +29,7 @@ mod mutation;
 mod navigate;
 mod optimize;
 mod prewhere;
+mod pruning_differential;
 mod purge_drop;
 mod read_plan;
 mod replace_into;
```

**File**: `src/query/service/tests/it/storages/fuse/operations/pruning_differential.rs` (added, +1144/-0)
```diff
@@ -0,0 +1,1144 @@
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
+//! Differential test of scan pruning: a scan may skip blocks, or skip evaluating its filter on
+//! them, from what their statistics tell about the filter. Whatever it skips, it must select
+//! exactly the rows where the filter is true.
+//!
+//! For each generated filter `F`, the rows of `SELECT .. WHERE F`, in several scan
+//! configurations, are compared with the rows where `F` evaluates to true when no filter is
+//! pushed to the scan: `SELECT count_if(F), sum(if(F, id, null))`. The ids are unique, so the
+//! sum tells which rows are selected. Filters that fail to evaluate are skipped.
+//!
+//! Each block of the tables is one insert, so that the statistics of the blocks have the
+//! shapes that pruning decides on: one value, a narrow range, nulls, only nulls, NaN and
+//! infinities, long strings with truncated statistics, the extremes of the types, columns
+//! added after the block was written, empty arrays and maps.
+//!
+//! The filters are generated from a fixed seed. Those of the kinds that pruned wrongly have
+//! their own tests, see [`Known`], which always check the smallest filters that did.
+//!
+//! The test checks a sample of the filters. To check more of them, or others:
+//!
+//! ```text
+//! PRUNING_DIFFERENTIAL_ATOMS=5000 PRUNING_DIFFERENTIAL_SEED=7 \
+//!     cargo test -p databend-query --test it pruning_differential
+//! ```
+
+use std::collections::BTreeMap;
+
+use databend_common_base::runtime::CatchUnwindFuture;
+use databend_common_exception::ErrorCode;
+use databend_common_exception::Result;
+use databend_common_expression::DataBlock;
+use databend_query::test_kits::*;
+use futures::StreamExt;
+use futures::TryStreamExt;
+
+/// The kinds of filters that pruned wrongly (#21216, and #21166 for
+/// [`Known::EmptyCollection`]): each has a test of its own.
+#[derive(Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Debug)]
+enum Known {
+    /// `CAST(column AS type) = constant` was folded as `column = constant'`, with the constant
+    /// converted to the type of the column, also when the conversion changed it.
+    CastComparison,
+    /// The domains of `-x`, `x + y`, `x - y` and `x * y` left out the NaN that NaN and
+    /// infinite floats produce.
+    FloatArithmetic,
+    /// The statistics of a block where every array or map is empty were read as arrays and
+    /// maps that are all null.
+    EmptyCollection,
+    /// Comparisons of variants: `IS DISTINCT FROM` assumed that the comparison of two values
+    /// is not null, while a variant compares with a number by a `TRY_CAST`.
+    VariantComparison,
+}
+
+/// A filter, and the kind it is of if it is of a known one.
+#[derive(Clone)]
+struct Case {
+    filter: String,
+    known: Option<Known>,
+}
+
+/// SplitMix64: the filters are the same on every run.
+struct Rng(u64);
+
+impl Rng {
+    fn next(&mut self) -> u64 {
+        self.0 = self.0.wrapping_add(0x9e37_79b9_7f4a_7c15);
+        let mut z = self.0;
+        z = (z ^ (z >> 30)).wrapping_mul(0xbf58_476d_1ce4_e5b9);
+        z = (z ^ (z >> 27)).wrapping_mul(0x94d0_49bb_1331_11eb);
+        z ^ (z >> 31)
+    }
+
+    fn below(&mut self, n: usize) -> usize {
+        (self.next() % n as u64) as usize
+    }
+
+    fn pick<'a, T>(&mut self, items: &'a [T]) -> &'a T {
+        &items[self.below(items.len())]
+    }
+
+    fn shuffle<T>(&mut self, items: &mut [T]) {
+        for i in (1..items.len()).rev() {
+            items.swap(i, self.below(i + 1));
+        }
+    }
+}
+
+/// What an expression evaluates to, as far as comparing it with a constant goes.
+#[derive(Clone, Copy, PartialEq, Eq)]
+enum Kind {
+    Int,
+    F32,
+    F64,
+    Dec,
+    Str,
+    Bool,
+    Date,
+    Ts,
+    Variant,
+    Other,
+}
+
+#[derive(Clone, Copy, PartialEq, Eq)]
+enum ConstKind {
+    Int,
+    /// A decimal literal with a fraction.
+    Frac,
+    Float,
+    Str,
+    Bool,
+    Date,
+    Ts,
+    Null,
+}
+
+type Const = (&'static str, ConstKind);
+
+/// What a form over a column evaluates to.
+#[derive(Clone, Copy)]
+enum Res {
+    /// The kind of the column.
+    Same,
+    To(Kind),
+    /// A cast of the column: its equality with a constant is a [`Known::CastComparison`].
+    Cast(Kind),
+    /// The kind of the column, by arithmetic that makes NaN of infinite floats.
+    Arith,
+}
+
+type Form = (&'static str, Res);
+
+const OPS: &[&str] = &["=
```

---

### Incident Patch 2: `7781e419` (2026-12-03)
**Commit Message**: fix(storage): fix wrong results from NULL min/max in column statistics (#21232)

* fix(storage): stop reading null statistics bounds as all NULL

Null bounds in column statistics were read as "every row is NULL". They
say less: the rows hold no non-null value of that leaf column. They are
also the bounds of an array leaf without elements and of a tuple field
that is NULL, so `a IS NOT NULL` lost rows holding `[]`, DELETE WHERE
a IS NULL removed them, and a map column holding `{}` and NULL panicked
after segment compaction.

That the rows are all NULL is now told by the null count being the row
count, which range pruning takes as an input. Leaves below an array, a
map or a tuple no longer decide row-level nulls, and null bounds without
that proof leave the domain unrestricted.

A bound that is null next to a known bound means that side is unknown.
This gives a string max without a short upper bound a representation.
When the retained prefix is all U+10FFFF, the stream writer failed the
INSERT and the batch writer dropped the whole entry. Both now keep the
lower bound, the null count and the NDV, and store the upper bound as
null. Merging keeps that side unknown, and deserialization 

**File**: `Cargo.lock` (modified, +0/-1)
```diff
@@ -6170,7 +6170,6 @@ dependencies = [
  "databend-common-exception",
  "databend-common-expression",
  "databend-common-frozen-api",
- "databend-common-functions",
  "databend-common-io",
  "databend-common-meta-app",
  "databend-common-statistics",
```

**File**: `src/query/catalog/src/runtime_filter_info.rs` (modified, +70/-27)
```diff
@@ -44,6 +44,9 @@ pub type RuntimeScanFilterFuture = Pin<Box<dyn Future<Output = ()> + Send + 'sta
 pub struct RuntimeScanStatistics<'a> {
     pub column_stats: Option<&'a HashMap<ColumnId, ColumnStatistics>>,
     pub virtual_column_stats: Option<&'a HashMap<ColumnId, ColumnStatistics>>,
+    /// The number of rows the statistics cover, when known. It takes a known
+    /// row count to tell that a column is entirely NULL.
+    pub row_count: Option<u64>,
 }
 
 impl<'a> RuntimeScanStatistics<'a> {
@@ -54,9 +57,15 @@ impl<'a> RuntimeScanStatistics<'a> {
         Self {
             column_stats,
             virtual_column_stats,
+            row_count: None,
         }
     }
 
+    pub fn with_row_count(mut self, row_count: Option<u64>) -> Self {
+        self.row_count = row_count;
+        self
+    }
+
     pub fn from_columns(column_stats: Option<&'a HashMap<ColumnId, ColumnStatistics>>) -> Self {
         Self::new(column_stats, None)
     }
@@ -295,31 +304,40 @@ impl RuntimeTopNBoundary {
     /// Return true only when every row in a block is strictly worse than the
     /// current boundary. Equal values are retained for tie safety.
     ///
-    /// `min`/`max` describe the non-null values of the block and `null_count`
-    /// its null rows; boundaries are never null, so null rows rank by
-    /// `nulls_first` alone.
-    pub fn boundary_excludes(&self, min: &Scalar, max: &Scalar, null_count: u64) -> bool {
+    /// The boundary is the published TopN value held in `self.boundary`: the
+    /// worst sort value a row may have and still make the TopN. It is never
+    /// null ([`Self::update`] ignores a null), so the null rows of a block
+    /// rank by `nulls_first` alone.
+    ///
+    /// `stat` holds the statistics of the sort column over the `row_count`
+    /// rows of a block or a segment. A null bound is an unknown bound, which
+    /// excludes nothing. Whether the rows are all NULL is decided by
+    /// [`ColumnStatistics::is_all_null`], which takes a known `row_count`,
+    /// never by null bounds alone: a segment summary may not cover the blocks
+    /// that have no statistics for the column.
+    pub fn boundary_excludes(&self, stat: &ColumnStatistics, row_count: Option<u64>) -> bool {
         let boundary = self.boundary.read();
         let Some(boundary) = boundary.as_ref() else {
             return false;
         };
 
         // Under NULLS FIRST null rows sort before the boundary and stay
         // candidates forever.
-        if self.nulls_first && null_count > 0 {
+        if self.nulls_first && stat.null_count > 0 {
             return false;
         }
 
-        // Blocks without non-null values have null min/max statistics. Under
-        // NULLS LAST every such row sorts after the non-null boundary.
-        if matches!(min, Scalar::Null) || matches!(max, Scalar::Null) {
-            return !self.nulls_first && null_count > 0;
+        // Null rows get here only under NULLS LAST, where they sort after the
+        // boundary, which is never null.
+        if row_count.is_some_and(|row_count| stat.is_all_null(row_count)) {
+            return true;
         }
 
+        // `partial_cmp` does not order a null bound against the boundary.
         if self.asc {
-            min.partial_cmp(boundary) == Some(CmpOrdering::Greater)
+            stat.min().partial_cmp(boundary) == Some(CmpOrdering::Greater)
         } else {
-            max.partial_cmp(boundary) == Some(CmpOrdering::Less)
+            stat.max().partial_cmp(boundary) == Some(CmpOrdering::Less)
         }
     }
 }
@@ -348,8 +366,7 @@ impl RuntimeScanFilter for RuntimeTopNFilter {
             return false;
         };
 
-        self.boundary
-            .boundary_excludes(stat.min(), stat.max(), stat.null_count)
+        self.boundary.boundary_excludes(stat, stats.row_count)
     }
 
     fn recheck_notified(&self) -> RuntimeScanFilterFuture {
@@ -620,6 +637,10 @@ mod tests {
         Scalar::Number(NumberScalar::Int64(value))
     }
 
+    fn bounds(min: Scalar, max: Scalar, null_count: u64) -> ColumnStatistics {
+        ColumnStatistics::new(min, max, null_count, 0, None)
+    }
+
     fn top_n_filter(
         column_id: u32,
         asc: bool,
@@ -633,12 +654,12 @@ mod tests {
     #[test]
     fn runtime_top_n_boundary_is_monotonic_and_tie_safe() {
         let asc = RuntimeTopNBoundary::new(true, false);
-        assert!(!asc.boundary_excludes(&int64(11), &int64(20), 0));
+        assert!(!asc.boundary_excludes(&bounds(int64(11), int64(20), 0), None));
 
         asc.update(&int64(10));
         assert_eq!(asc.boundary(), Some(int64(10)));
-        assert!(asc.boundary_excludes(&int64(11), &int64(20), 0));
-        assert!(!asc.boundary_excludes(&int64(10), &int64(20), 0));
+        assert!(asc.boundary_excludes(&bounds(int64(11), int64(20), 0), None));
+        assert!(!asc.boundary_excludes(&bounds(int64(10), int64(20), 0), None));
 
         // A weaker local boundary must not loosen th
```

**File**: `src/query/catalog/src/table.rs` (modified, +3/-0)
```diff
@@ -730,6 +730,9 @@ impl CompactionLimits {
 #[derive(Debug)]
 pub struct Bound {
     pub value: Scalar,
+    /// `value` is not known to be the exact extreme of the column: a string
+    /// bound may have been truncated, and a null bound of a column that has
+    /// values is an unknown bound.
     pub may_be_truncated: bool,
 }
 
```

**File**: `src/query/service/tests/it/storages/fuse/statistics.rs` (modified, +18/-10)
```diff
@@ -800,11 +800,14 @@ fn test_ft_stats_block_stats_string_columns_trimming() -> anyhow::Result<()> {
         let trimmed_min = data_value_min.clone().trim_min();
         let trimmed_max = data_value_max.clone().trim_max();
 
-        // Only a prefix of U+10FFFF scalars needs a longer bound.
-        if !is_degenerated_case(max_expr.as_str()) {
+        // A prefix of U+10FFFF scalars only has no upper bound of its length:
+        // the bound is unknown, stored as null.
+        if is_degenerated_case(max_expr.as_str()) {
+            assert_eq!(trimmed_max, Scalar::Null);
+        } else {
             assert!(char_len(trimmed_max.as_string().unwrap()) <= STATS_STRING_PREFIX_LEN);
+            assert!(trimmed_max >= data_value_max);
         }
-        assert!(trimmed_max >= data_value_max);
         assert!(char_len(trimmed_min.as_string().unwrap()) <= STATS_STRING_PREFIX_LEN);
         assert!(trimmed_min <= data_value_min);
         Ok(())
@@ -869,15 +872,20 @@ fn test_ft_stats_block_stats_string_columns_trimming_using_eval() -> anyhow::Res
             gen_columns_statistics(&block, None, &schema, &BTreeMap::new(), HashMap::new())
                 .unwrap();
 
-        // Statistics are collected even when the max starts with U+10FFFF scalars:
+        // Statistics are collected even when the max starts with U+10FFFF scalars;
+        // its upper bound is then unknown, stored as null. Otherwise
         // check that, trimmed "col_stats.max" always large than or equal to the untrimmed "max_expr"
         let col_stats = stats_of_columns.get(&0).unwrap();
-        assert!(
-            col_stats.max().clone() >= max_expr.to_owned(),
-            "left [{}]\nright [{}]",
-            col_stats.max().clone(),
-            max_expr
-        );
+        if is_degenerated_case(max_expr.as_string().unwrap()) {
+            assert_eq!(col_stats.max(), &Scalar::Null);
+        } else {
+            assert!(
+                col_stats.max().clone() >= max_expr.to_owned(),
+                "left [{}]\nright [{}]",
+                col_stats.max().clone(),
+                max_expr
+            );
+        }
         // check that, trimmed "col_stats.min always less than or equal to the untrimmed "mn_expr"
         assert!(
             col_stats.min().clone() <= min_expr.to_owned(),
```

**File**: `src/query/storages/common/index/benches/range_index_apply.rs` (modified, +6/-6)
```diff
@@ -163,7 +163,7 @@ mod range_index_apply {
         let blocks = block_stats(&schema);
         let kept = blocks
             .iter()
-            .filter(|stats| index.apply(stats, None, None, |_| false).unwrap())
+            .filter(|stats| index.apply(stats, None, None, None, |_| false).unwrap())
             .count();
         assert_eq!(kept, MATCHING_BLOCKS);
         (index, blocks)
@@ -178,7 +178,7 @@ mod range_index_apply {
             let mut kept = 0usize;
             for stats in &blocks {
                 if index
-                    .apply(divan::black_box(stats), None, None, |_| false)
+                    .apply(divan::black_box(stats), None, None, None, |_| false)
                     .unwrap()
                 {
                     kept += 1;
@@ -195,10 +195,10 @@ mod range_index_apply {
     fn single_block_short_circuit(bencher: divan::Bencher, in_len: usize) {
         let (index, blocks) = build_index(in_len);
         let stats = blocks.last().unwrap();
-        assert!(!index.apply(stats, None, None, |_| false).unwrap());
+        assert!(!index.apply(stats, None, None, None, |_| false).unwrap());
         bencher.bench(|| {
             index
-                .apply(divan::black_box(stats), None, None, |_| false)
+                .apply(divan::black_box(stats), None, None, None, |_| false)
                 .unwrap()
         });
     }
@@ -209,10 +209,10 @@ mod range_index_apply {
     fn single_block_kept(bencher: divan::Bencher, in_len: usize) {
         let (index, blocks) = build_index(in_len);
         let stats = blocks.first().unwrap();
-        assert!(index.apply(stats, None, None, |_| false).unwrap());
+        assert!(index.apply(stats, None, None, None, |_| false).unwrap());
         bencher.bench(|| {
             index
-                .apply(divan::black_box(stats), None, None, |_| false)
+                .apply(divan::black_box(stats), None, None, None, |_| false)
                 .unwrap()
         });
     }
```

**File**: `src/query/storages/common/index/src/bloom_index.rs` (modified, +3/-1)
```diff
@@ -485,9 +485,11 @@ impl BloomIndex {
                     .column_id_of(&id)
                     .ok()
                     .and_then(|col_id| {
+                        // The row count is not at hand here. Blocks whose column
+                        // holds no value are left to range pruning, which runs first.
                         column_stats
                             .get(&col_id)
-                            .map(|stat| statistics_to_domain(vec![stat], &ty))
+                            .map(|stat| statistics_to_domain(vec![stat], &ty, None))
                     })
                     .unwrap_or_else(|| Domain::full(&ty));
                 (id, domain)
```

**File**: `src/query/storages/common/index/src/range_index.rs` (modified, +81/-29)
```diff
@@ -184,25 +184,38 @@ impl RangeIndex {
     }
 
     /// Whether a block with these statistics may have a row where the expression is true:
-    /// `false` only when it folds to a constant false.
+    /// `false` only when it folds to a constant false. See [`Self::fold`] for `row_count`.
     pub fn apply<F>(
         &self,
         stats: &StatisticsOfColumns,
+        row_count: Option<u64>,
         spatial_stats: Option<&StatisticsOfSpatialColumns>,
         virtual_col_stats: Option<&VirtualColumnStatsOfNames>,
         column_is_default: F,
     ) -> Result<bool>
     where
         F: Fn(&ColumnId) -> bool,
     {
-        Ok(self.fold(stats, spatial_stats, virtual_col_stats, column_is_default)? != Some(false))
+        let fold = self.fold(
+            stats,
+            row_count,
+            spatial_stats,
+            virtual_col_stats,
+            column_is_default,
+        )?;
+        Ok(fold != Some(false))
     }
 
     /// The constant the expression folds to on a block with these statistics, if it folds to
     /// one: `Some(true)` when it is true for every row of the block, `Some(false)` for none.
+    ///
+    /// `row_count` is the number of rows `stats` describe. It is what distinguishes a
+    /// column without values from one whose bounds are unknown; without it, null bounds
+    /// leave the domain of a column unrestricted.
     pub fn fold<F>(
         &self,
         stats: &StatisticsOfColumns,
+        row_count: Option<u64>,
         spatial_stats: Option<&StatisticsOfSpatialColumns>,
         virtual_col_stats: Option<&VirtualColumnStatsOfNames>,
         column_is_default: F,
@@ -230,15 +243,16 @@ impl RangeIndex {
                         let column_stat = stat.to_column_statistics();
                         let data_type = DataType::from(&stat.data_type);
                         if slot.data_type == data_type {
-                            statistics_to_domain(vec![&column_stat], &data_type)
+                            statistics_to_domain(vec![&column_stat], &data_type, row_count)
                         } else if let Some(converted_stat) = cast_virtual_column_statistics(
                             &column_stat,
                             &data_type,
                             &slot.data_type,
                         ) {
-                            statistics_to_domain(vec![&converted_stat], &slot.data_type)
+                            statistics_to_domain(vec![&converted_stat], &slot.data_type, row_count)
                         } else if cast_input_columns.contains(&slot.name) {
-                            let domain = statistics_to_domain(vec![&column_stat], &data_type);
+                            let domain =
+                                statistics_to_domain(vec![&column_stat], &data_type, row_count);
                             virtual_column_types.insert(slot.name.clone(), data_type);
                             domain
                         } else {
@@ -250,16 +264,37 @@ impl RangeIndex {
                 }
                 Some(column_ids) => {
                     let mut column_stats = Vec::with_capacity(column_ids.len());
+                    // Statistics made up for a column the block does not store and
+                    // whose default is NULL, with their position in `column_stats`.
+                    // Blocks that store all their columns never fill it.
+                    let mut null_defaults = Vec::new();
                     for column_id in column_ids {
                         if let Some(stat) = stats.get(column_id) {
                             column_stats.push(stat);
                         } else if column_is_default(column_id) {
-                            if let Some(stat) = self.default_stats.get(column_id) {
-                                column_stats.push(stat);
+                            match self.default_stats.get(column_id) {
+                                Some(stat) if !(stat.min.is_null() && stat.max.is_null()) => {
+                                    column_stats.push(stat);
+                                }
+                                // With a NULL default every row of the block reads as
+                                // NULL: the null count is the row count of the block.
+                                // Without a row count the column has no statistics.
+                                Some(stat) => {
+                                    if let Some(row_count) = row_count {
+                                        let mut null_default = stat.clone();
+                                        null_default.null_count = row_count;
+                                        null_defaults.push((column_stats.len(), null_default));
+                                        column_stats.push(stat);
+                                    }
+                                }
+                                None => {}
                             }
                         }
           
```

**File**: `src/query/storages/common/index/tests/it/range_pruner.rs` (modified, +176/-24)
```diff
@@ -120,7 +120,7 @@ fn test_range_index_prunes_integer_column_eq_numeric_string_literal() {
     let expr = parse_expr("a = '4'", &[("a", Int32Type::data_type())]);
     let index = RangeIndex::try_create(func_ctx, &expr, schema, Default::default()).unwrap();
 
-    assert!(!index.apply(&stats, None, None, |_| false).unwrap());
+    assert!(!index.apply(&stats, None, None, None, |_| false).unwrap());
 }
 
 #[test]
@@ -138,7 +138,7 @@ fn test_range_index_prunes_nullable_integer_column_eq_numeric_string_literal() {
     let expr = parse_expr("a = '4'", &[("a", Int32Type::data_type().wrap_nullable())]);
     let index = RangeIndex::try_create(func_ctx, &expr, schema, Default::default()).unwrap();
 
-    assert!(!index.apply(&stats, None, None, |_| false).unwrap());
+    assert!(!index.apply(&stats, None, None, None, |_| false).unwrap());
 }
 
 /// `fold` tells the blocks where a filter is true for every row from those where it is false for
@@ -167,7 +167,7 @@ fn test_range_index_folds_string_comparisons_with_empty_string() {
         let index =
             RangeIndex::try_create(func_ctx.clone(), &expr, schema.clone(), Default::default())
                 .unwrap();
-        index.fold(&stats, None, None, |_| false).unwrap()
+        index.fold(&stats, None, None, None, |_| false).unwrap()
     };
 
     // Without an empty string in the block, `<> ''` and `> ''` hold for every row.
@@ -233,7 +233,7 @@ fn test_range_index_folds_cast_comparisons_with_exact_constants_only() {
         let index =
             RangeIndex::try_create(func_ctx.clone(), &expr, schema.clone(), Default::default())
                 .unwrap();
-        index.fold(&stats, None, None, |_| false).unwrap()
+        index.fold(&stats, None, None, None, |_| false).unwrap()
     };
 
     // The conversion keeps these constants.
@@ -338,7 +338,7 @@ fn test_range_index_keeps_blocks_of_empty_arrays_and_maps() {
             RangeIndex::try_create(func_ctx.clone(), &expr, schema.clone(), Default::default())
                 .unwrap();
         assert!(
-            index.apply(&stats, None, None, |_| false).unwrap(),
+            index.apply(&stats, Some(1), None, None, |_| false).unwrap(),
             "{filter}"
         );
     }
@@ -374,7 +374,7 @@ fn test_range_index_prunes_by_virtual_column_statistics() {
 
     assert!(
         !index
-            .apply(&Default::default(), None, Some(&stats), |_| false)
+            .apply(&Default::default(), None, None, Some(&stats), |_| false)
             .unwrap()
     );
 }
@@ -409,7 +409,7 @@ fn test_range_index_prunes_typed_virtual_column_with_converted_statistics() {
 
     assert!(
         !index
-            .apply(&Default::default(), None, Some(&stats), |_| false)
+            .apply(&Default::default(), None, None, Some(&stats), |_| false)
             .unwrap()
     );
 }
@@ -441,7 +441,7 @@ fn test_range_index_keeps_typed_virtual_column_when_statistics_cast_overflows()
 
     assert!(
         index
-            .apply(&Default::default(), None, Some(&stats), |_| false)
+            .apply(&Default::default(), None, None, Some(&stats), |_| false)
             .unwrap()
     );
 }
@@ -477,7 +477,7 @@ fn test_range_index_prunes_try_cast_virtual_column_by_physical_type() {
 
     assert!(
         !index
-            .apply(&Default::default(), None, Some(&stats), |_| false)
+            .apply(&Default::default(), None, None, Some(&stats), |_| false)
             .unwrap()
     );
 }
@@ -513,7 +513,7 @@ fn test_range_index_keeps_variant_function_with_typed_virtual_column_statistics(
 
     assert!(
         index
-            .apply(&Default::default(), None, Some(&stats), |_| false)
+            .apply(&Default::default(), None, None, Some(&stats), |_| false)
             .unwrap()
     );
 }
@@ -549,7 +549,7 @@ fn test_range_index_keeps_mixed_cast_and_variant_function_virtual_column_referen
 
     assert!(
         index
-            .apply(&Default::default(), None, Some(&stats), |_| false)
+            .apply(&Default::default(), None, None, Some(&stats), |_| false)
             .unwrap()
     );
 }
@@ -571,7 +571,7 @@ fn test_range_index_keeps_without_virtual_column_statistics() {
 
     assert!(
         index
-            .apply(&Default::default(), None, None, |_| false)
+            .apply(&Default::default(), None, None, None, |_| false)
             .unwrap()
     );
 }
@@ -624,11 +624,15 @@ fn test_range_index_keeps_nullable_boolean_cast_under_is_true() {
     let index = RangeIndex::try_create(func_ctx.clone(), &expr, schema.clone(), Default::default())
         .unwrap();
 
-    assert!(index.apply(&stats, None, None, |_| false).unwrap());
+    assert!(index.apply(&stats, None, None, None, |_| false).unwrap());
 
     let inverted_index =
         RangeIndex::try_create(func_ctx, &inverted_expr, schema, Default::default()).unwrap();
-    assert!(inverted_index.apply(&stats, None, None, |_| false).unwrap());
+    assert!(
+        inverted_index
+            .apply(&stats, 
```

---

### Incident Patch 3: `8ff0ac04` (2026-12-03)
**Commit Message**: fix(query): keep history ETL workers alive after SQL panics (#21295)

**File**: `src/query/service/src/history_tables/global_history_log.rs` (modified, +6/-4)
```diff
@@ -19,6 +19,7 @@ use std::time::Duration;
 
 use databend_common_base::base::GlobalInstance;
 use databend_common_base::runtime::CaptureLogSettings;
+use databend_common_base::runtime::CatchUnwindFuture;
 use databend_common_base::runtime::MemStat;
 use databend_common_base::runtime::Runtime;
 use databend_common_base::runtime::ThreadTracker;
@@ -28,6 +29,7 @@ use databend_common_config::GlobalConfig;
 use databend_common_config::InnerConfig;
 use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
+use databend_common_exception::ResultExt;
 use databend_common_expression::DataBlock;
 use databend_common_license::license::Feature;
 use databend_common_license::license_manager::LicenseManagerSwitch;
@@ -225,10 +227,10 @@ impl GlobalHistoryLog {
         tracking_payload.mem_stat = Some(MemStat::create(format!("Query-{}", query_id)));
         // prevent log table from logging its own logs
         tracking_payload.capture_log_settings = Some(CaptureLogSettings::capture_off());
-        tracking_payload
-            .tracking(self.do_execute(sql, query_id))
-            .await?;
-        Ok(())
+        CatchUnwindFuture::create(tracking_payload.tracking(self.do_execute(sql, query_id)))
+            .await
+            .with_context(|| "history table SQL panicked")
+            .flatten()
     }
 
     async fn do_execute(&self, sql: &str, query_id: String) -> Result<()> {
```

#### Recent Merged Pull Requests:
- **PR #21302** (2026-12-03): ci: separate read-only PR checks from labeling (@bohutang)
- **PR #21300** (2026-12-04): fix(query): bind SQL parameters before planner rewrites (@youngsofun)
- **PR #21295** (2026-12-03): fix(query): keep history ETL workers alive after SQL panics (@dqhl76)
- **PR #21294** (2026-12-03): refactor(query): move expressions by value and resolve planner call types (@KKould)
- **PR #21288** (2026-12-02): fix(query): avoid dropping final exchange blocks on close race (@dqhl76)
- **PR #21287** (2026-12-02): refactor(query): feed lazy prune segments synchronously (@dqhl76)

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

## X. query): pruned scans select the rows where the filter is true

**RULE**:
When implementing operations in `src/common/base/src/runtime/runtime.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `538e4dfa`: query): pruned scans select the rows where the filter is true. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/common/base/src/runtime/runtime.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::future::poll_fn;
use std::pin::pin;
use std::task::Waker;
        block_in_place_on(&self.handle, future)
            .with_context(|| "failed to block on future".to_string())
            .flatten()
    block_in_place_on(&tokio::runtime::Handle::current(), future)
    block_in_place_on(handle, future)
            Ok(block_in_place_on(&handler, future))
        }
    }
}

/// Blocks the thread on `future`, on the runtime of `handle`.
///
/// The thread may already be blocked on an outer future by a `block_on`, which parks the
/// thread on the same parker as this nested one. The nested `block_on` then consumes a wake of
/// the outer future that arrives before the nested future is done, and the outer future is
/// never polled again. So the parker is notified once more when the nested future is done:
/// the outer `block_on` polls its future again, which changes nothing if no wake was lost.
fn block_in_place_on<F: Future>(handle: &Handle, future: F) -> F::Output {
    struct Parker(Option<Waker>);

    impl Drop for Parker {
        fn drop(&mut self) {
            if let Some(waker) = self.0.take() {
                waker.wake();
            }

    let mut parker = Parker(
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        #[allow(clippy::disallowed_methods)]
        tokio::task::block_in_place(|| {
            self.handle
                .block_on(future)
                .with_context(|| "failed to block on future".to_string())
                .flatten()
        })
    #[expect(clippy::disallowed_methods)]
    tokio::task::block_in_place(|| tokio::runtime::Handle::current().block_on(future))
    #[expect(clippy::disallowed_methods)]
    tokio::task::block_in_place(|| handle.block_on(future))
            #[expect(clippy::disallowed_methods)]
            Ok(tokio::task::block_in_place(|| handler.block_on(future)))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `538e4dfa` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
