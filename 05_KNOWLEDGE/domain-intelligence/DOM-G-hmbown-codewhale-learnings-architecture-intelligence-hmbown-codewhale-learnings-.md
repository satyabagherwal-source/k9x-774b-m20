# Domain G — Architecture Intelligence: Architecture Intelligence: hmbown-codewhale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hmbown-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T02:24:54.720Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hmbown-codewhale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hmbown-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T02:24:54.720Z`  
> **Learning ID**: `LEARN-EVO-hmbown-codewhale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from hmbown-codewhale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hmbown-codewhale-learnings.md`  
> **Source**: github ([https://github.com/Hmbown/Codewhale](https://github.com/Hmbown/Codewhale))  
> **Source Version**: `c5a140af`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T02:24:41.554Z  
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
> **Harvest Timestamp**: 2026-12-05T02:24:41.548Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `codewhale-hq/Codewhale`
- **Description**: Open-source Rust coding agent for terminal, web, and desktop. Any model, multi-agent fleets, MCP & plugins, OS sandboxing, and session receipts.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 41211 stars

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

### Incident Patch 1: `c5a140af` (2026-12-04)
**Commit Message**: fix(engine): resolve integration review bugs in wake sweeper, thread origin, and test goldens

Fix six issues caught by running the full 21,312-test workspace suite across
all 12 integrated 0.10.5 Engine lanes:
- Downgrade turn_accounting_origins in RuntimeThreadManager::weak_wake_manager
  and probe SQLite pending wake mail before upgrading weak() in
  spawn_agent_mail_wake_sweeper so idle background sweeps never pin
  _process_owner_lock across synchronous RuntimeThreadManager drop.
- Mark CreateThreadRequest.origin #[serde(skip_deserializing)] so untrusted
  HTTP POST /v1/threads payloads cannot forge automation origin, keep user
  conversation and forked thread origin as None (preserving parent_edge_kind
  = Fork for ThreadGraphNodeKind::from_thread).
- Use the explicit Google OpenAI-compatible base URL in client::chat OpenAI
  thought-signature and parallel tool-call tests after L5 moved
  DEFAULT_GOOGLE_BASE_URL to native generate-content.
- Align active_session_owns_every_roster_and_control_resolution with L12
  immediate next-step parent-message delivery (woke=true, queue_depth=0).
- Update TUI plugin list and ExtensionsView tests for default-on bundled
  agent-teams, and r

**File**: `crates/engine/src/client/chat.rs` (modified, +3/-3)
```diff
@@ -8798,9 +8798,9 @@ mod google_thought_signature_tests {
     use super::*;
 
     // ── Google thought signatures (#v0.9.8 Google backend) ──────────────
-    use codewhale_config::descriptors::defaults::{
-        DEFAULT_GOOGLE_BASE_URL, DEFAULT_OPENAI_BASE_URL,
-    };
+    use codewhale_config::descriptors::defaults::DEFAULT_OPENAI_BASE_URL;
+    const DEFAULT_GOOGLE_BASE_URL: &str =
+        "https://generativelanguage.googleapis.com/v1beta/openai/";
 
     /// One signed tool turn. `paired` false is the restart shape: the process
     /// died between the tool call and its result, so the terminal
```

**File**: `crates/engine/src/client/chat/tests/stream_decoder.rs` (modified, +1/-1)
```diff
@@ -5,7 +5,7 @@
 //! directly to verify each "class of stream failure" the engine relies on.
 use super::*;
 use crate::client::wire::{SseLineDecoder, SseLineError};
-use codewhale_config::descriptors::defaults::DEFAULT_GOOGLE_BASE_URL;
+const DEFAULT_GOOGLE_BASE_URL: &str = "https://generativelanguage.googleapis.com/v1beta/openai/";
 use codewhale_models::{ContentBlockStart, Delta, StreamEvent};
 
 /// Decode a raw SSE-data JSON chunk into our internal events, mirroring
```

**File**: `crates/engine/src/runtime_threads/manager.rs` (modified, +34/-6)
```diff
@@ -1660,7 +1660,7 @@ pub struct CreateThreadRequest {
     pub parent_edge_kind: Option<super::ThreadEdgeKind>,
     #[serde(default, skip_serializing_if = "Option::is_none")]
     pub run_id: Option<String>,
-    #[serde(default, skip_serializing_if = "Option::is_none")]
+    #[serde(default, skip_deserializing, skip_serializing_if = "Option::is_none")]
     pub origin: Option<ThreadOrigin>,
     #[serde(default, skip_serializing_if = "Option::is_none")]
     pub executor: Option<CreateThreadExecutor>,
@@ -7692,6 +7692,8 @@ impl RuntimeThreadManager {
             return;
         };
         let weak = self.weak_wake_manager();
+        let store = self.store.clone();
+        let owner_id = self.store.owner_id.clone();
         let cancel = self.cancel_token.clone();
         let stop = self.event_pump_stop.clone();
         handle.spawn(async move {
@@ -7702,6 +7704,31 @@ impl RuntimeThreadManager {
                     _ = stop.cancelled() => break,
                     _ = tokio::time::sleep(Self::AGENT_MAIL_WAKE_SWEEP_INTERVAL) => {}
                 }
+                if cancel.is_cancelled() || stop.is_cancelled() {
+                    break;
+                }
+                let probe_store = store.clone();
+                let probe_owner = owner_id.clone();
+                let pending = tokio::task::spawn_blocking(move || {
+                    probe_store
+                        .mail_store
+                        .list_pending_wake_thread_ids(&probe_owner)
+                })
+                .await;
+                let has_pending = match pending {
+                    Ok(Ok(ids)) => !ids.is_empty(),
+                    Ok(Err(error)) => {
+                        tracing::warn!(%error, "Agent Mail wake sweeper probe failed");
+                        false
+                    }
+                    Err(error) => {
+                        tracing::warn!(%error, "Agent Mail wake sweeper probe panicked");
+                        false
+                    }
+                };
+                if !has_pending || cancel.is_cancelled() || stop.is_cancelled() {
+                    continue;
+                }
                 let Some(manager) = weak() else {
                     break;
                 };
@@ -8001,7 +8028,7 @@ impl RuntimeThreadManager {
         let config_admission = self.config_admission.clone();
         let engine_load = self.engine_load.clone();
         let shutdown_drain = self.shutdown_drain.clone();
-        let turn_accounting_origins = self.turn_accounting_origins.clone();
+        let weak_turn_accounting_origins = Arc::downgrade(&self.turn_accounting_origins);
         let engine_workers = self.engine_workers.clone();
         let subagent_manager = self.subagent_manager.clone();
         let turn_monitors = self.turn_monitors.clone();
@@ -8054,6 +8081,7 @@ impl RuntimeThreadManager {
             let process_owner_lock = weak_process_owner_lock.upgrade()?;
             let event_pump_owner = weak_event_pump_owner.upgrade()?;
             let active = weak_active.upgrade()?;
+            let turn_accounting_origins = weak_turn_accounting_origins.upgrade()?;
             Some(RuntimeThreadManager {
                 host_profile,
                 owner_surface_attached,
@@ -8085,7 +8113,7 @@ impl RuntimeThreadManager {
                 task_execution_lease: task_execution_lease.clone(),
                 automations: automations.clone(),
                 pending_approvals: pending_approvals.clone(),
-                turn_accounting_origins: turn_accounting_origins.clone(),
+                turn_accounting_origins,
                 grants: grants.clone(),
                 auto_review_blocks: auto_review_blocks.clone(),
                 provider_health: provider_health.clone(),
@@ -9279,7 +9307,7 @@ impl RuntimeThreadManager {
         };
         let disallowed_tools = crate::task_manager::normalize_deny_rules(req.disallowed_tools);
         let mut thread = ThreadRecord {
-            origin: origin.or(req.origin).or(Some(ThreadOrigin::Conversation)),
+            origin: origin.or(req.origin),
             schema_version: super::required_thread_schema_version(
                 &disallowed_tools,
                 child_posture.is_some() || req.whale_id.is_some(),
@@ -12945,7 +12973,7 @@ impl RuntimeThreadManager {
         forked.archived = false;
         forked.last_read = None;
         forked.parent_thread_id = Some(source.id.clone());
-        forked.origin = Some(ThreadOrigin::Fork);
+        forked.origin = None;
         forked.parent_edge_kind = Some(super::ThreadEdgeKind::Fork);
 
         let (source_turns, mut items_by_turn) = {
@@ -13615,7 +13643,7 @@ impl RuntimeThreadManager {
         forked.archived = false;
         forked.last_read = None;
         forked.parent_thread_id = Some(source.id.clone());
-        forked.origin = Some(ThreadOrigin::Fork);
+        forked.origin = None;
         forked.parent_edge_kind = Some(super::ThreadEdgeKi
```

**File**: `crates/engine/src/runtime_threads/thread_graph.rs` (modified, +1/-0)
```diff
@@ -26,6 +26,7 @@ impl ThreadGraphNodeKind {
             Some(ThreadOrigin::FleetCoordinator) => Self::FleetCoordinator,
             Some(ThreadOrigin::FleetWorker) => Self::FleetWorker,
             Some(ThreadOrigin::Subagent) => Self::Subagent,
+            None if thread.parent_edge_kind == Some(ThreadEdgeKind::Fork) => Self::Fork,
             None => Self::Unknown,
         }
     }
```

**File**: `crates/engine/src/tools/subagent/tests.rs` (modified, +4/-2)
```diff
@@ -16989,14 +16989,16 @@ fn active_session_owns_every_roster_and_control_resolution() {
         "a child must not cancel a sibling even within the same session"
     );
 
-    manager
+    let receipt = manager
         .queue_running_parent_message_for_session(
             "session-a",
             &agent_a,
             "same-session message".to_string(),
         )
         .expect("same-session message");
-    assert_eq!(manager.queued_mail_depth(&agent_a), Some(1));
+    assert!(receipt.woke);
+    assert_eq!(receipt.queue_depth, 0);
+    assert_eq!(manager.queued_mail_depth(&agent_a), None);
     manager
         .cancel_agent_for_session("session-a", &agent_a)
         .expect("same-session cancel");
```

**File**: `crates/tui/src/commands/groups/plugins/tests.rs` (modified, +2/-1)
```diff
@@ -224,7 +224,8 @@ fn list_show_validate_are_read_only_and_label_legacy_tools() {
     let list = plugins_with_kimi_home_override(&mut app, Some("list"), None)
         .message
         .unwrap();
-    assert!(list.contains("Plugin bundles (1)"), "{list}");
+    assert!(list.contains("Plugin bundles (2)"), "{list}");
+    assert!(list.contains(r"agent\-teams"), "{list}");
     assert!(list.contains("workspace · not-reviewed"), "{list}");
     assert!(list.contains("disabled"));
     assert!(list.contains("Legacy plugin tools (1)"));
```

**File**: `crates/tui/src/tui/views/extensions.rs` (modified, +12/-1)
```diff
@@ -3415,10 +3415,21 @@ mod tests {
             registry,
         );
         let mut view = ExtensionsView::new(&app, ExtensionsTab::Plugins);
+        assert_eq!(
+            view.selected_item().map(|item| item.label.as_str()),
+            Some("agent-teams"),
+            "the Plugins tab lists the bundled Agent Teams plugin first"
+        );
+        for _ in 0..4 {
+            if view.selected_item().map(|item| item.label.as_str()) == Some("computer-use") {
+                break;
+            }
+            let _ = view.handle_key(KeyEvent::new(KeyCode::Down, KeyModifiers::NONE));
+        }
         assert_eq!(
             view.selected_item().map(|item| item.label.as_str()),
             Some("computer-use"),
-            "the Plugins tab opens on the installed row"
+            "navigating down selects the installed row"
         );
         let action = view.handle_key(KeyEvent::new(KeyCode::Char(' '), KeyModifiers::NONE));
         assert!(
```

**File**: `crates/tui/tests/fixtures/conformance/prompt/plan_mode.golden.json` (modified, +4/-5)
```diff
@@ -2,11 +2,10 @@
   "system_sha256": "69ac88e47bff0e07755266896860ad396110c87a4b2cbf3255b5b1dd50379cdb",
   "system_bytes": 5977,
   "system_blocks": 4,
-  "tools_sha256": "e5d8dbde2d7a65b1579b11ed6a7e6c23fcacfa91953ec28312c613c4e81eec65",
-  "tools_bytes": 14189,
-  "tool_count": 12,
+  "tools_sha256": "03fbfcf79f8f48e6a88c6afc8f97c353acefe27f4daaec6d1191319d13f271fa",
+  "tools_bytes": 10964,
+  "tool_count": 11,
   "tool_names": [
-    "bash",
     "create_goal",
     "edit",
     "file_search",
@@ -19,7 +18,7 @@
     "write",
     "execute_tools"
   ],
-  "prefix_sha256": "1df04a091c5fe8eda468684dd1c3c9afeb50d39025eaf9a284f76f47ccead2bc",
+  "prefix_sha256": "b8653b525b8d7359f288dd7772b2e7c3b1614df8bce7592796b65c59596cca1d",
   "masks": [
     "<WORKSPACE>",
     "<HOME>",
```

---

### Incident Patch 2: `8ceb9887` (2026-12-04)
**Commit Message**: feat(tui): add plain-click links, multi-click selection, and target-aware context menu

Add double/triple-click transcript selection (full LineLink or token on
double-click, line content on triple-click), plain left-click link
dispatch with drag/modifier guards and symlink re-verification, and a
column-accurate target-aware right-click context menu for workspace
files, directories, URLs, selections, and fenced code blocks while
keeping Paste primary in composer and empty space.

Tests:
- codewhale-tui mouse_ui: 56 passed, 0 failed
- codewhale-tui context_menu::tests: 12 passed, 0 failed
Mutations:
- multi-file column lookup bypass: 0/1 passed (failed as expected)
- plain-click dispatch bypass: 0/1 passed (failed as expected)
Gates: fmt, clippy (4 crates), sync-changelog, check-facts, check-runtime-routes (271 paths) PASS.

Co-Authored-By: Gemini 4 <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -21,6 +21,7 @@ Codewhale v0.10.5 introduces the unified Agent Board (`/dashboard`), saved Plan
 - Before the first web search that would go to a third-party search service, an interactive session asks once: choose the provider agents use, or turn search off. The choice is saved as `[search] third_party` (`ask`, `on` or `off`); existing search setups count as on, and unattended runs never ask.
 - `agent action=message` now reaches a running worker: the note is applied at the worker's next step without interrupting it, and the receipt says `delivered: "next_step"`. Previously the note sat queued until a later follow-up. A worker whose input channel has closed still gets the note queued.
 - `agent action=peek` on one worker now shows its real recent work: the last 12 tool calls with input and result previews and error flags, its latest assistant text, and a work summary with per-tool counts, edit calls and last activity time. Oldest calls are dropped first to fit the peek budget, and a missing or unreadable transcript is reported without failing the peek.
+- Inline code paths, directories, and URLs in settled TUI transcript messages link to their workspace-verified targets on hover, plain left-click, double/triple-click selection, and target-aware right-click context menus.
 - The `speech` tool can generate audio on the active MiniMax connection's standard `/v1` route. It defaults to `speech-2.8-hd` and WAV, accepts a MiniMax voice ID, and also writes MP3, FLAC or PCM. A provider error shows MiniMax's own message and leaves an existing output file untouched. Text whose WAV, PCM or FLAC audio could pass the 128 MiB response limit (about 10 KB of UTF-8, roughly 3,500 Chinese characters) is refused before it is sent; MP3 allows about four times as much. Thanks [@octo-patch](https://github.com/octo-patch) ([#7675](https://github.com/codewhale-hq/Codewhale/pull/7675)).
 - Configure All, Selected, or None for a named connection’s worker models. Fleet and session children check the same saved pool before dispatching. Fleet pins the admitted provider and model when starting or restoring a governed worker.
 
```

**File**: `crates/localization/locales/ca.json` (modified, +9/-0)
```diff
@@ -1113,6 +1113,15 @@
   "CtxMenuCopyMessage": "Copia el missatge",
   "CtxMenuCopyMessageDesc": "escriu la cel·la de transcripció clicada",
   "CtxMenuOpenInEditor": "Obre a l'editor",
+  "CtxMenuOpenLink": "Obre l'enllaç",
+  "CtxMenuCopyLink": "Copia l'enllaç",
+  "CtxMenuOpenFolder": "Obre la carpeta",
+  "CtxMenuRevealInFinder": "Mostra al Finder",
+  "CtxMenuRevealInFileManager": "Mostra al gestor de fitxers",
+  "CtxMenuCopyPath": "Copia el camí",
+  "CtxMenuCopyCode": "Copia el codi",
+  "CtxMenuLinkOpened": "S'ha obert {target}",
+  "CtxMenuOpenFailed": "No s'ha pogut obrir {target}: {error}",
   "CtxMenuShowCell": "Mostra la cel·la",
   "CtxMenuShowCellDesc": "desamaga aquesta cel·la de transcripció",
   "CtxMenuHideCell": "Amaga la cel·la",
```

**File**: `crates/localization/locales/de.json` (modified, +9/-0)
```diff
@@ -1113,6 +1113,15 @@
   "CtxMenuCopyMessage": "Nachricht kopieren",
   "CtxMenuCopyMessageDesc": "angeklickte Transkriptzelle kopieren",
   "CtxMenuOpenInEditor": "Im Editor öffnen",
+  "CtxMenuOpenLink": "Link öffnen",
+  "CtxMenuCopyLink": "Link kopieren",
+  "CtxMenuOpenFolder": "Ordner öffnen",
+  "CtxMenuRevealInFinder": "Im Finder anzeigen",
+  "CtxMenuRevealInFileManager": "Im Dateimanager anzeigen",
+  "CtxMenuCopyPath": "Pfad kopieren",
+  "CtxMenuCopyCode": "Code kopieren",
+  "CtxMenuLinkOpened": "{target} geöffnet",
+  "CtxMenuOpenFailed": "{target} konnte nicht geöffnet werden: {error}",
   "CtxMenuShowCell": "Zelle einblenden",
   "CtxMenuShowCellDesc": "diese Transkriptzelle einblenden",
   "CtxMenuHideCell": "Zelle ausblenden",
```

**File**: `crates/localization/locales/en.json` (modified, +9/-0)
```diff
@@ -1132,6 +1132,15 @@
   "CtxMenuCopyMessage": "Copy message",
   "CtxMenuCopyMessageDesc": "write clicked transcript cell",
   "CtxMenuOpenInEditor": "Open in editor",
+  "CtxMenuOpenLink": "Open link",
+  "CtxMenuCopyLink": "Copy link",
+  "CtxMenuOpenFolder": "Open folder",
+  "CtxMenuRevealInFinder": "Reveal in Finder",
+  "CtxMenuRevealInFileManager": "Reveal in file manager",
+  "CtxMenuCopyPath": "Copy path",
+  "CtxMenuCopyCode": "Copy code",
+  "CtxMenuLinkOpened": "Opened {target}",
+  "CtxMenuOpenFailed": "Could not open {target}: {error}",
   "CtxMenuShowCell": "Show cell",
   "CtxMenuShowCellDesc": "unhide this transcript cell",
   "CtxMenuHideCell": "Hide cell",
```

**File**: `crates/localization/locales/es-419.json` (modified, +9/-0)
```diff
@@ -1132,6 +1132,15 @@
   "CtxMenuCopyMessage": "Copiar mensaje",
   "CtxMenuCopyMessageDesc": "copiar celda de transcripción seleccionada",
   "CtxMenuOpenInEditor": "Abrir en editor",
+  "CtxMenuOpenLink": "Abrir enlace",
+  "CtxMenuCopyLink": "Copiar enlace",
+  "CtxMenuOpenFolder": "Abrir carpeta",
+  "CtxMenuRevealInFinder": "Mostrar en Finder",
+  "CtxMenuRevealInFileManager": "Mostrar en el gestor de archivos",
+  "CtxMenuCopyPath": "Copiar ruta",
+  "CtxMenuCopyCode": "Copiar código",
+  "CtxMenuLinkOpened": "Se abrió {target}",
+  "CtxMenuOpenFailed": "No se pudo abrir {target}: {error}",
   "CtxMenuShowCell": "Mostrar celda",
   "CtxMenuShowCellDesc": "volver a mostrar esta celda de transcripción",
   "CtxMenuHideCell": "Ocultar celda",
```

**File**: `crates/localization/locales/fr.json` (modified, +9/-0)
```diff
@@ -1113,6 +1113,15 @@
   "CtxMenuCopyMessage": "Copier le message",
   "CtxMenuCopyMessageDesc": "copier la cellule de transcription cliquée",
   "CtxMenuOpenInEditor": "Ouvrir dans l'éditeur",
+  "CtxMenuOpenLink": "Ouvrir le lien",
+  "CtxMenuCopyLink": "Copier le lien",
+  "CtxMenuOpenFolder": "Ouvrir le dossier",
+  "CtxMenuRevealInFinder": "Afficher dans le Finder",
+  "CtxMenuRevealInFileManager": "Afficher dans le gestionnaire de fichiers",
+  "CtxMenuCopyPath": "Copier le chemin",
+  "CtxMenuCopyCode": "Copier le code",
+  "CtxMenuLinkOpened": "Ouvert : {target}",
+  "CtxMenuOpenFailed": "Impossible d'ouvrir {target} : {error}",
   "CtxMenuShowCell": "Afficher la cellule",
   "CtxMenuShowCellDesc": "réafficher cette cellule de transcription",
   "CtxMenuHideCell": "Masquer la cellule",
```

**File**: `crates/localization/locales/hi.json` (modified, +9/-0)
```diff
@@ -1113,6 +1113,15 @@
   "CtxMenuCopyMessage": "संदेश कॉपी करें",
   "CtxMenuCopyMessageDesc": "क्लिक किया ट्रांसक्रिप्ट सेल लिखें",
   "CtxMenuOpenInEditor": "एडिटर में खोलें",
+  "CtxMenuOpenLink": "लिंक खोलें",
+  "CtxMenuCopyLink": "लिंक कॉपी करें",
+  "CtxMenuOpenFolder": "फ़ोल्डर खोलें",
+  "CtxMenuRevealInFinder": "Finder में दिखाएं",
+  "CtxMenuRevealInFileManager": "फ़ाइल प्रबंधक में दिखाएं",
+  "CtxMenuCopyPath": "पाथ कॉपी करें",
+  "CtxMenuCopyCode": "कोड कॉपी करें",
+  "CtxMenuLinkOpened": "{target} खोला गया",
+  "CtxMenuOpenFailed": "{target} नहीं खुल सका: {error}",
   "CtxMenuShowCell": "सेल दिखाएँ",
   "CtxMenuShowCellDesc": "यह ट्रांसक्रिप्ट सेल दिखाएँ",
   "CtxMenuHideCell": "सेल छिपाएँ",
```

**File**: `crates/localization/locales/id.json` (modified, +9/-0)
```diff
@@ -1113,6 +1113,15 @@
   "CtxMenuCopyMessage": "Salin pesan",
   "CtxMenuCopyMessageDesc": "tulis sel transkrip yang diklik",
   "CtxMenuOpenInEditor": "Buka di editor",
+  "CtxMenuOpenLink": "Buka tautan",
+  "CtxMenuCopyLink": "Salin tautan",
+  "CtxMenuOpenFolder": "Buka folder",
+  "CtxMenuRevealInFinder": "Tampilkan di Finder",
+  "CtxMenuRevealInFileManager": "Tampilkan di pengelola file",
+  "CtxMenuCopyPath": "Salin jalur",
+  "CtxMenuCopyCode": "Salin kode",
+  "CtxMenuLinkOpened": "Membuka {target}",
+  "CtxMenuOpenFailed": "Tidak dapat membuka {target}: {error}",
   "CtxMenuShowCell": "Tampilkan sel",
   "CtxMenuShowCellDesc": "tampilkan lagi sel transkrip ini",
   "CtxMenuHideCell": "Sembunyikan sel",
```

---

### Incident Patch 3: `4e1cc83c` (2026-12-04)
**Commit Message**: fix(engine): hide shell tools in Plan execute_tools discovery and credit #7652

Behaviour: Plan mode hid shell tools from requests and tool_search, but execute_tools discovery (tools.list, tools.search, tools.describe, tools.load) could still inspect or admit them and mode_visible_catalog referenced the removed refresh_tool_search_description helper -> Plan mode now filters execute_tools discovery and deferred-toolbox receipts through mode_visible_catalog while preserving the Work activation cache for switching back.

Kept: contributor commits 43371be2840 and 80599d10d91 intact.
Adapted: dropped the stale refresh_tool_search_description call after main removed tool_search prose listing; routed load_tools_for_program and describe_tools_for_program through mode_visible_catalog; threaded Option<&[Tool]> visibility into admit_deferred_tools so Plan mode filters active_deferred_tools and evictions without mutating the Work cache; added regression coverage in plan_program_load_hides_shell_and_work_load_restores_it across tools.load, Plan-after-Work cache hiding, tools.list, tools.search, and tools.describe; updated EN/zh_hans MODES and TOOL_SURFACE docs, CHANGELOG.md, crates/tui/CHANGELO

**File**: `CHANGELOG.md` (modified, +2/-0)
```diff
@@ -212,6 +212,7 @@ Codewhale v0.10.5 introduces the unified Agent Board (`/dashboard`), saved Plan
 - With third-party web search off or not yet allowed, a search now gets the short "search is off" or "not enabled yet" result without first asking for its own approval, including inside `execute_tools` and in sub-agents. Sub-agents of an interactive session keep waiting for the person's choice when a background turn starts on the parent. A provider picked on the search card is still applied when the answering client disconnects. A choice that could not be saved also overrides a hand-written `third_party = "ask"` for the rest of the session.
 - The keybindings guide now says a legacy `~/.codewhale/tui.toml` is folded into `settings.toml` and moved aside on load. Only its `theme` carries over; `[keybinds]` and `font_size` are kept in the backup and not applied. Thanks [@kevinWangSheng](https://github.com/kevinWangSheng) ([#7674](https://github.com/codewhale-hq/Codewhale/pull/7674)).
 - The memory guide now describes `~/.codewhale/memory/store.sqlite3` as the authoritative store, lists the bare `/memory` subcommands (`native` is an alias), and says `#` quick-add and the `remember` tool save candidates for review in Context Lens. Thanks [@kevinWangSheng](https://github.com/kevinWangSheng) ([#7677](https://github.com/codewhale-hq/Codewhale/pull/7677)).
+- Plan no longer offers shell tools such as `bash` to the model. They are left out of Plan requests, `tool_search` results and `execute_tools` discovery (`tools.list`, `tools.search`, `tools.describe`, `tools.load`), and a shell call that still arrives is refused as before. Switching back to Work offers the same tools again. Thanks [@zhuowp](https://github.com/zhuowp) ([#7652](https://github.com/codewhale-hq/Codewhale/pull/7652)).
 - Unified voice-cloning sample loading, image OCR, presentation asset hashing, workspace text/file search, and non-strict file write/edit/patch pre-reads onto verified-handle reads with upfront `$CODEWHALE_HOME` credential-path protection and anchored workspace traversal, while preserving brand-new `.env` creation flows.
 - Fixed TUI session window re-root attribution, context-pressure parity, and settled usage revision schemas: `session.window.rerooted` now attributes engine projections, empty-path transitions, and rollbacks cleanly; context-pressure meters and warnings no longer treat cumulative turn input totals as active context or fabricate `window/window` 100% critical toasts, resetting stale sticky pressure warnings across shrinks, rollbacks, and model/profile switches; and settled `UsageSourceRevision` records omit `reason` for reported/non-missing outcomes while normalizing legacy JSON records cleanly without metrics conflicts ([#7142](https://github.com/codewhale-hq/Codewhale/issues/7142)).
 - Unified non-strict `list_dir` and the remaining single-file readers (`validate_data`, `rlm`, `fim_edit`, `pandoc_convert`, and `review`) onto the verified-handle read path (with confined directory/handle verification and extension-preserving staged input for `pandoc_convert`), and enabled zero-boilerplate `provider = "<id>"` resolution across CLI and runtime config loaders for bundled OpenAI-compatible descriptors (`prime`, `tinker`, `trustedrouter`, and siblings) without requiring a manual `[providers.<id>]` boilerplate table.
@@ -398,6 +399,7 @@ Codewhale v0.10.5 introduces the unified Agent Board (`/dashboard`), saved Plan
 Thanks to [@laozidabo](https://github.com/laozidabo) for seven release, schema, metrics, import, Feishu and queued-input fixes, [@SparkofSpike](https://github.com/SparkofSpike) for the skill override report, and [@vanderberghenry-oss](https://github.com/vanderberghenry-oss) for the session window investigation. Their reports and fixes are recorded in the [0.10.5 contributor guide](https://github.com/codewhale-hq/Codewhale/blob/main/docs/CONTRIBUTORS.md).
 
 Thanks to [@7jrxt42BxFZo4iAnN4CX](https://github.com/7jrxt42BxFZo4iAnN4CX), [@axobase001](https://github.com/axobase001), [@chuenchen309](https://github.com/chuenchen309), [@deosiree](https://github.com/deosiree), [@divya0795](https://github.com/divya0795), [@donglovejava](https://github.com/donglovejava), [@EddieMurphy89](https://github.com/EddieMurphy89), [@gaord](https://github.com/gaord), [@Goldloli](https://github.com/Goldloli), [@jepharaujo](https://github.com/jepharaujo), [@jperla](https://github.com/jperla), [@kevinWangSheng](https://github.com/kevinWangSheng), [@Lanqiao-Luca](https://github.com/Lanqiao-Luca), [@luochen211](https://github.com/luochen211), [@NieZhuZhu](https://github.com/NieZhuZhu), [@octo-patch](https://github.com/octo-patch), [@ruanchaves](https://github.com/ruanchaves), [@SamhandsomeLee](https://github.com/SamhandsomeLee), [@Serendo](https://github.com/Serendo), [@SparkofSpike](https://github.com/SparkofSpike), [@WTFitsmemyself](https://github.com/WTFitsmemyself), and [@ZainnQureshii](https://github.com/ZainnQureshii) for their contrib
```

**File**: `crates/engine/src/core/engine/tool_catalog.rs` (modified, +107/-7)
```diff
@@ -984,15 +984,14 @@ pub(super) fn mode_visible_catalog(
     if mode != AppMode::Plan {
         return std::borrow::Cow::Borrowed(catalog);
     }
-    let mut visible: Vec<_> = catalog
+    let visible: Vec<_> = catalog
         .iter()
         .filter(|tool| {
             !is_shell_tool_name(&tool.name)
                 && !super::turn_loop::mode_blocks_command_execution(mode, &tool.name)
         })
         .cloned()
         .collect();
-    refresh_tool_search_description(&mut visible);
     std::borrow::Cow::Owned(visible)
 }
 
@@ -2336,6 +2335,7 @@ fn execute_tool_search_inner(
     let (payload, metadata) = admit_deferred_tools(
         Admission::Search,
         catalog,
+        (mode == AppMode::Plan).then_some(&*visible),
         active_tools,
         cache,
         measure,
@@ -2382,6 +2382,7 @@ impl Admission {
 fn admit_deferred_tools(
     admission: Admission,
     catalog: &[Tool],
+    visible: Option<&[Tool]>,
     active_tools: &mut HashSet<String>,
     cache: Option<&mut crate::core::session::ToolActivationCache>,
     measure: &mut crate::core::session::ToolActivationMeasurer<'_>,
@@ -2395,7 +2396,7 @@ fn admit_deferred_tools(
     if let Some(cache) = cache {
         if discovered.is_empty() {
             toolbox = Some(json!({
-                "active_deferred_tools": cache.names().filter(|name| mode != AppMode::Plan || catalog_contains_tool(&visible, name)).collect::<Vec<_>>(),
+                "active_deferred_tools": cache.names().filter(|name| visible.is_none_or(|visible| catalog_contains_tool(visible, name))).collect::<Vec<_>>(),
                 "added_wire_schema_bytes": Value::Null,
                 "soft_name_target": crate::core::session::TOOL_ACTIVATION_CACHE_MAX_NAMES,
                 "soft_wire_byte_target": crate::core::session::TOOL_ACTIVATION_CACHE_MAX_SCHEMA_BYTES,
@@ -2405,7 +2406,7 @@ fn admit_deferred_tools(
         } else {
             let delta = cache.activate_measured(catalog, &discovered, measure)?;
             toolbox = Some(json!({
-                "active_deferred_tools": cache.names().filter(|name| mode != AppMode::Plan || catalog_contains_tool(&visible, name)).collect::<Vec<_>>(),
+                "active_deferred_tools": cache.names().filter(|name| visible.is_none_or(|visible| catalog_contains_tool(visible, name))).collect::<Vec<_>>(),
                 "added_wire_schema_bytes": delta.schema_bytes,
                 "soft_name_target": crate::core::session::TOOL_ACTIVATION_CACHE_MAX_NAMES,
                 "soft_wire_byte_target": crate::core::session::TOOL_ACTIVATION_CACHE_MAX_SCHEMA_BYTES,
@@ -2418,7 +2419,7 @@ fn admit_deferred_tools(
                 .into_iter()
                 .filter(|name| {
                     !active_tools.contains(name)
-                        && (mode != AppMode::Plan || catalog_contains_tool(&visible, name))
+                        && visible.is_none_or(|visible| catalog_contains_tool(visible, name))
                 })
                 .collect();
             cache_rejected = delta.rejected;
@@ -2492,13 +2493,15 @@ fn admission_result(payload: &Value, metadata: Value) -> ToolResult {
 pub(super) fn load_tools_for_program(
     input: &Value,
     catalog: &[Tool],
+    mode: AppMode,
     active_tools: &mut HashSet<String>,
     cache: &mut crate::core::session::ToolActivationCache,
     measure: &mut crate::core::session::ToolActivationMeasurer<'_>,
 ) -> Result<ToolResult, ToolError> {
     let ProgramDiscovery::Load { names } = ProgramDiscovery::parse(input)? else {
         return Err(ToolError::invalid_input("expected a tools.load request"));
     };
+    let visible = mode_visible_catalog(catalog, mode);
     let mut seen = HashSet::new();
     let mut deferred = Vec::new();
     let mut already_available = Vec::new();
@@ -2507,11 +2510,11 @@ pub(super) fn load_tools_for_program(
         if !seen.insert(name) {
             continue;
         }
-        match catalog.iter().find(|tool| tool.name == name) {
+        match visible.iter().find(|tool| tool.name == name) {
             None => unavailable.push(json!({
                 "type": "unavailable_tool_reference",
                 "tool_name": name,
-                "reason": unknown_program_tool_message(catalog, name),
+                "reason": unknown_program_tool_message(&visible, name),
             })),
             Some(tool) if is_eager_wire_tool(tool, active_tools, Some(&*cache)) => {
                 already_available.push(name.to_string());
@@ -2522,6 +2525,7 @@ pub(super) fn load_tools_for_program(
     let (mut payload, mut metadata) = admit_deferred_tools(
         Admission::ProgramLoad,
         catalog,
+        (mode == AppMode::Plan).then_some(&*visible),
         active_tools,
         Some(cache),
         measure,
@@ -3234,3 +3238,99 @@ fn plan_visibility_keeps_work_catalog_available() {
     let request = active_tools_for_request(&work, &active, true).expect("Work tools");
     assert!(request.iter().any(|tool| tool.n
```

**File**: `crates/engine/src/core/engine/turn_loop.rs` (modified, +5/-1)
```diff
@@ -5616,6 +5616,7 @@ impl Engine {
                 let loaded = super::tool_catalog::load_tools_for_program(
                     &plan.input,
                     tool_catalog,
+                    mode,
                     active_tool_names,
                     &mut self.session.tool_activation_cache,
                     &mut |names| {
@@ -5634,7 +5635,10 @@ impl Engine {
                 }
                 loaded
             } else {
-                super::tool_catalog::describe_tools_for_program(&plan.input, tool_catalog)
+                super::tool_catalog::describe_tools_for_program(
+                    &plan.input,
+                    &super::tool_catalog::mode_visible_catalog(tool_catalog, mode),
+                )
             };
             activity
                 .complete(crate::tools::activity::operation_outcome(
```

**File**: `crates/tui/CHANGELOG.md` (modified, +2/-0)
```diff
@@ -212,6 +212,7 @@ Codewhale v0.10.5 introduces the unified Agent Board (`/dashboard`), saved Plan
 - With third-party web search off or not yet allowed, a search now gets the short "search is off" or "not enabled yet" result without first asking for its own approval, including inside `execute_tools` and in sub-agents. Sub-agents of an interactive session keep waiting for the person's choice when a background turn starts on the parent. A provider picked on the search card is still applied when the answering client disconnects. A choice that could not be saved also overrides a hand-written `third_party = "ask"` for the rest of the session.
 - The keybindings guide now says a legacy `~/.codewhale/tui.toml` is folded into `settings.toml` and moved aside on load. Only its `theme` carries over; `[keybinds]` and `font_size` are kept in the backup and not applied. Thanks [@kevinWangSheng](https://github.com/kevinWangSheng) ([#7674](https://github.com/codewhale-hq/Codewhale/pull/7674)).
 - The memory guide now describes `~/.codewhale/memory/store.sqlite3` as the authoritative store, lists the bare `/memory` subcommands (`native` is an alias), and says `#` quick-add and the `remember` tool save candidates for review in Context Lens. Thanks [@kevinWangSheng](https://github.com/kevinWangSheng) ([#7677](https://github.com/codewhale-hq/Codewhale/pull/7677)).
+- Plan no longer offers shell tools such as `bash` to the model. They are left out of Plan requests, `tool_search` results and `execute_tools` discovery (`tools.list`, `tools.search`, `tools.describe`, `tools.load`), and a shell call that still arrives is refused as before. Switching back to Work offers the same tools again. Thanks [@zhuowp](https://github.com/zhuowp) ([#7652](https://github.com/codewhale-hq/Codewhale/pull/7652)).
 - Unified voice-cloning sample loading, image OCR, presentation asset hashing, workspace text/file search, and non-strict file write/edit/patch pre-reads onto verified-handle reads with upfront `$CODEWHALE_HOME` credential-path protection and anchored workspace traversal, while preserving brand-new `.env` creation flows.
 - Fixed TUI session window re-root attribution, context-pressure parity, and settled usage revision schemas: `session.window.rerooted` now attributes engine projections, empty-path transitions, and rollbacks cleanly; context-pressure meters and warnings no longer treat cumulative turn input totals as active context or fabricate `window/window` 100% critical toasts, resetting stale sticky pressure warnings across shrinks, rollbacks, and model/profile switches; and settled `UsageSourceRevision` records omit `reason` for reported/non-missing outcomes while normalizing legacy JSON records cleanly without metrics conflicts ([#7142](https://github.com/codewhale-hq/Codewhale/issues/7142)).
 - Unified non-strict `list_dir` and the remaining single-file readers (`validate_data`, `rlm`, `fim_edit`, `pandoc_convert`, and `review`) onto the verified-handle read path (with confined directory/handle verification and extension-preserving staged input for `pandoc_convert`), and enabled zero-boilerplate `provider = "<id>"` resolution across CLI and runtime config loaders for bundled OpenAI-compatible descriptors (`prime`, `tinker`, `trustedrouter`, and siblings) without requiring a manual `[providers.<id>]` boilerplate table.
@@ -398,6 +399,7 @@ Codewhale v0.10.5 introduces the unified Agent Board (`/dashboard`), saved Plan
 Thanks to [@laozidabo](https://github.com/laozidabo) for seven release, schema, metrics, import, Feishu and queued-input fixes, [@SparkofSpike](https://github.com/SparkofSpike) for the skill override report, and [@vanderberghenry-oss](https://github.com/vanderberghenry-oss) for the session window investigation. Their reports and fixes are recorded in the [0.10.5 contributor guide](https://github.com/codewhale-hq/Codewhale/blob/main/docs/CONTRIBUTORS.md).
 
 Thanks to [@7jrxt42BxFZo4iAnN4CX](https://github.com/7jrxt42BxFZo4iAnN4CX), [@axobase001](https://github.com/axobase001), [@chuenchen309](https://github.com/chuenchen309), [@deosiree](https://github.com/deosiree), [@divya0795](https://github.com/divya0795), [@donglovejava](https://github.com/donglovejava), [@EddieMurphy89](https://github.com/EddieMurphy89), [@gaord](https://github.com/gaord), [@Goldloli](https://github.com/Goldloli), [@jepharaujo](https://github.com/jepharaujo), [@jperla](https://github.com/jperla), [@kevinWangSheng](https://github.com/kevinWangSheng), [@Lanqiao-Luca](https://github.com/Lanqiao-Luca), [@luochen211](https://github.com/luochen211), [@NieZhuZhu](https://github.com/NieZhuZhu), [@octo-patch](https://github.com/octo-patch), [@ruanchaves](https://github.com/ruanchaves), [@SamhandsomeLee](https://github.com/SamhandsomeLee), [@Serendo](https://github.com/Serendo), [@SparkofSpike](https://github.com/SparkofSpike), [@WTFitsmemyself](https://github.com/WTFitsmemyself), and [@ZainnQureshii](https://github.com/ZainnQureshii) for their contrib
```

**File**: `docs/CONTRIBUTORS.md` (modified, +1/-0)
```diff
@@ -65,6 +65,7 @@ visible credit in commits, the changelog or release notes, and this contributor
 - **[kevinWangSheng](https://github.com/kevinWangSheng)** — first contribution: corrected the English and Simplified Chinese keybinding guides to describe how a legacy `tui.toml` is folded into `settings.toml` ([#7674](https://github.com/codewhale-hq/Codewhale/pull/7674)), and rewrote both memory guides around the authoritative `store.sqlite3` and candidate captures ([#7677](https://github.com/codewhale-hq/Codewhale/pull/7677)).
 - **[octo-patch](https://github.com/octo-patch)** — added MiniMax HTTP speech synthesis to the `speech` tool, with MiniMax models, voice IDs and MP3, WAV, FLAC and PCM output in both the native and bundled-host paths ([#7675](https://github.com/codewhale-hq/Codewhale/pull/7675)).
 - **[ruanchaves](https://github.com/ruanchaves)** — filled Fleet role usage and USD/CNY cost in `codewhale metrics --roles` from the session each worker's receipt links ([#7678](https://github.com/codewhale-hq/Codewhale/pull/7678)).
+- **[zhuowp](https://github.com/zhuowp)** (git author `z27014`) — stopped Plan from offering shell tools to the model while keeping the Work toolbox intact for the switch back ([#7652](https://github.com/codewhale-hq/Codewhale/pull/7652)).
 
 For 0.10.5, [@laozidabo](https://github.com/laozidabo) contributed fixes in #7658–#7664, [@SparkofSpike](https://github.com/SparkofSpike) reported the skill override issue in #7666, and [@vanderberghenry-oss](https://github.com/vanderberghenry-oss) documented session window changes in #7142.
 
```

**File**: `docs/MODES.md` (modified, +1/-1)
```diff
@@ -22,7 +22,7 @@ Before assigning steps, query `agent(action="roster")` for the saved Fleet
 models and roles. A plan child can select a listed model with `model`, or use
 the saved `role`/`profile` assignment. An Exact Fleet fixes each member's route.
 
-Plan omits command execution tools from interactive request definitions and available tool-search results. Calls carried in history remain subject to the execution permission check.
+Plan omits command execution tools from interactive request definitions, available tool-search results and `execute_tools` discovery. Calls carried in history remain subject to the execution permission check.
 
 ## TUI Modes
 
```

**File**: `docs/TOOL_SURFACE.md` (modified, +1/-1)
```diff
@@ -77,7 +77,7 @@ The direct schemas deliberately stay small:
 | `tool_search` | `query`, optional matching controls | Discover policy-allowed deferred tools and add selected schemas to this conversation's toolbox. Offered only where `execute_tools` is not eager. |
 
 Tools keep their names across modes. Plan omits shell tools such as `bash` from
-model requests and tool search, and refuses shell calls and file mutations.
+model requests, tool search and `execute_tools` discovery, and refuses shell calls and file mutations.
 Work routes those calls through approval, sandbox, trusted-path,
 repository-law, and managed-policy gates. Full Access changes
 ordinary approval behavior but does not bypass hard safety or repository law.
```

**File**: `docs/zh_hans/MODES.md` (modified, +1/-1)
```diff
@@ -33,7 +33,7 @@ Workflow 通过同一个子智能体运行时执行命名步骤；Fleet 管理
 |:---|:---:|:---:|
 | `read` 与策略允许的延迟研究工具 | 是 | 是 |
 | `write` 和 `edit` | 可见名称；执行被拒绝 | 受审批与策略门控 |
-| `bash` | 可见名称；执行被拒绝 | 受审批与策略门控；并行或隔离有帮助时优先委托 |
+| `bash` | 不出现在工具定义、工具搜索和 `execute_tools` 发现结果中；执行被拒绝 | 受审批与策略门控；并行或隔离有帮助时优先委托 |
 | `agent` | 可以，受子智能体深度权限约束 | 可以，受子智能体深度权限约束 |
 | 延迟的原生、MCP 与插件工具 | 策略允许时可在 `execute_tools` 内发现或按名称直接调用（`code_mode = false` 时通过 `tool_search`） | 相同 |
 | 付费或外部服务工具 | 遵循权限姿态 | 遵循权限姿态 |
```

#### Recent Merged Pull Requests:
- **PR #7675** (closed): Add MiniMax HTTP synthesis to the speech tool (@octo-patch)
- **PR #7674** (closed): docs(keybindings): say tui.toml is folded into settings.toml, not a pending keymap store (@kevinWangSheng)
- **PR #7643** (closed): chore(deps): bump the npm_and_yarn group across 1 directory with 2 updates (@dependabot[bot])
- **PR #7642** (closed): chore(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 in /crates/engine/extension-host in the npm_and_yarn group across 1 directory (@dependabot[bot])
- **PR #7639** (2026-12-01): fix(wecom): finish the open preview on observation timeout (@NieZhuZhu)
- **PR #7638** (2026-12-01): fix(runtime-sdk): honor the last SSE event and valid ID (@NieZhuZhu)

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

## X. engine): resolve integration review bugs in wake sweeper, thread origin, and tes

**RULE**:
When implementing operations in `crates/engine/src/client/chat.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in codewhale-hq/Codewhale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c5a140af`: engine): resolve integration review bugs in wake sweeper, thread origin, and test goldens. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/engine/src/client/chat.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    use codewhale_config::descriptors::defaults::DEFAULT_OPENAI_BASE_URL;
    const DEFAULT_GOOGLE_BASE_URL: &str =
        "https://generativelanguage.googleapis.com/v1beta/openai/";
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    use codewhale_config::descriptors::defaults::{
        DEFAULT_GOOGLE_BASE_URL, DEFAULT_OPENAI_BASE_URL,
    };
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c5a140af` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
