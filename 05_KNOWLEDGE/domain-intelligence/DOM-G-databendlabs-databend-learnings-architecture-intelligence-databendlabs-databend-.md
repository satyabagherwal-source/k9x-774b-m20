# Domain G — Architecture Intelligence: Architecture Intelligence: databendlabs-databend-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs-databend-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T11:19:23.896Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-databendlabs-databend-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs-databend-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T11:19:23.896Z`  
> **Learning ID**: `LEARN-EVO-databendlabs-databend-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from databendlabs-databend-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/databendlabs-databend-learnings.md`  
> **Source**: github ([https://github.com/databendlabs/databend](https://github.com/databendlabs/databend))  
> **Source Version**: `745305c0`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T11:19:16.966Z  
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
> **Harvest Timestamp**: 2026-12-02T11:19:16.961Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `databendlabs/databend`
- **Description**: Data Agent Ready Warehouse : One for  Analytics, Search, AI, Python Sandbox.  — rebuilt from scratch. Unified architecture on your S3.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9513 stars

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
- **Issue #21288** (2026-12-02): **fix(query): avoid dropping final exchange blocks on close race**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  Fixes a silent data-loss TOCTOU race in `ExchangeQueueReceiver::is_closed()` when the last producer enqueues its final block(s) and drops its sender concurrently with `ExchangeRecvTransform` or `HashSendSource` checking for EOF.  - Remove `ExchangeQueueReceiver::is_closed()`, which checked `self.receiver.is_empty() && self.receiver.is_closed()` in two separate steps. - Track `receiver_finished: bool` in `ExchangeRecvTransform`, setting it only when `recv_block()` returns `Ok(None)` (atomic empty-and-closed observation from `async_channel::Receiver::recv`). - Let `HashSendSource` rely directly on `recv_block()` returning `Ok(None)` to finish and close the receiver. - Add concurrent send-and-close regression unit tests for both `ExchangeRecvTransform` and `HashSendSource`, plus a test verifying local input draining after receiver EOF.  ```text main (TOCTOU race — drops final block(s)):   consumer: receiver.is_empty() == true                                            producer: try_send(last_block) -> drop(last_sender)   consumer: receiver.is_closed() == true             -> skips recv_block(), calls receiver.close() (drains & discards last_block) -> Event::Finished  this PR (atomic EOF via recv_block):   consumer: recv_block().await -> Ok(Some(last_block)) -> delivers last_block             recv_block().await -> Ok(None)             -> receiver_finish

- **Issue #21287** (2026-12-02): **refactor(query): feed lazy prune segments synchronously**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  **Simplify:** ```text main:   read:     Vec<SegmentLocation> -> on_init (try_send)     -> async_channel -> LazySegmentReceiverSource (AsyncSourcer)   mutation: Vec<SegmentLocation> -> GlobalIORuntime::spawn -> async_channel -> LazySegmentReceiverSource (AsyncSourcer)  this PR:   Vec<SegmentLocation> -> LazySegmentQueue -> LazySegmentReceiverSource (SyncSource) ```  ## Tests  - [x] Unit Test - [ ] Logic Test - [x] Benchmark Test - [ ] No Test - _Explain why_  ## Type of change  - [ ] Bug fix - [ ] Feature or behavior change - [x] Performance improvement - [x] Refactor or cleanup - [ ] Tests, CI, or build - [ ] Dependency or tooling update - [ ] Documentation - [ ] Other — describe in Summary  ## Compatibility  - [ ] Breaking change — describe the impact and migration in Summary  ## Harden Review  Before merge, review the PR using the [Harden skill](https://github.com/evotai/evot-skills/blob/main/skills/harden/SKILL.md). Record the result below.  - [x] Passed (no open P0 or P1 issues) - Models: claude-fable-5-2, gpt-6.2-astra  ## AI assistance  - AI usage: An AI coding agent drafted the `LazySegmentReceiverSource` refactor, unit tests, and local release A/B benchmark script. - Responsible human: @dqhl76 - [x] The responsible human has read every line of this diff and can explain each change  <!-- Reviewable:start --> - - - This change is [<img src="https://reviewable.io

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

### Incident Patch 1: `745305c0` (2026-12-02)
**Commit Message**: fix(query): pin partition keys to the session time zone (#21212)

* fix(query): reject session-dependent partition keys

Partition values were computed in the writer's session, mainly its time
zone, and compared in the reader's, so filtered reads, UPDATE and DELETE
could miss rows. PARTITION BY now rejects keys that depend on session
settings, and time functions accept an explicit time zone argument, such
as to_yyyymmdd(ts, 'UTC'). DATE overloads of calendar functions no longer
count as session dependent.

Tables defined before this check keep their keys; pruning skips the
session-dependent ones.

Fixes #21165

* fix(query): allow variant path partition keys

Only the variant functions that read the session are context dependent, map access is allowed in partition keys, and the cast check follows the evaluator's nullable and variant cast dispatch.

* fix(query): pin partition keys to the session time zone

Instead of rejecting time functions of a TIMESTAMP that read the session
time zone, PARTITION BY rewrites them into their overloads with the time
zone of the session that defines the key, such as to_date(ts) into
to_date(ts, 'Asia/Shanghai'). CAST(ts AS DATE) and date_trunc(unit,

**File**: `src/query/expression/src/cast_plan.rs` (modified, +20/-0)
```diff
@@ -136,6 +136,26 @@ impl CastPlan {
         }
     }
 
+    /// Whether partition keys can use this cast across sessions. Keep composite
+    /// conversions conservative until their context independence is established.
+    pub(crate) fn is_context_independent(&self, registry: &FunctionRegistry) -> bool {
+        match &self.step {
+            // A NULL cast does not read the function context.
+            CastStep::Identity | CastStep::Null => true,
+            CastStep::Function { call, value_call } => {
+                !registry.is_context_dependent(&call.id)
+                    && !registry.is_context_dependent(&value_call.id)
+            }
+            CastStep::Nullable(inner)
+            | CastStep::FromNullable(inner)
+            | CastStep::ToNullable(inner) => inner.is_context_independent(registry),
+            CastStep::Chain(steps) => steps
+                .iter()
+                .all(|step| step.is_context_independent(registry)),
+            _ => false,
+        }
+    }
+
     /// Whether the step runs a function that returns NULL for some non-NULL values, to a
     /// destination that is not nullable, so that a NULL is an error.
     pub fn rejects_null(&self) -> bool {
```

**File**: `src/query/expression/src/expression.rs` (modified, +29/-0)
```diff
@@ -24,7 +24,9 @@ use enum_as_inner::EnumAsInner;
 use serde::Deserialize;
 use serde::Serialize;
 
+use crate::FunctionKind;
 use crate::Symbol;
+use crate::cast_plan::resolve_cast_plan;
 use crate::function::Function;
 use crate::function::FunctionID;
 use crate::function::FunctionRegistry;
@@ -979,6 +981,33 @@ impl<Index: ColumnIndex> Expr<Index> {
         }
     }
 
+    /// Whether this expression can be compared across function contexts.
+    /// Unknown dispatch (such as composite casts) is conservatively not trusted.
+    #[recursive::recursive]
+    pub fn is_context_independent(&self, registry: &FunctionRegistry) -> bool {
+        match self {
+            Expr::ColumnRef(_) | Expr::Constant(_) => true,
+            Expr::Cast(cast) => {
+                resolve_cast_plan(cast.expr.data_type(), &cast.dest_type, registry)
+                    .is_some_and(|plan| plan.is_context_independent(registry))
+                    && cast.expr.is_context_independent(registry)
+            }
+            Expr::FunctionCall(call) => {
+                registry
+                    .get_property(&call.function.signature.name)
+                    .is_some_and(|property| {
+                        property.kind == FunctionKind::Scalar && !property.non_deterministic
+                    })
+                    && !registry.is_context_dependent(&call.id)
+                    && call
+                        .args
+                        .iter()
+                        .all(|arg| arg.is_context_independent(registry))
+            }
+            Expr::LambdaFunctionCall(_) => false,
+        }
+    }
+
     pub fn is_deterministic(&self, registry: &FunctionRegistry) -> bool {
         struct Deterministic<'a> {
             non_deterministic: bool,
```

**File**: `src/query/functions/src/scalars/mod.rs` (modified, +2/-1)
```diff
@@ -55,7 +55,8 @@ pub use string::ALL_STRING_FUNC_NAMES;
 pub use string::PURE_STRING_FUNC_NAMES;
 
 pub fn register(registry: &mut FunctionRegistry) {
-    registry.register_context_dependent(variant::register);
+    // Only the variant functions that read the session are context dependent.
+    variant::register(registry);
     databend_functions_scalar_decimal::register_decimal_minus(registry);
     arithmetic::register(registry);
     // register basic arithmetic operation (+ - * / %)
```

**File**: `src/query/functions/src/scalars/timestamp/src/date_extract.rs` (modified, +102/-22)
```diff
@@ -45,6 +45,7 @@ use databend_common_timezone::wall_clock_is_monotonic;
 
 use crate::fixed_offset::FixedOffset;
 use crate::fixed_offset::local_dates;
+use crate::timezone_arg::register_timestamp_with_timezone;
 
 /// Projection of a timestamp onto a calendar number, such as `to_year`.
 pub(super) trait ToNumber {
@@ -90,12 +91,19 @@ fn timestamp_to_u32_domain<T: ToNumber<Output = u32>>(
     ctx: &FunctionContext,
     domain: &SimpleDomain<i64>,
 ) -> FunctionDomain<UInt32Type> {
-    if !tz_wall_clock_single_segment(&ctx.tz, domain.min, domain.max) {
+    timestamp_to_u32_domain_in::<T>(&ctx.tz, domain)
+}
+
+fn timestamp_to_u32_domain_in<T: ToNumber<Output = u32>>(
+    tz: &Tz,
+    domain: &SimpleDomain<i64>,
+) -> FunctionDomain<UInt32Type> {
+    if !tz_wall_clock_single_segment(tz, domain.min, domain.max) {
         return FunctionDomain::Full;
     }
     FunctionDomain::Domain(SimpleDomain {
-        min: ToNumberImpl::eval_timestamp::<T>(domain.min, &ctx.tz),
-        max: ToNumberImpl::eval_timestamp::<T>(domain.max, &ctx.tz),
+        min: ToNumberImpl::eval_timestamp::<T>(domain.min, tz),
+        max: ToNumberImpl::eval_timestamp::<T>(domain.max, tz),
     })
 }
 
@@ -413,7 +421,7 @@ pub(super) fn register(registry: &mut FunctionRegistry) {
         );
     }
 
-    // date
+    // date: calendar fields of a DATE do not depend on the session.
     registry.register_passthrough_nullable_1_arg::<DateType, UInt32Type, _>(
         "to_yyyymm",
         date_to_u32_domain::<ToYYYYMM>,
@@ -493,7 +501,31 @@ pub(super) fn register(registry: &mut FunctionRegistry) {
             ToNumberImpl::eval_date::<ToWeekOfYear>(val)
         }),
     );
-    // timestamp
+    // timestamp: seconds since the epoch are read from UTC microseconds, not the session.
+    registry.register_1_arg::<TimestampType, Int64Type, _>(
+        "to_unix_timestamp",
+        |_, _| FunctionDomain::Full,
+        |val, _| val.div_euclid(MICROS_PER_SEC),
+    );
+    registry.register_1_arg::<TimestampType, Float64Type, _>(
+        "epoch",
+        |_, domain| {
+            FunctionDomain::Domain(SimpleDomain::<F64> {
+                min: (domain.min as f64 / 1_000_000f64).into(),
+                max: (domain.max as f64 / 1_000_000f64).into(),
+            })
+        },
+        |val, _| (val as f64 / 1_000_000f64).into(),
+    );
+
+    // timestamp: calendar fields are read in the session time zone.
+    registry.register_context_dependent(register_timestamp);
+
+    // timestamp with an explicit time zone
+    register_with_timezone(registry);
+}
+
+fn register_timestamp(registry: &mut FunctionRegistry) {
     registry.register_1_arg::<TimestampType, UInt32Type, _>(
         "to_yyyymm",
         timestamp_to_u32_domain::<ToYYYYMM>,
@@ -582,23 +614,6 @@ pub(super) fn register(registry: &mut FunctionRegistry) {
         |_, _| FunctionDomain::Full,
         |val, ctx| ToNumberImpl::eval_timestamp::<ToWeekOfYear>(val, &ctx.func_ctx.tz),
     );
-    registry.register_1_arg::<TimestampType, Int64Type, _>(
-        "to_unix_timestamp",
-        |_, _| FunctionDomain::Full,
-        |val, _| val.div_euclid(MICROS_PER_SEC),
-    );
-
-    registry.register_1_arg::<TimestampType, Float64Type, _>(
-        "epoch",
-        |_, domain| {
-            FunctionDomain::Domain(SimpleDomain::<F64> {
-                min: (domain.min as f64 / 1_000_000f64).into(),
-                max: (domain.max as f64 / 1_000_000f64).into(),
-            })
-        },
-        |val, _| (val as f64 / 1_000_000f64).into(),
-    );
-
     registry.register_passthrough_nullable_1_arg::<TimestampType, UInt8Type, _>(
         "to_hour",
         |_, _| FunctionDomain::Full,
@@ -616,6 +631,71 @@ pub(super) fn register(registry: &mut FunctionRegistry) {
     );
 }
 
+/// to_*(timestamp, time_zone) -> number
+fn register_with_timezone(registry: &mut FunctionRegistry) {
+    register_timestamp_with_timezone::<UInt32Type, _, _>(
+        registry,
+        "to_yyyymm",
+        timestamp_to_u32_domain_in::<ToYYYYMM>,
+        eval_number::<ToYYYYMM>,
+    );
+    register_timestamp_with_timezone::<UInt32Type, _, _>(
+        registry,
+        "to_yyyymmdd",
+        timestamp_to_u32_domain_in::<ToYYYYMMDD>,
+        eval_number::<ToYYYYMMDD>,
+    );
+
+    macro_rules! register_full_domain {
+        ($($name:literal => $output:ty, $field:ty;)*) => {
+            $(register_timestamp_with_timezone::<$output, _, _>(
+                registry,
+                $name,
+                |_, _| FunctionDomain::Full,
+                eval_number::<$field>,
+            );)*
+        };
+    }
+    register_full_domain! {
+        "to_yyyymmddhh" => UInt64Type, ToYYYYMMDDHH;
+        "to_yyyymmddhhmmss" => UInt64Type, ToYYYYMMDDHHMMSS;
+        "to_year" => UInt16Type, ToYear;
+        "to_iso_year" => UInt16Type, ToISOYear;
+        "to_quarter" => UInt8Type, ToQuarter;
+        "to_month" => UInt8Type, ToMonth;
+        "to_day_of_year" => UInt16Type, ToDay
```

**File**: `src/query/functions/src/scalars/timestamp/src/date_round.rs` (modified, +146/-73)
```diff
@@ -32,6 +32,7 @@ use databend_common_expression::types::date::check_date;
 use databend_common_expression::types::date::clamp_date;
 use databend_common_expression::types::date::date_from_days;
 use databend_common_expression::types::number::Int64Type;
+use databend_common_expression::types::number::SimpleDomain;
 use databend_common_expression::types::timestamp::MICROS_PER_SEC;
 use databend_common_expression::types::timestamp::TIMESTAMP_MAX;
 use databend_common_expression::types::timestamp::TIMESTAMP_MIN;
@@ -43,8 +44,10 @@ use databend_common_timezone::fast_utc_from_local;
 
 use crate::date_arithmetic::last_day_of_year_month;
 use crate::date_extract::calendar_monotonicity;
+use crate::date_extract::tz_wall_clock_single_segment;
 use crate::fixed_offset::FixedOffset;
 use crate::fixed_offset::MICROS_PER_DAY;
+use crate::timezone_arg::register_timestamp_with_timezone;
 
 #[derive(Clone, Copy)]
 enum Round {
@@ -336,7 +339,7 @@ pub(super) fn register(registry: &mut FunctionRegistry) {
         );
     }
 
-    // timestamp -> timestamp
+    // timestamp -> timestamp, in the session time zone
     register_timestamp_round(registry, "to_start_of_second", Round::Second);
     register_timestamp_round(registry, "to_start_of_minute", Round::Minute);
     register_timestamp_round(registry, "to_start_of_five_minutes", Round::FiveMinutes);
@@ -349,34 +352,39 @@ pub(super) fn register(registry: &mut FunctionRegistry) {
     register_timestamp_round(registry, "to_start_of_hour", Round::Hour);
     register_timestamp_round(registry, "to_start_of_day", Round::Day);
     register_timestamp_round(registry, "time_slot", Round::TimeSlot);
-    crate::date_time_slice::register(registry);
+    // Its DATE overloads read week_start.
+    registry.register_context_dependent(crate::date_time_slice::register);
 
     // date | timestamp -> date
     registry.register_aliases("to_monday", &["to_start_of_iso_week"]);
-    rounder_functions_helper::<ToLastMonday>(registry, "to_monday");
+    rounder_functions_helper_with_timezone::<ToLastMonday>(registry, "to_monday");
+    // The second argument of `to_start_of_week` is the week mode, not a time zone.
     rounder_functions_helper::<ToLastSunday>(registry, "to_start_of_week");
-    rounder_functions_helper::<ToStartOfMonth>(registry, "to_start_of_month");
-    rounder_functions_helper::<ToStartOfQuarter>(registry, "to_start_of_quarter");
-    rounder_functions_helper::<ToStartOfYear>(registry, "to_start_of_year");
-    rounder_functions_helper::<ToStartOfISOYear>(registry, "to_start_of_iso_year");
-    rounder_functions_helper::<ToLastOfWeek>(registry, "to_last_of_week");
-    rounder_functions_helper::<ToLastOfMonth>(registry, "to_last_of_month");
-    rounder_functions_helper::<ToLastOfQuarter>(registry, "to_last_of_quarter");
-    rounder_functions_helper::<ToLastOfYear>(registry, "to_last_of_year");
-    rounder_functions_helper::<ToPreviousMonday>(registry, "to_previous_monday");
-    rounder_functions_helper::<ToPreviousTuesday>(registry, "to_previous_tuesday");
-    rounder_functions_helper::<ToPreviousWednesday>(registry, "to_previous_wednesday");
-    rounder_functions_helper::<ToPreviousThursday>(registry, "to_previous_thursday");
-    rounder_functions_helper::<ToPreviousFriday>(registry, "to_previous_friday");
-    rounder_functions_helper::<ToPreviousSaturday>(registry, "to_previous_saturday");
-    rounder_functions_helper::<ToPreviousSunday>(registry, "to_previous_sunday");
-    rounder_functions_helper::<ToNextMonday>(registry, "to_next_monday");
-    rounder_functions_helper::<ToNextTuesday>(registry, "to_next_tuesday");
-    rounder_functions_helper::<ToNextWednesday>(registry, "to_next_wednesday");
-    rounder_functions_helper::<ToNextThursday>(registry, "to_next_thursday");
-    rounder_functions_helper::<ToNextFriday>(registry, "to_next_friday");
-    rounder_functions_helper::<ToNextSaturday>(registry, "to_next_saturday");
-    rounder_functions_helper::<ToNextSunday>(registry, "to_next_sunday");
+    rounder_functions_helper_with_timezone::<ToStartOfMonth>(registry, "to_start_of_month");
+    rounder_functions_helper_with_timezone::<ToStartOfQuarter>(registry, "to_start_of_quarter");
+    rounder_functions_helper_with_timezone::<ToStartOfYear>(registry, "to_start_of_year");
+    rounder_functions_helper_with_timezone::<ToStartOfISOYear>(registry, "to_start_of_iso_year");
+    rounder_functions_helper_with_timezone::<ToLastOfWeek>(registry, "to_last_of_week");
+    rounder_functions_helper_with_timezone::<ToLastOfMonth>(registry, "to_last_of_month");
+    rounder_functions_helper_with_timezone::<ToLastOfQuarter>(registry, "to_last_of_quarter");
+    rounder_functions_helper_with_timezone::<ToLastOfYear>(registry, "to_last_of_year");
+    rounder_functions_helper_with_timezone::<ToPreviousMonday>(registry, "to_previous_monday");
+    rounder_functions_helper_with_timezone::<ToPreviousTuesday>(registry, "to_previous_tuesday");
+    rounder_functions_helper
```

**File**: `src/query/functions/src/scalars/timestamp/src/datetime.rs` (modified, +28/-3)
```diff
@@ -88,6 +88,7 @@ use crate::date_conversion::calc_date_to_timestamp;
 use crate::date_format::pg_format_to_strftime;
 use crate::fixed_offset::local_dates;
 use crate::interval::civil_date_to_days;
+use crate::timezone_arg::register_timestamp_with_timezone;
 
 const MONTHS_PER_YEAR: i64 = 12;
 const YEARS_PER_CENTURY: i64 = 100;
@@ -121,7 +122,7 @@ pub fn register(registry: &mut FunctionRegistry) {
 
     // cast([date | timestamp] AS [uint8 | int8 | ...])
     // to_[uint8 | int8 | ...]([date | timestamp])
-    registry.register_context_dependent(crate::date_extract::register_cast);
+    crate::date_extract::register_cast(registry);
 
     // [add | subtract]_[years | months | days | hours | minutes | seconds]([date | timestamp], number)
     // date_[add | sub]([year | quarter | month | week | day | hour | minute | second], [date | timestamp], number)
@@ -136,10 +137,11 @@ pub fn register(registry: &mut FunctionRegistry) {
     crate::date_conversion::register_real_time_functions(registry);
 
     // to_*([date | timestamp]) -> number
-    registry.register_context_dependent(crate::date_extract::register);
+    // Only the overloads that read the session are registered as context dependent.
+    crate::date_extract::register(registry);
 
     // to_*([date | timestamp]) -> [date | timestamp]
-    registry.register_context_dependent(crate::date_round::register);
+    crate::date_round::register(registry);
 
     // [date | timestamp] +/- number
     registry.register_context_dependent(crate::date_arithmetic::register_timestamp_add_sub);
@@ -153,6 +155,9 @@ pub fn register(registry: &mut FunctionRegistry) {
     register_date_from_parts(registry);
     registry.register_context_dependent(register_timestamp_from_parts);
     registry.register_context_dependent(register_timestamp_tz_from_parts);
+
+    // to_date(timestamp, time_zone)
+    register_timestamp_to_date_with_timezone(registry);
 }
 
 /// The casts between dates, timestamps and their numeric and string forms.
@@ -1166,6 +1171,26 @@ fn timestamp_domain_to_date_domain(
     })
 }
 
+fn register_timestamp_to_date_with_timezone(registry: &mut FunctionRegistry) {
+    register_timestamp_with_timezone::<DateType, _, _>(
+        registry,
+        "to_date",
+        |tz, domain| {
+            if !wall_clock_is_monotonic(tz, domain.min, domain.max) {
+                return FunctionDomain::MayThrow;
+            }
+            let (Ok(min), Ok(max)) = (
+                timestamp_to_date_days(domain.min, tz),
+                timestamp_to_date_days(domain.max, tz),
+            ) else {
+                return FunctionDomain::MayThrow;
+            };
+            FunctionDomain::Domain(SimpleDomain { min, max })
+        },
+        timestamp_to_date_days,
+    );
+}
+
 fn timestamp_to_date_days(value: i64, tz: &Tz) -> Result<i32, String> {
     let components = components_from_timestamp(value, tz);
     days_from_components(components.year, components.month, components.day)
```

**File**: `src/query/functions/src/scalars/timestamp/src/lib.rs` (modified, +3/-0)
```diff
@@ -31,6 +31,9 @@ mod date_round;
 mod date_time_slice;
 mod fixed_offset;
 mod timestamp_ntz;
+mod timezone_arg;
+
+pub use timezone_arg::TIMEZONE_ARGUMENT_FUNCTIONS;
 
 pub mod datetime;
 pub mod interval;
```

**File**: `src/query/functions/src/scalars/timestamp/src/timezone_arg.rs` (added, +168/-0)
```diff
@@ -0,0 +1,168 @@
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
+//! Overloads such as `to_yyyymmdd(ts, 'Asia/Shanghai')`, which read the time zone from
+//! their last argument instead of the session. Their results do not depend on the
+//! session, so they can be used as partition keys.
+
+use chrono_tz::Tz;
+use databend_common_expression::EvalContext;
+use databend_common_expression::FunctionDomain;
+use databend_common_expression::FunctionRegistry;
+use databend_common_expression::Value;
+use databend_common_expression::types::ArgType;
+use databend_common_expression::types::StringType;
+use databend_common_expression::types::TimestampType;
+use databend_common_expression::types::number::SimpleDomain;
+use databend_common_expression::types::string::StringDomain;
+use databend_common_expression::vectorize_with_builder_1_arg;
+use databend_common_expression::vectorize_with_builder_2_arg;
+
+/// Functions registered with a `(timestamp, time_zone)` overload by
+/// [`register_timestamp_with_timezone`], by canonical name.
+pub const TIMEZONE_ARGUMENT_FUNCTIONS: &[&str] = &[
+    "to_date",
+    // date_extract
+    "to_yyyymm",
+    "to_yyyymmdd",
+    "to_yyyymmddhh",
+    "to_yyyymmddhhmmss",
+    "to_year",
+    "to_iso_year",
+    "to_quarter",
+    "to_month",
+    "to_day_of_year",
+    "to_day_of_month",
+    "to_day_of_week",
+    "dayofweek",
+    "yearweek",
+    "millennium",
+    "to_week_of_year",
+    "to_hour",
+    "to_minute",
+    "to_second",
+    // date_round
+    "to_start_of_second",
+    "to_start_of_minute",
+    "to_start_of_five_minutes",
+    "to_start_of_ten_minutes",
+    "to_start_of_fifteen_minutes",
+    "to_start_of_hour",
+    "to_start_of_day",
+    "time_slot",
+    "to_monday",
+    "to_start_of_month",
+    "to_start_of_quarter",
+    "to_start_of_year",
+    "to_start_of_iso_year",
+    "to_last_of_week",
+    "to_last_of_month",
+    "to_last_of_quarter",
+    "to_last_of_year",
+    "to_previous_monday",
+    "to_previous_tuesday",
+    "to_previous_wednesday",
+    "to_previous_thursday",
+    "to_previous_friday",
+    "to_previous_saturday",
+    "to_previous_sunday",
+    "to_next_monday",
+    "to_next_tuesday",
+    "to_next_wednesday",
+    "to_next_thursday",
+    "to_next_friday",
+    "to_next_saturday",
+    "to_next_sunday",
+];
+
+/// Register `name(Timestamp, String)`, which evaluates `eval` in the time zone named by
+/// the second argument.
+///
+/// `calc_domain` is used only when that argument is a valid constant. Callers register it
+/// outside `register_context_dependent`, since it does not read the session, and list
+/// `name` in [`TIMEZONE_ARGUMENT_FUNCTIONS`].
+pub(crate) fn register_timestamp_with_timezone<O, D, E>(
+    registry: &mut FunctionRegistry,
+    name: &str,
+    calc_domain: D,
+    eval: E,
+) where
+    O: ArgType,
+    D: Fn(&Tz, &SimpleDomain<i64>) -> FunctionDomain<O> + Copy + Send + Sync + 'static,
+    E: Fn(i64, &Tz) -> Result<O::Scalar, String> + Copy + Send + Sync + 'static,
+{
+    registry.register_passthrough_nullable_2_arg::<TimestampType, StringType, O, _, _>(
+        name,
+        move |_, domain, tz| match constant_timezone(tz) {
+            Some(tz) => calc_domain(&tz, domain),
+            None => FunctionDomain::MayThrow,
+        },
+        move |ts, tz, ctx| eval_with_timezone::<O, E>(ts, tz, ctx, eval),
+    );
+}
+
+/// The time zone named by a constant argument.
+pub(crate) fn constant_timezone(domain: &StringDomain) -> Option<Tz> {
+    (domain.max.as_ref() == Some(&domain.min))
+        .then(|| domain.min.parse().ok())
+        .flatten()
+}
+
+fn eval_with_timezone<O, E>(
+    ts: Value<TimestampType>,
+    tz: Value<StringType>,
+    ctx: &mut EvalContext,
+    eval: E,
+) -> Value<O>
+where
+    O: ArgType,
+    E: Fn(i64, &Tz) -> Result<O::Scalar, String> + Copy + Send + Sync,
+{
+    // A constant time zone is parsed once.
+    if let Value::Scalar(name) = &tz
+        && let Ok(tz) = name.parse::<Tz>()
+    {
+        return vectorize_with_builder_1_arg::<TimestampType, O>(move |ts, output, ctx| {
+            push_result::<O>(eval(ts, &tz), output, ctx)
+        })(ts, ctx);
+    }
+
+    vectorize_with_builder_2_arg::<TimestampType, StringType, O>(move |ts, tz, output, ctx| {
+        if let Some(validity) = &ctx.validity
+            && !validity.get_bit(O::builder_len(output))
+        {
+            O::push_default(output);
+            
```

---

### Incident Patch 2: `365e2810` (2026-12-02)
**Commit Message**: fix(query): avoid dropping final exchange blocks on close race (#21288)

**File**: `src/query/service/src/servers/flight/v1/exchange/broadcast_recv_transform.rs` (modified, +163/-4)
```diff
@@ -44,6 +44,9 @@ pub struct ExchangeRecvTransform {
     id: NodeIndex,
     tasks: SyncTaskSet,
     receiver: Arc<ExchangeQueueReceiver>,
+    /// Set only after `recv_block()` returns `Ok(None)`, avoiding any race between
+    /// checking empty and closed on the underlying channel.
+    receiver_finished: bool,
     handle: Option<SyncTaskHandle<'static, Result<Option<DataBlock>>>>,
     coalescer: BlockCoalescer,
 }
@@ -59,6 +62,7 @@ impl ExchangeRecvTransform {
         let output = OutputPort::create();
         let processor = ProcessorPtr::create(Box::new(Self {
             receiver,
+            receiver_finished: false,
             input: input.clone(),
             output: output.clone(),
             tasks: SyncTaskSet::new(worker_id, waker),
@@ -85,6 +89,7 @@ impl Processor for ExchangeRecvTransform {
         if self.output.is_finished() {
             self.input.finish();
             self.receiver.close();
+            self.receiver_finished = true;
 
             return Ok(Event::Finished);
         }
@@ -99,21 +104,24 @@ impl Processor for ExchangeRecvTransform {
                 return Ok(Event::NeedConsume);
             }
 
-            if self.handle.is_none() && !self.receiver.is_closed() {
+            if self.handle.is_none() && !self.receiver_finished {
                 let receiver = self.receiver.clone();
                 let recv_fut = Box::pin(async move { receiver.recv_block().await });
                 self.handle = Some(self.tasks.spawn(self.id, recv_fut));
             }
 
             if let Some(mut handle) = self.handle.take() {
                 match handle.poll(matches!(cause, EventCause::Other)) {
-                    Poll::Ready(Ok(None)) => {}
+                    Poll::Ready(Ok(None)) => {
+                        self.receiver_finished = true;
+                    }
                     Poll::Ready(Ok(Some(data_block))) => {
                         self.coalescer.push(data_block)?;
                         continue;
                     }
                     Poll::Ready(Err(cause)) => {
                         self.receiver.close();
+                        self.receiver_finished = true;
                         return Err(cause);
                     }
                     Poll::Pending => {
@@ -128,7 +136,7 @@ impl Processor for ExchangeRecvTransform {
                 continue;
             }
 
-            if self.input.is_finished() && self.handle.is_none() {
+            if self.input.is_finished() && self.receiver_finished {
                 if self.coalescer.flush()? {
                     continue;
                 }
@@ -146,8 +154,9 @@ impl Processor for ExchangeRecvTransform {
     fn details_status(&self) -> Option<String> {
         let (coalescing_rows, coalescing_bytes) = self.coalescer.buffered();
         Some(format!(
-            "handle_pending={}, coalescing_rows={}, coalescing_bytes={}",
+            "handle_pending={}, receiver_finished={}, coalescing_rows={}, coalescing_bytes={}",
             self.handle.is_some(),
+            self.receiver_finished,
             coalescing_rows,
             coalescing_bytes,
         ))
@@ -157,3 +166,153 @@ impl Processor for ExchangeRecvTransform {
         self.id = id;
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use std::sync::Barrier;
+
+    use databend_common_base::runtime::Thread;
+    use databend_common_expression::DataSchema;
+    use databend_common_expression::FromData;
+    use databend_common_expression::types::UInt64Type;
+    use databend_common_pipeline::core::WakeCallback;
+    use databend_common_pipeline::core::port::connect;
+    use petgraph::stable_graph::NodeIndex;
+
+    use super::*;
+    use crate::servers::flight::v1::network::inbound::ExchangeReceiveChannels;
+    use crate::servers::flight::v1::network::outbound::BlockSender;
+    use crate::servers::flight::v1::network::outbound::create_local_block_senders;
+
+    struct ThreadWake(std::thread::Thread);
+
+    impl WakeCallback for ThreadWake {
+        fn wake(&self, _id: NodeIndex, _worker_id: usize) -> Result<()> {
+            self.0.unpark();
+            Ok(())
+        }
+    }
+
+    fn block_of(value: u64) -> DataBlock {
+        DataBlock::new_from_columns(vec![UInt64Type::from_data(vec![value])])
+    }
+
+    fn drain_transform(item: &PipeItem, downstream: &Arc<InputPort>) -> Result<usize> {
+        let mut total_rows = 0;
+        let mut cause = EventCause::Other;
+        loop {
+            downstream.set_need_data();
+            // SAFETY: ports are connected and this test drives the processor exclusively.
+            match unsafe { item.processor.event(cause)? } {
+                Event::NeedConsume => {
+                    assert!(downstream.has_data());
+                    let block = downstream.pull_data().unwrap()?;
+                    total_rows += block.num_rows();
+                    cause = EventCause::Output(0);
+                }
+                Event::NeedData => {
+            
```

**File**: `src/query/service/src/servers/flight/v1/exchange/hash_send_source.rs` (modified, +89/-7)
```diff
@@ -78,7 +78,7 @@ impl Processor for HashSendSource {
             return Ok(Event::NeedConsume);
         }
 
-        if self.handle.is_none() && !self.receiver.is_closed() {
+        if self.handle.is_none() {
             let receiver = self.receiver.clone();
             let recv_fut = Box::pin(async move { receiver.recv_block().await });
             self.handle = Some(self.tasks.spawn(self.id, recv_fut));
@@ -88,6 +88,7 @@ impl Processor for HashSendSource {
             match handle.poll(matches!(cause, EventCause::Other)) {
                 Poll::Ready(Ok(None)) => {
                     self.output.finish();
+                    self.receiver.close();
                     return Ok(Event::Finished);
                 }
                 Poll::Ready(Ok(Some(data_block))) => {
@@ -104,16 +105,97 @@ impl Processor for HashSendSource {
             };
         }
 
-        if self.handle.is_none() {
-            self.output.finish();
-            self.receiver.close();
-            return Ok(Event::Finished);
-        }
-
         Ok(Event::NeedData)
     }
 
     fn set_id(&mut self, id: NodeIndex) {
         self.id = id;
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use std::sync::Barrier;
+
+    use databend_common_base::runtime::Thread;
+    use databend_common_expression::DataSchema;
+    use databend_common_expression::FromData;
+    use databend_common_expression::types::UInt64Type;
+    use databend_common_pipeline::core::InputPort;
+    use databend_common_pipeline::core::WakeCallback;
+    use databend_common_pipeline::core::port::connect;
+    use petgraph::stable_graph::NodeIndex;
+
+    use super::*;
+    use crate::servers::flight::v1::network::inbound::ExchangeReceiveChannels;
+    use crate::servers::flight::v1::network::outbound::BlockSender;
+    use crate::servers::flight::v1::network::outbound::create_local_block_senders;
+
+    struct ThreadWake(std::thread::Thread);
+
+    impl WakeCallback for ThreadWake {
+        fn wake(&self, _id: NodeIndex, _worker_id: usize) -> Result<()> {
+            self.0.unpark();
+            Ok(())
+        }
+    }
+
+    fn block_of(value: u64) -> DataBlock {
+        DataBlock::new_from_columns(vec![UInt64Type::from_data(vec![value])])
+    }
+
+    #[test]
+    fn test_hash_send_source_concurrent_send_and_close_drops_no_blocks() -> Result<()> {
+        let schema = Arc::new(DataSchema::empty());
+        for iter in 0..500u64 {
+            let channels = ExchangeReceiveChannels::new(1);
+            let senders = create_local_block_senders(&channels);
+            let receiver = ExchangeQueueReceiver::create(&schema, channels.receivers[0].clone());
+            drop(channels);
+
+            let waker = ExecutorWaker::create();
+            waker.bind(Arc::new(ThreadWake(std::thread::current())));
+            let item = HashSendSource::create_item(0, receiver, waker);
+            let downstream = InputPort::create();
+            // SAFETY: ports are connected before driving the processor.
+            unsafe {
+                connect(&downstream, &item.outputs_port[0]);
+            }
+
+            let barrier = Arc::new(Barrier::new(2));
+            let producer_barrier = barrier.clone();
+            let producer = Thread::spawn(move || {
+                producer_barrier.wait();
+                futures::executor::block_on(async {
+                    senders[0].send_block(block_of(iter)).await.unwrap();
+                    senders[0].send_block(block_of(iter + 1)).await.unwrap();
+                });
+                drop(senders);
+            });
+
+            barrier.wait();
+            let mut total_rows = 0;
+            let mut cause = EventCause::Other;
+            loop {
+                downstream.set_need_data();
+                // SAFETY: ports are connected and this test drives the processor exclusively.
+                match unsafe { item.processor.event(cause)? } {
+                    Event::NeedConsume => {
+                        assert!(downstream.has_data());
+                        total_rows += downstream.pull_data().unwrap()?.num_rows();
+                        cause = EventCause::Output(0);
+                    }
+                    Event::NeedData => {
+                        std::thread::park();
+                        cause = EventCause::Other;
+                    }
+                    Event::Finished => break,
+                    other => panic!("unexpected HashSendSource event: {other:?}"),
+                }
+            }
+            producer.join().unwrap();
+            assert_eq!(total_rows, 2, "dropped block on iteration {iter}");
+        }
+        Ok(())
+    }
+}
```

**File**: `src/query/service/src/servers/flight/v1/network/inbound/exchange_queue.rs` (modified, +0/-7)
```diff
@@ -149,11 +149,6 @@ impl ExchangeQueueReceiver {
         close_queue(&self.receiver);
     }
 
-    /// Whether no queued blocks remain and no more can arrive.
-    pub fn is_closed(&self) -> bool {
-        self.receiver.is_empty() && self.receiver.is_closed()
-    }
-
     /// Wait for the next block, returning `None` after the queue is drained and closed.
     pub async fn recv_block(&self) -> Result<Option<DataBlock>, ErrorCode> {
         match self.receiver.recv().await {
@@ -280,7 +275,6 @@ mod tests {
             senders[0].send_block(DataBlock::empty()).await.unwrap();
             drop(senders);
 
-            assert!(!receiver.is_closed());
             assert!(
                 receiver
                     .recv_block()
@@ -289,7 +283,6 @@ mod tests {
                     .unwrap()
                     .is_some()
             );
-            assert!(receiver.is_closed());
             assert!(
                 receiver
                     .recv_block()
```

#### Recent Merged Pull Requests:
- **PR #21288** (2026-12-02): fix(query): avoid dropping final exchange blocks on close race (@dqhl76)
- **PR #21287** (2026-12-02): refactor(query): feed lazy prune segments synchronously (@dqhl76)
- **PR #21284** (closed): chore(deps): bump cookie from 0.18.1 to 0.18.3 in /benchmark (@dependabot[bot])
- **PR #21283** (closed): chore(deps): bump cookie from 0.18.1 to 0.18.3 (@dependabot[bot])
- **PR #21279** (2026-12-01): refactor(query): avoid redundant expression tree copies (@KKould)
- **PR #21278** (2026-12-02): feat(query): capture lineage for nested statements and table clones (@youngsofun)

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

## X. query): pin partition keys to the session time zone

**RULE**:
When implementing operations in `src/query/expression/src/cast_plan.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `745305c0`: query): pin partition keys to the session time zone. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/query/expression/src/cast_plan.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Whether partition keys can use this cast across sessions. Keep composite
    /// conversions conservative until their context independence is established.
    pub(crate) fn is_context_independent(&self, registry: &FunctionRegistry) -> bool {
        match &self.step {
            // A NULL cast does not read the function context.
            CastStep::Identity | CastStep::Null => true,
            CastStep::Function { call, value_call } => {
                !registry.is_context_dependent(&call.id)
                    && !registry.is_context_dependent(&value_call.id)
            }
            CastStep::Nullable(inner)
            | CastStep::FromNullable(inner)
            | CastStep::ToNullable(inner) => inner.is_context_independent(registry),
            CastStep::Chain(steps) => steps
                .iter()
                .all(|step| step.is_context_independent(registry)),
            _ => false,
        }
    }

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `745305c0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
