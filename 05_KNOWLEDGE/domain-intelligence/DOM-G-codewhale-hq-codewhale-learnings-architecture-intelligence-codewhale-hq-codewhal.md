# Domain G — Architecture Intelligence: Architecture Intelligence: codewhale-hq-codewhale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T14:41:06.246Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-codewhale-hq-codewhale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T14:41:06.246Z`  
> **Learning ID**: `LEARN-EVO-codewhale-hq-codewhale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from codewhale-hq-codewhale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/codewhale-hq-codewhale-learnings.md`  
> **Source**: github ([https://github.com/codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale))  
> **Source Version**: `de468159`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T14:40:52.321Z  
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
> **Harvest Timestamp**: 2026-12-12T14:40:52.310Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `codewhale-hq/Codewhale`
- **Description**: Open-source Rust coding agent for terminal, web, and desktop. Any model, multi-agent fleets, MCP & plugins, OS sandboxing, and session receipts.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 41243 stars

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
- **Issue #7755** (2026-12-10): **bug(tui): resumed sessions drop saved tool cards except plan and data**
  *Symptoms*: ## Summary  Resuming a tool-heavy session drops most saved tool cards. The replay projection rebuilds only `update_plan` and `show_data`, so read, shell, write/edit/patch, review, MCP, image and search work disappears from the resumed transcript.  ## Evidence  - `crates/tui/src/tui/history.rs:955-989` handles only those two tool families. - PR #7745 restores the other tool cards, marks unpaired calls stopped, preserves saved failures, and restores workspace-relative labels and locale. - The PR reports 139 focused history tests passing, but no live `/resume` PTY acceptance has run.  ## Acceptance  - Merge #7745 after review. - Resume a saved 0.10.5 session containing every supported tool family. - Verify completed, failed and interrupted/unpaired calls render honestly and keep their output readable. - Verify path labels and locale remain stable after resume. 

- **Issue #7752** (2026-12-10): **bug(tui): pending Work projections are reported as session save failures**
  *Symptoms*: ## Summary  A pending Work/to-do projection can surface as `Session <id> could not be saved (a newer Work update remains pending). Recent work may not be saved.` even though the session persistence write succeeds.  Observed in 0.10.5 session `0ab39e59`: the main session had 436 messages and the newer checkpoint had 440 messages, with a later timestamp. Both documents parsed and retained their Work graph.  ## Cause  `publish_saved_work_projection` and `publish_saved_work_state` return `a newer Work update remains pending` when the active Work graph no longer matches the saved projection (`crates/tui/src/tui/ui/session_state.rs:108-127`, `crates/tui/src/tui/app.rs:7900-7913`). The stale-projection rejection is correct, but `persist_with_pending_work_boundary` propagates it through the session-save failure surface, which reports a generic persistence alarm.  ## Expected  - A stale Work projection remains pending and never rewinds newer Work state. - The UI distinguishes `session saved; Work views pending` from `session save failed`. - The generic SessionSaveFailed alarm is reserved for actual snapshot/build/actor failures. - A later successful save or matching Work publication retires the warning.  ## Acceptance  - Regression test: queue a stale session projection while a newer Work update is pending; assert no save-failure toast/standing alarm is emitted and the pending Work update survives. - Regression test: a real persistence actor failure still emits SessionSaveFailed and r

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

### Incident Patch 1: `2d313b04` (2026-12-12)
**Commit Message**: Keep archive validation off async workers and document five contributor fixes

Behaviour: validate session export destinations before creating directories and strictly after creation, run the CLI export on a blocking worker, compare the entire native npm version, respect URL boundaries and give actionable patch and working-directory advice.

Preserve the original commits and regression coverage from #7763, #7775, #7778, #7780 and #7785. Both path checks share a canonicalization site to keep the blocking budget unchanged. The first pass ran 887 config tests, 12 npm smoke tests and 16 archive tests. Recheck the consolidated helper and shell suite on the exact candidate.

**File**: `CHANGELOG.md` (modified, +5/-0)
```diff
@@ -15,6 +15,11 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 
 ### Fixed
 
+- Provider URL checks now distinguish the host from query and fragment text and handle ambiguous host separators conservatively. Thanks [@asto18089](https://github.com/asto18089) ([#7775](https://github.com/codewhale-hq/Codewhale/pull/7775)).
+- Session exports reject nested destinations inside the session store before creating folders there. Thanks [@asto18089](https://github.com/asto18089) ([#7785](https://github.com/codewhale-hq/Codewhale/pull/7785)).
+- Patch and read-only shell errors now point to the current file tools. Thanks [@asto18089](https://github.com/asto18089) ([#7778](https://github.com/codewhale-hq/Codewhale/pull/7778)).
+- Shell errors now give separate recovery steps for a missing session workspace and an invalid working directory. Thanks [@asto18089](https://github.com/asto18089) ([#7780](https://github.com/codewhale-hq/Codewhale/pull/7780)).
+- The npm release check now rejects launchers reporting a different patch, prerelease or build version. Thanks [@laozidabo](https://github.com/laozidabo) ([#7763](https://github.com/codewhale-hq/Codewhale/pull/7763)).
 - Stop skips local Whale voice loading after cancellation and preserves accepted inputs for hosted turns.
 - Regex tool search skips serializing schemas for name matches and avoids tokenizing the catalog.
 - Instruction-loss notices identify project files by their path relative to the checkout, so files with the same name can be distinguished.
```

**File**: `crates/engine/src/session_export.rs` (modified, +22/-23)
```diff
@@ -165,22 +165,12 @@ pub fn write_session_archive(
         .filter(|parent| !parent.as_os_str().is_empty())
         .map_or_else(|| PathBuf::from("."), Path::to_path_buf);
     let sessions_dir = sessions_dir.map(Path::canonicalize).transpose()?;
-    if let Some(root) = &sessions_dir
-        && existing_ancestor_of(&parent)?.starts_with(root)
-    {
-        return Err(io::Error::new(
-            io::ErrorKind::InvalidInput,
-            "export output must be outside the session store",
-        ));
+    if let Some(root) = &sessions_dir {
+        check_archive_parent(&parent, root, true)?;
     }
     fs::create_dir_all(&parent)?;
-    if let Some(root) = &sessions_dir
-        && parent.canonicalize()?.starts_with(root)
-    {
-        return Err(io::Error::new(
-            io::ErrorKind::InvalidInput,
-            "export output must be outside the session store",
-        ));
+    if let Some(root) = &sessions_dir {
+        check_archive_parent(&parent, root, false)?;
     }
     let artifact_files = match (options.include_artifacts, sessions_dir.as_deref()) {
         (true, Some(root)) => match session_artifacts_dir(root, &session.metadata.id)? {
@@ -273,19 +263,28 @@ pub fn write_session_archive(
     Ok(summary)
 }
 
-fn existing_ancestor_of(path: &Path) -> io::Result<PathBuf> {
-    let mut candidate = path.to_path_buf();
-    loop {
+fn check_archive_parent(parent: &Path, root: &Path, allow_missing: bool) -> io::Result<()> {
+    let mut ancestors = parent.ancestors();
+    let resolved = loop {
+        let candidate = ancestors.next().ok_or(io::ErrorKind::NotFound)?;
+        let candidate = if candidate.as_os_str().is_empty() {
+            Path::new(".")
+        } else {
+            candidate
+        };
         match candidate.canonicalize() {
-            Ok(resolved) => return Ok(resolved),
-            Err(error) if error.kind() == io::ErrorKind::NotFound => {
-                if !candidate.pop() {
-                    return Path::new(".").canonicalize().map_err(|_| error);
-                }
-            }
+            Ok(path) => break path,
+            Err(error) if allow_missing && error.kind() == io::ErrorKind::NotFound => continue,
             Err(error) => return Err(error),
         }
+    };
+    if resolved.starts_with(root) {
+        return Err(io::Error::new(
+            io::ErrorKind::InvalidInput,
+            "export output must be outside the session store",
+        ));
     }
+    Ok(())
 }
 
 /// Directory holding this session's artifacts, when it exists. `session_id`
```

**File**: `crates/tui/CHANGELOG.md` (modified, +5/-0)
```diff
@@ -15,6 +15,11 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 
 ### Fixed
 
+- Provider URL checks now distinguish the host from query and fragment text and handle ambiguous host separators conservatively. Thanks [@asto18089](https://github.com/asto18089) ([#7775](https://github.com/codewhale-hq/Codewhale/pull/7775)).
+- Session exports reject nested destinations inside the session store before creating folders there. Thanks [@asto18089](https://github.com/asto18089) ([#7785](https://github.com/codewhale-hq/Codewhale/pull/7785)).
+- Patch and read-only shell errors now point to the current file tools. Thanks [@asto18089](https://github.com/asto18089) ([#7778](https://github.com/codewhale-hq/Codewhale/pull/7778)).
+- Shell errors now give separate recovery steps for a missing session workspace and an invalid working directory. Thanks [@asto18089](https://github.com/asto18089) ([#7780](https://github.com/codewhale-hq/Codewhale/pull/7780)).
+- The npm release check now rejects launchers reporting a different patch, prerelease or build version. Thanks [@laozidabo](https://github.com/laozidabo) ([#7763](https://github.com/codewhale-hq/Codewhale/pull/7763)).
 - Stop skips local Whale voice loading after cancellation and preserves accepted inputs for hosted turns.
 - Regex tool search skips serializing schemas for name matches and avoids tokenizing the catalog.
 - Instruction-loss notices identify project files by their path relative to the checkout, so files with the same name can be distinguished.
```

**File**: `crates/tui/src/lib.rs` (modified, +4/-2)
```diff
@@ -3138,9 +3138,11 @@ async fn run_async_main_dispatch(
                     skip_artifacts,
                     compression,
                     force,
-                }) => {
+                }) => tokio::task::spawn_blocking(move || {
                     run_sessions_export(&id, output.as_deref(), skip_artifacts, compression, force)
-                }
+                })
+                .await
+                .context("Session export failed to finish")?,
                 Some(SessionsCommand::Migrate {
                     old_path,
                     new_path,
```

**File**: `docs/SUBAGENTS.md` (modified, +4/-0)
```diff
@@ -335,6 +335,10 @@ shell grant all judge `bash` calls by the same read-only grammar:
 - with a network grant, `gh` issue/pr/release/repo/run/workflow view or list
   reads.
 
+When the shell refuses a probe, use `read` or `grep_files` if the agent
+has access to them. If the probe is essential, report the blocked command
+and the findings so far to the parent.
+
 `npm view` is refused even with a network grant: npm configuration can select
 executable helpers, so package metadata reads are outside this bounded grammar.
 
```

**File**: `docs/TOOL_SURFACE.md` (modified, +6/-0)
```diff
@@ -90,6 +90,12 @@ of that line and continues at the following line. Increase `max_bytes`
 within the operator's cap to see more of the same line. The existing
 2,000-character limit still applies to each line.
 
+If `apply_patch` cannot locate a hunk or finds several matches, use `read`
+to inspect the reported lines and regenerate the patch with unique context.
+For a shell working directory error, check the path in the message. Correct
+an explicitly requested directory directly. If the saved session workspace
+is gone, restore it or switch with `/workspace <path>`.
+
 Tools keep their names across modes. Plan omits shell tools such as `bash` from
 model requests, tool search and `execute_tools` discovery, and refuses shell calls and file mutations.
 Work routes those calls through approval, sandbox, trusted-path,
```

**File**: `docs/features.toml` (modified, +3/-3)
```diff
@@ -89,7 +89,7 @@ owner = "crates/account-cli/src/computer.rs"
 [[feature]]
 id = "shell-tool"
 name = "Shell tool"
-summary = "Runs shell commands through approval and sandbox controls and records explicitly launched skill companions."
+summary = "Runs shell commands with approval and sandbox controls, records explicitly launched skill companions, and distinguishes a missing workspace from an invalid working directory."
 status = "stable"
 surfaces = { tui = "stable" }
 since = "0.1.0"
@@ -109,7 +109,7 @@ owner = "crates/engine/src/core/engine/tool_catalog.rs"
 [[feature]]
 id = "subagents"
 name = "Sub-agents"
-summary = "Delegates bounded work to background child agents with their own budgets."
+summary = "Delegates bounded work to child agents with their own budgets and suggests file tools when a read-only shell refuses a command."
 status = "stable"
 surfaces = { tui = "stable", api = "stable" }
 since = "0.1.0"
@@ -141,7 +141,7 @@ owner = "crates/engine/src/tools/web/consent.rs"
 [[feature]]
 id = "apply-patch"
 name = "apply_patch"
-summary = "Edits files with structured patches the user can review and undo."
+summary = "Edits files with reviewable, reversible patches and suggests reading the file again when patch context is missing or ambiguous."
 status = "stable"
 surfaces = { tui = "stable" }
 since = "0.1.0"
```

**File**: `web/data/features.generated.json` (modified, +4/-4)
```diff
@@ -2,7 +2,7 @@
   "format": "codewhale.features.v1",
   "source": {
     "path": "docs/features.toml",
-    "sha256": "3171ea29694825fbfe70e47c21bb4a430df27aad2130be8ba8fec076b3bab865"
+    "sha256": "09d890fad18a30da9875180678da427e23a4009fdb8fab47ef8f485d90581819"
   },
   "features": [
     {
@@ -73,7 +73,7 @@
     {
       "id": "shell-tool",
       "name": "Shell tool",
-      "summary": "Runs shell commands through approval and sandbox controls and records explicitly launched skill companions.",
+      "summary": "Runs shell commands with approval and sandbox controls, records explicitly launched skill companions, and distinguishes a missing workspace from an invalid working directory.",
       "status": "stable",
       "surfaces": {
         "tui": "stable"
@@ -99,7 +99,7 @@
     {
       "id": "subagents",
       "name": "Sub-agents",
-      "summary": "Delegates bounded work to background child agents with their own budgets.",
+      "summary": "Delegates bounded work to child agents with their own budgets and suggests file tools when a read-only shell refuses a command.",
       "status": "stable",
       "surfaces": {
         "tui": "stable",
@@ -140,7 +140,7 @@
     {
       "id": "apply-patch",
       "name": "apply_patch",
-      "summary": "Edits files with structured patches the user can review and undo.",
+      "summary": "Edits files with reviewable, reversible patches and suggests reading the file again when patch context is missing or ambiguous.",
       "status": "stable",
       "surfaces": {
         "tui": "stable"
```

---

### Incident Patch 2: `764813cd` (2026-12-11)
**Commit Message**: fix(config): drop the nonexistent api.deepseeki.com compat host

`api.deepseeki.com` has no DNS record of any kind: as of 2026-12-12,
A, AAAA, CNAME, MX, TXT and SRV all return NXDOMAIN from the domain's
own authoritative nameservers (ns05/ns06.domaincontrol.com), and a
random label under the zone is also NXDOMAIN, so the absence is not a
wildcard. The apex `deepseeki.com` is registered to an unrelated third
party per the whois in #5564. The name is a documented typo of
`api.deepseek.com` that was never an official endpoint, so no
configuration could have reached it over public DNS.

The host nonetheless sat in the shipped configuration from two merged
sources: the Responses dialect asset host entries came from PR #7261,
and the legacy-root guess that minted the `deepseek-cn` provider id
from it came from PR #6394; #5564 is the docs-only issue that removed
the "China fallback" claim and documented the DNS evidence and the
fail-open key-leak risk. Every remaining surface that names it is dead
weight: the Responses dialect registry (`responses_dialects.json`, the
single committed owner from which the built-in binding is generated),
the legacy-root provider guess, the Chat reasoning-d

**File**: `crates/config/assets/responses_dialects.json` (modified, +1/-4)
```diff
@@ -198,10 +198,7 @@
         "urls": [
           "https://api.deepseek.com",
           "https://api.deepseek.com/v1",
-          "https://api.deepseek.com/beta",
-          "https://api.deepseeki.com",
-          "https://api.deepseeki.com/v1",
-          "https://api.deepseeki.com/beta"
+          "https://api.deepseek.com/beta"
         ]
       },
       "profile": "deepseek_stateless_plain_reasoning"
```

**File**: `crates/config/src/legacy_root.rs` (modified, +0/-2)
```diff
@@ -502,8 +502,6 @@ fn plan_scope(scope: &Scope<'_>, mode: Mode, ops: &mut Vec<PlannedOp>) {
         let lower = url.to_ascii_lowercase();
         let guess = if lower.contains("integrate.api.nvidia.com") {
             Some("nvidia-nim")
-        } else if lower.contains("api.deepseeki.com") {
-            Some("deepseek-cn")
         } else {
             None
         };
```

**File**: `crates/config/src/legacy_root/tests.rs` (modified, +1/-1)
```diff
@@ -181,7 +181,7 @@ fn provider_guesses_are_written_only_when_no_layer_sets_provider() {
     )));
 
     let (root, _) = canonical("base_url = \"https://api.deepseeki.com/v1\"\n");
-    assert_eq!(at(&root, &["provider"]), Some("deepseek-cn"));
+    assert_eq!(at(&root, &["provider"]), None);
     assert_eq!(
         at(&root, &["providers", "deepseek", "base_url"]),
         Some("https://api.deepseeki.com/v1")
```

**File**: `crates/config/src/responses_dialect.rs` (modified, +34/-3)
```diff
@@ -490,9 +490,6 @@ mod tests {
         "https://api.deepseek.com",
         "https://api.deepseek.com/v1",
         "https://api.deepseek.com/beta",
-        "https://api.deepseeki.com",
-        "https://api.deepseeki.com/v1",
-        "https://api.deepseeki.com/beta",
     ];
 
     fn query<'a>(
@@ -556,6 +553,40 @@ mod tests {
         );
     }
 
+    #[test]
+    fn the_dead_compat_host_is_absent_from_the_shipped_deepseek_binding() {
+        assert!(!include_str!("../assets/responses_dialects.json").contains("api.deepseeki.com"));
+        let binding = BUILTIN_BINDINGS
+            .iter()
+            .find(|binding| binding.provider_kind == ProviderKind::Deepseek)
+            .expect("deepseek binding");
+        for url in binding.base_urls.expect("urls") {
+            assert!(!url.contains("api.deepseeki.com"), "{url}");
+        }
+        assert_eq!(
+            selected(query(
+                WireFormat::Responses,
+                ProviderKind::Deepseek,
+                "responses",
+                "https://api.deepseeki.com/v1",
+                None,
+            )),
+            "standard"
+        );
+        for url in DEEPSEEK_URLS {
+            assert_eq!(
+                selected(query(
+                    WireFormat::Responses,
+                    ProviderKind::Deepseek,
+                    "responses",
+                    url,
+                    None,
+                )),
+                "deepseek_stateless_plain_reasoning"
+            );
+        }
+    }
+
     #[test]
     fn selection_follows_protocol_then_binding() {
         assert!(
```

**File**: `crates/engine/src/client.rs` (modified, +3/-4)
```diff
@@ -1313,10 +1313,9 @@ fn chat_completions_url(
 }
 
 fn is_official_deepseek_beta_base_url(base_url: &str) -> bool {
-    matches!(
-        base_url.trim_end_matches('/').to_ascii_lowercase().as_str(),
-        "https://api.deepseek.com/beta" | "https://api.deepseeki.com/beta"
-    )
+    base_url
+        .trim_end_matches('/')
+        .eq_ignore_ascii_case("https://api.deepseek.com/beta")
 }
 
 fn body_uses_strict_tools(body: &Value) -> bool {
```

**File**: `crates/engine/src/client/chat.rs` (modified, +3/-18)
```diff
@@ -651,21 +651,9 @@ fn modelstudio_reasoning_effort_for_model(effort: &str) -> Option<&'static str>
 /// `reasoning_effort: "none"` to the real endpoint, which documents no such tier
 /// on this wire. Scheme stays exact so an http downgrade cannot claim the
 /// dialect.
-///
-/// The host set deliberately includes the legacy typo host `api.deepseeki.com`,
-/// which `docs/REBRAND.md` records as not an official endpoint and kept only for
-/// existing configs (#1079). `deepseek_base_url_supports_strict_tools`, the beta
-/// path guard, and the Responses dialect all accept it too; excluding it here
-/// would make the same host DeepSeek for strict tools and Responses but not for
-/// reasoning, silently dropping the toggle those configs rely on.
 fn is_deepseek_chat_host(base_url: &str) -> bool {
-    reqwest::Url::parse(base_url.trim()).is_ok_and(|url| {
-        url.scheme() == "https"
-            && matches!(
-                url.host_str(),
-                Some("api.deepseek.com" | "api.deepseeki.com")
-            )
-    })
+    reqwest::Url::parse(base_url.trim())
+        .is_ok_and(|url| url.scheme() == "https" && url.host_str() == Some("api.deepseek.com"))
 }
 
 /// Final reasoning-control pass shared by streaming and non-streaming Chat
@@ -3757,10 +3745,7 @@ fn deepseek_base_url_supports_strict_tools(base_url: &str) -> bool {
     let trimmed = base_url.trim_end_matches('/').to_ascii_lowercase();
     let is_deepseek = trimmed == "https://api.deepseek.com"
         || trimmed == "https://api.deepseek.com/v1"
-        || trimmed == "https://api.deepseek.com/beta"
-        || trimmed == "https://api.deepseeki.com"
-        || trimmed == "https://api.deepseeki.com/v1"
-        || trimmed == "https://api.deepseeki.com/beta";
+        || trimmed == "https://api.deepseek.com/beta";
     !is_deepseek || trimmed.ends_with("/beta")
 }
 
```

**File**: `crates/engine/src/client/test_cases_05.rs` (modified, +4/-18)
```diff
@@ -1892,10 +1892,9 @@
         }
     }
 
-    /// A host that merely resembles DeepSeek's does not inherit the dialect, and
-    /// neither does an http downgrade or a userinfo trick. The legacy typo host
-    /// is the one exception: it is in the host set on purpose, for continuity
-    /// with the strict-tools and Responses lists (see `docs/REBRAND.md`).
+    /// A host that merely resembles DeepSeek's does not inherit the dialect,
+    /// and neither does an http downgrade, a userinfo trick, or the retired
+    /// typo host `api.deepseeki.com`.
     #[test]
     fn a_lookalike_host_does_not_inherit_the_deepseek_dialect() {
         for base_url in [
@@ -1904,6 +1903,7 @@
             "https://relay.example?x=@api.deepseek.com/v1",
             "https://relay.example#@api.deepseek.com/v1",
             "http://api.deepseek.com/v1",
+            "https://api.deepseeki.com/v1",
         ] {
             let mut body = json!({});
             chat::apply_route_reasoning_controls(
@@ -1923,20 +1923,6 @@
                 "{base_url}"
             );
         }
-
-        let mut body = json!({});
-        chat::apply_route_reasoning_controls(
-            &mut body,
-            ProviderKind::Custom,
-            "https://api.deepseeki.com/v1",
-            "deepseek-flash",
-            Some("off"),
-        );
-        assert_eq!(
-            body.pointer("/thinking/type").and_then(Value::as_str),
-            Some("disabled"),
-            "the legacy typo host stays in the set: {body}"
-        );
     }
 
     /// The `deepseek` identity sends its toggle for any host: nothing in the
```

**File**: `crates/runtime/src/config.rs` (modified, +1/-1)
```diff
@@ -10029,7 +10029,7 @@ pub fn base_url_uses_local_host(base_url: &str) -> bool {
 
 pub fn normalize_base_url(base: &str) -> String {
     let trimmed = base.trim_end_matches('/');
-    let deepseek_domains = ["api.deepseek.com", "api.deepseeki.com"];
+    let deepseek_domains = ["api.deepseek.com"];
     if deepseek_domains
         .iter()
         .any(|domain| trimmed.contains(domain))
```

---

### Incident Patch 3: `341a7451` (2026-12-11)
**Commit Message**: fix(engine): retain worker evidence at budget limits

Behaviour: child budget expiry moves from returning either the latest assistant text or raw activity excerpts to one bounded preview with a redacted worker report and attributable tool records.

Use the same projection for Core stops and the settled wall-clock fallback while keeping the existing private transcript, checkpoint and delivery receipts.

Verification: Engine library check, workspace formatting and changelog sync passed. Hermetic nextest passed 24 handback and related tests, including all 8 baseline cases and 6 focused regressions.

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -16,6 +16,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - Restore lint coverage for the TUI's resumed tool-card regression tests.
 - Clearing an App Server setting such as verbosity preserves unrelated saved settings and leaves inherited defaults implicit.
 - Restore CI coverage for authority recap omissions in /context and session checkpoints during pending Work updates.
+- Workers that reach a budget limit keep a brief handback with their last visible report and recent tool records, with missing results identified.
 - Direct tool errors report terminal status and recorded shell exit codes, with distinct guidance for user-input and command timeouts.
 - Correct the code mode docs to describe Python and its tool discovery arguments.
 - Restore every persisted tool card (including `read_file`, `grep_files`, `exec_shell`, `write_file`, `review`, MCP, `view_image`, `web_search`, and `update_plan`) when resuming a session, using the resumed session's workspace and honest failed/stopped `view_image` status. Thanks [@SparkofSpike](https://github.com/SparkofSpike) ([#7745](https://github.com/codewhale-hq/Codewhale/pull/7745), [#7755](https://github.com/codewhale-hq/Codewhale/issues/7755)).
```

**File**: `crates/engine/src/core/engine/child_host.rs` (modified, +17/-15)
```diff
@@ -279,6 +279,23 @@ impl Engine {
             SendMessageOutcome::Finished { status, error } => (status, error),
             SendMessageOutcome::NotStarted { error } => (TurnOutcomeStatus::Failed, error),
         };
+        if let Some(cause) = job.budget_reason() {
+            let report = crate::tools::subagent::budget_handback::latest_worker_text(
+                &self.session.messages,
+                job.fork_context,
+            )
+            .map(|text| self.redact_tool_output_for_transcript(&text));
+            return job
+                .finish(
+                    &self.session.messages,
+                    job.steps(),
+                    SubAgentStatus::BudgetExhausted,
+                    report,
+                    Some(&cause),
+                )
+                .await
+                .map(Some);
+        }
         let own_start = self
             .session
             .messages
@@ -315,21 +332,6 @@ impl Engine {
                     .join("\n")
             })
             .filter(|text| !text.trim().is_empty());
-        if let Some(cause) = job.budget_reason() {
-            let partial = crate::tools::subagent::budget_handback::fallback_partial_text(
-                &self.session.messages,
-            );
-            return job
-                .finish(
-                    &self.session.messages,
-                    job.steps(),
-                    SubAgentStatus::BudgetExhausted,
-                    Some(partial),
-                    Some(&cause),
-                )
-                .await
-                .map(Some);
-        }
         let child_status = match (status, error.as_ref(), text.as_ref()) {
             (TurnOutcomeStatus::Completed, None, Some(_)) => SubAgentStatus::Completed,
             (TurnOutcomeStatus::Interrupted, _, _) => SubAgentStatus::Interrupted(
```

**File**: `crates/engine/src/tools/subagent/budget_handback.rs` (modified, +230/-80)
```diff
@@ -1,3 +1,5 @@
+use codewhale_protocol::request::ToolCallKey;
+
 use super::*;
 
 pub(super) fn wall_deadline(runtime: &SubAgentRuntime) -> Option<Instant> {
@@ -36,9 +38,7 @@ pub(super) fn repair_stopped_tool_calls(messages: &mut Vec<Message>, cause: &str
                 matches!(call, ContentBlock::ToolUse { .. }) && call.tool_call_key() == key
             });
         if is_final_call && let ContentBlock::ToolResult { content, .. } = block {
-            *content = format!(
-                "Tool call not executed: task execution stopped at its budget boundary. Terminal status: budget_exhausted. {cause}"
-            );
+            *content = format!("{BUDGET_REPAIR_PREFIX} Terminal status: budget_exhausted. {cause}");
         }
     }
 }
@@ -88,103 +88,253 @@ pub(super) async fn write_digest_artifact(
     }
 }
 
-pub(super) fn preview_partial_text(text: &str) -> String {
-    const MAX_TEXT_CHARS: usize = 4_000;
-    let total = text.chars().count();
-    if total <= MAX_TEXT_CHARS {
-        return text.to_string();
+const MAX_PARTIAL_CHARS: usize = 4_000;
+
+fn append_worker_report(digest: &mut String, report: &str) {
+    if !digest.is_empty() {
+        digest.push_str("\n\n");
+    }
+    digest.push_str("Worker report (unverified):\n");
+    let remaining = MAX_PARTIAL_CHARS.saturating_sub(digest.chars().count());
+    let total = report.chars().count();
+    if total <= remaining {
+        digest.push_str(report);
+        return;
     }
-    let preview: String = text.chars().take(MAX_TEXT_CHARS).collect();
-    format!(
-        "[Partial output truncated: {MAX_TEXT_CHARS} of {total} characters shown. To inspect the retained transcript, request agent status with detail and read its transcript_handle.]\n{preview}"
-    )
+    let notice = |shown| {
+        format!(
+            "[Partial output truncated: {shown} of {total} characters shown. To inspect the retained transcript, request agent status with detail and read its transcript_handle.]\n"
+        )
+    };
+    let shown = remaining.saturating_sub(notice(remaining).chars().count());
+    digest.push_str(&notice(shown));
+    digest.extend(report.chars().take(shown));
 }
 
-/// Everything is bounded; the parent gets evidence, never a report.
-pub fn fallback_partial_text(messages: &[Message]) -> String {
-    const MAX_TOOL_ENTRIES: usize = 12;
-    const MAX_THINKING_BYTES: usize = 1_500;
+fn own_history_start(messages: &[Message], fork_context: bool) -> Option<usize> {
+    if !fork_context {
+        return Some(0);
+    }
+    messages
+        .iter()
+        .rposition(|message| {
+            message.role == Role::System
+                && message.content.iter().any(|block| {
+                    matches!(block, ContentBlock::Text { text, .. }
+                        if text.starts_with(SUBAGENT_CONTEXT_OPEN))
+                })
+        })
+        .map(|index| index + 1)
+}
 
-    if let Some(text) = messages
+pub(crate) fn latest_worker_text(messages: &[Message], fork_context: bool) -> Option<String> {
+    let own_start = own_history_start(messages, fork_context)?;
+    messages[own_start..]
         .iter()
         .rev()
-        .filter(|message| message.role == Role::Assistant)
-        .flat_map(|message| message.content.iter().rev())
-        .find_map(|block| match block {
-            ContentBlock::Text { text, .. } if !text.trim().is_empty() => Some(text),
-            _ => None,
+        .filter(|message| message.role.is_assistant_like())
+        .find_map(|message| {
+            let text = message
+                .content
+                .iter()
+                .filter_map(|block| match block {
+                    ContentBlock::Text { text, .. } if !text.trim().is_empty() => {
+                        Some(text.as_str())
+                    }
+                    _ => None,
+                })
+                .collect::<Vec<_>>()
+                .join("\n");
+            (!text.is_empty()).then_some(text)
         })
+}
+
+pub(super) fn partial_text(
+    messages: &[Message],
+    agent_id: &str,
+    fork_context: bool,
+    report: Option<&str>,
+    redact: impl Fn(&str) -> String,
+) -> String {
+    let own_start = own_history_start(messages, fork_context);
+    let mut digest = tool_activity(messages, agent_id, own_start, &redact);
+    let report = report
+        .filter(|text| !text.trim().is_empty())
+        .map(str::to_owned)
+        .or_else(|| latest_worker_text(messages, fork_context));
+    if let Some(report) = report {
+        append_worker_report(&mut digest, &redact(&report));
+    } else {
+        if !digest.is_empty() {
+            digest.push_str("\n\n");
+        }
+        if own_start.is_some() {
+            digest.push_str("No assistant text was recorded.");
+        } else {
+            digest.push_str("No attributable worker report was retained.");
+        }
+        digest.push_str(" Inspect the retained transcript for details.");
+    }
+    digest
+}
+
+fn
```

**File**: `crates/engine/src/tools/subagent/budget_handback_tests.rs` (modified, +240/-51)
```diff
@@ -87,6 +87,7 @@ async fn fixture(mode: &'static str, first_tokens: u64, max_steps: u32) -> Fixtu
                     let path = if mode == "uncapped-scout" { format!("part-{call}.md") } else { "README.md".to_string() };
                     let content = match mode {
                         "tool-only" => Value::Null,
+                        "mixed" => json!("RECORDED_FINDING: checksum validation is missing. fixture-key"),
                         "truncated" => json!(format!("RECORDED_FINDING{}TAIL", "界".repeat(4_000))),
                         _ => json!("RECORDED_FINDING: checksum validation is missing."),
                     };
@@ -302,7 +303,12 @@ async fn owner_step_limit_preserves_tool_only_work_without_an_extra_request() {
     assert_eq!(terminal_limit_kind(&result), Some(AgentLimitKind::Step));
     assert_eq!(result.steps_taken, 2);
     assert_eq!(result.usage.as_ref().unwrap().total_tokens, Some(45));
-    assert!(result.result.as_deref().unwrap().contains("README.md"));
+    let digest = result.result.as_deref().unwrap();
+    assert!(
+        digest.contains("Read README.md — result retained"),
+        "{digest}"
+    );
+    assert!(!digest.contains("TOOL_EVIDENCE"), "{digest}");
     assert!(
         result
             .checkpoint
@@ -360,6 +366,47 @@ async fn owner_step_limit_preserves_tool_only_work_without_an_extra_request() {
     assert!(fixture.completions.try_recv().is_err());
 }
 
+#[tokio::test]
+#[allow(clippy::await_holding_lock)]
+async fn owner_step_limit_handback_combines_report_with_tool_record() {
+    let _retry = codewhale_runtime::retry_status::test_guard();
+    codewhale_runtime::retry_status::clear_rate_limit();
+    let mut fixture = fixture("mixed", 15, 1).await;
+    let result = fixture.finish().await;
+    assert_eq!(result.status, SubAgentStatus::BudgetExhausted);
+    assert_eq!(terminal_limit_kind(&result), Some(AgentLimitKind::Step));
+    assert_eq!(fixture.requests.lock().unwrap().len(), 1);
+    assert!(!result.checkpoint.as_ref().unwrap().continuable);
+
+    let summary = result.result.as_deref().unwrap();
+    let digest = summary.split_once("Partial output:\n").unwrap().1;
+    assert!(
+        digest.contains("Read README.md — result retained"),
+        "{digest}"
+    );
+    assert!(
+        digest.contains("Worker report (unverified):\nRECORDED_FINDING"),
+        "{digest}"
+    );
+    assert!(!digest.contains("fixture-key"), "{digest}");
+    assert!(!digest.contains("TOOL_EVIDENCE"), "{digest}");
+
+    let state_root = fixture.manager.read().await.state_root.clone();
+    let artifact = checked_subagent_state_path(
+        &state_root,
+        &Path::new(".codewhale/state/subagent-results").join(format!(
+            "{}.md",
+            codewhale_runtime::hashing::sha256_hex(b"report-worker")
+        )),
+    )
+    .unwrap();
+    assert_eq!(fs::read_to_string(artifact).unwrap(), digest);
+    let completion = fixture.completions.try_recv().unwrap();
+    assert!(completion.payload.contains("Read README.md"));
+    assert!(!completion.payload.contains("fixture-key"));
+    assert!(fixture.completions.try_recv().is_err());
+}
+
 #[tokio::test]
 #[allow(clippy::await_holding_lock)]
 async fn owner_step_limit_keeps_the_digest_as_the_deliverable() {
@@ -376,9 +423,17 @@ async fn owner_step_limit_keeps_the_digest_as_the_deliverable() {
     );
     assert!(!text.contains("TRUNCATED_REPORT"), "{text}");
     assert!(text.contains("this child's deliverable"), "{text}");
-    assert!(text.contains("4000 of 4020 characters shown"), "{text}");
+    let digest = text.split_once("Partial output:\n").unwrap().1;
+    let report = digest.split_once("characters shown.").unwrap().1;
+    let excerpt = report.split_once("]\n").unwrap().1;
+    let shown = excerpt.chars().count();
+    assert!(
+        digest.contains(&format!("{shown} of 4020 characters shown")),
+        "{digest}"
+    );
+    assert!(digest.chars().count() <= 4_000);
     assert!(text.contains("transcript_handle"), "{text}");
-    assert!(text.ends_with(&"界".repeat(3_984)));
+    assert!(excerpt.ends_with(&"界".repeat(shown - "RECORDED_FINDING".len())));
     assert!(
         result
             .checkpoint
@@ -392,7 +447,11 @@ async fn owner_step_limit_keeps_the_digest_as_the_deliverable() {
             )
     );
     let completion = fixture.completions.try_recv().unwrap();
-    assert!(completion.payload.contains("4000 of 4020 characters shown"));
+    assert!(
+        completion
+            .payload
+            .contains(&format!("{shown} of 4020 characters shown"))
+    );
 
     let state_root = fixture.manager.read().await.state_root.clone();
     let artifact = checked_subagent_state_path(
@@ -405,7 +464,7 @@ async fn owner_step_limit_keeps_the_digest_as_the_deliverable() {
     .unwrap();
     let saved = fs::read_to_string(&artifact).expect("digest artifact written");
     assert!(saved.contains("RECORDED_FINDING"), "{saved}");
-    assert!(saved.contains("
```

**File**: `crates/engine/src/tools/subagent/engine.rs` (modified, +11/-6)
```diff
@@ -1597,6 +1597,15 @@ impl ChildJob {
             )
             .await);
         }
+        let partial = (status == SubAgentStatus::BudgetExhausted).then(|| {
+            budget_handback::partial_text(
+                messages,
+                &self.authority.owner_agent_id,
+                self.fork_context,
+                text.as_deref(),
+                |text| self.authority.runtime.client.redact_model_bound_text(text),
+            )
+        });
         let repaired_messages;
         let messages = if status == SubAgentStatus::BudgetExhausted {
             let mut cloned = messages.to_vec();
@@ -1626,7 +1635,7 @@ impl ChildJob {
             &self.authority.agent_type,
             &self.assignment,
             &status,
-            text.as_ref(),
+            partial.as_ref().or(text.as_ref()),
             Some(&checkpoint),
             artifact_metadata,
             messages,
@@ -1668,12 +1677,8 @@ impl ChildJob {
             .worker_records
             .get(&self.authority.owner_agent_id)
             .map(|record| record.usage.clone());
-        if result.status == SubAgentStatus::BudgetExhausted {
+        if let Some(partial) = partial {
             let cause = reason.unwrap_or("child work budget exhausted");
-            let partial = result
-                .result
-                .take()
-                .unwrap_or_else(|| budget_handback::fallback_partial_text(messages));
             let preservation_note = budget_work_preservation_note(
                 &self.authority.runtime.manager,
                 &self.authority.owner_agent_id,
```

**File**: `crates/engine/src/tools/subagent/limits_tests.rs` (modified, +22/-1)
```diff
@@ -227,15 +227,36 @@ fn per_call_budget_fields_reject_empty_zero_null_negative_and_oversized_values()
 fn budget_partial_handback_is_bounded_and_keeps_unknown_usage_honest() {
     let mut snapshot = make_snapshot(SubAgentStatus::Running);
     snapshot.result = Some("partial 🐳 ".repeat(2_000));
+    let execution_id = new_child_execution_id(&snapshot.agent_id);
+    let messages: Vec<Message> = serde_json::from_value(json!([
+        {"role":"assistant","content":[
+            {"type":"tool_use","id":"read","execution_id":execution_id,"name":"read","input":{"path":"file.md"}}
+        ]},
+        {"role":"user","content":[
+            {"type":"tool_result","tool_use_id":"read","execution_id":execution_id,"content":"WALL_RESULT_CANARY"}
+        ]}
+    ])).unwrap();
+    snapshot.checkpoint = Some(build_subagent_checkpoint(
+        &snapshot.agent_id,
+        "pending",
+        &messages,
+        snapshot.steps_taken,
+        true,
+    ));
     let result = budget_partial_result(
         snapshot,
         Some(codewhale_protocol::agent_run::AgentLimitKind::WallTime),
         "child wall-time budget exhausted",
         None,
+        str::to_owned,
     );
     assert_eq!(result.status, SubAgentStatus::BudgetExhausted);
     let summary = result.result.as_ref().unwrap();
-    assert!(summary.chars().count() < 4_500);
+    let digest = summary.split_once("Partial output:\n").unwrap().1;
+    assert!(digest.chars().count() <= 4_000);
+    assert!(digest.contains("Read file.md — result retained"));
+    assert!(digest.contains("Worker report (unverified)"));
+    assert!(!digest.contains("WALL_RESULT_CANARY"));
     assert!(summary.contains("usage has not been reported"));
     assert!(summary.contains("makes no further model request"));
     let checkpoint = result.checkpoint.as_ref().unwrap();
```

**File**: `crates/engine/src/tools/subagent/mod.rs` (modified, +20/-11)
```diff
@@ -20033,28 +20033,35 @@ async fn supervise_subagent_task_body_with_runtime(
 /// The deterministic fallback makes no additional request. An earlier
 /// reporting attempt may have timed out, so do not claim it never happened.
 fn budget_partial_result(
-    mut result: SubAgentResult,
+    result: SubAgentResult,
     limit_kind: Option<AgentLimitKind>,
     cause: &str,
     preservation_note: Option<&str>,
+    redact: impl Fn(&str) -> String,
 ) -> SubAgentResult {
     let note = match preservation_note {
         Some(note) => format!(
             "Reporting allowance was unavailable or expired. This deterministic fallback makes no further model request. {note}"
         ),
         None => "Reporting allowance was unavailable or expired. This deterministic fallback makes no further model request.".to_string(),
     };
-    let partial = result.result.take().filter(|text| !text.trim().is_empty());
-    let partial = match partial {
-        Some(text) => budget_handback::preview_partial_text(&text),
-        None => budget_handback::fallback_partial_text(
-            result
-                .checkpoint
-                .as_ref()
-                .map(|checkpoint| checkpoint.messages.as_slice())
-                .unwrap_or_default(),
-        ),
+    let messages = result
+        .checkpoint
+        .as_ref()
+        .map(|checkpoint| checkpoint.messages.as_slice())
+        .unwrap_or_default();
+    let report = if result.fork_context {
+        None
+    } else {
+        result.result.as_deref()
     };
+    let partial = budget_handback::partial_text(
+        messages,
+        &result.agent_id,
+        result.fork_context,
+        report,
+        redact,
+    );
     budget_partial_result_with_note(result, limit_kind, cause, &note, &partial)
 }
 
@@ -20622,6 +20629,7 @@ async fn run_subagent_task_inner(mut task: SubAgentTask) {
                     effective_limit.expect("budget backstop has a deadline"),
                 ),
                 preservation_note.as_deref(),
+                |text| task.runtime.client.redact_model_bound_text(text),
             )
         }
         Ok(mut result) => {
@@ -20657,6 +20665,7 @@ async fn run_subagent_task_inner(mut task: SubAgentTask) {
                     backstop_budget.then_some(AgentLimitKind::WallTime),
                     &error,
                     preservation_note.as_deref(),
+                    |text| task.runtime.client.redact_model_bound_text(text),
                 )
             } else {
                 result.status = SubAgentStatus::Failed(error);
```

**File**: `crates/tui/CHANGELOG.md` (modified, +1/-0)
```diff
@@ -16,6 +16,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - Restore lint coverage for the TUI's resumed tool-card regression tests.
 - Clearing an App Server setting such as verbosity preserves unrelated saved settings and leaves inherited defaults implicit.
 - Restore CI coverage for authority recap omissions in /context and session checkpoints during pending Work updates.
+- Workers that reach a budget limit keep a brief handback with their last visible report and recent tool records, with missing results identified.
 - Direct tool errors report terminal status and recorded shell exit codes, with distinct guidance for user-input and command timeouts.
 - Correct the code mode docs to describe Python and its tool discovery arguments.
 - Restore every persisted tool card (including `read_file`, `grep_files`, `exec_shell`, `write_file`, `review`, MCP, `view_image`, `web_search`, and `update_plan`) when resuming a session, using the resumed session's workspace and honest failed/stopped `view_image` status. Thanks [@SparkofSpike](https://github.com/SparkofSpike) ([#7745](https://github.com/codewhale-hq/Codewhale/pull/7745), [#7755](https://github.com/codewhale-hq/Codewhale/issues/7755)).
```

#### Recent Merged Pull Requests:
- **PR #7785** (2026-12-12): fix(session): don't create the export directory before validating the target (@asto18089)
- **PR #7780** (2026-12-12): fix(tools): split shell cwd rejection advice by cause (@asto18089)
- **PR #7778** (2026-12-12): fix(tools): stop citing the retired File tool in tool output (@asto18089)
- **PR #7776** (2026-12-12): fix(config): drop the nonexistent api.deepseeki.com compat host (@asto18089)
- **PR #7775** (2026-12-12): fix(config): end the base-URL authority at the WHATWG boundary (@asto18089)
- **PR #7765** (2026-12-12): Describe Python code mode and tool discovery (@Hmbown)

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

## X. Keep archive validation off async workers and document five contributor fixes

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in codewhale-hq/Codewhale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2d313b04`: Keep archive validation off async workers and document five contributor fixes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Provider URL checks now distinguish the host from query and fragment text and handle ambiguous host separators conservatively. Thanks [@asto18089](https://github.com/asto18089) ([#7775](https://github.com/codewhale-hq/Codewhale/pull/7775)).
- Session exports reject nested destinations inside the session store before creating folders there. Thanks [@asto18089](https://github.com/asto18089) ([#7785](https://github.com/codewhale-hq/Codewhale/pull/7785)).
- Patch and read-only shell errors now point to the current file tools. Thanks [@asto18089](https://github.com/asto18089) ([#7778](https://github.com/codewhale-hq/Codewhale/pull/7778)).
- Shell errors now give separate recovery steps for a missing session workspace and an invalid working directory. Thanks [@asto18089](https://github.com/asto18089) ([#7780](https://github.com/codewhale-hq/Codewhale/pull/7780)).
- The npm release check now rejects launchers reporting a different patch, prerelease or build version. Thanks [@laozidabo](https://github.com/laozidabo) ([#7763](https://github.com/codewhale-hq/Codewhale/pull/7763)).
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2d313b04` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
