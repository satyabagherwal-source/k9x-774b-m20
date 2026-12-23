# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T22:38:40.386Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T22:38:40.386Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `d7131633`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T22:37:48.274Z  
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
> **Harvest Timestamp**: 2026-12-23T22:37:48.268Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Keep TypeScript and JavaScript codebases clean without reading every line. Catches dead code, duplication, architecture rule violations, import cycles, complexity hotspots, styling drift, and weak tests. Gates PRs and guides coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5584 stars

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
        _temp_dir: temp_dir,
        root,
    };
    let session = load_session(&fixture.root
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
    let (script_status, reason) = match gate.script_outcome {
        ScriptOutcome::Created | ScriptOutcome::Updated => (StepStatus::Written, None),
        ScriptOutcome::Removed => (StepStatus::Removed, None),
        ScriptOutcome::Unchanged | ScriptOutcome::NotPresent => (StepStatus::Unchanged, None),
        ScriptOutcome::UserEditedPreserved => (StepStatus::Refused, Some(Reason::UserEdited)),
    };
    let mut script = StepReport::new(Some(harness), Step::Hooks, script_status, ctx.scope())
        .path(ctx, &gate.script_path)
        .detail("gate script");
    if matches!(gate.script_outcome, ScriptOutcome::UserEditedPreserved) {
        script.detail =
            Some("modified or not fallow-generated; pass --force to replace it".to_string());
    }
    script.reason = reason;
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
    let mut step = StepReport::new(Some(harness), Step::Hooks, status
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
        ScriptOutcome::UserEditedPreserved => HookActionOutcome::UserEditedPreserved,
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
    if let Some(claude) = &report.claude {
        push_gate_entries(
            &mut entries,
            HookActionSurface::Claude,
            root,
            claude,
            dry_run,
            mode,
        );
    }
    if let Some(grok) = &report.grok {
        push_gate_entries(
            &mut entries,
            HookActionSurface::Grok,
            root,
            grok,
            dry_run,
            mode,
        );
    }
    if let Some(codex) = &report.codex {
        push_gate_entries(
  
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
            eprintln!(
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
pub use render::{FALLOW_GATE_SCRIPT, render_gate_script, rendered_gate_script};
pub use render::{
    GateScope, is_generated_gate_script, is_strict_gate_script, is_unmodified_gate_script,
    is_user_scope_gate_script, render_event_script,
};
pub use script::strict_choice;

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
            eprintln!("No agent hooks found. Pass --agent claude, --agent codex, or --agent grok.");
            crate::exit_codes::exit_invalid_input()
        }
        Err(msg) => {
            eprintln!("{msg}");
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
    /// `None` under `--user`: the routing block lives in th
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7478** (2026-12-23): **audit: a new finding is inherited after a change of only the code layout or a string escape**
  *Symptoms*: `fallow audit` skips the analysis of the base when each changed JS/TS file has the same tokens and the same syntax tree at both sides. The findings of the current files then count as the findings of the base. Some rules read data that is not in the tokens or the tree. For these rules, the audit can report a new finding as inherited, and the `new-only` gate passes.  This was already so before #7473. That pull request adds the comparison of the syntax trees and does not alter these two cases.  ## Case 1: the layout changes the line count of a clone  1. Set `duplication.minTokens` to 20 and `duplication.minLines` to 3. 2. Put the same function on one line in `src/p/a.js` and in `src/q/a.js`. Commit. 3. Put each statement of the two functions on its own line. Commit. 4. Run `fallow audit --base HEAD~1 --format json --quiet`.  `fallow duplication` reports no clone at the base and one clone at the head. The audit reports `duplication_introduced: 0` and `duplication_inherited: 1`.  ## Case 2: an escape in an import source  1. Commit this `src/index.ts`:     ```ts    import { loadRemote } from '@module-federation/runtime';    loadRemote('checkout/Button');    import 'checkout/Widget';    ```  2. Replace the first `@` with `\x40`. Commit. 3. Run `fallow audit --base HEAD~1`.  The base has no finding. The head has one `unlisted-dependency` finding for `checkout`, because the check for module federation reads the raw source text. The audit reports the finding as inherited, and the verdi

- **Issue #7462** (2026-12-23): **A Sass block resolves `@use` to a script when the stylesheet is missing**
  *Symptoms*: ### Problem  A Sass block in a Vue or Svelte file can resolve `@use` to a script. The missing stylesheet then gives no `unresolved-import`, and the script counts as used.  ### Reproduction  Version: 4.0.0-rc.1. The project has no `src/theme.scss`.  - `package.json`: `{"name":"x","private":true,"main":"src/index.ts","dependencies":{"vue":"3","sass":"1"}}` - `tsconfig.json`: `{"compilerOptions":{"paths":{"@/*":["./src/*"]}}}` - `src/index.ts`: `import App from "./App.vue"; console.log(App)` - `src/App.vue`: `<template><p/></template><style lang="scss">@use "@/theme";</style>` - `src/theme.js`: `export const t=1`  Run `fallow dead-code --format json --quiet --no-cache --report-only`.  **Actual:** no finding for `@/theme`, and no finding for `src/theme.js`.  **Expected:** `unresolved-import` for `@/theme` in `src/App.vue`, and `unused-file` for `src/theme.js`.  ### Cause (from the source, not confirmed with a change)  `resolve_resolved_specifier` in `crates/graph/src/resolve/specifier.rs` rejects a script target only when the style kind is `StyleImport::None` in a `.scss` or `.sass` file. A Sass block has the kind `StyleImport::Sass`, so the check does not run.  A fix must keep `@use` of an installed package whose `main` is a script.  ## Decision: not planned  No project with this case is known. It needs a missing stylesheet and a script with the same name in the same directory. Open it again when a real project has this problem. 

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

### Incident Patch 1: `2612b6f6` (2026-12-23)
**Commit Message**: fix!: exit 2 for an unwritten report file, a minTokens of 0 and an invalid --since (#7426)

* fix(cli)!: exit 2 when the SARIF report file cannot be written

`--sarif-file` printed a warning and kept exit code 0 or 1 when the write
failed, so code scanning got no alerts from a green job. The run now exits 2
and the report on stdout is complete, with `exit_code: 2`.

`fallow security` now uses the same writer, so it prints its report too. A
pipe that the reader closes early does not change the exit code, also for
`--output-file`. The Action shows the messages of Fallow for exit code 2.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(duplication)!: refuse a minimum token count of 0

With `minTokens: 0` the detector found no clone, so the duplication gate
passed on every project. The flag, the config key, the MCP tools and the Node
bindings now refuse the value. The language server ignores it and keeps the
value of the config.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(health)!: exit 2 for an invalid --since value

A value such as `abc` gave a warning, a report without hotspots and exit code
0. The CLI, the MCP tool and the Node bindings now refuse a value t

**File**: `.agents/skills/fallow/references/cli/duplication.md` (modified, +1/-1)
```diff
@@ -16,7 +16,7 @@ By default, `fallow duplication` excludes two independent groups of files before
 | `--skip-rules` | `string` | - | Exclude these rules or groups (comma-separated, repeatable). Use a report rule code or a group. Valid names: suppressions, code-duplication, stale-suppression, invalid-suppression-marker. |
 | `--mode` | `exact\|structural\|loose` | - | Match exact tokens (default), local renames (structural) or all names and literals (loose) |
 | `--near` | `bool` | `false` | Enable function-scoped near-miss clone detection |
-| `--min-tokens` | `string` | - | Minimum token count for a clone group. Defaults to the config file value, or `50` if unset |
+| `--min-tokens` | `string` | - | Minimum token count for a clone group, 1 or more. Defaults to the config file value, or `50` if unset |
 | `--min-lines` | `string` | - | Minimum line count for a clone group. Defaults to the config file value, or `5` if unset |
 | `--min-occurrences` | `string` | - | Minimum number of instances before reporting a clone group. Raise this to skip pair-only clones and focus on wider duplication. Defaults to the config file value, or `2` if unset |
 | `--skip-local` | `bool` | `false` | Report only the clone groups with instances in two or more directories |
```

**File**: `.claude/skills/fallow/references/cli/duplication.md` (modified, +1/-1)
```diff
@@ -16,7 +16,7 @@ By default, `fallow duplication` excludes two independent groups of files before
 | `--skip-rules` | `string` | - | Exclude these rules or groups (comma-separated, repeatable). Use a report rule code or a group. Valid names: suppressions, code-duplication, stale-suppression, invalid-suppression-marker. |
 | `--mode` | `exact\|structural\|loose` | - | Match exact tokens (default), local renames (structural) or all names and literals (loose) |
 | `--near` | `bool` | `false` | Enable function-scoped near-miss clone detection |
-| `--min-tokens` | `string` | - | Minimum token count for a clone group. Defaults to the config file value, or `50` if unset |
+| `--min-tokens` | `string` | - | Minimum token count for a clone group, 1 or more. Defaults to the config file value, or `50` if unset |
 | `--min-lines` | `string` | - | Minimum line count for a clone group. Defaults to the config file value, or `5` if unset |
 | `--min-occurrences` | `string` | - | Minimum number of instances before reporting a clone group. Raise this to skip pair-only clones and focus on wider duplication. Defaults to the config file value, or `2` if unset |
 | `--skip-local` | `bool` | `false` | Report only the clone groups with instances in two or more directories |
```

**File**: `action/scripts/analyze.sh` (modified, +5/-0)
```diff
@@ -514,6 +514,11 @@ fi
   if [ "$SARIF_WRITTEN" = true ] && [ -f "$SARIF_FILE" ]; then printf 'sarif=%s\n' "$SARIF_FILE"; fi
 } >> "$GITHUB_OUTPUT"
 
+# Exit code 2 means that the run did not do all that it was asked. No gate
+# states the reason, so show the messages of the CLI.
+if [ "$REPORT_EXIT" = 2 ]; then
+  replay_without_commands "$STDERR_FILE"
+fi
 if [ "$REPORT_EXIT" != 0 ]; then
   echo "::error::Fallow exited with code $REPORT_EXIT. Failed gates: ${GATE_FAILED_NAMES:-none}."
 fi
```

**File**: `action/tests/run.sh` (modified, +5/-0)
```diff
@@ -632,6 +632,7 @@ case "$1" in
     printf '%s\n' "$FALLOW_CI_BASELINE" > "$PWD/ci-baseline"
     printf 'coverage=%s\ncoverage-root=%s\n' "$FALLOW_COVERAGE" "$FALLOW_COVERAGE_ROOT" > "$PWD/coverage-env"
     cat "$MOCK_GATE_ENVELOPE"
+    if [ -n "${MOCK_STDERR:-}" ]; then printf '%s\n' "$MOCK_STDERR" >&2; fi
     exit 1 ;;
 esac
 SH
@@ -660,6 +661,7 @@ for code in 0 1 2 8 invalid; do
     jq --argjson code "$code" '.exit_code = $code | .gate_outcomes = {"example":{"status":"fail","enforced":true}}' "$FIXTURES/duplication.json" > "$file"
   fi
   out=$(cd "$RUNNER_TMP" && PATH="$RUNNER_TMP/bin:$PATH" MOCK_GATE_ENVELOPE="$file" \
+    MOCK_STDERR="Error: failed to write SARIF file" \
     INPUT_COMMAND=architecture INPUT_REPORT_ONLY=true INPUT_FAIL_ON_FINDINGS=true INPUT_ONLY_RULES="cycles, policy-violation" INPUT_ROOT=. GITHUB_ENV="$RUNNER_TMP/env" GITHUB_OUTPUT="$RUNNER_TMP/output" \
     bash "$DIR/../scripts/analyze.sh" 2>&1)
   status=$?
@@ -670,6 +672,9 @@ for code in 0 1 2 8 invalid; do
   fi
   assert_contains "$(cat "$RUNNER_TMP/argv")" "--fail-on-findings" "request warning promotion"
   assert_contains "$(cat "$RUNNER_TMP/args")" "--report-only" "request report-only"
+  if [ "$code" = 2 ]; then
+    assert_contains "$out" "fallow: Error: failed to write SARIF file" "exit code 2 shows the reason: $(basename "$file")"
+  fi
   if [ "$code" = 0 ]; then
     assert_contains "$(cat "$RUNNER_TMP/argv")" "--only-rules=cycles, policy-violation" "pass --only-rules as one argument"
     assert_contains "$(cat "$RUNNER_TMP/output")" "findings=$(jq .summary.total_findings "$file")" "report total"
```

**File**: `changelog.d/test-exit-code-contract-min-tokens.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Breaking
+
+- **A job that passed can now exit 2: `minTokens` is 0.** `duplication.minTokens: 0` and `fallow duplication --min-tokens 0` found no clone, so the duplication gate passed on every project. The smallest value is now 1. To turn duplication off, set the `code-duplication` rule to `off`.
```

**File**: `changelog.d/test-exit-code-contract-report-file.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Breaking
+
+- **A job that passed can now exit 2: the file of `--sarif-file` could not be written.** Before, `fallow`, `fallow dead-code` and `fallow architecture` printed a warning and kept exit code 0 or 1. Code scanning then got no alerts from a green job. The run now exits 2, with or without findings and also with `--report-only`. The report on stdout is complete and has `exit_code: 2`. `fallow security` already exited 2, and it now prints its report too. A pipe that the reader closes early does not change the exit code, also for `--output-file`. The GitHub Action now shows the messages of Fallow for each exit code 2. Correct the path, or make the directory writable.
```

**File**: `changelog.d/test-exit-code-contract-since.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Breaking
+
+- **A job that passed can now exit 2: `fallow health --since` has an invalid value.** A value such as `abc` or `2025-13-45` gave a warning and a report without hotspots. Use a duration (`6m`, `90d`, `1y`, `2w`) or a date (`2025-06-01`). A valid window without commits is still a normal run.
```

**File**: `crates/cli/src/audit.rs` (modified, +1/-1)
```diff
@@ -1798,7 +1798,7 @@ pub fn run_audit_with_type_aware(
             notes::record_incomplete_comparison(opts, &result);
             let report_exit = print_audit_command_result(opts, &mut result, opts.json_style);
             notes::print_run_notes(opts, &result, head);
-            if crate::requests::comparison_failed() {
+            if crate::requests::run_incomplete() {
                 return exit_invalid_input();
             }
             if report_exit != ExitCode::SUCCESS {
```

---

### Incident Patch 2: `b292d8b4` (2026-12-23)
**Commit Message**: fix(ci)!: reject an input that the command does not use (#7286)

* fix(ci): reject health and coverage inputs that the Action command does not use

The GitHub Action ignored score, trend, save-snapshot, coverage and
coverage-root when an explicit command did not use them. A step such as
`command: dead-code` with `score: true` passed and gave no score and no
message.

The Action now exits 2 before the analysis and names the correct command, as
the GitLab template does. The shared test helper checks each command with each
input for both integrations.

Closes #7199

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(ci): check the Action inputs before mutation testing

The Action checked the command and its inputs in the analysis step, after the
install and after mutation testing. A wrong input then used the full mutation
run before the job failed. The GitLab template checks first.

Move the checks to check-inputs.sh. The first step of the Action runs it, and
analyze.sh sources it.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(ci)!: reject an input that the command does not use

The Action and the GitLab template ignored inputs of another command, so a
job passed a

**File**: `.agents/skills/fallow/references/cli/ci-integration.md` (modified, +18/-0)
```diff
@@ -4,6 +4,24 @@
 - **GitLab CI**. Include `ci/gitlab-ci.yml` and extend `.fallow`. The template supports Code Quality reports, inline annotations, merge request comments and code review comments. Use `--format codeclimate` or `--format gitlab-codequality` for Code Quality reports. If runners cannot reach `raw.githubusercontent.com`, run `fallow setup ci-template gitlab --vendor`. Commit the generated `ci/` files. Use a local include in GitLab. Set `FALLOW_COMMAND` to `health` before you enable scores, trends or snapshots.
 - **Any CI**: `npx fallow --ci` - equivalent to `--format sarif --fail-on-findings --quiet`
 
+## Inputs for one command
+
+The Action and the GitLab template exit 2 when you set an input that the command does not use. Remove the input, or select a command that uses it. In GitLab, set the variable to `""` to drop a global value from one job.
+
+| Action input | GitLab variable | Commands |
+|--------------|-----------------|----------|
+| `fail-on-regression`, `tolerance`, `regression-baseline`, `save-regression-baseline` | `FALLOW_FAIL_ON_REGRESSION`, `FALLOW_TOLERANCE`, `FALLOW_REGRESSION_BASELINE`, `FALLOW_SAVE_REGRESSION_BASELINE` | combined run, `dead-code`, `architecture` |
+| `only-analyses`, `skip-analyses` | `FALLOW_ONLY_ANALYSES`, `FALLOW_SKIP_ANALYSES` | combined run, `audit` |
+| `gate`, `worsened` | `FALLOW_AUDIT_GATE`, `FALLOW_AUDIT_WORSENED` | `audit` |
+| `security-gate` | `FALLOW_SECURITY_GATE` | `security` |
+| `score`, `trend`, `save-snapshot`, `min-score`, `min-severity` | `FALLOW_SCORE`, `FALLOW_TREND`, `FALLOW_SAVE_SNAPSHOT`, `FALLOW_MIN_SCORE`, `FALLOW_MIN_SEVERITY` | `health` |
+| `coverage`, `coverage-root` | `FALLOW_COVERAGE`, `FALLOW_COVERAGE_ROOT` | combined run, `health`, `audit` |
+| `runtime-coverage` | `FALLOW_PRODUCTION_COVERAGE` | `health`, `audit`, `security` |
+| `production` | `FALLOW_PRODUCTION` | combined run and each command except `security` |
+| `fail-on-findings` | `FALLOW_FAIL_ON_FINDINGS` | combined run and each command except `fix` |
+| `baseline`, `fail-on-stale-baseline` | `FALLOW_BASELINE`, `FALLOW_FAIL_ON_STALE_BASELINE` | combined run and each command except `fix` and `security` |
+| `save-baseline` | `FALLOW_SAVE_BASELINE` | combined run, `dead-code`, `architecture`, `duplication`, `health` |
+
 ## GitLab CI Variables
 
 | Variable | Default | Description |
```

**File**: `.agents/skills/fallow/references/patterns.md` (modified, +3/-1)
```diff
@@ -137,11 +137,12 @@ GitLab equivalent: `FALLOW_COMMAND: "security"` with `FALLOW_SECURITY_GATE: "new
 ```yaml
 - uses: fallow-rs/fallow@v4
   with:
+    command: health
     score: true
     changed-since: main
 ```
 
-Computes a health score (0-100 with letter grade) in combined mode and enables the health delta header in PR comments.
+Computes a health score (0-100 with letter grade) and enables the health delta header in PR comments. `score`, `trend` and `save-snapshot` need `command: health`. The Action exits 2 when an input is set that the command does not use.
 
 ### GitHub Actions: Severity-Aware PR Quality Gate (Audit)
 
@@ -291,6 +292,7 @@ include:
 fallow:
   extends: .fallow
   variables:
+    FALLOW_COMMAND: "health"
     FALLOW_SCORE: "true"
     FALLOW_TREND: "true"
     FALLOW_COMMENT: "true"
```

**File**: `.claude/skills/fallow/references/cli/ci-integration.md` (modified, +18/-0)
```diff
@@ -4,6 +4,24 @@
 - **GitLab CI**. Include `ci/gitlab-ci.yml` and extend `.fallow`. The template supports Code Quality reports, inline annotations, merge request comments and code review comments. Use `--format codeclimate` or `--format gitlab-codequality` for Code Quality reports. If runners cannot reach `raw.githubusercontent.com`, run `fallow setup ci-template gitlab --vendor`. Commit the generated `ci/` files. Use a local include in GitLab. Set `FALLOW_COMMAND` to `health` before you enable scores, trends or snapshots.
 - **Any CI**: `npx fallow --ci` - equivalent to `--format sarif --fail-on-findings --quiet`
 
+## Inputs for one command
+
+The Action and the GitLab template exit 2 when you set an input that the command does not use. Remove the input, or select a command that uses it. In GitLab, set the variable to `""` to drop a global value from one job.
+
+| Action input | GitLab variable | Commands |
+|--------------|-----------------|----------|
+| `fail-on-regression`, `tolerance`, `regression-baseline`, `save-regression-baseline` | `FALLOW_FAIL_ON_REGRESSION`, `FALLOW_TOLERANCE`, `FALLOW_REGRESSION_BASELINE`, `FALLOW_SAVE_REGRESSION_BASELINE` | combined run, `dead-code`, `architecture` |
+| `only-analyses`, `skip-analyses` | `FALLOW_ONLY_ANALYSES`, `FALLOW_SKIP_ANALYSES` | combined run, `audit` |
+| `gate`, `worsened` | `FALLOW_AUDIT_GATE`, `FALLOW_AUDIT_WORSENED` | `audit` |
+| `security-gate` | `FALLOW_SECURITY_GATE` | `security` |
+| `score`, `trend`, `save-snapshot`, `min-score`, `min-severity` | `FALLOW_SCORE`, `FALLOW_TREND`, `FALLOW_SAVE_SNAPSHOT`, `FALLOW_MIN_SCORE`, `FALLOW_MIN_SEVERITY` | `health` |
+| `coverage`, `coverage-root` | `FALLOW_COVERAGE`, `FALLOW_COVERAGE_ROOT` | combined run, `health`, `audit` |
+| `runtime-coverage` | `FALLOW_PRODUCTION_COVERAGE` | `health`, `audit`, `security` |
+| `production` | `FALLOW_PRODUCTION` | combined run and each command except `security` |
+| `fail-on-findings` | `FALLOW_FAIL_ON_FINDINGS` | combined run and each command except `fix` |
+| `baseline`, `fail-on-stale-baseline` | `FALLOW_BASELINE`, `FALLOW_FAIL_ON_STALE_BASELINE` | combined run and each command except `fix` and `security` |
+| `save-baseline` | `FALLOW_SAVE_BASELINE` | combined run, `dead-code`, `architecture`, `duplication`, `health` |
+
 ## GitLab CI Variables
 
 | Variable | Default | Description |
```

**File**: `.claude/skills/fallow/references/patterns.md` (modified, +3/-1)
```diff
@@ -137,11 +137,12 @@ GitLab equivalent: `FALLOW_COMMAND: "security"` with `FALLOW_SECURITY_GATE: "new
 ```yaml
 - uses: fallow-rs/fallow@v4
   with:
+    command: health
     score: true
     changed-since: main
 ```
 
-Computes a health score (0-100 with letter grade) in combined mode and enables the health delta header in PR comments.
+Computes a health score (0-100 with letter grade) and enables the health delta header in PR comments. `score`, `trend` and `save-snapshot` need `command: health`. The Action exits 2 when an input is set that the command does not use.
 
 ### GitHub Actions: Severity-Aware PR Quality Gate (Audit)
 
@@ -291,6 +292,7 @@ include:
 fallow:
   extends: .fallow
   variables:
+    FALLOW_COMMAND: "health"
     FALLOW_SCORE: "true"
     FALLOW_TREND: "true"
     FALLOW_COMMENT: "true"
```

**File**: `action.yml` (modified, +42/-18)
```diff
@@ -54,7 +54,7 @@ inputs:
     required: false
     default: 'true'
   fail-on-findings:
-    description: 'Pass --fail-on-findings to promote warnings and fail on any clone group or security candidate. For audit, fail on counted warnings.'
+    description: 'Fix rejects true. Pass --fail-on-findings to promote warnings and fail on any clone group or security candidate. For audit, fail on counted warnings.'
     required: false
     default: 'false'
   changed-since:
@@ -65,13 +65,13 @@ inputs:
     required: false
     default: 'true'
   baseline:
-    description: 'Security rejects this input. Path to a v4 baseline container. The selected analyses read their sections.'
+    description: 'Security and fix reject this input. Path to a v4 baseline container. The selected analyses read their sections.'
     required: false
   save-baseline:
     description: 'Save the current findings as a baseline file. The dead-code, architecture, duplication and health commands and the combined run use this input. On the combined run it saves the dead-code baseline only: save the others with `fallow health --save-baseline health-baseline.json` and `fallow duplication --save-baseline duplication-baseline.json`. The fix, audit and security commands reject it with exit 2.'
     required: false
   fail-on-stale-baseline:
-    description: 'Security rejects true. Pass --fail-on-stale-baseline to the CLI. An incomplete required comparison fails the run.'
+    description: 'Security and fix reject true. Pass --fail-on-stale-baseline to the CLI. An incomplete required comparison fails the run.'
     required: false
     default: 'false'
   version:
@@ -223,13 +223,13 @@ inputs:
     required: false
     default: ''
   coverage:
-    description: 'Use command: health or command: audit. Specify the path to an Istanbul coverage-final.json file for CRAP scores.'
+    description: 'Use command: health, command: audit or no command. Specify the path to an Istanbul coverage-final.json file for CRAP scores.'
     required: false
   runtime-coverage:
-    description: 'Path to paid runtime coverage input for the health command: a V8 coverage directory, V8 JSON file, or Istanbul coverage-final.json'
+    description: 'Use command: health, command: audit or command: security. Specify the path to runtime coverage input: a V8 coverage directory, V8 JSON file, or Istanbul coverage-final.json'
     required: false
   coverage-root:
-    description: 'Use command: health or command: audit. Specify the absolute path prefix to remove from coverage or runtime coverage paths.'
+    description: 'Use command: health, command: audit or no command. Specify the absolute path prefix to remove from the paths in the coverage file.'
     required: false
   min-invocations-hot:
     description: 'Fallow v4 removed min-invocations-hot. Use args --min-invocations-hot.'
@@ -291,10 +291,10 @@ inputs:
     required: false
     default: 'false'
   min-severity:
-    description: 'Set the minimum severity for complexity findings with a rule set to error. Use moderate, high or critical. Include complexity findings in the report.'
+    description: 'Use command: health. Set the minimum severity for complexity findings with a rule set to error. Use moderate, high or critical. Include complexity findings in the report.'
     required: false
   min-score:
-    description: 'Minimum health score from 0 to 100. Include complexity findings. If you also set min-severity, either gate can fail the job.'
+    description: 'Use command: health. Set the minimum health score from 0 to 100. Include complexity findings. If you also set min-severity, either gate can fail the job.'
     required: false
   fail-on-empty-analysis:
     description: 'Fail the job when the run analyzed no source file at all, so every count it reports is zero because nothing was measured. Warns and passes by default, because a repository whose scope legitimately holds no source should keep passing.'
@@ -353,13 +353,13 @@ inputs:
     default: ''
   # Audit-specific inputs
   gate:
-    description: 'Audit verdict gate: new-only (default) fails only introduced findings, all fails on every finding in changed files.'
+    description: 'Use command: audit. Verdict gate: new-only (default) fails only introduced findings, all fails on every finding in changed files.'
     required: false
   worsened:
-    description: 'Audit effect of an inherited complexity finding that got worse under gate new-only: warn (default) gives at least a warn verdict, error counts it like an introduced finding, off reports only the growth of an exceeded metric as worsened.'
+    description: 'Use command: audit. Effect of an inherited complexity finding that got worse under gate new-only: warn (default) gives at least a warn verdict, error counts it like an introduced finding, off reports only the growth of an exceeded metric as worsened.'
     required: false
   security-gate:
-    description: 'Security regression gate: new fails o
```

**File**: `action/README.md` (modified, +25/-0)
```diff
@@ -47,6 +47,31 @@ For `dead-code` or `architecture`, set only one of `only-rules` and
 `only-rules: cycles,policy-violation` with `command: architecture`.
 For a combined run or audit, use `only-analyses` or `skip-analyses`.
 
+### Inputs for one command
+
+The first step exits with code 2 when you set an input that the command does
+not use. The error names the input and the commands that use it. Remove the
+input, or select one of those commands. An input that you do not set never
+causes this error.
+
+| Input | Commands |
+|---|---|
+| `fail-on-regression`, `tolerance`, `regression-baseline`, `save-regression-baseline` | combined run, `dead-code`, `architecture` |
+| `only-analyses`, `skip-analyses` | combined run, `audit` |
+| `gate`, `worsened` | `audit` |
+| `security-gate` | `security` |
+| `score`, `trend`, `save-snapshot`, `min-score`, `min-severity` | `health` |
+| `coverage`, `coverage-root` | combined run, `health`, `audit` |
+| `runtime-coverage` | `health`, `audit`, `security` |
+| `save-baseline` | combined run, `dead-code`, `architecture`, `duplication`, `health` |
+| `production` | combined run and each command except `security` |
+| `fail-on-findings` | combined run and each command except `fix` |
+| `baseline`, `fail-on-stale-baseline` | combined run and each command except `fix` and `security` |
+
+The GitLab template has the same rule for the matching variables.
+
+### Fix previews
+
 The `fix` command only previews changes. Keep `dry-run: true`. The Action
 exits with code 2 if you set `dry-run: false` or request approval in `args`.
 Save the JSON report from the `results` output. Review the edits, then run
```

**File**: `action/scripts/analyze.sh` (modified, +13/-40)
```diff
@@ -1,12 +1,8 @@
 #!/usr/bin/env bash
 set -eo pipefail
 
-case "${INPUT_COMMAND:-}" in
-  ""|dead-code|architecture|duplication|health|audit|security|fix) ;;
-  check) echo "::error::Fallow v4 removed command: check. Use command: dead-code. For the CLI, use \`fallow dead-code\`."; exit 2 ;;
-  dupes) echo "::error::Fallow v4 removed command: dupes. Use command: duplication. For the CLI, use \`fallow duplication\`."; exit 2 ;;
-  *) echo "::error::Invalid Fallow command."; exit 2 ;;
-esac
+# shellcheck source=check-inputs.sh
+source "$(dirname -- "${BASH_SOURCE[0]}")/check-inputs.sh"
 
 # shellcheck source=artifacts.sh
 source "$(dirname -- "${BASH_SOURCE[0]}")/artifacts.sh"
@@ -151,39 +147,6 @@ refuse_fix_apply() {
 if [ "${INPUT_COMMAND:-}" = fix ] && [ "${INPUT_DRY_RUN:-true}" != true ]; then
   refuse_fix_apply
 fi
-if [ "$INPUT_COMMAND" = security ]; then
-  if [ "${INPUT_PRODUCTION:-}" = true ]; then
-    echo "::error::security does not accept production."
-    exit 2
-  fi
-  if [ -n "${INPUT_BASELINE:-}" ]; then
-    echo "::error::security does not accept baseline."
-    exit 2
-  fi
-  if [ -n "${INPUT_SAVE_BASELINE:-}" ]; then
-    echo "::error::security does not accept save-baseline."
-    exit 2
-  fi
-  if [ "${INPUT_FAIL_ON_STALE_BASELINE:-}" = true ]; then
-    echo "::error::security does not accept fail-on-stale-baseline."
-    exit 2
-  fi
-fi
-if [ "$INPUT_COMMAND" != health ] && [ -n "${INPUT_MIN_SCORE:-}${INPUT_MIN_SEVERITY:-}" ]; then
-  echo "::error::Use min-score and min-severity with command: health."
-  exit 2
-fi
-if [ -z "$INPUT_COMMAND" ]; then
-  if [ "${INPUT_SCORE:-}" = true ] || [ "${INPUT_TREND:-}" = true ] || [ -n "${INPUT_SAVE_SNAPSHOT:-}" ]; then
-    echo "::error::Use score, trend and save-snapshot with command: health."
-    exit 2
-  fi
-  if [ -n "${INPUT_COVERAGE:-}${INPUT_COVERAGE_ROOT:-}" ]; then
-    echo "::error::Use coverage and coverage-root with command: health or command: audit."
-    exit 2
-  fi
-fi
-
 
 ARGS=()
 [ -n "$INPUT_COMMAND" ] && ARGS+=("$INPUT_COMMAND")
@@ -236,7 +199,6 @@ case "$INPUT_COMMAND" in
   health)
     [ -n "${INPUT_MIN_SCORE:-}" ] && ARGS+=(--min-score "$INPUT_MIN_SCORE")
     [ -n "${INPUT_MIN_SEVERITY:-}" ] && ARGS+=(--min-severity "$INPUT_MIN_SEVERITY")
-    [ -n "${INPUT_PRODUCTION_COVERAGE:-}" ] && ARGS+=(--runtime-coverage "$INPUT_PRODUCTION_COVERAGE")
     [ "${INPUT_SCORE:-}" = true ] && ARGS+=(--score)
     [ "${INPUT_TREND:-}" = true ] && ARGS+=(--trend)
     case "${INPUT_SAVE_SNAPSHOT:-}" in
@@ -262,6 +224,17 @@ case "$INPUT_COMMAND" in
     [ -n "${INPUT_COVERAGE:-}" ] && ARGS+=(--coverage "$INPUT_COVERAGE")
     [ -n "${INPUT_COVERAGE_ROOT:-}" ] && ARGS+=(--coverage-root "$INPUT_COVERAGE_ROOT")
     ;;
+  "")
+    # The run without a command has no coverage flags. The CLI reads these
+    # variables instead.
+    if [ -n "${INPUT_COVERAGE:-}" ]; then export FALLOW_COVERAGE="$INPUT_COVERAGE"; fi
+    if [ -n "${INPUT_COVERAGE_ROOT:-}" ]; then export FALLOW_COVERAGE_ROOT="$INPUT_COVERAGE_ROOT"; fi
+    ;;
+esac
+case "$INPUT_COMMAND" in
+  health|audit|security)
+    [ -n "${INPUT_RUNTIME_COVERAGE:-}" ] && ARGS+=(--runtime-coverage "$INPUT_RUNTIME_COVERAGE")
+    ;;
 esac
 
 EXTRA_ARGS=()
```

**File**: `action/scripts/check-inputs.sh` (added, +14/-0)
```diff
@@ -0,0 +1,14 @@
+#!/usr/bin/env bash
+# Rejects an input that the selected command does not use. The first step of
+# the Action runs this file, so a wrong input stops the job before mutation
+# testing. analyze.sh sources it, so a direct call has the same checks.
+
+case "${INPUT_COMMAND:-}" in
+  ""|dead-code|architecture|duplication|health|audit|security|fix) ;;
+  check) echo "::error::Fallow v4 removed command: check. Use command: dead-code. For the CLI, use \`fallow dead-code\`."; exit 2 ;;
+  dupes) echo "::error::Fallow v4 removed command: dupes. Use command: duplication. For the CLI, use \`fallow duplication\`."; exit 2 ;;
+  *) echo "::error::Invalid Fallow command."; exit 2 ;;
+esac
+# shellcheck source=input-rules.sh
+source "$(dirname -- "${BASH_SOURCE[0]}")/input-rules.sh"
+check_input_rules action "${INPUT_COMMAND:-}"
```

---

### Incident Patch 3: `1f8ffcbb` (2026-12-23)
**Commit Message**: fix(security): read request input behind optional chaining (#7492)

* fix(security): read request input behind optional chaining

`fallow security` did not know `req.query?.cmd` as untrusted input. The
default report of v4 shows this kind of sink only with a known source, so
`exec(req.query?.cmd)` gave no candidate. Version 3.59.1 reported it without
a source.

A read with `?.` now gives the same facts as the read without it, when it
reads `query`, `params` or `body` of a request or context object, or `url`,
`originalUrl` or `headers` of a request. Other sources behind `?.` stay
unknown: `event?.data` is often a query result.

The extraction cache moves to 4009 and the security base snapshot to 4003,
because older entries have no source for these reads.

Refs #7334

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(security): match the plain read for `!` and mixed optional chains

`logger.info(req.body?.id!)` gave a false `secret-pii-log` candidate, because
the parser puts the `!` inside the chain. `event?.data[0].req.body` got the
source `message-event-data`, although no path crosses a computed key or a
call.

Refs #7334

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>


**File**: `changelog.d/fix-optional-chaining-request-sources.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Fixed
+
+- **`fallow security` finds request input behind optional chaining.** A read such as `exec(req.query?.cmd)`, `const { cmd } = req?.body` or `(await context.params)?.id` gave no candidate in the default report of v4.0.0-rc.1. Version 3.59.1 reported the sink without a source. Such a read now gives the same source-backed candidate as the read without `?.`. This applies to `query`, `params` and `body` of a request or context object, and to `url`, `originalUrl` and `headers` of a request. Other sources behind `?.`, such as `event?.data`, still need `--candidates` or the `security.candidates` setting. The parse cache version changes, so the first run after the update is a cold run. (Refs [#7334](https://github.com/fallow-rs/fallow/issues/7334))
```

**File**: `crates/engine/src/programmatic/runtime/security.rs` (modified, +3/-1)
```diff
@@ -733,7 +733,9 @@ fn apply_security_gate(
 /// Version 4002 covers the installed packages of the base run (#7016): the key
 /// has the dependency context, and the entry has the installed files that the
 /// run read.
-const SECURITY_BASE_SNAPSHOT_CACHE_VERSION: u32 = 4002;
+/// Version 4003 adds the request reads behind `?.` (#7334). A snapshot of the
+/// default report can miss their candidates, so each one would count as new.
+const SECURITY_BASE_SNAPSHOT_CACHE_VERSION: u32 = 4003;
 
 #[derive(Debug, Clone, Default)]
 struct SecurityKeySnapshot {
```

**File**: `crates/extract/src/cache/types.rs` (modified, +1/-1)
```diff
@@ -12,7 +12,7 @@ use crate::MemberKind;
 /// extraction semantics change, and give the reason in the commit message and
 /// the CHANGELOG. A stale version serves old extraction results from a warm
 /// cache. The `assert_cached_type_size!` guards below catch shape changes.
-pub(super) const CACHE_VERSION: u32 = 4008;
+pub(super) const CACHE_VERSION: u32 = 4009;
 
 /// Duplication token cache version. Bump it when duplicate tokenization,
 /// normalization, or the on-disk token cache schema changes, and give the
```

**File**: `crates/extract/src/tests/js_ts/security_sources.rs` (modified, +66/-0)
```diff
@@ -689,3 +689,69 @@ fn sink_flags_identifier_only_arguments() {
         assert!(!flag(callee), "{callee} reads a non-identifier value");
     }
 }
+
+/// Regression for #7334: `?.` hid each request source, so `fallow security`
+/// gave no source-backed candidate for `exec(req.query?.cmd)`.
+#[test]
+fn a_request_read_behind_optional_chaining_gives_the_facts_of_the_plain_read() {
+    let facts = |body: &str| {
+        let info = parse_ts(&format!(
+            "async function handle(req, res, context, key) {{ {body} }}"
+        ));
+        let sourced = !info.tainted_bindings().is_empty()
+            || info
+                .security_sinks()
+                .iter()
+                .any(|sink| !sink.arg_source_paths.is_empty());
+        let facts = format!("{:?} {:?}", info.security_sinks(), info.tainted_bindings());
+        (sourced, facts)
+    };
+    for body in [
+        "eval(req.query?.cmd);",
+        "eval(req?.query.cmd);",
+        "eval(req?.query?.cmd);",
+        "eval(`run ${req.body?.name}`);",
+        "eval(req.params?.[key]);",
+        "eval(req.query?.cmd.trim());",
+        "eval(req.headers?.get('x-cmd'));",
+        "eval((req.body as Body)?.cmd);",
+        "eval((await context.params)?.id);",
+        "eval(req.body?.cmd!);",
+        "log.info(req.body?.id);",
+        "log.info(req.body?.id!);",
+        "log.info({ id: req.body?.id, email: req.body?.email });",
+        "const cmd = req.query?.cmd; eval(cmd);",
+        "const cmd = req.query?.cmd!; eval(cmd);",
+        "const cmd = req?.originalUrl; eval(cmd);",
+        "const cmd = (await context.params)?.id; eval(cmd);",
+        "const { cmd } = req?.query; eval(cmd);",
+        "const { cmd } = req.body?.input; eval(cmd);",
+    ] {
+        // The plain form keeps the length, so the spans are equal too.
+        let plain = facts(&body.replace("?.[", "  [").replace("?.", " ."));
+        assert!(plain.0, "{body}");
+        assert_eq!(facts(body), plain, "{body}");
+    }
+}
+
+#[test]
+fn optional_chaining_gives_a_source_only_for_a_request_read() {
+    for body in [
+        "eval(event?.data);",
+        "eval(event?.data.name);",
+        "eval(event?.data[0].req.body);",
+        "eval(cache?.get(key).req.query);",
+        "const name = event?.data; eval(name);",
+        "eval(db.query?.cmd);",
+        "eval(context?.url);",
+        "eval(req[key]?.cmd);",
+    ] {
+        let info = parse_ts(&format!(
+            "function handle(event, req, cache, key) {{ {body} }}"
+        ));
+        for sink in info.security_sinks() {
+            assert_eq!(sink.arg_source_paths, Vec::<String>::new(), "{body}");
+        }
+        assert!(info.tainted_bindings().is_empty(), "{body}");
+    }
+}
```

**File**: `crates/extract/src/visitor/visit_impl_security_classifiers.rs` (modified, +2/-0)
```diff
@@ -5,6 +5,7 @@ use oxc_ast::ast::{
 
 use fallow_types::extract::{SecurityUrlShape, SinkArgKind, SinkLiteralValue, SinkObjectProperty};
 
+use super::visit_source_paths::is_request_call;
 use super::{ModuleInfoExtractor, flatten_callee_path, unwrap_parens, unwrap_static_expr};
 use crate::js_text::JsText;
 
@@ -364,6 +365,7 @@ pub(super) fn classify_arg_kind(expr: &Expression<'_>) -> SinkArgKind {
         }
         Expression::ObjectExpression(_) => SinkArgKind::Object,
         Expression::CallExpression(_) => SinkArgKind::Call,
+        Expression::ChainExpression(chain) if is_request_call(chain) => SinkArgKind::Call,
         _ => SinkArgKind::Other,
     }
 }
```

**File**: `crates/extract/src/visitor/visit_impl_security_sinks.rs` (modified, +16/-19)
```diff
@@ -11,7 +11,9 @@ use fallow_types::security_sinks::{JSX_SPREAD_SINK_PROPS, node_binding_module};
 use super::super::ModuleInfoExtractor;
 use super::visit_security_controls::security_control_kind_for_callee;
 use super::visit_sink_value_reads::{is_log_method_call, reads_only_identifier_values};
-use super::visit_source_paths::join_member_path;
+use super::visit_source_paths::{
+    join_member_path, push_member_source_paths, request_chain_operands,
+};
 use super::{
     classify_arg_kind, classify_url_shape, flatten_member_path, is_non_literal_arg,
     is_static_write_head_headers, is_token_like_security_name, object_key_metadata,
@@ -591,24 +593,6 @@ fn push_ident(name: &str, out: &mut Vec<String>) {
     }
 }
 
-fn push_source_path(path: String, out: &mut Vec<String>) {
-    if !out.iter().any(|existing| existing == &path) {
-        out.push(path);
-    }
-}
-
-fn push_member_source_paths(path: &str, out: &mut Vec<String>) {
-    // A public env var is build-inlined, not a secret source; record neither the
-    // full path nor the `process.env` / `import.meta.env` object prefix (#890).
-    if fallow_types::extract::is_public_env_path(path) {
-        return;
-    }
-    push_source_path(path.to_string(), out);
-    if let Some((object, _)) = path.rsplit_once('.') {
-        push_source_path(object.to_string(), out);
-    }
-}
-
 /// Collect secret source paths from a `StaticMemberExpression`: flatten the
 /// member path and push it (and its source prefixes), then recurse into the
 /// object. #890: a public env read (`process.env.NEXT_PUBLIC_*`) contributes no
@@ -662,6 +646,14 @@ fn collect_source_paths_into(expr: &Expression<'_>, out: &mut Vec<String>) {
         Expression::CallExpression(call) => collect_call_source_paths(call, out),
         Expression::ObjectExpression(obj) => collect_object_source_paths(obj, out),
         Expression::ArrayExpression(array) => collect_array_source_paths(array, out),
+        Expression::ChainExpression(chain) => {
+            if let Some(path) = flatten_member_path(expr) {
+                push_member_source_paths(&path, out);
+            }
+            for operand in request_chain_operands(chain) {
+                collect_source_paths_into(operand, out);
+            }
+        }
         _ => {}
     }
 }
@@ -747,6 +739,11 @@ fn collect_idents_into(expr: &Expression<'_>, out: &mut Vec<String>) {
         Expression::CallExpression(call) => collect_call_idents(call, out),
         Expression::ObjectExpression(obj) => collect_object_idents(obj, out),
         Expression::ArrayExpression(array) => collect_array_idents(array, out),
+        Expression::ChainExpression(chain) => {
+            for operand in request_chain_operands(chain) {
+                collect_idents_into(operand, out);
+            }
+        }
         _ => {}
     }
 }
```

**File**: `crates/extract/src/visitor/visit_impl_sink_value_reads.rs` (modified, +1/-1)
```diff
@@ -42,7 +42,7 @@ fn only_identifier_reads(expr: &Expression<'_>, reads: &mut usize) -> bool {
             *reads += 1;
             is_identifier_path(&ident.name)
         }
-        Expression::StaticMemberExpression(_) => {
+        Expression::StaticMemberExpression(_) | Expression::ChainExpression(_) => {
             *reads += 1;
             flatten_member_path(expr).is_some_and(|path| is_identifier_path(&path))
         }
```

**File**: `crates/extract/src/visitor/visit_impl_source_paths.rs` (modified, +110/-1)
```diff
@@ -4,6 +4,8 @@ use oxc_ast::ast::*;
 
 use rustc_hash::FxHashSet;
 
+use super::unwrap_static_expr;
+
 /// The most links a recorded receiver name holds (`a` plus 64 `.b`).
 ///
 /// No real receiver path is this deep, and factory credit reads only the start
@@ -17,14 +19,16 @@ pub const MAX_RECORDED_CHAIN_LINKS: usize = 64;
 /// Flatten an expression to a dotted member path, unwrapping `await` and parens.
 /// Returns `None` for anything that is not an identifier-rooted static-member
 /// chain (call results, computed members, etc. are not flattened: a conservative
-/// miss, never a wrong source link).
+/// miss, never a wrong source link). A chain with `?.` has a path only when it
+/// reads a request (see `is_request_read`).
 ///
 /// The security-sink walk asks for this path at every link of a chain, so a
 /// path longer than `MAX_RECORDED_CHAIN_LINKS` links is `None`. One call then
 /// stays bounded, and the walk is linear in the chain length.
 pub(super) fn flatten_member_path(expr: &Expression<'_>) -> Option<String> {
     let mut properties = Vec::new();
     let mut expr = expr;
+    let mut optional = false;
     let root = loop {
         crate::cost::walk_step();
         if properties.len() > MAX_RECORDED_CHAIN_LINKS {
@@ -43,12 +47,100 @@ pub(super) fn flatten_member_path(expr: &Expression<'_>) -> Option<String> {
                 properties.push(member.property.name.as_str());
                 expr = &member.object;
             }
+            Expression::ChainExpression(chain) => {
+                optional = true;
+                expr = match &chain.expression {
+                    ChainElement::StaticMemberExpression(member) => {
+                        properties.push(member.property.name.as_str());
+                        &member.object
+                    }
+                    // The parser puts the `!` of `req.query?.cmd!` in the chain.
+                    ChainElement::TSNonNullExpression(non_null) => &non_null.expression,
+                    _ => return None,
+                };
+            }
             _ => return None,
         }
     };
+    if optional && !is_request_read(root, &properties) {
+        return None;
+    }
     Some(join_member_path(root, &properties))
 }
 
+/// True when a member chain reads request input: `req.query`, `ctx.req.body`,
+/// `request.headers.host`. The names are those of the `http-request-input` rows
+/// with a `receiver_allowlist` in `security_matchers.toml`.
+///
+/// Only these reads count behind `?.`. The other sources match by weaker names:
+/// `event?.data` is often a query result, not the payload of a message.
+fn is_request_read(root: &str, properties_outermost_first: &[&str]) -> bool {
+    let receivers = properties_outermost_first.iter().skip(1).copied();
+    properties_outermost_first
+        .iter()
+        .zip(receivers.chain([root]))
+        .any(|(property, receiver)| match *property {
+            "query" | "params" | "body" => {
+                matches!(receiver, "req" | "request" | "ctx" | "context" | "event")
+            }
+            "url" | "originalUrl" | "headers" => matches!(receiver, "req" | "request"),
+            _ => false,
+        })
+}
+
+/// The operands of a chain with `?.` that reads a request, as the walk of the
+/// same chain without `?.` visits them. Each other chain gives none.
+pub(super) fn request_chain_operands<'b, 'a>(
+    chain: &'b ChainExpression<'a>,
+) -> Vec<&'b Expression<'a>> {
+    let operands = match &chain.expression {
+        ChainElement::StaticMemberExpression(member) => vec![&member.object],
+        ChainElement::ComputedMemberExpression(member) => vec![&member.object, &member.expression],
+        ChainElement::TSNonNullExpression(non_null) => vec![&non_null.expression],
+        ChainElement::CallExpression(call) => std::iter::once(&call.callee)
+            .chain(call.arguments.iter().filter_map(Argument::as_expression))
+            .collect(),
+        ChainElement::PrivateFieldExpression(_) => Vec::new(),
+    };
+    let mut properties = match &chain.expression {
+        ChainElement::StaticMemberExpression(member) => vec![member.property.name.as_str()],
+        _ => Vec::new(),
+    };
+    let Some(mut spine) = operands.first().copied() else {
+        return Vec::new();
+    };
+    // No path crosses a computed key or a call, so only the names between the
+    // root and the first of them decide.
+    loop {
+        crate::cost::walk_step();
+        spine = match unwrap_static_expr(spine) {
+            Expression::StaticMemberExpression(member) => {
+                properties.push(member.property.name.as_str());
+                &member.object
+            }
+            Expression::ComputedMemberExpression(member) => {
+                properties.clear();
+                &member.object
+            }
+            Expression::CallExpression(call) => {
+                properties.clear();
+                &call.callee
+            }
+        
```

#### Recent Merged Pull Requests:
- **PR #7494** (2026-12-23): chore: release v4.0.0 (@BartWaardenburg)
- **PR #7492** (2026-12-23): fix(security): read request input behind optional chaining (@BartWaardenburg)
- **PR #7491** (2026-12-23): fix(mutation): do not pass the CI job of a failed run (@BartWaardenburg)
- **PR #7490** (closed): test: run the Action smoke jobs with the built CLI (@BartWaardenburg)
- **PR #7487** (2026-12-23): fix(audit): keep the brief from showing exports of a file outside the project (@BartWaardenburg)
- **PR #7480** (2026-12-23): fix(output)!: omit the section of an analysis that did not run (@BartWaardenburg)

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

## X. fix!: exit 2 for an unwritten report file, a minTokens of 0 and an invalid --sin

**RULE**:
When implementing operations in `.agents/skills/fallow/references/cli/duplication.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fallow-rs/fallow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2612b6f6`: fix!: exit 2 for an unwritten report file, a minTokens of 0 and an invalid --since. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.agents/skills/fallow/references/cli/duplication.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| `--min-tokens` | `string` | - | Minimum token count for a clone group, 1 or more. Defaults to the config file value, or `50` if unset |
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
| `--min-tokens` | `string` | - | Minimum token count for a clone group. Defaults to the config file value, or `50` if unset |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2612b6f6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
