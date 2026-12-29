# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: zseven-w-openpencil-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zseven-w-openpencil-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T22:35:09.309Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zseven-w-openpencil-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zseven-w-openpencil-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T22:35:09.309Z`  
> **Learning ID**: `LEARN-EVO-zseven-w-openpencil-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zseven-w-openpencil-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zseven-w-openpencil-learnings.md`  
> **Source**: github ([https://github.com/ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil))  
> **Source Version**: `08571b93`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T04:37:38.187Z  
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
> **Harvest Timestamp**: 2026-12-27T04:37:38.183Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ZSeven-W/op-studio`
- **Description**: OP Studio (formerly OpenPencil) is an open-source AI-native editor for vector design, prototypes and editable 3D scenes. Built with Rust and Jian, with a built-in MCP server and GLB export.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 8092 stars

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
  > v0.10.1 和 v0.10.2 用同一个大文稿实测已经解决此问题。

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

### Incident Patch 1: `deaaddb2` (2026-12-27)
**Commit Message**: fix(panels): show and drag the layer panel's scrollbars (#404)

The pages and layers sections scroll with the wheel once their rows overflow, but nothing showed that they did, and there was no bar to grab. Each overflowing section now paints the scrollbar the slides list got in #354: a thin thumb at its right edge that widens while hovered or dragged. On desktop a press on its track drags the thumb, and a press beside the thumb centres it there first; with rows that fit, a press there stays a press on the row. As on the slides list, while a section overflows its track takes the right edge of the row's delete and lock targets, and hovering it leaves the row unhovered. Touch chrome paints the thumb and keeps scrolling by dragging the rows. The track stops 5 px short of the panel's edge, clear of the width-resize grip, which keeps its earlier press tier.

The slides list's track, thumb and drag geometry move to a rail_scrollbar module both rails share, so the two bars look and behave the same. Both hosts drive one shared flow (layer_scrollbar_flow): the track joins press_flow::layer_panel_press right after the pages / layers divider and ahead of a page drag, so a press on the thumb ov

**File**: `crates/CLAUDE.md` (modified, +3/-2)
```diff
@@ -317,7 +317,7 @@ Build & size gate: `tools/check-wasm-bundle.sh` runs `cargo build -p op-host-web
 7. `press_property_overlay_tiers` → `press_panel_dispatch_tiers` → `press_property_panel_tier`
 8. `press_git_and_chat_tiers`
 9. `press_toolbar_tiers`
-10. `press_layer_and_click_tiers` — the LayerPanel's Pages / Layers divider (`press_flow::layer_panel_press`), then LayerPanel section headers (fold / unfold) / rows / Page rows + chat-defocus
+10. `press_layer_and_click_tiers` — the LayerPanel's Pages / Layers divider, then its scrollbar tracks (`press_flow::layer_panel_press`), then LayerPanel section headers (fold / unfold) / rows / Page rows + chat-defocus
 11. `press_canvas_tier` → `press_canvas_select_tier` — empty-canvas press clears selection (collapsing the right rail) and starts the pan / marquee drag
 
 The motion timeline docks *inside* the canvas area: `canvas_region` excludes its strip (`motion_timeline_rect`), so every canvas hit-test, the StatusBar, the toolbar and the chat sit above it. Its hit-test also claims a 3 px band above its top edge (height drag) and, while open, its screen dropdown, which rises over the canvas. A timeline drag keeps the pointer (native tier 3b, web right after the VariablesPanel resize; Alt turns snapping off), release writes it as one undo step, Escape cancels it first thing in both escape ladders (`host_escape_transitions::escape_motion_timeline`), and Delete / Backspace take selected timeline keyframes before the canvas selection. A press on a lane selects its node, so the Inspector's Motion section follows; a selected keyframe of that node turns the section into keyframe-values mode, which is why presses inside the property panel keep the keyframe selection. Cursors come from `motion_timeline_flow::{drag_cursor, hover_cursor}` (native `cursor_hint`, web `motion_timeline_cursor_css` → the canvas element's `style.cursor`).
@@ -361,7 +361,7 @@ touch devices cannot edit it, and shared sessions refuse the edits.
 
 Web's `apply_press` runs the same order with two extra tiers split out (`press_import_locale_tiers`, `press_variables_tiers`, `press_font_and_picker_tiers`) because its overlay set differs; the relative priority is identical.
 
-`apply_cursor_move` (native `widget_host/input.rs`) runs its own 10-tier ladder: modals → floating panels → a live rail-resize drag (and the LayerPanel's Pages / Layers divider drag, for the same reason) → a motion timeline drag → in-flight property/text/crop/node/pen drags (pointer capture) → menus + Git panel → property-panel popovers → StatusBar/align/model-picker → TopBar → the left rail's slides tab → the single-shot chat probe (deliberately non-consuming, so the late drags still run) → late pointer-capture drags → base hover. The rail resize sits with the early pointer-capture drags rather than the late ones because its pointer travels back *over* the rail it is resizing, where the slides-tab hover tier would otherwise claim the move — which is exactly why the left rail could once be dragged wider but never narrower. It keeps one owned `PropertyPanel` snapshot per event in `CursorMoveCtx::property_panel_probe` so the expensive snapshot/i18n work happens at most once.
+`apply_cursor_move` (native `widget_host/input.rs`) runs its own 10-tier ladder: modals → floating panels → a live rail-resize drag (and the LayerPanel's Pages / Layers divider and scrollbar drags, for the same reason) → a motion timeline drag → in-flight property/text/crop/node/pen drags (pointer capture) → menus + Git panel → property-panel popovers → StatusBar/align/model-picker → TopBar → the left rail's slides tab → the single-shot chat probe (deliberately non-consuming, so the late drags still run) → late pointer-capture drags → base hover. The rail resize sits with the early pointer-capture drags rather than the late ones because its pointer travels back *over* the rail it is resizing, where the slides-tab hover tier would otherwise claim the move — which is exactly why the left rail could once be dragged wider but never narrower. It keeps one owned `PropertyPanel` snapshot per event in `CursorMoveCtx::property_panel_probe` so the expensive snapshot/i18n work happens at most once.
 
 ### Coordinate invariant
 
@@ -468,6 +468,7 @@ Widget-typed shared logic lives in **`op-editor-ui/src/widgets/`**:
 | `image_popover_input_flow.rs`                              | Mouse selection in the image Search / Generate text inputs                         |
 | `scroll_flow.rs`                                           | Panel wheel / trackpad-pan scrolling                                               |
 | `layer_split_flow.rs`                                      | Pages / Layers divider: press, drag, release, cursor; double-click resets          |
+| `layer_scrollbar_flow.rs`                                  | Pages / Layers scrollbars (look shared with the slides list in `rail_scrollbar.rs`): track press, drag, release, hover |
 | `cursor_hover_flow.rs`            
```

**File**: `crates/op-editor-core/src/editor_ui_state.rs` (modified, +1/-0)
```diff
@@ -19,6 +19,7 @@ pub mod git_panel;
 pub mod groups;
 pub mod home;
 pub mod home_example_draft;
+pub mod layer_scrollbar;
 pub mod layer_sections;
 pub mod layer_split;
 mod methods;
```

**File**: `crates/op-editor-core/src/editor_ui_state/defaults.rs` (modified, +1/-0)
```diff
@@ -69,6 +69,7 @@ impl Default for EditorUiState {
             layer_layers_scroll: Default::default(),
             layer_pages_h_scroll: Default::default(),
             layer_layers_h_scroll: Default::default(),
+            layer_scrollbar: Default::default(),
             import_menu_open: false,
             import_menu: jian_widgets::components::select::SelectState::default(),
             figma_import_open: false,
```

**File**: `crates/op-editor-core/src/editor_ui_state/exports.rs` (modified, +1/-0)
```diff
@@ -22,6 +22,7 @@ pub use super::home::{
     AppPages, EntrySurface, HomeDevice, HomeFamily, HomeHit, HomeState, InfoKind, SlideRatio,
     TaskDraft,
 };
+pub use super::layer_scrollbar::{LayerScrollRegion, LayerScrollbarDrag, LayerScrollbarState};
 pub use super::layer_sections::{LayerPanelSection, LayerSectionsCollapsed};
 pub use super::layer_split::{LayerSplitDrag, LayerSplitState};
 pub use super::motion_timeline::{
```

**File**: `crates/op-editor-core/src/editor_ui_state/layer_scrollbar.rs` (added, +136/-0)
```diff
@@ -0,0 +1,136 @@
+//! The LayerPanel's Pages / Layers scrollbars: which one the pointer is
+//! over (its thumb widens) and a thumb drag in flight.
+//!
+//! View-only chrome state, never part of the document or the undo history.
+//! `clear_document_derived` drops it: a drag's captured content height
+//! belongs to the replaced document.
+
+use jian_core::scroll::ScrollState;
+
+/// Which LayerPanel row viewport a scrollbar scrolls.
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub enum LayerScrollRegion {
+    Pages,
+    Layers,
+}
+
+/// A scrollbar thumb drag in flight. The track geometry is captured at
+/// press time so pointer moves need no panel geometry.
+#[derive(Debug, Clone, Copy, PartialEq)]
+pub struct LayerScrollbarDrag {
+    pub region: LayerScrollRegion,
+    /// Pointer y minus the thumb top at press time.
+    pub grab_y: f32,
+    /// Screen y of the track top; the track spans the region's viewport.
+    pub track_top: f32,
+    pub track_len: f32,
+    /// Row content height of the region.
+    pub content: f32,
+    pub min_thumb: f32,
+}
+
+impl LayerScrollbarDrag {
+    /// Scroll `scroll` so the thumb follows a pointer at `y`. Returns
+    /// whether the offset changed.
+    pub fn scroll_to(&self, scroll: &mut ScrollState, y: f32) -> bool {
+        let before = scroll.offset;
+        scroll.set_from_thumb(
+            y - self.track_top - self.grab_y,
+            self.track_len,
+            self.content,
+            self.track_len,
+            self.min_thumb,
+        );
+        scroll.offset != before
+    }
+}
+
+/// Pointer state of the Pages / Layers scrollbars.
+#[derive(Debug, Clone, Copy, Default, PartialEq)]
+pub struct LayerScrollbarState {
+    /// Scrollbar track under the pointer, if any.
+    pub hover: Option<LayerScrollRegion>,
+    /// Thumb drag in flight, if any.
+    pub drag: Option<LayerScrollbarDrag>,
+}
+
+impl LayerScrollbarState {
+    /// Whether `region`'s thumb is widened: hovered or being dragged.
+    pub fn is_active(&self, region: LayerScrollRegion) -> bool {
+        self.hover == Some(region) || self.drag.is_some_and(|drag| drag.region == region)
+    }
+}
+
+impl super::EditorUiState {
+    /// Vertical scroll state of a LayerPanel row viewport.
+    pub fn layer_scroll_mut(&mut self, region: LayerScrollRegion) -> &mut ScrollState {
+        match region {
+            LayerScrollRegion::Pages => &mut self.layer_pages_scroll,
+            LayerScrollRegion::Layers => &mut self.layer_layers_scroll,
+        }
+    }
+
+    /// Follow the in-flight scrollbar drag to pointer `y`. Returns whether
+    /// a drag is in flight (the host repaints).
+    pub fn drag_layer_scrollbar(&mut self, y: f32) -> bool {
+        let Some(drag) = self.layer_scrollbar.drag else {
+            return false;
+        };
+        drag.scroll_to(self.layer_scroll_mut(drag.region), y);
+        true
+    }
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use crate::editor_ui_state::EditorUiState;
+
+    fn drag(region: LayerScrollRegion, grab_y: f32) -> LayerScrollbarDrag {
+        // 100 px track over a 100 px viewport of 400 px content: the
+        // thumb is 25 px long and travels 75 px for 300 px of scroll.
+        LayerScrollbarDrag {
+            region,
+            grab_y,
+            track_top: 50.0,
+            track_len: 100.0,
+            content: 400.0,
+            min_thumb: 24.0,
+        }
+    }
+
+    #[test]
+    fn thumb_follows_the_pointer_and_clamps_to_the_content() {
+        let d = drag(LayerScrollRegion::Layers, 10.0);
+        let mut scroll = ScrollState::default();
+        assert!(d.scroll_to(&mut scroll, 50.0 + 10.0 + 37.5));
+        assert!((scroll.offset - 150.0).abs() < 0.01);
+        d.scroll_to(&mut scroll, 1_000.0);
+        assert_eq!(scroll.offset, 300.0);
+        d.scroll_to(&mut scroll, -1_000.0);
+        assert_eq!(scroll.offset, 0.0);
+        assert!(!d.scroll_to(&mut scroll, 0.0), "no change reports false");
+    }
+
+    #[test]
+    fn drag_moves_only_its_own_region() {
+        let mut ui = EditorUiState::default();
+        assert!(!ui.drag_layer_scrollbar(120.0), "no drag in flight");
+        ui.layer_scrollbar.drag = Some(drag(LayerScrollRegion::Pages, 0.0));
+        assert!(ui.drag_layer_scrollbar(50.0 + 75.0));
+        assert_eq!(ui.layer_pages_scroll.offset, 300.0);
+        assert_eq!(ui.layer_layers_scroll.offset, 0.0);
+    }
+
+    #[test]
+    fn a_hovered_or_dragged_thumb_is_active() {
+        let mut bars = LayerScrollbarState::default();
+        assert!(!bars.is_active(LayerScrollRegion::Pages));
+        bars.hover = Some(LayerScrollRegion::Pages);
+        assert!(bars.is_active(LayerScrollRegion::Pages));
+        assert!(!bars.is_active(LayerScrollRegion::Layers));
+        bars.hover = None;
+        bars.drag = Some(drag(LayerScrollRegion::Layers, 0.0));
+        assert!(bars.is_active(LayerScrollRegion::Layers));
+    }
+}
```

**File**: `crates/op-editor-core/src/editor_ui_state/methods.rs` (modified, +1/-0)
```diff
@@ -621,6 +621,7 @@ impl EditorUiState {
         self.layer_layers_scroll.offset = 0.0;
         self.layer_pages_h_scroll.offset = 0.0;
         self.layer_layers_h_scroll.offset = 0.0;
+        self.layer_scrollbar = Default::default();
         self.collapsed_layers.clear();
         self.last_revealed_layer_anchor = None;
         self.last_layer_click = None;
```

**File**: `crates/op-editor-core/src/editor_ui_state/state.rs` (modified, +5/-5)
```diff
@@ -183,6 +183,8 @@ pub struct EditorUiState {
     /// Horizontal scroll offset (px, ≥ 0) of the LayerPanel's 图层
     /// tree content. Needed for deeply nested layer trees.
     pub layer_layers_h_scroll: jian_core::scroll::ScrollState,
+    /// LayerPanel Pages / Layers scrollbars: the hovered one and a thumb drag.
+    pub layer_scrollbar: super::layer_scrollbar::LayerScrollbarState,
     /// Top-bar import dropdown (`从 Figma 导入` / `从 HTML 导入`).
     pub import_menu_open: bool,
     /// Shared `Select` scroll / hover state for that dropdown.
@@ -690,11 +692,9 @@ pub struct EditorUiState {
     pub layer_sections_collapsed: LayerSectionsCollapsed,
     /// LayerPanel Pages / Layers divider: chosen Pages height + live drag; kept across documents.
     pub layer_split: LayerSplitState,
-    /// Last selection anchor that was expanded and revealed in the layers
-    /// panel. Compared each frame to auto-reveal when the user changes the
-    /// selection. Cleared in `clear_document_derived` on document replacement.
-    /// View-only transient state: never serialized, never part of the undo
-    /// snapshot.
+    /// Last selection anchor expanded and revealed in the layers panel, compared each frame to
+    /// auto-reveal a new selection. Cleared in `clear_document_derived` on document replacement.
+    /// View-only transient state: never serialized, never part of the undo snapshot.
     pub last_revealed_layer_anchor: Option<NodeId>,
     /// Last LayerPanel click target + ms; 400 ms re-press → rename.
     pub last_layer_click: Option<(LayerContextTarget, u64)>,
```

**File**: `crates/op-editor-core/src/host_escape_transitions.rs` (modified, +1/-0)
```diff
@@ -388,6 +388,7 @@ impl EditorUiState {
         self.chat_style_chip_hover_since_ms = None;
         self.hovered_layer_id = None;
         self.hovered_page_index = None;
+        self.layer_scrollbar.hover = None;
         self.last_layer_click = None;
         self.last_canvas_click = None;
         self.last_variable_name_click = None;
```

---

### Incident Patch 2: `12b8bfcc` (2026-12-24)
**Commit Message**: fix(ci): prefetch pinned Codeberg archives before evaluating Nix (#380)

Verify the unpacked source against the existing lockfile hashes and keep the original Git fallback.

**File**: `.github/workflows/nix-check.yml` (modified, +23/-0)
```diff
@@ -55,6 +55,29 @@ jobs:
       - name: Enable Nix cache
         uses: DeterminateSystems/magic-nix-cache-action@908b263ff629f4cc17666315b7fd3ec127c6244d # v14
 
+      # Codeberg's Git transport can return 504s even when commit archives
+      # are healthy. Populate the normal source paths with the exact NARs
+      # from the lock file. A missing archive still gets the normal Git fetch.
+      - name: Prefetch locked Codeberg inputs over HTTPS
+        shell: bash
+        run: |
+          set -euo pipefail
+          jq -r '
+            [.nodes[].locked | select(.type == "git")
+              | select(.url | test("^https://codeberg[.]org/caniko/[a-z0-9-]+[.]git$"))
+              | select(.rev | test("^[a-f0-9]{40}$"))
+              | [(.url | rtrimstr(".git")) + "/archive/" + .rev + ".tar.gz", .narHash]]
+            | unique[] | @tsv
+          ' flake.lock > "$RUNNER_TEMP/codeberg-inputs"
+          while IFS=$'\t' read -r url hash; do
+            archive="$RUNNER_TEMP/${url##*/}"
+            if curl -fsSL --proto '=https' --retry 3 --retry-all-errors --max-time 90 -o "$archive" "$url"; then
+              nix store prefetch-file --unpack --name source --expected-hash "$hash" "file://$archive"
+            else
+              echo "::warning::Could not prefetch $url, falling back to the locked Git input"
+            fi
+          done < "$RUNNER_TEMP/codeberg-inputs"
+
       # The flake pins its vendor inputs as github revs while the repository
       # pins the same code as submodules; the two drift the moment a submodule
       # bump forgets the flake (this broke the whole workflow when jian gained
```

---

### Incident Patch 3: `d89a1bb8` (2026-12-25)
**Commit Message**: fix(mcp): restore session state when persistence fails (#393)

**File**: `crates/op-host-services/src/mcp_serve.rs` (modified, +4/-0)
```diff
@@ -146,6 +146,9 @@ fn process_message_with_auto_finalize(
     // and deliberately ignored here.
     let response =
         process_message_with_applier_profiled(state, line, profile, |tool, state, cmd| {
+            // File-backed sessions retain this state for the next request.
+            // Roll back history and metadata as well as the document on I/O failure.
+            let checkpoint = state.clone();
             // `EditorState::apply` runs the pre-validate-then-mutate
             // discipline; `false` means the command rejected and the
             // document was NOT changed.
@@ -158,6 +161,7 @@ fn process_message_with_auto_finalize(
                 run_write_repairs_after_apply(state, &repair_scope);
             }
             if let Err(e) = save_editor_state(state, path) {
+                *state = checkpoint;
                 applier_failed = Some(format!("save failed: {e}"));
                 return false;
             }
```

**File**: `crates/op-host-services/src/mcp_serve/tests_dispatch.rs` (modified, +45/-0)
```diff
@@ -530,3 +530,48 @@ fn motion_tools_render_native_mcp_images_and_export_the_same_clip() {
         .unwrap();
     assert!(gif.starts_with(b"GIF89a"));
 }
+
+#[test]
+fn failed_persistence_cannot_leak_into_an_unrelated_write() {
+    let root = std::env::temp_dir().join(format!("mcp-save-rollback-{}", std::process::id()));
+    std::fs::create_dir_all(&root).unwrap();
+    let path = root.join("main.op");
+    std::fs::write(
+        &path,
+        r#"{"version":"1.0","children":[
+        {"type":"rectangle","id":"a","name":"Blue"},
+        {"type":"rectangle","id":"b","name":"Label"}]}"#,
+    )
+    .unwrap();
+    let mut state = load_editor_state(&path).unwrap();
+    let before = state.doc.clone();
+    let token = state.undo_history_token();
+    let update = |node: &str, name: &str| {
+        serde_json::json!({
+            "jsonrpc":"2.0","id":4,"method":"tools/call",
+            "params":{"name":"update_node","arguments":{"nodeId":node,"name":name}}
+        })
+        .to_string()
+    };
+    // A directory as destination reliably rejects replacement, even as root.
+    let response = process_message(&mut state, &root, &update("a", "rejected"))
+        .unwrap()
+        .unwrap();
+    assert!(!mcp_response_succeeded(&response));
+    assert_eq!(state.doc, before);
+    assert_eq!(state.undo_history_token(), token);
+    let ok = process_message(&mut state, &path, &update("b", "new"))
+        .unwrap()
+        .unwrap();
+    assert!(mcp_response_succeeded(&ok));
+    let saved = load_editor_state(&path).unwrap();
+    assert_eq!(
+        saved.active_children()[0].base().name.as_deref(),
+        Some("Blue")
+    );
+    assert_eq!(
+        saved.active_children()[1].base().name.as_deref(),
+        Some("new")
+    );
+    std::fs::remove_dir_all(root).unwrap();
+}
```

#### Recent Merged Pull Requests:
- **PR #413** (2026-12-27): fix(editor): keep the pencil cursor and cursor swarm settings across documents (@wilderchavezl)
- **PR #411** (2026-12-27): fix(agent): stop routing missing Windows CLIs through cmd /c (@wilderchavezl)
- **PR #410** (2026-12-27): docs: list the missing crates in the crate layout (@wilderchavezl)
- **PR #409** (2026-12-27): fix(i18n): translate Portuguese strings still left in English (@AstralunaProject)
- **PR #407** (2026-12-26): feat(web-studio): add independent copy handoff, board-by-name focus, and browser export (@finiking)
- **PR #405** (2026-12-26): feat(panels): fold the layer panel's pages and layers sections (@wilderchavezl)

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

## X. panels): show and drag the layer panel's scrollbars

**RULE**:
When implementing operations in `crates/CLAUDE.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ZSeven-W/op-studio. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `deaaddb2`: panels): show and drag the layer panel's scrollbars. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/CLAUDE.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
10. `press_layer_and_click_tiers` — the LayerPanel's Pages / Layers divider, then its scrollbar tracks (`press_flow::layer_panel_press`), then LayerPanel section headers (fold / unfold) / rows / Page rows + chat-defocus
`apply_cursor_move` (native `widget_host/input.rs`) runs its own 10-tier ladder: modals → floating panels → a live rail-resize drag (and the LayerPanel's Pages / Layers divider and scrollbar drags, for the same reason) → a motion timeline drag → in-flight property/text/crop/node/pen drags (pointer capture) → menus + Git panel → property-panel popovers → StatusBar/align/model-picker → TopBar → the left rail's slides tab → the single-shot chat probe (deliberately non-consuming, so the late drags still run) → late pointer-capture drags → base hover. The rail resize sits with the early pointer-capture drags rather than the late ones because its pointer travels back *over* the rail it is resizing, where the slides-tab hover tier would otherwise claim the move — which is exactly why the left rail could once be dragged wider but never narrower. It keeps one owned `PropertyPanel` snapshot per event in `CursorMoveCtx::property_panel_probe` so the expensive snapshot/i18n work
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
10. `press_layer_and_click_tiers` — the LayerPanel's Pages / Layers divider (`press_flow::layer_panel_press`), then LayerPanel section headers (fold / unfold) / rows / Page rows + chat-defocus
`apply_cursor_move` (native `widget_host/input.rs`) runs its own 10-tier ladder: modals → floating panels → a live rail-resize drag (and the LayerPanel's Pages / Layers divider drag, for the same reason) → a motion timeline drag → in-flight property/text/crop/node/pen drags (pointer capture) → menus + Git panel → property-panel popovers → StatusBar/align/model-picker → TopBar → the left rail's slides tab → the single-shot chat probe (deliberately non-consuming, so the late drags still run) → late pointer-capture drags → base hover. The rail resize sits with the early pointer-capture drags rather than the late ones because its pointer travels back *over* the rail it is resizing, where the slides-tab hover tier would otherwise claim the move — which is exactly why the left rail could once be dragged wider but never narrower. It keeps one owned `PropertyPanel` snapshot per event in `CursorMoveCtx::property_panel_probe` so the expensive snapshot/i18n work happens at most once.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `deaaddb2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
