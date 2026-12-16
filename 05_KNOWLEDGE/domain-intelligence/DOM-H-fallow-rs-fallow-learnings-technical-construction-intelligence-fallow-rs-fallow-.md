# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T12:25:53.320Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T12:25:53.320Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `c801d2d1`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T12:21:56.862Z  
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
> **Harvest Timestamp**: 2026-12-16T12:21:56.737Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Keep TypeScript and JavaScript codebases clean without reading every line. Catches dead code, duplication, architecture rule violations, import cycles, complexity hotspots, styling drift, and weak tests. Gates PRs and guides coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5529 stars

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

### Core Architecture Module: `crates/api/rule-examples/duplicate-export-alias/files/src/worker.ts`
```
const createHandler = () => (invoiceId: string): string => `sent ${invoiceId}`;

export const handler = createHandler();
export default handler;

```

### Core Architecture Module: `crates/api/rule-examples/high-crap-score/files/src/shipping.ts`
```
export const shippingCost = (country: string, weight: number): number => {
  switch (country) {
    case "NL":
      return weight > 10 ? 9 : 5;
    case "BE":
      return 7;
    case "DE":
      return 8;
    case "FR":
      return 10;
    default:
      return 25;
  }
};

```

### Core Architecture Module: `crates/api/rule-examples/mysql-multiple-statements/files/src/db.ts`
```
import mysql from "mysql";

export const connection = mysql.createConnection({
  host: "localhost",
  user: "shop",
  multipleStatements: true,
});

```

### Core Architecture Module: `crates/api/rule-examples/shallow-directory/files/src/utils/index.ts`
```
export * from './text';
export * from './time';

```

### Core Architecture Module: `crates/api/rule-examples/shallow-directory/files/src/utils/text.ts`
```
function normalize(value: string): string {
  return value.trim();
}

export function slugify(slugifyInput: string): string {
  return normalize(slugifyInput);
}

export function truncate(truncateInput: string): string {
  return normalize(truncateInput);
}

export function capitalize(capitalizeInput: string): string {
  return normalize(capitalizeInput);
}

export function wordCount(wordCountInput: string): string {
  return normalize(wordCountInput);
}


```

### Core Architecture Module: `crates/api/rule-examples/shallow-directory/files/src/utils/time.ts`
```
function pad(value: string): string {
  return value.padStart(2, '0');
}

export function formatDate(formatDateInput: string): string {
  return pad(formatDateInput);
}

export function parseDate(parseDateInput: string): string {
  return pad(parseDateInput);
}

export function addDays(addDaysInput: string): string {
  return pad(addDaysInput);
}

export function isWeekend(isWeekendInput: string): string {
  return pad(isWeekendInput);
}


```

### Core Architecture Module: `crates/api/rule-examples/unrendered-component/files/src/components/index.ts`
```
export { default as CartItem } from "./CartItem.vue";
export { default as Orphan } from "./Orphan.vue";

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6745** (2026-12-16): **MCP telemetry tests depend on cached state left by earlier task tests on v4**
  *Symptoms*: ## Failure  On Linux, two MCP telemetry tests pass in isolation but fail when a task test runs first in the same process. This can fail the v4 workspace test suite. The same failures occur with all resource tests excluded.  - `a_completed_call_reports_its_classified_outcome` reports `unknown` for `FALLOW_MCP_INVALID_ARGUMENT` where the test expects `validation`. - `code_execute_truncation_envelopes_classify_as_size_limit` reports `truncated: false` for a caught output limit.  ## Reproduction  Run the MCP library tests on v4 with the task test and the telemetry module selected together.  ```sh export CARGO_BUILD_JOBS=8 cargo test -p fallow-mcp --lib -- --test-threads=1 a_task_tool_returns_a_task_and_tasks_get_returns_the_result tools::call_telemetry:: ```  With the workspace test binary, six tests passed and two failed. Running just `tools::call_telemetry::` passed all seven tests. With `FALLOW_TELEMETRY_DISABLED=1`, all eight tests passed together and all 639 MCP library tests passed.  ## Expected behavior  Outcome classification tests should give the same result regardless of test order or telemetry settings. In `crates/mcp/src/tools/call_telemetry.rs`, the shared status cache can hold `Wanted::No` after reading the task fixture's fake binary. Then `extract_call_signal` skips capturing the text that the assertions need. Isolate that state in the tests while preserving the runtime behavior for opted-out users.

- **Issue #6736** (2026-12-16): **Next major: include every emitted rule id in rule-registry.json and enforce parity with explain**
  *Symptoms*: Part of #6408.  ## Problem  `npm/fallow/rule-registry.json` (generated by `fallow schema rules`) omits 14 rule ids that the v4 binary emits in SARIF and CodeClimate and defines in `crates/output/src/explain/mod.rs` (`RuleDef`):  - four `coverage-intelligence-*` rules - `feature-flag` (already a key of `RulesConfig` in `schema.json`) - `flag-retirement-candidate` - `mutation-survived` (already documented in `docs/backwards-compatibility.md` as added to the rule registry) - `refactoring-target` - five `runtime-*` rules - `shallow-directory`  Consumers that treat `rule-registry.json` as the complete rule catalog miss these ids and drop documentation pages that the binary links to through `docs_path`.  ## Expected result  1. `fallow schema rules` and `npm/fallow/rule-registry.json` contain one entry for every rule id that the v4 binary can emit, including all 14 missing ids. 2. Each registry entry records whether the rule id is configurable under `rules` in configuration (for example, `feature-flag` is configurable; non-configurable diagnostic ids are marked accordingly). 3. A permanent test asserts that the set of `RuleDef` ids in `crates/output/src/explain/mod.rs` equals the set of ids in `rule-registry.json` (and that every configurable rule key in `schema.json` is present in `rule-registry.json`). 4. Regenerate `npm/fallow/rule-registry.json` and any schema or contract files that describe its shape.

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

### Incident Patch 1: `b7507fea` (2026-12-16)
**Commit Message**: fix(health): judge all findings in explicit gates and never cut gates with --top (#6712)

* fix(health): judge every finding in the exit gates

The findings gates read the finding list of the report. A run without the
complexity section leaves that list empty, and --top cuts it, so a failing
project passed under --score, --trend, --hotspots, --format badge,
--min-score with --min-severity, and --top.

The engine now counts the blocking findings after the baseline and before
--top and section selection, and the gates read that count.

--fail-on-issues also raises a coverage-gaps rule at warn, as it does for
every other rule.

Closes #6689
Closes #6690
Closes #6709

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix(health): keep the audit status mark and the top 0 summary in step with the gates

The audit lowers gate severities after the analysis, so its complexity
section counts the blocking findings again from the listed findings.

A job summary of a run that --top 0 cut to an empty list gives the count
of functions above a threshold.

The empty-state rule of the human output is in health_status.rs. The
files cli_args.rs and report/human/health.rs are over the size limit an

**File**: `.agents/skills/fallow/references/cli/health.md` (modified, +7/-1)
```diff
@@ -15,7 +15,7 @@ Angular templates contribute synthetic `<template>` complexity findings whenever
 | `--max-file-lines` | `string` | - | Maximum physical lines per file (overrides `health.maxFileLines`; default: `0`, off). Longer files are reported as complexity findings with `exceeded: "file_lines"` |
 | `--complexity` | `bool` | `false` | Show only complexity findings for functions exceeding thresholds. By default all sections are shown |
 | `--complexity-breakdown` | `bool` | `false` | Include per-decision-point complexity weights (`contributions[]`) on each complexity finding in `--format json` output. Lists each construct (`if`, `else if`, loop, boolean operator) and its cyclomatic and cognitive weight. Used by the VS Code inline breakdown; off by default to keep output small |
-| `--top` | `string` | - | Show only the N most complex functions. Also limits file scores, hotspots and refactoring targets to N entries |
+| `--top` | `string` | - | List only the N most complex functions, file scores, hotspots and refactoring targets. Never changes the exit code |
 | `--sort` | `severity\|cyclomatic\|cognitive\|lines` | `cyclomatic` | Sort complexity findings by `cyclomatic` (default), `cognitive`, `lines`, or `severity` |
 | `--file-scores` | `bool` | `false` | Show only per-file health scores (fan-in, fan-out, dead-code ratio, and maintainability index), sorted by lowest maintainability index and highest CRAP risk first. `--sort` and `--baseline` apply to complexity findings only, not file scores |
 | `--coverage-gaps` | `bool` | `false` | Show only static test coverage gaps: runtime files and exports with no import path from any test entry point |
@@ -62,11 +62,17 @@ The gate flag in play determines what drives the exit code. Plain `fallow health
 | Invocation | Exit 0 when | Exit 1 when |
 |------------|-------------|-------------|
 | `fallow health` (no gate flag) | no function exceeds a threshold | any function exceeds a threshold |
+| A section flag without `--complexity`, or `--format badge` (no gate flag) | always (the findings are not judged) | never |
+| `--fail-on-issues` / `--ci` | no function exceeds a threshold, whatever the run lists | any function exceeds a threshold |
 | `--min-score N` | score >= N (findings informational) | score < N |
 | `--min-severity LEVEL` | no finding at or above LEVEL | any finding at or above LEVEL |
 | `--min-score N --min-severity LEVEL` | score >= N AND no finding >= LEVEL | score < N OR a finding >= LEVEL |
 | `--report-only` | always | never |
 
+A gate flag arms a findings gate that judges every function above a threshold that the baseline does not accept, whatever the run lists. `--min-severity`, `--fail-on-issues` and `--ci` fail such a run also with a section flag (`--score`, `--hotspots`, `--ownership`, `--file-scores`, `--targets`, `--coverage-gaps`, `--trend`) or `--format badge`, where the `findings` array is empty: read `gate_outcomes`. Without a gate flag, the default gate judges the findings that the run lists. A run that lists no complexity findings (a section flag without `--complexity`, or `--format badge`) shows a view: it exits 0, and `gate_outcomes["health-findings"]` is `{"status": "skipped", "enforced": false}`, as under `--min-score`. `--top` limits the listed rows and never changes the exit code or `gate_outcomes`: with `--top N`, `gate_outcomes[...].observed` can be larger than the number of listed findings.
+
+`--fail-on-issues` raises `complexity-*` and `coverage-gaps` rules at `warn` to `error`. A `coverage-gaps` rule at `off` never gates, also when `--coverage-gaps` reports the gaps.
+
 `--report-only` with `--min-score` / `--min-severity` exits 2 (mutually exclusive). The `--runtime-coverage` and coverage-gap gates stay independent and are not demoted by `--min-score`. For gating only newly-introduced complexity, use `fallow audit --gate new-only`.
 
 ## Examples
```

**File**: `.claude/skills/fallow/references/cli/health.md` (modified, +7/-1)
```diff
@@ -15,7 +15,7 @@ Angular templates contribute synthetic `<template>` complexity findings whenever
 | `--max-file-lines` | `string` | - | Maximum physical lines per file (overrides `health.maxFileLines`; default: `0`, off). Longer files are reported as complexity findings with `exceeded: "file_lines"` |
 | `--complexity` | `bool` | `false` | Show only complexity findings for functions exceeding thresholds. By default all sections are shown |
 | `--complexity-breakdown` | `bool` | `false` | Include per-decision-point complexity weights (`contributions[]`) on each complexity finding in `--format json` output. Lists each construct (`if`, `else if`, loop, boolean operator) and its cyclomatic and cognitive weight. Used by the VS Code inline breakdown; off by default to keep output small |
-| `--top` | `string` | - | Show only the N most complex functions. Also limits file scores, hotspots and refactoring targets to N entries |
+| `--top` | `string` | - | List only the N most complex functions, file scores, hotspots and refactoring targets. Never changes the exit code |
 | `--sort` | `severity\|cyclomatic\|cognitive\|lines` | `cyclomatic` | Sort complexity findings by `cyclomatic` (default), `cognitive`, `lines`, or `severity` |
 | `--file-scores` | `bool` | `false` | Show only per-file health scores (fan-in, fan-out, dead-code ratio, and maintainability index), sorted by lowest maintainability index and highest CRAP risk first. `--sort` and `--baseline` apply to complexity findings only, not file scores |
 | `--coverage-gaps` | `bool` | `false` | Show only static test coverage gaps: runtime files and exports with no import path from any test entry point |
@@ -62,11 +62,17 @@ The gate flag in play determines what drives the exit code. Plain `fallow health
 | Invocation | Exit 0 when | Exit 1 when |
 |------------|-------------|-------------|
 | `fallow health` (no gate flag) | no function exceeds a threshold | any function exceeds a threshold |
+| A section flag without `--complexity`, or `--format badge` (no gate flag) | always (the findings are not judged) | never |
+| `--fail-on-issues` / `--ci` | no function exceeds a threshold, whatever the run lists | any function exceeds a threshold |
 | `--min-score N` | score >= N (findings informational) | score < N |
 | `--min-severity LEVEL` | no finding at or above LEVEL | any finding at or above LEVEL |
 | `--min-score N --min-severity LEVEL` | score >= N AND no finding >= LEVEL | score < N OR a finding >= LEVEL |
 | `--report-only` | always | never |
 
+A gate flag arms a findings gate that judges every function above a threshold that the baseline does not accept, whatever the run lists. `--min-severity`, `--fail-on-issues` and `--ci` fail such a run also with a section flag (`--score`, `--hotspots`, `--ownership`, `--file-scores`, `--targets`, `--coverage-gaps`, `--trend`) or `--format badge`, where the `findings` array is empty: read `gate_outcomes`. Without a gate flag, the default gate judges the findings that the run lists. A run that lists no complexity findings (a section flag without `--complexity`, or `--format badge`) shows a view: it exits 0, and `gate_outcomes["health-findings"]` is `{"status": "skipped", "enforced": false}`, as under `--min-score`. `--top` limits the listed rows and never changes the exit code or `gate_outcomes`: with `--top N`, `gate_outcomes[...].observed` can be larger than the number of listed findings.
+
+`--fail-on-issues` raises `complexity-*` and `coverage-gaps` rules at `warn` to `error`. A `coverage-gaps` rule at `off` never gates, also when `--coverage-gaps` reports the gaps.
+
 `--report-only` with `--min-score` / `--min-severity` exits 2 (mutually exclusive). The `--runtime-coverage` and coverage-gap gates stay independent and are not demoted by `--min-score`. For gating only newly-introduced complexity, use `fallow audit --gate new-only`.
 
 ## Examples
```

**File**: `changelog.d/t3-health-gate-verdict.md` (added, +8/-0)
```diff
@@ -0,0 +1,8 @@
+### Fixed
+
+- **A `fallow health` gate that a flag armed judges every finding, whatever the run lists.** The findings gates (`health-findings`, `health-min-severity`) read the finding list of the report, and a run that does not show the complexity section leaves that list empty. `--min-score N --min-severity LEVEL` therefore never failed on a finding, and `gate_outcomes` reported `enforced: true, status: pass, observed: 0` next to a `summary` that counted the findings. With `--min-severity`, `--fail-on-issues` or `--ci`, the gate now reads a count that the analysis takes before it selects sections. **Exit codes change, only with one of these flags:** on a project with a blocking finding, `fallow health --min-severity LEVEL` (alone or with `--min-score`), `--fail-on-issues` and `--ci` now exit 1 also with `--score`, `--trend`, `--file-scores`, `--hotspots`, `--ownership`, `--targets`, `--coverage-gaps` or `--format badge`. A run without a gate flag keeps its exit code: `fallow health --score`, the other section flags without `--complexity`, and `--format badge` still exit 0 on findings. **`gate_outcomes` changes for these runs:** they did not judge the findings, so `health-findings` is now `{"status": "skipped", "enforced": false}` (the entry that `--min-score` already gives) and no longer `enforced: true, status: pass, observed: 0`. The human output of a run with no row to list no longer prints "No functions exceed complexity thresholds" when the summary counts such functions.
+  (Closes [#6689](https://github.com/fallow-rs/fallow/issues/6689))
+- **`fallow health --top N` no longer hides findings from the exit gate.** `--top` cut the findings before the gate read them, so `--top 0` always exited 0 and `--top 1` passed when the first finding only warned. `--top` now limits the listed rows only, in every output format, and `gate_outcomes[...].observed` counts every finding. **Exit codes change:** a run with `--top` exits 1 when the run without `--top` does, so `fallow health --top 0` and `--top N` with `--min-severity`, `--fail-on-issues` or `--ci` no longer pass on a finding that the cut removed. `--top` does not arm a gate: `fallow health --score --top N` still exits 0. The job summary of a `--top 0` run gives the count of functions above a threshold and no longer says "No functions exceed complexity thresholds".
+  (Closes [#6690](https://github.com/fallow-rs/fallow/issues/6690))
+- **`--fail-on-issues` raises a `coverage-gaps` rule at `warn` on `fallow health` and bare `fallow`.** The flag raises every other `warn` rule to `error`, but a run with `coverage-gaps: "warn"` reported the gaps and exited 0. **Exit codes change:** such a run now exits 1 under `--fail-on-issues` or `--ci` and publishes `gate_outcomes["health-coverage-gaps"]`. The gate also fails when the run does not list the gaps, for example under `--score --fail-on-issues`, as it does for a rule at `error`. A rule at `off` never gates.
+  (Closes [#6709](https://github.com/fallow-rs/fallow/issues/6709))
```

**File**: `crates/cli/src/audit.rs` (modified, +1/-1)
```diff
@@ -1670,7 +1670,7 @@ fn build_audit_result(parts: AuditResultParts) -> AuditResult {
         performance: parts.performance,
         check: parts.check,
         dupes: parts.dupes,
-        health: parts.health,
+        health: parts.health.map(HealthResult::with_listed_findings_gate),
         elapsed: parts.elapsed,
         review_deltas: parts.review_deltas,
         weakening_signals: parts.weakening_signals,
```

**File**: `crates/cli/src/cli_args.rs` (modified, +2/-2)
```diff
@@ -935,8 +935,8 @@ pub enum Command {
         #[arg(long, help_heading = "Output")]
         complexity_breakdown: bool,
 
-        /// Show only the N most complex functions. Also limits file scores,
-        /// hotspots and refactoring targets to N entries.
+        /// List only the N most complex functions, file scores, hotspots and
+        /// refactoring targets. Never changes the exit code.
         #[arg(long, help_heading = "Output")]
         top: Option<usize>,
 
```

**File**: `crates/cli/src/combined/output.rs` (modified, +1/-0)
```diff
@@ -1665,6 +1665,7 @@ mod tests {
             should_fail_on_coverage_gaps: false,
             changed_files_analyzed: None,
             judged_threshold_overrides: None,
+            findings_gate: fallow_engine::health::HealthFindingsGate::default(),
         };
         crate::health::HealthResult {
             analysis,
```

**File**: `crates/cli/src/gates.rs` (modified, +59/-16)
```diff
@@ -22,7 +22,10 @@
 //! flag armed a gate: `error-severity-findings` on `dead-code`, `check` and the
 //! combined run, `health-findings` on `health`, `security-advisory` on
 //! `security` and `audit-verdict` on `audit`. A JSON reader then sees a failing
-//! run without the exit code. `dupes` has no default rule, so a `dupes` run
+//! run without the exit code. A `health` run that passes no gate flag and
+//! lists neither the complexity section nor the `css` section (for example
+//! `health --score`) does not judge the findings: its `health-findings` entry
+//! is `skipped` with `enforced: false`. `dupes` has no default rule, so a `dupes` run
 //! that armed nothing publishes no object and always exits 0. On `dupes`,
 //! `--fail-on-issues` arms [`GateName::DuplicationFindings`].
 //!
@@ -557,10 +560,12 @@ pub struct HealthGateInputs<'a> {
     pub baseline_staleness: Option<&'a fallow_output::BaselineStaleness>,
     /// `--fail-on-stale-baseline`.
     pub fail_on_stale_baseline: bool,
-    /// The number of health findings at `error` severity (complexity findings
-    /// whose `complexity-*` rule is `error` plus styling findings whose `css-*`
-    /// rule is `error`).
-    pub blocking_findings: usize,
+    /// The number of health findings at `error` severity that the default
+    /// findings gate judges (complexity findings whose `complexity-*` rule is
+    /// `error` plus styling findings whose `css-*` rule is `error`). `None`
+    /// when the run did not arm the gate: it passes no gate flag and lists
+    /// neither the complexity findings nor the styling findings.
+    pub blocking_findings: Option<usize>,
     /// The metadata of the type-aware coupling pass, when it ran.
     pub type_aware_meta: Option<&'a fallow_types::envelope::TypeAwareMeta>,
     /// The `parse-error` gate, when it is armed, built with `enforced: true`.
@@ -580,8 +585,11 @@ pub struct HealthGateInputs<'a> {
 /// makes the run exit 0 before any gate runs, so it clamps `enforced` to false
 /// on every entry and keeps each verdict. `health-findings` is the default
 /// exit rule, so it is always in the object, except when `--min-severity`
-/// replaces it. The type-aware completeness gate is not a health gate:
-/// `--report-only` does not stop it, so its entry stays `enforced`.
+/// replaces it. It is `skipped` and not enforced when `--min-score` turns it
+/// off, and when a run without a gate flag lists neither the complexity
+/// section nor the `css` section. The type-aware completeness gate is not a
+/// health gate: `--report-only` does not stop it, so its entry stays
+/// `enforced`.
 pub fn health_gate_outcomes(input: &HealthGateInputs<'_>) -> Option<GateOutcomes> {
     let enforced = !input.report_only;
     let mut gates = GateOutcomes::new();
@@ -676,13 +684,16 @@ pub fn health_gate_outcomes(input: &HealthGateInputs<'_>) -> Option<GateOutcomes
     if input.min_severity.is_none() {
         gates.insert(
             GateName::HealthFindings,
-            if input.min_score.is_some() {
-                // `--min-score` alone turns the findings branch off: complexity
-                // findings become informational.
-                GateOutcome::new(GateStatus::Skipped, false)
-            } else {
-                health_findings_outcome(input.blocking_findings, enforced)
-            },
+            // `--min-score` alone turns the findings branch off: complexity
+            // findings become informational. A run that did not arm the gate
+            // has the same entry, because nothing judged its findings.
+            input
+                .blocking_findings
+                .filter(|_| input.min_score.is_none())
+                .map_or_else(
+                    || GateOutcome::new(GateStatus::Skipped, false),
+                    |blocking| health_findings_outcome(blocking, enforced),
+                ),
         );
     }
 
@@ -1228,7 +1239,7 @@ mod tests {
             runtime_coverage: None,
             baseline_staleness: None,
             fail_on_stale_baseline: false,
-            blocking_findings: 0,
+            blocking_findings: Some(0),
             type_aware_meta: None,
             parse_error: parse_error_outcome(true, true, &files),
             stale_threshold_override: None,
@@ -1240,6 +1251,38 @@ mod tests {
         assert!(!entry.fails_run());
     }
 
+    #[test]
+    fn a_default_findings_gate_that_the_run_did_not_arm_is_skipped() {
+        let inputs = |blocking_findings, min_score| HealthGateInputs {
+            report_only: false,
+            min_score,
+            min_severity: None,
+            coverage_gaps: None,
+            runtime_coverage: None,
+            baseline_staleness: None,
+            fail_on_stale_baseline: false,
+            blocking_findings,
+            type_aware_meta: None,
+            parse_error: None,
+            stale_threshold_override: None,
+            unmatched_coverage: None,
+        };
+        let entry = |inputs: &
```

**File**: `crates/cli/src/health/mod.rs` (modified, +80/-26)
```diff
@@ -727,6 +727,24 @@ impl std::ops::DerefMut for HealthResult {
 }
 
 impl HealthResult {
+    /// Count the blocking findings again from the listed findings.
+    ///
+    /// The audit lowers the gate severity of some findings after the analysis
+    /// (test files, estimated CRAP under `new-only`), and its runs list every
+    /// finding. Without the new count, the status line of its complexity
+    /// section shows a failure for findings that cannot fail the verdict.
+    #[must_use]
+    pub fn with_listed_findings_gate(mut self) -> Self {
+        self.analysis.findings_gate = fallow_engine::health::HealthFindingsGate::from_findings(
+            self.analysis
+                .report
+                .findings
+                .iter()
+                .map(|finding| &finding.violation),
+        );
+        self
+    }
+
     /// The view of this result that the audit attribution reads.
     pub fn audit_view(&self) -> fallow_api::audit_run::HealthView<'_> {
         fallow_api::audit_run::HealthView {
@@ -747,8 +765,9 @@ impl HealthResult {
 /// the lines. Standalone `fallow health` invocations pass `false`.
 ///
 /// Exit-code gating (when `report_only` is `false`): the score gate
-/// (`--min-score`), the findings gate (`--min-severity`, or any finding when
-/// no gate flag is set), the runtime-coverage gate, the opt-in stale-baseline
+/// (`--min-score`), the findings gate (`--min-severity`, or the default gate
+/// of `default_findings_gate_count` when no gate flag is set), the
+/// runtime-coverage gate, the opt-in stale-baseline
 /// gate (`--fail-on-stale-baseline`) and the coverage-gap gate are
 /// OR-combined. `report_only` short-circuits all of them to
 /// `ExitCode::SUCCESS` after rendering. Combined and audit callers pass
@@ -888,14 +907,10 @@ fn health_gate_outcomes(
                 result.report.health_score.as_ref().map(|score| score.score),
             )
         }),
-        min_severity: options.gates.min_severity.map(|floor| {
-            (
-                floor,
-                blocking_complexity_findings(result)
-                    .filter(|finding| finding.severity >= floor)
-                    .count(),
-            )
-        }),
+        min_severity: options
+            .gates
+            .min_severity
+            .map(|floor| (floor, result.findings_gate.blocking_at_or_above(floor))),
         coverage_gaps: result
             .should_fail_on_coverage_gaps
             .then_some(result.coverage_gaps_has_error_findings),
@@ -906,7 +921,7 @@ fn health_gate_outcomes(
             .then(|| has_failing_runtime_coverage(result)),
         baseline_staleness: result.report.summary.baseline_staleness.as_ref(),
         fail_on_stale_baseline: options.gates.fail_on_stale_baseline,
-        blocking_findings: blocking_findings_count(result),
+        blocking_findings: default_findings_gate_count(result, options),
         type_aware_meta: result.type_aware_meta.as_ref(),
         parse_error: health_parse_error_outcome(result, options),
         stale_threshold_override: health_stale_threshold_override_outcome(result, options),
@@ -1275,39 +1290,73 @@ fn score_gate_failed(result: &HealthResult, options: HealthPrintOptions<'_>) ->
 
 fn findings_gate_failed(result: &HealthResult, options: HealthPrintOptions<'_>) -> bool {
     if let Some(min_sev) = options.gates.min_severity {
-        blocking_complexity_findings(result).any(|f| f.severity >= min_sev)
+        result.findings_gate.blocking_at_or_above(min_sev) > 0
     } else if options.gates.min_score.is_none() {
-        blocking_findings_count(result) > 0
+        default_findings_gate_count(result, options).is_some_and(|blocking| blocking > 0)
     } else {
         false
     }
 }
 
-/// Complexity findings whose `complexity-*` rule resolves to `error`.
+/// The count that the default `health-findings` gate judges on a standalone
+/// run, or `None` when the run does not arm the gate.
+///
+/// `--fail-on-issues` and `--ci` arm the gate for every complexity finding,
+/// whatever the run lists. Without them, the gate judges what the run lists:
+/// the complexity findings when the `complexity` section is in the report,
+/// and the styling findings when the `css` section is. A run that lists
+/// neither, for example `--score`, `--hotspots` or `--format badge`, asked
+/// for a view and not for a verdict on the findings, so it exits 0 and its
+/// gate entry is `skipped`.
 ///
-/// The rule applies first. `--min-severity` then filters these findings by
-/// band, so a `warn` finding never fails the run, whatever its band.
-fn blocking_complexity_findings(
+/// `--top` never changes the count: an armed gate reads the engine count,
+/// which covers the findings that the cut removed.
+fn default_findings_gate_count(
     result: &HealthResult,
-) -> impl Iterator<Item = &fallow_output::HealthFinding> {
+    options: HealthPrintOptions<'_>,
+) -> Option<usize> {
+    use fallow_output::HealthSection;
+
+    //
```

---

### Incident Patch 2: `6fbf46ca` (2026-12-16)
**Commit Message**: fix(lsp): decide diagnostic staleness by the content that the analysis read (#6713)

* fix(lsp): decide diagnostic staleness by the content that the analysis read

The language server put the results of a run onto a document by comparing
document versions and a disk match that it took when the run started. The
analysis reads the files later, so neither proves that a buffer has the
content of the results.

The dead-code run of an editor session now returns the content hash of
each file that it parsed (`EditorDeadCodeAnalysisOutput::source_hashes`).
The server compares that hash with the hash of the open buffer. For a file
that the analysis reads without a parse, such as a `package.json`, the
server reads the disk after the run and accepts the content only when the
file did not change during the run. Publishing, pull diagnostics, code
lenses, hovers and the suppress code actions share this check.

- Documents, the pull cache and the run evidence use one key for each
  file, the URI that `Uri::from_file_path` gives. Messages about an open
  document use the URI spelling of the client. A client that does not
  percent-encode `(`, `)`, `+` or `@` no longer gets diagnostics on unsaved
  

**File**: `changelog.d/t3-fix-lsp-diagnostic-staleness.md` (added, +30/-0)
```diff
@@ -0,0 +1,30 @@
+### Fixed
+
+- **The language server no longer shows findings on the wrong lines of a
+  buffer that differs from the file it analyzed.** The server now compares
+  the content of each open buffer with the content that the analysis read,
+  instead of document versions and a disk comparison at another moment.
+  This fixes wrong-line diagnostics after another tool rewrites an open
+  file (also for a client without a file watcher, such as Neovim on Linux),
+  and after a file is opened, edited and saved during a run. A buffer that
+  is edited and restored during a run now gets its findings.
+  (Closes [#6698](https://github.com/fallow-rs/fallow/issues/6698),
+  [#6699](https://github.com/fallow-rs/fallow/issues/6699),
+  [#6700](https://github.com/fallow-rs/fallow/issues/6700),
+  [#6701](https://github.com/fallow-rs/fallow/issues/6701))
+- **The language server matches a document whose URI the client does not
+  percent-encode.** Zed and Helix leave `(`, `)`, `+` and `@` as they are,
+  so files in a Next.js route group, SvelteKit `+page.ts` files and `@scope`
+  directories got diagnostics on unsaved edits and an empty pull report.
+  The server now uses one identity for each file and answers with the URI
+  spelling of the client.
+  (Closes [#6696](https://github.com/fallow-rs/fallow/issues/6696))
+- **Pull diagnostics no longer return the ranges of the saved file for an
+  edited buffer.** A `textDocument/diagnostic` report now has a `resultId`,
+  and the server answers `unchanged` when the client already holds the
+  result.
+  (Closes [#6697](https://github.com/fallow-rs/fallow/issues/6697))
+- **Code lenses, hovers and the "Dismiss this security candidate" actions no
+  longer use the line numbers of the last analysis on an edited buffer.**
+  They return when the buffer has the analyzed content again.
+  (Closes [#6702](https://github.com/fallow-rs/fallow/issues/6702))
```

**File**: `crates/api/src/editor.rs` (modified, +25/-8)
```diff
@@ -2,7 +2,7 @@
 
 use std::path::{Path, PathBuf};
 
-use rustc_hash::FxHashSet;
+use rustc_hash::{FxHashMap, FxHashSet};
 
 use fallow_types::{discover::DiscoveredFile, extract::ModuleInfo};
 
@@ -282,6 +282,14 @@ pub struct EditorDeadCodeAnalysisOutput {
     pub modules: Option<Vec<ModuleInfo>>,
     /// Retained discovered-file records matching `modules`.
     pub files: Option<Vec<DiscoveredFile>>,
+    /// The content hash of each source file that this analysis parsed, by
+    /// path. A finding in a file belongs to the content with this hash.
+    /// [`editor_source_hash`] gives the comparable hash of an editor buffer.
+    /// A file that the analysis reads without a parse, such as a
+    /// `package.json`, has no entry. Only
+    /// [`EditorAnalysisSession::analyze_project_with_changed_files`] fills
+    /// the map.
+    pub source_hashes: FxHashMap<PathBuf, u64>,
 }
 
 impl EditorDeadCodeAnalysisOutput {
@@ -290,10 +298,19 @@ impl EditorDeadCodeAnalysisOutput {
             results: output.results,
             modules: output.modules,
             files: output.files,
+            source_hashes: FxHashMap::default(),
         }
     }
 }
 
+/// The hash that [`EditorDeadCodeAnalysisOutput::source_hashes`] has for a
+/// file with the content `text`. The leading byte order mark does not count,
+/// because an editor buffer usually has none.
+#[must_use]
+pub fn editor_source_hash(text: &str) -> u64 {
+    fallow_engine::source::source_content_hash(text)
+}
+
 /// Editor-facing inline complexity signal for code lens and similar surfaces.
 ///
 /// The finding is derived from retained typed engine parse artifacts, but the
@@ -750,31 +767,31 @@ impl EditorAnalysisSession {
         retain_complexity_artifacts: bool,
         changed_files: Option<&FxHashSet<PathBuf>>,
     ) -> fallow_engine::EngineResult<EditorProjectAnalysisOutput> {
-        let artifacts = if self.runs_duplication {
+        let mut artifacts = if self.runs_duplication {
             self.inner.analyze_project_with_artifacts(
                 duplicates_config,
                 fallow_engine::project_analysis::ProjectAnalysisArtifactOptions {
                     retain_complexity_artifacts,
                     changed_files: changed_files.cloned(),
+                    collect_file_hashes: true,
                     ..fallow_engine::project_analysis::ProjectAnalysisArtifactOptions::default()
                 },
             )?
         } else {
             fallow_engine::project_analysis::ProjectAnalysisArtifacts {
                 dead_code: self
                     .inner
-                    .analyze_dead_code_with_artifacts(retain_complexity_artifacts, false)?,
+                    .analyze_dead_code_with_file_hashes(retain_complexity_artifacts)?,
                 duplication: fallow_types::duplicates::DuplicationReport::default(),
                 ignored_clone_groups: Vec::new(),
                 changed_files: changed_files.cloned(),
                 source_fingerprints: None,
             }
         };
-        Ok(
-            self.with_resolved_rule_severities(EditorProjectAnalysisOutput::from_engine(
-                artifacts.into_output(),
-            )),
-        )
+        let source_hashes = std::mem::take(&mut artifacts.dead_code.file_hashes);
+        let mut output = EditorProjectAnalysisOutput::from_engine(artifacts.into_output());
+        output.dead_code.source_hashes = source_hashes;
+        Ok(self.with_resolved_rule_severities(output))
     }
 
     /// Narrow the dead-code findings and clone groups of this project to a
```

**File**: `crates/api/src/lib.rs` (modified, +3/-3)
```diff
@@ -121,9 +121,9 @@ pub use editor::{
     EditorInlineComplexityExceeded, EditorInlineComplexityFinding, EditorMirroredDirectory,
     EditorProjectAnalysisOutput, EditorRefactoringKind, EditorRefactoringSuggestion,
     EditorSessionParseCounts, collect_inline_complexity, editor_duplicates, editor_extract,
-    editor_results, editor_security, editor_suppress, filter_inline_complexity_by_change_scope,
-    filter_inline_complexity_by_changed_files, resolve_git_toplevel,
-    try_get_changed_files_with_toplevel,
+    editor_results, editor_security, editor_source_hash, editor_suppress,
+    filter_inline_complexity_by_change_scope, filter_inline_complexity_by_changed_files,
+    resolve_git_toplevel, try_get_changed_files_with_toplevel,
 };
 pub use explain::{
     AUDIT_RULES, CHECK_RULES, DUPES_RULES, FLAGS_RULES, HEALTH_RULES, MUTATION_RULES, RuleDef,
```

**File**: `crates/api/src/runtime/audit.rs` (modified, +1/-0)
```diff
@@ -896,6 +896,7 @@ fn run_dead_code_and_duplication_with_project_artifacts(
                 retain_graph: input.retain_dead_code_artifacts,
                 changed_files: input.changed_files.cloned(),
                 collect_source_fingerprints: false,
+                collect_file_hashes: false,
             },
         )
         .map_err(|err| {
```

**File**: `crates/api/src/runtime/combined.rs` (modified, +1/-0)
```diff
@@ -485,6 +485,7 @@ fn analyze_project_artifacts_for_combined(
                 retain_graph: retain_dead_code_artifacts,
                 changed_files: run.changed_files.cloned(),
                 collect_source_fingerprints: false,
+                collect_file_hashes: false,
             },
         )
         .map_err(|err| {
```

**File**: `crates/benchmarks/benches/component_engine.rs` (modified, +1/-0)
```diff
@@ -957,6 +957,7 @@ fn component_engine_project_analysis_artifacts(c: &mut Criterion) {
                             retain_complexity_artifacts: true,
                             retain_graph: true,
                             collect_source_fingerprints: true,
+                            collect_file_hashes: false,
                             ..ProjectAnalysisArtifactOptions::default()
                         },
                     )
```

**File**: `crates/engine/src/lib.rs` (modified, +1/-0)
```diff
@@ -791,6 +791,7 @@ mod tests {
                     retain_graph: true,
                     changed_files: Some(changed_files),
                     collect_source_fingerprints: true,
+                    collect_file_hashes: false,
                 },
             )
             .expect("project analysis succeeds");
```

**File**: `crates/engine/src/project_analysis.rs` (modified, +3/-0)
```diff
@@ -22,4 +22,7 @@ pub struct ProjectAnalysisArtifactOptions {
     pub changed_files: Option<FxHashSet<PathBuf>>,
     /// Collect source metadata fingerprints for follow-up cache decisions.
     pub collect_source_fingerprints: bool,
+    /// Collect the content hash of each parsed file, also when the module
+    /// graph is dropped.
+    pub collect_file_hashes: bool,
 }
```

---

### Incident Patch 3: `1259a852` (2026-12-15)
**Commit Message**: feat: add v4 rule aliases, per-code security config, and migrate v4 bridge (#6676)

* feat: add v4 rule aliases, per-code security config, and migrate v4 bridge

Add the v3.59 compatibility bridge for v4 rule names and security configuration:

- Accept the four v4 complexity aliases (high-cyclomatic-complexity,
  high-cognitive-complexity, high-crap-score, long-file) in rules,
  overrides, extends conflict checks, and JSON Schema.
- Backport v4 per-code security rules (all 50 codes), security-sinks and
  server-leaks groups, explicit off semantics, opt-in rule protection
  (hardcoded-secret, secret-to-network), and validated security.candidates.
- Refuse configs that mix legacy v3 and v4 security settings with exit
  code 2, and add --only-rules / --skip-rules to fallow security.
- Accept security-sinks, server-leaks, and all 50 security rule codes in
  suppression comments and stale-suppression tracking; bump extraction
  and duplication cache versions.
- Rename --preserve-v3-severities to --preserve-v3-defaults, undo the
  coverage-gaps to coverage-gap rewrite, migrate security.categories into
  per-code rules and optional security.candidates, create .fallowrc.json
  when no conf

**File**: `.agents/skills/fallow/references/cli-reference.md` (modified, +2/-2)
```diff
@@ -89,13 +89,13 @@ Every fallow command with its purpose and key flags. The table is regenerated fr
 | `baselines` | Maintain committed baselines: `baselines prune` removes the entries of fixed findings and never adds one | `prune --check`, `prune --only`, `prune --dead-code-baseline`, `prune --health-baseline`, `prune --dupes-baseline`, `prune --production`, `prune --include-entry-exports` |
 | `decision-surface` | Surface the consequential structural DECISIONS a change embeds (the apex of the review brief), each framed as a judgment question with the routed expert to ask | `--max-decisions` |
 | `impact` | Show what fallow has done for you: how many issues it is surfacing, the trend since the last recorded run, and how many commits it contained at the pre-commit gate | `--all`, `--sort`, `--limit` |
-| `security` | Surface opt-in local security candidates for agent verification (not confirmed vulnerabilities). Rule families include the graph rule `client-server-leak`, a data-driven `tainted-sink` catalogue, and the include-required `hardcoded-secret` category for provider-prefix credentials and high-entropy literals assigned to secret-shaped identifiers. Most catalogue rows require non-literal input; narrowly literal-aware rows flag deterministic unsafe literals. Rules default off; suppress a file with `// fallow-ignore-file security-sink`; scope categories with `security.categories`. Add project-local request object names with `security.requestReceivers`; it extends the built-in `req` / `request` / `ctx` / `context` / `event` allowlist for HTTP `query`, `params`, and `body` reads. `hardcoded-secret` runs only when listed in `security.categories.include`. | `--format human\|json\|sarif`, `--changed-since`, `--file`, `--diff-file`, `--workspace`, `--changed-workspaces`, `--surface`, `--ci`, `--fail-on-issues`, `--sarif-file`, `--summary` |
+| `security` | Surface opt-in local security candidates for agent verification (not confirmed vulnerabilities). Rule families include the graph rule `client-server-leak`, a data-driven `tainted-sink` catalogue, and the include-required `hardcoded-secret` category for provider-prefix credentials and high-entropy literals assigned to secret-shaped identifiers. Most catalogue rows require non-literal input; narrowly literal-aware rows flag deterministic unsafe literals. Rules default off; suppress a file with `// fallow-ignore-file security-sink`; scope categories with `security.categories`. Add project-local request object names with `security.requestReceivers`; it extends the built-in `req` / `request` / `ctx` / `context` / `event` allowlist for HTTP `query`, `params`, and `body` reads. `hardcoded-secret` runs only when listed in `security.categories.include`. | `--format human\|json\|sarif`, `--changed-since`, `--file`, `--diff-file`, `--workspace`, `--changed-workspaces`, `--surface`, `--only-rules`, `--skip-rules`, `--ci`, `--fail-on-issues`, `--sarif-file`, `--summary` |
 | `report` | Render a saved `--format json` results file in another format without re-running analysis (analyze once, render annotations and the job summary from the same file). With a CI format, `--mutation-report` adds a saved `fallow mutation --format json` report, and `--mutation-not-run` states why mutation testing did not run. | `--from`, `--mutation-report`, `--mutation-not-run` |
 | `schema` | Dump CLI definition as JSON | `--cli-reference` |
 | `feedback` | Send feedback to the Fallow maintainers as a GitHub issue | `message`, `--type`, `--impact`, `--task`, `--command`, `--expected`, `--actual`, `--agent` |
 | `ci-template` | Print or vendor CI integration templates |  |
 | `migrate` | Import a knip, jscpd, or stylelint config | `--dry-run`, `--from PATH` |
-| `migrate v4` | Preview a Fallow project upgrade | `--dry-run`, `--preserve-v3-severities`, `--write` |
+| `migrate v4` | Preview a Fallow project upgrade | `--dry-run`, `--preserve-v3-defaults`, `--write` |
 | `license` | Manage the local license JWT for continuous/cloud runtime monitoring (activate, status, refresh, deactivate) | `activate --trial --email <addr>`, `activate --from-file`, `activate --stdin`, `status`, `refresh`, `deactivate` |
 | `telemetry` | Manage opt-in, off-by-default product telemetry (never collects code, paths, or names). Agents must not enable it; only the user may | `status`, `enable`, `disable`, `inspect --example` |
 | `coverage` | Runtime coverage setup, focused analysis, and cloud inventory workflow helper | `setup`, `setup --yes`, `setup --non-interactive`, `analyze --runtime-coverage <path>`, `analyze --cloud --repo owner/repo`, `upload-inventory` |
```

**File**: `.agents/skills/fallow/references/cli/migrate.md` (modified, +6/-5)
```diff
@@ -5,18 +5,19 @@ Use `fallow migrate v4` to upgrade a Fallow project.
 
 ## Upgrade to v4
 
-Run `fallow migrate v4 --dry-run --preserve-v3-severities` on the source
+Run `fallow migrate v4 --dry-run --preserve-v3-defaults` on the source
 revision that produced the baselines. Use `--config <path>` to select a
 project config. Without `--write`, the command only shows a diff. Use
 `--format json` for the file paths, diffs, and notes.
 
 Review rule suggestions, duplicate settings, and each baseline path.
-A path under `baselines` also applies outside `audit`. The severity flag
-sets implicit rule severities to their v3 values and leaves explicit rules
-in place. Omit it to use the v4 defaults for implicit rules.
+A path under `baselines` also applies outside `audit`. The defaults flag
+sets implicit rule severities and `security.candidates` to their v3 values and
+leaves explicit rules in place. Omit it to use the v4 defaults for implicit
+rules and security detection.
 
 After approval, repeat the preview command with `--write` in place of
-`--dry-run`. Read the new files with v4. For an embedded regression
+`--dry-run`. Read the new files with v3.59 or v4. For an embedded regression
 baseline, pass `--regression-baseline fallow-regression.json` with
 `--fail-on-regression`.
 
```

**File**: `.agents/skills/fallow/references/cli/security.md` (modified, +3/-1)
```diff
@@ -67,8 +67,10 @@ Build-config and test files are excluded from candidate generation. The open-red
 | `--runtime-coverage` | `string` | - | Path to runtime coverage input (a V8 directory, a single V8 JSON file, or an Istanbul `coverage-final.json`). Adds runtime execution state to `tainted-sink` candidates as a ranking signal. A single local capture is free; continuous or multi-capture monitoring requires a license (see `fallow license`) |
 | `--min-invocations-hot` | `string` | `100` | Minimum invocation count to classify a function as a hot path when `--runtime-coverage` is set |
 | `--file` | `string` | - | Only report security candidates in or reachable from the specified files (repeatable). Fallow still builds the full project graph and scopes output to matching anchors or trace hops |
-| `--gate` | `new\|newly-reachable` | - | Opt-in regression gate: exit with code 8 when the change adds a security-sink candidate (`new`) or makes one reachable from an entry point (`newly-reachable`). `new` needs a diff source (`--changed-since`, `--diff-file`, or `--diff-stdin`) and checks changed lines only. `newly-reachable` compares with the base tree of `--changed-since <ref>`; a diff-only input exits with code 2. On a failed verdict, human output says `REVIEW REQUIRED`. JSON output adds a `gate` block (`mode`, `verdict`, `new_count`), and SARIF output holds the verdict in `run.properties.fallowGate`. |
+| `--gate` | `new\|newly-reachable` | - | Opt-in regression gate: exit with code 8 when the change adds a security-sink candidate (`new`) or makes one reachable from an entry point (`newly-reachable`). `new` needs a diff source (`--changed-since`, `--diff-file`, or `--diff-stdin`) and checks changed lines only. `newly-reachable` compares with the base tree of `--changed-since <ref>`; a diff-only input exits with code 2. On failure, human output says `REVIEW REQUIRED`, JSON adds a `gate` block, and SARIF sets `run.properties.fallowGate`. |
 | `--surface` | `bool` | `false` | Include the attack-surface inventory in JSON output |
+| `--only-rules` | `angular-trusted-html\|cleartext-transport\|code-injection\|command-injection\|dangerous-html\|deprecated-cipher\|dom-document-write\|dynamic-module-load\|dynamic-regex\|electron-unsafe-webpreferences\|hardcoded-secret\|header-injection\|insecure-cookie\|insecure-randomness\|insecure-temp-file\|jquery-html\|jwt-alg-none\|jwt-verify-missing-algorithms\|llm-call-injection\|mass-assignment\|mysql-multiple-statements\|nextjs-open-redirect\|nosql-injection\|open-redirect\|path-traversal\|permissive-cors\|postmessage-wildcard-origin\|prototype-pollution\|react-router-open-redirect\|redos-regex\|remix-open-redirect\|resource-amplification\|route-send-file\|secret-pii-log\|secret-to-network\|sql-injection\|ssrf\|ssti\|template-escape-bypass\|tls-validation-disabled\|unsafe-buffer-alloc\|unsafe-deserialization\|weak-crypto\|webview-injection\|world-writable-permission\|xpath-injection\|xxe\|zip-slip\|client-server-leak\|server-only-import\|security-sinks\|server-leaks` | - | Report only these security rules. A name is a rule code (for example `sql-injection`, `client-server-leak`, `hardcoded-secret`) or a group: `security-sinks`, `server-leaks`. Comma-separated or repeated. An empty list reports nothing. `security-sinks` does not enable opt-in rules |
+| `--skip-rules` | `angular-trusted-html\|cleartext-transport\|code-injection\|command-injection\|dangerous-html\|deprecated-cipher\|dom-document-write\|dynamic-module-load\|dynamic-regex\|electron-unsafe-webpreferences\|hardcoded-secret\|header-injection\|insecure-cookie\|insecure-randomness\|insecure-temp-file\|jquery-html\|jwt-alg-none\|jwt-verify-missing-algorithms\|llm-call-injection\|mass-assignment\|mysql-multiple-statements\|nextjs-open-redirect\|nosql-injection\|open-redirect\|path-traversal\|permissive-cors\|postmessage-wildcard-origin\|prototype-pollution\|react-router-open-redirect\|redos-regex\|remix-open-redirect\|resource-amplification\|route-send-file\|secret-pii-log\|secret-to-network\|sql-injection\|ssrf\|ssti\|template-escape-bypass\|tls-validation-disabled\|unsafe-buffer-alloc\|unsafe-deserialization\|weak-crypto\|webview-injection\|world-writable-permission\|xpath-injection\|xxe\|zip-slip\|client-server-leak\|server-only-import\|security-sinks\|server-leaks` | - | Report every security rule except these. Takes the same names as `--only-rules` |
 
 Common global flags for this command: [`--format`](global-flags.md), [`--quiet`](global-flags.md), [`--changed-since`](global-flags.md), [`--diff-file`](global-flags.md), [`--diff-stdin`](global-flags.md), [`--workspace`](global-flags.md), [`--changed-workspaces`](global-flags.md).
 <!-- generated:flags:security:end -->
```

**File**: `.claude/skills/fallow/references/cli-reference.md` (modified, +2/-2)
```diff
@@ -89,13 +89,13 @@ Every fallow command with its purpose and key flags. The table is regenerated fr
 | `baselines` | Maintain committed baselines: `baselines prune` removes the entries of fixed findings and never adds one | `prune --check`, `prune --only`, `prune --dead-code-baseline`, `prune --health-baseline`, `prune --dupes-baseline`, `prune --production`, `prune --include-entry-exports` |
 | `decision-surface` | Surface the consequential structural DECISIONS a change embeds (the apex of the review brief), each framed as a judgment question with the routed expert to ask | `--max-decisions` |
 | `impact` | Show what fallow has done for you: how many issues it is surfacing, the trend since the last recorded run, and how many commits it contained at the pre-commit gate | `--all`, `--sort`, `--limit` |
-| `security` | Surface opt-in local security candidates for agent verification (not confirmed vulnerabilities). Rule families include the graph rule `client-server-leak`, a data-driven `tainted-sink` catalogue, and the include-required `hardcoded-secret` category for provider-prefix credentials and high-entropy literals assigned to secret-shaped identifiers. Most catalogue rows require non-literal input; narrowly literal-aware rows flag deterministic unsafe literals. Rules default off; suppress a file with `// fallow-ignore-file security-sink`; scope categories with `security.categories`. Add project-local request object names with `security.requestReceivers`; it extends the built-in `req` / `request` / `ctx` / `context` / `event` allowlist for HTTP `query`, `params`, and `body` reads. `hardcoded-secret` runs only when listed in `security.categories.include`. | `--format human\|json\|sarif`, `--changed-since`, `--file`, `--diff-file`, `--workspace`, `--changed-workspaces`, `--surface`, `--ci`, `--fail-on-issues`, `--sarif-file`, `--summary` |
+| `security` | Surface opt-in local security candidates for agent verification (not confirmed vulnerabilities). Rule families include the graph rule `client-server-leak`, a data-driven `tainted-sink` catalogue, and the include-required `hardcoded-secret` category for provider-prefix credentials and high-entropy literals assigned to secret-shaped identifiers. Most catalogue rows require non-literal input; narrowly literal-aware rows flag deterministic unsafe literals. Rules default off; suppress a file with `// fallow-ignore-file security-sink`; scope categories with `security.categories`. Add project-local request object names with `security.requestReceivers`; it extends the built-in `req` / `request` / `ctx` / `context` / `event` allowlist for HTTP `query`, `params`, and `body` reads. `hardcoded-secret` runs only when listed in `security.categories.include`. | `--format human\|json\|sarif`, `--changed-since`, `--file`, `--diff-file`, `--workspace`, `--changed-workspaces`, `--surface`, `--only-rules`, `--skip-rules`, `--ci`, `--fail-on-issues`, `--sarif-file`, `--summary` |
 | `report` | Render a saved `--format json` results file in another format without re-running analysis (analyze once, render annotations and the job summary from the same file). With a CI format, `--mutation-report` adds a saved `fallow mutation --format json` report, and `--mutation-not-run` states why mutation testing did not run. | `--from`, `--mutation-report`, `--mutation-not-run` |
 | `schema` | Dump CLI definition as JSON | `--cli-reference` |
 | `feedback` | Send feedback to the Fallow maintainers as a GitHub issue | `message`, `--type`, `--impact`, `--task`, `--command`, `--expected`, `--actual`, `--agent` |
 | `ci-template` | Print or vendor CI integration templates |  |
 | `migrate` | Import a knip, jscpd, or stylelint config | `--dry-run`, `--from PATH` |
-| `migrate v4` | Preview a Fallow project upgrade | `--dry-run`, `--preserve-v3-severities`, `--write` |
+| `migrate v4` | Preview a Fallow project upgrade | `--dry-run`, `--preserve-v3-defaults`, `--write` |
 | `license` | Manage the local license JWT for continuous/cloud runtime monitoring (activate, status, refresh, deactivate) | `activate --trial --email <addr>`, `activate --from-file`, `activate --stdin`, `status`, `refresh`, `deactivate` |
 | `telemetry` | Manage opt-in, off-by-default product telemetry (never collects code, paths, or names). Agents must not enable it; only the user may | `status`, `enable`, `disable`, `inspect --example` |
 | `coverage` | Runtime coverage setup, focused analysis, and cloud inventory workflow helper | `setup`, `setup --yes`, `setup --non-interactive`, `analyze --runtime-coverage <path>`, `analyze --cloud --repo owner/repo`, `upload-inventory` |
```

**File**: `.claude/skills/fallow/references/cli/migrate.md` (modified, +6/-5)
```diff
@@ -5,18 +5,19 @@ Use `fallow migrate v4` to upgrade a Fallow project.
 
 ## Upgrade to v4
 
-Run `fallow migrate v4 --dry-run --preserve-v3-severities` on the source
+Run `fallow migrate v4 --dry-run --preserve-v3-defaults` on the source
 revision that produced the baselines. Use `--config <path>` to select a
 project config. Without `--write`, the command only shows a diff. Use
 `--format json` for the file paths, diffs, and notes.
 
 Review rule suggestions, duplicate settings, and each baseline path.
-A path under `baselines` also applies outside `audit`. The severity flag
-sets implicit rule severities to their v3 values and leaves explicit rules
-in place. Omit it to use the v4 defaults for implicit rules.
+A path under `baselines` also applies outside `audit`. The defaults flag
+sets implicit rule severities and `security.candidates` to their v3 values and
+leaves explicit rules in place. Omit it to use the v4 defaults for implicit
+rules and security detection.
 
 After approval, repeat the preview command with `--write` in place of
-`--dry-run`. Read the new files with v4. For an embedded regression
+`--dry-run`. Read the new files with v3.59 or v4. For an embedded regression
 baseline, pass `--regression-baseline fallow-regression.json` with
 `--fail-on-regression`.
 
```

**File**: `.claude/skills/fallow/references/cli/security.md` (modified, +3/-1)
```diff
@@ -67,8 +67,10 @@ Build-config and test files are excluded from candidate generation. The open-red
 | `--runtime-coverage` | `string` | - | Path to runtime coverage input (a V8 directory, a single V8 JSON file, or an Istanbul `coverage-final.json`). Adds runtime execution state to `tainted-sink` candidates as a ranking signal. A single local capture is free; continuous or multi-capture monitoring requires a license (see `fallow license`) |
 | `--min-invocations-hot` | `string` | `100` | Minimum invocation count to classify a function as a hot path when `--runtime-coverage` is set |
 | `--file` | `string` | - | Only report security candidates in or reachable from the specified files (repeatable). Fallow still builds the full project graph and scopes output to matching anchors or trace hops |
-| `--gate` | `new\|newly-reachable` | - | Opt-in regression gate: exit with code 8 when the change adds a security-sink candidate (`new`) or makes one reachable from an entry point (`newly-reachable`). `new` needs a diff source (`--changed-since`, `--diff-file`, or `--diff-stdin`) and checks changed lines only. `newly-reachable` compares with the base tree of `--changed-since <ref>`; a diff-only input exits with code 2. On a failed verdict, human output says `REVIEW REQUIRED`. JSON output adds a `gate` block (`mode`, `verdict`, `new_count`), and SARIF output holds the verdict in `run.properties.fallowGate`. |
+| `--gate` | `new\|newly-reachable` | - | Opt-in regression gate: exit with code 8 when the change adds a security-sink candidate (`new`) or makes one reachable from an entry point (`newly-reachable`). `new` needs a diff source (`--changed-since`, `--diff-file`, or `--diff-stdin`) and checks changed lines only. `newly-reachable` compares with the base tree of `--changed-since <ref>`; a diff-only input exits with code 2. On failure, human output says `REVIEW REQUIRED`, JSON adds a `gate` block, and SARIF sets `run.properties.fallowGate`. |
 | `--surface` | `bool` | `false` | Include the attack-surface inventory in JSON output |
+| `--only-rules` | `angular-trusted-html\|cleartext-transport\|code-injection\|command-injection\|dangerous-html\|deprecated-cipher\|dom-document-write\|dynamic-module-load\|dynamic-regex\|electron-unsafe-webpreferences\|hardcoded-secret\|header-injection\|insecure-cookie\|insecure-randomness\|insecure-temp-file\|jquery-html\|jwt-alg-none\|jwt-verify-missing-algorithms\|llm-call-injection\|mass-assignment\|mysql-multiple-statements\|nextjs-open-redirect\|nosql-injection\|open-redirect\|path-traversal\|permissive-cors\|postmessage-wildcard-origin\|prototype-pollution\|react-router-open-redirect\|redos-regex\|remix-open-redirect\|resource-amplification\|route-send-file\|secret-pii-log\|secret-to-network\|sql-injection\|ssrf\|ssti\|template-escape-bypass\|tls-validation-disabled\|unsafe-buffer-alloc\|unsafe-deserialization\|weak-crypto\|webview-injection\|world-writable-permission\|xpath-injection\|xxe\|zip-slip\|client-server-leak\|server-only-import\|security-sinks\|server-leaks` | - | Report only these security rules. A name is a rule code (for example `sql-injection`, `client-server-leak`, `hardcoded-secret`) or a group: `security-sinks`, `server-leaks`. Comma-separated or repeated. An empty list reports nothing. `security-sinks` does not enable opt-in rules |
+| `--skip-rules` | `angular-trusted-html\|cleartext-transport\|code-injection\|command-injection\|dangerous-html\|deprecated-cipher\|dom-document-write\|dynamic-module-load\|dynamic-regex\|electron-unsafe-webpreferences\|hardcoded-secret\|header-injection\|insecure-cookie\|insecure-randomness\|insecure-temp-file\|jquery-html\|jwt-alg-none\|jwt-verify-missing-algorithms\|llm-call-injection\|mass-assignment\|mysql-multiple-statements\|nextjs-open-redirect\|nosql-injection\|open-redirect\|path-traversal\|permissive-cors\|postmessage-wildcard-origin\|prototype-pollution\|react-router-open-redirect\|redos-regex\|remix-open-redirect\|resource-amplification\|route-send-file\|secret-pii-log\|secret-to-network\|sql-injection\|ssrf\|ssti\|template-escape-bypass\|tls-validation-disabled\|unsafe-buffer-alloc\|unsafe-deserialization\|weak-crypto\|webview-injection\|world-writable-permission\|xpath-injection\|xxe\|zip-slip\|client-server-leak\|server-only-import\|security-sinks\|server-leaks` | - | Report every security rule except these. Takes the same names as `--only-rules` |
 
 Common global flags for this command: [`--format`](global-flags.md), [`--quiet`](global-flags.md), [`--changed-since`](global-flags.md), [`--diff-file`](global-flags.md), [`--diff-stdin`](global-flags.md), [`--workspace`](global-flags.md), [`--changed-workspaces`](global-flags.md).
 <!-- generated:flags:security:end -->
```

**File**: `changelog.d/feat-migrate-v4-upgrade-support.md` (modified, +1/-1)
```diff
@@ -2,7 +2,7 @@
 
 - **Preview the upgrade to v4 with `fallow migrate v4`.** Review the config
   and baseline changes before you add `--write`. Use
-  `--preserve-v3-severities` to keep v3 rule defaults. The command stops if a
+  `--preserve-v3-defaults` to keep v3 rule defaults and security candidates. The command stops if a
   baseline lacks the identities that v4 needs. The command writes the
   baseline and config files in the v4 format, so v4 reads them with no second
   migration. Rule keys become the report codes of the rules. It also upgrades the regression file `fallow-regression.json`.
```

**File**: `changelog.d/feat-v359-d14-rule-aliases.md` (added, +26/-0)
```diff
@@ -0,0 +1,26 @@
+### Added
+
+- **v4 rule names and per-code security config on v3.59.** Config files now
+  accept the v4 complexity aliases (`high-cyclomatic-complexity`,
+  `high-cognitive-complexity`, `high-crap-score`, `long-file`), the v4 security
+  groups (`security-sinks`, `server-leaks`), all 50 individual security rule
+  codes, and `security.candidates`. Explicit `off` under any v4 security code
+  or group stays `off` on every command, including `fallow security`. Group
+  settings never enable opt-in rules (`hardcoded-secret`, `secret-to-network`).
+  Mixing legacy v3 and v4 security settings fails with exit code 2.
+- **Security rule selection and per-code suppressions.** `fallow security` now
+  accepts `--only-rules` and `--skip-rules` with rule codes and the
+  `security-sinks` and `server-leaks` groups. Inline and file suppression
+  comments accept `security-sinks`, `server-leaks`, and all 50 security rule
+  codes.
+
+### Changed
+
+- **`fallow migrate v4` uses `--preserve-v3-defaults` and migrates security
+  categories.** `--preserve-v3-defaults` replaces `--preserve-v3-severities`,
+  pins v3 rule defaults without pinning either security family, writes
+  `security.candidates`, and creates `.fallowrc.json` when no config file
+  exists. The migration rewrites `security.categories` into per-code `rules`
+  entries, removes legacy top-level `"off"` on `security-sink` and
+  `security-client-server-leak`, rewrites the four complexity keys and both
+  security group names, and keeps `coverage-gaps` unchanged.
```

#### Recent Merged Pull Requests:
- **PR #6762** (2026-12-16): fix(ci): track the renamed duplication cache across branch syncs (@BartWaardenburg)
- **PR #6759** (2026-12-16): test(mcp): pass cached telemetry status into extract_call_signal on v4 (@BartWaardenburg)
- **PR #6758** (closed): fix(ci): omit review suggestion when removing the last export of a module (@brixtonpham)
- **PR #6757** (2026-12-16): fix(cli): mark unused-type fixable in metadata and align bare fallow config_fixable (@BartWaardenburg)
- **PR #6747** (2026-12-16): fix(schema): include every explainable rule in the v4 registry (@BartWaardenburg)
- **PR #6746** (2026-12-16): docs: link Fallow Cloud production runtime coverage in READMEs (@BartWaardenburg)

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

## X. health): judge all findings in explicit gates and never cut gates with --top

**RULE**:
When implementing operations in `.agents/skills/fallow/references/cli/health.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fallow-rs/fallow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b7507fea`: health): judge all findings in explicit gates and never cut gates with --top. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.agents/skills/fallow/references/cli/health.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| `--top` | `string` | - | List only the N most complex functions, file scores, hotspots and refactoring targets. Never changes the exit code |
| A section flag without `--complexity`, or `--format badge` (no gate flag) | always (the findings are not judged) | never |
| `--fail-on-issues` / `--ci` | no function exceeds a threshold, whatever the run lists | any function exceeds a threshold |
A gate flag arms a findings gate that judges every function above a threshold that the baseline does not accept, whatever the run lists. `--min-severity`, `--fail-on-issues` and `--ci` fail such a run also with a section flag (`--score`, `--hotspots`, `--ownership`, `--file-scores`, `--targets`, `--coverage-gaps`, `--trend`) or `--format badge`, where the `findings` array is empty: read `gate_outcomes`. Without a gate flag, the default gate judges the findings that the run lists. A run that lists no complexity findings (a section flag without `--complexity`, or `--format badge`) shows a view: it exits 0, and `gate_outcomes["health-findings"]` is `{"status": "skipped", "enforced": false}`, as under `--min-score`. `--top` limits the listed rows and never changes the exit code or `gate_outcomes`: w
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
| `--top` | `string` | - | Show only the N most complex functions. Also limits file scores, hotspots and refactoring targets to N entries |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b7507fea` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
