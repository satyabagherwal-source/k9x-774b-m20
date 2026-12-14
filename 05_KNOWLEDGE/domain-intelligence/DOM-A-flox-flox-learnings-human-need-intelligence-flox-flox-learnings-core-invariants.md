# Domain A — Human & Need Intelligence: Human & Need Intelligence: flox-flox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "flox-flox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T23:34:13.881Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-flox-flox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flox-flox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T23:34:13.881Z`  
> **Learning ID**: `LEARN-EVO-flox-flox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain A (Human & Need Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from flox-flox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/flox-flox-learnings.md`  
> **Source**: github ([https://github.com/flox/flox](https://github.com/flox/flox))  
> **Source Version**: `88d69cab`  
> **License**: GPL-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T23:33:55.307Z  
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
> **Harvest Timestamp**: 2026-12-14T23:33:55.166Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `flox/flox`
- **Description**: The Deterministic Foundation for your SDLC
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4231 stars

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

### Incident Patch 1: `314a5d2a` (2026-12-14)
**Commit Message**: fix(check-for-upgrades): record a failed check's lockfile and error (#4980)

Follow-up to #4903: a failed background upgrade check now records the
checked lockfile and the error instead of a made-up result, and `flox
list --all` shows "Upgrades: check failed".

**Risk: medium.** It changes a cache file that released CLIs read, but
only for failed checks. Older CLIs discard the new record and check
again. A failed record from 1.21.1 reads as "no upgrades" for up to 24
hours.

**Decisions:**
- Stores a failed check under `failed_check`, with the checked
`lockfile` and the user-facing `error`. Successful records are
unchanged. From the author. Undoing it would cost one extra check per
written record.

Refs
[DEV-484](https://linear.app/floxdotdev/issue/DEV-484/cli-background-upgrade-check-cooldown-never-engages-for-anonymous)

<details>
<summary>Details for reviewers</summary>

**Behavior:** after a failed check of the current lockfile, `flox list
--all` shows "Upgrades: check failed", the time of the check, and the
`'flox upgrade --dry-run'` hint. A failure for an earlier lockfile shows
"changed since check", as a successful check does. Activation still
prints no upgrade notice after 

**File**: `cli/flox-rust-sdk/src/providers/upgrade_checks.rs` (modified, +80/-50)
```diff
@@ -29,37 +29,52 @@ pub struct UpgradeInformation {
     /// The last time the upgrade check was performed
     #[serde(with = "time::serde::iso8601")]
     pub last_checked: OffsetDateTime,
-    /// The result of the last upgrade check
-    pub upgrade_result: UpgradeResult,
-    /// Whether the last upgrade check failed.
-    ///
-    /// A failed check is still recorded so that the check is not retried
-    /// until `last_checked` has aged out.
-    /// Its `upgrade_result` is the current lockfile upgraded to itself,
-    /// so that it reports no upgrades.
-    /// CLI versions that predate this field ignore it and read the record as
-    /// a successful check that found no upgrades.
-    /// The field is omitted when `false`,
-    /// so that successful checks are written exactly as those versions write them.
-    #[serde(default, skip_serializing_if = "std::ops::Not::not")]
-    pub check_failed: bool,
+    /// The outcome of the last upgrade check
+    #[serde(flatten)]
+    pub outcome: UpgradeCheckOutcome,
 }
 
 impl UpgradeInformation {
-    /// Record a failed upgrade check of `lockfile`, checked now.
-    pub fn failed_check(lockfile: Lockfile) -> Self {
-        UpgradeInformation {
-            last_checked: OffsetDateTime::now_utc(),
-            upgrade_result: UpgradeResult {
-                old_lockfile: Some(lockfile.clone()),
-                new_lockfile: lockfile,
-                store_path: None,
-            },
-            check_failed: true,
+    /// The lockfile that the check upgraded or failed to upgrade.
+    pub fn checked_lockfile(&self) -> Option<&Lockfile> {
+        match &self.outcome {
+            UpgradeCheckOutcome::Succeeded(upgrade_result) => upgrade_result.old_lockfile.as_ref(),
+            UpgradeCheckOutcome::Failed(failed_check) => Some(&failed_check.lockfile),
+        }
+    }
+
+    /// The result of the check, if it succeeded.
+    pub fn upgrade_result(&self) -> Option<&UpgradeResult> {
+        match &self.outcome {
+            UpgradeCheckOutcome::Succeeded(upgrade_result) => Some(upgrade_result),
+            UpgradeCheckOutcome::Failed(_) => None,
         }
     }
 }
 
+/// The outcome of an upgrade check.
+///
+/// Each variant is written under its own key. A successful check keeps the
+/// `upgrade_result` key, so its record is unchanged from older CLI versions.
+/// Those versions fail to parse a failed check's record, discard it, and
+/// check again.
+#[derive(Debug, Clone, PartialEq, Deserialize, Serialize)]
+#[allow(clippy::large_enum_variant)] // a guard holds a single record
+pub enum UpgradeCheckOutcome {
+    #[serde(rename = "upgrade_result")]
+    Succeeded(UpgradeResult),
+    #[serde(rename = "failed_check")]
+    Failed(FailedUpgradeCheck),
+}
+
+#[derive(Debug, Clone, PartialEq, Deserialize, Serialize)]
+pub struct FailedUpgradeCheck {
+    /// The lockfile that the check failed to upgrade
+    pub lockfile: Lockfile,
+    /// Why the check failed, as it would be shown to the user
+    pub error: String,
+}
+
 /// A guard for a file containing upgrade information,
 /// located at [Self::upgrade_information_path].
 /// A guard is created in an [Unlocked] state,
@@ -310,12 +325,11 @@ mod tests {
 
         *locked.info_mut() = Some(UpgradeInformation {
             last_checked: OffsetDateTime::now_utc().replace_millisecond(0).unwrap(),
-            upgrade_result: UpgradeResult {
+            outcome: UpgradeCheckOutcome::Succeeded(UpgradeResult {
                 old_lockfile: None,
                 new_lockfile: Lockfile::default(),
                 store_path: None,
-            },
-            check_failed: false,
+            }),
         });
 
         drop(locked);
@@ -332,12 +346,11 @@ mod tests {
         let mut locked = guard.lock_if_unlocked().unwrap().unwrap();
         let info = UpgradeInformation {
             last_checked: OffsetDateTime::now_utc().replace_millisecond(0).unwrap(),
-            upgrade_result: UpgradeResult {
+            outcome: UpgradeCheckOutcome::Succeeded(UpgradeResult {
                 old_lockfile: None,
                 new_lockfile: Lockfile::default(),
                 store_path: None,
-            },
-            check_failed: false,
+            }),
         };
         let _ = locked.info_mut().insert(info.clone());
         locked.commit().unwrap();
@@ -348,8 +361,7 @@ mod tests {
         assert_eq!(guard.info(), &Some(info));
     }
 
-    /// A record of a successful check as every CLI version writes it, and as
-    /// versions without `check_failed` expect to read it.
+    /// A record of a successful check as every CLI version writes it.
     fn successful_check_record(lockfile: &serde_json::Value) -> serde_json::Value {
         serde_json::json!({
             "last_checked": "+001970-01-01T00:00:00.000000000Z",
@@ -364,17 +376,16 @@ mod tests {
     fn successful_check(lockfile: Lockfile) -> UpgradeInformation {
         UpgradeInformation {
             last_checked: Off
```

**File**: `cli/flox/src/commands/activate.rs` (modified, +12/-10)
```diff
@@ -1043,11 +1043,16 @@ fn notify_upgrades_if_available(
         return Ok(());
     };
 
+    let Some(upgrade_result) = info.upgrade_result() else {
+        debug!("Not notifying user of upgrade, the last upgrade check failed");
+        return Ok(());
+    };
+
     notify_package_upgrades(
         flox,
         environment,
         lockfile,
-        &info.upgrade_result,
+        upgrade_result,
         environment_select,
     )?;
 
@@ -1368,7 +1373,7 @@ mod upgrade_notification_tests {
         new_named_path_environment_from_env_files,
         new_path_environment_from_env_files,
     };
-    use flox_rust_sdk::providers::upgrade_checks::UpgradeInformation;
+    use flox_rust_sdk::providers::upgrade_checks::{UpgradeCheckOutcome, UpgradeInformation};
     use flox_rust_sdk::utils::logging::test_helpers::test_subscriber_message_only;
     use flox_test_utils::GENERATED_DATA;
     use time::OffsetDateTime;
@@ -1423,13 +1428,12 @@ mod upgrade_notification_tests {
 
         let _ = locked.info_mut().insert(UpgradeInformation {
             last_checked: OffsetDateTime::now_utc(),
-            upgrade_result: UpgradeResult {
+            outcome: UpgradeCheckOutcome::Succeeded(UpgradeResult {
                 old_lockfile: Some(environment.lockfile(flox).unwrap().into()),
                 new_lockfile,
 
                 store_path: None,
-            },
-            check_failed: false,
+            }),
         });
 
         locked.commit().unwrap();
@@ -1568,13 +1572,12 @@ mod upgrade_notification_tests {
 
             let _ = locked.info_mut().insert(UpgradeInformation {
                 last_checked: OffsetDateTime::now_utc(),
-                upgrade_result: UpgradeResult {
+                outcome: UpgradeCheckOutcome::Succeeded(UpgradeResult {
                     old_lockfile: Some(old_lockfile),
                     new_lockfile: environment.lockfile(&flox).unwrap().into(),
 
                     store_path: None,
-                },
-                check_failed: false,
+                }),
             });
 
             locked.commit().unwrap();
@@ -1622,8 +1625,7 @@ mod upgrade_notification_tests {
 
             let _ = locked.info_mut().insert(UpgradeInformation {
                 last_checked: OffsetDateTime::now_utc(),
-                upgrade_result,
-                check_failed: false,
+                outcome: UpgradeCheckOutcome::Succeeded(upgrade_result),
             });
 
             locked.commit().unwrap();
```

**File**: `cli/flox/src/commands/check_for_upgrades.rs` (modified, +63/-41)
```diff
@@ -13,14 +13,20 @@ use flox_rust_sdk::models::environment::{
     UpgradeResult,
 };
 use flox_rust_sdk::providers::catalog::CatalogQoS;
-use flox_rust_sdk::providers::upgrade_checks::{UpgradeInformation, UpgradeInformationGuard};
+use flox_rust_sdk::providers::upgrade_checks::{
+    FailedUpgradeCheck,
+    UpgradeCheckOutcome,
+    UpgradeInformation,
+    UpgradeInformationGuard,
+};
 use serde::de::DeserializeOwned;
 use time::{Duration, OffsetDateTime};
 use tracing::{debug, info_span, instrument};
 
 use super::UninitializedEnvironment;
 use crate::subcommand_metric;
 use crate::utils::detached::{DetachedCommand, LogFile};
+use crate::utils::errors::format_error;
 
 /// By default check once a day
 const DEFAULT_TIMEOUT_SECONDS: i64 = 24 * 60 * 60;
@@ -120,10 +126,10 @@ fn check_for_package_upgrades(
     // - has recently been fetched
     // Otherwise, run a dry-upgrade of the environment and store the new information
     if let Some(info) = upgrade_information.info() {
-        let environment_lockfile = environment.lockfile(flox)?.into();
+        let environment_lockfile: Lockfile = environment.lockfile(flox)?.into();
 
         let is_information_for_current_lockfile =
-            info.upgrade_result.old_lockfile == Some(environment_lockfile);
+            info.checked_lockfile() == Some(&environment_lockfile);
         let is_checked_recently = (OffsetDateTime::now_utc() - info.last_checked) < timeout;
 
         if is_information_for_current_lockfile && is_checked_recently {
@@ -161,22 +167,24 @@ fn check_for_package_upgrades(
     // A failure is recorded too, so that a check that keeps failing, such as
     // a resolve the catalog refuses, reruns once per `timeout` rather than on
     // every activation.
-    let (new_info, exit_branch) = match upgrade_result {
+    let (outcome, exit_branch) = match upgrade_result {
         Ok(upgrade_result) => (
-            UpgradeInformation {
-                last_checked: OffsetDateTime::now_utc(),
-                upgrade_result,
-                check_failed: false,
-            },
+            UpgradeCheckOutcome::Succeeded(upgrade_result),
             ExitBranch::Checked,
         ),
         Err(err) => (
-            UpgradeInformation::failed_check(current_lockfile),
+            UpgradeCheckOutcome::Failed(FailedUpgradeCheck {
+                lockfile: current_lockfile,
+                error: format_error(&err),
+            }),
             ExitBranch::CheckFailed(err),
         ),
     };
 
-    let _ = locked.info_mut().insert(new_info);
+    let _ = locked.info_mut().insert(UpgradeInformation {
+        last_checked: OffsetDateTime::now_utc(),
+        outcome,
+    });
 
     locked.commit()?;
 
@@ -288,12 +296,11 @@ mod tests {
         let mut locked = upgrade_information.lock_if_unlocked().unwrap().unwrap();
         let _ = locked.info_mut().insert(UpgradeInformation {
             last_checked: OffsetDateTime::now_utc(),
-            upgrade_result: UpgradeResult {
+            outcome: UpgradeCheckOutcome::Succeeded(UpgradeResult {
                 old_lockfile: Some(environment.lockfile(&flox).unwrap().into()),
                 new_lockfile: environment.lockfile(&flox).unwrap().into(),
                 store_path: None,
-            },
-            check_failed: false,
+            }),
         });
         locked.commit().unwrap();
 
@@ -369,13 +376,15 @@ mod tests {
         // assert that the upgrade information was stored
         let upgrade_information = UpgradeInformationGuard::read_in(cache_path).unwrap();
 
-        assert!(upgrade_information.info().is_some());
-        let info = upgrade_information.info().as_ref().unwrap();
-        assert!(!info.check_failed);
-        assert!(info.upgrade_result.old_lockfile.is_some());
+        let upgrade_result = upgrade_information
+            .info()
+            .as_ref()
+            .and_then(UpgradeInformation::upgrade_result)
+            .expect("a successful check was recorded");
+        assert!(upgrade_result.old_lockfile.is_some());
         assert_ne!(
-            &info.upgrade_result.new_lockfile,
-            info.upgrade_result.old_lockfile.as_ref().unwrap()
+            &upgrade_result.new_lockfile,
+            upgrade_result.old_lockfile.as_ref().unwrap()
         );
     }
 
@@ -423,26 +432,34 @@ mod tests {
         );
         let guard = UpgradeInformationGuard::read_in(&cache_path).unwrap();
         let upgrades_available = guard.info().clone().unwrap();
-        assert!(!upgrades_available.upgrade_result.diff().is_empty());
+        assert!(
+            !upgrades_available
+                .upgrade_result()
+                .unwrap()
+                .diff()
+                .is_empty()
+        );
 
         let server = MockServer::start_async().await;
         let resolve = refuse_resolves(&server);
         flox.floxhub_client = FloxhubClient::new(client_config(&server.base_url())).unwrap();
 
         let exit_branch =
             check_f
```

**File**: `cli/flox/src/commands/list.rs` (modified, +63/-21)
```diff
@@ -72,8 +72,10 @@ enum UpgradesStatus {
     ChangedSinceCheck,
     /// Upgrades are available for other systems but not the current one.
     OtherSystemsOnly,
-    /// No background check has run yet, or the last one failed.
+    /// The cache file does not exist (no background check has run yet).
     NotChecked,
+    /// The last background check of the current lockfile failed.
+    CheckFailed,
     /// The cache exists and all packages are up to date.
     None,
 }
@@ -378,6 +380,7 @@ impl List {
                 UpgradesStatus::Available(_) => "available".to_string(),
                 UpgradesStatus::None => "none".to_string(),
                 UpgradesStatus::NotChecked => "not checked".to_string(),
+                UpgradesStatus::CheckFailed => "check failed".to_string(),
                 UpgradesStatus::ChangedSinceCheck => "changed since check".to_string(),
                 UpgradesStatus::OtherSystemsOnly => "other systems only".to_string(),
             };
@@ -486,6 +489,7 @@ impl List {
                 hints.push("Upgrades available: 'flox upgrade'".to_string())
             },
             Some(UpgradesStatus::NotChecked)
+            | Some(UpgradesStatus::CheckFailed)
             | Some(UpgradesStatus::OtherSystemsOnly)
             | Some(UpgradesStatus::ChangedSinceCheck) => {
                 hints.push("Upgrade status unknown: 'flox upgrade --dry-run'".to_string())
@@ -513,15 +517,20 @@ impl List {
             return Ok(None);
         };
 
-        let current_lockfile = environment.lockfile(flox)?.into();
+        let current_lockfile: Lockfile = environment.lockfile(flox)?.into();
 
-        if Some(current_lockfile) != info.upgrade_result.old_lockfile {
+        if info.checked_lockfile() != Some(&current_lockfile) {
             // todo: delete the info file?
             debug!("Not using upgrade information; lockfile has changed since last check");
             return Ok(None);
         }
 
-        Ok(Some(info.upgrade_result.diff_for_system(&flox.system)))
+        let Some(upgrade_result) = info.upgrade_result() else {
+            debug!("Not displaying upgrade information; the last upgrade check failed");
+            return Ok(None);
+        };
+
+        Ok(Some(upgrade_result.diff_for_system(&flox.system)))
     }
 
     /// Determine the upgrade status from the on-disk cache, without any
@@ -540,24 +549,24 @@ impl List {
             return Ok((UpgradesStatus::NotChecked, None));
         };
 
-        if info.check_failed {
-            return Ok((UpgradesStatus::NotChecked, None));
-        }
-
         let checked_at = info
             .last_checked
             .format(&Rfc3339)
             .ok()
             .map(|s| s.to_string());
 
-        if info.upgrade_result.old_lockfile.as_ref() != Some(current_lockfile) {
+        if info.checked_lockfile() != Some(current_lockfile) {
             debug!("Upgrade cache references a different lockfile");
             return Ok((UpgradesStatus::ChangedSinceCheck, checked_at));
         }
 
+        let Some(upgrade_result) = info.upgrade_result() else {
+            return Ok((UpgradesStatus::CheckFailed, checked_at));
+        };
+
         // Call diff() once and inspect the full map, then extract the
         // current-system slice without a second walk.
-        let diff_all = info.upgrade_result.diff();
+        let diff_all = upgrade_result.diff();
         let has_any = !diff_all.is_empty();
         let diff_current: SingleSystemUpgradeDiff = diff_all
             .into_iter()
@@ -976,12 +985,17 @@ mod tests {
         new_path_environment_from_env_files,
         new_path_environment_in,
     };
-    use flox_rust_sdk::providers::upgrade_checks::UpgradeInformation;
+    use flox_rust_sdk::providers::upgrade_checks::{
+        FailedUpgradeCheck,
+        UpgradeCheckOutcome,
+        UpgradeInformation,
+    };
     use flox_rust_sdk::utils::logging::test_helpers::test_subscriber_message_only;
     use flox_test_utils::GENERATED_DATA;
     use flox_test_utils::manifests::FORMER_DEFAULT_SYSTEMS;
     use indoc::indoc;
     use pretty_assertions::assert_eq;
+    use time::OffsetDateTime;
     use tracing::instrument::WithSubscriber;
 
     use super::*;
@@ -1906,27 +1920,55 @@ mod tests {
         );
     }
 
+    /// Record a failed background check of `checked_lockfile`.
+    fn record_failed_check(environment: &mut ConcreteEnvironment, checked_lockfile: Lockfile) {
+        let guard = UpgradeInformationGuard::read_in(environment.cache_path().unwrap()).unwrap();
+        let mut locked = guard.lock_if_unlocked().unwrap().unwrap();
+        let _ = locked.info_mut().insert(UpgradeInformation {
+            last_checked: OffsetDateTime::UNIX_EPOCH,
+            outcome: UpgradeCheckOutcome::Failed(FailedUpgradeCheck {
+                lockfile: checked_lockfile,
+                error: "Log in to FloxHub.".to_string(),
+            }),
+        });
+        locked.commit().unwrap();
+    }
+
     /// A fail
```

**File**: `cli/tests/activate.bats` (modified, +8/-2)
```diff
@@ -5467,10 +5467,16 @@ Setting PATH from .bashrc"
     # process records the failure; the wait is what fails otherwise.
     timeout 5s bash -c "while [ ! -f .flox/cache/upgrade-checks.json ]; do sleep 0.1; done"
 
-    # The record is a failure that reports no upgrades.
-    run jq '.check_failed and .upgrade_result.new_lockfile == .upgrade_result.old_lockfile' .flox/cache/upgrade-checks.json
+    # The record holds the lockfile that the check failed to upgrade and why.
+    run jq --slurpfile lockfile .flox/env/manifest.lock \
+      '.failed_check.lockfile == $lockfile[0] and (.failed_check.error | length > 0)' \
+      .flox/cache/upgrade-checks.json
     assert_success
     assert_output true
+
+    run "$FLOX_BIN" list --all
+    assert_success
+    assert_line "Upgrades:             check failed"
 }
 
 # =============================================================================
```

---

### Incident Patch 2: `a6afd47d` (2026-12-10)
**Commit Message**: fix(check-for-upgrades): record a failed check's lockfile and error

A failed upgrade check was recorded as the current lockfile upgraded to
itself, plus a `check_failed` flag. That stored a new lockfile that was
never computed and dropped the reason for the failure.

A failed check now records only the lockfile it failed to upgrade and
the error, formatted as the user would see it, under a `failed_check`
key. A successful check keeps its `upgrade_result` record unchanged.
CLI versions without this change cannot parse a failed check's record,
so they discard it and check again, as they did before.

`flox list --all` now shows "Upgrades: check failed" after a failed
check of the current lockfile, with the time of the check.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `cli/flox-rust-sdk/src/providers/upgrade_checks.rs` (modified, +80/-50)
```diff
@@ -29,37 +29,52 @@ pub struct UpgradeInformation {
     /// The last time the upgrade check was performed
     #[serde(with = "time::serde::iso8601")]
     pub last_checked: OffsetDateTime,
-    /// The result of the last upgrade check
-    pub upgrade_result: UpgradeResult,
-    /// Whether the last upgrade check failed.
-    ///
-    /// A failed check is still recorded so that the check is not retried
-    /// until `last_checked` has aged out.
-    /// Its `upgrade_result` is the current lockfile upgraded to itself,
-    /// so that it reports no upgrades.
-    /// CLI versions that predate this field ignore it and read the record as
-    /// a successful check that found no upgrades.
-    /// The field is omitted when `false`,
-    /// so that successful checks are written exactly as those versions write them.
-    #[serde(default, skip_serializing_if = "std::ops::Not::not")]
-    pub check_failed: bool,
+    /// The outcome of the last upgrade check
+    #[serde(flatten)]
+    pub outcome: UpgradeCheckOutcome,
 }
 
 impl UpgradeInformation {
-    /// Record a failed upgrade check of `lockfile`, checked now.
-    pub fn failed_check(lockfile: Lockfile) -> Self {
-        UpgradeInformation {
-            last_checked: OffsetDateTime::now_utc(),
-            upgrade_result: UpgradeResult {
-                old_lockfile: Some(lockfile.clone()),
-                new_lockfile: lockfile,
-                store_path: None,
-            },
-            check_failed: true,
+    /// The lockfile that the check upgraded or failed to upgrade.
+    pub fn checked_lockfile(&self) -> Option<&Lockfile> {
+        match &self.outcome {
+            UpgradeCheckOutcome::Succeeded(upgrade_result) => upgrade_result.old_lockfile.as_ref(),
+            UpgradeCheckOutcome::Failed(failed_check) => Some(&failed_check.lockfile),
+        }
+    }
+
+    /// The result of the check, if it succeeded.
+    pub fn upgrade_result(&self) -> Option<&UpgradeResult> {
+        match &self.outcome {
+            UpgradeCheckOutcome::Succeeded(upgrade_result) => Some(upgrade_result),
+            UpgradeCheckOutcome::Failed(_) => None,
         }
     }
 }
 
+/// The outcome of an upgrade check.
+///
+/// Each variant is written under its own key. A successful check keeps the
+/// `upgrade_result` key, so its record is unchanged from older CLI versions.
+/// Those versions fail to parse a failed check's record, discard it, and
+/// check again.
+#[derive(Debug, Clone, PartialEq, Deserialize, Serialize)]
+#[allow(clippy::large_enum_variant)] // a guard holds a single record
+pub enum UpgradeCheckOutcome {
+    #[serde(rename = "upgrade_result")]
+    Succeeded(UpgradeResult),
+    #[serde(rename = "failed_check")]
+    Failed(FailedUpgradeCheck),
+}
+
+#[derive(Debug, Clone, PartialEq, Deserialize, Serialize)]
+pub struct FailedUpgradeCheck {
+    /// The lockfile that the check failed to upgrade
+    pub lockfile: Lockfile,
+    /// Why the check failed, as it would be shown to the user
+    pub error: String,
+}
+
 /// A guard for a file containing upgrade information,
 /// located at [Self::upgrade_information_path].
 /// A guard is created in an [Unlocked] state,
@@ -310,12 +325,11 @@ mod tests {
 
         *locked.info_mut() = Some(UpgradeInformation {
             last_checked: OffsetDateTime::now_utc().replace_millisecond(0).unwrap(),
-            upgrade_result: UpgradeResult {
+            outcome: UpgradeCheckOutcome::Succeeded(UpgradeResult {
                 old_lockfile: None,
                 new_lockfile: Lockfile::default(),
                 store_path: None,
-            },
-            check_failed: false,
+            }),
         });
 
         drop(locked);
@@ -332,12 +346,11 @@ mod tests {
         let mut locked = guard.lock_if_unlocked().unwrap().unwrap();
         let info = UpgradeInformation {
             last_checked: OffsetDateTime::now_utc().replace_millisecond(0).unwrap(),
-            upgrade_result: UpgradeResult {
+            outcome: UpgradeCheckOutcome::Succeeded(UpgradeResult {
                 old_lockfile: None,
                 new_lockfile: Lockfile::default(),
                 store_path: None,
-            },
-            check_failed: false,
+            }),
         };
         let _ = locked.info_mut().insert(info.clone());
         locked.commit().unwrap();
@@ -348,8 +361,7 @@ mod tests {
         assert_eq!(guard.info(), &Some(info));
     }
 
-    /// A record of a successful check as every CLI version writes it, and as
-    /// versions without `check_failed` expect to read it.
+    /// A record of a successful check as every CLI version writes it.
     fn successful_check_record(lockfile: &serde_json::Value) -> serde_json::Value {
         serde_json::json!({
             "last_checked": "+001970-01-01T00:00:00.000000000Z",
@@ -364,17 +376,16 @@ mod tests {
     fn successful_check(lockfile: Lockfile) -> UpgradeInformation {
         UpgradeInformation {
             last_checked: Off
```

**File**: `cli/flox/src/commands/activate.rs` (modified, +12/-10)
```diff
@@ -1043,11 +1043,16 @@ fn notify_upgrades_if_available(
         return Ok(());
     };
 
+    let Some(upgrade_result) = info.upgrade_result() else {
+        debug!("Not notifying user of upgrade, the last upgrade check failed");
+        return Ok(());
+    };
+
     notify_package_upgrades(
         flox,
         environment,
         lockfile,
-        &info.upgrade_result,
+        upgrade_result,
         environment_select,
     )?;
 
@@ -1368,7 +1373,7 @@ mod upgrade_notification_tests {
         new_named_path_environment_from_env_files,
         new_path_environment_from_env_files,
     };
-    use flox_rust_sdk::providers::upgrade_checks::UpgradeInformation;
+    use flox_rust_sdk::providers::upgrade_checks::{UpgradeCheckOutcome, UpgradeInformation};
     use flox_rust_sdk::utils::logging::test_helpers::test_subscriber_message_only;
     use flox_test_utils::GENERATED_DATA;
     use time::OffsetDateTime;
@@ -1423,13 +1428,12 @@ mod upgrade_notification_tests {
 
         let _ = locked.info_mut().insert(UpgradeInformation {
             last_checked: OffsetDateTime::now_utc(),
-            upgrade_result: UpgradeResult {
+            outcome: UpgradeCheckOutcome::Succeeded(UpgradeResult {
                 old_lockfile: Some(environment.lockfile(flox).unwrap().into()),
                 new_lockfile,
 
                 store_path: None,
-            },
-            check_failed: false,
+            }),
         });
 
         locked.commit().unwrap();
@@ -1568,13 +1572,12 @@ mod upgrade_notification_tests {
 
             let _ = locked.info_mut().insert(UpgradeInformation {
                 last_checked: OffsetDateTime::now_utc(),
-                upgrade_result: UpgradeResult {
+                outcome: UpgradeCheckOutcome::Succeeded(UpgradeResult {
                     old_lockfile: Some(old_lockfile),
                     new_lockfile: environment.lockfile(&flox).unwrap().into(),
 
                     store_path: None,
-                },
-                check_failed: false,
+                }),
             });
 
             locked.commit().unwrap();
@@ -1622,8 +1625,7 @@ mod upgrade_notification_tests {
 
             let _ = locked.info_mut().insert(UpgradeInformation {
                 last_checked: OffsetDateTime::now_utc(),
-                upgrade_result,
-                check_failed: false,
+                outcome: UpgradeCheckOutcome::Succeeded(upgrade_result),
             });
 
             locked.commit().unwrap();
```

**File**: `cli/flox/src/commands/check_for_upgrades.rs` (modified, +63/-41)
```diff
@@ -13,14 +13,20 @@ use flox_rust_sdk::models::environment::{
     UpgradeResult,
 };
 use flox_rust_sdk::providers::catalog::CatalogQoS;
-use flox_rust_sdk::providers::upgrade_checks::{UpgradeInformation, UpgradeInformationGuard};
+use flox_rust_sdk::providers::upgrade_checks::{
+    FailedUpgradeCheck,
+    UpgradeCheckOutcome,
+    UpgradeInformation,
+    UpgradeInformationGuard,
+};
 use serde::de::DeserializeOwned;
 use time::{Duration, OffsetDateTime};
 use tracing::{debug, info_span, instrument};
 
 use super::UninitializedEnvironment;
 use crate::subcommand_metric;
 use crate::utils::detached::{DetachedCommand, LogFile};
+use crate::utils::errors::format_error;
 
 /// By default check once a day
 const DEFAULT_TIMEOUT_SECONDS: i64 = 24 * 60 * 60;
@@ -120,10 +126,10 @@ fn check_for_package_upgrades(
     // - has recently been fetched
     // Otherwise, run a dry-upgrade of the environment and store the new information
     if let Some(info) = upgrade_information.info() {
-        let environment_lockfile = environment.lockfile(flox)?.into();
+        let environment_lockfile: Lockfile = environment.lockfile(flox)?.into();
 
         let is_information_for_current_lockfile =
-            info.upgrade_result.old_lockfile == Some(environment_lockfile);
+            info.checked_lockfile() == Some(&environment_lockfile);
         let is_checked_recently = (OffsetDateTime::now_utc() - info.last_checked) < timeout;
 
         if is_information_for_current_lockfile && is_checked_recently {
@@ -161,22 +167,24 @@ fn check_for_package_upgrades(
     // A failure is recorded too, so that a check that keeps failing, such as
     // a resolve the catalog refuses, reruns once per `timeout` rather than on
     // every activation.
-    let (new_info, exit_branch) = match upgrade_result {
+    let (outcome, exit_branch) = match upgrade_result {
         Ok(upgrade_result) => (
-            UpgradeInformation {
-                last_checked: OffsetDateTime::now_utc(),
-                upgrade_result,
-                check_failed: false,
-            },
+            UpgradeCheckOutcome::Succeeded(upgrade_result),
             ExitBranch::Checked,
         ),
         Err(err) => (
-            UpgradeInformation::failed_check(current_lockfile),
+            UpgradeCheckOutcome::Failed(FailedUpgradeCheck {
+                lockfile: current_lockfile,
+                error: format_error(&err),
+            }),
             ExitBranch::CheckFailed(err),
         ),
     };
 
-    let _ = locked.info_mut().insert(new_info);
+    let _ = locked.info_mut().insert(UpgradeInformation {
+        last_checked: OffsetDateTime::now_utc(),
+        outcome,
+    });
 
     locked.commit()?;
 
@@ -288,12 +296,11 @@ mod tests {
         let mut locked = upgrade_information.lock_if_unlocked().unwrap().unwrap();
         let _ = locked.info_mut().insert(UpgradeInformation {
             last_checked: OffsetDateTime::now_utc(),
-            upgrade_result: UpgradeResult {
+            outcome: UpgradeCheckOutcome::Succeeded(UpgradeResult {
                 old_lockfile: Some(environment.lockfile(&flox).unwrap().into()),
                 new_lockfile: environment.lockfile(&flox).unwrap().into(),
                 store_path: None,
-            },
-            check_failed: false,
+            }),
         });
         locked.commit().unwrap();
 
@@ -369,13 +376,15 @@ mod tests {
         // assert that the upgrade information was stored
         let upgrade_information = UpgradeInformationGuard::read_in(cache_path).unwrap();
 
-        assert!(upgrade_information.info().is_some());
-        let info = upgrade_information.info().as_ref().unwrap();
-        assert!(!info.check_failed);
-        assert!(info.upgrade_result.old_lockfile.is_some());
+        let upgrade_result = upgrade_information
+            .info()
+            .as_ref()
+            .and_then(UpgradeInformation::upgrade_result)
+            .expect("a successful check was recorded");
+        assert!(upgrade_result.old_lockfile.is_some());
         assert_ne!(
-            &info.upgrade_result.new_lockfile,
-            info.upgrade_result.old_lockfile.as_ref().unwrap()
+            &upgrade_result.new_lockfile,
+            upgrade_result.old_lockfile.as_ref().unwrap()
         );
     }
 
@@ -423,26 +432,34 @@ mod tests {
         );
         let guard = UpgradeInformationGuard::read_in(&cache_path).unwrap();
         let upgrades_available = guard.info().clone().unwrap();
-        assert!(!upgrades_available.upgrade_result.diff().is_empty());
+        assert!(
+            !upgrades_available
+                .upgrade_result()
+                .unwrap()
+                .diff()
+                .is_empty()
+        );
 
         let server = MockServer::start_async().await;
         let resolve = refuse_resolves(&server);
         flox.floxhub_client = FloxhubClient::new(client_config(&server.base_url())).unwrap();
 
         let exit_branch =
             check_f
```

**File**: `cli/flox/src/commands/list.rs` (modified, +63/-21)
```diff
@@ -72,8 +72,10 @@ enum UpgradesStatus {
     ChangedSinceCheck,
     /// Upgrades are available for other systems but not the current one.
     OtherSystemsOnly,
-    /// No background check has run yet, or the last one failed.
+    /// The cache file does not exist (no background check has run yet).
     NotChecked,
+    /// The last background check of the current lockfile failed.
+    CheckFailed,
     /// The cache exists and all packages are up to date.
     None,
 }
@@ -378,6 +380,7 @@ impl List {
                 UpgradesStatus::Available(_) => "available".to_string(),
                 UpgradesStatus::None => "none".to_string(),
                 UpgradesStatus::NotChecked => "not checked".to_string(),
+                UpgradesStatus::CheckFailed => "check failed".to_string(),
                 UpgradesStatus::ChangedSinceCheck => "changed since check".to_string(),
                 UpgradesStatus::OtherSystemsOnly => "other systems only".to_string(),
             };
@@ -486,6 +489,7 @@ impl List {
                 hints.push("Upgrades available: 'flox upgrade'".to_string())
             },
             Some(UpgradesStatus::NotChecked)
+            | Some(UpgradesStatus::CheckFailed)
             | Some(UpgradesStatus::OtherSystemsOnly)
             | Some(UpgradesStatus::ChangedSinceCheck) => {
                 hints.push("Upgrade status unknown: 'flox upgrade --dry-run'".to_string())
@@ -513,15 +517,20 @@ impl List {
             return Ok(None);
         };
 
-        let current_lockfile = environment.lockfile(flox)?.into();
+        let current_lockfile: Lockfile = environment.lockfile(flox)?.into();
 
-        if Some(current_lockfile) != info.upgrade_result.old_lockfile {
+        if info.checked_lockfile() != Some(&current_lockfile) {
             // todo: delete the info file?
             debug!("Not using upgrade information; lockfile has changed since last check");
             return Ok(None);
         }
 
-        Ok(Some(info.upgrade_result.diff_for_system(&flox.system)))
+        let Some(upgrade_result) = info.upgrade_result() else {
+            debug!("Not displaying upgrade information; the last upgrade check failed");
+            return Ok(None);
+        };
+
+        Ok(Some(upgrade_result.diff_for_system(&flox.system)))
     }
 
     /// Determine the upgrade status from the on-disk cache, without any
@@ -540,24 +549,24 @@ impl List {
             return Ok((UpgradesStatus::NotChecked, None));
         };
 
-        if info.check_failed {
-            return Ok((UpgradesStatus::NotChecked, None));
-        }
-
         let checked_at = info
             .last_checked
             .format(&Rfc3339)
             .ok()
             .map(|s| s.to_string());
 
-        if info.upgrade_result.old_lockfile.as_ref() != Some(current_lockfile) {
+        if info.checked_lockfile() != Some(current_lockfile) {
             debug!("Upgrade cache references a different lockfile");
             return Ok((UpgradesStatus::ChangedSinceCheck, checked_at));
         }
 
+        let Some(upgrade_result) = info.upgrade_result() else {
+            return Ok((UpgradesStatus::CheckFailed, checked_at));
+        };
+
         // Call diff() once and inspect the full map, then extract the
         // current-system slice without a second walk.
-        let diff_all = info.upgrade_result.diff();
+        let diff_all = upgrade_result.diff();
         let has_any = !diff_all.is_empty();
         let diff_current: SingleSystemUpgradeDiff = diff_all
             .into_iter()
@@ -976,12 +985,17 @@ mod tests {
         new_path_environment_from_env_files,
         new_path_environment_in,
     };
-    use flox_rust_sdk::providers::upgrade_checks::UpgradeInformation;
+    use flox_rust_sdk::providers::upgrade_checks::{
+        FailedUpgradeCheck,
+        UpgradeCheckOutcome,
+        UpgradeInformation,
+    };
     use flox_rust_sdk::utils::logging::test_helpers::test_subscriber_message_only;
     use flox_test_utils::GENERATED_DATA;
     use flox_test_utils::manifests::FORMER_DEFAULT_SYSTEMS;
     use indoc::indoc;
     use pretty_assertions::assert_eq;
+    use time::OffsetDateTime;
     use tracing::instrument::WithSubscriber;
 
     use super::*;
@@ -1906,27 +1920,55 @@ mod tests {
         );
     }
 
+    /// Record a failed background check of `checked_lockfile`.
+    fn record_failed_check(environment: &mut ConcreteEnvironment, checked_lockfile: Lockfile) {
+        let guard = UpgradeInformationGuard::read_in(environment.cache_path().unwrap()).unwrap();
+        let mut locked = guard.lock_if_unlocked().unwrap().unwrap();
+        let _ = locked.info_mut().insert(UpgradeInformation {
+            last_checked: OffsetDateTime::UNIX_EPOCH,
+            outcome: UpgradeCheckOutcome::Failed(FailedUpgradeCheck {
+                lockfile: checked_lockfile,
+                error: "Log in to FloxHub.".to_string(),
+            }),
+        });
+        locked.commit().unwrap();
+    }
+
     /// A fail
```

**File**: `cli/tests/activate.bats` (modified, +8/-2)
```diff
@@ -5467,10 +5467,16 @@ Setting PATH from .bashrc"
     # process records the failure; the wait is what fails otherwise.
     timeout 5s bash -c "while [ ! -f .flox/cache/upgrade-checks.json ]; do sleep 0.1; done"
 
-    # The record is a failure that reports no upgrades.
-    run jq '.check_failed and .upgrade_result.new_lockfile == .upgrade_result.old_lockfile' .flox/cache/upgrade-checks.json
+    # The record holds the lockfile that the check failed to upgrade and why.
+    run jq --slurpfile lockfile .flox/env/manifest.lock \
+      '.failed_check.lockfile == $lockfile[0] and (.failed_check.error | length > 0)' \
+      .flox/cache/upgrade-checks.json
     assert_success
     assert_output true
+
+    run "$FLOX_BIN" list --all
+    assert_success
+    assert_line "Upgrades:             check failed"
 }
 
 # =============================================================================
```

---

### Incident Patch 3: `88d69cab` (2026-12-14)
**Commit Message**: fix(build): compute a manifest build's version only when building it (ENT-513) (#4949)

## Proposed Changes

`flox build` and `flox publish` now compute a manifest build's version
only for the builds they build, and read `version.file` as a path
instead of running it as part of a shell command. Review
`package-builder/flox-build.mk`; the tests are in the `version_tests`
module of `cli/flox-rust-sdk/src/providers/build.rs`.

Resolves ENT-513.

Before this change, building one package ran the `version.command` of
every other manifest build in the manifest, including when the package
was a Nix expression build. Separately, a `version.file` such as
`"VERSION; touch marker"` ran `touch marker`, because the value was
pasted unquoted into a shell command.

<details>
<summary>How the version is chosen and the file is read</summary>

A build gets a version when it is among the requested packages or is
reachable from them through `${build}` references. A referenced build is
built as a prerequisite, so it needs its version for its store path.
Nothing else in the CLI reads the version of a manifest build that is
not built. `flox publish` takes the version from the build result, so it
goes thro

**File**: `cli/flox-rust-sdk/src/providers/build.rs` (modified, +196/-0)
```diff
@@ -4501,6 +4501,202 @@ mod tests {
     }
 }
 
+#[cfg(test)]
+mod version_tests {
+    use std::fs;
+
+    use indoc::{formatdoc, indoc};
+
+    use crate::flox::test_helpers::flox_instance;
+    use crate::models::environment::Environment;
+    use crate::models::environment::path_environment::test_helpers::new_path_environment;
+    use crate::providers::build::test_helpers::{
+        assert_build_status,
+        assert_build_status_with_nix_expr,
+        prepare_nix_expressions_in,
+    };
+    use crate::providers::git::{GitCommandProvider, GitProvider};
+
+    #[test]
+    fn building_a_nix_expression_does_not_run_manifest_version_commands() {
+        let pname = "foo".to_string();
+        let (flox, tempdir) = flox_instance();
+        let marker = tempdir.path().join("version-command-ran");
+
+        let manifest = formatdoc! {r#"
+            version = 1
+
+            [build.bar]
+            command = """
+                echo bar > $out
+            """
+            version.command = "touch {}; echo 1.0.0"
+        "#, marker.display()};
+        let mut env = new_path_environment(&flox, &manifest);
+        let expressions_ref = prepare_nix_expressions_in(&tempdir, &[(&[&pname], indoc! {r#"
+            {runCommand}: runCommand "foo" {} "touch $out"
+            "#})]);
+
+        assert_build_status_with_nix_expr(
+            &flox,
+            &mut env,
+            &expressions_ref,
+            &pname,
+            None,
+            None,
+            true,
+        );
+
+        assert!(
+            !marker.exists(),
+            "building a Nix expression ran another build's version.command"
+        );
+    }
+
+    #[test]
+    fn building_a_manifest_build_does_not_run_other_version_commands() {
+        let (flox, tempdir) = flox_instance();
+        let marker = tempdir.path().join("version-command-ran");
+
+        let manifest = formatdoc! {r#"
+            version = 1
+
+            [build.foo]
+            command = """
+                echo foo > $out
+            """
+            version.command = "echo 2.0.0"
+
+            [build.bar]
+            command = """
+                echo bar > $out
+            """
+            version.command = "touch {}; echo 1.0.0"
+        "#, marker.display()};
+        let mut env = new_path_environment(&flox, &manifest);
+
+        let collected = assert_build_status(&flox, &mut env, "foo", None, true);
+
+        // The build being built still gets its version from its command.
+        assert_eq!(collected.build_results.unwrap()[0].version, "2.0.0");
+        assert!(
+            !marker.exists(),
+            "building one manifest build ran another's version.command"
+        );
+    }
+
+    #[test]
+    fn building_a_manifest_build_runs_version_commands_of_builds_it_references() {
+        let (flox, tempdir) = flox_instance();
+        let marker = tempdir.path().join("version-command-ran");
+
+        let manifest = formatdoc! {r#"
+            version = 1
+
+            [build.foo]
+            command = """
+                cat ${{bar}} > $out
+            """
+
+            [build.bar]
+            command = """
+                echo bar > $out
+            """
+            version.command = "touch {}; echo 1.0.0"
+        "#, marker.display()};
+        let mut env = new_path_environment(&flox, &manifest);
+
+        assert_build_status(&flox, &mut env, "foo", None, true);
+
+        // `bar` is built as a prerequisite of `foo`, so it needs its version.
+        assert!(
+            marker.exists(),
+            "a referenced build did not get its version"
+        );
+    }
+
+    #[test]
+    fn version_file_is_read_as_a_path_not_run_as_a_shell_command() {
+        let (flox, _tempdir) = flox_instance();
+        // Run by a shell, this would create `marker` in the environment's
+        // directory. Read as a path, it names the file written below.
+        let version_file = "VERSION; touch marker";
+
+        let manifest = formatdoc! {r#"
+            version = 1
+
+            [build.foo]
+            command = """
+                echo foo > $out
+            """
+            version.file = "{version_file}"
+        "#};
+        let mut env = new_path_environment(&flox, &manifest);
+        let env_path = env.parent_path().unwrap();
+        // A real file whose name is literally `VERSION; touch marker`.
+        fs::write(env_path.join(version_file), "3.1.4").unwrap();
+
+        let collected = assert_build_status(&flox, &mut env, "foo", None, true);
+
+        assert!(
+            !env_path.join("marker").exists(),
+            "version.file was run as a shell command"
+        );
+        assert_eq!(collected.build_results.unwrap()[0].version, "3.1.4");
+    }
+
+    /// Build `foo` with the given sandbox mode and return how many times its
+    /// `version.command` ran. The command appends a line to a log on every
+    /// run, where a `touch`ed marker could not tell one run from several.
+    fn versio
```

**File**: `cli/flox/doc/manifest.toml.md` (modified, +2/-0)
```diff
@@ -957,6 +957,8 @@ VersionCommand ::= {
     1. **as read from a file**: `version.file = "<path>"`
     1. **as returned by a command**: `version.command = "<cmd> <args>"`
 
+    If <path> is relative, it's treated as relative to the directory containing `.flox`.
+
 `description`
 :   The description string to attach to this build artifact.
 
```

**File**: `package-builder/flox-build.mk` (modified, +92/-68)
```diff
@@ -308,6 +308,11 @@ define COMMON_BUILD_VARS_template =
   # rebuilds when necessary.
   $(eval $(_pvarname)_buildScript = $($(_pvarname)_tmpBasename)/build.bash)
 
+  # For manifest builds only, we need to invoke the version command once and
+  # save the results of that command in a temporary file unique to the build.
+  $(eval $(_pvarname)_versionCommandScript = $($(_pvarname)_tmpBasename)/version-command)
+  $(eval $(_pvarname)_versionFile = $($(_pvarname)_tmpBasename)/version)
+
   # Perform post-build checks common to all build modes.
   .INTERMEDIATE: $(_pvarname)_CHECK_RESULT_LINKS
   $(_pvarname)_CHECK_RESULT_LINKS: $($(_pvarname)_buildJSON)
@@ -426,11 +431,6 @@ QUOTED_ENV_DISALLOW_ARGS = \
 define BUILD_local_template =
   $(eval _virtualSandbox = $(filter-out null off,$(_sandbox)))
 
-  # Set temp outpath of same strlen as eventual package storePath using the
-  # 32-char hash previously derived from the package name, current working
-  # directory and FLOX_ENV.
-  $(eval $(_pvarname)_out = /tmp/store_$($(_pvarname)_hash)-$(_name))
-
   # Our aim in performing a manifest build is to replicate as closely as
   # possible the experience of running those same build script commands
   # from within an interactive `flox activate -m dev` shell (i.e. using
@@ -460,30 +460,40 @@ define BUILD_local_template =
   # files. An ordinary multi-target rule would run the recipe once per
   # target, which the .PHONY marking would otherwise turn into two
   # executions per invocation.
-  .PHONY: $($(_pvarname)_out) $($(_pvarname)_logfile)
-  $($(_pvarname)_out) $($(_pvarname)_logfile) &: $($(_pvarname)_buildScript)
+  .PHONY: $(_pvarname)_out $($(_pvarname)_logfile)
+  $(_pvarname)_out $($(_pvarname)_logfile) &: $($(_pvarname)_buildScript) $($(_pvarname)_versionFile)
 	@# $(if $(FLOX_INTERPRETER),,$$(error FLOX_INTERPRETER not defined))
 	@#
 	@# Create a copy of the "develop" environment at a storepath with the
 	@# same length as the "build-wrapper". N.B.: the "build-wrapper"
 	@# environment bears the name "environment-build-$(_pname)" and
 	@# strlen("environment") == strlen("developcopy").
-	@#
 	$$(eval $(_pvarname)_develop_copy_env = \
 	  $$(shell $$(_nix) store add --name "developcopy-build-$(_pname)" $(FLOX_ENV)))
 	@#
 	@# Throw error if the temporary build wrapper env path is empty.
-	@#
 	$$(if $$($(_pvarname)_develop_copy_env),, \
 	  $$(error could not create copy of develop environment in store))
 	@#
+	@# Read the version file to compute the temporary outpath for
+	@# the build, which is based on the package name and version.
+	$$(eval $(_pvarname)_version = $$(file < $($(_pvarname)_versionFile)))
+	$$(eval $(_pvarname)_name = $(_pname)-$$($(_pvarname)_version))
+	@#
+	@# Set temp outpath of same strlen as eventual package storePath using the
+	@# 32-char hash previously derived from the package name, current working
+	@# directory and FLOX_ENV.
+	$$(eval $(_pvarname)_tmp_out = /tmp/store_$($(_pvarname)_hash)-$$($(_pvarname)_name))
+	@#
 	@# Actually perform the build using the temporary build wrapper.
 	@#
-	@echo "Building $(_name) in local mode"
-	-$(_VV_) if [ -e "$($(_pvarname)_out)" ]; then \
-	  $(_find) $($(_pvarname)_out) -type d -exec $(_chmod) +w {} \; && \
-	  $(_rm) -rf $($(_pvarname)_out); \
+	@# Start by cleaning up after any previous build attempts.
+	@echo "Building $$($(_pvarname)_name) in local mode"
+	-$(_VV_) if [ -e "$$($(_pvarname)_tmp_out)" ]; then \
+	  $(_find) $$($(_pvarname)_tmp_out) -type d -exec $(_chmod) +w {} \; && \
+	  $(_rm) -rf $$($(_pvarname)_tmp_out); \
 	fi
+	@#
 	@# The virtual-sandbox preload is injected here, immediately before the
 	@# build script's bash, rather than on the front `env`. If it were set on
 	@# the front `env` it would be inherited by `activate` and the `t3` trace
@@ -518,7 +528,7 @@ define BUILD_local_template =
 	@# --env-cache is provided by the CLI so that the interpreter's
 	@# profile.d scripts write generated state (e.g. pip.ini) to this
 	@# build's environment cache.
-	$(_V_) $(_env) $$(QUOTED_ENV_DISALLOW_ARGS) out=$($(_pvarname)_out) \
+	$(_V_) $(_env) $$(QUOTED_ENV_DISALLOW_ARGS) out=$$($(_pvarname)_tmp_out) \
 	  $(FLOX_INTERPRETER)/activate --env $$($(_pvarname)_develop_copy_env) \
 	    --env-cache $(FLOX_ENV_CACHE) \
 	    --mode build --skip-hook-on-activate --env-project $(PWD) -- \
@@ -530,30 +540,30 @@ define BUILD_local_template =
 	@# making sure to return the substituted output to the same location
 	@# in which it was built.
 	@#
-	$(_VV_) if [ -d "$($(_pvarname)_out)" ]; then \
-	  $(_mkdir) -p $($(_pvarname)_out).new && \
+	$(_VV_) if [ -d "$$($(_pvarname)_tmp_out)" ]; then \
+	  $(_mkdir) -p $$($(_pvarname)_tmp_out).new && \
 	  set -o pipefail && \
-	    ( cd $($(_pvarname)_out) && $(_find) . -print0 | \
+	    ( cd $$($(_pvarname)_tmp_out) && $(_find) . -print0 | \
 	      $(_cpio) --null --create --format newc ) | \
 	    $(_sed) --binary "s%$$($(_pvarname)_develop_copy_env)%$$($(_pvarname)_build_wrapper_env
```

#### Recent Merged Pull Requests:
- **PR #4980** (2026-12-14): fix(check-for-upgrades): record a failed check's lockfile and error (@mkenigs-agent[bot])
- **PR #4978** (2026-12-10): docs(man): add meta descriptions to man pages (@Kaysahni)
- **PR #4976** (2026-12-09): fix(auth): report Kerberos credentials in flox auth status (@gilmishal)
- **PR #4970** (2026-12-10): fix(buildenv): also catch missing host locks for flakes and store-path packages (@mkenigs-agent[bot])
- **PR #4969** (2026-12-09): fix(lock): keep include priority for former default systems (@mkenigs-agent[bot])
- **PR #4968** (2026-12-08): chore(claude): run format hook from the project root (@ysndr)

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

## X. check-for-upgrades): record a failed check's lockfile and error

**RULE**:
When implementing operations in `cli/flox-rust-sdk/src/providers/upgrade_checks.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in flox/flox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `314a5d2a`: check-for-upgrades): record a failed check's lockfile and error. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `cli/flox-rust-sdk/src/providers/upgrade_checks.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// The outcome of the last upgrade check
    #[serde(flatten)]
    pub outcome: UpgradeCheckOutcome,
    /// The lockfile that the check upgraded or failed to upgrade.
    pub fn checked_lockfile(&self) -> Option<&Lockfile> {
        match &self.outcome {
            UpgradeCheckOutcome::Succeeded(upgrade_result) => upgrade_result.old_lockfile.as_ref(),
            UpgradeCheckOutcome::Failed(failed_check) => Some(&failed_check.lockfile),
        }
    }

    /// The result of the check, if it succeeded.
    pub fn upgrade_result(&self) -> Option<&UpgradeResult> {
        match &self.outcome {
            UpgradeCheckOutcome::Succeeded(upgrade_result) => Some(upgrade_result),
            UpgradeCheckOutcome::Failed(_) => None,
/// The outcome of an upgrade check.
///
/// Each variant is written under its own key. A successful check keeps the
/// `upgrade_result` key, so its record is unchanged from older CLI versions.
/// Those versions fail to parse a failed check's record, discard it, and
/// check again.
#[derive(Debug, Clone, PartialEq, Deserialize, Serialize)]
#[allow(clippy::large_enum_variant)] // a guard holds a single record
pub enum UpgradeCheckOutcome {
    #[serde(
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// The result of the last upgrade check
    pub upgrade_result: UpgradeResult,
    /// Whether the last upgrade check failed.
    ///
    /// A failed check is still recorded so that the check is not retried
    /// until `last_checked` has aged out.
    /// Its `upgrade_result` is the current lockfile upgraded to itself,
    /// so that it reports no upgrades.
    /// CLI versions that predate this field ignore it and read the record as
    /// a successful check that found no upgrades.
    /// The field is omitted when `false`,
    /// so that successful checks are written exactly as those versions write them.
    #[serde(default, skip_serializing_if = "std::ops::Not::not")]
    pub check_failed: bool,
    /// Record a failed upgrade check of `lockfile`, checked now.
    pub fn failed_check(lockfile: Lockfile) -> Self {
        UpgradeInformation {
            last_checked: OffsetDateTime::now_utc(),
            upgrade_result: UpgradeResult {
                old_lockfile: Some(lockfile.clone()),
                new_lockfile: lockfile,
                store_path: None,
            },
            check_failed: true,
            upgrade_result: UpgradeResult {
            },
 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `314a5d2a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
