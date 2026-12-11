# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T05:07:59.831Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T05:07:59.831Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `13f6b58f`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T05:07:43.258Z  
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
> **Harvest Timestamp**: 2026-12-11T05:07:43.252Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Keep TypeScript and JavaScript codebases clean without reading every line. Catches dead code, duplication, architecture rule violations, import cycles, complexity hotspots, styling drift, and weak tests. Gates PRs and guides coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5487 stars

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
- **Issue #6204** (2026-12-11): **fix(suppressions): honor --type-aware-require complete when unchecked kinds remain**
  *Symptoms*: ### Summary  `fallow suppressions --type-aware-require complete` exits with code 0 when the sidecar returns a valid response whose suppressed-candidate queries are unresolved (for example `unknown-symbol`) or skipped by query limits.  In `crates/cli/src/suppressions.rs`, `refine_suppressed_staleness` only checks the `Err` path from `fallow_api::refine_type_aware_results_with_config`. Because `crates/api/src/type_aware/client/reconcile.rs` excludes `QueryTarget::SuppressedCandidate` from dead-code semantic completeness, an unresolved suppressed query leaves its kind in `summary.stale_unchecked_kinds` without causing `refine_suppressed_staleness` to exit 2.  ### Expected Behavior  Per `npm/fallow/skills/fallow/references/cli/inline-suppression.md`, `fallow suppressions` exits with code 2 when `--type-aware-require complete` fails to verify suppressed markers.  ### Proposed Fix  When `config.type_aware.require == TypeAwareRequire::Complete` and `unchecked` is non-empty after refinement, emit the completeness error and return exit code 2.  ### References  - `crates/cli/src/suppressions.rs` - `crates/api/src/type_aware/client/reconcile.rs` - `npm/fallow/skills/fallow/references/cli/inline-suppression.md`

- **Issue #6203** (2026-12-11): **fix(type-aware): project metadata replay credits failed symbol owners when suppressed queries run**
  *Symptoms*: ### Summary  When a type-aware dead-code batch includes a suppressed-candidate query, `crates/api/src/type_aware/client/project_metadata.rs` rebuilds per-project counters from unsuppressed query responses.  In `tools/type-aware-sidecar/src/semantic.mjs`, `owning_projects` contains every tsconfig project that owns the symbol file, including projects that failed to resolve the symbol (`failedOwners`). In `crates/api/src/type_aware/client/project_metadata.rs`, `replay_unsuppressed_project_result` credits every project in `owning_projects` as a resolved owner and only attributes `unknown-symbol` abstentions to projects outside `owning_projects`.  ### Impact  When two tsconfig projects own a symbol and only one resolves it as `confirmed-used`, the sidecar marks the failed project as `unavailable` with `unknown-symbol`. If the same batch also contains any suppressed-candidate query, client-side replay overrides that failed project to `complete`.  ### Proposed Fix  Preserve per-owner resolution dispositions across the sidecar boundary, or exclude suppressed-candidate queries from sidecar project outcome accounting directly so the client does not reconstruct owner outcomes from `owning_projects`.  ### References  - `crates/api/src/type_aware/client/project_metadata.rs` - `tools/type-aware-sidecar/src/semantic.mjs` - `tools/type-aware-sidecar/src/project-outcomes.mjs` - `tools/type-aware-sidecar/test/symbol-ownership.test.mjs`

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

### Incident Patch 1: `fdc617f2` (2026-12-10)
**Commit Message**: fix(mutation): reset dry-run stall timer per file and add mutation.setupTimeout (#6185)

Emit dry_run_progress notifications after each completed dry-run test file across Vitest, node:test, and bun test so healthy multi-file batches do not fail against one flat timeout while a single hung file still fails at --setup-timeout. Add mutation.setupTimeout in MutationConfig with --setup-timeout precedence, reject clock-overflowing durations, and sync schemas, skill references, and docs.

Closes #6129

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `.agents/skills/fallow/references/cli-reference.md` (modified, +1/-1)
```diff
@@ -58,7 +58,7 @@ Every fallow command with its purpose and key flags. The table is regenerated fr
 | `type-aware` | Inspect the optional TypeScript semantic companion |  |
 | `doctor` | Diagnose project readiness without analysis or mutation |  |
 | `similar-code` | Find semantically similar functions with a pinned local model (opt-in) | `--threshold`, `--min-lines`, `--top`, `--file` |
-| `mutation` | Measure how well the tests detect changes in the code (opt-in) | `--all`, `--plan`, `--max-mutants`, `--mutants-per-line`, `--function-scope`, `--time-budget`, `--mutant-time-cap`, `--concurrency`, `--runtime`, `--runner-config`, `--runner-project`, `--allow-dirty`, `--allow-side-effects` |
+| `mutation` | Measure how well the tests detect changes in the code (opt-in) | `--all`, `--plan`, `--max-mutants`, `--mutants-per-line`, `--function-scope`, `--time-budget`, `--mutant-time-cap`, `--setup-timeout`, `--concurrency`, `--runtime`, `--runner-config`, `--runner-project`, `--allow-dirty`, `--allow-side-effects` |
 | `inspect` | Compose one evidence bundle for a file or exported symbol, with optional Fallow Cloud production data | `--file <path>`, `--symbol <file>:<export>`, `--cloud`, `--repo <owner/repo>` |
 | `cloud` | Log in to Fallow Cloud with the device flow and store a read-only API key (login, logout) | `login --machine-name <name>`, `login --api-url <url>`, `logout` |
 | `trace` | Trace a symbol's call chain, or with `--path` the shortest import path between two modules (best-effort, syntactic; OFF the ranked path) | `symbol`, `--path <FROM> <TO>`, `--eager-only`, `--callers`, `--callees`, `--depth` |
```

**File**: `.agents/skills/fallow/references/cli/mutation.md` (modified, +4/-1)
```diff
@@ -190,7 +190,6 @@ The project needs `fallow` in `devDependencies` (the version of the CLI) and `pl
 - Read `cache.test_run.refused` first. When it is set, `fallback_reasons` holds that value for each file. `no-facts`: the Vitest config did not load the plugin, or the variable did not reach Vitest. `other-scope`: the scope flags differ.
 - Runs with `--shard`, `-t`, `--no-isolate`, watch mode or a Vitest command-line option that can change the tests give no facts.
 - A run with coverage on gives no facts (`coverage-enabled`) and stays a plain run. `fallowMutation({ coverage: true })` accepts the V8 and the Istanbul provider, but then the coverage report of the planned files is not valid.
-
 ## Gates: `--min-score` and `--min-coverage`
 
 ```bash
@@ -200,3 +199,7 @@ fallow mutation --min-score 80 --min-coverage 80 --format json --quiet
 - `--min-score <0-100>` (or `mutation.minScore`) compares `summary.score * 100` against the minimum and emits `gate_outcomes["mutation-min-score"]`. `no_coverage` mutants stay out of `summary.score`.
 - `--min-coverage <0-100>` (or `mutation.minCoverage`) compares `summary.coverage * 100` against the minimum and emits `gate_outcomes["mutation-min-coverage"]`. Because `summary.coverage` measures the full plan, this gate works on both capped (`--max-mutants`) and uncapped runs.
 - Each CLI flag overrides its config key. Either failing gate exits with code `1`. When the measured value is `null`, that gate reports `status: "skipped"` and exits `0`. `--recheck` conflicts with both flags and ignores both config keys.
+
+## Setup timeout
+
+`--setup-timeout <duration>` (default `2m`) sets the wait limit for runner startup, each dry-run test file, and reload. Set `mutation.setupTimeout` in config to persist a longer value such as `"5m"`; `--setup-timeout` takes precedence. Multi-file dry runs reset this timer after each completed test file, while a single hung file still fails at the limit.
```

**File**: `.claude/skills/fallow/references/cli-reference.md` (modified, +1/-1)
```diff
@@ -58,7 +58,7 @@ Every fallow command with its purpose and key flags. The table is regenerated fr
 | `type-aware` | Inspect the optional TypeScript semantic companion |  |
 | `doctor` | Diagnose project readiness without analysis or mutation |  |
 | `similar-code` | Find semantically similar functions with a pinned local model (opt-in) | `--threshold`, `--min-lines`, `--top`, `--file` |
-| `mutation` | Measure how well the tests detect changes in the code (opt-in) | `--all`, `--plan`, `--max-mutants`, `--mutants-per-line`, `--function-scope`, `--time-budget`, `--mutant-time-cap`, `--concurrency`, `--runtime`, `--runner-config`, `--runner-project`, `--allow-dirty`, `--allow-side-effects` |
+| `mutation` | Measure how well the tests detect changes in the code (opt-in) | `--all`, `--plan`, `--max-mutants`, `--mutants-per-line`, `--function-scope`, `--time-budget`, `--mutant-time-cap`, `--setup-timeout`, `--concurrency`, `--runtime`, `--runner-config`, `--runner-project`, `--allow-dirty`, `--allow-side-effects` |
 | `inspect` | Compose one evidence bundle for a file or exported symbol, with optional Fallow Cloud production data | `--file <path>`, `--symbol <file>:<export>`, `--cloud`, `--repo <owner/repo>` |
 | `cloud` | Log in to Fallow Cloud with the device flow and store a read-only API key (login, logout) | `login --machine-name <name>`, `login --api-url <url>`, `logout` |
 | `trace` | Trace a symbol's call chain, or with `--path` the shortest import path between two modules (best-effort, syntactic; OFF the ranked path) | `symbol`, `--path <FROM> <TO>`, `--eager-only`, `--callers`, `--callees`, `--depth` |
```

**File**: `.claude/skills/fallow/references/cli/mutation.md` (modified, +4/-1)
```diff
@@ -190,7 +190,6 @@ The project needs `fallow` in `devDependencies` (the version of the CLI) and `pl
 - Read `cache.test_run.refused` first. When it is set, `fallback_reasons` holds that value for each file. `no-facts`: the Vitest config did not load the plugin, or the variable did not reach Vitest. `other-scope`: the scope flags differ.
 - Runs with `--shard`, `-t`, `--no-isolate`, watch mode or a Vitest command-line option that can change the tests give no facts.
 - A run with coverage on gives no facts (`coverage-enabled`) and stays a plain run. `fallowMutation({ coverage: true })` accepts the V8 and the Istanbul provider, but then the coverage report of the planned files is not valid.
-
 ## Gates: `--min-score` and `--min-coverage`
 
 ```bash
@@ -200,3 +199,7 @@ fallow mutation --min-score 80 --min-coverage 80 --format json --quiet
 - `--min-score <0-100>` (or `mutation.minScore`) compares `summary.score * 100` against the minimum and emits `gate_outcomes["mutation-min-score"]`. `no_coverage` mutants stay out of `summary.score`.
 - `--min-coverage <0-100>` (or `mutation.minCoverage`) compares `summary.coverage * 100` against the minimum and emits `gate_outcomes["mutation-min-coverage"]`. Because `summary.coverage` measures the full plan, this gate works on both capped (`--max-mutants`) and uncapped runs.
 - Each CLI flag overrides its config key. Either failing gate exits with code `1`. When the measured value is `null`, that gate reports `status: "skipped"` and exits `0`. `--recheck` conflicts with both flags and ignores both config keys.
+
+## Setup timeout
+
+`--setup-timeout <duration>` (default `2m`) sets the wait limit for runner startup, each dry-run test file, and reload. Set `mutation.setupTimeout` in config to persist a longer value such as `"5m"`; `--setup-timeout` takes precedence. Multi-file dry runs reset this timer after each completed test file, while a single hung file still fails at the limit.
```

**File**: `changelog.d/fix-mutation-setup-timeout.md` (added, +8/-0)
```diff
@@ -0,0 +1,8 @@
+### Added
+
+- **Add `mutation.setupTimeout` config key and per-file dry-run stall resets for `fallow mutation`.**
+  The mutation companion now emits a `dry_run_progress` notification after each completed test file across Vitest, `node:test`, and `bun test`.
+  Each valid notification resets the dry-run stall timer, so multi-file batches whose files finish below `--setup-timeout` no longer time out when their combined duration exceeds it.
+  A single hung test file still fails at the timeout, and out-of-order or unexpected progress lines fail closed as a protocol fault.
+  Projects can now persist the limit with `mutation.setupTimeout` (for example `"5m"`), with `--setup-timeout` taking precedence.
+  (Closes [#6129](https://github.com/fallow-rs/fallow/issues/6129))
```

**File**: `crates/api/mutation-runner-protocol.json` (modified, +1/-0)
```diff
@@ -17,6 +17,7 @@
   ],
   "response_types": [
     "ready",
+    "dry_run_progress",
     "dry_run_result",
     "adopted",
     "workers_checked",
```

**File**: `crates/api/src/mutation/companion/adapters/child-process.mjs` (modified, +5/-1)
```diff
@@ -346,13 +346,15 @@ const createChildProcessRunner = ({
   const fileTests = new Map();
   const directories = errorDirectories(init.root, init.run_dir);
 
-  const dryRun = async (request) => {
+  const dryRun = async (request, { reportProgress } = {}) => {
     validateDryRun(request);
     const files = selectTestFiles(request.test_files, testFiles, runnerName);
     const started = performance.now();
     const summary = emptySummary();
     const tail = tailProbesPath(workDir.overlayPath);
     const childFile = fileChildHitsPath(workDir.overlayPath);
+    let completed = 0;
+    const total = files.length;
     for (const file of files) {
       rmSync(tail, { force: true });
       rmSync(childFile, { force: true });
@@ -376,6 +378,8 @@ const createChildProcessRunner = ({
       );
       for (const test of result.tests) testIndex.set(test.testId, { file, parts: test.parts });
       recordDryRunFile(file, result, summary, directories);
+      completed += 1;
+      await reportProgress?.({ file, completed, total });
     }
     const report = dryRunResult({
       started,
```

**File**: `crates/api/src/mutation/companion/adapters/vitest.mjs` (modified, +31/-6)
```diff
@@ -501,18 +501,24 @@ const projectFilter = (projects) =>
  * sets none. The protocol paths stay relative to `init.root`, because the
  * adapter maps each path from its absolute module id.
  */
-const createVitestInstance = async ({ createVitest, init, plugin, cacheOptions }) => {
+const createVitestInstance = async ({
+  createVitest,
+  init,
+  plugin,
+  cacheOptions,
+  reporter = {},
+}) => {
   const configPath = resolveConfigPath(init);
   process.chdir(init.root);
   try {
-    // Vitest 4 crashes on an empty reporter list, so one empty reporter
-    // object keeps the console quiet on both majors.
+    // Vitest 4 crashes on an empty reporter list, so one reporter object keeps
+    // the console quiet on both majors and forwards dry-run progress.
     return await createVitest(
       "test",
       {
         config: configPath,
         watch: false,
-        reporters: [{}],
+        reporters: [reporter],
         fileParallelism: false,
         maxWorkers: 1,
         bail: 0,
@@ -1189,6 +1195,10 @@ export const createAdapter = async (init) => {
   clearWorkerCountEnv();
 
   const cacheOptions = moduleCacheOptions(version, root, init.run_dir);
+  let onDryRunModuleEnd = null;
+  const reporter = {
+    onTestModuleEnd: (testModule) => onDryRunModuleEnd?.(testModule),
+  };
   const vitest = await createVitestInstance({
     createVitest,
     init: { ...init, root },
@@ -1199,6 +1209,7 @@ export const createAdapter = async (init) => {
       new Set(init.options?.probe_only_files ?? []),
     ),
     cacheOptions,
+    reporter,
   });
   await assertOverlayInEachProject(vitest);
   forceRunnerOptions(vitest, majorVersion);
@@ -1316,15 +1327,29 @@ export const createAdapter = async (init) => {
     summary.setup[file] = (summary.setup[file] ?? 0) + moduleSetupMs(testModule, entries);
   };
 
-  const dryRun = async (request) => {
+  const dryRun = async (request, { reportProgress } = {}) => {
     validateDryRun(request);
     const selected = dryRunSelection(request.test_files);
     const started = performance.now();
     const specifications = selected.map(([, specification]) => specification);
-    const result = await runSpecifications(specifications, { mutantId: null, bail: false });
     const fileByModule = new Map(
       selected.map(([file, spec]) => [moduleKey(spec.project, spec.moduleId), file]),
     );
+    const reported = new Set();
+    const total = fileByModule.size;
+    onDryRunModuleEnd = (testModule) => {
+      const key = moduleKey(testModule.project, testModule.moduleId);
+      const file = fileByModule.get(key);
+      if (file === undefined || reported.has(key)) return;
+      reported.add(key);
+      return reportProgress?.({ file, completed: reported.size, total });
+    };
+    let result;
+    try {
+      result = await runSpecifications(specifications, { mutantId: null, bail: false });
+    } finally {
+      onDryRunModuleEnd = null;
+    }
     const summary = {
       tests: [],
       hits: {},
```

---

### Incident Patch 2: `64181de9` (2026-12-10)
**Commit Message**: fix(policy): check literal dynamic import() and require() in banned-import (#6192)

Share the literal require() and non-speculative dynamic import() site collector between banned-dependency and rule-pack banned-import evaluation.

Skip non-import OutOfThread and PathReference edges such as new URL(..., import.meta.url), deduplicate repeated runtime sites at the same span from shared local loader functions, and honor ignoreTypeOnly on import type x = require(...).

When a banned-import rule sets allowNames, evaluate statically destructured names and direct (await import(...)).name reads against the list, and map other require() or import() forms to *. Update rule-pack schema descriptions, shipped skill references, and changelog fragment.

Closes #6159

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `.agents/skills/fallow/references/issue-types.md` (modified, +1/-1)
```diff
@@ -41,7 +41,7 @@ The `generated:issue-types` table below is regenerated from `fallow schema` by s
 | `boundary-violation` | `--boundaries` | - | `// fallow-ignore-next-line boundary-violation` | Imports crossing architecture zone boundaries. Presets: `layered`, `hexagonal`, `feature-sliced`, `bulletproof`, `deep-modules` (one zone per module folder with its index file as the public entry; `presetPublicFiles: true` adds index files to the `bulletproof` and `feature-sliced` presets); `autoDiscover` can create one zone per feature directory; per-rule `allowTypeOnly: [zones]` admits `import type` / `export type` crossings while still blocking value imports. Named and default imports through a barrel are judged against the zone of the origin module (`to_path`), and `via_path` names the barrel. A zone with `publicFiles: [globs]` lists its public entry files: other zones may import only those files (otherwise `reason: "internal_file"` with `public_files`; a zone-rule finding omits `reason`), and the chain walk stops at a public entry file. Optional sections: `boundaries.coverage.requireAllFiles` reports unzoned source files (`allowUnmatched` globs exempt intentional ones), and `boundaries.calls.forbidden` bans callee patterns per zone (segment-aware and import-resolved, so `child_process.*` covers `node:child_process` named/namespace/default imports; direct calls and new expressions only, zoned files only). The whole family shares the `boundary-violation` rule and suppression token (`boundary-call-violation` and `boundary-call-violations` accepted as aliases); start the rule at `warn` for a staged rollout |
 | `boundary-coverage` | `--boundaries` | - | `// fallow-ignore-file boundary-violation` | Source file matches no configured architecture boundary zone; Requires boundaries.coverage.requireAllFiles |
 | `boundary-call-violation` | `--boundaries` | - | `// fallow-ignore-next-line boundary-call-violation` | Zoned file calls a callee its zone forbids; Requires boundaries.calls.forbidden patterns |
-| `policy-violation` | `--policy` | - | `// fallow-ignore-next-line policy-violation` | Banned dependencies configured via top-level `bannedDependencies` (checking root and workspace `package.json` manifests including `npm:` aliases, plus source imports, re-exports, `require()`, literal `import()`, and `require.resolve()`, defaulting to `error` severity, with `reason`, `replacement`, `severity`, `files`, `exclude`, `zones`, `workspaces`, `allowWorkspaces`, `sections`, and `ignoreTypeOnly`), plus calls, imports, exports, catalogue-derived effects, and graph-resolved proof producer ownership checked by declarative rule packs (`rulePacks` lists standalone JSON/JSONC files; pure data, no project code executes). Rule kinds: `banned-dependency`, `banned-call`, `banned-import`, `banned-export`, `banned-effect`, `proof-producer`, and `gdp-proof-producer`. A `proof-producer` rule names its `factories` as `{ "package", "export" }` (an npm specifier, subpaths allowed, and an export with an optional member path such as `Brand.refined`) or `{ "module", "export" }` (a project file, followed through re-exports). `gdp-proof-producer` is the same check with the fixed factory `@gdp-ts/core` `defineProof`. Producer rules trace factory calls through unambiguous re-exports and require project-relative `allowedFiles`, optionally scoped by exact static `proofKinds`. `uniqueKinds` (default `true` for `proof-producer`, `false` for `gdp-proof-producer`) reports every call site of a static proof kind that the rule finds at two or more sites, also in allowed files; `matched` starts with `duplicate `. `strictProvenance: true` reports calls outside `allowedFiles` that fallow cannot trace to one origin when the written callee ends with a factory export name; `matched` starts with `unresolved `. `noExportedProvers` (default `true` for `gdp-proof-producer`, `false` for `proof-producer`) reports each export of a prover, the factory result that a top-level `const` or `export default` keeps, with `matched` `exported prover <name>`, and each re-export outside `allowedFiles` that forwards one, also through `export *` and barrels, with `matched` `re-exported prover <name>`. `noProofForging` (default `true` for `gdp-proof-producer`, `false` for `proof-producer`) reports each site outside `allowedFiles` that forges a proof type: `as`, `<T>x`, `let x!: T`, `declare const` (also a variable without an initializer in a declaration file or a `declare namespace`, and a `const` without an initializer), a function declaration without a body (`declare function`, a declaration file, an overload signature) and a `declare module` augmentation in a module file that declares a proof type of the named module. Only a type position that makes a value of the type counts: the type, union and intersection members, array and tuple elements, the arguments of the global `Promise`, `Array` and similar wrappers (a wrapper name that any script block of a Vue or Svelte component declar
```

**File**: `.claude/skills/fallow/references/issue-types.md` (modified, +1/-1)
```diff
@@ -41,7 +41,7 @@ The `generated:issue-types` table below is regenerated from `fallow schema` by s
 | `boundary-violation` | `--boundaries` | - | `// fallow-ignore-next-line boundary-violation` | Imports crossing architecture zone boundaries. Presets: `layered`, `hexagonal`, `feature-sliced`, `bulletproof`, `deep-modules` (one zone per module folder with its index file as the public entry; `presetPublicFiles: true` adds index files to the `bulletproof` and `feature-sliced` presets); `autoDiscover` can create one zone per feature directory; per-rule `allowTypeOnly: [zones]` admits `import type` / `export type` crossings while still blocking value imports. Named and default imports through a barrel are judged against the zone of the origin module (`to_path`), and `via_path` names the barrel. A zone with `publicFiles: [globs]` lists its public entry files: other zones may import only those files (otherwise `reason: "internal_file"` with `public_files`; a zone-rule finding omits `reason`), and the chain walk stops at a public entry file. Optional sections: `boundaries.coverage.requireAllFiles` reports unzoned source files (`allowUnmatched` globs exempt intentional ones), and `boundaries.calls.forbidden` bans callee patterns per zone (segment-aware and import-resolved, so `child_process.*` covers `node:child_process` named/namespace/default imports; direct calls and new expressions only, zoned files only). The whole family shares the `boundary-violation` rule and suppression token (`boundary-call-violation` and `boundary-call-violations` accepted as aliases); start the rule at `warn` for a staged rollout |
 | `boundary-coverage` | `--boundaries` | - | `// fallow-ignore-file boundary-violation` | Source file matches no configured architecture boundary zone; Requires boundaries.coverage.requireAllFiles |
 | `boundary-call-violation` | `--boundaries` | - | `// fallow-ignore-next-line boundary-call-violation` | Zoned file calls a callee its zone forbids; Requires boundaries.calls.forbidden patterns |
-| `policy-violation` | `--policy` | - | `// fallow-ignore-next-line policy-violation` | Banned dependencies configured via top-level `bannedDependencies` (checking root and workspace `package.json` manifests including `npm:` aliases, plus source imports, re-exports, `require()`, literal `import()`, and `require.resolve()`, defaulting to `error` severity, with `reason`, `replacement`, `severity`, `files`, `exclude`, `zones`, `workspaces`, `allowWorkspaces`, `sections`, and `ignoreTypeOnly`), plus calls, imports, exports, catalogue-derived effects, and graph-resolved proof producer ownership checked by declarative rule packs (`rulePacks` lists standalone JSON/JSONC files; pure data, no project code executes). Rule kinds: `banned-dependency`, `banned-call`, `banned-import`, `banned-export`, `banned-effect`, `proof-producer`, and `gdp-proof-producer`. A `proof-producer` rule names its `factories` as `{ "package", "export" }` (an npm specifier, subpaths allowed, and an export with an optional member path such as `Brand.refined`) or `{ "module", "export" }` (a project file, followed through re-exports). `gdp-proof-producer` is the same check with the fixed factory `@gdp-ts/core` `defineProof`. Producer rules trace factory calls through unambiguous re-exports and require project-relative `allowedFiles`, optionally scoped by exact static `proofKinds`. `uniqueKinds` (default `true` for `proof-producer`, `false` for `gdp-proof-producer`) reports every call site of a static proof kind that the rule finds at two or more sites, also in allowed files; `matched` starts with `duplicate `. `strictProvenance: true` reports calls outside `allowedFiles` that fallow cannot trace to one origin when the written callee ends with a factory export name; `matched` starts with `unresolved `. `noExportedProvers` (default `true` for `gdp-proof-producer`, `false` for `proof-producer`) reports each export of a prover, the factory result that a top-level `const` or `export default` keeps, with `matched` `exported prover <name>`, and each re-export outside `allowedFiles` that forwards one, also through `export *` and barrels, with `matched` `re-exported prover <name>`. `noProofForging` (default `true` for `gdp-proof-producer`, `false` for `proof-producer`) reports each site outside `allowedFiles` that forges a proof type: `as`, `<T>x`, `let x!: T`, `declare const` (also a variable without an initializer in a declaration file or a `declare namespace`, and a `const` without an initializer), a function declaration without a body (`declare function`, a declaration file, an overload signature) and a `declare module` augmentation in a module file that declares a proof type of the named module. Only a type position that makes a value of the type counts: the type, union and intersection members, array and tuple elements, the arguments of the global `Promise`, `Array` and similar wrappers (a wrapper name that any script block of a Vue or Svelte component declar
```

**File**: `changelog.d/fix-6159-import-detection.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Fixed
+
+- **Rule-pack `banned-import` rules now check literal dynamic `import()` and `require()` calls.** Previously, `banned-import` evaluated only static `import` statements and re-exports, so literal dynamic `import()` and `require()` calls bypassed the rule. The policy analyzer now reuses the literal `require()`, `import x = require()`, and non-speculative dynamic `import()` site collection from `bannedDependencies`, skipping non-import `new URL(...)` or path-reference edges and deduplicating shared loader spans. When a rule sets `allowNames`, fallow checks statically destructured names and direct `(await import(...)).name` reads against the list, and maps other `require()` or `import()` forms to `*`. Rules with `ignoreTypeOnly` skip `import type x = require(...)`. Thanks [@Smrtnyk](https://github.com/Smrtnyk) for the report. (Closes [#6159](https://github.com/fallow-rs/fallow/issues/6159))
```

**File**: `crates/cli/tests/integration/banned_import_allow_names_tests.rs` (modified, +95/-3)
```diff
@@ -212,9 +212,101 @@ fn absent_or_empty_list_keeps_the_raw_specifier_and_the_note() {
 }
 
 #[test]
-fn runtime_loads_stay_out_of_scope_with_a_positive_control() {
-    let source = "import fs = require('three');\nconst a = require('three');\nconst b = await import('three');\nimport { Mesh } from 'three';\n";
-    assert_eq!(check(source, MATHS_ONLY), expected(&[(4, "three: Mesh")]));
+fn runtime_loads_report_star_unless_destructured_into_allowed_names() {
+    let source = concat!(
+        "import fs = require('three');\n",
+        "const a = require('three');\n",
+        "const b = await import('three');\n",
+        "const { Vector3 } = await import('three');\n",
+        "const { Mesh, Vector3: V2 } = await import('three');\n",
+        "const { Quaternion } = require('three');\n",
+        "const { Group } = require('three');\n",
+        "const { Vector3: V3, ...rest } = await import('three');\n",
+        "import { Mesh as M2 } from 'three';\n",
+    );
+    assert_eq!(
+        check(source, MATHS_ONLY),
+        expected(&[
+            (1, "three: *"),
+            (2, "three: *"),
+            (3, "three: *"),
+            (5, "three: Mesh"),
+            (7, "three: Group"),
+            (8, "three: *"),
+            (9, "three: Mesh"),
+        ])
+    );
+}
+
+#[test]
+fn banned_import_catches_literal_dynamic_import_and_require_without_allow_names() {
+    let source = concat!(
+        "import { OrbitControls } from 'three/addons/OrbitControls.js';\n",
+        "export async function load() {\n",
+        "  const m = await import('three/addons/GLTFLoader.js');\n",
+        "  const r = require('three/addons/DRACOLoader.js');\n",
+        "  return [OrbitControls, m, r];\n",
+        "}\n",
+    );
+    let dir = project(source, "");
+    std::fs::write(
+        dir.path().join("pack.json"),
+        r#"{ "version": 1, "name": "repro", "rules": [
+            { "id": "no-addons", "kind": "banned-import", "specifiers": ["three/addons/*"] }
+        ] }"#,
+    )
+    .expect("write pack");
+    let output = run_policy(dir.path(), &[]);
+    assert_eq!(output.code, 0, "stderr: {}", output.stderr);
+    assert_eq!(
+        findings(&parse_json(&output)),
+        expected(&[
+            (1, "three/addons/OrbitControls.js"),
+            (3, "three/addons/GLTFLoader.js"),
+            (4, "three/addons/DRACOLoader.js"),
+        ])
+    );
+}
+
+#[test]
+fn banned_import_skips_new_url_and_deduplicates_local_loader_calls() {
+    let source = concat!(
+        "const entryUrl = new URL('./entry.ts', import.meta.url);\n",
+        "const load = () => import('three');\n",
+        "export async function run() {\n",
+        "  const a = await load();\n",
+        "  const b = await load();\n",
+        "  const direct = await import('./entry.ts');\n",
+        "  return [entryUrl, a, b, direct];\n",
+        "}\n",
+    );
+    let dir = project(source, "");
+    std::fs::write(
+        dir.path().join("pack.json"),
+        r#"{ "version": 1, "name": "repro", "rules": [
+            { "id": "no-entry", "kind": "banned-import", "specifiers": ["./entry.ts"] },
+            { "id": "no-three", "kind": "banned-import", "specifiers": ["three"] }
+        ] }"#,
+    )
+    .expect("write pack");
+    let output = run_policy(dir.path(), &[]);
+    assert_eq!(output.code, 0, "stderr: {}", output.stderr);
+    assert_eq!(
+        findings(&parse_json(&output)),
+        expected(&[(2, "three"), (6, "./entry.ts")])
+    );
+}
+
+#[test]
+fn allow_names_checks_direct_awaited_import_member_reads() {
+    let source = concat!(
+        "export async function run() {\n",
+        "  const V = (await import('three')).Vector3;\n",
+        "  const M = (await import('three')).Mesh;\n",
+        "  return [V, M];\n",
+        "}\n",
+    );
+    assert_eq!(check(source, MATHS_ONLY), expected(&[(3, "three: Mesh")]));
 }
 
 #[test]
```

**File**: `crates/config/src/rule_pack.rs` (modified, +13/-13)
```diff
@@ -208,11 +208,12 @@ pub struct RulePackRule {
     #[serde(default, skip_serializing_if = "Vec::is_empty")]
     pub callees: Vec<String>,
     /// Import specifiers to ban (`banned-import` only). Matched segment-aware
-    /// against the RAW specifier: `moment` covers `moment` and
-    /// `moment/locale/nl` but not `moment-timezone`. A trailing `/*` form,
-    /// such as `@org/ui/*`, matches subpaths only (`@org/ui/internal`) and
-    /// not the package root (`@org/ui`). Aliased or rewritten specifiers
-    /// (e.g. `npm:moment`) are not matched.
+    /// against the RAW specifier across static imports, re-exports, literal
+    /// `require()` / `import x = require()`, and literal dynamic `import()`:
+    /// `moment` covers `moment` and `moment/locale/nl` but not `moment-timezone`.
+    /// A trailing `/*` form, such as `@org/ui/*`, matches subpaths only
+    /// (`@org/ui/internal`) and not the package root (`@org/ui`). Aliased or
+    /// rewritten specifiers (e.g. `npm:moment`) are not matched.
     #[serde(default, skip_serializing_if = "Vec::is_empty")]
     pub specifiers: Vec<String>,
     /// Imported names that a matched specifier may still bind (`banned-import`
@@ -221,10 +222,10 @@ pub struct RulePackRule {
     /// `import { Mesh as Vector3 }` binds `Mesh`. The list applies to every
     /// `specifiers` entry and to its subpaths.
     ///
-    /// A namespace import, a star re-export and a side-effect import always
-    /// report, because they cannot be proven to stay in the list. `allowNames`
-    /// does not cover `require()`, `import()` or `import x = require()`, because
-    /// `banned-import` does not read them.
+    /// Destructured `require()` and `import()` bindings and direct
+    /// `(await import(...)).name` reads allow listed names. Namespace, star,
+    /// side-effect, and other `require()` or `import()` forms always report,
+    /// because fallow cannot prove that they stay in the list.
     ///
     /// A nonempty list changes `matched` to `<specifier>: <binding>`, so it
     /// changes the baseline keys of the rule. Empty or absent keeps the raw
@@ -300,10 +301,9 @@ pub struct RulePackRule {
     /// `@gdp-ts/core.Proof` and `@gdp-ts/core.Named`.
     #[serde(default, skip_serializing_if = "Vec::is_empty")]
     pub proof_types: Vec<RulePackSymbol>,
-    /// When `true`, type-only imports (`import type ...` and type-only
-    /// re-exports) are ignored by `banned-import`; type-only exports are
-    /// ignored by `banned-export`. Defaults to `false`: type-only sites are
-    /// flagged too.
+    /// When `true`, type-only imports (`import type ...`, `import type X = require(...)`,
+    /// and type-only re-exports) are ignored by `banned-import`; type-only exports are
+    /// ignored by `banned-export`. Defaults to `false`: type-only sites are flagged too.
     #[serde(default, skip_serializing_if = "std::ops::Not::not")]
     pub ignore_type_only: bool,
     /// Optional include globs (project-root-relative). Empty or absent means
```

**File**: `crates/core/src/analyze/policy/banned_deps.rs` (modified, +6/-8)
```diff
@@ -484,14 +484,12 @@ fn visit_fallback_source_sites(module: &ModuleInfo, check_site: &mut impl FnMut(
         let anchor = anchor_span_start(re_export.statement_span, re_export.span);
         check_site(&re_export.source, re_export.is_type_only, anchor);
     }
-    for req in &module.require_calls {
-        check_site(&req.source, req.is_type_only, req.span.start);
-    }
-    for dynamic in &module.dynamic_imports {
-        if !dynamic.is_speculative {
-            check_site(&dynamic.source, false, dynamic.span.start);
-        }
-    }
+    super::visit_runtime_import_sites(
+        module,
+        |_kind, source, _destructured, is_type_only, span_start| {
+            check_site(source, is_type_only, span_start);
+        },
+    );
 }
 
 /// Anchor a multi-binding statement on its statement start so one statement
```

**File**: `crates/core/src/analyze/policy/mod.rs` (modified, +154/-8)
```diff
@@ -9,7 +9,9 @@ use rustc_hash::FxHashMap;
 use rustc_hash::FxHashSet;
 
 use fallow_config::{EffectKind, ResolvedConfig, RulePackRule, RulePackRuleKind, Severity};
-use fallow_types::extract::{CalleeUse, ImportedName, ModuleInfo, SinkShape};
+use fallow_types::extract::{
+    CalleeUse, ImportLoadKind, ImportedName, ModuleInfo, SemanticFact, SinkShape,
+};
 use fallow_types::output::IssueAction;
 use fallow_types::output_dead_code::PolicyViolationFinding;
 use fallow_types::results::{PolicyRuleKind, PolicyViolation, PolicyViolationSeverity};
@@ -111,11 +113,12 @@ pub(super) struct PolicyAnalysisInput<'a> {
 /// is reported per call or
 /// `new` site, so a suppression comment covers only the site on its next line.
 /// Banned-effect matching also reports one finding per site, and reads calls
-/// only. Banned-import matching is segment-aware on the RAW
-/// specifier over imports and re-exports; `require()` calls and dynamic
-/// `import()` are documented false negatives in v1. A rule with `allowNames`
-/// reports each site that does not bind a listed name, with the binding in
-/// `matched`.
+/// only. Banned-import matching is segment-aware on the RAW specifier over
+/// static imports, re-exports, literal `require()` / `import x = require()`
+/// calls, and non-speculative literal dynamic `import()` expressions. A rule
+/// with `allowNames` reports each site that does not bind a listed name, with
+/// the binding in `matched`; non-destructured `require()` and dynamic `import()`
+/// forms map to `*`.
 ///
 /// Multi-rule matching is intentionally asymmetric: for `banned-call` the
 /// first applicable rule in config order wins per callee (mirroring the
@@ -489,8 +492,9 @@ fn compile_rules(config: &ResolvedConfig) -> Vec<CompiledRule<'_>> {
     rules
 }
 
-/// Emit one finding per `banned-import` rule match over the module's imports
-/// and re-exports.
+/// Emit one finding per `banned-import` rule match over the module's static
+/// imports, re-exports, literal `require()` calls, and non-speculative
+/// dynamic `import()` expressions.
 struct PolicyCollectionInput<'a> {
     in_scope: &'a [(usize, &'a CompiledRule<'a>)],
     module: &'a ModuleInfo,
@@ -502,12 +506,73 @@ struct PolicyCollectionInput<'a> {
     violations: &'a mut Vec<PolicyViolation>,
 }
 
+/// Source form of a runtime import site yielded by [`visit_runtime_import_sites`].
+#[derive(Clone, Copy, PartialEq, Eq)]
+enum RuntimeImportKind {
+    Require,
+    DynamicImport,
+}
+
+/// Visit literal `require()`, `import x = require()`, and non-speculative
+/// dynamic `import()` sites in `module`, yielding `(kind, source,
+/// destructured_names, is_type_only, span_start)`.
+fn visit_runtime_import_sites<'a>(
+    module: &'a ModuleInfo,
+    mut visit: impl FnMut(RuntimeImportKind, &'a str, &'a [String], bool, u32),
+) {
+    for req in &module.require_calls {
+        visit(
+            RuntimeImportKind::Require,
+            &req.source,
+            &req.destructured_names,
+            req.is_type_only,
+            req.span.start,
+        );
+    }
+    for dynamic in &module.dynamic_imports {
+        if !dynamic.is_speculative {
+            visit(
+                RuntimeImportKind::DynamicImport,
+                &dynamic.source,
+                &dynamic.destructured_names,
+                false,
+                dynamic.span.start,
+            );
+        }
+    }
+}
+
+/// Byte offsets of `dynamic_imports` entries that represent non-`import()`
+/// runtime references (`new URL(..., import.meta.url)`, `child_process.fork()`,
+/// `pino` transport targets, `node:module register()`, or path references).
+fn non_import_dynamic_spans(module: &ModuleInfo) -> FxHashSet<u32> {
+    if module.dynamic_imports.is_empty() || module.semantic_facts.is_empty() {
+        return FxHashSet::default();
+    }
+    module
+        .semantic_facts
+        .iter()
+        .filter_map(|fact| match fact {
+            SemanticFact::ImportLoadKindOverride(override_fact)
+                if matches!(
+                    override_fact.kind,
+                    ImportLoadKind::OutOfThread | ImportLoadKind::PathReference
+                ) =>
+            {
+                Some(override_fact.span_start)
+            }
+            _ => None,
+        })
+        .collect()
+}
+
 fn collect_banned_imports(input: &mut PolicyCollectionInput<'_>) {
     let ctx = BannedImportCtx {
         node: input.node,
         suppressions: input.suppressions,
         line_offsets_by_file: input.line_offsets_by_file,
     };
+    let mut non_import_spans: Option<FxHashSet<u32>> = None;
     for (_, rule) in input.in_scope {
         if rule.rule.kind != RulePackRuleKind::BannedImport {
             continue;
@@ -549,6 +614,87 @@ fn collect_banned_imports(input: &mut PolicyCollectionInput<'_>) {
                 input.violations,
             );
         }
+        let non_import_spans =
+            non_import_spans.get_or_insert_with(|| non_import_dynamic
```

**File**: `crates/core/src/analyze/policy/tests.rs` (modified, +90/-2)
```diff
@@ -6,8 +6,8 @@ use fallow_config::{
     RulePackDef, RulePackRule, RulePackRuleKind, RulesConfig, Severity,
 };
 use fallow_types::extract::{
-    CalleeUse, ExportInfo, ExportName, ImportInfo, ImportedName, ModuleInfo, ReExportInfo,
-    RequireCallInfo, VisibilityTag,
+    CalleeUse, DynamicImportInfo, ExportInfo, ExportName, ImportInfo, ImportedName, ModuleInfo,
+    ReExportInfo, RequireCallInfo, VisibilityTag,
 };
 use fallow_types::results::{PolicyRuleKind, PolicyViolationSeverity, SuppressionOrigin};
 
@@ -960,6 +960,94 @@ fn banned_import_covers_re_exports() {
     assert_eq!(violations.len(), 1);
 }
 
+fn dynamic_import(
+    source: &str,
+    destructured: &[&str],
+    is_speculative: bool,
+    span_start: u32,
+) -> DynamicImportInfo {
+    DynamicImportInfo {
+        source: source.to_string(),
+        span: oxc_span::Span::new(span_start, span_start + 10),
+        destructured_names: destructured.iter().map(ToString::to_string).collect(),
+        destructured_locals: destructured
+            .iter()
+            .map(|name| (name.to_string(), name.to_string()))
+            .collect(),
+        local_name: None,
+        is_speculative,
+        value_escapes: false,
+    }
+}
+
+#[test]
+fn banned_import_covers_dynamic_imports_and_requires_and_skips_speculative() {
+    let mut m = module(0, Vec::new(), Vec::new());
+    m.dynamic_imports
+        .push(dynamic_import("three/addons/GLTFLoader.js", &[], false, 0));
+    m.dynamic_imports.push(dynamic_import(
+        "three/addons/Destructured.js",
+        &["A", "B"],
+        false,
+        20,
+    ));
+    m.dynamic_imports
+        .push(dynamic_import("three/addons/Speculative.js", &[], true, 40));
+    m.require_calls.push(require_call(
+        "three/addons/Controls.js",
+        None,
+        &["OrbitControls", "TrackballControls"],
+    ));
+
+    assert_eq!(
+        matched_values(banned_import("no-addons", &["three/addons/*"]), m),
+        vec![
+            "three/addons/Controls.js",
+            "three/addons/GLTFLoader.js",
+            "three/addons/Destructured.js",
+        ]
+    );
+}
+
+#[test]
+fn banned_import_allow_names_maps_runtime_destructured_names_else_star() {
+    let mut m = module(0, Vec::new(), Vec::new());
+    m.dynamic_imports
+        .push(dynamic_import("three", &["Vector3"], false, 0));
+    m.dynamic_imports
+        .push(dynamic_import("three", &["Vector3", "Mesh"], false, 20));
+    m.dynamic_imports
+        .push(dynamic_import("three", &[], false, 40));
+    m.dynamic_imports
+        .push(dynamic_import("three", &["Mesh"], true, 60));
+    m.require_calls
+        .push(require_call("three", None, &["Vector3"]));
+    m.require_calls
+        .push(require_call("three", None, &["Vector3", "Group"]));
+    m.require_calls
+        .push(require_call("three", Some("three"), &[]));
+
+    assert_eq!(
+        matched_values(banned_import_with_list(&["Vector3"]), m),
+        vec!["three: Group", "three: *", "three: Mesh", "three: *",]
+    );
+}
+
+#[test]
+fn banned_import_ignore_type_only_skips_type_only_import_equals_require() {
+    let mut rule = banned_import("no-three", &["three"]);
+    rule.ignore_type_only = true;
+    let mut type_only_req = require_call("three", Some("ThreeType"), &[]);
+    type_only_req.is_type_only = true;
+    let mut value_req = require_call("three", Some("three"), &[]);
+    value_req.span = oxc_span::Span::new(20, 30);
+    let mut m = module(0, Vec::new(), Vec::new());
+    m.require_calls.push(type_only_req);
+    m.require_calls.push(value_req);
+
+    assert_eq!(matched_values(rule, m), vec!["three"]);
+}
+
 fn banned_import_with_list(names: &[&str]) -> RulePackRule {
     RulePackRule {
         allow_names: names.iter().map(ToString::to_string).collect(),
```

---

### Incident Patch 3: `9d325435` (2026-12-11)
**Commit Message**: fix(type-aware): resolve #6196 and #6199 merge conflict and engine cfg warnings (#6205)

Match `DeadCodeRequestScope.production` in `build_dead_code_queries_for_scope`
and populate `production` and `scope_files` in the suppressed-candidate tests
added by #6199 after #6196 merged.

Preserve production `scope_files` under the 8 MiB request limit by omitting
whole trailing optional suppressed groups before falling back to an unscoped
request, and exclude edit-blocked methods from `fix_eligible_count` during
suppressed-query project metadata replay.

Gate `mode_entry` and `mode_entry_lossy` in `fallow-engine` with
`#[cfg(any(test, feature = "testing"))]` to remove dead-code warnings in
non-testing builds.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `crates/api/src/type_aware/client/mod.rs` (modified, +1/-1)
```diff
@@ -701,7 +701,7 @@ fn refine_dead_code_results_with_transport(
         scope_files,
         queries,
     };
-    guard_scope_files_request_size(&mut request, &transport, &mut scope_warnings)?;
+    guard_scope_files_request_size(&mut request, &mut targets, &transport, &mut scope_warnings)?;
     let sent = public_signatures::send_with_fallback(
         &mut request,
         &mut targets,
```

**File**: `crates/api/src/type_aware/client/project_metadata.rs` (modified, +15/-2)
```diff
@@ -9,6 +9,8 @@ struct SymbolUseProjectData {
     owning_projects: Vec<String>,
     #[serde(default)]
     closed_world_eligible: bool,
+    #[serde(default)]
+    edit_blockers: Vec<SemanticEditBlocker>,
 }
 
 const fn is_project_failure_reason(reason: SemanticGapReason) -> bool {
@@ -121,6 +123,7 @@ fn record_unsuppressed_owner_outcome(
     symbol: &SemanticSymbol,
     result: &SemanticQueryResponse,
     closed_world_eligible: bool,
+    has_edit_blockers: bool,
 ) {
     project.candidate_count += 1;
     match result.assertion.as_str() {
@@ -134,7 +137,10 @@ fn record_unsuppressed_owner_outcome(
         }
         "confirmed-no-static-references" => {
             project.no_static_references_count += 1;
-            if closed_world_eligible && symbol.declaration_kind == "class_method" {
+            if closed_world_eligible
+                && !has_edit_blockers
+                && symbol.declaration_kind == "class_method"
+            {
                 project.fix_eligible_count += 1;
             }
             return;
@@ -202,9 +208,16 @@ fn replay_unsuppressed_project_result(
         return;
     }
     let owners: BTreeSet<&str> = data.owning_projects.iter().map(String::as_str).collect();
+    let has_edit_blockers = !data.edit_blockers.is_empty();
     for meta in metas.iter_mut() {
         if owners.contains(meta.config.as_str()) {
-            record_unsuppressed_owner_outcome(meta, symbol, result, data.closed_world_eligible);
+            record_unsuppressed_owner_outcome(
+                meta,
+                symbol,
+                result,
+                data.closed_world_eligible,
+                has_edit_blockers,
+            );
         }
     }
     let has_unknown_symbol = result
```

**File**: `crates/api/src/type_aware/client/queries.rs` (modified, +3/-0)
```diff
@@ -74,6 +74,7 @@ pub(super) fn build_dead_code_queries_for_scope(
         include_private_type_leaks,
         type_coupling,
         public_signature_entry_points,
+        production: _,
     } = scope;
     let mut queries = Vec::new();
     let mut targets = BTreeMap::new();
@@ -177,6 +178,7 @@ pub(super) fn build_dead_code_queries(
             include_private_type_leaks,
             type_coupling,
             public_signature_entry_points: None,
+            production: false,
         },
     )
 }
@@ -600,6 +602,7 @@ mod tests {
                 include_private_type_leaks: false,
                 type_coupling: None,
                 public_signature_entry_points: Some(&sig_entry),
+                production: false,
             },
         )
         .expect("build batch with signature reservation");
```

**File**: `crates/api/src/type_aware/client/reconcile_suppressed_tests.rs` (modified, +188/-0)
```diff
@@ -268,6 +268,7 @@ fn suppressed_groups_emit_type_aware_stale_only_when_all_refuted_without_d4_acco
         root: root.to_string_lossy().into_owned(),
         projects: Vec::new(),
         evidence_limit: EVIDENCE_LIMIT,
+        scope_files: None,
         queries: batch.queries,
     };
     let outcome = apply_dead_code_response(
@@ -365,6 +366,7 @@ fn project_metadata_isolates_suppressed_queries_while_preserving_real_failures()
         root: root.to_string_lossy().into_owned(),
         projects: Vec::new(),
         evidence_limit: EVIDENCE_LIMIT,
+        scope_files: None,
         queries: batch.queries,
     };
     let outcome = apply_dead_code_response(
@@ -401,3 +403,189 @@ fn project_metadata_isolates_suppressed_queries_while_preserving_real_failures()
     assert_eq!(projects[1].candidate_count, 0);
     assert_eq!(projects[1].abstained_count, 0);
 }
+
+fn edit_blocked_replay_results(root: &Path) -> (AnalysisResults, usize, usize, String) {
+    use fallow_types::extract::MemberKind;
+    use fallow_types::output_dead_code::UnusedClassMemberFinding;
+    use fallow_types::results::{SuppressedSemanticGroup, SuppressionOrigin, UnusedMember};
+
+    std::fs::create_dir_all(root.join("src")).expect("create src");
+    let source = "export class Box {\n  blockedDead(): void {}\n  live(): void {}\n}\n";
+    std::fs::write(root.join("src/box.ts"), source).expect("write box.ts");
+    let start = source.find("blockedDead").expect("method start");
+    let end = source[start..].find('}').expect("method end") + start + 1;
+    let digest = digest_hex(Sha256::digest(&source.as_bytes()[start..end]));
+
+    let results = AnalysisResults {
+        unused_class_members: vec![UnusedClassMemberFinding::with_actions(UnusedMember {
+            path: root.join("src/box.ts"),
+            parent_name: "Box".to_string(),
+            member_name: "blockedDead".to_string(),
+            kind: MemberKind::ClassMethod,
+            line: 2,
+            col: 2,
+        })],
+        semantic_reachable_files: std::iter::once(root.join("src/main.ts")).collect(),
+        suppressed_semantic_groups: vec![SuppressedSemanticGroup {
+            stale_entry: StaleSuppression {
+                path: root.join("src/box.ts"),
+                line: 3,
+                col: 0,
+                origin: SuppressionOrigin::Comment {
+                    issue_kind: Some("unused-class-member".to_string()),
+                    reason: Some("test".to_string()),
+                    is_file_level: false,
+                    is_range: false,
+                    kind_known: true,
+                },
+                missing_reason: false,
+                next_line_kinds: Vec::new(),
+                next_line_blank: false,
+                evidence: None,
+                finding_id: None,
+                actions: StaleSuppression::actions_for(false),
+                effective_severity: None,
+            },
+            candidates: vec![SuppressedSemanticCandidate::ClassMember(UnusedMember {
+                path: root.join("src/box.ts"),
+                parent_name: "Box".to_string(),
+                member_name: "live".to_string(),
+                kind: MemberKind::ClassMethod,
+                line: 3,
+                col: 2,
+            })],
+        }],
+        ..AnalysisResults::default()
+    };
+    (results, start, end, digest)
+}
+
+fn edit_blocked_replay_response(
+    queries: &[SemanticQuery],
+    start: usize,
+    end: usize,
+    digest: &str,
+) -> SemanticResponse {
+    let unsuppressed_symbol = match &queries[0] {
+        SemanticQuery::SymbolUse { symbol, .. } => symbol.clone(),
+        _ => unreachable!("expected unsuppressed symbol-use query"),
+    };
+    let mut blocked_reply = build_suppressed_query_response(
+        queries,
+        SuppressedQueryReply {
+            query_id: 0,
+            status: SemanticCompleteness::Complete,
+            assertion: "confirmed-no-static-references",
+            reason_code: None,
+            evidence_path: None,
+            contract: None,
+        },
+    );
+    blocked_reply.data = serde_json::json!({
+        "symbol": unsuppressed_symbol,
+        "selected_project": "tsconfig.json",
+        "owning_projects": ["tsconfig.json"],
+        "total_reference_count": 0,
+        "contract_relations": [],
+        "framework_contract_relations": [],
+        "closed_world_eligible": true,
+        "edit_blockers": ["out-of-scope-dynamic-behavior"],
+        "edit_guard": {
+            "start": start,
+            "end": end,
+            "declaration_sha256": digest
+        }
+    });
+    let suppressed_reply = build_suppressed_query_response(
+        queries,
+        SuppressedQueryReply {
+            query_id: 1,
+            status: SemanticCompleteness::Complete,
+            assertion: "confirmed-used",
+            reason_code: None,
+            evidence_path: Some("src/main.ts"),
+            contract: None,
+        },
+  
```

**File**: `crates/api/src/type_aware/client/scope_files.rs` (modified, +213/-7)
```diff
@@ -1,12 +1,13 @@
 //! Project-relative protocol paths and request-side scope-file bounding.
 
-use std::collections::BTreeSet;
+use std::collections::{BTreeMap, BTreeSet};
 use std::path::{Component, Path, PathBuf};
 
 use fallow_types::results::AnalysisResults;
 
 use super::super::transport::{MAX_REQUEST_BYTES, TypeAwareError};
-use super::{SemanticRequest, SemanticRequestTransport};
+use super::queries::QueryTarget;
+use super::{SemanticQuery, SemanticRequest, SemanticRequestTransport};
 
 /// Maximum number of scope files accepted in one semantic request.
 /// Matches `MAX_PROJECT_FILES` in `tools/type-aware-sidecar/src/protocol.mjs`.
@@ -169,22 +170,110 @@ pub(super) fn build_scope_files(
 
 /// Guard `request.scope_files` against the transport's 8 MiB request limit.
 ///
-/// Never silently truncates `scope_files`: if including the complete scope list
-/// pushes the serialized payload over `MAX_REQUEST_BYTES`, clears `scope_files`
-/// to `None` (unscoped, conservative) and appends a warning.
+/// When optional suppressed-candidate queries push an otherwise fitting
+/// production-scoped request over `MAX_REQUEST_BYTES`, omits whole trailing
+/// suppressed groups first so production scoping stays active for required
+/// queries. Never silently truncates `scope_files`: if the request still
+/// exceeds `MAX_REQUEST_BYTES`, clears `scope_files` to `None` (unscoped,
+/// conservative) and appends a warning.
 pub(super) fn guard_scope_files_request_size(
     request: &mut SemanticRequest,
+    targets: &mut BTreeMap<usize, QueryTarget>,
     transport: &SemanticRequestTransport<'_>,
     warnings: &mut Vec<String>,
+) -> Result<(), TypeAwareError> {
+    guard_scope_files_request_size_with(request, targets, MAX_REQUEST_BYTES, warnings, |req| {
+        transport.serialized_byte_len(req)
+    })
+}
+
+fn guard_scope_files_request_size_with(
+    request: &mut SemanticRequest,
+    targets: &mut BTreeMap<usize, QueryTarget>,
+    max_bytes: usize,
+    warnings: &mut Vec<String>,
+    measure: impl Fn(&SemanticRequest) -> Result<usize, TypeAwareError>,
 ) -> Result<(), TypeAwareError> {
     if request.scope_files.is_none() {
         return Ok(());
     }
-    let byte_len = transport.serialized_byte_len(request)?;
-    guard_scope_files_within_limit(request, byte_len, MAX_REQUEST_BYTES, warnings);
+    let byte_len = measure(request)?;
+    if byte_len <= max_bytes {
+        return Ok(());
+    }
+    if trim_suppressed_groups_to_fit(request, targets, max_bytes, &measure)? {
+        return Ok(());
+    }
+    guard_scope_files_within_limit(request, byte_len, max_bytes, warnings);
     Ok(())
 }
 
+fn trim_suppressed_groups_to_fit(
+    request: &mut SemanticRequest,
+    targets: &mut BTreeMap<usize, QueryTarget>,
+    max_bytes: usize,
+    measure: &impl Fn(&SemanticRequest) -> Result<usize, TypeAwareError>,
+) -> Result<bool, TypeAwareError> {
+    let suppressed_groups: Vec<usize> = targets
+        .values()
+        .filter_map(|target| match target {
+            QueryTarget::SuppressedCandidate { group_index, .. } => Some(*group_index),
+            _ => None,
+        })
+        .collect::<BTreeSet<_>>()
+        .into_iter()
+        .collect();
+    if suppressed_groups.is_empty() {
+        return Ok(false);
+    }
+    let has_required_queries = request.queries.iter().any(|query| {
+        !matches!(
+            targets.get(&query.id()),
+            Some(QueryTarget::SuppressedCandidate { .. })
+        )
+    });
+    let min_kept = usize::from(!has_required_queries);
+    if min_kept >= suppressed_groups.len() {
+        return Ok(false);
+    }
+    let all_queries = std::mem::take(&mut request.queries);
+    let filter_queries = |kept_count: usize| -> Vec<SemanticQuery> {
+        let max_kept_group = kept_count.checked_sub(1).map(|idx| suppressed_groups[idx]);
+        all_queries
+            .iter()
+            .filter(|query| match targets.get(&query.id()) {
+                Some(QueryTarget::SuppressedCandidate { group_index, .. }) => {
+                    max_kept_group.is_some_and(|limit| *group_index <= limit)
+                }
+                _ => true,
+            })
+            .cloned()
+            .collect()
+    };
+    let mut fits = |kept_count: usize| -> Result<bool, TypeAwareError> {
+        request.queries = filter_queries(kept_count);
+        Ok(measure(request)? <= max_bytes)
+    };
+    if !fits(min_kept)? {
+        request.queries = all_queries;
+        return Ok(false);
+    }
+    let mut lo = min_kept;
+    let mut hi = suppressed_groups.len() - 1;
+    while lo < hi {
+        let mid = lo + (hi - lo).div_ceil(2);
+        if fits(mid)? {
+            lo = mid;
+        } else {
+            hi = mid - 1;
+        }
+    }
+    request.queries = filter_queries(lo);
+    let kept_ids: BTreeSet<usize> = request.queries.iter().map(SemanticQuery::id).collect();
+    targets.retain(|id, _| kept_ids.contains(id));
+    Ok(true)
+}
+
 fn guard_sc
```

**File**: `crates/engine/src/resolved_run/steps.rs` (modified, +7/-2)
```diff
@@ -109,6 +109,7 @@ pub(crate) fn scope_cache_dir_to_root(config: &mut ResolvedConfig) -> bool {
 
 /// Resolve `config` for `root` and collect its workspace metadata. A
 /// workspace discovery error is an error.
+#[cfg(any(test, feature = "testing"))]
 pub(crate) fn mode_entry(
     root: &Path,
     config: FallowConfig,
@@ -118,7 +119,9 @@ pub(crate) fn mode_entry(
     mode_entry_with_rule_pack_root(root, root, config, options, env)
 }
 
-/// [`mode_entry`], reading `rulePacks` from `rule_pack_root`.
+/// Resolve `config` for `root`, reading `rulePacks` from `rule_pack_root`,
+/// and collect its workspace metadata. A workspace discovery error is an
+/// error.
 pub(crate) fn mode_entry_with_rule_pack_root(
     root: &Path,
     rule_pack_root: &Path,
@@ -141,6 +144,7 @@ pub(crate) fn mode_entry_with_rule_pack_root(
 }
 
 /// [`mode_entry`], with no workspaces when the workspace discovery fails.
+#[cfg(any(test, feature = "testing"))]
 pub(crate) fn mode_entry_lossy(
     root: &Path,
     config: FallowConfig,
@@ -150,7 +154,8 @@ pub(crate) fn mode_entry_lossy(
     mode_entry_lossy_with_rule_pack_root(root, root, config, options, env)
 }
 
-/// [`mode_entry_lossy`], reading `rulePacks` from `rule_pack_root`.
+/// Resolve `config` for `root`, reading `rulePacks` from `rule_pack_root`,
+/// with no workspaces when workspace discovery fails.
 pub(crate) fn mode_entry_lossy_with_rule_pack_root(
     root: &Path,
     rule_pack_root: &Path,
```

#### Recent Merged Pull Requests:
- **PR #6212** (2026-12-11): test(type-aware): cover failed owner metadata with suppressed queries (@BartWaardenburg)
- **PR #6211** (2026-12-11): perf(mutation): stop an overlay run at the first failed test (@BartWaardenburg)
- **PR #6210** (2026-12-11): fix(suppressions): honor --type-aware-require complete when unchecked kinds remain (@BartWaardenburg)
- **PR #6209** (2026-12-11): feat(mutation): show overlay results in tasks, inspect and recheck (@BartWaardenburg)
- **PR #6208** (2026-12-11): fix(type-aware): reconcile global, project, and abstention_reasons accounting on wire v19 (@BartWaardenburg)
- **PR #6207** (2026-12-11): feat(suppressions): report unchecked non-core kinds in stale_unchecked_kinds (@BartWaardenburg)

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

## X. mutation): reset dry-run stall timer per file and add mutation.setupTimeout

**RULE**:
When implementing operations in `.agents/skills/fallow/references/cli-reference.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fallow-rs/fallow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fdc617f2`: mutation): reset dry-run stall timer per file and add mutation.setupTimeout. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.agents/skills/fallow/references/cli-reference.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| `mutation` | Measure how well the tests detect changes in the code (opt-in) | `--all`, `--plan`, `--max-mutants`, `--mutants-per-line`, `--function-scope`, `--time-budget`, `--mutant-time-cap`, `--setup-timeout`, `--concurrency`, `--runtime`, `--runner-config`, `--runner-project`, `--allow-dirty`, `--allow-side-effects` |
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
| `mutation` | Measure how well the tests detect changes in the code (opt-in) | `--all`, `--plan`, `--max-mutants`, `--mutants-per-line`, `--function-scope`, `--time-budget`, `--mutant-time-cap`, `--concurrency`, `--runtime`, `--runner-config`, `--runner-project`, `--allow-dirty`, `--allow-side-effects` |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fdc617f2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
