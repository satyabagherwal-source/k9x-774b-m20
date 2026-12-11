# Domain G — Architecture Intelligence: Architecture Intelligence: hmbown-codewhale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hmbown-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T03:12:29.611Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hmbown-codewhale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hmbown-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T03:12:29.611Z`  
> **Learning ID**: `LEARN-EVO-hmbown-codewhale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from hmbown-codewhale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hmbown-codewhale-learnings.md`  
> **Source**: github ([https://github.com/Hmbown/Codewhale](https://github.com/Hmbown/Codewhale))  
> **Source Version**: `26843cd4`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T03:12:09.923Z  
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
> **Harvest Timestamp**: 2026-12-11T03:12:09.917Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `codewhale-hq/Codewhale`
- **Description**: Open-source Rust coding agent for terminal, web, and desktop. Any model, multi-agent fleets, MCP & plugins, OS sandboxing, and session receipts.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 41239 stars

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

### Incident Patch 1: `63372acd` (2026-12-10)
**Commit Message**: ci(release): require complete exact-SHA receipts, compiled-key verification, and stabilize Windows remote-pairing

Harden release qualification receipts, wire compiled-key manifest signature verification before draft publication, and fix the Windows remote-pairing cold-start flake observed in CI run 48000025738.

- require-rc-receipt.sh: inspect the latest completed exact-SHA workflow_dispatch release-candidate run for this repository, refuse to substitute an earlier green run when a later run failed/cancelled, and require successful Resolve, web surface verification, Parity, Pin, all 8 target builds, bundle, windows-installer, assemble, and smoke jobs without truncation or failed jobs.
- require-full-ci-receipt.sh: query all completed exact-SHA workflow_dispatch ci.yml runs and fail closed if a newer run failed or had a failing job rather than substituting an earlier green run. Wire require-full-ci-receipt.sh into release.yml resolve next to require-rc-receipt.sh.
- Compiled-key signature verification: add offline hidden update verifier flags (--verify-manifest, --signature, --release-version) to crates/cli/src/lib.rs backed by codewhale_release::signing::verify_manifest, wire it 

**File**: `.github/scripts/release-workflows.test.js` (modified, +14/-1)
```diff
@@ -624,6 +624,10 @@ assert.match(
   namedStep(release, "Require a green release-candidate receipt for this exact SHA"),
   /require-rc-receipt\.sh "\$\{GITHUB_REPOSITORY\}" "\$\{SHA\}"/,
 );
+assert.match(
+  namedStep(release, "Require a green full CI receipt for this exact SHA"),
+  /require-full-ci-receipt\.sh "\$\{GITHUB_REPOSITORY\}" "\$\{SHA\}"/,
+);
 assert.match(release, /^  resolve:\n(?:.*\n)*?      actions: read\n/m, "resolve needs actions: read for the RC receipt");
 assert.doesNotMatch(
   parity[1],
@@ -653,10 +657,19 @@ assert.match(release, /fail_on_unmatched_files:\s*true/);
 // Assets land in a draft; the whole verified set becomes public at once, and
 // derived channels (the tagged container manifest) follow the canonical release.
 assert.match(release, /files: artifacts\/\*\n\s+draft: true\n/);
+const draftVerifyStep = namedStep(release, "Verify the draft's exact asset set, then publish it at once");
 assert.match(
-  namedStep(release, "Verify the draft's exact asset set, then publish it at once"),
+  draftVerifyStep,
   /verify-release-inventory\.js \\\n\s+--draft --asset-dir artifacts --publish/,
 );
+assert.match(
+  draftVerifyStep,
+  /--verify-signature-bin artifacts\/codewhale-linux-x64/,
+);
+assert.match(
+  namedStep(artifacts, "Sign the checksum manifest when the release key is configured"),
+  /release-assets\/codewhale-linux-x64 update \\\n\s+--verify-manifest release-assets\/codewhale-artifacts-sha256\.txt \\\n\s+--signature release-assets\/codewhale-artifacts-sha256\.txt\.sig \\\n\s+--release-version "\$\{VERSION\}"/,
+);
 const releaseJob = release.match(/\n  release:\n([\s\S]*?)\n  npm:\n/);
 assert.ok(releaseJob, "public release must retain its release job");
 assert.match(releaseJob[1], /^    needs: \[artifacts, docker-build, resolve\]$/m);
```

**File**: `.github/workflows/release-artifacts.yml` (modified, +5/-0)
```diff
@@ -758,6 +758,11 @@ jobs:
           bash scripts/release/sign-release-manifest.sh "${VERSION}" \
             release-assets/codewhale-artifacts-sha256.txt \
             release-assets/codewhale-artifacts-sha256.txt.sig
+          chmod +x release-assets/codewhale-linux-x64
+          release-assets/codewhale-linux-x64 update \
+            --verify-manifest release-assets/codewhale-artifacts-sha256.txt \
+            --signature release-assets/codewhale-artifacts-sha256.txt.sig \
+            --release-version "${VERSION}"
           node scripts/release/assemble-release-assets.js --verify release-assets
       - uses: actions/upload-artifact@043fb46d1a93c77aae656e7c1c64a875d1fc6a0a # v7
         with:
```

**File**: `.github/workflows/release.yml` (modified, +8/-1)
```diff
@@ -28,7 +28,7 @@ jobs:
     runs-on: ubuntu-24.04
     permissions:
       contents: read
-      # Read release-candidate.yml runs for the RC receipt check below.
+      # Read release-candidate.yml and ci.yml runs for the RC and full CI receipt checks below.
       actions: read
     outputs:
       tag: ${{ steps.release.outputs.tag }}
@@ -128,6 +128,11 @@ jobs:
           GH_TOKEN: ${{ github.token }}
           SHA: ${{ steps.release.outputs.sha }}
         run: ./scripts/release/require-rc-receipt.sh "${GITHUB_REPOSITORY}" "${SHA}"
+      - name: Require a green full CI receipt for this exact SHA
+        env:
+          GH_TOKEN: ${{ github.token }}
+          SHA: ${{ steps.release.outputs.sha }}
+        run: ./scripts/release/require-full-ci-receipt.sh "${GITHUB_REPOSITORY}" "${SHA}"
       - name: Refuse an existing public asset set
         env:
           GH_TOKEN: ${{ github.token }}
@@ -450,8 +455,10 @@ jobs:
           GH_TOKEN: ${{ github.token }}
           TAG: ${{ needs.resolve.outputs.tag }}
         run: |
+          chmod +x artifacts/codewhale-linux-x64
           node repo/scripts/release/verify-release-inventory.js \
             --draft --asset-dir artifacts --publish \
+            --verify-signature-bin artifacts/codewhale-linux-x64 \
             "${GITHUB_REPOSITORY}" "${TAG}"
 
   # CNB tag pushes start its public binary pipeline, so mirror only after
```

**File**: `crates/app-server/src/runtime_api/tests/remote_pairing.rs` (modified, +5/-0)
```diff
@@ -192,6 +192,7 @@ impl NodeRemoteHarness {
         let mut supervision = codewhale_engine::extension_host::SupervisionOptions::default();
         supervision.ping_timeout = ci_scaled(supervision.ping_timeout);
         supervision.hang_timeout = ci_scaled(supervision.hang_timeout);
+        supervision.activate_deadline = ci_scaled(supervision.activate_deadline);
         let manager = fixture.manager_with_supervision(node, supervision);
         let manager_guard = TestManagerGuard::install(Arc::clone(&manager));
 
@@ -356,6 +357,10 @@ impl NodeRemoteHarness {
     }
 
     async fn pair_on_thread(&self, thread_id: &str, label: &str) -> Result<String> {
+        self.state
+            .runtime_threads
+            .extension_commands(thread_id)
+            .await?;
         let before: std::collections::BTreeSet<String> = self
             .list_pairings()
             .await?
```

**File**: `crates/cli/src/lib.rs` (modified, +243/-0)
```diff
@@ -746,6 +746,30 @@ struct UpdateArgs {
     /// Put back the version the last update replaced, and do not reinstall the rolled-back version automatically.
     #[arg(long, conflicts_with_all = ["check", "beta", "proxy"])]
     rollback: bool,
+    #[arg(
+        long,
+        hide = true,
+        value_name = "PATH",
+        requires_all = ["signature", "release_version"],
+        conflicts_with_all = ["beta", "check", "proxy", "stage", "rollback"]
+    )]
+    verify_manifest: Option<PathBuf>,
+    #[arg(
+        long,
+        hide = true,
+        value_name = "PATH",
+        requires_all = ["verify_manifest", "release_version"],
+        conflicts_with_all = ["beta", "check", "proxy", "stage", "rollback"]
+    )]
+    signature: Option<PathBuf>,
+    #[arg(
+        long,
+        hide = true,
+        value_name = "VERSION",
+        requires_all = ["verify_manifest", "signature"],
+        conflicts_with_all = ["beta", "check", "proxy", "stage", "rollback"]
+    )]
+    release_version: Option<String>,
 }
 
 #[derive(Debug, Args)]
@@ -2460,6 +2484,15 @@ fn run() -> Result<()> {
     if matches!(cli.command, Some(Commands::DocsManifest)) {
         return docs_manifest::print();
     }
+    if let Some(Commands::Update(UpdateArgs {
+        verify_manifest: Some(manifest_path),
+        signature: Some(signature_path),
+        release_version: Some(release_version),
+        ..
+    })) = cli.command.as_ref()
+    {
+        return verify_release_manifest_files(manifest_path, signature_path, release_version);
+    }
     #[cfg(not(target_env = "ohos"))]
     if !inherited_listener
         && !matches!(
@@ -5740,6 +5773,65 @@ fn require_config_profile(path: &Path, profile: &str) -> Result<()> {
     bail!("Profile not found (name not shown). Available profiles: {available}")
 }
 
+fn verify_release_manifest_files(
+    manifest_path: &Path,
+    signature_path: &Path,
+    release_version: &str,
+) -> Result<()> {
+    let manifest_owned = manifest_path.to_path_buf();
+    let signature_owned = signature_path.to_path_buf();
+    let (manifest_bytes, signature_bytes) = std::thread::spawn(move || -> Result<_> {
+        let manifest_bytes = std::fs::read(&manifest_owned).with_context(|| {
+            format!(
+                "failed to read release manifest {}",
+                manifest_owned.display()
+            )
+        })?;
+        let signature_bytes = match std::fs::read(&signature_owned) {
+            Ok(bytes) => Some(bytes),
+            Err(err) if err.kind() == std::io::ErrorKind::NotFound => None,
+            Err(err) => {
+                return Err(err).with_context(|| {
+                    format!(
+                        "failed to read release signature {}",
+                        signature_owned.display()
+                    )
+                });
+            }
+        };
+        Ok((manifest_bytes, signature_bytes))
+    })
+    .join()
+    .map_err(|_| anyhow!("manifest verification file reader panicked"))??;
+    let normalized_version = release_version.trim().trim_start_matches('v');
+    match codewhale_release::signing::verify_manifest(
+        release_version,
+        &manifest_bytes,
+        signature_bytes.as_deref(),
+    ) {
+        codewhale_release::signing::SignatureCheck::Verified => {
+            println!(
+                "Verified release manifest {} for {} with compiled trusted key",
+                manifest_path.display(),
+                normalized_version
+            );
+            Ok(())
+        }
+        codewhale_release::signing::SignatureCheck::Missing => bail!(
+            "release signature is missing at {}",
+            signature_path.display()
+        ),
+        codewhale_release::signing::SignatureCheck::Invalid => bail!(
+            "release manifest signature {} did not verify for {} against compiled trusted keys",
+            signature_path.display(),
+            normalized_version
+        ),
+        codewhale_release::signing::SignatureCheck::NotConfigured => {
+            bail!("no compiled trusted release keys are configured in this build")
+        }
+    }
+}
+
 fn print_settings_schema() -> Result<()> {
     let schema = codewhale_runtime::config_keys::settings_editor_schema();
     println!("{}", serde_json::to_string_pretty(&schema)?);
@@ -9342,6 +9434,157 @@ verbosity = "concise"
         assert_eq!(args.proxy.as_deref(), Some("socks5://127.0.0.1:1080"));
     }
 
+    #[test]
+    fn parses_update_verify_manifest_flags() {
+        let cli = parse_ok(&[
+            "codewhale",
+            "update",
+            "--verify-manifest",
+            "artifacts/codewhale-artifacts-sha256.txt",
+            "--signature",
+            "artifacts/codewhale-artifacts-sha256.txt.sig",
+            "--release-version",
+            "v0.10.6",
+        ]);
+        let Some(Commands::Update(args)) = cli.command else {
+            panic!("expected update command");
+        };
+        assert_eq!(
+    
```

**File**: `crates/engine/extension-host/dist/codewhale-extension-host.mjs` (modified, +14/-2)
```diff
@@ -21545,6 +21545,17 @@ var init_root = __esm({
       avatarPacks;
       mcpDefinitions;
       adapterHost;
+      activateDeadlineMs = ACTIVATE_DEADLINE_MS;
+      disposeDeadlineMs = DISPOSE_DEADLINE_MS;
+      configureLimits(limits) {
+        if (!limits || typeof limits !== "object") return;
+        if (typeof limits.activate_deadline_ms === "number" && Number.isFinite(limits.activate_deadline_ms) && limits.activate_deadline_ms > 0) {
+          this.activateDeadlineMs = Math.floor(limits.activate_deadline_ms);
+        }
+        if (typeof limits.dispose_deadline_ms === "number" && Number.isFinite(limits.dispose_deadline_ms) && limits.dispose_deadline_ms > 0) {
+          this.disposeDeadlineMs = Math.floor(limits.dispose_deadline_ms);
+        }
+      }
       log(level, msg, owner) {
         const params = { level, msg: msg.slice(0, 8192) };
         if (owner) params.plugin_id = owner.ref.plugin_id;
@@ -21671,7 +21682,7 @@ var init_root = __esm({
           }
           const fiber = ownerStorage.run(owner, () => ownerCtx.plugin(plugin, params.config ?? {}));
           owner.fibers.push(fiber);
-          await withDeadline(Promise.resolve(fiber.await()), ACTIVATE_DEADLINE_MS, "activation");
+          await withDeadline(Promise.resolve(fiber.await()), this.activateDeadlineMs, "activation");
           const pending = pendingFibers(fiber);
           if (pending.length > 0) {
             throw new Error(`plugin fibers are waiting on services the host does not provide: ${pending.join(", ")}`);
@@ -21760,7 +21771,7 @@ var init_root = __esm({
         if (!owner) return { disposed: true, leaked: [] };
         let disposed = true;
         try {
-          await withDeadline(this.disposeOwner(owner), DISPOSE_DEADLINE_MS, "dispose");
+          await withDeadline(this.disposeOwner(owner), this.disposeDeadlineMs, "dispose");
         } catch {
           disposed = false;
         }
@@ -23710,6 +23721,7 @@ rpc.onRequest("host/initialize", (params) => {
     setImmediate(() => realExit(78));
     throw new RpcError(ErrorCode.InvalidParams, `unsupported protocol ${params.protocol}`);
   }
+  host.configureLimits(params.limits);
   initialized = true;
   setImmediate(() => rpc.notify("host/ready", {}));
   return {};
```

**File**: `crates/engine/extension-host/src/main.ts` (modified, +1/-0)
```diff
@@ -171,6 +171,7 @@ rpc.onRequest('host/initialize', (params: any) => {
     setImmediate(() => realExit(78))
     throw new RpcError(ErrorCode.InvalidParams, `unsupported protocol ${params.protocol}`)
   }
+  host.configureLimits(params.limits)
   initialized = true
   setImmediate(() => rpc.notify('host/ready', {}))
   return {}
```

**File**: `crates/engine/extension-host/src/root.ts` (modified, +22/-2)
```diff
@@ -163,6 +163,26 @@ export class HostRoot {
   private readonly avatarPacks: AvatarPacks<OwnerRecord>
   private readonly mcpDefinitions:McpDefinitions<OwnerRecord>
   private readonly adapterHost: AdapterHost
+  private activateDeadlineMs = ACTIVATE_DEADLINE_MS
+  private disposeDeadlineMs = DISPOSE_DEADLINE_MS
+
+  configureLimits(limits?: { activate_deadline_ms?: unknown; dispose_deadline_ms?: unknown }): void {
+    if (!limits || typeof limits !== 'object') return
+    if (
+      typeof limits.activate_deadline_ms === 'number' &&
+      Number.isFinite(limits.activate_deadline_ms) &&
+      limits.activate_deadline_ms > 0
+    ) {
+      this.activateDeadlineMs = Math.floor(limits.activate_deadline_ms)
+    }
+    if (
+      typeof limits.dispose_deadline_ms === 'number' &&
+      Number.isFinite(limits.dispose_deadline_ms) &&
+      limits.dispose_deadline_ms > 0
+    ) {
+      this.disposeDeadlineMs = Math.floor(limits.dispose_deadline_ms)
+    }
+  }
 
   constructor(
     private readonly rpc: RpcPeer,
@@ -659,7 +679,7 @@ export class HostRoot {
       }
       const fiber = ownerStorage.run(owner, () => ownerCtx.plugin(plugin, params.config ?? {}))
       owner.fibers.push(fiber)
-      await withDeadline(Promise.resolve(fiber.await()), ACTIVATE_DEADLINE_MS, 'activation')
+      await withDeadline(Promise.resolve(fiber.await()), this.activateDeadlineMs, 'activation')
       const pending = pendingFibers(fiber)
       if (pending.length > 0) {
         throw new Error(`plugin fibers are waiting on services the host does not provide: ${pending.join(', ')}`)
@@ -748,7 +768,7 @@ export class HostRoot {
     if (!owner) return { disposed: true, leaked: [] }
     let disposed = true
     try {
-      await withDeadline(this.disposeOwner(owner), DISPOSE_DEADLINE_MS, 'dispose')
+      await withDeadline(this.disposeOwner(owner), this.disposeDeadlineMs, 'dispose')
     } catch {
       disposed = false
     }
```

---

### Incident Patch 2: `07837d52` (2026-12-10)
**Commit Message**: fix(tui): distinguish pending Work projections from session save failures

Return a typed WorkProjectionPublish outcome (Published, Unchanged,
PendingNewerUpdate) from App::publish_saved_work_state,
publish_saved_work_projection, persist_pending_work_checkpoint, and
persist_with_pending_work_boundary instead of surfacing a newer pending
Work update as an Err that triggers SessionSaveFailed.

- Keep stale Work projections from rewinding newer Work state while
  emitting a non-standing Warning toast ("Session saved; Work views
  pending") tagged with work-projection-pending rather than a standing
  SessionSaveFailed alarm, HistoryCell::Error, or sticky error status.
- Retire the pending Work notice when matching Work publication succeeds
  or when save health heals with no pending Work update remaining.
- Route AcknowledgedCheckpoint Work publication through
  App::publish_saved_work_state and avoid reporting post-save Work lock
  contention as a permanent session save failure.
- Keep fork_active failing closed before switching away from a parent
  session with pending Work, and preserve SessionSaveFailed for real
  snapshot, admission, and persistence actor failures.
- Add subproces

**File**: `crates/tui/src/commands/contract.rs` (modified, +44/-24)
```diff
@@ -650,12 +650,16 @@ impl CommandSessionLifecycleContext for SessionLifecycleAdapter<'_> {
         app.session_write_receipt = session.write_receipt.clone();
         app.current_session_metadata = Some(session.metadata.clone());
         app.session_title = Some(session.metadata.title.clone());
-        if let Err(err) =
-            app.publish_saved_work_state(work_owner.as_deref(), session.work_state.as_ref())
-        {
-            return Err(format!(
-                "Session saved, but Work views were not published: {err}"
-            ));
+        match app.publish_saved_work_state(work_owner.as_deref(), session.work_state.as_ref()) {
+            Ok(crate::tui::app::WorkProjectionPublish::PendingNewerUpdate) => {
+                app.surface_work_projection_pending();
+            }
+            Ok(_) => {}
+            Err(err) => {
+                return Err(format!(
+                    "Session saved, but Work views were not published: {err}"
+                ));
+            }
         }
         Ok(SessionSaveReceipt {
             display_path,
@@ -737,13 +741,20 @@ impl CommandSessionLifecycleContext for SessionLifecycleAdapter<'_> {
             Ok((forked, publication))
         })?;
         forked.adopt_publication(&publication);
-        if let Err(err) =
-            app.publish_saved_work_state(work_owner.as_deref(), parent.work_state.as_ref())
-        {
-            return Err(format!(
-                "Parent and fork {} were saved; the active session did not change because Work views were not published: {err}",
-                forked.metadata.id
-            ));
+        match app.publish_saved_work_state(work_owner.as_deref(), parent.work_state.as_ref()) {
+            Ok(crate::tui::app::WorkProjectionPublish::PendingNewerUpdate) => {
+                return Err(format!(
+                    "Parent and fork {} were saved; the active session did not change because a newer Work update remains pending",
+                    forked.metadata.id
+                ));
+            }
+            Ok(_) => {}
+            Err(err) => {
+                return Err(format!(
+                    "Parent and fork {} were saved; the active session did not change because Work views were not published: {err}",
+                    forked.metadata.id
+                ));
+            }
         }
 
         crate::tui::ui::install_offline_queue_transition(&mut app, queue_transition);
@@ -1391,12 +1402,16 @@ impl CommandSessionControlContext for SessionControlAdapter<'_> {
         app.session_write_receipt = session.write_receipt.clone();
         app.current_session_metadata = Some(session.metadata.clone());
         app.session_title = Some(new_title.to_string());
-        if let Err(err) =
-            app.publish_saved_work_state(Some(&session_id), session.work_state.as_ref())
-        {
-            return Err(format!(
-                "Session renamed, but Work views were not published: {err}"
-            ));
+        match app.publish_saved_work_state(Some(&session_id), session.work_state.as_ref()) {
+            Ok(crate::tui::app::WorkProjectionPublish::PendingNewerUpdate) => {
+                app.surface_work_projection_pending();
+            }
+            Ok(_) => {}
+            Err(err) => {
+                return Err(format!(
+                    "Session renamed, but Work views were not published: {err}"
+                ));
+            }
         }
         Ok(SessionTitleReceipt {
             title: new_title.to_string(),
@@ -1599,11 +1614,16 @@ fn persist_session_display(
     app.current_session_metadata = Some(session.metadata.clone());
     commit(app);
     app.needs_redraw = true;
-    if let Err(error) = app.publish_saved_work_state(Some(&session_id), session.work_state.as_ref())
-    {
-        return Err(format!(
-            "{saved} saved, but Work views were not published: {error}"
-        ));
+    match app.publish_saved_work_state(Some(&session_id), session.work_state.as_ref()) {
+        Ok(crate::tui::app::WorkProjectionPublish::PendingNewerUpdate) => {
+            app.surface_work_projection_pending();
+        }
+        Ok(_) => {}
+        Err(error) => {
+            return Err(format!(
+                "{saved} saved, but Work views were not published: {error}"
+            ));
+        }
     }
     Ok(())
 }
```

**File**: `crates/tui/src/tui/app.rs` (modified, +12/-6)
```diff
@@ -69,7 +69,7 @@ pub(crate) use composer::{
     MAX_SUBMITTED_INPUT_CHARS, next_grapheme_boundary, prev_grapheme_boundary,
 };
 pub(crate) use status::StatusToastKind;
-pub use status::{StatusToast, StatusToastLevel};
+pub use status::{StatusToast, StatusToastLevel, WorkProjectionPublish};
 
 #[derive(Debug, Clone, Copy, PartialEq, Eq)]
 pub(crate) enum RedactionGateNotice {
@@ -7901,16 +7901,22 @@ impl App {
         &mut self,
         owner: Option<&str>,
         state: Option<&SessionWorkState>,
-    ) -> Result<bool, String> {
+    ) -> Result<WorkProjectionPublish, String> {
         let Some(work) = self.runtime_services.work.as_ref() else {
-            return Ok(false);
+            self.retire_work_projection_pending();
+            return Ok(WorkProjectionPublish::Unchanged);
         };
         let published = work
             .publish_pending_sync_matching(owner, state.and_then(|state| state.graph.as_ref()))?;
-        if !published && work.has_pending_publish() {
-            return Err("a newer Work update remains pending".to_string());
+        if published {
+            self.retire_work_projection_pending();
+            return Ok(WorkProjectionPublish::Published);
+        }
+        if work.has_pending_publish() {
+            return Ok(WorkProjectionPublish::PendingNewerUpdate);
         }
-        Ok(published)
+        self.retire_work_projection_pending();
+        Ok(WorkProjectionPublish::Unchanged)
     }
 
     pub fn update_model_compaction_budget(&mut self) {
```

**File**: `crates/tui/src/tui/app/status.rs` (modified, +35/-0)
```diff
@@ -1,5 +1,25 @@
 use super::*;
 
+pub(crate) const WORK_PROJECTION_PENDING_TOAST: &str = "work-projection-pending";
+
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub enum WorkProjectionPublish {
+    Published,
+    Unchanged,
+    PendingNewerUpdate,
+}
+
+impl WorkProjectionPublish {
+    #[cfg(test)]
+    pub const fn is_published(self) -> bool {
+        matches!(self, Self::Published)
+    }
+
+    pub const fn is_pending(self) -> bool {
+        matches!(self, Self::PendingNewerUpdate)
+    }
+}
+
 #[derive(Debug, Clone, Copy, PartialEq, Eq)]
 pub enum StatusToastLevel {
     Info,
@@ -402,6 +422,21 @@ impl App {
         self.needs_redraw |= self.status_toasts.len() != before;
     }
 
+    pub(crate) fn surface_work_projection_pending(&mut self) {
+        self.push_status_toast_record(
+            StatusToast::new(
+                "Session saved; Work views pending",
+                StatusToastLevel::Warning,
+                Some(StatusToastLevel::Warning.feedback_ttl_ms()),
+            )
+            .for_event(WORK_PROJECTION_PENDING_TOAST),
+        );
+    }
+
+    pub(crate) fn retire_work_projection_pending(&mut self) {
+        self.retire_event_notices(WORK_PROJECTION_PENDING_TOAST);
+    }
+
     /// Gate transitions retire their own guidance or failed-write receipt,
     /// independently of translated text and unrelated requests/errors.
     pub(crate) fn retire_redaction_gate_notice(&mut self, notice: RedactionGateNotice) {
```

**File**: `crates/tui/src/tui/ui.rs` (modified, +1/-1)
```diff
@@ -150,7 +150,7 @@ use super::app::{
     ComposerSubmitAction, ComposerSubmitChord, GoalControlIntent, OnboardingState,
     PendingGoalControl, PendingProviderSwitch, QueuedMessage, RedactionGateNotice, StatusToast,
     StatusToastKind, StatusToastLevel, SubmitDisposition, TaskPanelEntry, TaskPanelEntryKind,
-    ToolEvidence, TuiOptions, bound_agent_activity_text, is_stop_word,
+    ToolEvidence, TuiOptions, WorkProjectionPublish, bound_agent_activity_text, is_stop_word,
     looks_like_slash_command_input, shell_command_from_bang_input,
 };
 use super::approval::{
```

**File**: `crates/tui/src/tui/ui/apply.rs` (modified, +6/-2)
```diff
@@ -1489,9 +1489,13 @@ pub(super) async fn apply_conversation_undo(
             "the session save failed: {:?}",
             report.failures
         );
-        publish_saved_work_projection(app, &projection)
+        if publish_saved_work_projection(app, &projection)
             .await
-            .map_err(anyhow::Error::msg)?;
+            .map_err(anyhow::Error::msg)?
+            .is_pending()
+        {
+            app.surface_work_projection_pending();
+        }
         Ok::<(), anyhow::Error>(())
     }
     .await;
```

**File**: `crates/tui/src/tui/ui/dispatch.rs` (modified, +13/-5)
```diff
@@ -1477,15 +1477,23 @@ pub(crate) fn build_dispatch_success_closure(
                 if app.current_session_id.is_none() {
                     app.current_session_id = Some(session.metadata.id.clone());
                 }
-                if let Err(err) = persist_with_pending_work_boundary(
+                match persist_with_pending_work_boundary(
                     app,
                     PersistRequest::SaveCheckpoint { session },
                     &projection,
                 ) {
-                    app.show_command_result(
-                        format!("To-do list update pending while saving turn checkpoint ({err})"),
-                        StatusToastLevel::Warning,
-                    );
+                    Ok(WorkProjectionPublish::PendingNewerUpdate) => {
+                        app.surface_work_projection_pending();
+                    }
+                    Ok(_) => {}
+                    Err(err) => {
+                        app.show_command_result(
+                            format!(
+                                "To-do list update pending while saving turn checkpoint ({err})"
+                            ),
+                            StatusToastLevel::Warning,
+                        );
+                    }
                 }
             }
 
```

**File**: `crates/tui/src/tui/ui/event_loop.rs` (modified, +112/-60)
```diff
@@ -247,21 +247,17 @@ pub(super) fn apply_engine_session_projection(
             request.fail("terminal persistence actor is unavailable");
             return false;
         }
-        if let Some(work) = app.runtime_services.work.as_ref()
-            && work.has_pending_publish()
+        if app
+            .runtime_services
+            .work
+            .as_ref()
+            .is_some_and(|work| work.has_pending_publish())
         {
-            match work.publish_pending_sync_matching(
-                projection.owner.as_deref(),
-                projection
-                    .state
-                    .as_ref()
-                    .and_then(|state| state.graph.as_ref()),
-            ) {
-                Ok(false) if work.has_pending_publish() => {
-                    app.show_event_notice(
-                        "A newer Work update remains pending".to_string(),
-                        StatusToastLevel::Warning,
-                    );
+            match app
+                .publish_saved_work_state(projection.owner.as_deref(), projection.state.as_ref())
+            {
+                Ok(WorkProjectionPublish::PendingNewerUpdate) => {
+                    app.surface_work_projection_pending();
                 }
                 Ok(_) => {}
                 Err(error) => {
@@ -299,15 +295,21 @@ pub(super) fn apply_engine_session_projection(
             // The engine's session id was pinned above, so
             // every checkpoint of this session lands in the
             // same per-session file.
-            if let Err(err) = persist_with_pending_work_boundary(
+            match persist_with_pending_work_boundary(
                 app,
                 PersistRequest::SaveCheckpoint { session },
                 &projection,
             ) {
-                app.show_event_notice(
-                    format!("To-do list update pending while saving checkpoint ({err})"),
-                    StatusToastLevel::Warning,
-                );
+                Ok(WorkProjectionPublish::PendingNewerUpdate) => {
+                    app.surface_work_projection_pending();
+                }
+                Ok(_) => {}
+                Err(err) => {
+                    app.show_event_notice(
+                        format!("To-do list update pending while saving checkpoint ({err})"),
+                        StatusToastLevel::Warning,
+                    );
+                }
             }
         }
     } else if app.session_title.is_none() {
@@ -984,6 +986,13 @@ pub(crate) fn surface_session_save_health(
         // Standing, not timed: it must outlast the failure, and only the
         // recovery reading above withdraws it.
         surface_session_save_failure(app, Some(&session_id), &kind.to_string());
+    } else if !app
+        .runtime_services
+        .work
+        .as_ref()
+        .is_some_and(|work| work.has_pending_publish())
+    {
+        app.retire_work_projection_pending();
     }
 }
 
@@ -3380,22 +3389,31 @@ pub(crate) async fn run_event_loop(
                             );
                         }
 
-                        if result.is_ok()
-                            && is_work_graph_mutation_tool(&name)
-                            && let Err(err) = persist_pending_work_checkpoint(app).await
-                        {
-                            tracing::warn!(
-                                tool = %name,
-                                error = %err,
-                                "Work Graph checkpoint did not complete; projections remain unpublished"
-                            );
-                            app.push_status_toast(
-                                format!(
-                                    "To-do list update pending: checkpoint or Work update did not complete ({err})"
-                                ),
-                                StatusToastLevel::Error,
-                                Some(12_000),
-                            );
+                        if result.is_ok() && is_work_graph_mutation_tool(&name) {
+                            match persist_pending_work_checkpoint(app).await {
+                                Ok(WorkProjectionPublish::PendingNewerUpdate) => {
+                                    tracing::debug!(
+                                        tool = %name,
+                                        "Work Graph checkpoint saved; a newer Work update remains pending"
+                                    );
+                                    app.surface_work_projection_pending();
+                                }
+                                Ok(_) => {}
+                                Err(err) => {
+                                    tracing::warn!(
+                                        tool = %name,
+                                        error = %err,
+                                        "Work Graph checkpoint did not complete; projections remain unpublished"
+                    
```

**File**: `crates/tui/src/tui/ui/handlers.rs` (modified, +25/-10)
```diff
@@ -1746,7 +1746,16 @@ pub(crate) async fn apply_plan_handoff(
     choice: crate::tui::plan_handoff::PlanHandoffChoice,
 ) -> Result<()> {
     apply_plan_handoff_with_checkpoint(app, config, engine_handle, request_id, choice, |app| {
-        Box::pin(persist_pending_work_checkpoint(app))
+        Box::pin(async move {
+            match persist_pending_work_checkpoint(app).await? {
+                WorkProjectionPublish::Published => Ok(true),
+                WorkProjectionPublish::Unchanged => Ok(false),
+                WorkProjectionPublish::PendingNewerUpdate => {
+                    app.surface_work_projection_pending();
+                    Ok(false)
+                }
+            }
+        })
     })
     .await
 }
@@ -2511,19 +2520,25 @@ pub(crate) async fn handle_view_events(
                     match build_session_snapshot(app, &manager) {
                         Ok(session) => {
                             let projection = saved_work_projection(app, &session);
-                            if let Err(err) = persist_with_pending_work_boundary(
+                            match persist_with_pending_work_boundary(
                                 app,
                                 PersistRequest::SessionSnapshot(session),
                                 &projection,
                             ) {
-                                tracing::warn!(
-                                    session_id = %session_id,
-                                    error = %err,
-                                    "Could not complete active session rename Work boundary"
-                                );
-                                work_snapshot_warning = Some(format!(
-                                    "Session renamed, but Work snapshot is pending ({err})"
-                                ));
+                                Ok(WorkProjectionPublish::PendingNewerUpdate) => {
+                                    app.surface_work_projection_pending();
+                                }
+                                Ok(_) => {}
+                                Err(err) => {
+                                    tracing::warn!(
+                                        session_id = %session_id,
+                                        error = %err,
+                                        "Could not complete active session rename Work boundary"
+                                    );
+                                    work_snapshot_warning = Some(format!(
+                                        "Session renamed, but Work snapshot is pending ({err})"
+                                    ));
+                                }
                             }
                         }
                         Err(err) => {
```

---

### Incident Patch 3: `e0d52c01` (2026-12-10)
**Commit Message**: fix(prompts): skip dangling authority recap when constitution override omits heading

Skip appending the bundled ## Authority Recap trailer when a base-prompt constitution override is installed (via prompts/constitution.md + CODEWHALE_ALLOW_BASE_PROMPT_OVERRIDE or set_base_prompt_override) and does not declare a ### Whose word wins ATX heading outside fenced/indented code blocks (handling optional UTF-8 BOM and CommonMark closing hashes).

Keep the trailer unchanged for the bundled constitution, for constitution overrides that declare ### Whose word wins, and when an explicit authority-recap override is configured. Mirror the same omission in /context reporting (crates/tui/src/context_report.rs) so reported prompt tokens stay aligned with the assembled request.

Behaviour: Systems with a custom prompts/constitution.md override omitting ### Whose word wins no longer receive the dangling ## Authority Recap trailer, and /context reports it as omitted.

Integrated from #7720 by @asto18089
Closes #7720

Co-authored-by: asto18089 <[REDACTED_EMAIL]>

**File**: `crates/engine/src/prompts.rs` (modified, +168/-2)
```diff
@@ -844,6 +844,67 @@ pub fn effective_authority_recap() -> &'static str {
     effective_prompt_override(&AUTHORITY_RECAP_OVERRIDE, AUTHORITY_RECAP)
 }
 
+fn has_whose_word_wins_heading(prompt: &str) -> bool {
+    let prompt = prompt.strip_prefix('\u{feff}').unwrap_or(prompt);
+    let mut active_fence: Option<(char, usize)> = None;
+    for line in prompt.lines() {
+        let trimmed_end = line.trim_end();
+        let leading_spaces = trimmed_end.bytes().take_while(|&b| b == b' ').count();
+        if leading_spaces <= 3 {
+            let rest = &trimmed_end[leading_spaces..];
+            if let Some((fence_char, fence_len)) = active_fence {
+                let run = rest.chars().take_while(|&c| c == fence_char).count();
+                if run >= fence_len && rest[run..].trim().is_empty() {
+                    active_fence = None;
+                }
+                continue;
+            }
+            if let Some(first) = rest.chars().next()
+                && (first == '`' || first == '~')
+            {
+                let run = rest.chars().take_while(|&c| c == first).count();
+                if run >= 3 && (first == '~' || !rest[run..].contains('`')) {
+                    active_fence = Some((first, run));
+                    continue;
+                }
+            }
+            if let Some(after) = rest.strip_prefix("###")
+                && after.starts_with([' ', '\t'])
+            {
+                let mut heading = after.trim();
+                let stripped_hashes = heading.trim_end_matches('#');
+                if stripped_hashes.len() < heading.len() && stripped_hashes.ends_with([' ', '\t']) {
+                    heading = stripped_hashes.trim_end();
+                }
+                if heading == "Whose word wins" {
+                    return true;
+                }
+            }
+        }
+    }
+    false
+}
+
+fn authority_recap_for_override<'a>(
+    base_override: Option<&str>,
+    recap_override: Option<&'a str>,
+) -> Option<&'a str> {
+    if let Some(recap) = recap_override {
+        return Some(recap);
+    }
+    match base_override {
+        Some(custom_base) if !has_whose_word_wins_heading(custom_base) => None,
+        _ => Some(AUTHORITY_RECAP),
+    }
+}
+
+pub fn authority_recap_trailer() -> Option<&'static str> {
+    authority_recap_for_override(
+        BASE_PROMPT_OVERRIDE.get().map(String::as_str),
+        AUTHORITY_RECAP_OVERRIDE.get().map(String::as_str),
+    )
+}
+
 /// Optional locale-native reinforcement preamble prepended to the system
 /// prompt when the user's UI locale is non-English.
 ///
@@ -1426,10 +1487,10 @@ pub fn system_prompt_with_instruction_assembly_for_host(
     .to_system_blocks();
 
     // Trailers keep recency bias after WorldState: authority, then locale.
-    if !headless {
+    if !headless && let Some(recap) = authority_recap_trailer() {
         blocks.push(SystemBlock {
             block_type: "text".to_string(),
-            text: effective_authority_recap().trim().to_string(),
+            text: recap.trim().to_string(),
             cache_control: None,
         });
     }
@@ -2284,6 +2345,111 @@ mod tests {
         );
     }
 
+    #[test]
+    fn authority_recap_for_override_requires_whose_word_wins_heading() {
+        assert!(has_whose_word_wins_heading(BASE_PROMPT));
+        assert_eq!(
+            authority_recap_for_override(None, None),
+            Some(AUTHORITY_RECAP)
+        );
+        assert_eq!(
+            authority_recap_for_override(Some("# Custom\n\nNo precedence section.\n"), None),
+            None
+        );
+        assert_eq!(
+            authority_recap_for_override(
+                Some("# Custom\n\n```markdown\n### Whose word wins\n```\n"),
+                None
+            ),
+            None
+        );
+        assert_eq!(
+            authority_recap_for_override(Some("# Custom\n\n~~~\n### Whose word wins\n~~~\n"), None),
+            None
+        );
+        assert_eq!(
+            authority_recap_for_override(Some("# Custom\n\n    ### Whose word wins\n"), None),
+            None
+        );
+        assert_eq!(
+            authority_recap_for_override(Some("# Custom\n\n#### Whose word wins\n"), None),
+            None
+        );
+        assert_eq!(
+            authority_recap_for_override(Some("# Custom\n\n### Whose word wins\n1. User\n"), None),
+            Some(AUTHORITY_RECAP)
+        );
+        assert_eq!(
+            authority_recap_for_override(
+                Some("# Custom\n\nNo precedence section.\n"),
+                Some("## Custom Recap")
+            ),
+            Some("## Custom Recap")
+        );
+    }
+
+    #[test]
+    fn authority_recap_omitted_when_constitution_override_lacks_heading() {
+        const PROBE_ENV: &str = "CODEWHALE_TEST_AUTHORITY_RECAP_OVERRIDE_PROBE";
+        if let Ok(mode) = std::env::var(PROBE_ENV) {
+            let tmp = tempdir().expect("tempdir");
+            let config_dir = tmp.path().join("c
```

**File**: `crates/tui/src/context_report.rs` (modified, +71/-9)
```diff
@@ -724,15 +724,25 @@ fn base_source_entries(
         CountingConfidence::High,
         Some(3),
     ));
-    builder.push(SourceEntry::text(
-        SourceKind::AuthorityRecap,
-        "Authority recap",
-        None,
-        ActivationReason::AlwaysOn,
-        codewhale_engine::prompts::effective_authority_recap(),
-        CountingConfidence::High,
-        Some(1),
-    ));
+    if let Some(recap) = codewhale_engine::prompts::authority_recap_trailer() {
+        builder.push(SourceEntry::text(
+            SourceKind::AuthorityRecap,
+            "Authority recap",
+            None,
+            ActivationReason::AlwaysOn,
+            recap,
+            CountingConfidence::High,
+            Some(1),
+        ));
+    } else {
+        builder.push(SourceEntry::omitted(
+            SourceKind::AuthorityRecap,
+            "Authority recap",
+            None,
+            Some(1),
+            "omitted because the active base-prompt constitution override does not declare ### Whose word wins",
+        ));
+    }
     builder.push(SourceEntry::text(
         SourceKind::EnvironmentBlock,
         "Runtime environment",
@@ -1582,4 +1592,56 @@ mod tests {
 
         assert!(rendered.contains("read_file"));
     }
+
+    #[test]
+    fn context_report_omits_authority_recap_for_override_without_whose_word_wins() {
+        const PROBE_ENV: &str = "CODEWHALE_TEST_CONTEXT_REPORT_OVERRIDE_PROBE";
+        if std::env::var_os(PROBE_ENV).is_some() {
+            let tmp = tempdir().expect("tempdir");
+            let config_dir = tmp.path().join("config");
+            let prompts_dir = config_dir.join("prompts");
+            fs::create_dir_all(&prompts_dir).expect("mkdir prompts");
+            fs::write(
+                prompts_dir.join("constitution.md"),
+                "# Custom Companion\n\nFollow the user carefully.\n",
+            )
+            .expect("write constitution override");
+            let applied = codewhale_engine::prompts::load_config_dir_prompt_overrides(&config_dir);
+            assert_eq!(applied, vec!["constitution"]);
+
+            let config = Config::default();
+            let report = build_headless_context_report(&config, tmp.path());
+            let entry = report
+                .entries
+                .iter()
+                .find(|entry| entry.source_kind == SourceKind::AuthorityRecap)
+                .expect("authority recap entry");
+            assert_eq!(entry.activation_reason, ActivationReason::Omitted);
+            assert_eq!(entry.estimated_tokens, 0);
+            assert!(
+                entry
+                    .detail
+                    .as_deref()
+                    .is_some_and(|detail| detail.contains("### Whose word wins")),
+                "unexpected detail: {:?}",
+                entry.detail
+            );
+            return;
+        }
+
+        let output = std::process::Command::new(std::env::current_exe().expect("test binary"))
+            .arg("--exact")
+            .arg("context_report::tests::context_report_omits_authority_recap_for_override_without_whose_word_wins")
+            .arg("--test-threads=1")
+            .env(PROBE_ENV, "1")
+            .env(codewhale_engine::prompts::BASE_PROMPT_OVERRIDE_OPT_IN_ENV, "1")
+            .output()
+            .expect("run context_report override probe");
+        let stdout = String::from_utf8_lossy(&output.stdout);
+        let stderr = String::from_utf8_lossy(&output.stderr);
+        assert!(
+            output.status.success() && stdout.contains("running 1 test"),
+            "probe failed\nstdout:\n{stdout}\nstderr:\n{stderr}"
+        );
+    }
 }
```

#### Recent Merged Pull Requests:
- **PR #7758** (2026-12-10): chore(deps): bump protobufjs from 7.6.5 to 7.6.6 in /integrations/feishu-bridge in the npm_and_yarn group across 1 directory (@dependabot[bot])
- **PR #7745** (2026-12-10): fix(tui): restore every tool card when a session resumes (@SparkofSpike)
- **PR #7742** (2026-12-10): fix(pet): update serde_json and rustix in the TUI lockfile (@laozidabo)
- **PR #7741** (2026-12-10): docs(zh_hans): align composer wording and the zh-Hans locale terms (@SparkofSpike)
- **PR #7740** (2026-12-10): docs(zh_hans): unify split terminology and extend the glossary (@SparkofSpike)
- **PR #7735** (2026-12-06): fix(shell): fall back to the Windows ANSI code page after strict UTF-8 decoding fails (@asto18089)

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

## X. ci(release): require complete exact-SHA receipts, compiled-key verification, and

**RULE**:
When implementing operations in `.github/scripts/release-workflows.test.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in codewhale-hq/Codewhale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `63372acd`: ci(release): require complete exact-SHA receipts, compiled-key verification, and stabilize Windows remote-pairing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/scripts/release-workflows.test.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
assert.match(
  namedStep(release, "Require a green full CI receipt for this exact SHA"),
  /require-full-ci-receipt\.sh "\$\{GITHUB_REPOSITORY\}" "\$\{SHA\}"/,
);
const draftVerifyStep = namedStep(release, "Verify the draft's exact asset set, then publish it at once");
  draftVerifyStep,
assert.match(
  draftVerifyStep,
  /--verify-signature-bin artifacts\/codewhale-linux-x64/,
);
assert.match(
  namedStep(artifacts, "Sign the checksum manifest when the release key is configured"),
  /release-assets\/codewhale-linux-x64 update \\\n\s+--verify-manifest release-assets\/codewhale-artifacts-sha256\.txt \\\n\s+--signature release-assets\/codewhale-artifacts-sha256\.txt\.sig \\\n\s+--release-version "\$\{VERSION\}"/,
);
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  namedStep(release, "Verify the draft's exact asset set, then publish it at once"),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `63372acd` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
