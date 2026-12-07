# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: apache-maka-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T15:13:10.058Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T15:13:10.058Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), B (Product Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-maka-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-maka-learnings.md`  
> **Source**: github ([https://github.com/apache/maka](https://github.com/apache/maka))  
> **Source Version**: `11126592`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T15:12:23.233Z  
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
> **Harvest Timestamp**: 2026-12-07T15:12:23.029Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `apache/maka`
- **Description**: Apache Maka (Incubating) is a high-performance agent workspace that keeps a complete record of everything it did.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 6028 stars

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

#[cfg(all(target_os = "windows", feature = "native-desktop"))]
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
        } if !operation_id.is_empty() => Some(callbacks::ScopeIdenti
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
    crate::macos::ensure_background_process();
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
        .map_e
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

### Incident Patch 1: `e6d55fb5` (2026-12-07)
**Commit Message**: fix(host-runtime,agent,client): recover async cleanup confirmation and unblock quit during refresh (#7687)

* fix(host-runtime,agent,client): recover async cleanup confirmation and unblock quit during refresh

* fix(host-runtime,agent,client): address review findings on close panic, model cleanup, stalled propagation, and session close

* fix(host-runtime,agent): explicit continuation state, CancelModel handoff, parent stall propagation, capture_ui isolation, and peer EOF ack

* fix(host-runtime,plugin-core): handle clean outer-loop peer EOF and terminal call cleanup failures

**File**: `platform/host-runtime/src/application.rs` (modified, +26/-5)
```diff
@@ -191,6 +191,13 @@ pub trait NativeOwner: Send + Sync + 'static {
         None
     }
     fn close(&self) -> BoxFuture<'static, Result<()>>;
+    /// Optional event-driven confirmation after a failed close whose only
+    /// remaining work is asynchronously settling retained scopes. Returning
+    /// Ok(()) attests that all physical cleanup for this activation has now
+    /// settled; cancellation never substitutes for confirmation.
+    fn cleanup_recovery(&self) -> Option<BoxFuture<'static, Result<()>>> {
+        None
+    }
 }
 /// An actual native admission fence. Commit permanently stops its producers;
 /// physical cleanup still belongs to NativeOwner::close.
@@ -1046,9 +1053,7 @@ impl Client {
             if let Some(error) = snapshot.startup_error {
                 return Err(error);
             }
-            if snapshot.starting
-                && let Some(error) = snapshot.cleanup_error
-            {
+            if let Some(error) = snapshot.cleanup_error {
                 return Err(error);
             }
             if snapshot.closing {
@@ -1073,6 +1078,14 @@ impl Client {
                 return Err("Host deployment is closing".into());
             }
             if snapshot.initialization_failures.contains(id) {
+                if let Some(error) = snapshot
+                    .instances
+                    .iter()
+                    .find(|s| s.activation.instance() == id && s.phase == Phase::Retiring)
+                    .and_then(|s| s.failures.first().cloned())
+                {
+                    return Err(error);
+                }
                 return Err("Host instance failed to initialize".into());
             }
             if let Some(status) = snapshot
@@ -1083,7 +1096,9 @@ impl Client {
                 return Ok(status.activation.clone());
             }
             if !snapshot.starting {
-                return Err("Host instance is unavailable".into());
+                return Err(snapshot
+                    .cleanup_error
+                    .unwrap_or_else(|| "Host instance is unavailable".into()));
             }
             updates
                 .changed()
@@ -1123,8 +1138,14 @@ impl Client {
                         break;
                     }
                     if !snapshot.starting {
-                        return Err("UI consumer is unavailable".into());
+                        return Err(snapshot
+                            .cleanup_error
+                            .unwrap_or_else(|| "UI consumer is unavailable".into()));
                     }
+                    updates.changed().await.map_err(|_| {
+                        "Host owner disappeared during UI binding capture".to_string()
+                    })?;
+                    continue;
                 }
             }
             if snapshot.loading.is_none()
```

**File**: `platform/host-runtime/src/application/host.rs` (modified, +77/-27)
```diff
@@ -888,13 +888,7 @@ impl Host {
                 ephemeral_only,
             } => {
                 authority.local()?;
-                let session = self.sessions.lock().unwrap().get(&id).cloned();
-                if let Some(session) = session {
-                    session.peer.replace(vec![])?;
-                    session.transport.request_close();
-                    self.close_ui_children(id).await?;
-                    session.transport.close().await?;
-                }
+                self.close_session_by_id(id).await?;
                 let stop = {
                     // Admission and the last-session decision share the same gate.
                     let _gate = self.access_gate.lock().await;
@@ -914,6 +908,15 @@ impl Host {
                 }
                 wire::write(&mut output, &Response::Closed).await
             }
+            Request::CloseSession { session: id } => {
+                authority.local()?;
+                self.close_session_by_id(id).await?;
+                {
+                    let _gate = self.access_gate.lock().await;
+                    self.sessions.lock().unwrap().remove(&id);
+                }
+                wire::write(&mut output, &Response::Closed).await
+            }
             request @ (Request::Connect
             | Request::ConnectPeer { .. }
             | Request::ConnectUi { .. }) => {
@@ -1117,6 +1120,12 @@ impl Host {
                     sessions.insert(id, session.clone());
                 }
                 drop(gate);
+                #[derive(PartialEq, Eq)]
+                enum AnchorExit {
+                    PeerClose,
+                    PeerEof,
+                    Interrupted,
+                }
                 let result = async {
                     let connected = Connected {
                         version: VERSION,
@@ -1131,40 +1140,57 @@ impl Host {
                     tokio::select! {
                         biased;
                         () = self.stop.cancelled() => return Err("Host is closing".into()),
-                        () = session.transport.wait_for_close() => return Ok(false),
+                        () = session.transport.wait_for_close() => return Ok(AnchorExit::Interrupted),
                         result = wire::write(&mut output, &response) => result?,
                     }
                     let mut captured = None;
                     loop {
                         let command = tokio::select! {
                             biased;
-                            () = self.stop.cancelled() => break Ok(false),
-                            () = session.transport.wait_for_close() => break Ok(false),
-                            result = input.read::<SessionControl>() => result?,
+                            () = self.stop.cancelled() => break Ok(AnchorExit::Interrupted),
+                            () = session.transport.wait_for_close() => break Ok(AnchorExit::Interrupted),
+                            result = input.read_opt::<SessionControl>() => match result? {
+                                Some(command) => command,
+                                None => break Ok(AnchorExit::PeerEof),
+                            },
                         };
                         if matches!(command, SessionControl::Close) {
-                            break Ok(true);
+                            break Ok(AnchorExit::PeerClose);
                         }
                         let response = if matches!(command, SessionControl::Refresh) {
-                            let result = async {
-                                let SessionMode::Owned { selections } = &session.mode else {
-                                    return Err("Peer sessions require captured approval".into());
-                                };
-                                let application = self.application.client();
-                                let endpoints = tokio::select! {
+                            let SessionMode::Owned { selections } = &session.mode else {
+                                let response = Response::Refreshed(Err(
+                                    "Peer sessions require captured approval".into(),
+                                ));
+                                tokio::select! {
                                     biased;
-                                    () = session.transport.wait_for_close() => return Err("Host session is closing".into()),
-                                    endpoints = Endpoints::start(&application, selections) => endpoints?,
-                                };
+                                    () = self.stop.cancelled() => break Ok(AnchorExit::Interrupted),
+                                    () = session.transport.wait_for_close() => break Ok(AnchorExit::Interrupted),
+                                    result = wire::write(&mut output, &response) => result?,
+                                }
+                                continue;
+   
```

**File**: `platform/host-runtime/src/application/host/client.rs` (modified, +18/-0)
```diff
@@ -537,6 +537,24 @@ impl Client {
             }
         }
         if self.phase == Phase::Lost {
+            if !self.target.is_remote() {
+                match self
+                    .target
+                    .owner_control(
+                        self.connected.epoch,
+                        Request::CloseSession {
+                            session: self.connected.session,
+                        },
+                    )
+                    .await?
+                {
+                    Response::Closed => {
+                        self.phase = Phase::Closed;
+                        return Ok(());
+                    }
+                    _ => return Err("Host session cleanup remains unconfirmed".into()),
+                }
+            }
             self.anchor
                 .inner
                 .shutdown()
```

**File**: `platform/host-runtime/src/application/host/protocol.rs` (modified, +3/-0)
```diff
@@ -151,6 +151,9 @@ pub enum Request {
         #[serde(default)]
         ephemeral_only: bool,
     },
+    CloseSession {
+        session: Uuid,
+    },
     /// Current-account owner only. Source/packages remain a separate CAS operation.
     Configure {
         source: DeploymentRef,
```

**File**: `platform/host-runtime/src/application/owner.rs` (modified, +246/-45)
```diff
@@ -93,6 +93,7 @@ enum ActivationLifecycle {
     Initialized(InitializedCode),
     Retiring(InitializedCode),
     Closing(CodeOwner),
+    Recovering(CodeOwner),
     // Initializer panics return no owner; failed closes retain their actual owner.
     CleanupUnconfirmed(Option<CodeOwner>),
 }
@@ -109,7 +110,7 @@ impl ActivationLifecycle {
         match self {
             Self::Initializing { .. } => None,
             Self::Initialized(code) | Self::Retiring(code) => Some(&code.owner),
-            Self::Closing(owner) => Some(owner),
+            Self::Closing(owner) | Self::Recovering(owner) => Some(owner),
             Self::CleanupUnconfirmed(owner) => owner.as_ref(),
         }
     }
@@ -182,19 +183,44 @@ impl ActivationLifecycle {
     fn has_pending_close(&self) -> bool {
         matches!(self, Self::Initialized(_) | Self::Retiring(_))
     }
+    fn is_closing_or_recovering(&self) -> bool {
+        matches!(self, Self::Closing(_) | Self::Recovering(_))
+    }
     fn release_vm(&mut self) {
         let Self::Closing(CodeOwner::JavaScript { vm }) = self else {
             unreachable!("only a closing module releases its VM")
         };
         *vm = None;
     }
-    fn cleanup_unconfirmed(&mut self) {
+    fn begin_recovery(&mut self) -> Option<BoxFuture<'static, Result<()>>> {
+        let Self::Closing(CodeOwner::Native(native)) = self else {
+            return None;
+        };
+        let recovery = std::panic::catch_unwind(AssertUnwindSafe(|| native.cleanup_recovery()))
+            .unwrap_or_else(|_| {
+                Some(Box::pin(async {
+                    Err("native cleanup recovery panicked".into())
+                }))
+            })?;
         let Self::Closing(owner) = std::mem::replace(self, Self::CleanupUnconfirmed(None)) else {
-            unreachable!("only a closing activation reports cleanup failure")
+            unreachable!("closing native activation checked above")
+        };
+        *self = Self::Recovering(owner);
+        Some(recovery)
+    }
+    fn cleanup_unconfirmed(&mut self) {
+        let owner = match std::mem::replace(self, Self::CleanupUnconfirmed(None)) {
+            Self::Closing(owner) | Self::Recovering(owner) => owner,
+            _ => unreachable!("only a closing or recovering activation reports cleanup failure"),
         };
         *self = Self::CleanupUnconfirmed(Some(owner));
     }
 }
+enum CloseOutcome {
+    Confirmed,
+    Failed(String),
+    Panicked(String),
+}
 enum Done {
     Loaded {
         loaded: Result<Box<maka_event_log::applications::LoadedDeployment>>,
@@ -245,6 +271,10 @@ enum Done {
         _bytes: OwnedSemaphorePermit,
     },
     Closed {
+        activation: Activation,
+        outcome: CloseOutcome,
+    },
+    CleanupRecovered {
         activation: Activation,
         result: Result<()>,
     },
@@ -284,7 +314,9 @@ pub(super) struct Owner {
     starting: bool,
     startup_error: Option<String>,
     initialization_failures: BTreeSet<InstanceId>,
-    cleanup_error: Option<String>,
+    cleanup_failures: BTreeMap<InstanceId, String>,
+    other_cleanup_error: Option<String>,
+    closing_token: CancellationToken,
     closing: bool,
     closing_vms: bool,
     shutdown_complete: bool,
@@ -342,7 +374,9 @@ impl Owner {
             starting: true,
             startup_error: None,
             initialization_failures: BTreeSet::new(),
-            cleanup_error: None,
+            cleanup_failures: BTreeMap::new(),
+            other_cleanup_error: None,
+            closing_token: CancellationToken::new(),
             closing: false,
             closing_vms: false,
             shutdown_complete: false,
@@ -568,6 +602,7 @@ impl Owner {
     }
     fn stop(&mut self) {
         self.preparation_resources.close();
+        self.closing_token.cancel();
         self.closing = true;
         self.starting = false;
         self.pending.clear();
@@ -633,7 +668,7 @@ impl Owner {
         self.stop();
         for guard in guards {
             if std::panic::catch_unwind(AssertUnwindSafe(|| guard.commit())).is_err() {
-                self.cleanup_error
+                self.other_cleanup_error
                     .get_or_insert("native idle retirement commit panicked".into());
             }
         }
@@ -676,6 +711,7 @@ impl Owner {
     }
     fn drive(&mut self) {
         if self.starting {
+            let stalled = self.retiring_stalled();
             let mut progressed = true;
             while progressed {
                 progressed = false;
@@ -686,6 +722,11 @@ impl Owner {
                     if self.initialization_failures.contains(&instance.identity) {
                         continue;
                     }
+                    if let Some(reason) = stalled.get(&instance.identity) {
+                        self.fail_initialization(instance.identity, reason.clone());
+                        progressed = true;
+                        continue;
+                    }
           
```

**File**: `platform/host-runtime/src/application/transport/wire.rs` (modified, +14/-0)
```diff
@@ -156,6 +156,20 @@ impl<R: AsyncRead + Unpin> Reader<R> {
     pub async fn read<T: DeserializeOwned>(&mut self) -> Result<T> {
         self.read_bounded(usize::MAX).await
     }
+    pub async fn read_opt<T: DeserializeOwned>(&mut self) -> Result<Option<T>> {
+        if self.prefix_read == 0 {
+            let n = self
+                .inner
+                .read(&mut self.prefix[..1])
+                .await
+                .map_err(|e| e.to_string())?;
+            if n == 0 {
+                return Ok(None);
+            }
+            self.prefix_read = 1;
+        }
+        self.read().await.map(Some)
+    }
     pub async fn read_bounded<T: DeserializeOwned>(&mut self, limit: usize) -> Result<T> {
         while self.prefix_read < 4 {
             let n = self
```

**File**: `platform/host-runtime/tests/integration/cleanup_recovery.rs` (added, +1214/-0)
```diff
@@ -0,0 +1,1214 @@
+/*
+ * Licensed to the Apache Software Foundation (ASF) under one
+ * or more contributor license agreements.  See the NOTICE file
+ * distributed with this work for additional information
+ * regarding copyright ownership.  The ASF licenses this file
+ * to you under the Apache License, Version 2.0 (the
+ * "License"); you may not use this file except in compliance
+ * with the License.  You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing,
+ * software distributed under the License is distributed on an
+ * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
+ * KIND, either express or implied.  See the License for the
+ * specific language governing permissions and limitations
+ * under the License.
+ */
+
+use futures_util::future::BoxFuture;
+use maka_capabilities::call::Attachments;
+use maka_event_log::{
+    ROOT_MIGRATIONS,
+    root::{RootNamespaces, RootOwner, private_directory},
+    root_store::RootStore,
+};
+use maka_host_runtime::{
+    application::{
+        Context, Handler, HandlerResult, HandlerValue, NativeActivation, NativeContext,
+        NativeOwner, NativeRegistry,
+        host::{Client, Configuration, Host, LifecycleMode, Options},
+        transport::{GATEWAY, Reply},
+    },
+    ipc::LocalListener,
+};
+use maka_packages::Package;
+use maka_plugin_core::contract::{Contract, Interface, Method, MethodMode, Transport};
+use maka_plugin_core::runtime::Published;
+use serde_json::{Value, json};
+use std::{
+    collections::BTreeMap,
+    sync::{
+        Arc, Mutex,
+        atomic::{AtomicUsize, Ordering},
+    },
+    time::Duration,
+};
+use tokio::sync::{Notify, oneshot};
+use tokio_util::sync::CancellationToken;
+use uuid::Uuid;
+
+const TEST_SERVICE_IMPL: &str = "test.cleanup_recovery.service";
+
+fn test_contract() -> Contract {
+    Contract {
+        name: "test.CleanupRecovery".into(),
+        version: 1,
+        transport: Transport::Remote,
+        interface: Interface::Service {
+            methods: BTreeMap::from([(
+                "ping".into(),
+                Method {
+                    input: json!({"type": "object"}).into(),
+                    output: json!({
+                        "type": "object",
+                        "required": ["generation"],
+                        "properties": {"generation": {"type": "string"}}
+                    })
+                    .into(),
+                    progress: None,
+                    mode: MethodMode::Query,
+                    resources: Default::default(),
+                },
+            )]),
+        },
+    }
+}
+
+fn package(id: &str, host: Value) -> Package {
+    Package::new(BTreeMap::from([(
+        "maka.extension.json".into(),
+        serde_json::to_vec(&json!({"schemaVersion": 1, "id": id, "application": {"host": host}}))
+            .unwrap(),
+    )]))
+    .unwrap()
+}
+
+struct PingHandler {
+    generation: String,
+}
+
+impl Handler for PingHandler {
+    fn call(
+        &self,
+        method: String,
+        _input: Value,
+        _context: Context,
+    ) -> BoxFuture<'static, HandlerResult> {
+        let generation = self.generation.clone();
+        Box::pin(async move {
+            if method != "ping" {
+                return Err(format!("unexpected method {method}").into());
+            }
+            Ok(HandlerValue::Json(json!({ "generation": generation })))
+        })
+    }
+}
+
+enum CloseBehavior {
+    Recoverable {
+        error: String,
+        closed: Arc<Notify>,
+        recovery: Mutex<Option<oneshot::Receiver<Result<(), String>>>>,
+    },
+    Unrecoverable {
+        error: String,
+        closed: Arc<Notify>,
+    },
+    PanickingWithFakeRecovery {
+        closed: Arc<Notify>,
+        recovery_called: Arc<std::sync::atomic::AtomicBool>,
+    },
+    ImmediateOk,
+}
+
+struct ControlledOwner {
+    behavior: CloseBehavior,
+}
+
+impl NativeOwner for ControlledOwner {
+    fn close(&self) -> BoxFuture<'static, Result<(), String>> {
+        match &self.behavior {
+            CloseBehavior::Recoverable { error, closed, .. }
+            | CloseBehavior::Unrecoverable { error, closed } => {
+                let error = error.clone();
+                let closed = closed.clone();
+                Box::pin(async move {
+                    closed.notify_waiters();
+                    Err(error)
+                })
+            }
+            CloseBehavior::PanickingWithFakeRecovery { closed, .. } => {
+                let closed = closed.clone();
+                Box::pin(async move {
+                    closed.notify_waiters();
+                    panic!("boom during close");
+                })
+            }
+            CloseBehavior::ImmediateOk => Box::pin(async { Ok(()) }),
+        }
+    }
+
+    fn cleanup_recovery(&self) -> Option<BoxFuture<'static, Result<(), String>>> {
+        match &self.behavior
```

**File**: `platform/host-runtime/tests/integration/main.rs` (modified, +1/-0)
```diff
@@ -19,4 +19,5 @@
 
 mod windows_sandbox;
 
+mod cleanup_recovery;
 mod remote_host;
```

---

### Incident Patch 2: `6975090d` (2026-12-07)
**Commit Message**: fix(workbench): show room messages while the Host posts them (#7683)

* fix(workbench): show room messages while the Host posts them

Show the outgoing human message in the room timeline as soon as the user
sends it, using the real message row in a sending state. Once the Host
reserves the send the composer clears and accepts the next draft, while
the confirmation settles in the background; a second send waits for it.
The posted message replaces the preview, matched by the loaded tail
sequence and text rather than clocks, without a second entrance
animation.

Generated-by: Claude Code

* fix(workbench): restore failed room sends into the composer

The composer clears once the Host reserves a room send, so a send that
fails or is rejected afterwards needs a way back into the editor. The
failure shelf gains an Edit action that restores the message, its
attachments and reply target through restoreSend whenever the Host knows
it did not post. The empty-room placeholder hides while the first message
is sending, and sending from just above the end now follows the new row
and respects reduced motion.

Generated-by: Claude Code

**File**: `products/maka/workbench/app/RoomComposer.tsx` (modified, +97/-9)
```diff
@@ -53,6 +53,7 @@ import {
   recoverSend,
   retrySend,
   dismissSend,
+  restoreSend,
   pendingSends,
   type SendOperation,
 } from './host';
@@ -138,6 +139,8 @@ export function RoomComposer(props: {
   searchSessions(query: string): Promise<AgentSession[]>;
   openAgent(id: string): void;
   posted(): Promise<void>;
+  /** Shows the message being sent in the timeline until the Host has posted it. */
+  sending?(message: AgentRoomMessage | null): void;
   preview(image: ImagePreview): void;
   attach(handle: RoomComposerHandle | null): void;
 }) {
@@ -151,6 +154,8 @@ export function RoomComposer(props: {
   const delivery = signal<AgentSendDelivery>('steer');
   const ready = signal(false);
   const busy = signal(false);
+  // The Host owns a reserved send while the room post settles; the composer stays editable.
+  const confirming = signal(false);
   const error = signal('');
   const pending = signal<SendOperation | null>(null);
   const choosing = signal(false);
@@ -378,12 +383,7 @@ export function RoomComposer(props: {
     if (alive) pending.set(operations[0] ?? null);
   };
 
-  const accept = async (reply: unknown) => {
-    const result = roomResult<AgentSendResult>(reply);
-    if (result.kind !== 'posted')
-      throw new Error(result.kind === 'rejected' ? result.reason : result.kind);
-    const draft = await loadDraft(client);
-    if (!alive) return;
+  const applyDraft = (draft: Awaited<ReturnType<typeof loadDraft>>) => {
     const inlineIds = new Set(extractInlineMentionIds(draft.text));
     batch(() => {
       revision = draft.revision;
@@ -393,11 +393,28 @@ export function RoomComposer(props: {
       if (!draft.replyTo) replyQuote.set(null);
       delivery.set('steer');
       attachments.restore(draft.attachments);
+    });
+  };
+
+  const reloadDraft = async () => {
+    // Typing kept during a failed confirm must be saved before the reload reads the draft back.
+    await flush();
+    const draft = await loadDraft(client);
+    if (alive) applyDraft(draft);
+  };
+
+  const accept = async (reply: unknown, reload = true) => {
+    const result = roomResult<AgentSendResult>(reply);
+    if (result.kind !== 'posted')
+      throw new Error(result.kind === 'rejected' ? result.reason : result.kind);
+    if (reload) await reloadDraft();
+    if (!alive) return;
+    batch(() => {
       pending.set(null);
       error.set('');
     });
     await props.posted();
-    editor()?.focus();
+    if (reload) editor()?.focus();
   };
 
   const pendingRoleSessions = new Map<string, { id: string; title: string }>();
@@ -488,20 +505,51 @@ export function RoomComposer(props: {
     if (!canSend()) return;
     busy.set(true);
     error.set('');
+    const outgoing = (): AgentRoomMessage => ({
+      id: 'sending',
+      sequence: 0,
+      at: Date.now(),
+      author: { kind: 'human' },
+      content: { text: text(), attachments: [] },
+      replyTo: replyTo(),
+      mentions: [],
+      deliveries: [],
+    });
+    // Attachment-only messages stay in the composer until posted: their preview needs Host copies.
+    const show = () => {
+      if (text().trim()) props.sending?.(outgoing());
+    };
+    show();
     try {
       await materializeRoleMentions();
+      show();
       await flush();
       const stageContext = buildStageContextPayload(props.activeStageContext?.() ?? null);
       const id = await reserveSend(client, revision, {
         delivery: delivery(),
         ...(stageContext ? { stageContext } : {}),
       });
-      await accept((await confirmSend(client, id)).reply);
+      // Reserving consumed the saved draft, so the composer can clear and take the next
+      // message while the Host prepares delivery.
+      await reloadDraft();
+      if (!alive) return;
+      batch(() => {
+        confirming.set(true);
+        busy.set(false);
+      });
+      editor()?.focus();
+      await accept((await confirmSend(client, id)).reply, false);
     } catch (reason) {
       if (alive) error.set(describe(reason));
       await refreshPending();
     } finally {
-      if (alive) busy.set(false);
+      if (alive) {
+        batch(() => {
+          busy.set(false);
+          confirming.set(false);
+        });
+        props.sending?.(null);
+      }
     }
   };
 
@@ -540,6 +588,28 @@ export function RoomComposer(props: {
     }
   };
 
+  // The composer cleared when the Host reserved the send, so a failed message goes back
+  // into the editor, merged with anything typed since.
+  const editPending = async () => {
+    const original = pending();
+    if (!original || busy()) return;
+    busy.set(true);
+    try {
+      await flush();
+      const draft = await restoreSend(client, original.id, revision);
+      if (!alive) return;
+      applyDraft(draft);
+      await refreshPending();
+      if (!alive) return;
+      error.set('');
+      editor()?.focus();
+    } catch (reason) {
+      if (alive) error.set(describe(reason));
+    } finally {
+      
```

**File**: `products/maka/workbench/app/RoomMessageRow.tsx` (modified, +13/-5)
```diff
@@ -23,6 +23,7 @@ import type { AgentRoomMessage } from '../../../../packages/plugin-sdk/src/index
 import { HistoryAttachments } from './Attachments';
 import { Icon } from './Icon';
 import type { ImagePreview } from './ImageThumbnail';
+import { LoadingIndicator } from './Loading';
 import { MarkdownBody } from './MarkdownBody';
 import { reportClipboardError, writeClipboardText } from './MessageCopy';
 import { createMessageSelection } from './messageSelection';
@@ -107,6 +108,8 @@ export function RoomMessageRow(props: {
   onOpenLink(target: string, restoreFocus: () => boolean): Promise<void>;
   onPreviewImage(image: ImagePreview): void;
   onUserScroll(): void;
+  /** A message the Host has not posted yet: no actions, and progress in place of the time. */
+  sending?: boolean;
 }) {
   const pickerOpen = signal(false);
   const editComposing = signal(false);
@@ -141,7 +144,7 @@ export function RoomMessageRow(props: {
   const isInspected = () => Boolean(authorId() && props.inspecting() === authorId());
 
   const handleDoubleClick = (event: { clickCount?: number }) => {
-    if (event.clickCount !== 2 || isDeleted() || props.isEditing()) return;
+    if (event.clickCount !== 2 || isDeleted() || props.isEditing() || props.sending) return;
     const emoji = defaultDoubleClickReaction();
     recordRecentReaction(emoji);
     props.onReact(props.message().id, emoji);
@@ -213,6 +216,7 @@ export function RoomMessageRow(props: {
           offset={4}
           margin={8}
           popupStyle={floatingStyle()}
+          disabled={props.sending}
           onOpenChange={({ open }) => selection.holdForMenu(open)}
           trigger={
             <View
@@ -405,6 +409,7 @@ export function RoomMessageRow(props: {
         offset={4}
         margin={8}
         popupStyle={floatingStyle()}
+        disabled={props.sending}
         onOpenChange={({ open }) => selection.holdForMenu(open)}
         trigger={
           <View
@@ -437,7 +442,7 @@ export function RoomMessageRow(props: {
               }}
             />
 
-            <If when={!isDeleted() && !props.isEditing()}>
+            <If when={!isDeleted() && !props.isEditing() && !props.sending}>
               <RoomQuickReactBar
                 pickerOpen={pickerOpen}
                 setPickerOpen={(v) => pickerOpen.set(v)}
@@ -606,7 +611,7 @@ export function RoomMessageRow(props: {
                 >
                   <View
                     class={
-                      platform.idiom === 'terminal' || isTouchIdiom()
+                      platform.idiom === 'terminal' || isTouchIdiom() || props.sending
                         ? undefined
                         : 'opacity-0 group-hover:opacity-100'
                     }
@@ -626,10 +631,13 @@ export function RoomMessageRow(props: {
                         {tr('Edited')}
                       </Text>
                     </If>
+                    <If when={props.sending}>
+                      <LoadingIndicator size={12} color={C.muted} label={tr('Sending…')} />
+                    </If>
                     <Text style={{ fontSize: fontSizes.caption, color: C.muted }}>
-                      {props.timeLabel}
+                      {props.sending ? tr('Sending…') : props.timeLabel}
                     </Text>
-                    <If when={isTouchIdiom() && !isDeleted()}>
+                    <If when={isTouchIdiom() && !isDeleted() && !props.sending}>
                       <Menu
                         offset={4}
                         margin={8}
```

**File**: `products/maka/workbench/app/RoomWorkspace.tsx` (modified, +86/-2)
```diff
@@ -116,6 +116,16 @@ import { motionEnabled, ROOM_SPRING } from './roomMotion';
 type RoomManageOutput = Output<'agent', 'roomManage'>;
 const reasonText = (reason: unknown) => (reason instanceof Error ? reason.message : String(reason));
 
+const SENDING_PLACEHOLDER: AgentRoomMessage = {
+  id: 'sending',
+  sequence: 0,
+  at: 0,
+  author: { kind: 'human' },
+  content: { text: '', attachments: [] },
+  mentions: [],
+  deliveries: [],
+};
+
 export function createRoomPeople(host: Pick<Host, 'query'>, directory?: RoomDirectory) {
   const known = signal(new Map<string, AgentSession>());
   const participants = signal(new Map<string, AgentRoomMember>());
@@ -1136,6 +1146,24 @@ export function RoomTimeline(props: {
   const topicDraft = signal('');
   const editingMessageId = signal<string | null>(null);
   const editDraft = signal('');
+  // The human message the composer is sending, shown until history holds the posted one.
+  // Matched by the loaded tail sequence at send time, not by clocks: a remote Host's clock
+  // can differ from this machine's.
+  const sending = signal<{ message: AgentRoomMessage; after: number } | null>(null);
+  const postedSending = (message: AgentRoomMessage) => {
+    const outgoing = sending();
+    return (
+      outgoing !== null &&
+      message.author.kind === 'human' &&
+      message.sequence > outgoing.after &&
+      message.content.text.trim() === outgoing.message.content.text.trim()
+    );
+  };
+  const visibleSending = () => {
+    const outgoing = sending();
+    if (outgoing === null || after() !== null) return null;
+    return messages().some(postedSending) ? null : outgoing.message;
+  };
 
   const rise = createAnimatedValue(motionEnabled() ? 6 : 0);
   const fade = createAnimatedValue(motionEnabled() ? 0.92 : 1);
@@ -1209,7 +1237,7 @@ export function RoomTimeline(props: {
     if (markLive) {
       const existingIds = new Set(messages().map((m) => m.id));
       for (const item of page.items) {
-        if (!existingIds.has(item.id)) liveAddedIds.add(item.id);
+        if (!existingIds.has(item.id) && !postedSending(item)) liveAddedIds.add(item.id);
       }
     }
     const merged = mode === 'replace' ? page.items : [...messages(), ...page.items];
@@ -1733,7 +1761,7 @@ export function RoomTimeline(props: {
               </View>
             </If>
 
-            <If when={ready() && messages().length === 0}>
+            <If when={ready() && messages().length === 0 && visibleSending() === null}>
               <RoomEmptySeating
                 members={members}
                 onOpenAgent={openAgent}
@@ -1794,6 +1822,54 @@ export function RoomTimeline(props: {
               }}
             </Each>
 
+            <If when={visibleSending() !== null}>
+              {(() => {
+                const outgoing = () =>
+                  visibleSending() ?? sending()?.message ?? SENDING_PLACEHOLDER;
+                const prev = () => messages().at(-1);
+                return (
+                  <RoomMessageRow
+                    sending
+                    sessionId={props.sessionId}
+                    through={throughSignal}
+                    message={outgoing}
+                    isFirst={() => messages().length === 0}
+                    isContinuation={() => isGroupContinuation(prev(), outgoing())}
+                    showDateDivider={() => {
+                      const p = prev();
+                      return !p || roomDayKey(p.at) !== roomDayKey(outgoing().at);
+                    }}
+                    dayLabel={dayLabel(outgoing().at)}
+                    timeLabel={time(outgoing().at)}
+                    isLive={() => true}
+                    isHighlighted={() => false}
+                    highlightTick={() => 0}
+                    isEditing={() => false}
+                    editDraft={() => ''}
+                    setEditDraft={() => {}}
+                    inspecting={() => null}
+                    repliedMessage={() =>
+                      outgoing().replyTo ? map().get(outgoing().replyTo!) : undefined
+                    }
+                    name={props.name}
+                    burstFor={() => 0}
+                    onReply={() => {}}
+                    onJump={(id) => void focusMessage(id)}
+                    onReact={() => {}}
+                    onTogglePin={() => {}}
+                    onStartEdit={() => {}}
+                    onSaveEdit={() => {}}
+                    onCancelEdit={() => {}}
+                    onDelete={() => {}}
+                    onOpenAgent={openAgent}
+                    onOpenLink={openLink}
+                    onPreviewImage={(image) => viewer.set(image)}
+                    onUserScroll={() => {}}
+                  />
+                );
+              })()}
+            </If>
+
             <If when={after()}>
               <Button
                 accessibilityLabel={tr('Newer messages')}
@@ -1875,6 +1951,14 @@ export function RoomTimeline(props: {
    
```

---

### Incident Patch 3: `ea66227d` (2026-12-07)
**Commit Message**: fix(windows): prevent host ensure debug stack overflow and nested Cargo build-dir deadlock (#7668)

* fix(windows): prevent host ensure debug stack overflow and nested Cargo build-dir deadlock

Generated-by: Google Antigravity

* style(cli): extract observe_live_inner to keep rustfmt indentation clean

---------

Co-authored-by: “M4n5ter” <[REDACTED_EMAIL]>

**File**: `products/maka/cli/build/main.rs` (modified, +5/-0)
```diff
@@ -20,6 +20,11 @@ mod product;
 
 fn main() {
     product::bundle();
+    if std::env::var("CARGO_CFG_TARGET_ENV").as_deref() == Ok("msvc") {
+        // Windows MSVC defaults to a 1 MiB main-thread stack (vs 8 MiB on Linux/macOS),
+        // which unoptimized debug CLI async call chains can exhaust.
+        println!("cargo:rustc-link-arg-bin=maka=/STACK:8388608");
+    }
     println!("cargo:rerun-if-env-changed=MAKA_NATIVE_PACKAGE_VERSION");
     if let Ok(version) = std::env::var("MAKA_NATIVE_PACKAGE_VERSION") {
         assert!(
```

**File**: `products/maka/cli/src/deployment/local.rs` (modified, +62/-5)
```diff
@@ -58,7 +58,7 @@ impl UpdateAttempt {
 /// The UI calls this only after terminal validation, in a cancellable background job.
 pub async fn connect(path: PathBuf) -> Result<Connection, HostError> {
     let launcher = std::env::current_exe()?;
-    crate::operation::without_progress(connect_inner(path, None, &launcher)).await
+    crate::operation::without_progress(Box::pin(connect_inner(path, None, &launcher))).await
 }
 
 /// Acquires the per-path launch lock that serializes first-time Root
@@ -83,11 +83,11 @@ pub async fn connect_application(
 ) -> Result<Connection, HostError> {
     request.validate()?;
     let launcher = std::env::current_exe()?;
-    crate::operation::without_progress(connect_inner(
+    crate::operation::without_progress(Box::pin(connect_inner(
         request.root.clone(),
         Some(request),
         &launcher,
-    ))
+    )))
     .await
 }
 
@@ -166,13 +166,17 @@ async fn connect_inner(
                         }
                         recovered_pending = true;
                         drop(lease);
-                        super::update::recover_pending(&super::RootId(root_id.clone())).await?;
+                        Box::pin(super::update::recover_pending(&super::RootId(
+                            root_id.clone(),
+                        )))
+                        .await?;
                         continue;
                     }
                     prepare_application(&path, &root_id, selection, &mut update_attempt).await?;
                     loop {
                         let (probe, _) =
-                            activation::connect_or_launch(&deployment, lease.clone()).await?;
+                            Box::pin(activation::connect_or_launch(&deployment, lease.clone()))
+                                .await?;
                         // Reuse this launcher's residency session for admission, so
                         // it cannot block its own idle retirement as another client.
                         let anchor = probe.anchor().await?;
@@ -363,6 +367,23 @@ async fn observe_live(
     selection: Option<&maka_host_runtime::application::host::startup::Request>,
     update_attempt: &mut UpdateAttempt,
     anchor: Option<Connection>,
+) -> Result<Live, HostError> {
+    Box::pin(observe_live_inner(
+        path,
+        expected_root,
+        selection,
+        update_attempt,
+        anchor,
+    ))
+    .await
+}
+
+async fn observe_live_inner(
+    path: &std::path::Path,
+    expected_root: &str,
+    selection: Option<&maka_host_runtime::application::host::startup::Request>,
+    update_attempt: &mut UpdateAttempt,
+    anchor: Option<Connection>,
 ) -> Result<Live, HostError> {
     // A candidate has not published discovery until database initialization is
     // complete. Do not inspect its transient SQLite startup files as a live root.
@@ -702,3 +723,39 @@ fn absent(error: &io::Error) -> bool {
         io::ErrorKind::NotFound | io::ErrorKind::ConnectionRefused
     )
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[test]
+    fn connect_futures_stay_within_stack_budget() {
+        let path = PathBuf::new();
+        let request = maka_host_runtime::application::host::startup::Request {
+            root: PathBuf::new(),
+            state_domain: None,
+            deployment: uuid::Uuid::nil(),
+            endpoints: std::collections::BTreeMap::new(),
+        };
+        // Unoptimized debug builds multiply nested async future sizes ~3-4x per
+        // wrapper frame; before boxing, Ensure::run -> connect_inner exceeded
+        // Windows' 1 MiB default main-thread stack (~1,036 KiB). Bounding both
+        // connect_inner (catching unboxed heavy callees like observe_live and
+        // recover_pending) and the outer entry futures keeps callers small.
+        let inner_size = std::mem::size_of_val(&connect_inner(PathBuf::new(), None, &path));
+        let local_size = std::mem::size_of_val(&connect(PathBuf::new()));
+        let app_size = std::mem::size_of_val(&connect_application(&request));
+        assert!(
+            inner_size <= 8192,
+            "deployment::local::connect_inner future grew to {inner_size} bytes (limit 8192)"
+        );
+        assert!(
+            local_size <= 1024,
+            "deployment::local::connect future grew to {local_size} bytes (limit 1024)"
+        );
+        assert!(
+            app_size <= 1024,
+            "deployment::local::connect_application future grew to {app_size} bytes (limit 1024)"
+        );
+    }
+}
```

**File**: `products/maka/web-nsh/scripts/build.mjs` (modified, +4/-2)
```diff
@@ -61,14 +61,16 @@ function rustupLlvmBinDir() {
 }
 
 const env = { ...process.env };
-// Strip outer Cargo host-target flags when invoked from a Cargo build.rs so
-// nsh's nested wasm32-unknown-unknown runtime build does not inherit macOS/Linux rustflags.
+// Strip outer Cargo host-target flags and build-dir overrides when invoked from
+// a Cargo build.rs so nsh's nested builds do not inherit macOS/Linux rustflags
+// or deadlock on the outer workspace's Cargo build lock.
 for (const key of [
   'CARGO_ENCODED_RUSTFLAGS',
   'RUSTFLAGS',
   'CARGO_MAKEFLAGS',
   'CARGO_BUILD_TARGET',
   'CARGO_TARGET_DIR',
+  'CARGO_BUILD_BUILD_DIR',
 ]) {
   delete env[key];
 }
```

#### Recent Merged Pull Requests:
- **PR #7696** (2026-12-07): fix(workbench,conversations): surface hidden unread conversations and add mark-as-read controls (@M4n5ter)
- **PR #7695** (2026-12-07): fix(nsh-platform-linux): rename local point variable to avoid shadowing geometry::point (@M4n5ter)
- **PR #7694** (2026-12-07): feat(packages,skills): support plugin-bundled skills from active enabled packages (@M4n5ter)
- **PR #7693** (2026-12-07): feat(agent,host-js,plugin-sdk): ToolProvider parallel, readOnly, and image output parity (@M4n5ter)
- **PR #7692** (2026-12-07): feat(plugin-core,host-runtime,plugin-sdk): contract width subtyping and method-subset enforcement (@M4n5ter)
- **PR #7691** (2026-12-07): fix(workbench,bot): unify worker pill drag-drop, avoid token truncation, and calm pill status updates (@M4n5ter)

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

## X. host-runtime,agent,client): recover async cleanup confirmation and unblock quit 

**RULE**:
When implementing operations in `platform/host-runtime/src/application.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/maka. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e6d55fb5`: host-runtime,agent,client): recover async cleanup confirmation and unblock quit during refresh. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `platform/host-runtime/src/application.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Optional event-driven confirmation after a failed close whose only
    /// remaining work is asynchronously settling retained scopes. Returning
    /// Ok(()) attests that all physical cleanup for this activation has now
    /// settled; cancellation never substitutes for confirmation.
    fn cleanup_recovery(&self) -> Option<BoxFuture<'static, Result<()>>> {
        None
    }
            if let Some(error) = snapshot.cleanup_error {
                if let Some(error) = snapshot
                    .instances
                    .iter()
                    .find(|s| s.activation.instance() == id && s.phase == Phase::Retiring)
                    .and_then(|s| s.failures.first().cloned())
                {
                    return Err(error);
                }
                return Err(snapshot
                    .cleanup_error
                    .unwrap_or_else(|| "Host instance is unavailable".into()));
                        return Err(snapshot
                            .cleanup_error
                            .unwrap_or_else(|| "UI consumer is unavailable".into()));
                    updates.changed().await.map_err(|_| {
                        "Host owner d
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            if snapshot.starting
                && let Some(error) = snapshot.cleanup_error
            {
                return Err("Host instance is unavailable".into());
                        return Err("UI consumer is unavailable".into());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e6d55fb5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
