# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T18:23:46.103Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T18:23:46.103Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `1ebc336e`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T18:23:27.094Z  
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
> **Harvest Timestamp**: 2026-12-26T18:23:27.087Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Keep TypeScript and JavaScript codebases clean without reading every line. Catches dead code, duplication, architecture rule violations, import cycles, complexity hotspots, styling drift, and weak tests. Gates PRs and guides coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5600 stars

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
import json
import os
import re
import shlex
import subprocess
import sys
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

    if "SKIP_FALLOW_AGENT_GUARD=1" in command:
        return 0

    cwd = Path(str(payload.get("cwd") or os.getcwd())).resolve()
    repo = find_repo_root(cwd)
    if repo is None:
        return 0

    commands = command_positions(command)
    if commands is None:
        return 0

    if uses_foreign_fallow(commands):
        deny(
            "Use `cargo run --bin fallow --` (builds if needed) or `./target/debug/fallow` "
            "inside this checkout instead of an installed `fallow`. "
            "Set `SKIP_FALLOW_AGENT_GUARD=1` only when you intentionally need a different binary."
        )
        return 0

    if uses_unbounded_workspace_cargo(command, commands):
        deny(
            "Redirect full workspace cargo output to a log and return only the tail, for example "
            "`cargo test --workspace --lib --bins --tests --examples "
            "> /tmp/fallow-test.log 2>&1; tail -80 /tmp/fallow-test.log`."
        )

    return 0


def find_repo_root(cwd: Path) -> Path | None:
    try:
        out = subprocess.check_output(
            ["git", "rev-parse", "--show-toplevel"],
            cwd=cwd,
            text=True,
            stderr=subprocess.DEVNULL,
        ).strip()
    except (OSError, subprocess.CalledProcessError):
        return None

    root = Path(out).resolve()
    # Gate on a file that only this repository tracks, so the guard runs in
    # every clone and in CI, and stays off in other repositories.
    if (root / "crates" / "cli" / "AGENTS.md").is_file():
        return root
    return None


def command_positions(command: str) -> list[list[str]] | None:
    """Split a command line into the argv of each pipeline/list segment.

    shlex is quote-aware, so `echo "a && fallow b"` yields a single data token
    and never a command-position `fallow`. Returns None when the line cannot be
    tokenized (an unbalanced quote means we should not guess).
    """
    try:
        tokens = shlex.split(command, posix=True)
    except ValueError:
        return None

    segments: list[list[str]] = []
    current: list[str] = []
    for token in tokens:
        if token in SEPARATORS:
            if current:
                segments.append(current)
                current = []
        else:
            current.append(token)
    if current:
        segments.append(current)

    return [argv for argv in (strip_env(seg) for seg in segments) if argv]


def strip_env(segment: list[str]) -> list[str]:
    index = 0
    while index < len(segment) and ENV_ASSIGN.match(segment[index]):
        index += 1
    return segment[index:]


def uses_foreign_fallow(commands: list[list[str]]) -> bool:
    for argv in commands:
        name = Path(argv[0]).name
        if name == "fallow" and not is_local_target(argv[0]):
            return True
        if name in WRAPPERS and len(argv) >= 2 and argv[1] == "fallow":
            return True
    return False


def is_local_target(executable: str) -> bool:
    normalized = executable.replace("\\", "/")
    return (
        normalized.startswith("./target/")
        or normalized.startswith("target/")
        or "/target/" in normalized
    )


def uses_unbounded_workspace_cargo(command: str, commands: list[list[str]]) -> bool:
    cargo = next(
        (
            argv
            for argv in commands
            if Path(argv[0]).name == "cargo"
            and len(argv) >= 2
            and argv[1] in CARGO_NOISY
            and "--workspace" in argv
        ),
        None,
    )
    if cargo is None:
        return False
    return not output_is_bounded(command, commands)


def output_is_bounded(command: str, commands: list[list[str]]) -> bool:
    # A redirect (`> log`, `2>&1`) keeps output off the terminal entirely.
    if ">" in command:
        return True
    # A trailing pager (`| tail -80`) keeps only a slice in context. `tee` does
    # not count: it passes everything through to stdout.
    last = commands[-1]
    return Path(last[0]).name in BOUNDING_PAGERS


def deny(reason: str) -> None:
    print(
        json.dumps(
            {
                "hookSpecificOutput": {
                    "hookEventName": "PreToolUse",
                    "permissionDecision": "deny",
                    "permissionDecisionReason": reason,
                }
            }
        )
    )


if __name__ == "__main__":
    raise SystemExit(main())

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
            )
            .unwrap();
        }
        write_file(&root, &format!("src/legacy/module-{file_index}.ts"), source);
    }

    let fixture = EngineFixture {
        _temp_dir: temp_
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
    .map(|line| format!(":{}", clean(&text(line))))
    .unwrap_or_default();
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
    .map(text)
    .unwrap_or_default();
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
const FALLOW_GATE_POSIX_SUFFIX: &str = "/.claude/hooks/fallow-gate.sh";
const FALLOW_GATE_WINDOWS_SUFFIX: &str = "\\.claude\\hooks\\fallow-gate.sh";
const CLAUDE_HOOK_MATCHER: &str = "Bash";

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
const CODEX_GATE_POSIX_SUFFIX: &str = "/.codex/hooks/fallow-gate.sh";
const CODEX_GATE_WINDOWS_SUFFIX: &str = "\\.codex\\hooks\\fallow-gate.sh";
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
st
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7707** (2026-12-26): **facts.imports: deduplicate dynamic import rows expanded from local loader helpers**
  *Symptoms*: ### Problem  `facts.imports` emits multiple rows at the same `(path, line, col, source)` when a module calls a local dynamic-import loader helper more than once.  The extractor expands each call site of a local loader helper into a separate `dynamic_imports` entry with the same expression span and that call site's destructured names. `collect_runtime_import_facts` in `crates/engine/src/graph_queries.rs` emits one row per entry instead of grouping entries that share a non-empty span and source.  ### Example  ```ts async function loadAnalytics() {   return import('./analytics-signals'); }  export async function a() {   const { normalizeLedger } = await loadAnalytics();   return normalizeLedger(); }  export async function b() {   const { normalizeSignals } = await loadAnalytics();   return normalizeSignals(); } ```  Querying `facts.imports` for `src/lib/loader.ts` returns two `dynamic` rows at the same line and column with separate `names` arrays instead of one row with the merged imported names.  ### Expected behavior  Group `dynamic` rows in `collect_runtime_import_facts` by non-empty `(span.start, span.end, source)`:  - Merge distinct destructured names into one `names` array. - Keep `["*"]` when any call site uses whole-module access (empty `destructured_names`).

- **Issue #7664** (2026-12-25): **typeof import() in a JSDoc comment does not credit the exports of the module**
  *Symptoms*: In a JavaScript file, a JSDoc comment with `/** @type {typeof import("./a.js")} */` uses every export of `a.js`.  ### Current behavior Fallow reports each export of `a.js` as `unused-export`, and `fallow fix` offers to remove them.  ### Expected behavior The JSDoc `typeof import("./a.js")` form credits the exports of `a.js`, matching the TypeScript form (`let whole: typeof import("./a.js")`), which credits the exports since #7602.  Note: a JSDoc type that names one export (`typeof import("./a.js").name`) already credits that export.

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

### Incident Patch 1: `55135545` (2026-12-26)
**Commit Message**: fix: harden code-config evaluation, graph queries, pagination, and LSP staleness (#7736)

* fix: harden code-config evaluation, graph queries, pagination, and LSP staleness

Keep original workspace hints across custom rule execution and reject manifest drift or missing rule results. Track workspace lists in code-config memoization and run snapshots. Capture local extends chains (including symlinks) on code configs and retain failed evaluation inputs so LSP invalidates cached failures when missing files appear. Reconstruct glob-only files during base config replay and report unresolved comparisons when reconstruction fails. Propagate is_type_only for import type = require(...) and exclude OutOfThread URL references from dynamic import facts. Add a stable occurrence tie-breaker to trace_usage pagination cursors. Track hoisted ancestor node_modules declarations with unique absolute keys. Re-verify LSP document versions after code_lens spawn_blocking completes.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix: harden worker source sync, base replay staging, extends snapshots, and LSP staleness

Apply tracked-input error frames to the source code worker. Box WorkerError locati

**File**: `crates/cli/tests/integration/snapshots/integration__trace_dependency_usage_tests__trace_dependency_usage_human.snap` (modified, +1/-1)
```diff
@@ -35,7 +35,7 @@ expression: "redact_paths(&output.stdout, &root)"
     src/components/Badge.tsx:3:31  useSelector call via src/store/hooks.ts:useAppSelector
     src/components/Counter.tsx:5:16  useSelector call via src/store/hooks.ts:useAppSelector
     src/components/Counter.tsx:6:16  useSelector call via src/store/hooks.ts:useAppSelector
-  Next page: --cursor v1.65623334313337366165393762313737007372632f636f6d706f6e656e74732f436f756e7465722e74737800360031360063616c6c0075736553656c6563746f72007372632f73746f72652f686f6f6b732e74733a75736541707053656c6563746f720075736541707053656c6563746f7200
+  Next page: --cursor v1.65623334313337366165393762313737007372632f636f6d706f6e656e74732f436f756e7465722e74737800360031360063616c6c0075736553656c6563746f72007372632f73746f72652f686f6f6b732e74733a75736541707053656c6563746f720075736541707053656c6563746f72000030
 
   Files that import the users (depth 1, 4 file(s)):
     [1] src/components/Badge.tsx
```

**File**: `crates/code-mode/src/protocol.rs` (modified, +2/-0)
```diff
@@ -226,6 +226,8 @@ pub enum WorkerPayload {
         hint: Option<String>,
         #[serde(default)]
         location: Option<WireErrorLocation>,
+        #[serde(default)]
+        inputs: Option<WorkerInputs>,
     },
     Log {
         level: String,
```

**File**: `crates/code-mode/src/worker/fallow-code-worker.mjs` (modified, +34/-29)
```diff
@@ -863,6 +863,38 @@ async function handleEvalConfig(req, runtimeInfo) {
     fs: Object.freeze(createFsApi(canonicalRoot, recordedFiles, recordedGlobs, isSealed)),
   });
 
+  async function collectInputs() {
+    const moduleEntries = [];
+    for (const modPath of [...trackedModules].toSorted()) {
+      try {
+        const bytes = await fsp.readFile(modPath);
+        moduleEntries.push({ path: modPath, sha256: sha256Hex(bytes) });
+      } catch {
+        moduleEntries.push({ path: modPath, sha256: null });
+      }
+    }
+
+    const fileEntries = [...recordedFiles.entries()]
+      .toSorted(([a], [b]) => (a < b ? -1 : a > b ? 1 : 0))
+      .map(([filePath, hash]) => ({ path: filePath, sha256: hash }));
+
+    const globEntries = [...recordedGlobs.entries()]
+      .toSorted(([a], [b]) => (a < b ? -1 : a > b ? 1 : 0))
+      .map(([pattern, hash]) => ({ pattern, sha256: hash }));
+
+    const envEntries = [...recordedEnv.entries()]
+      .toSorted(([a], [b]) => (a < b ? -1 : a > b ? 1 : 0))
+      .map(([name, hash]) => ({ name, sha256: hash }));
+
+    return {
+      modules: moduleEntries,
+      files: fileEntries,
+      globs: globEntries,
+      env: envEntries,
+      bare_imports: bareImportSeen,
+    };
+  }
+
   try {
     const modUrl = pathToFileURL(canonicalConfig).href;
     const mod = await import(modUrl);
@@ -980,42 +1012,14 @@ async function handleEvalConfig(req, runtimeInfo) {
     await resolveFrameworkPlugins(working, ctx, configRelPath);
     const cleanedConfig = sanitizeJsonValue(working, "config", new Set());
 
-    const moduleEntries = [];
-    for (const modPath of [...trackedModules].toSorted()) {
-      try {
-        const bytes = await fsp.readFile(modPath);
-        moduleEntries.push({ path: modPath, sha256: sha256Hex(bytes) });
-      } catch {
-        moduleEntries.push({ path: modPath, sha256: null });
-      }
-    }
-
-    const fileEntries = [...recordedFiles.entries()]
-      .toSorted(([a], [b]) => (a < b ? -1 : a > b ? 1 : 0))
-      .map(([filePath, hash]) => ({ path: filePath, sha256: hash }));
-
-    const globEntries = [...recordedGlobs.entries()]
-      .toSorted(([a], [b]) => (a < b ? -1 : a > b ? 1 : 0))
-      .map(([pattern, hash]) => ({ pattern, sha256: hash }));
-
-    const envEntries = [...recordedEnv.entries()]
-      .toSorted(([a], [b]) => (a < b ? -1 : a > b ? 1 : 0))
-      .map(([name, hash]) => ({ name, sha256: hash }));
-
     sendFrame({
       kind: "eval_result",
       id: req.id,
       config: cleanedConfig,
       manifest: {
         rules: manifestRules,
       },
-      inputs: {
-        modules: moduleEntries,
-        files: fileEntries,
-        globs: globEntries,
-        env: envEntries,
-        bare_imports: bareImportSeen,
-      },
+      inputs: await collectInputs(),
     });
   } catch (err) {
     const code = err?.fallowCode ?? "eval_failed";
@@ -1028,6 +1032,7 @@ async function handleEvalConfig(req, runtimeInfo) {
       message: err instanceof Error ? err.message : String(err),
       hint,
       location,
+      inputs: await collectInputs(),
     });
   } finally {
     evalSealed = true;
```

**File**: `crates/code-mode/src/worker_host.rs` (modified, +233/-10)
```diff
@@ -80,6 +80,7 @@ pub struct WorkerErrorLocation {
 pub struct RunRulesRequest {
     pub eval: EvalConfigRequest,
     pub rules: Vec<RuleTarget>,
+    pub expected_manifest: Option<WorkerManifest>,
     pub rules_timeout: Duration,
     pub cancellation: Option<Arc<AtomicBool>>,
 }
@@ -91,11 +92,20 @@ impl RunRulesRequest {
         Self {
             eval,
             rules,
+            expected_manifest: None,
             rules_timeout: RULES_TIMEOUT,
             cancellation: None,
         }
     }
 
+    /// Require the worker's re-evaluated custom-rule manifest to match
+    /// `manifest` before executing rules.
+    #[must_use]
+    pub fn with_expected_manifest(mut self, manifest: WorkerManifest) -> Self {
+        self.expected_manifest = Some(manifest);
+        self
+    }
+
     /// Attach a cooperative cancellation flag that terminates the worker
     /// process tree when set.
     #[must_use]
@@ -132,8 +142,9 @@ pub struct WorkerError {
     pub kind: WorkerErrorKind,
     pub message: String,
     pub hint: Option<String>,
-    pub location: Option<WorkerErrorLocation>,
+    pub location: Option<Box<WorkerErrorLocation>>,
     pub stderr_tail: Option<String>,
+    pub inputs: Option<Box<WorkerInputs>>,
 }
 
 impl std::fmt::Display for WorkerError {
@@ -262,6 +273,7 @@ fn recv_frame_with_deadline(
                 )),
                 location: None,
                 stderr_tail: None,
+                inputs: None,
             });
         }
         match rx.recv_timeout(deadline - now) {
@@ -278,6 +290,7 @@ fn recv_frame_with_deadline(
                     hint: None,
                     location: None,
                     stderr_tail: None,
+                    inputs: None,
                 });
             }
             Ok(ReaderEvent::InvalidFrame(err)) => {
@@ -287,6 +300,7 @@ fn recv_frame_with_deadline(
                     hint: None,
                     location: None,
                     stderr_tail: None,
+                    inputs: None,
                 });
             }
             Ok(ReaderEvent::Eof) => {
@@ -296,6 +310,7 @@ fn recv_frame_with_deadline(
                     hint: None,
                     location: None,
                     stderr_tail: None,
+                    inputs: None,
                 });
             }
             Ok(ReaderEvent::IoError(err)) => {
@@ -305,6 +320,7 @@ fn recv_frame_with_deadline(
                     hint: None,
                     location: None,
                     stderr_tail: None,
+                    inputs: None,
                 });
             }
             Err(mpsc::RecvTimeoutError::Timeout) => {
@@ -320,6 +336,7 @@ fn recv_frame_with_deadline(
                     )),
                     location: None,
                     stderr_tail: None,
+                    inputs: None,
                 });
             }
             Err(mpsc::RecvTimeoutError::Disconnected) => {
@@ -329,6 +346,7 @@ fn recv_frame_with_deadline(
                     hint: None,
                     location: None,
                     stderr_tail: None,
+                    inputs: None,
                 });
             }
         }
@@ -362,6 +380,7 @@ fn resolve_supported_runtime()
             )),
             location: None,
             stderr_tail: None,
+            inputs: None,
         }),
         RuntimeLookup::NotFound => Err(WorkerError {
             kind: WorkerErrorKind::RuntimeNotFound,
@@ -373,6 +392,7 @@ fn resolve_supported_runtime()
             ),
             location: None,
             stderr_tail: None,
+            inputs: None,
         }),
     }
 }
@@ -399,6 +419,7 @@ where
         hint: None,
         location: None,
         stderr_tail: None,
+        inputs: None,
     })?;
 
     let mut command = build_worker_command(&runtime, parsed_version, &installed.entry());
@@ -417,6 +438,7 @@ where
         hint: None,
         location: None,
         stderr_tail: None,
+        inputs: None,
     })?;
 
     let terminator = child.process_tree_terminator();
@@ -508,18 +530,90 @@ where
     F: FnMut(&HostQueryItem) -> Result<serde_json::Value, String>,
 {
     with_worker_process(&request.eval, |stdin, stdout_rx, nonce, terminator| {
-        let _eval = run_eval_exchange(
+        let eval = run_eval_exchange(
             stdin,
             stdout_rx,
             nonce,
             &request.eval,
             terminator.clone(),
             request.cancellation.as_ref(),
         )?;
-        run_rules_exchange(stdin, stdout_rx, nonce, request, terminator, &mut on_query)
+        validate_rules_manifest(&eval.manifest, request)?;
+        let result =
+            run_rules_exchange(stdin, stdout_rx, nonce, request, terminator, &mut on_query)?;
+        validate_rules_result(&result, request)?;
+        Ok(result)
     })
 }
 
+fn validate_rules_manifest(
+    actual: &WorkerManifest,
+    request: &RunRulesRequest,
+) -> Result<(), WorkerError> {
+    if let Some(expected) = &request.e
```

**File**: `crates/config/src/config/code_config.rs` (modified, +37/-1)
```diff
@@ -114,7 +114,18 @@ pub struct CodeEnvInput {
     pub sha256: Option<String>,
 }
 
-/// All filesystem, module, and environment inputs observed while evaluating a code config.
+/// One discovered workspace passed to `ctx.workspaces` during code-config
+/// evaluation.
+#[derive(Debug, Clone, PartialEq, Eq, PartialOrd, Ord)]
+pub struct CodeWorkspaceInput {
+    /// Workspace package name.
+    pub name: String,
+    /// Root-relative workspace path using forward slashes.
+    pub root: String,
+}
+
+/// All filesystem, module, environment, and workspace inputs observed while
+/// evaluating a code config.
 #[derive(Debug, Clone, Default, PartialEq, Eq)]
 pub struct CodeInputs {
     /// Local module files loaded by the config, sorted by path.
@@ -125,6 +136,8 @@ pub struct CodeInputs {
     pub globs: Vec<CodeGlobInput>,
     /// Environment variables read through `ctx.env.get`, sorted by name.
     pub env: Vec<CodeEnvInput>,
+    /// Discovered workspaces passed to `ctx.workspaces`, sorted by `(root, name)`.
+    pub workspaces: Vec<CodeWorkspaceInput>,
     /// Whether the config imported at least one bare package specifier.
     pub bare_imports: bool,
 }
@@ -138,6 +151,18 @@ pub struct CodeRuntimeInfo {
     pub version: String,
 }
 
+/// One local `extends` file observed while loading a code config, capturing
+/// its lexical path, resolved canonical target, and read-time bytes.
+#[derive(Debug, Clone, PartialEq, Eq)]
+pub struct CodeExtendsSnapshot {
+    /// Lexical absolute path as referenced in `extends` (preserves symlinks).
+    pub path: PathBuf,
+    /// Resolved canonical target at parse time, if resolvable.
+    pub canonical: Option<PathBuf>,
+    /// File bytes captured at parse time, if readable within the size bound.
+    pub bytes: Option<Vec<u8>>,
+}
+
 /// Non-JSON state attached to a loaded [`crate::FallowConfig`] and
 /// [`crate::ResolvedConfig`] produced from a code config.
 #[derive(Debug, Clone, PartialEq, Eq)]
@@ -152,6 +177,9 @@ pub struct CodeConfigState {
     pub config_path: PathBuf,
     /// Additional module-resolution fallback roots captured from the host.
     pub fallback_roots: Vec<PathBuf>,
+    /// Local `extends` files resolved after evaluating the code config,
+    /// capturing each lexical entry path, canonical target, and parse-time bytes.
+    pub extends_files: Vec<CodeExtendsSnapshot>,
     /// Whether the worker had `module.registerHooks` active during evaluation.
     pub load_hook: bool,
 }
@@ -217,6 +245,9 @@ impl CodeConfigState {
                 env.sha256.as_deref().unwrap_or("<unset>"),
             ));
         }
+        for ws in &self.inputs.workspaces {
+            parts.push(format!("ws:{}:{}", ws.root, ws.name));
+        }
         let refs: Vec<&str> = parts.iter().map(String::as_str).collect();
         Some(fallow_types::identity::fnv1a64_parts(&refs))
     }
@@ -243,6 +274,7 @@ pub fn validate_code_custom_rules(
             hint: None,
             location: None,
             stderr_tail: None,
+            inputs: None,
         })
     };
     let mut seen: rustc_hash::FxHashSet<(&str, &str)> = rustc_hash::FxHashSet::default();
@@ -376,6 +408,8 @@ pub struct CodeConfigError {
     pub location: Option<CodeConfigErrorLocation>,
     /// Optional bounded stderr tail (never exposed on MCP or LSP).
     pub stderr_tail: Option<String>,
+    /// Tracked config inputs observed before an evaluation failure, when available.
+    pub inputs: Option<Box<CodeInputs>>,
 }
 
 impl CodeConfigError {
@@ -395,6 +429,7 @@ impl CodeConfigError {
             ),
             location: None,
             stderr_tail: None,
+            inputs: None,
         }
     }
 
@@ -411,6 +446,7 @@ impl CodeConfigError {
             hint: Some("Import the file from fallow.config.ts instead.".to_owned()),
             location: None,
             stderr_tail: None,
+            inputs: None,
         }
     }
 }
```

**File**: `crates/config/src/config/extends_resolver.rs` (modified, +53/-2)
```diff
@@ -11,7 +11,7 @@ use super::extends_entry::{
 };
 use super::{
     ConfigFormat, ConfigLoadOptions, HTTP_PREFIX, HTTPS_PREFIX, MAX_EXTENDS_DEPTH, NPM_PREFIX,
-    RemoteExtendsFetcher, migration, normalize_url_for_dedup, parse_config_to_value_in,
+    RemoteExtendsFetcher, migration, normalize_url_for_dedup, parse_config_to_value_and_bytes_in,
     remote_config_display, resolve_npm_package, starts_with_url_prefix,
 };
 
@@ -39,6 +39,11 @@ pub(super) struct ExtendsResolver {
     pub(super) resolved: FxHashMap<ConfigResourceId, ResolvedConfig>,
     /// The canonical local files that the walk reads, in read order.
     pub(super) local_files: Vec<PathBuf>,
+    /// Lexical local `extends` targets with their canonical targets and
+    /// parse-time bytes, recorded before canonical deduplication or reuse.
+    pub(super) local_extends_snapshots: Vec<crate::config::CodeExtendsSnapshot>,
+    /// Exact raw bytes read when parsing each canonical local config file.
+    parsed_local_bytes: FxHashMap<PathBuf, Vec<u8>>,
     /// The merge order of each source that is resolving now, innermost
     /// last. It is empty when the walk does not record the merge order. See
     /// [`MergeOrder`].
@@ -111,6 +116,8 @@ impl ExtendsResolver {
             active: FxHashSet::default(),
             resolved: FxHashMap::default(),
             local_files: Vec::new(),
+            local_extends_snapshots: Vec::new(),
+            parsed_local_bytes: FxHashMap::default(),
             order_frames: Vec::new(),
             merge_order: MergeOrder::default(),
             record_merge_order: false,
@@ -185,6 +192,37 @@ impl ExtendsResolver {
         parent.append(&order.0);
     }
 
+    fn record_local_extends_entry(&mut self, path: &Path) {
+        let abs = std::path::absolute(path).unwrap_or_else(|_| path.to_path_buf());
+        if self
+            .local_extends_snapshots
+            .iter()
+            .any(|entry| entry.path == abs)
+        {
+            return;
+        }
+        let canonical = dunce::canonicalize(&abs).ok();
+        let bytes = canonical
+            .as_ref()
+            .and_then(|canon| self.parsed_local_bytes.get(canon).cloned());
+        self.local_extends_snapshots
+            .push(crate::config::CodeExtendsSnapshot {
+                path: abs,
+                canonical,
+                bytes,
+            });
+    }
+
+    fn record_parsed_local_bytes(&mut self, canonical: &Path, bytes: Vec<u8>) {
+        for entry in &mut self.local_extends_snapshots {
+            if entry.canonical.as_deref() == Some(canonical) {
+                entry.bytes = Some(bytes.clone());
+            }
+        }
+        self.parsed_local_bytes
+            .insert(canonical.to_path_buf(), bytes);
+    }
+
     pub(super) fn resolve_local(
         &mut self,
         path: &Path,
@@ -196,13 +234,19 @@ impl ExtendsResolver {
                 path.display()
             ));
         }
+        if depth > 0 {
+            self.record_local_extends_entry(path);
+        }
         let canonical = dunce::canonicalize(path).map_err(|e| {
             miette::miette!(
                 "Config file not found or unresolvable: {}: {}",
                 path.display(),
                 e
             )
         })?;
+        if depth > 0 {
+            self.record_local_extends_entry(&canonical);
+        }
         if let Some(confined) = &self.confined_root
             && depth > 0
             && !canonical.starts_with(confined)
@@ -314,7 +358,9 @@ impl ExtendsResolver {
                 }
             }
         } else {
-            parse_config_to_value_in(path, inside)?
+            let (parsed, bytes) = parse_config_to_value_and_bytes_in(path, inside)?;
+            self.record_parsed_local_bytes(path, bytes);
+            parsed
         };
         let extends = extract_extends(&mut value, &path.display().to_string())?;
         self.local_values
@@ -361,6 +407,11 @@ impl ExtendsResolver {
             })
             .collect::<Result<Vec<_>, _>>()
             .map_err(outside_error)?;
+        for target in &targets {
+            if let ExtendsTarget::Local(target_path) = target {
+                self.record_local_extends_entry(target_path);
+            }
+        }
         let targets = keep_last_entries(targets, extends_target_key);
         check_extends_count(targets.len(), &path.display().to_string()).map_err(outside_error)?;
         let mut merged = serde_json::Value::Object(serde_json::Map::new());
```

**File**: `crates/config/src/config/mod.rs` (modified, +3/-3)
```diff
@@ -71,9 +71,9 @@ pub(crate) use boundaries::{expand_boundary_preset, wildcard_placement_error};
 pub use code_config::{
     CODE_CONFIG_ENV, CodeConfigAccess, CodeConfigError, CodeConfigErrorKind,
     CodeConfigErrorLocation, CodeConfigEvaluation, CodeConfigEvaluator, CodeConfigRequest,
-    CodeConfigState, CodeConfigTrust, CodeEnvInput, CodeFileInput, CodeGlobInput, CodeInputs,
-    CodeManifest, CodeRuleMeta, CodeRuntimeInfo, code_error_from_report,
-    parse_code_config_trust_value, validate_code_custom_rules,
+    CodeConfigState, CodeConfigTrust, CodeEnvInput, CodeExtendsSnapshot, CodeFileInput,
+    CodeGlobInput, CodeInputs, CodeManifest, CodeRuleMeta, CodeRuntimeInfo, CodeWorkspaceInput,
+    code_error_from_report, parse_code_config_trust_value, validate_code_custom_rules,
 };
 pub use config_globs::{ConfigGlobs, path_below};
 pub use config_regex::{compile_config_regex, config_regex_error_reason};
```

**File**: `crates/config/src/config/parsing.rs` (modified, +35/-2)
```diff
@@ -147,16 +147,39 @@ fn parse_config_to_value_in(
     path: &Path,
     inside: bool,
 ) -> Result<serde_json::Value, miette::Report> {
+    parse_config_to_value_and_bytes_in(path, inside).map(|(value, _)| value)
+}
+
+/// Reads `path` once and returns both the parsed JSON value and the exact raw
+/// bytes that were parsed.
+fn parse_config_to_value_and_bytes_in(
+    path: &Path,
+    inside: bool,
+) -> Result<(serde_json::Value, Vec<u8>), miette::Report> {
     // An `extends` target can be outside the project by design, so the read
     // has no root check. It still refuses devices and very large files, and
     // the parse errors below name a position but never quote the file.
-    let content = fallow_io::read_guard::read_to_string_bounded(
+    let bytes = fallow_io::read_guard::read_bytes_bounded(
         path,
         fallow_io::read_guard::DEFAULT_MAX_READ_BYTES,
     )
     .map_err(|e| miette::miette!("Failed to read config file: {e}"))?;
+    let content = String::from_utf8(bytes.clone()).map_err(|e| {
+        miette::miette!(
+            "Failed to read config file {}: invalid UTF-8: {e}",
+            path.display()
+        )
+    })?;
     let content = content.trim_start_matches('\u{FEFF}');
+    let value = parse_config_str_to_value_in(path, content, inside)?;
+    Ok((value, bytes))
+}
 
+fn parse_config_str_to_value_in(
+    path: &Path,
+    content: &str,
+    inside: bool,
+) -> Result<serde_json::Value, miette::Report> {
     match ConfigFormat::from_path(path) {
         ConfigFormat::Toml => {
             let toml_value: toml::Value = crate::toml_input::from_str(content).map_err(|e| {
@@ -952,7 +975,17 @@ impl FallowConfig {
         resolver.project_root = Some(source_root);
         let mut merged = resolver.resolve_local(path, 0)?;
         let production_sources = std::mem::take(&mut resolver.production_sources);
-        let code_state = resolver.code_state.take();
+        let mut code_state = resolver.code_state.take();
+        if let Some(state) = &mut code_state {
+            let mut extends_files: Vec<super::CodeExtendsSnapshot> = resolver
+                .local_extends_snapshots
+                .into_iter()
+                .filter(|entry| entry.path.as_path() != state.config_path.as_path())
+                .collect();
+            extends_files.sort_by(|a, b| a.path.cmp(&b.path));
+            extends_files.dedup_by(|a, b| a.path == b.path);
+            state.extends_files = extends_files;
+        }
         if base == root {
             super::path_base::normalize_anchors(&mut merged);
             let mut config =
```

---

### Incident Patch 2: `89f2612b` (2026-12-26)
**Commit Message**: feat(security): track named oRPC handlers and RPC middleware inputs (#7722)

Extend named RPC handler tracking from tRPC to oRPC .handler and .route
callbacks so module-scope functions and arrows reading opts.input or
destructuring input emit source-backed orpc.input candidates while
keeping opts.context and shadowed builders or callback names silent.

Classify top-level oRPC builder calls before tRPC in both inline and
named dispatch so *Procedure oRPC builders stay orpc.input and ignored
oRPC calls never fall through to tRPC. Track the second input parameter
of inline and named oRPC .use and .middleware callbacks, support
standalone t.middleware / trpc.middleware callbacks in tRPC, and bump
CACHE_VERSION to 4060 and SECURITY_BASE_SNAPSHOT_CACHE_VERSION to 4008.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `changelog.d/feat-7315-orpc-named-handler-middleware-input.md` (added, +6/-0)
```diff
@@ -0,0 +1,6 @@
+### Added
+
+- **`fallow security` tracks named oRPC procedure handlers, oRPC middleware inputs, and standalone tRPC middleware.**
+  Named module-scope callbacks passed to oRPC `.handler` and `.route` methods now emit source-backed `orpc.input` candidates for parameter-object and destructured `input` reads, while keeping `opts.context` and shadowed bindings silent.
+  Inline and named callbacks passed to oRPC `.use` and `.middleware` record their second `input` parameter as `orpc.input`, and standalone `t.middleware` callbacks record `trpc.input` for parameter-object, destructured, and named callbacks.
+  (Fixes [#7315](https://github.com/fallow-rs/fallow/issues/7315))
```

**File**: `crates/core/tests/integration_test/security_request_receivers.rs` (modified, +131/-0)
```diff
@@ -203,3 +203,134 @@ export const orpcProc = os.handler((opts) => {
         );
     }
 }
+
+#[test]
+fn trpc_and_orpc_param_object_named_handlers_and_middleware_produce_source_backed_candidates() {
+    let dir = tempfile::tempdir().expect("tempdir");
+    let root = dir.path();
+    std::fs::create_dir(root.join("src")).expect("src dir");
+    std::fs::write(
+        root.join("package.json"),
+        r#"{"name":"rpc-param-object","main":"src/index.ts","dependencies":{"@trpc/server":"^11.0.0","@orpc/server":"^1.0.0"}}"#,
+    )
+    .expect("package.json");
+    let source = r#"import { exec } from "node:child_process";
+import { initTRPC } from "@trpc/server";
+import { os } from "@orpc/server";
+
+const t = initTRPC.create();
+
+function runTrpc(opts) {
+  exec(opts.input.cmd); // trpc-named-hit
+}
+
+function runOrpc(opts) {
+  exec(opts.input.cmd); // orpc-named-hit
+}
+
+function runOrpcCtx(opts) {
+  exec(opts.context.cmd); // orpc-ctx-safe
+}
+
+function orpcMw({ context, next }, input) {
+  exec(input.cmd); // orpc-mw-named-hit
+  return next();
+}
+
+export const router = t.router({
+  foundDestructured: t.procedure.mutation(({ input }) => exec(input.cmd)),
+  foundParamObj: t.procedure.mutation((opts) => exec(opts.input.cmd)),
+  foundQuery: t.procedure.query((opts) => exec(opts.input.cmd)),
+  foundSub: t.procedure.subscription((opts) => exec(opts.input.cmd)),
+  foundMw: t.procedure.use((opts) => exec(opts.input.cmd)),
+  foundNamed: t.procedure.mutation(runTrpc),
+  safeCtx: t.procedure.mutation((opts) => exec(opts.ctx.cmd)),
+});
+
+export const orpcInline = os.handler((opts) => exec(opts.input.cmd));
+export const orpcNamed = os.input(schema).handler(runOrpc);
+export const orpcCtxSafe = os.handler(runOrpcCtx);
+export const orpcMwInline = os.use(({ context, next }, input) => {
+  exec(input.cmd); // orpc-mw-inline-hit
+  return next();
+});
+export const orpcMwNamed = os.use(orpcMw);
+"#;
+    std::fs::write(root.join("src/index.ts"), source).expect("index.ts");
+
+    let config = create_config_with_rules(root.to_path_buf(), |rules| {
+        super::common::enable_security_group(rules, "security-sinks");
+    });
+    let results = crate::run(&config).expect("analysis should succeed");
+
+    let source_backed_lines: Vec<u32> = results
+        .security_findings
+        .iter()
+        .filter(|finding| finding.source_backed)
+        .map(|finding| finding.line)
+        .collect();
+
+    let line_for = |needle: &str| -> u32 {
+        let idx = source
+            .lines()
+            .position(|line| line.contains(needle))
+            .unwrap_or_else(|| panic!("`{needle}` not found"));
+        u32::try_from(idx + 1).expect("line fits u32")
+    };
+
+    for expected in [
+        "trpc-named-hit",
+        "orpc-named-hit",
+        "orpc-mw-named-hit",
+        "foundDestructured:",
+        "foundParamObj:",
+        "foundQuery:",
+        "foundSub:",
+        "foundMw:",
+        "orpcInline =",
+        "orpc-mw-inline-hit",
+    ] {
+        assert!(
+            source_backed_lines.contains(&line_for(expected)),
+            "expected `{expected}` to be source-backed, got lines {source_backed_lines:?}"
+        );
+    }
+
+    for excluded in ["orpc-ctx-safe", "safeCtx:"] {
+        assert!(
+            !source_backed_lines.contains(&line_for(excluded)),
+            "`{excluded}` must not produce a source-backed finding, got lines {source_backed_lines:?}"
+        );
+    }
+}
+
+#[test]
+fn non_trpc_mutation_without_package_dependency_stays_silent() {
+    let dir = tempfile::tempdir().expect("tempdir");
+    let root = dir.path();
+    std::fs::create_dir(root.join("src")).expect("src dir");
+    std::fs::write(
+        root.join("package.json"),
+        r#"{"name":"no-rpc","main":"src/index.ts","dependencies":{}}"#,
+    )
+    .expect("package.json");
+    std::fs::write(
+        root.join("src/index.ts"),
+        r#"import { exec } from "node:child_process";
+export const run = custom.procedure.mutation((opts) => exec(opts.input.cmd));
+"#,
+    )
+    .expect("index.ts");
+    let config = create_config_with_rules(root.to_path_buf(), |rules| {
+        super::common::enable_security_group(rules, "security-sinks");
+    });
+    let results = crate::run(&config).expect("analysis should succeed");
+    assert!(
+        results
+            .security_findings
+            .iter()
+            .all(|finding| !finding.source_backed),
+        "non-tRPC `.mutation((opts) => ...)` without `@trpc/server` must stay silent: {:#?}",
+        results.security_findings
+    );
+}
```

**File**: `crates/engine/src/programmatic/runtime/security.rs` (modified, +2/-1)
```diff
@@ -753,7 +753,8 @@ fn apply_security_gate(
 /// Version 4006 adds `@orpc/server` procedure input sources and validation
 /// controls (#6751). A snapshot without them misses oRPC tainted sinks.
 /// Version 4007 tracks optional-chained parameter-object input reads (#7334).
-const SECURITY_BASE_SNAPSHOT_CACHE_VERSION: u32 = 4007;
+/// Version 4008 tracks named oRPC procedure handlers and oRPC middleware inputs (#7315).
+const SECURITY_BASE_SNAPSHOT_CACHE_VERSION: u32 = 4008;
 
 #[derive(Debug, Clone, Default)]
 struct SecurityKeySnapshot {
```

**File**: `crates/extract/src/cache/types.rs` (modified, +1/-1)
```diff
@@ -12,7 +12,7 @@ use crate::MemberKind;
 /// extraction semantics change, and give the reason in the commit message and
 /// the CHANGELOG. A stale version serves old extraction results from a warm
 /// cache. The `assert_cached_type_size!` guards below catch shape changes.
-pub(super) const CACHE_VERSION: u32 = 4059;
+pub(super) const CACHE_VERSION: u32 = 4060;
 
 /// Duplication token cache version. Bump it when duplicate tokenization,
 /// normalization, or the on-disk token cache schema changes, and give the
```

**File**: `crates/extract/src/tests/js_ts/security_sources.rs` (modified, +73/-0)
```diff
@@ -732,6 +732,79 @@ fn trpc_procedure_param_object_bindings_and_destructuring() {
     );
 }
 
+#[test]
+fn trpc_standalone_middleware_tracks_param_object_destructured_and_named_callbacks() {
+    let info = parse_ts(
+        r"
+        import { initTRPC } from '@trpc/server';
+        import { exec } from 'node:child_process';
+
+        const t = initTRPC.create();
+
+        function runMw(opts) {
+            exec(opts.input.cmd);
+            return opts.next();
+        }
+
+        export const mwParamObj = t.middleware((opts) => {
+            exec(opts.input.cmd);
+            return opts.next();
+        });
+        export const mwDestructured = t.middleware(({ input, next }) => {
+            exec(input.cmd);
+            return next();
+        });
+        export const mwNamed = t.middleware(runMw);
+        export const mwCtxOnly = t.middleware((opts) => {
+            exec(opts.ctx.cmd);
+            return opts.next();
+        });
+        ",
+    );
+    let trpc_sinks: Vec<_> = info
+        .security_sinks()
+        .iter()
+        .filter(|s| s.arg_source_paths.iter().any(|p| p == "trpc.input"))
+        .collect();
+    assert_eq!(
+        trpc_sinks.len(),
+        2,
+        "expected 2 trpc.input sinks (mwParamObj and mwNamed), got {}: {:#?}",
+        trpc_sinks.len(),
+        info.security_sinks()
+    );
+    assert!(
+        info.tainted_bindings()
+            .iter()
+            .any(|b| b.local == "input" && b.source_path == "trpc.input"),
+        "expected destructured input binding from t.middleware"
+    );
+}
+
+#[test]
+fn non_trpc_middleware_receivers_stay_silent() {
+    let info = parse_ts(
+        r"
+        import { exec } from 'node:child_process';
+
+        export const a = pipeline.middleware((ctx) => exec(ctx.input.cmd));
+        export const b = builder.middleware(({ input }) => exec(input));
+        ",
+    );
+    assert!(
+        info.security_sinks()
+            .iter()
+            .all(|s| s.arg_source_paths.iter().all(|p| p != "trpc.input")),
+        "unrelated .middleware receiver must not emit trpc.input sink"
+    );
+    assert!(
+        info.tainted_bindings()
+            .iter()
+            .all(|b| b.source_path != "trpc.input"),
+        "unrelated .middleware receiver must not emit trpc.input binding"
+    );
+}
+
 /// Issue #1843: dense minified bundles reuse short identifiers across thousands
 /// of scopes, so the module-wide, name-keyed `tainted_bindings` set grew
 /// super-linearly (the O(n) dedup + per-ident chain scans compounding into a
```

**File**: `crates/extract/src/tests/orpc_security.rs` (modified, +263/-0)
```diff
@@ -233,3 +233,266 @@ fn parameter_object_input_reaches_a_sink() {
         assert_eq!(sink_reads_orpc_input(call), expected, "{call}");
     }
 }
+
+fn module_has_orpc_input_source(source: &str) -> bool {
+    let module = parse_ts(source);
+    let sink_has_source = module.security_sinks().iter().any(|sink| {
+        sink.arg_source_paths
+            .iter()
+            .any(|path| path == "orpc.input")
+    });
+    let binding_has_source = module
+        .tainted_bindings()
+        .iter()
+        .any(|binding| binding.source_path == "orpc.input");
+    sink_has_source || binding_has_source
+}
+
+#[test]
+fn named_handlers_record_orpc_input_sources() {
+    for (form, source, expected) in [
+        (
+            "named function handler with parameter object",
+            r#"import { execSync } from "node:child_process";
+            import { os } from "@orpc/server";
+            function run(opts) { execSync(opts.input.cmd); }
+            export const p = os.handler(run);"#,
+            true,
+        ),
+        (
+            "named arrow handler after input chain",
+            r#"import { execSync } from "node:child_process";
+            import { os } from "@orpc/server";
+            const run = (opts) => execSync(opts.input.cmd);
+            export const p = os.input(schema).handler(run);"#,
+            true,
+        ),
+        (
+            "named function handler with destructured input",
+            r#"import { execSync } from "node:child_process";
+            import { os } from "@orpc/server";
+            function run({ input }) { execSync(input.cmd); }
+            export const p = os.handler(run);"#,
+            true,
+        ),
+        (
+            "named handler on derived const builder",
+            r#"import { execSync } from "node:child_process";
+            import { os } from "@orpc/server";
+            const authed = os.use(auth);
+            function run(opts) { execSync(opts.input.cmd); }
+            export const p = authed.input(schema).handler(run);"#,
+            true,
+        ),
+        (
+            "named handler on contract implementer",
+            r#"import { execSync } from "node:child_process";
+            import { implement } from "@orpc/server";
+            const implementer = implement(contract);
+            function run(opts) { execSync(opts.input.cmd); }
+            export const p = implementer.users.find.handler(run);"#,
+            true,
+        ),
+        (
+            "named handler on route",
+            r#"import { execSync } from "node:child_process";
+            import { os } from "@orpc/server";
+            function run(opts) { execSync(opts.input.cmd); }
+            export const p = os.route({ path: "/x" }, run);"#,
+            true,
+        ),
+        (
+            "named handler on required builder",
+            r#"const { execSync } = require("node:child_process");
+            const { os: o } = require("@orpc/server");
+            function run(opts) { execSync(opts.input.cmd); }
+            exports.p = o.handler(run);"#,
+            true,
+        ),
+        (
+            "named handler reading context stays silent",
+            r#"import { execSync } from "node:child_process";
+            import { os } from "@orpc/server";
+            function run(opts) { execSync(opts.context.cmd); }
+            export const p = os.handler(run);"#,
+            false,
+        ),
+        (
+            "shadowed parameter os does not register named handler",
+            r#"import { execSync } from "node:child_process";
+            import { os } from "@orpc/server";
+            function run(opts) { execSync(opts.input.cmd); }
+            export const f = (os) => os.handler(run);"#,
+            false,
+        ),
+        (
+            "block-shadowed os does not register named handler",
+            r#"import { execSync } from "node:child_process";
+            import { os } from "@orpc/server";
+            function run(opts) { execSync(opts.input.cmd); }
+            { const os = other(); os.handler(run); }"#,
+            false,
+        ),
+    ] {
+        assert_eq!(module_has_orpc_input_source(source), expected, "{form}");
+    }
+}
+
+#[test]
+fn middleware_records_second_param_orpc_input_and_excludes_context() {
+    for (form, source, expected) in [
+        (
+            "inline use middleware reads second input parameter",
+            r#"import { execSync } from "node:child_process";
+            import { os } from "@orpc/server";
+            export const p = os.use(({ context, next }, input) => {
+                execSync(input.cmd);
+                return next();
+            });"#,
+            true,
+        ),
+        (
+            "inline middleware helper destructures second input parameter",
+            r#"import { execSync } from "node:child_process";
+            import { os } from "@orpc/server";
+            export const mw = os.middleware((opts, { cmd }) => {
+        
```

**File**: `crates/extract/src/visitor/mod.rs` (modified, +2/-2)
```diff
@@ -1350,8 +1350,8 @@ pub(crate) struct ModuleInfoExtractor {
     param_object_sources: Vec<ParamObjectFrame>,
     /// Pending parameter-object sources keyed by callback `span.start`.
     pending_param_object_sources: FxHashMap<u32, (String, &'static str, &'static str)>,
-    /// Module-scope identifiers passed as tRPC procedure handler callbacks.
-    trpc_named_handlers: FxHashSet<String>,
+    /// Module-scope identifiers passed as tRPC or oRPC handler/middleware callbacks.
+    named_rpc_handlers: FxHashMap<String, visit_impl::NamedRpcHandlerKind>,
     /// Direct sink arguments recognized as sanitizer calls.
     sanitized_sink_args: Vec<SanitizedSinkArg>,
     /// Defensive control call sites for security surface output.
```

**File**: `crates/extract/src/visitor/visit_impl.rs` (modified, +1/-0)
```diff
@@ -98,6 +98,7 @@ mod visit_object_helpers;
 mod visit_package_resolution;
 #[path = "visit_impl_param_sources.rs"]
 mod visit_param_sources;
+pub(in crate::visitor) use visit_param_sources::NamedRpcHandlerKind;
 #[path = "visit_impl_passed_on_locals.rs"]
 mod visit_passed_on_locals;
 #[path = "visit_impl_pinia.rs"]
```

---

### Incident Patch 3: `581ba4a8` (2026-12-26)
**Commit Message**: fix: resolve CLI, watch, JUnit, coverage, hook, and plugin edge cases (#7738)

* fix: resolve CLI, watch, JUnit, coverage, hook, and plugin edge cases

Check package subpaths in has_only_types so fallow fix drops erased imports of declarations-only subpaths instead of writing broken bare imports.

Resolve relative baseline paths in watch so bare filenames do not pass an empty parent directory to the file watcher.

Preserve JUnit suite durations when testcases omit time, reject truncated JUnit XML, reject reversed Vitest/Jest timestamps and empty test file rows, canonicalize symlinked absolute timing paths, reject all-dot git SHAs, count Unicode characters for length limits, and validate the test-cost-report response envelope.

Mark filesystem read path references (readFileSync, readFile, and related APIs) as AssetReference so text reads do not grant transitive test execution coverage. Bump CACHE_VERSION to 4066 and GRAPH_CACHE_VERSION to 4055.

Skip quoted read-only arguments in fallow-gate.sh, strip carriage returns before command classification, and surface missing gate launchers in setup agent status when jq is installed.

Normalize relative Jest --config paths, apply script --r

**File**: `action/scripts/check-run.sh` (modified, +2/-1)
```diff
@@ -137,7 +137,8 @@ if [ "${FALLOW_WORKFLOW_ANNOTATIONS:-false}" = "true" ] \
     POST_DECISION_FILE="$CHECK_RUN_DECISION_FILE"
   else
     rm -f -- "$CHECK_RUN_DECISION_FILE"
-    POST_DECISION_FILE="$PR_DECISION_FILE"
+    echo "::warning::Skipped the Fallow check run: failed to strip annotations from decision file"
+    exit 0
   fi
 fi
 
```

**File**: `crates/cli/src/agent_install/status.rs` (modified, +66/-2)
```diff
@@ -27,6 +27,8 @@ enum GateBlocker {
     NativeReaderUnverified,
     /// The installed native gate differs from the verified managed template.
     ModifiedNativeGate,
+    /// `jq` is available, but no `fallow` launcher exists for the gate to run.
+    LauncherMissing { local_only: bool },
     /// PATH resolves a different fallow than this build, and the gate runs
     /// what PATH resolves because the project has no local launcher.
     PathVersion(String),
@@ -102,6 +104,7 @@ impl GateRuntime {
         if matches!(native, Some((_, NativeGateState::Modified))) {
             return Some(GateBlocker::ModifiedNativeGate);
         }
+        let local_only = self.local_only_gates.iter().any(|gate| gate == path);
         if self.jq_missing {
             match native {
                 Some((_, NativeGateState::Available)) => {}
@@ -111,8 +114,10 @@ impl GateRuntime {
                 }
                 _ => return Some(GateBlocker::JqMissing),
             }
+        } else if matches!(native, Some((_, NativeGateState::Missing))) {
+            return Some(GateBlocker::LauncherMissing { local_only });
         }
-        if self.local_only_gates.iter().any(|gate| gate == path) {
+        if local_only {
             return None;
         }
         self.path_version.clone().map(GateBlocker::PathVersion)
@@ -894,6 +899,14 @@ fn hook_row(
         Some(GateBlocker::NativeReaderUnverified) => {
             parts.push("a native reader launcher is present, but its runtime is unverified; status does not execute project launchers or package managers".to_string());
         }
+        Some(GateBlocker::LauncherMissing { local_only: true }) => {
+            parts.push("local-only gate cannot find a project-local fallow launcher (node_modules/.bin/fallow), so git writes will fail until fallow is installed in the project".to_string());
+        }
+        Some(GateBlocker::LauncherMissing { local_only: false }) => {
+            parts.push(
+                "the gate cannot find a fallow launcher in the project or on PATH".to_string(),
+            );
+        }
         Some(GateBlocker::PathVersion(version)) => {
             parts.push(format!(
                 "PATH resolves fallow {version}, and the gate runs that, not this build"
@@ -1003,6 +1016,27 @@ fn push_gate_next_actions(surfaces: &[SurfaceStatus], scope: &str, next: &mut Ve
             mutating: false,
         });
     }
+    if let Some(local_only) = surfaces.iter().find_map(|row| match &row.blocker {
+        Some(GateBlocker::LauncherMissing { local_only }) => Some(*local_only),
+        _ => None,
+    }) {
+        next.push(NextAction {
+            id: "gate-launcher-missing",
+            command: if local_only {
+                "npm install --save-dev fallow".to_string()
+            } else {
+                "fallow --version".to_string()
+            },
+            reason: if local_only {
+                "The local-only agent gate requires a project-local fallow launcher (node_modules/.bin/fallow) or Yarn PnP. Install fallow in this project so git commits and pushes can be audited."
+                    .to_string()
+            } else {
+                "The agent gate cannot find a fallow binary in the project or on PATH. Install fallow so git commits and pushes can be audited."
+                    .to_string()
+            },
+            mutating: local_only,
+        });
+    }
     if let Some(version) = surfaces.iter().find_map(|row| match &row.blocker {
         Some(GateBlocker::PathVersion(version)) => Some(version.clone()),
         _ => None,
@@ -1504,7 +1538,7 @@ mod tests {
             jq_missing: false,
             native_gates: vec![(
                 ".claude/hooks/fallow-gate.sh".to_string(),
-                NativeGateState::Missing,
+                NativeGateState::Available,
             )],
             local_only_gates: vec![".claude/hooks/fallow-gate.sh".to_string()],
             path_version: Some("3.17.0".to_string()),
@@ -1517,6 +1551,36 @@ mod tests {
         );
         assert_eq!(row.state, SurfaceState::Installed);
         assert_eq!(row.blocker, None);
+
+        let missing_runtime = GateRuntime {
+            jq_missing: false,
+            native_gates: vec![(
+                ".claude/hooks/fallow-gate.sh".to_string(),
+                NativeGateState::Missing,
+            )],
+            local_only_gates: vec![".claude/hooks/fallow-gate.sh".to_string()],
+            path_version: Some("3.17.0".to_string()),
+        };
+        let missing_row = hook_row(
+            Some(Harness::Claude),
+            &claude_gate(Some(env!("CARGO_PKG_VERSION"))),
+            false,
+            &missing_runtime,
+        );
+        assert_eq!(missing_row.state, SurfaceState::Stale);
+        assert_eq!(
+            missing_row.blocker,
+            Some(GateBlocker::LauncherMissing { local_only: true })
+        );
+        let actions = status_next_actions(&[missing_row], None);
+        let mi
```

**File**: `crates/cli/src/doctor/sequential.rs` (modified, +19/-2)
```diff
@@ -45,6 +45,7 @@ struct RunScope {
     changed_workspaces: Option<String>,
     changed_since: Option<String>,
     production: bool,
+    positional_paths: Vec<String>,
 }
 
 type ScopeBuckets = Vec<(RunScope, Vec<&'static str>)>;
@@ -184,6 +185,13 @@ fn check_github_workflow_file(root: &Path, rel_path: &str, checks: &mut Vec<Doct
     let Ok(doc) = fallow_config::yaml::parse(&text) else {
         return;
     };
+    let workflow_default_dir = doc
+        .root()
+        .get("defaults")
+        .and_then(|d| d.get("run"))
+        .and_then(|r| r.get("working-directory"))
+        .and_then(YamlNode::as_str)
+        .map_or("", str::trim);
     let Some(jobs) = doc.root().get("jobs").and_then(YamlNode::as_mapping) else {
         return;
     };
@@ -194,13 +202,20 @@ fn check_github_workflow_file(root: &Path, rel_path: &str, checks: &mut Vec<Doct
         let Some(steps) = job_val.get("steps").and_then(YamlNode::as_sequence) else {
             continue;
         };
-        check_github_job_steps(rel_path, job_name, steps, checks);
+        let job_default_dir = job_val
+            .get("defaults")
+            .and_then(|d| d.get("run"))
+            .and_then(|r| r.get("working-directory"))
+            .and_then(YamlNode::as_str)
+            .map_or(workflow_default_dir, str::trim);
+        check_github_job_steps(rel_path, job_name, job_default_dir, steps, checks);
     }
 }
 
 fn check_github_job_steps<'a>(
     rel_path: &str,
     job_name: &str,
+    default_working_dir: &str,
     steps: impl Iterator<Item = YamlNode<'a>>,
     checks: &mut Vec<DoctorCheck>,
 ) {
@@ -212,7 +227,7 @@ fn check_github_job_steps<'a>(
         let working_dir = step
             .get("working-directory")
             .and_then(YamlNode::as_str)
-            .map_or("", str::trim);
+            .map_or(default_working_dir, str::trim);
         let condition = normalize_github_if(step.get("if").and_then(YamlNode::scalar_text));
         for (scope, invocations) in extract_scoped_invocations(run_script, working_dir) {
             merge_job_bucket(&mut buckets, &condition, scope, invocations);
@@ -531,6 +546,8 @@ fn parse_subcommand_and_scope<'a>(args: &[(usize, &'a str)]) -> (Option<&'a str>
         }
         if subcommand.is_none() {
             subcommand = Some(word);
+        } else {
+            scope.positional_paths.push(normalize_path(word));
         }
         index += 1;
     }
```

**File**: `crates/cli/src/doctor/sequential_shell.rs` (modified, +29/-1)
```diff
@@ -148,7 +148,35 @@ impl<'a> ShellScanner<'a> {
             self.handle_newline();
             return;
         }
-        if matches!(byte, b';' | b'|' | b'&' | b'(' | b')') {
+        if byte == b'&' {
+            if self.i > 0 && matches!(self.bytes[self.i - 1], b'>' | b'<') {
+                self.current.push('&');
+                self.i += 1;
+                self.at_word_start = false;
+                return;
+            }
+            match self.bytes.get(self.i + 1) {
+                Some(&b'&') => {
+                    self.flush();
+                    self.i += 2;
+                    self.at_word_start = true;
+                }
+                Some(&b'>') => {
+                    self.current.push_str("&>");
+                    self.i += 2;
+                    self.at_word_start = false;
+                }
+                _ => {
+                    // Single `&` runs the preceding command in the background
+                    // in parallel rather than sequentially.
+                    self.current.clear();
+                    self.i += 1;
+                    self.at_word_start = true;
+                }
+            }
+            return;
+        }
+        if matches!(byte, b';' | b'|' | b'(' | b')') {
             self.flush();
             self.i += 1;
             self.at_word_start = true;
```

**File**: `crates/cli/src/doctor/sequential_tests.rs` (modified, +72/-0)
```diff
@@ -443,3 +443,75 @@ fn ignores_trace_queries_and_line_continuations() {
     let warnings = run_check(root.path());
     assert!(warnings.is_empty(), "got: {warnings:#?}");
 }
+
+#[test]
+fn preserves_positional_paths_background_jobs_and_github_job_defaults() {
+    let root = tempfile::tempdir().expect("temp root");
+    std::fs::write(
+        root.path().join("package.json"),
+        r#"{
+  "scripts": {
+    "distinct-paths": "fallow dead-code foo && fallow health bar",
+    "parallel-jobs": "fallow health & fallow dead-code & wait"
+  }
+}"#,
+    )
+    .expect("write package.json");
+    let wf_dir = root.path().join(".github/workflows");
+    std::fs::create_dir_all(&wf_dir).expect("create workflows dir");
+    std::fs::write(
+        wf_dir.join("defaults.yml"),
+        r"on: push
+jobs:
+  distinct-dirs:
+    runs-on: ubuntu-latest
+    defaults:
+      run:
+        working-directory: x
+    steps:
+      - run: fallow health
+      - run: fallow dead-code
+        working-directory: .
+  same-dirs:
+    runs-on: ubuntu-latest
+    defaults:
+      run:
+        working-directory: x
+    steps:
+      - run: fallow health
+      - run: fallow dead-code
+        working-directory: x
+",
+    )
+    .expect("write workflow");
+
+    let warnings = run_check(root.path());
+    assert_eq!(warnings.len(), 1, "got: {warnings:#?}");
+    assert!(
+        warnings[0].message.contains("job 'same-dirs'"),
+        "expected only same-dirs warning, got: {}",
+        warnings[0].message
+    );
+}
+
+#[test]
+fn fd_redirection_with_ampersand_is_not_treated_as_background_job() {
+    let root = tempfile::tempdir().expect("temp root");
+    std::fs::write(
+        root.path().join("package.json"),
+        r#"{
+  "scripts": {
+    "check": "fallow dead-code 2>&1 && fallow health 2>&1"
+  }
+}"#,
+    )
+    .expect("write package.json");
+
+    let warnings = run_check(root.path());
+    assert_eq!(warnings.len(), 1, "got: {warnings:#?}");
+    assert!(
+        warnings[0].message.contains("dead-code, health"),
+        "{}",
+        warnings[0].message
+    );
+}
```

**File**: `crates/cli/src/global_option_support.rs` (modified, +96/-52)
```diff
@@ -1124,59 +1124,103 @@ pub fn rejected_option(
         path.as_str()
     };
     let decisions = command == "audit" && leaf.get_flag("decisions");
-    GLOBAL_OPTION_SUPPORT.iter().find_map(|row| {
-        // The decision report shares the audit scope but does not use
-        // the audit baseline or file sinks.
-        let (support, decided_by) = if decisions {
-            let support = match row.option {
-                "--report-only"
-                | "--type-aware-project"
-                | "--diff-stdin"
-                | "--ci"
-                | "--fail-on-findings"
-                | "--fail-on-stale-baseline"
-                | "--fail-on-parse-error" => Support::Supported,
-                "--summary" => Support::Rejected {
-                    message: "Use --summary with the audit report or --brief. Remove --summary for --decisions.",
-                },
-                _ if modes::analysis_option(row.option) => row.support_for("audit"),
-                _ => row.default,
-            };
-            (support, "audit --decisions")
-        } else if command.starts_with("hooks gate-runtime") {
-            (row.support_for("setup hooks"), "hooks gate-runtime")
-        } else {
-            row.lookup(command)
+    let ctx = OptionCheckContext {
+        root,
+        leaf,
+        command,
+        decisions,
+        output,
+    };
+    GLOBAL_OPTION_SUPPORT
+        .iter()
+        .find_map(|row| check_option_row(row, &ctx, true))
+        .or_else(|| {
+            GLOBAL_OPTION_SUPPORT
+                .iter()
+                .find_map(|row| check_option_row(row, &ctx, false))
+        })
+}
+
+struct OptionCheckContext<'a> {
+    root: &'a clap::Command,
+    leaf: &'a ArgMatches,
+    command: &'a str,
+    decisions: bool,
+    output: OutputFormat,
+}
+
+fn resolve_row_support<'a>(
+    row: &GlobalOptionSupport,
+    command: &'a str,
+    decisions: bool,
+) -> (Support, &'a str) {
+    if decisions {
+        let support = match row.option {
+            "--report-only"
+            | "--type-aware-project"
+            | "--diff-stdin"
+            | "--ci"
+            | "--fail-on-findings"
+            | "--fail-on-stale-baseline"
+            | "--fail-on-parse-error" => Support::Supported,
+            "--summary" => Support::Rejected {
+                message: "Use --summary with the audit report or --brief. Remove --summary for --decisions.",
+            },
+            _ if modes::analysis_option(row.option) => row.support_for("audit"),
+            _ => row.default,
         };
-        let id = global_arg_id(root, row.option)?;
-        if row.option == "--format"
-            && let Some(message) = modes::format_rejection(command, leaf, output)
-        {
-            return Some(message);
-        }
-        let on_cli = leaf.value_source(id) == Some(ValueSource::CommandLine);
-        if !should_check_option(row.option, decided_by, on_cli) {
-            return None;
-        }
-        if let Some(message) = mode_rejection_for_option(on_cli, command, leaf, row.option) {
-            return Some(message);
-        }
-        let effective_output = effective_output_for_option(row.option, leaf, id, on_cli, output);
-        let message = rejected_support_message(support, effective_output)?;
-        let analysis = modes::analysis_option(row.option);
-        let path = if analysis && !decisions { command } else { decided_by };
-        let message = render(message, row.option, path)
-            .replace("<formats>", &formats_text(support));
-        if analysis && !message.contains(path) {
-            return Some(render(SUBCOMMAND_MESSAGE, row.option, path));
-        }
-        if matches!(command, "security" | "inspect" | "project info")
-            && (!message.contains(command) || !message.contains(row.option))
-        {
-            return Some(format!("`fallow {command}` does not accept {}. {message}", row.option));
-        }
-        Some(message)
-    })
+        (support, "audit --decisions")
+    } else if command.starts_with("hooks gate-runtime") {
+        (row.support_for("setup hooks"), "hooks gate-runtime")
+    } else {
+        row.lookup(command)
+    }
+}
+
+fn check_option_row(
+    row: &GlobalOptionSupport,
+    ctx: &OptionCheckContext<'_>,
+    explicit_only: bool,
+) -> Option<String> {
+    let (support, decided_by) = resolve_row_support(row, ctx.command, ctx.decisions);
+    let id = global_arg_id(ctx.root, row.option)?;
+    let on_cli = ctx.leaf.value_source(id) == Some(ValueSource::CommandLine);
+    if explicit_only != on_cli {
+        return None;
+    }
+    if row.option == "--format"
+        && let Some(message) = modes::format_rejection(ctx.command, ctx.leaf, ctx.output)
+    {
+        return Some(message);
+    }
+    if !should_check_option(row.option, decided_by, on_cli) {
+        return None;
+    }
+    if let Some(message) = mode_rejection_for_option(on_cli, ctx.command, ctx.leaf, row.option) {
+     
```

**File**: `crates/cli/src/setup_hooks/fallow-gate.sh` (modified, +50/-7)
```diff
@@ -1449,7 +1449,7 @@ gate_git_word() {
 }
 
 is_git_write_command() {
-  local cmd="$1" segment cd_dir="" dir value found=1 track=1 separators=';|&'
+  local cmd="${1//$'\r'/}" segment cd_dir="" dir value found=1 track=1 separators=';|&'
   local open_mark=$'\001(' close_mark=$'\001)' reset_mark=$'\001R' joined=""
   local cd_steps=0 cd_read=0
   local -a saved_dirs=() pushed_dirs=()
@@ -1683,6 +1683,7 @@ gate_write_finish_token() {
   tok_seen=0
   tok_quoted=0
   [ "$seen" -eq 1 ] || return 0
+  gw_pipe_pending=0
 
   if [ "$seg_after_redir" -eq 2 ]; then
     seg_after_redir=0
@@ -1694,7 +1695,11 @@ gate_write_finish_token() {
   fi
 
   if gate_token_has_git_write "$val"; then
-    gw_hit=1
+    if [ "$seg_state" = git_read ] || [ "$seg_state" = read_only_args ]; then
+      gw_deferred_write=1
+    else
+      gw_hit=1
+    fi
     return 0
   fi
 
@@ -1724,7 +1729,7 @@ gate_write_finish_token() {
   esac
   shopt -u nocasematch
 
-  if [ "$seg_state" = git_read ]; then
+  if [ "$seg_state" = git_read ] || [ "$seg_state" = read_only_args ]; then
     return 0
   fi
 
@@ -1992,6 +1997,9 @@ gate_write_finish_token() {
   case "$val" in
     eval | source | '.' | trap)
       shopt -u nocasematch
+      if [ "$gw_deferred_write" -eq 1 ]; then
+        gw_hit=1
+      fi
       seg_state=shell_code
       return 0
       ;;
@@ -2009,12 +2017,22 @@ gate_write_finish_token() {
     sh | bash | rbash | zsh | dash | ksh | ash | mksh | csh | tcsh | fish | \
       sh[0-9]* | bash[0-9]* | rbash[0-9]* | zsh[0-9]* | dash[0-9]* | ksh[0-9]* | ash[0-9]* | mksh[0-9]* | csh[0-9]* | tcsh[0-9]* | fish[0-9]*)
       shopt -u nocasematch
+      if [ "$gw_deferred_write" -eq 1 ]; then
+        gw_hit=1
+      fi
       seg_state=shell_args
       return 0
       ;;
   esac
   shopt -u nocasematch
 
+  case "$base" in
+    echo | printf | grep | egrep | fgrep | rg | ag)
+      seg_state=read_only_args
+      return 0
+      ;;
+  esac
+
   case "$val" in
     builtin | command | exec)
       seg_state=wrapper
@@ -2089,11 +2107,11 @@ gate_write_pop_nested() {
 # `grep -rn "push(" app/*.vue` are skipped.
 gate_quoted_write() {
   local LC_ALL=C
-  local cmd="$1" n i=0 c next top_tag="" GW_POPPED="" tab=$'\t'
+  local cmd="${1//$'\r'/}" n i=0 c next top_tag="" GW_POPPED="" tab=$'\t'
   local quote="" param_depth=0 case_depth=0
   local tok_val="" tok_dyn=0 tok_assign=0 tok_dollar=0 tok_seen=0 tok_quoted=0
   local seg_state=cmd seg_wrapper="" seg_skip=0 seg_need_arg=0 seg_after_redir=0
-  local cmd_has_write=0 cmd_has_git=0 gw_hit=0
+  local cmd_has_write=0 cmd_has_git=0 gw_hit=0 gw_deferred_write=0 gw_pipe_pending=0
   local in_hd=0 hd_idx=0 gw_hd_next_strip=0 hd_line_end hd_line hd_body_end hd_prefix hd_matched
   local -a quote_stack=() param_stack=() seg_stack=() tok_val_stack=() tok_meta_stack=()
   local -a gw_hd_delim=() gw_hd_strip=() gw_hd_quoted=()
@@ -2325,6 +2343,9 @@ gate_quoted_write() {
         seg_skip=0
         seg_need_arg=0
         seg_after_redir=0
+        if [ "$gw_pipe_pending" -eq 0 ]; then
+          gw_deferred_write=0
+        fi
         if [ "${#gw_hd_delim[@]}" -gt 0 ] && [ "${#quote_stack[@]}" -eq 0 ]; then
           in_hd=1
           hd_idx=0
@@ -2342,9 +2363,31 @@ gate_quoted_write() {
         seg_skip=0
         seg_need_arg=0
         seg_after_redir=0
+        gw_deferred_write=0
+        gw_pipe_pending=0
+        ;;
+      '&')
+        gate_write_finish_token
+        seg_state=cmd
+        seg_wrapper=""
+        seg_skip=0
+        seg_need_arg=0
+        seg_after_redir=0
+        gw_deferred_write=0
+        gw_pipe_pending=0
         ;;
-      '|' | '&')
+      '|')
         gate_write_finish_token
+        if [ "${cmd:i+1:1}" = '|' ]; then
+          i=$((i + 1))
+          gw_deferred_write=0
+          gw_pipe_pending=0
+        elif [ "${cmd:i+1:1}" = '&' ]; then
+          i=$((i + 1))
+          gw_pipe_pending=1
+        else
+          gw_pipe_pending=1
+        fi
         seg_state=cmd
         seg_wrapper=""
         seg_skip=0
@@ -3216,7 +3259,7 @@ fi
 
 set -f
 gate_strip_quoted_heredocs "$CMD"
-GATE_SCAN_CMD="$GATE_OUT"
+GATE_SCAN_CMD="${GATE_OUT//$'\r'/}"
 GIT_WRITE=0
 if is_git_write_command "$GATE_SCAN_CMD"; then
   GIT_WRITE=1
```

**File**: `crates/cli/src/setup_hooks_heredoc_tests.rs` (modified, +9/-0)
```diff
@@ -230,6 +230,12 @@ fn gate_skips_quoted_non_write_arguments_and_keeps_dynamic_writes() {
         "xargs -I{} grep \"push(\" {}",
         "git log --format=\"%s\" | grep \"push(\"",
         "echo \"push to $BRANCH\"",
+        "echo \"git push\"",
+        "echo \"git push\" && bash scripts/check.sh",
+        "echo \"git push\" || bash scripts/check.sh",
+        "echo \"git push\"; bash scripts/check.sh",
+        "echo \"git push\"\nbash scripts/check.sh",
+        "git log --grep \"git push\"",
         "cat \"${dir}/push.ts\"",
         "echo \"commit\" && bash scripts/check.sh",
     ]);
@@ -278,6 +284,8 @@ fn gate_skips_quoted_non_write_arguments_and_keeps_dynamic_writes() {
         "bash -c 'git push'",
         "bash -c \"git $x\"",
         "echo \"git push\" | bash",
+        "echo \"git push\" |& bash",
+        "echo \"git push\" |\nbash",
         "bash <<< \"git push\"",
         "eval \"git commit\"",
         "eval \"git $x\"",
@@ -292,5 +300,6 @@ fn gate_skips_quoted_non_write_arguments_and_keeps_dynamic_writes() {
         ">& \"x\" \"git\" push",
         "2>/dev/null git -C \"a b\" commit",
         "git \\\ncommit -m x",
+        "git push\r\n",
     ]);
 }
```

#### Recent Merged Pull Requests:
- **PR #7739** (2026-12-26): fix(graph): bound recursive tsconfig and alias directory traversal (@BartWaardenburg)
- **PR #7738** (2026-12-26): fix: resolve CLI, watch, JUnit, coverage, hook, and plugin edge cases (@BartWaardenburg)
- **PR #7737** (2026-12-26): fix(core,extract,mcp): harden dead-code detectors and Code Mode responses (@BartWaardenburg)
- **PR #7736** (2026-12-26): fix: harden code-config evaluation, graph queries, pagination, and LSP staleness (@BartWaardenburg)
- **PR #7735** (2026-12-26): fix: harden type-aware gap detection, RPC shadow tracking, and status schema (@BartWaardenburg)
- **PR #7731** (2026-12-26): ci: warn on skill drift on main and gate it in release validation (@BartWaardenburg)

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

## X. harden code-config evaluation, graph queries, pagination, and LSP staleness

**RULE**:
When implementing operations in `crates/cli/tests/integration/snapshots/integration__trace_dependency_usage_tests__trace_dependency_usage_human.snap`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fallow-rs/fallow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `55135545`: harden code-config evaluation, graph queries, pagination, and LSP staleness. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/cli/tests/integration/snapshots/integration__trace_dependency_usage_tests__trace_dependency_usage_human.snap`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  Next page: --cursor v1.65623334313337366165393762313737007372632f636f6d706f6e656e74732f436f756e7465722e74737800360031360063616c6c0075736553656c6563746f72007372632f73746f72652f686f6f6b732e74733a75736541707053656c6563746f720075736541707053656c6563746f72000030
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  Next page: --cursor v1.65623334313337366165393762313737007372632f636f6d706f6e656e74732f436f756e7465722e74737800360031360063616c6c0075736553656c6563746f72007372632f73746f72652f686f6f6b732e74733a75736541707053656c6563746f720075736541707053656c6563746f7200
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `55135545` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
