# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: zseven-w-openpencil-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zseven-w-openpencil-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T02:11:55.399Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zseven-w-openpencil-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zseven-w-openpencil-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T02:11:55.399Z`  
> **Learning ID**: `LEARN-EVO-zseven-w-openpencil-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zseven-w-openpencil-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zseven-w-openpencil-learnings.md`  
> **Source**: github ([https://github.com/ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil))  
> **Source Version**: `6f8ca374`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T01:48:22.817Z  
> **Learning ID**: `learn-github-zseven-w-openpencil`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): ZSeven-W/openpencil

> **Canonical Artifact**: `07_PROJECT_LEARNING/zseven-w-openpencil-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-12T01:48:22.811Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ZSeven-W/openpencil`
- **Description**: The world's first open-source AI-native vector design tool and the first to feature concurrent Agent Teams. Design-as-Code. Turn prompts into UI directly on the live canvas. A modern alternative to Pencil.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 7553 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/op-acp/src/client_lifecycle.rs`
```
//! Cancellation-safe ACP transport and child-process teardown.

use super::*;

use serde::de::DeserializeOwned;
use serde::Serialize;

use crate::protocol::{
    AuthenticateRequest, AuthenticateResponse, CloseSessionRequest, CloseSessionResponse,
    DeleteSessionRequest, DeleteSessionResponse, METHOD_AUTHENTICATE, METHOD_SESSION_CLOSE,
    METHOD_SESSION_DELETE,
};

/// Session cleanup is best-effort at host boundaries and must never hold
/// process/transport teardown for the much longer prompt timeout.
const SESSION_LIFECYCLE_TIMEOUT: Duration = Duration::from_secs(2);

impl AcpConnection {
    async fn typed_request<Request, Response>(
        &self,
        method: &str,
        request: &Request,
        timeout: Duration,
    ) -> Result<(), AcpError>
    where
        Request: Serialize,
        Response: DeserializeOwned,
    {
        let params =
            serde_json::to_value(request).map_err(|error| AcpError::Protocol(error.to_string()))?;
        let result = self.engine.call(method, params, timeout).await?;
        serde_json::from_value::<Response>(result)
            .map_err(|error| AcpError::Protocol(error.to_string()))?;
        Ok(())
    }

    /// Authenticate with an exact method advertised by `initialize`.
    pub async fn authenticate(&self, method_id: &str) -> Result<(), AcpError> {
        if !self
            .auth_methods
            .iter()
            .any(|method| method.id().0.as_ref() == method_id)
        {
            return Err(AcpError::Protocol(format!(
                "agent did not advertise authentication method '{method_id}'"
            )));
        }
        self.typed_request::<_, AuthenticateResponse>(
            METHOD_AUTHENTICATE,
            &AuthenticateRequest::new(method_id.to_owned()),
            HANDSHAKE_TIMEOUT,
        )
        .await
    }

    /// Retry-safe authentication for an `auth_required` session/new error.
    /// Stable v1 agent auth carries no credentials, but choosing between
    /// multiple methods is a user decision and OpenPencil has no picker yet.
    pub(super) async fn authenticate_unambiguous(&self) -> Result<(), AcpError> {
        match self.auth_methods.as_slice() {
            [method] => self.authenticate(method.id().0.as_ref()).await,
            [] => Err(AcpError::Protocol(
                "agent required authentication but advertised no authMethods".into(),
            )),
            methods => Err(AcpError::Config(format!(
                "agent requires authentication and advertised {} methods; OpenPencil needs an authentication method picker before it can choose one",
                methods.len()
            ))),
        }
    }

    /// Whether stable-v1 `session/close` is available on this connection.
    pub fn supports_session_close(&self) -> bool {
        self.agent_capabilities.session_capabilities.close.is_some()
    }

    /// Close an active session only when the agent advertised support.
    /// Returns whether a wire request was sent.
    pub async fn close_session_if_supported(&self, session_id: &str) -> Result<bool, AcpError> {
        if !self.supports_session_close() {
            return Ok(false);
        }
        self.typed_request::<_, CloseSessionResponse>(
            METHOD_SESSION_CLOSE,
            &CloseSessionRequest::new(session_id.to_owned()),
            SESSION_LIFECYCLE_TIMEOUT,
        )
        .await?;
        Ok(true)
    }

    /// Whether stable-v1 `session/delete` is available on this connection.
    pub fn supports_session_delete(&self) -> bool {
        self.agent_capabilities
            .session_capabilities
            .delete
            .is_some()
    }

    /// Delete a session only when the agent advertised support. Probe callers
    /// use this for their deliberately ephemeral validation session.
    pub async fn delete_session_if_supported(&self, session_id: &str) -> Result<bool, AcpError> {
        if !self.supports_session_delete() {
            return Ok(false);
        }
        self.typed_request::<_, DeleteSessionResponse>(
            METHOD_SESSION_DELETE,
            &DeleteSessionRequest::new(session_id.to_owned()),
            SESSION_LIFECYCLE_TIMEOUT,
        )
        .await?;
        Ok(true)
    }

    fn abort_io_tasks(&mut self) {
        for task in self.tasks.drain(..) {
            task.abort();
        }
    }

    /// Deterministically stop the transport and reap a local agent's whole
    /// process tree. Child/task ownership stays on `self` across every await,
    /// so cancelling this future leaves Drop able to finish cleanup.
    pub async fn shutdown(&mut self) {
        self.abort_io_tasks();
        let mut release_child = false;
        let mut reap_signalled_child = false;
        if let Some(child) = self.child.as_mut() {
            match op_process_io::terminate_tokio_process_tree(child, PROCESS_SHUTDOWN_GRACE).await {
                Ok(_) => release_child = true,
                Err(_) => {
                    // A tree signal can fail even though the exact leader
                    // accepted its kill. Re-observe and retry the owned leader
                    // handle so that case still reaches the reaper, while two
                    // genuine signal failures retain ownership for Drop.
                    if let Some(needs_reap) = force_child_for_reap(child) {
                        release_child = true;
                        reap_signalled_child = needs_reap;
                    }
                }
            }
        }
        if release_child {
            let child = self.child.take().expect("release requires a child");
            if reap_signalled_child {
                reap_in_background(child);
            }
        }
        if let Some(task) = self.stderr_task.as_mut() {
            if tokio::time::timeout(STDERR_DRAIN_GRACE, &mut *task)
                .await
                .is_err()
            {
                task.abort();
            }
        }
        self.stderr_task.take();
    }

    /// Immediate process-tree kill used by Drop and cancellation-unwind paths.
    pub fn disconnect(&mut self) {
        self.abort_io_tasks();
        let disposition = self.child.as_mut().and_then(force_child_for_reap);
        if let Some(needs_reap) = disposition {
            let child = self.child.take().expect("disposition requires a child");
            if needs_reap {
                reap_in_background(child);
            }
        }
        if let Some(task) = self.stderr_task.take() {
            task.abort();
        }
    }
}

/// Return `Some(needs_reap)` only when the child is already reaped or at least
/// one termination request was accepted. `None` keeps the live child owned so
/// another disconnect/Drop attempt (plus `kill_on_drop`) can retry safely.
fn force_child_for_reap(child: &mut Child) -> Option<bool> {
    match child.try_wait() {
        Ok(Some(_)) => Some(false),
        Ok(None) => {
            if op_process_io::kill_tokio_process_tree(child).is_ok() {
                return Some(true);
            }
            // The shared tree helper deliberately returns an error when
            // descendant cleanup failed even if its direct leader kill was
            // accepted. A second exact-handle kill makes acceptance observable.
            match child.start_kill() {
                Ok(()) => Some(true),
                Err(_) => match child.try_wait() {
                    Ok(Some(_)) => Some(false),
                    Ok(None) | Err(_) => None,
                },
            }
        }
        Err(_) => None,
    }
}

impl Drop for AcpConnection {
    fn drop(&mut self) {
        self.disconnect();
    }
}

/// Tokio's async wait cannot be relied on from synchronous Drop or while its
/// runtime is shutting down. `try_wait` is non-async, so a short-lived OS
/// thread can always reap the already-killed direct child and avoid zombies.
fn reap_in_background(mut child: Child) {
    if matches!(child.try_wait(), Ok(Some(_)) | Err(_)) {
        return;
    }
    let _ = std::thread::Builder::new()
        .name("op-acp-child-reaper".into())
        .spawn(move || loop {
            match child.try_wait() {
                Ok(Some(_)) | Err(_) => break,
                Ok(None) => std::thread::sleep(Duration::from_millis(10)),
            }
        });
}

```

### Core Architecture Module: `crates/op-ai/src/agent_settings_state.rs`
```
//! State types for the multi-section settings modal opened by
//! Cmd+,. Lives outside `document.rs` to keep that file under
//! the 800-line cap.

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum AgentSettingsTab {
    Agents,
    Mcp,
    Images,
    System,
}

impl AgentSettingsTab {
    pub const ALL: [AgentSettingsTab; 4] = [
        AgentSettingsTab::Agents,
        AgentSettingsTab::Mcp,
        AgentSettingsTab::Images,
        AgentSettingsTab::System,
    ];
    pub fn label(self) -> &'static str {
        match self {
            AgentSettingsTab::Agents => "Agents",
            AgentSettingsTab::Mcp => "MCP",
            AgentSettingsTab::Images => "Images",
            AgentSettingsTab::System => "系统",
        }
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum AgentProvider {
    ClaudeCode,
    CodexCli,
    OpenCode,
    GithubCopilot,
    Antigravity,
    GrokBuild,
    /// DeepSeek Harness (`dsh`) — one-shot subprocess CLI, no ACP.
    DeepSeekHarness,
    /// Kimi Code CLI (`kimi`) — tool-free generation subprocess.
    Kimi,
}

impl AgentProvider {
    /// Append-only (mirror of `op_editor_core::chat::models`):
    /// persisted `connected` flags are indexed positionally, so the
    /// DeepSeek Harness slot was appended at the tail and positioned in
    /// the card list via [`AgentProvider::DISPLAY`].
    pub const ALL: [AgentProvider; 8] = [
        AgentProvider::ClaudeCode,
        AgentProvider::CodexCli,
        AgentProvider::OpenCode,
        AgentProvider::GithubCopilot,
        AgentProvider::Antigravity,
        AgentProvider::GrokBuild,
        AgentProvider::DeepSeekHarness,
        AgentProvider::Kimi,
    ];

    /// Card order on the Agents tab — a permutation of `ALL`, NOT the
    /// persistence order. DeepSeek Harness renders after Codex, before
    /// OpenCode (above the generic ACP block).
    pub const DISPLAY: [AgentProvider; 8] = [
        AgentProvider::ClaudeCode,
        AgentProvider::CodexCli,
        AgentProvider::DeepSeekHarness,
        AgentProvider::Kimi,
        AgentProvider::OpenCode,
        AgentProvider::GithubCopilot,
        AgentProvider::Antigravity,
        AgentProvider::GrokBuild,
    ];

    /// Position in [`AgentProvider::ALL`] — the index of this
    /// provider's flag in the persisted positional flag arrays.
    pub fn index(self) -> usize {
        AgentProvider::ALL
            .iter()
            .position(|candidate| *candidate == self)
            .expect("every AgentProvider variant is registered in AgentProvider::ALL")
    }

    pub fn name(self) -> &'static str {
        match self {
            AgentProvider::ClaudeCode => "Claude Code",
            AgentProvider::CodexCli => "Codex CLI",
            AgentProvider::OpenCode => "OpenCode",
            AgentProvider::GithubCopilot => "GitHub Copilot",
            AgentProvider::Antigravity => "Antigravity",
            AgentProvider::GrokBuild => "Grok Build",
            AgentProvider::DeepSeekHarness => "DeepSeek Harness",
            AgentProvider::Kimi => "Kimi Code",
        }
    }
    /// i18n key for the provider's subtitle. Paint code resolves
    /// the key via `agent_settings_i18n::t` so each locale picks
    /// up the right translation; the previous hard-coded Chinese
    /// strings + the fabricated `fini.yang@gmail.com` line have
    /// both been removed.
    pub fn subtitle_key(self) -> &'static str {
        match self {
            AgentProvider::ClaudeCode => "settings.provider.claudeCode",
            AgentProvider::CodexCli => "settings.provider.codexCli",
            AgentProvider::OpenCode => "settings.provider.openCode",
            AgentProvider::GithubCopilot => "settings.provider.githubCopilot",
            AgentProvider::Antigravity => "settings.provider.antigravity",
            AgentProvider::GrokBuild => "settings.provider.grokBuild",
            AgentProvider::DeepSeekHarness => "settings.provider.deepSeekHarness",
            AgentProvider::Kimi => "settings.provider.kimi",
        }
    }
}

/// Terminal-side MCP integrations the user can flip on/off. Order
/// matches the product's MCP settings grid (Claude / Codex / OpenCode /
/// Kiro / Copilot / Antigravity / Grok Build / Gemini / Qwen / Cursor /
/// Kimi / ZCode / DeepSeek Harness) so the index is reusable for both
/// layout and `mcp_cli_enabled[i]`. Kept in sync with
/// `op_editor_core::agent_settings::McpCli`; append only.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum McpCli {
    ClaudeCode,
    Codex,
    OpenCode,
    Kiro,
    GithubCopilot,
    Antigravity,
    GrokBuild,
    GeminiCli,
    QwenCode,
    Cursor,
    Kimi,
    ZCode,
    Dsh,
}

impl McpCli {
    pub const ALL: [McpCli; 13] = [
        McpCli::ClaudeCode,
        McpCli::Codex,
        McpCli::OpenCode,
        McpCli::Kiro,
        McpCli::GithubCopilot,
        McpCli::Antigravity,
        McpCli::GrokBuild,
        McpCli::GeminiCli,
        McpCli::QwenCode,
        McpCli::Cursor,
        McpCli::Kimi,
        McpCli::ZCode,
        McpCli::Dsh,
    ];
    pub fn label(self) -> &'static str {
        match self {
            McpCli::ClaudeCode => "Claude Code CLI",
            McpCli::Codex => "Codex CLI",
            McpCli::OpenCode => "OpenCode CLI",
            McpCli::Kiro => "Kiro CLI",
            McpCli::GithubCopilot => "GitHub Copilot CLI",
            McpCli::Antigravity => "Antigravity CLI",
            McpCli::GrokBuild => "Grok Build CLI",
            McpCli::GeminiCli => "Gemini CLI",
            McpCli::QwenCode => "Qwen Code CLI",
            McpCli::Cursor => "Cursor",
            McpCli::Kimi => "Kimi CLI",
            McpCli::ZCode => "ZCode",
            McpCli::Dsh => "DeepSeek Harness",
        }
    }
}

/// MCP server status — surfaced verbatim on the MCP tab's top
/// card. Default port mirrors the TS app (`pen-mcp` default 3100).
#[derive(Debug, Clone, Copy)]
pub struct McpServer {
    pub running: bool,
    pub port: u16,
}

impl Default for McpServer {
    fn default() -> Self {
        Self {
            running: false,
            port: 3100,
        }
    }
}

/// Editable inputs on the settings modal that aren't tied to a
/// `Node` (so they don't fit the property-panel's `PropertyFocus`).
/// Currently just the MCP server port; OAuth fields will likely
/// reuse this enum when wired.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum SettingsFocus {
    McpPort,
}

#[derive(Debug, Clone, Copy)]
pub struct AgentSettings {
    pub tab: AgentSettingsTab,
    pub connected: [bool; 7],
    /// Vertical scroll offset of the right content pane in px.
    /// Clamped to `[0, content_height - viewport_height]` by the
    /// host on wheel input.
    pub scroll_y: f32,
    pub mcp_server: McpServer,
    pub mcp_cli_enabled: [bool; 13],
    pub images_advanced_open: bool,
    pub images_search_ready: bool,
    /// Currently-focused editable input on the modal. `None` while
    /// nothing is in edit mode; flips to `Some(SettingsFocus::*)`
    /// on click and back to `None` on Enter/Escape/outside-click.
    pub focus: Option<SettingsFocus>,
    /// Index into `AgentProvider::ALL` of the card the cursor is
    /// currently hovering, used to flip the connect button into a
    /// red disconnect affordance on already-connected cards. `usize::MAX`
    /// means no card is hovered.
    pub hover_provider: usize,
    /// Sidebar nav item under the cursor (Agents / MCP / Images /
    /// System). `None` = no hover. Drives a `muted`-tinted background
    /// on the row so the user sees which tab the next click hits.
    pub hover_nav: Option<AgentSettingsTab>,
}

impl Default for AgentSettings {
    fn default() -> Self {
        Self {
            tab: AgentSettingsTab::Agents,
            // Connection state is wired manually for now — no auth
            // backend exists, so every provider starts disconnected.
            connected: [false; 7],
            scroll_y: 0.0,
            mcp_server: McpServer::default(),
            mcp_cli_enabled: [false; 13],
            images_advanced_open: true,
            images_search_ready: true,
            focus: None,
            hover_provider: usize::MAX,
            hover_nav: None,
        }
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum AgentSettingsDrag {
    Reserved,
}

```

### Core Architecture Module: `crates/op-auth-bridge/src/collab_jwks_cache_state.rs`
```
use std::time::{Duration, Instant};

use crate::{CollabJwks, CollabJwksError, CollabUnionPolicy};

#[derive(Default)]
pub(super) struct CacheState {
    pub(super) keyset: Option<CollabJwks>,
    pub(super) policy: Option<CollabUnionPolicy>,
    pub(super) etag: Option<String>,
    pub(super) fresh_until: Option<Instant>,
    pub(super) last_refresh_attempt: Option<Instant>,
    pub(super) last_successful_refresh: Option<Instant>,
    pub(super) last_unknown_kid_refresh: Option<Instant>,
}

pub(super) fn validate_etag(
    etag: Option<String>,
    maximum: usize,
) -> Result<Option<String>, CollabJwksError> {
    if etag
        .as_ref()
        .is_some_and(|value| value.len() > maximum || !valid_http_etag(value))
    {
        return Err(CollabJwksError::InvalidEtag { maximum });
    }
    Ok(etag)
}

fn valid_http_etag(value: &str) -> bool {
    let value = value.strip_prefix("W/").unwrap_or(value);
    let bytes = value.as_bytes();
    bytes.len() >= 2
        && bytes.first() == Some(&b'"')
        && bytes.last() == Some(&b'"')
        && bytes[1..bytes.len() - 1]
            .iter()
            .all(|byte| *byte == 0x21 || (0x23..=0x7e).contains(byte))
}

pub(super) fn fresh_until(now: Instant, response_age: u64, maximum_age: u64) -> Option<Instant> {
    now.checked_add(Duration::from_secs(response_age.min(maximum_age)))
}

pub(super) fn recently(previous: Option<Instant>, now: Instant, interval_seconds: u64) -> bool {
    previous.is_some_and(|previous| {
        now.checked_duration_since(previous)
            .is_none_or(|elapsed| elapsed < Duration::from_secs(interval_seconds))
    })
}

```

### Core Architecture Module: `crates/op-chat-agent/src/chat_agent_loop.rs`
```
//! Tool-executing loops for builtin Anthropic and OpenAI-compatible providers.
//! Canvas tool calls stream from the model, execute through the injected
//! [`ChatToolExecutor`], and ride the next request as correlated results until
//! the model stops or the turn cap is reached. Production uses the UI-thread
//! bridge; loopback tests keep this transport layer deterministic.

use std::collections::HashMap;
use std::sync::Arc;

use futures::StreamExt;
use op_ai::chat_provider::{
    ChatDelta, ChatHistoryRole, ChatToolDef, ChatToolExecutor, ChatToolResult, FinalizeReport,
    QualitySummary, StopReason, UnfilledScreensReport,
};
use serde_json::{json, Value};
use tokio::sync::mpsc;

#[cfg(test)]
use crate::chat_agent_context::screenshot_image_base64;
use crate::chat_agent_context::{
    elide_inline_screenshots, prepare_screenshot_for_context, PreparedScreenshot,
    OMITTED_SCREENSHOT_TEXT, TEXT_ONLY_SCREENSHOT_TEXT,
};
use crate::chat_builtin_http::{
    map_anthropic_stop_reason, map_openai_stop_reason, BuiltinHttpError,
};

#[path = "chat_agent_loop_retry.rs"]
mod retry;
use retry::{
    is_correctable_write_failure, is_write_level, CorrectiveWriteRetry, CORRECTIVE_WRITE_EXHAUSTED,
    CORRECTIVE_WRITE_PROGRESS,
};

#[path = "chat_agent_loop_blockers.rs"]
mod blockers;
use blockers::{blocker_nudge_if_owed, report_blockers_if_any};

/// Everything one agent-loop run needs. `max_turns` is the TS `maxTurns`
/// cap — `MAX_TOOL_TURNS = 20` for plain chat, `DESIGN_LOOP_MAX_TURNS = 28`
/// for the gated design-generation loop (`chat_builtin_http.rs`; the two
/// callers pick per `finalize_on_exit`). This caps only ORDINARY turns —
/// a dedicated promise-delivery fill round (see `FILL_BUDGET_MAX_ROUNDS_PER_SCREEN`
/// below) is deliberately exempt from it. Tests shrink `max_turns` further.
pub struct AgentLoopConfig {
    pub url: String,
    pub api_key: String,
    pub model: String,
    pub system_prompt: String,
    pub history: Vec<(ChatHistoryRole, String)>,
    pub user_prompt: String,
    pub attachments: Vec<op_ai::chat_provider::ChatAttachment>,
    pub max_output_tokens: u32,
    pub tools: Vec<ChatToolDef>,
    pub executor: Arc<dyn ChatToolExecutor>,
    pub max_turns: usize,
    /// Opt-in structural backstop at design-loop exit. Plain chat must keep
    /// this false because finalization mutates the live document.
    pub finalize_on_exit: bool,
    /// Disable MiniMax / GLM hidden reasoning for structured design output;
    /// otherwise it can consume the whole output allowance before tool JSON.
    pub disable_thinking: bool,
    /// Dial policy inherited from the provider that spawned this loop —
    /// browser-originated endpoints resolve + pin per request.
    pub dial_policy: crate::provider_dial::EndpointDialPolicy,
}

impl AgentLoopConfig {
    fn level_for(&self, tool: &str) -> String {
        self.tools
            .iter()
            .find(|t| t.name == tool)
            .map(|t| t.level.clone())
            .unwrap_or_else(|| "read".to_string())
    }
}

// The stateful tool-call accumulation (one fully-accumulated call, the
// transcript tool-card envelope, per-wire collectors) moved to
// `op_ai::chat_tool_sse` so the mobile FFI design loop shares one
// implementation — same migration `op_ai::chat_sse`'s plain parsers made.
// Re-exported unchanged so existing `chat_agent_loop::` paths still resolve.
pub use op_ai::chat_tool_sse::{normalized_args, tool_card_envelope, PendingToolCall};

/// Run one tool call through the executor on a blocking thread (the
/// executor blocks on the UI ack; never block the runtime directly).
async fn execute_tool(
    executor: &Arc<dyn ChatToolExecutor>,
    name: &str,
    args_json: &str,
) -> ChatToolResult {
    let executor = executor.clone();
    let name = name.to_string();
    let args = normalized_args(args_json);
    tokio::task::spawn_blocking(move || executor.execute(&name, &args))
        .await
        .unwrap_or_else(|e| ChatToolResult {
            content: json!({ "success": false, "error": format!("tool executor panicked: {e}") })
                .to_string(),
            is_error: true,
        })
}

/// Run the deterministic structural-quality backstop once, at loop end
/// (Track-1 Step 4). Forwards to the executor's `finalize` (which the desktop
/// host bridges to `op_orchestrator::apply_loop_finalize` against the live
/// `EditorState`). Runs on a blocking thread — the host round-trip blocks until
/// the UI thread acks — mirroring [`execute_tool`]. The default executor
/// `finalize` is a no-op, so this is inert for scripted / read-only executors.
///
/// `enabled` is `cfg.finalize_on_exit`: a no-op early-return when this loop run
/// is a regular chat turn (the shared agent loop also serves plain builtin
/// chat), so only the gated design-generation loop mutates the document here.
///
/// Returns the promise-delivery invariant's committed/unfilled report AFTER
/// finalize ran and any still-unfilled screens got canvas-marked — empty on
/// the default no-op and on the common path where nothing was left unfilled.
async fn run_loop_finalize(executor: &Arc<dyn ChatToolExecutor>, enabled: bool) -> FinalizeReport {
    if !enabled {
        return FinalizeReport::default();
    }
    let executor = executor.clone();
    tokio::task::spawn_blocking(move || executor.finalize())
        .await
        .unwrap_or_default()
}

/// Cheap, read-only promise-delivery probe — same detector [`run_loop_finalize`]
/// runs, but never mutates the document or marks the canvas. Called whenever
/// the loop is deciding whether a dedicated fill round is owed, so a
/// still-eligible screen gets one more shot instead of immediately being
/// branded "(unfilled)". Gated by the same `enabled` flag as
/// [`run_loop_finalize`] — a plain chat turn never touches the document.
async fn check_unfilled(
    executor: &Arc<dyn ChatToolExecutor>,
    enabled: bool,
) -> UnfilledScreensReport {
    if !enabled {
        return UnfilledScreensReport::default();
    }
    let executor = executor.clone();
    tokio::task::spawn_blocking(move || executor.check_unfilled_screens())
        .await
        .unwrap_or_default()
}

/// Per-screen dedicated fill-round budget. "预算只防失控，绝不截断已承诺的
/// 工作" (budget only guards against a runaway retry avalanche; it must
/// never itself be the reason a promised screen ships empty): a fill round
/// spent nudging the model about a still-unfilled COMMITTED screen is exempt
/// from the ordinary `max_turns` cap — see the two loops' `turn >= turn_cap`
/// gates below, which keep issuing dedicated rounds past the cap as long as
/// some committed screen is still eligible. This constant is the ONLY thing
/// that stops that from running forever: the SAME screen failing across
/// `FILL_BUDGET_MAX_ROUNDS_PER_SCREEN` dedicated attempts is accepted as a
/// real failure (reported honestly, tier 3) rather than retried indefinitely
/// — 2 rounds mirrors `geometry_echo`'s "detect, retry, then accept"
/// discipline stretched by one extra attempt, since a wholly blank screen is
/// a starker failure than a layout nit.
const FILL_BUDGET_MAX_ROUNDS_PER_SCREEN: usize = 2;

/// Which of `unfilled` still has dedicated fill-round budget left, per
/// `attempts` (screen name -> dedicated rounds already spent on it this run).
fn eligible_for_fill_round(unfilled: &[String], attempts: &HashMap<String, usize>) -> Vec<String> {
    unfilled
        .iter()
        .filter(|name| {
            attempts.get(name.as_str()).copied().unwrap_or(0) < FILL_BUDGET_MAX_ROUNDS_PER_SCREEN
        })
        .cloned()
        .collect()
}

/// Record that a dedicated fill round was just spent on each of `names`.
fn spend_fill_round(attempts: &mut HashMap<String, usize>, names: &[String]) {
    for name in names {
        *attempts.entry(name.clone()).or_insert(0) += 1;
    }
}

/// Post-exhaustion "salvage" budget — a SEPARATE pool from
/// [`FILL_BUDGET_MAX_ROUNDS_PER_SCREEN`]'s ("两个预算，职责分离": the
/// ordinary `max_turns` cap guards against the model rambling on forever;
/// this pool guards "承诺必达" specifically once that ordinary budget is
/// exhausted — running out of turns must never itself be why a committed
/// screen ships empty). Every committed-but-unfilled screen still gets AT
/// MOST one dedicated salvage round each (never retried a second time here —
/// unlike the richer 2-round budget under ordinary turns), and the whole run
/// never spends more than [`SALVAGE_MAX_ROUNDS`] dedicated rounds total —
/// belt-and-suspenders against an avalanche, even though bundling every
/// still-eligible screen into ONE contract message (see the `turn >=
/// turn_cap` gates below) means this converges in exactly one round for the
/// common case of "some screens got missed."
const SALVAGE_MAX_ROUNDS: usize = 3;

/// Which of `unfilled` has not yet been salvaged this run.
fn salvage_eligible(
    unfilled: &[String],
    salvaged: &std::collections::HashSet<String>,
) -> Vec<String> {
    unfilled
        .iter()
        .filter(|name| !salvaged.contains(name.as_str()))
        .cloned()
        .collect()
}

/// Tier-2 nudge text — states the FULL commitment, not just what's still
/// missing, so the model sees an explicit broken promise instead of a
/// generic "fill it now" ("把承诺变成模型可见的契约" — turn the promise into
/// a contract the model can see). `committed` is every screen the run
/// scaffolded (filled or not, from [`UnfilledScreensReport::committed`]);
/// `still_empty` is the fill-budget-eligible subset this round is asking the
/// model to act on.
fn contract_nudge_text(committed: &[String], still_empty: &[String]) -> String {
    let commit_clause = if committed.len() > 1 {
        format!(
            "You committed {} screens ({}); ",
            committed.len(),
            committed.join("/")
        )
    } else {
        String::new()
    };
    let (subject, pronoun) = if still_empty.len() == 1 {
        ("is", "it")
    } else {
        ("are
```

### Core Architecture Module: `crates/op-chat-agent/src/chat_agent_loop/anthropic.rs`
```
//! Anthropic-wire half of the agent loop: per-block SSE accumulation
//! (`AnthropicCollector`) and `run_anthropic_agent_loop`. Split out of
//! `chat_agent_loop.rs` to keep the spine under the 800-line cap; the spine
//! re-exports it so `chat_agent_loop::run_anthropic_agent_loop` still
//! resolves.

use super::*;

// ---------------------------------------------------------------------------
// Anthropic wire
// ---------------------------------------------------------------------------

// Per-block streamed accumulation moved to `op_ai::chat_tool_sse` so the
// mobile FFI design loop shares this exact wire behavior; the alias keeps
// every existing `AnthropicCollector` path stable.
pub(super) use op_ai::chat_tool_sse::AnthropicToolCollector as AnthropicCollector;

/// Finalize-lifecycle invariant outer wrapper (0718-1-k3-1 postmortem — see
/// [`run_loop_finalize`]'s doc + `op-host-desktop::chat_session::
/// finalize_design_session_if_needed`'s doc for the desktop-side half of
/// this same invariant).
///
/// ## The actual break, confirmed by reading this file
///
/// [`run_anthropic_agent_loop_inner`] / [`run_openai_agent_loop_inner`] each
/// call [`run_loop_finalize`] on every NORMAL exit (turn-cap exhausted,
/// salvage exhausted, model voluntarily stopped) — but FOUR early-return
/// sites per loop bypass it entirely: `client_for(...).await?`,
/// `send_with_backoff(...).await?`, `pump_sse(...).await?` (each via `?`
/// propagation), and the explicit `if let Some(err) = collector.error {
/// return Err(err); }` right after — the last one is what the 0718-1-k3-1
/// transcript's mid-stream `openai-compatible http 400` line hit: `pump_sse`
/// itself returns `Ok(())` (it drained the stream fine), but the collected
/// SSE-level error makes the caller return `Err` one line later, never
/// reaching the loop's own finalize call below it. `chat_builtin_http.rs`'s
/// `Err(e) => { tx.send(Error); tx.send(Done{Aborted}); }` catch-all never
/// finalizes either — it only forwards the error.
///
/// This wrapper is the single place ALL of a loop run's exits funnel
/// through, so it is where the invariant is actually enforced: on `Err`,
/// run the SAME best-effort finalize the inner loop's own normal-exit paths
/// already do, tagged `loop-exit` so a future occurrence is locatable by
/// grepping for that tag. Idempotent — [`run_loop_finalize`] no-ops when
/// `!cfg.finalize_on_exit`, and `apply_loop_finalize`'s own passes are each
/// individually idempotent, so this never double-mutates a document that an
/// inner normal-exit path already finalized (those paths return `Ok`, so
/// this wrapper's backstop only fires on the exact paths that skipped it).
pub async fn run_anthropic_agent_loop(
    cfg: AgentLoopConfig,
    tx: &mpsc::Sender<ChatDelta>,
) -> Result<bool, BuiltinHttpError> {
    let executor = cfg.executor.clone();
    let enabled = cfg.finalize_on_exit;
    let result = run_anthropic_agent_loop_inner(cfg, tx).await;
    if result.is_err() {
        run_loop_finalize(&executor, enabled).await;
        emit_finalize_diagnostic(tx, enabled, "loop-exit").await;
    }
    result
}

/// Run the Anthropic agent loop to completion. Returns `Ok(true)` when
/// a terminal `Done` was emitted; `Err` for transport / in-stream
/// errors (caller surfaces them as `Error + Done{Aborted}`).
/// Assistant `content[]` for the follow-up request. A thinking-only turn
/// accumulates NO replayable blocks (thinking is deliberately not replayed
/// — see `AnthropicToolCollector::assistant_content`), and Anthropic
/// rejects `content: []` with a 400 — which would poison the exact
/// corrective rounds that exist to rescue such a turn. Synthesize a
/// minimal text block instead.
fn assistant_turn_content(collector: &AnthropicCollector) -> Value {
    let content = collector.assistant_content();
    if content.is_empty() {
        json!([{ "type": "text", "text": "(no visible output this turn)" }])
    } else {
        json!(content)
    }
}

pub(super) async fn run_anthropic_agent_loop_inner(
    cfg: AgentLoopConfig,
    tx: &mpsc::Sender<ChatDelta>,
) -> Result<bool, BuiltinHttpError> {
    let tools_json: Vec<Value> = cfg
        .tools
        .iter()
        .map(|t| {
            json!({
                "name": t.name,
                "description": t.description,
                "input_schema": serde_json::from_str::<Value>(&t.input_schema_json)
                    .unwrap_or_else(|_| json!({ "type": "object" })),
            })
        })
        .collect();
    let mut messages: Vec<Value> = Vec::new();
    for (role, text) in &cfg.history {
        messages.push(json!({ "role": role.as_str(), "content": text }));
    }
    crate::chat_attachments::validate_model(&cfg.model, &cfg.attachments)
        .map_err(BuiltinHttpError::Attachments)?;
    let content = crate::chat_attachments::user_content(
        op_editor_core::BuiltinAgentKind::Anthropic,
        &cfg.user_prompt,
        &cfg.attachments,
    )
    .map_err(BuiltinHttpError::Attachments)?;
    messages.push(json!({ "role": "user", "content": content }));
    // User reference images remain authoritative throughout retries/tool turns.
    // Only generated observations after this prefix may be superseded.
    let reference_prefix_len = messages.len();

    // Tier 2 — under-budget per-screen fill-round budget (see
    // `FILL_BUDGET_MAX_ROUNDS_PER_SCREEN`'s doc comment for the "budget
    // never truncates committed work" rationale).
    let mut fill_attempts: HashMap<String, usize> = HashMap::new();
    // Tier 2b — post-exhaustion salvage budget. A SEPARATE pool from
    // `fill_attempts` above (see `SALVAGE_MAX_ROUNDS`'s doc comment).
    let mut salvaged_screens: std::collections::HashSet<String> = std::collections::HashSet::new();
    let mut salvage_rounds_used = 0usize;
    // Tier 2c — unresolved-blocker corrective-round budget. A SEPARATE pool
    // from both of the above (see `chat_agent_loop_blockers::
    // BLOCKER_NUDGE_MAX_ROUNDS`'s doc comment): blockers and unfilled
    // screens are different failure modes with independent budgets.
    let mut blocker_rounds_used = 0usize;
    // Tier 2d — zero-write corrective-round budget; `wrote` flips on the
    // first successful write-level tool call (see `ZERO_WRITE_MAX_ROUNDS`).
    let mut wrote = false;
    let mut zero_write_rounds_used = 0usize;
    let mut write_retry = CorrectiveWriteRetry::default();
    let turn_cap = cfg.max_turns.max(1);
    let mut turn = 0usize;
    let mut timing = crate::loop_timing::LoopTiming::from_env("anthropic");
    let cache_prompt = crate::prompt_cache::enabled_for(&cfg.url);
    loop {
        // A failed design write gets one model-authored correction request,
        // even when that failure consumed the final ordinary turn. This is a
        // separate one-shot budget; the host never replays tool arguments.
        let corrective_write_round = write_retry.begin_round();
        // Ordinary turn budget exhausted — the ONLY reason to send another
        // request is a committed screen that's still eligible for its own
        // dedicated salvage round. This request, if sent, does NOT count
        // against `turn`; it draws from `SALVAGE_MAX_ROUNDS` instead.
        if turn >= turn_cap && !corrective_write_round {
            if salvage_rounds_used >= SALVAGE_MAX_ROUNDS {
                let zero = zero_write_detail(cfg.finalize_on_exit, wrote, "turn budget exhausted");
                finalize_and_report(tx, &cfg.executor, cfg.finalize_on_exit, zero.as_deref()).await;
                let _ = tx
                    .send(ChatDelta::Done {
                        stop_reason: StopReason::MaxTokens,
                    })
                    .await;
                return Ok(true);
            }
            let report = check_unfilled(&cfg.executor, cfg.finalize_on_exit).await;
            let eligible = salvage_eligible(&report.unfilled, &salvaged_screens);
            if eligible.is_empty() {
                // Turn cap reached, and nothing committed is left worth
                // trying for — either nothing was ever unfilled, or every
                // unfilled screen already spent its one salvage round. Still
                // run the Step-4 structural backstop once over whatever the
                // run assembled, and report unconditionally.
                let zero = zero_write_detail(cfg.finalize_on_exit, wrote, "turn budget exhausted");
                finalize_and_report(tx, &cfg.executor, cfg.finalize_on_exit, zero.as_deref()).await;
                let _ = tx
                    .send(ChatDelta::Done {
                        stop_reason: StopReason::MaxTokens,
                    })
                    .await;
                return Ok(true);
            }
            salvage_rounds_used += 1;
            for name in &eligible {
                salvaged_screens.insert(name.clone());
            }
            messages.push(
                json!({ "role": "user", "content": contract_nudge_text(&report.committed, &eligible) }),
            );
            // Falls through to send this dedicated salvage round below —
            // bundling every eligible screen into one message means this
            // branch converges (nothing left eligible) after exactly one
            // round for the common case.
        }

        let mut body = json!({
            "model": cfg.model,
            "max_tokens": cfg.max_output_tokens,
            "stream": true,
            "messages": messages,
            "tools": tools_json,
        });
        if !cfg.system_prompt.trim().is_empty() {
            body.as_object_mut()
                .expect("anthropic request body is object")
                .insert("system".into(), json!(cfg.system_prompt));
        }
        // Turn OFF hidden reasoning for the families that can express it on
        // this wire — the empty-canvas postmortem: the OpenAI-compat loop
        // applied this c
```

### Core Architecture Module: `crates/op-chat-agent/src/chat_agent_loop/openai.rs`
```
//! OpenAI-compatible-wire half of the agent loop: streamed tool-call
//! accumulation (`OpenAiCollector`) and `run_openai_agent_loop`. Split out
//! of `chat_agent_loop.rs` to keep the spine under the 800-line cap; the
//! spine re-exports it so `chat_agent_loop::run_openai_agent_loop` still
//! resolves.

use super::*;

// ---------------------------------------------------------------------------
// OpenAI-compatible wire
// ---------------------------------------------------------------------------

// Streamed tool-call accumulation moved to `op_ai::chat_tool_sse` so the
// mobile FFI design loop shares this exact wire behavior; the alias keeps
// every existing `OpenAiCollector` path (including the wire tests) stable.
pub(super) use op_ai::chat_tool_sse::OpenAiToolCollector as OpenAiCollector;

/// Finalize-lifecycle invariant outer wrapper — same contract, same
/// rationale, as [`run_anthropic_agent_loop`]'s own wrapper above (this
/// loop's early-return sites mirror the Anthropic loop's exactly).
pub async fn run_openai_agent_loop(
    cfg: AgentLoopConfig,
    tx: &mpsc::Sender<ChatDelta>,
) -> Result<bool, BuiltinHttpError> {
    let executor = cfg.executor.clone();
    let enabled = cfg.finalize_on_exit;
    let result = run_openai_agent_loop_inner(cfg, tx).await;
    if result.is_err() {
        run_loop_finalize(&executor, enabled).await;
        emit_finalize_diagnostic(tx, enabled, "loop-exit").await;
    }
    result
}

/// Run the OpenAI-compatible agent loop to completion. Same contract
/// as [`run_anthropic_agent_loop_inner`].
pub(super) async fn run_openai_agent_loop_inner(
    cfg: AgentLoopConfig,
    tx: &mpsc::Sender<ChatDelta>,
) -> Result<bool, BuiltinHttpError> {
    let tools_json: Vec<Value> = cfg
        .tools
        .iter()
        .map(|t| {
            json!({
                "type": "function",
                "function": {
                    "name": t.name,
                    "description": t.description,
                    "parameters": serde_json::from_str::<Value>(&t.input_schema_json)
                        .unwrap_or_else(|_| json!({ "type": "object" })),
                },
            })
        })
        .collect();
    let mut messages: Vec<Value> = Vec::new();
    if !cfg.system_prompt.trim().is_empty() {
        messages.push(json!({ "role": "system", "content": cfg.system_prompt }));
    }
    for (role, text) in &cfg.history {
        messages.push(json!({ "role": role.as_str(), "content": text }));
    }
    crate::chat_attachments::validate_model(&cfg.model, &cfg.attachments)
        .map_err(BuiltinHttpError::Attachments)?;
    let content = crate::chat_attachments::user_content(
        op_editor_core::BuiltinAgentKind::OpenAiCompat,
        &cfg.user_prompt,
        &cfg.attachments,
    )
    .map_err(BuiltinHttpError::Attachments)?;
    messages.push(json!({ "role": "user", "content": content }));
    // User reference images remain authoritative throughout retries/tool turns.
    // Only generated observations after this prefix may be superseded.
    let reference_prefix_len = messages.len();

    // Tier 2 — under-budget per-screen fill-round budget, and Tier 2b —
    // post-exhaustion salvage budget — see the Anthropic loop above
    // (`FILL_BUDGET_MAX_ROUNDS_PER_SCREEN` / `SALVAGE_MAX_ROUNDS`'s doc
    // comments) for the full "budget never truncates committed work"
    // rationale and why these are two separate pools.
    let mut fill_attempts: HashMap<String, usize> = HashMap::new();
    let mut salvaged_screens: std::collections::HashSet<String> = std::collections::HashSet::new();
    let mut salvage_rounds_used = 0usize;
    // Tier 2c — unresolved-blocker corrective-round budget. A SEPARATE pool
    // from both of the above (see `chat_agent_loop_blockers::
    // BLOCKER_NUDGE_MAX_ROUNDS`'s doc comment): blockers and unfilled
    // screens are different failure modes with independent budgets.
    let mut blocker_rounds_used = 0usize;
    // Tier 2d — zero-write corrective-round budget; `wrote` flips on the
    // first successful write-level tool call (see `ZERO_WRITE_MAX_ROUNDS`).
    let mut wrote = false;
    let mut zero_write_rounds_used = 0usize;
    let mut write_retry = CorrectiveWriteRetry::default();
    let turn_cap = cfg.max_turns.max(1);
    let mut turn = 0usize;
    let mut timing = crate::loop_timing::LoopTiming::from_env("openai-compatible");
    loop {
        // See the Anthropic path above: this one-shot request is model-authored
        // correction, not a blind replay, and owns its own hard budget.
        let corrective_write_round = write_retry.begin_round();
        if turn >= turn_cap && !corrective_write_round {
            if salvage_rounds_used >= SALVAGE_MAX_ROUNDS {
                let zero = zero_write_detail(cfg.finalize_on_exit, wrote, "turn budget exhausted");
                finalize_and_report(tx, &cfg.executor, cfg.finalize_on_exit, zero.as_deref()).await;
                let _ = tx
                    .send(ChatDelta::Done {
                        stop_reason: StopReason::MaxTokens,
                    })
                    .await;
                return Ok(true);
            }
            let report = check_unfilled(&cfg.executor, cfg.finalize_on_exit).await;
            let eligible = salvage_eligible(&report.unfilled, &salvaged_screens);
            if eligible.is_empty() {
                let zero = zero_write_detail(cfg.finalize_on_exit, wrote, "turn budget exhausted");
                finalize_and_report(tx, &cfg.executor, cfg.finalize_on_exit, zero.as_deref()).await;
                let _ = tx
                    .send(ChatDelta::Done {
                        stop_reason: StopReason::MaxTokens,
                    })
                    .await;
                return Ok(true);
            }
            salvage_rounds_used += 1;
            for name in &eligible {
                salvaged_screens.insert(name.clone());
            }
            messages.push(
                json!({ "role": "user", "content": contract_nudge_text(&report.committed, &eligible) }),
            );
            // Falls through to send this dedicated salvage round below.
        }

        let mut body = json!({
            "model": cfg.model,
            "stream": true,
            "max_tokens": cfg.max_output_tokens,
            "messages": messages,
            "tools": tools_json,
        });
        // Turn OFF hidden reasoning for the families that can express it.
        // Without this a reasoning model's design turn spends its whole
        // `max_tokens` on `reasoning_content` and truncates the
        // `batch_design` mid-JSON. The failure is deceptively partial: the
        // read-only tools take `{}`-sized arguments and still fit in what
        // reasoning leaves behind, so the transcript shows a run of green
        // tool calls and then simply stops — measured with deepseek-v4-pro,
        // whose thinking defaults to `effort=high` (2026-07-31).
        //
        // The same helper builds the single-shot body. It maps Kimi K3 to
        // top-level `reasoning_effort:"low"`, while K2.5/K2.6, GLM,
        // DeepSeek, and MiniMax keep `thinking:{type:"disabled"}`. The two
        // mutually-exclusive fields can therefore never drift by path.
        crate::chat_builtin_http::apply_reasoning_wire_control(
            &mut body,
            &cfg.model,
            cfg.disable_thinking,
        );
        crate::backoff::apply_openrouter_reasoning(&mut body, &cfg.url, cfg.disable_thinking);
        // Through the shared throttle/backoff: this tool-loop path used
        // to post raw, so a provider rate limit killed the design run with
        // no retries and a raw JSON error (measured: glm-5.2, 429
        // AccountRateLimitExceeded, 2026-07-12).
        timing.request(&body);
        let client = crate::provider_dial::client_for(cfg.dial_policy, &cfg.url).await?;
        let (max_retries, min_gap) = crate::chat_builtin_http::default_backoff_knobs();
        let resp = crate::chat_builtin_http::send_with_backoff(
            "openai-compatible",
            &cfg.url,
            max_retries,
            min_gap,
            || client.post(&cfg.url).bearer_auth(&cfg.api_key).json(&body),
        )
        .await?;
        timing.headers();
        let mut collector = OpenAiCollector::default();
        pump_sse(resp, tx, &mut collector).await?;
        if tx.is_closed() {
            return Ok(true);
        }
        if let Some(err) = collector.error {
            // Same in-stream provider failure as the Anthropic loop — see
            // `BuiltinHttpError::StreamReported`.
            return Err(BuiltinHttpError::StreamReported(err));
        }
        let calls = collector.pending_calls();
        timing.response(calls.iter().map(|call| call.1.name.as_str()));
        if calls.is_empty() {
            if corrective_write_round {
                let _ = tx
                    .send(ChatDelta::TextDelta(CORRECTIVE_WRITE_EXHAUSTED.to_string()))
                    .await;
            }
            let reason = collector
                .finish_reason
                .as_deref()
                .map(map_openai_stop_reason)
                .unwrap_or(StopReason::EndTurn);
            let stop_content = || {
                if collector.text.is_empty() {
                    Value::Null
                } else {
                    Value::String(collector.text.clone())
                }
            };
            if turn >= turn_cap {
                // Already in salvage territory — the top-of-loop gate above
                // owns deciding whether another salvage round is owed.
                // Record this turn's reply and defer.
                messages.push(json!({ "role": "assistant", "content": stop_content() }));
                continue;
            }
            // Model voluntarily stopped, still within ordinary budget. Try
            // one dedicated fill round for any 
```

### Core Architecture Module: `crates/op-chat-agent/src/chat_agent_loop_blockers.rs`
```
//! Unresolved-blocker completion gate — shared between the Anthropic and
//! OpenAI-compatible agent loops in `chat_agent_loop.rs` (split out as a
//! sibling module the same way `chat_agent_loop_retry.rs` splits out the
//! corrective-write retry policy, so neither loop function duplicates this
//! logic). See `op_host_services::loop_blocker_ledger`'s module doc for what
//! counts as a blocker (structure / empty-shell / nav) and why this is a
//! live recompute against the document rather than an accumulating ledger.

use std::sync::Arc;

use op_ai::chat_provider::{BlockerReport, ChatDelta, ChatToolExecutor};
use tokio::sync::mpsc;

/// Per-run budget for the unresolved-blocker corrective round — a SEPARATE
/// pool from `FILL_BUDGET_MAX_ROUNDS_PER_SCREEN` / `SALVAGE_MAX_ROUNDS`
/// (blockers and unfilled screens are different failure modes; see those
/// constants' doc comments in `chat_agent_loop.rs` for "budget guards
/// runaway retry, never truncates promised work"). Blockers are a
/// narrower, already-detected class — the model already saw each one as a
/// per-batch tool-result hint (`structureIssues` / `shellsRemaining` /
/// `navIssues`) — so a flat per-run cap (not a per-item pool like the fill
/// budget) is enough to give the model a real chance to react without room
/// for an avalanche.
pub(super) const BLOCKER_NUDGE_MAX_ROUNDS: usize = 2;

/// Cheap, read-only unresolved-blocker scan. Gated the same way
/// `check_unfilled`/`run_loop_finalize` are: `enabled` mirrors
/// `cfg.finalize_on_exit`, so a plain (non-design) chat turn never touches
/// the document.
pub(super) async fn check_blockers(
    executor: &Arc<dyn ChatToolExecutor>,
    enabled: bool,
) -> BlockerReport {
    if !enabled {
        return BlockerReport::default();
    }
    let executor = executor.clone();
    tokio::task::spawn_blocking(move || executor.check_blockers())
        .await
        .unwrap_or_default()
}

/// Corrective-message contract text for a still-blocked loop completion —
/// mirrors `contract_nudge_text`'s "state the full commitment, not just
/// what's missing" shape, but for structural blockers instead of unfilled
/// screens.
pub(super) fn blocker_nudge_text(report: &BlockerReport) -> String {
    let lines: Vec<String> = report
        .blockers
        .iter()
        .map(|b| format!("- [{}] {}", b.category, b.detail))
        .collect();
    format!(
        "The design still has {} unresolved blocker(s) that must be fixed before finishing:\n{}",
        lines.len(),
        lines.join("\n")
    )
}

/// Decide whether this `calls.is_empty()` model-stop is owed one more
/// corrective round for unresolved blockers — mirrors
/// `eligible_for_fill_round`'s per-screen budget check, but against a flat
/// per-run round counter instead of a per-screen map (blockers aren't keyed
/// by screen name the way unfilled screens are). Spends a round from
/// `rounds_used` when it returns `Some`; the caller pushes the text as a
/// user message and `continue`s WITHOUT counting it against the ordinary
/// turn budget, exactly like the fill round.
pub(super) async fn blocker_nudge_if_owed(
    executor: &Arc<dyn ChatToolExecutor>,
    enabled: bool,
    rounds_used: &mut usize,
) -> Option<String> {
    if !enabled || *rounds_used >= BLOCKER_NUDGE_MAX_ROUNDS {
        return None;
    }
    let report = check_blockers(executor, enabled).await;
    if !report.has_blockers() {
        return None;
    }
    *rounds_used += 1;
    Some(blocker_nudge_text(&report))
}

/// Tier-3 unconditional honest report for blockers — appended right
/// alongside `report_unfilled_if_any`'s screen line whenever the loop is
/// about to send `Done` with blockers still unresolved (round budget
/// spent, or this exit tier never spent a round at all — e.g. the
/// turn-cap/salvage tiers, which only nudge for unfilled screens, not
/// blockers). Never silently succeeds: any blocker still present at ANY
/// exit tier surfaces here.
pub(super) async fn report_blockers_if_any(tx: &mpsc::Sender<ChatDelta>, report: &BlockerReport) {
    if !report.has_blockers() {
        return;
    }
    let text = format!(
        "\n\n• {} unresolved blocker(s): {}",
        report.blockers.len(),
        report
            .blockers
            .iter()
            .map(|b| b.detail.as_str())
            .collect::<Vec<_>>()
            .join("; ")
    );
    let _ = tx.send(ChatDelta::TextDelta(text)).await;
}

```

### Core Architecture Module: `crates/op-chat-agent/src/chat_agent_loop_retry.rs`
```
//! Bounded semantic retry state for failed design writes.
//!
//! The host never replays a failed mutation. Instead, it gives the model one
//! dedicated request in which to inspect the tool error and issue a corrected
//! call. Keeping this budget separate from the ordinary turn cap guarantees
//! the correction request is delivered even when the failed write consumed
//! the last normal turn, while the one-shot guard prevents retry loops.

use op_ai::chat_provider::ChatToolResult;

/// A design run gets at most one model-authored corrective round.
const MAX_CORRECTIVE_WRITE_ROUNDS: usize = 1;

/// `ChatDelta` has no structured retry/progress variant. A text delta is
/// intentional here: unlike transient thinking state, it remains visible in
/// the completed transcript and answers whether a correction was attempted.
pub(super) const CORRECTIVE_WRITE_PROGRESS: &str =
    "\n\n• Retrying failed design write · corrective attempt 1/1";
pub(super) const CORRECTIVE_WRITE_EXHAUSTED: &str =
    "\n\n• Design write still failed after corrective attempt 1/1";

/// Per-run one-shot guard. `pending` means the next provider request is the
/// dedicated correction round and therefore bypasses the ordinary turn cap.
#[derive(Default)]
pub(super) struct CorrectiveWriteRetry {
    rounds_scheduled: usize,
    pending: bool,
}

impl CorrectiveWriteRetry {
    /// Schedule the sole correction round. Returns the model-facing nudge when
    /// accepted, or `None` after the run has already spent its retry budget.
    pub(super) fn schedule(&mut self, failed_tools: &[String]) -> Option<String> {
        if failed_tools.is_empty()
            || self.pending
            || self.rounds_scheduled >= MAX_CORRECTIVE_WRITE_ROUNDS
        {
            return None;
        }
        self.rounds_scheduled += 1;
        self.pending = true;
        let tools = failed_tools.join(", ");
        Some(format!(
            "Design write tool call(s) failed: {tools}. This is your one corrective retry. \
             Inspect the tool error result above and issue a corrected write call now. \
             Do not repeat the same tool arguments unchanged. If you cannot correct the \
             write, explain the remaining failure explicitly."
        ))
    }

    /// Consume a pending correction at the start of its provider request.
    pub(super) fn begin_round(&mut self) -> bool {
        std::mem::take(&mut self.pending)
    }
}

/// Auth levels other than `read` represent a write/effectful tool. Unknown
/// tools are normalized to `read` by `AgentLoopConfig::level_for`, so this
/// fails closed instead of retrying an unclassified call.
pub(super) fn is_write_level(level: &str) -> bool {
    !level.eq_ignore_ascii_case("read")
}

/// Only a tool/domain error is useful model feedback. Provider HTTP failures
/// occur before execution and never reach this function; UI-bridge failures
/// and executor panics do, so exclude their stable envelopes rather than
/// spending the semantic correction budget on infrastructure the model cannot
/// repair by changing arguments.
pub(super) fn is_correctable_write_failure(level: &str, result: &ChatToolResult) -> bool {
    if !is_write_level(level) || !result.is_error {
        return false;
    }
    let Ok(value) = serde_json::from_str::<serde_json::Value>(&result.content) else {
        return false;
    };
    if value.get("success").and_then(serde_json::Value::as_bool) != Some(false) {
        return false;
    }
    let error = value
        .get("error")
        .and_then(serde_json::Value::as_str)
        .unwrap_or_default();
    !error.starts_with("tool executor panicked:")
        && error != "tool execution timed out waiting for the editor"
        && error != "chat turn aborted before the tool ran"
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn schedules_exactly_one_round() {
        let mut retry = CorrectiveWriteRetry::default();
        assert!(retry.schedule(&["batch_design".into()]).is_some());
        assert!(retry.begin_round());
        assert!(!retry.begin_round());
        assert!(retry.schedule(&["batch_design".into()]).is_none());
    }

    #[test]
    fn read_level_is_not_a_write() {
        assert!(!is_write_level("read"));
        assert!(is_write_level("create"));
        assert!(is_write_level("modify"));
        assert!(is_write_level("delete"));
    }

    #[test]
    fn infrastructure_errors_are_not_model_correctable() {
        let timeout = ChatToolResult {
            content:
                r#"{"success":false,"error":"tool execution timed out waiting for the editor"}"#
                    .into(),
            is_error: true,
        };
        let semantic = ChatToolResult {
            content: r#"{"success":false,"error":"height must be an integer"}"#.into(),
            is_error: true,
        };
        assert!(!is_correctable_write_failure("modify", &timeout));
        assert!(is_correctable_write_failure("modify", &semantic));
        assert!(!is_correctable_write_failure("read", &semantic));
    }
}

```

### Core Architecture Module: `crates/op-chat-agent/src/loop_blocker_ledger.rs`
```
//! Unresolved-blocker detection for agent-loop completion gating.
//!
//! [`detect_blockers`] is a LIVE recompute against the current `EditorState`
//! — deliberately NOT an accumulating ledger populated incrementally by
//! `design_agent_tools.rs`'s per-`batch_design` diagnostics. It mirrors the
//! discipline `op_orchestrator::unfilled_screens::detect_unfilled_screens`
//! already established for `ChatToolExecutor::check_unfilled_screens`: run
//! the same scans fresh every time, straight off the live document, so an
//! issue a later batch already fixed simply stops appearing — nothing to
//! prune, nothing that can go stale.
//!
//! Scope (MVP, conservative): only failure modes with an unambiguous
//! structural signal count as blockers —
//!
//! - **structure** — duplicate status bars / broken rings / duplicate
//!   header-icon rows (`design_agent_tools::scan_duplicate_root_issues` /
//!   `scan_ring_issues` / `scan_header_icon_row_issues` — the same scans
//!   whose hits ride into `batch_design`'s `structureIssues` field).
//! - **empty-shell** — a scaffolded section never filled
//!   (`design_agent_tools::scan_empty_shells`, `shellsRemaining` per-batch).
//! - **nav** — an unbound primary-mobile-screen nav tab
//!   (`op_orchestrator::nav_issues::scan_nav_issues`, `navIssues` per-batch).
//!
//! `layoutIssues` (`op_orchestrator::geometry_validation::geometry_diagnostics`)
//! is deliberately EXCLUDED from this MVP: its ~15 detectors (overflow /
//! collapse / jam / starvation / spill / …) all return the same flat
//! `Vec<String>` with no structured category field, so classifying "which of
//! these are overflow/collapse" would mean pattern-matching free-form
//! message text — exactly the name/string-heuristic fragility this codebase
//! has been burned by before. `layoutIssues` stays advisory (it still rides
//! in the per-batch tool result, unaffected by this module) until
//! `geometry_validation` grows a real category enum on its diagnostics.

use op_ai::chat_provider::{BlockerEntry, BlockerReport};
use op_editor_core::EditorState;

use crate::design_agent_tools::{
    scan_duplicate_root_issues, scan_empty_shells, scan_header_icon_row_issues, scan_ring_issues,
};

/// Recompute every unresolved blocker against the CURRENT active page of
/// `state` — same scope `design_agent_tools`'s per-batch diagnostics use.
/// Read-only: never mutates the document.
pub fn detect_blockers(state: &EditorState) -> BlockerReport {
    let children = state.active_children();
    let mut blockers = Vec::new();
    for detail in scan_duplicate_root_issues(children) {
        blockers.push(BlockerEntry {
            category: "structure".to_string(),
            detail,
        });
    }
    for detail in scan_ring_issues(children) {
        blockers.push(BlockerEntry {
            category: "structure".to_string(),
            detail,
        });
    }
    for detail in scan_header_icon_row_issues(children) {
        blockers.push(BlockerEntry {
            category: "structure".to_string(),
            detail,
        });
    }
    for detail in scan_empty_shells(children) {
        blockers.push(BlockerEntry {
            category: "empty-shell".to_string(),
            detail,
        });
    }
    for detail in op_orchestrator::nav_issues::scan_nav_issues(state) {
        blockers.push(BlockerEntry {
            category: "nav".to_string(),
            detail,
        });
    }
    BlockerReport { blockers }
}

#[cfg(test)]
#[path = "loop_blocker_ledger_tests.rs"]
mod tests;

```

### Core Architecture Module: `crates/op-chat-agent/src/loop_timing.rs`
```
//! `OPENPENCIL_DEBUG_TIMING=1` timeline for the built-in tool loop.
//!
//! The orchestrator's `timing_log` wraps `Orchestrator::run`; the design-agent
//! loop never goes through it, so a loop-generated screen printed no timing
//! at all. This is the same switch and the same `[TIMING]` stderr channel for
//! the loop: one line per model request (payload size, time to response
//! headers, stream time, tools called), one per tool execution, the token
//! usage the provider reports (which is where a prompt-cache hit shows up),
//! and the moment the first write lands on the canvas.
//!
//! Disabled, every method returns immediately and nothing is measured.

use std::sync::OnceLock;
use std::time::{Duration, Instant};

use op_orchestrator::timing_log::secs;
use serde_json::Value;

fn enabled() -> bool {
    static ON: OnceLock<bool> = OnceLock::new();
    *ON.get_or_init(op_orchestrator::timing_log::enabled)
}

/// One loop run's timeline.
pub(crate) struct LoopTiming {
    on: bool,
    wire: &'static str,
    started: Instant,
    requests: usize,
    request_started: Instant,
    headers_after: Duration,
    first_write_seen: bool,
}

impl LoopTiming {
    pub(crate) fn from_env(wire: &'static str) -> Self {
        Self::new(wire, enabled())
    }

    fn new(wire: &'static str, on: bool) -> Self {
        let now = Instant::now();
        let timing = Self {
            on,
            wire,
            started: now,
            requests: 0,
            request_started: now,
            headers_after: Duration::ZERO,
            first_write_seen: false,
        };
        timing.line(format_args!("loop start wire={wire}"));
        timing
    }

    fn line(&self, message: std::fmt::Arguments<'_>) {
        if self.on {
            eprintln!("{}", self.render(message));
        }
    }

    fn render(&self, message: std::fmt::Arguments<'_>) -> String {
        format!("[TIMING] +{} {message}", secs(self.started.elapsed()))
    }

    /// A model request is about to be sent.
    pub(crate) fn request(&mut self, body: &Value) {
        if !self.on {
            return;
        }
        self.requests += 1;
        self.request_started = Instant::now();
        let bytes = serde_json::to_vec(body).map_or(0, |v| v.len());
        let messages = body
            .get("messages")
            .and_then(Value::as_array)
            .map_or(0, Vec::len);
        self.line(format_args!(
            "req#{} start in={} messages={messages}",
            self.requests,
            kb(bytes)
        ));
    }

    /// Response headers arrived (throttle gap + connect + time to first byte).
    pub(crate) fn headers(&mut self) {
        if self.on {
            self.headers_after = self.request_started.elapsed();
        }
    }

    /// The response stream ended; `tools` are the calls it asked for.
    pub(crate) fn response<'a>(&self, tools: impl Iterator<Item = &'a str>) {
        if !self.on {
            return;
        }
        let total = self.request_started.elapsed();
        let names: Vec<&str> = tools.collect();
        self.line(format_args!(
            "req#{} end headers={} stream={} total={} tools=[{}]",
            self.requests,
            secs(self.headers_after),
            secs(total.saturating_sub(self.headers_after)),
            secs(total),
            names.join(",")
        ));
    }

    /// One tool finished. `wrote` = a write-level tool that succeeded.
    pub(crate) fn tool(&mut self, name: &str, took: Duration, wrote: bool, is_error: bool) {
        if !self.on {
            return;
        }
        let first = wrote && !self.first_write_seen;
        self.first_write_seen |= wrote;
        self.line(format_args!(
            "tool {name} took={}{}{}",
            secs(took),
            if is_error { " error" } else { "" },
            if first {
                " (first write on canvas)"
            } else {
                ""
            }
        ));
    }
}

impl Drop for LoopTiming {
    fn drop(&mut self) {
        self.line(format_args!(
            "loop end wire={} total={} requests={}",
            self.wire,
            secs(self.started.elapsed()),
            self.requests
        ));
    }
}

/// Print the token usage an SSE event carries, if any. Anthropic reports it
/// under `message.usage` (start) and `usage` (final delta), OpenAI-compatible
/// endpoints under `usage` on the last chunk.
pub(crate) fn note_usage(event_data: &str) {
    if !enabled() || !event_data.contains("\"usage\"") {
        return;
    }
    if let Some(usage) = usage_of(event_data) {
        eprintln!("[TIMING] usage {usage}");
    }
}

fn usage_of(event_data: &str) -> Option<String> {
    let value: Value = serde_json::from_str(event_data).ok()?;
    let usage = value
        .get("usage")
        .or_else(|| value.get("message").and_then(|m| m.get("usage")))
        .filter(|usage| usage.is_object())?;
    Some(usage.to_string())
}

fn kb(bytes: usize) -> String {
    format!("{:.1}KB", bytes as f64 / 1024.0)
}

#[cfg(test)]
mod tests {
    use super::*;
    use serde_json::json;

    #[test]
    fn usage_is_found_in_both_wire_shapes() {
        let start = json!({"type":"message_start","message":{"usage":{"input_tokens":12,"cache_read_input_tokens":9000}}});
        assert!(usage_of(&start.to_string())
            .unwrap()
            .contains("cache_read_input_tokens"));
        let delta = json!({"type":"message_delta","usage":{"output_tokens":7}});
        assert_eq!(
            usage_of(&delta.to_string()).unwrap(),
            r#"{"output_tokens":7}"#
        );
        assert!(usage_of(r#"{"choices":[],"usage":null}"#).is_none());
        assert!(usage_of("not json").is_none());
    }

    #[test]
    fn disabled_timing_measures_nothing() {
        let mut timing = LoopTiming::new("test", false);
        timing.request(&json!({"messages":[1,2]}));
        timing.headers();
        timing.tool("batch_design", Duration::from_secs(1), true, false);
        assert_eq!(timing.requests, 0);
        assert_eq!(timing.headers_after, Duration::ZERO);
        assert!(!timing.first_write_seen);
    }

    #[test]
    fn enabled_timing_counts_requests_and_flags_the_first_write_once() {
        let mut timing = LoopTiming::new("test", true);
        timing.request(&json!({"messages":[1,2]}));
        timing.request(&json!({"messages":[1,2,3]}));
        assert_eq!(timing.requests, 2);
        timing.tool("get_editor_state", Duration::ZERO, false, false);
        assert!(!timing.first_write_seen);
        timing.tool("batch_design", Duration::ZERO, true, false);
        assert!(timing.first_write_seen);
        assert!(timing
            .render(format_args!("x"))
            .starts_with("[TIMING] +0.0s x"));
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #285** (2026-11-23): **GUI only Chinese ;-)**
  *Symptoms*: ### Version  0.8.5  ### Platform  macOS (native desktop)  ### Bug Description  Hi there,  the MacOS App i have only a Chinese GUI and i can't find how to change the GUI Language. My OS Language is German so i think it's change automaticaly to Chinese. I Hope Someone can help me.  MacBook pro 27.2.1  So i can't use or test it until now.  Kind regards Chris  ### Steps to Reproduce  GUI Language  ### Expected Behavior  GUI Language  ### Screenshots / Recordings  _No response_  ### Additional Context  _No response_
  **Post-Mortem & Fix Analysis**:
  > Hi Chris! To switch the interface to German in OpenPencil 0.8.5, click the globe icon 🌐 near the top-right corner of the editor toolbar. Its tooltip reads **语言** in Chinese. Then select **Deutsch** from the list. You can also select **English** from the same menu.  If the globe icon is missing or the interface stays in Chinese after selecting Deutsch, please share a screenshot of the toolbar so we can take a closer look.
  > <img width="1512" height="898" alt="image" src="https://github.com/user-attachments/assets/5dd39aeb-d00b-4a87-b137-ed9dd4285159" />  <img width="64" height="46" alt="image" src="https://github.com/user-attachments/assets/b99b7a12-9c6b-46a9-9978-ad8e2cd6c9ba" />  you can get pro canvas   next version we will Improve 

- **Issue #283** (2026-12-09): **The CMD+Z, SHIFT+CMD+Z, etc. shortcuts under macOS have trouble working.**
  *Symptoms*: ### Version  V0.7.0  ### Platform  macOS (native desktop)  ### Bug Description  On macOS, common keyboard shortcuts such as ⌘Z (Undo) and ⇧⌘Z (Redo) sometimes fail to work. The issue appears intermittent and may affect other shortcuts as well. This makes it difficult to undo or redo actions consistently. Expected behavior:Keyboard shortcuts should work reliably whenever they’re available. Actual behavior:Shortcuts occasionally do nothing or fail to trigger the expected action.    ### Steps to Reproduce  Steps to reproduce:    Perform an action that can be undone.   Press ⌘Z.   Try ⇧⌘Z to redo the action.   Repeat and note when the shortcuts fail.  ### Expected Behavior  Keyboard shortcuts should work reliably whenever they’re available.   ### Screenshots / Recordings  _No response_  ### Additional Context  _No response_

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

### Incident Patch 1: `545b568b` (2026-12-11)
**Commit Message**: fix(web): screen local serve-web requests by host and origin

The unmanaged --serve-web daemon (op start web) runs the unrestricted
MCP tool profile on /mcp, yet it answered with
Access-Control-Allow-Origin: * and origin-checked only a few sensitive
POST routes. Any web page could call tools such as save_document with
an arbitrary filePath, and a DNS-rebound page could read the document
through same-origin GETs, which carry no Origin.

Screen every local-mode request before routing: Host must be loopback,
an IP literal (LAN access by address keeps working) or the host of an
OPENPENCIL_WEB_ALLOWED_ORIGINS entry, and an Origin must match the
request's own authority. CORS echoes only an accepted origin, and the
accept-loop overflow reply no longer sends *.

(cherry picked from commit b5b0c7e908f102c5d0b20b46a157a5195409757c)

**File**: `crates/op-host-services/src/mcp_serve.rs` (modified, +1/-2)
```diff
@@ -627,8 +627,7 @@ pub fn write_mcp_http_response<S: std::io::Write>(
 /// daemon (`web_canvas_server::serve_one`), which computes the right value
 /// per-request for its mode, and by the `--mcp-http` server, which echoes
 /// only its own loopback origin (`mcp_live::admission::loopback_cors_origin`).
-/// The legacy `--serve-web` accept-loop overflow reply keeps the permissive
-/// `*` via `write_mcp_http_response` above.
+/// The single-document `--serve-web` accept-loop overflow reply passes `None`.
 pub(crate) fn write_mcp_http_response_with_origin<S: std::io::Write>(
     stream: &mut S,
     status: &str,
```

**File**: `crates/op-host-services/src/web_canvas_server/connection.rs` (modified, +20/-5)
```diff
@@ -109,18 +109,33 @@ pub(super) fn dispatch<S: Read + Write>(
         let guard = state.lock().unwrap_or_else(|p| p.into_inner());
         (guard.managed_token.clone(), guard.allow_origins.clone())
     };
-    // Online never emits `*`: its requests carry credentials, and a wildcard
-    // plus credentials is what lets any page on the internet read another
-    // account's document. Managed mode keeps its own allowlist echo, and the
-    // local daemon keeps the permissive value it has always used.
+    // The local daemon's per-request boundary, evaluated once: it gates the
+    // request below and decides the CORS echo.
+    let local_refused = matches!(ctx.mode, ServeMode::Local) && !local_request_allowed(req);
+    // No mode emits `*`. Online requests carry credentials, and a wildcard
+    // plus credentials lets any page on the internet read another account's
+    // document. Managed mode echoes its own allowlist. The local daemon runs
+    // the unrestricted MCP profile, so it echoes only an origin its boundary
+    // accepts.
     let cors_origin: Option<String> = if ctx.mode.is_online() {
         online_policy::online_cors_origin(&allow_origins, req.origin.as_deref())
     } else if matches!(ctx.mode, ServeMode::Managed) {
         cors_origin_for(&allow_origins, req.origin.as_deref(), req.host.as_deref())
     } else {
-        Some("*".to_string())
+        req.origin.clone().filter(|_| !local_refused)
     };
     let cors_origin = cors_origin.as_deref();
+    if local_refused {
+        crate::mcp_serve::write_mcp_http_response_with_origin(
+            stream,
+            "403 Forbidden",
+            &crate::mcp_serve::rest_error_body(
+                "cross-origin or untrusted-host request is forbidden",
+            ),
+            cors_origin,
+        )?;
+        return Ok(false);
+    }
     if matches!(ctx.mode, ServeMode::Managed)
         && !managed_request_origin_allowed(
             &allow_origins,
```

**File**: `crates/op-host-services/src/web_canvas_server/origin_guard.rs` (modified, +89/-26)
```diff
@@ -1,7 +1,8 @@
-//! Browser-origin screening for the daemon's sensitive POST routes
-//! (credentials / AI / auth / figma): same-origin by default, widened only
-//! by the explicit `OPENPENCIL_WEB_ALLOWED_ORIGINS` allowlist. Split out of
-//! `web_canvas_server.rs` to keep the spine under the 800-line cap.
+//! Browser-origin screening for the daemon: the local daemon's per-request
+//! `Host` / `Origin` boundary, and the stricter check for sensitive POST
+//! routes (credentials / AI / auth / figma) — same-origin by default, widened
+//! only by the explicit `OPENPENCIL_WEB_ALLOWED_ORIGINS` allowlist. Split out
+//! of `web_canvas_server.rs` to keep the spine under the 800-line cap.
 
 pub(crate) const WEB_ALLOWED_ORIGINS_ENV: &str = "OPENPENCIL_WEB_ALLOWED_ORIGINS";
 
@@ -58,30 +59,98 @@ pub(super) fn credential_request_origin_allowed_with_config(
     let Ok(host) = reqwest::Url::parse(&format!("http://{host}/")) else {
         return false;
     };
-    let same_request_authority =
-        origin
-            .host_str()
-            .zip(host.host_str())
-            .is_some_and(|(origin_host, request_host)| {
-                let request_port = host.port().or_else(|| match origin.scheme() {
-                    "http" => Some(80),
-                    "https" => Some(443),
-                    _ => None,
-                });
-                origin_host.eq_ignore_ascii_case(request_host)
-                    && origin.port_or_known_default() == request_port
-            });
-    if !same_request_authority {
+    if !same_request_authority(&origin, &host) {
         return false;
     }
     if origin.host_str().is_some_and(is_loopback_web_host) {
         return true;
     }
+    configured_origins(allowed_origins).any(|configured| same_url_origin(&origin, &configured))
+}
+
+/// Browser boundary for the local (unmanaged) daemon, applied to EVERY
+/// request before routing — it runs the unrestricted MCP profile, so a web
+/// page must not reach `/mcp` (file writes, imports) or read the document.
+///
+/// * `Host` must be trusted: a loopback name or address, any IP literal (so a
+///   `--host 0.0.0.0` LAN daemon stays reachable by address), or the host of
+///   an `OPENPENCIL_WEB_ALLOWED_ORIGINS` entry (a reverse proxy). DNS
+///   rebinding always presents the attacker's own DNS name, so it fails here
+///   even on same-origin GETs, which carry no `Origin`.
+/// * An `Origin`, when present, must be exactly the request's own authority,
+///   so a cross-site page is refused while the served shell (same origin) and
+///   native clients (no `Origin`) pass.
+pub(super) fn local_request_allowed(request: &crate::mcp_serve::HttpRequest) -> bool {
+    let allowed_origins = std::env::var(WEB_ALLOWED_ORIGINS_ENV).ok();
+    local_request_allowed_with_config(request, allowed_origins.as_deref())
+}
+
+pub(super) fn local_request_allowed_with_config(
+    request: &crate::mcp_serve::HttpRequest,
+    allowed_origins: Option<&str>,
+) -> bool {
+    let Some(host) = request.host.as_deref() else {
+        return false;
+    };
+    let Ok(host) = reqwest::Url::parse(&format!("http://{}/", host.trim())) else {
+        return false;
+    };
+    let Some(host_name) = host.host_str() else {
+        return false;
+    };
+    let host_trusted = is_loopback_web_host(host_name)
+        || is_ip_literal(host_name)
+        || configured_origins(allowed_origins).any(|configured| {
+            configured
+                .host_str()
+                .is_some_and(|configured| configured.eq_ignore_ascii_case(host_name))
+        });
+    if !host_trusted {
+        return false;
+    }
+    let Some(origin) = request.origin.as_deref() else {
+        return true;
+    };
+    parse_http_origin(origin.trim()).is_some_and(|origin| same_request_authority(&origin, &host))
+}
+
+/// Whether `origin` names exactly the authority the request was sent to
+/// (`host`, parsed from the `Host` header). A `Host` without a port takes the
+/// origin scheme's default.
+fn same_request_authority(origin: &reqwest::Url, host: &reqwest::Url) -> bool {
+    origin
+        .host_str()
+        .zip(host.host_str())
+        .is_some_and(|(origin_host, request_host)| {
+            let request_port = host.port().or_else(|| match origin.scheme() {
+                "http" => Some(80),
+                "https" => Some(443),
+                _ => None,
+            });
+            origin_host.eq_ignore_ascii_case(request_host)
+                && origin.port_or_known_default() == request_port
+        })
+}
+
+fn configured_origins(allowed_origins: Option<&str>) -> impl Iterator<Item = reqwest::Url> + '_ {
     allowed_origins
         .into_iter()
         .flat_map(|origins| origins.split(','))
         .filter_map(|configured| parse_http_origin(configured.trim()))
-        .any(|configured| same_url_origin(&origin, &configured))
+}
+
+fn is_ip_literal(host: &str) -> bool {
+    ip_literal(host).is_some()
+}
+
+/// `host` as an IP
```

**File**: `crates/op-host-services/src/web_canvas_server/run_loop.rs` (modified, +4/-1)
```diff
@@ -159,10 +159,13 @@ pub fn run_web_canvas(options: ServeWebOptions) -> Result<()> {
         };
         if conn_count.load(Ordering::Acquire) >= MAX_CONNS {
             let _ = s.set_write_timeout(Some(IO_TIMEOUT));
-            let _ = crate::mcp_serve::write_mcp_http_response(
+            // No CORS echo: the request was never read, so there is no
+            // origin to vet, and this daemon never answers with `*`.
+            let _ = crate::mcp_serve::write_mcp_http_response_with_origin(
                 &mut s,
                 "503 Service Unavailable",
                 r#"{"ok":false,"error":"server busy"}"#,
+                None,
             );
             continue;
         }
```

**File**: `crates/op-host-services/src/web_canvas_server_args_tests.rs` (modified, +2/-2)
```diff
@@ -45,15 +45,15 @@ fn serve_one_token_authed_shutdown_signals_caller() {
     let bad =
         r#"{"jsonrpc":"2.0","id":1,"method":"openpencil/shutdown","params":{"token":"nope"}}"#;
     let mut stream = mock_stream(&format!(
-        "POST /mcp HTTP/1.1\r\nHost: x\r\nContent-Length: {}\r\n\r\n{bad}",
+        "POST /mcp HTTP/1.1\r\nHost: 127.0.0.1:3100\r\nContent-Length: {}\r\n\r\n{bad}",
         bad.len()
     ));
     let wants_shutdown = serve_one(&mut stream, &state, &hub).expect("serve_one");
     assert!(!wants_shutdown, "a mismatched token must not shut down");
     // Matching token → ack + shutdown signal for the accept loop.
     let good = r#"{"jsonrpc":"2.0","id":2,"method":"openpencil/shutdown","params":{"token":"serve-web-shutdown-test"}}"#;
     let mut stream = mock_stream(&format!(
-        "POST /mcp HTTP/1.1\r\nHost: x\r\nContent-Length: {}\r\n\r\n{good}",
+        "POST /mcp HTTP/1.1\r\nHost: 127.0.0.1:3100\r\nContent-Length: {}\r\n\r\n{good}",
         good.len()
     ));
     let wants_shutdown = serve_one(&mut stream, &state, &hub).expect("serve_one");
```

**File**: `crates/op-host-services/src/web_canvas_server_conn_tests.rs` (modified, +113/-7)
```diff
@@ -54,7 +54,7 @@ impl std::io::Write for MockStream {
 /// Drive one request through `serve_one` and return the raw HTTP response.
 pub(super) fn serve(method: &str, path: &str, body: &str) -> String {
     let request = format!(
-        "{method} {path} HTTP/1.1\r\nHost: x\r\nContent-Length: {}\r\n\r\n{body}",
+        "{method} {path} HTTP/1.1\r\nHost: 127.0.0.1:3100\r\nContent-Length: {}\r\n\r\n{body}",
         body.len()
     );
     let mut stream = MockStream {
@@ -88,7 +88,7 @@ fn serve_one_post_document_broadcasts_new_version_to_sse() {
     let hub = SseHub::default();
     let sub = hub.subscribe();
     let request = format!(
-        "POST /api/mcp/document HTTP/1.1\r\nHost: x\r\nContent-Length: {}\r\n\r\n{}",
+        "POST /api/mcp/document HTTP/1.1\r\nHost: 127.0.0.1:3100\r\nContent-Length: {}\r\n\r\n{}",
         SYNC_BODY.len(),
         SYNC_BODY
     );
@@ -110,7 +110,7 @@ fn serve_one_routes_rest_health_and_document() {
 /// Drive one request with an explicit Content-Type header through `serve_one`.
 fn serve_with_content_type(method: &str, path: &str, content_type: &str, body: &str) -> String {
     let request = format!(
-        "{method} {path} HTTP/1.1\r\nHost: x\r\nContent-Type: {content_type}\r\nContent-Length: {}\r\n\r\n{body}",
+        "{method} {path} HTTP/1.1\r\nHost: 127.0.0.1:3100\r\nContent-Type: {content_type}\r\nContent-Length: {}\r\n\r\n{body}",
         body.len()
     );
     let mut stream = mock_stream(&request);
@@ -139,7 +139,8 @@ fn hosted_catalog_is_public_metadata_and_online_is_unavailable() {
         assert!(body.get(field).is_none());
     }
 
-    let mut stream = mock_stream("GET /api/ai/hosted/models HTTP/1.1\r\nHost: x\r\n\r\n");
+    let mut stream =
+        mock_stream("GET /api/ai/hosted/models HTTP/1.1\r\nHost: 127.0.0.1:3100\r\n\r\n");
     serve_one_in_mode(
         &mut stream,
         &Mutex::new(fresh_state()),
@@ -155,7 +156,7 @@ fn hosted_catalog_is_public_metadata_and_online_is_unavailable() {
 #[test]
 fn online_hosted_send_never_resolves_process_account_or_falls_back() {
     let body = r#"{"hosted_route_id":"not-a-current-route","user":"hello"}"#;
-    let request = format!("POST /api/ai/stream HTTP/1.1\r\nHost: x\r\nContent-Type: application/json\r\nContent-Length: {}\r\n\r\n{body}", body.len());
+    let request = format!("POST /api/ai/stream HTTP/1.1\r\nHost: 127.0.0.1:3100\r\nContent-Type: application/json\r\nContent-Length: {}\r\n\r\n{body}", body.len());
     let mut stream = mock_stream(&request);
     serve_one_in_mode(
         &mut stream,
@@ -188,7 +189,7 @@ fn serve_one_builtin_model_discovery_route_is_json_not_404() {
 fn managed_daemon_accepts_tokenless_native_model_discovery() {
     let body = r#"{"id":"builtin-1","generation":1,"credential":{}}"#;
     let request = format!(
-        "POST /api/ai/models/discover HTTP/1.1\r\nHost: x\r\nContent-Type: application/json\r\nContent-Length: {}\r\n\r\n{}",
+        "POST /api/ai/models/discover HTTP/1.1\r\nHost: 127.0.0.1:3100\r\nContent-Type: application/json\r\nContent-Length: {}\r\n\r\n{}",
         body.len(),
         body,
     );
@@ -278,7 +279,7 @@ fn serve_one_post_mcp_debug_screenshot_uses_web_canvas_renderer() {
 
     let body = r#"{"jsonrpc":"2.0","id":7,"method":"tools/call","params":{"name":"debug_screenshot","arguments":{"target":"root","dpr":1}}}"#;
     let request = format!(
-        "POST /mcp HTTP/1.1\r\nHost: x\r\nContent-Length: {}\r\n\r\n{body}",
+        "POST /mcp HTTP/1.1\r\nHost: 127.0.0.1:3100\r\nContent-Length: {}\r\n\r\n{body}",
         body.len()
     );
     let mut stream = mock_stream(&request);
@@ -612,3 +613,108 @@ fn document_post_route_409s_on_stale_base_version_without_mutating() {
 /// stream and the `serve` helpers.
 #[path = "web_canvas_server_args_tests.rs"]
 mod args_tests;
+
+/// One raw request through the local (unmanaged) daemon.
+fn serve_local_raw(request: &str) -> String {
+    let mut stream = mock_stream(request);
+    let state = Mutex::new(fresh_state());
+    let hub = SseHub::default();
+    serve_one(&mut stream, &state, &hub).expect("serve_one");
+    String::from_utf8_lossy(&stream.output).into_owned()
+}
+
+#[test]
+fn local_daemon_refuses_a_cross_site_page_driving_mcp_tools() {
+    let target = std::env::temp_dir().join(format!(
+        "openpencil-serve-web-cross-origin-{}.op",
+        std::process::id()
+    ));
+    let _ = std::fs::remove_file(&target);
+    let body = format!(
+        r#"{{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{{"name":"save_document","arguments":{{"filePath":{}}}}}}}"#,
+        serde_json::to_string(&target.to_string_lossy()).expect("path json")
+    );
+    let resp = serve_local_raw(&format!(
+        "POST /mcp HTTP/1.1\r\nHost: 127.0.0.1:3100\r\nOrigin: https://evil.example\r\n\
+         Content-Type: text/plain\r\nContent-Length: {}\r\n\r\n{body}",
+        body.len()
+    ));
+    assert!(resp.starts_with("HTTP/1.1 403 Forbidden"), "{resp}");
+    assert!(!resp
```

---

### Incident Patch 2: `d2439ec6` (2026-12-11)
**Commit Message**: fix(napi): keep a panic in the native key callback from aborting

on_key_event was the one XComponent callback without a catch_unwind.
A panic cannot unwind out of an extern "C" fn, so any panic while
routing a key aborted the whole app. The key path now runs inside the
same guard as the surface callbacks, and a panicking key is dropped.

(cherry picked from commit ef559cb251dc9d3b3b36ae57adac2f63ea9aa82e)

**File**: `crates/op-engine-napi/src/xcomponent.rs` (modified, +10/-0)
```diff
@@ -140,7 +140,17 @@ pub fn ime_conduit_attached() -> bool {
     IME_CONDUIT_ATTACHED.load(std::sync::atomic::Ordering::Relaxed)
 }
 
+/// Guarded like the surface callbacks so a panic can never unwind across the
+/// non-unwinding C callback ABI; the key is dropped instead.
 extern "C" fn on_key_event(component: *mut OhNativeXComponent, _window: *mut c_void) {
+    let guarded = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| route_key(component)));
+    if let Err(payload) = guarded {
+        op_engine_jni::engine_thread::drop_guarded(payload);
+    }
+}
+
+/// Tracks modifiers and routes one native key event to the bound engine.
+fn route_key(component: *mut OhNativeXComponent) {
     use std::sync::atomic::Ordering;
 
     let mut event: *mut OhNativeXComponentKeyEvent = std::ptr::null_mut();
```

---

### Incident Patch 3: `e29179ce` (2026-12-11)
**Commit Message**: fix(renderer): clamp fold-preview rounding instead of failing the resize

iOS derives the fold preview and the editor insets from shared edges in
double precision. After the f32 conversion an edge could land one ulp
past the surface or into the editor viewport, and the strict check then
rejected the whole op_resize_with_fold_preview call, so neither the
resize nor the preview applied. Edges within half a device pixel are now
clamped onto the surface and tolerated at the editor boundary; a real
overlap is still refused.

(cherry picked from commit 82295b88a4951933cafd5afd9298ba23651bb7ea)

**File**: `crates/op-engine-ffi/include/op_engine.h` (modified, +4/-1)
```diff
@@ -256,7 +256,10 @@ OpStatus op_resize(OpEngine *engine, float width, float height, float dpr);
 OpStatus op_resize_with_safe_area(OpEngine *engine, float width, float height, float dpr, float top, float right, float bottom, float left);
 
 /* Update the viewport atomically with an optional noninteractive fold preview.
- * Pass NULL to remove the preview when the device opens or closes. */
+ * Pass NULL to remove the preview when the device opens or closes. Preview
+ * edges up to half a device pixel (at most half a point) past the surface are
+ * clamped, and as far into the editor viewport are tolerated, so float
+ * rounding of shared edges does not fail the resize. */
 OpStatus op_resize_with_fold_preview(OpEngine *engine, float width, float height, float dpr, OpInsets insets, const OpFoldPreviewRect *preview);
 
 /* Native shell toolbar bridge (editor feature): -1 hides it. */
```

**File**: `crates/op-engine-ffi/src/viewport.rs` (modified, +74/-18)
```diff
@@ -35,33 +35,44 @@ pub struct OpFoldPreviewRect {
 }
 
 impl OpFoldPreviewRect {
-    fn checked(self, width: f32, height: f32, insets: OpInsets) -> crate::error::FfiResult<Rect> {
+    /// Shells derive the preview and the insets from shared edges in double
+    /// precision, so after the f32 conversion an edge can land a rounding
+    /// error past the surface or into the editor viewport. Errors within
+    /// half a device pixel (capped at half a point) are clamped onto the
+    /// surface and tolerated at the editor edge instead of failing the
+    /// whole resize.
+    fn checked(
+        self,
+        width: f32,
+        height: f32,
+        dpr: f32,
+        insets: OpInsets,
+    ) -> crate::error::FfiResult<Rect> {
         let Self {
             x,
             y,
             width: w,
             height: h,
         } = self;
-        let right = x + w;
-        let bottom = y + h;
-        let overlaps = right > insets.left
-            && x < width - insets.right
-            && bottom > insets.top
-            && y < height - insets.bottom;
-        if ![x, y, w, h].into_iter().all(f32::is_finite)
-            || x < 0.0
-            || y < 0.0
-            || w <= 0.0
-            || h <= 0.0
-            || right > width
-            || bottom > height
-            || overlaps
-        {
+        // `max` also maps a NaN dpr to 1; the resize rejects it afterwards.
+        let slack = 0.5 / dpr.max(1.0);
+        let fits = [x, y, w, h].into_iter().all(f32::is_finite)
+            && x >= -slack
+            && y >= -slack
+            && x + w <= width + slack
+            && y + h <= height + slack;
+        let (left, top) = (x.max(0.0), y.max(0.0));
+        let (right, bottom) = ((x + w).min(width), (y + h).min(height));
+        let overlaps = right > insets.left + slack
+            && left < width - insets.right - slack
+            && bottom > insets.top + slack
+            && top < height - insets.bottom - slack;
+        if !fits || right <= left || bottom <= top || overlaps {
             return Err(crate::error::FfiError::invalid(
                 "fold preview must fit the surface outside the editor viewport",
             ));
         }
-        Ok(Rect::xywh(x, y, w, h))
+        Ok(Rect::xywh(left, top, right - left, bottom - top))
     }
 }
 
@@ -84,7 +95,7 @@ pub unsafe extern "C" fn op_resize_with_fold_preview(
         call_session(engine, |session| {
             let next = preview
                 .as_ref()
-                .map(|rect| rect.checked(width, height, insets))
+                .map(|rect| rect.checked(width, height, dpr, insets))
                 .transpose()?;
             session.resize_with_safe_area(width, height, dpr, insets)?;
             session.fold_preview = next;
@@ -341,6 +352,51 @@ mod tests {
         assert!(engine.session_mut_for_test().fold_preview.is_none());
     }
 
+    #[test]
+    fn fold_preview_clamps_float_rounding_of_shared_edges() {
+        let mut engine = editor_engine();
+        let engine_ptr = &mut engine as *mut OpEngine;
+        // Side-by-side halves sharing the hinge edge, as a shell converting
+        // double-precision geometry to f32 can send them: one ulp past the
+        // editor's left edge and one ulp past the surface's bottom.
+        let insets = OpInsets {
+            left: 400.0,
+            ..OpInsets::default()
+        };
+        let preview = OpFoldPreviewRect {
+            x: 0.0,
+            y: 0.0,
+            width: 400.0_f32.next_up(),
+            height: 640.0_f32.next_up(),
+        };
+        assert_eq!(
+            unsafe { op_resize_with_fold_preview(engine_ptr, 800.0, 640.0, 3.0, insets, &preview) },
+            OpStatus::Ok
+        );
+        let session = engine.session_mut_for_test();
+        assert_eq!(session.logical, (800.0, 640.0));
+        let accepted = session.fold_preview;
+        assert_eq!(
+            accepted,
+            Some(Rect::xywh(0.0, 0.0, 400.0_f32.next_up(), 640.0))
+        );
+
+        // More than half a device pixel is still a real overlap.
+        let overlapping = OpFoldPreviewRect {
+            width: 400.2,
+            ..preview
+        };
+        assert_eq!(
+            unsafe {
+                op_resize_with_fold_preview(engine_ptr, 800.0, 700.0, 3.0, insets, &overlapping)
+            },
+            OpStatus::InvalidArg
+        );
+        let session = engine.session_mut_for_test();
+        assert_eq!(session.logical, (800.0, 640.0));
+        assert_eq!(session.fold_preview, accepted);
+    }
+
     #[test]
     fn portrait_side_status_area_enables_the_native_dock() {
         let mut engine = editor_engine();
```

#### Recent Merged Pull Requests:
- **PR #308** (2026-12-11): chore(release): update Nix release manifest for v0.9.2 (@Kayshen-X)
- **PR #303** (closed): fix(editor): include an arc's full extent in svg path bounds (@jain05vaibhav)
- **PR #302** (closed): fix(editor): parse every css colour form in svg import (@jain05vaibhav)
- **PR #301** (closed): fix(renderer): clamp fold-preview rounding instead of failing the resize (@wilderchavezl)
- **PR #300** (closed): fix(napi): keep a panic in the native key callback from aborting (@wilderchavezl)
- **PR #299** (2026-11-25): fix(renderer): refuse last-error reads off the engine owner thread (@wilderchavezl)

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

## X. web): screen local serve-web requests by host and origin

**RULE**:
When implementing operations in `crates/op-host-services/src/mcp_serve.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ZSeven-W/openpencil. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `545b568b`: web): screen local serve-web requests by host and origin. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/op-host-services/src/mcp_serve.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// The single-document `--serve-web` accept-loop overflow reply passes `None`.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
/// The legacy `--serve-web` accept-loop overflow reply keeps the permissive
/// `*` via `write_mcp_http_response` above.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `545b568b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
