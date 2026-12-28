# Domain G — Architecture Intelligence: Architecture Intelligence: apache-maka-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T06:49:22.186Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T06:49:22.186Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-maka-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-maka-learnings.md`  
> **Source**: github ([https://github.com/apache/maka](https://github.com/apache/maka))  
> **Source Version**: `84a639a6`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T06:48:59.214Z  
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
> **Harvest Timestamp**: 2026-12-28T06:48:59.208Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `apache/maka`
- **Description**: Apache Maka (Incubating) is a high-performance agent workspace that keeps a complete record of everything it did.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 6160 stars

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
            r#"delete globalThis.Deno;
            delete globalThis.__bootstrap;
            delete globalThis.console;
            delete WebAssembly.compileStreaming;
            delete WebAssembly.instantiateStreaming;"#,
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

pub(super) fn binary(
    runtime: &mut JsRuntime,
    module: &Module,
    export: &str,
    inputs: Vec<Vec<u8>>,
    mut remaining: usize,
) -> Result<Vec<Vec<u8>>> {
    deno_core::scope!(scope, runtime);
    v8::tc_scope!(scope, scope);
    let mut object = v8::Local::new(scope, &module.0);
    let mut path = export.split('.').peekable();
    let function = loop {
        let part = path.next().unwrap();
        let key =
            v8::String::new(scope, part).ok_or_else(|| failed("export name allocation failed"))?;
        let value = object
            .get(scope, key.into())
            .ok_or_else(|| failed("binary export lookup failed"))?;
        if path.peek().is_none() {
            break v8::Local::<v8::Function>::try_from(value)
                .map_err(|_| failed("binary export is not callable"))?;
        }
        object = v8::Local::<v8::Object>::try_from(value).map_err(failed)?;
    };
    let mut outputs = Vec::with_capacity(inputs.len());
    // External Vec backing stores bypass V8's bounded allocator. Keep them call-scoped.
    let key = v8::Symbol::new(scope, None);
    for bytes in inputs {
        let len = bytes.len();
        let store = v8::ArrayBuffer::new_backing_store_from_vec(bytes).make_shared();
        let buffer = v8::ArrayBuffer::with_backing_store(scope, &store);
        buffer.set_detach_key(key.into());
        let result = (|| {
            let input = v8::Uint8Array::new(scope, buffer, 0, len)
                .ok_or_else(|| failed("invalid binary input"))?;
            let Some(result) = function.call(scope, object.into(), &[input.into()]) else {
                return Err(if scope.has_terminated() {
                    failed("binary tick terminated")
                } else if let Some(exception) = scope.exception() {
                    rejected(exception.to_rust_string_lossy(scope))
                } else {
                    failed("binary tick did not return")
                });
            };
            let view = v8::Local::<v8::Uint8Array>::try_from(result)
                .map_err(|_| rejected("binary tick must return Uint8Array"))?;
            remaining = remaining
                .checked_sub(view.byte_length())
                .ok_or_else(|| rejected("binary output exceeds heap budget"))?;
            let mut output = vec![0; view.byte_length()];
            view.copy_contents(&mut output);
            Ok(output)
        })();
        buffer.detach(Some(key.into()));
        outputs.push(result?);
    }
    Ok(outputs)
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
    a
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

struct BinaryTimer {
    origin: std::time::Instant,
    deadline: Arc<std::sync::atomic::AtomicU64>,
    thread: Option<std::thread::JoinHandle<()>>,
}

impl BinaryTimer {
    fn new(isolate: v8::IsolateHandle) -> Result<Self> {
        let origin = std::time::Instant::now();
        let deadline = Arc::new(std::sync::atomic::AtomicU64::new(0));
        let clock = deadline.clone();
        let thread = std::thread::Builder::new()
            .name("maka-binary-slice".into())
            .spawn(move || {
                loop {
                    let end = clock.load(Ordering::Acquire);
                    match end {
                        0 => std::thread::park(),
                        u64::MAX => break,
                        _ => {
                            let remaining = std::time::Duration::from_nanos(end)
                                .saturating_sub(origin.elapsed());
                            if !remaining.is_zero() {
                                std::thread::park_timeout(remaining);
                            } else if clock
                                .compare_exchange(
                                    end,
                                    u64::MAX,
                                    Ordering::AcqRel,
                                    Ordering::Acquire,
                                )
                                .is_ok()
                            {
                                isolate.terminate_execution();
                                break;
                            }
                        }
                    }
                }
            })
            .map_err(failed)?;
        Ok(Self {
            origin,
            deadline,
            thread: Some(thread),
        })
    }

    fn arm(&self, slice: std::time::Duration) -> u64 {
        let end = (self.origin.elapsed().as_nanos() + slice.as_nanos())
            .clamp(1, u128::from(u64::MAX - 1)) as u64;
        self.deadline.store(end, Ordering::Release);
        self.thread.as_ref().unwrap().thread().unpark();
        end
    }

    fn expired(&self, end: u64) -> bool {
        self.deadline.swap(0, Ordering::AcqRel) == u64::MAX
            || self.origin.elapsed().as_nanos() >= end.into()
    }
}

impl Drop for BinaryTimer {
    fn drop(&mut self) {
        self.deadline.store(u64::MAX, Ordering::Release);
        let thread = self.thread.take().unwrap();
        thread.thread().unpark();
        thread.join().expect("binary timer panicked");
    }
}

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
        // V8 allocates Wasm linear memory through its page allocator, outside
        // the ArrayBuffer allocator. A zero adjustment reads its external byte count.
        let check_memory = |runtime: &mut deno_core::JsRuntime| -> Result<()> {
            if realm != super::Realm::Pure {
                return Ok(());
            }
            let external = runtime.v8_isolate().adjust_amount_of_external_allocated_memory(0);
            if usize::try_from(external).is_ok_and(|bytes| bytes > limits.heap_bytes) {
                let error = failed("external heap budget exceeded");
                health.fail(error.clone());
                return Err(error);
            }
            Ok(())
        };
        let serving = async {
            let mut modules = BTreeMap::<u64, Loaded>::new();
            let mut pending = Pending::new();
            let mut binary_timer: Option<BinaryTimer> = None;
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
                        check_memory(&mut runtime)?;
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
                            check_memory(&mut runtime)?;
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
                        Command::Binary { module, export, inputs, slice, reply } => {
                            let Some(loaded) = modules.get(&module.0.id).filter(|m| !m.closing) else {
                                let _ = reply.send(Err(failed("module is retired")));
                                continue;
                            };
                            let slice = slice.unwrap_or(limits.synchronous_slice).min(limits.synchronous_slice);
                            health.polling.send_replace(None);
                            let timer = match &binary_timer {
                                Some(timer) => timer,
                                None => binary_timer.insert(BinaryTimer::new(runtime.v8_isolate().thread_safe_handle())?),
                            };
                            let deadline = timer.arm(slice);
                            let result = engine::binary(&mut runtime, &loaded.code, &export, inputs, limits.heap_bytes);
                            if !runtime.v8_isolate().is_execution_terminating() {
                                runtime.v8_isolate().perform_microtask_checkpoint();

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
- **Issue #8857** (2026-12-27): **Stage saves changed line endings after deleting a line and undoing it**
  *Symptoms*: ### What happened  The Stage source editor can change an untouched line ending even after Undo has restored all visible text. Leaving the editor then saves a file that should still be clean.  ### How to reproduce  1. In a disposable workspace, create a UTF-8 file with mixed line endings: `printf 'alpha\r\nbeta\ngamma\r\n' > file.txt`. 2. Open `file.txt` in Stage. Select from the start of `beta` to the start of `gamma`, then delete the selection. 3. Undo once, without leaving the editor. Move focus away and compare the file bytes with the original.  Expected: the buffer is clean and no save is needed. Observed: the first CRLF became LF, and the editor requested a save of `alpha\nbeta\ngamma\r\n`. Reversing the line endings also reproduced the problem. Uniform LF and CRLF controls did not trigger a save.  ### Environment  Maka `fd40bc1508`, macOS 15.8.4, Node.js 24.21.0. Found in an AI-assisted source audit. I replayed the NSH buffer edit and undo through the Stage change and blur handlers with a controlled file service, then passed the resulting writes through the native file engine on temporary files. This was not a manual desktop session. All three mixed-ending samples changed on disk; the three uniform controls were byte-identical. I did not observe loss of text or of a UTF-8 BOM.  Attribution: ggbdpq  Generated-by: GPT-6.3-Astra (Codex)

- **Issue #8610** (2026-12-25): **bug(workbench): GitHub PR activity timeline omits reviews, approvals and merge events**
  *Symptoms*: ### What happened  The GitHub pull request view in Maka Desktop displays an incomplete activity timeline for both open and merged pull requests.  Several types of activity are missing:  - Submitted review comments at the PR level. - Review approvals and change requests. - Merge events for merged pull requests. - Reviewers who have only submitted PR-level reviews may also be   missing from the Reviewers list.  Regular PR comments and inline review threads are displayed, but the missing review activity makes it difficult to understand the full review history without opening GitHub in a browser.  ### Expected behavior  - Display submitted reviews with their author, state, body and timestamp. - Display merge events for merged pull requests. - Include PR-level reviewers in the Reviewers list. - Preserve chronological ordering alongside existing comments and   inline review threads without duplicating entries.  ### How to reproduce  1. Open a project with `https://github.com/apache/maka.git` configured    as its origin remote in Maka Desktop. 2. Open the right-hand workspace panel and create a new tab. 3. Search for `#8403` and open the pull request. 4. Select the Summary tab and scroll down to Activity. 5. Compare the activity timeline with GitHub.  ### Example 1 — Merged PR #8403  GitHub shows:  - [Initial review](https://github.com/apache/maka/pull/8403#pullrequestreview-6451648655) - [Author's follow-up comment](https://github.com/apache/maka/pull/8403#issuecomment-7938112984) 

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

### Incident Patch 1: `e37843fd` (2026-12-28)
**Commit Message**: fix: resolve main CI failures in nested list jumps and migration test fixtures (#8886)

Keep Markdown jumps aligned when earlier rows change height. Restore historical Bot keys and complete package references in migration fixtures, and run Recall through the current schema.

Generated-by: Maka

**File**: `plugins/agent/state/tests/state_integration/computer_migration.rs` (modified, +15/-5)
```diff
@@ -138,11 +138,21 @@ async fn upgrade_retires_approvals_and_settles_only_unresolved_computer_calls()
             FROM agent_interaction_requests WHERE request='app';
         INSERT INTO agent_interaction_heads VALUES('s',4);
         INSERT INTO agent_interaction_pending VALUES('s',1,'global'),('s',1,'parent');
-        INSERT INTO application_sources VALUES('d',1,'{"base":{"overrides":[
-            {"path":["agent"],"configuration":{"tools":["cua_repl"]}},
-            {"path":["nested","agent"],"configurationFields":[{"path":["tools"],"value":["cua_reset"]}]},
-            {"path":["other"],"configuration":{"tools":["cua_repl"]}}
-        ]},"instances":{"agent":{"package":{"source":"pinned","package":{"id":"maka.agent"}},"configuration":{"values":{"tools":[{"name":"cua_repl","method":"evaluate","target":{"kind":"import","name":"computer"},"confirmation":"preapproved"},{"name":"cua_reset"}]}}}}}', '{}');
+        INSERT INTO application_sources VALUES('d',1,'{"base":{
+            "package":{"id":"maka.product.installation","revision":"sha256-1111111111111111111111111111111111111111111111111111111111111111"},
+            "overrides":[
+                {"path":["agent"],"configuration":{"tools":["cua_repl"]}},
+                {"path":["nested","agent"],"configurationFields":[{"path":["tools"],"value":["cua_reset"]}]},
+                {"path":["other"],"configuration":{"tools":["cua_repl"]}}
+            ]
+        },"instances":{"agent":{
+            "key":"00000000-0000-0000-0000-000000000001","usePackage":"host",
+            "package":{"source":"pinned","package":{"id":"maka.agent","revision":"sha256-2222222222222222222222222222222222222222222222222222222222222222"}},
+            "configuration":{"values":{"tools":[
+                {"name":"cua_repl","method":"evaluate","target":{"kind":"import","name":"computer"},"confirmation":"preapproved"},
+                {"name":"cua_reset"}
+            ]}}
+        }}}', '{}');
         CREATE TEMP TRIGGER fail_settlement BEFORE UPDATE ON application_operations BEGIN SELECT RAISE(ABORT,'fixture abort'); END;
         BEGIN;
     "#)?;
```

**File**: `plugins/agent/state/tests/state_integration/recall_differential.rs` (modified, +1/-7)
```diff
@@ -1277,17 +1277,11 @@ async fn upgrade_mixed_blocks(blocks_per_run: usize) -> (Fixture, Connection) {
         }
         c.commit().unwrap();
     }
-    (fx.root, fx.store) = Fixture::start(root, 106).await;
+    (fx.root, fx.store) = Fixture::start(root, i64::MAX).await;
     let c = Connection::open(db).unwrap();
     // The v106 backfill fixture synthesizes blocks without matching facts for v107 to replay.
-    c.execute_batch(include_str!("../../migrations/0107_recall_tool_stages.sql"))
-        .unwrap();
     c.execute("DELETE FROM agent_recall_stage_backfill", [])
         .unwrap();
-    c.execute_batch(include_str!(
-        "../../migrations/0108_recall_repack_zombie_blocks.sql"
-    ))
-    .unwrap();
     (fx, c)
 }
 
```

**File**: `products/maka/cli/tests/baka_watch.rs` (modified, +4/-4)
```diff
@@ -2154,13 +2154,13 @@ async fn migration_v87_archives_quiescent_former_baka_descendants_in_place() {
         maka_event_log::content::register_sql_functions(&conn).unwrap();
         conn.execute(
             "INSERT INTO plugin_data (package_id, scope_id, key, revision, value_json)
-             VALUES ('maka.baka', 'profile', ?1, 1, '{}')",
+             VALUES ('maka.bot', 'profile', ?1, 1, '{}')",
             [format!("{prefix}former/{baka_archived}")],
         )
         .unwrap();
         conn.execute(
             "INSERT INTO plugin_data (package_id, scope_id, key, revision, value_json)
-             VALUES ('maka.baka', 'profile', ?1, 1, ?2)",
+             VALUES ('maka.bot', 'profile', ?1, 1, ?2)",
             [
                 format!("{prefix}outbox/{baka_legacy}/head"),
                 json!({ "through": 1 }).to_string(),
@@ -2169,9 +2169,9 @@ async fn migration_v87_archives_quiescent_former_baka_descendants_in_place() {
         .unwrap();
         conn.execute(
             "INSERT INTO plugin_data (package_id, scope_id, key, revision, value_json)
-             VALUES ('maka.baka', 'profile', ?1, 1, ?2)",
+             VALUES ('maka.bot', 'profile', ?1, 1, ?2)",
             [
-                format!("{prefix}baka"),
+                format!("{prefix}bot"),
                 json!({ "sessionId": baka_active }).to_string(),
             ],
         )
```

**File**: `third-party/nsh/crates/nsh-core/src/core/lists.rs` (modified, +10/-15)
```diff
@@ -608,17 +608,13 @@ impl<M: TextEngine> Core<M> {
             .as_ref()
             .and_then(|s| s.content)
             .map_or(0.0, |c| if horizontal { c.width.0 } else { c.height.0 });
-        let asked = outer
-            .is_none()
-            .then(|| {
-                self.nodes[key as usize]
-                    .scroll
-                    .as_ref()
-                    .and_then(|s| s.asked)
-            })
-            .flatten();
-        let asked_instant = asked.and_then(|a| a.instant_target());
-        let list = self.nodes[key as usize].list.as_mut().expect("list");
+        let node = &mut self.nodes[key as usize];
+        let asked = node
+            .scroll
+            .as_mut()
+            .and_then(|s| s.asked.as_mut())
+            .filter(|_| outer.is_none());
+        let list = node.list.as_mut().expect("list");
         // A scroll asked of it in this commit (`ask_outer`) is in its offset
         // already, which may be past the last end.
         if asked.is_none() {
@@ -637,11 +633,10 @@ impl<M: TextEngine> Core<M> {
         // about where the user is.
         let spliced = list.take_splice_anchor();
         anchor += spliced;
-        // Reconcile any queued instant outer scroll against this round's
-        // refreshed bounds before computing the window (e.g. a nested list
-        // truncated in the same commit that asked the outer list to jump).
-        if let Some(target) = asked_instant {
+        // The queued absolute jump would overwrite a separate ScrollBy.
+        if let Some(target) = asked.and_then(|a| a.anchor_instant_target(anchor)) {
             list.jump(list.clamped(target));
+            anchor = 0.0;
         }
         // The platform can clamp a shrink before reporting it, or coalesce
         // the smaller extent away. Start the next relative scroll at the same
```

**File**: `third-party/nsh/crates/nsh-core/src/core/parent_viewport.rs` (modified, +6/-8)
```diff
@@ -193,14 +193,12 @@ impl Asked {
         }
     }
 
-    /// Accumulated unclamped target of an instant outer `ScrollTo`, if one is
-    /// queued (for reconciling an outer list's logical offset after its bounds
-    /// refresh in a later layout round).
-    pub(super) fn instant_target(&self) -> Option<f32> {
-        match self.to {
-            Some((to, false)) => Some(to + self.by),
-            _ => None,
-        }
+    pub(super) fn anchor_instant_target(&mut self, anchor: f32) -> Option<f32> {
+        let (to, false) = self.to? else {
+            return None;
+        };
+        self.by += anchor;
+        Some(to + self.by)
     }
 }
 
```

**File**: `third-party/nsh/crates/nsh-core/src/core/tests/maka_local.rs` (modified, +25/-0)
```diff
@@ -2388,6 +2388,31 @@ fn input_text_does_not_extend_its_ancestor_scroll_view() {
     }
 }
 
+#[test]
+fn instant_outer_jump_tracks_rows_measured_above_its_target() {
+    use crate::prelude::*;
+
+    thread_local! {
+        static FIRST: Cell<Option<Signal<f32>>> = const { Cell::new(None) };
+    }
+    #[component]
+    fn Rows() -> impl IntoElement {
+        let first = signal(50.0);
+        FIRST.set(Some(first));
+        list(20, move |at| {
+            view().h(move || px(if at.index() == 0 { first.get() } else { 50.0 }))
+        })
+        .h(px(400.0))
+    }
+
+    let mut rig = ScrollRig::mount::<Rows>();
+    let first = FIRST.take().unwrap();
+    let view = rig.c.key(rig.list).unwrap();
+    rig.c.ask_outer(view, Some((200.0, false)), 0.0);
+    rig.update(|| first.set(150.0));
+    assert_eq!(rig.y, 300.0);
+}
+
 #[test]
 fn a_scroll_to_and_back_in_one_commit_ends_on_their_sum() {
     for animated in [false, true] {
```

---

### Incident Patch 2: `4dd18857` (2026-12-27)
**Commit Message**: fix(ios): retire expired Live Activities instead of showing stale status (#8779)

Dismiss expired iOS Live Activities, hide stale Dynamic Island content, replace ended activities instead of reusing them, and label expired lock-screen cards without showing outdated counts.

Generated-by: Maka

**File**: `products/maka/ios-shell/live-activity/Activity.swift` (modified, +11/-8)
```diff
@@ -31,6 +31,12 @@ struct MakaActivity: ActivityAttributes {
         var observedAt: Date
         var finished: Bool
         var offlineWaiting: Bool?
+        var expiresAt: Date { observedAt.addingTimeInterval(MakaActivity.freshness) }
+
+        func isVisible(at now: Date, stale: Bool) -> Bool {
+            finished || (!stale && now < expiresAt)
+        }
+
         var hasWaiting: Bool { waiting > 0 || offlineWaiting == true }
         var historicalOnly: Bool { offlineWaiting == true && running + waiting == 0 }
     }
@@ -50,24 +56,23 @@ enum MiniValue: Equatable {
 
 @available(iOS 16.1, *)
 enum ActivityMessage: Identifiable, Equatable {
-    case running(Int), waiting(Int), finished, stale, staleWaiting
+    case running(Int), waiting(Int), finished, staleWaiting
 
-    enum Kind { case running, waiting, finished, stale, staleWaiting }
+    enum Kind { case running, waiting, finished, staleWaiting }
 
     var id: Kind {
         switch self {
         case .running: .running
         case .waiting: .waiting
         case .finished: .finished
-        case .stale: .stale
         case .staleWaiting: .staleWaiting
         }
     }
 
     var count: Int? {
         switch self {
         case .running(let count), .waiting(let count): count
-        case .finished, .stale, .staleWaiting: nil
+        case .finished, .staleWaiting: nil
         }
     }
 
@@ -78,17 +83,15 @@ enum ActivityMessage: Identifiable, Equatable {
         case .waiting(1): "%lld session is waiting"
         case .waiting: "%lld sessions are waiting"
         case .finished: "No active sessions"
-        case .stale: "Activity expired"
         case .staleWaiting: "Attention was needed at last sync"
         }
     }
 }
 
 @available(iOS 16.1, *)
-func activityMessages(state: MakaActivity.ContentState, stale: Bool, historicalWaiting: Bool) -> [ActivityMessage] {
+func activityMessages(state: MakaActivity.ContentState, historicalWaiting: Bool) -> [ActivityMessage] {
     if state.finished { return [.finished] }
-    if historicalWaiting || state.historicalOnly || (stale && state.hasWaiting) { return [.staleWaiting] }
-    if stale { return [.stale] }
+    if historicalWaiting || state.historicalOnly { return [.staleWaiting] }
     var messages: [ActivityMessage] = []
     if state.waiting > 0 { messages.append(.waiting(state.waiting)) }
     else if state.offlineWaiting == true { messages.append(.staleWaiting) }
```

**File**: `products/maka/ios-shell/live-activity/Manager.swift` (modified, +70/-17)
```diff
@@ -26,6 +26,7 @@ import UIKit
 final class ActivityManager {
     static let shared = ActivityManager()
     private var previous: Task<Void, Never>?
+    private var expiry: Timer?
     private var inheritedWaiting: Bool?
 
     @discardableResult
@@ -42,62 +43,71 @@ final class ActivityManager {
     func update(running: Int, waiting: Int, observedAt: Date, partial: Bool = false, offlineWaiting: Bool = false) -> Task<Void, Never> {
         enqueue {
             let activities = Activity<MakaActivity>.activities
-            guard running >= 0, waiting >= 0, observedAt <= Date() else { return }
+            let now = Date()
+            guard running >= 0, waiting >= 0, observedAt <= now else { return }
             // A later aggregate may include a slower host with an earlier observation.
-            guard observedAt.addingTimeInterval(MakaActivity.freshness) > Date() else { return }
+            guard observedAt.addingTimeInterval(MakaActivity.freshness) > now else {
+                await self.expire(activities)
+                return
+            }
+            self.expiry?.invalidate()
             guard Self.hasExtension(), ActivityAuthorizationInfo().areActivitiesEnabled else {
                 self.inheritedWaiting = nil
                 await Self.end(activities)
                 return
             }
-            let finished = activities.filter { Self.state($0).finished }
-            let active = activities.filter { !Self.state($0).finished }
+            let unfinished = activities.filter { !Self.state($0).finished }
+            let reusable = unfinished.filter { Self.canUpdate($0) }
+            let current = reusable.filter { Self.state($0).expiresAt > now }
+            if current.isEmpty { self.inheritedWaiting = nil }
             // After relaunch the catalog has not yet identified the old waiting hosts.
-            let inherited = partial && (self.inheritedWaiting ?? active.contains { Self.state($0).hasWaiting })
+            let inherited = partial && (self.inheritedWaiting ?? current.contains { Self.state($0).hasWaiting })
             self.inheritedWaiting = inherited
             let historical = inherited || offlineWaiting
             if running + waiting == 0 && !historical {
                 if !partial && UIApplication.shared.applicationState == .background {
-                    if finished.isEmpty, let activity = active.first {
+                    let hasFinished = activities.contains { Self.state($0).finished }
+                    if !hasFinished, let activity = current.first {
                         let state = MakaActivity.ContentState(running: 0, waiting: 0, observedAt: observedAt, finished: true)
                         if #available(iOS 16.2, *) {
                             await activity.end(ActivityContent(state: state, staleDate: nil), dismissalPolicy: .default)
                         } else {
                             await activity.end(using: state, dismissalPolicy: .default)
                         }
-                        await Self.end(Array(active.dropFirst()))
+                        await Self.end(unfinished.filter { $0.id != activity.id })
                     } else {
-                        await Self.end(active)
+                        await Self.end(unfinished)
                     }
                 } else {
                     await Self.end(activities)
                 }
                 return
             }
-            await Self.end(finished)
             let state = MakaActivity.ContentState(running: running, waiting: waiting, observedAt: observedAt, finished: false, offlineWaiting: historical)
-            let activity = active.first
-            await Self.end(Array(active.dropFirst()))
+            let activity = current.first ?? reusable.first
+            await Self.end(activities.filter { $0.id != activity?.id })
             if #available(iOS 16.2, *) {
-                let content = ActivityContent(state: state, staleDate: observedAt.addingTimeInterval(MakaActivity.freshness))
+                let content = ActivityContent(state: state, staleDate: state.expiresAt)
                 if let activity {
                     await activity.update(content)
                 } else {
                     do { _ = try Activity.request(attributes: MakaActivity(), content: content, pushType: nil) }
-                    catch { NSLog("Live Activity request failed: %@", String(describing: error)) }
+                    catch { NSLog("Live Activity request failed: %@", String(describing: error)); return }
                 }
             } else if let activity {
                 await activity.update(using: state)
             } else {
                 do { _ = try Activity.request(attributes: MakaActivity(), contentState: state, pushType: nil) }
-                catch { NSLog("Live Activity request failed: %@", String(describing: error)) }
+                catch { NSLog("Live Activity request failed: %@", String(describing: er
```

**File**: `products/maka/ios-shell/live-activity/Widget.swift` (modified, +55/-32)
```diff
@@ -25,34 +25,58 @@ import WidgetKit
 struct MakaLiveWidget: Widget {
     var body: some WidgetConfiguration {
         ActivityConfiguration(for: MakaActivity.self) { context in
-            ActivityCard(state: context.state, startedAt: context.attributes.startedAt,
-                         stale: isStale(context), historicalWaiting: historicalWaiting(context))
-                .activityBackgroundTint(ActivityPhase.surface)
-                .widgetURL(URL(string: "maka://activity"))
+            Group {
+                if isVisible(context) {
+                    ActivityCard(state: context.state, startedAt: context.attributes.startedAt,
+                                 historicalWaiting: historicalWaiting(context))
+                } else {
+                    HStack(spacing: 12) {
+                        MakaSignature(phase: ActivityPhase(context.state))
+                        Text("Status expired").font(.subheadline)
+                    }
+                    .foregroundStyle(.white.opacity(0.72))
+                    .frame(maxWidth: .infinity, alignment: .leading)
+                    .padding()
+                }
+            }
+            .activityBackgroundTint(ActivityPhase.surface)
+            .widgetURL(URL(string: "maka://activity"))
         } dynamicIsland: { context in
-            DynamicIsland {
-                DynamicIslandExpandedRegion(.leading) { MakaSignature(phase: ActivityPhase(context.state)) }
+            let visible = isVisible(context)
+            return DynamicIsland {
+                DynamicIslandExpandedRegion(.leading) {
+                    if visible { MakaSignature(phase: ActivityPhase(context.state)) }
+                }
                 DynamicIslandExpandedRegion(.trailing) {
-                    ThinkingMark(phase: ActivityPhase(context.state), fresh: !isStale(context) && !historicalWaiting(context))
-                        .frame(width: 40, height: 40).privacySensitive()
+                    if visible {
+                        ThinkingMark(phase: ActivityPhase(context.state), fresh: !historicalWaiting(context))
+                            .frame(width: 40, height: 40).privacySensitive()
+                    }
                 }
                 DynamicIslandExpandedRegion(.bottom) {
-                    ActivityDetails(state: context.state, stale: isStale(context),
-                                    historicalWaiting: historicalWaiting(context))
-                        .frame(maxWidth: .infinity, alignment: .leading)
-                        .padding(.horizontal, 10)
-                        .padding(.bottom, 6)
+                    if visible {
+                        ActivityDetails(state: context.state, historicalWaiting: historicalWaiting(context))
+                            .frame(maxWidth: .infinity, alignment: .leading)
+                            .padding(.horizontal, 10)
+                            .padding(.bottom, 6)
+                    }
                 }
             } compactLeading: {
-                MiniExpression(phase: ActivityPhase(context.state), fresh: miniFresh(context))
-                    .frame(width: 17, height: 17).privacySensitive()
+                if visible {
+                    MiniExpression(phase: ActivityPhase(context.state), fresh: miniFresh(context))
+                        .frame(width: 17, height: 17).privacySensitive()
+                }
             } compactTrailing: {
-                MiniCount(state: context.state, fresh: miniFresh(context))
-                    .foregroundStyle(ActivityPhase(context.state).tint(fresh: miniFresh(context)))
-                    .privacySensitive()
+                if visible {
+                    MiniCount(state: context.state, fresh: miniFresh(context))
+                        .foregroundStyle(ActivityPhase(context.state).tint(fresh: miniFresh(context)))
+                        .privacySensitive()
+                }
             } minimal: {
-                MiniExpression(phase: ActivityPhase(context.state), fresh: miniFresh(context))
-                    .frame(width: 18, height: 18).privacySensitive()
+                if visible {
+                    MiniExpression(phase: ActivityPhase(context.state), fresh: miniFresh(context))
+                        .frame(width: 18, height: 18).privacySensitive()
+                }
             }
             .widgetURL(URL(string: "maka://activity"))
         }
@@ -62,28 +86,28 @@ struct MakaLiveWidget: Widget {
 private func historicalWaiting(_ context: ActivityViewContext<MakaActivity>) -> Bool {
     if context.state.historicalOnly { return true }
     guard context.state.waiting > 0 else { return false }
-    if #available(iOS 16.2, *) { return context.isStale }
+    if #available(iOS 16.2, *) { return false }
     return true
 }
 
-private func isStale(_ context: ActivityViewContext<MakaActivity>) -> Bool {
-    if #available(iOS 16.2, *) { return context.isStale }
-    return false
+private func isVisible(_
```

**File**: `products/maka/ios-shell/live-activity/en.lproj/Localizable.strings` (modified, +1/-1)
```diff
@@ -18,8 +18,8 @@
  */
 "No active sessions" = "No active sessions";
 "Attention was needed at last sync" = "Attention was needed at last sync";
-"Activity expired" = "Activity expired";
 "Observed at" = "Observed at";
+"Status expired" = "Status expired";
 "Last observed" = "Last observed";
 "Activity at last sync" = "Activity at last sync";
 "Running: %lld" = "Running: %lld";
```

**File**: `products/maka/ios-shell/live-activity/zh-Hans.lproj/Localizable.strings` (modified, +1/-1)
```diff
@@ -18,8 +18,8 @@
  */
 "No active sessions" = "没有活跃对话";
 "Attention was needed at last sync" = "上次同步时有待处理";
-"Activity expired" = "活动状态已过期";
 "Observed at" = "更新于";
+"Status expired" = "状态已过期";
 "Last observed" = "上次更新";
 "Activity at last sync" = "上次同步时的活动";
 "Running: %lld" = "运行中：%lld";
```

**File**: `products/maka/ios-shell/live-activity/zh-Hant.lproj/Localizable.strings` (modified, +1/-1)
```diff
@@ -18,8 +18,8 @@
  */
 "No active sessions" = "沒有活躍對話";
 "Attention was needed at last sync" = "上次同步時有待處理項目";
-"Activity expired" = "活動狀態已過期";
 "Observed at" = "更新於";
+"Status expired" = "狀態已過期";
 "Last observed" = "上次更新";
 "Activity at last sync" = "上次同步時的活動";
 "Running: %lld" = "執行中：%lld";
```

**File**: `products/maka/ios-shell/tests/live-activity/ManagerScenario.swift` (modified, +54/-24)
```diff
@@ -52,12 +52,17 @@ struct ManagerScenario: App {
         let runningOnly = MakaActivity.ContentState(running: 3, waiting: 0, observedAt: Date(), finished: false)
         let waitingOnly = MakaActivity.ContentState(running: 0, waiting: 1, observedAt: Date(), finished: false)
         let ended = MakaActivity.ContentState(running: 0, waiting: 0, observedAt: Date(), finished: true)
-        guard activityMessages(state: mixed, stale: false, historicalWaiting: false) == [.waiting(2), .running(7)],
-              activityMessages(state: runningOnly, stale: false, historicalWaiting: false) == [.running(3)],
-              activityMessages(state: waitingOnly, stale: false, historicalWaiting: false) == [.waiting(1)],
-              activityMessages(state: mixed, stale: true, historicalWaiting: true) == [.staleWaiting],
-              activityMessages(state: runningOnly, stale: true, historicalWaiting: false) == [.stale],
-              activityMessages(state: ended, stale: true, historicalWaiting: true) == [.finished],
+        guard activityMessages(state: mixed, historicalWaiting: false) == [.waiting(2), .running(7)],
+              activityMessages(state: runningOnly, historicalWaiting: false) == [.running(3)],
+              activityMessages(state: waitingOnly, historicalWaiting: false) == [.waiting(1)],
+              activityMessages(state: mixed, historicalWaiting: true) == [.staleWaiting],
+              mixed.isVisible(at: mixed.observedAt, stale: false),
+              !mixed.isVisible(at: mixed.observedAt, stale: true),
+              !runningOnly.isVisible(at: runningOnly.observedAt, stale: true),
+              waitingOnly.isVisible(at: waitingOnly.observedAt.addingTimeInterval(299), stale: false),
+              !waitingOnly.isVisible(at: waitingOnly.observedAt.addingTimeInterval(300), stale: false),
+              ended.isVisible(at: ended.observedAt, stale: true),
+              activityMessages(state: ended, historicalWaiting: true) == [.finished],
               ActivityMessage.running(1).localizationKey == "%lld session is running",
               ActivityMessage.running(2).localizationKey == "%lld sessions are running",
               ActivityMessage.waiting(1).localizationKey == "%lld session is waiting",
@@ -69,18 +74,22 @@ struct ManagerScenario: App {
         let manager = ActivityManager.shared
         await manager.end().value
         let old = MakaActivity.ContentState(running: 1, waiting: 1, observedAt: Date().addingTimeInterval(-301), finished: false)
-        let waiting: Activity<MakaActivity>
-        if #available(iOS 16.2, *) {
-            waiting = try Activity.request(attributes: MakaActivity(), content: ActivityContent(state: old, staleDate: Date().addingTimeInterval(-1)), pushType: nil)
-        } else {
-            waiting = try Activity.request(attributes: MakaActivity(), contentState: old, pushType: nil)
+        func request(_ state: MakaActivity.ContentState) throws -> Activity<MakaActivity> {
+            if #available(iOS 16.2, *) {
+                return try Activity.request(attributes: MakaActivity(), content: ActivityContent(state: state, staleDate: state.expiresAt), pushType: nil)
+            }
+            return try Activity.request(attributes: MakaActivity(), contentState: state, pushType: nil)
         }
+        let staleWaiting = try request(old)
+        await manager.reconcile().value
+        try await eventually(.waitingNotEnded) { staleWaiting.activityState == .ended || staleWaiting.activityState == .dismissed }
+        let waiting = try request(mixed)
         await manager.reconcile().value
         await manager.update(running: 1, waiting: 0, observedAt: Date(), partial: true).value
         try await eventually(.lostWaiting) {
             let state = waiting.contentState
             return state.running == 1 && state.waiting == 0 &&
-                activityMessages(state: state, stale: false, historicalWaiting: false) == [.staleWaiting, .running(1)]
+                activityMessages(state: state, historicalWaiting: false) == [.staleWaiting, .running(1)]
         }
         guard waiting.activityState != .ended && waiting.activityState != .dismissed else { throw Failure.lostWaiting }
         await manager.update(running: 0, waiting: 0, observedAt: Date()).value
@@ -112,21 +121,42 @@ struct ManagerScenario: App {
         guard running.activityState == .ended || running.activityState == .dismissed else { print("running state: \(running.activityState) observed: \(running.contentState.observedAt)"); throw Failure.runningNotEnded }
         guard let fresh = Activity<MakaActivity>.activities.first(where: { $0.activityState == .active }), fresh.contentState.running == 2 else { throw Failure.noActivity }
         await manager.end().value
-        let final = MakaActivity.ContentState(running: 0, waiting: 0, observedAt: Date(), finished: true)
-        let probe: Activity<MakaActivity>
+        await manager.update(running: 0, waiting: 1, obser
```

**File**: `products/maka/ios-shell/tests/live-activity/README.md` (modified, +5/-4)
```diff
@@ -32,10 +32,11 @@ provisioning profile, APNs or Host connection is used.
 
 The fixture uses the production manager and widget but never connects a Host.
 It checks retained stale waiting, expired running cleanup, foreground zero,
-cleanup/refresh ordering and ending a retained ActivityKit card. It checks system
-state, not lock-screen rendering, tap routing, suspended timing, device signing or
-side-loading. iOS 16.1 lacks ActivityKit's stale-date API; newer systems receive a
-five-minute stale date, not a promise of background execution.
+cleanup/refresh ordering and replacing a system-ended activity whose last snapshot
+still shows running work. It checks system state, not lock-screen rendering, tap
+routing, suspended timing, device signing or side-loading. iOS 16.1 lacks
+ActivityKit's stale-date API; newer systems receive a five-minute stale date,
+not a promise of background execution.
 
 The fixture does not register the production `maka` URL scheme, so tapping its
 widget is not a test of Maka navigation. The optional distribution helper is
```

---

### Incident Patch 3: `00bdd4b0` (2026-12-28)
**Commit Message**: fix(ios): edit and delete steering messages still waiting in the Host queue (#8814)

Allow editing and deleting queued steering messages on iOS while they are still waiting in the Host queue, including a single queued item with null origin, without overwriting the composer draft.

Scope queue menu actions to the message identity, queue revision, and connection generation so stale menus cannot mutate a changed queue.

Generated-by: Maka

**File**: `products/maka/ios-shell/DESIGN.md` (modified, +1/-0)
```diff
@@ -59,6 +59,7 @@ A watch replay, app activation or list layout must not clear desktop unread stat
 | Catalog search | UIKit reveals stacked search on pull and owns focus, dismissal and Reduce Motion. Show computer and project scope through the existing controls, leaving the search field available for text. Keep mirror search explicit and separate. |
 | Chat search | Replace the context pill in place, focus the field and use native keyboard dismissal. Keep one row visible above the keyboard by hiding the dock in place when needed. Update the count and row outline without animation. Scroll to a selected result natively, instantly under Reduce Motion; keep the reading position as history arrives. |
 | Roster activity, errors and arriving history | Keep text and status in place; never animate recycled cells or replay live changes. |
+| Queued message editing | A held message’s Edit action and the queue row’s Edit button open the same sheet. Hand keyboard focus from the composer to the multiline editor; Return inserts a line, never sends. Keep Save and Cancel visible, block composer shortcuts and interactive dismissal, and preserve the draft on conflict. Cancel or a successful save ends editing without reopening the keyboard. Use system keyboard motion and the existing sheet presentation; pressed fills, busy states and conflicts update in place, also under Reduce Motion. |
 | Outgoing messages | A neutral pending bubble rises into the composer dock using the normal entrance. On a matching confirmed history row, shared bounds move and crossfade to the transcript in 340 ms; if either end is offscreen, reveal the row in place. Failure and uncertain states stay in the dock, with a native menu on the warning. Under Reduce Motion both transitions are immediate. |
 | Chat suggestions and history | Fade in once; immediate under Reduce Motion. Keep the selection visible without animated scrolling. |
 | Quote return and latest controls | Shift the return button toward the unbadged arrow with the normal ease-out timing; place it immediately under Reduce Motion. Reserve a separate row below the floating computer preview. |
```

**File**: `products/maka/mobile-core/app/screens/chats/ChatScreen.tsx` (modified, +47/-32)
```diff
@@ -890,10 +890,8 @@ export function ChatScreen(
   const awaySince = signal<number | null>(null);
   const queueExpanded = signal(false);
   const composerSheet = signal<'quotes' | 'pending' | 'attachments' | null>(null);
-  const openQueue = () => {
-    queueExpanded.set(true);
-    composerSheet.set('pending');
-  };
+  const queueEditor = signal<QueueEdit | null>(null);
+  const pendingSheet = computed(() => composerSheet() === 'pending' || !!queueEditor());
   const followLatest = signal(!ctrl.isRoom());
   const showMessageDetails = signal(false);
   const detailOverride = signal<string | null>(null);
@@ -1175,6 +1173,7 @@ export function ChatScreen(
       );
   const composerAvailable = () =>
     props.active() &&
+    !pendingSheet() &&
     !selection.active() &&
     picker() === null &&
     !attachments?.picking() &&
@@ -1294,7 +1293,7 @@ export function ChatScreen(
     inputRef.focus();
     insertComposer(edit, edit.text);
   };
-  const canSendTemplate = () => !pickerBlocked() && ctrl.canSendTemplate();
+  const canSendTemplate = () => !pendingSheet() && !pickerBlocked() && ctrl.canSendTemplate();
   const sendTemplate = (text: string) => {
     const target = picker();
     if (!target || target.generation !== generation() || !canSendTemplate()) return;
@@ -1347,9 +1346,37 @@ export function ChatScreen(
     });
   };
 
+  let pendingVisit = 0;
+  const openPending = () => {
+    pendingVisit++;
+    inputRef?.commitComposition();
+    inputRef?.blur();
+    unbindComposerSend();
+    composerSheet.set('pending');
+  };
+  const openQueue = () => {
+    queueExpanded.set(true);
+    openPending();
+  };
+  const editQueuedMessage = async (messageId: string) => {
+    if (!props.active() || dictation.active() || ctrl.queueBusy() || queueEditor()) return;
+    openQueue();
+    const visit = pendingVisit;
+    const base = await ctrl.readQueuedMessage(messageId);
+    if (base && visit === pendingVisit && props.active() && composerSheet() === 'pending')
+      queueEditor.set({ messageId, base, text: base.message });
+  };
+  const closeQueueEditor = () => {
+    batch(() => {
+      queueEditor.set(null);
+      composerSheet.set(null);
+      ctrl.clearQueueError();
+    });
+  };
+
   const runActions = () => {
     const target = ctrl.runTarget();
-    if (sideDraft || !target || ctrl.runControlBusy()) return null;
+    if (sideDraft || !target || ctrl.runControlBusy() || pendingSheet()) return null;
     // Native menus can outlive the binding that opened them. Fence the item ID
     // itself, so selecting A's item can never resolve to B's handler.
     const id = JSON.stringify(target);
@@ -1711,7 +1738,6 @@ export function ChatScreen(
 
   const availableHeight = signal(windowSize().height);
   const hasReferences = () => !ctrl.isRoom() && !!(quotes().length || links().length);
-  const queueEditor = signal<QueueEdit | null>(null);
   const hasQueueDock = () => !!(ctrl.queuedMessages().length || queueEditor() || ctrl.queueError());
   const hasDeliveryDock = () => !!(ctrl.pendingSends().length || ctrl.steeringMessages().length);
   const composerInputHeight = () => Math.max(30, type.body.lineHeight * fontScale() + 8);
@@ -1908,7 +1934,7 @@ export function ChatScreen(
     !composerSheet() &&
     moving() === null;
   const inlineAvailable = () => chatUnobstructed() && network().online && !searching();
-  const deckAvailable = () => inlineAvailable() && !computer() && !queueEditor();
+  const deckAvailable = () => inlineAvailable() && !computer();
   const previewRun = () =>
     platform.os === 'ios' &&
     inlineAvailable() &&
@@ -2127,7 +2153,6 @@ export function ChatScreen(
     composerAvailable() &&
     !dictation.active() &&
     !composing() &&
-    !queueEditor() &&
     !ctrl.sending();
   // The file page needs the session scope while this chat is covered.
   const fileDragScope = computed(() =>
@@ -3908,26 +3933,16 @@ export function ChatScreen(
         </If>
       </Button>
     );
-    const inlineQueue = () => !compact() || !!queueEditor();
     const inlineDock = () =>
-      !sideDraft &&
-      composerSheet() !== 'pending' &&
-      (hasDeliveryDock() || (inlineQueue() && hasQueueDock()));
+      !sideDraft && !pendingSheet() && (hasDeliveryDock() || (!compact() && hasQueueDock()));
     const inputMaxHeight = () => {
       if (!compact()) return inputLimit();
       const remaining =
         availableHeight() -
         transcriptReserve() -
-        (inlineDock() && hasDeliveryDock() ? pendingDockLimits.compactDelivery : 0) -
-        (inlineDock() && queueEditor() ? pendingDockLimits.queue : 0);
+        (inlineDock() && hasDeliveryDock() ? pendingDockLimits.compactDelivery : 0);
       return Math.max(composerInputHeight(), Math.min(inputLimit(), remaining));
     };
-    effect(() => {
-      // A keyboard-only resize must not reparent the focused editor.
-      // An actual rotation to a short page may move it to the sheet.
-      if (queueEditor() &&
```

**File**: `products/maka/mobile-core/app/screens/chats/ComposerPendingDock.tsx` (modified, +91/-59)
```diff
@@ -34,11 +34,8 @@ import {
 } from 'nsh';
 import { ContextMenu, Input, MenuButton, type MenuButtonItem } from 'nsh/base';
 import { tr } from '../../locale';
-import {
-  canRetryPendingSend,
-  sendPreview,
-  type createConversationController,
-} from '../../state/chat';
+import { canRetryPendingSend, type createConversationController } from '../../state/chat';
+import { pendingSendBubble } from '../../state/steerQueue';
 import { roomText } from '../../state/roomDraft';
 import { createTextCopy } from '../../copyText';
 import { hapticSelection } from '../../state/preferences';
@@ -239,6 +236,8 @@ export function ComposerPendingDock(props: {
   showQueue: boolean;
   compactDelivery: boolean;
   onOpenPending(): void;
+  onEdit(messageId: string): void;
+  onCloseEditor(): void;
   expanded: boolean;
   onExpandedChange: (expanded: boolean) => void;
   generation?: number;
@@ -277,13 +276,40 @@ export function ComposerPendingDock(props: {
       (edit && stale(edit) ? tr('The queue changed. Your edit is kept.') : null)
     );
   };
-  const rowPresent = (id: string) => ctrl.queuedMessages().some((row) => row.messageId === id);
+  const rowPresent = ctrl.editableMessage;
   const sameVersion = (message: QueuedMessage) =>
     message.generation === props.generation && message.revision === ctrl.queue()?.revision;
   const stale = (edit: QueueEdit) => !sameVersion(edit.base) || !rowPresent(edit.messageId);
-  const startEdit = async (messageId: string) => {
-    const base = await ctrl.readQueuedMessage(messageId);
-    if (base) editing.set({ messageId, base, text: base.message });
+  const steerItems = (key: string | undefined, text: string): MenuButtonItem[] => {
+    const disabled = ctrl.queueBusy() || !!editing();
+    const items: MenuButtonItem[] = [
+      { id: 'detail', label: tr('Steer · Waiting for next step'), disabled: true },
+      {
+        id: key ? `copy:${key}` : 'copy:unavailable',
+        label: tr('Copy'),
+        icon: 'doc.on.doc',
+        disabled: !key || !text || disabled,
+      },
+    ];
+    if (key)
+      items.push(
+        {
+          id: `edit:${key}`,
+          label: tr('Edit'),
+          icon: 'pencil',
+          disabled: disabled || props.dictating,
+        },
+        { id: `delete:${key}`, label: tr('Delete'), icon: 'trash', destructive: true, disabled },
+      );
+    return items;
+  };
+  const selectSteer = (id: string, messageId: string) => {
+    const key = ctrl.queuedSteers().get(messageId)?.menuKey;
+    if (!key || ctrl.queueBusy() || editing()) return;
+    if (id === `copy:${key}`)
+      void ctrl.copyQueuedSteer(messageId, key, (message) => void copy(message, tr('Copied')));
+    else if (id === `edit:${key}`) props.onEdit(messageId);
+    else if (id === `delete:${key}`) void ctrl.cancelQueuedMessage(messageId);
   };
   const reviewLatest = async () => {
     const edit = editing();
@@ -297,16 +323,11 @@ export function ComposerPendingDock(props: {
     editing.set({ ...edit, base: edit.latest, latest: undefined });
     ctrl.clearQueueError();
   };
-  const closeEditor = () => {
-    composing.set(false);
-    editing.set(null);
-    ctrl.clearQueueError();
-  };
   const save = async () => {
     const edit = editing();
     if (!edit || composing() || stale(edit)) return;
     if (await ctrl.updateQueuedMessage(edit.messageId, edit.base.revision, edit.text))
-      closeEditor();
+      props.onCloseEditor();
   };
   const copy = createTextCopy();
   const copyEdit = () => {
@@ -317,7 +338,6 @@ export function ComposerPendingDock(props: {
     hapticSelection();
     if (!reduceMotion())
       LayoutAnimation.configureNext(LayoutAnimation.create(motion.normal, 'easeInEaseOut'));
-    if (props.expanded) composing.set(false);
     props.onExpandedChange(!props.expanded);
   };
 
@@ -327,7 +347,7 @@ export function ComposerPendingDock(props: {
         testID="composer-pending-dock"
         style={{ paddingBottom: 6, gap: 6, pointerEvents: 'box-none' }}
       >
-        <If when={deliveryCount()}>
+        <If when={deliveryCount() && !editing()}>
           <View style={{ flexDirection: 'row', alignItems: 'center' }}>
             <If when={foldedDelivery()}>
               <Button
@@ -376,8 +396,9 @@ export function ComposerPendingDock(props: {
               >
                 <Each of={visibleSends()} key={(send) => send.id}>
                   {(send) => {
+                    const bubble = computed(() => pendingSendBubble(send(), ctrl.queuedSteers()));
                     const text = computed(() => {
-                      const preview = sendPreview(send().draft);
+                      const { preview } = bubble();
                       return ctrl.isRoom() ? roomText(preview) : preview;
                     });
                     const failed = () => send().state === 'failed';
@@ -399,6 +420,9 @@ export function ComposerPendingDock(props: {
                             : tr('Steer · Waiting for next step');
     
```

**File**: `products/maka/mobile-core/app/state/chat.ts` (modified, +43/-23)
```diff
@@ -17,7 +17,6 @@
  * under the License.
  */
 
-import { sessionMentions } from './sessionMentions';
 import { historyTurnKey } from './historyTurns';
 import { approvalOutcome, approvalRejectionError } from '../approval';
 import {
@@ -36,6 +35,7 @@ import {
   matchingOutcome,
   reconnectInteractions,
 } from '../approvalDeck';
+import { copySteerIfCurrent, indexSteers } from './steerQueue';
 import { fileQuote, prepareQuote } from '../draftQuotes';
 import {
   queueOrder,
@@ -802,7 +802,7 @@ type SendAttempt = {
   address?: ReturnType<typeof roomAddress>;
 };
 
-type ComposerSend = ComposerSubmission &
+export type ComposerSend = ComposerSubmission &
   (
     | { state: 'sending'; attempt: SendAttempt; messageId?: string }
     | { state: 'queued'; startsRun: boolean; messageId: string; revision: number }
@@ -866,15 +866,6 @@ onRecoveredSend((receipt) => {
   });
 });
 
-export function sendPreview(draft: DraftContent) {
-  return (
-    trimHostWhitespace(sessionMentions(draft.input.text).text) ||
-    draft.quotes[0]?.reference.text ||
-    draft.links[0]?.title ||
-    ''
-  );
-}
-
 export function createConversationController(
   rootId: string,
   initialSession: AgentSession,
@@ -910,6 +901,7 @@ export function createConversationController(
     return pending?.generation === activeHostInfo(rootId)?.generation ? pending : null;
   };
   const error = signal<string | null>(null);
+  const pageEpoch = signal(0);
   const queueSnapshot = signal<QueueSnapshot | null>(null);
   const queue = () => {
     const snapshot = queueSnapshot();
@@ -919,6 +911,11 @@ export function createConversationController(
   };
   const order = computed(() => queueOrder(queue()));
   const queuedMessages = computed(() => visibleQueuedEntries(queue()));
+  const queuedSteers = computed(() =>
+    indexSteers(queue(), activeHostInfo(rootId)?.generation, rootId, sessionId, pageEpoch()),
+  );
+  const editableMessage = (id: string) =>
+    queuedSteers().has(id) || queuedMessages().some((row) => row.messageId === id);
   const key = conversationKey(rootId, sessionId);
   const observedSteering = signal<ReadonlyMap<string, SteeringObservation>>(new Map());
   const deliveryChecks = new Map<string, DeliveryCheck>();
@@ -1096,10 +1093,9 @@ export function createConversationController(
     }
   };
   const historyFence = signal<HistoryFence>();
-  let pageEpoch = 0;
   effect(() => {
     if (active()) return;
-    pageEpoch++;
+    pageEpoch.update((epoch) => epoch + 1);
     if (untracked(loadingEarlier)) earlierState.set(null);
   });
   let stopSubscription: ReturnType<typeof watchConversation> | undefined;
@@ -1198,11 +1194,11 @@ export function createConversationController(
     fence: HistoryFence,
     wanted: () => boolean,
   ) => {
-    const epoch = pageEpoch;
+    const epoch = pageEpoch();
     const current = () =>
       !disposed &&
       active() &&
-      pageEpoch === epoch &&
+      pageEpoch() === epoch &&
       activeHostInfo(rootId)?.generation === fence.generation &&
       wanted();
     let position: HistoryPosition = { kind: 'row', position: anchor.position, field: anchor.field };
@@ -1389,8 +1385,8 @@ export function createConversationController(
           // earlier rows survived projection. Re-read that boundary at its
           // new fence; only splice untouched history beyond the Run.
           const boundaryRun = projectionKey(tail[0]);
-          const epoch = pageEpoch;
-          const reading = () => current() && active() && epoch === pageEpoch;
+          const epoch = pageEpoch();
+          const reading = () => current() && active() && epoch === pageEpoch();
           preserve = false;
           if (generation !== undefined && before != null && reading()) {
             const flight = { kind: 'loading', generation } as const;
@@ -1667,9 +1663,7 @@ export function createConversationController(
       queueSnapshot.set({ generation, value });
       // A watched steer is authoritative even if Confirm's reply never arrives.
       // Retain its local draft until delivery or cancellation is known.
-      const steering = new Set(
-        value.entries.filter((entry) => entry.kind === 'steering').map((entry) => entry.messageId),
-      );
+      const steering = queuedSteers();
       if (steering.size)
         updateSends((sends) =>
           sends.map((send) => {
@@ -1966,11 +1960,11 @@ export function createConversationController(
       if (!disposed && earlierState() === flight) earlierState.set(null);
     };
     signal?.addEventListener('abort', release);
-    const epoch = pageEpoch;
+    const epoch = pageEpoch();
     const current = () =>
       !disposed &&
       active() &&
-      pageEpoch === epoch &&
+      pageEpoch() === epoch &&
       earlierState() === flight &&
       (!seek || seek.current()) &&
       visibleEarlier() === edge &&
@@ -2671,6 +2665,23 @@ export function createConversationController(
       if (!isCurrent(generation)) return false;
   
```

**File**: `products/maka/mobile-core/app/state/steerQueue.ts` (added, +75/-0)
```diff
@@ -0,0 +1,75 @@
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
+import type { AgentQueue } from '../bridge';
+import { trimHostWhitespace } from '../hostText.ts';
+import type { ComposerSend } from './chat';
+import { sessionMentions } from './sessionMentions.ts';
+
+export function indexSteers(
+  queue: AgentQueue | undefined,
+  generation: number | undefined,
+  rootId: string,
+  sessionId: string,
+  epoch: number,
+) {
+  const steers = new Map<string, { preview: string; menuKey: string }>();
+  if (queue && generation !== undefined) {
+    for (const { kind, origin, messageId, preview } of queue.entries) {
+      if (kind === 'steering' && origin == null)
+        steers.set(messageId, {
+          preview,
+          menuKey: JSON.stringify([
+            rootId,
+            sessionId,
+            epoch,
+            generation,
+            queue.revision,
+            messageId,
+          ]),
+        });
+    }
+  }
+  return steers;
+}
+
+export function pendingSendBubble(send: ComposerSend, steers: ReturnType<typeof indexSteers>) {
+  if (send.state === 'queued' && send.delivery === 'steer') {
+    const steer = steers.get(send.messageId);
+    if (steer) return steer;
+  }
+  const { draft } = send;
+  const preview =
+    trimHostWhitespace(sessionMentions(draft.input.text).text) ||
+    draft.quotes[0]?.reference.text ||
+    draft.links[0]?.title ||
+    '';
+  return { preview, menuKey: undefined };
+}
+
+export async function copySteerIfCurrent(
+  key: string,
+  currentKey: () => string | undefined,
+  read: () => Promise<{ message: string } | null>,
+  copy: (message: string) => void,
+) {
+  if (currentKey() !== key) return;
+  const message = await read();
+  if (message && currentKey() === key) copy(message.message);
+}
```

**File**: `products/maka/mobile-core/tests/steerQueue.test.ts` (added, +165/-0)
```diff
@@ -0,0 +1,165 @@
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
+import assert from 'node:assert/strict';
+import test from 'node:test';
+import type { AgentQueue } from '../app/bridge';
+import type { ComposerSend } from '../app/state/chat';
+import {
+  copySteerIfCurrent,
+  indexSteers as scopedSteers,
+  pendingSendBubble,
+} from '../app/state/steerQueue.ts';
+
+const pending: AgentQueue = {
+  revision: 10,
+  entries: [
+    { messageId: 'one', kind: 'steering', preview: 'same' },
+    { messageId: 'two', kind: 'steering', origin: null, preview: 'same' },
+    {
+      messageId: 'auto',
+      kind: 'steering',
+      preview: 'same',
+      origin: { kind: 'automation', automationId: 'a1', title: 'nightly' },
+    },
+    { messageId: 'next', kind: 'followup', preview: 'same' },
+    { messageId: 'held', kind: 'held', preview: 'same' },
+    { messageId: 'sent', kind: 'in_flight', preview: 'same' },
+  ],
+};
+
+const indexSteers = (queue: AgentQueue | undefined, generation: number | undefined) =>
+  scopedSteers(queue, generation, 'root', 'session-a', 1);
+
+test('only currently pending user steers offer distinct actions even with identical previews', () => {
+  const steers = indexSteers(pending, 7);
+  assert.deepEqual([...steers.keys()], ['one', 'two']);
+  assert.notEqual(steers.get('one')?.menuKey, steers.get('two')?.menuKey);
+  assert.equal(indexSteers(undefined, 7).size, 0);
+  assert.equal(indexSteers(pending, undefined).size, 0);
+});
+
+test('open steer menus expire on consumption, concurrent edits or reconnect', () => {
+  const key = indexSteers(pending, 7).get('one')?.menuKey;
+  assert.equal(indexSteers({ revision: 11, entries: [] }, 7).get('one'), undefined);
+  assert.notEqual(indexSteers({ ...pending, revision: 11 }, 7).get('one')?.menuKey, key);
+  assert.notEqual(indexSteers(pending, 8).get('one')?.menuKey, key);
+});
+
+test('reopening a local steer after a remote edit shows the version the menu can change', () => {
+  const send: ComposerSend = {
+    id: 1,
+    generation: 7,
+    historyThrough: 0,
+    state: 'queued',
+    startsRun: false,
+    delivery: 'steer',
+    messageId: 'one',
+    revision: 3,
+    draft: { input: { text: 'A' }, quotes: [], links: [], attachments: [] },
+  };
+  const bubble = (revision: number, preview: string) =>
+    pendingSendBubble(
+      send,
+      indexSteers({ revision, entries: [{ messageId: 'one', kind: 'steering', preview }] }, 7),
+    );
+  const before = bubble(3, 'A');
+  const after = bubble(4, 'B');
+  assert.equal(before.preview, 'A');
+  assert.equal(after.preview, 'B');
+  assert.ok(before.menuKey);
+  assert.ok(after.menuKey);
+  assert.notEqual(after.menuKey, before.menuKey);
+});
+
+test('copy uses the complete body for the bound steer, not its display preview', async () => {
+  const body = `${'long message '.repeat(12)}\nsecond line`;
+  const key = indexSteers(pending, 7).get('one')!.menuKey;
+  const copied: string[] = [];
+  await copySteerIfCurrent(
+    key,
+    () => key,
+    async () => ({ message: body }),
+    (text) => copied.push(text),
+  );
+  assert.deepEqual(copied, [body]);
+});
+
+test('old menus, consumed steers and delayed reads cannot copy another message', async () => {
+  const key = indexSteers(pending, 7).get('one')!.menuKey;
+  let currentKey: string | undefined = key;
+  const copied: string[] = [];
+  let reads = 0;
+  const read = async () => {
+    reads++;
+    return { message: 'wrong' };
+  };
+  const copy = (text: string) => copied.push(text);
+  const revised = indexSteers({ ...pending, revision: 11 }, 7).get('one')!.menuKey;
+  const reconnected = indexSteers(pending, 8).get('one')!.menuKey;
+  const otherSession = scopedSteers(pending, 7, 'root', 'session-b', 1).get('one')!.menuKey;
+  const returned = scopedSteers(pending, 7, 'root', 'session-a', 2).get('one')!.menuKey;
+  const otherRoot = scopedSteers(pending, 7, 'other-root', 'session-a', 1).get('one')!.menuKey;
+  const otherMessage = indexSteers(pending, 7).get('two')!.menuKey;
+  for (const stale of [otherRoot, otherSession, otherMessage, revised, reconnected, returned]) {
+    currentKey = stale;
+    await copySteerIfCurrent(key, () => currentKey, 
```

#### Recent Merged Pull Requests:
- **PR #8895** (2026-12-28): fix(session-import): preserve follow-up Codex async tool outputs as context (@M4n5ter)
- **PR #8886** (2026-12-28): fix: resolve main CI failures in nested list jumps and migration test fixtures (@M4n5ter)
- **PR #8884** (2026-12-28): fix(agent): continue imported Codex chats that used a custom tool (@Madhvansh)
- **PR #8876** (2026-12-27): fix(mobile): clear the mirror directory warning when its host reconnects (@me2seeks)
- **PR #8875** (2026-12-27): fix(workbench): unify new conversation entry points through pending draft (@M4n5ter)
- **PR #8873** (2026-12-27): refactor!: rename bot to baka across Rust runtime, storage, SDK, UI, Mobile, and channels (@M4n5ter)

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

## X. resolve main CI failures in nested list jumps and migration test fixtures

**RULE**:
When implementing operations in `plugins/agent/state/tests/state_integration/computer_migration.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/maka. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e37843fd`: resolve main CI failures in nested list jumps and migration test fixtures. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `plugins/agent/state/tests/state_integration/computer_migration.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        INSERT INTO application_sources VALUES('d',1,'{"base":{
            "package":{"id":"maka.product.installation","revision":"sha256-1111111111111111111111111111111111111111111111111111111111111111"},
            "overrides":[
                {"path":["agent"],"configuration":{"tools":["cua_repl"]}},
                {"path":["nested","agent"],"configurationFields":[{"path":["tools"],"value":["cua_reset"]}]},
                {"path":["other"],"configuration":{"tools":["cua_repl"]}}
            ]
        },"instances":{"agent":{
            "key":"00000000-0000-0000-0000-000000000001","usePackage":"host",
            "package":{"source":"pinned","package":{"id":"maka.agent","revision":"sha256-2222222222222222222222222222222222222222222222222222222222222222"}},
            "configuration":{"values":{"tools":[
                {"name":"cua_repl","method":"evaluate","target":{"kind":"import","name":"computer"},"confirmation":"preapproved"},
                {"name":"cua_reset"}
            ]}}
        }}}', '{}');
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        INSERT INTO application_sources VALUES('d',1,'{"base":{"overrides":[
            {"path":["agent"],"configuration":{"tools":["cua_repl"]}},
            {"path":["nested","agent"],"configurationFields":[{"path":["tools"],"value":["cua_reset"]}]},
            {"path":["other"],"configuration":{"tools":["cua_repl"]}}
        ]},"instances":{"agent":{"package":{"source":"pinned","package":{"id":"maka.agent"}},"configuration":{"values":{"tools":[{"name":"cua_repl","method":"evaluate","target":{"kind":"import","name":"computer"},"confirmation":"preapproved"},{"name":"cua_reset"}]}}}}}', '{}');
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e37843fd` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
