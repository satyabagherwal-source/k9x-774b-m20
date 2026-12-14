# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: el4cteo-fast-anything-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "el4cteo-fast-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T16:20:24.865Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-el4cteo-fast-anything-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [el4cteo-fast-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T16:20:24.865Z`  
> **Learning ID**: `LEARN-EVO-el4cteo-fast-anything-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from el4cteo-fast-anything-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/el4cteo-fast-anything-learnings.md`  
> **Source**: github ([https://github.com/EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything))  
> **Source Version**: `77167b98`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T16:19:59.067Z  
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
> **Harvest Timestamp**: 2026-12-14T16:19:59.061Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `EL4CTEO/fast-anything`
- **Description**: Fix the 5% that's slow. Give it the command that feels slow: it profiles the run, tries changes in a private copy and proves the time saved, with the diff and the memory cost. CLI, MCP server and plugin for coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 7557 stars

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
        assert!(back.usable() && !back.has_effects());
        let raised: Case =
            serde_json::from_str(r#"{"id":"r2","target":"a.py::f","raised":{"type":"ValueError","message":"no"}}"#)
                .unwrap();
        assert_eq!(raised.raised.unwrap().type_name, "ValueError");
    }

    #[test]
    fn a_case_knows_when_and_where_it_was_seen() {
        let case: Case =
            serde_json::from_str(r#"{"id":"t4","target":"a.py::f","at_ms":1700000000000,"origin":"test"}"#).unwrap();
        assert_eq!((case.origin, case.at_ms), (CaseOrigin::Test, 1_700_000_000_000));
        a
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
    /// A measured gain below this is not worth a change.
    pub min_gain: Fraction,
    /// Peak memory may grow by this much at most.
    pub max_memory_growth: Fraction,
    /// Generated cases per target function, on top of the recorded ones.
    pub fuzz: u32,
    /// Wrong versions of each target function the referee plants to check that its own cases can
    /// tell wrong from right; 0 turns the check off.
    pub planted_bugs: u32,
    /// Share of recorded calls the agent never sees.
    pub holdout: Fraction,
    pub case_timeout: Seconds,
    /// Fixed seed for generated cases and for the pinned world. Unset: one is derived from the
    ///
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
        let err: anyhow::Error = Fault::usage("no-config", "no fast.toml here").hint("run  fast-anything init").into();
        let err = Err::<(), _>(err).context("loading the project").unwrap_err();
        let fault = Fault::of(&err).expect("still there");
        assert_eq!((fault.code.as_str(), fault.exit.code()), ("no-config", 2));
        assert_eq!(fault.hint.as_deref(), Some("run  fast-anything init"));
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
        let (file, name) = id.rsplit_once("::")?;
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
        let (file, name) = id.rsplit_once("::")?;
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
        let mut out = Vec::new();
        for (f, s) in self.symbols() {
            for c in s.calls.iter().filter(|c| c.resolved.as_deref() == So
```

### Core Architecture Module: `crates/fa-core/src/lang.rs`
```
//! The languages the v2 engine understands in depth. Everything else is still reachable through
//! `fast-anything classic` (the 1.x pipeline), which has its own, wider list.

use serde::{Deserialize, Serialize};

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, PartialOrd, Ord, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum Language {
    Python,
    JavaScript,
    TypeScript,
}

impl Language {
    pub const ALL: [Language; 3] = [Language::Python, Language::JavaScript, Language::TypeScript];

    /// The language of a source file, by extension. `None` for anything the engine doesn't index.
    pub fn from_path(path: &str) -> Option<Language> {
        let ext = path.rsplit('.').next()?.to_ascii_lowercase();
        Some(match ext.as_str() {
            "py" | "pyi" => Language::Python,
            "js" | "mjs" | "cjs" | "jsx" => Language::JavaScript,
            "ts" | "mts" | "cts" | "tsx" => Language::TypeScript,
            _ => return None,
        })
    }

    pub const fn label(self) -> &'static str {
        match self {
            Language::Python => "Python",
            Language::JavaScript => "JavaScript",
            Language::TypeScript => "TypeScript",
        }
    }

    /// The adapter that runs it: JavaScript and TypeScript share the Node.js one.
    pub const fn adapter(self) -> &'static str {
        match self {
            Language::Python => "python",
            Language::JavaScript | Language::TypeScript => "node",
        }
    }

    /// The Markdown code-fence name.
    pub const fn fence(self) -> &'static str {
        match self {
            Language::Python => "python",
            Language::JavaScript => "js",
            Language::TypeScript => "ts",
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
            serde_json::to_string(&Origin::Library("lodash".into())).unwrap(),
            r#"{"kind":"library","name":"lodash"}"#
        );
    }
}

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
- **Issue #224** (2026-12-12): **powershell: forward only bound parameters in wrapper shims**
  *Symptoms*: Fixes #223  ## Summary  Previously, `Shim.Build` (`src/powershell/Bridge.cs`) forwarded every declared parameter by name (`-Param:$Param`) when invoking the wrapped PowerShell function in `profile`, `record` (both the `Rec.Inside` shortcut and the recorded call), and `port` fallback (`Port.Original`) modes. Omitted optional parameters were passed with their default or uninitialized values (such as `""` for `[string]`), triggering `ParameterBindingValidationException` on validation attributes like `[ValidateSet(...)]`, `[ValidateNotNullOrEmpty()]`, and `[ValidateRange(...)]`, while also breaking `$PSBoundParameters.ContainsKey(...)` and original-scope default evaluation.  ## Changes  - **`src/powershell/Bridge.cs`** (`Shim.Build`, `HasCmdletBinding`):   - Replaced explicit `-Name:$Name` forwarding with `@PSBoundParameters` for advanced functions (those with `[CmdletBinding]` or `[Parameter]` attributes) and `@PSBoundParameters @args` for simple functions.   - Guarded `@args` with `HasCmdletBinding` because PowerShell does not create a function-local `$args` in advanced functions—unconditionally splatting `@args` there would dynamically resolve to the caller or script's `$args` and leak script arguments into optional parameters.   - Kept the positional `list` passed to `Rec.Begin`, `Rec.End`, and `Port.Call` unchanged. - **`src/powershell.rs`**:   - Updated the `Shim::Build` assertion in `the_bridge_speaks_json_and_wrappers_keep_the_callers_view` and covered `port`, `profile`, 

- **Issue #223** (2026-12-12): **PowerShell wrapper passes unbound parameters to the original, breaking [ValidateSet] (and other validation) on optional params**
  *Symptoms*: ## Summary  When profiling (and recording) a PowerShell app, the wrapper built by `Shim.Build` (`src/powershell/Bridge.cs`) re-declares the original function's `param()` block and then calls the original passing **every** parameter by name (`-Name:$Name -Status:$Status ...`), including parameters the caller never bound.  An unbound optional `[string]` parameter arrives in the wrapper as `""`, and is then passed explicitly to the original. If that parameter has a validation attribute (`[ValidateSet(...)]`, `[ValidatePattern(...)]`, `[ValidateNotNullOrEmpty()]`, `[ValidateRange(...)]`...), binding fails with `ParameterBindingValidationException`, even though the same call works without fast-anything.  Under `fast_scan` the app usually catches the exception and calls the same function again from its `catch`, which fails the same way, so the run ends early. The profile comes back truncated, and `notes` is empty, so nothing tells you why.  ## Reproduction (no fast-anything needed)  This mimics what the generated wrapper does:  ```powershell function Orig {     param([Parameter(Mandatory)][string]$Name, [ValidateSet('ok','fail','n/a')][string]$Status)     "orig ok: Status=[$Status]" } # what Shim.Build generates today: every parameter passed by name function WrapLikeShim {     param([Parameter(Mandatory)][string]$Name, [ValidateSet('ok','fail','n/a')][string]$Status)     & ${function:Orig} -Name:$Name -Status:$Status } # forwarding only what was bound function WrapWithBound {     p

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

### Incident Patch 1: `a6e5e5fd` (2026-12-12)
**Commit Message**: Fix what the first CI run found on macOS and on Python 3.14

- Node: a project reached through a linked folder (the macOS temporary
  folder) is the project by both spellings, so its own file writes are
  listed.
- Node harness: a call that answered and crashed right after keeps its
  answer. The crash is told when the worker has ended, after its posted
  answers were delivered.
- Node profile: a total is never a hair under the self time.
- Tests: no local time in the first days of 1970, UTF-8 output for a
  non-ASCII path, and a looser probe overhead bound on shared CI
  machines. The Rust suite no longer stops at the first failing crate.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `crates/fa-lang-node/rt/closed.cjs` (modified, +15/-3)
```diff
@@ -60,7 +60,18 @@ function pathText(value) {
 
 /** Tells which folder is the project's: it is never a temporary place, even when it sits under the temporary folder (a checkout in /tmp). */
 function setRoot(root) {
-  state.root = root ? fold(path.resolve(String(root))) : null;
+  state.root = null;
+  if (!root) return;
+  // Both spellings count: on macOS the temporary folder is reached through a link (/var is /private/var),
+  // and a program names its files by the resolved one.
+  const written = path.resolve(String(root));
+  state.root = [fold(written)];
+  try {
+    const real = fold(fs.realpathSync.native(written));
+    if (real !== state.root[0]) state.root.push(real);
+  } catch {
+    // a root that is not there is only known by its name
+  }
 }
 
 const inside = (candidate, base) => candidate === base || candidate.startsWith(base.endsWith(path.sep) ? base : base + path.sep);
@@ -71,14 +82,15 @@ function isTemp(target) {
   if (text === null) return true;
   if (state.temp.length === 0) state.temp = tempFolders();
   const abs = fold(path.resolve(text));
-  if (state.root !== null && inside(abs, state.root)) return false;
+  const ours = (candidate) => state.root !== null && state.root.some((root) => inside(candidate, root));
+  if (ours(abs)) return false;
   let real = abs;
   try {
     real = fold(fs.realpathSync.native(path.dirname(path.resolve(text))) + path.sep + path.basename(abs));
   } catch {
     // the folder does not exist: the written name is judged as it stands
   }
-  if (state.root !== null && inside(real, state.root)) return false;
+  if (ours(real)) return false;
   return state.temp.some((base) => [abs, real].some((candidate) => inside(candidate, base)));
 }
 
```

**File**: `crates/fa-lang-node/rt/harness.mjs` (modified, +10/-2)
```diff
@@ -82,8 +82,16 @@ async function supervise() {
         done.resolve({ crashed: text });
       } else stderrWrite(`fast-anything harness: the code under test stopped after its last answer: ${text}\n`);
     };
-    mine.on("error", (error) => gone(error && error.message ? error.message : String(error)));
-    mine.on("exit", (code) => gone(`the code under test ended the process (exit code ${code})`));
+    // An uncaught error ends the worker and 'exit' follows it. Whoever waits is told at 'exit': by then every
+    // answer the worker had already posted has been delivered, so a call that answered and crashed right after
+    // keeps its answer. Told at 'error', it could lose it: the two arrive on different ports, in either order.
+    let crash = null;
+    mine.on("error", (error) => {
+      if (mine !== worker) return;
+      dead = true;
+      if (crash === null) crash = error && error.message ? error.message : String(error);
+    });
+    mine.on("exit", (code) => gone(crash !== null ? crash : `the code under test ended the process (exit code ${code})`));
   }
 
   /** Sends one request to the worker; resolves with its reply, or says it timed out or crashed. */
```

**File**: `crates/fa-lang-node/rt/probe.cjs` (modified, +2/-0)
```diff
@@ -336,6 +336,8 @@ function start() {
       }
     }
 
+    // The two are sums of the same samples taken in a different order: rounding may leave the total a hair under.
+    for (const f of funcs) if (f.total_s < f.self_s) f.total_s = f.self_s;
     into.functions = funcs;
     into.edges = [...edgeTotals.entries()].map(([k, total]) => ({ caller: Math.floor(k / 1e7), callee: k % 1e7, total_s: total, calls: null }));
     const maxStacks = Math.max(1, spec.max_stacks | 0 || 2000);
```

**File**: `crates/fa-lang-node/src/node_tests.rs` (modified, +5/-2)
```diff
@@ -763,7 +763,9 @@ console.log(JSON.stringify({ ms, r }));
         "probe overhead on CPU-bound code: {:.1}% (best of 5: {plain:.0} ms plain, {probed:.0} ms with the probe)",
         overhead * 100.0
     );
-    assert!(overhead < 0.10, "the probe slowed the program by {:.1}%", overhead * 100.0);
+    // A shared CI machine runs other tests on the same few cores: the bound there is only against a gross cost.
+    let limit = if std::env::var_os("CI").is_some() { 0.25 } else { 0.10 };
+    assert!(overhead < limit, "the probe slowed the program by {:.1}%", overhead * 100.0);
 }
 
 #[test]
@@ -2092,7 +2094,8 @@ module.exports = { add, lateThrow, floating, exitsLater };
         assert!(started.elapsed() < Duration::from_secs(4), "{name}: the call waited for a worker that was gone");
         // and a load after a crash is served too (it used to hang)
         let bad = h.load("lib.js", name);
-        assert_eq!(h.call(bad, input(vec![])).result, Some(json!(want)));
+        let again = h.call(bad, input(vec![]));
+        assert_eq!(again.result, Some(json!(want)), "{name} answers in the fresh worker too: {again:?}");
         std::thread::sleep(Duration::from_millis(400));
         let other = h.load("other.js", "id");
         assert_eq!(h.call(other, input(vec![json!(7)])).result, Some(json!(7)), "{name}");
```

**File**: `crates/fa-lang-python/src/tests_pin.rs` (modified, +4/-2)
```diff
@@ -253,8 +253,10 @@ fn a_module_level_clock_read_equals_the_session_pin() {
     assert_eq!(out["naive"], json!(1_700_000_000.0), "STARTED = datetime.now() ran at import time, after the pin");
     assert_eq!(out["utc"], json!(1_700_000_000.0));
     assert_eq!(out["time"], json!(1_700_000_000.0));
-    let mut other = session(&p, 5_000_000, 7);
-    assert_eq!(fields(&run(&mut other, "started"))["naive"], json!(5_000.0), "another pin, another instant");
+    // Not an instant in the first days of 1970: before Python 3.15, Windows cannot turn a local
+    // time that early into a timestamp.
+    let mut other = session(&p, 500_000_000_000, 7);
+    assert_eq!(fields(&run(&mut other, "started"))["naive"], json!(500_000_000.0), "another pin, another instant");
     // import-time randomness is the seed's too: the same in two processes
     let mut again = session(&p, CLOCK_MS, 7);
     assert_eq!(fields(&run(&mut again, "started"))["rand"], out["rand"]);
```

**File**: `crates/fa-lang-python/src/tests_writes.rs` (modified, +1/-0)
```diff
@@ -246,6 +246,7 @@ say(removed=digest("removed"))
 fn a_file_outside_the_project_is_listed_by_its_absolute_path() {
     let script = r#"
 import os, sys
+sys.stdout.reconfigure(encoding="utf-8")  # the folder name is not ASCII, and the console's code page may not be UTF-8
 outside = sys.argv[1]
 with open(os.path.join(outside, "abs.txt"), "w") as f:
     f.write("x")
```

**File**: `package.json` (modified, +1/-1)
```diff
@@ -61,7 +61,7 @@
     "benchmark:repos": "node scripts/qa/corpus/run.mjs",
     "fmt": "prettier --write src tests scripts",
     "prepack": "npm run build",
-    "test:rust": "cargo test --locked --workspace -- --test-threads=3",
+    "test:rust": "cargo test --locked --workspace --no-fail-fast -- --test-threads=3",
     "start": "node dist/cli.js"
   },
   "dependencies": {
```

---

### Incident Patch 2: `aa0fbdde` (2026-12-12)
**Commit Message**: Make the suite pass on the CI machines

- CI installs JDK 25 for the Java and Kotlin adapter tests and runs
  Python in UTF-8 mode, as Python 3.15 does by default.
- The test servers skip the reverse name lookup that takes half a
  minute on a macOS runner.
- The share test gives its 20 ms run three tries.
- The app tests run even when the Rust suite failed.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `.github/workflows/ci.yml` (modified, +11/-1)
```diff
@@ -2,6 +2,9 @@ name: ci
 on: [push, pull_request]
 permissions:
   contents: read
+env:
+  # The test helpers print accented text. Python before 3.15 writes it in the console's code page on Windows.
+  PYTHONUTF8: "1"
 jobs:
   verify:
     runs-on: ${{ matrix.os }}
@@ -18,11 +21,18 @@ jobs:
       - uses: actions/setup-python@v5
         with:
           python-version: "3.14"
+      # The Java and Kotlin adapter tests need a current JDK with jfr. The runner's default is older.
+      - uses: actions/setup-java@v4
+        with:
+          distribution: temurin
+          java-version: "25"
       - uses: dtolnay/rust-toolchain@stable
       - run: npm ci
       - run: npm run build
       - run: npm run test:rust
-      - run: npm test
+      # still run when the Rust suite failed: one round then shows every failure
+      - if: ${{ !cancelled() }}
+        run: npm test
       - run: npm pack --ignore-scripts
   # package.json accepts Node 24.14. Keep that promise tested.
   oldest-node:
```

**File**: `.github/workflows/release.yml` (modified, +12/-1)
```diff
@@ -8,6 +8,10 @@ on:
 permissions:
   contents: read
 
+env:
+  # The test helpers print accented text. Python before 3.15 writes it in the console's code page on Windows.
+  PYTHONUTF8: "1"
+
 jobs:
   # The full suite on every system. A tag publishes nothing unless all three pass.
   test:
@@ -25,11 +29,18 @@ jobs:
       - uses: actions/setup-python@v5
         with:
           python-version: "3.14"
+      # The Java and Kotlin adapter tests need a current JDK with jfr. The runner's default is older.
+      - uses: actions/setup-java@v4
+        with:
+          distribution: temurin
+          java-version: "25"
       - uses: dtolnay/rust-toolchain@stable
       - run: npm ci
       - run: npm run build
       - run: npm run test:rust
-      - run: npm test
+      # still run when the Rust suite failed: one round then shows every failure
+      - if: ${{ !cancelled() }}
+        run: npm test
 
   build:
     strategy:
```

**File**: `crates/fa-lang-python/src/tests_probe.rs` (modified, +20/-13)
```diff
@@ -123,29 +123,36 @@ main(int(sys.argv[1]))
 fn shares_follow_the_real_cost_on_short_runs_and_long_ones() {
     // True shares are 60 / 30 / 10 of the loop work. A sampler that is late for its first look, or that
     // only runs at the GIL's pace, reports a tenth of the run or puts everything on one function.
-    for rounds in ["6", "60"] {
+    let shares = |rounds: &str| {
         let project = Project::new(&[("shares.py", SHARES)]);
         let mut spec = project.spec(ProbeMode::Profile);
         spec.interval_s = 0.002;
         let run = run_probed(&project, &spec, &["shares.py", rounds]);
         assert!(run.success, "{}", run.stderr);
         let report = run.main();
         let total: f64 = report.functions.iter().map(|f| f.self_s).sum();
-        assert!(total > 0.5 * report.wall_s, "rounds {rounds}: {total} of {} seen", report.wall_s);
         let share = |name: &str| {
             report.functions.iter().find(|f| f.project && f.name == name).map_or(0.0, |f| f.self_s) / total
         };
-        // c is 10% of a run that may last 20 ms: it can fall between two samples.
-        let (a, b, c) = (share("a"), share("b"), share("c"));
-        if rounds == "60" {
-            assert!(a > b && b > c, "rounds {rounds}: the order is a, b, c: {a:.2} {b:.2} {c:.2}");
-            assert!((0.40..0.85).contains(&a), "rounds {rounds}: a is about 60%: {a:.2}");
-            assert!(b > 0.10, "rounds {rounds}: b is about 30%: {b:.2}");
-        } else {
-            // A run of a few tens of milliseconds has only a few samples: the biggest is still biggest.
-            assert!(a > c && a + b > 0.6, "rounds {rounds}: {a:.2} {b:.2} {c:.2}");
-        }
-    }
+        (total, report.wall_s, share("a"), share("b"), share("c"))
+    };
+
+    let (total, wall, a, b, c) = shares("60");
+    assert!(total > 0.5 * wall, "rounds 60: {total} of {wall} seen");
+    assert!(a > b && b > c, "rounds 60: the order is a, b, c: {a:.2} {b:.2} {c:.2}");
+    assert!((0.40..0.85).contains(&a), "rounds 60: a is about 60%: {a:.2}");
+    assert!(b > 0.10, "rounds 60: b is about 30%: {b:.2}");
+
+    // A run of a few tens of milliseconds has only a few samples: the biggest is still biggest, and c
+    // (10% of it) can fall between two samples. On a busy machine the sampler's thread may get its
+    // first turn after the run is nearly over, so the short run has three tries.
+    let mut seen = Vec::new();
+    let held = (0..3).any(|_| {
+        let (total, wall, a, b, c) = shares("6");
+        seen.push(format!("{a:.2} {b:.2} {c:.2} ({total:.3} of {wall:.3} s)"));
+        total > 0.5 * wall && a > c && a + b > 0.6
+    });
+    assert!(held, "rounds 6, three tries: {seen:?}");
 }
 
 #[test]
```

**File**: `crates/fa-lang-python/src/tests_writes.rs` (modified, +3/-1)
```diff
@@ -502,7 +502,9 @@ fn a_seed_applies_in_every_mode() {
 // --------------------------------------------------------------------------------- stop file
 
 const SERVER: &str = r#"
-import http.server, subprocess, sys, threading, time
+import http.server, socket, subprocess, sys, threading, time
+
+socket.getfqdn = lambda name="": name  # HTTPServer looks its own name up: half a minute on some machines
 
 def work(n):
     return n + 1
```

**File**: `crates/fa-measure/src/testkit.rs` (modified, +2/-1)
```diff
@@ -300,8 +300,9 @@ pub fn listening(port: u16) -> bool {
 /// prints `READY on <port>`, answers every GET with 200 (404 for `/missing`) and notes each path
 /// in `hits.txt`.
 pub const SERVER_PY: &str = r#"
-import sys, time
+import socket, sys, time
 from http.server import BaseHTTPRequestHandler, HTTPServer
+socket.getfqdn = lambda name="": name  # HTTPServer looks its own name up: half a minute on some machines
 port = int(sys.argv[1])
 delay = float(sys.argv[2]) if len(sys.argv) > 2 else 0.0
 class Handler(BaseHTTPRequestHandler):
```

---

### Incident Patch 3: `77167b98` (2026-12-13)
**Commit Message**: Attach the prebuilt programs to the GitHub release

One archive for each system and a checksum file, as 1.x releases had.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `.github/workflows/release.yml` (modified, +16/-0)
```diff
@@ -141,9 +141,25 @@ jobs:
           version="${GITHUB_REF_NAME#v}"
           tr -d '\r' < CHANGELOG.md | awk -v v="## $version" '$0==v{on=1;next} /^## /{on=0} on' > notes.md
           test -s notes.md || { echo "::error::CHANGELOG.md has no notes under '## $version'"; exit 1; }
+      - uses: actions/download-artifact@v4
+        with:
+          pattern: bin-*
+          path: release-bin
+      - name: one archive of the prebuilt programs for each system
+        run: |
+          mkdir out
+          for dir in release-bin/bin-*; do
+            target="${dir#release-bin/bin-}"
+            case "$target" in
+              *windows*) (cd "$dir" && zip -q "$GITHUB_WORKSPACE/out/fast-anything-$target.zip" fa-worker.exe fa-profiler.exe) ;;
+              *) tar --mode=755 --owner=0 --group=0 --numeric-owner -C "$dir" -czf "out/fast-anything-$target.tar.gz" fa-worker fa-profiler ;;
+            esac
+          done
+          (cd out && sha256sum fast-anything-* > SHA256SUMS.txt)
       - uses: softprops/action-gh-release@v2
         with:
           body_path: notes.md
+          files: out/*
 
   npm:
     if: startsWith(github.ref, 'refs/tags/')
```

#### Recent Merged Pull Requests:
- **PR #224** (closed): powershell: forward only bound parameters in wrapper shims (@wasabihu)
- **PR #220** (closed): fix(scaffold): emit valid JSON for numeric and string default literals (@brixtonpham)
- **PR #218** (closed): docs: map a Python port from the CLI to the replay check (@RubberDuck-OpenSourceTeam)
- **PR #217** (2026-12-09): report: escape pipes in function IDs in Markdown tables (@leninworld)
- **PR #215** (2026-12-07): scan: judge 'port it' by own time, and --keep-failed keeps a failing run's profile (@nasif-naseef)
- **PR #213** (2026-12-07): Python: warn the port brief about str.split()'s extra whitespace and round()'s ties-to-even (@aidless)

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

## X. what the first CI run found on macOS and on Python 3.14

**RULE**:
When implementing operations in `crates/fa-lang-node/rt/closed.cjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in EL4CTEO/fast-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a6e5e5fd`: what the first CI run found on macOS and on Python 3.14. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/fa-lang-node/rt/closed.cjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  state.root = null;
  if (!root) return;
  // Both spellings count: on macOS the temporary folder is reached through a link (/var is /private/var),
  // and a program names its files by the resolved one.
  const written = path.resolve(String(root));
  state.root = [fold(written)];
  try {
    const real = fold(fs.realpathSync.native(written));
    if (real !== state.root[0]) state.root.push(real);
  } catch {
    // a root that is not there is only known by its name
  }
  const ours = (candidate) => state.root !== null && state.root.some((root) => inside(candidate, root));
  if (ours(abs)) return false;
  if (ours(real)) return false;
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  state.root = root ? fold(path.resolve(String(root))) : null;
  if (state.root !== null && inside(abs, state.root)) return false;
  if (state.root !== null && inside(real, state.root)) return false;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a6e5e5fd` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
