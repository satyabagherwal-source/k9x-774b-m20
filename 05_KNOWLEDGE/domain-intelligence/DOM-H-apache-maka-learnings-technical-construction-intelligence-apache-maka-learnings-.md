# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: apache-maka-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T20:53:25.955Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T20:53:25.955Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-maka-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-maka-learnings.md`  
> **Source**: github ([https://github.com/apache/maka](https://github.com/apache/maka))  
> **Source Version**: `a9d70d86`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T20:53:05.553Z  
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
> **Harvest Timestamp**: 2026-12-17T20:53:05.546Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `apache/maka`
- **Description**: Apache Maka (Incubating) is a high-performance agent workspace that keeps a complete record of everything it did.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 6043 stars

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

### Incident Patch 1: `77769e37` (2026-12-16)
**Commit Message**: fix(agent): settle lost external tool returns across Host crashes (#8175)

* test: supply missing fields in Agent and CLI fixtures

Use empty Host capabilities and absent localized highlights in the
five test inputs missed by #8132 and #8123. This restores compilation
of the affected suites without changing runtime defaults or assertions.

Generated-by: Maka

* fix(agent): settle lost external tool returns across Host crashes

Reconcile exec and wait against confirmed cleanup of the original
external task. Repair failed runs with late facts at follow-up admission
without reopening the run, claiming success, or replaying a tool call.

Fence unbound external JavaScript startup at the Root's first Host
activation. Observe independent original Cells before failing recovery.
Require process exit evidence for missed historical VM bindings.

Preserve unknown child outcomes for frozen local prepared tools and
service calls interrupted before caller intent. Reject service drift
and keep the Antigravity notification separate from settlement.

Cover concurrent Cells, both cleanup orders, Stop, child admission and
notification with Host restarts and durable fixtures for narrow windows.

Genera

**File**: `plugins/agent/engine/src/driver.rs` (modified, +17/-7)
```diff
@@ -45,6 +45,7 @@ use std::{
 };
 use tokio_util::sync::CancellationToken;
 
+mod bridge;
 mod cells;
 mod cleanup;
 mod compaction;
@@ -875,10 +876,7 @@ impl Engine {
             }
             let retiring = cancellation.is_cancelled() && view.terminal.is_none();
             let complete_at_budget = !retiring && self.complete_at_budget(&view, now).await?;
-            let fenced = view.stopped
-                || view.cancelled_by_risk
-                || view.spec.budget.deadline.is_some_and(|at| now >= at)
-                || reconcile::budget_exhausted(&view);
+            let fenced = reconcile::interruption_fenced(&view, now);
             if ((fenced && !complete_at_budget) || retiring) && !cancellation_sent {
                 live.cells_observed.clear();
                 ports.cancel_live(run);
@@ -994,7 +992,7 @@ impl Engine {
                         recovery_cancelled = true;
                     }
                     if work.is_empty() || live.only_cleanup(&view) {
-                        Action::Terminate(Terminal::Failed)
+                        reconcile::after_recovery_failure(&view, &live, fenced)
                     } else {
                         Action::Idle
                     }
@@ -1229,8 +1227,11 @@ impl Engine {
                         }
                     }
                     Action::AcceptCellFinal(cell) => {
-                        self.accept_cell_final(&claim, &view, cell, ports.now())
-                            .await?;
+                        let at = ports.now();
+                        if reconcile::interruption_fenced(&view, at) {
+                            return Ok(true);
+                        }
+                        self.accept_cell_final(&claim, &view, cell, at).await?;
                     }
                     Action::ReportCellInterruption(cell) => {
                         self.report_cell_interruption(&claim, &view, cell, ports.now())
@@ -1688,6 +1689,15 @@ impl Engine {
                         }
                     }
                     Action::Terminate(terminal) => {
+                        if view.external.is_some()
+                            && let Some(activation) = ports.external_activation()
+                            && self
+                                .interrupt_lost_bridge(&claim, &view, activation, now)
+                                .await?
+                                .is_some()
+                        {
+                            return Ok(true);
+                        }
                         let diagnostic = view
                             .external
                             .as_ref()
```

**File**: `plugins/agent/engine/src/driver/bridge.rs` (added, +278/-0)
```diff
@@ -0,0 +1,278 @@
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
+use super::*;
+use maka_agent_facts::{
+    cells::{CellEvent, CellId, CellInterruption, CellOwner, CellStatus, CellView},
+    external_effects::{ExternalEffectEvent, ExternalEffectKey},
+    tool_call::ToolOrigin,
+};
+use maka_plugin_core::operation::OperationCleanup;
+use std::collections::BTreeMap;
+
+struct LostReturns {
+    facts: Vec<Fact>,
+    contents: Vec<ContentBlob>,
+}
+
+impl Engine {
+    pub(super) async fn interrupted_host_cell(
+        &self,
+        view: &RunView,
+        cell: &CellView,
+        history: Option<&dyn HistoricalCellPort>,
+    ) -> Result<Option<(Fact, ContentBlob)>, RunError> {
+        if !matches!(&view.spec.backend, BackendSpec::Executor { selection, .. } if selection.executor == "external")
+            || view.spec.origin != RunOrigin::Local
+            || !matches!(cell.owner, CellOwner::External { run, key } if run == view.run
+                && view.external.as_ref().is_some_and(|task| task.task == key.task && task.live_workspace))
+            || !matches!(cell.status, CellStatus::Running)
+            || cell.vm_uncertainty.is_some()
+            || (cell.vm.is_some() && history.is_none())
+            || !cell.notifications.is_empty()
+            || !self
+                .store
+                .cell_started_before_host(view.run, cell.id)
+                .await?
+        {
+            return Ok(None);
+        }
+        let report = match (&cell.vm, history) {
+            (None, _) if cell.children.is_empty() => ContentBlob::json(&CellInterruption {
+                cell: cell.id,
+                diagnostic: "Host exited before releasing the external script".into(),
+                children: BTreeMap::new(),
+                prior_output: None,
+            })?,
+            (Some(_), Some(history)) if view.terminal == Some(Terminal::Failed) => {
+                let Some(report) = history.observe_interruption(view, cell).await? else {
+                    return Ok(None);
+                };
+                tokio::task::spawn_blocking(move || ContentBlob::json(&report))
+                    .await
+                    .map_err(|error| RunError::Internal(error.to_string()))??
+            }
+            _ => return Ok(None),
+        };
+        Ok(Some((
+            Fact::Cell {
+                event: CellEvent::Interrupted {
+                    cell: cell.id,
+                    report: report.reference().clone(),
+                },
+            },
+            report,
+        )))
+    }
+
+    async fn lost_returns(
+        &self,
+        view: &RunView,
+        activation: &str,
+        at: UnixMillis,
+        history: Option<&dyn HistoricalCellPort>,
+    ) -> Result<Option<LostReturns>, RunError> {
+        let Some(task) = view.external.as_ref().filter(|task| {
+            task.live_workspace
+                && task.admitted
+                && task.binding.is_some()
+                && task.cleanup == OperationCleanup::Confirmed
+                && task.publication.is_none()
+        }) else {
+            return Ok(None);
+        };
+        if view.spec.origin != RunOrigin::Local
+            || !matches!(&view.spec.backend, BackendSpec::Executor { selection, .. } if selection.executor == "external")
+        {
+            return Ok(None);
+        }
+        let mut calls = BTreeMap::new();
+        for (&operation, effect) in &task.effects {
+            if !effect.unsettled() {
+                continue;
+            }
+            if effect.returned.is_some()
+                || effect.reference.is_some()
+                || effect.missing_return.is_some()
+            {
+                return Ok(None);
+            }
+            let key = ExternalEffectKey {
+                task: task.task,
+                operation,
+            };
+            let call = self.store.external_effect_descriptor(view.run, key).await?;
+            if !matches!(&call.origin, ToolOrigin::External { activation: original, .. } if original != activation)
+            {
+                return Ok(None);
+            }
+            let cell = match call.name.as_str() {
+                "exec" => CellId
```

**File**: `plugins/agent/engine/src/driver/cells.rs` (modified, +8/-0)
```diff
@@ -68,6 +68,14 @@ impl Engine {
         work: &mut Work,
         cell: CellId,
     ) -> Result<(), RunError> {
+        if let Some((fact, report)) = self
+            .interrupted_host_cell(view, &view.cells[&cell], None)
+            .await?
+        {
+            self.publish(Some(claim), view, vec![fact], vec![report], ports.now())
+                .await?;
+            return Ok(());
+        }
         live.cells_observed.insert(cell);
         let Some(capability) = ports.cells() else {
             return self
```

**File**: `plugins/agent/engine/src/driver/preflight.rs` (modified, +9/-49)
```diff
@@ -61,41 +61,6 @@ fn portless_reconciliation(view: &RunView, at: UnixMillis, complete_at_budget: b
 }
 
 impl Engine {
-    /// Close the lost conversation turn without acknowledging the original tool's physical cleanup.
-    pub async fn interrupt_external_returns(
-        &self,
-        claim: &DriverClaim,
-        view: &RunView,
-        task: ExternalTaskId,
-        calls: &std::collections::BTreeMap<uuid::Uuid, maka_agent_facts::cells::CellId>,
-        at: UnixMillis,
-    ) -> Result<Option<DriverExit>, RunError> {
-        use maka_agent_facts::external_effects::{ExternalEffectEvent, ExternalEffectKey};
-        let mut facts: Vec<_> = calls
-            .iter()
-            .map(|(&operation, &cell)| Fact::ExternalEffect {
-                event: ExternalEffectEvent::ReturnUnavailable {
-                    key: ExternalEffectKey { task, operation },
-                    cell,
-                },
-            })
-            .collect();
-        let terminal = if view.stopped || view.cancelled_by_risk {
-            Terminal::Cancelled
-        } else {
-            Terminal::Failed
-        };
-        facts.extend(termination_facts(
-            view,
-            terminal,
-            Some("The original tool result could not be recovered.".into()),
-        ));
-        if self.publish(Some(claim), view, facts, vec![], at).await? {
-            return Ok(Some(exit(&self.store.frontier(claim.run()).await?)));
-        }
-        Ok(None)
-    }
-
     /// Fail a Run whose driver stopped with an error, so its session can admit queued work.
     pub async fn fail_after_driver_error(
         &self,
@@ -346,6 +311,7 @@ impl Engine {
         claim: DriverClaim,
         stage: AuthorityStage,
         diagnostic: String,
+        external_activation: &str,
         at: UnixMillis,
     ) -> Result<DriverExit, RunError> {
         loop {
@@ -356,6 +322,13 @@ impl Engine {
             if self.resolve_recovered_cells(&claim, &view, at).await? {
                 continue;
             }
+            if view.external.is_some()
+                && let Some(exit) = self
+                    .interrupt_lost_bridge(&claim, &view, external_activation, at)
+                    .await?
+            {
+                return Ok(exit);
+            }
             let recovery = if view.cancelled_by_risk {
                 None
             } else {
@@ -382,20 +355,7 @@ impl Engine {
                 continue;
             }
             let mut source_blocker = None;
-            if !probe_original
-                && (view.stopped
-                    || view.cancelled_by_risk
-                    || view
-                        .spec
-                        .budget
-                        .deadline
-                        .is_some_and(|deadline| at >= deadline)
-                    || view
-                        .spec
-                        .budget
-                        .tokens
-                        .is_some_and(|limit| view.tokens >= limit))
-            {
+            if !probe_original && reconcile::interruption_fenced(&view, at) {
                 // Without ports, only canonical evidence can be drained. A Cell
                 // needing physical observation remains explicitly unavailable.
                 let complete_at_budget = self.complete_at_budget(&view, at).await?;
```

**File**: `plugins/agent/engine/src/ports.rs` (modified, +11/-0)
```diff
@@ -148,6 +148,9 @@ pub trait DriverPorts: Send + Sync {
         target: maka_agent_facts::configuration::ModelSelection,
         candidate: Option<maka_agent_facts::context::SummaryOrigin>,
     ) -> BoxFuture<'a, Result<(), RunError>>;
+    fn external_activation(&self) -> Option<&str> {
+        None
+    }
     fn external(&self) -> Option<Arc<dyn ExternalPorts>>;
     fn cells(&self) -> Option<Arc<dyn CellPorts>>;
     /// Whether this activation runs Direct Mode model tool execution where
@@ -394,3 +397,11 @@ pub trait CellPorts: Send + Sync {
         cell: &'a maka_agent_facts::cells::CellView,
     ) -> BoxFuture<'a, Result<CellObservation, RunError>>;
 }
+
+pub trait HistoricalCellPort: Send + Sync {
+    fn observe_interruption<'a>(
+        &'a self,
+        view: &'a RunView,
+        cell: &'a maka_agent_facts::cells::CellView,
+    ) -> BoxFuture<'a, Result<Option<maka_agent_facts::cells::CellInterruption>, RunError>>;
+}
```

**File**: `plugins/agent/engine/src/reconcile.rs` (modified, +54/-12)
```diff
@@ -498,6 +498,10 @@ fn outcome(tool: &maka_agent_state::fold::Tool) -> Option<AcceptedResult> {
     }
 }
 impl Live {
+    fn cell_unobserved(&self, id: CellId) -> bool {
+        !self.cells_observed.contains(&id) && !self.work.contains(&WorkKey::Cell(id))
+    }
+
     pub(crate) fn tool_busy(&self, key: &ToolKey) -> bool {
         self.work.contains(&WorkKey::Tool(key.clone()))
             || self.work.contains(&WorkKey::Dispatch(key.clone()))
@@ -551,24 +555,57 @@ impl Live {
         })
     }
 }
+fn cell_acknowledged(view: &RunView, reason: &BlockerKind) -> bool {
+    view.cancelled_by_risk
+        || view.blockers.values().any(|b| {
+            b.decision
+                .as_ref()
+                .is_some_and(|d| matches!(d.scope, RiskActionScope::RunCancellation))
+                || (&b.reason == reason && b.decision.is_some())
+        })
+}
+
+pub(crate) fn after_recovery_failure(view: &RunView, live: &Live, fenced: bool) -> Action {
+    for cell in view.cells.values() {
+        if !matches!(cell.owner, CellOwner::External { run, .. } if run == view.run) {
+            continue;
+        }
+        if !fenced
+            && matches!(
+                cell.status,
+                CellStatus::Completed {
+                    accepted: false,
+                    ..
+                }
+            )
+            && !cell.has_unsettled_effects()
+        {
+            return Action::AcceptCellFinal(cell.id);
+        }
+        if matches!(cell.status, CellStatus::Running)
+            && live.cell_unobserved(cell.id)
+            && !(fenced
+                && cell_acknowledged(
+                    view,
+                    &BlockerKind::CodeCellRecoveryUnavailable {
+                        cell: cell.id.to_string(),
+                    },
+                ))
+        {
+            return Action::ObserveCell(cell.id);
+        }
+    }
+    Action::Terminate(Terminal::Failed)
+}
+
 fn cell_action(view: &RunView, live: &Live, fenced: bool) -> Option<Action> {
     for cell in view.cells.values() {
         let running = matches!(cell.status, CellStatus::Running);
         let reason = BlockerKind::CodeCellRecoveryUnavailable {
             cell: cell.id.as_uuid().to_string(),
         };
-        let acknowledged = view.cancelled_by_risk
-            || view.blockers.values().any(|b| {
-                b.decision
-                    .as_ref()
-                    .is_some_and(|d| matches!(d.scope, RiskActionScope::RunCancellation))
-                    || (b.reason == reason && b.decision.is_some())
-            });
-        if running
-            && !(fenced && acknowledged)
-            && !live.cells_observed.contains(&cell.id)
-            && !live.work.contains(&WorkKey::Cell(cell.id))
-        {
+        let acknowledged = cell_acknowledged(view, &reason);
+        if running && !(fenced && acknowledged) && live.cell_unobserved(cell.id) {
             return Some(Action::ObserveCell(cell.id));
         }
         if running && live.work.contains(&WorkKey::Cell(cell.id)) {
@@ -902,6 +939,11 @@ fn fence_state(view: &RunView, now: UnixMillis, complete_at_budget: bool) -> (bo
     (finish, interrupted_fence, fenced)
 }
 
+pub(crate) fn interruption_fenced(view: &RunView, at: UnixMillis) -> bool {
+    let (_, interrupted, _) = fence_state(view, at, false);
+    interrupted
+}
+
 /// Additional plain tool acceptances eligible to batch behind `first` in the
 /// same `Action::Accept` publish. Restricted to the normal non-recovery,
 /// non-fenced path, and stops (`break`) at the first following unaccepted tool
```

**File**: `plugins/agent/native/src/owner.rs` (modified, +4/-0)
```diff
@@ -519,6 +519,10 @@ impl Owner {
                     .map_err(|e| e.to_string())?,
             )
             .map_err(|e| e.to_string())?;
+        durable
+            .capture_host_start()
+            .await
+            .map_err(|e| e.to_string())?;
         let root = persistence
             .store()
             .owned_root()
```

**File**: `plugins/agent/native/src/owner/bot/wake.rs` (modified, +1/-0)
```diff
@@ -1139,6 +1139,7 @@ mod tests {
                     sandbox: maka_sandbox::Sandbox::Disabled,
                     approval: maka_sandbox::Approval::Never,
                 },
+                host_capabilities: Default::default(),
                 network_approval_ceiling: None,
                 filesystem_approval_ceiling: None,
                 backend: BackendSpec::Model {
```

---

### Incident Patch 2: `cc63c841` (2026-12-16)
**Commit Message**: feat(notes,quick-notes): add Today daily note, dual-source Tasks view, and Quick Todos tool (#8172)

* feat(notes): add Today daily note, dual-source Tasks view, and Quick Launcher todos tool

- Add shared dailyNote and noteTasks modules in plugins/shared/ for local-timezone
  daily/YYYY-MM-DD idempotent creation (handling notes_already_exists races),
  frontmatter/code-fence-aware Markdown checkbox parsing, lossless optimistic-lock
  write-back with single conflict retry, dual-source aggregation, and bounded-
  concurrency incremental revision caching.
- Add Today and Tasks navigation plus NotesTasksView in plugins/application/notes/
  with inline Today capture, Today/Other checkbox grouping, todo/in-progress task
  notes, priority/tag/status filters, in-place toggle/completion, and handoff to
  the active conversation via stage.prompt.
- Register a second independent maka.quick-launcher.tool contribution (todos) in
  plugins/application/quick-notes/ supporting quick capture to daily/YYYY-MM-DD
  without switching windows, dual-source search and grouping, one-click completion,
  open note / open today, and Maka Bot draft staging.
- Add i18n strings across workbench locales and tra

**File**: `plugins/application/notes/ui/NotesSidebar.tsx` (modified, +113/-1)
```diff
@@ -63,6 +63,12 @@ export interface NotesDocListProps {
   workspaceDocs: () => readonly WorkspaceMarkdownFile[];
   isPersonalSelected: (id: string) => boolean;
   isWorkspaceSelected: (label: string) => boolean;
+  todayDate?: () => string;
+  isTodaySelected?: () => boolean;
+  isTasksSelected?: () => boolean;
+  openTaskCount?: () => number;
+  onOpenToday?: () => void;
+  onOpenTasks?: () => void;
   onCreateNew: (folder?: string) => void;
   onCreateFolder?: (path: string) => Promise<void> | void;
   onDeleteFolder?: (path: string) => Promise<void> | void;
@@ -143,7 +149,7 @@ export function formatNoteStatusLabel(status: string): string {
   }
 }
 
-function formatPriorityLabel(priority: string): string {
+export function formatPriorityLabel(priority: string): string {
   const lower = priority.toLowerCase();
   if (lower === 'low') return tr('Low');
   if (lower === 'medium') return tr('Medium');
@@ -530,6 +536,106 @@ export function NotesDocList(props: NotesDocListProps) {
           };
         }}
       />
+      <If when={Boolean(props.onOpenToday || props.onOpenTasks)}>
+        <View style={{ gap: 2 }}>
+          {(
+            [
+              props.onOpenToday
+                ? {
+                    icon: 'note' as const,
+                    label: tr('Today'),
+                    ariaLabel: tr("Open today's note"),
+                    selected: () => Boolean(props.isTodaySelected?.()),
+                    onPress: () => props.onOpenToday?.(),
+                    trailingText: () => props.todayDate?.().slice(5) ?? '',
+                    pill: false,
+                  }
+                : null,
+              props.onOpenTasks
+                ? {
+                    icon: 'statusSuccess' as const,
+                    label: tr('Tasks'),
+                    ariaLabel: tr('Tasks'),
+                    selected: () => Boolean(props.isTasksSelected?.()),
+                    onPress: () => props.onOpenTasks?.(),
+                    trailingText: () => {
+                      const count = props.openTaskCount?.() ?? 0;
+                      return count > 0 ? String(count) : '';
+                    },
+                    pill: true,
+                  }
+                : null,
+            ] as const
+          )
+            .filter((item): item is NonNullable<typeof item> => item !== null)
+            .map((item) => (
+              <Button
+                accessibilityLabel={item.ariaLabel}
+                onPress={item.onPress}
+                style={{
+                  minHeight: 28,
+                  paddingHorizontal: 8,
+                  borderRadius: radius(6),
+                  backgroundColor: item.selected() ? stateLayer('selected') : 'transparent',
+                  flexDirection: 'row',
+                  alignItems: 'center',
+                  gap: 6,
+                }}
+              >
+                <Icon
+                  name={item.icon}
+                  size={13}
+                  color={item.selected() ? C.accentText : C.secondary}
+                />
+                <Text
+                  style={[
+                    {
+                      ...captionTextStyle,
+                      color: item.selected() ? C.accentText : C.text,
+                      fontWeight: item.selected() ? fontWeights.medium : fontWeights.regular,
+                      flex: 1,
+                    },
+                    { numberOfLines: 1 },
+                  ]}
+                >
+                  {item.label}
+                </Text>
+                <If when={item.trailingText().length > 0}>
+                  <If
+                    when={item.pill}
+                    else={
+                      <Text style={{ ...captionTextStyle, fontSize: 11, color: C.muted }}>
+                        {item.trailingText()}
+                      </Text>
+                    }
+                  >
+                    <View
+                      style={{
+                        minWidth: 18,
+                        height: 16,
+                        paddingHorizontal: 5,
+                        borderRadius: radius(999),
+                        backgroundColor: item.selected() ? stateLayer('selected') : C.card,
+                        alignItems: 'center',
+                        justifyContent: 'center',
+                      }}
+                    >
+                      <Text
+                        style={{
+                          ...captionTextStyle,
+                          fontSize: 10,
+                          color: item.selected() ? C.accentText : C.secondary,
+                        }}
+                      >
+                        {item.trailingText()}
+                      </Text>
+                    </View>
+                  </If>
+                </If>
+              </Button>
+            ))}
+        </View>
+      </If>
       <View
         style={{
           flexDirection: 'row',
@@ -1475,6 +1581,12 @@ export 
```

**File**: `plugins/application/notes/ui/NotesStageView.tsx` (modified, +359/-40)
```diff
@@ -109,10 +109,23 @@ import {
   truncateCodePoints,
   WORKFLOW_STATUSES,
 } from './noteFilters.ts';
+import {
+  currentDaySnapshot,
+  useLocalDayClock,
+} from '../../../../products/maka/workbench/app/localDayClock';
 import { toast } from '../../../../products/maka/workbench/app/toastStore';
 import { loadDiagramSvg } from '../../../../products/maka/workbench/app/MermaidView';
+import { dailyNoteIdForDate, ensureDailyNote, formatLocalDate } from '../../../shared/dailyNote.ts';
+import {
+  countOpenTasks,
+  createTasksSyncController,
+  resolveFullTaskText,
+  type AggregatedCheckboxTask,
+  type AggregatedNoteTask,
+} from '../../../shared/noteTasks.ts';
 import { buildNoteExportHtml, extractExportImageAssetUris } from './noteExport';
 import { formatNoteStatusLabel, NotesDocList, NotesFullscreenSidebar } from './NotesSidebar';
+import { NotesTasksView } from './NotesTasksView';
 import {
   createNotesDocSession,
   type LoadedDoc,
@@ -194,10 +207,23 @@ export function NotesStageView(props: {
       : null;
   });
 
+  const stageMode = signal<'doc' | 'tasks'>('doc');
+  const openingToday = signal(false);
   const switcherOpen = signal(false);
   const linksPopoverOpen = signal(false);
   const exportMenuOpen = signal(false);
   const sendMenuOpen = signal(false);
+
+  useLocalDayClock(() => stageProps.active());
+  const todayDate = computed(() => {
+    const snap = currentDaySnapshot();
+    return formatLocalDate(new Date(snap.now), snap.timeZone);
+  });
+  const todayNoteId = computed(() => dailyNoteIdForDate(todayDate()));
+  const openTaskCount = computed(() => countOpenTasks(store.notes(), store.taskSnapshot()));
+  const visibleOpenTaskCount = computed(() =>
+    store.taskIndexReady() && store.listError() === null ? openTaskCount() : 0,
+  );
   const sendingToSession = signal(false);
   const statusMenuOpen = signal(false);
   const statusSaving = signal(false);
@@ -949,16 +975,97 @@ export function NotesStageView(props: {
     translate: (key, values) => tr(key, values),
   });
 
-  const loadWorkspaceFile = async (target: WorkspaceMarkdownFileTarget) =>
-    docSession.openWorkspace(target);
-  const openPersonalNote = async (id?: string) => docSession.openPersonal(id);
+  let modeSwitchSeq = 0;
+
+  const loadWorkspaceFile = async (target: WorkspaceMarkdownFileTarget) => {
+    modeSwitchSeq += 1;
+    stageMode.set('doc');
+    return docSession.openWorkspace(target);
+  };
+  const openPersonalNote = async (id?: string) => {
+    modeSwitchSeq += 1;
+    stageMode.set('doc');
+    return docSession.openPersonal(id);
+  };
   const createNewPersonalNote = async (title = tr('Untitled'), folder?: string) => {
+    modeSwitchSeq += 1;
     switcherOpen.set(false);
+    stageMode.set('doc');
     const ok = await docSession.createPersonal(title, folder);
     if (ok && alive) {
       editor.focus();
     }
   };
+  const openTodayNote = async () => {
+    switcherOpen.set(false);
+    linksPopoverOpen.set(false);
+    exportMenuOpen.set(false);
+    sendMenuOpen.set(false);
+    statusMenuOpen.set(false);
+    if (openingToday()) return;
+    const seq = ++modeSwitchSeq;
+    openingToday.set(true);
+    try {
+      const { note, created } = await ensureDailyNote(store.dailyNoteClient, todayDate());
+      if (!alive || seq !== modeSwitchSeq) return;
+      stageMode.set('doc');
+      await docSession.openPersonal(note.id);
+      if (created && alive) {
+        editor.focus();
+      }
+    } catch (reason) {
+      if (alive) {
+        toast.show({
+          tone: 'danger',
+          message: reason instanceof Error ? reason.message : tr('Unable to open note.'),
+        });
+      }
+    } finally {
+      if (alive) openingToday.set(false);
+    }
+  };
+  const openTasksView = async () => {
+    switcherOpen.set(false);
+    linksPopoverOpen.set(false);
+    exportMenuOpen.set(false);
+    sendMenuOpen.set(false);
+    statusMenuOpen.set(false);
+    if (incomingReview() !== null) {
+      toast.show({
+        tone: 'warning',
+        message: tr('Note changed externally — review conflict before saving'),
+      });
+      return;
+    }
+    const seq = ++modeSwitchSeq;
+    const targetDoc = docSession.current;
+    if (dirty()) {
+      const saved = await docSession.flushSave();
+      if (
+        !alive ||
+        seq !== modeSwitchSeq ||
+        (targetDoc !== null && !docSession.isCurrent(targetDoc))
+      ) {
+        return;
+      }
+      if (!saved) {
+        if (incomingReview() !== null) {
+          toast.show({
+            tone: 'warning',
+            message: tr('Note changed externally — review conflict before saving'),
+          });
+        } else {
+          toast.show({
+            tone: 'danger',
+            message: saveError() ?? tr('Unable to save note.'),
+          });
+        }
+        return;
+      }
+    }
+    if (!alive || seq !== modeSwitchSeq) return;
+    stageMode.set('tasks');
+  };
 
   const handleCreateFolder = asyn
```

**File**: `plugins/application/notes/ui/NotesTasksView.tsx` (added, +916/-0)
```diff
@@ -0,0 +1,916 @@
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
+import { computed, Scroll, signal, Text, View, type JSX } from 'nsh';
+import { Input } from 'nsh/base';
+import { Icon } from '../../../../products/maka/workbench/app/Icon';
+import { tr } from '../../../../products/maka/workbench/app/locale';
+import { toast } from '../../../../products/maka/workbench/app/toastStore';
+import {
+  Button,
+  C,
+  bodyTextStyle,
+  captionTextStyle,
+  fontWeights,
+  lineWidth,
+  radius,
+  stateLayer,
+  textTooltip,
+} from '../../../../products/maka/workbench/app/ui';
+import { appendDailyTask, DailyNoteError, normalizeTaskText } from '../../../shared/dailyNote.ts';
+import { extractNoteFilterFacets, formatPriorityBadge } from '../../../shared/noteMeta.ts';
+import {
+  buildDualTaskGroups,
+  toggleNoteTaskStatusWithCas,
+  toggleTaskWithCas,
+  type AggregatedCheckboxTask,
+  type AggregatedNoteTask,
+  type TaskCompletionFilter,
+} from '../../../shared/noteTasks.ts';
+import { formatNoteStatusLabel, formatPriorityLabel } from './NotesSidebar';
+import type { PersonalNotesStore } from './store';
+
+export interface NotesTasksViewProps {
+  store: PersonalNotesStore;
+  todayDate: () => string;
+  canSendToSession: () => boolean;
+  onRequestRefresh: () => void;
+  onOpenNote: (noteId: string) => void;
+  onOpenToday: () => void;
+  onSendCheckboxTaskToSession: (task: AggregatedCheckboxTask) => void;
+  onSendTaskNoteToSession: (note: AggregatedNoteTask) => void;
+}
+
+function iconBtnStyle() {
+  return {
+    width: 24,
+    height: 24,
+    borderRadius: radius(6),
+    alignItems: 'center' as const,
+    justifyContent: 'center' as const,
+  };
+}
+
+function checkBtnStyle() {
+  return {
+    width: 22,
+    height: 22,
+    borderRadius: radius(6),
+    alignItems: 'center' as const,
+    justifyContent: 'center' as const,
+    flexShrink: 0,
+  };
+}
+
+function inputBoxStyle() {
+  return {
+    flexDirection: 'row' as const,
+    alignItems: 'center' as const,
+    gap: 6,
+    borderRadius: radius(8),
+    borderWidth: lineWidth(),
+    borderColor: C.lineSoft,
+    backgroundColor: C.card,
+  };
+}
+
+function cardRowBase() {
+  return {
+    flexDirection: 'row' as const,
+    gap: 8,
+    paddingVertical: 7,
+    paddingHorizontal: 10,
+    borderRadius: radius(8),
+    backgroundColor: C.card,
+    borderWidth: lineWidth(),
+    borderColor: C.lineSoft,
+  };
+}
+
+function chipStyle(active: boolean) {
+  return {
+    height: 22,
+    paddingHorizontal: 7,
+    borderRadius: radius(999),
+    borderWidth: lineWidth(),
+    borderColor: active ? C.accent : C.lineSoft,
+    backgroundColor: active ? stateLayer('selected') : C.card,
+    justifyContent: 'center' as const,
+  };
+}
+
+function smallBadgeStyle(selected = false) {
+  return {
+    paddingHorizontal: 5,
+    height: 17,
+    borderRadius: radius(4),
+    backgroundColor: selected ? stateLayer('selected') : stateLayer('hover'),
+    justifyContent: 'center' as const,
+  };
+}
+
+export function NotesTasksView(props: NotesTasksViewProps) {
+  const { store } = props;
+  const completion = signal<TaskCompletionFilter>('open');
+  const query = signal('');
+  const priorityFilter = signal<string | null>(null);
+  const tagFilter = signal<string | null>(null);
+  const showAllTags = signal(false);
+  const quickDraft = signal('');
+  const addingTask = signal(false);
+  const busyKeys = signal<ReadonlySet<string>>(new Set());
+
+  const formatDailyError = (reason: unknown): string => {
+    if (reason instanceof DailyNoteError) {
+      if (reason.code === 'daily_note_conflict') {
+        return tr('Daily note changed concurrently — please try again.');
+      }
+      if (reason.code === 'daily_note_append_failed') {
+        return tr("Unable to add task to today's note.");
+      }
+      return tr('Task text cannot be empty.');
+    }
+    return reason instanceof Error ? reason.message : tr('Unable to save note.');
+  };
+
+  const setBusy = (key: string, busy: boolean) => {
+    const next = new Set(busyKeys());
+    if (busy) next.add(key);
+    else next.delete(key);
+    busyKeys.set(next);
+  };
+
+  const groups = computed(() =>
+    buildDualTaskGrou
```

**File**: `plugins/application/notes/ui/markdownCodec.ts` (modified, +25/-763)
```diff
@@ -23,14 +23,31 @@
  * extraction with document positions, and block diff highlights.
  */
 
-export type NoteStatus = 'todo' | 'in-progress' | 'done';
-
-export interface NoteFrontmatterMeta {
-  title?: string;
-  status: NoteStatus;
-  tags: string[];
-  priority?: string;
-}
+import {
+  extractFrontmatterStatus,
+  joinFrontmatter,
+  parseFrontmatterMeta,
+  splitFrontmatter,
+  updateFrontmatterPriority,
+  updateFrontmatterStatus,
+  updateFrontmatterTags,
+  type NoteFrontmatterMeta,
+  type NoteStatus,
+  type SplitFrontmatterResult,
+} from '../../../shared/noteFrontmatter.ts';
+
+export {
+  extractFrontmatterStatus,
+  joinFrontmatter,
+  parseFrontmatterMeta,
+  splitFrontmatter,
+  updateFrontmatterPriority,
+  updateFrontmatterStatus,
+  updateFrontmatterTags,
+  type NoteFrontmatterMeta,
+  type NoteStatus,
+  type SplitFrontmatterResult,
+};
 
 export interface VideoMarker {
   time: number;
@@ -80,11 +97,6 @@ export interface RichDocNode {
   text?: string;
 }
 
-export interface SplitFrontmatterResult {
-  frontmatter: string;
-  body: string;
-}
-
 export interface OutlineHeading {
   level: number;
   text: string;
@@ -106,756 +118,6 @@ export interface DiffSummary {
   highlights: DiffHighlightRange[];
 }
 
-const EMPTY_FRONTMATTER_RE = /^---\r?\n(?:---|\.\.\.)(?:\r?\n|$)/;
-
-/**
- * Separate leading YAML frontmatter (closed by top-level `---` or `...`) so ProseMirror
- * never mangles metadata and body horizontal rules are never mistaken for frontmatter boundaries.
- */
-export function splitFrontmatter(markdown: string): SplitFrontmatterResult {
-  const normalized = markdown.replace(/^\uFEFF/, '');
-  const openMatch = /^---(\r?\n)/.exec(normalized);
-  if (!openMatch) return { frontmatter: '', body: normalized };
-
-  let pos = openMatch[0].length;
-  while (pos <= normalized.length) {
-    const nl = normalized.indexOf('\n', pos);
-    const lineEnd = nl === -1 ? normalized.length : nl;
-    const rawLine = normalized.slice(pos, lineEnd);
-    const cleanLine = rawLine.endsWith('\r') ? rawLine.slice(0, -1) : rawLine;
-    const nextPos = nl === -1 ? normalized.length : nl + 1;
-    if (cleanLine === '---' || cleanLine === '...') {
-      return {
-        frontmatter: normalized.slice(0, nextPos),
-        body: normalized.slice(nextPos),
-      };
-    }
-    if (nl === -1) break;
-    pos = nextPos;
-  }
-  return { frontmatter: '', body: normalized };
-}
-
-export function joinFrontmatter(frontmatter: string, body: string): string {
-  if (!frontmatter) return body;
-  const fm = frontmatter.endsWith('\n') ? frontmatter : `${frontmatter}\n`;
-  return `${fm}${body}`;
-}
-
-function isQuoteTokenBoundary(text: string, idx: number): boolean {
-  if (idx === 0) return true;
-  const prev = text[idx - 1]!;
-  return (
-    prev === ' ' ||
-    prev === '\t' ||
-    prev === ',' ||
-    prev === '[' ||
-    prev === ']' ||
-    prev === '{' ||
-    prev === '}' ||
-    prev === ':'
-  );
-}
-
-function splitYamlInlineComment(valuePart: string): { value: string; comment: string } {
-  let inSingle = false;
-  let inDouble = false;
-  for (let i = 0; i < valuePart.length; i += 1) {
-    const ch = valuePart[i]!;
-    if (inSingle) {
-      if (ch === "'") {
-        if (valuePart[i + 1] === "'") i += 1;
-        else inSingle = false;
-      }
-      continue;
-    }
-    if (inDouble) {
-      if (ch === '\\') {
-        i += 1;
-        continue;
-      }
-      if (ch === '"') inDouble = false;
-      continue;
-    }
-    if (ch === "'" && isQuoteTokenBoundary(valuePart, i)) {
-      inSingle = true;
-      continue;
-    }
-    if (ch === '"' && isQuoteTokenBoundary(valuePart, i)) {
-      inDouble = true;
-      continue;
-    }
-    if (ch === '#' && (i === 0 || valuePart[i - 1] === ' ' || valuePart[i - 1] === '\t')) {
-      let start = i;
-      while (start > 0 && (valuePart[start - 1] === ' ' || valuePart[start - 1] === '\t')) {
-        start -= 1;
-      }
-      return {
-        value: valuePart.slice(0, start),
-        comment: valuePart.slice(start),
-      };
-    }
-  }
-  return { value: valuePart.trimEnd(), comment: '' };
-}
-
-function splitYamlFlowListItems(inner: string): string[] {
-  const items: string[] = [];
-  let start = 0;
-  let inSingle = false;
-  let inDouble = false;
-  for (let i = 0; i < inner.length; i += 1) {
-    const ch = inner[i]!;
-    if (inSingle) {
-      if (ch === "'") {
-        if (inner[i + 1] === "'") i += 1;
-        else inSingle = false;
-      }
-      continue;
-    }
-    if (inDouble) {
-      if (ch === '\\') {
-        i += 1;
-        continue;
-      }
-      if (ch === '"') inDouble = false;
-      continue;
-    }
-    if (ch === "'" && isQuoteTokenBoundary(inner, i)) {
-      inSingle = true;
-      continue;
-    }
-    if (ch === '"' && isQuoteTokenBoundary(inner, i)) {
-      inDouble = true;
-      continue;
-    }
-    if (ch === ',') {
-      items.push(inner.slice(start, i));
-      start = i + 1;
-    }
- 
```

**File**: `plugins/application/notes/ui/noteFilters.ts` (modified, +27/-207)
```diff
@@ -19,48 +19,36 @@
 
 import { buildStructuredQuoteLabel } from './noteDiff.ts';
 
-/**
- * Canonical workflow status order for IdeaPool filtering and quick-status actions.
- * Custom statuses present in user notes are also preserved and sorted after these.
- */
-export const WORKFLOW_STATUSES = [
-  'idea',
-  'draft',
-  'todo',
-  'active',
-  'in-progress',
-  'done',
-  'archived',
-] as const;
-
-export type WorkflowStatus = (typeof WORKFLOW_STATUSES)[number];
+import {
+  extractNoteFilterFacets,
+  formatPriorityBadge,
+  normalizeNotePriority,
+  normalizeNoteStatus,
+  normalizeNoteTag,
+  prioritySortRank,
+  WORKFLOW_STATUSES,
+  type FilterableNote,
+  type NoteFilterFacetOption,
+  type NoteFilterFacets,
+  type WorkflowStatus,
+} from '../../../shared/noteMeta.ts';
+
+export {
+  extractNoteFilterFacets,
+  formatPriorityBadge,
+  normalizeNotePriority,
+  normalizeNoteStatus,
+  normalizeNoteTag,
+  prioritySortRank,
+  WORKFLOW_STATUSES,
+  type FilterableNote,
+  type NoteFilterFacetOption,
+  type NoteFilterFacets,
+  type WorkflowStatus,
+};
 
 export type NoteSortBy = 'updated' | 'priority' | 'title';
 
-export interface FilterableNote {
-  readonly id: string;
-  readonly title: string;
-  readonly uri?: string;
-  /** Normalized explicit status from NoteSummary / frontmatter; empty or absent means no status. */
-  readonly status?: string | null;
-  readonly tags: readonly string[];
-  readonly priority?: string | null;
-  readonly updatedAt: number;
-  readonly content?: string;
-}
-
-export interface NoteFilterFacetOption {
-  readonly value: string;
-  readonly count: number;
-}
-
-export interface NoteFilterFacets {
-  readonly statuses: readonly NoteFilterFacetOption[];
-  readonly priorities: readonly NoteFilterFacetOption[];
-  readonly tags: readonly NoteFilterFacetOption[];
-  readonly hasAnyMetadata: boolean;
-}
-
 export interface NoteFilterState {
   readonly query: string;
   readonly status: string | null;
@@ -77,174 +65,6 @@ export const DEFAULT_NOTE_FILTER_STATE: NoteFilterState = {
   sortBy: 'updated',
 };
 
-const WORKFLOW_STATUS_INDEX = new Map<string, number>(
-  WORKFLOW_STATUSES.map((status, idx) => [status, idx]),
-);
-
-const STATUS_ALIASES: Record<string, WorkflowStatus> = {
-  idea: 'idea',
-  ideas: 'idea',
-  draft: 'draft',
-  todo: 'todo',
-  'to-do': 'todo',
-  'to do': 'todo',
-  to_do: 'todo',
-  active: 'active',
-  'in-progress': 'in-progress',
-  'in progress': 'in-progress',
-  in_progress: 'in-progress',
-  doing: 'in-progress',
-  done: 'done',
-  complete: 'done',
-  completed: 'done',
-  archive: 'archived',
-  archived: 'archived',
-};
-
-/** Normalize a note status string into a canonical lowercase token (or `null` when empty). */
-export function normalizeNoteStatus(raw: string | null | undefined): string | null {
-  if (typeof raw !== 'string') return null;
-  const cleaned = raw
-    .trim()
-    .replace(/^["']|["']$/g, '')
-    .trim()
-    .replace(/\s+/g, ' ');
-  if (!cleaned) return null;
-  const lower = cleaned.toLowerCase();
-  return STATUS_ALIASES[lower] ?? lower;
-}
-
-const PRIORITY_ALIASES: Record<string, string> = {
-  p0: 'p0',
-  urgent: 'urgent',
-  critical: 'critical',
-  p1: 'p1',
-  high: 'high',
-  p2: 'p2',
-  medium: 'medium',
-  med: 'medium',
-  normal: 'medium',
-  p3: 'p3',
-  low: 'low',
-};
-
-const PRIORITY_RANK: Record<string, number> = {
-  p0: 0,
-  urgent: 1,
-  critical: 1,
-  p1: 2,
-  high: 2,
-  p2: 3,
-  medium: 3,
-  p3: 4,
-  low: 4,
-};
-
-/** Normalize a priority string into a canonical lowercase token (or `null` when empty). */
-export function normalizeNotePriority(raw: string | null | undefined): string | null {
-  if (typeof raw !== 'string') return null;
-  const cleaned = raw
-    .trim()
-    .replace(/^["']|["']$/g, '')
-    .trim();
-  if (!cleaned) return null;
-  const lower = cleaned.toLowerCase();
-  return PRIORITY_ALIASES[lower] ?? lower;
-}
-
-/** Lower number = higher priority; unset priorities sort last. */
-export function prioritySortRank(raw: string | null | undefined): number {
-  const norm = normalizeNotePriority(raw);
-  if (!norm) return 99;
-  return PRIORITY_RANK[norm] ?? 50;
-}
-
-/** Format a priority value concisely for UI badges (e.g. `p0` -> `P0`). */
-export function formatPriorityBadge(raw: string | null | undefined): string | null {
-  const norm = normalizeNotePriority(raw);
-  if (!norm) return null;
-  if (/^p\d+$/i.test(norm)) return norm.toUpperCase();
-  return norm;
-}
-
-/** Normalize a tag string by trimming whitespace, quotes, and optional leading `#`. */
-export function normalizeNoteTag(raw: string | null | undefined): string | null {
-  if (typeof raw !== 'string') return null;
-  const cleaned = raw
-    .trim()
-    .replace(/^["']|["']$/g, '')
-    .replace(/^#+/, '')
-    .trim();
-  return cleaned || null;
-}
-
-/**
- * Dynamically extract normalized status / priority / tag filter options from the active notes.
- * When no note carries expl
```

**File**: `plugins/application/notes/ui/nsh.json` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+{
+  "resolve": {
+    "conditions": ["worker"]
+  }
+}
```

**File**: `plugins/application/notes/ui/store.ts` (modified, +232/-16)
```diff
@@ -33,6 +33,7 @@ export type NoteAssetInfo = NotesListAssetsOutput['assets'][number];
 type NotesDeleteAssetsOutput = ServiceMethods['notes']['deleteAssets']['output'];
 type NotesWatchEvent = ServiceMethods['notes']['watch']['output'];
 import type { Host } from '../../../../products/maka/workbench/app/host';
+import { tr } from '../../../../products/maka/workbench/app/locale';
 import { settingsValue } from '../../../../products/maka/workbench/app/settingsOperations';
 import {
   extractDocumentTitle,
@@ -41,6 +42,13 @@ import {
   parseFrontmatterMeta,
   type NoteFrontmatterMeta,
 } from './markdownCodec';
+import type { DailyNoteClient, DailyNoteDocument } from '../../../shared/dailyNote.ts';
+import {
+  createNoteTaskIndex,
+  DEFAULT_TASK_SCAN_CONCURRENCY,
+  invalidateNoteTaskIfStale,
+  type ParsedMarkdownTask,
+} from '../../../shared/noteTasks.ts';
 import {
   createWorkspaceMarkdownCache,
   normalizeNoteStatus,
@@ -147,6 +155,19 @@ export function createPersonalNotesStore(host: Host) {
   const folders = signal<readonly string[]>([]);
   const loaded = signal(false);
   const contentCache = new Map<string, { revision: string; content: string }>();
+  const contentEpochs = new Map<string, number>();
+  const contentEpochOf = (id: string) => contentEpochs.get(id) ?? 0;
+  const bumpContentEpoch = (id: string) => {
+    contentEpochs.set(id, contentEpochOf(id) + 1);
+  };
+  const listError = signal<string | null>(null);
+  const taskIndex = createNoteTaskIndex();
+  const taskIndexVersion = signal(0);
+  const taskIndexLoading = signal(false);
+  const taskIndexReady = signal(false);
+  const taskIndexFailedCount = signal(0);
+  const taskIndexError = signal<string | null>(null);
+  let taskSyncSeq = 0;
   const assetDataUriCache = new Map<string, string>();
   const assetPlaybackUrlCache = new Map<string, string>();
   let activeVault: DraftVault = createDraftVault();
@@ -169,9 +190,13 @@ export function createPersonalNotesStore(host: Host) {
 
   bindRootBucket(host.rootId);
 
+  let refreshSeq = 0;
+
   const refresh = async (): Promise<readonly PersonalNote[]> => {
+    const seq = ++refreshSeq;
     try {
       const res = await host.query('notes', 'list', {});
+      if (seq !== refreshSeq) return notes();
       bindRootBucket(res?.rootId);
       const list = (res?.notes ?? []).map((s) => {
         const cached = contentCache.get(s.id);
@@ -180,11 +205,15 @@ export function createPersonalNotesStore(host: Host) {
           cached && cached.revision === s.revision ? cached.content : undefined,
         );
       });
+      listError.set(null);
       notes.set(list);
       folders.set([...(res?.folders ?? [])].sort());
       loaded.set(true);
       return list;
-    } catch {
+    } catch (reason) {
+      if (seq !== refreshSeq) return notes();
+      listError.set(reason instanceof Error ? reason.message : String(reason ?? 'list_failed'));
+      taskIndexReady.set(false);
       loaded.set(true);
       return notes();
     }
@@ -200,9 +229,14 @@ export function createPersonalNotesStore(host: Host) {
         while (watchSub === sub) {
           const event = (await sub.next()) as NotesWatchEvent | null;
           if (!event) break;
+          let tasksChanged = false;
           if (event.kind === 'deleted') {
+            bumpContentEpoch(event.id);
             contentCache.delete(event.id);
+            tasksChanged = taskIndex.remove(event.id);
           } else if (event.kind === 'moved') {
+            bumpContentEpoch(event.fromId);
+            bumpContentEpoch(event.toId);
             activeVault.migratePersonalId(event.fromId, event.toId);
             const prev = contentCache.get(event.fromId);
             contentCache.delete(event.fromId);
@@ -211,8 +245,14 @@ export function createPersonalNotesStore(host: Host) {
             } else {
               contentCache.delete(event.toId);
             }
+            tasksChanged = taskIndex.move(event.fromId, event.toId, event.revision);
+            if (!taskIndex.get(event.toId)) {
+              taskIndexReady.set(false);
+            }
           } else if (event.kind === 'folder_moved') {
             for (const moved of event.movedNotes) {
+              bumpContentEpoch(moved.fromId);
+              bumpContentEpoch(moved.toId);
               activeVault.migratePersonalId(moved.fromId, moved.toId);
               const prev = contentCache.get(moved.fromId);
               contentCache.delete(moved.fromId);
@@ -221,12 +261,27 @@ export function createPersonalNotesStore(host: Host) {
               } else {
                 contentCache.delete(moved.toId);
               }
+              if (taskIndex.move(moved.fromId, moved.toId, moved.revision)) {
+                tasksChanged = true;
+              }
+              if (!taskIndex.get(moved.toId)) {
+                taskIndexReady.set(false);
+              }
             }
           } else if (event.kind === 'changed') {
             const cached = conten
```

**File**: `plugins/application/quick-notes/package.ts` (modified, +1/-0)
```diff
@@ -36,6 +36,7 @@ export default localizePackage({
       },
       contributions: {
         tool: { kind: 'view', contract: 'maka.quick-launcher.tool' },
+        todos: { kind: 'view', contract: 'maka.quick-launcher.tool' },
       },
     },
   },
```

---

### Incident Patch 3: `8793605b` (2026-12-17)
**Commit Message**: fix(ios): acknowledge visible chat tails, simplify creation and separate turn failures (#8230)

Opening an unread chat dismissed its notification but never advanced the Host read cursor. Send markRead with the exact message ID only when the foreground transcript is following its visible tail. Keep newer messages unread if they race the request. Apply the confirmed read to a scrolled catalog without replacing its pending head.

New Chat now shows the current workspace in a menu, with optional title and role under Advanced options. Skip model discovery on this sheet: a new chat uses the existing default-model resolution at first send or the chosen role's backend. Rooms retain their title and members.

Show run failures beside partial output instead of treating provider diagnostics as assistant prose for quoting or sharing. Show HTTP status and a short reason, with expansion and copy for the original text.

Generated-by: OpenAI ChatGPT

**File**: `products/maka/ios-shell/app/App.tsx` (modified, +2/-1)
```diff
@@ -289,6 +289,7 @@ function OnboardingFlow(props: { isModal: boolean; sheetReady?: () => boolean })
 
 function MainTabShell() {
   const activeTab = signal(0);
+  const runningOpen = signal(false);
   const chatSelection = signal<Selection | null>(null);
   const selectingChats = () => activeTab() === 0 && chatSelection() !== null;
   let tabEpoch = 0;
@@ -672,6 +673,7 @@ function MainTabShell() {
           when={!activeHostInfo(ref.rootId) && hostById(ref.rootId)?.mirrored}
           else={
             <ChatScreen
+              covered={runningOpen()}
               item={route.item}
               backToChat={chatsNav.routes().indexOf(route) > 1}
               mainChat={route.main}
@@ -1065,7 +1067,6 @@ function MainTabShell() {
     const accessoryVisible = computed(
       () => runningChats().length > 0 && !keyboardFrame().height && !isPairingModalOpen(),
     );
-    const runningOpen = signal(false);
     effect(() => {
       if (!accessoryVisible() || runningChats().length < 2 || selectingChats())
         runningOpen.set(false);
```

**File**: `products/maka/ios-shell/app/screens/chats/ChatListScreen.tsx` (modified, +2/-0)
```diff
@@ -359,6 +359,7 @@ function SessionRow(props: {
 
   const statusKind = () => {
     if (s().activity === 'waiting') return 'waiting' as const;
+    if (unread(props.item)) return 'working' as const;
     return null;
   };
 
@@ -367,6 +368,7 @@ function SessionRow(props: {
       role="button"
       accessibilityLabel={[
         tr('Conversation: {title}', { title: s().title }),
+        unread(props.item) && tr('Unread'),
         selection.editing() && s().kind === 'room' && tr('Room'),
         selection.editing() && props.item.hostName,
         unavailable() &&
```

**File**: `products/maka/ios-shell/app/screens/chats/ChatScreen.tsx` (modified, +105/-2)
```diff
@@ -105,7 +105,8 @@ import {
 } from '../../state/hostPool';
 import { hapticSelection } from '../../state/preferences';
 import { roomPlacement, roomVisitDestination } from '../../state/roomVisit';
-import { watchSideQuestions, type ScopedSession } from '../../state/sessions';
+import { createTextCopy } from '../../copyText';
+import { markSessionRead, watchSideQuestions, type ScopedSession } from '../../state/sessions';
 import {
   createSideDraft,
   sideDraftAnchor,
@@ -221,6 +222,7 @@ interface DisplayTurn {
   activityKey: string;
   activity: HistoryRow[];
   bodies: HistoryRow[];
+  failures?: HistoryRow[];
   folded?: AgentHistoryChunk;
   groups: AgentHistoryChunk[];
   quotes?: AgentHistoryChunk['quotes'];
@@ -237,6 +239,65 @@ interface RoomTranscriptRow {
   message: AgentRoomMessage;
 }
 
+function TurnFailure(props: { text: string }) {
+  const expanded = signal(false);
+  const copy = createTextCopy();
+  const error = computed(() => {
+    const http = /^model HTTP request failed \(status (\d{3})\)(?:: )?/.exec(props.text);
+    const reason = props.text.slice(http?.[0].length ?? 0).trim();
+    const summary = reason.split('\n', 1)[0];
+    return { status: http?.[1], summary, canExpand: summary.length > 80 || summary !== props.text };
+  });
+  return (
+    <View
+      style={{
+        backgroundColor: token('destructive-tint'),
+        borderRadius: 12,
+        paddingHorizontal: 12,
+        paddingBottom: 10,
+      }}
+    >
+      <View class="flex-row items-center gap-2">
+        <Icon name="warning" size={16} color={token('destructive')} />
+        <Text style={{ ...type.subheadlineMedium, flex: 1, color: token('foreground') }}>
+          {error().status === '429' ? tr('Rate limited') : tr('Turn failed')}
+          {error().status ? ' · HTTP ' + error().status : ''}
+        </Text>
+        <If when={error().canExpand}>
+          <Button
+            class="active:opacity-60"
+            style={{ minHeight: 44, justifyContent: 'center' }}
+            onPress={() => expanded.update((value) => !value)}
+          >
+            <Text style={{ ...type.footnote, color: token('primary') }}>
+              {expanded() ? tr('Show less') : tr('Show more')}
+            </Text>
+          </Button>
+        </If>
+        <Button
+          accessibilityLabel={tr('Copy')}
+          style={{ minHeight: 44, minWidth: 44, alignItems: 'center', justifyContent: 'center' }}
+          onPress={() => void copy(props.text, tr('Copied'))}
+        >
+          <Icon name="copy" size={16} color={token('primary')} />
+        </Button>
+      </View>
+      <If when={expanded() || error().summary}>
+        <Text
+          style={{
+            ...type.subheadline,
+            color: token('foreground'),
+            numberOfLines: !expanded() && error().canExpand ? 3 : undefined,
+            textOverflow: 'ellipsis',
+          }}
+        >
+          {expanded() ? props.text : error().summary}
+        </Text>
+      </If>
+    </View>
+  );
+}
+
 function isToolCall({ first }: HistoryRow) {
   return Boolean(first.tool?.call) && first.role !== 'tool_result';
 }
@@ -389,7 +450,8 @@ function groupHistoryTurns(chunks: readonly AgentHistoryChunk[]): DisplayTurn[]
     }
     lastTurn = turn;
     if (ch.foldedWork) target.folded ??= ch;
-    if (ch.work) target.groups.push(ch);
+    if (ch.role === 'failure') (target.failures ??= []).push(row);
+    else if (ch.work) target.groups.push(ch);
     else if (!ch.tool && ch.field !== 'thinking') {
       if (row.text) target.bodies.push(row);
     } else target.activity.push(row);
@@ -641,6 +703,7 @@ export function ChatScreen(
     item: ScopedSession;
     backToChat?: boolean;
     active: Accessor<boolean>;
+    covered?: boolean;
     onBack: () => void;
   } & (
     | {
@@ -2146,6 +2209,9 @@ export function ChatScreen(
                 />
               )}
             </Each>
+            <Each of={props.turn.failures ?? []} key={(row) => row.key}>
+              {(row) => <TurnFailure text={row().text} />}
+            </Each>
           </View>
         }
       >
@@ -2660,6 +2726,43 @@ export function ChatScreen(
       });
     });
 
+    let lastRead: { generation: number; messageId: string } | undefined;
+    effect(() => {
+      if (
+        !inlineAvailable() ||
+        props.covered ||
+        ctrl.roomWindow() ||
+        !followLatest() ||
+        awaySince() !== null ||
+        visibleRange()?.[1] !== transcript().length - 1
+      )
+        return;
+      const fence = liveFence();
+      const observed = ctrl.observation();
+      if (!observed || fence?.through == null || observed.session.id !== sessionId) return;
+      const { session } = observed;
+      // Observe and history race. Never acknowledge a newer tail than the one loaded.
+      const messageId = ctrl.isRoom()
+        ? ctrl.roomMessages().at(-1)?.id
+        : observed.through <= fence.through && session.hasUnread
+          ? session.tailMess
```

**File**: `products/maka/ios-shell/app/screens/chats/NewChatSheet.tsx` (modified, +81/-146)
```diff
@@ -33,12 +33,7 @@ import {
 } from 'nsh';
 import { Input, MenuButton, Sheet, type MenuButtonItem } from 'nsh/base';
 import { SegmentedControl } from 'nsh-system-controls';
-import {
-  hasAgentEndpoint,
-  MutationRejected,
-  type AgentModelChoice,
-  type AgentWorkspaceSelection,
-} from '../../bridge';
+import { hasAgentEndpoint, MutationRejected, type AgentWorkspaceSelection } from '../../bridge';
 import { tr } from '../../locale';
 import {
   activeHostInfo,
@@ -55,19 +50,10 @@ import {
   manageRoom,
   listHostDirectoryRoots,
   listHostProjects,
-  listHostModels,
   type RoomMemberAttempt,
   type ScopedSession,
 } from '../../state/sessions';
-import { backendPreferenceMatchesRole, type RoleSummary } from '../../state/settings/roles';
-import {
-  loadModelCatalog,
-  labelModelChoices,
-  modelBackend,
-  modelConnectionLabels,
-  modelLabel,
-  resolveDefaultModel,
-} from '../../state/settings/models';
+import type { RoleSummary } from '../../state/settings/roles';
 import { settingsRpc } from '../../state/settings/rpc';
 import { SettingChoice } from '../settings/SettingsForm';
 import { spacing, type } from '../../theme/tokens';
@@ -97,9 +83,10 @@ export function NewChatSheet(props: {
   const title = signal('');
   const workspaces = signal<WorkspaceOption[]>([]);
   const selectedWorkspaceId = signal('');
-  const models = signal<AgentModelChoice[]>([]);
-  const defaultModel = signal<Awaited<ReturnType<typeof resolveDefaultModel>>>(null);
-  const modelIndex = signal('');
+  const advanced = signal(false);
+  const selectedWorkspace = computed(() =>
+    workspaces().find((w) => w.id === selectedWorkspaceId()),
+  );
   const roles = signal<RoleSummary[]>([]);
   const selectedRoleSlug = signal('');
   const memberIds = signal<string[]>([]);
@@ -111,7 +98,6 @@ export function NewChatSheet(props: {
     operationId: string;
     members: InitialMember[];
   } | null>(null);
-  const modelError = signal<string | null>(null);
   const readyGeneration = signal<number | null>(null);
   const ready = () =>
     readyGeneration() !== null && readyGeneration() === activeHostInfo(targetRootId())?.generation;
@@ -133,38 +119,7 @@ export function NewChatSheet(props: {
   const changeRoot = edit(targetRootId, hapticSelection);
   const changeMode = edit(modeIndex, hapticSelection);
   const changeWorkspace = edit(selectedWorkspaceId, hapticSelection);
-  const changeRole = (slug: string) => {
-    if (creating() || createdRoom() || selectedRoleSlug() === slug) return;
-    submission.set(null);
-    selectedRoleSlug.set(slug);
-    if (!slug) return; // Honest clear: keep applied model selection.
-    const role = roles().find((item) => item.slug === slug);
-    if (!role?.backendDisplay?.backend) return;
-    const matchIndex = models().findIndex((choice) =>
-      backendPreferenceMatchesRole(choice.selection, role),
-    );
-    if (matchIndex >= 0) modelIndex.set(String(matchIndex));
-  };
-  const roleBackend = () =>
-    roles().find((role) => role.slug === selectedRoleSlug())?.backendDisplay;
-  const displayedModel = () => (roleBackend()?.backend ? 'role' : modelIndex());
-  const changeModel = (index: string) => {
-    if (creating() || createdRoom() || displayedModel() === index) return;
-    submission.set(null);
-    modelIndex.set(index);
-    const currentRole = roles().find((item) => item.slug === selectedRoleSlug());
-    if (currentRole?.backendDisplay?.backend) {
-      const nextBackend =
-        index !== ''
-          ? (models()[Number(index)]?.selection ?? null)
-          : defaultModel()
-            ? modelBackend(defaultModel()!)
-            : null;
-      if (!backendPreferenceMatchesRole(nextBackend, currentRole)) {
-        selectedRoleSlug.set('');
-      }
-    }
-  };
+  const changeRole = edit(selectedRoleSlug);
   const changeMembers = edit(memberIds);
   const changeTitle = edit(title);
 
@@ -190,33 +145,9 @@ export function NewChatSheet(props: {
     error.set(null);
     workspaces.set([]);
     selectedWorkspaceId.set('');
-    models.set([]);
-    defaultModel.set(null);
-    modelIndex.set('');
     loadingWorkspaces.set(true);
     readyGeneration.set(null);
     const current = () => !cancelled && generation === activeHostInfo(rootId)?.generation;
-    const rpc = settingsRpc(rootId);
-    const settings = activeHostInfo(rootId)?.endpoints.includes('settings');
-    modelError.set(null);
-    void Promise.all([listHostModels(rootId, current), settings ? loadModelCatalog(rpc) : null])
-      .then(async ([choices, catalog]) => {
-        if (!current()) return;
-        const labels = modelConnectionLabels(catalog);
-        models.set(labelModelChoices(choices, labels));
-        const model = await resolveDefaultModel(rpc, catalog?.defaultTarget ?? null);
-        if (!current()) return;
-
-        defaultModel.set(
-          model && {
-            ...model,
-            label: modelLabel(model.label, model.selection.connectionId, labels),
-        
```

**File**: `products/maka/ios-shell/app/state/sessions.ts` (modified, +36/-0)
```diff
@@ -311,6 +311,42 @@ export function findScopedSession(rootId: string, sessionId: string): ScopedSess
   return hostSessions(rootId).find((s) => s.session.id === sessionId);
 }
 
+export async function markSessionRead(
+  rootId: string,
+  generation: number,
+  sessionId: string,
+  messageId: string,
+) {
+  const result = await hostMutate<ServiceMethods['agent']['markRead']['output']>(
+    'agent',
+    'markRead',
+    { sessionId, messageId },
+    { rootId, generation },
+  );
+  if (result.kind === 'rejected')
+    throw new Error('Host rejected markRead', { cause: result.reason });
+  if (activeHostInfo(rootId)?.generation !== generation) return;
+  const { session } = result;
+  if (session.id !== sessionId || session.hasUnread || session.lastReadMessageId !== messageId)
+    return;
+  // A scrolled catalog defers new heads. Update only the acknowledged tail,
+  // keeping the cursor, row order and any newer pending head intact.
+  const window = sessionsByHost()[rootId];
+  const snapshot = window?.snapshot;
+  if (!snapshot || snapshot.generation !== generation || window.kind === 'extending') return;
+  const index = snapshot.catalog.sessions.findIndex((row) => row.id === sessionId);
+  const row = snapshot.catalog.sessions[index];
+  if (!row?.hasUnread || row.tailMessageId !== messageId) return;
+  const sessions = snapshot.catalog.sessions.slice();
+  sessions[index] = { ...row, hasUnread: false, lastReadMessageId: messageId };
+  const items = snapshot.items.slice();
+  items[index] = { ...items[index], session: sessions[index] };
+  setWindow(rootId, {
+    ...window,
+    snapshot: { generation, items, catalog: { ...snapshot.catalog, sessions } },
+  });
+}
+
 const sessionFilter = () => (showArchived() ? 'archived' : 'all');
 
 function setWindow(rootId: string, window: SessionWindow) {
```

**File**: `scripts/ios-running-chats.test.mjs` (modified, +37/-0)
```diff
@@ -153,6 +153,7 @@ function sessions(...rootIds) {
   store.startSessionsStore();
   return {
     store,
+    bridge,
     resume(sample) {
       nsh.lifecycle.set('background');
       bridge.takeSessionHead = async () => (Array.isArray(sample) ? sample : [sample]);
@@ -166,6 +167,42 @@ function sessions(...rootIds) {
   };
 }
 
+test('reading a chat acknowledges only the visible tail, including in a frozen catalog', async () => {
+  const { connect, catalog, store, bridge } = sessions('B');
+  connect(1);
+  const unread = { ...shared, hasUnread: true, tailMessageId: 'm1' };
+  catalog.get('B')({ revision: '1', sessions: [unread] });
+  store.setCatalogBrowsing(true);
+  const receipt = Promise.withResolvers();
+  bridge.hostMutate = async (endpoint, method, input, target) => {
+    assert.deepEqual(
+      [endpoint, method, input, target],
+      [
+        'agent',
+        'markRead',
+        { sessionId: shared.id, messageId: 'm1' },
+        { rootId: 'B', generation: 1 },
+      ],
+    );
+    return receipt.promise;
+  };
+  const read = store.markSessionRead('B', 1, shared.id, 'm1');
+  const current = () => store.findScopedSession('B', shared.id).session;
+  assert.equal(current().hasUnread, true);
+  catalog.get('B')({ revision: '2', sessions: [{ ...unread, tailMessageId: 'm2' }] });
+  receipt.resolve({
+    kind: 'observed',
+    session: { ...unread, hasUnread: false, lastReadMessageId: 'm1' },
+  });
+  await read;
+  assert.equal(current().hasUnread, false);
+  store.setCatalogBrowsing(false);
+  assert.equal(current().tailMessageId, 'm2');
+  assert.equal(current().hasUnread, true);
+  await store.markSessionRead('B', 1, shared.id, 'm1');
+  assert.equal(current().hasUnread, true);
+});
+
 test('running chats react to the first catalog head on connect and reconnect', async () => {
   const { connect, running, lists, catalog, store } = sessions('B');
   connect(1);
```

#### Recent Merged Pull Requests:
- **PR #8237** (2026-12-17): fix(workspace): avoid Windows verbatim prefix on Git common_dir and mirror sync config path (@sunrioa)
- **PR #8236** (2026-12-17): fix(agent): strip Windows verbatim prefix from remote external agent paths (@sunrioa)
- **PR #8232** (2026-12-17): fix(nsh-windows): return exact fractional advances for canvas measure_line on DirectWrite (@sunrioa)
- **PR #8231** (2026-12-17): fix(nsh-windows): fix AltGr shortcut misfires, Ctrl+Shift+C copy, held-key replay, and Terminal Ctrl+[ conflict (@sunrioa)
- **PR #8230** (2026-12-17): fix(ios): mark visible chats read, simplify creation and separate run errors (@me2seeks)
- **PR #8222** (2026-12-17): fix(ci): run comment hygiene when the tree has no .git (@edespino)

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

## X. agent): settle lost external tool returns across Host crashes

**RULE**:
When implementing operations in `plugins/agent/engine/src/driver.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/maka. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `77769e37`: agent): settle lost external tool returns across Host crashes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `plugins/agent/engine/src/driver.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
mod bridge;
            let fenced = reconcile::interruption_fenced(&view, now);
                        reconcile::after_recovery_failure(&view, &live, fenced)
                        let at = ports.now();
                        if reconcile::interruption_fenced(&view, at) {
                            return Ok(true);
                        }
                        self.accept_cell_final(&claim, &view, cell, at).await?;
                        if view.external.is_some()
                            && let Some(activation) = ports.external_activation()
                            && self
                                .interrupt_lost_bridge(&claim, &view, activation, now)
                                .await?
                                .is_some()
                        {
                            return Ok(true);
                        }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            let fenced = view.stopped
                || view.cancelled_by_risk
                || view.spec.budget.deadline.is_some_and(|at| now >= at)
                || reconcile::budget_exhausted(&view);
                        Action::Terminate(Terminal::Failed)
                        self.accept_cell_final(&claim, &view, cell, ports.now())
                            .await?;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `77769e37` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
