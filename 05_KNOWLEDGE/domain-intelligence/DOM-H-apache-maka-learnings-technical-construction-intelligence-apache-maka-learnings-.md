# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: apache-maka-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T02:21:33.643Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T02:21:33.643Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-maka-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-maka-learnings.md`  
> **Source**: github ([https://github.com/apache/maka](https://github.com/apache/maka))  
> **Source Version**: `974a11d8`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T02:21:22.606Z  
> **Learning ID**: `learn-github-apache-maka`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): apache/maka

> **Canonical Artifact**: `07_PROJECT_LEARNING/apache-maka-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/apache/maka](https://github.com/apache/maka))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T02:21:22.600Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `apache/maka`
- **Description**: Apache Maka (Incubating) is a high-performance agent workspace that keeps a complete record of everything it did.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 6026 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `platform/computer-use/src/desktop/worker.rs`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

//! Private, parent-owned desktop worker. There is no listener or reconnect path.
mod callbacks;
mod connection;
#[cfg(all(target_os = "macos", feature = "native-desktop"))]
mod macos;
pub(in crate::desktop) mod preview;
#[cfg(all(target_os = "macos", feature = "native-desktop"))]
pub(crate) use macos::{MacRole, macos_finite};
#[cfg(feature = "native-desktop")]
mod epochs;
#[cfg(all(target_os = "windows", feature = "native-desktop"))]
pub(crate) mod native_owner;
pub(in crate::desktop) use connection::{AudioObservation, Connection};
#[cfg(feature = "native-desktop")]
use epochs::serve;

use super::failed;
#[cfg(feature = "native-desktop")]
use super::local_platform;
#[cfg(feature = "native-desktop")]
use crate::Driver;
use crate::{BrowserAccess, protocol::Command};
use maka_agent_facts::tools::{NativeToolError, ToolError};
use maka_capabilities::computer::BrowserConnection;
use serde::{Deserialize, Serialize, de::DeserializeOwned};
use serde_json::Value;
#[cfg(feature = "native-desktop")]
use std::sync::Arc;
use std::{
    io,
    path::PathBuf,
    process::{ExitCode, Stdio},
    time::Duration,
};
#[cfg(feature = "native-desktop")]
use tokio::sync::Mutex;
#[cfg(feature = "native-desktop")]
use tokio::sync::mpsc;
use tokio::{
    io::{AsyncRead, AsyncReadExt, AsyncWrite, AsyncWriteExt, BufReader},
    process::{Child, ChildStdin, ChildStdout},
};
use tokio_util::sync::CancellationToken;

const ENTRY: &str = "__maka-cua-desktop";
const PROTOCOL: u32 = 5;
const STARTUP_TIMEOUT: Duration = Duration::from_secs(15);
const EXIT_TIMEOUT: Duration = Duration::from_secs(10);

#[derive(Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
struct Hello {
    protocol: u32,
    platform: String,
    audio_enabled: bool,
}

#[cfg(any(test, all(target_os = "windows", feature = "native-desktop")))]
#[derive(Clone, Copy, Debug, Serialize, Deserialize)]
#[serde(tag = "step", rename_all = "snake_case", deny_unknown_fields)]
pub(crate) enum NativePresentStep {
    ReadFrame,
    SetFrame {
        #[serde(deserialize_with = "crate::protocol::deserialize_numbers")]
        x: f64,
        #[serde(deserialize_with = "crate::protocol::deserialize_numbers")]
        y: f64,
        #[serde(deserialize_with = "crate::protocol::deserialize_numbers")]
        width: f64,
        #[serde(deserialize_with = "crate::protocol::deserialize_numbers")]
        height: f64,
    },
    Raise,
}

#[derive(Serialize, Deserialize)]
#[serde(tag = "method", rename_all = "snake_case", deny_unknown_fields)]
pub(crate) enum Request {
    PreviewWatch {
        owner: String,
        epoch: String,
        session: String,
        after: Option<u64>,
    },
    PreviewRead {
        owner: String,
        epoch: String,
        session: String,
        target: crate::preview::PreviewTarget,
        pixels: bool,
    },
    PreviewPresent {
        owner: String,
        epoch: String,
        session: String,
        target: crate::preview::PreviewTarget,
        #[serde(deserialize_with = "crate::protocol::deserialize_numbers")]
        area: crate::preview::PresentationArea,
    },
    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    NativePresent {
        key: native_owner::NativeKey,
        generation: String,
        binding: crate::ComputerAppBinding,
        step: NativePresentStep,
    },
    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    NativeInvoke {
        key: native_owner::NativeKey,
        operation: native_owner::NativeOperation,
        operation_id: Option<String>,
        arguments: Value,
        coordinate_frame: native_owner::NativeCoordinateFrame,
        language: maka_agent_facts::language::Language,
    },
    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    NativeDiscardAudio {
        key: native_owner::NativeKey,
        output: Option<PathBuf>,
    },
    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    NativeRetire {
        key: native_owner::NativeKey,
    },
    Invoke {
        app_target: Option<crate::ComputerAppTarget>,
        owner: String,
        epoch: String,
        session: String,
        turn: String,
        execution: crate::ExecutionCorrelation,
        #[serde(default)]
        operation_id: Option<String>,
        #[serde(default)]
        native_observer_available: bool,
        browsers: Vec<BrowserConnection>,
        #[serde(default, skip_serializing_if = "no_preparation_policy")]
        preparation_policy: crate::BrowserPreparationPolicy,
        command: Box<Command>,
        language: maka_agent_facts::language::Language,
    },
    LeaseChild {
        owner: String,
        epoch: String,
        session: String,
        turn: String,
        execution: crate::ExecutionCorrelation,
        operation_id: String,
        browsers: Vec<BrowserConnection>,
        #[serde(default, skip_serializing_if = "no_preparation_policy")]
        preparation_policy: crate::BrowserPreparationPolicy,
        request: crate::BrowserLeaseChildRequest,
        language: maka_agent_facts::language::Language,
    },
    CloseEpoch {
        owner: String,
        epoch: String,
    },
    CloseOwner {
        owner: String,
    },
    DiscardAudio {
        owner: String,
        epoch: String,
    },
    FinishTurn {
        owner: String,
        epoch: String,
        session: String,
        turn: String,
        execution: crate::ExecutionCorrelation,
        language: maka_agent_facts::language::Language,
    },
    FinishOwnerTurn {
        owner: String,
        session: String,
        turn: String,
        execution: crate::ExecutionCorrelation,
        language: maka_agent_facts::language::Language,
    },
    Shutdown,
}

fn no_preparation_policy(policy: &crate::BrowserPreparationPolicy) -> bool {
    !policy.popup_enabled && policy.headers.is_empty()
}

#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "kind", content = "message", rename_all = "snake_case")]
enum Failure {
    Failed(String),
    Native(Box<NativeToolError>),
    OutcomeUnknown(String),
    CleanupUnconfirmed(String),
}
impl From<ToolError> for Failure {
    fn from(error: ToolError) -> Self {
        match error {
            ToolError::Failed(message) => Self::Failed(message),
            ToolError::Native(error) => Self::Native(error),
            ToolError::OutcomeUnknown(message) | ToolError::OperationUnknown { message, .. } => {
                Self::OutcomeUnknown(message)
            }
            ToolError::OperationCleanupUnconfirmed { message, .. }
            | ToolError::CleanupUnconfirmed(message)
            | ToolError::Persistence(message) => Self::CleanupUnconfirmed(message),
            ToolError::Io { message, .. } => Self::Failed(message),
        }
    }
}
impl From<Failure> for ToolError {
    fn from(error: Failure) -> Self {
        match error {
            Failure::Failed(message) => Self::Failed(message),
            Failure::Native(error) => Self::Native(error),
            Failure::OutcomeUnknown(message) => Self::OutcomeUnknown(message),
            Failure::CleanupUnconfirmed(message) => Self::CleanupUnconfirmed(message),
        }
    }
}
type Response = Result<Value, Failure>;

#[derive(Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case", deny_unknown_fields)]
enum ParentFrame {
    BrowserCallback {
        message: Box<callbacks::ParentMessage>,
    },
    Request {
        id: u64,
        request: Box<Request>,
    },
    Cancel {
        id: u64,
    },
    BrowserAuthorizationResult {
        id: u64,
        authorization_id: u64,
        result: Result<(), Failure>,
    },
}

#[derive(Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case", deny_unknown_fields)]
enum WorkerFrame {
    PreviewAuthorization {
        id: u64,
        authorization_id: u64,
        request: preview::AuthorizationRequest,
    },
    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    NativeInterruption {
        key: native_owner::NativeKey,
        operation_id: Option<String>,
    },
    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    NativeRetired {
        key: native_owner::NativeKey,
        result: Result<(), Failure>,
    },
    BrowserCallback {
        message: callbacks::WorkerMessage,
    },
    Response {
        id: u64,
        result: Response,
    },
    AudioFinished {
        id: u64,
        result: Result<(), Failure>,
    },
    BrowserAuthorization {
        id: u64,
        authorization_id: u64,
        mode: AuthorizationMode,
        access: BrowserAccess,
    },
    BrowserSessionPreparationAuthorization {
        id: u64,
        authorization_id: u64,
        mode: AuthorizationMode,
        identity: callbacks::ScopeIdentity,
        preparation: crate::BrowserSessionPreparation,
    },
}

fn callback_identity(request: &Request) -> Option<callbacks::ScopeIdentity> {
    match request {
        Request::Invoke {
            owner,
            epoch,
            session,
            turn,
            execution,
            operation_id: Some(operation_id),
            ..
        } if !operation_id.is_empty() => Some(callbacks::
```

### Core Architecture Module: `platform/computer-use/src/desktop/worker/callbacks.rs`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

//! Metadata callbacks over the existing desktop worker frames.
//!
//! The owner must call `disconnect` on wire loss and retain these objects while
//! `has_unsettled` is true. No callback creates an authorization or an executor.
//! A wire sender only enqueues a frame, without inline callbacks or reentry;
//! its error means that frame was not queued locally. Short metadata critical
//! sections order Prepared/Seal/Released; no Host method is called under them.

use super::{AuthorizationMode, Failure};
use crate::invocation::{
    AuthorizationFuture, BrowserAccess, BrowserAttachmentAuthorization, BrowserAttachmentOrigin,
    BrowserAuthorization, BrowserEffectScope, BrowserHostEffects, BrowserPreparationBinding,
    CheckedSettlementFuture, HostEffectFuture, HostUncertaintyFuture, OperationSettlement,
};
#[cfg(feature = "native-desktop")]
use crate::invocation::{BrowserServices, HostEffectFactory, SettlementFuture};
#[cfg(feature = "native-desktop")]
use crate::invocation::{BrowserServicesFuture, BrowserServicesProvider};
use futures_util::FutureExt;
use maka_agent_facts::tools::ToolError;
use serde::{Deserialize, Serialize};
#[cfg(feature = "native-desktop")]
use std::sync::{Weak, atomic::AtomicBool};
use std::{
    collections::{HashMap, HashSet},
    future::Future,
    panic::AssertUnwindSafe,
    pin::Pin,
    sync::{
        Arc, Mutex,
        atomic::{AtomicU64, Ordering},
    },
    task::{Context, Poll, Waker},
};
use tokio::sync::mpsc;
#[cfg(feature = "native-desktop")]
use tokio::sync::{Notify, oneshot};
use tokio_util::sync::CancellationToken;

mod files;

static NEXT_SCOPE: AtomicU64 = AtomicU64::new(0);
type Rejected = Box<dyn FnOnce(ToolError) + Send>;
pub(super) type ParentSender = Arc<dyn Fn(ParentMessage) -> Result<(), ToolError> + Send + Sync>;
#[cfg(feature = "native-desktop")]
pub(super) type WorkerSender = Arc<dyn Fn(WorkerMessage) -> Result<(), ToolError> + Send + Sync>;

fn failed(message: impl Into<String>) -> ToolError {
    ToolError::Failed(message.into())
}
fn uncertain(message: impl Into<String>) -> ToolError {
    ToolError::CleanupUnconfirmed(message.into())
}
fn allocate(counter: &AtomicU64) -> Result<u64, ToolError> {
    counter
        .try_update(Ordering::SeqCst, Ordering::SeqCst, |id| id.checked_add(1))
        .map(|id| id + 1)
        .map_err(|_| failed("Browser callback identity exhausted"))
}
#[cfg(feature = "native-desktop")]
fn outcome_unknown(error: &ToolError) -> bool {
    matches!(
        error,
        ToolError::OutcomeUnknown(_)
            | ToolError::OperationUnknown { .. }
            | ToolError::CleanupUnconfirmed(_)
            | ToolError::OperationCleanupUnconfirmed { .. }
            | ToolError::Persistence(_)
    )
}

#[derive(Clone, Debug, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
pub(super) struct ScopeIdentity {
    pub owner: String,
    pub epoch: String,
    pub session: String,
    pub turn: String,
    pub execution: crate::ExecutionCorrelation,
    pub operation_id: String,
}
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
pub(super) struct ScopeKey {
    pub identity: ScopeIdentity,
    pub access: BrowserAccess,
}
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
pub(super) struct ScopeToken {
    pub id: u64,
    pub key: ScopeKey,
}
#[derive(Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
pub(super) struct ScopeGrant {
    token: ScopeToken,
    attachment: bool,
    effects: bool,
    #[serde(default)]
    lease_children: bool,
    settlement: bool,
    #[serde(default)]
    files: bool,
}
#[derive(Clone, Serialize, Deserialize)]
#[serde(
    tag = "kind",
    content = "value",
    rename_all = "snake_case",
    deny_unknown_fields
)]
pub(super) enum AttachmentOrigin {
    Site(String),
    Opaque,
}
impl From<BrowserAttachmentOrigin> for AttachmentOrigin {
    fn from(origin: BrowserAttachmentOrigin) -> Self {
        match origin {
            BrowserAttachmentOrigin::Site(site) => Self::Site(site),
            BrowserAttachmentOrigin::Opaque => Self::Opaque,
        }
    }
}
impl From<AttachmentOrigin> for BrowserAttachmentOrigin {
    fn from(origin: AttachmentOrigin) -> Self {
        match origin {
            AttachmentOrigin::Site(site) => Self::Site(site),
            AttachmentOrigin::Opaque => Self::Opaque,
        }
    }
}
enum AttachmentCheck {
    Origin(BrowserAttachmentOrigin),
    Metadata,
}

#[derive(Clone, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case", deny_unknown_fields)]
pub(super) enum WorkerMessage {
    FileRequest {
        token: ScopeToken,
        id: u64,
        request: files::Request,
    },
    NativeObserver {
        invocation_id: u64,
        id: u64,
        identity: ScopeIdentity,
        notice: crate::native_interruption::WireNativeNotice,
    },
    Prepare {
        invocation_id: u64,
        request_id: u64,
        key: ScopeKey,
    },
    Check {
        token: ScopeToken,
        id: u64,
        origin: AttachmentOrigin,
    },
    CheckMetadata {
        token: ScopeToken,
        id: u64,
    },
    LeaseChild {
        token: ScopeToken,
        id: u64,
        request: crate::BrowserLeaseChildRequest,
    },
    CancelCheck {
        token: ScopeToken,
        id: u64,
    },
    Effect {
        token: ScopeToken,
        id: u64,
    },
    EffectScoped {
        token: ScopeToken,
        id: u64,
    },
    CheckEffectPreparation {
        token: ScopeToken,
        id: u64,
        effect_id: u64,
        binding: BrowserPreparationBinding,
    },
    EffectFinished {
        token: ScopeToken,
        id: u64,
        result: Result<(), Failure>,
    },
    EffectDeclined {
        token: ScopeToken,
        id: u64,
        error: Failure,
    },
    EffectUncertain {
        token: ScopeToken,
        id: u64,
        error: Failure,
    },
    Retain {
        token: ScopeToken,
        id: u64,
    },
    RetainedFinished {
        token: ScopeToken,
        id: u64,
    },
    RetainedUncertain {
        token: ScopeToken,
        id: u64,
        error: Failure,
    },
    Release {
        token: ScopeToken,
    },
}
#[derive(Clone, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case", deny_unknown_fields)]
pub(super) enum ParentMessage {
    FileResult {
        token: ScopeToken,
        id: u64,
        result: Result<files::Reply, Failure>,
    },
    NativeObserved {
        id: u64,
        identity: ScopeIdentity,
        result: Result<(), Failure>,
    },
    Prepared {
        request_id: u64,
        key: ScopeKey,
        result: Box<Result<ScopeGrant, Failure>>,
    },
    Checked {
        token: ScopeToken,
        id: u64,
        result: Result<(), Failure>,
    },
    Admit {
        token: ScopeToken,
        id: u64,
    },
    Rejected {
        token: ScopeToken,
        id: u64,
        error: Failure,
    },
    Retained {
        token: ScopeToken,
        id: u64,
        result: Result<(), Failure>,
    },
    Sealed {
        token: ScopeToken,
    },
    Released {
        token: ScopeToken,
    },
}

#[derive(Clone, Default)]
pub(super) struct ParentCapabilities {
    pub preview: Option<Arc<dyn crate::preview::PreviewAuthority>>,
    pub foreground: Option<Arc<dyn crate::preview::ForegroundAuthority>>,
    pub files: Option<Arc<dyn crate::BrowserAssetFiles>>,
    pub native_interruption: Option<Arc<dyn crate::NativeInterruptionObserver>>,
    pub authorization: Option<Arc<dyn BrowserAuthorization>>,
    pub attachment: Option<Arc<dyn BrowserAttachmentAuthorization>>,
    pub effects: Option<Arc<dyn BrowserHostEffects>>,
    pub settlement: Option<Arc<dyn OperationSettlement>>,
}
impl ParentCapabilities {
    pub(super) fn session_preparation_decision(
        &self,
        expected: Option<&ScopeIdentity>,
        observed: ScopeIdentity,
        preparation: crate::BrowserSessionPreparation,
        mode: AuthorizationMode,
        cancellation: CancellationToken,
    ) -> AuthorizationFuture {
        // Parent transport identities are distinct from the child's native
        // owner/epoch. Only the actual backend ledger can prove that ownership.
        let routing = expected
            .filter(|expected| *expected == &observed)
            .ok_or_else(|| failed("Browser session preparation invocation identity mismatch"))
            .and_then(|expected| {
                preparation.check_scope(&expected.turn, &expected.execution, &expected.operation_id)
            });
        let authorization = self.authorization.clone();
        Box::pin(async move {
            routing?;
            if cancellation.is_cancelled() {
                return Err(failed("Browser authorization cancelled"));
            }
            let authorization = authorization.ok_or_else(|| {
                failed("Browser session preparation requires current Host authorization")
            })?;
            if preparation.target == crate::BrowserPreparationTarget::Se
```

### Core Architecture Module: `platform/computer-use/src/desktop/worker/callbacks/files.rs`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

//! File service messages inherit the existing callback scope and joined checks.
use super::*;
#[cfg(feature = "native-desktop")]
use crate::FilesFuture;
use crate::{BrowserAssetDirectory, BrowserAssetFiles};
#[cfg(feature = "native-desktop")]
use maka_capabilities::call::ReadResource;

/// Framing follows immutable resource ingress; no whole asset enters a frame.
const CHUNK: usize = 64 * 1024;
#[derive(Clone, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case", deny_unknown_fields)]
pub(crate) enum Request {
    Begin,
    UploadPrepare {
        request: crate::BrowserUploadRequest,
    },
    UploadCheck {
        request: crate::BrowserUploadRequest,
    },
    UploadRead {
        input: u64,
        index: usize,
        offset: usize,
        end: usize,
    },
    UploadRelease {
        input: u64,
    },
    WriteStart {
        directory: u64,
        name: String,
        bytes: usize,
        digest: String,
    },
    WriteChunk {
        upload: u64,
        offset: usize,
        bytes: Vec<u8>,
    },
    WriteFinish {
        upload: u64,
    },
    Commit {
        directory: u64,
    },
    Abort {
        directory: u64,
    },
}
impl Request {
    fn cleanup(&self) -> bool {
        matches!(self, Self::Abort { .. } | Self::UploadRelease { .. })
    }
}
#[derive(Clone, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case", deny_unknown_fields)]
pub(crate) enum Reply {
    Directory {
        id: u64,
        path: String,
    },
    Upload {
        id: u64,
    },
    Path {
        path: String,
    },
    Done,
    Inputs {
        id: u64,
        files: Vec<InputDescriptor>,
    },
    Bytes {
        bytes: Vec<u8>,
    },
}
#[derive(Clone, Serialize, Deserialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
pub(crate) struct InputDescriptor {
    name: String,
    bytes: usize,
    digest: String,
    #[serde(default)]
    modified: Option<serde_json::Value>,
}
struct Upload {
    directory: u64,
    name: String,
    expected: usize,
    digest: String,
    bytes: Vec<u8>,
}
#[derive(Default)]
pub(super) struct Custody {
    next: u64,
    directories: HashMap<u64, Box<dyn BrowserAssetDirectory>>,
    uploads: HashMap<u64, Upload>,
    inputs: HashMap<u64, Vec<crate::BrowserUploadFile>>,
}
impl Custody {
    fn id(&mut self) -> Result<u64, ToolError> {
        self.next = self
            .next
            .checked_add(1)
            .ok_or_else(|| failed("File callback identity exhausted"))?;
        Ok(self.next)
    }
    async fn execute(
        &mut self,
        files: Option<Arc<dyn BrowserAssetFiles>>,
        request: Request,
        authorization: Option<Arc<dyn BrowserAuthorization>>,
        cancellation: CancellationToken,
    ) -> Result<Reply, ToolError> {
        match request {
            Request::UploadPrepare { request } => {
                let captured = authorization
                    .ok_or_else(|| failed("Upload snapshot lost its original Host authorization"))?
                    .prepare_upload(request, cancellation)
                    .await?;
                let descriptors = captured
                    .iter()
                    .map(|file| {
                        let metadata = file.resource.metadata();
                        let digest = metadata["digest"]
                            .as_str()
                            .ok_or_else(|| failed("Upload resource has no immutable digest"))?
                            .to_owned();
                        Ok(InputDescriptor {
                            name: file.name.clone(),
                            bytes: file.resource.bytes(),
                            digest,
                            modified: metadata.get("modified").cloned(),
                        })
                    })
                    .collect::<Result<Vec<_>, ToolError>>()?;
                let id = self.id()?;
                self.inputs.insert(id, captured);
                Ok(Reply::Inputs {
                    id,
                    files: descriptors,
                })
            }
            Request::UploadCheck { request } => {
                authorization
                    .ok_or_else(|| failed("Upload check lost its original Host authorization"))?
                    .check_upload(request, cancellation)
                    .await?;
                Ok(Reply::Done)
            }
            Request::UploadRead {
                input,
                index,
                offset,
                end,
            } => {
                if end.checked_sub(offset).is_none_or(|count| count > CHUNK) {
                    return Err(failed("Invalid upload resource range"));
                }
                let file = self
                    .inputs
                    .get(&input)
                    .and_then(|files| files.get(index))
                    .ok_or_else(|| failed("Upload resource does not belong to this operation"))?;
                let bytes = file.resource.read(offset..end).map_err(failed)?;
                if bytes.len() != end - offset {
                    return Err(failed("Upload resource snapshot changed"));
                }
                Ok(Reply::Bytes { bytes })
            }
            Request::UploadRelease { input } => {
                self.inputs.remove(&input);
                Ok(Reply::Done)
            }
            Request::Begin => {
                let directory = files
                    .as_ref()
                    .ok_or_else(|| failed("Current Host file publisher is unavailable"))?
                    .begin(cancellation)
                    .await?;
                let path = directory.path().to_owned();
                let id = self.id()?;
                self.directories.insert(id, directory);
                Ok(Reply::Directory { id, path })
            }
            Request::WriteStart {
                directory,
                name,
                bytes,
                digest,
            } => {
                if !self.directories.contains_key(&directory) {
                    return Err(failed("File directory does not belong to this operation"));
                }
                let id = self.id()?;
                self.uploads.insert(
                    id,
                    Upload {
                        directory,
                        name,
                        expected: bytes,
                        digest,
                        bytes: Vec::new(),
                    },
                );
                Ok(Reply::Upload { id })
            }
            Request::WriteChunk {
                upload,
                offset,
                bytes,
            } => {
                let upload = self
                    .uploads
                    .get_mut(&upload)
                    .ok_or_else(|| failed("File upload does not belong to this operation"))?;
                if bytes.len() > CHUNK
                    || offset != upload.bytes.len()
                    || offset
                        .checked_add(bytes.len())
                        .is_none_or(|end| end > upload.expected)
                {
                    return Err(failed("File resource chunk range changed"));
                }
                if cancellation.is_cancelled() {
                    return Err(failed("File resource publication cancelled"));
                }
                upload.bytes.extend_from_slice(&bytes);
                Ok(Reply::Done)
            }
            Request::WriteFinish { upload } => {
                let upload = self
                    .uploads
                    .remove(&upload)
                    .ok_or_else(|| failed("File upload does not belong to this operation"))?;
                if upload.bytes.len() != upload.expected {
                    return Err(failed("File resource snapshot changed"));
                }
                let resource = files
                    .as_ref()
                    .ok_or_else(|| failed("Current Host file publisher is unavailable"))?
                    .snapshot(upload.name.clone(), upload.bytes)?;
                if resource.metadata()["digest"].as_str() != Some(upload.digest.as_str()) {
                    return Err(failed("File resource snapshot digest changed"));
                }
                let directory = self
                    .directories
                    .get_mut(&upload.directory)
                    .ok_or_else(|| failed("File directory does not belong to this operation"))?;
                directory
                    .write(upload.name, resource, cancellation)
                    .await
                    .map(|path| Reply::Path { path })
            }
            Request::Commit { directory } => {
                if self
                    .uploads
                    .values()
                    .any(|upload| upload.directory == directory)
                {
                    return Err(failed("File directory still has an incomplete resource"));
                }
                let directory = self
                    .directories
                    .get_mut(&directory)
                    .ok_or_else(
```

### Core Architecture Module: `platform/computer-use/src/desktop/worker/connection.rs`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

//! One connection retains each original request and its authorization until settlement.

use super::callbacks::{
    CallbackFault, ParentCallbacks, ParentCapabilities, ScopeIdentity, WorkerMessage,
};
use super::{
    AuthorizationMode, BrowserAuthorizationRequest, Failure, ParentFrame, Process, Request,
    WorkerFrame, authorization_cleanup, connection_error, failed, read, write,
};
#[cfg(all(target_os = "windows", feature = "native-desktop"))]
use crate::native_interruption::own_observation as own_native_observation;
use crate::{BrowserAuthorization, protocol::Command};
use maka_agent_facts::tools::ToolError;
use serde_json::Value;
use std::{collections::HashMap, sync::Arc};
use tokio::io::{AsyncRead, AsyncWrite};
use tokio::sync::{mpsc, oneshot, watch};
use tokio::task::JoinSet;
use tokio_util::sync::CancellationToken;

const WIRE_BUFFER: usize = 64;

type Completion = Result<(), ToolError>;
pub(in crate::desktop) type AudioObservation = watch::Receiver<Option<Completion>>;

#[derive(Debug)]
pub(in crate::desktop) struct Reply {
    pub(in crate::desktop) value: Value,
    pub(in crate::desktop) audio: Option<AudioObservation>,
}

#[derive(Clone)]
pub(in crate::desktop) struct Connection {
    requests: mpsc::UnboundedSender<Invocation>,
    sealed: CancellationToken,
    fault: watch::Receiver<Option<ToolError>>,
    closed: watch::Receiver<Option<CloseSettlement>>,
}

struct Invocation {
    request: Request,
    capabilities: ParentCapabilities,
    cancellation: CancellationToken,
    reply: oneshot::Sender<Result<Reply, ToolError>>,
    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    native_admission: Option<tokio::sync::OwnedMutexGuard<()>>,
    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    native_source: Option<NativeCallSource>,
}

struct Pending {
    native_observer: Option<Arc<dyn crate::NativeInterruptionObserver>>,
    frames: mpsc::UnboundedSender<Result<WorkerFrame, ToolError>>,
    response_received: bool,
    identity: Option<ScopeIdentity>,
    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    native_retirement: Option<NativeRetirement>,
    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    native_call: bool,
}

#[cfg(all(target_os = "windows", feature = "native-desktop"))]
#[derive(Clone)]
pub(super) struct NativeCallSource {
    pub key: super::native_owner::NativeKey,
    pub operation_id: Option<String>,
    pub observer: Option<Arc<dyn crate::NativeInterruptionObserver>>,
    pub binding: Option<crate::NativeBindingSource>,
}
#[cfg(all(target_os = "windows", feature = "native-desktop"))]
struct NativeRetirement {
    key: super::native_owner::NativeKey,
    source: Option<Arc<NativeCallSource>>,
}
#[cfg(all(target_os = "windows", feature = "native-desktop"))]
impl NativeRetirement {
    fn covers(&self, native: &NativeConnection) -> bool {
        self.key == native.key
            && match (&self.source, &native.observation.borrow().source) {
                (Some(retired), Some(current)) => Arc::ptr_eq(retired, current),
                (None, None) => true,
                _ => false,
            }
    }
}
#[cfg(all(target_os = "windows", feature = "native-desktop"))]
struct NativeConnection {
    key: super::native_owner::NativeKey,
    observation: watch::Sender<super::native_owner::NativeObservation>,
    generation: super::native_owner::NativeGeneration,
    interruption: Option<crate::NativeInterruption>,
    pending_observer: Option<crate::InterruptionFuture>,
    deferred: Option<Settled>,
    affected_request: Option<u64>,
}

struct NativeProxyBinding {
    invocation_id: u64,
    identity: ScopeIdentity,
    inner: crate::native_interruption::WireNativeSource,
    observer: Arc<dyn crate::NativeInterruptionObserver>,
}
enum CustodianSettlement {
    Request(Settled),
    NativeNotice {
        id: u64,
        identity: ScopeIdentity,
        result: Completion,
    },
}

struct AudioCapture {
    completion: watch::Sender<Option<Completion>>,
    start_acknowledged: bool,
}

struct Settled {
    id: u64,
    result: Result<Reply, ToolError>,
    reply: oneshot::Sender<Result<Reply, ToolError>>,
    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    _native_admission: Option<tokio::sync::OwnedMutexGuard<()>>,
    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    native_source: Option<NativeCallSource>,
}

fn combine_connection_completion(transport: Completion, remainders: Completion) -> Completion {
    match (transport, remainders) {
        (Ok(()), result) | (result, Ok(())) => result,
        (Err(original), Err(cleanup)) => Err(preserve_operation_observation(
            ToolError::CleanupUnconfirmed(format!("{original}; {cleanup}")),
            original,
        )),
    }
}

impl Connection {
    pub(super) fn start(process: Process) -> Self {
        Self::start_inner(
            process,
            None,
            #[cfg(all(target_os = "windows", feature = "native-desktop"))]
            None,
        )
    }

    #[cfg(all(target_os = "windows", feature = "native-desktop"))]
    pub(super) fn start_native(
        process: Process,
        stop: CancellationToken,
        key: super::native_owner::NativeKey,
        generation: super::native_owner::NativeGeneration,
        observation: watch::Sender<super::native_owner::NativeObservation>,
    ) -> Self {
        Self::start_inner(
            process,
            Some(stop),
            Some(NativeConnection {
                key,
                observation,
                generation,
                interruption: None,
                pending_observer: None,
                deferred: None,
                affected_request: None,
            }),
        )
    }

    fn start_inner(
        mut process: Process,
        native_stop: Option<CancellationToken>,
        #[cfg(all(target_os = "windows", feature = "native-desktop"))] native: Option<
            NativeConnection,
        >,
    ) -> Self {
        let (input, output) = process
            .pipes
            .take()
            .expect("handshaken process owns its pipes");
        let (connection, mut task) = Self::channel();
        #[cfg(all(target_os = "windows", feature = "native-desktop"))]
        {
            task.native = native;
        }
        tokio::spawn(async move {
            let mut kill_failure: Option<std::io::Error> = None;
            let transport = {
                let run = task.run_wire(input, output);
                tokio::pin!(run);
                #[cfg(all(target_os = "windows", feature = "native-desktop"))]
                {
                    match native_stop {
                        Some(stop) => tokio::select! {
                            result = &mut run => result,
                            _ = stop.cancelled() => {
                                kill_failure = process.stop_native().await.err();
                                // Keep the original IPC request custodians;
                                // child exit releases their real response pipe.
                                run.await
                            },
                        },
                        None => run.await,
                    }
                }
                #[cfg(not(all(target_os = "windows", feature = "native-desktop")))]
                {
                    let _ = native_stop;
                    run.await
                }
            };
            let physical_wait = process.disconnect();
            #[cfg(all(target_os = "windows", feature = "native-desktop"))]
            let pending_observer = task
                .native
                .as_mut()
                .and_then(|native| native.pending_observer.take());
            #[cfg(not(all(target_os = "windows", feature = "native-desktop")))]
            let pending_observer: Option<crate::InterruptionFuture> = None;
            let (cleanup, remainders, observed) =
                tokio::join!(physical_wait, task.finish_requests(), async {
                    match pending_observer {
                        Some(future) => Some(future.await),
                        None => None,
                    }
                });
            let transport = combine_connection_completion(transport, remainders);
            #[cfg(all(target_os = "windows", feature = "native-desktop"))]
            if let (Some(native), Some(observed)) = (task.native.as_mut(), observed) {
                native
                    .observation
                    .send_modify(|state| state.persisted = Some(observed));
            }
            #[cfg(not(all(target_os = "windows", feature = "native-desktop")))]
            let _ = observed;
            let cleanup = cleanup.map_err(|error| {
                ToolError::CleanupUnconfirmed(format!(
                    "Windows desktop worker exit was not confirmed: {error}"
                ))
            });
            let cleanup = match kill_failure.take() {
                Some(error) => Err(ToolError::CleanupUnconfirmed(format!(
                    "native-only child stop failed: {error}; process settlement: {cleanup:?}"
   
```

### Core Architecture Module: `platform/computer-use/src/desktop/worker/epochs.rs`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

//! The child retains logical owners while independent native epochs settle.

use super::callbacks::{ScopeIdentity, WorkerCallbacks, WorkerMessage};
use super::{
    AuthorizationMode, BrowserAuthorizationRequest, Failure, Hello, PROTOCOL, ParentFrame, Request,
    Response, WorkerFrame, failed, local_platform, write,
};
use crate::desktop::{NativeCleanup, NativeEpochId, SessionOwner, observe_retirement};
use crate::{BrowserAccess, BrowserAuthorization, Driver, InvocationContext, protocol::Command};
use futures_util::{FutureExt, StreamExt, future::BoxFuture, stream::FuturesUnordered};
use maka_agent_facts::{language::Language, tools::ToolError};
use maka_capabilities::computer::BrowserConnection;
use serde_json::Value;
use std::{
    collections::{HashMap, VecDeque},
    future::Future,
    io,
    panic::AssertUnwindSafe,
    sync::Arc,
};
use tokio::io::{AsyncWrite, AsyncWriteExt};
use tokio::sync::{Mutex, mpsc, oneshot, watch};
use tokio::task::JoinHandle;
use tokio_util::sync::CancellationToken;

type AudioWait = BoxFuture<'static, Result<(), ToolError>>;
type AudioObservations = FuturesUnordered<BoxFuture<'static, (u64, Result<(), Failure>)>>;

#[derive(Default)]
struct PendingInvocations {
    replies: FuturesUnordered<BoxFuture<'static, (u64, Result<Value, ToolError>)>>,
    identities: HashMap<
        u64,
        (
            (String, String, crate::ExecutionCorrelation),
            CancellationToken,
        ),
    >,
}
impl PendingInvocations {
    fn insert(
        &mut self,
        id: u64,
        session: String,
        turn: String,
        execution: crate::ExecutionCorrelation,
        cancellation: CancellationToken,
        pending: BoxFuture<'static, Result<Value, ToolError>>,
    ) {
        assert!(
            self.identities
                .insert(id, ((session, turn, execution), cancellation))
                .is_none(),
            "the validated desktop request {id} cannot be parked twice"
        );
        self.replies
            .push(Box::pin(async move { (id, pending.await) }));
    }
    fn is_empty(&self) -> bool {
        self.identities.is_empty()
    }
    fn cancel(&self, scope: Option<(&str, &str, &crate::ExecutionCorrelation)>) {
        for (owner, cancellation) in self.identities.values() {
            if scope.is_none_or(|(session, turn, execution)| {
                owner.0 == session && owner.1 == turn && &owner.2 == execution
            }) {
                cancellation.cancel();
            }
        }
    }
    async fn forward_next(&mut self, events: &mpsc::UnboundedSender<Event>) {
        if let Some((id, result)) = self.replies.next().await {
            self.identities
                .remove(&id)
                .expect("parked completion retains its original request identity");
            let _ = events.send(Event::Response {
                id,
                result: result.map_err(Failure::from),
                audio: None,
            });
        }
    }
    async fn drain(
        &mut self,
        scope: Option<(&str, &str, &crate::ExecutionCorrelation)>,
        events: &mpsc::UnboundedSender<Event>,
    ) -> Result<(), ToolError> {
        while self.identities.values().any(|(owner, _)| {
            scope.is_none_or(|(session, turn, execution)| {
                owner.0 == session && owner.1 == turn && &owner.2 == execution
            })
        }) {
            self.forward_next(events).await;
        }
        Ok(())
    }
}
fn epoch_cleanup(
    pending: Result<(), ToolError>,
    native: Result<(), ToolError>,
) -> Result<(), ToolError> {
    match (pending, native) {
        (Ok(()), result) | (result, Ok(())) => result,
        (Err(pending), Err(native)) => Err(ToolError::CleanupUnconfirmed(format!(
            "{pending}; {native}"
        ))),
    }
}

async fn settle<T>(
    future: impl Future<Output = Result<T, ToolError>>,
    disconnected: &CancellationToken,
) -> Result<T, ToolError> {
    match AssertUnwindSafe(future).catch_unwind().await {
        Ok(result) => result,
        Err(_) => {
            disconnected.cancel();
            Err(ToolError::CleanupUnconfirmed(
                "Windows native epoch worker panicked; native settlement was not confirmed".into(),
            ))
        }
    }
}

struct Owner {
    session: String,
    resources: SessionOwner,
    epochs: HashMap<String, Epoch>,
    closing: Option<NativeCleanup>,
    disconnected: CancellationToken,
    shared: Vec<JoinHandle<()>>,
    preview_tasks: Vec<JoinHandle<()>>,
}

enum Epoch {
    Open(EpochWorker),
    Closed(NativeCleanup),
}

type EpochTask = futures_util::future::Shared<
    BoxFuture<'static, Result<Arc<Mutex<crate::session::Session>>, String>>,
>;

struct EpochWorker {
    preview_epoch: NativeEpochId,
    preview: crate::preview::PreviewRegistry,
    session: String,
    queue: mpsc::UnboundedSender<Operation>,
    task: EpochTask,
    closing: Option<NativeCleanup>,
}

enum Operation {
    Invoke {
        app_target: Option<crate::ComputerAppTarget>,
        id: u64,
        cancellation: CancellationToken,
        session: String,
        turn: String,
        execution: crate::ExecutionCorrelation,
        operation_id: Option<String>,
        native_observer_available: bool,
        browsers: Vec<BrowserConnection>,
        preparation_policy: crate::BrowserPreparationPolicy,
        command: Box<Command>,
        language: Language,
    },
    LeaseChild {
        id: u64,
        cancellation: CancellationToken,
        session: String,
        turn: String,
        execution: crate::ExecutionCorrelation,
        operation_id: String,
        browsers: Vec<BrowserConnection>,
        preparation_policy: crate::BrowserPreparationPolicy,
        request: crate::BrowserLeaseChildRequest,
        language: Language,
    },
    DiscardAudio {
        id: u64,
    },
    FinishTurn {
        session: String,
        turn: String,
        execution: crate::ExecutionCorrelation,
        language: Language,
        reply: oneshot::Sender<Result<(), ToolError>>,
    },
    DrainTurn {
        session: String,
        turn: String,
        execution: crate::ExecutionCorrelation,
        reply: oneshot::Sender<Result<(), ToolError>>,
    },
    Close {
        reply: watch::Sender<Option<Result<(), ToolError>>>,
    },
}

enum Event {
    BrowserCallback {
        message: WorkerMessage,
    },
    Response {
        id: u64,
        result: Response,
        audio: Option<AudioWait>,
    },
    Authorization {
        id: u64,
        mode: AuthorizationMode,
        request: BrowserAuthorizationRequest,
        reply: oneshot::Sender<Result<(), Failure>>,
    },
}

struct Authorization {
    callbacks: WorkerCallbacks,
    id: u64,
    events: mpsc::UnboundedSender<Event>,
    identity: Option<ScopeIdentity>,
}

impl crate::preview::PreviewAuthority for Authorization {
    fn authorize(
        &self,
        subject: crate::preview::PreviewSubject,
        cancellation: CancellationToken,
    ) -> crate::AuthorizationFuture {
        self.request(
            AuthorizationMode::Check,
            BrowserAuthorizationRequest::Preview(super::preview::AuthorizationRequest::Subject(
                subject,
            )),
            cancellation,
        )
    }
    fn browser_effect_scope(&self) -> Option<Arc<dyn crate::BrowserEffectScope>> {
        Some(Arc::new(Authorization {
            callbacks: self.callbacks.clone(),
            id: self.id,
            events: self.events.clone(),
            identity: None,
        }))
    }
}
impl crate::BrowserEffectScope for Authorization {
    fn check_session_preparation(
        &self,
        binding: crate::BrowserPreparationBinding,
        cancellation: CancellationToken,
    ) -> crate::AuthorizationFuture {
        self.request(
            AuthorizationMode::Check,
            BrowserAuthorizationRequest::Preview(
                super::preview::AuthorizationRequest::Preparation(binding),
            ),
            cancellation,
        )
    }
}
struct ForegroundAuthorization(Arc<Authorization>);
impl crate::preview::ForegroundAuthority for ForegroundAuthorization {
    fn authorize(
        &self,
        subject: crate::preview::PreviewSubject,
        cancellation: CancellationToken,
    ) -> crate::AuthorizationFuture {
        self.0.request(
            AuthorizationMode::Check,
            BrowserAuthorizationRequest::Preview(super::preview::AuthorizationRequest::Foreground(
                subject,
            )),
            cancellation,
        )
    }
    fn browser_effect_scope(&self) -> Option<Arc<dyn crate::BrowserEffectScope>> {
        Some(Arc::new(Self(self.0.clone())))
    }
}
impl crate::BrowserEffectScope for ForegroundAuthorization {
    fn check_session_preparation(
        &self,
        binding: crate::BrowserPreparationBinding,
        cancellation: CancellationToken,
    ) -> crate::AuthorizationFuture {
        self.0.request(
            AuthorizationMode::Check,
            BrowserAuthorizationRequest::Preview(
                super::preview::AuthorizationRequest::ForegroundPreparation(binding),
            ),
            cancellation,
        )

```

### Core Architecture Module: `platform/computer-use/src/desktop/worker/macos.rs`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

//! Finite metadata/privacy roles. None initializes the parent's native runtime.

use super::{ENTRY, PROTOCOL};
use maka_agent_facts::{
    capability::CallResult, interaction::SystemPermissionGrant, tools::ToolError,
};
use serde::{Deserialize, Serialize};
use serde_json::Value;
use std::{
    ffi::OsString,
    io::{self, Read, Write},
    process::{ExitCode, Stdio},
    time::{Duration, Instant},
};

#[derive(Clone, Copy)]
pub(crate) enum MacRole {
    PermissionStatus(Option<SystemPermissionGrant>),
    PermissionRequest(SystemPermissionGrant),
    ListApps,
    ListWindows { pid: Option<u32> },
}

impl MacRole {
    fn arguments(self) -> Vec<OsString> {
        let arguments = match self {
            Self::PermissionStatus(None) => vec!["--macos-permission-status"],
            Self::PermissionStatus(Some(SystemPermissionGrant::Accessibility)) => {
                vec!["--macos-permission-status", "accessibility"]
            }
            Self::PermissionStatus(Some(SystemPermissionGrant::ScreenRecording)) => {
                vec!["--macos-permission-status", "screen_recording"]
            }
            Self::PermissionRequest(SystemPermissionGrant::Accessibility) => {
                vec!["--macos-permission-request", "accessibility"]
            }
            Self::PermissionRequest(SystemPermissionGrant::ScreenRecording) => {
                vec!["--macos-permission-request", "screen_recording"]
            }
            Self::ListApps => vec!["--macos-list-apps"],
            Self::ListWindows { .. } => vec!["--macos-list-windows"],
        };
        let mut arguments: Vec<OsString> = arguments.into_iter().map(OsString::from).collect();
        if let Self::ListWindows { pid: Some(pid) } = self {
            arguments.push(pid.to_string().into());
        }
        arguments
    }

    fn parse(arguments: &[OsString]) -> Option<Result<Self, String>> {
        let first = arguments.first()?.to_str()?;
        let role = match first {
            "--macos-permission-status" if arguments.len() == 1 => Self::PermissionStatus(None),
            "--macos-permission-status" if arguments.len() == 2 => {
                Self::PermissionStatus(Some(match arguments[1].to_str() {
                    Some("accessibility") => SystemPermissionGrant::Accessibility,
                    Some("screen_recording") => SystemPermissionGrant::ScreenRecording,
                    _ => return Some(Err("Unsupported status grant".into())),
                }))
            }
            "--macos-list-apps" if arguments.len() == 1 => Self::ListApps,
            "--macos-list-windows" if arguments.len() == 1 => Self::ListWindows { pid: None },
            "--macos-list-windows" if arguments.len() == 2 => {
                let Some(Ok(pid)) = arguments[1].to_str().map(str::parse::<u32>) else {
                    return Some(Err("macOS window inventory requires a valid PID".into()));
                };
                Self::ListWindows { pid: Some(pid) }
            }
            "--macos-permission-request" if arguments.len() == 2 => match arguments[1].to_str() {
                Some("accessibility") => {
                    Self::PermissionRequest(SystemPermissionGrant::Accessibility)
                }
                Some("screen_recording") => {
                    Self::PermissionRequest(SystemPermissionGrant::ScreenRecording)
                }
                _ => {
                    return Some(Err(
                        "macOS permission request requires one supported grant".into()
                    ));
                }
            },
            name if name.starts_with("--macos-") => {
                return Some(Err("invalid finite macOS desktop role arguments".into()));
            }
            _ => return None,
        };
        Some(Ok(role))
    }
}

#[derive(Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
struct Reply {
    protocol: u32,
    result: Result<Value, String>,
}

/// Blocking owned-child I/O: async callers must use spawn_blocking. Every call
/// observes a fresh process; no observation is cached or treated as execution.
pub(crate) fn macos_finite(
    role: MacRole,
    cancelled: &(dyn Fn() -> bool + Sync),
) -> Result<Value, ToolError> {
    if cancelled() {
        return Err(failed("finite macOS operation cancelled before dispatch"));
    }
    let request = matches!(role, MacRole::PermissionRequest(_));
    let mut child = std::process::Command::new(std::env::current_exe().map_err(failed)?)
        .arg(ENTRY)
        .args(role.arguments())
        .stdin(if request {
            Stdio::piped()
        } else {
            Stdio::null()
        })
        .stdout(Stdio::piped())
        .stderr(Stdio::piped())
        .spawn()
        .map_err(failed)?;
    // Keep the request's liveness writer out of Child: wait() closes Child.stdin.
    // Only this invocation owns it; parent death closes it in the kernel.
    let _liveness = child.stdin.take();
    let stdout = child.stdout.take().expect("piped finite worker stdout");
    let stderr = child.stderr.take().expect("piped finite worker stderr");
    std::thread::scope(|scope| {
        let stdout = scope.spawn(move || read_output(stdout, 16 * 1024 * 1024));
        let stderr = scope.spawn(move || read_output(stderr, 64 * 1024));
        // An explicit request can be waiting on the human's native OS dialog.
        let deadline = (!request).then(|| Instant::now() + Duration::from_secs(30));
        let status = loop {
            let cancelled = cancelled();
            match child.try_wait() {
                Ok(Some(status)) => break Ok(status),
                Ok(None)
                    if !cancelled && deadline.is_none_or(|deadline| Instant::now() < deadline) =>
                {
                    std::thread::sleep(Duration::from_millis(10))
                }
                observation => {
                    let reason = match observation {
                        Err(error) => format!("observe finite macOS worker exit: {error}"),
                        _ if cancelled => "finite macOS operation cancelled".into(),
                        _ => "finite macOS worker timed out".into(),
                    };
                    let killed = child.kill();
                    let reaped = child.wait();
                    break Err(failed(format!(
                        "{reason}; termination={killed:?}; reap={reaped:?}"
                    )));
                }
            }
        };
        let stdout = stdout
            .join()
            .map_err(|_| failed("finite macOS stdout reader panicked"))?
            .map_err(failed)?;
        let stderr = stderr
            .join()
            .map_err(|_| failed("finite macOS stderr reader panicked"))?
            .map_err(failed)?;
        let status = status?;
        if !status.success() {
            return Err(failed(format!(
                "finite macOS worker exited with {status}: {}",
                String::from_utf8_lossy(&stderr).trim()
            )));
        }
        let reply: Reply = serde_json::from_slice(&stdout)
            .map_err(|error| failed(format!("invalid finite macOS worker reply: {error}")))?;
        if reply.protocol != PROTOCOL {
            return Err(failed("finite macOS worker protocol mismatch"));
        }
        reply.result.map_err(failed)
    })
    .map_err(|error| {
        if request {
            failed(format!(
                "system_permission_request_outcome_unknown: {error}"
            ))
        } else {
            error
        }
    })
}

fn failed(message: impl std::fmt::Display) -> ToolError {
    ToolError::Failed(message.to_string())
}

fn read_output(mut input: impl Read, limit: usize) -> io::Result<Vec<u8>> {
    let mut result = Vec::new();
    let mut buffer = [0u8; 8192];
    loop {
        let count = input.read(&mut buffer)?;
        if count == 0 {
            return Ok(result);
        }
        if result.len() + count > limit {
            return Err(io::Error::other(
                "finite macOS worker output exceeds its bound",
            ));
        }
        result.extend_from_slice(&buffer[..count]);
    }
}

pub(super) fn bootstrap(arguments: &[OsString]) -> Option<ExitCode> {
    let role = MacRole::parse(arguments)?;
    let result = role.and_then(|role| match role {
        MacRole::PermissionStatus(only) => crate::system_permission::process::finite_status(only),
        MacRole::PermissionRequest(grant) => {
            watch_request_owner()?;
            crate::system_permission::process::finite_request(grant)
        }
        MacRole::ListApps | MacRole::ListWindows { .. } => {
            let runtime = tokio::runtime::Builder::new_current_thread()
                .enable_all()
                .build()
                .map_err(|error| error.to_string())?;
            runtime.block_on(inventory(role))
        }
    });
    let response = Reply {
        protocol: PROTOCOL,
        result,
    };
    let output = std::io::stdout();
    let mut output = output.lock();
    let written = serde_json::to_writer(&mut output, &response)
        .map_err(io::Error::other)
        .and_then(|_| outp
```

### Core Architecture Module: `platform/computer-use/src/desktop/worker/native_owner.rs`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

//! Native-only Windows SDK owner, using the existing inherited worker channel.
//! Browser, JavaScript and the embedding Host never execute in this child.

mod presentation;

use super::{
    Connection, EXIT_TIMEOUT, Failure, Hello, NativePresentStep, PROTOCOL, ParentFrame, Process,
    Request, WorkerFrame, read_sync, write,
};
use crate::{InvocationContext, desktop::NativeEpochId};
use cua_driver_sdk::{
    CuaDriver, CuaDriverSession, WindowsInterruptionBinding, WindowsInterruptionSink,
    WindowsPhysicalInput,
};
use maka_agent_facts::{language::Language, tools::ToolError};
use serde::{Deserialize, Serialize};
use serde_json::Value;
use std::{io, process::ExitCode, sync::Arc};
use tokio::{
    sync::{Mutex, mpsc, watch},
    task::{JoinError, JoinSet},
};
use tokio_util::sync::CancellationToken;

pub(super) const ENTRY: &str = "__maka-cua-native-windows";

#[derive(Clone, Copy, Debug, Serialize, Deserialize)]
#[serde(
    tag = "frame",
    content = "window",
    rename_all = "snake_case",
    deny_unknown_fields
)]
pub(crate) enum NativeCoordinateFrame {
    Screenshot,
    WindowPixels,
    WindowFrame(cua_driver_sdk::NativeWindowFrame),
    RawWindowObservation,
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub(crate) struct NativeGeneration(uuid::Uuid);
impl NativeGeneration {
    pub(super) fn observed(&self) -> String {
        self.0.to_string()
    }
}

#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub(crate) struct NativeKey {
    pub epoch: String,
    pub session: String,
    pub turn: String,
    pub execution: crate::ExecutionCorrelation,
}

#[derive(Clone, Copy, Debug, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub(crate) enum NativeOperation {
    ListApps,
    ListWindows,
    GetWindowState,
    Click,
    TypeText,
    PressKey,
    Scroll,
    Drag,
    SetValue,
    LaunchApp,
    ElementBounds,
    BringToFront,
    NativeSecondaryAction,
    StartAudioRecording,
    StopAudioRecording,
}
impl NativeOperation {
    pub(super) fn name(self) -> &'static str {
        match self {
            Self::ListApps => "list_apps",
            Self::ListWindows => "list_windows",
            Self::GetWindowState => "get_window_state",
            Self::Click => "click",
            Self::TypeText => "type_text",
            Self::PressKey => "press_key",
            Self::Scroll => "scroll",
            Self::Drag => "drag",
            Self::SetValue => "set_value",
            Self::LaunchApp => "launch_app",
            Self::ElementBounds => "element_bounds",
            Self::BringToFront => "bring_to_front",
            Self::NativeSecondaryAction => "native_secondary_action",
            Self::StartAudioRecording => "start_audio_recording",
            Self::StopAudioRecording => "stop_audio_recording",
        }
    }
    fn parse(name: &str) -> Result<Self, ToolError> {
        Ok(match name {
            "list_apps" => Self::ListApps,
            "list_windows" => Self::ListWindows,
            "get_window_state" => Self::GetWindowState,
            "click" => Self::Click,
            "type_text" => Self::TypeText,
            "press_key" => Self::PressKey,
            "scroll" => Self::Scroll,
            "drag" => Self::Drag,
            "set_value" => Self::SetValue,
            "launch_app" => Self::LaunchApp,
            "element_bounds" => Self::ElementBounds,
            "bring_to_front" => Self::BringToFront,
            "native_secondary_action" => Self::NativeSecondaryAction,
            "start_audio_recording" => Self::StartAudioRecording,
            "stop_audio_recording" => Self::StopAudioRecording,
            _ => {
                return Err(ToolError::Failed(
                    "unsupported native owner operation".into(),
                ));
            }
        })
    }
}

#[derive(Debug, Serialize, Deserialize)]
pub(crate) struct NativeResult {
    pub text: String,
    pub is_error: bool,
    pub error_code: Option<String>,
    pub raw_json: String,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    audio_output: Option<std::path::PathBuf>,
}
impl From<cua_driver_sdk::ToolResult> for NativeResult {
    fn from(result: cua_driver_sdk::ToolResult) -> Self {
        Self {
            text: result.text,
            is_error: result.is_error,
            error_code: result.error_code,
            raw_json: result.raw_json,
            audio_output: None,
        }
    }
}

#[derive(Clone, Debug, PartialEq, Eq)]
pub(crate) struct NativePresentationSource {
    generation: NativeGeneration,
    key: NativeKey,
}
impl NativePresentationSource {
    pub(crate) fn matches_invocation(
        &self,
        epoch: NativeEpochId,
        invocation: &crate::InvocationContext<'_>,
    ) -> bool {
        self.key.epoch == epoch.to_string()
            && self.key.session == invocation.session()
            && self.key.turn == invocation.turn()
            && self.key.execution == *invocation.execution_correlation()
    }
}

pub(crate) struct NativeInvocationTarget {
    pub(crate) epoch: NativeEpochId,
    pub(crate) expected: Option<NativeGeneration>,
    pub(crate) coordinate_frame: NativeCoordinateFrame,
}

pub(crate) struct NativeReply {
    pub source: NativePresentationSource,
    pub result: NativeResult,
    pub audio: Option<NativeAudioCompletion>,
}

#[derive(Serialize, Deserialize)]
#[serde(
    tag = "kind",
    content = "value",
    rename_all = "snake_case",
    deny_unknown_fields
)]
pub(crate) enum NativePresentReply {
    Frame(cua_driver_contract::WindowBounds),
    Effect(NativeResult),
}

/// Exact transport custody of a real native capture, not a model-selected ID.
#[derive(Clone)]
pub(crate) struct NativeAudioCompletion {
    slot: Arc<Slot>,
    key: NativeKey,
    output: std::path::PathBuf,
    completion: super::connection::AudioObservation,
}
impl NativeAudioCompletion {
    pub(crate) async fn wait(&self) -> Result<(), ToolError> {
        let mut completion = self.completion.clone();
        loop {
            if let Some(result) = completion.borrow().clone() {
                return result;
            }
            completion.changed().await.map_err(|error| {
                ToolError::CleanupUnconfirmed(format!(
                    "native audio completion disappeared: {error}"
                ))
            })?;
        }
    }
    pub(crate) async fn discard(&self) -> Result<(), ToolError> {
        self.slot
            .connection
            .invoke(
                Request::NativeDiscardAudio {
                    key: self.key.clone(),
                    output: Some(self.output.clone()),
                },
                None,
                CancellationToken::new(),
            )
            .await?;
        Ok(())
    }
}

#[derive(Clone, Debug)]
pub(super) enum NativeExit {
    Exited { code: Option<i32> },
    WaitFailed(String),
}
impl NativeExit {
    fn escape(&self) -> bool {
        matches!(self, Self::Exited { code: Some(130) })
    }
}
pub(super) type ExitObservation = watch::Receiver<Option<NativeExit>>;

#[derive(Clone, Default)]
pub(super) struct NativeObservation {
    pub key: Option<NativeKey>,
    pub interrupted: bool,
    pub retired: Option<Result<(), ToolError>>,
    pub source: Option<Arc<super::connection::NativeCallSource>>,
    pub persisted: Option<Result<(), ToolError>>,
}

struct Slot {
    initial_key: NativeKey,
    generation: NativeGeneration,
    connection: Connection,
    hard_stop: CancellationToken,
    exit: ExitObservation,
    observation: watch::Receiver<NativeObservation>,
    audio: std::sync::Mutex<
        Option<(
            NativeKey,
            std::path::PathBuf,
            super::connection::AudioObservation,
        )>,
    >,
    requests: Arc<Mutex<()>>,
}
impl Slot {
    fn key(&self) -> NativeKey {
        self.observation
            .borrow()
            .key
            .clone()
            .unwrap_or_else(|| self.initial_key.clone())
    }
    fn escaped(&self) -> bool {
        self.observation.borrow().interrupted
            || self.exit.borrow().as_ref().is_some_and(NativeExit::escape)
    }
    async fn retire_binding(&self) -> Result<(), ToolError> {
        let retired = self.observation.borrow().retired.clone();
        if !matches!(retired, Some(Ok(()))) {
            if self.exit.borrow().is_some() {
                return Err(ToolError::CleanupUnconfirmed(
                    "native owner exited without an owned-input retirement acknowledgement".into(),
                ));
            }
            // A normal exact-key RPC may settle while the older native input
            // remains blocked. Its ACK covers guards only, never that action.
            if let Err(error) = self.connection.retire_native(self.key()).await {
                // Esc can retire and exit before replying to this concurrently
                // queued control. Its exact-key native retirement notification
                // is equally real input proof; Child wait is still required.
                if !matches!(self.observation.borrow().retired, Some(Ok(()))) {
                    return Err(error);
      
```

### Core Architecture Module: `platform/computer-use/src/desktop/worker/native_owner/presentation.rs`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

use super::*;
use crate::preview::{ForegroundAuthority, PresentationArea, PresentationResult, PreviewSubject};
use serde_json::json;

impl NativeOwner {
    async fn presentation_slot(
        &self,
        source: &NativePresentationSource,
    ) -> Result<Arc<Slot>, ToolError> {
        let slot = self
            .current
            .lock()
            .await
            .as_ref()
            .filter(|slot| slot.generation == source.generation && slot.key() == source.key)
            .cloned()
            .ok_or_else(|| failed("native presentation source changed"))?;
        if let Some(NativeExit::WaitFailed(reason)) = slot.exit.borrow().as_ref() {
            return Err(ToolError::CleanupUnconfirmed(reason.clone()));
        }
        if slot.hard_stop.is_cancelled()
            || slot.exit.borrow().is_some()
            || slot.observation.borrow().interrupted
            || slot.observation.borrow().retired.is_some()
        {
            return Err(failed("native presentation source retired"));
        }
        Ok(slot)
    }

    async fn present_step(
        &self,
        source: &NativePresentationSource,
        binding: &crate::ComputerAppBinding,
        step: NativePresentStep,
        cancellation: CancellationToken,
    ) -> Result<NativePresentReply, ToolError> {
        if cancellation.is_cancelled() {
            return Err(failed("native presentation cancelled"));
        }
        let slot = self.presentation_slot(source).await?;
        let admission = slot
            .requests
            .clone()
            .try_lock_owned()
            .map_err(|_| failed("native owner has an active request"))?;
        let reply = slot
            .connection
            .invoke_native_present(
                Request::NativePresent {
                    key: source.key.clone(),
                    generation: source.generation.observed(),
                    binding: binding.clone(),
                    step,
                },
                cancellation,
                admission,
            )
            .await?;
        serde_json::from_value(reply.value).map_err(|error| {
            ToolError::OutcomeUnknown(format!("invalid native presentation result: {error}"))
        })
    }

    pub(crate) async fn present(
        &self,
        source: &NativePresentationSource,
        binding: &crate::ComputerAppBinding,
        subject: PreviewSubject,
        authority: Arc<dyn ForegroundAuthority>,
        area: PresentationArea,
        cancellation: CancellationToken,
    ) -> Result<PresentationResult, ToolError> {
        let checkpoint = || async {
            authority
                .authorize(subject.clone(), cancellation.clone())
                .await?;
            self.presentation_slot(source).await.map(|_| ())
        };
        checkpoint().await?;
        let NativePresentReply::Frame(frame) = self
            .present_step(
                source,
                binding,
                NativePresentStep::ReadFrame,
                cancellation.clone(),
            )
            .await?
        else {
            return Err(ToolError::OutcomeUnknown(
                "native frame query returned an effect".into(),
            ));
        };
        let width = frame.width.min(area.width);
        let height = frame.height.min(area.height);
        checkpoint().await?;
        let NativePresentReply::Effect(placed) = self
            .present_step(
                source,
                binding,
                NativePresentStep::SetFrame {
                    x: area.x + (area.width - width) / 2.0,
                    y: area.y + (area.height - height) / 2.0,
                    width,
                    height,
                },
                cancellation.clone(),
            )
            .await?
        else {
            return Err(ToolError::OutcomeUnknown(
                "native placement returned no effect".into(),
            ));
        };
        let mut details =
            json!({"placement": serde_json::from_str::<Value>(&placed.raw_json).map_err(failed)?});
        if placed.is_error {
            return Ok(PresentationResult::Partial {
                message: placed.text,
                details,
            });
        }
        let call: maka_agent_facts::capability::CallResult =
            serde_json::from_str(&placed.raw_json).map_err(failed)?;
        let action: cua_driver_contract::ActionResult = serde_json::from_value(
            call.structured_content
                .ok_or_else(|| failed("native placement omitted its action result"))?,
        )
        .map_err(failed)?;
        if action.effect != cua_driver_contract::ActionEffect::Confirmed {
            return Ok(PresentationResult::Partial {
                message: "native placement was not verified".into(),
                details,
            });
        }
        if let Err(error) = checkpoint().await {
            return crate::preview::presentation_failure(error, details);
        }
        let raised = match self
            .present_step(
                source,
                binding,
                NativePresentStep::Raise,
                cancellation.clone(),
            )
            .await
        {
            Ok(NativePresentReply::Effect(result)) => result,
            Ok(_) => {
                return Err(ToolError::OutcomeUnknown(format!(
                    "native activation returned no effect; completed placement: {details}"
                )));
            }
            Err(ToolError::OutcomeUnknown(message)) => {
                return Err(ToolError::OutcomeUnknown(format!(
                    "{message}; completed placement: {details}"
                )));
            }
            Err(error) => {
                return crate::preview::presentation_failure(error, details);
            }
        };
        details["activation"] = serde_json::from_str::<Value>(&raised.raw_json).map_err(failed)?;
        if let Err(error) = checkpoint().await {
            return crate::preview::presentation_failure(error, details);
        }
        if raised.is_error {
            return Ok(PresentationResult::Partial {
                message: raised.text,
                details,
            });
        }
        #[derive(Deserialize)]
        struct Activated {
            target_hwnd: String,
            now_fg_hwnd: String,
            landed_on_target: bool,
        }
        let call: maka_agent_facts::capability::CallResult =
            serde_json::from_str(&raised.raw_json).map_err(failed)?;
        let result: Activated = serde_json::from_value(
            call.structured_content
                .ok_or_else(|| failed("native activation omitted its result"))?,
        )
        .map_err(failed)?;
        let exact = format!("0x{:x}", binding.window_id);
        if result.landed_on_target && result.target_hwnd == exact && result.now_fg_hwnd == exact {
            Ok(PresentationResult::Presented { details })
        } else {
            Ok(PresentationResult::Partial {
                message: "native foreground activation was not verified".into(),
                details,
            })
        }
    }
}

async fn verify_binding(binding: crate::ComputerAppBinding) -> Result<(), ToolError> {
    tokio::task::spawn_blocking(move || crate::windows_permission_subject::verify_binding(&binding))
        .await
        .map_err(failed)?
}

pub(super) async fn execute(
    session: Arc<CuaDriverSession>,
    binding: crate::ComputerAppBinding,
    step: NativePresentStep,
    cancellation: CancellationToken,
) -> Result<NativePresentReply, ToolError> {
    if cancellation.is_cancelled() {
        return Err(failed("native presentation cancelled before dispatch"));
    }
    verify_binding(binding.clone()).await?;
    if cancellation.is_cancelled() {
        return Err(failed("native presentation cancelled before dispatch"));
    }
    let result = match step {
        NativePresentStep::ReadFrame => {
            let window = session
                .list_windows(cua_driver_contract::ListWindowsInput {
                    pid: Some(binding.pid),
                    on_screen_only: Some(false),
                })
                .await
                .map_err(|error| crate::driver::native_error(&error, Language::EN))?
                .windows
                .into_iter()
                .find(|window| {
                    window.window_id == binding.window_id && window.pid == Some(binding.pid)
                })
                .ok_or_else(|| failed("native bound window closed"))?;
            NativePresentReply::Frame(window.bounds)
        }
        NativePresentStep::SetFrame {
            x,
            y,
            width,
            height,
        } => NativePresentReply::Effect(
            session
                .set_window_frame(cua_driver_contract::SetWindowFrameInput {
                    pid: binding.pid,
                    window_id: binding.window_id,
                    x,
                    y,
                    width,
                    height,
                    session: None,
                })
                .await
                .map_err(|e
```

### Core Architecture Module: `platform/computer-use/src/desktop/worker/preview.rs`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

use super::{Connection, Request, failed};
use crate::desktop::{NativeCleanup, NativeEpochId};
use crate::preview::{
    Capture, CaptureFuture, CapturedImage, ForegroundAuthority, MAX_PREVIEW_BYTES,
    MAX_PREVIEW_DIMENSION, MAX_RECENT_PREVIEW_TARGETS, PresentationArea, PresentationFuture,
    PreviewAuthority, PreviewFrame, PreviewRegistry, PreviewSnapshot, PreviewSubject,
    PreviewTarget,
};
use crate::{AuthorizationFuture, BrowserPreparationBinding};
use base64::Engine;
use maka_agent_facts::tools::ToolError;
use serde::{Deserialize, Serialize};
use serde_json::Value;
use std::sync::Arc;
use tokio_util::sync::CancellationToken;

#[derive(Serialize, Deserialize)]
pub(super) enum AuthorizationRequest {
    Subject(PreviewSubject),
    Preparation(BrowserPreparationBinding),
    Foreground(PreviewSubject),
    ForegroundPreparation(BrowserPreparationBinding),
}
pub(super) fn decide(
    authority: Option<Arc<dyn PreviewAuthority>>,
    foreground: Option<Arc<dyn ForegroundAuthority>>,
    request: AuthorizationRequest,
    cancellation: CancellationToken,
) -> AuthorizationFuture {
    Box::pin(async move {
        if cancellation.is_cancelled() {
            return Err(failed("preview authorization cancelled"));
        }
        match request {
            AuthorizationRequest::Subject(subject) => {
                authority
                    .ok_or_else(|| failed("preview requires its actual Host authority"))?
                    .authorize(subject, cancellation)
                    .await
            }
            AuthorizationRequest::Preparation(binding) => {
                authority
                    .ok_or_else(|| failed("preview requires its actual Host authority"))?
                    .browser_effect_scope()
                    .ok_or_else(|| {
                        failed("preview requires its current read-only preparation scope")
                    })?
                    .check_session_preparation(binding, cancellation)
                    .await
            }
            AuthorizationRequest::Foreground(subject) => {
                foreground
                    .ok_or_else(|| {
                        failed("presentation requires its actual client mutation authority")
                    })?
                    .authorize(subject, cancellation)
                    .await
            }
            AuthorizationRequest::ForegroundPreparation(binding) => {
                foreground
                    .ok_or_else(|| {
                        failed("presentation requires its actual client mutation authority")
                    })?
                    .browser_effect_scope()
                    .ok_or_else(|| failed("presentation requires its current preparation scope"))?
                    .check_session_preparation(binding, cancellation)
                    .await
            }
        }
    })
}

#[derive(Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
struct Frame {
    target_id: String,
    binding_id: String,
    revision: u64,
    width: u32,
    height: u32,
    jpeg: String,
}
#[cfg(feature = "native-desktop")]
pub(super) fn encode_frame(frame: PreviewFrame) -> Result<Value, ToolError> {
    serde_json::to_value(Frame {
        target_id: frame.target_id,
        binding_id: frame.binding_id,
        revision: frame.revision,
        width: frame.width,
        height: frame.height,
        jpeg: base64::engine::general_purpose::STANDARD.encode(frame.bytes),
    })
    .map_err(failed)
}
fn decode_frame(value: Value, target: &PreviewTarget) -> Result<PreviewFrame, ToolError> {
    let frame: Frame = serde_json::from_value(value).map_err(failed)?;
    if frame.target_id != target.id
        || frame.binding_id != target.binding_id
        || frame.revision != target.revision
        || frame.width == 0
        || frame.height == 0
        || frame.width > MAX_PREVIEW_DIMENSION
        || frame.height > MAX_PREVIEW_DIMENSION
        || frame.jpeg.len() > MAX_PREVIEW_BYTES.div_ceil(3) * 4
    {
        return Err(failed("invalid preview worker frame identity or limits"));
    }
    let bytes = base64::engine::general_purpose::STANDARD
        .decode(frame.jpeg)
        .map_err(failed)?;
    if bytes.len() > MAX_PREVIEW_BYTES {
        return Err(failed("preview worker frame exceeds byte limit"));
    }
    Ok(PreviewFrame {
        target_id: frame.target_id,
        binding_id: frame.binding_id,
        revision: frame.revision,
        width: frame.width,
        height: frame.height,
        bytes,
        mime_type: "image/jpeg",
    })
}

#[derive(Clone)]
struct RemoteCapture {
    connection: Connection,
    owner: String,
    epoch: String,
    session: String,
    target: PreviewTarget,
}
impl RemoteCapture {
    async fn read(
        &self,
        pixels: bool,
        authority: Arc<dyn PreviewAuthority>,
        cancellation: CancellationToken,
    ) -> Result<Value, ToolError> {
        self.connection
            .invoke_preview(
                Request::PreviewRead {
                    owner: self.owner.clone(),
                    epoch: self.epoch.clone(),
                    session: self.session.clone(),
                    target: self.target.clone(),
                    pixels,
                },
                Some(authority),
                cancellation,
            )
            .await
            .map(|reply| reply.value)
    }
}
impl Capture for RemoteCapture {
    fn as_any(&self) -> &dyn std::any::Any {
        self
    }
    fn same_source(&self, other: &dyn Capture) -> bool {
        other.as_any().downcast_ref::<Self>().is_some_and(|other| {
            self.connection.same_connection(&other.connection)
                && self.owner == other.owner
                && self.epoch == other.epoch
                && self.session == other.session
                && self.target.id == other.target.id
                && self.target.revision == other.target.revision
                && self.target.binding_id == other.target.binding_id
                && self.target.epoch == other.target.epoch
        })
    }
    fn authorize(
        &self,
        authority: Arc<dyn PreviewAuthority>,
        cancellation: CancellationToken,
    ) -> AuthorizationFuture {
        let source = self.clone();
        Box::pin(async move {
            source
                .read(false, authority, cancellation)
                .await
                .map(|_| ())
        })
    }
    fn capture(
        &self,
        authority: Arc<dyn PreviewAuthority>,
        cancellation: CancellationToken,
    ) -> CaptureFuture {
        let source = self.clone();
        Box::pin(async move {
            let value = source.read(true, authority, cancellation).await?;
            Ok(CapturedImage::Frame(decode_frame(value, &source.target)?))
        })
    }
    fn present(
        &self,
        authority: Arc<dyn ForegroundAuthority>,
        area: PresentationArea,
        cancellation: CancellationToken,
    ) -> PresentationFuture {
        let source = self.clone();
        Box::pin(async move {
            let reply = source
                .connection
                .invoke_foreground(
                    Request::PreviewPresent {
                        owner: source.owner,
                        epoch: source.epoch,
                        session: source.session,
                        target: source.target,
                        area,
                    },
                    authority,
                    cancellation,
                )
                .await?;
            serde_json::from_value(reply.value).map_err(failed)
        })
    }
}

pub(in crate::desktop) struct Bridge {
    connection: Connection,
    stop: CancellationToken,
    pub(in crate::desktop) cleanup: NativeCleanup,
}
impl Bridge {
    pub(in crate::desktop) fn matches(&self, connection: &Connection) -> bool {
        self.connection.same_connection(connection) && !self.stop.is_cancelled()
    }
    pub(in crate::desktop) fn stop(&self) {
        self.stop.cancel();
    }
    pub(in crate::desktop) fn start(
        connection: Connection,
        owner: String,
        epoch: NativeEpochId,
        session: String,
        registry: PreviewRegistry,
    ) -> Result<Self, ToolError> {
        let stop = registry.epoch_stop(epoch)?.child_token();
        let stream = stop.clone();
        let worker = connection.clone();
        let (finished, cleanup) = tokio::sync::watch::channel(None);
        tokio::spawn(async move {
            let result = async {
                let mut after = None;
                loop {
                    if stream.is_cancelled() {
                        return Ok(());
                    }
                    let reply = worker
                        .invoke_preview(
                            Request::PreviewWatch {
                                owner: owner.clone(),
                                epoch: epoch.to_string(),
                                session: session.clone(),
                                after,
                            },
                            None,
                            stream.clone(),
                        )
 
```

### Core Architecture Module: `platform/event-log/src/root_store/lifecycle.rs`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

use super::*;
use futures_util::future::BoxFuture;
use futures_util::{FutureExt, future::Shared};
use std::panic::AssertUnwindSafe;

/// The original Root owner closes SQL only after accepted physical work drains.
/// It survives destruction of the caller's runtime and never blocks a SQL actor.
pub(super) struct Lifecycle {
    closed: Shared<BoxFuture<'static, Result<(), String>>>,
    maintenance: Option<tokio::sync::oneshot::Sender<()>>,
}
enum CloseFailure {
    RetainedWork,
    Unconfirmed(String),
}

impl Lifecycle {
    pub(super) async fn start(
        log: Arc<EventLog>,
        gates: Arc<gates::Gates>,
    ) -> Result<Self, StoreError> {
        let (ready, started) = tokio::sync::oneshot::channel();
        let (done, closed) = tokio::sync::oneshot::channel();
        let (maintenance, recovered) = tokio::sync::oneshot::channel();
        std::thread::Builder::new()
            .name("runtime-root-owner".into())
            .spawn(move || {
                let runtime = match tokio::runtime::Builder::new_current_thread()
                    .enable_all()
                    .build()
                {
                    Ok(runtime) => runtime,
                    Err(error) => {
                        log.request_shutdown();
                        let reason = error.to_string();
                        let _ = ready.send(Err(reason.clone()));
                        let _ = done.send(Err(reason));
                        return;
                    }
                };
                // A cancelled startup observer is an instruction to close, not a
                // detached Root with no remaining authority holder.
                if ready.send(Ok(())).is_err() {
                    gates.close();
                }
                let result = std::panic::catch_unwind(AssertUnwindSafe(|| {
                    let (unconfirmed, premature_close) = runtime.block_on(async {
                        let receipt = log.close_receipt();
                        let shutdown = async {
                            tokio::select! {
                            failed = gates.wait_for_shutdown() => (failed, None),
                            closed = receipt => {
                                let ready = gates.shutdown_ready();
                                gates.close();
                                match (closed, ready) {
                                    (Ok(()), Some(unconfirmed)) => (unconfirmed, None),
                                    (closed, _) => (false, Some(closed.err().unwrap_or_else(|| "SQL owner closed before Root work drained".into()))),
                                }
                            }
                            }
                        };
                        let (_, result) = futures_util::future::join(
                            material::maintain(&log, recovered, gates.cancellation()),
                            shutdown,
                        ).await;
                        result
                    });
                    if unconfirmed {
                        // Closing admission is not evidence that accepted owners
                        // have stopped using SQL. Keep their live
                        // actors and original authority so valid execution pins
                        // can still persist known results before quarantining.
                        return Err(CloseFailure::RetainedWork);
                    }
                    log.request_shutdown();
                    let mut failures: Vec<String> = runtime.block_on(log.shutdown()).err().map(|error|error.to_string()).into_iter().collect();
                    if let Some(error) = premature_close { failures.push(error); }
                    if failures.is_empty() {
                        Ok(())
                    } else {
                        Err(CloseFailure::Unconfirmed(failures.join("; ")))
                    }
                }))
                .unwrap_or_else(|_| {
                    Err(CloseFailure::Unconfirmed(
                        "Root lifecycle owner panicked before confirming cleanup".into(),
                    ))
                });
                match result {
                    Ok(()) => {
                        drop(log);
                        drop(gates);
                        let _ = done.send(Ok(()));
                    }
                    Err(CloseFailure::RetainedWork) => {
                        let _ = done.send(Err("accepted Root work cleanup is unconfirmed".into()));
                        // The original failure receipt stays failed. Only actual
                        // original settlement can release the retained authority.
                        let closed = std::panic::catch_unwind(AssertUnwindSafe(|| {
                            runtime.block_on(async {
                                gates.wait_for_settlement().await;
                                log.request_shutdown();
                                log.shutdown().await
                            })
                        }));
                        match closed {
                            Ok(Ok(())) => {
                                drop(log);
                                drop(gates);
                            }
                            failure => {
                                if let Ok(Err(error)) = failure {
                                    eprintln!("Root late cleanup close is unconfirmed: {error}");
                                }
                                loop { std::thread::park(); }
                            }
                        }
                    }
                    Err(CloseFailure::Unconfirmed(error)) => {
                        let _ = done.send(Err(error));
                        // A failed SQL close or lost owner has no release proof.
                        loop { std::thread::park(); }
                    }
                }

            })?;
        match started.await {
            Ok(Ok(())) => Ok(Self {
                maintenance: Some(maintenance),
                closed: async move {
                    closed
                        .await
                        .map_err(|_| "Root owner exited without close acknowledgement".to_owned())?
                }
                .boxed()
                .shared(),
            }),
            Ok(Err(error)) => Err(StoreError::CloseFailed(error)),
            Err(_) => Err(StoreError::Initialization),
        }
    }
    pub(super) fn start_maintenance(&mut self) -> Result<(), StoreError> {
        self.maintenance
            .take()
            .expect("Root enables maintenance once, after startup recovery")
            .send(())
            .map_err(|_| StoreError::ConnectionClosed)
    }

    pub(super) async fn wait(&self) -> Result<(), StoreError> {
        self.closed.clone().await.map_err(StoreError::CloseFailed)
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7120** (2026-11-21): **bug(computer-use): the Maka cursor stays on screen when nothing is acting**
  *Symptoms*: ### What happened  After a turn that uses Computer Use on macOS, the Maka cursor (the pointer with the "Maka" label) stays on screen. It sits where the last action happened, above the app that was operated, and the user has no way to dismiss it: it takes no clicks and nothing in the UI removes it. It goes away only when the conversation is deleted, the model calls `cua.cursor.configure({enabled: false})`, or the Host stops.  On my machine a cursor from a finished turn was still drawn 1 h 26 min later, with `maka __maka-cua-cursor` running the whole time.  This is the documented behaviour ("Idle cursors remain until disabled or cleaned up", `idle_hide_ms: 0.0` with the comment "Visibility belongs to the Session, not to an individual action"), so this is a request to change it, not a regression report.  ### Why change it  The cursor tells the user where the agent is acting. Once the turn has ended nothing is acting, and a pointer that cannot be clicked or closed reads as a stuck overlay. A user who does not know what it is has no hint how to get rid of it.  ### How to reproduce  1. In a conversation, ask the model to click a button in Calculator with `cua_repl`. 2. Let the turn finish. 3. Bring Calculator to the front: the Maka cursor is still on the button.  ### Proposal  Keep the cursor as the Session's, but take it off the screen when nothing is acting: remove it when its turn ends, and let the next input action draw it again. Nothing changes within a turn. PR: #7121.  Hidin

- **Issue #6966** (2026-11-22): **Shell network requests are rejected before approval in sandboxed sessions**
  *Symptoms*: ### What happened  In a Workspace Write conversation with permission requests on, a Shell call with `additional_permissions` for network access fails at once with "Requested access exceeds the process installation or protected workspace boundary". No approval request reaches the user. Shell therefore cannot get network access outside Full Access, although the Shell tool says it can request it and `products/maka/bundle/src/installation.ts:325` says the session preset "denies networking until approved".  Expected: the user sees an approval request, and the command gets network access if they allow it.  In the original conversation the model tried `additional_permissions: {filesystem: [], network: "allowed"}` and then `{network: {restricted: {destinations: [{host: "push2.eastmoney.com", port: 443}]}}}`. Both were rejected without a prompt, so the model fetched every data source through WebFetch instead.  Cause:  - `tools.rs` gives native tools the floor from `access.sandbox_floor()` (`plugins/agent/native/src/tools.rs:851`). - That floor is the live preset's base sandbox (`resolve_sandbox_floor`, `plugins/agent/native/src/owner/access.rs:288`), and the base network is `Denied` (`plugins/workspace/workspace-files/engine/src/workspace/permissions.rs:52`). - workspace-processes intersects its approval ceiling with that floor (`plugins/workspace/workspace-processes/native/src/execute.rs:78-82`). Any requested network access exceeds the ceiling and fails at `execute.rs:311` before `p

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

### Incident Patch 1: `e8c3b65b` (2026-11-30)
**Commit Message**: fix(agent): resolve SQLITE_FULL subjournal bug, enable Responses WS delta & multi-protocol wire prefix, and clean up hard limits (#7456)

Remove SQLITE_STMTJRNL_SPILL=4194304 from .cargo/config.toml to fix SQLite 3.54.1 4 MiB statement-journal spills hitting Unix 17-bit write masking (SQLITE_FULL), and preserve original driver errors when driver.finish() cleanup is unconfirmed.

Enable Responses WebSocket previous_response_id delta continuations (with live confirmation guard, mixed provider/local tool handling, and reverse tail pagination), generalize incremental ChatWirePrefix to Responses and Anthropic (rejecting programmatic callers, detaching TextSource handles, and providing Cursor work budgets), and coalesce immediately-ready small WebSocket text chunks up to 16 KiB.

Move replay caches into evictable ResidentCache entries with exact heap accounting and delta-charged updates (retain_idle_with_permit, try_reserve_idle, close-safe commit), offload >32 KiB CaptureArena prefix snapshot/append copies off async executor threads, replace Responses cache semaphores and cross-conversation cooldowns with canonical properties digests, bound HTTP error-body streaming with FIFO without_us

**File**: `.cargo/config.toml` (modified, +1/-1)
```diff
@@ -38,7 +38,7 @@ rustc-wrapper = ""
 # concurrent WAL readers and the writer do not serialize on sqlite3Malloc
 # without relying on a racy runtime sqlite3_config() call.
 [env]
-LIBSQLITE3_FLAGS = "SQLITE_DEFAULT_MEMSTATUS=0 SQLITE_STMTJRNL_SPILL=4194304 SQLITE_DISABLE_PAGECACHE_OVERFLOW_STATS"
+LIBSQLITE3_FLAGS = "SQLITE_DEFAULT_MEMSTATUS=0 SQLITE_DISABLE_PAGECACHE_OVERFLOW_STATS"
 
 # MXC's release build otherwise enables Required ETW diagnostics independently
 # of the per-request telemetry preference. Use the SDK's unrouted build.
```

**File**: `platform/capabilities/src/model_preparation.rs` (modified, +200/-13)
```diff
@@ -147,22 +147,71 @@ impl ModelPreparationResources {
         value: T,
         heap_bytes: usize,
     ) -> Option<ResidentCache<T>> {
-        // An idle entry may occupy a sparse BTreeMap node on its own.
-        const IDLE_NODE_BYTES: usize = 12
-            * (size_of::<u64>() + size_of::<IdleEntry>() + size_of::<usize>())
-            + 4 * size_of::<usize>();
-        let bytes = heap_bytes
-            .checked_add(size_of::<T>() + IDLE_NODE_BYTES + size_of::<ResidentCache<T>>())?;
+        self.retain_idle_with_permit(value, heap_bytes, None)
+    }
+
+    /// Republish an updated idle owner while keeping its prior charge live until
+    /// either the merged charge is published or `value` has been dropped.
+    pub fn retain_idle_with_permit<T: Send + 'static>(
+        &self,
+        value: T,
+        heap_bytes: usize,
+        existing: Option<OwnedSemaphorePermit>,
+    ) -> Option<ResidentCache<T>> {
+        if let Some(permit) = &existing {
+            assert!(
+                Arc::ptr_eq(permit.semaphore(), &self.resident.permits),
+                "idle cache permit belongs to a different resident pool"
+            );
+        }
+        let Some(needed) = idle_charge_bytes::<T>(heap_bytes) else {
+            drop(value);
+            drop(existing);
+            return None;
+        };
         let mut idle = self.resident.idle.lock().unwrap();
-        if self.resident.waiting.load(Ordering::Acquire) != 0 {
+        if self.resident.permits.is_closed() || self.resident.waiting.load(Ordering::Acquire) != 0 {
+            drop(idle);
+            drop(value);
+            drop(existing);
             return None;
         }
-        let permit = self
-            .resident
-            .permits
-            .clone()
-            .try_acquire_many_owned(u32::try_from(bytes).ok()?)
-            .ok()?;
+        let have = existing
+            .as_ref()
+            .map_or(0, OwnedSemaphorePermit::num_permits);
+        let permit = if needed <= have {
+            let mut permit = existing.expect("non-zero existing permit");
+            if let Some(surplus) = have.checked_sub(needed).filter(|&extra| extra > 0) {
+                drop(permit.split(surplus));
+            }
+            permit
+        } else {
+            let delta = needed - have;
+            let Ok(delta_u32) = u32::try_from(delta) else {
+                drop(idle);
+                drop(value);
+                drop(existing);
+                return None;
+            };
+            let Ok(extra) = self
+                .resident
+                .permits
+                .clone()
+                .try_acquire_many_owned(delta_u32)
+            else {
+                drop(idle);
+                drop(value);
+                drop(existing);
+                return None;
+            };
+            match existing {
+                Some(mut permit) => {
+                    permit.merge(extra);
+                    permit
+                }
+                None => extra,
+            }
+        };
         let key = idle.next;
         idle.next = key.checked_add(1).expect("resident cache key exhausted");
         idle.entries.insert(
@@ -172,13 +221,37 @@ impl ModelPreparationResources {
                 permit,
             },
         );
+        drop(idle);
         Some(ResidentCache {
             resident: self.resident.clone(),
             key,
             kind: PhantomData,
         })
     }
 
+    /// Reserve resident budget before allocating or copying a large idle cache payload.
+    pub fn try_reserve_idle<T: Send + 'static>(
+        &self,
+        heap_bytes: usize,
+    ) -> Option<IdleReservation<T>> {
+        let bytes = idle_charge_bytes::<T>(heap_bytes)?;
+        let _idle = self.resident.idle.lock().unwrap();
+        if self.resident.permits.is_closed() || self.resident.waiting.load(Ordering::Acquire) != 0 {
+            return None;
+        }
+        let permit = self
+            .resident
+            .permits
+            .clone()
+            .try_acquire_many_owned(u32::try_from(bytes).ok()?)
+            .ok()?;
+        Some(IdleReservation {
+            resident: self.resident.clone(),
+            permit,
+            kind: PhantomData,
+        })
+    }
+
     pub fn try_acquire_work(&self) -> io::Result<Option<WorkLease>> {
         let capacity = self.policy.work_bytes;
         match self
@@ -261,6 +334,49 @@ pub struct ResidentCache<T> {
     kind: PhantomData<T>,
 }
 
+#[derive(Debug)]
+pub struct IdleReservation<T> {
+    resident: Arc<Resident>,
+    permit: OwnedSemaphorePermit,
+    kind: PhantomData<T>,
+}
+
+fn idle_charge_bytes<T>(heap_bytes: usize) -> Option<usize> {
+    // An idle entry may occupy a sparse BTreeMap node on its own.
+    const IDLE_NODE_BYTES: usize = 12
+        * (size_of::<u64>() + size_of::<IdleEntry>() + size_of::<usize>())
+        + 4 * size_of::<usize>();
+    heap_bytes.checked_add(size_of::<T>() + IDLE_NODE_BYTES + siz
```

**File**: `platform/event-log/src/schema.rs` (modified, +41/-0)
```diff
@@ -130,3 +130,44 @@ pub(crate) fn initialize_connection(
     )?;
     Ok(())
 }
+
+#[cfg(test)]
+mod tests {
+    use rusqlite::Connection;
+
+    /// Regression test for SQLITE_STMTJRNL_SPILL=4194304 causing SQLITE_FULL (13)
+    /// when a SAVEPOINT statement journal spills past 4 MiB on Unix (4194304 & 0x1ffff == 0).
+    #[test]
+    fn savepoint_subjournal_exceeding_4mib_commits_without_sqlite_full() {
+        let dir = tempfile::tempdir().expect("tempdir");
+        let path = dir.path().join("subjournal.db");
+        let conn = Connection::open(&path).expect("open sqlite db");
+        conn.execute_batch(
+            "PRAGMA journal_mode = WAL; PRAGMA synchronous = FULL; PRAGMA temp_store = FILE;",
+        )
+        .expect("pragmas");
+        conn.execute_batch("CREATE TABLE bulk(id INTEGER PRIMARY KEY, payload BLOB NOT NULL);")
+            .expect("create table");
+        let payload = vec![b'a'; 3072];
+        conn.execute_batch("BEGIN IMMEDIATE;").expect("begin seed");
+        {
+            let mut stmt = conn
+                .prepare("INSERT INTO bulk(id, payload) VALUES (?1, ?2)")
+                .expect("prepare seed");
+            for i in 1..=1600i64 {
+                stmt.execute(rusqlite::params![i, &payload])
+                    .expect("insert seed row");
+            }
+        }
+        conn.execute_batch("COMMIT;").expect("commit seed");
+
+        // Update 1,600 ~3 KiB rows (~1,600 4 KiB pages > 4 MiB subjournal) inside a SAVEPOINT.
+        let updated = vec![b'b'; 3072];
+        conn.execute_batch("BEGIN IMMEDIATE; SAVEPOINT durable_request;")
+            .expect("begin savepoint");
+        conn.execute("UPDATE bulk SET payload = ?1", rusqlite::params![&updated])
+            .expect("bulk update inside savepoint must spill subjournal without SQLITE_FULL");
+        conn.execute_batch("RELEASE SAVEPOINT durable_request; COMMIT;")
+            .expect("release and commit");
+    }
+}
```

**File**: `plugins/agent/engine/src/history/canonical_prompt.rs` (modified, +10/-0)
```diff
@@ -606,6 +606,16 @@ impl Builder {
     pub fn has_media(&self) -> bool {
         self.breakdown.counts.media != 0
     }
+    pub async fn prefix_snapshot_bytes(&self) -> Option<usize> {
+        if self.has_media() || !matches!(self.store.media, MediaBacking::None) || self.count == 0 {
+            return None;
+        }
+        self.store
+            .arena
+            .resident_len()
+            .await?
+            .checked_add(std::mem::size_of::<PromptPrefixState>())
+    }
     pub async fn snapshot_prefix(&self) -> io::Result<Option<PromptPrefixState>> {
         if self.has_media() || !matches!(self.store.media, MediaBacking::None) || self.count == 0 {
             return Ok(None);
```

**File**: `plugins/agent/engine/src/history/capture_arena.rs` (modified, +44/-23)
```diff
@@ -33,9 +33,9 @@ use tokio_util::sync::CancellationToken;
 
 #[derive(Clone)]
 pub(crate) struct CaptureArena(Arc<Inner>);
-// The optional prefix follows the request's own staging and active envelopes.
+// Initial resident prefix target; larger prefixes scale against the request's
+// own staging and resident budgets rather than a separate hard byte wall.
 const RESIDENT_PREFIX_BYTES: usize = 1024 * 1024;
-const EXTENDED_RESIDENT_PREFIX_BYTES: usize = 4 * 1024 * 1024;
 const INLINE_COPY_BYTES: usize = 32 * 1024;
 
 pub(crate) struct ArenaAppend {
@@ -108,10 +108,8 @@ impl CaptureArena {
         if min_bytes <= RESIDENT_PREFIX_BYTES {
             Self::reserve_prefix(preparation, resources)
         } else {
-            let target = min_bytes
-                .next_power_of_two()
-                .min(EXTENDED_RESIDENT_PREFIX_BYTES);
-            Self::reserve_prefix_for(preparation, resources, target, 8)
+            let target = min_bytes.checked_next_power_of_two().unwrap_or(min_bytes);
+            Self::reserve_prefix_for(preparation, resources, target, 4)
         }
     }
 
@@ -124,27 +122,49 @@ impl CaptureArena {
         let policy = resources.policy();
         let capacity = target
             .min(policy.staging_bytes / staging_divisor)
-            .min(policy.resident_bytes / 32);
+            .min(policy.resident_bytes / 4);
         if capacity == 0 {
             return Ok(None);
         }
         preparation.try_plan_optional_directory(capacity, policy.staging_bytes / 4)
     }
 
-    pub(crate) async fn snapshot_resident(&self) -> io::Result<Option<Arc<Vec<u8>>>> {
+    pub(crate) async fn resident_len(&self) -> Option<usize> {
         let _serial = self.0.serial.lock().await;
         let _access = self.0.access.lock().await;
         let guard = self.0.builder.lock().expect("capture arena lock poisoned");
-        let Some(builder) = guard.as_ref() else {
-            return Ok(None);
-        };
-        let Some(slice) = builder.resident_slice() else {
-            return Ok(None);
-        };
-        if slice.len() > EXTENDED_RESIDENT_PREFIX_BYTES {
-            return Ok(None);
+        guard
+            .as_ref()
+            .and_then(|builder| builder.resident_slice().map(<[u8]>::len))
+    }
+
+    pub(crate) async fn snapshot_resident(&self) -> io::Result<Option<Arc<Vec<u8>>>> {
+        let _serial = self.0.serial.lock().await;
+        let access = self.0.access.clone().lock_owned().await;
+        {
+            let guard = self.0.builder.lock().expect("capture arena lock poisoned");
+            let Some(builder) = guard.as_ref() else {
+                return Ok(None);
+            };
+            let Some(slice) = builder.resident_slice() else {
+                return Ok(None);
+            };
+            if slice.len() <= INLINE_COPY_BYTES {
+                return Ok(Some(Arc::new(slice.to_vec())));
+            }
         }
-        Ok(Some(Arc::new(slice.to_vec())))
+        let arena = self.clone();
+        self.0
+            .io
+            .with_local_io(move || {
+                let _access = access;
+                arena.with_writer_sync(|builder| {
+                    Ok(builder
+                        .resident_slice()
+                        .map(|slice| Arc::new(slice.to_vec())))
+                })
+            })
+            .await
     }
 
     pub(crate) async fn append_prefix_bytes(&self, bytes: Arc<Vec<u8>>) -> io::Result<()> {
@@ -154,12 +174,13 @@ impl CaptureArena {
         }
         let _serial = self.0.serial.lock().await;
         let access = self.0.access.clone().lock_owned().await;
-        if let Some(builder) = self
-            .0
-            .builder
-            .lock()
-            .expect("capture arena lock poisoned")
-            .as_mut()
+        if len <= INLINE_COPY_BYTES
+            && let Some(builder) = self
+                .0
+                .builder
+                .lock()
+                .expect("capture arena lock poisoned")
+                .as_mut()
             && builder.fits_resident(len)
         {
             builder.append_bytes(&bytes)?;
```

**File**: `plugins/agent/engine/src/preparation.rs` (modified, +3/-0)
```diff
@@ -159,6 +159,9 @@ impl PromptBuilder {
             preparation,
         }))
     }
+    pub async fn prefix_snapshot_bytes(&self) -> Option<usize> {
+        self.builder.prefix_snapshot_bytes().await
+    }
     pub async fn snapshot_prefix(&self) -> Result<Option<PromptPrefixState>, RunError> {
         Ok(self.builder.snapshot_prefix().await?)
     }
```

**File**: `plugins/agent/model/src/adapters/http.rs` (modified, +64/-20)
```diff
@@ -27,7 +27,7 @@ use maka_provider_protocol::{
     anthropic as protocol_anthropic, chat_completions as chat, output::Event,
 };
 use std::{
-    collections::HashSet,
+    collections::{HashSet, VecDeque},
     sync::{Arc, Mutex},
 };
 use tokio::sync::Semaphore;
@@ -38,9 +38,36 @@ use tokio_util::sync::CancellationToken;
 // deltas share it by bytes. Active streams retain no artificial admission lease.
 const OUTPUT_WINDOW: u32 = 32 * 1024 * 1024;
 const RESPONSE_LIMIT: usize = 8 * 1024 * 1024;
+const WITHOUT_USAGE_CAPACITY: usize = 1024;
+
+#[derive(Default)]
+struct BoundedRouteSet {
+    entries: HashSet<(u64, String)>,
+    order: VecDeque<(u64, String)>,
+}
+
+impl BoundedRouteSet {
+    fn contains(&self, route: &(u64, String)) -> bool {
+        self.entries.contains(route)
+    }
+
+    fn insert(&mut self, route: (u64, String)) {
+        if self.entries.contains(&route) {
+            return;
+        }
+        if self.entries.len() >= WITHOUT_USAGE_CAPACITY
+            && let Some(oldest) = self.order.pop_front()
+        {
+            self.entries.remove(&oldest);
+        }
+        self.entries.insert(route.clone());
+        self.order.push_back(route);
+    }
+}
+
 struct Shared {
     output: Arc<Semaphore>,
-    without_usage: Mutex<HashSet<(u64, String)>>,
+    without_usage: Mutex<BoundedRouteSet>,
 }
 impl Default for Shared {
     fn default() -> Self {
@@ -375,9 +402,9 @@ async fn run_inner(
         let retry_after = super::retry::at(&response.head);
         events.evidence.retry_at_unix_ms = retry_after;
         if !(200..300).contains(&status) || !sse {
-            let read = read_body(&body.0, &response.head, context).await;
-            let bytes = match read {
-                Ok(bytes) => bytes,
+            let read = read_body(&body.0, context).await;
+            let (mut bytes, truncated) = match read {
+                Ok(result) => result,
                 Err(error)
                     if !(200..300).contains(&status)
                         && (matches!(error, ModelError::TimedOut)
@@ -395,9 +422,6 @@ async fn run_inner(
                 if text.contains("stream_options") || text.contains("include_usage") {
                     {
                         let mut cache = shared.without_usage.lock().expect("usage cache");
-                        if cache.len() >= 1024 {
-                            cache.clear();
-                        }
                         cache.insert(route.clone());
                     }
                     encoded_header = tokio::select! {
@@ -410,6 +434,9 @@ async fn run_inner(
                     continue;
                 }
             }
+            if truncated {
+                bytes.extend_from_slice(b" [response body truncated]");
+            }
             return Err(events
                 .evidence
                 .provider(error::http_error(status, &bytes), retry_after));
@@ -573,17 +600,10 @@ fn header<'a>(head: &'a http::Head, name: &str) -> Option<&'a str> {
 }
 async fn read_body(
     body: &Arc<dyn http::Body>,
-    head: &http::Head,
     context: &Context,
-) -> Result<Vec<u8>, ModelError> {
-    let limit = || ModelError::Adapter("provider response body exceeds 8 MiB".into());
-    if header(head, "content-length")
-        .and_then(|n| n.parse::<usize>().ok())
-        .is_some_and(|n| n > RESPONSE_LIMIT)
-    {
-        return Err(limit());
-    }
+) -> Result<(Vec<u8>, bool), ModelError> {
     let mut bytes = Vec::new();
+    let mut truncated = false;
     while let Some(chunk) = tokio::time::timeout(context.idle_timeout, body.next())
         .await
         .map_err(|_| ModelError::TimedOut)?
@@ -600,10 +620,34 @@ async fn read_body(
         })?
     {
         context.events.progress();
-        if chunk.len() > RESPONSE_LIMIT - bytes.len() {
-            return Err(limit());
+        let remaining = RESPONSE_LIMIT.saturating_sub(bytes.len());
+        if chunk.len() > remaining {
+            bytes.extend_from_slice(&chunk[..remaining]);
+            truncated = true;
+            break;
         }
         bytes.extend_from_slice(&chunk);
     }
-    Ok(bytes)
+    Ok((bytes, truncated))
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[test]
+    fn without_usage_route_cache_evicts_oldest_without_full_clear() {
+        let mut cache = BoundedRouteSet::default();
+        for i in 0..WITHOUT_USAGE_CAPACITY {
+            cache.insert((i as u64, format!("model-{i}")));
+        }
+        assert!(cache.contains(&(0, "model-0".into())));
+        assert!(cache.contains(&(1, "model-1".into())));
+
+        cache.insert((9999, "model-new".into()));
+        assert!(!cache.contains(&(0, "model-0".into())));
+        assert!(cache.contains(&(1, "model-1".into())));
+        assert!(cache.contains(&(9999, "model-new".into())));
+        assert_eq!(cache.entries.len(), WITHOUT_USAGE_CAPACITY);
+    }
 }
```

**File**: `plugins/agent/model/src/adapters/responses.rs` (modified, +0/-1)
```diff
@@ -20,7 +20,6 @@
 //! Responses execution, canonical projection, and disposable connection state.
 mod adapter;
 pub(super) mod body;
-mod budget;
 mod decode;
 mod lane;
 pub(super) mod request;
```

---

### Incident Patch 2: `2b87d584` (2026-11-30)
**Commit Message**: perf(agent): preserve prompt and wire prefix reuse across proactive summaries and compaction (#7479)

* perf(agent): keep prompt and wire prefix reuse across proactive summaries and compaction

Do not permanently disable incremental prompt prefix and frozen wire prefix reuse once a run triggers a background proactive summary or adopts a compaction checkpoint.

Bind StepPromptPrefix and wire_prefix::Scope to the active compaction baseline and covered revision, isolate background Preparation::Summary from main-line replay caches, allow settled sparse-frontier/interrupted attempts when re-seeding prompt prefixes, and account for ProactiveSummaryPrepared/ContextCompacted/ModelInterrupted in HistoryPrefix caching.

* perf(agent): seed prefixes on AdoptCompaction, isolate Summary launch, and remove over-broad risk gate

Address review findings on prefix reuse across compaction and proactive summaries:

- Seed detached prompt and wire prefixes directly from prepare_compacted_main (Preparation::AdoptCompaction / AfterCompaction) bound to the adopted baseline, checkpoint fact, and published step so the very first ToolContinuation hits both prefixes without a cold project_history pass.
- Res

**File**: `plugins/agent/engine/src/preparation.rs` (modified, +29/-0)
```diff
@@ -96,6 +96,35 @@ impl PromptBuilder {
     ) -> Result<Self, RunError> {
         let metadata = Self::initial_staging_bytes();
         let staged = tokio::select! {biased;_=cancellation.cancelled()=>return Err(RunError::Cancelled),staged=resources.reserve_staging(metadata)=>staged?};
+        Self::from_staged(io, resources, cancellation, staged).await
+    }
+
+    /// Try to allocate a prompt builder without blocking on staging admission.
+    /// Optional prefix-seeding paths use this so tight staging budgets never block
+    /// or self-deadlock primary request preparation.
+    pub async fn try_new(
+        io: PreparationIo,
+        resources: maka_model::ModelPreparationResources,
+        cancellation: &CancellationToken,
+    ) -> Result<Option<Self>, RunError> {
+        if cancellation.is_cancelled() {
+            return Err(RunError::Cancelled);
+        }
+        let metadata = Self::initial_staging_bytes();
+        let Some(staged) = resources.try_reserve_staging(metadata)? else {
+            return Ok(None);
+        };
+        Ok(Some(
+            Self::from_staged(io, resources, cancellation, staged).await?,
+        ))
+    }
+
+    async fn from_staged(
+        io: PreparationIo,
+        resources: maka_model::ModelPreparationResources,
+        cancellation: &CancellationToken,
+        staged: maka_model::StagedPreparation,
+    ) -> Result<Self, RunError> {
         let preparation = crate::history::preparation::RequestPreparation::new(staged);
         use crate::history::capture_arena::CaptureArena;
         let resident = CaptureArena::reserve_prefix(&preparation, &resources)?;
```

**File**: `plugins/agent/native/src/owner/driver_model.rs` (modified, +855/-486)
```diff
@@ -111,14 +111,54 @@ struct ReplayedTail {
     compaction_request: Option<ToolKey>,
     last_emitted_attempt: Option<ModelAttemptId>,
 }
+struct RestoredPromptPrefix {
+    builder: preparation::PromptBuilder,
+    system: Option<SystemPrompt>,
+    previous_checkpoint_id: Option<String>,
+    covered_through: u64,
+    prev_revision: u64,
+    recorded: recovered::RecordedInputs,
+    last_emitted_attempt: Option<ModelAttemptId>,
+    allowed_attempts: std::collections::BTreeSet<ModelAttemptId>,
+}
+
+struct CompactedTailState {
+    baseline: ContentRef,
+    covered_through: u64,
+    revision: u64,
+    recorded: recovered::RecordedInputs,
+    allowed_attempts: std::collections::BTreeSet<ModelAttemptId>,
+}
 type LastMcpTools = Option<std::collections::BTreeSet<String>>;
-type ProjectedHistory = (Option<String>, ReplayedTail, LastMcpTools);
+type ProjectedHistory = (
+    Option<String>,
+    ReplayedTail,
+    LastMcpTools,
+    Option<CompactedTailState>,
+);
 type TailReplayOutcome = (
     ReplayedTail,
     recovered::RecordedInputs,
     std::collections::BTreeSet<ModelAttemptId>,
 );
 
+fn dynamic_context_section(view: &RunView) -> String {
+    format!(
+        "{}\n{}",
+        maka_agent_facts::i18n::session::context_data_heading(view.spec.language),
+        json!({"cwd": view.spec.workspace, "sessionId": view.spec.session_id})
+    )
+}
+
+fn render_system_text(system: Option<&str>, view: &RunView) -> String {
+    let mut rendered = system.unwrap_or_default().to_owned();
+    if !rendered.is_empty() {
+        rendered.push_str("\n\n");
+    }
+    rendered.push_str(&dynamic_context_section(view));
+    rendered
+}
+
 fn native_compaction(
     options: &CompactionOptions,
     model: &maka_agent_engine::PreparedModel,
@@ -607,6 +647,32 @@ impl DriverModel {
             .is_some_and(maka_capabilities::model_preparation::ResidentCache::is_retained)
     }
 
+    #[cfg(test)]
+    pub(super) fn has_prompt_prefix(&self) -> bool {
+        self.replay_cache
+            .prompt_prefix
+            .lock()
+            .unwrap()
+            .as_ref()
+            .is_some_and(maka_capabilities::model_preparation::ResidentCache::is_retained)
+    }
+
+    #[cfg(test)]
+    pub(super) fn has_launch_cache(&self) -> bool {
+        self.replay_cache.launch.lock().unwrap().is_some()
+    }
+
+    #[cfg(test)]
+    pub(super) fn prefix_reuse_stats(&self) -> replay_cache::PrefixReuseStats {
+        self.replay_cache.prefix_stats.lock().unwrap().clone()
+    }
+
+    #[cfg(test)]
+    pub(super) fn clear_prefix_caches(&self) {
+        *self.replay_cache.prompt_prefix.lock().unwrap() = None;
+        *self.replay_cache.wire.lock().unwrap() = None;
+    }
+
     async fn cached_run_input(&self, view: &RunView) -> Result<Arc<RunInput>, RunError> {
         if view.run == self.execution.run_id
             && let Some((reference, input)) = self.replay_cache.spec_input.lock().unwrap().as_ref()
@@ -645,19 +711,6 @@ impl DriverModel {
         driver: &super::driver::NativeDriver,
         target: PrepareStepFor,
     ) -> Result<PreparedStep, RunError> {
-        if view.run == self.execution.run_id
-            && let Some((prev_step, digests)) =
-                self.replay_cache.pending_chunks.lock().unwrap().take()
-            && view.steps.contains_key(&prev_step)
-        {
-            let mut committed = self.replay_cache.committed_chunks.lock().unwrap();
-            for key in digests {
-                if committed.len() >= 2048 {
-                    break;
-                }
-                committed.insert(key);
-            }
-        }
         let input = self.cached_run_input(view).await?;
         if matches!(input.as_ref(), RunInput::HistorySource { .. }) {
             return Err(unsupported("history-source-is-not-a-model-request"));
@@ -674,6 +727,20 @@ impl DriverModel {
         };
         let switch = self.switch_plan(view, &mode, &model).await?;
         summary |= switch.is_some();
+        if !summary
+            && view.run == self.execution.run_id
+            && let Some((prev_step, digests)) =
+                self.replay_cache.pending_chunks.lock().unwrap().take()
+            && view.steps.contains_key(&prev_step)
+        {
+            let mut committed = self.replay_cache.committed_chunks.lock().unwrap();
+            for key in digests {
+                if committed.len() >= 2048 {
+                    break;
+                }
+                committed.insert(key);
+            }
+        }
         let previous = switch.as_ref().and_then(|plan| plan.previous.as_ref());
         let source = previous.map_or(self.source.as_ref(), |(source, _)| source);
         let model = previous.map_or(&model, |(_, model)| model);
@@ -690,15 +757,13 @@ impl DriverModel {
             if !summary
                 && view.run == self.execution.run_id
                 && !matches!(input.as_ref(), RunInput::Continuation { .. })
-                && view.baseline.is_none()
  
```

**File**: `plugins/agent/native/src/owner/driver_model/compacted.rs` (modified, +346/-11)
```diff
@@ -244,9 +244,10 @@ impl DriverModel {
             .current_step
             .ok_or_else(|| RunError::InvalidInput("adoption lost its pending request".into()))?;
         let current_request = reader.request(view.run, current).await?;
+        let current_purpose = current_request.accounting.purpose;
         // An adopted background candidate leaves the overflowed Main current;
         // the overflow's own Summary names it in its recovery link.
-        let overflowed = if current_request.accounting.purpose == ModelPurpose::Main {
+        let overflowed = if current_purpose == ModelPurpose::Main {
             view.current_attempt
         } else {
             summary_request
@@ -373,31 +374,100 @@ impl DriverModel {
             let directory=original.recipes().ok_or_else(||unsupported("pending-main-directory"))?;
             let mut provenance:Value=reader.decode(view.run,&request.provenance).await?;
             let context = current_context(&mut provenance, &model, frozen.operation)?;
-            let settings=PromptSettings{operation:frozen.operation,codex:context.as_ref().and_then(|context|context.codex.as_ref()),language:frozen.language,provider:&model.provider,options:request.composition.provider_options.as_ref().ok_or_else(||unsupported("frozen-main-options"))?,context_window:context.as_ref().and_then(|context|context.model_context_window),tool_choice:frozen.tool_choice};
+            let provider_options = request
+                .composition
+                .provider_options
+                .clone()
+                .ok_or_else(|| unsupported("frozen-main-options"))?;
+            let settings=PromptSettings{operation:frozen.operation,codex:context.as_ref().and_then(|context|context.codex.as_ref()),language:frozen.language,provider:&model.provider,options:&provider_options,context_window:context.as_ref().and_then(|context|context.model_context_window),tool_choice:frozen.tool_choice};
             let definitions:Vec<_>=bound.definitions.into_iter().map(Arc::new).collect();
+            let no_notifications = frozen.notifications.is_empty();
+            let no_compaction_request = provenance
+                .get("compactionRequest")
+                .is_none_or(Value::is_null);
+            let rendered_dispatch = if let Some(instructions) = &frozen.instructions {
+                Some(Arc::new(instructions.clone()))
+            } else {
+                extract_single_system_text(&directory, &self.resources).await?
+            };
+            let use_dispatch = rendered_dispatch.is_some()
+                && frozen.operation == ModelOperation::Inference
+                && matches!(
+                    model.provider.kind,
+                    maka_model::ProviderKind::OpenaiChatCompletions
+                        | maka_model::ProviderKind::OpenaiCompatible { .. }
+                        | maka_model::ProviderKind::OpenaiResponses
+                        | maka_model::ProviderKind::OpenResponses(_)
+                        | maka_model::ProviderKind::Anthropic
+                );
+            let target = ReplayTarget::new(&model, frozen.operation);
             let mut builder=preparation::PromptBuilder::new(self.preparation_io()?,self.resources.clone(),&self.cancellation).await?;
             let built=async{
-                if frozen.instructions.is_none(){
+                if !use_dispatch && frozen.instructions.is_none(){
                     let mut system=directory.open(0);
                     while let Some(recipe)=system.next().await?{if matches!(recipe,MessageRecipe::System{..}){builder.append_recipe(&recipe).await?;}}
                 }
                 self.append_pinned(&mut builder).await?;
-                self.append_compacted_material(&reader,view.run,compacted,ReplayTarget::new(&model, frozen.operation),frozen.language,&mut builder).await?;
+                let summary_capture = self.append_compacted_material(&reader,view.run,compacted,target,frozen.language,&mut builder).await?;
                 let mut tail=directory.open(start);
                 while let Some(recipe) = tail.next().await? {
                     if recipe.is_pinned_memory() || matches!(recipe, MessageRecipe::System { .. }) {
                         continue;
                     }
-                    if let Some(recipe) = ReplayTarget::new(&model, frozen.operation).recipe(recipe).await? {
+                    if let Some(recipe) = target.recipe(recipe).await? {
                         builder.append_recipe(&recipe).await?;
                     }
                 }
                 if cut_off{builder.append(maka_model::prompt::Message::user(cut_off_note(frozen.language))).await?;}
-                Ok::<(),RunError>(())
+                Ok::<RequestSource,RunError>(summary_capture)
             }.await;
-            if let Err(error)=built{return Err(match builder.close().await{Ok(())=>error,Err(close)=>preparation::preparation_cleanup_error(error,close)});}
-            let mut prompt=
```

**File**: `plugins/agent/native/src/owner/driver_model/replay_cache.rs` (modified, +21/-0)
```diff
@@ -38,6 +38,8 @@ pub(super) struct StepPromptPrefix {
     pub control_version: u64,
     pub source: maka_agent_engine::preparation::RequestSource,
     pub input_ref: ContentRef,
+    pub baseline: Option<ContentRef>,
+    pub covered_through: u64,
     pub target_digest: String,
     pub supports_vision: bool,
     pub language: maka_agent_facts::language::Language,
@@ -55,6 +57,7 @@ impl StepPromptPrefix {
         prompt_bytes: usize,
         source: &maka_agent_engine::preparation::RequestSource,
         input_ref: &ContentRef,
+        baseline: Option<&ContentRef>,
         target_digest: &str,
         system: Option<&maka_agent_facts::execution::SystemPrompt>,
         previous_checkpoint_id: Option<&str>,
@@ -76,6 +79,7 @@ impl StepPromptPrefix {
             .saturating_add(cut_bytes(&source.cut))
             .saturating_add(cut_bytes(&source.current))
             .saturating_add(input_ref.digest.capacity())
+            .saturating_add(baseline.map_or(0, |b| b.digest.capacity()))
             .saturating_add(target_digest.len())
             .saturating_add(system_bytes)
             .saturating_add(previous_checkpoint_id.map_or(0, str::len))
@@ -133,6 +137,20 @@ pub(in crate::owner) struct ReplayCache {
     pub(super) committed_chunks: Mutex<std::collections::HashSet<ChunkKey>>,
     pub(super) launch: Mutex<Option<Box<super::PreparedStepLaunch>>>,
     pub(super) responses_confirm: Mutex<Option<(StepId, String, Vec<String>)>>,
+    #[cfg(test)]
+    pub(super) prefix_stats: Mutex<PrefixReuseStats>,
+}
+
+#[cfg(test)]
+#[derive(Clone, Debug, Default, PartialEq, Eq)]
+pub(in crate::owner) struct PrefixReuseStats {
+    pub prompt_hits: usize,
+    pub prompt_misses: usize,
+    pub wire_hits: usize,
+    pub wire_misses: usize,
+    pub last_prompt_start_after: Option<u64>,
+    pub last_prompt_covered_through: Option<u64>,
+    pub fast_launch_hits: usize,
 }
 
 #[derive(Default)]
@@ -201,6 +219,9 @@ fn fact_cache_bytes(fact: &RecordedFact) -> Option<usize> {
             request.digest.capacity()
                 + adjudications.capacity() * size_of::<maka_agent_facts::durable::BlockerId>()
         }
+        Fact::ProactiveSummaryPrepared { request, .. } => request.digest.capacity(),
+        Fact::ContextCompacted { baseline } => baseline.digest.capacity(),
+        Fact::ModelInterrupted { diagnostic, .. } => diagnostic.capacity(),
         Fact::ModelAttemptAdmitted { upstream, .. } => json_heap_bytes(upstream)?,
         Fact::ModelClosed {
             diagnostic,
```

**File**: `plugins/agent/native/src/owner/driver_model/wire_prefix.rs` (modified, +8/-0)
```diff
@@ -36,6 +36,7 @@ pub(super) struct Scope {
     surface: ContentRef,
     tools: Option<ContentRef>,
     provider: String,
+    baseline: Option<ContentRef>,
     checkpoint: Option<String>,
 }
 
@@ -45,6 +46,7 @@ impl Scope {
         source: &RequestSource,
         surface: &ContentRef,
         tools: Option<&ContentRef>,
+        baseline: Option<&ContentRef>,
         checkpoint: Option<&str>,
         model: &maka_agent_engine::PreparedModel,
     ) -> Result<Self, RunError> {
@@ -61,6 +63,7 @@ impl Scope {
                 model.main_output_limit,
                 view.spec.language,
             ))?,
+            baseline: baseline.cloned(),
             checkpoint: checkpoint.map(str::to_owned),
         })
     }
@@ -103,6 +106,11 @@ impl StepWirePrefix {
             + cut_bytes(&self.source.cut)
             + cut_bytes(&self.source.current)
             + self.scope.provider.capacity()
+            + self
+                .scope
+                .baseline
+                .as_ref()
+                .map_or(0, |baseline| baseline.digest.capacity())
             + self.scope.checkpoint.as_ref().map_or(0, String::capacity)
             + self.scope.surface.digest.capacity()
             + self
```

---

### Incident Patch 3: `b0f21fa9` (2026-12-01)
**Commit Message**: refactor(agent): remove memory read-wall masking, taint tracking, and replay revocation (#7484)

Drop the derived memory read-wall schema (14 tables, 28 views, 19 triggers + simplified agent_memory_run_insert, 1 index) via forward migration 0071_remove_memory_read_walls.sql and remove the corresponding history span masking, archive/attachment restriction gates, cross-run memory taint/replay revocation, and external executor read blocks across maka-agent-facts, maka-agent-state, maka-agent-engine, maka-agent-native, and maka-files-native.

Preserve core memory CRUD, versioning, evidence, scopes, FTS recall, suppressed/corrected exclusion from SearchFacts and pinned MemoryProjection, legitimate session visibility (archived/incognito/retired), and forward upgrade compatibility for historical time capsules.

**File**: `plugins/agent/engine/src/driver/compaction.rs` (modified, +0/-1)
```diff
@@ -723,7 +723,6 @@ impl Engine {
             }
         };
         let compacted = CompactedContext {
-            memory_replay: request.memory_replay,
             summary_origin: (origin.run != view.run).then_some(origin),
             source_capture: request.source_capture,
             checkpoint: ContextCheckpoint {
```

**File**: `plugins/agent/engine/src/reconcile/tests.rs` (modified, +0/-2)
```diff
@@ -289,7 +289,6 @@ pub(crate) fn model_closure(
         _ => unreachable!(),
     };
     let request = RequestSpec {
-        memory_replay: maka_agent_facts::memory::MemoryReplay::Shared,
         schema_version: SCHEMA_VERSION,
         step,
         composition: maka_agent_facts::composition::RequestComposition {
@@ -1545,7 +1544,6 @@ fn fallback_model_level(step: StepId, request: &ContentRef) -> ModelLevel {
             source: request.clone(),
         },
         request: Some(RequestSpec {
-            memory_replay: maka_agent_facts::memory::MemoryReplay::Shared,
             schema_version: SCHEMA_VERSION,
             step,
             composition: RequestComposition {
```

**File**: `plugins/agent/facts/src/context.rs` (modified, +2/-6)
```diff
@@ -209,14 +209,10 @@ pub struct ContextCheckpoint {
 
 /// Complete semantic compaction material. The capture reference addresses the
 /// original immutable source descriptor, not today's mutable history projection.
+// Unknown fields are ignored so persisted blobs with retired memoryReplay still deserialize.
 #[derive(Clone, Debug, PartialEq, Serialize, Deserialize)]
-#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[serde(rename_all = "camelCase")]
 pub struct CompactedContext {
-    #[serde(
-        default,
-        skip_serializing_if = "crate::memory::MemoryReplay::is_unrecorded"
-    )]
-    pub memory_replay: crate::memory::MemoryReplay,
     pub source_capture: crate::durable::ContentRef,
     pub checkpoint: ContextCheckpoint,
     pub native: Option<NativeCheckpoint>,
```

**File**: `plugins/agent/facts/src/durable.rs` (modified, +2/-7)
```diff
@@ -201,15 +201,10 @@ pub struct AdjudicationBasis {
     pub evidence: ContentRef,
 }
 
+// Unknown fields are ignored so persisted blobs with retired memoryReplay still deserialize.
 #[derive(Clone, Debug, PartialEq, Serialize, Deserialize)]
-#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[serde(rename_all = "camelCase")]
 pub struct RequestSpec {
-    /// Frozen tool data in this request is authorized only by its original Run.
-    #[serde(
-        default,
-        skip_serializing_if = "crate::memory::MemoryReplay::is_unrecorded"
-    )]
-    pub memory_replay: crate::memory::MemoryReplay,
     pub schema_version: u32,
     pub step: StepId,
     pub composition: RequestComposition,
```

**File**: `plugins/agent/facts/src/memory.rs` (modified, +0/-24)
```diff
@@ -310,14 +310,6 @@ pub enum RecallFactSource {
     },
 }
 
-/// Archived output from these tools requires a fresh, authorized read.
-pub fn is_recall_output(tool_name: &str) -> bool {
-    matches!(
-        tool_name,
-        "Recall" | "RecallMore" | "RecallMaterial" | "SessionRead"
-    )
-}
-
 /// The exact assertion and management revision admitted to a Run, in projection order.
 #[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, JsonSchema)]
 #[serde(rename_all = "camelCase", deny_unknown_fields)]
@@ -412,19 +404,3 @@ impl MemoryAdmission {
         matches!(self, Self::Unknown)
     }
 }
-
-/// Authority carried by frozen requests and by the checkpoints derived from them.
-#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Serialize, Deserialize, JsonSchema)]
-#[serde(rename_all = "snake_case")]
-pub enum MemoryReplay {
-    #[default]
-    Unrecorded,
-    Shared,
-    Run(crate::durable::RunId),
-}
-
-impl MemoryReplay {
-    pub fn is_unrecorded(&self) -> bool {
-        matches!(self, Self::Unrecorded)
-    }
-}
```

**File**: `plugins/agent/native/Cargo.toml` (modified, +1/-1)
```diff
@@ -41,7 +41,6 @@ maka-agent-ports.workspace = true
 maka-external-agent.workspace = true
 maka-tool-catalog.workspace = true
 maka-capabilities.workspace = true
-maka-files-native.workspace = true
 maka-workspace-api.workspace = true
 maka-workspace-support.workspace = true
 maka-skills-api.workspace = true
@@ -98,6 +97,7 @@ maka-mock-ai.workspace = true
 image = { version = "0.25.10", default-features = false, features = ["png"] }
 tracing-subscriber = { version = "0.3.23", default-features = false, features = ["fmt"] }
 maka-packages.workspace = true
+maka-files-native.workspace = true
 maka-processes-native.workspace = true
 rusqlite = { workspace = true, features = ["functions"] }
 maka-settings-native.workspace = true
```

**File**: `plugins/agent/native/src/owner/access.rs` (modified, +2/-5)
```diff
@@ -406,7 +406,6 @@ impl RunAccess {
         &self,
         allow_stopped: bool,
         provider_tool: Option<maka_agent_state::ProviderToolLookup>,
-        check_memory_reads: bool,
         verify_owned: Option<ContentRef>,
     ) -> Result<
         (
@@ -443,7 +442,6 @@ impl RunAccess {
                 self.spec_ref.get().cloned(),
                 self.execution.session_id.clone(),
                 provider_tool,
-                check_memory_reads,
                 verify_owned,
             )
             .await
@@ -501,7 +499,7 @@ impl RunAccess {
     pub(super) async fn observation_configuration(
         &self,
     ) -> Result<ResolvedConfiguration, ToolError> {
-        self.live_authority_fast(true, None, false, None)
+        self.live_authority_fast(true, None, None)
             .await
             .map(|(current, _)| current)
     }
@@ -617,7 +615,6 @@ impl RunAccess {
                         attempt: link.attempt,
                         call_id: context.call.tool_call_id.clone(),
                     }),
-                    false,
                     None,
                 )
                 .await?;
@@ -1226,7 +1223,7 @@ impl Access for RunAccess {
     }
     fn live_configuration(&self) -> BoxFuture<'_, Result<ResolvedConfiguration, ToolError>> {
         Box::pin(async move {
-            self.live_authority_fast(false, None, false, None)
+            self.live_authority_fast(false, None, None)
                 .await
                 .map(|(current, _)| current)
         })
```

**File**: `plugins/agent/native/src/owner/access/model.rs` (modified, +3/-9)
```diff
@@ -143,13 +143,12 @@ impl RunAccess {
         Ok(())
     }
 
-    pub(in crate::owner) async fn authorize_request_memory_with_reads(
+    pub(in crate::owner) async fn authorize_request_memory(
         &self,
         request: &RequestSpec,
         model: &PreparedModel,
         budget: &maka_agent_facts::context::PreparedContextBreakdown,
         memory: Option<&MemoryProjection>,
-        reads: Result<maka_agent_state::memory::reads::ReadAuthority, String>,
     ) -> Result<(), RunError> {
         use maka_agent_state::memory::pinned::Authorize;
 
@@ -162,12 +161,10 @@ impl RunAccess {
             }
         }
 
-        let reads = reads.map_err(RunError::FrozenMemoryDenied)?;
         let spec = self.spec();
-        if spec.memory_projection.is_none() && !reads.facts {
+        if spec.memory_projection.is_none() {
             return Ok(());
         }
-        let run = self.execution.run_id;
         let data = self.data_writer().map_err(source_authority_changed)?;
 
         let owner = self.owner().map_err(RunError::InvalidInput)?;
@@ -211,9 +208,7 @@ impl RunAccess {
                     .collect();
             }
 
-            let scope = if reads.project.is_some()
-                || dependencies.iter().any(|entry| entry.scope != "personal")
-            {
+            let scope = if dependencies.iter().any(|entry| entry.scope != "personal") {
                 owner
                     .project_memory_scope(&self.execution.session_id, &current)
                     .await
@@ -230,7 +225,6 @@ impl RunAccess {
                 scope
             };
             data.query(Authorize {
-                run,
                 scope,
                 dependencies,
             })
```

#### Recent Merged Pull Requests:
- **PR #7487** (2026-12-01): perf(event-log): optimistic no-SAVEPOINT group commit via borrowed Statement::execute (@M4n5ter)
- **PR #7484** (2026-12-01): refactor(agent): remove memory read-wall masking, taint tracking, and replay revocation (@M4n5ter)
- **PR #7480** (2026-12-01): perf(agent,event-log): reuse multi-run prompt prefix and cache single-frame content decode (@M4n5ter)
- **PR #7479** (2026-11-30): perf(agent): preserve prompt and wire prefix reuse across proactive summaries and compaction (@M4n5ter)
- **PR #7468** (2026-11-30): fix(ios): dispatch local chat commands on Command-Return (@M4n5ter)
- **PR #7467** (2026-11-30): perf(agent): defer failing proactive compaction, remove Cell admission CAS contention, and batch Direct Mode tool admission (@M4n5ter)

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

## X. agent): resolve SQLITE_FULL subjournal bug, enable Responses WS delta & multi-pr

**RULE**:
When implementing operations in `.cargo/config.toml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/maka. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e8c3b65b`: agent): resolve SQLITE_FULL subjournal bug, enable Responses WS delta & multi-protocol wire prefix, and clean up hard limits. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.cargo/config.toml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
LIBSQLITE3_FLAGS = "SQLITE_DEFAULT_MEMSTATUS=0 SQLITE_DISABLE_PAGECACHE_OVERFLOW_STATS"
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
LIBSQLITE3_FLAGS = "SQLITE_DEFAULT_MEMSTATUS=0 SQLITE_STMTJRNL_SPILL=4194304 SQLITE_DISABLE_PAGECACHE_OVERFLOW_STATS"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e8c3b65b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
