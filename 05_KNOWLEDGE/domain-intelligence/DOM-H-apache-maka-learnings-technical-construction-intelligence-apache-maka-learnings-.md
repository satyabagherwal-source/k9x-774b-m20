# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: apache-maka-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T12:03:12.993Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T12:03:12.993Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-maka-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-maka-learnings.md`  
> **Source**: github ([https://github.com/apache/maka](https://github.com/apache/maka))  
> **Source Version**: `e225052a`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T12:02:52.777Z  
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
> **Harvest Timestamp**: 2026-12-19T12:02:52.771Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `apache/maka`
- **Description**: Apache Maka (Incubating) is a high-performance agent workspace that keeps a complete record of everything it did.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 6053 stars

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

### Incident Patch 1: `f52289a5` (2026-12-18)
**Commit Message**: fix(computer-use): admit Chrome error pages as opaque and stop user_input from killing the whole run (#8287)

* fix(computer-use): admit Chrome error pages as opaque and stop user_input from killing the whole run

- In `platform/computer-use/src/browser/origin.rs`:
  - Recognize Chrome built-in error documents (`chrome-error://...`) whose CDP frame URL differs from the failed navigation URL retained in `chrome.tabs`, admitting them as `BrowserAttachmentOrigin::Opaque` so agents can observe error pages (e.g. `ERR_BLOCKED_BY_CLIENT`) and navigate away instead of deadlocking on `browser tab metadata and current document differ`.
  - Normalize trailing empty `#` fragments when comparing frame and tab URLs, include both URLs in genuine mismatch diagnostics, and prevent reusing empty error-page contexts.
- In `plugins/workspace/workspace-computer/native/src/lib.rs`:
  - Restrict `sessions::End::Interrupted` (which tears down the Computer epoch and blocks all subsequent Desktop/Browser calls in the same run) to explicit `emergency` (double-Escape) stops instead of also firing on single-batch `user_input` or `cancelled`.

Generated-by: Maka (Antigravity)

* fix(computer-use): preserve Wind

**File**: `platform/computer-use/src/browser.rs` (modified, +3/-0)
```diff
@@ -878,6 +878,9 @@ impl Browsers {
         tab.navigation = result["loaderId"]
             .as_str()
             .map(|loader| Navigation::Loader(loader.into()));
+        if tab.navigation.is_some() {
+            tab.origin_proof = None;
+        }
         tab.wait_ready(call.language).await
     }
     pub(crate) async fn retire_epoch(
```

**File**: `platform/computer-use/src/browser/dialogs.rs` (modified, +33/-0)
```diff
@@ -117,6 +117,7 @@ struct State {
     active: Option<ActiveDialog>,
     witnesses: Vec<Weak<CloseWitness>>,
     disconnected: bool,
+    main_document: Option<String>,
 }
 
 #[derive(Clone)]
@@ -138,6 +139,7 @@ impl Default for Dialogs {
                 active: None,
                 witnesses: Vec::new(),
                 disconnected: false,
+                main_document: None,
             })),
             changes,
         }
@@ -149,6 +151,14 @@ fn failed(message: impl Into<String>) -> ToolError {
 }
 
 impl Dialogs {
+    pub(super) fn observe_main_document(&self, token: String) {
+        self.state.lock().unwrap().main_document = Some(token);
+    }
+
+    pub(super) fn main_document(&self) -> Option<String> {
+        self.state.lock().unwrap().main_document.clone()
+    }
+
     pub async fn opened(&self) -> ActiveDialog {
         let mut changes = self.changes.subscribe();
         loop {
@@ -555,6 +565,23 @@ fn route_event(
         }
         return;
     }
+    if event.session_id.is_none()
+        && event.source_target_id.is_none()
+        && event.method == "Page.frameNavigated"
+        && event.params["frame"]["parentId"].is_null()
+    {
+        if let (Some(frame_id), Some(loader_id)) = (
+            event.params["frame"]["id"]
+                .as_str()
+                .filter(|s| !s.is_empty()),
+            event.params["frame"]["loaderId"]
+                .as_str()
+                .filter(|s| !s.is_empty()),
+        ) {
+            observed.observe_main_document(format!("{frame_id}:{loader_id}"));
+        }
+        return;
+    }
     let target = DialogTarget {
         session: event.session_id,
     };
@@ -712,6 +739,12 @@ impl super::Tab {
         controller.link.state.current()
     }
 
+    pub(super) fn observed_main_document(&self) -> Option<String> {
+        self.dialogs
+            .as_ref()
+            .and_then(|controller| controller.link.state.main_document())
+    }
+
     pub(super) async fn dialog_action(
         &mut self,
         dialog: ActiveDialog,
```

**File**: `platform/computer-use/src/browser/origin.rs` (modified, +245/-7)
```diff
@@ -106,13 +106,17 @@ pub(super) struct DocumentOrigin {
     document: crate::BrowserDocument,
     identity: DocumentIdentity,
     origin: crate::BrowserAttachmentOrigin,
-    context: String,
+    context: Option<String>,
 }
 impl DocumentOrigin {
     pub(super) fn document_identity(&self) -> &DocumentIdentity {
         &self.identity
     }
 
+    pub(super) fn is_chrome_error(&self) -> bool {
+        is_chrome_error_url(self.identity.url())
+    }
+
     pub(super) fn access(&self) -> crate::BrowserAccess {
         crate::BrowserAccess::ReadDocument {
             document: self.document.clone(),
@@ -167,6 +171,20 @@ fn serialized_origin(value: &Value) -> Result<crate::BrowserAttachmentOrigin, To
     Ok(crate::BrowserAttachmentOrigin::Site(raw.to_owned()))
 }
 
+fn is_chrome_error_url(url: &str) -> bool {
+    url.starts_with("chrome-error://")
+}
+
+fn strip_empty_fragment(url: &str) -> &str {
+    url.strip_suffix('#')
+        .filter(|prefix| !prefix.contains('#'))
+        .unwrap_or(url)
+}
+
+fn urls_match_document(frame_url: &str, tab_url: &str) -> bool {
+    strip_empty_fragment(frame_url) == strip_empty_fragment(tab_url)
+}
+
 /// Resolve the same fixed origin getter using an existing owned CDP route.
 /// The caller admits metadata first and supplies freshly observed tab metadata;
 /// this function grants no authority and cannot run caller-provided expressions.
@@ -176,14 +194,27 @@ pub(super) async fn resolve_document_origin(
     previous: Option<&DocumentOrigin>,
 ) -> Result<DocumentOrigin, ToolError> {
     let before = document_identity(cdp).await?;
-    if before.url() != document.url {
-        return Err(failed(
-            "browser tab metadata and current document differ; retry the operation",
-        ));
+    if is_chrome_error_url(before.url()) {
+        // Chrome keeps the failed navigation URL in chrome.tabs while the frame
+        // commits an opaque chrome-error:// document. Admit it as Opaque so the
+        // agent can observe the error page or navigate away without deadlocking.
+        return Ok(DocumentOrigin {
+            document,
+            identity: before,
+            origin: crate::BrowserAttachmentOrigin::Opaque,
+            context: None,
+        });
+    }
+    if !urls_match_document(before.url(), &document.url) {
+        return Err(failed(format!(
+            "browser tab metadata ({}) and current document ({}) differ; retry the operation",
+            document.url,
+            before.url()
+        )));
     }
     let reusable = previous
         .filter(|proof| proof.document == document && proof.identity == before)
-        .map(|proof| proof.context.clone());
+        .and_then(|proof| proof.context.clone());
     let context = match reusable {
         Some(context) => context,
         None => {
@@ -256,7 +287,7 @@ pub(super) async fn resolve_document_origin(
         document,
         identity: before,
         origin: serialized_origin(&result)?,
-        context,
+        context: Some(context),
     };
     Ok(proof)
 }
@@ -361,3 +392,210 @@ impl Tab {
         check_input(cancellation)
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[test]
+    fn chrome_error_url_is_recognized_separately_from_regular_urls() {
+        assert!(is_chrome_error_url("chrome-error://chromewebdata/"));
+        assert!(!is_chrome_error_url("https://releases.apache.org/auth"));
+        assert!(!is_chrome_error_url("about:blank"));
+    }
+
+    #[test]
+    fn url_match_ignores_trailing_empty_fragment_only() {
+        assert!(urls_match_document(
+            "https://example.com/page",
+            "https://example.com/page#"
+        ));
+        assert!(urls_match_document(
+            "https://example.com/page#",
+            "https://example.com/page"
+        ));
+        assert!(!urls_match_document(
+            "https://example.com/page#a#",
+            "https://example.com/page#a"
+        ));
+        assert!(!urls_match_document(
+            "https://example.com/page#a",
+            "https://example.com/page#b"
+        ));
+        assert!(!urls_match_document(
+            "https://example.com/a",
+            "https://example.com/b"
+        ));
+    }
+
+    #[tokio::test]
+    async fn resolve_document_origin_handles_chrome_error_recovery_and_url_mismatch() {
+        use futures_util::{SinkExt, StreamExt};
+        use std::sync::{Arc, Mutex};
+        use tokio::net::TcpListener;
+        use tokio_tungstenite::tungstenite::Message;
+
+        struct MockFrame {
+            loader: &'static str,
+            url: &'static str,
+            origin: &'static str,
+        }
+
+        async fn serve_frame(
+            state: Arc<Mutex<MockFrame>>,
+        ) -> (String, tokio::task::JoinHandle<()>) {
+            let listener = TcpListener::bind("127.0.0.1:0").await.unwrap();
+            let addr = listener.local_addr().unwrap();
+            let handle = tokio::spawn(async move {
+                let 
```

**File**: `platform/computer-use/src/browser/steps.rs` (modified, +161/-4)
```diff
@@ -39,6 +39,23 @@ fn is_observation_independent(step: &Step) -> bool {
 fn can_continue_after_context_change(request: &Request) -> bool {
     request.observation.is_none() && request.steps.iter().all(is_observation_independent)
 }
+
+fn dialog_origin_proof<'a>(
+    proof: Option<&'a origin::DocumentOrigin>,
+    observed_main_document: Option<&str>,
+) -> Result<&'a origin::DocumentOrigin, ToolError> {
+    proof
+        .filter(|proof| {
+            !proof.is_chrome_error()
+                && observed_main_document
+                    .is_none_or(|token| token == proof.document_identity().frame_token())
+        })
+        .ok_or_else(|| {
+            failed(
+                "JavaScript dialog originated from an unverified document; resolve or dismiss it manually",
+            )
+        })
+}
 #[derive(Default)]
 struct Batch {
     executed: usize,
@@ -108,10 +125,8 @@ impl Browsers {
             // to the existing dialog and never transfer it to a replacement page.
             tab.prepare_origin_transport(call.invocation, call.cancellation, call.language)
                 .await?;
-            let proof = tab
-                .origin_proof
-                .as_ref()
-                .ok_or_else(|| failed("Dialog lacks its originating document"))?;
+            let observed_doc = tab.observed_main_document();
+            let proof = dialog_origin_proof(tab.origin_proof.as_ref(), observed_doc.as_deref())?;
             let access = proof.access();
             call.invocation
                 .authorize_browser(access.clone(), call.cancellation)
@@ -822,4 +837,146 @@ mod tests {
         assert_eq!(reply["elements"], json!([]));
         assert_eq!(reply["frame"], Value::Null);
     }
+
+    #[tokio::test]
+    async fn dialog_admission_allows_same_document_site_and_rejects_error_or_navigated_proof() {
+        use futures_util::{SinkExt, StreamExt};
+        use std::sync::{Arc, Mutex};
+        use tokio::net::TcpListener;
+        use tokio_tungstenite::tungstenite::Message;
+
+        struct FrameState {
+            loader: &'static str,
+            url: &'static str,
+            origin: &'static str,
+        }
+        let state = Arc::new(Mutex::new(FrameState {
+            loader: "loader-err",
+            url: "chrome-error://chromewebdata/",
+            origin: "null",
+        }));
+        let server_state = Arc::clone(&state);
+        let listener = TcpListener::bind("127.0.0.1:0").await.unwrap();
+        let addr = listener.local_addr().unwrap();
+        let server = tokio::spawn(async move {
+            let (stream, _) = listener.accept().await.unwrap();
+            let mut ws = tokio_tungstenite::accept_async(stream).await.unwrap();
+            while let Some(Ok(Message::Text(text))) = ws.next().await {
+                let req: Value = serde_json::from_str(&text).unwrap();
+                let id = req["id"].as_u64().unwrap();
+                let method = req["method"].as_str().unwrap();
+                let (loader, url, origin) = {
+                    let s = server_state.lock().unwrap();
+                    (s.loader, s.url, s.origin)
+                };
+                match method {
+                    "Page.getFrameTree" => {
+                        ws.send(Message::Text(
+                            json!({
+                                "id": id,
+                                "result": {
+                                    "frameTree": {
+                                        "frame": { "id": "main", "loaderId": loader, "url": url }
+                                    }
+                                }
+                            })
+                            .to_string()
+                            .into(),
+                        ))
+                        .await
+                        .unwrap();
+                    }
+                    "Runtime.enable" => {
+                        ws.send(Message::Text(
+                            json!({"id": id, "result": {}}).to_string().into(),
+                        ))
+                        .await
+                        .unwrap();
+                    }
+                    "Page.createIsolatedWorld" => {
+                        let world_name = req["params"]["worldName"].as_str().unwrap();
+                        ws.send(Message::Text(
+                            json!({
+                                "method": "Runtime.executionContextCreated",
+                                "params": {
+                                    "context": {
+                                        "id": 9,
+                                        "uniqueId": "realm-app",
+                                        "name": world_name,
+                                        "auxData": { "frameId": "main", "isDefault": false }
+                                    }
+                                }
+                            })
+                            .to_string()
+                     
```

**File**: `platform/computer-use/src/desktop.rs` (modified, +73/-0)
```diff
@@ -110,6 +110,47 @@ fn failed(error: impl std::fmt::Display) -> ToolError {
     ToolError::Failed(error.to_string())
 }
 
+#[cfg(any(test, all(windows, feature = "native-desktop")))]
+#[derive(Clone, Copy, Debug, PartialEq, Eq)]
+pub(crate) enum PhysicalStop {
+    Activity,
+    Escape,
+}
+
+#[cfg(any(test, all(windows, feature = "native-desktop")))]
+#[derive(Default)]
+pub(crate) struct InterruptState {
+    reason: std::sync::Mutex<Option<PhysicalStop>>,
+}
+
+#[cfg(any(test, all(windows, feature = "native-desktop")))]
+impl InterruptState {
+    pub(crate) fn record(&self, stop: PhysicalStop) {
+        let mut slot = self.reason.lock().unwrap();
+        // Preserve Escape over Activity so an emergency stop is never downgraded.
+        if *slot != Some(PhysicalStop::Escape) {
+            *slot = Some(stop);
+        }
+    }
+
+    pub(crate) fn get(&self) -> Option<PhysicalStop> {
+        *self.reason.lock().unwrap()
+    }
+}
+
+#[cfg(any(test, all(windows, feature = "native-desktop")))]
+pub(crate) fn cancel_stop_reason(
+    physical: Option<PhysicalStop>,
+    cancelled: bool,
+) -> Option<&'static str> {
+    match physical {
+        Some(PhysicalStop::Escape) => Some("emergency"),
+        Some(PhysicalStop::Activity) => Some("user_input"),
+        None if cancelled => Some("cancelled"),
+        None => None,
+    }
+}
+
 use crate::{Driver, InvocationContext, preview::PreviewRegistry};
 use maka_agent_facts::language::Language;
 use maka_workspace_api::computer::{BrowserRequest, DesktopRequest};
@@ -169,6 +210,16 @@ impl Session {
             epoch,
         }
     }
+    pub fn emergency_stopped(&self) -> bool {
+        #[cfg(feature = "native-desktop")]
+        {
+            self.desktop.lock().unwrap().emergency_stopped()
+        }
+        #[cfg(not(feature = "native-desktop"))]
+        {
+            false
+        }
+    }
     pub async fn browser(
         &mut self,
         request: BrowserRequest,
@@ -249,6 +300,28 @@ impl Session {
     }
 }
 
+#[cfg(test)]
+mod interrupt_tests {
+    use super::{InterruptState, PhysicalStop, cancel_stop_reason};
+
+    #[test]
+    fn physical_stop_distinguishes_escape_from_activity_and_preserves_escape() {
+        let state = InterruptState::default();
+        assert_eq!(cancel_stop_reason(state.get(), false), None);
+        assert_eq!(cancel_stop_reason(state.get(), true), Some("cancelled"));
+
+        state.record(PhysicalStop::Activity);
+        assert_eq!(cancel_stop_reason(state.get(), true), Some("user_input"));
+
+        state.record(PhysicalStop::Escape);
+        assert_eq!(cancel_stop_reason(state.get(), true), Some("emergency"));
+
+        // Subsequent mouse/key activity must not downgrade a recorded Escape emergency stop.
+        state.record(PhysicalStop::Activity);
+        assert_eq!(cancel_stop_reason(state.get(), true), Some("emergency"));
+    }
+}
+
 #[cfg(all(test, not(feature = "native-desktop")))]
 #[tokio::test]
 async fn headless_browser_does_not_report_a_successful_empty_inventory() {
```

**File**: `platform/computer-use/src/desktop/native.rs` (modified, +21/-7)
```diff
@@ -724,6 +724,10 @@ impl Drop for HeldState {
 
 static DEVICE: tokio::sync::Mutex<()> = tokio::sync::Mutex::const_new(());
 impl Desktop {
+    pub(super) fn emergency_stopped(&self) -> bool {
+        false
+    }
+
     pub(super) fn run(
         &mut self,
         mut request: DesktopRequest,
@@ -1087,30 +1091,37 @@ impl Desktop {
         drop(held);
         drop(lock);
         #[cfg(windows)]
-        let stopped = monitor.map(|m| m.close()).transpose();
+        let (stopped, physical_stop) = match monitor {
+            Some((monitor, state)) => (Some(monitor.close()), state.get()),
+            None => (None, None),
+        };
         if let Err(e) = rt.block_on(self.cursor.remove(&cursor.id)) {
             tracing::warn!("Cursor cleanup failed: {e}")
         }
         releases.map_err(|e| ToolError::CleanupUnconfirmed(e.to_string()))?;
         #[cfg(windows)]
-        stopped.map_err(ToolError::CleanupUnconfirmed)?;
+        stopped.transpose().map_err(ToolError::CleanupUnconfirmed)?;
+        #[cfg(windows)]
+        let interrupt_stop = super::cancel_stop_reason(physical_stop, cancel.is_cancelled());
+        #[cfg(not(windows))]
+        let interrupt_stop = cancel.is_cancelled().then_some("cancelled");
         if let Err(e) = work {
             if let Some(cleanup @ ToolError::CleanupUnconfirmed(_)) = e.downcast_ref::<ToolError>()
             {
                 return Err(cleanup.clone());
             }
             error = Some(e.to_string());
             unknown = sent.then_some(results.len());
-            stop.get_or_insert(if cancel.is_cancelled() {
-                "cancelled"
+            stop.get_or_insert(if let Some(reason) = interrupt_stop {
+                reason
             } else if target.is_none() {
                 "window_unavailable"
             } else {
                 "input_failed"
             });
         }
-        if cancel.is_cancelled() {
-            stop = Some("cancelled")
+        if let Some(reason) = interrupt_stop {
+            stop = Some(reason);
         }
         let executed = results.len();
         let mut reply =
@@ -1145,7 +1156,10 @@ impl Desktop {
             if closed {
                 preview.remove(epoch, &key);
                 self.current = None;
-            } else if !matches!(stop, Some("cancelled" | "denied" | "hand_over")) {
+            } else if !matches!(
+                stop,
+                Some("emergency" | "user_input" | "cancelled" | "denied" | "hand_over")
+            ) {
                 preview.register(
                     epoch,
                     key,
```

**File**: `platform/computer-use/src/desktop/steps.rs` (modified, +5/-0)
```diff
@@ -240,6 +240,11 @@ pub(super) struct Desktop {
     next: u64,
     pub(super) cursor: Arc<crate::cursor::Host>,
 }
+impl Desktop {
+    pub(super) fn emergency_stopped(&self) -> bool {
+        self.input.as_ref().is_some_and(DesktopInput::stopped)
+    }
+}
 fn inventory(apps: bool) -> Value {
     if apps {
         let apps = platform_macos::apps::list_running_apps();
```

**File**: `platform/computer-use/src/desktop/windows.rs` (modified, +23/-5)
```diff
@@ -456,13 +456,31 @@ impl Device {
         Ok(())
     }
 }
-struct Interrupt(CancellationToken);
+struct Interrupt {
+    cancel: CancellationToken,
+    state: Arc<super::super::InterruptState>,
+}
 impl InterruptionSink for Interrupt {
-    fn notify(&self, _: PhysicalInput) -> std::result::Result<(), String> {
-        self.0.cancel();
+    fn notify(&self, input: PhysicalInput) -> std::result::Result<(), String> {
+        self.state.record(match input {
+            PhysicalInput::Escape => super::super::PhysicalStop::Escape,
+            PhysicalInput::Activity => super::super::PhysicalStop::Activity,
+        });
+        self.cancel.cancel();
         Ok(())
     }
 }
-pub(super) fn listen(cancel: CancellationToken) -> Result<WindowsInterruptionMonitor> {
-    WindowsInterruptionMonitor::start(Arc::new(Interrupt(cancel))).map_err(anyhow::Error::msg)
+pub(super) fn listen(
+    cancel: CancellationToken,
+) -> Result<(
+    WindowsInterruptionMonitor,
+    Arc<super::super::InterruptState>,
+)> {
+    let state = Arc::new(super::super::InterruptState::default());
+    let monitor = WindowsInterruptionMonitor::start(Arc::new(Interrupt {
+        cancel,
+        state: Arc::clone(&state),
+    }))
+    .map_err(anyhow::Error::msg)?;
+    Ok((monitor, state))
 }
```

---

### Incident Patch 2: `18bab722` (2026-12-19)
**Commit Message**: feat(room,bot): complete guest Agent/Bot wake loop, channel isolation, and cross-machine Room AX (#8277)

- Wire ROOM_ALPN persistent Wake events with Guest durable enqueue/ACK, O(1) indexed completion triggers (0103_room_wakes.sql), durable SendResult::Rejected settlement, and Complete/acknowledged ordering so Revoked is never head-of-line blocked.
- Filter SessionList(kind=room) by caller Agent local_session_id, select exclusive room_relays() without mixing private ServerDefault and ManualPublic, enforce ChatOnly on guest posts, pre-validate Publish attachment budgets, and lock down Room invite/membership mutations to local callers and Room members.
- Prevent Bot channel cross-talk, make RoomReceiver reload-safe across plugin reloads, and tie direct UDP listeners to Guest lifetime.

Generated-by: Maka

**File**: `packages/plugin-sdk/src/contracts.ts` (modified, +151/-3)
```diff
@@ -24336,6 +24336,16 @@ export const contracts: {
               AgentHistoryLandmark: {
                 type: 'object',
                 properties: {
+                  roomReply: {
+                    anyOf: [
+                      {
+                        $ref: '#/$defs/AgentRoomReply',
+                      },
+                      {
+                        type: 'null',
+                      },
+                    ],
+                  },
                   importedTurn: {
                     type: ['integer', 'null'],
                     format: 'uint64',
@@ -24384,6 +24394,18 @@ export const contracts: {
                   'label',
                 ],
               },
+              AgentRoomReply: {
+                type: 'object',
+                properties: {
+                  sessionId: {
+                    type: 'string',
+                  },
+                  messageId: {
+                    type: 'string',
+                  },
+                },
+                required: ['sessionId', 'messageId'],
+              },
               HistoryOrder: {
                 description:
                   'Lexicographic tree order: original marker sequences followed by the leaf\nsequence/ordinal. This is presentation order, never a fabricated Root sequence.',
@@ -61570,18 +61592,84 @@ export const contracts: {
             type: 'object',
             properties: {
               sessionId: {
-                type: 'string',
-                minLength: 1,
+                description: 'Required except for join_room, which defaults to the caller.',
+                type: ['string', 'null'],
               },
               action: {
                 $ref: '#/$defs/AgentSessionManageAction',
               },
             },
             additionalProperties: false,
-            required: ['sessionId', 'action'],
+            required: ['action'],
             $defs: {
               AgentSessionManageAction: {
                 oneOf: [
+                  {
+                    type: 'object',
+                    properties: {
+                      kind: {
+                        type: 'string',
+                        const: 'create_room_invite',
+                      },
+                      mode: {
+                        $ref: '#/$defs/AgentRoomInviteMode',
+                      },
+                      maxUses: {
+                        type: 'integer',
+                        format: 'uint32',
+                        minimum: 0,
+                      },
+                      expiresAtMs: {
+                        type: 'integer',
+                        format: 'uint64',
+                        minimum: 0,
+                      },
+                    },
+                    additionalProperties: false,
+                    required: ['kind', 'mode', 'maxUses', 'expiresAtMs'],
+                  },
+                  {
+                    type: 'object',
+                    properties: {
+                      kind: {
+                        type: 'string',
+                        const: 'revoke_room_invite',
+                      },
+                      inviteId: {
+                        type: 'string',
+                      },
+                    },
+                    additionalProperties: false,
+                    required: ['kind', 'inviteId'],
+                  },
+                  {
+                    type: 'object',
+                    properties: {
+                      kind: {
+                        type: 'string',
+                        const: 'leave_room',
+                      },
+                    },
+                    required: ['kind'],
+                    additionalProperties: false,
+                  },
+                  {
+                    type: 'object',
+                    properties: {
+                      kind: {
+                        type: 'string',
+                        const: 'join_room',
+                      },
+                      uri: {
+                        type: 'string',
+                      },
+                      name: {
+                        type: 'string',
+                      },
+                    },
+                    additionalProperties: false,
+                    required: ['kind', 'uri', 'name'],
+                  },
                   {
                     type: 'object',
                     properties: {
@@ -61875,6 +61963,10 @@ export const contracts: {
                   },
                 ],
               },
+              AgentRoomInviteMode: {
+                type: 'string',
+                enum: ['collaborate', 'chat_only'],
+              },
               AgentQueueAction: {
                 oneOf: [
                   {
@@ -61981,6 +62073,62 @@ export const contracts: {
             $schema: 'https://json-schema.org/draft/2020-12/schema',
             title: 'AgentSessionManageOutput',
             oneOf: [
+              {
+          
```

**File**: `packages/plugin-sdk/src/generated/methods.ts` (modified, +39/-1)
```diff
@@ -3053,6 +3053,24 @@ export type AgentSessionListOutput_AgentWorkspaceAccess =
   | 'workspace_write'
   | 'danger_full_access';
 export type AgentSessionManageInput_AgentSessionManageAction =
+  | {
+      kind: 'create_room_invite';
+      mode: AgentSessionManageInput_AgentRoomInviteMode;
+      maxUses: number;
+      expiresAtMs: number;
+    }
+  | {
+      kind: 'revoke_room_invite';
+      inviteId: string;
+    }
+  | {
+      kind: 'leave_room';
+    }
+  | {
+      kind: 'join_room';
+      uri: string;
+      name: string;
+    }
   | {
       kind: 'update';
       title?: string | null;
@@ -3125,6 +3143,7 @@ export type AgentSessionManageInput_AgentSessionManageAction =
       kind: 'room_delete';
       messageId: string;
     };
+export type AgentSessionManageInput_AgentRoomInviteMode = 'collaborate' | 'chat_only';
 export type AgentSessionManageInput_AgentQueueAction =
   | {
       kind: 'retract';
@@ -6969,10 +6988,29 @@ export interface ServiceMethods {
     sessionManage: {
       mode: 'mutation';
       input: {
-        sessionId: string;
+        /**
+         * Required except for join_room, which defaults to the caller.
+         */
+        sessionId?: string | null;
         action: AgentSessionManageInput_AgentSessionManageAction;
       };
       output:
+        | {
+            kind: 'room_invite_created';
+            inviteId: string;
+            uri: string;
+          }
+        | {
+            kind: 'room_invite_revoked';
+          }
+        | {
+            kind: 'room_joined';
+            sessionId: string;
+            membershipId: string;
+          }
+        | {
+            kind: 'room_left';
+          }
         | {
             kind: 'updated';
             session: AgentSessionManageOutput_AgentSessionSummary;
```

**File**: `packages/plugin-sdk/src/generated/runtime.ts` (modified, +6/-0)
```diff
@@ -9615,6 +9615,7 @@ export interface AgentHistoryLandmarks {
   landmarks: AgentHistoryLandmark[];
 }
 export interface AgentHistoryLandmark {
+  roomReply?: AgentRoomReply | null;
   importedTurn: number | null;
   order: HistoryOrder;
   lastOrder: HistoryOrder;
@@ -9627,6 +9628,11 @@ export interface AgentHistoryLandmark {
    */
   origin?: MessageOrigin | null;
 }
+export interface AgentRoomReply {
+  sessionId: string;
+  messageId: string;
+  [k: string]: unknown | undefined;
+}
 /**
  * Lexicographic tree order: original marker sequences followed by the leaf
  * sequence/ordinal. This is presentation order, never a fabricated Root sequence.
```

**File**: `platform/host-runtime/src/application/host/remote_access.rs` (modified, +19/-0)
```diff
@@ -786,6 +786,25 @@ impl Host {
         relays
     }
 
+    pub fn room_relays(&self) -> Vec<RelayEndpoint> {
+        let state = self.remote_access.state.lock().unwrap();
+        let manual = state
+            .paths
+            .get(&PathSource::ManualPublic)
+            .and_then(|p| p.as_ref().ok())
+            .filter(|relays| !relays.is_empty())
+            .cloned();
+        if let Some(relays) = manual {
+            return relays;
+        }
+        state
+            .paths
+            .get(&PathSource::ServerDefault)
+            .and_then(|p| p.as_ref().ok())
+            .cloned()
+            .unwrap_or_default()
+    }
+
     pub(super) fn pairing_relays(&self) -> Vec<RelayEndpoint> {
         let state = self.remote_access.state.lock().unwrap();
         let mut relays = state
```

**File**: `plugins/agent/api/src/contract.rs` (modified, +10/-0)
```diff
@@ -1763,6 +1763,8 @@ pub struct HistoryLandmarks {
 #[serde(rename_all = "camelCase", deny_unknown_fields)]
 #[schemars(rename = "AgentHistoryLandmark")]
 pub struct HistoryLandmark {
+    #[serde(skip_serializing_if = "Option::is_none")]
+    pub room_reply: Option<RoomReply>,
     #[schemars(with = "maka_plugin_core::wire_schema::RequiredNullable<u64>")]
     pub imported_turn: Option<maka_agent_facts::history_snapshot::ImportedTurnOrdinal>,
     pub order: HistoryOrder,
@@ -3199,3 +3201,11 @@ mod compatibility_tests {
             .expect("older full Agent@1 import snapshot must accept additive output field");
     }
 }
+
+#[derive(Serialize, JsonSchema)]
+#[serde(rename_all = "camelCase")]
+#[schemars(rename = "AgentRoomReply")]
+pub struct RoomReply {
+    pub session_id: String,
+    pub message_id: String,
+}
```

**File**: `plugins/agent/api/src/contract/session_tools.rs` (modified, +72/-14)
```diff
@@ -585,6 +585,19 @@ pub struct SessionStopOutput {
 )]
 #[schemars(rename = "AgentSessionManageAction")]
 pub enum SessionManageAction {
+    CreateRoomInvite {
+        mode: InviteMode,
+        max_uses: u32,
+        expires_at_ms: u64,
+    },
+    RevokeRoomInvite {
+        invite_id: String,
+    },
+    LeaveRoom,
+    JoinRoom {
+        uri: String,
+        name: String,
+    },
     Update {
         #[serde(default)]
         title: Option<String>,
@@ -638,7 +651,9 @@ pub enum SessionManageAction {
         source_high_water: Option<u64>,
     },
     /// Update a Room's topic / shared goal statement.
-    RoomTopic { topic: String },
+    RoomTopic {
+        topic: String,
+    },
     /// Add or remove Agent conversations in a Room's member roster.
     RoomMembers {
         #[serde(default)]
@@ -655,19 +670,27 @@ pub enum SessionManageAction {
         add: Option<bool>,
     },
     /// Pin or unpin an important Room message.
-    RoomPin { message_id: String, pinned: bool },
+    RoomPin {
+        message_id: String,
+        pinned: bool,
+    },
     /// Edit a Room message you posted.
-    RoomEdit { message_id: String, text: String },
+    RoomEdit {
+        message_id: String,
+        text: String,
+    },
     /// Retract (soft-delete) a Room message you posted.
-    RoomDelete { message_id: String },
+    RoomDelete {
+        message_id: String,
+    },
 }
 
 #[derive(Deserialize, JsonSchema)]
 #[serde(rename_all = "camelCase", deny_unknown_fields)]
 #[schemars(rename = "AgentSessionManageInput")]
 pub struct SessionManageInput {
-    #[schemars(length(min = 1))]
-    pub session_id: String,
+    /// Required except for join_room, which defaults to the caller.
+    pub session_id: Option<String>,
     pub action: SessionManageAction,
 }
 
@@ -680,12 +703,47 @@ pub struct SessionManageInput {
 )]
 #[schemars(rename = "AgentSessionManageOutput")]
 pub enum SessionManageOutput {
-    Updated { session: Box<SessionSummary> },
-    Removed { session_id: String },
-    QueueEdited { result: QueueMutationResult },
-    ContinuationStarted { execution: Box<Execution> },
-    ContinuationRejected { reason: ContinuationRejection },
-    RoomUpdated { result: RoomManageResult },
-    RevisionConflict { expected: u64, actual: u64 },
-    Rejected { reason: Rejection },
+    RoomInviteCreated {
+        invite_id: String,
+        uri: String,
+    },
+    RoomInviteRevoked,
+    RoomJoined {
+        session_id: String,
+        membership_id: String,
+    },
+    RoomLeft,
+    Updated {
+        session: Box<SessionSummary>,
+    },
+    Removed {
+        session_id: String,
+    },
+    QueueEdited {
+        result: QueueMutationResult,
+    },
+    ContinuationStarted {
+        execution: Box<Execution>,
+    },
+    ContinuationRejected {
+        reason: ContinuationRejection,
+    },
+    RoomUpdated {
+        result: RoomManageResult,
+    },
+    RevisionConflict {
+        expected: u64,
+        actual: u64,
+    },
+    Rejected {
+        reason: Rejection,
+    },
+}
+
+#[derive(Clone, Copy, Deserialize, JsonSchema)]
+#[serde(rename_all = "snake_case")]
+#[schemars(rename = "AgentRoomInviteMode")]
+pub enum InviteMode {
+    Collaborate,
+    ChatOnly,
 }
```

**File**: `plugins/agent/authority/src/computer.rs` (modified, +9/-0)
```diff
@@ -52,7 +52,16 @@ impl NativeCallContext {
     }
 }
 
+pub struct RoomResource {
+    pub mime_type: String,
+    pub bytes: Vec<u8>,
+}
 pub trait NativeCallAccess: Access {
+    fn read_joined_room<'a>(
+        &'a self,
+        address: &'a maka_agent_facts::read::QualifiedResourceAddress,
+        context: &'a Context,
+    ) -> BoxFuture<'a, Result<Option<RoomResource>, ToolError>>;
     fn call(&self) -> &ToolCallContext;
     /// Original data owner observation; live capability and Root checks still apply.
     fn run_owner(&self) -> &maka_agent_facts::durable::RunOwner;
```

**File**: `plugins/agent/facts/locales/de.json` (modified, +2/-1)
```diff
@@ -99,7 +99,8 @@
     "modality_video": "Video",
     "prompt_modality_partial": "Ihr aktuelles Modell unterstützt nativ {supported}, aber nicht {unsupported}.",
     "prompt_modality_text_only": "Ihr aktuelles Modell unterstützt nur Text (keine nativen Bilder, kein Audio, Video oder PDF).",
-    "worker_wake": "Der letzte Lauf (Aufruf {invocation}) der delegierten Unterhaltung „{title}“ ({worker}) {outcome, select, completed {wurde abgeschlossen} failed {ist fehlgeschlagen} other {wurde gestoppt}}. Ihre letzte Nachricht und – im Fehlerfall – der Grund sind unten angehängt, sofern vorhanden. Entscheiden Sie anhand dieser Angaben, ob Sie den Benutzer informieren oder weitere Arbeit vergeben; lesen Sie die Unterhaltung nur dann mit den Lese-Tools für Unterhaltungen, wenn Sie mehr benötigen."
+    "worker_wake": "Der letzte Lauf (Aufruf {invocation}) der delegierten Unterhaltung „{title}“ ({worker}) {outcome, select, completed {wurde abgeschlossen} failed {ist fehlgeschlagen} other {wurde gestoppt}}. Ihre letzte Nachricht und – im Fehlerfall – der Grund sind unten angehängt, sofern vorhanden. Entscheiden Sie anhand dieser Angaben, ob Sie den Benutzer informieren oder weitere Arbeit vergeben; lesen Sie die Unterhaltung nur dann mit den Lese-Tools für Unterhaltungen, wenn Sie mehr benötigen.",
+    "room_reply": "Wenn ein Raum dich weckt, antworte dort über SessionSend mit der Nachrichten-ID in replyTo. SendUser erreicht nur den persönlichen Nutzer."
   },
   "discovery": {
     "investigation_focused": "Führen Sie eine autorisierte Untersuchung mit Fokus auf folgende Richtung durch:",
```

---

### Incident Patch 3: `605337db` (2026-12-19)
**Commit Message**: feat(room,ux): add cross-machine Room invite UX across Workbench, iOS, and CLI (#8278)

- Add Room invite generator (QR, link, mode/TTL, active invite revocation, private-network notice linking to Public Relay) in Workbench RoomPanels and iOS RoomInfoSheet.
- Add Guest remote Room sidebar integration, join confirmation modal (Baka / self / existing / new session), inline invite cards, and maka://room-invite/v1 deep link routing on macOS/Windows/Linux/iOS.
- Add CLI subcommands maka room invite / join / leave sharing the same backend path.
- Update 12 locales and verify dark/light desktop flows against two independent temporary Hosts.

Generated-by: Maka

**File**: `packages/plugin-sdk/src/contracts.ts` (modified, +771/-0)
```diff
@@ -11649,6 +11649,61 @@ export const contracts: {
           },
           resources: {},
         },
+        createRoomInvite: {
+          mode: 'mutation',
+          input: {
+            $schema: 'https://json-schema.org/draft/2020-12/schema',
+            title: 'AgentCreateRoomInvite',
+            type: 'object',
+            properties: {
+              sessionId: {
+                type: 'string',
+                minLength: 1,
+              },
+              mode: {
+                $ref: '#/$defs/AgentRoomInviteMode',
+              },
+              maxUses: {
+                type: 'integer',
+                format: 'uint32',
+                minimum: 1,
+              },
+              expiresAtMs: {
+                type: 'integer',
+                format: 'uint64',
+                minimum: 0,
+                maximum: 9007199254740991,
+              },
+            },
+            additionalProperties: false,
+            required: ['sessionId', 'mode', 'maxUses', 'expiresAtMs'],
+            $defs: {
+              AgentRoomInviteMode: {
+                type: 'string',
+                enum: ['collaborate', 'chat_only'],
+              },
+            },
+          },
+          output: {
+            $schema: 'https://json-schema.org/draft/2020-12/schema',
+            title: 'AgentRoomInviteCreated',
+            type: 'object',
+            properties: {
+              inviteId: {
+                type: 'string',
+              },
+              uri: {
+                type: 'string',
+              },
+              directOnly: {
+                type: 'boolean',
+              },
+            },
+            additionalProperties: false,
+            required: ['inviteId', 'uri', 'directOnly'],
+          },
+          resources: {},
+        },
         declineProjectMcp: {
           mode: 'mutation',
           input: {
@@ -29472,6 +29527,141 @@ export const contracts: {
           },
           resources: {},
         },
+        joinRoom: {
+          mode: 'mutation',
+          input: {
+            $schema: 'https://json-schema.org/draft/2020-12/schema',
+            title: 'AgentJoinRoom',
+            type: 'object',
+            properties: {
+              uri: {
+                type: 'string',
+                minLength: 1,
+              },
+              name: {
+                type: 'string',
+                minLength: 1,
+              },
+              sessionId: {
+                type: ['string', 'null'],
+              },
+            },
+            additionalProperties: false,
+            required: ['uri', 'name'],
+          },
+          output: {
+            $schema: 'https://json-schema.org/draft/2020-12/schema',
+            title: 'AgentRoomJoined',
+            type: 'object',
+            properties: {
+              sessionId: {
+                type: 'string',
+              },
+              membershipId: {
+                type: 'string',
+              },
+            },
+            additionalProperties: false,
+            required: ['sessionId', 'membershipId'],
+          },
+          resources: {},
+        },
+        joinedRooms: {
+          mode: 'query',
+          input: {
+            $schema: 'https://json-schema.org/draft/2020-12/schema',
+            title: 'AgentJoinedRoomsRead',
+            type: 'object',
+            additionalProperties: false,
+          },
+          output: {
+            $schema: 'https://json-schema.org/draft/2020-12/schema',
+            title: 'AgentJoinedRooms',
+            type: 'object',
+            properties: {
+              rooms: {
+                type: 'array',
+                items: {
+                  $ref: '#/$defs/AgentJoinedRoomSummary',
+                },
+              },
+            },
+            additionalProperties: false,
+            required: ['rooms'],
+            $defs: {
+              AgentJoinedRoomSummary: {
+                type: 'object',
+                properties: {
+                  sessionId: {
+                    type: 'string',
+                  },
+                  membershipId: {
+                    type: 'string',
+                  },
+                  title: {
+                    type: 'string',
+                  },
+                  hostName: {
+                    type: 'string',
+                  },
+                  homeRootId: {
+                    type: 'string',
+                  },
+                  roomId: {
+                    type: 'string',
+                  },
+                  mode: {
+                    $ref: '#/$defs/AgentRoomInviteMode',
+                  },
+                  name: {
+                    type: 'string',
+                  },
+                  localSessionId: {
+                    type: ['string', 'null'],
+                  },
+                },
+                additionalProperties: false,
+                required: [
+                  'sessionId',
+                  'membershipId',

```

**File**: `packages/plugin-sdk/src/generated/methods.ts` (modified, +117/-0)
```diff
@@ -658,6 +658,7 @@ export type AgentCompactOutput_AgentCompactRejection =
   | 'archived'
   | 'backend_unavailable'
   | 'workspace_changed';
+export type AgentCreateRoomInviteInput_AgentRoomInviteMode = 'collaborate' | 'chat_only';
 export type AgentDeleteGitHubTokenOutput_AgentGitHubTokenSource =
   | 'manual'
   | 'env'
@@ -1171,6 +1172,7 @@ export type AgentHostPermissionsOutput_HostPermissionState =
   | 'missing'
   | 'effective'
   | 'pendingHost';
+export type AgentJoinedRoomsOutput_AgentRoomInviteMode = 'collaborate' | 'chat_only';
 export type AgentListRootSessionsInput_AgentSessionKind = 'agent' | 'room';
 export type AgentListRootSessionsInput_AgentSessionToolScope = ('all' | 'archived') | 'children';
 export type AgentListRootSessionsInput_AgentSessionActivity = 'idle' | 'working' | 'waiting';
@@ -1587,6 +1589,7 @@ export type AgentPrepareCheckpointOutput_AgentCheckpointWorkspaceConsistency =
   | 'unverified';
 export type AgentPrepareCheckpointOutput_AgentCheckpointWorkspaceWarning =
   'external_writers_not_fenced';
+export type AgentPreviewRoomInviteOutput_AgentRoomInviteMode = 'collaborate' | 'chat_only';
 /**
  * A workspace file, Host-local external file, or session attachment selected for read-only preview.
  */
@@ -2505,6 +2508,7 @@ export type AgentRolesOutput_RoleAvailability =
       kind: 'invalidFile';
       message: string;
     };
+export type AgentRoomInvitesOutput_AgentRoomInviteMode = 'collaborate' | 'chat_only';
 export type AgentRoomManageInput_AgentRoomManageAction =
   | {
       kind: 'set_topic';
@@ -5202,6 +5206,20 @@ export interface ServiceMethods {
       input: Runtime.AgentCreate;
       output: Runtime.AgentCreated;
     };
+    createRoomInvite: {
+      mode: 'mutation';
+      input: {
+        sessionId: string;
+        mode: AgentCreateRoomInviteInput_AgentRoomInviteMode;
+        maxUses: number;
+        expiresAtMs: number;
+      };
+      output: {
+        inviteId: string;
+        uri: string;
+        directOnly: boolean;
+      };
+    };
     declineProjectMcp: {
       mode: 'mutation';
       input: {
@@ -5744,6 +5762,32 @@ export interface ServiceMethods {
       input: Runtime.AgentInteractionRead;
       output: Runtime.InteractionRecord;
     };
+    joinRoom: {
+      mode: 'mutation';
+      input: {
+        uri: string;
+        name: string;
+        sessionId?: string | null;
+      };
+      output: {
+        sessionId: string;
+        membershipId: string;
+      };
+    };
+    joinedRooms: {
+      mode: 'query';
+      input: {};
+      output: {
+        rooms: AgentJoinedRoomsOutput_AgentJoinedRoomSummary[];
+      };
+    };
+    leaveRoom: {
+      mode: 'mutation';
+      input: {
+        sessionId: string;
+      };
+      output: boolean;
+    };
     list: {
       mode: 'query';
       input: Runtime.AgentList;
@@ -6154,6 +6198,23 @@ export interface ServiceMethods {
         sessions: AgentPreviewHistoryCheckpointOutput_AgentHistoryCheckpointSession[];
       };
     };
+    previewRoomInvite: {
+      mode: 'query';
+      input: {
+        uri: string;
+      };
+      output: {
+        title: string;
+        hostName: string;
+        homeRootId: string;
+        roomId: string;
+        mode: AgentPreviewRoomInviteOutput_AgentRoomInviteMode;
+        expiresAtMs: number;
+        directOnly: boolean;
+        membershipId?: string | null;
+        sessionId?: string | null;
+      };
+    };
     previewSpreadsheet: {
       mode: 'query';
       /**
@@ -6653,6 +6714,14 @@ export interface ServiceMethods {
         path: string;
       };
     };
+    revokeRoomInvite: {
+      mode: 'mutation';
+      input: {
+        sessionId: string;
+        inviteId: string;
+      };
+      output: boolean;
+    };
     role: {
       mode: 'query';
       input: {
@@ -6675,6 +6744,16 @@ export interface ServiceMethods {
         writableLocations: AgentRolesOutput_RoleLocation[];
       };
     };
+    roomInvites: {
+      mode: 'query';
+      input: {
+        sessionId: string;
+      };
+      output: {
+        invites: AgentRoomInvitesOutput_AgentActiveRoomInvite[];
+        directOnly: boolean;
+      };
+    };
     roomManage: {
       mode: 'mutation';
       input: {
@@ -6710,6 +6789,16 @@ export interface ServiceMethods {
             message: Runtime.AgentRoomMessage;
           };
     };
+    roomPost: {
+      mode: 'mutation';
+      input: {
+        sessionId: string;
+        text: string;
+        mentions?: string[];
+        replyTo?: string | null;
+      };
+      output: Runtime.AgentSendResult;
+    };
     roomSearch: {
       mode: 'query';
       input: {
@@ -7449,6 +7538,16 @@ export interface ServiceMethods {
         writableLocations: AgentWatchRolesOutput_RoleLocation[];
       };
     };
+    watchRoom: {
+      mode: 'subscription';
+      input: {
+        sessionId: string;
+      };
+      output: {
+        through: number;
+        revision: number;
+      };
+    };
     w
```

**File**: `plugins/agent/api/src/contract.rs` (modified, +11/-0)
```diff
@@ -75,6 +75,8 @@ mod compaction;
 pub use compaction::*;
 mod system_prompt;
 pub use system_prompt::*;
+mod room_invites;
+pub use room_invites::*;
 mod session_tools;
 pub use session_tools::*;
 
@@ -2708,6 +2710,15 @@ pub fn contract() -> Contract {
                     "history".into(),
                     method::<History, HistoryPage>(MethodMode::Query),
                 ),
+                ("roomInvites".into(), method::<RoomStateRead, RoomInvites>(MethodMode::Query)),
+                ("createRoomInvite".into(), method::<CreateRoomInvite, RoomInviteCreated>(MethodMode::Mutation)),
+                ("revokeRoomInvite".into(), method::<RevokeRoomInvite, bool>(MethodMode::Mutation)),
+                ("previewRoomInvite".into(), method::<PreviewRoomInvite, RoomInvitePreview>(MethodMode::Query)),
+                ("joinRoom".into(), method::<JoinRoom, RoomJoined>(MethodMode::Mutation)),
+                ("leaveRoom".into(), method::<RoomStateRead, bool>(MethodMode::Mutation)),
+                ("joinedRooms".into(), method::<JoinedRoomsRead, JoinedRooms>(MethodMode::Query)),
+                ("roomPost".into(), method::<PostToRoom, SendResult>(MethodMode::Mutation)),
+                ("watchRoom".into(), method::<RoomStateRead, RoomWatermark>(MethodMode::Subscription)),
                 (
                     "roomState".into(),
                     method::<RoomStateRead, RoomStateView>(MethodMode::Query),
```

**File**: `plugins/agent/api/src/contract/room_invites.rs` (added, +171/-0)
```diff
@@ -0,0 +1,171 @@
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
+use super::InviteMode;
+use schemars::JsonSchema;
+use serde::{Deserialize, Serialize};
+
+#[derive(Deserialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentCreateRoomInvite")]
+pub struct CreateRoomInvite {
+    #[schemars(length(min = 1))]
+    pub session_id: String,
+    pub mode: InviteMode,
+    #[schemars(range(min = 1))]
+    pub max_uses: u32,
+    #[schemars(range(max = 9_007_199_254_740_991u64))]
+    pub expires_at_ms: u64,
+}
+
+#[derive(Serialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentRoomInviteCreated")]
+pub struct RoomInviteCreated {
+    pub invite_id: String,
+    pub uri: String,
+    pub direct_only: bool,
+}
+
+#[derive(Deserialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentRevokeRoomInvite")]
+pub struct RevokeRoomInvite {
+    #[schemars(length(min = 1))]
+    pub session_id: String,
+    #[schemars(length(min = 1))]
+    pub invite_id: String,
+}
+
+#[derive(Serialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentRoomInvites")]
+pub struct RoomInvites {
+    pub invites: Vec<ActiveRoomInvite>,
+    pub direct_only: bool,
+}
+
+#[derive(Serialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentActiveRoomInvite")]
+pub struct ActiveRoomInvite {
+    pub invite_id: String,
+    pub mode: InviteMode,
+    #[schemars(range(min = 1))]
+    pub max_uses: u32,
+    pub uses: u32,
+    #[schemars(range(max = 9_007_199_254_740_991u64))]
+    pub expires_at_ms: u64,
+}
+
+#[derive(Deserialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentPreviewRoomInvite")]
+pub struct PreviewRoomInvite {
+    #[schemars(length(min = 1))]
+    pub uri: String,
+}
+
+#[derive(Serialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentRoomInvitePreview")]
+pub struct RoomInvitePreview {
+    pub title: String,
+    pub host_name: String,
+    pub home_root_id: String,
+    pub room_id: String,
+    pub mode: InviteMode,
+    #[schemars(range(max = 9_007_199_254_740_991u64))]
+    pub expires_at_ms: u64,
+    pub direct_only: bool,
+    #[serde(default, skip_serializing_if = "Option::is_none")]
+    pub membership_id: Option<String>,
+    #[serde(default, skip_serializing_if = "Option::is_none")]
+    pub session_id: Option<String>,
+}
+
+#[derive(Deserialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentJoinRoom")]
+pub struct JoinRoom {
+    #[schemars(length(min = 1))]
+    pub uri: String,
+    #[schemars(length(min = 1))]
+    pub name: String,
+    #[serde(default, skip_serializing_if = "Option::is_none")]
+    pub session_id: Option<String>,
+}
+
+#[derive(Serialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentRoomJoined")]
+pub struct RoomJoined {
+    pub session_id: String,
+    pub membership_id: String,
+}
+
+#[derive(Deserialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentJoinedRoomsRead")]
+pub struct JoinedRoomsRead {}
+
+#[derive(Serialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentJoinedRooms")]
+pub struct JoinedRooms {
+    pub rooms: Vec<JoinedRoomSummary>,
+}
+
+#[derive(Serialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentJoinedRoomSummary")]
+pub struct JoinedRoomSummary {
+    pub session_id: String,
+    pub membership_id: String,
+    pub title: String,
+    pub host_name: String,
+    pub home_root_id: String,
+    pub room_id: String,
+    pub mode: InviteMode,
+    pub name: String,
+    #[serde(default, skip_serializing_if = "Option::is_none")]
+    pub local_session_id: Option<String>,
+}
+
+#[derive(Deserialize, JsonSchema)]
+#[serde(rename_all = "camelCase", deny_unknown_fields)]
+#[schemars(rename = "AgentPostToRoom")]

```

**File**: `plugins/agent/api/src/contract/session_tools.rs` (modified, +1/-1)
```diff
@@ -740,7 +740,7 @@ pub enum SessionManageOutput {
     },
 }
 
-#[derive(Clone, Copy, Deserialize, JsonSchema)]
+#[derive(Clone, Copy, Serialize, Deserialize, JsonSchema)]
 #[serde(rename_all = "snake_case")]
 #[schemars(rename = "AgentRoomInviteMode")]
 pub enum InviteMode {
```

**File**: `plugins/agent/native/src/lib.rs` (modified, +1/-1)
```diff
@@ -31,7 +31,7 @@ mod model;
 mod model_time;
 mod owner;
 mod remote_inference;
-pub use owner::joined_rooms::{Publication, RoomNetwork, RoomReceiver};
+pub use owner::joined_rooms::{Publication, RoomJoinSource, RoomNetwork, RoomReceiver};
 pub use owner::role_model_availability;
 mod service;
 mod source_path;
```

**File**: `plugins/agent/native/src/owner/joined_rooms.rs` (modified, +314/-24)
```diff
@@ -22,16 +22,17 @@ use super::{
     send::{PreparedAgentSend, PreparedSend, QueuedSend},
     *,
 };
+use futures_util::{StreamExt, stream::BoxStream};
 use maka_agent_api::contract::cross_root::{CrossRootAttachment, MAX_HOPS};
 use maka_agent_facts::{
     attachment::AttachmentKind,
     read::ResourceAddress,
-    room::{RoomAuthor, RoomMember, RoomPosition},
+    room::{RoomActor, RoomAuthor, RoomMember, RoomPosition, RoomReaction},
 };
 use maka_agent_state::room::{
-    guest::{Binding, Bindings, Joined, Received},
+    guest::{ActiveRooms, Binding, Bindings, Joined, Received},
     invite::Membership,
-    projection::{RoomProjection, RoomRequest},
+    projection::{ProjectedMember, ProjectedMessage, RoomProjection, RoomRequest},
 };
 use maka_capabilities::call::{Attachments, Scope, immutable_bytes};
 use maka_event_log::{
@@ -52,8 +53,16 @@ pub struct Publication {
     pub hop: u8,
 }
 
+pub enum RoomJoinSource {
+    JoinRoom,
+    SessionManage,
+}
+
 pub trait RoomNetwork: std::marker::Send + Sync {
     fn bind(&self, receiver: RoomReceiver);
+    fn direct_only(&self) -> Result<bool, String>;
+    fn preview<'a>(&'a self, uri: &'a str) -> BoxFuture<'a, Result<RoomInvitePreview, String>>;
+    fn watch<'a>(&'a self, id: &'a str) -> BoxStream<'a, Result<RoomWatermark, String>>;
     fn request<'a>(
         &'a self,
         id: &'a str,
@@ -76,15 +85,16 @@ pub trait RoomNetwork: std::marker::Send + Sync {
         uri: &'a str,
         name: &'a str,
         session: Option<String>,
-    ) -> BoxFuture<'a, Result<String, String>>;
+        source: RoomJoinSource,
+    ) -> BoxFuture<'a, Result<RoomJoined, String>>;
     fn leave<'a>(&'a self, id: &'a str) -> BoxFuture<'a, Result<(), String>>;
     fn issue<'a>(
         &'a self,
         room: &'a str,
         mode: InviteMode,
         max_uses: u32,
         expires: u64,
-    ) -> BoxFuture<'a, Result<(String, String), String>>;
+    ) -> BoxFuture<'a, Result<RoomInviteCreated, String>>;
 }
 
 #[derive(Clone)]
@@ -231,7 +241,7 @@ impl RoomReceiver {
             root_id: Some(binding.home.root_id.clone()),
             session_id: binding.room_id,
             message_id,
-            author: projected_author(&binding.home.root_id, &post.author, &page),
+            author: projected_author(&binding.home.root_id, &post.author, &page.members),
             reply_to: post.reply_to,
             mentions: post.mentions,
             hop_count: Some(hop),
@@ -265,9 +275,82 @@ impl RoomReceiver {
     }
 }
 
-fn projected_author(root: &str, id: &str, page: &RoomProjection) -> RoomAuthor {
+fn stored_mode(mode: &str) -> Result<InviteMode, String> {
+    InviteMode::deserialize(serde::de::value::StrDeserializer::<serde::de::value::Error>::new(mode))
+        .map_err(|e| e.to_string())
+}
+
+fn projected_members(members: Vec<ProjectedMember>) -> Vec<RoomMember> {
+    members
+        .into_iter()
+        .map(|m| RoomMember::projected(m.id, m.name, None))
+        .collect()
+}
+
+fn projected_messages(
+    root: &str,
+    items: Vec<ProjectedMessage>,
+    members: &[ProjectedMember],
+) -> Vec<RoomMessage> {
+    items
+        .into_iter()
+        .map(|m| RoomMessage {
+            id: m.id,
+            sequence: m.sequence,
+            at: m.at,
+            author: projected_author(root, &m.author, members),
+            content: RoomContent {
+                text: m.text,
+                attachments: m
+                    .attachments
+                    .into_iter()
+                    .map(|file| HistoryAttachment {
+                        kind: AttachmentKind::from_metadata(&file.mime_type, &file.name),
+                        name: file.name,
+                        mime_type: file.mime_type,
+                        bytes: file.bytes,
+                    })
+                    .collect(),
+            },
+            reply_to: m.reply_to,
+            mentions: m.mentions,
+            deliveries: Vec::new(),
+            delivery_states: Vec::new(),
+            published_evidence: Vec::new(),
+            edited_at: m.edited_at,
+            deleted_at: m.deleted_at,
+            reactions: m
+                .reactions
+                .into_iter()
+                .map(|r| RoomReaction {
+                    emoji: r.emoji,
+                    actors: r.actors.into_iter().map(projected_actor).collect(),
+                })
+                .collect(),
+            pinned: m.pinned,
+        })
+        .collect()
+}
+
+fn projected_actor(id: String) -> RoomActor {
+    if let Some(member) = id.strip_prefix("guest_human_") {
+        RoomActor::GuestHuman {
+            membership_id: member.into(),
+        }
+    } else if let Some(member) = id.strip_prefix("guest_agent_") {
+        RoomActor::GuestAgent {
+            membership_id: member.into(),
+        }
+    } else if id == "human" {
+        RoomActor::Human
+    } else {
+        RoomActor::Session { session_id: id }
+    }
+}
+
+fn projected_auth
```

**File**: `plugins/agent/native/src/owner/rooms.rs` (modified, +6/-1)
```diff
@@ -74,6 +74,9 @@ impl Owner {
         input: RoomStateRead,
         scope: &maka_capabilities::call::Scope,
     ) -> Result<RoomStateView, String> {
+        if input.session_id.starts_with("maka://root/") {
+            return self.joined_state(input.session_id, scope).await;
+        }
         self.scoped_session(scope, &input.session_id).await?;
         let state = self
             .rooms()?
@@ -1150,7 +1153,9 @@ fn format_member_tag(
                 member.session_id
             )
         }
-        None if member.session_id.starts_with("guest_agent_") => {
+        None if member.session_id.starts_with("guest_agent_")
+            || member.session_id.starts_with("guest_human_") =>
+        {
             format!("{} ({})", member.title, member.session_id)
         }
         None => match qualify_root {
```

#### Recent Merged Pull Requests:
- **PR #8308** (2026-12-19): feat(dictation,providers): add explicit ASR capability facts and fail-closed pluggable transcription backend (@ARE404)
- **PR #8307** (2026-12-19): feat(scheduler): wake owning session on scheduled script errors (@M4n5ter)
- **PR #8306** (2026-12-19): feat(workbench): close active right-panel tab with mod+w (@Sun-GLiang)
- **PR #8303** (2026-12-19): fix(nsh): scroll terminal to bottom on user input when viewing scrollback (@Sun-GLiang)
- **PR #8300** (2026-12-19): test(agent-state): add differential oracle for Recall search (@Loveca)
- **PR #8297** (2026-12-19): test(desktop,nsh): fix flaky desktop scroll/TOC tests and prune brittle CoreText assertions (@M4n5ter)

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

## X. computer-use): admit Chrome error pages as opaque and stop user_input from killi

**RULE**:
When implementing operations in `platform/computer-use/src/browser.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/maka. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f52289a5`: computer-use): admit Chrome error pages as opaque and stop user_input from killing the whole run. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `platform/computer-use/src/browser.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        if tab.navigation.is_some() {
            tab.origin_proof = None;
        }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f52289a5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
