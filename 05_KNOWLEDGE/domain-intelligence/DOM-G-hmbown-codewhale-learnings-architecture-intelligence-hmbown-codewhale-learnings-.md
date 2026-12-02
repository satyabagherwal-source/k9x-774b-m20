# Domain G — Architecture Intelligence: Architecture Intelligence: hmbown-codewhale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hmbown-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T15:55:32.423Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hmbown-codewhale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hmbown-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T15:55:32.423Z`  
> **Learning ID**: `LEARN-EVO-hmbown-codewhale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from hmbown-codewhale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hmbown-codewhale-learnings.md`  
> **Source**: github ([https://github.com/Hmbown/Codewhale](https://github.com/Hmbown/Codewhale))  
> **Source Version**: `f1d67379`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T15:55:23.368Z  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): codewhale-hq/Codewhale

> **Canonical Artifact**: `07_PROJECT_LEARNING/hmbown-codewhale-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Hmbown/Codewhale](https://github.com/Hmbown/Codewhale))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-02T15:55:23.248Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `codewhale-hq/Codewhale`
- **Description**: Open-source Rust coding agent for terminal, web, and desktop. Any model, multi-agent fleets, MCP & plugins, OS sandboxing, and session receipts.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 41212 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/agent-contract/src/worker_profile.rs`
```
//! Worker runtime profile — the per-role capability contract for a CodeWhale
//! worker (#3217, #3211, #3213, and the child-permission-intersection issues
//! #414 / #426 / #1186).
//!
//! This is the **Workflow substrate**: every detached worker — whether launched
//! as an `agent` sub-agent or a Fleet worker — should run under a profile
//! that bounds what it may do (permissions, shell access, tool scope, model
//! route, recursion budget, foreground/background). A child profile is always
//! **derived** from its parent and can never escalate beyond it.
//!
//! Scope: this module defines the contract and the parent→child derivation with
//! tests. `agent` and Fleet worker records now build and persist these
//! profiles so parent-visible worker projections have a single capability
//! contract. Runtime enforcement of every declared field remains incremental
//! follow-up work (#3217).

use crate::role::FleetRole;
use serde::{Deserialize, Serialize};

/// Coarse capability classes a worker may exercise, beyond read access (reads
/// are always permitted). A child may only ever hold a *subset* of its parent's
/// capabilities.
#[derive(Debug, Clone, Copy, Serialize, Deserialize, PartialEq, Eq)]
pub struct PermissionSet {
    /// May modify the workspace (`write_file` / `edit_file` / `apply_patch`).
    pub write: bool,
    /// May use network-capable tools (web search/fetch, networked MCP servers).
    pub network: bool,
}

impl PermissionSet {
    /// Full capabilities (write + network).
    pub const fn full() -> Self {
        Self {
            write: true,
            network: true,
        }
    }

    /// Read-only: no write, no network.
    pub const fn read_only() -> Self {
        Self {
            write: false,
            network: false,
        }
    }

    /// Read-only inspection: read-only on the workspace, but network-capable.
    ///
    /// The read-only investigator posture (scout/reviewer): it must not
    /// mutate the workspace, but real read-only inspection needs
    /// `git`/`gh`/web reach — the old `read_only()` default left such lanes
    /// with no way to run any command or reach any remote, which made default
    /// scout lanes useless for the inspection they exist for.
    pub const fn read_only_with_network() -> Self {
        Self {
            write: false,
            network: true,
        }
    }

    /// Intersection: a capability is granted only if **both** sets grant it.
    /// This is the core non-escalation primitive — `parent.intersect(child)`
    /// can never produce a capability the parent lacks.
    #[must_use]
    pub fn intersect(self, other: Self) -> Self {
        Self {
            write: self.write && other.write,
            network: self.network && other.network,
        }
    }
}

/// Shell access policy — the replacement for the legacy per-worker shell boolean
/// (#3217). Ordered from most to least restrictive so `min` yields the safer of
/// two policies.
#[derive(Debug, Clone, Copy, Serialize, Deserialize, PartialEq, Eq, PartialOrd, Ord)]
#[serde(rename_all = "snake_case")]
pub enum ShellPolicy {
    /// No shell access.
    None,
    /// Read-only / non-mutating commands only (the policy enforcement lives in
    /// the exec/sandbox layer; this is the declared intent).
    ReadOnly,
    /// Full shell access.
    Full,
}

impl ShellPolicy {
    /// Convert the legacy top-level shell opt-in into the typed shell policy.
    #[must_use]
    pub const fn from_legacy_allow_shell(allow_shell: bool) -> Self {
        if allow_shell { Self::Full } else { Self::None }
    }

    /// Whether any shell tools should be exposed under this policy.
    #[must_use]
    pub const fn allows_shell(self) -> bool {
        !matches!(self, Self::None)
    }

    /// The more restrictive (safer) of two policies. A child can never exceed
    /// its parent's shell policy.
    #[must_use]
    pub fn min_with(self, other: Self) -> Self {
        if self <= other { self } else { other }
    }
}

/// Which tools a worker may call. Mirrors the existing `AgentWorkerToolProfile`
/// (`Inherited` / `Explicit`) so the two can be reconciled when this is wired in.
#[derive(Debug, Clone, Serialize, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum ToolScope {
    /// Inherit the parent's tool surface.
    Inherit,
    /// Only the explicitly listed tool names.
    Explicit(Vec<String>),
}

/// File-system authority axis of a [`ChildGrant`]. Ordered least to most
/// permissive so `Ord::min` is the non-escalation primitive.
///
/// `None` is not "no writes" — it is "no file access of any kind", which is
/// what a child with an empty tool surface experiences. `Read` permits
/// evidence collection only; `Write` permits mutation inside the session's
/// write policy (workspace boundary, exact-file claims, approval posture).
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum FileGrant {
    None,
    Read,
    Write,
}

/// Process authority axis of a [`ChildGrant`]. Ordered least to most
/// permissive so `Ord::min` is the non-escalation primitive.
///
/// `Inspect` is the read-only shell: canonical `bash` only, and only calls
/// the agent read-only classifier proves mutation-free (the explore /
/// reviewer / planner posture). `Verify` is the bounded built-in verification
/// surface — default workspace checks, pure test selection, and bounded Git
/// fetch/merge-tree — with no shell grammar (the test/verifier posture). A
/// child asking for a surface its parent does not hold degrades to the
/// narrower side (`Inspect ∩ Verify = Inspect`): bounded inspection is a
/// subset of bounded process authority, never a widening.
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum ShellGrant {
    None,
    Inspect,
    Verify,
    Full,
}

/// The named tool surface a grant exposes, before the explicit scope narrows
/// it. This is the role-preset axis of `tools` — distinct from
/// [`ChildGrant::scope`], which is the caller's own allowlist.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ToolSurface {
    /// Every registered tool the grant's other axes admit.
    Inherited,
    /// The read-only evidence surface — `readonly_evidence_tool` plus
    /// `agent` (delegation). The explore / reviewer preset.
    Evidence,
}

/// The single authority object a delegated child runs under (#5633).
///
/// Roles are *presets over this object*, never a second permission system:
/// [`ChildGrant::for_role`] gives the widest grant a role can hold, and
/// [`ChildGrant::resolve`] intersects it with the effective parent-derived
/// profile and the caller's explicit scope. One projection serves every
/// consumer — the child's tool catalog, its dispatch refusals, and its
/// capability envelope all read the same fields, so a tool that is visible
/// is callable and a tool that is denied never appears.
///
/// This is deliberately a *projection*, not a second persisted record:
/// [`WorkerRuntimeProfile`] remains the wire/persistence shape and
/// `ChildAuthority` /
/// `ToolAuthorityEnvelope`
/// remain the transports that carry the same authority across the durable
/// Fleet and `codewhale exec` subprocess boundaries. What this object retires
/// is the *semantic* duplication — posture sentinel entries read back off a
/// deny list, and role-keyed re-derivation inside the registry.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ChildGrant {
    /// File-system authority.
    pub files: FileGrant,
    /// Process authority.
    pub shell: ShellGrant,
    /// May reach the network through any surface.
    pub network: bool,
    /// May drive the operator's machine (computer-use / desktop tools).
    /// Children never hold this today; the field is declared so every
    /// surface reports the same denial rather than implying a grant.
    pub desktop: bool,
    /// The named tool surface before explicit scope narrowing.
    pub surface: ToolSurface,
    /// The caller's explicit allowlist, already intersected with the parent's
    /// scope at spawn. `Some(vec![])` — the `tools = false` posture — permits
    /// nothing at all.
    pub scope: Option<Vec<String>>,
    /// May delegate children of its own (remaining spawn depth).
    pub spawn: bool,
}

impl ChildGrant {
    /// The widest grant a role can ever hold — the role preset.
    ///
    /// This is the role-to-authority table, expressed once: everything else
    /// only narrows it. Read-only roles stay read-only on the workspace by
    /// intent; network reach is a read, and a worker cut off from it for no
    /// role reason cannot do its job. `desktop` is never in any preset.
    #[must_use]
    pub fn for_role(role: &FleetRole) -> Self {
        let (files, shell, surface) = match role {
            // Read-only investigators: evidence collection only, with the
            // classifier-bounded inspection shell.
            FleetRole::Scout | FleetRole::Reviewer => {
                (FileGrant::Read, ShellGrant::Inspect, ToolSurface::Evidence)
            }
            // Planner: analysis only, same bounded shell, broader read
            // surface — a plan may consult any read the session offers.
            FleetRole::Planner => (FileGrant::Read, ShellGrant::Inspect, ToolSurface::Inherited),
            // Counsel only: reads to ground advice, never acts — no process
            // surface at all (#4752).
            FleetRole::Consultant => (FileGrant::Read, ShellGrant::None, ToolSurface::Inherited),
            // Verifier: bounded workspace checks and bounded Git reference
            // reads, no shell grammar.
            FleetRole::Verifier => (FileGrant::Read, ShellGrant::Verify, ToolSurface::Inherited),
            // Doers, and Custom: the preset asks for everything; the parent
            // profile and explicit scope do all the narrowing.
            FleetRole::Builder | FleetRole::Worker | FleetRole::Custom => {
                (FileGrant::Write, She
```

### Core Architecture Module: `crates/app-server-protocol/src/lifecycle.rs`
```
use serde::{Deserialize, Serialize};
use serde_json::Value;
use std::collections::HashMap;
use std::path::PathBuf;

#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct InitializeParams {
    pub client_info: ClientInfo,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub capabilities: Option<InitializeCapabilities>,
}

#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct ClientInfo {
    pub name: String,
    pub title: Option<String>,
    pub version: String,
}

#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct InitializeCapabilities {
    #[serde(default, skip_serializing_if = "std::ops::Not::not")]
    pub explicit_gateway_oauth: bool,
    #[serde(default)]
    pub experimental_api: bool,
    #[serde(default)]
    pub request_attestation: bool,
    #[serde(default, skip_serializing_if = "std::ops::Not::not")]
    pub mcp_server_openai_form_elicitation: bool,
    pub opt_out_notification_methods: Option<Vec<String>>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub extensions: Option<HashMap<String, Value>>,
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct InitializeResponse {
    pub user_agent: String,
    pub codex_home: PathBuf,
    pub platform_family: String,
    pub platform_os: String,
}

```

### Core Architecture Module: `crates/command-contract/src/core_policy.rs`
```
pub struct ClearedConversation {
    pub session_id: String,
    pub model: String,
    pub workspace: std::path::PathBuf,
    pub mode: crate::types::CommandMode,
    pub agent_preset: Option<String>,
}

pub enum ClearFailure {
    Busy(Vec<String>),
    Transition(String),
}

pub trait ClearContext {
    fn start_empty_conversation(&mut self) -> Result<ClearedConversation, ClearFailure>;
}

pub enum EffortFailure {
    Unknown,
    Unavailable { model: String, labels: Vec<String> },
}

pub enum EffortChangeFailure {
    Selection(EffortFailure),
    Receipt(String),
}

pub trait EffortContext {
    fn available_labels(&self) -> Vec<String>;
    fn cycle(&mut self) -> (String, String);
    fn set_supported_effort(&mut self, value: &str) -> Result<String, EffortFailure>;
    fn cycle_checked(&mut self) -> Result<(String, String), String> {
        Ok(self.cycle())
    }
    fn set_supported_effort_checked(&mut self, value: &str) -> Result<String, EffortChangeFailure> {
        self.set_supported_effort(value)
            .map_err(EffortChangeFailure::Selection)
    }
}

pub trait FeedbackContext {
    fn has_session(&self) -> bool;
    fn safe_text(&self, text: &str) -> Result<String, String>;
}

pub enum FeedbackAction {
    OpenPicker,
    Feature,
    Security,
    Draft(String),
    Review { id: String, change: Option<String> },
}

```

### Core Architecture Module: `crates/command-contract/src/hooks.rs`
```
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct HookEntrySummary {
    pub event_label: String,
    pub label: String,
    pub background: bool,
    pub honors_background: bool,
    pub timeout_display: String,
    pub condition_summary: Option<String>,
    pub command_preview: String,
}

#[derive(Debug, Clone, PartialEq, Eq, Default)]
pub struct HooksListSnapshot {
    pub enabled: bool,
    pub hooks: Vec<HookEntrySummary>,
    pub problem_summaries: Vec<String>,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ProjectHooksReview {
    pub digest: String,
    pub sanitized_contents: String,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum HooksAction {
    OpenExtensionsTab,
    EditProjectHooks,
}

pub trait CommandHooksContext {
    fn list_hooks(&self) -> HooksListSnapshot;
    fn review_project_hooks(&self) -> Result<ProjectHooksReview, String>;
    fn approve_project_hooks(&mut self, digest: &str) -> Result<(), String>;
    fn revoke_project_hooks(&mut self) -> Result<(), String>;
}

```

### Core Architecture Module: `crates/commands/src/core_policy.rs`
```
use codewhale_command_contract::core_policy::*;
use codewhale_command_contract::handler::{
    CommandCapabilities as Caps, CommandContexts, CommandHandler,
};
use codewhale_command_contract::metadata::{CommandInfo, RegisterCommand};
use codewhale_command_contract::outcome::CommandResult;

pub const SECURITY_POLICY_URL: &str = "https://github.com/codewhale-hq/CodeWhale/security/policy";
pub const FEATURE_URL: &str =
    "https://github.com/codewhale-hq/CodeWhale/issues/new?template=feature_request.yml";

pub struct ClearCmd;
impl<A: From<ClearedConversation>> RegisterCommand<CommandResult<A>> for ClearCmd {
    fn info() -> &'static CommandInfo {
        &CommandInfo {
            name: "clear",
            aliases: &["qingping"],
            usage: "/clear",
            description_key: "cmd_clear_description",
        }
    }
    fn handler() -> CommandHandler<CommandResult<A>> {
        CommandHandler::Contextual {
            capabilities: Caps::CLEAR.union(Caps::PRESENTATION),
            handler: |ctx, _| clear(ctx).unwrap_or_else(CommandResult::error),
        }
    }
}

fn clear<A: From<ClearedConversation>>(
    mut ctx: CommandContexts<'_>,
) -> Result<CommandResult<A>, String> {
    let lifecycle = ctx
        .take_clear()
        .ok_or("Command capability unavailable: conversation reset")?;
    let text = ctx
        .into_parts()
        .presentation
        .ok_or("Command capability unavailable: presentation")?;
    let success = text.translate("clear_conversation", &[])?;
    match lifecycle.start_empty_conversation() {
        Ok(receipt) => Ok(CommandResult::with_message_and_action(
            success,
            receipt.into(),
        )),
        Err(ClearFailure::Transition(reason)) => Err(reason),
        Err(ClearFailure::Busy(blockers)) => {
            let mut message = text.translate("clear_conversation_busy", &[])?;
            for blocker in blockers {
                message.push_str("\n  • ");
                message.push_str(&blocker);
            }
            Err(message)
        }
    }
}

pub struct EffortCmd;
impl<A> RegisterCommand<CommandResult<A>> for EffortCmd {
    fn info() -> &'static CommandInfo {
        &CommandInfo {
            name: "effort",
            aliases: &["thinking", "reasoning", "reason"],
            usage: "/effort [<none|minimal|low|medium|high|xhigh|ultra|max|auto|off>]",
            description_key: "cmd_effort_description",
        }
    }
    fn handler() -> CommandHandler<CommandResult<A>> {
        CommandHandler::Contextual {
            capabilities: Caps::EFFORT.union(Caps::PRESENTATION),
            handler: |ctx, arg| effort(ctx, arg).unwrap_or_else(CommandResult::error),
        }
    }
}

fn effort<A>(mut ctx: CommandContexts<'_>, arg: Option<&str>) -> Result<CommandResult<A>, String> {
    let effort = ctx
        .take_effort()
        .ok_or("Command capability unavailable: reasoning effort")?;
    let text = ctx
        .into_parts()
        .presentation
        .ok_or("Command capability unavailable: presentation")?;
    let arg = arg.unwrap_or("").trim().to_ascii_lowercase();
    let label_list = |labels: Vec<String>| {
        if labels.is_empty() {
            "none|minimal|low|medium|high|xhigh|ultra|max|auto|off".to_string()
        } else {
            labels.join("|")
        }
    };
    if arg.is_empty() {
        let labels = label_list(effort.available_labels());
        let (prev, next) = effort.cycle_checked()?;
        return Ok(CommandResult::message(format!(
            "Effort: {prev} → {next} (available: {labels})"
        )));
    }
    match effort.set_supported_effort_checked(&arg) {
        Err(EffortChangeFailure::Receipt(message)) => Err(message),
        Ok(label) => Ok(CommandResult::message(format!("Effort set to {label}"))),
        Err(EffortChangeFailure::Selection(EffortFailure::Unknown)) => Err(format!(
            "{} — Usage: /effort <{}> (also /thinking)",
            text.translate("cmd_effort_description", &[])?,
            label_list(effort.available_labels())
        )),
        Err(EffortChangeFailure::Selection(EffortFailure::Unavailable { model, labels })) => {
            Err(format!(
                "'{arg}' not available for {model} — available: {}",
                label_list(labels)
            ))
        }
    }
}

pub struct FeedbackCmd;
impl<A: From<FeedbackAction>> RegisterCommand<CommandResult<A>> for FeedbackCmd {
    fn info() -> &'static CommandInfo {
        &CommandInfo {
            name: "feedback",
            aliases: &[],
            usage: "/feedback [bug [focus]|review <id>|edit <id> <change>|feature|security]",
            description_key: "cmd_feedback_description",
        }
    }
    fn handler() -> CommandHandler<CommandResult<A>> {
        CommandHandler::Contextual {
            capabilities: Caps::FEEDBACK.union(Caps::PRESENTATION),
            handler: |ctx, arg| feedback(ctx, arg).unwrap_or_else(CommandResult::error),
        }
    }
}

fn feedback<A: From<FeedbackAction>>(
    mut ctx: CommandContexts<'_>,
    arg: Option<&str>,
) -> Result<CommandResult<A>, String> {
    let report = ctx
        .take_feedback()
        .ok_or("Command capability unavailable: feedback")?;
    let text = ctx
        .into_parts()
        .presentation
        .ok_or("Command capability unavailable: presentation")?;
    let help = || {
        text.translate("feedback_help", &[]).map(|intro| format!("{intro}\n\n/feedback bug [focus]\n/feedback review <id>\n/feedback edit <id> <change>\n/feedback feature\n/feedback security"))
    };
    let raw = arg.map(str::trim).unwrap_or("");
    if raw.is_empty() {
        return Ok(CommandResult::action(FeedbackAction::OpenPicker.into()));
    }
    let (kind, rest) = raw.split_once(char::is_whitespace).unwrap_or((raw, ""));
    let rest = rest.trim();
    Ok(match kind.to_ascii_lowercase().as_str() {
        "help" | "--help" | "-h" => CommandResult::message(help()?),
        "1" | "bug" | "bug-report" | "bug_report" => {
            if !report.has_session() {
                return Err(text.translate("feedback_no_session", &[])?);
            }
            let focus = if rest.is_empty() {
                String::new()
            } else {
                report.safe_text(rest)?
            };
            CommandResult::with_message_and_action(
                text.translate("feedback_draft_requested", &[])?,
                FeedbackAction::Draft(focus).into(),
            )
        }
        "review" | "edit" => {
            if !report.has_session() {
                return Err(text.translate("feedback_no_session", &[])?);
            };
            let (id, change) = rest.split_once(char::is_whitespace).unwrap_or((rest, ""));
            let editing = kind.eq_ignore_ascii_case("edit");
            if id.is_empty()
                || (editing && change.trim().is_empty())
                || (!editing && !change.trim().is_empty())
            {
                return Err(help()?);
            }
            let change = if editing {
                Some(report.safe_text(change)?)
            } else {
                None
            };
            CommandResult::action(
                FeedbackAction::Review {
                    id: id.into(),
                    change,
                }
                .into(),
            )
        }
        "2" | "feature" | "feature-request" | "feature_request" | "enhancement"
            if rest.is_empty() =>
        {
            CommandResult::with_message_and_action(
                format!(
                    "Trying to open GitHub feature request template in your browser. If that fails, open this URL manually:\n\n{FEATURE_URL}"
                ),
                FeedbackAction::Feature.into(),
            )
        }
        "3" | "security" | "vulnerability" | "private" if rest.is_empty() => {
            CommandResult::with_message_and_action(
                format!(
                    "Review the project's security policy before reporting a vulnerability.\n\nTrying to open it in your browser. If that fails, open this URL manually:\n\n{SECURITY_POLICY_URL}\n\nDo not include sensitive security details in a public issue."
                ),
                FeedbackAction::Security.into(),
            )
        }
        _ => CommandResult::error(help()?),
    })
}

```

### Core Architecture Module: `crates/commands/src/hooks.rs`
```
use std::collections::BTreeMap;

use codewhale_command_contract::handler::{CommandCapabilities, CommandContexts, CommandHandler};
use codewhale_command_contract::hooks::{HooksAction, HooksListSnapshot};
use codewhale_command_contract::metadata::{CommandInfo, RegisterCommand};
use codewhale_command_contract::model_setup::resolve_action;
use codewhale_command_contract::outcome::CommandResult;

const COMMAND_INFO: CommandInfo = CommandInfo {
    name: "hooks",
    aliases: &["hook", "gouzi"],
    usage: "/hooks [list|events|edit|review|approve <digest>|revoke]",
    description_key: "cmd_hooks_description",
};

pub struct HooksCmd;

impl<A: TryFrom<HooksAction>> RegisterCommand<CommandResult<A>> for HooksCmd
where
    A::Error: std::fmt::Display,
{
    fn info() -> &'static CommandInfo {
        &COMMAND_INFO
    }

    fn handler() -> CommandHandler<CommandResult<A>> {
        CommandHandler::Contextual {
            capabilities: CommandCapabilities::HOOKS,
            handler: hooks,
        }
    }
}

fn hooks<A: TryFrom<HooksAction>>(
    mut contexts: CommandContexts<'_>,
    arg: Option<&str>,
) -> CommandResult<A>
where
    A::Error: std::fmt::Display,
{
    if arg.is_none_or(|value| value.trim().is_empty()) {
        return resolve_action(HooksAction::OpenExtensionsTab, None);
    }
    let sub = arg.map(str::trim).unwrap_or("list").to_ascii_lowercase();
    if let Some(digest) = sub.strip_prefix("approve ") {
        let Some(ctx) = contexts.take_hooks() else {
            return CommandResult::error("Command capability unavailable: hooks");
        };
        return match ctx.approve_project_hooks(digest.trim()) {
            Ok(()) => CommandResult::message(
                "Approved these exact project hooks. They will load on your next session. Changes require another review.",
            ),
            Err(error) => CommandResult::error(error),
        };
    }
    match sub.as_str() {
        "" | "list" | "ls" | "show" => {
            let Some(ctx) = contexts.take_hooks() else {
                return CommandResult::error("Command capability unavailable: hooks");
            };
            render_list(&ctx.list_hooks())
        }
        "events" | "event" | "list-events" => events(),
        "review" => {
            let Some(ctx) = contexts.take_hooks() else {
                return CommandResult::error("Command capability unavailable: hooks");
            };
            match ctx.review_project_hooks() {
                Ok(review) => CommandResult::message(format!(
                    "Project hooks can run shell commands, including scripts they reference. Review the file and those scripts before approval.\n\n{}\n\nTo approve these exact hooks: /hooks approve {}",
                    review.sanitized_contents, review.digest
                )),
                Err(error) => CommandResult::error(error),
            }
        }
        "revoke" => {
            let Some(ctx) = contexts.take_hooks() else {
                return CommandResult::error("Command capability unavailable: hooks");
            };
            match ctx.revoke_project_hooks() {
                Ok(()) => CommandResult::message(
                    "Project hook approval revoked. Pending hooks will be refused; already running commands are unaffected.",
                ),
                Err(_) => CommandResult::error("Could not revoke project hook approval"),
            }
        }
        "edit" | "add" | "new" => resolve_action(HooksAction::EditProjectHooks, None),
        other => CommandResult::error(format!(
            "unknown subcommand `{other}`. Try `/hooks list`, `/hooks events`, `/hooks edit`, `/hooks review`, `/hooks approve <digest>`, or `/hooks revoke`."
        )),
    }
}

pub fn events<A>() -> CommandResult<A> {
    let mut out = String::new();
    out.push_str(
        "Available hook events (use one of these as `event = \"...\"` in your `[[hooks.hooks]]` entry).\n\
         Hooks are a TUI runtime feature: `codewhale exec`, the CLI dispatcher, the app-server,\n\
         and the workflow tool do not fire them.\n\n",
    );
    let ordered = [
        ("session_start", "fires once when the TUI launches"),
        ("session_end", "fires once on graceful shutdown"),
        ("turn_end", "fires after a turn completes (observer-only)"),
        (
            "message_submit",
            "fires before model dispatch; can transform or block submitted text",
        ),
        (
            "tool_call_before",
            "fires before each tool call; can allow/deny/ask, rewrite input, add context",
        ),
        (
            "tool_call_after",
            "fires after each tool call (observer-only)",
        ),
        ("mode_change", "fires on Plan/Work transitions"),
        ("on_error", "fires on transport / capacity / tool errors"),
        (
            "subagent_spawn",
            "fires when a sub-agent starts (observer-only)",
        ),
        (
            "subagent_complete",
            "fires when a sub-agent completes, fails, or is cancelled (observer-only)",
        ),
        (
            "shell_env",
            "fires before each exec_shell; stdout KEY=VALUE lines are merged into its environment",
        ),
        (
            "session_idle",
            "fires when the session settles back to idle after a turn or a wait (observer-only)",
        ),
        (
            "session_error",
            "fires when a turn ends in a terminal failure; absorbed tool failures never fire it (observer-only)",
        ),
        (
            "waiting_for_user",
            "fires when an approval prompt opens, a question is presented, or a goal continuation parks (observer-only)",
        ),
        ("session_busy", "idle / waiting → in_progress"),
        (
            "pre_compact",
            "fires before context compaction summarizes and trims history (observer-only)",
        ),
    ];
    for (event, desc) in ordered {
        out.push_str(&format!("  - `{event}` — {desc}\n"));
    }
    out.push_str(
        "\nOnly `message_submit`, `tool_call_before`, and `shell_env` can steer a turn.\n\
         Observer-only means the *result* is ignored — the command still runs\n\
         and can have any external side effect.\n\n\
         Full contract: docs/HOOKS.md\n",
    );
    CommandResult::message(out.trim_end().to_string())
}

fn render_list<A>(snapshot: &HooksListSnapshot) -> CommandResult<A> {
    if snapshot.hooks.is_empty() && snapshot.problem_summaries.is_empty() {
        return CommandResult::message(
            "No hooks configured. Add a `[[hooks.hooks]]` entry to `~/.codewhale/config.toml` to define one.",
        );
    }
    if snapshot.hooks.is_empty() {
        let mut out =
            String::from("No runnable hooks. Every configured entry was rejected at load:\n\n");
        for problem in &snapshot.problem_summaries {
            out.push_str(&format!("  - {problem}\n"));
        }
        return CommandResult::message(out.trim_end().to_string());
    }

    let mut out = String::new();
    out.push_str(&format!(
        "{} configured hook(s) (global enabled: {}):\n\n",
        snapshot.hooks.len(),
        if snapshot.enabled {
            "yes"
        } else {
            "no — all hooks suppressed"
        }
    ));

    let mut by_event: BTreeMap<&str, Vec<_>> = BTreeMap::new();
    for hook in &snapshot.hooks {
        by_event
            .entry(hook.event_label.as_str())
            .or_default()
            .push(hook);
    }

    for (event, hooks) in by_event {
        out.push_str(&format!("### {event}\n"));
        for hook in hooks {
            let bg = if hook.background && hook.honors_background {
                " [bg, submitted not awaited]"
            } else {
                ""
            };
            let condition = hook
                .condition_summary
                .as_deref()
                .map(|c| format!(" if {c}"))
                .unwrap_or_default();
            out.push_str(&format!(
                "  - {}{bg} (timeout {}){condition}\n      $ {}\n",
                hook.label, hook.timeout_display, hook.command_preview
            ));
        }
        out.push('\n');
    }

    if !snapshot.problem_summaries.is_empty() {
        out.push_str("### configuration problems\n");
        for problem in &snapshot.problem_summaries {
            out.push_str(&format!("  - {problem}\n"));
        }
        out.push('\n');
    }

    if !snapshot.enabled {
        out.push_str(
            "Hooks are globally disabled — set `[hooks].enabled = true` in `config.toml` to fire them.\n",
        );
    }

    CommandResult::message(out.trim_end().to_string())
}

#[cfg(test)]
mod tests {
    use super::*;
    use codewhale_command_contract::hooks::CommandHooksContext;
    use codewhale_command_contract::hooks::ProjectHooksReview;

    #[derive(Default)]
    struct MockHooksContext {
        snapshot: HooksListSnapshot,
        approved_digest: Option<String>,
        revoked: bool,
    }

    impl CommandHooksContext for MockHooksContext {
        fn list_hooks(&self) -> HooksListSnapshot {
            self.snapshot.clone()
        }
        fn review_project_hooks(&self) -> Result<ProjectHooksReview, String> {
            Ok(ProjectHooksReview {
                digest: "abc123".to_string(),
                sanitized_contents: "[[hooks]]".to_string(),
            })
        }
        fn approve_project_hooks(&mut self, digest: &str) -> Result<(), String> {
            self.approved_digest = Some(digest.to_string());
            Ok(())
        }
        fn revoke_project_hooks(&mut self) -> Result<(), String> {
            self.revoked = true;
            Ok(())
        }
    }

    #[test]
    fn bare_and_edit_hooks_dispatch_without_capability() {
        let CommandHandler::Contextual {
            capabilities,
            handler,
        } = HooksCmd::handler()
        else {
            panic!("expected contextual handler");
    
```

### Core Architecture Module: `crates/config/src/hooks.rs`
```
use serde::{Deserialize, Serialize};
use std::path::PathBuf;

/// Events that can trigger hook execution
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum HookEvent {
    /// Triggered when a new session starts
    SessionStart,
    /// Triggered when a session ends (quit, Ctrl+C)
    SessionEnd,
    /// Triggered before a user message is sent to the LLM
    MessageSubmit,
    /// Triggered before a tool is executed
    ToolCallBefore,
    /// Triggered after a tool completes (success or failure)
    ToolCallAfter,
    /// Triggered when the user changes modes (Plan, Act, Operate)
    ModeChange,
    /// Triggered when an error occurs
    OnError,
    /// Triggered after a turn completes and post-turn state has been updated
    TurnEnd,
    /// Triggered when a sub-agent is spawned
    SubagentSpawn,
    /// Triggered when a sub-agent reaches a terminal state
    SubagentComplete,
    /// Triggered immediately before each `exec_shell` invocation. The hook's
    /// stdout is parsed as `KEY=VALUE\n` lines and merged on top of the
    /// shell command's environment — useful for ephemeral credentials,
    /// per-skill PATH adjustments, or short-lived tokens (#456). Hooks that
    /// fail or time out are logged but do *not* abort the shell call; they
    /// simply contribute no env vars.
    ShellEnv,
    /// Triggered when the session becomes idle after real work: a turn
    /// finished (or a wait ended) and no prompt, approval, or continuation
    /// is outstanding (#6004). Transient tool errors never fire this by
    /// themselves; it marks "agent done, waiting for the next instruction".
    SessionIdle,
    /// Triggered when a turn ends in a terminal failure (#6004). Transient
    /// tool failures that the agent absorbs never fire this; only a turn
    /// whose final status is failed does. Hook authors that want opencode's
    /// grace-period semantics should debounce inside the hook.
    SessionError,
    /// Triggered when the agent starts waiting on the person: an approval
    /// prompt opens, a `request_user_input` question is presented, or a goal
    /// continuation is parked between passes (#6004). The payload's `reason`
    /// field is `approval`, `user_input`, or `goal_continuation`.
    WaitingForUser,
    /// Triggered when idle or waiting transitions to active work (#6004).
    /// Startup and repeated observations of the same state stay silent.
    SessionBusy,
    PreCompact,
}

/// Every event name the runtime actually fires, in the order `/hooks events`
/// and `codewhale docs-manifest` list them. Tests assert this is exhaustive so
/// a new variant cannot ship without a documented firing point.
pub const ALL_HOOK_EVENTS: [HookEvent; 16] = [
    HookEvent::SessionStart,
    HookEvent::SessionEnd,
    HookEvent::TurnEnd,
    HookEvent::MessageSubmit,
    HookEvent::ToolCallBefore,
    HookEvent::ToolCallAfter,
    HookEvent::ModeChange,
    HookEvent::OnError,
    HookEvent::SubagentSpawn,
    HookEvent::SubagentComplete,
    HookEvent::ShellEnv,
    HookEvent::SessionIdle,
    HookEvent::SessionError,
    HookEvent::WaitingForUser,
    HookEvent::SessionBusy,
    HookEvent::PreCompact,
];

/// How much a hook's result can change what Codewhale does next.
///
/// This is the steering allowlist. "Observer" is a statement about
/// Codewhale's control flow only — an observer hook is still an arbitrary
/// shell command and can have any external side effect it likes.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum HookSteering {
    /// stdout/exit code can replace or block the submitted text.
    TransformsSubmittedText,
    /// stdout/exit code can allow, deny, ask, rewrite input, or add context.
    DecidesToolCall,
    /// stdout contributes `KEY=VALUE` pairs to one `exec_shell` invocation.
    ContributesShellEnv,
    /// stdout is ignored and the result cannot change Codewhale's behavior.
    Observer,
}

impl HookEvent {
    /// Get string representation for environment variable
    #[must_use]
    pub fn as_str(self) -> &'static str {
        match self {
            HookEvent::SessionStart => "session_start",
            HookEvent::SessionEnd => "session_end",
            HookEvent::MessageSubmit => "message_submit",
            HookEvent::ToolCallBefore => "tool_call_before",
            HookEvent::ToolCallAfter => "tool_call_after",
            HookEvent::ModeChange => "mode_change",
            HookEvent::OnError => "on_error",
            HookEvent::TurnEnd => "turn_end",
            HookEvent::SubagentSpawn => "subagent_spawn",
            HookEvent::SubagentComplete => "subagent_complete",
            HookEvent::ShellEnv => "shell_env",
            HookEvent::SessionIdle => "session_idle",
            HookEvent::SessionError => "session_error",
            HookEvent::WaitingForUser => "waiting_for_user",
            HookEvent::SessionBusy => "session_busy",
            HookEvent::PreCompact => "pre_compact",
        }
    }

    /// The steering contract for this event, as implemented.
    #[must_use]
    pub fn steering(self) -> HookSteering {
        match self {
            HookEvent::MessageSubmit => HookSteering::TransformsSubmittedText,
            HookEvent::ToolCallBefore => HookSteering::DecidesToolCall,
            HookEvent::ShellEnv => HookSteering::ContributesShellEnv,
            HookEvent::SessionStart
            | HookEvent::SessionEnd
            | HookEvent::ToolCallAfter
            | HookEvent::ModeChange
            | HookEvent::OnError
            | HookEvent::TurnEnd
            | HookEvent::SubagentSpawn
            | HookEvent::SubagentComplete
            | HookEvent::SessionIdle
            | HookEvent::SessionError
            | HookEvent::SessionBusy
            | HookEvent::WaitingForUser
            | HookEvent::PreCompact => HookSteering::Observer,
        }
    }

    /// Whether a hook result for this event can change Codewhale's own
    /// behavior. Never read this as "side-effect free" — see [`HookSteering`].
    #[must_use]
    pub fn can_steer(self) -> bool {
        !matches!(self.steering(), HookSteering::Observer)
    }

    /// Whether this event's context carries a tool name/arguments, so
    /// `tool_name` / `tool_category` conditions can ever match.
    ///
    /// `on_error` is included because the tool-failure path in
    /// `tui/tool_routing.rs` fires it with the tool name, call id, and result
    /// attached. An `on_error` firing that has no tool behind it (a transport
    /// or capacity error) simply does not match a tool predicate — it is
    /// skipped at dispatch, not rejected at load.
    #[must_use]
    pub fn provides_tool_identity(self) -> bool {
        matches!(
            self,
            HookEvent::ToolCallBefore
                | HookEvent::ToolCallAfter
                | HookEvent::ShellEnv
                | HookEvent::OnError
        )
    }

    /// Whether this event's context can carry a real process exit code, so
    /// `exit_code` conditions can ever match. `tool_call_after` observes every
    /// completed tool and `on_error` observes the failing ones; in both cases
    /// the code is only present when the tool actually reported one
    /// (`exec_shell` and friends).
    #[must_use]
    pub fn provides_exit_code(self) -> bool {
        matches!(self, HookEvent::ToolCallAfter | HookEvent::OnError)
    }

    /// Whether this event's context carries a mode label, so `mode`
    /// conditions can ever match. `shell_env` fires inside the `exec_shell`
    /// tool with a deliberately narrow context and has no mode.
    #[must_use]
    pub fn provides_mode(self) -> bool {
        !matches!(self, HookEvent::ShellEnv)
    }

    /// Whether `background = true` is honored as actual scheduling for this
    /// event. Events whose result is part of the contract are always run in
    /// the foreground, so declaring them background is a config error rather
    /// than a scheduling choice.
    #[must_use]
    pub fn honors_background(self) -> bool {
        !matches!(self, HookEvent::ShellEnv)
    }
}

/// Condition for when a hook should run
#[derive(Debug, Clone, Serialize, Deserialize)]
#[serde(tag = "type", rename_all = "snake_case")]
#[derive(Default)]
pub enum HookCondition {
    /// Always run this hook
    #[default]
    Always,
    /// Only run for specific tool names
    ToolName {
        /// Tool name to match (e.g., "`exec_shell`", "`write_file`")
        name: String,
    },
    /// Only run for specific tool categories
    ToolCategory {
        /// Category: "safe", "`file_write`", "shell"
        category: String,
    },
    /// Only run in specific modes
    Mode {
        /// Mode: "plan", "agent", "yolo"
        mode: String,
    },
    /// Only run when exit code matches (for `ToolCallAfter` / `OnError`)
    ExitCode {
        /// Exit code to match.
        ///
        /// `i64`, not `i32`: a Windows crash code such as `3221225477`
        /// (`0xC0000005`, access violation) is a real code a shell tool
        /// reports, and narrowing it would silently turn the predicate into
        /// one that can never match.
        code: i64,
    },
    /// Combine multiple conditions with AND
    All { conditions: Vec<HookCondition> },
    /// Combine multiple conditions with OR
    Any { conditions: Vec<HookCondition> },
}

#[derive(Debug, Clone)]
pub struct NativeShellHook {
    pub owner: crate::OwnerRef,
    pub scope: Option<crate::EntryRef>,
    pub handle: u64,
    pub dialect: String,
    pub point: String,
    pub matcher: Option<String>,
}

/// A single hook definition
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct Hook {
    #[serde(skip)]
    pub native_shell: Option<NativeShellHook>,
    /// The event that triggers this hook
    pub event: HookEvent,

    /// Shell command to execute (platform shell: `sh -c` on Unix, `cmd /C` on Windows)
    pub command: String,

    /// Optional conditi
```

### Core Architecture Module: `crates/config/src/setup_state.rs`
```
//! Unified setup-state model for the v0.8.67 constitution-first setup lane
//! (#3403).
//!
//! This is the single record every setup step (#3404–#3412) reads and writes so
//! that "configured", "skipped", "verified", and "ready" mean the same thing
//! everywhere. It is persisted as a JSON sidecar (`setup_state.json`) under
//! `$CODEWHALE_HOME`, written atomically through [`crate::persistence`] so it is
//! independent of `config.toml`'s comment-preserving writes and can never leave
//! a half-written file.
//!
//! The record holds two things:
//!
//! 1. A per-[`SetupStep`] [`StepEntry`] (status, required, safe summary,
//!    writing lane version).
//! 2. The constitution-first fields the wizard, the update checkpoint, and
//!    `/constitution` all coordinate on.
//!
//! Readiness is a *derived* property ([`first_run_ready`](SetupState::first_run_ready)
//! / [`update_ready`](SetupState::update_ready)); it is never persisted, so the
//! rules can evolve without a migration.
//!
//! Secrets never appear here: [`StepEntry::result`] is a short human-facing
//! summary (provider name, model id, mode name), never a key.

use std::collections::BTreeMap;
use std::path::{Path, PathBuf};

use anyhow::{Context, Result};
use serde::{Deserialize, Serialize};

use crate::persistence;

/// Current schema version of the persisted setup-state record.
pub const SETUP_STATE_SCHEMA_VERSION: u32 = 1;

/// Filename of the setup-state sidecar under `$CODEWHALE_HOME`.
pub const SETUP_STATE_FILE_NAME: &str = "setup_state.json";

/// Version of the *telemetry notice content* — not the app version.
///
/// The notice is owed whenever
/// [`SetupState::needs_telemetry_notice`] reports that it has not been shown.
/// Bumping it re-shows the disclosure to prior acceptors and unanswered users,
/// so it is bumped only
/// when the collection policy, schema, or disclosure materially changes. Prior
/// declines remain off. Keying it to the app version would re-prompt every
/// release, which is nagging with extra steps.
pub const TELEMETRY_NOTICE_VERSION: &str = "6";

pub use codewhale_protocol::setup::SetupStep;

/// Status of a single setup step. Shared vocabulary so `/setup`, `doctor`, and
/// the context report never invent their own meanings.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum StepStatus {
    /// Never visited.
    NotStarted,
    /// Suggested for a good first-run experience but not required.
    Recommended,
    /// Available but entirely optional.
    Optional,
    /// Intentionally postponed; surfaces in the report, does not block.
    Deferred,
    /// Currently being worked on.
    InProgress,
    /// A usable route is configured, but has not been checked with the provider.
    Configured,
    /// Completed and checked (e.g. key validated, mode confirmed).
    Verified,
    /// Reached a usable-but-incomplete state needing user action
    /// (e.g. a key that failed validation). Does not block the ready screen.
    NeedsAction,
    /// Attempted and errored.
    Failed,
    /// Explicitly skipped by the user.
    Skipped,
}

impl StepStatus {
    /// True for statuses that count as "the user dealt with this step" for the
    /// purpose of reaching the ready screen.
    #[must_use]
    pub fn is_settled(self) -> bool {
        matches!(
            self,
            StepStatus::Configured
                | StepStatus::Verified
                | StepStatus::NeedsAction
                | StepStatus::Deferred
                | StepStatus::Optional
                | StepStatus::Skipped
        )
    }
}

/// One persisted entry per setup step.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct StepEntry {
    pub status: StepStatus,
    /// Whether this step blocks "ready" for the lane that owns it. First-run and
    /// update lanes differ; see the readiness helpers on [`SetupState`].
    #[serde(default)]
    pub required: bool,
    /// Short, safe human-facing summary — provider name, model id, mode name,
    /// health. **Never a secret.**
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub result: Option<String>,
    /// Lane (e.g. `"0.8.67"`) that last wrote this entry, so staleness is
    /// visible to `/setup`, `doctor`, and the context report.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub version: Option<String>,
}

impl StepEntry {
    /// A freshly-visited entry written by `version`.
    #[must_use]
    pub fn new(status: StepStatus, required: bool, version: impl Into<String>) -> Self {
        Self {
            status,
            required,
            result: None,
            version: Some(version.into()),
        }
    }

    #[must_use]
    pub fn with_result(mut self, result: impl Into<String>) -> Self {
        self.result = Some(result.into());
        self
    }
}

/// The user's constitution decision. Every value except [`Unset`] counts as an
/// explicit choice for readiness.
///
/// [`Unset`]: ConstitutionChoice::Unset
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum ConstitutionChoice {
    /// No decision recorded yet.
    #[default]
    Unset,
    /// Accepted the bundled/default constitution floor. Creates no custom file.
    Bundled,
    /// Created a guided structured user-global constitution.
    GuidedCustom,
    /// Expert full-Markdown override
    /// (`$CODEWHALE_HOME/prompts/constitution.md` + opt-in env).
    ExpertOverride,
    /// Explicitly postponed; bundled law applies until the user returns.
    Deferred,
}

impl ConstitutionChoice {
    #[must_use]
    pub const fn applies_user_global(self) -> bool {
        !matches!(self, Self::Bundled | Self::Deferred | Self::ExpertOverride)
    }

    /// True for any value other than [`Unset`](ConstitutionChoice::Unset).
    #[must_use]
    pub fn is_explicit(self) -> bool {
        !matches!(self, ConstitutionChoice::Unset)
    }
}

/// How the active custom constitution was authored. Recorded alongside
/// [`ConstitutionChoice::GuidedCustom`] so `/setup`, `doctor`, and the report
/// can show provenance without parsing free-text step results.
///
/// This is a *new optional field* rather than a new [`ConstitutionChoice`]
/// variant so records written by this lane still load in older binaries
/// (unknown fields are ignored on read; an unknown enum variant would fail the
/// whole parse and force the inherited-state fallback).
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum ConstitutionAuthoring {
    /// Deterministically rendered from the guided answers.
    Guided,
    /// Drafted by the user's configured model from the guided answers, then
    /// schema-validated, bounded, previewed, and ratified. Advisory authorship
    /// only — the drafting model gains no authority from having written it.
    ModelDrafted,
}

/// Which constitution surface is currently the active user-global law.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum ConstitutionSource {
    /// Only the bundled floor is active.
    #[default]
    Bundled,
    /// A structured `constitution.json` under `$CODEWHALE_HOME`.
    UserGlobal,
    /// An expert full-Markdown override file.
    ExpertOverride,
}

/// Validity of the active user-global constitution file, if any.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum ConstitutionValidity {
    /// No custom file, or validity not yet evaluated.
    #[default]
    Unknown,
    /// Parsed and usable.
    Valid,
    /// Present but failed to parse / structurally invalid.
    Invalid,
    /// Present but carried no usable policy.
    Empty,
    /// Present but could not be read.
    Unreadable,
}

/// Where the current runtime posture came from. Mirrors the rule that a
/// constitution may *recommend* posture but only an explicit config action
/// (#3406) applies it.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum RuntimePostureSource {
    /// Not yet reviewed.
    #[default]
    Unset,
    /// Carried over from existing config without an explicit confirmation.
    Inherited,
    /// The user explicitly reviewed and confirmed the posture in setup.
    Confirmed,
}

impl RuntimePostureSource {
    /// True when posture has been inherited or confirmed (either satisfies
    /// first-run readiness).
    #[must_use]
    pub fn is_reviewed(self) -> bool {
        matches!(
            self,
            RuntimePostureSource::Inherited | RuntimePostureSource::Confirmed
        )
    }
}

/// The persisted, per-version setup-state record.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct SetupState {
    pub schema_version: u32,

    /// Per-step status entries.
    #[serde(default)]
    pub steps: BTreeMap<SetupStep, StepEntry>,

    // ── Constitution-first fields ───────────────────────────────────────
    /// The user's constitution decision.
    #[serde(default)]
    pub constitution_choice: ConstitutionChoice,
    /// Lane version (e.g. `"0.8.67"`) whose constitution checkpoint the user has
    /// completed. Drives the once-per-version update checkpoint (#3794).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub constitution_checkpoint_completed_for: Option<String>,
    /// Language the constitution prose was authored/reviewed in.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub constitution_language: Option<String>,
    /// Which surface is the active user-global law.
    #[serde(default)]
    pub constitution_source: ConstitutionSource,
    /// Validity of the active user-global constitution file.
    #[serde(default)]
    pub constitution_validity: Constituti
```

### Core Architecture Module: `crates/config/src/state_dirs.rs`
```
use crate::config_migration::default_config_path;
use crate::external_credentials::quote_os_path;
use crate::path_io::{
    checked_path_exists, normalize_config_file_path, normalize_project_workspace,
};
use crate::provider_toml::CONFIG_FILE_NAME;
use anyhow::Context as _;
use anyhow::{Result, bail};
use codewhale_paths::{CODEWHALE_APP_DIR, LEGACY_APP_DIR};
use std::ffi::{OsStr, OsString};
use std::path::{Path, PathBuf};

/// Resolve the primary CodeWhale home directory.
///
/// `$CODEWHALE_HOME` takes precedence when set. Otherwise defaults to
/// `$HOME/.codewhale`. This is the write target for new product state.
pub fn codewhale_home() -> Result<PathBuf> {
    codewhale_paths::codewhale_home()
        .map_err(anyhow::Error::new)?
        .context("failed to resolve home directory")
}

/// Whether `$CODEWHALE_HOME` is set to a non-empty value.
///
/// An explicit CodeWhale home is an isolation boundary: state/config resolvers
/// must not fall back to ambient legacy `~/.deepseek` data outside that root.
pub fn codewhale_home_is_explicit() -> bool {
    codewhale_paths::codewhale_home_is_explicit()
}

/// Resolve the legacy DeepSeek home directory (`$HOME/.deepseek`).
///
/// Always returns the legacy path regardless of whether it exists.
pub fn legacy_deepseek_home() -> Result<PathBuf> {
    codewhale_paths::legacy_deepseek_home().context("failed to resolve home directory")
}

/// Reject state subdirs that could escape the state root via path injection.
///
/// `ensure_state_dir` / `resolve_state_dir` are public APIs taking an arbitrary
/// subdir string; every in-tree caller passes a hardcoded single component
/// (e.g. `"sessions"`, `"."`). This validates defensively so a future caller
/// can never traverse out of the state root via `..` components or an absolute
/// path. Nested relative paths such as `"a/b"` are permitted.
pub(crate) fn ensure_safe_state_subdir(subdir: &str) -> Result<()> {
    if subdir.is_empty() {
        bail!("state subdir must not be empty");
    }
    let path = std::path::Path::new(subdir);
    if path.is_absolute() {
        bail!("state subdir must not be an absolute path: {subdir}");
    }
    if path.components().any(|c| {
        matches!(
            c,
            std::path::Component::RootDir | std::path::Component::Prefix(_)
        )
    }) {
        bail!("state subdir must not contain a root or prefix: {subdir}");
    }
    if path
        .components()
        .any(|c| matches!(c, std::path::Component::ParentDir))
    {
        bail!("state subdir must not contain parent-dir (..) components: {subdir}");
    }
    Ok(())
}

/// Resolve a state subdirectory, preferring the CodeWhale root if
/// it already exists, otherwise falling back to the legacy root.
///
/// This is the read-path resolver: it returns the primary path when
/// migration has occurred or on a fresh install, but keeps reading
/// from the legacy path for users who haven't migrated yet.
pub fn resolve_state_dir(subdir: &str) -> Result<PathBuf> {
    ensure_safe_state_subdir(subdir)?;
    let explicit_codewhale_home = codewhale_home_is_explicit();
    let primary = codewhale_home()?.join(subdir);
    if explicit_codewhale_home || primary.exists() {
        return Ok(primary);
    }
    let legacy = legacy_deepseek_home()?.join(subdir);
    if legacy.exists() {
        return Ok(legacy);
    }
    // Neither exists — return primary for first-write creation.
    Ok(primary)
}

/// Ensure a state subdirectory exists under the primary CodeWhale root,
/// creating it if necessary. This is the write-path resolver.
///
/// On the first creation of a real subdirectory (not the root sentinel `"."`),
/// if a legacy `~/.deepseek/<subdir>` exists but the primary
/// `~/.codewhale/<subdir>` does not, the legacy directory is relocated into
/// the primary location so the user keeps their data and the legacy tree
/// stops growing (#3240). After migration, [`resolve_state_dir`] finds the
/// data in the primary location; the read resolver itself is unchanged.
pub fn ensure_state_dir(subdir: &str) -> Result<PathBuf> {
    let (dir, migration) = ensure_state_dir_with_migration(subdir)?;
    if let Some(migration) = migration {
        eprintln!("{}", migration.user_notice());
    }
    Ok(dir)
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum StateMigrationKind {
    Relocated,
    Copied,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct StateMigration {
    pub subdir: String,
    pub legacy_path: PathBuf,
    pub primary_path: PathBuf,
    pub kind: StateMigrationKind,
}

impl StateMigration {
    pub fn user_notice(&self) -> String {
        let action = match self.kind {
            StateMigrationKind::Relocated => "relocated",
            StateMigrationKind::Copied => "copied",
        };
        let legacy_detail = match self.kind {
            StateMigrationKind::Relocated => {
                "The legacy .deepseek copy for this state path was removed by the move."
            }
            StateMigrationKind::Copied => {
                "The legacy .deepseek copy was left in place because a direct move failed."
            }
        };

        format!(
            "Codewhale migrated legacy state ({action}):\n  {} -> {}\nYour data was preserved. Use .codewhale as the canonical state location from now on.\n{legacy_detail}\nIf no other apps use it, you can remove the legacy .deepseek tree after confirming everything looks right.",
            self.legacy_path.display(),
            self.primary_path.display(),
        )
    }
}

/// Variant of [`ensure_state_dir`] that exposes whether a legacy state path was
/// migrated. Most callers should use [`ensure_state_dir`]; this is kept for
/// tests and future UI surfaces that want to render the notice themselves.
pub fn ensure_state_dir_with_migration(subdir: &str) -> Result<(PathBuf, Option<StateMigration>)> {
    ensure_safe_state_subdir(subdir)?;
    let explicit_codewhale_home = codewhale_home_is_explicit();
    let dir = codewhale_home()?.join(subdir);
    let migration = if explicit_codewhale_home {
        None
    } else {
        match migrate_legacy_state_dir(&dir, subdir)? {
            LegacyStateMigration::NotNeeded => None,
            LegacyStateMigration::Migrated(migration) => Some(migration),
            // Creating an empty primary here would make it authoritative and
            // hide the legacy data for good. Keep using the legacy directory
            // (the read resolver does the same) and retry on the next call.
            LegacyStateMigration::Failed { legacy } => return Ok((legacy, None)),
        }
    };
    std::fs::create_dir_all(&dir)
        .with_context(|| format!("failed to create {}/", dir.display()))?;
    Ok((dir, migration))
}

pub(crate) enum LegacyStateMigration {
    NotNeeded,
    Migrated(StateMigration),
    /// Neither the move nor the copy completed. The primary was left absent,
    /// so the legacy directory stays authoritative and migration retries.
    Failed {
        legacy: PathBuf,
    },
}

/// One-time relocation of a legacy `~/.deepseek/<subdir>` state directory into
/// the primary `~/.codewhale/<subdir>` location (#3240). No-op once the primary
/// exists, for the root sentinel `"."` (a whole-tree move is owned by the
/// config-file migration), or when no legacy directory is present.
pub(crate) fn migrate_legacy_state_dir(
    primary: &Path,
    subdir: &str,
) -> Result<LegacyStateMigration> {
    if primary.exists() || subdir == "." || subdir.is_empty() {
        return Ok(LegacyStateMigration::NotNeeded);
    }
    let legacy = match legacy_deepseek_home() {
        Ok(home) => home.join(subdir),
        Err(_) => return Ok(LegacyStateMigration::NotNeeded),
    };
    if !legacy.exists() {
        return Ok(LegacyStateMigration::NotNeeded);
    }
    // The primary's parent (the ~/.codewhale root) must exist for the rename.
    if let Some(parent) = primary.parent()
        && let Err(err) = std::fs::create_dir_all(parent)
    {
        tracing::warn!(
            target: "config::migration",
            "Could not create {} for state migration ({}); writing to primary anyway",
            parent.display(),
            err
        );
    }
    match std::fs::rename(&legacy, primary) {
        Ok(()) => {
            tracing::info!(
                target: "config::migration",
                "Migrated legacy state directory {} -> {} (relocated). The .deepseek copy was removed.",
                legacy.display(),
                primary.display()
            );
            return Ok(LegacyStateMigration::Migrated(StateMigration {
                subdir: subdir.to_string(),
                legacy_path: legacy,
                primary_path: primary.to_path_buf(),
                kind: StateMigrationKind::Relocated,
            }));
        }
        Err(err) => {
            // Cross-device rename or permission issue: fall back to a
            // recursive copy so the user keeps their data. The legacy tree is
            // left in place; it stops growing because writes now target the
            // primary path.
            match copy_dir_into_place(&legacy, primary) {
                Ok(()) => {
                    tracing::info!(
                        target: "config::migration",
                        "Migrated legacy state directory {} -> {} (copied; rename failed: {err}). \
                         The legacy .deepseek copy was left in place.",
                        legacy.display(),
                        primary.display()
                    );
                    return Ok(LegacyStateMigration::Migrated(StateMigration {
                        subdir: subdir.to_string(),
                        legacy_path: legacy,
                        primary_path: primary.to_path_buf(),
                        kind: StateMigrationKind::Copied,
                    }));
                }
                Err(copy_err) => {
                    // A concurrent process may have completed t
```

### Core Architecture Module: `crates/core/src/context_reference.rs`
```
//! Durable context reference records and media attachment parsing.
//!
//! Separated from composer completion and terminal-only UI so session persistence,
//! image attachment, and engine history can reference context and attachment items
//! without depending on `codewhale-tui`.

use serde::{Deserialize, Serialize};

/// The transcript keeps the user's compact text (`@path` or `[Attached ...]`)
/// readable. This record preserves the exact target and inclusion state for
/// the context inspector and for session resume without leaking raw metadata
/// into the visible history cell.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct ContextReference {
    pub kind: ContextReferenceKind,
    pub source: ContextReferenceSource,
    /// Short badge for terminal display, e.g. `file`, `dir`, `image`.
    pub badge: String,
    /// Compact display label from the transcript, without the leading `@`.
    pub label: String,
    /// Resolved target path or URI-equivalent string.
    pub target: String,
    pub included: bool,
    pub expanded: bool,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub detail: Option<String>,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum ContextReferenceKind {
    File,
    Directory,
    Missing,
    Unsupported,
    MediaMention,
    MediaAttachment,
    /// `@git` / `@diff` — curated git context rather than a path (#4067).
    GitContext,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum ContextReferenceSource {
    AtMention,
    Attachment,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct MediaAttachmentReference {
    pub kind: String,
    pub path: String,
    pub start_byte: usize,
    pub end_byte: usize,
}

/// Extract media attachment references from text formatted as `[Attached <kind>: <path>]`.
#[must_use]
pub fn media_attachment_references(input: &str) -> Vec<MediaAttachmentReference> {
    let mut out = Vec::new();
    let mut offset = 0usize;
    for line in input.split_inclusive('\n') {
        let start_byte = offset;
        let end_byte = offset + line.len();
        offset = end_byte;
        let trimmed = line.trim();
        let Some(body) = trimmed
            .strip_prefix("[Attached ")
            .and_then(|value| value.strip_suffix(']'))
        else {
            continue;
        };
        let Some((kind, rest)) = body.split_once(": ") else {
            continue;
        };
        let path = attachment_path(rest).trim();
        if !path.is_empty() {
            out.push(MediaAttachmentReference {
                kind: kind.trim().to_string(),
                path: path.to_string(),
                start_byte,
                end_byte,
            });
        }
    }
    out
}

/// The path in `<description> at <path>` or a bare `<path>`. Attachment
/// producers write absolute paths, and a description never starts with one,
/// so the separator is the first ` at ` followed by an absolute path.
/// Splitting at the last ` at ` broke paths that contain one, such as macOS
/// screenshot names (`Screenshot 2026-09-28 at 9.18.11 AM.png`). Text with no
/// absolute candidate (hand-written or older sessions) keeps the last-` at `
/// split it always had.
fn attachment_path(rest: &str) -> &str {
    if looks_absolute(rest) {
        return rest;
    }
    rest.match_indices(" at ")
        .map(|(idx, sep)| &rest[idx + sep.len()..])
        .find(|candidate| looks_absolute(candidate))
        .or_else(|| rest.rsplit_once(" at ").map(|(_, path)| path))
        .unwrap_or(rest)
}

fn looks_absolute(path: &str) -> bool {
    let bytes = path.as_bytes();
    path.starts_with(['/', '\\', '~'])
        || (bytes.len() >= 3
            && bytes[0].is_ascii_alphabetic()
            && bytes[1] == b':'
            && matches!(bytes[2], b'\\' | b'/'))
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn serialization_roundtrip() {
        let reference = ContextReference {
            kind: ContextReferenceKind::File,
            source: ContextReferenceSource::AtMention,
            badge: "file".to_string(),
            label: "test.rs".to_string(),
            target: "/path/to/test.rs".to_string(),
            included: true,
            expanded: false,
            detail: Some("included".to_string()),
        };
        let json = serde_json::to_string(&reference).unwrap();
        let deserialized: ContextReference = serde_json::from_str(&json).unwrap();
        assert_eq!(reference, deserialized);
    }

    #[test]
    fn parses_media_attachments() {
        let input = "Here is the screenshot:\n[Attached image: 100x100 at /tmp/shot.png]\nPlease analyze it.";
        let refs = media_attachment_references(input);
        assert_eq!(refs.len(), 1);
        assert_eq!(refs[0].kind, "image");
        assert_eq!(refs[0].path, "/tmp/shot.png");
    }

    #[test]
    fn attachment_paths_may_contain_at() {
        let shot = "/Users/x/Desktop/Screenshot 2026-09-28 at 9.18.11 AM.png";
        let bare = format!("[Attached image: {shot}]");
        assert_eq!(media_attachment_references(&bare)[0].path, shot);
        let described = format!("[Attached image: 8x4 PNG (2KB) at {shot}]");
        assert_eq!(media_attachment_references(&described)[0].path, shot);
        let windows = r"[Attached image: 8x4 PNG at C:\Users\x\Shot at noon.png]";
        assert_eq!(
            media_attachment_references(windows)[0].path,
            r"C:\Users\x\Shot at noon.png"
        );
        let relative = "[Attached image: 8x4 PNG at shots/a.png]";
        assert_eq!(media_attachment_references(relative)[0].path, "shots/a.png");
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7639** (2026-12-01): **fix(wecom): finish the open preview on observation timeout**
  *Symptoms*: ## Problem  When WeCom has already shown part of a turn and observation times out, the bridge sends the timeout notice as a separate reply. The original preview still waits for a finish frame.  ## Change  Pass the accumulated reply through the existing WeCom stream finalizer on timeout. It keeps the partial answer, appends the timeout notice and finishes the same stream ID. This uses the existing message size limit and splitting behavior.  ## Verification  - Ran the shipping bridge against a loopback Runtime that emitted `Partial answer` and kept the event stream open past a one-second timeout. The old bridge left the preview unfinished. The fixed bridge sent `finish: true` on the same ID with the partial answer and timeout notice. - Ran all six chat bridge suites. 242 tests passed and one was skipped. An earlier shared approval fixture failure did not reproduce on the base or on either candidate rerun. - Ran `scripts/preflight.sh --check`, `node --check` on both changed modules and `git diff --check`. 

- **Issue #7638** (2026-12-01): **fix(runtime-sdk): honor the last SSE event and valid ID**
  *Symptoms*: ## What and why  The Runtime SDK now uses the last `event` and last valid `id` when an SSE frame repeats those fields. Previously the first fields could give a Fleet event an earlier status and replay cursor. The parser also ignores IDs containing NUL, as EventSource does.  ## Where this came from  In a loopback Fleet stream, one frame declared `fleet.worker.heartbeat` with ID `fev1_previous`, then `fleet.worker.exited` with ID `fev1_exit`. The old SDK reported the heartbeat and earlier ID. Native EventSource and the updated SDK both report `fleet.worker.exited` with `fev1_exit`.  ## How I tested it  - Ran the regression against the original code and observed the earlier event and cursor. - Replayed the same data over loopback to both SDK versions and native EventSource, including a trailing invalid ID. - `npm --prefix npm/runtime-sdk test` passed 29 tests, syntax validation, and TypeScript checks. - `scripts/preflight.sh --check` passed.  ## Checklist  - [x] Focused fix based on current `main`. - [x] Formatting and regression checks passed. - [x] Feature registry and documentation changes are N/A for this parser correction. - [x] The commit includes the `Behaviour` line. 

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

### Incident Patch 1: `f1d67379` (2026-12-02)
**Commit Message**: No-behaviour-change: require the Fleet denial-stop receipt

Hosted Linux job 143445795434 settled the actor in 1.29s. Fleet correctly preserves FLEET_NO_PROGRESS_STOP after repeated permission denials. Assert that authoritative failed status and make the fixture final report describe its blocked work. Keep the parent receipts, model calls and physical denial checks.

**File**: `crates/engine/src/core/engine/tests/child_host.rs` (modified, +6/-2)
```diff
@@ -2303,7 +2303,9 @@ async fn child_auto_review_blocks_propagate_to_parent_without_retry_grant_or_pau
             r#"{"risk_level":"high","decision":"deny","reason":"third block no pause"}"#,
         )
     });
-    mock.push_factory(|_| canned::simple_text_turn("Child completed after blocks."));
+    mock.push_factory(|_| {
+        canned::simple_text_turn("No changes made. The requested actions were denied.")
+    });
 
     core.model_client = Some(mock.clone());
     core.install_child_job(job.clone(), Vec::new()).unwrap();
@@ -2342,7 +2344,9 @@ async fn child_auto_review_blocks_propagate_to_parent_without_retry_grant_or_pau
     }
     assert_eq!(
         result.status,
-        crate::tools::subagent::SubAgentStatus::Completed
+        crate::tools::subagent::SubAgentStatus::Failed(
+            crate::core::engine::dispatch::FLEET_NO_PROGRESS_STOP.to_string()
+        )
     );
     assert_eq!(mock.call_count(), 8);
     assert!(!dir.path().join(".env").exists());
```

---

### Incident Patch 2: `ea5b31a6` (2026-12-02)
**Commit Message**: feat(tui): render announced tool cells as Queued until ToolExecutionStarted (L6)

Building on d55c27e90c9 (real-dispatch tool clocks and span-split
removal), tool cells now start in ToolStatus::Queued on ToolCallStarted
and flip to ToolStatus::Running (with ExecCell.started_at) only when
ToolExecutionStarted arrives.

Changes:
- Add ToolStatus::Queued and ToolStatus::is_active() in history.rs,
  rendering Queued with the NEUTRAL glyph, MessageId::ToolStatusQueued,
  dim ink (TEXT_DIM), and no spinner motion (has_live_motion stays
  Running-only).
- Start all announced tool cells in handle_tool_call_started as Queued;
  add handle_tool_execution_started in tool_routing.rs (wired from
  EngineEvent::ToolExecutionStarted in event_loop.rs) to flip Queued ->
  Running and set ExecCell.started_at.
- Narrow ExecWait to Approval only (delete ExecWait::Queue and the
  queue half of hold_exec_cards_for_approval), and replace
  start_exec_card with clear_exec_card_approval_hold in
  note_human_decision_delivered (apply.rs) so an approved shell returns
  to Queued until Engine dispatches it.
- Treat Queued like Running for liveness and interruption/finalisation
  across active_cell.rs, tool_ro

**File**: `CHANGELOG.md` (modified, +1/-1)
```diff
@@ -121,7 +121,7 @@ Codewhale v0.10.5 introduces the unified Agent Board (`/dashboard`), saved Plan
 - **Action-family telemetry reports canonical per-action names:** `tool_usage` now reports `Git`, `Run`, `Web`, `tasks`, `automation`, and `github` calls under their canonical per-action name (such as `git_status` or `task_gate_run`) instead of the family name.
 - **A slow verifier no longer holds the turn:** with `background` omitted, `Run` `action: verifiers` starts the built-in gates as background jobs, returns the ones that finish within 30 s and leaves the rest running under their task ids, instead of blocking for up to 10 minutes. Calls with custom commands or a `timeout_ms` still run in the foreground. `level: quick` no longer runs `cargo check --workspace --all-targets` (workflow completion gates still compile Rust), and cancelling a gate kills its process group at once.
 - **Steering while tools run:** a steer sent during a tool batch skips the calls that have not started and refunds their per-turn budget, and a running read-only call is cancelled and reported as interrupted instead of as never run. Pressing Esc after a steer still drops the steer. Several `tool_search` calls in one response now run alongside the rest of their batch instead of after it.
-- **Tool lifecycle truth and mid-turn steering:** tool items in the Runtime store stay `queued` until real dispatch (`tool.execution_started`), `exec --output-format stream-json` and TUI session/shell clocks measure execution time excluding queue and approval waits, and unrun skipped/cancelled calls show as `Stopped` in the TUI instead of `Failed`. Steers from any client (TUI, Desktop, mobile, HTTP) now stop running parallel read-only calls, release foreground shell waits, refuse further `execute_tools` / `rlm` nested calls, skip remaining hook/guardian gates, and withdraw unanswered approval cards on owner steer (cancelled receipt, never denied). Dropped unbounded auxiliary review/refutation model calls also record missing-usage rows.
+- **Tool lifecycle truth and mid-turn steering:** tool items in the Runtime store and TUI tool cells stay `queued` (neutral dim glyph, no spinner motion) until real dispatch (`tool.execution_started`), `exec --output-format stream-json` and TUI session/shell clocks measure execution time excluding queue and approval waits, and unrun skipped/cancelled calls show as `Stopped` in the TUI instead of `Failed`. Steers from any client (TUI, Desktop, mobile, HTTP) now stop running parallel read-only calls, release foreground shell waits, refuse further `execute_tools` / `rlm` nested calls, skip remaining hook/guardian gates, and withdraw unanswered approval cards on owner steer (cancelled receipt, never denied). Dropped unbounded auxiliary review/refutation model calls also record missing-usage rows.
 - `verify` stops after 10 minutes and records its critic request's usage even when the request times out or is cancelled. `Git` status reports the HEAD commit and staged, modified, untracked and conflicted counts, and says when it was limited to a path. `codewhale doctor --brief` works without `--installs`, `codewhale models` prints fetch times as dates, sub-agent rosters call usage complete only after every worker has finished, and the `forget` skill now updates installed copies that were never edited and names both ways to turn memory on. A sub-agent's copy of the MCP status note never includes a server the sub-agent cannot use.
 - **Verifier auto-backgrounding, steer preemption, accurate tool-running states, and shakeout polish:** `Run { action: "verifiers" }` (`verifiers` card label, separated from `VerifyTool`) no longer runs `cargo check --workspace --all-targets` under `level = "quick"`, auto-backgrounds after 30s, and cancels process trees immediately; `Event::ToolCallStarted` emits per batch so queued `tool_search` calls no longer appear stuck running behind serial barriers or self-conflicting catalog writes; `execute_tools` / `turn_loop` polls `wait_turn_steer()` between batches; `VerifyTool` runs `ReadOnly` with a 120s timeout; `tool_search` preserves fresh query matches under the 16-tool cap; `Git` `status` includes `head_sha` and explicit clean/dirty counts; `codewhale doctor --brief` works standalone; `codewhale models` formats timestamps legibly; sub-agent usage reconciles partial/cancelled workers and configured Fleet routes avoid false `unverified` labels; and `build-lock.py` prints waiting status after 2s contention.
 - **Verifier auto-backgrounding, steer preemption, accurate tool-running states, and shakeout polish:** `Run { action: "verifiers" }` (`check` family card label, separated from `VerifyTool`) no longer runs `cargo check --workspace --all-targets` under `level = "quick"`, auto-backgrounds after 30s, and cancels process trees immediately; `Event::ToolCallStarted` emits per batch so queued `tool_search` calls no longer appear stuck running behind serial barriers or self-conflicting catalog writes; `e
```

**File**: `crates/tui/CHANGELOG.md` (modified, +1/-1)
```diff
@@ -121,7 +121,7 @@ Codewhale v0.10.5 introduces the unified Agent Board (`/dashboard`), saved Plan
 - **Action-family telemetry reports canonical per-action names:** `tool_usage` now reports `Git`, `Run`, `Web`, `tasks`, `automation`, and `github` calls under their canonical per-action name (such as `git_status` or `task_gate_run`) instead of the family name.
 - **A slow verifier no longer holds the turn:** with `background` omitted, `Run` `action: verifiers` starts the built-in gates as background jobs, returns the ones that finish within 30 s and leaves the rest running under their task ids, instead of blocking for up to 10 minutes. Calls with custom commands or a `timeout_ms` still run in the foreground. `level: quick` no longer runs `cargo check --workspace --all-targets` (workflow completion gates still compile Rust), and cancelling a gate kills its process group at once.
 - **Steering while tools run:** a steer sent during a tool batch skips the calls that have not started and refunds their per-turn budget, and a running read-only call is cancelled and reported as interrupted instead of as never run. Pressing Esc after a steer still drops the steer. Several `tool_search` calls in one response now run alongside the rest of their batch instead of after it.
-- **Tool lifecycle truth and mid-turn steering:** tool items in the Runtime store stay `queued` until real dispatch (`tool.execution_started`), `exec --output-format stream-json` and TUI session/shell clocks measure execution time excluding queue and approval waits, and unrun skipped/cancelled calls show as `Stopped` in the TUI instead of `Failed`. Steers from any client (TUI, Desktop, mobile, HTTP) now stop running parallel read-only calls, release foreground shell waits, refuse further `execute_tools` / `rlm` nested calls, skip remaining hook/guardian gates, and withdraw unanswered approval cards on owner steer (cancelled receipt, never denied). Dropped unbounded auxiliary review/refutation model calls also record missing-usage rows.
+- **Tool lifecycle truth and mid-turn steering:** tool items in the Runtime store and TUI tool cells stay `queued` (neutral dim glyph, no spinner motion) until real dispatch (`tool.execution_started`), `exec --output-format stream-json` and TUI session/shell clocks measure execution time excluding queue and approval waits, and unrun skipped/cancelled calls show as `Stopped` in the TUI instead of `Failed`. Steers from any client (TUI, Desktop, mobile, HTTP) now stop running parallel read-only calls, release foreground shell waits, refuse further `execute_tools` / `rlm` nested calls, skip remaining hook/guardian gates, and withdraw unanswered approval cards on owner steer (cancelled receipt, never denied). Dropped unbounded auxiliary review/refutation model calls also record missing-usage rows.
 - `verify` stops after 10 minutes and records its critic request's usage even when the request times out or is cancelled. `Git` status reports the HEAD commit and staged, modified, untracked and conflicted counts, and says when it was limited to a path. `codewhale doctor --brief` works without `--installs`, `codewhale models` prints fetch times as dates, sub-agent rosters call usage complete only after every worker has finished, and the `forget` skill now updates installed copies that were never edited and names both ways to turn memory on. A sub-agent's copy of the MCP status note never includes a server the sub-agent cannot use.
 - **Verifier auto-backgrounding, steer preemption, accurate tool-running states, and shakeout polish:** `Run { action: "verifiers" }` (`verifiers` card label, separated from `VerifyTool`) no longer runs `cargo check --workspace --all-targets` under `level = "quick"`, auto-backgrounds after 30s, and cancels process trees immediately; `Event::ToolCallStarted` emits per batch so queued `tool_search` calls no longer appear stuck running behind serial barriers or self-conflicting catalog writes; `execute_tools` / `turn_loop` polls `wait_turn_steer()` between batches; `VerifyTool` runs `ReadOnly` with a 120s timeout; `tool_search` preserves fresh query matches under the 16-tool cap; `Git` `status` includes `head_sha` and explicit clean/dirty counts; `codewhale doctor --brief` works standalone; `codewhale models` formats timestamps legibly; sub-agent usage reconciles partial/cancelled workers and configured Fleet routes avoid false `unverified` labels; and `build-lock.py` prints waiting status after 2s contention.
 - **Verifier auto-backgrounding, steer preemption, accurate tool-running states, and shakeout polish:** `Run { action: "verifiers" }` (`check` family card label, separated from `VerifyTool`) no longer runs `cargo check --workspace --all-targets` under `level = "quick"`, auto-backgrounds after 30s, and cancels process trees immediately; `Event::ToolCallStarted` emits per batch so queued `tool_search` calls no longer appear stuck running behind serial barriers or self-conflicting catalog writes; `e
```

**File**: `crates/tui/src/tui/active_cell.rs` (modified, +29/-8)
```diff
@@ -203,32 +203,36 @@ fn mark_running_as_interrupted(cell: &mut HistoryCell) {
         return;
     };
     match tool_cell {
-        ToolCell::Exec(exec) if exec.status == ToolStatus::Running => {
+        ToolCell::Exec(exec) if exec.status.is_active() => {
             exec.status = ToolStatus::Stopped;
+            exec.waiting = None;
         }
         ToolCell::Exploring(explore) => {
             for entry in &mut explore.entries {
-                if entry.status == ToolStatus::Running {
+                if entry.status.is_active() {
                     entry.status = ToolStatus::Stopped;
                 }
             }
         }
-        ToolCell::PlanUpdate(plan) if plan.status == ToolStatus::Running => {
+        ToolCell::PlanUpdate(plan) if plan.status.is_active() => {
             plan.status = ToolStatus::Stopped;
         }
-        ToolCell::PatchSummary(patch) if patch.status == ToolStatus::Running => {
+        ToolCell::PatchSummary(patch) if patch.status.is_active() => {
             patch.status = ToolStatus::Stopped;
         }
-        ToolCell::Review(review) if review.status == ToolStatus::Running => {
+        ToolCell::Review(review) if review.status.is_active() => {
             review.status = ToolStatus::Stopped;
         }
-        ToolCell::Mcp(mcp) if mcp.status == ToolStatus::Running => {
+        ToolCell::Mcp(mcp) if mcp.status.is_active() => {
             mcp.status = ToolStatus::Stopped;
         }
-        ToolCell::WebSearch(search) if search.status == ToolStatus::Running => {
+        ToolCell::WebSearch(search) if search.status.is_active() => {
             search.status = ToolStatus::Stopped;
         }
-        ToolCell::Generic(generic) if generic.status == ToolStatus::Running => {
+        ToolCell::DataDisplay(data) if data.status.is_active() => {
+            data.status = ToolStatus::Stopped;
+        }
+        ToolCell::Generic(generic) if generic.status.is_active() => {
             generic.status = ToolStatus::Stopped;
         }
         _ => {}
@@ -403,4 +407,21 @@ mod tests {
             "interrupted thinking should stop streaming so the spinner exits"
         );
     }
+
+    #[test]
+    fn interrupt_stops_queued_tools_and_clears_approval_hold() {
+        let mut cell = ActiveCell::new();
+        let mut exec = exec_cell("sleep 10");
+        if let HistoryCell::Tool(ToolCell::Exec(ref mut inner)) = exec {
+            inner.status = ToolStatus::Queued;
+            inner.waiting = Some(crate::tui::history::ExecWait::Approval);
+        }
+        cell.push_tool("q-1", exec);
+        cell.mark_in_progress_as_interrupted();
+        let HistoryCell::Tool(ToolCell::Exec(inner)) = &cell.entries()[0] else {
+            panic!("expected exec cell");
+        };
+        assert_eq!(inner.status, ToolStatus::Stopped);
+        assert_eq!(inner.waiting, None);
+    }
 }
```

**File**: `crates/tui/src/tui/app.rs` (modified, +2/-2)
```diff
@@ -7006,7 +7006,7 @@ impl App {
                 let HistoryCell::Tool(ToolCell::Generic(tool)) = cell else {
                     return false;
                 };
-                if tool.name != "workflow" || tool.status == ToolStatus::Running {
+                if tool.name != "workflow" || tool.status.is_active() {
                     return false;
                 }
                 let Some(value) = record_of(tool) else {
@@ -7043,7 +7043,7 @@ impl App {
             let HistoryCell::Tool(ToolCell::Generic(tool)) = &history[first] else {
                 return None;
             };
-            let still_started = tool.status != ToolStatus::Running
+            let still_started = !tool.status.is_active()
                 && record_of(tool).is_some_and(|value| {
                     matches!(
                         value.get("status").and_then(serde_json::Value::as_str),
```

**File**: `crates/tui/src/tui/history.rs` (modified, +33/-26)
```diff
@@ -326,7 +326,7 @@ impl HistoryCell {
                 false
             }
             HistoryCell::Tool(ToolCell::Exec(exec)) if exec.waiting.is_some() => false,
-            HistoryCell::Tool(tool) => tool.is_running(),
+            HistoryCell::Tool(tool) => tool.status() == Some(ToolStatus::Running),
             HistoryCell::User { .. }
             | HistoryCell::System { .. }
             | HistoryCell::Error { .. }
@@ -1029,7 +1029,7 @@ impl ToolCell {
 
     #[must_use]
     pub fn is_running(&self) -> bool {
-        self.status() == Some(ToolStatus::Running)
+        self.status().is_some_and(ToolStatus::is_active)
     }
 
     #[must_use]
@@ -1131,6 +1131,7 @@ impl ToolCell {
 /// Overall status for a tool execution.
 #[derive(Debug, Clone, Copy, PartialEq, Eq)]
 pub enum ToolStatus {
+    Queued,
     Running,
     Success,
     Hydrated,
@@ -1140,10 +1141,16 @@ pub enum ToolStatus {
     Failed,
 }
 
+impl ToolStatus {
+    #[must_use]
+    pub const fn is_active(self) -> bool {
+        matches!(self, Self::Queued | Self::Running)
+    }
+}
+
 #[derive(Debug, Clone, Copy, PartialEq, Eq)]
 pub enum ExecWait {
     Approval,
-    Queue,
 }
 
 /// Shell command execution rendering data.
@@ -1176,7 +1183,7 @@ impl ExecCell {
 
     /// Foreground `exec_shell` blocking the turn.
     fn is_foreground_shell_wait(&self) -> bool {
-        self.status == ToolStatus::Running
+        self.status.is_active()
             && self.source == ExecSource::Assistant
             && self.interaction.is_none()
     }
@@ -1348,7 +1355,7 @@ impl ExecCell {
                     locale,
                     true,
                 ));
-            } else if self.status != ToolStatus::Running && mode != RenderMode::Live {
+            } else if !self.status.is_active() && mode != RenderMode::Live {
                 // #3031: Suppress "(no output)" in compact/Live mode;
                 // the success header is enough signal.
                 lines.push(Line::from(Span::styled(
@@ -1390,7 +1397,9 @@ impl ExecCell {
                 ToolStatus::Failed => {
                     description.is_some() || headline_clipped || multi_line_command
                 }
-                ToolStatus::Running | ToolStatus::Success => multi_line_command,
+                ToolStatus::Queued | ToolStatus::Running | ToolStatus::Success => {
+                    multi_line_command
+                }
                 ToolStatus::Hydrated | ToolStatus::Stopped | ToolStatus::Warning => false,
             };
             if show_command {
@@ -1574,20 +1583,13 @@ impl ExecCell {
 
     fn held_status(&self, locale: Locale) -> Option<String> {
         match (self.waiting, self.status) {
-            (Some(ExecWait::Approval), ToolStatus::Running) => Some(
+            (Some(ExecWait::Approval), status) if status.is_active() => Some(
                 codewhale_localization::tr(
                     locale,
                     codewhale_localization::MessageId::ToolStatusWaitingForApproval,
                 )
                 .into_owned(),
             ),
-            (Some(ExecWait::Queue), ToolStatus::Running) => Some(
-                codewhale_localization::tr(
-                    locale,
-                    codewhale_localization::MessageId::ToolStatusQueued,
-                )
-                .into_owned(),
-            ),
             _ => self
                 .stale_elapsed_since_output_ms
                 .map(|ms| stale_shell_status_label(ms, locale)),
@@ -1617,7 +1619,7 @@ impl ExecCell {
     }
 
     fn finished_duration(&self) -> Option<String> {
-        if self.status == ToolStatus::Running {
+        if self.status.is_active() {
             return None;
         }
         self.duration_ms
@@ -1655,6 +1657,8 @@ impl ExploringCell {
         let any = |wanted: ToolStatus| self.entries.iter().any(|entry| entry.status == wanted);
         if any(ToolStatus::Running) {
             ToolStatus::Running
+        } else if any(ToolStatus::Queued) {
+            ToolStatus::Queued
         } else if any(ToolStatus::Failed) {
             ToolStatus::Failed
         } else if any(ToolStatus::Warning) {
@@ -1693,7 +1697,7 @@ impl ExploringCell {
     ) -> Vec<Line<'static>> {
         let mut lines = Vec::new();
         let status = self.status();
-        let all_done = status != ToolStatus::Running;
+        let all_done = !status.is_active();
         let header_summary = exploring_header_summary(&self.entries);
         let multi_entry = self.entries.len() > 1;
         let header_state: Cow<'static, str> = if multi_entry {
@@ -1708,7 +1712,7 @@ impl ExploringCell {
                 tool_status_label(status, locale)
             }
         } else {
-            tr(locale, MessageId::ToolReceiptRunning)
+            tool_status_label(status, locale)
         };
         // Search-only exploration cards read with the `find` verb so a
         // completed grep renders `find done · Searching for …` instead of the
@@ -1742,7
```

**File**: `crates/tui/src/tui/history/tests.rs` (modified, +54/-0)
```diff
@@ -3887,3 +3887,57 @@ fn execute_tools_card_renders_call_summary_readable_failures_and_unparsable_fall
         "{fallback_live}"
     );
 }
+
+#[test]
+fn queued_tool_cells_use_neutral_dim_non_animated_state_and_support_approval_hold() {
+    let queued_generic = HistoryCell::Tool(ToolCell::Generic(generic_tool(
+        "read_file",
+        ToolStatus::Queued,
+    )));
+    assert!(!queued_generic.has_live_motion());
+    let HistoryCell::Tool(ref tool) = queued_generic else {
+        panic!("expected tool cell");
+    };
+    assert!(tool.is_running());
+    let rendered = lines_text(&queued_generic.lines(80));
+    assert!(rendered.contains("queued"), "{rendered}");
+    assert!(
+        rendered.contains(codewhale_tui_kit::glyphs::NEUTRAL),
+        "{rendered}"
+    );
+    assert_eq!(
+        super::tool_rail_color(ToolStatus::Queued),
+        crate::tui::palette::TEXT_DIM
+    );
+
+    let mut held_exec = ExecCell {
+        command: "cargo test".to_string(),
+        description: None,
+        status: ToolStatus::Queued,
+        output: None,
+        live_output: None,
+        shell_task_id: None,
+        owner_agent_id: None,
+        owner_agent_name: None,
+        started_at: None,
+        duration_ms: None,
+        stale_elapsed_since_output_ms: None,
+        waiting: Some(super::ExecWait::Approval),
+        source: ExecSource::Assistant,
+        interaction: None,
+        output_summary: None,
+    };
+    let held_rendered = lines_text(&held_exec.lines_with_motion(80, false));
+    assert!(
+        held_rendered.contains("waiting for approval"),
+        "{held_rendered}"
+    );
+    assert!(!HistoryCell::Tool(ToolCell::Exec(held_exec.clone())).has_live_motion());
+
+    held_exec.waiting = None;
+    let queued_exec_rendered = lines_text(&held_exec.lines_with_motion(80, false));
+    assert!(
+        queued_exec_rendered.contains("queued"),
+        "{queued_exec_rendered}"
+    );
+}
```

**File**: `crates/tui/src/tui/tool_routing.rs` (modified, +199/-47)
```diff
@@ -70,7 +70,7 @@ pub(super) fn handle_tool_call_started(
                 entries: vec![ExploringEntry {
                     label,
                     search: semantic_name == "grep_files",
-                    status: ToolStatus::Running,
+                    status: ToolStatus::Queued,
                     error: None,
                 }],
             })),
@@ -116,7 +116,7 @@ pub(super) fn handle_tool_call_started(
                 input,
                 HistoryCell::Tool(ToolCell::Exec(ExecCell {
                     command,
-                    status: ToolStatus::Running,
+                    status: ToolStatus::Queued,
                     output: None,
                     live_output: None,
                     shell_task_id: None,
@@ -155,7 +155,7 @@ pub(super) fn handle_tool_call_started(
             input,
             HistoryCell::Tool(ToolCell::Exec(ExecCell {
                 command,
-                status: ToolStatus::Running,
+                status: ToolStatus::Queued,
                 output: None,
                 live_output: None,
                 shell_task_id: None,
@@ -185,7 +185,7 @@ pub(super) fn handle_tool_call_started(
             input,
             HistoryCell::Tool(ToolCell::DataDisplay(DataDisplayCell::from_input(
                 input,
-                ToolStatus::Running,
+                ToolStatus::Queued,
             ))),
         );
         return;
@@ -200,7 +200,7 @@ pub(super) fn handle_tool_call_started(
             input,
             HistoryCell::Tool(ToolCell::PlanUpdate(PlanUpdateCell {
                 snapshot,
-                status: ToolStatus::Running,
+                status: ToolStatus::Queued,
             })),
         );
         return;
@@ -216,7 +216,7 @@ pub(super) fn handle_tool_call_started(
             HistoryCell::Tool(ToolCell::PatchSummary(PatchSummaryCell {
                 path,
                 summary,
-                status: ToolStatus::Running,
+                status: ToolStatus::Queued,
                 error: None,
                 receipt: None,
             })),
@@ -233,7 +233,7 @@ pub(super) fn handle_tool_call_started(
             input,
             HistoryCell::Tool(ToolCell::Review(ReviewCell {
                 target,
-                status: ToolStatus::Running,
+                status: ToolStatus::Queued,
                 output: None,
                 error: None,
             })),
@@ -249,7 +249,7 @@ pub(super) fn handle_tool_call_started(
             input,
             HistoryCell::Tool(ToolCell::Mcp(McpToolCell {
                 tool: name.to_string(),
-                status: ToolStatus::Running,
+                status: ToolStatus::Queued,
                 content: None,
                 is_image: false,
             })),
@@ -284,7 +284,7 @@ pub(super) fn handle_tool_call_started(
             input,
             HistoryCell::Tool(ToolCell::WebSearch(WebSearchCell {
                 query,
-                status: ToolStatus::Running,
+                status: ToolStatus::Queued,
                 summary: None,
                 source: None,
                 degraded: None,
@@ -325,7 +325,7 @@ pub(super) fn handle_tool_call_started(
         input,
         HistoryCell::Tool(ToolCell::Generic(GenericToolCell {
             name: semantic_name.to_string(),
-            status: ToolStatus::Running,
+            status: ToolStatus::Queued,
             input_summary,
             output: None,
             prompts: None,
@@ -357,32 +357,12 @@ fn push_active_tool_cell(
 }
 
 pub(crate) fn hold_exec_cards_for_approval(app: &mut App, tool_id: &str) {
-    if !codewhale_engine::tools::subagent::SubAgentManager::is_child_approval_id(tool_id) {
-        let queued: Vec<usize> = app
-            .tool_cells
-            .iter()
-            .filter(|(id, _)| id.as_str() != tool_id)
-            .map(|(_, &index)| index)
-            .filter(|&index| {
-                matches!(
-                    app.cell_at_virtual_index(index),
-                    Some(HistoryCell::Tool(ToolCell::Exec(exec)))
-                        if exec.status == ToolStatus::Running
-                            && exec.started_at.is_none()
-                            && exec.waiting.is_none()
-                )
-            })
-            .collect();
-        for index in queued {
-            set_exec_card_waiting(app, index, Some(ExecWait::Queue));
-        }
-    }
     if let Some(&index) = app.tool_cells.get(tool_id) {
         set_exec_card_waiting(app, index, Some(ExecWait::Approval));
     }
 }
 
-pub(crate) fn start_exec_card(app: &mut App, tool_id: &str) {
+pub(crate) fn clear_exec_card_approval_hold(app: &mut App, tool_id: &str) {
     if let Some(&index) = app.tool_cells.get(tool_id) {
         set_exec_card_waiting(app, index, None);
     }
@@ -433,19 +413,95 @@ pub(crate) fn record_execute_tools_nested_call(app: &mut App, call_id: &str, act
     }
 }
 
+pub(crate) fn handle_tool_execution_started(app: &mut App, tool
```

**File**: `crates/tui/src/tui/ui/activity_detail.rs` (modified, +4/-8)
```diff
@@ -239,14 +239,10 @@ fn activity_cell_label(app: &App, cell_index: usize, cell: &HistoryCell) -> Stri
 fn tool_duration_for_activity(tool: &ToolCell) -> Option<u64> {
     match tool {
         ToolCell::Exec(cell) => cell.duration_ms.or_else(|| {
-            (cell.status == ToolStatus::Running).then(|| {
-                u64::try_from(
-                    cell.started_at
-                        .map(|started| started.elapsed().as_millis())
-                        .unwrap_or_default(),
-                )
-                .unwrap_or(u64::MAX)
-            })
+            (cell.status == ToolStatus::Running)
+                .then_some(cell.started_at)
+                .flatten()
+                .map(|started| u64::try_from(started.elapsed().as_millis()).unwrap_or(u64::MAX))
         }),
         _ => None,
     }
```

---

### Incident Patch 3: `4d0ba622` (2026-12-02)
**Commit Message**: chore(engine,tui): update runtime-contract budget and conformance goldens for Wave 4b surface cuts

Re-lock scripts/runtime-contract-budget.json (55 metrics, 21 identities)
and regenerate the prompt and event conformance goldens atop combined Wave
4a + Wave 4b: Plan, Act, and Operate now share one byte-identical 13-tool
active head (26,062 bytes, execute_tools without tool_search), and
Act/Operate full catalogs drop from 55 to 46 tools (92,790 -> 85,176 bytes).

No-behaviour-change: refreshes runtime-contract budget ceilings/identities
and conformance golden baselines to match the landed Wave 4b tool-surface
cuts and Plan execute_tools unification.

Verified: python3 scripts/check-runtime-contract-budget.py PASS (55 metrics,
21 identities) and cargo test --locked --all-features -p codewhale-tui --lib
conformance:: PASS locally.

Co-Authored-By: Gemini 4 Neon <[REDACTED_EMAIL]>

**File**: `crates/tui/tests/fixtures/conformance/prompt/agent_suggest.golden.json` (modified, +5/-6)
```diff
@@ -2,9 +2,9 @@
   "system_sha256": "69ac88e47bff0e07755266896860ad396110c87a4b2cbf3255b5b1dd50379cdb",
   "system_bytes": 5977,
   "system_blocks": 4,
-  "tools_sha256": "a0276aa48359191b364418b74e5afdcc08aca4aeb1e085cd7b1876bf14932d64",
-  "tools_bytes": 15547,
-  "tool_count": 13,
+  "tools_sha256": "e5d8dbde2d7a65b1579b11ed6a7e6c23fcacfa91953ec28312c613c4e81eec65",
+  "tools_bytes": 14189,
+  "tool_count": 12,
   "tool_names": [
     "bash",
     "create_goal",
@@ -17,10 +17,9 @@
     "read",
     "todo_write",
     "write",
-    "execute_tools",
-    "tool_search"
+    "execute_tools"
   ],
-  "prefix_sha256": "88602f15c45aa94555913d955aca422a12bb660eb65c4b3ca86e8942cb0915f5",
+  "prefix_sha256": "1df04a091c5fe8eda468684dd1c3c9afeb50d39025eaf9a284f76f47ccead2bc",
   "masks": [
     "<WORKSPACE>",
     "<HOME>",
```

**File**: `crates/tui/tests/fixtures/conformance/prompt/agent_suggest.tools.golden.json` (modified, +1/-38)
```diff
@@ -419,7 +419,7 @@
   {
     "type": "execute_tools_20260918",
     "name": "execute_tools",
-    "description": "Run a JavaScript program composing tool calls via `await tools.call(name, args)` or `await tools.<namespace>.<op>(args)`; returns bounded JSON. Use for dependent, repetitive, MCP, plugin or deferred tool calls: intermediate results stay in the program. Discover tools without loading them: `await tools.list(namespace?, {limit})`, `await tools.search(query, {namespace, limit})` and `await tools.describe(names)` return signatures and summaries. Call entries marked direct_only outside the program. Every nested call passes the same permission checks as a direct call; approval pauses the program until the user decides; denial throws (catch to continue). Results are {content, metadata, truncated}; a bare MCP JSON text block parses into content; check truncated before trusting counts (when set, JSON content keeps only its leading elements; page the rest with retrieve_tool_result {ref: truncated.ref, mode: 'json'}). Not available in programs: agent, workflow, request_user_input, nested execute_tools, interactive shells, sandbox escalation, Computer Use, MCP sign-in; inline images need a direct call. 4 concurrent calls; return capped at 16 KiB.",
+    "description": "Run a JavaScript program over tools; only its return value comes back. Use it for MCP tools, tools not in your list, and dependent or batched calls. `tools.search(query)`, `tools.list(namespace?)` and `tools.describe(names)` return names, TypeScript signatures and summaries; `tools.call(name, args)` or `tools.<server>.<op>(args)` runs one. Entries marked direct_only cannot run in a program: `tools.load(names)` adds their schemas to your next step. Every nested call passes the same permission checks as a direct call; an approval pauses the program and a denial throws. Results are {content, metadata, truncated}; when truncated is set, content is partial: page the rest with retrieve_tool_result {ref: truncated.ref, mode: 'json'}. 4 calls run at once; the return value is capped at 16 KiB.",
     "input_schema": {
       "type": "object",
       "properties": {
@@ -435,43 +435,6 @@
     "allowed_callers": [
       "direct"
     ],
-    "defer_loading": false
-  },
-  {
-    "type": "tool_search_20251119",
-    "name": "tool_search",
-    "description": "Search deferred tool definitions and return matching references. Deferred tools include `Git`, `Run`, `Web`, `tasks`, `request_user_input`, `github`, `automation`, `review`, `session_search`, `terminal_run`, `apply_patch`, `context_archive_search`, `context_archive_get`, `registry_sync`, `start_registry_mcp_server`, and tools from connected MCP servers. Calling one by name also loads it.",
-    "input_schema": {
-      "type": "object",
-      "properties": {
-        "query": {
-          "type": "string",
-          "description": "Search query for tool discovery."
-        },
-        "match": {
-          "type": "string",
-          "enum": [
-            "bm25",
-            "regex"
-          ],
-          "default": "bm25",
-          "description": "Matching algorithm: bm25 for natural-language matching, regex for a regular expression over tool names/descriptions/schema."
-        },
-        "max_results": {
-          "type": "integer",
-          "minimum": 1,
-          "maximum": 8,
-          "default": 4,
-          "description": "Maximum number of matching tool references to return."
-        }
-      },
-      "required": [
-        "query"
-      ]
-    },
-    "allowed_callers": [
-      "direct"
-    ],
     "defer_loading": false,
     "cache_control": {
       "type": "ephemeral"
```

**File**: `crates/tui/tests/fixtures/conformance/prompt/plan_mode.golden.json` (modified, +4/-4)
```diff
@@ -2,8 +2,8 @@
   "system_sha256": "69ac88e47bff0e07755266896860ad396110c87a4b2cbf3255b5b1dd50379cdb",
   "system_bytes": 5977,
   "system_blocks": 4,
-  "tools_sha256": "05e182371c17efbc0ae7434936177f60a2a982fea1f863cfe5461c232a62dbdc",
-  "tools_bytes": 13886,
+  "tools_sha256": "e5d8dbde2d7a65b1579b11ed6a7e6c23fcacfa91953ec28312c613c4e81eec65",
+  "tools_bytes": 14189,
   "tool_count": 12,
   "tool_names": [
     "bash",
@@ -17,9 +17,9 @@
     "read",
     "todo_write",
     "write",
-    "tool_search"
+    "execute_tools"
   ],
-  "prefix_sha256": "ed656b4305ea78b1838794eea58536725d1f424bfe1d2833496ded6962926bcb",
+  "prefix_sha256": "1df04a091c5fe8eda468684dd1c3c9afeb50d39025eaf9a284f76f47ccead2bc",
   "masks": [
     "<WORKSPACE>",
     "<HOME>",
```

**File**: `crates/tui/tests/fixtures/conformance/prompt/plan_mode.tools.golden.json` (modified, +6/-22)
```diff
@@ -417,35 +417,19 @@
     "defer_loading": false
   },
   {
-    "type": "tool_search_20251119",
-    "name": "tool_search",
-    "description": "Search deferred tool definitions and return matching references. Deferred tools include `Git`, `Web`, `tasks`, `request_user_input`, `github`, `automation`, `review`, `context_archive_search`, `context_archive_get`, `registry_sync`, `start_registry_mcp_server`, and tools from connected MCP servers. Calling one by name also loads it.",
+    "type": "execute_tools_20260918",
+    "name": "execute_tools",
+    "description": "Run a JavaScript program over tools; only its return value comes back. Use it for MCP tools, tools not in your list, and dependent or batched calls. `tools.search(query)`, `tools.list(namespace?)` and `tools.describe(names)` return names, TypeScript signatures and summaries; `tools.call(name, args)` or `tools.<server>.<op>(args)` runs one. Entries marked direct_only cannot run in a program: `tools.load(names)` adds their schemas to your next step. Every nested call passes the same permission checks as a direct call; an approval pauses the program and a denial throws. Results are {content, metadata, truncated}; when truncated is set, content is partial: page the rest with retrieve_tool_result {ref: truncated.ref, mode: 'json'}. 4 calls run at once; the return value is capped at 16 KiB.",
     "input_schema": {
       "type": "object",
       "properties": {
-        "query": {
-          "type": "string",
-          "description": "Search query for tool discovery."
-        },
-        "match": {
+        "code": {
           "type": "string",
-          "enum": [
-            "bm25",
-            "regex"
-          ],
-          "default": "bm25",
-          "description": "Matching algorithm: bm25 for natural-language matching, regex for a regular expression over tool names/descriptions/schema."
-        },
-        "max_results": {
-          "type": "integer",
-          "minimum": 1,
-          "maximum": 8,
-          "default": 4,
-          "description": "Maximum number of matching tool references to return."
+          "description": "JavaScript program. The return value (or thrown error) becomes the result; use tools.list/tools.search/tools.describe for discovery and tools.call(name, argsObject) or tools.<namespace>.<op>(argsObject) for tool calls."
         }
       },
       "required": [
-        "query"
+        "code"
       ]
     },
     "allowed_callers": [
```

**File**: `crates/tui/tests/fixtures/conformance/prompt/trusted_project_instructions.golden.json` (modified, +5/-6)
```diff
@@ -2,9 +2,9 @@
   "system_sha256": "69ac88e47bff0e07755266896860ad396110c87a4b2cbf3255b5b1dd50379cdb",
   "system_bytes": 5977,
   "system_blocks": 4,
-  "tools_sha256": "a0276aa48359191b364418b74e5afdcc08aca4aeb1e085cd7b1876bf14932d64",
-  "tools_bytes": 15547,
-  "tool_count": 13,
+  "tools_sha256": "e5d8dbde2d7a65b1579b11ed6a7e6c23fcacfa91953ec28312c613c4e81eec65",
+  "tools_bytes": 14189,
+  "tool_count": 12,
   "tool_names": [
     "bash",
     "create_goal",
@@ -17,10 +17,9 @@
     "read",
     "todo_write",
     "write",
-    "execute_tools",
-    "tool_search"
+    "execute_tools"
   ],
-  "prefix_sha256": "88602f15c45aa94555913d955aca422a12bb660eb65c4b3ca86e8942cb0915f5",
+  "prefix_sha256": "1df04a091c5fe8eda468684dd1c3c9afeb50d39025eaf9a284f76f47ccead2bc",
   "masks": [
     "<WORKSPACE>",
     "<HOME>",
```

**File**: `crates/tui/tests/fixtures/conformance/prompt/trusted_project_instructions.tools.golden.json` (modified, +1/-38)
```diff
@@ -419,7 +419,7 @@
   {
     "type": "execute_tools_20260918",
     "name": "execute_tools",
-    "description": "Run a JavaScript program composing tool calls via `await tools.call(name, args)` or `await tools.<namespace>.<op>(args)`; returns bounded JSON. Use for dependent, repetitive, MCP, plugin or deferred tool calls: intermediate results stay in the program. Discover tools without loading them: `await tools.list(namespace?, {limit})`, `await tools.search(query, {namespace, limit})` and `await tools.describe(names)` return signatures and summaries. Call entries marked direct_only outside the program. Every nested call passes the same permission checks as a direct call; approval pauses the program until the user decides; denial throws (catch to continue). Results are {content, metadata, truncated}; a bare MCP JSON text block parses into content; check truncated before trusting counts (when set, JSON content keeps only its leading elements; page the rest with retrieve_tool_result {ref: truncated.ref, mode: 'json'}). Not available in programs: agent, workflow, request_user_input, nested execute_tools, interactive shells, sandbox escalation, Computer Use, MCP sign-in; inline images need a direct call. 4 concurrent calls; return capped at 16 KiB.",
+    "description": "Run a JavaScript program over tools; only its return value comes back. Use it for MCP tools, tools not in your list, and dependent or batched calls. `tools.search(query)`, `tools.list(namespace?)` and `tools.describe(names)` return names, TypeScript signatures and summaries; `tools.call(name, args)` or `tools.<server>.<op>(args)` runs one. Entries marked direct_only cannot run in a program: `tools.load(names)` adds their schemas to your next step. Every nested call passes the same permission checks as a direct call; an approval pauses the program and a denial throws. Results are {content, metadata, truncated}; when truncated is set, content is partial: page the rest with retrieve_tool_result {ref: truncated.ref, mode: 'json'}. 4 calls run at once; the return value is capped at 16 KiB.",
     "input_schema": {
       "type": "object",
       "properties": {
@@ -435,43 +435,6 @@
     "allowed_callers": [
       "direct"
     ],
-    "defer_loading": false
-  },
-  {
-    "type": "tool_search_20251119",
-    "name": "tool_search",
-    "description": "Search deferred tool definitions and return matching references. Deferred tools include `Git`, `Run`, `Web`, `tasks`, `request_user_input`, `github`, `automation`, `review`, `session_search`, `terminal_run`, `apply_patch`, `context_archive_search`, `context_archive_get`, `registry_sync`, `start_registry_mcp_server`, and tools from connected MCP servers. Calling one by name also loads it.",
-    "input_schema": {
-      "type": "object",
-      "properties": {
-        "query": {
-          "type": "string",
-          "description": "Search query for tool discovery."
-        },
-        "match": {
-          "type": "string",
-          "enum": [
-            "bm25",
-            "regex"
-          ],
-          "default": "bm25",
-          "description": "Matching algorithm: bm25 for natural-language matching, regex for a regular expression over tool names/descriptions/schema."
-        },
-        "max_results": {
-          "type": "integer",
-          "minimum": 1,
-          "maximum": 8,
-          "default": 4,
-          "description": "Maximum number of matching tool references to return."
-        }
-      },
-      "required": [
-        "query"
-      ]
-    },
-    "allowed_callers": [
-      "direct"
-    ],
     "defer_loading": false,
     "cache_control": {
       "type": "ephemeral"
```

**File**: `scripts/runtime-contract-budget.json` (modified, +26/-47)
```diff
@@ -15,6 +15,7 @@
   "_cw8266_mcp_payloads": "2026-11-18: CW-8266 documents execute_tools unwrapped JSON truncation/ref (+77 B active) and retrieve_tool_result mode=json/jsonpath (+356 B full), reconciled atop v9d toolbox-v3 + automation.rs trim (-8 B Plan full, -61 B Act/Operate full): Act/Operate active 30032 -> 30109 B (7508 -> 7528 est. tokens), Act/Operate full 87653 -> 88025 B (21914 -> 22007 est. tokens), Plan full 58011 -> 58003 B (14503 -> 14501 est. tokens). Measured provider-free on Linux x86_64 Boat farm via print_mode_tool_catalog_metrics; all tool names/counts/identities unchanged. bytes/4 remains an estimate, not provider usage or billing.",
   "_cw8266_toolbox": "2026-11-18: CW-8266 removes `lsp` from `tool_registry` when LSP is disabled (`!lsp_manager.config().enabled`) and derives `tool_search`'s description from the deferred catalog: Act/Operate full tools 55 -> 54 (identity d67b680503178673d506a71f502e1d7b89087d1a3c6833dda45b14143d6a630e, 88621 -> 87653 B, 22156 -> 21914 est. tokens), Act/Operate active 30093 -> 30032 B (7524 -> 7508 est. tokens), Plan full 58128 -> 58011 B (14532 -> 14503 est. tokens), Plan active 27445 -> 27328 B (6862 -> 6832 est. tokens). Measured provider-free on Linux x86_64 Boat farm via print_mode_tool_catalog_metrics; all other identities and prompt/context/skill ceilings unchanged. bytes/4 remains an estimate, not provider usage or billing.",
   "_cw_0105_harness_fixes": "2026-12-01: v0.10.5 Wave 1 harness fixes document Code Mode in-VM discovery (tools.list, tools.search, tools.describe, tools.<namespace>.<op> proxies) on execute_tools and tighten verify/Git tool descriptions while moving the tool cache breakpoint to the last eager tool. Measured provider-free on macOS aarch64 from e8cb121b175 via the four runtime-contract metric tests: Act/Operate active 27122 -> 27386 B (+264 B, 6781 -> 6847 est. tokens), Act/Operate full 92252 -> 92790 B (+538 B, 23063 -> 23198 est. tokens), Plan full 59634 -> 59664 B (+30 B, 14909 -> 14916 est. tokens), Plan active 25733 -> 25725 B (-8 B, 6434 -> 6432 est. tokens). All 21 tool-name/stage identities, system-prompt ceilings, representative-context ceilings, and skill-discovery metrics are unchanged. bytes/4 remains an estimate, not provider usage or billing.",
+  "_cw_0105_wave4b_codemode_cuts": "2026-12-01: v0.10.5 Wave 4b admits execute_tools in Plan mode so Plan, Act, and Operate share one 13-tool active head without tool_search on the wire, and cuts deprecated/merged full-surface tools (context_archive_get, diagnostics, finance, harness, note, project_map, session_get, tool_search, verify). Measured provider-free on macOS aarch64 atop Wave 4a+4b via scripts/measure-runtime-contract.py (55 metrics, 21 identities): Plan/Act/Operate active 26062 B (6516 est. tokens, 13 tools; down from Act 27386 B / 14 tools; Plan swaps tool_search for execute_tools +337 B to match Act byte-for-byte), Plan full 59664 -> 59447 B (14862 est. tokens, 32 tools), Act/Operate full 92790 -> 85176 B (-7614 B, 21294 est. tokens, 55 -> 46 tools). Re-lock from a Linux Lint run if CI reports host drift. bytes/4 remains an estimate, not provider usage or billing.",
   "_lean_harness_20261109": "2026-11-09: the lean harness (CURRENT_DECISIONS \u00a794; CW-7923/CW-7926) intentionally shrinks the prompt core (base representative stage 9063 -> 5749 bytes; total 11707 -> 7181), drops the skills index from the prompt (discovery is load_skill by search), defers context_archive_get, context_archive_search and workflow behind tool_search, moves workspace instructions into a history message, and pages read results in lines only. Every representative-stage identity re-hashes and numeric ceilings move down with the smaller surfaces. Measured provider-free on macOS aarch64 from fdff4514a9 with the existing runtime-contract metric tests through scripts/dev-cargo.sh. bytes/4 remains an estimate, not provider usage or billing.",
   "_pr7046_jsonpath_description": "2026-10-22: grew by the merged contributor PR #7046 (b961994290), which documented the JSONPath subset the web tool actually accepts. That is one model-visible description string on web_tool's `fields` argument: active catalog +132 bytes, full catalog +295 bytes, the same in act, operate and plan. No tool was added and no identity changed; the growth is the text the model needs to stop sending recursive descent and filters that the parser rejects. Remeasured on afeb9cea31's tree, 55 metrics, 21 identities.",
   "_sub_20261114_task_shell_wait": "2026-11-14: task_shell_wait adds optional task_ids and until (\"any\"|\"all\") on Act/Operate (Plan does not register task_shell_wait). Measured provider-free on Linux x86_64 atop CW-8215's runtime-contract budget: Act/Operate active tool schemas 29275 -> 29697 B (+422 B), 7319 -> 7425 estimated tokens; Act/Operate full tool schemas 87803 -> 88225 B (+422 B), 21951 -> 22057 estimated tokens. Plan schemas, all tool names/counts/identities, representative-context stages,
```

#### Recent Merged Pull Requests:
- **PR #7643** (closed): chore(deps): bump the npm_and_yarn group across 1 directory with 2 updates (@dependabot[bot])
- **PR #7642** (closed): chore(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 in /crates/engine/extension-host in the npm_and_yarn group across 1 directory (@dependabot[bot])
- **PR #7639** (2026-12-01): fix(wecom): finish the open preview on observation timeout (@NieZhuZhu)
- **PR #7638** (2026-12-01): fix(runtime-sdk): honor the last SSE event and valid ID (@NieZhuZhu)
- **PR #7637** (2026-12-01): Preserve triple backticks inside Telegram code blocks (@NieZhuZhu)
- **PR #7636** (2026-12-01): docs(bridges): give the Feishu and WeCom group prefix as /ds, not /cw (@divya0795)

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

## X. No-behaviour-change: require the Fleet denial-stop receipt

**RULE**:
When implementing operations in `crates/engine/src/core/engine/tests/child_host.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in codewhale-hq/Codewhale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f1d67379`: No-behaviour-change: require the Fleet denial-stop receipt. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/engine/src/core/engine/tests/child_host.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    mock.push_factory(|_| {
        canned::simple_text_turn("No changes made. The requested actions were denied.")
    });
        crate::tools::subagent::SubAgentStatus::Failed(
            crate::core::engine::dispatch::FLEET_NO_PROGRESS_STOP.to_string()
        )
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    mock.push_factory(|_| canned::simple_text_turn("Child completed after blocks."));
        crate::tools::subagent::SubAgentStatus::Completed
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f1d67379` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
