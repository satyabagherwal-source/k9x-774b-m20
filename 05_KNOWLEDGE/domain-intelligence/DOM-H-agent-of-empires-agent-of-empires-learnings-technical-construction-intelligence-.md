# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: agent-of-empires-agent-of-empires-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "agent-of-empires-agent-of-empires-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T23:32:43.062Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-agent-of-empires-agent-of-empires-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [agent-of-empires-agent-of-empires-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T23:32:43.062Z`  
> **Learning ID**: `LEARN-EVO-agent-of-empires-agent-of-empires-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from agent-of-empires-agent-of-empires-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/agent-of-empires-agent-of-empires-learnings.md`  
> **Source**: github ([https://github.com/agent-of-empires/agent-of-empires](https://github.com/agent-of-empires/agent-of-empires))  
> **Source Version**: `86f4feb3`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T23:32:30.922Z  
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
> **Harvest Timestamp**: 2026-12-27T23:32:30.913Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `agent-of-empires/agent-of-empires`
- **Description**: Manage multiple Claude Code, OpenCode agents from either TUI or Web for easy access on mobile. Also supports Mistral Vibe, Codex CLI, Gemini CLI, Pi.dev, Copilot CLI, Factory Droid Coding.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 5516 stars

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
    exact_stop: Mutex<Option<ExactStop>>,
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
            exact_stop: Mutex::default(),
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

struct ExactStop {
    runner: RunnerIdentity,
    grace: Duration,
    term_sent_at: Option<tokio::time::Instant>,
    driver_active: bool,
}

impl Construction {
    fn exact_stop(&self) -> std::sync::MutexGuard<'_, Option<ExactStop>> {
        self.exact_stop.lock().unwrap_or_else(|e| e.into_inner())
    }

    fn stop_driver_active(&self) -> bool {
        self.exact_stop()
            .as_ref()
            .is_some_and(|stop| stop.driver_active)
    }
}

/// Losing a driver leaves the runner's TERM timing available to the reaper.
pub(crate) struct StopDriver(Arc<Construction>);

impl Drop for StopDriver {
    fn drop(&mut self) {
        if let Some(stop) = self.0.exact_stop().as_mut() {
            stop.driver_active = false;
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
    /// Capped at 16 KB at ingest; removed control characters mark it truncated.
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
    /// The a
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
- **Issue #8205** (2026-12-27): **Closing the sidebar loses keyboard focus**
  *Symptoms*: When the sidebar closes while focus is inside it, focus goes to the page body. This happens with Ctrl/Cmd+B and when the window crosses the wide/narrow breakpoint.  Expected: focus moves to a visible control, such as the button that opens the sidebar.  Follow-up from #8183.  _Note: this issue was drafted by Claude Opus 5.6 via back-and-forth with @njbrake. The reasoning and decisions are his; the prose is Claude's._ 
  **Post-Mortem & Fix Analysis**:
  > <!-- coderabbit-ai-generated:v1 -->  <!-- This is an auto-generated issue plan by CodeRabbit -->  <details> <summary>⚠️ Possible Duplicate Issue(s)</summary> <dl> <dd> <br>  - https://github.com/agent-of-empires/agent-of-empires/issues/7036 </dd> </dl> </details> <details> <summary>🔗 Related PRs</summary> <dl> <dd> <br>  agent-of-empires/agent-of-empires#5354 - feat(plugin): render lazy panes on demand instead of pushing them [merged] </dd> </dl> </details>  --- <details> <summary>📝 Issue Planner</summary> <dl> <dd> <br>  <sub>Check the box below or use the `@coderabbitai plan` command to generate an implementation plan and prompts that you can use with your favorite coding assistant.</sub>  - [ ] <!-- {"checkboxId":"8d4f2b9c-3e1a-4f7c-a9b2-d5e8f1c4a7b9"} --> Create Plan </dd> </dl> </details>   --- <details> <summary> 🧪 Issue enrichment is currently in open beta.</summary> <dl> <dd> <br>   You can configure auto-planning by selecting labels in the issue_enrichment configuration.  T

- **Issue #8193** (2026-12-27): **fix(process): the output exceeded message names no command**
  *Symptoms*: Part of #5308. Follow-up of the review of PR #8149.  A capture over the limit can reach a user as `IO error: command output exceeded 67108864 bytes`, which names no command and gives a raw byte count.  Suggested text, with the program name added where it is known: "`docker` printed more than 64 MiB, so AoE stopped it and did not use its output. Run it in a terminal to see what it prints."  _Note: Claude drafted this comment via back-and-forth with me._
  **Post-Mortem & Fix Analysis**:
  > <!-- coderabbit-ai-generated:v1 -->  <!-- This is an auto-generated issue plan by CodeRabbit --> <details> <summary>🔗 Related PRs</summary> <dl> <dd> <br>  agent-of-empires/agent-of-empires#8149 - fix(process): bound the output AoE captures from commands [open] </dd> </dl> </details>  --- <details> <summary>📝 Issue Planner</summary> <dl> <dd> <br>  <sub>Check the box below or use the `@coderabbitai plan` command to generate an implementation plan and prompts that you can use with your favorite coding assistant.</sub>  - [ ] <!-- {"checkboxId":"8d4f2b9c-3e1a-4f7c-a9b2-d5e8f1c4a7b9"} --> Create Plan </dd> </dl> </details>   --- <details> <summary> 🧪 Issue enrichment is currently in open beta.</summary> <dl> <dd> <br>   You can configure auto-planning by selecting labels in the issue_enrichment configuration.  To disable automatic issue enrichment, add the following to your `.coderabbit.yaml`: ```yaml issue_enrichment:   auto_enrich:     enabled: false ``` </dd> </dl> </details>  💬 Ha
  > Duplicate of #8200, which covers the same message.  _Note: Claude drafted this comment via back-and-forth with me._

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

### Incident Patch 1: `86f4feb3` (2026-12-27)
**Commit Message**: feat(tui): show a one-time code for a new device (#8098)

* feat(server): sign in a new device with a one-time code

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* feat(web): add a device from the menu and from Settings

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(server): let the same browser collect its sign-in again after a lost answer

For 30 seconds, and only one login stays: the first one is dropped. A
code that ended because of too many wrong codes now says so.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(web): keep asking after a lost answer to Allow, and catch mistyped codes

A mistyped code is no longer sent or saved as a token, a scanned code is
dropped in a browser that is signed in, and the focus follows each step.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(server): finish a new device's sign-in when its connection drops midway

Otherwise the login stays in the list while the code does not know it,
and the next try adds a second one.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(web): give up on a device sign-in question that hangs, and ask again

Also says that a device may be signed in already after a lo

**File**: `docs/api.md` (modified, +25/-0)
```diff
@@ -35,6 +35,31 @@ stream with one absolute budget, including explicit longer operation timeouts.
 Read-only mode (`aoe serve --read-only`) blocks every write endpoint
 with `403 read_only`. Read endpoints work normally.
 
+## Device sign-in
+
+A new device signs in with a one-time code that a signed-in browser or the TUI shows; see
+[Adding a device](guides/web-dashboard.md#authentication). It calls these two routes without any
+credentials. `device_binding_secret` is 32 random bytes in base64url that the device makes and keeps:
+the code, and then the login, work only with it.
+
+| Endpoint | Description |
+| --- | --- |
+| `POST /api/login/device/claim` | Body `{"code", "device_binding_secret"}`. Ties the code to this device: `{"number"}`, which the person compares on both devices. The same device may claim again until Allow and gets the same number; no other device can. |
+| `POST /api/login/device/collect` | Body `{"code", "device_binding_secret", "finish"?}`. `202` `{"ok": false}` while the code waits for Allow, then `200` `{"ok": true}`. Only `"finish": true` signs the device in and sets the login cookie; without it the answer just says whether it may. |
+
+Each step has its own time limit:
+
+| Step | Limit |
+| --- | --- |
+| Claim | 2 minutes after the code was made |
+| Allow | 2 minutes after the first claim |
+| Collect | What is left of those 2 minutes after Allow, at least 30 seconds |
+| Collect again, when the answer was lost | 30 seconds after the sign-in, for the same login |
+
+Errors: `404` `device_code_ended`, as `AoE-Error-Code` too, for a code that is wrong, used by another
+device, closed or past its limit; `400` `bad_request`; and `429` `rate_limited` with `Retry-After` after 5
+wrong codes from one address. The Unix socket answers `409` `conflict`, and CityHall mode `403` `cityhall_mode`.
+
 ## MCP server
 
 Set `[mcp] enabled = true` in global `config.toml`, then restart the
```

**File**: `docs/guides/web-dashboard.md` (modified, +1/-1)
```diff
@@ -266,7 +266,7 @@ native clients on the owner-verified Unix API retain the local-owner exemption.
 - **Rate limiting**: 5 rejected credentials of one kind (token, passphrase, passkey, or one-time code) from an IP trigger a 15-minute lockout; wrong one-time codes lock out only further codes. A request that carries no credential doesn't count, except an MCP OAuth callback with no `state`, or with neither `code` nor `error`. A rejected login session cookie doesn't count either.
 - **Token rotation**: in `--remote` mode the token rotates every 4 hours with a 5-minute grace period for active sessions. Tailnet-only serving does not rotate the token.
 - **Device tracking**: connected devices (the signed-in login sessions, with browser, origin IP, and last seen) are visible in Settings > Devices & passkeys (in the Access group), where you can revoke one device or sign every device out. Terminals and other connections a device has open close at once when its login ends.
-- **Adding a device**: with a passphrase configured, a signed-in browser can sign in another one from its … menu (Add a device) or Settings > Devices & passkeys. After step-up it shows a QR code and a typed code, at an address the new device can open. The code works once, for one browser, for two minutes. Both screens then show the same number, and nothing is signed in until you choose Allow. Many wrong codes, from any device, end a code nobody has used yet; make a new one then. Closing the dialog before Allow ends the code; after Allow, the new device finishes signing in unless someone went back on it first, and you can sign it out under Settings > Devices & passkeys. The new device gets its own login session, never the token or passphrase. A `--read-only` Daemon makes no codes.
+- **Adding a device**: with a passphrase configured, a signed-in browser can sign in another one from its … menu (Add a device) or Settings > Devices & passkeys. After step-up it shows a QR code and a typed code, at an address the new device can open. The code works once, for one browser, for two minutes. Both screens then show the same number, and nothing is signed in until you choose Allow. Many wrong codes, from any device, end a code nobody has used yet; make a new one then. Closing the dialog before Allow ends the code; after Allow, the new device finishes signing in unless someone went back on it first, and you can sign it out under Settings > Devices & passkeys. The new device gets its own login session, never the token or passphrase. In the TUI, the Web dashboard view of a running Tunnel shows such a code instead of the token's QR code, renews it while the view is open, and asks there: `A` allows, `N` refuses. The TUI is the local owner, so it needs no step-up. A `--read-only` Daemon makes no codes.
 - **Session persistence**: login sessions are persisted to an owner-only `login_sessions.toml` in the app dir, so signed-in devices survive an `aoe serve` restart instead of being re-prompted for the passphrase. A passphrase change drops every persisted session, while running without a passphrase leaves the file as it is; set `auth.persist_sessions = false` to force re-authentication on every restart.
 - **Passkeys**: with a passphrase configured, enrol one under Settings > Devices & passkeys. Sign-in needs HTTPS or `localhost` and an allowlisted origin; a passkey works only on its enrolled origin. Public keys live in owner-only `passkeys.json`. Changing the passphrase removes all passkeys and login sessions. Adding or removing a passkey requires step-up passphrase confirmation; passkey sign-in does not satisfy step-up.
 - **Step-up elevation**: writes that can plant code for, or widen, the next session spawn require passphrase confirmation valid for 15 minutes. This covers the `sandbox` and `worktree` sections plus `acp.restrict_agents`, `skills.auto_propagate`, `session.smart_rename_model`, and `session.inherit_host_environment`. The gate is per field; ordinary preference writes need no elevation. Passkey sign-in does not satisfy step-up.
```

**File**: `src/server/device_code.rs` (modified, +21/-3)
```diff
@@ -89,8 +89,8 @@ pub(super) enum Collect {
     Ended,
 }
 
-/// The live codes, one for each session that made one: its new code replaces its last, unless that
-/// one is allowed.
+/// The live codes. A session has one: its new code replaces its last, unless that one is allowed.
+/// The local owner has one for each open TUI view, and each view closes its own.
 #[derive(Default)]
 pub(super) struct DeviceCodes {
     codes: Mutex<Vec<DeviceCode>>,
@@ -115,7 +115,9 @@ impl DeviceCodes {
         };
         let id = super::generate_token();
         let mut codes = self.live(now);
-        codes.retain(|code| code.owner.as_deref() != owner || code.is_allowed());
+        codes.retain(|code| {
+            code.owner.is_none() || code.owner.as_deref() != owner || code.is_allowed()
+        });
         codes.push(DeviceCode {
             id: id.clone(),
             owner: owner.map(str::to_string),
@@ -742,6 +744,22 @@ mod tests {
         assert_eq!(codes.collect(&new.code, &PHONE, after), Collect::Ended);
     }
 
+    #[test]
+    fn a_code_of_one_terminal_view_leaves_the_code_of_another_alone() {
+        let now = Instant::now();
+        let codes = DeviceCodes::default();
+        let first = codes.start(None, now);
+        let second = codes.start(None, now);
+        codes.claim(&first.code, &PHONE, "", ip(), now).unwrap();
+        codes.start(None, now);
+        assert!(codes.allow(&first.id, None, now));
+        assert!(matches!(
+            codes.collect(&first.code, &PHONE, now),
+            Collect::SignedIn { .. }
+        ));
+        assert!(codes.claim(&second.code, &OTHER, "", ip(), now).is_some());
+    }
+
     /// The logins as a Daemon that starts now finds them.
     fn restarted(passphrase: Option<&str>) -> LoginManager {
         LoginManager::with_persistence(passphrase, &crate::session::get_app_dir().unwrap())
```

**File**: `src/tui/dialogs/serve/device.rs` (added, +602/-0)
```diff
@@ -0,0 +1,602 @@
+//! One-time codes for the open Tunnel view: made, watched and renewed on a thread of their own.
+//! Closing the view ends the code.
+
+use std::future::Future;
+use std::path::PathBuf;
+use std::sync::{Arc, Mutex, MutexGuard, PoisonError};
+use std::time::Duration;
+
+use reqwest::Method;
+use tokio::sync::mpsc;
+use tokio::time::Instant;
+
+use crate::acp::client::{CodedError, HttpClient};
+use crate::daemon::{ApiErrorCode, DeviceCodeStatus, NewDeviceCode};
+
+const POLL_EVERY: Duration = Duration::from_secs(1);
+/// How long to wait after asking for a code failed.
+const RETRY_AFTER: Duration = Duration::from_secs(5);
+/// The same after the Daemon refused, which it logs each time.
+const RETRY_REFUSED: Duration = Duration::from_secs(60);
+/// The least an allowed code lives on in the Daemon.
+const ALLOWED_FOR: Duration = Duration::from_secs(30);
+/// How long the end of a code stays announced before the next one shows.
+const ANNOUNCED_FOR: Duration = Duration::from_secs(4);
+const REQUEST_TIMEOUT: Duration = Duration::from_secs(10);
+const CODES: &str = "/api/login/device-codes";
+
+/// Without `Debug`, as it holds the code.
+#[derive(Clone, Default, PartialEq, Eq)]
+pub(super) enum DeviceStep {
+    /// The Daemon makes no code here, so the view shows its own link.
+    #[default]
+    Unavailable,
+    /// A code is still being made.
+    Starting,
+    Code {
+        code: String,
+        link: String,
+        address: String,
+    },
+    Asking {
+        id: String,
+        number: u8,
+        device: String,
+        ip: String,
+    },
+    /// Answered here; the Daemon has yet to say how it went.
+    Answered {
+        allow: bool,
+        device: String,
+    },
+    /// Why the last code ended without a sign-in.
+    Ended(&'static str),
+    SigningIn {
+        device: String,
+    },
+    SignedIn {
+        device: String,
+    },
+}
+
+/// Names the code it answers, so an answer that arrives late can't reach the next device.
+struct Answer {
+    id: String,
+    allow: bool,
+}
+
+pub(super) struct DeviceCodes {
+    step: Arc<Mutex<DeviceStep>>,
+    /// Dropping it ends the worker, which ends the code.
+    answers: mpsc::UnboundedSender<Answer>,
+}
+
+impl DeviceCodes {
+    pub(super) fn open() -> Self {
+        // Looked up once, so that every request goes to the Daemon this view was opened on.
+        Self::spawn(LocalDaemon {
+            socket: crate::daemon::host_transport::local_socket_path().ok(),
+        })
+    }
+
+    fn spawn(daemon: impl Daemon + Send + 'static) -> Self {
+        let step = Arc::new(Mutex::new(DeviceStep::Starting));
+        let (answers, receiver) = mpsc::unbounded_channel();
+        let shown = Arc::clone(&step);
+        let started = tokio::runtime::Builder::new_current_thread()
+            .enable_all()
+            .build()
+            .and_then(|runtime| {
+                std::thread::Builder::new()
+                    .name("aoe-device-codes".to_owned())
+                    .spawn(move || runtime.block_on(run(daemon, &shown, receiver)))
+            });
+        if let Err(error) = started {
+            tracing::warn!(target: "tui.dialog", %error, "Device code worker could not start");
+            *lock(&step) = DeviceStep::Unavailable;
+        }
+        Self { step, answers }
+    }
+
+    pub(super) fn step(&self) -> DeviceStep {
+        lock(&self.step).clone()
+    }
+
+    /// Answers the question about the code `id`, once: it then no longer asks.
+    pub(super) fn answer(&self, id: &str, allow: bool) {
+        let mut step = lock(&self.step);
+        let device = match &*step {
+            DeviceStep::Asking {
+                id: asked, device, ..
+            } if asked == id => device.clone(),
+            _ => return,
+        };
+        // Sent under the lock, see `run`.
+        let _ = self.answers.send(Answer {
+            id: id.to_owned(),
+            allow,
+        });
+        *step = DeviceStep::Answered { allow, device };
+    }
+}
+
+fn lock(step: &Mutex<DeviceStep>) -> MutexGuard<'_, DeviceStep> {
+    step.lock().unwrap_or_else(PoisonError::into_inner)
+}
+
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+enum Failure {
+    /// The code has ended; another can be made.
+    Ended,
+    /// This Daemon makes no codes, as without a passphrase or in an older version.
+    Refused,
+    Other,
+}
+
+impl From<CodedError> for Failure {
+    fn from(error: CodedError) -> Self {
+        match error {
+            CodedError::Api {
+                code: Some(ApiErrorCode::DeviceCodeEnded),
+                ..
+            } => Self::Ended,
+            CodedError::Api { status, .. } if status.is_client_error() => Self::Refused,
+            _ => Self::Other,
+        }
+    }
+}
+
+trait Daemon {
+    fn make(&self) -> impl Future<Output = Result<NewDeviceCode, Failure>> + Send;
+    fn status(&self, id: &str) -> impl Future<Output = Result<DeviceCodeStatus, Failure>> + Send;

```

**File**: `src/tui/dialogs/serve/mod.rs` (modified, +49/-1)
```diff
@@ -1,6 +1,7 @@
 //! Remote access view: a controller for the background `aoe serve` lifecycle, which outlives the TUI.
 
 mod daemon;
+mod device;
 mod jobs;
 mod render;
 mod words;
@@ -20,6 +21,7 @@ use crate::tui::components::hover::HoverState;
 use crate::tui::dialogs::{contains, hit, target_rects};
 use crate::tui::styles::Theme;
 use daemon::*;
+use device::{DeviceCodes, DeviceStep};
 pub(crate) use jobs::ServeJobs;
 use jobs::{Submitter, Ticket};
 use work::{run_job, Job, JobResult, StartingObservation};
@@ -909,6 +911,9 @@ pub struct ServeView {
     access_checked_at: Option<Instant>,
     /// The observed daemon serves a `--tailnet` route, so a private route is its healthy state.
     tailnet: bool,
+    /// Held while a Tunnel's view is open.
+    device_codes: Option<DeviceCodes>,
+    device: DeviceStep,
 }
 
 impl ServeView {
@@ -1009,6 +1014,8 @@ impl ServeView {
             restart_probe: RestartProbe::default(),
             access_checked_at: None,
             tailnet: false,
+            device_codes: None,
+            device: DeviceStep::default(),
             pending_launch: None,
             launch_in_flight: false,
             stop_requested: false,
@@ -1531,6 +1538,19 @@ impl ServeView {
             .take()
             .filter(|(_, when)| now.saturating_duration_since(*when) <= CONFIRM_TTL)
             .map(|(action, _)| action);
+        if let (DeviceStep::Asking { id, .. }, Some(codes)) = (&self.device, &self.device_codes) {
+            let allow = match code {
+                _ if armed.is_some() => None,
+                KeyCode::Char('a' | 'A') => Some(true),
+                KeyCode::Char('n' | 'N') => Some(false),
+                _ => None,
+            };
+            if let Some(allow) = allow {
+                codes.answer(id, allow);
+                self.device = codes.step();
+                return ServeAction::Continue;
+            }
+        }
         let (mode, transport) = self.context();
         let mut confirmed = None;
         let intent = match code {
@@ -1684,7 +1704,35 @@ impl ServeView {
 
     /// Drain one bounded result and expire UI clocks. No process or filesystem work.
     pub fn tick(&mut self) -> bool {
-        self.tick_at(Instant::now())
+        let changed = self.tick_at(Instant::now());
+        self.watch_devices() || changed
+    }
+
+    /// Keeps a one-time code going while a running Tunnel's view is open, and none otherwise.
+    fn watch_devices(&mut self) -> bool {
+        let wanted = cfg!(feature = "web")
+            && self.target.is_some()
+            && !self.stop_requested
+            && matches!(
+                self.state,
+                ServeViewState::Active {
+                    mode: ServeMode::Tunnel,
+                    ..
+                }
+            );
+        if !wanted {
+            self.device_codes = None;
+        } else if self.device_codes.is_none() {
+            self.device_codes = Some(DeviceCodes::open());
+        }
+        let step = self
+            .device_codes
+            .as_ref()
+            .map(DeviceCodes::step)
+            .unwrap_or_default();
+        let changed = step != self.device;
+        self.device = step;
+        changed
     }
 
     /// [`Self::tick`] at `now`, which arms and expires the confirm window.
```

**File**: `src/tui/dialogs/serve/render.rs` (modified, +302/-61)
```diff
@@ -7,6 +7,7 @@ use ratatui::widgets::*;
 
 use crossterm::event::{KeyCode, KeyEvent};
 
+use super::device::DeviceStep;
 use super::{
     funnel_reset_applies, Flash, LinkChange, Logins, PendingConfirm, RestartEffect, ServeMode,
     ServeMouse, ServeView, ServeViewState, TransportStatus, TunnelTransport, Unasked, FLASH_TTL,
@@ -565,20 +566,92 @@ fn render_qr(_url: &str) -> String {
     String::new()
 }
 
-const HANDOFF_INSTALL: &str = "Scan with your phone's camera, or open the link on any phone or computer. For notifications, install it (iPhone: Share › Add to Home Screen; Android and desktop: the browser's Install app), open it, sign in with the passphrase, and turn them on.";
-const HANDOFF_QUICK_TUNNEL: &str = "Scan with your phone's camera, or open the link on any phone or computer. The address changes on restart, so an installed app stops working; use Tailscale Funnel for that.";
+// Each goes on from "open", see `handoff_line`.
+const HANDOFF_INSTALL: &str = "the link on any phone or computer. For notifications, install it (iPhone: Share › Add to Home Screen; Android and desktop: the browser's Install app), open it, sign in with the passphrase, and turn them on.";
+const HANDOFF_QUICK_TUNNEL: &str = "the link on any phone or computer. The address changes on restart, so an installed app stops working; use Tailscale Funnel for that.";
+const HANDOFF_CODE: &str = "the address on any device and type the code, then choose Allow here. For notifications, install it first (iPhone: Share › Add to Home Screen; Android and desktop: the browser's Install app), open it, and type a new code there.";
+const HANDOFF_CODE_QUICK_TUNNEL: &str = "the address on any device and type the code, then choose Allow here. The address changes on restart: add the device again then, or use Tailscale Funnel.";
 
-/// The line above the QR code. Tunnel only, because install and push need HTTPS. The host
+/// What to do on the new device. Tunnel only, because install and push need HTTPS. The host
 /// rather than the transport spots a quick tunnel, since a reattached Daemon has no transport.
-fn handoff_line(mode: ServeMode, url: &str, scannable: bool) -> Option<&'static str> {
-    if mode != ServeMode::Tunnel || !scannable || !cfg!(feature = "web") {
+fn handoff_line(mode: ServeMode, url: &str, one_time: bool, qr_drawn: bool) -> Option<String> {
+    if mode != ServeMode::Tunnel || !cfg!(feature = "web") {
         return None;
     }
-    let quick = super::link_host(url).is_some_and(|host| host.ends_with(".trycloudflare.com"));
-    Some(if quick {
-        HANDOFF_QUICK_TUNNEL
+    let how = if qr_drawn {
+        "Scan with your phone's camera, or open"
     } else {
-        HANDOFF_INSTALL
+        "Open"
+    };
+    let quick = super::link_host(url).is_some_and(|host| host.ends_with(".trycloudflare.com"));
+    let what = match (one_time, quick) {
+        (true, true) => HANDOFF_CODE_QUICK_TUNNEL,
+        (true, false) => HANDOFF_CODE,
+        (false, true) => HANDOFF_QUICK_TUNNEL,
+        (false, false) => HANDOFF_INSTALL,
+    };
+    Some(format!("{how} {what}"))
+}
+
+/// The keys, on as many lines as `width` needs, with no key apart from what it does.
+fn key_lines(
+    keys: Vec<(&'static str, &'static str)>,
+    width: u16,
+    key_style: Style,
+    text_style: Style,
+) -> Vec<Line<'static>> {
+    let mut lines = vec![Line::default()];
+    for (key, what) in keys {
+        let hint = Line::from(vec![
+            Span::styled(key, key_style),
+            Span::styled(format!(": {what}"), text_style),
+        ]);
+        let line = lines.last_mut().expect("starts with one line");
+        if line.spans.is_empty() {
+            *line = hint;
+        } else if line.width() + 2 + hint.width() <= width as usize {
+            line.push_span("  ");
+            line.extend(hint);
+        } else {
+            lines.push(hint);
+        }
+    }
+    lines
+}
+
+/// What the view says in place of the QR code once a new device has used the code.
+fn device_lines(step: &DeviceStep, theme: &Theme) -> Option<Vec<Line<'static>>> {
+    let text = Style::default().fg(theme.text);
+    let strong = Style::default().fg(theme.accent).bold();
+    Some(match step {
+        DeviceStep::Unavailable | DeviceStep::Code { .. } => return None,
+        DeviceStep::Starting => vec![Line::styled("Getting a code...", text)],
+        DeviceStep::Asking {
+            number, device, ip, ..
+        } => vec![
+            Line::styled("Allow this device?", strong),
+            Line::from(""),
+            Line::styled(format!("{device} used your code, from {ip}."), text),
+            Line::from(""),
+            Line::styled(number.to_string(), strong),
+            Line::from(""),
+            Line::styled(
+                "Allow it only if your new device shows the same number. It can then type into your sessions.",
+                text,
+            ),
+        ],
+        DeviceStep::Answered { allow, device } =
```

**File**: `src/tui/dialogs/serve/tests.rs` (modified, +4/-2)
```diff
@@ -32,7 +32,7 @@ fn error_state() -> ServeViewState {
     }
 }
 
-fn active_state(mode: ServeMode) -> ServeViewState {
+pub(super) fn active_state(mode: ServeMode) -> ServeViewState {
     ServeViewState::Active {
         mode,
         transport: (mode == ServeMode::Tunnel).then_some(TunnelTransport::Cloudflare),
@@ -64,7 +64,7 @@ fn wait_for_at(view: &mut ServeView, now: Instant, predicate: impl Fn(&ServeView
 }
 
 #[track_caller]
-fn wait_for(view: &mut ServeView, predicate: impl Fn(&ServeView) -> bool) {
+pub(super) fn wait_for(view: &mut ServeView, predicate: impl Fn(&ServeView) -> bool) {
     let deadline = Instant::now() + Duration::from_secs(10);
     while !predicate(view) {
         view.tick();
@@ -377,6 +377,8 @@ fn held_work_leaves_keys_clicks_ticks_and_render_usable() {
             }
             exercise_rx.recv_timeout(Duration::from_secs(10)).unwrap();
             view.tick();
+            // No Daemon answers here, so the link's own QR code stays.
+            wait_for(&mut view, |view| view.device != DeviceStep::Starting);
             assert!(matches!(
                 view.handle_key(KeyEvent::from(
                     code.filter(|_| held == Held::Restart)
```

**File**: `web/src/components/DeviceSignIn.tsx` (modified, +9/-13)
```diff
@@ -116,12 +116,6 @@ function WaitForAllow({
     };
   }, [code]);
 
-  const back = (
-    <button type="button" onClick={onBack} className={`${BUTTON_SECONDARY} mt-6 w-full phone-landscape:mt-3`}>
-      Back
-    </button>
-  );
-
   return (
     <div className="h-(--app-height) flex items-center justify-center bg-surface-900 p-4 safe-area-inset">
       <div
@@ -143,12 +137,9 @@ function WaitForAllow({
             <Spinner /> Signing in…
           </p>
         ) : number === null ? (
-          <>
-            <p className="flex items-center justify-center gap-2">
-              <Spinner /> Checking the code…
-            </p>
-            {back}
-          </>
+          <p className="flex items-center justify-center gap-2">
+            <Spinner /> Checking the code…
+          </p>
         ) : (
           <>
             <h1 className="text-lg font-semibold">Almost there</h1>
@@ -161,9 +152,14 @@ function WaitForAllow({
             <p className="mt-6 flex items-center justify-center gap-2 text-text-secondary phone-landscape:mt-3">
               <Spinner /> Waiting for Allow…
             </p>
-            {back}
           </>
         )}
+        {/* One button for both steps, so it keeps the focus when the number arrives. */}
+        {!error && !finishing && (
+          <button type="button" onClick={onBack} className={`${BUTTON_SECONDARY} mt-6 w-full phone-landscape:mt-3`}>
+            Back
+          </button>
+        )}
       </div>
     </div>
   );
```

---

### Incident Patch 2: `b338c733` (2026-12-27)
**Commit Message**: fix(web): keep a terminal link's address while the terminal resizes (#8083)

* fix(web): keep a terminal link's address while the terminal resizes

Rows on screen were read at the new width before the resized frame came, so a complete URL
could take in the next row.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(web): keep a frame's width only in the view that sizes the pane

A read-only viewer, or one without control, kept the width it asked for though the pane never
had it, so a URL broken at the pane's edge stayed cut after the screen narrowed.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(web): read links at the screen's width once a view loses the pane's size

Another view's resized frame can come before this view hears it lost control, so the width kept
for that frame may be wrong.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(web): forget a frame's width when control of the pane changes hands

Another view may have sized the frame on screen before this view lost
control. The kept width was ignored until control came back, and then cut
a link's address again. A frame from before a change now counts as of
unknown width until the next one c

**File**: `web/src/components/LiveTerminalView.tsx` (modified, +1/-0)
```diff
@@ -701,6 +701,7 @@ export function LiveTerminalView({ session, readOnly, active = true, surface = "
           transport={live.state.transport}
           armAgentClipboard={armAgentClipboard}
           connected={live.state.connected}
+          isOwner={live.state.isOwner}
           active={active}
           reading={live.state.reading}
           sendResize={live.sendResize}
```

**File**: `web/src/components/MobileLiveTerminal.tsx` (modified, +24/-4)
```diff
@@ -65,6 +65,8 @@ export interface MobileLiveTerminalProps {
   /** Arms the parent's gesture-bound clipboard write before an agent selection release crosses the socket. */
   armAgentClipboard?: () => void;
   connected: boolean;
+  /** This view sizes the pane; in any other the pane's width is unknown. */
+  isOwner: boolean;
   active: boolean;
   /** Off the live edge: the capture window is widened and the jump-to-latest button shows. */
   reading: boolean;
@@ -141,6 +143,7 @@ export function MobileLiveTerminal({
   transport,
   armAgentClipboard,
   connected,
+  isOwner,
   active,
   reading,
   sendResize,
@@ -181,6 +184,18 @@ export function MobileLiveTerminal({
   }
   const scrollerRef = useRef<HTMLDivElement>(null);
 
+  // The pane width last sent when each frame came: a resize shows only in a later frame.
+  const [paneCols, setPaneCols] = useState(0);
+  // Another view may have sized a frame that came before control changed hands, so its width is unknown from then on.
+  const [control, setControl] = useState({
+    isOwner,
+    frameBefore: null as LiveFrame | null,
+    frameCols: new WeakMap<LiveFrame, number>(),
+  });
+  if (control.isOwner !== isOwner) setControl({ isOwner, frameBefore: streamFrame, frameCols: new WeakMap() });
+  const { frameBefore, frameCols } = control;
+  if (isOwner && streamFrame && streamFrame !== frameBefore && paneCols > 0 && !frameCols.has(streamFrame))
+    frameCols.set(streamFrame, paneCols);
   // A selection holds the painted frame.
   const absorbExposedHistory = useCallback(
     (held: LiveFrame | null, next: LiveFrame | null) => {
@@ -191,9 +206,12 @@ export function MobileLiveTerminal({
       // A frame too short for the whole prefix (scrollback cleared mid-selection) would refold forever.
       if (older <= 0 || older > nextLines.length) return null;
       const wrapped = (next.wrapped ?? []).filter((i) => i < older).concat((held.wrapped ?? []).map((i) => i + older));
-      return { ...held, lines: nextLines.slice(0, older).concat(heldLines), wrapped };
+      const merged = { ...held, lines: nextLines.slice(0, older).concat(heldLines), wrapped };
+      const cols = frameCols.get(held);
+      if (cols) frameCols.set(merged, cols);
+      return merged;
     },
-    [reading],
+    [reading, frameCols],
   );
   const shiftSelect = useShiftSelection(scrollerRef);
   // Held from a Shift press, so no repaint moves the pressed text before the drag reaches it.
@@ -250,14 +268,15 @@ export function MobileLiveTerminal({
     () => new WeakMap<AnsiSegment[], { cols: number; rows: AnsiSegment[][]; key: string }>(),
   );
   const [runCache] = useState((): WrappedRunCache => new WeakMap());
+  const rowCols = frame ? frameCols.get(frame) : undefined;
   const visual = useMemo(() => {
     const cols = renderCols > 0 ? renderCols : Number.POSITIVE_INFINITY;
     const rows: AnsiSegment[][] = [];
     const lineStartRow: number[] = new Array(lines.length);
     const keys: string[] = new Array(lines.length);
     const source: Array<{ line: number; wrap: number }> = [];
     // Wrapped runs link as one line; a run's rows keep their identity while its lines do.
-    const runs = linkifyWrappedRuns(lines, frame?.wrapped, runCache, cols);
+    const runs = linkifyWrappedRuns(lines, frame?.wrapped, runCache, rowCols || cols);
     for (let i = 0; i < lines.length; i++) {
       const line = lines[i]!;
       const run = runs.get(i);
@@ -277,7 +296,7 @@ export function MobileLiveTerminal({
     }
     const screenStart = Math.max(0, lines.length - (frame?.rows ?? 0));
     return { keys, rows, lineStartRow, source, screenStart };
-  }, [lines, frame?.rows, frame?.wrapped, renderCols, wrapCache, runCache]);
+  }, [lines, frame?.rows, frame?.wrapped, rowCols, renderCols, wrapCache, runCache]);
   const screenRows = frame?.rows ?? 0;
   const spacerLines = Math.max(0, (frame?.history ?? 0) - Math.max(0, lines.length - screenRows));
   // A full-screen mouse app's scrollback is not capturable: no spacer, no native scroll, wheels go to the app.
@@ -652,6 +671,7 @@ export function MobileLiveTerminal({
       if (cols < 20 || rows < 5) return;
       rowsRef.current = rows;
       setRenderCols(cols);
+      setPaneCols(cols);
       sendResize(cols, rows);
       if (!readingRef.current) setWindow(rows * LIVE_WINDOW_SCREENS);
     };
```

**File**: `web/src/components/__tests__/MobileLiveTerminal.wrappedLinks.test.tsx` (modified, +41/-1)
```diff
@@ -8,12 +8,14 @@ vi.mock("../../hooks/useWebSettings", () => ({
   useWebSettings: () => ({ settings: { mobileFontSize: 14, desktopFontSize: 14 }, update: vi.fn() }),
 }));
 
-stubElementSize({ clientWidth: () => 240, clientHeight: () => 600 });
+let width = 240;
+stubElementSize({ clientWidth: () => width, clientHeight: () => 600 });
 const observers = installResizeObserver();
 
 beforeEach(() => {
   vi.useFakeTimers();
   observers.clear();
+  width = 240;
 });
 afterEach(() => vi.useRealTimers());
 
@@ -55,3 +57,41 @@ it("links a URL Claude Code broke in its prompt, the cursor's row included", ()
     ["end", href],
   ]);
 });
+
+it("joins a broken URL at the screen's width in a view that does not size the pane", () => {
+  const lines = ["see https://example.com/abcd", "  end", "$ "];
+  width = 480;
+  const view = renderLiveTerminal({ frame: linesFrame(lines, { rows: 3 }), isOwner: false });
+  observers.settle();
+  width = 240;
+  observers.settle();
+  const anchors = [...view.container.querySelectorAll("a")];
+  expect(anchors.map((a) => a.getAttribute("href"))).toEqual(Array(2).fill("https://example.com/abcdend"));
+});
+
+it("uses the screen's width for a frame from before the view lost the pane's size, also once it has it again", () => {
+  width = 480;
+  const view = renderLiveTerminal({ frame: linesFrame(["$ "], { rows: 3 }) });
+  observers.settle();
+  // Another view takes the size, and its resized frame comes before this view hears of it.
+  const frame = linesFrame(["see https://example.com/abcd", "  end", "$ "], { rows: 3 });
+  view.rerenderWith({ frame });
+  view.rerenderWith({ frame, isOwner: false });
+  width = 240;
+  observers.settle();
+  const hrefs = () => [...view.container.querySelectorAll("a")].map((a) => a.getAttribute("href"));
+  expect(hrefs()).toEqual(Array(2).fill("https://example.com/abcdend"));
+  view.rerenderWith({ frame, isOwner: true });
+  expect(hrefs()).toEqual(Array(2).fill("https://example.com/abcdend"));
+});
+
+it("keeps the target of a URL while a narrower screen still shows the wider frame's rows", () => {
+  const lines = ["see https://example.com/abcd", "  run the tests next", "$ "];
+  width = 480;
+  const view = renderLiveTerminal({ frame: linesFrame(lines, { rows: 3 }) });
+  observers.settle();
+  width = 240;
+  observers.settle();
+  const anchors = [...view.container.querySelectorAll("a")];
+  expect(anchors.map((a) => a.getAttribute("href"))).toEqual(["https://example.com/abcd"]);
+});
```

**File**: `web/src/components/__tests__/liveTerminalHarness.tsx` (modified, +1/-0)
```diff
@@ -41,6 +41,7 @@ export function liveProps(over: Partial<MobileLiveTerminalProps> = {}): MobileLi
     frame: liveFrame(),
     readOnly: false,
     connected: true,
+    isOwner: true,
     active: true,
     reading: false,
     sendResize: vi.fn(),
```

---

### Incident Patch 3: `697921f5` (2026-12-27)
**Commit Message**: fix(speech): keep My words right after a slow answer (#8068)

* fix(speech): keep My words right after a slow answer

- A deadline that passes while the answer is read is no longer taken for a Daemon without My words.
- A delete without an answer reads the list again, and offers Undo if the word is gone.
- A draft holds only the fields typed in, so it cannot bring back what a save changed meanwhile.
- The two focus-only tests move to the browser suite, and the queue test waits until Undo is offered.
- The API docs name the limits of the list.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(speech): keep removing the Speech connection working in Safari

- Know a body that is not JSON by the error's name: Safari's error for an empty answer looked like a lost connection.
- Keep the code of a refusal whose body breaks off.
- Look in the list after any change to My words without an answer, not only a delete, and wait 5 seconds for it.
- A word whose capitals changed elsewhere does not count as deleted.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(speech): judge a My words save without an answer as the Daemon does

- A rename counts as saved only once the old wor

**File**: `docs/api.md` (modified, +1/-1)
```diff
@@ -203,7 +203,7 @@ response carries the sign-in. All of it answers `403` in CityHall mode.
 | `PUT /api/speech` | Body `{"provider": "own" \| "openai" \| "elevenlabs" \| "xai", "address"?, "model"?, "sign_in"?}`. `sign_in` is `{"kind": "none"}`, `{"kind": "key", "key"}`, `{"kind": "basic", "user", "password"}` or `{"kind": "header", "name", "value"}`; without it the saved one is kept while provider and address stay the same. An address needs no scheme, port or `/v1`. The connection is tested and saved only when it works: `{"connection", "seconds"}`. Needs an elevated session and a read-write Daemon. |
 | `DELETE /api/speech` | Forgets the connection and its sign-in (`204`). Same requirements as `PUT`. |
 | `GET /api/speech/words` | My words, newest first: `{"words": [{"word", "heard"}], "hinted"}`. `heard` lists what is always replaced by `word`. They apply only to the user's own server: the `hinted` words used last, up to 50 of them and 400 characters, go along as hints, and the replacements run on every answer, in any case and as whole words; Korean letters may follow, and in Chinese, Japanese, Thai and other scripts without spaces between words they run anywhere. A list that cannot be read is skipped, and the text comes back as heard. A cloud provider gets none of it; a plugin page the user dictates into gets the text with the replacements. Refused on a read-only Daemon. |
-| `PUT /api/speech/words` | Body `{"word", "heard"?, "replaces"?}` adds a word, or edits the one named by `replaces`. `heard` is the whole list of texts to replace: without it, as with `[]`, none are kept. Answers like `GET`. `400` with a `message` when the word is already in the list, another word already replaces it or the same text, it would replace another word in the list, the word named by `replaces` is gone, or the list is full. Needs a read-write Daemon. |
+| `PUT /api/speech/words` | Body `{"word", "heard"?, "replaces"?}` adds a word, or edits the one named by `replaces`. `heard` is the whole list of texts to replace: without it, as with `[]`, none are kept. Answers like `GET`. `400` with a `message` when the word is already in the list, another word already replaces it or the same text, it would replace another word in the list, the word named by `replaces` is gone, or a limit is passed: 1,000 words, 20 texts per word, 50 characters each. Needs a read-write Daemon. |
 | `DELETE /api/speech/words` | Body `{"word"}`. Answers like `GET`. Same requirement as `PUT`. |
 | `POST /api/speech/transcriptions` | The body is a WAV file of at most 10 MB. `AoE-Speech-Hints` may carry words to expect, one per line, percent-encoded; the Daemon puts My words before them and common developer words such as worktree and rebase after them. `AoE-Speech-Provider` may name the `provider` the recording began with; once another one is connected, the request is refused with `speech_changed` and no sound leaves the Daemon. Answers `{"text"}`. Nothing of the recording, the hints or the text is stored or logged, apart from when one of My words was last used. Refused on a read-only Daemon. |
 
```

**File**: `web/src/components/MyWords.tsx` (modified, +9/-12)
```diff
@@ -3,6 +3,7 @@ import { Plus, Search } from "lucide-react";
 
 import { useBusy } from "../hooks/useBusy";
 import {
+  cleanSpeechWord,
   deleteSpeechWord,
   explainSpeech,
   fetchSpeechWords,
@@ -35,13 +36,13 @@ const contains = (text: string, part: string) => text.toLowerCase().includes(par
 /** Where the user was when the answer came: `gone` once the form was closed, `elsewhere` with the focus outside it. */
 type Left = "here" | "elsewhere" | "gone";
 
-/** What is typed in a row that is not saved yet. */
-type Draft = { word: string; heard: string };
+/** What is typed in a row that is not saved yet: only the fields typed in, since a save can still change the others. */
+type Draft = { word?: string; heard?: string };
 
 function Edit({
   entry,
   isNew,
-  draft = { word: entry.word, heard: entry.heard.join(", ") },
+  draft,
   onType,
   onSaved,
   onDeleted,
@@ -57,7 +58,7 @@ function Edit({
   onRestored: (list: SpeechWords) => void;
   onCancel: () => void;
 }) {
-  const { word, heard } = draft;
+  const { word = entry.word, heard = entry.heard.join(", ") } = draft ?? {};
   const [busy, setBusy] = useBusy();
   const [error, setError] = useState<string | null>(null);
   const first = useRef<HTMLInputElement>(null);
@@ -90,7 +91,7 @@ function Edit({
     const texts = untouched ? entry.heard : heard.split(/[,，、､،]/).filter((text) => text.trim());
     const result = await saveSpeechWord({ word, heard: texts }, isNew ? undefined : entry.word);
     setBusy(false);
-    if (result.ok) onSaved(result, left(), word.trim().replace(/\s+/g, " "));
+    if (result.ok) onSaved(result, left(), cleanSpeechWord(word));
     else refused(explainSpeech(result));
   };
   const remove = async () => {
@@ -129,7 +130,7 @@ function Edit({
               autoCapitalize="off"
               autoCorrect="off"
               spellCheck={false}
-              onChange={(e) => onType({ word: e.target.value, heard })}
+              onChange={(e) => onType({ ...draft, word: e.target.value })}
             />
           </label>
           <label>
@@ -141,7 +142,7 @@ function Edit({
               autoCapitalize="off"
               autoCorrect="off"
               spellCheck={false}
-              onChange={(e) => onType({ word, heard: e.target.value })}
+              onChange={(e) => onType({ ...draft, heard: e.target.value })}
             />
           </label>
         </div>
@@ -219,11 +220,7 @@ function List({ list, onChange }: { list: SpeechWords; onChange: (list: SpeechWo
   /** Takes what was typed since a word was sent to the name it was saved under. */
   const follow = (word: string) => {
     const from = added?.word ?? editing ?? typed;
-    setDrafts(({ [key]: draft, ...rest }) => ({
-      ...rest,
-      // A draft begun after Cancel still has the old name, and saving it would undo the rename.
-      [`edit ${word}`]: draft?.word === from ? { ...draft, word } : draft,
-    }));
+    setDrafts(({ [key]: draft, ...rest }) => ({ ...rest, [`edit ${word}`]: draft }));
     setOpen((now) => {
       if (now && "word" in now) return now.word === editing ? { ...now, word } : now;
       return now && (now.added ?? now.adding) === from ? { ...now, added: word } : now;
```

**File**: `web/src/components/__tests__/MyWords.test.tsx` (modified, +92/-29)
```diff
@@ -174,17 +174,17 @@ it("sends a change once the one before it is answered, so the newest list stays"
     http.delete("*/api/speech/words", () => HttpResponse.json({ words: [nginx], hinted: 1 })),
     http.put("*/api/speech/words", () => new Promise<Response>((resolve) => waiting.push(resolve))),
   );
-  let undo: () => unknown = () => {};
+  let undo: (() => unknown) | undefined;
   toastBus.handler = { error: vi.fn(), info: vi.fn(), infoAction: (_, __, act) => ((undo = act), () => {}) };
   render(<MyWords />);
   fireEvent.click(await screen.findByRole("button", { name: "Edit merge" }));
   fireEvent.click(screen.getByRole("button", { name: "Delete" }));
-  await waitFor(() => expect(rows()).toEqual(["Edit nginx"]));
+  await waitFor(() => expect(undo).toBeDefined());
 
   const fetched = vi.spyOn(window, "fetch");
   fireEvent.click(screen.getByRole("button", { name: "Edit nginx" }));
   fireEvent.click(screen.getByRole("button", { name: "Save" }));
-  undo();
+  undo!();
   await waitFor(() => expect(waiting).toHaveLength(1));
   // Undo asked too, but its request waits.
   expect(fetched).toHaveBeenCalledOnce();
@@ -282,6 +282,14 @@ it.each([
   expect(await screen.findByText(message)).toBeTruthy();
 });
 
+it("does not take a deadline that passes within the answer for an older Daemon", async () => {
+  const late = new DOMException("The body took too long.", "TimeoutError");
+  const cut = new Response(new ReadableStream({ pull: (body) => body.error(late) }));
+  vi.spyOn(window, "fetch").mockResolvedValueOnce(cut);
+  render(<MyWords />);
+  expect(await screen.findByText("Could not reach the Daemon.")).toBeTruthy();
+});
+
 /** Answers each change only when the test says so. */
 const slowly = (sent: unknown[] = []) => {
   const waiting: ((answer: Response) => void)[] = [];
@@ -321,25 +329,6 @@ it("goes on as an edit when a word is added while its form is open again", async
   expect(sent.at(-1)).toEqual({ word: "zsh", heard: ["z shell"], replaces: "zsh" });
 });
 
-it("leaves the focus where the user put it while a change was on its way", async () => {
-  const words = ["merge", "nginx"].map((word) => ({ word, heard: [] as string[] }));
-  server.use(listed(...words));
-  const answer = slowly();
-  render(<MyWords />);
-  for (const [button, left] of [
-    ["Save", words],
-    ["Delete", words.slice(1)],
-  ] as const) {
-    fireEvent.click(await screen.findByRole("button", { name: "Edit merge" }));
-    press(button);
-    const filter = screen.getByRole("button", { name: /^Replacing/ });
-    filter.focus();
-    await answer(...left);
-    await waitFor(() => expect(screen.queryByLabelText("Word")).toBeNull());
-    expect(document.activeElement).toBe(filter);
-  }
-});
-
 it("keeps an open row under Replacing when an earlier save takes its last replacement", async () => {
   const words = [
     { word: "merge", heard: ["murge, twice"] },
@@ -391,13 +380,6 @@ it("shows a change that is answered after the list was closed and opened again,
   await waitFor(() => expect(rows()).toEqual(["Edit merge", "Edit nginx"]));
 });
 
-it("moves the focus to the first new row on Show all", async () => {
-  server.use(listed(...Array.from({ length: 14 }, (_, n) => ({ word: `term${n + 10}`, heard: [] }))));
-  render(<MyWords />);
-  fireEvent.click(await screen.findByRole("button", { name: "Show all 14" }));
-  expect(document.activeElement).toBe(screen.getByRole("button", { name: "Edit term22" }));
-});
-
 it("gives up on a change without an answer, and lets the next one through", async () => {
   const words = [{ word: "merge", heard: [] }];
   server.use(listed(...words));
@@ -406,6 +388,7 @@ it("gives up on a change without an answer, and lets the next one through", asyn
   fireEvent.click(await screen.findByRole("button", { name: "Edit merge" }));
   const deadline = new AbortController();
   vi.spyOn(AbortSignal, "timeout").mockReturnValueOnce(deadline.signal);
+  fireEvent.change(heardField(), { target: { value: "murge" } });
   press("Save");
   await screen.findByRole("group");
   await waitFor(() => expect(AbortSignal.timeout).toHaveBeenCalled());
@@ -415,3 +398,83 @@ it("gives up on a change without an answer, and lets the next one through", asyn
   await answer(...words);
   await waitFor(() => expect(screen.queryByLabelText("Word")).toBeNull());
 });
+
+it("keeps what a save changed when only the word was typed before its answer", async () => {
+  const nginx = { word: "nginx", heard: [] };
+  const sent: unknown[] = [];
+  server.use(listed({ word: "merge", heard: [] }, nginx));
+  const answer = slowly(sent);
+  render(<MyWords />);
+  fireEvent.click(await screen.findByRole("button", { name: "Edit merge" }));
+  fireEvent.change(heardField(), { target: { value: "murge" } });
+  press("Save");
+  press("Edit nginx");
+  press("Edit merge");
+  press("Cancel");
+  press("Edit merge");
+  fireEvent.change(screen.getByLabelText("Word"), { target: { value: "Merge" } });
+  await answer({ 
```

**File**: `web/src/lib/api.test.ts` (modified, +35/-0)
```diff
@@ -2184,3 +2184,38 @@ describe("closing a home tab after another page started a newer shell with its n
     vi.restoreAllMocks();
   });
 });
+
+it("takes an empty answer for a removed Speech connection, in Safari too", async () => {
+  const empty = new Response(null, { status: 204 });
+  // Safari's error for a body that is not JSON.
+  empty.json = () => Promise.reject(new DOMException("", "SyntaxError"));
+  fetchSpy.mockResolvedValueOnce(empty);
+  expect(await api.forgetSpeech()).toEqual({ ok: true });
+});
+
+it("keeps the code of a Speech refusal whose body breaks off", async () => {
+  const cut = new ReadableStream({ pull: (body) => body.error(new TypeError("network error")) });
+  fetchSpy.mockResolvedValueOnce(new Response(cut, { status: 409, headers: { "AoE-Error-Code": "speech_changed" } }));
+  expect(await api.transcribeSpeech(new Blob(), [], "own")).toMatchObject({ ok: false, code: "speech_changed" });
+});
+
+const speechWord = (word: string, ...heard: string[]) => ({ word, heard });
+it.each([
+  ["a rename that another word stood in for", ["beta"], "alpha", [["alpha"], ["beta"]], false],
+  ["a rename that went through", ["beta"], "alpha", [["beta"]], true],
+  ["a rename in capitals only", ["Alpha"], "alpha", [["Alpha"]], true],
+  ["texts the Daemon keeps apart", ["odos", "ΟΔΟΣ", "οδος"], undefined, [["odos", "ΟΔΟΣ", "οδος"]], true],
+  ["spaces as the Daemon counts them", ["a\u0085b", "\uFEFFc"], undefined, [["a b", "\uFEFFc"]], true],
+] as const)("judges a save of My words without an answer by the list: %s", async (_, sent, replaces, list, ok) => {
+  fetchSpy.mockRejectedValueOnce(new TypeError("network error"));
+  const words = list.map(([word, ...heard]) => speechWord(word, ...heard));
+  fetchSpy.mockResolvedValueOnce(json({ words, hinted: words.length }));
+  const [word, ...heard] = sent;
+  expect((await api.saveSpeechWord(speechWord(word, ...heard), replaces)).ok).toBe(ok);
+});
+
+it("counts a delete without an answer as done while a word the Daemon keeps apart is left", async () => {
+  fetchSpy.mockRejectedValueOnce(new TypeError("network error"));
+  fetchSpy.mockResolvedValueOnce(json({ words: [speechWord("ΟΔΟΣ")], hinted: 1 }));
+  expect((await api.deleteSpeechWord("οδος")).ok).toBe(true);
+});
```

**File**: `web/src/lib/api.ts` (modified, +39/-6)
```diff
@@ -5036,20 +5036,45 @@ async function askWords(init: RequestInit): Promise<({ ok: true } & SpeechWords)
 
 let lastAsked: Promise<unknown> = Promise.resolve();
 /** One at a time: each answer is the whole list, so a late one would bring an old list back. */
-function askWordsInTurn(init: RequestInit) {
+function askWordsInTurn(init: RequestInit, deadline = SETUP_REQUEST_TIMEOUT_MS) {
   // With a deadline, so that one without an answer cannot hold back the rest.
-  const asked = lastAsked.then(() => askWords({ ...init, signal: AbortSignal.timeout(SETUP_REQUEST_TIMEOUT_MS) }));
+  const asked = lastAsked.then(() => askWords({ ...init, signal: AbortSignal.timeout(deadline) }));
   lastAsked = asked;
   return asked;
 }
 
 export const fetchSpeechWords = () => askWordsInTurn({});
 
+/** Without an answer a change may still be saved, so `saved` looks for it in the list. */
+async function changeWords(init: RequestInit, saved: (words: SpeechWord[]) => boolean) {
+  const answer = await askWordsInTurn(init);
+  if (answer.ok || answer.code !== null) return answer;
+  // Shorter, since the user has waited for one deadline already.
+  const now = await askWordsInTurn({}, 5_000);
+  return now.ok && saved(now.words) ? now : answer;
+}
+
+/** Letter by letter, as the Daemon does: a whole word would turn a final Σ into another letter. */
+const lower = (text: string) => Array.from(text, (letter) => letter.toLowerCase()).join("");
+const sameText = (a: string, b: string) => lower(a) === lower(b);
+
+/** Spaces as the Daemon keeps them. `\s` differs from it in U+0085 and U+FEFF. */
+export const cleanSpeechWord = (text: string) => text.replace(/\p{White_Space}+/gu, " ").replace(/^ | $/g, "");
+
 /** `replaces` is the word as it was before an edit. */
 export const saveSpeechWord = (entry: SpeechWord, replaces?: string) =>
-  askWordsInTurn(jsonInit("PUT", { ...entry, replaces }));
+  changeWords(jsonInit("PUT", { ...entry, replaces }), (words) => {
+    // The Daemon drops extra spaces, repeats and the word itself.
+    const word = cleanSpeechWord(entry.word);
+    const heard = entry.heard.map(cleanSpeechWord).filter((text) => text !== word);
+    const kept = heard.filter((text, index) => heard.findIndex((other) => sameText(other, text)) === index);
+    // The new name can also be another word of the list, and then the rename was not saved.
+    if (replaces && !sameText(replaces, word) && words.some((known) => sameText(known.word, replaces))) return false;
+    return words.some((known) => known.word === word && known.heard.join("\n") === kept.join("\n"));
+  });
 
-export const deleteSpeechWord = (word: string) => askWordsInTurn(jsonInit("DELETE", { word }));
+export const deleteSpeechWord = (word: string) =>
+  changeWords(jsonInit("DELETE", { word }), (words) => !words.some((known) => sameText(known.word, word)));
 
 export type SpeechText = { ok: true; text: string } | SpeechRefusal;
 
@@ -5082,9 +5107,17 @@ export function transcribeSpeech(wav: Blob, hints: string[], provider: string):
 async function askSpeech<T>(url: string, init: RequestInit): Promise<({ ok: true } & T) | SpeechRefusal> {
   try {
     const reply = await fetch(url, init);
-    const payload = ((await reply.json().catch(() => null)) as Payload | null) ?? {};
+    const body = await reply.json().catch((error: Error) => {
+      // By name, since Safari's error for a body that is not JSON is no `SyntaxError` object.
+      if (error.name === "SyntaxError" || !reply.ok) return null;
+      // The deadline passed or the connection broke while the body was read.
+      throw error;
+    });
+    const payload = (body as Payload | null) ?? {};
     if (reply.ok) return { ok: true, ...(payload as unknown as T) };
-    const code = reply.headers.get("aoe-error-code") ?? stringField(payload, "error") ?? null;
+    // A 4xx is a refusal, whatever became of its body. A 5xx can come from a proxy after the Daemon did the work.
+    const unnamed = reply.status < 500 ? "refused" : null;
+    const code = reply.headers.get("aoe-error-code") ?? stringField(payload, "error") ?? unnamed;
     return { ok: false, code, message: stringField(payload, "message") ?? null };
   } catch {
     return { ok: false, code: null, message: null };
```

**File**: `web/tests/my-words.spec.ts` (modified, +28/-1)
```diff
@@ -1,10 +1,14 @@
+import type { Route } from "@playwright/test";
 import { test, expect } from "./helpers/mockedTest";
 
-test("a refused word keeps the focus in its form, and Escape closes only the form", async ({ page }) => {
+test.beforeEach(async ({ page }) => {
   const connection = { provider: "own", address: "http://my-desktop:8090", model: "asr", signed_in: false };
   await page.route("**/api/speech", (r) =>
     r.fulfill({ json: { connection: { ...connection, live_drafts: true }, local_server: null, cloud_providers: [] } }),
   );
+});
+
+test("a refused word keeps the focus in its form, and Escape closes only the form", async ({ page }) => {
   const message = "“pool request” is already replaced by “pull request”";
   await page.route("**/api/speech/words", (r) =>
     r.request().method() === "GET"
@@ -23,3 +27,26 @@ test("a refused word keeps the focus in its form, and Escape closes only the for
   await expect(row).toBeFocused();
   await expect(page).toHaveURL(/\/settings\/speech$/);
 });
+
+test("a late answer leaves the focus where the user put it, and Show all moves it to the first new row", async ({
+  page,
+}) => {
+  let words = Array.from({ length: 14 }, (_, n) => ({ word: `term${n + 10}`, heard: [] }));
+  const waiting: Route[] = [];
+  const answer = (r: Route) => r.fulfill({ json: { words, hinted: words.length } });
+  await page.route("**/api/speech/words", (r) => (r.request().method() === "GET" ? answer(r) : void waiting.push(r)));
+  await page.goto("/settings/speech");
+  const filter = page.getByRole("button", { name: /^Replacing/ });
+  for (const change of ["Save", "Delete"]) {
+    await page.getByRole("button", { name: "Edit term10" }).click();
+    await page.getByRole("button", { name: change, exact: true }).click();
+    await expect.poll(() => waiting.length).toBe(1);
+    await filter.focus();
+    if (change === "Delete") words = words.slice(1);
+    await answer(waiting.pop()!);
+    await expect(page.getByLabel("Word", { exact: true })).toHaveCount(0);
+    await expect(filter).toBeFocused();
+  }
+  await page.getByRole("button", { name: "Show all 13" }).click();
+  await expect(page.getByRole("button", { name: "Edit term23" })).toBeFocused();
+});
```

#### Recent Merged Pull Requests:
- **PR #8250** (closed): feat(docker): let a takeover with another command declare its sandbox login argv (@Seluj78)
- **PR #8230** (2026-12-27): test(web): wait for the drop marker before releasing a dragged tab (@njbrake)
- **PR #8227** (2026-12-27): fix(web): wrap compact sidebar counts at larger text sizes (@jerome-benoit)
- **PR #8226** (2026-12-27): fix(web): preserve keyboard focus when closing sidebar (@jerome-benoit)
- **PR #8220** (2026-12-27): fix(web): retain prompts with unknown fallback delivery (@jerome-benoit)
- **PR #8219** (2026-12-27): test(web): keep a cancelled tab drag from clicking the tab (@njbrake)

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

## X. tui): show a one-time code for a new device

**RULE**:
When implementing operations in `docs/api.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in agent-of-empires/agent-of-empires. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `86f4feb3`: tui): show a one-time code for a new device. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/api.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
## Device sign-in

A new device signs in with a one-time code that a signed-in browser or the TUI shows; see
[Adding a device](guides/web-dashboard.md#authentication). It calls these two routes without any
credentials. `device_binding_secret` is 32 random bytes in base64url that the device makes and keeps:
the code, and then the login, work only with it.

| Endpoint | Description |
| --- | --- |
| `POST /api/login/device/claim` | Body `{"code", "device_binding_secret"}`. Ties the code to this device: `{"number"}`, which the person compares on both devices. The same device may claim again until Allow and gets the same number; no other device can. |
| `POST /api/login/device/collect` | Body `{"code", "device_binding_secret", "finish"?}`. `202` `{"ok": false}` while the code waits for Allow, then `200` `{"ok": true}`. Only `"finish": true` signs the device in and sets the login cookie; without it the answer just says whether it may. |

Each step has its own time limit:

| Step | Limit |
| --- | --- |
| Claim | 2 minutes after the code was made |
| Allow | 2 minutes after the first claim |
| Collect | What is left of those 2 minutes after Allow, at least 30 seconds |
| Collect again, w
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `86f4feb3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
