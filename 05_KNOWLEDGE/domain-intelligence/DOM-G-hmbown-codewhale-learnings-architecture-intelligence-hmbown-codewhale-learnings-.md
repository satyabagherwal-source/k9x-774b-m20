# Domain G — Architecture Intelligence: Architecture Intelligence: hmbown-codewhale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hmbown-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T19:43:01.666Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hmbown-codewhale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hmbown-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T19:43:01.666Z`  
> **Learning ID**: `LEARN-EVO-hmbown-codewhale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from hmbown-codewhale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hmbown-codewhale-learnings.md`  
> **Source**: github ([https://github.com/Hmbown/Codewhale](https://github.com/Hmbown/Codewhale))  
> **Source Version**: `f057010a`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T19:42:47.134Z  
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
> **Harvest Timestamp**: 2026-12-23T19:42:47.128Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `codewhale-hq/Codewhale`
- **Description**: Open-source agent for terminal, web, and desktop. Contributions always welcome!
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 41312 stars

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

pub const SECURITY_POLICY_URL: &str = "https://github.com/codewhale-hq/Codewhale/security/policy";
pub const FEATURE_URL: &str =
    "https://github.com/codewhale-hq/Codewhale/issues/new?template=feature_request.yml";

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
- **Issue #7930** (2026-12-23): **Agent View keeps the default blue selection after a theme is imported**
  *Symptoms*: After importing a theme, most of the terminal switches to the new colors, but Agent View keeps some of the default navy ones. The selected row is the most visible: it stays blue on a warm theme.  **Version:** 0.10.6 (`a09cc877ef35`), official Linux x64 build, 256-color terminal with truecolor on.  **Steps** 1. Save a warm Base16 scheme, for example `base00: "#1f1a24"`, `base02: "#3a3244"`, `base0D: "#e39a6b"`. 2. Run `/theme import <file>`. Codewhale imports it and switches to it. 3. Press `F6`.  **What happened** - The selected row is painted `#1A2C63`. The imported theme file has `selection_bg: "#3a3244"` and `elevated_bg: "#332e36"`. - The divider between the list and the conversation is also still blue. - The panel background, title and key hints do use the imported theme.  **Cause** `render_row` in `crates/tui/src/tui/agent_view/render.rs` is passed the active `theme` but styles the selected row with the constants `palette::SURFACE_ELEVATED` and `palette::TEXT_PRIMARY`. The divider uses `palette::BORDER_COLOR`. Other rows and labels in the same file use `palette::TEXT_MUTED` and `palette::TEXT_PRIMARY`.  **Done when** - Every color in Agent View comes from the active theme. - A test renders Agent View with an imported theme and fails if a default palette color appears. - Other views that still read the `palette::` constants directly are checked the same way.  --- _Generated by [Claude Code](https://claude.ai/code)_

- **Issue #7919** (2026-12-23): **Copies of the same helper disagree: wrong MiMo key message, unclear lock error on Windows, overlong Fleet status**
  *Symptoms*: ## What happens now - Xiaomi MiMo users on pay-as-you-go who have set only a token-plan key get a provider rejection instead of "key missing". - On Windows, opening a Chat session that another process owns shows a raw system error. - Inspecting a finished Fleet worker on the command line can print up to 4,000 characters in one status line.  ## Where (line numbers are approximate, from the 0.10.6 candidate) `crates/runtime/src/config.rs`: `xiaomi_mimo_env_api_key_for_runtime` (6557, 9314), `active_provider_env_api_key_source` (11955). `runtime/src/config/credential_resolve.rs`: `resolve_credential_source` (186). `engine/src/provider_readiness.rs`: `explicit_provider_credential_present` (470). `app-server/src/runtime_chat_relay.rs`: `RelayScopeLock` (1850). `engine/src/fleet/control.rs`: `event_label` (94). `app-server/src/runtime_api.rs`: `fleet_event_label` (7545).  ## Suggested change One commit each: 1. Use one MiMo rule that knows the billing mode, for the lookup and for every "is a key set?" check. Keep the variable name in messages. 2. Use `codewhale_util::lock` and `is_contention` in the relay. 3. Shorten the summary to 160 characters in `event_label` and delete the API copies.  ## What must not change Other providers' key lookup. Old and new versions still exclude each other through the lock. Safe file-open flags stay. API label text stays the same. The full Fleet answer stays in the event.  ## Done when The runtime has a twin of `xiaomi_mimo_pay_as_you_go_mode_never_f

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

### Incident Patch 1: `c85a41e1` (2026-12-23)
**Commit Message**: fix: align MiMo key checks, relay lock contention and Fleet labels

Xiaomi MiMo pay-as-you-go routes now use the billing-mode-aware env
variable rule for key lookup and every presence check, so a token-plan
key alone reports a missing API key instead of reaching the provider.
The unchanged TUI doctor indicator and other providers keep their paths.

The Runtime Chat owner lock now uses codewhale_util::lock contention
and unlock, so Windows contention errors retry and report clearly while
old and new versions still exclude each other.

Fleet Completed event labels bound the summary to 160 characters in the
engine helper, and the app-server copy is removed so both surfaces agree;
the full answer stays in the event payload.

Fixes #7919.

Checks: check-file-size-budget.py; compile-changelog.py --check; rustfmt --check;
cargo test -p codewhale-runtime xiaomi_mimo (8 passed);
cargo test -p codewhale-engine --lib fleet::control (17 passed);
cargo test -p codewhale-engine --lib provider_readiness (31 passed);
cargo test -p codewhale-app-server runtime_chat_relay (18 passed).

**File**: `changes/fleet-event-label-summary.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+section: Fixed
+issues: #7919
+---
+Fleet worker event labels keep a long Completed summary to a short one-line excerpt while the full answer stays in the event payload.
```

**File**: `changes/runtime-chat-lock-contention.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+section: Fixed
+issues: #7919
+---
+Runtime Chat owner-lock contention on Windows is now recognized and retried like Unix contention, so a same-process reopen no longer fails spuriously.
```

**File**: `changes/xiaomi-mimo-pay-as-you-go-key.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+section: Fixed
+issues: #7919
+---
+A Xiaomi MiMo pay-as-you-go route now reports a missing API key instead of accepting a token-plan environment variable and failing at the provider.
```

**File**: `crates/app-server/src/runtime_api.rs` (modified, +3/-78)
```diff
@@ -110,8 +110,8 @@ use codewhale_engine::tools::subagent::{
 pub(super) use codewhale_models::{ContentBlock, Message};
 use codewhale_protocol::fleet::{
     FleetArtifactKind, FleetEventReplay, FleetRun, FleetRunId, FleetRuntimeEvent,
-    FleetRuntimeTarget, FleetSecurityPolicy, FleetTaskSpec, FleetWorkerEventPayload,
-    FleetWorkerSpec, FleetWorkerStatus, FleetWorkflowDescriptor, FleetWorkflowKind,
+    FleetRuntimeTarget, FleetSecurityPolicy, FleetTaskSpec, FleetWorkerSpec, FleetWorkerStatus,
+    FleetWorkflowDescriptor, FleetWorkflowKind,
 };
 use codewhale_runtime::skill_state::SkillStateStore;
 
@@ -7514,7 +7514,7 @@ fn fleet_event_json(event: &codewhale_protocol::fleet::FleetWorkerEvent) -> Valu
         "worker_id": event.worker_id.clone(),
         "task_id": event.task_id.clone(),
         "timestamp": event.timestamp.clone(),
-        "label": fleet_event_label(&event.payload),
+        "label": codewhale_engine::fleet::control::event_label(&event.payload),
         "payload": event.payload.clone(),
     })
 }
@@ -7553,81 +7553,6 @@ fn artifact_kind_label(kind: &FleetArtifactKind) -> String {
     }
 }
 
-/// Bound on the `Completed.summary` excerpt inside a lifecycle event label.
-const FLEET_EVENT_LABEL_SUMMARY_CHARS: usize = 160;
-
-fn fleet_event_label(payload: &FleetWorkerEventPayload) -> String {
-    match payload {
-        FleetWorkerEventPayload::Queued => "queued".to_string(),
-        FleetWorkerEventPayload::Leased { .. } => "leased".to_string(),
-        FleetWorkerEventPayload::Starting => "starting".to_string(),
-        FleetWorkerEventPayload::Running => "running".to_string(),
-        FleetWorkerEventPayload::ModelWait { model } => model
-            .as_ref()
-            .map(|model| format!("model_wait model={model}"))
-            .unwrap_or_else(|| "model_wait".to_string()),
-        FleetWorkerEventPayload::RunningTool { tool, call_id } => call_id
-            .as_ref()
-            .map(|call_id| format!("running_tool tool={tool} call_id={call_id}"))
-            .unwrap_or_else(|| format!("running_tool tool={tool}")),
-        FleetWorkerEventPayload::WorkflowEvent {
-            workflow_run_id,
-            event,
-        } => event
-            .get("type")
-            .and_then(serde_json::Value::as_str)
-            .map(|kind| format!("workflow_event run_id={workflow_run_id} type={kind}"))
-            .unwrap_or_else(|| format!("workflow_event run_id={workflow_run_id}")),
-        FleetWorkerEventPayload::Heartbeat { .. } => "heartbeat".to_string(),
-        FleetWorkerEventPayload::UsageReport {
-            input_tokens,
-            output_tokens,
-        } => format!("usage_report input={input_tokens} output={output_tokens}"),
-        FleetWorkerEventPayload::Artifact(artifact) => {
-            format!("artifact kind={}", artifact_kind_label(&artifact.kind))
-        }
-        // `summary` may carry the worker's bounded final-answer excerpt (up
-        // to a few thousand chars); the label is a one-line status surface,
-        // so it gets a short excerpt while `payload` keeps the full text.
-        FleetWorkerEventPayload::Completed { exit_code, summary } => match (
-            exit_code,
-            summary
-                .as_deref()
-                .map(|summary| truncate_text(summary, FLEET_EVENT_LABEL_SUMMARY_CHARS)),
-        ) {
-            (Some(code), Some(summary)) => format!("completed exit_code={code} {summary}"),
-            (Some(code), None) => format!("completed exit_code={code}"),
-            (None, Some(summary)) => format!("completed {summary}"),
-            (None, None) => "completed".to_string(),
-        },
-        FleetWorkerEventPayload::Failed {
-            reason,
-            recoverable,
-        } => {
-            format!("failed recoverable={recoverable} reason={reason}")
-        }
-        FleetWorkerEventPayload::Cancelled { cancelled_by } => cancelled_by
-            .as_ref()
-            .map(|by| format!("cancelled by={by}"))
-            .unwrap_or_else(|| "cancelled".to_string()),
-        FleetWorkerEventPayload::Interrupted { signal } => signal
-            .as_ref()
-            .map(|signal| format!("interrupted signal={signal}"))
-            .unwrap_or_else(|| "interrupted".to_string()),
-        FleetWorkerEventPayload::Stale { last_heartbeat_at } => last_heartbeat_at
-            .as_ref()
-            .map(|ts| format!("stale last_heartbeat_at={ts}"))
-            .unwrap_or_else(|| "stale".to_string()),
-        FleetWorkerEventPayload::Restarted { restart_count } => {
-            format!("restarted count={restart_count}")
-        }
-        FleetWorkerEventPayload::Escalated { channel, alert_id } => alert_id
-            .as_ref()
-            .map(|alert_id| format!("escalated channel={channel} alert_id={alert_id}"))
-            .unwrap_or_else(|| format!("escalated channel={channel}")),
-    }
-}
-
 /// One entry in the served slash-command catalog (`GET /v1/commands`, #6178).

```

**File**: `crates/app-server/src/runtime_chat_relay.rs` (modified, +16/-50)
```diff
@@ -291,7 +291,7 @@ impl RuntimeChatRelayHost {
                 // ownership hides the cause (#5735's flake evidence).
                 let contention = error
                     .downcast_ref::<std::io::Error>()
-                    .is_some_and(|io| io.kind() == std::io::ErrorKind::WouldBlock);
+                    .is_some_and(codewhale_util::lock::is_contention);
                 if contention {
                     "Another Codewhale process already owns this Runtime Chat account session."
                         .to_string()
@@ -1847,14 +1847,14 @@ impl RelayScopeLock {
             file.set_permissions(fs::Permissions::from_mode(0o600))
                 .context("protect Runtime Chat owner lock")?;
         }
-        // Same-process drop-then-reopen can observe WouldBlock for a brief
+        // Same-process drop-then-reopen can observe contention for a brief
         // window while the previous fd is still closing (#5735). Retry only
         // that contention; a lock that stays held is still ownership.
         let deadline = Instant::now() + Duration::from_millis(25);
         loop {
-            match Self::try_lock_exclusive(&file) {
+            match codewhale_util::lock::try_lock_exclusive(&file) {
                 Ok(()) => break,
-                Err(error) if error.kind() == std::io::ErrorKind::WouldBlock => {
+                Err(error) if codewhale_util::lock::is_contention(&error) => {
                     if Instant::now() >= deadline {
                         return Err(error).context("acquire Runtime Chat owner lock");
                     }
@@ -1868,57 +1868,13 @@ impl RelayScopeLock {
         }
         Ok(Self { _file: file })
     }
-
-    fn try_lock_exclusive(file: &File) -> std::io::Result<()> {
-        #[cfg(unix)]
-        {
-            use std::os::fd::AsRawFd as _;
-            // SAFETY: `file` owns a valid descriptor for the duration of the
-            // call and remains alive in `Self` for the full lock lifetime.
-            if unsafe { libc::flock(file.as_raw_fd(), libc::LOCK_EX | libc::LOCK_NB) } != 0 {
-                return Err(std::io::Error::last_os_error());
-            }
-            Ok(())
-        }
-        #[cfg(windows)]
-        {
-            use std::os::windows::io::AsRawHandle as _;
-            use windows_sys::Win32::Storage::FileSystem::LockFile;
-            // SAFETY: `file` owns a valid handle that remains alive in `Self`.
-            if unsafe { LockFile(file.as_raw_handle() as _, 0, 0, u32::MAX, u32::MAX) } == 0 {
-                return Err(std::io::Error::last_os_error());
-            }
-            Ok(())
-        }
-        #[cfg(not(any(unix, windows)))]
-        {
-            let _ = file;
-            Ok(())
-        }
-    }
 }
 
 impl Drop for RelayScopeLock {
     fn drop(&mut self) {
         // close() also releases, but unlocking first lets a same-process
         // reopen proceed without racing the previous fd's teardown (#5735).
-        #[cfg(unix)]
-        {
-            use std::os::fd::AsRawFd as _;
-            // SAFETY: Drop runs only while `_file` still owns this descriptor.
-            unsafe {
-                libc::flock(self._file.as_raw_fd(), libc::LOCK_UN);
-            }
-        }
-        #[cfg(windows)]
-        {
-            use std::os::windows::io::AsRawHandle as _;
-            use windows_sys::Win32::Storage::FileSystem::UnlockFile;
-            // SAFETY: Drop runs only while `_file` still owns this handle.
-            unsafe {
-                UnlockFile(self._file.as_raw_handle() as _, 0, 0, u32::MAX, u32::MAX);
-            }
-        }
+        codewhale_util::lock::unlock(&self._file);
     }
 }
 
@@ -2418,7 +2374,17 @@ mod tests {
         fs::create_dir_all(&first_path).unwrap();
         let lock_path = first_path.join(SCOPE_LOCK_FILE);
         let first_lock = RelayScopeLock::acquire(&lock_path).unwrap();
-        assert!(RelayScopeLock::acquire(&lock_path).is_err());
+        let contended = RelayScopeLock::acquire(&lock_path).unwrap_err();
+        assert!(
+            contended
+                .downcast_ref::<std::io::Error>()
+                .is_some_and(codewhale_util::lock::is_contention)
+        );
+        assert!(
+            contended
+                .to_string()
+                .contains("acquire Runtime Chat owner lock")
+        );
 
         let owner = owner_scope_fingerprint("account_one", "target_fixture", "session_fixture");
         let mut state = RelayState::default();
```

**File**: `crates/engine/src/fleet/control.rs` (modified, +40/-2)
```diff
@@ -90,6 +90,21 @@ pub fn artifact_kind_label(kind: &FleetArtifactKind) -> String {
     }
 }
 
+/// Bound on the `Completed.summary` excerpt inside a lifecycle event label.
+const FLEET_EVENT_LABEL_SUMMARY_CHARS: usize = 160;
+
+fn truncate_event_summary(summary: &str) -> String {
+    let char_count = summary.chars().count();
+    if char_count <= FLEET_EVENT_LABEL_SUMMARY_CHARS {
+        return summary.to_string();
+    }
+    let truncated: String = summary
+        .chars()
+        .take(FLEET_EVENT_LABEL_SUMMARY_CHARS.saturating_sub(3))
+        .collect();
+    format!("{truncated}...")
+}
+
 #[must_use]
 pub fn event_label(payload: &FleetWorkerEventPayload) -> String {
     match payload {
@@ -122,9 +137,12 @@ pub fn event_label(payload: &FleetWorkerEventPayload) -> String {
             format!("artifact kind={}", artifact_kind_label(&artifact.kind))
         }
         FleetWorkerEventPayload::Completed { exit_code, summary } => match (exit_code, summary) {
-            (Some(code), Some(summary)) => format!("completed exit_code={code} {summary}"),
+            (Some(code), Some(summary)) => format!(
+                "completed exit_code={code} {}",
+                truncate_event_summary(summary)
+            ),
             (Some(code), None) => format!("completed exit_code={code}"),
-            (None, Some(summary)) => format!("completed {summary}"),
+            (None, Some(summary)) => format!("completed {}", truncate_event_summary(summary)),
             (None, None) => "completed".to_string(),
         },
         FleetWorkerEventPayload::Failed {
@@ -1434,4 +1452,24 @@ mod tests {
         let board = execute_project_board_command(dir.path(), Some("list")).unwrap();
         assert!(board.contains("[done] task-1 Wire shared context (worker-1)"));
     }
+
+    #[test]
+    fn completed_event_label_bounds_a_long_summary() {
+        let long = "x".repeat(1000);
+        let label = event_label(&FleetWorkerEventPayload::Completed {
+            exit_code: Some(0),
+            summary: Some(long.clone()),
+        });
+        assert_eq!(
+            label,
+            format!("completed exit_code=0 {}", "x".repeat(157) + "...")
+        );
+        assert_eq!(label.chars().count(), 22 + 160);
+        let short = event_label(&FleetWorkerEventPayload::Completed {
+            exit_code: None,
+            summary: Some("all green".to_string()),
+        });
+        assert_eq!(short, "completed all green");
+        assert!(long.len() > label.len());
+    }
 }
```

**File**: `crates/engine/src/provider_readiness.rs` (modified, +35/-5)
```diff
@@ -468,11 +468,20 @@ fn explicit_provider_credential_present(
         .is_ok_and(|active| active == *identity)
         && codewhale_runtime::config::explicit_cli_api_key_override().is_some())
         || (!config.provider_uses_custom_endpoint(identity)
-            && provider
-                .provider()
-                .env_vars()
-                .iter()
-                .any(|name| std::env::var(name).is_ok_and(|value| !value.trim().is_empty())))
+            && if provider == ProviderKind::XiaomiMimo {
+                let mode = config
+                    .provider_config_for(identity)
+                    .and_then(|entry| entry.mode.as_deref());
+                let base_url = config.base_url_for_route(identity);
+                codewhale_runtime::config::xiaomi_mimo_env_api_key_named(mode, Some(&base_url))
+                    .is_some()
+            } else {
+                provider
+                    .provider()
+                    .env_vars()
+                    .iter()
+                    .any(|name| std::env::var(name).is_ok_and(|value| !value.trim().is_empty()))
+            })
         || (config.config_credentials_are_bound_to_provider_endpoint(identity)
             && config.provider_config_for(identity).is_some_and(|entry| {
                 entry.api_key.as_deref().is_some_and(|value| {
@@ -2835,4 +2844,25 @@ default_text_model = "deepseek-chat"
             Some(&LastProviderCheck::Passed)
         );
     }
+
+    #[test]
+    fn xiaomi_mimo_pay_as_you_go_has_no_explicit_credential_from_a_token_plan_key() {
+        let _lock = codewhale_util::test_env_lock::lock_test_env();
+        let _token_plan = codewhale_util::test_env_lock::EnvVarGuard::set(
+            "MIMO_TOKEN_PLAN_API_KEY",
+            "tp-env-key",
+        );
+        let _standard = [
+            codewhale_util::test_env_lock::EnvVarGuard::remove("XIAOMI_MIMO_API_KEY"),
+            codewhale_util::test_env_lock::EnvVarGuard::remove("XIAOMI_API_KEY"),
+            codewhale_util::test_env_lock::EnvVarGuard::remove("MIMO_API_KEY"),
+        ];
+        let mut config = codewhale_runtime::config::Config::default();
+        config.provider = Some("xiaomi-mimo".to_string());
+        let identity = config.active_provider_identity().unwrap();
+        config.provider_config_for_mut(&identity).unwrap().mode = Some("pay-as-you-go".to_string());
+        assert!(!explicit_provider_credential_present(&config, &identity));
+        config.provider_config_for_mut(&identity).unwrap().mode = Some("token-plan-cn".to_string());
+        assert!(explicit_provider_credential_present(&config, &identity));
+    }
 }
```

**File**: `crates/runtime/src/config.rs` (modified, +22/-76)
```diff
@@ -3,10 +3,7 @@
 use codewhale_config::extension_host::{ExtensionHostConfig, PluginSettings};
 use codewhale_config::opencode_go_models;
 use codewhale_config::provider_preserves_custom_base_url_model;
-use codewhale_config::{
-    base_url_host, default_snapshots_enabled, resolve_xiaomi_mimo_base_url,
-    xiaomi_mimo_base_url_for_mode, xiaomi_mimo_mode_uses_standard_endpoint,
-};
+use codewhale_config::{base_url_host, default_snapshots_enabled, resolve_xiaomi_mimo_base_url};
 use std::borrow::Cow;
 use std::collections::{BTreeMap, HashMap};
 use std::fs;
@@ -37,6 +34,11 @@ use codewhale_config::hooks::HooksConfig;
 // visibility; `has_api_key_for` is a thin wrapper over it (#pi-auth-port).
 mod credential_resolve;
 pub use credential_resolve::resolve_credential_source;
+mod xiaomi_mimo_env;
+use xiaomi_mimo_env::provider_env_api_key_named_for_route;
+pub use xiaomi_mimo_env::{
+    provider_env_api_key_var_for_route, xiaomi_mimo_env_api_key_named, xiaomi_mimo_env_api_key_vars,
+};
 mod session_provider_keys;
 pub use session_provider_keys::{SessionProviderKeyAdmission, SessionProviderKeys};
 mod subagent_limits;
@@ -5637,8 +5639,8 @@ impl Config {
                 .filter(|name| !name.is_empty())
                 .and_then(|name| std::env::var(name).ok())
                 .filter(|value| !value.trim().is_empty());
-            let env_api_key =
-                xiaomi_mimo_env_api_key_for_runtime(mode, configured_base_url.as_deref());
+            let env_api_key = xiaomi_mimo_env_api_key_named(mode, configured_base_url.as_deref())
+                .map(|(_, value)| value);
             let api_key = config_api_key
                 .or(bound_api_key.as_deref())
                 .or(env_api_key.as_deref());
@@ -6554,23 +6556,12 @@ impl Config {
         // 3. Ambient provider environment variables are scoped to official
         // endpoints. Never send an official-provider export to a custom host.
         if !self.should_skip_secret_store_for_provider(&identity)
-            && provider == ProviderKind::XiaomiMimo
-        {
-            let mode = self
-                .provider_config_for(&identity)
-                .and_then(|provider| provider.mode.as_deref());
-            if let Some(value) =
-                xiaomi_mimo_env_api_key_for_runtime(mode, Some(&self.active_route_base_url()))
-                && !value.trim().is_empty()
-            {
-                return Ok((
-                    value,
-                    format!("env var ({})", provider.provider().env_vars().join(" / ")),
-                ));
-            }
-        }
-        if !self.should_skip_secret_store_for_provider(&identity)
-            && let Some((name, value)) = provider_env_api_key_named(provider)
+            && let Some((name, value)) = provider_env_api_key_named_for_route(
+                provider,
+                self.provider_config_for(&identity)
+                    .and_then(|entry| entry.mode.as_deref()),
+                Some(&self.active_route_base_url()),
+            )
         {
             return Ok((value, format!("env var {name}")));
         }
@@ -9312,51 +9303,6 @@ fn provider_entry_uses_custom_base_url(provider: ProviderKind, entry: &ProviderC
         .is_some_and(|base_url| provider_preserves_custom_base_url_model(provider, base_url))
 }
 
-fn xiaomi_mimo_base_url_uses_token_plan(base_url: &str) -> bool {
-    let normalized = normalize_base_url(base_url).to_ascii_lowercase();
-    normalized == XIAOMI_MIMO_TOKEN_PLAN_CN_BASE_URL
-        || normalized == XIAOMI_MIMO_TOKEN_PLAN_SGP_BASE_URL
-        || normalized == XIAOMI_MIMO_TOKEN_PLAN_AMS_BASE_URL
-}
-
-fn xiaomi_mimo_env_var(candidates: &[&str]) -> Option<String> {
-    candidates.iter().find_map(|name| {
-        std::env::var(name)
-            .ok()
-            .filter(|value| !value.trim().is_empty())
-    })
-}
-
-fn xiaomi_mimo_env_api_key_for_runtime(
-    mode: Option<&str>,
-    base_url: Option<&str>,
-) -> Option<String> {
-    const TOKEN_PLAN_ENV_VARS: &[&str] =
-        &["XIAOMI_MIMO_TOKEN_PLAN_API_KEY", "MIMO_TOKEN_PLAN_API_KEY"];
-    const STANDARD_ENV_VARS: &[&str] = &["XIAOMI_MIMO_API_KEY", "XIAOMI_API_KEY", "MIMO_API_KEY"];
-
-    let normalized_mode =
-        mode.map(|value| value.trim().to_ascii_lowercase().replace(['_', ' '], "-"));
-    let standard_selected = normalized_mode
-        .as_deref()
-        .is_some_and(xiaomi_mimo_mode_uses_standard_endpoint)
-        || base_url.is_some_and(xiaomi_mimo_base_url_is_pay_as_you_go);
-    if standard_selected {
-        return xiaomi_mimo_env_var(STANDARD_ENV_VARS);
-    }
-
-    let token_plan_selected = normalized_mode
-        .as_deref()
-        .and_then(xiaomi_mimo_base_url_for_mode)
-        .is_some()
-        || base_url.is_some_and(xiaomi_mimo_base_url_uses_token_plan);
-    if token_plan_selected {
-        return xiaomi_mimo_env_var(TOKEN_PLAN_ENV_VARS);
-    }
-
-    xiaomi_mimo_env_var(TOKEN_PLAN_ENV_VARS).or_else(|| xiaomi_mimo_env_var(STANDARD_EN
```

---

### Incident Patch 2: `2228b6c7` (2026-12-23)
**Commit Message**: fix(bridge-core): roll back failed message claims and isolate coalesced saves

Behaviour: remove an uncommitted inflight message claim if ThreadStore.save fails so redeliveries are not falsely treated as interrupted, isolate coalesced ThreadStore saves by generation with synchronous snapshot capture so a later write failure never rejects an already-committed claim or persists a rolled-back claim, and apply privateMode chmod to the temp file before rename.

**File**: `integrations/bridge-core/src/lib.mjs` (modified, +45/-18)
```diff
@@ -30,12 +30,13 @@ async function chmodBestEffort(filePath, mode) {
  * same temp file), fsync before the rename, and a best-effort directory fsync
  * after it so the rename itself survives power loss where the OS allows.
  */
-export async function writeFileDurable(filePath, contents, { mode = 0o600 } = {}) {
+export async function writeFileDurable(filePath, contents, { mode = 0o600, privateMode = false } = {}) {
   const dir = path.dirname(filePath);
   const tmp = path.join(dir, `.${path.basename(filePath)}.${process.pid}.${randomBytes(6).toString("hex")}.tmp`);
   let handle = null;
   try {
     handle = await open(tmp, "wx", mode);
+    if (privateMode && process.platform !== "win32") await handle.chmod(mode);
     await handle.writeFile(contents);
     await handle.sync();
     await handle.close();
@@ -86,8 +87,9 @@ export class ThreadStore {
       legacyOwnerScope: typeof options.legacyOwnerScope === "function" ? options.legacyOwnerScope : () => ""
     };
     this.data = { chats: {} };
-    this.saveDirty = false;
-    this.savePending = null;
+    this.saveGeneration = 0;
+    this.saveWaiters = [];
+    this.saveRunning = false;
     this.handlingMessages = new Map();
     this.ensureShape();
   }
@@ -139,8 +141,16 @@ export class ThreadStore {
     if (Object.keys(inflight).length >= this.options.messageLimit) {
       throw new Error("Too many unfinished bridge messages. Reconcile their outcomes before accepting more.");
     }
-    this.data.inflight = { ...inflight, [messageKey]: new Date().toISOString() };
-    await this.save();
+    const claimTimestamp = new Date().toISOString();
+    this.data.inflight = { ...inflight, [messageKey]: claimTimestamp };
+    try {
+      await this.save();
+    } catch (error) {
+      if (this.data.inflight?.[messageKey] === claimTimestamp) {
+        delete this.data.inflight[messageKey];
+      }
+      throw error;
+    }
     return "new";
   }
 
@@ -413,34 +423,51 @@ export class ThreadStore {
     this.data.actions = Object.fromEntries(fresh.slice(-this.options.actionLimit));
   }
 
-  async save() {
+  save() {
     // Batch bursts of small updates: saves issued while a write is in flight
     // coalesce into a single follow-up write. The returned promise resolves
     // only after this mutation is durable on disk (temp file + rename).
-    this.saveDirty = true;
-    if (!this.savePending) {
-      this.savePending = this.flushSaves();
-    }
-    return this.savePending;
+    const targetGeneration = ++this.saveGeneration;
+    return new Promise((resolve, reject) => {
+      this.saveWaiters.push({ targetGeneration, resolve, reject });
+      if (!this.saveRunning) {
+        this.saveRunning = true;
+        void this.flushSaves();
+      }
+    });
   }
 
   async flushSaves() {
     try {
-      while (this.saveDirty) {
-        this.saveDirty = false;
-        await this.writeSnapshot();
+      while (this.saveWaiters.length > 0) {
+        const batchGeneration = this.saveGeneration;
+        const batch = this.saveWaiters.filter((waiter) => waiter.targetGeneration <= batchGeneration);
+        try {
+          const serialized = `${JSON.stringify(this.data, null, 2)}\n`;
+          await this.writeSnapshot(serialized);
+        } catch (error) {
+          this.saveWaiters = this.saveWaiters.filter((waiter) => waiter.targetGeneration > batchGeneration);
+          await Promise.resolve();
+          for (const waiter of batch) waiter.reject(error);
+          await Promise.resolve();
+          continue;
+        }
+        this.saveWaiters = this.saveWaiters.filter((waiter) => waiter.targetGeneration > batchGeneration);
+        for (const waiter of batch) waiter.resolve();
       }
     } finally {
-      this.savePending = null;
+      this.saveRunning = false;
     }
   }
 
-  async writeSnapshot() {
+  async writeSnapshot(serialized = `${JSON.stringify(this.data, null, 2)}\n`) {
     const dir = path.dirname(this.filePath);
     await mkdir(dir, { recursive: true, mode: 0o700 });
     if (this.options.privateMode) await chmodBestEffort(dir, 0o700);
-    await writeFileDurable(this.filePath, `${JSON.stringify(this.data, null, 2)}\n`, { mode: 0o600 });
-    if (this.options.privateMode) await chmodBestEffort(this.filePath, 0o600);
+    await writeFileDurable(this.filePath, serialized, {
+      mode: 0o600,
+      privateMode: this.options.privateMode
+    });
   }
 }
 
```

**File**: `integrations/bridge-core/test/lib.test.mjs` (modified, +135/-0)
```diff
@@ -503,3 +503,138 @@ test("errorText keeps the reason for a failure and hides the request attached to
   assert.doesNotMatch(text, /fixture-token/);
   assert.equal(errorText("plain text"), "plain text");
 });
+
+test("a failed claim write does not turn redelivery into an interruption", async () => {
+  const dir = await mkdtemp(path.join(tmpdir(), "codewhale-bridge-claim-"));
+  try {
+    const statePath = path.join(dir, "thread-map.json");
+    const store = await ThreadStore.open(statePath, { messageLimit: 10 });
+    const realWriteSnapshot = store.writeSnapshot.bind(store);
+    let failFirstWrite = true;
+    store.writeSnapshot = async () => {
+      if (failFirstWrite) {
+        failFirstWrite = false;
+        throw new Error("transient disk failure");
+      }
+      return realWriteSnapshot();
+    };
+
+    let handled = 0;
+    let interrupted = 0;
+    const handle = async () => { handled += 1; };
+    const reportInterrupted = async () => { interrupted += 1; };
+
+    await assert.rejects(
+      store.handleMessageOnce("msg-1", handle, reportInterrupted),
+      /transient disk failure/
+    );
+    assert.equal(handled, 0);
+    assert.equal(interrupted, 0);
+    assert.equal(Object.hasOwn(store.data.inflight, "msg-1"), false);
+
+    await store.handleMessageOnce("msg-1", handle, reportInterrupted);
+    await store.handleMessageOnce("msg-1", handle, reportInterrupted);
+    assert.equal(handled, 1);
+    assert.equal(interrupted, 0);
+
+    const reopened = await ThreadStore.open(statePath, { messageLimit: 10 });
+    assert.equal(Object.hasOwn(reopened.data.inflight, "msg-1"), false);
+    assert.deepEqual(reopened.data.messages, ["msg-1"]);
+  } finally {
+    await rm(dir, { recursive: true, force: true });
+  }
+});
+
+test("coalesced saves isolate claim durability and rollback across write failures", async () => {
+  const dir = await mkdtemp(path.join(tmpdir(), "codewhale-bridge-coalesce-"));
+  try {
+    const statePath = path.join(dir, "thread-map.json");
+    const store = await ThreadStore.open(statePath, { messageLimit: 10, privateMode: true });
+    const realWriteSnapshot = store.writeSnapshot.bind(store);
+
+    let firstWriteStarted;
+    let releaseFirstWrite;
+    const firstWriteGate = new Promise((resolve) => { releaseFirstWrite = resolve; });
+    const firstWriteReady = new Promise((resolve) => { firstWriteStarted = resolve; });
+    let writeCall = 0;
+    store.writeSnapshot = async (serialized) => {
+      writeCall += 1;
+      if (writeCall === 1) {
+        firstWriteStarted();
+        await firstWriteGate;
+        return realWriteSnapshot(serialized);
+      }
+      if (writeCall === 2) {
+        throw new Error("second write failed");
+      }
+      return realWriteSnapshot(serialized);
+    };
+
+    const firstClaim = store.claimMessage("msg-1");
+    await firstWriteReady;
+    const secondClaim = store.claimMessage("msg-2");
+    releaseFirstWrite();
+
+    assert.equal(await firstClaim, "new");
+    await assert.rejects(secondClaim, /second write failed/);
+    assert.equal(Object.hasOwn(store.data.inflight, "msg-1"), true);
+    assert.equal(Object.hasOwn(store.data.inflight, "msg-2"), false);
+
+    const afterFirstFailure = await ThreadStore.open(statePath, { messageLimit: 10 });
+    assert.equal(Object.hasOwn(afterFirstFailure.data.inflight, "msg-1"), true);
+    assert.equal(Object.hasOwn(afterFirstFailure.data.inflight, "msg-2"), false);
+
+    let failWriteStarted;
+    let releaseFailWrite;
+    const failWriteGate = new Promise((resolve) => { releaseFailWrite = resolve; });
+    const failWriteReady = new Promise((resolve) => { failWriteStarted = resolve; });
+    let phaseTwoCall = 0;
+    store.writeSnapshot = async (serialized) => {
+      phaseTwoCall += 1;
+      if (phaseTwoCall === 1) {
+        failWriteStarted();
+        await failWriteGate;
+        throw new Error("first write failed");
+      }
+      return realWriteSnapshot(serialized);
+    };
+
+    const failingClaim = store.claimMessage("msg-3");
+    await failWriteReady;
+    const followUpSave = store.setChat("chat-1", { threadId: "thread-1" });
+    releaseFailWrite();
+
+    await assert.rejects(failingClaim, /first write failed/);
+    await followUpSave;
+    assert.equal(Object.hasOwn(store.data.inflight, "msg-3"), false);
+
+    const reopened = await ThreadStore.open(statePath, { messageLimit: 10 });
+    assert.equal(Object.hasOwn(reopened.data.inflight, "msg-1"), true);
+    assert.equal(Object.hasOwn(reopened.data.inflight, "msg-3"), false);
+    assert.equal((await reopened.getChat("chat-1")).threadId, "thread-1");
+  } finally {
+    await rm(dir, { recursive: true, force: true });
+  }
+});
+
+test("synchronous serialization failure rolls back claim before follow-up save", async () => {
+  const dir = await mkdtemp(path.join(tmpdir(), "codewhale-bridge-sync-fail-"));
+  try {
+    const statePath = path.join(dir, "thread-map.json");
+    const store = 
```

---

### Incident Patch 3: `f057010a` (2026-12-23)
**Commit Message**: fix(skill-install): keep nested header maps nested

Review of the wave found that the next-line scalar handling from #7937 also took a quoted first child, a multi-line flow map, or a key containing a colon as a scalar. The siblings that followed were then read as top-level keys, so a nested name could replace the skill's own name.

A next line is now read as a scalar only when it is a plain or complete quoted scalar. The code this made unreachable is removed.

On macOS: the new test failed before the change and passes after; skill-install 68 passed, skills 209 passed, clippy clean for skill-install.

Co-Authored-By: Claude Sonnet 5.6 <[REDACTED_EMAIL]>

**File**: `crates/skill-install/src/frontmatter.rs` (modified, +44/-38)
```diff
@@ -391,42 +391,22 @@ pub fn parse_frontmatter(content: &str) -> std::result::Result<Option<Frontmatte
             } else if value.is_empty()
                 && next_non_comment_index(&lines, i + 1).is_some_and(|next_idx| {
                     let next = lines[next_idx];
-                    indentation(next) > indent && !looks_like_mapping_entry(yaml_trim(next))
+                    indentation(next) > indent && is_next_line_scalar(yaml_trim(next))
                 })
             {
                 let first_idx = next_non_comment_index(&lines, i + 1).unwrap();
                 let first_raw = yaml_trim(lines[first_idx]);
                 i = first_idx + 1;
                 if first_raw.starts_with(['"', '\'']) {
-                    let parsed = yaml_rust2::YamlLoader::load_from_str(first_raw)
-                        .ok()
-                        .and_then(|documents| match documents.as_slice() {
-                            [yaml_rust2::Yaml::String(text)] => Some(text.clone()),
-                            _ => None,
-                        })
-                        .unwrap_or_else(|| {
-                            first_raw
-                                .strip_prefix('"')
-                                .and_then(|v| v.strip_suffix('"'))
-                                .or_else(|| {
-                                    first_raw
-                                        .strip_prefix('\'')
-                                        .and_then(|v| v.strip_suffix('\''))
-                                })
-                                .unwrap_or(first_raw)
-                                .to_string()
-                        });
-                    metadata.insert(key, parsed);
+                    if let Ok(documents) = yaml_rust2::YamlLoader::load_from_str(first_raw)
+                        && let [yaml_rust2::Yaml::String(parsed)] = documents.as_slice()
+                    {
+                        metadata.insert(key, parsed.clone());
+                    }
                 } else {
-                    let (stripped, mut ended_by_comment) =
-                        if first_raw.starts_with(['[', '{', '&', '!']) {
-                            (first_raw, true)
-                        } else {
-                            let s = strip_yaml_inline_comment(first_raw);
-                            (s, s.len() < first_raw.len())
-                        };
+                    let stripped = strip_yaml_inline_comment(first_raw);
                     let mut text = stripped.to_string();
-                    if !ended_by_comment {
+                    if stripped.len() == first_raw.len() {
                         while let Some(next) = lines.get(i) {
                             let trimmed = yaml_trim(next);
                             if trimmed.is_empty() || indentation(next) <= indent {
@@ -441,15 +421,13 @@ pub fn parse_frontmatter(content: &str) -> std::result::Result<Option<Frontmatte
                                     text.push_str(part);
                                 }
                                 if part.len() < trimmed.len() {
-                                    ended_by_comment = true;
                                     i += 1;
                                     break;
                                 }
                             }
                             i += 1;
                         }
                     }
-                    let _ = ended_by_comment;
                     metadata.insert(key, text);
                 }
             } else if value.is_empty() {
@@ -573,17 +551,20 @@ fn next_non_comment_index(lines: &[&str], mut idx: usize) -> Option<usize> {
     None
 }
 
-fn looks_like_mapping_entry(line: &str) -> bool {
-    if line.starts_with(['"', '\'', '[', '{', '&', '!']) {
+fn is_next_line_scalar(line: &str) -> bool {
+    if line.starts_with(['{', '[', '&', '!']) {
         return false;
     }
-    let bytes = line.as_bytes();
-    for (idx, &b) in bytes.iter().enumerate() {
-        if b == b':' {
-            return idx + 1 == bytes.len() || matches!(bytes[idx + 1], b' ' | b'\t');
-        }
+    if line.starts_with(['"', '\'']) {
+        return matches!(
+            yaml_rust2::YamlLoader::load_from_str(line).as_deref(),
+            Ok([yaml_rust2::Yaml::String(_)])
+        );
     }
-    false
+    !strip_yaml_inline_comment(line)
+        .split(':')
+        .skip(1)
+        .any(|rest| rest.is_empty() || rest.starts_with([' ', '\t']))
 }
 
 fn strip_yaml_inline_comment(value: &str) -> &str {
@@ -846,4 +827,29 @@ dependencies:
         assert_eq!(nbsp["description"], "\u{00a0}#docs");
         assert_eq!(nbsp["license"], "caf\u{00e9}\u{00a0}");
     }
+
+    #[test]
+    fn nested_maps_stay_nested_whatever_their_first_child_looks_like() {
+        for header in [
+            "metadata:\n  \"author\": x\n  name: evil",
+            "metadata:\n  {\n    \"openclaw\": {}\n  }\n  name: evil",
+            "metadata:\n  x:y: 1\n  
```

#### Recent Merged Pull Requests:
- **PR #7941** (2026-12-23): fix(bridge-core): roll back failed message claims and isolate coalesced saves (@NieZhuZhu)
- **PR #7940** (2026-12-23): fix(hooks): prevent saturated webhooks from stalling local outbox appends (@NieZhuZhu)
- **PR #7939** (2026-12-23): fix(dingtalk-bridge): refresh expired reply route when outbox is full (@NieZhuZhu)
- **PR #7938** (2026-12-23): fix(weixin-bridge): reject non-2xx timeout responses in apiGet so QR login retries (@NieZhuZhu)
- **PR #7937** (2026-12-23): fix(skill-install): strip YAML inline comments from unquoted frontmatter scalars (@NieZhuZhu)
- **PR #7935** (2026-12-23): fix: align MiMo key checks, relay lock contention and Fleet labels (@Hmbown)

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

## X. align MiMo key checks, relay lock contention and Fleet labels

**RULE**:
When implementing operations in `changes/fleet-event-label-summary.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in codewhale-hq/Codewhale. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c85a41e1`: align MiMo key checks, relay lock contention and Fleet labels. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `changes/fleet-event-label-summary.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
---
section: Fixed
issues: #7919
---
Fleet worker event labels keep a long Completed summary to a short one-line excerpt while the full answer stays in the event payload.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c85a41e1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
