# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T05:48:41.057Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T05:48:41.057Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), G (Architecture Intelligence), B (Product Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `a7ae0fee`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T05:47:41.870Z  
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
> **Harvest Timestamp**: 2026-12-23T05:47:41.862Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Keep TypeScript and JavaScript codebases clean without reading every line. Catches dead code, duplication, architecture rule violations, import cycles, complexity hotspots, styling drift, and weak tests. Gates PRs and guides coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5580 stars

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
- **Issue #7289** (2026-12-23): **False positive: unused-class-member on an instance from an async helper that wraps an imported factory**
  *Symptoms*: v4 reports a class member as unused when the instance comes from an async helper, and that helper gets the instance from an imported async factory. 3.59.1 credits the member. `fallow dead-code` can thus exit 1 after the upgrade on unchanged code.  ### Reproduction  `package.json`  ```json { "name": "t", "version": "1.0.0", "type": "module", "main": "src/main.ts" } ```  `src/store.ts`  ```ts export class Store {   static async load(): Promise<Store> {     return new Store();   }   async open(id: string) {     return id;   } } ```  `src/factory.ts`  ```ts import { Store } from "./store.js"; export async function createStore(): Promise<Store> {   const store = await Store.load();   return store; } ```  `src/main.ts`  ```ts import { createStore } from "./factory.js"; async function setup() {   const store = await createStore();   return { store }; } const { store } = await setup(); await store.open("a"); ```  ### Result  | Version | Command | Unused members | | --- | --- | --- | | 3.59.1 | `fallow dead-code --unused-class-members` | none | | 4.0.0 (`main` at cd953f810) | `fallow dead-code --only-rules unused-class-member` | `Store.open` |  ### What changes the result  - An explicit return type on `setup` (`Promise<{ store: Store }>`) does not help. - `return store` in place of `return { store }` gives the same false positive. - v4 credits the member when `setup` calls `Store.load()` directly.  ### Expected  v4 credits `Store.open`, as 3.59.1 does.  A public project that uses this

- **Issue #7191** (2026-12-22): **Review envelope reports `exit_code: 0` when the process exits 1**
  *Symptoms*: `fallow --format review-github` prints a review envelope with `exit_code: 0` when an enforced gate fails and the process exits 1. The `json` format of the same run prints `exit_code: 1`.  ## Reproduction  1. Create a project with one unused export and one unused dependency. 2. Run `fallow dead-code --format review-github --quiet`. 3. Compare `exit_code` in the document with the exit status of the process.  | Command | Format | Process | `exit_code` | | --- | --- | --- | --- | | `fallow dead-code` | `json` | 1 | 1 | | `fallow dead-code` | `review-github` | 1 | 0 | | `fallow` | `json` | 1 | 1 | | `fallow` | `review-github` | 1 | 0 |  The body of the same envelope says `Gates: failed error-severity-findings`, and `meta.check_conclusion` is `failure`.  ## Cause  `into_report` in `crates/output/src/wire.rs` adds `exit_code` from `gate_outcomes`. The review envelope has no `gate_outcomes`, so the function uses 0.  ## Expected  `exit_code` in the review envelope is the exit status of the process, as in the other reports. The render paths for `review-gitlab`, `fallow audit`, `fallow report --from` and the other analysis commands need the same check.  ## Test  `validate_review_envelope` in `crates/cli/tests/integration/schema_conformance.rs` does not compare the exit code because of this defect. Add `assert_exit_code_matches` there with the fix.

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

### Incident Patch 1: `cd953f81` (2026-12-22)
**Commit Message**: fix: repair warm-run warnings, cache keys and linked roots (#7262)

* fix: repair warm-run warnings, cache keys and linked roots

- A graph cache hit prints the re-export cycle warnings and the warnings
  about a tsconfig that does not load. The cache stores the tsconfig errors.
  The cycle warnings come from the cached graph.
- The run stores no graph cache when the resolver read a tsconfig that the
  cache key does not cover. A stored entry would keep an old warning.
- The graph cache keys keep a literal backslash on Unix. The keys of
  findings do not change. GRAPH_CACHE_VERSION is 4013.
- Each installed-read recording belongs to one worker pool, so overlapping
  runs in one process do not share their records. A read with no known run
  goes to each open recording.
- The agent gate scans a command without child processes. A child that
  fails can no longer hide a repository from the gate.
- The resolved view and the regression recovery command print relative
  paths when the root is behind a link.

Closes #7052
Closes #6993
Closes #7037
Closes #6976
Closes #6836
Closes #6995

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(graph): refuse the graph cache for a missing p

**File**: `changelog.d/fix-v401-cache-warm-hooks-symlinks.md` (added, +24/-0)
```diff
@@ -0,0 +1,24 @@
+### Fixed
+
+- **A warm run repeats the warnings of a cold run.** A run that used the graph
+  cache did not print the warnings about re-export cycles, re-export self-loops
+  and a `tsconfig.json` that does not load. Each run now prints them.
+  (Closes [#7052](https://github.com/fallow-rs/fallow/issues/7052),
+  [#6993](https://github.com/fallow-rs/fallow/issues/6993))
+- **The graph cache keeps `a\b.ts` and `a/b.ts` apart on macOS and Linux.** Both
+  files had the same cache key, so a project with both files never used the
+  cache. The first run after the update builds the graph cache again.
+  (Closes [#6836](https://github.com/fallow-rs/fallow/issues/6836))
+- **Security runs that overlap in one process use the correct cache entry.** Two
+  runs in the MCP server or the Node API shared one record of the installed
+  files that they read. Each run now has its own record.
+  (Closes [#7037](https://github.com/fallow-rs/fallow/issues/7037))
+- **The agent commit gate does not lose a repository when a child process
+  fails.** The gate now finds the repositories of a `git commit` or `git push`
+  command without child processes. Run `fallow setup hooks install --target agent`
+  again to update an installed gate.
+  (Closes [#6976](https://github.com/fallow-rs/fallow/issues/6976))
+- **Fallow prints relative paths when the project root is behind a link.**
+  `fallow config show --resolved` and the recovery command for a regression
+  baseline printed absolute paths, for example in the macOS temp directory.
+  (Closes [#6995](https://github.com/fallow-rs/fallow/issues/6995))
```

**File**: `crates/cli/src/regression/recovery.rs` (modified, +10/-3)
```diff
@@ -99,9 +99,7 @@ impl BaselineCommand<'_> {
         // The loader resolves paths from the working directory. Migration uses the project root.
         let absolute = self
             .root_flag()
-            .filter(|root| {
-                path.is_relative() && std::env::current_dir().is_ok_and(|cwd| cwd != *root)
-            })
+            .filter(|root| path.is_relative() && !is_current_dir(root))
             .and_then(|_| std::path::absolute(path).ok());
         append_path(
             &mut command,
@@ -125,6 +123,15 @@ impl BaselineCommand<'_> {
     }
 }
 
+/// True when `root` is the working directory, also through a directory link.
+fn is_current_dir(root: &Path) -> bool {
+    std::env::current_dir().is_ok_and(|cwd| {
+        cwd == root
+            || dunce::canonicalize(root)
+                .is_ok_and(|root| dunce::canonicalize(cwd).is_ok_and(|cwd| cwd == root))
+    })
+}
+
 fn flags_command(retirement: Option<&RetirementArgs>) -> String {
     let mut command = "fallow flags --retirement".to_owned();
     if let Some(args) = retirement {
```

**File**: `crates/cli/src/setup_hooks/fallow-gate.sh` (modified, +26/-14)
```diff
@@ -1252,35 +1252,38 @@ gate_unquote() {
   printf '%s\n' "$word"
 }
 
-# Prints the parent directory of path $1, as dirname does for a path without
-# a trailing slash.
+# Sets PARENT to the parent directory of path $1, as dirname does for a path
+# without a trailing slash. The command scan calls this function and gate_join
+# without `$(...)`. A child process that fails gives an empty path. The gate
+# then misses a tree without a message (issue #6976).
 gate_parent() {
   local p="$1"
   if [ "$GATE_IS_WINDOWS" -eq 1 ]; then
     case "$p" in
       [ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz]:[\\/]*)
         p="${p//\\//}"
         case "$p" in
-          ?:/*/*) printf '%s\n' "${p%/*}" ;;
-          *) printf '%s/\n' "${p:0:2}" ;;
+          ?:/*/*) PARENT="${p%/*}" ;;
+          *) PARENT="${p:0:2}/" ;;
         esac
         return 0
         ;;
     esac
   fi
   case "$p" in
-    /*/*) printf '%s\n' "${p%/*}" ;;
-    /*) printf '/\n' ;;
-    */*) printf '%s\n' "${p%/*}" ;;
-    *) printf '.\n' ;;
+    /*/*) PARENT="${p%/*}" ;;
+    /*) PARENT=/ ;;
+    */*) PARENT="${p%/*}" ;;
+    *) PARENT=. ;;
   esac
 }
 
+# Sets JOINED to path $2 as seen from directory $1.
 gate_join() {
   if gate_is_abs_path "$2"; then
-    printf '%s\n' "$2"
+    JOINED="$2"
   else
-    printf '%s\n' "${1:+${1%/}/}$2"
+    JOINED="${1:+${1%/}/}$2"
   fi
 }
 
@@ -1430,7 +1433,8 @@ is_git_write_command() {
               value="${value%/}"
             fi
             if [ "${value##*/}" = .git ]; then
-              GIT_WRITE_CANDIDATES+=("$cd_dir$GATE_REST_SEP$(gate_parent "$value")")
+              gate_parent "$value"
+              GIT_WRITE_CANDIDATES+=("$cd_dir$GATE_REST_SEP$PARENT")
             fi
             ;;
         esac
@@ -1482,16 +1486,24 @@ is_git_write_command() {
             ;;
         esac
         case "$1" in
-          -C) dir="$(gate_join "$dir" "$value")" ;;
-          --work-tree) GIT_WRITE_CANDIDATES+=("$cd_dir$GATE_REST_SEP$(gate_join "$dir" "$value")") ;;
+          -C)
+            gate_join "$dir" "$value"
+            dir="$JOINED"
+            ;;
+          --work-tree)
+            gate_join "$dir" "$value"
+            GIT_WRITE_CANDIDATES+=("$cd_dir$GATE_REST_SEP$JOINED")
+            ;;
           --git-dir)
             value="${value%/}"
             if [ "$GATE_IS_WINDOWS" -eq 1 ]; then
               value="${value//\\//}"
               value="${value%/}"
             fi
             if [ "${value##*/}" = .git ]; then
-              GIT_WRITE_CANDIDATES+=("$cd_dir$GATE_REST_SEP$(gate_join "$dir" "$(gate_parent "$value")")")
+              gate_parent "$value"
+              gate_join "$dir" "$PARENT"
+              GIT_WRITE_CANDIDATES+=("$cd_dir$GATE_REST_SEP$JOINED")
             fi
             ;;
         esac
```

**File**: `crates/cli/src/setup_hooks_gate_tests.rs` (modified, +4/-1)
```diff
@@ -2457,8 +2457,10 @@ fn gate_keeps_the_subshell_directory_rule_for_a_long_command() {
 /// Homebrew bash crashes at random when it restores the locale in a forked
 /// child, and the gate then skipped the audit without a message (issue #6949).
 /// So no function that sets `LC_ALL` runs in `$(...)`, `<(...)` or a pipeline.
+/// The two path functions of the command scan have the same rule, because a
+/// lost child hides a tree from the gate (issue #6976).
 #[test]
-fn gate_sets_the_locale_only_in_the_main_shell() {
+fn gate_scans_the_command_in_the_main_shell() {
     let script = rendered_gate_script();
     let mut current = "";
     let mut functions = Vec::new();
@@ -2470,6 +2472,7 @@ fn gate_sets_the_locale_only_in_the_main_shell() {
         }
     }
     assert!(functions.contains(&"gate_replace"), "{functions:?}");
+    functions.extend(["gate_join", "gate_parent"]);
     for name in functions {
         for prefix in ["$(", "<(", "| "] {
             let call = format!("{prefix}{name} ");
```

**File**: `crates/cli/tests/integration/config_resolved_tests.rs` (modified, +38/-21)
```diff
@@ -46,15 +46,20 @@ fn project(files: &[(&str, &str)]) -> TempDir {
     tmp
 }
 
-/// The project root without links. The macOS temp directory is behind one, and
-/// the resolved view prints an absolute path below a linked root.
-fn resolved_root(tmp: &TempDir) -> PathBuf {
-    dunce::canonicalize(tmp.path()).unwrap()
+/// The project root without links, and on Unix also through a link in `links`.
+fn roots_with_link(tmp: &TempDir, links: &TempDir) -> Vec<PathBuf> {
+    let real = dunce::canonicalize(tmp.path()).unwrap();
+    let link = links.path().join("linked-root");
+    #[cfg(unix)]
+    std::os::unix::fs::symlink(&real, &link).unwrap();
+    [real, link]
+        .into_iter()
+        .filter(|root| root.exists())
+        .collect()
 }
 
 fn config(tmp: &TempDir, args: &[&str], env: &[(&str, &str)]) -> CommandOutput {
-    let root = resolved_root(tmp);
-    let mut all = vec!["config", "show", "--root", root.to_str().unwrap()];
+    let mut all = vec!["config", "show", "--root", tmp.path().to_str().unwrap()];
     all.extend_from_slice(args);
     run_fallow_raw_with_env(&all, env)
 }
@@ -473,21 +478,33 @@ fn resolved_view_shows_the_winning_project_list_relative_to_the_root() {
         ),
         ("tsconfig.json", "{}"),
     ]);
-    let path = resolved_root(&tmp).join("tsconfig.json");
-    let output = config(
-        &tmp,
-        &["--resolved", "--type-aware-project", path.to_str().unwrap()],
-        &[("FALLOW_TYPE_AWARE_PROJECTS", "other.json")],
-    );
-    assert_eq!(output.code, 0, "{}", output.stdout);
-    assert_eq!(
-        parse_json(&output)["settings"]["type_aware_projects"],
-        serde_json::json!({
-            "value": ["tsconfig.json"],
-            "scope": "global",
-            "source": {"kind": "given", "origin": {"kind": "flag", "name": "--type-aware-project"}}
-        })
-    );
+    let links = TempDir::new().unwrap();
+    for root in roots_with_link(&tmp, &links) {
+        let path = root.join("tsconfig.json");
+        let output = run_fallow_raw_with_env(
+            &[
+                "config",
+                "show",
+                "--root",
+                root.to_str().unwrap(),
+                "--resolved",
+                "--type-aware-project",
+                path.to_str().unwrap(),
+            ],
+            &[("FALLOW_TYPE_AWARE_PROJECTS", "other.json")],
+        );
+        assert_eq!(output.code, 0, "{}", output.stdout);
+        assert_eq!(
+            parse_json(&output)["settings"]["type_aware_projects"],
+            serde_json::json!({
+                "value": ["tsconfig.json"],
+                "scope": "global",
+                "source": {"kind": "given", "origin": {"kind": "flag", "name": "--type-aware-project"}}
+            }),
+            "root: {}",
+            root.display()
+        );
+    }
 }
 
 #[test]
```

**File**: `crates/cli/tests/integration/main.rs` (modified, +1/-0)
```diff
@@ -323,6 +323,7 @@ mod trace_path_tests;
 mod trace_plugin_credit_tests;
 mod trace_sfc_default_tests;
 mod trace_tooling_credit_tests;
+mod tsconfig_warning_tests;
 mod type_aware_backend_tests;
 mod type_aware_constant_parameter_tests;
 mod type_aware_coupling_tests;
```

**File**: `crates/cli/tests/integration/regression_flag_scope_tests.rs` (modified, +12/-3)
```diff
@@ -14,8 +14,8 @@ use crate::common::{CommandOutput, parse_json, run_fallow_raw_in_dir};
 
 /// A small project with one source file.
 ///
-/// The returned root has no links. The macOS temp directory is behind one, and
-/// the recovery message prints an absolute path below a linked root.
+/// The returned root has no links, so a test can compare it with a path that
+/// the process prints. The macOS temp directory is behind a link.
 fn write_project() -> (tempfile::TempDir, PathBuf) {
     let dir = tempfile::tempdir().expect("create temp dir");
     let root = dunce::canonicalize(dir.path()).unwrap().join("project");
@@ -592,7 +592,16 @@ fn unused_deps_rejects_regression_counts_that_include_misplaced_packages() {
 #[test]
 fn legacy_regression_recovery_upgrades_the_saved_counts_at_their_original_path() {
     let (_dir, root) = write_project();
-    for version in [1, 2] {
+    // The printed command is the same when `--root` is a link to the project.
+    #[cfg(unix)]
+    let other_root = {
+        let link = root.with_file_name("linked-project");
+        std::os::unix::fs::symlink(&root, &link).unwrap();
+        link
+    };
+    #[cfg(not(unix))]
+    let other_root = root.clone();
+    for (version, root) in [(1, root), (2, other_root)] {
         let source = serde_json::json!({
             "schema_version":version,
             "timestamp":"2025-01-01T00:00:00Z",
```

**File**: `crates/cli/tests/integration/tsconfig_warning_tests.rs` (added, +322/-0)
```diff
@@ -0,0 +1,322 @@
+//! A tsconfig file that does not load and a re-export cycle each give one
+//! warning for each run, with a cold cache, with a warm cache and without a
+//! cache.
+//!
+//! A production run starts a second analysis that looks for test files that
+//! import an export. The warnings of that analysis do not reach stderr.
+
+#![allow(
+    clippy::unwrap_used,
+    clippy::expect_used,
+    reason = "tests and benches use unwrap and expect to keep fixture setup concise"
+)]
+
+use crate::common::fallow_command;
+
+const WARNING: &str = "tsconfig chain not fully loaded: ";
+const GRAPH_HIT: &str = "Graph cache hit: skipping import resolution";
+
+struct Project {
+    root: tempfile::TempDir,
+    cache: tempfile::TempDir,
+}
+
+/// The warnings of one run, and if the run used the stored graph.
+struct Run {
+    /// The error text of each tsconfig warning.
+    warnings: Vec<String>,
+    /// Each re-export cycle warning, from the word `Re-export`.
+    cycles: Vec<String>,
+    graph_hit: bool,
+    /// The JSON report without the fields that differ between equal runs.
+    report: serde_json::Value,
+}
+
+impl Project {
+    fn new(files: &[(&str, &str)]) -> Self {
+        let project = Self {
+            root: tempfile::tempdir().expect("temp project"),
+            cache: tempfile::tempdir().expect("temp cache"),
+        };
+        project.write(
+            "package.json",
+            r#"{"name":"app","private":true,"main":"src/index.ts"}"#,
+        );
+        project.write("src/index.ts", "import { used } from './a';\nused();\n");
+        project.write("src/a.ts", "export const used = () => 1;\n");
+        for (path, content) in files {
+            project.write(path, content);
+        }
+        project
+    }
+
+    fn write(&self, path: &str, content: &str) {
+        let path = self.root.path().join(path);
+        std::fs::create_dir_all(path.parent().expect("parent")).expect("project dir");
+        std::fs::write(path, content).expect("write project file");
+    }
+
+    fn run(&self, args: &[&str]) -> Run {
+        let output = fallow_command()
+            .env("RUST_LOG", "debug")
+            .env("NO_COLOR", "1")
+            .env("FALLOW_CACHE_DIR", self.cache.path())
+            .args(["dead-code", "--format", "json", "--root"])
+            .arg(self.root.path())
+            .args(args)
+            .output()
+            .expect("run fallow");
+        let stderr = String::from_utf8_lossy(&output.stderr);
+        let mut report: serde_json::Value =
+            serde_json::from_slice(&output.stdout).expect("JSON report");
+        let fields = report.as_object_mut().expect("JSON object");
+        fields.remove("elapsed_ms");
+        fields.remove("_meta");
+        Run {
+            warnings: stderr
+                .lines()
+                .filter_map(|line| line.split_once(WARNING))
+                .filter_map(|(_, text)| text.split_once(". Falling back"))
+                .map(|(error, _)| error.to_string())
+                .collect(),
+            cycles: stderr
+                .lines()
+                .filter(|line| line.contains("WARN"))
+                .filter_map(|line| {
+                    line.find("Re-export")
+                        .map(|start| line[start..].to_string())
+                })
+                .collect(),
+            graph_hit: stderr.contains(GRAPH_HIT),
+            report,
+        }
+    }
+}
+
+const BROKEN: &str = r#"{"extends":"./missing.json"}"#;
+const BROKEN_ELSEWHERE: &str = r#"{"extends":"./different.json"}"#;
+const VALID: &str = "{}";
+
+/// Change a tsconfig file that the cache key does not cover from `before` to
+/// `after`. A run with the cache then prints the warnings of a run without
+/// one, and they name the `expected` file.
+///
+/// The first project finds the file through the `main` field of a package. The
+/// second one has the file at the end of a long `extends` chain.
+fn assert_change_reaches_the_warning(before: &str, after: &str, expected: Option<&str>) {
+    let main_field = Project::new(&[
+        ("tsconfig.json", r#"{"extends":"shared"}"#),
+        (
+            "node_modules/shared/package.json",
+            r#"{"name":"shared","version":"1.0.0","main":"./base.json"}"#,
+        ),
+    ]);
+    let long_chain = Project::new(&[("tsconfig.json", r#"{"extends":"./b1.json"}"#)]);
+    for level in 1..20 {
+        long_chain.write(
+            &format!("b{level}.json"),
+            &format!(r#"{{"extends":"./b{}.json"}}"#, level + 1),
+        );
+    }
+
+    let mut failures = Vec::new();
+    for (name, project, config) in [
+        ("main field", main_field, "node_modules/shared/base.json"),
+        ("long chain", long_chain, "b20.json"),
+    ] {
+        project.write(config, before);
+        let cold = project.run(&[]).warnings;
+        assert_eq!(project.run(&[]).warnings, cold, "{name}: unchanged project");
+
+        project.write(config, after);
+        let 
```

---

### Incident Patch 2: `69461c64` (2026-12-23)
**Commit Message**: fix(locks): release file locks at once and make three tests independent of timing (#7291)

* fix(locks): release file locks when a child process holds a copy

The guards of the telemetry prompt, the telemetry upload and the coverage setup
released their lock with a close of the file. A child that another thread forks
holds a copy of the descriptor until it calls exec, so the lock stayed taken
after the guard was gone. Each guard now unlocks the file when it drops.

The lock tests hold a copy of the descriptor, so they cover this without a
race. The spool lock test no longer retries.

Closes #6742

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* test: remove the timing dependence from two tests

The test of the installed file record needed two writes with different change
times, but the clock for file times is coarse. The record already uses the
content hash for a new file. The test now checks that case, and the change
time case with an edit that is repeated until the change time moves.

The shared worker test had a time budget of 20 seconds. A slow machine used the
budget before the check started. The test now has no budget and compares the
time of the check with the setup ti

**File**: `changelog.d/fix-lock-release-and-flaky-tests.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Fixed
+
+- **Fallow releases four file locks at once when it is done with them.** The locks of the coverage setup, the type-aware setup, the telemetry upload and the telemetry prompt could stay taken for a short time while the same process started a child process. Another run could then report that a setup was still active, or skip an upload. (Closes [#6742](https://github.com/fallow-rs/fallow/issues/6742))
```

**File**: `crates/connect/src/telemetry.rs` (modified, +18/-46)
```diff
@@ -1169,10 +1169,20 @@ fn parse_spool_line(line: &str) -> serde_json::Result<(serde_json::Value, Option
 /// drain or an over-cap trim does, so at most one process rewrites the spool at a
 /// time. The `.lock` sidecar is intentionally never deleted: an
 /// unlinked-but-flocked inode plus a racer's `open(O_CREAT)` would split the lock
-/// across two inodes. The kernel releases the lock when the file handle drops,
-/// including at process exit, so an abandoned drain never wedges the next run.
+/// across two inodes. The kernel releases the lock when the last copy of the
+/// descriptor closes, also at process exit, so an abandoned drain never wedges
+/// the next run.
 struct SpoolLock {
-    _file: std::fs::File,
+    file: std::fs::File,
+}
+
+impl Drop for SpoolLock {
+    /// Unlocks the file, because a close alone can keep the lock. A child that
+    /// another thread forks holds a copy of the descriptor until it calls
+    /// exec, and the lock stays until each copy is closed (issue #6742).
+    fn drop(&mut self) {
+        let _ = self.file.unlock();
+    }
 }
 
 /// Why [`SpoolLock::acquire`] did not hand back the lock.
@@ -1209,7 +1219,7 @@ impl SpoolLock {
             .open(lock_path)
             .map_err(SpoolLockUnavailable::Unusable)?;
         match file.try_lock() {
-            Ok(()) => Ok(Self { _file: file }),
+            Ok(()) => Ok(Self { file }),
             // Another process holds the lock; skip and let the next run retry.
             Err(std::fs::TryLockError::WouldBlock) => Err(SpoolLockUnavailable::Contended),
             Err(std::fs::TryLockError::Error(err)) => Err(SpoolLockUnavailable::Unusable(err)),
@@ -2171,13 +2181,6 @@ mod tests {
         );
     }
 
-    /// How many times the post-drop reacquire is retried before the test
-    /// calls the lock genuinely stuck. Generous on purpose: the failure this
-    /// guards against is a release that never becomes visible, not one that
-    /// takes a few milliseconds under load.
-    const RELEASE_VISIBILITY_ATTEMPTS: u32 = 50;
-    const RELEASE_VISIBILITY_BACKOFF: std::time::Duration = std::time::Duration::from_millis(20);
-
     #[test]
     fn spool_lock_excludes_concurrent_acquire() {
         let dir = tempfile::tempdir().expect("tempdir");
@@ -2197,43 +2200,12 @@ mod tests {
                 panic!("second acquire should contend, not fail to open the lock file: {err}")
             }
         }
+        // A child between fork and exec holds a copy of the descriptor too.
+        let _forked = first.file.try_clone().expect("copy of the descriptor");
         drop(first);
-        // Retry the post-drop reacquire instead of demanding it succeed on the
-        // first attempt. Dropping the holder closes the descriptor, but the
-        // kernel does not promise the release is visible to the next
-        // `flock` immediately, and under a loaded parallel test run it
-        // measurably is not (issue #2460: this assertion is the one that fires,
-        // and it fires as Contended, meaning the file opened fine and the lock
-        // was simply still held).
-        //
-        // Retrying is honest rather than a mask because production never needs
-        // an immediate release. Both callers of `try_acquire`
-        // (`trim_spool_if_oversized` and the drain) treat contention as "skip,
-        // the next run picks it up", so a release that becomes visible a
-        // moment later costs nothing. What still matters, and is still
-        // asserted, is that the lock DOES come free once its holder is gone.
-        let mut reacquired = None;
-        for _ in 0..RELEASE_VISIBILITY_ATTEMPTS {
-            match SpoolLock::acquire(&lock_path) {
-                Ok(lock) => {
-                    reacquired = Some(lock);
-                    break;
-                }
-                Err(SpoolLockUnavailable::Contended) => {
-                    std::thread::sleep(RELEASE_VISIBILITY_BACKOFF);
-                }
-                Err(SpoolLockUnavailable::Unusable(err)) => panic!(
-                    "lock file became unusable between acquires, which is an environment \
-                     failure rather than a locking failure: {err}"
-                ),
-            }
+        if let Err(err) = SpoolLock::acquire(&lock_path) {
+            panic!("the lock should be free after its holder dropped, got {err:?}");
         }
-        assert!(
-            reacquired.is_some(),
-            "lock never came free after the holder dropped, across {RELEASE_VISIBILITY_ATTEMPTS} \
-             attempts over {:?}",
-            RELEASE_VISIBILITY_BACKOFF * RELEASE_VISIBILITY_ATTEMPTS,
-        );
     }
 
     #[test]
```

**File**: `crates/connect/src/telemetry_prompt.rs` (modified, +17/-6)
```diff
@@ -150,12 +150,12 @@ fn now_secs() -> u64 {
 
 /// An advisory OS lock on `telemetry-prompt.lock`, so that two servers that
 /// claim at the same time cannot both ask. The claim does not wait for the
-/// lock. The kernel releases the lock when the file handle closes, also when
-/// the process dies, so a lock file that a dead process left never blocks a
-/// claim. The lock file is never removed: a racer that opens the path after
-/// a removal would lock a different inode.
+/// lock. The kernel releases the lock when the last copy of the descriptor
+/// closes, also when the process dies, so a leftover lock file never blocks a
+/// claim. The lock file is never removed: a racer that opens the path after a
+/// removal would lock a different inode.
 struct PromptLock {
-    _file: std::fs::File,
+    file: std::fs::File,
 }
 
 impl PromptLock {
@@ -167,7 +167,16 @@ impl PromptLock {
             .open(path)
             .ok()?;
         file.try_lock().ok()?;
-        Some(Self { _file: file })
+        Some(Self { file })
+    }
+}
+
+impl Drop for PromptLock {
+    /// Unlocks the file, because a close alone can keep the lock. A child that
+    /// another thread forks holds a copy of the descriptor until it calls
+    /// exec, and the lock stays until each copy is closed (issue #6742).
+    fn drop(&mut self) {
+        let _ = self.file.unlock();
     }
 }
 
@@ -216,6 +225,8 @@ mod tests {
         let lock = dir.path().join(PROMPT_LOCK_NAME);
         let held = PromptLock::acquire(&lock).expect("first lock");
         assert!(PromptLock::acquire(&lock).is_none(), "the lock is held");
+        // A child between fork and exec holds a copy of the descriptor too.
+        let _forked = held.file.try_clone().expect("copy of the descriptor");
         drop(held);
         assert!(
             PromptLock::acquire(&lock).is_some(),
```

**File**: `crates/connect/src/type_aware_setup/cleanup.rs` (modified, +18/-3)
```diff
@@ -113,8 +113,23 @@ pub fn cleanup_targets(store: &Path) -> CleanupPlan {
     plan
 }
 
-/// Hold the setup lock of `store` until the returned file drops.
-pub fn lock_store(store: &Path) -> Result<std::fs::File, String> {
+/// The setup lock of a store. The lock is free again when this value drops.
+#[derive(Debug)]
+pub struct StoreLock {
+    pub(super) file: std::fs::File,
+}
+
+impl Drop for StoreLock {
+    /// Unlocks the file, because a close alone can keep the lock. A child that
+    /// another thread forks holds a copy of the descriptor until it calls
+    /// exec, and the lock stays until each copy is closed (issue #6742).
+    fn drop(&mut self) {
+        let _ = self.file.unlock();
+    }
+}
+
+/// Hold the setup lock of `store` until the returned value drops.
+pub fn lock_store(store: &Path) -> Result<StoreLock, String> {
     let path = store.join(SETUP_LOCK);
     let file = std::fs::OpenOptions::new()
         .create(true)
@@ -123,7 +138,7 @@ pub fn lock_store(store: &Path) -> Result<std::fs::File, String> {
         .open(&path)
         .map_err(|error| format!("cannot open {}: {error}", path.display()))?;
     match try_lock_briefly(&file) {
-        Ok(true) => Ok(file),
+        Ok(true) => Ok(StoreLock { file }),
         Ok(false) => Err(format!(
             "another `fallow setup type-aware setup` runs for {}; wait until it ends",
             store.display()
```

**File**: `crates/connect/src/type_aware_setup/tests.rs` (modified, +2/-0)
```diff
@@ -494,6 +494,8 @@ fn a_second_setup_waits_for_the_lock_of_a_running_one() {
         error.contains("another `fallow setup type-aware setup` runs"),
         "{error}"
     );
+    // A child between fork and exec holds a copy of the descriptor too.
+    let _forked = held.file.try_clone().expect("copy of the descriptor");
     drop(held);
     lock_store(store.path()).expect("the lock is free after the first setup");
 }
```

**File**: `crates/coverage-runner/src/coverage/mod.rs` (modified, +11/-2)
```diff
@@ -307,7 +307,16 @@ struct SetupRecipeState {
 
 #[derive(Debug)]
 struct CoverageSetupLock {
-    _file: File,
+    file: File,
+}
+
+impl Drop for CoverageSetupLock {
+    /// Unlocks the file, because a close alone can keep the lock. A child that
+    /// another thread forks holds a copy of the descriptor until it calls
+    /// exec, and the lock stays until each copy is closed (issue #6742).
+    fn drop(&mut self) {
+        let _ = self.file.unlock();
+    }
 }
 
 impl Default for CoverageSetupState {
@@ -333,7 +342,7 @@ impl CoverageSetupLock {
             .open(&lock_path)
             .map_err(|err| format!("failed to open {}: {err}", lock_path.display()))?;
         match file.try_lock() {
-            Ok(()) => Ok(Self { _file: file }),
+            Ok(()) => Ok(Self { file }),
             Err(std::fs::TryLockError::WouldBlock) => Err(format!(
                 "another fallow coverage setup is already running for this project. \
                  The advisory lock is at {}; retry after that process finishes.",
```

**File**: `crates/coverage-runner/src/coverage/mod_tests.rs` (modified, +6/-1)
```diff
@@ -712,14 +712,19 @@ fn setup_context_fingerprint_changes_when_recipe_inputs_change() {
 #[test]
 fn setup_lock_reports_contention() {
     let dir = tempdir().expect("tempdir should be created");
-    let _first =
+    let first =
         super::CoverageSetupLock::try_acquire(dir.path()).expect("first lock should acquire");
 
     let err = super::CoverageSetupLock::try_acquire(dir.path())
         .expect_err("second lock should report contention");
 
     assert!(err.contains("another fallow coverage setup is already running"));
     assert!(err.replace('\\', "/").contains(".fallow/setup.lock"));
+
+    // A child between fork and exec holds a copy of the descriptor too.
+    let _forked = first.file.try_clone().expect("copy of the descriptor");
+    drop(first);
+    super::CoverageSetupLock::try_acquire(dir.path()).expect("the lock is free after the drop");
 }
 
 #[cfg(unix)]
```

**File**: `crates/engine/src/installed_reads.rs` (modified, +54/-13)
```diff
@@ -141,8 +141,22 @@ fn file_is_current(record: &InstalledFileRecord) -> bool {
 mod tests {
     use super::*;
 
+    /// Writes `content` and restores the modification time.
+    fn edit_and_restore_mtime(path: &Path, content: &str) {
+        let modified = std::fs::metadata(path)
+            .and_then(|metadata| metadata.modified())
+            .expect("mtime");
+        std::fs::write(path, content).expect("edit");
+        std::fs::File::options()
+            .write(true)
+            .open(path)
+            .and_then(|file| file.set_modified(modified))
+            .expect("restore mtime");
+    }
+
     /// An edit that keeps the length and restores the modification time still
-    /// makes the record stale.
+    /// makes the record stale. The content hash shows the edit when the file
+    /// was new at the read. The change time shows it when the file was old.
     #[test]
     fn a_record_is_current_until_the_content_changes() {
         let dir = tempfile::tempdir().expect("temp dir");
@@ -158,20 +172,47 @@ mod tests {
         reads.files.retain(|path, _| *path == preset);
         reads.lookups.clear();
         reads.conflict = false;
-        let record = context_record(reads).expect("a record");
-        assert_eq!(record.files.len(), 1);
-        assert!(installed_context_is_current(&record));
-
-        let modified = std::fs::metadata(&preset)
+        let read_at = |started: std::time::SystemTime| {
+            let mut reads = reads.clone();
+            for read in reads.files.values_mut() {
+                read.started = started;
+            }
+            context_record(reads).expect("a record")
+        };
+        let written = std::fs::metadata(&preset)
             .and_then(|metadata| metadata.modified())
             .expect("mtime");
-        std::fs::write(&preset, r#"{"a":2}"#).expect("edit");
-        std::fs::File::options()
-            .write(true)
-            .open(&preset)
-            .and_then(|file| file.set_modified(modified))
-            .expect("restore mtime");
-        assert!(!installed_context_is_current(&record));
+        let new_file = read_at(written);
+        let old_file = read_at(written + std::time::Duration::from_mins(1));
+        assert_eq!(new_file.files.len(), 1);
+        assert_eq!(new_file.files[0].ctime_ns, 0, "the hash decides");
+        assert!(installed_context_is_current(&new_file));
+        assert!(installed_context_is_current(&old_file));
+
+        edit_and_restore_mtime(&preset, r#"{"a":2}"#);
+        assert!(!installed_context_is_current(&new_file));
+
+        // The kernel clock for file times is coarse, so the edit can have the
+        // change time of the first write. A real old file cannot: a record
+        // keeps the change time only when it is seconds older than the read.
+        #[cfg(unix)]
+        {
+            let stored = old_file.files[0].ctime_ns;
+            assert_ne!(stored, 0, "the change time decides");
+            let change_time = || {
+                let metadata = std::fs::metadata(&preset).expect("metadata");
+                SourceFingerprint::from_metadata(&metadata).ctime_ns
+            };
+            for _ in 0..1_000 {
+                if change_time() != stored {
+                    break;
+                }
+                std::thread::sleep(std::time::Duration::from_millis(5));
+                edit_and_restore_mtime(&preset, r#"{"a":2}"#);
+            }
+            assert_ne!(change_time(), stored, "the change time does not move");
+        }
+        assert!(!installed_context_is_current(&old_file));
     }
 
     /// A cache file can name any path. A path that leaves its directory, or
```

---

### Incident Patch 3: `6386247b` (2026-12-23)
**Commit Message**: fix!: use baselines.deadCode and reject v3 duplication modes (#7309)

* fix(config): use baselines.deadCode and reject v3 duplication modes

Keep baselines.deadCode in camelCase for the config key so 3.59.1 configs load without edits, while keeping dead_code in JSON reports, baseline files, and regression counts. Reject baselines.dead_code in v4 loading and migrate it to baselines.deadCode.

Remove the deprecated v3 duplication.mode aliases (strict, mild, weak, semantic) and DetectionMode::Weak. Reject all four names with exact replacement errors across config, CLI, MCP, NAPI, VS Code, Action, and GitLab CI, map Cargo-only MCP modes to cargo-fallow flags, keep fallow migrate v4 upgrades and extends normalization preservation intact, and update corpus scripts, contracts, and docs.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* refactor(cli,napi): extract duplication arg and parse error helpers

Move duplication CLI argument rewrite helpers out of invocations.rs into duplication_args.rs. Move NAPI duplication mode parsing out of lib.rs into duplication_mode.rs. Extract removed-argument error handling out of handle_cli_parse_error in cli_startup.rs. Preserve runtime behavior w

**File**: `.agents/skills/fallow-setup/references/ci-gate.md` (modified, +1/-1)
```diff
@@ -60,4 +60,4 @@ fallow duplication --format json --quiet --report-only --save-baseline fallow-ba
 
 `--report-only` makes each baseline save exit 0 on an existing backlog. Omit `--report-only` on later `--baseline` runs so CI enforces new findings.
 
-Commit the baseline files. Pass each file to the matching command with `--baseline <path>`. On bare `fallow`, `--baseline` holds the dead-code baseline only: set `baselines.health` and `baselines.duplication` in the config for the other two files. The GitHub Action takes one baseline file as the `baseline` input, and the GitLab template as `FALLOW_BASELINE`. `fallow audit` uses `--dead-code-baseline`, `--health-baseline`, and `--duplication-baseline` instead. `--fail-on-baseline-growth` makes a committed baseline shrink-only. After a fix, `fallow config baselines prune` removes entries that match no current finding and tightens downgraded health severity buckets, so `--fail-on-stale-baseline` stays green. Point `baselines.dead_code`, `baselines.health` and `baselines.duplication` in the config at the files. Then every command reads its baseline without a flag, and one `fallow config baselines prune` prunes all three. `--no-baseline` turns the config baselines off for one run. Tell the user how many findings the baseline contains, and suggest that the team removes them by category.
+Commit the baseline files. Pass each file to the matching command with `--baseline <path>`. On bare `fallow`, `--baseline` holds the dead-code baseline only: set `baselines.health` and `baselines.duplication` in the config for the other two files. The GitHub Action takes one baseline file as the `baseline` input, and the GitLab template as `FALLOW_BASELINE`. `fallow audit` uses `--dead-code-baseline`, `--health-baseline`, and `--duplication-baseline` instead. `--fail-on-baseline-growth` makes a committed baseline shrink-only. After a fix, `fallow config baselines prune` removes entries that match no current finding and tightens downgraded health severity buckets, so `--fail-on-stale-baseline` stays green. Point `baselines.deadCode`, `baselines.health` and `baselines.duplication` in the config at the files. Then every command reads its baseline without a flag, and one `fallow config baselines prune` prunes all three. `--no-baseline` turns the config baselines off for one run. Tell the user how many findings the baseline contains, and suggest that the team removes them by category.
```

**File**: `.agents/skills/fallow/references/cli/audit.md` (modified, +1/-1)
```diff
@@ -145,7 +145,7 @@ fallow audit \
   --dead-code-baseline fallow-baselines/dead-code.json \
   --health-baseline    fallow-baselines/health.json \
   --duplication-baseline     fallow-baselines/duplication.json
-# Set baselines.dead_code, baselines.health and baselines.duplication in the config to use these paths for each audit.
+# Set baselines.deadCode, baselines.health and baselines.duplication in the config to use these paths for each audit.
 # Use the analysis flags above. The global --baseline and --save-baseline flags exit with code 2 on audit.
 ```
 
```

**File**: `.agents/skills/fallow/references/cli/duplication.md` (modified, +2/-2)
```diff
@@ -14,7 +14,7 @@ By default, `fallow duplication` excludes two independent groups of files before
 |---|---|---|---|
 | `--only-rules` | `string` | - | Report only these rules or groups (comma-separated, repeatable). An empty list reports nothing. Use a report rule code or a group. Valid names: suppressions, code-duplication, stale-suppression, invalid-suppression-marker. |
 | `--skip-rules` | `string` | - | Exclude these rules or groups (comma-separated, repeatable). Use a report rule code or a group. Valid names: suppressions, code-duplication, stale-suppression, invalid-suppression-marker. |
-| `--mode` | `exact\|structural\|loose` | - | Match exact tokens (default), local renames (structural) or all names and literals (loose). The v3 aliases strict, mild, weak and semantic are deprecated |
+| `--mode` | `exact\|structural\|loose` | - | Match exact tokens (default), local renames (structural) or all names and literals (loose) |
 | `--near` | `bool` | `false` | Enable function-scoped near-miss clone detection |
 | `--min-tokens` | `string` | - | Minimum token count for a clone group. Defaults to the config file value, or `50` if unset |
 | `--min-lines` | `string` | - | Minimum line count for a clone group. Defaults to the config file value, or `5` if unset |
@@ -43,7 +43,7 @@ With `--group-by`, each clone group goes to its **largest owner** (the most inst
 | `structural` | Allow consistent local renames and strip annotations inside functions with bodies |
 | `loose` | Normalize all names and literal values |
 
-The deprecated names `strict` and `mild` select `exact`. The name `weak` selects `exact` with `ignoreStringValues: true`. The name `semantic` selects `loose`.
+V4 rejects the v3 mode names `strict`, `mild`, `weak`, and `semantic` with exact replacements (`exact`, `exact` with `ignoreStringValues: true`, and `loose` with `consistentIdentifiers: false` to keep v3 matches). Run `fallow migrate v4 --write` to upgrade v3 configs.
 
 Use `--near` for advisory Type-3 matches. Read `near_clone_groups` for their `similarity`. Only `code-duplication` findings count toward duplication statistics and gates. Omit the threshold to disable it. Zero permits no duplication.
 
```

**File**: `.agents/skills/fallow/references/gotchas.md` (modified, +1/-1)
```diff
@@ -212,7 +212,7 @@ fallow dead-code --format json --quiet --save-baseline fallow-baselines/dead-cod
 fallow dead-code --format json --quiet --baseline fallow-baselines/dead-code.json --fail-on-findings
 ```
 
-Commit the baseline file to your repo. When a fix removes a finding or lowers a health finding severity, its entry stays in the file until you prune it. `fallow config baselines prune` removes entries that match no current finding, tightens downgraded health severity buckets (reported in `tightened[]`), and never adds an entry, so it is safe to run after each fix. It reads the paths in `baselines.dead_code`, `baselines.health` and `baselines.duplication`. A prune runs in one mode and refuses a file saved in another mode, because the run cannot see the findings of that file. For a file saved with `--production` or `--include-entry-exports`, pass the same flag to the prune. When other configured baselines use a different mode, pass `--only-analyses <dead-code|health|duplication>` to select only the matching kinds. The refusal exits 2 and prints the command to use. Do not save the file again to clear a refusal without a review of its findings.
+Commit the baseline file to your repo. When a fix removes a finding or lowers a health finding severity, its entry stays in the file until you prune it. `fallow config baselines prune` removes entries that match no current finding, tightens downgraded health severity buckets (reported in `tightened[]`), and never adds an entry, so it is safe to run after each fix. It reads the paths in `baselines.deadCode`, `baselines.health` and `baselines.duplication`. A prune runs in one mode and refuses a file saved in another mode, because the run cannot see the findings of that file. For a file saved with `--production` or `--include-entry-exports`, pass the same flag to the prune. When other configured baselines use a different mode, pass `--only-analyses <dead-code|health|duplication>` to select only the matching kinds. The refusal exits 2 and prints the command to use. Do not save the file again to clear a refusal without a review of its findings.
 
 ---
 
```

**File**: `.agents/skills/fallow/references/patterns.md` (modified, +2/-2)
```diff
@@ -345,7 +345,7 @@ As you fix existing findings or lower the severity of baselined health findings,
 fallow config baselines prune --only-analyses dead-code --dead-code-baseline fallow-baselines/dead-code.json --format json --quiet
 ```
 
-With `baselines.dead_code`, `baselines.health` and `baselines.duplication` in the config, every command reads its baseline without a flag, and `fallow config baselines prune` prunes all three files in one run. Pass `--only-analyses <dead-code|health|duplication>` to select specific baseline kinds when other configured baselines use a different mode. Pass `--production` or `--include-entry-exports` when the file was saved with that flag, or the prune refuses the file. Use `--save-baseline` only to record new findings on purpose. `fallow setup hooks install --target git --prune-baselines` runs the prune in the pre-commit hook and stages the pruned files.
+With `baselines.deadCode`, `baselines.health` and `baselines.duplication` in the config, every command reads its baseline without a flag, and `fallow config baselines prune` prunes all three files in one run. Pass `--only-analyses <dead-code|health|duplication>` to select specific baseline kinds when other configured baselines use a different mode. Pass `--production` or `--include-entry-exports` when the file was saved with that flag, or the prune refuses the file. Use `--save-baseline` only to record new findings on purpose. `fallow setup hooks install --target git --prune-baselines` runs the prune in the pre-commit hook and stages the pruned files.
 
 ### Duplication baseline
 
@@ -886,7 +886,7 @@ Caveat for root-only path aliases: in monorepos where TypeScript path aliases (e
 
 Save counts to a separate file with `--save-regression-baseline counts.json`. Use `--regression-baseline counts.json` for the comparison.
 
-The paths in `baselines.dead_code`, `baselines.health` and `baselines.duplication` can name one v4 file. Each save updates the selected analysis. Architecture shares the dead-code keys. Health compares function identities. If the analysis settings differ, the comparison exits with code 2. Run with the saved settings or save a new baseline after review.
+The paths in `baselines.deadCode`, `baselines.health` and `baselines.duplication` can name one v4 file. Each save updates the selected analysis. Architecture shares the dead-code keys. Health compares function identities. If the analysis settings differ, the comparison exits with code 2. Run with the saved settings or save a new baseline after review.
 
 Run `fallow migrate --from old.json` to print the converted baseline. Check the settings before you use it. If the old file lacks identities, save a new baseline from the original project revision.
 
```

**File**: `.claude/skills/fallow-setup/references/ci-gate.md` (modified, +1/-1)
```diff
@@ -60,4 +60,4 @@ fallow duplication --format json --quiet --report-only --save-baseline fallow-ba
 
 `--report-only` makes each baseline save exit 0 on an existing backlog. Omit `--report-only` on later `--baseline` runs so CI enforces new findings.
 
-Commit the baseline files. Pass each file to the matching command with `--baseline <path>`. On bare `fallow`, `--baseline` holds the dead-code baseline only: set `baselines.health` and `baselines.duplication` in the config for the other two files. The GitHub Action takes one baseline file as the `baseline` input, and the GitLab template as `FALLOW_BASELINE`. `fallow audit` uses `--dead-code-baseline`, `--health-baseline`, and `--duplication-baseline` instead. `--fail-on-baseline-growth` makes a committed baseline shrink-only. After a fix, `fallow config baselines prune` removes entries that match no current finding and tightens downgraded health severity buckets, so `--fail-on-stale-baseline` stays green. Point `baselines.dead_code`, `baselines.health` and `baselines.duplication` in the config at the files. Then every command reads its baseline without a flag, and one `fallow config baselines prune` prunes all three. `--no-baseline` turns the config baselines off for one run. Tell the user how many findings the baseline contains, and suggest that the team removes them by category.
+Commit the baseline files. Pass each file to the matching command with `--baseline <path>`. On bare `fallow`, `--baseline` holds the dead-code baseline only: set `baselines.health` and `baselines.duplication` in the config for the other two files. The GitHub Action takes one baseline file as the `baseline` input, and the GitLab template as `FALLOW_BASELINE`. `fallow audit` uses `--dead-code-baseline`, `--health-baseline`, and `--duplication-baseline` instead. `--fail-on-baseline-growth` makes a committed baseline shrink-only. After a fix, `fallow config baselines prune` removes entries that match no current finding and tightens downgraded health severity buckets, so `--fail-on-stale-baseline` stays green. Point `baselines.deadCode`, `baselines.health` and `baselines.duplication` in the config at the files. Then every command reads its baseline without a flag, and one `fallow config baselines prune` prunes all three. `--no-baseline` turns the config baselines off for one run. Tell the user how many findings the baseline contains, and suggest that the team removes them by category.
```

**File**: `.claude/skills/fallow/references/cli/audit.md` (modified, +1/-1)
```diff
@@ -145,7 +145,7 @@ fallow audit \
   --dead-code-baseline fallow-baselines/dead-code.json \
   --health-baseline    fallow-baselines/health.json \
   --duplication-baseline     fallow-baselines/duplication.json
-# Set baselines.dead_code, baselines.health and baselines.duplication in the config to use these paths for each audit.
+# Set baselines.deadCode, baselines.health and baselines.duplication in the config to use these paths for each audit.
 # Use the analysis flags above. The global --baseline and --save-baseline flags exit with code 2 on audit.
 ```
 
```

**File**: `.claude/skills/fallow/references/cli/duplication.md` (modified, +2/-2)
```diff
@@ -14,7 +14,7 @@ By default, `fallow duplication` excludes two independent groups of files before
 |---|---|---|---|
 | `--only-rules` | `string` | - | Report only these rules or groups (comma-separated, repeatable). An empty list reports nothing. Use a report rule code or a group. Valid names: suppressions, code-duplication, stale-suppression, invalid-suppression-marker. |
 | `--skip-rules` | `string` | - | Exclude these rules or groups (comma-separated, repeatable). Use a report rule code or a group. Valid names: suppressions, code-duplication, stale-suppression, invalid-suppression-marker. |
-| `--mode` | `exact\|structural\|loose` | - | Match exact tokens (default), local renames (structural) or all names and literals (loose). The v3 aliases strict, mild, weak and semantic are deprecated |
+| `--mode` | `exact\|structural\|loose` | - | Match exact tokens (default), local renames (structural) or all names and literals (loose) |
 | `--near` | `bool` | `false` | Enable function-scoped near-miss clone detection |
 | `--min-tokens` | `string` | - | Minimum token count for a clone group. Defaults to the config file value, or `50` if unset |
 | `--min-lines` | `string` | - | Minimum line count for a clone group. Defaults to the config file value, or `5` if unset |
@@ -43,7 +43,7 @@ With `--group-by`, each clone group goes to its **largest owner** (the most inst
 | `structural` | Allow consistent local renames and strip annotations inside functions with bodies |
 | `loose` | Normalize all names and literal values |
 
-The deprecated names `strict` and `mild` select `exact`. The name `weak` selects `exact` with `ignoreStringValues: true`. The name `semantic` selects `loose`.
+V4 rejects the v3 mode names `strict`, `mild`, `weak`, and `semantic` with exact replacements (`exact`, `exact` with `ignoreStringValues: true`, and `loose` with `consistentIdentifiers: false` to keep v3 matches). Run `fallow migrate v4 --write` to upgrade v3 configs.
 
 Use `--near` for advisory Type-3 matches. Read `near_clone_groups` for their `similarity`. Only `code-duplication` findings count toward duplication statistics and gates. Omit the threshold to disable it. Zero permits no duplication.
 
```

#### Recent Merged Pull Requests:
- **PR #7331** (2026-12-23): fix(migrate): keep test files out after a migration with Fallow 3.59 (@BartWaardenburg)
- **PR #7313** (2026-12-23): fix(migrate): convert the baselines that only a command option names (@BartWaardenburg)
- **PR #7309** (2026-12-23): fix!: use baselines.deadCode and reject v3 duplication modes (@BartWaardenburg)
- **PR #7308** (2026-12-23): perf(plugins): skip needless page globs and root lookups in cold runs (@BartWaardenburg)
- **PR #7307** (2026-12-23): fix!: align v4 inspect-target kind, remove email hash alias and dead statusBar setting (@BartWaardenburg)
- **PR #7297** (2026-12-23): fix(migrate): continue past clone keys and baseline entries without a match (@BartWaardenburg)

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

## X. repair warm-run warnings, cache keys and linked roots

**RULE**:
When implementing operations in `changelog.d/fix-v401-cache-warm-hooks-symlinks.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fallow-rs/fallow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cd953f81`: repair warm-run warnings, cache keys and linked roots. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/fix-v401-cache-warm-hooks-symlinks.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
### Fixed

- **A warm run repeats the warnings of a cold run.** A run that used the graph
  cache did not print the warnings about re-export cycles, re-export self-loops
  and a `tsconfig.json` that does not load. Each run now prints them.
  (Closes [#7052](https://github.com/fallow-rs/fallow/issues/7052),
  [#6993](https://github.com/fallow-rs/fallow/issues/6993))
- **The graph cache keeps `a\b.ts` and `a/b.ts` apart on macOS and Linux.** Both
  files had the same cache key, so a project with both files never used the
  cache. The first run after the update builds the graph cache again.
  (Closes [#6836](https://github.com/fallow-rs/fallow/issues/6836))
- **Security runs that overlap in one process use the correct cache entry.** Two
  runs in the MCP server or the Node API shared one record of the installed
  files that they read. Each run now has its own record.
  (Closes [#7037](https://github.com/fallow-rs/fallow/issues/7037))
- **The agent commit gate does not lose a repository when a child process
  fails.** The gate now finds the repositories of a `git commit` or `git push`
  command without child processes. Run `fallow setup hooks install --target agent`
  again to update a
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cd953f81` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
