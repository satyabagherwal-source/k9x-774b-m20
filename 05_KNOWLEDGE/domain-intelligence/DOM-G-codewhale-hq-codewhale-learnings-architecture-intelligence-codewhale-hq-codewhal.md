# Domain G — Architecture Intelligence: Architecture Intelligence: codewhale-hq-codewhale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T11:00:09.574Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-codewhale-hq-codewhale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T11:00:09.574Z`  
> **Learning ID**: `LEARN-EVO-codewhale-hq-codewhale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from codewhale-hq-codewhale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/codewhale-hq-codewhale-learnings.md`  
> **Source**: github ([https://github.com/codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale))  
> **Source Version**: `7ade42fc`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T10:59:57.532Z  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): codewhale-hq/Codewhale

> **Canonical Artifact**: `07_PROJECT_LEARNING/codewhale-hq-codewhale-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T10:59:57.402Z  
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

### Incident Patch 1: `17130de2` (2026-12-03)
**Commit Message**: fix(engine,tui): bound usage replay fingerprints and add lossless journal archive retention (Refs #6842)

Replace unbounded unordered usage replay sets with an insertion-ordered
`OrderedFingerprintSet` (4,096 unpinned cap) across `SessionCostSnapshot`,
`cost_status`, and the TUI while pinning active `.late-usage/` ledger entries,
`accounted_usage_sources`, and synthetic unavailable/overflow sentinels
(failing closed without eviction when a ledger is unreadable) so saved
sessions stay bounded without double-counting spend on reload.

Stream `.journal-archive/` reads line-by-line with a 16 MiB per-line safety
bound across lossless compressed cold segments (`<id>.<seq>.jsonl.xz`, 0o600)
and the hot `.jsonl` tail, add automatic lossless rotation and deduplication
at 4 MiB, switch `/tree`, `trim_session_for_transport`, and runtime fork hints
to streaming ID/summary scans, surface read-only archive stats and orphans in
`codewhale doctor` (`--full` and `--json`), and add `codewhale sessions archive
[list|compact|prune]` (dry-run by default, `--apply` gated by live-session
locks and explicit prune selectors).

Behaviour: Usage replay fingerprints in saved sessions and live TUI/cost
state n

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -139,6 +139,7 @@ Codewhale v0.10.5 introduces the unified Agent Board (`/dashboard`), saved Plan
 ### Fixed
 
 - Unified non-strict `list_dir` and the remaining single-file readers (`validate_data`, `rlm`, `fim_edit`, `pandoc_convert`, and `review`) onto the verified-handle read path (with confined directory/handle verification and extension-preserving staged input for `pandoc_convert`), and enabled zero-boilerplate `provider = "<id>"` resolution across CLI and runtime config loaders for bundled OpenAI-compatible descriptors (`prime`, `tinker`, `trustedrouter`, and siblings) without requiring a manual `[providers.<id>]` boilerplate table.
+- Bounded usage replay fingerprints (`OrderedFingerprintSet`, 4,096 unpinned cap across `SessionCostSnapshot`, `cost_status`, and the TUI) while pinning live `.late-usage/` records, `accounted_usage_sources`, and synthetic gap sentinels (failing closed when a ledger is unreadable) so saved sessions cannot grow without bound or double-count spend on reload. Journal archives (`.journal-archive/`) now stream line-by-line with a 16 MiB per-line safety bound, rotate and deduplicate losslessly into owner-only `.jsonl.xz` segments at 4 MiB without deleting history, report read-only usage and orphans in `codewhale doctor` (`--full` and `--json`), and add `codewhale sessions archive [list|compact|prune]` (dry-run by default, `--apply` gated by live-session locks) ([#6842](https://github.com/codewhale-hq/Codewhale/issues/6842)).
 - Sub-agent durable state (`subagents.v3.json`) now serializes non-empty stores compactly, strips inline `checkpoint.messages` when non-continuable or backed by `subagent-transcripts/` (hydrating resume on demand), clears ephemeral `delivery_evidence.baseline` snapshots after verification and cancel preservation, ages out abandoned `WaitingForUser` and prior-session records by wall-clock timestamp, compacts automatically in four tiers before failing a terminal receipt write (syncing evictions back into live memory), and classifies unprunable store-limit errors as deterministic `ErrorCategory::State` (`subagent_store_limit_exceeded`) instead of retrying as transient. Thanks [@7jrxt42BxFZo4iAnN4CX](https://github.com/7jrxt42BxFZo4iAnN4CX) ([#7641](https://github.com/codewhale-hq/Codewhale/issues/7641)).
 - Tightened `codewhale metrics` 16 MiB inspection cap handling: session metadata and `--since` filters now admit atomically before reading session bodies or tools, `RuntimeThreadStore` walks short-circuit immediately on cap hit, partial Fleet replay tasks are preserved and flagged, JSON and human headers report `retained_bytes`, `retention_limit_bytes`, `skipped_after_cap`, and legacy `receipt_inspection_exhausted`, and undated compaction audit rows no longer leak under `--since`. Thanks [@7jrxt42BxFZo4iAnN4CX](https://github.com/7jrxt42BxFZo4iAnN4CX) ([#7578](https://github.com/codewhale-hq/Codewhale/issues/7578)).
 - Hardened verified file reads and permission diagnostics across platforms: Windows `\\?\` verbatim drive and UNC paths now match read deny-lists and opened-handle boundaries consistently, unlinked credential files behind symlinked `$CODEWHALE_HOME` directories stay blocked, `read_file` refuses outside-workspace hardlinks and reports workspace directories as execution errors, `read_media` reads through a single verified file handle, PDF byte staging runs off the async runtime and closes its write handle before `pdftotext` reads it, `permissions.toml` warnings now flag unreachable action-family rules (`rlm`, `tasks`, `automation`, `github`, `File`, `Git`, `Run`, `Web`) and surface through Runtime API listings, and `/permissions` and Simplified Chinese docs align `never` posture and root-only hook scope. Thanks [@Android-Login-Analysis](https://github.com/Android-Login-Analysis) ([#7576](https://github.com/codewhale-hq/Codewhale/issues/7576)).
```

**File**: `crates/app-server/src/runtime_api/thread_history.rs` (modified, +2/-3)
```diff
@@ -1499,9 +1499,8 @@ async fn mutate_in_owner(
                             return Ok(false);
                         };
                         Ok(
-                            codewhale_engine::session_manager::load_journal_archive(&dir, &id)?
-                                .iter()
-                                .any(|archived| archived.id == entry),
+                            codewhale_engine::session_manager::load_journal_archive_ids(&dir, &id)?
+                                .contains(&entry),
                         )
                     })
                     .await
```

**File**: `crates/engine/src/cost_status.rs` (modified, +241/-5)
```diff
@@ -1,7 +1,7 @@
 //! Usage projections and source attribution receipts.
 
 use codewhale_runtime::safe_label::{safe_receipt_field, sanitize_persisted_route_label};
-use std::collections::{BTreeMap, BTreeSet, HashSet};
+use std::collections::{BTreeMap, BTreeSet, HashSet, VecDeque};
 use std::sync::{Arc, Mutex, OnceLock};
 
 use chrono::{DateTime, Utc};
@@ -11,6 +11,156 @@ use crate::route_billing::BillingPresentation;
 use codewhale_config::ProviderKind;
 use codewhale_models::Usage;
 
+pub const MAX_USAGE_SOURCE_FINGERPRINTS: usize = 4_096;
+
+#[derive(Debug, Clone, Default)]
+pub struct OrderedFingerprintSet {
+    order: VecDeque<String>,
+    index: HashSet<String>,
+}
+
+impl OrderedFingerprintSet {
+    #[must_use]
+    pub fn new() -> Self {
+        Self::default()
+    }
+
+    #[must_use]
+    pub fn len(&self) -> usize {
+        self.order.len()
+    }
+
+    #[must_use]
+    pub fn is_empty(&self) -> bool {
+        self.order.is_empty()
+    }
+
+    #[must_use]
+    pub fn contains(&self, value: &str) -> bool {
+        self.index.contains(value)
+    }
+
+    pub fn insert(&mut self, value: String) -> bool {
+        if self.index.insert(value.clone()) {
+            self.order.push_back(value);
+            true
+        } else {
+            false
+        }
+    }
+
+    pub fn clear(&mut self) {
+        self.order.clear();
+        self.index.clear();
+    }
+
+    pub fn iter(&self) -> std::collections::vec_deque::Iter<'_, String> {
+        self.order.iter()
+    }
+
+    pub fn compact_keeping_pinned(
+        &mut self,
+        cap: usize,
+        mut is_pinned: impl FnMut(&str) -> bool,
+    ) -> usize {
+        if self.order.len() <= cap {
+            return 0;
+        }
+        let excess = self.order.len() - cap;
+        let mut evicted = 0usize;
+        let mut retained = VecDeque::with_capacity(self.order.len().min(cap));
+        while let Some(fingerprint) = self.order.pop_front() {
+            if evicted < excess && !is_pinned(&fingerprint) {
+                self.index.remove(&fingerprint);
+                evicted += 1;
+            } else {
+                retained.push_back(fingerprint);
+            }
+        }
+        self.order = retained;
+        evicted
+    }
+}
+
+impl PartialEq for OrderedFingerprintSet {
+    fn eq(&self, other: &Self) -> bool {
+        self.index == other.index
+    }
+}
+
+impl Eq for OrderedFingerprintSet {}
+
+impl Extend<String> for OrderedFingerprintSet {
+    fn extend<T: IntoIterator<Item = String>>(&mut self, iter: T) {
+        for item in iter {
+            self.insert(item);
+        }
+    }
+}
+
+impl FromIterator<String> for OrderedFingerprintSet {
+    fn from_iter<T: IntoIterator<Item = String>>(iter: T) -> Self {
+        let mut set = Self::new();
+        set.extend(iter);
+        set
+    }
+}
+
+impl IntoIterator for OrderedFingerprintSet {
+    type Item = String;
+    type IntoIter = std::collections::vec_deque::IntoIter<String>;
+
+    fn into_iter(self) -> Self::IntoIter {
+        self.order.into_iter()
+    }
+}
+
+impl<'a> IntoIterator for &'a OrderedFingerprintSet {
+    type Item = &'a String;
+    type IntoIter = std::collections::vec_deque::Iter<'a, String>;
+
+    fn into_iter(self) -> Self::IntoIter {
+        self.order.iter()
+    }
+}
+
+impl<const N: usize> From<[String; N]> for OrderedFingerprintSet {
+    fn from(items: [String; N]) -> Self {
+        items.into_iter().collect()
+    }
+}
+
+impl From<BTreeSet<String>> for OrderedFingerprintSet {
+    fn from(items: BTreeSet<String>) -> Self {
+        items.into_iter().collect()
+    }
+}
+
+impl From<Vec<String>> for OrderedFingerprintSet {
+    fn from(items: Vec<String>) -> Self {
+        items.into_iter().collect()
+    }
+}
+
+impl serde::Serialize for OrderedFingerprintSet {
+    fn serialize<S>(&self, serializer: S) -> Result<S::Ok, S::Error>
+    where
+        S: serde::Serializer,
+    {
+        self.order.serialize(serializer)
+    }
+}
+
+impl<'de> serde::Deserialize<'de> for OrderedFingerprintSet {
+    fn deserialize<D>(deserializer: D) -> Result<Self, D::Error>
+    where
+        D: serde::Deserializer<'de>,
+    {
+        let items = Vec::<String>::deserialize(deserializer)?;
+        Ok(Self::from(items))
+    }
+}
+
 /// Everything a drained background accrual needs to be explained.
 ///
 /// The money and the coverage/provenance that qualify it are drained together,
@@ -53,6 +203,7 @@ pub struct PendingBackgroundCost {
     /// batch. These travel with the money so a session snapshot can make a
     /// replay idempotent after reload.
     pub usage_source_fingerprints: BTreeSet<String>,
+    pub pinned_usage_source_fingerprints: BTreeSet<String>,
     /// Prompt-cache classes the background routes reported, through
     /// [`crate::pricing::token_usage_for_pricing`] so they never exceed the
     /// input they partition (#6565). `None` until a child reports cache
@@ -1003,11 +1154,25 @@ impl PendingBackgroundCost 
```

**File**: `crates/engine/src/session_manager.rs` (modified, +1570/-105)
```diff
@@ -53,9 +53,107 @@ pub const WORK_GRAPH_IMPORT_ARCHIVE_DIR: &str = ".work-graph-import-archive";
 /// Per-session JSONL sidecar holding journal entries a bounded save moved out
 /// of the session document (#6842): `<sessions>/.journal-archive/<id>.jsonl`.
 pub const JOURNAL_ARCHIVE_DIR: &str = ".journal-archive";
+const JOURNAL_ARCHIVE_ROTATE_BYTES: u64 = 4 * 1024 * 1024;
+const JOURNAL_ARCHIVE_XZ_LEVEL: u32 = 1;
+pub const JOURNAL_ARCHIVE_DOCTOR_WARN_BYTES: u64 = 64 * 1024 * 1024;
+const JOURNAL_ARCHIVE_SEGMENT_SUFFIX: &str = ".jsonl.xz";
 pub const DEFAULT_SESSION_TRIM_TARGET_BYTES: u64 = 7 * 1024 * 1024;
 pub const MIN_SESSION_TRIM_TARGET_BYTES: u64 = 512 * 1024;
 
+#[derive(Debug, Clone, PartialEq, Eq, Serialize)]
+pub struct JournalArchiveSummary {
+    pub unique_entries: usize,
+    pub duplicate_lines: usize,
+    pub total_bytes: u64,
+    pub raw_bytes: u64,
+    pub compressed_bytes: u64,
+    pub segment_count: usize,
+}
+
+#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize)]
+#[serde(rename_all = "snake_case")]
+pub enum JournalArchiveSessionStatus {
+    Active,
+    Archived,
+    Orphaned,
+}
+
+#[derive(Debug, Clone, PartialEq, Eq, Serialize)]
+pub struct JournalArchiveRecord {
+    pub session_id: String,
+    pub status: JournalArchiveSessionStatus,
+    pub segment_count: usize,
+    pub compressed_segments: usize,
+    pub has_hot_tail: bool,
+    pub raw_bytes: u64,
+    pub compressed_bytes: u64,
+    pub total_bytes: u64,
+    pub modified_at: Option<DateTime<Utc>>,
+}
+
+#[derive(Debug, Clone, Default, PartialEq, Eq, Serialize)]
+pub struct JournalArchiveInventory {
+    pub archive_dir: PathBuf,
+    pub present: bool,
+    pub sessions: Vec<JournalArchiveRecord>,
+    pub total_bytes: u64,
+    pub raw_bytes: u64,
+    pub compressed_bytes: u64,
+    pub compressed_segments: usize,
+    pub orphaned_sessions: usize,
+    pub orphaned_bytes: u64,
+    pub unreadable: Vec<String>,
+}
+
+#[derive(Debug, Clone, PartialEq, Eq, Serialize)]
+pub struct JournalArchiveCompactEntry {
+    pub session_id: String,
+    pub before_bytes: u64,
+    pub after_bytes: u64,
+    pub unique_entries: usize,
+    pub duplicate_lines_removed: usize,
+    pub before_segments: usize,
+    pub after_segments: usize,
+    pub applied: bool,
+    pub session_is_live: bool,
+}
+
+#[derive(Debug, Clone, Default, PartialEq, Eq, Serialize)]
+pub struct JournalArchiveCompactReport {
+    pub applied: bool,
+    pub entries: Vec<JournalArchiveCompactEntry>,
+    pub before_bytes: u64,
+    pub after_bytes: u64,
+    pub duplicate_lines_removed: usize,
+}
+
+#[derive(Debug, Clone, Default)]
+pub struct JournalArchivePruneOptions {
+    pub orphans_only: bool,
+    pub session_id: Option<String>,
+    pub older_than_days: Option<u64>,
+    pub apply: bool,
+}
+
+#[derive(Debug, Clone, PartialEq, Eq, Serialize)]
+pub struct JournalArchivePruneTarget {
+    pub session_id: String,
+    pub status: JournalArchiveSessionStatus,
+    pub bytes: u64,
+    pub segment_count: usize,
+    pub modified_at: Option<DateTime<Utc>>,
+    pub session_is_live: bool,
+}
+
+#[derive(Debug, Clone, Default, PartialEq, Eq, Serialize)]
+pub struct JournalArchivePruneReport {
+    pub applied: bool,
+    pub orphans_only: bool,
+    pub targets: Vec<JournalArchivePruneTarget>,
+    pub removed_bytes: u64,
+    pub removed_files: usize,
+}
+
 #[derive(Debug, Clone, PartialEq, Eq)]
 pub struct SessionTrimReport {
     pub session_id: String,
@@ -1419,13 +1517,13 @@ pub struct SessionCostSnapshot {
     pub route_receipts: BTreeSet<String>,
     /// Redacted provider-response identities already settled by their owning
     /// parent or routed projection. Worker records persist the same fingerprints.
-    ///
-    /// Known limit (#6842): unbounded, ~70 bytes per background call. It is
-    /// the replay-idempotency set for money (late-usage overlay and restored
-    /// dedupe), so it is never capped; oversized metadata is refused without
-    /// changing these receipts or reading the full transcript.
-    #[serde(default, skip_serializing_if = "BTreeSet::is_empty")]
-    pub usage_source_fingerprints: BTreeSet<String>,
+    #[serde(
+        default,
+        skip_serializing_if = "crate::cost_status::OrderedFingerprintSet::is_empty"
+    )]
+    pub usage_source_fingerprints: crate::cost_status::OrderedFingerprintSet,
+    #[serde(skip)]
+    pub pinned_late_usage_fingerprints: std::collections::HashSet<String>,
     #[serde(default, skip_serializing_if = "BTreeMap::is_empty")]
     pub accounted_usage_sources: BTreeMap<String, crate::cost_status::UsageSourceContribution>,
     /// Written by builds that track coverage, so a reader can tell "this session
@@ -2377,13 +2475,22 @@ pub fn take_archived_journal_ids(session_id: &str) -> std::collections::HashSet<
         .unwrap_or_default()
 }
 
+#[derive(Deserialize)]
+struct ArchiveEntryId {
+    id: String,
+}
+
+fn is_valid_journal_archive_session_id(id: &str) -> bool {
+    if id
```

**File**: `crates/engine/src/session_manager/test_cases_01.rs` (modified, +157/-0)
```diff
@@ -1492,6 +1492,7 @@
                 .to_string()]
             .into(),
             usage_source_fingerprints: ["response-fingerprint".to_string()].into(),
+            pinned_late_usage_fingerprints: std::collections::HashSet::new(),
             coverage_recorded: true,
         };
         let json = serde_json::to_string(&full).expect("serialize");
@@ -2097,3 +2098,159 @@
                 .contains(LATE_USAGE_UNAVAILABLE_REASON)
         );
     }
+
+    #[test]
+    fn save_session_bounds_usage_source_fingerprints_while_pinning_live_late_usage_ledger() {
+        let tmp = tempdir().expect("tempdir");
+        let manager = SessionManager::new(tmp.path().join("sessions")).expect("manager");
+        let session_id = "bounded-late-usage-pins";
+        save_late_usage_test_session(&manager, session_id);
+
+        let early_source = "late-usage-pinned-source-0";
+        let second_source = "late-usage-pinned-source-1";
+        let early_fp = crate::cost_status::usage_source_fingerprint(early_source);
+        let second_fp = crate::cost_status::usage_source_fingerprint(second_source);
+        let overflow_fp = SessionManager::late_usage_overflow_fingerprint(session_id);
+
+        manager
+            .persist_late_runtime_usage(session_id, "turn-0", &late_usage_test_record(early_source))
+            .expect("persist early late usage");
+        manager
+            .persist_late_runtime_usage(
+                session_id,
+                "turn-1",
+                &late_usage_test_record(second_source),
+            )
+            .expect("persist second late usage");
+
+        let (late_path, _) = manager
+            .ensure_late_usage_paths(session_id)
+            .expect("late usage path");
+        let mut ledger = SessionManager::load_late_usage_unlocked(&late_path).expect("load ledger");
+        ledger.overflowed = true;
+        SessionManager::write_late_usage_ledger(&late_path, &ledger).expect("write overflow");
+
+        let mut loaded = manager
+            .load_session_snapshot(session_id)
+            .expect("initial load with late usage");
+        assert!(loaded.metadata.cost.usage_source_fingerprints.contains(&early_fp));
+        assert!(loaded.metadata.cost.usage_source_fingerprints.contains(&second_fp));
+        assert!(loaded.metadata.cost.usage_source_fingerprints.contains(&overflow_fp));
+        let expected_tokens = loaded.metadata.total_tokens;
+        let expected_subagent_cost = loaded.metadata.cost.subagent_cost_usd;
+        let expected_priced = loaded.metadata.cost.priced_turns;
+        let expected_unpriced = loaded.metadata.cost.unpriced_turns;
+
+        let extra_count = crate::cost_status::MAX_USAGE_SOURCE_FINGERPRINTS + 500;
+        for index in 0..extra_count {
+            loaded.metadata.cost.usage_source_fingerprints.insert(
+                crate::cost_status::usage_source_fingerprint(&format!("legacy-call-{index}")),
+            );
+        }
+        manager.save_session(&loaded).expect("bounded save");
+
+        let first_reload = manager
+            .load_session_snapshot(session_id)
+            .expect("first reload");
+        assert_eq!(
+            first_reload.metadata.cost.usage_source_fingerprints.len(),
+            crate::cost_status::MAX_USAGE_SOURCE_FINGERPRINTS
+        );
+        assert!(
+            first_reload
+                .metadata
+                .cost
+                .usage_source_fingerprints
+                .contains(&early_fp)
+        );
+        assert!(
+            first_reload
+                .metadata
+                .cost
+                .usage_source_fingerprints
+                .contains(&second_fp)
+        );
+        assert!(
+            first_reload
+                .metadata
+                .cost
+                .usage_source_fingerprints
+                .contains(&overflow_fp)
+        );
+        assert!(
+            !first_reload
+                .metadata
+                .cost
+                .usage_source_fingerprints
+                .contains(&crate::cost_status::usage_source_fingerprint(
+                    "legacy-call-0"
+                ))
+        );
+        assert!(
+            first_reload
+                .metadata
+                .cost
+                .usage_source_fingerprints
+                .contains(&crate::cost_status::usage_source_fingerprint(&format!(
+                    "legacy-call-{}",
+                    extra_count - 1
+                )))
+        );
+        assert_eq!(first_reload.metadata.total_tokens, expected_tokens);
+        assert!(
+            (first_reload.metadata.cost.subagent_cost_usd - expected_subagent_cost).abs()
+                < 1e-12
+        );
+        assert_eq!(first_reload.metadata.cost.priced_turns, expected_priced);
+        assert_eq!(first_reload.metadata.cost.unpriced_turns, expected_unpriced);
+
+        let second_reload = manager
+            .load_session_snapshot(session_id)
+            .expect("second re
```

**File**: `crates/engine/src/usage_persistence.rs` (modified, +21/-7)
```diff
@@ -1,7 +1,8 @@
 use crate::cost_status::{
     CostScopeToken, EffectiveRouteEnvelope, EffectiveRouteUsage, RuntimeUsageDropRecord,
     RuntimeUsageMissingReason, RuntimeUsageRecord, mark_retired_usage_source,
-    record_interactive_runtime_usage, record_interactive_runtime_usage_drop,
+    pin_usage_source_fingerprint, record_interactive_runtime_usage,
+    record_interactive_runtime_usage_drop,
 };
 use codewhale_models::Usage;
 
@@ -21,6 +22,7 @@ pub(crate) fn report_runtime_usage_record_for_origin_with_manager(
             return false;
         }
         let _ = record_interactive_runtime_usage(scope, record.clone());
+        pin_usage_source_fingerprint(scope, &record.source_id);
         true
     })?;
     publication?;
@@ -49,8 +51,12 @@ pub fn report_effective_route_for_interactive_origin_with_manager(
     let mut durability = Ok(true);
     match manager.with_live_session_origin(session_id, || {
         durability = manager.persist_legacy_usage_admitted(session_id, turn_id, &record);
-        durability.as_ref().is_ok_and(|handled| *handled)
-            && record_interactive_runtime_usage(scope, record.clone())
+        let persisted = durability.as_ref().is_ok_and(|handled| *handled);
+        let recorded = persisted && record_interactive_runtime_usage(scope, record.clone());
+        if persisted {
+            pin_usage_source_fingerprint(scope, source_id);
+        }
+        recorded
     }) {
         Ok(None) => {
             mark_retired_usage_source(scope, source_id);
@@ -64,9 +70,13 @@ pub fn report_effective_route_for_interactive_origin_with_manager(
         }
         Err(_) => return false,
     }
-    manager
+    let persisted = manager
         .persist_late_runtime_usage(session_id, turn_id, &record)
-        .unwrap_or(false)
+        .unwrap_or(false);
+    if persisted {
+        pin_usage_source_fingerprint(scope, source_id);
+    }
+    persisted
 }
 
 pub fn report_unreceipted_for_interactive_origin(
@@ -152,7 +162,11 @@ pub fn report_missing_usage_for_interactive_origin_with_manager(
         Ok(Some(false)) => {}
         Err(_) => return false,
     }
-    manager
+    let persisted = manager
         .persist_late_runtime_drop(session_id, turn_id, &record)
-        .unwrap_or(false)
+        .unwrap_or(false);
+    if persisted {
+        pin_usage_source_fingerprint(scope, source_id);
+    }
+    persisted
 }
```

**File**: `crates/tui/CHANGELOG.md` (modified, +1/-0)
```diff
@@ -139,6 +139,7 @@ Codewhale v0.10.5 introduces the unified Agent Board (`/dashboard`), saved Plan
 ### Fixed
 
 - Unified non-strict `list_dir` and the remaining single-file readers (`validate_data`, `rlm`, `fim_edit`, `pandoc_convert`, and `review`) onto the verified-handle read path (with confined directory/handle verification and extension-preserving staged input for `pandoc_convert`), and enabled zero-boilerplate `provider = "<id>"` resolution across CLI and runtime config loaders for bundled OpenAI-compatible descriptors (`prime`, `tinker`, `trustedrouter`, and siblings) without requiring a manual `[providers.<id>]` boilerplate table.
+- Bounded usage replay fingerprints (`OrderedFingerprintSet`, 4,096 unpinned cap across `SessionCostSnapshot`, `cost_status`, and the TUI) while pinning live `.late-usage/` records, `accounted_usage_sources`, and synthetic gap sentinels (failing closed when a ledger is unreadable) so saved sessions cannot grow without bound or double-count spend on reload. Journal archives (`.journal-archive/`) now stream line-by-line with a 16 MiB per-line safety bound, rotate and deduplicate losslessly into owner-only `.jsonl.xz` segments at 4 MiB without deleting history, report read-only usage and orphans in `codewhale doctor` (`--full` and `--json`), and add `codewhale sessions archive [list|compact|prune]` (dry-run by default, `--apply` gated by live-session locks) ([#6842](https://github.com/codewhale-hq/Codewhale/issues/6842)).
 - Sub-agent durable state (`subagents.v3.json`) now serializes non-empty stores compactly, strips inline `checkpoint.messages` when non-continuable or backed by `subagent-transcripts/` (hydrating resume on demand), clears ephemeral `delivery_evidence.baseline` snapshots after verification and cancel preservation, ages out abandoned `WaitingForUser` and prior-session records by wall-clock timestamp, compacts automatically in four tiers before failing a terminal receipt write (syncing evictions back into live memory), and classifies unprunable store-limit errors as deterministic `ErrorCategory::State` (`subagent_store_limit_exceeded`) instead of retrying as transient. Thanks [@7jrxt42BxFZo4iAnN4CX](https://github.com/7jrxt42BxFZo4iAnN4CX) ([#7641](https://github.com/codewhale-hq/Codewhale/issues/7641)).
 - Tightened `codewhale metrics` 16 MiB inspection cap handling: session metadata and `--since` filters now admit atomically before reading session bodies or tools, `RuntimeThreadStore` walks short-circuit immediately on cap hit, partial Fleet replay tasks are preserved and flagged, JSON and human headers report `retained_bytes`, `retention_limit_bytes`, `skipped_after_cap`, and legacy `receipt_inspection_exhausted`, and undated compaction audit rows no longer leak under `--since`. Thanks [@7jrxt42BxFZo4iAnN4CX](https://github.com/7jrxt42BxFZo4iAnN4CX) ([#7578](https://github.com/codewhale-hq/Codewhale/issues/7578)).
 - Hardened verified file reads and permission diagnostics across platforms: Windows `\\?\` verbatim drive and UNC paths now match read deny-lists and opened-handle boundaries consistently, unlinked credential files behind symlinked `$CODEWHALE_HOME` directories stay blocked, `read_file` refuses outside-workspace hardlinks and reports workspace directories as execution errors, `read_media` reads through a single verified file handle, PDF byte staging runs off the async runtime and closes its write handle before `pdftotext` reads it, `permissions.toml` warnings now flag unreachable action-family rules (`rlm`, `tasks`, `automation`, `github`, `File`, `Git`, `Run`, `Web`) and surface through Runtime API listings, and `/permissions` and Simplified Chinese docs align `never` posture and root-only hook scope. Thanks [@Android-Login-Analysis](https://github.com/Android-Login-Analysis) ([#7576](https://github.com/codewhale-hq/Codewhale/issues/7576)).
```

**File**: `crates/tui/src/commands/contract.rs` (modified, +12/-6)
```diff
@@ -473,14 +473,20 @@ impl CommandSessionLifecycleContext for SessionLifecycleAdapter<'_> {
                     return Ok(None);
                 };
                 let mut rendered = codewhale_runtime::session_tree::render_tree(journal);
-                match manager.load_journal_archive(&session_id) {
-                    Ok(archived) if !archived.is_empty() => {
+                match manager.journal_archive_summary(&session_id) {
+                    Ok(Some(summary)) if summary.unique_entries > 0 => {
+                        let size = if summary.total_bytes >= 1_048_576 {
+                            format!("{:.1} MiB", summary.total_bytes as f64 / 1_048_576.0)
+                        } else if summary.total_bytes >= 1_024 {
+                            format!("{:.1} KiB", summary.total_bytes as f64 / 1_024.0)
+                        } else {
+                            format!("{} B", summary.total_bytes)
+                        };
                         rendered.push_str(&format!(
-                            "{} older off-branch entries are archived in {}/{}.jsonl \
-                                 (not drawn); `/branch <id>` restores one.\n",
-                            archived.len(),
+                            "{} archived entries are stored in {}/ ({size}, {} segment(s), not drawn); `/branch <id>` restores one.\n",
+                            summary.unique_entries,
                             codewhale_engine::session_manager::JOURNAL_ARCHIVE_DIR,
-                            session_id,
+                            summary.segment_count,
                         ));
                     }
                     Ok(_) => {}
```

---

### Incident Patch 2: `2d30bf25` (2026-12-03)
**Commit Message**: chore: tidy repo root, consolidate security policy, and scrub personal paths

Remove six top-level clutter entries (53 -> 47 tracked root entries) by
deleting stray plugins/, duplicate .winget/, and duplicate root SECURITY.md,
moving nix/package.nix into packaging/nix/, and moving checked-in fleets/
and workflows/ into .codewhale/{fleets,workflows}/ while preserving legacy
runtime root discovery for external user repositories.

Delete dead/personal scripts and unreferenced design artifacts, consolidate
loose scripts/ohos-* into scripts/ohos/, merge docs/images/ into
docs/assets/windows/, move seven internal loose docs into docs/{design,architecture}/,
link orphaned user docs in docs/README.md, fix the broken Indonesian install
anchor and check-links exclusions, fix stale web/scripts/gt-site.mjs and
.gitignore paths (0 shadowed tracked files), consolidate security reporting
onto .github/SECURITY.md with [REDACTED_EMAIL], and scrub personal
emails and machine paths across scripts, docs, and test fixtures.

Behaviour: Repository layout drops from 53 to 47 top-level tracked entries, security policy consolidates to .github/SECURITY.md with [REDACTED_EMAIL], and personal emails/paths are

**File**: `.codewhale/fleets/stopship.toml` (renamed, +2/-1)
```diff
@@ -6,7 +6,8 @@
 #
 # Load path (when wired by workflow run --fleet):
 #   1. $CODEWHALE_HOME/fleets/stopship.toml
-#   2. <workspace>/fleets/stopship.toml  (this file)
+#   2. <workspace>/.codewhale/fleets/stopship.toml  (this file)
+#   3. <workspace>/fleets/stopship.toml  (legacy workspace root fallback)
 #
 # Values use the canonical Codewhale role vocabulary (explore, implement,
 # reviewer, test, advisor); keys are the workflow's own step names.
```

**File**: `.codewhale/workflows/operate_best_of_n.workflow.js` (renamed, +1/-1)
```diff
@@ -5,7 +5,7 @@
  * Workflow recipe, not a new mode or scheduler. Runtime-owned command gates
  * and clean-baseline scoring use the optional verified candidate host seam.
  *
- * Run: /workflow run workflows/operate_best_of_n.workflow.js
+ * Run: /workflow run .codewhale/workflows/operate_best_of_n.workflow.js
  * Args: { brief, n?, strategy?, rubric?, model?, thinking?, targetFiles?, writeRoots?, evaluator? }
  */
 export default async function (args) {
```

**File**: `.codewhale/workflows/operate_parallel_scout.workflow.js` (renamed, +1/-1)
```diff
@@ -2,7 +2,7 @@
  * Operate starter — parallel scout with partial-failure synthesis.
  *
  * Dogfood source: docs/examples/dogfood-automatic/wf_a3_partial_failure_synthesis.workflow.js
- * Run: /workflow run workflows/operate_parallel_scout.workflow.js
+ * Run: /workflow run .codewhale/workflows/operate_parallel_scout.workflow.js
  */
 export default async function () {
   phase("Parallel scouts");
```

**File**: `.codewhale/workflows/operate_read_audit.workflow.js` (renamed, +1/-1)
```diff
@@ -2,7 +2,7 @@
  * Operate starter — read-only parallel audit (scouts → synthesizer).
  *
  * Dogfood source: docs/examples/dogfood-automatic/wf_a1_read_only_audit.workflow.js
- * Run: /workflow run workflows/operate_read_audit.workflow.js
+ * Run: /workflow run .codewhale/workflows/operate_read_audit.workflow.js
  */
 export default async function (args) {
   phase("Scout");
```

**File**: `.codewhale/workflows/operate_staged_fix.workflow.js` (renamed, +1/-1)
```diff
@@ -2,7 +2,7 @@
  * Operate starter — staged bugfix (worktree implementer → verifier).
  *
  * Dogfood source: docs/examples/dogfood-automatic/wf_a2_staged_bugfix.workflow.js
- * Run: /workflow run workflows/operate_staged_fix.workflow.js
+ * Run: /workflow run .codewhale/workflows/operate_staged_fix.workflow.js
  */
 export default async function (args) {
   const target = args?.target ?? "docs/AUTOMATIC_WORKFLOWS.md";
```

**File**: `.codewhale/workflows/stopship.workflow.js` (renamed, +6/-6)
```diff
@@ -66,12 +66,12 @@ export default workflow({
           {
             "agent": {
               "id": "explore-runtime",
-              "prompt": "Verify the runtime release-orchestration owners using only the five files in scope. The host's typed run_started receipt already owns the compiled Workflow id and source path; do not re-verify the Workflow alias. `grep_files` is available directly on your surface; call it without any activation step. Use `grep_files` with `path` set to `.`, `include` set exactly to [`fleets/stopship.toml`, `crates/cli/src/lib.rs`, `crates/workflow/src/role_resolve.rs`, `crates/engine/src/tools/workflow/mod.rs`, `crates/lane/src/runtime.rs`], and `pattern` set to this high-signal alternation: `name = \"stopship\"|load_named_fleet|start_lane|resolve_workflow_agent|record_task_started|WorkflowUiEventKind::GateUpdated|WorkflowUiEventKind::RunCompleted|terminal_completed_receipt|process_exit_receipt|lane_reconciled|tmux_reconcile_folds_detached_process_exit_into_lane_status|stopship_acceptance_fixture_emits_role_gate_and_terminal_receipts`. Set `max_results` to 80 and `context_lines` to 2. Matches outside that exact include list do not count. Do not add generic field names such as `resolved_profile` or `exit_code` to the pattern. Read and search these files as needed to establish each owner before returning your verdict. Treat an exact match naming a call site, typed event constructor, reconciliation branch, or test assertion in a scoped file as source-owner evidence. Apply this decision rule literally: if you can populate all seven required SOURCE EVIDENCE entries from the search result, return APPROVE; never return BLOCK after citing all seven. Return BLOCK only when at least one named owner has no matching citation, and identify each missing owner as MISSING. The first non-empty line of your response must be exactly APPROVE or exactly BLOCK. Do not put any words before that verdict: no confirmation, summary, heading, or phrase such as `Here is the verdict`. After the verdict, include a `SOURCE EVIDENCE` section with concise `path: symbol` evidence for named Fleet loading, role-to-profile resolution, tmux Lane launch, typed task_started, gate_updated, terminal run_completed, and tmux process-exit reconciliation receipts. The terminal run_completed entry must carry both the `WorkflowUiEventKind::RunCompleted` constructor and the `terminal_completed_receipt` integration assertion. A bare verdict is invalid. Do not edit files, create branches, run shell commands, access GitHub, or infer success where source evidence is absent.",
+              "prompt": "Verify the runtime release-orchestration owners using only the five files in scope. The host's typed run_started receipt already owns the compiled Workflow id and source path; do not re-verify the Workflow alias. `grep_files` is available directly on your surface; call it without any activation step. Use `grep_files` with `path` set to `.`, `include` set exactly to [`.codewhale/fleets/stopship.toml`, `crates/cli/src/lib.rs`, `crates/workflow/src/role_resolve.rs`, `crates/engine/src/tools/workflow/mod.rs`, `crates/lane/src/runtime.rs`], and `pattern` set to this high-signal alternation: `name = \"stopship\"|load_named_fleet|start_lane|resolve_workflow_agent|record_task_started|WorkflowUiEventKind::GateUpdated|WorkflowUiEventKind::RunCompleted|terminal_completed_receipt|process_exit_receipt|lane_reconciled|tmux_reconcile_folds_detached_process_exit_into_lane_status|stopship_acceptance_fixture_emits_role_gate_and_terminal_receipts`. Set `max_results` to 80 and `context_lines` to 2. Matches outside that exact include list do not count. Do not add generic field names such as `resolved_profile` or `exit_code` to the pattern. Read and search these files as needed to establish each owner before returning your verdict. Treat an exact match naming a call site, typed event constructor, reconciliation branch, or test assertion in a scoped file as source-owner evidence. Apply this decision rule literally: if you can populate all seven required SOURCE EVIDENCE entries from the search result, return APPROVE; never return BLOCK after citing all seven. Return BLOCK only when at least one named owner has no matching citation, and identify each missing owner as MISSING. The first non-empty line of your response must be exactly APPROVE or exactly BLOCK. Do not put any words before that verdict: no confirmation, summary, heading, or phrase such as `Here is the verdict`. After the verdict, include a `SOURCE EVIDENCE` section with concise `path: symbol` evidence for named Fleet loading, role-to-profile resolution, tmux Lane launch, typed task_started, gate_updated, terminal run_completed, and tmux process-exit reconciliation receipts. The terminal run_completed entry must carry both the `WorkflowUiEventKind::RunCompleted` constructor and the `terminal_completed_receipt` integration assertion. A bare verdict is invalid. Do not edit files, create branches, r
```

**File**: `.gitattributes` (modified, +1/-1)
```diff
@@ -47,7 +47,7 @@ crates/tui/tests/fixtures/conformance/** text eol=lf
 crates/*/assets/**/*.json text eol=lf
 crates/*/assets/**/*.md text eol=lf
 crates/*/locales/*.json text eol=lf
-workflows/*.js text eol=lf
+.codewhale/workflows/*.js text eol=lf
 # Executable documentation: the Fleet tutorial's JSON fence is parsed by the
 # task-spec contract test, so its bytes must agree on Windows and Unix.
 docs/FLEET_WORKFLOW_TUTORIAL.md text eol=lf
```

**File**: `.github/AUTHOR_MAP` (modified, +1/-1)
```diff
@@ -12,7 +12,7 @@
 # machine email seen in older history.
 
 hmbown = Hmbown <101357273+Hmbown@users.noreply.github.com>
-hmbown@gmail.com = Hmbown <101357273+Hmbown@users.noreply.github.com>
+hunter@shannonlabs.dev = Hmbown <101357273+Hmbown@users.noreply.github.com>
 fleitz = Fred Leitz <345780+fleitz@users.noreply.github.com>
 fred.leitz@gmail.com = Fred Leitz <345780+fleitz@users.noreply.github.com>
 fleitzo@gmail.com = Fred Leitz <345780+fleitz@users.noreply.github.com>
```

---

### Incident Patch 3: `d685eb78` (2026-12-03)
**Commit Message**: chore: retire npm/deepseek-tui, organize scripts subdirs, and wire 3 CI tests

Retire the deprecated private npm/deepseek-tui/ compatibility package
(4 files) and remove its workspace/lockfile entries while keeping the
defensive check-versions.sh guard intact.

Move 17 loose zero-trap scripts out of scripts/ root (87 -> 70 loose files):
- scripts/ci/: ci-apt-install.sh, prepare-linux-test-sandbox.sh,
  prepare-ubuntu-build-headroom.sh, ratchet-gate.sh,
  compiled-host-native-receipt.py, compiled-host-native-receipt.test.js
- scripts/e2e/: concentrate-selftest.sh, concentrate-stub.py,
  external-agent-e2e.sh, mobile-smoke.sh, verified-candidate-native-e2e.py,
  review-eval.mjs
- scripts/release/: contributor-wall.py
- scripts/dsh-plugin-acceptance/: convert-plugin.py, test_convert_plugin.py
- scripts/catalog/: catalog_models_dev.py, catalog_models_dev_test.py

Update every internal repo-root path, workflow caller, test, README + 18
README translations, and re-rendered models_dev.bundled.json metadata line.
Wire 3 previously unwired test suites into ci.yml (compiled-host-native-receipt.test.js,
test_ci_migration_wiring.py, test_check_command_session_proof.py) and fix
the stale -p cod

**File**: `.github/scripts/release-workflows.test.js` (modified, +2/-2)
```diff
@@ -102,7 +102,7 @@ for (const name of ["Run tests", "Run native containment tests", "Run doctests"]
 }
 assert.match(ciSuite, /RUST_MIN_STACK: '16777216'/);
 
-const receiptScript = read("scripts/compiled-host-native-receipt.py");
+const receiptScript = read("scripts/ci/compiled-host-native-receipt.py");
 const receiptNames = [
   receiptScript.match(/^COMPILED = "([^"]+)"$/m)[1],
   receiptScript.match(/^MEMORY = "([^"]+)"$/m)[1],
@@ -112,7 +112,7 @@ const nativeFilter = ciSuite.match(/NATIVE_FILTER: >-\n([\s\S]*?)\n    steps:/)[
 assert.deepEqual(
   [...nativeFilter.matchAll(/test\(=([^)]+)\)/g)].map((m) => m[1]).sort(),
   receiptNames.sort(),
-  "NATIVE_FILTER must list exactly the tests scripts/compiled-host-native-receipt.py requires",
+  "NATIVE_FILTER must list exactly the tests scripts/ci/compiled-host-native-receipt.py requires",
 );
 
 const suiteCallers = {};
```

**File**: `.github/workflows/catalog-refresh.yml` (modified, +8/-8)
```diff
@@ -47,7 +47,7 @@ jobs:
       - name: Decide whether the pin is due
         id: pin
         run: |
-          if python3 scripts/catalog_models_dev.py seed age --max-days 7; then
+          if python3 scripts/catalog/catalog_models_dev.py seed age --max-days 7; then
             echo "due=false" >> "$GITHUB_OUTPUT"
           else
             echo "due=true" >> "$GITHUB_OUTPUT"
@@ -56,9 +56,9 @@ jobs:
         env:
           CODEWHALE_MODELS_DEV_PATH: ${{ runner.temp }}/models-dev-catalog.json
         run: |
-          python3 scripts/catalog_models_dev.py seed discover --write --snapshot "$CODEWHALE_MODELS_DEV_PATH" | tee "$RUNNER_TEMP/discover.txt"
-          python3 scripts/catalog_models_dev.py seed lock > "$RUNNER_TEMP/lock-report.txt"
-          python3 scripts/catalog_models_dev.py seed render
+          python3 scripts/catalog/catalog_models_dev.py seed discover --write --snapshot "$CODEWHALE_MODELS_DEV_PATH" | tee "$RUNNER_TEMP/discover.txt"
+          python3 scripts/catalog/catalog_models_dev.py seed lock > "$RUNNER_TEMP/lock-report.txt"
+          python3 scripts/catalog/catalog_models_dev.py seed render
           (cd web && node scripts/derive-facts.mjs)
       - name: Decide whether anything material changed
         id: change
@@ -80,9 +80,9 @@ jobs:
         run: |
           status=0
           {
-            python3 scripts/catalog_models_dev.py seed render --check || status=1
-            python3 scripts/catalog_models_dev.py seed age --max-days 30 || status=1
-            python3 -m unittest scripts/catalog_models_dev_test.py || status=1
+            python3 scripts/catalog/catalog_models_dev.py seed render --check || status=1
+            python3 scripts/catalog/catalog_models_dev.py seed age --max-days 30 || status=1
+            python3 -m unittest scripts/catalog/catalog_models_dev_test.py || status=1
             (cd web && node scripts/check-facts.mjs) || status=1
           } > "$RUNNER_TEMP/checks.txt" 2>&1
           if [ "$status" -eq 0 ]; then echo "ok=true" >> "$GITHUB_OUTPUT"; else echo "ok=false" >> "$GITHUB_OUTPUT"; fi
@@ -123,7 +123,7 @@ jobs:
             cat "$RUNNER_TEMP/discover.txt"
             echo '```'
             echo
-            echo "Checks run in the job: \`seed render --check\`, \`seed age --max-days 30\`, \`scripts/catalog_models_dev_test.py\`, \`web/scripts/check-facts.mjs\`: $([ "$CHECKS_OK" = true ] && echo passed || echo FAILED, see the job log; this PR is a draft)."
+            echo "Checks run in the job: \`seed render --check\`, \`seed age --max-days 30\`, \`scripts/catalog/catalog_models_dev_test.py\`, \`web/scripts/check-facts.mjs\`: $([ "$CHECKS_OK" = true ] && echo passed || echo FAILED, see the job log; this PR is a draft)."
             echo
             echo "To stop proposing a model, add its id to \`[discover].skip\` in \`scripts/catalog/models_dev_seed.toml\`."
           } > "$RUNNER_TEMP/pr-body.md"
```

**File**: `.github/workflows/ci-test-suite.yml` (modified, +7/-7)
```diff
@@ -138,14 +138,14 @@ jobs:
       - name: Install Linux system dependencies
         if: inputs.os == 'ubuntu-latest'
         run: |
-          bash scripts/ci-apt-install.sh libdbus-1-dev pkg-config bubblewrap apparmor-profiles
-          sh scripts/prepare-linux-test-sandbox.sh
+          bash scripts/ci/ci-apt-install.sh libdbus-1-dev pkg-config bubblewrap apparmor-profiles
+          sh scripts/ci/prepare-linux-test-sandbox.sh
       - name: Ubuntu build headroom
         # Reuse the same fixed hosted-runner provisioning as Safety and Lint.
         # Exit 143 is a shutdown observation, not proof of OOM or timeout.
         if: inputs.os == 'ubuntu-latest'
         shell: bash
-        run: bash scripts/prepare-ubuntu-build-headroom.sh
+        run: bash scripts/ci/prepare-ubuntu-build-headroom.sh
       - uses: Swatinem/rust-cache@v2
         if: runner.environment != 'self-hosted'
         with:
@@ -282,7 +282,7 @@ jobs:
       # on the shared-process step above and in scripts/dev-cargo.sh.
       RUST_MIN_STACK: '16777216'
       # The exact-image Native containment tests (and, on Windows, the LPAC
-      # owner and profile tests) that scripts/compiled-host-native-receipt.py
+      # owner and profile tests) that scripts/ci/compiled-host-native-receipt.py
       # requires in ONE JUnit report. Shard 1 runs them in their own nextest
       # invocation and every shard excludes them from its partition, so each
       # still runs exactly once. release-workflows.test.js keeps this list equal
@@ -323,8 +323,8 @@ jobs:
       - name: Install Linux system dependencies
         if: inputs.os == 'ubuntu-latest'
         run: |
-          bash scripts/ci-apt-install.sh libdbus-1-dev pkg-config bubblewrap apparmor-profiles
-          sh scripts/prepare-linux-test-sandbox.sh
+          bash scripts/ci/ci-apt-install.sh libdbus-1-dev pkg-config bubblewrap apparmor-profiles
+          sh scripts/ci/prepare-linux-test-sandbox.sh
       - uses: taiki-e/install-action@b6620ca104fb7b50dafa1109be9622abc1fdd381
         with:
           tool: cargo-nextest@0.9.151
@@ -438,7 +438,7 @@ jobs:
           test "$(git rev-parse HEAD)" = "$GITHUB_SHA"
           git diff --exit-code
           git diff --cached --exit-code
-          python3 scripts/compiled-host-native-receipt.py \
+          python3 scripts/ci/compiled-host-native-receipt.py \
             --junit "$RUNNER_TEMP/native-junit.xml" \
             --compiled-image "$CODEWHALE_COMPILED_HOST_TEST_BINARY" \
             --bundle crates/engine/extension-host/dist/codewhale-extension-host.mjs \
```

**File**: `.github/workflows/ci.yml` (modified, +30/-27)
```diff
@@ -218,6 +218,9 @@ jobs:
           node --test .github/scripts/d8-executable.test.js
           node --test scripts/release/assemble-release-assets.test.js
           node --test scripts/release/ensure-release-assets-absent.test.js
+          python3 -B scripts/test_ci_migration_wiring.py
+          python3 -B -m unittest scripts/test_check_command_session_proof.py
+          node --test scripts/ci/compiled-host-native-receipt.test.js
           node --test scripts/release/verify-release-inventory.test.js
       - name: Run runtime web client tests
         # crates/app-server/tests/runtime_web_client.test.mjs exercises the embedded
@@ -243,7 +246,7 @@ jobs:
       - name: Check offline plugin conversion
         # Pinned upstream YAML is data only; only our synthetic Node fixtures run.
         # Always on: scripts and fixture changes must not depend on Rust CI filters.
-        run: python3 -B scripts/test_convert_plugin.py -v
+        run: python3 -B scripts/dsh-plugin-acceptance/test_convert_plugin.py -v
 
   integrations:
     name: Integrations
@@ -406,11 +409,11 @@ jobs:
           echo "SCCACHE_IDLE_TIMEOUT=0" >> "${GITHUB_ENV}"
       - name: Install Linux system dependencies
         run: |
-          bash scripts/ci-apt-install.sh libdbus-1-dev pkg-config bubblewrap apparmor-profiles
-          sh scripts/prepare-linux-test-sandbox.sh
+          bash scripts/ci/ci-apt-install.sh libdbus-1-dev pkg-config bubblewrap apparmor-profiles
+          sh scripts/ci/prepare-linux-test-sandbox.sh
       - name: Ubuntu build headroom
         shell: bash
-        run: bash scripts/prepare-ubuntu-build-headroom.sh
+        run: bash scripts/ci/prepare-ubuntu-build-headroom.sh
       - uses: Swatinem/rust-cache@v2
         with:
           cache-bin: false
@@ -473,10 +476,10 @@ jobs:
           echo "SCCACHE_IDLE_TIMEOUT=0" >> "${GITHUB_ENV}"
       - name: Install Linux system dependencies
         run: |
-          bash scripts/ci-apt-install.sh libdbus-1-dev pkg-config
+          bash scripts/ci/ci-apt-install.sh libdbus-1-dev pkg-config
       - name: Ubuntu build headroom
         shell: bash
-        run: bash scripts/prepare-ubuntu-build-headroom.sh
+        run: bash scripts/ci/prepare-ubuntu-build-headroom.sh
       - uses: Swatinem/rust-cache@v2
         with:
           cache-bin: false
@@ -528,9 +531,9 @@ jobs:
         # check fails a pin that has silently rotted: render --check only proves
         # the asset matches the lock, never that the lock is recent.
         run: |
-          python3 scripts/catalog_models_dev.py seed render --check
-          python3 scripts/catalog_models_dev.py seed age --max-days 30
-          python3 -m unittest scripts/catalog_models_dev_test.py
+          python3 scripts/catalog/catalog_models_dev.py seed render --check
+          python3 scripts/catalog/catalog_models_dev.py seed age --max-days 30
+          python3 -m unittest scripts/catalog/catalog_models_dev_test.py
       - name: Check command-contract prototype boundary
         run: |
           python3 scripts/test_check_command_crate_boundaries.py
@@ -559,24 +562,24 @@ jobs:
           python3 scripts/test_check_blocking_calls_budget.py
       # The four budget ratchets below (dead-code, blocking-calls,
       # runtime-contract, persistence-backlog) assert whole-repo properties.
-      # scripts/ratchet-gate.sh blocks on a failure and prints the `--update`
+      # scripts/ci/ratchet-gate.sh blocks on a failure and prints the `--update`
       # receipt command that lands the fix.
       - name: Check dead-code budget
         run: >-
-          bash scripts/ratchet-gate.sh --name dead-code
+          bash scripts/ci/ratchet-gate.sh --name dead-code
           --update "python3 scripts/check-dead-code-budget.py --update"
           -- python3 scripts/check-dead-code-budget.py
       # Ratchet for blocking calls that could park Tokio workers: any new
       # thread::sleep/std::fs site outside spawn_blocking, dedicated-thread,
       # or test scopes must be isolated or budgeted (#6149).
       - name: Check blocking-calls budget
         run: >-
-          bash scripts/ratchet-gate.sh --name blocking-calls
+          bash scripts/ci/ratchet-gate.sh --name blocking-calls
           --update "python3 scripts/check-blocking-calls-budget.py --update"
           -- python3 scripts/check-blocking-calls-budget.py
       - name: Check swallowed-errors budget
         run: >-
-          bash scripts/ratchet-gate.sh --name swallowed-errors
+          bash scripts/ci/ratchet-gate.sh --name swallowed-errors
           --update "python3 scripts/check-swallowed-errors-budget.py --update"
           -- python3 scripts/check-swallowed-errors-budget.py
       - name: Test runtime-contract measurement harness
@@ -597,7 +600,7 @@ jobs:
       # the measurement script runs only locked, ignored Rust metric tests.
       - name: Check runtime-contract budget
         run: >-
-          bash scripts/ratchet-gate.sh --name r
```

**File**: `.github/workflows/release-parity.yml` (modified, +2/-2)
```diff
@@ -59,7 +59,7 @@ jobs:
             sleep 15
           done
           sudo apt-get install -y libdbus-1-dev pkg-config bubblewrap apparmor-profiles
-          sh scripts/prepare-linux-test-sandbox.sh
+          sh scripts/ci/prepare-linux-test-sandbox.sh
       # Restore after the trusted lockfile is on disk. Key is OS + arch +
       # explicit stable toolchain + rust-cache's Cargo.lock / rust-toolchain
       # hash. Never interpolate github.event, github.ref, github.sha, or inputs.
@@ -90,7 +90,7 @@ jobs:
         # Same fixed ephemeral-runner provisioning as CI Safety, Lint, and Test.
         # Resource headroom is preventive; a shutdown alone does not prove OOM.
         shell: bash
-        run: bash scripts/prepare-ubuntu-build-headroom.sh
+        run: bash scripts/ci/prepare-ubuntu-build-headroom.sh
       - name: Build canonical executable for acceptance tests
         run: cargo build -p codewhale-cli --bin codewhale --all-features --locked
       - name: Workspace tests
```

**File**: `.github/workflows/release.yml` (modified, +1/-1)
```diff
@@ -566,7 +566,7 @@ jobs:
           sudo apt-get install -y libdbus-1-dev pkg-config
       - name: Ubuntu build headroom
         shell: bash
-        run: bash scripts/prepare-ubuntu-build-headroom.sh
+        run: bash scripts/ci/prepare-ubuntu-build-headroom.sh
       - name: Require the clean release tag checkout before crates.io publish
         env:
           VERSION: ${{ needs.resolve.outputs.version }}
```

**File**: `.github/workflows/toolchain-drift.yml` (modified, +2/-2)
```diff
@@ -29,10 +29,10 @@ jobs:
           toolchain: stable
           components: clippy
       - name: Install Linux system dependencies
-        run: bash scripts/ci-apt-install.sh libdbus-1-dev pkg-config
+        run: bash scripts/ci/ci-apt-install.sh libdbus-1-dev pkg-config
       - name: Ubuntu build headroom
         shell: bash
-        run: bash scripts/prepare-ubuntu-build-headroom.sh
+        run: bash scripts/ci/prepare-ubuntu-build-headroom.sh
       - name: Toolchain versions
         run: rustc +stable --version && cargo +stable --version
       - name: cargo +stable clippy
```

**File**: `.github/workflows/triage.yml` (modified, +1/-1)
```diff
@@ -45,7 +45,7 @@ jobs:
                 [/^(crates\/(app-server|app-server-protocol)|npm\/runtime-sdk)\//, 'area:runtime-api'],
                 [/^crates\/models\//, 'area:providers'],
                 [/^(crates\/localization|docs\/zh_hans)\//, 'area:localization'],
-                [/^(npm\/(codewhale|deepseek-tui)|scripts\/release)\//, 'area:install'],
+                [/^(npm\/codewhale|scripts\/release)\//, 'area:install'],
                 [/^(\.github|scripts\/ci)\//, 'area:ci'],
                 [/^apps\/desktop\//, 'area:desktop'],
                 [/^(apps\/web|web)\//, 'area:web'],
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

## X. engine,tui): bound usage replay fingerprints and add lossless journal archive re

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in codewhale-hq/Codewhale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `17130de2`: engine,tui): bound usage replay fingerprints and add lossless journal archive retention (Refs #6842). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Bounded usage replay fingerprints (`OrderedFingerprintSet`, 4,096 unpinned cap across `SessionCostSnapshot`, `cost_status`, and the TUI) while pinning live `.late-usage/` records, `accounted_usage_sources`, and synthetic gap sentinels (failing closed when a ledger is unreadable) so saved sessions cannot grow without bound or double-count spend on reload. Journal archives (`.journal-archive/`) now stream line-by-line with a 16 MiB per-line safety bound, rotate and deduplicate losslessly into owner-only `.jsonl.xz` segments at 4 MiB without deleting history, report read-only usage and orphans in `codewhale doctor` (`--full` and `--json`), and add `codewhale sessions archive [list|compact|prune]` (dry-run by default, `--apply` gated by live-session locks) ([#6842](https://github.com/codewhale-hq/Codewhale/issues/6842)).
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `17130de2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
