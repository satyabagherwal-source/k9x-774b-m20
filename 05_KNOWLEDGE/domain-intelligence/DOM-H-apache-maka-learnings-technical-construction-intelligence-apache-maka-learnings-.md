# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: apache-maka-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T04:59:04.832Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T04:59:04.832Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), B (Product Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-maka-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-maka-learnings.md`  
> **Source**: github ([https://github.com/apache/maka](https://github.com/apache/maka))  
> **Source Version**: `f83734d5`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T04:58:44.461Z  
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
> **Harvest Timestamp**: 2026-12-21T04:58:44.273Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `apache/maka`
- **Description**: Apache Maka (Incubating) is a high-performance agent workspace that keeps a complete record of everything it did.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 6097 stars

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

//! Finite metadata/privacy roles. None initializes the parent's native runtime.

pub(super) const ENTRY: &str = "__maka-cua-desktop";
const PROTOCOL: u32 = 5;
use maka_agent_facts::{interaction::SystemPermissionGrant, tools::ToolError};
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
        };
        arguments.into_iter().map(OsString::from).collect()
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
    });
    let response = Reply {
        protocol: PROTOCOL,
        result,
    };
    let output = std::io::stdout();
    let mut output = output.lock();
    let written = serde_json::to_writer(&mut output, &response)
        .map_err(io::Error::other)
        .and_then(|_| output.flush());
    Some(match written {
        Ok(()) => ExitCode::SUCCESS,
        Err(error) => {
            eprintln!("Maka finite macOS worker: {error}");
            ExitCode::FAILURE
        }
    })
}

fn watch_request_owner() -> Result<(), String> {
    std::thread::Builder::new()
        .name("maka-permission-owner".into())
        .spawn(|| {
            // No commands are accepted. EOF, I/O failure or unexpected data all
            // end this child, even when its main thread is inside an OS modal.
            let _ = std::io::stdin().lock().read(&mut [0]);
            // SAFETY: this single-purpose child owns no parent resources. Avoid
            // exit handlers that could wait on the blocked native main thread.
            unsafe { libc::_exit(1) }
        })
        .map(|_| ())
        .map_err(|error| format!("Cannot watch system permission request owner: {error}"))
}

#[cfg(test)]
mod tests {
    use super::*;
    #[test]
    fn system_permission_owner_eof_exits_owned_child() {
        use std::io::BufRead;
        const CHILD: &str = "MAKA_TEST_SYSTEM_P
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

### Core Architecture Module: `platform/host-runtime/src/application/host/lifecycle.rs`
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

//! Process residency observes physical connections; only Application decides work is idle.
use super::{Host, LifecycleMode, Result};
use maka_plugin_core::runtime::Phase;
use std::{sync::Arc, time::Duration};
use tokio::time::Instant;

pub(super) struct Residency {
    pub connections: usize,
    pub paused: bool,
    pub admitted: bool,
    pub last_activity: Instant,
}
impl Default for Residency {
    fn default() -> Self {
        Self {
            connections: 0,
            paused: false,
            admitted: false,
            last_activity: Instant::now(),
        }
    }
}
/// Physical channels are counted under the expiry decision's lock. Even a
/// complete probe between two observations restarts its idle grace.
pub(super) struct Connection {
    pub host: Arc<Host>,
}
impl Drop for Connection {
    fn drop(&mut self) {
        let mut residency = self.host.residency.lock().unwrap();
        residency.last_activity = Instant::now();
        residency.connections -= 1;
    }
}
impl Host {
    /// Non-destructive check for whether the Host has no active background
    /// tasks or invocations in flight, without disconnecting desktop clients.
    pub async fn is_idle(&self, allow_observations: bool) -> Result<bool> {
        if self.stop.is_cancelled() {
            return Ok(false);
        }
        let _gate = self.access_gate.lock().await;
        if self.stop.is_cancelled() {
            return Ok(false);
        }
        self.application.is_idle(allow_observations).await
    }
    pub async fn retire(
        &self,
        interrupt: bool,
        allow_idle_connections: bool,
        refuse_active_sessions: bool,
    ) -> Result<bool> {
        self.retire_with_options(
            interrupt,
            allow_idle_connections,
            refuse_active_sessions,
            false,
        )
        .await
    }
    pub async fn retire_with_options(
        &self,
        interrupt: bool,
        allow_idle_connections: bool,
        refuse_active_sessions: bool,
        allow_observations: bool,
    ) -> Result<bool> {
        if !interrupt {
            let mut updates = self.application.client().updates;
            loop {
                let pending = {
                    let snapshot = updates.borrow_and_update();
                    snapshot.startup_error.is_some()
                        && !snapshot.initialization_failures.is_empty()
                        && !snapshot.closing
                        && snapshot.cleanup_error.is_none()
                        && snapshot
                            .instances
                            .iter()
                            .all(|instance| instance.calls == 0)
                        && (snapshot.starting
                            || snapshot.instances.iter().any(|instance| {
                                instance.phase == Phase::Retiring
                                    && snapshot
                                        .initialization_failures
                                        .contains(instance.activation.instance())
                            }))
                };
                if !pending {
                    break;
                }
                // Failed readiness can precede its original cleanup. Keep admission
                // open while that owner settles, then recheck every atomic idle guard.
                tokio::select! {
                    result = updates.changed() => if result.is_err() { break; },
                    () = self.stop.cancelled() => break,
                }
            }
        }
        let _gate = self.access_gate.lock().await;
        if (refuse_active_sessions || (!interrupt && !allow_idle_connections))
            && !self.sessions.lock().unwrap().is_empty()
        {
            return Ok(false);
        }
        if interrupt {
            self.residency.lock().unwrap().paused = true;
            self.cancel_stop();
            return Ok(true);
        }
        // Never cancel accepted execution just to manufacture an idle result.
        let result = self
            .application
            .shutdown_if_idle_with_options(allow_observations)
            .await;
        if matches!(result, Ok(true)) || self.application.client().snapshot().closing {
            self.cancel_stop();
        }
        result
    }
    pub async fn abandon_unaccepted_startup(&self) {
        if self.options.lifecycle_mode != LifecycleMode::Ephemeral {
            return;
        }
        let _gate = self.access_gate.lock().await;
        let mut residency = self.residency.lock().unwrap();
        if !residency.admitted {
            residency.paused = true;
            self.cancel_stop();
        }
    }
    /// Success has already atomically fenced native producers and completed
    /// Application cleanup. Connections or request counts alone never authorize exit.
    pub async fn wait_until_idle(
        &self,
        initial_timeout: Duration,
        idle_grace: Duration,
    ) -> Result<()> {
        let initial = Instant::now() + initial_timeout;
        loop {
            tokio::select! {
                () = self.stop.cancelled() => return Ok(()),
                () = tokio::time::sleep(Duration::from_millis(100)) => {},
            }
            let _gate = self.access_gate.lock().await;
            {
                let mut residency = self.residency.lock().unwrap();
                if residency.connections != 0
                    || Instant::now().duration_since(residency.last_activity) < idle_grace
                    || (!residency.admitted && Instant::now() < initial)
                {
                    continue;
                }
                // Close listener admission while the real owner tries its idle fence.
                residency.paused = true;
            }
            match self.application.shutdown_if_idle().await {
                Ok(true) => {
                    self.cancel_stop();
                    return Ok(());
                }
                Ok(false) => {
                    let mut residency = self.residency.lock().unwrap();
                    residency.paused = false;
                    residency.last_activity = Instant::now();
                }
                Err(error) => {
                    self.cancel_stop();
                    return Err(error);
                }
            }
        }
    }
}

```

### Core Architecture Module: `platform/host-runtime/src/http/worker.rs`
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

use super::{Head, message};
use tokio::sync::{mpsc, oneshot};

pub(super) async fn run(
    request: reqwest::RequestBuilder,
    head: oneshot::Sender<Result<Head, String>>,
    send: mpsc::Sender<Vec<u8>>,
) -> Result<serde_json::Value, String> {
    let mut response = match request.send().await {
        Ok(response) => response,
        Err(error) => {
            let error = message(error.without_url());
            let _ = head.send(Err(error.clone()));
            return Err(error);
        }
    };
    let headers = response
        .headers()
        .iter()
        .map(|(name, value)| (name.as_str().to_owned(), value.as_bytes().to_vec()))
        .collect::<Vec<_>>();
    let status = response.status().as_u16();
    if head
        .send(Ok(Head {
            status: response.status().as_u16(),
            url: response.url().to_string(),
            headers,
        }))
        .is_err()
    {
        return Err("HTTP response receiver closed".into());
    }
    let mut received_bytes = 0_u64;
    loop {
        match response.chunk().await {
            Ok(Some(bytes)) => {
                received_bytes += bytes.len() as u64;
                for chunk in bytes.chunks(16 * 1024) {
                    if send.send(chunk.to_vec()).await.is_err() {
                        return Err("HTTP response reader closed before EOF".into());
                    }
                }
            }
            Ok(None) => {
                return Ok(serde_json::json!({"status": status, "receivedBytes": received_bytes}));
            }
            Err(error) => return Err(message(error.without_url())),
        }
    }
}

```

### Core Architecture Module: `platform/host-runtime/src/shell/worker.rs`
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

mod control;
use super::{
    Result, ShellError, Update,
    control::{Control, ControlError},
    handle::StopState,
    output::Output,
    terminal::Terminal,
};
use futures_util::FutureExt;
use maka_event_log::root_store::SessionStore;
use maka_plugin_core::shell_run::ShellOutcome;
use maka_plugin_core::shell_run::ShellOutput;
use maka_plugin_core::shell_run::ShellPatch;
use maka_plugin_core::shell_run::ShellState;
use maka_plugin_core::shell_run::{ShellObservation, ShellRun};
use maka_plugin_core::terminal::TerminalSize;
use maka_process::pty::{self, PtyChild, PtyCommand, PtyIo};
use std::{
    num::NonZeroI64,
    process::ExitStatus,
    sync::{Arc, Mutex},
    time::{Duration, SystemTime, UNIX_EPOCH},
};
use tokio::sync::{mpsc, watch};
use tokio_util::sync::CancellationToken;

pub(super) struct Worker {
    pub log: SessionStore,
    pub record: Arc<ShellRun>,
    pub commands: mpsc::Receiver<Control>,
    pub updates: watch::Sender<Update>,
    pub cancellation: CancellationToken,
    pub stop: Arc<Mutex<StopState>>,
    pub host_drain: CancellationToken,
    pub persistence_failed: bool,
    pub output: Output,
}
impl Worker {
    pub async fn run(mut self, command: PtyCommand, size: TerminalSize) -> Result<()> {
        let mut terminal = Terminal::new(size, self.output.clone());
        let result = self.run_terminal(command, size, &mut terminal).await;
        terminal.close();
        result
    }

    async fn run_terminal(
        &mut self,
        command: PtyCommand,
        size: TerminalSize,
        terminal: &mut Terminal,
    ) -> Result<()> {
        let mut initial = (*self.record).clone();
        initial.output = ShellOutput::Pty {
            screen: terminal.display(),
        };
        if self.cancellation.is_cancelled() {
            return Err(ShellError::CancelledBeforeAdmission);
        }
        // T1: neither a native handle nor a process exists before this settles.
        self.record = match self.log.create_shell_run(initial).await {
            Ok(record) => Arc::new(record),
            Err(error) => {
                if matches!(
                    error,
                    maka_event_log::StoreError::CommitUnknown(_)
                        | maka_event_log::StoreError::OperationUnknown
                ) {
                    self.host_drain.cancel();
                }
                return Err(error.into());
            }
        };
        #[cfg(windows)]
        let command = command.with_startup_cancellation(self.cancellation.clone());
        let spawned = if self.cancellation.is_cancelled() {
            Err(maka_agent_facts::tools::ToolError::Failed(
                "PTY launch cancelled before spawn".into(),
            ))
        } else {
            pty::spawn(command, size).await
        };
        let (mut child, io) = match spawned {
            Ok(handles) => handles,
            Err(error @ maka_agent_facts::tools::ToolError::CleanupUnconfirmed(_)) => {
                self.host_drain.cancel();
                return Err(error.into());
            }
            Err(error) => {
                return self
                    .persist(terminal, Some(finished(failed(&error))?))
                    .await;
            }
        };
        let result = match self.persist(terminal, Some(ShellState::Running)).await {
            Ok(()) => self.active(terminal, &mut child, &io).await,
            Err(error) => Err(error),
        };
        self.commands.close();
        terminal.fail_writes("PTY is closing");
        // Pending commands have performed no effect; acknowledge that explicitly.
        while let Ok(control) = self.commands.try_recv() {
            let _ = control
                .reply
                .send(Err(ControlError::new("PTY is closing", 0)));
        }
        let mut outcome = result.unwrap_or_else(|error| failed(&error));
        let mut cleanup_failure = None;
        if !matches!(
            outcome,
            ShellOutcome::Completed | ShellOutcome::Exited { .. }
        ) {
            match child.terminate() {
                Ok(applied) => {
                    self.stop.lock().unwrap().signal_applied =
                        Some(matches!(outcome, ShellOutcome::Cancelled { .. }) && applied);
                }
                Err(error) => {
                    self.stop.lock().unwrap().signal_applied = None;
                    outcome = failed(&error);
                    self.host_drain.cancel();
                    cleanup_failure = Some(error);
                }
            }
        }
        // Root exit, console close and final output are distinct fences. Never
        // await ClosePseudoConsole without a concurrent consumer of its output.
        let exited = CancellationToken::new();
        let closing = async {
            let result = child.wait().await;
            exited.cancel();
            result?;
            child.close().await
        };
        let draining = super::terminal::drain(terminal, &io, &exited);
        let (closed, drained) = tokio::join!(closing, draining);
        if let Err(error) = closed {
            self.host_drain.cancel();
            cleanup_failure.get_or_insert(error);
        }
        if let Err(error) = drained {
            outcome = failed(&error);
        }
        drop(io);
        drop(child);
        terminal.fail_writes("PTY closed");
        self.settle(terminal, outcome, cleanup_failure).await
    }

    async fn settle(
        &mut self,
        terminal: &mut Terminal,
        outcome: ShellOutcome,
        cleanup_failure: Option<std::io::Error>,
    ) -> Result<()> {
        if let Some(error) = cleanup_failure {
            self.host_drain.cancel();
            // Neither a terminal process state nor released Rust handles prove
            // native cleanup. Keep T1 recoverable and propagate the exact class
            // through the original worker update and request resource ticket.
            return Err(
                maka_agent_facts::tools::ToolError::CleanupUnconfirmed(error.to_string()).into(),
            );
        }
        if self.persistence_failed {
            // A commit-unknown is not repaired by writing a guessed next state.
            return Err(ShellError::Rejected(
                "PTY persistence failed; durable outcome requires recovery",
            ));
        }
        // T2 and final screen become visible together, after native cleanup.
        self.persist(terminal, Some(finished(outcome)?)).await
    }

    async fn active(
        &mut self,
        terminal: &mut Terminal,
        child: &mut PtyChild,
        io: &PtyIo,
    ) -> Result<ShellOutcome> {
        let timeout_ms = self.record.timeout_ms;
        let timeout = async move {
            match timeout_ms {
                Some(ms) => tokio::time::sleep(Duration::from_millis(ms)).await,
                None => std::future::pending().await,
            }
        };
        tokio::pin!(timeout);
        let mut buffer = [0; 16 * 1024];
        let mut eof = false;
        loop {
            tokio::select! {
                _ = self.cancellation.cancelled() => return Ok(ShellOutcome::Cancelled { message: None }),
                _ = &mut timeout => return Ok(ShellOutcome::TimedOut { message: None }),
                status = child.wait() => return Ok(exit_outcome(status?)),
                read = io.read(&mut buffer), if !eof => {
                    let mut count = read?;
                    eof = count == 0;
                    // Coalesce only ready bytes, within the existing 16 KiB cut.
                    // Both native readers are cancellation-safe; never wait here
                    // for a fuller batch or delay a pending input/stop for one.
                    let mut failure = None;
                    while !eof && count < buffer.len() {
                        match io.read(&mut buffer[count..]).now_or_never() {
                            Some(Ok(0)) => eof = true,
                            Some(Ok(read)) => count += read,
                            Some(Err(error)) => { failure = Some(error); break; }
                            None => break,
                        }
                    }
                    // Complete the parser cut before persisting or handling controls.
                    terminal.output(&buffer[..count], eof)?;
                    self.publish(terminal);
                    if let Some(error) = failure { return Err(error.into()); }
                }
                written = async { io.write(terminal.writes.front().unwrap().remaining()).await }, if !terminal.writes.is_empty() => {
                    let count = written?;
                    if count == 0 { return Err(std::io::Error::from(std::io::ErrorKind::WriteZero).into()); }
                    if terminal.writes.front_mut().unwrap().advance(count) {
                        terminal.writes.pop_front().unwrap().finish(self.current_cut());
                    }
                }
                command = self.commands.recv(), if terminal.writes.is_empty() => {
                    match command {
                        Some(control) => self.control(terminal, child, control).aw
```

### Core Architecture Module: `platform/host-runtime/src/shell/worker/control.rs`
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

use super::Worker;
use crate::shell::{
    Result,
    control::{Control, ControlError, Input},
    terminal::{PendingWrite, Terminal},
};
use maka_plugin_core::shell_run::ShellObservation;
use maka_plugin_core::terminal::input::encode_actions_with_paste;
use maka_plugin_core::terminal::input::encode_controller_actions;
use maka_process::pty::PtyChild;
use std::sync::Arc;

impl Worker {
    pub(super) async fn control(
        &mut self,
        terminal: &mut Terminal,
        child: &mut PtyChild,
        control: Control,
    ) -> Result<()> {
        if control.cancellation.is_cancelled() {
            let _ = control.reply.send(Err(ControlError::rejected(
                "PTY control cancelled before effect",
            )));
            return Ok(());
        }
        let interactive = matches!(&control.input, Input::Interactive(_));
        let bytes = match control.input {
            Input::Raw(bytes) => bytes,
            Input::Actions(actions) | Input::Interactive(actions) => {
                let encode = if interactive {
                    encode_controller_actions
                } else {
                    encode_actions_with_paste
                };
                match encode(
                    &actions,
                    terminal.preview.input,
                    control.size.unwrap_or(terminal.preview.size),
                    terminal.bracketed_paste(),
                ) {
                    Ok(bytes) => bytes,
                    Err(error) => {
                        let _ = control.reply.send(Err(ControlError::rejected(error)));
                        return Ok(());
                    }
                }
            }
        };
        let mut resized = false;
        let mut resize_changed = false;
        if let Some(size) = control.size {
            let result = async {
                if size != terminal.preview.size {
                    // This sole worker owns publication: preflight the bounded
                    // event counter before accepting an irreversible OS resize.
                    self.output.check_resize(size)?;
                    child.resize(size).await?;
                    resized = true;
                    resize_changed = true;
                    self.output.resize(size)?;
                    terminal.resize(size)?;
                } else {
                    resized = true;
                }
                if resize_changed {
                    self.persist(terminal, None).await?;
                }
                Ok(())
            }
            .await;
            if let Err(error) = result {
                let _ = control.reply.send(Err(
                    ControlError::new(&error, 0).after_resize(resized, resize_changed)
                ));
                return Err(error);
            }
        }
        if bytes.is_empty() {
            let _ = control.reply.send(Ok(crate::shell::WriteReceipt {
                accepted_bytes: 0,
                resized,
                resize_changed,
                record: self.current_cut(),
            }));
        } else {
            terminal.writes.push_back(PendingWrite::new(
                bytes,
                Some(control.reply),
                resized,
                resize_changed,
            ));
        }
        Ok(())
    }

    pub(super) fn current_cut(&self) -> Arc<ShellObservation> {
        // This sole worker publishes each parser cut before servicing input.
        // Cloning the published Arc does not create another snapshot authority.
        self.updates
            .borrow()
            .as_ref()
            .expect("running worker published a cut")
            .as_ref()
            .expect("running worker has no terminal error")
            .clone()
    }
}

```

### Core Architecture Module: `platform/js-runtime/src/plugin/engine.rs`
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
use super::{Health, Limits, Result, failed, rejected};
use deno_core::{JsRuntime, RuntimeOptions, v8};
use futures_util::future::LocalBoxFuture;
use serde_json::Value;
use std::sync::Arc;

pub(super) struct Module(pub v8::Global<v8::Object>);
pub(super) struct Callbacks {
    receiver: v8::Global<v8::Object>,
    functions: std::collections::BTreeMap<String, v8::Global<v8::Function>>,
}
pub(super) type Call = LocalBoxFuture<'static, Result<v8::Global<v8::Value>>>;

fn runtime_base(health: &Arc<Health>, limits: &Limits, realm: super::Realm) -> Result<JsRuntime> {
    let mut extensions = vec![
        deno_webidl::deno_webidl::init(),
        deno_web::deno_web::init(
            Arc::new(deno_web::BlobStore::default()),
            None,
            false,
            Default::default(),
        ),
    ];
    crate::embedded::embed(&mut extensions).map_err(failed)?;
    if realm == super::Realm::Scoped {
        extensions.push(super::request::maka_requests::init());
    }
    let mut runtime = JsRuntime::try_new(RuntimeOptions {
        extensions,
        create_params: Some(crate::bounded_create_params(limits.heap_bytes)),
        ..Default::default()
    })
    .map_err(failed)?;
    crate::disable_resizable_array_buffers(&mut runtime).map_err(failed)?;
    let _ = health
        .isolate
        .set(runtime.v8_isolate().thread_safe_handle());
    let watch = health.clone();
    runtime.add_near_heap_limit_callback(move |current, _| {
        watch.fail(failed("heap budget exceeded"));
        current.saturating_add(16 * 1024 * 1024)
    });
    runtime
        .execute_script(
            "maka-plugin-globals",
            r#"const { DOMException } = Deno.core.loadExtScript('ext:deno_web/01_dom_exception.js');
            Deno.core.registerErrorBuilder('DOMExceptionInvalidCharacterError',
                message => new DOMException(message, 'InvalidCharacterError'));
            for (const [path, names] of [
                ['ext:deno_web/08_text_encoding.js', ['TextEncoder', 'TextDecoder']],
                ['ext:deno_web/05_base64.js', ['atob', 'btoa']],
                ['ext:deno_web/00_url.js', ['URL', 'URLSearchParams']],
            ]) {
                const exports = Deno.core.loadExtScript(path);
                for (const name of names) Object.defineProperty(globalThis, name, {
                    value: exports[name], configurable: true, writable: true,
                });
            }
            for (const name of ['Atomics', 'SharedArrayBuffer']) {
                delete globalThis[name];
            }"#,
        )
        .map_err(failed)?;
    Ok(runtime)
}

pub(super) fn pure_runtime(health: &Arc<Health>, limits: &Limits) -> Result<JsRuntime> {
    let mut runtime = runtime_base(health, limits, super::Realm::Pure)?;
    runtime
        .execute_script(
            "maka-pure-globals",
            "delete globalThis.Deno; delete globalThis.__bootstrap; delete globalThis.console; delete globalThis.WebAssembly;",
        )
        .map_err(failed)?;
    Ok(runtime)
}

pub(super) fn scoped_runtime(health: &Arc<Health>, limits: &Limits) -> Result<JsRuntime> {
    let mut runtime = runtime_base(health, limits, super::Realm::Scoped)?;
    super::request::initialize(&mut runtime, health.stopped.clone())?;
    runtime
        .execute_script(
            "maka-scoped-globals",
            "delete globalThis.Deno; delete globalThis.__bootstrap;",
        )
        .map_err(failed)?;
    Ok(runtime)
}

pub(super) fn load(runtime: &mut JsRuntime, name: &str, source: &str) -> Result<Module> {
    deno_core::scope!(scope, runtime);
    v8::tc_scope!(scope, scope);
    let resource =
        v8::String::new(scope, name).ok_or_else(|| failed("module name allocation failed"))?;
    let origin = v8::ScriptOrigin::new(
        scope,
        resource.into(),
        0,
        0,
        false,
        0,
        None,
        false,
        false,
        true,
        None,
    );
    let text =
        v8::String::new(scope, source).ok_or_else(|| failed("module source allocation failed"))?;
    let mut source = v8::script_compiler::Source::new(text, Some(&origin));
    let Some(module) = v8::script_compiler::compile_module(scope, &mut source) else {
        return Err(failed(
            scope
                .exception()
                .map(|value| value.to_rust_string_lossy(scope))
                .unwrap_or_else(|| "module compilation terminated".into()),
        ));
    };
    if module.get_module_requests().length() != 0 {
        return Err(failed(
            "plugin entrypoints must be prebuilt bundles without imports",
        ));
    }
    if module.instantiate_module(scope, no_imports) != Some(true) {
        return Err(failed(
            scope
                .exception()
                .map(|value| value.to_rust_string_lossy(scope))
                .unwrap_or_else(|| "module instantiation failed".into()),
        ));
    }
    if module.is_graph_async() {
        return Err(failed(
            "top-level await is unsupported; initialize asynchronously in activation",
        ));
    }
    let Some(result) = module.evaluate(scope) else {
        return Err(failed(
            scope
                .exception()
                .map(|value| value.to_rust_string_lossy(scope))
                .unwrap_or_else(|| "module evaluation terminated".into()),
        ));
    };
    let promise = v8::Local::<v8::Promise>::try_from(result).map_err(failed)?;
    promise.mark_as_handled();
    if promise.state() == v8::PromiseState::Rejected {
        return Err(failed(promise.result(scope).to_rust_string_lossy(scope)));
    }
    let namespace =
        v8::Local::<v8::Object>::try_from(module.get_module_namespace()).map_err(failed)?;
    Ok(Module(v8::Global::new(scope, namespace)))
}

fn no_imports<'s>(
    _: v8::Local<'s, v8::Context>,
    _: v8::Local<'s, v8::String>,
    _: v8::Local<'s, v8::FixedArray>,
    _: v8::Local<'s, v8::Module>,
) -> Option<v8::Local<'s, v8::Module>> {
    None
}

pub(super) fn call(
    runtime: &mut JsRuntime,
    module: &Module,
    path: &[String],
    args: &[Value],
    context: Option<&Arc<super::request::Owner>>,
    optional: bool,
) -> Result<Option<Call>> {
    let Some(value) = invoke(runtime, module, path, args, context, optional)? else {
        return Ok(None);
    };
    let resolving = runtime.resolve(value);
    Ok(Some(Box::pin(
        async move { resolving.await.map_err(rejected) },
    )))
}

fn invoke(
    runtime: &mut JsRuntime,
    module: &Module,
    path: &[String],
    args: &[Value],
    context: Option<&Arc<super::request::Owner>>,
    optional: bool,
) -> Result<Option<v8::Global<v8::Value>>> {
    let factory = context.map(|_| {
        runtime
            .op_state()
            .borrow()
            .borrow::<super::request::Factory>()
            .0
            .clone()
    });
    let value = {
        deno_core::scope!(scope, runtime);
        v8::tc_scope!(scope, scope);
        let mut object = v8::Local::new(scope, &module.0);
        for part in &path[..path.len() - 1] {
            let key = v8::String::new(scope, part)
                .ok_or_else(|| failed("export name allocation failed"))?;
            let value = object
                .get(scope, key.into())
                .ok_or_else(|| failed("export lookup failed"))?;
            if optional && (value.is_undefined() || value.is_null()) {
                return Ok(None);
            }
            object = v8::Local::<v8::Object>::try_from(value).map_err(failed)?;
        }
        let key = v8::String::new(scope, path.last().unwrap())
            .ok_or_else(|| failed("export name allocation failed"))?;
        let function = object
            .get(scope, key.into())
            .ok_or_else(|| failed("export lookup failed"))?;
        if optional && (function.is_undefined() || function.is_null()) {
            return Ok(None);
        }
        let function = v8::Local::<v8::Function>::try_from(function)
            .map_err(|_| failed("export is not callable"))?;
        let mut args = args
            .iter()
            .map(|value| super::json::to_v8(scope, value).map_err(failed))
            .collect::<Result<Vec<_>>>()?;
        if let Some(context) = context {
            let native =
                deno_core::cppgc::make_cppgc_object(scope, super::request::Handle::new(context));
            let factory = v8::Local::new(scope, factory.as_ref().expect("scoped factory"));
            let undefined = v8::undefined(scope).into();
            let context = factory
                .call(scope, undefined, &[native.into()])
                .ok_or_else(|| failed("request context construction failed"))?;
            args.push(context);
        }
        let Some(value) = function.call(scope, object.into(), &args) else {
            return Err(if scope.has_terminated() {
                failed("plugin call terminated")
            } else if let Some(exception) = scope.exception() {
                rejected(exception.to_rust_string_lossy(scope))
            } else {
                failed("plugin call did not return")
            });
        };
        v8::Global::new(scope, va
```

### Core Architecture Module: `platform/js-runtime/src/plugin/worker.rs`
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
use super::{
    Captured, Command, Health, Limits, Module, PollClock, Result, State, Statistics,
    captured::Target, engine, failed,
};
use deno_core::v8;
use futures_util::{StreamExt, future::LocalBoxFuture, stream::FuturesUnordered};
use std::{
    collections::BTreeMap,
    future::poll_fn,
    sync::{Arc, atomic::Ordering},
    task::Poll,
};
use tokio::sync::{mpsc, oneshot, watch};

struct Loaded {
    code: engine::Module,
    calls: usize,
    closing: bool,
    callbacks: BTreeMap<u64, engine::Callbacks>,
}
struct Request {
    module: Module,
    reply: oneshot::Sender<Result<serde_json::Value>>,
    context: Option<Arc<super::request::Owner>>,
}
type Pending = FuturesUnordered<LocalBoxFuture<'static, (u64, Result<v8::Global<v8::Value>>)>>;

pub(super) async fn run(
    mut commands: mpsc::UnboundedReceiver<Command>,
    health: Arc<Health>,
    limits: Limits,
    realm: super::Realm,
) -> Result<()> {
    let mut states: BTreeMap<u64, watch::Sender<State>> = BTreeMap::new();
    let mut requests = BTreeMap::<u64, Request>::new();
    let result = async {
        // Trusted runtime setup precedes the user-script clock. Keep its errors
        // in this result so queued loads still receive the common cleanup below.
        let mut runtime = match realm {
            super::Realm::Pure => engine::pure_runtime(&health, &limits)?,
            super::Realm::Scoped => engine::scoped_runtime(&health, &limits)?,
        };
        health.initializing.store(false, Ordering::SeqCst);
        let serving = async {
            let mut modules = BTreeMap::<u64, Loaded>::new();
            let mut pending = Pending::new();
            let mut next_call = 0_u64;
            let mut next_callback = 0_u64;
            loop {
                enum Ready {
                    Command(Option<Command>),
                    Complete(u64, Result<v8::Global<v8::Value>>),
                }
                let ready = tokio::select! {
                    biased;
                    _ = health.stopped.cancelled() => return Err(health.error()),
                    value = poll_fn(|cx| {
                        if let Poll::Ready(Some((id, result))) = pending.poll_next_unpin(cx) { return Poll::Ready(Ok(Ready::Complete(id, result))); }
                        if let Poll::Ready(Err(error)) = runtime.poll_event_loop(cx, Default::default()) { return Poll::Ready(Err(failed(error))); }
                        if health.stopped.is_cancelled() || runtime.v8_isolate().is_execution_terminating() {
                            return Poll::Ready(Err(health.error()));
                        }
                        if let Poll::Ready(Some((id, result))) = pending.poll_next_unpin(cx) { return Poll::Ready(Ok(Ready::Complete(id, result))); }
                        commands.poll_recv(cx).map(|command| Ok(Ready::Command(command)))
                    }) => value?,
                };
                match ready {
                    Ready::Command(None) => return Ok(()),
                    Ready::Command(Some(command)) => match command {
                        Command::Load {
                            id,
                            name,
                            source,
                            state,
                        } => {
                            super::request::register_module(&mut runtime, id);
                            let prev_mod = super::request::set_current_module(&mut runtime, id);
                            let loaded = engine::load(&mut runtime, &name, &source);
                            super::request::set_current_module(&mut runtime, prev_mod);
                            match loaded {
                                Ok(code) => {
                                    modules.insert(
                                        id,
                                        Loaded {
                                            code,
                                            calls: 0,
                                            closing: false,
                                            callbacks: BTreeMap::new(),
                                        },
                                    );
                                    state.send_replace(State::Ready);
                                    states.insert(id, state);
                                }
                                Err(error) => {
                                    super::request::close_module(&mut runtime, id);
                                    state.send_replace(State::Closed(Some(error)));
                                }
                            }
                        }
                        Command::Call {
                            module,
                            target,
                            args,
                            context,
                            timeout,
                            cancel,
                            reply,
                        } => {
                            let Some(loaded) =
                                modules.get_mut(&module.0.id).filter(|loaded| !loaded.closing)
                            else {
                                drop(context);
                                let _ = reply.send(Err(failed("module is retired")));
                                continue;
                            };
                            let prev_mod =
                                super::request::set_current_module(&mut runtime, module.0.id);
                            let call = match target {
                                Target::Path { path, optional } => engine::call(
                                    &mut runtime,
                                    &loaded.code,
                                    &path,
                                    &args,
                                    context.as_ref(),
                                    optional,
                                ),
                                Target::Captured { callback, method } => loaded
                                    .callbacks
                                    .get(&callback)
                                    .ok_or_else(|| failed("callback registration released"))
                                    .and_then(|callbacks| {
                                        engine::call_bound(
                                            &mut runtime,
                                            callbacks,
                                            &method,
                                            &args,
                                            context.as_ref(),
                                        )
                                        .map(Some)
                                    }),
                            };
                            super::request::set_current_module(&mut runtime, prev_mod);
                            match call {
                                Ok(Some(call)) => {
                                    next_call = next_call
                                        .checked_add(1)
                                        .ok_or_else(|| failed("call identity exhausted"))?;
                                    let id = next_call;
                                    loaded.calls += 1;
                                    requests.insert(
                                        id,
                                        Request {
                                            module,
                                            reply,
                                            context,
                                        },
                                    );
                                    pending.push(Box::pin(async move {
                                        let outcome = match (timeout, cancel) {
                                            (Some(limit), Some(token)) => tokio::select! {
                                                biased;
                                                _ = token.cancelled() => {
                                                    Err(failed("plugin call cancelled"))
                                                }
                                                res = tokio::time::timeout(limit, call) => match res {
                                                    Ok(result) => result,
                                                    Err(_) => Err(failed("plugin call timed out")),
                                                },
                                            },
                                            (Some(limit), None) => {
                                                match tokio::time::timeout(limit, call).await {
                                                    Ok(result) => result,
                                                    Err(_) => Err(failed("plugin call timed out")),
                                                }
                                            }
                                            (None, Some(token)) => tokio::select! {
                                                biased;
                                                _ = token.cancelle
```

### Core Architecture Module: `platform/plugin-core/src/authorization.rs`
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

//! Frozen Host permission constraints, never a bearer capability.
use serde::{Deserialize, Serialize};

/// Frozen observation, not a capability. Only a Host-issued Scope can use it.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize)]
#[serde(
    tag = "kind",
    rename_all = "snake_case",
    rename_all_fields = "camelCase",
    deny_unknown_fields
)]
pub enum Boundary {
    Profile,
    Directory {
        path: String,
    },
    Session {
        boundary: SessionBoundary,
    },
    Workspace {
        workspace: maka_sandbox::workspace::WorkspaceProjection,
        origin: maka_sandbox::workspace::WorkspaceOrigin,
        sandbox_mode: maka_sandbox::Mode,
    },
}
/// Persisted constraints, not a bearer capability. Only an explicit Host grant
/// binds them to a live plugin instance; current boundaries are still checked.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
pub struct SessionBoundary {
    pub workspace_origin: maka_sandbox::workspace::WorkspaceOrigin,
    pub session_id: String,
    pub boundary_revision: u64,
    pub sandbox_mode: maka_sandbox::Mode,
    pub approval_policy: maka_sandbox::Approval,
    pub cwd: String,
}
impl SessionBoundary {
    pub fn validate(&self) -> Result<(), &'static str> {
        if self.session_id.is_empty()
            || self
                .session_id
                .chars()
                .any(|character| character.is_control() || character.is_whitespace())
        {
            return Err("invalid Session execution identity");
        }
        if self.boundary_revision >= (1 << 53) || self.cwd.is_empty() || self.cwd.contains('\0') {
            return Err("invalid Session execution boundary");
        }
        Ok(())
    }
}

```

### Core Architecture Module: `platform/plugin-core/src/composition.rs`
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

mod root;
pub use root::RootComposition;

use std::collections::{BTreeMap, BTreeSet};

use schemars::JsonSchema;
use serde::{Deserialize, Serialize};
use serde_json::Value;
use uuid::Uuid;

use crate::{
    Error,
    contract::Import,
    package::{PackageRef, PackageSelection},
};

/// Hierarchical, stable source keys. Display aliases never become data identities.
#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Serialize, Deserialize, JsonSchema)]
#[serde(transparent)]
pub struct InstanceId(pub Vec<Uuid>);

impl InstanceId {
    pub fn validate(&self) -> Result<(), Error> {
        if self.0.is_empty() || self.0.iter().any(Uuid::is_nil) {
            return Err(Error::Composition("invalid instance identity".into()));
        }
        Ok(())
    }
}

/// Durable deployment input. Plans are derived and never persisted as overrides.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, JsonSchema)]
#[serde(deny_unknown_fields)]
#[schemars(rename = "CompositionInput")]
pub struct Input {
    /// Optional immutable root composition. Its children remain deployment roots,
    /// so selecting a baseline does not prepend a namespace to instance identities.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub base: Option<RootComposition>,
    pub instances: BTreeMap<String, Node>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub ui: Option<UiTarget>,
}

#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, JsonSchema)]
#[serde(deny_unknown_fields)]
pub struct UiTarget {
    pub path: Vec<String>,
    pub id: String,
}

impl UiTarget {
    pub(crate) fn validate(&self) -> Result<(), Error> {
        validate_path(&self.path)?;
        crate::name(&self.id)
    }
}

#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, JsonSchema)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
#[schemars(rename = "CompositionNode")]
pub struct Node {
    pub key: Uuid,
    pub package: PackageSelection,
    pub use_package: PackageUse,
    #[serde(default)]
    pub configuration: Configuration,
    #[serde(default)]
    pub parameters: Configuration,
    #[serde(default)]
    pub bindings: BTreeMap<String, Vec<Target>>,
    #[serde(default)]
    pub disabled: bool,
    #[serde(default)]
    pub overrides: Vec<Override>,
}

#[derive(Clone, Debug, Default, PartialEq, Eq, Serialize, Deserialize, JsonSchema)]
#[serde(rename_all = "snake_case")]
pub enum PackageUse {
    #[default]
    Host,
    #[serde(rename = "hostEntry")]
    HostEntry(String),
    Ui,
    Composition,
}

impl PackageUse {
    pub fn host_entry(&self) -> Option<Option<&str>> {
        match self {
            Self::Host => Some(None),
            Self::HostEntry(name) => Some(Some(name.as_str())),
            Self::Ui | Self::Composition => None,
        }
    }
}

#[derive(Clone, Debug, Default, PartialEq, Serialize, Deserialize, JsonSchema)]
#[serde(deny_unknown_fields)]
pub struct Configuration {
    #[serde(default)]
    pub values: BTreeMap<String, Value>,
    /// Configuration field -> parameter name of the containing template.
    #[serde(default)]
    pub parameters: BTreeMap<String, String>,
}

impl Configuration {
    pub(crate) fn resolve(
        &self,
        parameters: &BTreeMap<String, Value>,
    ) -> Result<BTreeMap<String, Value>, Error> {
        let mut values = self.values.clone();
        for (field, parameter) in &self.parameters {
            if values.contains_key(field) {
                return Err(Error::Composition(format!(
                    "configuration field has two sources: {field}"
                )));
            }
            values.insert(
                field.clone(),
                parameters
                    .get(parameter)
                    .ok_or_else(|| {
                        Error::Composition(format!("missing template parameter: {parameter}"))
                    })?
                    .clone(),
            );
        }
        Ok(values)
    }
}

#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, JsonSchema)]
#[serde(deny_unknown_fields)]
pub struct Template {
    /// Default UI selection when this template is used at deployment scope.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub ui: Option<UiTarget>,
    #[serde(default)]
    pub parameters: BTreeMap<String, Parameter>,
    #[serde(default)]
    pub imports: BTreeMap<String, Import>,
    #[serde(default)]
    pub exports: BTreeMap<String, Target>,
    pub children: BTreeMap<String, Node>,
}

#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, JsonSchema)]
#[serde(deny_unknown_fields)]
pub struct Parameter {
    pub schema: crate::Schema,
    #[serde(
        default,
        skip_serializing_if = "Option::is_none",
        deserialize_with = "present"
    )]
    pub default: Option<Value>,
}

fn present<'de, D, T>(deserializer: D) -> Result<Option<T>, D::Error>
where
    D: serde::Deserializer<'de>,
    T: Deserialize<'de>,
{
    T::deserialize(deserializer).map(Some)
}

/// An override belongs to its containing structural instance. Missing paths fail;
/// removal/upgrade never guesses how to discard independent user intent.
#[derive(Clone, Debug, Default, PartialEq, Serialize, Deserialize, JsonSchema)]
#[serde(rename_all = "camelCase", deny_unknown_fields)]
pub struct Override {
    pub path: Vec<String>,
    /// A persistent deletion, distinct from disabling an instance.
    #[serde(default, skip_serializing_if = "std::ops::Not::not")]
    pub remove: bool,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub package: Option<PackageRef>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub use_package: Option<PackageUse>,
    #[serde(default)]
    pub parameters: BTreeMap<String, Value>,
    #[serde(default)]
    pub configuration: BTreeMap<String, Value>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub configuration_fields: Vec<ConfigurationField>,
    #[serde(default)]
    pub bindings: BTreeMap<String, Vec<Target>>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub disabled: Option<bool>,
}

#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Serialize, Deserialize, JsonSchema)]
#[serde(tag = "kind", rename_all = "snake_case", deny_unknown_fields)]
pub enum Target {
    Instance {
        path: Vec<String>,
        export: String,
    },
    Import {
        name: String,
    },
    Remote {
        deployment: String,
        instance: InstanceId,
        export: String,
    },
}

/// An exact object-field edit. Missing value deletes the field; JSON null is a value.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize, JsonSchema)]
#[serde(deny_unknown_fields)]
pub struct ConfigurationField {
    pub path: Vec<String>,
    #[serde(
        default,
        skip_serializing_if = "Option::is_none",
        deserialize_with = "present"
    )]
    pub value: Option<Value>,
}

impl ConfigurationField {
    fn insert(fields: &mut Vec<Self>, field: Self) -> Result<(), Error> {
        if let Some(parent) = fields
            .iter_mut()
            .find(|old| field.path.starts_with(&old.path))
        {
            if field.path == parent.path {
                parent.value = field.value;
                return Ok(());
            }
            if parent.value.is_none() && field.value.is_none() {
                return Ok(());
            }
            let value = parent
                .value
                .get_or_insert_with(|| Value::Object(Default::default()));
            let relative = &field.path[parent.path.len()..];
            let mut configuration = Configuration {
                values: BTreeMap::from([("value".into(), value.clone())]),
                ..Configuration::default()
            };
            let mut path = vec!["value".into()];
            path.extend_from_slice(relative);
            Self {
                path,
                value: field.value,
            }
            .apply(&mut configuration)?;
            *value = configuration.values.remove("value").unwrap();
            return Ok(());
        }
        fields.retain(|old| !old.path.starts_with(&field.path));
        fields.push(field);
        Ok(())
    }

    fn apply(&self, configuration: &mut Configuration) -> Result<(), Error> {
        let (root, path) = self
            .path
            .split_first()
            .ok_or_else(|| Error::Composition("empty configuration field path".into()))?;
        if path.is_empty() {
            configuration.parameters.remove(root);
            match &self.value {
                Some(value) => {
                    configuration.values.insert(root.clone(), value.clone());
                }
                None => {
                    configuration.values.remove(root);
                }
            }
            return Ok(());
        }
        let create = self.value.is_some();
        let current = if create {
            Some(
                configuration
                    .values
                    .entry(root.clone())
                    .or_insert_with(|| Value::Object(Default::default())),
            )
        } else {
   
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7120** (2026-11-21): **bug(computer-use): the Maka cursor stays on screen when nothing is acting**
  *Symptoms*: ### What happened  After a turn that uses Computer Use on macOS, the Maka cursor (the pointer with the "Maka" label) stays on screen. It sits where the last action happened, above the app that was operated, and the user has no way to dismiss it: it takes no clicks and nothing in the UI removes it. It goes away only when the conversation is deleted, the model calls `cua.cursor.configure({enabled: false})`, or the Host stops.  On my machine a cursor from a finished turn was still drawn 1 h 26 min later, with `maka __maka-cua-cursor` running the whole time.  This is the documented behaviour ("Idle cursors remain until disabled or cleaned up", `idle_hide_ms: 0.0` with the comment "Visibility belongs to the Session, not to an individual action"), so this is a request to change it, not a regression report.  ### Why change it  The cursor tells the user where the agent is acting. Once the turn has ended nothing is acting, and a pointer that cannot be clicked or closed reads as a stuck overlay. A user who does not know what it is has no hint how to get rid of it.  ### How to reproduce  1. In a conversation, ask the model to click a button in Calculator with `cua_repl`. 2. Let the turn finish. 3. Bring Calculator to the front: the Maka cursor is still on the button.  ### Proposal  Keep the cursor as the Session's, but take it off the screen when nothing is acting: remove it when its turn ends, and let the next input action draw it again. Nothing changes within a turn. PR: #7121.  Hidin

- **Issue #7103** (2026-12-13): **bug(runtime): Edit tool corrupts CRLF line endings during replacement**
  *Symptoms*: ### What happened  The Edit tool can corrupt line endings when modifying files that use Windows-style CRLF (\r\n) line endings.  When an edit matches using the line-trimmed matching strategy, the replacement can consume the carriage return (\r) at the end of the matched line. The replacement text is then inserted without adapting its line endings to the existing file.  As a result, a file that originally contains only CRLF line endings can end up with a mixture of CRLF and LF (\n) line endings, even though the Edit tool reports that the operation succeeded.  Expected behaviour: Editing a CRLF file should preserve its existing line-ending convention. The replacement should not remove carriage returns from surrounding lines or introduce bare LF characters into an otherwise consistently CRLF file.  Actual behaviour: The edit can remove \r characters and introduce bare LF characters, leaving the file with mixed line endings.  ### How to reproduce  1. Create a file named crlf-repro.js with the following content, ensuring that every line ending is CRLF (\r\n):     ```js    function a() {      return 1;    }     function b() {      return 2;    }    ```  2. Confirm that the file contains 7 CRLF line endings and 0 bare LF line endings.  3. Use Maka's Edit tool with:     old_string:    ```js    function a() {      return 1;    }    ```     new_string:    ```js    function a() {      return 10;    }    ```  4. The edit succeeds and reports matchedVia: line-trimmed.  5. Inspect the file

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

### Incident Patch 1: `f0447564` (2026-12-20)
**Commit Message**: fix(computer-use): fix browser DOM snapshot, download classification, attach+navigate, and eval_js errors (#8342)

Fixes real-world Browser tool bugs and AX rough edges encountered on Apache ATR:

- Fix observe: "dom" SyntaxError by converting protected-input.js to a semicolon-free function declaration
- Allow Chromium inline document MIME types, 204/205/304, and non-attachment 4xx/5xx responses in download classification instead of failing with ERR_BLOCKED_BY_CLIENT, and reset downloads controller on CDP reconnect
- Keep multipart/related routed to download interception and tighten +xml/+json subtype checks
- Distinguish missing tab IDs from multi-browser ambiguity in tabs.attach and hoist TabReference::Mention rejection
- Allow [tabs.attach, navigate] in a single batch by treating Step::Navigate as observation-independent
- Report completed eval_js JS exceptions as step_failed instead of outcome_unknown
- Retry Batch::capture once on pure viewport settle when rect is absent

Generated-by: Maka (Antigravity)

**File**: `platform/computer-use/src/browser.rs` (modified, +18/-4)
```diff
@@ -603,23 +603,36 @@ impl Browsers {
             cancellation,
             language,
         } = call;
+        if matches!(reference, TabReference::Mention { .. }) {
+            return Err(failed("tab mentions require a connected client provider"));
+        }
         let mut matches = Vec::new();
         for provider in self.providers(browser)? {
             let (generation, tabs) = provider.inventory().await?;
             for tab in tabs {
                 let selected = match &reference {
                     TabReference::Id(id) => tab_matches(&provider, &tab, id),
                     TabReference::Url { url } => &tab.url == url,
-                    TabReference::Mention { .. } => {
-                        return Err(failed("tab mentions require a connected client provider"));
-                    }
+                    TabReference::Mention { .. } => unreachable!(),
                 };
                 if selected {
                     matches.push((provider.clone(), generation.clone(), tab, false));
                 }
             }
         }
-        if matches.len() != 1 {
+        if matches.is_empty() {
+            let label = match &reference {
+                TabReference::Id(id) => {
+                    format!("Tab '{id}' not found; choose an exact ID from tabs.list")
+                }
+                TabReference::Url { url } => {
+                    format!("Tab with URL '{url}' not found; choose an exact ID from tabs.list")
+                }
+                TabReference::Mention { .. } => unreachable!(),
+            };
+            return Err(failed(label));
+        }
+        if matches.len() > 1 {
             return Err(failed(
                 crate::language::i18n_catalog::browser::tab_selection_ambiguous(language),
             ));
@@ -1293,6 +1306,7 @@ impl Tab {
                 if let Some(controller) = self.dialogs.as_mut() {
                     controller.close().await?;
                 }
+                self.cleanup_downloads().await?;
                 let socket = self
                     .connection
                     .as_mut()
```

**File**: `platform/computer-use/src/browser/cua_dom.rs` (modified, +19/-0)
```diff
@@ -278,3 +278,22 @@ impl Tab {
         result
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[test]
+    fn snapshot_script_embeds_expression_safe_helpers() {
+        assert!(
+            !include_str!("cua_dom.js").trim_end().ends_with(';'),
+            "cua_dom.js must be an expression-safe function declaration without a trailing semicolon"
+        );
+        assert!(
+            !include_str!("protected-input.js").trim_end().ends_with(';'),
+            "protected-input.js must be an expression-safe function declaration without a trailing semicolon"
+        );
+        assert!(SNAPSHOT.starts_with("function(request){return ("));
+        assert!(SNAPSHOT.ends_with(");}"));
+    }
+}
```

**File**: `platform/computer-use/src/browser/downloads/response.rs` (modified, +146/-7)
```diff
@@ -63,7 +63,34 @@ fn attachment(value: Option<&str>) -> bool {
 
 fn media(mime: Option<&str>) -> bool {
     mime.is_some_and(|mime| {
-        mime == "application/pdf" || mime.starts_with("image/") || mime.starts_with("video/")
+        mime == "application/pdf"
+            || mime.starts_with("image/")
+            || mime.starts_with("video/")
+            || mime.starts_with("audio/")
+    })
+}
+
+fn inline_document(mime: Option<&str>) -> bool {
+    mime.is_some_and(|mime| {
+        matches!(
+            mime,
+            "text/html"
+                | "text/plain"
+                | "text/xml"
+                | "text/css"
+                | "text/javascript"
+                | "text/ecmascript"
+                | "application/xhtml+xml"
+                | "application/xml"
+                | "application/json"
+                | "application/javascript"
+                | "application/ecmascript"
+        ) || matches!(
+            mime.split_once('/'),
+            Some(("application" | "text", sub))
+                if (sub.ends_with("+xml") && sub.len() > 4)
+                    || (sub.ends_with("+json") && sub.len() > 5)
+        )
     })
 }
 
@@ -103,12 +130,17 @@ pub(super) fn classify(
             .to_ascii_lowercase()
     });
     let disposition = header(headers, "content-disposition");
-    let redirect = matches!(
-        response["responseStatusCode"].as_u64(),
-        Some(301 | 302 | 303 | 307 | 308)
-    ) && header(headers, "location").is_some();
-    let ordinary = mime.as_deref() == Some("text/html") || media(mime.as_deref());
-    if redirect || !(attachment(disposition) || (enabled && media(mime.as_deref())) || !ordinary) {
+    let status = response["responseStatusCode"].as_u64();
+    let redirect = matches!(status, Some(301 | 302 | 303 | 307 | 308))
+        && header(headers, "location").is_some();
+    let no_body = matches!(status, Some(204 | 205 | 304));
+    let error_status = status.is_some_and(|code| code >= 400);
+    let ordinary = inline_document(mime.as_deref()) || media(mime.as_deref());
+    if redirect
+        || no_body
+        || (error_status && !attachment(disposition))
+        || !(attachment(disposition) || (enabled && media(mime.as_deref())) || !ordinary)
+    {
         return Ok(Some(Disposition::ContinueResponse(id)));
     }
     let url = response["request"]["url"]
@@ -157,3 +189,110 @@ pub(super) fn classify(
     };
     Ok(Some(Disposition::Download(Paused { id, url, overrides })))
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use cua_driver_core::browser::cdp_ws::CdpEvent;
+
+    fn paused(status: u64, headers: Value) -> CdpEvent {
+        let params = json!({
+            "requestId": "req-1",
+            "resourceType": "Document",
+            "responseStatusCode": status,
+            "responseHeaders": headers,
+            "request": { "url": "https://example.org/resource" }
+        });
+        CdpEvent {
+            method: "Fetch.requestPaused".into(),
+            params_json: Some(params.to_string()),
+            params,
+            session_id: None,
+            source_target_id: None,
+        }
+    }
+
+    #[test]
+    fn inline_documents_errors_and_no_body_responses_continue() {
+        for (status, content_type) in [
+            (200, Some("text/html; charset=utf-8")),
+            (200, Some("text/plain; charset=utf-8")),
+            (200, Some("application/json")),
+            (200, Some("application/xhtml+xml")),
+            (200, Some("application/problem+json")),
+            (200, Some("text/xml")),
+            (200, Some("audio/mpeg")),
+            (204, None),
+            (304, None),
+            (404, None),
+            (429, Some("text/plain")),
+            (500, Some("application/octet-stream")),
+        ] {
+            let headers = match content_type {
+                Some(ct) => json!([{"name": "Content-Type", "value": ct}]),
+                None => json!([]),
+            };
+            let result = classify(&paused(status, headers), false).unwrap();
+            assert!(
+                matches!(result, Some(Disposition::ContinueResponse(_))),
+                "expected ContinueResponse for status={status}, content_type={content_type:?}"
+            );
+        }
+    }
+
+    #[test]
+    fn attachments_binary_mimes_and_armed_media_route_to_download() {
+        let attachment_on_plain = classify(
+            &paused(
+                200,
+                json!([
+                    {"name": "Content-Type", "value": "text/plain"},
+                    {"name": "Content-Disposition", "value": "attachment; filename=notes.txt"}
+                ]),
+            ),
+            false,
+        )
+        .unwrap();
+        assert!(matches!(
+            attachment_on_plain,
+            Some(Disposition::Download(_))
+        ));
+
+        for binary in [
+            "application/octet-stream",
+            "application/zip",
+            "text/csv",
+         
```

**File**: `platform/computer-use/src/browser/primitives.rs` (modified, +103/-1)
```diff
@@ -187,7 +187,7 @@ impl Tab {
             }
             return Err(unknown("Browser evaluation interrupted after dispatch"));
         };
-        let mut result = cdp_value(reply).map_err(|error| unknown(error.to_string()))?;
+        let mut result = cdp_value(reply)?;
         Ok(if result.get("unserializableValue").is_some() {
             result["unserializableValue"].take()
         } else {
@@ -372,3 +372,105 @@ impl owned_input::Sequence {
 }
 
 pub(super) use maka_workspace_api::computer::Button;
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[tokio::test]
+    async fn eval_js_reports_script_exceptions_as_step_failed_not_outcome_unknown() {
+        use futures_util::{SinkExt, StreamExt};
+        use tokio::net::TcpListener;
+        use tokio_tungstenite::tungstenite::Message;
+
+        let listener = TcpListener::bind("127.0.0.1:0").await.unwrap();
+        let addr = listener.local_addr().unwrap();
+        let server = tokio::spawn(async move {
+            let (stream, _) = listener.accept().await.unwrap();
+            let mut ws = tokio_tungstenite::accept_async(stream).await.unwrap();
+            while let Some(Ok(Message::Text(text))) = ws.next().await {
+                let req: Value = serde_json::from_str(&text).unwrap();
+                let id = req["id"].as_u64().unwrap();
+                let reply = match req["method"].as_str().unwrap() {
+                    "Runtime.evaluate" => json!({
+                        "id": id,
+                        "result": {
+                            "result": {"type": "object", "subtype": "error"},
+                            "exceptionDetails": {
+                                "text": "Uncaught",
+                                "exception": {"description": "TypeError: Failed to fetch"}
+                            }
+                        }
+                    }),
+                    _ => json!({"id": id, "result": {}}),
+                };
+                ws.send(Message::Text(reply.to_string().into()))
+                    .await
+                    .unwrap();
+            }
+        });
+
+        let conn = cua_driver_core::browser::cdp_ws::CdpConnection::connect_bounded(
+            &format!("ws://{addr}"),
+            usize::MAX,
+        )
+        .await
+        .unwrap();
+        let mut socket = Cdp {
+            connection: std::sync::Arc::new(conn),
+            dialogs: None,
+        };
+        let dialogs = dialogs::Controller::start(socket.clone());
+        socket.dialogs = Some(dialogs.link.clone());
+        let tab = Tab {
+            provider: Provider::Cdp(BrowserConnection {
+                id: "test".into(),
+                endpoint: format!("http://{addr}"),
+            }),
+            generation: "gen-1".into(),
+            info: TabInfo {
+                id: "tab-1".into(),
+                url: "https://example.org/".into(),
+                title: "Example".into(),
+                kind: "page".into(),
+                websocket: Some(format!("ws://{addr}")),
+                extension: None,
+            },
+            connection: Some(TabConnection::Prepared(socket)),
+            observation: None,
+            origin_proof: None,
+            navigation_admission: None,
+            frame: None,
+            refs: HashMap::new(),
+            ax: ax::Projection::default(),
+            frames: frames::Frames::default(),
+            navigation: None,
+            cursor_epoch: crate::desktop::NativeEpochId::new(),
+            cursor_owner: uuid::Uuid::new_v4(),
+            cursor_host: std::sync::Arc::new(tokio::sync::Mutex::new(Host::default())),
+            cursor_spec: None,
+            last_turn: String::new(),
+            last_execution: crate::ExecutionCorrelation::new("test").unwrap(),
+            dialogs: Some(dialogs),
+            downloads: None,
+            filechoosers: None,
+            upload_staging: Vec::new(),
+            clipboard_store: std::sync::Arc::new(crate::browser_clipboard::Store::default()),
+            clipboard_authorization: None,
+            attachment_settlement: None,
+        };
+
+        let cancel = CancellationToken::new();
+        let err = tab
+            .eval_js("throw new TypeError('Failed to fetch')".into(), &cancel)
+            .await
+            .unwrap_err();
+        assert!(
+            matches!(err, ToolError::Failed(ref msg) if msg.contains("TypeError: Failed to fetch")),
+            "expected ToolError::Failed for JS exception, got {err:?}"
+        );
+
+        drop(tab);
+        server.abort();
+    }
+}
```

**File**: `platform/computer-use/src/browser/protected-input.js` (modified, +2/-2)
```diff
@@ -17,7 +17,7 @@
  * under the License.
  */
 
-(element) => {
+function isProtectedInput(element) {
   const tag = element.nodeName;
   if (typeof tag !== 'string' || tag.toLowerCase() !== 'input') return false;
   if ((element.getAttribute('type') ?? '').toLowerCase() === 'hidden') return true;
@@ -36,4 +36,4 @@
     terms.some((term) => text.includes(term)) ||
     text.split(/\W+/).some((word) => ['otp', '2fa', 'mfa', 'tel'].includes(word))
   );
-};
+}
```

**File**: `platform/computer-use/src/browser/steps.rs` (modified, +56/-47)
```diff
@@ -32,7 +32,7 @@ use maka_workspace_api::computer::{
 fn is_observation_independent(step: &Step) -> bool {
     matches!(
         step,
-        Step::EvalJs { .. } | Step::Wait { .. } | Step::Observe { .. }
+        Step::Navigate { .. } | Step::EvalJs { .. } | Step::Wait { .. } | Step::Observe { .. }
     )
 }
 
@@ -595,59 +595,68 @@ impl Batch {
         call: BrowserCall<'_>,
     ) -> Result<(), ToolError> {
         let watch = self.watch.as_mut().unwrap();
-        let view = watch.check(tab, rect.is_some()).await?;
         let proof = tab
             .origin_proof
             .clone()
             .ok_or_else(|| failed("Browser observation lacks its admitted document"))?;
         let document = proof.document_identity().frame_token();
-        let elements = if matches!(include, Include::Auto | Include::Both | Include::Dom) {
-            let Value::Array(rows) = tab.cua_dom_snapshot(&proof, call).await? else {
-                unreachable!()
+        let max_attempts = if rect.is_some() { 1 } else { 2 };
+        for attempt in 0..max_attempts {
+            let view = watch.check(tab, rect.is_some()).await?;
+            let elements = if matches!(include, Include::Auto | Include::Both | Include::Dom) {
+                let Value::Array(rows) = tab.cua_dom_snapshot(&proof, call).await? else {
+                    unreachable!()
+                };
+                rows
+            } else {
+                Vec::new()
             };
-            rows
-        } else {
-            Vec::new()
-        };
-        let frame = if matches!(include, Include::Auto | Include::Both | Include::Screenshot) {
-            let [x, y, width, height] = rect.unwrap_or([0., 0., view.width, view.height]);
-            if x < 0. || y < 0. || x + width > view.width || y + height > view.height {
-                return Err(failed("inspect rect is outside the viewport"));
-            }
-            let clip = BrowserScreenshotClip {
-                x: x + view.x,
-                y: y + view.y,
-                width,
-                height,
+            let frame = if matches!(include, Include::Auto | Include::Both | Include::Screenshot) {
+                let [x, y, width, height] = rect.unwrap_or([0., 0., view.width, view.height]);
+                if x < 0. || y < 0. || x + width > view.width || y + height > view.height {
+                    return Err(failed("inspect rect is outside the viewport"));
+                }
+                let clip = BrowserScreenshotClip {
+                    x: x + view.x,
+                    y: y + view.y,
+                    width,
+                    height,
+                };
+                let image = tab
+                    .screenshot_data(
+                        BrowserScreenshotOptions {
+                            clip: Some(clip),
+                            full_page: None,
+                        },
+                        call.cancellation,
+                    )
+                    .await?;
+                json!({"width":width.round() as u32,"height":height.round() as u32,"image":image,"x":x,"y":y})
+            } else {
+                Value::Null
             };
-            let image = tab
-                .screenshot_data(
-                    BrowserScreenshotOptions {
-                        clip: Some(clip),
-                        full_page: None,
-                    },
-                    call.cancellation,
-                )
-                .await?;
-            json!({"width":width.round() as u32,"height":height.round() as u32,"image":image,"x":x,"y":y})
-        } else {
-            Value::Null
-        };
-        proof.check_current(tab).await?;
-        if watch.check(tab, false).await? != view {
-            return Err(failed("Viewport changed during browser capture"));
+            proof.check_current(tab).await?;
+            let after = watch.check(tab, false).await?;
+            if after != view {
+                if attempt + 1 < max_attempts {
+                    watch.reset_view(after);
+                    continue;
+                }
+                return Err(failed("Viewport changed during browser capture"));
+            }
+            watch.reset_view(view.clone());
+            let id = uuid::Uuid::new_v4().to_string();
+            tab.observation = Some(Observation {
+                id: id.clone(),
+                document,
+                view,
+            });
+            self.observation = Some(id);
+            self.elements = elements;
+            self.frame = frame;
+            return Ok(());
         }
-        watch.reset_view(view.clone());
-        let id = uuid::Uuid::new_v4().to_string();
-        tab.observation = Some(Observation {
-            id: id.clone(),
-            document,
-            view,
-        });
-        self.observation = Some(id);
-        self.elements = elements;
-        self.frame = frame;
-        Ok(())
+        unreachable!()
     }
 }
 
@@ -804,7 +813,
```

---

### Incident Patch 2: `1999cc06` (2026-12-20)
**Commit Message**: fix(providers,network,model): enable magpie zstd default and improve weak-network transport resilience (#8346)

- Default magpie API connections to RequestCompression::Zstd (both in
  configuration_defaults and when omitted from stored configurations) while
  preserving explicit "none" opt-out and HTTP 415 rejection handling.
- Relax HTTP/2 keepalive timers from 30s/15s to 45s/30s (75s worst-case
  detection, keeping http2_keep_alive_while_idle enabled) so congested
  large-body uploads are not killed by TCP HoL blocking while half-open
  stalls are still detected well before 300s idle timeouts.
- Split FallbackAvailability into Unavailable, DeferredImmediatePrimary,
  and WarmIdlePrimary so an isolated post-connect WebSocket drop retries on
  Primary to preserve previous_response_id delta continuity without
  blocking budget-exhausted or zero-retry fallback; only reusable terminal
  frames reset the transient failure streak, while protocol upgrade
  rejections (HTTP non-101 such as 400/404/426) and exhausted 1+5 internal
  handshake retries unlock immediate fallback directly.
- Preserve hyper timeout causes (e.g. "http2 error: keep-alive timed out")
  and connect_timeout context i

**File**: `platform/network/src/lib.rs` (modified, +2/-0)
```diff
@@ -41,6 +41,8 @@ pub enum Error {
     MissingCredentials,
     #[error("outbound HTTP headers cannot be represented")]
     InvalidHeaders,
+    #[error("WebSocket upgrade rejected (HTTP {0})")]
+    UpgradeRejected(u16),
     #[error("invalid WebSocket upgrade response")]
     InvalidUpgrade,
     #[error("outbound redirect limit")]
```

**File**: `platform/network/src/policy.rs` (modified, +5/-2)
```diff
@@ -207,8 +207,11 @@ impl Policy {
             .no_proxy()
             .retry(reqwest::retry::never())
             .connect_timeout(Duration::from_secs(15))
-            .http2_keep_alive_interval(Duration::from_secs(30))
-            .http2_keep_alive_timeout(Duration::from_secs(15))
+            // Keepalives run during uploads too (see ConnectionTasks::client_builder);
+            // 45s/30s avoids killing congested large-body uploads via TCP HoL blocking
+            // while still detecting silent half-open stalls well before 300s idle timeouts.
+            .http2_keep_alive_interval(Duration::from_secs(45))
+            .http2_keep_alive_timeout(Duration::from_secs(30))
             .redirect(reqwest::redirect::Policy::custom(
                 |attempt| match redirect_allowed(
                     attempt.previous().first().unwrap_or(attempt.url()),
```

**File**: `platform/network/src/websocket.rs` (modified, +4/-2)
```diff
@@ -77,8 +77,10 @@ pub async fn connect_websocket(
         .await?;
     let headers = response.headers();
     let accept = derive_accept_key(key.as_bytes());
-    if response.status() != StatusCode::SWITCHING_PROTOCOLS
-        || headers.get_all(header::SEC_WEBSOCKET_ACCEPT).iter().count() != 1
+    if response.status() != StatusCode::SWITCHING_PROTOCOLS {
+        return Err(Error::UpgradeRejected(response.status().as_u16()));
+    }
+    if headers.get_all(header::SEC_WEBSOCKET_ACCEPT).iter().count() != 1
         || headers
             .get(header::SEC_WEBSOCKET_ACCEPT)
             .is_none_or(|value| value.as_bytes() != accept.as_bytes())
```

**File**: `plugins/agent/engine/src/driver/compaction.rs` (modified, +8/-5)
```diff
@@ -388,7 +388,8 @@ impl Engine {
             baseline,
             compaction,
             failure: None,
-            fallback_available: false,
+            fallback_availability:
+                maka_agent_facts::model::retry_transport::FallbackAvailability::Unavailable,
         })
     }
 
@@ -519,14 +520,14 @@ impl Engine {
             Some(attempt) => self.attempt_failure(view.run, attempt).await?,
             None => None,
         };
-        level.fallback_available = false;
+        level.fallback_availability =
+            maka_agent_facts::model::retry_transport::FallbackAvailability::Unavailable;
         if let (Some(transport), Some(request)) = (
             failure
                 .as_ref()
                 .and_then(|failure| failure.transport.as_ref()),
             level.request.as_ref(),
-        ) && transport.fallback
-            == maka_agent_facts::model::retry_transport::FallbackAvailability::WarmIdlePrimary
+        ) && transport.fallback.can_fallback()
             && transport.adapter.kind == maka_agent_facts::composition::SourceKind::ModelAdapter
         {
             let surface: maka_agent_facts::composition::CompositionSurface = decode(
@@ -548,7 +549,9 @@ impl Engine {
                     "model-route-evidence-schema",
                 )
                 .await?;
-                level.fallback_available = provenance.route_identity == transport.route_identity;
+                if provenance.route_identity == transport.route_identity {
+                    level.fallback_availability = transport.fallback;
+                }
             }
         }
         level.failure = failure;
```

**File**: `plugins/agent/engine/src/reconcile.rs` (modified, +91/-8)
```diff
@@ -57,7 +57,7 @@ pub(crate) struct ModelLevel {
     pub baseline: Option<maka_agent_facts::context::CompactedContext>,
     pub compaction: CompactionLevel,
     pub failure: Option<maka_agent_facts::context::ModelFailureProtocol>,
-    pub fallback_available: bool,
+    pub fallback_availability: maka_agent_facts::model::retry_transport::FallbackAvailability,
     pub codex: bool,
 }
 pub(crate) enum CleanupAction {
@@ -1936,7 +1936,7 @@ fn fallback_provider_failure<'a>(
         return None;
     }
     let model = model.filter(|m| {
-        m.fallback_available
+        m.fallback_availability.can_fallback()
             && m.request.as_ref().is_some_and(|r| {
                 r.accounting.purpose == maka_agent_facts::context::ModelPurpose::Main
             })
@@ -1969,9 +1969,11 @@ fn select_retry_or_fallback(
     } else {
         view.retry_phase
     };
-    if fallback_provider_failure(view, id, attempt, model, phase)
-        .is_some_and(|f| f.reason().is_immediate_transport_failure() || !view.can_charge_retry(id))
-    {
+    if fallback_provider_failure(view, id, attempt, model, phase).is_some_and(|f| {
+        (f.reason().is_immediate_transport_failure()
+            && model.is_some_and(|m| m.fallback_availability.allows_immediate_fallback()))
+            || !view.can_charge_retry(id)
+    }) {
         return if attempt.admission.is_none()
             || attempt.cleanup == maka_plugin_core::operation::OperationCleanup::Confirmed
         {
@@ -2635,12 +2637,12 @@ mod tests {
                 });
                 due
             }
-            fn act(
+            fn act_with_fallback(
                 &self,
                 at: i64,
                 step: StepId,
                 fail: Option<ProviderFailure>,
-                fb: bool,
+                fallback_availability: maka_agent_facts::model::retry_transport::FallbackAvailability,
             ) -> &'static str {
                 let (j, d) = (serde_json::to_string(&self.1).unwrap(), &self.1.digest);
                 let req = serde_json::from_str(&format!(
@@ -2650,7 +2652,7 @@ mod tests {
                     handoff: None,
                     request: Some(req),
                     baseline: None,
-                    fallback_available: fb,
+                    fallback_availability,
                     codex: false,
                     input: RunInput::Message {
                         content: MessageInput::from("hi"),
@@ -2677,6 +2679,25 @@ mod tests {
                     _ => "other",
                 }
             }
+            fn act(
+                &self,
+                at: i64,
+                step: StepId,
+                fail: Option<ProviderFailure>,
+                fb: bool,
+            ) -> &'static str {
+                use maka_agent_facts::model::retry_transport::FallbackAvailability as FA;
+                self.act_with_fallback(
+                    at,
+                    step,
+                    fail,
+                    if fb {
+                        FA::WarmIdlePrimary
+                    } else {
+                        FA::Unavailable
+                    },
+                )
+            }
         }
 
         let err = |r, rep, ret| ProviderFailure::new(r, "e", rep, None).with_retained_output(ret);
@@ -2819,5 +2840,67 @@ mod tests {
             phase: Fallback,
         });
         assert_eq!(p.0.retry_phase, Fallback);
+
+        use maka_agent_facts::model::retry_transport::FallbackAvailability as FA;
+        // DeferredImmediatePrimary stays on Primary for an isolated transient drop when budget remains,
+        // but still falls back when budget.retries == 0 or once Primary retry budget is exhausted.
+        let mut d = S::new(9);
+        let (st, a) = d.step();
+        d.fail(a, false, Rec::FrozenRetrySafe { not_before: None });
+        assert_eq!(
+            d.act_with_fallback(
+                d.2 + 1,
+                st,
+                Some(err(Reason::StreamTruncated, true, false)),
+                FA::DeferredImmediatePrimary
+            ),
+            "c:p"
+        );
+
+        let mut z = S::new(0);
+        let (st, a) = z.step();
+        z.fail(a, false, Rec::FrozenRetrySafe { not_before: None });
+        assert_eq!(
+            z.act_with_fallback(
+                z.2 + 1,
+                st,
+                Some(err(Reason::StreamTruncated, true, false)),
+                FA::DeferredImmediatePrimary
+            ),
+            "fb"
+        );
+
+        let mut ex = S::new(1);
+        let (st, a1) = ex.step();
+        ex.end(
+            a1,
+            closed(a1, Outcome::Error, Some("429")),
+            Some(Rec::FrozenRetrySafe { not_before: None }),
+        );
+        assert_eq!(
+            ex.act_with_fallback(
+                ex.2 + 1,
+                st,
+                Some(err(Reason::RateLimit, true, false)),
+                FA::DeferredImmediatePrimary
+            ),
+            "c:p"
+        );
+  
```

**File**: `plugins/agent/facts/src/model/retry_transport.rs` (modified, +14/-0)
```diff
@@ -36,6 +36,20 @@ pub enum FallbackAvailability {
     Unavailable,
     /// A captured Primary route with no active lease; a reusable socket is not required.
     WarmIdlePrimary,
+    /// A captured Primary route that can still fall back once Primary retries are
+    /// exhausted (including `budget.retries == 0`), while deferring immediate
+    /// transport-failure fallback so an isolated post-connect drop can reconnect on WS.
+    DeferredImmediatePrimary,
+}
+
+impl FallbackAvailability {
+    pub fn can_fallback(self) -> bool {
+        matches!(self, Self::WarmIdlePrimary | Self::DeferredImmediatePrimary)
+    }
+
+    pub fn allows_immediate_fallback(self) -> bool {
+        matches!(self, Self::WarmIdlePrimary)
+    }
 }
 
 #[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize)]
```

**File**: `plugins/agent/model/src/adapters/responses/transport.rs` (modified, +708/-26)
```diff
@@ -34,9 +34,15 @@ mod connect;
 mod frame;
 mod shared;
 use cache::{Baseline, Prepared};
+use connect::ConnectError;
 use frame::{ReadError, receive};
 pub use shared::Shared;
 
+// Require two consecutive post-connect WS drops before enabling immediate
+// fallback so a single weak-network jitter reconnects on WebSocket and preserves
+// previous_response_id delta continuity.
+const TRANSIENT_FALLBACK_THRESHOLD: u32 = 2;
+
 /// Ephemeral connection reuse, scoped to one sequential Turn. Clones are leases,
 /// not history owners; dropping the final lease closes any idle socket.
 #[derive(Clone, Default)]
@@ -48,6 +54,8 @@ enum Lane {
     Fresh,
     Primary {
         idle: Option<Idle>,
+        immediate_fallback: bool,
+        transient_failures: u32,
     },
     Busy,
     Fallback,
@@ -66,7 +74,14 @@ impl ResponsesLane {
     ) -> maka_agent_facts::model::retry_transport::FallbackAvailability {
         use maka_agent_facts::model::retry_transport::FallbackAvailability;
         match &*self.0.lock().unwrap() {
-            Lane::Primary { .. } => FallbackAvailability::WarmIdlePrimary,
+            Lane::Primary {
+                immediate_fallback: true,
+                ..
+            } => FallbackAvailability::WarmIdlePrimary,
+            Lane::Primary {
+                immediate_fallback: false,
+                ..
+            } => FallbackAvailability::DeferredImmediatePrimary,
             Lane::Fresh | Lane::Busy | Lane::Fallback => FallbackAvailability::Unavailable,
         }
     }
@@ -110,18 +125,28 @@ impl ResponsesLane {
         }
     }
 
-    fn acquire(&self) -> Result<Option<(PrimaryLease, Option<Idle>)>> {
+    fn acquire(
+        &self,
+        cancellation: CancellationToken,
+    ) -> Result<Option<(PrimaryLease, Option<Idle>)>> {
         let mut lane = self.0.lock().unwrap();
-        let idle = match &mut *lane {
-            Lane::Fresh => None,
-            Lane::Primary { idle } => idle.take(),
+        let (idle, immediate_fallback, transient_failures) = match &mut *lane {
+            Lane::Fresh => (None, false, 0),
+            Lane::Primary {
+                idle,
+                immediate_fallback,
+                transient_failures,
+            } => (idle.take(), *immediate_fallback, *transient_failures),
             Lane::Busy => return Err(error("Responses primary transport is already active")),
             Lane::Fallback => return Ok(None),
         };
         *lane = Lane::Busy;
         Ok(Some((
             PrimaryLease {
                 lane: Some(self.clone()),
+                cancellation,
+                immediate_fallback,
+                transient_failures,
             },
             idle,
         )))
@@ -130,17 +155,64 @@ impl ResponsesLane {
 
 struct PrimaryLease {
     lane: Option<ResponsesLane>,
+    cancellation: CancellationToken,
+    immediate_fallback: bool,
+    transient_failures: u32,
 }
 impl PrimaryLease {
-    fn complete(mut self, idle: Option<Idle>) {
+    fn complete_healthy(mut self, idle: Idle) {
         let lane = self.lane.take().expect("active Responses lane lease");
-        *lane.0.lock().unwrap() = Lane::Primary { idle };
+        *lane.0.lock().unwrap() = Lane::Primary {
+            idle: Some(idle),
+            immediate_fallback: false,
+            transient_failures: 0,
+        };
+    }
+    fn complete_transient_failure(mut self) {
+        let lane = self.lane.take().expect("active Responses lane lease");
+        let transient_failures = self.transient_failures.saturating_add(1);
+        *lane.0.lock().unwrap() = Lane::Primary {
+            idle: None,
+            immediate_fallback: transient_failures >= TRANSIENT_FALLBACK_THRESHOLD,
+            transient_failures,
+        };
+    }
+    fn complete_immediate_fallback(mut self) {
+        let lane = self.lane.take().expect("active Responses lane lease");
+        *lane.0.lock().unwrap() = Lane::Primary {
+            idle: None,
+            immediate_fallback: true,
+            transient_failures: self.transient_failures,
+        };
+    }
+    fn release_unchanged(mut self) {
+        let lane = self.lane.take().expect("active Responses lane lease");
+        *lane.0.lock().unwrap() = Lane::Primary {
+            idle: None,
+            immediate_fallback: self.immediate_fallback,
+            transient_failures: self.transient_failures,
+        };
     }
 }
 impl Drop for PrimaryLease {
     fn drop(&mut self) {
         if let Some(lane) = self.lane.take() {
-            *lane.0.lock().unwrap() = Lane::Primary { idle: None };
+            // Uncancelled drop means an outer timeout (e.g. idle timeout)
+            // interrupted an active WS exchange; count it as transient.
+            let (immediate_fallback, transient_failures) = if self.cancellation.is_cancelled() {
+                (self.immediate_fallback, self.transient_failures)
+            } else {
+                let failures = self.transient_failures.saturating_ad
```

**File**: `plugins/agent/model/src/adapters/responses/transport/connect.rs` (modified, +44/-15)
```diff
@@ -17,19 +17,39 @@
  * under the License.
  */
 
-use super::{Result, error};
+use super::error;
 use maka_agent_ports::model::Connect;
 use maka_agent_ports::model::Socket;
 use maka_agent_ports::model::Transport;
 use reqwest::header::{HeaderMap, HeaderName, HeaderValue};
 use std::sync::Arc;
 use std::{collections::BTreeMap, time::Duration};
 
+pub(super) enum ConnectError {
+    /// Endpoint rejected the WebSocket upgrade at the protocol level (e.g. HTTP 400/404/426).
+    Unsupported(String),
+    /// Handshake failed due to a transient network/upstream interruption.
+    Transient(String),
+    Fatal(super::super::Error),
+}
+
+fn is_upgrade_unsupported(cause: &maka_agent_ports::model::Error) -> bool {
+    match cause {
+        maka_agent_ports::model::Error::Http { status, .. } => {
+            !matches!(*status, 408 | 429 | 500 | 502 | 503 | 504)
+        }
+        maka_agent_ports::model::Error::Adapter(message) => {
+            message.contains("invalid WebSocket upgrade")
+        }
+        _ => false,
+    }
+}
+
 pub(super) async fn open(
     network: &dyn Transport,
     url: &str,
     headers: &BTreeMap<String, String>,
-) -> Result<Arc<dyn Socket>> {
+) -> std::result::Result<Arc<dyn Socket>, ConnectError> {
     let mut request_headers = HeaderMap::new();
     for (name, value) in headers {
         if matches!(
@@ -40,24 +60,26 @@ pub(super) async fn open(
         }
         let name: HeaderName = name
             .parse()
-            .map_err(|_| error("invalid Responses WebSocket header"))?;
+            .map_err(|_| ConnectError::Fatal(error("invalid Responses WebSocket header")))?;
         let value = HeaderValue::from_str(value)
-            .map_err(|_| error("invalid Responses WebSocket header"))?;
-        request_headers
-            .try_insert(name, value)
-            .map_err(|_| error("Responses WebSocket headers cannot be represented"))?;
+            .map_err(|_| ConnectError::Fatal(error("invalid Responses WebSocket header")))?;
+        request_headers.try_insert(name, value).map_err(|_| {
+            ConnectError::Fatal(error("Responses WebSocket headers cannot be represented"))
+        })?;
     }
     if !request_headers.contains_key("openai-beta") {
         request_headers
             .try_insert(
                 "openai-beta",
                 HeaderValue::from_static("responses_websockets=2026-02-06"),
             )
-            .map_err(|_| error("Responses WebSocket headers cannot be represented"))?;
+            .map_err(|_| {
+                ConnectError::Fatal(error("Responses WebSocket headers cannot be represented"))
+            })?;
     }
-    // One initial attempt, then five exponential retries. The caller's select
-    // owns cancellation and the model idle budget, including these sleeps. No
-    // response.create has been sent yet, so reconnecting cannot replay it.
+    // One initial attempt, then five exponential retries for transient handshake
+    // errors. Protocol upgrade rejections fail fast without burning retry sleeps.
+    // No response.create has been sent yet, so reconnecting cannot replay it.
     let mut last_failure = None;
     for attempt in 0..=5 {
         if attempt > 0 {
@@ -86,19 +108,26 @@ pub(super) async fn open(
         {
             Ok(Ok(socket)) => return Ok(socket),
             Ok(Err(maka_agent_ports::model::Error::LocalAuthorization(cause))) => {
-                return Err(super::super::Error::LocalAuthorization(cause));
+                return Err(ConnectError::Fatal(
+                    super::super::Error::LocalAuthorization(cause),
+                ));
             }
             Ok(Err(maka_agent_ports::model::Error::Cancelled)) => {
-                return Err(super::super::Error::Cancelled);
+                return Err(ConnectError::Fatal(super::super::Error::Cancelled));
             }
             Ok(Err(maka_agent_ports::model::Error::CleanupUnconfirmed)) => {
-                return Err(super::super::Error::CleanupUnconfirmed);
+                return Err(ConnectError::Fatal(super::super::Error::CleanupUnconfirmed));
+            }
+            Ok(Err(cause)) if is_upgrade_unsupported(&cause) => {
+                return Err(ConnectError::Unsupported(format!(
+                    "Responses WebSocket upgrade rejected before dispatch: {cause}"
+                )));
             }
             Ok(Err(cause)) => last_failure = Some(cause.to_string()),
             Err(cause) => last_failure = Some(cause.to_string()),
         }
     }
-    Err(super::super::Error::Interrupted(format!(
+    Err(ConnectError::Transient(format!(
         "Responses WebSocket handshake failed before dispatch: {}",
         last_failure.expect("six handshake attempts supplied their failure")
     )))
```

---

### Incident Patch 3: `6a3ba6d4` (2026-12-20)
**Commit Message**: fix(workbench,nsh): restrict text-to-file paste detection to terminal with text fallback (#8309)

* fix(workbench,nsh): restrict text-to-file paste detection to terminal with text fallback

- Reject leading // tokens, invalid UNC hosts, and malformed/query/fragment file:// URIs in nsh_core::platform::clipboard::files_from_text.
- Gate plain-text path interception in ComposerInput::handle_paste on the TerminalPastePaths engine context installed only by terminal-shell, so desktop and web plain-text pastes are never hijacked as file attachments while native OS file drops and clipboard file/image pastes continue unchanged.
- Carry fallbackText on terminal text-guessed path pastes and fall back to inserting the original text in uploads::select whenever any guessed path is unresolvable or does not exist on disk (including IntakeInput::Clipboard text).
- Emit a dismissible notice instead of a blocking failed upload row when IntakeInput::Paste fails before entering file upload, aligning existing-session pre-upload error presentation with new-session drafts.
- Add headless composer_paste tests and uploads::select / path_list regression tests.

Generated-by: Google Antigravity

* fix(nsh,wor

**File**: `packages/plugin-sdk/src/composer-view.ts` (modified, +3/-1)
```diff
@@ -120,11 +120,13 @@ export interface ComposerAttachmentTarget {
   id: string;
 }
 
-/** Native paste payload matching `RichEditorPastedFiles` (`RichEditorFile` entries). */
+/** Native paste payload matching `ComposerPastedFiles` (`RichEditorFile` entries). */
 export interface ComposerPaste {
   uris: string[];
   files: { name: string; mime: string; data: Uint8Array }[];
   tooLarge?: { name: string }[];
+  /** Original pasted text for terminal path-list guesses, inserted as text if paths do not exist. */
+  fallbackText?: string | null;
 }
 
 /**
```

**File**: `products/maka/terminal-shell/src/terminal.rs` (modified, +6/-3)
```diff
@@ -290,9 +290,12 @@ pub(crate) fn run(
         activation.clear();
         driver.unpark();
     });
-    config.context = config.context.with(maka_workbench::Foreground(
-        presentation.activation.subscribe(),
-    ));
+    config.context = config
+        .context
+        .with(maka_workbench::Foreground(
+            presentation.activation.subscribe(),
+        ))
+        .with(maka_workbench::TerminalPastePaths);
     let setup = prepare_setup(&presentation, size, mode)?;
     output.submit([setup])?;
     let mut input = None;
```

**File**: `products/maka/terminal-shell/tests/real_host/desktop_new_session.rs` (modified, +4/-2)
```diff
@@ -131,7 +131,8 @@ impl Desktop {
         config.context = config
             .context
             .with(bindings.reload())
-            .with(maka_workbench::Foreground(receiver));
+            .with(maka_workbench::Foreground(receiver))
+            .with(maka_workbench::TerminalPastePaths);
         let wake = Arc::new(Notify::new());
         let notification = wake.clone();
         let frame = Arc::new(Mutex::new(None));
@@ -704,7 +705,8 @@ impl Desktop {
         config.context = config
             .context
             .with(self.bindings.reload())
-            .with(maka_workbench::Foreground(receiver));
+            .with(maka_workbench::Foreground(receiver))
+            .with(maka_workbench::TerminalPastePaths);
         config.environment.color_scheme = appearance.resolve(config.environment.color_scheme);
         self.host = config.host.clone();
         self.platform.load_with_config(config);
```

**File**: `products/maka/web-nsh/src/lib/sessionOperations.ts` (modified, +1/-0)
```diff
@@ -115,6 +115,7 @@ export type WebIntakeInput =
       kind: 'paste';
       uris: string[];
       files: { name: string; mime: string; data: Uint8Array }[];
+      fallbackText?: string | null;
       tooLarge?: { name: string }[];
     }
   | { kind: 'files'; paths: string[] };
```

**File**: `products/maka/web-nsh/src/webComponents.tsx` (modified, +1/-0)
```diff
@@ -62,6 +62,7 @@ export type ComposerPastePayload = {
   uris: string[];
   files: { name: string; mime: string; data: Uint8Array }[];
   tooLarge?: { name: string }[];
+  fallbackText?: string | null;
 };
 
 export type ComposerInputRef = {
```

**File**: `products/maka/workbench/app/composerPaste.ts` (modified, +1/-0)
```diff
@@ -222,6 +222,7 @@ export function createComposerPaste<Owner extends PasteOwner>(options: {
           kind: 'paste',
           uris: event.uris,
           files: event.files,
+          ...(typeof event.fallbackText === 'string' ? { fallbackText: event.fallbackText } : {}),
           ...(unread.length > 0 ? { tooLarge: unread } : {}),
         });
         if (!('sessionId' in target.owner) && unread.length > 0) {
```

**File**: `products/maka/workbench/src/bindings/uploads.rs` (modified, +150/-24)
```diff
@@ -43,6 +43,7 @@ pub enum IntakeInput {
     Paste {
         uris: Vec<String>,
         files: Vec<RichEditorFile>,
+        fallback_text: Option<String>,
     },
     Files {
         paths: Vec<String>,
@@ -62,7 +63,7 @@ impl Arg for IntakeInput {
             let file = <RichEditorFile as JsValue>::ts_type(types);
             format!(
                 "export type ComposerIntake = {{ kind: 'clipboard' }} | \
-                 {{ kind: 'paste'; uris: string[]; files: {file}[] }} | \
+                 {{ kind: 'paste'; uris: string[]; files: {file}[]; fallbackText?: string | null; tooLarge?: {{ name: string }}[] }} | \
                  {{ kind: 'files'; paths: string[] }};"
             )
         })
@@ -73,7 +74,7 @@ impl Arg for IntakeInput {
         let kind = <IntakeKind as JsValue>::from_js(kind.get())?;
         let fields: &[&str] = match kind {
             IntakeKind::Clipboard => &["kind"],
-            IntakeKind::Paste => &["kind", "uris", "files"],
+            IntakeKind::Paste => &["kind", "uris", "files", "fallbackText", "tooLarge"],
             IntakeKind::Files => &["kind", "paths"],
         };
         for key in value.keys()? {
@@ -86,6 +87,9 @@ impl Arg for IntakeInput {
             IntakeKind::Paste => Ok(Self::Paste {
                 uris: <Vec<String> as JsValue>::from_js(value.field("uris")?.get())?,
                 files: <Vec<RichEditorFile> as JsValue>::from_js(value.field("files")?.get())?,
+                fallback_text: <Option<String> as JsValue>::from_js(
+                    value.field("fallbackText")?.get(),
+                )?,
             }),
             IntakeKind::Files => Ok(Self::Files {
                 paths: <Vec<String> as JsValue>::from_js(value.field("paths")?.get())?,
@@ -545,6 +549,58 @@ impl SelectedFile {
     }
 }
 
+enum PathProbe {
+    Missing,
+    File,
+    Dir,
+}
+
+fn probe_path(path: &std::path::Path) -> PathProbe {
+    match std::fs::metadata(path) {
+        Ok(meta) if meta.is_dir() => PathProbe::Dir,
+        Ok(_) => PathProbe::File,
+        Err(error)
+            if matches!(
+                error.kind(),
+                std::io::ErrorKind::NotFound | std::io::ErrorKind::NotADirectory
+            ) =>
+        {
+            PathProbe::Missing
+        }
+        Err(_) => PathProbe::File,
+    }
+}
+
+fn pasted_text_paths(
+    paths: Vec<String>,
+    fallback_text: String,
+) -> Result<Selection<SelectedFile>, String> {
+    let Ok(resolved) = crate::attachment_paths::resolve(&paths) else {
+        return Ok(Selection::Text(fallback_text));
+    };
+    let mut has_dir = false;
+    for path in &resolved {
+        match probe_path(path) {
+            PathProbe::Missing => return Ok(Selection::Text(fallback_text)),
+            PathProbe::Dir => has_dir = true,
+            PathProbe::File => {}
+        }
+    }
+    if has_dir {
+        return resolved
+            .iter()
+            .map(|path| {
+                path.to_str()
+                    .ok_or_else(|| "The pasted path is not valid Unicode".to_owned())
+            })
+            .collect::<Result<Vec<_>, _>>()
+            .map(|joined| Selection::Text(joined.join("\n")));
+    }
+    Ok(Selection::Files(
+        paths.into_iter().map(SelectedFile::Path).collect(),
+    ))
+}
+
 /// Interpret the source once, before either staging or uploading its files.
 /// All path checks and system clipboard reads run on a blocking worker.
 fn select(input: IntakeInput) -> Result<Selection<SelectedFile>, String> {
@@ -561,13 +617,21 @@ fn select(input: IntakeInput) -> Result<Selection<SelectedFile>, String> {
         IntakeInput::Files { paths } => Ok(Selection::Files(
             paths.into_iter().map(SelectedFile::Path).collect(),
         )),
-        IntakeInput::Paste { uris, files } => {
+        IntakeInput::Paste {
+            uris,
+            files,
+            fallback_text,
+        } => {
             if uris.is_empty() {
                 Ok(Selection::Files(
                     files.into_iter().map(SelectedFile::Bytes).collect(),
                 ))
             } else if files.is_empty() {
-                pasted_paths(uris)
+                if let Some(fallback) = fallback_text {
+                    pasted_text_paths(uris, fallback)
+                } else {
+                    pasted_paths(uris)
+                }
             } else if let Some(text) = crate::attachment_paths::pasted_directories(&uris)? {
                 Ok(Selection::Text(text))
             } else {
@@ -586,7 +650,7 @@ fn select(input: IntakeInput) -> Result<Selection<SelectedFile>, String> {
             }
             crate::clipboard::Selection::Text(text) => {
                 if let Some(paths) = nsh_core::platform::clipboard::files_from_text(&text) {
-                    pasted_paths(paths)
+                    pasted_text_paths(paths, text)
                 } else {
                     Ok(Selection::Text(text))
                 }
@@ -638,32 +702,29 @@ im
```

**File**: `products/maka/workbench/src/composer_input.rs` (modified, +33/-8)
```diff
@@ -36,8 +36,8 @@ use nsh_base::rich_editor::{
         TransactionOrigin,
     },
     view::{
-        EditorSession, NodeView, NodeViewCx, NodeViews, RichEditorEvent, RichEditorPastedFiles,
-        RichEditorStyles, rich_editor,
+        EditorSession, NodeView, NodeViewCx, NodeViews, RichEditorEvent, RichEditorFile,
+        RichEditorPastedFiles, RichEditorStyles, RichEditorUnreadFile, rich_editor,
     },
 };
 use nsh_core::{
@@ -246,7 +246,17 @@ pub(crate) enum ComposerInputEvent {
     Focus,
     Blur,
     #[args(event)]
-    PasteFiles(RichEditorPastedFiles),
+    PasteFiles(ComposerPastedFiles),
+}
+
+#[derive(Clone, Debug, Default, PartialEq, JsObject)]
+pub(crate) struct ComposerPastedFiles {
+    pub files: Vec<RichEditorFile>,
+    pub too_large: Vec<RichEditorUnreadFile>,
+    pub uris: Vec<String>,
+    pub text: String,
+    pub html: String,
+    pub fallback_text: Option<String>,
 }
 
 #[derive(Clone, Debug, Default, PartialEq, JsObject)]
@@ -370,6 +380,7 @@ impl NodeView for ReferenceView {
 struct ComposerBehavior {
     props: ComposerInputProps,
     events: Events,
+    terminal_paste_paths: bool,
 }
 
 impl PluginSpec for ComposerBehavior {
@@ -457,13 +468,18 @@ impl PluginSpec for ComposerBehavior {
         dispatch: &mut dyn FnMut(Transaction),
     ) -> bool {
         let text = model::fragment_source(&slice.content);
-        if self.props.paste_files.get_untracked()
+        if self.terminal_paste_paths
+            && self.props.paste_files.get_untracked()
             && let Some(uris) = nsh_core::platform::clipboard::files_from_text(&text)
         {
             self.events.flush_state(state);
-            let mut paste = RichEditorPastedFiles::default();
-            paste.uris = uris;
-            self.events.cx.emit(ComposerInputEvent::PasteFiles(paste));
+            self.events
+                .cx
+                .emit(ComposerInputEvent::PasteFiles(ComposerPastedFiles {
+                    uris,
+                    fallback_text: Some(text),
+                    ..Default::default()
+                }));
             return true;
         }
         let projection = model::Projection::new(state.doc());
@@ -574,10 +590,12 @@ pub(crate) fn ComposerInput(
         })),
         cx,
     };
+    let terminal_paste_paths = engine_context::<crate::TerminalPastePaths>().is_some();
     let plugins: Vec<Plugin> = vec![
         Arc::new(ComposerBehavior {
             props,
             events: events.clone(),
+            terminal_paste_paths,
         }),
         Arc::new(markdown::Formatting::new(
             props.read_only,
@@ -669,7 +687,14 @@ pub(crate) fn ComposerInput(
         .on_blur(move || cx.emit(ComposerInputEvent::Blur))
         .on_paste_files(move |event: &RichEditorPastedFiles| {
             paste_events.flush_state(&pasted.state());
-            cx.emit(ComposerInputEvent::PasteFiles(event.clone()))
+            cx.emit(ComposerInputEvent::PasteFiles(ComposerPastedFiles {
+                files: event.files.clone(),
+                too_large: event.too_large.clone(),
+                uris: event.uris.clone(),
+                text: event.text.clone(),
+                html: event.html.clone(),
+                fallback_text: None,
+            }))
         })
 }
 
```

#### Recent Merged Pull Requests:
- **PR #8370** (2026-12-21): feat(relay): stateless peer-bound scoped relay grants (mrg1) (@M4n5ter)
- **PR #8369** (2026-12-21): fix(discovery,workbench): fall back to native API model for external executors and add detail model-change shortcut (@ARE404)
- **PR #8368** (2026-12-21): fix(remote): keep Built-in ServerDefault active alongside authenticated Public Relays (@M4n5ter)
- **PR #8367** (2026-12-21): fix(workbench): format attachment status error codes through errorText (@ARE404)
- **PR #8366** (2026-12-21): fix(stage-browser,host-runtime): export JS Host service paths and surface host ensure stderr (@M4n5ter)
- **PR #8364** (2026-12-21): fix(workbench): remove defensive disclaimer copy and empty plugin config cards (@M4n5ter)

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

## X. computer-use): fix browser DOM snapshot, download classification, attach+navigat

**RULE**:
When implementing operations in `platform/computer-use/src/browser.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/maka. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f0447564`: computer-use): fix browser DOM snapshot, download classification, attach+navigate, and eval_js errors. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `platform/computer-use/src/browser.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        if matches!(reference, TabReference::Mention { .. }) {
            return Err(failed("tab mentions require a connected client provider"));
        }
                    TabReference::Mention { .. } => unreachable!(),
        if matches.is_empty() {
            let label = match &reference {
                TabReference::Id(id) => {
                    format!("Tab '{id}' not found; choose an exact ID from tabs.list")
                }
                TabReference::Url { url } => {
                    format!("Tab with URL '{url}' not found; choose an exact ID from tabs.list")
                }
                TabReference::Mention { .. } => unreachable!(),
            };
            return Err(failed(label));
        }
        if matches.len() > 1 {
                self.cleanup_downloads().await?;
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                    TabReference::Mention { .. } => {
                        return Err(failed("tab mentions require a connected client provider"));
                    }
        if matches.len() != 1 {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f0447564` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
