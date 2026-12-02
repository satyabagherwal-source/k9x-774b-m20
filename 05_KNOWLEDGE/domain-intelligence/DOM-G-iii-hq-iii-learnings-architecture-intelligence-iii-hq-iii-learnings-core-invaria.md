# Domain G — Architecture Intelligence: Architecture Intelligence: iii-hq-iii-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "iii-hq-iii-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T14:24:01.998Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-iii-hq-iii-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [iii-hq-iii-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T14:24:01.998Z`  
> **Learning ID**: `LEARN-EVO-iii-hq-iii-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 84%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from iii-hq-iii-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/iii-hq-iii-learnings.md`  
> **Source**: github ([https://github.com/iii-hq/iii](https://github.com/iii-hq/iii))  
> **Source Version**: `e5702d5d`  
> **License**: PERMISSIVE_OPEN_SOURCE  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T14:23:44.098Z  
> **Learning ID**: `learn-github-iii-hq-iii`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): iii-hq/iii

> **Canonical Artifact**: `07_PROJECT_LEARNING/iii-hq-iii-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/iii-hq/iii](https://github.com/iii-hq/iii))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-02T14:23:43.961Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `iii-hq/iii`
- **Description**: Effortlessly compose, extend, observe, discover, and react to every service in real-time for the first time ever.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 18981 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/iii-compose/src/engine.rs`
```
// Copyright Motia LLC and/or licensed to Motia LLC under one or more
// contributor license agreements. Licensed under the Elastic License 2.0;
// you may not use this file except in compliance with the Elastic License 2.0.
// This software is patent protected. We welcome discussions - reach out at team@iii.dev
// See LICENSE and PATENTS files for details.

//! The daemon's own connection to the engine.
//!
//! The daemon is an ordinary worker: it connects with the SDK, registers in
//! `default` as `compose`, and exposes `compose::*` there — where a call
//! with no namespace flag lands. One connection serves every project it holds,
//! whatever namespaces those declare.
//!
//! It is also the daemon's window into the engine: readiness is "the child
//! showed up in `engine::workers::list` under `(namespace, container)`", and
//! configuration is fetched here before any child is spawned.

use std::time::Duration;

use iii_sdk::{IIIClient, InitOptions, protocol::CallRequest, register_worker};

use serde_json::{Value, json};

use crate::{
    error::{ComposeError, Result},
    lifecycle::Child,
};

/// How often readiness is re-checked. Short enough that a fast worker is not
/// held back, long enough not to hammer the engine for a minute.
const READINESS_POLL_INTERVAL: Duration = Duration::from_millis(200);

/// Where a worker lands when it does not know about namespaces, and where the
/// engine serves its own functions.
///
/// The daemon lives in its own namespace, and the SDK sends a worker's calls
/// there unless told otherwise. `configuration::*` and `engine::*` are compiled
/// into the engine and exist only here, so every call the daemon makes to one
/// names this namespace. Unqualified, they would look for the engine's
/// functions in the daemon's own and find nothing.
const DEFAULT_NAMESPACE: &str = "default";

/// Budget for a single introspection or configuration call.
const CALL_TIMEOUT_MS: u64 = 10_000;

pub struct EngineClient {
    client: IIIClient,
    /// Namespace this daemon registered in — the same one `compose::*` lands
    /// in. Children live in the *project* namespace, which is separate.
    namespace: String,
    /// The managed engine has exited: no call over this bus can be answered.
    exited: std::sync::atomic::AtomicBool,
}

/// The last few lines a container printed, for an error that would otherwise
/// carry only an exit code.
///
/// Bounded on both axes — a handful of lines, and each one cut — because this
/// travels inside an error message that a caller will see on one terminal
/// line. The whole log stays on disk; `compose::status` says where.
fn log_tail(log_dir: &std::path::Path, container: &str) -> Option<String> {
    const LINES: usize = 5;
    const WIDTH: usize = 200;

    let text = std::fs::read_to_string(log_dir.join(format!("{container}.log"))).ok()?;
    // What the container said: the file's header and each record's stream tag are the log's.
    let tail: Vec<&str> = text
        .lines()
        .filter_map(crate::logs::message_of)
        .filter(|line| !line.trim().is_empty())
        .rev()
        .take(LINES)
        .collect();
    if tail.is_empty() {
        return None;
    }
    Some(
        tail.into_iter()
            .rev()
            .map(|line| {
                let trimmed: String = line.chars().take(WIDTH).collect();
                format!("  {trimmed}")
            })
            .collect::<Vec<_>>()
            .join("\n"),
    )
}

/// Whether a call failure is the configuration worker reporting an
/// unregistered id, as opposed to anything that went wrong reaching it.
///
/// The distinction is the whole of fetch-or-fail: one means "nothing stored
/// yet", the other means "we do not know what is stored", and only the second
/// is a reason to refuse to start.
fn is_not_found(error: &iii_sdk::Error) -> bool {
    matches!(error, iii_sdk::Error::Remote { code, .. } if code == "NOT_FOUND")
}

/// What the engine showed for one container before compose started it.
///
/// Readiness reports differences, so it needs a "before" that predates the
/// child. See [`EngineClient::readiness_baseline`].
#[derive(Debug, Clone, Default)]
pub struct ReadinessBaseline {
    /// Workers already in the project namespace.
    present: Vec<String>,
    /// `(function id, namespace)` already owned by this container name.
    functions: Vec<(String, String)>,
    /// A worker of this name was already in `default`, so one showing up there
    /// is not evidence that ours ignored `III_NAMESPACE`.
    stray: bool,
}

impl EngineClient {
    /// A client that never starts a connection thread, for isolated unit tests.
    #[cfg(test)]
    pub(crate) fn disconnected() -> Self {
        Self {
            client: IIIClient::new("ws://127.0.0.1:1/ws"),
            namespace: "status-test".to_string(),
            exited: Default::default(),
        }
    }

    /// Connects as `daemon_id` in `namespace`, the same one its containers
    /// register in.
    ///
    /// A second daemon on the same pair collides on `(namespace, worker_name)`
    /// and the engine rejects it fatally — see [`EngineClient::fatal_error`].
    /// Two copies of one project are a duplicate, not two projects.
    pub fn connect(address: &str, daemon_id: &str, namespace: &str) -> Self {
        let mut metadata = iii_sdk::iii::WorkerMetadata {
            name: daemon_id.to_string(),
            description: Some("compose daemon".to_string()),
            ..Default::default()
        };
        metadata.namespace = Some(namespace.to_string());

        let client = register_worker(
            address,
            InitOptions {
                metadata: Some(metadata),
                namespace: Some(namespace.to_string()),
                ..Default::default()
            },
        );

        Self {
            client,
            namespace: namespace.to_string(),
            exited: Default::default(),
        }
    }

    pub fn client(&self) -> &IIIClient {
        &self.client
    }

    /// Records that the managed engine exited, so teardown stops asking it.
    pub fn mark_exited(&self) {
        self.exited.store(true, std::sync::atomic::Ordering::SeqCst);
    }

    pub fn has_exited(&self) -> bool {
        self.exited.load(std::sync::atomic::Ordering::SeqCst)
    }

    pub fn namespace(&self) -> &str {
        &self.namespace
    }

    /// Whether the socket is up right now.
    ///
    /// The SDK reconnects on its own and replays the daemon's registrations,
    /// but says nothing about the children — so the daemon polls this to notice
    /// the connection coming back and re-check the project against the engine.
    pub fn is_connected(&self) -> bool {
        matches!(
            self.client.get_connection_state(),
            iii_sdk::runtime::IIIConnectionState::Connected
        )
    }

    /// The registration rejection that stopped this daemon, if any. Populated
    /// when another daemon already holds this `--id`.
    pub fn fatal_error(&self) -> Option<iii_sdk::Error> {
        self.client.fatal_error()
    }

    /// Fetches a configuration entry from the configuration worker.
    ///
    /// Fetch-or-fail, with one deliberate exception. A configuration worker
    /// that errors or cannot be reached fails the container: starting it on
    /// defaults it did not ask for is a silent downgrade, and an http worker on
    /// the wrong port is worse than no http worker.
    ///
    /// An entry that simply *does not exist yet* is not that. The worker is
    /// what registers its own id, with its own schema, on the boot compose
    /// would be refusing — so treating a first boot as a fetch failure
    /// deadlocks every project that names a configuration before it has ever
    /// run. Absent resolves to `None`: the layer contributes nothing, and what
    /// the compose file declares still reaches the child.
    pub async fn fetch_config(&self, name: &str) -> Result<Option<serde_yaml::Value>> {
        let response = match self
            .client
            .call(
                CallRequest {
                    function_id: "configuration::get".to_string(),
                    // Use the current configuration, preserving raw env placeholders.
                    payload: json!({ "id": name, "raw": true }),
                    action: None,
                    timeout_ms: Some(CALL_TIMEOUT_MS),
                }
                .namespace(DEFAULT_NAMESPACE),
            )
            .await
        {
            Ok(response) => response,
            Err(source) if is_not_found(&source) => return Ok(None),
            Err(source) => {
                return Err(ComposeError::ConfigFetchFailed {
                    name: name.to_string(),
                    message: source.to_string(),
                });
            }
        };

        let value = response.get("value").cloned().unwrap_or(response);
        // Absence is NOT_FOUND; explicit null is a stored value, including
        // during migration. Never replace it with package defaults implicitly.
        serde_yaml::to_value(value)
            .map(Some)
            .map_err(|err| ComposeError::ConfigFetchFailed {
                name: name.to_string(),
                message: err.to_string(),
            })
    }

    /// Update active configuration before spawn without touching persistent storage.
    pub async fn set_config(&self, name: &str, value: serde_yaml::Value) -> Result<()> {
        let value = serde_json::to_value(value).map_err(|err| ComposeError::ConfigFetchFailed {
            name: name.into(),
            message: err.to_string(),
        })?;
        self.client
            .call(
                CallRequest {
                    function_id: "configuration::set".into(),
                    payload: json!({"id": name, "value": value, "flush": false}),
                    action: None,
                    timeout_ms: Some(CALL_TIMEOUT_MS),
                }
             
```

### Core Architecture Module: `crates/iii-compose/src/engine_compat.rs`
```
// Copyright Motia LLC and/or licensed to Motia LLC under one or more
// contributor license agreements. Licensed under the Elastic License 2.0;
// you may not use this file except in compliance with the Elastic License 2.0.
// This software is patent protected. We welcome discussions - reach out at team@iii.dev
// See LICENSE and PATENTS files for details.

//! The `iii_engine_version` range a worker manifest declares, checked against
//! the engine hosting Compose.
//!
//! The grammar is the node-semver subset the registry and the workers CI also
//! accept: `OP? MAJOR.MINOR.PATCH` comparators (`>=`, `>`, `<=`, `<`, `=`, `^`,
//! `~`), space-joined into sets (all must hold) and `||`-joined into a range
//! (any set may hold). A bare version means exactly that version.

use semver::{Op, Version, VersionReq};

const OPERATORS: [&str; 7] = [">=", "<=", ">", "<", "=", "^", "~"];

/// The refusal for a value outside the supported range grammar.
pub fn malformed_iii_engine_version(got: impl std::fmt::Debug) -> String {
    format!(
        "iii_engine_version must be a semver range like \">=0.26.0\" (comparators >=, >, <=, <, =, ^, ~ on MAJOR.MINOR.PATCH, joined by spaces or ||), got {got:?}"
    )
}

pub fn valid_iii_engine_version(range: &str) -> bool {
    parse_range(range).is_some()
}

/// Compatible when the engine's `MAJOR.MINOR.PATCH` satisfies any `||` set, so
/// `0.26.0-rc.2` counts as `0.26.0`.
pub fn check_iii_engine_requirement(
    worker: &str,
    range: &str,
    running: &Version,
) -> Result<(), String> {
    let worker = sanitize(worker);
    let Some(sets) = parse_range(range) else {
        return Err(format!("{worker}: {}", malformed_iii_engine_version(range)));
    };
    let base = Version::new(running.major, running.minor, running.patch);
    if sets.iter().any(|set| set.matches(&base)) {
        return Ok(());
    }
    let tail = if update_can_help(&sets, &base) {
        "run: iii update".to_string()
    } else {
        format!(
            "this iii is newer than {worker} supports \u{2014} install a version of {worker} that supports iii {running}"
        )
    };
    Err(format!(
        "{worker} requires iii {range}, running {running}; {tail}"
    ))
}

/// The engine version Compose checks manifests against: the binary hosting
/// it, which is the engine that runs the workers. `None` outside an engine.
pub fn running_engine_version() -> Option<Version> {
    crate::host_version().and_then(|raw| Version::parse(raw.trim().trim_start_matches('v')).ok())
}

/// One `VersionReq` per `||` set, or `None` when `range` is outside the grammar.
/// `VersionReq` reads a bare `1.2.3` as `^1.2.3` and joins comparators with
/// commas, so a bare version gets `=` and each set is comma-joined.
fn parse_range(range: &str) -> Option<Vec<VersionReq>> {
    if range.is_empty() || range.starts_with(is_space) || range.ends_with(is_space) {
        return None;
    }
    range
        .split("||")
        .map(|set| {
            let set = set.trim_matches(is_space);
            if set.is_empty() || set.chars().any(|c| c.is_whitespace() && !is_space(c)) {
                return None;
            }
            let comparators = set
                .split(is_space)
                .filter(|c| !c.is_empty())
                .map(comparator)
                .collect::<Option<Vec<_>>>()?;
            VersionReq::parse(&comparators.join(", ")).ok()
        })
        .collect()
}

/// `OP? MAJOR.MINOR.PATCH` with no leading zeros, normalised for `VersionReq`.
fn comparator(text: &str) -> Option<String> {
    let op = OPERATORS
        .iter()
        .find(|op| text.starts_with(*op))
        .copied()
        .unwrap_or("");
    let version = &text[op.len()..];
    let parts: Vec<&str> = version.split('.').collect();
    let numeric = |part: &&str| {
        !part.is_empty()
            && part.bytes().all(|b| b.is_ascii_digit())
            && (*part == "0" || !part.starts_with('0'))
    };
    if parts.len() != 3 || !parts.iter().all(numeric) {
        return None;
    }
    Some(format!("{}{version}", if op.is_empty() { "=" } else { op }))
}

fn is_space(c: char) -> bool {
    c.is_ascii_whitespace()
}

/// True when some `||` set fails only because the engine is too old for it.
fn update_can_help(sets: &[VersionReq], base: &Version) -> bool {
    sets.iter().any(|set| {
        set.comparators.iter().all(|c| {
            let single = VersionReq {
                comparators: vec![c.clone()],
            };
            single.matches(base) || {
                let floor = Version::new(c.major, c.minor.unwrap_or(0), c.patch.unwrap_or(0));
                match c.op {
                    Op::Greater | Op::GreaterEq => true,
                    Op::Less | Op::LessEq => false,
                    _ => *base < floor,
                }
            }
        })
    })
}

/// Drops terminal control and bidi-override characters so a worker name can't
/// rewrite the error line it appears in.
fn sanitize(name: &str) -> String {
    name.chars()
        .filter(|c| {
            !c.is_control()
                && !matches!(c, '\u{200E}' | '\u{200F}' | '\u{202A}'..='\u{202E}' | '\u{2066}'..='\u{2069}')
        })
        .collect()
}

#[cfg(test)]
mod tests {
    use super::*;

    fn v(s: &str) -> Version {
        Version::parse(s).unwrap()
    }

    fn ok(range: &str, running: &str) -> bool {
        check_iii_engine_requirement("http", range, &v(running)).is_ok()
    }

    #[test]
    fn rc_engine_satisfies_release_floor() {
        assert!(ok(">=0.26.0", "0.26.0-rc.2"));
    }

    #[test]
    fn older_engine_is_refused_with_update_hint() {
        assert_eq!(
            check_iii_engine_requirement("http", ">=0.26.0", &v("0.25.9")).unwrap_err(),
            "http requires iii >=0.26.0, running 0.25.9; run: iii update"
        );
    }

    #[test]
    fn too_new_engine_gets_a_different_hint() {
        let msg =
            |r: &str, run: &str| check_iii_engine_requirement("http", r, &v(run)).unwrap_err();
        for (r, run) in [("<0.28.0", "0.28.1"), ("^0.26.0", "0.27.0")] {
            let e = msg(r, run);
            assert!(
                e.contains("newer than http supports") && !e.contains("iii update"),
                "{e}"
            );
        }
        for (r, run) in [("^0.26.0", "0.25.0"), ("^0.25.0 || ^0.27.0", "0.26.0")] {
            assert!(msg(r, run).ends_with("run: iii update"), "{r}");
        }
    }

    #[test]
    fn caret_range_refuses_the_next_minor() {
        assert!(ok("^0.26.0", "0.26.4"));
        assert!(!ok("^0.26.0", "0.27.0"));
    }

    #[test]
    fn space_joined_comparators_must_all_hold() {
        assert!(ok(">=0.26.0 <0.28.0", "0.27.3"));
        assert!(!ok(">=0.26.0 <0.28.0", "0.28.0"));
    }

    #[test]
    fn any_or_set_may_hold() {
        assert!(ok("^0.25.0 || ^0.26.0", "0.25.4"));
        assert!(ok("^0.25.0 || ^0.26.0", "0.26.1"));
        assert!(!ok("^0.25.0 || ^0.26.0", "0.27.0"));
    }

    #[test]
    fn bare_version_means_exactly_that_version() {
        assert!(ok("0.26.0", "0.26.0"));
        assert!(ok("0.26.0", "0.26.0-rc.1"));
        assert!(!ok("0.26.0", "0.26.1"));
    }

    #[test]
    fn valid_iii_engine_version_follows_the_range_grammar() {
        for good in [
            ">=0.26.0",
            "^0.26.0",
            "~0.26.0",
            "=0.26.0",
            "0.26.0",
            ">=0.26.0 <0.28.0",
            "^0.25.0 || ^0.26.0",
            "^0.25.0||^0.26.0",
        ] {
            assert!(valid_iii_engine_version(good), "{good}");
        }
        for bad in [
            "",
            "0.26",
            "v0.26.0",
            ">=0.26.0-rc.1",
            ">=01.2.3",
            "0.26.x",
            "1.0.0 - 2.0.0",
            " >=0.26.0",
            ">=0.26.0 ",
            ">=0.26.0 ||",
            ">=0.26.0<0.28.0",
            "=>0.26.0",
            ">=0.26.0\u{a0}<0.28.0",
            ">=0.2\u{666}.0",
        ] {
            assert!(!valid_iii_engine_version(bad), "{bad:?}");
        }
    }

    #[test]
    fn malformed_range_is_refused() {
        let err = check_iii_engine_requirement("http", "0.26", &v("0.26.0")).unwrap_err();
        assert!(
            err.starts_with("http: iii_engine_version must be a semver range"),
            "{err}"
        );
    }

    #[test]
    fn worker_name_is_sanitized_in_errors() {
        let err = check_iii_engine_requirement("ht\x1b[31mtp\u{202E}", ">=0.26.0", &v("0.25.9"))
            .unwrap_err();
        assert!(
            !err.contains('\x1b') && !err.contains('\u{202E}'),
            "{err:?}"
        );
        assert!(err.starts_with("ht[31mtp requires iii >=0.26.0"), "{err:?}");
    }
}

```

### Core Architecture Module: `crates/iii-compose/src/hooks.rs`
```
// Copyright Motia LLC and/or licensed to Motia LLC under one or more
// contributor license agreements. Licensed under the Elastic License 2.0;
// you may not use this file except in compliance with the Elastic License 2.0.
// This software is patent protected. We welcome discussions - reach out at team@iii.dev
// See LICENSE and PATENTS files for details.

//! Container hooks.
//!
//! `pre_run` blocks the container's start and is budgeted: a hung migration
//! must fail the container instead of holding the whole graph. `post_run` fires
//! after the container's exit is confirmed and is not awaited by teardown. A
//! project supervisor still owns it, so shutdown waits for supervised hooks
//! and their timeout kills and reaps a cleanup script that hangs.
//!
//! Both run with the same environment and working directory as the container
//! itself, and both get their own process group so a timeout can take their
//! children down too.

use std::{process::Stdio, time::Duration};

use colored::Colorize;
use tokio::io::AsyncReadExt;
use tokio::sync::Mutex;

use crate::{
    manifest::StartSpec,
    report,
    spawn::{SpawnCtx, spawn_plan},
};

#[derive(Debug, thiserror::Error)]
pub enum HookError {
    #[error("{hook} could not start: {source}")]
    Spawn {
        hook: &'static str,
        #[source]
        source: std::io::Error,
    },

    #[error("{hook} failed with exit code {code}")]
    Failed { hook: &'static str, code: i32 },

    #[error("{hook} timed out after {}s", timeout.as_secs())]
    Timeout {
        hook: &'static str,
        timeout: Duration,
    },
}

impl HookError {
    pub fn code(&self) -> &'static str {
        match self {
            Self::Spawn { .. } => "HOOK_SPAWN_FAILED",
            Self::Failed { .. } => "HOOK_FAILED",
            Self::Timeout { .. } => "HOOK_TIMEOUT",
        }
    }
}

/// Owns every detached `post_run` task for one project.
///
/// Teardown does not wait for a cleanup hook, but project shutdown does. This
/// keeps a short hook asynchronous without letting a hung hook outlive the
/// compose process.
#[derive(Default)]
pub struct PostRunSupervisor {
    state: Mutex<PostRunState>,
}

#[derive(Default)]
struct PostRunState {
    shutting_down: bool,
    tasks: Vec<tokio::task::JoinHandle<()>>,
}

impl PostRunSupervisor {
    /// Starts one bounded cleanup hook and returns as soon as it is supervised.
    pub async fn fire(&self, ctx: &SpawnCtx<'_>, script: &str, timeout: Duration) {
        const HOOK: &str = "post_run";

        let mut state = self.state.lock().await;
        state.tasks.retain(|task| !task.is_finished());
        if state.shutting_down {
            return;
        }

        let container = ctx.container_key.to_string();
        let mut hook = match spawn_hook(ctx, script) {
            Ok(hook) => hook,
            Err(err) => {
                report::line(&format!(
                    "{} {}",
                    format!("[{HOOK}:{container}]").dimmed(),
                    format!("could not start: {err}").red()
                ));
                return;
            }
        };
        state.tasks.push(tokio::spawn(async move {
            let child = &mut hook.child;
            let mut stdout = child.stdout.take();
            let mut stderr = child.stderr.take();
            let run = async {
                let (status, out, err) =
                    tokio::join!(child.wait(), read_all(&mut stdout), read_all(&mut stderr));
                (status, out, err)
            };

            enum PostRunOutcome {
                Finished((std::io::Result<std::process::ExitStatus>, String, String)),
                TimedOut,
            }

            let outcome = {
                tokio::pin!(run);
                let timer = tokio::time::sleep(timeout);
                tokio::pin!(timer);
                tokio::select! {
                    result = &mut run => PostRunOutcome::Finished(result),
                    _ = &mut timer => PostRunOutcome::TimedOut,
                }
            };

            match outcome {
                PostRunOutcome::Finished((status, out, err)) => {
                    log_output(HOOK, &container, &out, &err);
                    match status {
                        Ok(status) if status.success() => {}
                        Ok(status) => report::line(&format!(
                            "{} {}",
                            format!("[{HOOK}:{container}]").dimmed(),
                            format!("exited with {}", status.code().unwrap_or(-1)).yellow()
                        )),
                        Err(err) => report::line(&format!(
                            "{} {}",
                            format!("[{HOOK}:{container}]").dimmed(),
                            format!("could not be waited on: {err}").yellow()
                        )),
                    }
                }
                PostRunOutcome::TimedOut => {
                    hook.kill_tree();
                    let _ = hook.child.wait().await;
                    report::line(&format!(
                        "{} {}",
                        format!("[{HOOK}:{container}]").dimmed(),
                        format!("timed out after {}s", timeout.as_secs_f64()).yellow()
                    ));
                }
            }
        }));
    }

    /// Waits for every supervised cleanup hook to finish or reach its timeout.
    pub async fn shutdown(&self) {
        let tasks = {
            let mut state = self.state.lock().await;
            state.shutting_down = true;
            std::mem::take(&mut state.tasks)
        };

        for task in tasks {
            let _ = task.await;
        }
    }
}

/// Runs `pre_run` to completion. On timeout the hook's whole process group is
/// killed before the error returns, so nothing survives into the next attempt.
pub async fn await_pre_run(
    ctx: &SpawnCtx<'_>,
    script: &str,
    timeout: Duration,
) -> Result<(), HookError> {
    await_pre_run_until_shutdown(ctx, script, timeout, None)
        .await
        .expect("a hook without a shutdown signal cannot be interrupted")
}

/// Runs `pre_run`, killing and reaping its process group if foreground compose
/// is interrupted while the hook is active.
pub(crate) async fn await_pre_run_until_shutdown(
    ctx: &SpawnCtx<'_>,
    script: &str,
    timeout: Duration,
    shutdown: Option<&mut crate::shutdown::ShutdownSignal>,
) -> Option<Result<(), HookError>> {
    const HOOK: &str = "pre_run";

    let mut hook = match spawn_hook(ctx, script) {
        Ok(hook) => hook,
        Err(source) => return Some(Err(HookError::Spawn { hook: HOOK, source })),
    };
    let child = &mut hook.child;

    let mut stdout = child.stdout.take();
    let mut stderr = child.stderr.take();

    // Draining both pipes while waiting: a hook that writes more than a pipe
    // buffer would otherwise block forever and look like a timeout.
    let run = async {
        let (status, out, err) =
            tokio::join!(child.wait(), read_all(&mut stdout), read_all(&mut stderr));
        (status, out, err)
    };

    enum HookOutcome {
        Finished((std::io::Result<std::process::ExitStatus>, String, String)),
        TimedOut,
        Interrupted,
    }

    let outcome = {
        tokio::pin!(run);
        let timer = tokio::time::sleep(timeout);
        tokio::pin!(timer);
        match shutdown {
            Some(shutdown) => tokio::select! {
                biased;
                _ = shutdown.wait() => HookOutcome::Interrupted,
                result = &mut run => HookOutcome::Finished(result),
                _ = &mut timer => HookOutcome::TimedOut,
            },
            None => tokio::select! {
                result = &mut run => HookOutcome::Finished(result),
                _ = &mut timer => HookOutcome::TimedOut,
            },
        }
    };

    match outcome {
        HookOutcome::Finished((status, out, err)) => {
            log_output(HOOK, ctx.container_key, &out, &err);
            let status = match status {
                Ok(status) => status,
                Err(source) => return Some(Err(HookError::Spawn { hook: HOOK, source })),
            };
            if status.success() {
                Some(Ok(()))
            } else {
                Some(Err(HookError::Failed {
                    hook: HOOK,
                    code: status.code().unwrap_or(-1),
                }))
            }
        }
        HookOutcome::TimedOut => {
            // Kill before waiting: the hook is hung by definition, so waiting
            // first would never return.
            hook.kill_tree();
            let _ = hook.child.wait().await;
            Some(Err(HookError::Timeout {
                hook: HOOK,
                timeout,
            }))
        }
        HookOutcome::Interrupted => {
            hook.kill_tree();
            let _ = hook.child.wait().await;
            None
        }
    }
}

/// A hook process plus whatever the platform needs to take its descendants
/// down: a process group on unix, a job object on windows.
struct HookProcess {
    child: tokio::process::Child,
    #[cfg(windows)]
    job: Option<crate::process::windows::JobHandle>,
}

impl HookProcess {
    fn kill_tree(&mut self) {
        #[cfg(unix)]
        if let Some(pid) = self.child.id() {
            crate::process::unix::signal_group(pid as i32, nix::sys::signal::Signal::SIGKILL);
        }
        #[cfg(windows)]
        match &self.job {
            Some(job) => job.terminate(),
            // No job: the hook itself still dies, its own children may not.
            None => {
                let _ = self.child.start_kill();
            }
        }
    }
}

impl Drop for HookProcess {
    fn drop(&mut self) {
        // Last-resort cleanup for an abrupt runtime drop. Normal timeout and
        // project shutdown kill and wait before this point.
        self.kill_tree();
    }
}

/// Builds a hook command that mirrors the co
```

### Core Architecture Module: `crates/iii-compose/src/lifecycle.rs`
```
// Copyright Motia LLC and/or licensed to Motia LLC under one or more
// contributor license agreements. Licensed under the Elastic License 2.0;
// you may not use this file except in compliance with the Elastic License 2.0.
// This software is patent protected. We welcome discussions - reach out at team@iii.dev
// See LICENSE and PATENTS files for details.

//! `up` and `down`.
//!
//! Three rules shape everything here:
//!
//! 1. **A container is up only when the engine has seen it.** Spawning is not
//!    starting: readiness is the child appearing under `(namespace, container)`
//!    in the engine, which is the same fact its dependents rely on.
//! 2. **Rollback undoes this operation, not the world.** A failed `up` stops
//!    what it started, in reverse order, and leaves containers that were
//!    already running untouched.
//! 3. **Teardown follows the graph backwards.** Dependents stop before the
//!    things they depend on, so nothing is talking to a worker that just went
//!    away. Removal is the explicit exception: its validated new graph first
//!    drops those edges, then only the deleted container stops.

use std::{
    collections::BTreeMap,
    time::{Duration, Instant},
};

use futures::StreamExt;
use serde::Serialize;

use crate::{
    config::{ComposeFile, Container, RestartPolicy},
    configuration::merge,
    dag,
    engine::EngineClient,
    error::{ComposeError, Result},
    hooks,
    logs::LogStore,
    manifest::StartSpec,
    process::{Outcome, Supervised, spawn_supervised_piped},
    report, restart,
    spawn::{SpawnCtx, resolve_working_dir, spawn_plan},
    state::{ChildRecord, ChildStatus},
};

/// Outcome of one `up` or `down`. The shape is the JSON that `compose::*`
/// returns, so it is a contract: fields are added, never repurposed.
#[derive(Debug, Clone, Serialize, schemars::JsonSchema, PartialEq, Eq)]
pub struct OpResult {
    pub operation_id: String,
    pub status: OpStatus,
    /// False when the operation was a no-op — every requested container was
    /// already in the desired state.
    pub changed: bool,
    pub containers: Vec<ContainerResult>,
    #[serde(skip)]
    #[schemars(skip)]
    pub(crate) primary_error: Option<OpError>,
}

#[derive(Debug, Clone, Copy, Serialize, schemars::JsonSchema, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum OpStatus {
    Ok,
    Failed,
}

#[derive(Debug, Clone, Serialize, schemars::JsonSchema, PartialEq, Eq)]
pub struct ContainerResult {
    pub container: String,
    pub state: ChildStatus,
    pub changed: bool,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub error: Option<OpError>,
}

#[derive(Debug, Clone, Serialize, schemars::JsonSchema, PartialEq, Eq)]
pub struct OpError {
    pub code: String,
    pub message: String,
    /// What a `BUILD_FAILED` carries: the build's own error.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub cause: Option<OpErrorCause>,
}

/// The error under a `BUILD_FAILED`: the build's own code and message (spec 4.1).
#[derive(Debug, Clone, Serialize, schemars::JsonSchema, PartialEq, Eq)]
pub struct OpErrorCause {
    pub code: String,
    pub message: String,
}

impl From<&ComposeError> for OpError {
    fn from(error: &ComposeError) -> Self {
        let cause = match error {
            ComposeError::BuildFailed { code, message, .. }
            | ComposeError::PackageRebuildFailed { code, message, .. } => Some(OpErrorCause {
                code: code.clone(),
                message: message.clone(),
            }),
            _ => None,
        };
        Self {
            code: error.code().to_string(),
            message: error.to_string(),
            cause,
        }
    }
}

impl OpError {
    /// An error that is not a [`ComposeError`], such as a build's own.
    pub(crate) fn from_parts(code: String, message: String) -> Self {
        Self {
            code,
            message,
            cause: None,
        }
    }
}

/// How one container's build ended in `compose::build` (spec 7.4).
#[derive(Debug, Clone, Copy, Serialize, schemars::JsonSchema, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum BuildStatus {
    Built,
    Failed,
    /// No `scripts.build`, or `""`: nothing to build.
    Skipped,
}

/// What one `compose::build` did: a result per container it reached, and whether a
/// `compose::cancel` or a `down` stopped it, which makes the operation `cancelled` whatever its
/// results say (a build its stop killed shows as `failed`).
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct BuildRun {
    pub results: Vec<BuildResult>,
    pub cancelled: bool,
}

/// What [`Project::rebuild_changed`](crate::project::Project::rebuild_changed) did.
#[derive(Debug, Default)]
pub(crate) struct Rebuilt {
    /// Rebuilt for their new package: their restart runs it.
    pub built: Vec<String>,
    /// Whose rebuild failed: they keep running on their old build.
    pub failed: Vec<(String, ComposeError)>,
    /// The operation was cancelled, and nothing more was built.
    pub cancelled: bool,
}

/// One container's entry in the `results` of a finished `compose::build`.
#[derive(Debug, Clone, Serialize, schemars::JsonSchema, PartialEq, Eq)]
pub struct BuildResult {
    pub worker: String,
    pub status: BuildStatus,
    /// The image a VM build wrote.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub build_id: Option<String>,
    /// The build's own `{ code, message }` (spec 4.1).
    #[serde(skip_serializing_if = "Option::is_none")]
    pub error: Option<OpError>,
}

impl BuildResult {
    pub(crate) fn built(worker: &str, build_id: Option<String>) -> Self {
        Self {
            worker: worker.to_string(),
            status: BuildStatus::Built,
            build_id,
            error: None,
        }
    }

    pub(crate) fn failed(worker: &str, error: OpError) -> Self {
        Self {
            worker: worker.to_string(),
            status: BuildStatus::Failed,
            build_id: None,
            error: Some(error),
        }
    }

    pub(crate) fn skipped(worker: &str) -> Self {
        Self {
            worker: worker.to_string(),
            status: BuildStatus::Skipped,
            build_id: None,
            error: None,
        }
    }
}

pub(crate) fn cancelled_op(operation_id: String) -> OpResult {
    let error = ComposeError::OperationCancelled {
        operation_id: operation_id.clone(),
    };
    failed_op(operation_id, None, &error)
}

/// Everything `up`/`down` need that is not the compose file itself.
pub struct LifecycleCtx<'a> {
    pub(crate) shutdown: &'a crate::shutdown::ShutdownController,
    pub file: &'a ComposeFile,
    pub engine: &'a EngineClient,
    pub post_runs: &'a hooks::PostRunSupervisor,
    /// Namespace of the compose daemon that owns this project. Children use
    /// it for explicit per-call routing to `compose::*`.
    pub compose_namespace: &'a str,
    /// Namespace the *children* register in — not the daemon's own.
    pub project_namespace: &'a str,
    pub engine_url: &'a str,
    /// Where installed packages live, shared across projects on this machine.
    pub package_cache: &'a std::path::Path,
    /// Persistent, bounded stdout and stderr for every project worker.
    pub logs: &'a LogStore,
    /// This project's state directory: with the container key, it names a
    /// VM's state at its adapter (`sandbox::state_key`).
    pub state_dir: &'a std::path::Path,
    /// This project's `DaemonState::sandbox_token`: what the adapter container
    /// is started with and what a call to its `worker::*` functions carries.
    pub sandbox_token: &'a str,
    pub(crate) empty_env_diagnostics: &'a crate::config::EmptyEnvDiagnostics,
    /// The VMs a 0.26 daemon left running, by container: each is stopped when its container
    /// next starts (spec 7.3, step 2).
    pub(crate) legacy_vms: &'a std::sync::Mutex<BTreeMap<String, crate::state::VmRecord>>,
}

impl LifecycleCtx<'_> {
    /// The VM a 0.26 daemon left running for container `key`, if one is still to be stopped.
    pub(crate) fn legacy_vm(&self, key: &str) -> Option<crate::state::VmRecord> {
        self.legacy_vms
            .lock()
            .unwrap_or_else(std::sync::PoisonError::into_inner)
            .get(key)
            .cloned()
    }

    /// Forgets the VM [`Self::legacy_vm`] named, once it is stopped.
    pub(crate) fn forget_legacy_vm(&self, key: &str) {
        self.legacy_vms
            .lock()
            .unwrap_or_else(std::sync::PoisonError::into_inner)
            .remove(key);
    }
}

/// What one container's start produced: which one, how long it took, and
/// whether it came up.
enum StartAttempt {
    Ready {
        record: ChildRecord,
        child: Box<Child>,
        recovery: Option<RetryRecovery>,
    },
    Failed(ComposeError),
    Interrupted,
}

struct RetryRecovery {
    attempt: u32,
    total_attempts: u32,
    elapsed: Duration,
}

enum StartFailure {
    Failed(ComposeError),
    Interrupted,
}

impl From<ComposeError> for StartFailure {
    fn from(error: ComposeError) -> Self {
        Self::Failed(error)
    }
}

/// One supervised container: a local process group. A VM container is one too: the
/// `iii call sandbox::start` that boots its VM (spec 7.6).
pub type Child = Supervised;

/// Containers currently supervised by this daemon, keyed by container id.
pub type Children = BTreeMap<String, Child>;

/// Starts `target` (or the whole graph) in dependency order.
///
/// Containers already running are left alone and reported `changed: false`, so
/// a repeated `up` is a no-op.
pub async fn up(
    ctx: &LifecycleCtx<'_>,
    children: &mut Children,
    records: &mut BTreeMap<String, ChildRecord>,
    target: Option<&str>,
    operation_id: String,
) -> OpResult {
    up_inner(
        ctx,
        children,
        records,
        target,
        operation_id.clone(),
        Some(ctx.shutdown.signal()),
    )
    .await
    .unwrap_or_else(|| cance
```

### Core Architecture Module: `crates/iii-compose/src/managed_engine.rs`
```
// Copyright Motia LLC and/or licensed to Motia LLC under one or more
// contributor license agreements. Licensed under the Elastic License 2.0;
// you may not use this file except in compliance with the Elastic License 2.0.
// This software is patent protected. We welcome discussions - reach out at team@iii.dev
// See LICENSE and PATENTS files for details.

//! Lifecycle of the engine process owned by `iii compose --up`.

use std::{
    io::{Read, Seek, SeekFrom, Write},
    path::{Path, PathBuf},
    process::{ExitStatus, Stdio},
    time::Duration,
};

use serde::Serialize;
use tokio::io::AsyncReadExt;

use crate::{
    config::{CONFIGURABLE_ENGINE_WORKERS, EngineSpec},
    error::{ComposeError, Result},
    process::{ChildOutput, DEFAULT_STOP_GRACE, Supervised},
    state::StateStore,
};

/// Maximum size of the active engine log before it rolls into an archive.
const ENGINE_LOG_MAX_BYTES: u64 = 10 * 1024 * 1024;
/// Number of old engine log segments retained beside `engine.log`.
const ENGINE_LOG_ARCHIVES: usize = 3;
const ENGINE_LOCK_FILE: &str = "engine.lock";
const ENGINE_CONFIG_FILE: &str = "engine-config.yaml";
const DEFAULT_WORKER_MANAGER_HOST: &str = "0.0.0.0";

/// Private marker enabling the managed engine's stdin lifeline.
const ENGINE_LIFELINE_STDIN_ENV: &str = "III_COMPOSE_ENGINE_LIFELINE_STDIN";
const DEFAULT_WORKER_MANAGER_PORT: u16 = 49134;

/// The engine process owned by one foreground compose invocation.
pub struct ManagedEngine {
    process: Supervised,
    logs: LogCapture,
    config_path: PathBuf,
    log_path: PathBuf,
    remove_config_on_stop: bool,
    _lifeline: EngineLifeline,
    _namespace_lock: Option<NamespaceLock>,
}

impl ManagedEngine {
    /// Starts the current `iii` executable with output detached from compose's
    /// terminal and captured in the owning project's namespace directory.
    pub async fn start(
        spec: &EngineSpec,
        daemon_namespace: &str,
        compose_path: &Path,
    ) -> Result<Self> {
        ensure_listener_available(spec)?;
        let executable =
            std::env::current_exe().map_err(|err| ComposeError::EngineSpawnFailed {
                message: format!("could not locate the current iii executable: {err}"),
            })?;
        let store = StateStore::for_project(daemon_namespace, compose_path)?;
        let namespace_dir = store.dir();
        let lock_dir = namespace_dir.to_path_buf();
        let namespace = daemon_namespace.to_string();
        let namespace_lock =
            tokio::task::spawn_blocking(move || NamespaceLock::acquire(&lock_dir, &namespace))
                .await
                .map_err(|source| ComposeError::EngineSpawnFailed {
                    message: format!("could not claim the managed engine namespace: {source}"),
                })??;
        let config_path = materialize_engine_config(spec, namespace_dir, daemon_namespace)?;
        let log_path = engine_log_path(namespace_dir);
        let mut engine = Self::spawn_with_materialized_config(
            &executable,
            &config_path,
            &log_path,
            daemon_namespace,
        )
        .await?;
        engine._namespace_lock = Some(namespace_lock);
        Ok(engine)
    }

    async fn spawn_with_materialized_config(
        executable: &Path,
        config_path: &Path,
        log_path: &Path,
        namespace: &str,
    ) -> Result<Self> {
        // Cancellation before spawn must remove the materialized configuration.
        struct PendingConfig(Option<PathBuf>);
        impl Drop for PendingConfig {
            fn drop(&mut self) {
                if let Some(path) = &self.0 {
                    let _ = std::fs::remove_file(path);
                }
            }
        }
        let mut pending = PendingConfig(Some(config_path.to_path_buf()));
        match Self::spawn_with_paths(executable, config_path, log_path, namespace).await {
            Ok(mut engine) => {
                pending.0 = None;
                engine.remove_config_on_stop = true;
                Ok(engine)
            }
            Err(error) => {
                let _ = std::fs::remove_file(config_path);
                Err(error)
            }
        }
    }

    async fn spawn_with_paths(
        executable: &Path,
        config_path: &Path,
        log_path: &Path,
        namespace: &str,
    ) -> Result<Self> {
        let parent = log_path.parent().unwrap_or_else(|| Path::new("."));
        std::fs::create_dir_all(parent).map_err(|source| ComposeError::Io {
            path: parent.to_path_buf(),
            source,
        })?;
        owner_only(parent).map_err(|source| ComposeError::Io {
            path: parent.to_path_buf(),
            source,
        })?;

        let owned_log_path = log_path.to_path_buf();
        let log = tokio::task::spawn_blocking(move || {
            RotatingLog::open(&owned_log_path, ENGINE_LOG_MAX_BYTES, ENGINE_LOG_ARCHIVES)
        })
        .await
        .map_err(|source| ComposeError::EngineSpawnFailed {
            message: format!("could not prepare the engine log: {source}"),
        })?
        .map_err(|source| ComposeError::Io {
            path: log_path.to_path_buf(),
            source,
        })?;

        let command = engine_command(executable, config_path, namespace);
        let (process, output, lifeline) =
            spawn_managed_engine(command).map_err(|err| ComposeError::EngineSpawnFailed {
                message: format!("could not start {}: {err}", executable.display()),
            })?;
        let logs = capture_output(output, log);

        Ok(Self {
            process,
            logs,
            config_path: config_path.to_path_buf(),
            log_path: log_path.to_path_buf(),
            remove_config_on_stop: false,
            _lifeline: lifeline,
            _namespace_lock: None,
        })
    }

    pub fn pid(&self) -> u32 {
        self.process.pid
    }

    pub fn config_path(&self) -> &Path {
        &self.config_path
    }

    pub fn log_path(&self) -> &Path {
        &self.log_path
    }

    pub fn follow_command(&self) -> String {
        follow_command(&self.log_path)
    }

    pub fn log_tail(&self) -> Option<String> {
        log_tail(&self.log_path)
    }

    #[cfg(test)]
    async fn wait(&self) -> ExitStatus {
        let status = self.process.wait().await;
        self.finish_logging().await;
        status
    }

    pub fn poll(&self) -> crate::process::Outcome {
        self.process.poll()
    }

    /// Its exit status once it has exited, recorded on `client` so teardown
    /// stops asking over its bus.
    pub fn poll_exit(&self, client: &crate::engine::EngineClient) -> Option<ExitStatus> {
        let crate::process::Outcome::Exited(status) = self.poll() else {
            return None;
        };
        client.mark_exited();
        Some(status)
    }

    pub async fn stop(&self, grace: Duration) -> ExitStatus {
        let status = self.process.stop(grace).await;
        self.finish_logging().await;
        if self.remove_config_on_stop {
            let _ = std::fs::remove_file(&self.config_path);
        }
        status
    }

    pub async fn stop_with_default_grace(&self) -> ExitStatus {
        self.stop(DEFAULT_STOP_GRACE).await
    }

    /// Lets the output readers flush the final bytes after the child exits.
    pub async fn finish_logging(&self) {
        let _ = tokio::time::timeout(Duration::from_secs(2), self.logs.wait()).await;
    }
}

/// The Compose-owned endpoint whose lifetime governs only the managed engine.
struct EngineLifeline {
    _stdin: tokio::process::ChildStdin,
}

/// The command that starts the managed engine. It inherits Compose's environment, except a
/// registry credential ([`iii_registry::credentials::CREDENTIAL_ENV`]): Compose installs packages
/// itself, and the engine has no use for the token.
fn engine_command(
    executable: &Path,
    config_path: &Path,
    namespace: &str,
) -> tokio::process::Command {
    let mut command = tokio::process::Command::new(executable);
    command
        .arg("--config")
        .arg(config_path)
        .env(ENGINE_LIFELINE_STDIN_ENV, "1")
        .stdin(Stdio::piped());
    for name in iii_registry::credentials::CREDENTIAL_ENV {
        command.env_remove(name);
    }
    #[cfg(target_os = "linux")]
    {
        use std::os::unix::process::CommandExt;

        command
            .as_std_mut()
            .arg0(crate::process_title::command_name(
                crate::process_title::Role::Engine,
                namespace,
            ));
    }
    #[cfg(not(target_os = "linux"))]
    let _ = namespace;
    command
}

fn spawn_managed_engine(
    command: tokio::process::Command,
) -> std::io::Result<(Supervised, ChildOutput, EngineLifeline)> {
    let (process, output, stdin) = crate::process::spawn_supervised_piped_with_stdin(command)?;
    Ok((process, output, EngineLifeline { _stdin: stdin }))
}

#[derive(Serialize)]
struct MaterializedEngineConfig<'a> {
    #[serde(skip_serializing_if = "Option::is_none")]
    registration_namespace_grace_ms: Option<u64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    observers: Option<&'a serde_yaml::Value>,
    workers: Vec<MaterializedWorker<'a>>,
    /// Always written, so the router is bound whether or not the file asks.
    sandbox: MaterializedSandbox<'a>,
}

#[derive(Serialize)]
struct MaterializedSandbox<'a> {
    adapter: &'a str,
    namespace: &'a str,
}

#[derive(Serialize)]
struct MaterializedWorker<'a> {
    name: &'a str,
    config: &'a serde_yaml::Value,
}

/// `owner_namespace` is the project's own: the adapter runs there unless
/// `engine.sandbox.namespace` says otherwise.
fn materialize_engine_config(
    spec: &EngineSpec,
    namespace_dir: &Path,
    owner_namespace: &str,
) -> Result<PathBuf> {
    std::fs::create_dir_all(namespace_dir).map_err(|source| ComposeError::Io {
        path: namespace_dir.to_path_buf(),
        source,
    })?;
    owner_only(na
```

### Core Architecture Module: `crates/iii-compose/src/state.rs`
```
// Copyright Motia LLC and/or licensed to Motia LLC under one or more
// contributor license agreements. Licensed under the Elastic License 2.0;
// you may not use this file except in compliance with the Elastic License 2.0.
// This software is patent protected. We welcome discussions - reach out at team@iii.dev
// See LICENSE and PATENTS files for details.

//! Durable per-child state and restart reconciliation.
//!
//! A compose daemon can die while its children keep running — that is the point
//! of putting them in their own process groups. On the next start the daemon has
//! to work out, for each child it recorded, whether that process is still the
//! one it started.
//!
//! The answer is never guessed. [`reconcile`] only reads: it compares the
//! recorded birth fingerprint against the live one and reports
//! [`Reconciliation::Unverifiable`] when they disagree, so a recycled PID is
//! surfaced for manual cleanup instead of being signalled.

use std::{
    collections::BTreeMap,
    io::Write,
    path::{Path, PathBuf},
};

use serde::{Deserialize, Serialize};

use crate::{
    error::{ComposeError, Result},
    process::{BirthIdentity, birth_identity},
};

pub const STATE_FILE: &str = "state.json";

/// Directory name for relocated project state, derived from its compose file.
///
/// Two halves for two jobs: the parent directory's name so an operator
/// browsing `$III_COMPOSE_STATE_DIR` recognises what they are looking at, and a hash of
/// the canonical path so two projects that happen to share a directory name
/// stay apart. The file name itself is nearly always `worker-compose.yaml`, so
/// it carries nothing.
pub fn project_slug(compose_path: &Path) -> String {
    use sha2::{Digest, Sha256};

    let readable = compose_path
        .parent()
        .and_then(|dir| dir.file_name())
        .and_then(|name| name.to_str())
        .map(|name| {
            name.chars()
                .map(|c| if c.is_ascii_alphanumeric() { c } else { '-' })
                .collect::<String>()
        })
        .filter(|name| !name.is_empty())
        .unwrap_or_else(|| "project".to_string());

    let digest = hex::encode(Sha256::digest(compose_path.as_os_str().as_encoded_bytes()));
    format!("{readable}-{}", &digest[..8])
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize, schemars::JsonSchema)]
#[serde(rename_all = "snake_case")]
pub enum ChildStatus {
    /// Spawned, not yet visible in the engine.
    Starting,
    /// Registered in the engine under `(namespace, container)`.
    Ready,
    /// Exited after it was ready, declared a `restart` policy, and is inside
    /// the wait before the supervisor's next attempt. Nothing is running under
    /// this name right now, which is what separates it from `Ready`, and the
    /// supervisor has not given up on it, which is what separates it from
    /// `Failed`.
    Restarting,
    /// Exited unsuccessfully with no eligible retry, exhausted its retries, or
    /// a hook failed.
    Failed,
    /// Stopped by the daemon, or exited successfully without an eligible
    /// restart.
    Stopped,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct ChildRecord {
    /// `None` for a VM container, which has no local process.
    #[serde(default)]
    pub pid: Option<u32>,
    /// Fingerprint taken when the child was spawned. Without a match, the PID is
    /// never signalled again.
    #[serde(default)]
    pub birth: Option<BirthIdentity>,
    /// The VM a 0.26 daemon booted for this container, at the adapter that runs it. Only read:
    /// it is stopped when the container next starts, then dropped (spec 7.3, step 2).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub vm: Option<VmRecord>,
    pub status: ChildStatus,
    /// Seconds since the unix epoch, for `compose::status` output.
    pub started_at: u64,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub last_error: Option<String>,
}

/// One boot of a VM container: `instance` names it, so a call about an older
/// boot cannot touch a newer one.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct VmRecord {
    pub adapter: String,
    /// Where the adapter's `worker::*` functions are registered.
    pub namespace: String,
    pub vm_id: String,
    pub instance: u64,
}

impl ChildRecord {
    pub fn new(pid: u32, birth: BirthIdentity, status: ChildStatus) -> Self {
        Self {
            pid: Some(pid),
            birth: Some(birth),
            vm: None,
            status,
            started_at: now_unix(),
            last_error: None,
        }
    }

    pub fn from_supervised(child: &crate::process::Supervised, status: ChildStatus) -> Self {
        Self::new(child.pid, child.birth.clone(), status)
    }

    pub fn from_child(child: &crate::lifecycle::Child, status: ChildStatus) -> Self {
        Self::from_supervised(child, status)
    }
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct DaemonState {
    /// Compose file this state belongs to, canonicalized. It is also what the
    /// state is bound to — see [`DaemonState::check_binding`].
    pub compose_path: PathBuf,
    pub namespace: String,
    #[serde(default)]
    pub containers: BTreeMap<String, ChildRecord>,
    /// The compose process that opened this project last. `None` in state
    /// written before it was recorded.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub owner: Option<Owner>,
    /// Secret that lets this project's engine call the sandbox adapter's
    /// `worker::*` functions. Minted when the project first opens, kept in this
    /// 0600 file so a restarted daemon hands the same value to an adopted
    /// adapter, and given to the adapter container only. `None` in state
    /// written before it existed.
    // shortcut: sandbox-libkrun hides this file from a VM whose worker directory holds it only from
    // 0.3.1 on, and only under a directory named `.iii`, move the token out of the project directory
    // if older versions must stay supported.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub sandbox_token: Option<String>,
}

/// One compose process, fingerprinted like the children it records.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct Owner {
    pub pid: u32,
    pub birth: BirthIdentity,
}

impl Owner {
    pub fn current() -> Self {
        let pid = std::process::id();
        Self {
            pid,
            birth: birth_identity(pid),
        }
    }

    /// Whether this compose process is still running. Children recorded by a
    /// live owner are its own, even when another process reads the state; a
    /// dead owner's survivors are supervised by nobody.
    pub fn is_alive(&self) -> bool {
        // Equality, not `matches`: this process is alive even where no
        // fingerprint can be taken.
        if self.pid == std::process::id() {
            return self.birth == birth_identity(self.pid);
        }
        crate::process::is_running(self.pid) && self.birth.matches(&birth_identity(self.pid))
    }
}

impl DaemonState {
    pub fn new(compose_path: &Path, namespace: &str) -> Self {
        Self {
            compose_path: compose_path.to_path_buf(),
            namespace: namespace.to_string(),
            containers: BTreeMap::new(),
            owner: None,
            sandbox_token: None,
        }
    }

    /// Refuses state recorded for a different compose file.
    ///
    /// Two compose files in the same directory must use different namespaces.
    /// Adopting another file's state would let one project kill its children.
    pub fn check_binding(&self, compose_path: &Path) -> Result<()> {
        if self.compose_path == compose_path {
            return Ok(());
        }
        Err(ComposeError::InvalidState {
            path: compose_path.to_path_buf(),
            message: format!(
                "it records {} instead. Use a different namespace for each compose file in this directory",
                self.compose_path.display()
            ),
        })
    }
}

/// What a restarting daemon should do with one recorded child.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum Reconciliation {
    /// Same process, still running: re-adopt it without restarting anything.
    /// Only a live owner's children are kept that way; see
    /// [`DaemonState::owner`].
    Adopt,
    /// The process is gone. Its `post_run` still owes a run and its local
    /// dependents have to come down.
    Gone,
    /// A live PID that is not provably the recorded process — a recycled PID, or
    /// a platform that cannot fingerprint. Never signalled; reported instead.
    Unverifiable,
    /// This daemon stopped it on purpose, or recorded it as failed and why:
    /// nothing to adopt, nothing to report. `down` leaves the record behind and
    /// `restart` re-opens the project right after it.
    Stopped,
}

/// Read-only: inspects the recorded child and returns what to do. Signals
/// nothing, kills nothing.
pub fn reconcile(record: &ChildRecord) -> Reconciliation {
    // A failed record's last_error already says why; re-checking it would
    // replace that with "exited". A failed record can still be running (an
    // unverifiable pid, or a VM whose worker::stop got no answer); reading it
    // as stopped never signals it, and its adapter still owns the VM.
    if matches!(record.status, ChildStatus::Stopped | ChildStatus::Failed) {
        return Reconciliation::Stopped;
    }
    // No process: a VM container, which only its adapter can answer for.
    let (Some(pid), Some(birth)) = (record.pid, &record.birth) else {
        return Reconciliation::Gone;
    };
    if !crate::process::is_running(pid) {
        return Reconciliation::Gone;
    }
    if birth.matches(&birth_identity(pid)) {
        Reconciliation::Adopt
    } else {
        Reconciliation::Unverifiable
    
```

### Core Architecture Module: `crates/iii-sandbox-contract/src/worker.rs`
```
// Copyright Motia LLC and/or licensed to Motia LLC under one or more
// contributor license agreements. Licensed under the Elastic License 2.0.

//! Request and response types of the `<adapter>::worker::*` operations. `sandbox::build` and
//! `sandbox::start` call them to run one Compose container's VM through the adapter.
//!
//! Every request carries `auth`: the project token, or, with
//! [`FEATURE_SCOPED_AUTH`](crate::FEATURE_SCOPED_AUTH), the token scoped to the VM's state key
//! ([`scoped_auth_token`]). A scoped token controls that one VM and no other.

use crate::channel::StreamChannelRef;
use hmac::{Hmac, Mac};
use schemars::JsonSchema;
use serde::{Deserialize, Serialize};
use sha2::Sha256;
use std::collections::BTreeMap;

/// What the scoped token's MAC covers before the state key, so it can never equal another MAC
/// of the project token over the same bytes. A different derivation gets a new version.
const SCOPED_AUTH_DOMAIN: &[u8] = b"iii-sandbox/worker-scope/v1\0";

/// The token that authorizes `worker::*` calls for the VM of `state_key` alone: the lowercase
/// hex of HMAC-SHA256 keyed with the project token over `iii-sandbox/worker-scope/v1\0`
/// followed by the state key. Compose hands it to the container that runs the VM; the adapter
/// recomputes it from the project token it already holds, so neither side stores a token per VM.
/// `tests/fixtures/scoped_auth.json` pins it.
pub fn scoped_auth_token(project_token: &str, state_key: &str) -> String {
    hex::encode(scoped_mac(project_token, state_key).finalize().into_bytes())
}

/// Whether `presented` is the scoped token for `state_key`, compared in constant time. Never
/// with an empty project token, whose MAC anyone can compute, or an empty state key.
pub fn scoped_auth_matches(project_token: &str, state_key: &str, presented: &str) -> bool {
    if project_token.is_empty() || state_key.is_empty() {
        return false;
    }
    let Ok(tag) = hex::decode(presented) else {
        return false;
    };
    scoped_mac(project_token, state_key)
        .verify_slice(&tag)
        .is_ok()
}

fn scoped_mac(project_token: &str, state_key: &str) -> Hmac<Sha256> {
    // HMAC takes a key of any length; only fixed-size MACs can refuse one.
    let mut mac = Hmac::<Sha256>::new_from_slice(project_token.as_bytes())
        .expect("HMAC accepts a key of any length");
    mac.update(SCOPED_AUTH_DOMAIN);
    mac.update(state_key.as_bytes());
    mac
}

/// Where the worker's code comes from.
#[derive(Debug, Clone, Serialize, Deserialize, JsonSchema)]
#[serde(tag = "kind", rename_all = "snake_case")]
pub enum WorkerSource {
    Bundle {
        /// Manifest name, not the container key.
        package: String,
        /// The container's directory in the project's `.iii/workers/`,
        /// `<project>/.iii/workers/<container>`. `worker::build` copies it into the image; a
        /// `worker::start` with `build` does not mount it. Before contract 1.3 it was the bundle
        /// in Compose's package cache.
        host_path: String,
    },
    /// A `binary` package's Linux build, run as the worker in the VM. Since contract 1.4
    /// ([`FEATURE_BINARY`](crate::FEATURE_BINARY)).
    ///
    /// Only `worker::build`, which needs [`WorkerBuildRequest::base_image`], and a
    /// `worker::start` with `build` take it; `worker::prepare` and a `worker::start` without
    /// `build` refuse it with `S501`. The guest runs `/workspace/<executable>` with no arguments.
    Binary {
        /// Manifest name, not the container key.
        package: String,
        /// The container's package directory, as for `Bundle`, where Compose put the binary's
        /// Linux build for the host's architecture. `worker::build` copies it into the image.
        /// It may hold an `iii.worker.yaml`; if it does, its name must equal `package`, it may
        /// not set `scripts.setup`, and its `scripts.install` and `env` apply. A manifest that
        /// breaks this gets `S501`.
        host_path: String,
        /// Path of the executable, relative to `host_path`: normal components only, inside
        /// `host_path`, not a symlink, and a regular executable file. Any other gets `S501`.
        executable: String,
    },
    /// Local sources always sync into the VM.
    Local {
        host_path: String,
        run_override: Option<String>,
    },
}

/// Idempotent image and base-layer pull; long-running.
#[derive(Debug, Clone, Serialize, Deserialize, JsonSchema)]
pub struct WorkerPrepareRequest {
    /// The project token or the VM's scoped token.
    pub auth: String,
    pub source: WorkerSource,
    /// The VM the prepare is for. Required with a scoped token, which the adapter checks
    /// against it. Since contract 1.2.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub state_key: Option<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize, JsonSchema)]
pub struct WorkerPrepareResponse {}

/// Builds a fresh VM image, pulling its base, without a preceding prepare (contract 1.3).
/// Publishes `image.erofs` then `image.id` atomically in `output_dir`; running VMs keep their image.
/// One build per `state_key`: concurrent builds get `S509`; setup/install or write failures get `S507`.
/// Closing or failing `logs` cancels the build, preserves the previous image and releases the key.
#[derive(Debug, Clone, Serialize, Deserialize, JsonSchema)]
pub struct WorkerBuildRequest {
    /// The project token or the VM's scoped token.
    pub auth: String,
    /// The VM the build is for; a scoped token is checked against it.
    pub state_key: String,
    /// Container key, for logs and errors.
    pub worker_name: String,
    pub source: WorkerSource,
    /// Absolute host directory of the build: `<project>/.iii/build/<container>`. Must be under the
    /// adapter's host roots. The adapter writes `image.erofs` there through a temporary file
    /// and a rename.
    pub output_dir: String,
    /// Env of the setup/install steps: `guest_env`, nothing from the host.
    pub env: BTreeMap<String, String>,
    /// Writer end of a channel for the build's output, one `LogRecord` JSON per text frame.
    /// Required: the build lives as long as the caller reads it. When it has had no output to
    /// write for 5 s, the adapter writes a one-byte binary frame to keep the channel alive;
    /// readers take records from text frames only.
    pub logs: StreamChannelRef,
    /// The image reference the build starts from, instead of the manifest's
    /// `runtime.base_image`; `None` keeps the manifest's. Required with a
    /// [`WorkerSource::Binary`], whose package names no base image: a binary build without it
    /// gets `S001`, and so does an implausible reference with any source. An older adapter
    /// ignores the field, so a caller sends it only to one that announces
    /// [`FEATURE_BINARY`](crate::FEATURE_BINARY). Since contract 1.4.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub base_image: Option<String>,
}

/// Reply of `worker::build`, once the image is in place. Since contract 1.3.
#[derive(Debug, Clone, Serialize, Deserialize, JsonSchema)]
pub struct WorkerBuildResponse {
    /// Digest of the image written, `sha256:<hex>`; passed back on `worker::start`.
    pub build_id: String,
    /// The base image the build started from.
    pub base_image: BaseImageRef,
    /// When the build finished, in milliseconds since the Unix epoch.
    pub built_at_ms: u64,
}

/// The base image a build started from. Since contract 1.3.
#[derive(Debug, Clone, Serialize, Deserialize, JsonSchema)]
pub struct BaseImageRef {
    /// The image reference the adapter pulled, e.g. `docker.io/iiidev/node:latest`.
    pub reference: String,
    /// Resolved digest, `None` when the cached rootfs carries none.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub digest: Option<String>,
}

/// Boots the VM. The adapter reads resources from the worker's manifest.
#[derive(Debug, Clone, Serialize, Deserialize, JsonSchema)]
pub struct WorkerStartRequest {
    /// The project token or the VM's scoped token.
    pub auth: String,
    /// Hash of the compose state dir and container key; the same key gets the same persistent upper.
    pub state_key: String,
    /// Container key; becomes `III_WORKER_NAME`.
    pub worker_name: String,
    pub source: WorkerSource,
    /// Complete guest env. Never on the `__vm-boot` argv: the adapter writes it
    /// to `__vm-boot`'s stdin, which sends it to the guest init over the
    /// `iii.env` virtio-console port, not the kernel cmdline (only a build
    /// without an embedded init still uses the cmdline).
    pub env: BTreeMap<String, String>,
    /// The engine's URL as seen from the host.
    pub engine_url: String,
    /// Boot the image `worker::build` wrote, without running `scripts.setup`/`scripts.install`.
    /// With it, the caller does not call `worker::prepare`. An older adapter ignores the field,
    /// so a caller sends it only to one that announces [`FEATURE_BUILD`](crate::FEATURE_BUILD).
    /// Since contract 1.3.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub build: Option<WorkerBuildRef>,
}

/// The build `worker::start` boots. The adapter compares `build_id` with `build_dir/image.id`
/// and refuses a mismatch or a missing file with `S508`; it does not hash the image on start.
/// Since contract 1.3.
#[derive(Debug, Clone, Serialize, Deserialize, JsonSchema)]
pub struct WorkerBuildRef {
    /// [`WorkerBuildResponse::build_id`] of the build.
    pub build_id: String,
    /// The `output_dir` the build was written to.
    pub build_dir: String,
}

#[derive(Debug, Clone, Serialize, Deserialize, JsonSchema)]
pub struct WorkerStartResponse {
    /// Opaque; stable per `state_key`.
    pub vm_id: String,
    /// Increments on every boot of this `vm_id`.
    pub instance: u64,
}

#[derive(Debug, Clone, Serialize, Deserialize, JsonSchema)]
pub struct Wor
```

### Core Architecture Module: `crates/scaffolder-core/src/cli.rs`
```
// Copyright Motia LLC and/or licensed to Motia LLC under one or more
// contributor license agreements. Licensed under the Elastic License 2.0;
// you may not use this file except in compliance with the Elastic License 2.0.
// This software is patent protected. We welcome discussions - reach out at team@iii.dev
// See LICENSE and PATENTS files for details.

//! Scaffolding helpers for `iii project init` (engine): the dotfile-exemption
//! and `data/`-filter rules for the target directory.

use crate::{IiiConfig, ProductConfig, TemplateFetcher, copy_template};
use colored::Colorize;
use std::path::{Path, PathBuf};

/// Resolve the scaffold target directory.
///
/// `None` -> current working directory.
/// `Some("")` -> error (empty argument).
/// `Some(path)` -> that path as a `PathBuf`.
pub fn resolve_root(dir: Option<&str>) -> Result<PathBuf, String> {
    match dir {
        Some(d) if d.trim().is_empty() => Err("directory argument cannot be empty".to_string()),
        Some(d) => Ok(PathBuf::from(d)),
        None => std::env::current_dir().map_err(|e| format!("cannot read cwd: {}", e)),
    }
}

/// Reject scaffolding into a non-empty directory unless the user opted in via
/// `allow_non_empty`, OR the directory is already initialized (detected by
/// the presence of `.iii/project.ini`).
///
/// Hidden dotfiles (`.git/`, `.gitignore`, etc.) are not considered "user
/// content"; anything else, including a `data/` directory, blocks the
/// scaffold (an existing `data/` belongs to some engine and clobbering its
/// project would orphan that state).
pub fn check_directory_state(root: &Path, allow_non_empty: bool) -> Result<(), String> {
    if !root.exists() {
        return Ok(());
    }
    if !root.is_dir() {
        return Err(format!("{} exists but is not a directory", root.display()));
    }
    if root.join(".iii").join("project.ini").exists() {
        return Ok(());
    }
    if allow_non_empty {
        return Ok(());
    }
    let entries: Vec<String> = match std::fs::read_dir(root) {
        Ok(rd) => rd
            .filter_map(|e| e.ok())
            .map(|e| e.file_name().to_string_lossy().into_owned())
            .filter(|name| !name.starts_with('.'))
            .collect(),
        Err(e) => return Err(format!("read {}: {e}", root.display())),
    };
    if entries.is_empty() {
        Ok(())
    } else {
        let mut sample = entries.clone();
        sample.sort();
        let preview: Vec<String> = sample.iter().take(5).cloned().collect();
        let suffix = if sample.len() > 5 {
            format!(", and {} more", sample.len() - 5)
        } else {
            String::new()
        };
        Err(format!(
            "{} contains {}{}",
            root.display(),
            preview.join(", "),
            suffix
        ))
    }
}

/// Build a `TemplateFetcher` -- local-dir fixture when `template_dir` is set,
/// otherwise the canonical remote source from `IiiConfig`.
pub fn build_fetcher(template_dir: Option<&str>) -> anyhow::Result<TemplateFetcher> {
    if let Some(dir) = template_dir {
        Ok(TemplateFetcher::from_local(
            PathBuf::from(dir),
            IiiConfig.name(),
        ))
    } else {
        TemplateFetcher::from_config(&IiiConfig)
    }
}

/// Apply a template to `target`, skipping any files that already exist at the
/// destination. This is the idempotent variant -- safe to re-run without
/// clobbering user edits to `.gitignore`, `iii.worker.yaml`, or any other
/// scaffolded file. Equivalent to `write_if_absent` per-file.
///
/// Merges the root manifest's `language_files` with the per-template overrides.
pub async fn apply_template_idempotent(
    fetcher: &mut TemplateFetcher,
    template_name: &str,
    target: &Path,
) -> anyhow::Result<()> {
    let root_manifest = fetcher.fetch_root_manifest().await?;
    let manifest = fetcher.fetch_template_manifest(template_name).await?;
    let mut language_files = root_manifest.language_files.clone();
    language_files.merge(&manifest.language_files);

    // copy_template writes files unconditionally. To get write-if-absent
    // behavior, scaffold into a tempdir first, then walk it and copy each
    // entry to `target` only when the destination doesn't already exist.
    let staging = tempfile::tempdir()?;
    copy_template(
        fetcher,
        template_name,
        &manifest,
        staging.path(),
        &[],
        &language_files,
    )
    .await?;
    merge_dir_if_absent(staging.path(), target)?;
    Ok(())
}

fn merge_dir_if_absent(src: &Path, dst: &Path) -> std::io::Result<()> {
    for entry in std::fs::read_dir(src)? {
        let entry = entry?;
        let from = entry.path();
        let to = dst.join(entry.file_name());
        let ft = entry.file_type()?;
        if ft.is_dir() {
            std::fs::create_dir_all(&to)?;
            merge_dir_if_absent(&from, &to)?;
        } else if !to.exists() {
            if let Some(parent) = to.parent() {
                std::fs::create_dir_all(parent)?;
            }
            std::fs::copy(&from, &to)?;
        }
    }
    Ok(())
}

/// Print a standardized error block (red header, dimmed cause + fix lines) and
/// return exit code `1`.
pub fn print_err(problem: &str, cause: &str, fix: &str) -> i32 {
    eprintln!("{} {}", "error:".red().bold(), problem);
    eprintln!("  {} {}", "cause:".dimmed(), cause);
    eprintln!("  {} {}", "fix:".dimmed(), fix);
    1
}

```

### Core Architecture Module: `crates/scaffolder-core/src/iii.rs`
```
//! iii-specific [`ProductConfig`] implementation.
//!
//! Lives here (rather than in the engine binary) so that any future caller
//! who wants to drive the scaffolder against the iii product reuses one
//! definition. Constants are also drawn from [`runtime::tool::iii_tool`]
//! where possible to keep docs/install URLs in a single place.
//!
//! [`ProductConfig`]: crate::ProductConfig

use crate::product::ProductConfig;

/// Product-config impl for iii.
#[derive(Debug, Clone, Default)]
pub struct IiiConfig;

impl ProductConfig for IiiConfig {
    fn name(&self) -> &'static str {
        "iii"
    }

    fn display_name(&self) -> &'static str {
        "iii"
    }

    fn default_template_url(&self) -> &'static str {
        "https://github.com/iii-hq/templates.git"
    }

    fn template_url_env(&self) -> &'static str {
        "III_TEMPLATE_URL"
    }

    fn requires_iii(&self) -> bool {
        true
    }

    fn docs_url(&self) -> &'static str {
        // Source of truth lives in `runtime::tool::iii_tool()`. We
        // re-state the URL here because the trait demands `&'static str`
        // and `iii_tool().config().docs_url` is an opaque accessor; if
        // the source of truth moves, a search for `iii.dev/docs` will
        // surface every site that needs to be updated.
        "https://iii.dev/docs"
    }

    fn cli_description(&self) -> &'static str {
        "CLI for scaffolding iii projects"
    }

    fn upgrade_command(&self) -> &'static str {
        "iii update"
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn iii_config_defaults_match_runtime_tool() {
        let cfg = IiiConfig;
        assert_eq!(cfg.name(), "iii");
        assert_eq!(cfg.display_name(), "iii");
        assert_eq!(
            cfg.docs_url(),
            crate::runtime::tool::iii_tool().config().docs_url
        );
        assert!(cfg.requires_iii());
    }
}

```

### Core Architecture Module: `crates/scaffolder-core/src/lib.rs`
```
//! Scaffolder Core - Shared library for project scaffolding CLIs
//!
//! This library provides the core functionality for scaffolding projects from templates.
//! It is designed to be used by multiple CLI binaries (e.g., `iii`) that share
//! the same underlying scaffolding logic but have different product configurations.
//!
//! # Architecture
//!
//! - **Core operations:** template fetching, copying, runtime detection, telemetry
//! - **Workflow orchestration:** `ProductConfig` trait describing each product
//! - **CLI/TUI interface:** cliclack-based prompts exposed via `run`

pub mod cli;
pub mod iii;
pub mod product;
pub mod runtime;
pub mod telemetry;
pub mod templates;
pub mod tui;

// Re-export main types for convenience
pub use iii::IiiConfig;
pub use product::ProductConfig;
pub use runtime::{Language, RuntimeInfo, check_runtimes};
pub use templates::{
    LanguageFiles, RootManifest, TemplateFetcher, TemplateManifest, TemplateSource, copy_template,
};
pub use tui::run;

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2237** (2026-10-27): **Trigger registry: teardown racing a re-home or an in-flight activation leaves bindings firing untracked or resurrects them**
  *Symptoms*: ## Summary  Found while reviewing #2198 (the fix for #2178). There are four races in `engine/src/trigger.rs`. Each one ends with a binding that keeps firing when it shouldn't: either a provider keeps running it with no registry entry left to tear it down, or it gets published live after an explicit unregister or an owner disconnect.  **All four reproduce on `main` (merge base `3ccf2251f`) and on #2198 (`2e872b7cd`).** They are pre-existing and not caused by #2198. That PR removes the accidental serialization the shard guards provided, which only made some interleavings less likely. Repro tests are at the bottom.  ## Cases  ### 1. `unregister_worker` tears bindings down on a stale provider (one-line fix)  `unregister_worker` snapshots the worker's bindings. For each one it calls `remove_if(worker_id matches)`, but then sends `unregister_trigger` to the provider from `trigger.provider_key()` of the **snapshot**, not of the entry actually removed ([code](https://github.com/iii-hq/iii/blob/2e872b7cd01252ac3e7e86d0dafdbe85f20430b7/engine/src/trigger.rs#L544-L566)). Suppose a home provider re-homes some of those bindings (`default` → `shop`) while the loop is awaiting a provider call. The loop then removes the re-homed entries from the registry but tells the fallback to let go. `shop` keeps running them, and nothing can unregister them anymore.  ``` registry still tracks []; `shop` still runs N untracked bindings: [...] ```  N was 52, 31 and 4 in different runs; it depends on DashM

- **Issue #1884** (2026-07-16): **Generated docker-compose .env not forwarded to engine; ${RABBITMQ_USER} unset at runtime**
  *Symptoms*: ## Summary  The generated `docker-compose.yml` does not forward the generated `.env` into the engine container, so `${VAR}` placeholders in `config.yaml` (for example the RabbitMQ credentials) are unset at runtime and the engine fails to boot once a user switches a worker to a remote adapter.  Tested on Linux with engine `0.19.4`.  ## Reproduction  1. `iii project init --docker` (generates `.env` with `RABBITMQ_USER=iii` / `RABBITMQ_PASS=...`). 2. Uncomment the `rabbitmq` service in `docker-compose.yml` and switch `iii-queue` to the `rabbitmq` adapter with `amqp://${RABBITMQ_USER}:${RABBITMQ_PASS}@rabbitmq:5672` in `config.yaml`. 3. `docker compose up`.  ## Actual  ``` Environment variable 'RABBITMQ_USER' not set ```  ## Expected  The credentials the generator wrote to `.env` should be available to the engine's `${VAR}` expansion.  ## Root cause  - The generator writes `.env` with the RabbitMQ creds: `engine/src/cli/project/mod.rs:390-402`. - `${VAR}` in `config.yaml` is expanded by the **engine process**, so the variable must be in the **container's** environment. - Docker Compose only uses `.env` to substitute the compose file itself; it does **not** inject those variables into the container unless the service declares `env_file:` (or an explicit `environment:` list). The generated `iii` service declares neither (templates in `iii-hq/templates`; mirrored at `engine/tests/fixtures/templates/docker/docker-compose.yml`).  ## Proposed fix  Add `env_file: .env` to the generated 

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

### Incident Patch 1: `b83db967` (2026-12-01)
**Commit Message**: fix(engine): drop worker sessions that stop answering; let a replacement wait for the name (#2640)

**File**: `docs/next/creating-workers/worker-manager.mdx` (modified, +20/-0)
```diff
@@ -317,6 +317,26 @@ and reaches only what `expose_functions` exposes.
 Return an empty `namespaces` (or omit it) to leave the session unscoped: it declares any namespace,
 and only `allowed_functions` and `expose_functions` apply.
 
+## Drop silent sessions and hand names over
+
+Every listener, trusted or RBAC, accepts two more keys:
+
+```yaml config.yaml
+- name: iii-worker-manager
+  config:
+    port: 49134
+    idle_timeout_ms: 60000 # default; 0 turns it off, otherwise at least 1000
+    worker_name_conflict: reject # default; or wait
+```
+
+- `idle_timeout_ms`: a session that sends nothing for this long is closed and cleaned up like a
+  disconnect, which frees its worker name, functions, and observers. The engine pings a session
+  quiet for a third of it, and every SDK and browser answers, so an idle worker stays connected.
+- `worker_name_conflict`: with `wait`, a worker whose name another live connection holds stays
+  connected and takes the name when that connection closes, instead of being rejected with
+  `WORKER_NAMESPACE_CONFLICT`. See
+  [Let a replacement wait for the name](../using-iii/namespaces#let-a-replacement-wait-for-the-name).
+
 ## Intercept calls with middleware
 
 Set `middleware_function_id` on the listener to run a function on **every** invocation that comes
```

**File**: `docs/next/creating-workers/worker-manager.mdx.skill.md` (modified, +20/-0)
```diff
@@ -311,6 +311,26 @@ and reaches only what `expose_functions` exposes.
 Return an empty `namespaces` (or omit it) to leave the session unscoped: it declares any namespace,
 and only `allowed_functions` and `expose_functions` apply.
 
+## Drop silent sessions and hand names over
+
+Every listener, trusted or RBAC, accepts two more keys:
+
+```yaml config.yaml
+- name: iii-worker-manager
+  config:
+    port: 49134
+    idle_timeout_ms: 60000 # default; 0 turns it off, otherwise at least 1000
+    worker_name_conflict: reject # default; or wait
+```
+
+- `idle_timeout_ms`: a session that sends nothing for this long is closed and cleaned up like a
+  disconnect, which frees its worker name, functions, and observers. The engine pings a session
+  quiet for a third of it, and every SDK and browser answers, so an idle worker stays connected.
+- `worker_name_conflict`: with `wait`, a worker whose name another live connection holds stays
+  connected and takes the name when that connection closes, instead of being rejected with
+  `WORKER_NAMESPACE_CONFLICT`. See
+  [Let a replacement wait for the name](../using-iii/namespaces#let-a-replacement-wait-for-the-name).
+
 ## Intercept calls with middleware
 
 Set `middleware_function_id` on the listener to run a function on **every** invocation that comes
```

**File**: `docs/next/reference/engine-protocol.mdx` (modified, +16/-0)
```diff
@@ -58,6 +58,16 @@ no header.
 The connection is bidirectional from that point on: the engine pushes `InvokeFunction` frames at the
 worker, and the worker pushes `InvocationResult`, additional registrations, or unregistrations back.
 
+A connection that sends nothing (no frame, nor part of one) for the listener's `idle_timeout_ms`
+(default `60000`, `0` turns it off, at least `1000` otherwise), counted from when the engine
+accepts its session (after RBAC auth), is closed and cleaned up like a
+disconnect: the engine stops its in-flight invocations and frees its worker name, functions, and
+observers. The engine sends a WebSocket ping to a connection quiet for a third of that time, ahead of
+any queued message, so a client that answers pings (every SDK, and every browser) stays connected
+without sending pings of its own. A ping does wait for a message the engine is already writing: a
+client that sends nothing while it receives one message for longer than `idle_timeout_ms` is
+dropped, so raise it for clients that download that slowly.
+
 A connection gets its namespace from the `engine::workers::register` call.
 
 A client can send registration messages before this call. The engine holds these messages until it
@@ -658,6 +668,12 @@ severity:
 | `UNSUPPORTED`                 | `function_id`  | stays open           | Non-fatal. A 0.25 SDK's [`observe` object](#registrations-from-older-sdks) asks for `delivery: "owner"`, or a value the engine does not know; the function is not registered. |
 | `NAMESPACE_FORBIDDEN`         | `worker_name`  | closed by the engine | Fatal. The session's auth scope does not permit the namespace the worker declared. `owner_worker_id` is empty.                                                                |
 
+On a listener with `worker_name_conflict: wait`, the engine sends no `WORKER_NAMESPACE_CONFLICT`.
+It holds the worker's `engine::workers::register` until the owner's connection closes, then
+registers the worker and processes its held messages. A `Reattach` takes the previous connection's
+observers only once the worker holds its name: a worker refused its name, or still waiting for it,
+gets none of them back.
+
 A function id refused because it is [reserved](#reserved-ids) also arrives as
 `FUNCTION_NAMESPACE_CONFLICT`. No worker owns it, so `owner_worker_id` is `engine (reserved prefix)`.
 
```

**File**: `docs/next/reference/engine-protocol.mdx.skill.md` (modified, +16/-0)
```diff
@@ -56,6 +56,16 @@ no header.
 The connection is bidirectional from that point on: the engine pushes `InvokeFunction` frames at the
 worker, and the worker pushes `InvocationResult`, additional registrations, or unregistrations back.
 
+A connection that sends nothing (no frame, nor part of one) for the listener's `idle_timeout_ms`
+(default `60000`, `0` turns it off, at least `1000` otherwise), counted from when the engine
+accepts its session (after RBAC auth), is closed and cleaned up like a
+disconnect: the engine stops its in-flight invocations and frees its worker name, functions, and
+observers. The engine sends a WebSocket ping to a connection quiet for a third of that time, ahead of
+any queued message, so a client that answers pings (every SDK, and every browser) stays connected
+without sending pings of its own. A ping does wait for a message the engine is already writing: a
+client that sends nothing while it receives one message for longer than `idle_timeout_ms` is
+dropped, so raise it for clients that download that slowly.
+
 A connection gets its namespace from the `engine::workers::register` call.
 
 A client can send registration messages before this call. The engine holds these messages until it
@@ -656,6 +666,12 @@ severity:
 | `UNSUPPORTED`                 | `function_id`  | stays open           | Non-fatal. A 0.25 SDK's [`observe` object](#registrations-from-older-sdks) asks for `delivery: "owner"`, or a value the engine does not know; the function is not registered. |
 | `NAMESPACE_FORBIDDEN`         | `worker_name`  | closed by the engine | Fatal. The session's auth scope does not permit the namespace the worker declared. `owner_worker_id` is empty.                                                                |
 
+On a listener with `worker_name_conflict: wait`, the engine sends no `WORKER_NAMESPACE_CONFLICT`.
+It holds the worker's `engine::workers::register` until the owner's connection closes, then
+registers the worker and processes its held messages. A `Reattach` takes the previous connection's
+observers only once the worker holds its name: a worker refused its name, or still waiting for it,
+gets none of them back.
+
 A function id refused because it is [reserved](#reserved-ids) also arrives as
 `FUNCTION_NAMESPACE_CONFLICT`. No worker owns it, so `owner_worker_id` is `engine (reserved prefix)`.
 
```

**File**: `docs/next/using-iii/namespaces.mdx` (modified, +30/-0)
```diff
@@ -233,6 +233,36 @@ same namespace.
 For a worker-name conflict, change the worker name or namespace. For a function conflict, remove the
 duplicate function id or move one worker to another namespace.
 
+### Let a replacement wait for the name
+
+A rollout starts the new instance of a worker while the old one still drains, so the new one meets a
+live owner of its name. Set `worker_name_conflict: wait` on the listener the workers connect
+through, and the engine holds the new registration instead of rejecting it:
+
+```yaml config.yaml
+workers:
+  - name: iii-worker-manager
+    config:
+      port: 49134
+      worker_name_conflict: wait # default: reject
+```
+
+The new worker stays connected, and the engine queues its function registrations and observers.
+When the old connection closes, the new worker takes the name and the engine registers what it
+queued, so its functions answer the next call. The SDK reports the waiting worker as connected, so a
+readiness check must not require it to own its name. A duplicate started by mistake also waits,
+without an error, which is why `reject` is the default. The SDKs register right after they connect;
+a registration that arrives after `registration_namespace_grace_ms` is rejected as with `reject`,
+because the engine has already registered what the worker sent before it. A waiting worker queues at
+most 64 MiB of registrations; past that, the engine closes its connection.
+
+A connection that stops answering, such as a frozen process or a host lost behind a partition, keeps
+its name until the engine drops it after `idle_timeout_ms` (default `60000`, `0` turns it off, at
+least `1000` otherwise): a
+session that sends no frame for that long is closed and cleaned up like a disconnect. The engine
+pings a quiet session, and every SDK answers, so an idle worker is not dropped. A worker that
+comes back after its replacement took the name does not get its functions or observers back.
+
 <Warning>
   A connected worker does not confirm that all its functions are registered. SDKs report a function
   conflict as a warning. Treat the warning as a startup error when the worker requires every
```

**File**: `docs/next/using-iii/namespaces.mdx.skill.md` (modified, +30/-0)
```diff
@@ -231,6 +231,36 @@ same namespace.
 For a worker-name conflict, change the worker name or namespace. For a function conflict, remove the
 duplicate function id or move one worker to another namespace.
 
+### Let a replacement wait for the name
+
+A rollout starts the new instance of a worker while the old one still drains, so the new one meets a
+live owner of its name. Set `worker_name_conflict: wait` on the listener the workers connect
+through, and the engine holds the new registration instead of rejecting it:
+
+```yaml config.yaml
+workers:
+  - name: iii-worker-manager
+    config:
+      port: 49134
+      worker_name_conflict: wait # default: reject
+```
+
+The new worker stays connected, and the engine queues its function registrations and observers.
+When the old connection closes, the new worker takes the name and the engine registers what it
+queued, so its functions answer the next call. The SDK reports the waiting worker as connected, so a
+readiness check must not require it to own its name. A duplicate started by mistake also waits,
+without an error, which is why `reject` is the default. The SDKs register right after they connect;
+a registration that arrives after `registration_namespace_grace_ms` is rejected as with `reject`,
+because the engine has already registered what the worker sent before it. A waiting worker queues at
+most 64 MiB of registrations; past that, the engine closes its connection.
+
+A connection that stops answering, such as a frozen process or a host lost behind a partition, keeps
+its name until the engine drops it after `idle_timeout_ms` (default `60000`, `0` turns it off, at
+least `1000` otherwise): a
+session that sends no frame for that long is closed and cleaned up like a disconnect. The engine
+pings a quiet session, and every SDK answers, so an idle worker is not dropped. A worker that
+comes back after its replacement took the name does not get its functions or observers back.
+
 <Warning>
   A connected worker does not confirm that all its functions are registered. SDKs report a function
   conflict as a warning. Treat the warning as a startup error when the worker requires every
```

**File**: `engine/src/engine/mod.rs` (modified, +591/-71)
```diff
@@ -59,6 +59,13 @@ const LOGS_WS_PREFIX: &[u8] = b"LOGS";
 /// down directly (wedged reader guard).
 const REATTACH_EVICT_TIMEOUT: std::time::Duration = std::time::Duration::from_secs(5);
 
+/// The registrations a connection on a `worker_name_conflict: wait` listener
+/// may queue before its namespace resolves. Waiting for a worker name keeps it
+/// unresolved for as long as the name's holder lives, past the grace period
+/// that bounds the queue elsewhere; past this limit the queue goes and the
+/// connection is closed. One message of the largest size the engine accepts.
+const MAX_WAITING_REGISTRATION_BYTES: usize = crate::workers::worker::MAX_JSON_MESSAGE_BYTES;
+
 /// Function provided by the standalone `queue` worker in each project
 /// namespace. The engine owns receipt generation and uses this function only
 /// as the durable transport boundary.
@@ -110,8 +117,10 @@ pub const REGISTRATION_NAMESPACE_GRACE: Duration = Duration::from_secs(5);
 /// drainer applies everything in arrival order and only publishes `Resolved`
 /// once the queue is empty.
 enum NamespaceState {
-    /// Namespace unknown; registration messages queue in arrival order.
-    Pending(VecDeque<Message>),
+    /// Namespace unknown; registration messages queue in arrival order. The
+    /// count is their encoded bytes, kept only on a `worker_name_conflict:
+    /// wait` listener (see [`MAX_WAITING_REGISTRATION_BYTES`]).
+    Pending(VecDeque<Message>, usize),
     /// Namespace known, queue not yet empty.
     Draining(String, VecDeque<Message>),
     /// Namespace known and queue drained; registrations take the direct path.
@@ -157,6 +166,14 @@ fn is_namespaced_registration(msg: &Message) -> bool {
     )
 }
 
+/// Whether `worker` connected through a listener with `worker_name_conflict:
+/// wait`, where a held worker name is waited for instead of refused.
+fn waits_for_its_name(worker: &WorkerConnection) -> bool {
+    worker.session.as_ref().is_some_and(|session| {
+        session.config.worker_name_conflict == crate::workers::worker::WorkerNameConflict::Wait
+    })
+}
+
 /// The 0.25 message types this engine does not decode, with what replaces
 /// each. A worker that sends one gets one `warn` per connection and type
 /// (`WorkerConnection::first_removed_message`), and the frame is dropped.
@@ -230,6 +247,15 @@ async fn handle_telemetry_frame(bytes: &[u8], peer: &SocketAddr) -> bool {
 /// Messages a connection's writer queues before it flushes them together.
 const WRITER_BATCH: usize = 128;
 
+/// Each connection's namespace grace timer, with the flag a cancel clears.
+type NamespaceGraceTasks = DashMap<
+    Uuid,
+    (
+        tokio::task::JoinHandle<()>,
+        Arc<std::sync::atomic::AtomicBool>,
+    ),
+>;
+
 #[derive(Debug)]
 #[allow(clippy::large_enum_variant)]
 pub enum Outbound {
@@ -472,6 +498,9 @@ pub struct Engine {
     /// worker that has gone away — or whose connection is tearing down — is
     /// taken over, so a worker restart reclaims its own name.
     pub(crate) worker_name_owners: Arc<DashMap<(String, String), Uuid>>,
+    /// Woken whenever a worker-name lease is released, for the connections
+    /// waiting for a name (`worker_name_conflict: wait`).
+    worker_names_released: Arc<tokio::sync::Notify>,
     /// Namespace resolution state per WS connection, seeded by
     /// `begin_namespace_resolution` when the connection is accepted and dropped
     /// by `cleanup_worker`. A connection with no entry here (in-process
@@ -482,7 +511,7 @@ pub struct Engine {
     /// rejected, or the connection tears down — instead of lingering (with its
     /// `engine`/`worker` clones) for the full grace, or, worse, firing after a
     /// rejection and draining a rejected worker's buffered registrations.
-    namespace_grace_tasks: Arc<DashMap<Uuid, tokio::task::JoinHandle<()>>>,
+    namespace_grace_tasks: Arc<NamespaceGraceTasks>,
     pub(crate) active_scope: Arc<std::sync::Mutex<Option<crate::workers::reload::ScopeBuilder>>>,
     /// Registration namespace grace in milliseconds, resolved from the global
     /// engine config by `EngineBuilder::build`. Read through
@@ -544,6 +573,7 @@ impl Engine {
             configuration_listeners: Arc::new(Default::default()),
             function_owners,
             worker_name_owners: Arc::new(DashMap::new()),
+            worker_names_released: Arc::new(tokio::sync::Notify::new()),
             namespace_states: Arc::new(DashMap::new()),
             namespace_grace_tasks: Arc::new(DashMap::new()),
             active_scope,
@@ -1190,36 +1220,42 @@ impl Engine {
     #[doc(hidden)]
     pub fn begin_namespace_resolution(&self, worker: &WorkerConnection) {
         self.namespace_states
-            .insert(worker.id, NamespaceState::Pending(VecDeque::new()));
+            .insert(worker.id, NamespaceState::Pending(VecDeque::new(), 0));
 
         let engine = self.clone();
         let worker = worker.clone();
         let grace = self.registration
```

**File**: `engine/src/worker_connections/mod.rs` (modified, +38/-0)
```diff
@@ -402,6 +402,10 @@ pub struct WorkerConnection {
     /// path runs the connection's cleanup). Shared across clones so the
     /// registry's copy can wake the socket task.
     pub evict: Arc<Notify>,
+    /// The connection's socket writer task, set by `handle_worker`, so
+    /// [`Self::end_session`] can stop it even while it is stuck on a peer
+    /// that stopped reading.
+    pub(crate) writer: Arc<std::sync::OnceLock<tokio::task::AbortHandle>>,
     /// True once a `handle_worker` read loop services this connection — i.e.
     /// `evict` has a listener whose exit path will run the cleanup. Reattach
     /// uses this to choose between "evict and await the reader's own
@@ -438,9 +442,35 @@ pub struct WorkerConnection {
     /// The routed calls this connection answered last, when it declared
     /// `observe.v2`: its report items for them are refused (decision 38).
     pub routed_answers: Arc<crate::observer::RoutedAnswers>,
+    /// A `Reattach`'s `(previous connection, token)` whose observers wait for
+    /// this connection's namespace resolution, which runs after its worker
+    /// name is granted.
+    pub pending_reattach: Arc<std::sync::Mutex<Option<PendingReattach>>>,
+    /// The worker-name lease a `Reattach` moved to this connection, until its
+    /// register keeps or releases it.
+    pub(crate) moved_lease: Arc<std::sync::Mutex<Option<(String, String)>>>,
+    /// When the peer last sent bytes (the connection's inbound reader keeps it).
+    pub(crate) activity: Arc<crate::workers::worker::inbound::Activity>,
 }
 
+/// `(previous connection, reattach token)` of a deferred `Reattach`.
+pub type PendingReattach = (Uuid, Option<String>);
+
 impl WorkerConnection {
+    /// Ends the session at once: aborts the writer, which fails the read
+    /// loop's pending sends to it, and evicts the connection, so the read loop
+    /// exits and runs the cleanup. A loop waiting on another connection's
+    /// queue gets there once that one moves or is dropped by its own deadline.
+    /// A loop waiting on something else that never returns (an RBAC
+    /// registration hook with no answer) is never cleaned up: its name stays
+    /// held.
+    pub(crate) fn end_session(&self) {
+        if let Some(writer) = self.writer.get() {
+            writer.abort();
+        }
+        self.evict.notify_one();
+    }
+
     pub fn new(channel: mpsc::Sender<Outbound>) -> Self {
         let id = Uuid::new_v4();
         Self {
@@ -467,6 +497,7 @@ impl WorkerConnection {
             receive_sdk_version: Arc::new(StdRwLock::new(None)),
             session: None,
             evict: Arc::new(Notify::new()),
+            writer: Arc::default(),
             has_reader: Arc::new(AtomicBool::new(false)),
             cleanup_claimed: Arc::new(AtomicBool::new(false)),
             cleanup_done: Arc::new(watch::channel(false).0),
@@ -476,6 +507,9 @@ impl WorkerConnection {
             removed_messages_pending: Arc::default(),
             inflight_depths: Arc::default(),
             routed_answers: Arc::new(crate::observer::RoutedAnswers::default()),
+            pending_reattach: Arc::default(),
+            moved_lease: Arc::default(),
+            activity: Arc::new(crate::workers::worker::inbound::Activity::new()),
         }
     }
 
@@ -500,6 +534,7 @@ impl WorkerConnection {
             namespace: None,
             session: Some(Arc::new(session)),
             evict: Arc::new(Notify::new()),
+            writer: Arc::default(),
             has_reader: Arc::new(AtomicBool::new(false)),
             cleanup_claimed: Arc::new(AtomicBool::new(false)),
             cleanup_done: Arc::new(watch::channel(false).0),
@@ -514,6 +549,9 @@ impl WorkerConnection {
             removed_messages_pending: Arc::default(),
             inflight_depths: Arc::default(),
             routed_answers: Arc::new(crate::observer::RoutedAnswers::default()),
+            pending_reattach: Arc::default(),
+            moved_lease: Arc::default(),
+            activity: Arc::new(crate::workers::worker::inbound::Activity::new()),
         }
     }
 
```

---

### Incident Patch 2: `7177e045` (2026-12-01)
**Commit Message**: fix(website): deduplicate email_submit in GA4/PostHog and attach PostHog email via $set_once (#2642)

Co-authored-by: iii harness (openrouter/google/gemini-4-neon) <[REDACTED_EMAIL]>

**File**: `website/components/site/analytics.tsx` (modified, +14/-7)
```diff
@@ -7,18 +7,25 @@ import { ANALYTICS_ENABLED, CONSENT_KEY, GA_MEASUREMENT_ID } from '@/lib/analyti
 const GTM_ID = 'GTM-N8DCTFB8'
 const COMMON_ROOM_SITE = 'da18833a-8f00-4ad0-9833-6608b59a713a'
 
+// Events already forwarded to GA4 by GTM-N8DCTFB8 tag #39's Custom Event trigger.
+// For those events we only push to `dataLayer` (avoiding double-counting in GA4);
+// for newer events (e.g. `install_command_copied`, `ask_ai_click`, `email_signup_confirmed`)
+// we dispatch directly via `gtag('event', ...)` so no GTM container edits are needed.
+const GTM_FORWARDED_RE =
+  '/^(?:cta_click|tab_switch|flow_control|nav_click|experience_start|experience_step_reveal|experience_step_advance|experience_complete|experience_restart|email_submit)$/'
+
 // Window-level bridge:
-// 1. Pushes `{ event, ...params }` to `dataLayer` so existing GTM Custom Event triggers keep firing.
-// 2. Calls `gtag('event', name, { send_to: GA_MEASUREMENT_ID, ...params })` so every custom event and parameter
-//    lands directly in GA4 (with session UTMs attached) without needing per-event GTM tag/macro edits.
-// 3. Calls `posthog.capture(name, params)` so custom events (e.g. `install_command_copied`, `email_signup_submitted`)
-//    also appear in PostHog funnels and breakdowns.
+// 1. Pushes `{ event, ...params }` to `dataLayer` so existing GTM Custom Event triggers fire.
+// 2. Calls `gtag('event', name, { send_to: GA_MEASUREMENT_ID, ...params })` for events not already
+//    forwarded by GTM tag #39 so every custom event lands in GA4 exactly once (with session UTMs attached).
+// 3. Calls `posthog.capture(name, { ...params, ...posthogOnlyParams })` so PostHog receives both shared params and
+//    any PostHog-only properties (e.g. `email` on `email_submit`) without ever sending PII to GA4/dataLayer.
 const loaders = `(function(){
-var K=${JSON.stringify(CONSENT_KEY)},G=${JSON.stringify(GA_MEASUREMENT_ID)};
+var K=${JSON.stringify(CONSENT_KEY)},G=${JSON.stringify(GA_MEASUREMENT_ID)},F=${GTM_FORWARDED_RE};
 function ok(){try{return localStorage.getItem(K)==="accepted"}catch(e){return false}}
 window.dataLayer=window.dataLayer||[];
 window.gtag=window.gtag||function(){window.dataLayer.push(arguments)};
-window.iiiTrack=function(n,p){if(!ok())return;var o={event:n},c={};if(p)for(var k in p)if(Object.prototype.hasOwnProperty.call(p,k)&&p[k]!==undefined){o[k]=p[k];c[k]=p[k]}window.dataLayer.push(o);try{window.gtag("event",n,Object.assign({send_to:G},c))}catch(_){}try{if(window.posthog&&typeof window.posthog.capture==="function")window.posthog.capture(n,c)}catch(_){}};
+window.iiiTrack=function(n,p,ph){if(!ok())return;var o={event:n},c={};if(p)for(var k in p)if(Object.prototype.hasOwnProperty.call(p,k)&&p[k]!==undefined){o[k]=p[k];c[k]=p[k]}window.dataLayer.push(o);if(!F.test(n)){try{window.gtag("event",n,Object.assign({send_to:G},c))}catch(_){}}try{if(window.posthog&&typeof window.posthog.capture==="function"){var pc=Object.assign({},c);if(ph)for(var j in ph)if(Object.prototype.hasOwnProperty.call(ph,j)&&ph[j]!==undefined)pc[j]=ph[j];window.posthog.capture(n,pc)}}catch(_){}};
 window.iiiLoadGTM=function(){if(window.__iiiGTMLoaded||!ok())return;window.__iiiGTMLoaded=true;
 window.dataLayer.push({"gtm.start":Date.now(),event:"gtm.js"});
 var s=document.createElement("script");s.async=true;s.src="https://www.googletagmanager.com/gtm.js?id=${GTM_ID}";document.head.appendChild(s)};
```

**File**: `website/lib/analytics.ts` (modified, +25/-11)
```diff
@@ -23,8 +23,12 @@ declare global {
     gtag?: (...args: unknown[]) => void
     posthog?: {
       capture?: (event: string, properties?: Record<string, unknown>) => void
+      setPersonProperties?: (
+        userPropertiesToSet?: Record<string, unknown>,
+        userPropertiesToSetOnce?: Record<string, unknown>,
+      ) => void
     }
-    iiiTrack?: (event: string, params?: AnalyticsParams) => void
+    iiiTrack?: (event: string, params?: AnalyticsParams, posthogOnlyParams?: AnalyticsParams) => void
     iiiLoadGTM?: () => void
     iiiLoadCommonRoomSignals?: () => void
     iiiLoadPostHog?: () => void
@@ -54,10 +58,13 @@ export function writeConsent(value: Consent) {
   }
 }
 
-/** Push a named event to GTM/GA4 and PostHog. Safe no-op without consent. */
-export function track(event: string, params?: AnalyticsParams) {
+/**
+ * Push a named event to GTM/GA4 and PostHog. Safe no-op without consent.
+ * Optional `posthogOnlyParams` are attached solely to `posthog.capture` and never sent to `dataLayer` or GA4.
+ */
+export function track(event: string, params?: AnalyticsParams, posthogOnlyParams?: AnalyticsParams) {
   if (typeof window === 'undefined') return
-  window.iiiTrack?.(event, params)
+  window.iiiTrack?.(event, params, posthogOnlyParams)
 }
 
 /** Shorthand for the site-wide `cta_click` event. */
@@ -97,13 +104,20 @@ export function trackInstallCommandCopy(options: {
   })
 }
 
-/** Track an email signup submission across both GA4 (`generate_lead` + `email_signup_submitted`) and PostHog. */
-export function trackEmailSignup(location: string) {
+/**
+ * Track an email signup submission:
+ * - Attaches `email` to the visitor's PostHog person profile using `$set_once` (never overwrites an existing email).
+ * - Emits a single `email_submit` event across GTM/GA4 (PII-free) and PostHog (with `email` as an event property so
+ *   append-only event history retains every email submitted by a user).
+ */
+export function trackEmailSignup(location: string, email?: string) {
   const params = { form_location: location, method: 'website_email_signup' }
-  track('email_submit', params)
-  track('email_signup_submitted', params)
-  // Emit GA4's standard lead key-event name directly to gtag without duplicating a PostHog event.
-  if (typeof window !== 'undefined' && readConsent() === 'accepted') {
-    window.gtag?.('event', 'generate_lead', { send_to: GA_MEASUREMENT_ID, ...params })
+  if (email && typeof window !== 'undefined' && readConsent() === 'accepted') {
+    try {
+      window.posthog?.setPersonProperties?.(undefined, { email })
+    } catch {
+      // best-effort enrichment
+    }
   }
+  track('email_submit', params, email ? { email } : undefined)
 }
```

**File**: `website/lib/subscribe.ts` (modified, +1/-1)
```diff
@@ -19,7 +19,7 @@ const EMAIL_KEY = 'iii_access_email'
  * already subscribed also answers 200, and gets no email).
  */
 export async function subscribe(email: string, location: string) {
-  trackEmailSignup(location)
+  trackEmailSignup(location, email)
   try {
     localStorage.setItem(REQUESTED_KEY, 'true')
     localStorage.setItem(EMAIL_KEY, email)
```

**File**: `website/scripts/analytics.test.ts` (modified, +42/-1)
```diff
@@ -1,6 +1,6 @@
 import assert from "node:assert/strict"
 import { test } from "node:test"
-import { detectInstallCommandType } from "../lib/analytics"
+import { CONSENT_KEY, detectInstallCommandType, trackEmailSignup } from "../lib/analytics"
 
 test("detectInstallCommandType recognizes the standard curl installer", () => {
   assert.equal(detectInstallCommandType("curl -fsSL https://iii.dev/registry/install/iii/latest.sh | sh"), "curl")
@@ -51,3 +51,44 @@ test("detectInstallCommandType ignores standalone non-install commands and unrel
   assert.equal(detectInstallCommandType("iii call math::add a=2 b=3"), null)
   assert.equal(detectInstallCommandType("npm install iii-sdk"), null)
 })
+
+test("trackEmailSignup keeps email PostHog-only (event property + $set_once) and out of shared/GA params", () => {
+  const tracked: Array<{ event: string; params: unknown; posthogOnly: unknown }> = []
+  const setPersonCalls: Array<{ set: unknown; setOnce: unknown }> = []
+
+  const origWindow = globalThis.window
+  const origStorage = globalThis.localStorage
+  try {
+    Object.defineProperty(globalThis, "localStorage", {
+      configurable: true,
+      value: { getItem: (key: string) => (key === CONSENT_KEY ? "accepted" : null) },
+    })
+    Object.defineProperty(globalThis, "window", {
+      configurable: true,
+      value: {
+        iiiTrack: (event: string, params?: unknown, posthogOnly?: unknown) => {
+          tracked.push({ event, params, posthogOnly })
+        },
+        posthog: {
+          setPersonProperties: (set?: unknown, setOnce?: unknown) => {
+            setPersonCalls.push({ set, setOnce })
+          },
+        },
+      },
+    })
+
+    trackEmailSignup("hero", "dev@acme.io")
+
+    assert.deepEqual(setPersonCalls, [{ set: undefined, setOnce: { email: "dev@acme.io" } }])
+    assert.deepEqual(tracked, [
+      {
+        event: "email_submit",
+        params: { form_location: "hero", method: "website_email_signup" },
+        posthogOnly: { email: "dev@acme.io" },
+      },
+    ])
+  } finally {
+    Object.defineProperty(globalThis, "window", { configurable: true, value: origWindow })
+    Object.defineProperty(globalThis, "localStorage", { configurable: true, value: origStorage })
+  }
+})
```

#### Recent Merged Pull Requests:
- **PR #2646** (2026-12-01): docs(changelog): add 0.27.1 release notes (@ytallo)
- **PR #2644** (2026-12-01): feat(website): add IPv4-only CloudFront PostHog proxy at e.iii.dev (@anthonyiscoding)
- **PR #2643** (2026-12-01): feat(docs): track install_command_copied across Next.js docs (@anthonyiscoding)
- **PR #2642** (2026-12-01): fix(website): deduplicate email_submit in GA4/PostHog and attach PostHog email via $set_once (@anthonyiscoding)
- **PR #2640** (2026-12-01): fix(engine): drop worker sessions that stop answering; let a replacement wait for the name (@ytallo)
- **PR #2638** (2026-12-01): feat(website): track install command copies and email signups in GA4 and PostHog (@anthonyiscoding)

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

## X. engine): drop worker sessions that stop answering; let a replacement wait for th

**RULE**:
When implementing operations in `docs/next/creating-workers/worker-manager.mdx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in iii-hq/iii. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b83db967`: engine): drop worker sessions that stop answering; let a replacement wait for the name. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/next/creating-workers/worker-manager.mdx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
## Drop silent sessions and hand names over

Every listener, trusted or RBAC, accepts two more keys:

```yaml config.yaml
- name: iii-worker-manager
  config:
    port: 49134
    idle_timeout_ms: 60000 # default; 0 turns it off, otherwise at least 1000
    worker_name_conflict: reject # default; or wait
```

- `idle_timeout_ms`: a session that sends nothing for this long is closed and cleaned up like a
  disconnect, which frees its worker name, functions, and observers. The engine pings a session
  quiet for a third of it, and every SDK and browser answers, so an idle worker stays connected.
- `worker_name_conflict`: with `wait`, a worker whose name another live connection holds stays
  connected and takes the name when that connection closes, instead of being rejected with
  `WORKER_NAMESPACE_CONFLICT`. See
  [Let a replacement wait for the name](../using-iii/namespaces#let-a-replacement-wait-for-the-name).

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b83db967` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
