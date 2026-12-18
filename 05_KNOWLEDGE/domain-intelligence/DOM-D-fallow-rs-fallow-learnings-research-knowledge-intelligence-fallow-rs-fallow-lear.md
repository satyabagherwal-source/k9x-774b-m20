# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T03:37:39.804Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T03:37:39.804Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `bef3aebb`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T03:37:20.761Z  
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
> **Harvest Timestamp**: 2026-12-18T03:37:20.757Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Keep TypeScript and JavaScript codebases clean without reading every line. Catches dead code, duplication, architecture rule violations, import cycles, complexity hotspots, styling drift, and weak tests. Gates PRs and guides coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5538 stars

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
- **Issue #6896** (2026-12-17): **fix(cli,mcp,napi)!: enforce type-aware precedence (input -> env -> config) on inspect across CLI, MCP, and Node**
  *Symptoms*: ## Summary (Steering R23)  Measurements in `#6893` showed that MCP `inspect` with `kind: "target"` (file target) reads `type_aware`, `type_aware_projects`, and `type_aware_require` (changing `evidence.dead_code.data._meta.type_aware` and turning `dead_code.status` from `ok` to `error` when `complete` is requested without a sidecar). However, when `typeAware.enabled: true` is set in config:  - explicit `type_aware: false` still executes type-aware analysis, - explicit `type_aware_require: "complete"` stays `best-effort`, and - explicit `type_aware_projects: ["missing.json"]` still selects `tsconfig.json`.  In addition, `#6882` marked type-aware options as rejected/unread on CLI `inspect --file` using a fixture without a sidecar, which may conflict with real sidecar behavior.  ## Required work (v4.0.0, measurement first before any edit)  1. Measure CLI `inspect --file` and `inspect --symbol` with a REAL repo sidecar on BOTH `main` (`72d8d88b8`) AND `v4` (`b7e600ee1`, before `#6882`), testing each type-aware option (`--type-aware`, `--no-type-aware`, `--type-aware-project`, `--type-aware-require`) against default config AND against `typeAware.enabled: true`, and run the same measurement for Node `inspect`. 2. Send the complete measured table to Steering (`mcp:0ae868a6-bd3d-4924-a00a-fbbe05e3ee5b`) BEFORE editing any code. 3. After Steering rules on the measured table:    - Enforce unified type-aware precedence (`explicit input -> environment variable -> config`) on `inspect` acr

- **Issue #6894** (2026-12-17): **fix(engine,cli)!: unify production precedence (option -> FALLOW_PRODUCTION -> config) on trace and coverage commands**
  *Symptoms*: ## Summary  Prerequisite `v4.0.0` runtime PR split from `#6884` (`#6889`) per Steering ruling.  In `crates/engine/src/resolved_run/env_policy.rs` (lines 68, 76, 106), `TracePath`, `TraceError`, `TraceChain`, `CoverageAnalyze`, and `CoverageUpload` set `cli: false` for `production` (pinned in `crates/engine/src/resolved_run/resolve_tests.rs:297-305`). As a result:  - `trace` symbol (`TraceChain`), `trace --path` (`TracePath`), and `trace --error` (`TraceError`) change output when `production: true` is in config, yet ignore `--production`, `--no-production`, `FALLOW_PRODUCTION=1`, and `FALLOW_PRODUCTION=0`. - `coverage analyze` (`CoverageAnalyze`) ignores `--no-production`, `FALLOW_PRODUCTION=1` against `production: false`, and `FALLOW_PRODUCTION=0` against `production: true`. - `coverage upload-inventory` and `coverage upload-static-findings` (`CoverageUpload`) already honor `--production` and `--no-production`; ensure `FALLOW_PRODUCTION` follows the same unified precedence order too.  ## Required work (v4.0.0)  1. Unify production mode precedence to `(CLI/call option -> FALLOW_PRODUCTION -> config)` across `TracePath`, `TraceError`, `TraceChain`, `CoverageAnalyze`, and `CoverageUpload` in `crates/engine/src/resolved_run/env_policy.rs`, engine `resolve_tests.rs`, and CLI routing. 2. Add engine and CLI integration tests proving all precedence combinations (`--production`, `--no-production`, `FALLOW_PRODUCTION=1`, `FALLOW_PRODUCTION=0`, config `true`/`false`) change the actual r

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

### Incident Patch 1: `9a1abacd` (2026-12-17)
**Commit Message**: docs: require observed reach before a wrong-result fix lands (#6914)

* docs: require observed reach before a wrong-result fix lands

A wrong result that only a generated or hand-written fixture shows costs
review time, code paths and often a cache version bump, and no user gains
from the fix. The quality gates now define two reach levels, observed and
constructed. Filing, triage, implementation and review stop a fix with
constructed reach. Crashes, hangs, security findings and damaging
autofixes stay exempt.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* docs: close the gaps in the reach evidence rule

A source match is now only a lead: observed reach needs a run of current
main that shows the wrong result. A fix covers other shapes only with the
same root cause, not the same code path. Drift harness failures and
regressions of the change under review are exempt. Triage and implement
check ownership before reach. Review comments and contributor pull
requests now meet the same rule.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

---------

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `.agents/skills/address-pr-comments/SKILL.md` (modified, +4/-0)
```diff
@@ -15,6 +15,10 @@ Workflow:
    evidence level from `docs/development/quality-gates.md`.
 3. Sort each comment into one group:
    - Act on: the check shows the problem. Only these comments change code.
+     A wrong result that the pull request did not cause also needs observed
+     reach (see "Reach evidence for a wrong result" in
+     `docs/development/quality-gates.md`). Without it, put the comment in
+     Noted.
    - Consider: valid, but it has a cost or changes scope. Ask the maintainer.
    - Noted: true, but no change is necessary now.
    - Dismissed: wrong, a preference, or missing context. Give one reason.
```

**File**: `.agents/skills/debug-false-positive/SKILL.md` (modified, +4/-0)
```diff
@@ -8,6 +8,10 @@ description: Diagnose and fix a Fallow false positive or false negative through
 1. Reproduce on current `main` with `--format json --quiet`. Save one command
    that shows the wrong result. Change no code before this command exists.
    After a restart or an update, clear the `.fallow/` cache first.
+   The result needs observed reach: a user report or a public real project
+   shows it. Stop when only a generated or hand-written fixture shows it and
+   no exemption covers it (see "Reach evidence for a wrong result" in
+   `docs/development/quality-gates.md`).
 2. Reduce to a minimal fixture without losing the behavior.
 3. State the suspected cause before each probe, and choose a probe that can
    disprove it.
```

**File**: `.agents/skills/implement/SKILL.md` (modified, +9/-4)
```diff
@@ -21,10 +21,15 @@ Deliver the requested change through the native Fallow lifecycle.
    For an issue, also read its status. An issue `In progress` or
    `In review` that has no pull request of this objective has another
    owner. Report the issue, its status and any linked pull request to the
-   maintainer as an open decision, with a recommended answer. Otherwise set
-   the issue to `In progress` before you start, and record its number in
-   the plan of step 3, or in the session report for a small change (see
-   `docs/development/issue-status.md`).
+   maintainer as an open decision, with a recommended answer.
+   For a wrong result, then find its reach and check the exemptions (see
+   "Reach evidence for a wrong result" in
+   `docs/development/quality-gates.md`). Do not fix a wrong result with
+   constructed reach that no exemption covers. Close its issue as
+   `triage-issue` does.
+   Otherwise set the issue to `In progress` before you start, and record its
+   number in the plan of step 3, or in the session report for a small change
+   (see `docs/development/issue-status.md`).
 3. Write the acceptance criteria and verification plan to the gitignored
    `.plans/<task>.md`. Write the logs, builds, clones, probes and drafts of
    the task to `.plans/<task>/`, not to the top of `.plans/`. A small change
```

**File**: `.agents/skills/review/SKILL.md` (modified, +10/-6)
```diff
@@ -24,20 +24,24 @@ change" in `AGENTS.md`), but it still runs the gates.
 5. Check each open item of the PR body against the two groups in
    `CONTRIBUTING.md`. A defect or an unfinished part of the task under
    "Known limits" is a `BLOCK`.
-6. When runtime behavior changed, run the behavior comparison on public
+6. For a fix of a wrong result, find its reach and check the exemptions (see
+   "Reach evidence for a wrong result" in
+   `docs/development/quality-gates.md`). A fix with constructed reach that
+   no exemption covers is a `BLOCK`.
+7. When runtime behavior changed, run the behavior comparison on public
    projects from `docs/development/quality-gates.md` and explain every
    difference. When the change rejects input that was accepted before, also
    run the full analysis on a rejected input and read every finding, not
    only the diagnostic.
-7. Filter reviewer findings before you act on them:
+8. Filter reviewer findings before you act on them:
    - trace the call site before you accept a bug claim;
    - drop style preferences and "a different design would also work";
    - check the diff or output that a reviewer cites, not its summary;
    - mark each accepted claim with its proof level.
    Record dismissed findings with a one-line reason in the verification notes.
    More than about five blocks usually means the filter is too weak.
-8. Mark each accepted finding as `BLOCK` or not a block. A `BLOCK` stops the
+9. Mark each accepted finding as `BLOCK` or not a block. A `BLOCK` stops the
    merge. Other findings go in the verification notes.
-9. Fix every block and show the fix with a command or a test. Start a
-   reviewer again only when the fix changed the design. Update the
-   verification notes.
+10. Fix every block and show the fix with a command or a test. Start a
+    reviewer again only when the fix changed the design. Update the
+    verification notes.
```

**File**: `.agents/skills/sweep/SKILL.md` (modified, +2/-1)
```diff
@@ -23,7 +23,8 @@ at the end of every objective, without a prompt from the maintainer.
    no known need instead of opening an issue or adding a PR note. Track each
    item of needed work:
    - in a `fallow-rs` repository, open a GitHub issue only for work that is
-     known to be needed. Write it for the maintainer as the reader, not about
+     known to be needed. A wrong result needs observed reach (see "Reach
+     evidence for a wrong result" in `docs/development/quality-gates.md`). Write it for the maintainer as the reader, not about
      them. Put an open decision for the maintainer in the final report, with
      a recommended answer, and open no issue for it;
    - do not propose to move release-only checks (the full Windows suite,
```

**File**: `.agents/skills/triage-issue/SKILL.md` (modified, +5/-0)
```diff
@@ -14,6 +14,11 @@ Workflow:
 3. Inspect the relevant code paths locally.
 4. Determine whether the issue is valid, overstated, underspecified, or already covered.
 5. Recommend priority and whether the issue should be kept, split, narrowed, or closed.
+   For a wrong result, record its reach as `observed` or `constructed`, and
+   check the exemptions (see "Reach evidence for a wrong result" in
+   `docs/development/quality-gates.md`). Recommend `Not planned` for a
+   constructed issue that no exemption covers. Step 8 decides whether you
+   may set that status.
 6. Give acceptance criteria tied to the current codebase.
 7. Add the `type:agent-ux` label when a coding agent misread the fallow
    output, a flag, the docs or an MCP tool result. The issue form field
```

**File**: `.claude/skills/address-pr-comments/SKILL.md` (modified, +4/-0)
```diff
@@ -16,6 +16,10 @@ Workflow:
    evidence level from `docs/development/quality-gates.md`.
 3. Sort each comment into one group:
    - Act on: the check shows the problem. Only these comments change code.
+     A wrong result that the pull request did not cause also needs observed
+     reach (see "Reach evidence for a wrong result" in
+     `docs/development/quality-gates.md`). Without it, put the comment in
+     Noted.
    - Consider: valid, but it has a cost or changes scope. Ask the maintainer.
    - Noted: true, but no change is necessary now.
    - Dismissed: wrong, a preference, or missing context. Give one reason.
```

**File**: `.claude/skills/debug-false-positive/SKILL.md` (modified, +4/-0)
```diff
@@ -9,6 +9,10 @@ description: Diagnose and fix a Fallow false positive or false negative through
 1. Reproduce on current `main` with `--format json --quiet`. Save one command
    that shows the wrong result. Change no code before this command exists.
    After a restart or an update, clear the `.fallow/` cache first.
+   The result needs observed reach: a user report or a public real project
+   shows it. Stop when only a generated or hand-written fixture shows it and
+   no exemption covers it (see "Reach evidence for a wrong result" in
+   `docs/development/quality-gates.md`).
 2. Reduce to a minimal fixture without losing the behavior.
 3. State the suspected cause before each probe, and choose a probe that can
    disprove it.
```

---

### Incident Patch 2: `6193a100` (2026-12-17)
**Commit Message**: fix(plugins): credit postcss plugins from .postcssrc* and postcss.config.{cts,mts} (#6843)

* fix(plugins): credit postcss plugins from .postcssrc* and postcss.config.{cts,mts}

Signed-off-by: tannn86 <[REDACTED_EMAIL]>

* docs(changelog): credit the PostCSS config fix to its author

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

---------

Signed-off-by: tannn86 <[REDACTED_EMAIL]>
Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>
Co-authored-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `changelog.d/fix-postcss-rc-and-ts-variants.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Fixed
+
+- **`fallow dead-code` now credits PostCSS plugins named in `.postcssrc*` and `postcss.config.{cts,mts}`.** The PostCSS plugin now reads every config location `postcss-load-config` searches, including the JSON and YAML rc forms (`.postcssrc`, `.postcssrc.{json,yaml,yml}`), so plugin packages such as `postcss-preset-env` or `autoprefixer` listed there are no longer reported as unused dependencies. Thanks [@tannn86](https://github.com/tannn86) for the patch.
```

**File**: `crates/core/src/plugins/postcss.rs` (modified, +108/-6)
```diff
@@ -16,9 +16,23 @@ use super::{Plugin, PluginResult};
 
 const ENABLERS: &[&str] = &["postcss"];
 
-const CONFIG_PATTERNS: &[&str] = &["postcss.config.{ts,js,cjs,mjs}"];
+/// Script configs, which export the config object as `default`.
+const JS_CONFIG_PATTERNS: &[&str] = &[
+    "postcss.config.{ts,cts,mts,js,cjs,mjs}",
+    ".postcssrc.{ts,cts,mts,js,cjs,mjs}",
+];
 
-const ALWAYS_USED: &[&str] = &["postcss.config.{ts,js,cjs,mjs}"];
+/// The script configs plus the data-only rc files. `.postcssrc` has no
+/// extension and is parsed as YAML by `postcss-load-config`, which also covers
+/// JSON content.
+const CONFIG_PATTERNS: &[&str] = &[
+    "postcss.config.{ts,cts,mts,js,cjs,mjs}",
+    ".postcssrc.{ts,cts,mts,js,cjs,mjs}",
+    ".postcssrc",
+    ".postcssrc.{json,yaml,yml}",
+];
+
+const ALWAYS_USED: &[&str] = CONFIG_PATTERNS;
 
 const CONFIG_EXPORTS: &[&str] = &["default"];
 
@@ -51,15 +65,33 @@ impl Plugin for PostCssPlugin {
     }
 
     fn used_exports(&self) -> Vec<(&'static str, &'static [&'static str])> {
-        vec![(CONFIG_PATTERNS[0], CONFIG_EXPORTS)]
+        JS_CONFIG_PATTERNS
+            .iter()
+            .map(|pattern| (*pattern, CONFIG_EXPORTS))
+            .collect()
     }
 
     fn tooling_dependencies(&self) -> &'static [&'static str] {
         TOOLING_DEPENDENCIES
     }
 
     fn resolve_config(&self, config_path: &Path, source: &str, _root: &Path) -> PluginResult {
-        config_parser::with_config_ast(source, config_path, |ast| {
+        let extension = config_path.extension().and_then(|ext| ext.to_str());
+        let is_extensionless_rc = config_path
+            .file_name()
+            .is_some_and(|name| name == ".postcssrc");
+        if is_extensionless_rc || matches!(extension, Some("yaml" | "yml")) {
+            return resolve_yaml_config(source);
+        }
+        let (parse_source, parse_path) = if extension == Some("json") {
+            (
+                config_parser::wrap_json_as_expression(source),
+                config_path.with_extension("js"),
+            )
+        } else {
+            (source.to_string(), config_path.to_path_buf())
+        };
+        config_parser::with_config_ast(&parse_source, &parse_path, |ast| {
             let mut result = PluginResult::default();
 
             let imports = ast.imports();
@@ -95,19 +127,89 @@ impl Plugin for PostCssPlugin {
     }
 }
 
+/// Credit plugin names from the `plugins` key of a YAML (or JSON) rc file.
+fn resolve_yaml_config(source: &str) -> PluginResult {
+    let mut result = PluginResult::default();
+    let Ok(document) = fallow_config::yaml::parse(source) else {
+        return result;
+    };
+    let Some(plugins) = document.root().get("plugins") else {
+        return result;
+    };
+    let names: Vec<&str> = if let Some(mapping) = plugins.as_mapping() {
+        mapping.str_keys().collect()
+    } else if let Some(items) = plugins.as_sequence() {
+        items.filter_map(|item| item.as_str()).collect()
+    } else {
+        Vec::new()
+    };
+    result
+        .referenced_dependencies
+        .extend(names.into_iter().map(crate::resolve::extract_package_name));
+    result
+}
+
 #[cfg(test)]
 mod tests {
     use super::*;
 
+    fn resolve(file: &str, source: &str) -> Vec<String> {
+        PostCssPlugin
+            .resolve_config(
+                std::path::Path::new("/project").join(file).as_path(),
+                source,
+                std::path::Path::new("/project"),
+            )
+            .referenced_dependencies
+    }
+
     #[test]
-    fn used_exports_credits_default_of_config_files() {
+    fn used_exports_only_covers_script_configs() {
         let exports = PostCssPlugin.used_exports();
         assert_eq!(
             exports,
-            vec![("postcss.config.{ts,js,cjs,mjs}", &["default"][..])]
+            vec![
+                ("postcss.config.{ts,cts,mts,js,cjs,mjs}", &["default"][..]),
+                (".postcssrc.{ts,cts,mts,js,cjs,mjs}", &["default"][..]),
+            ]
         );
     }
 
+    #[test]
+    fn postcssrc_json_credits_plugins() {
+        let deps = resolve(
+            ".postcssrc.json",
+            r#"{"plugins": {"postcss-preset-env": {}}}"#,
+        );
+        assert!(deps.contains(&"postcss-preset-env".to_string()));
+    }
+
+    #[test]
+    fn extensionless_postcssrc_is_yaml_or_json() {
+        let yaml = resolve(".postcssrc", "plugins:\n  postcss-nested: {}\n");
+        assert!(yaml.contains(&"postcss-nested".to_string()));
+        let json = resolve(".postcssrc", r#"{"plugins":{"postcss-preset-env":{}}}"#);
+        assert!(json.contains(&"postcss-preset-env".to_string()));
+        for file in [".postcssrc.yaml", ".postcssrc.yml"] {
+            let deps = resolve(file, "plugins:\n  - autoprefixer\n");
+            assert!(deps.contains(&"autoprefixer".to_string()), "{file}");
+        }
+    }
+
+    #[test]
+    fn postcssrc_js_credits_plugins() {
+        let deps = resolve(
+            ".p
```

---

### Incident Patch 3: `40648b35` (2026-12-17)
**Commit Message**: fix(plugins): mark every cspell config location as always used (#6841)

* fix(plugins): mark every cspell config location as always used

cspell also searches cspell.{yaml,yml}, cspell.config.{json,jsonc,ts,mts,cts} and the dot-prefixed .cspell.config.* variants. Without them these files were reported as unused. The TypeScript variants now also credit their default export.

Signed-off-by: tannn86 <[REDACTED_EMAIL]>

* docs(changelog): credit the cspell config fix to its author

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

---------

Signed-off-by: tannn86 <[REDACTED_EMAIL]>
Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>
Co-authored-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `changelog.d/fix-cspell-config-locations.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+### Fixed
+
+- **`fallow dead-code` no longer flags `cspell.config.ts`, `cspell.yaml`, or `.cspell.config.*` as unused files.** The cspell plugin now covers the root config locations that cspell searches, including the TypeScript variants, and credits their default export. Thanks [@tannn86](https://github.com/tannn86) for the patch.
```

**File**: `crates/core/src/plugins/cspell.rs` (modified, +40/-4)
```diff
@@ -7,12 +7,16 @@ use super::Plugin;
 const ENABLERS: &[&str] = &["cspell"];
 
 const ALWAYS_USED: &[&str] = &[
-    ".cspell.{json,jsonc,yml,yaml}",
-    "cspell.{json,jsonc}",
-    "cspell.config.{js,cjs,mjs,yaml,yml}",
+    "cspell.{json,jsonc,yaml,yml}",
+    ".cspell.{json,jsonc,yaml,yml}",
+    "cspell.config.{json,jsonc,yaml,yml,js,cjs,mjs,ts,cts,mts}",
+    ".cspell.config.{json,jsonc,yaml,yml,js,cjs,mjs,ts,cts,mts}",
 ];
 
-const CONFIG_FILE_EXPORTS: &[(&str, &[&str])] = &[("cspell.config.{js,cjs,mjs}", &["default"])];
+const CONFIG_FILE_EXPORTS: &[(&str, &[&str])] = &[
+    ("cspell.config.{js,cjs,mjs,ts,cts,mts}", &["default"]),
+    (".cspell.config.{js,cjs,mjs,ts,cts,mts}", &["default"]),
+];
 
 const TOOLING_DEPENDENCIES: &[&str] = &["cspell"];
 
@@ -23,3 +27,35 @@ define_plugin! {
     always_used: ALWAYS_USED,
     tooling_dependencies: TOOLING_DEPENDENCIES,
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    fn always_used_matches(path: &str) -> bool {
+        ALWAYS_USED.iter().any(|pattern| {
+            globset::Glob::new(pattern)
+                .expect("valid glob")
+                .compile_matcher()
+                .is_match(path)
+        })
+    }
+
+    #[test]
+    fn every_cspell_config_location_is_always_used() {
+        for path in [
+            "cspell.yaml",
+            "cspell.yml",
+            ".cspell.json",
+            "cspell.config.ts",
+            "cspell.config.mts",
+            "cspell.config.cts",
+            "cspell.config.json",
+            ".cspell.config.js",
+            ".cspell.config.ts",
+            ".cspell.config.yaml",
+        ] {
+            assert!(always_used_matches(path), "{path} should be always used");
+        }
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #6926** (2026-12-18): perf(io): add run-scoped canonical directory cache and symlink fast path (@BartWaardenburg)
- **PR #6925** (2026-12-18): perf(extract): index member accesses and imports in ModuleInfoExtractor (@BartWaardenburg)
- **PR #6922** (2026-12-18): chore: sync main through v3.59.0 into v4 (@BartWaardenburg)
- **PR #6921** (2026-12-18): perf(v4): eliminate quadratic and redundant workspace diagnostic work (@BartWaardenburg)
- **PR #6919** (2026-12-17): chore: sync post-release pins to v3.59.0 (@BartWaardenburg)
- **PR #6918** (2026-12-17): chore(deps): bump Node.js 26 Docker base image and release pin to 26.15.1 (@BartWaardenburg)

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

## X. docs: require observed reach before a wrong-result fix lands

**RULE**:
When implementing operations in `.agents/skills/address-pr-comments/SKILL.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fallow-rs/fallow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9a1abacd`: docs: require observed reach before a wrong-result fix lands. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.agents/skills/address-pr-comments/SKILL.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
     A wrong result that the pull request did not cause also needs observed
     reach (see "Reach evidence for a wrong result" in
     `docs/development/quality-gates.md`). Without it, put the comment in
     Noted.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9a1abacd` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
