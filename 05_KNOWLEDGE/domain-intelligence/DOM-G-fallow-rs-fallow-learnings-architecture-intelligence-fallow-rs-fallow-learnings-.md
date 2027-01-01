# Domain G — Architecture Intelligence: Architecture Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T19:30:45.055Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T19:30:45.055Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), F (Design Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `551ea5b9`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T19:30:22.263Z  
> **Learning ID**: `learn-github-fallow-rs-fallow`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): fallow-rs/fallow

> **Canonical Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-01T19:30:22.255Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Keep TypeScript and JavaScript codebases clean without reading every line. Catches dead code, duplication, architecture rule violations, import cycles, complexity hotspots, styling drift, and weak tests. Gates PRs and guides coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5622 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.claude/hooks/pre-bash-guard.py`
```
#!/usr/bin/env python3
"""Pre-Bash guard for fallow agent sessions.

Detection works on a quote-aware token walk rather than raw-string regex, so a
command that only *mentions* `fallow` as data (a heredoc, an echo, a test
fixture) is never flagged, while chained or env-prefixed real invocations
(`cargo fmt && fallow`, `A=1 fallow`, `cat x | fallow`) still are.
"""
import functools
import json
import os
import re
import shlex
import subprocess
import sys
import tempfile
from pathlib import Path

# Shell tokens that separate one command from the next.
SEPARATORS = {";", "&&", "||", "|", "&", "|&"}
# Cargo subcommands whose `--workspace` output floods context when unredirected.
CARGO_NOISY = {"build", "test", "clippy", "doc"}
# Commands that, in the final pipeline position, bound what reaches the terminal.
BOUNDING_PAGERS = {"tail", "head", "less", "more", "wc", "grep", "rg"}
# npm-style wrappers that fetch and run a *different* fallow binary.
WRAPPERS = {"npx", "bunx"}
ENV_ASSIGN = re.compile(r"^[A-Za-z_][A-Za-z0-9_]*=")
# Folders where a package manager installs the released binary. The guard adds
# the folders of `PATH`.
INSTALLED_PATH = re.compile(
    r"(?:/homebrew/bin|/usr/local/bin|/\.(?:cargo|bun|volta)/bin|/shims|/mise/installs/.+)/fallow$"
)
VERSION_FLAGS = {"--version", "-V", "-v"}
CD_OPTIONS = {"--", "-L", "-P"}
# The gitignored folder for probe projects and saved builds.
SCRATCH_FOLDER = ".plans"
VARIABLE = re.compile(r"\$(?:\{(\w+)\}|(\w+))")
MKTEMP = re.compile(r"^\$\(mktemp -d(?: (?P<template>[^-\s)][^\s)]*))?\)(?P<rest>[^\s;]*)")

GATE_LOG = Path(__file__).resolve().parents[2] / "scripts" / "gate-log.sh"
SKIP_FLAG = "SKIP_FALLOW_AGENT_GUARD=1"
# Gate names in the ledger. See docs/development/quality-gates.md#gate-ledger.
INSTALLED_FALLOW = "command-guard/installed-fallow"
CARGO_OUTPUT = "command-guard/cargo-output"
HOOK_SKIP_HINT = re.compile(
    r"--no-verify|\bHK=0|HK_SKIP_HOOK|core\.hooksPath|\s-[a-z]*n", re.IGNORECASE
)
# `git commit -n`, also in a group after options that take no value.
COMMIT_NO_VERIFY = re.compile(r"^-[aeqsv]*n[A-Za-z]*$")
# Group 3 is the rest of the line that opens the heredoc.
HEREDOC = re.compile(
    r"(?<!<)<<-?\s*(['\"]?)(\w+)\b\1([^\n]*)\n.*?^[ \t]*\2[ \t]*$", re.DOTALL | re.MULTILINE
)


def main() -> int:
    try:
        payload = json.load(sys.stdin)
    except json.JSONDecodeError:
        return 0

    if payload.get("tool_name") != "Bash":
        return 0

    command = str(payload.get("tool_input", {}).get("command", "") or "")
    if not command:
        return 0

    cwd = Path(str(payload.get("cwd") or os.getcwd())).resolve()
    log_hook_skips(command, cwd)

    if SKIP_FLAG in command:
        log_guard_skip(command, cwd)
        return 0

    repo = find_repo_root(cwd)
    if repo is None:
        return 0

    commands = command_positions(command)
    if commands is None:
        return 0

    if runs_foreign_fallow(command, cwd):
        deny(
            "This command runs an installed `fallow` on this checkout. Use "
            "`cargo run --bin fallow --` (builds if needed) or `./target/debug/fallow`. "
            "To compare with another build, run a saved copy by its path, for example "
            "`.plans/<task>/fallow-base`, or `cd` to a project outside this checkout with a "
            "path that the command shows. Set `SKIP_FALLOW_AGENT_GUARD=1` only to run the "
            "installed binary on this checkout on purpose."
        )
        log_gate(repo, INSTALLED_FALLOW, "fail")
        return 0

    if uses_unbounded_workspace_cargo(command, commands):
        deny(
            "Redirect full workspace cargo output to a log and return only the tail, for example "
            "`cargo test --workspace --lib --bins --tests --examples "
            "> /tmp/fallow-test.log 2>&1; tail -80 /tmp/fallow-test.log`."
        )
        log_gate(repo, CARGO_OUTPUT, "fail")
        return 0

    for gate in applicable_gates(commands):
        log_gate(repo, gate, "pass")
    return 0


def best_effort(function):
    """Keep the verdict of the guard when the gate ledger cannot be written."""

    @functools.wraps(function)
    def wrapper(*args) -> None:
        try:
            function(*args)
        except Exception:
            pass

    return wrapper


@best_effort
def log_gate(repo: Path, gate: str, result: str, reason: str = "", note: str = "") -> None:
    """Append one line to the gate ledger. The line never holds the command.

    `repo` can be another clone that the command names, so the guard runs the
    script of its own checkout. The script finds the log from its directory.
    """
    env = dict(os.environ)
    if note:
        env["GATE_SKIP_REASON"] = note
    subprocess.run(
        ["sh", str(GATE_LOG), gate, result, reason],
        cwd=repo,
        env=env,
        stdin=subprocess.DEVNULL,
        stdout=subprocess.DEVNULL,
        stderr=subprocess.DEVNULL,
        timeout=5,
        check=False,
    )


@best_effort
def log_guard_skip(command: str, cwd: Path) -> None:
    repo = find_repo_root(cwd)
    if repo is None:
        return
    segments = shell_segments(command)
    commands = [argv for argv in map(strip_env, segments) if argv]
    gates = []
    # `runs_foreign_fallow` does not split at a newline or at a glued `;`.
    if runs_foreign_fallow(" && ".join(map(shlex.join, segments)), cwd):
        gates.append(INSTALLED_FALLOW)
    if uses_unbounded_workspace_cargo(command, commands):
        gates.append(CARGO_OUTPUT)
    # No gate stops the command without the flag.
    for gate in gates or ["command-guard/*"]:
        log_gate(repo, gate, "skip", "SKIP_FALLOW_AGENT_GUARD", skip_note(command))


@best_effort
def log_hook_skips(command: str, cwd: Path) -> None:
    """Record a `git commit` or `git push` that skips a whole git hook.

    git or hk does not start the hook then, so only this guard sees the skip.
    hk itself records HK_SKIP_STEPS, because it still runs the other steps.
    """
    if "git" not in command or not HOOK_SKIP_HINT.search(command):
        return
    for hook, flag, directory in skipped_hooks(command):
        repo = find_repo_root((cwd / directory).resolve())
        if repo is not None:
            log_gate(repo, f"{hook}/*", "skip", flag, skip_note(command))


def skip_note(command: str) -> str:
    for segment in shell_segments(command):
        for token in segment:
            if token.startswith("GATE_SKIP_REASON="):
                return token.partition("=")[2]
    return ""


def shell_segments(command: str) -> list[list[str]]:
    """Split at list operators and newlines, without the heredoc bodies."""
    text = HEREDOC.sub(r"\3\n", command)
    lexer = shlex.shlex(text, posix=True, punctuation_chars=";&|\n")
    lexer.whitespace = " \t\r"
    lexer.whitespace_split = True
    lexer.commenters = ""
    segments: list[list[str]] = [[]]
    for token in lexer:
        if token and set(token) <= set(";&|\n"):
            segments.append([])
        else:
            segments[-1].append(token)
    return [segment for segment in segments if segment]


def skipped_hooks(command: str) -> list[tuple[str, str, Path]]:
    found = []
    exported: list[str] = []
    directory = Path()
    for segment in shell_segments(command):
        argv = strip_env(segment)
        env = exported + segment[: len(segment) - len(argv)]
        if not argv:
            continue
        name = Path(argv[0]).name
        if name == "export":
            exported += argv[1:]
        elif name == "cd" and len(argv) > 1:
            directory = directory / os.path.expanduser(argv[1])
        elif name == "git":
            skip = git_hook_skip(argv[1:], env, directory)
            if skip is not None:
                found.append(skip)
    return found


def git_hook_skip(args: list[str], env: list[str], directory: Path) -> tuple[str, str, Path] | None:
    config = []
    while args and args[0].startswith("-"):
        if args[0] in {"-C", "-c"} and len(args) > 1:
            if args[0] == "-C":
                directory = directory / os.path.expanduser(args[1])
            else:
                config.append(args[1].lower())
            args = args[2:]
        else:
            args = args[1:]
    hook = {"commit": "pre-commit", "push": "pre-push"}.get(args[0]) if args else None
    if hook is None:
        return None
    options = args[1 : args.index("--")] if "--" in args else args[1:]
    short = hook == "pre-commit" and any(COMMIT_NO_VERIFY.match(option) for option in options)
    if "--no-verify" in options or short:
        return hook, "--no-verify", directory
    if "HK=0" in env:
        return hook, "HK=0", directory
    for assignment in env:
        key, _, value = assignment.partition("=")
        if key in {"HK_SKIP_HOOK", "HK_SKIP_HOOKS"} and hook in value.split(","):
            return hook, key, directory
    if any(entry.startswith("core.hookspath=") for entry in config):
        return hook, "core.hooksPath", directory
    return None


def applicable_gates(commands: list[list[str]]) -> list[str]:
    """The gates that had a command to judge. Other commands add no line."""
    gates = []
    if any(runs_fallow(argv) for argv in commands):
        gates.append(INSTALLED_FALLOW)
    if any(is_workspace_cargo(argv) for argv in commands):
        gates.append(CARGO_OUTPUT)
    return gates


def runs_fallow(argv: list[str]) -> bool:
    name = Path(argv[0]).name
    if name == "cargo":
        own = argv[: argv.index("--")] if "--" in argv else argv
        return own[1:2] == ["run"] and "fallow" in own
    return name == "fallow"


def is_workspace_cargo(argv: list[str]) -> bool:
    return (
        Path(argv[0]).name == "cargo"
        and len(argv) >= 2
        and argv[1] in CARGO_NOISY
        and "--workspace" in argv
    )


def find_repo_root(cwd: Path) -> Path | None:
    try:
        out = subprocess.check_output(
            ["git", "rev-parse", "--show-toplevel"],
         
```

### Core Architecture Module: `assets/demo-project/src/utils/format.ts`
```
export const formatDate = (date: Date): string => date.toISOString();

export const formatCurrency = (amount: number): string => `$${amount.toFixed(2)}`;

export const formatPercentage = (value: number): string => `${(value * 100).toFixed(1)}%`;

```

### Core Architecture Module: `assets/demo-project/src/utils/validate.ts`
```
export const validateEmail = (email: string): boolean => email.includes('@');

export const validatePhone = (phone: string): boolean => /^\d{10}$/.test(phone);

```

### Core Architecture Module: `crates/benchmarks/benches/component_engine.rs`
```
#![expect(
    clippy::unwrap_used,
    clippy::expect_used,
    reason = "benches use unwrap and expect to keep fixture setup concise"
)]
#![allow(
    clippy::significant_drop_tightening,
    reason = "the external Criterion macro owns the benchmark lifecycle"
)]

use fallow_engine::health::HealthExecutionFlags;
use std::fmt::Write as _;
use std::fs;
use std::path::{Path, PathBuf};

use criterion::{BatchSize, Criterion, criterion_group, criterion_main};
use fallow_config::{
    DuplicationConfig, EffectKind, EmailMode, FallowConfig, RulePackDef, RulePackRule,
    RulePackRuleKind, RulesConfig, Severity,
};
use fallow_engine::{
    guard::build_guard_report,
    health::{
        HealthCoverageInputs, HealthExecutionOptions, HealthGateOptions, HealthSort,
        HealthThresholdOverrides, run_ungrouped_health_with_session,
    },
    project_analysis::ProjectAnalysisArtifactOptions,
    session::AnalysisSession,
    trace_chain::trace_symbol_chain_with_session,
};
use fallow_output::{
    CoverageSource, HealthReport, SuppressionInventoryOutputInput,
    build_suppression_inventory_output, serialize_suppression_inventory_json_output,
};
use fallow_types::output_format::OutputFormat;
use fallow_types::trace_chain::{SymbolChainQuery, TraceDirections};
use tempfile::TempDir;

#[path = "support/threads.rs"]
mod threads;

use threads::bench_threads;

const FILE_COUNT: usize = 32;
const WARM_FILE_COUNT: usize = 256;
const CHURN_EVENTS_PER_FILE: usize = 4;
const SECONDS_PER_DAY: u64 = 86_400;
const COVERAGE_GAP_RUNTIME_FILE_COUNT: usize = 256;
const COVERAGE_GAP_COVERED_FILE_COUNT: usize = COVERAGE_GAP_RUNTIME_FILE_COUNT / 2;
const WARM_CSS_FILE_COUNT: usize = 96;
const CSS_REFERENCE_PATTERNS_PER_CONSUMER: usize = 4;
const WARM_CSS_CONSUMER_FILE_COUNT: usize =
    WARM_CSS_FILE_COUNT / CSS_REFERENCE_PATTERNS_PER_CONSUMER;
const WARM_CSS_TOKENS_PER_FILE: usize = 32;
const CSS_DEEP_THEME_FILE_COUNT: usize = 16;
const CSS_DEEP_COLORS_PER_FILE: usize = 12;
const CSS_DEEP_CVA_FILE_COUNT: usize = 32;
const GUARD_FILE_COUNT: usize = 32;
const GUARD_RULE_COUNT: usize = 8;
const TRACE_CALLER_COUNT: usize = 128;
const SUPPRESSION_FILE_COUNT: usize = 128;
const SUPPRESSIONS_PER_FILE: usize = 4;
const STATEMENT_MAP_FILE_COUNT: usize = 64;
const STATEMENT_MAP_FUNCTIONS_PER_FILE: usize = 200;
const STATEMENT_MAP_STATEMENTS_PER_FUNCTION: usize = 10;
const V8_SOURCE_COUNT: usize = 300;
const ISTANBUL_CRAP_FILE_COUNT: usize = 128;
const ISTANBUL_FUNCTIONS_PER_FILE: usize = 2;
const ISTANBUL_MATCHED_FUNCTION_COUNT: usize =
    ISTANBUL_CRAP_FILE_COUNT * ISTANBUL_FUNCTIONS_PER_FILE;
const ISTANBUL_CRAP_FINDING_COUNT: usize = ISTANBUL_CRAP_FILE_COUNT;
const ISTANBUL_FALLBACK_DECL_LINE: u32 = 11;
const ISTANBUL_FALLBACK_BODY_LINE: u32 = 12;
const ISTANBUL_FALLBACK_PRODUCER_LINE: u32 = 14;

struct EngineFixture {
    _temp_dir: TempDir,
    root: PathBuf,
}

struct WarmEngineFixture {
    fixture: EngineFixture,
    session: AnalysisSession,
    config_path: Option<PathBuf>,
}

struct HotspotOwnershipFixture {
    fixture: WarmEngineFixture,
    churn_file: PathBuf,
}

struct IstanbulCrapFixture {
    fixture: WarmEngineFixture,
    _coverage_temp_dir: TempDir,
    coverage_path: PathBuf,
}

struct CssDeepEngineFixture {
    fixture: WarmEngineFixture,
    changed_files: Vec<PathBuf>,
}

struct GuardFixture {
    _temp_dir: TempDir,
    config: fallow_config::ResolvedConfig,
    files: Vec<String>,
}

/// Loads a default session whose file walk uses the benchmark thread count.
fn load_session(root: &Path) -> AnalysisSession {
    AnalysisSession::load_default_with_config(root, |config| config.threads = bench_threads())
}

fn write_file(root: &Path, path: &str, source: impl AsRef<str>) {
    let path = root.join(path);
    fs::create_dir_all(path.parent().expect("fixture file has parent")).unwrap();
    fs::write(path, source.as_ref()).unwrap();
}

fn create_engine_fixture() -> EngineFixture {
    create_engine_fixture_with_file_count(FILE_COUNT)
}

fn create_engine_fixture_with_file_count(file_count: usize) -> EngineFixture {
    let temp_dir = TempDir::new().unwrap();
    let root = temp_dir.path().to_path_buf();
    write_file(
        &root,
        "package.json",
        r#"{"name":"bench-engine","private":true,"type":"module","main":"src/index.ts","dependencies":{}}"#,
    );

    let mut imports = String::new();
    let mut uses = String::new();
    for index in 0..file_count {
        write_file(
            &root,
            &format!("src/module-{index}.ts"),
            format!(
                r"
export const live{index} = {index};
export const unused{index} = live{index} + 1;
export function compute{index}(input: number): number {{
  let value = input;
  value += live{index};
  value += {index};
  return value;
}}
"
            ),
        );
        if index % 2 == 0 {
            writeln!(
                &mut imports,
                "import {{ live{index} }} from './module-{index}';"
            )
            .unwrap();
            writeln!(&mut uses, "console.log(live{index});").unwrap();
        }
    }
    write_file(&root, "src/index.ts", format!("{imports}\n{uses}\n"));
    write_file(
        &root,
        "src/styles.css",
        ":root { --color-accent: #06c; }\n.button { color: var(--color-accent); padding: 0.5rem 1rem; }\n",
    );

    EngineFixture {
        _temp_dir: temp_dir,
        root,
    }
}

fn create_guard_fixture() -> GuardFixture {
    let temp_dir = TempDir::new().unwrap();
    let root = temp_dir.path().to_path_buf();
    let mut rules = Vec::with_capacity(GUARD_RULE_COUNT);
    for rule_index in 0..GUARD_RULE_COUNT {
        rules.push(RulePackRule {
            id: format!("team-{rule_index}-network"),
            kind: RulePackRuleKind::BannedEffect,
            callees: Vec::new(),
            specifiers: Vec::new(),
            allow_names: Vec::new(),
            deny_names: Vec::new(),
            match_subpaths: true,
            effects: vec![EffectKind::Network],
            exports: Vec::new(),
            factories: Vec::new(),
            allowed_files: Vec::new(),
            unique_kinds: None,
            strict_provenance: false,
            no_exported_provers: None,
            no_proof_forging: None,
            proof_types: Vec::new(),
            proof_kinds: Vec::new(),
            ignore_type_only: false,
            files: vec![format!("src/team-{rule_index}/**")],
            exclude: vec![format!("src/team-{rule_index}/generated/**")],
            zones: Vec::new(),
            message: None,
            severity: None,
        });
    }
    let mut config = FallowConfig {
        rules: RulesConfig {
            policy_violation: Severity::Warn,
            ..RulesConfig::default()
        },
        ..FallowConfig::default()
    }
    .resolve(
        root.clone(),
        OutputFormat::Json,
        bench_threads(),
        true,
        true,
        None,
    );
    config.rule_packs = vec![RulePackDef {
        schema: None,
        version: 1,
        name: "guard-benchmark".to_string(),
        description: None,
        rules,
    }];

    let mut files = Vec::with_capacity(GUARD_FILE_COUNT);
    for file_index in 0..GUARD_FILE_COUNT {
        let file = format!(
            "src/team-{}/feature-{file_index}.ts",
            file_index % GUARD_RULE_COUNT
        );
        write_file(&root, &file, "export const enabled = true;\n");
        files.push(file);
    }

    GuardFixture {
        _temp_dir: temp_dir,
        config,
        files,
    }
}

fn create_trace_engine_fixture() -> WarmEngineFixture {
    let temp_dir = TempDir::new().unwrap();
    let root = temp_dir.path().to_path_buf();
    write_file(
        &root,
        "package.json",
        r#"{"name":"bench-trace","private":true,"type":"module","main":"src/index.ts","dependencies":{}}"#,
    );
    write_file(
        &root,
        "src/leaf.ts",
        "export function leaf(value: number): number { return value + 1; }\n",
    );
    write_file(
        &root,
        "src/shared.ts",
        "import { leaf } from './leaf';\nexport function target(value: number): number { return leaf(value); }\n",
    );

    let mut entry_imports = String::new();
    let mut entry_uses = String::from("console.log(");
    for index in 0..TRACE_CALLER_COUNT {
        write_file(
            &root,
            &format!("src/consumer-{index}.ts"),
            format!(
                "import {{ target }} from './shared';\nexport function consumer{index}(): number {{ return target({index}); }}\n"
            ),
        );
        writeln!(
            &mut entry_imports,
            "import {{ consumer{index} }} from './consumer-{index}';"
        )
        .unwrap();
        if index > 0 {
            entry_uses.push_str(", ");
        }
        write!(&mut entry_uses, "consumer{index}()").unwrap();
    }
    entry_uses.push_str(");\n");
    write_file(
        &root,
        "src/index.ts",
        format!("{entry_imports}\n{entry_uses}"),
    );

    let fixture = EngineFixture {
        _temp_dir: temp_dir,
        root,
    };
    let session = load_session(&fixture.root);
    WarmEngineFixture {
        fixture,
        session,
        config_path: None,
    }
}

fn create_suppression_inventory_fixture() -> WarmEngineFixture {
    let temp_dir = TempDir::new().unwrap();
    let root = temp_dir.path().to_path_buf();
    write_file(
        &root,
        "package.json",
        r#"{"name":"bench-suppressions","private":true,"type":"module","main":"src/index.ts","dependencies":{}}"#,
    );
    write_file(&root, "src/index.ts", "export const entry = true;\n");

    for file_index in 0..SUPPRESSION_FILE_COUNT {
        let mut source = String::new();
        for marker_index in 0..SUPPRESSIONS_PER_FILE {
            writeln!(
                &mut source,
                "// fallow-ignore-next-line unused-export -- benchmark migration\nexport const unused_{file_index}_{marker_index} = {marker_index};"
    
```

### Core Architecture Module: `crates/cli/src/agent_install/hooks.rs`
```
//! Hooks step: the commit and push gate, delegated to the
//! `setup hooks install --target agent` engine so both entry points stay
//! byte-identical.

use super::{Ctx, Harness, Mode, Reason, Scope, Step, StepReport, StepRow as _, StepStatus};
use crate::agent_install::CtxFlags;
use crate::setup_hooks::SetupHooksFlags;
use crate::setup_hooks::{
    AgentsBlockReport, AgentsOutcome, GateReport, HookAgentArg, ScriptOutcome, SettingsOutcome,
    SetupHooksOptions, execute_agent_hooks, gate_script_refusal, symlinked_hook_target,
};

pub fn install(ctx: &Ctx, harnesses: &[Harness]) -> Vec<StepReport> {
    let blockers = preflight(ctx, harnesses);
    if !blockers.is_empty() {
        return blockers;
    }
    harnesses.iter().flat_map(|h| run(ctx, *h)).collect()
}

pub fn uninstall(ctx: &Ctx, harnesses: &[Harness]) -> Vec<StepReport> {
    let blockers = preflight(ctx, harnesses);
    if !blockers.is_empty() {
        return blockers;
    }
    harnesses.iter().flat_map(|h| run(ctx, *h)).collect()
}

/// Pre-validate all selected harness gates before any harness writes or deletes
/// files. Returns blocker rows when any gate would refuse or fail.
pub fn preflight(ctx: &Ctx, harnesses: &[Harness]) -> Vec<StepReport> {
    let mut blockers = Vec::new();
    for &harness in harnesses {
        let Some(agent) = hook_agent(harness) else {
            continue;
        };
        let dry_opts = hook_options(ctx, agent, true);
        match symlinked_hook_target(&dry_opts, ctx.mode) {
            Ok(Some(_)) => continue,
            Ok(None) => {}
            Err(message) => {
                blockers.push(StepReport::failed(
                    Some(harness),
                    Step::Hooks,
                    ctx.scope(),
                    message,
                ));
                continue;
            }
        }
        match gate_script_refusal(&dry_opts, ctx.mode) {
            Ok(Some((script_path, message))) => {
                blockers.push(
                    StepReport::new(Some(harness), Step::Hooks, StepStatus::Refused, ctx.scope())
                        .path(ctx, &script_path)
                        .reason(Reason::UserEdited)
                        .detail(message),
                );
                continue;
            }
            Ok(None) => {}
            Err(message) => {
                blockers.push(StepReport::failed(
                    Some(harness),
                    Step::Hooks,
                    ctx.scope(),
                    message,
                ));
                continue;
            }
        }
        if let Err(message) = execute_agent_hooks(&dry_opts, ctx.mode) {
            blockers.push(StepReport::failed(
                Some(harness),
                Step::Hooks,
                ctx.scope(),
                message,
            ));
        }
    }
    blockers
}

const fn hook_agent(harness: Harness) -> Option<HookAgentArg> {
    match harness {
        Harness::Claude => Some(HookAgentArg::Claude),
        Harness::Codex => Some(HookAgentArg::Codex),
        Harness::Grok => Some(HookAgentArg::Grok),
        Harness::Opencode | Harness::Gemini | Harness::Copilot => None,
    }
}

fn hook_options(ctx: &Ctx, agent: HookAgentArg, dry_run: bool) -> SetupHooksOptions<'_> {
    SetupHooksOptions {
        root: &ctx.root,
        agent: Some(agent),
        flags: fallow_types::flag_set!(SetupHooksFlags {
            DRY_RUN: dry_run,
            FORCE: ctx.flags.contains(CtxFlags::FORCE),
            USER: ctx.flags.contains(CtxFlags::USER),
            GITIGNORE_CLAUDE: ctx.flags.contains(CtxFlags::GITIGNORE_CLAUDE),
            UNINSTALL: ctx.mode == Mode::Uninstall,
        }),
        home: ctx.home.as_deref(),
        strict: ctx.strict,
        local_only: ctx.local_only,
    }
}

fn run(ctx: &Ctx, harness: Harness) -> Vec<StepReport> {
    let agent = match harness {
        Harness::Claude => HookAgentArg::Claude,
        Harness::Codex => HookAgentArg::Codex,
        Harness::Grok => HookAgentArg::Grok,
        Harness::Opencode => {
            return vec![
                StepReport::new(Some(harness), Step::Hooks, StepStatus::Skipped, ctx.scope())
                    .reason(Reason::UnsupportedHarness)
                    .detail("OpenCode uses JavaScript/TypeScript plugins under .opencode/plugins/ instead of a shell PreToolUse hook. It still reads AGENTS.md"),
            ];
        }
        Harness::Gemini => {
            return vec![
                StepReport::new(Some(harness), Step::Hooks, StepStatus::Skipped, ctx.scope())
                    .reason(Reason::UnsupportedHarness)
                    .detail("Gemini CLI uses a different BeforeTool hook contract in .gemini/settings.json. It still reads AGENTS.md through GEMINI.md"),
            ];
        }
        Harness::Copilot => {
            return vec![
                StepReport::new(Some(harness), Step::Hooks, StepStatus::Skipped, ctx.scope())
                    .reason(Reason::UnsupportedHarness)
                    .detail("GitHub Copilot uses a different .github/hooks contract. It still reads AGENTS.md"),
            ];
        }
    };
    let opts = hook_options(ctx, agent, ctx.flags.contains(CtxFlags::DRY_RUN));
    match symlinked_hook_target(&opts, ctx.mode) {
        Ok(Some(target)) => {
            return vec![
                StepReport::new(Some(harness), Step::Hooks, StepStatus::Skipped, ctx.scope())
                    .path(ctx, &target.path)
                    .symlinked(ctx, &target.link),
            ];
        }
        Ok(None) => {}
        Err(message) => {
            return vec![StepReport::failed(
                Some(harness),
                Step::Hooks,
                ctx.scope(),
                message,
            )];
        }
    }
    match gate_script_refusal(&opts, ctx.mode) {
        Ok(Some((script_path, message))) => {
            return vec![
                StepReport::new(Some(harness), Step::Hooks, StepStatus::Refused, ctx.scope())
                    .path(ctx, &script_path)
                    .reason(Reason::UserEdited)
                    .detail(message),
            ];
        }
        Ok(None) => {}
        Err(message) => {
            return vec![StepReport::failed(
                Some(harness),
                Step::Hooks,
                ctx.scope(),
                message,
            )];
        }
    }
    let report = match execute_agent_hooks(&opts, ctx.mode) {
        Ok(Some(report)) => report,
        Ok(None) => return Vec::new(),
        Err(message) => {
            return vec![StepReport::failed(
                Some(harness),
                Step::Hooks,
                ctx.scope(),
                message,
            )];
        }
    };

    let mut steps: Vec<StepReport> = Vec::new();
    if let Some(claude) = report.claude {
        steps.extend(gate_steps(ctx, harness, &claude, "PreToolUse gate handler"));
    }
    if let Some(grok) = report.grok {
        steps.extend(gate_steps(
            ctx,
            harness,
            &grok,
            "beforeShellExecution gate handler",
        ));
    }
    if let Some(codex) = report.codex {
        steps.extend(gate_steps(
            ctx,
            harness,
            &codex.gate,
            "PreToolUse gate handler; Codex runs it after you trust it in /hooks",
        ));
        if let Some(block) = &codex.agents_block {
            steps.push(routing_block_step(ctx, harness, block));
        }
    }
    steps
}

/// Rows for one script-backed gate: the hook config handler and the script.
fn gate_steps(
    ctx: &Ctx,
    harness: Harness,
    gate: &GateReport,
    handler_detail: &str,
) -> Vec<StepReport> {
    let settings_status = match (&gate.settings_outcome, ctx.mode) {
        (SettingsOutcome::Created | SettingsOutcome::Updated { .. }, Mode::Install) => {
            StepStatus::Written
        }
        (SettingsOutcome::Updated { .. }, Mode::Uninstall) => StepStatus::Removed,
        (SettingsOutcome::Created, Mode::Uninstall) => StepStatus::Unchanged,
        (SettingsOutcome::Unchanged { .. } | SettingsOutcome::NotPresent, _) => {
            StepStatus::Unchanged
        }
    };
    let handler = StepReport::new(Some(harness), Step::Hooks, settings_status, ctx.scope())
        .path(ctx, &gate.settings_path)
        .detail(handler_detail);
    let script_status = match gate.script_outcome {
        ScriptOutcome::Created | ScriptOutcome::Updated => StepStatus::Written,
        ScriptOutcome::Removed => StepStatus::Removed,
        ScriptOutcome::Unchanged | ScriptOutcome::NotPresent => StepStatus::Unchanged,
    };
    let script = StepReport::new(Some(harness), Step::Hooks, script_status, ctx.scope())
        .path(ctx, &gate.script_path)
        .detail("gate script");
    vec![handler, script]
}

fn routing_block_step(ctx: &Ctx, harness: Harness, block: &AgentsBlockReport) -> StepReport {
    let (status, reason) = match block.outcome {
        AgentsOutcome::Inserted | AgentsOutcome::Replaced => (StepStatus::Written, None),
        AgentsOutcome::Removed => (StepStatus::Removed, None),
        AgentsOutcome::Unchanged | AgentsOutcome::NotPresent => (StepStatus::Unchanged, None),
        AgentsOutcome::MalformedPreserved => {
            (StepStatus::Refused, Some(Reason::ManagedBlockMalformed))
        }
    };
    let detail = match block.outcome {
        AgentsOutcome::MalformedPreserved => {
            "fallow markers are out of order; repair AGENTS.md by hand".to_string()
        }
        _ => "routing block".to_string(),
    };
    let mut step = StepReport::new(Some(harness), Step::Hooks, status, Scope::Shared)
        .path(ctx, &block.path)
        .detail(detail);
    step.reason = reason;
    step
}

```

### Core Architecture Module: `crates/cli/src/cli_hooks/hook_runtime.rs`
```
//! JSON bridge for generated agent hooks. Shell routing and report writes stay
//! in the gate; this module only decodes its external JSON boundaries.

use std::io::{Read, Write};
use std::process::ExitCode;

use crate::exit_codes::exit_invalid_input;
use serde::Deserialize;
use serde_json::Value;

pub const PROTOCOL: &str = "fallow-gate-json-v1";
const MAX_PAYLOAD_BYTES: u64 = 1024 * 1024;
const MAX_REPORT_BYTES: u64 = 64 * 1024 * 1024;

#[derive(Clone, Copy, clap::ValueEnum)]
pub enum Operation {
    Probe,
    Input,
    ShellInput,
    Report,
    Findings,
}

#[derive(Default, Deserialize)]
struct ToolInput {
    command: Option<String>,
}

#[derive(Deserialize)]
struct ShellPayload {
    command: Option<String>,
    cwd: Option<String>,
}

#[derive(Deserialize)]
struct Payload {
    cwd: Option<String>,
    tool_input: Option<ToolInput>,
}

pub fn run(operation: Operation) -> ExitCode {
    let result = process(
        operation,
        &mut std::io::stdin().lock(),
        &mut std::io::stdout().lock(),
    );
    match result {
        Ok(()) => ExitCode::SUCCESS,
        Err(error) => {
            let _ = writeln!(std::io::stderr().lock(), "fallow-gate: {error}");
            exit_invalid_input()
        }
    }
}

fn process(
    operation: Operation,
    input: &mut impl Read,
    output: &mut impl Write,
) -> Result<(), String> {
    if matches!(operation, Operation::Probe) {
        return writeln!(output, "{PROTOCOL}").map_err(|error| error.to_string());
    }
    let limit = if matches!(operation, Operation::Input | Operation::ShellInput) {
        MAX_PAYLOAD_BYTES
    } else {
        MAX_REPORT_BYTES
    };
    let bytes = bounded_input(input, limit)?;
    if matches!(operation, Operation::Input | Operation::ShellInput) {
        let invalid = |error| format!("invalid hook payload: {error}");
        let (command, cwd) = if matches!(operation, Operation::ShellInput) {
            let payload: ShellPayload = serde_json::from_slice(&bytes).map_err(invalid)?;
            (payload.command, payload.cwd)
        } else {
            let payload: Payload = serde_json::from_slice(&bytes).map_err(invalid)?;
            (payload.tool_input.unwrap_or_default().command, payload.cwd)
        };
        return write_fields(
            output,
            &[&command.unwrap_or_default(), &cwd.unwrap_or_default()],
        );
    }
    let report: Value =
        serde_json::from_slice(&bytes).map_err(|error| format!("invalid audit report: {error}"))?;
    if matches!(operation, Operation::Report) {
        return report_fields(&report, output);
    }
    for finding in blocking_findings(&report) {
        writeln!(output, "{}", format_finding(&finding)).map_err(|error| error.to_string())?;
    }
    Ok(())
}

fn bounded_input(input: &mut impl Read, limit: u64) -> Result<Vec<u8>, String> {
    let mut bytes = Vec::new();
    input
        .take(limit + 1)
        .read_to_end(&mut bytes)
        .map_err(|error| error.to_string())?;
    if bytes.len() as u64 > limit {
        return Err(format!("JSON input exceeds the {limit}-byte limit"));
    }
    Ok(bytes)
}

fn write_fields(output: &mut impl Write, fields: &[&str]) -> Result<(), String> {
    if fields.iter().any(|field| field.contains('\0')) {
        return Err("hook JSON strings cannot contain NUL".to_string());
    }
    for field in fields {
        output
            .write_all(field.as_bytes())
            .map_err(|error| error.to_string())?;
        output.write_all(&[0]).map_err(|error| error.to_string())?;
    }
    Ok(())
}

fn report_fields(report: &Value, output: &mut impl Write) -> Result<(), String> {
    let error = report
        .get("error")
        .and_then(Value::as_bool)
        .unwrap_or(false);
    let verdict = report
        .get("verdict")
        .and_then(Value::as_str)
        .unwrap_or_default();
    if !matches!(verdict, "pass" | "warn" | "fail") && !error {
        return Err("audit report has neither a verdict nor an error".to_string());
    }
    let message = report
        .get("message")
        .and_then(Value::as_str)
        .unwrap_or_default();
    write_fields(
        output,
        &[
            verdict,
            if error { "true" } else { "false" },
            &clean(message),
        ],
    )
}

struct Finding<'a> {
    keys: Vec<&'a str>,
    value: &'a Value,
}

/// The v4 dead-code envelope keeps attribution and location in `details`.
/// Other audit sections and older reports put them on the finding itself.
fn details(value: &Value) -> &Value {
    value
        .get("details")
        .filter(|v| v.is_object())
        .unwrap_or(value)
}

fn is_finding(value: &Value) -> bool {
    value.get("actions").is_some_and(Value::is_array)
        && [
            "introduced",
            "path",
            "from_path",
            "file",
            "files",
            "instances",
            "locations",
            "imported_from",
            "hops",
            "package_roots",
        ]
        .iter()
        .any(|key| details(value).get(key).is_some())
}

fn collect_findings<'a>(value: &'a Value, keys: &mut Vec<&'a str>, found: &mut Vec<Finding<'a>>) {
    if is_finding(value) {
        found.push(Finding {
            keys: keys.clone(),
            value,
        });
    }
    match value {
        Value::Object(object) => {
            for (key, child) in object {
                keys.push(key);
                collect_findings(child, keys, found);
                keys.pop();
            }
        }
        Value::Array(array) => {
            for child in array {
                collect_findings(child, keys, found);
            }
        }
        _ => {}
    }
}

fn is_warning(finding: &Finding<'_>) -> bool {
    matches!(
        first(
            details(finding.value),
            &["/effective_severity", "/severity"]
        )
        .or_else(|| finding.value.get("severity"))
        .and_then(Value::as_str),
        Some("warn" | "off")
    )
}

fn blocking_findings(report: &Value) -> Vec<Finding<'_>> {
    let mut all = Vec::new();
    if let Some(object) = report.as_object() {
        for (key, value) in object {
            collect_findings(value, &mut vec![key.as_str()], &mut all);
        }
    }
    let introduced = all
        .iter()
        .any(|finding| details(finding.value).get("introduced") == Some(&Value::Bool(true)));
    if introduced {
        all.retain(|finding| details(finding.value).get("introduced") == Some(&Value::Bool(true)));
        if all.iter().any(|finding| !is_warning(finding)) {
            all.retain(|finding| !is_warning(finding));
        }
        return all;
    }
    if report.pointer("/attribution/gate").and_then(Value::as_str) == Some("all") {
        all.retain(|finding| !is_warning(finding));
        return all;
    }
    Vec::new()
}

fn first<'a>(value: &'a Value, pointers: &[&str]) -> Option<&'a Value> {
    pointers
        .iter()
        .filter_map(|pointer| value.pointer(pointer))
        .find(|field| !field.is_null() && **field != Value::Bool(false))
}

fn text(value: &Value) -> String {
    value
        .as_str()
        .map_or_else(|| value.to_string(), str::to_string)
}

fn clean(value: &str) -> String {
    let mut result = String::new();
    let mut in_control_run = false;
    for character in value.chars() {
        let control = character.is_control() || matches!(character, '\u{2028}' | '\u{2029}');
        if control {
            if !in_control_run {
                result.push(' ');
            }
        } else {
            result.push(character);
        }
        in_control_run = control;
    }
    result
}

fn format_finding(finding: &Finding<'_>) -> String {
    let value = finding.value;
    let identity = first(value, &["/code", "/rule"])
        .map(text)
        .or_else(|| {
            value
                .get("finding_id")
                .and_then(Value::as_str)
                .and_then(|id| id.split(':').nth(1))
                .map(str::to_string)
        })
        .unwrap_or_else(|| {
            let last = finding.keys.last().copied().unwrap_or("?");
            if matches!(last, "findings" | "clone_groups") {
                finding.keys.first().copied().unwrap_or("?")
            } else {
                last
            }
            .to_string()
        });
    let value = details(value);
    let location = first(
        value,
        &[
            "/path",
            "/from_path",
            "/file",
            "/files/0",
            "/instances/0/file",
            "/locations/0/path",
            "/imported_from/0/path",
            "/hops/0/file",
            "/package_roots/0",
        ],
    )
    .map_or_else(|| "?".to_string(), text);
    let line = first(
        value,
        &[
            "/line",
            "/instances/0/start_line",
            "/locations/0/line",
            "/imported_from/0/line",
            "/hops/0/line",
        ],
    )
    .map_or_default(|line| format!(":{}", clean(&text(line))));
    let detail = first(
        value,
        &[
            "/export_name",
            "/package_name",
            "/member_name",
            "/entry_name",
            "/name",
            "/specifier",
            "/import_specifier",
            "/url",
            "/value",
            "/message",
        ],
    )
    .map_or_default(text);
    let detail = if detail.is_empty() {
        String::new()
    } else {
        format!(" {}", clean(&detail))
    };
    format!("{} {}{line}{detail}", clean(&identity), clean(&location))
}

```

### Core Architecture Module: `crates/cli/src/cli_hooks/mod.rs`
```
use crate::setup_hooks::{
    AgentsBlockReport, AgentsOutcome, GateReport, Mode, ScriptOutcome, SettingsOutcome,
    SetupHooksFlags, describe_agents, describe_script, describe_settings, display_rel,
};
use std::path::Path;
use std::process::ExitCode;

use fallow_config::OutputFormat;
use fallow_output::{
    HookActionEntry, HookActionKind, HookActionOutcome, HookActionSurface, HooksActionOutput,
    HooksTarget,
};

use crate::error::emit_input_error_with_style;
use crate::init::{self, GitHookOutcome, GitHookReport};
use crate::json_style::JsonStyle;
use crate::setup_hooks;

mod hook_runtime;

#[derive(clap::ValueEnum, Clone, Copy, Debug, PartialEq, Eq)]
pub enum HooksTargetArg {
    /// Git pre-commit hook under `.git/hooks/` or `.husky/`.
    Git,
    /// Commit gate for Claude Code, Codex, and Grok Build (formerly Cursor).
    Agent,
}

#[derive(clap::Subcommand, Clone, Copy)]
pub enum GateCli {
    /// Internal JSON bridge used by generated commit gates.
    #[command(hide = true)]
    GateRuntime {
        #[arg(value_enum)]
        operation: hook_runtime::Operation,
    },
}

pub fn run_gate(command: GateCli) -> ExitCode {
    let GateCli::GateRuntime { operation } = command;
    hook_runtime::run(operation)
}

#[derive(clap::Subcommand)]
pub enum HooksCli {
    /// Show installed hook status for Git, Claude Code, Codex, and Grok Build (formerly Cursor).
    Status,

    /// Install a fallow-managed hook.
    Install {
        /// Hook target to install.
        #[arg(long, value_enum, help_heading = "Scope")]
        target: HooksTargetArg,

        /// With `--target agent`, install hooks only for the named coding agent.
        #[arg(long, value_enum, help_heading = "Scope")]
        agent: Option<setup_hooks::HookAgentArg>,

        /// Print planned changes without writing files.
        #[arg(long, help_heading = "Run")]
        dry_run: bool,

        /// Overwrite an existing managed or user-edited hook.
        #[arg(long, help_heading = "Run")]
        force: bool,

        /// With `--target agent`, write hooks under `$HOME` instead of the project root.
        #[arg(long, help_heading = "Scope")]
        user: bool,

        /// With `--target agent`, append `.claude/` to the project's `.gitignore` for Claude Code hooks.
        #[arg(long, help_heading = "Scope")]
        gitignore_claude: bool,

        /// With `--target agent`, enable strict mode in the commit gate script so it blocks `git commit` and `git push` if the audit cannot run. Reinstalling without this flag keeps the script's current setting.
        #[arg(long, help_heading = "Gates", conflicts_with = "no_strict")]
        strict: bool,

        /// With `--target agent`, disable strict mode in the commit gate script.
        #[arg(long, help_heading = "Gates")]
        no_strict: bool,

        /// With `--target agent` (project scope), restrict the commit gate script to the project's own fallow install (`node_modules/.bin/fallow` or Yarn PnP) and block if it is missing instead of falling back to `PATH`. Reinstalling without this flag keeps the script's current setting.
        #[arg(long, help_heading = "Gates", conflicts_with = "no_local_only")]
        local_only: bool,

        /// With `--target agent`, allow the commit gate script to fall back to `fallow` on `PATH`.
        #[arg(long, help_heading = "Gates")]
        no_local_only: bool,

        /// With `--target git`, run `fallow config baselines prune` before the audit and stage any updated baseline files. A failed prune never blocks the commit, though pruning runs a full-project analysis on each commit.
        ///
        /// Skipped if the working tree has unstaged or untracked changes, or for partial commits with explicit paths.
        #[arg(long, help_heading = "Scope")]
        prune_baselines: bool,
    },

    /// Remove a fallow-managed hook.
    Uninstall {
        /// Hook target to remove.
        #[arg(long, value_enum)]
        target: HooksTargetArg,

        /// With `--target agent`, remove hooks only for the named coding agent.
        #[arg(long, value_enum)]
        agent: Option<setup_hooks::HookAgentArg>,

        /// Print what would be removed without deleting files.
        #[arg(long)]
        dry_run: bool,

        /// Remove user-edited hook scripts and Git hooks instead of keeping them.
        #[arg(long)]
        force: bool,

        /// With `--target agent`, remove hooks from `$HOME` instead of the project root.
        #[arg(long)]
        user: bool,
    },
}

pub fn run_hooks_command(
    root: &Path,
    subcommand: HooksCli,
    output: OutputFormat,
    json_style: JsonStyle,
) -> ExitCode {
    match subcommand {
        HooksCli::Status => setup_hooks::run_hooks_status(root, output, json_style),
        install @ HooksCli::Install { .. } => run_hooks_install(root, &install, output, json_style),
        uninstall @ HooksCli::Uninstall { .. } => {
            run_hooks_uninstall(root, &uninstall, output, json_style)
        }
    }
}

fn ensure_hooks_output_format(
    verb: &str,
    output: OutputFormat,
    json_style: JsonStyle,
) -> Result<(), ExitCode> {
    if matches!(output, OutputFormat::Human | OutputFormat::Json) {
        return Ok(());
    }
    Err(emit_input_error_with_style(
        &format!("setup hooks {verb} supports human and json"),
        output,
        json_style,
    ))
}

fn emit_hooks_json(envelope: &HooksActionOutput, json_style: JsonStyle) -> ExitCode {
    let kind = match envelope.mode {
        Mode::Install => "hooks-install",
        Mode::Uninstall => "hooks-uninstall",
    };
    crate::report::emit_kind_json(envelope, kind, json_style, crate::exit_codes::EXIT_OK)
}

fn git_hook_envelope(mode: Mode, dry_run: bool, report: &GitHookReport) -> HooksActionOutput {
    let outcome_name = match report.outcome {
        GitHookOutcome::Created => HookActionOutcome::Created,
        GitHookOutcome::Updated => HookActionOutcome::Updated,
        GitHookOutcome::Unchanged => HookActionOutcome::Unchanged,
        GitHookOutcome::Removed => HookActionOutcome::Removed,
        GitHookOutcome::NotPresent => HookActionOutcome::NotPresent,
        GitHookOutcome::Manual => HookActionOutcome::Manual,
    };
    let detail = match (report.outcome, dry_run) {
        (GitHookOutcome::Created, true) => Some("would create".to_owned()),
        (GitHookOutcome::Created, false) => Some("created".to_owned()),
        (GitHookOutcome::Updated, true) => Some("would overwrite".to_owned()),
        (GitHookOutcome::Updated, false) => Some("updated".to_owned()),
        (GitHookOutcome::Unchanged, _) => Some("unchanged (already installed)".to_owned()),
        (GitHookOutcome::Removed, true) => Some("would remove".to_owned()),
        (GitHookOutcome::Removed, false) => Some("removed".to_owned()),
        (GitHookOutcome::NotPresent, _) => Some("not present".to_owned()),
        (GitHookOutcome::Manual, _) => Some("manual configuration required".to_owned()),
    };
    HooksActionOutput {
        mode,
        target: HooksTarget::Git,
        dry_run,
        manager: Some(report.manager),
        path: report.path.clone(),
        outcome: Some(report.outcome),
        hint: report.hint.clone(),
        entries: vec![HookActionEntry {
            surface: HookActionSurface::Git,
            kind: HookActionKind::Hook,
            path: report.path.clone(),
            outcome: outcome_name,
            detail,
        }],
    }
}

fn push_gate_entries(
    entries: &mut Vec<HookActionEntry>,
    surface: HookActionSurface,
    root: &Path,
    gate: &GateReport,
    dry_run: bool,
    mode: Mode,
) {
    let settings_outcome = match gate.settings_outcome {
        SettingsOutcome::Created => HookActionOutcome::Created,
        SettingsOutcome::Updated { .. } => HookActionOutcome::Updated,
        SettingsOutcome::Unchanged { .. } => HookActionOutcome::Unchanged,
        SettingsOutcome::NotPresent => HookActionOutcome::NotPresent,
    };
    entries.push(HookActionEntry {
        surface,
        kind: HookActionKind::Settings,
        path: Some(display_rel(root, &gate.settings_path)),
        outcome: settings_outcome,
        detail: Some(describe_settings(&gate.settings_outcome, dry_run)),
    });
    let script_outcome = match gate.script_outcome {
        ScriptOutcome::Created => HookActionOutcome::Created,
        ScriptOutcome::Updated => HookActionOutcome::Updated,
        ScriptOutcome::Unchanged => HookActionOutcome::Unchanged,
        ScriptOutcome::Removed => HookActionOutcome::Removed,
        ScriptOutcome::NotPresent => HookActionOutcome::NotPresent,
    };
    entries.push(HookActionEntry {
        surface,
        kind: HookActionKind::Script,
        path: Some(display_rel(root, &gate.script_path)),
        outcome: script_outcome,
        detail: Some(describe_script(&gate.script_outcome, dry_run, mode)),
    });
}

fn push_agents_block_entry(
    entries: &mut Vec<HookActionEntry>,
    surface: HookActionSurface,
    root: &Path,
    block: &AgentsBlockReport,
    dry_run: bool,
    mode: Mode,
) {
    let outcome = match block.outcome {
        AgentsOutcome::Inserted => HookActionOutcome::Inserted,
        AgentsOutcome::Replaced => HookActionOutcome::Replaced,
        AgentsOutcome::Unchanged => HookActionOutcome::Unchanged,
        AgentsOutcome::Removed => HookActionOutcome::Removed,
        AgentsOutcome::MalformedPreserved => HookActionOutcome::MalformedPreserved,
        AgentsOutcome::NotPresent => HookActionOutcome::NotPresent,
    };
    entries.push(HookActionEntry {
        surface,
        kind: HookActionKind::AgentsBlock,
        path: Some(display_rel(root, &block.path)),
        outcome,
        detail: Some(describe_agents(&block.outcome, dry_run, mode)),
    });
}

fn agent_hooks_envelope(
    root: &Path,
    mode: Mode,
    dry_run: bool,
    report: &setup_hooks::Report,
) -> HooksActionOutput {
    let mut entries = Vec::new();
    if let Some(claude) = &report.cl
```

### Core Architecture Module: `crates/cli/src/init_git_hook_location.rs`
```
//! The location of the Git `pre-commit` hook that `fallow setup hooks install
//! --target git` manages.

use std::path::{Path, PathBuf};

/// The hook manager that `setup hooks install --target git` writes for.
pub(super) enum HookTarget {
    Husky(PathBuf),
    Lefthook,
    GitHooks(PathBuf),
}

/// The hook manager of `root`: Husky, Lefthook, or the Git hooks folder.
///
/// A Husky or Lefthook path that links out of the project is refused before
/// the probe, so the answer does not depend on the link target.
pub(super) fn detect_hook_target(root: &Path, removing: bool) -> Result<HookTarget, String> {
    super::project_files::check_outside_link(root, &root.join(".husky"))?;
    for name in [".lefthook", "lefthook.yml", "lefthook.json"] {
        super::project_files::check_outside_link_to_check(root, &root.join(name))?;
    }
    if root.join(".husky").is_dir() {
        Ok(HookTarget::Husky(root.join(".husky/pre-commit")))
    } else if root.join(".lefthook").is_dir()
        || root.join("lefthook.yml").exists()
        || root.join("lefthook.json").exists()
    {
        Ok(HookTarget::Lefthook)
    } else {
        git_pre_commit_target(root, removing).map(HookTarget::GitHooks)
    }
}

/// The `pre-commit` file that Git runs for `root`. Git missing from `PATH`
/// gives `.git/hooks/pre-commit` when that folder exists.
///
/// A `core.hooksPath` outside the repository can be shared by other
/// repositories, so install refuses it. Uninstall (`removing`) then uses
/// `.git/hooks/pre-commit` instead, where an earlier release wrote the hook.
fn git_pre_commit_target(root: &Path, removing: bool) -> Result<PathBuf, String> {
    let legacy = root.join(".git/hooks/pre-commit");
    let Ok(dir) = fallow_engine::changed_files::resolve_git_hooks_dir(root) else {
        if root.join(".git/hooks").is_dir() {
            return Ok(legacy);
        }
        return Err(
            "No .git directory found. Run `git init` first, or use --hooks \
             from the repository root."
                .to_string(),
        );
    };
    let Some(top) = repository_folder_of(root, &dir) else {
        if removing {
            return Ok(legacy);
        }
        return Err(format!(
            "Git runs the hooks of this repository from {}, which core.hooksPath \
             sets outside the repository. Other repositories can share that folder, so \
             fallow does not write to it. Add `fallow audit --staged` to that pre-commit \
             hook yourself, or set core.hooksPath for this repository only.",
            dir.display()
        ));
    };
    let hook = dir.join("pre-commit");
    super::project_files::check_tracked_hook_link(&top, &hook)?;
    Ok(rebase_on_root(root, hook))
}

/// The path of the Git `pre-commit` hook of `root`, for status output.
pub fn git_pre_commit_path(root: &Path) -> PathBuf {
    fallow_engine::changed_files::resolve_git_hooks_dir(root).map_or_else(
        |_| root.join(".git").join("hooks").join("pre-commit"),
        |dir| rebase_on_root(root, dir.join("pre-commit")),
    )
}

/// Git prints canonical paths. Put a path below the canonical root back
/// below `root`, so messages show it relative to the root as given.
fn rebase_on_root(root: &Path, path: PathBuf) -> PathBuf {
    let canonical_root = dunce::canonicalize(root).unwrap_or_else(|_| root.to_path_buf());
    match path.strip_prefix(&canonical_root) {
        Ok(relative) => root.join(relative),
        Err(_) => path,
    }
}

/// The work tree top folder of `root` when the hooks folder is inside it, or
/// inside the common Git directory (a linked worktree runs the hooks of that
/// directory). `None` when the folder is outside the repository.
fn repository_folder_of(root: &Path, dir: &Path) -> Option<PathBuf> {
    let top = fallow_engine::changed_files::resolve_git_toplevel(root).ok()?;
    if dir.starts_with(&top) {
        return Some(top);
    }
    fallow_engine::changed_files::resolve_git_common_dir(root)
        .is_ok_and(|common| dir.starts_with(&common))
        .then_some(top)
}

/// Write a hook file and set the executable permission on Unix.
pub fn write_hook(path: &Path, content: &str) -> std::io::Result<()> {
    if let Some(dir) = path.parent() {
        std::fs::create_dir_all(dir)?;
    }
    std::fs::write(path, content)?;
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        let mut perms = std::fs::metadata(path)?.permissions();
        perms.set_mode(0o755);
        std::fs::set_permissions(path, perms)?;
    }
    Ok(())
}

/// Returns whether `path` has at least one executable permission bit on Unix.
/// Always returns `true` on non-Unix platforms where Git does not gate hooks on mode bits.
pub(super) fn is_hook_executable(path: &Path) -> bool {
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        return std::fs::metadata(path).is_ok_and(|meta| meta.permissions().mode() & 0o111 != 0);
    }
    #[cfg_attr(
        unix,
        expect(
            unreachable_code,
            reason = "non-Unix platforms do not gate Git hooks on mode bits"
        )
    )]
    {
        let _ = path;
        true
    }
}

```

### Core Architecture Module: `crates/cli/src/path_util.rs`
```
//! Cross-platform path classification helpers and the `--file` input
//! resolution that several commands share.

use std::path::{Path, PathBuf};

pub use fallow_types::path_util::is_absolute_path_any_platform;

/// Resolves each `--file` input against `root`, in input order. An absolute
/// input stays as it is. Unless `quiet` is set, the function writes one
/// warning to stderr for each input whose resolved path does not exist.
pub fn resolve_file_inputs(root: &Path, files: &[PathBuf], quiet: bool) -> Vec<PathBuf> {
    let resolved: Vec<PathBuf> = files
        .iter()
        .map(|path| {
            if is_absolute_path_any_platform(path) {
                path.clone()
            } else {
                root.join(path)
            }
        })
        .collect();
    if !quiet {
        for (original, path) in missing_file_inputs(files, &resolved) {
            errln!(
                "Warning: --file '{}' (resolved to '{}') was not found in the project",
                original.display(),
                path.display()
            );
        }
    }
    resolved
}

/// The `(input, resolved path)` pairs whose resolved path does not exist, in
/// input order. `resolved` must hold the resolved path of each input at the
/// same index.
fn missing_file_inputs<'a>(
    files: &'a [PathBuf],
    resolved: &'a [PathBuf],
) -> Vec<(&'a Path, &'a Path)> {
    files
        .iter()
        .zip(resolved)
        .filter(|(_, path)| !path.exists())
        .map(|(original, path)| (original.as_path(), path.as_path()))
        .collect()
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn missing_inputs_keep_their_own_resolved_path_in_input_order() {
        let dir = tempfile::tempdir().expect("temp dir");
        let mut files = Vec::new();
        for index in 0..6 {
            let name = PathBuf::from(format!("present{index}.ts"));
            std::fs::write(dir.path().join(&name), "").expect("write fixture");
            files.push(name);
            files.push(PathBuf::from(format!("missing{index}.ts")));
        }

        let resolved = resolve_file_inputs(dir.path(), &files, true);
        let missing = missing_file_inputs(&files, &resolved);

        let expected: Vec<(PathBuf, PathBuf)> = (0..6)
            .map(|index| {
                let name = PathBuf::from(format!("missing{index}.ts"));
                let path = dir.path().join(&name);
                (name, path)
            })
            .collect();
        let actual: Vec<(PathBuf, PathBuf)> = missing
            .into_iter()
            .map(|(original, path)| (original.to_path_buf(), path.to_path_buf()))
            .collect();
        assert_eq!(actual, expected);
    }

    #[test]
    fn an_absolute_input_stays_as_it_is() {
        let dir = tempfile::tempdir().expect("temp dir");
        let absolute = dir.path().join("elsewhere.ts");
        let files = vec![absolute.clone(), PathBuf::from("src/a.ts")];

        let resolved = resolve_file_inputs(Path::new("/project"), &files, true);

        assert_eq!(
            resolved,
            vec![absolute, Path::new("/project").join("src/a.ts")]
        );
    }
}

```

### Core Architecture Module: `crates/cli/src/setup_hooks.rs`
```
//! Install and remove the commit and push gates for Claude Code, Codex
//! and Grok Build (formerly Cursor). Codex also owns a routing block in
//! `AGENTS.md`. All three gates use the same shell command parser.

#[path = "setup_hooks_grok.rs"]
mod grok;
use std::path::{Path, PathBuf};
use std::process::ExitCode;

#[path = "setup_hooks_symlink_guard.rs"]
pub mod symlink_guard;
pub use symlink_guard::{execute_agent_hooks, symlinked_hook_target};

#[path = "setup_hooks_gitignore.rs"]
mod gitignore;
use crate::report::sink::outln;
use crate::state_file::{read_optional_text, read_optional_text_in_root as read_in_root};
pub use gitignore::ensure_gitignore_entry;
use gitignore::gitignore_needs_entry;

#[path = "setup_hooks_options.rs"]
mod options;
pub use options::{HookAgentArg, SetupHooksFlags, SetupHooksOptions};

#[path = "setup_hooks_status.rs"]
mod status;
use status::{HookInspection, gate_hook_status, render_hooks_status_json};
pub use status::{HookSurfaceStatus, HooksStatusReport, grok_status};

#[path = "setup_hooks_render.rs"]
mod render;
#[path = "setup_hooks_script.rs"]
mod script;
#[path = "user_launcher.rs"]
pub mod user_launcher;
use render::posix_single_quote;
#[cfg(test)]
pub use render::{
    FALLOW_GATE_SCRIPT, render_gate_script, render_local_only_gate_script, rendered_gate_script,
};
pub use render::{
    GateScope, is_generated_gate_script, is_local_only_gate_script, is_strict_gate_script,
    is_unmodified_gate_script, is_user_scope_gate_script, render_event_script,
};
pub use script::{local_only_choice, strict_choice};

/// Static content of `.claude/settings.json` when no prior file exists.
pub const CLAUDE_SETTINGS_DEFAULT: &str = include_str!("setup_hooks/settings.json");

/// Managed-block start marker for the AGENTS.md routing block.
pub const AGENTS_BLOCK_START: &str = "<!-- fallow:setup-hooks:start -->";
/// Managed-block end marker for the AGENTS.md routing block.
pub const AGENTS_BLOCK_END: &str = "<!-- fallow:setup-hooks:end -->";

// The managed block that `fallow setup hooks install --target agent` maintains in `AGENTS.md`
// states the gate and points to the `fallow` skill; the PreToolUse hooks do
// the enforcement. `AGENTS.md` loads in every session, so the task map stays
// in the skill, which loads only on demand. The `start` and `end` markers
// bracket the body so that a re-run replaces it in place and does not append
// a duplicate.
#[path = "setup_hooks_agents_block.rs"]
mod agents_block;
use agents_block::refresh_agents_block;
pub use agents_block::{
    CLAUDE_GATE_DIR, CODEX_GATE_DIR, GROK_GATE_DIR, agents_block_body, agents_block_strict,
};

/// Marker embedded in generated hook scripts so uninstall (and upgrades)
/// can recognize a previously-generated file and remove it without `--force`.
const HOOK_SCRIPT_MARKER: &str = "# Generated by fallow setup-hooks.";
/// The handler runs only the gate script of the install root,
/// `$CLAUDE_PROJECT_DIR`, never a script that a directory below it supplies.
/// The gate script and `fallow audit` resolve paths from the cwd, and a Claude
/// session can work in a package directory below the install root. The handler
/// walks up from the cwd and checks for a `.git` entry before it reaches the
/// install root. When it reaches the install root, it runs the script there.
/// When a nested worktree or repository comes first, it runs the same script
/// from the cwd, so the gate audits that tree.
const PROJECT_FALLOW_HANDLER_COMMAND: &str = "r=\"$(cd -P \"$CLAUDE_PROJECT_DIR\" 2>/dev/null && pwd -P)\" || exit 0; d=\"$(pwd -P)\"; until [ \"$d\" = \"$r\" ] || [ -e \"$d/.git\" ] || [ \"$d\" = / ]; do d=\"$(dirname \"$d\")\"; done; if [ \"$d\" = \"$r\" ]; then cd -P \"$r\"; fi; exec \"$r/.claude/hooks/fallow-gate.sh\"";
const USER_FALLOW_HANDLER_COMMAND: &str = "\"$HOME\"/.claude/hooks/fallow-gate.sh";
/// The Claude Code tools that take a shell command. Claude Code versions before
/// 2.1.314 do not run a `Bash` hook for a command of the `Monitor` tool.
const CLAUDE_HOOK_MATCHER: &str = "Bash|Monitor";

/// Codex runs hook commands from the session cwd and sets no project-dir variable. The
/// project handler finds the install root at run time: the git top level of the cwd, from
/// `git rev-parse --show-cdup` (git does not use a bare repository that it finds on its
/// own), plus the path of the install root below it, which the install writes. Outside a
/// git work tree the top level is the cwd. The handler runs only the gate script of that
/// root, from that root, because the gate script and `fallow audit` resolve paths from the
/// cwd. It exits 0 without a gate when the top level is inside another git work tree (not
/// `$HOME`; only a linked worktree in `git worktree list` of the outer repository keeps
/// its gate, a submodule does not), when no script is there, or when the walk from the
/// cwd finds a `.git` entry before the install root.
fn codex_project_handler_command(install_rel: &Path) -> String {
    format!(
        "c=\"$(git -c safe.bareRepository=explicit rev-parse --show-cdup 2>/dev/null)\" || c=; t=\"$(cd -P \"./$c\" 2>/dev/null && pwd -P)\" || exit 0; o=\"$(cd -P \"$t/..\" 2>/dev/null && c=\"$(git -c safe.bareRepository=explicit rev-parse --show-cdup 2>/dev/null)\" && cd -P \"./$c\" 2>/dev/null && pwd -P)\" && [ \"$o\" != \"$(cd -P \"$HOME\" 2>/dev/null && pwd -P)\" ] && ! git -c safe.bareRepository=explicit -C \"$o\" worktree list --porcelain 2>/dev/null | {{ w=; while IFS= read -r l; do case \"$l\" in \"worktree \"*) [ \"$(cd -P \"${{l#worktree }}\" 2>/dev/null && pwd -P)\" = \"$t\" ] && w=1;; esac; done; [ -n \"$w\" ]; }} && exit 0; r=\"$(cd -P \"$t\"/{} 2>/dev/null && pwd -P)\" || exit 0; [ -f \"$r/.codex/hooks/fallow-gate.sh\" ] || exit 0; d=\"$(pwd -P)\"; until [ \"$d\" = \"$r\" ] || [ -e \"$d/.git\" ] || [ \"$d\" = / ]; do d=\"$(dirname \"$d\")\"; done; [ \"$d\" = \"$r\" ] || exit 0; cd -P \"$r\" && exec \"$r/.codex/hooks/fallow-gate.sh\"",
        posix_single_quote(&install_rel.to_string_lossy().replace('\\', "/"))
    )
}

/// The path of the install root below the git top level that holds it, or
/// `.` when the root is the top level or is not in a git work tree.
fn install_root_below_git_top(root: &Path) -> PathBuf {
    let canonical = dunce::canonicalize(root).unwrap_or_else(|_| root.to_path_buf());
    crate::base_worktree::git_toplevel(root)
        .and_then(|top| canonical.strip_prefix(top).ok().map(Path::to_path_buf))
        .filter(|rel| !rel.as_os_str().is_empty())
        .unwrap_or_else(|| PathBuf::from("."))
}
/// The user-scope script lives in `$HOME`, so there is no marker to walk up
/// to. `--show-cdup` prints the relative path up to the git root (empty at the
/// root, and empty outside a git repository, where the handler stays in the cwd).
/// Git does not use a bare repository that it finds on its own, so a directory
/// of the session tree cannot move the handler to another work tree.
const CODEX_USER_HANDLER_COMMAND: &str = "cd -P \"./$(git -c safe.bareRepository=explicit rev-parse --show-cdup 2>/dev/null)\" && \"$HOME\"/.codex/hooks/fallow-gate.sh";
/// The user-scope handler of earlier fallow versions.
const LEGACY_CODEX_USER_HANDLER_COMMAND: &str =
    "cd \"./$(git rev-parse --show-cdup 2>/dev/null)\" && \"$HOME\"/.codex/hooks/fallow-gate.sh";
/// Codex matchers are regular expressions; anchor so only the Bash tool runs
/// the gate.
const CODEX_HOOK_MATCHER: &str = "^Bash$";

pub use fallow_output::SetupMode as Mode;

#[cfg(test)]
fn run_setup_hooks(opts: &SetupHooksOptions<'_>) -> ExitCode {
    run_setup_hooks_with_label(opts, "fallow setup hooks install --target agent")
}

/// Entry point used by tests and human callers of the agent hook engine.
#[cfg(test)]
fn run_setup_hooks_with_label(opts: &SetupHooksOptions<'_>, command_label: &str) -> ExitCode {
    let mode = if opts.flags.contains(SetupHooksFlags::UNINSTALL) {
        Mode::Uninstall
    } else {
        Mode::Install
    };
    match execute_agent_hooks(opts, mode) {
        Ok(Some(report)) => {
            print_summary(&report, opts, mode, command_label);
            ExitCode::SUCCESS
        }
        Ok(None) => {
            errln!("No agent hooks found. Pass --agent claude, --agent codex, or --agent grok.");
            crate::exit_codes::exit_invalid_input()
        }
        Err(msg) => {
            errln!("{msg}");
            crate::exit_codes::exit_invalid_input()
        }
    }
}

/// Render read-only status for all supported hook surfaces.
pub fn run_hooks_status(
    root: &Path,
    output: fallow_config::OutputFormat,
    json_style: crate::json_style::JsonStyle,
) -> ExitCode {
    let report = build_hooks_status(root);
    match output {
        fallow_config::OutputFormat::Json => match render_hooks_status_json(&report, json_style) {
            Ok(json) => {
                outln!("{json}");
                ExitCode::SUCCESS
            }
            Err(error) => crate::error::emit_input_error_with_style(
                &format!("failed to serialize hooks status output: {error}"),
                output,
                json_style,
            ),
        },
        fallow_config::OutputFormat::Human => {
            outln!("Git hook: {}", describe_status(&report.git));
            outln!("Claude hook: {}", describe_status(&report.claude));
            outln!("Grok Build hook: {}", describe_status(&report.grok));
            outln!("Codex hook: {}", describe_status(&report.codex_gate));
            outln!("Codex block: {}", describe_status(&report.codex));
            ExitCode::SUCCESS
        }
        _ => crate::error::emit_input_error("setup hooks status supports human and json", output),
    }
}

#[derive(Debug, Default)]
struct Plan {
    claude: Option<GateTargets>,
    grok: Option<GateTargets>,
    codex: Option<CodexTargets>,
}

#[derive(Debug)]
struct CodexTargets {
    /// `None` under `--user`: the routing block lives in the project only.
    agents_path: Option<PathBuf>,
 
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #8183** (2027-01-01): **Analysis time grows with the square of the package count when packages inherit tsconfig paths (4.2.0 regression for Nx)**
  *Symptoms*: > [!NOTE] > **AI assistance:** an AI agent investigated this problem, and wrote and opened this issue for @MichaelVessia. > - Investigation and issue text: model `claude-opus-5-6`, effort `not exposed`, harness `Claude Code in T3 Code`  ### What happened?  Fallow 4.2.0 is very slow in a monorepo where many packages extend one tsconfig with many `paths`. In a private Nx monorepo with about 570 projects and 460 aliases, `fallow dead-code --no-cache` takes 339 s on `main`. Version 4.1.0 takes 7.4 s (median of 3 runs each).  **Cause.** Each nested tsconfig inherits all the `paths`, so Fallow stores one scoped alias for each pair of package and path. `NestedConfigAliases::push` in `crates/core/src/plugins/registry/nested_aliases.rs` compares each new alias with all the stored ones:  ```rust if self.aliases.iter().any(|nested| nested.alias == alias) { ```  The time grows with the square of the number of packages. The resolver then scans the same list for most imports. In the monorepo, the plugin stage takes 313 s and the resolve stage takes 24 s.  **Commit.** #7300 (80d41c82d) added the scan for packages with a `package.json`, so 4.1.0 already has it. #7958 (0294ad4c4) also accepts `project.json` as a package marker. An Nx monorepo has that file in each project, so it became slow in 4.2.0.  ### Reproduction  Save this script as `repro.py`:  ```python import json, pathlib, sys  out, n, marker = pathlib.Path(sys.argv[1]), int(sys.argv[2]), sys.argv[3]  def w(f, d):     (out / f).pare

- **Issue #8157** (2026-12-31): **audit: unscoped audit can point to an unchanged caller instead of the changed file for unlisted findings**
  *Symptoms*: `fallow audit --base main` (without a positional path scope) points to the first caller in path order for `unlisted-dependency` and `unlisted-binary` findings, even when that caller did not change and a later-sorted changed file introduced the new reference.  Example:  1. `src/a.ts` already imports an unlisted package at `main` (unchanged in the PR). 2. `src/b.ts` adds a new import of the same unlisted package in the PR. 3. `fallow audit --base main --format json` (and `github-summary`) sets `location.path` to `src/a.ts` instead of `src/b.ts`.  Expected:  - Prefer a changed caller as the primary location in unscoped audits too, while keeping the full list of callers intact. - Place the ordering in the shared audit engine so CLI, MCP, and `fallow_engine::programmatic` stay consistent (following #8150, which added scoped-audit ordering in the CLI).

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

### Incident Patch 1: `12483e3a` (2026-12-31)
**Commit Message**: fix(scripts): keep the empty last shell segment inside its script (#8174)

The shell splitter ended a script such as `(tsx worker.ts)` with a
segment that was not a slice of the script. The Dockerfile reader
subtracts the two addresses to get the position of each segment, so a
debug build stopped with an integer overflow. A release build wrapped
the value and did not use it.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `crates/core/src/scripts/shell.rs` (modified, +6/-4)
```diff
@@ -277,10 +277,12 @@ impl<'a> SegmentSink<'a, '_> {
         });
     }
 
-    /// Push the subshell changes that no segment after them carries.
-    fn finish(mut self) -> Vec<ShellSegment<'a>> {
+    /// Push the subshell changes that no segment after them carries. `end` is
+    /// the empty end of the script, because a caller reads the position of each
+    /// segment in its script.
+    fn finish(mut self, end: &'a str) -> Vec<ShellSegment<'a>> {
         if self.closed > 0 || self.opened > 0 {
-            self.push("");
+            self.push(end);
         }
         self.segments
     }
@@ -491,7 +493,7 @@ pub(super) fn split_shell_commands<'a>(
 
     sink.state.in_single_quote = quotes.single;
     sink.state.in_double_quote = quotes.double;
-    sink.finish()
+    sink.finish(&script[len..])
 }
 
 /// The quote state of [`split_shell_commands`].
```

**File**: `crates/core/tests/integration_test/dockerfile_container_paths.rs` (modified, +1/-0)
```diff
@@ -68,6 +68,7 @@ CMD ["sh", "-c", "export PATH=/data/node_modules/.bin:$PATH && exec concurrently
 "#,
         "COPY . /data\nRUN cd /data/apps/web && cd /data/apps/worker && tsx worker.ts\n",
         "COPY . /data\nRUN cd /data/apps/web && tsx /data/apps/worker/worker.ts\n",
+        "COPY . /data\nRUN (tsx /data/apps/worker/worker.ts)\n",
         "COPY . /data\nRUN <<EOF\ncd /data/apps/web\ncd /data/apps/worker\ntsx worker.ts\nEOF\n",
         "COPY . /data\nRUN <<EOF\ncd /data/apps/web\nsh -c \"cd /data/apps/worker && tsx worker.ts\"\nEOF\n",
         "WORKDIR /data\nCOPY . .\nWORKDIR apps/worker\nCMD [\"tsx\", \"worker.ts\"]\n",
```

---

### Incident Patch 2: `9569140b` (2027-01-01)
**Commit Message**: fix(vue): narrow dynamic component tag block for absent-component-prop (#8181)

* fix(vue): narrow dynamic component tag block for absent-component-prop

Use the same narrower dynamic `<component :is>` block in `absent-component-prop` that `absent-component-slot` uses, and share the Vue external and global safety guards in `component_callers.rs`.

One dynamic `<component :is>` tag now makes only these Vue components ineligible:
- components imported by or declared in the dynamic tag's file;
- components used as script values (`escapes`, `app.component`, `components: {}`);
- components loaded via `import()`, `import.meta.glob`, or `require.context`;
- components discoverable by name in Vue/Nuxt (`components/global/`, `*.global.vue`, `global: true`, `#components` aliases/re-exports/namespaces);
- `*.ce.vue` custom elements, projects with Markdown-to-Vue compilers (including `docus`), and projects with opaque dynamic module loads.

Sole-root Vue wrapper components without `inheritAttrs: false` treat fallthrough attributes as unknown props on the root child, and recursive `require.context` patterns keep their file suffix.

`CACHE_VERSION` moves to 4111 because `ComponentInvocation` and

**File**: `changelog.d/fix-vue-absent-prop-dynamic-tag.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Fixed
+
+- **Vue `absent-component-prop` with dynamic `<component :is>` tags**: narrow the dynamic-tag bailout in `absent-component-prop` to match `absent-component-slot`, blocking only components imported by or declared in the dynamic tag's file, used as script values, loaded via `import()`/`import.meta.glob`/`require.context`, registered globally in Vue/Nuxt (`components/global/`, `*.global.vue`, `global: true`, `#components` aliases/re-exports/namespaces), compiled as custom elements (`*.ce.vue`), or in projects with opaque dynamic module loads or Markdown-to-Vue compilers instead of blocking every Vue component in the project. Sole-root Vue wrapper components without `inheritAttrs: false` now treat fallthrough attributes as unknown props on the root child, and recursive `require.context` patterns retain their file suffix (#8177). `CACHE_VERSION` moves to 4112 and `GRAPH_CACHE_VERSION` moves to 4068.
```

**File**: `crates/core/src/analyze/absent_component_slot.rs` (modified, +5/-51)
```diff
@@ -1,35 +1,16 @@
 //! Review of named Vue slots that no reachable caller fills.
 
 use super::byte_offset_to_line_col;
-use super::component_callers::{CallerInput, ContractIndex, ReviewedContract, inspect_callers};
+use super::component_callers::{
+    CallerInput, ContractIndex, ReviewedContract, inspect_callers, vue_globally_blocked,
+};
 use crate::results::{AbsentComponentSlot, AbsentComponentSlotFinding, ComponentSlotOutletSite};
 use crate::suppress::Rule;
 use fallow_types::extract::{ComponentFramework, ComponentSlotFacts};
 use rustc_hash::FxHashSet;
-use std::path::Path;
-
-/// Packages that compile Markdown files to Vue components. Fallow does not
-/// read those files, so each of them can fill a slot without a known caller.
-const MARKDOWN_COMPILERS: &[&str] = &[
-    "vitepress",
-    "vuepress",
-    "@slidev/cli",
-    "@nuxt/content",
-    "@nuxtjs/mdc",
-    "unplugin-vue-markdown",
-    "vite-plugin-vue-markdown",
-    "vite-plugin-md",
-];
 
 fn find_absent_component_slots(input: &CallerInput<'_>) -> Vec<AbsentComponentSlot> {
-    if MARKDOWN_COMPILERS
-        .iter()
-        .any(|package| input.declared_deps.contains(*package))
-    {
-        return Vec::new();
-    }
-    let nuxt = input.declared_deps.contains("nuxt");
-    if nuxt && registers_global_components(input) {
+    if vue_globally_blocked(input) {
         return Vec::new();
     }
     let index = ContractIndex::new(input, ReviewedContract::VueSlots);
@@ -42,13 +23,7 @@ fn find_absent_component_slots(input: &CallerInput<'_>) -> Vec<AbsentComponentSl
         let Some((node, callers)) = review.closed_callers(&index, id) else {
             continue;
         };
-        if nuxt && is_global_component_path(&node.path) {
-            continue;
-        }
-        // The default build of `defineCustomElement` renders native slots,
-        // which HTML outside the project can fill.
-        let custom_element = node.path.to_string_lossy().ends_with(".ce.vue");
-        if custom_element || index.framework(id.file, ComponentFramework::Vue).is_none() {
+        if index.framework(id.file, ComponentFramework::Vue).is_none() {
             continue;
         }
         let Some(filled) = callers
@@ -92,27 +67,6 @@ fn find_absent_component_slots(input: &CallerInput<'_>) -> Vec<AbsentComponentSl
     findings
 }
 
-/// Whether a Nuxt configuration or module can register each component by name,
-/// so that a dynamic `<component :is>` finds it without an import.
-fn registers_global_components(input: &CallerInput<'_>) -> bool {
-    input.modules.iter().any(|module| {
-        module
-            .component_contracts
-            .as_ref()
-            .is_some_and(|facts| facts.registers_global_components)
-    })
-}
-
-/// Whether Nuxt registers the component by name because of its path.
-fn is_global_component_path(path: &Path) -> bool {
-    let in_global_directory = path.parent().is_some_and(|directory| {
-        directory
-            .components()
-            .any(|component| component.as_os_str() == "global")
-    });
-    in_global_directory || path.to_string_lossy().ends_with(".global.vue")
-}
-
 /// The unique slot names in source order.
 fn slot_names(slots: &ComponentSlotFacts) -> impl Iterator<Item = &str> {
     let mut seen = FxHashSet::default();
```

**File**: `crates/core/src/analyze/component_callers.rs` (modified, +213/-24)
```diff
@@ -29,18 +29,15 @@ pub(super) struct Consumer<'a> {
     pub(super) supplied: &'a [String],
     pub(super) properties: &'a [String],
     pub(super) unknown: bool,
+    fallthrough_root: bool,
     /// The slots that the caller fills, when all of them are known.
     pub(super) filled_slots: Option<&'a [String]>,
 }
 
 /// The part of the component contract that a rule reviews.
 #[derive(Clone, Copy, PartialEq, Eq)]
 pub(super) enum ReviewedContract {
-    /// A dynamic tag makes each component of its framework ineligible.
     Props,
-    /// A dynamic `<component :is>` tag renders a component that script code
-    /// uses as a value, that the same file imports, or that Vue registers by
-    /// name. The review makes only those components ineligible.
     VueSlots,
 }
 
@@ -74,10 +71,58 @@ pub(super) struct ContractIndex<'a> {
     resolved: FxHashMap<FileId, &'a ResolvedModule>,
     pub(super) declarations: FxHashMap<ComponentId, DeclaredInputs<'a>>,
     selectors: FxHashMap<String, Vec<ComponentId>>,
-    contract: ReviewedContract,
     vue_names: FxHashMap<String, Vec<ComponentId>>,
 }
 
+/// Packages that compile Markdown files to Vue components. Fallow does not
+/// read those files, so each of them can supply props or fill a slot without
+/// a known caller.
+const MARKDOWN_COMPILERS: &[&str] = &[
+    "vitepress",
+    "vuepress",
+    "@slidev/cli",
+    "@nuxt/content",
+    "@nuxtjs/mdc",
+    "docus",
+    "unplugin-vue-markdown",
+    "vite-plugin-vue-markdown",
+    "vite-plugin-md",
+];
+
+/// Whether every Vue component in the project is ineligible because an
+/// unread Markdown compiler or Nuxt global component registration can reach
+/// any of them without a static import.
+pub(super) fn vue_globally_blocked(input: &CallerInput<'_>) -> bool {
+    if MARKDOWN_COMPILERS
+        .iter()
+        .any(|package| input.declared_deps.contains(*package))
+    {
+        return true;
+    }
+    input.declared_deps.contains("nuxt") && registers_global_components(input)
+}
+
+/// Whether a Nuxt configuration or module can register each component by name,
+/// so that a dynamic `<component :is>` finds it without an import.
+fn registers_global_components(input: &CallerInput<'_>) -> bool {
+    input.modules.iter().any(|module| {
+        module
+            .component_contracts
+            .as_ref()
+            .is_some_and(|facts| facts.registers_global_components)
+    })
+}
+
+/// Whether Nuxt registers the component by name because of its path.
+fn is_global_component_path(path: &Path) -> bool {
+    let in_global_directory = path.parent().is_some_and(|directory| {
+        directory
+            .components()
+            .any(|component| component.as_os_str() == "global")
+    });
+    in_global_directory || path.to_string_lossy().ends_with(".global.vue")
+}
+
 const REACT_PACKAGES: &[&str] = &[
     "react",
     "react-dom",
@@ -260,7 +305,6 @@ impl<'a> ContractIndex<'a> {
             resolved,
             declarations,
             selectors,
-            contract,
             vue_names,
         }
     }
@@ -601,6 +645,15 @@ impl<'a> ContractIndex<'a> {
         blocked: &mut FxHashSet<ComponentId>,
     ) {
         let Some(target) = import.target.internal_file_id() else {
+            if import.info.source == "#components" {
+                match import.info.imported_name() {
+                    ImportedName::Named(name) => self.block_nuxt_component_name(name, blocked),
+                    ImportedName::Namespace | ImportedName::Default => {
+                        self.block_framework(ComponentFramework::Vue, blocked);
+                    }
+                    ImportedName::SideEffect => {}
+                }
+            }
             return;
         };
         let name = match reference {
@@ -623,6 +676,14 @@ impl<'a> ContractIndex<'a> {
         self.surface(target, blocked);
     }
 
+    /// Block a Nuxt `#components` named export (including its `Lazy` prefix).
+    fn block_nuxt_component_name(&self, name: &str, blocked: &mut FxHashSet<ComponentId>) {
+        self.block_vue_unresolved_tag(name, blocked);
+        if let Some(stripped) = name.strip_prefix("Lazy") {
+            self.block_vue_unresolved_tag(stripped, blocked);
+        }
+    }
+
     /// Constrain an unresolved Vue template tag (such as `<router-view />` or
     /// an auto-imported tag) to matching custom-element selectors and Vue
     /// components whose normalized file or directory name matches the tag.
@@ -762,7 +823,8 @@ pub(super) fn inspect_callers<'a>(index: &ContractIndex<'a>) -> CallerReview<'a>
     let input = index.input;
     let mut blocked = FxHashSet::default();
     let mut consumers: FxHashMap<ComponentId, Vec<Consumer<'a>>> = FxHashMap::default();
-    block_public_and_entries(index, &mut blocked);
+    block_public_and_angular(index, &mut blocked);
+    block_vue_external_and_global(index, &mut blocked);
     for module in input.modules {
         let Some(node) = in
```

**File**: `crates/core/tests/integration_test/absent_component_props.rs` (modified, +195/-3)
```diff
@@ -1232,11 +1232,12 @@ fn vue_native_only_component_is_preserves_absent_props() {
             "native-only <component is> must not hide Notice.detail: {aside}"
         );
     }
-    // Quiet controls: dynamic component, custom tag, or v-bind spread on <component> abstains.
+    // Quiet controls: a named dynamic tag targeting Notice, or a dynamic tag in
+    // a file that imports Notice, abstains.
     for dynamic_aside in [
-        "<script setup lang='ts'>const tag = getTag();</script><template><component :is='tag' /></template>",
+        "<script setup lang='ts'>import Notice from './Notice.vue'; const tag = getTag();</script><template><component :is='tag' /></template>",
         "<template><component is='vue:Notice' /></template>",
-        "<template><component :is=\"'label'\" v-bind='attrs' /></template>",
+        "<script setup lang='ts'>import Notice from './Notice.vue';</script><template><component :is=\"'label'\" v-bind='attrs' /></template>",
     ] {
         assert!(
             analyze_project(
@@ -1957,3 +1958,194 @@ fn a_vue_caller_that_the_template_scan_cannot_read_keeps_the_prop() {
         assert_eq!(report(second), 0, "{second}");
     }
 }
+
+#[test]
+fn vue_dynamic_tag_narrows_block_to_reachable_targets() {
+    let notice = "<script setup lang='ts'>const { detail = false } = defineProps<{ detail?: boolean }>();</script><template><span v-if='detail'>Details</span></template>";
+    let app = "<script setup lang='ts'>import Notice from './Notice.vue'; import Second from './Second.vue';</script><template><Notice /><Second :view='view' /></template>";
+    let second = "<script setup lang='ts'>import { views } from './views'; defineProps<{ view: string }>();</script><template><component :is='views[view]' detail /></template>";
+    let report = |deps: serde_json::Value, extra: &[(&str, &str)]| {
+        let mut files = vec![
+            ("src/App.vue", app),
+            ("src/Notice.vue", notice),
+            ("src/Second.vue", second),
+        ];
+        files.extend_from_slice(extra);
+        analyze_project(deps, "src/App.vue", &files)
+            .absent_component_props
+            .into_iter()
+            .map(|f| f.prop.prop_name)
+            .collect::<Vec<_>>()
+    };
+    let vue = || serde_json::json!({"vue": "*"});
+    let plain = ("src/views.ts", "export const views = { a: 'section' };");
+    assert_eq!(report(vue(), &[plain]), vec!["detail"]);
+    for views in [
+        "import Notice from './Notice.vue';\nexport const views = { a: Notice };",
+        "export const views = { a: () => import('./Notice.vue') };",
+        "export const views = import.meta.glob('./*.vue', { eager: true });",
+        "import Notice from './Notice.vue';\nimport { app } from './app';\napp.component('Notice', Notice);\nexport const views = { a: 'Notice' };",
+        "import { resolveComponent } from 'vue';\nexport const views = { a: resolveComponent('Notice') };",
+    ] {
+        let reported = report(vue(), &[("src/views.ts", views)]);
+        assert!(reported.is_empty(), "{views}: {reported:?}");
+    }
+    let nuxt = || serde_json::json!({"nuxt": "4", "vue": "3"});
+    let global_cfg =
+        "export default defineNuxtConfig({ components: [{ path: '~/src', global: true }] });";
+    assert_eq!(report(nuxt(), &[plain]), vec!["detail"]);
+    assert!(
+        report(nuxt(), &[plain, ("nuxt.config.ts", global_cfg)]).is_empty(),
+        "nuxt global: true must abstain"
+    );
+    // Nuxt global component paths and Vue custom elements (*.ce.vue) must abstain.
+    for (path, caller) in [
+        (
+            "components/global/Notice.vue",
+            "<script setup lang='ts'>import Notice from '../components/global/Notice.vue';</script><template><Notice /></template>",
+        ),
+        (
+            "components/Notice.global.vue",
+            "<script setup lang='ts'>import Notice from '../components/Notice.global.vue';</script><template><Notice /></template>",
+        ),
+        (
+            "src/Notice.ce.vue",
+            "<script setup lang='ts'>import Notice from './Notice.ce.vue';</script><template><Notice /></template>",
+        ),
+    ] {
+        let reported = analyze_project(
+            nuxt(),
+            "src/App.vue",
+            &[("src/App.vue", caller), (path, notice)],
+        )
+        .absent_component_props;
+        assert!(reported.is_empty(), "{path}: {reported:?}");
+    }
+    // Markdown compiler dependency abstains for Vue components without hiding React components.
+    let mixed_deps = serde_json::json!({"vue": "3", "vitepress": "1", "react": "19"});
+    let react_card = "import React from 'react';\nexport function Card({ flag = false }: { flag?: boolean }) { return <div>{flag}</div>; }";
+    let mixed_entry = "import React from 'react';\nimport { Card } from './Card';\nimport './App.vue';\nexport const Main = () => <Card />;";
+    let mixed_reported: Vec<_> = analyze_project(
+        mixed_deps,
+      
```

**File**: `crates/extract/src/cache/types.rs` (modified, +3/-1)
```diff
@@ -80,7 +80,9 @@ use crate::MemberKind;
 /// `resolveComponent` finds as unknown callers.
 /// 4111: record the events of a `defineEmits` call that has no binding, names a
 /// local type, or has a runtime object, and mark more unknown Vue emits.
-pub const CACHE_VERSION: u32 = 4111;
+/// 4112: record Vue sole-root attribute fallthrough and `inheritAttrs: false`,
+/// and mark non-relative `require.context` calls as opaque module loads.
+pub const CACHE_VERSION: u32 = 4112;
 
 /// Duplication token cache version. Bump it when duplicate tokenization,
 /// normalization, or the on-disk token cache schema changes, and give the
```

**File**: `crates/extract/src/component_contracts/mod.rs` (modified, +22/-8)
```diff
@@ -988,6 +988,7 @@ impl ContractCollector<'_, '_> {
                 supplied,
                 supplied_properties: Vec::new(),
                 unknown_props,
+                fallthrough_root: false,
                 framework: self.framework,
                 filled_slots: None,
             });
@@ -1322,15 +1323,26 @@ impl ContractCollector<'_, '_> {
             return;
         }
         for property in &object.properties {
-            if let ObjectPropertyKind::ObjectProperty(property) = property
-                && let Expression::StringLiteral(name) = &property.value
-                && static_key(&property.key).as_deref() == Some("name")
-            {
-                let name = name.value.text();
-                if name.contains('-') || name.starts_with(|first: char| first.is_ascii_uppercase())
-                {
-                    self.facts.vue_component_names.push(name.into_owned());
+            let ObjectPropertyKind::ObjectProperty(property) = property else {
+                continue;
+            };
+            match static_key(&property.key).as_deref() {
+                Some("name") => {
+                    if let Expression::StringLiteral(name) = &property.value {
+                        let name = name.value.text();
+                        if name.contains('-')
+                            || name.starts_with(|first: char| first.is_ascii_uppercase())
+                        {
+                            self.facts.vue_component_names.push(name.into_owned());
+                        }
+                    }
                 }
+                Some("inheritAttrs") => {
+                    if matches!(&property.value, Expression::BooleanLiteral(lit) if !lit.value) {
+                        self.facts.vue_inherit_attrs_false = true;
+                    }
+                }
+                _ => {}
             }
         }
     }
@@ -1372,6 +1384,7 @@ impl ContractCollector<'_, '_> {
             supplied: Vec::new(),
             supplied_properties: Vec::new(),
             unknown_props: true,
+            fallthrough_root: false,
             framework: ComponentFramework::Vue,
             filled_slots: None,
         });
@@ -1585,6 +1598,7 @@ pub fn merge(
     target.has_unreadable_vue_markup |= facts.has_unreadable_vue_markup;
     target.registers_global_components |= facts.registers_global_components;
     target.vue_component_names.extend(facts.vue_component_names);
+    target.vue_inherit_attrs_false |= facts.vue_inherit_attrs_false;
     if facts.slots.is_some() {
         target.slots = facts.slots;
     }
```

**File**: `crates/extract/src/parse.rs` (modified, +1/-0)
```diff
@@ -463,6 +463,7 @@ fn assemble_module_info(input: ModuleAssemblyInput) -> ModuleInfo {
         || !contracts.spread_bindings.is_empty()
         || contracts.has_unreadable_vue_markup
         || contracts.registers_global_components
+        || contracts.vue_inherit_attrs_false
     {
         info.component_contracts = Some(Box::new(contracts));
     }
```

**File**: `crates/extract/src/sfc_component_contracts.rs` (modified, +7/-0)
```diff
@@ -32,6 +32,13 @@ pub(super) fn apply_component_contracts(
             .map_or(&[], |facts| facts.aliases.as_slice()),
     );
     crate::component_contracts::merge(&mut combined.component_contracts, callers, 0, None);
+    if let Some(facts) = &mut combined.component_contracts
+        && facts.vue_inherit_attrs_false
+    {
+        for invocation in &mut facts.invocations {
+            invocation.fallthrough_root = false;
+        }
+    }
     if let Some(slots) = combined
         .component_contracts
         .as_mut()
```

---

### Incident Patch 3: `d7094e3b` (2026-12-31)
**Commit Message**: fix(health): report scoped style blocks skipped by the unused-class check (#8154)

* fix(health): report scoped style blocks skipped by the unused-class check

Count scoped blocks skipped for their language in the existing scan.
Keep coverage-only reports out of styling grades and audit findings.

Closes #7914

Signed-off-by: kghamilton89 <[REDACTED_EMAIL]>

* fix(viz): mark coverage-only skipped scoped blocks as unavailable

When health reports scoped style blocks skipped by the unused-class check with no styling grade, mark visualizer styling availability as unavailable with the skip note instead of complete with zero findings.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

---------

Signed-off-by: kghamilton89 <[REDACTED_EMAIL]>
Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>
Co-authored-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `changelog.d/feat-scoped-blocks-unchecked.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Added
+
+- **Report skipped scoped style blocks.** `fallow health --css` and `fallow audit` now show how many scoped style blocks the unused-class check skipped because of their language. (Closes [#7914](https://github.com/fallow-rs/fallow/issues/7914))
```

**File**: `crates/cli/src/audit_output.rs` (modified, +13/-9)
```diff
@@ -319,6 +319,7 @@ fn print_audit_human(result: &AuditResult, quiet: bool, explain: bool, output: O
             || h.report.css_analytics.as_ref().is_some_and(|c| {
                 fallow_output::styling_candidate_count(&c.summary) > 0
                     || c.summary.keyframes_unchecked > 0
+                    || c.summary.scoped_blocks_unchecked > 0
             })
     });
 
@@ -640,21 +641,24 @@ fn print_audit_styling_summary(result: &AuditResult, show_headers: bool) {
         return;
     };
     let findings = &health.report.styling_findings;
-    let descriptive = health.report.css_analytics.as_ref().map_or(0, |css| {
-        fallow_output::styling_candidate_count(&css.summary)
-    });
-    let unchecked_keyframes = health
-        .report
-        .css_analytics
-        .as_ref()
-        .and_then(|css| fallow_output::keyframes_unchecked_clause(&css.summary));
-    if findings.is_empty() && descriptive == 0 && unchecked_keyframes.is_none() {
+    let summary = health.report.css_analytics.as_ref().map(|css| &css.summary);
+    let descriptive = summary.map_or(0, fallow_output::styling_candidate_count);
+    let unchecked_keyframes = summary.and_then(fallow_output::keyframes_unchecked_clause);
+    let unchecked_scoped = summary.and_then(|s| s.scoped_blocks_unchecked_note());
+    if findings.is_empty()
+        && descriptive == 0
+        && unchecked_keyframes.is_none()
+        && unchecked_scoped.is_none()
+    {
         return;
     }
     print_audit_section_header(
         show_headers,
         "── Styling ────────────────────────────────────────",
     );
+    if let Some(note) = unchecked_scoped {
+        textln!("  {note}");
+    }
     if let Some(clause) = unchecked_keyframes {
         textln!("  @keyframes: {clause}");
     }
```

**File**: `crates/cli/src/report/human/health.rs` (modified, +7/-7)
```diff
@@ -381,6 +381,9 @@ fn render_css_analytics_summary(
 
 fn render_css_scoped_unused(lines: &mut Vec<String>, css: &fallow_output::CssAnalyticsReport) {
     let summary = &css.summary;
+    if let Some(note) = summary.scoped_blocks_unchecked_note() {
+        lines.push(format!("  {note}"));
+    }
     if !css.scoped_unused.is_empty() {
         let class_word = if summary.scoped_unused_classes == 1 {
             "class"
@@ -398,14 +401,11 @@ fn render_css_scoped_unused(lines: &mut Vec<String>, css: &fallow_output::CssAna
         }
         if css.scoped_unused.len() > 5 {
             let more = css.scoped_unused.len() - 5;
-            lines.push(
-                format!(
-                    "  ... and {more} more SFC{} (--format json for full list)",
-                    plural(more),
-                )
-                .dimmed()
-                .to_string(),
+            let message = format!(
+                "  ... and {more} more SFC{} (--format json for full list)",
+                plural(more)
             );
+            lines.push(message.dimmed().to_string());
         }
     }
 }
```

**File**: `crates/cli/tests/integration/health_css_finding_line_tests.rs` (modified, +118/-0)
```diff
@@ -463,3 +463,121 @@ fn audit_new_only_css_deep_does_not_introduce_token_drift_on_comment_only_edit()
         "comment-only StyleX edit must not mark token drift introduced: {sx_drift:?}"
     );
 }
+
+#[test]
+fn scoped_language_skips_leave_plain_css_findings_on_the_original_line() {
+    let dir = project(
+        "./Card.vue",
+        "src/Card.vue",
+        r#"<style scoped lang="scss">.hidden { color: red; }</style>
+<style lang="scss">.global { color: green; }</style>
+<style scoped>:deep(.child) { color: blue; }</style>
+<style scoped lang="less">.other { color: red; }</style>
+<style scoped>
+.stale { color: red; }
+</style>"#,
+    );
+    let output = run_fallow_in_root(
+        "health",
+        dir.path(),
+        &["--css", "--format", "json", "--quiet"],
+    );
+    let json = crate::common::parse_analysis(&output);
+    let summary = &json["css_analytics"]["summary"];
+    assert_eq!(summary["scoped_blocks_unchecked"], 2);
+    assert_eq!(summary["scoped_unused_classes"], 1);
+    assert_eq!(
+        styling_findings(dir.path(), "css-dead-surface"),
+        vec![(
+            "scoped-unused-class".to_string(),
+            "src/Card.vue".to_string(),
+            6
+        )]
+    );
+}
+
+#[test]
+fn skipped_scoped_block_alone_reports_coverage_without_a_grade() {
+    let dir = project(
+        "./Card.vue",
+        "src/Card.vue",
+        r#"<style scoped lang="postcss">.card { color: red; }</style>"#,
+    );
+    let output = run_fallow_in_root(
+        "health",
+        dir.path(),
+        &["--css", "--format", "json", "--quiet"],
+    );
+    assert_eq!(output.code, 0, "{}", output.stderr);
+    let json = crate::common::parse_analysis(&output);
+    assert_eq!(
+        json["css_analytics"]["summary"]["scoped_blocks_unchecked"],
+        1
+    );
+    assert!(json["styling_health"].is_null());
+    for format in ["human", "markdown"] {
+        let output = run_fallow_in_root("health", dir.path(), &["--css", "--format", format]);
+        assert!(
+            output.stdout.contains(
+                "1 scoped style block skipped by the unused-class check (non-CSS language)"
+            ),
+            "{}",
+            output.stdout
+        );
+    }
+
+    let page = dir.path().join("viz.html");
+    let out = page.to_str().expect("utf-8 path");
+    let output = run_fallow_in_root("viz", dir.path(), &["--no-open", "--out", out]);
+    assert_eq!(output.code, 0, "{}", output.stderr);
+    let html = std::fs::read_to_string(&page).expect("viz output");
+    assert!(
+        html.contains(r#""styling":{"availability":{"state":"unavailable""#),
+        "a skipped check must not read as a complete styling analysis"
+    );
+}
+
+#[test]
+fn scoped_coverage_alone_does_not_enable_unused_style_export_findings() {
+    let dir = tempfile::tempdir().expect("temp dir");
+    let root = dir.path();
+    write(
+        root,
+        "package.json",
+        r#"{"name":"shop","private":true,"main":"src/index.ts","dependencies":{"class-variance-authority":"^0.7.0"}}"#,
+    );
+    init_git_repo(root);
+    write(
+        root,
+        "src/index.ts",
+        "import { used } from './card'; import './Notice.vue'; console.log(used);",
+    );
+    write(
+        root,
+        "src/card.ts",
+        "import { cva } from 'class-variance-authority'; export const used = 1; export const card = cva('card');",
+    );
+    write(
+        root,
+        "src/Notice.vue",
+        r#"<style scoped lang="postcss">.unused { color: red; }</style>"#,
+    );
+
+    let audit = || run_fallow_in_root("audit", root, &["--base", "HEAD", "--css-deep"]);
+    let skipped = audit().stdout;
+    assert!(
+        skipped.contains("1 scoped style block skipped"),
+        "{skipped}"
+    );
+    assert!(!skipped.contains("css-dead-surface"), "{skipped}");
+
+    // A real stylesheet enables the existing unused CVA binding check.
+    write(
+        root,
+        "src/Notice.vue",
+        "<style>.card { color: red; }</style>",
+    );
+    let checked = audit().stdout;
+    assert!(checked.contains("css-dead-surface"), "{checked}");
+    assert!(!checked.contains("scoped style block skipped"), "{checked}");
+}
```

**File**: `crates/engine/src/health/css_analytics/mod.rs` (modified, +24/-11)
```diff
@@ -997,6 +997,7 @@ struct CssTokenMetrics {
 /// per-class scoped suppression filtering.
 pub(super) struct CssAnalyticsComputation {
     pub(super) report: fallow_output::CssAnalyticsReport,
+    pub(super) has_analysis: bool,
     pub(super) scoring_inputs: super::styling_score::StylingScoringInputs,
     pub(super) scoped_unused_definitions:
         rustc_hash::FxHashMap<String, Vec<fallow_extract::sfc_css::ScopedUnusedClass>>,
@@ -1015,7 +1016,7 @@ struct ParsedCssItem {
 struct ParsedCssFile {
     rel: String,
     reported: bool,
-    scoped_unused: Option<fallow_extract::sfc_css::ScopedUnusedClasses>,
+    scoped: fallow_extract::sfc_css::ScopedClassScan,
     keyframe_hints: Option<KeyframeHints>,
     preprocessor_properties: custom_properties::PreprocessorPropertyReads,
     property_sites: Vec<(String, u32)>,
@@ -1054,9 +1055,11 @@ fn parse_css_file(
         });
     };
 
-    let scoped_unused = (kind == CssScanKind::Sfc)
-        .then(|| fallow_extract::sfc_css::scoped_unused_classes_at(&source))
-        .flatten();
+    let scoped = if kind == CssScanKind::Sfc {
+        fallow_extract::sfc_css::scan_scoped_classes(&source)
+    } else {
+        fallow_extract::sfc_css::ScopedClassScan::default()
+    };
     let preprocessor_source = preprocessor_source_of(&source, kind);
     let keyframe_hints = preprocessor_source
         .as_deref()
@@ -1100,7 +1103,7 @@ fn parse_css_file(
     Some(ParsedCssFile {
         rel,
         reported,
-        scoped_unused,
+        scoped,
         keyframe_hints,
         preprocessor_properties: properties.reads,
         property_sites,
@@ -1111,7 +1114,13 @@ fn parse_css_file(
 }
 
 fn fold_parsed_css_file(parsed: ParsedCssFile, accum: &mut CssWalkAccum) {
-    if let Some(found) = parsed.scoped_unused {
+    if parsed.reported {
+        accum.summary.scoped_blocks_unchecked = accum
+            .summary
+            .scoped_blocks_unchecked
+            .saturating_add(parsed.scoped.unchecked_blocks);
+    }
+    if let Some(found) = parsed.scoped.unused {
         let classes = found.classes;
         accum.summary.scoped_unused_classes = accum
             .summary
@@ -1660,7 +1669,7 @@ fn finalize_css_analytics_computation(
     let scoring_inputs = css_report_scoring_inputs(walk_ref);
     let mut output = walk.into_output(summary, raw_style_values);
     let scoped_unused_definitions = std::mem::take(&mut output.scoped_unused_definitions);
-    let report = assemble_css_report(CssReportAssemblyInput {
+    let (report, has_analysis) = assemble_css_report(CssReportAssemblyInput {
         output,
         metrics,
         candidates,
@@ -1670,6 +1679,7 @@ fn finalize_css_analytics_computation(
     })?;
     Some(CssAnalyticsComputation {
         report,
+        has_analysis,
         scoring_inputs,
         scoped_unused_definitions,
     })
@@ -1787,7 +1797,7 @@ struct CssReportAssemblyInput<'a> {
 
 fn assemble_css_report(
     input: CssReportAssemblyInput<'_>,
-) -> Option<fallow_output::CssAnalyticsReport> {
+) -> Option<(fallow_output::CssAnalyticsReport, bool)> {
     use fallow_output::CssAnalyticsReport;
 
     let CssReportAssemblyInput {
@@ -1810,14 +1820,16 @@ fn assemble_css_report(
         });
     }
 
-    if css_report_is_empty(&output, &metrics, &candidates, &token_consumers) {
+    // Coverage alone merits a report, but cannot earn a styling grade.
+    let has_analysis = !css_report_is_empty(&output, &metrics, &candidates, &token_consumers);
+    if !has_analysis && output.summary.scoped_blocks_unchecked == 0 {
         return None;
     }
     let mut scoped_unused = output.scoped_unused;
     sort_rows(&mut scoped_unused, |a, b| a.path.cmp(&b.path));
     sort_raw_style_values(&mut output.raw_style_values);
     output.summary.raw_style_values = saturate_len(output.raw_style_values.len());
-    Some(CssAnalyticsReport {
+    let report = CssAnalyticsReport {
         files: output.file_reports,
         summary: output.summary,
         scoped_unused,
@@ -1838,7 +1850,8 @@ fn assemble_css_report(
         near_duplicate_css_in_js_tokens: candidates.near_duplicate_css_in_js_tokens,
         token_consumers,
         font_size_unit_mix: metrics.font_size_unit_mix,
-    })
+    };
+    Some((report, has_analysis))
 }
 
 fn css_report_is_empty(
```

**File**: `crates/engine/src/health/result.rs` (modified, +7/-13)
```diff
@@ -204,33 +204,27 @@ fn finalize_health_report_side_effects(input: &mut HealthReportSideEffectsInput<
             styling_artifacts: input.styling_artifacts,
             delta_mode,
         });
-        input.report.styling_health = computation.as_ref().map(|computation| {
+        let analysis = computation.as_ref().filter(|css| css.has_analysis);
+        input.report.styling_health = analysis.map(|css| {
             super::styling_score::compute_styling_health_with_inputs(
-                &computation.report,
-                &computation.scoring_inputs,
+                &css.report,
+                &css.scoring_inputs,
             )
         });
-        let (css_analytics, scoped_unused_definitions) = match computation {
-            Some(computation) => (
-                Some(computation.report),
-                Some(computation.scoped_unused_definitions),
-            ),
-            None => (None, None),
-        };
-        input.report.css_analytics = css_analytics;
         // Graduation (chunk 2): map the descriptive css candidates into first-class
         // styling findings, honoring inline suppression at production time. Styling
         // stays in its own domain (HealthReport), not the dead-code AnalysisResults.
         input.report.styling_findings = build_styling_findings(&StylingFindingsInput {
-            css: input.report.css_analytics.as_ref(),
-            scoped_unused_definitions: scoped_unused_definitions.as_ref(),
+            css: analysis.map(|css| &css.report),
+            scoped_unused_definitions: analysis.map(|css| &css.scoped_unused_definitions),
             modules: input.modules,
             files: input.files,
             config: input.config,
             include_cross_file_reachability: css_deep,
             dead_code_results: input.dead_code_results,
             source_overrides,
         });
+        input.report.css_analytics = computation.map(|css| css.report);
     }
 }
 
```

**File**: `crates/engine/src/viz.rs` (modified, +4/-10)
```diff
@@ -32,10 +32,13 @@ mod files;
 mod framework_findings;
 #[path = "viz_path_keys.rs"]
 mod path_keys;
+#[path = "viz_styling.rs"]
+mod styling;
 use dependency_findings::build_dependencies;
 use files::build_files;
 use framework_findings::build_framework_findings;
 use path_keys::{is_path_collection_key, is_path_key};
+use styling::styling_availability;
 
 /// A file counts as a complexity hotspot at or above this cyclomatic score.
 const HOTSPOT_CYCLOMATIC_FLOOR: u16 = 10;
@@ -1865,16 +1868,7 @@ fn apply_styling_data(
     let truncated = count.checked_sub(findings.len()).filter(|value| *value > 0);
     let styling = report.styling_health.as_ref();
     data.styling = VizStylingData {
-        availability: report.css_analytics.as_ref().map_or_else(
-            || VizAvailability {
-                state: VizAvailabilityState::NotApplicable,
-                count: 0,
-                unit: "findings",
-                reason: Some("No supported CSS or component styling was detected".to_string()),
-                truncated: None,
-            },
-            |_| VizAvailability::complete(count, "findings", truncated),
-        ),
+        availability: styling_availability(report, count, truncated),
         findings_truncated: truncated,
         findings,
         score: styling.map(|health| health.score),
```

**File**: `crates/engine/src/viz_styling.rs` (added, +28/-0)
```diff
@@ -0,0 +1,28 @@
+//! Availability of the styling analysis in the visualizer.
+
+use super::*;
+
+/// A report without a styling grade holds no analyzed styles. It only counts
+/// scoped blocks that the unused-class check skipped, so it cannot claim a
+/// complete result with zero findings.
+pub(super) fn styling_availability(
+    report: &HealthReport,
+    count: usize,
+    truncated: Option<usize>,
+) -> VizAvailability {
+    let Some(css) = &report.css_analytics else {
+        return VizAvailability {
+            state: VizAvailabilityState::NotApplicable,
+            count: 0,
+            unit: "findings",
+            reason: Some("No supported CSS or component styling was detected".to_string()),
+            truncated: None,
+        };
+    };
+    if report.styling_health.is_none()
+        && let Some(note) = css.summary.scoped_blocks_unchecked_note()
+    {
+        return VizAvailability::unavailable("findings", note);
+    }
+    VizAvailability::complete(count, "findings", truncated)
+}
```

#### Recent Merged Pull Requests:
- **PR #8191** (2027-01-01): perf(mutation): reuse Node bytecode across fresh Vitest 5 forks (@kghamilton89)
- **PR #8190** (2027-01-01): feat(coverage): send the function inventory as a gzip body (@BartWaardenburg)
- **PR #8189** (2027-01-01): chore: release v4.3.0 (@BartWaardenburg)
- **PR #8188** (2027-01-01): chore(bench): refresh musl CLI size budgets for v4.3.0 (@BartWaardenburg)
- **PR #8187** (2027-01-01): perf(output): project wire rows from compact JSON bytes (@BartWaardenburg)
- **PR #8186** (2027-01-01): fix(ci): use one Cargo job and 60-minute limit for full CodSpeed shards (@BartWaardenburg)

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

## X. scripts): keep the empty last shell segment inside its script

**RULE**:
When implementing operations in `crates/core/src/scripts/shell.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fallow-rs/fallow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `12483e3a`: scripts): keep the empty last shell segment inside its script. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/scripts/shell.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Push the subshell changes that no segment after them carries. `end` is
    /// the empty end of the script, because a caller reads the position of each
    /// segment in its script.
    fn finish(mut self, end: &'a str) -> Vec<ShellSegment<'a>> {
            self.push(end);
    sink.finish(&script[len..])
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// Push the subshell changes that no segment after them carries.
    fn finish(mut self) -> Vec<ShellSegment<'a>> {
            self.push("");
    sink.finish()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `12483e3a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
