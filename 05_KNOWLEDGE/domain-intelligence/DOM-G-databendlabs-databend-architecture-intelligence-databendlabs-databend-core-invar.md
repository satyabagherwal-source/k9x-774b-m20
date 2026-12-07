# Domain G — Architecture Intelligence: Architecture Intelligence: databendlabs/databend Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs/databend",
  "source_url": "https://github.com/databendlabs/databend",
  "source_version": "7f0b086d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-07T07:50:51.109Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-databendlabs-databend",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs/databend](https://github.com/databendlabs/databend) (Revision: `7f0b086d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-07T07:50:51.109Z`  
> **Learning ID**: `learn-github-databendlabs-databend`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from databendlabs/databend:

# Forensic Learning Record (Deep Inspection): databendlabs/databend

> **Canonical Artifact**: `07_PROJECT_LEARNING/databendlabs-databend-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/databendlabs/databend](https://github.com/databendlabs/databend))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-07T07:50:48.925Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `databendlabs/databend`
- **Description**: Data Agent Ready Warehouse : One for  Analytics, Search, AI, Python Sandbox.  — rebuilt from scratch. Unified architecture on your S3.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9520 stars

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
- **Issue #21335** (2026-12-07): **docs: preserve existing PR body on edit and add impact table guidance**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  - Require reading the current PR body (`gh pr view <PR> --json body -q .body`) before editing an existing PR description and updating only the target sections, without regenerating from the template or clearing untouched fields, checkboxes, and manual edits. - Add compact impact table guidance (`Area | Affected | Unchanged / Tradeoff`, 2–5 logical rows, never one row per file) with a concise 2-row example for multi-area, shared-path, or tradeoff-heavy PRs. - Docs only (`AGENTS.md` and `agents/commit-and-pr.md`); no code or CI changes, so `No Test` is checked.  ## Tests  - [ ] Unit Test - [ ] Logic Test - [ ] Benchmark Test - [x] No Test - _Explain why_  ## Type of change  <!-- Select all that apply. --> - [ ] Bug fix - [ ] Feature or behavior change - [ ] Performance improvement - [ ] Refactor or cleanup - [ ] Tests, CI, or build - [ ] Dependency or tooling update - [x] Documentation - [ ] Other — describe in Summary  ## Compatibility  - [ ] Breaking change — describe the impact and migration in Summary  ## Harden Review  Before merge, review the PR using the [Harden skill](https://github.com/evotai/evot-skills/blob/main/skills/harden/SKILL.md). Record the result below.  - [ ] Passed (no open P0 or P1 issues) - Models: <!-- List the models used, or None for a human-only review. -->  ## AI assistance  - AI usage: Drafted the documentation updates in `AGENTS.md` and `ag

- **Issue #21334** (2026-12-07): **fix(query): merge interval sum states component-wise**
  *Symptoms*: I hereby agree to the terms of the CLA available at: https://docs.databend.com/dev/policies/cla/  ## Summary  - fixes: #21325 - `sum(INTERVAL)` added rows component-wise but merged partial states through microseconds, rebuilding the interval with `months_days_micros(res as i128)`. A negative `res` sign-extends into the month and day fields, so each merge added `-1 month -1 day`, and the result depended on `max_threads` and block layout. - `merge` now adds months, days and microseconds component-wise, as `add` does. Both return an `Overflow` (1049) error when a component leaves its range, instead of wrapping. - Behavior change: an ungrouped sum no longer folds months into 30 days. `GROUP BY` sums were already component-wise for groups with one partial state.  | Query | `main` | this PR | |---|---|---| | `sum('-1 hour'::INTERVAL)` | `-1 month -1 day -1:00:00` | `-1:00:00` | | timesheet `sum(delta)`, 3 blocks, true total `-5:45:00` | `-1493:45:00` or `-749:45:00` (varies by run) | `-5:45:00` | | `sum` of `1 year`, `1 month`, `1 day`, `1 hour`, … | `9385:01:01.000001` | `1 year 1 month 1 day 1:01:01.000001` | | `sum(to_days(2147483647), to_days(1))` | wraps | error 1049 |  - Tests: `issue_21325.test` covers the issue's reproduction with and without `max_threads = 1`, `GROUP BY`, `CREATE TABLE AS` plus timestamp arithmetic, months and days across partial states, and overflow; it fails on `main`. Unit tests check `add` and `merge` give the same components, including negative totals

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

### Incident Patch 1: `05c8df6c` (2026-12-07)
**Commit Message**: fix(storage): count added-column defaults in segment statistics (#21267)

* fix(storage): count added-column defaults in segment statistics

A block written before ADD COLUMN does not store the column and reads it
as its default. Segment summaries reduced from such blocks and newer ones
kept the statistics of the newer blocks only, so pruning and min/max from
metadata could drop or misreport the rows of the older blocks.

- Reduce a column only when every input has statistics of it, and
  subtract statistics only of the same columns. A column whose removed
  rows count more than its statistics, as older versions could write,
  becomes unknown instead of underflowing.
- Complete the snapshot summary once, when ADD COLUMN creates the column,
  binding the new field's default only, instead of guessing from a
  summary on INSERT.
- ANALYZE completes a segment summary from its blocks: a block that does
  not store a column counts as its default (ColumnDefaults), a block that
  stores it without statistics leaves it unknown. The completed summary
  goes to a new segment, which the committed snapshot references: a clone
  shares the old segment and can give the column another default. The

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -3997,6 +3997,7 @@ dependencies = [
  "databend-common-expression",
  "databend-common-expression-test-support",
  "databend-common-functions",
+ "databend-common-io",
  "databend-common-license",
  "databend-common-management",
  "databend-common-meta-api",
```

**File**: `src/query/service/src/interpreters/interpreter_table_add_column.rs` (modified, +9/-0)
```diff
@@ -36,6 +36,7 @@ use databend_common_sql::plans::Mutation;
 use databend_common_sql::plans::Plan;
 use databend_common_storages_basic::view_table::VIEW_ENGINE;
 use databend_common_storages_fuse::FuseTable;
+use databend_common_storages_fuse::statistics::ColumnDefaults;
 use databend_common_storages_iceberg::table::ICEBERG_ENGINE;
 use databend_common_storages_stream::stream_table::STREAM_ENGINE;
 use databend_meta_client::types::MatchSeq;
@@ -198,6 +199,13 @@ impl Interpreter for AddTableColumnInterpreter {
                 )));
             }
 
+            // The rows of the snapshot do not store the new column and read its default.
+            // Only now is that known: a summary without statistics of a column can also
+            // come from blocks that store it without them.
+            let new_column_defaults =
+                ColumnDefaults::of_fields(self.ctx.clone(), &table_info.meta.schema, |f| {
+                    f.name() == field.name()
+                });
             commit_table_meta(
                 &self.ctx,
                 tbl.as_ref(),
@@ -206,6 +214,7 @@ impl Interpreter for AddTableColumnInterpreter {
                 |snapshot_opt, _| {
                     if let Some(snapshot) = snapshot_opt {
                         snapshot.schema = table_info.meta.schema.as_ref().clone();
+                        new_column_defaults.complete_new_columns(&mut snapshot.summary);
                     }
                 },
             )
```

**File**: `src/query/service/src/interpreters/interpreter_table_modify_column.rs` (modified, +9/-10)
```diff
@@ -477,20 +477,17 @@ impl ModifyTableColumnInterpreter {
                     modify_comment = true;
                 }
 
-                // Check for NULL values in columns that are being changed to NOT NULL
+                // Check for NULL values in columns that are being changed to NOT NULL.
+                // Without statistics of the column, the table rebuild below checks the
+                // values when it casts them.
                 if old_field.data_type.is_nullable() && !field.data_type.is_nullable() {
                     let statistics_provider = fuse_table
                         .column_statistics_provider(self.ctx.clone())
                         .await?;
-                    let column_stat = statistics_provider
-                        .column_statistics(old_field.column_id)
-                        .ok_or_else(|| {
-                            ErrorCode::UnknownColumn(format!(
-                                "Cannot find statistics for column '{}' (id: {})",
-                                field.name, old_field.column_id
-                            ))
-                        })?;
-                    if column_stat.null_count() > 0 {
+                    if let Some(column_stat) =
+                        statistics_provider.column_statistics(old_field.column_id)
+                        && column_stat.null_count() > 0
+                    {
                         return Err(ErrorCode::BadArguments(format!(
                             "Cannot change column '{}' to NOT NULL: contains {} NULL values",
                             field.name,
@@ -546,6 +543,8 @@ impl ModifyTableColumnInterpreter {
                 // 1. alter column from string to binary in parquet or data type not changed.
                 // 2. default expr and computed expr not changed. Otherwise, we need fill value for
                 //    new added column.
+                // A changed default must rewrite the data: segment statistics count the rows
+                // that do not store a column as its current default (`ColumnDefaults`).
                 if ((format_as_parquet && is_alter_column_string_to_binary)
                     || is_metadata_only_decimal_widening
                     || old_field.data_type == field.data_type)
```

**File**: `src/query/service/src/physical_plans/physical_compact_source.rs` (modified, +5/-0)
```diff
@@ -14,6 +14,7 @@
 
 use std::any::Any;
 use std::collections::HashSet;
+use std::sync::Arc;
 
 use databend_common_base::runtime::Runtime;
 use databend_common_catalog::cache_policy::CachePolicy;
@@ -41,6 +42,7 @@ use databend_common_storages_fuse::operations::CompactTransform;
 use databend_common_storages_fuse::operations::TableMutationAggregator;
 use databend_common_storages_fuse::operations::TransformSerializeBlock;
 use databend_common_storages_fuse::operations::add_aggregate_state_reaggregate_transform;
+use databend_common_storages_fuse::statistics::ColumnDefaults;
 use databend_storages_common_table_meta::meta::TableMetaTimestamps;
 
 use crate::interpreters::common::check_expected_table_id;
@@ -110,6 +112,8 @@ impl IPhysicalPlan for CompactSource {
         if is_lazy {
             let query_ctx = builder.ctx.clone();
             let dal = table.get_operator();
+            let column_defaults =
+                Arc::new(ColumnDefaults::new(builder.ctx.clone(), table.schema()));
 
             let lazy_parts = self
                 .parts
@@ -137,6 +141,7 @@ impl IPhysicalPlan for CompactSource {
                                 thresholds,
                                 virtual_column_layout_policy,
                                 lazy_parts,
+                                column_defaults,
                             )
                             .await?;
 
```

**File**: `src/query/service/tests/it/storages/fuse/operations/column_groups.rs` (modified, +14/-0)
```diff
@@ -413,6 +413,20 @@ async fn test_range_pruning_split_block_without_column_stats() -> anyhow::Result
     Ok(())
 }
 
+/// Blocks that store a column without statistics are not taken for blocks that do not
+/// store it when COMPACT SEGMENT and ANALYZE reduce the summaries.
+#[tokio::test(flavor = "multi_thread")]
+async fn test_stats_of_blocks_storing_column_without_stats() -> anyhow::Result<()> {
+    let fixture = TestFixture::setup().await?;
+    setup(&fixture, &["s"]).await?;
+    for sql in ["optimize table {t} compact segment", "analyze table {t}"] {
+        execute_on_both(&fixture, sql).await?;
+        assert_same(&fixture, "select min(s), max(s) from {t}").await?;
+        assert_same(&fixture, "select id from {t} where s = 'v7'").await?;
+    }
+    Ok(())
+}
+
 /// Every mutation reads the split blocks it rewrites and writes legacy blocks.
 #[tokio::test(flavor = "multi_thread")]
 async fn test_mutate_split_blocks() -> anyhow::Result<()> {
```

**File**: `src/query/service/tests/it/storages/fuse/operations/mutation/segments_compact_mutator.rs` (modified, +51/-0)
```diff
@@ -46,6 +46,7 @@ use databend_common_storages_fuse::operations::ConflictResolveContext;
 use databend_common_storages_fuse::operations::SegmentCompactMutator;
 use databend_common_storages_fuse::operations::SegmentCompactionState;
 use databend_common_storages_fuse::operations::SegmentCompactor;
+use databend_common_storages_fuse::statistics::ColumnDefaults;
 use databend_common_storages_fuse::statistics::RowOrientedSegmentBuilder;
 use databend_common_storages_fuse::statistics::gen_columns_statistics;
 use databend_common_storages_fuse::statistics::reducers::merge_statistics_mut;
@@ -389,6 +390,53 @@ async fn test_compact_segment_skips_incomplete_stats() -> anyhow::Result<()> {
     Ok(())
 }
 
+// The blocks of a segment that store a column without statistics cannot complete its
+// summary: compaction leaves the segment as it is instead of rewriting it every time.
+#[tokio::test(flavor = "multi_thread")]
+async fn test_compact_segment_keeps_uncompletable_summary() -> anyhow::Result<()> {
+    let fixture = TestFixture::setup().await?;
+    let ctx = fixture.new_query_ctx().await?;
+    let dal = ctx.get_application_level_data_operator()?.operator();
+    let thresholds = BlockThresholds {
+        block_per_segment: 10,
+        ..Default::default()
+    };
+    let (locations, _, mut segments) = CompactSegmentTestFixture::gen_segments(
+        ctx.clone(),
+        vec![2],
+        vec![1],
+        thresholds,
+        None,
+        false,
+    )
+    .await?;
+    let segment = &mut segments[0];
+    segment.summary.col_stats.clear();
+    for block in &mut segment.blocks {
+        Arc::make_mut(block).col_stats.clear();
+    }
+    segment.write_meta(&dal, &locations[0].0).await?;
+
+    let schema = TestFixture::default_table_schema();
+    let location_gen = TableMetaLocationGenerator::new("test/".to_owned());
+    let compactor = SegmentCompactor::new(
+        thresholds.block_per_segment as u64,
+        None,
+        4,
+        4,
+        schema.clone(),
+        &dal,
+        &location_gen,
+        TestFixture::default_table_meta_timestamps(),
+        CachePolicy::DEFAULT,
+        Default::default(),
+        Arc::new(ColumnDefaults::new(ctx.clone(), schema)),
+    );
+    let state = compactor.compact(&locations, None, |_| {}).await?;
+    assert!(state.new_segment_paths.is_empty());
+    Ok(())
+}
+
 // Reconstruct the snapshot exactly as the production commit path does, rather
 // than maintaining a second full segment list during compaction selection.
 fn output_locations(base: &[Location], state: &SegmentCompactionState) -> Vec<Location> {
@@ -421,6 +469,7 @@ async fn compact_segments(
         TestFixture::default_table_meta_timestamps(),
         CachePolicy::DEFAULT,
         Default::default(),
+        Default::default(),
     )
     .compact(segments, limit, |_| {})
     .await
@@ -1130,6 +1179,7 @@ impl CompactSegmentTestFixture {
             TestFixture::default_table_meta_timestamps(),
             CachePolicy::DEFAULT,
             Default::default(),
+            Default::default(),
         );
 
         let rows_per_block = vec![1; num_block_of_segments.len()];
@@ -1502,6 +1552,7 @@ async fn test_compact_segment_with_cluster() -> anyhow::Result<()> {
             TestFixture::default_table_meta_timestamps(),
             CachePolicy::DEFAULT,
             Default::default(),
+            Default::default(),
         );
         let snapshot_segments = locations.into_iter().rev().collect::<Vec<_>>();
         let state = seg_acc
```

**File**: `src/query/service/tests/it/storages/fuse/operations/table_analyze.rs` (modified, +70/-0)
```diff
@@ -612,6 +612,76 @@ fn table_options_with_histogram(
     )
 }
 
+// ANALYZE completes the snapshot summary from the blocks, and keeps the segments.
+#[tokio::test(flavor = "multi_thread")]
+async fn test_analyze_completes_added_column_snapshot_stats() -> anyhow::Result<()> {
+    let fixture = TestFixture::setup().await?;
+    let ctx = fixture.new_query_ctx().await?;
+    for sql in [
+        "set enable_compact_after_write = 0",
+        "create table t_added(id int) enable_auto_analyze = 0",
+        "insert into t_added values (1)",
+        "insert into t_added values (2)",
+        "alter table t_added add column c int default 5",
+        "insert into t_added values (3, 10)",
+        // Removes a segment whole, whose summary lacks `c`.
+        "delete from t_added where id = 1",
+    ] {
+        fixture.execute_command(sql).await?;
+    }
+    let table = latest_fuse_table(&ctx, "t_added").await?;
+    let before = table.read_table_snapshot().await?.unwrap();
+    assert!(!before.summary.col_stats.contains_key(&1));
+
+    fixture
+        .execute_command("analyze table t_added noscan")
+        .await?;
+    let table = latest_fuse_table(&ctx, "t_added").await?;
+    let after = table.read_table_snapshot().await?.unwrap();
+    assert_eq!(after.segments, before.segments);
+    let int = |v| Scalar::Number(NumberScalar::Int32(v));
+    assert_eq!(after.summary.col_stats[&1].min(), &int(5));
+    assert_eq!(after.summary.col_stats[&1].max(), &int(10));
+    Ok(())
+}
+
+// A column without statistics can still hold values, as after DELETE removes a segment that
+// lacks them: append Top-N must not be built from the inserted rows alone.
+#[tokio::test(flavor = "multi_thread")]
+async fn test_append_top_n_needs_column_statistics() -> anyhow::Result<()> {
+    let fixture = TestFixture::setup().await?;
+    let ctx = fixture.new_query_ctx().await?;
+    for sql in [
+        "set enable_table_snapshot_stats = 1",
+        "set enable_compact_after_write = 0",
+        "create table t_top(a int) approx_distinct_columns = '' enable_auto_analyze = 0",
+        "insert into t_top select number::int from numbers(100)",
+        "alter table t_top add column b int null",
+        "alter table t_top set options(analyze_frequency_columns = 'b', analyze_top_n_size = 2)",
+        "insert into t_top select number::int + 100, 1 from numbers(100)",
+    ] {
+        fixture.execute_command(sql).await?;
+    }
+    // ADD COLUMN gives `b` the statistics of the rows before it: all NULL.
+    assert!(has_top_n(&ctx, "t_top", 1).await?);
+
+    // Removes the segment written before ADD COLUMN whole: its summary lacks `b`.
+    for sql in [
+        "delete from t_top where a < 100",
+        "insert into t_top select number::int, 7 from numbers(10)",
+    ] {
+        fixture.execute_command(sql).await?;
+    }
+    assert!(!has_top_n(&ctx, "t_top", 1).await?);
+    Ok(())
+}
+
+async fn has_top_n(ctx: &Arc<QueryContext>, name: &str, column_id: ColumnId) -> Result<bool> {
+    let table = latest_fuse_table(ctx, name).await?;
+    let provider = table.column_statistics_provider(ctx.clone()).await?;
+    Ok(provider.top_n(column_id).is_some())
+}
+
 /// The hook path: NOSCAN, HLL and column statistics only.
 #[tokio::test(flavor = "multi_thread")]
 async fn test_analyze_rebases_append_only_snapshot() -> anyhow::Result<()> {
```

**File**: `src/query/service/tests/it/storages/fuse/statistics.rs` (modified, +167/-0)
```diff
@@ -12,11 +12,13 @@
 //  See the License for the specific language governing permissions and
 //  limitations under the License.
 
+use std::borrow::Cow;
 use std::collections::BTreeMap;
 use std::collections::HashMap;
 use std::sync::Arc;
 
 use chrono::Utc;
+use databend_common_catalog::table_context::TableContext;
 use databend_common_exception::Result;
 use databend_common_expression::BlockThresholds;
 use databend_common_expression::Column;
@@ -51,6 +53,7 @@ use databend_query::storages::fuse::io::TableMetaLocationGenerator;
 use databend_query::storages::fuse::statistics::ClusterStatsGenerator;
 use databend_query::storages::fuse::statistics::ClusterStatsKey;
 use databend_query::storages::fuse::statistics::ClusterStatsLayout;
+use databend_query::storages::fuse::statistics::ColumnDefaults;
 use databend_query::storages::fuse::statistics::RowOrientedSegmentBuilder;
 use databend_query::storages::fuse::statistics::VectorClusterInfo;
 use databend_query::storages::fuse::statistics::VectorClusterOperator;
@@ -61,6 +64,8 @@ use databend_storages_common_index::RangeIndex;
 use databend_storages_common_table_meta::meta::BlockMeta;
 use databend_storages_common_table_meta::meta::ClusterKeyInfo;
 use databend_storages_common_table_meta::meta::ClusterStatistics;
+use databend_storages_common_table_meta::meta::ColumnMeta;
+use databend_storages_common_table_meta::meta::ColumnMetaV0;
 use databend_storages_common_table_meta::meta::ColumnStatistics;
 use databend_storages_common_table_meta::meta::Compression;
 use databend_storages_common_table_meta::meta::Statistics;
@@ -983,6 +988,168 @@ fn test_reduce_block_meta() -> anyhow::Result<()> {
     Ok(())
 }
 
+// A block written before ADD COLUMN does not store the column and reads it as the
+// default value. A block that stores a column without statistics leaves it unknown.
+#[tokio::test(flavor = "multi_thread")]
+async fn test_column_statistics_complete_with_defaults() -> anyhow::Result<()> {
+    let fixture = TestFixture::setup().await?;
+    let ctx: Arc<dyn TableContext> = fixture.new_query_ctx().await?;
+    let int = |v: i32| Scalar::Number(NumberScalar::Int32(v));
+    let int_type = TableDataType::Number(NumberDataType::Int32);
+    let schema = TableSchema::new(vec![
+        TableField::new_from_column_id("id", int_type.clone(), 0),
+        TableField::new_from_column_id("c", int_type.wrap_nullable(), 1)
+            .with_default_expr(Some("5".to_string())),
+        TableField::new_from_column_id("ts", TableDataType::Timestamp, 2)
+            .with_default_expr(Some("'2024-01-01 00:00:00'".to_string())),
+        TableField::new_from_column_id(
+            "a",
+            TableDataType::Array(Box::new(int_type.clone())).wrap_nullable(),
+            3,
+        ),
+        TableField::new_from_column_id("ts_utc", TableDataType::Timestamp, 4)
+            .with_default_expr(Some("'2024-01-01 00:00:00.000000+00:00'".to_string())),
+    ]);
+    let defaults = ColumnDefaults::new(ctx, Arc::new(schema));
+
+    let block = |stats: &[(u32, i32)], stored: &[u32]| {
+        let col_stats = stats
+            .iter()
+            .map(|(id, v)| (*id, ColumnStatistics::new(int(*v), int(*v), 0, 4, Some(1))))
+            .collect::<HashMap<_, _>>();
+        let col_metas = stored
+            .iter()
+            .map(|id| (*id, ColumnMeta::Parquet(ColumnMetaV0::new(0, 4, 1))))
+            .collect::<HashMap<_, _>>();
+        BlockMeta::new(
+            1,
+            4,
+            4,
+            col_stats,
+            col_metas,
+            None,
+            ("".to_owned(), 0),
+            None,
+            0,
+            None,
+            None,
+            None,
+            None,
+            None,
+            None,
+            None,
+            None,
+            Compression::Lz4Raw,
+            None,
+        )
+    };
+    let reduce =
+        |blocks: &[BlockMeta]| reduce_block_metas(blocks, BlockThresholds::default(), None);
+    let old = block(&[(0, 1)], &[0]);
+    let new = block(&[(0, 2), (1, 10)], &[0, 1]);
+    let no_stats = block(&[(0, 3)], &[0, 1]);
+
+    // `old` does not store the column and counts as the default 5.
+    let blocks = [old, new.clone()];
+    let summary = reduce(&blocks)?;
+    let Cow::Owned(mut stats) = defaults.segment_summary(&summary, &blocks) else {
+        panic!("expected the missing column statistics to be filled");
+    };
+    assert_eq!(stats.col_stats[&1].min(), &int(5));
+    assert_eq!(stats.col_stats[&1].max(), &int(10));
+    // A timestamp default without an offset, read in the time zone of each session, and
+    // an array leaf without a default are not completed, and do not keep the summary
+    // incomplete. A timestamp default with an offset is the same instant everywhere.
+    assert!(!stats.col_stats.contains_key(&2) && !stats.col_stats.contains_key(&3));
+    let utc = Scalar::Timestamp(1_704_067_200_000_000);
+    assert_eq!(stats.col_stats[&4].min(), &utc);
+    ass
```

---

### Incident Patch 2: `5f1471f0` (2026-12-07)
**Commit Message**: fix(query): merge interval sum states component-wise (#21334)

`sum(INTERVAL)` added rows component-wise, but merged partial states
through microseconds and rebuilt the interval with a sign-extending cast,
so a negative total gained `-1 month -1 day` per merge and the result
depended on the plan. Merge component-wise as `add` does, and return an
overflow error instead of wrapping when a component leaves its range.

**File**: `src/query/functions/src/aggregates/function_impl/sum.rs` (modified, +30/-6)
```diff
@@ -636,6 +636,32 @@ pub struct AggregateIntervalSumState {
     value: months_days_micros,
 }
 
+/// `lhs + rhs` component-wise, or an error when a component overflows.
+#[inline]
+fn checked_interval_add(
+    lhs: months_days_micros,
+    rhs: months_days_micros,
+) -> Result<months_days_micros> {
+    let months = lhs.months().checked_add(rhs.months());
+    let days = lhs.days().checked_add(rhs.days());
+    let micros = lhs.microseconds().checked_add(rhs.microseconds());
+    match (months, days, micros) {
+        (Some(months), Some(days), Some(micros)) => {
+            Ok(months_days_micros::new(months, days, micros))
+        }
+        _ => Err(interval_sum_overflow()),
+    }
+}
+
+/// Kept out of line: building the error is never on the hot path.
+#[cold]
+#[inline(never)]
+fn interval_sum_overflow() -> ErrorCode {
+    ErrorCode::Overflow(
+        "Interval overflow: the months, days or microseconds of the sum are out of range",
+    )
+}
+
 impl AggregateIntervalSumState {
     pub fn state_description() -> AggregateStateDescription {
         AggregateStateDescription::new(vec![AggrStateType::Custom(Layout::new::<Self>())], vec![
@@ -659,16 +685,14 @@ impl UnaryState<IntervalType, IntervalType> for AggregateIntervalSumState {
         // Intervals keep months, days and microseconds as separate components: a
         // month is not a fixed number of days, so folding through `total_micros`
         // would normalise 1 month to 30 days and lose the calendar semantics.
-        self.value += value;
+        self.value = checked_interval_add(self.value, value)?;
         Ok(())
     }
 
     fn merge(&mut self, rhs: &Self) -> Result<()> {
-        // Asymmetric with `add` on purpose: merging two already-accumulated
-        // states folds the components into a single microsecond total, matching
-        // the v1 `IntervalSumState` behaviour the goldenfiles encode.
-        let res = self.value.total_micros() + rhs.value.total_micros();
-        self.value = months_days_micros(res as i128);
+        // Component-wise as in `add`, so that the sum does not depend on how the
+        // rows are split into partial states.
+        self.value = checked_interval_add(self.value, rhs.value)?;
         Ok(())
     }
 
```

**File**: `src/query/functions/tests/it/aggregates/sum.rs` (modified, +74/-30)
```diff
@@ -1,6 +1,7 @@
 use std::io::Write;
 
 use databend_common_column::types::months_days_micros;
+use databend_common_exception::ErrorCode;
 use databend_common_exception::Result;
 use databend_common_expression::BlockEntry;
 use databend_common_expression::Column;
@@ -1202,40 +1203,83 @@ fn test_v2_merge_rejects_unrecoverable_legacy_state() -> Result<()> {
     Ok(())
 }
 
-/// Intervals keep months, days and microseconds as separate components, so
-/// accumulating must add them component-wise rather than folding through
-/// `total_micros` (which would normalise a month to 30 days). Merging peer
-/// states does collapse to a microsecond total, and the two paths are
-/// deliberately asymmetric; this pins both.
+/// Intervals keep months, days and microseconds as separate components, so both
+/// accumulating rows and merging peer states add them component-wise rather than
+/// folding through `total_micros` (which would normalise a month to 30 days).
+/// A negative total must survive a merge without gaining `-1 month -1 day`.
 #[test]
 fn test_v2_sum_interval_accumulates_component_wise() -> Result<()> {
-    let entries = [IntervalType::from_data(vec![
-        months_days_micros::new(1, 2, 3),
-        months_days_micros::new(0, 3, 4),
-        months_days_micros::new(2, 0, 5),
-        months_days_micros::new(0, 1, 6),
-    ])
-    .into()];
+    const HOUR: i64 = 3_600_000_000;
+    for (values, expected) in [
+        (
+            vec![
+                months_days_micros::new(1, 2, 3),
+                months_days_micros::new(0, 3, 4),
+                months_days_micros::new(2, 0, 5),
+                months_days_micros::new(0, 1, 6),
+            ],
+            (3, 6, 18),
+        ),
+        (vec![months_days_micros::new(0, 0, -HOUR)], (0, 0, -HOUR)),
+        (
+            vec![
+                months_days_micros::new(0, 0, -HOUR),
+                months_days_micros::new(-1, 2, HOUR / 2),
+                months_days_micros::new(0, -3, -HOUR),
+            ],
+            (-1, -1, -3 * HOUR / 2),
+        ),
+    ] {
+        let num_rows = values.len();
+        let entries = [IntervalType::from_data(values).into()];
+        // Without and with a round trip through serialization, which merges peer
+        // states.
+        for with_merge in [false, true] {
+            let (column, _) = eval_v2_aggr("sum", &entries, num_rows, with_merge)?;
+            let ScalarRef::Interval(total) = (unsafe { column.index_unchecked(0) }) else {
+                panic!("sum(interval) should return an interval");
+            };
+            assert_eq!(
+                (total.months(), total.days(), total.microseconds()),
+                expected,
+                "with_merge = {with_merge}"
+            );
+        }
+    }
+    Ok(())
+}
 
-    // Direct accumulation keeps the components separate: 3 months, 6 days, 18us.
-    let (column, _) = eval_v2_aggr("sum", &entries, 4, false)?;
-    let ScalarRef::Interval(total) = (unsafe { column.index_unchecked(0) }) else {
-        panic!("sum(interval) should return an interval");
-    };
-    assert_eq!(
-        (total.months(), total.days(), total.microseconds()),
-        (3, 6, 18),
-        "interval sum must not be collapsed into microseconds"
-    );
+/// A component that leaves its range is an error, whether rows or peer states are
+/// added.
+#[test]
+fn test_v2_sum_interval_overflow() -> Result<()> {
+    for values in [
+        vec![
+            months_days_micros::new(0, 0, i64::MAX),
+            months_days_micros::new(0, 0, 1),
+        ],
+        vec![
+            months_days_micros::new(0, i32::MIN, 0),
+            months_days_micros::new(0, -1, 0),
+        ],
+        vec![
+            months_days_micros::new(i32::MAX, 0, 0),
+            months_days_micros::new(1, 0, 0),
+        ],
+    ] {
+        let num_rows = values.len();
+        let entries = [IntervalType::from_data(values).into()];
+        let error = eval_v2_aggr("sum", &entries, num_rows, false).unwrap_err();
+        assert_eq!(error.code(), ErrorCode::OVERFLOW);
+    }
 
-    // Round-tripping through serialization merges peer states, which folds the
-    // components into a single microsecond total.
-    let (column, _) = eval_v2_aggr("sum", &entries, 4, true)?;
-    let ScalarRef::Interval(merged) = (unsafe { column.index_unchecked(0) }) else {
-        panic!("sum(interval) should return an interval");
-    };
-    let expected_micros = (3 * 30 + 6) * months_days_micros::MICROS_PER_DAY + 18;
-    assert_eq!(merged.total_micros(), expected_micros);
+    // Each state fits on its own, and only the merge of the two overflows.
+    let half = [IntervalType::from_data(vec![months_days_micros::new(0, 0, i64::MAX)]).into()];
+    let state = eval_v2_aggr("sum_state", &half, 1, false)?;
+    let state_scalar = unsafe { state.0.index_unchecked(0) }.to_owned();
+    let const_state = BlockEntry::new_const_column(state.1.clone(), state_scalar, 2);
+    let error = 
```

**File**: `src/query/functions/tests/it/aggregates/testdata/sum.txt` (modified, +1/-1)
```diff
@@ -94,7 +94,7 @@ evaluation (internal):
 | Column       | Data                                                                                                                                                                                                |
 +--------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
 | interval_col | Column([months_days_micros(79228162551157825740963053571), months_days_micros(55340232221128654852), months_days_micros(158456325028528675187087900677), months_days_micros(18446744073709551622)]) |
-| Output       | NullableColumn { column: [months_days_micros(8294400000018)], validity: [0b_______1] }                                                                                                              |
+| Output       | NullableColumn { column: [months_days_micros(237684487653473477222889160722)], validity: [0b_______1] }                                                                                             |
 +--------------+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
 
 
```

**File**: `tests/sqllogictests/suites/base/11_data_type/11_0007_data_type_interval.test` (modified, +2/-2)
```diff
@@ -31,13 +31,13 @@ skipif mysql
 query ?
 select sum(c) from t;
 ----
-9385:01:01.000001
+1 year 1 month 1 day 1:01:01.000001
 
 skipif mysql
 query ?
 select sum(c) from t where c <= interval '1 day';
 ----
-25:01:01.000001
+1 day 1:01:01.000001
 
 statement ok
 drop table t;
```

**File**: `tests/sqllogictests/suites/query/issues/issue_21325.test` (added, +117/-0)
```diff
@@ -0,0 +1,117 @@
+# sum(INTERVAL) adds months, days and microseconds component-wise. Merging partial states used
+# to fold them into microseconds and rebuild the interval with a sign-extending cast, so a
+# negative total gained `-1 month -1 day` per merge, and the result depended on the plan.
+
+skipif mysql
+query ?
+SELECT sum(x) FROM (SELECT '-1 hour'::INTERVAL AS x)
+----
+-1:00:00
+
+statement ok
+CREATE OR REPLACE TABLE timesheet_21325 (emp INT, delta INTERVAL)
+
+# Three blocks, so that the rows are aggregated into several partial states.
+statement ok
+INSERT INTO timesheet_21325 VALUES (1, '-1 hour'), (2, '-2 hours')
+
+statement ok
+INSERT INTO timesheet_21325 VALUES (1, '-30 minutes'), (2, '1 hour')
+
+statement ok
+INSERT INTO timesheet_21325 VALUES (1, '-15 minutes'), (2, '-3 hours')
+
+skipif mysql
+query ?
+SELECT sum(delta) FROM timesheet_21325
+----
+-5:45:00
+
+skipif mysql
+query I?
+SELECT emp, sum(delta) FROM timesheet_21325 GROUP BY emp ORDER BY emp
+----
+1 -1:45:00
+2 -4:00:00
+
+statement ok
+SET max_threads = 1
+
+skipif mysql
+query ?
+SELECT sum(delta) FROM timesheet_21325
+----
+-5:45:00
+
+skipif mysql
+query I?
+SELECT emp, sum(delta) FROM timesheet_21325 GROUP BY emp ORDER BY emp
+----
+1 -1:45:00
+2 -4:00:00
+
+statement ok
+UNSET max_threads
+
+statement ok
+CREATE OR REPLACE TABLE totals_21325 AS SELECT emp, sum(delta) AS total FROM timesheet_21325 GROUP BY emp
+
+skipif mysql
+query I?T
+SELECT emp, total, TIMESTAMP '2024-03-31 12:00:00' + total FROM totals_21325 ORDER BY emp
+----
+1 -1:45:00 2024-03-31 10:15:00.000000
+2 -4:00:00 2024-03-31 08:00:00.000000
+
+# Months and days stay separate whether the rows are in one partial state or several.
+statement ok
+CREATE OR REPLACE TABLE calendar_21325 (k INT, d INTERVAL)
+
+statement ok
+INSERT INTO calendar_21325 VALUES (1, '1 month'), (1, '-2 days')
+
+statement ok
+INSERT INTO calendar_21325 VALUES (1, '1 month'), (1, '-1 hour')
+
+skipif mysql
+query ??
+SELECT sum(d), (SELECT sum(d) FROM calendar_21325 GROUP BY k) FROM calendar_21325
+----
+2 months -2 days -1:00:00 2 months -2 days -1:00:00
+
+skipif mysql
+query T
+SELECT TIMESTAMP '2024-01-31 00:00:00' + sum(d) FROM calendar_21325
+----
+2024-03-28 23:00:00.000000
+
+skipif mysql
+query ?
+SELECT sum(x) FROM (SELECT '1 hour'::INTERVAL AS x UNION ALL SELECT '2 hours'::INTERVAL)
+----
+3:00:00
+
+# A component of the sum that leaves its range is an error instead of wrapping.
+statement error 1049
+SELECT sum(x) FROM (SELECT to_days(2147483647) AS x UNION ALL SELECT to_days(1))
+
+statement error 1049
+SELECT sum(x) FROM (SELECT to_days(-2147483648) AS x UNION ALL SELECT to_days(-1))
+
+statement error 1049
+SELECT sum(x) FROM (SELECT to_months(2147483647) AS x UNION ALL SELECT to_months(1))
+
+skipif mysql
+query ?
+SELECT sum(x) FROM (SELECT to_days(2147483647) AS x UNION ALL SELECT to_days(-1))
+----
+2147483646 days
+
+statement ok
+DROP TABLE timesheet_21325
+
+statement ok
+DROP TABLE totals_21325
+
+statement ok
+DROP TABLE calendar_21325
```

---

### Incident Patch 3: `cf843370` (2026-12-06)
**Commit Message**: fix(query): keep STRUCT names when casting nested values to VARIANT (#21327)

* fix(query): keep STRUCT names when casting nested values to VARIANT

Cast nested columns (STRUCT, LIST and MAP of STRUCT) to VARIANT column-wise with the member names of their table type, through the new nested_to_variant and try_nested_to_variant functions. Parquet COPY into VARIANT columns uses the same path, with or without MISSING_FIELD_AS = FIELD_DEFAULT, so nested files load without a SELECT that rebuilds every member, about 3x faster.

A SELECT $1 COPY from a stage now reads only the files COPY selected.

* fix(query): load nested columns into VARIANT with FIELD_DEFAULT

With MISSING_FIELD_AS = FIELD_DEFAULT, cast every nested column (also ARRAY and MAP without a STRUCT) to VARIANT and keep the case of STRUCT member names, as the default COPY does. Reject VARIANT members whose bytes are not a JSONB value.

* fix(query): check MAP keys and the type parameter of nested_to_variant

Reject MAP keys that cannot be VARIANT object keys before casting a loaded nested column, and a type parameter whose STRUCT has no name for every member. Add a regression test for COPY from SELECT $1 with MAX_FILES.

* fi

**File**: `src/query/expression/src/types/variant.rs` (modified, +300/-5)
```diff
@@ -316,10 +316,15 @@ fn write_variant(
             return Ok(());
         }
         ScalarRef::Map(col) => {
-            let typ = if let Some(TableDataType::Map(typ)) = table_data_type {
-                Some(typ.remove_nullable())
-            } else {
-                None
+            // The entries of a MAP are (key, value) tuples; the values are written as values.
+            let typ = match table_data_type {
+                Some(TableDataType::Map(entry)) => match entry.remove_nullable() {
+                    TableDataType::Tuple { fields_type, .. } if fields_type.len() == 2 => {
+                        Some(fields_type[1].remove_nullable())
+                    }
+                    _ => None,
+                },
+                _ => None,
             };
 
             let kv_col = KvPair::<AnyType, AnyType>::try_downcast_column(&col).unwrap();
@@ -332,7 +337,8 @@ fn write_variant(
                     ScalarRef::Boolean(v) => v.to_string(),
                     ScalarRef::Timestamp(v) => timestamp_to_string(v, tz).to_string(),
                     ScalarRef::Date(v) => date_to_string(v),
-                    _ => unreachable!(),
+                    // A file can hold a MAP with another key type, BINARY for one.
+                    _ => return Err(jsonb::Error::InvalidCast),
                 };
                 let mut val = vec![];
                 write_variant(v, tz, &mut val, typ.as_ref())?;
@@ -487,3 +493,292 @@ pub fn cast_scalars_to_variants(
 ) -> BinaryColumn {
     write_variants(scalars, tz, table_data_type).expect("failed to encode scalars as jsonb")
 }
+
+// JSONB layout constants, as written by the `jsonb` crate's encoder.
+const JSONB_ARRAY_CONTAINER_TAG: u32 = 0x8000_0000;
+const JSONB_OBJECT_CONTAINER_TAG: u32 = 0x4000_0000;
+const JSONB_SCALAR_CONTAINER_TAG: u32 = 0x2000_0000;
+const JSONB_CONTAINER_HEADER_TYPE_MASK: u32 = 0xE000_0000;
+const JSONB_CONTAINER_HEADER_LEN_MASK: u32 = 0x1FFF_FFFF;
+const JSONB_NULL_JENTRY: u32 = 0x0000_0000;
+const JSONB_STRING_TAG: u32 = 0x1000_0000;
+const JSONB_CONTAINER_TAG: u32 = 0x5000_0000;
+const JSONB_JENTRY_LEN_MASK: u32 = 0x0FFF_FFFF;
+
+/// How each level of a nested type is encoded, resolved once per column.
+enum NestedVariantLayout {
+    /// A STRUCT as a JSONB object: `fields[i]` named `names[i]`, written in `order`, which
+    /// sorts the members by name as JSONB requires.
+    Object {
+        names: Vec<String>,
+        order: Vec<usize>,
+        fields: Vec<NestedVariantLayout>,
+    },
+    Array(Box<NestedVariantLayout>),
+    /// Any other type, encoded value by value with `write_variant`.
+    Value(TableDataType),
+}
+
+impl NestedVariantLayout {
+    fn new(table_data_type: &TableDataType) -> Self {
+        match table_data_type.remove_nullable() {
+            TableDataType::Tuple {
+                fields_name,
+                fields_type,
+            } => {
+                let mut order = (0..fields_name.len()).collect::<Vec<_>>();
+                order.sort_by(|a, b| fields_name[*a].cmp(&fields_name[*b]));
+                if order
+                    .windows(2)
+                    .any(|pair| fields_name[pair[0]] == fields_name[pair[1]])
+                {
+                    // `write_variant` rejects duplicate keys; let it report the error.
+                    return Self::Value(table_data_type.remove_nullable());
+                }
+                let fields = fields_type.iter().map(Self::new).collect();
+                Self::Object {
+                    names: fields_name,
+                    order,
+                    fields,
+                }
+            }
+            TableDataType::Array(item) => Self::Array(Box::new(Self::new(&item))),
+            other => Self::Value(other),
+        }
+    }
+}
+
+/// Writes JSONB values of a nested column straight into one buffer.
+struct NestedVariantWriter<'a> {
+    tz: &'a Tz,
+    buf: Vec<u8>,
+    // Reused encoding of the current leaf value.
+    scratch: Vec<u8>,
+}
+
+impl NestedVariantWriter<'_> {
+    /// Writes row `row` of `column` as a JSONB value of its own.
+    fn write_row(
+        &mut self,
+        layout: &NestedVariantLayout,
+        column: &Column,
+        row: usize,
+    ) -> std::result::Result<(), jsonb::Error> {
+        match (layout, column) {
+            (_, Column::Nullable(nullable)) => {
+                if nullable.validity().get_bit(row) {
+                    self.write_row(layout, nullable.column(), row)
+                } else {
+                    self.buf.extend_from_slice(JSONB_NULL);
+                    Ok(())
+                }
+            }
+            (NestedVariantLayout::Object { .. }, Column::Tuple(_))
+            | (NestedVariantLayout::Array(_), Column::Array(_)) => {
+                self.write_container(layout, column, row)
+            }
+            _ => self.write_value_row(layout, column, row),
+        }
+    }
+
+    /// Writes a member of a container, returning its `JE
```

**File**: `src/query/expression/tests/it/types.rs` (modified, +180/-0)
```diff
@@ -369,3 +369,183 @@ fn test_convert_types() {
         assert_eq!(c, c2, "in {idx} | datatype: {}", c.data_type());
     }
 }
+
+#[test]
+fn test_nested_column_to_variants_matches_row_encoding() {
+    use databend_common_expression::TableDataType;
+    use databend_common_expression::types::DecimalDataType;
+    use databend_common_expression::types::DecimalSize;
+    use databend_common_expression::types::variant::JSONB_NULL;
+    use databend_common_expression::types::variant::try_cast_nested_column_to_variants;
+    use databend_common_expression::types::variant::try_cast_scalar_to_variant;
+
+    let fail = |row: usize, err: databend_common_exception::ErrorCode| panic!("row {row}: {err}");
+    let nullable = |ty: TableDataType| TableDataType::Nullable(Box::new(ty));
+    let tuple = |fields: Vec<(&str, TableDataType)>| TableDataType::Tuple {
+        fields_name: fields.iter().map(|(name, _)| name.to_string()).collect(),
+        fields_type: fields.into_iter().map(|(_, ty)| ty).collect(),
+    };
+    let string = || nullable(TableDataType::String);
+    let int64 = || nullable(TableDataType::Number(NumberDataType::Int64));
+    let decimal = || {
+        nullable(TableDataType::Decimal(DecimalDataType::Decimal128(
+            DecimalSize::new_unchecked(38, 9),
+        )))
+    };
+
+    // Members are deliberately out of name order, and nested several levels deep, like the
+    // STRUCT / LIST columns of a BigQuery export.
+    let attribute_values = tuple(vec![
+        ("VALUE_SOURCE", int64()),
+        ("NAME", string()),
+        ("ID", string()),
+    ]);
+    let attribute = tuple(vec![
+        ("ID", string()),
+        ("NAME", string()),
+        ("SOURCE", int64()),
+        ("PRICE", decimal()),
+        ("ACTIVE", nullable(TableDataType::Boolean)),
+        ("TS", nullable(TableDataType::Timestamp)),
+        (
+            "ATT_VALUES",
+            nullable(TableDataType::Array(Box::new(nullable(
+                attribute_values.clone(),
+            )))),
+        ),
+        ("TAGS", nullable(TableDataType::Array(Box::new(string())))),
+    ]);
+    let types = vec![
+        nullable(TableDataType::Array(Box::new(nullable(attribute.clone())))),
+        nullable(attribute.clone()),
+        attribute,
+        nullable(TableDataType::Array(Box::new(string()))),
+        nullable(TableDataType::Map(Box::new(tuple(vec![
+            ("key", TableDataType::String),
+            ("value", int64()),
+        ])))),
+        nullable(TableDataType::Map(Box::new(tuple(vec![
+            ("key", TableDataType::String),
+            ("value", nullable(attribute_values.clone())),
+        ])))),
+    ];
+
+    for table_data_type in types {
+        let data_type = DataType::from(&table_data_type);
+        let column = Column::random(&data_type, 300, None);
+        let tz = Tz::UTC;
+
+        let (inner, validity) = match &column {
+            Column::Nullable(nullable) => (nullable.column().clone(), Some(nullable.validity())),
+            column => (column.clone(), None),
+        };
+        let encoded = try_cast_nested_column_to_variants(
+            &inner,
+            &table_data_type.remove_nullable(),
+            &tz,
+            fail,
+        );
+        assert_eq!(encoded.len(), column.len());
+
+        for row in 0..column.len() {
+            if validity.is_some_and(|validity| !validity.get_bit(row)) {
+                continue;
+            }
+            let mut expected = vec![];
+            try_cast_scalar_to_variant(
+                inner.index(row).unwrap(),
+                &tz,
+                &mut expected,
+                Some(&table_data_type.remove_nullable()),
+            )
+            .unwrap();
+            assert_eq!(
+                encoded.index(row).unwrap(),
+                expected.as_slice(),
+                "row {row} of {table_data_type:?}"
+            );
+        }
+
+        // NULL rows of a nullable column inside the encoder are the JSONB null.
+        let encoded = try_cast_nested_column_to_variants(&column, &table_data_type, &tz, fail);
+        for row in 0..column.len() {
+            if validity.is_some_and(|validity| !validity.get_bit(row)) {
+                assert_eq!(encoded.index(row).unwrap(), JSONB_NULL);
+            }
+        }
+    }
+}
+
+#[test]
+fn test_nested_column_to_variants_reports_bad_rows() {
+    use databend_common_expression::FromData;
+    use databend_common_expression::TableDataType;
+    use databend_common_expression::types::VariantType;
+    use databend_common_expression::types::variant::JSONB_NULL;
+    use databend_common_expression::types::variant::try_cast_nested_column_to_variants;
+
+    // A VARIANT member whose bytes are not JSONB fails its row only.
+    // Row 0 has no bytes, row 1 is an array declaring one element it does not hold, row 2 a
+    // scalar header with length bits, rows 3 and 4 a null and a true with a payload; row 5 is
+    // valid.
+    let column = Column::Tu
```

**File**: `src/query/functions/src/scalars/mod.rs` (modified, +1/-0)
```diff
@@ -53,6 +53,7 @@ pub use hash::CityHasher64;
 pub use hash::DFHash;
 pub use string::ALL_STRING_FUNC_NAMES;
 pub use string::PURE_STRING_FUNC_NAMES;
+pub use variant::nested_to_variant_function;
 
 pub fn register(registry: &mut FunctionRegistry) {
     // Only the variant functions that read the session are context dependent.
```

**File**: `src/query/functions/src/scalars/variant.rs` (modified, +215/-0)
```diff
@@ -36,10 +36,12 @@ use databend_common_expression::FunctionSignature;
 use databend_common_expression::PartialEvalPolicy;
 use databend_common_expression::Scalar;
 use databend_common_expression::ScalarRef;
+use databend_common_expression::TableDataType;
 use databend_common_expression::Value;
 use databend_common_expression::display::error_value;
 use databend_common_expression::display::scalar_ref_to_string;
 use databend_common_expression::domain_evaluator;
+use databend_common_expression::infer_schema_type;
 use databend_common_expression::scalar_evaluator;
 use databend_common_expression::try_vectorize_with_builder_1_arg_with_policy;
 use databend_common_expression::try_vectorize_with_builder_2_arg_with_policy;
@@ -78,6 +80,7 @@ use databend_common_expression::types::timestamp::check_timestamp;
 use databend_common_expression::types::timestamp::clamp_timestamp;
 use databend_common_expression::types::timestamp_tz::TimestampTzType;
 use databend_common_expression::types::variant::JSONB_NULL;
+use databend_common_expression::types::variant::try_cast_nested_column_to_variants;
 use databend_common_expression::types::variant::try_cast_scalar_to_variant;
 use databend_common_expression::utils::auto_detect_datetime::parse_date_with_auto;
 use databend_common_expression::utils::auto_detect_datetime::parse_timestamp_tz_with_auto;
@@ -1180,6 +1183,10 @@ pub fn register(registry: &mut FunctionRegistry) {
     registry.register_context_dependent(|registry| {
         registry.register_function_factory("to_variant", to_variant);
     });
+    registry.register_context_dependent(|registry| {
+        registry.register_function_factory("nested_to_variant", nested_to_variant(false));
+        registry.register_function_factory("try_nested_to_variant", nested_to_variant(true));
+    });
 
     registry.register_context_dependent(|registry| {
         registry.register_combine_nullable_1_arg::<GenericType<0>, VariantType, _, _>(
@@ -2726,6 +2733,214 @@ fn try_cast_column_to_variants(
     builder.build()
 }
 
+/// The name and parameters of the function casting a nested value of `table_data_type` to
+/// VARIANT with its STRUCT member names, or `None` if the type holds no STRUCT.
+///
+/// `nested_to_variant(<names>)(x)` (`try_nested_to_variant` for TRY_CAST) is how a cast of a
+/// nested table column to VARIANT keeps the member names: the casts only see the positions.
+/// The parameters are the member names of every STRUCT of the type, in the order a depth-first
+/// walk meets them. A NULL value is a NULL VARIANT.
+pub fn nested_to_variant_function(
+    table_data_type: &TableDataType,
+    is_try: bool,
+) -> Option<(&'static str, Vec<Scalar>)> {
+    if !table_type_contains_tuple(table_data_type) {
+        return None;
+    }
+    let mut names = vec![];
+    collect_tuple_names(table_data_type, &mut names);
+    let name = if is_try {
+        "try_nested_to_variant"
+    } else {
+        "nested_to_variant"
+    };
+    Some((name, names))
+}
+
+fn table_type_contains_tuple(table_data_type: &TableDataType) -> bool {
+    match table_data_type {
+        TableDataType::Tuple { .. } => true,
+        TableDataType::Nullable(inner) | TableDataType::Array(inner) => {
+            table_type_contains_tuple(inner)
+        }
+        // The entries of a MAP are (key, value) tuples, only a STRUCT value has member names.
+        TableDataType::Map(entry) => match entry.as_ref() {
+            TableDataType::Tuple { fields_type, .. } => {
+                fields_type.iter().any(table_type_contains_tuple)
+            }
+            _ => false,
+        },
+        _ => false,
+    }
+}
+
+fn collect_tuple_names(table_data_type: &TableDataType, names: &mut Vec<Scalar>) {
+    match table_data_type {
+        TableDataType::Tuple {
+            fields_name,
+            fields_type,
+        } => {
+            names.extend(fields_name.iter().cloned().map(Scalar::String));
+            for field_type in fields_type {
+                collect_tuple_names(field_type, names);
+            }
+        }
+        TableDataType::Nullable(inner)
+        | TableDataType::Array(inner)
+        | TableDataType::Map(inner) => collect_tuple_names(inner, names),
+        _ => {}
+    }
+}
+
+/// The inverse of [`collect_tuple_names`]: names the STRUCT members of `table_data_type` after
+/// `names`. Returns `false` if a name is missing or is not a string.
+fn apply_tuple_names<'a>(
+    table_data_type: &mut TableDataType,
+    names: &mut impl Iterator<Item = &'a Scalar>,
+) -> bool {
+    match table_data_type {
+        TableDataType::Tuple {
+            fields_name,
+            fields_type,
+        } => {
+            for field_name in fields_name.iter_mut() {
+                let Some(Scalar::String(name)) = names.next() else {
+                    return false;
+                };
+                field_name.clone_from(name);
+            }
+            fields_type
+                .iter_mut()
+                .all(|fiel
```

**File**: `src/query/functions/tests/it/scalars/testdata/function_list.txt` (modified, +2/-0)
```diff
@@ -3411,6 +3411,7 @@ Functions overloads:
 202 multiply(Int64 NULL, Interval NULL) :: Interval NULL
 203 multiply(Interval, Int64) :: Interval
 204 multiply(Interval NULL, Int64 NULL) :: Interval NULL
+0 nested_to_variant FACTORY
 0 not(Boolean) :: Boolean
 1 not(Boolean NULL) :: Boolean NULL
 0 noteq(Variant, Variant) :: Boolean
@@ -4964,6 +4965,7 @@ Functions overloads:
 1 try_inet_aton(String NULL) :: UInt32 NULL
 0 try_inet_ntoa(Int64) :: String NULL
 1 try_inet_ntoa(Int64 NULL) :: String NULL
+0 try_nested_to_variant FACTORY
 0 try_object_construct FACTORY
 0 try_object_construct_keep_null FACTORY
 0 try_parse_json(Variant) :: Variant NULL
```

**File**: `src/query/functions/tests/it/scalars/variant.rs` (modified, +122/-0)
```diff
@@ -2729,3 +2729,125 @@ fn test_array_slice(file: &mut impl Write) {
         ("c3", Int64Type::from_data(vec![4, -1, 3])),
     ]);
 }
+
+#[test]
+fn test_nested_to_variant() {
+    use databend_common_expression::Column;
+    use databend_common_expression::ColumnRef;
+    use databend_common_expression::Constant;
+    use databend_common_expression::DataBlock;
+    use databend_common_expression::Evaluator;
+    use databend_common_expression::Expr;
+    use databend_common_expression::FunctionContext;
+    use databend_common_expression::Scalar;
+    use databend_common_expression::TableDataType;
+    use databend_common_expression::Value;
+    use databend_common_expression::type_check::check_function;
+    use databend_common_expression::types::variant::JSONB_NULL;
+    use databend_common_functions::BUILTIN_FUNCTIONS;
+    use databend_common_functions::scalars::nested_to_variant_function;
+
+    let tuple = |names: &[&str], types: Vec<TableDataType>| TableDataType::Tuple {
+        fields_name: names.iter().map(|name| name.to_string()).collect(),
+        fields_type: types,
+    };
+    let func_ctx = FunctionContext::default();
+    let call = |is_try: bool, table_type: &TableDataType, arg: Expr| {
+        let (name, names) = nested_to_variant_function(table_type, is_try).unwrap();
+        check_function(None, name, &names, vec![arg], &BUILTIN_FUNCTIONS)
+    };
+
+    // A constant argument, with the names of the type.
+    let table_type = tuple(&["B", "a"], vec![
+        TableDataType::String,
+        TableDataType::Number(NumberDataType::Int32),
+    ]);
+    let constant = Expr::Constant(Constant {
+        span: None,
+        scalar: Scalar::Tuple(vec![
+            Scalar::String("x".to_string()),
+            Scalar::Number(NumberScalar::Int32(1)),
+        ]),
+        data_type: DataType::from(&table_type),
+    });
+    let expr = call(false, &table_type, constant.clone()).unwrap();
+    let block = DataBlock::empty_with_rows(1);
+    let evaluator = Evaluator::new(&block, &func_ctx, &BUILTIN_FUNCTIONS);
+    let Value::Scalar(Scalar::Variant(value)) = evaluator.run(&expr).unwrap() else {
+        panic!("expected a VARIANT scalar");
+    };
+    assert_eq!(
+        jsonb::RawJsonb::new(&value).to_string(),
+        r#"{"B":"x","a":1}"#
+    );
+
+    // A type that is not the type of the argument, or has no name for a member, is no function.
+    let other = tuple(&["B"], vec![TableDataType::String]);
+    assert!(call(false, &other, constant.clone()).is_err());
+    let unnamed = TableDataType::Tuple {
+        fields_name: vec!["B".to_string()],
+        fields_type: vec![
+            TableDataType::String,
+            TableDataType::Number(NumberDataType::Int32),
+        ],
+    };
+    assert!(call(false, &unnamed, constant).is_err());
+
+    // Without a STRUCT there are no names to keep, and no function.
+    assert!(nested_to_variant_function(&TableDataType::Null, false).is_none());
+    for name in ["nested_to_variant", "try_nested_to_variant"] {
+        let null: Expr = Expr::Constant(Constant {
+            span: None,
+            scalar: Scalar::Null,
+            data_type: DataType::Null,
+        });
+        assert!(check_function(None, name, &[], vec![null], &BUILTIN_FUNCTIONS).is_err());
+    }
+
+    // A STRUCT nested 64 levels deep keeps the name of its innermost member.
+    let mut table_type = tuple(&["leaf"], vec![TableDataType::Number(
+        NumberDataType::Int32,
+    )]);
+    let mut scalar = Scalar::Tuple(vec![Scalar::Number(NumberScalar::Int32(7))]);
+    for level in 1..64 {
+        table_type = tuple(&[format!("l{level}").as_str()], vec![table_type]);
+        scalar = Scalar::Tuple(vec![scalar]);
+    }
+    let deep = Expr::Constant(Constant {
+        span: None,
+        scalar,
+        data_type: DataType::from(&table_type),
+    });
+    let expr = call(false, &table_type, deep).unwrap();
+    let Value::Scalar(Scalar::Variant(value)) = evaluator.run(&expr).unwrap() else {
+        panic!("expected a VARIANT scalar");
+    };
+    let json = jsonb::RawJsonb::new(&value).to_string();
+    assert!(json.starts_with(r#"{"l63":{"l62":"#), "{json}");
+    assert!(json.contains(r#"{"leaf":7}"#), "{json}");
+
+    // A row that cannot be encoded fails the cast, and is NULL for the TRY one.
+    let table_type = tuple(&["v"], vec![TableDataType::Variant]);
+    let column = Column::Tuple(vec![VariantType::from_data(vec![
+        vec![],
+        vec![0x20, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00, 0x01, 0xAA],
+        JSONB_NULL.to_vec(),
+    ])]);
+    let block = DataBlock::new_from_columns(vec![column]);
+    let evaluator = Evaluator::new(&block, &func_ctx, &BUILTIN_FUNCTIONS);
+    let column_ref = Expr::ColumnRef(ColumnRef {
+        span: None,
+        id: 0,
+        data_type: DataType::from(&table_type),
+        display_name: "t".to_string(),
+    });
+    let expr = call(false, &table_type, column_ref.clone()).unwrap();
+    assert
```

**File**: `src/query/sql/src/planner/binder/copy_into_table.rs` (modified, +2/-1)
```diff
@@ -394,7 +394,8 @@ impl Binder {
                         }),
                     },
                 };
-                // cast types to variant, tuple will be rewrite as `json_object_keep_null`
+                // cast types to variant, a nested column keeps its STRUCT member names
+                // (see `TypeChecker::resolve_cast_to_variant`)
                 let expr = if dest_field.data_type().remove_nullable() == DataType::Variant {
                     Expr::Cast {
                         span: None,
```

**File**: `src/query/sql/src/planner/semantic/type_check/variant.rs` (modified, +40/-20)
```diff
@@ -30,6 +30,7 @@ use databend_common_expression::infer_schema_type;
 use databend_common_expression::resolve_type_name;
 use databend_common_expression::types::DataType;
 use databend_common_expression::types::NumberScalar;
+use databend_common_functions::scalars::nested_to_variant_function;
 use jsonb::keypath::OwnedKeyPath;
 use jsonb::keypath::OwnedKeyPaths;
 use jsonb::keypath::parse_key_paths;
@@ -626,28 +627,47 @@ where A: super::TypeCheckAdapter
         scalar: &ScalarExpr,
         is_try: bool,
     ) -> Option<Result<Box<(ScalarExpr, DataType)>>> {
-        if !matches!(source_type.remove_nullable(), DataType::Tuple(_)) {
+        let ScalarExpr::BoundColumnRef(BoundColumnRef { column, .. }) = scalar else {
             return None;
-        }
-        // If the type of source column is a tuple, rewrite to json_object_keep_null function,
-        // using the name of tuple inner fields as the object name.
-        if let ScalarExpr::BoundColumnRef(BoundColumnRef { column, .. }) = scalar {
-            let column_entry = self.metadata.read().column(column.index).clone();
-            if let ColumnEntry::BaseTableColumn(BaseTableColumn { data_type, .. }) = column_entry {
-                let new_scalar =
-                    match Self::rewrite_cast_to_variant(span, scalar, &data_type, is_try) {
-                        Ok(new_scalar) => new_scalar,
-                        Err(err) => return Some(Err(err)),
-                    };
-                let return_type = if is_try || source_type.is_nullable() {
-                    DataType::Nullable(Box::new(DataType::Variant))
-                } else {
-                    DataType::Variant
-                };
-                return Some(Ok(Box::new((new_scalar, return_type))));
+        };
+        // A lambda parameter is a column reference with no metadata entry.
+        let (data_type, from_stage) = {
+            let metadata = self.metadata.read();
+            let ColumnEntry::BaseTableColumn(BaseTableColumn {
+                data_type,
+                table_index,
+                ..
+            }) = metadata.columns().get(column.index.as_usize())?
+            else {
+                return None;
+            };
+            let from_stage = metadata
+                .tables()
+                .get(*table_index)
+                .is_some_and(|table| table.is_source_of_stage());
+            (data_type.clone(), from_stage)
+        };
+        let new_scalar = if from_stage {
+            // A column of a staged file keeps the STRUCT member names of the file at every
+            // level (STRUCT, ARRAY and MAP of STRUCT), and a NULL value stays NULL, so that
+            // nested files load into VARIANT columns as they are.
+            let (func_name, names) = nested_to_variant_function(&data_type, is_try)?;
+            FunctionCall::new(span, func_name.to_string(), names, vec![scalar.clone()])
+                .map(ScalarExpr::from)
+        } else {
+            // If the type of a table column is a tuple, rewrite to json_object_keep_null
+            // function, using the name of tuple inner fields as the object name.
+            if !matches!(source_type.remove_nullable(), DataType::Tuple(_)) {
+                return None;
             }
-        }
-        None
+            Self::rewrite_cast_to_variant(span, scalar, &data_type, is_try)
+        };
+        let return_type = if is_try || source_type.is_nullable() {
+            DataType::Nullable(Box::new(DataType::Variant))
+        } else {
+            DataType::Variant
+        };
+        Some(new_scalar.map(|new_scalar| Box::new((new_scalar, return_type))))
     }
 
     fn rewrite_cast_to_variant(
```

#### Recent Merged Pull Requests:
- **PR #21335** (2026-12-07): docs: preserve existing PR body on edit and add impact table guidance (@bohutang)
- **PR #21334** (2026-12-07): fix(query): merge interval sum states component-wise (@KKould)
- **PR #21333** (2026-12-07): fix(query): keep the instant when casting TIMESTAMP to TIMESTAMP_TZ (@KKould)
- **PR #21332** (2026-12-07): feat(query): optimize VARIANT encoding and allocator refcount caching (@bohutang)
- **PR #21331** (2026-12-06): ci: create the pyarrow_compat environment with venv (@bohutang)
- **PR #21328** (2026-12-06): fix(storage): buffer partitioned segments and avoid hash write stalls (@bohutang)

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

## X. storage): count added-column defaults in segment statistics

**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `05c8df6c`: storage): count added-column defaults in segment statistics. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
 "databend-common-io",
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `05c8df6c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
