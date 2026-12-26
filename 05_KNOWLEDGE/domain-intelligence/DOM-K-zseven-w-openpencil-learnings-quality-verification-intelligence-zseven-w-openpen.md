# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: zseven-w-openpencil-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zseven-w-openpencil-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T05:35:06.491Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zseven-w-openpencil-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zseven-w-openpencil-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T05:35:06.491Z`  
> **Learning ID**: `LEARN-EVO-zseven-w-openpencil-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), E (Creative Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zseven-w-openpencil-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zseven-w-openpencil-learnings.md`  
> **Source**: github ([https://github.com/ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil))  
> **Source Version**: `108718ec`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T08:35:22.889Z  
> **Learning ID**: `learn-github-zseven-w-op-studio`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): ZSeven-W/op-studio

> **Canonical Artifact**: `07_PROJECT_LEARNING/zseven-w-openpencil-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T08:35:07.715Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ZSeven-W/op-studio`
- **Description**: OP Studio (formerly OpenPencil) is an open-source AI-native editor for vector design, prototypes and editable 3D scenes. Built with Rust and Jian, with a built-in MCP server and GLB export.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 7955 stars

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

### Core Architecture Module: `crates/op-board-renderer/src/audit.rs`
```
//! The limits a document must respect before it is painted.

use base64::Engine as _;
use jian_ops_schema::PenDocument;
use serde::Serialize;
use serde_json::Value;

use crate::RenderError;

pub const MAX_DOCUMENT_BYTES: usize = 32 * 1024 * 1024;
pub const MAX_NODES: usize = 20_000;
pub const MAX_IMAGE_MEGAPIXELS: f64 = 16.0;

#[derive(Debug, Default, PartialEq, Serialize)]
pub struct Audit {
    pub node_count: usize,
    pub max_image_megapixels: f64,
}

/// Counts nodes and checks every image source in `document`.
pub fn audit(document: &PenDocument) -> Result<Audit, RenderError> {
    let value = serde_json::to_value(document)
        .map_err(|error| RenderError::InvalidDocument(error.to_string()))?;
    let mut audit = Audit::default();
    // An explicit stack: nesting is chosen by whoever wrote the document.
    let mut pending = vec![&value];
    while let Some(value) = pending.pop() {
        match value {
            Value::Array(items) => pending.extend(items),
            Value::Object(members) => {
                let kind = members.get("type").and_then(Value::as_str);
                if kind.is_some() && members.get("id").is_some_and(Value::is_string) {
                    audit.node_count += 1;
                    if audit.node_count > MAX_NODES {
                        return Err(RenderError::TooManyNodes);
                    }
                }
                if matches!(kind, Some("image" | "video")) {
                    for key in ["src", "url", "poster"] {
                        if let Some(source) = members.get(key).and_then(Value::as_str) {
                            let megapixels = check_source(source)?;
                            audit.max_image_megapixels = audit.max_image_megapixels.max(megapixels);
                        }
                    }
                }
                pending.extend(members.values());
            }
            _ => {}
        }
    }
    Ok(audit)
}

/// Accepts an embedded or empty source and returns its megapixels.
fn check_source(source: &str) -> Result<f64, RenderError> {
    let source = source.trim();
    if source.is_empty() {
        return Ok(0.0);
    }
    let lower: String = source.chars().take(16).collect::<String>().to_lowercase();
    if lower.starts_with("data:") {
        return embedded_megapixels(source);
    }
    if lower.starts_with("//") || lower.contains("://") && !lower.starts_with("file:") {
        return Err(RenderError::ExternalUrl);
    }
    Err(RenderError::LocalPath)
}

fn embedded_megapixels(source: &str) -> Result<f64, RenderError> {
    let Some((header, body)) = source.split_once(',') else {
        return Ok(0.0);
    };
    // Vector images have no pixels of their own.
    if !header.to_lowercase().ends_with(";base64") {
        return Ok(0.0);
    }
    let bytes = base64::engine::general_purpose::STANDARD
        .decode(body.trim())
        .map_err(|_| RenderError::InvalidDocument("an embedded image is damaged".into()))?;
    let megapixels = op_util::encoded_image_dimensions(&bytes).map_or(0.0, |(width, height)| {
        f64::from(width) * f64::from(height) / 1e6
    });
    if megapixels > MAX_IMAGE_MEGAPIXELS {
        return Err(RenderError::ImageTooLarge);
    }
    Ok(megapixels)
}

#[cfg(test)]
mod tests {
    use super::*;

    fn document(children: &str) -> PenDocument {
        op_pen_loader::load_canonical(&format!(r#"{{"version":"1.0.0","children":[{children}]}}"#))
            .expect("fixture parses")
            .value
    }

    fn image(source: &str) -> PenDocument {
        document(&format!(
            r#"{{"type":"image","id":"i1","src":"{source}","width":10,"height":10}}"#
        ))
    }

    #[test]
    fn external_and_local_images_are_refused() {
        for source in ["https://example.test/a.png", "//example.test/a.png"] {
            assert!(matches!(
                audit(&image(source)),
                Err(RenderError::ExternalUrl)
            ));
        }
        for source in ["/etc/passwd", "file:///etc/passwd", "../a.png", "a.png"] {
            assert!(matches!(audit(&image(source)), Err(RenderError::LocalPath)));
        }
    }

    #[test]
    fn a_fill_image_is_checked_like_an_image_node() {
        let fill = document(
            r#"{"type":"frame","id":"f1","width":10,"height":10,
                "fill":[{"type":"image","url":"https://example.test/a.png"}]}"#,
        );
        assert!(matches!(audit(&fill), Err(RenderError::ExternalUrl)));
    }

    #[test]
    fn oversized_images_are_refused_by_their_header() {
        let mut png = b"\x89PNG\r\n\x1a\n\0\0\0\rIHDR".to_vec();
        png.extend(8000u32.to_be_bytes());
        png.extend(8000u32.to_be_bytes());
        png.extend([8, 6, 0, 0, 0, 0, 0, 0, 0]);
        let encoded = base64::engine::general_purpose::STANDARD.encode(png);
        assert!(matches!(
            audit(&image(&format!("data:image/png;base64,{encoded}"))),
            Err(RenderError::ImageTooLarge)
        ));
    }

    #[test]
    fn nodes_are_counted_at_every_depth() {
        let nested = document(
            r#"{"type":"frame","id":"f1","width":10,"height":10,"children":[
                {"type":"rectangle","id":"r1","width":1,"height":1},
                {"type":"rectangle","id":"r2","width":1,"height":1}]}"#,
        );
        assert_eq!(audit(&nested).expect("within limits").node_count, 3);
        let many: Vec<String> = (0..=MAX_NODES)
            .map(|index| format!(r#"{{"type":"rectangle","id":"r{index}","width":1,"height":1}}"#))
            .collect();
        assert!(matches!(
            audit(&document(&many.join(","))),
            Err(RenderError::TooManyNodes)
        ));
    }
}

```

### Core Architecture Module: `crates/op-board-renderer/src/fonts.rs`
```
//! Which font families a document asks for and which ones are missing here.

use std::collections::{BTreeMap, BTreeSet};
use std::path::Path;

use jian_text::{concrete_family_candidates, FontSystem};
use op_editor_ui::layout_scene::{NodeKind, SceneNode};
use serde::Serialize;

const FALLBACK_FAMILY: &str = "Inter";
const DEFAULT_WEIGHT: u16 = 400;

#[derive(Debug, Default, Serialize)]
pub struct FontReport {
    pub used_families: Vec<String>,
    pub substitutions: Vec<FontSubstitution>,
}

/// Loads every font file of `directory` in name order, so a server without the
/// editor's fonts still lays text out the way the editor does.
pub fn load_directory(directory: &Path) -> std::io::Result<()> {
    let mut files: Vec<_> = std::fs::read_dir(directory)?
        .collect::<Result<Vec<_>, _>>()?
        .into_iter()
        .map(|entry| entry.path())
        .filter(|path| {
            path.extension()
                .is_some_and(|extension| extension == "ttf" || extension == "otf")
        })
        .collect();
    files.sort();
    let fonts = files.iter().map(std::fs::read).collect::<Result<_, _>>()?;
    op_pen_loader::register_bundled_fonts(fonts);
    Ok(())
}

/// A family this machine does not have. The author has to look at the preview
/// because another face changes widths and line breaks.
#[derive(Debug, PartialEq, Serialize)]
pub struct FontSubstitution {
    pub requested_family: String,
    pub requested_weight: u16,
    pub fallback_family: String,
    pub affected_node_count: usize,
}

pub fn report<'a>(roots: impl Iterator<Item = &'a SceneNode>) -> FontReport {
    let mut system = FontSystem::new();
    let mut used = BTreeSet::new();
    let mut missing: BTreeMap<(String, u16), (String, usize)> = BTreeMap::new();
    let mut pending: Vec<&SceneNode> = roots.collect();
    while let Some(node) = pending.pop() {
        pending.extend(node.children.iter().filter(|child| !child.hidden));
        // Icons name their glyph set where text names its font.
        if node.kind != NodeKind::Text || node.text.as_deref().is_none_or(str::is_empty) {
            continue;
        }
        let candidates = concrete_family_candidates(Some(&node.font_family));
        let Some(requested) = candidates.first() else {
            continue;
        };
        let available = candidates.iter().find(|family| system.has_family(family));
        used.insert(available.unwrap_or(requested).clone());
        if available == Some(requested) {
            continue;
        }
        let weight = match node.font_weight {
            0 => DEFAULT_WEIGHT,
            weight => weight.clamp(100, 900),
        };
        let fallback = available.map_or(FALLBACK_FAMILY, String::as_str);
        missing
            .entry((requested.clone(), weight))
            .or_insert_with(|| (fallback.to_owned(), 0))
            .1 += 1;
    }
    FontReport {
        used_families: used.into_iter().filter(|name| fits(name)).collect(),
        substitutions: missing
            .into_iter()
            .filter(|((family, _), _)| fits(family))
            .map(|((family, weight), (fallback, count))| FontSubstitution {
                requested_family: family,
                requested_weight: weight,
                fallback_family: fallback,
                affected_node_count: count,
            })
            .collect(),
    }
}

/// The contract allows names of 1 to 128 characters.
fn fits(name: &str) -> bool {
    (1..=128).contains(&name.chars().count())
}

```

### Core Architecture Module: `crates/op-board-renderer/src/lib.rs`
```
//! Renders the boards of one `.op` document to JPEG files.
//!
//! The document comes from a stranger, so it is checked against hard limits
//! before anything is painted, and it may only use the images it embeds.

mod audit;
mod fonts;
mod pixels;

use std::collections::BTreeSet;
use std::path::Path;

use op_editor_core::preview_slideshow::active_page_boards;
use op_editor_core::{EditorState, PenNodeExt};
use op_editor_ui::layout_scene::{SceneNode, ScenePage};
use op_editor_ui::Rect;
use op_render_export::{
    encode_rgba8, page_bounds, with_default_wgpu_rasterizer, ExportError, RasterFormat, Rgba8Frame,
};
use serde::Serialize;

pub use audit::{Audit, MAX_DOCUMENT_BYTES, MAX_IMAGE_MEGAPIXELS, MAX_NODES};
pub use fonts::{load_directory as load_fonts, FontReport, FontSubstitution};

/// Most boards one document may publish.
pub const MAX_BOARDS: usize = 40;
/// Width a rendered board aims for, in pixels.
const IMAGE_WIDTH: f32 = 1920.0;
/// Small boards, such as phone screens, are enlarged at most this much.
const MAX_SCALE: f32 = 2.0;
/// The manifest allows no image with a longer side.
const MAX_IMAGE_SIDE: u32 = 16_384;
const TILE_HEIGHT: u32 = 4096;
const THUMB_WIDTH: u32 = 640;
const OG_SIZE: (u32, u32) = (1200, 630);

/// Why a document produced no preview. The names are the failure codes of the
/// community's render contract.
#[derive(Debug, thiserror::Error)]
pub enum RenderError {
    #[error("the document is larger than {MAX_DOCUMENT_BYTES} bytes")]
    FileTooLarge,
    #[error("the document cannot be read: {0}")]
    InvalidDocument(String),
    #[error("the document refers to a local file")]
    LocalPath,
    #[error("the document refers to an external image")]
    ExternalUrl,
    #[error("the document has more than {MAX_NODES} nodes")]
    TooManyNodes,
    #[error("the document has more than {MAX_BOARDS} boards")]
    TooManyBoards,
    #[error("an image has more than {MAX_IMAGE_MEGAPIXELS} megapixels")]
    ImageTooLarge,
    #[error("rendering failed: {0}")]
    Engine(String),
}

impl RenderError {
    pub fn code(&self) -> &'static str {
        match self {
            Self::FileTooLarge => "FILE_TOO_LARGE",
            Self::InvalidDocument(_) => "INVALID_OP_SCHEMA",
            Self::LocalPath => "FORBIDDEN_LOCAL_PATH",
            Self::ExternalUrl => "FORBIDDEN_EXTERNAL_URL",
            Self::TooManyNodes => "LIMIT_NODES_EXCEEDED",
            Self::TooManyBoards => "LIMIT_BOARDS_EXCEEDED",
            Self::ImageTooLarge => "LIMIT_IMAGE_MP_EXCEEDED",
            Self::Engine(_) => "RENDER_ENGINE_ERROR",
        }
    }
}

impl From<ExportError> for RenderError {
    fn from(error: ExportError) -> Self {
        Self::Engine(error.to_string())
    }
}

/// One written image, named relative to the output directory.
#[derive(Debug, Serialize)]
pub struct Image {
    pub file: String,
    pub width: u32,
    pub height: u32,
}

#[derive(Debug, Serialize)]
pub struct Board {
    pub id: String,
    pub name: String,
    pub width: f32,
    pub height: f32,
    pub background: String,
    pub image: Image,
    pub thumb: Image,
}

/// Everything the worker needs to describe the result.
#[derive(Debug, Serialize)]
pub struct Report {
    pub engine_version: &'static str,
    pub audit: Audit,
    pub boards: Vec<Board>,
    pub cover: String,
    pub og_image: Image,
    pub fonts: FontReport,
}

/// A board that is about to be painted.
struct Target {
    id: String,
    name: String,
    bounds: Rect,
    background: [u8; 3],
    nodes: Vec<SceneNode>,
}

/// Renders every board of `source` into `output`. `cover` names the board the
/// author chose for the social image; an unknown one falls back to the first.
pub fn render_document(
    source: &str,
    cover: Option<&str>,
    output: &Path,
) -> Result<Report, RenderError> {
    if source.len() > MAX_DOCUMENT_BYTES {
        return Err(RenderError::FileTooLarge);
    }
    let document = op_pen_loader::load_canonical(source)
        .map_err(|error| RenderError::InvalidDocument(error.to_string()))?
        .value;
    let audit = audit::audit(&document)?;
    let targets = collect_targets(EditorState::from_document(document))?;
    let fonts = fonts::report(targets.iter().flat_map(|target| &target.nodes));
    let cover = targets
        .iter()
        .position(|target| Some(target.id.as_str()) == cover)
        .unwrap_or(0);

    let mut boards = Vec::with_capacity(targets.len());
    let mut og_image = None;
    for (index, target) in targets.iter().enumerate() {
        let frame = paint(target)?;
        if index == cover {
            let social = pixels::contain(&frame, OG_SIZE, target.background);
            og_image = Some(write(output, "og.jpg".into(), &social)?);
        }
        let thumb = pixels::thumbnail(&frame, THUMB_WIDTH);
        boards.push(Board {
            id: target.id.clone(),
            name: target.name.chars().take(200).collect(),
            width: target.bounds.size.x,
            height: target.bounds.size.y,
            background: hex(target.background),
            image: write(output, format!("board-{index}.jpg"), &frame)?,
            thumb: write(output, format!("thumb-{index}.jpg"), &thumb)?,
        });
    }
    Ok(Report {
        engine_version: env!("CARGO_PKG_VERSION"),
        audit,
        cover: targets[cover].id.clone(),
        og_image: og_image.ok_or_else(|| RenderError::Engine("no cover".into()))?,
        boards,
        fonts,
    })
}

/// The top-level frames of every page, in document order. A page without any
/// frame counts as one board.
fn collect_targets(mut state: EditorState) -> Result<Vec<Target>, RenderError> {
    let mut targets = Vec::new();
    for page_index in 0..state.doc.pages.as_ref().map_or(1, Vec::len) {
        state.ui.active_page_index = page_index;
        let frames = active_page_boards(&state);
        let scene = op_pen_loader::editor_state_to_active_page_export_layout_scene(&state);
        let Some(page) = scene.active_page() else {
            continue;
        };
        let before = targets.len();
        targets.extend(
            frames
                .iter()
                .filter_map(|id| page.find(id))
                .filter(|node| !node.hidden)
                .filter_map(|node| frame_target(node, authored_name(&state, &node.id))),
        );
        if targets.len() == before {
            targets.extend(page_target(page));
        }
        // Later work refers to boards by id, so an id may stand for one only.
        let mut seen = BTreeSet::new();
        targets.retain(|target| {
            (1..=128).contains(&target.id.chars().count()) && seen.insert(target.id.clone())
        });
        if targets.len() > MAX_BOARDS {
            return Err(RenderError::TooManyBoards);
        }
    }
    if targets.is_empty() {
        return Err(RenderError::InvalidDocument(
            "it has no visible content".into(),
        ));
    }
    Ok(targets)
}

fn paintable(bounds: Rect) -> bool {
    [
        bounds.origin.x,
        bounds.origin.y,
        bounds.size.x,
        bounds.size.y,
    ]
    .iter()
    .all(|value| value.is_finite())
        && bounds.size.x >= 1.0
        && bounds.size.y >= 1.0
}

fn authored_name(state: &EditorState, id: &str) -> String {
    state
        .active_children()
        .iter()
        .find(|node| node.id_str() == id)
        .and_then(|node| node.base().name.clone())
        .unwrap_or_default()
}

fn frame_target(node: &SceneNode, name: String) -> Option<Target> {
    paintable(node.bounds).then(|| Target {
        id: node.id.clone(),
        name,
        bounds: node.bounds,
        background: background(node),
        nodes: vec![node.clone()],
    })
}

fn page_target(page: &ScenePage) -> Option<Target> {
    let bounds = page_bounds(page).filter(|bounds| paintable(*bounds))?;
    Some(Target {
        id: page.id.clone(),
        name: page.name.clone(),
        bounds,
        background: [255; 3],
        nodes: page.children.clone(),
    })
}

/// The board's own colour, or white when a visitor would see through it.
fn background(node: &SceneNode) -> [u8; 3] {
    match node.fill {
        Some(fill) if fill.a >= 0.999 => {
            [fill.r, fill.g, fill.b].map(|part| (part.clamp(0.0, 1.0) * 255.0).round() as u8)
        }
        _ => [255; 3],
    }
}

fn hex([red, green, blue]: [u8; 3]) -> String {
    format!("#{red:02x}{green:02x}{blue:02x}")
}

/// The scale one board is painted at.
fn scale_for(bounds: Rect) -> f32 {
    (IMAGE_WIDTH / bounds.size.x)
        .min(MAX_IMAGE_SIDE as f32 / bounds.size.y)
        .min(MAX_SCALE)
}

/// Paints a board in horizontal tiles, because a long page can be taller than
/// the largest texture a GPU offers.
fn paint(target: &Target) -> Result<Rgba8Frame, RenderError> {
    let bounds = target.bounds;
    let scale = scale_for(bounds);
    let pixels_of = |length: f32| ((length * scale).round() as u32).clamp(1, MAX_IMAGE_SIDE);
    let (width, height) = (pixels_of(bounds.size.x), pixels_of(bounds.size.y));
    let mut pixels = Vec::with_capacity(width as usize * height as usize * 4);
    let mut top = 0;
    while top < height {
        let rows = (height - top).min(TILE_HEIGHT);
        let mut tile = bounds;
        tile.origin.y += top as f32 / scale;
        tile.size.x = width as f32 / scale;
        tile.size.y = rows as f32 / scale;
        // JPEG has no alpha, so transparent boards are painted on white.
        let frame = with_default_wgpu_rasterizer(|rasterizer| {
            rasterizer.render_nodes_rgba8_with_margin(&target.nodes, tile, scale, 0.0, false)
        })?;
        if (frame.width, frame.height) != (width, rows) {
            return Err(RenderError::Engine("a tile has the wrong size".into()));
        }
        pixels.extend(frame.pixels);
        top += rows;
    }
    Ok(Rgba8Frame {
        width,
        height,
        pixels,
    })
}

fn write(output: &Path, file: String, frame: &Rgba8Frame) -> Res
```

### Core Architecture Module: `crates/op-board-renderer/src/main.rs`
```
//! `op-board-renderer --input FILE --output-dir DIR [--cover BOARD_ID]`
//!
//! Prints one JSON document: the report, or `failure_code` and `detail` with
//! exit status 3 when the document itself is at fault or cannot be painted.
//! Fonts come from the system and from a `fonts` directory beside the program.

use std::path::PathBuf;
use std::process::ExitCode;

use op_board_renderer::{load_fonts, render_document, RenderError, Report, MAX_DOCUMENT_BYTES};

const USAGE: &str = "usage: op-board-renderer --input FILE --output-dir DIR [--cover BOARD_ID]";

#[derive(Debug, Default)]
struct Arguments {
    input: PathBuf,
    output: PathBuf,
    cover: Option<String>,
}

fn parse(mut arguments: impl Iterator<Item = String>) -> Option<Arguments> {
    let mut parsed = Arguments::default();
    while let Some(name) = arguments.next() {
        let value = arguments.next()?;
        match name.as_str() {
            "--input" => parsed.input = value.into(),
            "--output-dir" => parsed.output = value.into(),
            "--cover" => parsed.cover = Some(value),
            _ => return None,
        }
    }
    (!parsed.input.as_os_str().is_empty() && !parsed.output.as_os_str().is_empty())
        .then_some(parsed)
}

fn load_bundled_fonts() -> std::io::Result<()> {
    let Some(directory) = std::env::current_exe()?
        .parent()
        .map(|parent| parent.join("fonts"))
        .filter(|directory| directory.is_dir())
    else {
        return Ok(());
    };
    load_fonts(&directory)
}

fn run(arguments: &Arguments) -> Result<Report, RenderError> {
    let unreadable = |error: std::io::Error| RenderError::InvalidDocument(error.to_string());
    let size = std::fs::metadata(&arguments.input)
        .map_err(unreadable)?
        .len();
    if size > MAX_DOCUMENT_BYTES as u64 {
        return Err(RenderError::FileTooLarge);
    }
    let source = std::fs::read_to_string(&arguments.input).map_err(unreadable)?;
    render_document(&source, arguments.cover.as_deref(), &arguments.output)
}

fn main() -> ExitCode {
    let Some(arguments) = parse(std::env::args().skip(1)) else {
        eprintln!("{USAGE}");
        return ExitCode::from(2);
    };
    op_pen_loader::use_jian_text_measure_backend();
    if let Err(error) = load_bundled_fonts() {
        eprintln!("op-board-renderer: cannot load the bundled fonts: {error}");
        return ExitCode::FAILURE;
    }
    match run(&arguments) {
        Ok(report) => {
            println!(
                "{}",
                serde_json::to_string(&report).expect("the report has only string keys")
            );
            ExitCode::SUCCESS
        }
        Err(error) => {
            println!(
                "{}",
                serde_json::json!({ "failure_code": error.code(), "detail": error.to_string() })
            );
            ExitCode::from(3)
        }
    }
}

```

### Core Architecture Module: `crates/op-board-renderer/src/pixels.rs`
```
//! Small raster operations on opaque RGBA frames.

use op_render_export::Rgba8Frame;

/// Tall boards are cut to this many widths before they become a thumbnail.
const THUMB_MAX_RATIO: u32 = 2;

/// Shrinks a frame to `width`, keeping the top of a tall board.
pub fn thumbnail(frame: &Rgba8Frame, width: u32) -> Rgba8Frame {
    let rows = frame
        .height
        .min(frame.width.saturating_mul(THUMB_MAX_RATIO));
    let width = width.min(frame.width);
    resize(frame, rows, width, scaled(rows, width, frame.width))
}

/// Fits the frame into `size` on a plain background. A tall board shows its
/// top instead of becoming a thin strip.
pub fn contain(frame: &Rgba8Frame, size: (u32, u32), background: [u8; 3]) -> Rgba8Frame {
    let (width, height) = size;
    let rows = frame.height.min(scaled(3, frame.width, 4));
    let mut inner = (scaled(frame.width, height, rows), height);
    if inner.0 > width {
        inner = (width, scaled(rows, width, frame.width).min(height));
    }
    let content = resize(frame, rows, inner.0, inner.1);
    let [red, green, blue] = background;
    let mut pixels = [red, green, blue, 255].repeat(width as usize * height as usize);
    let left = ((width - inner.0) / 2) as usize;
    let top = ((height - inner.1) / 2) as usize;
    let stride = inner.0 as usize * 4;
    for (row, line) in content.pixels.chunks_exact(stride).enumerate() {
        let start = ((top + row) * width as usize + left) * 4;
        pixels[start..start + stride].copy_from_slice(line);
    }
    Rgba8Frame {
        width,
        height,
        pixels,
    }
}

fn scaled(value: u32, numerator: u32, denominator: u32) -> u32 {
    let result = u64::from(value) * u64::from(numerator) / u64::from(denominator.max(1));
    u32::try_from(result).unwrap_or(u32::MAX).max(1)
}

/// Averages the source pixels below each target pixel, using only the first
/// `rows` rows of the source.
fn resize(frame: &Rgba8Frame, rows: u32, width: u32, height: u32) -> Rgba8Frame {
    let span = |index: u32, target: u32, source: u32| {
        let start = u64::from(index) * u64::from(source) / u64::from(target);
        let end = (u64::from(index) + 1) * u64::from(source) / u64::from(target);
        start as usize..end.max(start + 1) as usize
    };
    let stride = frame.width as usize * 4;
    let mut pixels = Vec::with_capacity(width as usize * height as usize * 4);
    for y in 0..height {
        for x in 0..width {
            let columns = span(x, width, frame.width);
            let mut sum = [0u64; 3];
            let mut count = 0u64;
            for row in span(y, height, rows) {
                let line = &frame.pixels[row * stride..][columns.start * 4..columns.end * 4];
                for pixel in line.chunks_exact(4) {
                    for (total, part) in sum.iter_mut().zip(pixel) {
                        *total += u64::from(*part);
                    }
                    count += 1;
                }
            }
            pixels.extend(sum.map(|total| ((total + count / 2) / count) as u8));
            pixels.push(255);
        }
    }
    Rgba8Frame {
        width,
        height,
        pixels,
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    fn halves(width: u32, height: u32) -> Rgba8Frame {
        let pixels = (0..height)
            .flat_map(|row| {
                let shade = if row < height / 2 { 0 } else { 200 };
                [shade, shade, shade, 255].repeat(width as usize)
            })
            .collect();
        Rgba8Frame {
            width,
            height,
            pixels,
        }
    }

    #[test]
    fn a_thumbnail_keeps_the_shape_of_a_board() {
        let small = thumbnail(&halves(1920, 1080), 640);
        assert_eq!((small.width, small.height), (640, 360));
        assert_eq!(small.pixels[0], 0);
        assert_eq!(small.pixels[small.pixels.len() - 4], 200);
        assert_eq!(small.pixels.len(), 640 * 360 * 4);
    }

    #[test]
    fn a_thumbnail_shows_the_top_of_a_tall_board() {
        let small = thumbnail(&halves(100, 1000), 640);
        assert_eq!((small.width, small.height), (100, 200));
        assert!(small.pixels.chunks_exact(4).all(|pixel| pixel[0] == 0));
    }

    #[test]
    fn the_social_image_is_filled_and_centred() {
        for (width, height) in [(1920, 1080), (300, 9000), (4000, 50), (1, 1)] {
            let social = contain(&halves(width, height), (1200, 630), [10, 20, 30]);
            assert_eq!((social.width, social.height), (1200, 630));
            assert_eq!(social.pixels.len(), 1200 * 630 * 4);
        }
        let social = contain(&halves(1920, 1080), (1200, 630), [10, 20, 30]);
        assert_eq!(&social.pixels[..4], &[10, 20, 30, 255]);
        assert_eq!(social.pixels[600 * 4], 0);
    }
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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #362** (2026-12-23): **.pen 文件无法解析 tpye: "page"**
  *Symptoms*: ### Version  latest  ### Platform  Windows (native desktop)  ### Bug Description  <img width="459" height="273" alt="image" src="https://github.com/user-attachments/assets/8251614d-8687-4921-831b-9f0d1f980604" />  ### Steps to Reproduce  打开有 type:page 的.pen文件  ### Expected Behavior  能够正常解析  ### Screenshots / Recordings  _No response_  ### Additional Context  _No response_

- **Issue #349** (2026-12-23): **大文件渲染性能很差**
  *Symptoms*: ### Version  0.10.0  ### Platform  macOS (native desktop)  ### Bug Description  <img width="2952" height="1152" alt="image" src="https://github.com/user-attachments/assets/6532c6c2-ca6d-4ade-8a0e-82150e687774" /> 渲染图层多了，文件比较大时候，一拖动或者缩放，CPU100% 后一直下不了，假死了。用 V0.8.6和 V0.8.5打开同一文件，同样的拖动和缩放操作对比没有任何问题。审计渲染引擎后的新问题。  ### Steps to Reproduce  1. 打开 0.10.0版本 2.打开一个 100 个层左右的大文件 3.在画布上拖动对象，或者缩放画布  ### Expected Behavior  正常渲染并响应  ### Screenshots / Recordings  _No response_  ### Additional Context  _No response_
  **Post-Mortem & Fix Analysis**:
  > 感谢提供截图和版本对比。针对大文件拖动、缩放后卡住的问题，修复已推到 `main`，还没有包含在你使用的 0.10.0 安装包里。  - 拖动单个图层时复用未变化的画板、图层列表和拖放目标，自动配图扫描推迟到松手后。遇到遮挡或蒙版时保留原有绘制顺序。 - 连续缩放时复用已有画面，缩小时缓存新露出的边缘。停止操作后按最终比例精确重绘一次，随后停止为这次手势请求新帧。  在 macOS 上用 100 个画板、共 10,100 个节点的测试文档跑了拖动、连续放大和缩小。停稳后没有遗留的动画唤醒。独立桌面测试中，停止输入约 2 秒后进程 CPU 回落到 0%。[拖动和缓存修复](https://github.com/ZSeven-W/op-studio/commit/2c48f178c29ddbf9296187be0ce4b4e5a3b68955) · [局部布局更新](https://github.com/ZSeven-W/op-studio/commit/268da4e52b9c6c5f99c4a5badeed1a8c36afb12e) · [可复现的渲染测试](https://github.com/ZSeven-W/op-studio/blob/ce7d0a296287152e547332e439cd74682046a871/crates/op-host-native/tests/large_doc_frame_probe.rs)  目前还没有原始文件，我先保留这个 issue。方便时请用 `main` 构建或下一版安装包复测同一个文件。如果仍会卡住，希望能提供一份脱敏后仍可复现的 `.op`，或者在卡住时用 macOS「活动监视器 → OP Studio → 取样进程」保存一份记录，便于继续定位。 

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

### Incident Patch 1: `6890c484` (2026-12-23)
**Commit Message**: fix(agent): avoid panicking design-system timer outside tokio time driver

tokio::time::timeout panics when generate_design_system runs under
futures::executor::block_on or on a Tokio runtime without enable_time.
Construct the sleep defensively at each loop iteration and fall back to
direct polling with wall-clock elapsed budget and abort checks, so neither
environment panics and stalled tails still respect the budget.

**File**: `crates/op-orchestrator/src/abort_stall_tests.rs` (modified, +64/-0)
```diff
@@ -248,3 +248,67 @@ async fn design_system_abort_mid_stream_stops_before_pending_next_chunk() {
     .expect("abort must break the loop before awaiting the stalled chunk");
     assert_eq!(ds, *default_design_system());
 }
+
+#[test]
+fn generate_design_system_under_futures_block_on_never_panics() {
+    use crate::test_support::{ScriptResponse, ScriptedLlm};
+
+    let mut expected: DesignSystem = default_design_system().clone();
+    expected.aesthetic = "custom neon violet".into();
+    let llm = ScriptedLlm::new(vec![ScriptResponse::Text(custom_ds_json())]);
+    let ds = futures::executor::block_on(generate_design_system(
+        "prompt",
+        &llm,
+        None,
+        None,
+        &AbortFlag::new(),
+    ));
+    assert_eq!(ds.aesthetic, expected.aesthetic);
+    assert_eq!(ds.palette, expected.palette);
+}
+
+#[test]
+fn generate_design_system_under_timerless_tokio_runtime_never_panics() {
+    use crate::test_support::{ScriptResponse, ScriptedLlm};
+
+    let llm = ScriptedLlm::new(vec![ScriptResponse::Text(custom_ds_json())]);
+    let rt = tokio::runtime::Builder::new_current_thread()
+        .build()
+        .expect("runtime without enable_time");
+    let ds = rt.block_on(generate_design_system(
+        "prompt",
+        &llm,
+        None,
+        None,
+        &AbortFlag::new(),
+    ));
+    assert_eq!(ds.aesthetic, "custom neon violet");
+}
+
+#[test]
+fn generate_design_system_without_timer_still_enforces_wall_clock_budget() {
+    struct SlowTailLlm;
+    impl LlmClient for SlowTailLlm {
+        fn call(&self, _req: CallRequest) -> BoxStream<'static, Result<LlmChunk, LlmError>> {
+            Box::pin(stream::unfold(0, |step| async move {
+                match step {
+                    0 => Some((Ok(LlmChunk::Text(custom_ds_json())), 1)),
+                    1 => {
+                        std::thread::sleep(Duration::from_millis(40));
+                        Some((Ok(LlmChunk::Thinking("late".into())), 2))
+                    }
+                    _ => None,
+                }
+            }))
+        }
+    }
+    let ds = futures::executor::block_on(generate_design_system_with_budget(
+        "prompt",
+        &SlowTailLlm,
+        None,
+        None,
+        &AbortFlag::new(),
+        Duration::from_millis(10),
+    ));
+    assert_eq!(ds, *default_design_system());
+}
```

**File**: `crates/op-orchestrator/src/design_system.rs` (modified, +30/-13)
```diff
@@ -405,28 +405,45 @@ pub(crate) async fn generate_design_system_with_budget(
         first_text_timeout: None,
     };
 
-    // Collect text chunks under one overall deadline plus per-chunk timeout
-    // and abort checks so a stream that yields once and then stalls cannot
-    // park this future forever.
+    // Collect text chunks under one overall wall-clock deadline plus per-chunk
+    // timeout (when a Tokio time driver is available) and abort checks.
     let mut stream = llm.call(req);
     let mut text = String::new();
-    let deadline = tokio::time::Instant::now() + budget;
+    let started = std::time::Instant::now();
+    let mut use_tokio_timer = true;
     loop {
         if abort.is_set() {
             return default_design_system().clone();
         }
-        let remaining = deadline.saturating_duration_since(tokio::time::Instant::now());
+        let remaining = budget.saturating_sub(started.elapsed());
         if remaining.is_zero() {
             return default_design_system().clone();
         }
-        match tokio::time::timeout(remaining, stream.next()).await {
-            Ok(Some(item)) => match item {
-                Ok(LlmChunk::Text(t)) => text.push_str(&t),
-                Ok(LlmChunk::Thinking(_)) => {}
-                Err(_) => break,
-            },
-            Ok(None) => break,
-            Err(_) => return default_design_system().clone(),
+        let item = if use_tokio_timer {
+            // `tokio::time::sleep` constructs its `Sleep` synchronously and
+            // panics when called under `futures::executor::block_on` or inside
+            // a Tokio runtime built without `enable_time()`. Catch that at
+            // construction (before `stream.next()` is ever polled) and fall
+            // back to direct polling with wall-clock checks between chunks.
+            match std::panic::catch_unwind(|| tokio::time::sleep(remaining)) {
+                Ok(timer) => {
+                    tokio::select! {
+                        item = stream.next() => item,
+                        _ = timer => return default_design_system().clone(),
+                    }
+                }
+                Err(_) => {
+                    use_tokio_timer = false;
+                    stream.next().await
+                }
+            }
+        } else {
+            stream.next().await
+        };
+        match item {
+            Some(Ok(LlmChunk::Text(t))) => text.push_str(&t),
+            Some(Ok(LlmChunk::Thinking(_))) => {}
+            Some(Err(_)) | None => break,
         }
     }
     if abort.is_set() {
```

---

### Incident Patch 2: `8698418c` (2026-12-23)
**Commit Message**: fix(desktop): guard pending drafts and Open Recent reorder on replace

Commit layer/page rename and inline text drafts before dirty checks so
drops and replacement prompts never discard uncommitted renames. Capture
the selected recent path before draining background saves so a finishing
Save As reordering recents cannot open a different file. Lock the global
indicator registry around the idle Wait assertion.

**File**: `crates/op-host-desktop/src/app_handler/scheduling.rs` (modified, +7/-1)
```diff
@@ -361,7 +361,13 @@ mod tests {
         let future = animation_wake_instant(clock_start, now, 10_050);
         assert_eq!(future, clock_start + Duration::from_millis(10_050));
 
-        // Idle app with no animation deadline schedules plain Wait.
+        // Idle app with no animation deadline schedules plain Wait. Guard
+        // with the global indicator test lock so concurrent reveal/indicator
+        // tests cannot leave a deadline pending during this assertion.
+        let _guard = crate::agent_indicator_test_lock::LOCK
+            .lock()
+            .unwrap_or_else(|e| e.into_inner());
+        op_editor_core::agent_indicators::clear();
         let mut app = crate::DesktopApp::new(None);
         app.last_painted_page = Some(app.active_page_paint_identity());
         assert!(matches!(app.next_wake_control_flow(), ControlFlow::Wait));
```

**File**: `crates/op-host-desktop/src/app_state.rs` (modified, +26/-5)
```diff
@@ -474,13 +474,34 @@ impl DesktopApp {
         action: op_editor_core::editor_ui_state::FileAction,
     ) -> op_host_services::doc_io::ActionOutcome {
         use op_editor_core::editor_ui_state::FileAction;
+        if let FileAction::OpenRecent(index) = action {
+            // Capture the target recent path BEFORE draining background
+            // saves: a finishing Save As moves its own path to the front of
+            // `recent_files`, so resolving `index` after the drain could
+            // open a different file than the one the user chose.
+            let target = self
+                .host
+                .editor_state()
+                .editor_ui
+                .recent_files
+                .get(index)
+                .map(|entry| PathBuf::from(&entry.path));
+            let Some(target) = target else {
+                return op_host_services::doc_io::ActionOutcome::Noop;
+            };
+            if !crate::persistence_replace_guard::drain_before_replace_for_app(self) {
+                return op_host_services::doc_io::ActionOutcome::Noop;
+            }
+            return persistence::open_recent_path(
+                &mut self.host,
+                &mut self.current_path,
+                self.window.as_ref(),
+                &target,
+            );
+        }
         if matches!(
             action,
-            FileAction::New
-                | FileAction::Open
-                | FileAction::OpenRecent(_)
-                | FileAction::Save
-                | FileAction::SaveAs
+            FileAction::New | FileAction::Open | FileAction::Save | FileAction::SaveAs
         ) && !crate::persistence_replace_guard::drain_before_replace_for_app(self)
         {
             return op_host_services::doc_io::ActionOutcome::Noop;
```

**File**: `crates/op-host-desktop/src/persistence.rs` (modified, +46/-27)
```diff
@@ -369,6 +369,44 @@ fn export_editor_state_to_path(
 /// matching dialog flow. The returned [`ActionOutcome`] tells the
 /// runner which post-action bookkeeping to run — see its variant
 /// docs.
+/// Open a recent file whose path was already resolved by the caller.
+/// `DesktopApp::run_file_action` captures the path BEFORE draining background
+/// saves (a finishing Save As reorders `recent_files` via `touch_recent`), so
+/// a reordered list can never redirect the selection to another entry.
+pub(crate) fn open_recent_path(
+    host: &mut WidgetHostNative,
+    current_path: &mut Option<PathBuf>,
+    window: Option<&winit::window::Window>,
+    path: &std::path::Path,
+) -> ActionOutcome {
+    if !crate::persistence_replace_guard::confirm_replace(host, current_path, window) {
+        return ActionOutcome::Noop;
+    }
+    match load_into_host(host, path) {
+        Ok(Some(bound_path)) => {
+            fit_loaded_document(host, window);
+            crate::settings_io::touch_recent(host, &bound_path);
+            *current_path = Some(bound_path);
+            refresh_title(current_path, window);
+            ActionOutcome::Saved
+        }
+        Ok(None) => ActionOutcome::Noop,
+        Err(e) => {
+            // File missing / parse failure → tell the user and
+            // drop the stale entry from recents.
+            eprintln!("[open-recent] {e}; pruning {}", path.display());
+            show_error_dialog(host, ErrorKind::Open, Some(path), &e.to_string());
+            let path_s = path.to_string_lossy();
+            host.editor_state_mut()
+                .editor_ui
+                .recent_files
+                .retain(|r| r.path != path_s.as_ref());
+            host.mark_editor_state_dirty();
+            ActionOutcome::Noop
+        }
+    }
+}
+
 pub fn run_action(
     action: op_editor_core::editor_ui_state::FileAction,
     host: &mut WidgetHostNative,
@@ -534,35 +572,16 @@ pub fn run_action(
             ActionOutcome::Noop
         }
         FileAction::OpenRecent(i) => {
-            let Some(entry) = host.editor_state().editor_ui.recent_files.get(i).cloned() else {
+            let Some(path) = host
+                .editor_state()
+                .editor_ui
+                .recent_files
+                .get(i)
+                .map(|entry| PathBuf::from(&entry.path))
+            else {
                 return ActionOutcome::Noop;
             };
-            if !crate::persistence_replace_guard::confirm_replace(host, current_path, window) {
-                return ActionOutcome::Noop;
-            }
-            let path = std::path::PathBuf::from(&entry.path);
-            match load_into_host(host, &path) {
-                Ok(Some(bound_path)) => {
-                    fit_loaded_document(host, window);
-                    crate::settings_io::touch_recent(host, &bound_path);
-                    *current_path = Some(bound_path);
-                    refresh_title(current_path, window);
-                    ActionOutcome::Saved
-                }
-                Ok(None) => ActionOutcome::Noop,
-                Err(e) => {
-                    // File missing / parse failure → tell the user and
-                    // drop the stale entry from recents.
-                    eprintln!("[open-recent] {e}; pruning {}", entry.path);
-                    show_error_dialog(host, ErrorKind::Open, Some(&path), &e.to_string());
-                    host.editor_state_mut()
-                        .editor_ui
-                        .recent_files
-                        .retain(|r| r.path != entry.path);
-                    host.mark_editor_state_dirty();
-                    ActionOutcome::Noop
-                }
-            }
+            open_recent_path(host, current_path, window, &path)
         }
         FileAction::ClearRecent => {
             host.editor_state_mut().editor_ui.recent_files.clear();
```

**File**: `crates/op-host-desktop/src/persistence_replace_guard.rs` (modified, +197/-2)
```diff
@@ -57,8 +57,9 @@ pub(crate) fn confirm_external_open_for_app(
     })
 }
 
-/// Drain in-flight background saves (and commit pending text drafts) before
-/// a document replacement checks dirtiness or performs a synchronous save.
+/// Drain in-flight background saves (and commit pending inline drafts such
+/// as layer/page rename, text edit, and property inputs) before a document
+/// replacement checks dirtiness or performs a synchronous save.
 pub(crate) fn drain_before_replace_for_app(app: &mut crate::DesktopApp) -> bool {
     app.host.commit_pending_input_pub();
     if app.save_session.is_active() && !app.finish_background_saves() {
@@ -288,6 +289,7 @@ mod tests {
 mod app_replace_tests {
     use super::*;
     use crate::save_session::EnqueueOutcome;
+    use op_editor_core::pen_node_ext::PenNodeExt as _;
 
     fn temp_op_path(tag: &str) -> PathBuf {
         let nanos = std::time::SystemTime::now()
@@ -468,4 +470,197 @@ mod app_replace_tests {
 
         let _ = std::fs::remove_dir_all(&dir);
     }
+
+    fn clean_fixture_state() -> EditorState {
+        let doc = jian_ops_schema::load_str(
+            r#"{"version":"1.0.0","children":[{"type":"rectangle","id":"n1","name":"Original","x":0,"y":0,"width":40,"height":40}]}"#,
+        )
+        .expect("fixture doc parses")
+        .value;
+        let mut state = EditorState::from_document(doc);
+        state.mark_saved_revision();
+        state
+    }
+
+    fn clean_host_with_fixture() -> WidgetHostNative {
+        let mut host = WidgetHostNative::new();
+        assert!(host.replace_editor_state(clean_fixture_state()));
+        assert!(!host.editor_state().is_dirty(), "fixture starts clean");
+        host
+    }
+
+    #[test]
+    fn dropped_import_while_layer_rename_active_prompts_and_keeps_rename() {
+        let mut app = crate::DesktopApp::new(None);
+        assert!(app.host.replace_editor_state(clean_fixture_state()));
+        let node_id = op_editor_core::NodeId::new("n1");
+        assert!(app
+            .host
+            .editor_state_mut()
+            .start_rename_layer(node_id.clone()));
+        assert!(app.host.editor_state_mut().rename_append(" Draft"));
+        assert!(
+            !app.host.editor_state().is_dirty(),
+            "uncommitted draft is not yet dirty"
+        );
+
+        let target = temp_op_path("rename-drop-target");
+        let mut prompted = false;
+        let outcome = confirm_external_open_for_app_with(&mut app, &target, |_, _| {
+            prompted = true;
+            Some(Choice::Cancel)
+        });
+
+        assert!(
+            prompted,
+            "active layer rename must make the document dirty and prompt"
+        );
+        assert_eq!(outcome, ExternalOpen::Keep);
+        assert!(app.host.editor_state().ui.layer_rename.is_none());
+        let node =
+            op_editor_core::walkers::find_node(app.host.editor_state().active_children(), &node_id)
+                .expect("renamed node present");
+        assert_eq!(node.base().name.as_deref(), Some("Original Draft"));
+        assert!(
+            app.host.editor_state().is_dirty(),
+            "committed rename is preserved"
+        );
+    }
+
+    #[test]
+    fn confirm_replace_commits_page_rename_before_dirty_check() {
+        let mut host = clean_host_with_fixture();
+        assert!(host
+            .editor_state_mut()
+            .add_page_with_name(Some("Second".into()))
+            .is_some());
+        assert!(host.editor_state_mut().start_rename_page(0));
+        assert!(host.editor_state_mut().rename_append("-Renamed"));
+        host.editor_state_mut().mark_saved_revision();
+
+        let mut path = Some(PathBuf::from("/tmp/current.op"));
+        let mut prompted = false;
+        let ok = confirm_replace_with(&mut host, &mut path, None, |_, _| {
+            prompted = true;
+            Some(Choice::Cancel)
+        });
+        assert!(!ok, "Cancel aborts replacement");
+        assert!(
+            prompted,
+            "uncommitted page rename prompts before replacement"
+        );
+        assert!(host.editor_state().ui.layer_rename.is_none());
+        let page_name = &host.editor_state().doc.pages.as_ref().unwrap()[0].name;
+        assert!(
+            page_name.contains("-Renamed"),
+            "page rename landed, got {page_name:?}"
+        );
+    }
+
+    #[test]
+    fn confirm_replace_closes_inline_text_edit_before_dirty_check() {
+        let doc = jian_ops_schema::load_str(
+            r#"{"version":"1.0.0","children":[{"type":"text","id":"t1","name":"Title","x":0,"y":0,"width":100,"height":24,"content":"Hello"}]}"#,
+        )
+        .expect("text fixture parses")
+        .value;
+        let mut state = EditorState::from_document(doc);
+        state.mark_saved_revision();
+        let mut host = WidgetHostNative::new();
+        assert!(host.replace_editor_state(state));
+        assert!(host
+            .editor_state_mut()
+            .start_text_edit(op_ed
```

**File**: `crates/op-host-native/src/widget_host/shortcuts.rs` (modified, +43/-6)
```diff
@@ -595,14 +595,51 @@ impl WidgetHostNative {
         self.commit_variable_row_focus_if_any();
     }
 
-    /// Public proxy: commit every pending text-input draft — a
-    /// half-typed property-panel field or variable-row value — into
-    /// the document. The desktop binary calls this before a
-    /// reload-style git op (pull / branch switch / merge) so an
-    /// in-progress edit is captured by dirty-detection instead of
-    /// being silently dropped by the reload. `commit_property_focus_if_any`
+    /// Public proxy: commit every pending inline draft — layer/page rename,
+    /// canvas text edit, half-typed property-panel field or variable-row
+    /// value — into the document. The desktop binary calls this before
+    /// persistence, document-replace / reload, or template-save actions so
+    /// an in-progress edit is captured by dirty-detection and snapshots
+    /// instead of being silently dropped. `commit_property_focus_if_any`
     /// already chains the variable-row commit.
     pub fn commit_pending_input_pub(&mut self) {
+        let now_ms = self.now_ms;
+        if let Some(rename) = self.editor_state.ui.layer_rename.as_mut() {
+            rename.input.commit_composition(now_ms);
+        }
+        let rename_mutation =
+            self.editor_state
+                .ui
+                .layer_rename
+                .as_ref()
+                .map(|rename| match &rename.target {
+                    op_editor_core::ui_draft::LayerContextTarget::Layer(_) => {
+                        op_editor_core::CollabDocumentMutation::NodeProperty(
+                            op_editor_core::CollabNodeField::Name,
+                        )
+                    }
+                    op_editor_core::ui_draft::LayerContextTarget::Page(_) => {
+                        op_editor_core::CollabDocumentMutation::Unsupported(
+                            op_editor_core::CollabUnsupportedFeature::PageStructure,
+                        )
+                    }
+                });
+        let rename_closed = match rename_mutation {
+            Some(mutation) if !self.collab_allows_document_mutation(mutation) => {
+                self.editor_state.rename_cancel()
+            }
+            Some(_) => self.editor_state.rename_commit(),
+            None => false,
+        };
+        if rename_closed {
+            self.mark_dirty();
+        }
+        if self.editor_state.text_edit_commit_composition(now_ms) {
+            self.mark_dirty();
+        }
+        if self.editor_state.text_edit_commit() {
+            self.mark_dirty();
+        }
         self.commit_property_focus_if_any();
     }
 
```

---

### Incident Patch 3: `f138ae89` (2026-12-23)
**Commit Message**: fix(editor): keep collab guest pending txns consistent and clear satisfied edits

Carry-over updated before/desired_after/changes without updating submitted_txn,
leaving a txn that could no longer be applied over before. Store the rebased
txn except when a resume replay must resend the exact original wire Submit to
avoid ClientOpReuse. Resolve non-replay AlreadySatisfied pendings instead of
leaving them latched and blocking document_mutation_allowed indefinitely.

**File**: `crates/op-collab/src/guest_pending.rs` (modified, +43/-13)
```diff
@@ -214,14 +214,11 @@ impl GuestSessionCore {
                     txn,
                 }))])
             }
-            PendingRebase::AlreadySatisfied { desired } => {
-                self.displayed_document = Some(Arc::new(desired));
-                Ok(vec![GuestEffect::PendingCancelled {
-                    client_op_id: pending.client_op_id,
-                    reason: PendingCancelReason::AlreadySatisfied,
-                    changes: pending.changes,
-                }])
-            }
+            PendingRebase::AlreadySatisfied { .. } => self.stage_pending_rollback(
+                pending.client_op_id,
+                PendingCancelReason::AlreadySatisfied,
+                pending.changes,
+            ),
             PendingRebase::Conflict(reason) => {
                 self.stage_pending_rollback(pending.client_op_id, reason, pending.changes)
             }
@@ -386,26 +383,59 @@ fn property_conflict(
     Ok(PendingCancelReason::StructuralConflict)
 }
 
+/// Re-project an in-flight pending edit onto a newer confirmed document for
+/// optimistic display. `resume_verdict_pending` is true only when the caller
+/// will immediately replay the pending Submit after this install to fetch a
+/// cached owner verdict.
 pub(crate) fn carry_pending_over_confirmed(
     pending: &PendingEdit,
     confirmed: &Arc<PenDocument>,
     policy: &RebasePolicy,
+    resume_verdict_pending: bool,
 ) -> Result<CarriedPending, GuestError> {
     match rebase_pending(pending, confirmed, policy)? {
         PendingRebase::Rebased {
-            desired, changes, ..
+            desired,
+            txn,
+            changes,
         } => {
             let mut rebased = pending.clone();
             rebased.before = confirmed.clone();
             rebased.desired_after = Arc::new(desired);
             rebased.changes = changes;
+            if !resume_verdict_pending {
+                rebased.submitted_txn = txn;
+            }
+            // When a resume replay is about to run, keep the ORIGINAL wire
+            // `submitted_txn` for that replay: the owner deduplicates by
+            // `client_op_id` and rejects a changed `txn` with `ClientOpReuse`.
+            // Its StaleBase verdict then re-enters `retry_stale_pending`, which
+            // submits the rebased txn under a fresh counter and `base_seq`.
             Ok((rebased.desired_after.clone(), Some(rebased), None))
         }
         PendingRebase::AlreadySatisfied { desired } => {
-            let mut rebased = pending.clone();
-            rebased.before = confirmed.clone();
-            rebased.desired_after = Arc::new(desired);
-            Ok((rebased.desired_after.clone(), Some(rebased), None))
+            if resume_verdict_pending && pending.status == PendingEditStatus::Submitted {
+                // Keep the original `submitted_txn` untouched for this one
+                // replay: the cached Commit carries the owner's committed
+                // txn, and matching it recovers `seq` for the undo index.
+                let mut rebased = pending.clone();
+                rebased.before = confirmed.clone();
+                rebased.desired_after = Arc::new(desired);
+                return Ok((rebased.desired_after.clone(), Some(rebased), None));
+            }
+            // The authoritative document already contains this edit's values.
+            // Keeping it pending without an upcoming replay would block
+            // `document_mutation_allowed` indefinitely waiting for a verdict
+            // that may never arrive. Resolve it silently via `AlreadySatisfied`.
+            Ok((
+                confirmed.clone(),
+                None,
+                Some(crate::CancelledPendingEdit {
+                    client_op_id: pending.client_op_id.clone(),
+                    reason: PendingCancelReason::AlreadySatisfied,
+                    changes: pending.changes.clone(),
+                }),
+            ))
         }
         PendingRebase::Conflict(reason) => Ok((
             confirmed.clone(),
```

**File**: `crates/op-collab/src/guest_sync.rs` (modified, +15/-3)
```diff
@@ -142,9 +142,15 @@ impl GuestSessionCore {
         } else {
             GuestInstallReason::Snapshot
         };
+        let resume_verdict_pending = self.replay_pending_after_resume && !self.pending_replay_sent;
         let unresolved = self.pending.as_ref().filter(|_| accepted.is_none());
         let (displayed, pending, pending_cancel) = if let Some(pending) = unresolved {
-            carry_pending_over_confirmed(pending, &confirmed, &self.rebase_policy())?
+            carry_pending_over_confirmed(
+                pending,
+                &confirmed,
+                &self.rebase_policy(),
+                resume_verdict_pending,
+            )?
         } else {
             (confirmed.clone(), None, None)
         };
@@ -267,8 +273,14 @@ impl GuestSessionCore {
                 )
             }
         } else if let Some(pending) = &self.pending {
-            let (displayed, pending, cancel) =
-                carry_pending_over_confirmed(pending, &candidate_confirmed, &self.rebase_policy())?;
+            let resume_verdict_pending =
+                self.replay_pending_after_resume && !self.pending_replay_sent;
+            let (displayed, pending, cancel) = carry_pending_over_confirmed(
+                pending,
+                &candidate_confirmed,
+                &self.rebase_policy(),
+                resume_verdict_pending,
+            )?
             (
                 displayed,
                 pending,
```

**File**: `crates/op-collab/tests/pending_rebase.rs` (added, +207/-0)
```diff
@@ -0,0 +1,207 @@
+use jian_ops_schema::{node::PenNode, PenDocument};
+use op_collab::{
+    apply_txn, canonical_document_hash, diff_supported, ApplyContext, ClientOpId, CollabMessage,
+    Commit, CommitAuthor, CommitSeq, DiffContext, Epoch, FrameEnvelope, GuestConnectionState,
+    GuestEffect, GuestSessionConfig, GuestSessionCore, Participant, ParticipantId, PeerId,
+    PeerNamespace, PendingCancelReason, Role, SessionId, Snapshot, Submit, Welcome, WireLimits,
+    CANONICAL_HASH_VERSION,
+};
+
+fn initial_document() -> PenDocument {
+    serde_json::from_str(
+        r#"{"version":"1.0","children":[{"type":"rectangle","id":"base","x":0,"y":0}]}"#,
+    )
+    .unwrap()
+}
+
+fn set_position(document: &PenDocument, x: f64, y: f64) -> PenDocument {
+    let mut document = document.clone();
+    let PenNode::Rectangle(rectangle) = &mut document.children[0] else {
+        panic!("fixture is a rectangle");
+    };
+    rectangle.base.x = Some(x);
+    rectangle.base.y = Some(y);
+    document
+}
+
+fn guest() -> GuestSessionCore {
+    GuestSessionCore::new(
+        SessionId::from("session"),
+        Epoch(7),
+        Welcome {
+            participant_id: ParticipantId::from("participant-guest"),
+            peer_id: PeerId::from("guest"),
+            role: Role::Editor,
+            seq: CommitSeq(0),
+            peer_namespace: "guest".into(),
+            document_schema_version: "1.0".into(),
+            hash_version: CANONICAL_HASH_VERSION,
+            limits: WireLimits::default(),
+            participants: vec![
+                Participant {
+                    participant_id: ParticipantId::from("participant-owner"),
+                    peer_id: PeerId::from("owner"),
+                    role: Role::Owner,
+                    display_name: None,
+                    avatar_url: None,
+                },
+                Participant {
+                    participant_id: ParticipantId::from("participant-guest"),
+                    peer_id: PeerId::from("guest"),
+                    role: Role::Editor,
+                    display_name: None,
+                    avatar_url: None,
+                },
+            ],
+        },
+        GuestSessionConfig::default(),
+    )
+    .unwrap()
+}
+
+fn frame(message: CollabMessage) -> FrameEnvelope {
+    FrameEnvelope::new(SessionId::from("session"), Epoch(7), message)
+}
+
+fn snapshot(document: &PenDocument, seq: CommitSeq) -> Snapshot {
+    Snapshot {
+        seq,
+        document: document.clone(),
+        doc_hash: canonical_document_hash(document).unwrap(),
+    }
+}
+
+fn take_install(effects: Vec<GuestEffect>) -> op_collab::PreparedGuestInstall {
+    effects
+        .into_iter()
+        .find_map(|effect| match effect {
+            GuestEffect::PrepareInstall(prepared) => Some(*prepared),
+            _ => None,
+        })
+        .expect("effects contain an install")
+}
+
+fn finalize(
+    core: &mut GuestSessionCore,
+    prepared: op_collab::PreparedGuestInstall,
+) -> Vec<GuestEffect> {
+    let hash = prepared.candidate_hash();
+    core.finalize_install(prepared, hash).unwrap()
+}
+
+fn install_initial(core: &mut GuestSessionCore, document: &PenDocument) {
+    assert_eq!(core.state(), GuestConnectionState::AwaitingSnapshot);
+    let effects = core
+        .accept_frame(frame(CollabMessage::Snapshot(Box::new(snapshot(
+            document,
+            CommitSeq(0),
+        )))))
+        .unwrap();
+    finalize(core, take_install(effects));
+}
+
+fn extract_submit(effect: GuestEffect) -> Submit {
+    let GuestEffect::Send(CollabMessage::Submit(submit)) = effect else {
+        panic!("local edit emits Submit");
+    };
+    submit
+}
+
+fn owner_commit(seq: u64, counter: u64, before: &PenDocument, after: &PenDocument) -> Commit {
+    let supported = diff_supported(
+        before,
+        after,
+        &DiffContext::new(
+            PeerNamespace::try_from("owner").unwrap(),
+            Role::Owner,
+            Some(0),
+        ),
+    )
+    .unwrap();
+    Commit {
+        client_op_id: ClientOpId {
+            peer_id: PeerId::from("owner"),
+            local_counter: counter,
+        },
+        seq: CommitSeq(seq),
+        author: CommitAuthor {
+            participant_id: ParticipantId::from("participant-owner"),
+            peer_id: PeerId::from("owner"),
+        },
+        txn: supported.txn,
+        doc_hash: canonical_document_hash(after).unwrap(),
+    }
+}
+
+#[test]
+fn carried_pending_keeps_rebased_txn_matching_before_and_desired() {
+    let initial = initial_document();
+    let mut core = guest();
+    install_initial(&mut core, &initial);
+    let local = set_position(&initial, 10.0, 0.0);
+    let first = extract_submit(core.begin_local_edit(&local).unwrap());
+
+    // Remote changes y on the same node: the old ReplaceExact expected_hash
+    // (and pre-remote node payload) no longer matches confirmed.
+    let mut remote = initial.clone();
+    let PenNode::Rect
```

#### Recent Merged Pull Requests:
- **PR #378** (2026-12-24): feat(editor): refresh OP Studio brand logo and repository banner (@finiking)
- **PR #377** (closed): fix(security): harden codegen sanitization, import budgets, and agent bounds (@finiking)
- **PR #376** (2026-12-24): fix(i18n): interpolate count in git _one templates and fix locale typos (@finiking)
- **PR #375** (closed): fix(web): pass the widget boundary check and pin merged jian (@Kayshen-X)
- **PR #374** (2026-12-24): fix(web): restore the widget boundary for timeline videos (@Kayshen-X)
- **PR #373** (2026-12-24): feat(editor): import videos and cut them on the timeline (@Kayshen-X)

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

## X. agent): avoid panicking design-system timer outside tokio time driver

**RULE**:
When implementing operations in `crates/op-orchestrator/src/abort_stall_tests.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ZSeven-W/op-studio. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6890c484`: agent): avoid panicking design-system timer outside tokio time driver. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/op-orchestrator/src/abort_stall_tests.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:

#[test]
fn generate_design_system_under_futures_block_on_never_panics() {
    use crate::test_support::{ScriptResponse, ScriptedLlm};

    let mut expected: DesignSystem = default_design_system().clone();
    expected.aesthetic = "custom neon violet".into();
    let llm = ScriptedLlm::new(vec![ScriptResponse::Text(custom_ds_json())]);
    let ds = futures::executor::block_on(generate_design_system(
        "prompt",
        &llm,
        None,
        None,
        &AbortFlag::new(),
    ));
    assert_eq!(ds.aesthetic, expected.aesthetic);
    assert_eq!(ds.palette, expected.palette);
}

#[test]
fn generate_design_system_under_timerless_tokio_runtime_never_panics() {
    use crate::test_support::{ScriptResponse, ScriptedLlm};

    let llm = ScriptedLlm::new(vec![ScriptResponse::Text(custom_ds_json())]);
    let rt = tokio::runtime::Builder::new_current_thread()
        .build()
        .expect("runtime without enable_time");
    let ds = rt.block_on(generate_design_system(
        "prompt",
        &llm,
        None,
        None,
        &AbortFlag::new(),
    ));
    assert_eq!(ds.aesthetic, "custom neon violet");
}

#[test]
fn generate_design_system_without_timer_still_enforc
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6890c484` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
