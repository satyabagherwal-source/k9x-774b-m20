# Domain G — Architecture Intelligence: Architecture Intelligence: flox-flox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "flox-flox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T01:08:59.487Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-flox-flox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flox-flox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T01:08:59.487Z`  
> **Learning ID**: `LEARN-EVO-flox-flox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from flox-flox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/flox-flox-learnings.md`  
> **Source**: github ([https://github.com/flox/flox](https://github.com/flox/flox))  
> **Source Version**: `40822e67`  
> **License**: GPL-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T01:07:59.938Z  
> **Learning ID**: `learn-github-flox-flox`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): flox/flox

> **Canonical Artifact**: `07_PROJECT_LEARNING/flox-flox-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/flox/flox](https://github.com/flox/flox))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-08T01:07:59.831Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `flox/flox`
- **Description**: The Deterministic Foundation for your SDLC
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4228 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cli/catalog-api-v1/src/hooks.rs`
```
use std::sync::Arc;
use std::time::Duration;

use chrono::{DateTime, Utc};
use progenitor_client::{ClientHooks, ClientInfo, Error, OperationInfo};
use reqwest::StatusCode;
use reqwest::header::RETRY_AFTER;
use tracing::warn;

const MAX_SERVICE_UNAVAILABLE_RETRIES: usize = 2;
const DEFAULT_SERVICE_UNAVAILABLE_RETRY_DELAY: Duration = Duration::from_secs(2);

fn parse_retry_after(value: &str, now: DateTime<Utc>) -> Option<Duration> {
    if let Ok(seconds) = value.parse::<u64>() {
        return Some(Duration::from_secs(seconds));
    }

    let Ok(retry_at) = DateTime::parse_from_rfc2822(value) else {
        return None;
    };
    Some(
        retry_at
            .with_timezone(&Utc)
            .signed_duration_since(now)
            .to_std()
            .unwrap_or_default(),
    )
}

fn retry_after_delay(response: &reqwest::Response) -> Duration {
    let Some(value) = response.headers().get(RETRY_AFTER) else {
        return DEFAULT_SERVICE_UNAVAILABLE_RETRY_DELAY;
    };
    let Ok(value) = value.to_str() else {
        warn!(
            retry_after = ?value,
            "Retry-After header is not valid text; using the default retry delay"
        );
        return DEFAULT_SERVICE_UNAVAILABLE_RETRY_DELAY;
    };
    parse_retry_after(value, Utc::now()).unwrap_or_else(|| {
        warn!(
            retry_after = value,
            "Could not parse Retry-After header; using the default retry delay"
        );
        DEFAULT_SERVICE_UNAVAILABLE_RETRY_DELAY
    })
}

/// Per-instance request hooks embedded in the generated `Client` via
/// `with_inner_type`.
///
/// This replaces the former global `Mutex<Option<Hook>>` in
/// `pre_request_hook.rs`, giving each `Client` instance its own hook without
/// shared mutable state.
///
/// # Error handling
///
/// The `pre_request` hook is infallible by design: errors (e.g. a failed
/// Kerberos token acquisition) are silently swallowed and the request proceeds
/// without the auth header. This means auth failures will surface as HTTP 401
/// responses rather than client-side errors. Keep this in mind when debugging
/// authentication issues.
pub struct RequestHooks {
    pub pre_request: Arc<dyn Fn(&mut reqwest::Request) + Send + Sync>,
}

impl Clone for RequestHooks {
    fn clone(&self) -> Self {
        Self {
            pre_request: Arc::clone(&self.pre_request),
        }
    }
}

impl std::fmt::Debug for RequestHooks {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.debug_struct("RequestHooks")
            .field("pre_request", &"<closure>")
            .finish()
    }
}

impl Default for RequestHooks {
    fn default() -> Self {
        Self {
            pre_request: Arc::new(|_| {}),
        }
    }
}

impl ClientHooks<RequestHooks> for crate::Client {
    async fn pre<E>(
        &self,
        request: &mut reqwest::Request,
        _info: &OperationInfo,
    ) -> Result<(), Error<E>> {
        (self.inner.pre_request)(request);
        Ok(())
    }

    async fn exec(
        &self,
        request: reqwest::Request,
        _info: &OperationInfo,
    ) -> reqwest::Result<reqwest::Response> {
        let mut request = request;
        for attempt in 0..=MAX_SERVICE_UNAVAILABLE_RETRIES {
            let retry_request = request.try_clone();
            let response = self.client().execute(request).await?;
            if response.status() != StatusCode::SERVICE_UNAVAILABLE
                || attempt == MAX_SERVICE_UNAVAILABLE_RETRIES
            {
                return Ok(response);
            }

            let Some(next_request) = retry_request else {
                return Ok(response);
            };
            tokio::time::sleep(retry_after_delay(&response)).await;
            request = next_request;
        }

        unreachable!("retry loop always returns on its final attempt")
    }
}

#[cfg(test)]
mod tests {
    use chrono::TimeZone;

    use super::*;

    #[test]
    fn retry_after_parses_seconds() {
        let now = Utc.with_ymd_and_hms(2026, 9, 4, 12, 0, 0).unwrap();

        assert_eq!(
            parse_retry_after("12", now),
            Some(Duration::from_secs(12))
        );
    }

    #[test]
    fn retry_after_parses_http_date() {
        let now = Utc.with_ymd_and_hms(2026, 9, 4, 12, 0, 0).unwrap();

        assert_eq!(
            parse_retry_after("Fri, 04 Sep 2026 12:00:12 GMT", now),
            Some(Duration::from_secs(12))
        );
    }

    #[test]
    fn retry_after_distinguishes_past_dates_from_invalid_values() {
        let now = Utc.with_ymd_and_hms(2026, 9, 4, 12, 0, 0).unwrap();

        assert_eq!(
            (
                parse_retry_after("Fri, 04 Sep 2026 11:59:59 GMT", now),
                parse_retry_after("not a delay", now),
            ),
            (Some(Duration::ZERO), None)
        );
    }
}

```

### Core Architecture Module: `cli/factory-api-v1/src/hooks.rs`
```
use std::sync::Arc;

use progenitor_client::{ClientHooks, Error, OperationInfo};

/// Per-instance request hooks embedded in the generated `Client` via
/// `with_inner_type`. Each `Client` instance owns its own hook without
/// shared mutable state.
///
/// # Error handling
///
/// The `pre_request` hook is infallible by design: errors (e.g. a failed
/// Kerberos token acquisition) are silently swallowed and the request proceeds
/// without the auth header. This means auth failures will surface as HTTP 401
/// responses rather than client-side errors. Keep this in mind when debugging
/// authentication issues.
pub struct RequestHooks {
    pub pre_request: Arc<dyn Fn(&mut reqwest::Request) + Send + Sync>,
}

impl Clone for RequestHooks {
    fn clone(&self) -> Self {
        Self {
            pre_request: Arc::clone(&self.pre_request),
        }
    }
}

impl std::fmt::Debug for RequestHooks {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.debug_struct("RequestHooks")
            .field("pre_request", &"<closure>")
            .finish()
    }
}

impl Default for RequestHooks {
    fn default() -> Self {
        Self {
            pre_request: Arc::new(|_| {}),
        }
    }
}

impl ClientHooks<RequestHooks> for crate::Client {
    async fn pre<E>(
        &self,
        request: &mut reqwest::Request,
        _info: &OperationInfo,
    ) -> Result<(), Error<E>> {
        (self.inner.pre_request)(request);
        Ok(())
    }
}

```

### Core Architecture Module: `cli/flox-activations/src/hook.rs`
```
//! Shell-specific hook registration code for auto-activation.
//!
//! The generated code registers a prompt hook that calls `flox hook-env`
//! on every prompt, matching the behavior of direnv. The hook only
//! fires in interactive shells (via PROMPT_COMMAND, precmd, fish_prompt),
//! so it naturally does not trigger in non-interactive (e.g. `bash -c`) contexts.
//!
//! Each hook passes the interactive shell's PID (`$$` / `$fish_pid`) so
//! `hook-env` can find this shell's prompt-hook action file, plus the shell's
//! `_FLOX_INVOCATION_TYPES` map so `hook-env` knows which of the layers it
//! pops were activated by this shell — and with which invocation type.
//! `_FLOX_INVOCATION_TYPES` is a shell-local JSON array with one entry per
//! activation performed by this shell, keyed by environment pointer; each
//! activation's startup script records an entry (see `gen_rc`), and the
//! deactivation emitters (`hook-env`, `flox deactivate --print-script`)
//! receive the map, take the entry for each layer they deactivate, and write
//! back the remainder as a plain variable update. Because it is not
//! exported, a subshell — which inherits the activation's exported
//! environment without ever attaching to the activation — has an empty
//! map, and that is how `hook-env` knows not to emit a
//! `flox-activations detach` for layers this shell never attached to.
//!
//! That only covers a subshell that is a separate process. A forked subshell
//! (`( cd .. )`, a command substitution, zsh's own `cd` completion) inherits
//! the map, and `$$` there still expands to the parent's PID. zsh's chpwd
//! functions and tcsh's `cwdcmd` alias run in such a fork when it changes
//! directory, so a hook that acted there would detach the parent shell from
//! an activation it is still using, or attach it to one it never entered,
//! while the environment changes die with the fork. Both hooks therefore do
//! nothing in a fork: zsh checks `ZSH_SUBSHELL`, and tcsh, which has no such
//! variable, has `hook-env` compare its parent PID with `--shell-pid`. bash
//! only runs the hook from `PROMPT_COMMAND`, which a fork never evaluates,
//! and fish has no forked subshells.
//!
//! `flox_bin` is the path an upgrade replaces, not the store path of the
//! running binary (see `FLOX_BIN_FOR_SHELL` in the `flox` crate). It is
//! user-controlled text, so each hook escapes it for its shell, and `command`
//! (`exec` in tcsh, which only alias-expands the first word) keeps a user
//! function or alias named `flox` from injecting output into the text the
//! hook evals.
//!
//! Each hook also exports [`PROMPT_HOOK_VERSION_ENV`] =
//! `<version>:true` at registration time (top level, so it is set before the
//! first prompt); subshell activations export `<version>:false` instead (see
//! `gen_rc`). It is exported, unlike `_FLOX_INVOCATION_TYPES`, so a
//! subprocess such as `flox deactivate` can confirm a compatible hook is set
//! up before writing an action file the hook would otherwise never consume.

use std::borrow::Cow;

use flox_core::activate::context::AutoActivateFishMode;
use flox_core::activate::vars::{FLOX_INVOCATION_TYPES_VAR, FLOX_INVOCATION_TYPES_WIRE_VAR};
use flox_core::hook_actions::{PROMPT_HOOK_VERSION_ENV, prompt_hook_marker_value};
use indoc::formatdoc;

pub fn bash_hook(flox_bin: &str) -> String {
    let flox_bin = shell_escape::escape(Cow::Borrowed(flox_bin));
    let marker = prompt_hook_marker_value(true);
    // Before 5.1, Bash runs only element zero of a PROMPT_COMMAND array, so the
    // hook counts only there and is added by prefixing that element, which keeps
    // the user's callback running. Bash 5.1+ runs every element, so the hook
    // counts in any of them. There, it is added to an array as its own element,
    // which keeps `$_` and PIPESTATUS intact for the user's callbacks; a string
    // is prefixed.
    //
    // Every in-place activation registers again, including each one the hook
    // itself performs, so missing an existing hook adds calls to every prompt.
    // Two external integrations rewrite PROMPT_COMMAND after the hook registers,
    // so we hardcode an exception for each:
    //
    // 1. VS Code's shell integration moves element zero's text into
    //    `__vsc_original_prompt_command` and replaces it with the
    //    `__vsc_prompt_cmd_original` function, which runs that text. The saved
    //    text counts only while that function is still element zero.
    // 2. bash-preexec, which iTerm2 also bundles, joins commands with newlines,
    //    so newlines count as separators. Its own lines aren't matched because
    //    they differ between versions.
    //
    // Other layouts that hide the hook, such as Starship's or a command beside
    // VS Code's function, get one extra call per prompt. `_flox_hook` alone on a
    // line of quoted data counts as registered; we accept that to keep this
    // simple.
    //
    // The version test asks for old Bash, so that if it ever fails, Bash 5.1+ is
    // unaffected. The check runs in a subshell so that it leaves no variables
    // behind.
    formatdoc!(
        r#"
        export {PROMPT_HOOK_VERSION_ENV}={marker};
        _flox_hook() {{
          local _prev_exit=$?;
          local _flox_vars;
          _flox_vars="$(command {flox_bin} hook-env --shell bash --shell-pid $$ --invocation-types "${{{FLOX_INVOCATION_TYPES_VAR}:-}}")";
          trap -- '' SIGINT;
          eval "$_flox_vars";
          trap - SIGINT;
          return $_prev_exit;
        }};
        if ! (
          _flox_nl=$'\n';
          if (( BASH_VERSINFO[0] < 5 || (BASH_VERSINFO[0] == 5 && BASH_VERSINFO[1] < 1) )); then
            _flox_commands="${{PROMPT_COMMAND:-}}";
          else
            builtin printf -v _flox_commands '%s;' "${{PROMPT_COMMAND[@]:-}}";
          fi;
          if [[ "${{PROMPT_COMMAND:-}}" == "__vsc_prompt_cmd_original" ]]; then
            _flox_commands="$_flox_commands;${{__vsc_original_prompt_command:-}}";
          fi;
          _flox_commands=";${{_flox_commands//$_flox_nl/;}};";
          [[ "${{_flox_commands//; /;}}" == *";_flox_hook;"* ]];
        ); then
          if (( BASH_VERSINFO[0] < 5 || (BASH_VERSINFO[0] == 5 && BASH_VERSINFO[1] < 1) )) || [[ "$(declare -p PROMPT_COMMAND 2>&1)" != "declare -a"* ]]; then
            PROMPT_COMMAND="_flox_hook${{PROMPT_COMMAND:+;$PROMPT_COMMAND}}";
          else
            PROMPT_COMMAND=(_flox_hook "${{PROMPT_COMMAND[@]}}");
          fi;
        fi;
        "#
    )
}

// Unlike bash, zsh restores $? before calling each precmd function
// independently, so we don't need to save/restore it ourselves.
//
// The `ZSH_SUBSHELL` check keeps the hook out of forked subshells (see the
// module docs).
pub fn zsh_hook(flox_bin: &str) -> String {
    let flox_bin = shell_escape::escape(Cow::Borrowed(flox_bin));
    let marker = prompt_hook_marker_value(true);
    formatdoc!(
        r#"
        export {PROMPT_HOOK_VERSION_ENV}={marker};
        _flox_hook() {{
          if (( ZSH_SUBSHELL )); then return; fi;
          local _flox_vars;
          _flox_vars="$(command {flox_bin} hook-env --shell zsh --shell-pid $$ --invocation-types "${{{FLOX_INVOCATION_TYPES_VAR}:-}}")";
          trap -- '' SIGINT;
          eval "$_flox_vars";
          trap - SIGINT;
        }};
        typeset -ag precmd_functions;
        if (( ! ${{+functions[_flox_hook]}} )) || (( ! ${{precmd_functions[(I)_flox_hook]}} )); then
          precmd_functions=(_flox_hook $precmd_functions);
        fi;
        typeset -ag chpwd_functions;
        if (( ! ${{chpwd_functions[(I)_flox_hook]}} )); then
          chpwd_functions=(_flox_hook $chpwd_functions);
        fi;
        "#
    )
}

pub fn fish_hook(flox_bin: &str, auto_activate_fish_mode: Option<AutoActivateFishMode>) -> String {
    // Fish's command substitution (flox activate) collapses newlines to spaces,
    // so semicolons are required as statement delimiters to survive. The
    // newlines are kept for readability — fish treats them as whitespace.
    //
    // The hook-env output is applied with `eval`, not `| source`: in fish,
    // `exit` in a sourced file only skips the rest of that file and does NOT
    // exit the shell, so the `exit;` script emitted for deactivating an
    // interactive (subshell) activation would be silently swallowed. `eval`
    // runs in the function's own context, where `exit` does exit the shell —
    // matching the bash/zsh hooks, which eval for the same reason.
    // `string collect` folds the output into a single argument, preserving
    // newlines; on empty output it yields no argument and `eval` is a no-op.
    //
    // Fish doesn't parse nested `function...end` blocks properly when the
    // code arrives via eval with collapsed newlines, so we can't nest the
    // PWD hook inside the prompt handler like direnv does. Instead, all
    // three functions are defined at the top level, and a flag variable
    // (_flox_pwd_hook_active) gates the PWD hook's behavior.
    //
    // The mode is read at runtime from $FLOX_AUTO_ACTIVATE_FISH_MODE,
    // matching direnv's `direnv_fish_mode` pattern. This lets the user
    // change modes without re-activating. Values:
    //   - eval_on_arrow (default when unset): PWD hook fires immediately
    //     during interactive prompt use but not during command execution.
    //   - eval_after_arrow: PWD hook sets a flag; evaluation is deferred
    //     until before the next command executes (fish_preexec).
    //   - disable_arrow: no PWD reaction; only prompt-based evaluation.
    let flox_bin = shell_escape::escape(Cow::Borrowed(flox_bin));
    let marker = prompt_hook_marker_value(true);
    let mode = auto_activate_fish_mode.map_or_else(String::new, |mode| {
        format!("set -gx FLOX_AUTO_ACTIVATE_FISH_MODE {mode};\n")
    });
    formatdoc!(
        r#"
        {mode}set -gx {PROMPT_HOOK_VERSION_ENV} {marker};
        function _flox_hook --on-event fish_prompt;
    
```

### Core Architecture Module: `cli/flox-core/src/activate/context.rs`
```
use std::path::PathBuf;
use std::str::FromStr;

use serde::{Deserialize, Serialize};
use shell_gen::ShellWithPath;
use uuid::Uuid;

pub use super::mode::ActivateMode;

/// Context needed to attach to a start of an environment
/// Note that store path is not included, as the executive needs to attach to
/// the latest ready store path when starting process-compose
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AttachCtx {
    /// The path to the environment symlink
    pub env: String,

    /// The cache path for the environment
    pub env_cache: PathBuf,

    /// The environment description
    pub env_description: String,

    /// Active environments tracking (JSON array)
    pub flox_active_environments: String,

    /// Prompt color 1
    pub prompt_color_1: String,

    /// Prompt color 2
    pub prompt_color_2: String,

    /// Prompt environments string
    pub flox_prompt_environments: String,

    /// Whether to set prompt
    pub set_prompt: bool,

    /// CUDA detection enabled
    pub flox_env_cuda_detection: String,

    /// Whether this activation puts the environment's sbin directory on PATH.
    /// Defaults to false when deserializing contexts serialized by older
    /// versions (e.g. containerize payloads).
    #[serde(default)]
    pub add_sbin: bool,

    /// Path to the interpreter (activate scripts)
    pub interpreter_path: PathBuf,
}

/// Additional context for project-based activations.
/// Includes project paths, logging, and service management.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AttachProjectCtx {
    /// The project path for the environment
    pub env_project: PathBuf,

    /// The path to the environment .flox directory
    pub dot_flox_path: PathBuf,

    /// Environment log directory
    pub flox_env_log_dir: PathBuf,

    /// Path to process-compose binary
    pub process_compose_bin: PathBuf,

    /// Services socket path
    pub flox_services_socket: PathBuf,

    /// Services to start with a new process-compose instance.
    /// When non-empty, flox-activations will start a new process-compose and start these services.
    pub services_to_start: Vec<String>,
}

/// Full activation context for activations.
/// For containers, project is None; for normal activations, it includes logging and services.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ActivateCtx {
    /// Store path for activation
    pub flox_activate_store_path: String,

    pub attach_ctx: AttachCtx,

    /// Project context for logging and services
    pub project_ctx: Option<AttachProjectCtx>,

    /// Base directory for this environment's activation state.
    pub activation_state_dir: PathBuf,

    /// The activation mode (dev or run)
    pub mode: ActivateMode,

    /// Path to the shell executable
    pub shell: ShellWithPath,

    /// The invocation type (interactive, command, etc.)
    /// None when determined at runtime (e.g., containers)
    pub invocation_type: Option<InvocationType>,

    /// The activated environment's pointer as serialized in
    /// `_FLOX_ACTIVE_ENVIRONMENTS`, used to key its `_FLOX_INVOCATION_TYPES`
    /// entry. Empty when there is no activation state to key against
    /// (e.g. containers).
    #[serde(default)]
    pub env_pointer: String,

    /// Whether to clean up the context file after reading it.
    pub remove_after_reading: bool,

    /// The metrics UUID for this installation.
    /// When Some, Sentry is initialized with this user ID.
    /// When None, metrics are disabled and Sentry is not initialized.
    #[serde(default)]
    pub metrics_uuid: Option<Uuid>,

    /// Passthrough for config.disable_hook.unwrap_or(false)
    #[serde(default)]
    pub disable_hook: bool,

    /// The command the generated hook code runs to reach flox (see
    /// `FLOX_BIN_FOR_SHELL` in the `flox` crate).
    #[serde(default)]
    pub flox_bin: String,

    /// Controls how the fish shell hook responds to directory changes.
    #[serde(default)]
    pub auto_activate_fish_mode: Option<AutoActivateFishMode>,

    /// Whether this activation announces itself by naming the environment on
    /// stderr once it is in effect.
    ///
    /// Resolved by the `flox` crate because the decision depends on state only
    /// the caller has: the user's real verbosity and whether the environment
    /// was already active. Defaults to `false` so a context file written by an
    /// older Flox stays quiet rather than gaining output the writer never
    /// asked for.
    #[serde(default)]
    pub announce_activation: bool,
}

/// Fish shell hook mode, matching direnv's `direnv_fish_mode` values.
#[derive(
    Clone, Copy, Debug, Default, Deserialize, derive_more::Display, Serialize, PartialEq, Eq,
)]
#[serde(rename_all = "snake_case")]
pub enum AutoActivateFishMode {
    /// Evaluate on prompt and immediately on PWD change (default).
    #[default]
    #[display("eval_on_arrow")]
    EvalOnArrow,
    /// Evaluate on prompt; defer PWD-change evaluation until before the next command.
    #[display("eval_after_arrow")]
    EvalAfterArrow,
    /// Evaluate on prompt only; ignore directory changes.
    #[display("disable_arrow")]
    DisableArrow,
}

#[derive(Clone, Debug, Deserialize, Eq, PartialEq, Serialize)]
#[serde(rename_all = "lowercase")]
pub enum InvocationType {
    InPlace,
    Interactive,
    ShellCommand(String),
    ExecCommand(Vec<String>),
}

impl InvocationType {
    pub fn is_in_place(&self) -> bool {
        matches!(self, Self::InPlace)
    }

    pub fn kind(&self) -> InvocationKind {
        match self {
            Self::InPlace => InvocationKind::InPlace,
            Self::Interactive => InvocationKind::Interactive,
            Self::ShellCommand(_) => InvocationKind::ShellCommand,
            Self::ExecCommand(_) => InvocationKind::ExecCommand,
        }
    }
}

/// Drops the user command wrapped by `ShellCommand` and `ExecCommand` so we can
/// roundtrip with InvocationKind
impl std::fmt::Display for InvocationType {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{}", self.kind())
    }
}

#[derive(
    Clone,
    Copy,
    Debug,
    derive_more::Display,
    derive_more::FromStr,
    Eq,
    PartialEq,
    Serialize,
    Deserialize,
)]
#[display(rename_all = "lowercase")]
#[from_str(rename_all = "lowercase")]
#[serde(rename_all = "lowercase")]
pub enum InvocationKind {
    InPlace,
    Interactive,
    ShellCommand,
    ExecCommand,
}

/// One entry of [`InvocationTypes`]: the invocation type of an activation
/// the calling shell performed, keyed by the environment pointer as it
/// appears in `_FLOX_ACTIVE_ENVIRONMENTS`. The pointer is kept as an opaque
/// JSON value (its Rust type lives in flox-rust-sdk); keys are compared by
/// value, so JSON object key order does not matter.
#[derive(Clone, Debug, Deserialize, Eq, PartialEq, Serialize)]
pub struct InvocationTypeEntry {
    pub env: serde_json::Value,
    pub invocation_type: InvocationKind,
}

/// The parsed value of `_FLOX_INVOCATION_TYPES` (see
/// [`super::vars::FLOX_INVOCATION_TYPES_VAR`]): for each activation the
/// calling shell performed, the invocation type keyed by environment
/// pointer. A JSON array on the wire. An empty value parses to an empty map
/// and means the same as not passing the value at all — the shell performed
/// no activations.
#[derive(Clone, Debug, Default, Eq, PartialEq)]
pub struct InvocationTypes(pub Vec<InvocationTypeEntry>);

impl InvocationTypes {
    /// Remove and return the entry for `env`, if any.
    ///
    /// Callers emitting a deactivation script take one entry per layer
    /// popped off the activation stack and then write the remainder back to
    /// the shell variable in one update. A missing entry means the calling
    /// shell did not perform that activation (it inherited the layer), so
    /// the layer's script must not detach.
    pub fn take(&mut self, env: &serde_json::Value) -> Option<InvocationKind> {
        let idx = self.0.iter().position(|entry| &entry.env == env)?;
        Some(self.0.remove(idx).invocation_type)
    }

    /// Record an entry for `env` unless one already exists.
    ///
    /// Keeping the original entry covers repeat activations of an
    /// already-active environment: re-attaching in place must not downgrade
    /// an `interactive` entry, or `flox deactivate` would restore in place
    /// instead of exiting the session. The reverse — an interactive
    /// activation of an already-active environment — fails in the CLI
    /// before any script is generated.
    pub fn insert_if_absent(&mut self, env: serde_json::Value, invocation_type: InvocationKind) {
        if !self.0.iter().any(|entry| entry.env == env) {
            self.0.push(InvocationTypeEntry {
                env,
                invocation_type,
            });
        }
    }

    pub fn is_empty(&self) -> bool {
        self.0.is_empty()
    }
}

impl FromStr for InvocationTypes {
    type Err = serde_json::Error;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let trimmed = s.trim();
        if trimmed.is_empty() {
            Ok(Self::default())
        } else {
            Ok(Self(serde_json::from_str(trimmed)?))
        }
    }
}

/// The wire format for [`super::vars::FLOX_INVOCATION_TYPES_VAR`]: a compact
/// JSON array. Round-trips with [`FromStr`].
impl std::fmt::Display for InvocationTypes {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        let json = serde_json::to_string(&self.0).map_err(|_| std::fmt::Error)?;
        f.write_str(&json)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn invocation_type_display_round_trips_to_kind() {
        let cases = [
            (InvocationType::InPlace, InvocationKind::InPlace),
            (InvocationType::Interactive, InvocationKind::Interactive),
            (
                InvocationType::ShellCommand("echo hi".to_string()),
                I
```

### Core Architecture Module: `cli/flox-core/src/activate/mod.rs`
```
pub mod context;
pub mod mode;
pub mod vars;

```

### Core Architecture Module: `cli/flox-core/src/activate/mode.rs`
```
use std::fmt::Display;
use std::str::FromStr;

use schemars::JsonSchema;
use serde::{Deserialize, Serialize};

#[derive(
    Debug, Clone, Serialize, Deserialize, Hash, PartialEq, Eq, Ord, PartialOrd, Default, JsonSchema,
)]
#[serde(rename_all = "kebab-case")]
#[cfg_attr(any(test, feature = "tests"), derive(proptest_derive::Arbitrary))]
pub enum ActivateMode {
    #[default]
    Dev,
    Run,
}

impl Display for ActivateMode {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            ActivateMode::Dev => write!(f, "dev"),
            ActivateMode::Run => write!(f, "run"),
        }
    }
}

#[derive(Debug, thiserror::Error)]
#[error("not a valid activation mode")]
pub struct ActivateModeParseError;

impl FromStr for ActivateMode {
    type Err = ActivateModeParseError;

    fn from_str(s: &str) -> std::result::Result<Self, Self::Err> {
        match s {
            "dev" => Ok(ActivateMode::Dev),
            "run" => Ok(ActivateMode::Run),
            _ => Err(ActivateModeParseError),
        }
    }
}

```

### Core Architecture Module: `cli/flox-core/src/activate/vars.rs`
```
// The FLOX_* variables which follow are currently updated by the CLI as it
// activates new environments, and they are consequently *not* updated with
// manual invocations of the activation script. We want the activation script
// to eventually have feature parity with the CLI, so in future we will need
// to migrate this logic to the activation script itself.

/// The environments active in this shell, as a JSON array of serialized
/// environment metadata (`UninitializedEnvironment` in `flox-rust-sdk`), most
/// recently activated first. Set by `flox activate`; read wherever an active
/// environment must be reopened (e.g. `flox deactivate`, the prompt hook) and
/// printed to users by `flox envs`.
pub const FLOX_ACTIVE_ENVIRONMENTS_VAR: &str = "_FLOX_ACTIVE_ENVIRONMENTS";

/// Numeric log verbosity for the `flox-activations` binary, exported by the
/// CLI from its own verbosity so subprocess logging matches `flox -v` levels.
/// Overridden by `RUST_LOG` when both are set.
pub const FLOX_ACTIVATIONS_VERBOSITY_VAR: &str = "_FLOX_ACTIVATIONS_VERBOSITY";

/// Numeric log verbosity for the executive subsystem's log file, deliberately
/// separate from [`FLOX_ACTIVATIONS_VERBOSITY_VAR`] so that `flox activate -v`
/// does not change what the long-lived executive process records.
pub const FLOX_EXECUTIVE_VERBOSITY_VAR: &str = "_FLOX_EXECUTIVE_VERBOSITY";

/// Project directories whose environments the prompt hook auto-activated in
/// this shell, as a JSON array of absolute paths, outermost-first. Maintained
/// by the script `flox hook-env` emits; used to decide which environments to
/// auto-deactivate when the shell leaves their directory.
pub const FLOX_AUTO_ACTIVATED_ENVIRONMENTS_VAR: &str = "_FLOX_AUTO_ACTIVATED_ENVIRONMENTS";

/// The invocation types of the activations performed by *this* shell, as a
/// JSON array of `{env, invocation_type}` entries keyed by the environment
/// pointer as it appears in `_FLOX_ACTIVE_ENVIRONMENTS` (see
/// [`super::context::InvocationTypes`]).
/// Deliberately a shell variable rather than an exported one: a subshell
/// inherits the activation's exported environment but did not attach to the
/// activation itself, and an absent/empty value is how deactivation knows
/// not to emit a `flox-activations detach` for it. Updated by
/// `flox-activations push-invocation-type` from each activation's startup
/// script (only the eval'ing shell can see the current value); passed to
/// `flox hook-env`/`flox deactivate --print-script` by shell code expanding
/// it (a subprocess can't read it from the environment), which take the
/// entry for each layer they deactivate and emit an update writing the
/// remainder back.
pub const FLOX_INVOCATION_TYPES_VAR: &str = "_FLOX_INVOCATION_TYPES";

/// Short-lived exported variable through which tcsh passes the current
/// [`FLOX_INVOCATION_TYPES_VAR`] value to `flox hook-env`,
/// `flox deactivate --print-script-from-env` and
/// `flox-activations push-invocation-type`: raw JSON cannot ride a tcsh
/// backtick command line (globbing and quote-stripping mangle it), so the
/// caller `setenv`s this immediately before the call and `unsetenv`s it
/// immediately after. The other shells pass the value as a quoted argument.
pub const FLOX_INVOCATION_TYPES_WIRE_VAR: &str = "_FLOX_INVOCATION_TYPES_WIRE";

/// Short-lived exported variable through which tcsh passes the environment
/// pointer of the environment being activated to
/// `flox-activations push-invocation-type` (same tcsh constraint and
/// setenv/unsetenv lifetime as [`FLOX_INVOCATION_TYPES_WIRE_VAR`]).
pub const FLOX_INVOCATION_TYPES_PUSH_ENV_VAR: &str = "_FLOX_INVOCATION_TYPES_PUSH_ENV";

/// Project directories the prompt hook must not auto-(re)activate while the
/// shell remains inside them, as a JSON array of absolute paths. An entry is
/// added when an environment is deactivated while the shell is still inside
/// its directory (e.g. by 'flox deactivate') and removed once the shell
/// leaves that directory, so a later re-entry auto-activates again.
pub const FLOX_SUPPRESSED_ENVIRONMENTS_VAR: &str = "_FLOX_SUPPRESSED_ENVIRONMENTS";

```

### Core Architecture Module: `cli/flox-core/src/activations.rs`
```
use std::collections::{BTreeMap, BTreeSet};
use std::fs::{DirBuilder, File};
use std::ops::Deref;
use std::os::unix::fs::{DirBuilderExt, MetadataExt};
use std::path::{Path, PathBuf};

use anyhow::{Context, bail};
use serde::{Deserialize, Serialize};
use serde_json::{Value, json};
use time::OffsetDateTime;
use tracing::{debug, info, trace};

use crate::activate::mode::ActivateMode;
use crate::proc_status::pid_is_running;
use crate::{Version, open_lock_file, path_hash};

const EXECUTIVE_NOT_STARTED: Pid = 0;

type Error = anyhow::Error;
type Pid = i32;
pub type PidWithExpiration = (Pid, Option<OffsetDateTime>);

/// Represents running processes attached to an activation.
/// Attachments take precedence over executive in this representation.
#[derive(Debug, Clone, Eq, PartialEq)]
pub enum RunningProcesses {
    /// One or more shell processes are attached to the activation
    Attachments(Vec<Pid>),
    /// No attachments, but the executive process is running
    Executive(Pid),
}

impl RunningProcesses {
    /// Construct a RunningProcesses enum from separate PID lists.
    /// Filters to running PIDs and applies precedence (attachments > executive).
    fn from_pids(attached_pids: Vec<Pid>, executive_pid: Pid) -> Option<Self> {
        let running_attached: Vec<Pid> = attached_pids
            .into_iter()
            .filter(|pid| pid_is_running(*pid))
            .collect();

        let running_executive = Some(executive_pid)
            .filter(|&pid| pid != EXECUTIVE_NOT_STARTED)
            .filter(|&pid| pid_is_running(pid));

        if !running_attached.is_empty() {
            Some(RunningProcesses::Attachments(running_attached))
        } else {
            running_executive.map(RunningProcesses::Executive)
        }
    }
}

#[derive(Debug, Eq, PartialEq, thiserror::Error)]
pub enum UnsupportedVersion {
    /// ActivationState of unsupported version with running activations.
    WithRunningAttachments { pids: Vec<Pid> },
    /// ActivationState of unsupported version with no running activations but a running executive.
    WithRunningExecutive { pid: Pid },
}

impl UnsupportedVersion {
    pub fn from_running_processes(running: RunningProcesses) -> Self {
        match running {
            RunningProcesses::Attachments(pids) => {
                UnsupportedVersion::WithRunningAttachments { pids }
            },
            RunningProcesses::Executive(pid) => UnsupportedVersion::WithRunningExecutive { pid },
        }
    }
}

impl std::fmt::Display for UnsupportedVersion {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            UnsupportedVersion::WithRunningAttachments { pids } => {
                let pid_list = pids
                    .iter()
                    .map(|i| i.to_string())
                    .collect::<Vec<_>>()
                    .join(", ");

                write!(
                    f,
                    "This environment has already been activated with an incompatible version of 'flox'.\n\n\
                     Exit all activations of the environment and try again.\n\
                     PIDs of the running activations: {pid_list}",
                )
            },
            UnsupportedVersion::WithRunningExecutive { pid: executive_pid } => {
                write!(
                    f,
                    "This environment has already been activated with an incompatible version of 'flox'.\n\n\
                     The executive process is still running.\n\
                     Wait for it to finish, or stop it with: 'kill {executive_pid}'",
                )
            },
        }
    }
}

#[derive(Debug, Eq, PartialEq, thiserror::Error)]
pub enum ModeMismatch {
    /// Mode mismatch with running attachments.
    WithRunningAttachments {
        current_mode: crate::activate::mode::ActivateMode,
        requested_mode: crate::activate::mode::ActivateMode,
        pids: Vec<Pid>,
    },
    /// Mode mismatch with no running attachments but a running executive.
    WithRunningExecutive {
        current_mode: crate::activate::mode::ActivateMode,
        requested_mode: crate::activate::mode::ActivateMode,
        pid: Pid,
    },
}

impl ModeMismatch {
    pub fn from_running_processes(
        current_mode: crate::activate::mode::ActivateMode,
        requested_mode: crate::activate::mode::ActivateMode,
        running: RunningProcesses,
    ) -> Self {
        match running {
            RunningProcesses::Attachments(pids) => ModeMismatch::WithRunningAttachments {
                current_mode,
                requested_mode,
                pids,
            },
            RunningProcesses::Executive(pid) => ModeMismatch::WithRunningExecutive {
                current_mode,
                requested_mode,
                pid,
            },
        }
    }
}

impl std::fmt::Display for ModeMismatch {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            ModeMismatch::WithRunningAttachments {
                current_mode,
                requested_mode,
                pids,
            } => {
                let pid_list = pids
                    .iter()
                    .map(|i| i.to_string())
                    .collect::<Vec<_>>()
                    .join(", ");

                write!(
                    f,
                    "Environment can't be activated in '{requested_mode}' mode while there are existing activations in '{current_mode}' mode\n\n\
                     Exit all activations of the environment and try again.\n\
                     PIDs of the running activations: {pid_list}",
                )
            },
            ModeMismatch::WithRunningExecutive {
                current_mode,
                requested_mode,
                pid,
            } => {
                write!(
                    f,
                    "Environment can't be activated in '{requested_mode}' mode while there are existing activations in '{current_mode}' mode\n\n\
                     The executive process is still running.\n\
                     Wait for it to finish, or stop it with: 'kill {pid}'",
                )
            },
        }
    }
}

#[derive(Clone, Debug, Eq, Hash, PartialEq, Deserialize, Serialize)]
pub struct AttachedPid {
    pub pid: i32,
    /// If Some, the time after which the activation can be cleaned up
    ///
    /// Even if the PID has exited, the activation should not be cleaned up
    /// until an expiration is reached.
    /// Expiration is used to support in-place activations.
    /// For an in-place activation, the `flox activate` command generating the
    /// script that can be evaluated by the shell will exit before the shell has
    /// time to evaluate the script.
    /// In that case, `flox activate` sets an expiration so that the shell has
    /// some time before the activation is cleaned up.
    pub expiration: Option<OffsetDateTime>,
}

/// Acquires the filesystem-based lock on state.json
///
/// The executive's cleanup renames the activation state directory, state.lock
/// included, while it holds this lock (see `rename_state_for_removal` in
/// flox-activations). A process that opened state.lock before the rename would
/// wake up holding a lock on the renamed file, which no longer guards
/// state.json, while a process arriving after the rename locks a new
/// state.lock in a recreated directory. To rule that out, this checks after
/// locking that the locked file is still the one at the lock path, and starts
/// over if it is not.
pub fn acquire_activations_json_lock(
    activations_json_path: impl AsRef<Path>,
) -> Result<File, Error> {
    let lock_path = activations_json_lock_path(activations_json_path);
    let lock_path_parent = lock_path.parent().expect("lock path has parent");

    for _ in 0..MAX_LOCK_ATTEMPTS {
        DirBuilder::new()
            .recursive(true)
            .mode(0o700)
            .create(lock_path_parent)?;
        let lock = match open_lock_file(&lock_path) {
            Ok(lock) => lock,
            // The directory was renamed away after it was created above.
            Err(err) if err.kind() == std::io::ErrorKind::NotFound => continue,
            Err(err) => return Err(err).context("failed to open lockfile"),
        };
        lock.lock().context("failed to lock lockfile")?;

        let locked = lock
            .metadata()
            .context("failed to read metadata of lockfile")?;
        match std::fs::metadata(&lock_path) {
            Ok(current) if (current.dev(), current.ino()) == (locked.dev(), locked.ino()) => {
                return Ok(lock);
            },
            Ok(_) => {},
            Err(err) if err.kind() == std::io::ErrorKind::NotFound => {},
            Err(err) => return Err(err).context("failed to read metadata of lockfile"),
        }
        debug!(
            ?lock_path,
            "lockfile was replaced while waiting for its lock, retrying"
        );
    }

    bail!(
        "failed to lock {}: the activation state directory kept being replaced",
        lock_path.display()
    )
}

/// How many times [acquire_activations_json_lock] starts over after the lock
/// file was replaced under it. Each retry needs another cleanup to have renamed
/// the directory, so this is only reached when something keeps replacing it.
const MAX_LOCK_ATTEMPTS: usize = 100;

/// Returns the path to the lock file for state.json.
/// The presence of the lock file does not indicate an active lock because the
/// file isn't removed after use.
/// This is a separate file because we replace state.json on write.
fn activations_json_lock_path(activations_json_path: impl AsRef<Path>) -> PathBuf {
    activations_json_path.as_ref().with_extension("lock")
}

/// Base state directory for activations (plural) of the given environment.
///
/// `dot_flox_path` should be canonicalized before being passed to this
/// function. We can't enforce the type here because t
```

### Core Architecture Module: `cli/flox-core/src/canonical_path.rs`
```
use std::path::{Path, PathBuf};

use derive_more::{AsRef, Deref};
use serde::Serialize;
use thiserror::Error;

/// A path that is guaranteed to be canonicalized
///
/// [`ManagedEnvironment`] uses this to refer to the path of its `.flox` directory.
/// [`ManagedEnvironment::encode`] is used to uniquely identify the environment
/// by encoding the canonicalized path.
/// This encoding is used to create a unique branch name in the floxmeta repository.
/// Thus, rather than canonicalizing the path every time we need to encode it,
/// we store the path as a [`CanonicalPath`].
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deref, AsRef)]
#[deref(forward)]
#[as_ref(forward)]
pub struct CanonicalPath(PathBuf);

#[derive(Debug, Error)]
#[error("couldn't canonicalize path {path:?}: {err}")]
pub struct CanonicalizeError {
    pub path: PathBuf,
    #[source]
    pub err: std::io::Error,
}

impl CanonicalPath {
    pub fn new(path: impl AsRef<Path>) -> Result<Self, CanonicalizeError> {
        let canonicalized = std::fs::canonicalize(&path).map_err(|e| CanonicalizeError {
            path: path.as_ref().to_path_buf(),
            err: e,
        })?;
        Ok(Self(canonicalized))
    }

    /// Create a [`CanonicalPath`] without checking if the path is canonical or
    /// exists. Only to be used when dealing with paths that are known to be
    /// deleted.
    pub fn new_unchecked(path: impl AsRef<Path>) -> Self {
        Self(path.as_ref().to_path_buf())
    }

    /// Destruct the [`CanonicalPath`] and return the inner [`PathBuf`]
    pub fn into_inner(self) -> PathBuf {
        self.0
    }
}

```

### Core Architecture Module: `cli/flox-core/src/data/environment_ref.rs`
```
use std::fmt::Display;
use std::path::PathBuf;
use std::str::FromStr;

use derive_more::{AsRef, Deref, Display};
use schemars::{JsonSchema, json_schema};
use serde_with::{DeserializeFromStr, SerializeDisplay};
use shell_escape::escape;
use thiserror::Error;

pub static DEFAULT_NAME: &str = "default";
pub static DEFAULT_OWNER: &str = "local";

#[derive(
    Debug,
    Clone,
    PartialEq,
    Eq,
    PartialOrd,
    Ord,
    Hash,
    AsRef,
    Deref,
    Display,
    DeserializeFromStr,
    SerializeDisplay,
    JsonSchema,
)]
pub struct EnvironmentOwner(String);

impl FromStr for EnvironmentOwner {
    type Err = RemoteEnvironmentRefError;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        if [' ', '/'].iter().any(|c| s.contains(*c)) {
            Err(RemoteEnvironmentRefError::InvalidOwner(s.to_string()))?
        }

        Ok(EnvironmentOwner(s.to_string()))
    }
}

#[cfg(any(test, feature = "tests"))]
impl proptest::arbitrary::Arbitrary for EnvironmentName {
    type Parameters = ();
    type Strategy = proptest::strategy::BoxedStrategy<Self>;

    fn arbitrary_with(_: Self::Parameters) -> Self::Strategy {
        use proptest::prelude::Strategy;

        "[^ /]".prop_map(|s| EnvironmentName(s.to_string())).boxed()
    }
}

#[derive(
    Debug,
    Clone,
    PartialEq,
    Eq,
    PartialOrd,
    Ord,
    Hash,
    AsRef,
    Display,
    DeserializeFromStr,
    SerializeDisplay,
    JsonSchema,
)]
pub struct EnvironmentName(String);

impl FromStr for EnvironmentName {
    type Err = RemoteEnvironmentRefError;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        if [' ', '/'].iter().any(|c| s.contains(*c)) {
            Err(RemoteEnvironmentRefError::InvalidName(s.to_string()))?
        }

        Ok(EnvironmentName(s.to_string()))
    }
}

#[cfg(any(test, feature = "tests"))]
impl proptest::arbitrary::Arbitrary for EnvironmentOwner {
    type Parameters = ();
    type Strategy = proptest::strategy::BoxedStrategy<Self>;

    fn arbitrary_with(_: Self::Parameters) -> Self::Strategy {
        use proptest::prelude::Strategy;

        "[^ /]"
            .prop_map(|s| EnvironmentOwner(s.to_string()))
            .boxed()
    }
}

#[derive(Debug, Clone, PartialEq, Eq, Hash, SerializeDisplay, DeserializeFromStr)]
#[cfg_attr(any(test, feature = "tests"), derive(proptest_derive::Arbitrary))]
pub struct RemoteEnvironmentRef {
    owner: EnvironmentOwner,
    name: EnvironmentName,
}

impl RemoteEnvironmentRef {
    pub fn from_parts(owner: EnvironmentOwner, name: EnvironmentName) -> Self {
        Self { owner, name }
    }
}

impl Display for RemoteEnvironmentRef {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{}/{}", self.owner, self.name)
    }
}

impl FromStr for RemoteEnvironmentRef {
    type Err = RemoteEnvironmentRefError;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        let (owner, name) = s
            .split_once('/')
            .ok_or(RemoteEnvironmentRefError::InvalidOwner(s.to_string()))?;
        Ok(Self {
            owner: EnvironmentOwner::from_str(owner)?,
            name: EnvironmentName::from_str(name)?,
        })
    }
}

impl JsonSchema for RemoteEnvironmentRef {
    fn schema_name() -> std::borrow::Cow<'static, str> {
        "EnvironmentRef".into()
    }

    fn json_schema(_generator: &mut schemars::SchemaGenerator) -> schemars::Schema {
        json_schema!({
            "description": "Environment Reference",
            "type": "string",
        })
    }
}

#[derive(Error, Debug)]
pub enum RemoteEnvironmentRefError {
    #[error(
        "Name '{0}' is invalid.\nEnvironment names may only contain alphanumeric characters, '.', '_', and '-'."
    )]
    InvalidName(String),

    #[error(
        "Owner '{0}' is invalid.\nEnvironment owners may only contain alphanumeric characters, '.', '_', and '-'."
    )]
    InvalidOwner(String),
}

impl RemoteEnvironmentRef {
    pub fn owner(&self) -> &EnvironmentOwner {
        &self.owner
    }

    pub fn name(&self) -> &EnvironmentName {
        &self.name
    }

    pub fn new(
        owner: impl AsRef<str>,
        name: impl AsRef<str>,
    ) -> Result<Self, RemoteEnvironmentRefError> {
        Ok(Self {
            owner: EnvironmentOwner::from_str(owner.as_ref())?,
            name: EnvironmentName::from_str(name.as_ref())?,
        })
    }

    pub fn new_from_parts(owner: EnvironmentOwner, name: EnvironmentName) -> Self {
        Self { owner, name }
    }
}

/// An environment that can be activated.
/// ConcreteEnvironment::{Path,Managed} uses a local path that's the parent of `.flox`
/// ConcreteEnvironment::Remote uses a remote reference on FloxHub
//
// TODO: Support pinned generation for managed and remote environments?
#[derive(Debug, Clone)]
pub enum ActivateEnvironmentRef {
    Local(PathBuf),
    Remote(RemoteEnvironmentRef),
}

impl ActivateEnvironmentRef {
    /// Render the activation arguments (`-d`/`-r`) used by `flox activate`.
    pub fn activate_target_arg(&self) -> String {
        match self {
            ActivateEnvironmentRef::Local(path) => {
                format!("-d {}", escape(path.to_string_lossy()))
            },
            ActivateEnvironmentRef::Remote(remote) => {
                format!("-r {}", escape(remote.to_string().into()))
            },
        }
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4779** (2026-10-29): **hook.on-deactivate runs even when hook.on-activate failed**
  *Symptoms*: **Describe the bug:**  When `hook.on-activate` exits non-zero, `flox activate` prints `Running hook.on-activate failed` and doesn't run the command. The executive still runs `hook.on-deactivate` for that start when it cleans up.  The manifest docs describe the two hooks as bookends, and the executive's comments say the same: "its hook only runs if hook.on-activate completed" ([executive/mod.rs L772-778](https://github.com/flox/flox/blob/ed7d29681df6134a9070bf6674f04d6ee2716898/cli/flox-activations/src/cli/executive/mod.rs#L772-L778)). `run_hook_script` skips a start only when it can't read the start's env trace ([on_deactivate.rs L101-106](https://github.com/flox/flox/blob/ed7d29681df6134a9070bf6674f04d6ee2716898/cli/flox-activations/src/on_deactivate.rs#L101-L106)), and a start whose `hook.on-activate` failed still has one, so the hook runs.  This matters for pairs like `createdb myapp || exit 1` and `dropdb myapp`: when `createdb` fails because the database already exists, the teardown drops the existing database.  **Steps to reproduce:**  ```bash mkdir failhook && cd failhook flox init cat > manifest.toml <<'EOF' schema-version = "1.18.0"  [hook] on-activate = '''   echo "on-activate: create database" >> "$FLOX_ENV_PROJECT/hooks.log"   exit 1 ''' on-deactivate = '''   echo "on-deactivate: drop database" >> "$FLOX_ENV_PROJECT/hooks.log" ''' EOF flox edit -f manifest.toml  flox activate -- echo "command ran" sleep 1 cat hooks.log ```  Result:  ``` ✘ ERROR: Running hook.on-ac

- **Issue #4777** (2026-10-08): **Concurrent activations of one environment fail intermittently: two executives, one deletes the other's state**
  *Symptoms*: **Describe the bug:**  When activations of one environment start and exit close together, `flox activate` sometimes fails. On an environment with an empty manifest I've seen four different errors:  ``` ✘ ERROR: failed to acquire lockfile: failed to open lockfile: No such file or directory (os error 2) ✘ ERROR: Running hook.on-activate failed ✘ ERROR: $XDG_CACHE_HOME/flox/run/activations/01175d93-lockrace/wj1ksyr8xhgmdlv3a45rgg0kn8c720g4-environment-dev.1791347582234/envtrace.log is empty ✘ ERROR: Executive 106 terminated unexpectedly with status: Exited(Pid(106), 1) ```  The second one appears although the environment has no hooks. The last one leaves state.json behind with `"ready": {"Starting": ...}`, a dead attached PID and a dead `executive_pid`.  All of them trace back to the state.json lock. When the last attachment goes away, `cleanup_all` renames the activation state directory, `state.lock` included, to `<dir>.cleanup.<pid>` while it holds the lock, then drops it ([executive/mod.rs L766-770](https://github.com/flox/flox/blob/ed7d29681df6134a9070bf6674f04d6ee2716898/cli/flox-activations/src/cli/executive/mod.rs#L766-L770)). `acquire_activations_json_lock` ([activations.rs L194-208](https://github.com/flox/flox/blob/ed7d29681df6134a9070bf6674f04d6ee2716898/cli/flox-core/src/activations.rs#L194-L208)) doesn't account for that:  1. If the rename lands between the `exists()` / `create_dir` check and `LockFile::open`, `open` fails with ENOENT. 2. A process that opened `stat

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

### Incident Patch 1: `fc5064c6` (2026-12-07)
**Commit Message**: ci: DEV-498 stop building and testing the CLI for x86_64-darwin (#4906)

## Proposed Changes

Linear:
[DEV-498](https://linear.app/floxdotdev/issue/DEV-498/stop-building-testing-and-shipping-the-cli-for-x86-64-darwin).
Part of the "Retire x86_64-darwin" project.

v1.21.0 is the last release with an Intel Mac build. The next release
must not build, test, sign, upload or advertise one. This is the
flox/flox part; flox-installers, release-flox and floxhub each have
their own PR under the same ticket.

- `flake.nix` no longer exposes `x86_64-darwin` outputs.
- `.github/workflows/ci.yml`: the nix-build, crate2nix and remote bats
matrices drop the system (for the first two, the `x86_64-darwin` entry
of the `include:` list that #4850 introduced), along with the bats
exclude/include pair that existed only to trim its slow legs.
- `pkgs/nix/default.nix`: the Intel-only aws-sdk-cpp test workaround is
removed. The nix `drvPath` is unchanged on the three remaining systems.
- `modules/flox.nix` (nix-darwin, Home Manager, NixOS): on a system the
flake no longer provides, the `programs.flox.package` default throws a
message that support has ended, lists the systems the flake provides,
and says to

**File**: `.agents/skills/investigating-merge-queue-failures/references/failure-categories.md` (modified, +0/-1)
```diff
@@ -180,7 +180,6 @@ Reference passing-test medians, for orientation only:
 | Job | Tests | Median passing test |
 |---|---|---|
 | `remote (aarch64-darwin, !containerize)` | ~750 | ~505 ms |
-| `remote (x86_64-darwin, !containerize,!activate)` | ~435 | ~1200 ms |
 
 **Action when it is a tight wait:** make the wait poll a condition with a
 generous ceiling rather than sleep a fixed budget. Do not "fix" the behaviour
```

**File**: `.claude/commands/release-notes.md` (modified, +0/-1)
```diff
@@ -62,7 +62,6 @@ there are none), and the version in the links.
 * [DEB (aarch64-linux)](https://downloads.flox.dev/by-env/stable/deb/flox-1.0.0.aarch64-linux.deb)
 * [RPM (x86_64-linux)](https://downloads.flox.dev/by-env/stable/rpm/flox-1.0.0.x86_64-linux.rpm)
 * [RPM (aarch64-linux)](https://downloads.flox.dev/by-env/stable/rpm/flox-1.0.0.aarch64-linux.rpm)
-* [OSX (x86_64-darwin)](https://downloads.flox.dev/by-env/stable/osx/flox-1.0.0.x86_64-darwin.pkg)
 * [OSX (aarch64-darwin)](https://downloads.flox.dev/by-env/stable/osx/flox-1.0.0.aarch64-darwin.pkg)
 
 > [!NOTE]
```

**File**: `.github/workflows/ci.yml` (modified, +2/-21)
```diff
@@ -61,8 +61,8 @@ jobs:
   # of this repository. A job-level skip does not post the per-leg contexts the
   # branch protection requires: on fork PR #4488, skipping `nix-build` at the
   # job level produced exactly one check run named `Nix build`, with no matrix
-  # suffix and zero per-leg contexts; all four `Nix build (<system>)` contexts
-  # on that commit came from the separate community-ci run. 14 of the 16
+  # suffix and zero per-leg contexts; every `Nix build (<system>)` context
+  # on that commit came from the separate community-ci run. Most of the
   # contexts in the `Main ruleset` are matrix legs owned by the four jobs gated
   # here, so a job-level skip does not leave a required context pending — it
   # means the context is never *created*, and the merge queue ejects the pull
@@ -467,9 +467,6 @@ jobs:
           - system: "x86_64-linux"
             runner: "blacksmith-16vcpu-ubuntu-2404"
             local: true
-          - system: "x86_64-darwin"
-            runner: "blacksmith-4vcpu-ubuntu-2404"
-            local: false
           - system: "aarch64-linux"
             runner: "blacksmith-16vcpu-ubuntu-2404-arm"
             local: true
@@ -614,9 +611,6 @@ jobs:
           - system: "x86_64-linux"
             runner: "blacksmith-16vcpu-ubuntu-2404"
             local: true
-          - system: "x86_64-darwin"
-            runner: "blacksmith-4vcpu-ubuntu-2404"
-            local: false
           - system: "aarch64-linux"
             runner: "blacksmith-16vcpu-ubuntu-2404-arm"
             local: true
@@ -834,24 +828,11 @@ jobs:
       matrix:
         system:
           - "x86_64-linux"
-          - "x86_64-darwin"
           - "aarch64-linux"
           - "aarch64-darwin"
         test-tags:
           - "containerize"
           - "!containerize"
-        exclude:
-          # Skip containerize tests on x86_64-darwin (except the ones enabled in the include section below)
-          - system: "x86_64-darwin"
-        include:
-          # Disable containerize and activation tests on x86_64-darwin
-          # Containerize tests are run through rosetta, and thus are slow and dont necessarily represent real usage.
-          # Activation tests are taking the largest part of test runtime (up to ~10 minutes)
-          # we disable these in an effort to speed up CI.
-          # We assume that activation is sufficiently tested on macos through aarch64-darwin
-          # and on x86_64-darwin through the remaining integration tests
-          - system: "x86_64-darwin"
-            test-tags: "!containerize,!activate"
 
     steps:
       - name: "Checkout"
```

**File**: `flake.nix` (modified, +0/-1)
```diff
@@ -40,7 +40,6 @@
       nixpkgs.legacyPackages = {
         inherit (inputs.nixpkgs.legacyPackages)
           x86_64-linux
-          x86_64-darwin
           aarch64-linux
           aarch64-darwin
           ;
```

**File**: `modules/flox.nix` (modified, +10/-1)
```diff
@@ -8,6 +8,7 @@ pkgsContext:
 
 let
   cfg = config.programs.flox;
+  system = pkgs.stdenv.hostPlatform.system;
 in
 {
 
@@ -22,7 +23,15 @@ in
       package = lib.mkOption {
         type = lib.types.package;
         description = "Flox CLI package";
-        default = pkgsContext.${pkgs.stdenv.hostPlatform.system}.flox;
+        # Without the fallback, a configuration on a system the flake dropped
+        # (x86_64-darwin) fails with "attribute missing" and no pointer to why.
+        default =
+          pkgsContext.${system}.flox or (throw ''
+            Flox does not ship the CLI for ${system}; support for x86_64-darwin (Intel Macs) has ended.
+            The Flox flake provides it for: ${lib.concatStringsSep ", " (builtins.attrNames pkgsContext)}.
+            To keep this configuration evaluating, set `programs.flox.package` to a Flox package
+            you provide, or set `programs.flox.enable = false`.
+          '');
         defaultText = lib.literalExpression "pkgs.flox";
         example = lib.literalExpression "pkgs.flox";
       };
```

**File**: `pkgs/nix/default.nix` (modified, +1/-11)
```diff
@@ -16,8 +16,6 @@
 #
 # ---------------------------------------------------------------------------- #
 {
-  lib,
-  stdenv,
   nixVersions,
   nixDependencies,
   fetchFromGitHub,
@@ -59,15 +57,7 @@ in
           brotli = brotli-fixed;
           curl = curl-brotli-fixed;
           # nixDependencies' aws-sdk-cpp is trimmed to the APIs nix uses.
-          aws-sdk-cpp = (nixDependencies.aws-sdk-cpp.override { curl = curl-brotli-fixed; }).overrideAttrs (
-            old:
-            lib.optionalAttrs (stdenv.hostPlatform.system == "x86_64-darwin") {
-              # STS credential tests repeatedly fail on Intel macOS builds:
-              # https://github.com/NixOS/nixpkgs/issues/340087
-              # They run during compilation, so doCheck does not disable them.
-              cmakeFlags = old.cmakeFlags ++ [ "-DAUTORUN_UNIT_TESTS=OFF" ];
-            }
-          );
+          aws-sdk-cpp = nixDependencies.aws-sdk-cpp.override { curl = curl-brotli-fixed; };
         }
       );
 
```

---

### Incident Patch 2: `40822e67` (2026-12-07)
**Commit Message**: test: refresh catalog fixtures for supported systems (#4963)

## Proposed Changes

Flox already omits `x86_64-darwin` from its defaults. Some fixtures
still requested it explicitly, and some recordings still expected
four-system requests.

Refresh the affected fixtures and recordings and re-enable the four
install tests. Keep the shared `hello` fixture pinned to the three
supported systems so its re-lock tests stay stable when defaults change.

Closes [DEV-504](https://linear.app/floxdotdev/issue/DEV-504).

## Release Notes

N/A

**File**: `cli/flox-rust-sdk/src/providers/lock_manifest.rs` (modified, +5/-6)
```diff
@@ -3250,7 +3250,7 @@ mod tests {
                 ps.pkg-path = "darwin.ps"
 
                 [options]
-                systems = [ "x86_64-darwin", "aarch64-linux" ]
+                systems = [ "aarch64-darwin", "aarch64-linux" ]
             "#},
             None,
         )
@@ -3295,7 +3295,7 @@ mod tests {
                 ps.pkg-path = "darwin.ps"
 
                 [options]
-                systems = [ "x86_64-darwin", "aarch64-linux" ]
+                systems = [ "aarch64-darwin", "aarch64-linux" ]
             "#},
             None,
         )
@@ -3328,9 +3328,8 @@ mod tests {
         }
     }
 
-    /// Test the server generated message is passed through for systems not on same page
     #[tokio::test]
-    async fn locking_message_is_passed_through_for_systems_not_on_same_page() {
+    async fn locking_reports_partial_system_availability() {
         let manifest = Manifest::parse_and_migrate(
             indoc! {r#"
                 version = 1
@@ -3339,7 +3338,7 @@ mod tests {
                 ps.pkg-path = "darwin.ps"
 
                 [options]
-                systems = [ "x86_64-darwin", "aarch64-linux" ]
+                systems = [ "aarch64-darwin", "aarch64-linux" ]
             "#},
             None,
         )
@@ -3360,7 +3359,7 @@ mod tests {
                 package 'darwin.ps' not available for
                     - aarch64-linux
                   but it is available for
-                    - x86_64-darwin
+                    - aarch64-darwin
 
                 For more on managing system-specific packages, visit the documentation:
                 https://flox.dev/docs/tutorials/multi-arch-environments/#handling-unsupported-packages"});
```

**File**: `cli/flox/src/commands/install.rs` (modified, +0/-1)
```diff
@@ -1125,7 +1125,6 @@ mod tests {
         assert!(backup.exists());
     }
 
-    #[ignore = "resolve/darwin_ps_all.yaml and resolve/bpftrace.yaml request x86_64-darwin; re-record them with 'just gen-data'"]
     #[tokio::test(flavor = "multi_thread")]
     async fn warns_about_incomplete_system_availability() {
         let (mut flox, tempdir) = flox_instance();
```

**File**: `cli/tests/install.bats` (modified, +0/-3)
```diff
@@ -162,7 +162,6 @@ EOF
 
 @test "'flox install' overrides install ID with '-i'" {
   export _FLOX_USE_CATALOG_MOCK="$GENERATED_DATA/envs/hello_as_greeting/hello_as_greeting.yaml"
-  skip "envs/hello_as_greeting requests x86_64-darwin; re-record it with 'just gen-data'"
   run "$FLOX_BIN" init
   assert_success
   run "$FLOX_BIN" install -i greeting hello
@@ -173,7 +172,6 @@ EOF
 
 @test "'flox install' overrides install ID with '--id'" {
   export _FLOX_USE_CATALOG_MOCK="$GENERATED_DATA/envs/hello_as_greeting/hello_as_greeting.yaml"
-  skip "envs/hello_as_greeting requests x86_64-darwin; re-record it with 'just gen-data'"
   run "$FLOX_BIN" init
   assert_success
   run "$FLOX_BIN" install --id greeting hello
@@ -367,7 +365,6 @@ EOF
 
 # bats test_tags=install:single-not-on-all-systems
 @test "resolution fixup: package not available on all systems installs with looser constraints" {
-  skip "resolve/bpftrace.yaml requests x86_64-darwin; re-record it with 'just gen-data'"
   "$FLOX_BIN" init
 
   _FLOX_USE_CATALOG_MOCK="$GENERATED_DATA/resolve/bpftrace.yaml" \
```

**File**: `test_data/config.toml` (modified, +6/-7)
```diff
@@ -266,7 +266,7 @@ ignore_cmd_errors = true # build will fail on linux, that's fine
 [resolve.darwin_ps]
 pre_cmd = '''
     flox init
-    tomlq --in-place --toml-output '.options.systems = [ "x86_64-darwin" ]' .flox/env/manifest.toml
+    tomlq --in-place --toml-output '.options.systems = [ "aarch64-darwin" ]' .flox/env/manifest.toml
 '''
 cmd = "flox install darwin.ps"
 ignore_cmd_errors = true # build will fail on linux, that's fine
@@ -276,7 +276,7 @@ pre_cmd = '''
     flox init
 '''
 cmd = '''
-    tomlq --in-place --toml-output '.options.systems = [ "x86_64-darwin", "aarch64-linux" ]' .flox/env/manifest.toml
+    tomlq --in-place --toml-output '.options.systems = [ "aarch64-darwin", "aarch64-linux" ]' .flox/env/manifest.toml
     flox install darwin.ps
 '''
 ignore_cmd_errors = true # build will fail on linux, that's fine
@@ -291,7 +291,7 @@ pre_cmd = '''
     flox init
 '''
 cmd = '''
-    tomlq --in-place --toml-output '.options.systems = [ "x86_64-darwin", "aarch64-linux" ]' .flox/env/manifest.toml
+    tomlq --in-place --toml-output '.options.systems = [ "aarch64-darwin", "aarch64-linux" ]' .flox/env/manifest.toml
     flox install darwin.ps
 '''
 ignore_cmd_errors = true # build will fail on linux, that's fine
@@ -319,7 +319,7 @@ pre_cmd = '''
     flox init
 '''
 cmd = '''
-    tomlq --in-place --toml-output '.options.systems = [ "x86_64-darwin", "aarch64-linux" ]' .flox/env/manifest.toml
+    tomlq --in-place --toml-output '.options.systems = [ "aarch64-darwin", "aarch64-linux" ]' .flox/env/manifest.toml
     flox install darwin.ps
 '''
 ignore_cmd_errors = true # build will fail on linux, that's fine
@@ -503,8 +503,7 @@ post_cmd = '''
 '''
 
 
-# Install a specific version of Node that doesn't exist on x86_64-darwin
-# so we get "constraints too tight" as a resolution message
+# Request a Node version unavailable on aarch64-darwin.
 [resolve.old_node]
 pre_cmd = "flox init"
 cmd = "flox install nodejs@14.16.1"
@@ -1007,7 +1006,7 @@ skip_if_output_exists = "envs/hello"
 pre_cmd = '''
     flox init
     tomlq --in-place --toml-output \
-        '.options.systems = [ "aarch64-darwin", "aarch64-linux", "x86_64-darwin", "x86_64-linux" ]' \
+        '.options.systems = [ "aarch64-darwin", "aarch64-linux", "x86_64-linux" ]' \
         .flox/env/manifest.toml
 '''
 cmd = "flox install hello"
```

**File**: `test_data/generated/envs/hello/hello.yaml` (modified, +5/-5)
```diff
@@ -1,18 +1,18 @@
 when:
   path: /api/v1/catalog/resolve
   method: POST
-  body: '{"items":[{"descriptors":[{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["aarch64-darwin"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["aarch64-linux"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["x86_64-darwin"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["x86_64-linux"]}],"name":"toplevel"}]}'
+  body: '{"items":[{"descriptors":[{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["aarch64-darwin"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["aarch64-linux"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["x86_64-linux"]}],"name":"toplevel"}]}'
 then:
   status: 200
   header:
   - name: date
-    value: Fri, 20 Nov 2026 12:37:18 GMT
+    value: Mon, 07 Dec 2026 22:11:00 GMT
   - name: content-type
     value: application/json
   - name: content-length
-    value: '3456'
+    value: '2628'
   - name: server
     value: uvicorn
   - name: apigw-requestid
-    value: HI7HviNeoAMEYig=
-  body: '{"items":[{"name":"toplevel","page":{"page":1027867,"url":"","packages":[{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/gsnnaglyb9vpvqcgw3i4czy3n892smms-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"aarch64-darwin","outputs":[{"name":"out","store_path":"/nix/store/srhnlxadg479lhf3r6ijjc0arsxaimzs-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T03:13:10.948632Z","cache_uri":null,"install_id":"hello"},{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/izk77azi9bcldnpdw4c62hc637q8xm27-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"aarch64-linux","outputs":[{"name":"out","store_path":"/nix/store/qpp9968dpkv1c755nk13mrkrzpsvah18-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T03:41:41.675900Z","cache_uri":null,"install_id":"hello"},{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/n79msa08crm0rs3ychpq5q33w8z8a66y-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"x86_64-darwin","outputs":[{"name":"out","store_path":"/nix/store/1jmrg17ff86dgxmx6iaqb4lsnc0rj5vd-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T04:09:20.083544Z","cache_uri":null,"install_id":"hello"},{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/0j6kpwz4dm9964pssxn1zf5vql05y3fl-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"x86_64-linux","outputs":[{"name":"out","store_path":"/nix/store/nm7p8wxflggcwxfzayhysq4z6a1wg373-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T04:40:45.0468
```

**File**: `test_data/generated/envs/hello/manifest.lock` (modified, +21/-52)
```diff
@@ -13,7 +13,6 @@
       "systems": [
         "aarch64-darwin",
         "aarch64-linux",
-        "x86_64-darwin",
         "x86_64-linux"
       ]
     }
@@ -22,17 +21,17 @@
     {
       "attr_path": "hello",
       "broken": false,
-      "derivation": "/nix/store/gsnnaglyb9vpvqcgw3i4czy3n892smms-hello-2.12.3.drv",
+      "derivation": "/nix/store/xhs5rcg8mr36c38q1qykfv6qhnds3bvy-hello-2.12.3.drv",
       "description": "Program that produces a familiar, friendly greeting",
       "install_id": "hello",
       "license": "GPL-3.0-or-later",
-      "locked_url": "https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea",
+      "locked_url": "https://github.com/flox/nixpkgs?rev=c555305170f8bdcc9d420912c04cdf3d6d61d08c",
       "name": "hello-2.12.3",
       "pname": "hello",
-      "rev": "d407951447dcd00442e97087bf374aad70c04cea",
-      "rev_count": 1027867,
-      "rev_date": "2026-07-05T04:06:12Z",
-      "scrape_date": "2026-07-06T03:13:10.948632Z",
+      "rev": "c555305170f8bdcc9d420912c04cdf3d6d61d08c",
+      "rev_count": 1133805,
+      "rev_date": "2026-12-01T01:18:00Z",
+      "scrape_date": "2026-12-03T05:47:50.029372Z",
       "stabilities": [
         "staging",
         "unstable"
@@ -43,7 +42,7 @@
         "out"
       ],
       "outputs": {
-        "out": "/nix/store/srhnlxadg479lhf3r6ijjc0arsxaimzs-hello-2.12.3"
+        "out": "/nix/store/9wr3gaww7d6rg7dx43qaicpxagmv8x4l-hello-2.12.3"
       },
       "system": "aarch64-darwin",
       "group": "toplevel",
@@ -52,17 +51,17 @@
     {
       "attr_path": "hello",
       "broken": false,
-      "derivation": "/nix/store/izk77azi9bcldnpdw4c62hc637q8xm27-hello-2.12.3.drv",
+      "derivation": "/nix/store/i97ap45g5lnrwkm92zyw3783212znm29-hello-2.12.3.drv",
       "description": "Program that produces a familiar, friendly greeting",
       "install_id": "hello",
       "license": "GPL-3.0-or-later",
-      "locked_url": "https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea",
+      "locked_url": "https://github.com/flox/nixpkgs?rev=c555305170f8bdcc9d420912c04cdf3d6d61d08c",
       "name": "hello-2.12.3",
       "pname": "hello",
-      "rev": "d407951447dcd00442e97087bf374aad70c04cea",
-      "rev_count": 1027867,
-      "rev_date": "2026-07-05T04:06:12Z",
-      "scrape_date": "2026-07-06T03:41:41.675900Z",
+      "rev": "c555305170f8bdcc9d420912c04cdf3d6d61d08c",
+      "rev_count": 1133805,
+      "rev_date": "2026-12-01T01:18:00Z",
+      "scrape_date": "2026-12-03T06:15:07.283718Z",
       "stabilities": [
         "staging",
         "unstable"
@@ -73,7 +72,7 @@
         "out"
       ],
       "outputs": {
-        "out": "/nix/store/qpp9968dpkv1c755nk13mrkrzpsvah18-hello-2.12.3"
+        "out": "/nix/store/cwn3i5s0ad1p1rn9ydg1wd3ql0rm2lri-hello-2.12.3"
       },
       "system": "aarch64-linux",
       "group": "toplevel",
@@ -82,17 +81,17 @@
     {
       "attr_path": "hello",
       "broken": false,
-      "derivation": "/nix/store/n79msa08crm0rs3ychpq5q33w8z8a66y-hello-2.12.3.drv",
+      "derivation": "/nix/store/rn7g165i9hzzznzrlh53gli2nfzmf97n-hello-2.12.3.drv",
       "description": "Program that produces a familiar, friendly greeting",
       "install_id": "hello",
       "license": "GPL-3.0-or-later",
-      "locked_url": "https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea",
+      "locked_url": "https://github.com/flox/nixpkgs?rev=c555305170f8bdcc9d420912c04cdf3d6d61d08c",
       "name": "hello-2.12.3",
       "pname": "hello",
-      "rev": "d407951447dcd00442e97087bf374aad70c04cea",
-      "rev_count": 1027867,
-      "rev_date": "2026-07-05T04:06:12Z",
-      "scrape_date": "2026-07-06T04:09:20.083544Z",
+      "rev": "c555305170f8bdcc9d420912c04cdf3d6d61d08c",
+      "rev_count": 1133805,
+      "rev_date": "2026-12-01T01:18:00Z",
+      "scrape_date": "2026-12-03T06:43:40.217725Z",
       "stabilities": [
         "staging",
         "unstable"
@@ -103,37 +102,7 @@
         "out"
       ],
       "outputs": {
-        "out": "/nix/store/1jmrg17ff86dgxmx6iaqb4lsnc0rj5vd-hello-2.12.3"
-      },
-      "system": "x86_64-darwin",
-      "group": "toplevel",
-      "priority": 5
-    },
-    {
-      "attr_path": "hello",
-      "broken": false,
-      "derivation": "/nix/store/0j6kpwz4dm9964pssxn1zf5vql05y3fl-hello-2.12.3.drv",
-      "description": "Program that produces a familiar, friendly greeting",
-      "install_id": "hello",
-      "license": "GPL-3.0-or-later",
-      "locked_url": "https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea",
-      "name": "hello-2.12.3",
-      "pname": "hello",
-      "rev": "d407951447dcd00442e97087bf374aad70c04cea",
-      "rev_count": 1027867,
-      "rev_date": "2026-07-05T04:06:12Z",
-      "scrape_date": "2026-07-06T04:40:45.046860Z",
-      "stabilities": [
-        "staging",
-        "unstable"
-      ],
-      "unfree": false,
-      "version": "2.12.3",
-      "outputs_to_instal
```

**File**: `test_data/generated/envs/hello/manifest.toml` (modified, +1/-1)
```diff
@@ -16,4 +16,4 @@ hello.pkg-path = "hello"
 [build]
 
 [options]
-systems = ["aarch64-darwin", "aarch64-linux", "x86_64-darwin", "x86_64-linux"]
+systems = ["aarch64-darwin", "aarch64-linux", "x86_64-linux"]
```

**File**: `test_data/generated/envs/hello_as_greeting/hello_as_greeting.yaml` (modified, +5/-5)
```diff
@@ -1,18 +1,18 @@
 when:
   path: /api/v1/catalog/resolve
   method: POST
-  body: '{"items":[{"descriptors":[{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["aarch64-darwin"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["aarch64-linux"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["x86_64-darwin"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["x86_64-linux"]}],"name":"toplevel"}]}'
+  body: '{"items":[{"descriptors":[{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["aarch64-darwin"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["aarch64-linux"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["x86_64-linux"]}],"name":"toplevel"}]}'
 then:
   status: 200
   header:
   - name: date
-    value: Fri, 20 Nov 2026 12:38:01 GMT
+    value: Mon, 07 Dec 2026 22:10:55 GMT
   - name: content-type
     value: application/json
   - name: content-length
-    value: '3468'
+    value: '2637'
   - name: server
     value: uvicorn
   - name: apigw-requestid
-    value: HI7OfgD0oAMEMBw=
-  body: '{"items":[{"name":"toplevel","page":{"page":1027867,"url":"","packages":[{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/gsnnaglyb9vpvqcgw3i4czy3n892smms-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"aarch64-darwin","outputs":[{"name":"out","store_path":"/nix/store/srhnlxadg479lhf3r6ijjc0arsxaimzs-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T03:13:10.948632Z","cache_uri":null,"install_id":"greeting"},{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/izk77azi9bcldnpdw4c62hc637q8xm27-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"aarch64-linux","outputs":[{"name":"out","store_path":"/nix/store/qpp9968dpkv1c755nk13mrkrzpsvah18-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T03:41:41.675900Z","cache_uri":null,"install_id":"greeting"},{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/n79msa08crm0rs3ychpq5q33w8z8a66y-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"x86_64-darwin","outputs":[{"name":"out","store_path":"/nix/store/1jmrg17ff86dgxmx6iaqb4lsnc0rj5vd-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T04:09:20.083544Z","cache_uri":null,"install_id":"greeting"},{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/0j6kpwz4dm9964pssxn1zf5vql05y3fl-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"x86_64-linux","outputs":[{"name":"out","store_path":"/nix/store/nm7p8wxflggcwxfzayhysq4z6a1wg373-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_d
```

---

### Incident Patch 3: `a9f6e0fd` (2026-12-07)
**Commit Message**: test: refresh catalog fixtures for supported systems

Flox already omits x86_64-darwin from its default systems. Some test
fixtures still requested it explicitly. Others, including bpftrace,
used the defaults but replayed catalog requests recorded with all four
systems. Those recordings no longer matched the CLI's requests.

Update the explicit system lists and re-record the affected requests
against the live catalog. This restores the install ID and partial
availability tests. Keep the shared hello fixture pinned to the three
supported systems so its re-lock tests stay stable across changes to
the defaults.

**File**: `cli/flox-rust-sdk/src/providers/lock_manifest.rs` (modified, +5/-6)
```diff
@@ -3250,7 +3250,7 @@ mod tests {
                 ps.pkg-path = "darwin.ps"
 
                 [options]
-                systems = [ "x86_64-darwin", "aarch64-linux" ]
+                systems = [ "aarch64-darwin", "aarch64-linux" ]
             "#},
             None,
         )
@@ -3295,7 +3295,7 @@ mod tests {
                 ps.pkg-path = "darwin.ps"
 
                 [options]
-                systems = [ "x86_64-darwin", "aarch64-linux" ]
+                systems = [ "aarch64-darwin", "aarch64-linux" ]
             "#},
             None,
         )
@@ -3328,9 +3328,8 @@ mod tests {
         }
     }
 
-    /// Test the server generated message is passed through for systems not on same page
     #[tokio::test]
-    async fn locking_message_is_passed_through_for_systems_not_on_same_page() {
+    async fn locking_reports_partial_system_availability() {
         let manifest = Manifest::parse_and_migrate(
             indoc! {r#"
                 version = 1
@@ -3339,7 +3338,7 @@ mod tests {
                 ps.pkg-path = "darwin.ps"
 
                 [options]
-                systems = [ "x86_64-darwin", "aarch64-linux" ]
+                systems = [ "aarch64-darwin", "aarch64-linux" ]
             "#},
             None,
         )
@@ -3360,7 +3359,7 @@ mod tests {
                 package 'darwin.ps' not available for
                     - aarch64-linux
                   but it is available for
-                    - x86_64-darwin
+                    - aarch64-darwin
 
                 For more on managing system-specific packages, visit the documentation:
                 https://flox.dev/docs/tutorials/multi-arch-environments/#handling-unsupported-packages"});
```

**File**: `cli/flox/src/commands/install.rs` (modified, +0/-1)
```diff
@@ -1125,7 +1125,6 @@ mod tests {
         assert!(backup.exists());
     }
 
-    #[ignore = "resolve/darwin_ps_all.yaml and resolve/bpftrace.yaml request x86_64-darwin; re-record them with 'just gen-data'"]
     #[tokio::test(flavor = "multi_thread")]
     async fn warns_about_incomplete_system_availability() {
         let (mut flox, tempdir) = flox_instance();
```

**File**: `cli/tests/install.bats` (modified, +0/-3)
```diff
@@ -162,7 +162,6 @@ EOF
 
 @test "'flox install' overrides install ID with '-i'" {
   export _FLOX_USE_CATALOG_MOCK="$GENERATED_DATA/envs/hello_as_greeting/hello_as_greeting.yaml"
-  skip "envs/hello_as_greeting requests x86_64-darwin; re-record it with 'just gen-data'"
   run "$FLOX_BIN" init
   assert_success
   run "$FLOX_BIN" install -i greeting hello
@@ -173,7 +172,6 @@ EOF
 
 @test "'flox install' overrides install ID with '--id'" {
   export _FLOX_USE_CATALOG_MOCK="$GENERATED_DATA/envs/hello_as_greeting/hello_as_greeting.yaml"
-  skip "envs/hello_as_greeting requests x86_64-darwin; re-record it with 'just gen-data'"
   run "$FLOX_BIN" init
   assert_success
   run "$FLOX_BIN" install --id greeting hello
@@ -367,7 +365,6 @@ EOF
 
 # bats test_tags=install:single-not-on-all-systems
 @test "resolution fixup: package not available on all systems installs with looser constraints" {
-  skip "resolve/bpftrace.yaml requests x86_64-darwin; re-record it with 'just gen-data'"
   "$FLOX_BIN" init
 
   _FLOX_USE_CATALOG_MOCK="$GENERATED_DATA/resolve/bpftrace.yaml" \
```

**File**: `test_data/config.toml` (modified, +6/-7)
```diff
@@ -266,7 +266,7 @@ ignore_cmd_errors = true # build will fail on linux, that's fine
 [resolve.darwin_ps]
 pre_cmd = '''
     flox init
-    tomlq --in-place --toml-output '.options.systems = [ "x86_64-darwin" ]' .flox/env/manifest.toml
+    tomlq --in-place --toml-output '.options.systems = [ "aarch64-darwin" ]' .flox/env/manifest.toml
 '''
 cmd = "flox install darwin.ps"
 ignore_cmd_errors = true # build will fail on linux, that's fine
@@ -276,7 +276,7 @@ pre_cmd = '''
     flox init
 '''
 cmd = '''
-    tomlq --in-place --toml-output '.options.systems = [ "x86_64-darwin", "aarch64-linux" ]' .flox/env/manifest.toml
+    tomlq --in-place --toml-output '.options.systems = [ "aarch64-darwin", "aarch64-linux" ]' .flox/env/manifest.toml
     flox install darwin.ps
 '''
 ignore_cmd_errors = true # build will fail on linux, that's fine
@@ -291,7 +291,7 @@ pre_cmd = '''
     flox init
 '''
 cmd = '''
-    tomlq --in-place --toml-output '.options.systems = [ "x86_64-darwin", "aarch64-linux" ]' .flox/env/manifest.toml
+    tomlq --in-place --toml-output '.options.systems = [ "aarch64-darwin", "aarch64-linux" ]' .flox/env/manifest.toml
     flox install darwin.ps
 '''
 ignore_cmd_errors = true # build will fail on linux, that's fine
@@ -319,7 +319,7 @@ pre_cmd = '''
     flox init
 '''
 cmd = '''
-    tomlq --in-place --toml-output '.options.systems = [ "x86_64-darwin", "aarch64-linux" ]' .flox/env/manifest.toml
+    tomlq --in-place --toml-output '.options.systems = [ "aarch64-darwin", "aarch64-linux" ]' .flox/env/manifest.toml
     flox install darwin.ps
 '''
 ignore_cmd_errors = true # build will fail on linux, that's fine
@@ -503,8 +503,7 @@ post_cmd = '''
 '''
 
 
-# Install a specific version of Node that doesn't exist on x86_64-darwin
-# so we get "constraints too tight" as a resolution message
+# Request a Node version unavailable on aarch64-darwin.
 [resolve.old_node]
 pre_cmd = "flox init"
 cmd = "flox install nodejs@14.16.1"
@@ -1007,7 +1006,7 @@ skip_if_output_exists = "envs/hello"
 pre_cmd = '''
     flox init
     tomlq --in-place --toml-output \
-        '.options.systems = [ "aarch64-darwin", "aarch64-linux", "x86_64-darwin", "x86_64-linux" ]' \
+        '.options.systems = [ "aarch64-darwin", "aarch64-linux", "x86_64-linux" ]' \
         .flox/env/manifest.toml
 '''
 cmd = "flox install hello"
```

**File**: `test_data/generated/envs/hello/hello.yaml` (modified, +5/-5)
```diff
@@ -1,18 +1,18 @@
 when:
   path: /api/v1/catalog/resolve
   method: POST
-  body: '{"items":[{"descriptors":[{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["aarch64-darwin"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["aarch64-linux"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["x86_64-darwin"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["x86_64-linux"]}],"name":"toplevel"}]}'
+  body: '{"items":[{"descriptors":[{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["aarch64-darwin"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["aarch64-linux"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"hello","systems":["x86_64-linux"]}],"name":"toplevel"}]}'
 then:
   status: 200
   header:
   - name: date
-    value: Fri, 20 Nov 2026 12:37:18 GMT
+    value: Mon, 07 Dec 2026 22:11:00 GMT
   - name: content-type
     value: application/json
   - name: content-length
-    value: '3456'
+    value: '2628'
   - name: server
     value: uvicorn
   - name: apigw-requestid
-    value: HI7HviNeoAMEYig=
-  body: '{"items":[{"name":"toplevel","page":{"page":1027867,"url":"","packages":[{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/gsnnaglyb9vpvqcgw3i4czy3n892smms-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"aarch64-darwin","outputs":[{"name":"out","store_path":"/nix/store/srhnlxadg479lhf3r6ijjc0arsxaimzs-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T03:13:10.948632Z","cache_uri":null,"install_id":"hello"},{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/izk77azi9bcldnpdw4c62hc637q8xm27-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"aarch64-linux","outputs":[{"name":"out","store_path":"/nix/store/qpp9968dpkv1c755nk13mrkrzpsvah18-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T03:41:41.675900Z","cache_uri":null,"install_id":"hello"},{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/n79msa08crm0rs3ychpq5q33w8z8a66y-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"x86_64-darwin","outputs":[{"name":"out","store_path":"/nix/store/1jmrg17ff86dgxmx6iaqb4lsnc0rj5vd-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T04:09:20.083544Z","cache_uri":null,"install_id":"hello"},{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/0j6kpwz4dm9964pssxn1zf5vql05y3fl-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"x86_64-linux","outputs":[{"name":"out","store_path":"/nix/store/nm7p8wxflggcwxfzayhysq4z6a1wg373-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T04:40:45.0468
```

**File**: `test_data/generated/envs/hello/manifest.lock` (modified, +21/-52)
```diff
@@ -13,7 +13,6 @@
       "systems": [
         "aarch64-darwin",
         "aarch64-linux",
-        "x86_64-darwin",
         "x86_64-linux"
       ]
     }
@@ -22,17 +21,17 @@
     {
       "attr_path": "hello",
       "broken": false,
-      "derivation": "/nix/store/gsnnaglyb9vpvqcgw3i4czy3n892smms-hello-2.12.3.drv",
+      "derivation": "/nix/store/xhs5rcg8mr36c38q1qykfv6qhnds3bvy-hello-2.12.3.drv",
       "description": "Program that produces a familiar, friendly greeting",
       "install_id": "hello",
       "license": "GPL-3.0-or-later",
-      "locked_url": "https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea",
+      "locked_url": "https://github.com/flox/nixpkgs?rev=c555305170f8bdcc9d420912c04cdf3d6d61d08c",
       "name": "hello-2.12.3",
       "pname": "hello",
-      "rev": "d407951447dcd00442e97087bf374aad70c04cea",
-      "rev_count": 1027867,
-      "rev_date": "2026-07-05T04:06:12Z",
-      "scrape_date": "2026-07-06T03:13:10.948632Z",
+      "rev": "c555305170f8bdcc9d420912c04cdf3d6d61d08c",
+      "rev_count": 1133805,
+      "rev_date": "2026-12-01T01:18:00Z",
+      "scrape_date": "2026-12-03T05:47:50.029372Z",
       "stabilities": [
         "staging",
         "unstable"
@@ -43,7 +42,7 @@
         "out"
       ],
       "outputs": {
-        "out": "/nix/store/srhnlxadg479lhf3r6ijjc0arsxaimzs-hello-2.12.3"
+        "out": "/nix/store/9wr3gaww7d6rg7dx43qaicpxagmv8x4l-hello-2.12.3"
       },
       "system": "aarch64-darwin",
       "group": "toplevel",
@@ -52,17 +51,17 @@
     {
       "attr_path": "hello",
       "broken": false,
-      "derivation": "/nix/store/izk77azi9bcldnpdw4c62hc637q8xm27-hello-2.12.3.drv",
+      "derivation": "/nix/store/i97ap45g5lnrwkm92zyw3783212znm29-hello-2.12.3.drv",
       "description": "Program that produces a familiar, friendly greeting",
       "install_id": "hello",
       "license": "GPL-3.0-or-later",
-      "locked_url": "https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea",
+      "locked_url": "https://github.com/flox/nixpkgs?rev=c555305170f8bdcc9d420912c04cdf3d6d61d08c",
       "name": "hello-2.12.3",
       "pname": "hello",
-      "rev": "d407951447dcd00442e97087bf374aad70c04cea",
-      "rev_count": 1027867,
-      "rev_date": "2026-07-05T04:06:12Z",
-      "scrape_date": "2026-07-06T03:41:41.675900Z",
+      "rev": "c555305170f8bdcc9d420912c04cdf3d6d61d08c",
+      "rev_count": 1133805,
+      "rev_date": "2026-12-01T01:18:00Z",
+      "scrape_date": "2026-12-03T06:15:07.283718Z",
       "stabilities": [
         "staging",
         "unstable"
@@ -73,7 +72,7 @@
         "out"
       ],
       "outputs": {
-        "out": "/nix/store/qpp9968dpkv1c755nk13mrkrzpsvah18-hello-2.12.3"
+        "out": "/nix/store/cwn3i5s0ad1p1rn9ydg1wd3ql0rm2lri-hello-2.12.3"
       },
       "system": "aarch64-linux",
       "group": "toplevel",
@@ -82,17 +81,17 @@
     {
       "attr_path": "hello",
       "broken": false,
-      "derivation": "/nix/store/n79msa08crm0rs3ychpq5q33w8z8a66y-hello-2.12.3.drv",
+      "derivation": "/nix/store/rn7g165i9hzzznzrlh53gli2nfzmf97n-hello-2.12.3.drv",
       "description": "Program that produces a familiar, friendly greeting",
       "install_id": "hello",
       "license": "GPL-3.0-or-later",
-      "locked_url": "https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea",
+      "locked_url": "https://github.com/flox/nixpkgs?rev=c555305170f8bdcc9d420912c04cdf3d6d61d08c",
       "name": "hello-2.12.3",
       "pname": "hello",
-      "rev": "d407951447dcd00442e97087bf374aad70c04cea",
-      "rev_count": 1027867,
-      "rev_date": "2026-07-05T04:06:12Z",
-      "scrape_date": "2026-07-06T04:09:20.083544Z",
+      "rev": "c555305170f8bdcc9d420912c04cdf3d6d61d08c",
+      "rev_count": 1133805,
+      "rev_date": "2026-12-01T01:18:00Z",
+      "scrape_date": "2026-12-03T06:43:40.217725Z",
       "stabilities": [
         "staging",
         "unstable"
@@ -103,37 +102,7 @@
         "out"
       ],
       "outputs": {
-        "out": "/nix/store/1jmrg17ff86dgxmx6iaqb4lsnc0rj5vd-hello-2.12.3"
-      },
-      "system": "x86_64-darwin",
-      "group": "toplevel",
-      "priority": 5
-    },
-    {
-      "attr_path": "hello",
-      "broken": false,
-      "derivation": "/nix/store/0j6kpwz4dm9964pssxn1zf5vql05y3fl-hello-2.12.3.drv",
-      "description": "Program that produces a familiar, friendly greeting",
-      "install_id": "hello",
-      "license": "GPL-3.0-or-later",
-      "locked_url": "https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea",
-      "name": "hello-2.12.3",
-      "pname": "hello",
-      "rev": "d407951447dcd00442e97087bf374aad70c04cea",
-      "rev_count": 1027867,
-      "rev_date": "2026-07-05T04:06:12Z",
-      "scrape_date": "2026-07-06T04:40:45.046860Z",
-      "stabilities": [
-        "staging",
-        "unstable"
-      ],
-      "unfree": false,
-      "version": "2.12.3",
-      "outputs_to_instal
```

**File**: `test_data/generated/envs/hello/manifest.toml` (modified, +1/-1)
```diff
@@ -16,4 +16,4 @@ hello.pkg-path = "hello"
 [build]
 
 [options]
-systems = ["aarch64-darwin", "aarch64-linux", "x86_64-darwin", "x86_64-linux"]
+systems = ["aarch64-darwin", "aarch64-linux", "x86_64-linux"]
```

**File**: `test_data/generated/envs/hello_as_greeting/hello_as_greeting.yaml` (modified, +5/-5)
```diff
@@ -1,18 +1,18 @@
 when:
   path: /api/v1/catalog/resolve
   method: POST
-  body: '{"items":[{"descriptors":[{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["aarch64-darwin"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["aarch64-linux"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["x86_64-darwin"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["x86_64-linux"]}],"name":"toplevel"}]}'
+  body: '{"items":[{"descriptors":[{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["aarch64-darwin"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["aarch64-linux"]},{"allow_broken":null,"allow_insecure":null,"allow_pre_releases":null,"allow_unfree":null,"attr_path":"hello","install_id":"greeting","systems":["x86_64-linux"]}],"name":"toplevel"}]}'
 then:
   status: 200
   header:
   - name: date
-    value: Fri, 20 Nov 2026 12:38:01 GMT
+    value: Mon, 07 Dec 2026 22:10:55 GMT
   - name: content-type
     value: application/json
   - name: content-length
-    value: '3468'
+    value: '2637'
   - name: server
     value: uvicorn
   - name: apigw-requestid
-    value: HI7OfgD0oAMEMBw=
-  body: '{"items":[{"name":"toplevel","page":{"page":1027867,"url":"","packages":[{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/gsnnaglyb9vpvqcgw3i4czy3n892smms-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"aarch64-darwin","outputs":[{"name":"out","store_path":"/nix/store/srhnlxadg479lhf3r6ijjc0arsxaimzs-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T03:13:10.948632Z","cache_uri":null,"install_id":"greeting"},{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/izk77azi9bcldnpdw4c62hc637q8xm27-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"aarch64-linux","outputs":[{"name":"out","store_path":"/nix/store/qpp9968dpkv1c755nk13mrkrzpsvah18-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T03:41:41.675900Z","cache_uri":null,"install_id":"greeting"},{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/n79msa08crm0rs3ychpq5q33w8z8a66y-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"x86_64-darwin","outputs":[{"name":"out","store_path":"/nix/store/1jmrg17ff86dgxmx6iaqb4lsnc0rj5vd-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_date":"2026-07-06T04:09:20.083544Z","cache_uri":null,"install_id":"greeting"},{"catalog":"nixpkgs","attr_path":"hello","pkg_path":"hello","derivation":"/nix/store/0j6kpwz4dm9964pssxn1zf5vql05y3fl-hello-2.12.3.drv","name":"hello-2.12.3","pname":"hello","version":"2.12.3","system":"x86_64-linux","outputs":[{"name":"out","store_path":"/nix/store/nm7p8wxflggcwxfzayhysq4z6a1wg373-hello-2.12.3"}],"outputs_to_install":["out"],"description":"Program that produces a familiar, friendly greeting","license":"GPL-3.0-or-later","locked_url":"https://github.com/flox/nixpkgs?rev=d407951447dcd00442e97087bf374aad70c04cea","rev":"d407951447dcd00442e97087bf374aad70c04cea","rev_count":1027867,"rev_date":"2026-07-05T04:06:12Z","broken":false,"insecure":false,"unfree":false,"missing_builds":false,"stabilities":["staging","unstable"],"scrape_d
```

#### Recent Merged Pull Requests:
- **PR #4965** (closed): ci(auto-label): trigger on `pull_request`, skip forks and Dependabot (@mkenigs-agent[bot])
- **PR #4963** (2026-12-08): test: refresh catalog fixtures for supported systems (@mkenigs)
- **PR #4961** (2026-12-07): fix(edit): abort when the editor exits unsuccessfully (@mkenigs)
- **PR #4960** (2026-12-07): perf(sentry): disable sampling for CLI performance traces (@mkenigs-agent[bot])
- **PR #4953** (closed): perf(sentry): send only first-party INFO-and-above spans (DEV-534) (@stephenyeargin)
- **PR #4950** (2026-12-03): feat(ci): approve owner-endorsed low-risk pull requests (@mkenigs)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
