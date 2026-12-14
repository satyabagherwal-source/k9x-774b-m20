# Domain G — Architecture Intelligence: Architecture Intelligence: fallow-rs-fallow-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fallow-rs-fallow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T23:10:11.306Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fallow-rs-fallow-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fallow-rs-fallow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T23:10:11.306Z`  
> **Learning ID**: `LEARN-EVO-fallow-rs-fallow-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fallow-rs-fallow-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fallow-rs-fallow-learnings.md`  
> **Source**: github ([https://github.com/fallow-rs/fallow](https://github.com/fallow-rs/fallow))  
> **Source Version**: `87e7788b`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T23:09:14.219Z  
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
> **Harvest Timestamp**: 2026-12-14T23:09:14.072Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `fallow-rs/fallow`
- **Description**: Keep TypeScript and JavaScript codebases clean without reading every line. Catches dead code, duplication, architecture rule violations, import cycles, complexity hotspots, styling drift, and weak tests. Gates PRs and guides coding agents.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5511 stars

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
- **Issue #6444** (2026-12-14): **Vue: a type used only in a template slot-props annotation is reported as unused-type**
  *Symptoms*: ### What happened?  A .vue component imports a type and uses it only to annotate slot props in its template: <template #item="{ item }: { item: Row }">. Fallow does not credit that use, so the import type looks unused and unused-type reports the type's export in its source file.  The export is required: without it, vue-tsc fails with TS2459: Module '"./rows"' declares 'Row' locally, but it is not exported. Removing the export, as the finding suggests, breaks the type-check.  The same import is credited when the type also appears in <script setup>, so the gap is the type annotation on a slot's props in the template. The v-slot:item="{ item }: { item: Row }" spelling behaves the same.  Reproduces on 3.45.0, 3.50.0 and 3.58.0. Since 3.50.0, unused-type also reports a type that only the signature of another export in its own file uses, so projects that type slot props this way now see more of these findings.  _Found and raised bug with help from Claude 19.9903.1 (f254c3) with Opus 5.5_  ### Reproduction  `package.json`  ```json {   "name": "fallow-vue-slot-repro",   "private": true,   "type": "module",   "scripts": { "typecheck": "vue-tsc --noEmit" },   "dependencies": { "vue": "^3.5.0" },   "devDependencies": { "typescript": "^5.9.0", "vue-tsc": "^3.0.0" } } ```  `tsconfig.json`  ```json {   "compilerOptions": {     "target": "ESNext",     "module": "ESNext",     "moduleResolution": "Bundler",     "strict": true,     "noEmit": true,     "jsx": "preserve"   },   "include": ["src/

- **Issue #6398** (2026-12-14): **unused-protected-class-members: credit protected members referenced in Angular templates**
  *Symptoms*: ## Problem  `unused-protected-class-members` reports `protected` class methods and properties that an Angular component template calls. Angular supports binding `protected` class members directly in component templates.  ## Measured evidence  Measured on `ghostfolio` (`9cad9e102795`) with Fallow `3.58.0` (see `benchmarks/rule-precision-summary.md`):  - `unused-protected-class-member`: 0 of 1 sampled finding was real (0% precision). - The finding flagged `defaultDateFormat()`, which the component Angular template calls to format each day title.  ## Expected behavior  Credit `protected` class members matched by Angular template extraction the same way public template-bound members are credited, and re-measure the row in `benchmarks/rule-precision.json`.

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

### Incident Patch 1: `5368daf3` (2026-12-14)
**Commit Message**: fix(security): do not flag js-yaml v4 load() without unsafe schema (#6420)

* fix(security): do not flag js-yaml v4 load() without unsafe schema

Signed-off-by: remorser58 <[REDACTED_EMAIL]>

* refactor(security): satisfy cargo-fallow structure, complexity, and visibility gates

Signed-off-by: remorser58 <[REDACTED_EMAIL]>

* fix(security): preserve workspace v3 js-yaml specs and avoid idle yaml call_options

Return an explicit non-v4 verdict when a workspace declares a non-v4 js-yaml spec instead of falling back to the root version.

Guard argument-array option attachment to spawn callees, remove function-pointer plumbing between visit_impl_security_sinks and visit_impl_security_sinks_yaml, and skip allocating call_options for yaml load calls without a schema key.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

---------

Signed-off-by: remorser58 <[REDACTED_EMAIL]>
Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>
Co-authored-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `benchmarks/rule-precision-summary.md` (modified, +0/-2)
```diff
@@ -73,7 +73,6 @@ Reviews is the count of independent reviews; the percentage is how often the fir
 | `security` | `secret-pii-log` | 30 | 30 | 9 | 21 | 0 | 30% (7 to 64) | 3 (43% agree) | 3.57.0, 2026-12-12 |
 | `security` | `sql-injection` | 25 | 25 | 0 | 25 | 0 | 0% (0 to 14) | 3 (96% agree) | 3.57.0, 2026-12-12 |
 | `security` | `ssrf` | 46 | 46 | 3 | 43 | 0 | 7% (0 to 39) | 3 (96% agree) | 3.57.0, 2026-12-12 |
-| `security` | `unsafe-deserialization` | 2 | 2 | 0 | 2 | 0 | 0% (0 to 84) | 1 | 3.58.0, 2026-12-13 |
 | `security` | `weak-crypto` | 7 | 7 | 7 | 0 | 0 | 100% (59 to 100) | 2 (100% agree) | 3.57.0, 2026-12-12 |
 
 ## Noise classes
@@ -119,7 +118,6 @@ Reviews is the count of independent reviews; the percentage is how often the fir
 - `secret-pii-log`: identifier and metadata only (15), disabled logging branch (1), internal job identifier (1), missing error fallback plugin (1), navigation preload disabled (1), organisation domain only (1), unmounted middleware (1)
 - `sql-injection`: fixed SQL fragments (20), bounded integer SQL fragment (2), trusted database metadata (2), trusted operator configuration (1)
 - `ssrf`: trusted destination (28), browser-only request (13), non-URL argument (2)
-- `unsafe-deserialization`: safe default schema in js-yaml 4 (2)
 
 ## Corpus
 
```

**File**: `benchmarks/rule-precision.json` (modified, +0/-27)
```diff
@@ -2669,33 +2669,6 @@
         }
       ]
     },
-    {
-      "rule": "unsafe-deserialization",
-      "command": "security",
-      "args": [],
-      "fallow_version": "3.58.0",
-      "reviewed_on": "2026-12-13",
-      "sample_size": 30,
-      "reviews": 1,
-      "agreement_percent": null,
-      "projects": [
-        {
-          "project": "hoppscotch",
-          "commit": "6177eae1875ea4cc8fc46604d65bf85478912d85",
-          "findings": 2,
-          "sampled": 2,
-          "real": 0,
-          "noise": 2,
-          "unsure": 0
-        }
-      ],
-      "noise_classes": [
-        {
-          "class": "safe default schema in js-yaml 4",
-          "count": 2
-        }
-      ]
-    },
     {
       "rule": "weak-crypto",
       "command": "security",
```

**File**: `changelog.d/fix-js-yaml-v4-load.md` (added, +6/-0)
```diff
@@ -0,0 +1,6 @@
+### Fixed
+
+- **Do not flag `js-yaml` v4 `load()` / `loadAll()` without an unsafe `schema` option.**
+  `fallow security` now resolves the project or workspace `js-yaml` major version from installed `node_modules`, `package.json`, or `pnpm-workspace.yaml` catalogs, and skips `unsafe-deserialization` on `js-yaml` >= 4 unless an explicit non-safe `schema` option is passed.
+  `js-yaml` 3.x calls with an explicit safe schema (`SAFE_SCHEMA`, `FAILSAFE_SCHEMA`, `JSON_SCHEMA`, `CORE_SCHEMA`) are also excluded, and `CACHE_VERSION` is bumped from 544 to 545.
+  (Closes [#6397](https://github.com/fallow-rs/fallow/issues/6397))
```

**File**: `crates/core/src/analyze/mod.rs` (modified, +22/-53)
```diff
@@ -174,6 +174,7 @@ struct SecurityDetectionContext<'a, 'm> {
     modules: &'a [ModuleInfo],
     resolved_modules: &'a [ResolvedModule],
     config: &'a ResolvedConfig,
+    workspaces: &'a [fallow_config::WorkspaceInfo],
     suppressions: &'a crate::suppress::SuppressionContext<'m>,
     line_offsets_by_file: &'a LineOffsetsMap<'m>,
     declared_deps: &'a FxHashSet<String>,
@@ -768,23 +769,26 @@ fn populate_post_detection_findings(input: &mut PostDetectionInput<'_, '_>) {
 }
 
 fn populate_configured_security_findings(input: &mut PostDetectionInput<'_, '_>) {
-    let receivers = &input.config.security.request_receivers;
-    let request_receivers: FxHashSet<String> = receivers.iter().cloned().collect();
-
-    populate_security_findings(
-        &SecurityDetectionContext {
-            graph: input.graph,
-            modules: input.modules,
-            resolved_modules: input.resolved_modules,
-            config: input.config,
-            suppressions: input.suppressions,
-            line_offsets_by_file: input.line_offsets_by_file,
-            declared_deps: input.declared_deps,
-            request_receivers: &request_receivers,
-            plugin_result: input.plugin_result,
-        },
-        input.results,
-    );
+    let request_receivers: FxHashSet<String> = input
+        .config
+        .security
+        .request_receivers
+        .iter()
+        .cloned()
+        .collect();
+    let ctx = SecurityDetectionContext {
+        graph: input.graph,
+        modules: input.modules,
+        resolved_modules: input.resolved_modules,
+        config: input.config,
+        workspaces: input.workspaces,
+        suppressions: input.suppressions,
+        line_offsets_by_file: input.line_offsets_by_file,
+        declared_deps: input.declared_deps,
+        request_receivers: &request_receivers,
+        plugin_result: input.plugin_result,
+    };
+    populate_security_findings(&ctx, input.results);
 }
 
 fn populate_package_and_framework_findings(input: &mut PostDetectionInput<'_, '_>) {
@@ -1717,7 +1721,7 @@ fn populate_security_findings(
     }
 
     if ctx.config.rules.security_sink != Severity::Off {
-        populate_tainted_sink_findings(ctx, results);
+        security::populate_tainted_sink_findings(ctx, results);
     }
 
     fallow_security::retain_enabled_security_findings(&mut results.security_findings, ctx.config);
@@ -1727,41 +1731,6 @@ fn populate_security_findings(
     }
 }
 
-fn populate_tainted_sink_findings(
-    ctx: &SecurityDetectionContext<'_, '_>,
-    results: &mut AnalysisResults,
-) {
-    let filter = security::CategoryFilter::from_categories(ctx.config.security.categories.as_ref());
-    let client_modules =
-        security::react_router_client_modules(ctx.graph, &ctx.config.root, ctx.plugin_result);
-    let sink_context = security::TaintedSinkContext {
-        category_filter: &filter,
-        request_receivers: ctx.request_receivers,
-        root: &ctx.config.root,
-        client_modules: &client_modules,
-    };
-    let (sink_findings, sink_stats) = security::find_tainted_sinks(
-        ctx.graph,
-        ctx.modules,
-        ctx.suppressions,
-        ctx.line_offsets_by_file,
-        ctx.declared_deps,
-        &sink_context,
-    );
-    results.security_findings.extend(sink_findings);
-    results.security_unresolved_callee_sites = sink_stats.sinks_skipped_dynamic_callee;
-    results.security_unresolved_callee_diagnostics = sink_stats.unresolved_callee_diagnostics;
-    results.suppressed_security_findings = sink_stats.suppressed_findings;
-    security::find_hardcoded_secret_candidates(
-        ctx.graph,
-        ctx.modules,
-        ctx.suppressions,
-        ctx.line_offsets_by_file,
-        &sink_context,
-        results,
-    );
-}
-
 fn annotate_security_findings(
     ctx: &SecurityDetectionContext<'_, '_>,
     results: &mut AnalysisResults,
```

**File**: `crates/core/src/analyze/policy/banned_deps.rs` (modified, +1/-1)
```diff
@@ -77,7 +77,7 @@ pub(super) fn collect_banned_dependencies(
 /// Load `pnpm-workspace.yaml` or root `package.json` catalog definitions
 /// through the bounded project-root readers so `catalog:` references pointing
 /// at `npm:<banned>` aliases are detected safely.
-fn load_root_catalogs(root: &Path) -> Option<PnpmCatalogData> {
+pub(in crate::analyze) fn load_root_catalogs(root: &Path) -> Option<PnpmCatalogData> {
     match fallow_types::read_guard::read_to_string_inside(
         root,
         Path::new("pnpm-workspace.yaml"),
```

**File**: `crates/core/src/analyze/policy/mod.rs` (modified, +1/-0)
```diff
@@ -1,4 +1,5 @@
 mod banned_deps;
+pub(in crate::analyze) use banned_deps::load_root_catalogs;
 mod gdp;
 mod proof_forging;
 mod prover_leaks;
```

**File**: `crates/core/src/analyze/security/js_yaml.rs` (added, +374/-0)
```diff
@@ -0,0 +1,374 @@
+//! Version and schema gating for `js-yaml` `load()` / `loadAll()` sinks (issue #6397).
+//!
+//! `js-yaml` 4.0.0 switched `load()` / `loadAll()`'s default schema to
+//! `DEFAULT_SCHEMA`, which is JSON/YAML-safe and does not execute embedded JS
+//! types (`!!js/function`, etc.). Unadorned `load(input)` / `loadAll(input)`
+//! calls in projects resolved or declared at `js-yaml >= 4` are therefore not
+//! unsafe-deserialization candidates unless an explicit custom/unsafe `schema`
+//! option is passed.
+
+use std::path::{Path, PathBuf};
+
+use fallow_config::{PackageJson, PnpmCatalogData, WorkspaceInfo};
+use fallow_security::Matcher;
+use fallow_types::extract::{SinkCallOptions, SinkLiteralValue, SinkSite};
+
+use super::super::policy::load_root_catalogs;
+
+const JS_YAML_PKG: &str = "js-yaml";
+const UNSAFE_DESERIALIZATION_ID: &str = "unsafe-deserialization";
+
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+enum SpecV4Status {
+    /// Every alternative in the spec guarantees `js-yaml >= 4.0.0`.
+    V4,
+    /// The spec explicitly allows a version `< 4.0.0` (or a non-semver target).
+    NotV4,
+    /// Unpinned wildcard/protocol (`*`, `latest`, `workspace:*`, unresolved `catalog:`).
+    Ambiguous,
+}
+
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+enum ComparatorOp {
+    Lt,
+    Lte,
+    Gte,
+    Gt,
+    Caret,
+    Tilde,
+    Exact,
+}
+
+/// Pre-resolved `js-yaml` major-version guarantees (`>= 4`) for the root
+/// project and each workspace package directory.
+pub(super) struct JsYamlVersionResolver {
+    root_is_v4: bool,
+    workspace_v4: Vec<(PathBuf, Option<bool>)>,
+}
+
+impl JsYamlVersionResolver {
+    pub(super) fn load(root: &Path, workspaces: &[WorkspaceInfo]) -> Self {
+        let catalogs = load_root_catalogs(root);
+        let root_installed = installed_js_yaml_is_v4(root);
+        let root_is_v4 = root_installed
+            .or_else(|| {
+                manifest_js_yaml_status(root, catalogs.as_ref())
+                    .map(|status| status == SpecV4Status::V4)
+            })
+            .unwrap_or(false);
+
+        let workspace_v4 = workspaces
+            .iter()
+            .filter(|ws| ws.root != root)
+            .map(|ws| {
+                let is_v4 = installed_js_yaml_is_v4(&ws.root).or_else(|| {
+                    manifest_js_yaml_status(&ws.root, catalogs.as_ref()).and_then(|status| {
+                        match status {
+                            SpecV4Status::V4 => Some(true),
+                            SpecV4Status::NotV4 => Some(false),
+                            SpecV4Status::Ambiguous => None,
+                        }
+                    })
+                });
+                (ws.root.clone(), is_v4)
+            })
+            .collect();
+
+        Self {
+            root_is_v4,
+            workspace_v4,
+        }
+    }
+
+    pub(super) fn module_uses_v4(&self, module_path: &Path) -> bool {
+        let best_workspace = self
+            .workspace_v4
+            .iter()
+            .filter(|(ws_root, _)| module_path.starts_with(ws_root))
+            .max_by_key(|(ws_root, _)| ws_root.components().count());
+        best_workspace
+            .and_then(|(_, flag)| *flag)
+            .unwrap_or(self.root_is_v4)
+    }
+}
+
+fn manifest_js_yaml_status(dir: &Path, catalogs: Option<&PnpmCatalogData>) -> Option<SpecV4Status> {
+    let raw_spec = declared_js_yaml_spec(dir)?;
+    let spec = resolve_catalog_spec(raw_spec.as_str(), catalogs);
+    Some(classify_js_yaml_spec(spec))
+}
+
+fn resolve_catalog_spec<'a>(spec: &'a str, catalogs: Option<&'a PnpmCatalogData>) -> &'a str {
+    catalogs
+        .and_then(|data| data.resolve_reference(JS_YAML_PKG, spec))
+        .unwrap_or(spec)
+}
+
+fn installed_js_yaml_is_v4(dir: &Path) -> Option<bool> {
+    let pkg = fallow_config::load_dir_package_json(&dir.join("node_modules").join(JS_YAML_PKG))?;
+    pkg.version.as_deref().map(version_guarantees_js_yaml_v4)
+}
+
+fn declared_js_yaml_spec(dir: &Path) -> Option<String> {
+    let pkg = fallow_config::load_dir_package_json(dir)?;
+    first_dependency_spec(&pkg, JS_YAML_PKG)
+}
+
+fn first_dependency_spec(pkg: &PackageJson, name: &str) -> Option<String> {
+    [
+        &pkg.dependencies,
+        &pkg.dev_dependencies,
+        &pkg.optional_dependencies,
+        &pkg.peer_dependencies,
+    ]
+    .into_iter()
+    .flatten()
+    .find_map(|map| map.get(name).cloned())
+}
+
+fn classify_js_yaml_spec(spec: &str) -> SpecV4Status {
+    let trimmed = spec.trim();
+    if is_ambiguous_spec(trimmed) {
+        return SpecV4Status::Ambiguous;
+    }
+    if version_guarantees_js_yaml_v4(trimmed) {
+        SpecV4Status::V4
+    } else {
+        SpecV4Status::NotV4
+    }
+}
+
+fn is_ambiguous_spec(trimmed: &str) -> bool {
+    if trimmed.is_empty() || matches!(trimmed, "*" | "x" | "X") {
+        return true;
+    }
+    let lower = trimmed.to_ascii_lowercase();
+    matches!(lower.as_str(), "latest" | "next"
```

**File**: `crates/core/src/analyze/security/mod.rs` (modified, +41/-3)
```diff
@@ -71,19 +71,20 @@ mod browser_only;
 mod export_reads;
 mod framework_roots;
 mod hardcoded_secret;
+mod js_yaml;
 mod rank;
 mod route_module_split;
 mod tainted_sink;
 
 use export_reads::{ConeImports, ReadReach};
-pub use framework_roots::react_router_client_modules;
+use framework_roots::react_router_client_modules;
 use framework_roots::{ClientRootKind, FrameworkClientRoots};
-pub use hardcoded_secret::find_hardcoded_secret_candidates;
+use hardcoded_secret::find_hardcoded_secret_candidates;
 pub use rank::{
     SecurityRankingInput, annotate_dead_code_cross_links, boundary_crossings_by_file,
     rank_security_findings, reportable_dead_code_for_cross_links,
 };
-pub use tainted_sink::{CategoryFilter, TaintedSinkContext, find_tainted_sinks};
+use tainted_sink::{CategoryFilter, TaintedSinkContext, find_tainted_sinks};
 
 /// Segment-aware callee pattern matcher, re-exported for the boundary
 /// forbidden-call detector (`analyze::boundary_calls`).
@@ -211,6 +212,43 @@ pub struct LeakScanStats {
     pub client_roots: usize,
 }
 
+pub(super) fn populate_tainted_sink_findings(
+    ctx: &super::SecurityDetectionContext<'_, '_>,
+    results: &mut crate::results::AnalysisResults,
+) {
+    let (filter, client_modules) = (
+        CategoryFilter::from_categories(ctx.config.security.categories.as_ref()),
+        react_router_client_modules(ctx.graph, &ctx.config.root, ctx.plugin_result),
+    );
+    let sink_context = TaintedSinkContext {
+        category_filter: &filter,
+        request_receivers: ctx.request_receivers,
+        root: &ctx.config.root,
+        workspaces: ctx.workspaces,
+        client_modules: &client_modules,
+    };
+    let (sink_findings, sink_stats) = find_tainted_sinks(
+        ctx.graph,
+        ctx.modules,
+        ctx.suppressions,
+        ctx.line_offsets_by_file,
+        ctx.declared_deps,
+        &sink_context,
+    );
+    results.security_findings.extend(sink_findings);
+    results.security_unresolved_callee_sites = sink_stats.sinks_skipped_dynamic_callee;
+    results.security_unresolved_callee_diagnostics = sink_stats.unresolved_callee_diagnostics;
+    results.suppressed_security_findings = sink_stats.suppressed_findings;
+    find_hardcoded_secret_candidates(
+        ctx.graph,
+        ctx.modules,
+        ctx.suppressions,
+        ctx.line_offsets_by_file,
+        &sink_context,
+        results,
+    );
+}
+
 /// Run the security MVP rules over the graph. Returns the findings plus the
 /// blind-spot stats. Callers gate this on the `security_client_server_leak`
 /// rule severity; it never runs under bare `fallow` or the `audit` gate.
```

---

### Incident Patch 2: `ed21997f` (2026-12-14)
**Commit Message**: fix(fuzz): iterate Arc<[u32]> line_offsets in fuzz_extract (#6433)

Dereference ModuleInfo::line_offsets when checking character boundaries in fuzz_extract after the Arc<[u32]> storage change in #6423.

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `fuzz/fuzz_targets/fuzz_extract.rs` (modified, +1/-1)
```diff
@@ -69,7 +69,7 @@ fn assert_char_boundaries(source: &str, info: &ModuleInfo) {
             "the {kind} span {start}..{end} is not on a character boundary"
         );
     }
-    for &offset in &info.line_offsets {
+    for &offset in &*info.line_offsets {
         assert!(
             source.is_char_boundary(offset as usize),
             "the line offset {offset} is not on a character boundary"
```

---

### Incident Patch 3: `87e7788b` (2026-12-14)
**Commit Message**: fix: keep CI defaults on v3 and migrate duplication baselines for v4 (#6485)

* chore: prepare the v3 CI and baseline updates

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

* fix: keep CI defaults on v3 and migrate duplication baselines for v4

Use ^3 when no version input or project dependency selects the CLI.
Keep explicit versions and catalog entries.

Write the effective normalization flags and omit near from the saved
settings. The v4 reader compares each field with the active settings.

Refs #6408

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

---------

Signed-off-by: Bart Waardenburg <[REDACTED_EMAIL]>

**File**: `action.yml` (modified, +1/-1)
```diff
@@ -64,7 +64,7 @@ inputs:
     required: false
     default: 'false'
   version:
-    description: 'Fallow version override. When omitted, the action uses the project package.json fallow dependency spec if present, otherwise latest. A catalog: or catalog:<name> spec resolves to the fallow entry of that catalog in pnpm-workspace.yaml or in the Bun workspace root package.json. The action ref (uses: fallow-rs/fallow@...) and this CLI version are independent; see the README pull-request section (https://github.com/fallow-rs/fallow#in-pull-requests) for the resolution order. Pin a current fallow version so Ed25519 + SHA-256 binary verification can run.'
+    description: 'Fallow version override. When omitted, the action uses the project package.json fallow dependency spec if available. The default range is ^3. A catalog: or catalog:<name> spec resolves to the fallow entry of that catalog in pnpm-workspace.yaml or in the Bun workspace root package.json. The action ref (uses: fallow-rs/fallow@...) and this CLI version are independent; see the README pull-request section (https://github.com/fallow-rs/fallow#in-pull-requests) for the resolution order. Pin a current fallow version so Ed25519 + SHA-256 binary verification can run.'
     required: false
     default: ''
   args:
```

**File**: `action/scripts/install.sh` (modified, +4/-11)
```diff
@@ -308,20 +308,20 @@ requested_version="$(trim "${FALLOW_VERSION:-}")"
 root="${INPUT_ROOT:-.}"
 project_spec="$(project_fallow_spec "$root" 2>/dev/null || true)"
 project_spec="$(trim "$project_spec")"
-install_spec=""
+install_spec="^3"
 
 # version_source records WHERE the resolved CLI version came from, so a later
 # verification failure can name the knob to turn (the CLI version is distinct
 # from the Action ref, the exact confusion behind #944).
-version_source=""
+version_source="the default v3 range"
 
 if [ -n "$requested_version" ]; then
   install_spec="$requested_version"
   version_source="the action 'version' input"
   echo "::notice::Using fallow version from action input: $(escape_command_data "$install_spec")"
 elif [[ "$project_spec" =~ ^catalog:(.*)$ ]]; then
   # pnpm and Bun replace a catalog spec with the catalog entry, so the action
-  # installs that entry. A move to latest skips the pin and the release-age gate.
+  # installs that entry. The default range can bypass the pin and the release-age gate.
   catalog_name="$(trim "${BASH_REMATCH[1]}")"
   catalog_name="${catalog_name:-default}"
   catalog_spec="$(catalog_fallow_spec "$root" "$catalog_name" 2>/dev/null || true)"
@@ -331,9 +331,7 @@ elif [[ "$project_spec" =~ ^catalog:(.*)$ ]]; then
     version_source="the fallow entry of the catalog '${catalog_name}'"
     echo "::notice::Using fallow version from $(escape_command_data "catalog '${catalog_name}': ${install_spec}")"
   else
-    echo "::warning::Cannot resolve the fallow package.json spec '$(escape_command_data "$project_spec")' from the catalog '$(escape_command_data "$catalog_name")' in pnpm-workspace.yaml or the workspace root package.json. Set the action 'version' input to pin fallow. The action installs the latest release."
-    install_spec="latest"
-    version_source="the latest published release"
+    echo "::warning::Cannot resolve the fallow package.json spec '$(escape_command_data "$project_spec")' from the catalog '$(escape_command_data "$catalog_name")' in pnpm-workspace.yaml or the workspace root package.json. Set the action 'version' input to pin fallow. The action uses the default range ${install_spec}."
   fi
 elif [ -n "$project_spec" ]; then
   if is_safe_version_spec "$project_spec"; then
@@ -342,12 +340,7 @@ elif [ -n "$project_spec" ]; then
     echo "::notice::Using fallow version from $(escape_command_data "${root}/package.json: ${install_spec}")"
   else
     echo "::warning::Ignoring unsupported fallow package.json spec '$(escape_command_data "$project_spec")'. Use a semver version or range, or set the action 'version' input explicitly."
-    install_spec="latest"
-    version_source="the latest published release"
   fi
-else
-  install_spec="latest"
-  version_source="the latest published release"
 fi
 
 if ! is_safe_version_spec "$install_spec"; then
```

**File**: `action/tests/run.sh` (modified, +4/-3)
```diff
@@ -281,13 +281,14 @@ assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow@2.52.0 -
 OUT=$(INPUT_ROOT="$INSTALL_TMP/pinned" FALLOW_VERSION="latest" FALLOW_INSTALL_DRY_RUN=true bash "$DIR/../scripts/install.sh" 2>&1)
 assert_contains "$OUT" "Using fallow version from action input: latest" "install: explicit version wins"
 assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow" "install: explicit latest installs latest"
+assert_not_contains "$OUT" "fallow@" "install: explicit latest bypasses the v3 default"
 
 OUT=$(INPUT_ROOT="$INSTALL_TMP/unsafe" FALLOW_VERSION="" FALLOW_INSTALL_DRY_RUN=true bash "$DIR/../scripts/install.sh" 2>&1)
 assert_contains "$OUT" "Ignoring unsupported fallow package.json spec" "install: warns on unsupported package spec"
-assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow" "install: unsupported package spec falls back to latest"
+assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow@^3" "install: unsupported package spec selects v3"
 
 OUT=$(INPUT_ROOT="$INSTALL_TMP/empty" FALLOW_VERSION="" FALLOW_INSTALL_DRY_RUN=true bash "$DIR/../scripts/install.sh" 2>&1)
-assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow" "install: no package spec falls back to latest"
+assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow@^3" "install: no package spec selects v3"
 
 # A pnpm catalog spec installs the catalog entry, not the latest release.
 mkdir -p "$INSTALL_TMP/catalog-default" "$INSTALL_TMP/catalog-named/packages/app" "$INSTALL_TMP/catalog-missing"
@@ -342,7 +343,7 @@ assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow@^3.30.0"
 
 OUT=$(INPUT_ROOT="$INSTALL_TMP/catalog-missing" FALLOW_VERSION="" FALLOW_INSTALL_DRY_RUN=true bash "$DIR/../scripts/install.sh" 2>&1)
 assert_contains "$OUT" "from the catalog 'tools' in pnpm-workspace.yaml or the workspace root package.json. Set the action 'version' input" "install: warns on an unresolvable pnpm catalog"
-assert_not_contains "$OUT" "fallow@3.31.0" "install: an unresolvable named catalog does not read the default catalog"
+assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow@^3" "install: an unresolved named catalog selects v3"
 
 OUT=$(INPUT_ROOT="$INSTALL_TMP/catalog-bun/packages/app" FALLOW_VERSION="" FALLOW_INSTALL_DRY_RUN=true bash "$DIR/../scripts/install.sh" 2>&1)
 assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow@3.34.1" "install: installs a Bun catalog entry from the root package.json"
```

**File**: `action/tests/trust-boundaries.test.mjs` (modified, +2/-2)
```diff
@@ -123,7 +123,7 @@ test("analysis replays stderr of a successful run as escaped debug lines", (t) =
   assert.deepEqual(commandsOutsidePause(result.stdout + "\n" + result.stderr), []);
 });
 
-test("rejected dependency spec remains one escaped warning and falls back to latest", (t) => {
+test("rejected dependency spec remains one escaped warning and selects v3", (t) => {
   const { work, run } = fixture(t);
   writeFileSync(
     join(work, "package.json"),
@@ -136,7 +136,7 @@ test("rejected dependency spec remains one escaped warning and falls back to lat
     /::warning::Ignoring unsupported fallow package.json spec 'bad%25%0D%0A::error::injected'/,
   );
   assert.doesNotMatch(result.stdout, /^::error::injected/m);
-  assert.match(result.stdout, /^DRY RUN: npm install -g --ignore-scripts fallow$/m);
+  assert.match(result.stdout, /^DRY RUN: npm install -g --ignore-scripts fallow@\^3$/m);
 });
 
 const outputs = {
```

**File**: `changelog.d/t3-v359-prep-install-cap.md` (added, +6/-0)
```diff
@@ -0,0 +1,6 @@
+### Fixed
+
+- The v3 GitHub Action and GitLab CI template use `fallow@^3` when no
+  version input or usable project dependency selects the CLI version.
+- `fallow migrate v4` writes the duplication settings that v4 checks when
+  it loads a baseline. This prevents an exit code of 2 after migration.
```

**File**: `ci/gitlab-ci.yml` (modified, +3/-6)
```diff
@@ -99,7 +99,7 @@ variables:
   GIT_DEPTH: "0"
 
   # Core
-  FALLOW_VERSION: ""             # Empty reads package.json fallow dependency, then falls back to latest. A range or latest resolves to the installed exact version for the FALLOW_COMMENT, FALLOW_REVIEW and FALLOW_MUTATION scripts
+  FALLOW_VERSION: ""             # Empty reads package.json fallow dependency, then uses ^3. A range or latest resolves to the installed exact version for the FALLOW_COMMENT, FALLOW_REVIEW and FALLOW_MUTATION scripts
   FALLOW_SKIP_INSTALL: ""        # "true" skips `npm install -g fallow` and uses the fallow already on PATH (e.g. a pnpm-catalog pin installed by a prior `pnpm install`). Fails fast if no fallow is found. Type-aware analysis then needs `fallow-type-aware` at the same version in that install.
   FALLOW_COMMAND: ""            # Selects the command: dead-code, architecture, dupes, health, audit, security or fix. An empty value runs dead-code, dupes and health in one combined run, without audit, security or fix
   FALLOW_ROOT: "."
@@ -352,9 +352,9 @@ variables:
       root="${FALLOW_ROOT:-.}"
       project_spec="$(project_fallow_spec "$root" || true)"
       project_spec="$(trim "$project_spec")"
-      install_spec=""
+      install_spec="^3"
       # The run script names this source when the CLI is too old for a step.
-      install_source="the latest release"
+      install_source="the default v3 range"
 
       if [ -n "$requested_version" ]; then
         install_spec="$requested_version"
@@ -367,10 +367,7 @@ variables:
           echo "Using fallow version from ${root}/package.json: ${install_spec}"
         else
           echo "WARNING: Ignoring unsupported fallow package.json spec '${project_spec}'. Use a semver version or range, or set FALLOW_VERSION explicitly."
-          install_spec="latest"
         fi
-      else
-        install_spec="latest"
       fi
 
       if ! is_safe_version_spec "$install_spec"; then
```

**File**: `ci/tests/run.sh` (modified, +7/-6)
```diff
@@ -129,16 +129,17 @@ assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow@^2.52.0"
 OUT=$(run_gitlab_install "$INSTALL_TMP/pinned" "latest")
 assert_contains "$OUT" "Using fallow version from FALLOW_VERSION: latest" "install: explicit FALLOW_VERSION wins"
 assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow" "install: explicit latest installs latest"
+assert_not_contains "$OUT" "fallow@" "install: explicit latest bypasses the v3 default"
 assert_contains "$(cat /tmp/fallow-version-source)" "FALLOW_VERSION" "install: records FALLOW_VERSION as the version source"
 
 OUT=$(run_gitlab_install "$INSTALL_TMP/unsafe" "")
 assert_contains "$OUT" "Ignoring unsupported fallow package.json spec" "install: warns on unsupported package spec"
-assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow" "install: unsupported package spec falls back to latest"
-assert_contains "$(cat /tmp/fallow-version-source)" "the latest release" "install: records the latest release for an unsupported package spec"
+assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow@^3" "install: unsupported package spec selects v3"
+assert_contains "$(cat /tmp/fallow-version-source)" "the default v3 range" "install: records the default v3 range for an unsupported package spec"
 
 OUT=$(run_gitlab_install "$INSTALL_TMP/empty" "")
-assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow" "install: no package spec falls back to latest"
-assert_contains "$(cat /tmp/fallow-version-source)" "the latest release" "install: records the latest release as the version source"
+assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow@^3" "install: no package spec selects v3"
+assert_contains "$(cat /tmp/fallow-version-source)" "the default v3 range" "install: records the default v3 range as the version source"
 
 OUT=$(run_gitlab_install "$INSTALL_TMP/empty" "2.0.0 - 2.5.0")
 assert_contains "$OUT" "DRY RUN: npm install -g --ignore-scripts fallow@2.0.0 - 2.5.0" "install: supports npm hyphen ranges"
@@ -1749,7 +1750,7 @@ assert_parity() {
 assert_parity "reads pinned package.json" "$INSTALL_TMP/pinned" ""
 assert_parity "reads semver range from package.json" "$INSTALL_TMP/range" ""
 assert_parity "explicit FALLOW_VERSION=latest wins" "$INSTALL_TMP/pinned" "latest"
-assert_parity "no spec falls back to latest" "$INSTALL_TMP/empty" ""
+assert_parity "no spec selects v3" "$INSTALL_TMP/empty" ""
 assert_parity "explicit semver range is honoured" "$INSTALL_TMP/empty" "^2.52.0"
 assert_parity "explicit hyphen range is honoured" "$INSTALL_TMP/empty" "2.0.0 - 2.5.0"
 # And on every shape the validator must reject. If the two implementations
@@ -1763,7 +1764,7 @@ assert_parity "rejects semicolon command separator" "$INSTALL_TMP/empty" "2.0.0;
 assert_parity "rejects dollar-paren command sub" "$INSTALL_TMP/empty" '2.0.0$(touch /tmp/x)'
 assert_parity "rejects backtick command sub" "$INSTALL_TMP/empty" '2.0.0`touch /tmp/x`'
 # Unsupported package.json spec (e.g. workspace:*) must produce the same
-# fall-back-to-latest decision in both implementations.
+# default version in both implementations.
 assert_parity "unsupported package.json spec falls back" "$INSTALL_TMP/unsafe" ""
 
 # =========================================================================
```

**File**: `crates/cli/tests/integration/migrate_tests.rs` (modified, +16/-7)
```diff
@@ -805,7 +805,7 @@ fn migrate_v4_previews_then_applies_config_and_all_baselines() {
         // Keep this project setting.
         "entry": ["src/index.ts"],
         "audit": {"deadCodeBaseline":"dead.json","dupesBaseline":"dup.json","healthBaseline":"health.json","dupes":true},
-        "duplicates": {"mode":"weak","minTokens":75},
+        "duplicates": {"mode":"weak","minTokens":75,"threshold":0,"tests":{"minLines":9}},
         "health": {"maxCyclomatic":17,"ignore":["lib/**"],"crapCoverage":"measured",
             "thresholdOverrides":[{"files":["src/**"],"maxCyclomatic":12,"reason":"Local limit"}]},
         "regression": {"baseline":{"totalIssues":3,"unusedExports":2}},
@@ -892,13 +892,22 @@ fn migrate_v4_previews_then_applies_config_and_all_baselines() {
     assert_eq!(health["target_keys"][0], "a.ts:size");
     assert_eq!(health["runtime_coverage_findings"][0], "id");
     let dupes = &json("dup.json")["dupes"];
-    assert_eq!(dupes["settings"]["mode"], "exact");
-    assert_eq!(dupes["settings"]["thresholds"]["minTokens"], 75);
-    assert_eq!(dupes["settings"]["thresholds"]["ignoreSymlinks"], false);
-    assert!(dupes["settings"]["thresholds"]["threshold"].is_null());
+    // The v4 reader compares the complete settings object, including mode defaults.
     assert_eq!(
-        dupes["settings"]["thresholds"]["normalization"]["ignoreStringValues"],
-        true
+        dupes["settings"],
+        serde_json::json!({
+            "mode":"exact", "production":false, "typeAware":false,
+            "thresholds":{
+                "minTokens":75, "minLines":5, "minOccurrences":2, "threshold":null,
+                "tests":{"ignore":false, "minLines":9},
+                "normalization":{
+                    "ignoreIdentifiers":false, "localsOnly":false, "ignoreStringValues":true,
+                    "ignoreNumericValues":false, "consistentIdentifiers":false
+                },
+                "ignoreImports":true, "crossLanguage":false, "skipLocal":false,
+                "ignoreSymlinks":false, "ignoreDefaults":true, "ignore":[], "ignoredClones":[]
+            }
+        })
     );
     assert_eq!(
         dupes["normalized_clone_fingerprints"][0],
```

#### Recent Merged Pull Requests:
- **PR #6493** (2026-12-14): fix(mutation): keep reverted changes outside the mutant limit (@BartWaardenburg)
- **PR #6492** (2026-12-14): docs(cli): update fix planner path in cli-internals (@BartWaardenburg)
- **PR #6491** (2026-12-14): fix(mutation): check worker failures before scoring mutants (@BartWaardenburg)
- **PR #6490** (2026-12-14): refactor(types): centralize rule and selector metadata (@BartWaardenburg)
- **PR #6487** (2026-12-14): perf: share report sorting and JSON code in the static CLI (@BartWaardenburg)
- **PR #6486** (2026-12-14): refactor(fix): share edit planning across the CLI and language server (@BartWaardenburg)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
