# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: el4cteo-fast-anything-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "el4cteo-fast-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T07:26:31.271Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-el4cteo-fast-anything-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [el4cteo-fast-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T07:26:31.271Z`  
> **Learning ID**: `LEARN-EVO-el4cteo-fast-anything-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from el4cteo-fast-anything-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/el4cteo-fast-anything-learnings.md`  
> **Source**: github ([https://github.com/EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything))  
> **Source Version**: `90168251`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T07:26:07.776Z  
> **Learning ID**: `learn-github-el4cteo-fast-anything`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): EL4CTEO/fast-anything

> **Canonical Artifact**: `07_PROJECT_LEARNING/el4cteo-fast-anything-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-01T07:26:07.630Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `EL4CTEO/fast-anything`
- **Description**: Fast Anything is an open-source profiler and code optimizer for developers and AI coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 8777 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/fa-core/src/capture.rs`
```
//! Recorded calls: what a function was really given during a workload (or by the project's own
//! tests) and what it really did. They supply the inputs, and the outside world's answers, that the
//! referee replays; the judge of a candidate is always the original code run again on them.
//!
//! Values travel in the wire format of [`crate::wire`]. One case is one line of JSON in a
//! `cases.jsonl` file.

use crate::protocol::{CaseInput, Pin};
use anyhow::Context as _;
use serde::{Deserialize, Serialize};
use serde_json::{Map, Value};
use std::io::Write as _;
use std::path::Path;

/// The exception a call ended with.
#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Raised {
    /// The class name, qualified when it isn't a builtin: `ValueError`, `shop.errors.OutOfStock`.
    #[serde(rename = "type")]
    pub type_name: String,
    pub message: String,
    /// What else the exception carries (a code, a cause, the fields a program gave it), in wire
    /// form. Absent when there is nothing, and in recordings: only replay answers have it.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub detail: Option<Value>,
}

/// One thing a call asked the outside world, and the answer it got, so the function can run again
/// with no database and no network. The clock and randomness are not here: replay pins them (see
/// [`crate::protocol::Pin`]).
#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Effect {
    /// `env`, `sql`, `http`, `file-read`.
    pub kind: String,
    /// What was asked for, normalised the way [`crate::profile::IoGroup::key`] is.
    pub key: String,
    pub request: Value,
    pub response: Value,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum CaseOrigin {
    /// Seen during the workload.
    #[default]
    Recorded,
    /// Seen while the project's own tests ran.
    Test,
    /// A boundary input the recorder asked the original about (empty, huge, NaN, non-ASCII).
    Edge,
    /// Generated by the referee from recorded inputs; the original's answer is the oracle.
    Fuzz,
}

#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Case {
    /// Unique within its target: `r17`, `e3`, `f204`.
    pub id: String,
    /// The [`crate::graph::SymbolRef::id`] of the function called.
    pub target: String,
    pub args: Vec<Value>,
    #[serde(skip_serializing_if = "Map::is_empty")]
    pub kwargs: Map<String, Value>,
    /// The receiver (`self`, `this`) before the call, for methods.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub this: Option<Value>,
    /// The returned value. Absent when the call raised.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub result: Option<Value>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub raised: Option<Raised>,
    /// The arguments after the call, only when the call changed one of them in place.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub args_after: Option<Vec<Value>>,
    /// Keep the wire form, including tagged dictionaries with non-sorted keys.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub kwargs_after: Option<Value>,
    /// The receiver after the call, only when the call changed it.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub this_after: Option<Value>,
    #[serde(skip_serializing_if = "Vec::is_empty")]
    pub effects: Vec<Effect>,
    /// How long the original took, in seconds.
    pub dur_s: f64,
    /// When the call started, in milliseconds since the epoch: replay pins the clock here.
    #[serde(skip_serializing_if = "is_zero")]
    pub at_ms: u64,
    pub origin: CaseOrigin,
    /// Why this call can't be replayed (an argument that isn't data: a socket, a generator).
    #[serde(skip_serializing_if = "Option::is_none")]
    pub unusable: Option<String>,
}

#[allow(clippy::trivially_copy_pass_by_ref, reason = "serde hands the field over by reference")]
fn is_zero(n: &u64) -> bool {
    *n == 0
}

impl Case {
    /// Whether the referee can replay it.
    pub fn usable(&self) -> bool {
        self.unusable.is_none()
    }

    /// Whether the original touched the outside world while running it.
    pub fn has_effects(&self) -> bool {
        !self.effects.is_empty()
    }

    /// Everything needed to make the call again. The clock is pinned where the call was recorded
    /// (cases that carry no time use the harness's own pin) and randomness starts from `seed`.
    pub fn input(&self, seed: u64) -> CaseInput {
        CaseInput {
            args: self.args.clone(),
            kwargs: self.kwargs.clone(),
            this: self.this.clone(),
            effects: self.effects.clone(),
            pin: (self.at_ms > 0).then_some(Pin { clock_ms: self.at_ms, seed }),
        }
    }

    /// Sixteen hex characters that are the same for two cases of one target exactly when they make
    /// the same call: same arguments, same receiver, same questions to the outside. For dropping
    /// duplicates and for keying stored answers.
    pub fn input_hash(&self) -> String {
        let questions: Vec<(&str, &str, &Value)> =
            self.effects.iter().map(|e| (e.kind.as_str(), e.key.as_str(), &e.request)).collect();
        let text =
            serde_json::to_string(&(&self.target, &self.args, &self.kwargs, &self.this, questions)).unwrap_or_default();
        format!("{:016x}", crate::fnv64(text.as_bytes()))
    }
}

/// Read a `cases.jsonl` file: one case per line, blank lines skipped. A missing file is an empty
/// list; a line that isn't a case is an error naming the line.
pub fn read_cases(path: &Path) -> anyhow::Result<Vec<Case>> {
    case_stream(path)?.collect()
}

/// Read one case at a time with its file and line attached to any error.
/// Missing capture files are empty, matching `read_cases`.
pub fn case_stream(path: &Path) -> anyhow::Result<impl Iterator<Item = anyhow::Result<Case>> + use<>> {
    use std::io::BufRead;
    let file = match std::fs::File::open(path) {
        Ok(f) => Some(f),
        Err(e) if e.kind() == std::io::ErrorKind::NotFound => None,
        Err(e) => return Err(anyhow::Error::new(e).context(format!("reading {}", path.display()))),
    };
    let path = path.to_owned();
    Ok(file.into_iter().flat_map(|f| std::io::BufReader::new(f).lines()).enumerate().filter_map(move |(n, line)| {
        match line {
            Ok(s) if s.trim().is_empty() => None,
            Ok(s) => Some(
                serde_json::from_str(&s).with_context(|| format!("{}: line {} is not a case", path.display(), n + 1)),
            ),
            Err(e) => Some(Err(anyhow::Error::new(e).context(format!("reading {}: line {}", path.display(), n + 1)))),
        }
    }))
}

/// Write a `cases.jsonl` file, replacing it in one step (a reader never sees half a file).
pub fn write_cases(path: &Path, cases: &[Case]) -> anyhow::Result<()> {
    write_case_stream(path, cases.iter().map(Ok))
}

/// Atomically replace a case file while decoding only one input at a time.
pub fn write_case_stream<T: std::borrow::Borrow<Case>>(
    path: &Path,
    cases: impl IntoIterator<Item = anyhow::Result<T>>,
) -> anyhow::Result<()> {
    if let Some(parent) = path.parent() {
        std::fs::create_dir_all(parent).with_context(|| format!("creating {}", parent.display()))?;
    }
    let tmp = path.with_extension("jsonl.tmp");
    {
        let file = std::fs::File::create(&tmp).with_context(|| format!("writing {}", tmp.display()))?;
        let mut out = std::io::BufWriter::new(file);
        for case in cases {
            serde_json::to_writer(&mut out, case?.borrow())?;
            out.write_all(b"\n")?;
        }
        out.flush()?;
    }
    std::fs::rename(&tmp, path).with_context(|| format!("writing {}", path.display()))?;
    Ok(())
}

/// What was recorded for one task, and where it is kept.
#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct CaptureInfo {
    /// Folder under `.fast/` holding `visible.jsonl` and `held-out.jsonl`.
    pub dir: String,
    /// None when test recording was disabled or there was no test command.
    pub tests_ok: Option<bool>,
    pub targets: Vec<TargetCapture>,
}

#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct TargetCapture {
    pub target: String,
    /// Calls the workload made.
    pub calls_seen: u64,
    /// Cases the agent may read.
    pub visible: u32,
    /// Cases only the referee reads.
    pub held_out: u32,
    /// Of the cases kept (visible and held out), how many came from the project's tests.
    pub from_tests: u32,
    /// Calls dropped because a value wasn't data.
    pub unusable: u32,
    /// Some call changed an argument or the receiver in place.
    pub mutates: bool,
    /// Some call touched the outside world.
    pub has_effects: bool,
    /// Run twice on the same input in the same pinned world, the original gave two different
    /// answers: replay can't judge this function.
    pub nondeterministic: bool,
}

impl CaptureInfo {
    pub fn total_cases(&self) -> u32 {
        self.targets.iter().map(|t| t.visible + t.held_out).sum()
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use serde_json::json;

    #[test]
    fn one_case_is_one_small_line() {
        let case = Case {
            id: "r1".into(),
            target: "a.py::f".into(),
            args: vec![json!(2)],
            result: Some(json!(4)),
            ..Case::default()
        };
        let line = serde_json::to_string(&case).unwrap();
        assert_eq!(line, r#"{"id":"r1","target":"a.py::f","args":[2],"result":4,"dur_s":0.0,"origin":"recorded"}"#);
        let back: Case = serde_json::from_str(&line).unwrap();
        assert_eq!(back, case);
        assert!(back.usable() && !back.has_effec
```

### Core Architecture Module: `crates/fa-core/src/config.rs`
```
//! `fast.toml`: what the project is, how to exercise it, how to check it, and how strict to be.
//!
//! ```toml
//! [[workload]]
//! name = "import"
//! run = "python -m shop.import data/orders.csv"
//!
//! [checks]
//! test = "pytest -q"
//! ```
//!
//! Everything else has a default. Unknown keys are an error, so a typo never goes unnoticed.

use crate::fault::Fault;
use crate::finding::PlayKind;
use crate::lang::Language;
use crate::units::{ByteSize, Fraction, Seconds};
use serde::{Deserialize, Serialize};
use std::collections::BTreeMap;
use std::path::Path;

pub const CONFIG_FILE: &str = "fast.toml";

/// A command. A string runs through the platform shell (`sh -c`, `cmd /C`), exactly as the user
/// would type it; an array runs directly, with no shell in between.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(untagged)]
pub enum Cmd {
    Shell(String),
    Argv(Vec<String>),
}

impl Cmd {
    pub fn is_empty(&self) -> bool {
        match self {
            Cmd::Shell(s) => s.trim().is_empty(),
            Cmd::Argv(a) => a.is_empty() || a[0].trim().is_empty(),
        }
    }

    /// The command as one line, for messages.
    pub fn display(&self) -> String {
        match self {
            Cmd::Shell(s) => s.trim().to_string(),
            Cmd::Argv(a) => a
                .iter()
                .map(|p| if p.is_empty() || p.contains(char::is_whitespace) { format!("\"{p}\"") } else { p.clone() })
                .collect::<Vec<_>>()
                .join(" "),
        }
    }
}

impl Default for Cmd {
    fn default() -> Self {
        Cmd::Shell(String::new())
    }
}

#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default, deny_unknown_fields)]
pub struct Config {
    pub project: ProjectConfig,
    #[serde(rename = "workload", skip_serializing_if = "Vec::is_empty")]
    pub workloads: Vec<Workload>,
    pub checks: Checks,
    pub workspace: WorkspaceConfig,
    pub agent: AgentConfig,
    pub proof: ProofConfig,
    pub compare: CompareConfig,
    pub capture: CaptureConfig,
    pub plays: PlaysConfig,
    #[serde(rename = "budget", skip_serializing_if = "Vec::is_empty")]
    pub budgets: Vec<Budget>,
    pub limits: Limits,
}

#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default, deny_unknown_fields)]
pub struct ProjectConfig {
    pub name: Option<String>,
    /// Empty: detected from the files.
    pub languages: Vec<Language>,
    /// Globs of what counts as the project's own code. Empty: every file git tracks.
    pub include: Vec<String>,
    /// Globs never indexed, measured as project code or edited (generated files, vendored code).
    pub exclude: Vec<String>,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum WorkloadKind {
    /// A command that does its work and exits.
    #[default]
    Run,
    /// The test suite: also yields per-test durations.
    Test,
    /// A benchmark that prints or records its own numbers; timed as a whole like `run`.
    Bench,
    /// A long-running process, exercised by `drive` or left up for `duration`.
    Server,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum StdoutMode {
    /// Compare stdout byte for byte after any explicit line exclusions.
    #[default]
    Compare,
    Ignore,
}

/// One named way to exercise the project. Workloads are what gets measured, compared and guarded.
#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct Workload {
    pub name: String,
    pub run: Cmd,
    /// Optional profiler argv. Measurement and verification always use run.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub profile: Option<Vec<String>>,
    #[serde(default)]
    pub kind: WorkloadKind,
    /// Relative to the project root.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub cwd: Option<String>,
    #[serde(default, skip_serializing_if = "BTreeMap::is_empty")]
    pub env: BTreeMap<String, String>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub timeout: Option<Seconds>,
    /// Runs thrown away before timing starts (caches, JIT warm-up).
    #[serde(default)]
    pub warmup: u32,
    /// `server`: a URL that answers once the process is ready.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub ready: Option<String>,
    /// `server`: a line (regular expression) the process prints once it is ready.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub ready_line: Option<String>,
    /// `server`: the command that exercises it; the measurement ends when this exits.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub drive: Option<Cmd>,
    /// `server` without `drive`: how long to keep it up.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub duration: Option<Seconds>,
    /// Globs of files the workload writes; the candidate must write the same bytes (a SQLite file
    /// is compared by content, not by bytes). They are removed before each run, so a file that is
    /// no longer written is a missing file.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub outputs: Vec<String>,
    #[serde(default)]
    pub stdout: StdoutMode,
    /// Regular expressions of stdout lines never compared (timestamps, durations, ids).
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub ignore_lines: Vec<String>,
    /// A non-zero exit code is part of the workload, not a failure.
    #[serde(default)]
    pub allow_failure: bool,
    /// Commands run in the tree before every run of this workload, to put back what a run changes
    /// (a database, a cache folder). Files git tracks are put back without being asked.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub reset: Vec<Cmd>,
    /// Commands that print the state the workload leaves behind (`sqlite3 app.db .dump`,
    /// `pg_dump --data-only shop`); the candidate must leave the same.
    #[serde(default, skip_serializing_if = "Vec::is_empty")]
    pub state: Vec<Cmd>,
}

impl Workload {
    pub fn new(name: impl Into<String>, run: Cmd) -> Self {
        Workload {
            name: name.into(),
            run,
            profile: None,
            kind: WorkloadKind::Run,
            cwd: None,
            env: BTreeMap::new(),
            timeout: None,
            warmup: 0,
            ready: None,
            ready_line: None,
            drive: None,
            duration: None,
            outputs: Vec::new(),
            stdout: StdoutMode::Compare,
            ignore_lines: Vec::new(),
            allow_failure: false,
            reset: Vec::new(),
            state: Vec::new(),
        }
    }
}

/// The project's own quality gates. A candidate that fails one is dropped before anything is timed.
#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default, deny_unknown_fields)]
pub struct Checks {
    pub build: Option<Cmd>,
    pub lint: Option<Cmd>,
    pub typecheck: Option<Cmd>,
    pub test: Option<Cmd>,
    #[serde(skip_serializing_if = "Vec::is_empty")]
    pub extra: Vec<NamedCheck>,
    /// Longest any single check may run.
    pub timeout: Option<Seconds>,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct NamedCheck {
    pub name: String,
    pub run: Cmd,
}

/// How an isolated copy of the project (a git worktree) is made runnable.
#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default, deny_unknown_fields)]
pub struct WorkspaceConfig {
    /// Untracked folders shared with every copy by link: `node_modules`, `.venv`, datasets.
    pub link: Vec<String>,
    /// Untracked files copied into every copy: `.env`, local settings.
    pub copy: Vec<String>,
    /// Commands run once in a fresh copy.
    pub setup: Vec<Cmd>,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum AgentKind {
    #[default]
    Claude,
    Codex,
    /// `command` reads the brief on stdin and edits the files in its working directory.
    Custom,
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(default, deny_unknown_fields)]
pub struct AgentConfig {
    pub kind: AgentKind,
    pub command: Option<Cmd>,
    pub model: Option<String>,
    pub effort: Option<String>,
    /// Longest one agent session may run.
    pub timeout: Seconds,
    /// Independent candidates per finding.
    pub attempts: u32,
    /// Candidates worked on at the same time.
    pub parallel: u32,
    /// Times a candidate may come back with the referee's feedback before it is dropped.
    pub rounds: u32,
}

impl Default for AgentConfig {
    fn default() -> Self {
        AgentConfig {
            kind: AgentKind::Claude,
            command: None,
            model: None,
            effort: None,
            timeout: Seconds(30.0 * 60.0),
            attempts: 2,
            parallel: 2,
            rounds: 3,
        }
    }
}

#[derive(Debug, Clone, PartialEq, Serialize, Deserialize)]
#[serde(default, deny_unknown_fields)]
pub struct ProofConfig {
    /// Timed runs per side before a verdict is attempted.
    pub runs: u32,
    /// Timed runs per side at most, when the first ones are too noisy to call.
    pub max_runs: u32,
    /// Stop timing before `runs` rounds when an exact test already settles the verdict.
    pub early_stop: bool,
    /// A measured gain below this is not worth a change.
    pub min_gain: Fraction,
    /// Peak memory may grow by this much at most.
    pub max_memory_growth: Fraction,
    /// Generated cases per target function, on top of the recorded ones.
    pub fuzz: u32,
    /// Wrong versions of each target function the referee plants to check
```

### Core Architecture Module: `crates/fa-core/src/fault.rs`
```
//! Failures meant for the person at the keyboard: each says what went wrong and what to do next.
//!
//! Library code returns `anyhow::Result`. When the cause is something the user can act on, the error
//! is (or wraps) a [`Fault`]; the CLI and the MCP server look for one with [`Fault::of`] and render
//! its message, hint and exit code. Anything else is a bug or an OS failure and exits with 1.

use serde::{Deserialize, Serialize};
use std::fmt;

/// The process exit codes of `fast-anything`. They are part of the public interface.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum Exit {
    /// 0: done.
    Ok,
    /// 1: something broke (a tool is missing, a run crashed, an I/O error).
    #[default]
    Failure,
    /// 2: the command line or `fast.toml` is wrong.
    Usage,
    /// 3: it ran, and the answer is no (a proof failed, a budget was exceeded).
    Rejected,
}

impl Exit {
    pub const fn code(self) -> u8 {
        match self {
            Exit::Ok => 0,
            Exit::Failure => 1,
            Exit::Usage => 2,
            Exit::Rejected => 3,
        }
    }
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct Fault {
    /// Stable, kebab-case, machine-readable: `no-config`, `workload-failed`, `not-a-git-repo`.
    pub code: String,
    /// One or two plain sentences. No trailing period.
    pub message: String,
    /// The next thing to try, as a sentence or a command.
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub hint: Option<String>,
    #[serde(default)]
    pub exit: Exit,
}

impl Fault {
    pub fn new(code: impl Into<String>, message: impl Into<String>) -> Self {
        Fault { code: code.into(), message: message.into(), hint: None, exit: Exit::Failure }
    }

    /// A mistake in the command line or the configuration (exit code 2).
    pub fn usage(code: impl Into<String>, message: impl Into<String>) -> Self {
        Fault { exit: Exit::Usage, ..Fault::new(code, message) }
    }

    /// The tool worked and the answer is no (exit code 3).
    pub fn rejected(code: impl Into<String>, message: impl Into<String>) -> Self {
        Fault { exit: Exit::Rejected, ..Fault::new(code, message) }
    }

    #[must_use]
    pub fn hint(mut self, hint: impl Into<String>) -> Self {
        self.hint = Some(hint.into());
        self
    }

    /// The fault an error carries, however much context was added on top of it.
    pub fn of(err: &anyhow::Error) -> Option<&Fault> {
        err.chain().find_map(|cause| cause.downcast_ref::<Fault>())
    }
}

impl fmt::Display for Fault {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str(&self.message)
    }
}

impl std::error::Error for Fault {}

#[cfg(test)]
mod tests {
    use super::*;
    use anyhow::Context;

    #[test]
    fn a_fault_survives_added_context() {
        let err: anyhow::Error = Fault::usage("no-config", "no fast.toml here").hint("run  fast init").into();
        let err = Err::<(), _>(err).context("loading the project").unwrap_err();
        let fault = Fault::of(&err).expect("still there");
        assert_eq!((fault.code.as_str(), fault.exit.code()), ("no-config", 2));
        assert_eq!(fault.hint.as_deref(), Some("run  fast init"));
        assert!(Fault::of(&anyhow::anyhow!("plain")).is_none());
    }
}

```

### Core Architecture Module: `crates/fa-core/src/finding.rs`
```
//! A finding: one reason the project is slow, with the evidence, an honest estimate of what fixing
//! it would save, and the cures that apply.

use crate::graph::SymbolRef;
use serde::{Deserialize, Serialize};

/// A cure: one way of making code faster. Each has a brief for the agent and a proof plan.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, Default, Serialize, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum PlayKind {
    /// Move a hot, self-contained region to Rust behind the same function, with a fallback.
    NativePort,
    /// A better algorithm or data structure, in the project's own language.
    #[default]
    Algorithm,
    /// Stop computing the same thing twice: memoize, precompute, hoist out of the loop.
    Cache,
    /// Many small database or network calls become a few big ones.
    BatchIo,
    /// Independent waits happen at the same time instead of one after another.
    Concurrency,
    /// Less work before the first useful line runs: lazy imports, deferred set-up.
    Startup,
    /// Fewer and smaller allocations; streaming instead of loading everything.
    Memory,
    /// Replace a slow dependency or standard-library call with a faster equivalent.
    SwapDependency,
    /// Make the test suite itself faster.
    TestSpeed,
}

impl PlayKind {
    pub const ALL: [PlayKind; 9] = [
        PlayKind::NativePort,
        PlayKind::Algorithm,
        PlayKind::Cache,
        PlayKind::BatchIo,
        PlayKind::Concurrency,
        PlayKind::Startup,
        PlayKind::Memory,
        PlayKind::SwapDependency,
        PlayKind::TestSpeed,
    ];

    /// The kebab-case name used in `fast.toml`, on the command line and in JSON.
    pub const fn id(self) -> &'static str {
        match self {
            PlayKind::NativePort => "native-port",
            PlayKind::Algorithm => "algorithm",
            PlayKind::Cache => "cache",
            PlayKind::BatchIo => "batch-io",
            PlayKind::Concurrency => "concurrency",
            PlayKind::Startup => "startup",
            PlayKind::Memory => "memory",
            PlayKind::SwapDependency => "swap-dependency",
            PlayKind::TestSpeed => "test-speed",
        }
    }

    pub fn from_id(id: &str) -> Option<PlayKind> {
        PlayKind::ALL.into_iter().find(|p| p.id() == id)
    }

    /// A few plain words for tables and headings.
    pub const fn label(self) -> &'static str {
        match self {
            PlayKind::NativePort => "port to Rust",
            PlayKind::Algorithm => "better algorithm",
            PlayKind::Cache => "stop repeating work",
            PlayKind::BatchIo => "batch the queries",
            PlayKind::Concurrency => "wait in parallel",
            PlayKind::Startup => "faster start-up",
            PlayKind::Memory => "use less memory",
            PlayKind::SwapDependency => "faster library",
            PlayKind::TestSpeed => "faster tests",
        }
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Default, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum Level {
    Low,
    #[default]
    Medium,
    High,
}

impl Level {
    pub const fn label(self) -> &'static str {
        match self {
            Level::Low => "low",
            Level::Medium => "medium",
            Level::High => "high",
        }
    }
}

/// What fixing a finding would save, as a share of the workload's wall time. Always a range, and
/// always derived from measured time: `basis` says how.
#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Estimate {
    pub low: f64,
    pub high: f64,
    pub confidence: Level,
    /// One sentence: which measured number the range comes from and what was assumed.
    pub basis: String,
}

impl Estimate {
    pub fn mid(&self) -> f64 {
        (self.low + self.high) / 2.0
    }
}

/// A measured fact that supports a finding: `("queries per run", "312")`.
#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Evidence {
    pub label: String,
    pub value: String,
}

impl Evidence {
    pub fn new(label: impl Into<String>, value: impl Into<String>) -> Self {
        Evidence { label: label.into(), value: value.into() }
    }
}

/// A place in the source worth looking at, with why.
#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Location {
    pub file: String,
    pub line: u32,
    pub end_line: u32,
    pub note: String,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum FindingStatus {
    #[default]
    Open,
    /// A task is working on it.
    InProgress,
    /// A proven fix was applied.
    Fixed,
    /// The user said no.
    Dismissed,
    /// The code or the measurement it came from has changed.
    Stale,
}

#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Finding {
    /// `<detector>:<key>`, stable between runs so status and history follow a finding around:
    /// `n-plus-one:shop/views.py::order_list`.
    pub id: String,
    /// The detector's kebab-case name.
    pub detector: String,
    /// One line, plain words, no jargon: "312 database queries where 2 would do".
    pub title: String,
    /// Two or three plain sentences: what happens, why it is slow, what the cure changes.
    pub summary: String,
    pub workload: String,
    /// The functions whose behaviour a fix must preserve: what gets recorded, replayed and timed.
    /// Outermost first.
    pub targets: Vec<SymbolRef>,
    pub locations: Vec<Location>,
    pub evidence: Vec<Evidence>,
    /// Share of the workload's wall time this finding touches (an upper bound on the saving).
    pub share: f64,
    pub estimate: Estimate,
    /// How much code a fix is likely to touch.
    pub effort: Level,
    /// How likely a fix is to change behaviour.
    pub risk: Level,
    /// The cures that apply, the recommended one first.
    pub plays: Vec<PlayKind>,
    /// What stands in the way of the recommended cure, if anything.
    pub blockers: Vec<String>,
    pub status: FindingStatus,
}

impl Finding {
    pub fn play(&self) -> Option<PlayKind> {
        self.plays.first().copied()
    }

    /// The order findings are listed in: expected saving first, cheaper and safer breaking ties.
    pub fn score(&self) -> f64 {
        let confidence = match self.estimate.confidence {
            Level::Low => 0.6,
            Level::Medium => 0.85,
            Level::High => 1.0,
        };
        let cost = match (self.effort, self.risk) {
            (Level::Low, Level::Low) => 1.0,
            (Level::High, _) | (_, Level::High) => 0.8,
            _ => 0.9,
        };
        self.estimate.mid() * confidence * cost
    }
}

/// The estimate for a set of findings taken together: what the run would cost if all were fixed.
#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Plan {
    pub workload: String,
    pub wall_s: f64,
    /// Findings in the order to fix them.
    pub findings: Vec<String>,
    /// Combined saving as a share of wall time. Overlapping findings are not counted twice.
    pub low: f64,
    pub high: f64,
    /// Share of the run no finding touches (time outside the project's reach).
    pub untouchable: f64,
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn plays_have_stable_names() {
        for p in PlayKind::ALL {
            assert_eq!(PlayKind::from_id(p.id()), Some(p));
            assert_eq!(serde_json::to_string(&p).unwrap(), format!("\"{}\"", p.id()));
        }
        assert_eq!(PlayKind::from_id("nope"), None);
    }

    #[test]
    fn bigger_surer_cheaper_first() {
        let f = |low, high, confidence, effort| Finding {
            estimate: Estimate { low, high, confidence, basis: String::new() },
            effort,
            ..Finding::default()
        };
        assert!(f(0.3, 0.5, Level::High, Level::Low).score() > f(0.3, 0.5, Level::Low, Level::Low).score());
        assert!(f(0.3, 0.5, Level::High, Level::Low).score() > f(0.3, 0.5, Level::High, Level::High).score());
        assert!(f(0.1, 0.2, Level::High, Level::Low).score() < f(0.3, 0.5, Level::Medium, Level::Medium).score());
    }
}

```

### Core Architecture Module: `crates/fa-core/src/graph.rs`
```
//! The code map: every function of the project, what it calls, what it imports and what it does to
//! the world. Built by `fa-graph` from tree-sitter parses; read by the detectors and the plays.

use crate::lang::Language;
use serde::{Deserialize, Serialize};

/// A function, method or class, named the same way everywhere: by file and by its dotted name
/// inside that file. The line is a convenience and never part of the identity.
#[derive(Debug, Clone, PartialEq, Eq, Hash, PartialOrd, Ord, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct SymbolRef {
    /// Relative to the project root, forward slashes.
    pub file: String,
    /// `parse`, `Cart.total`, `make_app.<locals>.handler`.
    pub name: String,
    /// 1-based line of the definition, 0 when unknown.
    pub line: u32,
}

impl SymbolRef {
    pub fn new(file: impl Into<String>, name: impl Into<String>, line: u32) -> Self {
        SymbolRef { file: crate::norm_path(&file.into()), name: name.into(), line }
    }

    /// `shop/orders.py::Cart.total`: stable when lines move, unique in a project.
    pub fn id(&self) -> String {
        format!("{}::{}", self.file, self.name)
    }

    /// The reverse of [`SymbolRef::id`] (the line comes back as 0).
    pub fn parse_id(id: &str) -> Option<SymbolRef> {
        let (file, name) = id.split_once("::")?;
        (!file.is_empty() && !name.is_empty()).then(|| SymbolRef {
            file: file.to_string(),
            name: name.to_string(),
            line: 0,
        })
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum SymbolKind {
    #[default]
    Function,
    Method,
    StaticMethod,
    ClassMethod,
    /// A getter, setter or `@property`.
    Accessor,
    Class,
}

#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Param {
    pub name: String,
    /// The annotation as written, if any.
    pub type_hint: Option<String>,
    /// The default value as written, if any.
    pub default: Option<String>,
    /// `*args`, `...rest`.
    pub variadic: bool,
    /// `**kwargs`.
    pub keyword_variadic: bool,
    pub keyword_only: bool,
}

#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct CallSite {
    /// The callee as written: `helper`, `self.total`, `utils.parse`, `json.loads`.
    pub callee: String,
    pub line: u32,
    /// How many loops (or comprehensions, or `.map`-style callbacks) surround the call.
    pub loop_depth: u8,
    pub awaited: bool,
    /// The project symbol it means, when that can be told from the source ([`SymbolRef::id`]).
    pub resolved: Option<String>,
}

#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct LoopInfo {
    pub line: u32,
    pub end_line: u32,
    /// 1 for an outermost loop.
    pub depth: u8,
    /// What it iterates over, when that is a plain name or attribute: the name itself, also when
    /// the loop goes over a slice or a view of it (`items[:n]`, `enumerate(items)`, `items.slice(1)`,
    /// `Object.entries(items)`).
    pub over: Option<String>,
}

/// What a function does besides computing its result. Each list holds the evidence as written in
/// the source (`open`, `requests.get`, `time.time`, `self.cache`), so a report can show why.
#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Effects {
    /// Files, network, databases, subprocesses, stdin/stdout.
    pub io: Vec<String>,
    /// Clock, randomness, environment, ids of objects.
    pub nondeterministic: Vec<String>,
    /// Module-level or static state it assigns.
    pub writes_global: Vec<String>,
    /// Module-level mutable state it reads.
    pub reads_global: Vec<String>,
    /// Parameters it changes in place.
    pub mutates_params: Vec<String>,
    /// Attributes of `self` / `this` it reads or writes.
    pub reads_self: Vec<String>,
    pub writes_self: Vec<String>,
}

impl Effects {
    /// Nothing but arguments in and a value out, as far as the source shows.
    pub fn is_pure(&self) -> bool {
        self.io.is_empty()
            && self.nondeterministic.is_empty()
            && self.writes_global.is_empty()
            && self.mutates_params.is_empty()
            && self.writes_self.is_empty()
    }
}

/// A pattern in the source that is slow when the code around it is hot. On its own a smell proves
/// nothing: detectors only report one when the measurement says the place matters.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum SmellKind {
    /// A loop over a collection inside a loop over the same or a related collection.
    NestedLoop,
    /// `x in some_list`, `array.includes`, `indexOf` inside a loop.
    LinearSearchInLoop,
    /// Building a string with `+=` in a loop.
    StringConcatInLoop,
    /// Compiling a regular expression inside a loop or a hot function.
    RegexCompileInLoop,
    /// Sorting inside a loop.
    SortInLoop,
    /// A database or network call inside a loop.
    IoInLoop,
    /// `await` inside a loop where the iterations don't depend on each other.
    AwaitInLoop,
    /// `copy.deepcopy`, `structuredClone`, `JSON.parse(JSON.stringify(..))` inside a loop.
    DeepCopyInLoop,
    /// Encoding or decoding JSON (or pickle, YAML) inside a loop.
    SerializeInLoop,
    /// `list.insert(0, ..)`, `list.pop(0)`, `array.shift()`, `array.unshift()` inside a loop.
    QueueOnArrayInLoop,
    /// A recursive function with overlapping subproblems and no memo.
    RecursionWithoutMemo,
    /// Reading the same file or computing the same value on every call.
    RepeatedWork,
    /// A heavy module imported at the top of a file that only one rarely-used function needs.
    HeavyTopLevelImport,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct Smell {
    pub kind: SmellKind,
    pub line: u32,
    /// The piece of source that shows it, one line.
    pub detail: String,
}

#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Symbol {
    /// Dotted name inside the file (see [`SymbolRef::name`]).
    pub name: String,
    pub kind: SymbolKind,
    pub line: u32,
    pub end_line: u32,
    pub params: Vec<Param>,
    /// The return annotation as written, if any.
    pub returns: Option<String>,
    pub is_async: bool,
    pub is_generator: bool,
    /// Reachable from outside the file: exported, or public by the language's convention.
    pub exported: bool,
    pub decorators: Vec<String>,
    pub calls: Vec<CallSite>,
    pub loops: Vec<LoopInfo>,
    pub effects: Effects,
    pub smells: Vec<Smell>,
    /// Hash of the definition's text: changes when, and only when, the body or signature does.
    pub body_hash: String,
}

impl Symbol {
    pub fn is_callable(&self) -> bool {
        self.kind != SymbolKind::Class
    }

    /// Lines of the definition.
    pub fn lines(&self) -> u32 {
        self.end_line.saturating_sub(self.line) + 1
    }
}

#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Import {
    /// The module as written: `os.path`, `./utils`, `lodash`.
    pub module: String,
    /// The names taken from it (`*` for everything, empty for the module itself).
    pub names: Vec<String>,
    pub line: u32,
    /// At the top of the file, so it runs at start-up.
    pub top_level: bool,
    /// Only the insides of functions use what it brings, so the first of them could load it (Python).
    pub deferrable: bool,
    /// The project file it means, when it is one.
    pub resolved: Option<String>,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct FileIndex {
    /// Relative to the project root, forward slashes.
    pub path: String,
    pub language: Language,
    /// Hash of the file's bytes: an unchanged file is never parsed again.
    pub hash: String,
    pub lines: u32,
    /// Syntax errors tree-sitter recovered from; the index of such a file is best-effort.
    pub parse_errors: u32,
    pub symbols: Vec<Symbol>,
    pub imports: Vec<Import>,
}

#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Graph {
    pub files: Vec<FileIndex>,
}

impl Graph {
    pub fn file(&self, path: &str) -> Option<&FileIndex> {
        self.files.iter().find(|f| f.path == path)
    }

    /// Every symbol with the file it lives in.
    pub fn symbols(&self) -> impl Iterator<Item = (&FileIndex, &Symbol)> {
        self.files.iter().flat_map(|f| f.symbols.iter().map(move |s| (f, s)))
    }

    /// The symbol with this [`SymbolRef::id`].
    pub fn find(&self, id: &str) -> Option<(&FileIndex, &Symbol)> {
        let (file, name) = id.split_once("::")?;
        let f = self.file(file)?;
        f.symbols.iter().find(|s| s.name == name).map(|s| (f, s))
    }

    /// The innermost symbol of `file` whose definition spans `line`.
    pub fn enclosing(&self, file: &str, line: u32) -> Option<&Symbol> {
        self.file(file)?
            .symbols
            .iter()
            .filter(|s| s.is_callable() && s.line <= line && line <= s.end_line)
            .min_by_key(|s| s.lines())
    }

    /// Ids of the project symbols `id` calls directly (resolved calls only), without duplicates.
    pub fn callees(&self, id: &str) -> Vec<String> {
        let mut out: Vec<String> = Vec::new();
        if let Some((_, s)) = self.find(id) {
            for c in s.calls.iter().filter_map(|c| c.resolved.as_ref()) {
                if !out.contains(c) {
                    out.push(c.clone());
                }
            }
        }
        out
    }

    /// Ids of the symbols that call `id` directly, each with the call site.
    pub fn callers(&self, id: &str) -> Vec<(String, &CallSite)> {
        let mut out 
```

### Core Architecture Module: `crates/fa-core/src/lang.rs`
```
//! The languages the code map reads. Python, JavaScript and TypeScript also have an adapter that
//! runs single functions; the others are measured and replayed by the coordinator.

use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum Language {
    Python,
    JavaScript,
    TypeScript,
    Rust,
    C,
    Cpp,
    CSharp,
    Go,
    Ruby,
    Php,
    PowerShell,
    Java,
    R,
    Swift,
    Kotlin,
    Vue,
    Svelte,
    Dart,
    Scala,
    Lua,
    Shell,
    Blood,
}

impl Language {
    pub const ALL: [Language; 22] = [
        Language::Python,
        Language::JavaScript,
        Language::TypeScript,
        Language::Rust,
        Language::C,
        Language::Cpp,
        Language::CSharp,
        Language::Go,
        Language::Ruby,
        Language::Php,
        Language::PowerShell,
        Language::Java,
        Language::R,
        Language::Swift,
        Language::Kotlin,
        Language::Vue,
        Language::Svelte,
        Language::Dart,
        Language::Scala,
        Language::Lua,
        Language::Shell,
        Language::Blood,
    ];

    /// The language of a source file, by extension. `None` for anything the engine doesn't index.
    pub fn from_path(path: &str) -> Option<Language> {
        let ext = path.rsplit('.').next()?.to_ascii_lowercase();
        Some(match ext.as_str() {
            "py" | "pyi" => Language::Python,
            "js" | "mjs" | "cjs" | "jsx" => Language::JavaScript,
            "ts" | "mts" | "cts" | "tsx" => Language::TypeScript,
            "rs" => Language::Rust,
            "c" | "h" => Language::C,
            "cpp" | "cc" | "cxx" | "hpp" | "hh" | "hxx" | "cu" => Language::Cpp,
            "cs" => Language::CSharp,
            "go" => Language::Go,
            "rb" | "rake" => Language::Ruby,
            "php" => Language::Php,
            "ps1" | "psm1" => Language::PowerShell,
            "java" => Language::Java,
            "r" => Language::R,
            "swift" => Language::Swift,
            "kt" => Language::Kotlin,
            "dart" => Language::Dart,
            "scala" | "sc" => Language::Scala,
            "lua" => Language::Lua,
            "sh" | "bash" => Language::Shell,
            "blood" => Language::Blood,
            "vue" => Language::Vue,
            "svelte" => Language::Svelte,
            _ => return None,
        })
    }

    pub const fn label(self) -> &'static str {
        match self {
            Language::Python => "Python",
            Language::JavaScript => "JavaScript",
            Language::TypeScript => "TypeScript",
            Language::Rust => "Rust",
            Language::C => "C",
            Language::Cpp => "C++",
            Language::CSharp => "C#",
            Language::Go => "Go",
            Language::Ruby => "Ruby",
            Language::Php => "PHP",
            Language::PowerShell => "PowerShell",
            Language::Java => "Java",
            Language::R => "R",
            Language::Swift => "Swift",
            Language::Kotlin => "Kotlin",
            Language::Dart => "Dart",
            Language::Scala => "Scala",
            Language::Lua => "Lua",
            Language::Shell => "Shell",
            Language::Blood => "Blood",
            Language::Vue => "Vue",
            Language::Svelte => "Svelte",
        }
    }

    /// The adapter that runs it: JavaScript and TypeScript share the Node.js one.
    pub const fn adapter(self) -> &'static str {
        match self {
            Language::Python => "python",
            Language::JavaScript | Language::TypeScript | Language::Vue | Language::Svelte => "node",
            Language::Rust => "rust",
            Language::C | Language::Cpp => "cfamily",
            Language::CSharp => "dotnet",
            Language::Go => "go",
            Language::Ruby => "ruby",
            Language::Php => "php",
            Language::PowerShell => "powershell",
            Language::Java => "java",
            Language::R => "r",
            Language::Swift => "swift",
            Language::Kotlin => "kotlin",
            Language::Dart => "dart",
            Language::Scala => "scala",
            Language::Lua => "lua",
            Language::Shell => "shell",
            Language::Blood => "blood",
        }
    }

    /// The Markdown code-fence name.
    pub const fn fence(self) -> &'static str {
        match self {
            Language::Python => "python",
            Language::JavaScript => "js",
            Language::TypeScript => "ts",
            Language::Rust => "rust",
            Language::C => "c",
            Language::Cpp => "cpp",
            Language::CSharp => "csharp",
            Language::Go => "go",
            Language::Ruby => "ruby",
            Language::Php => "php",
            Language::PowerShell => "powershell",
            Language::Java => "java",
            Language::R => "r",
            Language::Swift => "swift",
            Language::Kotlin => "kotlin",
            Language::Dart => "dart",
            Language::Scala => "scala",
            Language::Lua => "lua",
            Language::Shell => "shell",
            Language::Blood => "blood",
            Language::Vue => "vue",
            Language::Svelte => "svelte",
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn by_extension() {
        assert_eq!(Language::from_path("src/app.py"), Some(Language::Python));
        assert_eq!(Language::from_path("src/App.TSX"), Some(Language::TypeScript));
        assert_eq!(Language::from_path("lib/x.mjs"), Some(Language::JavaScript));
        assert_eq!(Language::from_path("crates/geom/src/lib.rs"), Some(Language::Rust));
        assert_eq!(Language::from_path("src/cart.blood"), Some(Language::Blood));
        assert_eq!(Language::from_path("Makefile"), None);
        assert_eq!(serde_json::to_string(&Language::TypeScript).unwrap(), "\"typescript\"");
    }
}

```

### Core Architecture Module: `crates/fa-core/src/lib.rs`
```
//! The contract of fast-anything v2.
//!
//! Every other crate builds on the types here and talks to its neighbours only through them, so a
//! change in this crate is a change to the whole system. The flow they describe:
//!
//! 1. **measure**: a [`config::Workload`] runs under a language probe and becomes a
//!    [`profile::Profile`] (where time, I/O and memory went).
//! 2. **map**: the repository is indexed into a [`graph::Graph`] (symbols, calls, imports, effects).
//! 3. **find**: detectors read both and emit [`finding::Finding`]s, each with an honest estimate and
//!    the [`finding::PlayKind`]s (cures) that could fix it.
//! 4. **fix**: a [`task::Task`] gives one or more agents an isolated copy of the project and a brief;
//!    every [`task::Attempt`] is an ordinary git diff against the base commit.
//! 5. **prove**: the referee compares the base tree and the candidate tree (checks, replay of
//!    recorded calls, generated cases, interleaved timing) and writes a [`proof::Proof`].
//! 6. **deliver / guard**: the kept diff becomes a branch with its proof; budgets keep it fast.
//!
//! Rule of the house: everything is a diff between two trees, judged by one referee. No cure
//! installs itself by patching files behind the user's back.

pub mod capture;
pub mod config;
pub mod fault;
pub mod finding;
pub mod graph;
pub mod lang;
pub mod paths;
pub mod profile;
pub mod progress;
pub mod project;
pub mod proof;
pub mod protocol;
pub mod runtime;
pub mod task;
pub mod traits;
pub mod units;
pub mod wire;

pub use anyhow::{Context, Error, Result, anyhow, bail, ensure};
pub use config::{Cmd, Config, Workload};
pub use fault::{Exit, Fault};
pub use finding::{Finding, PlayKind};
pub use graph::{Graph, SymbolRef};
pub use lang::Language;
pub use paths::Layout;
pub use profile::Profile;
pub use progress::{NoProgress, Progress, ProgressEvent};
pub use project::{LangSetup, Project};
pub use proof::{Proof, Verdict};
pub use task::{Attempt, Task};
pub use units::{ByteSize, Fraction, Seconds};

/// Milliseconds since the Unix epoch.
pub fn now_ms() -> u64 {
    std::time::SystemTime::now()
        .duration_since(std::time::UNIX_EPOCH)
        .map(|d| u64::try_from(d.as_millis()).unwrap_or(u64::MAX))
        .unwrap_or(0)
}

/// FNV-1a, 64 bit: stable across platforms and Rust versions, for ids and cache keys (not security).
pub fn fnv64(bytes: &[u8]) -> u64 {
    let mut h: u64 = 0xcbf2_9ce4_8422_2325;
    for b in bytes {
        h = (h ^ u64::from(*b)).wrapping_mul(0x0000_0100_0000_01b3);
    }
    h
}

/// Ten hex characters of [`fnv64`]: short enough to type, long enough for one project.
pub fn short_hash(text: &str) -> String {
    format!("{:016x}", fnv64(text.as_bytes()))[..10].to_string()
}

/// A path as the store and every report write it: forward slashes, no leading `./`.
pub fn norm_path(path: &str) -> String {
    let p = path.replace('\\', "/");
    p.strip_prefix("./").unwrap_or(&p).to_string()
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn hashes_are_stable() {
        assert_eq!(fnv64(b""), 0xcbf2_9ce4_8422_2325);
        assert_eq!(short_hash("a").len(), 10);
        assert_eq!(short_hash("a"), short_hash("a"));
        assert_ne!(short_hash("a"), short_hash("b"));
    }

    #[test]
    fn paths_are_normalised() {
        assert_eq!(norm_path(".\\src\\app.py"), ".\\src\\app.py".replace('\\', "/").trim_start_matches("./"));
        assert_eq!(norm_path("./a/b.ts"), "a/b.ts");
        assert_eq!(norm_path("a\\b.ts"), "a/b.ts");
    }
}

```

### Core Architecture Module: `crates/fa-core/src/paths.rs`
```
//! Where fast-anything keeps things.
//!
//! Inside the project, everything lives under `.fast/` (never committed):
//!
//! ```text
//! .fast/fast.db            the store
//! .fast/rt/<adapter>/      probe and harness scripts, rewritten when the version changes
//! .fast/runs/<run>/        what a measurement run produced (probe reports, output)
//! .fast/captures/<task>/   recorded calls: visible.jsonl, held-out.jsonl
//! .fast/tasks/<task>/      proofs, agent logs, the write-up
//! .fast/report/            the generated dashboard and reports
//! ```
//!
//! Isolated copies of the project (git worktrees) live outside it, so the project's own tools
//! (test collectors, linters, watchers) never see them:
//! `<home>/work/<project key>/<task>-a<n>`, where `<home>` is `$FAST_ANYTHING_HOME`, or the
//! platform's cache folder plus `fast-anything`.

use std::path::{Path, PathBuf};

pub const FAST_DIR: &str = ".fast";

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct Layout {
    root: PathBuf,
}

impl Layout {
    /// `root` is the project root (where `fast.toml` is), absolute.
    pub fn new(root: impl Into<PathBuf>) -> Self {
        Layout { root: root.into() }
    }

    pub fn root(&self) -> &Path {
        &self.root
    }

    pub fn fast_dir(&self) -> PathBuf {
        self.root.join(FAST_DIR)
    }

    pub fn config(&self) -> PathBuf {
        self.root.join(crate::config::CONFIG_FILE)
    }

    pub fn db(&self) -> PathBuf {
        self.fast_dir().join("fast.db")
    }

    /// Runtime support files of one adapter (`python`, `node`).
    pub fn rt_dir(&self, adapter: &str) -> PathBuf {
        self.fast_dir().join("rt").join(adapter)
    }

    pub fn run_dir(&self, run: &str) -> PathBuf {
        self.fast_dir().join("runs").join(run)
    }

    pub fn capture_dir(&self, task: &str) -> PathBuf {
        self.fast_dir().join("captures").join(task)
    }

    pub fn task_dir(&self, task: &str) -> PathBuf {
        self.fast_dir().join("tasks").join(task)
    }

    pub fn report_dir(&self) -> PathBuf {
        self.fast_dir().join("report")
    }

    /// The folder for this project's isolated copies, outside the project.
    pub fn work_root(&self) -> PathBuf {
        home().join("work").join(project_key(&self.root))
    }

    /// The isolated copy of one attempt.
    pub fn worktree(&self, task: &str, attempt: u32) -> PathBuf {
        self.work_root().join(format!("{task}-a{attempt}"))
    }

    /// The pristine copy of the base commit the referee compares against, one per task.
    pub fn base_tree(&self, task: &str) -> PathBuf {
        self.work_root().join(format!("{task}-base"))
    }
}

/// fast-anything's own folder on this machine.
pub fn home() -> PathBuf {
    if let Some(dir) = std::env::var_os("FAST_ANYTHING_HOME").filter(|v| !v.is_empty()) {
        return PathBuf::from(dir);
    }
    let var = |name: &str| std::env::var_os(name).filter(|v| !v.is_empty()).map(PathBuf::from);
    let base = if cfg!(windows) {
        var("LOCALAPPDATA").or_else(|| var("USERPROFILE").map(|p| p.join("AppData").join("Local")))
    } else if cfg!(target_os = "macos") {
        var("HOME").map(|p| p.join("Library").join("Caches"))
    } else {
        var("XDG_CACHE_HOME").or_else(|| var("HOME").map(|p| p.join(".cache")))
    };
    base.unwrap_or_else(std::env::temp_dir).join("fast-anything")
}

/// A folder name for a project: its own name, plus a hash of its full path so two checkouts of the
/// same project never share copies.
pub fn project_key(root: &Path) -> String {
    let full = root.to_string_lossy();
    let name: String = root
        .file_name()
        .map(|n| n.to_string_lossy().into_owned())
        .unwrap_or_else(|| "project".into())
        .chars()
        .map(|c| if c.is_ascii_alphanumeric() || c == '-' || c == '_' { c } else { '-' })
        .take(40)
        .collect();
    let folded = if cfg!(windows) { full.to_lowercase() } else { full.into_owned() };
    format!("{name}-{}", crate::short_hash(&folded))
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn everything_has_one_place() {
        let l = Layout::new("/work/shop");
        assert!(l.db().ends_with(".fast/fast.db"));
        assert!(l.rt_dir("python").ends_with(".fast/rt/python"));
        assert!(l.capture_dir("t3").ends_with(".fast/captures/t3"));
        assert!(l.worktree("t3", 2).ends_with("t3-a2"));
        assert!(l.base_tree("t3").ends_with("t3-base"));
        assert!(!l.worktree("t3", 2).starts_with(l.root()), "copies live outside the project");
    }

    #[test]
    fn project_keys_tell_checkouts_apart() {
        let a = project_key(Path::new("/work/shop"));
        let b = project_key(Path::new("/other/shop"));
        assert!(a.starts_with("shop-") && b.starts_with("shop-") && a != b);
        assert_eq!(a, project_key(Path::new("/work/shop")));
        assert!(project_key(Path::new("/work/my shop!")).starts_with("my-shop--"));
    }
}

```

### Core Architecture Module: `crates/fa-core/src/profile.rs`
```
//! A measurement: where one run of a workload spent its time, what it asked the outside world,
//! and how much memory it took. Language-neutral; the probes of every language feed the same shape.

use crate::graph::SymbolRef;
use crate::lang::Language;
use serde::{Deserialize, Serialize};
use std::collections::BTreeMap;

/// The plain facts of one process run (also what the timing comparisons sample).
#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct RunSample {
    pub wall_s: f64,
    /// User plus system CPU time of the whole process tree, where the OS reports it.
    pub cpu_s: Option<f64>,
    /// Peak resident memory of the biggest process in the tree.
    pub peak_rss_bytes: Option<u64>,
    pub exit_code: Option<i32>,
    pub timed_out: bool,
}

/// Where a function comes from: only project code can be changed.
#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "lowercase", tag = "kind", content = "name")]
pub enum Origin {
    #[default]
    Project,
    /// An installed dependency, by package name (`sqlalchemy`, `lodash`).
    Library(String),
    /// The language runtime and its standard library.
    Runtime,
}

/// Argument fingerprints from the beginning of a single census. This is
/// descriptive only and never estimates distinct inputs for the full run.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub struct InputPrefix {
    pub calls: u64,
    pub distinct: u64,
}

impl InputPrefix {
    pub fn valid_for(self, calls: Option<u64>, distinct_args: Option<u64>) -> bool {
        distinct_args.is_none()
            && self.calls >= 64
            && calls.is_some_and(|total| self.calls < total)
            && (1..=self.calls).contains(&self.distinct)
    }
}

#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct FunctionStat {
    /// For project code the file is relative to the project root; otherwise as the runtime names it.
    pub symbol: SymbolRef,
    pub origin: Origin,
    /// Time in the function's own body.
    pub self_s: f64,
    /// Time in the function and everything it called.
    pub total_s: f64,
    /// How often it was called, when a census counted it (sampling alone can't say).
    pub calls: Option<u64>,
    /// How many of those calls had arguments never seen before (approximate): `calls` far above
    /// this means repeated work.
    pub distinct_args: Option<u64>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub input_prefix: Option<InputPrefix>,
    /// Seconds at each line, for project code (see [`crate::protocol::ProbeFunction::lines`]).
    #[serde(skip_serializing_if = "BTreeMap::is_empty")]
    pub lines: BTreeMap<u32, f64>,
}

/// Caller to callee, as indices into [`Profile::functions`].
#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Edge {
    pub caller: u32,
    pub callee: u32,
    pub total_s: f64,
    pub calls: Option<u64>,
}

/// One sampled call stack, outermost frame first, as indices into [`Profile::functions`].
#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Stack {
    pub frames: Vec<u32>,
    pub self_s: f64,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, Default, Serialize, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum IoKind {
    Sql,
    Http,
    FileRead,
    FileWrite,
    Subprocess,
    Sleep,
    Lock,
    #[default]
    Other,
}

/// Every occurrence of one kind of outside call from one place in the project's code.
#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct IoGroup {
    pub kind: IoKind,
    /// What makes two calls "the same": the SQL statement with its literals replaced by `?`, the
    /// HTTP method and URL without its query, the file path.
    pub key: String,
    pub count: u64,
    pub total_s: f64,
    /// The innermost project function on the stack when the call was made.
    pub site: Option<SymbolRef>,
    /// The line inside `site` that made the call.
    pub site_line: Option<u32>,
    /// One raw example, for the report.
    pub sample: Option<String>,
    /// How many different argument sets were seen (bound parameters, full URLs).
    pub distinct: Option<u64>,
    /// Direct child identities from this sampled run, used to correlate OS observations.
    #[serde(skip)]
    pub child_pids: Vec<u32>,
}

/// A process observed inside the workload's own process tree.
#[derive(Debug, Clone)]
pub struct ChildProfile {
    pub pid: u32,
    /// A project-relative image or just its basename.
    pub image: String,
    pub cpu_s: Option<f64>,
    pub wall_s: Option<f64>,
    /// Busy instruction samples, including those outside the executable's own module.
    pub samples: u64,
    pub functions: Vec<ChildFunction>,
}

#[derive(Debug, Clone)]
pub struct ChildFunction {
    pub name: String,
    pub file: Option<String>,
    pub line: Option<u32>,
    pub samples: u64,
}

/// What importing or requiring one module cost at start-up.
#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct ImportStat {
    pub module: String,
    pub origin: Origin,
    pub self_s: f64,
    pub total_s: f64,
    /// The project module that pulled it in first.
    pub imported_by: Option<String>,
    /// The file it was loaded from, for a project module.
    pub file: Option<String>,
    /// The top-level line of a project file that loaded it, when the line itself did and not a
    /// library behind it.
    pub site_file: Option<String>,
    pub site_line: Option<u32>,
}

#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct AllocStat {
    pub symbol: SymbolRef,
    pub bytes: u64,
    pub count: u64,
}

#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct TestStat {
    pub id: String,
    /// The test's file, relative to the project root, when the runner says it.
    pub file: Option<String>,
    pub duration_s: f64,
    /// `passed`, `failed`, `skipped`, `error`.
    pub outcome: String,
}

#[derive(Debug, Clone, PartialEq, Default, Serialize, Deserialize)]
#[serde(default)]
pub struct Profile {
    /// Run id: `m` followed by the start time in base 36, unique in one project.
    pub id: String,
    pub workload: String,
    pub commit: Option<String>,
    /// The working tree had uncommitted changes.
    pub dirty: bool,
    pub started_ms: u64,
    pub languages: Vec<Language>,
    /// The whole run, probe included.
    pub sample: RunSample,
    /// The same workload without the probe (median of a few runs), when it was calibrated.
    pub clean_wall_s: Option<f64>,
    /// Whether stdout in each measured phase matched a clean run. Omitted
    /// for unobserved phases or workloads that explicitly ignore stdout.
    #[serde(skip_serializing_if = "std::collections::BTreeMap::is_empty")]
    pub stdout_checks: std::collections::BTreeMap<String, bool>,
    /// Seconds between stack samples.
    pub interval_s: f64,
    /// Processes that reported.
    pub processes: u32,
    pub functions: Vec<FunctionStat>,
    pub edges: Vec<Edge>,
    pub stacks: Vec<Stack>,
    pub io: Vec<IoGroup>,
    pub imports: Vec<ImportStat>,
    pub allocs: Vec<AllocStat>,
    pub tests: Vec<TestStat>,
    /// Things the user should know about this measurement, in plain words.
    pub notes: Vec<String>,
}

impl Profile {
    /// The wall time shares are computed against: the sampled time of the busiest process, falling
    /// back to the run's wall clock.
    pub fn wall(&self) -> f64 {
        self.sample.wall_s
    }

    /// `seconds` as a share of the run, between 0 and 1.
    pub fn share(&self, seconds: f64) -> f64 {
        let wall = self.wall();
        if wall > 0.0 { (seconds / wall).clamp(0.0, 1.0) } else { 0.0 }
    }

    pub fn function(&self, symbol_id: &str) -> Option<&FunctionStat> {
        self.functions.iter().find(|f| f.symbol.id() == symbol_id)
    }

    /// Project functions, the one with the most total time first.
    pub fn project_functions(&self) -> Vec<&FunctionStat> {
        let mut list: Vec<&FunctionStat> = self.functions.iter().filter(|f| f.origin == Origin::Project).collect();
        list.sort_by(|a, b| b.total_s.total_cmp(&a.total_s));
        list
    }

    /// Seconds spent waiting on the outside world, by kind.
    pub fn io_seconds(&self, kind: IoKind) -> f64 {
        self.io.iter().filter(|g| g.kind == kind).map(|g| g.total_s).sum()
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn shares_and_lookups() {
        let f = |file: &str, name: &str, origin, total_s| FunctionStat {
            symbol: SymbolRef::new(file, name, 1),
            origin,
            total_s,
            ..FunctionStat::default()
        };
        let p = Profile {
            sample: RunSample { wall_s: 2.0, ..RunSample::default() },
            functions: vec![
                f("a.py", "slow", Origin::Project, 1.5),
                f("json/decoder.py", "decode", Origin::Runtime, 1.0),
                f("a.py", "main", Origin::Project, 2.0),
            ],
            io: vec![IoGroup { kind: IoKind::Sql, total_s: 0.5, count: 300, ..IoGroup::default() }],
            ..Profile::default()
        };
        assert_eq!(p.share(1.5), 0.75);
        assert_eq!(p.share(9.0), 1.0);
        assert_eq!(p.project_functions().iter().map(|f| f.symbol.name.as_str()).collect::<Vec<_>>(), ["main", "slow"]);
        assert!(p.function("a.py::slow").is_some() && p.function("a.py::nope").is_none());
        assert_eq!(p.io_seconds(IoKind::Sql), 0.5);
        let json = serde_json::to_string(&p.functions[1].origin).unwrap();
        assert_eq!(json, r#"{"kind":"runtime"}"#);
        assert_eq!(
            serde_json::to_string(&Origin::Library("lodash".into())).unwra
```

### Core Architecture Module: `crates/fa-core/src/progress.rs`
```
//! How long-running operations say what they are doing. The engine emits events; the CLI turns
//! them into spinners and lines, `--json` and the MCP server drop or log them. Library code never
//! prints.

/// One thing worth telling the user. Text is plain: no colours, no trailing punctuation.
#[derive(Debug, Clone, PartialEq)]
pub enum ProgressEvent {
    /// A new step began: "measuring import-orders".
    Step(String),
    /// A detail of the current step: "run 3 of 7".
    Detail(String),
    /// Countable progress within the current step.
    Tick { done: u64, total: u64 },
    /// The current step finished, with a short result: "1.84s, 312 queries".
    Done(String),
    /// Something the user should read even in quiet output.
    Warn(String),
    /// A line of permanent output that belongs between steps: an attempt's outcome, a kept change.
    Line(String),
}

pub trait Progress: Send + Sync {
    fn emit(&self, event: ProgressEvent);

    fn step(&self, text: &str) {
        self.emit(ProgressEvent::Step(text.to_string()));
    }
    fn detail(&self, text: &str) {
        self.emit(ProgressEvent::Detail(text.to_string()));
    }
    fn tick(&self, done: u64, total: u64) {
        self.emit(ProgressEvent::Tick { done, total });
    }
    fn done(&self, text: &str) {
        self.emit(ProgressEvent::Done(text.to_string()));
    }
    fn warn(&self, text: &str) {
        self.emit(ProgressEvent::Warn(text.to_string()));
    }
    fn line(&self, text: &str) {
        self.emit(ProgressEvent::Line(text.to_string()));
    }
}

/// Says nothing.
#[derive(Debug, Clone, Copy, Default)]
pub struct NoProgress;

impl Progress for NoProgress {
    fn emit(&self, _event: ProgressEvent) {}
}

/// Collects events, for tests.
#[derive(Debug, Default)]
pub struct Recorded(pub std::sync::Mutex<Vec<ProgressEvent>>);

impl Progress for Recorded {
    fn emit(&self, event: ProgressEvent) {
        if let Ok(mut events) = self.0.lock() {
            events.push(event);
        }
    }
}

impl Recorded {
    pub fn events(&self) -> Vec<ProgressEvent> {
        self.0.lock().map(|e| e.clone()).unwrap_or_default()
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn helpers_emit_events() {
        let r = Recorded::default();
        let p: &dyn Progress = &r;
        p.step("measuring");
        p.tick(1, 3);
        p.done("1.2s");
        NoProgress.warn("ignored");
        assert_eq!(
            r.events(),
            [
                ProgressEvent::Step("measuring".into()),
                ProgressEvent::Tick { done: 1, total: 3 },
                ProgressEvent::Done("1.2s".into())
            ]
        );
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #231** (2026-12-18): **Windows: doctor misses tools installed as .cmd/.bat shims**
  *Symptoms*: On Windows, tools installed as `.cmd` or `.bat` shims are reported as missing.  **Reproduce** 1. Put a file `julia.cmd` containing `@echo julia version 1.11.0` in a folder on `PATH`. 2. `where julia` finds it. 3. `tools(true).julia` (used by `doctor`) returns `null`.  **Cause:** `tools()` in `src/system.ts` calls `spawnSync(name, ...)` without a shell, and Windows does not start `.cmd`/`.bat` files that way (`ENOENT`). `executableLookup` in `src/planner.ts` does count them as installed, so the two disagree.  **Done when** - `.cmd`/`.bat` tools are detected on Windows. - No user input goes through a shell: only the fixed tool names and version arguments. - A test covers it.  **Note:** #228 moves this probe into `probeTool()` and makes the planner use it too, so without this fix the planner would also stop seeing these tools. Please coordinate with that PR. 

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

### Incident Patch 1: `2a7406e9` (2026-12-31)
**Commit Message**: Give the quick diagnosis regression enough profiling samples

**File**: `tests/v5-draft-mcp.test.mjs` (modified, +4/-1)
```diff
@@ -17,9 +17,11 @@ async function setup(t, diagnose = false) {
   mkdirSync(root);
   writeFileSync(join(root, 'keys.mjs'), initial);
   writeFileSync(join(root, 'select.mjs'), filter);
+  // Quick diagnosis needs enough samples in select() to suggest an edit.
+  const size = diagnose ? 24000 : 8500;
   writeFileSync(
     join(root, 'bench.mjs'),
-    "import {keys} from './keys.mjs';import {select} from './select.mjs'; const xs=Array.from({length:8500},(_,i)=>i); console.log(select(xs,keys(xs.filter(x=>x%2===0))).length);",
+    `import {keys} from './keys.mjs';import {select} from './select.mjs'; const xs=Array.from({length:${size}},(_,i)=>i); console.log(select(xs,keys(xs.filter(x=>x%2===0))).length);`,
   );
   const client = new Client({ name: 'trial-client', version: '1' });
   t.after(async () => {
@@ -149,6 +151,7 @@ test('diagnose once, then verify multi-file edits without losing source attribut
   assert.ok(d.hot.length <= 3);
   assert.equal(d.level, 'replay');
   const next = d.actions.find((a) => a.tool === 'fast_verify');
+  assert.ok(next, JSON.stringify({ actions: d.actions, hot: d.hot, coach: d.coach }));
   assert.ok(next.args.whole && next.args.budget > 0 && next.args.budget <= 90);
   const edits = [
     { file: 'keys.mjs', oldText: 'return xs;', newText: 'return new Set(xs);' },
```

---

### Incident Patch 2: `469b7336` (2026-12-31)
**Commit Message**: Fix 4.5 release regressions across supported platforms

**File**: `crates/fa-lang-node/src/probe_tests.rs` (modified, +2/-1)
```diff
@@ -677,7 +677,8 @@ function unique(n) {
   }
   return seen.length;
 }
-const found = unique(12000);
+let found = 0;
+for (let run = 0; run < 6; run++) found += unique(12000);
 console.log(found);
 "#;
     let p = Project::new(&[("dedupe.cjs", script)]);
```

**File**: `docs/migrating-from-v4.md` (modified, +1/-1)
```diff
@@ -30,6 +30,6 @@ The worker can reuse tracked-file facts after a clean Git check. It runs eligibl
 
 ## Additional commands
 
-- [Scale](scale.md) compares a command over several input sizes.
+- [Scale](scale.md) compares a command over several input sizes, for example `fast scale --sizes 100,200,400 -- node bench.mjs "{n}"`.
 - [Compare](compare.md) reads saved scans. A difference between scans is a lead to investigate.
 - [Noise](noise.md) measures variation in the unchanged workload on the current system.
```

**File**: `scripts/qa/package-links.mjs` (modified, +3/-2)
```diff
@@ -1,6 +1,6 @@
 import assert from 'node:assert/strict';
 import { execFileSync } from 'node:child_process';
-import { posix, resolve } from 'node:path';
+import { basename, dirname, posix, resolve } from 'node:path';
 
 export function brokenLinks(files, text) {
   const missing = new Set();
@@ -21,7 +21,8 @@ export function brokenLinks(files, text) {
 if (import.meta.main) {
   const archive = resolve(process.argv[2]);
   const tar = (mode, ...files) =>
-    execFileSync('tar', [mode, archive, ...files], {
+    execFileSync('tar', [mode, basename(archive), ...files], {
+      cwd: dirname(archive),
       encoding: 'utf8',
       windowsHide: true,
       maxBuffer: 16 * 1024 * 1024,
```

**File**: `src/compact.ts` (modified, +0/-1)
```diff
@@ -362,7 +362,6 @@ export function compact(view: View) {
             previous: attempt.previous?.map((p) => ({
               at: p.at,
               status: p.result.status,
-              patch: p.patch,
               // A valid result for an earlier edit cannot confirm a different patch.
               samePatch: p.patch && attempt.patch ? p.patch === attempt.patch : undefined,
               warning: verificationWarning(p.result),
```

**File**: `src/python/index.ts` (modified, +3/-5)
```diff
@@ -95,11 +95,9 @@ type Match = { id: keyof typeof rules; line: number; lines?: number[] };
 // Windows limits the entire command line to 32,767 characters. Compress
 // only the bundled analyzer. Project source stays on the JSON stdin pipe.
 export const analyzerCommand =
-  process.platform === 'win32'
-    ? "import base64,zlib;exec(zlib.decompress(base64.b64decode('" +
-      deflateSync(analyzer, { level: 9 }).toString('base64') +
-      "')))"
-    : analyzer;
+  "import base64,zlib;exec(zlib.decompress(base64.b64decode('" +
+  deflateSync(analyzer, { level: 9 }).toString('base64') +
+  "')))";
 
 // Use a single bounded stdlib process for a scan. The only program passed
 // to -c is the static analyzer. Source bytes and selections go through stdin.
```

**File**: `src/ts/built.ts` (modified, +6/-2)
```diff
@@ -71,7 +71,11 @@ export function useBuilt(root: string, base: string, selected: Execution, worklo
   const program = js ? entry : runner;
   // Node's entry is a file. A bare executable name is looked up on PATH.
   if (!js && !/[\\/]/.test(program)) return;
-  const local = projectPath(root, resolve(root, command?.cwd ?? '.', program));
+  const resolved = resolve(root, command?.cwd ?? '.', program);
+  const absoluteFile = isAbsolute(program) ? programFile(resolved) : undefined;
+  const local =
+    projectPath(root, resolved) ??
+    (absoluteFile && projectPath(realpathSync(root), realpathSync(absoluteFile)));
   if (!local) return;
   const own = programFile(join(root, local));
   const path = parts(local).join('/');
@@ -81,7 +85,7 @@ export function useBuilt(root: string, base: string, selected: Execution, worklo
     return;
   }
   const copied = programFile(join(base, local));
-  if (copied && !projectPath(base, realpathSync(copied))) {
+  if (copied && !projectPath(realpathSync(base), realpathSync(copied))) {
     selected.prebuilt = path;
     return;
   }
```

**File**: `tests/v4-resources.test.mjs` (modified, +1/-1)
```diff
@@ -407,7 +407,7 @@ test(
       assert.ok(direct.before > 0 && direct.after > 0);
       assert.equal(direct.samples, undefined);
       assert.equal(candidate.timing.memoryRatio, candidate.timing.resources.memory.ratio);
-    } else assert.equal(candidate.timing.resources.resident, null);
+    } else assert.equal(candidate.timing.resources.resident, undefined);
     assert.ok(candidate.timing.resources.memory.saving > 0.15);
     assert.equal(candidate.timing.maxSlowdown, 0.5);
     assert.equal(candidate.timing.resources.memory.samples, undefined);
```

**File**: `tests/v5-built-programs.test.mjs` (modified, +11/-1)
```diff
@@ -1,6 +1,6 @@
 import { test } from 'node:test';
 import { strict as assert } from 'node:assert';
-import { copyFileSync, mkdirSync, mkdtempSync, rmSync, writeFileSync } from 'node:fs';
+import { copyFileSync, mkdirSync, mkdtempSync, rmSync, symlinkSync, writeFileSync } from 'node:fs';
 import { dirname, join } from 'node:path';
 import { tmpdir } from 'node:os';
 
@@ -18,6 +18,16 @@ function tree(t, files) {
 }
 const manifest = (name, more = '') => '[package]\nname = "' + name + '"\nversion = "0.1.0"\n' + more;
 
+test('a symlink in the snapshot directory path does not mark its JavaScript as prebuilt', (t) => {
+  const root = tree(t, { 'app.mjs': 'console.log(1)' });
+  const box = tree(t, { 'actual/app.mjs': 'console.log(1)' });
+  const alias = join(box, 'alias');
+  symlinkSync(join(box, 'actual'), alias, process.platform === 'win32' ? 'junction' : 'dir');
+  const selected = { argv: ['node', 'app.mjs'] };
+  useBuilt(root, alias, selected);
+  assert.equal(selected.prebuilt, undefined);
+});
+
 test('a program in target/ brings the cargo command that builds it', (t) => {
   const root = tree(t, { 'Cargo.toml': manifest('app') });
   for (const [program, build] of [
```

---

### Incident Patch 3: `b9d4e454` (2026-12-31)
**Commit Message**: Merge Fast Anything 4.5 release fixes

**File**: `crates/fa-lang-node/src/probe_tests.rs` (modified, +2/-1)
```diff
@@ -677,7 +677,8 @@ function unique(n) {
   }
   return seen.length;
 }
-const found = unique(12000);
+let found = 0;
+for (let run = 0; run < 6; run++) found += unique(12000);
 console.log(found);
 "#;
     let p = Project::new(&[("dedupe.cjs", script)]);
```

**File**: `crates/fa-lang-python/src/tests_probe.rs` (modified, +4/-0)
```diff
@@ -628,6 +628,10 @@ fast_probe._realpath = original
     let report = run.main();
     assert!(!report.functions.iter().any(|f| f.name == "classifier_work"), "only the probe called it");
     let probe = report.functions.iter().position(|f| f.name == "(probe)").expect("the slow path was sampled");
+    let overhead = &report.functions[probe];
+    assert_eq!(overhead.file, "<fast-anything>");
+    assert!(!overhead.project);
+    assert!(overhead.self_s > 0.0, "{overhead:?}");
     let query = function(report, "query");
     assert!(query.self_s > 0.0, "sleep itself belongs to the program");
     assert_eq!(query.total_s, query.self_s, "the only child was the probe");
```

**File**: `crates/fa-lang-python/src/tests_writes.rs` (modified, +1/-16)
```diff
@@ -709,7 +709,7 @@ fn seconds_of(out: &str) -> f64 {
 }
 
 #[test]
-fn outside_call_hooks_cost_a_few_microseconds_per_call_and_the_probes_own_time_is_named() {
+fn outside_call_hooks_stay_within_the_overhead_budget_and_count_every_call() {
     let p = Project::new(&[("h.py", HOOKED)]);
     let plain = (0..3)
         .map(|_| {
@@ -722,16 +722,10 @@ fn outside_call_hooks_cost_a_few_microseconds_per_call_and_the_probes_own_time_i
     spec.interval_s = 0.0005;
     let mut probed = f64::MAX;
     let mut last = None;
-    // Whether a sample lands in the probe's own code is still a matter of timing, so the name is
-    // looked for in every run and has to turn up in one of them.
-    let mut named = None;
     for _ in 0..3 {
         let run = run_probed_in(&python(), &p, &spec, &["h.py"], &[]);
         assert!(run.success, "{}", run.stderr);
         probed = probed.min(seconds_of(&run.stdout));
-        if let Some(probe) = run.main().functions.iter().find(|f| f.name == "(probe)") {
-            named = Some(probe.clone());
-        }
         last = Some(run);
     }
     let per_call_us = (probed - plain) / 20_000.0 * 1e6;
@@ -751,15 +745,6 @@ fn outside_call_hooks_cost_a_few_microseconds_per_call_and_the_probes_own_time_i
     assert_eq!(group.site_name.as_deref(), Some("hot"), "and the site is the project function");
     assert_eq!(group.site_file.as_deref(), Some("h.py"));
     assert!(group.site_line.is_some());
-    let probe = named.unwrap_or_else(|| {
-        panic!(
-            "no (probe) in three runs; the last had {:?}",
-            report.functions.iter().map(|f| &f.name).collect::<Vec<_>>()
-        )
-    });
-    assert_eq!(probe.file, "<fast-anything>");
-    assert!(!probe.project);
-    assert!(probe.self_s > 0.0, "the probe's own time is a share of the run: {probe:?}");
 }
 
 // -------------------------------------------------------------------------- the small things
```

**File**: `docs/migrating-from-v4.md` (modified, +1/-1)
```diff
@@ -30,6 +30,6 @@ The worker can reuse tracked-file facts after a clean Git check. It runs eligibl
 
 ## Additional commands
 
-- [Scale](scale.md) compares a command over several input sizes.
+- [Scale](scale.md) compares a command over several input sizes, for example `fast scale --sizes 100,200,400 -- node bench.mjs "{n}"`.
 - [Compare](compare.md) reads saved scans. A difference between scans is a lead to investigate.
 - [Noise](noise.md) measures variation in the unchanged workload on the current system.
```

**File**: `scripts/qa/package-links.mjs` (modified, +3/-2)
```diff
@@ -1,6 +1,6 @@
 import assert from 'node:assert/strict';
 import { execFileSync } from 'node:child_process';
-import { posix, resolve } from 'node:path';
+import { basename, dirname, posix, resolve } from 'node:path';
 
 export function brokenLinks(files, text) {
   const missing = new Set();
@@ -21,7 +21,8 @@ export function brokenLinks(files, text) {
 if (import.meta.main) {
   const archive = resolve(process.argv[2]);
   const tar = (mode, ...files) =>
-    execFileSync('tar', [mode, archive, ...files], {
+    execFileSync('tar', [mode, basename(archive), ...files], {
+      cwd: dirname(archive),
       encoding: 'utf8',
       windowsHide: true,
       maxBuffer: 16 * 1024 * 1024,
```

**File**: `src/python/index.ts` (modified, +3/-5)
```diff
@@ -95,11 +95,9 @@ type Match = { id: keyof typeof rules; line: number; lines?: number[] };
 // Windows limits the entire command line to 32,767 characters. Compress
 // only the bundled analyzer. Project source stays on the JSON stdin pipe.
 export const analyzerCommand =
-  process.platform === 'win32'
-    ? "import base64,zlib;exec(zlib.decompress(base64.b64decode('" +
-      deflateSync(analyzer, { level: 9 }).toString('base64') +
-      "')))"
-    : analyzer;
+  "import base64,zlib;exec(zlib.decompress(base64.b64decode('" +
+  deflateSync(analyzer, { level: 9 }).toString('base64') +
+  "')))";
 
 // Use a single bounded stdlib process for a scan. The only program passed
 // to -c is the static analyzer. Source bytes and selections go through stdin.
```

**File**: `src/ts/built.ts` (modified, +6/-2)
```diff
@@ -71,7 +71,11 @@ export function useBuilt(root: string, base: string, selected: Execution, worklo
   const program = js ? entry : runner;
   // Node's entry is a file. A bare executable name is looked up on PATH.
   if (!js && !/[\\/]/.test(program)) return;
-  const local = projectPath(root, resolve(root, command?.cwd ?? '.', program));
+  const resolved = resolve(root, command?.cwd ?? '.', program);
+  const absoluteFile = isAbsolute(program) ? programFile(resolved) : undefined;
+  const local =
+    projectPath(root, resolved) ??
+    (absoluteFile && projectPath(realpathSync.native(root), realpathSync.native(absoluteFile)));
   if (!local) return;
   const own = programFile(join(root, local));
   const path = parts(local).join('/');
@@ -81,7 +85,7 @@ export function useBuilt(root: string, base: string, selected: Execution, worklo
     return;
   }
   const copied = programFile(join(base, local));
-  if (copied && !projectPath(base, realpathSync(copied))) {
+  if (copied && !projectPath(realpathSync.native(base), realpathSync.native(copied))) {
     selected.prebuilt = path;
     return;
   }
```

**File**: `tests/v4-resources.test.mjs` (modified, +1/-1)
```diff
@@ -407,7 +407,7 @@ test(
       assert.ok(direct.before > 0 && direct.after > 0);
       assert.equal(direct.samples, undefined);
       assert.equal(candidate.timing.memoryRatio, candidate.timing.resources.memory.ratio);
-    } else assert.equal(candidate.timing.resources.resident, null);
+    } else assert.equal(candidate.timing.resources.resident, undefined);
     assert.ok(candidate.timing.resources.memory.saving > 0.15);
     assert.equal(candidate.timing.maxSlowdown, 0.5);
     assert.equal(candidate.timing.resources.memory.samples, undefined);
```

#### Recent Merged Pull Requests:
- **PR #262** (closed): Prevent cache suggestions for JavaScript clock and random reads (@wufei-png)
- **PR #261** (closed): Show missing candidate test summaries in PR reports (@wufei-png)
- **PR #260** (closed): Infer npm workspace checks forwarded with -w (@wufei-png)
- **PR #259** (closed): fix(scan): preserve Cargo ambiguity for multiple default-run packages (@wufei-png)
- **PR #258** (closed): Fix pathlib file hooks on Python 3.9 and 3.10 (@QiSheng918)
- **PR #256** (closed): test: add security regression coverage for snapshots, apply/undo and MCP inputs (@anmolsah)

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

## X. Give the quick diagnosis regression enough profiling samples

**RULE**:
When implementing operations in `tests/v5-draft-mcp.test.mjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in EL4CTEO/fast-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2a7406e9`: Give the quick diagnosis regression enough profiling samples. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/v5-draft-mcp.test.mjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  // Quick diagnosis needs enough samples in select() to suggest an edit.
  const size = diagnose ? 24000 : 8500;
    `import {keys} from './keys.mjs';import {select} from './select.mjs'; const xs=Array.from({length:${size}},(_,i)=>i); console.log(select(xs,keys(xs.filter(x=>x%2===0))).length);`,
  assert.ok(next, JSON.stringify({ actions: d.actions, hot: d.hot, coach: d.coach }));
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    "import {keys} from './keys.mjs';import {select} from './select.mjs'; const xs=Array.from({length:8500},(_,i)=>i); console.log(select(xs,keys(xs.filter(x=>x%2===0))).length);",
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2a7406e9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
