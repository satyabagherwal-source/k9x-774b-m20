# Domain G — Architecture Intelligence: Architecture Intelligence: agent-of-empires-agent-of-empires-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-of-empires-agent-of-empires-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T15:26:08.899Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-of-empires-agent-of-empires-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-of-empires-agent-of-empires-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T15:26:08.899Z`  
> **Learning ID**: `LEARN-EVO-agent-of-empires-agent-of-empires-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-of-empires-agent-of-empires-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source**: github ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Source Version**: `5b146744`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T15:25:53.103Z  
> **Learning ID**: `learn-github-agent-of-empires-agent-of-empires`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): agent-of-empires/agent-of-empires

> **Canonical Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-22T15:25:53.098Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `agent-of-empires/agent-of-empires`
- **Description**: Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 5513 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `scripts/check-no-claude-in-core.py`
```
#!/usr/bin/env python3
"""Fail if core mentions Claude outside the allowlist (epic #5308, "zero Claude in core").

Claude support moves to the Claude plugin. Once it has, `claude`, `claudeCode`
and `CLAUDE_` must not reappear in the core trees below. The match is
case-insensitive, so it also catches `Claude` in prose.

Scanned: tracked files under src/, web/src/, docker/ and acp-worker/.

Allowlist (the only places Claude may stay):
  - src/migrations/                  immutable migrations rewrite persisted Claude data
  - src/telemetry/sanitize.rs        model-family bucket for Anthropic model names
  - CHANGELOG.md                     outside the scanned trees, listed for completeness

CI wires this in disabled form until the removal work (C25 to C29) has landed on
integration/claude-removal; see .github/workflows/ci.yml.

Usage:
    python3 scripts/check-no-claude-in-core.py [--self-test]
"""

import re
import subprocess
import sys
from pathlib import Path

REPO_ROOT = Path(__file__).resolve().parent.parent

SCANNED = ("src/", "web/src/", "docker/", "acp-worker/")

ALLOWLIST = (
    "src/migrations/",
    "src/telemetry/sanitize.rs",
    "CHANGELOG.md",
)

PATTERN = re.compile(r"claude", re.IGNORECASE)


def is_scanned(path):
    return path.startswith(SCANNED) and not path.startswith(ALLOWLIST)


def find_hits(path, text):
    return [
        (path, number, line.strip())
        for number, line in enumerate(text.splitlines(), 1)
        if PATTERN.search(line)
    ]


def tracked_files():
    out = subprocess.run(
        ["git", "ls-files", "-z"], cwd=REPO_ROOT, capture_output=True, check=True
    ).stdout
    return [p for p in out.decode().split("\0") if p]


def self_test():
    cases = [
        ("src/agents.rs", True),
        ("web/src/App.tsx", True),
        ("docker/Dockerfile", True),
        ("acp-worker/adapters/package.json", True),
        ("src/migrations/v012_acp_rename.rs", False),
        ("src/telemetry/sanitize.rs", False),
        ("src/telemetry/mod.rs", True),
        ("CHANGELOG.md", False),
        ("docs/claude.md", False),
        ("tests/e2e/harness.rs", False),
    ]
    for path, expected in cases:
        assert is_scanned(path) == expected, path

    for line in ("let c = claudeCode;", "env CLAUDE_CONFIG_DIR", "Claude Code", "claude"):
        assert find_hits("f", line), line
    assert not find_hits("f", "let agent = codex;")
    assert find_hits("f", "a\nb claude\nc") == [("f", 2, "b claude")]
    print("self-test ok")


def main():
    if "--self-test" in sys.argv[1:]:
        self_test()
        return 0

    hits = []
    for path in tracked_files():
        if not is_scanned(path):
            continue
        try:
            text = (REPO_ROOT / path).read_text(encoding="utf-8", errors="replace")
        except FileNotFoundError:
            continue
        hits.extend(find_hits(path, text))

    for path, number, line in hits:
        print(f"{path}:{number}: {line}")
    if hits:
        print(f"\n{len(hits)} Claude reference(s) in core outside the allowlist", file=sys.stderr)
        return 1
    return 0


if __name__ == "__main__":
    sys.exit(main())

```

### Core Architecture Module: `src/acp/acp_client/connection/command_loop.rs`
```
//! The between-prompt command loop over an established session, including
//! the driven conversation reset.

use crate::acp::state::{Event, TurnIdentity};
use agent_client_protocol::v1::schema::{
    CancelNotification, McpServer, NewSessionRequest, NewSessionResponse, SessionConfigId,
    SessionConfigOption, SessionConfigValueId, SessionId, SetSessionConfigOptionRequest,
};
use agent_client_protocol::v1::ConnectionTo;
use agent_client_protocol::Agent;
use std::collections::VecDeque;
use std::path::PathBuf;
use std::sync::atomic::Ordering;
use std::sync::Arc;
use tokio::sync::{mpsc, oneshot};
use tracing::{debug, info, warn};

use super::notifications::{now_ms, Shared};
use crate::acp::acp_client::between_prompt::{
    between_prompt_stop_reason, BETWEEN_PROMPT_IDLE_CHECK_INTERVAL,
};
use crate::acp::acp_client::commands::{ClientCmd, ModeConfirmation, PromptInput};
use crate::acp::acp_client::config_options::{
    config_option_failure_event, config_options_event, dispatch_set_config_option,
    dispatch_set_mode, mode_config_id, model_config_values, model_option, modes_available_event,
    thought_level_config_id, ConfigOptionDispatchPurpose, SessionChannels,
};
use crate::acp::acp_client::control::DaemonControlClient;
use crate::acp::acp_client::control::{control_outcome_reason, prompt_outcome_to_response};
use crate::acp::acp_client::delete::handle_delete_session_cmd;
use crate::acp::acp_client::errors::acp_internal_error;
use crate::acp::acp_client::errors::AcpError;
use crate::acp::acp_client::lifecycle::LifecycleEnvelope;
use crate::acp::acp_client::pre_assignment::CarriedPrompts;
use crate::acp::acp_client::rate_limit::take_rate_limit_from_captured_rejection;
use crate::acp::acp_client::reset::{
    await_reset_request, ResetRequestError, ResetSessionOutcome, SESSION_RESET_IN_TASK_TIMEOUT,
};
use crate::acp::acp_client::session_identity::{ordered_session_request, SessionRequestError};
use crate::acp::acp_client::turns::CancelOutcome;
use crate::acp::aoe_meta::Primitive;

pub(super) struct Session {
    pub(super) connection: ConnectionTo<Agent>,
    pub(super) shared: Arc<Shared>,
    pub(super) control: Option<Arc<DaemonControlClient>>,
    /// Mirrors the ingress's committed identity, refreshed each iteration so
    /// a reset's swap cannot be missed.
    pub(super) acp_session_id: SessionId,
    /// The id came from storage rather than this agent, so a prompt
    /// rejection may mean the agent dropped it (#3560).
    pub(super) session_from_storage: bool,
    pub(super) channels: SessionChannels,
    pub(super) steering_capable: bool,
    pub(super) close_capable: bool,
    pub(super) source_profile: Option<String>,
    pub(super) default_effort: Option<String>,
    pub(super) default_model_config: std::collections::BTreeMap<String, String>,
    pub(super) default_mode: Option<String>,
    pub(super) default_model: Option<String>,
    pub(super) agent_cwd: PathBuf,
    /// Capability-filtered servers, forwarded again by a driven reset.
    pub(super) mcp_servers: Vec<McpServer>,
    pub(super) cmd_rx: mpsc::Receiver<ClientCmd>,
    pub(super) lifecycle_rx: mpsc::Receiver<LifecycleEnvelope>,
    /// Steers the adapter handed back unconsumed, run as ordinary turns.
    /// Kept here rather than re-sent on the bounded channel this task drains.
    pub(super) pending_prompts: VecDeque<PromptInput>,
    /// Accepted before `cmd_rx`; stays shared until popped so a stop or a
    /// second restart still sees what has not run.
    pub(super) carried_prompts: CarriedPrompts,
}

/// A named cancel whose control write failed: the turn is still live, so the
/// caller is told the worker is not ready, never that the turn is gone.
pub(super) fn control_write_failed(error: &agent_client_protocol::Error) -> AcpError {
    warn!(target: "acp.protocol", %error, "named session/cancel was not written to the runner");
    AcpError::NotRunning
}

impl Session {
    pub(super) async fn send_cancel(&self) -> Result<(), agent_client_protocol::Error> {
        self.send_cancel_checked(false).await
    }

    /// A cancel naming a turn must not report `Requested` for a frame the
    /// runner never got, so its failed control write is an error. An
    /// unconditional cancel ignores it.
    pub(super) async fn send_cancel_for(
        &self,
        expect: Option<TurnIdentity>,
    ) -> Result<(), agent_client_protocol::Error> {
        self.send_cancel_checked(expect.is_some()).await
    }

    async fn send_cancel_checked(&self, strict: bool) -> Result<(), agent_client_protocol::Error> {
        #[cfg(test)]
        let _gate = self.shared.cancel_send_gate.read().await;
        match self.control.as_ref() {
            Some(control) => match control.cancel().await {
                Err(e) if strict => Err(acp_internal_error(e.to_string())),
                _ => Ok(()),
            },
            None => self
                .connection
                .send_notification(CancelNotification::new(self.acp_session_id.clone())),
        }
    }

    /// A subagent session only honours `session/cancel` when it announced the
    /// capability; the root turn is unaffected either way.
    pub(super) async fn cancel_child(&self, session_id: String) -> bool {
        let child = SessionId::from(session_id.clone());
        if !self
            .shared
            .ingress
            .child_route(&child)
            .is_some_and(|route| route.cancel_capable)
        {
            return false;
        }
        match self.control.as_ref() {
            Some(control) => control.cancel_session(session_id).await,
            None => self
                .connection
                .send_notification(CancelNotification::new(child))
                .is_ok(),
        }
    }

    pub(super) fn dispatch_config_option(
        &mut self,
        config_id: String,
        value: String,
        remember: bool,
    ) {
        // A reset re-applies `default_model`, so it follows the live pick.
        if self
            .channels
            .model_option
            .as_ref()
            .is_some_and(|option| option.id == config_id)
        {
            self.default_model = Some(value.clone());
        }
        if remember {
            self.default_model_config
                .insert(config_id.clone(), value.clone());
        }
        dispatch_set_config_option(
            &self.connection,
            &self.acp_session_id,
            config_id,
            value,
            ConfigOptionDispatchPurpose::Generic,
            self.shared.event_tx.clone(),
            None,
        );
    }

    pub(super) fn dispatch_mode(
        &self,
        mode_id: String,
        while_prompting: bool,
        confirmed: Option<ModeConfirmation>,
    ) {
        dispatch_set_mode(
            &self.connection,
            &self.acp_session_id,
            mode_id,
            &self.channels,
            self.shared.event_tx.clone(),
            while_prompting,
            confirmed,
        );
    }

    pub(super) async fn run(mut self) -> Result<(), agent_client_protocol::Error> {
        // Only polled while parked between prompts, so the per-prompt
        // watchdog stays the sole idle authority during a turn and this emit
        // is serialized with every command.
        let mut idle_tick = tokio::time::interval(BETWEEN_PROMPT_IDLE_CHECK_INTERVAL);
        idle_tick.set_missed_tick_behavior(tokio::time::MissedTickBehavior::Skip);
        let shared = self.shared.clone();
        let mut completion = shared.adopted_completion_tx.subscribe();
        loop {
            self.acp_session_id =
                self.shared.ingress.current().ok_or_else(|| {
                    acp_internal_error("native session is not established".into())
                })?;
            let cancel_deadline = *shared.cancel_deadline.lock().unwrap();
            // Carried and fallback prompts go first. They wait while an adopted turn is
            // outstanding, since sending now would supersede it; new prompts queue behind them.
            let queued = if shared.adopted_turn_active.load(Ordering::Relaxed) {
                None
            } else {
                self.carried_prompts
                    .pop_front()
                    .or_else(|| self.pending_prompts.pop_front())
            };
            let cmd = match queued {
                Some(prompt) => Some(ClientCmd::Prompt(prompt)),
                None => tokio::select! {
                    biased;
                    outcome = async {
                        completion.wait_for(Option::is_some).await.expect("shared owns the completion sender").clone().unwrap()
                    } => {
                        let finished = self.finish_adopted_turn(outcome).await;
                        shared.adopted_completion_tx.send_replace(None);
                        shared.runner_completion_pending.store(false, Ordering::Release);
                        shared.local_prompt_settled.notify_waiters();
                        if finished? {
                            break;
                        }
                        continue;
                    }
                    cmd = self.cmd_rx.recv() => cmd,
                    _ = async {
                        match cancel_deadline {
                            Some(deadline) => tokio::time::sleep_until(deadline).await,
                            None => std::future::pending().await,
                        }
                    } => {
                        let owner = shared.turns.current();
                        if shared.prompt_in_flight.swap(false, Ordering::Relaxed)
                            && shared.terminal_claim.claim()
                        {
                            self.stand_down_idle_completion();
                            *shared.cancel_deadline.lock().unwrap() = None;
                            shared.publish_terminal(owner, "agent_unresponsive".into(), vec![]).await;
                            break;
   
```

### Core Architecture Module: `src/acp/acp_client/lifecycle.rs`
```
//! Classifies agent updates into the turn-level facts the watchdogs act on.

use crate::acp::agent_profiles;
use crate::acp::aoe_meta::{Handled, Primitive};
use crate::acp::state::Event;
use agent_client_protocol::v1::schema::{
    CompactionStatus, ContentBlock, SessionUpdate, ToolCallContent, ToolCallStatus,
};
use tokio::sync::mpsc;
use tracing::trace;

use super::raw_input::wakeup_event_from_raw;
use super::update_events::{is_compact_completion, is_compact_failure, is_compact_start};

#[derive(Debug, Clone)]
pub(crate) enum LifecycleSignal {
    /// Transcript progress that resets the silent-orphan timer.
    Progress,
    /// A tool call started or moved to `InProgress`. `is_background_task`
    /// carries the SDK `run_in_background` flag from `raw_input`.
    ToolStarted {
        id: String,
        is_background_task: bool,
    },
    /// A tool call reached `Completed` or `Failed`. `off_protocol_work` is
    /// only detected on successful completions.
    ToolCompleted {
        id: String,
        succeeded: bool,
        off_protocol_work: Option<OffProtocolWorkKind>,
    },
    /// Cost-populated `UsageUpdate`, the adapter's end-of-turn accounting
    /// marker. Not progress.
    TerminalUsage,
    /// `ScheduleWakeup` registered an absolute wake time.
    WakeupPending {
        at: crate::time::Timestamp,
    },
    /// Validated traffic from a subagent session: liveness only, so it keeps
    /// any end-of-turn accounting already seen.
    SubagentActivity,
    CompactionStarted,
    CompactionCompleted,
    /// The adapter emits this after the turn's own terminal on a cancel, so
    /// it must never read as the start of new work.
    CompactionFailed,
}

/// `None` for ambient updates (mode, commands, usage without cost) that must
/// not reset the watchdog timer.
pub(super) fn classify_lifecycle_signal(update: &SessionUpdate) -> Option<LifecycleSignal> {
    match update {
        SessionUpdate::UsageUpdate(u) if u.cost.is_some() => Some(LifecycleSignal::TerminalUsage),
        SessionUpdate::AgentMessageChunk(chunk) => {
            // Completion is checked before start so marker drift cannot
            // misroute an end as a fresh start.
            if let ContentBlock::Text(t) = &chunk.content {
                if is_compact_completion(&t.text) {
                    return Some(LifecycleSignal::CompactionCompleted);
                }
                if is_compact_failure(&t.text) {
                    return Some(LifecycleSignal::CompactionFailed);
                }
                if is_compact_start(&t.text) {
                    return Some(LifecycleSignal::CompactionStarted);
                }
            }
            Some(LifecycleSignal::Progress)
        }
        SessionUpdate::CompactionUpdate(u) => Some(match u.status {
            CompactionStatus::InProgress => LifecycleSignal::CompactionStarted,
            CompactionStatus::Completed => LifecycleSignal::CompactionCompleted,
            CompactionStatus::Failed | CompactionStatus::Cancelled => {
                LifecycleSignal::CompactionFailed
            }
            // Custom and future statuses (`paused`) keep the compaction open.
            _ => LifecycleSignal::Progress,
        }),
        SessionUpdate::AgentThoughtChunk(_)
        | SessionUpdate::Plan(_)
        | SessionUpdate::CompactionSummaryChunk(_) => Some(LifecycleSignal::Progress),
        SessionUpdate::ToolCall(tc) => {
            let id = tc.tool_call_id.0.to_string();
            // Replay reports a final status on the initial call (#5206); a
            // `ToolStarted` here would never be closed.
            Some(match tc.status {
                ToolCallStatus::Completed => LifecycleSignal::ToolCompleted {
                    id,
                    succeeded: true,
                    off_protocol_work: detect_off_protocol_work_completed(&tc.content),
                },
                ToolCallStatus::Failed => LifecycleSignal::ToolCompleted {
                    id,
                    succeeded: false,
                    off_protocol_work: None,
                },
                _ => LifecycleSignal::ToolStarted {
                    id,
                    is_background_task: tc
                        .raw_input
                        .as_ref()
                        .and_then(|v| v.get("run_in_background"))
                        .and_then(|v| v.as_bool())
                        .unwrap_or(false),
                },
            })
        }
        SessionUpdate::ToolCallUpdate(update) => {
            let id = update.tool_call_id.0.to_string();
            Some(match update.fields.status {
                // Failed content can echo a marker, so only completions count.
                Some(ToolCallStatus::Completed) => LifecycleSignal::ToolCompleted {
                    id,
                    succeeded: true,
                    off_protocol_work: detect_off_protocol_work_completed(
                        update.fields.content.as_deref().unwrap_or_default(),
                    ),
                },
                Some(ToolCallStatus::Failed) => LifecycleSignal::ToolCompleted {
                    id,
                    succeeded: false,
                    off_protocol_work: None,
                },
                // `InProgress` never carries `raw_input`; the watchdog ORs
                // the flag with the original `ToolCall`'s.
                Some(ToolCallStatus::InProgress) => LifecycleSignal::ToolStarted {
                    id,
                    is_background_task: false,
                },
                _ => LifecycleSignal::Progress,
            })
        }
        _ => None,
    }
}

/// Work the agent keeps doing after its visible tool call completes.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub(crate) enum OffProtocolWorkKind {
    /// SDK `Agent` tool with `isAsync: true`.
    AsyncAgent,
    /// SDK `Bash` with `run_in_background: true`.
    BackgroundCommand,
    /// SDK `ScheduleWakeup`; survives `TerminalUsage` because a wake outlasts
    /// the turn's accounting frame.
    ScheduledWakeup,
    /// `/compact`; bounded by the turn and dropped on `TerminalUsage`.
    Compaction,
}

/// Ensures exactly one path publishes each turn's terminal event. Epochs allow
/// a later turn to be claimed without letting an older path clear its state.
pub(crate) struct TerminalClaim {
    state: std::sync::Mutex<TerminalState>,
}

struct TerminalState {
    epoch: u64,
    claimed: bool,
    failed: bool,
}

impl TerminalClaim {
    pub(crate) fn new() -> Self {
        Self {
            state: std::sync::Mutex::new(TerminalState {
                epoch: 1,
                claimed: false,
                failed: false,
            }),
        }
    }

    pub(super) fn begin_turn(&self) {
        let mut state = self.state.lock().expect("terminal claim mutex poisoned");
        state.epoch += 1;
        state.claimed = false;
        state.failed = false;
    }

    /// Ambiguous output cannot mint another main terminal for a failed operation.
    pub(super) fn begin_unowned_turn(&self) -> bool {
        let mut state = self.state.lock().expect("terminal claim mutex poisoned");
        if state.failed {
            return false;
        }
        state.epoch += 1;
        state.claimed = false;
        true
    }

    pub(super) fn begin_remote_after_failure(&self) -> bool {
        let mut state = self.state.lock().expect("terminal claim mutex poisoned");
        if !state.failed {
            return false;
        }
        state.epoch += 1;
        state.claimed = false;
        state.failed = false;
        true
    }

    pub(super) fn clear_failed_outcome(&self) {
        self.state
            .lock()
            .expect("terminal claim mutex poisoned")
            .failed = false;
    }

    pub(super) fn failed(&self) -> bool {
        self.state
            .lock()
            .expect("terminal claim mutex poisoned")
            .failed
    }

    /// `false` when another path already published this turn's terminal.
    pub(super) fn claim(&self) -> bool {
        self.claim_outcome(false)
    }

    pub(super) fn claim_failed(&self) -> bool {
        self.claim_outcome(true)
    }

    fn claim_outcome(&self, failed: bool) -> bool {
        let mut state = self.state.lock().expect("terminal claim mutex poisoned");
        if state.claimed {
            return false;
        }
        state.claimed = true;
        state.failed = failed;
        true
    }

    pub(super) fn claimed(&self) -> bool {
        self.state
            .lock()
            .expect("terminal claim mutex poisoned")
            .claimed
    }

    pub(super) fn current_turn(&self) -> u64 {
        self.state
            .lock()
            .expect("terminal claim mutex poisoned")
            .epoch
    }

    /// Closures only enqueue reserved events; neither closure may await or reenter this claim.
    pub(super) fn claim_and_publish(
        &self,
        epoch: u64,
        eligible: impl FnOnce() -> bool,
        publish: impl FnOnce(),
    ) -> bool {
        let mut state = self.state.lock().expect("terminal claim mutex poisoned");
        if state.epoch != epoch || state.claimed || !eligible() {
            return false;
        }
        state.claimed = true;
        publish();
        true
    }
}

/// A signal tagged with the prompt epoch current when its notification
/// arrived, so the prompt loop can discard signals from an earlier prompt.
#[derive(Debug, Clone)]
pub(crate) struct LifecycleEnvelope {
    pub epoch: u64,
    pub signal: LifecycleSignal,
}

/// Forward signals only while their prompt-loop consumer is active. Between
/// prompts nothing drains the channel, so an awaited send would block every
/// later notification.
pub(super) async fn forward_lifecycle_signals(
    prompt_active: bool,
    tx: &mpsc::Sender<LifecycleEnvelope>,
    epoch: u64,
    lifecycle: Option<LifecycleSignal>,
    wakeup: Optio
```

### Core Architecture Module: `src/acp/runner_lifecycle.rs`
```
//! Per-session ownership of a structured-view runner.

use crate::time::Timestamp;
use std::collections::HashMap;
use std::sync::{Arc, Mutex};
use std::time::{Duration, Instant};
use tokio_util::sync::CancellationToken;

/// Registry generation and kernel birth identity of one runner.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct RunnerIdentity {
    pub pid: u32,
    pub generation: u64,
    pub birth_fingerprint: Option<crate::process::ProcessBirthFingerprint>,
}

impl RunnerIdentity {
    pub fn unattested(pid: u32, generation: u64) -> Self {
        Self {
            pid,
            generation,
            birth_fingerprint: None,
        }
    }

    pub fn from_record(record: &crate::process::worker_registry::WorkerRecord) -> Self {
        Self {
            pid: record.pid,
            generation: record.generation,
            birth_fingerprint: record
                .runner_identity
                .as_ref()
                .map(crate::process::process_birth_fingerprint),
        }
    }

    pub fn owns_record(&self, record: &crate::process::worker_registry::WorkerRecord) -> bool {
        self.pid == record.pid
            && self.generation == record.generation
            && self.birth_fingerprint
                == record
                    .runner_identity
                    .as_ref()
                    .map(crate::process::process_birth_fingerprint)
    }
    pub fn disowns_record(&self, record: &crate::process::worker_registry::WorkerRecord) -> bool {
        !self.matches_record(record.pid, record.generation)
            || self
                .birth_fingerprint
                .zip(
                    record
                        .runner_identity
                        .as_ref()
                        .map(crate::process::process_birth_fingerprint),
                )
                .is_some_and(|(expected, current)| expected != current)
    }

    /// Legacy zero generations do not establish destructive authority.
    pub fn matches_record(&self, pid: u32, generation: u64) -> bool {
        self.pid == pid
            && (self.generation == 0 || generation == 0 || self.generation == generation)
    }
}

/// Frozen authority for native processes outside the runner's process group.
#[derive(Debug, Clone, Default, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
#[serde(tag = "state", rename_all = "snake_case")]
pub enum PrimeOwnership {
    #[default]
    Unresolved,
    NotPrime,
    Owned {
        runtime: Box<crate::process::prime::PrimeRuntime>,
    },
}

impl PrimeOwnership {
    pub(crate) fn from_record(record: &crate::process::worker_registry::WorkerRecord) -> Self {
        match &record.prime_runtime {
            Some(runtime) => Self::Owned {
                runtime: Box::new(runtime.clone()),
            },
            None if record.agent_key != "prime-agent" => Self::NotPrime,
            None => Self::Unresolved,
        }
    }

    pub(crate) fn ensure_stopped(&self) -> anyhow::Result<()> {
        match self {
            Self::NotPrime => Ok(()),
            Self::Owned { runtime } => runtime.verify_stopped(),
            Self::Unresolved => anyhow::bail!("Native runner ownership is unresolved"),
        }
    }

    pub(crate) fn retire(&self) -> anyhow::Result<()> {
        match self {
            Self::NotPrime => Ok(()),
            Self::Owned { runtime } => runtime.cleanup(),
            Self::Unresolved => anyhow::bail!("Native runner ownership is unresolved"),
        }
    }
}

/// Which code path is bringing a worker up.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ResumeKind {
    Attach,
    /// A spawn for a session with a stored ACP session id.
    Spawn,
    /// A spawn for a session that has no stored ACP session id yet.
    SpawnFirst,
}

impl ResumeKind {
    /// The spawn kind for a session: a first start until it has a stored ACP session id.
    pub fn spawn(has_stored_acp_session_id: bool) -> Self {
        if has_stored_acp_session_id {
            Self::Spawn
        } else {
            Self::SpawnFirst
        }
    }
}

/// When the current start was admitted, and whether it is a session's first.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct WorkerStart {
    pub first_start: bool,
    pub started_at: Timestamp,
}

fn report_exit(
    status: std::io::Result<std::process::ExitStatus>,
    exited: &tokio::sync::watch::Sender<Option<String>>,
) {
    let _ = exited.send(Some(match status {
        Ok(status) => status.to_string(),
        Err(error) => format!("wait failed: {error}"),
    }));
}

/// Authority token for one epoch of one session.
#[derive(Debug, Clone)]
pub struct Lease {
    session_id: String,
    epoch: u64,
    construction: Arc<Construction>,
}

#[derive(Debug, Clone)]
pub(crate) struct StopCompletion {
    pub(crate) reason: Option<String>,
    pub(crate) initiator: Option<String>,
    pub(crate) done: bool,
    pub(crate) terminal: StopTerminal,
}

/// Who publishes a stop's closing `Stopped`.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum StopTerminal {
    Publish,
    /// A restart carries the pending prompts to its replacement worker, which
    /// ends the turn. A later real stop takes this over.
    Handoff,
    /// Already published by whoever dropped the carried prompts.
    Published,
}

struct Construction {
    id: uuid::Uuid,
    cancellation: CancellationToken,
    retirement_authorized: std::sync::atomic::AtomicBool,
    runner: Mutex<Option<RunnerIdentity>>,
    scopes: Mutex<Vec<crate::process::worker_registry::ScopeOwnership>>,
    admission: Mutex<Option<crate::acp::supervisor::LaunchAdmission>>,
    prime: Mutex<PrimeOwnership>,
    cancelled_before_birth: std::sync::atomic::AtomicBool,
    adapter_route: Mutex<Option<Arc<AdapterRetirementRoute>>>,
    adapter_delete_handled: std::sync::atomic::AtomicBool,
    stop_completion: Mutex<Option<StopCompletion>>,
    /// Prompts a restart hands to this launch's session.
    carried_prompts: Mutex<Option<crate::acp::acp_client::CarriedPrompts>>,
    retirement: crate::acp::supervisor::RetirementResources,
    previous_runner: Mutex<Option<RunnerIdentity>>,
    retire_previous: std::sync::atomic::AtomicBool,
    spawn_attestor:
        Mutex<Option<tokio::sync::mpsc::UnboundedSender<tokio::sync::oneshot::Sender<bool>>>>,
    /// Wall-clock ms of admission, refreshed on install so a slow start
    /// does not read as idle; atomic only so tests can backdate it.
    idle_baseline_ms: std::sync::atomic::AtomicI64,
    /// Prompts admitted to this epoch; an idle stop observed before one is void.
    admissions: std::sync::atomic::AtomicU64,
    /// Admitted prompts whose publication has not settled yet.
    unsettled_admissions: std::sync::atomic::AtomicU64,
    /// A rate limit rejecting this launch belongs to its caller, which reads it from the error.
    defers_rate_limit_rejection: std::sync::atomic::AtomicBool,
}

impl Default for Construction {
    fn default() -> Self {
        Self {
            id: uuid::Uuid::new_v4(),
            cancellation: CancellationToken::new(),
            retirement_authorized: std::sync::atomic::AtomicBool::new(true),
            runner: Mutex::default(),
            scopes: Mutex::default(),
            admission: Mutex::default(),
            prime: Mutex::default(),
            cancelled_before_birth: std::sync::atomic::AtomicBool::new(false),
            adapter_route: Mutex::default(),
            adapter_delete_handled: std::sync::atomic::AtomicBool::new(false),
            stop_completion: Mutex::default(),
            carried_prompts: Mutex::default(),
            retirement: crate::acp::supervisor::RetirementResources::default(),
            previous_runner: Mutex::default(),
            retire_previous: std::sync::atomic::AtomicBool::new(false),
            spawn_attestor: Mutex::default(),
            idle_baseline_ms: std::sync::atomic::AtomicI64::new(
                crate::time::Timestamp::now().as_millis(),
            ),
            admissions: std::sync::atomic::AtomicU64::new(0),
            unsettled_admissions: std::sync::atomic::AtomicU64::new(0),
            defers_rate_limit_rejection: std::sync::atomic::AtomicBool::new(false),
        }
    }
}

impl std::fmt::Debug for Construction {
    fn fmt(&self, fmt: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        fmt.debug_struct("Construction").finish_non_exhaustive()
    }
}

impl PartialEq for Lease {
    fn eq(&self, other: &Self) -> bool {
        self.session_id == other.session_id
            && self.epoch == other.epoch
            && self.producer_id() == other.producer_id()
    }
}

impl Eq for Lease {}
pub(crate) struct AdapterRetirementRoute {
    pub(crate) client: Arc<crate::acp::acp_client::AcpClient>,
    pub(crate) identity: RunnerIdentity,
    pub(crate) acp_id: String,
    pub(crate) adapter: String,
    pub(crate) gate: tokio::sync::Mutex<()>,
    pub(crate) retired: std::sync::atomic::AtomicBool,
}

/// Holds an admission unsettled until its prompt's publication ends.
pub struct AdmissionGuard(Arc<Construction>);

impl Drop for AdmissionGuard {
    fn drop(&mut self) {
        self.0
            .unsettled_admissions
            .fetch_sub(1, std::sync::atomic::Ordering::AcqRel);
    }
}

impl Lease {
    /// When this epoch was admitted or last became running, in ms since the Unix epoch.
    pub fn idle_baseline_ms(&self) -> i64 {
        self.construction
            .idle_baseline_ms
            .load(std::sync::atomic::Ordering::Relaxed)
    }

    pub fn admissions(&self) -> u64 {
        self.construction
            .admissions
            .load(std::sync::atomic::Ordering::Acquire)
    }

    /// Whether an admitted prompt is still being published. Read after
    /// [`Self::admissions`]: an admission that count missed fails a stop
    /// observed with it, and one it saw is either settled or reported here.
    pub fn has_unsettled_admission(&self) -> bool {
      
```

### Core Architecture Module: `src/acp/state.rs`
```
//! `AcpState`: the structured view session state, folded from `Event`s by a single writer.

use crate::daemon::PromptAttachmentRef;
use crate::session::Status;
use crate::time::Timestamp;
use serde::{Deserialize, Serialize};
use thiserror::Error;

use super::approvals::{Approval, ApprovalDecision, Nonce};
use super::elicitations::{Elicitation, ElicitationAnswer, ElicitationOutcome};

#[derive(Debug, Clone, Default, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct AcpSessionId(pub String);

/// Which backend agent is running this session.
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
pub struct AgentName(pub String);

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct PlanStep {
    pub id: String,
    pub title: String,
    pub detail: Option<String>,
    pub status: PlanStepStatus,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub enum PlanStepStatus {
    Pending,
    InProgress,
    Done,
    Cancelled,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Plan {
    pub plan_id: String,
    pub version: u32,
    pub steps: Vec<PlanStep>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Todo {
    pub id: String,
    pub text: String,
    pub completed: bool,
}

/// Ends an `args_preview` that was cut at the ingest cap.
pub(crate) const ARGS_CUT_MARKER: &str = "\u{2026}[truncated]";

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct ToolCall {
    pub id: String,
    pub name: String,
    /// ACP `ToolKind`, lowercased.
    #[serde(default)]
    pub kind: String,
    /// Capped at 16 KB at ingest, control chars stripped.
    pub args_preview: String,
    /// The `prompt` argument in full, set only when `args_preview` was cut.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub prompt: Option<String>,
    pub started_at: Timestamp,
    /// The sub-agent `Task` call this call runs under, from `_meta.claudeCode.parentToolUseId`.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub parent_tool_call_id: Option<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub memory_recall: Option<MemoryRecall>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub tool_presentation: Option<ToolPresentation>,
    /// File diffs attached via ACP `ToolCallContent::Diff`.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub diffs: Vec<DiffPreview>,
}

/// Structured payload for a `memory_recall` tool call.
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq, Eq)]
pub struct MemoryRecall {
    pub mode: String,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub paths: Vec<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub synthesized_text: Option<String>,
}

/// A tool card header, from `_meta.aoe.tool_presentation` or the agent profile.
#[derive(Debug, Clone, Default, Serialize, Deserialize, PartialEq, Eq)]
pub struct ToolPresentation {
    /// An icon name; clients fall back to a default icon for one they do not know.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub icon: Option<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub label: Option<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub primary: Option<String>,
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub chips: Vec<String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub role: Option<crate::acp::aoe_meta::ToolRole>,
    /// Input arguments the card leaves out of its input block.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub omit_args: Vec<String>,
    /// Built by AoE rather than sent by the agent, so it never replaces the agent's own.
    #[serde(default, skip_serializing_if = "std::ops::Not::not")]
    pub synthesized: bool,
}

impl ToolPresentation {
    /// `incoming` over `prev`, except that a synthesized header never replaces an agent's own.
    pub fn merged(incoming: Option<&Self>, prev: Option<&Self>) -> Option<Self> {
        match (incoming, prev) {
            (Some(new), Some(old)) if new.synthesized && !old.synthesized => Some(old.clone()),
            (new, old) => new.or(old).cloned(),
        }
    }
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
pub struct DiffPreview {
    pub path: String,
    pub old_text: Option<String>,
    pub new_text: Option<String>,
    pub created_at: Timestamp,
}

/// One renderable block of a tool call's completion, bridged from ACP `ToolCallContent`.
/// Binary `data` fields carry base64.
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(tag = "kind", rename_all = "snake_case")]
pub enum ToolOutputBlock {
    Text {
        text: String,
    },
    Image {
        mime_type: String,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        data: Option<String>,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        uri: Option<String>,
    },
    Audio {
        mime_type: String,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        data: Option<String>,
    },
    ResourceLink {
        uri: String,
        name: String,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        mime_type: Option<String>,
    },
    Resource {
        uri: String,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        mime_type: Option<String>,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        text: Option<String>,
        #[serde(default, skip_serializing_if = "Option::is_none")]
        data: Option<String>,
    },
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ThinkingSignal {
    pub started_at: Timestamp,
}

pub use aoe_daemon_client::RateLimitInfo;
/// Maximum length of a standalone quota notice.
pub(super) const AGENT_TEXT_MAX_CHARS: usize = 200;

/// Recognize a provider quota notice without interpreting its reset time.
pub fn rate_limit_from_agent_text(text: &str) -> Option<RateLimitInfo> {
    let text = text.trim();
    if text.is_empty() || text.contains('\n') || text.chars().count() > AGENT_TEXT_MAX_CHARS {
        return None;
    }
    let lower = text.to_lowercase().replace('\u{2019}', "'");
    let clause = lower
        .split(['·', '∙', '|'])
        .next()
        .unwrap_or_default()
        .trim();
    const WINDOWS: [&str; 8] = [
        "5-hour",
        "five-hour",
        "session",
        "daily",
        "weekly",
        "monthly",
        "usage",
        "opus",
    ];
    let named_window = clause
        .strip_prefix("you've hit your")
        .and_then(|rest| rest.strip_suffix("limit"))
        .is_some_and(|name| name.split_whitespace().all(|word| WINDOWS.contains(&word)));
    let matched = named_window
        || matches!(
            clause,
            "usage limit reached" | "claude usage limit reached" | "claude ai usage limit reached"
        );
    matched.then(|| RateLimitInfo {
        status: text.to_string(),
        resets_at: None,
        kind: "rate_limit".into(),
    })
}

/// A live advisory the agent pushed outside the turn flow (approaching a rate
/// limit, a model fallback), per the ACP session-notices extension. Each
/// surface derives its own tone from the raw `severity` string.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct SessionNotice {
    /// Minted from the event seq, so a client keys its local dismissal on it.
    pub id: String,
    pub severity: String,
    pub title: String,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub description: Option<String>,
}

/// Key of the notice a `neutral_boot` fallback posts; it lasts as long as the degraded session.
pub const PROXY_DEGRADED_NOTICE_KEY: &str = "proxy-degraded";

/// Key of the notice that reports installing aoe's pinned adapter at a Session start.
pub const ADAPTER_SETUP_NOTICE_KEY: &str = "adapter-setup";

/// A keyed notice keeps one id across updates; others are minted from the seq.
pub fn notice_id(key: Option<&str>, seq: u64) -> String {
    match key {
        Some(key) => format!("notice-{key}"),
        None => format!("notice-{seq}"),
    }
}

/// Snapshot of the most recent ACP agent handoff.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AgentSwitchInfo {
    pub from: String,
    pub to: String,
    pub reason: String,
    pub switched_at: Timestamp,
}

/// The agent's last-reported context-window usage and cumulative cost.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct SessionUsage {
    pub used: u64,
    pub size: u64,
    #[serde(default)]
    pub cost: Option<UsageCost>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct UsageCost {
    pub amount: f64,
    /// ISO 4217 code.
    pub currency: String,
}

#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Serialize, Deserialize)]
pub enum SessionMode {
    #[default]
    Default,
    Plan,
    AcceptEdits,
    BypassPermissions,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ModeInfo {
    pub id: String,
    pub name: String,
    #[serde(default)]
    pub description: Option<String>,
}

/// Title of the tool call the adapter opens for `/compact`; newer adapters emit
/// it instead of the `Compacting...` text chunk.
const COMPACT_TOOL_NAME: &str = "Compact conversation";

/// Agent-to-client notification carrying the agent's own auth identity.
pub const AUTH_STATUS_UPDATE_METHOD: &str = "_auth/status_update";

/// Which auth identity the agent process resolved for itself. An interim
/// `_meta` extension, so an unrecognised kind still renders from `label`
/// rather than dropping the whole report.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum AuthStatusKind {
    Account,
    ApiKey,
    Gateway,
    External,
    /// The agent knows it is logge
```

### Core Architecture Module: `src/cli/hooks.rs`
```
//! `aoe hooks` subcommands: record your approval for AoE to write agent hooks
//! into each agent's own config, and show what that approval covers.
//!
//! The approval is the same install-wide flag the TUI dialog writes.
//! `--trust-hooks` is a different surface: per-repository trust for hooks the
//! repo declares itself.

use anyhow::Result;
use clap::Subcommand;

use crate::session::{
    host_hook_agent, host_hook_declared_agent, host_hook_disclosure, update_app_state, Config,
    HostHookDisclosure,
};

#[derive(Subcommand)]
pub enum HooksCommands {
    /// Show whether AoE may write agent hooks, and what they resolve for a profile
    Status,
    /// Let AoE write agent hooks for every agent, on every profile
    Approve,
}

#[tracing::instrument(target = "cli.hooks", skip_all, fields(profile = %profile))]
pub fn run(profile: &str, command: HooksCommands) -> Result<()> {
    match command {
        HooksCommands::Status => print_status(profile),
        HooksCommands::Approve => approve(profile),
    }
}

/// A corrupt `state.toml` is an error here rather than a silent "not approved",
/// which would point the user at an approve that cannot succeed either.
fn approved() -> Result<bool> {
    Ok(Config::load()?.app_state.has_acknowledged_agent_hooks)
}

fn print_status(profile: &str) -> Result<()> {
    if approved()? {
        println!("Agent hooks: approved for this installation");
    } else {
        println!("Agent hooks: not approved");
        println!("  Run `aoe hooks approve`, answer the `aoe serve` prompt, or click Allow");
        println!("  in the TUI or web dashboard when a launch asks.");
    }
    print_disclosure(profile);
    Ok(())
}

fn approve(profile: &str) -> Result<()> {
    // Always disclose, even on a repeat run, so the output can be used to
    // review what the standing approval covers for another profile.
    print_disclosure(profile);
    if approved()? {
        println!();
        println!("Agent hooks already approved for this installation");
        return Ok(());
    }
    update_app_state(|state| {
        state.has_acknowledged_agent_hooks = true;
    })?;
    println!();
    println!("✓ Agent hooks approved for this installation");
    Ok(())
}

/// Built-in, custom and plugin-declared agents, once each.
fn tool_names<'a>(
    config: &'a crate::session::config::Config,
    declared_tools: &'a [String],
) -> Vec<&'a str> {
    let mut names = crate::agents::agent_names();
    names.extend(config.session.custom_agents.keys().map(String::as_str));
    names.extend(declared_tools.iter().map(String::as_str));
    names.sort_unstable();
    names.dedup();
    names
}

/// Whether any agent this profile can launch would get hooks written.
fn installs_hooks(profile: &str) -> bool {
    let profile = crate::session::config::effective_profile(profile);
    let config = crate::session::config::profile_config::resolve_config_or_warn(&profile);
    let declared_tools =
        crate::plugin::agent_integration::hook_declaring_tools(&crate::plugin::registry());
    collect_disclosures(&config, tool_names(&config, &declared_tools))
        .0
        .iter()
        .any(|(_, disclosure)| !disclosure.settings_paths.is_empty())
}

/// How long the `aoe serve` question waits before starting without an answer.
const PROMPT_TIMEOUT: std::time::Duration = std::time::Duration::from_secs(30);

/// Asks once in an interactive `aoe serve`, so a dashboard launch never stops on
/// unapproved hooks, and returns whether the user accepted. Enter accepts; end of input
/// or no answer within 30 seconds declines, and the web can still approve later.
/// It asks only when stdin is a terminal this process holds the foreground of, where a
/// read can't stop it with SIGTTIN, and the question goes to stderr, which must be a
/// terminal too, so `> log` can't hide it. An unreadable config skips the question rather
/// than stopping `aoe serve`. The caller records an approval after startup migrations,
/// which may still have to move legacy app state.
pub fn offer_approval(profile: &str) -> Result<bool> {
    use std::io::{IsTerminal, Write};
    if !std::io::stdin().is_terminal()
        || !std::io::stderr().is_terminal()
        || !crate::process::stdin_terminal_is_foreground()
        || approved().unwrap_or(true)
        || !installs_hooks(profile)
    {
        return Ok(false);
    }
    eprint!(
        "Let aoe add agent hooks to your agents' settings so it can tell when a session \
         needs you? (`aoe hooks status` lists the files) [Y/n] "
    );
    std::io::stderr().flush()?;
    let answer = await_answer(
        crate::process::stdin_readable_within,
        crate::process::read_stdin_chunk,
        PROMPT_TIMEOUT,
    )?;
    match answer {
        Answer::EndOfInput => eprintln!(),
        Answer::TimedOut => {
            eprintln!();
            eprintln!(
                "No answer after {} seconds, so aoe starts without agent hooks for now. \
                 Run `aoe hooks approve` to allow them.",
                PROMPT_TIMEOUT.as_secs()
            );
        }
        Answer::Accepted | Answer::Declined => {}
    }
    Ok(answer == Answer::Accepted)
}

#[derive(Debug, PartialEq, Eq)]
enum Answer {
    Accepted,
    Declined,
    EndOfInput,
    TimedOut,
}

/// Reads the answer one chunk at a time, each only once `readable` reports input, and all
/// within one `timeout`. A line the terminal hands over unfinished (a character, then
/// Ctrl-D) can't hold `aoe serve` past the timeout, and no read is left pending to take
/// keystrokes meant for whatever runs there next.
fn await_answer(
    mut readable: impl FnMut(std::time::Duration) -> std::io::Result<bool>,
    mut read_chunk: impl FnMut() -> std::io::Result<Vec<u8>>,
    timeout: std::time::Duration,
) -> Result<Answer> {
    let deadline = std::time::Instant::now() + timeout;
    let mut line = Vec::new();
    loop {
        let left = deadline.saturating_duration_since(std::time::Instant::now());
        if !readable(left)? {
            return Ok(Answer::TimedOut);
        }
        let chunk = read_chunk()?;
        if chunk.is_empty() && line.is_empty() {
            return Ok(Answer::EndOfInput);
        }
        line.extend_from_slice(&chunk);
        if chunk.is_empty() || line.contains(&b'\n') {
            break;
        }
    }
    let line = String::from_utf8_lossy(&line);
    let line = line.lines().next().unwrap_or_default();
    Ok(
        if matches!(line.trim().to_ascii_lowercase().as_str(), "" | "y" | "yes") {
            Answer::Accepted
        } else {
            Answer::Declined
        },
    )
}

/// The disclosure of every tool that installs hooks or declares a trust file, and
/// the tools that resolved to no agent. A configured tool that resolves to no agent
/// is kept by name: the user cannot otherwise tell "no extra agent" from "an agent I
/// could not name".
fn collect_disclosures<'a>(
    config: &crate::session::config::Config,
    tool_names: Vec<&'a str>,
) -> (Vec<(&'a str, HostHookDisclosure)>, Vec<&'a str>) {
    let agent_hooks = config.session.agent_hooks;
    let mut unresolved: Vec<&str> = Vec::new();
    let disclosures = tool_names
        .into_iter()
        .filter_map(|tool_name| {
            let command = config.session.launch_command_for(tool_name);
            let describe = |agent: &crate::agents::AgentDef| {
                let mut disclosure = host_hook_disclosure(tool_name, agent, config);
                if !crate::agents::hook_install_required(agent, agent_hooks) {
                    disclosure.settings_paths.clear();
                    disclosure.extra_settings_paths.clear();
                    disclosure.hook_commands.clear();
                }
                Some(disclosure)
            };
            let disclosure = match host_hook_declared_agent(tool_name, &command, &config.session) {
                Some(declared) => declared.with_definition(describe).flatten(),
                None => {
                    let Some(agent) = host_hook_agent(tool_name, &command, &config.session) else {
                        unresolved.push(tool_name);
                        return None;
                    };
                    describe(agent)
                }
            }?;
            (!disclosure.settings_paths.is_empty() || !disclosure.trust_paths.is_empty())
                .then_some((tool_name, disclosure))
        })
        .collect();
    (disclosures, unresolved)
}

/// Print the files and hook commands this profile resolves, for every tool it
/// installs hooks for. The printed caveat is the bound on that list.
fn print_disclosure(profile: &str) {
    let profile = crate::session::config::effective_profile(profile);
    let config = crate::session::config::profile_config::resolve_config_or_warn(&profile);
    let declared_tools =
        crate::plugin::agent_integration::hook_declaring_tools(&crate::plugin::registry());
    let (disclosures, unresolved) =
        collect_disclosures(&config, tool_names(&config, &declared_tools));

    let reports_status = disclosures
        .iter()
        .any(|(_, disclosure)| disclosure.reports_status);
    let hooks_installed = disclosures
        .iter()
        .any(|(_, disclosure)| !disclosure.settings_paths.is_empty());
    if !hooks_installed {
        println!("No agent under this profile installs hooks, so there is nothing to");
        println!("approve.");
    } else if reports_status {
        println!("AoE installs agent hooks into each agent's own config. Some hooks");
        println!("detect session status (running/waiting/idle); the identity hooks");
        println!("record the conversation id native resume needs.");
    } else {
        println!("No hook that detects session status survives this profile, so AoE");
        println!("installs only the identity hooks native resume needs.");
    }
    println!();
    println!("Profile: {profile}");
    println!();
    println!("Files AoE 
```

### Core Architecture Module: `src/cli/runtime_read/render.rs`
```
use std::borrow::Cow;
use std::collections::HashMap;
use std::fmt::Write as _;
use std::path::Path;

use aoe_daemon_client::runtime_read::{
    ProfileRead, ProjectRead, ProjectScope, SessionRead, SnapshotData, WireState, WireStatus,
};
use serde::Serialize;

use crate::cli::terminal_text;

use super::endpoint::{selected_profile_source, ProfileSource};
use super::validation::{component_healthy, freshness_observed, profile_component_healthy};
use super::{ReadFailure, ScopedCommand};
use crate::cli::group::GroupListArgs;
use crate::cli::list::{self, ListArgs, SessionJson, StateFilter, WorkspaceRepoJson, WorktreeJson};
use crate::cli::project::{ProjectListArgs, ScopeFilter};
use crate::cli::session::ShowArgs;
use crate::cli::status::{self, VERBOSE_GROUPS};

/// One rendered read: the text the command prints, and whether it printed the
/// human session table, which is the only place the update notice belongs.
#[derive(Debug)]
pub(crate) struct Projection {
    pub stdout: String,
    pub session_table: bool,
    pub stderr: Option<String>,
    pub exit: i32,
}

impl Projection {
    fn text(stdout: String) -> Self {
        Self {
            stdout,
            session_table: false,
            stderr: None,
            exit: 0,
        }
    }
}

pub(crate) fn evaluate(
    command: &ScopedCommand<'_>,
    snapshot: &SnapshotData,
    source: &super::endpoint::ReadRequestSource,
    local_home: Option<&Path>,
) -> Result<Projection, ReadFailure> {
    match command {
        ScopedCommand::List(args) => render_list(args, snapshot, source, local_home.is_some()),
        ScopedCommand::Status(args) => render_status(args, snapshot, source, local_home),
        ScopedCommand::Show(args) => render_show(args, snapshot, source),
        ScopedCommand::ListTrash => render_trash(snapshot, source).map(Projection::text),
        ScopedCommand::GroupList(args) => {
            render_groups(args, snapshot, source).map(Projection::text)
        }
        ScopedCommand::Profile => render_profiles(snapshot).map(Projection::text),
        ScopedCommand::ProjectList(args) => {
            render_projects(args, snapshot, source).map(Projection::text)
        }
    }
}

fn selected_profile<'a>(
    snapshot: &'a SnapshotData,
    source: &'a super::endpoint::ReadRequestSource,
) -> Result<(&'a str, &'a ProfileRead), ReadFailure> {
    let selected = match selected_profile_source(source) {
        ProfileSource::Explicit(value) => value,
        ProfileSource::Environment(value) => value.to_str().ok_or_else(|| {
            // Match clap's invalid-environment-profile exit status.
            ReadFailure::exit(2, "error: AGENT_OF_EMPIRES_PROFILE must be valid UTF-8\n")
        })?,
        ProfileSource::Default => match snapshot.default_profile.as_deref() {
            Some(value) => value,
            // A resolved but absent default is a user-state refusal.
            None => match &snapshot.resolved_default_profile {
                Some(name) => {
                    crate::session::validate_profile_name(name).map_err(|error| {
                        ReadFailure::exit(
                            1,
                            format!("Error: {}\n", terminal_text(&error.to_string())),
                        )
                    })?;
                    return Err(profile_absent("default_missing", name));
                }
                // Nothing was resolved, because resolving would have created
                // the profile this read has to stay out of.
                None => return Err(ReadFailure::post("default_missing")),
            },
        },
    };
    crate::session::validate_profile_name(selected).map_err(|error| {
        ReadFailure::exit(1, format!("Error: {}\n", terminal_text(&error.to_string())))
    })?;
    snapshot
        .profiles
        .iter()
        .find(|profile| {
            profile.name == selected || profile.aliases.iter().any(|alias| alias == selected)
        })
        .map(|profile| (selected, profile))
        .ok_or_else(|| profile_absent("profile_missing", selected))
}

/// Preserve the local CLI's profile-creation guidance and exit status.
fn profile_absent(code: &'static str, name: &str) -> ReadFailure {
    let name = terminal_text(name);
    ReadFailure::refuse(
        code,
        1,
        format!(
            "Error: Profile '{name}' does not exist. Create it with: aoe profile create {name}\n"
        ),
    )
}

/// Preserve the local resolver's sorted ambiguity candidates.
fn ambiguous_prefix(identifier: &str, candidates: &[&SessionRead]) -> ReadFailure {
    let mut lines: Vec<String> = candidates
        .iter()
        .map(|session| format!("  {} ({})", session.id, terminal_text(&session.title)))
        .collect();
    lines.sort();
    ReadFailure::refuse(
        "session_ambiguous",
        1,
        format!(
            "Error: Ambiguous session identifier {identifier:?} matches {} sessions:\n{}\n\
             Use a longer prefix or the full ID.\n",
            candidates.len(),
            lines.join("\n")
        ),
    )
}

fn render_list(
    args: &ListArgs,
    snapshot: &SnapshotData,
    source: &super::endpoint::ReadRequestSource,
    local_peer: bool,
) -> Result<Projection, ReadFailure> {
    let state = args.state;
    if args.all {
        if !component_healthy(&snapshot.health.global_enumeration) {
            return Err(unreadable("The profile registry"));
        }
        // Local empty-inventory output precedes JSON formatting.
        if !snapshot.profiles.iter().any(|profile| profile.listed) {
            return Ok(Projection::text("No profiles found.\n".into()));
        }
        let mut stderr = String::new();
        if args.json {
            let systemd_active = local_peer && list::systemd_scopes_active();
            let mut rows = Vec::new();
            for profile in snapshot.profiles.iter().filter(|profile| profile.listed) {
                if !profile_sessions_healthy(profile) {
                    let _ = writeln!(
                        stderr,
                        "warning: profile '{}': unavailable for this listing",
                        terminal_text(&profile.name)
                    );
                    continue;
                }
                for session in sessions_for_profile(snapshot, &profile.name)
                    .filter(|session| matches_state(session.state, state))
                {
                    rows.push(session_json(session, &profile.name, systemd_active)?);
                }
            }
            let incomplete = !stderr.is_empty();
            if incomplete {
                stderr.push_str("Error: the listing is incomplete\n");
            }
            return Ok(Projection {
                stdout: json_lines(&rows)?,
                session_table: false,
                stderr: incomplete.then_some(stderr),
                exit: i32::from(incomplete),
            });
        }
        let show_state = state == StateFilter::All;
        let mut output = String::new();
        let mut total = 0usize;
        for profile in snapshot.profiles.iter().filter(|profile| profile.listed) {
            if !profile_sessions_healthy(profile) {
                let _ = writeln!(
                    stderr,
                    "warning: profile '{}': unavailable for this listing",
                    terminal_text(&profile.name)
                );
                continue;
            }
            let sessions: Vec<&SessionRead> = sessions_for_profile(snapshot, &profile.name)
                .filter(|session| matches_state(session.state, state))
                .collect();
            // Empty profiles have no banner.
            if sessions.is_empty() {
                continue;
            }
            output.push_str(&format!(
                "\n═══ Profile: {} ═══\n\n",
                terminal_text(&profile.name)
            ));
            output.push_str(&list::table_header(show_state));
            for (session, depth) in tree_order(&sessions) {
                output.push_str(&list::table_row(
                    &list::table_title(&terminal_text(&session.title), depth),
                    &terminal_text(&session.group_path),
                    &terminal_text(&session.project_path),
                    show_state.then(|| session.state.as_str()),
                    &session.id,
                ));
            }
            output.push_str(&format!("({} sessions)\n", sessions.len()));
            total += sessions.len();
        }
        output.push_str(&format!(
            "\n═══════════════════════════════════════\nTotal: {total} sessions across {} profiles\n",
            snapshot.profiles.iter().filter(|profile| profile.listed).count()
        ));
        return Ok(Projection {
            stdout: output,
            session_table: false,
            stderr: (!stderr.is_empty()).then_some(stderr),
            exit: 0,
        });
    }

    let (profile_name, profile) = selected_profile(snapshot, source)?;
    let sessions: Vec<&SessionRead> = sessions_for_profile(snapshot, &profile.name)
        .filter(|session| matches_state(session.state, state))
        .collect();
    require_selected_profile_health(snapshot, profile, profile_name)?;

    if args.json {
        let systemd_active = local_peer && list::systemd_scopes_active();
        let rows: Vec<SessionJson> = sessions
            .iter()
            .map(|session| session_json(session, profile_name, systemd_active))
            .collect::<Result<_, _>>()?;
        return json_lines(&rows).map(Projection::text);
    }
    if sessions.is_empty() {
        let profile_name = terminal_text(profile_name);
        return Ok(Projection::text(format!(
            "No sessions found in profile '{profile_name}'.\n"
        )));
    }
    let show_state = state == StateFilter::All;
    let mut output = format!("Profile: {}\n\n", terminal_text(profile_name));
    output.push_str(&list::table_header(show_state));
    for (sessi
```

### Core Architecture Module: `src/core.rs`
```
//! Everything the `server`, `tui` and `cli` modules of the root crate build on.
//!
//! The manifest is `aoe-core/Cargo.toml`; nothing here may use the root crate.

#![deny(rustdoc::private_intra_doc_links)]
#![deny(rustdoc::broken_intra_doc_links)]

pub mod acp;
pub mod agents;
pub mod build_info;
pub mod containers;
pub mod daemon;
pub mod events;
pub mod file_watch;
pub mod git;
pub mod github;
pub mod hooks;
pub mod json_probe;
pub mod logging;
pub mod mcp_oauth;
pub mod migrations;
pub mod plugin;
pub mod process;
pub mod runtime_work;
pub mod session;
pub mod sound;
pub mod status_hooks;
pub mod task_util;
pub mod telemetry;
pub mod terminal;
/// Machine-state dump a test prints when it panics.
#[cfg(any(test, debug_assertions))]
pub mod test_diag;
/// Shared exclusion for the participating server/session environment guards.
#[cfg(any(test, debug_assertions))]
pub mod test_env_lock;
#[doc(hidden)]
pub mod test_mode;
#[doc(hidden)]
pub mod test_require;
pub mod theme;
pub use aoe_daemon_client::time;
pub mod tips;
pub mod tmux;
pub mod update;
pub mod util;
pub mod yaml;

```

### Core Architecture Module: `src/daemon/lifecycle.rs`
```
use std::fs::File;
use std::os::fd::AsFd;
use std::os::unix::fs::{MetadataExt, OpenOptionsExt};
use std::time::{Duration, Instant};

use anyhow::{Context, Result};
use fs2::FileExt;

pub struct Transaction(File);

#[derive(Debug, thiserror::Error)]
#[error("Daemon lifecycle is busy; retry after the current transition finishes")]
pub struct TransactionBusy;

pub struct Lifetime {
    _file: File,
}

fn lock_path(name: &str) -> Result<std::path::PathBuf> {
    let socket = super::host_transport::local_socket_path()?;
    let parent = socket.parent().context("Daemon socket has no directory")?;
    super::host_transport::prepare_runtime_directory(parent)?;
    Ok(parent.join(name))
}

fn open_lock(name: &str) -> Result<File> {
    let file = std::fs::OpenOptions::new()
        .read(true)
        .write(true)
        .create(true)
        .truncate(false)
        .mode(0o600)
        .custom_flags(nix::libc::O_NOFOLLOW)
        .open(lock_path(name)?)?;
    let meta = file.metadata()?;
    anyhow::ensure!(
        meta.is_file()
            && meta.uid() == nix::unistd::geteuid().as_raw()
            && meta.mode() & 0o777 == 0o600
            && meta.nlink() == 1,
        "Unsafe daemon lock file"
    );
    Ok(file)
}

impl Transaction {
    /// Daemon mutations must not wait here: the transition may be waiting for
    /// that same daemon to exit.
    pub fn try_acquire() -> Result<Self> {
        let file = open_lock("transaction.lock")?;
        match file.try_lock_exclusive() {
            Ok(()) => Ok(Self(file)),
            Err(error) if error.kind() == std::io::ErrorKind::WouldBlock => {
                Err(TransactionBusy.into())
            }
            Err(error) => Err(error.into()),
        }
    }

    /// Bound synchronous TUI actions so lifecycle transitions cannot freeze the UI.
    pub(crate) fn acquire_blocking_for(wait: Duration) -> Result<Self> {
        let file = open_lock("transaction.lock")?;
        let deadline = Instant::now() + wait;
        loop {
            match file.try_lock_exclusive() {
                Ok(()) => return Ok(Self(file)),
                Err(error) if error.kind() == std::io::ErrorKind::WouldBlock => {
                    anyhow::ensure!(
                        Instant::now() < deadline,
                        "the aoe serve daemon is starting, restarting or stopping and holds the \
                         daemon lifecycle lock; retry this command in a moment"
                    );
                    std::thread::sleep(Duration::from_millis(25));
                }
                Err(error) => return Err(error.into()),
            }
        }
    }

    pub async fn acquire() -> Result<Self> {
        let file = open_lock("transaction.lock")?;
        let deadline = Instant::now() + Duration::from_secs(60);
        loop {
            match file.try_lock_exclusive() {
                Ok(()) => return Ok(Self(file)),
                Err(error) if error.kind() == std::io::ErrorKind::WouldBlock => {
                    anyhow::ensure!(
                        Instant::now() < deadline,
                        "Daemon lifecycle transaction timed out"
                    );
                    tokio::time::sleep(Duration::from_millis(25)).await;
                }
                Err(error) => return Err(error.into()),
            }
        }
    }

    pub fn receive() -> Result<Self> {
        let file = File::from(std::io::stdin().as_fd().try_clone_to_owned()?);
        let expected = open_lock("transaction.lock")?.metadata()?;
        let received = file.metadata()?;
        anyhow::ensure!(
            received.dev() == expected.dev() && received.ino() == expected.ino(),
            "Missing daemon transaction handoff"
        );
        file.try_lock_exclusive()
            .context("Invalid daemon transaction handoff")?;
        crate::process::detach_daemon_stdin()?;
        Ok(Self(file))
    }

    pub fn handoff(&self) -> Result<std::process::Stdio> {
        Ok(self.0.try_clone()?.into())
    }

    pub fn lifetime(&self) -> Result<Lifetime> {
        self.try_lifetime()?
            .context("A daemon already owns this namespace")
    }

    pub fn try_lifetime(&self) -> Result<Option<Lifetime>> {
        let file = open_lock("lifetime.lock")?;
        match file.try_lock_exclusive() {
            Ok(()) => Ok(Some(Lifetime { _file: file })),
            Err(error) if error.kind() == std::io::ErrorKind::WouldBlock => Ok(None),
            Err(error) => Err(error.into()),
        }
    }
}

```

### Core Architecture Module: `src/hooks/codex.rs`
```
//! Codex hooks: `hooks.json` installs gated on `config.toml`, and the legacy
//! `config.toml` hook tables that migrations still rewrite.

use std::path::{Path, PathBuf};

use anyhow::{Context, Result};
use toml_edit::{DocumentMut, Item, TableLike};

use crate::agents::ResolvedHookEvent;

use super::command::{hook_command, is_aoe_hook_command};
use super::config_io::{
    log_installed, log_removed, log_unchanged, with_config_lock_policy, SymlinkPolicy,
};
use super::json_settings::install_hooks_without_owner_check;
use super::HookInstallTarget;

pub(super) const CODEX_HOOK_EVENT_NAMES: &[&str] = &[
    "SessionStart",
    "UserPromptSubmit",
    "PreToolUse",
    "PermissionRequest",
    "PostToolUse",
    "Stop",
    "PreCompact",
    "PostCompact",
];

/// The `config.toml` beside `hooks_path` that turns Codex's own hooks off, or
/// `None` when the feature is on or the file is absent. Read exactly the way
/// [`install_codex_json_hooks`] reads it, so the disclosure and the
/// installer cannot disagree about the same file. Silent, unlike the install
/// path: a query and a skip want different log lines.
pub(crate) fn codex_hooks_disabled_at(hooks_path: &Path) -> Option<PathBuf> {
    let config_path = hooks_path.with_file_name("config.toml");
    let config = read_codex_config(&config_path, SymlinkPolicy::Follow).ok()?;
    codex_hooks_feature_is_disabled(&config, &config_path).then_some(config_path)
}

/// Install Codex JSON hooks unless the adjacent `config.toml` disables them,
/// reporting whether AoE hooks are present afterwards.
///
/// Empty events remove AoE hooks regardless. A disabled `hooks` feature removes
/// them too rather than leaving the last install behind: Codex will not run
/// them, so anything AoE wrote is dead weight in the user's file. Both cases
/// report `false`, which is what tells the caller no identity publisher is
/// live. Sandbox config must be absent or safely readable without following
/// links; an unreadable config aborts.
pub(crate) fn install_codex_json_hooks(
    hooks_path: &Path,
    events: impl AsRef<[ResolvedHookEvent]>,
    target: HookInstallTarget,
) -> Result<bool> {
    let events = events.as_ref();
    if events.is_empty() {
        super::install_hooks(hooks_path, events, target)?;
        return Ok(false);
    }

    let config_path = hooks_path.with_file_name("config.toml");
    let config = match target {
        HookInstallTarget::Host => read_codex_config(&config_path, SymlinkPolicy::Follow)?,
        HookInstallTarget::Sandbox => match std::fs::symlink_metadata(&config_path) {
            Err(error) if error.kind() == std::io::ErrorKind::NotFound => DocumentMut::new(),
            Err(error) => return Err(error).context("Inspecting sandbox Codex config"),
            Ok(_) => {
                // `Never` maps unsafe entries to absence; that must not read as opted in.
                let content = SymlinkPolicy::Never.read(&config_path)?.with_context(|| {
                    format!(
                        "Cannot safely read sandbox Codex config {}",
                        config_path.display()
                    )
                })?;
                content
                    .parse::<DocumentMut>()
                    .with_context(|| format!("Failed to parse {}", config_path.display()))?
            }
        },
    };
    if codex_hooks_feature_is_disabled(&config, &config_path) {
        super::install_hooks(hooks_path, &[], target)?;
        return Ok(false);
    }
    // Codex stops running an approved hook whose text changes.
    install_hooks_without_owner_check(hooks_path, events, target)?;
    Ok(true)
}

/// Read `[hooks.state]` (Codex's hook trust records) under the config lock.
pub(crate) fn snapshot_codex_hooks_state(config_path: &Path) -> Result<Option<Item>> {
    if !config_path.exists() {
        return Ok(None);
    }
    with_codex_config_lock(config_path, SymlinkPolicy::Follow, || {
        let config = read_codex_config(config_path, SymlinkPolicy::Follow)?;
        Ok(config
            .get("hooks")
            .and_then(Item::as_table_like)
            .and_then(|hooks| hooks.get("state"))
            .cloned())
    })
}

/// Overwrite `[hooks.state]` with a snapshot taken by [`snapshot_codex_hooks_state`].
pub(crate) fn restore_codex_hooks_state(config_path: &Path, state: Item) -> Result<()> {
    with_codex_config_lock(config_path, SymlinkPolicy::Follow, || {
        let mut config = read_codex_config(config_path, SymlinkPolicy::Follow)?;
        ensure_codex_hooks_table(&mut config)?.insert("state", state);
        write_codex_config(config_path, &config, SymlinkPolicy::Follow)
    })
}

/// Rewrite AoE's `config.toml` hook tables, seeding `[hooks.state]` from
/// `preserved_state` only when the file has none. Unchanged content is not rewritten.
pub(crate) fn install_codex_hooks_with_preserved_state(
    config_path: &Path,
    events: impl AsRef<[ResolvedHookEvent]>,
    preserved_state: Option<Item>,
    target: HookInstallTarget,
) -> Result<()> {
    with_codex_config_lock(config_path, SymlinkPolicy::Follow, || {
        let mut config = read_codex_config(config_path, SymlinkPolicy::Follow)?;
        if codex_hooks_feature_is_disabled(&config, config_path) {
            return Ok(());
        }
        let before = config.to_string();

        if let Some(state) = preserved_state {
            let hooks = ensure_codex_hooks_table(&mut config)?;
            if !hooks.contains_key("state") {
                hooks.insert("state", state);
            }
        }
        remove_codex_aoe_hooks(&mut config)?;
        let hooks = ensure_codex_hooks_table(&mut config)?;
        for event in events.as_ref() {
            if let Some(status) = event.status {
                ensure_codex_event_array(hooks, &event.name)?.push(codex_matcher_group(
                    event,
                    &hook_command(status.as_str(), target),
                ));
            }
        }

        if config.to_string() == before {
            log_unchanged(config_path);
            return Ok(());
        }
        write_codex_config(config_path, &config, SymlinkPolicy::Follow)?;
        log_installed(config_path);
        Ok(())
    })
}

/// Remove AoE agent hooks from Codex's `config.toml`.
pub fn uninstall_codex_hooks(config_path: &Path) -> Result<bool> {
    if !config_path.exists() {
        return Ok(false);
    }
    let modified = with_codex_config_lock(config_path, SymlinkPolicy::Follow, || {
        let mut config = read_codex_config(config_path, SymlinkPolicy::Follow)?;
        if !remove_codex_aoe_hooks(&mut config)? {
            return Ok(false);
        }
        write_codex_config(config_path, &config, SymlinkPolicy::Follow)?;
        Ok(true)
    })?;
    if modified {
        log_removed(config_path);
    }
    Ok(modified)
}

pub(super) fn with_codex_config_lock<T>(
    config_path: &Path,
    policy: SymlinkPolicy,
    f: impl FnOnce() -> Result<T>,
) -> Result<T> {
    with_config_lock_policy(&policy.lock_path(config_path)?, "toml.lock", policy, f)
}

pub(super) fn write_codex_config(
    config_path: &Path,
    config: &DocumentMut,
    policy: SymlinkPolicy,
) -> Result<()> {
    policy.write(config_path, config.to_string().as_bytes())
}

pub(super) fn read_codex_config(config_path: &Path, policy: SymlinkPolicy) -> Result<DocumentMut> {
    match policy.read(config_path)? {
        Some(content) => content
            .parse::<DocumentMut>()
            .with_context(|| format!("Failed to parse {}", config_path.display())),
        None => Ok(DocumentMut::new()),
    }
}

fn ensure_codex_hooks_table(config: &mut DocumentMut) -> Result<&mut toml_edit::Table> {
    let not_table = || anyhow::anyhow!("Codex hooks key is not a TOML table");
    let hooks = config
        .as_table_mut()
        .entry("hooks")
        .or_insert_with(|| Item::Table(toml_edit::Table::new()));
    if !hooks.is_table() {
        match std::mem::take(hooks).into_table() {
            Ok(table) => *hooks = Item::Table(table),
            Err(old) => {
                *hooks = old;
                return Err(not_table());
            }
        }
    }
    hooks.as_table_mut().ok_or_else(not_table)
}

fn ensure_codex_event_array<'a>(
    hooks: &'a mut toml_edit::Table,
    event_name: &str,
) -> Result<&'a mut toml_edit::ArrayOfTables> {
    let not_array =
        || anyhow::anyhow!("Codex hooks.{event_name} is not an array of matcher groups");
    let item = hooks
        .entry(event_name)
        .or_insert_with(|| Item::ArrayOfTables(toml_edit::ArrayOfTables::new()));
    if !item.is_array_of_tables() {
        if item.as_array().is_some_and(|arr| arr.is_empty()) {
            *item = Item::ArrayOfTables(toml_edit::ArrayOfTables::new());
        } else {
            match std::mem::take(item).into_array_of_tables() {
                Ok(array) => *item = Item::ArrayOfTables(array),
                Err(old) => {
                    *item = old;
                    return Err(not_array());
                }
            }
        }
    }
    item.as_array_of_tables_mut().ok_or_else(not_array)
}

fn codex_matcher_group(event: &ResolvedHookEvent, command: &str) -> toml_edit::Table {
    let mut group = toml_edit::Table::new();
    if let Some(matcher) = &event.matcher {
        group.insert("matcher", toml_edit::value(matcher.as_str()));
    }
    let mut handler = toml_edit::Table::new();
    handler.insert("type", toml_edit::value("command"));
    handler.insert("command", toml_edit::value(command));
    let mut handlers = toml_edit::ArrayOfTables::new();
    handlers.push(handler);
    group.insert("hooks", Item::ArrayOfTables(handlers));
    group
}

/// For each handler in a matcher group's `hooks` (table or inline form),
/// whether its command is AoE's.
pub(super) fn codex_group_aoe_flags(group: &dyn TableLike) -> Vec<bool> {
    let Some(hooks) = group.get("hooks") else {
        return Vec::new();
    };
    if let Some(handlers) = 
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7804** (2026-12-22): **ci: Supply Chain fails on RUSTSEC-2026-0706 (git2 0.21.0), blocking the merge queue**
  *Symptoms*: The merge queue ejects every PR with "failed checks". The `Supply Chain` job (cargo-deny) fails on `git2 0.21.0` with the new advisory RUSTSEC-2026-0706 ("Potential undefined behavior when calling DiffBinaryFile::data()", severity `unsound`, https://rustsec.org/advisories/RUSTSEC-2026-0706).  Seen on merge_group runs for #7794 (run 51034274438), #7791 (51034698666) and #7792 (51035054588), and on #7779 at head 7aabc96. This is not a flake: it fails on every PR until `deny.toml` handles the advisory or `git2` moves to a fixed version.  Next step: check whether a fixed `git2` exists and whether `DiffBinaryFile::data()` is called anywhere in this repo. If it is not called, add a reasoned ignore for RUSTSEC-2026-0706 in `deny.toml`; otherwise bump `git2`.  Also in the log: `pin-project-lite 0.2.17` is flagged as yanked (a warning only), and the action prints `override toolchain '1.100.1-x86_64-unknown-linux-musl' is not installed` before it continues.  Filed by the review desk orchestrator (Claude) for Seluj78. 

- **Issue #7751** (2026-12-21): **fix(server): bind the Ensure outcome and target to the same launch generation**
  *Symptoms*: `/ensure` can pair a failed-resume outcome from one launch with a target response built from a later launch of the same session.  `agent_target_response` (src/server/api/sessions/ensure.rs) reloads the row by id and checks the reloaded row's generation, not the generation that produced the outcome. If another lifecycle operation replaces the row after the launch completes, the response carries the earlier outcome (prior session id) next to the successor's target. This predates #7660; that PR only makes the recovery command come from the launched instance, not the reloaded row.  Expected: bind the outcome and the target to the same adopted generation, or return the superseded result.  Raised by CodeRabbit on #7660. Part of #5308. 
  **Post-Mortem & Fix Analysis**:
  > <!-- coderabbit-ai-generated:v1 -->  <!-- This is an auto-generated issue plan by CodeRabbit --> <details> <summary>🔗 Related PRs</summary> <dl> <dd> <br>  agent-of-empires/agent-of-empires#4942 - fix(session): refuse unattested managed resumes [merged] </dd> </dl> </details>  --- <details> <summary>📝 Issue Planner</summary> <dl> <dd> <br>  <sub>Check the box below or use the `@coderabbitai plan` command to generate an implementation plan and prompts that you can use with your favorite coding assistant.</sub>  - [ ] <!-- {"checkboxId":"8d4f2b9c-3e1a-4f7c-a9b2-d5e8f1c4a7b9"} --> Create Plan </dd> </dl> </details>   --- <details> <summary> 🧪 Issue enrichment is currently in open beta.</summary> <dl> <dd> <br>   You can configure auto-planning by selecting labels in the issue_enrichment configuration.  To disable automatic issue enrichment, add the following to your `.coderabbit.yaml`: ```yaml issue_enrichment:   auto_enrich:     enabled: false ``` </dd> </dl> </details>  💬 Have feedb
  > Fixed by #7660 (b0ef81ce on main): `/ensure` now passes the generation its launch adopted and refuses a response whose target has moved to a later one.  _Note: this comment was drafted by Claude Opus 5.5 via back-and-forth with @njbrake. The reasoning and decisions are his; the prose is Claude's._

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

### Incident Patch 1: `aaaef1af` (2026-12-22)
**Commit Message**: fix(web): recover suspended sessions without page events (#7749)

* fix(web): recover suspended sessions without page events

Add a wall-clock liveness watchdog to the sessions poll loop and status stream so an iOS PWA resume recovers even when visibilitychange, pageshow, or online never fires. Also stop the client logger from dropping in-flight entries, bound flush hangs, and flush on visible.

* fix(web): gate watchdog redial on visibility, drop Promise.withResolvers in logger

Only redial from the liveness watchdog when the page is visible so a
throttled hidden tab does not churn a healthy socket each tick and so a
foreground resume can still replace an unproven CONNECTING dial.

Replace Promise.withResolvers in the client-log flush deadline with a
plain Promise so older iOS PWA targets that lack the method do not lose
the batch after it leaves the queue.

* fix(web): keep the sessions watchdog idle while the page is hidden

A throttled background tab fires the liveness watchdog about once a minute
with a wall-clock gap over SUSPEND_GAP_MS, and the forced retry aborted the
read in flight and restarted the poll each time. Gate the watchdog on
visibility and drop the force flag; t

**File**: `web/src/hooks/__tests__/useSessionsPolling.test.tsx` (modified, +74/-0)
```diff
@@ -420,6 +420,80 @@ describe("useSessions polling", () => {
     expect(ids(result)).toEqual(["fresh"]);
     expect(isServerDown()).toBe(false);
   });
+
+  it("watchdog retries after a wall-clock jump with no visibilitychange", async () => {
+    vi.mocked(fetchSessions).mockResolvedValue(envelope(["initial"], 1n));
+    renderHook(() => useSessions());
+    await settle();
+    expect(fetchSessions).toHaveBeenCalledTimes(1);
+
+    vi.setSystemTime(Date.now() + 6000);
+    await settle(1000);
+    expect(fetchSessions).toHaveBeenCalledTimes(2);
+  });
+
+  it("watchdog leaves a hidden page's in-flight read alone, and its return redials", async () => {
+    const intervalSpy = vi.spyOn(globalThis, "setInterval");
+    vi.mocked(fetchSessions)
+      .mockResolvedValueOnce(envelope(["initial"], 1n))
+      .mockImplementationOnce(() => new Promise(() => {}))
+      .mockResolvedValue(envelope(["fresh"], 3n));
+    const { result } = renderHook(() => useSessions());
+    await settle();
+    await settle(GAP);
+    expect(fetchSessions).toHaveBeenCalledTimes(2);
+    const watchdog = intervalSpy.mock.calls.find((call) => call[1] === 1000)?.[0] as (() => void) | undefined;
+    expect(watchdog).toBeTypeOf("function");
+
+    // A throttled background tab's ticks arrive a minute apart; neither may drop the read in flight.
+    act(() => {
+      Object.defineProperty(document, "visibilityState", { configurable: true, value: "hidden" });
+      document.dispatchEvent(new Event("visibilitychange"));
+      vi.setSystemTime(Date.now() + 60_000);
+      watchdog?.();
+      watchdog?.();
+    });
+    expect(fetchSessions).toHaveBeenCalledTimes(2);
+    expect(vi.mocked(fetchSessions).mock.calls[1]![0]!.aborted).toBe(false);
+    expect(isServerDown()).toBe(false);
+
+    act(() => {
+      Object.defineProperty(document, "visibilityState", { configurable: true, value: "visible" });
+      document.dispatchEvent(new Event("visibilitychange"));
+    });
+    expect(fetchSessions).toHaveBeenCalledTimes(3);
+    expect(vi.mocked(fetchSessions).mock.calls[1]![0]!.aborted).toBe(true);
+    await settle();
+    expect(ids(result)).toEqual(["fresh"]);
+    intervalSpy.mockRestore();
+  });
+
+  it("watchdog retries when the poll loop goes silent for >10s while visible", async () => {
+    const intervalSpy = vi.spyOn(globalThis, "setInterval");
+    vi.mocked(fetchSessions).mockResolvedValue(envelope(["initial"], 1n));
+    renderHook(() => useSessions());
+    await settle();
+    const watchdog = intervalSpy.mock.calls.find((call) => call[1] === 1000)?.[0] as (() => void) | undefined;
+    expect(watchdog).toBeTypeOf("function");
+    vi.clearAllTimers();
+    const start = Date.now();
+    for (let second = 1; second <= 11; second++) {
+      vi.setSystemTime(start + second * 1000);
+      act(() => watchdog?.());
+    }
+    await settle();
+    expect(fetchSessions).toHaveBeenCalledTimes(2);
+    intervalSpy.mockRestore();
+  });
+
+  it("watchdog does not double-poll during normal 3s polling", async () => {
+    vi.mocked(fetchSessions).mockResolvedValue(envelope(["initial"], 1n));
+    renderHook(() => useSessions());
+    await settle();
+    expect(fetchSessions).toHaveBeenCalledTimes(1);
+    await settle(9000);
+    expect(fetchSessions).toHaveBeenCalledTimes(4);
+  });
 });
 
 describe("canonical session receipts", () => {
```

**File**: `web/src/hooks/domEvents.ts` (modified, +3/-0)
```diff
@@ -2,6 +2,9 @@
 export const RESUME_DIAL_GRACE_MS = 2000;
 // A shorter hide leaves a socket intact, so replacing it would cost a resync and its pane claim.
 export const RESUME_HIDDEN_MIN_MS = 5000;
+// A timer that fires after this wall-clock gap means the page was suspended.
+export const SUSPEND_GAP_MS = 5000;
+export const LIVENESS_INTERVAL_MS = 1000;
 
 /** Whether a page hidden at `hiddenAt` (0 while visible) stayed hidden long enough to be suspended. */
 export function hiddenLongEnough(hiddenAt: number): boolean {
```

**File**: `web/src/hooks/useSessionStatusStream.test.ts` (modified, +36/-0)
```diff
@@ -183,4 +183,40 @@ describe("useSessionStatusStream", () => {
     expect(first.close).toHaveBeenCalled();
     expect(FakeSocket.all).toHaveLength(2);
   });
+
+  it("redials on a wall-clock gap without a visibilitychange event", () => {
+    const { handlers } = mount();
+    const first = FakeSocket.all[0]!;
+    act(() => first.onopen?.());
+
+    vi.setSystemTime(Date.now() + 6_000);
+    act(() => void vi.advanceTimersByTime(1_000));
+
+    expect(first.close).toHaveBeenCalled();
+    expect(FakeSocket.all).toHaveLength(2);
+    expect(handlers.onResync).not.toHaveBeenCalled();
+
+    act(() => void vi.advanceTimersByTime(1_000));
+    expect(FakeSocket.all).toHaveLength(2);
+  });
+
+  it("does not redial a healthy socket while the page is hidden", () => {
+    const { handlers } = mount();
+    const first = FakeSocket.all[0]!;
+    act(() => first.onopen?.());
+
+    Object.defineProperty(document, "visibilityState", { configurable: true, value: "hidden" });
+    act(() => document.dispatchEvent(new Event("visibilitychange")));
+    vi.setSystemTime(Date.now() + 6_000);
+    act(() => void vi.advanceTimersByTime(1_000));
+
+    expect(first.close).not.toHaveBeenCalled();
+    expect(FakeSocket.all).toHaveLength(1);
+
+    Object.defineProperty(document, "visibilityState", { configurable: true, value: "visible" });
+    act(() => document.dispatchEvent(new Event("visibilitychange")));
+    expect(first.close).toHaveBeenCalled();
+    expect(FakeSocket.all).toHaveLength(2);
+    expect(handlers.onResync).not.toHaveBeenCalled();
+  });
 });
```

**File**: `web/src/hooks/useSessionStatusStream.ts` (modified, +14/-1)
```diff
@@ -5,7 +5,7 @@ import type { StatusSoundEvent } from "../lib/statusSounds";
 import { useServerDown } from "../lib/connectionState";
 import { retryDelayMs } from "../lib/wsBackoff";
 import { acpSocketProtocols } from "./acpSession/useAcpConnection";
-import { hiddenLongEnough, listen } from "./domEvents";
+import { hiddenLongEnough, listen, LIVENESS_INTERVAL_MS, SUSPEND_GAP_MS } from "./domEvents";
 import { useLatestRef } from "./useLatestRef";
 import { useSnapshotStore } from "./useSnapshotStore";
 
@@ -50,6 +50,7 @@ export function useSessionStatusStream(handlers: SessionStatusStreamHandlers): S
     let timer: ReturnType<typeof setTimeout> | undefined;
     let attempt = 0;
     let stopped = false;
+    let lastTick = Date.now();
 
     const connect = () => {
       timer = undefined;
@@ -121,6 +122,7 @@ export function useSessionStatusStream(handlers: SessionStatusStreamHandlers): S
       markClosed();
       clearTimeout(timer);
       attempt = 0;
+      lastTick = Date.now();
       connect();
     };
     redialRef.current = redial;
@@ -158,13 +160,24 @@ export function useSessionStatusStream(handlers: SessionStatusStreamHandlers): S
     // A page back from the bfcache can show a pageshow or an online without a visibilitychange, so both
     // reach the same resume decision.
     const stopNetwork = listen(resume, [window, "pageshow"], [window, "online"]);
+    // A resumed page may skip every page event, so a skipped interval also means the page was suspended.
+    const watchdog = setInterval(() => {
+      const now = Date.now();
+      const gap = now - lastTick;
+      lastTick = now;
+      if (gap <= SUSPEND_GAP_MS) return;
+      if (document.visibilityState !== "visible") return;
+      hiddenAt = 0;
+      redial();
+    }, LIVENESS_INTERVAL_MS);
 
     connect();
     return () => {
       stopped = true;
       stopVisibility();
       stopPagehide();
       stopNetwork();
+      clearInterval(watchdog);
       clearTimeout(timer);
       ws?.close();
     };
```

**File**: `web/src/hooks/useSessions.ts` (modified, +23/-4)
```diff
@@ -24,7 +24,7 @@ import {
   wasAuthRejected,
 } from "../lib/connectionState";
 import { reportError } from "../lib/logger";
-import { listen, RESUME_DIAL_GRACE_MS } from "./domEvents";
+import { LIVENESS_INTERVAL_MS, listen, RESUME_DIAL_GRACE_MS, SUSPEND_GAP_MS } from "./domEvents";
 import {
   applyViewPatch,
   DEFAULT_SIDEBAR_VIEW,
@@ -39,6 +39,7 @@ import {
 
 const POLL_INTERVAL = 3000;
 const POLL_DEADLINE_MS = 15000;
+const POLL_STALL_MS = 10000;
 
 const keepIfSame = (next: string[]) => (prev: string[]) => (sameList(prev, next) ? prev : next);
 const keepIfSameOrder = (next: GroupOrder) => (prev: GroupOrder) => {
@@ -464,12 +465,14 @@ export function useSessions() {
     let controller: AbortController | undefined;
     let refreshQueued = false;
     let lastReadStartedAt = 0;
+    let nextPollAt = 0;
     const scheduleNext = () => {
       controller = undefined;
       if (refreshQueued) {
         refreshQueued = false;
         void readList(false);
       } else {
+        nextPollAt = Date.now() + POLL_INTERVAL;
         timer = setTimeout(() => void readList(true), POLL_INTERVAL);
       }
     };
@@ -518,7 +521,7 @@ export function useSessions() {
     // A suspended page's timers may not fire on return, so any return always redials and restarts the poll loop.
     // A burst of resume events is deduped by when the last read actually started.
     const onResume = (event: string) => {
-      logLifecycle(event);
+      logLifecycle(`${event} ${document.visibilityState}`);
       if (document.visibilityState !== "visible") return;
       // A read in flight across a network change may be hanging, so online always redials.
       if (event !== "online" && Date.now() - lastReadStartedAt < RESUME_DIAL_GRACE_MS) {
@@ -530,21 +533,37 @@ export function useSessions() {
     };
     const onVisibility = () => {
       if (document.visibilityState === "hidden") {
-        logLifecycle("visibility hidden");
+        logLifecycle(`visibility ${document.visibilityState}`);
         return;
       }
-      onResume("visibility visible");
+      onResume("visibility");
     };
     const onPageshow = () => onResume("pageshow");
     const onOnline = () => onResume("online");
     const stopVisibility = listen(onVisibility, [document, "visibilitychange"]);
     const stopPageshow = listen(onPageshow, [window, "pageshow"]);
     const stopOnline = listen(onOnline, [window, "online"]);
+    // Recovery must not depend on page events while visible: a skipped interval means the page was suspended, and a
+    // visible page with no read started for POLL_STALL_MS has a dead poll loop. A hidden page redials on its return.
+    let lastTick = Date.now();
+    const watchdog = setInterval(() => {
+      const now = Date.now();
+      const gap = now - lastTick;
+      lastTick = now;
+      if (document.visibilityState !== "visible") return;
+      if (
+        gap > SUSPEND_GAP_MS ||
+        (controller === undefined && now > nextPollAt && now - lastReadStartedAt > POLL_STALL_MS)
+      ) {
+        onResume("watchdog");
+      }
+    }, LIVENESS_INTERVAL_MS);
     void readList(true);
     return () => {
       stopOnline();
       stopVisibility();
       stopPageshow();
+      clearInterval(watchdog);
       refreshList.current = null;
       retryList.current = null;
       clearTimeout(timer);
```

**File**: `web/src/lib/logger.test.ts` (modified, +43/-0)
```diff
@@ -79,4 +79,47 @@ describe("logger", () => {
       }),
     ]);
   });
+
+  it("keeps entries enqueued while a flush is in flight and sends them on the next flush", async () => {
+    const { reportError } = await freshLogger();
+    const first = Promise.withResolvers<Response>();
+    fetchMock.mockImplementationOnce(() => first.promise).mockResolvedValue(new Response("ok"));
+    reportError(new Error("first"));
+    await flush();
+    expect(fetchMock).toHaveBeenCalledTimes(1);
+
+    reportError(new Error("second"));
+    await flush();
+    expect(fetchMock).toHaveBeenCalledTimes(1);
+
+    first.resolve(new Response("ok"));
+    await vi.advanceTimersByTimeAsync(0);
+    await flush();
+    expect(fetchMock).toHaveBeenCalledTimes(2);
+    expect(entries(1).map((entry) => entry.message)).toEqual(["second"]);
+  });
+
+  it("aborts a hung flush so later entries deliver", async () => {
+    const { reportError } = await freshLogger();
+    let signal: AbortSignal | undefined;
+    fetchMock.mockImplementationOnce((_url: string, init: RequestInit) => {
+      const requestSignal = init.signal!;
+      signal = requestSignal;
+      return new Promise((_resolve, reject) => {
+        requestSignal.addEventListener("abort", () => reject(new Error("aborted")));
+      });
+    });
+    reportError(new Error("hung"));
+    await flush();
+    expect(fetchMock).toHaveBeenCalledTimes(1);
+    expect(signal?.aborted).toBe(false);
+
+    await vi.advanceTimersByTimeAsync(5000);
+    expect(signal?.aborted).toBe(true);
+
+    reportError(new Error("after"));
+    await flush();
+    expect(fetchMock).toHaveBeenCalledTimes(2);
+    expect(entries(1).map((entry) => entry.message)).toEqual(["after"]);
+  });
 });
```

**File**: `web/src/lib/logger.ts` (modified, +25/-8)
```diff
@@ -1,4 +1,4 @@
-// Browser error capture relayed in batches to /api/client-log, token-bucket throttled, flushed on a timer, size, hide, and pagehide (via sendBeacon). URLs are sanitized because they may carry `?token=`.
+// Browser error capture relayed in batches to /api/client-log, token-bucket throttled, flushed on a timer, size, visible, hide, and pagehide (via sendBeacon). URLs are sanitized because they may carry `?token=`.
 
 export type ClientLogLevel = "error" | "warn" | "info" | "debug";
 
@@ -19,6 +19,7 @@ const ENDPOINT = "/api/client-log";
 const RATE_CAP = 10;
 const RATE_REFILL_PER_SEC = 10;
 const FLUSH_INTERVAL_MS = 2000;
+const FLUSH_TIMEOUT_MS = 5000;
 const MAX_BATCH = 20;
 const MAX_BATCH_BYTES = 48 * 1024;
 
@@ -69,7 +70,6 @@ function normalizeError(err: unknown): { message: string; stack?: string } {
 }
 
 function enqueue(entry: ClientLogEntry): void {
-  if (isReporting) return;
   if (!tryConsumeToken()) {
     dropped += 1;
     return;
@@ -84,6 +84,7 @@ async function flush(viaBeacon: boolean): Promise<void> {
   if (queue.length === 0 && dropped === 0) return;
   if (isReporting) return;
   isReporting = true;
+  let timeout: ReturnType<typeof setTimeout> | undefined;
   try {
     const batch = queue;
     queue = [];
@@ -108,16 +109,30 @@ async function flush(viaBeacon: boolean): Promise<void> {
       navigator.sendBeacon(ENDPOINT, blob);
       return;
     }
-    await fetch(ENDPOINT, {
-      method: "POST",
-      headers: { "content-type": "application/json" },
-      body: json,
-      keepalive: true,
-      credentials: "include",
+    const controller = new AbortController();
+    let rejectDeadline: (reason: Error) => void = () => {};
+    const deadline = new Promise<never>((_, reject) => {
+      rejectDeadline = reject;
     });
+    timeout = setTimeout(() => {
+      controller.abort();
+      rejectDeadline(new Error("log flush timeout"));
+    }, FLUSH_TIMEOUT_MS);
+    await Promise.race([
+      fetch(ENDPOINT, {
+        method: "POST",
+        headers: { "content-type": "application/json" },
+        body: json,
+        keepalive: true,
+        credentials: "include",
+        signal: controller.signal,
+      }),
+      deadline,
+    ]);
   } catch {
     // Drop the batch on failure; don't recurse into the logger.
   } finally {
+    clearTimeout(timeout);
     isReporting = false;
   }
 }
@@ -169,6 +184,8 @@ export function installClientLogger(): void {
   document.addEventListener("visibilitychange", () => {
     if (document.visibilityState === "hidden") {
       void flush(true);
+    } else if (document.visibilityState === "visible") {
+      void flush(false);
     }
   });
 
```

---

### Incident Patch 2: `98c15708` (2026-12-22)
**Commit Message**: fix(tmux): keep an approval reply from reaching another session (#7809)

* fix(tmux): keep an approval reply from reaching another session

The reply went to a bare pane id. A new tmux server starts its pane ids
over, so if the server was replaced between finding the pane and sending
the keys, they were typed into another session. Send it like every other
input: one tmux command checks the server, session and pane, then types.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(tmux): accept a delivered key when a tmux hook prints

An `after-send-keys` hook's output comes back before aoe's
acknowledgement, so a delivered approval key counted as failed and the
later keys were not sent. Also stop both test servers when the test
panics.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `src/tmux/session.rs` (modified, +101/-34)
```diff
@@ -2003,9 +2003,7 @@ impl Session {
     /// input path: raw bytes from the browser (printables, CSI sequences,
     /// control bytes) all ride the same encoding.
     pub fn send_raw_bytes(&self, bytes: &[u8]) -> Result<()> {
-        let target =
-            self.live_pane_target_with_deadline(&crate::tmux::TmuxCommandDeadline::new())?;
-        InputPane::Resolved(&target).send_raw_bytes(bytes)
+        InputPane::Observed(&self.observe_live_pane()?).send_raw_bytes(bytes)
     }
 
     /// Paste `text` into the session's first pane through tmux's own paste
@@ -2017,9 +2015,7 @@ impl Session {
     ///
     /// tmux translates LF to CR by default.
     pub fn paste_text(&self, text: &str) -> Result<()> {
-        let target =
-            self.live_pane_target_with_deadline(&crate::tmux::TmuxCommandDeadline::new())?;
-        InputPane::Resolved(&target).paste(text)
+        InputPane::Observed(&self.observe_live_pane()?).paste(text)
     }
 
     pub fn get_pane_pid(&self) -> Option<u32> {
@@ -2039,7 +2035,7 @@ impl Session {
     }
 
     /// Send literal text to the session's first window pane, followed by Enter.
-    /// Short single-line text is delivered via `send-keys -l`; multi-line or
+    /// Short single-line text is delivered via `send-keys`; multi-line or
     /// long payloads route through `paste-buffer -p` (bracketed paste) so the
     /// receiving agent ingests the whole block as a paste rather than
     /// submitting per line.
@@ -2057,9 +2053,7 @@ impl Session {
             bail!("Session does not exist: {}", self.name);
         }
 
-        let target =
-            self.live_pane_target_with_deadline(&crate::tmux::TmuxCommandDeadline::new())?;
-        Self::send_keys_to(InputPane::Resolved(&target), text, enter_delay_ms, || {})
+        Self::send_keys_to_observed_pane(&self.observe_live_pane()?, text, enter_delay_ms, || {})
     }
 
     /// Send text and Enter to the selected physical pane, not a later replacement.
@@ -2088,6 +2082,14 @@ impl Session {
         super::utils::observe_input_pane(&self.name, pane, &crate::tmux::TmuxCommandDeadline::new())
     }
 
+    /// The live pane with its session, process and server: another server can reuse a bare
+    /// pane id for another session, so input must not address one.
+    fn observe_live_pane(&self) -> Result<crate::session::LegacyToolObservation> {
+        let deadline = crate::tmux::TmuxCommandDeadline::new();
+        let pane = self.live_pane_target_with_deadline(&deadline)?;
+        super::utils::observe_input_pane(&self.name, &pane, &deadline)
+    }
+
     pub fn send_keys_to_observed_pane(
         receipt: &crate::session::LegacyToolObservation,
         text: &str,
@@ -2317,26 +2319,25 @@ impl Session {
             "if-shell", "-t", &target, "-F", &condition, &effect, refused,
         ]);
         let output = deadline.run(&mut command)?;
-        if foreground.is_some() {
-            anyhow::ensure!(
-                output.status.success()
-                    && String::from_utf8_lossy(&output.stdout)
-                        .lines()
-                        .any(|line| line.trim() == "aoe-input-accepted"),
-                "The confirmed agent process changed before input could be delivered"
-            );
+        let stdout = String::from_utf8_lossy(&output.stdout);
+        // The user's tmux hooks can print to the same output.
+        let answered = |answer: &str| {
+            output.status.success() && stdout.lines().any(|line| line.trim() == answer)
+        };
+        if answered("aoe-input-accepted") {
             return Ok(());
         }
-        if output.status.success() && output.stdout == b"aoe-input-refused\n" {
+        anyhow::ensure!(
+            foreground.is_none(),
+            "The confirmed agent process changed before input could be delivered"
+        );
+        if answered("aoe-input-refused") {
             return Err(InputTargetChanged.into());
         }
-        anyhow::ensure!(
-            output.status.success() && output.stdout == b"aoe-input-accepted\n",
-            "terminal input was not acknowledged: {}{}",
-            String::from_utf8_lossy(&output.stdout),
+        bail!(
+            "terminal input was not acknowledged: {stdout}{}",
             String::from_utf8_lossy(&output.stderr)
-        );
-        Ok(())
+        )
     }
 
     /// Send exactly these tokens, with no implicit Enter, to answer an agent's own
@@ -2346,16 +2347,14 @@ impl Session {
             bail!("Session does not exist: {}", self.name);
         }
 
-        let target =
-            self.live_pane_target_with_deadline(&crate::tmux::TmuxCommandDeadline::new())?;
+        let receipt = self.observe_live_pane()?;
+        #[cfg(test)]
+        crate::tmux::test_helpers::after_input_check(&receipt.identity.pane_id);
+        let input = InputPane::Observed(&receipt);
         for token in tokens {
             match token {
-                crate::agents::KeyToken::Literal(tex
```

**File**: `web/scripts/check-env-isolation.mjs` (modified, +1/-0)
```diff
@@ -94,6 +94,7 @@ const TEST_BINARY_READS = new Set([
   "AOE_TEST_PANE_QUERY_LOCALE_CHILD",
   "AOE_TEST_PIPE_SOCKET_CHILD",
   "AOE_TEST_READY_UNKNOWN_CHILD",
+  "AOE_TEST_REPLY_AFTER_SERVER_SWAP_CHILD",
   "AOE_TEST_TMUX_EMPTY_CHILD",
   "AOE_TEST_TMUX_ABSENCE_CHILD",
   "AOE_TEST_TMUX_KILL_CHILD",
```

---

### Incident Patch 3: `4576f62d` (2026-12-22)
**Commit Message**: fix(deps): upgrade git2 to 0.22 (#7807)

Clears RUSTSEC-2026-0706. libgit2 2.0 refreshes stale index entries during
status and workdir diffs; both scans opt out, so they still never take
index.lock. Branch names that are not UTF-8 are errors now and stay skipped.

Fixes #7804

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `Cargo.lock` (modified, +4/-5)
```diff
@@ -1937,14 +1937,13 @@ dependencies = [
 
 [[package]]
 name = "git2"
-version = "0.21.0"
+version = "0.22.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "ddddbf932745a6be37109b6112d3ee09696106f848449069d3a57bba937ab82e"
+checksum = "c497be5cd0f0d090cea6eb2dfc4a241900a884379509ab78d7cca2a30f5b8150"
 dependencies = [
  "bitflags 2.13.2",
  "libc",
  "libgit2-sys",
- "log",
  "openssl-sys",
 ]
 
@@ -2749,9 +2748,9 @@ checksum = "65cd87c9a6d60536580b316ad985726104730a5151c99845f2490428ef91240a"
 
 [[package]]
 name = "libgit2-sys"
-version = "0.18.8+1.9.7"
+version = "0.19.0+2.0.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "7f7c568b25d7489bc3fb2988ed69ab111d2944d2f5fec3d5c987fe545ea97b50"
+checksum = "0124c60fca92c1c21f68e342143c8f40e8731af94856c6bfde41ef0ee2de0750"
 dependencies = [
  "cc",
  "libc",
```

**File**: `Cargo.toml` (modified, +1/-1)
```diff
@@ -105,7 +105,7 @@ rattles = "0.3"
 regex = "1.10"
 
 # Git operations
-git2 = "0.21"
+git2 = "0.22"
 
 # Diff computation
 similar = "3.1"
```

**File**: `aoe-core/Cargo.toml` (modified, +1/-1)
```diff
@@ -118,7 +118,7 @@ regex-automata = { version = "0.4", default-features = false, features = ["nfa",
 tokio-stream = { version = "0.1", default-features = false, features = ["sync"] }
 
 # Git operations
-git2 = "0.21"
+git2 = "0.22"
 
 # Diff computation
 similar = "3.1"
```

**File**: `docs/installation.md` (modified, +1/-1)
```diff
@@ -70,7 +70,7 @@ cd agent-of-empires && cargo build --release
 
 Add `--features web` for the dashboard, which requires Node and npm. The default-enabled `vendored` feature selects OpenSSL and SQLite vendoring.
 
-For system libraries, install `pkg-config` and compatible libgit2, OpenSSL and SQLite development packages. SQLite must provide JSON functions. Then build with vendoring disabled and system libgit2 required:
+For system libraries, install `pkg-config`, libgit2 2.0.x, and OpenSSL and SQLite development packages. SQLite must provide JSON functions. Then build with vendoring disabled and system libgit2 required:
 
 ```bash
 LIBGIT2_NO_VENDOR=1 cargo build --release --no-default-features --features default-plugins
```

**File**: `src/git/cleanup.rs` (modified, +3/-1)
```diff
@@ -211,7 +211,9 @@ fn dirty_files(worktree_path: &Path) -> Result<Vec<String>, git2::Error> {
     let mut opts = git2::StatusOptions::new();
     opts.include_untracked(true)
         .recurse_untracked_dirs(true)
-        .include_ignored(false);
+        .include_ignored(false)
+        // A check must not take `index.lock` from an agent's git.
+        .update_index(false);
 
     let statuses = repo.statuses(Some(&mut opts))?;
 
```

**File**: `src/git/diff.rs` (modified, +53/-3)
```diff
@@ -143,6 +143,8 @@ fn scan_changed_files(
     let mut opts = git2::DiffOptions::new();
     opts.include_untracked(true);
     opts.recurse_untracked_dirs(true);
+    // Clients poll this next to a working agent, whose git needs `index.lock`.
+    opts.update_index(false);
 
     // Base tree to working directory through the index, as `git diff <base>` does.
     let diff = repo.diff_tree_to_workdir_with_index(Some(&base_tree), Some(&mut opts))?;
@@ -742,7 +744,7 @@ pub fn list_branches(repo_path: &Path) -> Result<Vec<String>> {
     // Local branches
     for branch in repo.branches(Some(git2::BranchType::Local))? {
         let (branch, _) = branch?;
-        if let Some(name) = branch.name()? {
+        if let Ok(name) = branch.name() {
             branches.push(name.to_string());
         }
     }
@@ -781,7 +783,7 @@ pub fn list_branches_with_remotes(repo_path: &Path) -> Result<Vec<BranchEntry>>
 
     for branch in repo.branches(Some(git2::BranchType::Local))? {
         let (branch, _) = branch?;
-        if let Some(name) = branch.name()? {
+        if let Ok(name) = branch.name() {
             locals.insert(name.to_string());
             entries.push(BranchEntry {
                 name: name.to_string(),
@@ -792,7 +794,7 @@ pub fn list_branches_with_remotes(repo_path: &Path) -> Result<Vec<BranchEntry>>
 
     for branch in repo.branches(Some(git2::BranchType::Remote))? {
         let (branch, _) = branch?;
-        if let Some(name) = branch.name()? {
+        if let Ok(name) = branch.name() {
             // Strip the leading "<remote>/" segment. `HEAD` symbolic
             // refs ("origin/HEAD") are skipped; they're not a real
             // branch the user can base off.
@@ -1101,6 +1103,54 @@ mod tests {
         );
     }
 
+    #[test]
+    fn change_scans_leave_a_stale_index_untouched() {
+        let (dir, repo) = setup_test_repo();
+        let old = std::time::SystemTime::now() - std::time::Duration::from_secs(100);
+        let file = fs::File::options()
+            .write(true)
+            .open(dir.path().join("test.txt"))
+            .unwrap();
+        file.set_modified(old).unwrap();
+        let index = || fs::read(repo.path().join("index")).unwrap();
+        let before = index();
+
+        assert!(compute_changed_files_against(dir.path(), DiffBase::Head)
+            .unwrap()
+            .is_empty());
+        assert!(!crate::git::cleanup::may_have_uncommitted_changes(
+            dir.path()
+        ));
+        assert!(index() == before);
+
+        // The entry was stale: a scan that may write refreshes it.
+        let mut opts = git2::StatusOptions::new();
+        repo.statuses(Some(opts.update_index(true))).unwrap();
+        assert!(index() != before);
+    }
+
+    #[test]
+    fn branch_listings_skip_a_name_that_is_not_utf8() {
+        let (dir, repo) = setup_test_repo();
+        let head = repo.head().unwrap().peel_to_commit().unwrap();
+        repo.branch("good", &head, false).unwrap();
+        // Packed, since some filesystems refuse such a file name.
+        let mut packed = Vec::new();
+        for prefix in ["refs/heads/", "refs/remotes/origin/"] {
+            packed.extend_from_slice(format!("{} {prefix}", head.id()).as_bytes());
+            packed.extend_from_slice(b"bad-\xff\n");
+        }
+        fs::write(repo.path().join("packed-refs"), packed).unwrap();
+        assert!(repo
+            .branches(None)
+            .unwrap()
+            .any(|b| b.unwrap().0.name().is_err()));
+
+        assert!(list_branches(dir.path()).unwrap().contains(&"good".into()));
+        let entries = list_branches_with_remotes(dir.path()).unwrap();
+        assert!(entries.iter().any(|b| b.name == "good"));
+    }
+
     #[test]
     fn uncommitted_changes_on_an_unborn_branch_are_the_whole_tree() {
         let dir = TempDir::new().unwrap();
```

**File**: `src/git/worktree/branch.rs` (modified, +4/-4)
```diff
@@ -42,7 +42,7 @@ struct Candidate {
 fn collect_default_branch_candidates(repo: &git2::Repository) -> Vec<Candidate> {
     let remote_names: Vec<String> = repo
         .remotes()
-        .map(|rs| rs.iter().flatten().flatten().map(String::from).collect())
+        .map(|rs| rs.iter().flatten().map(String::from).collect())
         .unwrap_or_default();
 
     let mut wanted: Vec<(String, Option<String>, bool)> = Vec::new();
@@ -103,7 +103,7 @@ impl GitWorktree {
         let repo = open_repo_at(&self.repo_path).ok()?;
         let remotes = repo.remotes().ok()?;
         let mut best: Option<(String, i64)> = None;
-        for remote in remotes.iter().flatten().flatten() {
+        for remote in remotes.iter().flatten() {
             let Some(t) = repo
                 .find_branch(&format!("{remote}/{branch_name}"), git2::BranchType::Remote)
                 .ok()
@@ -144,7 +144,7 @@ impl GitWorktree {
         if repo.is_bare() {
             names.extend(symbolic_branch("HEAD", "refs/heads/"));
         }
-        for remote in repo.remotes()?.iter().flatten().flatten() {
+        for remote in repo.remotes()?.iter().flatten() {
             names.extend(symbolic_branch(
                 &format!("refs/remotes/{remote}/HEAD"),
                 &format!("refs/remotes/{remote}/"),
@@ -177,7 +177,7 @@ impl GitWorktree {
 
         if candidates.is_empty() {
             if let Some(Ok((branch, _))) = repo.branches(Some(git2::BranchType::Local))?.next() {
-                if let Ok(Some(name)) = branch.name() {
+                if let Ok(name) = branch.name() {
                     return Ok(DefaultBranchInfo {
                         name: name.to_string(),
                         remote: None,
```

**File**: `src/git/worktree/create.rs` (modified, +1/-3)
```diff
@@ -526,9 +526,7 @@ impl GitWorktree {
             .is_some_and(|branches| {
                 branches.filter_map(|b| b.ok()).any(|(b, _)| {
                     b.name()
-                        .ok()
-                        .flatten()
-                        .is_some_and(|name| name.ends_with(&suffix) || name == branch)
+                        .is_ok_and(|name| name.ends_with(&suffix) || name == branch)
                 })
             });
         if has_remote {
```

#### Recent Merged Pull Requests:
- **PR #7820** (2026-12-22): chore(plugins): pin featured plugin releases for agent-of-empires.desks (@njbrake)
- **PR #7817** (2026-12-22): ci(release): build the ARM Linux binary with thin LTO (@njbrake)
- **PR #7809** (2026-12-22): fix(tmux): keep an approval reply from reaching another session (@njbrake)
- **PR #7808** (closed): feat(work-sources): add core work-source feed for plugins (@athal7)
- **PR #7807** (2026-12-22): fix(deps): upgrade git2 to 0.22 (@njbrake)
- **PR #7793** (2026-12-22): chore(plugins): pin featured plugin releases for agent-of-empires.omp (@njbrake)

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

## X. web): recover suspended sessions without page events

**RULE**:
When implementing operations in `web/src/hooks/__tests__/useSessionsPolling.test.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in agent-of-empires/agent-of-empires. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `aaaef1af`: web): recover suspended sessions without page events. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `web/src/hooks/__tests__/useSessionsPolling.test.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:

  it("watchdog retries after a wall-clock jump with no visibilitychange", async () => {
    vi.mocked(fetchSessions).mockResolvedValue(envelope(["initial"], 1n));
    renderHook(() => useSessions());
    await settle();
    expect(fetchSessions).toHaveBeenCalledTimes(1);

    vi.setSystemTime(Date.now() + 6000);
    await settle(1000);
    expect(fetchSessions).toHaveBeenCalledTimes(2);
  });

  it("watchdog leaves a hidden page's in-flight read alone, and its return redials", async () => {
    const intervalSpy = vi.spyOn(globalThis, "setInterval");
    vi.mocked(fetchSessions)
      .mockResolvedValueOnce(envelope(["initial"], 1n))
      .mockImplementationOnce(() => new Promise(() => {}))
      .mockResolvedValue(envelope(["fresh"], 3n));
    const { result } = renderHook(() => useSessions());
    await settle();
    await settle(GAP);
    expect(fetchSessions).toHaveBeenCalledTimes(2);
    const watchdog = intervalSpy.mock.calls.find((call) => call[1] === 1000)?.[0] as (() => void) | undefined;
    expect(watchdog).toBeTypeOf("function");

    // A throttled background tab's ticks arrive a minute apart; neither may drop the read in flight.
    act(() => {
      Object.definePr
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `aaaef1af` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
